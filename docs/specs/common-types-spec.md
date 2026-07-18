# 公共数据类型规格

> 本文档定义 DP4G 项目中所有层共用的数据类型规格。每个类型同时提供 **wasm 宏定义** 和 **C struct** 双版本。本文档是 Single Source of Truth（SSOT），所有层引用公共类型时必须参照此处定义。

---

## 1. 基础类型

### 整数类型

| C 类型 | wasm 等价       | 大小 | 范围                     | 说明          |
| ------ | --------------- | ---- | ------------------------ | ------------- |
| `u8`   | `BYTE` / `DB`   | 1    | 0 ~ 255                  | 无符号 8-bit  |
| `u16`  | `WORD` / `DW`   | 2    | 0 ~ 65535                | 无符号 16-bit |
| `u32`  | `DWORD` / `DD`  | 4    | 0 ~ 4294967295           | 无符号 32-bit |
| `s8`   | `SBYTE` / `DB`  | 1    | -128 ~ 127               | 有符号 8-bit  |
| `s16`  | `SWORD` / `DW`  | 2    | -32768 ~ 32767           | 有符号 16-bit |
| `s32`  | `SDWORD` / `DD` | 4    | -2147483648 ~ 2147483647 | 有符号 32-bit |

### 地址类型

| C 类型          | 大小          | 说明                                            |
| --------------- | ------------- | ----------------------------------------------- |
| `phys_addr_t`   | 4 bytes (u32) | 物理地址（24-bit 有效，A20 启用后 32-bit）      |
| `linear_addr_t` | 4 bytes (u32) | 线性地址（分页启用后由 PDE/PTE 映射到物理地址） |
| `selector_t`    | 2 bytes (u16) | 段选择子（GDT/LDT 索引 + TI + RPL）             |

```c
/* C 类型定义 */
typedef unsigned char       u8;
typedef unsigned short      u16;
typedef unsigned long       u32;
typedef signed char         s8;
typedef signed short        s16;
typedef signed long         s32;
typedef u32                 phys_addr_t;
typedef u32                 linear_addr_t;
typedef u16                 selector_t;
```

```asm
; wasm 等价（在 .inc 文件中定义）
; BYTE, WORD, DWORD 由 wasm 内置支持
; 地址类型无特殊区分（均为 DWORD）
```

---

## 2. GDT_ENTRY（段描述符）

### 结构定义

**总大小：8 bytes**

```
Offset  Size  Field          说明
00h     2     limit_lo       段限长低 16-bit
02h     2     base_lo        基地址低 16-bit
04h     1     base_mid       基地址中 8-bit
05h     1     access         访问权限字节
06h     1     flags_limit    高4位=标志, 低4位=限长高4-bit
07h     1     base_hi        基地址高 8-bit
```

### Access Byte 位定义

```
Bit 7: Present (P)      — 必须为 1（有效描述符）
Bit 6-5: DPL            — 特权级（0=Ring0, 3=Ring3）
Bit 4: System (S)       — 1=Code/Data, 0=System
Bit 3: Executable (E)   — 1=Code, 0=Data
Bit 2: Direction/C (DC) — Code: 1=Conforming; Data: 1=Expand-down
Bit 1: Writable (W)     — Code: Readable; Data: Writable
Bit 0: Accessed (A)     — CPU 自动设置
```

### Flags 位定义（flags_limit 高 4-bit）

```
Bit 7: Granularity (G)  — 1=4KB 粒度
Bit 6: D/B              — 1=32-bit, 0=16-bit
Bit 5: L                — 1=64-bit（仅 AMD64，本项目不用）
Bit 4: AVL              — 可用于 OS（本项目用于页锁定标记）
```

### wasm 宏定义

