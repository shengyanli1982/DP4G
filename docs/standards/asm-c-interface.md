# ASM / C 调用约定

> 定义 DP4G 项目中 wasm 汇编与 C/C++ 代码之间的互操作规则。  
> 目标平台: x86 32-bit 保护模式，Open Watcom 1.9 工具链。

---

## 1. 调用约定概述

DP4G 使用 **`__cdecl`**（C 调用约定）作为 ASM 与 C 之间的标准接口：

| 属性     | 规则                                              |
| -------- | ------------------------------------------------- |
| 参数传递 | 通过栈传递，从右到左入栈                          |
| 栈清理   | **调用者**负责清栈（`add esp, N`）                |
| 返回值   | 整型/指针在 `EAX`；64 位值在 `EDX:EAX`            |
| 名称修饰 | C 代码加 `_` 前缀；使用 `.MODEL FLAT, C` 自动处理 |

---

## 2. ASM 调用 C 函数

### ASM 侧（wasm）

```asm
.386P
.MODEL FLAT, C

EXTERN dp4g_malloc:PROC    ; 声明外部 C 函数

.CODE
CallMalloc PROC
    push  dword ptr [size]  ; 参数从右到左压栈
    call  dp4g_malloc       ; 调用 C 函数
    add   esp, 4            ; __cdecl: 调用者清栈
    ; 返回值在 EAX
    test  eax, eax
    jz    .alloc_failed
    ; EAX = 分配的线性地址
.alloc_failed:
    ; 处理分配失败
    ret
CallMalloc ENDP

END
```

### C 侧

```c
/* 注意: wcc/wcc386 默认约定是 __watcall 而非 __cdecl！
   供 ASM 调用的函数必须显式声明 __cdecl（详见 §2.1 警告） */
void* __cdecl dp4g_malloc(unsigned long size)
{
    /* 分配逻辑 */
    return (void*)linear_address;
}
```

### ⚠️ 重要: Open Watcom 默认调用约定

wcc 和 wcc386 的**默认调用约定是 `__watcall`**（Watcom Register Calling Convention），**不是** `__cdecl`。

**`__watcall` 参数传递**（32-bit）:
| 参数序号 | 寄存器 |
|----------|--------|
| 第 1 个 | EAX |
| 第 2 个 | EDX |
| 第 3 个 | EBX |
| 第 4 个 | ECX |
| 第 5+ 个 | 栈（从左到右） |
| 返回值 | EAX |
| 清栈者 | **被调用者** |

**与 `__cdecl` 的关键区别**: __watcall 通过寄存器传参，__cdecl 通过栈传参。混用将导致参数错位。

**规则**: 所有供 ASM 调用的 C/C++ 函数**必须**显式声明为 `__cdecl`:
```c
void __cdecl dp4g_handler(unsigned long param1, unsigned long param2);
```

**替代方案**: 使用编译器选项 `-ecc` 强制 __cdecl 为默认约定（但会丧失 __watcall 的性能优势）。

---

## 3. C 调用 ASM 过程

### C 侧

```c
/* C++ 中使用 extern "C" 禁用名称修饰 */
#ifdef __cplusplus
extern "C" {
#endif

void mode_switch_pm(void);
u16  alloc_gdt_entry(u32 base, u32 limit, u8 access);
void load_idt(void* idt_ptr);

#ifdef __cplusplus
}
#endif
```

### ASM 侧

```asm
.386P
.MODEL FLAT, C

PUBLIC mode_switch_pm

.CODE
; ================================================================
; ModeSwitchPM
;   功能: 从实模式切换到保护模式
;   输入: 无
;   输出: 无返回（跳转到 PM 入口点）
;   副作用: 修改 CR0, 执行 far jump
; ================================================================
mode_switch_pm PROC
    cli                     ; 关闭中断
    lgdt  fword ptr [g_gdt_ptr]
    mov   eax, cr0
    or    eax, 1            ; 设置 CR0.PE 位
    mov   cr0, eax
    jmp   FAR PTR pm_entry  ; far jump 清除预取队列
mode_switch_pm ENDP

END
```

---

## 4. 寄存器保护规则

遵守 Watcom C 调用约定的寄存器使用规则：

### Caller-save（可变寄存器）

函数可以自由修改，调用者如需保留值须自行保存：

| 寄存器 | 典型用途              |
| ------ | --------------------- |
| `EAX`  | 返回值 / 通用计算     |
| `ECX`  | 计数器 / 通用计算     |
| `EDX`  | 返回值高位 / 通用计算 |

### Callee-save（不可变寄存器）

