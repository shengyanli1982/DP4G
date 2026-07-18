# 统一基线规则

> 本文档是跨文档一致性审计的产出物，定义了 DP4G 项目中所有文档必须遵循的统一基线规则。
> 各文档应与本文档保持一致，如有冲突以本文档为准（除非经正式评审修改）。

---

## 1. 术语表（统一使用）

### 1.1 核心角色

| 统一术语 (中文) | 统一术语 (英文) | 禁止用法                         | 说明                                  |
| --------------- | --------------- | -------------------------------- | ------------------------------------- |
| DPMI Host       | DPMI Host       | ~~DPMI 服务器~~、~~DPMI server~~ | 提供 DPMI 服务的底层程序（DP4G 自身） |
| DPMI 客户端     | DPMI Client     | ~~DPMI 应用~~、~~DPMI program~~  | 请求 DPMI 服务的 32-bit 应用程序      |

### 1.2 CPU 模式

| 统一术语        | 缩写                    | 说明                                    |
| --------------- | ----------------------- | --------------------------------------- |
| 实模式          | RM (Real Mode)          | x86 16-bit 传统模式                     |
| 保护模式        | PM (Protected Mode)     | x86 32-bit 保护模式                     |
| 16-bit 保护模式 | PM16                    | RM 切换到 PM 的过渡态（仅用于内部状态） |
| 32-bit 保护模式 | PM32                    | 标准 DPMI 客户端运行模式                |
| 虚拟 8086 模式  | V86 (Virtual 8086 Mode) | 在 PM 下运行 RM 程序                    |

### 1.3 内存与地址

| 统一术语 | 英文             | 说明                                    |
| -------- | ---------------- | --------------------------------------- |
| 线性地址 | Linear Address   | 分页机制下的虚拟地址空间地址            |
| 物理地址 | Physical Address | 实际硬件内存地址                        |
| 段选择子 | Selector         | 16-bit，GDT/LDT 索引 + TI + RPL         |
| 描述符   | Descriptor       | 8 bytes，定义段的 base/limit/attributes |
| 段       | Segment          | RM 下的 16-bit 段地址                   |

### 1.4 数据结构缩写

| 缩写 | 全称                            | 大小                           |
| ---- | ------------------------------- | ------------------------------ |
| GDT  | Global Descriptor Table         | 256 entries x 8B = 2KB         |
| LDT  | Local Descriptor Table          | 256 entries x 8B = 2KB（动态） |
| IDT  | Interrupt Descriptor Table      | 256 entries x 8B = 2KB         |
| PDT  | Page Directory Table            | 1024 entries x 4B = 4KB        |
| PT   | Page Table                      | 1024 entries x 4B = 4KB        |
| RMCS | Real Mode Call Structure        | 50 bytes / 0x32h（DPMI 规范固定） |
| IRCB | Interrupt Reflect Control Block | 24 bytes（DP4G 定义）          |
| TSS  | Task State Segment              | 104 bytes（最小结构）          |

### 1.5 栈

| 统一术语        | 大小                   | 说明                      |
| --------------- | ---------------------- | ------------------------- |
| Locked PM Stack | 4KB（锁定）            | 首次硬件中断/异常自动切换 |
| RM Stack        | 512 bytes 以上（锁定） | RM/PM 切换过渡栈          |
| Ring 0 Stack    | Host 私有              | Host 特权级栈             |
| Client PM Stack | 客户端管理             | 客户端正常执行栈          |

---

## 2. 错误码（统一定义）

### 2.1 DPMI 接口错误码（SSOT: common-types-spec.md）

客户端通过 INT 31h 可见的错误码，遵循 DPMI 0.9 规范：

