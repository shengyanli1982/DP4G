# DPMI 0.9 服务逐条分析

> 本文档对 DPMI 0.9 规范中全部 function 进行逐条分析，标注 MVP 优先级（必须 / 推荐 / 可选），作为 DP4G 实现的规格依据。

---

## 进入/退出保护模式（非 Int 31h）

DPMI 客户端通过 Int 2Fh 与 host 交互完成模式切换，不经过 Int 31h 分发。

### Int 2Fh AX=1687h — 获取保护模式入口点

**优先级：必须实现**

| 字段       | 说明                                                  |
| ---------- | ----------------------------------------------------- |
| 调用方式   | `Int 2Fh`, `AX = 1687h`                               |
| 返回 AX    | `0000h` = 成功，非零 = 无 DPMI host                   |
| 返回 BX    | Flags：bit 0 = 1 表示支持 32-bit 客户端               |
| 返回 CL    | CPU 类型：`02h` = 80286，`03h` = 80386，`04h` = 80486 |
| 返回 DH.DL | DPMI 版本号（主.次）                                  |
| 返回 SI    | Host 私有数据段落数（Paragraphs），客户端需预分配     |
| 返回 ES:DI | 保护模式入口点地址（RM 段:偏移）                      |

### Int 2Fh AX=1686h — 模式检测

**优先级：必须实现**

用于检测当前是否已在保护模式下运行。

### Int 21h AH=4Ch — 终止保护模式程序

**优先级：必须实现**

客户端正常退出时调用，host 负责清理资源并返回实模式。

---

## 进入保护模式完整流程

```
1. Int 2Fh AX=1687h  → 获取入口点 ES:DI 及 SI（私有数据段落数）
2. 若 SI ≠ 0：
   Int 21h AH=48h     → 分配 SI paragraphs 的 host 私有数据内存块
3. 设置调用参数：
   AX = flags（bit 0 = 1 表示 32-bit 客户端）
   ES = 上一步分配的 host data segment
4. Call ES:DI        → 调用保护模式入口点
5. 成功返回（Carry Clear）：
   CS = 16-bit selector（限制 64K，与 RM CS 等效）
   SS = selector（限制 64K，与 RM SS 等效）
   DS = selector（RM DS 等效）
   ES = selector（指向 PSP，限制 100h bytes）
   FS = GS = 0（null selector）

失败返回（Carry Set）：
   进入保护模式失败，客户端应处理错误
```

---

## Function Groups 完整分析

### Group 0x00：LDT Descriptor Management

管理局部描述符表（LDT）中的段描述符，是 DPMI 客户端访问内存段的基础机制。

| AX    | 功能名称                     | 输入参数                                             | 输出参数                             | MVP     |
| ----- | ---------------------------- | ---------------------------------------------------- | ------------------------------------ | ------- |
| 0000h | Allocate LDT Descriptors     | CX = 分配数量                                        | AX = base selector（首个选择子）     | ✅ 必须 |
| 0001h | Free LDT Descriptor          | BX = selector 释放                                   | —                                    | ✅ 必须 |
| 0002h | Segment to Descriptor        | BX = RM segment                                      | AX = selector（创建后不可修改/释放） | ✅ 必须 |
| 0003h | Get Next Selector Increment  | —                                                    | AX = increment（永远成功）           | ✅ 必须 |
| 0006h | Get Segment Base             | BX = selector                                        | CX:DX = 32-bit base address          | ✅ 必须 |
| 0007h | Set Segment Base             | BX = selector，CX:DX = base                          | —                                    | ✅ 必须 |
| 0008h | Set Segment Limit            | BX = selector，CX:DX = limit                         | > 1MB 时须页对齐                     | ✅ 必须 |
| 0009h | Set Access Rights            | BX = selector，CL = access byte，CH = extended attrs | —                                    | ✅ 必须 |
| 000Ah | Create Code Segment Alias    | BX = code segment selector                           | AX = data segment alias selector     | ✅ 必须 |
| 000Bh | Get Descriptor               | BX = selector，ES:DI = 8-byte buffer                 | 读回完整描述符                       | 🔶 推荐 |
| 000Ch | Set Descriptor               | BX = selector，ES:DI = 8-byte buffer                 | 写入完整描述符                       | 🔶 推荐 |
| 000Dh | Allocate Specific Descriptor | BX = 指定 selector                                   | 按指定 selector 分配                 | ⬜ 可选 |

