# 三角和的局部总变差与正负大值点数

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-t)　·　[03　中心三角和的短区间振荡](../INDEX.md#t03)

2026-12-15 · [数学资产库](../MATH-ASSETS.md) · [筛重合](SIEVE-OVERLAP.md) · [短区间振荡](TRIANGLE-OSCILLATION.md) · [偏差尾部](RESIDUE-TAILS.md) · [真实素数分拆](PRIMORIAL-PAIRS.md)

**可以取走的工具。** 对连续 $k$ 个目标，逐点使用素数对上界会付出 $k\log\log X$ 的因子。先将小素数造成的局部乘积展开，再对区间求和，可以把这个因子换成 $k+\log\log X$。该量级在最坏的区间上可以达到。

**用途。** 在[振荡篇](TRIANGLE-OSCILLATION.md)无条件给出的同一列短区间里，每段至少有 $\gg_c\sqrt{H\log\log X}$ 个大的正值和同样多的负值，均可限制在任意一个固定余数类中。证明在第 3 节。这里是纸面推导，未作 Lean 核验。

## 1. 局部乘积只在区间端点多付一次代价

设 $X$ 充分大，$\ell=\log\log X$。对任意含 $k$ 个连续整数的 $J\subseteq[1,2X]$，有

$$
\boxed{\sum_{n\in J}\frac n{\varphi(n)}\ll k+\ell .}
\tag{1}
$$

取 $y=\log(2X)$，$Q=\prod_{p\le y}p$。任意 $n\le2X$ 大于 $y$ 的不同素因子至多 $\log(2X)/\log y$ 个。故它们对 $\log(n/\varphi(n))$ 的总贡献至多 $\log(2X)/((y-1)\log y)$。于是

$$
\frac n{\varphi(n)}
\ll\prod_{\substack{p\mid n\\p\le y}}\left(1+\frac1{p-1}\right)
=\sum_{\substack{d\mid Q\\d\mid n}}\frac1{\varphi(d)}.
$$

对 $n$ 求和，每个 $d$ 的倍数至多 $k/d+1$ 个，得到

$$
\sum_{n\in J}\frac n{\varphi(n)}
\ll k\prod_{p\le y}\left(1+\frac1{p(p-1)}\right)
+\prod_{p\le y}\left(1+\frac1{p-1}\right).
$$

第一个乘积一致有界，第二个为 $O(\log y)$，可用[筛重合篇第 4 节的初等证明](SIEVE-OVERLAP.md)。这证明了 (1)。若直接把所有 $d\le2X$ 都列入端点误差，就会丢掉这次节省。

## 2. 最坏区间上的量级

令 $z(n)=\Lambda(n)-1$，$T(N)=\sum_{a,b\ge1,\ a+b\le N}z(a)z(b)$。记 $\Delta T(n)=T(n)-T(n-1)$，$G(n)=\sum_{a=1}^{n-1}\Lambda(a)\Lambda(n-a)$。则对 $1\le k\le \lfloor X/2\rfloor$，整数 $X$ 充分大时，

$$
\boxed{\max_{\substack{J\subseteq(X/2,X]\\J\text{ 为连续 }k\text{ 个整数}}}
\sum_{n\in J}|\Delta T(n)|\asymp X(k+\ell).}
\tag{2}
$$

**上界。** 有 $\Delta T(n)=G(n)-2\psi(n-1)+n-1$。两个加数均为素数时，[筛重合篇式 (3)](SIEVE-OVERLAP.md)用在偏移 $0,n$ 上，再乘以 $\log^2 X$，得到 $O(Xn/\varphi(n))$。奇数目标只有加数 2 的情形，直接满足这个界。若至少一个加数为高次素数幂，相应有序对至多 $O(\sqrt X\log X)$ 个，权重和 $O(\sqrt X\log^3 X)=O(X)$。于是由 (1) 和 $\psi(X)\ll X$ 得到上界。

**下界。** 由[真实素数分拆篇第 1 节](PRIMORIAL-PAIRS.md)取 $H=\lfloor X/2\rfloor$、$[u,v]=[1/4,3/4]$，存在 $n_0\in(X/2,X]$ 有 $\gg X\ell/\log^2 X$ 个分拆，两个素数均 $\gg X$。故 $G(n_0)\gg X\ell$，$\Delta T(n_0)\gg X\ell$。另一方面，对奇数 $n$，一个加数必为 2 的幂，故 $G(n)\ll\log^2 X$。由素数定理，$\Delta T(n)=-(1+o(1))n$ 对区间内的奇数一致成立。取包含 $n_0$ 的连续 $k$ 项，当 $k\ge2$ 时至少有 $\lfloor k/2\rfloor$ 个奇数。两部分合并即得下界，$k=1$ 用 $n_0$ 即可。

**后续推导（2026-12-16）。** [大跳跃左右的变化](TRIANGLE-NEIGHBORS.md)在许多选定的中心处保留每一侧的符号，得到两段的累计变化都以 $-(n/2)\log k$ 为主项。由此可在中心一侧取得连续约 $\sqrt{\log X}$ 个同号大值。该结论只保证两种符号中至少一种，下面的第 3 节另行处理指定符号。

## 3. 将一个余数类的平均放大为许多不同的点

取 $I=(X-H,X]\cap\mathbb Z$，$\tfrac12 X e^{-\kappa\sqrt{\log X}}\le H\le X/2$，以及[余数类篇](RESIDUE-SAWTOOTH.md)的模数 $q$。记 $W=H(X-H/2)$。假设对某个余数 $r$、符号 $\sigma\in\{1,-1\}$ 及常数 $b>c>0$ 有

$$
\frac qW\sum_{\substack{n\in I\\n\equiv r\pmod q}}\sigma T(n)\ge b\ell.
\tag{3}
$$

则对任意固定 $d\ge1$、$a\bmod d$，有

$$
\boxed{\#\{m\in I:m\equiv a\pmod d,\ \sigma T(m)\ge c\,m\ell\}
\gg_{b,c,d}\sqrt{H\ell}.}
\tag{4}
$$

这里 $q$ 与 $d$ 不必互素。$q$ 用来给出 (3) 中的质量，$d$ 指定最后要数的点。

**先计超过阈值的总量。** 令 $c'=(b+c)/2$，对 $n\equiv r\pmod q$ 的样本点写 $h_n=(\sigma T(n)-c'n\ell)_+/X$，其中 $x_+=\max(0,x)$。由 (3) 和 $\sum_{n\in I,\ n\equiv r} n=W/q+O(X)$，

