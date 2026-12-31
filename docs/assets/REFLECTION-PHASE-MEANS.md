# 实频段上的乘性权矩，怎样去掉高频附加幂

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-r)　·　[07　逐偶数反射和的真实窗口](../INDEX.md#t07)

2026-12-17 · [数学资产库](../MATH-ASSETS.md) · [乘性权筛](REFLECTED-FACTOR-SIEVE.md) · [相位的逐点估计](MOBIUS-PHASE-ENVELOPE.md) · [任意分段](REFLECTION-BLOCK-ENERGY.md)

## 1. 对整段频率有效的界

对 $M$ 充分大、$L=\log M$，定义

$$
h(x)=2|\sin(x/2)|,\quad \nu=4/\pi,\qquad
 E(\tau)=\exp\left(\sum_{p\le M}\frac{h(\tau\log p)}p\right).
$$

下标 $p$ 取素数。对每个固定实数 $b>0$ 和**任意** $V\ge1$，有

$$
\boxed{\displaystyle
 \frac1V\int_V^{2V} E(\tau)^b\,d\tau\ll_b L^{b\nu}.} \tag{1}
$$

对 $N\ge L$，将 $\tau$ 取成 $2\pi k/L$，在 $N\le k<2N$ 的整数上平均，仍有相同上界。该式对局部因子的指数和成立。迁移到含有截断条件 $d>D$ 的反射表，还需处理小约数项，见第 4 节。以下为纸面推导，待独立复核。

## 2. 每个非零余弦系数都为负

对 $h$ 直接积分得绝对收敛的展开

$$
h(x)=\nu-\sum_{j\ge1}\beta_j\cos(jx),\qquad
 \beta_j=\frac{8}{\pi(4j^2-1)},\qquad \sum_{j\ge1}\beta_j=\nu .
$$

取 $\lambda=1+1/L$。在 $\sum_{p\le M}\cos(y\log p)/p$ 中换用所有素数上的 $p^{-\lambda}$，误差对 $y$ 一致为 $O(1)$。确实，前段损失至多 $L^{-1}\sum_{p\le M}(\log p)/p\ll1$。尾部在 $M^j<p\le M^{j+1}$ 逐段用 $p^{-1/L}\le e^{-j}$ 和素数倒数和估计即可。补上欧拉乘积对数中的高次幂也只付常数。因此

$$
\log E(\tau)=\nu\log L+
       \sum_{j\ge1}\beta_j\log|\zeta(\lambda+ij\tau)^{-1}|+O(1).
$$

所有误差可绝对求和，所用素数倒数和见[乘性权筛第 4 节](REFLECTED-FACTOR-SIEVE.md)。由加权算术与几何平均不等式，

$$
E(\tau)^b\ll_b L^{b\nu}
       \sum_{j\ge1}\frac{\beta_j}{\nu}
            |\zeta(\lambda+ij\tau)^{-1}|^{b\nu}. \tag{2}
$$

每一项变元换成 $y=j\tau$ 后，只需要同一条均值界对 $[jV,2jV]$ 一致有效。无需同时估计不同倍频间的相关性。

## 3. 倒数 ζ 函数的矩，一条直接证明

对每个固定正整数 $r$，$1<\lambda\le2$ 和 $T\ge1$，有

$$
\frac1T\int_T^{2T}|\zeta(\lambda+iy)^{-1}|^{2r}\,dy\ll_r 1 . \tag{3}
$$

取 $Y=\exp(T^{1/(r^2+1)})$。用[相位篇第 3 节](MOBIUS-PHASE-ENVELOPE.md)的输入
$U_*(x)=\sum_{m\le x}\mu(m)/m\ll_A(1+\log x)^{-A}$
和部分求和，得到

$$
\zeta(\lambda+iy)^{-1}
   =\sum_{m\le Y}\frac{\mu(m)}{m^{\lambda+iy}}
       +O_A((1+T)(\log Y)^{1-A}) .
$$

因为 $|x^{1-\lambda-iy}|\le1$，取 $A>r^2+2$，误差一致有界。将有限和取 $r$ 次幂，写成 $\sum_{n\le X}c_n n^{-iy}$，其中 $X=Y^r$，$|c_n|\le d_r(n)/n$，$d_r$ 为有序 $r$ 因子分解数。

其平方模的积分中对角至多 $T\sum d_{r^2}(n)/n^2\ll_r T$。这里用了 $d_r(n)^2\le d_{r^2}(n)$，在每个素数处把两个指数分配分别作为行和、列和，总量相同就至少有一张非负整数矩阵实现。不同的两组边际不能共用同一张矩阵。

对 $n<m$，积分核至多 $2/\log(m/n)$。$m>2n$ 时总费用 $\ll_r (1+\log X)^{2r}$。在 $n<m\le2n$ 时用 $\log(m/n)\ge(m-n)/m$ 及 $2uv\le u^2+v^2$，总费用为

$$
\ll \sum_{n<m\le\min(2n,X)}
        \frac{d_r(n)^2+d_r(m)^2}{n(m-n)}
 \ll (1+\log X)\sum_{n\le X}\frac{d_{r^2}(n)}n
 \ll_r(1+\log X)^{r^2+1}.
$$

最后一式将每个因子分别求调和和。两项都为 $O_r(T)$，从而得到 (3)。取 $2r\ge b\nu$，用幂平均不等式及 (2) 即证 (1)。

**离散化。** 由 $h$ 的 Lipschitz 常数为 1，$\log E$ 的 Lipschitz 常数至多 $\sum_{p\le M}(\log p)/p\ll L$。每个采样点的 $E^b$ 与右侧长 $1/L$ 的区间上各值相差至多常数倍。这些区间互不相交，整体落入从 $2\pi N/L$ 开始的两个相邻倍频段内。对两段分别套用 (1) 即可。

## 4. 用于真实反射表

沿用[相位篇](MOBIUS-PHASE-ENVELOPE.md)的符号和假设。记

$$
P(t)=\sup_{|w|\le1}|\mathcal B_S(w,it;D)|+|Z_S(it)|.
$$

对 $1\le N\le L^3$，有

$$
\boxed{\displaystyle
 \frac1N\sum_{N\le k<2N}P(2\pi k)^b
 \ll_{b,B,\eta,S} (1+\min(N,L))^{b\nu}.} \tag{4}
$$

负频由共轭给出。把离散均值改成 $N^{-1}\int_N^{2N}P(t)^b\,dt$ 同样成立。

$N<L$ 时直接用相位篇式 (1)。$N\ge L$ 时，补全约数后的部分由该篇第 2 节、[乘性权筛式 (1)](REFLECTED-FACTOR-SIEVE.md)给出 $O(E(t/L))$，附加的 $\log p/L$ 只改变常数。对小约数部分，该篇第 4 节给出
$O(1+L(1+|t|/L)^{1/8})=O(L^{5/4})$，
因为 $|t|\le4\pi L^3$。这里 $5/4<4/\pi$。对 $w$ 求一次导可用同一个单位圆上界。合并后用 (1) 及离散式即得 (4)。

式 (4) 在高频段消去了逐点界中的额外幂。它控制整段矩，不能删去逐点上界中的同一因子。选 $L^3$ 是为覆盖[任意分段估计](REFLECTION-BLOCK-ENERGY.md)所需频率，(1) 本身无此上限。
