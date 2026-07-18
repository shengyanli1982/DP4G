# 跨文档一致性审计报告

## 审计概况

| 项目         | 内容                                                                                 |
| ------------ | ------------------------------------------------------------------------------------ |
| 审计日期     | 2026-07-18                                                                           |
| 审计范围     | DP4G 项目全部 35 个技术文档                                                          |
| 基线文档     | `specs/common-types-spec.md`、`research/dpmi-0.9-service-analysis.md`、`_context.md` |
| 审计维度     | 术语一致性、错误码一致性、数据结构一致性、函数号一致性、命名一致性、数字/尺寸一致性  |
| 发现问题总数 | P0: 4, P1: 8, P2: 5                                                                  |

---

## 发现的问题（按优先级 P0/P1/P2 分级）

### P0（规则冲突/断裂 — 必须修复）

| #     | 问题描述                                                                                                                                                                                                                             | 涉及文件                                                                                                                | 影响                                                                  | 建议修复方式                                                                                              |
| ----- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ----------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------- |
| P0-01 | **DPMI_CONTEXT 结构体严重冲突**: common-types-spec 定义 48 bytes，data-structures 定义 128 bytes；字段名冲突（`esp_save` vs `esp`）；mode 字段类型冲突（u16 vs u8）; data-structures 额外定义了 locked_stack_esp/rm_stack_esp 等字段 | `specs/common-types-spec.md` L282-364; `architecture/data-structures.md` L217-319                                       | 实施时无法确定哪个结构正确，ASM 偏移与 C 结构不匹配将导致严重内存损坏 | 选定 data-structures 的 128 bytes 版本为 SSOT（包含 Host 内部栈指针，更完整），同步更新 common-types-spec |
| P0-02 | **GDT_ENTRY 字段命名三版本并行**: common-types-spec 使用 limit_lo/base_lo/flags_limit；data-structures 使用 limit_low/base_low/limit_high_flags；coding-standards 示例使用 base_hi2（其他文档中不存在）                              | `specs/common-types-spec.md` L56-63; `architecture/data-structures.md` L114-122; `standards/coding-standards.md` L64-70 | 实施者在不同文档间切换时产生命名混乱                                  | 统一为 common-types-spec 命名（limit_lo/base_lo/base_mid/access/flags_limit/base_hi），同步更新其他文档   |
| P0-03 | **IRCB 结构体完全不一致**: common-types-spec 定义 24 bytes（含 rm/pm handler 双地址）；data-structures 定义 14 bytes（含 reentry/handler_sel/locked/next），字段布局完全不同                                                         | `specs/common-types-spec.md` L528-585; `architecture/data-structures.md` L505-588                                       | L4 中断反射层核心控制块定义冲突，实施无法进行                         | 选定 common-types-spec 的 24 bytes 版本为 SSOT（更完整），同步更新 data-structures                        |
| P0-04 | **IRCB_SAVE 大小计算错误**: data-structures 正文定义 packed 结构含 cs(dw)+eip(dd)+eflags(dd)+ds(dw)+ss(dw)+esp(dd)+eax(dd)+ebx(dd)+ecx(dd)+edx(dd) = 2+4+4+2+2+4+4+4+4+4 = 34 bytes，但断言检查写 0x20(32) bytes                     | `architecture/data-structures.md` L557-573                                                                              | 编译期断言将失败或掩盖实际大小错误                                    | 重新核算 packed 大小并修正断言，或添加显式 padding 字段                                                   |

### P1（不一致/漂移 — 应修复）

