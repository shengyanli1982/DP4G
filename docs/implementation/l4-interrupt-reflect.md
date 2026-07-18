# L4 中断反射层实施指南

> 本指南说明 DP4G 的 L4 层（中断反射层）实现要点。L4 是 DPMI 中断服务的核心，负责 PM↔RM 中断双向翻译、异常处理、虚拟中断状态管理。

---

## 1. 实现目标

- 实现 PM → RM 中断反射（硬件中断、软件中断）
- 实现 RM → PM 回调（Call-Back 机制）
- 管理 RM/PM 中断向量表
- 实现虚拟中断状态（模拟 `cli`/`sti`）
- 处理中断重入（Locked PM Stack 管理）
- IRQ 2→IRQ 9 PIC 级联重定向

---

## 2. 关键步骤

### 步骤 1：PM → RM 中断反射

```asm
; 当 PM 客户端触发中断（如 INT 21h）时的处理流程
; 这是 IDT 中对应 handler 的代码

pm_irq_reflector PROC
    USE32
    ; --- 1. 确定中断号 ---
    ; 中断号在 IDT 注册时已知（每个 handler 有独立入口）
    ; 或使用公共入口 + 查表
    mov [current_int_num], al

    ; --- 2. 保存 PM 上下文 ---
    pushad
    push ds
    push es
    push fs
    push gs

    ; --- 3. 检查重入 ---
    inc [reentry_count]
    cmp [reentry_count], 1
    jne .no_stack_switch    ; 非首次进入→不切换栈

    ; 首次中断：切换到 Locked PM Stack
    mov [saved_pm_esp], esp
    mov esp, [locked_stack_top]   ; 4KB locked stack

.no_stack_switch:
    ; --- 4. 保存 PM 寄存器到 RMCS 结构 ---
    mov edi, [rmcs_buffer]
    ; 填充 RMCS（32 bytes）
    mov eax, [esp + pm_eax_offset]
    mov [edi + RMCS_EAX], eax
    ; ... 填充所有寄存器字段

    ; --- 5. 切换虚拟中断状态 ---
    ; 保存当前虚拟 IF，设为 disabled
    mov al, [virtual_if]
    mov [saved_virtual_if], al
    mov [virtual_if], 0

    ; --- 6. 切换到 RM 执行 RM interrupt handler ---
    call l1_pm_to_rm

    ; --- 7. 在 RM 下执行实际中断 ---
    ; 构造 RM 中断调用帧
    ; 设置 RM 段寄存器从 RMCS
    mov ax, [rmcs_ss]
    mov ss, ax
    mov sp, [rmcs_sp]
    ; ... 设置其他段寄存器

    ; 使用 RMCS 中的 CS:IP 调用 RM handler
    push word ptr [rmcs_cs]    ; 远调用 CS
    push word ptr [rmcs_ip]    ; 远调用 IP
    retf                        ; "返回"到 RM handler

    ; --- 8. RM handler 返回后 ---
    ; IRET 回到此代码（通过预先设置的返回地址）
rm_irq_return:
    ; 保存 RM 返回状态到 RMCS
    mov edi, [rmcs_buffer]
    mov [edi + RMCS_EAX], eax
    ; ... 保存所有寄存器

    ; --- 9. 切回 PM ---
    call l1_rm_to_pm

    ; --- 10. 恢复 PM 上下文 ---
    dec [reentry_count]
    cmp [reentry_count], 0
    jne .no_stack_restore

    mov esp, [saved_pm_esp]

.no_stack_restore:
    ; 恢复虚拟中断状态
    mov al, [saved_virtual_if]
    mov [virtual_if], al

    pop gs
    pop fs
    pop es
    pop ds
    popad
    iretd

pm_irq_reflector ENDP
```

### 步骤 2：RM → PM Call-Back

