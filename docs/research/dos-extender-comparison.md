# DOS 扩展器架构对比

> 本文档对比主流 DOS 扩展器（DOS/4GW、DOS/32A、CauseWay、PMODE/W）的架构设计，为 DP4G 的设计决策提供参考依据。

---

## 扩展器概述

| 维度          | DOS/4GW  | DOS/32A                 | CauseWay                   | PMODE/W                                |
| ------------- | -------- | ----------------------- | -------------------------- | -------------------------------------- |
| 开发者        | Tenberry | Narech Koumar           | Michael Tippach            | Charles Scheffold                      |
| 许可类型      | 商业授权 | 开源                    | 开源（OW 仓库）            | 源码可用                               |
| GitHub / 仓库 | —        | open-watcom-v2 完整源码 | `bld/causeway/`（OW 仓库） | `github.com/amindlost/pmodew`（v1.33） |
| CPU 最低要求  | 80386SX+ | 80386SX 16MHz+          | 80386+                     | 80386+                                 |
| DPMI 版本     | 0.9      | 0.9（内置 ADPMI）       | 0.9                        | 0.9（核心完整，demand paging 函数为 stub）|
| 源码状态      | 闭源     | open-watcom-v2 完整     | OW 仓库 bld/causeway/      | github: amindlost/pmodew v1.33         |

---

## 初始化流程对比

初始化是扩展器的第一个关键阶段，涉及 DPMI host 检测、内存探测和模式切换。

| 阶段           | DOS/4GW                        | DOS/32A                                       | CauseWay                       | PMODE/W                        |
| -------------- | ------------------------------ | --------------------------------------------- | ------------------------------ | ------------------------------ |
| 入口方式       | wstub.exe + LE 格式            | STUB/32A + LE/LX/LC 格式                      | stub 绑定                      | stub 绑定                      |
| 检测优先级     | DPMI → VCPI → XMS → INT15h     | 可配置（VCPI 或 DPMI 优先）→ XMS → INT15h     | 默认 DPMI → VCPI → XMS → INT15h，但可通过 CAUSEWAY 环境变量修改 | DPMI → 自身（回退）            |
| 内存探测       | DPMI host / INT15h             | DPMI / XMS / VCPI，可配 `EXTMEM:N`            | INT15h `0E801h`（raw BIOS）    | DPMI host                      |
| 自身 DPMI Host | 有 host → 透传；无 → 自身 host | 有 host → 透传（可选 ADPMI）；无 → 内置 ADPMI | 有 host → 透传；无 → 自身 host | 有 host → 透传；无 → DPMI 0.9（核心完整，demand paging 为 stub） |

**关键观察**：

- 所有扩展器都优先尝试检测已有 DPMI host（避免冲突）
- DP4G 必须遵循同样的优先级：**检测 → 透传 / 降级**，不得在已有 host 存在时强制接管
- DOS/32A 的检测优先级可配置，是灵活性最高的设计

---

## DPMI 服务覆盖率

| 维度           | DOS/4GW                       | DOS/32A                     | CauseWay | PMODE/W               |
| -------------- | ----------------------------- | --------------------------- | -------- | --------------------- |
| 有外部 host 时 | 完全透传                      | 完全透传（可选 ADPMI 叠加） | 透传     | 透传                  |
| 无外部 host 时 | 完整 DPMI 0.9 + demand paging | 完整 DPMI 0.9（ADPMI）      | DPMI 0.9 + ~20 扩展 API | DPMI 0.9（核心完整，demand paging 为 stub） |
| 完整度估算     | ~95%+                         | 98%+                        | ~98%+（全部 11 个 DPMI 0.9 function groups 全覆盖）| 标准版 ~90%（核心全覆盖，Group 06/07 为 stub 兼容返回，不支持 0A/0B）|
| Groups 覆盖    | 全部支持                      | 全部支持 + 优化             | 全部支持 | 大部分支持            |

**说明**：

