# Lab4
## Lab4 目标

CPU 需要支持以下指令并通过测试：

实现指令：`CSRRW`, `CSRRS`, `CSRRC`, `CSRRWI`, `CSRRSI`, `CSRRCI`

实现寄存器：`mstatus`, `mtvec`, `mip`, `mie`, `mscratch`, `mcause`, `mtval`, `mepc`, `mcycle`, `mhartid`, `satp`。这些寄存器均为64位宽。

并且需要将这些寄存器对应连接到 `DifftestCSRState`。在 `DifftestCSRState` 中没有的寄存器不需要连接。

- `mcycle` 保存了 CPU 已经运行的时钟周期数，因此你应该将其设置为每周期加一。如果溢出，直接从 0 重新开始；如果写入，用写入的值覆盖。
- `mhartid` 保存了当前CPU核心的编号。我们目前只有一个核心，因此一直设为 0 即可。`mhartid` 不需要考虑写入。实现好后，请你将 `core.sv` 中 `DifftestInstrCommit`、`DifftestArchIntRegState`、`DifftestTrapEvent` 和 `DifftestCSRState` 的 `coreid` 都连接为 `mhartid[7:0]`。

各个 CSR 寄存器的含义可以在英文指令集手册中找到。你也可以参考 `vsrc/include/csr.sv`，其中包含各个 CSR 寄存器的编号。

> **bonus**：参考英文指令集手册，简述一下此次 lab 中各个 csr 寄存器的作用

> **bonus**：实现 `csr.sv` 给定的所有寄存器，包括那些以 `s` 开头的寄存器（如 `stvec` 等等）。

CSR 寄存器是为特权架构服务的，但本次实验只需要支持这些寄存器以及向他们的读写指令即可。

简单来说，我们的 CPU 之前以及这次 Lab 是一直运行在 M 模式（机器模式），可以忠实地执行每一条指令，且没有办法干预 CPU 的运行。通过 CSR 寄存器，我们允许 CPU 进入不同的状态，支持中断和异常处理（比如取指取到了一条不能运行的指令）。

由于本次 lab 还没有实现 `mret` 和 `ecall` 指令，因此我们这个 lab 不会切换 CPU 的状态（CPU 仍然一直在 M 模式），也不会真正地触发中断和异常。但是你需要正确地实现这些寄存器的读写指令，并且将它们连接到 Difftest 中对应的状态上。

### CSR Mask

CSR 寄存器与普通寄存器的一大区别在于，一些 CSR 寄存器并不是每一位都可写的。

例如，`mip` 寄存器有 64 位宽，但是在我们的实验设定下，只有 [0][1][4][5][8][9] 这 6 位允许读写，其它位禁止写入，读取时恒为 0。

我们在 `vsrc/include/csr.sv` 中提供了一些 mask，表示对应寄存器允许写入的位。如果没提供 mask，就说明这个寄存器每一位都能写入。可以这样使用这些 mask：

```
unique case (csr_op)
      WRITE: begin
        unique case (csr_id)
          CSR_MIE: regs.mie = csr_write_data;
          CSR_MIP: regs.mip = csr_write_data & MIP_MASK;
          ......
```

### sstatus

`sstatus` 寄存器是 `mstatus` 寄存器中的某些位抽象出来的一个新寄存器。但是在物理上它并不需要单独保存，而是与mstatus绑定在一起。在DifftestCSRState中，按照提示将sstatus连接为mstatus & SSTATUS_MASK即可。

> The `sstatus` register is a subset of the `mstatus` register. In a straightforward implementation, reading or writing any field in `sstatus` is equivalent to reading or writing the homonymous field in `mstatus`.

### 流水线&转发

很多同学使用了转发来解决数据冒险的问题。

csr 作为寄存器，也会有数据冲突。但是，csr 不应该转发。csr 的每次改变，都应刷新流水线（普通的写入后，则刷新流水线，从 `pc + 4` 开始继续执行）

> hint：对于大多数静态分支预测的同学，你可以认为 csr 指令同时是一个“跳转到 pc+4”的跳转指令，并永远分支预测失败，这样可以复用你跳转指令的气泡/冲刷逻辑。

> bonus：思考为什么一定要刷新流水线？

## Lab4 测试

运行 `make test-lab4`，在输出中能看到 HIT GOOD TRAP 即为测试通过

### 测试方法

请查看 [测试](实验讲解#测试)

## Lab4 提交

需要提交包含代码、报告的zip压缩包

实验报告应为pdf格式

你的报告当中应该包含 Vivado 上板的输出。

打包方式：在主目录下新建 `docs` 文件夹，将报告放入其中并命名为 `report.pdf`，命令行运行 `make handin`。

![image](Common/report_file_path.png)

![image](Common/make_handin_ill.png)

将会有一个 zip 文件出现在你的 `docs` 中，请**直接**提交且仅提交这个 zip 文件。

- 提交平台：Elearning

- 截止日期：5 月 9 日 23:59

## 评分标准

每个实验满分均为 100 分，迟交会被扣除部分分数，代码无法运行则可能被扣除大部分分数。

评分不参考报告的长度、字数、美观程度，但是应尽量让报告清晰易读。

代码、报告抄袭将导致该次实验零分，并可能面临更严重的惩罚，请独立完成实验任务。