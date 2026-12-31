# 比值可以任意接近 1，交叉项稳定性等价于多强的素数计数误差界

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-b)　·　[18　同零点改权与反推](../INDEX.md#t18)

2026-12-16 · [数学资产库](../MATH-ASSETS.md) · [同零点篇第 8 节](SAME-ZEROS.md) · [两段扰动](PRIME-WEIGHT-PROBES.md) · [消矩引理](MOMENT-CORRECTIONS.md) · [竖线均方判据](MELLIN-STABILITY.md)

**上轮余下的问题。** 若在 $\Re s\ge1/2$ 上把同零点函数与 ζ 的比值限制在常数以内，原来同向放大的二次项会消失到目标精度以下。剩下的交叉项能否仅凭这一条件控制？本篇在黎曼猜想（RH）下将这种普遍稳定性精确归约为素数计数误差的逐点上界。以下是条件等价关系的纸面证明，待独立复核。没有从 RH 单独证明任一更强的逐点上界。

## 1. 测试哪些改权

记 $L_X=\log(2X)$，$z(n)=\Lambda(n)-1$，$P_f(t)=\sum_{1\le n\le t}f(n)$，$T_{f,h}(N)=\sum_{a,b\ge1,\ a+b\le N}f(a)h(b)$，$T_f=T_{f,f}$。固定任意小的 $0<\epsilon\le1$ 及 $2/3\le\alpha\le1$。设

$$
\gamma=1-\alpha/2,\qquad
\beta=2\alpha/\gamma,\qquad
A_X=\sqrt X L_X^\alpha,\qquad B_X=\sqrt X L_X^{2-\alpha}.
$$

定义一类实扰动 $\mathcal C_{\alpha,\epsilon}$，每份 $e$ 必须同时满足以下条件。

1. 只改素数，$|e(p)|\le(\log p)/4$，$e(p)/\log p\to0$，并且
   $\sum_p |e(p)|/(\sqrt p L_p^\alpha)\le\epsilon/2$。
2. $E(s)=\sum_p(e(p)/\log p)p^{-s}$ 从 $\Re s>1/2$ 延拓为整函数，且 $E(1)=0$。
3. 对所有整数 $1\le H\le U$ 有

$$
\sum_{t=1}^U |P_e(t)|^2\ll_e U^2,\qquad
\frac1H\sum_{t=1}^U|P_e(t)-P_e(t-H)|^2
\ll_e U\log^\beta(2U/H).
\tag{1}
$$

因为 $L_p^\alpha/\log p\le2$，第一条使 $|E(s)|\le\epsilon$ 在 $\Re s\ge1/2$ 上成立，包括边界。令 $Z_\pm=\zeta\exp(\pm E)$，取可去延拓后，

$$
\sup_{\Re s\ge1/2}\left|Z_\pm(s)/\zeta(s)-1\right|\le e^\epsilon-1.
$$

两比值互为倒数。两函数保留全部零点、重数和极点留数。负对数导数的系数为 $\Lambda\pm e$，原函数有正乘性系数，后者的平均阶为 $X+O(\sqrt X)$，见[同零点篇第 5 节](SAME-ZEROS.md)的卷积证明，这次可直接取 $\sigma=1/2$。

## 2. 等价命题与量词

**假定 RH。** 对每个固定的 $(\alpha,\epsilon)$，下列三条等价。

1. $|\psi(x)-x|\ll B_x$ 对所有大 $x$ 成立，其中 $\psi(x)=\sum_{n\le x}\Lambda(n)$。
2. 每份 $e\in\mathcal C_{\alpha,\epsilon}$ 都有 $|T_{z+e}(N)-T_z(N)|=o_e(N L_N^2)$。
3. 每份 $e\in\mathcal C_{\alpha,\epsilon}$ 都有 $|T_{z+e}(N)-T_z(N)|\ll_e N L_N^2$。

第 3 条允许常数依赖整份改权。若第 1 条不成立，第 5 节会造出**一份固定的无限序列**，使两个符号的变化绝对值除以 $NL_N^2$ 都沿同一子列趋于无穷。这里辨认的是 $|T_{z\pm e}-T_z|$，不要求 $|T_{z\pm e}|-|T_z|$ 同向增加。

| $\alpha$ | 额外窗口条件中 $\beta$ 的值 | 第 1 条所需的误差上界 |
| --- | --- | --- |
| $1$ | $4$ | $O(\sqrt x\log(2x))$ |
| $2/3$ | $2$ | $O(\sqrt x\log^{4/3}(2x))$ |

第二行连同经典的逐窗估计都能保留。此行另有比单纯比值有界更强的绝对质量条件。第一行的第 3 条还可以扩大为所有满足[同零点篇第 8 节](SAME-ZEROS.md)级数假设且比值一致有界的素数改权，不要求 (1)。理由是该篇式 (11) 给出 $\sum |e(p)|/(\sqrt p\log p)<\infty$，已经足以作下述正向估计，而反向反例就在较小的类中。

**正向。** 按固定初段与任意小尾部分开求和，得 $S(X)=\sum_{p\le X}|e(p)|=o_e(A_X)$。若第 1 条成立，则

$$
|T_{z\pm e}(X)-T_z(X)|
\le 2S(X)\max_{t\le X}|P_z(t)|+S(X)^2
=o_e(XL_X^2).
\tag{2}
$$

这里用了 $A_X B_X=XL_X^2$ 及 $A_X\le B_X$。第 2 条蕴含第 3 条是直接的。

## 3. 反向所需的区间平均

下文记 $P(t)=\psi(t)-t$，$t$ 为正整数。由 RH 下的 [Goldston–Suriajaya 式 (16)、(17)](https://arxiv.org/pdf/2110.14250#page=3)与[两段扰动篇第 1 节](PRIME-WEIGHT-PROBES.md)，每个 $[1,6X]$ 中长 $m\le X$ 的整数段 $I$ 都满足

$$
\frac1m\sum_{t\in I}|P(t)|\ll\sqrt X\log^2(2X/m).
\tag{3}
$$

上述文献给的是前缀和短区间的积分均方。整数步长时，差分在每个单位格上恒定，单个前缀只需补 $O(1)$。差分向前越过 0 的初段由前缀均方控制。再让区间长度反复加倍，每步平均的差至多 $C\sqrt X\log(2X/m)$，如该篇式 (4)。将上端常数 3 换为 6 只改变绝对常数。由[高次幂篇式 (3)](PRIME-POWER-WINDOWS.md)，$P_\theta(t)=\theta(t)-t$ 也满足 (3)，其中 $\theta(t)=\sum_{p\le t}\log p$。

取

$$
d=\lceil\exp(L_X^\gamma)\rceil,\qquad H=\lceil K B_X\rceil
$$

其中 $K$ 是足够大的固定常数。则 $H=o(X/d)$。在长 $\asymp X/d$ 的区间中，(3) 控制的平均为 $O(\sqrt X(\log d)^2)=O(B_X)$。下面出现的区间长度比例仅依赖[消矩引理](MOMENT-CORRECTIONS.md)的固定网格常数和下文的 $\rho$，先确定它们再选 $K$。

## 4. 在一次大前缀附近安排有符号测量

假设整数 $X\le t_0\le2X$ 有 $|P(t_0)|=R B_X$。先在 $[2X,2.05X]$ 中选 $I_*=[a,a+H-1]$，使其中素数总对数权 $W(I_*)\ge H/2$。这是可行的，由 (3) 可让两端 $|P_\theta(a-1)|$、$|P_\theta(a+H-1)|$ 都不超过 $H/4$。令

$$
N=\begin{cases}
t_0+a+H-1,&P(t_0)\ge0,\\
t_0+a,&P(t_0)<0 .
\end{cases}
$$

则 $3X\le N\le5X$。因为 $P(t+s)\ge P(t)-s$，对 $p\in I_*$ 都有
$\operatorname{sgn}(P(t_0))P(N-p)\ge R B_X-H$。令 $\mu_*$ 为 $I_*$ 内按 $\log p$ 归一的素数概率权。

**另取远离大值的测量。** 设 $\rho=1/10$，用坐标 $u_p=\rho^{-1}\log(p/a)$ 在 $[-1,1]$ 上布置[消矩篇第 1 节](MOMENT-CORRECTIONS.md)的网格。原整数轴上每格长 $\asymp X/d$，全部位于 $[1.7X,2.4X]$。在每格中选长 $H$ 的 $I_i=[b,b+H-1]$，要求与 $I_*$ 不交，并满足

$$
W(I_i)\ge H/2,\qquad |P(N-p)|\le2H\quad(p\in I_i).
\tag{4}
$$

为此，让 $b$ 在该格中间一半滑动，考察四个量
$P_\theta(b-1),P_\theta(b+H-1),P(N-b),P(N-b-H+1)$。
各自的下标都是斜率 $\pm1$ 的连续整数，均在 $[1,6X]$。由 (3) 它们绝对值的平均分别为 $O(B_X)$。取 $K$ 足够大，超过 $H/4$ 的起点合计不足一半。再排除与 $I_*$ 相交的 $O(H)$ 个起点，仍有可用位置。前两项保证权重，后两项结合 $P$ 的单侧斜率界保证整个区间满足 (4)。各格分别选，不需要对 $d$ 个格子一起取概率并集。

把各 $I_i$ 中的素数按对数权归一为 $\mu_i$。$I_*$ 上 $|u_p|\ll H/X=o(d^{-1/2})$，故可用消矩引理，取

$$
v=m\left(\mu_*-\sum_i\lambda_i\mu_i\right),\qquad
0<m\le H/32 .
$$

各段不交，$\sum|\lambda_i|\le4$。由 (4) 和中间区间的下界，

$$
\boxed{\displaystyle
\sum|v|\le5m,\qquad |v(p)|\le (8m/H)\log p,\qquad
|T_{z,v}(N)|\ge m(R B_X-9H).}
\tag{5}
$$

该列消去 $u_p$ 的 $0$ 到 $d$ 次矩。只要 $R$ 足够大，(5) 中的第一段贡献就不会被其他各格的修正抵消。

## 5. 把所有测量装进同一个整函数

若第 1 条失败，取整只改动至多 1，故能依次选 $X_j,t_j$，满足 $X_{j+1}\ge X_j^4$，$R_j\ge 2^{3j}$，并使 $L_{X_j}^2\ge1+\sum_{i<j}\sum|v_i|$。用第 4 节构造 $v_j,N_j$，取
$m_j=c\epsilon 2^{-j} A_{X_j}$，$c>0$ 是充分小的固定常数。各代支撑不交。由 (5) 有

$$
\sum_j\sum_p\frac{|v_j(p)|}{\sqrt p L_p^\alpha}\ll c\epsilon,\qquad
\max_{p\in\operatorname{supp}v_j}\frac{|v_j(p)|}{\log p}\ll c\epsilon 2^{-j}.
$$

记 $e_0=\sum_j v_j$，只在素数 2 另添一项
$e(2)=-2\log 2\sum_p e_0(p)/(p\log p)$，其余取 $e=e_0$。首代远离 2，修正的绝对值为 $O(c\epsilon)$，故减小 $c$ 后满足第 1 节第一条，且 $E(1)=0$。

**整延拓。** 写 $D_j(s)=\sum v_j(p)p^{-s}$。由[消矩篇式 (4)](MOMENT-CORRECTIONS.md)，$\sum_j D_j$ 在每个紧集一致收敛。加上修正项得到整函数 $D$。对 $-D$ 取在 1 为零的原函数，就得到 $E$ 的整延拓，原级数在 $\Re s>1/2$ 可局部逐项求导。

**前缀及窗口。** 单代由[消矩篇式 (2)、(3)](MOMENT-CORRECTIONS.md)有

$$
\sum_t|P_{v_j}(t)|^2\ll A_X^2X/d\ll X^2,\qquad
\frac1H\sum_t|P_{v_j}(t)-P_{v_j}(t-H)|^2
\ll A_X^2\min(1,X/(dH)),
\tag{6}
$$

此处 $X=X_j$，$H$ 重新表示任意窗长。若 $H\le X/d$，用 $(\log d)^\beta\asymp L_X^{2\alpha}$。若 $X/d<H\le X$，写 $r=dH/X$，用
$\log d\le\log(2X/H)+\log r$ 和 $(1+\log r)^\beta/r\ll_\beta1$。故两种情况右端均 $\ll X\log^\beta(2X/H)$。若 $H>X$，则右端 $\ll X$。内部窗有贡献时 $X\le U$，所以均可用 $CX\log^\beta(2U/H)$ 控制。各代前缀支撑不交，任一差分至多涉及两代，按几何级数合并。素数 2 的修正另加 $O(U)$ 的前缀平方和及 $O(1)$ 的单窗能量。于是 (1) 成立。

**变化量发散。** 在 $N_j$，以前各代和修正项的绝对质量为 $O(L_{X_j}^2)$，用 $|P(t)|\ll X_j$ 得交叉项合计 $O(X_j L_{X_j}^2)$。以后各代尚未出现。本代由 (5) 给出

$$
\frac{|T_{z,v_j}(N_j)|}{X_j L_{X_j}^2}
\ge c\epsilon 2^{-j}(R_j-O(1))\longrightarrow\infty .
$$

而 $|T_e(N_j)|\le S(N_j)^2=o(N_j L_{N_j}^2)$。所以 $\pm2T_{z,e}+T_e$ 两个符号的绝对值都沿该子列超出目标量级。由此证明第 3 条蕴含第 1 条。

## 6. 为什么还不能套用真实 ζ 的结论

本篇构造并未要求 $D$ 在闭带 $0\le\Re s\le2$ 上多项式增长。由消矩篇式 (4) 只能直接保证，在任意固定有限竖带内

$$
|D(s)|\ll \exp\left(C(\log(3+|s|))^{1/\gamma}\right).
$$

事实上，在 $d\ge 2(1+|s|)$ 的各代，阶乘使余项至多 $2^{-d}$ 乘以 $O(X^C)$，可以求和。此前各代有 $L_X\ll(\log(3+|s|))^{1/\gamma}$，用绝对质量求和足够。这一界足以进行[梅林篇](MELLIN-STABILITY.md)的高斯移线。若第 2 节的逐点误差界失败，由 (5) 造出的那一对必然违反梅林篇的三项四次对数预算，否则交叉项不会超标。仅有竖带内的增长控制还没有给出那些均方预算。

若上述反向构造中的非平凡 $Z_\pm$ 还满足 ζ 的同一函数方程，就有 $D(s)=-D(1-s)$，从而在 $\Re s\ge2$ 和 $\Re s\le-1$ 都有界。在中间闭带，对 $D(s)\exp(\delta s^2)$ 使用最大模原理，上述增长界保证水平边趋于零。令 $\delta\downarrow0$ 得 $D$ 全平面有界，实轴上又趋于零，只能恒为零，与 (5) 及各代不交矛盾。

因此，第 2 节检验的是允许整函数改动时的稳定性。它不能从原权的一个三角和上界自动推出更强的素数计数界。若某条证明能对整类改权逐份给出目标上界，取 $e=0$ 并相减，才可应用这里的反推。