```asm
; ============================================================
; GDT_ENTRY - 段描述符结构（wasm 宏）
; ============================================================
GDT_ENTRY STRUC
    limit_lo    DW ?
    base_lo     DW ?
    base_mid    DB ?
    access      DB ?
    flags_limit DB ?
    base_hi     DB ?
GDT_ENTRY ENDS

; --- Access Byte 常量 ---
ACC_PRESENT     EQU 80h
ACC_DPL0        EQU 00h
ACC_DPL3        EQU 60h
ACC_CODE        EQU 18h     ; S=1, E=1
ACC_DATA        EQU 10h     ; S=1, E=0
ACC_READABLE    EQU 02h     ; Code: readable
ACC_WRITABLE    EQU 02h     ; Data: writable
ACC_CONFORMING  EQU 04h     ; Code: conforming
ACC_EXPAND_DOWN EQU 04h     ; Data: expand-down

; --- Flags 常量 ---
FLG_GRANULARITY EQU 80h     ; G=1 (4KB granularity)
FLG_32BIT       EQU 40h     ; D/B=1 (32-bit)
FLG_16BIT       EQU 00h     ; D/B=0 (16-bit)

; --- 辅助宏：构建完整描述符 ---
; 用法: GDT_DESC <base>, <limit>, <access>, <flags>
GDT_DESC MACRO base, limit, access, flags
    DW limit AND 0FFFFh
    DW base AND 0FFFFh
    DB (base SHR 16) AND 0FFh
    DB access
    DB ((limit SHR 16) AND 0Fh) OR (flags AND 0F0h)
    DB (base SHR 24) AND 0FFh
ENDM
```

### C struct

```c
typedef struct {
    u16 limit_lo;           /* 限长低 16-bit */
    u16 base_lo;            /* 基址低 16-bit */
    u8  base_mid;           /* 基址中 8-bit */
    u8  access;             /* 访问权限 */
    u8  flags_limit;        /* 高4bit=flags, 低4bit=limit[19:16] */
    u8  base_hi;            /* 基址高 8-bit */
} GDT_ENTRY;

/* Access byte 常量 */
#define ACC_PRESENT     0x80
#define ACC_DPL0        0x00
#define ACC_DPL3        0x60
#define ACC_CODE        0x18  /* S=1, E=1 */
#define ACC_DATA        0x10  /* S=1, E=0 */
#define ACC_READABLE    0x02
#define ACC_WRITABLE    0x02
#define ACC_CONFORMING  0x04

/* Flags 常量 */
#define FLG_GRANULARITY 0x80
#define FLG_32BIT       0x40

/* 基址/限长访问宏 */
#define GDT_BASE(e) \
    ((u32)(e).base_lo | ((u32)(e).base_mid << 16) | ((u32)(e).base_hi << 24))

#define GDT_LIMIT(e) \
    ((u32)(e).limit_lo | ((u32)((e).flags_limit & 0x0F) << 16))

/* 限长单位 */
#define GDT_IS_4KB(e) (((e).flags_limit & FLG_GRANULARITY) != 0)
#define GDT_IS_32BIT(e) (((e).flags_limit & FLG_32BIT) != 0)
```

### GDT 固定布局（偏移图）

| Index | 选择子 | 用途                       | Access  | Base | Limit         |
| ----- | ------ | -------------------------- | ------- | ---- | ------------- |
| 0     | 0000h  | Null 描述符                | —       | —    | —             |
| 1     | 0008h  | Host CS (16-bit, Ring 0)   | 9Ah     | 动态 | 0FFFFh        |
| 2     | 0010h  | Host DS (16-bit, Ring 0)   | 92h     | 动态 | 0FFFFh        |
| 3     | 0018h  | Host SS (16-bit, Ring 0)   | 92h     | 动态 | 0FFFFh        |
| 4     | 0020h  | Ring0 SS (32-bit, Ring 0)  | 92h+40h | 0    | 0FFFFFh (G=1) |
| 5     | 0028h  | Client CS (16-bit, Ring 3) | FAh     | 动态 | 动态          |
| 6     | 0030h  | Client DS (32-bit, Ring 3) | F2h+40h | 0    | 0FFFFFh (G=1) |
| 7     | 0038h  | Client SS (32-bit, Ring 3) | F2h+40h | 动态 | 动态          |

---

## 3. GDT_PTR

**总大小：6 bytes**

```
Offset  Size  Field
00h     2     limit   — GDT 表限长（entries × 8 - 1）
02h     4     base    — GDT 表基地址（线性地址）
```

```asm
GDT_PTR STRUC
    limit   DW ?
    base    DD ?
GDT_PTR ENDS
```

```c
typedef struct {
    u16 limit;
    u32 base;
} __attribute__((packed)) GDT_PTR;
/* 注意：必须 packed，避免编译器插入对齐字节 */
```

---

## 4. IDT_ENTRY（中断门描述符）

