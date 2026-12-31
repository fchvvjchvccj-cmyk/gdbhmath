# 非零右端会带来几次对数

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-p)　·　[递推、格点计数与周期级数](../contents/new-notes.md#group-2)

[总览](PAIR-METHODS.md) · [齐次计数与格点误差](PAIR-INCIDENCE.md) · [有限代表](PAIR-SPECIALIZE.md)

固定次数 $d$ 的数域 $K$、整基、有限生成乘法群 $\Gamma\le K^*$ 与非零 $\rho\in K$。在整基坐标盒 $[-B,B]$ 中数使下式有解的 $k$ 元系数向量，$k\ge2$。

$$
a_1\theta_1+\cdots+a_k\theta_k=\rho,\qquad \theta_i\in\Gamma .
 \tag{1}
$$

同一系数向量只计一次。记为 $Z(B;\rho)$。[Ostafe、Pomerance、Shparlinski 的注 2.4](https://arxiv.org/pdf/2503.03985#page=3)说明其上界可用于非齐次问题。这里固定右端，研究首项如何依赖乘法群的有限处赋值。

## 1. 先算一个整数锥

把 $\Gamma$ 写成有限扭子群 $\mu_\Gamma$ 和自由部分的直积，选基 $\gamma_1,\dots,\gamma_r$。取支撑它们的有限素理想集 $S$，可再加入 $\rho$ 的所有非单位处。定义

$$
\mathcal C=\{x\in\mathbb R^r:
     \sum_j x_j v_{\mathfrak p}(\gamma_j)\ge0\quad(\mathfrak p\in S)\},
 \quad V=\operatorname{span}_{\mathbb R}\mathcal C,\quad t=\dim V .
$$

赋值均为整数归一化。$t$ 也等于 $\Gamma\cap\mathcal O_K$ 中乘法独立元素个数的最大值，因有理多面锥可取整数生成射线并加入直线部分的整数基。

**定理 6**　令 $s=d(k-1)$。若方程 (1) 存在某组整系数解，则

$$
Z(B;\rho)\ \sim\ C_\rho B^s(\log B)^t,\qquad 0<C_\rho<\infty .
 \tag{2}
$$

若不存在，计数恒为零。特别地，$\rho$ 为非零代数整数时必有解。这里的右端固定，常数与极限过程都允许依赖它。

**对照。** 在 $\mathbb Q$ 上，$\Gamma=\langle2\rangle$ 与 $\langle2/3\rangle$ 的自由秩都是 1。前者 $t=1$，后者的指数既要非负又要非正，故 $t=0$。对 $\Gamma=\langle2/3,5/7,11\rangle$，仅第三个方向能贡献增长，$t=1$。在数域中所有单位方向都属于锥的直线部分。

## 2. 单个法向量对应的平移

除以 $\theta_1$，将方程写成

$$
g\cdot a=y,\quad g=(1,g_2,\ldots,g_k)\in\{1\}\times\Gamma^{k-1},
 \qquad y=\rho\zeta\gamma^n,\quad \zeta\in\mu_\Gamma,\ n\in\mathbb Z^r.
$$

$g,y$ 可独立选取。固定 $g$，有整点当且仅当 $y\in I_g=\sum_i g_i\mathcal O_K$。因此平移的指数必须属于

$$
\mathcal P_g=\{x\in\mathbb R^r:
  \sum_j x_j v_{\mathfrak p}(\gamma_j)\ge
   \min_i v_{\mathfrak p}(g_i)-v_{\mathfrak p}(\rho)
   \quad(\mathfrak p\in S)\}.
 \tag{3}
$$

其衰退锥恰为 $\mathcal C$。设 $M_g$ 为 $\mathcal P_g\cap\mathbb Z^r$ 在 $\mathbb Z^r/(V\cap\mathbb Z^r)$ 中占的陪集数。

给 $V$ 归一化体积，使 $V\cap\mathbb Z^r$ 的余体积为 1。设

$$
\lambda_\sigma(x)=\sum_j x_j\log|\sigma(\gamma_j)|,\qquad
 \mathcal D=\{x\in\mathcal C:\lambda_\sigma(x)\le1\text{ 对每个嵌入 }\sigma\}.
$$

$\mathcal D$ 紧且在 $V$ 中有正体积。事实上，在 $\mathcal C$ 中所有 $\lambda_\sigma\le0$ 时，由乘积公式可知所有有限处与无限处的对数都为零。对数映射在自由格的实张成上单射，见[高度格说明](PAIR-MOVING.md)。因此此方向只能是零。零维时取点的体积为 1。

**引理。** 对固定 $g$ 和任意固定 $c>0$，允许的不同 $y\in I_g\cap\rho\Gamma$ 中满足 $\max_\sigma|\sigma(y)|\le cB$ 的个数为

$$
|\mu_\Gamma| M_g\,\operatorname{vol}_V(\mathcal D)(\log B)^t
       +o_g((\log B)^t).                                      \tag{4}
$$

若 $t=0$，左边最终为相应常数。

**证明。** 有理多面体 (3) 是有界多面体加 $\mathcal C$（非空时）。这可由取直线部分的有理补空间、枚举该补空间中顶点和射线得到。矩阵固定，克拉默法则使有界部分半径为 $O(1+h_g)$，其中 $h_g=h([g])$。商空间中整数格的像离散，故 $M_g\ll(1+h_g)^{r-t}$。每个非空陪集取一个合格整数点为原点。限制在该陪集，(3) 中在 $V$ 上恒为零的左端只给自动成立的约束。其余不等式的常数项在除以 $\log B$ 后趋零。无限处不等式的右端则趋于 1。所得凸体在固定有界区域内，除极限多面体边界外指示函数逐点稳定。内外各以固定薄层逼近，格点黎曼和给出 (4)。不同的扭元及自由指数产生不同的 $y$。

## 3. 单个方向的全部贡献

令 $W_g=\ker g,\ w_g=w(W_g)$，记 $N_g(B)$ 为该方向所有允许平移在整基盒内的总点数。不同平移互不相交。对固定 $g$，任何有贡献的 $y$ 都满足 $\max_\sigma|\sigma(y)|\le c_g B$。另一方面若 $\max_\sigma|\sigma(y)|\le\varepsilon B$，取 $a=(y,0,\dots,0)$ 作为实线性空间中的平移代表，整基坐标的模至多 $C_K\varepsilon B$。这里不要求这一代表为整点，只用来比较截面。因 $y\in I_g$，截面上有其他整点代表。将中心盒缩放 $1\pm C_K\varepsilon$ 可从两边夹住平移截面在投影坐标中的体积。

用[单截面的统一格点界](PAIR-INCIDENCE.md)和 (4)，在两个门槛 $\varepsilon B$ 与 $c_g B$ 之间的平移数为 $o_g((\log B)^t)$。令 $\varepsilon$ 趋零得到

$$
\lim_{B\to\infty}\frac{N_g(B)}{B^s(\log B)^t}
  =|\mu_\Gamma|\operatorname{vol}_V(\mathcal D)\, M_g w_g .
 \tag{5}
$$

## 4. 为何可以把无穷多个方向的主项相加

需要统一上界。能在盒内出现的平移均满足
$\lambda_\sigma(n)\le\log B+O(1+h_g)$。配合 (3)，得到

$$
\|n\|\ll1+\log B+h_g .
$$

若不然，按 $\|n\|$ 归一取极限方向，会在 $\mathcal C$ 中得到所有无限处对数都不正的非零向量。故有贡献的平移数至多

$$
O\big((1+h_g)^{r-t}(1+\log B+h_g)^t\big).
 \tag{6}
$$

这用了每个 $V$ 陪集内的 $t$ 维格点个数上界。

由[定理 2](PAIR-SPECIALIZE.md)，把常数项 $-\rho$ 和方向坐标 1 补入，**全体盒内解**可由原族的 $O((1+\log B)^{kr})$ 个仿射截面覆盖。逐个用格点估计，全部 $O(B^{s-1})$ 的误差之和是 $o(B^s)$。单截面体积贡献至多 $2^s B^s/q_{W_g}$。结合 (6)，除以 $B^s(\log B)^t$ 后，所有 $h_g>H$ 的已选截面贡献不超过

$$
C\sum_{h_g>H}(1+h_g)^r/q_{W_g}+o(1).
$$

由[方向衰减式 (5)](PAIR-INCIDENCE.md)，此尾和随 $H$ 趋于无穷而消失。这一步避免对无穷多个截面逐个累计边界误差。

固定有限多个方向时，平移数各为 $O_g((1+\log B)^t)$。不同方向的两截面有理交维至多 $s-d$，故除去交叠不影响主项。以这些有限方向给下界，再由上段尾和给上界，即得 (2)，其中

$$
C_\rho=|\mu_\Gamma|\operatorname{vol}_V(\mathcal D)
       \sum_{g\in\{1\}\times\Gamma^{k-1}} M_g w_g.
$$

若至少有一组整系数解，对应的 $M_g\ge1$，主项为正。

## 5. 两个可以手算的常数

取 $K=\mathbb Q,k=2,\rho=1$。对 $\Gamma=2^\mathbb Z$，各 $M_g=1$，$\operatorname{vol}\mathcal D=1/\log 2$。利用[齐次例子](PAIR-INCIDENCE.md)，得到 $Z(B;1)\sim (6/\log2)B\log B$。

对 $\Gamma=(2/3)^\mathbb Z$，法向量 $(1,(2/3)^j)$ 允许的平移指数介于 $0,j$ 之间（含端点，顺序可反），故 $M_g=1+|j|$，而 $w_g=2/3^{|j|}$。得到
$Z(B;1)\sim (2+4\sum_{j\ge1}(j+1)3^{-j})B=7B$。
最后这个例子同时表明，非零右端可以改变首项系数而不引入对数。

## 6. 可直接运行的二元检验

计算程序接受互素整数 $a>b\ge1$ 生成的 $\Gamma=\langle a/b\rangle$。交换两个变量可使 $j\ge0$。当 $b>1$ 时，乘 $b^j$ 后得到
$b^j x+a^j y=a^k b^{j-k}$，其中 $0\le k\le j$。故 $a^k\mid x,\ b^{j-k}\mid y$。两坐标非零时只需枚举 $a^k,b^{j-k}\le B$，轴上只有坐标 1，已由 $j=0$ 覆盖。若 $b=1$，方程为 $x+a^j y=a^k$，$k\ge0$。对非轴解，若 $a^j>B$，则 $a^k\le B$，否则 $x$ 被大于 $B$ 的幂整除。于是 $a^j\le2B$，而轴上的幂也已由 $j=0$ 覆盖。算法按直线内的整数参数区间求交，再按已有各直线的整数交点去重。

```python
from tools.affine_units import homogeneous, shifted, shifted_bounds, shifted_points
assert homogeneous(2, 1, 100) == 589
assert shifted(3, 2, 100) == len(shifted_points(3, 2, 100))
lo, hi, lines = shifted_bounds(3, 2, 3**200)
assert lo <= hi and lines == 41163
```

`shifted_bounds` 逐条求和作上界，再减去所有不同直线对数作下界，每对至多相交一次。它对极大盒给出严格整数区间，显示时才转为小数。复核程序还从原始未归一方程独立枚举小指数作对照。
