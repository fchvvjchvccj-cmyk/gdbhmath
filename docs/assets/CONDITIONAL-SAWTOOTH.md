# 给定有限段的全部整除信息后，共同平移方向仍有光滑密度

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-c)　·　[17　增量过程与联合分布](../INDEX.md#t17)

2026-12-16 · [数学资产库](../MATH-ASSETS.md) · [单点密度](SAWTOOTH-DENSITY.md) · [增量过程](GOLDBACH-INCREMENT-PROCESS.md) · [零维增量](INCREMENT-DIMENSION.md)

**核心结果。** 对锯齿极限过程 $(B_j)$，固定有限个互异位置。系数和非零的线性组合具有 Schwartz 类密度。系数和为零的线性组合集中在 Hausdorff 维数零的集合上。位置数至少为二时，原联合分布是奇异的，其满概率集合的最小 Hausdorff 维数恰好为 1。以下只用随机余数模型，未作 Lean 核验，未判断文献优先权。

## 1. 条件特征函数的衰减

平移指标后可设考察 $0,\ldots,h$，其中 $h$ 固定。按[增量过程篇](GOLDBACH-INCREMENT-PROCESS.md)的记号，令

$$
\mathcal F_h=\sigma\big(\{1\le j\le h:p\mid r+j\}:p\text{ 为素数}\big).
$$

这里给定的是每个素数命中了哪些位置。它决定所有 $B_j-B_0=\sum_{u=1}^j(G_u-1)$。记 $\Phi_h(t)=\mathbb E(e^{itB_0}\mid\mathcal F_h)$。则对任意固定 $N>0$，

$$
\boxed{\qquad
\mathbb E|\Phi_h(t)|\ll_{N,h}(1+|t|)^{-N}.
\qquad}
\tag{1}
$$

这条式子保留了条件平均外面的绝对值。若只知道无条件特征函数衰减，可能是各份条件分布之间发生了抵消，不能由此推出 (1)。

## 2. 给定命中表会损失哪些坐标

给定 $\mathcal F_h$ 后，各素数的余数仍按其允许集合独立均匀分布。这可以先在任意有限组素数上验证，再将各条件分布作乘积。非空命中集合唯一确定余数。若 $p>h$ 且完全未命中，余数均匀取遍除 $-1,\ldots,-h$ 外的 $p-h$ 个类。

沿用[单点密度篇第 2 至 4 节](SAWTOOTH-DENSITY.md)的分解。取 $T=|t|$ 充分大，$Y=T^C$、$C>2N+6$，$Q=P(Y)$。换成有限 $b_Q$ 后，条件特征函数之差的绝对值再取期望至多

$$
T\mathbb E|B_0-b_Q|\ll_C T\log T/\sqrt Y=o(T^{-N}).
$$

令 $U=T^{5/4}$、$J=\lceil T^{1/2}\log^2 T\rceil$，从 $[U,2U]$ 中选定 $J$ 个素数。对其中每个素数，命中概率为 $h/p$。至少一半被命中的概率至多 $2^J(h/U)^{J/2}$，小于任意固定的 $T$ 的负幂。以下只处理剩余命中表，取所有选中且未命中的素数组成 $\mathcal P$，故 $J/2\le\#\mathcal P\le J$。再固定模 $M=Q/\prod_{p\in\mathcal P}p$ 的余数。

将 $b_Q=\sum_{S\subseteq\mathcal P} f_S$ 按随机约数在 $\mathcal P$ 内选到的集合拆分。未选入的素数即使已经固定，仍在 $M$ 内参与约数权的平均。第 2 节所引的单点证明给出对任意这些 $M$ 的一致估计

$$
\sum_{|S|\ge k}\|f_S\|_\infty
\ll_C\log T\,(2J/U)^k/k!,\qquad
\|f_{\{p\}}\|_\infty\ll_C\log T/p .
\tag{2}
$$

这些是逐点上界，限制余数的取值集合只会保持或降低相应上界。

## 3. 删除有限个余数后的频率下界

对 $p\in\mathcal P$，记 $f_p=f_{\{p\}}$、$e(x)=e^{2\pi i x}$。在完整模 $p$ 均匀平均 $\mathbb E_0$ 下，由[单点密度篇式 (3)、(4)](SAWTOOTH-DENSITY.md)，

$$
\left|\mathbb E_0 f_p(r)e(-r_p/p)\right|\gg 1/p.
$$

该下界对给定的其余坐标一致。其关键是 $d\le p/8$ 的约数贡献在同一半平面，$d=2$ 一项已足够大，中等约数的总贡献在乘权前为 $O(\log^7 T)=o(p)$，更大约数由截断矩处理。此处 $2\mid M$，所以这一项没有被删去。

令 $\mathbb E_1$ 为未命中条件下的均匀平均。两种分布的总变差为 $h/p$。此时 $e(-r_p/p)$ 不一定均值为零，必须扣除常数项。由 (2) 及 $\mathbb E_0 e(-r_p/p)=0$，

$$
\left|\mathbb E_1[(f_p-\mathbb E_1 f_p)e(-r_p/p)]
     -\mathbb E_0 f_p e(-r_p/p)\right|
\ll_C h\log T/p^2=o(1/p).
$$

故 $\operatorname{Var}_1 f_p\gg p^{-2}$。取独立副本 $f_p'$，因 $T\|f_p\|_\infty=o(1)$，

$$
1-|\mathbb E_1 e^{it f_p}|^2
=\mathbb E_1(1-\cos(t(f_p-f_p')))\gg T^2/p^2 .
$$

于是任意删去固定个数坐标后，剩余独立乘积仍然至多为 $\exp(-c JT^2/U^2)=\exp(-c'\log^2 T)$。

为核对多素数项的影响，按 (2) 先丢掉 $|S|>k$ 的项，取固定 $k$ 足够大使 $T\sum_{|S|>k}\|f_S\|_\infty=o(T^{-N})$。对 $2\le|S|\le k$ 的和在指数内作固定阶 Taylor 展开。其自变量模长和为 $O_C(T^{-1/2}\log^5 T)$，可把余项压到 $o(T^{-N})$。每个保留的单项只涉及固定个数坐标，未用到的坐标仍提供上述指数衰减。所有单项按绝对上界合计的额外倍数至多 $\exp(O_C(T^{-1/2}\log^5 T))$。撤掉模 $M$ 的条件，计入先前排除的命中表和截断误差，得到 (1)。

## 4. 条件密度和所有线性方向

由 (1) 和非负积分换序，对几乎每份命中表，$\int_{\mathbb R}(1+|t|)^k|\Phi_h(t)|\,dt<\infty$ 对全部整数 $k\ge0$ 同时成立。又 $B_0$ 有各阶绝对矩，条件绝对矩也几乎必然全部有限。故条件特征函数有各阶有界导数。先由一阶导数有界和加权可积性推出函数逐点快速衰减。具体地，在 $t$ 旁取长度 $|t|^{-N-1}$ 的区间，以该区间绝对值平均加上导数界乘区间长度估计 $|\Phi_h(t)|$，选足够高的积分权即可。随后用[密度篇第 5 节](SAWTOOTH-DENSITY.md)的差商论证和傅里叶反演得到条件 Schwartz 密度。

对于任意确定的实向量 $\mathbf t=(t_0,\ldots,t_h)$，因为各 $B_j-B_0$ 已由 $\mathcal F_h$ 决定，

$$
\boxed{\quad
\left|\mathbb E\exp\left(i\sum_{j=0}^h t_jB_j\right)\right|
\le\mathbb E|\Phi_h(\sum_j t_j)|
\ll_{h,N}(1+|\textstyle\sum_j t_j|)^{-N}.
\quad}
\tag{3}
$$

对 $Z=\sum c_j B_j$，若 $\sum c_j\ne0$，取 $t_j=t c_j$ 并用所有绝对矩有限，得到 $Z$ 的 Schwartz 密度。若 $\sum c_j=0$，则

$$
Z=\sum_{u=1}^h\left(\sum_{j=u}^h c_j\right)(G_u-1).
$$

由[零维增量篇](INCREMENT-DIMENSION.md)，该变量集中在零维集合上。是否含原子由括号中非零系数的奇偶位置决定。零向量单独给出常数零。特别地，每个非空有限窗口中等权平均的极限模型有光滑密度，固定长度窗口内减去自身平均的线性对比量却是奇异的。此处窗口长度固定，和[局部分布篇](TRIANGLE-LOCAL-LAW.md)令窗长趋于无穷的结论相容。

## 5. 联合分布的精确维数

令 $E$ 为增量向量的一个零维满概率集合。$(B_0,\ldots,B_h)$ 落在 $\mathbb R\times E$ 的线性像上。对任意 $s>0$，以半径 $r_i<\delta$ 的球覆盖 $E$，可使 $\sum_i r_i^s$ 任意小。每个这样的球乘 $[-M,M]$ 只需 $O_M(1/r_i)$ 个直径 $O(r_i)$ 的球，所以乘积的 $(1+s)$ 维测度为零。对整数 $M$ 取并得维数上界 1。反向由投影到任一具有密度的单坐标，任何满概率集合的维数至少为 1。取任意非空子组同理。因此联合分布在两个或更多不同坐标上相对环境空间的 Lebesgue 测度奇异，尽管每个坐标都有光滑密度。

**可复用边界。** (1) 对固定 $h$ 成立，常数可随 $h$ 改变。它说明知道有限段中每个素数命中的全部位置后，整体高度仍有连续不确定性。[频谱篇](INCREMENT-SPECTRUM.md)则讨论给定无限多位置时会发生什么。
