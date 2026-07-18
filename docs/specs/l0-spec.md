# L0 实模式 Stub 规格

> 定义 L0 层（实模式 Stub）的模块边界、初始化流程、API 规格、性能约束、错误处理和验收标准。

---

## 1. 模块责任边界

### 做什么

- 作为 DPMI 服务器的 MZ 可执行入口点
- 检测 CPU 类型（必须 80386 或更高）
- 检测已有 DPMI host（透传或拒绝双重 host）
- 初始化 GDT（最小固定描述符集）
- 初始化 IDT（256 entries，默认 auto-reflect handler）
- 启用 A20 地址线（3 种方案，最多重试 3 次）
- 分配 host 私有数据区
- 将控制权移交给 L1

### 不做什么

- 不执行 RM↔PM 切换（由 L1 负责）
- 不处理 DPMI 服务请求（由 L2+ 负责）
- 不管理 LDT/页表（由 L3 负责）
- 不处理中断/异常（由 L4 负责）

---

## 2. 初始化流程规格

### 步骤序列

```
步骤 1: 栈设置        → SS:SP 设为独立 16-bit 栈段
步骤 2: 数据段设置    → DS = 数据段
步骤 3: Banner 打印   → INT 21h AH=09h 显示版本信息
步骤 4: CPU 检测      → 验证 ≥ 80386
步骤 5: DPMI 检测     → INT 2Fh AX=1687h 检测已有 host
步骤 6: XMS 检测      → INT 2Fh AX=4300h 检测 XMS 驱动
步骤 7: GDT 初始化    → 填充 8 个固定描述符 + 预留区
步骤 8: IDT 初始化    → 256 entries，全部指向 auto_reflect_handler
步骤 9: A20 启用      → 依次尝试 3 种方案
步骤 10: 数据分配     → INT 21h AH=48h 分配 host 数据区
步骤 11: 移交 L1      → lgdt → lidt → jmp l1_enter_protected_mode
```

### 状态码

| 步骤      | 成功               | 失败                                 |
| --------- | ------------------ | ------------------------------------ |
| CPU 检测  | 继续               | exit(1) + "386 required"             |
| DPMI 检测 | 继续（或降级透传） | exit(3) + "DPMI host present"        |
| XMS 检测  | 记录可用状态       | 继续（非致命警告）                   |
| A20 启用  | 继续               | exit(2) + "A20 failed"               |
| 数据分配  | 继续               | exit(4) + "Memory allocation failed" |
| 移交 L1   | 控制权转移         | 不应失败（若失败为 L1 bug）          |

---

## 3. API 规格

### 导出的全局符号

| 符号                   | 类型       | 说明                 |
| ---------------------- | ---------- | -------------------- |
| `_start`               | FAR PROC   | MZ 入口点            |
| `gdt_table`            | DATA ARRAY | GDT 描述符数组       |
| `gdt_ptr`              | GDT_PTR    | GDT 指针（lgdt 用）  |
| `idt_table`            | DATA ARRAY | IDT 中断门数组       |
| `idt_ptr`              | IDT_PTR    | IDT 指针（lidt 用）  |
| `host_data_seg`        | WORD       | Host 私有数据段地址  |
| `host_data_paras`      | WORD       | Host 私有数据段落数  |
| `auto_reflect_handler` | PROC       | 默认中断反射 handler |

### GDT 规格

**固定描述符：8 个**

| Index | Selector | 名称         | DPL | 类型     | Base | Limit   | Flags |
| ----- | -------- | ------------ | --- | -------- | ---- | ------- | ----- |
| 0     | 0000h    | Null         | —   | —        | —    | —       | —     |
| 1     | 0008h    | Host CS 16   | 0   | Code,R,E | 动态 | FFFFh   | —     |
| 2     | 0010h    | Host DS 16   | 0   | Data,RW  | 动态 | FFFFh   | —     |
| 3     | 0018h    | Host SS 16   | 0   | Data,RW  | 动态 | FFFFh   | —     |
| 4     | 0020h    | Ring0 SS 32  | 0   | Data,RW  | 0    | 0FFFFFh,G | D=1 |
| 5     | 0028h    | Client CS 16 | 3   | Code,R,E | 动态 | 动态    | —     |
| 6     | 0030h    | Client DS 32 | 3   | Data,RW  | 0    | FFFFh,G | D=1   |
| 7     | 0038h    | Client SS 32 | 3   | Data,RW  | 动态 | 动态    | D=1   |

