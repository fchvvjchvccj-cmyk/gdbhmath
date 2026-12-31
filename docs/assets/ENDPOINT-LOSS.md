# 固定截断点最多损失两个对数，这个阶可以达到

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-e)　·　[21　窗口等价、反推与反例](../INDEX.md#t21)

2026-12-15 · [数学资产库](../MATH-ASSETS.md) · [任意截断点集合的上界](WINDOW-AVERAGES.md) · [前缀取整](LOG-WEIGHT-ROUNDING.md)

**两个结论。** 沿用[窗口判据](WINDOW-AVERAGES.md)记号。$P(t)$ 是序列的前缀，$I_X$ 对每个二次幂 $H\le X$ 只计终点 $1\le t\le X$ 的窗，$\mathcal B(M)$ 则把序列截到 $M$ 再补零，计入所有终点。两者都对窗和的平方除以 $H$ 再累加。

- 给定二次幂 $X$ 和 $1\le K\le X$，可选 $|z|\le1$，使 $M=X,\ldots,X+K-1$ **每一点** 都有 $\mathcal B(M)\gg (1+\log^2(X/K))I_{2X}>0$。这达到[任意 $K$ 点平均上界](WINDOW-AVERAGES.md)的量级。
- 还可固定一条无限序列。对全部 $Y$ 有 $I_Y\ll Y\log^2(2Y)$ 和 $\sum_{t\le Y}|P(t)|^2\ll Y^2$，但对无穷多个二次幂 $X$ 同时有

$$
\boxed{
|P(X)|\asymp\sqrt X\log^{3/2}(2X),\quad
\mathcal B(X)\asymp X\log^4(2X),\quad
\mathcal B(2X)\ll X\log^2(2X).}
\tag{1}
$$

因此从内部窗到前缀的[半个对数损失](REFLECTED-WINDOWS.md)与从内部窗到硬截断的两个对数损失都能出现。以下为模型序列的纸面证明，未作 Lean 核验。

## 1. 对称放置两列方向相反的权重

在整数中心 $X$ 处，取 $1\le A\le R\le X/4$，$R$ 为整数。令 $b_r=\min(1,A/r)$（$1\le r\le R$），其余为零。只在下列位置放非零项

$$
u(X+1-r)=b_r,\qquad u(X+r)=-b_r\qquad(1\le r\le R).
$$

总和为零。前缀在 $X$ 处最大，大小为 $\sum_{r=1}^R b_r\asymp A(1+\log(R/A))$。下面这个等式同时控制前缀和短窗。对整数 $D\ge1$ 有

$$
\sum_{r=1}^{D}\left(\sum_{s=r}^D \frac1s\right)^2
=\sum_{s,t=1}^D\frac{\min(s,t)}{st}
=2D-\sum_{s=1}^{D}\frac1s \le 2D .
\tag{2}
$$

最后一步按 $s\le t$ 和 $t\le s$ 拆分，再减去重复的对角线。前缀的两侧都是尾和，每个尾和最多出现两次，所以

$$
\sum_{t\in\mathbb Z}|P_u(t)|^2\le 4A^2R .
\tag{3}
$$

定义 $E_H(u)=H^{-1}\sum_{t\in\mathbb Z}|P_u(t)-P_u(t-H)|^2$。对任意整数 $H\ge1$，

$$
E_H(u)\ll
\begin{cases}
HA & (H\le A),\\
A^2 & (A<H\le R),\\
A^2 R/H & (H>R).
\end{cases}
\tag{4}
$$

第一行由 $\sum_n |u(n)|^2\ll A$ 和窗内柯西不等式得到。第三行由 (3) 得到。为验证中间一行，将长度 $H$ 的窗分成两类。

- 窗在中心同一侧。把靠近中心的首个距离记为 $r$。若 $r\le H$，窗和绝对值至多 $A\sum_{s=r}^{2H}1/s$。若 $r>H$，至多 $AH/r$。在一侧按 $r$ 加总平方，由 (2) 和 $\sum_{r>H}r^{-2}\le 1/H$ 得 $O(A^2H)$。另一侧同理。
- 窗同时取到中心两侧。若左侧有 $l$ 项、右侧有 $H-l$ 项，相等的部分正好抵消。余下绝对值至多 $A\sum_{s=1+\min(l,H-l)}^H1/s$。每个下限最多出现两次，由 (2) 得平方总和 $O(A^2H)$。

除以 $H$ 即得 (4)。于是把**所有**二次幂窗长相加，有

$$
\sum_{j\ge0}E_{2^j}(u)\ll A^2(1+\log(R/A)).
\tag{5}
$$

## 2. 在靠近中心的许多点截断

设 $R/A$ 足够大，$M=X+d$，其中 $0\le d<A$ 为整数。在 $\sqrt{AR}\le H\le R$ 的二次幂中，对每个 $H/2\le r<H$ 都有

$$
P_u(M)-P_u(M-r)
=\sum_{s=1}^{r-d} b_s-\sum_{s=1}^d b_s
\gg A\log(R/A).
$$

确实，$r-d\ge H/4$，仅保留从 $\lceil A\rceil$ 到 $\lfloor H/4\rfloor$ 的调和和就够。每个这样的 $H$ 有至少 $H/2$ 个 $r$，窗长的数目 $\gg\log(R/A)$。只计补零后越过截断点的窗就有

$$
\mathcal B_u(M)\ge
\sum_{\substack{\sqrt{AR}\le H\le R\\H\text{ 为二次幂}}}
\frac1H\sum_{r=H/2}^{H-1}|P_u(M)-P_u(M-r)|^2
\gg A^2\log^3(R/A).
\tag{6}
$$

取 $R=X/4$、$A=K$，当 $X/K$ 足够大时，(5) 给出 $I_{2X}(u)\ll K^2(1+\log(X/K))$，(6) 对前 $K$ 个点同时给出所需下界。若 $X/K$ 有界，改用 $z=\mathbf1_{\{1\}}$。此时每个全窗长的能量为 1，$\mathcal B(M)=1+\lfloor\log_2 M\rfloor$，$I_{2X}=1+\log_2(2X)$，也覆盖小 $X$ 的情形。

## 3. 在同一条序列上反复达到损失

记 $L_X=\log(2X)$。对每个充分大的 $X=8^j$，第 1 节取

$$
A=\sqrt{X L_X},\qquad R=\lfloor X/L_X\rfloor .
$$

此时 $R\le X/4$，$\log(R/A)\asymp L_X$。将各中心对应的 $u$ 相加得 $z$。支撑互不相交，各段总和为零，所以对应的前缀支撑也互不相交。由 (3)，每段对前缀平方和的贡献 $\ll A^2R\ll X^2$。只有 $X\le 4Y/3$ 的段能在 $Y$ 以前开始，按几何级数求和得到 $\sum_{t\le Y}|P_z(t)|^2\ll Y^2$。

对每一段，把所有 $H=2^j$、$t\in\mathbb Z$ 上的窗和除以 $\sqrt H$ 视作一个向量。(5) 给出的范数 $\ll \sqrt X L_X$。计算 $I_Y$ 时只保留 $H\le Y,\ 1\le t\le Y$ 的坐标。即使 $Y$ 落在最后一段内部，这些坐标也不依赖将来的项。由三角不等式，

$$
\sqrt{I_Y(z)}\ll\sum_{X=8^j\le4Y/3}\sqrt X L_X\ll\sqrt Y L_Y .
$$

在 $2X$ 处恰好只保留中心不超过 $X$ 的完整段。用同一范数估计所有终点即得 $\mathcal B_z(2X)\ll X L_X^2$。在 $X$ 处，(6) 中使用的每个差分都落在当前段，故 $\mathcal B_z(X)\gg X L_X^4$。配合[上界 (2)](WINDOW-AVERAGES.md)取 $K=1$ 以及第 1 节的峰值公式，即得 (1)。

## 4. 换成离散权后还剩什么

由[取整引理](LOG-WEIGHT-ROUNDING.md)，可以把第 3 节的序列改为符号序列，也可以改为某个合数集合上的对数权减 1。两种改动对前缀的影响分别为 $O(1)$ 和 $O(\log(2Y))$，对 $\sqrt{I_Y}$、$\sqrt{\mathcal B(Y)}$ 的影响至多 $O(\sqrt Y\log(2Y))$。所以 (1) 和两项全局上界仍成立。

这说明即便达到四种等价的窗口判据，也需要额外信息才能在所有固定截断点上得到同阶界。该例没有对真实的 $\psi(X)-X$ 给出下界。
