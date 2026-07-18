# L4 中断反射层规格

> 定义 L4 层（中断反射层）的模块边界、API 规格、性能约束、错误处理和验收标准。

---

## 1. 模块责任边界

### 做什么

- 实现 PM → RM 中断反射（硬件中断、软件中断）
- 实现 RM → PM Call-Back 机制
- 管理 RM/PM 中断向量表
- 实现虚拟中断状态（Get/Enable/Disable Virtual IRQ）
- 管理 Locked PM Stack（4KB，首次中断自动切换）
- 处理中断重入（重入计数 + 独立 RMCS buffer）
- IRQ 级联管理（PIC1 IRQ 0-7, PIC2 IRQ 8-15）
- 模拟 `cli`/`sti` 指令（通过 #GP 捕获）

### 不做什么

- 不进行 DPMI 分发（由 L2 负责）
- 不管理 GDT/LDT/内存（由 L3 负责）
- 不处理 DOS 调用翻译（由 L5 负责）
- 不进行 RM↔PM 基础切换（由 L1 负责）

---

## 2. 初始化流程规格

1. 保存 RM IVT（中断向量表，base=0，256×4 bytes）
2. 注册 PM IDT entries 用于硬件中断反射
3. 初始化 PIC1/PIC2（ICW1-ICW4, 中断向量基址）
4. 初始化 IRCB 数组（256 entries，默认 auto-reflect）
5. 分配 Locked PM Stack（4KB，页面锁定）
6. 分配 RM Stack（≥ 512 bytes，页面锁定）
7. 分配重入 RMCS buffers（MAX_REENTRY=3 个独立 buffer）
8. 清零重入计数
9. 安装 #GP handler（用于捕获 cli/sti）
10. 初始化虚拟 IF = 1

---

## 3. API 规格

### 中断向量管理 API

| 函数                                         | 参数                  | 返回值             | 对应 DPMI |
| -------------------------------------------- | --------------------- | ------------------ | --------- |
| `l4_get_rm_int_vector(int_num)`              | int_num: u8           | seg: u16, off: u16 | 0200h     |
| `l4_set_rm_int_vector(int_num, seg, off)`    | int_num, seg, off     | 0=成功             | 0201h     |
| `l4_get_pm_exception_handler(exc_num)`       | exc: u8 (0-0Fh)       | sel: u16, off: u32 | 0202h     |
| `l4_set_pm_exception_handler(exc, sel, off)` | exc, sel, off         | 0=成功             | 0203h     |
| `l4_get_pm_int_vector(int_num)`              | int_num: u8 (20h-FFh) | sel: u16, off: u32 | 0204h     |
| `l4_set_pm_int_vector(int_num, sel, off)`    | int_num, sel, off     | 0=成功             | 0205h     |

### 翻译服务 API

| 函数                                      | 参数                      | 返回值             | 对应 DPMI |
| ----------------------------------------- | ------------------------- | ------------------ | --------- |
| `l4_simulate_rm_interrupt(int_num, rmcs)` | int: u8, rmcs: RMCS\*     | 更新 rmcs          | 0300h     |
| `l4_call_rm_far(rmcs)`                    | rmcs: RMCS\*              | 更新 rmcs          | 0301h     |
| `l4_call_rm_iret(rmcs)`                   | rmcs: RMCS\*              | 更新 rmcs          | 0302h     |
| `l4_alloc_callback(pm_addr, rmcs, count)` | pm_addr, rmcs, count: u16 | seg: u16, off: u16 | 0303h     |
| `l4_free_callback(seg, off)`              | seg: u16, off: u16        | 0=成功             | 0304h     |

### 虚拟中断 API

| 函数                    | 参数 | 返回值         | 对应 DPMI |
| ----------------------- | ---- | -------------- | --------- |
| `l4_get_disable_virq()` | —    | prev_state: u8 | 0900h     |
| `l4_get_enable_virq()`  | —    | prev_state: u8 | 0901h     |
| `l4_get_virq_state()`   | —    | state: u8      | 0902h     |

### 状态地址 API

| 函数                        | 返回值                        | 对应 DPMI |
| --------------------------- | ----------------------------- | --------- |
| `l4_get_state_save_addrs()` | flags, RM addrs, PM addrs     | 0305h     |
| `l4_get_raw_mode_switch()`  | flags, RM→PM addr, PM→RM addr | 0306h     |

---

## 4. 中断反射流程规格

### PM → RM 硬件中断反射

```
1. IDT handler 入口 → 保存 PM 上下文
2. 确定中断号（每个 handler 有独立入口或公共入口+查表）
3. 重入检测:
   - reentry_count++
   - 首次: 切换到 Locked PM Stack (4KB)
   - 非首次: 保持当前栈（共享 Locked Stack）
4. 选择独立的 RMCS buffer（基于重入层级）
5. 填充 RMCS 结构（从 PM 上下文读取寄存器值）
6. 保存当前虚拟 IF → 设虚拟 IF = 0
7. 调用 l1_pm_to_rm
8. 在 RM 下设置 IVT 指向 RM handler
9. 执行 RM handler（通过 IRET 返回）
10. RM handler 返回后:
    - 保存 RM 返回状态到 RMCS
    - 调用 l1_rm_to_pm
    - reentry_count--
    - 非最终层: 不恢复栈
    - 最终层: 恢复原 PM Stack
    - 恢复虚拟 IF
    - 恢复 PM 上下文
    - IRETD 返回 PM 客户端
```

