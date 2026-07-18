# DP4G 全局数据结构

> **文档类型**: Reference  
> **目标读者**: 实施工程师、AI Agent  
> **状态**: draft

本文档定义 DP4G 中所有核心数据结构，每个结构提供 **wasm 宏定义版**（供汇编代码使用）和 **C/C++98 结构版**（供 C/C++ 代码使用）。两者必须保持语义一致。

---

## 1. GDT（Global Descriptor Table）

### 1.1 GDT 布局

GDT 是系统共享的描述符表，DP4G 使用固定前 8 个条目 + 动态 LDT 区域。

| 偏移   | Selector | 描述符    | 用途                               | DPL |
| ------ | -------- | --------- | ---------------------------------- | --- |
| `00h`  | `0000h`  | Null      | 必须保留，不可使用                 | —   |
| `08h`  | `0008h`  | Host CS   | Host 16-bit 代码段                 | 0   |
| `10h`  | `0010h`  | Host DS   | Host 数据段                        | 0   |
| `18h`  | `0018h`  | Host SS   | Host 栈段                          | 0   |
| `20h`  | `0020h`  | Ring0 SS  | Host Ring 0 栈段（TSS.SS0 指向此） | 0   |
| `28h`  | `0028h`  | Client CS | 客户端代码段（占位，运行时填充）   | 3   |
| `30h`  | `0030h`  | Client DS | 客户端数据段（占位）               | 3   |
| `38h`  | `0038h`  | Client SS | 客户端栈段（占位）                 | 3   |
| `40h+` | `0040h+` | LDT 区域  | 动态分配的描述符                   | 3   |

### 1.2 描述符结构（8 bytes）

```
 31            24 23  22 21  20 19    16 15   14  13 12  11  10  9   8 7             0
┌───────────────┬───┬───┬───┬────────┬──────┬────┬───┬───┬───┬───┬───┬───────────────┐
│  Base[31:24]  │ G │D/B│ 0 │ A      │Limit │    │ P │ DPL  │ S │ Type              │
│               │   │   │   │ v      │[19:16]│    │   │      │   │                   │
├───────────────┴───┴───┴───┴────────┴──────┴────┴───┴───┴───┴───┴───────────────┤
│                            Base[23:16]                                          │
├─────────────────────────────────────────────────────────────────────────────────┤
│                            Base[15:0]                                           │
├─────────────────────────────────────────────────────────────────────────────────┤
│                            Limit[15:0]                                          │
└─────────────────────────────────────────────────────────────────────────────────┘
```

**Access Rights Byte（偏移 5）**:

| Bit | 名称 | 说明                              |
| --- | ---- | --------------------------------- |
| 7   | P    | Present（1=有效）                 |
| 5-6 | DPL  | Descriptor Privilege Level（0-3） |
| 4   | S    | Segment（1=Code/Data，0=System）  |
| 0-3 | Type | 段类型（Code/RW/Execute-only 等） |

**Flags + Limit High（偏移 6）**:

| Bit | 名称         | 说明                               |
| --- | ------------ | ---------------------------------- |
| 7   | G            | Granularity（1=4KB 页粒度）        |
| 6   | D/B          | Default size（1=32-bit，0=16-bit） |
| 5   | —            | 保留（0）                          |
| 4   | A            | Available（软件可用）              |
| 0-3 | Limit[19:16] | Limit 高 4 位                      |

### 1.3 wasm 宏定义

```asm
;=== GDT Selector 常量 ===
GDT_NULL        EQU  00h        ; Null descriptor（必须）
GDT_HCS         EQU  08h        ; Host 16-bit Code Segment
GDT_HDS         EQU  10h        ; Host Data Segment
GDT_HSS         EQU  18h        ; Host Stack Segment
GDT_R0SS        EQU  20h        ; Ring 0 Stack Segment
GDT_CCS         EQU  28h        ; Client Code Segment（占位）
GDT_CDS         EQU  30h        ; Client Data Segment（占位）
GDT_CSS         EQU  38h        ; Client Stack Segment（占位）
GDT_LDT_BASE    EQU  40h        ; LDT 动态区域起始偏移

;=== GDT 尺寸常量 ===
GDT_ENTRY_SIZE  EQU  8          ; 每个描述符 8 bytes
GDT_FIXED_COUNT EQU  8          ; 固定描述符数量（Null + 7 个功能描述符）
GDT_MAX_ENTRIES EQU  256        ; GDT 最大条目数（可配置）
GDT_TOTAL_SIZE  EQU  GDT_MAX_ENTRIES * GDT_ENTRY_SIZE

;=== Access Rights 常量 ===
AR_PRESENT      EQU  80h        ; Present bit
AR_DPL0         EQU  00h        ; DPL = 0（Ring 0）
AR_DPL3         EQU  60h        ; DPL = 3（Ring 3）
AR_SEG          EQU  10h        ; Code/Data segment（非 system）
AR_CODE         EQU  08h        ; Code（Execute/Read）
AR_DATA         EQU  02h        ; Data（Read/Write）
AR_CODE_R       EQU  0Ah        ; Code（Execute/Read）
AR_DATA_RW      EQU  02h        ; Data（Read/Write）

;=== Flags 常量 ===
FL_GRAN         EQU  80h        ; Granularity = 4KB
FL_BIG          EQU  40h        ; Default size = 32-bit

;=== 描述符结构字段偏移 ===
; 用于在寄存器中构造描述符时
DESC_LIMIT_LO   EQU  0          ; Limit[15:0]（word）
DESC_BASE_LO    EQU  2          ; Base[15:0]（word）
DESC_BASE_MID   EQU  4          ; Base[23:16]（byte）
DESC_ACCESS     EQU  5          ; Access Rights（byte）
DESC_FLAGS_LH   EQU  6          ; Flags + Limit[19:16]（byte）
DESC_BASE_HI    EQU  7          ; Base[31:24]（byte）
```

