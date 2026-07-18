# L6 客户端加载器规格

> 定义 L6 层（客户端加载器）的模块边界、API 规格、支持的文件格式和验收标准。

---

## 1. 模块责任边界

### 做什么

- 解析 LX/LE 可执行文件格式
- 解析 OMF 对象文件记录（LNAMES、SEGDEF、GRPDEF、LEDATA、FIXUPP、PUBDEF、EXTDEF、MODEND）
- 处理重定位（FIXUPP 记录修正）
- 为客户端分配内存布局（代码段/数据段/BSS/堆栈）
- 建立客户端初始执行上下文（CS:EIP、段寄存器、Flags）
- 提供 INT 2Fh AX=1687h 入口点信息
- 创建 PSP 选择子

### 不做什么

- 不进行 RM↔PM 切换（由 L1 负责）
- 不管理 GDT/LDT 位图（由 L3 负责，L6 调用 L3 API 分配）
- 不处理 DOS 调用（由 L5 负责）
- 不处理工具链兼容性（由 L7 负责）

---

## 2. 初始化流程规格

L6 的初始化在被请求加载客户端时触发：

1. 打开客户端文件（INT 21h AH=3Dh）
2. 读取文件头，识别格式（LX/LE/OMF）
3. 验证 magic number
4. 读取 Object Table
5. 依次加载每个对象（分配内存 + 读取页面数据）
6. 处理 FIXUPP 重定位记录
7. 分配客户端堆栈
8. 建立初始 DPMI_CONTEXT
9. 创建 PSP 选择子
10. 返回入口点信息

---

## 3. API 规格

### 对外 API

| 函数                         | 参数             | 返回值                  | 说明           |
| ---------------------------- | ---------------- | ----------------------- | -------------- |
| `l6_load_client(filename)`   | filename: char\* | CLIENT_MODULE\* 或 NULL | 加载客户端     |
| `l6_setup_context(module)`   | CLIENT_MODULE\*  | 0=成功                  | 建立初始上下文 |
| `l6_get_entry_point(module)` | CLIENT_MODULE\*  | sel: u16, off: u32      | 获取入口点     |
| `l6_unload_client(module)`   | CLIENT_MODULE\*  | —                       | 释放所有资源   |
| `l6_get_int2f_entry()`       | —                | seg: u16, off: u16      | 1687h 入口     |

> **CLIENT_MODULE 结构体定义详见 implementation/l6-client-loader.md（L6 层内部类型）。**

### 文件格式解析规格

#### LX 格式支持

| 字段                 | 处理方式                   |
| -------------------- | -------------------------- |
| Magic ('LX' = 4C58h) | 验证，不匹配则拒绝         |
| cpu_type             | 必须 ≥ 2 (386)             |
| object_count         | 遍历 Object Table          |
| eip_object / eip     | 记录入口点                 |
| esp_object / esp     | 记录初始栈                 |
| page_size            | 从 header 读取（通常 4KB） |

**Object Table 处理**：

| Object 类型                 | 处理                           |
| --------------------------- | ------------------------------ |
| 可执行（LX_OBJ_EXECUTABLE） | 分配内存，设为 Code 描述符     |
| 数据（LX_OBJ_WRITABLE）     | 分配内存，设为 Data 描述符     |
| 只读                        | 分配内存，设为只读 Data 描述符 |
| 32-bit（LX_OBJ_32BIT）      | D/B=1                          |

#### OMF 格式支持

| 记录类型         | 处理                                             |
| ---------------- | ------------------------------------------------ |
| LNAMES (96h)     | 建立名称列表（段名、类名、覆盖名）               |
| SEGDEF (98h/99h) | 建立段定义（base, limit, align, combine, class） |
| GRPDEF (9Ah)     | 建立组定义（关联多个段）                         |
| EXTDEF (8Ch)     | 记录外部名称（用于跨模块链接）                   |
| PUBDEF (90h/91h) | 记录公共名称（导出符号）                         |
| LEDATA (A0h/A1h) | 加载数据到对应段                                 |
| FIXUPP (9Ch/9Dh) | 处理重定位                                       |
| MODEND (8Ah/8Bh) | 模块结束（含入口点信息）                         |

#### FIXUPP 处理规格

