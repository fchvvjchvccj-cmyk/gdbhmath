# 临界线上，商的对数与它的导数能区分哪些缺口

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-c)　·　[14　指定缺口与约数恒等式的稳定性](../INDEX.md#t14)

2026-12-16 · [数学资产库](../MATH-ASSETS.md) · [前缀的梅林判据](MELLIN-STABILITY.md) · [约数偏差](DIVISOR-DEFECT.md) · [指定缺口](PRESCRIBED-GAPS.md)

**观察对象。** 若两函数零点与极点阶数相同，取负对数导数之差后，这些点的主部抵消。下面测量余下的全纯函数。测量不带 $1/s$ 因子，因而与前文虚轴附近的梅林判据不同。以下为纸面推导，待独立复核。

## 1. 临界线与右移直线

设 $|e|\le\Lambda$，固定狄利克雷特征 $\chi$，假设每个 $\epsilon>0$ 都有 $\sum_{n\le x}e(n)\chi(n)\ll_{\chi,\epsilon}x^\epsilon$。在 $0\le a\le1$ 时记

$$
A_a(n)=e(n)\chi(n)(\log n)^{a-1}\quad(n\ge2),\qquad
D_a(s)=\sum_{n\ge2}A_a(n)n^{-s},\qquad
M_a(\sigma,T)=\frac1{2T}\int_{-T}^T|D_a(\sigma+it)|^2dt .
$$

分部求和使 $D_a$ 在 $\Re s>0$ 内全纯。对[指定缺口模型](PRESCRIBED-GAPS.md)，取 $e=u-\Lambda$，$D_0$ 是商 $Z(s,\chi)/L(s,\chi)$ 在右侧趋于 1 时所选的对数，$D_1=-D_0'$。假设对每个固定 $\chi$ 由该篇式 (2) 保证。

对 $\sigma>1/2$，以及对临界线的下极限，分别有

$$
\begin{aligned}
\lim_{T\to\infty}M_a(\sigma,T)&=\sum_{n\ge2}|A_a(n)|^2 n^{-2\sigma},\\
\liminf_{T\to\infty}M_a(1/2,T)&\ge\sum_{n\ge2}|A_a(n)|^2/n .
\end{aligned}
\tag{1}
$$

下式允许右侧为无穷。取 $a=1$，去掉有限个整除模数的素数和全部高次幂只差有限量。因此[约数偏差篇](DIVISOR-DEFECT.md)的 $\mathcal E=\sum_p e(p)^2/p<\infty$ 等价于

$$
\sup_{1/2<\sigma\le1}\ \lim_{T\to\infty}M_1(\sigma,T)<\infty .
$$

临界线下极限有限也足够推出 $\mathcal E<\infty$。这里没有一般性地交换 $\sigma\downarrow1/2$ 与 $T\to\infty$。

## 2. 直接回收有限高度内的系数

固定 $0<\eta<1$。对每个 $\rho>0$，有

$$
\boxed{\displaystyle
\sum_{2\le n\le T^{1-\eta}}\frac{|A_a(n)|^2}{n}
\le(1+\rho)M_a(1/2,T)+o(1).}
\tag{2}
$$

选光滑实函数 $W$，支撑在 $(-1,1)$，$0\le W\le1+\rho$，$\int W=2$。例如先取略短于 $[-1,1]$ 的区间指示函数，作紧支撑的光滑平均，再归一化。用 $W(t/T)dt/(2T)$ 作内积。$|t|\le T$ 时，截到 $n\le T^4$ 的误差由前缀和分部求和至多为 $O_\epsilon((1+T)T^{-2+4\epsilon})$。令 $P$ 为 $n\le T^{1-\eta}$ 的短多项式。计算 $2\Re\langle D_a,P\rangle-\|P\|^2\le\|D_a\|^2$，其中函数均取在临界线上。

只要 $m\le T^{1-\eta}$ 且 $n\ne m$，就有 $T|\log(n/m)|\gg T^\eta$。分部积分任意固定 $B$ 次后，相应内积为 $O_{W,B}(T^{-B\eta})$。长短多项式的系数绝对和之积至多 $O(T^{5/2}\log^2(2T))$，取 $B>4/\eta$ 即可。截断误差乘短多项式的绝对和也为 $o(1)$，取 $\epsilon<1/16$。故左侧只余对角和加 $o(1)$，得到 (2)。再让 $\rho\downarrow0$ 得 (1) 下式。

## 3. 由短对数区间控制均方

对有限列复数 $b_n$ 和 $T\ge1$，有

$$
\frac1{2T}\int_{-T}^T\left|\sum b_n n^{-it}\right|^2dt
\ll T\int_{\mathbb R}\left|\sum_{v<\log n\le v+1/T}b_n\right|^2dv.
\tag{3}
$$

右侧窗函数的傅里叶变换是 $\sum b_n n^{-it}$ 乘长度 $1/T$ 的区间变换，后者在 $|t|\le T$ 上的模至少为 $c/T$。用 [Parseval 公式](https://dlmf.nist.gov/1.14#i) 即得。

在 (3) 取 $b_n=A_a(n)n^{-\sigma}$，限制在任意有限尾段 $n>R$。由前缀估计和分部求和，非空窗口内的和为 $O_{\chi,\epsilon,\sigma}(\exp((\epsilon-\sigma)v))$。平方时一个因子用这个上界，另一个因子取绝对值逐项积分。每项只出现于长度 $1/T$ 的区间，故整个右侧至多为常数倍的

$$
\sum_{n>R}|A_a(n)| n^{-2\sigma+\epsilon}.
$$

当 $\sigma>1/2$ 时取 $0<\epsilon<2\sigma-1$，右端随 $R$ 趋于零，与 $T$ 无关。有限段逐项作长时间平均只剩对角，尾段用上述界和三角不等式。固定 $T$ 时可用紧集一致收敛通过极限，证明 (1) 上式。

## 4. 缺口模型的严格分界

给定任意非减函数 $g(T)\ge1$、$g(T)\to\infty$。在[指定缺口篇](PRESCRIBED-GAPS.md)中可进一步增大每代的 $Y_j$，让同一套改权对每个固定 $\chi$ 同时满足

$$
\boxed{\begin{aligned}
0\le a<1:\quad
&\lim_{T\to\infty} M_a(1/2,T)=\sum_{n\ge2}|A_a(n)|^2/n<\infty,\\
a=1:\quad &M_1(1/2,T)\to\infty,\qquad M_1(1/2,T)\ll_\chi g(T).
\end{aligned}}
\tag{4}
$$

两种补偿各自都可以。这表明即使商的对数有界于时间均方意义，仍可能有任意指定的有限缺口排列。把对数改成它的导数并要求均方有界，就排除了这些例子。

**估计每代。** 沿用该篇 $C_j,K_j,Y_j,U_j$，简写 $L=\log(2Y_j)$。对 $j$ 不小于 $\chi$ 的模数，先取单个幂次 $k\ge1$。在 (3) 中，$n=p^k$ 对应的系数为

$$
b_{p^k}=k^{a-1}\delta_j(p)\chi(p)^k (\log p)^a p^{-k/2}.
$$

在一个非空窗口内，所有正因子 $(\log p)^a p^{-k/2}$ 彼此比值有绝对界，且函数至多有一个转折点。由[分组篇式 (3)](REFLECTED-PRIME-BLOCKS.md)及分部求和，窗口和的模至多为常数倍的 $C_j k^{a-1}$ 乘窗内任一该因子。另一份因子取绝对值逐项积分，得到该幂次的时间均方至多为

$$
C C_j k^{2a-2} U_j^{1-k}
\sum_p|\delta_j(p)|(\log p)^{2a}/p
\ll C_j U_j^{1-k}\left(K_j L^{-2(1-a)}+L^{-1/2}\right).
\tag{5}
$$

最后一步在 $[Y_j/2,2Y_j]$ 用指定缺口篇式 (5)，其余点用标记例外上界。估计允许再取任意整数截断。先开根号对 $k$ 求和，几何级数有统一界。对较早有限代和 2 处修正直接用绝对收敛。

当 $a<1$ 时，由 $C_j\le\ell_{U_j}$ 和 $L\ge2^{8j}$，(5) 开根后对代号也可求和。对每个固定的 $a<1$，用第 3 节的同一极限论证可得 (4) 首行。各代选择不依赖 $a$。

当 $a=1$ 时，由[最低代价篇](PRIME-BALANCE-PRICE.md)，每代在素数处贡献 $\gg K_j$，(2) 强制时间均方趋于无穷。上界仍先截到 $T^4$，只有 $U_j\le T^4$ 的各代需要计入。预先要求

$$
\left(1+\sum_{i\le j}\sqrt{C_i(K_i+1)}\right)^2\le g(U_j^{1/4}).
$$

这可在各代常数确定后实现。代入 (5)，开根求和后平方即得 (4) 第二行。这里每个 $g$ 可以对应不同的构造，没有把发散速率断言为某个固定的对数幂。