| 常量名                    | 值     | 说明                         |
| ------------------------- | ------ | ---------------------------- |
| DPMI_ERR_NOT_SUPPORTED    | 0x8001 | function not supported       |
| DPMI_ERR_INVALID_STATE    | 0x8002 | object in invalid state      |
| DPMI_ERR_INTEGRITY        | 0x8003 | integrity violation          |
| DPMI_ERR_DEADLOCK         | 0x8004 | potential deadlock           |
| DPMI_ERR_RESOURCE_UNAVAIL | 0x8010 | resource unavailable         |
| DPMI_ERR_RESOURCE_RETRY   | 0x8011 | resource unavailable (retry) |
| DPMI_ERR_LINEAR_UNAVAIL   | 0x8012 | linear addr not available    |
| DPMI_ERR_PHYSICAL_UNAVAIL | 0x8013 | physical addr unavailable    |
| DPMI_ERR_BACKING_UNAVAIL  | 0x8014 | backing store unavailable    |
| DPMI_ERR_CALLBACK_UNAVAIL | 0x8015 | callback unavailable         |
| DPMI_ERR_HANDLES_UNAVAIL  | 0x8016 | handles unavailable          |
| DPMI_ERR_INVALID_VALUE    | 0x8021 | invalid value                |
| DPMI_ERR_INVALID_SELECTOR | 0x8022 | invalid selector             |
| DPMI_ERR_RESERVED_8023    | 0x8023 | (reserved)                   |
| DPMI_ERR_INVALID_HANDLE   | 0x8024 | invalid handle               |
| DPMI_ERR_LOCK_VIOLATION   | 0x8025 | lock count exceeded          |
| DPMI_ERR_INVALID_FP_ARG   | 0x8026 | invalid FP argument          |

### 2.2 内部错误码

Host 内部 C 函数使用的错误码，不暴露给客户端：

| 常量名           | 值  | 说明           | 使用层 |
| ---------------- | --- | -------------- | ------ |
| MEM_OK           | 0   | 成功           | L3     |
| MEM_ERR_NO_MEM   | 1   | 内存不足       | L3     |
| MEM_ERR_INVALID  | 2   | 无效参数       | L3     |
| MEM_ERR_LOCKED   | 3   | 锁定页面数超限 | L3     |
| SWITCH_OK        | 0   | 切换成功       | L1     |
| SWITCH_ERR_GP    | 1   | #GP 异常       | L1     |
| SWITCH_ERR_V86   | 2   | V86 模式检测   | L1     |
| SWITCH_ERR_STACK | 3   | 栈切换失败     | L1     |

### 2.3 错误码映射规则

内部函数返回 MEM_ERR_NO_MEM 时，L2 分发器应将其映射为 DPMI_ERR_RESOURCE_UNAVAIL (0x8010) 再返回给客户端。**内部错误码不可直接暴露给 DPMI 客户端**。

---

## 3. 数据结构引用规范

### 3.1 SSOT 归属

| 结构体       | SSOT 文件                       | 大小          | 说明                                                              |
| ------------ | ------------------------------- | ------------- | ----------------------------------------------------------------- |
| GDT_ENTRY    | specs/common-types-spec.md      | 8 bytes       | 字段名: limit_lo, base_lo, base_mid, access, flags_limit, base_hi |
| GDT_PTR      | specs/common-types-spec.md      | 6 bytes       | packed                                                            |
| GDT_TABLE    | architecture/data-structures.md | 可变          | 含 count + next_free                                              |
| IDT_ENTRY    | specs/common-types-spec.md      | 8 bytes       | —                                                                 |
| DPMI_CONTEXT | architecture/data-structures.md | 128 bytes     | 含 Host 内部栈指针，mode 为 u8 三态                               |
| RMCS         | specs/common-types-spec.md      | 50 bytes (0x32h) | DPMI 规范固定                                                  |
| PAGE_ENTRY   | specs/common-types-spec.md      | 4 bytes (u32) | 常量前缀统一使用 PTE\_                                            |
| PAGE_DIR     | specs/common-types-spec.md      | 4096 bytes    | 1024 entries                                                      |
| PAGE_TABLE   | specs/common-types-spec.md      | 4096 bytes    | 1024 entries                                                      |
| IRCB         | specs/common-types-spec.md      | 24 bytes      | 含 RM+PM 双 handler 地址                                          |
| TSS          | architecture/data-structures.md | 104 bytes     | 最小结构                                                          |
| HOST_GLOBAL  | architecture/data-structures.md | 约 80 bytes   | Host 全局控制块                                                   |

### 3.2 GDT_ENTRY 统一字段名

```
Offset  Size  Field          说明
00h     2     limit_lo       段限长低 16-bit
02h     2     base_lo        基地址低 16-bit
04h     1     base_mid       基地址中 8-bit
05h     1     access         访问权限字节
06h     1     flags_limit    高4位=标志, 低4位=限长高4-bit
07h     1     base_hi        基地址高 8-bit
```

