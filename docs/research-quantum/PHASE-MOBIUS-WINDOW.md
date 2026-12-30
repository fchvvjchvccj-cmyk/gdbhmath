# 第七轮 · 每个长窗口内保留逐余因子绝对值的估计

整理　**Le Cao**　·　[首页](../../README.md) · [总索引](../README.md) · [素数分拆、量子方法与筛法](../contents/research-quantum.md)

2026-12-16 · [索引](README.md) · [分组](PHASE-MOBIUS-CUBES.md) · [替代表](PHASE-MOBIUS-PROXY.md)

## 1. 结论

令 $X$ 充分大，$\mathcal L=\log X$，$1\le H\le X$，$M$ 遍历 $[X,X+H]$ 中的整数。这里 $H$ 指窗口长度。固定一张任意复列 $w$，在 $1\le y\le2X$ 上 $|w(y)|\le\mathcal L^C$，其余延零。对 $0\le\alpha\le2/3$，取

$$
\mathcal E_\alpha(M)=
 \sum_{2\le r\le 3X^\alpha}\log r
 \max_{I\subset [X^{1/3}/2,\,2X/r]}
       \left|\sum_{d\in I}\mu(d)w(M-rd)\right|
$$

其中 $I$ 是任意连续区间，允许各个 $(M,r)$ 分别选择。对任意固定 $A,C,\epsilon>0$，

$$
\boxed{\ H\ge X^{1/3+2\alpha/3+\epsilon}\quad\Longrightarrow\quad
 \left(\frac1H\sum_{X\le M\le X+H}\mathcal E_\alpha(M)^2\right)^{1/2}
 \ll_{A,C,\epsilon} X/\mathcal L^A.\ }\tag{1}
$$

当指数超过 1 时条件为空。证明常数与固定列无关。允许为每个窗口重新选整张表，但不允许在同一窗口随 $M$ 任意换表。

**对新猜想的推论。** 取 $\alpha=2/3$，$w=\Lambda$。$D=\lfloor M^{1/3}\rfloor$，每个 $d>D$ 都在上式允许范围，$r<M/(D+1)\le(2X)^{2/3}$。于是每个 $H\ge X^{7/9+\epsilon}$ 的窗口内，除 $O_{A,B,\epsilon}(H/\mathcal L^B)$ 个偶数外，

$$
N_S(M)\le N_\varnothing(M)\le E(M)\ll_A M/L^A.\tag{2}
$$

$A,B$ 可任取固定正数。例外集同时适用于任意分组及高于原切口的任意新截断。结论先处理单列绝对值，再求和，**不需要跨列抵消**。只关心 $r\le X^{1/4}$ 时，可在 $H\ge X^{1/2+\epsilon}$ 内使用。窗口 (2) 可以完全遗漏指定的 $4^k$，不能据此宣布强猜想逐点成立。

## 2. 局部输入与最大截断

