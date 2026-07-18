# L5 DOS 调用桥接规格

> 定义 L5 层（DOS 调用桥接）的模块边界、API 规格、约束和验收标准。

---

## 1. 模块责任边界

### 做什么

- 拦截 PM 客户端的 INT 21h 调用
- 按子功能分组路由（文件、内存、进程、设备）
- PM 选择子地址到 RM 段:偏移的翻译
- Transfer Buffer 管理（PM↔RM 数据中转）
- 分块传输大数据量
- Per-client DTA 管理
- DOS IN DOS 检测（InDOS flag 检查）

### 不做什么

- 不进行 RM↔PM 切换（由 L1 负责）
- 不进行中断反射（由 L4 负责）
- 不管理 GDT/LDT（由 L3 负责）
- 不加载客户端（由 L6 负责）

---

## 2. 初始化流程规格

1. 分配 Transfer Buffer（4KB，RM 常规内存中，< 1MB）
2. 初始化 per-client DTA 结构
3. 获取 InDOS flag 地址（INT 21h AH=34h）
4. 安装 INT 21h PM handler 到 IDT
5. 设置 DOS function 路由表

---

## 3. API 规格

### 对外 API

| 函数                              | 参数                | 返回值                 | 说明           |
| --------------------------------- | ------------------- | ---------------------- | -------------- |
| `l5_handle_int21h(ctx)`           | DPMI_CONTEXT\*      | 更新 ctx               | INT 21h 总入口 |
| `l5_translate_selector(sel, off)` | sel: u16, off: u32  | TRANSLATED_ADDR 或错误 | 地址翻译       |
| `l5_init_transfer_buffer()`       | —                   | —                      | 初始化         |
| `l5_set_dta(client_id, sel, off)` | client_id, sel, off | 0=成功                 | 设置 DTA       |

### 子功能路由表

| 范围        | 分类                | 处理方式                      |
| ----------- | ------------------- | ----------------------------- |
| 01h-0Ch     | 字符 I/O            | 直接反射到 RM（无段翻译需求） |
| 0Dh-0Fh     | 磁盘操作            | 直接反射                      |
| 1Ah         | Set DTA             | L5 处理（翻译 DTA 地址）      |
| 25h         | Set Int Vector      | 通过 L4 设置 RM IVT           |
| 30h         | Get DOS Version     | 直接反射                      |
| 33h         | Break Check         | 直接反射                      |
| 34h         | Get InDOS Flag      | 翻译返回地址                  |
| 35h         | Get Int Vector      | 通过 L4 获取 RM IVT           |
| 36h         | Get Disk Free Space | 直接反射                      |
| 3Ch-57h     | 文件操作            | 翻译文件名/缓冲区地址         |
| 48h-4Ah     | DOS 内存管理        | 通过 L3 的 DOS 内存 API       |
| 4Bh         | Exec                | 翻译命令行+参数块地址         |
| 4Ch         | Terminate           | 通过 L6 清理 + 返回 DOS       |
| 4Dh         | Get Return Code     | 直接反射                      |
| 4400h-4415h | IOCTL               | 按子功能分类处理              |
| 其他        | Default             | 直接反射到 RM（不翻译参数）    |

### 地址翻译规格

**翻译规则**：

```
输入: PM selector:offset（线性地址 = base + offset）
输出: RM segment:offset（segment = linear >> 4, offset = linear & 0xF）

约束:
  1. 线性地址 < 1MB → 直接翻译
  2. 线性地址 ≥ 1MB → 使用 Transfer Buffer 中转
  3. selector 必须有效（非 null，在 GDT/LDT 范围内）
```

**Transfer Buffer 中转流程**：

```
PM→RM（如文件写入）:
  1. memcpy(Transfer Buffer, PM_linear_addr, size)
  2. 设 DS:DX = Transfer Buffer 的 RM 段:偏移
  3. 反射 INT 21h 到 RM

RM→PM（如文件读取）:
  1. 设 DS:DX = Transfer Buffer 的 RM 段:偏移
  2. 反射 INT 21h 到 RM
  3. memcpy(PM_linear_addr, Transfer Buffer, actual_bytes_read)
```

