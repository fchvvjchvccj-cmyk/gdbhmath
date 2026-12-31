# 知道所有三角和的上界，能反推多少窗口能量

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-r)　·　[21　窗口等价、反推与反例](../INDEX.md#t21)

2026-12-15 · [数学资产库](../MATH-ASSETS.md) · [反射窗](REFLECTED-WINDOWS.md) · [达到上界的二次相位构造](QUADRATIC-BLOCKS.md)

[反射窗式 (3)](REFLECTED-WINDOWS.md) 给出 $\max_{N\le X}|T(N)|\le I_X$。反过来，若实序列逐项绝对值不超过 1，且对每个 $N$ 都有 $|T(N)|\ll N\log^2(2N)$，则

$$
\boxed{I_X\ll X^{4/3}\log^{4/3}(2X).}
$$

对这类序列，右端的幂次和对数因子可以同时达到。即使再要求前缀满足 Cramér 型均方界，也不能普遍降到 $X\log^2(2X)$。第 3 节说明怎样把上界用于非有界权。本文为纸面推导，未作 Lean 核验。

## 1. 同一个窗长的两种上界

实序列 $z$ 定义在正整数上，增长至多为多项式，在非正整数处补零。令 $X\ge1$ 为整数，$H$ 取正整数。写

$$
\begin{aligned}
T(N)&=\sum_{\substack{a,b\ge1\\a+b\le N}}z(a)z(b),&
A_H(t)&=\sum_{r=0}^{H-1}z(t-r),\\
i_H(X)&=\frac1H\sum_{t=1}^X|A_H(t)|^2,&
I_X&=\sum_{j\ge0,\ 2^j\le X}i_{2^j}(X),\\
U_X&=\sum_{n=1}^X|z(n)|^2,&
V_X&=\left(\sum_{N\ge1}|T(N)|^2 e^{-2N/X}\right)^{1/2}.
\end{aligned}
$$

**引理。** 对任意窗长有

$$
i_H(X)\le\min\left\{HU_X,\ e^2\sqrt{2/H}\,V_X\right\}.
\tag{1}
$$

第一项由窗内柯西不等式得到，每个 $n\le X$ 至多在 $H$ 个窗口中出现。第二项利用三角和恰好是自卷积的前缀。对 $|w|<1$ 定义

$$
F(w)=\sum_{n\ge1}z(n)w^n,\qquad D_H(w)=1+w+\cdots+w^{H-1}.
$$

则 $F(w)^2=(1-w)\sum_{N\ge1} T(N)w^N$，且 $FD_H$ 的第 $t$ 个系数为 $A_H(t)$。取 $w=e^{-1/X}e^{2\pi i\theta}$，积分均对 $0\le\theta\le1$。依次用 Parseval 等式、$|F^2|=|F|^2$ 和柯西不等式，

$$
\begin{aligned}
i_H(X)&\le \frac{e^2}{H}\int_0^1 |F(w)D_H(w)|^2\,d\theta\\
&\le \frac{e^2}{H}\,V_X
 \left(\int_0^1 |(1-w)D_H(w)^2|^2\,d\theta\right)^{1/2}.
\end{aligned}
$$

首行用了 $e^{-2t/X}\ge e^{-2}$ 对 $t\le X$ 成立。末行的多项式是 $(1-w^H)D_H(w)$，恰好有前后两段各 $H$ 个系数，分别为 $1$ 和 $-1$。再次用 Parseval 等式，积分至多为 $2H$，即得 (1)。

**合并尺度。** 若 $U_X V_X>0$，令 $H_0=(V_X/U_X)^{2/3}$。对 $H\le H_0$ 的二次幂加总第一项，对 $H>H_0$ 加总第二项。两个几何级数给出

$$
\boxed{I_X\ll H_0 U_X+H_0^{-1/2}V_X\ll U_X^{1/3}V_X^{2/3}.}
\tag{2}
$$

分界落在 $[1,X]$ 外时相应的空和取零。若有一个因子为零，由 (1) 即得 $I_X=0$。这里 $V_X$ 包括 $N>X$ 的值。只掌握一段有限数据时，不能直接丢掉这些项。若改对截断序列使用 (1)，必须同时重算截断序列的三角和。

## 2. 从逐点上界读出最敏感的尺度

记 $L_X=\log(2X)$，固定 $\beta\ge0$。假设对所有正整数有 $|T(N)|\ll N L_N^\beta$。把 $N$ 按 $kX<N\le(k+1)X$ 分段，各段对 $V_X^2$ 的贡献至多为常数乘

$$
X^3 (k+1)^2 e^{-2k}\big(L_X+\log(k+1)\big)^{2\beta}.
$$

因而 $V_X\ll_\beta X^{3/2}L_X^\beta$。若 $U_X\ll X$，由 (1) 得

$$
i_H(X)\ll\min\{XH,\ X^{3/2}L_X^\beta/\sqrt H\},
\qquad I_X\ll X^{4/3}L_X^{2\beta/3}.
\tag{3}
$$

两项在 $H_*=X^{1/3}L_X^{2\beta/3}$ 附近交会。对于 $K\ge1$，$H<H_*/K$ 和 $H>KH_*$ 两侧的二次幂之和分别至多为 $O(XH_*/K)$ 和 $O(XH_*/\sqrt K)$。因此若 $I_X\ge c XH_*$，取只依赖各常数的充分大 $K$，必有一个 $H\asymp H_*$ 贡献 $\gg XH_*$。[二次相位构造](QUADRATIC-BLOCKS.md) 正在这一尺度达到下界。

## 3. 去掉逐项有界的限制

对 $U_X\ll X L_X$ 的权，直接代入 (2) 会多出 $L_X^{1/3}$。下面这组局部条件足以去掉它。要求对每个充分大的 $X$ 有

$$
\sum_{n\le X}|z(n)|\ll X,\qquad
\max_{1\le t\le X}\sum_{t-H<n\le t}|z(n)|\ll H
\quad(X^{1/4}\le H\le X).
\tag{4}
$$

对于这些 $H$，有 $\max_{t\le X}|A_H(t)|\ll H$ 以及 $\sum_{t=1}^X|A_H(t)|\ll HX$。两者相乘再除以 $H$，得 $i_H(X)\ll XH$。更短的窗只用 $HU_X$，按二次幂求和至多 $O(X^{5/4}L_X)=O(X^{4/3})$。所以在相同三角和假设下，(3) 的 **总和上界** 仍成立。

**检验真实权。** 对 $z(n)=\Lambda(n)-1$，由 [Montgomery–Vaughan 的 Brun–Titchmarsh 界，见 Ramaré 第 16.1 节](https://ramare-olivier.github.io/TME-EMT/Latex/booklet.pdf#page=91) 取模数 1，长为 $H>1$ 的区间内素数个数 $\ll H/\log H$。左端非正时可用 $(1,1+H]$ 覆盖其中的素数。因 $\log H\ge(\log X)/4$，素数的总权重 $\ll H$。对每个 $k\ge2$，区间内的 $k$ 次幂至多 $H^{1/k}+1$ 个，这是 $x^{1/k}$ 的凹性。加总 $k\le\log_2 X$ 并计入权重，素数高次幂贡献 $\ll \sqrt H L_X^2\ll H$。这给出 (4)，再由 $\max_{n\le X}|z(n)|\ll L_X$ 得 $U_X\ll X L_X$。

这一步只核实了局部条件。若另外给出题目所求的三角和估计，以上论证能反推 $I_X\ll X^{4/3}L_X^{4/3}$。它比[方差判据](WINDOW-ENERGY-CRITERIA.md)所需的 $X L_X^2$ 大得多。一般序列的下界无法排除真实素数借助额外算术信息取得更小的能量。