| #     | 问题描述                                                                                                                                                                                    | 涉及文件                                                                               | 影响                                      | 建议修复方式                                              |
| ----- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- | ----------------------------------------- | --------------------------------------------------------- |
| P1-01 | **"DPMI 服务器" vs "DPMI Host" 术语混用**: \_context.md 术语表定义 "DPMI Host"，但正文和 l0 文档使用 "DPMI 服务器"                                                                          | `_context.md` L9/L71; `specs/l0-spec.md` L11; `implementation/l0-real-mode-stub.md` L3 | 中文描述与术语表不一致                    | 统一为 "DPMI Host"，或在术语表中注明 "也称 DPMI 服务器"   |
| P1-02 | **LDT 最大条目数矛盾**: 全部 specs 和架构文档定义 256 entries，但 risk-register R-03 称 "典型上限 8192 条"                                                                                  | `research/risk-register.md` L106 与其他文档                                            | 风险登记簿与规格文档对 LDT 容量描述不一致 | 更新 risk-register R-03 为 "编译期可配上限 256 条"        |
| P1-03 | **Transfer Buffer 大小不一致**: l5-spec 定义 4KB；memory-model 在布局图和锁定预算中写 16KB                                                                                                  | `specs/l5-spec.md` L125 vs `architecture/memory-model.md` L74/L521                     | 无法确定实际大小                          | 统一为 4KB，修正 memory-model                             |
| P1-04 | **页面标志常量前缀不一致**: common-types-spec 用 PTE* 前缀，data-structures 用 PG* 前缀，值相同                                                                                             | `specs/common-types-spec.md` L487-518; `architecture/data-structures.md` L411-455      | 编译冲突                                  | 统一为 PTE* 或 PG* 前缀                                   |
| P1-05 | **layered-design 路由表错误**: (1) Group 0x01 标注为 "保护模式中断向量" 应为 "DOS 内存"；(2) Group 0x03 范围 0300h-0305h 应为 0300h-0306h；(3) Group 0x06 范围 0600h-0605h 应为 0600h-0604h | `architecture/layered-design.md` L160-172                                              | 架构设计文档路由表与规格不符              | 修正三处范围标注                                          |
| P1-06 | **l1-implementation 简化版 DPMI_CONTEXT 与正式定义不匹配**: 寄存器顺序不同（EAX-first vs EDI-first），含 ctx_cr0（正式定义无此字段）                                                        | `implementation/l1-mode-switch.md` L162-182                                            | 实施者可能使用错误版本                    | 删除简化版，改为引用 common-types-spec 正式定义           |
| P1-07 | **DPMI_CONTEXT.mode 语义冲突**: common-types-spec 定义 u16 二态{RM,PM}；data-structures 定义 u8 三态{RM,PM16,PM32}并额外有 active 字段                                                      | `specs/common-types-spec.md` L307; `architecture/data-structures.md` L252-275          | 模式状态表示不一致                        | 采用 data-structures 三态定义（实际需区分 PM16/PM32）     |
| P1-08 | **GDT 访问权限常量值不一致**: common-types-spec 的 ACC_CODE=0x18（含 S+E）; data-structures 的 ACCESS_CODE=0x08（仅 E 位），值不同                                                          | `specs/common-types-spec.md` L105; `architecture/data-structures.md` L89               | 描述符属性设置错误                        | 统一为 common-types-spec 值（ACC_CODE=0x18 是正确组合值） |

### P2（优化建议）

| #     | 问题描述                                                                                            | 涉及文件                                                         | 建议                         |
| ----- | --------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------- | ---------------------------- |
| P2-01 | coding-standards 示例代码中 GDT 字段名与 SSOT 不一致                                                | `standards/coding-standards.md` L64-70                           | 同步统一字段命名             |
| P2-02 | data-structures 附录 A 的 DPMI_CONTEXT 大小标注为 128B，与 common-types-spec 48B 冲突（源于 P0-01） | `architecture/data-structures.md` L815                           | 待 P0-01 解决后统一          |
| P2-03 | GDT 固定描述符 Access Byte 记法不一致：common-types-spec 用十六进制值，l0-spec 用语义描述           | `specs/common-types-spec.md` L169-178; `specs/l0-spec.md` L79-88 | 建议两处并存，互为补充       |
| P2-04 | data-structures 中 IRCB handler_sel 为 u16 但偏移标注在 4B 边界后存在隐式 padding                   | `architecture/data-structures.md` L548-553                       | 如用 packed 需确认编译器行为 |
| P2-05 | l2-spec 参数传递表拼写错误：selecto:offset 应为 selector:offset                                     | `specs/l2-spec.md` L163                                          | 修正拼写                     |

---

## 一致性通过的维度

以下维度在所有 35 个文档中通过一致性检查：

### 完全通过的维度

- **术语: selector / descriptor / segment** — 全项目一致使用，无混用
- **术语: 实模式(RM) / 保护模式(PM) / V86 模式** — 所有文档一致
- **术语: locked stack / locked memory** — 一致使用 "Locked PM Stack" 和 "4KB"
- **术语: GDT / LDT / IDT** — 缩写一致
- **术语: RMCS (Real Mode Call Structure)** — 所有文档一致
- **RMCS 结构体** — 32 bytes 和字段偏移在所有文档中完全一致
- **DPMI 错误码** — 0x8001~0x8026 在 common-types-spec、各层 spec、implementation 中完全匹配
- **DPMI 函数号** — Group 0x00~0x0B 全部函数号在 research/specs/implementation 中一致
- **GDT 固定描述符数量** — 8 个，所有文档一致
- **GDT 总容量** — 256 entries，所有文档一致
- **IDT 条目数** — 256 entries，所有文档一致
- **页大小** — 4KB (4096 bytes)，所有文档一致
- **Locked PM Stack** — 4KB，所有文档一致
- **层名称 L0-L7** — 所有文档一致，无歧义
- **文件引用完整性** — \_index.md 文件名与实际文件完全匹配，交叉引用均有效
- **RM Stack 最小尺寸** — 均为 200h (512 bytes) 或以上
