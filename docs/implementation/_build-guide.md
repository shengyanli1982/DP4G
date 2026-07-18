# DP4G 构建系统指南

> 本文档是 DP4G 项目的构建系统参考。涵盖目录结构、wmake 规范、wlink 链接配置、调试/发布构建以及常见错误排查。

---

## 项目目录结构

```
DP4G/
├── docs/              # 文档（调研/架构/规格/实施指南/标准）
├── src/
│   ├── asm/           # ASM 源文件（wasm 汇编器）
│   │   ├── l0_stub.asm      # L0 实模式入口
│   │   ├── l1_switch.asm     # L1 模式切换
│   │   ├── l2_dispatch.asm   # L2 DPMI 分发
│   │   ├── l4_interrupt.asm  # L4 中断反射
│   │   └── l5_dosbridge.asm  # L5 DOS 桥接
│   ├── c16/           # 16-bit C 源文件（wcc 编译器）
│   │   └── l2_helper.c      # L2 辅助函数（16-bit 侧）
│   ├── c32/           # 32-bit C 源文件（wcc386 编译器）
│   │   ├── l3_memmgr.c      # L3 内存管理
│   │   └── l5_translate.c   # L5 段翻译
│   ├── cpp/           # C++ 源文件（wpp386，仅在需要 OO 抽象时使用）
│   │   ├── l6_loader.cpp    # L6 客户端加载器
│   │   └── l7_compat.cpp    # L7 工具链兼容
│   └── include/       # 公共头文件
│       ├── dp4g_types.h      # 公共类型定义
│       ├── dp4g_gdt.h        # GDT 相关
│       ├── dp4g_error.h      # 错误码定义
│       └── dp4g_asm.inc      # ASM 包含文件（宏/结构）
├── tests/
│   ├── unit/          # 单元测试
│   ├── integration/   # 集成测试
│   └── system/        # 系统测试（需在 DOS 或 DOSBox 运行）
├── build/             # 编译输出（.obj/.exe/.sym/.map）
├── tools/             # 构建辅助脚本
└── wmakefile          # 顶层构建文件
```

---

## 工具链速查

| 工具      | 用途              | 关键选项                                   |
| --------- | ----------------- | ------------------------------------------ |
| `wasm`    | 汇编器            | `.386P`, `-mf` (flat), `-fo` (OMF 输出)    |
| `wcc`     | 16-bit C 编译器   | `-ms` (small model), `-za` (packed struct) |
| `wcc386`  | 32-bit C 编译器   | `-mf` (flat model), `-za`                  |
| `wpp386`  | 32-bit C++ 编译器 | `-mf`, `-xs` (C++98 异常), `-za`           |
| `wlink`   | 链接器            | `FORMAT OS2 LX`, `OPTION MIXED1632`        |
| `wd`      | 调试器            | 支持符号调试                               |
| `wdisasm` | 反汇编器          | 调试辅助                                   |

---

## wmake 编写规范

### 基本语法

```makefile
# 变量定义（UPPER_CASE 命名）
ASM       = wasm
CC16      = wcc
CC32      = wcc386
CPP32     = wpp386
LINKER    = wlink
BUILDDIR  = build
SRCDIR    = src

# ASM 编译选项
ASMFLAGS  = -3 -mf -fo $(BUILDDIR)\$*.obj

# C 编译选项（16-bit）
C16FLAGS  = -ms -za -od -fo=$(BUILDDIR)\$*.obj

# C 编译选项（32-bit）
C32FLAGS  = -mf -za -od -fo=$(BUILDDIR)\$*.obj

# 规则格式：target: dependencies [TAB] commands
$(BUILDDIR)\l0_stub.obj: src\asm\l0_stub.asm
    $(ASM) $(ASMFLAGS) src\asm\l0_stub.asm
```

### 规则

- 变量命名使用 `UPPER_CASE`
- 规则格式：`target: dependencies` → TAB → `commands`
- 路径分隔符使用 `\`（DOS 风格）
- 所有 `.obj` 输出到 `build/` 目录
- 使用 `.SYMBOLIC` 声明伪目标

### 完整 wmakefile 模板

```makefile
# =========================================================
# DP4G - DPMI Server Build System
# Open Watcom 1.9 / wmake
# =========================================================

