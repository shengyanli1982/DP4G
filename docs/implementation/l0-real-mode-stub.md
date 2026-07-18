# L0 实模式 Stub 实施指南

> 本指南说明 DP4G 的 L0 层（实模式 Stub）实现要点。L0 是整个 DPMI 服务器的入口点，以 16-bit 实模式 MZ .exe 格式启动，完成基础环境初始化后进入保护模式。

---

## 1. 实现目标

- 提供 DOS 可加载的 MZ 格式入口
- 检测运行环境（CPU 类型、已有 DPMI host、XMS 可用性）
- 初始化 GDT（最小描述符集）和 IDT（256 entries）
- 启用 A20 地址线
- 为后续层分配 host 私有数据区
- 最终切换到保护模式并将控制权移交 L1

---

## 2. 关键步骤

### 步骤 1：MZ 入口与基础检测

```asm
; l0_stub.asm - MZ 入口点
_TEXT16 SEGMENT BYTE PUBLIC USE16 'CODE'
    ASSUME CS:_TEXT16, DS:_DATA16

start:
    ; 设置栈
    mov ax, _STACK16
    mov ss, ax
    mov sp, OFFSET stack_top

    ; 设置数据段
    mov ax, _DATA16
    mov ds, ax

    ; 打印启动信息
    mov dx, OFFSET msg_banner
    mov ah, 09h
    int 21h
```

**要点**：

- 入口点 `_start` 必须由链接器定位在文件最前端
- 立即设置独立栈段（不与 DOS 栈混用）
- 打印 banner 确认加载成功

### 步骤 2：环境检测

```asm
; --- CPU 检测（必须 80386+）---
detect_cpu:
    pushf                   ; 保存 flags
    push 0                  ; 尝试清除所有 flag
    popf
    pushf
    pop ax                  ; 读取 flags
    and ax, 0F000h          ; 检查高4位
    jnz not_286             ; 80286 总保留高4位=1111b
    ; ... 进一步区分 386/486+
not_286:
    ; 尝试修改 AC flag（bit 18）= 486+
    ; 尝试修改 ID flag（bit 21）= CPUID 支持
```

**检测顺序**：

1. CPU ≥ 80386（通过 flag 行为区分 286/386/486+）
2. 是否已在保护模式（`Int 2Fh AX=1686h`）
3. 是否已有 DPMI host（`Int 2Fh AX=1687h`）
4. XMS 驱动可用性（`Int 2Fh AX=4300h`）

**失败处理**：

- CPU < 386：打印 `"DP4G: 386 or later CPU required"` → `Int 21h AH=4Ch`（exit code 1）
- 已有 DPMI host：打印 `"DP4G: DPMI host already present"` → 退出或降级
- 无 XMS：打印警告但继续（分页模式不依赖 XMS）

### 步骤 3：GDT 初始化（最小集）

```asm
; GDT 布局（最小必要集）
gdt_table:
    ; [0] Null 描述符（必须）
    dq 0

    ; [1] Host CS（16-bit Ring 0 代码段）
    dw 0FFFFh       ; limit low
    dw 00000h       ; base low
    db 00h          ; base mid
    db 10011010b    ; access: present, ring0, code, readable
    db 00000000b    ; flags + limit high: byte granularity, 16-bit
    db 00h          ; base high

    ; [2] Host DS（16-bit Ring 0 数据段）
    ; ... 类似，access = 10010010b（data, writable）

    ; [3] Host SS（16-bit Ring 0 栈段）
    ; ... 类似

    ; [4] Ring 0 SS（32-bit 特权级 0 栈段）
    ; limit = 0FFFFFh, G=1（4KB粒度→4GB）
    ; D/B = 1（32-bit 栈）

    ; [5] Client CS（16-bit Ring 3 代码段）
    ; access: present, ring3, code, readable

    ; [6] Client DS/ES（32-bit Ring 3 数据段，flat model）
    ; base=0, limit=4GB-1, D=1

    ; [7] Client SS（32-bit Ring 3 栈段）

    ; [8+] 预留：客户端描述符、调用门、TSS 等

gdt_end:

gdt_ptr:
    dw gdt_end - gdt_table - 1  ; limit
    dd gdt_table                 ; base（实模式下为段:偏移形式）
```

**GDT 规格**：

- 至少 8 个固定描述符 + 动态分配区域
- Null 描述符（index 0）必须全零
- Host 描述符 DPL=0，Client 描述符 DPL=3
- 32-bit flat model 描述符：base=0, limit=4GB-1, G=1, D=1

### 步骤 4：IDT 初始化

```asm
; IDT 需要 256 个 entries（实模式下也需要准备）
idt_table:
    ; 初始化 256 个 entries
    ; 默认指向 auto-reflect handler
    ; auto-reflect: 将中断反射回实模式处理

idt_ptr:
    dw 256 * 8 - 1    ; limit = 2047
    dd idt_table       ; base

; 初始化循环
init_idt:
    mov cx, 256
    mov di, OFFSET idt_table
    mov eax, OFFSET auto_reflect_handler
    mov bx, cs          ; selector
.idt_loop:
    mov [di], ax        ; offset low
    mov [di+2], bx      ; selector
    mov word ptr [di+4], 8E00h  ; type=386 interrupt gate, DPL=0
    shr eax, 16
    mov [di+6], ax      ; offset high
    add di, 8
    loop .idt_loop
```

### 步骤 5：A20 门启用

必须尝试三种方案，最多重试 3 次：

**方案 1：BIOS INT 15h**