**总大小：8 bytes**

```
Offset  Size  Field
00h     2     offset_lo   — 处理程序偏移低 16-bit
02h     2     selector    — 代码段选择子
04h     1     reserved    — 保留（必须为 0）
05h     1     type_attr   — 类型+属性字节
06h     2     offset_hi   — 处理程序偏移高 16-bit
```

### Type/Attr 字节

```
Bit 7: Present (P)      — 1=有效
Bit 6-5: DPL            — 允许触发的特权级
Bit 4: 0                — 固定为 0
Bit 3-0: Type           — 0Eh=386 Interrupt Gate, 0Fh=386 Trap Gate
```

```asm
IDT_ENTRY STRUC
    offset_lo   DW ?
    selector    DW ?
    reserved    DB 0
    type_attr   DB ?
    offset_hi   DW ?
IDT_ENTRY ENDS

; --- Type 常量 ---
IDT_TYPE_INT_GATE   EQU 0Eh    ; 386 Interrupt Gate (自动清 IF)
IDT_TYPE_TRAP_GATE  EQU 0Fh    ; 386 Trap Gate (不清 IF)
IDT_TYPE_TASK_GATE  EQU 05h    ; Task Gate
```

```c
typedef struct {
    u16 offset_lo;
    u16 selector;
    u8  reserved;       /* 必须为 0 */
    u8  type_attr;
    u16 offset_hi;
} IDT_ENTRY;

#define IDT_TYPE_INT_GATE   0x8E  /* P=1, DPL=0, Type=0Eh */
#define IDT_TYPE_TRAP_GATE  0x8F  /* P=1, DPL=0, Type=0Fh */
#define IDT_TYPE_TRAP_DPL3  0xEF  /* P=1, DPL=3, Type=0Fh (INT 31h) */
```

---

## 5. IDT_PTR

**总大小：6 bytes** — 结构与 GDT_PTR 相同。

```asm
IDT_PTR STRUC
    limit   DW ?
    base    DD ?
IDT_PTR ENDS
```

```c
typedef struct {
    u16 limit;
    u32 base;
} __attribute__((packed)) IDT_PTR;
```

---

## 6. DPMI_CONTEXT（DPMI 客户端上下文）

**总大小：128 bytes (0x80h)**

保存切换时的完整客户端寄存器状态。SSOT: data-structures.md §3。

```
Offset  Size  Field            说明
00h     4     edi              EDI 寄存器
04h     4     esi              ESI 寄存器
08h     4     ebp              EBP 寄存器
0Ch     4     esp              ESP（客户端栈指针）
10h     4     ebx              EBX 寄存器
14h     4     edx              EDX 寄存器
18h     4     ecx              ECX 寄存器
1Ch     4     eax              EAX 寄存器
20h     4     eip              指令指针
24h     4     eflags           EFLAGS 标志寄存器
28h     2     cs               代码段选择子
2Ah     2     ds               数据段选择子
2Ch     2     es               附加段选择子
2Eh     2     fs               FS 选择子
30h     2     gs               GS 选择子
32h     2     ss               栈段选择子
34h     1     mode             运行模式（三态: 0=RM, 1=PM16, 2=PM32）
35h     1     active           客户端状态（0=inactive, 1=active）
36h     4     locked_stack_esp Locked PM Stack ESP（Host 内部，客户端不可见）
3Ah     2     locked_stack_ss  Locked PM Stack SS
3Ch     4     rm_stack_esp     Real Mode Stack ESP（Host 内部）
40h     2     rm_stack_ss      Real Mode Stack SS
```

```asm
; ============================================================
; DPMI_CONTEXT - 客户端上下文（wasm 宏）
; SSOT: data-structures.md §3
; ============================================================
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

/* 上下文大小常量（DPMI_CONTEXT 整体分配为 128B，保留扩展空间） */
#define DPMI_CONTEXT_SIZE  128   /* 0x80, wasm EQU = 80h */

/* 编译时验证偏移量 */
typedef char _dc_edi_check[(offsetof(DPMI_CONTEXT, edi) == 0x00) ? 1 : -1];
typedef char _dc_eip_check[(offsetof(DPMI_CONTEXT, eip) == 0x20) ? 1 : -1];
typedef char _dc_mode_check[(offsetof(DPMI_CONTEXT, mode) == 0x34) ? 1 : -1];
```