ASM       = wasm
CC16      = wcc
CC32      = wcc386
CPP32     = wpp386
LINKER    = wlink

BUILDDIR  = build
ASMDIR    = src\asm
C16DIR    = src\c16
C32DIR    = src\c32
CPPDIR    = src\cpp
INCDIR    = src\include

# --- 编译选项 ---
ASMFLAGS  = -3 -mf
C16FLAGS  = -ms -za -od -i=$(INCDIR)
C32FLAGS  = -mf -za -od -i=$(INCDIR)
CPPFLAGS  = -mf -za -od -xs -i=$(INCDIR)

# --- 调试/发布切换 ---
!ifdef DEBUG
ASMFLAGS  += -d2
C16FLAGS  += -d2
C32FLAGS  += -d2
CPPFLAGS  += -d2
LNKOPT    = option symfile=$(BUILDDIR)\dp4g.sym
!else
C16FLAGS  += -ox
C32FLAGS  += -ox
CPPFLAGS  += -ox
LNKOPT    =
!endif

# --- 目标列表 ---
OBJECTS = &
    $(BUILDDIR)\l0_stub.obj &
    $(BUILDDIR)\l1_switch.obj &
    $(BUILDDIR)\l2_dispatch.obj &
    $(BUILDDIR)\l2_helper.obj &
    $(BUILDDIR)\l3_memmgr.obj &
    $(BUILDDIR)\l4_interrupt.obj &
    $(BUILDDIR)\l5_dosbridge.obj &
    $(BUILDDIR)\l5_translate.obj &
    $(BUILDDIR)\l6_loader.obj &
    $(BUILDDIR)\l7_compat.obj

# --- 顶层目标 ---
all: $(BUILDDIR)\dp4g.exe .SYMBOLIC

$(BUILDDIR)\dp4g.exe: $(OBJECTS)
    $(LINKER) @dp4g.lnk $(LNKOPT)

# --- ASM 源文件 ---
$(BUILDDIR)\l0_stub.obj: $(ASMDIR)\l0_stub.asm $(INCDIR)\dp4g_asm.inc
    $(ASM) $(ASMFLAGS) -fo=$@ $(ASMDIR)\l0_stub.asm

$(BUILDDIR)\l1_switch.obj: $(ASMDIR)\l1_switch.asm $(INCDIR)\dp4g_asm.inc
    $(ASM) $(ASMFLAGS) -fo=$@ $(ASMDIR)\l1_switch.asm

$(BUILDDIR)\l2_dispatch.obj: $(ASMDIR)\l2_dispatch.asm $(INCDIR)\dp4g_asm.inc
    $(ASM) $(ASMFLAGS) -fo=$@ $(ASMDIR)\l2_dispatch.asm

$(BUILDDIR)\l4_interrupt.obj: $(ASMDIR)\l4_interrupt.asm $(INCDIR)\dp4g_asm.inc
    $(ASM) $(ASMFLAGS) -fo=$@ $(ASMDIR)\l4_interrupt.asm

$(BUILDDIR)\l5_dosbridge.obj: $(ASMDIR)\l5_dosbridge.asm $(INCDIR)\dp4g_asm.inc
    $(ASM) $(ASMFLAGS) -fo=$@ $(ASMDIR)\l5_dosbridge.asm

# --- 16-bit C 源文件 ---
$(BUILDDIR)\l2_helper.obj: $(C16DIR)\l2_helper.c $(INCDIR)\dp4g_types.h
    $(CC16) $(C16FLAGS) -fo=$@ $(C16DIR)\l2_helper.c

# --- 32-bit C 源文件 ---
$(BUILDDIR)\l3_memmgr.obj: $(C32DIR)\l3_memmgr.c $(INCDIR)\dp4g_types.h
    $(CC32) $(C32FLAGS) -fo=$@ $(C32DIR)\l3_memmgr.c

$(BUILDDIR)\l5_translate.obj: $(C32DIR)\l5_translate.c $(INCDIR)\dp4g_types.h
    $(CC32) $(C32FLAGS) -fo=$@ $(C32DIR)\l5_translate.c

