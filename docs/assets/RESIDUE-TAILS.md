# 余数类偏差的精确均方与双指数尾部

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-r)　·　[03　中心三角和的短区间振荡](../INDEX.md#t03)

2026-12-15 · [数学资产库](../MATH-ASSETS.md) · [周期偏差公式](RESIDUE-SAWTOOTH.md) · [项目中的分层鞅方法](WINDOW-MARTINGALE.md) · [三角和振荡](TRIANGLE-OSCILLATION.md)

**问题。** 把一段三角和按余数类分开，最大的偏差能随模数增大。多少个余数类能达到一个给定的高值？这里的概率只指在模 $q$ 的全部余数中等概率抽一类。素数序列本身完全确定。

**结果。** 周期主项的均方有统一上界。对[选模公式](RESIDUE-SAWTOOTH.md)给出的真实算术级数，偏差超过 $t$ 的类所占比例，在第 4 节的范围内为

$$
\boxed{\exp\!\left\{-\exp\big((2e^{-\gamma}+o(1))t\big)\right\}.}
$$

正负两侧分别成立。常数出现在两次取对数以后的尺度上。本文为纸面推导，未作 Lean 核验，未判断文献优先权。

**后续推导（2026-12-16）。** [密度篇](SAWTOOTH-DENSITY.md)分析随机余数偏差的极限分布，[平移均方篇](TRIANGLE-SHIFT-VARIANCE.md)把下文式 (2) 推到两个不同端点。通过[有限段锯齿估计](SAWTOOTH-BLOCKS.md)，还可以在真实三角和中分别研究[相对起点的高点数](TRIANGLE-TYPICAL-EXTREMES.md)和[相对本窗平均值的经验分布](TRIANGLE-LOCAL-LAW.md)。

## 1. 以余数为随机变量

令 $q$ 为平方自由数，$r$ 均匀分布于模 $q$ 的全部余数。对 $d\mid q$ 写 $[r]_d\in\{0,\ldots,d-1\}$ 和

$$
\xi_d(r)=\frac{d-1}2-[r]_d,\qquad
b_q(r)=\sum_{d\mid q}\lambda_{q,d}\xi_d(r).
$$

为方便切换模数，把[周期偏差篇式 (4)](RESIDUE-SAWTOOTH.md)的系数写成一个辅助随机约数 $D$ 的分布。对每个 $p\mid q$，独立地以概率 $a_p=1/(p-1)^2$ 选入 $p$，令 $D$ 为选中素数的乘积，$\lambda_{q,d}=\mathbb P(D=d)$。于是 $b_q(r)=\mathbb E_D\xi_D(r)$。抽取 $D$ 与抽取 $r$ 相互独立。允许空乘积，约定 $b_1=0$。

**条件平均公式。** 若 $m\mid q$，则

$$
\mathbb E_r\big(b_q(r)\mid r\bmod m\big)=b_m(r).
\tag{1}
$$

对固定 $d$，给定 $r\bmod m$ 只会确定 $[r]_d$ 在模 $g=(d,m)$ 下的值，其他可能值 $[r]_g+kg$（$0\le k<d/g$）等可能。故条件均值为 $\xi_g(r)$。对 $D$ 平均，$(D,m)$ 的分布正好是模 $m$ 下的辅助约数分布，即得 (1)。逐个揭示素数处的余数，$b_m$ 就构成一个鞅。

## 2. 不丢弃约数碰撞的二阶矩

给定 $d,e\mid q$，令 $g=(d,e)$。条件于 $r\bmod g$ 时，$r\bmod d$ 与 $r\bmod e$ 的未确定部分独立，由中国剩余定理可见。因此

$$
\mathbb E_r(\xi_d(r)\xi_e(r))
=\mathbb E_r\xi_g(r)^2=\frac{g^2-1}{12}.
$$

令 $D,E$ 独立同分布。每个 $p\mid q$ 以概率 $a_p^2$ 同时进入两者。于是

$$
\boxed{\frac1q\sum_{r\bmod q}b_q(r)^2
=\frac1{12}\left(\prod_{p\mid q}
 \left(1+\frac{p^2-1}{(p-1)^4}\right)-1\right).}
\tag{2}
$$

乘积中的增量为 $O(p^{-2})$，故右端一致有界。例如 $q=6$ 时得到 $5/12$，与[周期偏差篇](RESIDUE-SAWTOOTH.md)列出的六个值相符。最大值 $(q/\varphi(q)-1)/2$ 并不能代表均方意义下的通常大小。

## 3. 未揭示的大素数能改变多少

设 $p\nmid m$ 且 $mp\mid q$。从 $m$ 增加到 $mp$ 时，

$$
b_{mp}(r)-b_m(r)=a_p\sum_{d\mid m}\lambda_{m,d}
\big(\xi_{pd}(r)-\xi_d(r)\big).
$$

因为 $[r]_{pd}=[r]_d+kd$，$0\le k<p$，括号绝对值至多 $d(p-1)/2$。由 $\mathbb E D=\prod_{s\mid m,\ s\in\mathbb P}(1+(s-1)a_s)=m/\varphi(m)$（此处 $D$ 对模 $m$ 抽取，$\mathbb P$ 在乘积下标中表示素数集），得到

$$
|b_{mp}-b_m|\le\frac{m/\varphi(m)}{2(p-1)} .
\tag{3}
$$

按素数从小到大揭示。由 [Mertens 乘积公式，Granville 第 2.13 节](https://dms.umontreal.ca/~andrew/Courses/Chapter2.pdf#page=16)，此时 $m/\varphi(m)\ll\log(2p)$。固定 $y\ge3$，记 $m_y=\prod_{p\mid q,\ p\le y}p$。在已经给定 $r\bmod m_y$ 后，剩余各次增量的绝对值上界的平方和至多

$$
C\sum_{n>y}\frac{\log^2(2n)}{n^2}
\ll\frac{\log^2 y}{y}.
$$

故对任意起始余数和 $s>0$ 有

$$
\boxed{\mathbb P_r\big(|b_q-b_{m_y}|\ge s\mid r\bmod m_y\big)
\le 2\exp\left(-c\,\frac{s^2 y}{\log^2 y}\right).}
\tag{4}
$$

**指数估计的证明。** 若一步增量 $U$ 的条件均值为零且 $|U|\le B$，将 $e^{\lambda U}$ 用区间两端的连线控制。条件平均至多 $\cosh(\lambda B)\le e^{\lambda^2 B^2/2}$。逐次取条件平均，再对总增量用指数形式的 Markov 不等式，选 $\lambda=s/\sum B^2$，得到单侧上界。换负号后相加即得 (4)。若没有剩余增量，直接取概率零。

## 4. 上下两侧的常数相同

使用[周期偏差篇第 4 节](RESIDUE-SAWTOOTH.md)的 $q(X)$。它含有 $y_0=\kappa\sqrt{\log X}/2$ 以内的全部素数，至多缺一个随 $X$ 趋向无穷的素数。固定 $0<\delta<e^\gamma/4$，设

$$
t=t(X)\to\infty,\qquad t\le(e^\gamma/4-\delta)\log\log X .
$$

记 $\nu_q(t)=q^{-1}\#\{r\bmod q:b_q(r)>t\}$。则

$$
\boxed{\frac{\log\log(1/\nu_q(t))}{t}\ \longrightarrow\ 2e^{-\gamma}.}
\tag{5}
$$

**上界。** 记 $a=2e^{-\gamma}$，取任意充分小的固定 $\varepsilon>0$，置 $y=\exp((a-\varepsilon)t)$。对任意平方自由模数，均有

$$
\max_r b_{m_y}(r)\le\frac12\left(\prod_{p\le y}(1-1/p)^{-1}-1\right)
\le (1-c_\varepsilon)t
$$

当 $t$ 足够大时成立，这是 (4) 之前引用的 Mertens 公式。若 $b_q>t$，剩余增量至少为 $c_\varepsilon t$。由 (4) 得 $\nu_q(t)\le 2\exp(-c'_\varepsilon y)$。这给出 (5) 左侧的下极限至少为 $a-\varepsilon$。

**下界。** 改取 $y=\exp((a+\varepsilon)t)$，将 $\varepsilon$ 选到 $(a+\varepsilon)(e^\gamma/4-\delta)<1/2$。于是 $y\le y_0$ 最终成立。即使少了一个素数，仍有

$$
b_{m_y}(0)=\frac12(m_y/\varphi(m_y)-1)
=(e^\gamma/2+o(1))\log y\ge(1+c_\varepsilon)t.
$$

事件 $r\equiv0\pmod{m_y}$ 的概率为 $1/m_y$。在该事件内用 (4) 可知至少一半仍有 $b_q>t$。由 $\log m_y\le\sum_{p\le y}\log p\ll y$，得 $\nu_q(t)\ge 1/(2m_y)\ge\exp(-C y)$。这给出上极限至多为 $a+\varepsilon$。让 $\varepsilon$ 趋向零即可。因 $b_q(-1-r)=-b_q(r)$，负尾完全相同。

## 5. 转回真实三角和的余数类平均

在[周期偏差篇式 (6)](RESIDUE-SAWTOOTH.md)允许的任意 $H$ 上，写 $I=(X-H,X]\cap\mathbb Z$、$W=H(X-H/2)$，取 $z=\Lambda-1$ 及 $T(n)=\sum_{a,b\ge1,\ a+b\le n}z(a)z(b)$。令

$$
D_r=\frac qW\sum_{\substack{n\in I\\n\equiv r\pmod q}}T(n)
-\frac1W\sum_{n\in I}T(n).
$$

则 $\max_r|D_r-b_q(r)|=o(1)$。由 (2) 和柯西不等式，$q^{-1}\sum D_r^2$ 等于 (2) 右侧加 $o(1)$。将 (5) 中的 $\nu_q(t)$ 换成 $q^{-1}\#\{r:\pm D_r>t\}$ 也仍然成立。确实，只需在 $t\pm o(1)$ 间夹逼，必要时把固定余量 $\delta$ 减半。

例如固定 $0<b<e^\gamma/4$，取 $t=b\log\log X$。超过阈值的正向类和负向类，**各自**所占比例为

$$
\exp\!\left(-(\log X)^{\,2b e^{-\gamma}+o(1)}\right).
$$

因为 $2b e^{-\gamma}<1/2$ 且 $\log q\asymp\sqrt{\log X}$，每侧都有 $q^{1-o(1)}$ 个类，但各自所占比例趋于零。若全体平均也很小，可以把这些类转成[三角和正负大值](TRIANGLE-OSCILLATION.md)。若没有控制全体平均，(5) 只描述相对于它的偏离。即便如此，偏差的均方和尾部公式都不需要 RH。
