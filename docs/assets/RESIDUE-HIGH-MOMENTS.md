# 一个目标集合的许可余数能有多集中

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-r)　·　[01　稠密素数集的分拆损失](../INDEX.md#t01)

2026-12-16 · [数学资产库](../MATH-ASSETS.md) · [二阶交叠界](GOLDBACH-OVERLAP-COST.md) · [整数上的应用](DENSE-PRIME-LOSSES.md)

**问题。** 在一个偶数目标下，随机抽出的单位余数可能没有单位补数。先对每个目标按其可用比例归一化，再对目标求平均。这里让矩的阶数缓慢增长，以保留最后的首项常数。全文为有限群上的纸面推导，待独立复核。

## 1. 归一化和高阶矩

取 $W=\prod_{p\le z}p$，$z\ge3$，$U=(\mathbb Z/W\mathbb Z)^\times$。对模 $W$ 的偶数 $n$，令

$$
V_n=\{a\in U:n-a\in U\},\qquad
\theta_n=|V_n|/|U|
=\prod_{\substack{2<p\le z\\p\nmid n}}\frac{p-2}{p-1}.
$$

令 $\nu$ 为偶余数上的概率测度，假设 $\max_n\nu(n)\le1/(dW)$，$0<d\le1/2$。定义

$$
B(a)=\sum_n\nu(n)\frac{\mathbf1_{a\in V_n}}{\theta_n},\qquad
P(y)=\prod_{2<p\le y}\frac{p-1}{p-2}.
$$

于是 $\mathbb E_{a\in U}B(a)=1$，$\mathbb E$ 在 $U$ 上取均匀平均。对充分小的 $d$ 取

$$
R=\log(1/d),\qquad k=\lceil\log R\rceil,\qquad y=R(\log R)^2.
$$

以下上界对 $z$ 和 $\nu$ 一致，尤其不要求 $W$ 相对于 $d^{-1}$ 有上界。

$$
\boxed{\displaystyle
\mathbb E_{a\in U}B(a)^k\le C P(y)^{k-1}.}
\tag{1}
$$

由 [Mertens 乘积公式](https://www.numdam.org/article/JTNB_2009__21_3_523_0.pdf#page=2)，

$$
P(y)=\left(\prod_{2<p\le y}(1-1/p)^{-1}\right)
\left(\prod_{2<p\le y}(1-1/(p-1)^2)\right)^{-1}
\sim \frac{e^\gamma}{2C_2}\log\log(1/d),
\quad C_2=\prod_{p>2}(1-1/(p-1)^2).
\tag{2}
$$

这里 $\log y=\log R+2\log\log R\sim\log R$。少掉 $p=2$ 恰好给出分母中的 2。

## 2. 只对大素数展开碰撞

按 $\nu$ 独立抽 $k$ 个目标 $n_1,\ldots,n_k$，允许重复。固定该组后，(1) 左侧展开中关于 $a$ 的平均分解为局部乘积。对 $p>2$，令 $m_p$ 为这组中非零模 $p$ 的项数，$v_p$ 为其中不同的非零余数个数。局部因子恰为

$$
\left(1-\frac{v_p}{p-1}\right)\left(1-\frac1{p-1}\right)^{-m_p}
\le\left(\frac{p-1}{p-2}\right)^{m_p-v_p}.
\tag{3}
$$

这是 $(1-t)^v\ge1-vt$。在 2 处因子为 1。对于 $p\le y$，只用 $m_p-v_p\le k-1$，这给出 (1) 中的 $P(y)^{k-1}$。若在这里用所有相等的无序对数，次数可能达到 $\binom k2$，不足以保持常数。

对 $p>y$，才改用相等无序对数，允许把零类的碰撞也算进去。记

$$
T(t)=\prod_{\substack{y<p\le z\\p\mid t}}\frac{p-1}{p-2},\quad u=\binom{k}{2}.
$$

当 $t=0$ 时取这一区间的全部素数。剩余乘积不超过 $\prod_{i<j}T(n_i-n_j)$。对这 $u$ 项使用 Hölder，得到其期望至多为 $\mathbb E_{\nu\times\nu} T(n_1-n_2)^u$。不同的差并不独立。

## 3. 换回全体余数只付很小的代价

固定 $a$，对全部模 $W$ 的余数 $n$ 均匀平均。由中国剩余定理，

$$
\mathbb E_{n\bmod W}T(a-n)^y
=\prod_{y<p\le z}
\left(1+\frac{((p-1)/(p-2))^y-1}{p}\right)
\le\exp\left(C y\sum_{n>y}n^{-2}\right)\le C'.
$$

这里 $y$ 充分大，$p>y$ 时分子至多为 $Cy/p$。由 $\nu$ 的最大点质量和 $u\le y$，

$$
\mathbb E_{\nu}T(a-n)^u
\le \big(\mathbb E_{\nu}T(a-n)^y\big)^{u/y}
\le (C'/d)^{u/y}=O(1).
$$

最后一步因 $(R+\log C')u/y=O(1)$。再平均 $a=n_1$ 即得 (1)。这个估计统一处理了两次恰好抽到相同余数的情况。

## 4. 同时挡住许多目标

设 $D\subseteq U$，$\delta=|D|/|U|$。若对 $\nu$ 支撑内每个目标，都有至少 $\tau$ 比例的有序许可对碰到 $D$，那么 $|D\cap V_n|\ge\tau |V_n|/2$，故由 Hölder 与 (1)，

$$
\frac{\tau}{2}\le\mathbb E_{a\in U}\mathbf1_D(a) B(a)
\le C^{1/k}(\delta P(y))^{1-1/k}.
\tag{4}
$$

对固定 $0<\tau\le1$，当 $d\to0$ 时用 (2) 得

$$
\delta\log\log(1/d)\ge(\tau-o(1))e^{-\gamma} C_2 .
$$

例如 $\nu$ 均匀分布在一批不同的偶余数上时，$d$ 可以取这批余数占全部 $W$ 个余数的比例。取单个目标 2，许可集大小为 $\varphi(W)/P(z)$。映射 $a\mapsto 2-a$ 只有一个单位不动点，其余成对。每个二元组只删一个，连同不动点一起删，就能清空该目标。取 $d=1/W$，$\log\log W\sim\log z$，得到 $\tau=1$ 的首项常数。该构造与 [Alsetri–Shao 第 2 节的局部例子](https://arxiv.org/pdf/2405.18576#page=3)有关。如何转到真实素数，见[稠密素数子集篇](DENSE-PRIME-LOSSES.md)。