### 1.4 C/C++98 结构定义

```c
#pragma pack(push, 1)

/* 单个 GDT 描述符（8 bytes） */
typedef struct {
    unsigned short limit_lo;            /* Limit[15:0] */
    unsigned short base_lo;             /* Base[15:0] */
    unsigned char  base_mid;            /* Base[23:16] */
    unsigned char  access;              /* P|DPL|S|Type */
    unsigned char  flags_limit;         /* G|D|0|A|Limit[19:16] */
    unsigned char  base_hi;             /* Base[31:24] */
} GDT_ENTRY;

/* GDT 表管理结构 */
typedef struct {
    GDT_ENTRY entries[GDT_MAX_ENTRIES]; /* 描述符数组 */
    unsigned short count;                /* 当前已分配数量 */
    unsigned short next_free;            /* 下一个空闲槽位索引 */
} GDT_TABLE;

#pragma pack(pop)

/* Access Rights 位掩码 */
#define ACCESS_PRESENT    0x80    /* Present bit */
#define ACCESS_DPL_MASK   0x60    /* DPL 位掩码（bit 5-6） */
#define ACCESS_SEG        0x10    /* Code/Data segment（非 system） */
#define ACCESS_CODE       0x08    /* Code segment（Execute） */
#define ACCESS_DATA       0x00    /* Data segment（Read/Write） */

/* Flags 位掩码 */
#define FLAG_GRANULARITY  0x80    /* Granularity: 0=byte, 1=4KB */
#define FLAG_DEFAULT_BIG  0x40    /* Default operation: 0=16-bit, 1=32-bit */

/* Selector 常量（C 侧，与 wasm 侧保持一致） */
#define SEL_NULL          0x0000
#define SEL_HCS           0x0008
#define SEL_HDS           0x0010
#define SEL_HSS           0x0018
#define SEL_R0SS          0x0020
#define SEL_CCS           0x0028
#define SEL_CDS           0x0030
#define SEL_CSS           0x0038

/* GDT 尺寸 */
#define GDT_MAX_ENTRIES   256
#define GDT_ENTRY_SIZE    8
#define GDT_FIXED_COUNT   8
```

### 1.5 辅助函数（C 侧）

```c
/* 构造一个 GDT 描述符 */
static void gdt_set_entry(GDT_ENTRY *entry, unsigned long base,
                          unsigned long limit, unsigned char access,
                          unsigned char flags)
{
    entry->limit_lo = (unsigned short)(limit & 0xFFFF);
    entry->base_lo  = (unsigned short)(base & 0xFFFF);
    entry->base_mid  = (unsigned char)((base >> 16) & 0xFF);
    entry->access    = access;
    entry->flags_limit = (unsigned char)((flags & 0xF0) |
                                          ((limit >> 16) & 0x0F));
    entry->base_hi = (unsigned char)((base >> 24) & 0xFF);
}
```

---

## 2. LDT（Local Descriptor Table）描述符池

### 2.1 wasm 宏定义

```asm
;=== LDT 常量 ===
LDT_POOL_SIZE       EQU  256            ; 最大描述符数量（可配置）
LDT_ENTRY_SIZE      EQU  8              ; 与 GDT 条目相同（8 bytes）
LDT_TOTAL_BYTES     EQU  LDT_POOL_SIZE * LDT_ENTRY_SIZE

;=== LDT 位图 ===
; 每位代表一个 LDT 条目：0=空闲，1=已分配
; 256 位 = 32 bytes 位图
LDT_BITMAP_SIZE     EQU  (LDT_POOL_SIZE / 8)  ; 32 bytes
```

### 2.2 C/C++98 结构定义

```c
/* LDT_POOL_SIZE 与 wasm 侧保持一致 */
#define LDT_POOL_SIZE  256

typedef struct {
    GDT_ENTRY *entries;           /* 动态分配的 LDT 条目数组 */
    unsigned short capacity;      /* 最大条目数（= LDT_POOL_SIZE） */
    unsigned short used;          /* 已分配条目数 */
    unsigned char *free_bitmap;   /* 位图：每字节 8 位，0=空闲 1=已分配 */
} LDT_POOL;

/* LDT 管理函数声明 */
unsigned short ldt_alloc(LDT_POOL *pool);          /* 返回描述符 selector */
void           ldt_free(LDT_POOL *pool, unsigned short sel);
void           ldt_init(LDT_POOL *pool, unsigned short capacity);
void           ldt_destroy(LDT_POOL *pool);
```

---

## 3. DPMI 控制块（客户端上下文）

客户端上下文是 DP4G 管理每个 DPMI 客户端的核心数据结构。保存了客户端的完整寄存器状态、运行模式和内部栈信息。

### 3.1 wasm 宏定义

