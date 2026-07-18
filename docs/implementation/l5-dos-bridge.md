# L5 DOS 调用桥接实施指南

> 本指南说明 DP4G 的 L5 层（DOS 调用桥接）实现要点。L5 负责将 PM 客户端的 DOS 系统调用（INT 21h 等）翻译为实模式可执行的形式，并处理段寄存器翻译和数据交换。

---

## 1. 实现目标

- 拦截 PM 客户端的 INT 21h 调用
- 按子功能分组处理（文件操作、内存管理、进程管理、设备控制）
- 将 PM 选择子地址翻译为 RM 段:偏移地址
- 管理 Transfer Buffer（PM↔RM 数据交换中间缓冲区）
- 维护 per-client DTA（DOS Transfer Area）
- 处理特殊的 DOS 功能（文件读写、控制台输出等）

---

## 2. 关键步骤

### 步骤 1：INT 21h 拦截机制

```asm
; PM 客户端执行 INT 21h 时，IDT 中注册的 handler 捕获
; 根据子功能号分类处理

int21h_pm_handler:
    USE32
    ; 保存 PM 上下文
    pushad
    push ds
    push es

    ; AH = 子功能号
    movzx ebx, ah

    ; 按功能号分组路由
    cmp ah, 3Ch           ; 文件操作起始
    jb  .check_memory
    cmp ah, 57h           ; 文件操作结束
    jbe .file_ops

.check_memory:
    cmp ah, 48h           ; 内存管理
    jb  .check_process
    cmp ah, 4Ah
    jbe .memory_ops

.check_process:
    cmp ah, 4Bh           ; 进程管理
    jb  .check_device
    cmp ah, 4Dh
    jbe .process_ops

.check_device:
    cmp ax, 4400h         ; IOCTL Get Device Info
    je  .device_ops

    ; 通用处理：直接反射到 RM
    jmp .generic_reflect

.generic_reflect:
    ; 大多数 INT 21h 调用可以直接反射到 RM
    ; 只需翻译段寄存器参数
    call translate_selectors_to_segments
    call l4_simulate_rm_interrupt_21h
    call translate_segments_to_selectors
    jmp .return_to_client
```

### 步骤 2：子功能分组处理

**文件操作（3Ch-57h）**：

```c
/* 文件操作处理 */
/* AH=3Ch: Create File */
/* AH=3Dh: Open File */
/* AH=3Eh: Close File */
/* AH=3Fh: Read File */
/* AH=40h: Write File */
/* AH=41h: Delete File */
/* AH=42h: Seek */
/* etc. */

void l5_handle_file_op(u8 ah, DPMI_CONTEXT *ctx)
{
    /* 文件操作核心问题：
     * 1. 文件名缓冲区在 PM 线性地址空间
     * 2. RM DOS 需要 RM 段:偏移格式
     * 3. 需要先拷贝到 Transfer Buffer
     */

    switch (ah) {
    case 0x3C: /* Create File */
    case 0x3D: /* Open File */
        /* DS:EDX = 文件名指针（PM selector:offset） */
        /* 翻译为 RM 段:偏移，拷贝文件名到 Transfer Buffer */
        translate_filename_to_rm(ctx->ds, ctx->edx, transfer_buf);
        break;
    case 0x3F: /* Read File */
    case 0x40: /* Write File */
        /* DS:EDX = 数据缓冲区（PM linear addr） */
        /* ECX = 字节数 */
        /* 需要在 Transfer Buffer 中分配临时空间 */
        if (ctx->ecx > TRANSFER_BUF_SIZE) {
            /* 大数据块：分块传输 */
            l5_chunked_transfer(ctx);
        }
        break;
    }
    /* 默认：直接反射到 RM */
    l5_reflect_to_rm(ctx);
}
```

**内存管理（48h-4Ah）**：

```asm
; AH=48h: Allocate DOS Memory Block
; 输入：BX = paragraphs
; 输出：AX = RM segment（成功）
;       CF=1 失败，BX = 最大可用 paragraphs

; AH=49h: Free DOS Memory Block
; 输入：ES = RM segment to free

; AH=4Ah: Resize DOS Memory Block
; 输入：ES = segment, BX = new paragraphs
```

**进程管理（4Bh-4Dh）**：

