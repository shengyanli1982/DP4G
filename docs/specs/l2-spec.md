# L2 DPMI 服务分发器规格

> 定义 L2 层（DPMI 服务分发器）的模块边界、API 规格、性能约束、错误处理和验收标准。

---

## 1. 模块责任边界

### 做什么

- 注册 INT 31h Trap Gate 到 IDT
- 根据 AX 寄存器中的功能号（0000h ~ 0B03h）分发到对应 handler
- 使用跳转表实现 O(1) 分发
- 管理错误返回（Carry Flag + AX = 错误码）
- 处理未实现功能的统一返回
- 提供 INT 2Fh AX=1687h 入口点
- 保存/恢复客户端上下文

### 不做什么

- 不实现具体 DPMI 功能逻辑（委托给 L3~L6）
- 不执行模式切换（由 L1 负责）
- 不直接操作 GDT/LDT/页表（由 L3 负责）
- 不处理中断反射（由 L4 负责）

---

## 2. 初始化流程规格

1. 注册 INT 31h IDT entry：
    - Type = Trap Gate (0Fh)
    - DPL = 3（允许 Ring 3 客户端触发）
    - Selector = Host CS
    - Offset = int31h_entry
2. 注册 INT 2Fh hook（链式安装）
3. 初始化 dispatch_table（256 + entries，填充 handler 地址或 unsupported handler）
4. 注册版本信息（DPMI 0.9, CPU 386+）

---

## 3. API 规格

### INT 31h 入口规格

```
触发条件:
  客户端执行 INT 31h（Trap Gate，Ring 3 → Ring 0）

入口状态:
  CS = Host CS（Ring 0 代码段）
  SS = Ring 0 SS
  DS, ES = 客户端值（需切换后才能访问 host 数据）

返回规格:
  成功: CF = 0, 寄存器按各功能规格设置
  失败: CF = 1, AX = 错误码
```

### 分发跳转表规格

| 功能号范围    | Handler 映射        | 说明              |
| ------------- | ------------------- | ----------------- |
| 0000h ~ 000Dh | Group 0x00 handlers | LDT 管理          |
| 0100h ~ 0102h | Group 0x01 handlers | DOS 内存          |
| 0200h ~ 0205h | Group 0x02 handlers | 中断服务          |
| 0300h ~ 0306h | Group 0x03 handlers | 翻译服务          |
| 0400h         | Group 0x04 handler  | 版本              |
| 0500h ~ 0503h | Group 0x05 handlers | 内存管理          |
| 0600h ~ 0604h | Group 0x06 handlers | 页锁定            |
| 0702h ~ 0703h | Group 0x07 handlers | 需求分页（可选）  |
| 0800h         | Group 0x08 handler  | 物理映射          |
| 0900h ~ 0902h | Group 0x09 handlers | 虚拟中断          |
| 0A00h         | Group 0x0A handler  | 厂商 API          |
| 0B00h ~ 0B03h | Group 0x0B handlers | 调试寄存器        |
| 其他所有值    | func_unsupported    | 返回 8001h + CF=1 |

### 函数号→handler 完整映射

```
完整覆盖范围: 0000h ~ 0B03h

Group 0x00 (LDT):
  0000h → l3_alloc_ldt_descriptors
  0001h → l3_free_ldt_descriptor
  0002h → l3_segment_to_descriptor
  0003h → l3_get_selector_increment  (永远成功)
  0006h → l3_get_segment_base
  0007h → l3_set_segment_base
  0008h → l3_set_segment_limit
  0009h → l3_set_access_rights
  000Ah → l3_create_cs_alias
  000Bh → l3_get_descriptor
  000Ch → l3_set_descriptor
  000Dh → l3_alloc_specific_descriptor

Group 0x01 (DOS Memory):
  0100h → l3_alloc_dos_memory
  0101h → l3_free_dos_memory
  0102h → l3_resize_dos_memory

Group 0x02 (Interrupts):
  0200h → l4_get_rm_int_vector
  0201h → l4_set_rm_int_vector
  0202h → l4_get_pm_exception_handler
  0203h → l4_set_pm_exception_handler
  0204h → l4_get_pm_int_vector
  0205h → l4_set_pm_int_vector

Group 0x03 (Translation):
  0300h → l4_simulate_rm_interrupt
  0301h → l4_call_rm_far
  0302h → l4_call_rm_iret
  0303h → l4_alloc_callback
  0304h → l4_free_callback
  0305h → l4_get_state_save_addrs
  0306h → l4_get_raw_mode_switch

Group 0x04:
  0400h → l2_get_version (本地处理)

Group 0x05 (Memory):
  0500h → l3_get_free_memory_info
  0501h → l3_alloc_memory
  0502h → l3_free_memory
  0503h → l3_resize_memory

Group 0x06 (Page Lock):
  0600h → l3_lock_pages
  0601h → l3_unlock_pages
  0602h → l3_mark_rm_pageable
  0603h → l3_relock_rm
  0604h → l3_get_page_size

Group 0x07 (Demand Paging):
  0702h → func_optional (返回 8001h)
  0703h → func_optional

Group 0x08:
  0800h → l3_physical_address_mapping

Group 0x09 (Virtual IRQ):
  0900h → l4_get_disable_virq
  0901h → l4_get_enable_virq
  0902h → l4_get_virq_state

Group 0x0A:
  0A00h → func_unsupported

Group 0x0B (Debug):
  0B00h ~ 0B03h → func_unsupported (可选实现)
```