```asm
;=== DPMI_CONTEXT 结构体 ===
DPMI_CONTEXT_SIZE  EQU  80h             ; 128 bytes

; 通用寄存器区域（每个 4 bytes = dd）
DC_EDI             EQU  00h             ; dd - EDI
DC_ESI             EQU  04h             ; dd - ESI
DC_EBP             EQU  08h             ; dd - EBP
DC_ESP             EQU  0Ch             ; dd - ESP（客户端栈指针）
DC_EBX             EQU  10h             ; dd - EBX
DC_EDX             EQU  14h             ; dd - EDX
DC_ECX             EQU  18h             ; dd - ECX
DC_EAX             EQU  1Ch             ; dd - EAX

; 控制寄存器区域
DC_EIP             EQU  20h             ; dd - 指令指针
DC_EFLAGS          EQU  24h             ; dd - EFLAGS

; 段寄存器区域（每个 2 bytes = dw）
DC_CS              EQU  28h             ; dw - Code Segment
DC_DS              EQU  2Ah             ; dw - Data Segment
DC_ES              EQU  2Ch             ; dw - Extra Segment
DC_FS              EQU  2Eh             ; dw - FS Segment
DC_GS              EQU  30h             ; dw - GS Segment
DC_SS              EQU  32h             ; dw - Stack Segment

; Host 内部状态
DC_MODE            EQU  34h             ; db - 运行模式
                                         ;   0 = Real Mode (RM)
                                         ;   1 = 16-bit Protected Mode (PM16)
                                         ;   2 = 32-bit Protected Mode (PM32)
DC_ACTIVE          EQU  35h             ; db - 客户端状态
                                         ;   0 = inactive（未加载/已退出）
                                         ;   1 = active（正在运行）

; Host 内部栈指针（客户端不可见）
DC_LOCKED_ESP      EQU  36h             ; dd - Locked PM Stack 的 ESP
DC_LOCKED_SS       EQU  3Ah             ; dw - Locked PM Stack 的 SS
DC_RM_ESP          EQU  3Ch             ; dd - RM Stack 的 ESP
DC_RM_SS           EQU  40h             ; dw - RM Stack 的 SS
```

### 3.2 C/C++98 结构定义

```c
/* 运行模式枚举 */
#define DPMI_MODE_RM    0        /* Real Mode */
#define DPMI_MODE_PM16  1        /* 16-bit Protected Mode */
#define DPMI_MODE_PM32  2        /* 32-bit Protected Mode */

/* 客户端状态 */
#define DPMI_INACTIVE   0        /* 未加载或已退出 */
#define DPMI_ACTIVE     1        /* 正在运行 */

#pragma pack(push, 1)

typedef struct {
    /* === 通用寄存器（偏移 00h-1Fh） === */
    unsigned long  edi;                  /* +00h EDI */
    unsigned long  esi;                  /* +04h ESI */
    unsigned long  ebp;                  /* +08h EBP */
    unsigned long  esp;                  /* +0Ch ESP（客户端栈指针） */
    unsigned long  ebx;                  /* +10h EBX */
    unsigned long  edx;                  /* +14h EDX */
    unsigned long  ecx;                  /* +18h ECX */
    unsigned long  eax;                  /* +1Ch EAX */

    /* === 控制寄存器（偏移 20h-27h） === */
    unsigned long  eip;                  /* +20h 指令指针 */
    unsigned long  eflags;               /* +24h EFLAGS */

    /* === 段寄存器（偏移 28h-33h） === */
    unsigned short cs;                   /* +28h Code Segment Selector */
    unsigned short ds;                   /* +2Ah Data Segment Selector */
    unsigned short es;                   /* +2Ch Extra Segment Selector */
    unsigned short fs;                   /* +2Eh FS Segment Selector */
    unsigned short gs;                   /* +30h GS Segment Selector */
    unsigned short ss;                   /* +32h Stack Segment Selector */

    /* === Host 内部状态（偏移 34h-） === */
    unsigned char  mode;                 /* +34h 运行模式（0/1/2） */
    unsigned char  active;               /* +35h 客户端状态（0/1） */

    /* === Host 内部栈指针（客户端不可见） === */
    unsigned long  locked_stack_esp;     /* +36h Locked PM Stack ESP */
    unsigned short locked_stack_ss;      /* +3Ah Locked PM Stack SS */
    unsigned long  rm_stack_esp;         /* +3Ch Real Mode Stack ESP */
    unsigned short rm_stack_ss;          /* +40h Real Mode Stack SS */
} DPMI_CONTEXT;

#pragma pack(pop)

/* 编译时验证偏移量（C 侧 static assert hack） */
typedef char _dc_edi_check[(offsetof(DPMI_CONTEXT, edi) == 0x00) ? 1 : -1];
typedef char _dc_eip_check[(offsetof(DPMI_CONTEXT, eip) == 0x20) ? 1 : -1];
typedef char _dc_mode_check[(offsetof(DPMI_CONTEXT, mode) == 0x34) ? 1 : -1];
```

---

## 4. RMCS（Real Mode Call Structure）

RMCS 是 DPMI 规范定义的结构，用于在保护模式与实模式之间传递中断调用参数。

### 4.1 wasm 宏定义

