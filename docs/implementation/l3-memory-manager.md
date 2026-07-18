# L3 内存管理器实施指南

> 本指南说明 DP4G 的 L3 层（内存管理器）实现要点。L3 负责 DPMI 内存服务（Group 0x05/0x06）的实现，包括 GDT 描述符池管理、LDT 分配、页表管理、XMS 对接。

---

## 1. 实现目标

- 管理 GDT 描述符分配与回收
- 管理 LDT 描述符池（动态增长）
- 实现线性地址空间的分配与释放（页表管理）
- 页锁定/解锁（引用计数制）
- 对接 XMS（INT 2Fh AX=4300h/4310h）作为物理内存后端
- 提供 DPMI Group 0x05（内存管理）和 Group 0x06（页锁定）的全部功能

---

## 2. 关键步骤

### 步骤 1：GDT 描述符管理

```c
/* GDT 描述符位图管理 */
#define GDT_MAX_ENTRIES  256   /* 最大描述符数 */
#define GDT_FIXED_COUNT  8     /* 固定描述符数（L0 初始化） */

/* 位图：1 = 已分配, 0 = 空闲 */
static u8 gdt_bitmap[GDT_MAX_ENTRIES / 8];

/*
 * 分配一个空闲 GDT 描述符
 * 返回：selector（已计算 RPL=3, TI=0）
 * 错误：返回 0（无效 selector）
 */
u16 l3_alloc_gdt_descriptor(void)
{
    int i;
    for (i = GDT_FIXED_COUNT; i < GDT_MAX_ENTRIES; i++) {
        int byte_idx = i / 8;
        int bit_idx = i % 8;
        if (!(gdt_bitmap[byte_idx] & (1 << bit_idx))) {
            gdt_bitmap[byte_idx] |= (1 << bit_idx);
            /* selector = index * 8 | RPL */
            return (u16)(i * 8 + 3);
        }
    }
    return 0;  /* 无可用描述符 */
}

/*
 * 释放 GDT 描述符
 */
void l3_free_gdt_descriptor(u16 selector)
{
    int index = selector / 8;
    if (index < GDT_FIXED_COUNT || index >= GDT_MAX_ENTRIES)
        return;  /* 无效 selector 或固定描述符 */
    int byte_idx = index / 8;
    int bit_idx = index % 8;
    gdt_bitmap[byte_idx] &= ~(1 << bit_idx);
    /* 清零描述符内容（安全） */
    gdt_table[index].base_lo = 0;
    gdt_table[index].limit_lo = 0;
    gdt_table[index].access = 0;
}
```

**要点**：

- 位图扫描分配 O(n)，描述符数量有限（256）所以性能可接受
- 释放时必须清零描述符（防止悬空引用）
- Selector 计算：`index × 8 + RPL`（DPMI 客户端使用 RPL=3）

### 步骤 2：LDT 描述符池管理

```c
/* LDT 池 - 动态增长策略 */
#define LDT_INITIAL_SIZE   32    /* 初始 LDT entries */
#define LDT_GROW_STEP      16    /* 每次增长量 */
#define LDT_MAX_ENTRIES    256   /* 编译期可配置上限 */

typedef struct {
    GDT_ENTRY  *entries;      /* LDT 条目数组 */
    u16         capacity;     /* 当前容量 */
    u16         count;        /* 已使用数 */
    u8         *alloc_map;    /* 分配位图 */
} LDT_POOL;

static LDT_POOL g_ldt_pool;

/*
 * 初始化 LDT 池
 */
void l3_init_ldt_pool(void)
{
    g_ldt_pool.capacity = LDT_INITIAL_SIZE;
    g_ldt_pool.count = 0;
    /* 分配初始数组（通过 XMS 或直接线性内存） */
    g_ldt_pool.entries = (GDT_ENTRY *)l3_alloc_internal(
        LDT_INITIAL_SIZE * sizeof(GDT_ENTRY));
    g_ldt_pool.alloc_map = (u8 *)l3_alloc_internal(
        LDT_INITIAL_SIZE / 8 + 1);
    /* 清零 */
    memzero(g_ldt_pool.entries, LDT_INITIAL_SIZE * sizeof(GDT_ENTRY));
    memzero(g_ldt_pool.alloc_map, LDT_INITIAL_SIZE / 8 + 1);
}

/*
 * 分配 LDT 描述符
 * 返回：selector（TI=1 表示 LDT）
 */
u16 l3_alloc_ldt_descriptor(void)
{
    int i;
    /* 需要增长？ */
    if (g_ldt_pool.count >= g_ldt_pool.capacity) {
        if (l3_grow_ldt_pool() != 0)
            return 0;  /* 增长失败 */
    }
    /* 扫描位图找空闲槽位 */
    for (i = 0; i < g_ldt_pool.capacity; i++) {
        int b = i / 8, bit = i % 8;
        if (!(g_ldt_pool.alloc_map[b] & (1 << bit))) {
            g_ldt_pool.alloc_map[b] |= (1 << bit);
            g_ldt_pool.count++;
            /* LDT selector = index * 8 | TI | RPL */
            return (u16)(i * 8 + 4 + 3);
        }
    }
    return 0;
}
```

