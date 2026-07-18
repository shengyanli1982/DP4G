# C89 / ASM 编码规范

> 适用于 DP4G 项目中所有 C89 源文件与 wasm 汇编源文件。

---

## 1. C89 编码风格

### 1.1 缩进与格式化

- **缩进**: 4 个空格，禁止 Tab 字符
- **行宽**: 软限制 80 字符，硬限制 120 字符
- **括号**: K&R 风格（`{` 在行尾）

```c
if (status == 0) {
    do_something();
} else {
    handle_error(status);
}
```

### 1.2 命名约定

| 类别       | 风格                     | 示例                                 |
| ---------- | ------------------------ | ------------------------------------ |
| 变量、函数 | `snake_case`             | `init_gdt`, `page_count`             |
| 宏、常量   | `UPPER_CASE`             | `MAX_DESCRIPTORS`, `PAGE_SIZE`       |
| typedef    | `_t` 后缀                | `dpmi_control_t`, `page_entry_t`     |
| 枚举成员   | `UPPER_CASE` 带模块前缀  | `MEM_STATUS_FREE`, `MEM_STATUS_USED` |
| 全局变量   | `g_` 前缀 + `snake_case` | `g_gdt_base`, `g_page_bitmap`        |

### 1.3 文件头模板

每个源文件必须包含以下头部注释：

```c
/*
 * file:        mem_manager.c
 * purpose:     32-bit 线性内存管理器 — 页级分配与释放
 * author:      <作者名>
 * date:        YYYY-MM-DD
 * copyright:   (c) <年份> DP4G Project. All rights reserved.
 */
```

### 1.4 函数规范

- 函数体**目标 <= 40 行**（不含注释和空行）；**超过 60 行必须拆分**
- 参数个数**不超过 6 个**；超过时使用结构体传参
- 函数声明与定义必须参数名一致
- 所有非 `static` 函数必须在头文件中声明

```c
/* 良好示范 */
static u16 alloc_descriptor(u32 base, u32 limit, u8 access)
{
    u16 sel;

    sel = find_free_gdt_slot();
    if (sel == 0) {
        return 0;
    }
    gdt[sel].base_lo   = (u16)(base & 0xFFFF);
    gdt[sel].base_mid  = (u8)((base >> 16) & 0xFF);
    gdt[sel].base_hi   = (u8)((base >> 24) & 0xFF);
    gdt[sel].limit    = (u16)(limit & 0xFFFF);
    gdt[sel].access   = access;
    return sel;
}
```

### 1.5 类型使用

使用项目定义的精确宽度类型（定义于 `include/types.h`）：

| 类型  | 含义         | 替代                  |
| ----- | ------------ | --------------------- |
| `u8`  | 无符号 8 位  | ~~unsigned char~~     |
| `u16` | 无符号 16 位 | ~~unsigned short~~    |
| `u32` | 无符号 32 位 | ~~unsigned int/long~~ |
| `s8`  | 有符号 8 位  | ~~signed char~~       |
| `s16` | 有符号 16 位 | ~~signed short~~      |
| `s32` | 有符号 32 位 | ~~signed int/long~~   |

仅在平台接口语义明确时使用 `int`/`short`（如 `main` 返回值）。

### 1.6 错误处理

- **返回值约定**: `0` = 成功，非 `0` = 错误码
- 错误码必须有命名常量定义
- **禁止**使用 `errno` 全局变量（C89 环境下不可靠）
- **禁止**使用 `setjmp`/`longjmp` 做常规错误处理

```c
#define ERR_NO_MEMORY    1
#define ERR_INVALID_SEL  2
#define ERR_BAD_PARAM    3

u16 alloc_descriptor(u32 base, u32 limit, u8 access);
/* 返回: selector(非0)表示成功, 0 表示失败 */
```

### 1.7 其他规则

- **魔法数字**: 必须用命名常量替代或注释标明来源
- **全局变量**: **禁止**，除非: (1) 硬件映射寄存器 (2) 模块间共享状态（须加 `g_` 前缀 + 注释说明）
- **指针**: 声明时必须初始化（赋 `0` 或有效地址），释放后立即置 `0`
- **C89 无 `NULL` 宏保证**: 使用 `0` 或 `(void*)0` 代替
- **变量声明**: 必须在块开头（C89 要求），不在语句中间

---

## 2. ASM (wasm) 编码风格

### 2.1 缩进与格式化

- **缩进**: 4 空格
- **标号**:
    - 局部标号: `.label`（以 `.` 开头）
    - 全局标号: `PascalCase`（如 `ModeSwitchPM`）
- **段声明**: 必须包含处理器指令和模型声明

```asm
.386P
.MODEL FLAT, C
```

### 2.2 注释规范

- 每行**关键指令**右侧加注释
- 函数入口处使用**块注释**说明：功能、输入、输出、副作用

```asm
; ================================================================
; EnableA20
;   功能: 通过键盘控制器启用 A20 地址线
;   输入: 无
;   输出: CF=0 成功, CF=1 超时失败
;   副作用: 修改端口 60h/64h
; ================================================================
EnableA20 PROC
    in    al, 64h          ; 读键盘控制器状态
    test  al, 2            ; 检查输入缓冲区满?
    jnz   .wait_input      ; 是则等待
    mov   al, 0D1h         ; 写输出寄存器命令
    out   64h, al
    ; ...
    ret
EnableA20 ENDP
```

### 2.3 命名与常量

| 类别       | 风格                           | 示例                       |
| ---------- | ------------------------------ | -------------------------- |
| 全局过程   | `PascalCase`                   | `InitGDT`, `SwitchToPM`    |
| 局部标号   | `.snake_case`                  | `.wait_loop`, `.copy_done` |
| 宏         | `UPPER_CASE`，参数 `%1 %2 ...` | `PUSH_REGS %1`             |
| 常量 (EQU) | `UPPER_CASE`                   | `GDT_SIZE EQU 256`         |
| 寄存器     | 全小写                         | `eax`, `ebx`, `ecx`        |

### 2.4 结构规范

- `PROC`/`ENDP` 必须**配对**
- `PUBLIC`/`EXTERN` 声明放在文件顶部
- `.CODE`/`.DATA` 段分开声明，不在代码段中混入数据

```asm
.386P
.MODEL FLAT, C

PUBLIC InitGDT
EXTERN g_gdt_base:DWORD

.DATA
    gdt_buffer  DB  GDT_SIZE DUP(0)

.CODE
InitGDT PROC
    ; ...
    ret
InitGDT ENDP

END
```

---

## 3. 文件组织

项目源文件按语言/位宽分目录组织：

```
src/
├── asm/          # ASM 源文件 (.asm) — 模式切换、GDT/IDT 操作
├── c16/          # 16-bit C 源文件 (.c) — RM 侧分发、stub
├── c32/          # 32-bit C 源文件 (.c) — 内存管理、中断处理
├── cpp/          # C++ 源文件 (.cpp) — 仅在明确需要 OO 时使用
└── include/      # 头文件 (.h)
    ├── types.h   # 基础类型定义 (u8/u16/u32/s8/s16/s32)
    ├── gdt.h     # GDT 相关结构与函数声明
    └── ...
```

### 头文件防护

所有头文件必须使用 include guard：

```c
#ifndef DP4G_GDT_H
#define DP4G_GDT_H

/* 声明 */

#endif /* DP4G_GDT_H */
```

### 文件命名

- C 源文件: `snake_case.c`
- ASM 源文件: `snake_case.asm`
- 头文件: `snake_case.h`
- 模块前缀标识归属（如 `dpmi_dispatch.c`, `mem_manager.c`）