```asm
;=== RMCS 结构体 ===
; 8 dwords (00h-1Fh, 32 bytes) + 9 words (20h-31h, 18 bytes) = 50 bytes (0x32h)
RMCS_SIZE          EQU  32h             ; 总大小 50 bytes (0x32h)

RMCS_EDI           EQU  00h             ; dd - EDI
RMCS_ESI           EQU  04h             ; dd - ESI
RMCS_EBP           EQU  08h             ; dd - EBP
RMCS_RESERVED      EQU  0Ch             ; dd - 保留（由 DPMI host 使用）
RMCS_EBX           EQU  10h             ; dd - EBX
RMCS_EDX           EQU  14h             ; dd - EDX
RMCS_ECX           EQU  18h             ; dd - ECX
RMCS_EAX           EQU  1Ch             ; dd - EAX
RMCS_FLAGS         EQU  20h             ; dw - EFLAGS（低 16 位）
RMCS_ES            EQU  22h             ; dw - ES
RMCS_DS            EQU  24h             ; dw - DS
RMCS_FS            EQU  26h             ; dw - FS
RMCS_GS            EQU  28h             ; dw - GS
RMCS_IP            EQU  2Ah             ; dw - IP（实模式偏移）
RMCS_CS            EQU  2Ch             ; dw - CS（实模式段）
RMCS_SP            EQU  2Eh             ; dw - SP
RMCS_SS            EQU  30h             ; dw - SS

;=== RMCS 使用约束 ===
; - RMCS 是静态结构（不可动态大小变化）
; - 所有 Call-Back 共用同一 RMCS 布局
; - 重入回调必须使用独立的 RMCS 缓冲区
; - 偏移 0Ch 的保留字段由 DPMI host 使用，客户端不可写
```

### 4.2 C/C++98 结构定义

```c
#pragma pack(push, 1)

typedef struct {
    unsigned long  edi;             /* +00h EDI */
    unsigned long  esi;             /* +04h ESI */
    unsigned long  ebp;             /* +08h EBP */
    unsigned long  reserved;        /* +0Ch 保留（DPMI host 内部使用） */
    unsigned long  ebx;             /* +10h EBX */
    unsigned long  edx;             /* +14h EDX */
    unsigned long  ecx;             /* +18h ECX */
    unsigned long  eax;             /* +1Ch EAX */
    unsigned short flags;           /* +20h EFLAGS 低 16 位 */
    unsigned short es;              /* +22h ES */
    unsigned short ds;              /* +24h DS */
    unsigned short fs;              /* +26h FS */
    unsigned short gs;              /* +28h GS */
    unsigned short ip;              /* +2Ah IP（实模式偏移） */
    unsigned short cs;              /* +2Ch CS（实模式段） */
    unsigned short sp;              /* +2Eh SP */
    unsigned short ss;              /* +30h SS */
} RMCS;

#pragma pack(pop)

/* 编译时验证（确保 50 bytes = 0x32h） */
typedef char _rmcs_size_check[(sizeof(RMCS) == 50) ? 1 : -1];

/* RMCS 管理函数 */
void rmcs_init(RMCS *rmcs);                              /* 清零并设置默认值 */
void rmcs_from_context(RMCS *rmcs, DPMI_CONTEXT *ctx);   /* 从 DPMI_CONTEXT 填充 */
void rmcs_to_context(RMCS *rmcs, DPMI_CONTEXT *ctx);     /* 写回 DPMI_CONTEXT */
```

---

## 5. 分页结构（Page Directory / Page Table）

### 5.1 wasm 宏定义

```asm
;=== 分页常量 ===
PAGE_SIZE          EQU  4096           ; 4KB 页大小
PAGE_MASK          EQU  0FFFFF000h     ; 页地址掩码（低 12 位清零）
PAGE_SHIFT         EQU  12             ; 页偏移位数

PDE_COUNT          EQU  1024           ; 页目录条目数（= 4GB / 4MB）
PTE_COUNT          EQU  1024           ; 每页表条目数（= 4MB / 4KB）
PDE_SIZE           EQU  4              ; 页目录条目大小（4 bytes）
PTE_SIZE           EQU  4              ; 页表条目大小（4 bytes）

;=== 页目录/页表条目位定义 ===
PG_PRESENT         EQU  001h           ; 页存在（1=有效映射）
PG_READWRITE       EQU  002h           ; 读/写（1=可写，0=只读）
PG_USER            EQU  004h           ; 用户/管理员（1=Ring3 可访问）
PG_PWT             EQU  008h           ; Page Write-Through
PG_PCD             EQU  010h           ; Page Cache Disable
PG_ACCESSED        EQU  020h           ; 已访问标志
PG_DIRTY           EQU  040h           ; 已脏标志（仅页表）
PG_PSE             EQU  080h           ; Page Size Extension（4MB 页）
PG_GLOBAL          EQU  100h           ; 全局页（TLB 不刷新）

;=== 页目录/页表结构字段偏移 ===
; 每个条目 4 bytes：
;   Bit 0:     Present
;   Bit 1:     Read/Write
;   Bit 2:     User/Supervisor
;   Bit 3:     Page Write-Through
;   Bit 4:     Page Cache Disable
;   Bit 5:     Accessed
;   Bit 6:     Dirty / Reserved
;   Bit 7:     Page Size / Reserved
;   Bit 8:     Global / Available
;   Bit 9-11:  Available（软件可用）
;   Bit 12-31: Physical Frame Address[31:12]
```

### 5.2 C/C++98 结构定义