```asm
; DPMI 0303h: 分配 RM Call-Back
; 返回 RM 可远调用的入口地址 CX:DX
; 当 RM 代码调用此地址时，自动切换到 PM 执行预设的 handler

; Call-Back 入口（RM 侧）
callback_entry:
    USE16
    ; RM 代码通过 far call 到达这里
    ; 此时 interrupts disabled（DPMI 规范要求）
    ; DS:ESI = RM SS:SP（调用者栈）
    ; ES:EDI = RMCS 结构指针

    pushad
    ; 保存 RM 上下文到 RMCS
    mov edi, [callback_rmcs]
    mov [edi + RMCS_CS], cs
    mov [edi + RMCS_IP], ?   ; 返回地址（需特殊处理）
    ; ... 保存所有 RM 寄存器

    ; 切换到 PM
    call l1_rm_to_pm

    ; 执行 PM handler
    ; DS:ESI 指向 RM 栈（PM 下可访问）
    ; ES:EDI 指向 RMCS（PM 下可访问）
    call [callback_pm_handler]   ; 预设的 PM 处理函数

    ; 切回 RM
    call l1_pm_to_rm             ; callback_pm_handler

    ; 恢复 RM 上下文
    popad
    retf              ; 远返回到 RM 调用者

; Call-Back 控制块
STRUC CALLBACK_BLOCK
    cb_pm_handler   DD ?    ; PM handler 地址
    cb_rmcs_ptr     DD ?    ; 关联的 RMCS 指针
    cb_rm_seg       DW ?    ; RM call-back 入口段
    cb_rm_off       DW ?    ; RM call-back 入口偏移
    cb_in_use       DB ?    ; 是否正在使用中
ENDS
```

### 步骤 3：重入管理

```asm
; 重入计数管理
; 最大重入深度: 3（可配置）
; 超过深度→拒绝服务或错误退出

MAX_REENTRY  EQU 3

; 重入栈空间（每层有独立的 RMCS buffer）
reentry_rmcs:
    dd rmcs_buffer_0     ; 第 1 层使用的 RMCS
    dd rmcs_buffer_1     ; 第 2 层
    dd rmcs_buffer_2     ; 第 3 层

check_reentry:
    mov eax, [reentry_count]
    cmp eax, MAX_REENTRY
    jb  .ok
    ; 超过最大深度→错误处理
    mov eax, -1
    ret

.ok:
    ; 为当前重入层选择独立的 RMCS buffer
    ; 防止嵌套中断覆盖上层的 RMCS 数据
    mov ebx, [reentry_rmcs + eax * 4]
    mov [current_rmcs], ebx
    ret
```

**要点**：

- 首次中断切换到 Locked PM Stack
- 嵌套中断（重入）**不**再次切换栈（DPMI 规范：nested interrupts share the locked stack）
- 每个嵌套层使用独立的 RMCS buffer（防止数据覆盖）

### 步骤 4：IRQ 管理与 PIC 级联

```asm
; PIC1: IRQ 0-7 → INT 08h-0Fh
; PIC2: IRQ 8-15 → INT 70h-77h

; PIC 初始化（在 L0 或 L4 init 时执行）
init_pics:
    ; ICW1: 开始初始化 + 级联模式
    mov al, 11h          ; ICW1: edge triggered, cascade, ICW4 needed
    out 20h, al          ; PIC1
    out 0A0h, al         ; PIC2

    ; ICW2: 中断向量基址
    mov al, 08h          ; PIC1 base = INT 08h
    out 21h, al
    mov al, 70h          ; PIC2 base = INT 70h
    out 0A1h, al

    ; ICW3: 级联配置
    mov al, 04h          ; PIC1: IRQ 2 有 slave
    out 21h, al
    mov al, 02h          ; PIC2: slave ID = 2
    out 0A1h, al

    ; ICW4: 8086 模式
    mov al, 01h
    out 21h, al
    out 0A1h, al

    ; 屏蔽所有 IRQ（后续按需开启）
    mov al, 0FFh
    out 21h, al
    out 0A1h, al
```

**IRQ 2 重定向**：

- BIOS 级联：IRQ 2 连接 PIC2
- IRQ 2 触发时实际是 PIC2 的 IRQ 8-15
- 需要在 IRQ 2 handler 中检测是真正的 IRQ 2 还是级联触发
- DPMI 规范：IRQ 2→INT 0Ah，IRQ 9→INT 71h（PIC2 基址+1）

### 步骤 5：虚拟中断状态

