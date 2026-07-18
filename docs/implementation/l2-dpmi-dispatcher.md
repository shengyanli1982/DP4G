# L2 DPMI 服务分发器实施指南

> 本指南说明 DP4G 的 L2 层（DPMI 服务分发器）实现要点。L2 是 DPMI 客户端与服务器之间的核心路由层，负责将 `INT 31h` 请求分发到对应功能处理器。

---

## 1. 实现目标

- 设置 INT 31h trap gate 作为 DPMI 入口
- 根据 AX 寄存器中的功能号分发到对应 handler
- 管理参数传递（寄存器直接传递）
- 设置错误返回（Carry Flag + AX 错误码）
- 处理未实现/不支持的 DPMI 服务

---

## 2. 关键步骤

### 步骤 1：INT 31h 入口（Trap Gate）

```asm
; IDT 中 INT 31h 的 trap gate entry
; 在 L0 初始化 IDT 时已设置
; Type = 0EFh (386 Trap Gate, DPL=3, 32-bit)

; INT 31h handler 入口
_TEXT32 SEGMENT PARA PUBLIC USE32 'CODE'

int31h_entry PROC
    ; --- 1. 保存客户端上下文 ---
    ; 注意：此时已在 PM/Ring 0（通过 trap gate 提权）
    pushad
    push ds
    push es

    ; --- 2. 切换到 host 数据段 ---
    mov ax, SEL_HOST_DS32
    mov ds, ax

    ; --- 3. 功能号分发 ---
    ; AX = 功能号（0000h ~ 0B03h）
    ; 使用跳转表（dispatch table）实现 O(1) 分发

    movzx ebx, ax          ; 功能号 → EBX
    cmp bx, MAX_FUNC_NUM
    ja  .unsupported       ; 超出范围

    ; 查跳转表
    shl ebx, 2             ; ×4（每个 entry 4 bytes）
    call [dispatch_table + ebx]
    jmp .return_to_client

.unsupported:
    ; 未实现的服务：AX=8001h, CF set
    mov ax, 8001h
    stc
    jmp .set_return_flags

.return_to_client:
    ; --- 4. 恢复客户端上下文 ---
    pop es
    pop ds
    popad
    iretd                   ; 返回客户端

.set_return_flags:
    ; 根据 carry flag 设置返回状态
    ; CF=1 表示错误，AX=错误码
    pop es
    pop ds
    popad
    iretd

int31h_entry ENDP
```

### 步骤 2：分发跳转表

```asm
; 跳转表（dispatch table）
; 每个 entry 是一个 32-bit 函数地址
; 索引 = AX（功能号）

dispatch_table:
    ; Group 0x00: LDT Descriptor Management
    dd func_0000    ; AX=0000h: Allocate LDT Descriptors
    dd func_0001    ; AX=0001h: Free LDT Descriptor
    dd func_0002    ; AX=0002h: Segment to Descriptor
    dd func_0003    ; AX=0003h: Get Next Selector Increment
    dd func_unsupported     ; AX=0004h: (reserved)
    dd func_unsupported     ; AX=0005h: (reserved)
    dd func_0006    ; AX=0006h: Get Segment Base
    dd func_0007    ; AX=0007h: Set Segment Base
    dd func_0008    ; AX=0008h: Set Segment Limit
    dd func_0009    ; AX=0009h: Set Access Rights
    dd func_000A    ; AX=000Ah: Create Code Segment Alias
    dd func_000B    ; AX=000Bh: Get Descriptor
    dd func_000C    ; AX=000Ch: Set Descriptor
    dd func_000D    ; AX=000Dh: Allocate Specific Descriptor

    ; Group 0x01: DOS Memory Management
    dd func_0100    ; AX=0100h: Allocate DOS Memory Block
    dd func_0101    ; AX=0101h: Free DOS Memory Block
    dd func_0102    ; AX=0102h: Resize DOS Memory Block

    ; Group 0x02: Interrupt Services
    dd func_0200    ; AX=0200h ~ func_0205h
    ; ...（完整表参见 specs/l2-spec.md）

MAX_FUNC_NUM EQU 0B03h

; 未实现函数的统一处理
func_unsupported:
    mov ax, 8001h       ; DPMI error: function not supported
    stc                 ; carry set = error
    ret
```

