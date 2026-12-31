# 同一组平衡符号，同时控制三角和误差与全部频率

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-b)　·　[14　指定缺口与约数恒等式的稳定性](../INDEX.md#t14)

2026-12-16 · [数学资产库](../MATH-ASSETS.md) · [成对删点](PAIRED-DELETIONS.md) · [半次跳跃](HALF-JUMP.md) · [原来的端点抽样](ONE-ENDPOINT.md) · [欧拉因子](TWISTED-PRIME-WEIGHTS.md)

**任务。** 相邻分拆共用一个符号时，每组内部的二次贡献可精确计算。组间还要抵消。为了保留每个固定模数的数据，本篇允许同一批符号必须正负各半，明确扣除由此产生的相关项。以下为无条件的概率存在性证明，待独立复核。

## 1. 两种设置和共同结论

- **单个指定目标。** 任取偶数 $N\ge6$，暂不处理素数中点。在其余分拆上使用[半次跳跃篇第 2 节](HALF-JUMP.md)的四点组和至多一个二点组，组符号相互独立、正负等概率。
- **无穷多个所选目标。** 使用[成对删点篇第 2 至 5 节](PAIRED-DELETIONS.md)。每个满批在正负各半的排列中均匀选择。不同满批、余批中的各个组以及二点组相互独立。余批中的各个组和二点组分别等概率取正负。

写 $v_g$ 为去掉随机符号的单组素数列。对每个正整数 $k$，令 $f_g(p^k)=v_g(p)\log p$，其他整数取零。记

$$
e=\sum_g\xi_g f_g,\qquad z=\Lambda-1,\qquad
T_{a,b}(m)=\sum_{i,j\ge1,\ i+j\le m}a(i)b(j),\quad T_a=T_{a,a},\qquad L_m=\log(2m).
$$

存在一份符合要求的符号，使对所有 $m\ge1$ 和两个符号同时有

$$
\boxed{\displaystyle
T_{z\pm e}(m)-T_z(m)=\sum_N R_N(m)+O(m\exp(-c\sqrt{L_m})).}
\tag{1}
$$

$R_N$ 是[半次跳跃篇式 (2)](HALF-JUMP.md)给出的显式函数。单目标设置中和式只有一个 $N$，隐含常数不依赖目标。多目标时每个 $m$ 至多见到一个非零主项。这个论证只使用该篇第 2 节的组内计算，不使用依赖本篇的最优性结论。

## 2. 单组估计和线性项

由二元组前缀至多切开一组的事实，对每个 $x\ge2$，

$$
\boxed{\displaystyle
\sum_g|P_{f_g}(x)|\ll L_x\log(2L_x),\quad
\sum_g\sum_{n\le x}|f_g(n)|\ll x,\quad
\sum_{n\le x}|f_g(n)|\le 4 L_x.}
\tag{2}
$$

第一条把[成对删点式 (5)](PAIRED-DELETIONS.md)用在每个 $x^{1/k}$，再求和。第二条因为素数支撑互不相交，总绝对质量至多 $\psi(x)$。第三条因为每个素数的所有幂到 $x$ 为止合计至多 $\log x$。$P_a(x)=\sum_{n\le x}a(n)$。

**线性项。** 记 $u_g=T_{z,f_g}(m)$。由 [DLMF 式 27.12.5](https://dlmf.nist.gov/27.12#E5) 分部求和并补入高次幂，
$\max_{t\le m}|P_z(t)|\ll m\exp(-c_0\sqrt{L_m})$，其中 $t$ 取整数。可将 $t\le\sqrt m$ 先用平凡界处理。将双线性和分别按两边的前缀来写，得到

$$
\begin{aligned}
\max_g |u_g|&\le 4L_m\max_{t\le m}|P_z(t)|,\\
\sum_g|u_g|&\le\sum_{n<m}|z(n)|\sum_g |P_{f_g}(m-n)|
\ll mL_m\log(2L_m).
\end{aligned}
$$

所以对某个 $c_1>0$ 有 $\sum_g|u_g|^2\ll m^2\exp(-c_1\sqrt{L_m})$。

**满批内部的抽样。** 先在每个满批均匀配成无序两两匹配，再对每对独立选择谁取正号。所得符号分布置换不变，恰为均匀的正负各半排列。固定匹配后，线性项的系数由两两之差给出，平方和至多变为原来的两倍。余下独立组不变。由 $\cosh t\le e^{t^2/2}$ 及指数 Markov 不等式，

$$
\Pr\left(\left|\sum_g\xi_g u_g\right|>s\right)
\le 2\exp\left(-\frac{s^2}{4\sum_g|u_g|^2}\right)
\tag{3}
$$

对实系数成立，零平方和时左端为零。此界与匹配无关。取 $s=m\exp(-c_1\sqrt{L_m}/4)$，失败概率比任意固定负幂 $m^{-B}$ 小，起点可统一选取。

## 3. 平衡条件如何影响二次均值

独立符号下 $\mathbb E T_e=\sum_g T_{f_g}$。同一个大小为 $b$ 的满批内，两个不同符号的乘积均值为 $-1/(b-1)$，由 $(\sum\xi_g)^2=0$ 和交换对称性可得。因此

$$
\mathbb E T_e(m)=\sum_g T_{f_g}(m)
-\sum_{\mathcal B}\frac1{|\mathcal B|-1}
\sum_{\substack{g,h\in\mathcal B\\g\ne h}}T_{f_g,f_h}(m).
\tag{4}
$$

外层只对满批求和。固定 $m$ 时只涉及有限个有贡献的组。由 (2)，

$$
\sum_{g,h}|T_{f_g,f_h}(m)|
\le\sum_{n<m}\sum_g |f_g(n)|\sum_h|P_{f_h}(m-n)|
\ll m L_m\log(2L_m).
$$

若批中首坐标尺度满足 $2^k\ge\sqrt m$，则 $b_k^{-1}\ll \exp(-c_2\sqrt{L_m})$。其余满批的首坐标 $A<2\sqrt m$，不同组首坐标各不相同。对这些组作为第一列，在上式只需用 $O(\sqrt m L_m)$ 的质量，足以控制小批的全部影响。由此 (4) 的修正项为 $O(m\exp(-c_3\sqrt{L_m}))$。即使不同满批有相同大小，也没有合并其协方差。

由[半次跳跃篇式 (3)](HALF-JUMP.md)及其高次幂修正，$\sum_g T_{f_g}(m)=\sum_N R_N(m)+O(\sqrt m L_m^2+L_m^3)$。这里含有 $p\le\sqrt m$ 的组总共至多 $\sqrt m$ 个，每个已开始的目标在素数部分只损失 $O(L_m^2)$，由选点间隔，已开始的目标个数至多 $O(L_m)$。尚未开始的目标 $N$ 若所有端点都大于 $m$，则 $m<N/2$，其主项也为零。

## 4. 二次项同时集中

把一个满批看成一个独立随机变量，其他独立组各为一个变量。任何在 $[1,m]$ 有点的批均有 $2^k\le m$，所以其大小至多 $B_m=C\exp(C\sqrt{L_m})$，有贡献的变量至多 $m$ 个。改变其中一个变量，将 $e$ 换成 $e'$，由 (2)，

$$
|T_{e'}(m)-T_e(m)|=|T_{e'-e,e'+e}(m)|
\ll B_m L_m^2\log(2L_m)=:D_m ,
$$

其中 $D_m$ 取足够大的常数倍。依次揭示各变量，当前条件期望相对上一步的增量均值为零、绝对值至多 $D_m$。由指数函数的凸性，在 $[-D_m,D_m]$ 上用两端的弦控制，其条件指数矩至多 $\cosh(tD_m)\le\exp(t^2D_m^2/2)$。逐步相乘，得到

$$
\Pr(|T_e(m)-\mathbb E T_e(m)|>s)
\le2\exp(-s^2/(2mD_m^2)).
$$

取 $s=m^{3/4}$，失败概率可求和，因为 $D_m=m^{o(1)}$。结合第 2 节，存在绝对 $m_0$ 使全部 $m\ge m_0$ 的总失败概率小于 $1/4$。选中一份符号后，用 $T_{z\pm e}=T_z+T_e\pm2T_{z,e}$，并为有限初段放宽统一常数，得到 (1)。只需可数个有限随机空间的独立选择。也可对任意有限多个 $m$ 先选符号，再用对角子列固定每一批的结果。

## 5. 同时保留全部频率和截断点

在多目标设置中，可以让同一份 $e$ 还满足

$$
\boxed{\displaystyle
\sup_{\alpha\in\mathbb R,\ q\ge1,\ a\bmod q}
\max_{1\le t\le X}
\left|\sum_{\substack{n\le t\\n\equiv a\bmod q}}
e(n)\exp(2\pi in\alpha)\right|
\ll \sqrt{X L_X}.}
\tag{5}
$$

由[成对删点第 1 节](PAIRED-DELETIONS.md)，有贡献的组至多 $O(X/L_X^2)$，因为每组必须有一个不大于 $X$ 的改动素数。每组对任意模长至多 1 的线性测试的系数绝对值至多 $4L_X$，所以平方和 $O(X)$。对实部、虚部分别用 (3)，阈值取 $C_4\sqrt{X L_X}$，总失败概率可小于 $X^{-12}$。

在整数 $X$ 上取 $q\le X$、全部剩余类、全部整数截断点和间隔 $X^{-4}$ 的频率网格，合计 $O(X^7)$ 项。网格外用 $2\pi X^{-4}\sum_{n\le X}n|e(n)|\ll X^{-2}$ 补齐。$q>X$ 时每类至多一个点。对全部大 $X$ 求并集仍可将总失败概率控制在 $1/4$ 以下，故与 (1) 可同时成立。这里 (5) 是新旧权的差，未给真实素数自身的全频率平方根界。

## 6. 补回 2 处的规范化

对[欧拉乘积篇式 (2)](TWISTED-PRIME-WEIGHTS.md)的两份 $\Lambda_\sigma$，实际扰动为 $\sigma e+b_\sigma$。本节的 $b_\sigma$ 表示 2 处的系数改动，与欧拉乘积篇第 4 节的商系数分开记。它仅在 $2^k$ 上取 $(-1)^{k-1}c_\sigma^k\log2$，总绝对质量 $O(1)$。式 (5) 不受影响。对三角和，$T_{z,b_\sigma}$ 用第 2 节的素数定理余项，$T_{e,b_\sigma}$ 用 (2) 的前缀界，$T_{b_\sigma}$ 有界，故 (1) 的右侧也保持。$c_\sigma$ 可以在选完全部符号后再确定。
