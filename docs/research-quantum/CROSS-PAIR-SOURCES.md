# 联合筛权的论文核对与可迁移条件

整理　**Le Cao**　·　[首页](../../README.md) · [总索引](../README.md) · [素数分拆、量子方法与筛法](../contents/research-quantum.md)

2026-12-16 · [逐行下界](CROSS-PAIRS.md) · [相位与矩阵推导](CROSS-PAIR-METHODS.md) · [算术估计](CROSS-PAIR-ANALYSIS.md)

按原文的研究对象、输入和结论区分。列出期刊或会议的是已核对的发表记录。其余按所读预印本版本引用，不据此断言它尚未在别处发表。实验结果、理论方案和本项目推导分开。这里核对了指定论文的相关正文、定理或实验段落以及选定的引文和后续工作，未逐页重证长篇论文，也未做穷尽式引文或优先权检索。

## 1. 多变量信号处理的三个不同输入模型

1. **中国、新加坡，Jing、Wang、Yu、Zhang。** [2026 年预印本，定理 3、查询下界与定理 5](https://arxiv.org/pdf/2610.03393#page=6)。标量旋转模型先按其余变量的频率分支，共用一个变量的查询。定理 3 的多项式类含分量奇偶性和系数一范数限制，必要时先归一化。定理 5 在可交换酉算子的共同本征基上区分正、负次数及受控正逆查询。逐变量达到次数下界仍可能需要许多分支旋转。对本题，$(1-u^x)(1-v^y)$ 很短，代入整除投影后要先检查每个实际最小公倍数。
2. **英国、匈牙利，Németh 等。** [2023 年预印本，定理 3.1、第 4 节及引理 4.4](https://arxiv.org/pdf/2312.09072#page=6)。齐次交换二元情形有刻画。非齐次模型里，一个变量次数至多 1 时相应条件充分，双次数 $(2,2)$ 有显式反例，文中用可分解矩阵的系数条件排除它。反例针对所定义的乘积分解。不能拿它否定第一项带辅助寄存器和归一化的实现，也不能从本项目的点态有界推出受限电路存在。
3. **美国，Google Quantum AI 的 Low。** [2026 年预印本，定理 1.1 及第 4 节的结果概述](https://arxiv.org/pdf/2610.01125#page=9)。在多输入块编码及可指定查询顺序下，用传递函数、时钟截断和归一化分别计费。定理 1.1 有圆盘内解析收缩、在 1 的酉性、邻域延拓及增长条件。这里仅借用分项计价思想。作用在粗糙补数上的非交换投影要先能构造，不能把它的调用费认作一个已知 $F(d)$。

**从原猜想追到修订。** [Rossi、Chuang，Quantum 6, 811 (2022)](https://arxiv.org/abs/2205.06261) 的猜想 2.1 与定理 2.3 应合读日本团队 [Mori、Mizuta、Fujii，Quantum 8, 1512 (2024)](https://arxiv.org/abs/2310.00918) 的评论。后者指出证明问题并讨论修订的必要条件。再看 [Laneve、Wolf，Quantum 9, 1641 (2025)](https://arxiv.org/abs/2407.20823) 的可分解性条件和[大阪大学、理研 Ito 等，Quantum 10, 2102 (2026)](https://arxiv.org/abs/2410.02332) 对给定 Laurent 多项式对的构造性判定。指定一对多项式、只指定一个目标块和放宽辅助空间是三种不同的问题。

**实际引文链。** Jing 等的文献 [22] 和 Low 的 [NKK+23] 都列出 Németh 等。后来的 [Shen 等，2026 年预印本](https://arxiv.org/pdf/2610.08714#page=49) 以 [JWYZ26]、[Low26] 引用以上两篇，引入联合块访问下的 Schur–Agler 半正定证书，区分一般访问和行块访问。[清华 Gao、Ji，2026 年 12 月 14 日预印本](https://arxiv.org/pdf/2612.21570#page=9) 也引用这两篇，在可索引的自由厄米反射上要求对所有允许的反射元组一致收缩，给出等距补全与查询次数界。只验证一张有限算术行表上的有界性，无法推出这种一致收缩。

## 2. 拓扑实验测到了什么

4. **微软。** [Aghaee 等，InAs–Pb tetron，2026 年预印本 v2](https://arxiv.org/html/2606.03884v2) 报道以干涉电容读出的宇称切换特征时间约 20 秒，并讨论测量保真度。前作是 [InAs–Al 单次宇称测量](https://arxiv.org/abs/2401.09549)，列在该文参考文献 [61]。切换寿命、量子相干和逻辑容错是不同观测。本题要保护的是聚合前后的一个算术函数，先用同数据替换检验它是否恒定。
5. **中国团队。** Xu 等的[原文与编织序列](https://arxiv.org/html/2404.00091v1)及 [Nature Physics 发表版 (2024)](https://www.nature.com/articles/s41567-024-02529-6) 在超导处理器上实现 Fibonacci 弦网态，比较两对任意子沿不同路径编织后的融合结果。后续可比较 [Bseiso 等的最小电路设计](https://arxiv.org/abs/2407.21761)与[干涉读出 $R,F$ 矩阵元的理论方案](https://arxiv.org/abs/2610.06203)。后两者在这里按理论方案使用。
6. **Google Quantum AI。** Andersen 等的[原文与非局域读出](https://arxiv.org/html/2210.10255v2)及 [Nature 618, 264 (2023)](https://www.nature.com/articles/s41586-023-05954-4) 用图顶点缺陷编码，双编织在相应融合空间中表现为非标量变换。引用该工作的 [Lo 等，Nature 655, 591 (2026)](https://arxiv.org/abs/2601.20956) 在 $S_3$ 模型中将融合也作为计算操作。对算术，若只把同一行的整除事件改写成不同顺序，矩阵仍然交换。需要额外的行间映射或联合测量。

## 3. 两种素数编码

7. **Latorre、Sierra。** [Quantum Information and Computation 14, 577 (2014)，第 III 节式 (11)](https://arxiv.org/pdf/1302.6245#page=3) 将奇素数态相加，保留一个输入寄存器。和值的概率含有序表示数。制备已经用素性判定，振幅放大不能将零质量变成正质量。后续[素数纠缠](https://arxiv.org/abs/1403.4765)、[García-Martín 等，Quantum 4, 371 (2020)](https://arxiv.org/abs/2005.02422) 分析纠缠和傅里叶同余信号。功率谱的差相关不能替代指定和值的卷积系数。
8. **Sone、Olshanii。** [量子光学理论预印本，式 (8)–(16) 和式 (30) 后](https://arxiv.org/pdf/2610.38675#page=3) 的参考文献 [13]–[15] 正是上一项的三篇。均匀平均透射率时，对每个光子分配 $k$ 有

$$
\binom Mk\int_0^1 t^k(1-t)^{M-k}\,dt=\frac1{M+1}.
$$

因此投影成功概率换用本项目的**无序**计数为 $(2G(M)-\mathbf1_{\mathbb P}(M/2))/(M+1)$。这一步是精确的。后文对非空态、相位估计和精细加权分布另有假设，包括 Hardy–Littlewood 型输入。这里没有采用那些渐近式，更没有由成功概率公式推出必成功。

## 4. 从各地原始论文提取的检验

地域按论文所列合作机构或研究团队归类，跨国合作不重复拆分。以下仅描述实际借用的思路和适用边界。

| 方向与原文 | 对本题的检验 |
| --- | --- |
| 美国 Low、Chuang，[单变量 QSP，PRL 118 (2017)](https://arxiv.org/abs/1606.02685) 与[量子比特化，Quantum 3 (2019)](https://arxiv.org/abs/1610.06546)。加拿大 Motlagh、Wiebe，[广义 QSP，PRX Quantum 5 (2024)](https://journals.aps.org/prxquantum/abstract/10.1103/PRXQuantum.5.020368) | 先写出信号酉算子、辅助空间、读出块的归一化。允许更一般旋转会改变单变量可实现集合。不能把多项式次数的奇偶与素因子个数的奇偶等同。 |
| Gilyén、Su、Low、Wiebe，[QSVT，STOC 2019，长版定理 56](https://arxiv.org/pdf/1806.01838#page=48)。Lin、Tong，[极小极大谱过滤，Quantum 4 (2020)](https://arxiv.org/abs/1910.14596) | 块编码上变换本征值需要谱区间和归一化。已给算术行值时 $r=0$ 是孤立点，构造筛权篇的有限单侧问题可直接离散优化。是否能求得迹另算。 |
| 加拿大 Brassard 等，[振幅放大，AMS 2002，定理 3](https://arxiv.org/pdf/quant-ph/0005055#page=8)。法国、加拿大 Magniez 等，[量子行走，SIAM J. Comput. 2011，定理 3](https://arxiv.org/pdf/quant-ph/0608026#page=5) | 前者需制备、逆制备及命中判别，未知正成功率也可搜索。后者的代价依赖可逆遍历链的谱隙及非空时标记质量的下界。即使把所有行做成完全图，标记质量仍是 $G/S$。 |
| 荷兰、加拿大等 Beals 等，[布尔查询与次数](https://arxiv.org/abs/quant-ph/9802049)。荷兰 CWI 等 Arunachalam、Briët、Palazuelos，[完全有界形式，SIAM J. Comput. 2019](https://arxiv.org/abs/1711.07285)。[Briët、Escudero Gutiérrez，TQC 2022](https://arxiv.org/abs/2204.12303) | $t$ 次布尔查询的接受概率次数至多 $2t$，反向还要检查范数。后文指出早先三次到四次转换的问题并给出显式的稳健反例。不能以小次数断定有同样低成本的实现。 |
| 荷兰 Slot、Laurent，[布尔立方上的平方和层级](https://arxiv.org/abs/2011.04027)。Gribling、de Klerk、Vera，[2026 年连续立方逼近核预印本](https://arxiv.org/abs/2605.31496) | 前者用 Krawtchouk 零点分析布尔域，后者在连续立方研究系数一范数。这里的支撑是受乘积约束的离散子集。增大矩阵前须逐个列明所需的 $F([d,e])$ 或可聚合的替代量。 |
| Markov、Shi，[按树宽收缩张量网络，SIAM J. Comput. 2008](https://arxiv.org/abs/quant-ph/0511069)。德国 Schuch、Cirac、Verstraete，[矩阵乘积态构造的困难，PRL 100 (2008)](https://arxiv.org/abs/0802.3351) | 第一篇在给定电路上控制收缩复杂度。第二篇的困难实例说明简洁表示和从输入找到该表示是不同任务。本项目在因子分区间可以分离变量，仍缺反射素数权的联合估计。 |
| 以色列、美国 Arad 等，[Chebyshev 近似基态投影](https://arxiv.org/abs/1301.1162)、[可检测性引理与谱隙放大，PRB 93 (2016)](https://arxiv.org/abs/1602.01210)、[二维无挫折系统，STOC 2022](https://arxiv.org/abs/2103.02492) | 投影乘积近似共同基态依赖局部约束相容、谱隙等前提。若把素性条件设为零能量，证明共同零能态存在就是待解的兼容性问题。 |

## 5. 解析筛法为什么还需要额外输入

* [Friedlander、Iwaniec，Annals 148 (1998)](https://arxiv.org/abs/math/9811186) 引入超出通常筛公理的双线性输入，并有[特定多项式序列的应用](https://arxiv.org/abs/math/9811184)。[Ford、Maynard 的作者稿](https://arxiv.org/pdf/2407.14368#page=2) 区分 Type I、Type II 和辅助假设，同时构造相应约束下的极端序列。[信息量篇](CROSS-PAIR-DATA.md)只保持特定整除总数和线性压缩，不能自动满足后者的全部双线性估计。
* [Matomäki、Zuniga Alterman，Math. Proc. Camb. Phil. Soc. 179 (2025)](https://arxiv.org/abs/2405.19063) 的切换法要分别控制原序列和切换序列。项目[因子覆盖篇](../assets/FACTOR-COVER-COST.md)用线性下筛 $s>2$，可在固定 $0.24<1/4$ 处证明 $S\gg U_M$。单这一项还要面对 $V$ 的负号。
* [Maynard 的可分解权估计](https://arxiv.org/abs/2006.07088) 与 [Lichtman 的三重可分解权和 Goldbach 上界](https://arxiv.org/abs/2309.08522) 给出特定权下的超平方根进展。只确认 $d$ 是两个素数之积，不能推出在每一种要求的尺度划分下都有适用的卷积分解。还要核对剩余类 $M$ 的一致性和预筛。
* [Hughes，2026 年 12 月预印本，定理 3](https://arxiv.org/pdf/2612.15815#page=2) 讨论固定正斜率和固定位移的移位素数。$M-p$ 斜率为负，截距随 $M$ 增长，不能直接代入。该稿没有用作本篇的外部定理。
* 本轮的容量界直接取自[有限筛](../assets/SIEVE-OVERLAP.md)并重算筛限。素数定理、Siegel–Walfisz 和平均分布的标准背景见 [Kumchev 讲义](https://tigerweb.towson.edu/akumchev/distributionofprimesnotes.pdf)。[平均度数篇](../assets/REFLECTED-PRIME-DEGREES.md)是项目纸面引理，不能给指定例外目标的逐点误差。解析篇只把这个平均引理用于筛后三因子，未用真实分拆下界。信息量篇的真端点反例另外使用好目标已有很多真分拆。

**本轮独立推导的范围。** 两组可见底数给出的单侧权、六列替换和整数核、区间压缩、跨组积分以及单复联合量的恢复条件均见本系列各篇。它们不属于所引量子论文的原有结论。没有把量子查询加速、实验宇称寿命或态制备成功率当作 $\mathbf1_{\mathbb P}(M-cn)$ 的解析估计。

## 6. 第三轮的六种方法与适用条件

以下按所读原文核查定理输入。记 $x\asymp M$。在 $ab\in[.50,.51]\sqrt M$ 的新盒，$a,b$ 的指数分别在 $[.24,.25+O(1/L)]$、$[.25+O(1/L),.26]$ 内，$c\asymp\sqrt M$，$M-abc\asymp M$。原加权区指定的素因子指数在 $(1/3,.48]$，其余乘积在 $M^{.52}/2$ 与 $M^{2/3}$ 之间。两处剩余类均随目标移动。

1. **Buchstab 分解和陈氏切换。** 固定 $d=ab$ 后直接筛 $c$，实际模数是 $de$，连 $d$ 本身都大于 $\sqrt M/L^B$。假想有 $M^\theta$ 的任意权水平，筛到 $z$ 的参数至多 $(\theta-1/2)/.24+o(1)$，需 $\theta>.98$ 才使一维下筛函数严格为正，还没要求 $c$ 为素数。原区按指定因子固定时也有 $(\theta-1/3)/.24$ 的限制。[Matomäki–Zuniga Alterman 引理 2.5 及式 (4)、(5)](https://arxiv.org/pdf/2405.19063#page=5)明确给出零区和非零区间。切换到整个三素数乘积序列后，筛 $M-abc$ 至 $z$ 才有 $s\to25/12$，足以证明[放宽端点的式 (9)](CROSS-PAIR-SUPPLY.md)，筛到平方根仍不够。
2. **加权筛与组合筛。** [Wang、Zhu、Song 预印本定理 1.1](https://arxiv.org/pdf/2612.04863#page=2)的一类结论允许 $M=p+rq,\ r=1$ 或素数，$r\le q^{.745928}$。二次项标记 $[31/200,25/128)$，低于本题 $.24$。这些结论不能强迫一个指定三素数子盒有真反射。本文直接使用四因子覆盖 $\sum(.26-\log_M\ell)_+/.04$，余模数不超过 $M^\nu/\ell$。Rosser 权和有符号余项形式见 [Suzuki 第 6 节和第 14 节](https://www.suzuyu1729.com/notes/NagoyaSeminar2022/RosserIwaniec.pdf#page=98)。
3. **色散和 Kloosterman 和。** [Lichtman 定理 1.7](https://arxiv.org/pdf/2309.08522#page=4)的大剩余类版本有 $(5-\theta)/8-\epsilon$，仍须三重良分解。取三个上限都为 $Q^{1/3}$ 即知权支撑的每个素因子不能超过 $Q^{1/3}$。直接放入 $a,b\ge M^{.24}$ 的模数，$Q\le M^{5/8}$ 时不合格。换到乘积序列、把三重分解施于反射合数的小约数表，才可用其[命题 3.1](https://arxiv.org/pdf/2309.08522#page=9)，详见[本轮核查](CROSS-PAIR-DISPERSION.md)。[Pascadi 近期预印本定理 1.1、5.2](https://arxiv.org/pdf/2611.34917#page=48)对平衡逆元指数和的首个结果须 $|a|\ll N^{4/3}$，$N\asymp\sqrt M$ 时频率直接取 $M$ 超出范围。卷积定理还须 $|a|\le x/12$ 和 $Q\le x^{207/389-\epsilon}N^{-468/389}$ 等三个限制。原乘积最短独立素数列已有 $N\ge M^{.24}/2$，仅这个上限已低于平方根。换频率或再分解后须重新检验。
4. **Vaughan 与 Heath-Brown。** [最大端点 BV](https://personal.science.psu.edu/rcv4/Bombieri.pdf#page=3)允许不同模数取不同剩余类，误差中有 $x^{1/2}Q\log^6(xQ)$。本项目 [Vaughan 展开](CROSS-PAIR-BILINEAR.md)合并后的实际指数 $.48+2/125=.496$ 可以使用。[Heath-Brown 原论文引理 1](https://www.cambridge.org/core/services/aop-cambridge-core/content/view/D6C21FF61C1489E5856AA5ED276CB0A9/S0008414X00033307a.pdf/div-class-title-prime-numbers-in-short-intervals-and-a-generalized-vaughan-identity-div.pdf#page=3)在截断 $M^{1/k}$ 展开更多乘积，不能保证每项都有足够短的已知因子。[Ford–Maynard 的 Type II 假设](https://arxiv.org/pdf/2407.14368#page=2)要求整个给定指数段上对两列约数有界系数成立。只证明选定系数的 Type I 消去不提供它。
5. **平方根模数切换。** [Maynard 的已发表论文](https://doi.org/10.1090/memo/1543)中[定理 1.1](https://arxiv.org/pdf/2006.07088#page=2)用三重良分解，固定剩余类。[Pascadi 定理 1.3](https://arxiv.org/pdf/2505.00653#page=2)的 $5/8$ 有同类条件，线性上权为 $3/5$，其[第 4 页附注](https://arxiv.org/pdf/2505.00653#page=4)讨论大剩余的额外谱输入。[Runbo Li 预印本定理 1.1](https://arxiv.org/pdf/2611.29075#page=2)也固定非零剩余类。第 I 档要求 $Q_1^7 Q_2^{12}\le x^{4-\epsilon}$，两段各约 $x^{1/4}$ 时不成立。第 IV 档可让较短坐标满足 $Q_2\le x^{1/4-\epsilon}$、$Q_1^6Q_2\le x^{2-\epsilon}$，但须两列可分离且常数依赖固定剩余类。把 $M$ 对每个模数分别取最小代表不会给出统一固定整数。将 $ab$ 换成互补数 $c$ 还要保留 $ab$ 的乘积类型。[Akeno 预印本定理 1.1](https://arxiv.org/pdf/2606.29559#page=3)对分拆本身给 $<1/6$ 的水平，保留目标例外集。
6. **互补约数匹配与容量。** [几何方向原证书](../research-geometry/SEPARATION.md)使用点容量和单位边容量。扣掉 $q>dD$ 的必未匹配部分后，[供给篇式 (6)–(8)](CROSS-PAIR-SUPPLY.md)给精确的剩余分类。只算外包图可以得到下界。精确图需要反射素性判定，不能把它计为零算术成本。判定全部子集的障碍另见[预设区间的定量交换](CROSS-PAIR-MODULUS.md)。

乘积盒的平方根平均分布另用 [Motohashi 定理 1](https://www.jstage.jst.go.jp/article/pjab1945/52/6/52_6_273/_pdf)的卷积思路及[乘法大筛定理 2](https://users.renyi.hu/~gharcos/large_sieve.pdf)，具体移动端点和权重见[项目证明](PHASE-SIEVE.md)。[同余障碍篇](CROSS-PAIR-PARITY.md)使用 [Granville–Shao 已发表定理 1.1(b)](https://doi.org/10.1017/fms.2018.14)，其中平均中心、最大端点和非单位剩余类的处理逐项另证。以上新推论均为本项目纸面研究。
