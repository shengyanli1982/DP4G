# L7 工具链兼容层规格

> 定义 L7 层（工具链兼容层）的模块边界、支持的调用约定、段名映射和验收标准。

---

## 1. 模块责任边界

### 做什么

- 检测客户端编译工具链（Borland / Microsoft / Open Watcom）
- 标准化符号名（去除/调整名称修饰）
- 映射段名到统一组（CODE/DATA/STACK）
- 适配不同工具链的调用约定差异
- 处理 OMF 记录格式差异
- 提供 wlink SYSTEM 配置

### 不做什么

- 不执行实际的代码翻译或二进制修改
- 不重新编译客户端
- 不修改客户端的运行时行为（仅在加载/链接阶段处理）

---

## 2. 初始化流程规格

1. 在 L6 加载客户端后被调用
2. 检测 OMF 记录的来源
3. 执行符号名标准化
4. 执行段名映射
5. 调整 fixup 记录（如有必要）

---

## 3. API 规格

### 对外 API

| 函数                           | 参数            | 返回值              | 说明         |
| ------------------------------ | --------------- | ------------------- | ------------ |
| `l7_detect_toolchain(module)`  | CLIENT_MODULE\* | TOOLCHAIN_TYPE enum | 检测工具链   |
| `l7_normalize_symbols(module)` | CLIENT_MODULE\* | 0=成功              | 标准化符号名 |
| `l7_map_segments(module)`      | CLIENT_MODULE\* | 0=成功              | 段名映射     |
| `l7_adjust_fixups(module)`     | CLIENT_MODULE\* | 0=成功              | 调整重定位   |

### 工具链检测规格

| 工具链          | 检测信号                                                  | 枚举值                   |
| --------------- | --------------------------------------------------------- | ------------------------ |
| Borland C/C++   | COMENT 记录含 Borland 签名 / 段名 `_TEXT`+`_DATA`+`CONST` | TOOLCHAIN_BORLAND        |
| Borland Pascal  | 全大写符号名 / PASCAL 调用约定                            | TOOLCHAIN_BORLAND_PASCAL |
| Microsoft C/C++ | COMENT 记录含 MS 签名 / `_` 前缀 + `@N` 后缀              | TOOLCHAIN_MICROSOFT      |
| Microsoft MASM  | 段名 `.text` / `.data`                                    | TOOLCHAIN_MASM           |
| Open Watcom     | 段名 `_TEXT` / `_DATA`（无 CONST）                        | TOOLCHAIN_WATCOM         |
| 未知            | 无法匹配以上规则                                          | TOOLCHAIN_UNKNOWN        |

### 调用约定规格

| 约定                 | 参数顺序         | 清栈方   | C 名称修饰     | C++ 名称修饰            |
| -------------------- | ---------------- | -------- | -------------- | ----------------------- |
| Borland \_\_cdecl    | 右到左           | 调用者   | 无             | `@class@method@N`       |
| Microsoft \_\_cdecl  | 右到左           | 调用者   | `_func`        | `?method@class@@YAX...` |
| \_\_stdcall          | 右到左           | 被调用者 | `_func@N`      | `@class@method@N`       |
| \_\_pascal           | 左到右           | 被调用者 | `FUNC`（大写） | 不常见                  |
| Borland Pascal       | 左到右           | 被调用者 | 全大写 `FUNC`  | 不适用（Pascal 无 C++）|
| Borland \_\_fastcall | 左到右（寄存器） | 被调用者 | `@func`        | `@class@method`         |

### 名称修饰解析规格

```
Borland C++:
  原始: @TMyClass@DoSomething@qi
  解析: class=TMyClass, method=DoSomething, params=qi
  清理: MyClass::DoSomething

Microsoft C++:
  原始: ?DoSomething@TMyClass@@QAEXH@Z
  解析: class=TMyClass, method=DoSomething, ...
  清理: TMyClass::DoSomething (简化)

Borland C:
  原始: my_function
  清理: my_function (无修饰)

Microsoft C:
  原始: _my_function
  清理: my_function (去前缀)

stdcall:
  原始: _my_stdcall@12
  清理: my_stdcall, param_size=12
```

