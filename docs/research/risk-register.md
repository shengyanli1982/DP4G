# DP4G 技术风险登记簿

> 本文档登记 DP4G 项目中已识别的技术风险，按严重度分级，并为每条风险明确影响范围、缓解策略和来源依据。  
> 风险 ID 格式：`R-xx`，更新频率：随项目里程碑评审时更新。

---

## 风险汇总

| ID   | 风险名称                                  | 严重度   | 影响层  | 状态 |
| ---- | ----------------------------------------- | -------- | ------- | ---- |
| R-01 | A20 Gate 管理竞态条件                     | 🔴 严重  | L0 / L1 | 开放 |
| R-02 | 中断/异常嵌套 Locked PM Stack 溢出（4KB） | 🔴 严重  | L4      | 开放 |
| R-03 | Descriptor 泄漏 / LDT 耗尽                | 🟡 中    | L2 / L3 | 开放 |
| R-04 | cli/sti #GP 模拟性能开销（≥300 clocks）   | 🟠 中-高 | L2 / L4 | 开放 |
| R-05 | RMCS 重入安全（静态结构被覆盖）           | 🔴 严重  | L4      | 开放 |
| R-06 | Windows DPMI Host 共存冲突                | 🔴 严重  | L0 / L2 | 开放 |
| R-07 | RM 区域 Pageable 退出未清理               | 🔴 严重  | L3      | 开放 |
| R-08 | Open Watcom 1.9 16/32-bit 混合开发限制    | 🟠 中-高 | 全局    | 开放 |

---

## 风险详情

### R-01：A20 Gate 管理竞态条件

**严重度**：🔴 严重  
**影响层**：L0（实模式 Stub）/ L1（模式切换）  
**发生概率**：中

#### 风险描述

A20 Gate（第 21 条地址线）是访问 1MB 以上物理内存的前提。若 A20 在进入保护模式前未正确启用，所有 >1MB 的物理内存访问将发生 wrap-around（地址回绕到 0–1MB 范围），导致数据损坏或静默错误。

在多任务环境下，其他 TSR 或驱动可能在 DP4G 初始化期间改变 A20 状态，产生竞态条件。

#### 影响分析

- 进入保护模式后，GDT/LDT 分配失败（>1MB）
- LDT 描述符基地址错误，导致客户端访问非预期内存
- 最坏情况：数据损坏、系统不稳定、无法诊断的随机异常

#### 影响范围

L0 实模式 Stub 初始化阶段、L1 模式切换逻辑、内存探测过程。

#### 缓解策略

1. **进 PM 前强制启用 A20**：通过 XMS（`Int 2Fh` `AX=4300h` 检测，`AH=05h` 启用）显式启用，不依赖当前状态
2. **验证 A20 已启用**：启用后写入 >1MB 地址，读取并与 <1MB 地址对比，确认无 wrap-around
3. **检查 DPMI 0400h flags bit 1**：若 bit 1 = 1，表示 host 可自行控制 A20，DP4G 无需主动管理
4. **A20 状态快照**：在模式切换前记录 A20 状态，退出时恢复，避免影响其他 TSR

#### 来源引用

- DPMI 0.9 规范 §A20 Gate Management
- DP4G 架构设计文档（L0/L1 初始化流程）
- HIMEM.SYS A20 control 技术文档

---

### R-02：中断/异常嵌套 Locked PM Stack 溢出（4KB）

**严重度**：🔴 严重  
**影响层**：L4（中断反射）  
**发生概率**：中

#### 风险描述

DPMI 规范要求 Locked PM Stack 大小为 4KB，且**仅在首次硬件中断/异常时自动切换**，后续嵌套中断不切换栈。若中断处理代码占用栈空间过大，或嵌套层数超过 2–3 层，将导致 4KB Locked PM Stack 溢出，破坏相邻内存或触发 `#SS`（Stack Segment Fault）。

#### 影响分析

- 栈溢出导致相邻内存数据损坏（难以诊断）
- `#SS` 异常触发时，若 `#SS` handler 也在同一 Locked PM Stack 上，形成 double fault（`#DF`）
- 最坏情况：三重异常（Double Fault → system crash），需要硬件复位

#### 影响范围

所有硬件中断 handler、异常 handler（`#GP`、`#PF`、`#NP`）、以及通过 RMCS 的 Call-Back 调用链。

#### 缓解策略

