# DP4G MVP 范围与分阶段路线图

> **文档类型**: Reference + How-to Guide  
> **目标读者**: 项目经理、实施工程师、AI Agent  
> **状态**: draft

---

## 1. MVP 目标

**一句话**：在纯 DOS 环境下，DP4G 能够加载并运行至少一个实际的 32-bit DPMI 客户端程序。

### 1.1 成功标准

| 标准          | 说明                                        | 验收方法            |
| ------------- | ------------------------------------------- | ------------------- |
| DOS 启动      | 在 MS-DOS 6.x / FreeDOS 中直接运行 DP4G.EXE | 手动执行            |
| DPMI 服务响应 | 客户端 INT 31h 调用返回正确结果             | 测试客户端程序      |
| 内存分配      | 客户端能分配 1MB+ 线性内存                  | 测试程序验证        |
| 中断正常      | PM 下 INT 21h 和硬件中断正常工作            | 测试程序验证        |
| 客户端运行    | 至少 1 个实际 DPMI 客户端成功运行           | 手动执行+输出正确   |
| 干净退出      | 客户端退出后 DP4G 释放资源，恢复 DOS 环境   | 观察 DOS 提示符返回 |

---

## 2. MVP DPMI 服务子集

### 2.1 必须实现的服务（约 32 个 Int 31h 函数）

#### Group 0x00: 描述符管理（11 个函数）

| AX      | 功能                          | 说明                           | 优先级 |
| ------- | ----------------------------- | ------------------------------ | ------ |
| `0000h` | Allocate LDT Descriptor       | 分配一个 LDT 描述符            | P0     |
| `0001h` | Free Descriptor               | 释放描述符                     | P0     |
| `0002h` | Selector to Real Mode Segment | 实模式段地址查询               | P1     |
| `0003h` | Get Next Selector Increment   | 返回 selector 增量值（固定 8） | P0     |
| `0006h` | Get Segment Base Address      | 获取段基址                     | P0     |
| `0007h` | Set Segment Base Address      | 设置段基址                     | P0     |
| `0008h` | Set Segment Limit             | 设置段限长                     | P0     |
| `0009h` | Set Access Rights             | 设置访问权限                   | P0     |
| `000Ah` | Create CS Alias               | 创建代码段别名（数据到代码）   | P1     |
| `000Bh` | Get Descriptor                | 读取完整描述符                 | P1     |
| `000Ch` | Set Descriptor                | 写入完整描述符                 | P1     |

#### Group 0x01: 保护模式中断向量（6 个函数）

| AX      | 功能                           | 说明                 | 优先级 |
| ------- | ------------------------------ | -------------------- | ------ |
| `0200h` | Get Real Mode Interrupt Vector | 获取 RM 中断向量     | P0     |
| `0201h` | Set Real Mode Interrupt Vector | 设置 RM 中断向量     | P0     |
| `0202h` | Get PM Exception Handler       | 获取异常处理程序地址 | P1     |
| `0203h` | Set PM Exception Handler       | 设置异常处理程序地址 | P1     |
| `0204h` | Get PM Interrupt Vector        | 获取 PM 中断向量     | P0     |
| `0205h` | Set PM Interrupt Vector        | 设置 PM 中断向量     | P0     |

#### Group 0x03: 翻译服务（7 个函数）

| AX      | 功能                           | 说明                  | 优先级 |
| ------- | ------------------------------ | --------------------- | ------ |
| `0300h` | Simulate Real Mode Interrupt   | 模拟 RM 中断调用      | P0     |
| `0301h` | Call Real Mode with RETF Frame | RM 调用（远返回帧）   | P1     |
| `0302h` | Call Real Mode with IRET Frame | RM 调用（中断返回帧） | P1     |
| `0303h` | Allocate RM Call-Back Address  | 分配 RM Call-Back     | P0     |
| `0304h` | Free RM Call-Back Address      | 释放 Call-Back        | P0     |
| `0305h` | Get State Save/Restore Address | 获取状态保存/恢复地址 | P1     |
| `0306h` | Get Raw Mode Switch Address    | 获取原始模式切换地址  | P1     |

#### Group 0x04: 版本信息（1 个函数）

| AX      | 功能             | 说明                   | 优先级 |
| ------- | ---------------- | ---------------------- | ------ |
| `0400h` | Get DPMI Version | 返回 DPMI 0.9 版本信息 | P0     |

#### Group 0x05: 线性内存分配（4 个函数）

| AX      | 功能                   | 说明             | 优先级 |
| ------- | ---------------------- | ---------------- | ------ |
| `0500h` | Get Memory Information | 获取可用内存信息 | P0     |
| `0501h` | Allocate Memory Block  | 分配线性内存块   | P0     |
| `0502h` | Free Memory Block      | 释放线性内存块   | P0     |
| `0503h` | Resize Memory Block    | 修改内存块大小   | P1     |

