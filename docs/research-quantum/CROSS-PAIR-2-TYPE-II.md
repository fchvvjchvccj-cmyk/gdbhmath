# 第八轮方向二 · 逐行消去 I 型项之后的真实相关和

整理　**Le Cao**　·　[首页](../../README.md) · [总索引](../README.md) · [素数分拆、量子方法与筛法](../contents/research-quantum.md)

2026-12-17 · [总表](CROSS-PAIRS.md) · [低复杂度符号](CROSS-PAIR-2-SIGNS.md) · [远距离条件](CROSS-PAIR-2-FAR.md)

## 1. 一个对任意符号都有效的归约

沿用本轮 $D,R,I_r$。固定 $0<\eta<1/30$。逐行令 $X=M/r,\ U=V=X^{1/4-\eta}$，令

$$
a_U(m)=\sum_{\substack{h\mid m\\h>U}}\mu(h),\qquad
 B_r=\sum_{\substack{d\in I_r,\ m>U,\ n>V\\rd+mn=M}}
           \mu(d)a_U(m)\Lambda(n).
$$

则对每个充分大偶数及每个固定 $A$，

$$
\boxed{\sum_{r=2}^R\log r\, |C_r(\Lambda)-B_r|\ll_{A,\eta}M/L^A,\qquad
 \sum_{r=2}^R r |C_r(\Lambda)-B_r|^2\ll_{A,\eta}M^2/L^A.} \tag{1}
$$

故对预先指定的谱符号，逐点 $S=o(M)$ **等价于**

$$
\sum_{r=2}^R \sigma_r \log r\ B_r=o(M). \tag{2}
$$

这是一条尚未完成单侧或双侧抵消的条件归约。这里不用平均目标，不给 $\sigma$ 任何分布假设，也不在 $B_r$ 中把高次幂删掉。若把 (2) 统一到所有行符号，就已绕回 C0001。下文是 (1) 的无条件纸面证明。

## 2. 全剩余类的 Möbius 平均

令 $b<1/2$ 固定且正，$j$ 固定非负整数。记

$$
D_\mu(q,X)=\max_{a\bmod q}\sup_{J\subset[1,X]}
 \left|\sum_{d\in J,\ d\equiv a\bmod q}\mu(d)\right|
$$

其中 $J$ 是区间。则

$$
\sum_{q\le X^b}\tau(q)^jD_\mu(q,X)\ll_{b,j,N}X(\log X)^{-N}. \tag{3}
$$

