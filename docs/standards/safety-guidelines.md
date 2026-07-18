# 安全守则

> DP4G 作为 x86 DOS 保护模式 DPMI 宿主，直接操作硬件与系统表（GDT/IDT/页表）。  
> 本文档定义必须遵守的安全规则，违反即视为 P0 缺陷。

---

## 1. 内存安全

### 1.1 指针规则

| 规则       | 说明                                             |
| ---------- | ------------------------------------------------ |
| 初始化     | 指针声明时**必须**赋 `0` 或有效地址              |
| 释放后置零 | `free`/释放后**立即**将指针置 `0`                |
| 使用前检查 | 所有指针参数使用前检查非 `0`（除非规范保证非空） |
| 禁止野指针 | 不得持有已释放或越界指针                         |

```c
u8* buf = 0;            /* 初始化 */
buf = (u8*)dp4g_malloc(size);
if (buf == 0) {
    return ERR_NO_MEMORY;
}
/* 使用 buf ... */
dp4g_free(buf);
buf = 0;                /* 释放后置零 */
```

### 1.2 数组与缓冲区

| 规则       | 说明                                                       |
| ---------- | ---------------------------------------------------------- |
| 长度伴随   | 数组操作**必须**携带长度参数，不得依赖隐式边界             |
| 边界检查   | 所有 `index`/`offset` 使用前验证 `< length`                |
| 缓冲区溢出 | 复制操作使用带长度限制的版本（不用 `strcpy` 用 `strncpy`） |

### 1.3 内存分配器安全

- **禁止双释放**: 维护分配状态位图或空闲链表，释放前检查是否已分配
- **禁止 use-after-free**: 释放后指针立即置零，配合使用前检查
- **对齐保证**: 分配器返回的地址必须满足目标数据的对齐要求（通常 4 字节）

---

## 2. 中断安全

### 2.1 cli/sti 规则

- `cli` / `sti` **必须配对**使用
- **禁止**单独的 `cli` 或 `sti`（模式切换的原子区域除外）
- 临界区代码使用宏封装，确保配对：

```c
#define ENTER_CRITICAL()  do { cli(); } while(0)
#define EXIT_CRITICAL()   do { sti(); } while(0)
```

### 2.2 中断处理器 (ISR)

| 规则     | 说明                                                   |
| -------- | ------------------------------------------------------ |
| 可重入性 | ISR **必须**可重入，或显式标记为不可重入（加文档说明） |
| 链式处理 | 中断链必须维护正确（不破坏前一 handler 的链接）        |
| 快速返回 | IRQ 0（定时器）handler **必须**快速返回，不做复杂计算  |
| EOI 发送 | 硬件中断处理完毕**必须**发送 EOI 到 PIC                |

```asm
; 正确的 ISR 框架
MyISR PROC
    push  eax
    push  ebx
    ; ... 处理逻辑（快速） ...
    mov   al, 20h        ; EOI 命令
    out   20h, al        ; 发送给主 PIC
    pop   ebx
    pop   eax
    sti                  ; DPMI 0.9 §2.4.1: iret 不恢复 IF，必须显式 sti
    iret                 ; 或 iretd (32-bit PM)
MyISR ENDP
```

**硬件中断返回规则** (DPMI 0.9 §2.4.1): 硬件中断返回时（iret/iretd 前）**必须**执行 sti。
因为 iret 不恢复中断标志位，不执行 sti 将导致后续中断永远被屏蔽。

**Locked PM Stack 嵌套风险** (DPMI 0.9 §3.1.2):
- 嵌套中断**不触发** Locked Stack 切换。第二层中断在第一层中断的 Locked Stack 上继续执行
- 4KB Locked Stack 嵌套 2-3 层即有溢出风险
- 实现要求: 在 ISR 入口使用 canary 值或水位标记检测栈使用量
- 嵌套深度限制: max 3 层（可配置，默认 3）

### 2.3 禁止 popf 恢复中断标志

