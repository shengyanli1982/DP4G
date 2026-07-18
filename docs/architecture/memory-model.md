# DP4G 内存模型与分页策略

> **文档类型**: Explanation + Reference  
> **目标读者**: 内存管理实施工程师、AI Agent  
> **状态**: draft

---

## 1. 物理内存布局

DP4G 运行在 x86 实模式 DOS 环境下，需要理解并利用完整的物理地址空间。

### 1.1 x86 物理地址空间总图

```
  4GB ┌────────────────────────────────────────────┐
      │                                            │
      │  Extended Memory (XMS 管理)                │
      │  - 客户端线性内存分配区                     │
      │  - 分页映射目标区                          │
      │                                            │
  1MB+├────────────────────────────────────────────┤  0x100000 (1MB)
64KB  │  HMA (High Memory Area)                    │  0xFFFF0 - 0x10FFEF
      │  - DOS 内核可迁入（通过 HIMEM.SYS）         │
      ├────────────────────────────────────────────┤  0xF0000 (960KB)
      │  System ROM BIOS                           │
      │  (只读，不可映射)                           │
      ├────────────────────────────────────────────┤  0xE0000 (896KB)
      │  Expansion ROM (VGA BIOS 等)               │
      ├────────────────────────────────────────────┤  0xC0000 (768KB)
 128KB│  UMB (Upper Memory Blocks)                 │
      │  - 设备驱动内存                            │
      │  - 可用于 RM 缓冲区                        │
      ├────────────────────────────────────────────┤  0xA0000 (640KB)
      │  Video Memory (VGA)                        │
      │  (0xA0000-0xBFFFF, 128KB)                  │
      ├────────────────────────────────────────────┤  0x10000 (64KB)
      │  Host 数据区 (DP4G 私有)                    │
      │  - GDT/IDT 存储                            │
      │  - Transfer Buffer                         │
      │  - DTA 缓冲区                              │
      │  - RM Stack                                │
      ├────────────────────────────────────────────┤  约 0x8000-0x10000
      │  Host 代码区 (DP4G 代码驻留)                │
      │  - L0-L7 代码段                            │
      ├────────────────────────────────────────────┤  约 0x1000-0x8000
      │  DOS 内核 + 驱动 + TSR                     │  (DOS 管理)
      ├────────────────────────────────────────────┤  0x00500
      │  DOS 数据区 (BDA, IVT)                     │
      ├────────────────────────────────────────────┤  0x00400
      │  IVT (Interrupt Vector Table)              │  0x00000 - 0x003FF
 0x0  └────────────────────────────────────────────┘  Null 页（保护）
```

### 1.2 Host 私有数据区详细布局

DP4G Host 在常规内存上方分配一块私有区域（通过 DOS `INT 21h, AH=48h` 分配），布局如下：

```
  Host 数据区基址 (由 DOS 分配)
  ┌────────────────────────────────────────────┐
  │  GDT (256 entries × 8B = 2KB)              │  +0000h
  │  ───────────────────────────────────────── │
  │  IDT (256 entries × 8B = 2KB)              │  +0800h
  │  ───────────────────────────────────────── │
  │  TSS (最小 104B)                           │  +1000h
  │  ───────────────────────────────────────── │
  │  PAD (对齐到 4KB 边界)                      │
  │  ───────────────────────────────────────── │
  │  Page Directory (4KB, 对齐)                │  +1000h (4KB aligned)
  │  ───────────────────────────────────────── │
  │  Page Tables (N × 4KB, 按需分配)           │  +2000h +
  │  ───────────────────────────────────────── │
  │  Transfer Buffer (典型 16KB)               │  可变
  │  - RM↔PM 数据交换用                        │
  │  ───────────────────────────────────────── │
  │  DTA Buffer (128B)                         │  可变
  │  ───────────────────────────────────────── │
  │  RM Stack (典型 4KB)                       │  可变
  │  ───────────────────────────────────────── │
  │  DPMI_CONTEXT (128B × 最大客户端数)         │  可变
  │  ───────────────────────────────────────── │
  │  IRCB Table (14B × 256 = 3.5KB)           │  可变
  │  ───────────────────────────────────────── │
  │  LDT Pool (256 entries × 8B = 2KB)         │  可变
  └────────────────────────────────────────────┘
```