**约束**：

- Null 描述符必须全零
- Host 描述符 DPL=0
- Client 描述符 DPL=3
- 32-bit flat model 描述符：base=0, limit=4GB-1, G=1, D=1
- GDT 总容量 = 256 entries（含动态分配区域）

### IDT 规格

**总 entries：256**

| 字段     | 值                       | 说明                 |
| -------- | ------------------------ | -------------------- |
| Type     | 0Eh (386 Interrupt Gate) | 默认类型             |
| DPL      | 0                        | Ring 0               |
| Selector | Host CS (0008h)          | 指向 host 代码段     |
| Offset   | auto_reflect_handler     | 默认指向反射 handler |

**特殊 entries**（L2 初始化时修改）：

- Entry 0x31: INT 31h Trap Gate（DPL=3, Type=0Fh）

**auto_reflect_handler 行为**：

- 确定中断号
- 切换到 RM
- 执行 RM IVT 中的 handler
- 切回 PM
- IRET 返回

### A20 规格

| 方案                     | 优先级 | 检测方式     | 超时  |
| ------------------------ | ------ | ------------ | ----- |
| 1. BIOS INT 15h AX=2401h | 最高   | INT 15h CF   | 立即  |
| 2. Fast A20 Port 92h     | 第二   | 端口读写     | 100ms |
| 3. 8042 键盘控制器       | 第三   | 端口读写序列 | 500ms |

**重试策略**：每种方案最多尝试 3 次。全部失败 → exit(2)。

**验证方法**：

- 写入 0xFF 到地址 0000:FFEF (RM)
- 写入 0x00 到地址 FFFF:0000 (RM, 需 A20 启用)
- 读回 0000:FFEF，若不等于 0xFF 则 A20 已启用

---

## 4. 性能约束

| 指标       | 目标值  | 说明                     |
| ---------- | ------- | ------------------------ |
| 初始化时间 | < 100ms | 从 MZ 入口到移交 L1      |
| GDT 初始化 | < 1ms   | 循环填充                 |
| IDT 初始化 | < 5ms   | 256 iterations           |
| A20 启用   | < 50ms  | 含验证（不含 8042 延迟） |

---

## 5. 错误处理规格

| 错误码  | 条件                           | 行为                                                          |
| ------- | ------------------------------ | ------------------------------------------------------------- |
| exit(1) | CPU < 80386                    | 打印 "DP4G: 386 or later CPU required\r\n" → INT 21h AH=4Ch   |
| exit(2) | A20 启用失败（3 种方案均失败） | 打印 "DP4G: A20 gate enable failed\r\n" → INT 21h AH=4Ch      |
| exit(3) | 已有 DPMI host 且拒绝降级      | 打印 "DP4G: DPMI host already present\r\n" → INT 21h AH=4Ch   |
| exit(4) | Host 数据区分配失败            | 打印 "DP4G: Host data allocation failed\r\n" → INT 21h AH=4Ch |

**所有错误处理的通用约束**：

- 打印可读的 ASCII 错误消息（INT 21h AH=09h）
- 错误码通过 INT 21h AH=4Ch 的 AL 参数返回
- 不尝试恢复（实模式下无法回退硬件状态）

---

## 6. 验收标准

### Given/When/Then 列表

| #   | Given                 | When               | Then                                    |
| --- | --------------------- | ------------------ | --------------------------------------- |
| 1   | CPU 为 80386+         | 运行 dp4g.exe      | 初始化成功，控制权移交 L1               |
| 2   | CPU 为 80286          | 运行 dp4g.exe      | 打印 "386 required"，exit code = 1      |
| 3   | 已在 Windows DPMI 下  | 运行 dp4g.exe      | 打印 "DPMI host present"，exit code = 3 |
| 4   | A20 硬件正常          | L0 初始化 A20      | 成功启用，验证通过                      |
| 5   | BIOS INT 15h A20 失败 | 自动降级           | 尝试 Fast A20 → 8042                    |
| 6   | 所有 A20 方案失败     | —                  | exit code = 2                           |
| 7   | GDT 初始化完成        | sgdt 读回          | 8 个有效描述符 + 248 预留               |
| 8   | IDT 初始化完成        | sidt 读回          | 256 entries, limit = 2047               |
| 9   | Host 数据区分配成功   | 访问 host_data_seg | 可正常读写                              |
