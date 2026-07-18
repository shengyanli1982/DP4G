# L6 客户端加载器实施指南

> 本指南说明 DP4G 的 L6 层（客户端加载器）实现要点。L6 负责加载和初始化 DPMI 客户端程序（LX/LE/OMF 格式），建立执行环境。

---

## 1. 实现目标

- 解析 LX/LE 可执行文件格式
- 解析 OMF 对象文件记录（LNAMES、SEGDEF、GRPDEF、LEDATA、FIXUPP）
- 处理重定位（FIXUPP 记录中的 segment-relative 偏移修正）
- 分配内存布局（代码段、数据段、BSS、堆栈）
- 建立客户端初始执行上下文（CS:EIP、段寄存器、堆栈）
- 提供 INT 2Fh AX=1687h 入口点

---

## 2. 关键步骤

### 步骤 1：LX/LE 格式头部解析

```c
/* LX 文件头结构 */
typedef struct {
    u16 magic;              /* 'LX' = 4C58h */
    u8  byte_order;         /* 0 = little-endian */
    u8  word_order;         /* 0 = little-endian */
    u32 format_level;       /* 格式版本 */
    u16 cpu_type;           /* CPU 类型: 1=286, 2=386, 3=486 */
    u16 target_os;          /* 目标 OS */
    u32 module_version;
    u32 module_flags;
    u32 module_pages;       /* 总页数 */
    u32 eip_object;         /* 入口点所在对象号 */
    u32 eip;                /* 入口点偏移 */
    u32 esp_object;         /* 初始栈所在对象号 */
    u32 esp;                /* 初始 ESP */
    u32 page_size;          /* 页大小（通常 4KB） */
    u32 last_page_size;     /* 最后一页有效大小 */
    u32 fixup_size;         /* Fixup 区域大小 */
    u32 fixup_checksum;
    u32 loader_size;        /* Loader 区域大小 */
    u32 loader_checksum;
    u32 object_table_off;   /* Object Table 偏移 */
    u32 object_count;       /* 对象数量 */
    u32 object_page_map_off;/* Object Page Map 偏移 */
    u32 resource_table_off;
    u32 resource_count;
    u32 resident_names_off;
    u32 entry_table_off;    /* Entry Table 偏移 */
    u32 module_directives_off;
    u32 module_directives_count;
    u32 fixup_page_table_off;
    u32 fixup_record_table_off;
    /* ... 更多字段 */
} LX_HEADER;

/* 对象表条目 */
typedef struct {
    u32 virtual_size;       /* 对象的虚拟大小 */
    u32 reloc_base_addr;    /* 重定位基地址 */
    u32 object_flags;       /* 对象标志 */
    u32 page_table_index;   /* 页表索引 */
    u32 page_table_entries; /* 页表条目数 */
    u32 reserved;
} LX_OBJECT;

/* 对象标志 */
#define LX_OBJ_READABLE    0x0001
#define LX_OBJ_WRITABLE    0x0002
#define LX_OBJ_EXECUTABLE  0x0004
#define LX_OBJ_32BIT       0x2000
```

### 步骤 2：OMF 记录解析

```c
/* OMF 记录类型 */
#define OMF_LNAMES   0x96   /* 名称列表 */
#define OMF_SEGDEF   0x98   /* 段定义 */
#define OMF_GRPDEF   0x9A   /* 组定义 */
#define OMF_EXTDEF   0x8C   /* 外部名称定义 */
#define OMF_PUBDEF   0x90   /* 公共名称定义 */
#define OMF_LEDATA   0xA0   /* 逻辑枚举数据 */
#define OMF_FIXUPP   0x9C   /* 重定位记录 */
#define OMF_MODEND   0x8A   /* 模块结束 */

/*
 * 解析 OMF 文件（逐条记录处理）
 */
int l6_parse_omf(const u8 *data, u32 size, CLIENT_MODULE *module)
{
    u32 offset = 0;

    while (offset < size) {
        u8  record_type = data[offset];
        u16 record_len = *(u16 *)(data + offset + 1);
        const u8 *record_data = data + offset + 3;

        switch (record_type) {
        case OMF_LNAMES:
            l6_parse_lnames(record_data, record_len, module);
            break;
        case OMF_SEGDEF:
            l6_parse_segdef(record_data, record_len, module);
            break;
        case OMF_GRPDEF:
            l6_parse_grpdef(record_data, record_len, module);
            break;
        case OMF_LEDATA:
            l6_parse_ledata(record_data, record_len, module);
            break;
        case OMF_FIXUPP:
            l6_parse_fixupp(record_data, record_len, module);
            break;
        case OMF_MODEND:
            /* 模块结束，检查入口点 */
            if (record_data[0] & 0x40) {
                module->has_entry = 1;
                /* 解析入口点地址 */
            }
            return 0;
        }

        offset += 3 + record_len;  /* type(1) + len(2) + data */
    }
    return -1;  /* 未找到 MODEND */
}
```