1. **栈 Canary / 水位标记**：在 Locked PM Stack 底部写入特定标记值（如 `0xDEADBEEF`），每次中断入口检测标记是否被覆盖
2. **限制最大嵌套层数**：在 host 中维护当前嵌套深度计数器，超过 3 层时拒绝切换（直接 fallthrough 到 RM）
3. **中断处理代码最小化**：中断 handler 仅做最小工作（保存状态、切换栈、调度实际处理），不在 4KB 栈上执行复杂逻辑
4. **所有中断代码/数据强制锁定**：确保中断相关代码始终在物理内存中，避免因分页导致额外栈操作
5. **栈用量审计**：静态分析各中断 handler 的最大栈消耗，确保单层不超过 1.2KB（预留安全裕量）

#### 来源引用

- DPMI 0.9 规范 §Four Stacks Model
- DOS/4GW 中断处理实现（bi-modal 优化，减少栈深度）
- DP4G 架构设计文档（L4 中断反射）

---

### R-03：Descriptor 泄漏 / LDT 耗尽

**严重度**：🟡 中  
**影响层**：L2（DPMI 分发）/ L3（内存管理）  
**发生概率**：低-中

#### 风险描述

LDT 中分配的描述符（selector）数量有限（编译期可配上限 256 条，`LDT_POOL_SIZE`）。若客户端分配描述符后未释放（DPMI `0001h` Free LDT Descriptor），或 host 内部管理逻辑未正确处理泄漏，LDT 将逐渐耗尽，导致后续分配失败（`0000h` 返回 carry）。

#### 影响分析

- LDT 耗尽后，客户端无法分配新内存块（`0501h` 依赖 `0000h`）
- 客户端功能逐渐降级，难以定位原因（描述符泄漏无明显错误信号）
- 最终导致客户端程序无法继续运行

#### 影响范围

客户端内存分配（DPMI `0501h`）、DOS 内存块分配（`0100h`）、描述符缓存（`0002h`）。

#### 缓解策略

1. **使用计数审计**：在 host 中维护描述符分配/释放计数器，记录当前已分配数量，检测泄漏
2. **80% 阈值警告**：当使用率达到 LDT 上限的 80% 时，输出警告日志（通过 DOS 控制台或 debug 输出）
3. **0002h Descriptor 缓存**：Segment to Descriptor（`0002h`）创建的描述符缓存，避免重复创建同一 RM 段的描述符
4. **Task teardown 清理**：客户端终止时（Int 21h `AH=4Ch`），host 强制释放该客户端所有 LDT 描述符
5. **Debug 模式泄漏检测**：在开发构建中启用描述符泄漏检测，退出时报告未释放的描述符数量和来源

#### 来源引用

- DPMI 0.9 规范 Group 0x00（LDT Descriptor Management）
- DOS/32A 内存管理实现（描述符池管理）

---

### R-04：cli/sti #GP 模拟性能开销（≥300 clocks）

**严重度**：🟠 中-高  
**影响层**：L2（DPMI 分发）/ L4（中断反射）  
**发生概率**：高（频繁使用 cli/sti 的客户端）

#### 风险描述

DPMI 客户端执行 `cli` / `sti` 指令时，因特权等级限制（客户端运行在 Ring 3），触发 `#GP`（General Protection Fault）。Host 捕获 `#GP` 并模拟 cli/sti 行为（修改虚拟中断状态），但每次 `#GP` 触发开销 ≥ 300 CPU clocks。

若客户端在中断密集场景（如音频处理、实时控制）中频繁使用 cli/sti，性能将急剧下降。

#### 影响分析

- 每次 cli/sti 额外开销 ≥ 300 clocks（相对直接执行仅 ~5 clocks）
- 在中断频率 1000Hz 的场景下，每秒额外消耗约 300,000 clocks（0.3M cycles）
- 在实时音频（44.1kHz 采样率）场景下，cli/sti 模拟可能引入可感知的延迟抖动

#### 影响范围

所有在 PM 下频繁使用 cli/sti 的 DPMI 客户端，特别是音频处理、游戏循环、实时控制程序。

#### 缓解策略

1. **最小化 #GP 处理路径**：Host 的 `#GP` handler 中，先快速判断故障原因是 cli/sti（检查 RM CS:EIP 处指令码），若是则走快速路径，否则转标准处理
2. **区分 cli 和 sti**：cli 需禁用虚拟中断（修改虚拟 IRQ state 为 0），sti 需启用（设置为 1），两者路径略有不同，避免统一处理逻辑带来的额外分支开销
3. **文档建议使用 0900h–0902h**：在 DP4G 开发者文档中明确建议客户端使用 DPMI `0900h` / `0901h` / `0902h` 替代 cli/sti，从根本上避免 `#GP` 开销
4. **性能计数器**：在 Debug 构建中统计 cli/sti `#GP` 触发次数，帮助客户端开发者识别性能热点

