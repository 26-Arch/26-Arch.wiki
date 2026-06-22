# Lab+ & Bonus

简要说明，Lab+ 是给大家完成“还能补”的、之前的 Bonus，以及新的选做内容的项目。该 Lab 非必做，做了会额外计入分数。

## 之前的 Bonus 列表

| 属于 | Bonus 列表 | 评定方式 |
| --- | --- | --- |
| 任意 Lab 完成 | 乘除法 | lab1-extra |
| Lab 3 | 使用非basys3板子 | Lab 3 报告 / Lab + 报告 |
| Lab 4 | 简述一下此次 lab 中各个 csr 寄存器的作用| Lab 4 报告 |
| Lab 4 | 思考为什么一定要刷新流水线？| Lab 4 报告 |
| Lab 4 | 实现 csr.sv 给定的所有寄存器，包括那些以 s 开头的寄存器（如 stvec 等等）| Lab 4 报告 / Lab + 报告 |
| Lab 5 | MMU 支持巨页 | Lab 5 报告 / Lab + 报告 |
| Lab 5 | 实现 MMU 的缺页异常 | Lab 5 报告 / Lab + 报告 |
| Lab 5 | 实现 S 模式 | Lab 5 报告 / Lab + 报告 |
| Lab 6 | 编写中断处理程序，在时钟中断时打印一些内容 | Lab 6 报告 |
| Lab 6 | 思考时钟中断为什么使用 MMIO 计时器 | Lab 6 报告 |

### 简要说明

对于那些**回答问题等与 Verilog 代码无关**的 Bonus，规则是“过了这个村就没这个店”，必须在当次报告中包含这些问题的答案才可计入。

对于**乘除法**，我们在 Lab 1、2，Lab+ 提交后都会进行 `lab1-extra` 测试，通过任意一个即可计入分数，没有区别。你无需在报告中特意提及这一内容。但如果你在 Lab 3、4、5、6 期间做了乘除法，请确保你提交 Lab+ 的时候还能通过乘除法测试。

对于**与 Verilog 相关，但没有测试代码**的 Bonus，你需要在报告中提到自己实现了、如何实现的。在上述“评定方式”的报告中包含这一内容。如果之前没有做，可以补做，并在 Lab+ 提交。

## 官方 Bonus

官方 Bonus 包括主 Track 和分支（可单独选做）。

没有要求必须先做哪个后做哪个，原则是：只要你做了必做（Lab 1～6）以外的东西，都可以认定为 Bonus，甚至于你做我们没有提到的东西都可以。但按老师的想法，我们希望大家多去尝试一下运行操作系统，如果最终也不能运行，也没关系，你只要在报告里面写一下你尝试了什么，卡在了何处，遇到了什么问题，有没有解决，怎样解决的，即可。

### （主 Track）运行 xv6

> 我们知道这个任务非常难，因此取得“部分进展”我们就可以给分。例如你实现了在 difftest 进行 MMIO 读取虚拟硬盘（一个 .img 文件）也可以算是完成了一部分。

你可能需要借助 agent。目标是在 difftest 让你的代码正确输出 xv6 内核启动信息，直到可以正确进入用户终端。

**无需使用 diff 差分测试，difftest 在此只提供内存总线支持，具体请参考 Lab 6 的 Makefile**

问题在何处？

（1）xv6 是需要访问硬盘的，而我们的 CPU 并不能支持“外设”。因此你需要考虑修改 difftest，让他在 MMIO 的情况下访问一个“硬盘”文件。你需要关注 `ram.sv`，尤其是参考当前已经有的 MMIO。

你还需要修改 xv6 实际访问硬盘的代码，他本来使用的是 virtio。不过改成简单的通过 MMIO 读取并不是很难的操作。

为了降低难度，你并不一定需要考虑写入。

你可以改成同步硬盘写入，这样不用考虑外部中断。

（2）你的 CPU 必须妥善支持 Supervisor 模式。并且确保 `mret` `ecall` `sret` 的行为均符合标准要求。

