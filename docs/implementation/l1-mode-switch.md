# L1 模式切换核心实施指南

> 本指南说明 DP4G 的 L1 层（模式切换核心）实现要点。L1 负责 Real Mode ↔ Protected Mode 的双向切换，是整个 DPMI 服务器最底层的硬件交互层。

---

## 1. 实现目标

- 实现 RM → PM 切换（进入保护模式）
- 实现 PM → RM 切换（返回实模式）
- 切换过程中完整保存/恢复所有寄存器状态
- 处理切换过程中的异常（#GP、#PF 等）
- 切换延迟控制在最低（关键路径，DPMI 调用频繁经过此层）

---

## 2. 关键步骤

### 步骤 1：RM → PM 切换（`l1_rm_to_pm`）

```asm
; 输入：无（由 L0 或 DPMI 入口调用）
; 输出：EAX = 0 成功, 非零 = 错误码
; 副作用：CPU 进入 32-bit 保护模式

l1_rm_to_pm PROC FAR
    ; --- 1. 保存全部 RM 寄存器 ---
    pushf
    push ds
    push es
    push fs
    push gs
    pushad              ; EAX..EDI

    ; --- 2. 禁用中断 ---
    cli

    ; --- 3. 记录当前 RM 上下文到控制块 ---
    mov [rm_save_ss], ss
    mov [rm_save_esp], esp
    mov eax, cr0
    mov [rm_save_cr0], eax

    ; --- 4. 加载 GDTR ---
    lgdt [gdt_ptr]

    ; --- 5. 加载 IDTR ---
    lidt [idt_ptr]

    ; --- 6. 设置 CR0.PE = 1 ---
    mov eax, cr0
    or  eax, 1          ; PE bit
    mov cr0, eax

    ; --- 7. Far Jump 刷新流水线 ---
    ;     跳到 32-bit 代码段
    db 0EAh             ; far jump opcode
    dw OFFSET pm_entry  ; 32-bit offset
    dw SEL_HOST_CS32    ; 32-bit 代码段选择子

pm_entry:
    ; --- 8. 设置 32-bit 段寄存器 ---
    ; 必须在 32-bit 模式下执行
    USE32
    mov ax, SEL_HOST_DS32
    mov ds, ax
    mov es, ax
    mov fs, ax
    mov gs, ax
    mov ax, SEL_HOST_SS32
    mov ss, ax
    mov esp, [pm_stack_top]

    ; --- 9. 恢复寄存器 ---
    popad
    pop gs
    pop fs
    pop es
    pop ds
    popf

    xor eax, eax        ; 返回成功
    ret
l1_rm_to_pm ENDP
```

**关键要点**：

- `cli` 必须在设置 `CR0.PE` 之前执行，防止实模式中断在切换间隙触发
- Far Jump 是必须的：刷新 CPU 预取队列，使后续指令以 32-bit 模式解码
- 段寄存器必须在 PM 下重新加载为有效选择子（不能沿用 RM 段值）

### 步骤 2：PM → RM 切换（`l1_pm_to_rm`）

```asm
l1_pm_to_rm PROC
    USE32
    ; --- 1. 保存 PM 上下文 ---
    pushf
    push ds
    push es
    push fs
    push gs
    pushad

    cli

    mov [pm_save_ss], ss
    mov [pm_save_esp], esp

    ; --- 2. 加载 16-bit 过渡段选择子 ---
    mov ax, SEL_HOST_CS16   ; 16-bit 代码段
    mov ds, ax
    mov es, ax

    ; --- 3. 清除 CR0.PE ---
    mov eax, cr0
    and eax, NOT 1
    mov cr0, eax

    ; --- 4. Far Jump 回 16-bit 实模式 ---
    db 0EAh             ; far jump opcode
    dw OFFSET rm_entry  ; 16-bit offset
    dw 0000h            ; 段值（实模式段地址）

rm_entry:
    USE16
    ; --- 5. 恢复 RM 段寄存器 ---
    mov ax, [rm_save_ds]
    mov ds, ax
    mov ax, [rm_save_es]
    mov es, ax
    mov ax, [rm_save_ss]
    mov ss, ax
    mov esp, [rm_save_esp]

    ; --- 6. 重新加载 RM IDT ---
    lidt [rm_idt_ptr]   ; RM IDT: base=0, limit=3FFh

    ; --- 7. 恢复寄存器 ---
    popad
    pop gs
    pop fs
    pop es
    pop ds
    popf

    xor eax, eax
    retf
l1_pm_to_rm ENDP
```