#### 来源引用

- DPMI 0.9 规范 Group 0x09（Virtual Interrupt State）
- 各 DPMI host 的 cli/sti 模拟性能基准

---

### R-05：RMCS 重入安全（静态结构被覆盖）

**严重度**：🔴 严重  
**影响层**：L4（中断反射）  
**发生概率**：中

#### 风险描述

DPMI 规范规定 RMCS（Real Mode Call Structure）为**静态结构**，所有 Call-Back（DPMI `0303h`）共用同一 RMCS。若同一 Call-Back 被重入（例如：RM 代码调用 PM call-back，PM 代码又触发 RM 调用，再次进入同一 call-back），RMCS 内容将被覆盖，导致外层调用恢复时读取错误参数。

#### 影响分析

- 重入时 RMCS 寄存器字段（EAX/EBX/ECX/EDX 等）被覆盖，外层返回时数据错误
- RMCS 中的 `CS:IP` 被覆盖，导致外层调用恢复到错误地址
- 最坏情况：程序跳转到错误地址，触发 `#GP` 或 `#PF`，难以诊断

#### 影响范围

DPMI `0300h`（Simulate RM Interrupt）、`0301h` / `0302h`（Call RM Procedure）、`0303h`（Allocate RM Call-Back）的全部执行路径。

#### 缓解策略

1. **每个 Call-Back 独立 RMCS Buffer**：在 Allocate RM Call-Back（`0303h`）时，为每个 call-back 分配独立的 RMCS buffer（32 bytes），而非共用静态 RMCS
2. **栈式 RMCS 管理**：维护 RMCS 使用栈，每次进入 call-back 时压入新 buffer，返回时弹出恢复
3. **重入检测与拒绝**：在 call-back 入口处检测当前是否已有活跃 call-back，若发生重入则拒绝执行（返回错误）或输出警告
4. **文档警告**：在 DP4G 客户端文档中明确说明 RMCS 重入风险，建议客户端在 call-back 中避免触发 RM 调用

#### 来源引用

- DPMI 0.9 规范 §RMCS（Real Mode Call Structure）
- DPMI 0.9 规范 Group 0x03（Translation Services）
- DOS/4GW call-back 实现（如何处理重入）

---

### R-06：Windows DPMI Host 共存冲突

**严重度**：🔴 严重  
**影响层**：L0（实模式 Stub）/ L2（DPMI 分发）  
**发生概率**：高（在 Windows DOS box 下运行时几乎必然触发）

#### 风险描述

若 DP4G 在 Windows（或已安装其他 DPMI host 的 DOS 环境）下运行，系统中已存在 DPMI host。DP4G 若未检测到已有 host 并强制成为新的 host，将导致：

- 两个 DPMI host 同时管理 GDT/LDT，描述符空间冲突
- 中断向量争夺（Int 31h handler 冲突）
- 模式切换混乱，系统可能崩溃

#### 影响分析

- 系统不稳定：DPMI 调用被错误的 host 处理，返回非法数据
- VM86 环境下的保护模式冲突，可能导致整个 DOS box 崩溃
- Windows 自身是 DPMI host，在 Windows 下运行 DP4G 几乎必然冲突

#### 影响范围

L0 初始化阶段、L2 DPMI 分发路由、Int 2Fh 入口检测逻辑。

#### 缓解策略

1. **检测已有 DPMI Host**：在 L0 初始化时，调用 Int 2Fh `AX=1687h`，若返回 AX≠0，表示已有 DPMI host 存在
2. **降级透传模式**：检测到已有 host 时，DP4G 不成为 host，而是将所有 DPMI 调用转发给现有 host（透传模式），自身只提供 stub 加载功能
3. **环境变量强制覆盖**：提供 `DP4G=FORCEHOST` 环境变量，允许高级用户强制 DP4G 成为 host（覆盖检测，风险自担）
4. **DOS/32A 优先检测模式参考**：参考 DOS/32A 的可配置检测优先级，DP4G 可允许用户选择检测顺序（DPMI → VCPI → XMS）

#### 来源引用

- DPMI 0.9 规范 §DPMI Host Detection（Int 2Fh AX=1687h）
- DOS/32A 初始化流程（可配置检测优先级）
- Windows DPMI 实现（Windows 3.x–9x 均为 DPMI host）

---

### R-07：RM 区域 Pageable 退出未清理

**严重度**：🔴 严重  
**影响层**：L3（内存管理）  
**发生概率**：低-中

#### 风险描述