---

## 2. 虚拟地址空间分配

DP4G 为客户端提供 4GB 线性地址空间（通过分页机制映射到物理内存）。

### 2.1 客户端虚拟地址空间布局

```
  0xFFFFFFFF ┌────────────────────────────────────────────┐
             │  保留区 (不可映射)                          │
             │  - Null Pointer Guard (最后 4KB 不可访问)   │
  0xFF000000 ├────────────────────────────────────────────┤
             │  Host 线性映射区 (4MB, 锁定)                │
             │  - DP4G 自身代码和数据                      │
             │  - 中断处理代码（必须常驻）                  │
  0xFE000000 ├────────────────────────────────────────────┤
             │  保留 (未来扩展)                            │
  0xC0000000 ├────────────────────────────────────────────┤
             │                                            │
             │  客户端堆（Heap）                           │
             │  - 动态分配内存（malloc/free）              │
             │  - 向上增长                                 │
             │                                            │
             │        ↑ 堆增长方向                        │
             │                                            │
  Client DS  ├────────────────────────────────────────────┤  由加载器设置
  Selector   │  客户端数据段                               │
             │  - 全局变量、BSS                            │
  Client CS  ├────────────────────────────────────────────┤
  Selector   │  客户端代码段                               │
             │  - 加载的程序指令                            │
  0x00400000 ├────────────────────────────────────────────┤
             │  共享内存区 (可选)                           │
             │  - RM↔PM Transfer Buffer 映射               │
  0x00100000 ├────────────────────────────────────────────┤
             │  客户端栈（Stack）                           │
             │  - 向下增长                                 │
             │                                            │
             │        ↓ 栈增长方向                        │
             │                                            │
  0x00010000 ├────────────────────────────────────────────┤
             │  Null Pointer Guard (64KB)                 │
             │  - 不可读/不可写，捕获空指针访问             │
  0x00000000 └────────────────────────────────────────────┘
```

### 2.2 地址空间分配策略

| 区域       | 虚拟地址范围              | 大小           | 属性          | 说明          |
| ---------- | ------------------------- | -------------- | ------------- | ------------- |
| Null Guard | `0x00000000`–`0x0000FFFF` | 64KB           | 不可访问      | 捕获空指针    |
| 客户端栈   | `0x00010000`–`0x000FFFFF` | 1MB（可配置）  | R/W           | 向下增长      |
| 共享区     | `0x00100000`–`0x003FFFFF` | 3MB            | R/W           | 可选          |
| 客户端代码 | `0x00400000`+             | 可变           | R/E           | 由加载器映射  |
| 客户端数据 | 代码段后                  | 可变           | R/W           | 含 BSS        |
| 堆         | `0xC0000000`向下          | Up to 1GB      | R/W           | 按需扩展      |
| 保留       | `0xFE000000`–`0xFF000000` | 16MB           | —             | 未来使用      |
| Host 映射  | `0xFF000000`–`0xFFFFFFFF` | 16MB（可配置） | R/W/X, Locked | Host 代码常驻 |

---

## 3. 分页机制

### 3.1 二级分页架构

x86 80386 使用二级分页：Page Directory → Page Table → Physical Page。

```
CR3 (Page Directory Base)
     │
     ▼
┌───────────────────────────────────────┐
│  Page Directory (1024 entries × 4B)   │  4KB, 4KB 对齐
│  PDE[0] .. PDE[1023]                  │
└───────┬───────────────────────────────┘
        │ PDE[i] → 页表基址
        ▼
┌───────────────────────────────────────┐
│  Page Table (1024 entries × 4B)       │  4KB, 4KB 对齐
│  PTE[0] .. PTE[1023]                  │
│  每条目映射一页（4KB）                 │
└───────┬───────────────────────────────┘
        │ PTE[j] → 物理页帧基址
        ▼
┌───────────────────────────────────────┐
│  Physical Page (4KB = 4096 bytes)     │
└───────────────────────────────────────┘

虚拟地址分解：
  Bit 31-22: Page Directory Index (10 bits, PDE[i])
  Bit 21-12: Page Table Index    (10 bits, PTE[j])
  Bit 11-0:  Page Offset          (12 bits, 页内偏移)
```

