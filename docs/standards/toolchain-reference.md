# Open Watcom 1.9 工具链命令参考

> 本文档汇总 DP4G 项目使用的 Open Watcom 1.9 工具链常用命令与选项。

---

## 1. wasm — 汇编器

### 基本用法

```
wasm source.asm [options]
```

### 常用选项

| 选项       | 说明                                 |
| ---------- | ------------------------------------ |
| `-d1`      | 生成行号调试信息                     |
| `-d2`      | 生成完整调试信息                     |
| `-zcm`     | TASM IDEAL 模式（兼容 Borland 语法） |
| `-i=dir`   | 添加 include 搜索路径                |
| `-fo=file` | 指定输出目标文件名                   |
| `-w=x`     | 设置警告级别                         |

### 常用汇编指令

| 指令                | 说明                     |
| ------------------- | ------------------------ |
| `.386P`             | 启用 386 特权指令集      |
| `.MODEL FLAT`       | 32-bit 平坦内存模型      |
| `.MODEL FLAT, C`    | 平坦模型 + C 调用约定    |
| `.CODE` / `.DATA`   | 代码段 / 数据段声明      |
| `PUBLIC` / `EXTERN` | 符号导出 / 导入          |
| `PROC` / `ENDP`     | 过程定义（必须配对）     |
| `EQU`               | 常量定义                 |
| `DB` / `DW` / `DD`  | 数据定义（字节/字/双字） |
| `DUP`               | 重复数据分配             |

### 示例

```bash
wasm l0_stub.asm -d2 -i=../include -fo=l0_stub.obj
```

---

## 2. wcc — 16-bit C 编译器

### 基本用法

```
wcc source.c [options]
```

### 常用选项

| 选项       | 说明                                 |
| ---------- | ------------------------------------ |
| `-d2`      | 生成调试信息                         |
| `-ms`      | 小内存模型（Small）                  |
| `-ml`      | 大内存模型（Large）— 16-bit 代码推荐 |
| `-ox`      | 优化目标：执行速度                   |
| `-os`      | 优化目标：代码大小                   |
| `-j`       | 启用跳转表优化                       |
| `-w=x`     | 警告级别                             |
| `-i=dir`   | include 搜索路径                     |
| `-fo=file` | 指定输出目标文件名                   |

### 示例

```bash
wcc dpmi_dispatch.c -d2 -ml -i=include -fo=dpmi_dispatch.obj
```

---

## 3. wcc386 — 32-bit C 编译器

### 基本用法

```
wcc386 source.c [options]
```

### 常用选项

| 选项       | 说明                              |
| ---------- | --------------------------------- |
| `-d2`      | 生成调试信息                      |
| `-mf`      | 平坦内存模型（Flat）— 32-bit 标准 |
| `-ox`      | 优化目标：执行速度                |
| `-os`      | 优化目标：代码大小                |
| `-zp=n`    | 结构体对齐（n=1/2/4/8/16 字节）   |
| `-5s`      | Pentium 指令优化（⚠️ 见下方警告） |
| `-fpi`     | 内置浮点运算                      |
| `-w=x`     | 警告级别                          |
| `-i=dir`   | include 搜索路径                  |
| `-fo=file` | 指定输出目标文件名                |

> ⚠️ **兼容性警告**: `-5s` 启用 Pentium 优化指令（如 `CPUID`、`RDTSC` 等），在 80386/80486 上可能导致 #UD 异常。目标为 386 时应使用 `-3s` 或默认优化等级，不要使用 `-5s`。

### 示例

```bash
wcc386 mem_manager.c -d2 -mf -ox -zp=4 -fo=mem_manager.obj
```

---

## 4. wpp / wpp386 — C++ 编译器

与 `wcc` / `wcc386` 选项兼容，额外支持以下关键选项：

| 选项  | 说明               | 重要性               |
| ----- | ------------------ | -------------------- |
| `-xs` | **关闭异常支持**   | 系统代码**必须**使用 |
| `-za` | 严格 ANSI C++ 合规 | 建议使用             |
| `-xd` | 关闭 RTTI          | 建议使用             |

### 示例

```bash
wpp386 client_loader.cpp -d2 -mf -xs -xd -fo=client_loader.obj
```