```asm
; AH=4Bh: Exec (Load and Execute Program)
; DS:EDX = 命令行字符串（PM selector）
; ES:EBX = 参数块（PM selector）
; 需要翻译两个指针对象

; AH=4Ch: Terminate
; 客户端退出→host 清理资源→返回 DOS

; AH=4Dh: Get Return Code
; AX = 子进程返回值
```

### 步骤 3：段寄存器翻译

```c
/*
 * 选择子 → 线性地址 → RM 物理地址
 *
 * PM 下的指针是 selector:offset 形式
 * RM 下需要 segment:offset 形式
 * segment = 线性地址 >> 4（取段值）
 * offset  = 线性地址 & 0xF（段内偏移）
 */

typedef struct {
    u16 rm_segment;   /* 对应的 RM 段值 */
    u16 rm_offset;    /* RM 段内偏移 */
} TRANSLATED_ADDR;

/*
 * 将 PM selector:offset 翻译为 RM segment:offset
 * 前提：线性地址必须在 1MB 以内（常规内存范围内）
 */
int l5_translate_selector(u16 selector, u32 offset,
                          TRANSLATED_ADDR *result)
{
    u32 base = l3_get_segment_base(selector);
    u32 linear = base + offset;

    /* 检查：线性地址必须 < 1MB（DOS 可访问范围） */
    if (linear >= 0x100000) {
        /* 超出 DOS 范围→需要使用 Transfer Buffer */
        return -1;
    }

    /* 标准翻译：segment = linear >> 4 */
    result->rm_segment = (u16)(linear >> 4);
    result->rm_offset = (u16)(linear & 0xF);
    return 0;
}

/*
 * 对于超出 1MB 范围的地址：使用 Transfer Buffer 中转
 */
void l5_use_transfer_buffer(DPMI_CONTEXT *ctx, u16 selector,
                            u32 offset, u32 size, int read_mode)
{
    u32 transfer_linear;
    u32 transfer_seg;

    /* Transfer Buffer 分配在 1MB 以内的 RM 常规内存 */
    transfer_linear = g_transfer_buf_linear;
    transfer_seg = (u16)(transfer_linear >> 4);

    if (read_mode) {
        /* PM→RM: 从 PM 线性地址拷贝到 Transfer Buffer */
        memcpy(transfer_linear, selector_to_linear(selector) + offset, size);
    } else {
        /* RM→PM: 从 Transfer Buffer 拷贝到 PM 线性地址 */
        memcpy(selector_to_linear(selector) + offset, transfer_linear, size);
    }

    /* 设置 RM 指针指向 Transfer Buffer */
    ctx->ds = transfer_seg;
    ctx->edx = 0;  /* offset = 0 */
}
```

### 步骤 4：Transfer Buffer 管理

```c
/* Transfer Buffer - PM↔RM 数据交换中间区 */
#define TRANSFER_BUF_SIZE  4096    /* 4KB */

static u32 g_transfer_buf_linear;   /* 线性地址（< 1MB） */
static u16 g_transfer_buf_rm_seg;  /* RM 段地址 */

/*
 * 初始化 Transfer Buffer
 * 通过 DOS INT 21h AH=48h 在常规内存分配
 */
void l5_init_transfer_buffer(void)
{
    /* 分配 paragraphs = 4096/16 = 256 */
    u16 seg = dos_alloc_memory(256);
    g_transfer_buf_rm_seg = seg;
    g_transfer_buf_linear = (u32)seg << 4;
}

/*
 * 分块传输：数据量超过 Transfer Buffer 容量时使用
 */
void l5_chunked_transfer(DPMI_CONTEXT *ctx)
{
    u32 remaining = ctx->ecx;
    u32 src_addr = selector_to_linear(ctx->ds) + ctx->edx;
    u32 offset = 0;

    while (remaining > 0) {
        u32 chunk = (remaining > TRANSFER_BUF_SIZE)
                    ? TRANSFER_BUF_SIZE : remaining;

        /* 拷贝 chunk 到 Transfer Buffer */
        memcpy(g_transfer_buf_linear, src_addr + offset, chunk);

        /* 在 RM 下执行操作（如文件写入） */
        ctx->ecx = chunk;
        ctx->ds = g_transfer_buf_rm_seg;
        ctx->edx = 0;
        l5_reflect_to_rm(ctx);

        /* 检查返回状态 */
        if (ctx->flags & CARRY_FLAG)
            break;  /* RM 侧报错 */

        offset += chunk;
        remaining -= chunk;
        ctx->eax -= chunk;  /* 更新已传输计数 */
    }
}
```