### 步骤 3：内存块分配（页表管理）

```c
/*
 * DPMI 0501h: 分配线性内存块
 * 输入：BX:CX = 请求字节数
 * 输出：BX:CX = 线性地址, SI:DI = handle
 *
 * 实现策略：
 * 1. 在空闲线性地址空间中找到连续区域
 * 2. 为每个 4KB 页建立 PDE/PTE 映射
 * 3. 分配物理页（通过 XMS 或直接映射）
 */

/* 内存块控制结构 */
typedef struct mem_block {
    u32 linear_addr;       /* 线性基地址 */
    u32 size;              /* 字节数 */
    u32 handle;            /* 不透明 handle */
    u16 lock_count;        /* 锁定引用计数 */
    u8  flags;             /* 状态标志 */
    struct mem_block *next;
} MEM_BLOCK;

/* 简单链表管理（小规模下足够） */
static MEM_BLOCK *g_mem_blocks = NULL;
static u32 g_next_handle = 1;

int l3_alloc_memory(u32 size, u32 *out_linear, u32 *out_handle)
{
    MEM_BLOCK *block;
    u32 linear;
    u32 num_pages;

    /* 对齐到 4KB */
    size = (size + 0xFFF) & ~0xFFF;
    num_pages = size >> 12;

    /* 1. 在虚拟地址空间分配连续区域 */
    linear = l3_find_free_linear_region(size);
    if (linear == 0)
        return -1;  /* 线性空间不足 */

    /* 2. 建立页表映射 */
    if (l3_map_pages(linear, num_pages) != 0)
        return -1;  /* 物理页不足 */

    /* 3. 创建控制块 */
    block = (MEM_BLOCK *)l3_alloc_internal(sizeof(MEM_BLOCK));
    block->linear_addr = linear;
    block->size = size;
    block->handle = g_next_handle++;
    block->lock_count = 0;
    block->flags = MEM_FLAG_ALLOCATED;
    block->next = g_mem_blocks;
    g_mem_blocks = block;

    *out_linear = linear;
    *out_handle = block->handle;
    return 0;
}
```

### 步骤 4：页锁定（引用计数）

```c
/*
 * DPMI 0600h: 锁定线性区域
 * 每次 lock 增加引用计数，unlock 减少
 * 归零才真正释放物理页
 */
int l3_lock_pages(u32 linear_addr, u32 size)
{
    MEM_BLOCK *block;

    /* 对齐到页边界 */
    u32 page_start = linear_addr >> 12;
    u32 page_end = (linear_addr + size + 0xFFF) >> 12;
    u32 i;

    /* 查找覆盖此区域的内存块 */
    block = l3_find_block_by_addr(linear_addr);
    if (!block)
        return -1;

    /* 增加锁定计数 */
    block->lock_count++;

    /* 标记对应 PTE 的 locked 位（使用可用位 AVL） */
    for (i = page_start; i < page_end; i++) {
        l3_set_page_locked(i, 1);
    }

    return 0;
}

int l3_unlock_pages(u32 linear_addr, u32 size)
{
    MEM_BLOCK *block = l3_find_block_by_addr(linear_addr);
    if (!block || block->lock_count == 0)
        return -1;

    block->lock_count--;
    if (block->lock_count == 0) {
        /* 真正解除锁定标记 */
        u32 page_start = linear_addr >> 12;
        u32 page_end = (linear_addr + size + 0xFFF) >> 12;
        u32 i;
        for (i = page_start; i < page_end; i++) {
            l3_set_page_locked(i, 0);
        }
    }
    return 0;
}
```

### 步骤 5：XMS 对接

```asm
; XMS 驱动检测与接口获取
xms_init:
    ; Step 1: 检测 XMS 驱动
    mov ax, 4300h
    int 2Fh
    cmp al, 80h         ; AL=80h 表示 XMS 存在
    jne .no_xms

    ; Step 2: 获取 XMS 入口点
    mov ax, 4310h
    int 2Fh
    ; ES:BX = XMS 驱动入口点
    mov [xms_entry_seg], es
    mov [xms_entry_off], bx
    mov [xms_available], 1
    ret

.no_xms:
    mov [xms_available], 0
    ret

; XMS 分配扩展内存块
; 输入：DX = KB 数
; 返回：DX = handle（0=失败），AX=1 成功
xms_alloc:
    mov ah, 09h          ; XMS function: allocate EMB
    call far ptr [xms_entry]
    ; AX = 1 成功, DX = handle
    ret

; XMS 锁定 EMB（获取物理地址）
; 输入：DX = handle
; 返回：DX:BX = 32-bit 物理地址
xms_lock:
    mov ah, 0Ch          ; XMS function: lock EMB
    call far ptr [xms_entry]
    ret

; XMS 解锁 EMB
xms_unlock:
    mov ah, 0Dh
    call far ptr [xms_entry]
    ret

; XMS 释放 EMB
xms_free:
    mov ah, 0Ah
    call far ptr [xms_entry]
    ret
```

