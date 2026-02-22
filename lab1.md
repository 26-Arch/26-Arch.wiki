# Lab1
## Lab1 目标

要求 CPU 支持 64 位算术运算。

构建五级流水线 CPU 架构，CPU 需要支持以下指令并通过测试：

算术运算与逻辑运算：
- `addi`, `xori`, `ori`, `andi`
- `add`, `sub`, `and`, `or`, `xor`

- `addiw`, `addw`, `subw`

选做指令：
`mul`, `div`, `divu`, `rem`, `remu`, `mulw`, `divw`, `divuw`, `remw`, `remuw`

## Lab1 测试

运行 `make test-lab1`，在输出中能看到 HIT GOOD TRAP 即为测试通过

### 测试方法

请查看 [Direction 测试](Direction#测试)

## Lab1 提交

需要提交包含代码、报告的zip压缩包

实验报告应为pdf格式

打包方式：在主目录下新建 `docs` 文件夹，将报告放入其中并命名为 `report.pdf`，命令行运行 `make handin`。

![image](Common/report_file_path.png)

![image](Common/make_handin_ill.png)

将会有一个 zip 文件出现在你的 `docs` 中，请**直接**提交且仅提交这个 zip 文件。

- 提交平台：Elearning

- 截止日期：

## 评分标准

每个实验满分均为 100 分，迟交会被扣除部分分数，代码无法运行则可能被扣除大部分分数。

评分不参考报告的长度、字数、美观程度，但是应尽量让报告清晰易读。

代码、报告抄袭将导致该次实验零分，并可能面临更严重的惩罚，请独立完成实验任务。
