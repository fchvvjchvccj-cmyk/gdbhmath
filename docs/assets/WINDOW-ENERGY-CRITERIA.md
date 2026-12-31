# 每段选一个截断点，怎样同时控制三角和与素数计数误差

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-w)　·　[21　窗口等价、反推与反例](../INDEX.md#t21)

2026-12-15 · [数学资产库](../MATH-ASSETS.md) · [反射窗恒等式](REFLECTED-WINDOWS.md) · [矩形放大](RECTANGLE-AMPLIFICATION.md) · [零点峰值](PAIR-CORRELATION-PEAKS.md)

**问题。** 截到 $M$ 再补零，越过右端的窗口会反复用到 $\psi(M)-M$。若只为了处理所有 $N\le X$ 的三角和，截断点可以在 $[X,2X]$ 里选择。这样能把端点误差按 $M$ 平均掉，最后给出的结论仍对每个 $N$ 成立。

**状态。** 下文用黎曼猜想（RH）下的 Cramér 均方界给出带加性误差的归约。若只要求四种上界互推，[任意整数位移的分解](WINDOW-AVERAGES.md)已去掉 RH 假设。[对称截断构造](ENDPOINT-LOSS.md)说明固定端点的额外损失在一般序列上可以达到。四个判据中的算术上界均未在此由 RH 单独证明。本篇没有进行 Lean 核验。

## 1. 四种可互换的条件

取 $z(n)=\Lambda(n)-1$（整数 $n\ge1$），对 $n\le0$ 补零。$\Lambda$ 为冯·曼戈尔特函数，保留素数幂。记 $\psi(x)=\sum_{n\le x}\Lambda(n)$，对整数 $t\ge0$ 记 $P(t)=\psi(t)-t$，对负整数记 $P(t)=0$。以下 $H$ 只取 $1,2,4,\ldots$。写

$$
\begin{aligned}
A_H^u(t)&=\sum_{r=0}^{H-1}u(t-r),\qquad z_M=z\mathbf1_{[1,M]},\\
I_X&=\sum_{H\le X}\frac1H\sum_{t=1}^{X}|A_H^z(t)|^2,\\
\mathcal B(M)&=\sum_{H\le M}E_H(z_M),\qquad
E_H(z_M)=\frac1H\sum_{t\in\mathbb Z}|A_H^{z_M}(t)|^2,\\
J_\psi(x,h)&=\int_0^x|\psi(t+h)-\psi(t)-h|^2\,dt,\qquad
\mathcal V_X=\sum_{H\le X}\frac{J_\psi(X,H)}H .
\end{aligned}
$$

**命题。** 假定 RH。以下各行都对所有充分大的二次幂 $X=2^J$ 作要求，隐含常数与 $X$ 无关。四行等价。

| 量 | 所需估计 | 端点处理 |
| --- | --- | --- |
| 内部窗 | $I_X\ll X\log^2 X$ | 只求和到 $t=X$ |
| 一个截断点 | $\min_{M\in[X,2X]\cap\mathbb Z}\mathcal B(M)\ll X\log^2 X$ | 同一个 $M$ 处理所有尺度的总和 |
| 截断点平均 | $X^{-1}\sum_{M=X}^{2X-1}\mathcal B(M)\ll X\log^2 X$ | 平均时去掉右端 $2X$ |
| 加法方差 | $\mathcal V_X\ll X\log^2 X$ | 用未截断的 $\psi$ 作前向差分 |

**共同推论。** 令 $T(N)=\sum_{a,b\ge1,\ a+b\le N}z(a)z(b)$。对 $N\ge2$ 取 $N\le X<2N$，由[反射窗式 (3)](REFLECTED-WINDOWS.md)得到

$$
\boxed{\displaystyle
|T(N)|\ll N\log^2 N,\qquad
|\psi(N)-N|\ll\sqrt N\,\log^{3/2}N.}
\tag{1}
$$

从内部窗到 (1) 的这一步本身无须 RH。由三角和上界反推内部窗时，[生成函数估计](REVERSE-WINDOW-ENERGY.md)给出较弱的量级。[二次相位分块](QUADRATIC-BLOCKS.md)说明在一般有界序列上不能直接反推表中的量级。

## 2. 截断点为什么可以动

对每个 $M\ge X$，只保留 $\mathcal B(M)$ 中 $H\le X$、$1\le t\le X$ 的项，恰好得到 $I_X$。所以内部窗不超过最小值，最小值不超过表中的平均。

反向估计用到 [Goldston–Suriajaya 式 (16)](https://arxiv.org/pdf/2110.14250#page=3) 的离散形式

$$
\sum_{n=0}^{Y}|P(n)|^2\ll Y^2 \qquad (Y\ge2).
\tag{2}
$$

对整数 $X\le M<2X$，不超过 $M$ 的二次幂恰为 $2^0,2^1,\ldots,2^J$。把越过右端的 $H-1$ 个窗按剩余长度 $r$ 重排，得到精确分解

$$
E_H(z_M)=
\frac1H\sum_{t=1}^M|P(t)-P(t-H)|^2+
\frac1H\sum_{r=1}^{H-1}|P(M)-P(M-r)|^2.
\tag{3}
$$

第一项对 $H$ 求和至多 $I_{2X}$。第二项固定 $H$ 后对这些 $M$ 平均，因 $|a-b|^2\le2|a|^2+2|b|^2$，至多为

$$
\frac4X\sum_{n=0}^{2X}|P(n)|^2\ll X.
$$

再对 $H$ 求和，得到

$$
I_X\le\min_{X\le M\le2X}\mathcal B(M)
\le\frac1X\sum_{M=X}^{2X-1}\mathcal B(M)
\le I_{2X}+O(X\log X).
\tag{4}
$$

最右边用的是下一段的内部窗。由于要在每一段取得统一常数，这正好足够。若平均上界的常数为 $C$，则至少一半的 $M$ 满足 $\mathcal B(M)\le2CX\log^2 X$。这里选的是一份共同截断，不能先逐窗长挑 $M$ 再把不同的截断拼成一份。

## 3. 方差与内部窗只差一个左端

整数 $X,H$ 使得被积函数在每个 $[n,n+1)$ 上为常数。换元 $t=n+H$ 得

$$
J_\psi(X,H)=\sum_{n=0}^{X-1}|P(n+H)-P(n)|^2
=\sum_{t=H}^{X+H-1}|A_H^z(t)|^2.
$$

故 $\mathcal V_X\le I_{2X}$。从内部窗反向比较时，只需补上 $1\le t<H$ 的项。由 (2) 和几何级数，

$$
I_X\le\mathcal V_X+\sum_{H\le X}\frac1H\sum_{t=1}^{H-1}|P(t)|^2
\le\mathcal V_X+O(X).
$$

结合 (4) 即证四行等价。这里用的是各尺度**总和**，允许个别尺度超过典型大小。若要在同一份补零序列上改用全部整数窗长，见[乘积比篇的比较引理](WINDOW-PRODUCTS.md)。

## 4. 固定每个终点会多要求什么

[官方拆分定理的 `hLong`](https://github.com/CGandGameEngineLearner/goldbach-proofs/blob/c6a5a42cd0b842eec733443a0beacaa839792dba/lean/Conjectures/Cuts/Cut530aa9e95fbf7c6a1ba1ca8d.lean#L10-L34) 对每个 $N$ 都使用 $z_N$，多项式乘积系数正是补零后的窗和。加上已知的短窗界，就要求 $\mathcal B(N)\ll N\log^2 N$ 对每个 $N$ 成立。

取 $H$ 为不超过 $N$ 的最大二次幂。所有窗口和的总和为 $HP(N)$，至多有 $N+H-1$ 个位置。故

$$
E_H(z_N)\ge\frac{H}{N+H-1}|P(N)|^2\ge\frac13|P(N)|^2.
$$

这个单独的长窗已迫使 $|P(N)|\ll\sqrt N\log N$。若更要求每个长窗分别为 $O(N\log N)$，则会迫使 $|P(N)|\ll\sqrt{N\log N}$。两者均比 (1) 对前缀的结论更强。可选截断不保证原拆分中的 `hLong`。采取辅助截断的其他用法可对照 [Goldston–Yang 第 6 页](https://arxiv.org/pdf/1601.06902#page=6)，式 (3)–(4) 的端点计算见上文。

## 5. 接入已知文献时要核对的量词

- **仅使用经典 RH 方差估计。** [Goldston–Suriajaya 式 (17)](https://arxiv.org/pdf/2110.14250#page=4) 给出的 $J_\psi(x,h)\ll hx\log^2(2x/h)$ 逐尺度相加只能给 $\mathcal V_X\ll X\log^3 X$。这解释了这一步估计多出的对数，不构成任何方法都不能改进的下界。
- **由零点对关联进入。** 在 RH 下，[定理 5(B)](https://arxiv.org/pdf/2110.14250#page=5) 的附加条件 (29) 足以推出 $J_\psi(x,h)\ll hx\log x$，$1\le h\le x$。逐尺度求和即可。式 (29) 需要的范围和允许误差的几何判据见[零点峰值篇](PAIR-CORRELATION-PEAKS.md)。
- **直接从乘法方差进入。** 在 RH 下，若对充分大的 $x$ 和 $1/x\le\delta\le 2e^{-\sqrt{\log x}}$ 一致有

$$
\mathcal J_\psi(x,\delta)
=\int_0^x|\psi((1+\delta)t)-\psi(t)-\delta t|^2\,dt
\ll \delta x^2\log x,
\tag{5}
$$

则由[定理 8，式 (62) 至 (63)](https://arxiv.org/pdf/2110.14250#page=12)及[引理 1，式 (66)](https://arxiv.org/pdf/2110.14250#page=13)，取 $L(x)=\log x$ 在大 $x$ 的范围，即可得到上项的加法方差界。这条推理从 (5) 开始，无须先证 (29)。困难留在 (5) 对真实素数的统一估计。若能直接证明表中的总和条件，也无须先分别估计每个 $h$。

**注意另一道已被反驳的题。** [`L-goldbach-selberg-theta-single-log` 的反例声明](https://github.com/CGandGameEngineLearner/goldbach-proofs/blob/c6a5a42cd0b842eec733443a0beacaa839792dba/lean/Conjectures/Cuts/Refute4e48e364488d66608d49c449.lean#L1331-L1337) 在 RH 下给出某对 $X\ge10^{13}$、$0<\delta\le10^{-13}$、$\delta X>1$，使只计素数的 $\theta$ 在 $[1,X]$ 上的相应积分大于 $2.5571\,\delta\log(2.0001/\delta)X^2$。这一条反例针对指定常数和 $\delta$ 依赖。式 (5) 允许统一的未知常数，使用 $\log x$，范围也不同。不能从该反例推出 (5) 失败。

在大 $O$ 意义下还可校对两种权。令 $D(t)=\psi(t)-\theta(t)$。它单调非减，由切比雪夫界逐次幂求和得 $D(2x)\ll\sqrt x$。每个高次素数幂对差 $D((1+\delta)t)-D(t)$ 的贡献只持续至多 $\delta x$ 的长度（限制在 $[0,x]$）。当 $0<\delta\le1$ 时，先用 $D(2x)$ 界住一个因子，再逐项积分，得到

$$
\int_0^x|D((1+\delta)t)-D(t)|^2\,dt
\le \delta x D(2x)^2\ll\delta x^2.
$$

这能转移同区间的大 $O$ 界，不能保留原来的精确常数。

## 6. 只控制少数过大尺度的办法

固定 $X\le M<2X$，令 $m=J+1$，$B_j=E_{2^j}(z_M)/(X\log X)$。若存在与 $X$ 无关的 $C,\eta>0$ 使

$$
\#\{0\le j\le J:B_j\ge t\}\le Cm\,t^{-1-\eta}\qquad(t\ge1),
$$

对 $t$ 分层积分得 $\sum_j B_j\le m+Cm/\eta$。所以每段能为某一个 $M$ 证明该尾界就足够。指数恰为 1 时，仅对这一上界积分会出现额外的对数。反向不成立，例如抽象序列只有一个值为 $m$，其余全零，总和合格，却不满足任意固定 $\eta>0$ 的统一尾界。

若能对每个非空尺度子集都抽出正比例的好子集，可对照[子集抽取引理](SUBSET-EXTRACTION.md)。若仅在随机符号模型下得到全窗长控制，先检查[独立性要求](WINDOW-MARTINGALE.md)和[重复使用符号的代价](ONE-ENDPOINT.md)。[矩形篇式 (8)](RECTANGLE-AMPLIFICATION.md)则按步长计数，仍须证明步长一与足量其他步长之间的比较。
