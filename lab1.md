---
title: Lab1
---

## lab1目标

构建五级流水线CPU架构，CPU需要支持以下指令并通过lab1测试：

算术运算与逻辑运算：
addi, xori, ori, andi, add, sub, and, or, xor

扩展指令：
addiw, addw, subw

选做指令：
mul div divu rem remu mulw divw divuw remw remuw

## lab1测试

运行`make test-lab1`，在输出中能看到 HIT GOOD TRAP 即为测试通过

## 测试方法

### 接入Verilator仿真

**如何验证自己的代码是否正确呢？我们通过 Verilator 仿真对代码进行测试。**

将 CPU 接入 Verilator Difftest 的仿真接口。 需要例化三个模块（所给框架中已例化好，需要接线）。

#### 当前周期提交的指令

> 说明：
>
> 当前周期提交的指令是处于写回阶段的指令（不应该在指令没执行完的时候提交）。下面的代码是没有连接的状态，需要你去连接你的 cpu 的中的信号
>
> wdest 是 8 位的，所以我们接入的时候需要写 `.wdest({3'b0, dataM.dst})`

```verilog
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
    .wen (0), // 这条指令是否写入通用寄存器，1 bit
    .wdest (0), // 写入哪个通用寄存器
    .wdata (0) // 写入的值
);
```

#### 通用寄存器的内容（已连接好）

```verilog
DifftestArchIntRegState DifftestArchIntRegState (
    .clock (clk),
    .coreid (0),
    .gpr_0 (regfile.regs_nxt[0]),
    // 其他寄存器需要自行链接
);
```

#### 系统寄存器的内容（暂时不用管）

```verilog
DifftestCSRState DifftestCSRState(

);
```

#### 仿真的输出

> 如果你通过verilator仿真测试的话，将会看到 `HIT GOOD TRAP` ，它不在所有输出的最下方，你需要向上翻一下。

![fig1](uploads/92e8c33f76f54562ad632bac24f9d2fd/fig1.png)
---
> 这两部分是你提交的指令，下面的部分更详细一些，你可以看到写使能 `wen` ，写入的寄存器 `dst` 和写入的数据 `data`

![fig2](uploads/5bbf2830d3209bea2a3b423500f5a3d0/fig2.png)

> 这一部分是CPU正确的情况下寄存器中的应该有的值

![fig3](uploads/c7d994f458a00147bc895d4baaf67770/fig3.png)

> `different at pc` 这一行指出了你出错的具体指令，你可以在 ready-to-run 文件夹下面找到测试对应的 .S 文件，并根据 `pc` 找到出错的指令，然后对照波形图 debug
![fig4](uploads/0de59264cb44d1aedb8bacf9a0f086b5/截屏2025-02-18_19.45.08.png)

> 该部分还输出了仿真运行的周期数 `Guest cycle spent: 263` ，当我们的测试过大时，默认生成的波形图可能不包含你出错的部分，我们可以根据这个周期数截取到出错的波形图（具体指令见下面的 `生成波形图`）

#### 生成波形图

**查看波形图是我们主要的调试手段，下面介绍如何生成波形图**

不生成波形图时运行测试，使用 `make test-lab1` ；需要生成波形图，使用 `make test-lab1 VOPT="--dump-wave"` ，运行结束后可在 build 目录下看到波形图，使用 gtkwave 打开。 默认截取前 $`10^6`$ 个时钟周期。如果需要调整，使用 `make test-lab1 VOPT="--dump-wave -b <begin> -e <end>"` 。

`VOPT="--dump-wave -b <begin> -e <end>"` 也可以加在其他的测试后面用于生成波形图，如：`make test-lab2 DELAY=3 TEST=all VOPT="--dump-wave -b 1000 -e 2000`
---
**以下内容暂时不做要求，做的快的同学可以尝试**

### Vivado 仿真

请在 Verilator 仿真通过后再尝试 Vivado 仿真！（Verilator 仿真通过其实可以直接上板）