---

## 7. RMCS（Real Mode Call Structure）

**总大小：50 bytes (0x32h)**（DPMI 规范要求）  
8 dwords (00h-1Fh, 32 bytes) + 9 words (20h-31h, 18 bytes) = 50 bytes

用于 INT 31h 0300h/0301h/0302h/0303h 的参数传递。

```
Offset  Size  Field
00h     4     edi
04h     4     esi
08h     4     ebp
0Ch     4     reserved   — 必须为 0
10h     4     ebx
14h     4     edx
18h     4     ecx
1Ch     4     eax
20h     2     flags
22h     2     es
24h     2     ds
26h     2     fs
28h     2     gs
2Ah     2     ip
2Ch     2     cs
2Eh     2     sp
30h     2     ss
```

```asm
RMCS STRUC
    rmcs_edi      DD ?
    rmcs_esi      DD ?
    rmcs_ebp      DD ?
    rmcs_reserved DD 0       ; 必须为 0
    rmcs_ebx      DD ?
    rmcs_edx      DD ?
    rmcs_ecx      DD ?
    rmcs_eax      DD ?
    rmcs_flags    DW ?
    rmcs_es       DW ?
    rmcs_ds       DW ?
    rmcs_fs       DW ?
    rmcs_gs       DW ?
    rmcs_ip       DW ?
    rmcs_cs       DW ?
    rmcs_sp       DW ?
    rmcs_ss       DW ?
RMCS ENDS

RMCS_SIZE EQU $ - RMCS      ; = 50 bytes (0x32h)
```

```c
typedef struct {
    u32 edi;
    u32 esi;
    u32 ebp;
    u32 reserved;     /* 必须为 0 */
    u32 ebx;
    u32 edx;
    u32 ecx;
    u32 eax;
    u16 flags;
    u16 es;
    u16 ds;
    u16 fs;
    u16 gs;
    u16 ip;
    u16 cs;
    u16 sp;
    u16 ss;
} RMCS;

/* RMCS 字段偏移常量（用于 ASM 直接索引） */
#define RMCS_OFF_EDI     0x00
#define RMCS_OFF_ESI     0x04
#define RMCS_OFF_EBP     0x08
#define RMCS_OFF_RESERVED 0x0C
#define RMCS_OFF_EBX     0x10
#define RMCS_OFF_EDX     0x14
#define RMCS_OFF_ECX     0x18
#define RMCS_OFF_EAX     0x1C
#define RMCS_OFF_FLAGS   0x20
#define RMCS_OFF_ES      0x22
#define RMCS_OFF_DS      0x24
#define RMCS_OFF_FS      0x26
#define RMCS_OFF_GS      0x28
#define RMCS_OFF_IP      0x2A
#define RMCS_OFF_CS      0x2C
#define RMCS_OFF_SP      0x2E
#define RMCS_OFF_SS      0x30
```

**约束**：

- RMCS 是静态结构，所有 Call-Back 共用同一结构
- 重入时必须使用独立的 RMCS buffer（参见 L4 实施指南）
- `reserved` 字段必须始终为 0

---

## 8. PAGE_TABLE_ENTRY（页表条目）

**总大小：4 bytes**

```
Bit 31-12: Physical Page Frame — 物理页帧号
Bit 11-9:  AVL                  — 可用（OS 自定义）
Bit 8:     G (Global)           — 全局页
Bit 7:     PS (Page Size)       — 0=4KB, 1=4MB（仅 PDE）
Bit 6:     D (Dirty)            — 已写入
Bit 5:     A (Accessed)         — 已访问
Bit 4:     PCD                  — 禁用页缓存
Bit 3:     PWT                  — 写穿缓存
Bit 2:     U/S (User/Supervisor)— 0=特权, 1=用户
Bit 1:     R/W (Read/Write)     — 0=只读, 1=读写
Bit 0:     P (Present)          — 1=有效
```

