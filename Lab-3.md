# Lab3
## Lab3 目标

要求 CPU 支持跳转和条件跳转。

CPU 需要支持以下指令并通过测试：

`beq`, `bne`, `blt`, `bge`, `bltu`, `bgeu`, `slti`, `sltiu`, `slli`, `srli`, `srai`, `sll`, `slt`, `sltu`, `srl`, `sra`, `slliw`, `srliw`, `sraiw`, `sllw`, `srlw`, `sraw`
`auipc`, `jalr`, `jal`

## Lab3 测试

测试 Lab3 之前，首先要对 `DifftestInstrCommit`（在 core.sv）进行一处修改：

```systemverilog
     .skip    ((mem & memaddr[31] == 0)),
```

> 原因：我们将“外部设备”（如开发板上的开关、输入输出、时钟）映射到0x0000_0000~0x7FFF_FFFF的内存空间上。Difftest 无法读取到外部设备的状态，因而也就不能模拟这部分内存的数据。因此我们使 Difftest 跳过对外设内存读写指令的判断，认为这条指令执行正确了，并直接从我们的CPU中读取这条指令执行后的状态。

**WARNING** 由于 skip 会完全跳过对这条指令的判断，你必须保证 skip 是正确的（不能一直是 1），否则 Difftest 就完全失去了作用了。

运行 `make test-lab3`，在输出中能看到 HIT GOOD TRAP 即为测试通过

对于实现了乘除法指令的同学，我们提供了一个含有乘除法的测试版本 `make test-lab3-extra`

### 测试方法

请查看 [测试](实验讲解#测试)

## Lab3 提交

需要提交包含代码、报告的zip压缩包

实验报告应为pdf格式

打包方式：在主目录下新建 `docs` 文件夹，将报告放入其中并命名为 `report.pdf`，命令行运行 `make handin`。

![image](Common/report_file_path.png)

![image](Common/make_handin_ill.png)

将会有一个 zip 文件出现在你的 `docs` 中，请**直接**提交且仅提交这个 zip 文件。

- 提交平台：Elearning

- 截止日期：4 月 14 日 23:59

## 评分标准

每个实验满分均为 100 分，迟交会被扣除部分分数，代码无法运行则可能被扣除大部分分数。

评分不参考报告的长度、字数、美观程度，但是应尽量让报告清晰易读。

代码、报告抄袭将导致该次实验零分，并可能面临更严重的惩罚，请独立完成实验任务。