### 段名映射完整规格

| 源段名       | 目标组 | 属性                | 来源工具链            |
| ------------ | ------ | ------------------- | --------------------- |
| `_TEXT`      | CODE   | EXEC, READ, 32-bit  | Borland / Watcom      |
| `_DATA`      | DATA   | READ, WRITE, 32-bit | Borland / Watcom      |
| `CONST`      | DATA   | READ, 32-bit        | Borland               |
| `_BSS`       | DATA   | READ, WRITE, 32-bit | Borland               |
| `STACK`      | STACK  | READ, WRITE, 32-bit | Borland               |
| `.text`      | CODE   | EXEC, READ, 32-bit  | Microsoft / GCC       |
| `.data`      | DATA   | READ, WRITE, 32-bit | Microsoft             |
| `.rdata`     | DATA   | READ, 32-bit        | Microsoft             |
| `.bss`       | DATA   | READ, WRITE, 32-bit | Microsoft             |
| `_TEXT` (MS) | CODE   | EXEC, READ, 32-bit  | Microsoft（不同段组） |

**约束**：

- 段名匹配是大小写敏感的
- 未识别的段名保持原名，不归入任何组
- 段属性从 OMF SEGDEF 记录继承

---

## 4. OMF 差异处理规格

### COMENT 记录解析

| 编译器    | COMENT 类       | 检测方式                |
| --------- | --------------- | ----------------------- |
| Borland   | 0（编译器生成） | 包含 "Borland" 字符串   |
| Microsoft | 0               | 包含 "Microsoft" 字符串 |
| Watcom    | 0               | 包含 "Watcom" 字符串    |

### FIXUPP 差异

| 差异点              | Borland  | Microsoft |
| ------------------- | -------- | --------- |
| THREAD frame method | 0-5      | 0-5       |
| FIXUP target method | 0-5      | 0-5       |
| Inter-segment fixup | 标准 OMF | 标准 OMF  |
| Grouponly fixup     | 支持     | 支持      |

**策略**：FIXUPP 100% 遵循 Intel OMF 3.0 标准，无格式级差异。L7 仅处理名称层面的差异。

---

## 5. 错误处理规格

| 错误             | 触发条件                       | 行为                                 |
| ---------------- | ------------------------------ | ------------------------------------ |
| 无法识别工具链   | 所有检测信号均不匹配           | 设为 TOOLCHAIN_UNKNOWN，使用默认处理 |
| 名称修饰解析失败 | 格式异常                       | 保留原始名称                         |
| 段名映射冲突     | 同名段不同属性的情况（极罕见） | 保留原始段属性                       |

---

## 6. 验收标准

### Given/When/Then 列表

| #   | Given                          | When                 | Then                            |
| --- | ------------------------------ | -------------------- | ------------------------------- |
| 1   | Borland C 编译的 hello.exe     | l6_load_client + l7  | 正确加载，调用约定识别为 cdecl  |
| 2   | Microsoft C 编译的 hello.exe   | l6_load_client + l7  | 正确加载，`_` 前缀去除          |
| 3   | Borland C++ 编译（含 @class@） | l7_normalize_symbols | 类名和方法名正确解析            |
| 4   | \_\_stdcall 函数 (`_func@8`)   | l7_normalize_symbols | 名称清理为 `func`，param_size=8 |
| 5   | Borland 段 `_TEXT`, `_DATA`    | l7_map_segments      | 映射到 CODE 和 DATA 组          |
| 6   | Microsoft 段 `.text`, `.data`  | l7_map_segments      | 映射到 CODE 和 DATA 组          |
| 7   | 未识别段名 `CUSTOM`            | l7_map_segments      | 保持原名，不归入任何组          |
| 8   | Borland OMF (含 CONST 段)      | l7_detect_toolchain  | 返回 TOOLCHAIN_BORLAND          |
| 9   | Microsoft OMF (含 .text 段)    | l7_detect_toolchain  | 返回 TOOLCHAIN_MICROSOFT        |
| 10  | 两种工具链客户端都能执行       | 端到端测试           | 输出正确结果                    |
