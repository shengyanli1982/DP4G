# C++98 约束清单

> **适用范围**: DP4G 项目中所有使用 wpp/wpp386 编译的 .cpp 文件（L3 内存管理器、L6 客户端加载器）。
>
> DP4G 项目在 L3 内存管理器、L6 客户端加载器中使用 C++98（Open Watcom wpp386）。本文档定义允许/禁止的语言特性及替代方案。

---

## 1. 允许使用的特性

| 特性                                              | 使用条件                                            | 示例                                   |
| ------------------------------------------------- | --------------------------------------------------- | -------------------------------------- |
| `class`                                           | 封装 + RAII 资源管理                                | 内存管理器、描述符表封装               |
| 引用 `T&`                                         | 函数参数避免复制，不用于存储                        | `void init(MemoryConfig& cfg)`         |
| `new`/`delete`                                    | 必须配对使用；优先用 RAII 包装                      | 仅在有明确析构保障时使用裸 `new`       |
| 模板                                              | 限工具类（如定长数组 `Array<T,N>`），禁止模板元编程 | `template<class T, int N> class Array` |
| `namespace`                                       | 模块隔离，避免全局命名冲突                          | `namespace dp4g { ... }`               |
| `static_cast` / `const_cast` / `reinterpret_cast` | 明确意图的类型转换；禁止 C 风格强制转换 `(int*)ptr` | `static_cast<u32>(addr)`               |
| `extern "C"`                                      | 所有与 ASM/C 的接口函数                             | 见下方详细规则                         |
| `inline`                                          | 性能关键的小函数（≤5 行）                           | `inline u32 page_align(u32 addr)`      |
| 函数重载                                          | 限定 2–3 个重载，禁止过度重载                       | `init()` / `init(Config&)`             |

### extern "C" 强制规则

所有与 ASM 或 C 代码交互的函数**必须**使用 `extern "C"` 禁用 C++ 名称修饰：

```cpp
#ifdef __cplusplus
extern "C" {
#endif

void* dp4g_malloc(unsigned long size);
void  dp4g_free(void* ptr);
int   dpmi_dispatch(unsigned short func, void* params);

#ifdef __cplusplus
}
#endif
```

---

## 2. 禁止使用的特性

| 禁止特性                               | 原因                               | 替代方案                             |
| -------------------------------------- | ---------------------------------- | ------------------------------------ |
| `auto`（C++11 类型推断）               | C++98 中 `auto` 仅为存储类说明符   | 显式声明类型                         |
| `nullptr`                              | C++11 特性                         | 使用 `0` 或 `(void*)0`               |
| 右值引用 / 移动语义 (`&&`)             | C++11 特性                         | 依赖返回值优化（RVO）                |
| Lambda 表达式                          | C++11 特性                         | 函数对象（functor）或函数指针        |
| `constexpr`                            | C++11 特性                         | `const` + 编译时常量表达式           |
| 范围 for (`for (auto& x : vec)`)       | C++11 特性                         | 传统 `for` 循环 + 索引/迭代器        |
| 统一初始化列表 `{...}`                 | C++11 特性                         | `()` 或 `=` 初始化                   |
| `shared_ptr` / `unique_ptr` 等智能指针 | C++11 特性                         | 自定义 RAII 包装类                   |
| `static_assert`                        | C++11 特性                         | 编译时 `sizeof` 检查技巧（见下方）   |
| 异常 (`throw`/`catch`/`try`)           | 系统代码中风险过高：堆栈展开不可控 | 返回错误码 + `DP4G_ASSERT`           |
| `virtual` 多继承（MI）                 | 复杂度过高，菱形继承问题           | 组合替代继承                         |
| RTTI (`dynamic_cast`, `typeid`)        | 运行时开销 + 系统代码不必要        | 手动类型标记                         |
| 标准库容器 (`std::vector` 等)          | OW 1.9 标准库不完整                | 自定义定长数组或链表                 |
| `std::string`                          | 同上                               | C 字符串（`char[]` / `const char*`） |

### 编译时 sizeof 检查（替代 static_assert）

```cpp
/* 编译时断言: PAGE_SIZE 必须为 4096 */
typedef char _check_page_size[(PAGE_SIZE == 4096) ? 1 : -1];
```

---

## 3. C++ vs C 选择指南

### 优先使用 C 的场景

| 场景                                | 原因                                  |
| ----------------------------------- | ------------------------------------- |
| 底层驱动代码（GDT/IDT/Paging 操作） | 直接对应硬件操作，无需抽象            |
| 实模式 ↔ 保护模式切换               | ASM 接口密集，`extern "C"` 开销无意义 |
| 中断处理函数 (ISR)                  | 必须满足特定调用协议                  |
| DPMI 分发器入口                     | 纯过程式逻辑                          |
| 数据格式转换与序列化                | 位运算为主                            |

### 可以使用 C++ 的场景

| 场景                  | 理由                                    |
| --------------------- | --------------------------------------- |
| 内存管理器            | OO 封装分配策略（First-fit / Best-fit） |
| 客户端加载器          | 策略模式支持不同 DPMI 客户端格式        |
| 定长数组/缓冲区工具类 | 类型安全的模板封装                      |

### 通用原则

- **默认用 C**，仅在 OO 封装能显著降低复杂度时引入 C++
- 所有 C++ 文件的 `extern "C"` 接口必须覆盖所有对外暴露的函数
- C++ 源文件放在 `src/cpp/` 目录下
- C++ 编译选项**必须**包含 `-xs`（关闭异常）

---

## 4. RAII 模式示例

由于无法使用智能指针，项目中采用自定义 RAII 包装：

```cpp
class ScopedDescriptor {
public:
    ScopedDescriptor(u16 sel) : m_sel(sel) {}

    ~ScopedDescriptor() {
        if (m_sel != 0) {
            free_descriptor(m_sel);
        }
    }

    u16 get() const { return m_sel; }

private:
    u16 m_sel;

    /* 禁止拷贝 */
    ScopedDescriptor(const ScopedDescriptor&);
    ScopedDescriptor& operator=(const ScopedDescriptor&);
};
```

---

## 5. OW 1.9 C++ 编译器注意事项

- 使用 `wpp386` 编译 C++ 源文件
- **必须**传递 `-xs` 关闭异常支持
- 建议传递 `-za` 启用严格 ANSI 合规检查
- 模板实例化需显式声明，不支持隐式实例化链
- 命名空间在 OW 1.9 中为实验性支持，使用时需验证链接结果
- 不支持 `bool` 类型为内置类型（使用 `typedef int bool_t` 替代）

---

## 6. 违反 C++98 约束的后果

违反本文档中任何约束条目将导致：

- **编译期错误**: Open Watcom 1.9 不识别 C++11 及以上语法（如 `auto`、`nullptr`、lambda、范围 for 等），编译器将直接报错。
- **链接期名称修饰错误**: 未正确使用 `extern "C"` 或缺少 C++98 合规的名称修饰，将导致跨模块链接失败（符号未定义或名称不匹配）。
- **运行时未定义行为**: 使用 OW 1.9 不完全支持的 C++98 特性（如未经验证的模板隐式实例化、缺少 `-xs` 时的异常处理）可能导致栈展开异常或内存损坏。