#### Group 0x06: 页锁定（2 个函数）

| AX      | 功能                 | 说明       | 优先级 |
| ------- | -------------------- | ---------- | ------ |
| `0600h` | Lock Linear Region   | 锁定线性页 | P1     |
| `0601h` | Unlock Linear Region | 解锁线性页 | P1     |

#### Group 0x09: 虚拟中断状态（3 个函数）

| AX      | 功能                          | 说明               | 优先级 |
| ------- | ----------------------------- | ------------------ | ------ |
| `0900h` | Get/Disable Virtual Int State | 获取并禁用虚拟中断 | P0     |
| `0901h` | Get/Enable Virtual Int State  | 获取并启用虚拟中断 | P0     |
| `0902h` | Get Virtual Int State         | 仅获取虚拟中断状态 | P0     |

#### Group 0x0A: 厂商信息（1 个函数）

| AX      | 功能                    | 说明                      | 优先级 |
| ------- | ----------------------- | ------------------------- | ------ |
| `0A00h` | Get Vendor-Specific API | 获取厂商 API（DP4G 标识） | P2     |

**MVP 函数总数**: 11 + 6 + 7 + 1 + 4 + 2 + 3 + 1 = **35 个函数**

### 2.2 MVP 后扩展（可选，优先级 P2-P3）

| 组         | 函数            | 说明                      |
| ---------- | --------------- | ------------------------- |
| Group 0x07 | `0700h`-`0703h` | Demand Paging（按需分页） |
| Group 0x08 | `0800h`-`0801h` | 物理地址映射              |
| Group 0x0B | `0B00h`-`0B03h` | Debug Register 管理       |
| Group 0x0C | `0C00h`-`0C01h` | DPMI 1.0 TSR              |
| Group 0x0D | `0D00h`-`0D02h` | DPMI 1.0 分配             |
| Group 0x0E | `0E00h`-`0E01h` | DPMI 1.0 描述符           |

---

## 3. 分阶段路线图

### Phase 0: 构建系统（前置基础设施）

**耗时预估**: 1 周

#### 交付物

- `Makefile` / `wmake` 构建脚本
- `wlink` 链接脚本或命令
- 编译测试 `hello.asm`（仅输出文本，验证工具链）
- 编译测试 `hello.c`（wcc 最小 C 程序）
- DOSBox 或实体 DOS 环境验证通过

#### 依赖

- 无（前置条件）

#### 验收标准

1. `wasm hello.asm` 生成 `hello.obj`（OMF 格式）成功
2. `wcc hello.c` 生成 `hello.obj` 成功
3. `wlink system dos file hello.obj` 生成 `hello.exe` 成功
4. 在 DOSBox 中运行 `hello.exe`，输出 "Hello World" 正常
5. 无编译/链接错误，无运行时崩溃

#### 交付文件

| 文件                 | 说明                |
| -------------------- | ------------------- |
| `Makefile`           | 顶层 wmake 构建脚本 |
| `src/test/hello.asm` | ASM Hello World     |
| `src/test/hello.c`   | C Hello World       |

---

### Phase 1: 实模式启动（L0 + L1）

**耗时预估**: 1-2 周

#### 交付物

- `l0_stub.asm`: DOS MZ .EXE 入口，GDT/IDT 初始化，A20 开启
- `l1_modesw.asm`: 实模式到保护模式再到实模式的完整切换
- 集成测试：成功进入保护模式并返回实模式
- 验证 EFLAGS / 寄存器切换正确性

#### 依赖

- Phase 0 完成

#### 验收标准

1. 运行 `DP4G.EXE` 后成功检测 CPU 大于等于 386
2. GDT 正确加载（`lgdt` 后 `sgdt` 验证）
3. A20 Gate 成功开启（写入 `0x110000` 读回验证）
4. 进入保护模式（CR0.PE=1）后能正确执行 32-bit 代码
5. 从保护模式返回实模式后 DOS 仍可操作
6. 所有寄存器保存/恢复一致

#### 交付文件

| 文件                       | 说明                           |
| -------------------------- | ------------------------------ |
| `src/l0/l0_stub.asm`       | L0 实模式入口                  |
| `src/l1/l1_modesw.asm`     | L1 模式切换核心                |
| `include/dp4g.inc`         | ASM 公共头文件（GDT/LDT 常量） |
| `src/test/test_modesw.asm` | 模式切换测试程序               |

---

### Phase 2: 核心 DPMI 服务（L2 + L3 基础）

**耗时预估**: 1.5-2 周

#### 交付物

