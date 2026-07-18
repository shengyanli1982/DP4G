# L1 模式切换核心规格

> 定义 L1 层（模式切换核心）的模块边界、API 规格、性能约束、错误处理和验收标准。

---

## 1. 模块责任边界

### 做什么

- 实现 RM → PM 完整切换流程（lgdt → lidt → CR0.PE → far jump → 段寄存器刷新）
- 实现 PM → RM 完整切换流程（段切换 → CR0.PE 清除 → far jump → RM IDT 恢复）
- 保存/恢复切换前后的完整寄存器上下文
- 处理切换过程中的异常（#GP 恢复）
- 维护切换控制块（SWITCH_CONTROL）
- 提供快速切换路径（优化 DPMI 调用热路径）

### 不做什么

- 不初始化 GDT/IDT（由 L0 负责）
- 不启用/管理 A20（由 L0 负责）
- 不处理 DPMI 服务分发（由 L2 负责）
- 不管理中断反射（由 L4 负责）

---

## 2. 初始化流程规格

L1 在 L0 完成后被调用，无需额外初始化（GDT/IDT/A20 已由 L0 准备就绪）。

**首次进入时执行**：

1. 调用 `lgdt [gdt_ptr]` 加载 GDT
2. 调用 `lidt [idt_ptr]` 加载 IDT
3. 设置 `SWITCH_CONTROL` 初始状态
4. 执行首次 RM → PM 切换

---

## 3. API 规格

### 导出函数

| 函数                 | 调用约定      | 输入               | 输出                   | 说明                      |
| -------------------- | ------------- | ------------------ | ---------------------- | ------------------------- |
| `l1_rm_to_pm`        | FAR \_\_cdecl | —                  | EAX=0 成功, EAX≠0 失败 | RM→PM 完整切换            |
| `l1_pm_to_rm`        | \_\_cdecl     | —                  | EAX=0 成功, EAX≠0 失败 | PM→RM 完整切换            |
| `l1_get_context`     | \_\_cdecl     | —                  | EDX=DPMI_CONTEXT\*     | 获取当前上下文指针        |
| `l1_switch_fast`     | \_\_cdecl     | EAX=功能号         | EAX=返回值             | 快速切换（DPMI 优化路径），详见 implementation/l1-mode-switch.md |
| `l1_save_context`    | \_\_cdecl     | EDX=DPMI_CONTEXT\* | —                      | 保存当前上下文到结构      |
| `l1_restore_context` | \_\_cdecl     | EDX=DPMI_CONTEXT\* | —                      | 从结构恢复上下文          |

### `l1_rm_to_pm` 规格

```
前置条件:
  - CPU 处于实模式
  - GDT 已由 L0 初始化（lgdt 已加载）
  - IDT 已由 L0 初始化（lidt 已加载）
  - A20 已启用

执行步骤:
  1. cli（禁用中断）
  2. pushf + push ds/es/fs/gs + pushad（保存全部寄存器）
  3. 记录 SWITCH_CONTROL.rm_* 字段
  4. 执行 CR0.PE = 1
  5. Far jump 到 SEL_HOST_CS32
  6. 设置所有段寄存器为 32-bit 选择子
  7. 设置 SS:ESP 为 32-bit host 栈
  8. popad + pop gs/fs/es/ds + popf

后置条件:
  - CPU 处于 32-bit 保护模式
  - CS = SEL_HOST_CS32
  - SS = SEL_HOST_SS32
  - 所有通用寄存器值与切换前一致

返回值:
  - EAX = 0: 成功
  - EAX = SWITCH_ERR_GP: #GP 在切换中发生并已恢复
```

### `l1_pm_to_rm` 规格

```
前置条件:
  - CPU 处于保护模式

执行步骤:
  1. cli
  2. pushad + push ds/es/fs/gs + pushf（保存 PM 上下文）
  3. 记录 SWITCH_CONTROL.pm_* 字段
  4. 加载 16-bit 过渡段选择子
  5. 清除 CR0.PE
  6. Far jump 回 16-bit RM 段地址
  7. 恢复 RM 段寄存器（从 SWITCH_CONTROL.rm_* 读取）
  8. 恢复 RM SS:ESP
  9. lidt [rm_idt_ptr]（恢复 RM IVT: base=0, limit=3FFh）
  10. popf + pop gs/fs/es/ds + popad

后置条件:
  - CPU 处于实模式
  - IDT 已恢复为 RM IVT
  - 所有通用寄存器值恢复到切换前状态

返回值:
  - EAX = 0: 成功
  - EAX = SWITCH_ERR_GP: #GP 异常
```

---

## 4. 性能约束

| 指标            | 目标值       | 说明                |
| --------------- | ------------ | ------------------- |
| RM→PM 切换延迟  | < 300 clocks | 不含上下文保存/恢复 |
| PM→RM 切换延迟  | < 350 clocks | PM→RM 更复杂        |
| 快速切换延迟    | < 200 clocks | 最小化寄存器保存    |
| 上下文保存/恢复 | < 50 clocks  | pushad/popad 开销   |

---

## 5. 错误处理规格

| 错误              | 条件                  | 行为                                          |
| ----------------- | --------------------- | --------------------------------------------- |
| #GP during RM→PM  | CR0.PE=1 后选择子无效 | 清除 PE，far jump 回 RM，返回 SWITCH_ERR_GP   |
| #GP during PM→RM  | 段寄存器无效          | 设置 PE，far jump 回 PM，返回 SWITCH_ERR_GP   |
| NMI during switch | 不可屏蔽中断          | NMI handler 检测 switch_phase，延迟处理或恢复 |
| V86 mode detected | CPU 在 V86 模式       | CR0 写入触发 #GP，返回 SWITCH_ERR_V86         |
| Stack switch fail | 目标栈不可用或已被锁定 | 返回 SWITCH_ERR_STACK                          |

**错误码**：

| 常量             | 值  | 说明            |
| ---------------- | --- | --------------- |
| SWITCH_OK        | 0   | 切换成功        |
| SWITCH_ERR_GP    | 1   | #GP 在切换中    |
| SWITCH_ERR_V86   | 2   | 检测到 V86 模式 |
| SWITCH_ERR_STACK | 3   | 栈切换失败      |

---

## 6. 验收标准

### Given/When/Then 列表

| #   | Given                       | When             | Then                             |
| --- | --------------------------- | ---------------- | -------------------------------- |
| 1   | CPU 在实模式                | 调用 l1_rm_to_pm | CPU 进入保护模式，EAX=0          |
| 2   | CPU 在保护模式              | 调用 l1_pm_to_rm | CPU 回到实模式，EAX=0            |
| 3   | 切换前 EAX=12345678h        | 双向切换         | 切换后 EAX=12345678h             |
| 4   | 切换前 DS=1000h（RM）       | RM→PM            | DS 变为有效 32-bit 选择子        |
| 5   | 连续 1000 次双向切换        | —                | 无失败，无状态损坏               |
| 6   | #GP 在 RM→PM 中触发         | —                | 正确恢复到 RM，EAX=SWITCH_ERR_GP |
| 7   | V86 模式检测                | CR0 写入         | 返回 SWITCH_ERR_V86，不 crash    |
| 8   | RM→PM 延迟测量              | 计时             | < 300 clocks                     |
| 9   | PM→RM 后执行 INT 21h AH=09h | —                | 正确打印文本（DOS 系统正常）     |