```c
/* 页大小常量 */
#define PAGE_SIZE     4096
#define PAGE_MASK     0xFFFFF000UL
#define PDE_COUNT     1024
#define PTE_COUNT     1024

/* 页条目位掩码 */
#define PG_PRESENT    0x001U
#define PG_READWRITE  0x002U
#define PG_USER       0x004U
#define PG_PWT        0x008U
#define PG_PCD        0x010U
#define PG_ACCESSED   0x020U
#define PG_DIRTY      0x040U
#define PG_PSE        0x080U
#define PG_GLOBAL     0x100U

/* 页条目联合体：支持位字段访问和原始 dword 访问 */
typedef union {
    unsigned long raw;
    struct {
        unsigned long present:1;     /* Bit 0: 页存在 */
        unsigned long rw:1;          /* Bit 1: 读/写权限 */
        unsigned long user:1;        /* Bit 2: 用户/管理员 */
        unsigned long pwt:1;         /* Bit 3: Write-Through */
        unsigned long pcd:1;         /* Bit 4: Cache Disable */
        unsigned long accessed:1;    /* Bit 5: 已访问 */
        unsigned long dirty:1;       /* Bit 6: 已脏 */
        unsigned long reserved:1;    /* Bit 7: 保留 */
        unsigned long global_flag:1; /* Bit 8: 全局页 */
        unsigned long avail:3;       /* Bit 9-11: 软件可用 */
        unsigned long frame:20;      /* Bit 12-31: 物理页帧号 */
    } bits;
} PAGE_ENTRY;

/* 页目录（Page Directory），必须 4KB 对齐 */
typedef struct {
    PAGE_ENTRY entries[PDE_COUNT];   /* 1024 × 4 = 4096 bytes */
} PAGE_DIR;

/* 页表（Page Table），必须 4KB 对齐 */
typedef struct {
    PAGE_ENTRY entries[PTE_COUNT];   /* 1024 × 4 = 4096 bytes */
} PAGE_TABLE;

/* 确保对齐（编译时断言） */
typedef char _pde_align_check[(sizeof(PAGE_DIR) == 4096) ? 1 : -1];
typedef char _pte_align_check[(sizeof(PAGE_TABLE) == 4096) ? 1 : -1];

/* 页目录管理函数 */
void  page_dir_init(PAGE_DIR *pd);
int   page_dir_map(PAGE_DIR *pd, unsigned long vaddr,
                   unsigned long paddr, unsigned long flags);
int   page_dir_unmap(PAGE_DIR *pd, unsigned long vaddr);
unsigned long page_dir_query(PAGE_DIR *pd, unsigned long vaddr);
void  page_dir_flush_tlb(void);           /* 刷新 TLB（mov cr3） */

/* 页表管理函数 */
void  page_table_init(PAGE_TABLE *pt);
int   page_table_map(PAGE_TABLE *pt, unsigned int index,
                     unsigned long paddr, unsigned long flags);
```

---

## 6. 中断反射控制块（IRCB）

每个可反射中断在 PM 和 RM 之间维护一个控制块，用于跟踪 handler 地址、重入状态、flags 和关联的 RMCS buffer。SSOT: common-types-spec.md §9。

### 6.1 wasm 宏定义

```asm
;=== IRCB (Interrupt Reflect Control Block) ===
; SSOT: common-types-spec.md §9
IRCB_SIZE          EQU  18h             ; 每个控制块大小 = 24 bytes

IRCB_RM_SEG        EQU  00h             ; dd - RM handler 段地址
IRCB_RM_OFF        EQU  04h             ; dd - RM handler 偏移
IRCB_PM_SEL        EQU  08h             ; dd - PM handler 选择子
IRCB_PM_OFF        EQU  0Ch             ; dd - PM handler 偏移
IRCB_INT_NUM       EQU  10h             ; dw - 中断号
IRCB_FLAGS         EQU  12h             ; db - 控制标志
IRCB_REENTRY       EQU  13h             ; db - 重入层数
IRCB_RMCS_PTR      EQU  14h             ; dd - 关联 RMCS buffer 指针
IRCB_PRIORITY      EQU  18h             ; db - 优先级（0=最高）
IRCB_RESERVED      EQU  19h             ; 3 bytes - 保留

;=== IRCB Flags 常量 ===
IRCB_HAS_PM_HANDLER  EQU 01h            ; PM handler 有效
IRCB_HAS_RM_HANDLER  EQU 02h            ; RM handler 有效
IRCB_AUTO_REFLECT    EQU 04h            ; 自动反射到 RM
IRCB_CHAIN           EQU 08h            ; 链式传递

;=== 保存区域（IRCB_SAVE） ===
; 中断反射前保存的上下文（packed, 34 bytes）
IRCB_SAVE_SIZE     EQU  22h             ; 34 bytes 保存区域（packed）
IRCB_SAVE_CS       EQU  00h             ; dw - 保存的 CS
IRCB_SAVE_EIP      EQU  02h             ; dd - 保存的 EIP
IRCB_SAVE_EFLAGS   EQU  06h             ; dd - 保存的 EFLAGS
IRCB_SAVE_DS       EQU  0Ah             ; dw - 保存的 DS
IRCB_SAVE_SS       EQU  0Ch             ; dw - 保存的 SS
IRCB_SAVE_ESP      EQU  0Eh             ; dd - 保存的 ESP
IRCB_SAVE_EAX      EQU  12h             ; dd - 保存的 EAX
IRCB_SAVE_EBX      EQU  16h             ; dd - 保存的 EBX
IRCB_SAVE_ECX      EQU  1Ah             ; dd - 保存的 ECX
IRCB_SAVE_EDX      EQU  1Eh             ; dd - 保存的 EDX

;=== IRQ 映射表 ===
IRQ_MAP_SIZE       EQU  16              ; 16 个 IRQ 映射条目
; 每条目 2 bytes：原始 IRQ + 映射后 IRQ
; IRQ 2 → IRQ 9（典型 PC/AT 映射）
```

