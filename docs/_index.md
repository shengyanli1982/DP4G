# DP4G 技术文档索引

> AI Agent 每次任务的入口文件。先读 `_context.md` 获取全局上下文，再按任务类型加载对应文件。

---

## 文档目录

### 调研文档 (research/)

| 文件                           | 用途                                        |
| ------------------------------ | ------------------------------------------- |
| `dpmi-0.9-service-analysis.md` | DPMI 0.9 规范全 48+ 服务逐条分析            |
| `dos-extender-comparison.md`   | DOS/4GW, DOS32A, CauseWay, PMODE/W 六维对比 |
| `feasibility-report.md`        | OW 1.9 + MIXED1632 + wasm 替代能力评估      |
| `risk-register.md`             | 8 条技术风险（含严重度/影响/缓解）          |

### 架构文档 (architecture/)

| 文件                         | 用途                                      |
| ---------------------------- | ----------------------------------------- |
| `layered-design.md`          | 8 层架构设计方案，每层职责+边界+交互      |
| `data-structures.md`         | 全局数据结构（双版本: wasm 宏 + C/C++98） |
| `module-dependency-graph.md` | 模块依赖关系（ASCII）+关键路径            |
| `memory-model.md`            | 4GB 线性空间管理策略                      |

### 技术标准 (standards/)

| 文件                     | 用途                             |
| ------------------------ | -------------------------------- |
| `coding-standards.md`    | C89 / ASM 编码风格与格式规范     |
| `cpp98-constraints.md`   | C++98 允许/禁止特性清单+替代方案 |
| `toolchain-reference.md` | OW 1.9 编译/链接/调试命令速查    |
| `asm-c-interface.md`     | ASM↔C/C++ 调用约定与段模型       |
| `test-standards.md`      | 测试策略（单元/集成/硬件验证）   |
| `safety-guidelines.md`   | 低级系统代码安全守则             |

### 实施指南 (implementation/)

| 文件                      | 用途                          |
| ------------------------- | ----------------------------- |
| `_build-guide.md`         | 构建系统总指南（wmake/wlink） |
| `l0-real-mode-stub.md`    | L0 实模式 Stub 实施指南       |
| `l1-mode-switch.md`       | L1 模式切换核心实施指南       |
| `l2-dpmi-dispatcher.md`   | L2 DPMI 服务分发器实施指南    |
| `l3-memory-manager.md`    | L3 内存管理器实施指南         |
| `l4-interrupt-reflect.md` | L4 中断反射层实施指南         |
| `l5-dos-bridge.md`        | L5 DOS 调用桥接实施指南       |
| `l6-client-loader.md`     | L6 客户端加载器实施指南       |
| `l7-toolchain-compat.md`  | L7 工具链兼容层实施指南       |
| `mvp-roadmap.md`          | MVP 范围与分阶段路线图        |

### 技术规格 (specs/)

| 文件                        | 用途                           |
| --------------------------- | ------------------------------ |
| `common-types-spec.md`      | 公共类型规格（GDT/LDT/PDT 等） |
| `l0-spec.md` ~ `l7-spec.md` | 各层正式技术规格               |

---

## 层级加载表

实现某层时，AI Agent 按此表加载文件（必读 + 推荐参考）：

| 开发层         | 必读文件                               | 推荐参考                                                            |
| -------------- | -------------------------------------- | ------------------------------------------------------------------- |
| L0 实模式 Stub | `implementation/l0-*`, `specs/l0-spec` | `architecture/layered-design`, `standards/asm-c-interface`          |
| L1 模式切换    | `implementation/l1-*`, `specs/l1-spec` | `architecture/data-structures`                                      |
| L2 DPMI 分发   | `implementation/l2-*`, `specs/l2-spec` | `architecture/layered-design`, `research/dpmi-0.9-service-analysis` |
| L3 内存管理    | `implementation/l3-*`, `specs/l3-spec` | `architecture/memory-model`, `architecture/data-structures`         |
| L4 中断反射    | `implementation/l4-*`, `specs/l4-spec` | `architecture/layered-design`, `standards/safety-guidelines`        |
| L5 DOS 桥接    | `implementation/l5-*`, `specs/l5-spec` | `research/dos-extender-comparison`                                  |
| L6 客户端加载  | `implementation/l6-*`, `specs/l6-spec` | `research/feasibility-report`                                       |
| L7 工具链兼容  | `implementation/l7-*`, `specs/l7-spec` | `research/dos-extender-comparison`                                  |
| 全局           | `_context.md`, `standards/*`           | `architecture/*`, `research/*`                                      |

---

## Pipeline 阶段映射

| 阶段    | 文档目录                                       |
| ------- | ---------------------------------------------- |
| L1 调研 | `research/`                                    |
| L2 设计 | `architecture/` + `specs/`                     |
| L3 规划 | `standards/` + `implementation/mvp-roadmap.md` |
| L4 实现 | `implementation/` + `standards/`               |
| L5 校准 | `specs/`                                       |

---

## 文件状态

| 文件               | 状态      |
| ------------------ | --------- |
| `_context.md`      | ✅ 已创建 |
| `research/*`       | 📝 待创建 |
| `architecture/*`   | 📝 已创建 |
| `standards/*`      | 📝 待创建 |
| `implementation/*` | 📝 待创建 |
| `specs/*`          | 📝 待创建 |

---

## 快速导航：新任务开始时的最小阅读集

1. **首次接触项目** → 先读 `_context.md`（~2 分钟）
2. **实施某一层** → 查上方「层级加载表」加载对应文件
3. **设计决策** → 读 `architecture/layered-design.md` + `architecture/module-dependency-graph.md`
4. **数据结构** → 读 `architecture/data-structures.md`
5. **进度跟踪** → 读 `implementation/mvp-roadmap.md`
