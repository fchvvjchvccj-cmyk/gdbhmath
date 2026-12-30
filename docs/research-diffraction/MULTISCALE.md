# 第三轮 · 截断变化的连续性与全部因子数的尾界

整理　**Le Cao**　·　[首页](../../README.md) · [总索引](../README.md) · [衍射、频谱与临界距离](../contents/research-diffraction.md)

2026-12-16 · [索引](README.md) · [第二轮临界带](CRITICAL-BAND.md) · [反射 Gram 估计](REFLECTED-GRAM.md) · [半素数预算](FACTOR-BUDGET.md)

以下为 B 类纸面推导，未作 Lean 核验。固定充分大偶数 $M$，$L=\log M,\ l=\log L,\ S=\mathfrak S(M)\asymp M/\varphi(M)$，$n=M-p>0$，$p$ 是素数。设

$$
\delta_0=3/2-\sqrt2,\quad
 m_R(n)=\sum_{d\mid n,d\le R}\mu(d),\quad
 T_R(n)=\int_1^R m_u(n)\frac{du}u,\quad
 V(n)=\frac{\varphi(n)}n T_{\sqrt{\operatorname{rad}n}}(n).
$$

$m_R$ 即上轮的 $M_R$。记 $\|A\|_*=\sum_{p<M}\log p\,|A(M-p)|$。$P^-(1)=\infty$，$\nu$ 数不同素因子。以下 $0<\epsilon<1/2$ 固定，$0<c<\delta_0$。

## 1. 三条结论

对 $\epsilon\le u,v\le1-\epsilon$，一致有

$$
\boxed{\ \|G_{M^v}-G_{M^u}\|_*
 \ll_{\epsilon,c} MS\big(|v-u|^c+L^{-c}\big).\ } \tag{1}
$$

截断按整数下取整。这是对整个区间先求有符号和的估计。外层允许任意模至多 1 的行权，端点对所有行共同固定。若使用区间内有界变差的分母权，按分部求和另乘上确界范数加总变差。

一致于 $1/L\le\rho\le 1$，有

$$
\boxed{\ \|\mathbf1_{P^-(n)\le M^\rho} V\|_*+
 \|\mathbf1_{P^-(n)\le M^\rho}G_{\sqrt M}\|_*
 \ll_c MS\rho^c .\ } \tag{2}
$$

用 $\epsilon=1/3$ 即可。特别地，任意 $K\ge 1$，

$$
\limsup_{M\to\infty,\ 2\mid M}
 \frac{\|\mathbf1_{\nu(n)>K}V\|_*}{MS}
 \ll_c e^{-cK/8}. \tag{3}
$$

(2) 同时估计所有因子数，(3) 的常数独立于 $K$。第二轮的固定 $k$ 估计中常数可依赖 $k$，不能直接相加。

## 2. 先在截断 Möbius 和中保留粗糙性

取 $0<\eta<1/2$，$1\le b\le M^{\eta/8}$，$M^\eta\le R\le M^{1-\eta}$。设 $w=e^W,\ 1\le W\le L,\ H=L/W$。要证

$$
\boxed{\ \sum_{\substack{p<M,\ b\mid n\\ P^-(n/b)>w}}\log p\,|m_R(n/b)|
 \ll_{\eta,c}\frac{MS}{\varphi(b)W}H^{-c}.\ } \tag{4}
$$

这里的 $1/W$ 决定能否把尺度积分到幂次长度。记 $J(d)=d/\varphi(d)$。用到两条初等估计。

* $1\le W\le U$ 时，$\sum_{e\le e^U,P^-(e)>w}J(e)/e\ll U/W$。这是把所有 $w<r\le e^U$ 的素数幂的几何和相乘，局部因子为 $1+1/r+O(r^{-2})$。
* 对一个已固定的 $B\le M^{1-\gamma}$，若 $W\le\gamma L/20$，由[两条一次式的上界筛](../assets/SIEVE-OVERLAP.md)可得

$$
\sum_{\substack{m\le M/B,\ P^-(m)>w\\M-Bm\ {\rm prime}}}
 \log(M-Bm)\ll_\gamma \frac{MSL}{B W^2}\,J(B). \tag{5}
$$