> **注意**: OW 1.9 对 C++98 标准的支持不完整。使用前须确认目标特性在编译器版本中可用，参见 [cpp98-constraints.md](./cpp98-constraints.md)。

---

## 5. wlink — 链接器

### 基本用法

```
wlink [options]
```

### 输出格式

| 格式            | 说明                   | 用途           |
| --------------- | ---------------------- | -------------- |
| `format dos mz` | DOS MZ 可执行文件      | 纯 DOS 程序    |
| `format os2 le` | LE (Linear Executable) | DOS/4GW 扩展器 |
| `format os2 lx` | LX (Linear eXtended)   | 32-bit 线性可执行格式（DP4G 选用） |

### 关键选项

| 选项                      | 说明                      |
| ------------------------- | ------------------------- |
| `option mixed1632`        | 启用 16/32-bit 段混合链接 |
| `option stub=xxx.exe`     | 指定 DOS stub 程序        |
| `option symfile=filename` | 将调试符号输出到独立文件  |
| `system dos4g`            | DOS/4GW 预设配置          |
| `system dos32a`           | DOS/32A 预设配置          |
| `system causeway`         | CauseWay 预设配置         |
| `system pmodew`           | PMODE/W 预设配置          |
| `file *.obj`              | 输入目标文件              |
| `library xxx.lib`         | 链接静态库                |
| `name output.exe`         | 输出文件名                |

### DP4G 典型链接配置

DP4G 使用 LX 格式 + 16/32-bit 混合段：

```
wlink format os2 lx ^
      option mixed1632 ^
      option stub=dp4g_stub.exe ^
      option symfile=dp4g.sym ^
      file l0_stub.obj ^
      file dpmi_dispatch.obj ^
      file mem_manager.obj ^
      file client_loader.obj ^
      name dp4g.exe
```

> `^` 为 Windows 命令行续行符。在 Unix shell 中使用 `\`。

---

## 6. wd — 调试器

### 启动方式

```
wd executable.exe
```

### 常用快捷键

| 快捷键     | 功能                  |
| ---------- | --------------------- |
| `F5`       | 运行 / 继续           |
| `F7`       | 单步进入（Step Into） |
| `F8`       | 单步跳过（Step Over） |
| `F9`       | 设置 / 清除断点       |
| `Shift+F5` | 重启程序              |
| `Alt+F1`   | 查看帮助              |
| `Alt+F4`   | 退出调试器            |

---

## 7. wmake — 构建工具

### 基本用法

```
wmake [options] [target]
```

### 常用选项

| 选项      | 说明                   |
| --------- | ---------------------- |
| `-h`      | 显示帮助               |
| `-f=file` | 指定 makefile 文件名   |
| `-u`      | 忽略宏定义中的尾随空格 |

DP4G 项目使用 `wmake` 驱动增量构建，makefile 中通过 `.c`/`.asm` → `.obj` 规则和依赖 `.h` 文件实现自动重编译。

---

## 8. 典型全链路编译示例

以下是 DP4G 从源文件到可执行文件的完整编译流程：

```bash
# 1. 汇编 ASM 源文件 (16-bit stub)
wasm l0_stub.asm -d2 -i=../include -fo=l0_stub.obj

# 2. 编译 16-bit C 源文件 (DPMI 分发器)
wcc dpmi_dispatch.c -d2 -ml -i=include -fo=dpmi_dispatch.obj

# 3. 编译 32-bit C 源文件 (内存管理器)
wcc386 mem_manager.c -d2 -mf -ox -zp=4 -fo=mem_manager.obj

# 4. 编译 32-bit C++ 源文件 (客户端加载器)
wpp386 client_loader.cpp -d2 -mf -xs -xd -fo=client_loader.obj

# 5. 链接为 LX 可执行文件
wlink format os2 lx ^
      option mixed1632 ^
      option stub=dp4g_stub.exe ^
      option symfile=dp4g.sym ^
      file l0_stub.obj ^
      file dpmi_dispatch.obj ^
      file mem_manager.obj ^
      file client_loader.obj ^
      name dp4g.exe
```

### Makefile 风格要点

- 使用 `wmake`（Watcom Make）构建
- 每个 `.c` / `.asm` 文件为独立编译单元
- 依赖关系通过 `.h` 文件追踪
- `clean` 目标删除所有 `.obj` 和输出文件