已有[Liouville 全类引理](CROSS-PAIR-PARITY.md)式 (2) 对 $\lambda$ 证明了此式，外部输入为 [Granville–Shao 定理 1.1(b)](https://www.cambridge.org/core/services/aop-cambridge-core/content/view/FDFD27B36BF017F5F7B246E274D44622/S2050509418000142a.pdf/when_does_the_bombierivinogradov_theorem_hold_for_a_given_multiplicative_function.pdf#page=3)、Davenport 界及经典 BV。前文从互素类去平均，再用完全乘法处理非单位类。本轮需将[平方反演](../research-diffraction/REFLECTION-SIEVE.md)从小固定指数延到任意 $b<1/2$，不能直接对 $\mu$ 用完全乘法。

先取 $j=0$，写 $\mu(d)=\sum_{t^2\mid d}\mu(t)\lambda(d/t^2)$。取固定 $0<c<(1-2b)/2$。当 $t\le X^c$，可解的同余式约为模 $q'=q/(q,t^2)$ 的一个类。每个 $q'$ 对应至多 $\tau(t^2)$ 个原模数，且 $q'\le(X/t^2)^{b/(1-2c)}$，新指数仍小于 $1/2$。用 Liouville 全类引理和 $\sum_t\tau(t^2)/t^2<\infty$ 即得所需节省。

当 $t>X^c$，即便原剩余类随 $q$ 改变，仍可逐 $t$ 用等差数列计数

$$
\sum_{q\le X^b}\left(\frac{X(q,t^2)}{t^2 q}+1\right)
 \ll \frac{X}{t^2}\tau(t^2)\log(2X)+X^b.
$$

从 $X^c$ 加到 $\sqrt X$ 为 $O(X^{1-c+o(1)}+X^{1/2+b})$。这一步利用了同余间距。最后 $D_\mu(q,X)\le 2X/q$，柯西及 $\sum_{q\le X}\tau(q)^{2j}/q\ll_j(\log(2X))^{O_j(1)}$ 把权重补回，得 (3)。

## 3. 行内 I 型估计及 Vaughan 分解

固定 $r$，$X\ge M^{1/3}$，$Q\le X^{1/2-\eta}$。将

$$
\sum_{k\le Q} b_k\!\!\!\sum_{\substack{d\in J_k\\ k\mid M-rd}}
              \mu(d)\,f_k(d)
$$

中的 $J_k\subset I_r$ 取任意区间，$|b_k|\le \tau(k)^j L^j$，$\|f_k\|_\infty+\operatorname{Var}f_k\le L^j$，$j$ 固定。若 $g=(r,k)\nmid M$，内和为零。否则 $d$ 落在模 $q=k/g$ 的一个类，可以非互素。部分求和后，由 (3) 及 $\tau(gq)\le\tau(g)\tau(q)$，总量的绝对值至多

$$
\ll_{j,N,\eta} X L^{-N}\sum_{g\mid r}\tau(g)^j
 \le X L^{-N}\tau(r)^{j+1}. \tag{4}
$$

这里可先将 $k$ 求和中的各项分别取绝对值。指数 $N$ 可在吸收固定对数幂后重选。没有把价格 $\tau(r)$ 一致估作对数幂，须在最后平均它。

用狄利克雷卷积，截断用下标，$\mathbf 1$ 为常数 1。由 $\log=\Lambda*\mathbf1$ 和 $\mu*\mathbf1=\delta_1$ 直接展开

$$
\Lambda=\Lambda_{\le V}+\mu_{\le U}*\log
 -\mu_{\le U}*\mathbf 1*\Lambda_{\le V}
 +(\mu_{>U}*\mathbf 1)*\Lambda_{>V}.
$$

第一项在 $M-rd\le V$ 范围，行内费用 $\ll(V/r+1)L$。第二项用 $k\le U$，函数 $\log((M-rd)/k)$ 只在 $M-rd\ge k$ 上取，变差 $\le L$。第三项合并小乘积 $k\le UV=X^{1/2-2\eta}$，系数模至多 $\sum_{h\mid k}\Lambda(h)=\log k$。两项均用 (4)。最后一项即 $B_r$。因 $\sum_{r\le R}\tau(r)^j/r\ll_j L^{O_j(1)}$，取足够大的 $N$ 后，分别乘 $\log r$ 求和以及平方乘 $r$ 求和，证明 (1)。同样由范数三角不等式及 $V(\Lambda)\ll M^2L$，

$$
V(\Lambda)=\sum_r r |B_r|^2+O_{A,\eta}(M^2/L^A).
$$

故 C0003 的总能量条件可以在 $B_r$ 上检验。这里先还原整个二阶矩，未对删去近邻后的 $a_U$ 另作绝对估计。

## 4. Heath–Brown 分解能把两边的最小尺度再抬高

固定整数 $j\ge 2$，$m_0=\mu_{\le M^{1/j}}$。对 $n<M$ 有

$$
\Lambda(n)=\sum_{i=1}^j(-1)^{i-1}\binom ji
  (m_0^{*i}*\mathbf1^{*(i-1)}*\log)(n).
$$

证明是将 $\Lambda*(\delta_1-m_0*\mathbf1)^{*j}$ 展开，括号在 $n\le M^{1/j}$ 为零，整个卷积在 $n<M$ 为零。对每行仍取 $X=M/r$，令 $K=X^{1/2-2\eta}$。先去掉反射数 $n=M-rd<M^{1-\eta}$，逐行绝对费用
$\ll (M^{1-\eta}/r+1)M^{o(1)}$，因为每个卷积的有序分解数为 $M^{o(1)}$。两种 (1) 的预算均足够。

若有一个自由变量 $>M/K$，它唯一且不可能属于 $m_0$ 部分。其余变量的乘积 $k<K$，合并其他变量后系数 $\ll \tau(k)^{O_j(1)} L$。主变量的下界及 $n$ 的限制只给 $d$ 一个区间，权为 1 或单个对数，用 (4)。

剩下每个变量都 $\le M/K$。令 $Z=X^{1/3-\eta}$。若有变量 $\ge Z$，取第一个，另一组乘积 $\ge KM^{-\eta}\ge X^{1/2-5\eta}\ge Z$。若都 $<Z$，沿固定顺序取首个乘积达到 $Z$ 的前缀，其积 $<Z^2$，而 $n\ge M^{1-\eta}\ge Z^3$。这两个组的积都至少 $Z$。因此可以把 (1) 中的 $B_r$ 换成此法得到的有限组有符号和，每组满足

$$
rd+ab=M,\quad a,b\ge (M/r)^{1/3-\eta}.
$$

条件和系数仍须保留，包括首个前缀条件、乘法分解次数、反射上的对数及 $\mu(d)$。不能把重组后的两列当作已独立均匀分布。提高最小尺度换来更多系数，未证明新的 II 型抵消。

## 5. 可继续核对的界限

以上仅用到反射同余 $rd\equiv M\bmod k$ 在小模数 $k\le (M/r)^{1/2-\eta}$ 下的平均。大模数中 $a,b$ 都带算术约束，去掉一个后以正计数代替会丢掉 $\mu(d)$ 与另一列的符号相关。式 (2) 要求的精度为无额外奇异级数因子的 $o(M)$。若有多对数变差，可用[符号篇式 (1)](CROSS-PAIR-2-SIGNS.md)先删 $r\ge\sqrt M L^{B}$ 的总和。任意谱符号尚不保证这个变差条件。
