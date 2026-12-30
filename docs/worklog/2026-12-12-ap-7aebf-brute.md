# 偶模数 von Mangoldt 误差界的计算穷举

整理　**Le Cao**　·　[首页](../../README.md) · [总索引](../README.md) · [推导、计算与复核记录](README.md)

*阶段记录。结论以当时的输入、参数和核验范围为限。*

## 2026-12-13 备选归约与缺失前提

[公开目录](https://www.goldbach.tech/api/catalogue-status?view=compact)版本 原版本 尚未将本题标为已证。下文两轮数值穷举均覆盖完整区间，Lean 全范围检查超时。另可参考[奇模数的四项归约](https://github.com/CGandGameEngineLearner/goldbach-proofs/blob/c6a5a42cd0b842eec733443a0beacaa839792dba/lean/Conjectures/Cuts/Cuta91b6fe5fcedab18cbfc351c.lean)，逐项核对所需条件。

设 $q=2m$，则 $m$ 为奇数且 $3\le m\le 51$。因 $(a,2m)=1$，模 $2m$ 的该剩余类恰是模 $m$ 对应剩余类中的奇数部分。偶数中仅有 2 的正整数次幂可能贡献权重，全体贡献至多 $\lfloor\log_2 x\rfloor\log 2\le\log x$。又有 $\varphi(2m)=\varphi(m)$，因此奇模数上的 $4\sqrt x$ 界加上这项余量就足以推出本题。

| 所需范围 | 奇合数 $m$ | 奇素数 $m$ |
| --- | --- | --- |
| $x=10^{11}$ | [第 117 题](../candidates-2026-12-06.md#task-117)，已证 | [第 118 题](../candidates-2026-12-06.md#task-118)，已证 |
| $10^{11}<x\le10^{12}$ | [第 1 题](../candidates-2026-12-06.md#task-1)，已证 | [第 165 题](../candidates-2026-12-06.md#task-165)，未标已证 |

这条路线仍缺 `L-goldbach-cut-6f9c96a742cea02671ada649` 或覆盖相同范围的估计。第 117、118 题只需取其右端点。历史序号沿用 12 月 6 日快照。

可参考 [`split_odd_part`](https://github.com/CGandGameEngineLearner/goldbach-proofs/blob/c6a5a42cd0b842eec733443a0beacaa839792dba/lean/Conjectures/Cuts/Task3682c2ccd12c2f4d70ac58f2.lean#L261) 和 [`ModSixEvenLayer.even_part_le`](https://github.com/CGandGameEngineLearner/goldbach-proofs/blob/c6a5a42cd0b842eec733443a0beacaa839792dba/lean/Conjectures/Cuts/Task53fc5fe67fa7bf4961ca015c.lean#L5851)。前一文件的 `power_sum_le` 要求 $x\le10^{11}$，不能直接覆盖上半段。此次只核对了定理声明与区间，尚未验证组合导入或编译这条归约。

## 范围与结论

2026 年 12 月 12 日通过研究台 `prepare` 确认冻结命题 `L-goldbach-cut-7aebf8488cf942446345e284`。题面要求对 $3\le q\le105$、$q\equiv2\pmod4$、$0\le a<q$、$(a,q)=1$ 以及 $10^{11}\le x\le10^{12}$ 的整数验证

$$
\left|\psi(x;q,a)-\frac{x}{\varphi(q)}\right|\le4\sqrt{x}+\log x.
$$

两次计算环境计算覆盖了全部 25 个模数、542 个既约剩余类和整个闭区间。第二次得到更强的统一误差界 $4\sqrt{x}-1{,}001{,}744$。

Bennett、Martin、O’Bryant 和 Rechnitzer 的定理 1.9 也直接涵盖本题。按式 (1.18)，本题每个 $q=2m$ 都满足 $x_2(q)=x_2(m)\ge10^{13}$，其中 $m$ 为 3 至 51 的奇数。在定理中取 $y=x$，即得更强的 $1.745\sqrt{x}$ 界。本轮完成了独立穷举复现。研究台的冻结 Lean 文件尚未形式化通过，未提交源码包。 [论文定理 1.9 与式 (1.18)](https://personal.math.ubc.ca/~bennett/BeMaObRe-IJM-2018.pdf#page=8)

## 区间覆盖

`sieve.c` 使用奇数分段埃拉托斯特尼筛。模 $q=2m$ 的既约剩余类只包含奇数，奇数 $n$ 满足 $n\equiv a\pmod{2m}$ 当且仅当 $n\equiv a\pmod m$，且 $\varphi(2m)=\varphi(m)$。枚举奇素数和指数至少为 2 的奇素数幂，给 $p^k$ 分配权重 $\log p$。每片拥有 $(s,e]$，从 0 开始的前缀亦完整筛出，因此从 $10^{11}$ 开始核对网格时已有累计和。

对每个网格闭区间 $[L,R]$，记其剩余类的精确加权和为 $F$。对任意 $L\le x\le R$，下侧偏差 $x/\varphi(q)-F(x)$ 至多为 $R/\varphi(q)-F(L)$，上侧偏差 $F(x)-x/\varphi(q)$ 至多为 $F(R)-L/\varphi(q)$。程序用向外取整给这两项求上界，再减去 $4\lfloor\sqrt L\rfloor$。分片保存局部极值，`audit.py` 按数轴顺序补回前缀加权和及主项，分别取全局最差值。两轮均得到严格为负的结果。平方根用整数乘积核正，右端点也由闭区间覆盖。

### 对数定点余量

定点比例 $S=2^{24}$，尾数桶数 $B=2^{18}$。对 $1\le a/b\le2$，令 $z=(a-b)/(a+b)\in[0,1/3]$。计算 $2\sum_{j=0}^{19}z^{2j+1}/(2j+1)$ 时每一步向下取整到 $2^{-64}$。递推乘 $z^2$，故各奇次幂的误差小于 $9/8$ 个 $2^{-64}$ 单位。各项再除以奇数分母并取整，合计误差小于 85 个单位。截断尾项至多为 $2(1/3)^{41}/(41(1-1/9))$，小于一个单位。取整到 $S$ 的尺度后，每个表项向下误差小于 $1/S+128/2^{64}$。

任意底数素数 $p\le10^{12}$ 写成 $2^e u$，其中 $e\le39$、$1\le u<2$。将 $u$ 向下压到桶左端点引入至多 $1/B$ 的对数误差。查表取得的整数权重 $w$ 因此满足 $w\le S\log p\le w+105$。每片上侧估计以该片终点以前的全部奇素数及高次奇素数幂数量乘 105，给每个剩余类提供安全余量。下侧直接使用 $w$。全部比较在整数上完成。

## 验证

试跑对照独立试除法、55 位精度对数、五组分片内的所有余数类和网格极值。拆分跨筛块的样例后重算并核对计数和加权和。另用 $10^7$ 至 $2\cdot10^7$ 的样例重开程序，完整复用两片检查点。

| 批次 | 网格宽度 | 网格区间数 | 下侧最小保守余量 | 上侧最小保守余量 | 墙钟时间 |
| --- | ---: | ---: | ---: | ---: | ---: |
| 首轮 | 100,000 | 9,000,000 | 1,027,336.837850 | 986,956.887869 | 20.32 秒 |
| 复算 | 40,000 | 22,500,000 | 1,028,704.618317 | 1,001,744.538325 | 20.06 秒 |

两轮成功退出。复算最紧上侧区间为 $(q,a)=(10,1)$、左端点 $101{,}594{,}280{,}000$，最紧下侧区间为 $(98,59)$、左端点 $100{,}083{,}560{,}000$。两轮均枚举 37,607,912,017 个奇素数和 80,032 个高次奇素数幂。将 2 加回素数计数，得到已知的 $\pi(10^{12})$。独立汇总脚本检查 2,563 片的连续性和哈希，两套分片所得 542 个定点加权总和逐项一致，记录见 `logs/compare.log`。随后用 `--verify` 从全部检查点重建两轮结论，复现所有汇总值，日志为 `logs/full-verify.log` 和 `logs/recheck-verify.log`。

研究台开工报备为租约 `26839`。计算与项目脚本未依赖研究台后续接口。

## Lean 全范围候选与有限核验

候选提交为 原版本，包含冻结入口 `lean/Conjectures/Cuts/Task7aebf8488cf942446345e284.lean`、6 个公共模块和 25 个独立模数模块。入口的命题保留官方 `prepare` 的类型。每个模数模块用 `decide +kernel` 核验从 1 开始到 $10^{12}$ 的计算，再由公共正确性定理推出所有要求点上的 $4\sqrt{x}$ 界。候选源码没有占位符和新增公理，完整内核核验结果见下文。

公共模块复用第 99 题分文件提交 原版本 的筛法和定点算术。判据的系数改为 4，候选直接检查模数 $6,10,\ldots,102$。`runBlocks` 用平衡递归安排物理分段，在分段之间传递既约类的累计上下界。`checkpoint_extend` 可从一条经核验的分段状态等式接续已闭合的端点证明。[第 99 题检查器与正确性记录](2026-12-07-task-99-block-moments.md)

工具链来自 `guest-math:20261211.1` 的 OCI 归档，解到本任务的 `rootfs/`。Lean 为 4.36.0（原版本），Mathlib 为 原版本。

| --- | --- | --- |
| 6 个公共模块与精确冻结命题的条件归约 | 编译通过。条件归约显式接收各模数检查为真的前提，公理仅有 `propext`、`Classical.choice`、`Quot.sound` | `logs/Count-final.log`、`logs/wrapper.log` |
| 25 个模数，闭区间 $2\le x\le4$ | 同一入口和各模数模块的缩小版通过内核，公理清单同上 | `logs/tiny-entry.log` |
| $q=6$ 的分段重开测试 | 首个 Lean 进程核验到 33，第二个导入端点并续验到 65，通过后推出所有既约剩余类在 $2\le x\le65$ 的界 | `checkpoints/First.olean`、`checkpoints/Resume.olean`、`logs/checkpoint-Resume.log` |
| $q=6,10,102$ 的 Lean 普通执行到 $10^6$ | 布尔检查器均返回 `true`，合计 5.50 秒，峰值 RSS 474,080 KiB | `logs/runtime.log`、`logs/runtime.time` |
| $q=6$ 的整段内核试跑到 8,192 | 8,192 MiB 档触发 `(kernel) excessive memory consumption detected` | `logs/probe-q6.log` |
| $q=6,10,102$ 的正式上限 $10^{12}$ | 各在 120 秒超时，峰值 RSS 约 36.4–36.7 GiB | `logs/full-6.time`、`logs/full-10.time`、`logs/full-102.time` |

单独加大内存测试使用 `-M210000`，作业总内存限制 `MemoryMax=226G`、不使用交换空间、在逻辑核 0 至 119 上运行。$q=6$ 的全范围检查于 270.12 秒超时，退出码为 124。 记录峰值 RSS 为 83,325,768 KiB，约 79.5 GiB。日志见 `logs/full-6-large.log` 和 `logs/full-6-large.time`。本轮两次新报备均因研究台返回 `503 maintenance` 未建立租约。候选提交留在本地，尚未向研究台提交。