### 步骤 3：参数传递与返回约定

**输入参数**（客户端调用时设置）：

| 寄存器 | 典型用途                                |
| ------ | --------------------------------------- |
| AX     | 功能号                                  |
| BX     | 参数 1（如 selector、interrupt number） |
| CX     | 参数 2（如 count）                      |
| DX     | 参数 3                                  |
| SI     | 参数 4（常与 DI 组合为 32-bit 地址）    |
| DI     | 参数 5                                  |
| ES:EDI | 内存缓冲区指针（线性地址）              |

**返回约定**：

| 状态 | Carry Flag | AX                         | 其他寄存器   |
| ---- | ---------- | -------------------------- | ------------ |
| 成功 | Clear (0)  | 结果值（如 base selector） | 按各功能规格 |
| 失败 | Set (1)    | 错误码（8001h~8022h）      | 不保证       |

```asm
; 返回结果设置模板
set_success:
    clc                 ; carry clear = success
    ret

set_error:
    ; AX 已由调用者设置为具体错误码
    stc                 ; carry set = error
    ret
```

### 步骤 4：错误码定义

```asm
; 错误码常量（来自 DPMI 0.9 规范）
DPMI_ERR_NOT_SUPPORTED      EQU 8001h  ; function not supported
DPMI_ERR_INVALID_STATE       EQU 8002h  ; object in invalid state
DPMI_ERR_INTEGRITY           EQU 8003h  ; integrity violation
DPMI_ERR_DEADLOCK            EQU 8004h  ; potential deadlock
DPMI_ERR_RESOURCE_UNAVAIL    EQU 8010h  ; resource unavailable
DPMI_ERR_RESOURCE_RETRY      EQU 8011h  ; resource unavailable (retry later)
DPMI_ERR_LINEAR_UNAVAIL      EQU 8012h  ; linear addr not available
DPMI_ERR_PHYSICAL_UNAVAIL    EQU 8013h  ; physical addr not available
DPMI_ERR_BACKING_UNAVAIL     EQU 8014h  ; backing store not available
DPMI_ERR_CALLBACK_UNAVAIL    EQU 8015h  ; callback not available
DPMI_ERR_HANDLES_UNAVAIL     EQU 8016h  ; handles not available
DPMI_ERR_INVALID_VALUE       EQU 8021h  ; invalid value
DPMI_ERR_INVALID_SELECTOR    EQU 8022h  ; invalid selector
DPMI_ERR_RESERVED_8023       EQU 8023h  ; (reserved)
DPMI_ERR_INVALID_HANDLE      EQU 8024h  ; invalid handle (linear area)
DPMI_ERR_LOCK_VIOLATION      EQU 8025h  ; lock count exceeded
```

### 步骤 5：Handler 实现模板

```asm
; 典型 Handler 实现模板
; 以 AX=0000h (Allocate LDT Descriptors) 为例

func_0000 PROC
    ; 输入：CX = 请求分配的描述符数量
    ; 输出：AX = 首个分配的 selector
    ;        CF clear = 成功, CF set = 失败

    push ebx
    push ecx

    ; 1. 参数校验
    test cx, cx
    jz  .err_invalid      ; CX=0 无效

    ; 2. 调用 L3 内存管理器分配 LDT 条目
    movzx ecx, cx
    call l3_alloc_ldt_descriptors
    ; 返回：EAX = base selector, 或 CF=1 错误

    ; 3. 设置返回值
    jc  .err_resource
    mov [esp + 28], ax   ; 修改 pushad 中 EAX 的保存值（返回 AX）
    clc
    jmp .done

.err_invalid:
    mov ax, DPMI_ERR_INVALID_VALUE
    stc
    jmp .done

.err_resource:
    mov ax, DPMI_ERR_RESOURCE_UNAVAIL

.done:
    pop ecx
    pop ebx
    ret

func_0000 ENDP
```

