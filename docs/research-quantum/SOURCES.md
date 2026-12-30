# 第一轮文献与项目资产复核

整理　**Le Cao**　·　[首页](../../README.md) · [总索引](../README.md) · [素数分拆、量子方法与筛法](../contents/research-quantum.md)

2026-12-16 · [研究索引](README.md)

本页记录读到的具体命题及使用边界。文献部分按原论文或教材定位。项目笔记为纸面论证，使用它们的步骤在本目录重新推导。只作背景比较的长篇构造列出核对点，不宣称已重审每个外部输入。

## 1. 量子算法和信息论

| 原文 | 本轮取用的内容 | 算术上仍需支付的代价 |
| --- | --- | --- |
| Latorre、Sierra，[Quantum Computation of Prime Number Functions](https://arxiv.org/pdf/1302.6245#page=3)，第 III 节式 (11) | 两个奇素数寄存器相加，和值的分布含表示数 | 制备已用到素性判定。把某个和值写进测量空间不保证它有正质量 |
| García-Martín、Ribas、Carrazza、Latorre、Sierra，[The Prime state and its quantum relatives](https://arxiv.org/pdf/2005.02422)，傅里叶变换与关联部分 | 素数态的傅里叶峰和同余信息，功率谱与差相关的联系 | 指定和值依赖卷积而非差相关。文献的数值熵规律没有用作证明 |
| Brassard、Høyer、Mosca、Tapp，[Quantum Amplitude Amplification and Estimation](https://arxiv.org/pdf/quant-ph/0005055#page=8)，定理 3 与[定理 12](https://arxiv.org/pdf/quant-ph/0005055#page=19) | 未知成功率的振幅放大。振幅估计取参数 1 时成功概率至少 $8/\pi^2$，振幅估计的概率误差界为 $2\pi\sqrt{a(1-a)}/M+\pi^2/M^2$ | 可重复相干调用制备和逆制备。不能用单份样本假装可以反射 |
| Beals、Buhrman、Cleve、Mosca、de Wolf，[Quantum Lower Bounds by Polynomials](https://arxiv.org/pdf/quant-ph/9802049#page=5)，引理 4.1、4.2、6.3 | 查询 $T$ 次后振幅次数至多 $T$，概率至多 $2T$。用奇偶性给出下界 | [查询篇](QUERIES.md)先证明每个模数回答只涉及一个独立位。未经这个步骤，读一次大整数可能非线性地涉及许多位 |
| Lin、Tong，[Optimal polynomial based quantum eigenstate filtering with application to solving quantum linear systems](https://arxiv.org/pdf/1910.14596#page=30)，引理 2、定理 3、附录 E | 已知隔离谱点时优化通带归一化与其余谱上的最大误差 | [筛权篇](FILTERS.md)改成有限单侧问题。先确认展开后的各个模数是否有算术估计 |
| Watrous，[The Theory of Quantum Information](https://cs.uwaterloo.ca/~watrous/TQI/)，[第 3 章定理 3.4](https://cs.uwaterloo.ca/~watrous/TQI/TQI.3.pdf#page=5) | 二元态判别和迹范数概率解释 | 最优两态测量可以依赖两态。无配对替代态遍历整个集合时另需统一测量 |
| Gilyén、Su、Low、Wiebe，[Quantum singular value transformation and beyond](https://arxiv.org/pdf/1806.01838)，特别是推论 18 与定理 56 | 通过块编码把受约束的多项式作用于奇异值或特征值 | 本轮只借用谱过滤结构，没有给算术观测构造免费块编码。多项式次数的奇偶约束与 Liouville 奇偶性成因不同 |
| Bun、Thaler，[Approximate Degree in Classical and Quantum Computing](https://people.cs.georgetown.edu/jthaler/adegFnT.pdf#page=32)，第 6 节定理 28 | 对偶函数与所有低次项正交，按绝对和归一化 | [观测篇](OBSERVATIONS.md)改用实际可读函数张成的空间。[稀疏模数篇](SPARSE-MODULI.md)另证可由单位整数行实现 |
| Bennett、Bernstein、Brassard、Vazirani，[Strengths and Weaknesses of Quantum Computing](https://arxiv.org/pdf/quant-ph/9701001#page=7)，定义与定理 3.3 | 每个地址承载的查询幅度，逐次替换酉操作 | 只翻一组的下界不足以达到全部合法输入的最坏情形 |
| Ambainis，[Quantum lower bounds by quantum arguments](https://arxiv.org/pdf/quant-ph/0002066#page=9)，定理 6 | 按地址分别控制两侧的相邻输入数量，可处理有限字母表 | [查询篇第 5 节](QUERIES.md)将合数行和可选素数分开，分别估计两种地址的贡献 |

## 2. 解析数论与筛法

* [Kumchev，Distribution of primes，定理 2、3](https://tigerweb.towson.edu/akumchev/distributionofprimesnotes.pdf#page=10)分别提供小模数统一素数定理及平均分布界。[Vaughan 的经典估计推导](https://www.math.columbia.edu/~avizeff/additive/talk_17.pdf#page=7)用于 [真端点篇](PRIME-ENDPOINTS.md)的限定区间二元圆法。[Mertens 定理 19](https://personal.science.psu.edu/rcv4/571s25/Class571-01.pdf#page=109)用于固定或变窄的素数指数区间。这些输入均未要求 RH。
* Matomäki、Zuniga-Alterman，[Weighted sieves with switching](https://www.cambridge.org/core/services/aop-cambridge-core/content/view/986429394BA969687D48224E177E2F1C/S0305004125000258a.pdf/weighted_sieves_with_switching.pdf#page=5)，定义 2.4、引理 2.5。检查了局部密度、分布水平和 $s>2$ 的顺序。只据此给筛后总量下界。
* Ford、Maynard，[On the theory of prime-producing sieves](https://arxiv.org/pdf/2407.14368#page=3)，第 2.1 节定理 2.1。在其 Type I、Type II 及辅助条件下，有不足以保证素数质量的范围。本文的未知量是一个单位权子集，数据逐模数精确给出，未校验那些反例的 Type II 范数，也不把两种最优性等同。
* Lichtman，[Primes in arithmetic progressions to large moduli, and Goldbach beyond the square-root barrier](https://arxiv.org/pdf/2309.08522#page=3)，定义 1.4、推论 1.5 及 Goldbach 上界部分。超平方根分布利用权的分解结构。由 $d\le N^{2/3}$ 或可用模数个数少，推不出本轮筛后权具备该结构。
* Assing、Blomer、Li，[Uniform Titchmarsh divisor problems](https://arxiv.org/pdf/2005.13915)，引言中的一致移位问题。普通约数函数的卷积估计启发了互补约数分拆。这里还要预筛余因子，并保留指定半边的符号，本文没有调用该论文填补此缺口。
* Hughes，[Two-point Chowla and multiplicative functions at shifted primes](https://arxiv.org/pdf/2612.15815#page=2)，预印本定理 3、7。只核对陈述和量词，未采用为外部定理。固定正斜率、固定移位以及误差尺度在[相位篇第 5 节](PHASES.md)逐项比较。

文献检索还涉及联合事件概率的上界。可比较 Hunter 的 [An upper bound for the probability of a union](https://www.cambridge.org/core/journals/journal-of-applied-probability/article/abs/an-upper-bound-for-the-probability-of-a-union/092D711504BA968EF0D1D903A2685D60)。事件交集可以修正一阶并集上界，但在本问题中同一对事件同时发生意味着必须看相应最小公倍数或提供独立证据。这里没有对本轮各定理作全面优先权检索。

## 3. 已有资产的复核点

| 资产 | 本轮独立检查或比较的部分 |
| --- | --- |
| [反射染色](../worklog/2026-12-13-reflection-entropy.md)、[全尺度](../assets/ALL-SCALES.md)、[单端抽样](../assets/ONE-ENDPOINT.md)、[双侧窗口](../assets/TWO-SIDED-WINDOWS.md) | 固定窗期望中一对的贡献是两端权差的平方，中心点固定清零另计。按权重抽一端使对角和增加 $2P$，同组负交叉项消失，跨组期望不变。全尺度的改进常数未作本轮定理前提 |
| [孤立缺口](../assets/ISOLATED-EXCEPTIONS.md)、[线性检验](../assets/PRIME-LINEAR-TESTS.md)、[分块扰动](../assets/PRIME-BLOCK-PERTURBATIONS.md) | 一个固定和值的无序对不共端点，删除的最小点数等于无序对数。分块扰动则保留全部无权配对。四段位置条件 $i\le k$ 只留下一个非零矩形，两个次序共 $2s_Ym_h^2$。不能把权重变动与删点混用 |
| [有限上界筛](../assets/SIEVE-OVERLAP.md)、[因子容量](../assets/FACTOR-COVER-COST.md)、[重数奇偶](../assets/ROUGH-PARITY.md) | 重证所用的两禁类上界和 $C_4$ 估计，检查 $p$ 等于筛素数的例外及分母的局部碰撞。下筛先固定 $\varepsilon$。原计数中两素数幂的交集用最小公倍数 |
| [见证匹配](../assets/FACTOR-MATCHING.md)、[整数流](../assets/REFLECTED-FACTOR-FLOWS.md) | Hall 复制需求前先算顶点度，原匹配以已知合数为前提。流取整沿非整数边组成的无向圈调节，实际整数不可重复分配。本轮真三因子只用同段逐底数分配，四因子网络未作前提 |
| [平方根截断](../assets/HALF-DIVISORS.md)、[递推](../assets/ORDERED-DIVISORS.md)、[整批统计](../assets/DIVISOR-TOTALS.md)、[循环碰撞](../assets/CYCLE-COLLISIONS.md) | 重算所有重数型和 $\sqrt q$ 等号，核对删一个最大因子的唯一数值多重集。循环符号反演必须至少留两个可交换位置。本轮新增对有限切点及自适应模数的同时控制 |
| [真端点总表](../assets/PRIME-ENDPOINT-RESOLUTION.md)、[度数](../assets/REFLECTED-PRIME-DEGREES.md)、[三因子](../assets/PRIME-ENDPOINT-TRIPLES.md)、[四因子](../assets/PRIME-ENDPOINT-QUADS.md) | 复核固定相对宽度矩形的平均度数，补上同一段的真素数供应。三因子用逐底数替换。四因子沿用三个互补分组，引入[共同邻点估计与有界组的配平](FOUR-FACTOR-QUERIES.md)，免去对整张流受损程度的假设 |
| [反射窗](../assets/REFLECTED-WINDOWS.md)、[交替余弦](../assets/TRIANGLE-SPECTRUM.md)、[有符号能量差](../assets/SIGNED-ENERGY-GAP.md) | 对 $d=N-a-b\ge0$ 逐项计数，三角权是 $2(g_H-g_{2H})$，$g_H=\min(1,(d+1)/H)$，故末尺度系数为 1。余弦向量范数平方为 $(2N-1)/4$，交替特征值来自半整数边界。仅用能量模长会丢失相消 |
| [成对尺度](../assets/PAIRED-SCALE-BLOCKS.md)、[频段抵消](../assets/BAND-CANCELLATION-TEST.md)、[零点峰](../assets/PAIR-CORRELATION-PEAKS.md)、[配对误差转移](../assets/FOURIER-PAIR-TRANSFER.md) | 逐层 $R_H=2(U_H-U_{2H})$ 可望远镜相消。零点平移核的比值由三角不等式夹在 $\exp(\pm2\log T\,\lvert h\rvert)$ 内，未推出许多分离峰。对调制卷积的误差展开需在取上确界前有共同的系数包络，均方转移仍允许坏目标 |

## 4. 本轮期间新出现的相关记录

* [给定整除表](../assets/FIXED-DIVISOR-DATA.md)、[容量匹配](../assets/CAPACITATED-MATCHING.md)和[补查点的选择](../assets/HIDDEN-FACTOR-CUTS.md)讨论两因子图的可行区间或给定参考解后的最优补查。这里的预算以所有未知子集为最坏情况，允许三因子及更高阶。两因子图的精确性没有移植到一般超图。
* [有符号整除转移](../assets/SIGNED-DIVISOR-TRANSFER.md)、[按因子对数选权](../assets/LOG-DIVISOR-TRANSFER.md)比较两个不同偶数。本轮各开关在同一个 $N$ 上翻动，保留特定读数，不得到两个完整偶数之间的增量界。
* [同余分组的限制](../assets/RESIDUE-PAIR-OBSTRUCTION.md)是对因子顶点选权的限制。[从相邻分拆数恢复起点余数](../assets/PRIME-RESIDUE-RECOVERY.md)允许数值误差。[观测篇第 3 节](OBSERVATIONS.md)则从**同一批整数的精确类计数**恢复系数，数据方向不同。
* [反射奇偶](../assets/REFLECTION-PARITY.md)、[成对删除](../assets/PAIRED-DELETIONS.md)及[消矩](../assets/MOMENT-CORRECTIONS.md)提供了更细的替代权约束。本文只对指定覆盖矩给出精确最坏比例，不声称同时匹配对数坐标的全部低阶矩及逐窗条件。
* [两目标补查](../assets/ADAPTIVE-PRIME-QUERIES.md)在有符号的完整增量上分析剩余因子的查询比例。[分层选边](../assets/LAYERED-FLOW-LOSS.md)从边际误差控制可分配的路径数。这里的四因子证明另需同一批整数同时控制三个分组，因此用短路径和有限维配平构造可独立翻转的组。
* 同目录并行记录的[跨组联合计数](CROSS-PAIRS.md)允许一次直接读许多模数合并的统计量。这样的访问会使一个读数同时依赖许多独立位，不能套用这里的逐模数下界。本轮没有使用该并行记录的结论作为证明前提。