所有文档（包括 data-structures.md、coding-standards.md、implementation 文档）必须使用上述字段名。

### 3.3 DPMI_CONTEXT 统一结构

以 architecture/data-structures.md 的 128 bytes 定义为基准：

- 总大小：128 bytes（DPMI_CONTEXT_SIZE EQU 80h）
- mode 字段：u8，三态（0=RM, 1=PM16, 2=PM32）
- active 字段：u8（0=inactive, 1=active）
- 包含 locked_stack_esp/ss 和 rm_stack_esp/ss
- 所有实施文档引用此定义，不得使用简化版本

### 3.4 IRCB 统一结构

以 specs/common-types-spec.md 的 24 bytes 定义为基准：

- 包含 RM handler (seg+off) 和 PM handler (sel+off) 双地址
- 包含 int_num、flags、reentry_count、rmcs_ptr、priority
- 所有实施文档引用此定义

### 3.5 页面标志常量统一前缀

统一使用 `PTE_` 前缀（与 common-types-spec 一致）：

| 常量名         | 值         | 说明                |
| -------------- | ---------- | ------------------- |
| PTE_PRESENT    | 0x001      | 页存在              |
| PTE_READWRITE  | 0x002      | 可写                |
| PTE_USER       | 0x004      | Ring 3 可访问       |
| PTE_WRITE_THRU | 0x008      | Write-Through       |
| PTE_CACHE_DIS  | 0x010      | Cache Disable       |
| PTE_ACCESSED   | 0x020      | 已访问              |
| PTE_DIRTY      | 0x040      | 已脏                |
| PTE_4MB        | 0x080      | Page Size Extension |
| PTE_GLOBAL     | 0x100      | 全局页              |
| PTE_LOCKED     | 0x200      | AVL: 页已锁定       |
| PTE_FRAME_MASK | 0xFFFFF000 | 物理页帧号          |

---

## 4. 命名规范

### 4.1 层名称

| 层号 | 统一中文名称    | 统一英文名称            |
| ---- | --------------- | ----------------------- |
| L0   | 实模式 Stub     | Real Mode Stub          |
| L1   | 模式切换核心    | Mode Switch Core        |
| L2   | DPMI 服务分发器 | DPMI Service Dispatcher |
| L3   | 内存管理器      | Memory Manager          |
| L4   | 中断反射层      | Interrupt Reflect Layer |
| L5   | DOS 调用桥接    | DOS Call Bridge         |
| L6   | 客户端加载器    | Client Loader           |
| L7   | 工具链兼容层    | Toolchain Compat Layer  |

### 4.2 GDT 访问权限常量（统一使用 common-types-spec 定义）

| ASM 常量     | 值  | C 常量 | 说明           |
| ------------ | --- | ------ | -------------- |
| ACC_PRESENT  | 80h | 0x80   | Present bit    |
| ACC_DPL0     | 00h | 0x00   | DPL = 0        |
| ACC_DPL3     | 60h | 0x60   | DPL = 3        |
| ACC_CODE     | 18h | 0x18   | S=1, E=1       |
| ACC_DATA     | 10h | 0x10   | S=1, E=0       |
| ACC_READABLE | 02h | 0x02   | Code: readable |
| ACC_WRITABLE | 02h | 0x02   | Data: writable |

### 4.3 Selector 常量

| ASM 常量            | 值    | C 常量 | 说明             |
| ------------------- | ----- | ------ | ---------------- |
| GDT_NULL / SEL_NULL | 0000h | 0x0000 | Null descriptor  |
| GDT_HCS / SEL_HCS   | 0008h | 0x0008 | Host 16-bit CS   |
| GDT_HDS / SEL_HDS   | 0010h | 0x0010 | Host DS          |
| GDT_HSS / SEL_HSS   | 0018h | 0x0018 | Host SS          |
| GDT_R0SS / SEL_R0SS | 0020h | 0x0020 | Ring 0 SS        |
| GDT_CCS / SEL_CCS   | 0028h | 0x0028 | Client CS        |
| GDT_CDS / SEL_CDS   | 0030h | 0x0030 | Client DS        |
| GDT_CSS / SEL_CSS   | 0038h | 0x0038 | Client SS        |
| GDT_LDT_BASE        | 0040h | —      | LDT 动态区域起始 |

