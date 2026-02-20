# 整体流程介绍

我们要实现的是一个 RISC-V 的 CPU 核。它就是一个时序电路。CPU 对外而言是一个黑盒子，我们不关心它内部是怎么实现的，它对外连接的接口包括：

- 时钟信号（clock）：CPU 的时钟信号，控制 CPU 的节奏。
- 复位信号（reset）：当复位信号为高电平时，CPU 会被重置到初始状态。
- 内存总线。请在 Lab 2 介绍中查看。
- 中断信号。*请在前几个 Lab 忽略。*

我们实际上只关心：我给一个初始指令地址，CPU 就开始执行，这期间 CPU 向内存写入的各个值是否正确，最后内存中存储的值是否正确。

因此，我们如何测试你的 CPU 呢？

我们首先在外部模拟了一块内存，至于如何模拟的你无需关心。我们写好了一段测试程序，它会被加载到内存中，以 `PC_INIT` 作为指令地址起点。

当时钟开始走，你的 CPU 应该：从 `PC_INIT` 这个地址开始取指令，执行指令，并且执行过程中进行对应操作（寄存器读写、内存读写）。然后依据指令情况执行下一条（即如果没有跳转，就继续执行 `PC_INIT + 4` 的指令；如果有跳转，就执行跳转后的指令）。当 CPU 执行完测试程序后，内存和寄存器中应该存储了正确的值。

我们是如何判断你的 CPU 执行是否正确的？这就要使用 Difftest。我们先根据 RISC-V 的指令集规范，编写了一个指令级别的模拟器，或者说，一个样板 CPU。你的 CPU 每执行完一条指令，我就把你的 CPU 的当前状态（寄存器值、PC）与我这个样板 CPU 的状态进行对比，如果不一致，就说明你的 CPU 执行错误了。

因此，你的 CPU 除了要像一块真正的 CPU 一样暴露时钟、复位和内存总线接口之外，还需要暴露一些额外的接口，以便我们进行 Difftest 对比。这些接口包括：
- DifftestArchIntRegState 接口：每个寄存器的值都需要暴露出来，以便我们进行对比。
- DifftestInstrCommit 接口。每当你的 CPU 执行完一条指令，并且这条指令的结果已经被提交（即写回寄存器或者内存）了，你需要通过 Commit 接口告诉我们这条指令已经执行完了，我们就可以进行对比了。
- DifftestCSRState 接口。与寄存器状态类似，每个 CSR 寄存器的值也需要暴露出来，以便我们进行对比。*请在前几个 Lab 忽略。*

# 代码编写教程

请先查看实验准备。

## 实现 CPU

你需要在此仓库的 `vsrc` 目录下编写代码，你不应该更改 `vsrc` 目录以外的文件，除非你知道你在做什么。

你的 CPU 核应该呈现在 `vsrc/src/core.sv` 中。因此，你需要在 `core.sv` 中编写代码来实现 CPU 的功能。

> 但是你不应该将所有代码都写在 `core.sv` 中，你应该将代码分成多个模块，并在 `core.sv` 中实例化这些模块。这样可以使代码更清晰，更易于维护。

## 接线

如何验证自己的代码是否正确呢？我们通过 Verilator 仿真对代码进行测试。

将 CPU 接入 Verilator Difftest 的仿真接口。 需要例化三个模块（所给框架中已例化好，需要接线）。

### 当前周期提交的指令 DifftestInstrCommit

> 说明：
> 当前周期提交的指令是**写回**完成的指令（不应该在指令没执行完的时候提交）。下面的代码是没有连接的状态，需要你去连接你的 cpu 的中的信号
>
> 具体来说：当 DifftestInstrCommit.valid 信号的上升沿到来时，你应当保证：
> DifftestInstrCommit.pc 的这条指令的影响已经或正在发生（寄存器已经或正在写入），下一条指令的影响尚未发生（寄存器尚未写入）。
>
> wdest 是 8 位的，所以我们接入的时候需要写 `.wdest({3'b0, dataM.dst})`

```SystemVerilog
DifftestInstrCommit DifftestInstrCommit(
    .clock (clk),
    .coreid (0), // 无需改动
    .index (0), // 无需改动
    .valid (0), // 为0代表无提交
    .pc (0), // 这条指令的 pc
    .instr (0), // 这条指令的内容
    .skip (0), // 暂时无需改动
    .isRVC (0), // 无需改动
    .scFailed (0), // 无需改动
    .wen (0), // 这条指令是否写入通用寄存器（不含CSR），1 bit
    .wdest (0), // 写入哪个通用寄存器
    .wdata (0) // 写入的值
);
```

### 当前周期寄存器状态 DifftestArchIntRegState

