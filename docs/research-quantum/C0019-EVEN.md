# C0019　越线时，两端都含偶数枚素因子的合数配对要少多少分

整理　**Le Cao**　·　[首页](../../README.md) · [总索引](../README.md) · [D72　五次方根筛与奇偶性](../five-research/D.md)

2026-12-29 · [档案](../conjectures/C0019.md) · [索引](../conjectures/README.md) · 整数复核 · 有限引理 · [工作记录](../worklog/2026-12-26-rough-parity.md)

**结论。** 取充分大的偶数，若原表 $3125J>1249S$，只保留两头都是偶数枚素因子的合数，用下面的固定规则计分，则相对通常参照要少 **10.417% 以上**。只取右端为二因子数也要少 **7.91% 以上**。这两个下偏缺一不可。左端权有正有负，分数不足不代表配对数不足。这里仍没证明这些下偏不可能。

还给出更一般的逐数转移。原表的四个读数可以在误差趋于零的意义下全部用合数配对写出。还原第三层时要允许一端有三枚素因子。右侧留下一枚自由素数时，各个乘数可各选许多互不相交的区间，结论见 §2。

**来源及范围。** 权取自 Muhamad Wakid 的 [Signed Composite Correlations and the Parity Problem in Binary Goldbach，式 (4)–(6)](https://hexagonmath.org/pdf/2612.07344v1#page=2)，除以各自的对数。原文已有光滑窗、互素限制下的双素数转移及[分离一枚素数的估计](https://hexagonmath.org/pdf/2612.07344v1#page=3)。本篇沿用其[小因子分离和 Plancherel 方法](https://hexagonmath.org/pdf/2612.07344v1#page=6)。本地起点是[半约数](../assets/HALF-DIVISORS.md)、[双列合数](C0019-COMPOSITE.md)、[任意选乘数](C0019-FIBERS.md)和[区间变化](../assets/OPENAI-VARIATION.md)。

为适配原题，下面直接在中央开区间、原来的无对数素数权和全部整数对上证明所需版本。给中央窄带单列加一次素因子个数权，把有约数落入窄带的条件保留到最后。双列同时落入窄带时两侧的附加权互相抵消。分段估计允许每个乘数独立选择区间族。本篇推导为纸面证明，不假设项目的零点条件或 KC 双线性命题，不作优先权主张。

## 1　能从合数读出什么

记 $I=(N/3,2N/3)$，$L=\log N,\ \ell=\log L$，$U=\mathfrak S(N)N/(3L^2)$。方括号为有序配对和除以 $U$，

$$
[A,B]=\frac1U\sum_{q\in I}A(q)B(N-q).
$$

$P$ 为素数指示。$Y_j$ 要求最小素因子 $>N^{1/5}$ 且恰有 $j$ 枚素因子，计重数。$Y_1=P$。记 $E=Y_2+Y_4,\ T=Y_3$，单列质量 $e=b_2(5)+b_4(5),\ z=b_3(5)$。$C_j/U=[P,Y_j]$，$S=\sum C_j$，$J=C_2+C_4-C_1-C_3$。令

$$
H(q)=\mathbf1_{q\ {\rm 平方自由}}
        \sum_{m\mid q}\mu(m)\left(1-\frac{2\log m}{\log q}\right)_+,
 \qquad W(q)=H(q)-P(q).
 \tag{1}
$$

实际计算 $W$ 时，可只在平方自由、素因子数为正偶数的合数上算右边的约数和，其余直接填零。因为 $q$ 平方自由时，互补约数的对数权互为相反数，莫比乌斯值相差因子 $\mu(q)$。两侧均不截断的和为 $2\Lambda(q)/\log q=(1-\mu(q))H(q)$。故在素数上 $H=1$，在奇数枚素因子的合数上 $H=0$。

**计分小例。** $p<r$ 为素数时 $W(pr)=2\log p/\log(pr)$。对 $105$ 得零，对 $1155=3\cdot5\cdot7\cdot11$ 得负。以下两例均有六枚素因子。

| $q$ | $W(q)\log q$ | 符号 |
|---:|---|---|
| $255255=3\cdot5\cdot7\cdot11\cdot13\cdot17$ | $4\log(3^2\cdot5\cdot7/17)$ | 正 |
| $2237235=3\cdot5\cdot7\cdot11\cdot13\cdot149$ | $4\log(143/149)$ | 负 |

令

$$
\delta_F=1-\frac{1+\log\log2}{\log2}=.08607133205\ldots,\qquad
 \delta_2=3-2\sqrt2=.171572875\ldots .
 \tag{2}
$$

$\delta_F$ 也出现在 [Ford 的约数区间问题](https://arxiv.org/abs/math/0401223) 中。这里从 §4 的两个初等上界得到此指数，损失一个 $L^{o(1)}$。以下 $O_\star$ 表示对任意固定 $\epsilon>0$ 有 $O_\epsilon(L^{-\delta_F+\epsilon})$。对所有充分大的偶数，

$$
\begin{aligned}
 [H,Y_j]&=2b_j(5)+O_\star\qquad (1\le j\le4),\\
 [H,H]&=4+O_\epsilon(L^{-\delta_2+\epsilon}),\qquad
 \frac{3L}N\sum_{q\in I}W(q)=1+O(1/L).
 \end{aligned}
 \tag{3}
$$

第二行的较强误差是关于 $H$ 的自配对。换成 $W$ 时还要扣除与真素数的混合项。用 $[H,P]=2+O_\star$ 和反射对称性，可得

$$
\boxed{\begin{aligned}
 C_1/U&=[W,W]+O_\star,\\
 C_j/U&=2b_j(5)-[W,Y_j]+O_\star\qquad(2\le j\le4).
 \end{aligned}}
 \tag{4}
$$

第一行用到 $[W,W]-[P,P]=[H,H]-2[H,P]$。若 $\kappa=938/2187$，则

$$
\frac{.39968 S-J}{1.39968 U}
 =[W,W]-[W,T]+\kappa[W,E]+2z-2\kappa e+O_\star .
 \tag{5}
$$

所以若右边除去误差后有严格正下极限，就可排除充分大目标越线。右边也可能接近零，这时 (5) 的误差不足以判定符号。

### 1.1　两项只在偶数层上的必要条件

另用[二因子篇式 (1)–(2)](C0019-SEMIPRIME.md)的逐数界，使用其中说明的 [Lichtman 分布输入](https://arxiv.org/pdf/2309.08522#page=20)。若越线，

$$
\begin{aligned}
 [W,E]&<1.25522,\qquad &[W,E]&<.89583\,e,\\
 [W,Y_2]&<1.27664,\qquad &[W,Y_2]&<.9209\,\log4,\\
 [W,W]-[W,T]&<.22010 .
 \end{aligned} \tag{6}
$$

确实，$(C_2+C_4)/U>.69984\cdot2.2107158>1.54714734$，$C_2/U>1.49595194$，$(C_1+C_3)/U<1.032275$。再用 $e<1.401181,\ b_2(5)<1.3862944,\ z>.406091$ 代入 (4)，每个用到的单项或合并误差可先压在 $10^{-6}$ 内。第一、二行是两端都由偶数层合数组成的检查。只要其中任一项偏低不够，即排除越线。没有给出能在有限范围直接使用的有效起点。

## 2　每个乘数可以独立分段

固定 $0<\beta<1/2$。令 $\mathcal A$ 为 1 和所有不超过 $N^{1-\beta}$、最小素因子 $>N^\beta$ 的整数。对 $a\in\mathcal A$ 以及区间 $K\subset I/a$ 记

$$
D_a(K)=\sum_{\substack{p>N^\beta,\ p\in K\\p\ {\rm 素数}}}
 \left(H(N-ap)-\frac{2\mathfrak S(N)}{\log(N-ap)}\right).
 \tag{7}
$$

区间端点可开可闭，单点也允许。下面两式的上确界都是对互不相交的有限区间族取的，各个 $a$ 独立。对任意固定 $B>0$ 及 $r>1$，

$$
\begin{aligned}
 \sum_{a\in\mathcal A}\ \sup_{\#\mathcal K\le L^B}
      \sum_{K\in\mathcal K}|D_a(K)| &\ll_{\beta,B,\epsilon} U L^{-\delta_F+\epsilon},\\
 \sum_{a\in\mathcal A}\ \sup_{\mathcal K}
      \left(\sum_{K\in\mathcal K}|D_a(K)|^r\right)^{1/r}
      &\ll_{\beta,r,\epsilon} U L^{-\delta_F+\epsilon}.
 \end{aligned} \tag{8}
$$

可把 (7) 的对数分母换成 $L$，总成本 $O_\beta(U/L)$，因为每个粗数的表示次数有界，粗数总数 $O_\beta(N/L)$。这也可用于先看了数据再选取一批乘数、各取不同端点或方向。

**与四层的关系。** 令 $\beta=1/5$，$(a,p)$ 只取 $a=1$ 或 $p\ge P^+(a)$，即保留最大的一枚素因子作 $p$。每个 $Y_j$ 中的整数恰出现一次，重因子也适用。只要限制 $\Omega(a)=j-1$ 并选相应区间就得到 (3) 第一行，用通常的[各层单列计数](C0019-ENDPOINT.md) $\sum Y_j=(b_j(5)+O(1/L))N/(3L)$。

还可在[逐乘数对照](C0019-SEMIPRIME.md)的 (7)–(8) 中增加一项。沿用其 $G_a,Z_a,K_a$，令 $W_a=\sum_{p\in I/a,\ p\ {\rm 素数}} W(N-ap)$。对任何充分大的越线点，仍能找到素数 $a$ 的集合，满足

$$
G_a>1.079Z_a,\qquad W_a<.92101Z_a,\qquad
 K_a<.986(B_0(10)-1)Z_a,\qquad \sum_a1/a>.000022 .
 \tag{9}
$$

其中 $B_0(10)=\sum_j b_j(10)$。因为 (8) 保证 $|G_a+W_a-2Z_a|\ge .00001Z_a$ 的乘数的 $Z_a$ 总量是 $o(U)$，用原文交换上筛得它们的 $G_a$ 总量也是 $o(U)$。从原文证明中提前移除这批乘数，用其严格数值余量，保留 (9) 和原有的算术级数检验。这里可将 (8) 中的 $\beta$ 略取小于 $1/5$，使所有有关端点均覆盖。

**取 $r=1$ 的边界。** 在限制为上述最大素因子表示时，令 $V_j$ 为第 $j$ 层对所有区间任意分段的绝对值之和上确界，再对乘数求和。§6 将证明

$$
V_j\ge (4b_j(5)-o(1))U .
 \tag{10}
$$

所以 (8) 第一行去掉区间个数限制后不能照用。第二行只需从第一行取出每个乘数绝对值最大的 $\lfloor L^B\rfloor$ 段。余项的 $r$ 范数至多为全体绝对值之和乘 $O_r(L^{B(1/r-1)})$，由递减重排后第 $m$ 项不超过总和除以 $m$ 得到。逐乘数加起来的全变差由 $|H|\le\tau$ 和表示次数有界粗估为 $O_\beta(NL)$。取 $B$ 充分大即可。

## 3　中央窄带的准备

以下 $L^{o(1)}$ 在上界中可读作对任意固定 $\epsilon>0$ 损失 $O_\epsilon(L^\epsilon)$。取

$$
Z=\exp(L/\ell^4),\qquad u(n)=\#\{p\le Z:p\mid n\},\qquad D_0=\ell^4.
$$

先证明两个只用初等筛和素数定理的估计。记 $\Phi(n)=\mathbf1_{P^-(n)>N^\beta}$。用 $D_0$ 表示**对数宽度**，与约数上限区分。

### 3.1　对小素因子计数加权

设 $0<t\le2$ 固定，$\rho(q)$ 取 $1,\Phi(N-q)$ 或 $t^{u(N-q)}$。第三种在 $t>1$ 时要求下式的 $(a,N)=1$，或者只对不整除 $N$ 的小素数计数。三种权的费用 $\mathcal C(\rho)$ 分别为 $1,L^{-1},L^{t-1}$。若 $M\ge N^{.35}$，$a\le N$，在一个长度 $\asymp M$ 的正整数区间中且所有有关整数不超过 $N$，有

$$
\begin{aligned}
 \sum_m t^{u(m)}&\ll M L^{t-1+o(1)},\\
 \sum_m \mathbf1_{P^-(m)>Z}\rho(am)&\ll M L^{-1+o(1)}\mathcal C(\rho),\\
 \sum_m t^{u(m)}\Phi(N-am)&\ll M L^{t-2+o(1)} .
 \end{aligned} \tag{11}
$$

末行若 $t\le1$，$u(m)$ 只计不整除 $a$ 的素数也可以。区间短于上述长度而可用同尺度整段覆盖时，仍取整段的上界。在端点 $N-am=0$ 处可略去这一项。

给出统一核对。放宽 $\Phi$ 至只筛 $Z$。用 $1+(t-1)\mathbf1_{p\mid m}$ 或 $1-\mathbf1_{p\mid m}$ 表示一处权，在 $N-am$ 上同理。对 $p\nmid aN$，两个根不同，每个被指定的根密度 $1/p$。对 $p\mid aN$ 需注意 $p\mid a$ 且 $p\mid N$ 时第二个线性式恒为零。**第二行中若 $\rho=t^{u(N-q)}$ 且 $t>1$，只在 $(a,N)=1$ 时使用该式**，或把 $u$ 改为只计 $p\nmid N$。下文在同时给两端加互为倒数的权时一律用后一种约定，记作 $u_0$。对只有筛除或 $t\le1$ 的情形，例外小素数可以略去，费用至多 $\exp(O(\sum_{p\mid aN}1/p))=\ell^{O(1)}$，由切在 $L$ 的素数倒数和得到。第一行不涉及第二个线性式。对 $u_0$，各行的幂指数完全相同。

将每处乘积展开到至多 $C\ell$ 个不同素数，$C$ 足够大。所有模数的乘积至多 $Z^{2C\ell}=N^{o(1)}$，总取整误差也是 $N^{o(1)}$。为了估计余项，任一有根且不恒零的线性式在这些素数上的不同因子数 $w$ 满足 $\sum_m B^w\ll_B M L^{O_B(1)}$，其中 $B$ 任意固定。确实，$w$ 枚中最小的 $\lfloor w/10\rfloor$ 枚之积不大于 $N^{1/10}$。给每个这样的平方自由约数 $d$ 记 $B^{10\omega(d)+10}$，用 $O(M/d)$ 次命中和欧拉积求和即可。截断损失用 $\mathbf1_{w>C\ell}\le2^{w-C\ell}$ 及柯西，能省任意固定对数幂。局部乘积主项截断也一样。若筛除端恒为零，整个目标和已为零。余下由 $\sum_{p\le Z}1/p=\ell+O(\log\ell)$ 得 (11)。

### 3.2　保留约数和的符号

取光滑截断 $0\le\chi\le1$，在 $[-1,1]$ 为 1，在 $[-2,2]$ 外为零。把 (1) 的每个约数项乘以 $\chi((\log m-L/2)/D_0)$，所得部分记为 $H_c$，余下为 $H_f$。令 $A(q)=(\log q) H_c(q)$。对固定 $0<b\le1$ 及上面的三种 $\rho$，有

$$
\sum_{q\in I}|A(q)|^2 b^{u(q)}\rho(q)
      \ll N L^{2b-2+o(1)}\mathcal C(\rho).
 \tag{12}
$$

在 $\rho=t^{u(N-q)},\ t>1$ 时两端均用 $u_0$。以下证明保留了平方内约数的相消。

仅需计平方自由 $q$。写 $q=ad$，$a$ 为所有 $p\le Z$ 的部分。$a>N^{.01}$ 的整数至多 $N\exp(-.01\ell^4+O(\ell))$ 个，给 $a$ 加 $a^{1/\log Z}$ 后用欧拉积即得。对 $d$，每个固定 $B>1$ 都有
$\sum_{q\le N} B^{\omega(d)}\ll N\exp((B-1)\sum_{Z<p\le N}1/p)=N\ell^{O_B(1)}$。给定任意小的 $\epsilon>0$，因此可以丢掉 $\tau(d)>L^\epsilon$ 的行，代价小于任意指定的负对数幂乘 $N$。这两次丢弃均可用固定次约数矩和柯西处理 $|A|\le L\tau(q)$、$\rho(q)\le\tau(N-q)$。丢弃代价的精度先固定，再选 $B$。

取 $w=\log(q/N)\in[-2,0]$，定义

$$
g_w(x)=\chi(x/D_0)(w-2x)_+,\qquad
 G_{a,w}(x)=\sum_{m\mid a}\mu(m)g_w(x+\log m) .
$$

现在

$$
A(q)=\sum_{d_1\mid d}\mu(d_1)G_{a,w}(\log d_1-L/2).
 \tag{13}
$$

用柯西去掉 $d_1$ 间的交叉项至多付 $L^\epsilon$。写 $d=d_1d_2$。有贡献时 $N^{.48}\le d_1\le N^{.51}$，$N/(ad_1)\ge N^{.47}$。固定 $a,d_1$，用 (11) 第二行数 $d_2$，费用为
$O((N/(ad_1)) L^{-1+o(1)}\mathcal C(\rho))$，把 $G$ 换成对 $w$ 的上确界。再将 $\log d_1-L/2$ 按长度 1 分段，每段内粗数 $d_1$ 的倒数和由 (11) 至多 $L^{-1+o(1)}$。因此只需

$$
\sum_{\substack{a\ {\rm 平方自由}\\P^+(a)\le Z}}
   \frac{b^{u(a)}}a\sum_{j\in\mathbb Z}
   \sup_{\substack{j\le x\le j+1\\-2\le w\le0}} |G_{a,w}(x)|^2
       \ll L^{2b+o(1)} ,
 \tag{14}
$$

含 $a=1$。使用 $u_0$ 时也同样成立。

**同时控制两个实参数。** 在两端取 $x$ 的一阶 Sobolev 估计
$\sum_j\sup_{[j,j+1]}|G|^2\ll\|G\|_2^2+\|G'\|_2^2$。为避免对 $w$ 求到二阶导数，利用

$$
\widehat G_{a,w}(t)=\widehat g_w(t)\prod_{p\mid a}(1-p^{it}),\qquad
 \widehat g_w(t)=\int g_w(x)e^{-itx}\,dx.
$$

可将 $g_w(x)$ 写成 $g_0(x-w/2)$ 加一个光滑函数 $h_w(x)$。因为 $\chi$ 在折点附近恒为 1，差只在远离折点的截断边沿非零。平移不超过 1 的第一项用长度 3 的扩大区间取上确界，重叠有界。对第二项，$h_0=0$，用 $\int_{-2}^0|\partial_w G^{h}_{a,w}(x)|^2\,dw$ 的两倍控制平方上确界，再对 $x$ 作上述估计。$\widehat g_0,\widehat{\partial_w h_w}$ 的模均至多 $O(D_0^{O(1)}(1+|t|)^{-2})$，因支撑长 $O(D_0)$、一阶导数变差有界或至多 $D_0^{O(1)}$。

用 Plancherel 后，所需的乘积平方和至多

$$
\prod_{p\le Z}\left(1+\frac{b}{p}(2-2\cos(t\log p))\right)
 \ll L^{2b+o(1)}(1+\log(2+|t|))^{O(1)} .
 \tag{15}
$$

$u_0$ 对 $p\mid N$ 的改动只付 $\ell^{O(1)}$。为验 (15)，取 $W_0=C(1+\log(2+|t|))^2$。$\log p\le W_0$ 的加权余弦和下界为 $-O(1+\log W_0)$。其余部分由[经典素数定理误差](https://encyclopediaofmath.org/wiki/De_la_Vall%C3%A9e-Poussin_theorem)分部求和，和 $\int_{W_0}^{\log Z}\cos(tv)\,dv/v$ 相差 $O(1)$，因为 $C$ 可使 $(1+|t|)(1+W_0)^{O(1)}e^{-c\sqrt{W_0}}$ 有界。该积分下界为绝对负常数，把 $|t|v\le1$ 的部分直接略去即可。若 $W_0>\log Z$ 则只需前一段。将 (15) 乘 $(1+t^2)(1+|t|)^{-4}$ 积分，得 (14)，从而有 (12)。

## 4　插入窄带条件，再让两侧权互相抵消

设 $J_D(q)$ 为满足 $|\log m-L/2|\le 2D$ 的约数个数。对每个固定 $0<b<1$，以及 $D_0\le D\le L^{1/4}$，有

$$
\sum_{q\in I}J_D(q)b^{u(q)}\Phi(N-q)
     \ll (N/L)(1+D)L^{2b-2+o(1)} .
 \tag{16}
$$

写 $q=mv$，$m$ 在指定窄带，$u(q)=u(m)+\#\{p\le Z:p\mid v,\ p\nmid m\}$。用 (11) 末行计 $v$，得 $O((N/m)L^{b-2+o(1)})$，再在 $m$ 上分倍长段，用 (11) 第一行求倒数和即可。无须对带内各个约数取任何一种平均假设。

取

$$
a_*=\frac1{\log 2},\qquad b=\frac{a_*}2,\qquad
 \theta=\frac{\log(a_*b)}{\log2}=.0575327458\ldots .
$$

有 $1/b=a_*^{1-\theta}b^\theta$。因 $H_c\ne0$ 蕴含 $J_{D_0}\ge1$，保留这个限制用 Hölder 插值，

$$
\begin{aligned}
 \sum_{q\in I}b^{-u(q)}\mathbf1_{J_{D_0}\ge1}\Phi(N-q)
 &\le\left(\sum a_*^{u(q)}\Phi(N-q)\right)^{1-\theta}
       \left(\sum b^{u(q)}J_{D_0}(q)\Phi(N-q)\right)^\theta\\
 &\ll (N/L)L^{a_*-1-\theta+o(1)} .
 \end{aligned} \tag{17}
$$

将 (12) 与 (17) 作柯西。$((a_*-2)+(a_*-1-\theta))/2=-\delta_F$，所以

$$
\sum_{q\in I}|H_c(q)|\Phi(N-q)\ll N L^{-2-\delta_F+o(1)} .
 \tag{18}
$$

这已经可用于原筛各层，且是绝对误差。若把有约数落入窄带的条件彻底略去，将少掉 (17) 中的改进。

双侧都取中央窄带时，改取 $b=1/\sqrt2$。把 $b^{(u_0(q)-u_0(N-q))/2}$ 乘在第一项，倒数乘在第二项。柯西的两个平方和由反射恰好相同。用 (12) 中 $t=1/b$ 和 $2b-2+1/b-1=-\delta_2$，得到

$$
\sum_{q\in I}|H_c(q) H_c(N-q)|\ll N L^{-2-\delta_2+o(1)} .
 \tag{19}
$$

这里在含 $N$ 的小素因子上根本不加额外权，故 (11) 中两线性式共享恒零根的情形不产生额外损耗。

## 5　中央窄带以外的配对

为证明 (8) 第一行，给每个 $a$ 至多 $L^B$ 个不交区间，各附实系数 $|c_{a,K}|\le1$。令

$$
G(n)=\sum_{ap=n} \sum_{K\ni p} c_{a,K}
$$

使用 (7) 的全部条件。$|G|\le C_\beta\Phi$。下面证明

$$
\sum_{n\in I} G(n) H_f(N-n)=
     2\mathfrak S(N)\sum_{n\in I}\frac{G(n)}{\log(N-n)}
      +O(NL^{-3}).
 \tag{20}
$$

加回 (18) 并对每个区间选符号即得所求。对不能由此处理的双侧，用

$$
[H_f,H_f]=4+O(1/L),\qquad [H_f,H_c]=O(1/L).
 \tag{21}
$$

加 (19) 即得 (3) 的双侧结论。

### 5.1　任意选段后的分布

对任意固定 $A>0$，存在 $B'$ 使

$$
\sum_{\substack{m\le \sqrt N/L^{B'}\\(m,N)=1}}
  \max_{J\subset I}\left|
    \sum_{\substack{n\in J\\n\equiv N\bmod m}}G(n)
       -\frac1{\varphi(m)}\sum_{n\in J}G(n)
                    \right|\ll_{\beta,A,B}N L^{-A}.
 \tag{22}
$$

$J$ 取区间。$a=1$ 单独用 [Bombieri–Vinogradov 最大式](https://personal.science.psu.edu/rcv4/Bombieri.pdf#page=3)，至多损失 $O(L^B)$。其余按[乘数上的乘性大筛](C0019-FIBERS.md)和[乘积端点处理](C0019-BALANCE.md)核对如下。

将 $a,p$ 切成比为 $1+L^{-K}$ 的网格。对每个 $a$，$p$ 的网格上只保留完整落入一个已选区间的格子。各段端点合计可能牺牲的整数对至多

$$
\ll L^B\sum_{a\le N^{1-\beta}}(N/(a L^K)+1)
     \ll N L^{B+1-K}+N^{1-\beta}L^B.
$$

在每个 $n$ 上表示次数有界，故用柯西和 $\sum_{n<N}\tau(n)^2\ll NL^3$ 支付全部模数上的实际误差，均值项用 $\sum_{m\le N}1/\varphi(m)\ll L$。对额外的 $J$，选择各完整乘积盒，跨界项都在总长度 $O(N L^{-K}+1)$ 的端段。即使 $J$ 依模数变动，每个模数用 $O(NL^{-K}/m+1)$，合计也足够。

每个完整盒里，留在 $a$ 上的是任意有界系数，$p$ 是一段素数。对模数 $m=fr$ 的非主特征按本原导子 $r$ 分组。小导子 $r\le L^J$ 用 $p$ 上的 Siegel–Walfisz，排除 $p\mid f$ 只去掉有界项。较大导子 $r\asymp R$ 时，对 $a\asymp A_1,\ p\asymp A_2$，按前引大筛得每个 $f$ 的上界

$$
\ll\frac{N L^{O(1)}}{\varphi(f)}
      \left(\frac1R+\frac1{\sqrt{A_1}}+\frac1{\sqrt{A_2}}+
                  \frac{R}{\sqrt N}\right).
$$

两轴长度尺度都有固定正幂下界。先选 $K$ 再选小导子参数 $J$ 和 $B'$，足以支付盒数。主特征换成完整质量时，与模数不互素需模数含该整数的一枚大于 $N^\beta$ 的素因子。逐整数用倒欧拉函数和，有固定幂节省。这证明 (22)。若 $(m,N)>1$，实际行上的 $n$ 与 $N$ 共有大素数，所有此类 $n$ 只有 $O_\beta(N^{1-\beta})$ 个。下节每行的总重数最多是约数函数的固定次幂，可以另行略去。

### 5.2　小素数和含平方行

为同时处理 (20)、(21) 及单列质量，记 $y=L^{100}$，$P(y)=\prod_{p\le y}p$，$V_y=\prod_{p\le y}(1-1/p)$。令 $i=f,c$，$k_c(u)=\chi((\log u-L/2)/D_0)$，$k_f=1-k_c$。把 $H_i(q)$ 展开成

$$
\sum_{a,b\mid P(y)}\mu(a)\mu(b)\mathbf1_{[a,b^2]\mid q}
 \sum_{\substack{m\mid q\\P^-(m)>y}}\mu(m)
    \left(1-\frac{2\log(am)}{\log q}\right)_+ k_i(am)
 \tag{23}
$$

并只保留 $\omega(a),\omega(b)\le\lceil\ell^2\rceil$，这里 $[a,b^2]$ 为最小公倍数。$a$ 是约数本身的小素数部分，$b$ 删去 $q$ 的小素数平方。未截断时与原式的差只可能来自 $p>y,\ p^2\mid q$，这样的整数 $O(N/y)$ 个。出现小素数截断误差的整数个数用阶乘矩界
$N(\sum_{p\le y}1/p)^{\lceil\ell^2\rceil}/\lceil\ell^2\rceil!$，比任意固定负对数幂乘 $N$ 更小。

对第一种损失，未截断的表达式绝对值至多 $\tau(q)$。即使双列相乘，柯西及四阶约数矩给
$O((N/y)^{1/2}(NL^{15})^{1/2})$。第二种损失可以用任意固定阶数的约数矩，截断后的表达式模至多 $\tau(q)^3$。所以 (23) 给上述配对的未归一化误差 $O(NL^{-10})$ 以内。各项支撑满足

$$
[a,b^2]\le\exp(O(\ell^3)),\quad
 m\le\sqrt N\quad(i=c),\qquad m\le\sqrt N e^{-D_0}\quad(i=f).
$$

对 $q$ 的系数上界和总变差有绝对常数界。故 (20) 可以用 (22)，两列组合中至少有一个 $f$ 的 (21) 可以用中国剩余定理逐项数整数。具体地，合并到同一模数的重数至多其约数函数的固定次幂。(22) 付这项权时用柯西和逐模数粗界 $O_\beta(N/m+N/\varphi(m)+1)$，只损失固定对数幂，故可预留足够精度。两列计数对每对模数和给定 $a,b$ 的取整误差是 $O(1)$，总计
$O(N\exp(-D_0+O(\ell^3)))$，按 $a,b$ 的取值范围直接计数即够。单列端点误差至多 $N^{1/2+o(1)}$。

### 5.3　算清共同素数的影响

在 (20) 的单位模数均值中，大素数部分有密度 $\mathbf1_{(m,N)=1}/\varphi(m)$。在双列均值中，两侧大素数模数为 $m,m'$，密度为 $\mathbf1_{(m,m')\mid N}/[m,m']$。它们分别可以换成 $1/m$ 和 $1/(mm')$，总主项系数的绝对误差 $O(L^{-10})$ 以内。

确实，对 $p>y$，单侧换算仅损失 $O(1/p^2+\mathbf1_{p\mid N}/p)$。双侧只在两边都取该素数时有差别，同样用这个界。对每个差异素数求和是 $O(L/y)$，其余素数的绝对欧拉积不超过
$\prod_{y<p\le N}(1+2/p+O(1/p^2)+\mathbf1_{p\mid N}/p)\ll L^2$。小素数部分的绝对积只要 $\ell^{O(1)}$，因为四个小因子指标在非空取法时至少付一个 $O(1/p)$。这些比较只用于主项，未假设两边模数原本互素。

在大素数部分，固定 $a$ 如 (23)，对 $q\in I$ 一致有

$$
\sum_{P^-(m)>y}\frac{\mu(m)}m
     \left(1-\frac{2\log(am)}{\log q}\right)_+ k_i(am)
 =\mathbf1_{i=f}\frac{2}{V_y\log q}+O_C(L^{-C})
 \tag{24}
$$

对任意固定 $C$ 成立。用 $\mu\mathbf1_{P^->y}=\mu*\mathbf1_{P^+\le y}$ 卷积。小素数支撑的变量 $v>N^{.05}$ 在倒数权下有任意对数节省，将指数改为 $-1+1/\log y$ 后的欧拉积为 $\ell^{O(1)}$。其余 $v$ 固定时，在另一变量 $u\le N^{.3}$ 上，$k_f=1,k_c=0$，括号是完整一次式。用[莫比乌斯素数定理的两个截断和](C0019-BALANCE.md)，$\sum\mu(u)/u$ 的主项为零，$\sum\mu(u)\log u/u$ 的主项为 $-1$。更大的 $u$ 用部分求和，变差有界。对 $v$ 求和给 $1/V_y$，得到 (24)。

此时主项已经与 $a,b$ 无关。可以把这两个小素数展开补全，绝对欧拉积尾端用给每个入选素数乘 2 并在总量除以 $2^{\lceil\ell^2\rceil}$ 控制。因此每个小素数处化为
$(1-\mathbf1_{p\mid q})(1-\mathbf1_{p^2\mid q})=1-\mathbf1_{p\mid q}$。三种小素数密度分别是

$$
\begin{aligned}
 &V_y,\\
 &\prod_{p\le y}\left(1-\frac{\mathbf1_{p\nmid N}}{p-1}\right)
       =V_y\mathfrak S(N)(1+O(L/y)),\\
 &\prod_{p\le y}\left(1-\frac{2-\mathbf1_{p\mid N}}p\right)
       =V_y^2\mathfrak S(N)(1+O(L/y)).
 \end{aligned} \tag{25}
$$

依次对应普通整数、另一侧为 $G$、另一侧也作 (23)。把 (24) 和 (25) 代入得 (20)、(21)。双列 $f,f$ 的主项是 $4\mathfrak S(N)\int_I dq/(\log q\log(N-q))$，除以 $U$ 给 $4+O(1/L)$。单列给 $\sum_I H=2\int_I dq/\log q+O(NL^{-3})$，减去素数即得 (3)。这一步对权保持原来 $\log q$ 的分母。

## 6　分成单点时发生什么

对 $n\in I$ 且 $\Phi(n)=1$，除 $o(N/L)$ 个整数外 $H(N-n)=0$。证明如下。

令 $q=N-n$，$Z_1=\exp(L^{1/100})$。$q$ 至多含一枚不超过 $Z_1$ 的不同素因子的情形，用 (11) 末行的证明，仅对 $q$ 的这些素数赋权 $1/2$，对 $n$ 仍筛至 $Z$。得到行数上界 $O(N L^{-1-1/200+o(1)})$。若 $q$ 不平方自由，$H$ 已为零。其余情形取两枚这样的小素数 $p,r$。固定其他约数组合 $d$，把 $d,pd,rd,prd$ 四项合看。截断一次式在同一侧时二阶差为零。若跨过平方根，必有一个约数的对数距 $L/2$ 至多 $2L^{1/100}+2$。

最后这一可能性也只占 $o(N/L)$。在 (17) 中把插值目标 $1/b$ 改成 1，保持 $a_*=1/\log 2$、$b=a_*/2$，把 $\theta$ 改成 $\theta_0=\log(a_*)/\log 2$。在 (16) 用 $D=2L^{1/100}$，得到支撑大小

$$
\ll(N/L)L^{a_*-1-\theta_0+\theta_0/100+o(1)}
      =(N/L)L^{-\delta_F+\theta_0/100+o(1)}=o(N/L).
$$

回到第 $j$ 层，参照 $2\mathfrak S(N)/\log q$ 在 $H=0$ 的位置上总和为 $(2b_j(5)+o(1))U$。因为 (3) 保证差的有符号总和为 $o(U)$，其余位置的绝对差和也至少为此量减 $o(U)$。取单点区间得到 (10)。

## 7　核验范围

程序把每枚不同素数的对数当作形式字母，逐项核对 $2\le q\le125000$ 的互补公式、二因子权和奇数层的抵消。另在 $100,224,352,8398,10322,123988,125000$ 的 89461 个中央位置，用真实因子与真实截点判定各层，对数标签代入整数后消分母核对反演代数。对四枚小素数的 20736 个状态和展开项核对 (23) 中的小素数消元。两个精度用有理向外包围检查 (2)、(6)、(17) 的常数。

Lean检查互补置换下的有限和、部分截断代数、指数、四层反演、误差和越线时的有理门槛。(11)–(25) 中的解析估计、大筛与傅里叶论证没有形式化。即使带号表完全由合数组成，(4) 仍允许孤立目标的 $[W,W]$ 很小。要用于逐个排除越线，尚需限制 (6) 所示的同时下偏。