**关键说明**：

- `0002h`（Segment to Descriptor）创建的描述符**不得修改或释放**（host 所有）
  - 替代建议：如需频繁查看不同实模式地址，应使用 Allocate Descriptor (AX=0000h) + Set Segment Base (AX=0007h) 替代
- `0003h`（Get Next Selector Increment）永远成功，无需错误检查
- `0008h`：当 limit > 1MB 时，host 必须将其向上页对齐（4KB）
- `000Ah`：代码段别名用于允许 32-bit 客户端读写自身代码段（绕过只读限制）

---

### Group 0x01：DOS Memory Management

管理实模式 DOS 内存块（常规内存），对应 RM 段地址空间。

| AX    | 功能名称                  | 输入参数                           | 输出参数                       | MVP     |
| ----- | ------------------------- | ---------------------------------- | ------------------------------ | ------- |
| 0100h | Allocate DOS Memory Block | DX = paragraphs（16 bytes/para）   | AX = RM segment，DX = selector | ✅ 必须 |
| 0101h | Free DOS Memory Block     | DX = selector（由 0100h 返回）     | —                              | ✅ 必须 |
| 0102h | Resize DOS Memory Block   | DX = selector，BX = new paragraphs | BX = new selector（可能改变）  | 🔶 推荐 |

**关键说明**：

- DX 参数单位为 paragraph（1 paragraph = 16 bytes）
- `0102h` resize 后 selector 可能发生变化，必须使用返回值更新引用

---

### Group 0x02：Interrupt Services

管理实模式中断向量、保护模式异常处理器和 PM 中断向量。

| AX    | 功能名称                 | 输入参数                         | 输出参数                  | MVP     |
| ----- | ------------------------ | -------------------------------- | ------------------------- | ------- |
| 0200h | Get RM Interrupt Vector  | BL = interrupt number            | CX:DX = seg:off（RM IVT） | ✅ 必须 |
| 0201h | Set RM Interrupt Vector  | BL = int#，CX:DX = seg:off       | —                         | ✅ 必须 |
| 0202h | Get PM Exception Handler | BL = 00h–0Fh（异常号）           | CX:EDX = selector:offset  | ✅ 必须 |
| 0203h | Set PM Exception Handler | BL = exception，CX:EDX = sel:off | —                         | ✅ 必须 |
| 0204h | Get PM Interrupt Vector  | BL = int#（20h–FFh）             | CX:EDX = selector:offset  | ✅ 必须 |
| 0205h | Set PM Interrupt Vector  | BL = int#，CX:EDX = sel:off      | —                         | ✅ 必须 |

**中断处理规则**：

- **硬件中断（20h–2Fh）**：总是先反射到 PM handler 链，最后 fallthrough 到 RM handler
- **软件中断**：不自动切换栈（与硬件中断不同）
- **特殊中断**：Int 1Ch（定时器）、Int 23h（Ctrl+C）、Int 24h（Critical Error）在 RM 执行时也反射到 PM handler

---

### Group 0x03：Translation Services

实现 PM 代码调用 RM 代码（或反之）的翻译机制，是 DPMI 互操作的核心。