```SystemVerilog
DifftestArchIntRegState DifftestArchIntRegState (
    .clock (clk),
    .coreid (0),
    .gpr_0 (regfile.regs_nxt[0]),
    // 其他寄存器需要自行链接
);
```

### 当前周期 CSR 寄存器状态 DifftestCSRState

```SystemVerilog
DifftestCSRState DifftestCSRState(

);
```
暂时无需理会。

### 题外话：设计思想

你应当把指令看做一个“在流水线中传递的，不断被加工的**数据包**”。

一个关键问题是，一个简单的五级流水线 CPU 实际上不存在这个 CPU **当前的** PC。而是：某个模块正在处理某一个 PC 的指令。（因此可以出现 Fetch 正在从内存获取 PCINIT + 16 的指令，Decode 正在处理 PCINIT + 12 的指令，Execute 正在处理 PCINIT + 8 的指令，Memory 正在处理 PCINIT + 4 的指令，Writeback 正在处理 PCINIT 的指令）。

实际上你可以认为：当目前我的 Writeback 模块正在处理某个 PC 的指令完成后，当整个流水线向前移动的瞬间，即从某一时刻开始，Writeback 模块开始处理新的 PC 时，就代表某个指令已经处理完成。你应当在这一瞬间把 `DifftestInstrCommit.valid` 置为 1，并设置好 `DifftestInstrCommit.pc`、`DifftestInstrCommit.wen`、`DifftestInstrCommit.wdest`、`DifftestInstrCommit.wdata` 等信号。

# 测试

请使用例如：`make test-lab1` 的命令（具体测试命令在各个 Lab 的 Wiki 中会有说明）来测试你的代码是否正确。

如果你通过 verilator 仿真测试的话，将会看到 `HIT GOOD TRAP`，它不在所有输出的最下方，你需要向上翻一下。

Verilator 输出的 Commit Group Trace 和 Commit Instr Trace 是**循环队列**，并不是严格按顺序输出的。箭头指向的是提交的最后一条指令。上一行则是前一条提交的命令，以此类推，若已经是第一行，那么它的上一条就是最后一行（如果你提交了超过 16 条指令的话，并且最后一行不是箭头的话）。

Commit Instr Trace 更详细一些，你可以看到写使能 `wen` ，写入的寄存器 `dst` 和写入的数据 `data`。

`different at pc` 这一行指出了你出错的具体指令，你可以在 `ready-to-run` 文件夹下面找到测试对应的 `.S` 文件，并根据 `pc` 找到出错的指令，然后对照波形图 debug。

该部分还输出了仿真运行的周期数 `Guest cycle spent: 263`，当我们的测试过大时，默认生成的波形图可能不包含你出错的部分，我们可以根据这个周期数截取到出错的波形图（具体指令见下面的生成波形图）

## 生成波形图

查看波形图是我们主要的调试手段，下面介绍如何生成波形图：

需要生成波形图，使用类似 `make test-lab1 VOPT="--dump-wave"` 的命令来生成波形图，即在原本的测试命令后面加上 `VOPT="--dump-wave"`。生成的波形图文件在 `build` 目录下，使用 gtkwave 打开。

默认截取前 $10^6$ 个时钟周期。如果需要调整，使用 `make test-lab1 VOPT="--dump-wave -b <begin> -e <end>"`。

例如：假如某一次出错时提示 `Guest cycle spent: 10086000`。如果使用默认输出，你会发现波形图是前面的，无法看到错误的地方。你可以使用 `make test-lab1 VOPT="--dump-wave -b 10000000 -e 10100000"` 来截取出错周期的波形图。

## 常见问题

### No rule to make target 'emu'

在代码仓库目录内执行 `make init`

### ERROR: Unexpected CBus request modification.

说明在内存请求时，`iresp.data_ok` 变为 1 之前修改了 `ireq.valid` 或者 `ireq.addr`。我们要求在等待 `iresp.data_ok` 的过程中，`ireq`不能变化。

`data_ok` 变为 1 后的下一个周期，如果 `ireq.valid` 依然为 1，那么视为发起了一个新的内存请求。

### Settle region did not converge.

一般是代码逻辑有问题，使得某个信号的值一直在震荡，无法收敛，例如：

```SystemVerilog
assign a = b;
assign b = ~a;
```

请仔细检查报错部分的信号。
如果明显不存在这种问题，可以安装低版本的 Verilator 后再尝试：

```
cd ~
git clone https://gitlab.com/fudan-systa/verilator
cd verilator
git checkout v4.210
autoconf
./configure
make -j12
sudo apt remove verilator #卸载已有的版本
sudo make uninstall #卸载已有的版本
sudo make install
```

各种 Verilator 的报错可以在这里找到解释：https://verilator.org/guide/latest/warnings.html

### Difftest 连接

