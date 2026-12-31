# 奇偶替代表的相位轮廓与倍长窗亏损，逐行归一化校验

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-p)　·　[09　短窗口的平均抵消](../INDEX.md#t09)

2026-12-17 · [数学资产库](../MATH-ASSETS.md) · [预筛基准表](../research-diffraction/REFLECTION-SIEVE.md) · [两批标记表](../research-diffraction/REFLECTION-MASK.md) · [固定整表的孤立中心](FIXED-REFLECTION-SPIKES.md)

**发现。** 反射端的预筛归一化在奇素数 $p\mid r$ 时仍须保留。校正后的局部因子可以从行均值和零频两处独立核对。进一步，在四的幂中心上，奇偶替代表的归一化带符号相位趋于一条明确的余弦曲线，逐行取模却大两个对数。下面只论替代表，绝不把它当成真实素数反例。纸面推导，待复核。

## 1. 从有限筛限开始

取 $M=4^k$，$L=\log M$，$D=\lfloor M^{1/3}\rfloor$，$R=\lfloor(M-1)/(D+1)\rfloor$，$Y_r=\lfloor(M-1)/r\rfloor$。置 $P_z=\prod_{p\le z}p$、$B_z=P_z/\varphi(P_z)$，$\lambda(n)=(-1)^{\Omega(n)}$。取 $2\le z\le\exp(L/(\log L)^3)$，$-1\le\xi\le1$，定义

$$
b_\xi(m)=B_z\mathbf1_{(m,P_z)=1}(1+\xi\lambda(M-m)),\qquad 1\le m<M.
$$

这是非负表。$\xi=1$ 时所有 $M-m$ 为真素数的位置都被删去。给奇素数设

$$
a_p=1-\frac1{p(p-1)},\qquad b_p=1+\frac1p,\qquad c_p=1-\frac1{p^2},\qquad
\kappa_p=b_p/a_p.
$$

记

$$
F_z(r)=\mathbf1_{2\nmid r}
\prod_{\substack{2<p\le z\\p\nmid r}}a_p
\prod_{\substack{2<p\le z\\p\mid r}}b_p
\prod_{p>z}c_p.
$$

由[预筛篇第 2 至 4 节](../research-diffraction/REFLECTION-SIEVE.md)相同容斥和平方自由展开，对每个 $2\le r\le R$ 和任意固定 $A$，

$$
\sum_{D<d\le Y_r}\mu(d)b_\xi(M-rd)
=\xi\lambda(r)(Y_r-D)F_z(r)+O_A(Y_r L^{-A}).
\tag{1}
$$

该证明中的筛限只需上界，保留有限乘积就不必要求 $z$ 增长得快。偶 $r$ 时两边均为零。奇 $r$ 时，因 $\mu(d)\lambda(rd)=\lambda(r)\mu^2(d)$，只需数平方自由 $d$。模 2 的奇数条件与预筛乘子相抵。对奇素数逐项核对如下。

| 条件 | $d$ 的可用密度 | 乘归一化后 |
| --- | --- | --- |
| $p\le z,\ p\nmid r$ | $1-1/p-1/p^2$，删除一个非零类及 $p^2$ 的倍数 | $a_p$ |
| $p\le z,\ p\mid r$ | $1-1/p^2$，因为 $M-rd$ 自动不被 $p$ 整除 | $b_p$ |
| $p>z$ | $1-1/p^2$ | $c_p$ |

中间一行尤其重要。例如 $p=3$ 时，$8/9$ 还要乘 $3/2$，得到 $4/3$。

## 2. 第一种校验，先平均行号

奇素数局部的行均值和二阶矩满足

$$
(1-1/p)a_p+b_p/p=1,\qquad
(1-1/p)a_p^2+b_p^2/p=1+\frac1{p^2(p-1)} .
$$

第一式也可直接从 $(r,d)$ 两个变量计数。模 $p$ 下 $rd=M$ 有 $p-1$ 种选择，与 $p^2\mid d$ 不相交，因此可用比例 $1-(p-1)/p^2-1/p^2=1-1/p$。再乘 $p/(p-1)$ 正好为 1。

令 $F_\infty$ 为无限筛限。两个行矩在全体正整数上的均值分别为 $1/2$ 和 $\frac12\prod_{p>2}(1+1/(p^2(p-1)))$，因偶行取零。将 $F_\infty(r)^j$ 在奇数上按 $\prod_{p\mid r}(1+(\kappa_p^j-1))$ 展开，$j=1,2$，各素数系数 $O(1/p)$。按倍数计数，丢弃含某个 $p>P$ 的约数在均值中只花 $O(\sum_{p>P}1/p^2)$。有限筛限 $z\to\infty$ 时同样有效。这个论证用的是均值尾界，$F_\infty(r)$ 不能逐点上界为 1。

由 (1) 及部分求和，在 $\xi=1$、$z\to\infty$ 时有

$$
\frac{E_{b_1}}{ML^2}\to\frac19,\qquad
\frac{V_{b_1}}{M^2L}\to\frac13\prod_{p>2}\left(1+\frac1{p^2(p-1)}\right).
$$

这里 $E=\sum_r(\log r)|C_r|$、$V=\sum_r r|C_r|^2$，$C_r$ 为 (1) 左侧。将 $Y_r-D$ 换成 $M/r$ 分别付 $O(ML)$ 和 $O(M^2)$，由上面两个矩的有界均值即可。再用 $\log R\sim 2L/3$。

## 3. 第二种校验，先在同一个乘积上合并

令 $h_z(r)=\lambda(r)F_z(r)$。对 $\Re w>1$，逐个欧拉因子相乘得

$$
\mathcal H_z(w)=\sum_{r\ge1}\frac{h_z(r)}{r^w}
=A_z(1+2^{-w})\frac{\zeta(2w)}{\zeta(w)}
\prod_{2<p\le z}\left(1-(\kappa_p-1)p^{-w}\right),\qquad
A_z=\prod_{2<p\le z}a_p\prod_{p>z}c_p .
$$

附加乘积的系数按 $n^{-1/2}$ 加权后绝对和一致有界，因为 $\kappa_p-1=O(1/p)$。由[全类 Liouville 估计](../research-quantum/CROSS-PAIR-PARITY.md)取模数 1 或取零频，加上卷积即得

$$
\sum_{r\le x}h_z(r)\ll_N x(1+\log x)^{-N}
\tag{2}
$$

对 $z$ 一致，也允许 $z=\infty$。卷积可在 $\sqrt x$ 分段，较大约数用绝对收敛尾界。故在 $w=1$ 可通过部分求和从右取导数。由于 $1/\zeta(w)$ 在 1 的导数为 1，

$$
\sum_{r\ge1}h_z(r)\frac{\log r}{r}
=-\mathcal H_z'(1)=-2\prod_{2<p\le z}\left(1-\frac1{(p-1)^2}\right)=:-\mathfrak S_z.
\tag{3}
$$

具体地，$(3/2)\zeta(2)\prod_{p>2}c_p=2$，而 $(a_p-(b_p-a_p)/p)/c_p=1-1/(p-1)^2$。所以 $\mathfrak S_z\to2C_2=\mathfrak S(4^k)$。

在原来的大筛限上，另一条路径是对 $n=rd$ 先合并全部约数。$\xi=1$ 时 $b_1(M-n)\Lambda(n)$ 只剩高次幂，总计 $o(M)$。小约数端由[基准表的单位类估计](../research-diffraction/REFLECTION-SIEVE.md)和[原主项公式](../research-quantum/CROSS-PAIR-DIVISOR-MAIN.md)给 $\mathfrak S(M)M+o(M)$，非单位类为偶数位置，预筛后为空。因此大约数端应给 $-\mathfrak S(M)M+o(M)$，与 (3) 相同。对很慢增长的 $z$ 不沿用单位类任意对数精度，此时直接用 (3)。

## 4. 对数相位收缩到一个点

令 $S$ 为任意固定有限奇素集，$s(r)$ 为剥除 $S$ 中素因子后的部分。定义

$$
\mathcal Z_{M,S}(y)=M^{-1}\sum_{2\le r\le R} (\log r) C_r\, e^{2\pi i y\log s(r)/\log R}.
$$

则对每个固定 $T$，

$$
\boxed{\displaystyle
\sup_{|y|\le T}\big|\mathcal Z_{M,S}(y)+\xi\mathfrak S_z\big|
\ll_{S,T}1/L .}
\tag{4}
$$

先说明对组号求和所需的一致消去。把 $r=va$，$v$ 只含 $S$ 中素因子，$(a,\prod_{p\in S}p)=1$。$h_z(va)$ 为 $h_z(a)$ 乘 $\lambda(v)\prod_{p\mid v,p\le z}\kappa_p$，乘子绝对值有固定上界。限制 $a$ 与 $S$ 互素后，(2) 仍成立，在欧拉积中去掉有限个因子即可。对任意固定整数 $j\ge0$，

$$
\sup_{V}\left|\sum_{\substack{r\le x\\s(r)\in V}}
 h_z(r)(\log r)^j\,(\log s(r))^i\,s(r)^{it}\right|
\ll_{N,S,i,j} (1+|t|)x(1+\log x)^{-N}
\tag{5}
$$

其中 $i$ 也是非负整数，$V$ 是任意区间。对 $v\le\sqrt x$，在 $a\le x/v$ 对 (2) 分部求和，用 $\sum_v1/v<\infty$。对 $v>\sqrt x$，用 $\sum_{v>\sqrt x}1/v\ll_S x^{-1/4}$ 和有界一阶均值。小端点取平凡界即可。

将 (1) 代入，先用 (5) 去掉 $D/M$ 项，取整余项按绝对值付 $O(RL/M)$，再用 (5) 把 $r\le R$ 延到无穷。这些误差均为 $O_{A,S,T}(L^{-A})$。对 $t=2\pi y/\log R$，在 $1/r$ 加权的无限和中求一次 $t$ 导数，(5) 保证导数在 $|t|\le1$ 一致有界。与 $t=0$ 的 (3) 比较即得 (4)。因此当 $z\to\infty$，用[积分篇](PHASE-ENERGY-THRESHOLD.md)的中心 $c$，相位实部除以 $\mathfrak S(M)M$ 后趋于 $-\xi\cos(2\pi cy)$，在固定频带上一致。这个形状来自带符号的抵消，逐行绝对质量仍可以很大。

## 5. 倍长窗的极限

对 $x>0$ 置

$$
K_S(x)=\sum_{x<s(r)\le2x} h_\infty(r)\frac{\log r}{r}.
$$

此处对所有 $r$ 求和。每个固定组号只附带有限素集上的光滑倍数，因此级数绝对收敛。若 $z\to\infty$，

$$
\frac{\mathcal D_2(b_\xi)}{M}\longrightarrow
\int_0^\infty (-\xi K_S(x))_+\,\frac{dx}{x\log2},
\qquad
\int_0^\infty K_S(x)\,\frac{dx}{x\log2}=-2C_2 .
\tag{6}
$$

这里 $\mathcal D_2$ 按[原窗口篇](DYADIC-SIGN-WINDOWS.md)取先合并后取负部的积分。用 (5) 对 $r>x$ 分部求和，截到任意 $R$ 的 $1/r$ 加权窗和都为 $O_{N,S}((1+\log(2x))^{-N})$，$x\ge1/2$。这是可积控制。$D/M$ 项及 (1) 的整列误差按第 4 节估计，对所有窗口一致为任意负对数幂，再乘 $O(L)$ 的总窗长仍可忽略。逐点极限由固定组号的绝对收敛给出，支配收敛得到第一式。对有限截断逐项积分，再用同一控制及 (3) 得第二式。

特别地，$\xi=1$ 时极限至少为 $2C_2$。即使逐行绝对值的量级达到 $ML^2$，倍长窗亏损仍只在 $M$ 量级。此例显示预筛及单位类估计不能单独供给逐点的严格正余量。
