# 保留所有素数，只微调极少数对数权，中心三角和可以改变多少

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-p)　·　[18　同零点改权与反推](../INDEX.md#t18)

2026-12-16 · [数学资产库](../MATH-ASSETS.md) · [成对零和块](PAIRED-SCALE-BLOCKS.md) · [线性检验](PRIME-LINEAR-TESTS.md) · [扰动的上界](PERTURBATION-ENVELOPE.md) · [两段扰动](PRIME-WEIGHT-PROBES.md) · [保留全部零点的变体](SAME-ZEROS.md)

**检验目的。** 若一条证明只使用素数的位置、正权、若干分布估计和逐窗方差，它能否自动处理与 $\log p$ 非常接近的权？这里保持每一个素数的位置，让所有合数上的未中心化权仍为零。只在约平方根个素数上作趋于零的相对改变，已经足以使中心三角和超过 $N\log^2 N$ 的量级。

**范围。** 构造和三角和下界无条件。把真实权的经典前缀均方和逐窗方差上界传给新权时使用黎曼猜想（RH）。本文为纸面证明，未作 Lean 核验，未作优先权判断。结果只涉及改权后的序列，不反驳原题。任何偶数的无权素数分拆数都没有改变。

## 1. 同一个扰动的几项性质

记 $L_X=\log(2X)$，$M_X=\sqrt X L_X$。对正整数上的实列 $f,g$，非正整数处补零，定义

$$
\begin{aligned}
P_f(t)&=\sum_{n=1}^t f(n),\qquad
E_H(f;X)=\frac1H\sum_{t=1}^X|P_f(t)-P_f(t-H)|^2,\\
T_{f,g}(N)&=\sum_{a,b\ge1,\ a+b\le N}f(a)g(b),\qquad T_f=T_{f,f}.
\end{aligned}
$$

非正下标的前缀为零。令 $w(n)=(\log n)\mathbf1_{\mathbb P}(n)$，$z=w-1$。存在一份实列 $e$，在非素数处为零，且 $|e(p)|\le(\log p)/4$。设 $w_\pm=w\pm e$，$z_\pm=z\pm e$。两份新权的支撑都恰为素数集。还可同时做到

$$
\begin{aligned}
\frac{|e(p)|}{\log p}&\ll L_p^{-1/8},&
\#\{p\le X:e(p)\ne0\}&\ll\sqrt X\exp(\sqrt{L_X}),\\
\max_{t\le X}|P_e(t)|&\ll\sqrt X L_X^{7/8},&
\sum_{t=1}^X|P_e(t)|^2&\ll X^{3/2} L_X^3,\\
E_H(e;X)&\ll X\log^2(2X/H)&& (1\le H\le X).
\end{aligned}
\tag{1}
$$

**主要下界。** 对每个充分大的终点 $Y=4^J$，两个符号都满足

$$
\boxed{\displaystyle
|T_{z_\pm}(Y)|\ \ge\ |T_z(Y)|+c\,Y L_Y^{9/4}.}
\tag{2}
$$

这里 $c>0$ 为绝对常数。改权的方向可以预先依据原序列在各个 $Y$ 的三角和符号选定。无需预设原序列满足任何待证上界。

此外，同一份扰动还可满足[线性检验篇](PRIME-LINEAR-TESTS.md)中的全频率、剩余类和预先指定的多项式个线性测试界。第 5 节给出共同选择的依据。

## 2. 只需要大多数短区间有足够的素数

下文每一代对应 $Y=4^J$，简写 $L=L_Y$、$M=M_Y$。对这一代先允许一般参数

$$
4\le g\le Y^{1/6},\qquad 0<\eta\le1,\qquad
\mathcal H_Y=\{h=2^k:M/g\le h\le M\}.
\tag{3}
$$

本文的主例取 $g=\exp(\sqrt L)$，$\eta=L^{-1/8}$，从足够大的 $J$ 开始。所有 $h$ 均在 $[Y^{1/3},Y^{2/3}]$ 中。以下用两个互补事实。

**大多数位置的下界。** 对每个这样的整数 $h$，在 $[Y/4,3Y/4]$ 内，只有 $o(Y)$ 个整数右端点 $t$ 会使
$\sum_{t-h<p\le t}\log p<h/2$，误差对 $h$ 一致。依据是 [Zaccagnini，Primes in almost all short intervals，首页定理](https://matwbn.icm.edu.pl/ksiazki/aa/aa84/aa8432.pdf#page=1)。取文中 $\varepsilon(x)=0$，在 $x=Y/4,Y/2$ 两段上用

$$
\int_x^{2x}\left|\pi(t)-\pi(t-h)-h/\log t\right|^2\,dt
\ll \frac{xh^2}{\log^2 x}
\left(\frac{\log\log x}{\log x}\right)^2 .
$$

整数 $h$ 使计数在每个单位格内恒定，且格内各相关素数的对数都为 $\log Y+O(1)$。不合格格子各贡献 $\gg h^2/\log^2Y$，端点至多另计常数个。这就得到所需的一致界。每个尺度可以有不同的坏位置集。

**任意位置的上界。** [有限筛篇式 (3)](SIEVE-OVERLAP.md)取一个偏移 0，得长 $s\ge2$ 的正整数区间中素数至多 $O(s/\log(2s))$ 个。因此在 $[1,n]$ 内，任意长度 $s\ge Y^{1/4}$ 的区间上

$$
\sum |z(a)|\ll s\left(1+\frac{\log(2n)}{L}\right).
\tag{4}
$$

与 $[1,n]$ 只部分相交时先用完整的 $s$ 个位置控制素数个数，再用 $\log(2n)$ 控制保留的权。实际构造中的 $n\ge Y$。

## 3. 四个区间怎样给出确定的配对贡献

对每个 $h\in\mathcal H_Y$ 取 $B_h=\lfloor M^2/h^2\rfloor$ 对块。每个左块 $a_i=b+i$，$1\le i\le4h$，位于 $(3Y/8,7Y/16]$。右块以 $a'_k=Y-b-k$ 反射，放在 $[9Y/16,5Y/8)$。只用四个长度为 $h$ 的区间。

| 位置 | 使用的整数下标 | 这一段的 $e$ 总和 |
| --- | --- | --- |
| 左块第一段 | $h<i\le2h$ | $\varepsilon m_h$ |
| 左块第二段 | $3h<i\le4h$ | $-\varepsilon m_h$ |
| 右块第一段 | $1\le k\le h$ | $-\varepsilon s_Y m_h$ |
| 右块第二段 | $2h<k\le3h$ | $\varepsilon s_Y m_h$ |

这里 $m_h=\eta h/8$，每对块有自己的 $\varepsilon=\pm1$。取 $s_Y=1$ 当 $T_z(Y)\ge0$，否则取 $s_Y=-1$。要求四段的原权总和都至少为 $h/2$。在每段按原权 $w$ 的比例分配表中总和，故 $|e(p)|\le\eta(\log p)/4$。其余位置取零。每个单块总和为零，块内前缀绝对值至多 $m_h$。

**位置足够。** 按 $h$ 从大到小放块。对当前的 $h$，四段右端点各自是 $b$ 的斜率为 $\pm1$ 的仿射函数。所以第 2 节最多排除 $o(Y)$ 个起点。若已放的左块长度为 $4k$，则 $k\ge h$，它最多排除 $4k+4h\le8k$ 个新起点。总排除数至多

$$
8\sum_{k\in\mathcal H_Y} k B_k\ll M^2\sum_{k\in\mathcal H_Y}1/k\ll Mg=o(Y).
$$

原有 $\asymp Y$ 个候选起点，因此能依次放完。右侧由反射自动互不相交。不需要同一个位置在所有尺度都合格。

**在 $Y$ 处精确求和。** 左右配对的条件是 $i\le k$。表中仅左块第一段与右块第二段全部配对，其他组合都无贡献。两个顺序合计 $2s_Ym_h^2$。不同对的左右块之间，由左块互不相交且有先后次序，配对要么全部成立，要么全不成立。两种情况的贡献均为零。两个左块任意位置均可配对，两个右块均不可配对，自配对也按此处理。

以前各代的位置都小于等于 $5Y/32$，与当代任一点相加都不超过 $Y$，整块总和为零。以后的点都超过 $Y$。故对所有符号选择都有

$$
\boxed{\displaystyle
T_e(Y)=2s_Y\sum_{h\in\mathcal H_Y}B_h m_h^2,\qquad
s_Y T_e(Y)\asymp \eta^2 M^2\log g .}
\tag{5}
$$

末步用了 $M^2/2\le B_hh^2\le M^2$ 和 $\#\mathcal H_Y\asymp\log g$。

## 4. 扰动的前缀和每种窗长

记第 $Y$ 代为 $e_Y$。支撑是 $O(g^2)$ 个区间的子集，区间总长度为 $O(Mg)$，因为 $\sum B_h\ll g^2$、$\sum B_hh\ll Mg$。利用第 2 节的单区间筛界，受影响的素数个数为 $O(Mg/L)$。还有

$$
\sum_n|e_Y(n)|\ll\eta Mg,\qquad
\max_t|P_{e_Y}(t)|\ll\eta M,\qquad
\sum_t |P_{e_Y}(t)|^2\ll \eta^2\sum_h B_hh^3\ll\eta^2 M^3 .
\tag{6}
$$

最后一步使用单块前缀只在该块内非零。

**全窗估计。** 对任意整数 $H\ge1$，有

$$
\frac1H\sum_{t\in\mathbb Z}|P_{e_Y}(t)-P_{e_Y}(t-H)|^2
\ll\eta^2 M^2\min(1,M/H).
\tag{7}
$$

$M/H$ 这一项直接来自 (6)。为证明另一项，先看 $H<Y^{1/4}$。窗内用柯西不等式，左端至多
$H\sum |e_Y|^2\ll H\eta^2 L Mg\ll\eta^2 M^2$，因为 $g\le Y^{1/6}$。

若 $H\ge Y^{1/4}$，分出 $h<H$ 的块。它们的前缀平方和至多
$C\eta^2 M^2\sum_{h<H}h\ll\eta^2 M^2 H$，足够控制差分。其余块合计的绝对质量至多 $C\eta M^2/H$，任一长度 $H$ 窗中的绝对质量由筛界至多 $C\eta H$。每个点在全轴上恰出现在 $H$ 个窗中，这两个界相乘即可。两部分合并得到 (7)。

各代的前缀支撑互不相交，任一个差分的两端至多落在两代中，因而合并时平方至多损失因子 2。内部窗只需计 $Y\le8X/3$。由 (7) 得 $E_H(e;X)\ll XL_X^2$，也有 $E_H(e;X)\ll X^{3/2}L_X^3/H$。在 $H\le X^{3/4}$ 时用第一界，在更大窗长用第二界，即证 (1) 的逐窗估计。其他各行由 (6) 和几何级数得到。

## 5. 避免原权的交叉项抵消指定的增量

现在只在每一代内部，给各对块独立选等概率正负号。写 $n=4^rY$，$r=0,1,\ldots$。在

$$
T_{z,e_Y}(n)=\sum_{a=1}^{n-1}z(a)P_{e_Y}(n-a)
$$

中，每个符号的系数绝对值至多 $C\eta h^2(1+r)$。这是因为对应的前缀只占两段长 $4h$ 的区间，高度至多 $m_h$，而反射后的两个区间可用 (4)。故随机和均值为零，方差至多

$$
C\eta^2(1+r)^2\sum_h B_hh^4
\ll\eta^2(1+r)^2M^4.
$$

对每个 $r$ 用切比雪夫不等式，再合并全部 $r$。因 $\sum_{r\ge0}(1+r)^{-2}<\infty$，取绝对常数 $C_*$ 充分大，以至少 $3/4$ 的概率同时有

$$
|T_{z,e_Y}(4^rY)|\le C_*\eta M^2(1+r)^2\qquad(r\ge0).
\tag{8}
$$

每代可选一组满足 (8) 的符号，还可同时满足[线性检验篇](PRIME-LINEAR-TESTS.md)中失败概率小于 $1/4$ 的检验。逐代固定即可，不需要把无穷多个概率相乘。

在终点 $Y=4^J$，把第 $Y/4^r$ 代的 (8) 加起来，利用 $\eta\le1$ 和 $\sum_{r\ge0}4^{-r}(1+r)^2<\infty$，得到 $|T_{z,e}(Y)|\ll M_Y^2$。因此

$$
s_Y T_{z_\pm}(Y)
=|T_z(Y)|+s_Y T_e(Y)\pm2s_Y T_{z,e}(Y)
\ge |T_z(Y)|+c\eta^2 M_Y^2\log g-O(M_Y^2).
\tag{9}
$$

主例中 $\eta^2\log g=L_Y^{1/4}$，由此得到 (2)。该论证对任意满足 (3) 且 $\eta^2\log g\to\infty$ 的逐代参数也成立。

## 6. 和真实素数问题的关系

在 RH 下，[Goldston–Suriajaya 式 (16)、(17)](https://arxiv.org/pdf/2110.14250#page=3)及[去素数幂的推导](PRIME-POWER-WINDOWS.md)给出 $z$ 的前缀均方 $O(X^2)$ 和逐窗上界 $E_H(z;X)\ll X\log^2(2X/H)$。由 (1) 和平方三角不等式，$z_+$ 与 $z_-$ 也满足这两条界。由 (2)，两者都不满足 $T(N)\ll N\log^2 N$。

因此一条拟议证明若对这些改权完全不敏感，就还没有用足原权的信息。本例容许使用素数的位置和正性。精确的对数系数、相应的狄利克雷级数恒等式或更细的相关信息仍能区分原权与改权。对未修改的 $\Lambda-1$，本篇没有推出任何超出目标量级的下界。