```asm
; 页表条目位掩码
PTE_PRESENT     EQU 00000001h
PTE_READWRITE   EQU 00000002h
PTE_USER        EQU 00000004h
PTE_WRITE_THRU  EQU 00000008h
PTE_CACHE_DIS   EQU 00000010h
PTE_ACCESSED    EQU 00000020h
PTE_DIRTY       EQU 00000040h
PTE_4MB         EQU 00000080h     ; 仅 PDE
PTE_GLOBAL      EQU 00000100h
PTE_AVL_MASK    EQU 00000E00h     ; AVL 位
PTE_FRAME_MASK  EQU 0FFFFF000h    ; 物理页帧号

; AVL 位用途（DP4G 自定义）
PTE_LOCKED      EQU 00000200h     ; AVL bit 9: 页已锁定
```

```c
typedef u32 PAGE_TABLE_ENTRY;

/* 位掩码常量 */
#define PTE_PRESENT     0x001
#define PTE_READWRITE   0x002
#define PTE_USER        0x004
#define PTE_WRITE_THRU  0x008
#define PTE_CACHE_DIS   0x010
#define PTE_ACCESSED    0x020
#define PTE_DIRTY       0x040
#define PTE_4MB         0x080  /* 仅 PDE */
#define PTE_GLOBAL      0x100
#define PTE_LOCKED      0x200  /* AVL: 页已锁定 */
#define PTE_FRAME_MASK  0xFFFFF000UL

/* 访问宏 */
#define PTE_PHYS_ADDR(pte)  ((pte) & PTE_FRAME_MASK)
#define PTE_IS_PRESENT(pte) (((pte) & PTE_PRESENT) != 0)
#define PTE_IS_LOCKED(pte)  (((pte) & PTE_LOCKED) != 0)
```

---

## 9. IRCB（Interrupt Reflect Control Block）

**总大小：24 bytes**

```
Offset  Size  Field
00h     4     rm_handler_seg    — RM handler 段地址
04h     4     rm_handler_off    — RM handler 偏移
08h     4     pm_handler_sel    — PM handler 选择子
0Ch     4     pm_handler_off    — PM handler 偏移
10h     2     int_num           — 中断号
12h     1     flags             — 控制标志
13h     1     reentry_count     — 当前重入层数
14h     4     rmcs_ptr          — 关联 RMCS buffer 指针
18h     1     priority          — 优先级（0=最高）
19h     3     reserved
```

```asm
IRCB STRUC
    ircb_rm_seg    DD ?
    ircb_rm_off    DD ?
    ircb_pm_sel    DD ?
    ircb_pm_off    DD ?
    ircb_int_num   DW ?
    ircb_flags     DB ?
    ircb_reentry   DB ?
    ircb_rmcs_ptr  DD ?
    ircb_priority  DB ?
    ircb_reserved  DB 3 DUP (?)
IRCB ENDS

; --- IRCB Flags ---
IRCB_HAS_PM_HANDLER  EQU 01h
IRCB_HAS_RM_HANDLER  EQU 02h
IRCB_AUTO_REFLECT    EQU 04h     ; 自动反射到 RM
IRCB_CHAIN           EQU 08h     ; 链式传递
```

```c
typedef struct {
    u32 rm_handler_seg;
    u32 rm_handler_off;
    u32 pm_handler_sel;
    u32 pm_handler_off;
    u16 int_num;
    u8  flags;
    u8  reentry_count;
    u32 rmcs_ptr;
    u8  priority;
    u8  reserved[3];
} __attribute__((packed)) IRCB;
/* 注意：必须 packed 确保大小 = 24 bytes（无对齐填充） */

#define IRCB_HAS_PM_HANDLER 0x01
#define IRCB_HAS_RM_HANDLER 0x02
#define IRCB_AUTO_REFLECT   0x04
#define IRCB_CHAIN          0x08
```

---

## 10. 枚举定义

### DPMI 功能号枚举