- `l2_dispatch.asm`: INT 31h trap gate 入口 + 路由表
- `l2_dispatch.c`: 服务分发逻辑
- `l3_memmgr.c`: 内存管理器基础版（描述符 + 线性内存）
- 支持的 DPMI 服务：
    - Group 0x00（描述符）: `0000h`, `0001h`, `0003h`, `0006h`-`000Ch`
    - Group 0x04（版本）: `0400h`
    - Group 0x05（内存）: `0500h`, `0501h`, `0502h`

#### 依赖

- Phase 1 完成（模式切换就绪）

#### 验收标准

1. 客户端能通过 INT 31h 获取 DPMI 版本（`0400h` 返回正确值）
2. 能分配描述符（`0000h`）并获得有效 selector
3. 能释放描述符（`0001h`）
4. 能分配线性内存块（`0501h`），返回有效地址
5. 能释放线性内存块（`0502h`）
6. 查询内存信息（`0500h`）返回正确值
7. 未实现的函数返回 carry（AX=`8001h`）

#### 交付文件

| 文件                         | 说明                  |
| ---------------------------- | --------------------- |
| `src/l2/l2_dispatch.asm`     | INT 31h 入口 + 路由表 |
| `src/l2/l2_dispatch.c`       | 分发逻辑              |
| `src/l3/l3_memmgr.c`         | 内存管理器（基础版）  |
| `include/l3_memmgr.h`        | 内存管理器头文件      |
| `include/dpmi_ctx.h`         | DPMI_CONTEXT 结构定义 |
| `src/test/test_dpmi_basic.c` | 基础 DPMI 服务测试    |

---

### Phase 3: 中断与翻译（L4 + L5）

**耗时预估**: 1.5-2 周

#### 交付物

- `l4_intrflt.asm`: 中断反射核心
- `l4_intrflt.c`: 中断状态管理
- `l5_dosbrdg.asm`: DOS INT 21h 桥接
- 支持的 DPMI 服务：
    - Group 0x01（PM 中断向量）: `0200h`-`0205h`
    - Group 0x03（翻译）: `0300h`, `0303h`, `0304h`
    - Group 0x06（页锁定）: `0600h`, `0601h`
    - Group 0x09（虚拟中断状态）: `0900h`-`0902h`
- INT 21h 基础翻译（文件 I/O、内存、进程）

#### 依赖

- Phase 2 完成（DPMI 分发器和内存管理器就绪）

#### 验收标准

1. PM 下设置/获取中断向量（`0204h`/`0205h`）正确
2. PM 下模拟 RM 中断（`0300h`）触发正确 RM 处理
3. 分配/释放 Call-Back（`0303h`/`0304h`）正确
4. 虚拟中断状态（`0900h`-`0902h`）返回正确状态
5. **PM 下 INT 21h AH=09h（显示字符串）正常工作**
6. PM 下 INT 21h AH=3Ch-42h（文件操作）正常工作
7. 硬件中断（IRQ 0/1）在 PM 下正常响应
8. 锁定/解锁页（`0600h`/`0601h`）正确

#### 交付文件

| 文件                          | 说明              |
| ----------------------------- | ----------------- |
| `src/l4/l4_intrflt.asm`       | 中断反射 ASM 核心 |
| `src/l4/l4_intrflt.c`         | 中断状态管理      |
| `src/l5/l5_dosbrdg.asm`       | DOS 桥接          |
| `include/l4_intrflt.h`        | 中断反射头文件    |
| `src/test/test_int.asm`       | 中断反射测试      |
| `src/test/test_dosbridge.asm` | DOS 桥接测试      |

---

### Phase 4: 客户端加载（L6）

**耗时预估**: 1.5-2 周

#### 交付物

- `l6_loader.c`: 可执行格式解析（LE 格式优先）
- `l6_loader.h`: 加载器接口
- 完整 DPMI 客户端加载流程
- 集成测试：加载并运行简单 DPMI 客户端

#### 依赖

- Phase 3 完成（中断+翻译就绪）

#### 验收标准

1. DP4G 能解析 LE 格式可执行文件
2. 能为客户端分配足够内存（代码段+数据段+BSS+栈）
3. 重定位正确处理
4. 客户端入口点（CS:EIP）设置正确
5. 客户端能执行 INT 31h 调用并得到服务
6. 客户端能执行 INT 21h（通过 L5 桥接）
7. 客户端正常退出后 DP4G 清理资源
8. **运行至少 1 个实际 DPMI 客户端程序**（如简单 PM 测试程序）

#### 交付文件

| 文件                       | 说明                 |
| -------------------------- | -------------------- |
| `src/l6/l6_loader.c`       | 客户端加载器         |
| `src/l6/l6_loader.h`       | 加载器头文件         |
| `src/l6/le_parser.c`       | LE 格式解析          |
| `src/test/test_client.asm` | 最小 DPMI 测试客户端 |
| `src/test/test_client.c`   | C 语言测试客户端     |