| AX    | 功能名称                         | 输入参数                                      | 输出参数                                       | MVP     |
| ----- | -------------------------------- | --------------------------------------------- | ---------------------------------------------- | ------- |
| 0300h | Simulate RM Interrupt            | BL = int#，BH = flags，ES:DI = RMCS ptr       | RMCS 更新（模拟 RM int 后返回）                | ✅ 必须 |
| 0301h | Call RM Procedure（Far Return）  | ES:DI = RMCS ptr                              | RMCS 更新                                      | ✅ 必须 |
| 0302h | Call RM Procedure（Iret Return） | ES:DI = RMCS ptr                              | RMCS 更新                                      | ✅ 必须 |
| 0303h | Allocate RM Call-Back            | DS:SI = PM addr，ES:DI = RMCS ptr，CX = count | CX:DX = RM seg:off（call-back 入口）           | ✅ 必须 |
| 0304h | Free RM Call-Back                | CX:DX = RM call-back addr                     | —                                              | ✅ 必须 |
| 0305h | Get State Save/Restore Addresses | —                                             | AX = flags，BX:CX = RM addrs，SI:DI = PM addrs | 🔶 推荐 |
| 0306h | Get Raw Mode Switch Addresses    | —                                             | AX = flags，BX:CX = RM→PM，SI:DI = PM→RM       | 🔶 推荐 |

**RMCS 结构（0x32h / 50 bytes）**：  
8 dwords (00h-1Fh, 32 bytes) + 9 words (20h-31h, 18 bytes) = 50 bytes

```
Offset  Size  Field
00h     4     EDI
04h     4     ESI
08h     4     EBP
0Ch     4     Reserved (must be 0)
10h     4     EBX
14h     4     EDX
18h     4     ECX
1Ch     4     EAX
20h     2     Flags
22h     2     ES
24h     2     DS
26h     2     FS
28h     2     GS
2Ah     2     IP
2Ch     2     CS
2Eh     2     SP
30h     2     SS
```

**Call-Back 机制**：

- 进入条件：interrupts disabled
- DS:ESI = RM SS:SP（调用者栈地址）
- ES:EDI = RMCS 结构指针
- **重入安全警告**：RMCS 是**静态结构**，所有 call-back 共用同一份。若 call-back 被重入（中断嵌套），RMCS 内容被覆盖导致数据损坏
  - 最简单方案：在 call-back 全程保持中断关闭（§11.4）
  - 完整方案：使用**独立 buffer**（每 call-back 独立 RMCS）

---

### Group 0x04：Version

获取 DPMI host 的版本和能力信息。

| AX    | 功能名称    | MVP               |
| ----- | ----------- | ----------------- |
| 0400h | Get Version | ✅ 必须，永远成功 |

**返回参数**：

| 寄存器 | 内容                        |
| ------ | --------------------------- |
| AH     | DPMI 主版本号（0 for v0.9） |
| AL     | DPMI 次版本号（9 for v0.9） |
| BX     | Capabilities flags          |
| CL     | CPU type（02h/03h/04h）     |
| DH     | PIC 1 base interrupt        |
| DL     | PIC 2 base interrupt        |

**BX Flags 位定义**：

| Bit | 含义                       |
| --- | -------------------------- |
| 0   | 80386 实现（支持 32-bit）  |
| 1   | 可返回实模式（非 V86）     |
| 2   | 支持 VM（Virtual Machine） |

---

### Group 0x05：Memory Management

扩展内存的分配与释放，基于线性地址空间管理。

| AX    | 功能名称              | 输入参数                         | 输出参数                                       | MVP     |
| ----- | --------------------- | -------------------------------- | ---------------------------------------------- | ------- |
| 0500h | Get Free Memory Info  | ES:DI = 30h-byte buffer          | 填充缓冲区                                     | ✅ 必须 |
| 0501h | Allocate Memory Block | BX:CX = bytes 请求               | BX:CX = linear addr，SI:DI = handle            | ✅ 必须 |
| 0502h | Free Memory Block     | SI:DI = handle                   | —                                              | ✅ 必须 |
| 0503h | Resize Memory Block   | SI:DI = handle，BX:CX = new size | BX:CX = new addr（可能变），SI:DI = new handle | 🔶 推荐 |