```c
/* DPMI Function Numbers (INT 31h AX values) */
enum DPMI_FUNCTION {
    /* Group 0x00: LDT Descriptor Management */
    DPMI_ALLOC_LDT          = 0x0000,
    DPMI_FREE_LDT           = 0x0001,
    DPMI_SEG_TO_DESC        = 0x0002,
    DPMI_GET_SEL_INC        = 0x0003,
    DPMI_GET_SEG_BASE       = 0x0006,
    DPMI_SET_SEG_BASE       = 0x0007,
    DPMI_SET_SEG_LIMIT      = 0x0008,
    DPMI_SET_ACCESS_RIGHTS  = 0x0009,
    DPMI_CREATE_CS_ALIAS    = 0x000A,
    DPMI_GET_DESCRIPTOR     = 0x000B,
    DPMI_SET_DESCRIPTOR     = 0x000C,
    DPMI_ALLOC_SPEC_DESC    = 0x000D,

    /* Group 0x01: DOS Memory Management */
    DPMI_ALLOC_DOS_MEM      = 0x0100,
    DPMI_FREE_DOS_MEM       = 0x0101,
    DPMI_RESIZE_DOS_MEM     = 0x0102,

    /* Group 0x02: Interrupt Services */
    DPMI_GET_RM_INT_VEC     = 0x0200,
    DPMI_SET_RM_INT_VEC     = 0x0201,
    DPMI_GET_PM_EXC_HDL     = 0x0202,
    DPMI_SET_PM_EXC_HDL     = 0x0203,
    DPMI_GET_PM_INT_VEC     = 0x0204,
    DPMI_SET_PM_INT_VEC     = 0x0205,

    /* Group 0x03: Translation Services */
    DPMI_SIM_RM_INT         = 0x0300,
    DPMI_CALL_RM_FAR        = 0x0301,
    DPMI_CALL_RM_IRET       = 0x0302,
    DPMI_ALLOC_CALLBACK     = 0x0303,
    DPMI_FREE_CALLBACK      = 0x0304,
    DPMI_GET_STATE_ADDR     = 0x0305,
    DPMI_GET_RAW_SWITCH     = 0x0306,

    /* Group 0x04: Version */
    DPMI_GET_VERSION        = 0x0400,

    /* Group 0x05: Memory Management */
    DPMI_GET_FREE_INFO      = 0x0500,
    DPMI_ALLOC_MEMORY       = 0x0501,
    DPMI_FREE_MEMORY        = 0x0502,
    DPMI_RESIZE_MEMORY      = 0x0503,

    /* Group 0x06: Page Locking */
    DPMI_LOCK_PAGES         = 0x0600,
    DPMI_UNLOCK_PAGES       = 0x0601,
    DPMI_MARK_RM_PAGEABLE   = 0x0602,
    DPMI_RELOCK_RM          = 0x0603,
    DPMI_GET_PAGE_SIZE      = 0x0604,

    /* Group 0x07: Demand Paging (optional) */
    DPMI_MARK_PAGE_CAND     = 0x0702,
    DPMI_DISCARD_PAGES      = 0x0703,

    /* Group 0x08: Physical Address Mapping */
    DPMI_PHYS_MAP           = 0x0800,

    /* Group 0x09: Virtual Interrupt State */
    DPMI_GET_DIS_VIRQ       = 0x0900,
    DPMI_GET_ENA_VIRQ       = 0x0901,
    DPMI_GET_VIRQ_STATE     = 0x0902,

    /* Group 0x0A: Vendor Specific */
    DPMI_VENDOR_API         = 0x0A00,

    /* Group 0x0B: Debug Registers */
    DPMI_SET_WATCHPOINT     = 0x0B00,
    DPMI_CLR_WATCHPOINT     = 0x0B01,
    DPMI_GET_WP_STATE       = 0x0B02,
    DPMI_RESET_WATCHPOINT   = 0x0B03
};
```

### 错误码枚举

> **来源说明**：These error codes are from the DPMI 1.0 specification and common host implementations (e.g. CWSDPMI, HDPMI).
> DPMI 0.9 does **not** define specific error codes (§4 "Error Codes"): it only specifies that bit 15 is set to indicate an error.
> 各具体错误码编号（0x8001 ~ 0x8026）是 DPMI 1.0 引入并广泛被后续实现采纳的标准。

