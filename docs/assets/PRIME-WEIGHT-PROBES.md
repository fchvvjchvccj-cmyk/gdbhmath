# 只在两段素数上挪动等量权重，能反推出多强的前缀界

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-p)　·　[18　同零点改权与反推](../INDEX.md#t18)

2026-12-16 · [数学资产库](../MATH-ASSETS.md) · [扰动上界](PERTURBATION-ENVELOPE.md) · [前缀与方差判据](WINDOW-ENERGY-CRITERIA.md) · [多尺度扰动](PRIME-BLOCK-PERTURBATIONS.md)

**问题。** 设某个三角和证明对短区间内的素数权微调也能给出统一误差。仅凭这种稳定性，可以反推出什么？下面只允许在两个等长区间内分别按比例增权和减权。用不同的间距，可以精确识别两种前缀要求。

写 $L=\log(2X)$。对真实素数对数权，在黎曼猜想（RH）下，得到以下两个等价关系。第 3 节给出表中“稳定”的统一量词。

| 每段长度 $h$ 的量级 | 两段距离的量级 | 三角和变化为 $O(XL^2)$ 等价于 |
| --- | --- | --- |
| $\sqrt X L^{2/3}$ | $X\exp(-L^{2/3})$ | $\lvert\theta(x)-x\rvert\ll\sqrt x\log^{4/3}(2x)$ |
| $\sqrt X L$ | $X/L^2$ | $\lvert\theta(x)-x\rvert\ll\sqrt x\log(2x)$ |

前一类微调本身满足经典逐窗方差型上界，后一类保持普通前缀均方界，但逐窗上界失效。这两行都没有从 RH 单独推出右栏的新估计。全文为纸面证明，未作 Lean 核验。

## 1. 两个可复用的局部平均界

设 $w(n)\ge0$，$z(n)=w(n)-1$，$P(t)=\sum_{n=1}^t z(n)$，非正下标时 $P(t)=0$。先假定

$$
\sum_{t=1}^U |P(t)|^2\ll U^2\qquad(U\ge1).
\tag{1}
$$

对任意位于 $[1,3X]$ 的连续整数段 $I$，长度 $1\le D\le X$，柯西不等式给出

$$
\frac1D\sum_{t\in I}|P(t)|\ll X/\sqrt D .
\tag{2}
$$

如果还假定

$$
\sum_{t=1}^U|P(t)-P(t-h)|^2\ll hU\log^2(2U/h)
\qquad(1\le h\le U),
\tag{3}
$$

则同一平均还满足

$$
\boxed{\displaystyle
\frac1D\sum_{t\in I}|P(t)|\ll\sqrt X\log^2(2X/D).}
\tag{4}
$$

**证明。** 记 $A(I)$ 为 $|P|$ 在 $I$ 上的平均，$2I$ 表示左端点不变、长度加倍的区间。令 $d=|I|$。由 $||a|-|b||\le|a-b|$ 得

$$
|A(I)-A(2I)|\le\frac1{2d}\sum_{t\in I}|P(t+d)-P(t)|
\ll\sqrt X\log(2X/d).
$$

这里用柯西不等式和 (3)，将 $U$ 取为 $5X$ 足够。反复加倍直到长度首次达到 $X$，各区间都落在 $[1,5X]$ 内。末段由 (1) 给出 $O(\sqrt X)$，各次差的上界按等差级数求和得到 (4)。

## 2. 只改两个短区间

取正整数 $h,D$ 满足

$$
h/\sqrt X\to\infty,\qquad 4h\le D\le X/8.
$$

在 $[X,2X]$ 内选两个区间 $I=[a,a+h-1]$、$J=I+d$，要求 $D\le d<2D$。记 $W(I)=\sum_{b\in I}w(b)$，只取 $W(I),W(J)\ge h/2$ 的区间对。令

$$
e(b)=\frac h8\left(
\frac{w(b)\mathbf1_I(b)}{W(I)}-\frac{w(b)\mathbf1_J(b)}{W(J)}
\right).
\tag{5}
$$

于是 $|e|\le w/4$，$w\pm e$ 与 $w$ 支撑相同。扰动总和为零，绝对质量 $h/4$。两个区间之间，$P_e$ 恒等于 $h/8$。

**给定间距也能找到这样的两段。** 对任意 $D\le d<2D$，考虑 $X\le a\le\lfloor3X/2\rfloor$。因 $d+h\le X/4+X/32$，两段都能放下。若第一段权重不足，$|P(a+h-1)-P(a-1)|>h/2$，至少一个端点的绝对值超过 $h/4$。由 (1)，这样的起点总计 $O(X^2/h^2)=o(X)$。第二段对固定 $d$ 也只排除这么多个起点。剩余至少有一对可用。

## 3. 三角和对这种改权的精确响应

记 $T_f(N)=\sum_{b,c\ge1,\ b+c\le N} f(b)f(c)$，并记 $T_{z,e}$ 为两个因子各用一列的双线性和。定义

$$
\mathcal R_X(h,D)=
\max_{\substack{e\ \text{满足 (5)}\\ \sigma=\pm1,\ 1\le N\le4X}}
|T_{z+\sigma e}(N)-T_z(N)| .
$$

每一个 $X$ 可以另选区间对，要求同一个常数控制所有 $X$ 和所有选择。令
$B_X=\max_{X\le t\le2X}|P(t)|$。只用 (1) 时取 $A_X=X/\sqrt D$。另有 (3) 时可改取 $A_X=\sqrt X\log^2(2X/D)$。有

$$
\boxed{\displaystyle
\frac h4(B_X-2h-C A_X)
\le\mathcal R_X(h,D)
\le\frac h2\max_{t\le4X}|P(t)|+\frac{h^2}{16}.}
\tag{6}
$$

**上界。** 由 $T_{z,e}(N)=\sum_{b<N}e(b)P(N-b)$ 及 $|T_e|\le(h/4)^2$ 得到。这一方向对所有绝对质量至多 $h/4$ 的扰动都成立，不要求有两段结构。

**下界。** 取 $t_0\in[X,2X]$ 使 $|P(t_0)|=B_X$。因 $w\ge0$，
$P(t+s)\ge P(t)-s$ 对 $s\ge0$ 成立。以下先选择间距，再按第 2 节选两段。写 $m=h/8$。

- 若 $P(t_0)\ge0$，用 (2) 或 (4) 从 $D\le d<2D$ 中选到 $|P(t_0+h-1-d)|\le C A_X$。取 $N=t_0+a+h-1$。第一段所有 $P(N-b)$ 都至少为 $B_X-h$。第二段的下标落在 $[t_0-d,t_0+h-1-d]$，用右端点向左估计，所有值都至多 $C A_X+h$。因此 $T_{z,e}(N)\ge m(B_X-2h-C A_X)$。
- 若 $P(t_0)<0$，用 (2) 或 (4) 选到 $|P(t_0-d-h+1)|\le C A_X$，取 $N=t_0+a$。第一段所有值至多 $-B_X+h$。第二段的下标为 $[t_0-d-h+1,t_0-d]$，从左端点向右最多下降 $h-1$，故所有值至少为 $-C A_X-h$。所以 $T_{z,e}(N)\le-m(B_X-2h-C A_X)$。

当 $d$ 遍历 $D,\ldots,2D-1$ 时，正峰所用的右端点和负峰所用的左端点分别遍历

$$
[t_0+h-2D,t_0+h-1-D],\qquad
[t_0-h-2D+2,t_0-h-D+1].
$$

由 $X\le t_0\le2X$ 和 $4h\le D\le X/8$，两段各含 $[1,3X]$ 内连续的 $D$ 个整数，故各自都能用 (2) 或 (4) 选点。又因 $a+h-1\le2X$，两种取法都给出 $N\le4X$。最后用

$$
T_{z+e}(N)-T_{z-e}(N)=4T_{z,e}(N)
$$

消去自项，故两个符号至少有一个使变化绝对值达到 $2|T_{z,e}(N)|$。这就证明 (6)。

## 4. 两种间距，两条等价关系

下文取 $w(n)=(\log n)\mathbf1_{\mathbb P}(n)$，则 $P(t)=\theta(t)-t$。RH 下 (1)、(3) 来自 [Goldston–Suriajaya 式 (16)、(17)](https://arxiv.org/pdf/2110.14250#page=3)和[去掉高次素数幂的均方估计](PRIME-POWER-WINDOWS.md)。两类参数都在充分大的 $X$ 上满足第 2 节条件。

**第一类。** 取 $s=L^{2/3}$，
$h=\lceil\sqrt X s\rceil$、$D=\lfloor Xe^{-s}/8\rfloor$。由 (4)，$A_X\ll\sqrt X s^2$。式 (6) 除以 $h$，用 $XL^2/h\asymp\sqrt X s^2$，得到

$$
\boxed{\mathcal R_X(h,D)\ll XL^2\ \text{对所有大 }X
\quad\Longleftrightarrow\quad
|\theta(x)-x|\ll\sqrt x\log^{4/3}(2x).}
\tag{7}
$$

这里的 $2/3$ 来自平衡 $s^2$ 和 $L^2/s$。整数前缀界推广到实数只需取整，误差至多 1。

**第二类。** 取 $h=\lceil\sqrt X L\rceil$、$D=\lfloor X/L^2\rfloor$。这时只需 (2) 即有 $A_X\ll\sqrt X L$，故

$$
\boxed{\mathcal R_X(h,D)\ll XL^2\ \text{对所有大 }X
\quad\Longleftrightarrow\quad
|\theta(x)-x|\ll\sqrt x\log(2x).}
\tag{8}
$$

由[高次幂篇式 (3)](PRIME-POWER-WINDOWS.md)，两行中的 $\theta$ 均可换成 $\psi$。上界证明还表明，对应行的两段扰动测试一旦通过，就自动给出同一质量预算下对任意有符号扰动的 $O(XL^2)$ 变化上界。

## 5. 两类扰动具体保留哪些假设

由 (5)，$P_e$ 的支撑长度不超过 $3D$，高度至多 $h/8$。故

$$
\sum_t|P_e(t)|^2\ll Dh^2,\qquad
E_H(e;U)=\frac1H\sum_{t=1}^U|P_e(t)-P_e(t-H)|^2
\ll h^2\min(1,D/H).
\tag{9}
$$

第一个单窗上界用绝对质量的平方，第二个用前缀平方和。两类中 $Dh^2\ll X^2$，又 $U<X$ 时扰动尚未出现，所以都对每个 $U$ 保留 $O(U^2)$ 的前缀平方和界。

第一类有 $h^2\ll X\log^2(2X/D)$。当 $H\le D$，直接得 $E_H(e;U)\ll U\log^2(2U/H)$。当 $D<H\le U$ 且 $U\ge X$，写 $r=H/D$，则
$\log(2X/D)\le\log(2U/H)+\log r$。由 $(1+\log r)^2/r\ll1$ 和 $\log(2U/H)\ge\log2$，(9) 仍足够。

第二类取 $U=2X$、$H=\lfloor D/2\rfloor$。至少 $H-h+1$ 个窗口完整包含第一段且不碰第二段，所以 $E_H(e;2X)\gg h^2\asymp XL^2$。此处经典逐窗界只有 $O(X(\log L)^2)$，不可能以统一常数保留。两类的区别正发生在这一尺度。

**推理方向。** 即使已知原权 $T_z(N)\ll N\log^2 N$，也不能在没有额外论证时把同一上界直接交给所有改权。若某个证明确实能对第一类改权给出统一上界，由三角不等式和 (7) 还会得到相应的前缀改进。对第二类作相同推理前须先处理失去的逐窗估计。这里只给出检验方法，没有假定这类稳定性成立。
