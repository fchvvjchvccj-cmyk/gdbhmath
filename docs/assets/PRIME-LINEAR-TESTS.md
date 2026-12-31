# 同一份素数权扰动，在线性检验中能有多小

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-p)　·　[18　同零点改权与反推](../INDEX.md#t18)

2026-12-16 · [数学资产库](../MATH-ASSETS.md) · [素数上的成对分块](PRIME-BLOCK-PERTURBATIONS.md) · [抽样判据](TRIANGLE-SAMPLING.md) · [余弦频段的限度](BAND-CANCELLATION-TEST.md)

**问题。** 已经把支撑限制为全部真实素数，再加入剩余类、傅里叶和与逐点加权配对的近似，能否消除[成对分块](PRIME-BLOCK-PERTURBATIONS.md)产生的三角和偏差？本篇量化哪些精度仍然容许这个例子。以下为无条件的纸面推导，未作 Lean 核验。

令 $L_X=\log(2X)$，$w(n)=(\log n)\mathbf1_{\mathbb P}(n)$，$z=w-1$。沿用分块篇主例 $g_Y=\exp(\sqrt{L_Y})$、$\eta_Y=L_Y^{-1/8}$，令 $e$ 表示扰动，$w_\pm=w\pm e$，$z_\pm=z\pm e$。写 $\mathrm e(x)=\exp(2\pi i x)$。两份新权共用同一个 $e$。

## 1. 不依赖随机性的两类估计

**剩余类。** 对每个 $1\le Q\le X$，有

$$
\boxed{\displaystyle
\sum_{q\le Q}\max_{a\bmod q}\max_{t\le X}
\left|\sum_{\substack{n\le t\\n\equiv a\bmod q}}e(n)\right|
\ll L_X^2\left(
\sqrt X\exp(\sqrt{L_X})\log(2Q)+Q\exp(2\sqrt{L_X})
\right).}
\tag{1}
$$

证明只用位置。由[分块篇第 4 节](PRIME-BLOCK-PERTURBATIONS.md)，第 $Y$ 代所改素数位于 $O(g_Y^2)$ 个区间中，总长度 $O(\sqrt Y L_Y g_Y)$。在 $[1,X]$ 中合并所遇到的 $Y=4^J\le8X/3$，得到区间数 $K\ll L_X\exp(2\sqrt{L_X})$ 及总长度 $S\ll\sqrt X L_X\exp(\sqrt{L_X})$。长 $s$ 的一段在给定模 $q$ 的一个剩余类里至多有 $s/q+1$ 个点，截断只会缩短各段。每点权变动至多 $L_X$，按 $q$ 求和得到 $L_X(S\sum_{q\le Q}1/q+KQ)\ll L_X(S\log(2Q)+KQ)$，即 (1)。

特别地，对任意固定 $0\le\vartheta<1$、$A>0$，取 $Q=X^\vartheta$，右侧为 $o(X/L_X^A)$。因此若原权在这段模数范围内**另有**相同形式的平均分布上界，替换为任一新权后仍保留相同的大 $O$ 估计。这里只界定新旧之间的差，没有声称真实素数的分布水平达到 1。实际取更大的 $Q$ 时应直接看 (1)。

**逐点配对。** 记 $G_f(n)=\sum_{a=1}^{n-1}f(a)f(n-a)$。两种符号均有

$$
\boxed{\displaystyle
|G_{w_\pm}(n)-G_w(n)|\ll
\sqrt n L_n^2\exp(\sqrt{L_n}).}
\tag{2}
$$

右端为 $n^{1/2+o(1)}$。因为 $\sum_{a\le n}|e(a)|\ll\sqrt n L_n\exp(\sqrt{L_n})$，且 $w,w_\pm$ 的最大值为 $O(L_n)$，把两个乘积之差按两个因子依次相减即可。同理，中心化后相邻两项的三角和增量只变化 $O(\sqrt n L_n^2\exp(\sqrt{L_n}))$。支撑未变，所有无权配对数完全相同。

## 2. 同时通过预先给定的线性检验

对每个 $Y=4^J$，预先选取至多 $Y^B$ 个复函数 $f$，定义在 $[1,Y]$ 上，满足 $\max|f|\le1$。$B$ 为固定常数。函数可以依赖素数位置、原来的权和已经选定的块，但选择函数时尚未选择本代的符号。

**引理。** 在保留分块篇式 (8) 的同时，可以选定本代的符号，使所有这些函数满足

$$
\left|\sum_n e_Y(n)f(n)\right|
\ll_B\eta_Y M_Y\sqrt{L_Y\log g_Y}
=\sqrt Y L_Y^{13/8},
\qquad M_Y=\sqrt Y L_Y .
\tag{3}
$$

**证明。** 每一对块共用一个符号，四段绝对质量合计 $4m_h=\eta_Y h/2$。因此对实部和虚部，独立符号的各系数绝对值都不超过 $\eta_Y h/2$。系数平方和至多

$$
V=C\eta_Y^2\sum_{h\in\mathcal H_Y} B_h h^2
\ll\eta_Y^2 M_Y^2\log g_Y.
$$

给定一个实部或虚部，利用 $\cosh x\le\exp(x^2/2)$ 可得超过绝对值 $u$ 的概率至多 $2\exp(-u^2/(2V))$。若复数模长超过 $s$，至少一个分量的绝对值超过 $s/\sqrt2$。取 $s=C_B\sqrt{VL_Y}$，总失败概率至多 $4Y^B\exp(-C_B^2 L_Y/4)$，选择 $C_B$ 使它小于 $1/4$。由分块篇第 5 节，本代对所有未来目标的交叉项失败概率至多 $1/4$。故可以同时满足两组要求。

这里的量词是先给定检验族，再选择符号。如果根据已经选出的 $e$ 临时加入 $f(n)=\operatorname{sgn} e(n)$，读到的会是全部绝对质量。

## 3. 所有频率、所有截断与单个剩余类

式 (3) 可以与以下连续参数检验同时成立，

$$
\boxed{\displaystyle
\sup_{\alpha\in\mathbb R}
\sup_{q\ge1,\ a\bmod q}
\max_{t\le X}
\left|\sum_{\substack{n\le t\\n\equiv a\bmod q}}
e(n)\,\mathrm e(n\alpha)\right|
\ll \sqrt X L_X^{13/8}.}
\tag{4}
$$

在第 $Y$ 代把频率限制到步长 $Y^{-4}$ 的单位圆网格，取 $q\le Y$、全部剩余类以及整数截断点 $t\le Y$。所需函数个数 $O(Y^7)$，并入第 2 节的检验族。对任一实频率选最近的网格点，误差至多

$$
2\pi Y^{-4}\sum_{n\le Y}n|e_Y(n)|
\ll Y^{-3}\eta_Y M_Yg_Y=o(1).
$$

若 $q>Y$，一个给定剩余类在本代至多一个位置，直接用 $O(L_Y)$ 即可。再对 $Y\le8X/3$ 的各代按几何级数求和，得到 (4)。这同时包括纯傅里叶和与纯剩余类截断和。式 (1) 在大量模数上相加时另有优势。

**对照余弦公式。** 取 $q=1$，乘上 $\mathrm e(-\alpha/2)$ 后取实部，(4) 同时控制[抽样判据式 (8)](TRIANGLE-SAMPLING.md)中每个余弦系数的线性变化。该式随后还要平方、乘权并交替求和，不能直接把 (4) 当成最终误差界。

## 4. 同一个例子保留下来的差距

每代按上述方式选符号，不改变[分块篇式 (5)](PRIME-BLOCK-PERTURBATIONS.md)的确定贡献，也不丢失该篇式 (8)。因此对每个充分大的 $Y=4^J$，两份改权均有

$$
|T_{z_\pm}(Y)|-|T_z(Y)|\gg Y L_Y^{9/4}.
$$

这和 (1)、(2)、(4) 同时成立。即便一个方法能把各线性测试的新旧差控制到这些数量级，只靠这样的误差传递仍不足以保证三角和只变化 $O(YL_Y^2)$。若另有更高精度、依赖新权的自适应检验或精确算术恒等式，本例没有排除它们。
