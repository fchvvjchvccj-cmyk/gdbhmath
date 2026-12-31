# 相隔固定距离的几个偶数，素数分拆数能同时多到什么程度

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-c)　·　[17　增量过程与联合分布](../INDEX.md#t17)

2026-12-16 · [数学资产库](../MATH-ASSETS.md) · [增量和真实分拆](GOLDBACH-INCREMENT-PROCESS.md) · [单点极差](TRIANGLE-TYPICAL-EXTREMES.md) · [命中表耦合](PRIME-HIT-COUPLING.md)

**问题。** 允许在一个短窗口中移动一组固定的目标。能不能让每个目标的素数分拆数都很大？一个足够大的素数至多整除其中一个目标，因而各位置要分配同一批大素数。小素数能同时命中几个位置决定最后的主常数。本文给出纸面推导，真实素数结论起算点非有效，未作 Lean 核验，未判断文献优先权。

## 1. 常数与真实素数结论

设 $I=\{i_1,\ldots,i_d\}$ 为互异的固定整数，先要求同奇偶。平移使 $\min I=0$，于是各 $i_a$ 均为偶数。记 $C_2=\prod_{p>2}(1-1/(p-1)^2)$，定义

$$
\nu_p=\max_{b\bmod p}\#\{i\in I:i\equiv b\pmod p\},\qquad
K_I=e^\gamma(2C_2)^{d-1}
\prod_{p>2}\left(1+\frac1{p-2}\right)^{\nu_p-1}.
\tag{1}
$$

只有整除某个非零位置差的素数才可能有 $\nu_p>1$，故乘积实际有限。令

$$
F(m)=\frac{\#\{(p,p')\in\mathbb P^2:p+p'=m\}}
{\int_2^{m-2}dt/(\log t\,\log(m-t))}.
$$

固定权 $c_i>0$，取[增量过程篇](GOLDBACH-INCREMENT-PROCESS.md)的 $J$，在 $J$ 中均匀取整数 $n$。令 $h=h(X)\to\infty$，$h\le(\log X)^A$，$A>0$ 固定。定义

$$
M(n,h;I)=\max_{0\le j\le h-\max I}\ \min_{i\in I}\frac{F(n+j+i)}{c_i}.
$$

则依概率有

$$
\boxed{\qquad
M(n,h;I)=
\left(\frac{K_I}{\prod_{i\in I} c_i}\log\log h\right)^{1/d}(1+o(1)).
\qquad}
\tag{2}
$$

因此几乎所有起点的窗口内可以找到一个共同的 $j$，让全部指定位置都达到右端的相应比例。相反，整体再提高一个固定正比例时，几乎所有这样的窗口都容纳不下。$F(m)$ 可换成分拆数乘 $\log^2 m/m$，因为两者一致相差一个趋于 1 的比例。若位置混合奇偶，每次都至少含一个奇目标，它只有至多两对表示，无法有上述大值。

**两个位置。** 对 $I=\{0,k\}$、固定正偶数 $k$，$\nu_p=2$ 恰当 $p\mid k$。故

$$
K_{\{0,k\}}=e^\gamma\mathfrak S(k),\qquad
\mathfrak S(k)=2C_2\prod_{\substack{p\mid k\\p>2}}\left(1+\frac1{p-2}\right).
$$

等权时，最大共同高度由单位置的 $e^\gamma\log\log h$ 换成 $\sqrt{e^\gamma\mathfrak S(k)\log\log h}$。例如间距 6 比间距 2 多一个模 3 的共同因子，主项之比为 $\sqrt2$。这里讨论两个哥德巴赫表示数同时偏大，不需要假设差为 $k$ 的素数对有渐近公式。

## 2. 小素数贡献的最大乘积

先在[随机余数模型](GOLDBACH-INCREMENT-PROCESS.md)中研究 $G_i$。记 $f_p=1+1/(p-2)$，$G_i^{[z]}=2C_2\mathbf1_{2\mid r+i}\prod_{2<p\le z,\ p\mid r+i}f_p$。按每个素数分别选择命中最多位置的余数，由中国剩余定理，

$$
\max_r\prod_{i\in I}G_i^{[z]}=(2C_2)^d\prod_{2<p\le z} f_p^{\nu_p}
=(K_I+o(1))\log z.
\tag{3}
$$

最后一步用 $\prod_{2<p\le z} f_p\sim e^\gamma\log z/(2C_2)$。这是将 $\prod_{2<p\le z}(1-1/(p-1)^2)$ 乘进去，再用 [Mertens 乘积公式](https://dms.umontreal.ca/~andrew/Courses/Chapter2.pdf#page=16) 得到。

## 3. 不同阈值同时越过的概率

任取 $t_i>0$ 且 $\min_i t_i\to\infty$，写 $V=\prod_i t_i$。则

$$
\boxed{\qquad
\log\log\frac1{\mathbb P(G_i>t_i\ \forall i\in I)}
=(1+o(1))\,V/K_I .
\qquad}
\tag{4}
$$

**上界。** 对固定 $0<\eta<1$，取 $z=\exp((1-\eta)V/K_I)$。若每个位置都超过阈值，由 (3)，大于 $z$ 的素数在乘积中还须提供至少常数 $b_\eta>0$ 的对数增益。当 $z>\max I$ 时，每个此类素数至多命中一处，命中概率为 $d/p$。令增益总和为 $S$，则

$$
\mathbb E e^{z S}
=\prod_{p>z}\left(1+\frac dp(f_p^z-1)\right)
\le\exp\left(C_d z\sum_{p>z}p^{-2}\right)\ll_d1 .
$$

这里 $f_p^z-1\ll z/p$。故所问概率至多 $O_d(e^{-b_\eta z})$。同样的上界适用于只保留到更高截断点的乘积。

**下界。** 取 $z=\exp((1+\eta)V/K_I)$。先在模 2 和 $p\le\max(3,\max I)$ 上选使乘积最大的类。更大的每个素数都可以分配给任意一个位置，恰好贡献 $\log f_p$ 的对数增益。按固定顺序给前 $d-1$ 个位置分配，刚严格超过各自阈值便转到下一个。每次越过时多用的对数增益至多为该步 $\log f_p$，因每个阈值趋于无穷，所有转折处的素数都趋于无穷。故总超额为 $o(1)$。由 (3) 还有趋于 $\log(1+\eta)$ 的正余量，足以保证分配可以完成且末位也严格超过阈值。对 $d=1$ 直接把全部素数给唯一位置即可。

指定这些余数得到模 $P(z)=\prod_{p\le z}p$ 的一个类，概率至少 $1/P(z)=\exp(-(1+o(1))z)$。再大的素数只会增加增益。两边取两次对数并让 $\eta\downarrow0$，得到 (4)。

## 4. 从模型转到典型窗口

用[增量过程篇式 (2) 及第 4 节](GOLDBACH-INCREMENT-PROCESS.md)，对全部 $0\le j\le h$，有

$$
\max_j|F(n+j)-g_Q(n+j)|=o(1)
$$

依概率成立。这里 $Q=P(y)$、$y=a\sqrt{\log X}$，模 $Q$ 均匀时 $g_Q$ 恰为 $G^{[y]}$ 除以 $\prod_{p>y}(1-1/(p-1)^2)=1+O(1/y)$。$n\bmod Q$ 与均匀分布仅差 $O(Q/|J|)$ 的总变差。以下先在模 $Q$ 下估计，最后用略微放宽的阈值作夹逼。

令 $M_0=(K_I\log\log h/\prod_i c_i)^{1/d}$。取 $t_i=(1+\delta)c_i M_0$，$\delta>0$ 固定。上界证明中选小 $\eta$ 使 $\alpha=(1-\eta)(1+\delta)^d>1$，于是 $z=(\log h)^\alpha\le y$。对所有至多 $h+1$ 个起点取并集，失败概率至多 $O_d((h+1)e^{-b_\eta z})=o(1)$，这里的失败指至少一处同时超过上阈值。

改取 $t_i=(1-\delta)c_iM_0$，$0<\delta<1$，下界证明中选 $\eta$ 使 $\alpha=(1+\eta)(1-\delta)^d<1$。于是 $z=(\log h)^\alpha$，$P(z)=h^{o(1)}$。所构造的类在每段长 $h-\max I$ 的窗口中都有代表，且后续因子只会增大截断乘积。由此得 (2)。

**计数版本。** 固定 $0<b<1$。记 $N_b$ 为窗口内使全部 $F(n+j+i)>b c_i M_0$ 的位移数。依概率有

$$
\frac{N_b}{h+1}=\exp\left(-(\log h)^{\,b^d+o(1)}\right).
$$

上界用第 3 节的概率控制位置比例的期望，再以该上界的平方根为阈值使用 Markov 不等式。下界用所构造类的全部代表，至少有 $(1+o(1))h/P(z)$ 个。分别取 $\alpha=(1\mp\eta)b^d$，然后对 $b$ 作小幅夹逼。全程没有把窗口中不同位置的事件当成独立事件。

**限制。** $I,d,c_i$ 均预先固定。这里没有讨论随 $h$ 增大的位置数，也没有控制任意指定的例外窗口。