函数使用这些寄存器前**必须**保存，返回前**必须**恢复：

| 寄存器 | 保存方式                              |
| ------ | ------------------------------------- |
| `EBX`  | `push ebx` / `pop ebx`                |
| `ESI`  | `push esi` / `pop esi`                |
| `EDI`  | `push edi` / `pop edi`                |
| `EBP`  | 标准栈帧建立 `push ebp; mov ebp, esp` |

### 特殊寄存器

| 寄存器                         | 规则                                      |
| ------------------------------ | ----------------------------------------- |
| `EFLAGS.DF`                    | 必须为 **0**（CLD 方向）。C 代码假定 DF=0 |
| `EFLAGS.IF`                    | 中断开关由调用者管理，函数不修改          |
| 段寄存器 (`CS/DS/ES/FS/GS/SS`) | C 代码不保证其值；ASM 代码需自行管理      |
| `ESP`                          | 栈指针必须 4 字节对齐，函数返回时必须恢复 |

### 示例：正确的寄存器保护

```asm
MyFunction PROC
    push  ebp
    mov   ebp, esp
    push  ebx               ; 保存 callee-save 寄存器
    push  esi
    push  edi

    ; ... 函数体，自由使用 eax/ecx/edx/ebx/esi/edi ...

    pop   edi               ; 恢复 callee-save 寄存器
    pop   esi
    pop   ebx
    pop   ebp
    ret
MyFunction ENDP
```

---

## 5. 16-bit ↔ 32-bit 边界规则

DP4G 同时包含 16-bit（实模式/V86）和 32-bit（保护模式）代码。跨边界交互必须遵循以下规则：

### 核心原则

> **禁止跨模式直接函数调用。** 所有 16-bit ↔ 32-bit 交互通过 L2 分发器进行模式切换。

### 数据传递方式

1. **共享控制块**: 在 16-bit 和 32-bit 均可见的内存区域中放置结构体
2. **寄存器传参**: 仅限简单的标量值（通过切换前后的寄存器快照）

### 共享控制块定义

C 侧定义（双方共享的头文件）：

```c
#pragma pack(push, 1)
typedef struct {
    u32  request_type;  /* 请求类型 */
    u32  param1;
    u32  param2;
    u32  result;
    u32  error_code;
} SHARED_CONTROL_BLOCK;
#pragma pack(pop)
```

ASM 侧按相同偏移访问：

```asm
; 假设 DS:EBX 指向 SHARED_CONTROL_BLOCK
mov   eax, [ebx]             ; +0: request_type
mov   ecx, [ebx+4]           ; +4: param1
mov   edx, [ebx+8]           ; +8: param2
; 写入结果:
mov   [ebx+12], eax          ; +12: result
mov   dword ptr [ebx+16], 0  ; +16: error_code
```

### 地址覆盖前缀

- 16-bit 代码通过 32-bit 偏移寻址 32-bit 数据时，需使用**地址覆盖前缀** (`67h`)
- 32-bit 代码访问 16-bit 段时，需确认段 **limit < 64KB**

---

## 6. C++ extern "C" 完整模板

所有 C++ 文件中暴露给 ASM/C 的函数，必须使用以下模板包裹：

```cpp
#ifndef __cplusplus
/* 纯 C 编译时不需要 extern "C" */
#endif

#ifdef __cplusplus
extern "C" {
#endif

/* === 对外接口声明 === */
void*     dp4g_malloc(unsigned long size);
void      dp4g_free(void* ptr);
int       dpmi_dispatch(unsigned short func, void* params);
void      mode_switch_pm(void);
void      mode_switch_rm(void);
unsigned  init_gdt(void);
void      init_idt(void);
void      init_paging(void);

#ifdef __cplusplus
}
#endif
```

---

## 7. 常见陷阱

| 陷阱               | 说明                                   | 解决方法                |
| ------------------ | -------------------------------------- | ----------------------- |
| 名称修饰不匹配     | C++ 函数名被修饰，ASM 找不到符号       | 所有接口用 `extern "C"` |
| 栈未对齐           | 参数个数不匹配导致 `add esp, N` 错误   | 仔细计算参数总字节数    |
| DF 未清零          | 串操作指令方向错误                     | 函数入口使用 `cld`      |
| callee-save 未恢复 | 返回后调用者状态被破坏                 | 严格遵守 push/pop 配对  |
| 跨模式直接 call    | CPU 异常或不可预期行为                 | 通过 L2 分发器切换      |
| 栈帧大小不匹配     | 16-bit 栈帧 16-bit 偏移 vs 32-bit 栈帧 | 切换前重建栈帧          |