**关键要点**：

- PM→RM 比 RM→PM 更复杂：需要恢复实模式 IDT（`base=0, limit=3FFh`）
- 16-bit 过渡段必须与最终 RM 段对应
- `popf` 会恢复 IF，从而重新启用中断

### 步骤 3：寄存器保存/恢复机制

```asm
; DPMI_CONTEXT 结构（用于保存切换上下文）
; 详见 specs/common-types-spec.md §6「DPMI_CONTEXT（DPMI 客户端上下文）」正式定义
;
; 总大小：48 bytes，字段顺序:
;   dwords: edi, esi, ebp, esp_save, ebx, edx, ecx, eax, eip
;   words:  cs, ds, es, fs, gs, ss
;   dwords: eflags, cr3
;   words:  mode, pad
;
; 与本处简化版的差异（已废弃）:
;   - 正式定义含 eip/cr3/mode/pad，简化版缺失
;   - 简化版字段顺序与正式定义不一致（如 esp 位于 ebp 后，正式定义为 esp_save）
;   - 正式定义 eflags 为 dword，简化版为 dword 但位置不符
;
; 实施时请使用 common-types-spec.md 中的 DPMI_CONTEXT STRUC 定义
DPMI_CONTEXT STRUC
    ; 见 specs/common-types-spec.md 第 312-332 行
DPMI_CONTEXT ENDS
```

- 每次切换都保存完整上下文到 `DPMI_CONTEXT` 结构
- 恢复时从结构中读取，确保状态一致
- 上下文结构存放在 host 私有数据区（locked 内存）

### 步骤 4：异常切换处理

切换过程中可能触发 #GP（General Protection Fault）：

```asm
; 切换期间的 #GP handler
switch_gp_handler:
    ; 判断 #GP 发生在切换的哪个阶段
    cmp [switch_phase], PHASE_RM2PM
    je  .gp_during_rm2pm
    cmp [switch_phase], PHASE_PM2RM
    je  .gp_during_pm2rm

.gp_during_rm2pm:
    ; RM→PM 失败：CR0.PE 已设置但选择子无效
    ; 恢复：清除 PE，跳回 RM 错误退出
    mov eax, cr0
    and eax, NOT 1
    mov cr0, eax
    db 0EAh             ; far jump 回 RM
    dw OFFSET gp_recovery_rm
    dw 0000h

.gp_during_pm2rm:
    ; PM→RM 失败：CR0.PE 已清除但段寄存器无效
    ; 恢复：重新设置 PE，跳回 PM 错误退出
    mov eax, cr0
    or  eax, 1
    mov cr0, eax
    ; ... 恢复 PM 上下文
```

**设计决策**：

- `switch_phase` 全局变量标识当前切换阶段
- 每个阶段有对应的恢复路径
- 恢复后返回错误码，由上层处理

### 步骤 5：性能优化

```asm
; 快速切换路径（DPMI Int 31h 调用高频经过此路径）
; 优化策略：
; 1. 减少 push/pop 次数（仅保存必要寄存器）
; 2. 使用寄存器直接传递常用参数
; 3. 避免不必要的内存访问

; 快速 RM→PM（DPMI 调用专用，仅保存 DPMI 约定的寄存器）
fast_rm_to_pm:
    push eax            ; 仅保存功能号
    push ds             ; 保存 DS（DPMI 参数传递用）
    cli
    mov eax, cr0
    or  al, 1
    mov cr0, eax
    ; ... 最小化跳转
```