# --- 32-bit C++ 源文件 ---
$(BUILDDIR)\l6_loader.obj: $(CPPDIR)\l6_loader.cpp $(INCDIR)\dp4g_types.h
    $(CPP32) $(CPPFLAGS) -fo=$@ $(CPPDIR)\l6_loader.cpp

$(BUILDDIR)\l7_compat.obj: $(CPPDIR)\l7_compat.cpp $(INCDIR)\dp4g_types.h
    $(CPP32) $(CPPFLAGS) -fo=$@ $(CPPDIR)\l7_compat.cpp

# --- 清理 ---
clean: .SYMBOLIC
    del $(BUILDDIR)\*.obj
    del $(BUILDDIR)\dp4g.exe
    del $(BUILDDIR)\dp4g.sym
    del $(BUILDDIR)\dp4g.map
```

---

## wlink 链接脚本

### 链接脚本文件 (`dp4g.lnk`)

```
# DP4G DPMI Server - wlink 链接脚本
# 输出格式: OS/2 LX（支持 MIXED1632）
format os2 lx
option mixed1632
option map=$(BUILDDIR)\dp4g.map
option symfile=$(BUILDDIR)\dp4g.sym
option stub=build\dp4g_stub.exe

# --- 对象文件（按层顺序） ---
file build\l0_stub.obj
file build\l1_switch.obj
file build\l2_dispatch.obj
file build\l2_helper.obj
file build\l3_memmgr.obj
file build\l4_interrupt.obj
file build\l5_dosbridge.obj
file build\l5_translate.obj
file build\l6_loader.obj
file build\l7_compat.obj

# --- 输出文件 ---
name build\dp4g.exe
```

### 链接选项说明

| 选项                    | 作用                                               |
| ----------------------- | -------------------------------------------------- |
| `format os2 lx`         | 输出 LX 可执行格式（DOS/32A 风格），支持 32-bit 段 |
| `option mixed1632`      | 允许 16-bit 和 32-bit 对象混合链接                 |
| `option stub=<file>`    | 指定 DOS MZ stub 加载器                            |
| `option symfile=<file>` | 生成符号文件（调试用）                             |
| `option map=<file>`     | 生成内存映射文件                                   |

### 段声明参考

```asm
; 16-bit 代码段
_TEXT16  SEGMENT BYTE PUBLIC USE16 'CODE'
_TEXT16  ENDS

; 32-bit 代码段
_TEXT32  SEGMENT PARA PUBLIC USE32 'CODE'
_TEXT32  ENDS

; 32-bit 数据段
_DATA    SEGMENT PARA PUBLIC USE32 'DATA'
_DATA    ENDS

; BSS（未初始化数据）
_BSS     SEGMENT PARA PUBLIC USE32 'BSS'
_BSS     ENDS
```

---

## 调试构建 vs 发布构建

### 调试构建

```bash
# 启用调试符号和调试信息
wmake DEBUG=1

# 效果：
# - ASM: -d2 调试信息
# - C/C++: -d2 调试信息
# - wlink: option symfile 生成符号文件
# - 无优化（保留变量和流程）
```

### 发布构建

```bash
# 默认（无 DEBUG 变量）
wmake

# 效果：
# - C/C++: -ox 最大优化
# - wlink: 无 symfile
# - ASM: 无调试符号
# - 最小代码体积
```

### 混合调试

```bash
# 仅对特定层启用调试
wmake C32FLAGS="-mf -za -d2 -i=src\include"
```

---

## 编译流程

```
源文件 → 编译 → OMF .obj → wlink → LX .exe
  │                                │
  │  wasm → .obj (ASM)            │
  │  wcc  → .obj (16-bit C)      │
  │  wcc386 → .obj (32-bit C)    │
  │  wpp386 → .obj (32-bit C++)  │
  │                                │
  └─── 全部 OMF 格式 ─────────────┘
```

### 完整构建命令

```bash
# 1. 确保 build 目录存在
mkdir build

# 2. 编译所有源文件
wmake all

# 3. 或分步编译
wasm -3 -mf -d2 -fo=build\l0_stub.obj src\asm\l0_stub.asm
wcc386 -mf -za -d2 -i=src\include -fo=build\l3_memmgr.obj src\c32\l3_memmgr.c