DPMI 0.9 §2.3 明确规定: popf 和 iret 指令**不修改中断标志位**（因 IOPL < DPL）。

**禁止模式**:
```asm
pushf           ; 保存 flags
cli             ; 关闭中断
; ... 临界区代码 ...
popf            ; ⚠️ 中断仍然关闭！IF 未恢复
```

**正确做法**: 使用 INT 31h AX=0900h/0901h 保存和恢复虚拟中断状态:
```asm
mov ax, 0900h   ; Get and Disable Virtual Interrupt State
int 31h         ; AL = 之前的中断状态(0=disabled, 1=enabled)
mov [saved_if], al
cli             ; 显式关闭

; ... 临界区代码 ...

movzx ax, [saved_if]
cmp al, 1
jne .skip_enable
mov ax, 0901h   ; Get and Enable Virtual Interrupt State
int 31h
.skip_enable:
```

**原理**: pushf 返回的是真实物理 flags（IF=1），因此不能通过 pushf 检查虚拟中断状态。必须使用 0900h-0902h。

### 2.4 中断优先级认知

| 优先级 | 中断                                           |
| ------ | ---------------------------------------------- |
| 最高   | NMI（不可屏蔽中断）                            |
| →      | IRQ 0（定时器） > IRQ 1（键盘） > ... > IRQ 15 |
| 最低   | 软件中断（Int 31h 等）                         |

---

## 3. 模式切换安全

实模式（RM）↔ 保护模式（PM）切换是 DP4G 最危险的操作，必须严格遵守以下规则。

### 3.1 A20 地址线

- 切换前**必须**确认 A20 已启用
- A20 启用方法优先级: 快速 A20 端口 (92h) > 键盘控制器 (64h/60h)
- 启用后**必须**验证（写入 1MB 偏移处并读回）