### 步骤 6：非 INT 31h 入口

DPMI 还有一些非 INT 31h 的入口需要处理：

```asm
; INT 2Fh AX=1687h — 获取 DPMI 入口点
; 这是客户端发现和连接 DPMI host 的标准方式
int2f_handler:
    cmp ax, 1687h
    jne .chain_to_old     ; 不是 DPMI 请求，链式传递给旧 handler

    ; 返回 DPMI host 信息
    xor ax, ax            ; AX=0 = 成功
    mov bx, 0001h         ; BX bit 0 = 1: 支持 32-bit 客户端
    mov cl, 03h           ; CL = CPU 类型（3 = 80386）
    mov dh, 0             ; DH = DPMI 主版本号（0 = v0.9）
    mov dl, 9             ; DL = DPMI 次版本号
    mov si, [host_data_paras]  ; SI = host 私有数据段落数
    mov es, [host_code_seg]
    mov di, OFFSET pm_entry_point  ; ES:DI = 保护模式入口点
    iret

.chain_to_old:
    jmp [old_int2f_vector]     ; 链式传递
```

---

## 3. 数据结构

| 数据结构       | 用途                           | 详见                         |
| -------------- | ------------------------------ | ---------------------------- |
| Dispatch Table | 功能号→handler 地址映射        | `specs/l2-spec.md`           |
| DPMI_CONTEXT   | 客户端上下文（trap gate 保存） | `specs/common-types-spec.md` |

---

## 4. 接口约定

### L2 → L3~L6（向上调用）

L2 分发器调用各层的实现函数：

| 调用目标 | 函数                          | 说明     |
| -------- | ----------------------------- | -------- |
| L3       | `l3_alloc_ldt_descriptors`    | AX=0000h |
| L3       | `l3_free_ldt_descriptor`      | AX=0001h |
| L3       | `l3_alloc_memory`             | AX=0501h |
| L3       | `l3_free_memory`              | AX=0502h |
| L4       | `l4_get_rm_int_vector`        | AX=0200h |
| L4       | `l4_set_pm_exception_handler` | AX=0203h |
| L5       | `l5_simulate_rm_interrupt`    | AX=0300h |
| L5       | `l5_alloc_callback`           | AX=0303h |

### L1 → L2（向下调用）

| 符号           | 说明                                                 |
| -------------- | ---------------------------------------------------- |
| `int31h_entry` | L2 的 INT 31h handler 入口，由 L1 在 PM 下注册到 IDT |

---

## 5. 验收标准

- [ ] INT 31h trap gate 已注册，客户端 `INT 31h` 触发正确进入 L2
- [ ] 跳转表覆盖 0000h~0B03h 全部功能号
- [ ] 未实现功能返回 AX=8001h, CF=1
- [ ] 每个已实现 handler 参数校验正确（无效参数返回对应错误码）
- [ ] 成功返回时 CF=0，AX/其他寄存器包含正确结果
- [ ] INT 2Fh AX=1687h 返回正确的 DPMI host 信息
- [ ] 分发延迟 < 100 clocks（不含 handler 执行时间）

---

## 6. 已知陷阱

1. **Trap Gate vs Interrupt Gate**：DPMI 规范要求 INT 31h 使用 Trap Gate（不自动清 IF），不是 Interrupt Gate
2. **pushad 寄存器顺序**：`pushad` 压栈顺序是 EAX, ECX, EDX, EBX, ESP, EBP, ESI, EDI。修改返回值时需要写入正确的栈偏移
3. **跳转表对齐**：dispatch table 的 entry 必须是 32-bit 对齐，否则可能触发 #GP
4. **功能号范围**：0x0C00~0x0EFF 未定义，0x0F00+ 是 DPMI 1.0 扩展（本项目不实现）
5. **重入安全**：INT 31h handler 本身是可重入的（被中断打断时嵌套调用），dispatch table 是只读的所以线程安全
6. **段寄存器恢复**：handler 中修改了 DS/ES 后，返回前必须恢复客户端段寄存器（在 `pop ds` / `pop es` 之前）