### 步骤 3：重定位处理

```c
/*
 * FIXUPP 记录处理
 * 修正代码/数据中的地址引用，使其指向正确的加载地址
 */
void l6_parse_fixupp(const u8 *data, u16 len, CLIENT_MODULE *module)
{
    u16 offset = 0;

    while (offset < len) {
        u8 byte = data[offset++];

        if (byte & 0x80) {
            /* FIXUP subrecord */
            u8  location_type = (byte >> 2) & 0x07;
            u16 data_offset = /* 从后续字节解析 */;
            u8  fixup_method = byte & 0x03;

            u8 target_byte = data[offset++];
            u8 target_method = (target_byte >> 5) & 0x07;
            u16 target_index = /* 从后续字节解析 */;

            /* 根据 fixup 类型修正 */
            switch (location_type) {
            case 0: /* 16-bit offset */
                *(u16 *)(module->image + data_offset) +=
                    module->segment_bases[target_index];
                break;
            case 1: /* 16-bit segment */
                *(u16 *)(module->image + data_offset) =
                    module->segment_selectors[target_index];
                break;
            case 5: /* 32-bit offset */
                *(u32 *)(module->image + data_offset) +=
                    module->segment_bases[target_index];
                break;
            }
        } else {
            /* THREAD subrecord（优化：后续 FIXUP 共享同一 target） */
            /* 保存线程信息 */
        }
    }
}
```

### 步骤 4：内存布局分配

```c
/*
 * 客户端内存布局
 * 按 LX Object Table 分配段空间
 */
int l6_allocate_client_memory(CLIENT_MODULE *module)
{
    u32 i;

    for (i = 0; i < module->header.object_count; i++) {
        LX_OBJECT *obj = &module->objects[i];
        u32 size = obj->virtual_size;
        u32 linear;
        u32 handle;

        /* 4KB 对齐 */
        size = (size + 0xFFF) & ~0xFFF;

        /* 通过 L3 分配线性内存 */
        if (l3_alloc_memory(size, &linear, &handle) != 0)
            return -1;

        module->object_bases[i] = linear;
        module->object_handles[i] = handle;

        /* 创建对应 GDT 描述符 */
        u16 sel = l3_alloc_gdt_descriptor();
        l3_set_segment_base(sel, linear);
        l3_set_segment_limit(sel, obj->virtual_size - 1);

        /* 设置访问权限 */
        u8 access = 0x92;  /* present, ring 3, data, writable */
        if (obj->object_flags & LX_OBJ_EXECUTABLE)
            access |= 0x08;  /* code segment */
        if (obj->object_flags & LX_OBJ_32BIT)
            access |= 0x40;  /* 32-bit (D/B=1) */

        l3_set_access_rights(sel, access);
        module->object_selectors[i] = sel;
    }

    /* 加载页面数据到分配的线性地址 */
    l6_load_pages(module);

    return 0;
}

/*
 * 加载页面数据（从文件到线性地址）
 */
void l6_load_pages(CLIENT_MODULE *module)
{
    u32 i;
    u32 page_size = module->header.page_size;
    u32 file_offset = /* 数据区域起始偏移 */;

    for (i = 0; i < module->header.object_count; i++) {
        LX_OBJECT *obj = &module->objects[i];
        u32 dest = module->object_bases[i];
        u32 j;

        for (j = 0; j < obj->page_table_entries; j++) {
            /* 从文件读取页面数据 */
            u32 src_offset = file_offset + /* page offset */;
            memcpy(dest + j * page_size,
                   module->file_data + src_offset,
                   page_size);
        }

        /* BSS 区域清零 */
        u32 loaded_size = obj->page_table_entries * page_size;
        if (loaded_size < obj->virtual_size) {
            memzero(dest + loaded_size,
                    obj->virtual_size - loaded_size);
        }
    }
}
```

### 步骤 5：建立初始上下文