**HMA 访问限制** (DPMI 0.9 §5.2 Programmer's Notes):
进入保护模式后，HMA（1MB ~ 1MB+64K-16, 即线性地址 0x100000 ~ 0x10FFEF）不一定可访问。
部分 DPMI host 模拟 1MB 地址回绕以兼容旧软件。如需访问 HMA，必须:
1. 在进入保护模式前通过 XMS (INT 2Fh AX=4310h, 功能 5) 启用 A20 地址线
2. 检查 INT 31h AX=0400h 返回的 BX flags bit1（1=返回实模式而非 V86）
3. 不要假设 HMA 默认可寻址

### 3.2 GDT / IDT

- 切换前**必须**执行 `lgdt` / `lidt` 加载对应的描述符表
- GDT/IDT 的 `limit` 值**必须**正确（实际大小 - 1）
- GDT[0]**必须**为空描述符（全零）

```asm
lgdt  fword ptr [gdt_ptr]    ; gdt_ptr: DW limit, DD base
lidt  fword ptr [idt_ptr]
```

### 3.3 栈管理

- 每次模式切换**必须**确保目标栈有效
- 目标栈的 limit **必须**足够（至少 4KB）
- 32-bit 栈使用 `ESP`，16-bit 栈使用 `SP`，切换时**必须**正确设置

### 3.4 CR0 与 Far Jump

- 切换 `CR0.PE` 位后**必须立即**执行 far jump（或 far call）
- 原因: 清除 CPU 预取队列，强制使用新的段描述符

```asm
mov   eax, cr0
or    eax, 1             ; PE = 1 (进入保护模式)
mov   cr0, eax
jmp   FAR CODE_SEL:pm_entry  ; far jump 刷新预取队列
```

退出保护模式同理：

```asm
mov   eax, cr0
and   eax, 0FFFFFFFEh    ; PE = 0 (退回实模式)
mov   cr0, eax
jmp   FAR 0:rm_entry     ; far jump 刷新预取队列
```

---

## 4. 资源管理

### 4.1 DPMI 描述符

| 规则          | 说明                                              |
| ------------- | ------------------------------------------------- |
| 配对分配/释放 | `AX=0000h` 分配的描述符**必须**用 `AX=0001h` 释放 |
| 不泄漏        | 终止清理时必须释放所有已分配描述符                |
| 不覆盖        | 分配前检查目标 slot 是否已被占用                  |

### 4.2 页表与物理内存

| 规则          | 说明                                               |
| ------------- | -------------------------------------------------- |
| 配对分配/释放 | 页表项分配/释放必须配对                            |
| TLB 刷新      | 释放页表项后**必须**执行 `invlpg` 或整体刷新       |
| 分页锁        | DMA 等物理地址固定需求必须使用 `AX=0600h` 锁定页面 |

```asm
; 释放页表项后刷新 TLB
mov   eax, [page_addr]
invlpg [eax]           ; 刷新指定页面 TLB
```

### 4.3 DPMI Call-back

| 规则          | 说明                                           |
| ------------- | ---------------------------------------------- |
| 配对分配/释放 | `AX=0303h` 分配 / `AX=0304h` 释放**必须**配对  |
| 数量限制      | 跟踪已分配 callback 数量，不超过 DPMI 宿主限制 |

### 4.4 终止清理

进程退出（`Int 21h AH=4Ch`）时**必须**执行完整 teardown：

1. **Relock** 所有 pageable 区域（恢复系统分页状态）
2. **释放**所有已分配的 DPMI 描述符
3. **释放**所有已分配的 callback
4. **恢复**原始中断向量（ISR 链）
5. **释放**所有已分配的内存块

```c
void dp4g_teardown(void)
{
    release_all_callbacks();
    release_all_descriptors();
    unlock_all_pages();
    restore_interrupt_vectors();
    release_all_memory();
}
```

### 4.5 L5 DOS 翻译库代码锁定 (DPMI 0.9 §21.2)

L5 层所有代码（Int 21h 桥接、段寄存器翻译、Transfer Buffer 操作）**必须**位于 locked memory 中。

**原因**: DOS 可从 Int 24h（临界错误处理器）重入 Int 21h。此时如果翻译代码被换页到磁盘，
将导致 page fault 在 DOS critical section 中，造成系统死锁。

**实施要求**: L5 层代码段和数据段在初始化完成后立即调用 INT 31h AX=0600h (Lock Linear Region) 锁定。

---

## 5. 防御性编码

### 5.1 断言

使用项目自定义 `DP4G_ASSERT` 宏，release 构建可关闭：

```c
#ifdef DP4G_DEBUG
#define DP4G_ASSERT(cond) \
    do { \
        if (!(cond)) { \
            debug_panic(__FILE__, __LINE__, #cond); \
        } \
    } while(0)
#else
#define DP4G_ASSERT(cond) ((void)0)
#endif
```

### 5.2 不变量检查

关键函数的入口和出口必须检查系统一致性：

| 不变量                | 检查方法                    |
| --------------------- | --------------------------- |
| GDT 非空且 limit 正确 | `sgdt` + 验证 base 和 limit |
| IDT 已加载            | `sidt` + 验证 base          |
| 分页已启用（如适用）  | 检查 `CR0.PG` 位            |
| A20 已启用            | 写入/读回 1MB 偏移处        |

### 5.3 默认安全

- **未实现的功能**必须返回 `carry flag + error code`，而非静默成功
- 不得吞掉错误（error swallowing）
- 所有公共 API 入口参数必须做合法性检查

```c
int dpmi_dispatch(u16 func, void* params)
{
    if (params == 0) {
        return ERR_BAD_PARAM;  /* 不是默认返回 0 */
    }

    switch (func) {
    case 0x0000:
        return handle_alloc_descriptor(params);
    case 0x0001:
        return handle_free_descriptor(params);
    /* ... */
    default:
        return ERR_FUNC_UNSUPP;  /* 明确返回不支持 */
    }
}
```