### 步骤 6：碎片管理策略

```c
/*
 * 分配策略：
 * - 小块（< 64KB）：best-fit（减少内部碎片）
 * - 大块（>= 64KB）：first-fit（减少搜索时间）
 */
u32 l3_find_free_linear_region(u32 size)
{
    if (size < 0x10000) {
        return l3_best_fit_alloc(size);
    } else {
        return l3_first_fit_alloc(size);
    }
}
```

---

## 3. 数据结构

| 数据结构           | 用途                      | 详见                         |
| ------------------ | ------------------------- | ---------------------------- |
| `GDT_ENTRY`        | GDT/LDT 描述符（8 bytes） | `specs/common-types-spec.md` |
| `PAGE_TABLE_ENTRY` | 页表条目（4 bytes）       | `specs/common-types-spec.md` |
| `MEM_BLOCK`        | 内存块控制结构            | 本层内部使用                 |
| `LDT_POOL`         | LDT 描述符池              | 本层内部使用                 |

---

## 4. 接口约定

### L3 对外 API

| 函数                               | 参数                 | 返回值           | 对应 DPMI |
| ---------------------------------- | -------------------- | ---------------- | --------- |
| `l3_alloc_ldt_descriptors(count)`  | count: u16           | AX=base selector | 0000h     |
| `l3_free_ldt_descriptor(sel)`      | sel: u16             | 0=成功           | 0001h     |
| `l3_get_segment_base(sel)`         | sel: u16             | base: u32        | 0006h     |
| `l3_set_segment_base(sel, base)`   | sel: u16, base: u32  | 0=成功           | 0007h     |
| `l3_set_segment_limit(sel, limit)` | sel: u16, limit: u32 | 0=成功           | 0008h     |
| `l3_alloc_memory(size)`            | size: u32            | linear, handle   | 0501h     |
| `l3_free_memory(handle)`           | handle: u32          | 0=成功           | 0502h     |
| `l3_lock_pages(addr, size)`        | addr: u32, size: u32 | 0=成功           | 0600h     |
| `l3_unlock_pages(addr, size)`      | addr: u32, size: u32 | 0=成功           | 0601h     |
| `l3_get_page_size()`               | —                    | size: u32        | 0604h     |

### L2 → L3（调用方）

L2 分发器调用上述函数，参数通过寄存器传递（EAX=功能号，其他寄存器=参数）。

---

## 5. 验收标准

- [ ] GDT 描述符位图正确初始化和操作
- [ ] LDT 分配可动态增长（超过初始容量自动扩展）
- [ ] `l3_alloc_memory(4096)` 分配 4KB 块，返回有效线性地址
- [ ] 分配的内存块可正常读写（写入→读回验证）
- [ ] `l3_lock_pages` 锁定后 `l3_unlock_pages` 正确释放
- [ ] 页锁定引用计数正确（双重锁定→双重解锁→才真正释放）
- [ ] XMS 检测在无 HIMEM.SYS 时返回 `xms_available=0`，不影响基本功能
- [ ] 内存释放后位图更新，重新分配可复用空间
- [ ] 容量约束：最大 LDT 条目=256，最大页目录=1

---

## 6. 已知陷阱

1. **描述符 G-bit 陷阱**：当 limit > 1MB（> 0xFFFFF）时，G 位必须设为 1（4KB 粒度），且 limit 必须页对齐（向上 4KB 对齐）
2. **XMS 句柄限制**：XMS 句柄数有限（通常 48 个），大量小块分配应合并为单次 XMS 分配
3. **页表 self-mapping**：如果启用分页，页目录必须自映射（最后一个 PDE 指向自己），便于修改页表
4. **锁定的内存不可 swap**：已锁定的页面不参与 demand paging，过多锁定会耗尽物理内存
5. **LDT selector TI bit**：LDT 选择子的 TI（Table Indicator）位必须为 1，且 LLDT 指令需指向 LDT 基址
6. **handle 唯一性**：handle 必须是全局唯一的（不可重用已释放的 handle 值）
7. **内存块对齐**：DPMI 规范要求线性地址 4KB 对齐