| Location Type | 含义                          | 修正方式                      |
| ------------- | ----------------------------- | ----------------------------- |
| 0             | Low-order byte of offset      | 8-bit 偏移修正                |
| 1             | Selector (segment)            | 写入 selector 值              |
| 2             | 16-bit pointer (seg:off)      | 写入 selector + offset        |
| 3             | 32-bit offset                 | 写入 32-bit 线性偏移          |
| 4             | 16-bit offset                 | 写入 16-bit 偏移              |
| 5             | 32-bit pointer                | 写入 selector + 32-bit offset |
| 9             | 32-bit offset (self-relative) | 写入 PC-relative 偏移         |
| 13            | 32-bit offset (self-relative) | 同 9                          |

### 内存布局规格

```
客户端内存布局（由 L6 建立）:

┌──────────────────┐ 高地址
│ 堆栈段 (SS:ESP)  │ 由 header 或分配
├──────────────────┤
│ 数据段 (DS)      │ 可写，BSS 清零
├──────────────────┤
│ 代码段 (CS:EIP)  │ 可执行+可读
├──────────────────┤
│ PSP (ES)         │ 256 bytes，含命令行参数
└──────────────────┘ 低地址
```

### 初始上下文规格

| 寄存器 | 值                    | 说明                    |
| ------ | --------------------- | ----------------------- |
| CS     | entry_object_selector | 入口所在对象的 selector |
| EIP    | header.eip            | 入口偏移                |
| SS     | stack_object_selector | 栈对象 selector         |
| ESP    | header.esp 或栈顶     | 初始 ESP                |
| DS     | data_group_selector   | 数据组 selector         |
| ES     | PSP_selector          | PSP 256 bytes           |
| FS     | 0 (null)              | —                       |
| GS     | 0 (null)              | —                       |
| EFLAGS | 0x0202 (IF=1)         | 中断启用                |

---

## 4. 容量约束

| 资源           | 最大值               | 说明                  |
| -------------- | -------------------- | --------------------- |
| 客户端文件大小 | 受 DOS 文件 I/O 限制 | INT 21h 单次读 < 64KB |
| Object 数量    | ≤ 65535              | u16 限制              |
| 线性内存总分配 | 受 L3 可用内存限制   | —                     |
| PSP 大小       | 256 bytes            | 固定                  |

---

## 5. 错误处理规格

| 错误       | 触发条件                 | 行为                             |
| ---------- | ------------------------ | -------------------------------- |
| 文件不存在 | INT 21h AH=3Dh CF=1      | 打印错误，退出                   |
| 格式不识别 | Magic ≠ 'LX'/'LE'        | 打印 "Unknown format"，退出      |
| CPU 不支持 | cpu_type < 2             | 打印 "386 required"，退出        |
| 内存不足   | l3_alloc_memory 失败     | 打印 "Out of memory"，退出       |
| 重定位溢出 | 16-bit fixup 值 > 0xFFFF | 打印 "Relocation overflow"，退出 |
| 无入口点   | MODEND 无 entry flag     | 打印 "No entry point"，退出      |

---

## 6. 验收标准

### Given/When/Then 列表

| #   | Given                       | When           | Then                                        |
| --- | --------------------------- | -------------- | ------------------------------------------- |
| 1   | 有效 LX 文件                | l6_load_client | 返回有效 CLIENT_MODULE\*                    |
| 2   | 文件头 Magic ≠ 'LX'         | l6_load_client | 返回 NULL，打印格式错误                     |
| 3   | 2 个 Objects（Code+Data）   | 加载           | 各分配 4KB 对齐内存                         |
| 4   | BSS 区域                    | 加载后         | 全零                                        |
| 5   | FIXUPP 16-bit segment fixup | 重定位         | 写入正确的 selector 值                      |
| 6   | FIXUPP 32-bit offset fixup  | 重定位         | 写入正确的线性偏移                          |
| 7   | 入口点 eip_object=1, eip=0  | setup_context  | CS=object[0].sel, EIP=0                     |
| 8   | 初始 ESP 未指定             | setup_context  | ESP=stack 顶部（stack_base + stack_size）   |
| 9   | PSP 选择子                  | —              | selector 有效，limit=256, base=PSP 物理地址 |
| 10  | INT 2Fh AX=1687h            | —              | 返回 CS:IP 指向 PM entry point              |
| 11  | 加载后执行入口              | CS:EIP 处      | 客户端代码开始执行                          |
