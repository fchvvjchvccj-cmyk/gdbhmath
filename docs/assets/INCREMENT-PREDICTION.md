# 只看前一段分拆数，能把后一段预测到什么精度

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-i)　·　[16　带噪预测与覆盖数](../INDEX.md#t16)

2026-12-16 · [数学资产库](../MATH-ASSETS.md) · [余数恢复](PRIME-RESIDUE-RECOVERY.md) · [增量模型](GOLDBACH-INCREMENT-PROCESS.md) · [无限序列的频谱](INCREMENT-SPECTRUM.md)

**问题。** 隐去起点，只给前 $2k$ 个位置的归一化数值。读出小素数余数之后，可以预测后面任意指定位置，还能控制下一段累计误差。独立余数模型中，即使把过去每个素数的命中位置都交给预测者，仍有一项不可消掉的误差。本篇区分这两种输入。以下是纸面推导，未作 Lean 核验。

## 1. 只用带误差的数值

令 $V_j$ 表示[增量篇](GOLDBACH-INCREMENT-PROCESS.md)中的任一列 $G_j$、$\mathfrak S(n+j)$、$1+\Delta T(n+j)/n$ 或 $\mathcal R(n+j)/\mathcal I(n+j)$。最后一列计真实有序素数对。模型的期望对独立余数取，真实序列的期望对 $J$ 中的均匀整数起点取，$J$ 和 $R$ 同该篇。取 $k\to\infty$。真实序列要求 $k\le(\log X)^A$，$A>0$ 固定。

给定前 $2k$ 项，每项观测误差绝对值至多 $1/(2000k)$。采用[余数恢复篇](PRIME-RESIDUE-RECOVERY.md)的确定性规则，取失败概率指数 $D=12$，令 $z=c_D k\log\log k/\log k$。以读出的余数 $\widehat r_p$ 定义

$$
\widehat V_j=2C_2\mathbf1_{2\mid \widehat r+j}
  \prod_{\substack{2<p\le z\\p\mid\widehat r+j}}
       \left(1+\frac1{p-2}\right).
$$

若读入数据无法按规则分组，令预测为零。对预先指定的未来位置 $j>2k$，一致地有

$$
\boxed{\quad
\mathbb E|\widehat V_j-V_j|\ll\frac1{z\log z}
\ll\frac1{k\log\log k},\qquad
\mathbb E|\widehat V_j-V_j|^2\ll\frac1{z^2\log z}
\ll\frac{\log k}{k^2(\log\log k)^2}.
\quad}
\tag{1}
$$

真实序列还要求 $j\le(\log X)^{A'}$，$A'$ 可为任意固定常数，隐含常数允许依赖于 $A,A'$。在模型上对任意固定选取的 $j$ 都适用。期望界对符合上界的观测误差一致，未假设误差独立。

## 2. 从完整乘积减去小素数预测

先用真实余数作截断，所得记为 $G_j^{[z]}$。在独立余数模型中，$G_j=G_j^{[z]}U$，其中

$$
U=\prod_{\substack{p>z\\p\mid r+j}}(1+c_p),\qquad c_p=1/(p-2).
$$

$U$ 与 $G_j^{[z]}$ 独立。截断值的固定阶矩一致有界。对尾部，

$$
\mathbb E U-1=\prod_{p>z}(1+c_p/p)-1\ll\frac1{z\log z},
$$

$$
\frac{\mathbb E U^2}{(\mathbb E U)^2}
=\prod_{p>z}\left(1+\frac{c_p^2(1/p-1/p^2)}{(1+c_p/p)^2}\right)
=1+O\left(\frac1{z^2\log z}\right).
$$

两式用素数定理上界分倍区间估计。因此 $\mathbb E(U-1)^2\ll1/(z^2\log z)$，得 (1) 的两个主界。

**算术平均也保留这些精度。** 把 $G_j$ 换为 $\mathfrak S(n+j)$，截断也按 $n+j$ 的真实整除条件计算。对二者任意固定非负整数次幂的乘积，只要次数和为正，期望与独立余数平均相差 $O(X^{-1/3})$，对 $z$ 一致。去掉常数幂和偶数限制后，将各奇素数因子展开成 $1+b_p\mathbf1_{p\mid n+j}$，$0\le b_p\ll1/p$。对奇平方自由数 $d$ 写 $b_d=\prod_{p\mid d} b_p$。条件 $2d\mid n+j$ 的比例为 $1/(2d)+O(1/H)$。因 $n+j\le2X$，全部取整误差至多

$$
\frac{C}{H}\sum_{d\le2X} b_d
\le\frac{C}{H}\prod_{2<p\le2X}(1+b_p)\ll H^{-1}\log^{C'}X,
$$

这里用 [Mertens 乘积公式](https://dms.umontreal.ca/~andrew/Courses/Chapter2.pdf#page=16)。模型中 $d>2X$ 的尾部至多 $O(X^{-1/2}\sum_d b_d/\sqrt d)=O(X^{-1/2})$，由收敛乘积可知。这就证明矩比较。由于尾部增益非负，一阶绝对误差是两个均值之差。二阶误差展开成三个矩分别比较即可。

由[增量篇式 (2) 及第 4 节](GOLDBACH-INCREMENT-PROCESS.md)，真实三角和及无权分拆数也可在任意固定对数负幂精度下作上述替换。最后计入读错余数的概率 $O(k^{-12})$。正确和错误的截断预测都至多 $O(\log z)$，故将理想预测换成实际预测的二阶代价为 $O(k^{-12}\log^2 z)$。全程无需把未来位置与过去数据视为独立。

## 3. 一次预测一段

设 $m=o(k\log\log k)$。将 (1) 第一式求和得

$$
\mathbb E\max_{1\le u\le m}
\left|\sum_{j=2k+1}^{2k+u}(\widehat V_j-V_j)\right|
\le \sum_{j=2k+1}^{2k+m}\mathbb E|\widehat V_j-V_j|
\ll\frac{m}{k\log\log k}=o(1).
$$

特别地，若观测的是三角和归一化增量列，取 $m=k$，则 $\sum_{j=2k+1}^{2k+u}(\widehat V_j-1)$ 同时预测所有 $(T(n+2k+u)-T(n+2k))/n$，最大绝对误差的期望为 $O(1/\log\log k)$。结论针对隐藏起点的数列，不含 $T(n+2k)$ 的绝对位置。这里的未来区间预先固定，单点期望界没有用来控制任意远位置的上确界。

## 4. 如果直接给出全部命中位置

本节只讨论独立余数模型。给定 $\mathcal F_{2k}$，即每个素数在 $1,\ldots,2k$ 中的全部命中位置。它决定过去的 $G_j$。令 $j_*$ 是 $2k$ 之后第一个满足 $2\mid r+j_*$ 的位置，奇偶性已知。对 $s=1,2$，

$$
\boxed{\qquad
\inf_{\widehat G\ \mathcal F_{2k}\text{ 可测}}
\mathbb E|\widehat G-G_{j_*}|^s
\asymp\frac1{k^s\log k}.
\qquad}
\tag{2}
$$

**上界。** 所有 $p\le2k$ 都至少命中一次，故其余数可知。以 $z=2k$ 截断，用第 2 节的矩估计即可。$j_*$ 仅依赖奇偶性，不影响奇素数的独立性。

**下界。** 额外告诉预测者除了 $4k<p\le8k$ 外全部余数。区间内已命中过的素数无法在 $j_*$ 再命中。未命中的素数各自仍有 $p-2k$ 种选择，恰有一种命中 $j_*$，条件概率 $q_p=1/(p-2k)$，彼此独立。令 $s_0$ 为未命中素数的这些概率之和。由素数定理，

$$
s_0\ll1/\log k,\qquad
\mathbb E s_0=\sum_{4k<p\le8k}\frac{1-2k/p}{p-2k}
=\sum_{4k<p\le8k}\frac1p\asymp1/\log k .
$$

条件下，这组素数没有一个命中的概率至少为 $1-s_0$，对应未来值为已知的 $a\ge2C_2$。至少一个命中的概率至少为 $1-e^{-s_0}\gg s_0$，对应未来值至少为 $a+c/k$。任意预测值距离前者或后者至少为 $c/(2k)$，故条件损失至少为常数乘 $s_0/k^s$。取期望便得下界。提供更多信息后仍有此下界，原信息下自然也有。

**只给数值时的后续结果。** (2) 仍给出下界，因为过去的精确数值由命中表决定。[预测误差总览](PREDICTION-RISK.md)按逐项允许误差配平了模型中下一有效位置的上下界，并在一定窗长和精度内将下界转给整数样本。误差上限为本篇的 $1/(2000k)$ 时，上界直接用 (1)，下界可用该总览中更小的 $1/(10^4k)$ 误差机制。只看精确整数数据时的下界仍待研究。
