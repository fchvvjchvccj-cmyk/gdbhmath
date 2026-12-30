# 首轮文献核对与迁移边界

整理　**Le Cao**　·　[首页](../../README.md) · [总索引](../README.md) · [整数可实现性与离散障碍](../contents/research-integrality.md)

2026-12-16 · 定向核对，未做全球优先权检索。A 类指来源中已证明的数学结果。标为预印本、讲义或检索摘要的材料用于定位与对照。本轮实例、计费口径和算术推论另见[研究入口](README.md)。

## 图匹配、割与整数性

* Jack Edmonds，[Maximum Matching and a Polyhedron With 0,1-Vertices](https://nvlpubs.nist.gov/nistpubs/jres/69B/jresv69Bn1-2p125_A1b.pdf)，1965。非负性、点度上界和奇集约束刻画普通图匹配凸包。本文[扩展图](INTEGER-HULL.md)中的私有顶点有饱和要求，先取相应面。原始高重命中列不能直接视为普通边。
* [MIT 组合优化讲义](https://ocw.mit.edu/courses/18-997-topics-in-combinatorial-optimization-spring-2004/pages/lecture-notes/)与[一般图匹配第 9 章](https://iuuk.mff.cuni.cz/~ipenev/KGLectureNotes.pdf#page=156)梳理 Hall、Tutte、Tutte–Berge 及 Edmonds 增广算法。[分数图论讲义定理 2.2.4](https://www.ams.jhu.edu/ers/wp-content/uploads/2015/12/fgt.pdf#page=29)给出分数完美匹配的孤点判据。普通图中的奇分量比孤点多，解释两个三角形的差异。删除奇圈横截集后可用二部匹配，但被删顶点的需求仍须支付。
* Letchford 与 Theis，[Odd Minimum Cut Sets and b-Matchings Revisited](https://arxiv.org/pdf/math/0607088)，研究容量奇集割的分离。若只取特定分块，验一份割远比求最强全局割简单。可见标签上二部图的无向关联矩阵可按一侧变号为网络矩阵，三角形子式绝对值 2 则破坏全幺模性。一般整数右端下全对偶整数性是系统性质，不能由一次整数最优推出。
* [整数规划闭包综述第 3 节](https://www.dei.unipd.it/~fisch/papers/MIP_closures_survey.pdf#page=4)与[混合整数割讲义](https://www.math.uwaterloo.ca/~rfukasaw/gomory.pdf#page=5)区分 CG 和混合整数舍入。这里把目标行数与需求全视为整数，实权只是松弛。若引入连续误差，不得把误差变量同样取整。[整数锥与格宽](https://www.epfl.ch/labs/disopt/wp-content/uploads/2018/09/Shmonin2007.pdf#page=31)可用于低维空格点搜索，直接按候选数计维度不提供统一低阶界。

## 代数、有限域与观测

* 日本 Ohsugi、Hibi，[Normal Polytopes Arising from Finite Graphs](https://page.mi.fu-berlin.de/lapinou/lehre/ohsugiHibiGraphs.pdf)，推论 2.3 将连通简单图的边环正规性与奇圈条件联系。两条不交的无弦奇圈经第三点相连，仍可能违反该条件。正规性比较锥与格中的半群，不包含每列只能选一次的要求。新例中的单点边要补公共星点，重复列在讨论半群时可合并。
* Stanley，[Smith Normal Form in Combinatorics](https://arxiv.org/pdf/1602.00166)，第 1 节给对角化与整除因子。Hermite 形或整除消元可测试格成员，无需完整分解。半群洞不能仅靠格饱和排除。Hilbert 基生成锥中全部格点，加入缺失生成元会改变原问题的许可行。
* Diaconis、Sturmfels，[Algebraic Algorithms for Sampling from Conditional Distributions](https://www.math.ucdavis.edu/~deloera/MISC/LA-BIBLIO/trunk/Diaconis/Diaconis8.pdf#page=13)，定理 3.1 的索引文本将 Markov 基与二项式理想联系。原文件直接抓取受限。对离散层析式的边际，整数核中的移动还须逐步保持非负。可增加补变量 $x+s=\mathbf1$ 表示上界，再研究提升矩阵的 Markov 基或 Graver 基。本轮没有算这些基。
* 以色列 Alon，[Combinatorial Nullstellensatz](https://web.math.princeton.edu/~nalon/PDFS/null2.pdf#page=2)，定理 1.2 需要指定最高次系数非零及每个坐标集合足够大。简单地把所有方程写成高次检测多项式不保证合格。Chevalley–Warning 在适用时给解数的整除性，零解数同样被整除。[Gao 与 Geroldinger 的零和综述](https://imsc.uni-graz.at/geroldinger/55-zero-sum-problems-survey.pdf)处理有限阿贝尔群子列，不能省掉指定目标、总量和容量。
* [MIT 的 BCH 码讲义](https://people.csail.mit.edu/madhu/FT01/scribe/bch.pdf)对照稀疏校验。本文用 Vandermonde 行列式直接证明所需结论。整数模 2、逐级提升到模 $2^j$、在扩域 $\mathbb F_{2^b}$ 上计算校验是不同运算。

## 证明复杂性与筛法

* Laurent，[三种 0–1 层级比较](https://pubsonline.informs.org/doi/10.1287/moor.28.3.470.16391)，统一讨论 Sherali–Adams、Lovász–Schrijver、Lasserre 的收敛和强弱。Potechin，[Sum of Squares Lower Bounds from Symmetry and a Good Story](https://arxiv.org/pdf/1711.11469#page=3)，定理 1.2 对奇阶完全图完美匹配方程给 SOS 次数下界。它针对具体多项式编码。奇集经一次整数取整可证，不表示原始方程的实 Positivstellensatz、SOS 或所有域上的多项式演算都同样短。
* 中国陈景润的[原刊索引页](https://www.sciengine.com/doi/pdf/8663c8f4bb65481c80325a4101d215ac#page=2)与 Bordignon、Johnston、Starichkova 的[显式版本](https://arxiv.org/abs/2207.09452)用于核对“素数加至多两个素因子的数”的结论。原刊 PDF 全文未能直接抓取。它不保证第二端为素数，也不自动给本文特定筛限和半区间内的供应。
* Friedlander、Iwaniec，[Asymptotic Sieve for Primes](https://arxiv.org/abs/math/9811186)与 Ford、Maynard，[On the Theory of Prime-Producing Sieves](https://arxiv.org/pdf/2407.14368)，涉及检测素数所需的分布及双线性信息。组合筛、加权筛不能仅凭逐行权重正确就断言真实反射主项为正。Tao，[两点 Chowla 与 Elliott 的对数平均版本](https://arxiv.org/abs/1509.05422)针对特定平均与线性式，未提供当前固定偶数的无权反射相关。

项目内对照以[信息几何](../research-geometry/README.md)、[整数交换](../assets/POSITION-INTEGER-TRADES.md)、[联合筛](../research-quantum/CROSS-PAIRS.md)、[相位](../research-quantum/README.md)、[衍射](../research-diffraction/README.md)和[跨学科索引](../RESEARCH-CROSS-FIELD.md)为入口。文献中的一般定理与本轮对真实算术支撑的专门化分开记录。