### 6.2 C/C++98 结构定义

```c
/* IRCB - Interrupt Reflect Control Block (24 bytes, packed)
 * SSOT: common-types-spec.md §9
 */
#pragma pack(push, 1)

typedef struct {
    unsigned long  rm_handler_seg;   /* +00h RM handler 段地址 */
    unsigned long  rm_handler_off;   /* +04h RM handler 偏移 */
    unsigned long  pm_handler_sel;   /* +08h PM handler 选择子 */
    unsigned long  pm_handler_off;   /* +0Ch PM handler 偏移 */
    unsigned short int_num;          /* +10h 中断号 */
    unsigned char  flags;            /* +12h 控制标志 */
    unsigned char  reentry_count;    /* +13h 当前重入层数 */
    unsigned long  rmcs_ptr;         /* +14h 关联 RMCS buffer 指针 */
    unsigned char  priority;         /* +18h 优先级（0=最高） */
    unsigned char  reserved[3];      /* +19h 保留 */
} IRCB;

#pragma pack(pop)

#define IRCB_HAS_PM_HANDLER 0x01
#define IRCB_HAS_RM_HANDLER 0x02
#define IRCB_AUTO_REFLECT   0x04
#define IRCB_CHAIN          0x08

/* 中断保存区域（与 wasm 侧 IRCB_SAVE 对齐，packed 34 bytes） */
#pragma pack(push, 1)
typedef struct {
    unsigned short cs;                /* +00h 保存的 CS */
    unsigned long  eip;               /* +02h 保存的 EIP */
    unsigned long  eflags;            /* +06h 保存的 EFLAGS */
    unsigned short ds;                /* +0Ah 保存的 DS */
    unsigned short ss;                /* +0Ch 保存的 SS */
    unsigned long  esp;               /* +0Eh 保存的 ESP */
    unsigned long  eax;               /* +12h 保存的 EAX */
    unsigned long  ebx;               /* +16h 保存的 EBX */
    unsigned long  ecx;               /* +1Ah 保存的 ECX */
    unsigned long  edx;               /* +1Eh 保存的 EDX */
} IRCB_SAVE;
#pragma pack(pop)

/* 编译时验证 */
typedef char _ircb_size_check[(sizeof(IRCB) == 24) ? 1 : -1];
typedef char _ircb_save_check[(sizeof(IRCB_SAVE) == 34) ? 1 : -1];

/* IRQ 映射表条目 */
typedef struct {
    unsigned char original;           /* 原始 IRQ 号 */
    unsigned char mapped;             /* 映射后 IRQ 号 */
} IRQ_MAP_ENTRY;

/* 中断管理函数 */
void     ircb_init(IRCB *ircb);
void     ircb_set_handler(IRCB *ircb, unsigned long rm_seg, unsigned long rm_off,
                          unsigned short pm_sel, unsigned long pm_off);
void     ircb_chain(IRCB *primary, IRCB *secondary);
int      ircb_reflect_to_rm(IRCB *ircb, IRCB_SAVE *save, unsigned char int_num);
int      ircb_return_to_pm(IRCB *ircb, IRCB_SAVE *save);
unsigned int ircb_get_reentry(IRCB *ircb);
```

---

## 7. TSS（Task State Segment）最小结构

DP4G 不实现完整的硬件任务切换，仅使用 TSS 的 SS0:ESP0 字段用于 Ring 3 → Ring 0 切换。

### 7.1 wasm 宏定义

```asm
;=== TSS 最小结构 ===
; DP4G 仅使用 SS0:ESP0 字段
TSS_MIN_SIZE       EQU  104            ; 最小 TSS 大小

TSS_LINK           EQU  00h            ; dw - 前一任务链接（不使用，填 0）
TSS_ESP0           EQU  04h            ; dd - Ring 0 ESP
TSS_SS0            EQU  08h            ; dw - Ring 0 SS
TSS_ESP1           EQU  0Ah            ; dd - Ring 1 ESP（不使用）
TSS_SS1            EQU  0Eh            ; dw - Ring 1 SS（不使用）
TSS_ESP2           EQU  10h            ; dd - Ring 2 ESP（不使用）
TSS_SS2            EQU  14h            ; dw - Ring 2 SS（不使用）
TSS_CR3            EQU  1Ch            ; dd - CR3（页目录基址）
TSS_EIP_SAVE       EQU  20h            ; dd - 保存的 EIP
TSS_EFLAGS_SAVE    EQU  24h            ; dd - 保存的 EFLAGS
TSS_IO_BITMAP      EQU  64h            ; dw - IO 权限位图偏移（指向末尾+1 = 无 IO 限制）
```

### 7.2 C/C++98 结构定义