```asm
; DPMI Group 0x09: 虚拟中断状态
; 目的：让客户端"以为"自己在控制中断开关
; 实际上 IF 由 host 控制，客户端只操作"虚拟 IF"

; AX=0900h: Get and Disable Virtual IRQ State
func_0900:
    mov al, [virtual_if]    ; 读取当前虚拟 IF
    mov [virtual_if], 0     ; 清除（相当于 cli）
    ; AL = 之前的虚拟 IF 状态
    clc
    ret

; AX=0901h: Get and Enable Virtual IRQ State
func_0901:
    mov al, [virtual_if]
    mov [virtual_if], 1     ; 设置（相当于 sti）
    clc
    ret

; AX=0902h: Get Virtual IRQ State
func_0902:
    mov al, [virtual_if]    ; 只读
    clc
    ret

; cli/sti 模拟（通过 #GP handler 捕获）
; 当客户端执行 cli 或 sti 时触发 #GP
gp_cli_sti_handler:
    ; 读取触发 #GP 的指令
    mov esi, [client_eip]
    mov al, [esi]           ; 读取指令字节
    cmp al, 0FAh            ; cli opcode
    je  .emulate_cli
    cmp al, 0FBh            ; sti opcode
    je  .emulate_sti
    ; 不是 cli/sti→正常 #GP 处理
    jmp genuine_gp_handler

.emulate_cli:
    mov [virtual_if], 0
    add dword ptr [client_eip], 1   ; 跳过 cli 指令
    iretd

.emulate_sti:
    mov [virtual_if], 1
    add dword ptr [client_eip], 1   ; 跳过 sti 指令
    iretd
```

---

## 3. 数据结构

| 数据结构         | 用途                       | 详见                         |
| ---------------- | -------------------------- | ---------------------------- |
| `RMCS`           | 实模式调用结构（32 bytes） | `specs/common-types-spec.md` |
| `IRCB`           | 中断反射控制块             | `specs/common-types-spec.md` |
| `CALLBACK_BLOCK` | Call-Back 控制结构         | 本层内部                     |

---

## 4. 接口约定

### L4 对外 API

| 函数                                         | 对应 DPMI | 说明                 |
| -------------------------------------------- | --------- | -------------------- |
| `l4_get_rm_int_vector(int_num)`              | 0200h     | 获取 RM 中断向量     |
| `l4_set_rm_int_vector(int_num, seg, off)`    | 0201h     | 设置 RM 中断向量     |
| `l4_get_pm_exception_handler(exc_num)`       | 0202h     | 获取 PM 异常 handler |
| `l4_set_pm_exception_handler(exc, sel, off)` | 0203h     | 设置 PM 异常 handler |
| `l4_get_pm_int_vector(int_num)`              | 0204h     | 获取 PM 中断向量     |
| `l4_set_pm_int_vector(int_num, sel, off)`    | 0205h     | 设置 PM 中断向量     |
| `l4_simulate_rm_interrupt(int_num, rmcs)`    | 0300h     | 模拟 RM 中断         |
| `l4_alloc_callback(pm_addr, rmcs)`           | 0303h     | 分配 RM Call-Back    |
| `l4_free_callback(addr)`                     | 0304h     | 释放 Call-Back       |

### L1 → L4（模式切换后入口）

L1 完成模式切换后，L4 的中断反射代码在 PM 下运行。

---

## 5. 验收标准

- [ ] 硬件中断（IRQ 0-15）正确反射到 PM handler（注册了 PM handler 的情况）
- [ ] PM 中断 handler 执行完毕后正确返回 PM 客户端
- [ ] RM → PM Call-Back 可正确分配和调用
- [ ] Call-Back 支持重入（至少 2 层嵌套）
- [ ] 重入计数超过 3 层时正确拒绝/报错
- [ ] 虚拟中断状态（0900h/0901h/0902h）读写正确
- [ ] `cli`/`sti` 指令被正确捕获和模拟
- [ ] IRQ 2 级联正确识别，IRQ 9 通过 PIC2 处理
- [ ] 中断转发延迟 < 200 clocks（不含 handler 执行时间）

---

## 6. 已知陷阱

1. **Locked PM Stack 溢出**：4KB 栈，3 层嵌套即接近极限。handler 中避免大量局部变量和函数调用
2. **RMCS 重入覆盖**：多个 Call-Back 共用静态 RMCS，重入时必须使用独立 buffer（`reentry_rmcs` 机制）
3. **IRETD vs IRET**：PM 下必须用 `IRETD`（32-bit），RM 下用 `IRET`（16-bit）。混用会导致 ESP 损坏
4. **Trap Gate 不清 IF**：INT 31h 使用 Trap Gate（不自动清 IF），而 Interrupt Gate 会自动清 IF。中断反射应使用 Interrupt Gate
5. **Pushf 返回真实 IF**：即使虚拟 IF=0，客户端 `pushf` 仍返回真实 IF=1（CPU 硬件行为，无法修改）
6. **IRQ 2 幽灵中断**：PIC1 IRQ 2 有时是虚假触发（spurious），需要检测并忽略
7. **中断优先级**：硬件中断优先级高于软件中断，嵌套时高优先级先处理
8. **V86 模式下的中断**：如果客户端运行在 V86 模式，中断处理路径完全不同（V86 由 CPU 硬件处理 V86 entry/exit）