# 4. 链接
wlink @dp4g.lnk

# 5. 运行（DOSBox 或真机 DOS）
dosbox build\dp4g.exe
```

---

## ASM 与 C/C++ 混合编程规范

### 调用约定

| 方向            | 约定         | 语法                              |
| --------------- | ------------ | --------------------------------- |
| ASM→C           | `__cdecl`    | wasm: `EXTERN _funcname:PROC`     |
| C→ASM           | `extern "C"` | `extern "C" void asm_func(void);` |
| ASM→ASM（同段） | 直接 `CALL`  | `call target_label`               |
| ASM→ASM（跨段） | 远调用       | `call far ptr segment:offset`     |

### 符号名规则

| 语言      | 导出符号        | wasm 引用            | C 引用                       |
| --------- | --------------- | -------------------- | ---------------------------- |
| wasm 导出 | `PUBLIC sym`    | `sym`                | `extern "C" void sym(void);` |
| C 导出    | 自动加 `_` 前缀 | `EXTERN _sym:PROC`   | 直接使用                     |
| C++ 导出  | 名称修饰        | 需 `extern "C"` 包裹 | 需 `extern "C"` 包裹         |

### 寄存器保护约定（\_\_cdecl）

| 寄存器             | 调用者保存             | 被调用者保存 |
| ------------------ | ---------------------- | ------------ |
| EAX, ECX, EDX      | 调用者保存             | 可被修改     |
| EBX, ESI, EDI, EBP | —                      | 被调用者保存 |
| ESP                | —                      | 被调用者维护 |
| 段寄存器           | 被调用者保存（DS, ES） | —            |

---

## 常见错误排查

### unresolved external（未解析的外部符号）

**原因**：符号在编译/链接时未找到定义。

```
Error! E2028: _my_function is an undefined reference
```

**排查步骤**：

1. 检查函数是否在源文件中定义（不是只声明）
2. ASM→C：确认 wasm 中 `EXTERN` 名称加了 `_` 前缀（`__cdecl` 惯例）
3. C→ASM：确认 C 侧使用 `extern "C"` 声明（防止 C++ 名称修饰）
4. 检查 `.obj` 文件是否包含在 `wlink` 输入中

### segment not allowed（段属性不匹配）

**原因**：16-bit 代码引用 32-bit 段，或反之。

```
Warning(17): segment '_TEXT32' is a 32-bit segment
```

**排查步骤**：

1. 确认段声明中 `USE16` / `USE32` 正确
2. `wlink` 必须指定 `option mixed1632`
3. 跨段引用需通过 far pointer 或切换机制

### invalid fixup（重定位错误）

**原因**：远近指针混用，或地址计算超出段范围。

```
Error: invalid fixup at offset 0x1234
```

**排查步骤**：

1. 16-bit 代码中不得使用 32-bit 偏移
2. 32-bit flat model 中指针为 `DWORD`，16-bit 中为 `WORD`
3. 检查 GDT 描述符中的 base/limit 字段宽度匹配

### stack overflow in protected mode

**原因**：Locked PM Stack 仅 4KB，中断嵌套过深。

**排查步骤**：

1. 检查重入计数是否超过 3
2. 中断 handler 中是否有大量局部变量
3. 考虑增加 Locked Stack 大小（需同时更新 `l4_interrupt.asm` 中的定义）

### A20 gate 未能启用

**表现**：访问 1MB 以上地址返回错误数据或 wrap-around。

**排查步骤**：

1. 确认 `l0_stub.asm` 中 A20 启用流程已执行
2. 检查 A20 验证代码（写入高地址 → 读回验证）
3. 在 DOSBox 中 A20 通常自动启用，真机需硬件配合

---

## 构建验证 Checklist

每次构建后执行以下验证：

- [ ] `wmake all` 无错误（warning 需审查）
- [ ] `build\dp4g.exe` 文件大小合理（预期 < 128KB）
- [ ] `build\dp4g.map` 中段地址无重叠
- [ ] 在 DOSBox 中加载成功，无 crash
- [ ] 调试构建：`build\dp4g.sym` 已生成
- [ ] 所有层的单元测试通过（`tests/unit/`）