### 3.2 页目录/页表条目属性

| 属性位 | 名称     | DP4G 使用                                           |
| ------ | -------- | --------------------------------------------------- |
| Bit 0  | Present  | 1=页已映射，0=触发 Page Fault                       |
| Bit 1  | R/W      | 1=可写，0=只读（代码段默认只读）                    |
| Bit 2  | U/S      | 1=Ring 3 可访问（客户端页），0=仅 Ring 0（Host 页） |
| Bit 3  | PWT      | 0（禁用 Write-Through，使用 Write-Back）            |
| Bit 4  | PCD      | 0（正常缓存）; 视频内存映射设为 1                   |
| Bit 5  | Accessed | 由 CPU 自动设置（需求分页时可用）                   |
| Bit 6  | Dirty    | 由 CPU 自动设置（需求分页时可用）                   |
| Bit 7  | PSE      | 0（MVP 不使用 4MB 大页）                            |
| Bit 8  | Global   | 1=Host 页（常驻 TLB），0=客户端页                   |

### 3.3 页映射策略

| 映射目标        | 页属性                 | 说明                            |
| --------------- | ---------------------- | ------------------------------- |
| Host 代码/数据  | P=1, R/W=1, U/S=0, G=1 | Ring 0 可访问，全局页，常驻 TLB |
| 客户端代码段    | P=1, R/W=0, U/S=1, G=0 | Ring 3 只读                     |
| 客户端数据段    | P=1, R/W=1, U/S=1, G=0 | Ring 3 可读写                   |
| 客户端栈        | P=1, R/W=1, U/S=1, G=0 | Ring 3 可读写                   |
| Null Guard      | P=0                    | 触发 #PF，报告空指针访问        |
| Transfer Buffer | P=1, R/W=1, U/S=0, G=1 | Host 和客户端均可访问           |
| 中断处理代码    | P=1, R/W=1, U/S=0, G=1 | 锁定 + 全局                     |

---

## 4. XMS 后端对接

DP4G 通过 XMS（Extended Memory Specification）获取物理内存。XMS 由 `HIMEM.SYS` 驱动提供。

### 4.1 XMS 操作流程

```
1. 检测 XMS 可用性
   - INT 2Fh, AX=4300h → AL=80h 表示可用
   - INT 2Fh, AX=4310h → 获取 XMS driver 入口（ES:BX）

2. 请求 A20 Gate
   - XMS Function 05h: Local Enable A20
   - XMS Function 06h: Local Disable A20
   - XMS Function 07h: Query A20 State

3. 分配扩展内存
   - XMS Function 09h: Allocate Extended Memory Block
     - DX = 请求大小（KB）
     - 返回: DX = handle, AX = 1 成功 / 0 失败（BL = 错误码）

4. 移动内存（物理读写）
   - XMS Function 0Bh: Move Extended Memory Block
     - 通过 EMB (Extended Memory Block) 描述结构指定源/目标

5. 释放扩展内存
   - XMS Function 0Ah: Free Extended Memory Block
     - DX = handle
```

### 4.2 XMS EMB 描述结构

```c
/* XMS 移动块描述结构（wasm 和 C 侧一致） */
#pragma pack(push, 1)
typedef struct {
    unsigned long  length;       /* 移动字节数（必须为偶数） */
    unsigned short src_handle;   /* 源端 XMS handle（0=常规内存） */
    unsigned long  src_offset;   /* 源端偏移 */
    unsigned short dst_handle;   /* 目标 XMS handle（0=常规内存） */
    unsigned long  dst_offset;   /* 目标偏移 */
} XMS_EMB;
#pragma pack(pop)
```

### 4.3 XMS 内存分配策略