若 $(B,M)=1$，筛 $m,M-Bm$，只在 $r\mid MB$ 处少一条禁类，$M$ 偶保证 2 处可行。取 $D=\lfloor w\rfloor$，两个调和截断到 $\lfloor\sqrt D\rfloor$，$O(w^6+w+1)$ 个误差和漏掉的小素数都可吸收。若 $(B,M)>1$，后一素数至多取一个值。$W$ 很小的有界区间直接放宽常数。对 $W$ 超限但只需同阶界时，可筛到 $W'=\min(W,\gamma L/20)$，因为 $W'\gg_\gamma W$。

由 $|m_R(j)|\le\tau(j)\le2\sum_{e\mid j,\ e\le\sqrt j}1$，先取 $j=em$，用 (5) 及第一条，粗界为 $\ll MS H^2/(\varphi(b)W)$。它已处理 $H$ 有界的情形。

### 2.1 中间素数段的带权傅里叶引理

对 $Z\ge W$ 令 $z=e^Z$。$\mathcal T$ 为所有素因子在 $(w,z]$ 的整数，$U_t(s)=\sum_{h\mid t,\ \log h\le s}\mu(h)$。有

$$
\sum_{1<t\in\mathcal T}\frac{J(t)}t\int|U_t(s)|\,ds
 \ll (WZ)^{1/2}(Z/W)^{\sqrt2} . \tag{6}
$$

取 $\lambda=1/\sqrt2$。按[临界带第 2.1 节](CRITICAL-BAND.md)的跳跃傅里叶变换及 Plancherel 公式，左侧函数的平方积分加权 $\lambda^{\nu(t)}J(t)/t$ 后，总和为

$$
\frac1{2\pi}\int_{\mathbb R}\frac{P(\xi)-1}{\xi^2}\,d\xi,\qquad
 P(\xi)=\prod_{w<r\le z}\left(1+\lambda\frac{r}{(r-1)^2}|1-r^{-i\xi}|^2\right)
$$

其中积只取素数。令 $x=|\xi|$。在 $x\le 1/Z$，有 $P-1\ll x^2 Z^2$。对 $1/Z<x\le1/W$，有 $P\ll(xZ)^{2\lambda}$，可直接延长乘积至全部 $r\le z$。当 $x>1/W$，有

$$
P\ll (Z/W)^{2\lambda}(2+x)^{\lambda/2}.
$$

确实，$r/(r-1)^2=1/r+O(1/r^2)$。从 $T=\max(W,2,(2+x)^{1/4})$ 到 $Z$ 的对数坐标上用素数定理余项，余弦和为 $\int_T^Z\cos(xv)dv/v+O((1+x)T^{-6})=O(1)$，因为 $xT\ge1$。若 $T>Z$ 则这段为空。小段全取负号损失至多 $\log(T/W)+O(1)\le\frac14\log(2+x)+O(1)$。三段积分合计 $\ll W(Z/W)^{2\lambda}$。另一方面

$$
\sum_{t\in\mathcal T}\lambda^{-\nu(t)}J(t)(\log t)/t
 \ll Z(Z/W)^{1/\lambda}
$$

由欧拉积和对各素数幂展开 $\log t$ 立即得到。利用 $U_t$ 的支撑长度至多 $\log t$，Cauchy–Schwarz 即得 (6)。

### 2.2 光滑部分过大的行

固定 $a=\eta/8$，取 $Z=aL/(100(1+\log H))$。以下只考虑 $H$ 大到 $W\le Z$ 的情形。写 $j=n/b=tB'$，其中 $t$ 收集 $j$ 中全部 $\le z$ 的素因子幂。因 $P^-(j)>w$，故 $t\in\mathcal T$。

若 $t>M^a$，依次乘入素因子，到首次越过 $M^a$ 得到 $h\mid t,\ M^a<h\le M^{2a}$。放宽成所有这样的 $h$，用

$$
\tau(j)\le \tau(h)\tau(j/h)\le2\tau(h)\sum_{e\mid(j/h),\ e\le\sqrt{M/(bh)}}1.
$$

对 $j=hem$，$m,e$ 保持 $w$ 粗糙。因 $bhe\le\sqrt{Mbh}$，(5) 留有固定幂次余量。按 $e$ 作粗糙调和和，代价至多

$$
\ll_\eta \frac{MS}{\varphi(b) W}H^2
 \sum_{\substack{h\in\mathcal T\\ h>M^a}}\frac{\tau(h)J(h)}h
 \ll \frac{MS}{\varphi(b) W}H^2 e^{-aL/Z}(Z/W)^2 .