（3）你需要考虑原子性。虽然我们的 CPU 是单核，理论上不涉及原子性问题，但 xv6 的 spinlock 依赖于原子指令，你有两种选择：向下看，把我们原子的 bonus 也做了；或者改 xv6 的 spinlock，让他在单核情况下不依赖 rv64a。

（4）你的 MMU 需要多考虑一些标志位。

#### 超级加分项：上板

上板是更加困难的，因为 MMIO 必须考虑迁移到 FPGA 板上。

### 简单性能优化

- 实现分支预测等流水线优化
- 通过 `microbench` 测试对比性能提升效果
- 测试: `make test-labplus-2`
- 分支预测准确性的代码需自行完成，以下给出一个参考代码

包括分支预测、缓存都属于此部分。

```systemverilog
real total_branch, total_j, succ_branch, succ_j, wpc_j, wpc_ret;
    logic[30:0] print_cnt;
    always_ff @(posedge clk)begin
        if(print_cnt[24] == 1)begin // 每隔固定的时间输出结果
            $display("total_branch:%.2f ", total_branch);
			$display("branch success:%.2f%%", (succ_branch/total_branch)*100);
			$display("total_j:%.2f ", total_j);
			$display("jump success:%.2f%%", (succ_j/total_j)*100);
			$display("jump wpc:%.2f%%", (wpc_j/total_j)*100);
			$display("ret wpc:%.2f%%", (wpc_ret/total_j)*100);
			print_cnt <= '0;	
        end else begin
            print_cnt <= print_cnt + 1;
        end
        if(branch && ~stallF) begin // stall 的时候不要重复计数指令
			total_branch <= total_branch + 1;
            if(dataD_nxt.pred_taken == branchorjump)begin // 分支指令方向预测正确
				succ_branch <= succ_branch + 1;
                if(branchorjump && dataD_nxt.pre_pc != pc_trans) begin // 分支指令的地址不应该预测错误
					$display("ERROR: branch pc wrong\n");
					$finish();
				end
			end
		end
		if((dataD_nxt.jal | dataD_nxt.jalr) && ~stallF) begin
			total_j <= total_j + 1;
            if(dataD_nxt.pred_taken == branchorjump && dataD_nxt.pre_pc == pc_trans)begin // 跳转指令预测正确
				succ_j <= succ_j + 1;
			end
            if(dataD_nxt.pre_pc != pc_trans)begin // 跳转指令地址预测错误
				wpc_j <= wpc_j + 1;
                if(dataD_nxt.hit_ras) wpc_ret <= wpc_ret + 1; // 跳转指令中用于函数返回指令的地址预测错误
			end
		end
    end
```

### 原子指令

> 不管你做不做，都建议看一下，因为去年的期末考试涉及到了这块内容

原子指令是多核环境下保证一致性、避免并发问题不可或缺的功能。虽然本学期的计组课程我们只做了单核 CPU，但是同学们可能会在下学期的 OSH 上充分享受多核并发调试的~~乐趣~~。

这部分实验中，我们将会实现RISC-V "A" Extension（原子指令扩展）中的指令。

在进行原子指令操作时，必须保证操作的结果是“原子性”的，不能以任何形式被打断。

例如，AMO指令需要从内存中读取一个数，将这个数写入 `rd`，再将这个数操作后的结果写入内存。要么 `rd` 和 `rs1` 都被写入，要么都不写入，不得出现 `rd` 和 `rs1` 一个写了一个没写的情况。由于寄存器写入是单个端口的时序逻辑，AMO 就至少要两个周期才能完成写入。

回想一下，CPU 执行指令什么时候会被打断？目前来看只有中断和异常。因此你需要修改一下中断和异常的处理逻辑，防止其打断原子指令的执行。

> **WARNING** 在多核环境不能这样简单理解。多核环境下重点问题是“内存一致性”。防止你的两次内存读写被其他核心插入。

