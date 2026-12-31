# 先按组求均值再取负部，只用全表平均稀疏度

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-n)　·　[12　稀疏均值与负谱估计](../INDEX.md#t12)

2026-12-16 · [数学资产库](../MATH-ASSETS.md) · [小概率振幅估计](RARE-AMPLITUDES.md) · [莫比乌斯反射应用](MOBIUS-QUERY-COST.md)

## 1. 可复用的抽样命题

给有限外层标签 $J$，给定 $J=j$ 可重抽内层实数 $Z\in[-1,1]$。已知 $\mathbb E|Z|\le\nu\le1$，条件平均绝对值可以依赖 $j$，个别组可以达到 1。对 $f(0)=0$ 的 1-Lipschitz 实函数，目标为

$$
F=\mathbb E_J f(x_J),\qquad x_j=\mathbb E[Z\mid J=j].
$$

特别可取 $f(x)=(-x)_+$ 或 $|x|$。量子模型给外层制备、以 $j$ 为控制的条件制备、标签计算、受控和逆调用。经典模型给外层抽样及同一标签下的独立条件抽样。函数值的可逆计算和精度另计。

**纸面上界。** $0<\eta<\nu$，要求加性误差 $\eta$，失败率 $\beta\in(0,1/3]$。记 $b=\sqrt\nu/\eta>1$。原始调用次数足够取

$$
\boxed{\qquad
 O\!\left(b\log^2(2b)\log(1/\beta)\right)\quad\text{量子},
 \qquad O\!\left(b^2\log^2(2b)\log(1/\beta)\right)\quad\text{经典}.} \tag{1}
$$

$\eta\ge\nu$ 可直接报零。多层相减的思路参照 [Blanchet 等的嵌套量子估计第 3 节](https://arxiv.org/pdf/2502.05094#page=8)。这里特化到带符号有界标签，以下从平均 $\mathbb E|Z|$ 推出所需逐层矩界，不用各组共有的小概率上界。

## 2. 外层均值的期望误差

若某个制备程序输出 $Y$，已知 $\mathbb E Y^2\le s^2$，则用 $O(n)$ 次调用能使

$$
\mathbb E|\widehat\mu-\mathbb E Y|\ll s/n . \tag{2}
$$

这里 $n\ge1$。根据 [Kothari–O'Donnell 定理 1.1](https://arxiv.org/pdf/2208.07544#page=2)，用 $O(m)$ 次可在概率至少 $2/3$ 下误差不超过 $s/m$。为便于在多层上相加，我们把它转为 (2)。$s=0$ 直接输出 0，把 $n$ 向上取为 $2^a$。

对 $i=0,\ldots,a-1$，取 $m=n/2^i$，重复 $O(i+1)$ 次取中位数，使半径 $r_i=2^i s/n$ 的区间 $I_i$ 漏掉真值的概率至多 $2^{-3i-4}$。最后加必定包含真值的 $I_a=[-s,s]$。选最小的 $j$ 使 $\bigcap_{i=j}^a I_i$ 非空，输出交内一点。若从第 $i$ 层起所有区间都含真值，输出与真值同在 $I_i$，相距至多 $2r_i$。因此超出此误差的概率 $\ll2^{-3i}$，且误差恒至多 $2s$。按倍长区间求和即得 (2)。成本 $\sum_{i<a}O((i+1)n/2^i)=O(n)$。$n=1$ 可直接输出零。这里没有要求原高概率算法在失败时也准确。

## 3. 量子内层与多层差

取 $q_i=2^i$，$i=1,\ldots,k$，$q_k$ 是不小于 $C b$ 的最小二次幂。用[振幅篇式 (3)](RARE-AMPLITUDES.md)在给定 $j$ 下求 $X_{q_i}$，置 $B_i=f(X_{q_i})$，$B_0=0$。于是

$$
\mathbb E(B_i-f(x_J))^2\ll \nu/q_i^2,\quad
 |\mathbb E B_k-F|\ll\sqrt\nu/q_k .
$$

对 $B_0$ 用 $\mathbb E f(x_J)^2\le\mathbb E Z^2\le\nu$。用同一 $J$ 和两个各自新制备的内层估计，令 $Y_i=B_i-B_{i-1}$。有

$$
\sum_{i=1}^k\mathbb E Y_i=\mathbb E B_k,\qquad
 \mathbb E Y_i^2\ll\nu/q_i^2 .
$$

同一 $J$ 使 $f(x_J)$ 在差中消去。若连外层标签也重抽，这个二阶界一般失败。

取 $C$ 使截断偏差至多 $\eta/12$。第 $i$ 层用 (2)，$s_i=C_1\sqrt\nu/q_i$，$n_i=\lceil C_2 k b/q_i\rceil$，取足够大的绝对常数。各层均值估计的期望绝对误差之和至多 $\eta/12$。不必要求每层独立成功。由 Markov 不等式，总误差大于 $\eta$ 的概率至多 $1/6$。一次估计的成本

$$
\sum_i O(q_i n_i)\ll k^2 b+\sum_i q_i\ll b\log^2(2b).
$$

独立重复取中位数即得 (1)。若按有限精度实施，可将目标误差先减半，每个 $B_i$ 的输出舍入在 $c\eta$ 以内，采用一致的舍入规则。末层偏差增加 $O(c\eta)$，二阶界仍同阶，因为 $\eta\ll\sqrt\nu/q_i$。制备本身的算子误差要另按调用总数控制。

## 4. 经典参照及一般模型的下界

改用 $q_i$ 次经典样本的条件平均，再取 $f$，则二阶误差 $\le\nu/q_i$。取 $q_k\asymp C b^2$，各差的二阶矩 $\ll\nu/q_i$。第 $i$ 层独立做 $\lceil C'k b^2/q_i\rceil$ 次，层间也独立。总方差 $\ll\eta^2/C'$，末层偏差 $\le\eta/\sqrt C$（向上取整）。用 Chebyshev 不等式及重复取中位数给第二个成本。

对 $0<\eta\le\nu/16$，单标签、$f(x)=(-x)_+$、$Z$ 为负的 Bernoulli 位，令概率为 $p=\nu/4$ 或 $p+3\eta$。两者都合法，估到 $\eta$ 即可区分。平方根概率向量的距离为 $O(\eta/\sqrt\nu)$，由[副本篇第 2 节](SIGN-COPIES.md)的亲和系数乘法，经典独立抽样最少 $\Omega(\nu/\eta^2)$ 次。把位制备指定成二维旋转，算子距离为 $O(\eta/\sqrt\nu)$，逐次替换给量子 $\Omega(\sqrt\nu/\eta)$。下界针对常数成功优势及这些明确的输入接口，未证明对数因子必要，也没有给出固定算术函数的查询下界。