### 参数传递规格

| 寄存器 | 典型角色   | 约束                                        |
| ------ | ---------- | ------------------------------------------- |
| AX     | 功能号     | 入口处读取，返回时可能改为结果/错误码       |
| BX     | 参数 1     | selector / interrupt number / size high     |
| CX     | 参数 2     | count / size low                            |
| DX     | 参数 3     | —                                           |
| SI     | 参数 4     | 常与 DI 组合为 selector:offset 或 32-bit 值 |
| DI     | 参数 5     | —                                           |
| ES:EDI | 缓冲区指针 | PM 线性地址（selector:offset 形式）          |

### 错误返回规格

```
未实现服务:
  AX = 8001h (DPMI_ERR_NOT_SUPPORTED)
  CF = 1

参数错误:
  AX = 8021h (DPMI_ERR_INVALID_VALUE) 或
  AX = 8022h (DPMI_ERR_INVALID_SELECTOR)
  CF = 1

资源不足:
  AX = 8010h (DPMI_ERR_RESOURCE_UNAVAIL)
  CF = 1

成功:
  CF = 0
  AX = 结果值（按各 function 规格）
```

### INT 2Fh AX=1687h 返回值规格

| 寄存器 | 返回值                               |
| ------ | ------------------------------------ |
| AX     | 0000h（成功）                        |
| BX     | 0001h（bit 0=1: 支持 32-bit 客户端） |
| CL     | 03h（CPU: 80386）或更高              |
| DH     | 0（DPMI 主版本号 v0.9）              |
| DL     | 9（DPMI 次版本号）                   |
| SI     | Host 私有数据段落数                  |
| ES:DI  | 保护模式入口点地址                   |

---

## 4. 性能约束

| 指标            | 目标值       | 说明                            |
| --------------- | ------------ | ------------------------------- |
| 分发 overhead   | < 100 clocks | 仅分发逻辑（不含 handler 执行） |
| 跳转表查找      | < 20 clocks  | 单次数组索引                    |
| 上下文保存/恢复 | < 80 clocks  | pushad + push ds/es             |
| 未实现服务处理  | < 30 clocks  | 直接设值返回                    |

---

## 5. 错误处理规格

| 错误码 | 触发条件                            | 说明                        |
| ------ | ----------------------------------- | --------------------------- |
| 8001h  | AX 功能号在跳转表中指向 unsupported | 不支持的 function           |
| 8021h  | 参数超出合法范围                    | 如 CX=0 请求分配 0 个描述符 |
| 8022h  | selector 不在有效 LDT/GDT 范围      | 如 BX=FFFFh                 |
| 8010h  | L3/L4 返回资源不足                  | 内存/描述符耗尽             |

---

## 6. 验收标准

### Given/When/Then 列表

| #   | Given                      | When               | Then                        |
| --- | -------------------------- | ------------------ | --------------------------- |
| 1   | INT 31h Trap Gate 已注册   | 客户端执行 INT 31h | 正确进入 int31h_entry       |
| 2   | AX=0003h                   | 执行 INT 31h       | CF=0, AX=selector increment |
| 3   | AX=0400h                   | 执行 INT 31h       | CF=0, AH=0, AL=9, CL=03h+   |
| 4   | AX=FFFFh（无效）           | 执行 INT 31h       | CF=1, AX=8001h              |
| 5   | AX=0000h, CX=0             | 执行 INT 31h       | CF=1, AX=8021h（无效参数）  |
| 6   | AX=0006h, BX=无效 selector | 执行 INT 31h       | CF=1, AX=8022h              |
| 7   | INT 2Fh AX=1687h           | 执行 INT 2Fh       | AX=0, BX=1, version=0.9     |
| 8   | 分发 overhead 测量         | 计时               | < 100 clocks                |