### 步骤 5：DTA 管理

```c
/*
 * DOS Transfer Area (DTA)
 * 每个 DPMI 客户端有独立的 DTA
 * 存储在 RM 可访问的常规内存中
 */

#define DTA_SIZE  128     /* DTA 最大 128 bytes */

typedef struct {
    u16 rm_seg;           /* DTA 在 RM 内存中的段地址 */
    u32 linear_addr;      /* 线性地址 */
    u8  data[DTA_SIZE];   /* PM 侧缓存（用于快速访问） */
} CLIENT_DTA;

/* 为每个客户端维护独立 DTA */
static CLIENT_DTA g_client_dta[MAX_CLIENTS];

/*
 * INT 21h AH=1Ah: Set DTA Address
 * 客户端设置 DTA 地址
 * PM 侧的 DTA 指针需要翻译到 RM 侧
 */
void l5_set_dta(int client_id, u16 selector, u32 offset)
{
    /* 将 PM 线性地址翻译到预分配的 RM DTA */
    u32 pm_linear = selector_to_linear(selector) + offset;
    /* 记录 PM 侧 DTA 地址，用于后续同步 */
    g_client_dta[client_id].linear_addr = pm_linear;
    /* RM 侧使用预分配的 DTA */
}
```

---

## 3. 数据结构

| 数据结构          | 用途             | 详见                         |
| ----------------- | ---------------- | ---------------------------- |
| `DPMI_CONTEXT`    | 客户端调用上下文 | `specs/common-types-spec.md` |
| `RMCS`            | RM 调用结构      | `specs/common-types-spec.md` |
| `TRANSLATED_ADDR` | 翻译后的 RM 地址 | 本层内部                     |
| `CLIENT_DTA`      | Per-client DTA   | 本层内部                     |

---

## 4. 接口约定

### L5 对外 API

| 函数                              | 说明                           |
| --------------------------------- | ------------------------------ |
| `l5_handle_int21h(ctx)`           | INT 21h 总入口，按 AH 分组路由 |
| `l5_translate_selector(sel, off)` | 选择子翻译为 RM 段:偏移        |
| `l5_init_transfer_buffer()`       | 初始化 Transfer Buffer         |
| `l5_set_dta(client_id, sel, off)` | 设置客户端 DTA                 |

### L4 → L5（调用方）

L4 中断反射层在检测到 INT 21h 时调用 L5 处理。

---

## 5. 验收标准

- [ ] INT 21h 从 PM 客户端正确反射到 RM DOS
- [ ] 文件操作（创建/打开/读/写/关闭）正确执行
- [ ] DOS 控制台输出（INT 21h AH=09h/02h）正确显示
- [ ] 段寄存器翻译正确：PM selector→RM segment（1MB 以内地址）
- [ ] Transfer Buffer 中转机制正确（超出 1MB 的地址通过 buffer 传输）
- [ ] 分块传输在大数据量时正常工作
- [ ] DTA per-client 独立，不互相干扰
- [ ] AH=4Ch（terminate）正确清理并返回 DOS

---

## 6. 已知陷阱

1. **Transfer Buffer 大小限制**：4KB buffer，大文件读写需要分块。分块传输时 RM 侧文件句柄必须保持不变
2. **DOS 不可重入**：DOS 内核（INT 21h）不是可重入的。如果 PM 客户端在中断 handler 中调用 INT 21h，可能导致 DOS 死锁
3. **DOS InDOS flag**：需要检查 InDOS 标志（INT 21h AH=34h 获取指针），InDOS > 0 时不能调用大多数 DOS 功能
4. **选择子有效性**：翻译前必须验证 selector 是否有效（非 null，在 LDT 范围内）
5. **栈段翻译**：SS:ESP 翻译尤其重要。客户端 PM 栈可能在 1MB 以上，需要确保 RM 侧有替代栈
6. **文件路径长度**：DOS 文件路径最大 79 bytes（含 NUL），Transfer Buffer 需预分配足够空间
7. **FCB（File Control Block）操作**：部分 INT 21h 使用 FCB（旧式文件操作），需要额外翻译 FCB 结构