### RM → PM Call-Back

```
1. RM 代码 far call 到 callback_entry (RM 地址)
   此时 interrupts disabled (DPMI 规范)
2. 保存 RM 上下文到 RMCS
3. DS:ESI = RM SS:SP (调用者栈)
   ES:EDI = RMCS 指针
4. 调用 l1_rm_to_pm
5. 在 PM 下执行预设的 PM handler
6. PM handler 返回后调用 l1_pm_to_rm
7. 恢复 RM 上下文
8. retf 返回 RM 调用者
```

**Call-Back 约束**：

- 进入时 interrupts disabled
- Call-Back 最多分配数量由 RMCS buffer 数决定

---

## 5. 性能约束

| 指标               | 目标值       | 说明                     |
| ------------------ | ------------ | ------------------------ |
| 中断转发延迟       | < 200 clocks | 不含 RM handler 执行时间 |
| PM→RM 切换开销     | < 350 clocks | L1 层切换                |
| Call-Back 调用开销 | < 500 clocks | 含 RM↔PM 切换            |
| 虚拟 IF 操作       | < 10 clocks  | 内存读写                 |
| cli/sti 捕获延迟   | >= 300 clocks（CPU 硬性底线，非设计目标） | #GP 固有开销（无法优化） |

### IRQ 映射规格

| PIC  | IRQ      | INT 向量        |
| ---- | -------- | --------------- |
| PIC1 | IRQ 0    | INT 08h         |
| PIC1 | IRQ 1    | INT 09h         |
| PIC1 | IRQ 2    | PIC 级联线，不可编程。IRQ 8-15 通过从 PIC 映射到 INT 70h-77h |
| PIC1 | IRQ 3-7  | INT 0Bh-0Fh     |
| PIC2 | IRQ 8-15 | INT 70h-77h     |

---

## 6. 错误处理规格

| 错误              | 触发条件                        | 行为                             |
| ----------------- | ------------------------------- | -------------------------------- |
| 重入超限          | reentry_count > MAX_REENTRY (3) | 返回 DPMI_ERR_RESOURCE_UNAVAIL (0x8010) + CF=1 |
| Locked Stack 溢出 | ESP 距栈底 < 64 bytes           | Stack canary 检测，fatal 错误    |
| RMCS buffer 耗尽  | 所有 buffer 使用中              | 阻塞或拒绝（取决于策略）         |
| 无效中断号        | int_num > 255                   | 返回 DPMI_ERR_INVALID_VALUE      |
| #GP 非 cli/sti    | 其他指令触发 #GP                | 转发给 PM exception handler 链   |

### 重入深度约束

| 最大重入深度 | 可配置 | 默认值 | Locked Stack 需求 |
| ------------ | ------ | ------ | ----------------- |
| MAX_REENTRY  | 编译期 | 3      | 4KB（共享）       |

每层重入约消耗：

- RMCS buffer: 50 bytes (0x32h)
- 上下文保存: ~80 bytes (pushad + 段)
- handler 执行: 变化

**3 层重入总消耗估算**：约 700-900 bytes → 4KB 够用但余量有限。

---

## 7. 验收标准

### Given/When/Then 列表

| #   | Given                      | When             | Then                                 |
| --- | -------------------------- | ---------------- | ------------------------------------ |
| 1   | IRQ 0 触发（定时器）       | CPU 在 PM        | PM handler 被调用，执行后 IRETD 返回 |
| 2   | 未注册 PM int handler      | 中断触发         | Auto-reflect 到 RM IVT handler       |
| 3   | INT 21h 从 PM 执行         | IDT handler 捕获 | 进入 L5 DOS 桥接处理                 |
| 4   | Call-Back 分配成功         | RM 调用回调地址  | PM handler 正确执行                  |
| 5   | Call-Back 重入（中断嵌套） | 2 层嵌套         | 独立 RMCS buffer，数据不互相覆盖     |
| 6   | 3 层重入后第 4 次          | —                | 拒绝服务，返回错误                   |
| 7   | 虚拟 IF=0                  | 客户端执行 cli   | #GP 捕获，虚拟 IF 已为 0（幂等）     |
| 8   | 虚拟 IF=1                  | 客户端执行 sti   | 虚拟 IF 已经为 1                     |
| 9   | pushf 后检查 IF 位         | 虚拟 IF=0        | IF=1（真实 flags 不受影响）          |
| 10  | IRQ 2 级联触发             | PIC2 IRQ 8       | 正确路由到 INT 70h handler           |
| 11  | 中断转发延迟测量           | 计时             | < 200 clocks                         |