传递信号给 difftest 的核心原则只有一个, 在指令提交（即valid为1）的时刻其产生的影响恰好生效（已经生效或许有的时候可以，但这可能会出问题，见下）。
为了满足在指令提交的时刻其产生的影响恰好生效的原则, 一些传递给 difftest 的信号需要被延迟一拍或者特殊处理。

实际上，Difftest 内部的代码大概是：

```SystemVerilog
always @(posedge clock) begin
    if (DifftestInstrCommit.valid) begin
        // 进行对比
        if (DifftestInstrCommit.pc != ref_cpu.pc || DifftestInstrCommit.wen != ref_cpu.wen || DifftestInstrCommit.wdest != ref_cpu.wdest || DifftestInstrCommit.wdata != ref_cpu.wdata) begin
            $display("different at pc %h", DifftestInstrCommit.pc);
            $finish;
        end
    end
end
```

例子，假如指令 0x80000000 将寄存器 x1 写入了 0x12345678。下一条指令 0x80000004 将寄存器 x1 写入了 0x87654321。我们来看一个正确的做法：

|周期|DifftestInstrCommit.valid|DifftestInstrCommit.pc|寄存器 x1 的值|备注|
|-|-|-|-|-|
|0|0|0x00000000|0x00000000|指令 0x80000000 正在执行，但尚未提交|
|1|1|0x80000000|0x12345678|指令 0x80000000 提交，写入寄存器 x1 |
|2|1|0x80000004|0x87654321|指令 0x80000004 提交，写入寄存器 x1 |

发生了什么？

在周期 0->1 的上升沿，我们让寄存器 x1 的值变为 0x12345678，并且在周期 1 的时候将 DifftestInstrCommit.valid 置为 1，pc 置为 0x80000000（其他信号略去）。

这时候 Difftest 不会立刻进行对比。为什么？你看上述代码，当`@(posedge clock)`时，也就是周期 0->1 的上升沿，if 里面读取到的 `DifftestInstrCommit.valid` 还是 0（记住，在 posedge 发生时，读取到的信号时上个周期内的信号），所以不会进行对比。直到周期 1->2 的上升沿，if 内读取到的`DifftestInstrCommit.valid` 才变为 1，这时候才会进行对比。此时读取到的 `DifftestInstrCommit.pc` 正好是第 1 周期内的 0x80000000，寄存器 x1 的值读取的也是第 1 周期内的 0x12345678 了，所以对比通过。

这里，“同时发生”就保证了，即使你一个 clock 处理一条指令，仍然是可以保证正确的。（当然，后面你会发现你不太可能在一个 clock 内处理一条指令，因此 valid 晚一个周期置 1 可能不会错，但建议一开始不要给自己埋雷）

#### valid的连接

Difftest 的 `valid` 信号应该在每条指令完成写回后被拉高，持续 1 个周期。例如：

#### 寄存器的连接

寄存器的读取应该是组合逻辑，立即返回；写入应该是时序逻辑，在下一个周期实际写入。
这里就会产生一个问题：如果直接将寄存器数组连接到 Difftest，并在 Writeback 阶段立刻将valid拉高，写入寄存器的内容会在下一个周期才实际写入，Difftest 无法读取到新值。

解决方案有两种：

1. 将valid信号延迟一个周期
2. 在寄存器模块中，定义一个寄存器组的克隆数组，使用组合逻辑对其进行写入，并将这个克隆的寄存器组连接到 Difftest。下面给出一个简单的例子：

```SystemVerilog
u64 REG[31:0]; // 主寄存器
u64 next_reg[31:0]; // “下一周期”的寄存器
assign read_data_1 = REG[read_idx_1]; // 读取依然从主寄存器中读取
assign read_data_2 = REG[read_idx_2];

always_comb begin
	for (int i = 0; i < 32; i++) begin
		if (wen && (i[4:0] == write_idx)) begin
			next_reg[i[4:0]] = write_data; // 用组合逻辑向next_reg写入
		end else begin
			next_reg[i[4:0]] = REG[i[4:0]]; // 复制其他没有写入的寄存器
		end
	end
end

always_ff @(posedge clk or posedge reset) begin
	if (reset) begin
		for (int i = 0; i < 32; i++) begin
			REG[i[4:0]] <= 64'b0;
		end
	end else begin
		for (int i = 0; i < 32; i++) begin
			REG[i[4:0]] <= next_reg[i[4:0]]; // 用next_reg在下一个周期更新主寄存器
		end
	end
end
```

### No instruction commits for 5000 cycles of core 0. Please check the first instruction.

首先检查波形图中valid信号是否正常。
如果valid正常，请注意向 Difftest 提交的第一条指令必须是PCINIT，即64'h8000_0000

# 上板

待更新。