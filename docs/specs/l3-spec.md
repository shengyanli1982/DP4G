# L3 内存管理器规格

> 定义 L3 层（内存管理器）的模块边界、API 规格、容量约束、错误处理和验收标准。

---

## 1. 模块责任边界

### 做什么

- 管理 GDT 描述符分配与回收（位图扫描 + 清零释放）
- 管理 LDT 描述符池（动态增长策略）
- 提供线性内存块的分配/释放/调整大小
- 页表管理：创建、映射、去映射
- 页锁定/解锁（引用计数制）
- XMS 驱动对接（物理内存后端）
- 实现 DPMI Group 0x00、0x01、0x05、0x06、0x08 的底层功能

### 不做什么

- 不进行模式切换（由 L1 负责）
- 不执行 DPMI 分发（由 L2 负责）
- 不处理中断（由 L4 负责）
- 不进行 DOS 调用翻译（由 L5 负责）

---

## 2. 初始化流程规格

1. 初始化 GDT 位图（前 8 个标记为已用 = 固定描述符）
2. 初始化 LDT 池（分配初始数组 + 位图）
3. 初始化内存块链表（空链表）
4. 初始化页表（如启用分页：创建 PDE self-mapping）
5. 检测 XMS 驱动可用性
6. 预分配 host 内部使用的固定内存区域

---

## 3. API 规格

### 描述符管理 API

| 函数                               | 参数          | 返回值                       | 约束                  |
| ---------------------------------- | ------------- | ---------------------------- | --------------------- |
| `l3_alloc_gdt_descriptor()`        | —             | selector (u16), 0=失败       | 从 index 8+ 开始分配  |
| `l3_free_gdt_descriptor(sel)`      | sel: u16      | —                            | 释放时清零描述符      |
| `l3_alloc_ldt_descriptor()`        | —             | selector (u16, TI=1), 0=失败 | 自动增长 LDT 池       |
| `l3_free_ldt_descriptor(sel)`      | sel: u16      | —                            | 释放描述符 + 回退位图 |
| `l3_alloc_ldt_descriptors(count)`  | count: u16    | base selector (u16), 0=失败  | 连续分配 count 个     |
| `l3_alloc_specific_descriptor(sel)`| sel: u16      | selector (u16), 0=失败       | 分配指定 selector 槽位 |
| `l3_get_selector_increment()`      | —             | increment (u16)              | 永远成功，返回 8      |
| `l3_create_cs_alias(code_sel)`     | code_sel: u16 | alias_sel: u16               | 创建代码段的数据别名  |
| `l3_segment_to_descriptor(rm_seg)` | rm_seg: u16   | selector: u16                | 不可释放/修改         |

### 段属性 API

| 函数                                       | 参数                        | 返回值    |
| ------------------------------------------ | --------------------------- | --------- |
| `l3_get_segment_base(sel)`                 | sel: u16                    | base: u32 |
| `l3_set_segment_base(sel, base)`           | sel: u16, base: u32         | 0=成功    |
| `l3_set_segment_limit(sel, limit)`         | sel: u16, limit: u32        | 0=成功    |
| `l3_set_access_rights(sel, access, attrs)` | sel, access: u8, attrs: u8  | 0=成功    |
| `l3_get_descriptor(sel, buf)`              | sel: u16, buf: GDT_ENTRY\*  | —         |
| `l3_set_descriptor(sel, desc)`             | sel: u16, desc: GDT_ENTRY\* | 0=成功    |

### 内存分配 API

| 函数                                                           | 参数                   | 返回值 | 对应 DPMI |
| -------------------------------------------------------------- | ---------------------- | ------ | --------- |
| `l3_alloc_memory(size, *linear, *handle)`                      | size: u32              | 0=成功 | 0501h     |
| `l3_free_memory(handle)`                                       | handle: u32            | 0=成功 | 0502h     |
| `l3_resize_memory(handle, new_size, *new_linear, *new_handle)` | handle, new_size       | 0=成功 | 0503h     |
| `l3_get_free_memory_info(buf)`                                 | buf: u32\* (30h bytes) | —      | 0500h     |

### DOS 内存 API

| 函数                                             | 参数           | 返回值 | 对应 DPMI |
| ------------------------------------------------ | -------------- | ------ | --------- |
| `l3_alloc_dos_memory(paras, *rm_seg, *sel)`      | paras: u16     | 0=成功 | 0100h     |
| `l3_free_dos_memory(sel)`                        | sel: u16       | 0=成功 | 0101h     |
| `l3_resize_dos_memory(sel, new_paras, *new_sel)` | sel, new_paras | 0=成功 | 0102h     |

### 页锁定 API

| 函数                                 | 参数                 | 返回值           | 对应 DPMI |
| ------------------------------------ | -------------------- | ---------------- | --------- |
| `l3_lock_pages(linear_addr, size)`   | addr: u32, size: u32 | 0=成功           | 0600h     |
| `l3_unlock_pages(linear_addr, size)` | addr: u32, size: u32 | 0=成功           | 0601h     |
| `l3_get_page_size()`                 | —                    | size: u32 (4096) | 0604h     |

