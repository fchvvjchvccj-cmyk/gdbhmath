# 指数平滑后，用完整分拆的均方替换任意一侧的素数权

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-a)　·　[01　稠密素数集的分拆损失](../INDEX.md#t01)

2026-12-16 · [数学资产库](../MATH-ASSETS.md) · [三角和的 Abel 变换](TRIANGLE-ABEL.md) · [配对误差](FOURIER-PAIR-TRANSFER.md) · [稠密素数子集的分拆损失](DENSE-PRIME-LOSSES.md)

**用途。** 一侧可以是看过所有目标后挑出的任意素数子集，另一侧用有限个小素数的禁类近似。若直接把两列截在 $X$，对和值 $n>X$ 就要处理不完整的分拆。这里给两列各乘 $e^{-m/X}$，乘积只依赖和值 $n$。以下为纸面推导，待独立复核。

## 1. 统一估计

定义 $f(n)=(\log n)\mathbf1_{n\in\mathbb P}$，$W=\prod_{p\le z}p$，$z\ge3$，$\rho_W(n)=W\mathbf1_{(n,W)=1}/\varphi(W)$。作加法卷积时只取正整数，非正处补零。记 $F(n)=n/\varphi(n)$。有绝对常数使

$$
\boxed{\displaystyle
\limsup_{X\to\infty} X^{-3/2}
\sup_{|b|\le f}\left(\sum_{1\le n\le X}
 |(b*(f-\rho_W))(n)|^2\right)^{1/2}
\ll z^{-1/4}.}
\tag{1}
$$

$b$ 可为复数，可依赖 $X,z$。若平均范围是 $K\ge\eta X$ 个任意选出的目标，总和除以 $KX$ 后，绝对误差上界的上极限为 $O(\eta^{-1/2}z^{-1/4})$。先固定 $z,\eta$ 再让 $X\to\infty$。没有给出 $z$ 随 $X$ 增长时的一致误差。

## 2. 完整分拆的均方输入

定义周期平均和完全奇异级数

$$
S_W(n)=\frac1W\sum_{a\bmod W}\rho_W(a)\rho_W(n-a)
=\prod_{p\le z}\left(1+\frac{p\mathbf1_{p\mid n}-1}{(p-1)^2}\right),\qquad
S(n)=\lim_{z\to\infty}S_W(n).
$$

在周期平均中使用全体整数上的周期值。乘积由逐素数数出允许的类得到。奇数两者皆为零。偶数有 $S_W(n),S(n)\ll F(n)$，且各自至少为 $2C_2$，其中 $C_2=\prod_{p>2}(1-(p-1)^{-2})>0$。更精确地，$S(n)\asymp F(n)$，而 $S_W(n)$ 只用到整除 $W$ 的素数。

写 $G=f*f$。有

$$
\sum_{n\le B}|G(n)-n S(n)|^2=o(B^3),\qquad
\sum_{n\le B}|S(n)-S_W(n)|^2\ll B/z .
\tag{2}
$$

第一式由 [Matomäki–Radziwiłł–Tao 定理 1.3(iv)](https://arxiv.org/pdf/1707.01315v3#page=8) 在各二倍区间选长度为起点平方根量级的短段覆盖得到，详见[间距篇第 3 节](GOLDBACH-SPACING.md)。去掉高次素数幂的误差为 $O(\sqrt n\log^3(2n))$。在每个足够大的二倍区间，除相对大小 $o(1)$ 的例外集外有一致的 $o(n)$ 误差。所有点由[有限筛](SIEVE-OVERLAP.md)给出 $G(n)\ll nF(n)$，而 $\sum_{n\le B}F(n)^4\ll B$，故例外集对均方的贡献由柯西控制。对二倍区间求和得到所述结果。

对第二式，逐项比较大素数因子得

$$
|S(n)-S_W(n)|\ll F(n)\min\left(1,z^{-1}+\sum_{p\mid n,\ p>z}1/p\right).
$$

可先比较两个乘积的对数，再用原乘积的上界。平方时只保留一份最小值。用 $F(pm)\le 2F(m)$ 和 $\sum_{m\le B/p}F(m)^2\ll B/p$，得到 $O(B/z+B\sum_{p>z}p^{-2})$，即第二式。另有对所有偶数一致的单侧式 $S(n)\ge(1-O(1/z))S_W(n)$，因为被略去的因子最小为 $1-1/(p-1)^2$。

## 3. 两次卷积中的同一主项

固定 $W$。由[固定模数的算术级数素数定理](https://www.math.tau.ac.il/~rudnick/courses/sieves2015/fixed%20progressions.pdf#page=2)及分部求和，按模 $W$ 余数类分组有

$$
(f*\rho_W)(n)=n S_W(n)+o_W(n),\qquad
(\rho_W*\rho_W)(n)=n S_W(n)+O_W(1).
$$

第一式中非单位类的素数只能整除 $W$。第二式数完整周期即可。于是对 $r=f-\rho_W$，

$$
\limsup_{B\to\infty}B^{-3}\sum_{n\le B}|(r*r)(n)|^2\ll z^{-1}.
\tag{3}
$$

所有固定模数误差都先在 $B\to\infty$ 时消失。

## 4. 从自卷积到任意一侧

记 $v_X(n)=v(n)\exp(-n/X)$，$\widehat v_X(\alpha)=\sum_{n\ge1}v_X(n)\exp(2\pi i n\alpha)$。由 $(v_X*v_X)(n)=e^{-n/X}(v*v)(n)$ 与 Parseval，

$$
\|\widehat v_X\|_4^4=\sum_{n\ge1}e^{-2n/X}|(v*v)(n)|^2.
$$

对 $r$ 用 (3)，得 $\limsup_{X\to\infty}X^{-3}\|\widehat r_X\|_4^4\ll1/z$。确实，给定固定 $z$，从某处起 (3) 给出所有 $B$ 的 $CB^3/z$ 累计上界。在 $n\le X$ 和 $2^jX<n\le2^{j+1}X$ 分别用该界，余段由 $\sum_j 2^{3(j+1)}e^{-2\cdot2^j}<\infty$ 控制。对 $|b|\le f$ 用 $|b*b|\le G$ 及 $\sum_{n\le B}G(n)^2\ll B^3$，同样得到 $\|\widehat b_X\|_4^4\ll X^3$，常数统一。

最后

$$
\sum_{n\le X}|(b*r)(n)|^2
\le e^2\|\widehat b_X\widehat r_X\|_2^2
\le e^2\|\widehat b_X\|_4^2\|\widehat r_X\|_4^2 .
$$

开根即为 (1)。与[有限傅里叶展开的配对转移](FOURIER-PAIR-TRANSFER.md)相比，此处不用给 $b/f$ 指定一张小的频率表。相应代价是按全部目标取均方，并采用固定 $W$ 的极限。