引用 [Matomäki、Radziwiłł、Shao、Tao、Teräväinen，定理 1.1(i)，第 3 页](https://arxiv.org/pdf/2411.05770#page=3) 的一次相位情形，参见[期刊版本](https://link.springer.com/article/10.1007/s00222-026-01408-6)。固定 $\gamma>0$，$Y^{1/3+\gamma}\le h\le Y^{1-\gamma}$，则除去 $O_{B,\gamma}(Y/\log^B Y)$ 测度的起点 $x\in[Y,2Y]$，有

$$
\sup_{\beta\in\mathbb R}\sup_{I\subset(x,x+h]}
 \left|\sum_{d\in I}\mu(d)e(\beta d)\right|
 \ll_{B,\gamma}h/\log^B Y,\quad e(t)=\exp(2\pi it).
$$

原文的星号容许任意等差数列，连续子段已够。$h$ 为整数时 $(x,x+h]\cap\mathbb Z$ 只随 $\lfloor x\rfloor$ 变化，可直接按整数格计坏起点。下文在 $[Y-h,2Y]$ 使用时，上下两个二倍段都以略小的 $\gamma$ 引用。

固定 $r$ 和一个二倍段 $Y\le d<2Y$。取整后的 $Y\gg X^{1/3}$，且 $Y\le 2X/r$。取 $\gamma$ 充分小使

$$
h=\lceil Y^{1/3+2\gamma}\rceil,\qquad rh\le H.
$$

这是因为 $rY^{1/3+2\gamma}\ll X^{1/3+2\alpha/3+2\gamma}$。在模 $h$ 的 $h$ 种整数平移中平均，可选一个长度 $h$ 的网格，与 $[Y,2Y)$ 相交的坏块至多 $O_B(Y/(h\mathcal L^B))$。端块按原始整块判好坏，取交仅缩小可选子段。

对其中一个好块 $J=(x,x+h]$，$y=M-rd$ 落在长度 $\le H+rh+2$ 的固定区间，限制到此区间的列为 $w_J$，有 $\|w_J\|_2\ll \sqrt H\,\mathcal L^C$。任取连续 $I\subset J$，记 $f_I(rd)=\mu(d)[d\in I]$，别处置零。离散卷积与 Parseval 给

$$
\|f_I*w_J\|_{\ell^2(\mathbb Z)}
 \le\min(|I|,\,O_B(h/\mathcal L^B))\,\|w_J\|_2 .
$$

膨胀 $d\mapsto rd$ 只把频率变成 $r\beta$，没有 $\sqrt r$ 损失。不能直接把逐 $M$ 最大值移到这个范数外。

将好块补零到二次幂长。在二分树同一层的所有节点 $I$ 上，右端平方之和

$$
\ll_B (h/\mathcal L^B)\sum_I|I\cap J|\cdot H\mathcal L^{2C}
 \ll_B h^2 H\mathcal L^{2C-B}.
$$

每个连续子段在每层至多用两个节点。以层内平方和的平方根控制点态最大值，再对 $O(\mathcal L)$ 层用三角不等式，得该块全部子段之最大卷积的二范数 $\ll_B h\sqrt H\,\mathcal L^{C+1-B/2}$。坏块直接用 $O(h\sqrt H\,\mathcal L^C)$。上述估计只在目标窗口上求范数，故 $w_J$ 的限制足够。

## 3. 合并与适用范围

对每个 $Y$ 把所有块的最大值相加，上界 $\ll_B Y\sqrt H\,\mathcal L^{C+1-B/2}$。允许每块分别取最坏端点，这涵盖由同一 $I$ 截出的所有子段。再对 $Y$ 求和，$\sum Y\ll X/r$。最后在 $\ell^2(M)$ 里做三角不等式，代价 $\sum_{r\le 3X^\alpha}(\log r)/r\ll\mathcal L^2$。取 $B>2(A+C+4)$ 得 (1)。用更大 $A$ 并作二阶矩尾估计得 (2)。

**反射列扰动。** 若 $w_M=w+\delta_M$，统一有

$$
E(M;w_M)\le E(M;w)+
 \sum_{1\le y<M}|\delta_M(y)|\sum_{\substack{r\mid M-y\\(M-y)/r>D}}\log r .
$$

所以给定表族在该权下的平均绝对扰动若为 $o(X)$，至少能保留一阶窗口结论。对任意逐目标替换则不成立，见[反射替代表第 3 节](PHASE-MOBIUS-PROXY.md)。与第六轮[联合筛法的例外块](CROSS-PAIR-BLOCK-MEAN.md)比较，此处平均变量是目标整数，非同一目标下的空间块。不能将两个例外集对调。

**同期复核。** [联合筛法的窗口篇](CROSS-PAIR-TAIL-WINDOWS.md)独立得到了相同的 $7/9$ 指数及逐列最大截断，并将高 $r$ 的带符号估计用于较短窗口。[几何方向第 4 节](../research-geometry/GROUP-SIEVE.md)给整段平均和同时适用的菜单。本篇把窗口内的反射列放宽至任意预先共同的有界列，二分树直接处理移动截点。这种放宽与第七轮[逐目标改变反射列的反例](PHASE-MOBIUS-PROXY.md)相互补充。

[晶体衍射方向的平均篇](../research-diffraction/REFLECTION-AVERAGE.md)在同一窗口指数下直接控制 $\sum_r r|C_r|^2$ 及一般共同列的二范数。用 $\sum_{r\le M^{2/3}}(\log r)^2/r\ll L^3$ 即能回到这里的绝对和。
