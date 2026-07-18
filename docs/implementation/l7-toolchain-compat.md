# L7 工具链兼容层实施指南

> 本指南说明 DP4G 的 L7 层（工具链兼容层）实现要点。L7 确保由不同工具链（Borland、Microsoft）编译的 DPMI 客户端能够透明地在 DP4G 上运行。

---

## 1. 实现目标

- 兼容 Borland C++/Pascal（TASM/TCP/TLink）编译的客户端
- 兼容 Microsoft C++/MASM（ML/Link32）编译的客户端
- 处理不同工具链的调用约定差异（`__cdecl`/`__stdcall`/`__pascal`）
- 处理段名映射差异（Borland `_TEXT` vs Microsoft `_TEXT`）
- 处理 OMF 记录格式差异
- 提供统一的 wlink SYSTEM 配置

---

## 2. 关键步骤

### 步骤 1：调用约定差异处理

**Borland \_\_cdecl**：

```
调用者: 参数从右到左压栈
被调用者: 不清栈
名称修饰: C 函数无修饰, C++ 函数加 @ 前缀
示例:
    push arg2      ; 右到左
    push arg1
    call _func     ; C: 无前缀
    add esp, 8     ; 调用者清栈

    push arg1
    push arg2
    call @func@8   ; C++: @前缀@参数大小
    add esp, 8
```

**Microsoft \_\_cdecl**：

```
调用者: 参数从右到左压栈（同 Borland）
被调用者: 不清栈
名称修饰: C 函数加 _ 前缀, C++ 复杂修饰
示例:
    push arg2
    push arg1
    call _func     ; C: _ 前缀
    add esp, 8     ; 调用者清栈
```

**\_\_stdcall（Borland 和 Microsoft 一致）**：

```
调用者: 参数从右到左压栈
被调用者: 清栈（ret N）
名称修饰: _ 前缀（C）, @函数名@参数大小（Borland C++）
示例:
    push arg2
    push arg1
    call _func@8   ; Microsoft: _前缀@大小
    ; 无需 add esp（被调用者已清栈）
```

**\_\_pascal（Borland 特有）**：

```
调用者: 参数从左到右压栈
被调用者: 清栈
名称修饰: 大写函数名
示例:
    push arg1      ; 左到右
    push arg2
    call FUNC      ; 大写
    ; 无需 add esp（被调用者已清栈）
```

```c
/* 调用约定检测与适配 */
typedef enum {
    CC_CDECL_BORLAND,    /* Borland cdecl */
    CC_CDECL_MICROSOFT,  /* Microsoft cdecl */
    CC_STDCALL,          /* stdcall (both) */
    CC_PASCAL,           /* Borland pascal */
    CC_UNKNOWN
} CALLING_CONVENTION;

/*
 * 根据 OMF 记录中的段名和符号名推断调用约定
 */
CALLING_CONVENTION l7_detect_calling_convention(
    const char *symbol_name,
    const char *segment_name)
{
    /* Borland C++: @ 前缀 */
    if (symbol_name[0] == '@')
        return CC_CDECL_BORLAND;

    /* Borland Pascal: 全大写 + PASCAL 段 */
    if (is_all_upper(symbol_name))
        return CC_PASCAL;

    /* Microsoft: _ 前缀 + @ 后缀 = stdcall */
    if (symbol_name[0] == '_') {
        const char *at = strchr(symbol_name + 1, '@');
        if (at != NULL)
            return CC_STDCALL;
        return CC_CDECL_MICROSOFT;
    }

    /* Borland C: 无前缀 = cdecl */
    return CC_CDECL_BORLAND;
}
```

### 步骤 2：段名映射

```
Borland 工具链:
  _TEXT   → CODE 组
  _DATA   → DATA 组
  CONST   → DATA 组
  _BSS    → DATA 组
  STACK   → STACK 组 (DGROUP)

Microsoft 工具链:
  _TEXT   → _TEXT 段（可能不是 CODE 组）
  _DATA   → _DATA 段
  CONST   → CONST 段
  _BSS    → _BSS 段
  STACK   → STACK 段

Open Watcom (DP4G 自身):
  _TEXT   → CODE 段
  _DATA   → DATA 段
```

```c
/* 段名标准化映射表 */
typedef struct {
    const char *source_name;   /* 原始段名 */
    const char *target_group;  /* 映射到的组 */
    u32 flags;                 /* 属性标志 */
} SEGMENT_MAPPING;

static SEGMENT_MAPPING g_segment_map[] = {
    /* Borland */
    { "_TEXT",  "CODE",  SEG_EXECUTABLE | SEG_32BIT },
    { "_DATA",  "DATA",  SEG_WRITABLE | SEG_32BIT },
    { "CONST",  "DATA",  SEG_READABLE | SEG_32BIT },
    { "_BSS",   "DATA",  SEG_WRITABLE | SEG_32BIT },
    { "STACK",  "STACK", SEG_WRITABLE | SEG_32BIT },
    /* Microsoft */
    { ".text",  "CODE",  SEG_EXECUTABLE | SEG_32BIT },
    { ".data",  "DATA",  SEG_WRITABLE | SEG_32BIT },
    { ".rdata", "DATA",  SEG_READABLE | SEG_32BIT },
    { ".bss",   "DATA",  SEG_WRITABLE | SEG_32BIT },
    { NULL, NULL, 0 }
};

/*
 * 将客户端段名映射到统一组
 */
const char *l7_map_segment_group(const char *seg_name)
{
    int i;
    for (i = 0; g_segment_map[i].source_name != NULL; i++) {
        if (strcmp(seg_name, g_segment_map[i].source_name) == 0)
            return g_segment_map[i].target_group;
    }
    /* 未知段名→保持原名 */
    return NULL;
}
```