```c
#pragma pack(push, 1)

typedef struct {
    unsigned short link;                /* +00h 前一任务链接（填 0） */
    unsigned short reserved1;           /* +02h */
    unsigned long  esp0;                /* +04h Ring 0 ESP */
    unsigned short ss0;                 /* +08h Ring 0 SS */
    unsigned short reserved2;           /* +0Ah */
    unsigned long  esp1;                /* +0Ch Ring 1 ESP（不使用） */
    unsigned short ss1;                 /* +10h */
    unsigned short reserved3;           /* +12h */
    unsigned long  esp2;                /* +14h Ring 2 ESP（不使用） */
    unsigned short ss2;                 /* +18h */
    unsigned short reserved4;           /* +1Ah */
    unsigned long  cr3;                 /* +1Ch CR3 页目录基址 */
    unsigned long  eip;                 /* +20h */
    unsigned long  eflags;              /* +24h */
    unsigned long  eax;                 /* +28h */
    unsigned long  ecx;                 /* +2Ch */
    unsigned long  edx;                 /* +30h */
    unsigned long  ebx;                 /* +34h */
    unsigned long  esp;                 /* +38h */
    unsigned long  ebp;                 /* +3Ch */
    unsigned long  esi;                 /* +40h */
    unsigned long  edi;                 /* +44h */
    unsigned short es;                  /* +48h */
    unsigned short reserved5;           /* +4Ah */
    unsigned short cs;                  /* +4Ch */
    unsigned short reserved6;           /* +4Eh */
    unsigned short ss;                  /* +50h */
    unsigned short reserved7;           /* +52h */
    unsigned short ds;                  /* +54h */
    unsigned short reserved8;           /* +56h */
    unsigned short fs;                  /* +58h */
    unsigned short reserved9;           /* +5Ah */
    unsigned short gs;                  /* +5Ch */
    unsigned short reserved10;          /* +5Eh */
    unsigned short ldt_sel;             /* +60h LDT Selector */
    unsigned short reserved11;          /* +62h */
    unsigned short trap;                /* +64h Debug Trap + IO Bitmap Offset */
    unsigned short io_bitmap;           /* +66h IO Bitmap Offset（= TSS size + 1） */
} TSS;

#pragma pack(pop)

/* TSS 初始化（仅填充必要字段） */
void tss_init(TSS *tss, unsigned short ss0, unsigned long esp0, unsigned long cr3);
```

---

## 8. IDT 条目（Interrupt Descriptor Table Entry）

### 8.1 wasm 宏定义

```asm
;=== IDT 条目 (8 bytes) ===
; 与 GDT 条目相同大小但布局不同
IDT_ENTRY_SIZE     EQU  8
IDT_SIZE           EQU  256            ; 256 个中断/异常向量

; IDT 门类型
IDT_TYPE_TASK      EQU  05h            ; Task Gate
IDT_TYPE_INT16     EQU  06h            ; 16-bit Interrupt Gate
IDT_TYPE_TRAP16    EQU  07h            ; 16-bit Trap Gate
IDT_TYPE_INT32     EQU  0Eh            ; 32-bit Interrupt Gate
IDT_TYPE_TRAP32    EQU  0Fh            ; 32-bit Trap Gate

; IDT_ENTRY 字段偏移
IDT_OFFSET_LO      EQU  0              ; Offset[15:0]（word）
IDT_SELECTOR       EQU  2              ; Selector（word）
IDT_RESERVED       EQU  4              ; Reserved（byte，填 0）
IDT_TYPE_ATTR      EQU  5              ; Type/Attributes（byte：P|DPL|0|Type）
IDT_OFFSET_HI      EQU  6              ; Offset[31:16]（word）
```

### 8.2 C/C++98 结构定义

```c
#pragma pack(push, 1)

typedef struct {
    unsigned short offset_low;      /* Offset[15:0] */
    unsigned short selector;        /* Code Segment Selector */
    unsigned char  reserved;        /* 保留（必须为 0） */
    unsigned char  type_attr;       /* P|DPL|0|Type */
    unsigned short offset_high;     /* Offset[31:16] */
} IDT_ENTRY;

#pragma pack(pop)

/* IDT 尺寸 */
#define IDT_SIZE           256
#define IDT_ENTRY_SIZE     8

/* IDT 门类型 */
#define IDT_TASK_GATE      0x05
#define IDT_INT16_GATE     0x06
#define IDT_TRAP16_GATE    0x07
#define IDT_INT32_GATE     0x0E
#define IDT_TRAP32_GATE    0x0F

/* IDT 管理函数 */
void idt_init(IDT_ENTRY *idt, unsigned short count);
void idt_set_gate(IDT_ENTRY *entry, unsigned short sel,
                  unsigned long offset, unsigned char type,
                  unsigned char dpl);
unsigned long idt_get_handler(IDT_ENTRY *entry);
```

---

## 9. Host 全局控制块

DP4G Host 的全局状态数据结构，保存所有系统级配置和运行时状态。

### 9.1 wasm 宏定义