---

## 5. 数字/尺寸常量

### 5.1 统一常量表

| 常量               | 值               | 来源                                        | 说明                        |
| ------------------ | ---------------- | ------------------------------------------- | --------------------------- |
| GDT 固定描述符数   | 8                | common-types-spec, l0-spec                  | Null + 7 功能描述符         |
| GDT 总条目数       | 256              | common-types-spec, l3-spec                  | 编译期配置                  |
| LDT 最大条目数     | 256              | common-types-spec, l3-spec, data-structures | 编译期配置（LDT_POOL_SIZE） |
| IDT 条目数         | 256              | common-types-spec, l0-spec                  | 256 个中断/异常向量         |
| GDT_ENTRY 大小     | 8 bytes          | common-types-spec                           | —                           |
| IDT_ENTRY 大小     | 8 bytes          | common-types-spec                           | —                           |
| RMCS 大小          | 50 bytes (0x32h) | common-types-spec                           | DPMI 规范固定               |
| DPMI_CONTEXT 大小  | 128 bytes        | data-structures                             | 含 Host 内部状态            |
| IRCB 大小          | 24 bytes         | common-types-spec                           | 含双 handler 地址           |
| TSS 最小大小       | 104 bytes        | data-structures                             | 仅用 SS0:ESP0               |
| 页大小 (PAGE_SIZE) | 4096 bytes       | common-types-spec                           | —                           |
| Locked PM Stack    | 4KB              | \_context.md, l4-spec                       | DPMI 规范固定               |
| RM Stack 最小      | 512 bytes (200h) | dpmi-0.9-service-analysis                   | DPMI 规范最低要求           |
| Transfer Buffer    | 4KB (4096 bytes) | l5-spec, l5-implementation                  | 编译期可配                  |
| MAX_REENTRY        | 3                | l4-spec                                     | 最大重入深度                |
| PSP 大小           | 256 bytes        | l6-spec                                     | DPMI 规范固定               |

### 5.2 DPMI 函数号统一范围

| Group | AX 范围     | 功能           | MVP        |
| ----- | ----------- | -------------- | ---------- |
| 0x00  | 0000h-000Dh | LDT 描述符管理 | 大部分必须 |
| 0x01  | 0100h-0102h | DOS 内存管理   | 必须/推荐  |
| 0x02  | 0200h-0205h | 中断服务       | 必须       |
| 0x03  | 0300h-0306h | 翻译服务       | 必须/推荐  |
| 0x04  | 0400h       | 获取版本       | 必须       |
| 0x05  | 0500h-0503h | 内存管理       | 必须/推荐  |
| 0x06  | 0600h-0604h | 页锁定         | 必须/推荐  |
| 0x07  | 0702h-0703h | 需求分页       | 可选       |
| 0x08  | 0800h       | 物理地址映射   | 推荐       |
| 0x09  | 0900h-0902h | 虚拟中断状态   | 必须       |
| 0x0A  | 0A00h       | 厂商 API       | 可选       |
| 0x0B  | 0B00h-0B03h | 调试寄存器     | 可选       |

### 5.3 DPMI 版本信息

- AH = 0, AL = 9 (DPMI v0.9)
- CL = 03h+ (CPU: 80386 或更高)
- BX bit 0 = 1 (支持 32-bit 客户端)

---

## 6. 文档维护规则

1. **SSOT 原则**: 每个数据结构/常量有且仅有一个权威定义文件（见第 3.1 节），其他文档必须引用而非复制定义。
2. **变更同步**: 修改基线文档中的任何结构/常量时，必须同步更新所有引用该结构的文档。
3. **引用格式**: 在文档中引用公共数据结构时，使用 "详见 specs/common-types-spec.md" 格式，不复制结构体定义。
4. **审计周期**: 每次新增或修改规格文档后，应执行跨文档一致性审计验证基线规则未被破坏。
5. **实施文档约束**: implementation/ 目录下的文档不得重新定义已在 specs/ 或 architecture/ 中定义的数据结构，仅可引用。