### 步骤 3：符号名解析

```c
/*
 * 符号名标准化：不同工具链的符号名转换为统一格式
 */
typedef struct {
    char clean_name[256];        /* 清洁后的符号名 */
    CALLING_CONVENTION cc;       /* 检测到的调用约定 */
    u16 param_size;              /* 参数总大小（字节） */
} PARSED_SYMBOL;

int l7_parse_symbol(const char *raw_name, PARSED_SYMBOL *result)
{
    const char *p = raw_name;

    /* Borland C++: @ClassName@methodName@N */
    if (*p == '@') {
        p++;
        /* 提取类名和方法名 */
        result->cc = CC_CDECL_BORLAND;
        /* ... 解析 */
        return 0;
    }

    /* Microsoft: _funcName or _funcName@N */
    if (*p == '_') {
        p++;
        strncpy(result->clean_name, p, 255);
        result->clean_name[255] = '\0';

        /* 检查 @N 后缀（stdcall） */
        char *at = strchr(result->clean_name, '@');
        if (at != NULL) {
            *at = '\0';
            result->param_size = (u16)atoi(at + 1);
            result->cc = CC_STDCALL;
        } else {
            result->cc = CC_CDECL_MICROSOFT;
        }
        return 0;
    }

    /* Borland C: 无前缀 */
    strncpy(result->clean_name, raw_name, 255);
    result->clean_name[255] = '\0';
    result->cc = CC_CDECL_BORLAND;
    return 0;
}
```

### 步骤 4：wlink SYSTEM 配置

```
# wlink SYSTEM dos4g 配置（客户端使用 DOS/4GW 兼容模式）
# 确保 DP4G 可作为 DOS/4GW 的替代品

# 系统文件 (dp4g_system.lnk):
system dp4g
  option stub=dp4g_stub.exe
  option quiet
  option map=dp4g.map
  file *.obj
  library dp4g_runtime.lib
```

### 步骤 5：OMF 格式差异处理

```c
/*
 * Borland OMF vs Microsoft OMF 差异
 *
 * 主要差异点：
 * 1. COMENT 记录格式不同（编译器识别信息）
 * 2. LNAMES 记录中的名称编码可能不同
 * 3. FIXUPP 记录中的某些方法取值范围
 * 4. THEADR 记录中的文件名格式
 */

/* 检测 OMF 来源 */
int l7_detect_omf_origin(CLIENT_MODULE *module)
{
    /* 检查 COMENT 记录中的编译器签名 */
    if (module->has_borland_coment)
        return ORIGIN_BORLAND;
    if (module->has_microsoft_coment)
        return ORIGIN_MICROSOFT;

    /* 通过段名推断 */
    if (l7_has_segment(module, "CONST"))
        return ORIGIN_BORLAND;  /* CONST 段是 Borland 特有 */
    if (l7_has_segment(module, ".text"))
        return ORIGIN_MICROSOFT; /* .text 前缀是 MS 风格 */

    return ORIGIN_UNKNOWN;
}
```

---

## 3. 数据结构

| 数据结构          | 用途                        | 详见     |
| ----------------- | --------------------------- | -------- |
| `PARSED_SYMBOL`   | 解析后的符号信息            | 本层内部 |
| `SEGMENT_MAPPING` | 段名映射表                  | 本层内部 |
| `CLIENT_MODULE`   | 客户端模块信息（继承自 L6） | L6 定义  |

---

## 4. 接口约定

### L7 对外 API

| 函数                           | 说明                   |
| ------------------------------ | ---------------------- |
| `l7_detect_toolchain(module)`  | 检测客户端的工具链类型 |
| `l7_normalize_symbols(module)` | 标准化符号名           |
| `l7_map_segments(module)`      | 映射段名到统一组       |
| `l7_adjust_fixups(module)`     | 按工具链类型调整重定位 |

### L6 → L7（加载器调用兼容层）

L6 加载客户端后，调用 L7 进行工具链兼容性处理。

---

## 5. 验收标准

- [ ] Borland 编译的 hello.exe 能被 DP4G 加载并正确执行
- [ ] Microsoft 编译的 hello.exe 能被 DP4G 加载并正确执行
- [ ] `__cdecl` 函数的参数传递和清栈正确
- [ ] `__stdcall` 函数的被调用者清栈正确
- [ **\_\_pascal**（Borland Pascal）函数的左到右压栈正确
- [ ] 段名映射正确：Borland `_TEXT`→CODE, `_DATA`→DATA
- [ ] OMF 记录差异正确处理（COMENT、LNAMES 等）
- [ ] wlink SYSTEM dp4g 配置工作正常

---

## 6. 已知陷阱

1. **Borland C++ 名称修饰**：类方法的名称包含完整的 `@Class@Method@` 前缀，需要正确解析
2. **Microsoft C++ 名称修饰**：修饰规则极复杂（`?method@class@@QAEXH@Z` 形式），DP4G 可能无法完全解析
3. ****pascal 与 **stdcall 混淆**：两者都是被调用者清栈，但参数顺序不同（左到右 vs 右到左）
4. **16-bit 段对齐**：某些老式编译器（Borland Turbo C）输出 16-bit 段，需要正确处理 USE16/USE32
5. **弱符号（Weak External）**：不同工具链对弱符号的处理方式不同
6. **COMDAT 段**：C++ 模板实例化会产生 COMDAT，不同工具链的 COMDAT 选择规则不同
7. **运行时库依赖**：客户端可能依赖特定工具链的运行时库（如 Borland CW32.lib），这些库中的符号也需正确处理
8. **调试信息**：调试信息格式（CodeView vs Borland）不同，wlink 可能需要特殊选项保留
