# DP4G 全局上下文

> **AI Agent 每次任务开始前必须读取本文档**，确保对项目背景、技术栈、架构和约束有基准认知。

---

## 一句话目标

DP4G（DOS Protect mode 4G）是一个运行在 16-bit 实模式 DOS 下的轻量级 **DPMI 0.9 服务器**，使 32-bit DPMI 客户端获得保护模式能力（4GB 线性地址空间）。

---

## 技术栈摘要

| 维度            | 选型                            | 备注                                      |
| --------------- | ------------------------------- | ----------------------------------------- |
| 编译器          | Open Watcom C/C++ 1.9           | `wcc` / `wcc386` / `wpp386`               |
| 汇编器          | `wasm`（Open Watcom Assembler） | MASM 兼容语法                             |
| 链接器          | `wlink`                         | 支持 OMF/COFF/ELF 输入；输出 DOS/LE/LX/PE |
| 语言标准        | C++98 / C89                     | 不使用 C++11 及以上特性                   |
| 对象文件格式    | OMF（Object Module Format）     | 16-bit 与 32-bit 混合                     |
| 链接模式        | MIXED1632（`wlink`）            | 仅适用于 OS/2 LX/LE 格式                  |
| CPU 最低要求    | 80386（32-bit 保护模式）        | 需 A20 Gate 启用                          |
| DPMI 版本       | 0.9（DPMI Specification 0.9）   | 约 51 个 function                         |
| 运行环境        | 纯 MS-DOS 6.x / FreeDOS         | 需 HIMEM.SYS 或兼容 XMS 驱动              |
| Executable 格式 | LX（DOS/32A 风格）              | 支持 32-bit flat model                    |

---

## 8 层架构速览

| 层号 | 名称        | 职责                                                   | 主语言          | 工具/备注                    |
| ---- | ----------- | ------------------------------------------------------ | --------------- | ---------------------------- |
| L0   | 实模式 Stub | DOS 入口加载、环境检测、A20 启用、分配 host 私有内存   | ASM (16-bit)    | `wasm`, raw real-mode        |
| L1   | 模式切换    | RM↔PM 切换机制、GDT/LDT 管理、A20 控制                 | ASM (16/32-bit) | 切换核心，极低延迟           |
| L2   | DPMI 分发   | Int 31h 分发路由、参数校验、carry flag 控制            | C / ASM         | 入口为 RM→PM，分发至各 group |
| L3   | 内存管理    | DPMI 0500h–0503h 内存分配、0600h 页锁定、XMS 桥接      | C++             | 基于 XMS/DPMI host           |
| L4   | 中断反射    | PM↔RM 中断/异常路由、Locked PM Stack 管理、Virtual IRQ | ASM (32-bit)    | 中断延迟关键                 |
| L5   | DOS 桥接    | Int 21h 调用翻译、DOS Transfer Buffer、参数转换        | C / ASM         | 自动 hook 翻译链             |
| L6   | 客户端加载  | DPMI 客户端加载、初始化、Int 2Fh 1687h 入口提供        | C++             | LX/LE 格式加载               |
| L7   | 工具链兼容  | Open Watcom 链接 stub、符号调试、wlink SYSTEM 配置     | 配置/脚本       | `wlink SYSTEM dos4g` 等      |

---

## 核心约束清单

1. **C++98 标准**：不使用 C++11 及以上任何特性（无 `auto`、无 `constexpr`、无 ranged-for）。
2. **wasm 255 字节符号限制**：所有符号名不得超过 255 bytes，避免 `wlink` 报错。
3. **MIXED1632 仅限 LX/LE**：16/32-bit 混合段必须使用 `wlink` 的 `FORMAT OS2 LX` 或 `LE` 格式。
4. **OMF 对象格式**：所有 `.obj` 必须为 OMF 格式输出，wcc/wasm 默认输出 OMF。
5. **锁定页要求**：中断/异常处理代码和数据必须常驻物理内存（locked），不可 swapped。
6. **RMCS 静态结构约束**：RMCS 是静态数据结构，所有 Call-Back 共用同一结构，重入时需独立 buffer。
7. **Locked PM Stack 容量**：仅 4KB，中断/异常嵌套超过 2-3 层有栈溢出风险。
8. **A20 Gate 必须启用**：进入保护模式前必须通过 XMS 显式启用 A20，否则访问 1MB 以上内存失败。
9. **检测已有 DPMI Host**：若已在 Windows 或其他 DPMI 环境下运行，必须降级为透传模式，不得双重 host。
10. **DPMI 0.9 兼容性**：所有未实现的 function 必须返回 `carry flag = 1`（AX=8001h），不得静默返回成功。