```c
/*
 * 设置客户端初始执行状态
 */
int l6_setup_client_context(CLIENT_MODULE *module)
{
    DPMI_CONTEXT *ctx = &module->context;

    /* CS:EIP = 入口点 */
    ctx->cs = module->object_selectors[module->header.eip_object - 1];
    ctx->eip = module->header.eip;

    /* SS:ESP = 初始栈 */
    ctx->ss = module->object_selectors[module->header.esp_object - 1];
    ctx->esp = module->header.esp;

    /* DS = 数据段（通常是第 2 个对象） */
    ctx->ds = module->object_selectors[1];  /* 或根据 GROUP 定义 */

    /* ES = PSP 段（DPMI 规范要求） */
    ctx->es = l6_create_psp_selector();

    /* FS = GS = 0（null selector） */
    ctx->fs = 0;
    ctx->gs = 0;

    /* Flags: IF=1, IOPL=0 */
    ctx->flags = 0x0202;  /* IF = 1 */

    return 0;
}

/*
 * 创建 PSP 选择子（DPMI 规范要求 ES 指向 PSP）
 * PSP (Program Segment Prefix) 在 RM 内存的起始 256 bytes
 */
u16 l6_create_psp_selector(void)
{
    u16 sel = l3_alloc_ldt_descriptor();
    l3_set_segment_base(sel, (u32)g_psp_segment << 4);
    l3_set_segment_limit(sel, 0xFF);  /* 256 bytes */
    return sel;
}
```

---

## 3. 数据结构

| 数据结构        | 用途               | 详见                         |
| --------------- | ------------------ | ---------------------------- |
| `LX_HEADER`     | LX 文件头          | 本层内部                     |
| `LX_OBJECT`     | LX 对象表条目      | 本层内部                     |
| `CLIENT_MODULE` | 客户端模块控制结构 | 本层内部                     |
| `DPMI_CONTEXT`  | 客户端初始上下文   | `specs/common-types-spec.md` |

---

## 4. 接口约定

### L6 对外 API

| 函数                         | 说明                             |
| ---------------------------- | -------------------------------- |
| `l6_load_client(filename)`   | 加载客户端文件到内存             |
| `l6_setup_context(module)`   | 建立客户端初始执行上下文         |
| `l6_get_entry_point(module)` | 获取入口点地址                   |
| `l6_get_int2f_entry()`       | 获取 INT 2Fh AX=1687h 的入口地址 |

### L3 → L6（内存分配依赖）

L6 调用 L3 的 `l3_alloc_memory` 和 `l3_alloc_gdt_descriptor` 为客户端分配空间。

---

## 5. 验收标准

- [ ] 正确解析 LX 文件头，获取 Object Table 和 Entry Table
- [ ] 正确解析 OMF 记录（LNAMES、SEGDEF、LEDATA、FIXUPP）
- [ ] 重定位正确处理：segment-relative 偏移修正后地址正确
- [ ] 代码段/数据段/BSS 正确加载到分配的线性地址
- [ ] BSS 区域已清零
- [ ] 入口点 CS:EIP 正确设置，指向入口对象
- [ ] 初始段寄存器设置正确（CS、SS、DS、ES=PSP）
- [ ] INT 2Fh AX=1687h 返回正确的入口点信息
- [ ] 加载的客户端可以成功执行到入口点

---

## 6. 已知陷阱

1. **LX 页面大小**：LX 文件的页面大小可能不是 4KB（可配置），需从 header 读取
2. **OMF 记录嵌套**：FIXUPP 中的 THREAD subrecord 影响后续 FIXUP 的 target 解析，必须正确维护线程状态
3. **Group vs Segment**：OMF 中 GRPDEF 将多个 segment 组合为 group，加载时 group 内所有 segment 共享同一基址
4. **重定位溢出**：16-bit fixup 可能导致溢出（segment 值超过 0xFFFF），需要错误检测
5. **BSS 初始化**：BSS 区域（未初始化数据）必须清零。C 运行时依赖 BSS 全零
6. **堆栈对齐**：ESP 必须 4 字节对齐（32-bit 模式），否则某些指令（如 SSE）会触发 #GP
7. **PSP 兼容性**：DOS 程序的 PSP 在 offset 0x80 处有命令行参数，DPMI 客户端可能需要解析
8. **多模块客户端**：一些客户端由多个 OMF 模块链接而成，需处理 EXTDEF/PUBDEF 的跨模块引用