```asm
;=== HOST_GLOBAL 结构体 ===
HOST_GLOBAL_SIZE   EQU  64             ; 全局控制块大小

HG_GDT_PTR         EQU  00h            ; dq - GDT 指针（6 bytes: limit + base）
HG_IDT_PTR         EQU  06h            ; dq - IDT 指针
HG_CONTEXT_PTR     EQU  0Ch            ; dd - 当前 DPMI_CONTEXT 指针
HG_PAGE_DIR_PTR    EQU  10h            ; dd - 页目录基址（CR3 值）
HG_XMS_HANDLE      EQU  14h            ; dd - XMS 内存 handle
HG_XMS_SIZE        EQU  18h            ; dd - XMS 分配大小（bytes）
HG_CLIENT_COUNT    EQU  1Ch            ; dw - 当前客户端数
HG_FLAGS           EQU  1Eh            ; dw - Host 状态标志
HG_PREV_DPMI       EQU  20h            ; dd - 前一 DPMI host 入口（透传模式用）
HG_TRANSFER_BUF    EQU  24h            ; dd - Transfer Buffer 指针（RM 侧）
HG_TRANSFER_SIZE   EQU  28h            ; dd - Transfer Buffer 大小

;=== Host 状态标志位 ===
HF_A20_ON          EQU  0001h          ; A20 Gate 已启用
HF_PM_ACTIVE       EQU  0002h          ; 当前在保护模式
HF_DPMI_CHAIN      EQU  0004h          ; 已链接到前一 DPMI host
HF_XMS_AVAILABLE   EQU  0008h          ; XMS driver 可用
HF_PAGING_ON       EQU  0010h          ; 分页已启用
```

### 9.2 C/C++98 结构定义

```c
/* GDTR / IDTR 寄存器结构（lgdt/lidt 使用的 6 bytes） */
#pragma pack(push, 1)
typedef struct {
    unsigned short limit;           /* 表大小 - 1 */
    unsigned long  base;            /* 表基地址 */
} DESCRIPTOR_PTR;
#pragma pack(pop)

/* Host 状态标志 */
#define HF_A20_ON         0x0001U
#define HF_PM_ACTIVE      0x0002U
#define HF_DPMI_CHAIN     0x0004U
#define HF_XMS_AVAILABLE  0x0008U
#define HF_PAGING_ON      0x0010U

/* Host 全局控制块 */
typedef struct {
    DESCRIPTOR_PTR gdtr;              /* GDTR 寄存器值 */
    DESCRIPTOR_PTR idtr;              /* IDTR 寄存器值 */
    DPMI_CONTEXT  *context;           /* 当前活动客户端上下文 */
    unsigned long  page_dir_base;     /* 页目录基地址（CR3 值） */
    unsigned long  xms_handle;        /* XMS 内存 handle */
    unsigned long  xms_size;          /* XMS 分配大小 */
    unsigned short client_count;      /* 当前连接的客户端数 */
    unsigned short flags;             /* Host 状态标志 */
    unsigned long  prev_dpmi_entry;   /* 前一 DPMI host 入口（透传用） */
    unsigned long  transfer_buf;      /* Transfer Buffer 地址（RM 侧） */
    unsigned long  transfer_size;     /* Transfer Buffer 大小 */

    /* === 子系统指针 === */
    GDT_TABLE     *gdt;               /* GDT 管理结构 */
    LDT_POOL      *ldt;               /* LDT 描述符池 */
    PAGE_DIR      *page_dir;          /* 页目录 */
    IRCB          *ircb_table;        /* 中断反射控制块表（256 个） */
} HOST_GLOBAL;

/* Host 全局管理函数 */
int  host_init(HOST_GLOBAL *hg);
void host_shutdown(HOST_GLOBAL *hg);
int  host_get_flags(HOST_GLOBAL *hg);
```

---

## 附录 A：数据结构总览

| 结构名           | 大小  | 用途             | 主要使用者     |
| ---------------- | ----- | ---------------- | -------------- |
| `GDT_ENTRY`      | 8 B   | GDT 单个描述符   | L0, L3         |
| `GDT_TABLE`      | 2KB+  | GDT 完整管理     | L0, L3         |
| `LDT_POOL`       | 动态  | LDT 描述符池     | L3             |
| `DPMI_CONTEXT`   | 128 B | 客户端完整上下文 | L1, L2, L4, L6 |
| `RMCS`           | 50 B  | 实模式调用参数   | L4, L5         |
| `PAGE_ENTRY`     | 4 B   | 页表/目录条目    | L3             |
| `PAGE_DIR`       | 4KB   | 页目录           | L3             |
| `PAGE_TABLE`     | 4KB   | 页表             | L3             |
| `IRCB`           | 24 B  | 中断反射控制块   | L4             |
| `IRCB_SAVE`      | 34 B  | 中断保存区域     | L4             |
| `TSS`            | 104 B | 最小任务状态段   | L0, L1         |
| `IDT_ENTRY`      | 8 B   | 中断描述符       | L0             |
| `DESCRIPTOR_PTR` | 6 B   | GDTR/IDTR 格式   | L0, L1         |
| `HOST_GLOBAL`    | ~80 B | Host 全局控制块  | 全局           |

---

## 附录 B：一致性校验规则

wasm 宏定义与 C 结构必须满足以下一致性约束：

1. **字段偏移**：C 结构中使用 `offsetof()` 宏验证，wasm 侧使用 EQU 常量定义相同偏移
2. **字段大小**：`unsigned long` = `dd` (4B), `unsigned short` = `dw` (2B), `unsigned char` = `db` (1B)
3. **常量值**：wasm 侧的 `EQU` 值必须与 C 侧的 `#define` 值完全一致
4. **对齐**：所有硬件相关结构使用 `#pragma pack(1)` 确保字节对齐，与 ASM 侧自然对齐一致
5. **大小验证**：关键结构使用编译时 `typedef char check[(sizeof(X) == N) ? 1 : -1]` 断言大小