---

## 术语表

| 中文术语        | 英文术语                          | 说明                                       |
| --------------- | --------------------------------- | ------------------------------------------ |
| 保护模式        | Protected Mode                    | x86 CPU 的 32-bit 运行模式                 |
| 实模式          | Real Mode                         | x86 CPU 的 16-bit 传统模式，限制 1MB 寻址  |
| 虚拟 8086 模式  | Virtual 8086 Mode (V86)           | 在保护模式下运行实模式程序                 |
| 全局描述符表    | Global Descriptor Table (GDT)     | 系统中所有任务共享的段描述符表             |
| 局部描述符表    | Local Descriptor Table (LDT)      | 每个 DPMI 任务私有的段描述符表             |
| 选择子          | Selector                          | 指向 GDT/LDT 中描述符的 16-bit 索引        |
| 中断描述符表    | Interrupt Descriptor Table (IDT)  | 保护模式下的中断向量表                     |
| DPMI Host       | DPMI Host                         | 提供 DPMI 服务的底层程序                   |
| DPMI 客户端     | DPMI Client                       | 请求 DPMI 服务的 32-bit 应用程序           |
| RMCS            | Real Mode Call Structure          | 实模式调用参数结构（32 bytes）             |
| Call-Back       | RM Call-Back                      | PM 代码被 RM 代码调用的机制                |
| Locked Stack    | Locked PM Stack                   | 4KB 固定锁定的保护模式栈，首次中断自动切换 |
| Ring 0 Stack    | Ring 0 Stack                      | Host 私有的特权级 0 栈，Ring 3 不可见      |
| 虚拟中断状态    | Virtual Interrupt State           | DPMI 模拟的中断开关状态（0900h–0902h）     |
| A20 Gate        | A20 Gate                          | x86 第 21 条地址线的开关，影响 1MB+ 访问   |
| XMS             | Extended Memory Specification     | 扩展内存规范，由 HIMEM.SYS 实现            |
| EMS             | Expanded Memory Specification     | 扩展内存规范（页帧），较老                 |
| VCPI            | Virtual Control Program Interface | 虚拟控制程序接口，部分 DPMI Host 使用      |
| LX 格式         | LX Executable Format              | 32-bit DOS 扩展可执行格式（DOS/32A 使用）  |
| LE 格式         | LE Executable Format              | 32-bit Windows VxD 格式，DOS 也可用        |
| OMF             | Object Module Format              | Intel 对象模块格式，16/32-bit 混合支持     |
| FLAT 模型       | Flat Memory Model                 | 4GB 线性地址空间，单一 CS/DS/SS 选择子     |
| 分页            | Paging                            | 虚拟内存机制，4KB 页映射                   |
| 页锁定          | Page Lock                         | 将线性页面固定在物理内存，防止 swapped     |
| Demand Paging   | Demand Paging                     | 按需分页，页面可被换出到磁盘               |
| Transfer Buffer | DOS Transfer Buffer               | PM↔RM 数据交换用的中间缓冲区               |
| Stub            | Stub                              | DOS 可执行入口，负责加载和初始化 DPMI 环境 |
| MIXED1632       | MIXED1632 Linking                 | wlink 16/32-bit 对象混合链接模式           |
| 描述符          | Descriptor                        | 8 bytes，定义段的基地址、限长和属性        |
| Null 指针保护   | Null Pointer Protection           | 将地址 0 附近设为不可访问，捕获空指针错误  |