$$

最后一式用 Rankin 权 $h^{1/Z}$。局部对数首项是 $2r^{-1+1/Z}$，而 $\sum_{r\le z}(r^{1/Z}-1)/r\ll Z^{-1}\sum_{r\le z}\log r/r\ll1$，余项绝对有界。$e^{-aL/Z}\le H^{-100}$。这里保留了反射端和粗糙性。直接丢掉它们会额外损失 $L$ 的幂，在 $H$ 增长很慢时无法吸收。

### 2.3 其余行

现在 $t\le M^a$，按 $B'=vm$ 展开

$$
m_R(j)=\sum_{v\mid B',\ v\le R}\mu(v) U_t(\log(R/v)).
$$

$v,m$ 均 $z$ 粗糙。固定 $t,v$ 用 (5) 的 $W=Z$ 版本，因 $btv\le M^{1-3\eta/4}$。$J(v)\ll1$ 由 $Z\gg_\eta L/(1+\log L)$ 得到。$t=1$ 一项至多

$$
\ll \frac{MS L}{\varphi(b)Z^2}(1+L/Z).
$$

在 $t>1$ 时，$v\ge R/t\ge M^{\eta-a}$。对每段常值区间，筛去 $v$ 的小因子并分部求和，按[临界带第 2.2 节](CRITICAL-BAND.md)有

$$
\sum_{\substack{v\le R\\ P^-(v)>z}}\frac{|U_t(\log(R/v))|}{v}
 \ll Z^{-1}\int |U_t|+
 (1+z^6)\tau(t)^2 M^{-\eta+a}.
$$

乘 $J(t)/t$ 再求和，误差仍有固定幂次节省。代入 (6) 得主界

$$
\frac{MS}{\varphi(b)}\frac{L}{Z^3}(WZ)^{1/2}(Z/W)^{\sqrt2}
 =\frac{MS}{\varphi(b)W} H^{-\delta_0}(L/Z)^{1+\delta_0}.
$$

$t=1$ 的相对损失至多 $O(H^{-1}(1+\log H)^3)$。这证明了 (4)，所有损失只含 $1+\log H$ 的固定幂。

## 3. 在整个幂次区间积分

先证一致于 $R\in[M^\epsilon,M^{1-\epsilon}]$ 的

$$
\|\mathbf1_{P^-(n)\le M^\rho}T_R\|_*\ll_{\epsilon,c} MS\rho^c .
 \tag{7}
$$

先取 $\eta=\epsilon/2,\ \rho\le\eta/64$。唯一偶补数来自 $p=2$，由 $\tau(n)\le 2\sqrt M$ 支付。其余分为 $e^U<a\le e^{2U}$，$U=1,2,4,\ldots\le \rho L$，$a=P^-(n)$。写 $b=a^j\Vert n$。若 $b>M^{\eta/8}$，则 $n/\operatorname{rad}n\ge b/a>M^{\eta/8-\rho}$，由[混合相位篇第 1 节](MIXED-PHASE.md)的平方根矩和 $\sum_{n<M}\tau(n)^2\ll ML^3$，这部分有幂次节省。其余有精确差分

$$
T_R(n)=\int_{R/a}^R m_s(n/b)\,\frac{ds}{s}.
$$

先取绝对值，把区间放宽为 $[R e^{-2U},R]$。对 $n/b$ 保留 $P^-(n/b)>e^U$，由 (4)，这个分层贡献至多

$$
\ll MS (U/L)^c\sum_{e^U<a\le e^{2U},\ a\ {\rm prime}}\sum_{j\ge1}\frac{1}{\varphi(a^j)}
 \ll MS(U/L)^c.
$$

几何求和恰是 (7)。当 $\rho$ 更大，将超过固定阈值的粗糙行用 $|T_R|\le L\tau$ 和第 2 节开头的粗界（其证明直接控制 $\tau$）处理，至多 $O_\epsilon(MS)$。

取 $h=\max(1/L,|v-u|)$。最小素因子 $\le M^h$ 的部分按 (7) 估计两个端点。其余行直接在两截断之间积分 (4)，取 $b=1,W=hL$，积分长度至多 $W$。两部分都是 $O_{\epsilon,c}(MS h^c)$。全段只取一次差，未对各倍长窗分别取绝对值。

[第二轮的调和窗转移](MIXED-PHASE.md)对任意固定内部幂次区间都给出

$$
\left\|G_R-\frac{\varphi(\cdot)}{\cdot} T_R\right\|_*
 \ll_{\epsilon,c} M L^{-c}.
$$

具体地，仍取 $k\le\exp(l^3)$，调和和减 $\log_+$ 在 $L^{10}$ 后换欧拉常数，变差 $O(l)$。截断点都在 $[R/(L^{10}\exp(l^3)), R]$，用临界带式 (2) 的 $\epsilon/2$ 版本即可。再用该篇式 (7) 控制 $k$ 尾部。故 (1) 成立。$R=\sqrt M$ 时第二轮另有 $\|V-G_R\|_*\ll_c M L^{-c}$，代入 (7) 就是 (2)。

## 4. 因子数尾界与多尺度平方和

取 $W=L e^{-K/8}\ge1$。有小因子的部分已由 (2) 控制。其余若 $\nu(n)>K$，则

$$
|V(n)|\le L\,2^{\nu(n)}\le L\,2^{-K}\tau_4(n).
$$

对四元分解保留最大变量 $m$，其余三变量之积 $B\le M^{3/4}$。用 (5) 估计 $m$，另三变量各付 $O(H)$ 的粗糙调和和。故归一化代价至多 $O(2^{-K}H^4)=O(\exp(-(\log 2-1/2)K))$。合并得 (3)。这同时证明 $K\le8\log L$ 时该界一致。

设 $I_j$ 是对数指数区间 $[\epsilon,1-\epsilon]$ 内不相交的子区间，$B_j$ 为对应的分母和。若每个 $|I_j|\ge1/L$，(1) 给

$$
\sum_j\left(\frac{\|B_j\|_*}{MS}\right)^{1/c}\ll_{\epsilon,c}1.
$$

因此任意块系数可按对偶 $\ell^{1/(1-c)}$ 范数计价。这个指数大于 2 的变差界不包含无损的平方和。另一个真正的平方和来自[经典加法大筛](https://terrytao.wordpress.com/2015/01/10/254a-notes-3-the-large-sieve-and-the-bombieri-vinogradov-theorem/)。若 $q\le Q$，置 $m_j=\sum_{q\in j}\mu^2(q)/\varphi(q)$，略去零质量块，则

$$
\sum_j \frac{|\langle a,B_j\rangle_M|^2}{m_j}\ll (M+Q^2)\sum_{p=1}^{M-1}|a(p)|^2.
$$

对每块既约分子先用 Cauchy，再用频率间距 $Q^{-2}$。取 $a=f$ 时即使在平方根也只给 $O(M^2 L)$，不足以在 $M$ 的尺度确定符号。两种界不能混作完全正交。

## 5. 反射残差的后果

置 $Q_0=\lfloor\sqrt M/L^B\rfloor$，$B$ 取第一轮所需的大常数。取 $Q_0\le Q\le M^{1/2+h}$，$0\le h\le\kappa-1/2$，固定 $1/2<\kappa<20/39$。由 (1)、第一轮 BV 及[反射 Gram 估计](REFLECTED-GRAM.md)，

$$
\boxed{\ \langle E_Q,E_Q\rangle_M
 =(f*f)(M)-MS+O_{\kappa,c}\big(MS(h^c+L^{-c})\big).\ } \tag{8}
$$

从 $Q_0$ 到平方根的 $O(l/L)$ 可用稍大的 $c'<\delta_0$ 吸收。混合项 $\langle f,G_Q\rangle_M$ 具有相同误差，且其自身允许任何固定 $\kappa<1$。对 $Q=\sqrt M\exp(L^\beta)$，每个固定 $0\le\beta<1$ 可得 $O(M/L^d)$，$d<(1-\beta)\delta_0$，因 $S\ll l$。对一般 $h=o(1)$ 得到 $o(MS)$，没有无条件声称总为 $o(M)$。

式 (8) 只控制改变截断引起的变化。它与[联合筛法换权](../research-quantum/CROSS-PAIR-BILINEAR.md)仍共享同一有符号误差。[整表替代模型](PARITY-TEST.md)表明包括 (1) 在内的上界与全部负主量可以并存。