在多核环境下，我们还需要保证同一个内存地址不会同时被不同的核心写入，还需要在内存总线上加锁。我们的单核环境下暂时不需要这种操作。

#### Atomic Memory Operations

实现32-bit AMO指令：`amoswap.w`, `amoadd.w`, `amoxor.w`, `amoand.w`, `amoor.w`, `amomin.w`, `amomax.w`, `amominu.w`, `amomaxu.w`。

指令的 `aq` 和 `rl` 字段可以忽略。这些指令的实现细节在指令集手册中解释得很清楚：

> These AMO instructions atomically load a data value from the address in rs1, place the value into register rd, apply a binary operator to the loaded value and the original value in rs2, then store the result back to the original address in rs1. AMOs can either operate on 64-bit (RV64 only) or 32-bit words in memory. For RV64, 32-bit AMOs always sign-extend the value placed in rd, and ignore the upper 32 bits of the original value of rs2.

这部分指令比较多，并且重复性大，可以优先选前两个做。

#### Load-Reserved/Store-Conditional Instructions

实现 `LR.W` 和 `SC.W` 指令。

`LR` 指令从内存地址 `rs1` 中加载内容到 `rd` 寄存器。然后在 `rs1` 对应地址上设置保留标记(reservation set)。
`SC` 指令在把 `rs2` 值写到 `rs1` 地址之前，会先判断 `rs1` 内存地址是否有设置保留标记。如果设置了，则把 `rs2` 值正常写入到 `rs1` 内存地址里，并把 `rd` 寄存器设置成 0，表示保存成功；如果 `rs1` 内存地址没有设置保留标记，则不保存，并把 `rd` 寄存器设置成 1 表示保存失败。不管成功还是失败，`SC` 指令都会把当前核保留的所有保留标记全部清除。

你需要设计一个简单的模块来保存 Reservation Set。方便起见，你可以假设SC指令之前最多有两个 `LR`  指令，也就是至多有两个地址被 `LR` 过。

参考资料：https://tinylab.org/riscv-atomics/ 以及 https://gitlab.com/fudan-systa/arch-2025/-/wikis/uploads/5c3826af658b4370f1a7465c621c1d61/riscv-spec.pdf

测试: `make test-labplus-3`

### PMP

PMP 寄存器实现了对内存不同区域的精细权限控制。

请参考 https://gitlab.com/fudan-systa/arch-2025/-/wikis/uploads/50c28f99012ae2372586f01adcef11a5/riscv-privileged-20211203.pdf 第 70 页开始的 Physical Memory Protection 部分，实现寄存器 pmpaddr0, pmpcfg0 及其对应的功能。

测试: `make test-labplus-4`. 注意:这个测试比较老了，如果实现正确，无法通过也不会扣分

## “民间” Bonus

你可以完成任意你喜欢的额外内容。包括 SIMD，乱序执行。

## 参与课程贡献。

你可以建设对于 difftest、NEMU 的文档，参与课程其他部分（例如上板教程）的编辑。

## Lab + 提交

需要提交包含代码、报告的 zip 压缩包

实验报告应为 pdf 格式 **或 md 格式（更好）如果你有图片，请确定图片也在 docs 目录下**

**虽然如此，但我们仍建议留一个 pdf 版本**

打包方式：在主目录下新建 `docs` 文件夹，将报告放入其中并命名为 `report.pdf` / `report.md`（图片必须也在docs下），命令行运行 `make handin`。

![image](Common/report_file_path.png)

![image](Common/make_handin_ill.png)

将会有一个 zip 文件出现在你的 `docs` 中，请**直接**提交且仅提交这个 zip 文件。

- 提交平台：Elearning

- 截止日期：

## 评分标准

评分不参考报告的长度、字数、美观程度，但是应尽量让报告清晰易读。

代码、报告抄袭将导致该次实验零分，并可能面临更严重的惩罚，请独立完成实验任务。