**0500h 返回缓冲区结构**（按 offset 顺序）：

| Offset | 内容                      | 说明                       |
| ------ | ------------------------- | -------------------------- |
| 00h    | 最大空闲块（bytes）       | **保证有效**（offset 00h） |
| 04h    | 最大 unlocked 页数        | —                          |
| 08h    | 最大 locked 页数          | —                          |
| 0Ch    | 线性地址空间总页数        | —                          |
| 10h    | 总 unlocked 页数          | —                          |
| 14h    | 空闲物理页数              | —                          |
| 18h    | 总物理页数                | —                          |
| 1Ch    | 空闲线性地址空间（pages） | —                          |
| 20h    | 分页文件大小（pages）     | —                          |

---

### Group 0x06：Page Locking

控制线性页面的物理内存驻留状态，是中断/异常代码稳定运行的前提。

| AX    | 功能名称                   | 输入参数                                   | MVP     |
| ----- | -------------------------- | ------------------------------------------ | ------- |
| 0600h | Lock Linear Region         | BX:CX = linear addr，SI:DI = size（bytes） | ✅ 必须 |
| 0601h | Unlock Linear Region       | BX:CX = addr，SI:DI = size                 | ✅ 必须 |
| 0602h | Mark RM Region as Pageable | BX = segment，CX = offset，SI = size       | 🔶 推荐 |
| 0603h | Relock RM Region           | BX = segment，CX = offset，SI = size       | 🔶 推荐 |
| 0604h | Get Page Size              | — → BX:CX = page size（bytes）             | ✅ 必须 |

**关键规则**：

- **引用计数制**：每次 lock 增加计数，unlock 减少，归零才真正释放
- **必须锁定的区域**：中断 handler 代码段、异常 handler、IDT/GDT 相关数据
- **16-bit 实现特殊**：16-bit DPMI host 的 0600h/0601h 永远返回成功（无分页机制）

---

### Group 0x07：Demand Paging Tuning

为 host 的分页调度器提供内存使用 hint，纯 advisory，不影响正确性。

| AX    | 功能名称                      | 说明                                                   | MVP     |
| ----- | ----------------------------- | ------------------------------------------------------ | ------- |
| 0702h | Mark Page as Paging Candidate | 标记页面可被换出（advisory）                           | ⬜ 可选 |
| 0703h | Discard Page Contents         | 通知 host 丢弃页面内容（内容丢失，下次访问需重新加载） | ⬜ 可选 |

---

### Group 0x08：Physical Address Mapping

将物理地址映射到线性地址空间，用于访问 memory-mapped I/O 设备。

| AX    | 功能名称                 | 输入参数                                | 输出参数         | MVP     |
| ----- | ------------------------ | --------------------------------------- | ---------------- | ------- |
| 0800h | Physical Address Mapping | BX:CX = 物理地址，SI:DI = size（bytes） | BX:CX = 线性地址 | 🔶 推荐 |

**关键说明**：

- 用于访问 memory-mapped 硬件设备（显存、声卡等）
- 无分页时：返回线性地址 = 物理地址（直接映射）
- **禁止访问 1MB 以下物理地址**（BIOS ROM 和 conventional memory 区域）

---

### Group 0x09：Virtual Interrupt State

模拟 cli/sti 指令行为，使 DPMI 客户端能控制"虚拟"中断开关状态。

| AX    | 功能名称                          | 说明                            | MVP     |
| ----- | --------------------------------- | ------------------------------- | ------- |
| 0900h | Get and Disable Virtual IRQ State | 读取并清除虚拟 IF（相当于 cli） | ✅ 必须 |
| 0901h | Get and Enable Virtual IRQ State  | 读取并设置虚拟 IF（相当于 sti） | ✅ 必须 |
| 0902h | Get Virtual IRQ State             | 只读获取虚拟 IF，不修改         | ✅ 必须 |

**实现机制**：