### 物理映射 API

| 函数                                        | 参数                 | 返回值 | 对应 DPMI |
| ------------------------------------------- | -------------------- | ------ | --------- |
| `l3_physical_map(phys_addr, size, *linear)` | phys: u32, size: u32 | 0=成功 | 0800h     |

---

## 4. 容量约束

| 资源          | 最大值       | 可配置 | 说明                            |
| ------------- | ------------ | ------ | ------------------------------- |
| GDT 描述符    | 256          | 编译期 | 前 8 个固定保留                 |
| LDT 描述符    | 256          | 编译期 | 初始 32，自动增长               |
| LDT 增长步长  | 16           | 编译期 | 每次扩容增加 16 entries         |
| 页目录        | 1            | 固定   | 覆盖完整 4GB                    |
| 页表          | 1024         | 固定   | 每页表 1024 entries × 4KB = 4MB |
| 单块最大分配  | 物理内存总量 | —      | 受 XMS 可用内存限制             |
| 内存块总数    | 无硬限制     | —      | 链表管理，受可用 RAM 限制       |
| DOS 内存段落  | 0 ~ 0A000h   | —      | 常规内存 640KB 限制             |
| XMS handle 数 | 48（HIMEM.SYS 默认上限，实际范围 32-256） | — | 大量小块应合并分配         |

### 碎片管理策略

| 分配大小 | 策略      | 理由         |
| -------- | --------- | ------------ |
| < 64KB   | Best-fit  | 减少内部碎片 |
| ≥ 64KB   | First-fit | 减少搜索时间 |

### 限长对齐规则

| 条件                    | 对齐方式            |
| ----------------------- | ------------------- |
| limit ≤ 1MB (≤ 0xFFFFF) | 字节粒度（G=0）     |
| limit > 1MB             | 4KB 向上对齐（G=1） |

---

## 5. 错误处理规格

| 错误码                            | 触发条件              | 说明                 |
| --------------------------------- | --------------------- | -------------------- |
| DPMI_ERR_RESOURCE_UNAVAIL (8010h) | GDT/LDT 描述符耗尽    | 位图全 1             |
| DPMI_ERR_LINEAR_UNAVAIL (8012h)   | 线性地址空间不足      | 无法找到连续空闲区域 |
| DPMI_ERR_PHYSICAL_UNAVAIL (8013h) | 物理页不足            | XMS 已耗尽           |
| DPMI_ERR_INVALID_VALUE (8021h)    | count=0, size=0 等    | 参数不合法           |
| DPMI_ERR_INVALID_SELECTOR (8022h) | selector 不在有效范围 | 固定描述符或越界     |
| DPMI_ERR_INVALID_HANDLE (8024h)   | handle 不存在或已释放 | —                    |
| DPMI_ERR_LOCK_VIOLATION (8025h)   | lock_count 溢出       | 引用计数 > 65535     |

---

## 6. 验收标准

### Given/When/Then 列表

| #   | Given                               | When                 | Then                           |
| --- | ----------------------------------- | -------------------- | ------------------------------ |
| 1   | GDT 位图初始化完成                  | 分配 1 个描述符      | 返回 index=8 的 selector (43h) |
| 2   | 已分配 248 个描述符                 | 再分配 1 个          | 返回最后一个可用 selector      |
| 3   | GDT 已满（256 个）                  | 尝试分配             | 返回 0（失败），错误码 8010h   |
| 4   | 释放一个描述符                      | 再次分配             | 复用释放的 selector            |
| 5   | 释放后访问描述符                    | 读回 base/limit      | 返回 0（已清零）               |
| 6   | LDT 使用超过 32 个                  | 自动增长             | 容量变为 48，分配继续          |
| 7   | 请求分配 4096 bytes                 | l3_alloc_memory      | 返回 4KB 对齐的线性地址        |
| 8   | 写入→读回分配的内存                 | —                    | 数据一致                       |
| 9   | 释放内存块                          | 重新分配             | 可复用空间                     |
| 10  | lock_pages 两次                     | unlock_pages 一次    | 页仍然锁定                     |
| 11  | unlock_pages 第二次                 | —                    | 页锁定标志清除                 |
| 12  | XMS 不可用                          | l3_alloc_memory      | 退化为直接映射，功能正常       |
| 13  | 设置 limit > 1MB                    | l3_set_segment_limit | G=1, limit 向上 4KB 对齐       |
| 14  | segment_to_descriptor(rm_seg=1000h) | —                    | 返回 selector, base=10000h     |
| 15  | LDT 已达到上限 256                  | 尝试分配描述符        | 返回 0 + DPMI_ERR_RESOURCE_UNAVAIL (0x8010) |
