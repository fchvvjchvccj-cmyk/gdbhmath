# 用有限个单侧迹估计控制谱半径

整理　**Le Cao**　·　[首页](../../README.md) · [总索引](../README.md) · [数学笔记](README.md) · [30　稀疏幂迹与共轭计数](../INDEX.md#t30)

[数学资产索引](../MATH-ASSETS.md) · 线性递推、矩阵、闭路计数、指数和

**来源。** 本地 `41d3307d8:lean/Conjectures/Goldbach/Deligne1974RamanujanPeterssonTauBound/PrimePower.lean` 的 `tau_square_bound_of_evenTraceGrowth` 将一个二阶递推的目标化为偶次迹的单侧增长界。原分支要求对所有充分大的偶次幂有估计。下面的纸面推论适用于任意维数，给出一组足够的稀疏采样位置。这里只做归约，所需的上界仍要从问题本身取得。

## 有限次幂判据

**后续改进。** [最短连续采样与极端谱分类](TRACE-HORIZON.md)把一般复矩阵的次数降到 $4d$，实矩阵只需 $2d$，奇数维实矩阵配偶数步长时还能再缩短。下文保留原来与维数无关的常数及任意正实权的版本。

设 $A$ 是 $d\times d$ 复矩阵，$d\ge1$，谱半径为 $R$。取**任意**正整数 $N$。总有 $1\le k\le 8d-1$ 使

$$
\boxed{\operatorname{Re}\operatorname{tr}(A^{Nk})\ \ge\ \tfrac18 R^{Nk}.}
$$

因此只掌握 $U_k\ge\operatorname{Re}\operatorname{tr}(A^{Nk})$ 也可推出

$$
R\le\max_{1\le k\le8d-1}(8\max(0,U_k))^{1/(Nk)} .
$$

无需矩阵可对角化。把矩阵写成上三角形，迹就是按代数重数计算的特征值幂和。这里的常数为便于证明选取，没有证明最优。

## 证明

若 $R=0$ 结论直接成立。否则令 $z_j=(\lambda_j/R)^N$，将一个模为 1 的项排在首位，写 $z_1=e^{i\theta}$。记 $M=8d-1$，$b_k=1-k/(M+1)$。对 $|z|\le1$ 有

$$
K(z)=1+2\sum_{k=1}^M b_k\operatorname{Re}(z^k)\ge0,\qquad K(1)=M+1 .
$$

例如取独立单位复数 $\xi_i$，各自均值为 $z$，只需在一个方向和反方向之间按 $(1\pm|z|)/2$ 取样。展开 $\mathbb E|1+\xi_1+\xi_1\xi_2+\cdots+\xi_1\cdots\xi_M|^2/(M+1)$ 即得 $K(z)$。

取非负系数 $a_k=b_k(1+\cos k\theta)$。则

$$
1+\sum_{k=1}^M a_k\operatorname{Re}(z^k)
=\tfrac12 K(z)+\tfrac14 K(ze^{i\theta})+\tfrac14 K(ze^{-i\theta}).
$$

对 $z_j$ 求和，右端至少有首项对应的 $K(1)/4=2d$，其余非负。减去左端常数 $d$ 后，加权和至少为 $d$。因 $\sum_k a_k\le 2\sum_k b_k=M$，至少一个 $k$ 满足 $\operatorname{Re}\sum_j z_j^k\ge d/M>1/8$。乘回 $R^{Nk}$ 即得。证明中的 $\theta$ 只用于保证存在性，验证时无须知道最大特征值的辐角。

## 可以放宽哪些输入

1. **只在几批次数上有估计。** 固定 $d$。对任意 $x>R_0\ge0$，若存在无界的正整数序列 $N$，沿该序列对 $1\le k\le8d-1$ 都有 $\operatorname{Re}\operatorname{tr}(A^{Nk})\le C_N x^{Nk}$，其中 $C_N\ge1$、$\log C_N=o(N)$，则 $R\le R_0$。因为 $R\le x(8C_N)^{1/N}$。可让 $N$ 全为偶数或某个既定模数的倍数。
2. **只有正权幂和。** 对 $S_m=\sum_j w_j\lambda_j^m$，若 $w_j>0$，置 $W=\sum w_j$、$w_*=\min w_j$，把 $M$ 改为 $\lceil8W/w_*\rceil-1$。相同证明给某个 $k$ 满足 $\operatorname{Re} S_{Nk}\ge(w_*/8)R^{Nk}$。若允许相反权重，同一根可被完全抵消。
3. **只有递推式。** 二阶特征多项式 $X^2-tX+D$ 的两根幂和满足 $s_0=2,s_1=t,s_{m+2}=t s_{m+1}-D s_m$。当 $t$ 实、$D>0$，$R\le\sqrt D$ 等价于 $t^2\le4D$。若超界，两根为同号实数，任意一个偶次幂的迹就至少为 $R^{2m}$。此特例只需任意无界偶数子序列，连同一批内的其他倍数都可省去。

## 判断现有资料够不够

* **图和自动机。** 非负邻接矩阵的幂迹数带起点的闭路。可用有限个带证明的闭路上界控制谱半径。无限制起点和终点的路径数还可能有多项式因子。转移矩阵依输入变大时，要重新代入 $8d-1$ 核算所需最高次幂。
* **消去已知主项。** 若扣除的幂和确实对应一批特征值，保留下来的项仍有正重数，可直接应用。只知道形式上的两个迹之差，须查符号。
* **任意无界子序列可能失败。** 取实矩阵的特征值为 $R e^{\pm 2\pi i/3}$，在所有 $m=2^j$ 上迹都是 $-R^m$。即使全用偶次幂，单侧上界 0 也允许任意大的 $R$。这说明二阶实根的特殊论证为何不能直接推广。