- "透传"：外部 host 存在时，将 DPMI 调用直接转发给 host，自身不处理
- DOS/32A 的 ADPMI 模式在无外部 host 时提供完整 DPMI 0.9 实现，覆盖率最高
- PMODE/W 的 Group 06h/07h 为 stub：接收调用后返回 CF=0（成功）但不执行实际操作，因为 PMODE/W 不实现 demand paging。Group 0Ah/0Bh 完全不支持
- CauseWay 还提供约 20 个扩展 API（AH=FFh group），超出 DPMI 0.9 标准范围

---

## 内存模型对比

| 维度          | DOS/4GW         | DOS/32A          | CauseWay    | PMODE/W     |
| ------------- | --------------- | ---------------- | ----------- | ----------- |
| 内存模型      | 32-bit flat 4GB | 32-bit flat 4GB  | 32-bit flat | 32-bit flat |
| 分配粒度      | 4KB 页          | 可配置           | 4KB 页      | 4KB 页      |
| Null 指针保护 | ❌ 无           | ✅ 有            | ❌ 无       | ❌ 无       |
| 常规内存占用  | ~200KB+         | ~50KB            | ~100–150KB  | <12KB（stub 本身）|
| VCPI 支持     | 通过 host       | 内置 VCPI server | 通过 host   | 通过 host   |

**Null 指针保护机制说明**：

DOS/32A 是少数实现 null pointer protection 的扩展器之一。它在 GDT 中将地址 0 附近设为不可访问描述符，使对空指针的访问触发 `#GP` 异常，有助于在运行时捕获空指针 bug。

**对 DP4G 的启示**：Null 指针保护是重要的调试辅助特性，建议在 DP4G 中实现。

---

## 中断处理对比

| 维度           | DOS/4GW               | DOS/32A                     | CauseWay | PMODE/W  |
| -------------- | --------------------- | --------------------------- | -------- | -------- |
| 双模中断支持   | 支持                  | 支持 + 优化                 | 支持     | 支持     |
| 中断延迟       | 中等（bi-modal 优化） | 号称最快（低延迟路径）      | 中等     | 中等     |
| Virtual Stacks | 固定数量              | 可配置                      | 固定数量 | 固定数量 |
| 反调试机制     | 无                    | INT1/INT3 no-op（忽略断点） | 无已知   | 无已知   |

**双模中断（Bi-modal Interrupt）**：

指同一中断 handler 能同时在 RM 和 PM 下被调用，由 host 负责模式判断和切换。DOS/32A 对这一机制进行了专门优化，实现了最低的中断延迟。

---

## DOS/BIOS 桥接对比

DOS/BIOS 桥接决定了 PM 代码如何调用实模式 DOS 和 BIOS 服务。

| 维度                | DOS/4GW                     | DOS/32A                                    | CauseWay                    | PMODE/W         |
| ------------------- | --------------------------- | ------------------------------------------ | --------------------------- | --------------- |
| 自动拦截的中断      | Int 10h/16h/21h/25h/26h/33h | Int 10h / Int 21h（扩展）/ Int 33h（扩展） | Int 10h/21h/33h（兼容 4GW） | 标准版: Int 21h/33h/1Bh（后两者条件编译）; 'i' 精简版: Int 21h（13 个核心函数） |
| DOS Transfer Buffer | 固定 ~4KB                   | 可配，`DOSBUF:N` 默认 16KB                 | 固定                        | 固定            |
| API 翻译实现        | Hook Int 21h 链式翻译       | Hook + 扩展翻译                            | 类似 DOS/4GW                | 标准版: 20+ INT 21h 函数; 'i' 精简版: ~13 个核心函数 |

**Transfer Buffer 说明**：

DOS Transfer Buffer 是 PM↔RM 数据交换的中间缓冲区。DOS/32A 允许通过 `DOSBUF:N` 环境变量配置大小（默认 16KB），而 DOS/4GW 固定为 ~4KB。较大的 buffer 在批量 DOS 调用场景下性能更优。

---

## 已知局限与问题