打开 `vivado/test1/project/project_1.xpr` ，在 Vivado 中点击tools选项下的 `Run Tcl script` ，运行 `vsrc\add_sources.tcl` 和 `vivado\src\add_sources.tcl` 添加源文件。然后 `Run Simulation` 。点击上方三角开始仿真。

### Vivado 上板

- 请在 Verilator 仿真通过后再尝试上板！
- 你编写的 module 不允许出现以下情况：
  - 组合逻辑环
  - 含有锁存器（请查看 vivado `Generate Bitstream` 的 warning）
  - no clock（请查看 vivado `Generate Bitstream` 的 warning）

打开 `vivado/test1/project/project_1.xpr` ，在 Vivado 中点击tools选项下的 `Run Tcl script` ，运行 `vsrc\add_sources.tcl` 和 `vivado\src\add_sources.tcl` 添加源文件。

点击 `Generate Bitstream` ，生成完毕后连接实验板并 `Program Device` 。 在电脑上打开串口软件 （请自行寻找相关软件），设置串口（Serial）波特率（Baud Rate）9600，然后连接。

按下实验板上的 `prog` ，可在串口软件中看到输出，与仿真时的输出一致即可证明上板通过。

## lab1提交

需要提交包含代码、报告的zip压缩包

实验报告应为pdf格式

打包方式：在主目录下新建"docs"文件夹，命令行运行make handin

提交平台：Elearning  截止日期：3月5日

## 评分标准

每个实验满分均为 100 分，迟交会被扣除部分分数，代码无法运行则可能被扣除大部分分数。

评分不参考报告的长度、字数、美观程度，但是应尽量让报告清晰易读。

代码、报告抄袭将导致该次实验零分，并可能面临更严重的惩罚，请独立完成实验任务。

## 常见问题

### No rule to make target 'emu'

执行`make init`

### ERROR: Unexpected CBus request modification.

说明在内存请求时，`iresp.data_ok`变为1之前修改了`ireq.valid`或者`ireq.addr`。我们要求在等待`iresp.data_ok`的过程中，`ireq`不能变化。
`data_ok`变为1后的下一个周期，如果`ireq.valid`依然为1，那么视为发起了一个新的内存请求。

### Settle region did not converge.

一般是代码逻辑有问题，使得某个信号的值一直在震荡，无法收敛，例如：
```verilog
assign a = b;
assign b = ~a;
```
请仔细检查报错部分的信号。

如果明显不存在这种问题，可以安装低版本的 Verilator 后再尝试：
```sh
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

传递信号给 difftest 的核心原则只有一个, **在指令提交（即valid为1）的时刻其产生的影响恰好生效**。
为了满足**在指令提交的时刻其产生的影响恰好生效**的原则, 一些传递给 difftest 的信号需要被延迟一拍或者特殊处理。

#### `valid`的连接

Difftest 的`valid`信号应该在每条指令完成写回后被拉高，持续**1个周期**。例如：
![Pasted_image_20250224101724](uploads/9ce9fa3cb6441a8ac8ce703b80a21ad4/Pasted_image_20250224101724.png)

#### 寄存器的连接

寄存器的读取应该是组合逻辑，立即返回；写入应该是时序逻辑，在下一个周期实际写入。

这里就会产生一个问题：如果直接将寄存器数组连接到 Difftest，并在 Writeback 阶段立刻将`valid`拉高，写入寄存器的内容会在下一个周期才实际写入， Difftest 无法读取到新值。

解决方案有两种：
1. 将`valid`信号延迟一个周期
2. 在寄存器模块中，定义一个寄存器组的克隆数组，使用组合逻辑对其进行写入，并将这个克隆的寄存器组连接到 Difftest。下面给出一个简单的例子：
```verilog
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

首先检查波形图中`valid`信号是否正常。
如果`valid`正常，请注意向 Difftest 提交的第一条指令必须是`PCINIT`，即`64'h8000_0000`
