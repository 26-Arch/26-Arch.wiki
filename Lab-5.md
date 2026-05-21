# Lab5

> 以下 KB、MB、GB 指的均是 1024 进位的 KiB、MiB、GiB。

CPU 需要支持以下指令并通过测试：

实现指令：`MRET`, `ECALL`

> **WARNING**：请先考虑 Lab 6 的中断和异常处理，你的 ECALL 设计当前就应该合并考虑后续的异常处理流程。

实现 MMU，支持 Sv39 页表

## 特权级别切换

你的 CPU 现在应该有一个寄存器用来记录当前 CPU 的特权级别，并连接到 difftest。请注意你的 CPU 的特权级别应当按照 [规范](https://riscv.github.io/riscv-isa-manual/snapshot/spec/#_privilege_levels) 编码。在本次实验中我们只会涉及到 U 和 M 模式。S 模式为 bonus。

你的 CPU 在刚刚上电时应该处于 M 模式。

### 特权级别降低

我们的 CPU 需要从 M 模式进入 U 模式以让用户程序运行。一般而言，这通过 `mret` 完成。表示当前模式为 `m` 时的返回。你需要注意 `mret` **可以但不是一定**导致 CPU 要从 M 模式进入 U 模式。

`mret` 的具体描述请参考 [手册](https://riscv.github.io/riscv-isa-manual/snapshot/spec/#otherpriv) 3.3.2。以及 [手册](https://riscv.github.io/riscv-isa-manual/snapshot/spec/#privstack) 3.1.6.1。

> An MRET or SRET instruction is used to return from a trap in M-mode or S-mode respectively. When executing an xRET instruction, supposing xPP holds the value y, xIE is set to xPIE; the privilege mode is changed to y; xPIE is set to 1; and xPP is set to the least-privileged supported mode (U if U-mode is implemented, else M). If y≠M, xRET also sets MPRV=0.

> 你可能会感到有些困惑，为什么一个“返回”含义的命令用来提供特权级别降低的功能？答案是这与中断和异常处理有关。我们先不考虑开机的时候，我们就考虑 CPU 已经在用户模式运行了，这个时候它接收到一个中断。计算机为了处理这个中断而提升了特权级别。中断处理好后，中断处理程序（一般是操作系统）要*返回*用户程序继续运行。这就是“返回”的来历。

也就是一般而言，当处理 `mret` 你的 CPU 至少需要干如下几件事：

- 跳转到 `MEPC`，冲刷流水线。
- 特权级别设置为 `MPP` 中的值。
- 设置 CSR：`MPIE` 设置为 1，`MIE` 设置为原来的 `MPIE`，`MPP` 设置为 0。

### 特权级别升高

特权级别升高由中断、异常引起。本次实验中的 `ECALL` 相当于手动引发一个异常。

当处理异常的时候，你应该：

- 跳转到 `MTVEC`，冲刷流水线
- 特权级别设置为 M
- 保存当前 PC 到 `MEPC`
- 设置 CSR：`MCAUSE` 参考 [表格](https://riscv.github.io/riscv-isa-manual/snapshot/spec/#norm:mcause_exccode_enc_img) ，我们这里是 8 或 11。
- 设置 CSR：`MPIE` 设置为原来的 `MIE`，`MIE` 设置为 0。`MPP` 设置为当前（执行之前）的特权级别。

## MMU

MMU（Memory Management Unit，内存管理单元）是一种硬件模块，用于在CPU和内存之间实现虚拟内存管理。其主要功能是将虚拟地址转换为物理地址

### satp 寄存器

satp(Supervisor Address Translation and Protection) 寄存器是 RISC-V 指令集中的特权寄存器，专门用于控制内存分页。其具体布局如下：

```
typedef struct packed {
    u4 mode;  // [63:60]
    u16 asid; // [59:44]
    u44 ppn; //  [43:0]
} satp_t;
satp_t satp;
```

```
63       60 59                  44 43                                0
---------------------------------------------------------------------
|   MODE   |         ASID         |                PPN               |
---------------------------------------------------------------------
```

- PPN ：保存根物理页号，实际值为「根页表物理地址右移 12 位」。
- ASID ：暂时不用管，全置零即可。
- MODE ：用于选择分页模式，本次实验仅会为 8 或 0。

当处于 M mode时，不启用 mmu，当 satp 中的 mode 为 0 时，也不应该启用 mmu。

**也就是在本次实验只有当处于 S/U mode 且 satp 中的 mode 为 8 时，你才应该使用地址翻译。**

```
 ----------------------------------------------------------
|  Value  |  Name  |  Description                          |
|----------------------------------------------------------|
|    0    | Bare   | No translation or protection          |
|  1 - 7  | ---    | Reserved for standard use             |
|    8    | Sv39   | Page-based 39 bit virtual addressing  | <-- 我们使用的mode
|    9    | Sv48   | Page-based 48 bit virtual addressing  |
|    10   | Sv57   | Page-based 57 bit virtual addressing  |
|    11   | Sv64   | Page-based 64 bit virtual addressing  |
| 12 - 13 | ---    | Reserved for standard use             |
| 14 - 15 | ---    | Reserved for standard use             |
 -----------------------------------------------------------
```

### 读取的流程

你可能需要写一个状态机

![mmu](Labs/mmu.jpg)

- 第一级页表的基地址是`{satp.ppn, 12'b0}`，其他级页表的基地址是根据页表项中的页号（PPN）得到的`{data[53:10], 12'b0}`
- 需要取页表中的项，根据虚拟地址的[38:30], [29:21], [20:12]位为索引。所以所需页表项的物理地址就是：页表基地址[索引] = 页表基地址 + 索引 * 8
- 最终翻译到的物理地址是最后一级页表项的页号，与虚拟地址中的偏移量位拼接：{data[53:10], vaddr[11:0]}

> bonus: 理论上 Sv39 页表的规定是“最多三级”而非固定三级，我们目前要求大家 MMU 写成固定访问三级页表即可。但实际上，规范中允许第二级页表就是叶子页表（直接映射 2MB 的页）。规范对于 MMU 的实际要求是**强制要求CPU支持第二级、甚至第一级页表就是叶子的情况**。如果你想挑战一下，可以试着实现一下这个功能。在这种状态下，L0 不再应该被当做在第三级页表的偏移，而是与 offset 一起被当做最后放在物理地址的偏移。
> 
> 具体请查看 Sv39 规范中每个页表项的 flags 的定义。
>
> 在 Linux 中，这种内存页被称为**巨页（Hugepages）**，在 Windows 中，这种内存页被称为**Large-Page**。在 macOS ……没有这种东西。但 Apple Silicon 使用 16KiB 页。

### MMU 的实现

需要注意的是，你 fetch 和 memory 模块连接的内存总线**都需要经过 MMU 翻译**。由于 **MMU 需要访问完整的 64 位页表项，所以你不要用 ibus 来进行地址翻译**。而我们实际上的内存总线只有一条，所以我们只应该做一个 MMU 来统一地翻译指令和数据的内存地址。

实际上现在的总线是这样走的：

```
ibus -> i_cbus -> | CBus    | -> CBus -> 内存
dbus -> d_cbus -> | Arbiter |
```

对于大家大多数人目前 fetch 使用 ibus，memory 使用 dbus 的做法，我们有以下两种改造方式：

#### 方式 1

```
ibus (deprecated)  --------------------------------------------------> | CBus    | -> CBus -> 内存
your_dbus_to_fetch -> | Your DBus    | -> dbus -> | MMU | -> d_cbus -> | Arbiter | 
your_dbus_to_mem   -> | Arbiter      |
```

弃用 ibus。你需要自己写一个 Arbiter，将现有的 1 条 dbus 分成 2 个，供 fetch 和 memory 使用。你的 Arbiter 设计可以参考我们提供的 `CBusArbiter.sv` 并将你的 MMU 写在原来的那一条 dbus 上。

#### 方式 2

```
ibus -> i_cbus -> | CBus    | -> CBus -> | MMU | -> 内存
dbus -> d_cbus -> | Arbiter |
```

在我们已经经过仲裁器之后那一条 CBus 上做 MMU。

这一方法的问题是：MMU 需要知晓当前的 CPU 特权级别、SATP 寄存器的值。而由于我们当前的模块层级是：

```
         |---------------|
         | SimTop / VTop |
         |---------------|
           |           |
       |------| |-------------|
       | Core | | CBusArbiter |
       |------| |-------------|
```

因此你必须得把这俩信号从 SimTop / VTop 绕一下。

## Lab5 测试

运行 `make test-lab5`，出现以下输出

![img](Labs/lab5.png)

(最后卡住是正常现象)

### 测试方法

请查看 [测试](实验讲解#测试)

## 上板

本次 Lab 我们要求上板测试。

上板和lab3一样，通过串口调试看输出，出现和上图一样的输出。

## Lab5 提交

需要提交包含代码、报告的zip压缩包

实验报告应为pdf格式

你的报告当中应该包含 Vivado 上板的输出。

打包方式：在主目录下新建 `docs` 文件夹，将报告放入其中并命名为 `report.pdf`，命令行运行 `make handin`。

![image](Common/report_file_path.png)

![image](Common/make_handin_ill.png)

将会有一个 zip 文件出现在你的 `docs` 中，请**直接**提交且仅提交这个 zip 文件。

- 提交平台：Elearning

- 截止日期：5 月 26 日 23:59

## 评分标准

每个实验满分均为 100 分，迟交会被扣除部分分数，代码无法运行则可能被扣除大部分分数。

评分不参考报告的长度、字数、美观程度，但是应尽量让报告清晰易读。

代码、报告抄袭将导致该次实验零分，并可能面临更严重的惩罚，请独立完成实验任务。
