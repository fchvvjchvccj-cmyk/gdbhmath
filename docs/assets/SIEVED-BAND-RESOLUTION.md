# 筛后对数位置的带宽与误差，连续相位观测能分清什么

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-s)　·　[56　真素数配对标签与相位信道](../INDEX.md#t56)

2026-12-18 · [数学资产库](../MATH-ASSETS.md) · [筛后插值核](SIEVED-LOG-KERNEL.md) · [交替标签](ALTERNATING-MOMENT-MATCHING.md) · [相位信道](PRIME-PHASE-CHANNEL.md)

## 1. 先固定观测模型

令 $L=\log M$，$L\log L\le W\le M^{1/3}$，$K=\lceil W/\log W\rceil$，$z=W^{1/12}$，$\mathcal A_z$ 取[插值篇](SIEVED-LOG-KERNEL.md)的候选集。令 $P$ 为支撑于 $[M/3,M/2]\cap\mathcal A_z$ 的未知概率，给出

$$
\Phi_P(t)=\sum_m P_m e^{it\log m},\qquad |t|\le T,
$$

读数可带统一绝对误差 $\delta$。只关心最坏情形的稳定性。以下两条界给出相同的带宽量级。

* 当 $T\ge C M/\log W$，有固定 $C'$ 使 $\delta\le e^{-C'K}$ 足以把整个概率表恢复到总变差 $1/10$ 以内。精度常数和带宽常数取得更大，可达 $e^{-AK}$ 的总变差。
* 当 $T=o(M/\log W)$，对任何固定 $C'>0$，即使 $\delta=e^{-C'K}$，也存在两个支撑不交的概率表能报出同一份数据。还可使两表各自的最大单点质量为 $O(\log W/M)$。

两条都允许算法知道候选集。下界只限制这个未知权重模型。ζ 零点清单与 $\Phi_P$ 的连续观测是两种输入，不能混用结论。

## 2. 统一上界

取 $h=W/M$，用[插值篇](SIEVED-LOG-KERNEL.md)的 $f_n$。由傅里叶反演，

$$
P_n=\sum_m P_m f_n(\log(m/n)/h)
     =\frac h{2\pi}\int_{\mathbb R}
          \widehat f_n(ht)n^{it}\Phi_P(-t)\,dt .
$$

由于 $|\Phi_P|\le1$，截到 $T=C_A K/h$，由插值篇式 (3) 逐点误差至多 $e^{-AK}+e^{CK}\delta$。这一结论也可用有限多个点实现，见[相位信道篇](PRIME-PHASE-CHANNEL.md)。把实部截至非负再按总量归一，若原始逐点误差为 $\epsilon$ 且 $M\epsilon<1$，归一后的总变差至多 $M\epsilon$。因 $K\gg L$，预留固定指数余量即可。

## 3. 候选集里确实能找到足够多点

有

$$
\#([M/3,M/2]\cap\mathcal A_z)\asymp M/\log W .                  \tag{1}
$$

上界由[单剩余类上筛](SIEVE-OVERLAP.md)取筛权上限 $\lfloor z\rfloor$，再放回 $O(zL)$ 个小底数幂。下界取 $a\le M^{1/3}$，限制 $a$ 无不超过 $z$ 的素因子，允许 $a=1$。对每个这样的 $a$，由[素数定理](https://dlmf.nist.gov/27.12)在 $[M/(3a),M/(2a)]$ 中有 $\gg M/(aL)$ 个素数 $p$。乘积 $ap$ 的这枚大素因子超过 $\sqrt M$，故没有重复。

将每个整数唯一分成小素数部分与剩余部分（小素数取至 $z$），得到

$$
\sum_{m\le M^{1/3}}\frac1m
 \le \prod_{p\le z}(1-1/p)^{-1}
       \sum_{\substack{a\le M^{1/3}\\p\mid a\ \Rightarrow\ p>z}}\frac1a .
$$

乘积 $\ll\log z$，可用[有限筛第 4 节](SIEVE-OVERLAP.md)的初等证明。因此受限调和和 $\gg L/\log W$，得 (1)。

## 4. 两张表的低频差可以有多小

按自然顺序把 (1) 中的 $m_0$ 个候选交替标为正、负。用[交替矩匹配式 (3)](ALTERNATING-MOMENT-MATCHING.md)，在两色取概率 $P,Q$，令 $r=\lfloor m_0/2\rfloor$。两表匹配 $\log m$ 的 $0,\ldots,r-1$ 次矩，各点质量至多 $4/m_0$。将变量中心化为 $x_m=\log(3m/M)$，有 $0\le x_m\le\log(3/2)$。对实变量展开 $e^{itx}$，用积分余项得

$$
\boxed{\displaystyle
 \sup_{|t|\le T}|\Phi_P(t)-\Phi_Q(t)|
       \le 2\frac{(T\log(3/2))^r}{r!}
       \le 2\left(\frac{eT\log(3/2)}r\right)^r.}                \tag{2}
$$

因 $r\asymp M/\log W\gg K$，当 $T=o(M/\log W)$ 时式 (2) 甚至是 $e^{-\omega(r)}$，这里意为负对数除以 $r$ 趋于无穷。两表都可报告两函数的中点，但总变差为 1。故任意共同输出至少对一表有 $1/2$ 的总变差误差。把 $T$ 取成 $cM/\log W$、$c$ 足够小也可得到指数小量。

**只允许真素数的变体。** 若事先给定的候选全部是真素数，按素数定理 $m_0\asymp M/L$，相同证明给出 $T=o(M/L)$ 的下界。取 $W=M^\theta$ 的上界也适用于此类概率，达到同一带宽量级，代价为 $O_\theta(M^\theta/L)$ 位的充分小数精度。两表的概率允许不均匀，没有改变任何整数的素性。

**没有噪声时。** 有限指数和在任一开区间的精确值决定全函数。在零点取导后由互异的 $\log m$ 形成可逆的范德蒙德矩阵，权重唯一。这里的障碍来自精度和稳定性。纸面推导待独立复核。