$$
\sum_n h_n\gg_{b,c} H\ell/q.
\tag{5}
$$

设 (2) 上界的常数为 $C\ge1$。分两种情况，至少一组承担 (5) 右侧的一半。

**第一组，$0<h_n\le 8C\ell$。** 此时有 $\gg_{b,c}H/q$ 个样本点。由 $\Delta T(m)\ge-2X$（充分大的 $X$，$m\in I$），正向样本可以向右移动不超过 $d$ 步，负向样本可以向左移动不超过 $d$ 步，仍达到阈值 $c\,m\ell$。这是因为阈值余量 $(c'-c)n\ell$ 最终超过 $2dX+cd\ell$。靠近端点不够移动的样本至多 $2d$ 个，可以删去。又因 $q>d$，每个保留样本可以选出不同的 $a\bmod d$ 目标。由 $H/q\gg\sqrt{H\ell}$ 得 (4)。

**第二组，$h_n>8C\ell$。** 由[实半径篇式 (6)](TRIANGLE-ABEL.md)及 $\kappa$ 的选择，全部 $h_n=o(H)$。从每个样本点向区间内部较长的一侧取 $\lfloor h_n/(8C)\rfloor$ 步，包含起点得连续段 $J_n\subset I$。对任一 $m\in J_n$，由 (2)，

$$
|T(m)-T(n)|\le CX(|m-n|+\ell)\le Xh_n/4.
$$

而阈值移动至多 $c\ell |m-n|=o(Xh_n)$。所以 $J_n$ 上每一点均有 $\sigma T(m)\ge c\,m\ell$。这些段可以重叠，不能直接把段长相加当作点数。

设 $K$ 是各段并集的整数个数。每段长度至多 $K$，覆盖同一整数的起点都在距离 $K$ 内，且起点间距至少为 $q$。故每点重数至多 $1+2K/q$。由 (5) 得

$$
K(1+2K/q)\ge\sum_n |J_n|\gg_{b,c} H\ell/q,
$$

这里的求和只取第二组。因 $q=o(\sqrt{H\ell})$，解得 $K\gg_{b,c}\sqrt{H\ell}$。并集每个连通分段长度至少为 $\ell$，最终不少于 $2d$，故各段至少 $1/(2d)$ 比例的点落在指定类中。两种情况都给出 (4)。

**同时取得两种符号。** 对 $0<c<e^\gamma/4$，选 $c<b<e^\gamma/4$。由[振荡篇第 2 节](TRIANGLE-OSCILLATION.md)，沿同一列无条件的短区间，(3) 对 $(\sigma,r)=(1,0)$ 和 $(-1,-1)$ 同时成立。分别套用 (4) 即得开头的结论。这里没有对两种符号使用不同的终点子列。

## 4. 每段区间都能保证什么

**无条件，至少一种符号。** 对任一上述 $H$，取 $0<c<c'<e^\gamma/4$。由[分拆篇](PRIMORIAL-PAIRS.md)，先取足够小的固定 $\eta$，再取足够接近 $e^\gamma/2$ 的常数 $c_1$，使 $c_1(1-2\eta)>2c'$。令 $[u,v]=[\eta,1-\eta]$，得到 $\gg H/q$ 个不同的 $q$ 的倍数 $n$，每个都有 $G(n)\ge(c_1(1-2\eta)+o(1))n\ell$。故 $\Delta T(n)\ge 2c'n\ell$，从而 $T(n)\ge c'n\ell$ 或 $T(n-1)\le-c'n\ell$。

至少一半选中同一符号。用单侧变化界 $\Delta T(m)\ge-2X$ 向相应方向延续 $\lfloor(c'-c)\ell/16\rfloor$ 步，仍满足较低阈值 $c\,m\ell$。两端删去 $O(\ell)$ 个位置不影响量级，所得各段因 $q/\ell\to\infty$ 而互不重叠。于是每段区间内至少有一种符号达到 $\gg_c H\ell/q$ 个点。符号可依赖区间。

**RH 下，两种符号都有更多点。** 固定 $0<c<e^\gamma/4$ 和 $2ce^{-\gamma}<\rho<1/2$。取 $c<b<e^\gamma/4$ 使 $2be^{-\gamma}<\rho$。对每个充分大的 $X$，取 $H=\lfloor Xe^{-a(\log\log X)^{1/3}}\rfloor$，其中固定 $a>0$ 足够小。由[反射窗移动平均界](TRIANGLE-OSCILLATION.md)使整体平均的绝对值至多 $(b-c)\ell/3$。由[尾部公式](RESIDUE-TAILS.md)，每侧都有

$$
q\exp\big(-(\log X)^{2be^{-\gamma}+o(1)}\big)
$$

个类相对于整体平均的同向偏差超过 $b\ell$。由 RH 下 $|T(n)|\ll X\log^3 X$ 和这些类留出的阈值余量，每类至少 $\gg_{b,c} H\ell/(q\log^3 X)$ 个点同向超过 $c\,n\ell$。不同类不重叠，故两种符号分别至少有

$$
H\exp\big(-(\log X)^\rho\big)
$$

个合格点。此处统计全部整数。若要指定固定余数类，先将 $c$ 略微增大并保持 $2ce^{-\gamma}<\rho$，再按第 3 节的单侧移动办法转移，每个目标最多重复 $d+1$ 次，固定倍数可由指数余量吸收。

**界限。** (2) 是对给定长度的最坏区间求最大值。(4) 以某个余数类的平均为前提。第 4 节的无条件结论对每段只保证至少一种符号。三者不能互换量词。