**分块传输规格**：

```
当 size > TRANSFER_BUF_SIZE (4KB):
  chunk_size = min(size, TRANSFER_BUF_SIZE)
  while remaining > 0:
    拷贝 chunk 到 Transfer Buffer
    设 CX = chunk_size
    反射到 RM
    检查返回（CF=1 则中断）
    更新偏移和剩余量
```

### 返回值规格

| 场景                      | CF           | AX             | 其他                 |
| ------------------------- | ------------ | -------------- | -------------------- |
| RM DOS 成功执行           | 继承 RM 返回 | 继承 RM 返回   | 翻译地址写回 PM 空间 |
| RM DOS 失败               | 1 (继承)     | DOS error code | —                    |
| 翻译失败（无效 selector） | 1            | 8022h          | —                    |
| Transfer Buffer 中转成功  | 0            | 正常           | 数据已拷贝回 PM 空间 |

---

## 4. Transfer Buffer 规格

| 属性 | 值                   | 说明                     |
| ---- | -------------------- | ------------------------ |
| 大小 | 4096 bytes (4KB)     | 编译期可配置             |
| 位置 | RM 常规内存（< 1MB） | 通过 INT 21h AH=48h 分配 |
| 对齐 | 无特殊要求           | —                        |
| 使用模式 | 顺序调用         | 非线程安全（DOS 非重入） |

---

## 5. 错误处理规格

| 错误码                            | 触发条件                               | 说明               |
| --------------------------------- | -------------------------------------- | ------------------ |
| DPMI_ERR_INVALID_SELECTOR (8022h) | selector 无效                          | 空/越界/已释放     |
| DPMI_ERR_LINEAR_UNAVAIL (8012h)   | 地址 ≥ 1MB 且 Transfer Buffer 分配失败 | 初始化时分配应保证 |
| — (RM error)                      | DOS 本身返回错误                       | 直接透传给客户端   |

**InDOS 检测**：

- 在反射 INT 21h 前检查 InDOS flag
- InDOS > 0 且子功能不是 00h-0Ch（安全子功能）→ 拒绝（返回 CF=1 + DPMI_ERR_RESOURCE_UNAVAIL）
- TSR（Terminate and Stay Resident）场景需特殊处理

---

## 6. 验收标准

### Given/When/Then 列表

| #   | Given                        | When                      | Then                         |
| --- | ---------------------------- | ------------------------- | ---------------------------- |
| 1   | PM 客户端执行 INT 21h AH=09h | —                         | 文本正确输出到控制台         |
| 2   | PM 客户端 INT 21h AH=3Ch     | 创建文件                  | 文件创建成功，AX=文件句柄    |
| 3   | PM 客户端 INT 21h AH=3Fh     | 读取文件                  | 数据正确写入 PM 缓冲区       |
| 4   | PM 客户端 INT 21h AH=40h     | 写入文件，数据在 1MB+     | Transfer Buffer 中转成功     |
| 5   | 写入数据量 > 4KB             | —                         | 分块传输，文件内容完整       |
| 6   | PM 线性地址 < 1MB            | 地址翻译                  | 直接翻译为 RM segment:offset |
| 7   | PM 线性地址 ≥ 1MB            | 地址翻译                  | 使用 Transfer Buffer 中转    |
| 8   | 客户端 INT 21h AH=4Ch        | 退出                      | 清理资源，返回 DOS 命令行    |
| 9   | DTA 设置（INT 21h AH=1Ah）   | 后续 FindFile             | DTA 数据在 RM 可访问位置     |
| 10  | InDOS > 0                    | 客户端调用非安全 DOS 功能 | 拒绝（CF=1 + DPMI_ERR_RESOURCE_UNAVAIL） |