---

## 3. 数据结构

| 数据结构       | 用途                | 详见                         |
| -------------- | ------------------- | ---------------------------- |
| `DPMI_CONTEXT` | 切换上下文保存      | `specs/common-types-spec.md` |
| `GDT_PTR`      | GDT 指针（6 bytes） | `specs/common-types-spec.md` |
| `IDT_PTR`      | IDT 指针（6 bytes） | `specs/common-types-spec.md` |

**切换控制块**（L1 内部使用）：

```c
/* C 等价结构 */
typedef struct {
    u16  rm_ss;           /* 实模式 SS */
    u32  rm_esp;          /* 实模式 ESP */
    u16  rm_ds;           /* 实模式 DS */
    u16  rm_es;           /* 实模式 ES */
    u32  rm_cr0;          /* 切换前 CR0 */
    u16  pm_ss;           /* 保护模式 SS selector */
    u32  pm_esp;          /* 保护模式 ESP */
    u8   switch_phase;    /* 当前切换阶段 */
    u8   reserved[3];
} SWITCH_CONTROL;
```

---

## 4. 接口约定

### L1 → L2（向上接口）

| 函数             | 调用约定      | 说明                          |
| ---------------- | ------------- | ----------------------------- |
| `l1_rm_to_pm`    | FAR \_\_cdecl | 进入保护模式。返回 EAX=0 成功 |
| `l1_pm_to_rm`    | \_\_cdecl     | 返回实模式。必须在 PM 下调用  |
| `l1_get_context` | \_\_cdecl     | 获取当前 DPMI_CONTEXT 指针    |
| `l1_switch_fast` | \_\_cdecl     | 快速切换（DPMI 调用优化路径） |

### L0 → L1（向下接口）

| 符号      | 类型        | 说明                  |
| --------- | ----------- | --------------------- |
| `gdt_ptr` | extern DATA | GDT 指针（L0 初始化） |
| `idt_ptr` | extern DATA | IDT 指针（L0 初始化） |

---

## 5. 验收标准

- [ ] RM→PM 切换后，CPU 处于保护模式（`SMSW` 或 `MOV EAX, CR0` 验证 PE=1）
- [ ] PM→RM 切换后，CPU 回到实模式，DOS 系统调用正常（`Int 21h AH=09h` 打印测试）
- [ ] 双向切换后所有通用寄存器值与切换前一致
- [ ] 切换过程中触发 #GP 能正确恢复，不 crash
- [ ] 连续 1000 次 RM↔PM 切换无失败（压力测试）
- [ ] 快速切换路径延迟 < 500 clocks（性能基准）

---

## 6. 已知陷阱

1. **流水线刷新**：设置 `CR0.PE` 后必须紧跟远跳转（far jump），否则 CPU 可能用错误模式解码后续指令
2. **A20 状态**：切换期间 A20 必须保持启用，否则高地址内存访问失败
3. **中断窗口**：RM→PM 期间 `cli` 保护间隙不可过长，否则丢失硬件事件。建议切换代码 < 100 条指令
4. **栈切换时序**：PM→RM 时 `ss:esp` 恢复必须在 `popf`（恢复 IF）之前完成，否则中断可能打到错误的栈
5. **GDTR/IDTR 基址**：实模式下 GDTR/IDTR 的 base 是物理地址（段基址×16+偏移），不是段:偏移形式
6. **V86 模式冲突**：如果已在 V86 模式（如 Windows 下），`MOV CR0` 会触发 #GP。需先检测 V86 并降级处理
7. **NMI 不可屏蔽**：NMI 不受 `cli` 保护，切换过程中 NMI 触发可能导致不一致状态。需在 NMI handler 中加入切换阶段检测