DP4G 在启动时一次性从 XMS 分配最大可用内存块，然后在内部进行子分配：

```
XMS 大内存块（一次分配，典型 16MB-64MB）
├── 客户端堆空间（按需分配给客户端）
├── 页表存储空间（按需扩展）
├── 锁定内存区（中断代码，一次性锁定）
└── 预留空间（未来扩展）
```

**为什么一次性分配**：

- XMS 分配/释放代价较高（涉及 BIOS 调用）
- 简化内存管理（不需要处理 XMS 碎片）
- 与分页结合后，物理内存由 DP4G 内部管理

---

## 5. 内存分配器 API 设计

### 5.1 Linear Memory Allocator（线性内存分配器）

这是 L3 内存管理器的核心 API，供客户端和 Host 内部使用。

```c
/* === 分配器类型 === */

/* 内存分配标志 */
#define MEM_ALLOC_FIXED     0x0001U    /* 锁定在物理内存（不可换出） */
#define MEM_ALLOC_ZERO      0x0002U    /* 分配后清零 */
#define MEM_ALLOC_TOP       0x0004U    /* 从地址空间顶部向下分配 */

/* 返回值 */
#define MEM_OK              0
#define MEM_ERR_NO_MEM      1          /* 内存不足 */
#define MEM_ERR_INVALID     2          /* 无效参数 */
#define MEM_ERR_LOCKED      3          /* 锁定页面数超限 */

/* === 线性内存分配 API === */

/**
 * 分配线性内存块
 * @param size      请求大小（bytes，向上对齐到 4KB）
 * @param flags     MEM_ALLOC_* 标志组合
 * @param linear    [out] 返回的线性地址
 * @param handle    [out] 返回的内存块 handle
 * @return MEM_OK 或错误码
 */
int mem_alloc_linear(unsigned long size, unsigned short flags,
                     unsigned long *linear, unsigned long *handle);

/**
 * 释放线性内存块
 * @param handle    内存块 handle（由 mem_alloc_linear 返回）
 * @return MEM_OK 或错误码
 */
int mem_free_linear(unsigned long handle);

/**
 * 修改已分配块的大小
 * @param handle    内存块 handle
 * @param new_size  新大小（bytes）
 * @return MEM_OK 或错误码
 */
int mem_realloc_linear(unsigned long handle, unsigned long new_size);

/**
 * 锁定线性页（Pin 到物理内存，不可换出）
 * @param linear    线性地址（页对齐）
 * @param size      锁定范围大小（bytes）
 * @return MEM_OK 或错误码
 */
int mem_lock_pages(unsigned long linear, unsigned long size);

/**
 * 解锁线性页
 * @param linear    线性地址（页对齐）
 * @param size      解锁范围大小（bytes）
 * @return MEM_OK 或错误码
 */
int mem_unlock_pages(unsigned long linear, unsigned long size);

/**
 * 查询内存信息
 * @param max_free  [out] 最大连续空闲块大小
 * @param total_free[out] 总空闲内存
 * @return MEM_OK
 */
int mem_query(unsigned long *max_free, unsigned long *total_free);
```

### 5.2 Descriptor Allocator（描述符分配器）

专门管理 GDT/LDT 描述符的分配。

```c
/* === 描述符分配 API === */

/**
 * 分配一个描述符 selector
 * @param base      段基址
 * @param limit     段限长
 * @param access    访问权限字节
 * @param flags     标志字节（G, D/B 等）
 * @param selector  [out] 返回的 selector 值
 * @return MEM_OK 或错误码
 */
int desc_alloc(unsigned long base, unsigned long limit,
               unsigned char access, unsigned char flags,
               unsigned short *selector);

/**
 * 释放描述符
 * @param selector  要释放的 selector
 * @return MEM_OK 或错误码
 */
int desc_free(unsigned short selector);

/**
 * 修改已有描述符的基址
 * @param selector  目标描述符
 * @param new_base  新基址
 * @return MEM_OK 或错误码
 */
int desc_set_base(unsigned short selector, unsigned long new_base);

/**
 * 修改已有描述符的限长
 * @param selector  目标描述符
 * @param new_limit 新限长
 * @return MEM_OK 或错误码
 */
int desc_set_limit(unsigned short selector, unsigned long new_limit);

/**
 * 查询描述符信息
 * @param selector  目标描述符
 * @param info      [out] 描述符信息
 * @return MEM_OK 或错误码
 */
int desc_query(unsigned short selector, GDT_ENTRY *info);
```