```asm
; INT 15h AX=2401h — 启用 A20
    mov ax, 2401h
    int 15h
    jc  a20_try_fast      ; 失败→尝试下一种
    call verify_a20
    jz  a20_ok
```

**方案 2：Fast A20（Port 92h）**

```asm
a20_try_fast:
    in  al, 92h
    or  al, 02h
    out 92h, al
    call verify_a20
    jz  a20_ok
```

**方案 3：键盘控制器（8042）**

```asm
a20_try_8042:
    ; 等待 8042 输入缓冲区空
    call wait_8042_empty
    mov al, 0ADh          ; disable keyboard
    out 64h, al
    call wait_8042_empty
    mov al, 0D0h          ; read output port
    out 64h, al
    call wait_8042_data
    in  al, 60h
    push ax
    call wait_8042_empty
    mov al, 0D1h          ; write output port
    out 64h, al
    call wait_8042_empty
    pop ax
    or  al, 02h           ; set A20 bit
    out 60h, al
    call wait_8042_empty
    mov al, 0AEh          ; enable keyboard
    out 64h, al
    call verify_a20
    jz  a20_ok
    ; 3 次都失败→退出
    mov dx, OFFSET msg_a20_fail
    mov ah, 09h
    int 21h
    mov ax, 4C02h         ; exit code 2
    int 21h
```

**A20 验证**：

```asm
verify_a20:
    ; 写 0xAA 到 FFFF:0000（= 0x10FFEF）
    ; 读 0000:FFEF（= 0xFFEF）
    ; 若不同→A20 已启用
    push ds
    push es
    xor ax, ax
    mov es, ax
    mov ax, 0FFFFh
    mov ds, ax
    mov byte ptr es:[0FFEFh], 00h
    mov byte ptr ds:[0000h], 0FFh
    mov al, es:[0FFEFh]
    pop es
    pop ds
    cmp al, 0FFh
    ret    ; ZF=1 表示 A20 未启用
```

### 步骤 6：分配 Host 私有数据

```asm
; 如果后续层需要 host 私有数据
; （如 LDT 池、页表空间、中断栈等）
; 通过 INT 21h AH=48h 分配

    mov bx, HOST_DATA_PARAS  ; 段落数（16 bytes 为单位）
    mov ah, 48h
    int 21h
    jc  alloc_fail
    mov [host_data_seg], ax  ; 保存分配的段地址
```

### 步骤 7：移交 L1

```asm
; 准备进入保护模式
    lgdt [gdt_ptr]     ; 加载 GDT
    lidt [idt_ptr]     ; 加载 IDT
    ; 控制权移交 L1 的 RM→PM 切换函数
    jmp l1_enter_protected_mode
```

---

## 3. 数据结构

本层涉及的关键数据结构（详见 `specs/common-types-spec.md`）：

| 数据结构    | 用途         | 大小                 |
| ----------- | ------------ | -------------------- |
| GDT Entry   | 段描述符     | 8 bytes              |
| GDT Pointer | lgdt 加载用  | 6 bytes (limit+base) |
| IDT Entry   | 中断门描述符 | 8 bytes              |
| IDT Pointer | lidt 加载用  | 6 bytes              |

---

## 4. 接口约定

### L0 → L1（向下接口）

| 符号                      | 类型      | 说明                                              |
| ------------------------- | --------- | ------------------------------------------------- |
| `l1_enter_protected_mode` | FAR PROC  | L1 的 PM 切换入口，L0 初始化完 GDT/IDT/A20 后跳转 |
| `gdt_ptr`                 | DATA (6B) | GDT 指针，L1 使用 `lgdt` 加载                     |
| `idt_ptr`                 | DATA (6B) | IDT 指针，L1 使用 `lidt` 加载                     |
| `host_data_seg`           | WORD      | Host 私有数据段地址                               |

### 上层 → L0（向上接口）

L0 无向上接口（L0 是最底层，由 DOS 加载器启动）。

---

## 5. 验收标准

- [ ] 生成的 `dp4g.exe` 可在 DOSBox 中加载，打印 banner 信息
- [ ] CPU 检测正确识别 80386+ 处理器
- [ ] 检测已有 DPMI host 时正确退出并给出提示
- [ ] GDT 初始化后 `sgdt` 读回内容正确（8 个描述符 + null）
- [ ] IDT 初始化后 256 entries 全部指向 auto-reflect handler
- [ ] A20 启用后，1MB+ 地址读写正确（验证通过 `verify_a20`）
- [ ] Host 私有数据分配成功（`Int 21h AH=48h` 返回 CF=0）
- [ ] 程序可正确跳转到 L1 的 `l1_enter_protected_mode`

---

## 6. 已知陷阱

1. **A20 方案兼容性**：Fast A20（Port 92h）在某些老硬件上不存在，必须先检测端口响应
2. **8042 键盘控制器超时**：`wait_8042_empty` 必须有超时保护（约 100ms），否则在无键盘硬件上死循环
3. **GDT 基址对齐**：GDT 基址应 8 字节对齐以提高 CPU 加载效率
4. **MZ Stub 大小限制**：DOS MZ 加载器分配的内存有限，需确保 GDT/IDT 数组 + 栈在 64KB 段内
5. **HIMEM.SYS 依赖**：如果需要 XMS，需确认 HIMEM.SYS 或兼容驱动已加载
6. **DOSBox 特殊性**：DOSBox 默认启用 A20 且不模拟 8042 键盘控制器延迟，测试时需同时验证真机行为