| 扩展器       | 局限性                                                                               |
| ------------ | ------------------------------------------------------------------------------------ |
| **DOS/4GW**  | 闭源不可定制；占用 200KB+ 常规内存；Win NT DOS box 兼容性差；无 null 指针保护        |
| **DOS/32A**  | ASM 代码库庞大，学习曲线高；VCPI 优先模式可能与某些 host 冲突；Watcom debug 集成过时 |
| **CauseWay** | 常规内存占用 ~100KB；开源文档充足（OW 仓库 docs/doc/cw/ 下完整 API 参考+环境变量说明）；历史上闭源，现已开源（OW 仓库）|
| **PMODE/W**  | stub 本身 <12KB 常规内存；DPMI 服务覆盖率标准版 ~90%（核心全覆盖，Group 06/07 为 stub 兼容返回，不支持 0A/0B）；兼容性有限；几乎无社区支持|

---

## CauseWay 环境变量选项

CauseWay 通过 `CAUSEWAY` 环境变量接受配置参数（分号分隔，大小写不敏感），完整选项列表如下：

| 选项    | 含义                                                     |
| ------- | -------------------------------------------------------- |
| BIG1    | 优先分配单个大块内存而非多个小块                         |
| DPMI    | 强制使用 DPMI host（跳过 VCPI 检测）                     |
| EXTALL  | 分配全部可用扩展内存                                   |
| HIMEM   | 优先使用 HIMEM.SYS（XMS）获取扩展内存                   |
| LOWMEM  | 最小化常规内存占用（牺牲扩展内存效率）                   |
| MAXMEM  | 限制最大可用内存（`MAXMEM:n`，n 为 KB）                 |
| NAME    | 显示 CauseWay 版本与配置信息                             |
| NOEX    | 禁用扩展内存分配（仅用 XMS）                             |
| NOVM    | 禁用虚拟内存（不允许换页到磁盘）                         |
| PRE     | 预分配内存池（`PRE:n`，n 为 KB）                         |
| SWAP    | 指定换页文件路径（`SWAP:path`）                         |

> 参考：OW 仓库 `docs/doc/cw/` 下有完整 API 参考和环境变量说明。

---

## DP4G 可借鉴的设计决策

基于对所有扩展器的对比分析，DP4G 应重点借鉴以下设计模式：

### 1. DOS/32A 的可配置资源限制

DOS/32A 通过环境变量（`EXTMEM:N`、`DOSBUF:N`）允许用户调整内存分配上限和 buffer 大小。DP4G 应实现类似的环境变量配置机制，使用户能根据具体环境调整行为。

### 2. DOS/32A 的 Null 指针保护机制

在 GDT 中将地址 0 附近设为不可访问描述符，捕获空指针访问并触发 `#GP`。这是有效的运行时调试辅助，DP4G 应以可选方式实现。

### 3. DOS/4GW 的 Int 21h Hook 翻译链模式

将 Int 21h 调用链式翻译：PM 客户端调用 → host hook 拦截 → 参数转换 → RM DOS 调用 → 结果转换 → 返回 PM。这一模式被 CauseWay 和 DOS/32A 沿用，是成熟可靠的设计。

### 4. CauseWay 的 `CAUSEWAY` 环境变量配置

通过单一环境变量传入配置参数（如 `CAUSEWAY=DEBUG;EXTMEM:4096`），是简洁有效的用户配置方式。DP4G 可参考此模式设计 `DP4G` 环境变量。

### 5. 统一退出清理模式

所有扩展器在客户端终止时（Int 21h AH=4Ch）执行相同的清理序列：

1. 释放所有 LDT descriptors
2. Unlock 所有锁定页面
3. 释放所有 DOS 内存块
4. 恢复 RM 中断向量
5. 切换回实模式

DP4G 必须实现完整的退出清理，防止资源泄漏（尤其是 RMCS 和 call-back 残留）。

---

## 参考来源

- DOS/32A 源码：open-watcom-v2 仓库，`bld/dos32a/`
- CauseWay 源码：open-watcom 仓库，`bld/causeway/`
- PMODE/W 源码：`github.com/amindlost/pmodew`（v1.33）
- DOS/4GW：Tenberry 官方文档（闭源，无可公开获取源码）
