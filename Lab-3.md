# Lab3
## Lab3 目标

要求 CPU 支持跳转和条件跳转。

CPU 需要支持以下指令并通过测试：

`beq`, `bne`, `blt`, `bge`, `bltu`, `bgeu`, `slti`, `sltiu`, `slli`, `srli`, `srai`, `sll`, `slt`, `sltu`, `srl`, `sra`, `slliw`, `srliw`, `sraiw`, `sllw`, `srlw`, `sraw`
`auipc`, `jalr`, `jal`

你的 CPU 还需要上板测试。

## Lab3 测试

测试 Lab3 之前，首先要对 `DifftestInstrCommit`（在 core.sv）进行一处修改：

```systemverilog
     .skip    ((mem & memaddr[31] == 0)),
```

> 原因：我们将“外部设备”（如开发板上的开关、输入输出、时钟）映射到0x0000_0000~0x7FFF_FFFF的内存空间上。Difftest 无法读取到外部设备的状态，因而也就不能模拟这部分内存的数据。因此我们使 Difftest 跳过对外设内存读写指令的判断，认为这条指令执行正确了，并直接从我们的CPU中读取这条指令执行后的状态。

**WARNING** 由于 skip 会完全跳过对这条指令的判断，你必须保证 skip 是正确的（不能一直是 1），否则 Difftest 就完全失去了作用了。

运行 `make test-lab3`，在输出中能看到以下内容和 HIT GOOD TRAP 即为测试通过

![im_lab3_test_result](Labs/lab3_regular.png)

其中，it/s 代表了你的 cpu 运行的性能（假设 clock 为 25MHz）

对于实现了乘除法指令的同学，我们提供了一个含有乘除法的测试版本 `make test-lab3-extra`

![im_lab3_extra_test_result](Labs/lab3_extra.png)

你应该能看到有无乘除法状态下你的 CPU 性能的巨大差距。

### 测试方法

请查看 [测试](实验讲解#测试)

## 上板

本次 Lab 我们要求上板测试（因此本次 Lab 的时间要多一周）。

## 自己制作测试

> 本部分做了也不加分，只是为了后续方便大家自己生成测试和做扩展内容（比如 RV64V、RV64A 等等）。如果你不想做也完全没关系。

自从 Lab 3 的所有功能实现之后，你的 CPU 理论上已经是一个支持 RV64I（+M，如果你实现了乘除法）非特权指令的完整的处理器了。gcc 已经可以编译出可以在你的 CPU 上运行的程序了。你可以自己写一些 C++ 程序来测试你的 CPU 的功能和性能。

请在 https://github.com/26-Arch/testgen 找到空的测试程序模板。确保你的机器上有 `riscv64-unknown-elf-g++` 编译器。

编辑 `test.cc` 文件，编写你自己的测试程序。你可以使用任何 C++ 语言的特性来编写你的测试程序。但不能使用标准库。你需要使用 `fudan_arch.h` 中提供的函数来进行输入输出。我们提供了：

```cpp
static inline void memcpy(char *dst, const char *src, unsigned int len);
static inline void putchar(char c);
static inline void puts(const char *s);
template <typename T>
static inline void put_i(T x);
static inline unsigned long long uptime_us();
```

运行 `make` 以编译测试程序，生成的可执行文件为一个带 extra 的 rv64im 版本和一个不带 extra 的 rv64i 版本的 bin。你可以将它们放到 difftest 运行。记得修改你 cpu 仓库的 Makefile。（仿照 test-lab1 之类的写即可）。

如果你后续实现了更多扩展指令（比如 RV64V、RV64A 等等），你也可以修改 Makefile 让 gcc 生成包含这些扩展指令的测试程序。

## Lab3 提交

需要提交包含代码、报告的zip压缩包

实验报告应为pdf格式

你的报告当中应该包含 Vivado 上板的输出。

打包方式：在主目录下新建 `docs` 文件夹，将报告放入其中并命名为 `report.pdf`，命令行运行 `make handin`。

![image](Common/report_file_path.png)

![image](Common/make_handin_ill.png)

将会有一个 zip 文件出现在你的 `docs` 中，请**直接**提交且仅提交这个 zip 文件。

- 提交平台：Elearning

- 截止日期：4 月 21 日 23:59

## 评分标准

每个实验满分均为 100 分，迟交会被扣除部分分数，代码无法运行则可能被扣除大部分分数。

评分不参考报告的长度、字数、美观程度，但是应尽量让报告清晰易读。

代码、报告抄袭将导致该次实验零分，并可能面临更严重的惩罚，请独立完成实验任务。