DPMI `0602h`（Mark RM Region as Pageable）允许客户端将 RM 区域标记为可换出。若客户端在退出前（Int 21h `AH=4Ch`）未调用 `0603h`（Relock RM Region）将这些区域重新锁定并恢复，host 释放该客户端任务后，原 RM 区域仍处于 pageable 状态，导致：

- 其他程序访问同一 RM 区域时，可能触发错误的页换出/换入
- RM 区域内容与预期不符，导致数据损坏

#### 影响分析

- RM 区域残留 pageable 状态影响后续程序（特别是 TSR 或常驻驱动）
- 数据完整性受损，难以复现和诊断
- 在分页 host 下，可能导致 RM 区域被换出到磁盘，访问时性能极差

#### 影响范围

DPMI `0602h` / `0603h` 的生命周期管理、Int 21h `AH=4Ch` 退出清理逻辑。

#### 缓解策略

1. **跟踪链表**：Host 维护每个 DPMI 客户端的 RM pageable 区域跟踪链表，记录所有 `0602h` 标记的区域
2. **Int 21h `AH=4Ch` 自动 Relock**：在客户端退出时，host 遍历该客户端的跟踪链表，自动调用 `0603h` 将所有区域恢复为 locked 状态
3. **Task teardown 清理**：将上述自动 relock 纳入 task teardown 标准清理序列，确保无遗漏
4. **Debug 模式审计**：在开发构建中，退出时报告未清理的 pageable 区域数量，帮助客户端开发者修复资源泄漏

#### 来源引用

- DPMI 0.9 规范 Group 0x06（Page Locking）
- DOS/32A 资源清理实现（task teardown 流程）

---

### R-08：Open Watcom 1.9 16/32-bit 混合开发限制

**严重度**：🟠 中-高  
**影响层**：全局  
**发生概率**：中

#### 风险描述

Open Watcom 1.9 支持 16-bit 和 32-bit 对象混合链接（MIXED1632），但该模式有严格的格式限制：

- 仅适用于 OS/2 LX/LE 格式，不可用于 PE（Windows）或普通 MZ（DOS）输出
- wasm 符号名限制 255 bytes，大型 C++ 模板和命名空间可能超出此限制
- 16-bit 和 32-bit 代码段在同一程序中混合时，需严格区分段属性，错误属性导致链接失败

#### 影响分析

- 开发过程中频繁遇到链接错误（段属性不匹配），降低开发效率
- wasm 符号截断导致 `wlink` 报告"符号未定义"，难以定位根本原因
- 若选择错误的输出格式（如 PE），MIXED1632 模式完全失效

#### 影响范围

全项目范围，涉及所有模块（L0–L7）的构建与链接流程。

#### 缓解策略

1. **严格分离 16/32-bit 段和模块**：16-bit 代码（L0/L1）集中在独立的 ASM 模块中，32-bit 代码（L2–L7）集中在 C++ 模块中，避免在同一源文件中混合
2. **独立 Unit Test**：为 16-bit 模块和 32-bit 模块分别构建独立测试，避免混合链接错误难以隔离
3. **Symfile 调试分离**：使用 `wlink` 的 `SYMFILE` 选项生成独立符号文件，调试时按需加载，避免符号截断问题影响调试效率
4. **参考 DOS/32A 构建系统**：DOS/32A 同样使用 OW 工具链实现 16/32-bit 混合，其构建脚本（`bld/dos32a/` 下的 makefiles）是可靠参考
5. **符号名规范**：制定项目符号命名规范，所有符号不超过 200 bytes（预留 55 bytes 安全裕量），避免截断

#### 来源引用

- Open Watcom 1.9 Linker Reference（MIXED1632 选项）
- Open Watcom 1.9 Assembler Reference（wasm 符号名限制）
- DOS/32A 构建系统（open-watcom-v2，`bld/dos32a/`）

---

## 风险矩阵（可视化）

```
严重度 ↑
 严重 │  R-01  R-02  R-05  R-06  R-07
 高   │
 中-高│  R-04        R-08
 中   │        R-03
 低   │
      └──────────────────────────────→ 发生概率
        低   中   中-高   高
```

**红色象限**（严重 + 高概率）：R-06  
**橙色象限**（严重/中-高 + 中概率）：R-01, R-02, R-04, R-05, R-07, R-08  
**黄色象限**（中 + 低-中概率）：R-03

---

## 风险评审记录

| 评审时间 | 评审人        | 动作                     |
| -------- | ------------- | ------------------------ |
| 2026-01  | DP4G 架构评审 | 初始风险登记，8 条风险   |
| —        | —             | 待项目各里程碑评审时更新 |
