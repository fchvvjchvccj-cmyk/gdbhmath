# 国际文献与本题的对应条件

整理　**Le Cao**　·　[首页](../../README.md) · [总索引](../README.md) · [几何恢复、观测与容量](../contents/research-geometry.md)

[索引](README.md) · [项目量子方向](../research-quantum/README.md) · 2026-12-16 第一轮

以下按数学问题列原文、著作或作者公开稿。定理编号依链接版本。部分早期书刊只有馆藏、出版社条目或摘要，遇到这种情形另列可读证明或在本目录直接推导。近作列为预印本，未据此断言同行评议状态或本轮结果的发表优先权。阅读覆盖美国、加拿大、英国、法国、德国、以色列、瑞士以及中国、日本、新加坡等地的工作和合作，不以作者国籍分类。

## 1. 信息、判别和置信域

|文献|结论与适用条件|在本题怎样使用|
|---|---|---|
|[Shannon，A Mathematical Theory of Communication](https://web.mit.edu/6.441/spring05/reading/shannon1948.pdf)|给定离散概率律，熵为平均不确定度，无噪声编码受分布和编码条件约束|同报告下若在各单位子集上均匀抽样，用组合数计算概率。最坏直径依赖极端点，不能由平均熵替代|
|[von Neumann，1927 年原文档案](https://www.digizeitschriften.de/download/pdf/252457811_1927/log20.pdf) 及 [Watrous 第 5 章](https://cs.uwaterloo.ca/~watrous/TQI/TQI.5.pdf)|量子态熵由密度算子的谱决定，经典正交混合时退化到经典熵|四面体态不正交，态熵与四类标签的熵不同|
|[Holevo，经典信息传输上界](https://www.mathnet.ru/eng/ppi903) 及 [Watrous 第 3 章定理 3.4](https://cs.uwaterloo.ca/~watrous/TQI/TQI.3.pdf#page=5)|前者以平均态熵减平均熵限制给定系综的可访问信息。Holevo–Helstrom 定理用加权态差的迹范数给二元最优成功率|[四面体读出](FRAMES.md)区分理想态和只能由相同数据制备的态，后者任何测量都无法区分|
|[Christandl、Renner，Reliable Quantum State Tomography，定理 1](https://arxiv.org/pdf/1108.5329)|给独立同分布的有限维量子态副本，用测量与扩大后的置信区域控制覆盖概率|可由整个置信域检验零面。在同一份数据上选方向，逐方向置信度通常不够|
|[Kagan、Shepp，A Sufficiency Paradox](https://faculty.wharton.upenn.edu/wp-content/uploads/2012/04/Sufficiency-paradox.pdf)|参数模型中有保留 Fisher 信息但不充分的统计量|局部二阶度量不能代替全局碰撞检查。原文作者署名 **Abram Kagan**，未确认题中 Amos Kagan 指同一人|

## 2. 正单纯形、量子设计和框架

|文献|结论与适用条件|迁移范围|
|---|---|---|
|[Zauner，Quantum Designs](https://www.gerhardzauner.at/documents/gz-quantumdesigns.pdf#page=4) 与 [Renes、Blume-Kohout、Scott、Caves，SIC-POVMs](https://arxiv.org/pdf/quant-ph/0310075)|在复维 $d$ 取 $d^2$ 条等角射线，标准化平方重叠为 $1/(d+1)$。一般维存在性要另证|本题只用 $d=2$ 的显式构造，Bloch 内积与态重叠不同|
|[Scott，Tight informationally complete quantum measurements，定理 4](https://arxiv.org/pdf/quant-ph/0604049) 及 [Fuchs、Schack，Quantum-Bayesian Coherence](https://arxiv.org/abs/0906.2187)|秩一紧信息完备测量与加权复射影二阶设计相连，最少点数 $d^2$ 的情形对应 SIC。后文讨论用 SIC 概率重写量子态关系|用迹零子空间反演，核对矩阵归一化。变换前必须有合法制备|
|[Wootters、Fields，Optimal state-determination by mutually unbiased measurements](https://www.sciencedirect.com/science/article/pii/0003491689903229)|在素数幂维给出 $d+1$ 组互无偏基，按文中的测量精度准则优化态确定|量子比特可取三条垂直轴。欧氏二阶矩相同并不保证任意误差下同样最优|
|[Welch，Lower bounds on the maximum cross correlation of signals](https://ieeexplore.ieee.org/document/1055219/) 与 [Benedetto、Fickus，Finite normalized tight frames](https://doi.org/10.1023/A:1021323312367)|单位向量最大互相关有维数下界，向量数不少于维数时框架势的全局极小由紧框架达到|[框架篇](FRAMES.md)直接从迹平方给出所用情形。等角性还要求非对角相关模长全相同|
|[Farokhi、Xiao，An Information-Theoretic Principle for Optimal Quantum Encoding，2026 预印本](https://arxiv.org/abs/2607.01564)|在给定量子维数和编码集合下，用最大量子泄漏约束推断成功率相对基线的增益，讨论纯态紧框架及额外对称性|目标若改成最坏确定性方向误差，要重算支撑函数。泄漏极值不能消去算术核|

## 3. 最优恢复和相关误差下的设计

|文献|结论与适用条件|迁移范围|
|---|---|---|
|[Micchelli、Rivlin，A Survey of Optimal Recovery 所在文集](https://link.springer.com/book/10.1007/978-1-4684-2388-4) 与 [Traub、Woźniakowski，Measures of Uncertainty and Information](https://iiif.library.cmu.edu/file/Traub_box00029_fld00030_bdl0001_doc0001/Traub_box00029_fld00030_bdl0001_doc0001.pdf)|固定信息映射和先验类，按同信息集合的半径衡量不确定性。平均半径另需测度|标量绝对损失的半径是两端差的一半，可直接用于非凸整数输入。向量输出不自动取半直径|
|[Donoho，Statistical estimation and optimal recovery](https://web.stanford.edu/dept/statistics/cgi-bin/donoho/wp-content/uploads/2018/08/SEOR.pdf)|凸先验、线性目标、Gaussian 观测时用连续模研究最优仿射估计及其与极小极大的关系|先确定目标和噪声。本文的两点论证针对有界对抗误差|
|[Ettehad、Foucart，Instances of computational optimal recovery，§4](https://arxiv.org/pdf/2004.00192) 与 [Cohen 等，Optimal reduced model algorithms，定理 2.3](https://arxiv.org/pdf/1903.07938)|前者在有界观测误差下研究可计算的恢复，后者研究 Hilbert 空间中有界模型集上的最优仿射估计|[相位篇](PHASES.md)直接证明无界实干扰、紧对称误差集的公式。加入整数后单独做间距优化|
|[Sagnol，Computing optimal designs of multiresponse experiments，定理 3.1](https://arxiv.org/pdf/0912.5467)|多响应线性设计中推广 Elfving 的几何刻画，给线性目标的 $c$ 最优设计|一个复读数对应同一次实验的两维响应。代价可以随角度变化|
|[Dette、Pepelyshev、Zhigljavsky，Optimal design for linear models with correlated observations](https://arxiv.org/pdf/1303.2863)|在线性回归的相关观测模型中给最小二乘设计最优性的必要条件|先给协方差核或联合有界集。把重复数据当独立样本会改变最优解|
|[Foucart、Pajor、Rauhut、Ullrich，The Gelfand widths of ℓp-balls，定理 1.1](https://arxiv.org/pdf/1002.0672)|指定 $p,q$ 范围下估计有限维球的最佳余维截面半径|本题的余维受允许的素因子测试限制，且只追踪一个方向|
|[Candès、Tao，Decoding by Linear Programming](https://arxiv.org/pdf/math/0502327) 和 [Candès、Strohmer、Voroninski，PhaseLift，定理 1.1](https://arxiv.org/pdf/1109.4499)|前者要求相应稀疏子矩阵条件，后者对特定随机强度测量给概率保证，恢复只到整体相位|先用实际的整数核检验稀疏碰撞，不能把整除列视为独立随机方向|

## 4. 凸几何与解析数论

|文献|结论与适用条件|迁移范围|
|---|---|---|
|[Boyd、Vandenberghe，Convex Optimization，第 2、5 章](https://web.stanford.edu/~boyd/cvxbook/bv_cvxbook.pdf) 及 [Hug、Weil，Convex Geometry，§1.2](https://users.fmf.uni-lj.si/lavric/hug%26weil.pdf)|有限维分离、线性不等式择一定理、对偶。Carathéodory 与 Helly 的阈值取决于仿射维数|[容量罚项](SEPARATION.md)保留逐列上限。少数列的凸包表示未必保留单位容量|
|[Ball，An Elementary Introduction to Modern Convex Geometry，定理 3.1 及后续章节](https://library.slmath.org/books/Book31/files/ball.pdf)|John 最大体积内接椭球有接触点分解。对称体在该位置可用 $\sqrt n$ 控制外包，一般凸体付 $n$|可作病态实权域的预处理。用内接体判零时方向要核对，缩小零像可能得到假分离|
|[Klartag、Moshe，A polynomial bound in Dvoretzky's theorem，定理 1.1，2026 预印本](https://arxiv.org/pdf/2610.03204)|维数足够大时，经过指定内点存在低维近椭球截面，给出精度的多项式依赖|不能指定截面必须含素数方向，更不能把格点充满截面作为前提|
|[Bertsimas、Popescu，Optimal Inequalities in Probability Theory，定理 2.2](https://web.mit.edu/~dbertsim/www/papers/ioana/Optimal-inequalities-in-probability-theory-A-convex-optimization-approach-SIAM15.pdf)|给定矩的概率极值问题，在适当内点条件下有强对偶，可用多项式作界|有限 $s\in\{0,1,2,3,4\}$ 直接逐点比较，多项式次数的下界还要有原始算术见证|
|[Ford，筛法讲义](https://ford126.web.illinois.edu/sieve2023.pdf) 及 [Ford、Maynard，On the theory of prime producing sieves](https://arxiv.org/pdf/2407.14368)|筛权按可用除数信息作单侧控制。Type I、II 信息的适用指数区间影响能否产出素数下界|应将模数区间、余项相关和行容量分开。本文未证明所需的逐点双线性估计|
|[Koukoulopoulos，Primes in short arithmetic progressions，定理 1.2](https://arxiv.org/pdf/1405.6592#page=3)|在相应短区间长度及模数限制下，对起点积分、模数平均地控制等差数列误差|几乎处处的结论不能直接代替指定反射目标的读数|
|[Cully-Hugill、Johnston，显式公式 II，定理 1.1 与 1.2](https://arxiv.org/pdf/2402.04272#page=1)|固定高度版取 $\max(51,\log x)<T<(\sqrt x-2)/2$、充分大 $x$，余项 $O(x\log x/T)$。改进版允许改用某个 $T^*\in[T,2T]$，有额外范围要求|[分块篇的核对](SIMPLEX.md)只用固定高度版本，不能把可选高度误读为每个固定截点|

本目录真端点交换的供应具体依赖项目[平均度数证明](../assets/REFLECTED-PRIME-DEGREES.md)和[平方乘数证明](../assets/CROSS-CUBE-COLLISIONS.md)。以上外部文献没有替本项目证明这些专用结论。

## 5. 跟踪量子信号处理的不同输入模型

|原文|条件和可迁移部分|
|---|---|
|[Low、Chuang，Optimal Hamiltonian Simulation by Quantum Signal Processing](https://arxiv.org/abs/1606.02685) 和 [Gilyén 等，Quantum singular value transformation and beyond](https://arxiv.org/pdf/1806.01838)|前者在相应查询模型下用单变量相位序列，后者对给定编码酉矩阵的奇异值作满足有界性和奇偶性等条件的多项式变换。可借鉴消干扰的多项式设计，须先实现数据访问|
|[Motlagh、Wiebe，Generalized Quantum Signal Processing](https://arxiv.org/abs/2308.01501) 与 [Lin、Tong，Optimal polynomial based quantum eigenstate filtering， 引理 2](https://arxiv.org/pdf/1910.14596)|一般单比特旋转可实现单位圆上合适的有界多项式，谱过滤在给定谱隙和归一化下作 Chebyshev 极值。没有从现有报告提供新的联合命中|
|[Rossi、Chuang，M-QSP](https://arxiv.org/pdf/2205.06261) 与 [Mori、Mizuta、Fujii 的勘误讨论](https://arxiv.org/pdf/2310.00918)|原双输入结构中的猜想和充要性证明存在限制。不能只检查模长就推断多变量相位序列可实现|
|[Németh 等，On variants of multivariate QSP，定理 3.1](https://arxiv.org/pdf/2312.09072) 与 [Laneve、Wolf，On multivariate polynomials achievable with QSP](https://arxiv.org/pdf/2407.20823)|前者刻画特定齐次可交换二元模型并给非齐次障碍，后者比较方案的系数必要条件与充分条件。要说明选择的是哪种协议|
|[Ito 等，Polynomial time constructive decision algorithm，定理 1](https://arxiv.org/pdf/2410.02332)|对指定多变量 Laurent 多项式对及步数，给特定 M-QSP 实现的判定。只给一个期望值时尚缺互补多项式和访问方式|
|[Jing、Wang、Yu、Zhang，2026 预印本，定理 3、5](https://arxiv.org/pdf/2610.03393)|在文中的多变量三角多项式与可交换酉访问模型下，以显式归一化实现逐变量次数级查询。归一化影响实际信噪比|
|[Low，Multivariate Quantum Signal Processing，2026 预印本](https://arxiv.org/pdf/2610.01125) 与 [Shen 等，2026 预印本](https://arxiv.org/pdf/2610.08714)|前者用多端口传递函数处理非交换输入，后者在联合块访问下处理指定矩阵域内收缩的多项式。两者的输入能力和归一化都要单列|
|[Gao、Ji，Free-Reflection Quantum Signal Processing，定理 1.1，2026-12-14 预印本](https://arxiv.org/pdf/2612.21570)|索引反射访问下，对所有有限维反射组同时收缩的次数 $d$ 多项式可作保次数补全，相应多项式等距映射可在至多 $2d$ 次查询实现。不能用某个有限算术支撑上的标量有界替代全域收缩|

**对本轮的判据。** 若所有门和初态只能依赖同一份 $Aw$，则两个相同报告经任意相同处理后的输出分布相同。若提供逐行 $s(q)$ 或反射端点访问，输入已改变，应按[成本篇](COST.md)另列费用。这里的有限碰撞不限制直接访问原始行的算法。
