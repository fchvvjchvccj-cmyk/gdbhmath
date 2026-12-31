# 从几乎每个起点看中心三角和的正负涨落、极差与高点数

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-t)　·　[04　中心三角和的局部分布与极值](../INDEX.md#t04)

2026-12-16 · [数学资产库](../MATH-ASSETS.md) · [统一局部近似](TRIANGLE-LOCAL-MODEL.md) · [偏差尾部](RESIDUE-TAILS.md) · [Dickman 形状](DICKMAN-SAWTOOTH.md) · [绝对正负长段](TRIANGLE-LONG-RUNS.md)

**核心区别。** 此处以各自的 $T(n)$ 为共同参照，观察后面一段内的最高、最低和超过阈值的点数。因此可以在几乎每个起点上同时看见两个方向。要说 $T$ 本身一正一负，仍需[长段篇](TRIANGLE-LONG-RUNS.md)中的整体平均。本文为纸面推导，起算点非有效，未作 Lean 核验，未判断文献优先权。

**后续推导（2026-12-16）。** [多个目标同时偏大](COINCIDENT-GOLDBACH-PEAKS.md)固定若干相对间距，再移动整组目标。主常数同时取决于位置数量和各素数能命中的最大位置数。[累计变化的下端点](TRIANGLE-LOWER-EDGE.md)计算连续几步偏小时的另一类概率。

## 1. 结果

沿用[局部近似篇](TRIANGLE-LOCAL-MODEL.md)，$T(N)=\sum_{a,b\ge1,\ a+b\le N}(\Lambda(a)-1)(\Lambda(b)-1)$。取其中 $\theta=1/2$ 的 $y$、$Q=P(y)$ 和 $R$。任取长至少 $X/R$ 的区间 $J\subseteq(X/2,X]$，在 $J$ 的全体整数中等概率选起点 $n$。设 $A>0$ 固定，$h_0=h_0(X)\to\infty$，考虑全部整数

$$
h_0\le h\le(\log X)^A,\qquad
U_n(j)=\frac{T(n+j)-T(n)}n,\qquad \ell_h=\log\log h.
$$

以下极限都指对起点依概率收敛，并且对上述 $h$ 一致。即任给固定误差容限，存在比例趋于 1 的一批起点，对每个这样的起点全部窗长同时满足该容限。固定下文参数后，可把有限个结论取在同一批起点上。

**极值与极差。** 两个符号 $\sigma=\pm1$ 同时满足

$$
\boxed{\begin{aligned}
\max_{0\le j\le h}\sigma U_n(j)
   &=\left(\frac{e^\gamma}{2}+o(1)\right)\ell_h,\\
\frac{\max_{0\le j\le h}T(n+j)-\min_{0\le j\le h}T(n+j)}{n}
   &=(e^\gamma+o(1))\ell_h .
\end{aligned}}
\tag{1}
$$

**计数。** 给定 $0<b<e^\gamma/2$，记 $N_\sigma(n,h;b)=\#\{0\le j\le h:\sigma U_n(j)>b\ell_h\}$。则

$$
\boxed{\quad
\frac{N_\sigma(n,h;b)}{h+1}
=\exp\left(-(\log h)^{\,2b e^{-\gamma}+o(1)}\right).
\quad}
\tag{2}
$$

这里的精度是在两次取对数后确定常数。特别地，这些点都占很小的比例，却各有 $h^{1-o(1)}$ 个。

**相邻的正负两段。** 对每个固定 $B>0$，在 $[n,n+h]$ 内可找到至少 $h^{1-o(1)}$ 个中心 $m$，其左右两段都在窗口内，且在 $0\le k\le\lfloor(\log h)^B\rfloor$ 上一致有

$$
\begin{aligned}
U_n(m+k-n)/\ell_h &= \tfrac12 D_*(v_h(k))+o(1),\\
U_n(m-1-k-n)/\ell_h &= -\tfrac12 D_*(v_h(k))+o(1),\\
v_h(k)&=\log\max(1,k)/\ell_h,\qquad
D_*(v)=\int_v^\infty\rho(t)\,dt .
\end{aligned}
\tag{3}
$$

可取不同中心的两段互不重叠。因为 $D_*(B)>0$，在同一中心的左边整段都低于起点值，右边整段都高于起点值。中心处的两相邻点相差 $(e^\gamma+o(1))n\ell_h$，已经达到 (1) 中整个窗口极差的主项。

## 2. 先在一个完整周期内计数

先取 $r$ 在模 $Q$ 下均匀。考虑 $b_Q(r+j)$，暂不减去 $b_Q(r)$。对 $3\le z\le y$，设 $q=P(z)$。由[余数鞅篇式 (4)](RESIDUE-TAILS.md)，即使给定任意 $r\bmod q$，在每个固定位移 $j$ 仍有

$$
\mathbb P\left(|b_Q(r+j)-b_q(r+j)|>t\mid r\bmod q\right)
\le 2\exp\left(-c t^2 z/\log^2 z\right).
\tag{4}
$$

小模数的最大绝对值为 $(e^\gamma/2)\log z+O(1)$。下面先只看 $h=2^i$。所有用到的 $z$ 都至多为 $\log h$ 的固定次幂，故 $h\le 2(\log X)^A$ 时最终均有 $z\le y$。

**上界。** 取 $z=(\log h)^{1+\varepsilon}$，$\varepsilon>0$ 固定。在 (4) 中取 $t=1$ 并对 $0\le j\le h$ 取并集，失败概率至多

$$
2(h+1)\exp\left(-c z/\log^2 z\right).
$$

此界在 $h=2^i$ 上可求和。故对所有足够大的这些窗长，同时以高概率有 $\max_{0\le j\le h}|b_Q(r+j)|\le(e^\gamma/2)(1+\varepsilon)\ell_h+O(1)$。

## 3. 大量中心和两侧形状

现在取 $z=\log h/\log\log h$，因 $\log q\sim z$，有 $q=h^{o(1)}$，且 $q$ 大于 $\log h$ 的任意固定次幂。令 $K_h=\lceil(\log(2h))^B\rceil$。在 $K_h+1\le j\le h-K_h$ 中，满足 $r+j\equiv0\bmod q$ 的中心个数对每个 $r\bmod q$ 都为 $(1+o(1))h/q$。它们间距为 $q$。

先给定 $r\bmod q$，于是这些位置都已固定。对任一中心，要求 (4) 在它左右各 $K_h+1$ 步内误差不超过 1。其失败概率至多

$$
C(K_h+1)\exp(-c z/\log^2 z).
$$

这也是坏中心比例的条件期望上界。由 Markov 不等式，超过一半中心失败的概率至多是此界的两倍，仍在二次幂窗长上可求和。这里没有使用相邻中心的独立性。

对每个保留中心，$b_q(r+j+k)=b_q(k)$，$b_q(r+j-1-k)=-b_q(k)$。因为 $\log z\sim\ell_h$、$K_h\le z^{B+1}$，由[形状公式 (1)](DICKMAN-SAWTOOTH.md)，两侧除以 $\ell_h$ 后即为 (3) 中的两个主项，误差一致为 $o(1)$。$D_*(0)=e^\gamma$，故也得到两种极值的下界。

## 4. 每个高度有多少个点

固定 $b$，记 $\alpha=2b e^{-\gamma}\in(0,1)$，取 $0<\varepsilon<\min(\alpha,1-\alpha)/3$。仍先看 $\sigma b_Q(r+j)>b\ell_h$ 的点。

**上界。** 取 $z=(\log h)^{\alpha-\varepsilon}$。模 $q$ 的峰值比阈值至少低 $c_\varepsilon\ell_h$。式 (4) 得到每个 $j$ 越过阈值的概率 $\le2\exp(-c'_\varepsilon z)$。这是高点比例的期望上界。由 Markov 不等式，除了可在二次幂窗长上求和的失败概率外，实际比例至多 $\exp(-c'_\varepsilon z/2)$。

**下界。** 改取 $z=(\log h)^{\alpha+\varepsilon}$，模 $q$ 的两个极值在相应方向都比阈值高出 $c_\varepsilon\ell_h$。在 $[0,h]$ 中取 $r+j\equiv0\bmod q$ 和 $r+j\equiv-1\bmod q$ 的位置，每类各有 $(1+o(1))h/q$ 个。与第 3 节相同，先固定 $r\bmod q$，再用 (4) 控制失败比例。除了可求和的失败概率外，各自至少一半位置仍达到阈值。因 $\log q\sim z$，比例至少为 $\exp(-2z)$。让 $\varepsilon$ 任意小，就得到 (2) 的精度。

## 5. 统一窗长，转回真实三角和

1. 在 $\lfloor\log_2 h_0\rfloor\le i\le\lceil\log_2((\log X)^A)\rceil$ 内，把每一节的失败概率相加。上限任意增大时，所得尾和仍趋于零。对 $2^i\le h<2^{i+1}$，极值上下界分别用大、小两个窗口。(3) 用小窗口里的中心，$K_{2^i}$ 已留足长度，且 $\ell_h/\ell_{2^i}\to1$。对计数，先用略高阈值在小窗口做下界，略低阈值在大窗口做上界。窗长相差的固定倍数不影响双对数结论。
2. 任何只依赖 $r\bmod Q$ 的事件，换成在 $J$ 内取 $r=n$，概率误差至多 $O(Q/|J|)=o(1)$。此处对全部窗长合成的事件换一次即可。由[余数鞅篇式 (2)](RESIDUE-TAILS.md)，$b_Q(n)$ 的二阶矩一致有界，故 $|b_Q(n)|/\ell_{h_0}$ 依概率趋于零。
3. [局部近似篇式 (1)](TRIANGLE-LOCAL-MODEL.md)在全体起点上保证 $\max_{0\le j\le(\log X)^A}|U_n(j)-b_Q(n+j)+b_Q(n)|=o(1)$ 依概率成立。对 (1)、(3) 可直接替换，对 (2) 用 $b\pm\delta$ 夹逼后再让 $\delta\downarrow0$。证毕。

**不能外推的地方。** 这里的随机选择只涉及起点，没有假设素数为随机变量。结论也没有给任意预先指定的起点作保证。尤其把 $T(n)$ 加回去以后，两个相对极值对应的原值可能同号。
