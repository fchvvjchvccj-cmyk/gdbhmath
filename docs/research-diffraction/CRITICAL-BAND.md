# 平方根分母带在反射素数上的绝对一阶矩

整理　**Le Cao**　·　[首页](../../README.md) · [总索引](../README.md) · [衍射、频谱与临界距离](../contents/research-diffraction.md)

[研究索引](README.md) · [首轮参考波](ARITHMETIC-BISPECTRUM.md) · [两端参考波及反射残差](REFLECTED-GRAM.md) · [乘法相位](MIXED-PHASE.md)

2026-12-16，第二轮。以下为 B 类纸面推导。第 1 至 3 节只用素数定理的经典余项、Mertens 界、初等上界筛和傅里叶分析。第 4 节接入首轮的 Bombieri–Vinogradov 估计，第 6 节说明与已有工作的重合。没有使用素数配对下界、RH 或超过平方根的素数分布假设。

## 1. 结论和量词

令 $L=\log N,\ l=\log L,\ \delta_0=3/2-\sqrt2$。固定 $0<\epsilon<1/2$，取 $N^\epsilon\le Y\le N^{1-\epsilon}$。对 $1\le u<v\le2$，记

$$
R_q(n)=\frac{\mu(q)c_q(n)}{\varphi(q)},\qquad
 B_{u,v;Y}(n)=\sum_{uY<q\le vY}R_q(n).
$$

这里 $c_q(n)$ 是 Ramanujan 和，$q$ 是分母，$n=N-p$ 是补数。对**每个**充分大的偶数 $N$，一致有

$$
\boxed{\quad\sum_{p<N}\log p\,|B_{u,v;Y}(N-p)|
 \ll_\epsilon N L^{-\delta_0}l^{12}.\quad} \tag{1}
$$

严格或闭合的端点均可。分母权可以是支撑在 $[1,2]$ 上的有界变差函数 $\omega(q/Y)$，右端另乘 $\|\omega\|_\infty+\operatorname{Var}\omega$。这是将权表示为区间指示的积分后取三角不等式，允许跳点的单点值。尤其对题给光滑窗、$Y=\sqrt N$，任意 $0<c<3/2-\sqrt2$ 都有

$$
\left|\sum_{p<N}\log p\,H_{\sqrt N}(N-p)\right|
 \le \sum_{p<N}\log p\,|H_{\sqrt N}(N-p)|
 \ll_{\omega,c}N/(\log N)^c .
$$

外层还可乘任意模不超过 1 的逐行权，甚至允许看见补数再选权。**内层**没有任意变号自由，绝对值在整段分母求和之后。区间端点和窗在对 $p$ 求和前共同固定。不能把 (1) 换成逐行取区间上确界。本文的 $l^{12}$ 是宽松的统一记账。

## 2. 先证一个截断 Möbius 和引理

记 $M_R(n)=\sum_{d\mid n,\ d\le R}\mu(d)$。固定 $0<\eta<1/2$，对 $N^\eta\le R\le N^{1-\eta}$，

$$
\boxed{\sum_{p<N}\log p\,|M_R(N-p)|
 \ll_\eta N L^{-\delta_0} l^{6}.} \tag{2}
$$

证明分两步。先对一个整数的小素因子部分，把沿对数尺度移动的阶梯函数作均方估计。再让互补的粗糙约数扫过这些尺度。这里“粗糙”指没有不超过指定阈值的素因子，1 也允许。

### 2.1 对数尺度上的均方估计

取 $Z=L/l^2,\ z=\exp Z$。下文 $\mathcal T$ 是素因子全不超过 $z$ 的正整数集，允许任意幂次。$\nu(t)$ 表示不同素因子数。对 $t>1$ 定义

$$
U_t(s)=\sum_{h\mid t,\ \log h\le s}\mu(h).
$$

它支撑在 $[0,\log t]$，因为 $\sum_{h\mid t}\mu(h)=0$。我们要证明

$$
\sum_{\substack{t\in\mathcal T\\t>1}}\frac1t\int_{\mathbb R}|U_t(s)|\,ds
 \ll Z^{\,1/2+\sqrt2}. \tag{3}
$$

设 $\lambda=1/\sqrt2$。用 $e^{-i\xi s}$ 作傅里叶核，对各跳跃作分部积分得到

$$
i\xi\widehat U_t(\xi)=\prod_{r\mid t,\ r\ {\rm prime}}(1-r^{-i\xi}).
$$

