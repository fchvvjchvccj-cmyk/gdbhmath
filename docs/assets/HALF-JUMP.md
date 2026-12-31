# 清空一个指定偶数的素数分拆，三角和至少要变化多少

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-h)　·　[14　指定缺口与约数恒等式的稳定性](../INDEX.md#t14)

2026-12-16 · [数学资产库](../MATH-ASSETS.md) · [分拆间距](GOLDBACH-SPACING.md) · [相邻分拆](PAIRED-DELETIONS.md) · [同时误差界](BALANCED-TRIANGLE-ERROR.md) · [总表](ISOLATED-JUMP-MODEL.md)

**要区分的量。** 本文讨论允许把部分真素数的权降到零、其余权至多加倍时，中心三角和相对原值的最小变化。下界适用于任意指定的充分大偶数，上界也可先指定目标再选权。另一条关于影响宽度的下界只用于成对的正负改权。以下为无条件纸面推导，待独立复核。

## 1. 指定目标的最小最大误差

设 $N\ge6$ 为偶数，$L=L_N=\log(2N)$，$z=\Lambda-1$，记

$$
G(N)=\sum_{\substack{p+q=N\\p,q\in\mathbb P}}(\log p)(\log q),\qquad
T_f(m)=\sum_{a,b\ge1,\ a+b\le m}f(a)f(b),\qquad
\Delta_u(m)=T_{u-1}(m)-T_z(m).
$$

$G$ 含有序的两种顺序，中点只计一次。给定足够大的固定常数 $C$，考虑所有满足下列条件的权 $u$。

- $0\le u(n)\le 2\Lambda(n)$，且 $u(p)u(q)=0$ 对所有素数对 $p+q=N$ 成立。
- 每个整数 $1\le t\le2N$ 有 $\left|\sum_{n\le t}(u(n)-\Lambda(n))\right|\le C L_t\log(2L_t)$。

定义 $\mathcal M(N)=\inf_u\max_{1\le m\le2N}|\Delta_u(m)|$。有绝对常数 $c>0$ 使

$$
\boxed{\displaystyle
\mathcal M(N)=\frac12G(N)+O_C(N\exp(-c\sqrt L)).}
\tag{1}
$$

当 $G(N)$ 很小时这是加性近似。若本来就没有分拆，取 $u=\Lambda$ 得 $\mathcal M(N)=0$。该式没有给 $G(N)$ 正下界。

**下界。** 用 $\nabla A(m)=A(m)-A(m-1)$。展开得

$$
\nabla\Delta_u(N)=\sum_{a+b=N}\big(u(a)u(b)-\Lambda(a)\Lambda(b)\big)
-2\sum_{a<N}(u(a)-\Lambda(a)).
$$

两素数部分恰好是 $-G(N)$。至少一项为高次素数幂的部分绝对值至多 $O(\sqrt N L^3)$，因为该端点至多 $O(\sqrt N L)$ 种，另一端由它决定。故 $\max(|\Delta_u(N-1)|,|\Delta_u(N)|)\ge G(N)/2-O_C(\sqrt N L^3)$。下界实际只用 $t=N-1$ 的前缀条件。

## 2. 相邻分拆给出的显式形状

去掉可能的素数中点。按小端点排序，将相邻两份分拆放为一组

$$
A<B<C<D,\qquad C=N-B,\quad D=N-A,\quad d_g=B-A,\qquad w_p=\log p .
$$

记 $v_g$ 在 $A,B,C,D$ 的值为 $+1,-1,+1,-1$，其他点为零。若余下一份分拆，单独成二点组，取 $+1,-1$。对每个四点组令

$$
a_g=w_A w_D+w_B w_C,\qquad
R_N(m)=\sum_{g\ \text{四点组}}a_g
\left(\mathbf1_{N-d_g\le m<N}-\mathbf1_{N\le m<N+d_g}\right).
\tag{2}
$$

于是 $R_N(N-1)=-R_N(N)=\sum_g a_g=G(N)/2+O(L^2)$，对任何 $m$，$|R_N(m)|\le G(N)/2$。它在 $[N/2,3N/2]$ 以外为零。

**精确比较。** 先只对素数取 $f_g(p)=v_g(p)\log p$，别处为零。对每个整数 $m\ge1$，

$$
\boxed{\displaystyle
\sum_g T_{f_g}(m)=R_N(m)+O(\log^2(2m)).}
\tag{3}
$$

同一侧两点 $A,B$ 的三个跳跃为 $+w_A^2,-2w_Aw_B,+w_B^2$，位置分别为 $2A,A+B,2B$。完成后为 $(w_A-w_B)^2$。$C,D$ 也如此。所有同侧二元组的区间依次不交，所以有至多一段正在跳跃，其贡献为 $O(\log^2(2m))$，即使下一点大于 $m$ 也只数已经出现的项。完成的各段用
$\sum(\log B-\log A)\le\log(2m)$ 及非负性控制平方和。二点组所有已出现的贡献均为 $O(\log^2(2m))$。

左右交叉部分的三次跳跃在 $N-d_g,N,N+d_g$，跳跃量依次为

$$
2w_A w_C,\qquad -2a_g,\qquad 2w_B w_D .
$$

首尾各自与 $a_g$ 之差的绝对值均不超过
$L((w_B-w_A)+(w_D-w_C))$。这些对数差在不交区间上相加至多 $L$。只要有交叉项已出现就有 $N\le2m$，得到 (3)。

**连同素数幂。** 将 $f_g$ 扩为 $f_g(p^k)=v_g(p)\log p$，$k\ge1$，别处取零。到 $m$ 为止每组总绝对质量至多 $4\log(2m)$。只有含 $p\le\sqrt m$ 的组能改变 (3)，至多 $\sqrt m$ 组，故额外误差至多 $O(\sqrt m\log^2(2m))$。

## 3. 上界如何达到

用[同时误差篇第 1 至 4 节](BALANCED-TRIANGLE-ERROR.md)的单目标版本。在四点组及二点组上选符号 $\xi_g$，使 $e=\sum_g\xi_g f_g$ 有

$$
T_{z\pm e}(m)-T_z(m)
=R_N(m)+O(m\exp(-c\sqrt{L_m}))
\quad(1\le m\le2N).
\tag{4}
$$

常数与这个目标无关。每对分拆在 $\Lambda+e$ 和 $\Lambda-e$ 中各被删一端，删除端相反。由[删点篇式 (5)](PAIRED-DELETIONS.md)逐次幂求和，两份权的前缀均满足第 1 节条件。

若 $N/2$ 为素数，将两份权在该素数及其正次幂上同时置零。此额外改变到 $2N$ 的绝对质量为 $O(L)$。它与 $z$ 的交叉项为 $O(N\exp(-c'\sqrt L))$，由[经典素数定理余项](https://dlmf.nist.gov/27.12#E5)及分部求和得到。与 $e$ 的交叉项用前缀上界，至多 $O(L^2\log(2L))$，自项 $O(L^2)$。故两份权仍给出 (1) 的上界。这里先证明的是一个给定目标。要由同一份权处理无穷多个目标，另用[成对删点篇](PAIRED-DELETIONS.md)的选点步骤。

## 4. 两个相反方向共同承担的误差至少持续多宽

此节先假定没有素数中点。设 $F(N)=N/\varphi(N)$，$D_N=L^2/F(N)$，并假定 $G(N)\ge c_0 NF(N)$。取任意实列 $e$，$|e|\le\Lambda$，只在素数幂上取值，且其**素数部分**满足

$$
e(p)=0\ (p\notin S_N),\qquad
e(p)/\log p=-e(N-p)/\log(N-p)\in\{-1,1\}\ (p\in S_N).
$$

$S_N$ 为全部分拆端点。高次幂的改动在此可任意选。记 $\Delta_\pm=T_{z\pm e}-T_z$。由于
$(\Delta_++\Delta_-)/2=T_e$，有 $\nabla T_e(N)=-G(N)+O(\sqrt N L^3)$。另一方面，对 $1\le h<N/2$，

$$
\sum_{0<|k|\le h}|\nabla T_e(N+k)|
\ll NF(N)\frac{h+\ell^4}{D_N}+h\sqrt N L^3,\qquad
\ell=1+\log\log(3N).
\tag{5}
$$

事实上，两素数贡献要求 $p,N+k-p$ 都在 $S_N$，等价于 $p,p-k$ 在 $S_N$，故逐个 $k$ 至多为 $L^2 A_N(|k|)$。代入[间距篇式 (1)](GOLDBACH-SPACING.md)，再对每个目标补高次幂即可。

取足够小的固定 $c_1=c_1(c_0)>0$ 和 $h=\lfloor c_1D_N\rfloor$，(5) 可压至 $G(N)/8$ 以下。$T_e$ 在 $N-1,N$ 中至少一端的绝对值不小于 $G(N)/2-O(\sqrt N L^3)$，故在左侧 $[N-h,N-1]$ 或右侧 $[N,N+h-1]$ 的整段上都有 $|T_e(m)|\ge G(N)/3$。因此

$$
\boxed{\displaystyle
\max_{\tau=\pm1}\sum_{|m-N|\le h}|\Delta_\tau(m)|
\gg_{c_0} G(N)D_N\asymp_{c_0} N L^2.}
\tag{6}
$$

这里使用两个方向的绝对值平均，不能删去最大值。也没有对允许任意非端点改动的第 1 节全体 $u$ 宣称这个宽度下界。

**达到这一阶。** 在 (4) 的构造中，
$\sum_m |R_N(m)|=2\sum_g a_gd_g\ll NL^2$，因为 $\sum_g d_g\le N/2$。对 $|m-N|\le L^B$ 的任意固定对数幂范围，(4) 的余项合计 $o(N)$。故只要该区间包含 (6) 的窗口，两方向中的最大累计代价就在 $NL^2$ 量级。对该构造两个方向本身都具有 (2) 的同一主项。

**在中心附近的符号。** 由[间距篇式 (1)](GOLDBACH-SPACING.md)，退出 (2) 的短间距组数在 $h=o(D_N)$ 时为 $o(N/D_N)$。所以对每个 $0\le j\le h$，
$R_N(N-1-j)=(1/2+o(1))G(N)$，$R_N(N+j)=-(1/2+o(1))G(N)$。三角和的变化方向在中心反转。这个符号结论只涉及变化量。