```c
/* DPMI Error Codes
 * Source: DPMI 1.0 specification and common host implementations.
 * DPMI 0.9 only defines bit 15 = error indicator, no specific codes.
 */
enum DPMI_ERROR {
    DPMI_ERR_NOT_SUPPORTED      = 0x8001,  /* function not supported */
    DPMI_ERR_INVALID_STATE      = 0x8002,  /* object in invalid state */
    DPMI_ERR_INTEGRITY          = 0x8003,  /* integrity violation */
    DPMI_ERR_DEADLOCK           = 0x8004,  /* potential deadlock */
    DPMI_ERR_RESOURCE_UNAVAIL   = 0x8010,  /* resource unavailable */
    DPMI_ERR_RESOURCE_RETRY     = 0x8011,  /* resource unavailable (retry) */
    DPMI_ERR_LINEAR_UNAVAIL     = 0x8012,  /* linear addr (not available) */
    DPMI_ERR_PHYSICAL_UNAVAIL   = 0x8013,  /* physical addr unavailable */
    DPMI_ERR_BACKING_UNAVAIL    = 0x8014,  /* backing store unavailable */
    DPMI_ERR_CALLBACK_UNAVAIL   = 0x8015,  /* callback unavailable */
    DPMI_ERR_HANDLES_UNAVAIL    = 0x8016,  /* handles unavailable */
    DPMI_ERR_INVALID_VALUE      = 0x8021,  /* invalid value */
    DPMI_ERR_INVALID_SELECTOR   = 0x8022,  /* invalid selector */
    DPMI_ERR_ALLOCATION         = 0x8023,  /* allocation failed (DPMI 1.0) */
    DPMI_ERR_INVALID_HANDLE     = 0x8024,  /* invalid handle */
    DPMI_ERR_LOCK_VIOLATION     = 0x8025,  /* lock count exceeded */
    DPMI_ERR_INVALID_FP_ARG     = 0x8026   /* invalid floating-point argument */
};
```

### wasm 错误码常量

```asm
DPMI_ERR_NOT_SUPPORTED      EQU 8001h
DPMI_ERR_INVALID_STATE       EQU 8002h
DPMI_ERR_INTEGRITY           EQU 8003h
DPMI_ERR_DEADLOCK            EQU 8004h
DPMI_ERR_RESOURCE_UNAVAIL    EQU 8010h
DPMI_ERR_RESOURCE_RETRY      EQU 8011h
DPMI_ERR_LINEAR_UNAVAIL      EQU 8012h
DPMI_ERR_PHYSICAL_UNAVAIL    EQU 8013h
DPMI_ERR_BACKING_UNAVAIL     EQU 8014h
DPMI_ERR_CALLBACK_UNAVAIL    EQU 8015h
DPMI_ERR_HANDLES_UNAVAIL     EQU 8016h
DPMI_ERR_INVALID_VALUE       EQU 8021h
DPMI_ERR_INVALID_SELECTOR    EQU 8022h
DPMI_ERR_ALLOCATION          EQU 8023h    ; allocation failed (DPMI 1.0)
DPMI_ERR_INVALID_HANDLE      EQU 8024h
DPMI_ERR_LOCK_VIOLATION      EQU 8025h
DPMI_ERR_INVALID_FP_ARG      EQU 8026h    ; invalid FP argument
```

---

## 11. 选择子计算规则

```
Selector = (Index << 3) | (TI << 2) | RPL

  Index: GDT/LDT 中的描述符索引 (0 ~ max)
  TI:    Table Indicator — 0=GDT, 1=LDT
  RPL:   Requested Privilege Level — 0=Ring0, 3=Ring3
```

| 类型                 | TI  | RPL | 示例                     |
| -------------------- | --- | --- | ------------------------ |
| Host (Ring 0, GDT)   | 0   | 0   | Index 1 → Selector 0008h |
| Client (Ring 3, GDT) | 0   | 3   | Index 6 → Selector 0033h |
| Client LDT (Ring 3)  | 1   | 3   | Index 0 → Selector 0007h |

---

## 12. 尺寸校验要求

> **编译期校验**：使用 `static_assert`（C++98 中等价方案）或链接期检查确保类型大小正确。

```c
/* C++98 等价 static_assert：利用数组负大小触发编译错误 */
#define STATIC_ASSERT(cond, msg) \
    typedef char msg[(cond) ? 1 : -1]

STATIC_ASSERT(sizeof(GDT_ENTRY) == 8,   gdt_entry_size_check);
STATIC_ASSERT(sizeof(GDT_PTR) == 6,     gdt_ptr_size_check);
STATIC_ASSERT(sizeof(IDT_ENTRY) == 8,   idt_entry_size_check);
STATIC_ASSERT(sizeof(DPMI_CONTEXT) == 128, dpmi_context_size_check);
STATIC_ASSERT(sizeof(RMCS) == 50,       rmcs_size_check);
STATIC_ASSERT(sizeof(IRCB) == 24,       ircb_size_check);
```
