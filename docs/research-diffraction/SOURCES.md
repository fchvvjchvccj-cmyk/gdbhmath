# 文献核对与迁移范围

整理　**Le Cao**　·　[首页](../../README.md) · [总索引](../README.md) · [衍射、频谱与临界距离](../contents/research-diffraction.md)

2026-12-16 · [研究入口](README.md)。编号按链接版本。标为“摘要”的只用作检索线索，不据此引用证明。预印本按所见稿件记录，不判断发表优先权。A 表示在原假设下有证明的文献结果，数值散射图属 E，带未证数论假设的推论属 D。

## 1. 先分清三种素数衍射

| 原文与位置 | 实际观测和限制 |
|---|---|
| [Zhang、Martelli、Torquato，The structure factor of primes](https://arxiv.org/pdf/1801.01541)，摘要及有限区间散射图 | E。对区间内素数作数值研究，提出有理位置尖峰及弥散背景的图景。峰高推测不提供一个指定和值的相位。 |
| [Torquato、Zhang、de Courcy-Ireland，Hidden Multiscale Order](https://arxiv.org/pdf/1804.06279#page=19)，§4 式 (4.1)–(4.2) 后的讨论、§5 | D。文中讨论的测试函数极限与素数对的 Hardy–Littlewood 假设有关，作者也指出反向选指数测试的关系；超均匀类结论要带上其极限与归一化。 |
| [Humeniuk、Ramsey、Strungaru，定理 5.13、推论 5.14](https://arxiv.org/pdf/2406.13687#page=27) 及 [2025 年期刊版](https://www.cambridge.org/core/journals/journal-of-the-australian-mathematical-society/article/diffraction-of-the-primes-and-other-sets-of-zero-density/49B4DA0D00FD98096652B835E892AFC5) | A。对区间 van Hove 序列 $[a_n,b_n]$ 且 $\vert a_n\vert <d(b_n-a_n)$，按点数归一的自相关为 $\delta_0$，衍射为 Lebesgue 测度。固定非零差的相对质量趋零。文中区分点数和体积归一化，不能与上一行直接互换。 |

这里还有一个有限尺度上的区别。有限表中每个正奇差可以记录一个 0–1 位，但除以点数后这个系数至多 $1/|A|$。逐个固定差的弱极限会删去这条信息，有限强度反演仍能用它找回所有位置。[奇差参考点](HOMOMETRIC.md)给出证明。超均匀性、纯点谱或连续谱只在先说明窗口、归一化及极限次序后才有可比较的含义。

## 2. Patterson 函数、同衍射与高阶重构

| 资料 | 核对结果和本文取舍 |
|---|---|
| [Grimm、Baake，Homometric Point Sets and Inverse Problems](https://arxiv.org/abs/0808.0094)；[Averkov、Langfeld，命题 1.1](https://arxiv.org/pdf/1412.7676#page=3) | 自相关记录有向差重数。有限直和 $S\oplus T$ 反射一个因子可保模长。是否整组镜像取决于因子对称性。 |
| [Bolker 等，Prouhet–Tarry–Escott 与 Thue–Morse](https://arxiv.org/pdf/1304.6756)；[Green、Tao，定理 1.1](https://arxiv.org/pdf/math/0404188#page=2) | 旧例用生成多项式消去有限阶矩，再放进任意长素数等差数列。本轮定理 2 用素数定理、加法计数和编码替代，取得按 $N$ 定量的预算。 |
| [Deng、Moody，二点与三点关联](https://arxiv.org/abs/0901.4381)，摘要 | 实内部空间的模型集有到平移与零密度改动的结论，混合有限循环内部空间存在反例。有限目标对零密度改动也可能敏感。 |
| [Jaming、Kolountzakis，定理 3.1](https://arxiv.org/pdf/math/0207051#page=12)；[Keleti、Kolountzakis，§1、推论 1.1、定理 2.1](https://arxiv.org/pdf/math/0603415#page=4) | 前者包含奇素数幂上集合的三点恢复。后者指出旧文不同素数乘积情形的错误并分类。全体子集都能由 3-deck 确定到平移的阶为奇素数幂、至多三个奇素数的乘积或 $2,4,6,8,10$。这不等于一个三点频率读数即可恢复。 |
| [Levinson、Markel，Binary Discrete Fourier Transform，定理 1](https://arxiv.org/pdf/2011.10130#page=4)；[Conrad，Cyclotomic Extensions](https://kconrad.math.uconn.edu/math5211s13/handouts/cyclotomic.pdf) | 素数长度、已知重量的二进制向量由第一非零频率的复 DFT 值确定，论文区分唯一性和数值稳定性。本文单个三次不变量的论证还用到 $\sigma_{-2}$ 与单位根的阶。 |
| [Bendory、Edidin、Gonzalez，Finite alphabet phase retrieval](https://arxiv.org/abs/2301.10647)，摘要；[Edidin、Katz，定理 2.6](https://arxiv.org/pdf/2408.09599#page=5) | 前者讨论一般位置字母参数和差集，后者讨论二面体群标准表示的泛型轨道以及一至三阶张量。均不能用泛型性覆盖每个 0–1 向量。本轮实对角值加模长的证明只用共轭二选一。 |

## 3. 双谱、同步、成像和光子计数

| 原文与位置 | 可取的数学结构 | 还要付的代价 |
|---|---|---|
| [Bendory 等，命题 II.1–II.3](https://arxiv.org/pdf/1705.00641#page=4) | II.1 为 $N\ge5$、相应连续频带支撑，复信号 $K\ge(N+1)/2$，实信号双侧频带 $N/3\le K\le(N-1)/2$；II.2 给非消失谱的局部稳定 | 精度阈值和 Lipschitz 常数依赖信号，原始全矩阵的 Frobenius 扰动不能当成本篇两组归一化角误差。 |
| [Mataigne 等，NeurIPS 2024，定理 4.1–4.3](https://proceedings.neurips.cc/paper_files/paper/2024/file/d1a1e8713fcd5626656553c82f7c3b26-Paper-Conference.pdf#page=5)；[Mathe 等 2026 实现稿](https://arxiv.org/abs/2605.07270)，后者摘要 | 有限交换群、各 Fourier 分量非零时，选择 $\vert G\vert $ 个双谱系数精确反演已有先例 | 因而线性数量的无噪声反演不能当成本轮独创。这里另外给一致角误差、全候选均方界和目标权负载界。 |
| [Chen、Zehni、Zhao，谱算法](https://arxiv.org/abs/1802.10493)；[Bendory、Mickelin、Singer，稀疏 MRA](https://arxiv.org/abs/2109.11656)，摘要 | 从带噪平移副本估计不变量，区分样本数和计算代价 | 一张表上取若干确定频率和独立信号副本数是两种成本。 |
| [Singer，角同步](https://arxiv.org/abs/0905.3174)；[Alexeev 等，偏振与相位恢复，§3、定理 6.3](https://arxiv.org/pdf/1210.7752#page=16)；[Alon、Roichman，定理 1](https://web.math.princeton.edu/~nalon/PDFS/exp1.pdf) | 相对角、连接拉普拉斯、随机 Cayley 图的扩展性 | 双谱边还含未知 $z_s$。本文条件方差证明保留该项，另给“差一个负号”的反例，随机步长常数用 Hoeffding 自行推导。 |
| [Malvimat、Wucknitz、Saha，式 (13)–(14)](https://arxiv.org/pdf/1304.3391#page=4)；[Peard、Ayyer、Chapman，补充材料 S1.12 前后](https://arxiv.org/pdf/2210.03793#page=21) | 特定光场下三探测器重合扣去低阶项只得三点积的两倍实部。后续重建仍需考虑相位斜坡和符号翻转 | 绝对位置、镜像、计数噪声各需处理。真实光场模型不能直接视作可算出的复算术读数。 |
| [Bojer 等，高阶光子关联](https://arxiv.org/abs/2312.12168)；[Liu 等，2026 闭合相位联合测量](https://arxiv.org/abs/2610.06786)，摘要 | 前者复查量子光场中的三阶相位与更高阶补充。后者研究多光子联合测量降低光子数的方式 | 改进测量统计不会消除算术参考项，也未将联合测量实现作为本项目假设。 |
| [Barmherzig 等，全息参考设计，§2](https://arxiv.org/pdf/1901.06453#page=6)；[Alaifari、Yang，多窗 STFT](https://arxiv.org/abs/2410.05486)；[Bartusel，2026 双窗与不确定性](https://arxiv.org/abs/2605.31507)，后两项摘要 | 全息法以已知部分产生可分离的互相关。多窗成像利用窗模糊函数的覆盖 | 对应的算术对象是 2 的奇差、已知 Ramanujan 波以及窗口交集。只有窗计数不提供逐窗衍射，逐窗衍射也不提供跨窗相位。 |
| [García-Martín 等，素数态 §3 式 (7)](https://arxiv.org/pdf/2005.02422#page=4)；[PhaseLift](https://arxiv.org/abs/1109.4499) 与 [PhaseCut](https://arxiv.org/abs/1206.0102) | 素数态 QFT 的频率概率与平方模成正比。二次测量可用提升或半正定松弛研究 | 概率不提供加倍相位，一般的随机测量设计也不能直接替换确定的 Fourier 行。本篇不引用 SDP 精确恢复保证。 |

## 4. 解析输入

- [Fiorilli，On Vaughan’s approximation，第 2 页](https://arxiv.org/pdf/1508.07309#page=2) 明列 $F_R(n)=\sum_{r\le R}\mu(r)c_r(n)/\varphi(r)$。本文的 $G_Q$ 就是这列。原文研究算术级数内的误差一阶矩，本轮另外分析给定反射、分母任选平移以及最佳逼近能量。另见 [Goldston、Yıldırım，短约数和及二点相关](https://arxiv.org/pdf/math/0004149)，其中单个等差数列短区间二阶矩的目标下界使用 GRH。本篇基本混合项不依赖 GRH，算术篇第 2.3 节另列一项依赖 GRH 的推广。
- [Tao，解析数论讲义 3，定理 17 式 (31)](https://terrytao.wordpress.com/2015/01/10/254a-notes-3-the-large-sieve-and-the-bombieri-vinogradov-theorem/) 对 $q\le\sqrt x/\log^B x$ 的互素类偏差取类上确界再对模数求和。我们只用固定截断。非互素类、均值中心及素数幂在[参考波定理](ARITHMETIC-BISPECTRUM.md)另行处理。
- [同系列讲义 8，命题 18、24](https://terrytao.wordpress.com/2015/03/30/254a-notes-8-the-hardy-littlewood-circle-method-and-vinogradovs-theorem/) 给出 Vaughan 型大值反推小分母以及 Siegel–Walfisz 主弧式。命题 24 的误差含 $q+x|\xi|$，讲义把频率写作 $a/q+\xi/q$，迁移时须补 $q$。对数幂范围能以更高次对数节省吸收，常数无效。
- [Goldston、Ziegler Hunts、Ngotiaoco，奇异级数尾项，定理 2](https://arxiv.org/pdf/1409.2151#page=3) 研究加权尾项平方平均。本轮只用较粗的逐点绝对尾和，不能拿平均渐近代替。另参见 [Green、Tao，Selberg 筛的限制估计](https://arxiv.org/abs/math/0405581)，对高于二阶的 Fourier 范数控制不会直接给出带指定相位的二阶投影。
- [Akeno，2026，Goldbach primes 的分布水平](https://arxiv.org/pdf/2606.29559) 以几乎所有偶数为前提，涉及 $1/6$ 级别。它和本篇**单边**素数等差数列直到平方根附近的平均是不同输入。本篇没有调用该预印本。
- [Teräväinen，2026，定理 1.1](https://arxiv.org/pdf/2610.03707#page=2) 对 $k\ge2,\ X^{5/8+\varepsilon}\le H\le X,\ 2\le w\le\exp((\log X)^{1/10})$ 给 $\Lambda$ 减 Siegel 修正模型的短区间 Gowers 估计。没有将 $n,N-n$ 当成两个独立方向。反射反号模型解释为何要单独检查系统复杂度。
- [Tao，讲义 2，命题 7 和习题 22](https://terrytao.wordpress.com/2014/12/09/254a-notes-2-complex-analytic-multiplicative-number-theory/) 与 [Helfgott，The ternary Goldbach problem，第 9 章](https://arxiv.org/pdf/1501.05438) 提供 Mellin 反演和显式公式背景。[Cully-Hugill、Johnston，定理 1.1](https://arxiv.org/pdf/2402.04272#page=1) 转述的固定高度误差为 $O(x\log x/T)$，其中 $\max(51,\log x)<T<(x^\alpha-2)/2$，$0<\alpha\le1/2$。本篇采用光滑核另证较高截断时的尾界，未把可重选高度的结论当作固定截断结论。

## 5. 旧稿与本文证明的界线

本轮将题给九条线索全部按原文或公开稿核对，另检索了后续结果和相反例子。文献覆盖晶体学、光学、群不变量、扩展图和解析数论，按数学输入选用，未按国家穷举。上面标为摘要的结果不承担本文证明步骤。未找到先例不意味着不存在先例。尤其是精确选择双谱、三点恢复、随机 Cayley 扩展、素数几乎处处表示及截断 Ramanujan 模型均已有研究；本目录 B 类只主张给出可独立核对的本轮推导。

## 6. 第二轮补充

- [Tao，讲义 2 推论 39](https://terrytao.wordpress.com/2014/12/09/254a-notes-2-complex-analytic-multiplicative-number-theory/) 的经典素数定理余项足够得到[临界带第 2 节](CRITICAL-BAND.md)的余弦和估计。所用 Mertens 和式和乘积上界也由该余项分部求和并展开对数得到。局部筛界使用[仓库内的有限证明](../assets/SIEVE-OVERLAP.md)。
- [Granville、Koukoulopoulos、Maynard，Sieve weights and their smoothings](https://dms.umontreal.ca/~andrew/PDF/sieveweights.pdf) 与 [Indlekofer、Timofeev，Divisors of shifted primes](https://publi.math.unideb.hu/paper/775/download/10_5486_PMD_2002_2553.pdf) 提供截断约数和、平滑、移位素数分布的背景。上确界、固定截断以及取绝对值后再平均三种问题有区别。
- [Aquila 预印本，定理 1，第 2 页](https://hexagonmath.org/pdf/2611.01098v1#page=2) 已写出每个偶数反射素数行的截断 Möbius 分数矩上界，$s=1$ 的节省指数约 $0.086071$。[临界带篇](CRITICAL-BAND.md) 给出不依赖该稿的较弱 $3/2-\sqrt2$ 指数，另证有界变差的 Ramanujan 分母窗转移。该预印本的匹配下界不用于本项目。
- [Bettin、Chandee，定理 1](https://arxiv.org/pdf/1502.00769#page=2) 及[期刊版](https://www.sciencedirect.com/science/article/pii/S0001870815304965)。[两端参考波篇](REFLECTED-GRAM.md) 只用第三变量长度 1 的情形，保留大整数乘数损失。另参 [Lichtman，定理 1.7](https://arxiv.org/pdf/2309.08522#page=4)，其超平方根的素数分布结论对较大的剩余类仍要求三重良可分解权。本轮没有调用这种分布假设。
- [Green–Tao，定义 9.2](https://arxiv.org/pdf/math/0404188#page=37) 给截断 von Mangoldt 和的标准形式。[互补约数篇](MIXED-PHASE.md) 另对每行的根基 $\operatorname{rad}n$ 定中心，并核算用它替换 Vaughan 近似的误差。没有将多线性形式的平均定理用于固定反射。

## 7. 第三轮补充

- [Tao，讲义 2](https://terrytao.wordpress.com/2014/12/09/254a-notes-2-complex-analytic-multiplicative-number-theory/) 与[讲义 3](https://terrytao.wordpress.com/2015/01/10/254a-notes-3-the-large-sieve-and-the-bombieri-vinogradov-theorem/) 提供经典素数定理余项、Siegel–Walfisz、加法和乘法大筛、Bombieri–Vinogradov 的输入。[多尺度篇](MULTISCALE.md)在第二轮证明中保留粗糙变量的下限。[半素数篇](FACTOR-BUDGET.md)给出固定几何盒的两列大筛证明，筛常数使用[项目的 Selberg 权](../assets/SIEVE-OVERLAP.md)及文中局部密度计算。
- [Granville–Shao，定理 1.1(b)](https://doi.org/10.1017/fms.2018.14) 是[联合筛法式 (2)](../research-quantum/CROSS-PAIR-PARITY.md)所用的乘法函数平均分布输入。[本轮整表模型](PARITY-TEST.md)沿用原证明的期望，改为每个反射对联合抽样，另估算半素数和高阶形状的常数。没有将替代模型的极限当成真素数的主项。
- [相位带](../research-quantum/PHASE-BAND.md)给出四因子标签的精确读数。[整数方向原交换](../research-integrality/COUNTEREXAMPLES.md)提供七行报告，[整数凸包](../research-integrality/INTEGER-HULL.md)区分单位容量与可重复的非负整数。[信息下限](../assets/ZERO-ONE-BIT.md)给出同一报告的单次区间整除判据和唯一性。[第三轮选频证书](SEVEN-SPECTRUM.md)重新构造行池，核验全体异号对。上述文献定位与项目间的证明复用均不代表首创性或外部审定。

## 8. 第四轮的零点与短区间输入

- Jiamin Li、Jianya Liu，[A conditional proof of the Goldbach conjecture，Hexagon 2612.01076v1，第 5–6 页](https://hexagonmath.org/pdf/2612.01076v1#page=5) 和[第 8 节](https://hexagonmath.org/pdf/2612.01076v1#page=54)。式 (1.9)–(1.12) 是固定模数的全奇特征统计，式 (8.1)–(8.8) 给符号、平凡零点、非本原修正、等价式和单点预算。系预印本，GRH 及 PC 均未在此证明。[高度篇](ZERO-HEIGHT.md)独立展开截断和精度估计。另见[信息下限的非本原修正](../assets/ZERO-ODD-MOMENT.md)和[整数方向的单侧处理](../research-integrality/ODD-ZEROS.md)。
- [Bennett、Martin、O'Bryant、Rechnitzer，Counting zeros of Dirichlet L-functions](https://arxiv.org/abs/2005.02989) 提供对导子一致的双边高度计数。[DLMF §25.15](https://dlmf.nist.gov/25.15) 给函数方程及零点结构，[Tao，讲义 2](https://terrytao.wordpress.com/2014/12/09/254a-notes-2-complex-analytic-multiplicative-number-theory/)给显式公式、对数导数和素数定理背景。[有限高度篇](ZERO-FILTER.md)另行选取解析滤波器、处理非紧支撑改权和对角修正。
- [Montgomery，The pair correlation of zeros of the zeta function](https://public.websites.umich.edu/~hlm/paircor1.pdf) 和 [Chandee、Lee、Liu、Radziwiłł，Simple zeros of primitive Dirichlet L-functions and the asymptotic large sieve](https://arxiv.org/abs/1211.6725)用于区分二点统计。[同衍射篇](ZERO-DIFFRACTION.md)的离散谱和 Mellin 二阶间距单独给出计算，不假设这些清单能由真实的 Euler 乘积产生。
- [Matomäki、Radziwiłł、Shao、Tao、Teräväinen，Higher uniformity of arithmetic functions in short intervals II，定理 1.1(ii)](https://arxiv.org/pdf/2411.05770#page=4) 及[期刊版本](https://link.springer.com/article/10.1007/s00222-026-01408-6)。[窗口篇](ZERO-WINDOW.md)只用线性相位的情形，另证与 $G_R$ 的区间比较、共同表卷积算子和移动标签最大值估计。窗口均方推导不使用 Li–Liu 的 PC。
- [Guth–Maynard，New large value estimates for Dirichlet polynomials，推论 1.4](https://arxiv.org/pdf/2405.20552#page=3) 给几乎所有短段的素数定理。在[反射篇](ZERO-REFLECTION.md)只用于共同奇数表的零配对检验。该篇另以[整数方向的模 1110 交换](../research-integrality/SEVEN.md)检验有标签奇特征，使用[第三轮的七行骨架](SEVEN-SPECTRUM.md)。文中标作 B 的推导未作首创性主张。

## 9. 第五轮的短窗与分块输入

将它们用于两条取整边界，再用[项目平方权的有限对角化](../assets/SIEVE-OVERLAP.md)，得到[公式 (1)](CRITICAL-STRIP.md)的任意窄因子带结果。整块 $O_c(H/L^3)$ 与[联合筛法](../research-quantum/CROSS-PAIR-POWER-BLOCKS.md)同期独立得到。双方核对了极限所需的误差量级。
- [上节双边计数来源](https://arxiv.org/abs/2005.02989)及[本原特征函数方程](https://dlmf.nist.gov/25.15)用于短窗。短窗篇从缩放后的积分重证导数和空间宽度。混合篇借鉴[相位方向平台权](../research-quantum/PHASE-LOW-HEIGHT.md)，另处理靠近 $M$ 时 $M+p$ 的同余混叠。未引用短区间几乎处处的素数定理来保证 $4^k$ 的末段供给。
- [首轮的偶素数锚点](HOMOMETRIC.md)、[第三轮的带标签频谱](SEVEN-SPECTRUM.md)和[第四轮的 Patterson 模型](ZERO-DIFFRACTION.md)是本项目的前置工作。第五轮另证同一套真实块配额下的全强度、全双谱碰撞与带筛限的位置刚性。有限数据的来源、重算命令及存储位置见[计算环境记录](VERIFY-CRITICAL.md)。

## 10. 第六轮的 Möbius 反射矩

- [Green–Tao，Quadratic uniformity of the Möbius function，式 (1.3)](https://aif.centre-mersenne.org/item/10.5802/aif.2401.pdf)中的 Davenport 界用于完整双倍段。[Matomäki、Radziwiłł、Shao、Tao、Teräväinen，定理 1.1(i)](https://arxiv.org/pdf/2411.05770#page=3)给几乎所有短段的 Möbius 正交，取一次多项式相位。[平均篇](REFLECTION-AVERAGE.md)另作按余类分解、任意固定列的局部卷积不等式和移动区间的离散展开。[相位方向](../research-quantum/PHASE-MOBIUS-WINDOW.md)同期得到相同指数的窗口。
- [Tao 讲义 3，定理 17](https://terrytao.wordpress.com/2015/01/10/254a-notes-3-the-large-sieve-and-the-bombieri-vinogradov-theorem/)用于[对角篇](REFLECTION-GROUPS.md)的单列等差数列均值。局部乘积相消不假定素数对概率公式。
- [Granville–Shao，定理 1.1(b)](https://doi.org/10.1017/fms.2018.14)与[联合筛法奇偶篇](../research-quantum/CROSS-PAIR-PARITY.md)的全类 Liouville 平均引理用于[预筛篇](REFLECTION-SIEVE.md)。[相位方向两段扰动](../research-quantum/PHASE-MOBIUS-PROXY.md)和[本篇两批命中指标](REFLECTION-MASK.md)都保持两种反射乘积且有最大量级负部，各自的预筛范围、单位类水平与低余因子范围见文末比较。真实低模数主项直接接[相位边界篇](../research-quantum/PHASE-MOBIUS-EDGE.md)。
- [Tao 讲义 2，局部对数导数](https://terrytao.wordpress.com/2014/12/09/254a-notes-2-complex-analytic-multiplicative-number-theory/)、[DLMF 函数方程](https://dlmf.nist.gov/25.4)和[零点分布](https://dlmf.nist.gov/25.10)用于[交叉谱篇](REFLECTION-ZEROS.md)的好高度与移线。[Montgomery 原文](https://public.websites.umich.edu/~hlm/paircor1.pdf)用于区分观测，不作为混合留数抵消的假设。第六轮未用简单零点或零点间隔下界。
- [信息下限方向的隐藏表碰撞](../assets/TAIL-SIGN-BLIND.md)涉及整数限制和尾项共同核。[本轮的自适应网格下界](REFLECTION-COST.md)使用实列球内的零路径及频率能量均方，不能用于直接推断那些整数候选的维数成本。

## 11. 第八轮的局部 Weil 谱与相位

- Suzuki 的 [Weil 判据、式 (1.2)–(1.4)](https://arxiv.org/pdf/2611.33001#page=2)、[型空间、命题 2.2 和式 (2.3)](https://arxiv.org/pdf/2611.33001#page=5)、[命题 5.2](https://arxiv.org/pdf/2611.33001#page=14)分别用于[反演与带质量](S5-LOW.md)、[谱线积分包围](S5-CERT.md)和[投影闭路](S5-LOOPS.md)。同一作者的[谱收敛定理](https://arxiv.org/pdf/2610.32704#page=2)是固定编号的结论。此处硬截断使用正矩，未逐线替换。
- [Hatinoğlu 的亚纯内函数逆问题](https://arxiv.org/abs/2110.12384)提供两谱问题的背景。[两谱篇](S5-TWO.md)由偶奇整函数乘积直接推导定标及截断误差。使用了 [ζ 零点计数](https://dlmf.nist.gov/25.10)和有界区间上的微分算子估计。
- [FLINT 的带编号根隔离](https://flintlib.org/doc/acb_dirichlet/index.html)给有限低根清单。与[方向一](../research-quantum/PHASE-1-ENCLOSURE.md)和[方向二](../research-quantum/CROSS-PAIR-2-LOCAL.md)的正矩方法对照，有限核验只用一份公共消零多项式和每次删去一个因子的变式。高处偏离临界线的费用见[证书第 1 节](S5-CERT.md)。[有限分离例](S5-CYCLES.md)只用[共用候选域](../research-quantum/SPECTRAL-SIGN-ROUND.md)与额外的同余统计。