- 客户端执行 `cli` / `sti` 触发 `#GP`（General Protection Fault），由 host 捕获并模拟
- **`pushf` 返回真实 flags**（IF = 1，即使虚拟 IF = 0）
- **性能警告**：每次 `#GP` 触发开销 ≥ 300 clocks，文档建议客户端改用 `0900h` / `0901h`

---

### Group 0x0A：Vendor Specific

提供 DPMI host 厂商自定义扩展 API 的访问入口。

| AX    | 功能名称             | 输入参数                      | 输出参数                 | MVP     |
| ----- | -------------------- | ----------------------------- | ------------------------ | ------- |
| 0A00h | Get Vendor API Entry | DS:SI = NUL-terminated string | ES:DI = entry point addr | ⬜ 可选 |

---

### Group 0x0B：Debug Registers

利用 x86 调试寄存器（DR0–DR7）实现硬件断点监控。

| AX    | 功能名称                   | MVP     |
| ----- | -------------------------- | ------- |
| 0B00h | Set Debug Watchpoint       | ⬜ 可选 |
| 0B01h | Clear Debug Watchpoint     | ⬜ 可选 |
| 0B02h | Get Debug Watchpoint State | ⬜ 可选 |
| 0B03h | Reset Debug Watchpoint     | ⬜ 可选 |

---

### Group 0x0C–0x0E：未定义范围

DPMI 0.9 规范未定义 Group 0x0C、0x0D、0x0E 的任何 function。

**实现要求**：所有未定义的 AX 值（0C00h–0E??h）必须返回 **Carry flag = set**，AX = `8001h`（unsupported function）。

---

## Four Stacks Model（DPMI 四栈模型）

DPMI 规范要求 host 和客户端协作管理四个独立的栈，各栈用途和约束如下：

| 栈              | 分配者 | 大小                | 锁定要求     | 说明                                                  |
| --------------- | ------ | ------------------- | ------------ | ----------------------------------------------------- |
| PM Stack        | Client | 任意（客户端决定）  | 可 unlocked  | 客户端正常保护模式执行栈                              |
| Locked PM Stack | Host   | 4KB                 | **必须锁定** | 首次硬件中断/异常时自动切换；嵌套中断不切换（栈共享） |
| RM Stack        | Host   | ≥ 200h（512 bytes） | **必须锁定** | RM↔PM 切换过渡栈                                      |
| Ring 0 Stack    | Host   | 私有（host 内部）   | Ring 0 访问  | Host 特权级栈，对客户端不可见                         |

**Locked PM Stack 风险**：

- 仅 4KB，嵌套 2–3 层中断即有溢出风险
- 需在中断/异常处理代码中实现栈 canary 或水位标记检测

---

## MVP 汇总统计

| 级别              | 数量   | 范围                       |
| ----------------- | ------ | -------------------------- |
| ✅ 必须（Must）   | ~32 个 | 核心功能，MVP 必须完整实现 |
| 🔶 推荐（Should） | ~11 个 | 增强体验，可在 2 期实现    |
| ⬜ 可选（May）    | ~8 个  | 高级特性，按需实现         |

**实现优先级建议**：

1. 先实现 Group 0x04（版本）和 Group 0x00（描述符）—— 最低层依赖
2. 再实现 Group 0x05（内存管理）和 Group 0x06（页锁定）
3. 然后实现 Group 0x02（中断）和 Group 0x03（翻译服务）
4. 最后实现 Group 0x01（DOS 内存）和 Group 0x09（虚拟中断）
5. 推荐/可选 function 按需求驱动补充

---

## 参考来源

- _DOS Protected Mode Interface Specification 0.9_（Microsoft, 1990）
- DPMI 0.9 API 参考：[https://www.delorie.com/djgpp/doc/dpmi/](https://www.delorie.com/djgpp/doc/dpmi/)
- 各扩展器实现参考（DOS/4GW、DOS/32A、CauseWay、PMODE/W）
