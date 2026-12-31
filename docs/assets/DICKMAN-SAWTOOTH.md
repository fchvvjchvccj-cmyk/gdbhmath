# 素数连乘模数的锯齿偏差为什么出现 Dickman 函数

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-d)　·　[04　中心三角和的局部分布与极值](../INDEX.md#t04)

2026-12-16 · [数学资产库](../MATH-ASSETS.md) · [周期偏差](RESIDUE-SAWTOOTH.md) · [邻点变化](TRIANGLE-NEIGHBORS.md) · [正负长段](TRIANGLE-LONG-RUNS.md)

**问题。** 锯齿偏差 $b_Q$ 在 $0$ 达到最大值。从这个余数向右走 $k$ 步，当 $k$ 超过构成模数的最大素数时，直接套用完整奇异级数会漏掉一批素因子。这里算出漏掉的贡献。本文只处理确定性的周期函数，不涉及例外实零点。以下为纸面推导，未作 Lean 核验，未判断文献优先权。

## 1. 形状公式

取 $Q=P(y)=\prod_{p\le y}p$。记 $\rho$ 为 [Dickman–de Bruijn 函数，Granville 式 (1.2) 至 (1.5)](https://pub.math.leidenuniv.nl/~stevenhagenp/ANTproc/old/09andrewold.pdf#page=2)，即 $0\le u\le1$ 上 $\rho(u)=1$，$u>1$ 时 $u\rho'(u)=-\rho(u-1)$，在 $[0,\infty)$ 连续。记

$$
D_*(u)=\int_u^\infty\rho(t)\,dt.
$$

下文同时验证 $\int_0^\infty\rho(t)\,dt=e^\gamma$ 和 $D_*(u)>0$（每个有限 $u$）。$\gamma$ 为欧拉常数。

**命题。** 对任意固定 $U>0$，当 $y\to\infty$ 时，对全部整数 $0\le k\le y^U$ 一致有

$$
\boxed{\quad
 b_Q(k)=-b_Q(-1-k)=\frac{\log y}{2}D_*\left(\frac{\log\max(1,k)}{\log y}\right)
 +O_U\big((\log y)^{2/3}\big).
 \quad}
\tag{1}
$$

这里 $b_Q$ 是[周期偏差篇式 (4)](RESIDUE-SAWTOOTH.md)中的零均值周期函数。因为 $D_*$ 严格递减，整段 $0\le k\le y^U$ 上的最小值也有主项 $\frac12D_*(U)\log y$，尽管 $b_Q$ 本身不单调。相应地，若 $W$ 从 $Q$ 删去一个素因子 $\ell$，由[余数鞅篇式 (3)](RESIDUE-TAILS.md)，误差中只需再加 $O(\log y/(\ell-1))$。

| 位移尺度 $k=y^{u+o(1)}$ | $2b_Q(k)/\log y$ 的极限 |
| --- | --- |
| $0\le u\le1$ | $e^\gamma-u$ |
| $1\le u\le2$ | $e^\gamma-2u+1+u\log u$ |
| 任意固定 $u>0$ | $D_*(u)>0$ |

第二行用到 $1\le u\le2$ 时 $\rho(u)=1-\log u$。把第一行直线延长到 $u>e^\gamma$ 会错误地预言主项变号。

## 2. 对大素因子作乘法反演

记 $g_Q(m)=\prod_{p\le y}(1+(p\mathbf1_{p\mid m}-1)/(p-1)^2)$，$\mathfrak S(m)$ 为扩到所有素数的乘积，$m\ge1$。设 $y\ge5$，

$$
C_{>y}=\prod_{p>y}\left(1-\frac1{(p-1)^2}\right)=1+O(1/y).
$$

定义完全乘法函数 $\delta_y$，在 $p\le y$ 处取零，在 $p>y$ 处取 $-1/(p-2)$，且 $\delta_y(1)=1$。则

$$
g_Q(m)=C_{>y}^{-1}\sum_{d\mid m}\delta_y(d)\mathfrak S(m/d),
\qquad \sum_{d\ge1}\frac{\delta_y(d)}d=C_{>y}.
\tag{2}
$$

第一式只须对每个 $p^e\Vert m$、$p>y$ 检查。$g_Q(m/d)=g_Q(m)$，而 $\mathfrak S(m/d)$ 除了常数乘积，在 $p\mid m/d$ 时多出 $1+1/(p-2)$。令 $w=1/(p-2)$，有 $(1+w)\sum_{j=0}^{e-1}(-w)^j+(-w)^e=1$。第二式的 Euler 因子为 $(1+1/(p(p-2)))^{-1}=1-1/(p-1)^2$。特别要保留 $p^2,p^3,\ldots$ 的反演系数，精确恒等式中不能只用平方自由约数。

令 $F(t)=t-\sum_{1\le m\le t}\mathfrak S(m)$。对实数 $t\ge1$，用 [Friedlander–Goldston 的平均公式，见 Goldston–Suriajaya 式 (1.2)、(1.7)](https://arxiv.org/pdf/2007.14616#page=2)，

$$
F(t)=\tfrac12\log t+O\big(\log^{2/3}(2t)\big).
\tag{3}
$$

由 $b_Q(m)-b_Q(m-1)=g_Q(m)-1$ 和 (2)，对整数 $k\ge1$，

$$
b_Q(0)-b_Q(k)= C_{>y}^{-1}
\left(\sum_{d\le k}\delta_y(d)F(k/d)
       +k\sum_{d>k}\frac{\delta_y(d)}d\right).
\tag{4}
$$

## 3. 把反演和变成有限个积分

设 $1\le k\le y^U$。取 $U_0=\max(2,U)$。由 [Mertens 乘积公式](https://dms.umontreal.ca/~andrew/Courses/Chapter2.pdf#page=16)取对数再相减，对 $1\le v\le U_0$ 一致有

$$
\sum_{y<p\le y^v}\frac1p=\log v+O(1/\log y).
\tag{5}
$$

因此 $\sum_{d\le k}|\delta_y(d)|\le\prod_{y<p\le y^{U_0}}(1-1/(p-2))^{-1}\ll_U1$。对尾项，$|\delta_y(d)|\le d^{-1+4/(y\log y)}$，因为每个 $p>y$ 有 $\log(p/(p-2))\le4/p$。故 $k\sum_{d>k}|\delta_y(d)|/d\ll_U1$。由 (3)、(4)，置 $u=\log k/\log y$，得

$$
b_Q(0)-b_Q(k)=\frac{\log y}{2}\sum_{d\le k}\delta_y(d)
        \left(u-\frac{\log d}{\log y}\right)+O_U\big((\log y)^{2/3}\big).
\tag{6}
$$

将 $d$ 按含重数的素因子个数 $j$ 分组，只有 $j\le U$。以下三步中前两步对括号加权和的总误差为 $O_U(1/y)$。

1. 在 $p>y$ 上把 $1/(p-2)$ 换为 $1/p$。单个因子误差为 $O(1/p^2)$，其余因子的绝对值求和用 (5) 控制。
2. 只对无重复素因子的积计数时，可改成对所有有序 $j$ 元组求和再除以 $j!$。原和与有序和中含重复因子的贡献均为 $O_U(\sum_{p>y}p^{-2})$。
3. 把每个 $\sum_{y<p\le y^{U_0}}p^{-1}$ 对应的离散测度按 $t=\log p/\log y$ 换成 $dt/t$。被积函数 $(u-t_1-\cdots-t_j)_+$ 对每个变量单调且有界，依次使用 (5) 和分部求和，总误差 $O_U(1/\log y)$。

因此式 (6) 中的和为 $J(u)+O_U(1/\log y)$，其中

$$
J(u)=\sum_{j\ge0}\frac{(-1)^j}{j!}
 \int_{[1,\infty)^j}(u-t_1-\cdots-t_j)_+
 \frac{dt_1\cdots dt_j}{t_1\cdots t_j}.
\tag{7}
$$

零维项是 $u$。对有界的 $u$，该和只有有限项。

## 4. 识别函数并确定总积分

设 $I_j(u)$ 为 (7) 中把正部换成 $\mathbf1_{t_1+\cdots+t_j\le u}$ 的积分，$I_0(u)=1$（$u\ge0$）。于是 $J'(u)=\sum_{j\ge0}(-1)^j I_j(u)/j!$。对 $u>1$ 和 $j\ge1$ 有

$$
u I'_j(u)=j I_{j-1}(u-1).
$$

在内部点可先对最后一个变量积分再求导，得到边界 $t_1+\cdots+t_j=u$ 上的积分。将分子 $u$ 写成各 $t_i$ 之和，逐项消去相应的分母。在边界上选取任意一个 $t_i$ 作为因变量时，其余坐标间的变量替换行列式绝对值为 1。于是每项恰给出 $I_{j-1}(u-1)$，分段接点由连续性或单侧导数处理。故 $J'$ 在 $[0,1]$ 等于 1，且 $uJ''(u)=-J'(u-1)$。逐个单位区间积分可知 $J'=\rho$。由此也有 $u\rho(u)=\int_{u-1}^u\rho(t)\,dt$（$u>1$），若存在第一个零点，等式右端严格为正，矛盾。

为确定归一化，先只用 $b_Q(0)=(Q/\varphi(Q)-1)/2=(e^\gamma/2)\log y+O(1)$。结合 (6)、(7) 得

$$
2b_Q(k)/\log y=e^\gamma-J(u)+O_U((\log y)^{-1/3}).
\tag{8}
$$

固定 $V>2$，对 $y^V/2<k\le y^V$ 求平均。右端随 $y\to\infty$ 趋于 $e^\gamma-J(V)$。用[随机约数表示](RESIDUE-TAILS.md)直接估计左端。对 $d\le y^{V/2}$，$\xi_d$ 周期均值为零，在该段平均为 $O(d^2/y^V)=O(1)$。大约数的贡献至多为 $\mathbb E[D_Q\mathbf1_{D_Q>y^{V/2}}]/2$。按 $D_Q/\mathbb E D_Q$ 重新加权后，各 $p$ 仍独立，被选概率变为 $1/(p-1)$，故新平均下

$$
\mathbb E_*\log D_Q=\sum_{p\le y}\frac{\log p}{p-1}\ll\log y
$$

（由素数定理上界作分部求和）。所以大约数的加权概率为 $O(1/V)$，常数与 $V$ 无关。因 $\mathbb E D_Q\ll\log y$，先让 $y\to\infty$ 得 $|e^\gamma-J(V)|\ll1/V$，再让 $V\to\infty$，即证总积分为 $e^\gamma$。式 (1) 由 (8) 和反对称性得到，$k=0$ 直接用峰值。

**使用限制。** 当 $U$ 随 $y$ 增长时，$D_*(U)$ 变小，误差常数又可能增大。本文只对每个预先固定的 $U$ 得出长段正下界，没有给出随 $y$ 增长的指数范围。
