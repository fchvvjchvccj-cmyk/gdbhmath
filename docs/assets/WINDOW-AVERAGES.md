# 四种窗口判据无需黎曼猜想，最差的截断点也能定量控制

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-w)　·　[21　窗口等价、反推与反例](../INDEX.md#t21)

2026-12-15 · [数学资产库](../MATH-ASSETS.md) · [原方差判据](WINDOW-ENERGY-CRITERIA.md) · [达到损失的例子](ENDPOINT-LOSS.md)

**可直接复用的改进。** 原推导用 Cramér 均方界处理左右两端。改用二进分解后，对任意实序列，内部窗、选一个截断点、截断点平均、前向差分这四种 $O(X\log^2(2X))$ 上界等价。完全不需要素数或零点假设。还可以指定一组截断点，控制其平均损失。这里只证明判据之间的蕴含，没有证明真实素数满足其中任何一个上界。以下为纸面证明，未作 Lean 核验。

## 1. 量词和结论

对正整数上的实序列 $z$，记 $P(t)=\sum_{1\le n\le t}z(n)$，$t\le0$ 时为零。取 $A_h(t)=P(t)-P(t-h)$，对 $n\le0$ 令 $z(n)=0$。大写 $H$ 在求和号下只取 $1,2,4,\ldots$。记

$$
\begin{aligned}
I_X&=\sum_{H\le X}\frac1H\sum_{t=1}^X |A_H(t)|^2,\\
\mathcal B(M)&=\sum_{H\le M}\frac1H\sum_{t\in\mathbb Z}
 \left|\sum_{r=0}^{H-1}z_M(t-r)\right|^2,\qquad
 z_M=z\mathbf1_{[1,M]},\\
\mathcal V_X&=\sum_{H\le X}\frac1H\sum_{s=0}^{X-1}|P(s+H)-P(s)|^2 .
\end{aligned}
$$

令 $X=2^J$。**若要求对所有充分大的此类 $X$ 成立**，则下列四个量中的任意一个为 $O(X\log^2(2X))$，其余三个也满足同阶上界。

$$
I_X,\qquad
\min_{X\le M\le2X}\mathcal B(M),\qquad
\frac1X\sum_{M=X}^{2X-1}\mathcal B(M),\qquad
\mathcal V_X .
\tag{1}
$$

截断点均为整数。对 $z(n)=\Lambda(n)-1$，在每个实区间 $[s,s+1)$ 上，$\psi(t+H)-\psi(t)-H=P(s+H)-P(s)$，故这里的 $\mathcal V_X$ 正是[原判据](WINDOW-ENERGY-CRITERIA.md)的加法方差总和。证明还适用于把 $X\log^2(2X)$ 换成 $X^\theta\log^b(2X)$，其中 $\theta>0$、$b\ge0$ 固定。

**更细的结论。** 任取 $S\subseteq[X,2X)\cap\mathbb Z$，$K=|S|\ge1$。有绝对常数 $C$ 使

$$
\boxed{\frac1K\sum_{M\in S}\mathcal B(M)
\le C\big(1+\log^2(X/K)\big)I_{2X}.}
\tag{2}
$$

$S$ 可以事后挑选，特别可以是最差的 $K$ 个点。[对称构造](ENDPOINT-LOSS.md)证明，对每组 $X,K$，右侧因子的阶都可达到。取 $K=X$ 时没有对数损失。取 $K=1$ 时最多损失两个对数。

## 2. 两个方向上的任意整数位移

写 $r$ 为不同二次幂的和，逐个移动并相加。对 $1\le r\le Y$ 有

$$
\begin{aligned}
\sum_{t=1}^{Y}|P(t)-P(t-r)|^2&\le r I_Y,\\
\sum_{s=0}^{Y-r}|P(s+r)-P(s)|^2&\le r\mathcal V_Y.
\end{aligned}
\tag{3}
$$

例如，向左走时，把 $r=h_1+\cdots+h_m$ 展开。第 $j$ 步是 $A_{h_j}(t-h_1-\cdots-h_{j-1})$。对这些差用带权柯西不等式

$$
\left|\sum_j d_j\right|^2\le
\left(\sum_j h_j\right)\sum_j\frac{|d_j|^2}{h_j}.
$$

平移后的终点不超过 $Y$，非正终点处差为零。对 $t$ 求和后，每个尺度最多使用一次。向右走时，所有起点均在 $[0,Y-1]$ 内，故第二式同理。这个步骤既不要求独立性，也不要求不同位移之间没有重叠。

## 3. 右端，为什么最差的 $K$ 个点只损失两个对数

对 $X\le M<2X$，精确分解为

$$
\mathcal B(M)=I_M+
\sum_{H\le X}\frac1H\sum_{r=1}^{H-1}|P(M)-P(M-r)|^2.
\tag{4}
$$

取不超过 $K$ 的最大二次幂 $k$，记 $I=I_{2X}$。内部项至多 $I$。对 $H\le k$，按 $M\in S$ 平均，利用 (3) 第一式，单个窗长的尾项至多

$$
\frac1{KH}\sum_{r=1}^{H-1}r I\le\frac{H}{2K}I .
$$

按二次幂加总不超过 $I$。对 $H>k$，把前缀分成局部平均和余项

$$
D_h(t)=\frac1h\sum_{r=0}^{h-1}P(t-r),\qquad Q(t)=P(t)-D_k(t).
$$

由均方不等式和 (3)，$\sum_{t=1}^{2X}|Q(t)|^2\le k I/2$。固定 $r$ 时，$M$ 和 $M-r$ 各自不重复，所以 $|Q(M)-Q(M-r)|^2$ 在 $S$ 上的平均至多 $2kI/K\le 2I$。

再估计平滑项。对 $1\le t\le2X$ 有

$$
D_h(t)-D_{2h}(t)=\frac1{2h}\sum_{r=0}^{h-1} A_h(t-r),
\qquad
D_{2X}(t)=\frac1{2X}\sum_{r=0}^{2X-1} A_{2X}(t-r).
$$

从 $k$ 逐次加倍到 $2X$，对每段平均和各个尺度依次使用柯西不等式，得到

$$
\max_{t\le2X}|D_k(t)|^2
\le \left(1+\frac14\log_2(2X/k)\right)I .
$$

因此每个 $H>k$ 的平均尾项为 $O((1+\log(X/K))I)$，这样的窗长只有 $O(1+\log(X/K))$ 个，得 (2)。

特别地，

$$
I_X\le\min_{X\le M\le2X}\mathcal B(M)
\le\frac1X\sum_{M=X}^{2X-1}\mathcal B(M)
\ll I_{2X}.
\tag{5}
$$

最左不等式只需保留 $H\le X$ 和 $t\le X$。若只需 (5)，对全部 $H\le X$ 使用短窗的平均估计就行。

## 4. 左端，怎样从前向差分还原前缀

直接换元给出 $\mathcal V_X\le I_{2X}$。反向比较中，只有 $1\le t<H$ 的窗尚未计入，所以

$$
I_X\le\mathcal V_X+
\sum_{H\le X}\frac1H\sum_{t=0}^{H-1}|P(t)|^2.
\tag{6}
$$

令 $\mu_h=h^{-1}\sum_{s=0}^{h-1}P(s)$。每个 $H$ 的附加项分为均值平方和方差。因 $\mu_1=P(0)=0$ 且

$$
|\mu_{2h}-\mu_h|=
\left|\frac1{2h}\sum_{s=0}^{h-1}(P(s+h)-P(s))\right|
\le \tfrac12\sqrt{\mathcal V_h},
$$

有 $|\mu_H|\le \tfrac12\sum_{h<H}\sqrt{\mathcal V_h}$，这里及下文 $h$ 只对二次幂求和。对方差用成对差分恒等式和 (3) 第二式，

$$
\frac1H\sum_{t=0}^{H-1}|P(t)-\mu_H|^2
=\frac1{H^2}\sum_{r=1}^{H-1}\sum_{s=0}^{H-r-1}|P(s+r)-P(s)|^2
\le \tfrac12\mathcal V_H .
$$

若在所有二次幂处 $\mathcal V_h\ll h\log^2(2h)$，则 $\sum_{h<H}\sqrt{\mathcal V_h}\ll\sqrt H\log(2H)$。有限多个小尺度可扩大常数吸收。故 (6) 中的附加项总计 $O(X\log^2(2X))$，证明 (1)。同一论证对 $\theta>0$ 有效，因为两次求和仍是几何增长。

## 5. 只给一个尺度的前向差分，损失有多大

(5) 是一次尺度加倍的比较。由 $\mathcal V$ 到 $I$ 则用到了所有更小尺度的界。若只知道一个 $X=2^J$，可改用

$$
\boxed{I_X\le\left(1+\frac{J+1}{2}+\frac{J(J+1)}8\right)\mathcal V_X.}
\tag{7}
$$

确实，$4|\mu_{2h}-\mu_h|^2\le h^{-1}\sum_{s=0}^{h-1}|P(s+h)-P(s)|^2$。对 $h<H$ 求和，右侧至多 $\mathcal V_X$，各尺度只取自己的那一项。故 $|\mu_H|^2\le(\log_2 H)\mathcal V_X/4$。在 (6) 中加上各段的方差上界 $\mathcal V_X/2$ 即得 (7)。

**阶数可以达到。** 让序列随给定的 $X$ 变化。置 $A=\sqrt{X\log(2X)}$，取 $z(n)=\min(1,A/n)$，$n\ge1$。则

$$
\mathcal V_X\ll X\log^2(2X),\qquad I_X\gg X\log^4(2X).
$$

对每个 $H\le X$，前向差分的平方和至多

$$
A^2\left(\sum_{r=1}^H\left(\sum_{n=r}^{2H}\frac1n\right)^2+
\sum_{r>H}\frac{H^2}{r^2}\right)\ll A^2 H,
$$

其中 $r=s+1$，用到[调和尾和恒等式](ENDPOINT-LOSS.md)式 (2)。除以 $H$ 再加总即得第一式。对 $X^{3/4}\le H\le X$ 和 $H/2\le t<H$，内部窗和为 $P(t)\gg A\log X$。这样的二次幂有 $\gg\log X$ 个，给出第二式。不同的 $X$ 采用不同输入，所以与第 4 节对同一条序列的结论相容。

另有 Cramér 均方界时，[原判据](WINDOW-ENERGY-CRITERIA.md)还给出更精细的加性误差。