由 Plancherel、非负换序、各素数幂次的几何级数，

$$
\sum_{t>1,\ t\in\mathcal T}\frac{\lambda^{\nu(t)}}t\int|U_t|^2
 =\frac1{2\pi}\int_{\mathbb R}\frac{P_z(\xi)-1}{\xi^2}\,d\xi,\quad
 P_z(\xi)=\prod_{r\le z,\ r\ {\rm prime}}
 \left(1+\frac{\lambda|1-r^{-i\xi}|^2}{r-1}\right).
$$

减去 1 对应删去 $t=1$，对零频可积性必要。以下和积中 $r$ 均为素数。记 $u=|\xi|$。

* $u\le 1/Z$ 时，$\log P_z\ll u^2\sum_{r\le z}(\log r)^2/(r-1)\ll u^2 Z^2$，故 $P_z-1\ll u^2Z^2$。
* $1/Z<u\le1$ 时，$\sum_{r\le z}\cos(u\log r)/r\ge\log(1/u)-O(1)$。因此 $P_z\ll (u Z)^{2\lambda}$。
* $u>1$ 时，同一余弦和至少为 $-\frac14\log(2+u)-O(1)$，故 $P_z\ll Z^{2\lambda}(2+u)^{\lambda/2}$。

给出后两界的细节。用[素数定理经典余项，Tao 讲义 2 推论 39](https://terrytao.wordpress.com/2014/12/09/254a-notes-2-complex-analytic-multiplicative-number-theory/)和分部求和，可在 $2\le T<Z$ 上把 $e^T<r\le z$ 的余弦和换成 $\int_T^Z\cos(uv)\,dv/v$，代价 $O((1+u)/T^6)$。例如从 $\pi(x)=\operatorname{Li}(x)+O(x/\log^8x)$ 即得。中段从 $T=2$ 算起，$v\le1/u$ 用 $1-\cos(uv)\le (uv)^2/2$，后面振荡积分有界。大频段取 $T=\max(2,(2+u)^{1/4})$，小素数按全负号用 Mertens 上界，其余积分有界。$T\ge Z$ 时只用小素数部分。代回 $\log P_z\le 2\lambda\sum_{r\le z}(1-\cos(u\log r))/r+O(1)$ 即得。

由 $2\lambda>1,\ \lambda/2<1$，三段积分合计 $\ll Z^{2\lambda}$。另一方面

$$
\sum_{t\in\mathcal T}\frac{\lambda^{-\nu(t)}}t\log t
 \ll Z^{1+1/\lambda}.
$$

不含 $\log t$ 的和为 $\prod_{r\le z}(1+\lambda^{-1}/(r-1))\ll Z^{1/\lambda}$，展开 $\log t$ 后至多再乘 $O(\sum_{r\le z}(\log r)/r)=O(Z)$。在测度 $ds/t$ 上用带相反权的 Cauchy 不等式，第二因子只需积分到 $\log t$，得 (3)，指数为 $\lambda+(1+1/\lambda)/2$。这一步保留了同一小素因子集内所有符号。

### 2.2 转移到每个反射素数行

写 $n=N-p=tb$，$t$ 是 $n$ 中全部 $\le z$ 的素因子所带的完整幂次之积，$b$ 粗糙。置 $a=\eta/4$。先丢弃三部分。

* 若 $p\le z$ 或 $p\mid N$，用 $|M_R(n)|\le\tau(n)\le2\sqrt N$，代价 $N^{1/2+o(1)}$。
* 若 $t>N^a$，令 $\sigma=1/Z$。把素数换成所有整数，$\log p\le L$，利用 $\sum_{b\le x}\tau(b)\ll x\log(2x)$，代价至多

$$
CNL^2 e^{-a l^2}\prod_{r\le z}(1-r^{-1+\sigma})^{-2}
 \ll_A N/L^A .
$$

事实上 $r^\sigma\le e$，首项的和为 $O(\log Z)$，二次及更高项有界，故乘积至多为 $Z$ 的固定幂。

余下 $(N,n)=1$，对每个 $v\mid b$ 置 $b=vm$，$v,m$ 都粗糙。因 $(v,t)=1$，

$$
M_R(n)=\sum_{v\mid b,\ v\le R}\mu(v)\,U_t(\log(R/v)),\qquad
 U_1(s)=\mathbf1_{s\ge0}.
$$

在这里对 $v$ 取绝对值，保留 $U_t$。固定 $t,v$，可取的 $m$ 满足 $m\le N/(tv)$，且 $m,N-tvm$ 都避开 $r\le z$ 的零类。每个 $r$ 至多有两条禁类，$r\mid Ntv$ 时只有一条，其余恰两条。$N$ 偶，故 $r=2$ 没有局部矛盾。由[项目上界筛式 (1)、(2)](../assets/SIEVE-OVERLAP.md)，取 $D=\lfloor z\rfloor$、两个调和截断均为 $\lfloor\sqrt D\rfloor$，有

$$
\#m\ll \frac{N}{tv Z^2}\prod_{r\mid Ntv}(1-1/r)^{-1}+z^6
 \ll_\eta \frac{Nl}{tv Z^2}. \tag{4}
$$

因 $tv\le N^{1-\eta+a}$，$z^6$ 被吸收。最后的乘积 $\ll l$，将 $r\le L$ 用 Mertens，其余用 $Ntv\le N^2$ 即可。此上界不假设两个素数同时出现。

$t=1$ 时 $\sum_{v\le R,\ v\ {\rm 粗糙}}1/v\ll 1+L/Z$。例如用 $\prod_{z<r\le N}(1-1/r)^{-1}\ll L/Z$。这部分含对数权至多 $O(NLl(1+L/Z)/Z^2)$。

$1<t\le N^a$ 时只有 $R/t\le v\le R$，左端至少 $N^{\eta-a}$。对这一范围内的任意子区间 $[V,W]$，同一上界筛取一条禁类并对前缀分部求和，得到

$$
\sum_{V\le v\le W,\ v\ {\rm 粗糙}}\frac1v
 \ll \frac{\log(W/V)}Z+\frac{1+z^6}{V}.
$$

按 $U_t$ 的至多 $\tau(t)+1$ 段常值区间分别用此式，得到

$$
\sum_{v\le R,\ v\ {\rm 粗糙}}\frac{|U_t(\log(R/v))|}{v}
 \ll Z^{-1}\int |U_t(s)|ds+
 \frac{(1+z^6)\tau(t)^2}{N^{\eta-a}} .
$$

端点孤点也由第二项控制。乘 $1/t$ 后第二项总和为 $N^{-\eta+a+o(1)}$，用 $\sum_{t\le N}\tau(t)^2/t\ll L^4$ 即可，后者由 $\tau^2\le\tau_4$。合并 (3)、(4)，主界为

$$
\frac{NLl}{Z^3}Z^{1/2+\sqrt2}
 =N L^{-\delta_0} l^{\,6-2\sqrt2}.
$$

这证明 (2)。改成严格小于的截断只改变阶梯跳点的归属，不改变证明。

## 3. 从约数相消到整段分母相消

下面是转移的关键。对每个固定整数 $n$ 定义乘法系数 $b_n(k)$。以 $X$ 为局部形式变量，

$$
\sum_{j\ge0}b_n(r^j) X^j=
 \begin{cases}
 1-X/r,&r\mid n,\\
 1+(X-X^2)/(r(r-1)),&r\nmid n .
 \end{cases} \tag{5}
$$

逐素数相乘，有完全精确的恒等式

$$
R_q(n)=\sum_{khm=q,\ h\mid n} b_n(k)\mu(h)/m .\tag{6}
$$

若 $r\mid n$，右边的局部因子为 $(1-X/r)(1-X)/(1-X/r)=1-X$。否则是 $(1+(X-X^2)/(r(r-1)))/(1-X/r)=1+X/(r-1)$，正是左边。此式连 $r=2$ 都不需要额外约定。

令 $K=\exp(l^3)$。有两种不同的绝对值估计。

$$
\sum_{k\le K}\sup_{n<N}|b_n(k)|\ll\log K,\qquad
 \sup_{n<N}\sum_{k>K}|b_n(k)|\ll_A L^{-A}. \tag{7}
$$

第一式的 Euler 乘积以 $1+1/r+1/(r(r-1))$ 为上界。第二式用 Rankin 权 $k^{1/l}$。$r\nmid n$ 的总乘积有界，$r\mid n$ 时 $\sum_{r\mid n}r^{-1+1/l}=O(\log l)$，将 $r\le L$ 与 $r>L$ 分开即可。再乘 $K^{-1/l}=e^{-l^2}$。两式的上确界位置不可交换。

将 (6) 代入分母带。令 $W(x)=\sum_{ux<m\le vx}1/m$，则

$$
B_{u,v;Y}(n)=\sum_k b_n(k)\sum_{h\mid n}\mu(h)\,W(Y/(kh)).
$$

$0\le W\ll1$，$x<1/2$ 时为零，$x\ge1$ 时为 $\log(v/u)+O(1/x)$。丢掉 $k>K$，对 $k\le K$ 把 $x>T=L^{10}$ 处换成常数 $\log(v/u)$，得到 $\widetilde W$。由 (7) 和 $\sum_{p<N}\log p\,\tau(N-p)\ll NL^2$，总误差 $\ll NL^2(L^{-10}+l^3/T)$。

$\widetilde W$ 的总变差 $\ll\log(2T)$，因为每个 $m\le2T$ 只有两次大小 $1/m$ 的跳跃。故内层是若干 $M_R(n)$ 的线性组合，系数绝对值和 $\ll\log(2T)$，所有截断在

$$
\frac{Y}{kT}\le R\le\frac{2Y}{k}.
$$

取 $\eta=\epsilon/2$，大 $N$ 时全部落入 (2) 的适用范围。取绝对值，按第一个 (7) 求和，得 (1)，实际只用了 $l^{6+3+1}$。这一步也解释了为何不能把 $m$ 的调和和逐项估计到 $Y$，那将额外损失一个 $L$。

## 4. 与第一轮分母截断接合

记 $G_Q=\sum_{q\le Q}R_q$，$Q_0=\lfloor\sqrt N/L^B\rfloor$，$B$ 由[首轮定理 1](ARITHMETIC-BISPECTRUM.md)选得足够大。固定 $0\le\beta<\delta_0$，允许

$$
Q_0\le Q\le\sqrt N\exp(L^\beta).
$$

将 $(Q_0,Q]$ 拆为 $O_B(l+L^\beta)$ 个倍长带，(1) 给

$$
\boxed{\quad \sum_{p<N}\log p\,|G_Q(N-p)-G_{Q_0}(N-p)|
 \ll_{B,\beta,c}N L^{-c},\qquad 0<c<\delta_0-\beta.\quad} \tag{8}
$$

结合首轮式 (1)、(3)，得到 $(f*G_Q)(N)=N\mathfrak S(N)+O_c(N L^{-c})$，其中 $f(n)=\log n\,\mathbf1_{\mathbb P}(n)$。单个倍长带可位于任意固定内幂次。累积上界 (8) 目前没有达到 $Q=N^{1/2+\epsilon}$，因为那要合并 $\asymp L$ 个带。

## 5. 费用与限制

直接取得一个带的混合总和，按约数展开只需 $d\le2Y$ 的 $N\bmod d$ 一类的素数对数总量各一项。每项系数绝对值 $\ll_\omega L^2$，若要求总误差 $O(N/L^c)$，逐项误差 $O(N/(Y L^{c+2}))$ 即够，满量程 $O(N)$ 时每项 $O(\log N)$ 位。逐个既约分子读取时最多 $O(Y^2)$ 个频率。绝对一阶矩比混合总和强，不能从这 $O(Y)$ 项直接反演其值。此处只给了它的解析上界。上述界没有控制把每个分母的相关和先取绝对值再求和的费用。

## 6. 文献对照

* [Granville、Koukoulopoulos、Maynard，Sieve weights and their smoothings](https://dms.umontreal.ca/~andrew/PDF/sieveweights.pdf) 研究平滑程度、支撑和偶数阶矩。[Indlekofer、Timofeev，Divisors of shifted primes](https://publi.math.unideb.hu/paper/775/download/10_5486_PMD_2002_2553.pdf) 研究移位素数上的约数集中与最大部分和。本文只在固定截断上有一阶节省。
* 检索到 [Wren Aquila，2026-11-26 预印本，定理 1，第 2 页](https://hexagonmath.org/pdf/2611.01098v1#page=2)。原文明列对每个偶数的 $M_R(N-p)$ 分数矩上界，取 $s=1$ 得到比 (2) 略好的对数指数。固定素因子集与避开临界带的限制涉及另一组匹配结论。该稿未在此独立审定，不作为 (1) 的前提。第 2 节是较弱上界的独立短证，第 3 节另作从约数截断到标准 Ramanujan 分母窗的转移，不作首创声明。
* [Lichtman，定理 1.7 式 (1.7)](https://arxiv.org/pdf/2309.08522#page=4) 对大剩余类使用三重良可分解权。这里没有把一般的 $\mu(d)$ 截断宣称为这种权。式 (1) 利用同一补数内部的约数符号，结论和任意模数分布水平不同。
