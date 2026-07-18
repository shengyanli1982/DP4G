# 测试标准

> 定义 DP4G 项目的测试策略分层、命名规范、用例格式与构建运行方法。  
> 约束: Open Watcom 1.9 环境，无外部测试框架依赖。

---

## 1. 测试策略分层

| 层级      | 测试类型 | 方法                                             | 环境            |
| --------- | -------- | ------------------------------------------------ | --------------- |
| 函数/过程 | 单元测试 | C 函数直接测试；ASM 通过测试外壳（test harness） | 宿主机或 DOSBox |
| 层间调用  | 集成测试 | 构建最小 DPMI 客户端验证分发器链路               | DOSBox          |
| 整体      | 系统测试 | 加载真实 32-bit DPMI 客户端运行完整流程          | DOSBox / QEMU   |

---

## 2. 单元测试

### 2.1 C 函数测试

使用 `assert`-based 测试，不依赖外部框架：

```c
/* tests/unit/test_mem.c */
#include <assert.h>
#include "mem_manager.h"
#include "types.h"

static void test_malloc_basic(void)
{
    void* p;

    mem_init();

    /* 前置: 内存管理器已初始化, 空闲内存 > 4KB */
    p = dp4g_malloc(4096);
    assert(p != 0);                     /* 返回非 0 线性地址 */

    dp4g_free(p);                       /* 释放不崩溃 */
    p = 0;
}

static void test_malloc_zero_size(void)
{
    void* p;

    mem_init();
    p = dp4g_malloc(0);
    assert(p == 0);                     /* 0 字节分配返回 0 */
}

int main(void)
{
    test_malloc_basic();
    test_malloc_zero_size();
    /* 通过所有测试 */
    return 0;
}
```

### 2.2 ASM 过程测试

为 ASM 过程编写**测试外壳**（test harness）：调用过程 → 比较输出 → 报告结果。

```asm
; tests/unit/test_gdt_entry.asm
.386P
.MODEL FLAT, C

EXTERN init_gdt:PROC
EXTERN g_gdt_base:DWORD

.CODE
test_gdt_null_entry PROC
    ; 初始化 GDT
    call  init_gdt
    ; GDT[0] 应当全零（空描述符）
    mov   ebx, [g_gdt_base]
    mov   eax, [ebx]
    test  eax, eax
    jnz   .fail
    mov   eax, [ebx+4]
    test  eax, eax
    jnz   .fail
    ; 成功: 返回 0
    xor   eax, eax
    ret
.fail:
    mov   eax, 1
    ret
test_gdt_null_entry ENDP

END
```

### 2.3 测试文件位置

```
tests/
├── unit/           # 单元测试
│   ├── test_*.c
│   └── test_*.asm
├── integration/    # 集成测试
│   └── test_*.c
└── system/         # 系统测试
    └── *.c / *.asm / 脚本
```

---

## 3. 集成测试

### 目标

验证分层架构中层间调用的正确性，重点覆盖：

- L0 stub → L1 模式切换 → L2 分发器链路
- L2 分发器 → L3 DPMI 服务函数

### 方法

构建一个**最小 DPMI 客户端**，仅调用核心 Int 31h 功能：

| DPMI 功能号 | 说明            | 测试目的       |
| ----------- | --------------- | -------------- |
| `AX=0000h`  | 分配 LDT 描述符 | 验证描述符分配 |
| `AX=0001h`  | 释放 LDT 描述符 | 验证描述符释放 |
| `AX=0400h`  | 获取版本信息    | 验证基础响应   |

```c
/* tests/integration/test_dpmi_basic.c */
#include <dos.h>
#include <assert.h>

int main(void)
{
    union REGS regs;

    /* 测试: 获取 DPMI 版本 */
    regs.x.ax = 0x0400;
    int386(0x31, &regs, &regs);
    assert(regs.x.cflag == 0);     /* 成功: CF=0 */
    assert(regs.h.ah == 0x00);      /* 主版本号应为 0 */

    /* 测试: 分配描述符 */
    regs.x.ax = 0x0000;
    regs.x.cx = 1;                  /* 分配 1 个 */
    int386(0x31, &regs, &regs);
    assert(regs.x.cflag == 0);
    assert(regs.x.ax != 0);         /* 返回有效 selector */

    return 0;
}
```

---

## 4. 系统测试

### 环境

- **DOSBox**: 主要测试环境（快速迭代）
- **QEMU**: 更接近真实硬件（最终验证）

### 目标

验证 DP4G 作为 DPMI 宿主能正确加载并运行真实 32-bit 客户端：

- 完整启动 → 运行 → 退出流程
- 客户端退出后宿主正确清理资源
- 多种 DOS/32 扩展器兼容性（DOS/32A、DOS/4GW 等）

---

## 5. 测试命名规范

| 类型     | 命名模式                    | 示例                        |
| -------- | --------------------------- | --------------------------- |
| 单元测试 | `test_{模块}_{功能}_{场景}` | `test_mem_malloc_zero_size` |
| 集成测试 | `itest_{层}_{功能}`         | `itest_l2_alloc_descriptor` |
| 系统测试 | `stest_{场景描述}`          | `stest_dos32a_startup_exit` |

---

## 6. 测试用例文档格式

每个测试用例使用简化的 **Given / When / Then** 格式：

```markdown
# test_malloc_basic

## 前置 (Given)

内存管理器已初始化，空闲内存 > 4KB

## 操作 (When)

dp4g_malloc(4096)

## 预期 (Then)

- 返回非 0 线性地址
- 后续 dp4g_free(ptr) 不崩溃
- 释放后再次 malloc(4096) 可复用同一地址
```

---

## 7. 构建与运行

### 编译单元测试

```bash
# 编译 32-bit C 测试
wcc386 tests/unit/test_mem.c -d2 -mf -i=include -fo=test_mem.obj

# 链接（包含被测模块）
wlink file test_mem.obj file mem_manager.obj name test_mem.exe

# 在 DOSBox 中运行
dosbox test_mem.exe
```

### 编译集成测试

```bash
# 编译需要链接完整 DP4G 核心
wcc386 tests/integration/test_dpmi_basic.c -d2 -mf -i=include -fo=test_dpmi.obj

# 链接完整 DP4G 核心模块
wlink format os2 lx ^
      option mixed1632 ^
      option stub=dp4g_stub.exe ^
      file l0_stub.obj ^
      file dpmi_dispatch.obj ^
      file mem_manager.obj ^
      file test_dpmi.obj ^
      name test_dpmi.exe
```

### 自动构建（wmake 片段）

```makefile
test_mem.exe: tests\unit\test_mem.c src\c32\mem_manager.c
    wcc386 tests\unit\test_mem.c -d2 -mf -i=include -fo=test_mem.obj
    wcc386 src\c32\mem_manager.c -d2 -mf -i=include -fo=mem_manager.obj
    wlink file test_mem.obj file mem_manager.obj name test_mem.exe
```

---

## 8. 通过标准

| 级别     | 要求                                         |
| -------- | -------------------------------------------- |
| 单元测试 | 100% 通过                                    |
| 集成测试 | 核心 DPMI 功能（0000h/0001h/0400h）100% 通过 |
| 系统测试 | 至少 1 个真实客户端完整启动-退出流程通过     |
| 覆盖率   | 新代码要求有对应测试用例（不强制量化覆盖率） |
