# 反射素数一侧的乘性权上界，怎样同时处理小于一和大于一的局部权

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-r)　·　[07　逐偶数反射和的真实窗口](../INDEX.md#t07)

2026-12-17 · [数学资产库](../MATH-ASSETS.md) · [有限 Selberg 筛](SIEVE-OVERLAP.md) · [完整约数相位](MOBIUS-PHASE-ENVELOPE.md) · 纸面推导，待独立复核

## 1. 可直接套用的估计

令 $M$ 为充分大的偶数，$L=\log M$，$I\subset[1,M)$ 为任意实区间，$H=|I|\ge M/(2L^B)$，$B\ge0$ 固定。把偶数奇异级数记为

$$
\mathfrak S=\mathfrak S(M)=
 2\prod_{p>2}\left(1-\frac1{(p-1)^2}\right)
 \prod_{\substack{p\mid M\\p>2}}\frac{p-1}{p-2}
 \asymp M/\varphi(M).
$$

最后的比较只差有界正乘积。给每个素数任取实权 $0\le w_p\le2$，可随 $M,I$ 改变。乘积只看不同素因子。则

$$
\boxed{\displaystyle
 \sum_{n\in I}\Lambda(M-n)\prod_{p\mid n} w_p
 \ll_B \frac{\mathfrak S H}{L}
 \exp\left(\sum_{\substack{p\le M\\p\nmid M}}\frac{w_p}{p}\right).} \tag{1}
$$

没有要求局部权单调或远离零。右边的两个自然校验是 $w_p=1$ 时允许 $O(\mathfrak S H)$，$w_p=2$ 时允许 $O(\mathfrak S HL)$。对 $w_p\in[0,2]$ 还能保留第 3 节中去掉坏素数的节省。

这类估计有更一般的背景，见 [Henriot 的判别式一致上界](https://arxiv.org/abs/1102.1643)。这里直接证明两条一次式所需版本，常数不依赖权表。

## 2. 只向筛子交出不超过平方根的约数

写 $b_p=\min(1,w_p)$，$a_p=(w_p-1)_+$，则 $w_p=b_p(1+a_p)$。对平方自由 $d$ 记 $a(d)=\prod_{p\mid d}a_p$。对任何 $n\le M$，

$$
\prod_{p\mid n}(1+a_p)\le
 2\sum_{\substack{d\mid n,\ d\le\sqrt M\\d\ {\rm squarefree}}}a(d).
 \tag{2}
$$

证明时用 $a(d)$ 归一化为随机约数的概率。每个 $p\mid n$ 独立入选的概率 $a_p/(1+a_p)\le1/2$。用同一套均匀随机数耦合到入选概率均为 $1/2$ 的约数，前者逐点整除后者。后者与其在 $\operatorname{rad}(n)$ 内的补约数同分布，至少一半不超过 $\sqrt{\operatorname{rad}(n)}$。这也说明不能直接把加权互补约数当作等重。

先去掉 $M-n$ 为高次素数幂、整除 $M$ 的素数或不超过 $Z=\lfloor M^{1/20}\rfloor$ 的素数的项。由 $\prod w_p\le 2^{\omega(n)}\ll_\epsilon M^\epsilon$，这些项共至多 $M^{1/2+o(1)}$，可由 (1) 吸收。余下有 $(n,M)=1$。

在 (2) 中固定 $a(d)>0$、$(d,M)=1$ 的 $d$。写 $n=dm$，则 $m$ 位于含 $H/d+O(1)$ 个整数的区间。因 $p\mid d$ 时 $b_p=1$，权 $\prod_{p\mid n} b_p$ 至多是下列筛选的通过概率。

* $p\le Z,\ p\mid d$ 时不设禁类。
* $p\le Z,\ p\nmid d$ 时禁掉 $m\equiv M/d\bmod p$，即用 $d$ 的模逆。所考虑的反射素数已大于 $Z$。
* 在第二种中若 $p\nmid M$，再独立地以概率 $1-b_p$ 禁掉 $m\equiv0\bmod p$。

最后一条只会在奇素数处生效，两类互异。未检查的大素因子和整除 $M$ 的因子，略过其 $b_p$ 只会放大权。

## 3. 局部乘积与误差

给定一次禁类选择，令 $\nu_p$ 为各素数禁类数。由[有限筛式 (1)、(2)](SIEVE-OVERLAP.md)，取筛权上限 $Z$ 和两个 $\lfloor\sqrt Z\rfloor$，通过数至多

$$
\ll \frac{H}{d L^2}\prod_{p\le Z}(1-1/p)^{\nu_p-2}+Z^6 .
$$

这里 $H/d\gg1$，无禁类素数按该篇第 2 节末处理。对随机选择取期望。$p\mid d$ 给平方逆因子，$p\mid M$ 给一次逆因子，其余给 $1+b_p/(p-1)$。于是总计至多

$$
\ll \frac{\mathfrak S H}{d L^2}
 \left(\frac d{\varphi(d)}\right)^2
 \exp\left(\sum_{\substack{p\le Z\\p\nmid M}}\frac{b_p}{p}\right)+Z^6 .
$$

再用 $\Lambda(M-n)\le L$，乘 (2) 中的权求和。余项 $O(L\sqrt M Z^6)=O(LM^{4/5})$ 足够。主项中的约数和满足

$$
\sum_{\substack{d\le\sqrt M,\ (d,M)=1\\d\ {\rm squarefree}}}
 \frac{a(d)}d\left(\frac d{\varphi(d)}\right)^2
 \le \prod_{\substack{p\le\sqrt M\\p\nmid M}}
 \left(1+\frac{a_p}{p(1-1/p)^2}\right)
 \ll \exp\left(\sum_{\substack{p\le\sqrt M\\p\nmid M}}\frac{a_p}p\right).
$$

用 $a_p+b_p=w_p$ 得 (1)。若关心常数，可把 (1) 的指数保留为上两式各自的截断和，$p\mid M$ 始终可以略去。

## 4. 相位局部因子为什么产生 4/π

对全部实数 $t$，定义

$$
h(t)=2|\sin(t/2)|,\qquad \nu=\frac1{2\pi}\int_0^{2\pi}h(v)\,dv=\frac4\pi.
$$

若 $0\le w_p\le\min(2,h(t\log p/L)+C\log p/L)$，则对每个固定 $\epsilon>0$，

$$
\boxed{\displaystyle
 \exp\left(\sum_{p\le M}\frac{w_p}{p}\right)
 \ll_{\epsilon,C}
 (1+\min(|t|,L))^\nu (1+|t|/L)^\epsilon.} \tag{3}
$$

因此在 $1\ll |t|\le L$ 时按实际频率编号支付，到 $|t|>L$ 后只需任意小的附加幂次。这一区别用于[硬窗口的高频尾部](DYADIC-TRUE-ENERGY.md)。

**证明。** 由 $\sum_{p\le M}(\log p)/p\ll L$，附加项只付常数。取 $\tau=|t|/L$，任意固定大整数 $A>2$。用[Thorner 与 Zaman 的素数定理，固定模数后部分求和](https://arxiv.org/pdf/2108.10878#page=3)的弱形式 $\pi(x)=\operatorname{li}(x)+O_A(x/\log^A x)$，对 $h(\tau\log x)/x$ 部分求和。该函数局部绝对连续，其导数的绝对值几乎处处至多为 $(2+\tau)/x^2$。对 $1\le v_0\le L$，

$$
\sum_{e^{v_0}<p\le M}\frac{h(\tau\log p)}p
 =\int_{v_0}^L h(\tau v)\frac{dv}v
      +O_A\big((1+\tau)v_0^{1-A}\big).
$$

若 $\tau\le1$，取 $v_0=1$，换元 $u=\tau v$。$u\le1$ 用 $h(u)\le u$，其余用 $h-\nu$ 的有界原函数部分积分，得到上界 $\nu\log(1+|t|)+O_A(1)$。$t=0$ 可直接处理。

若 $\tau>1$，取 $v_0=\tau^{1/(A-1)}$。当 $v_0<L$，低段用 $2\sum_{p\le e^{v_0}}1/p\le2\log v_0+O(1)$，高段积分为 $\nu\log(L/v_0)+O(1)$。当 $v_0\ge L$ 时直接用 $2\log L+O(1)$。两者都至多

$$
\nu\log L+\frac{2-\nu}{A-1}\log\tau+O_A(1).
$$

取 $A$ 使分式系数不超过 $\epsilon$。这里的素数倒数和与加权和也可从同一素数定理部分求和得到。相近的 $4/\pi$ 指数见 [Tenenbaum 对 Hooley 约数函数的综述段落](https://tenenb.perso.math.cnrs.fr/PPP/MeanDeltaUp.pdf#page=1)，本篇没有使用该函数的均值定理。