### 5.3 Page Manager（页管理器）

底层页表操作接口。

```c
/* === 页管理 API === */

/**
 * 映射虚拟页到物理页
 * @param vaddr     虚拟地址（自动页对齐）
 * @param paddr     物理地址（自动页对齐）
 * @param flags     PG_PRESENT | PG_READWRITE | PG_USER 等
 * @return MEM_OK 或错误码
 */
int page_map(unsigned long vaddr, unsigned long paddr, unsigned long flags);

/**
 * 解除虚拟页映射
 * @param vaddr     虚拟地址
 * @return MEM_OK 或错误码
 */
int page_unmap(unsigned long vaddr);

/**
 * 查询虚拟地址的物理映射
 * @param vaddr     虚拟地址
 * @param paddr     [out] 物理地址（页对齐）
 * @param flags     [out] 页属性
 * @return MEM_OK 或 MEM_ERR_INVALID（未映射）
 */
int page_query(unsigned long vaddr, unsigned long *paddr, unsigned long *flags);

/**
 * 分配物理页帧（从 XMS 池中）
 * @param count     请求页数
 * @param first_page[out] 首个物理页帧号
 * @return MEM_OK 或 MEM_ERR_NO_MEM
 */
int page_alloc_frames(unsigned int count, unsigned long *first_page);

/**
 * 释放物理页帧
 * @param first_page 首个物理页帧号
 * @param count     释放页数
 */
void page_free_frames(unsigned long first_page, unsigned int count);

/**
 * 刷新 TLB（修改 CR3 触发全刷新）
 * 调用时机：页表变更后必须调用
 */
void page_flush_tlb(void);
```

---

## 6. 锁定内存管理

### 6.1 为什么需要锁定内存

在分页系统中，页面可能被换出到磁盘（Demand Paging）。但以下代码/数据**必须常驻物理内存**，因为在缺页异常处理过程中无法进行磁盘 I/O：

- 中断处理代码（IDT 中的 handler）
- 模式切换代码（L1）
- 中断反射代码（L4）
- 页表本身的结构（否则 Page Fault 无法处理）
- GDT/IDT/TSS 数据结构

### 6.2 引用计数机制

每个物理页帧维护一个锁定引用计数：

```
物理页帧 #N:
  lock_count = 3    ← 有 3 个模块锁定了这一页
  可换出? NO        ← lock_count > 0 时不可换出

当 lock_count 降为 0:
  可换出? YES       ← 可以按需换出
```

```c
/* 页帧锁定状态 */
typedef struct {
    unsigned long  frame;        /* 物理页帧号 */
    unsigned short lock_count;   /* 锁定引用计数 */
    unsigned char  flags;        /* 页属性 */
    unsigned char  reserved;
} PAGE_FRAME_INFO;

/**
 * 锁定指定线性地址范围的所有页
 * 引用计数 +1，保证物理页不被换出
 */
int lock_region(unsigned long vaddr, unsigned long size);

/**
 * 解锁指定线性地址范围
 * 引用计数 -1，如果降为 0 则允许换出
 */
int unlock_region(unsigned long vaddr, unsigned long size);

/**
 * 查询页的锁定状态
 * @return 锁定引用计数，0 表示未锁定
 */
unsigned short query_lock_count(unsigned long vaddr);
```

### 6.3 锁定内存预算