---

### Phase 5: 兼容性（L7 + 推荐功能）

**耗时预估**: 1-1.5 周

#### 交付物

- `l7_compat.c`: Borland/Microsoft 兼容层
- 工具链兼容适配
- 推荐（非必须）DPMI 服务
- 多工具链客户端测试验证

#### 依赖

- Phase 4 完成（客户端加载就绪）

#### 验收标准

1. Borland（TASM/TCP）编译的客户端能在 DP4G 上运行
2. Microsoft（MASM/ML）编译的客户端能在 DP4G 上运行
3. 推荐服务中 Group 0x05 的 `0503h`（Resize）正常工作
4. 段名映射（`_TEXT` vs `CODE`）正确处理
5. 调用约定差异（`__pascal`/`__stdcall`/`__fastcall`）通过 thunk 适配

#### 交付文件

| 文件                     | 说明                     |
| ------------------------ | ------------------------ |
| `src/l7/l7_compat.c`     | 工具链兼容层             |
| `src/l7/l7_compat.h`     | 兼容层头文件             |
| `src/test/tc_borland/`   | Borland 编译测试客户端   |
| `src/test/tc_microsoft/` | Microsoft 编译测试客户端 |

---

## 4. Phase 依赖关系与时间线

### 4.1 依赖图

```
Phase 0 ──► Phase 1 ──► Phase 2 ──► Phase 3 ──► Phase 4 ──► Phase 5
  (1w)        (1-2w)     (1.5-2w)    (1.5-2w)    (1.5-2w)    (1-1.5w)
```

**总工期估计**: 8-11.5 周（约 2-3 个月）

### 4.2 里程碑

| 里程碑            | Phase   | 标志事件                 | 累计时间（最佳/最差） |
| ----------------- | ------- | ------------------------ | --------------------- |
| M0: 工具链就绪    | Phase 0 | `hello.exe` 编译运行成功 | 1w / 1w               |
| M1: 进入保护模式  | Phase 1 | PM/RM 双向切换验证通过   | 2w / 3w               |
| M2: DPMI 服务可用 | Phase 2 | INT 31h 核心功能测试通过 | 3.5w / 5w             |
| M3: 中断+DOS 桥接 | Phase 3 | PM 下 INT 21h 调用成功   | 5w / 7w               |
| M4: 客户端运行    | Phase 4 | 首个 DPMI 客户端成功执行 | 6.5w / 9w             |
| M5: 兼容验证      | Phase 5 | 多工具链客户端验证通过   | 7.5w / 10.5w          |

---

## 5. 退出标准与扩展路径

### 5.1 MVP 退出标准（必须全部达成）

- 在纯 DOS（MS-DOS 6.x / FreeDOS）中运行 DP4G.EXE
- 客户端通过 INT 31h 获得 DPMI 0.9 服务
- 客户端分配 1MB 以上线性内存并正常使用
- 客户端在 PM 下能调用 INT 21h（DOS API）
- 客户端程序正常执行并返回 DOS
- DP4G 退出后 DOS 环境恢复正常

### 5.2 MVP 后扩展路径（可选，按优先级排序）

| 优先级 | 扩展项                             | 价值             |
| ------ | ---------------------------------- | ---------------- |
| P2     | Demand Paging（Group 0x07）        | 支持更大数据集   |
| P2     | 物理地址映射（Group 0x08）         | 支持硬件驱动     |
| P2     | Debug Register（Group 0x0B）       | 支持调试器       |
| P2     | 多客户端支持                       | 多任务能力       |
| P3     | OMF/COFF 格式支持（扩展 L6）       | 兼容更多工具链   |
| P3     | 性能优化（中断延迟优化、TLB 缓存） | 降低运行开销     |
| P3     | DPMI 1.0 扩展服务                  | 更完整的规范覆盖 |

---

## 6. 风险关联

> 详细风险分析见 `research/risk-register.md`

| Phase   | 主要风险                    | 缓解措施                                           |
| ------- | --------------------------- | -------------------------------------------------- |
| Phase 0 | OW 1.9 安装/配置问题        | 提前在 Docker/VM 中验证工具链                      |
| Phase 1 | A20 Gate 在某些硬件上不可控 | 支持多种开启方式（XMS/键盘控制器/BIOS）            |
| Phase 2 | MIXED1632 链接兼容问题      | 优先验证 16/32-bit 混合链接，失败则退化为全 32-bit |
| Phase 3 | 中断反射时序精度不足        | 使用 TSC/PIT 计时验证，优化热路径                  |
| Phase 4 | LE 格式解析复杂度高         | 先实现最小解析器，逐步支持完整特性                 |
| Phase 5 | 未知工具链兼容问题          | 每个工具链独立测试套件，收集失败案例               |
