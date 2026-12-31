# 用有限计数矩阵求逐素因子筛的门槛

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-d)　·　[E13　数位筛与平方比较](../five-research/E.md#e13)

[筛权定义和初步界](DIGITAL-FACTORS.md) · [数位筛](DIGITAL-SIEVE.md) · 矩阵复算 · [平方根项的数值界](DIGITAL-CONSTANT.md)

**结论。** 在[逐素因子规则](DIGITAL-FACTORS.md)中，允许任意除数系数。给定 $k$，即使系数依赖全部素因子及位数，仍然可以把正主项的最佳门槛夹在同一批有限矩阵给出的两条界之间，宽度可以任意小。达到上界的构造同时满足数位转移。矩阵的每个状态只记录每一档有多少个素因子。

以下在 $\{0\}\cup\{1/\sqrt k:k=1,2,\ldots\}$ 上定义一个可由有限算术逐步逼近的函数 $C(\theta)$。对任意固定整数 $k\ge1$，令 $\theta=1/\sqrt k$。有

$$
\boxed{\displaystyle R_k^{\rm all}=
  \left\lfloor k\log(2k)+\sqrt k\, C(1/\sqrt k)\right\rfloor .} \tag{1}
$$

$C$ 在零连续，因而

$$
R_k^{\rm all}=k\log(2k)+C(0)\sqrt k+O(k^{3/7}). \tag{2}
$$

这里 $k$ 先固定并让位数趋于无穷，最后才让 $k$ 增大。式 (1) 是实数门槛的恒等式，若极接近整数，低精度的数值夹逼未必能确定取整结果。式 (2) 中的常数有[单独的有理界](DIGITAL-CONSTANT.md)。这两条结果都针对指定的等额扣分、平方支撑及严格正主项条件。

## 1　矩阵与误差

取 $\epsilon>0$，设

$$
T_\theta=\int_\epsilon^\infty\frac{du}{u(u+\theta)},\qquad
L_\theta=\int_0^\epsilon\frac{u\,du}{u+\theta}.
$$

$\theta>0$ 时分别为 $\log(1+\theta/\epsilon)/\theta$ 和 $\epsilon-\theta\log(1+\epsilon/\theta)$，$\theta=0$ 时为 $1/\epsilon$ 和 $\epsilon$。

从 $\epsilon$ 起按端点 $a_1=\epsilon<b_1=a_2<\cdots<b_J=B$ 分段，$B>4/\epsilon$，令
$h=\max_j(b_j-a_j)$，$\ell_j=\log(b_j/a_j)$。
对给定 $0\le r\le4/\epsilon$，取有限个非负整数向量

$$
\mathcal N(r)=\{n:\ \sum_j a_j n_j\le r\}.
$$

定义对称矩阵 $H_\theta(r)$。对角元为 $\theta|n|$，$|n|=\sum n_j$，相邻状态 $n$ 和 $n+e_j$ 之间的两个元均为 $-\sqrt{(n_j+1)\ell_j}$，其余为零。定义

$$
B_\theta=T_\theta+\min_{0\le r\le4/\epsilon}
       \{r+\lambda_{\min}(H_\theta(r))\} .\tag{3}
$$

只需取 $r=\sum a_j n_j$，因为状态不变时花费随 $r$ 按斜率 1 增长。最低特征值可用非负向量取到，将每个坐标换成绝对值只会降低二次型。

我们将证明

$$
B_\theta\le C(\theta)\le
 B_\theta+\frac{4h}{\epsilon^2}+\lambda_* L_\theta^{1/3}, \tag{4}
$$

其中 $\lambda_*<2.339$ 是[半直线变分问题中的 Airy 常数](DIGITAL-AIRY.md)。也可以只用 $U(w)=w e^{-a w}$ 并优化 $a$，把常数替换为 $3(3/4)^{2/3}<2.477$。取 $h=o(\epsilon^2)$ 后令 $\epsilon\downarrow0$，(4) 就唯一确定了所需的 $C(\theta)$。对式 (1) 只需在 $\theta=1/\sqrt k$ 处使用这一逼近。

## 2　将对数高度分为两段

沿用[逐因子界第 1 节](DIGITAL-FACTORS.md)的 $s,y,g,f_p,M,Q$ 与支撑 $t_d\le s$。下文用新的刻度

$$
b>0,\quad \beta=b/s,\quad x_p=\beta\log p/\log y,\qquad u_p=x_p/\sqrt k.
$$

这里的 $u_p$ 已重标度。整个支撑条件变成 $\sum_{p\mid d}u_p\le b/\sqrt k$。下界用 $b=k$，上界则会对 $b$ 取平均。把 $u_p\le\epsilon$ 称作小段，写 $d=d_0d_1$，分别取小段和其余素因子。固定 $d_0$ 后还可分配的高度为

$$
r=b/\sqrt k-\sum_{p\mid d_0}u_p .
$$

以下所有加权均值 $\langle\cdot\rangle$ 以 $g(d)a_d^2/M$ 为概率。

先将素数范围临时扩大到 $u_p\le D$，其中 $D>\max(B,\beta/\sqrt k)$ 固定。在 $p>y$ 时有 $a_{pd}=0$，所以只须从扩大后的 $Q/M$ 减去
$k\log(D\sqrt k/\beta)+o(1)$。这一做法也覆盖 $b$ 很小、原筛限落在小段内的情形。

小段用[逐边配方](DIGITAL-FACTORS.md)的式 (4)。除以 $M$，主项为 $k\log(1+\sqrt k\epsilon)-b+\sqrt k\langle r\rangle$，配方的最后一项一致为 $o(1)$，非负平方余项除以 $\sqrt k M$ 后记为 $E_0$。对 $u_p>\epsilon$ 则直接写 $v_d=\sqrt{g(d)}a_d$。每条边为

$$
f_p v_d^2+(1-f_p)v_{pd}^2-2\sqrt{f_p(1-f_p)}\,v_dv_{pd}.
$$

对每个 $p$，对角部分给 $f_p M+(1-2f_p)\sum_{p\mid d}v_d^2$。这段的 $f_p$ 一致趋零，而每个支撑内除数最多有 $b/(\epsilon\sqrt k)$ 个这样的因子。故对角和除以 $M$ 为 $k\log(D/\epsilon)+\langle\omega(d_1)\rangle+o(1)$。

令 $A$ 为所有大段边的 $\sqrt{f_p(1-f_p)}\,v_dv_{pd}$ 之和除以 $\sqrt k M$。合并常数得到精确到 $o(1)$ 的等式

$$
\frac Q M=k\log(b/s)-b+\sqrt k\left[
T_\theta+\left\langle r+\theta\omega(d_1)\right\rangle-2A+E_0\right]+o(1).
\tag{5}
$$

对固定 $b,\epsilon,k,s$，误差一致于所有非零系数向量。式 (5) 的优点是 $b$ 只在方括号外出现为一个容易取最大值的函数，并通过支撑影响括号内的可选状态。

## 3　压缩任意系数，给出限制侧

取 $b=k$。按 $d_0$ 分组，零质量的组跳过。先看 $r>4/\epsilon$ 的组。在组内以本组质量归一化。用 Cauchy 不等式给边的左端分配 $f_p/(ku_p)$，右端分配 $u_p(1-f_p)$。前者的素数和至多 $1/\epsilon+o(1)$，后者在每个除数上求和至多 $r$。故这组的 $A$ 至多 $\sqrt{r/\epsilon}+o(1)$，而 $r-2\sqrt{r/\epsilon}\ge0$。只取空状态就能做到 (3) 中的 $T_\theta$，这些组不影响下界。

其余各组都满足 $0\le r\le4/\epsilon$，故所有实际大段素因子都在表内。把 $v_d$ 按各段的计数 $n$ 分组，记每个组的二范数为 $w_n$。只要有质量就有 $\sum a_j n_j\le r$。对从 $n$ 到 $n+e_j$ 的边，再用一次 Cauchy 不等式，得到

$$
\frac1{\sqrt k}\sum_{d,p}\sqrt{f_p(1-f_p)}\,v_dv_{pd}
\le
\sqrt{\left(\sum_{a_j<u_p\le b_j}f_p/k\right)(n_j+1)}
\ w_nw_{n+e_j}.
$$

右端的 $n_j+1$ 来自较大除数可以删去这一段的任何一个素因子。由对数加权素数和，括号内的和为 $\ell_j+o(1)$。所有组的状态数一致有界，所以总误差为 $o(1)$ 倍的总质量。丢去 $E_0$，用 (5) 得

$$
\liminf Q/M\ \ge\ k\log(k/s)-k+\sqrt k B_\theta . \tag{6}
$$

这里不要求同一计数下的除数有相同系数，也不需要假设平滑。

## 4　由有限向量构造真实筛权

在 (3) 中选取一个最小点 $r_*$ 及非负单位向量 $w_n$，状态集外令 $w_n=0$。记

$$
P=r_*+4h/\epsilon^2,\qquad
c_n=w_n\sqrt{\prod_j n_j!/(k\ell_j)^{n_j}} .
$$

每个允许的 $n$ 至多有 $4/\epsilon^2$ 个因子，所以即使各段的实际高度都取右端，也有 $\sum b_j n_j\le P$。

固定一个非负、非零、支撑紧含于 $(0,\infty)$ 的光滑函数 $U$，在其余地方取零。对每个固定 $b>0$ 按第 2 节划分素数，定义

$$
a_{d_0d_1}=U(r-P)\prod_{p\mid d_0}\frac1{1+x_p}\ c_{n(d_1)}. \tag{7}
$$

$d_1$ 若含表外的更大因子，系数直接取零。$U$ 在 $r\le P$ 时不给贡献，故支撑条件成立。各系数一致有界。小段内新增一个素因子时，$U$ 的自变量只变动 $u_p$，乘积多一个 $1/(1+x_p)$，总差分为 $O_{b,k,\epsilon,U}(u_p)$，常数还可依赖固定的表。其余段中 $u_p>\epsilon$，由有界性给出同一类型的差分界。这正是数位转移所需的条件。

### 4.1　计数向量的质量和交叉项

对段 $j$，$\sum g_p\to k\ell_j$，$\sum g_p^2\to0$。展开固定次幂，出现重复素数的项总计 $o(1)$。因此

$$
\sum_{d_1:\, n(d_1)=n}g(d_1)\ \longrightarrow\,
\prod_j (k\ell_j)^{n_j}/n_j!.
$$

乘以 $c_n^2$ 后恰好趋于 $w_n^2$。交叉项中对 $p$ 求和前有
$\sqrt{f_p(1-f_p)}\sqrt{g_p}=f_p$。已选素数的遗漏一致为 $o(1)$，因为每个状态的素因子数有固定上界。因此由 $n$ 到 $n+e_j$ 的交叉项在除去公共小段质量后趋于

$$
\frac{k\ell_j}{\sqrt k}\left(\prod_i\frac{(k\ell_i)^{n_i}}{n_i!}\right)c_nc_{n+e_j}
=\sqrt{(n_j+1)\ell_j}\,w_n w_{n+e_j}.
$$

于是 (6) 中对每条边用 Cauchy 的代价可以同时补回。

### 4.2　小段损失

记 $Z_y=\prod_{u_p\le\epsilon}(1+g_p/(1+x_p)^2)$。它与 $G$ 同阶，因为 $\sum_{u_p\le\epsilon}g_p x_p=O_{k,b,\epsilon,s}(1)$，而小段上限是 $y$ 的一个固定正次幂。以概率 $g_p/((1+x_p)^2+g_p)$ 独立选入小段素数，记 $Y_y$ 为选中素数的 $u_p$ 之和。仿照[逐因子界第 4.1 节](DIGITAL-FACTORS.md)的对数乘积计算，有 $Y_y\Rightarrow Y$ 且

$$
\mathbb E e^{-tY}=\exp\left(\int_0^\epsilon
   (e^{-tu}-1)\frac{du}{u(u+\theta)^2}\right).
$$

这是因为 $f_p$ 的极限测度为 $k\,du/u$，而 $(1+x_p)^{-2}=\theta^2/(u_p+\theta)^2$。$Y$ 的分布不含 $b$。以下只在固定 $\theta=1/\sqrt k>0$ 时取这个极限。

令 $r_b=b/\sqrt k-Y$，$m_b=\mathbb E U(r_b-P)^2$。由前节，$M/Z_y\to m_b$。对小段边，配方余项中的乘积因子恰好消掉，只余 $U$ 的平移差。对 $m_b>0$ 有

$$
\lim m_b E_0=\int_0^\epsilon
\mathbb E\big(U(r_b-P-u)-U(r_b-P)\big)^2\frac{du}{u(u+\theta)} . \tag{8}
$$

这里由 $f_p/(\sqrt k(1+x_p))$ 得到积分核。将排除 $p$ 的分布换回全部分布且去掉单个归一化因子，误差为 $O(\sum f_pg_p u_p^2)=o(1)$。在 $u$ 靠近零处由 $U$ 的 Lipschitz 性控制，在远离零的部分用有限网取极限。若 $m_b=0$，仍可直接使用 (8) 的非负右端作为未归一化代价，无需将它除以零。

### 4.3　为什么能选到同一个固定高度

对所有 $b>0$，$k\log(b/s)-b\le k\log(k/s)-k$。其余项先乘 $m_b$，再对 $db/\sqrt k$ 积分。固定 $Y$ 后，变量 $v=b/\sqrt k-Y-P$ 的取值覆盖 $[0,\infty)$。因此总质量为 $\int U^2$，$r_b$ 项为 $P\int U^2+\int vU(v)^2\,dv$。式 (8) 的总贡献至多

$$
\int_0^\epsilon u^2 \|U'\|_2^2\,\frac{du}{u(u+\theta)}
=L_\theta\|U'\|_2^2,
$$

这里用了全直线上平移差的积分表示及 Cauchy 不等式。于是对任意预给的正误差，都能选一个 $m_b>0$ 的固定 $b$，使得

$$
\lim Q/M\le k\log(k/s)-k+\sqrt k
\left[B_\theta+\frac{4h}{\epsilon^2}+
\frac{\int v U^2 + L_\theta\int |U'|^2}{\int U^2}\right]
$$

加上该误差。零质量的参数只会增加非负代价。取下确界并按 $L_\theta^{1/3}$ 缩放，最后的比值趋近 $\lambda_* L_\theta^{1/3}$。用非负光滑函数不会改变下确界，可先取绝对值，再卷积光滑化。该 $b$ 在令 $y$ 变化以前固定，且 $M\asymp G$。由差分界可在最后把小素数修正取到任意小。

## 5　闭合与取极限

固定 $s$，把所有允许的非零除数系数序列的 $\limsup Q/M$ 取下确界，减去 $k\log(k/s)-k$ 再除以 $\sqrt k$。式 (6) 和第 4 节将这个数夹在 (4) 两端。若把 $\limsup$ 换为 $\liminf$，或只允许满足数位转移条件的系数，两侧仍然一样。让误差趋零，所得数与 $s$ 无关，记为 $C(1/\sqrt k)$。

再令 $s$ 从左趋于 $1/2$。严格正主项要求 $R+1$ 严格大于 $k\log(2k)+\sqrt k C(1/\sqrt k)$。反过来只要严格大于，就可依次选取 $s$、分段、向量、$U$、$b$，再取 $1+2s<v<2$ 和充分小的 $\tau>0$。此门槛大于 $k$ 可由[配方下界](DIGITAL-FACTORS.md)看出。故最小整数正是 (1)，门槛恰为整数时也成立。

对固定分段，(3) 是有限个连续函数的最小值，$\theta\downarrow0$ 时收敛到 $B_0$。代入 (4) 并利用 $L_\theta\le\epsilon$，得 $C(1/\sqrt k)$ 的上下极限之差至多 $4h/\epsilon^2+\lambda_*\epsilon^{1/3}$。这可任意小，因而极限 $C(0)$ 存在并满足 (4)。

还可得到显式收敛速度。对同一张表，
$0\le T_0-T_\theta\le\theta/(2\epsilon^2)$，由积分核相减即知。每个状态 $|n|\le4/\epsilon^2$，故新对角项造成的最小特征值增量属于 $[0,4\theta/\epsilon^2]$。取两种参数各自的最小值后

$$
-\frac{\theta}{2\epsilon^2}\le B_\theta-B_0\le\frac{4\theta}{\epsilon^2}.
$$

在 (4) 中先固定 $\epsilon$ 并令 $h\downarrow0$，再取 $\epsilon=\theta^{3/7}$，得到
$-2.839\,\theta^{1/7}\le C(\theta)-C(0)\le 6.339\,\theta^{1/7}$。
代入 $\theta=1/\sqrt k$，并计入下整的至多 1，即得 (2)。这项估计强调收敛速度，对小维数不如专用证书。

## 6　可计算性

给定 $\epsilon,h$ 为有理数，各状态的出现时刻可精确排序。对数可用级数及尾界外包，开方可用整数平方比较。对每个有限对称矩阵，最低特征值可在有理区间上用二次型正定性二分。若恰好撞到特征值，可同时测试两个不同的分点并缩小区间。矩阵元的误差可用最大绝对行和界控制。这样对给定正误差总能给出有限的上下界，状态数可能很大。

复算脚本只在所给网格上作有理数核验。实际使用时，小维数常可直接用[幂和权](DIGITAL-POWERS.md)给出更经济的构造，矩阵法的价值在于能限制任意除数系数，并且误差有可证明的收敛方向。