| 区域               | 预计大小  | 锁定原因                 |
| ------------------ | --------- | ------------------------ |
| DP4G Host 代码     | ~16KB     | 中断/切换处理代码        |
| GDT                | 2KB       | CPU 硬件引用             |
| IDT                | 2KB       | CPU 硬件引用             |
| TSS                | 104B      | CPU 硬件引用（任务切换） |
| Page Directory     | 4KB       | 页表结构本身             |
| Page Tables (活跃) | ~8KB      | 页表结构本身             |
| Transfer Buffer    | 16KB      | RM↔PM 数据交换           |
| RM Stack           | 4KB       | 中断处理用栈             |
| **总计（最低）**   | **~50KB** | —                        |

---

## 7. 内存分配器内部算法

### 7.1 线性内存 Free List（首最佳适应）

```c
/* 空闲块链表节点 */
typedef struct FREE_BLOCK_s {
    unsigned long  base;        /* 块起始线性地址 */
    unsigned long  size;        /* 块大小（bytes） */
    struct FREE_BLOCK_s *next;  /* 下一个空闲块 */
} FREE_BLOCK;

/* 分配算法伪代码 */
int mem_alloc_linear(unsigned long size, unsigned short flags,
                     unsigned long *linear, unsigned long *handle)
{
    /* 1. 对齐 size 到 4KB 边界 */
    unsigned long aligned_size = ALIGN_UP(size, PAGE_SIZE);

    /* 2. 遍历 free_list，查找首个适配块（Best-Fit） */
    FREE_BLOCK *best = NULL;
    FREE_BLOCK *curr = free_list_head;
    while (curr != NULL) {
        if (curr->size >= aligned_size) {
            if (best == NULL || curr->size < best->size) {
                best = curr;
            }
        }
        curr = curr->next;
    }

    /* 3. 未找到 → 返回 MEM_ERR_NO_MEM */
    if (best == NULL) return MEM_ERR_NO_MEM;

    /* 4. 从 best 块中切分出请求大小 */
    unsigned long alloc_base = best->base;
    best->base += aligned_size;
    best->size -= aligned_size;

    /* 5. 如果 best 块耗尽，从链表中移除 */
    if (best->size == 0) remove_from_list(best);

    /* 6. 建立页映射 */
    for (unsigned long off = 0; off < aligned_size; off += PAGE_SIZE) {
        unsigned long pframe = page_alloc_frame();
        page_map(alloc_base + off, pframe << 12, PG_PRESENT | PG_RW | PG_USER);
    }

    /* 7. 如果 flags & MEM_ALLOC_ZERO，清零 */
    /* 8. 如果 flags & MEM_ALLOC_FIXED，锁定 */

    /* 9. 返回结果 */
    *linear = alloc_base;
    *handle = record_alloc(alloc_base, aligned_size);
    return MEM_OK;
}
```

### 7.2 描述符分配（顺序搜索）

```c
int desc_alloc(unsigned long base, unsigned long limit,
               unsigned char access, unsigned char flags,
               unsigned short *selector)
{
    /* 从 GDT_FIXED_COUNT 开始搜索空闲槽位 */
    for (int i = GDT_FIXED_COUNT; i < GDT_MAX_ENTRIES; i++) {
        if (!(gdt->entries[i].access & ACCESS_PRESENT)) {
            /* 找到空闲槽，填充描述符 */
            gdt_set_entry(&gdt->entries[i], base, limit, access, flags);
            *selector = (unsigned short)(i * GDT_ENTRY_SIZE);
            return MEM_OK;
        }
    }
    return MEM_ERR_NO_MEM;  /* GDT 已满 */
}
```

---

## 8. 已知限制与决策

| 项目                 | 决策                       | 理由                                       |
| -------------------- | -------------------------- | ------------------------------------------ |
| 不使用 4MB 大页      | MVP 仅使用 4KB 页          | 80386 不支持 PSE（80486+），且大页粒度粗糙 |
| 不实现 Demand Paging | MVP 物理内存耗尽时直接失败 | 避免实现 swap 的复杂性                     |
| 单客户端             | 无需多客户端内存隔离       | MVP 简化                                   |
| XMS 唯一后端         | 不混合使用 EMS             | EMS 页帧窗口管理复杂，XMS 更直接           |
| Free List 非线程安全 | 单客户端模式下无竞争       | 如需多客户端，需加锁                       |
