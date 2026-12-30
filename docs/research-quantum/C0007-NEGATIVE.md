# C0007　哪些合数能造成反射亏损

整理　**Le Cao**　·　[首页](../../README.md) · [总索引](../README.md) · [素数分拆、量子方法与筛法](../contents/research-quantum.md)

2026-12-18 · 第一方向 · [档案](../conjectures/C0007.md) · [合数反射](C0007-COMPOSITE.md) · [跨块读数](C0007-BLOCKS.md) · 本机复核

以下是逐偶数的纸面推导。没有假设两个合数的因子独立。第 1 节复核已有归约，第 2 至 7 节给出新推导，第 8 节记录文献和有限核验。算术部分不使用 RH 或 GRH。只在把 $D_\Lambda$ 换回 $D_\gamma$ 时沿用档案的 RH 前提。没有证明 C0007。

**给其他组的四个结论。**

* 设 $S=S_{35}(M)$，$0<\sigma<3/2-\sqrt2$。对**每个完整可用格**和 $1/L\le\rho\le1$，

$$
\sum_{\substack{n\in B\\P^-(n(M-n))\le M^\rho}}
        |R(n)R(M-n)|\ll_{\beta,\sigma}S|B|\rho^\sigma. \tag{N1}
$$

  允许看到分解后再挑其中任意行。把条件去掉，右侧取 $\rho=1$。还可在同一绝对误差尺度内用分段线性核 (N5) 判号。负端至少须有两个不超过 $V$ 的不同素因子。除去可控的行，所有这些底数的积必须超过 $U$。
* 当 $\beta<1/12$ 且 $v\to\infty,\ v\le C\log L/\log\log L$，式 (N13a) 给出 $P^-(n(M-n))\le M^{1/v}$ 这批行的**负偏差主项**。它小于封顶损失所需的尺度。证明依赖两个混合项与双辅助项的一次偏差相消。
* 按 §6.2 的幂次段在两端分别指定两枚、三枚素因子，令每端指定乘积越过 $U$ 且所有真子积留在其下。即使允许其余因子任意，按指定组合计次的反射和在每个完整格都有**负主项**。两端都指定两枚时有正主项。两类绝对质量均 $\gg_\beta S|B|$，见 (N16)–(N18)。因而负积本身相当多，要估计的是净额。
* 如有固定幅度越界，在 $K\le d<2K$、$K=\lfloor\sqrt J\rfloor$ 取块间隔，必有 $\gg KH$ 个**实际整数差** $h\asymp M^{3/4}$ 具备 (N23) 的两格共同异常。$70\mid h$，若 $3\nmid M$ 还可要求 $210\mid h$。其中可只计两对都为负积的贡献，再扣两对都为正积的贡献。第 7 节另给保留全部符号的版本，所需上界仍缺。

## 1. 独立复核式 (19)–(24)

沿用[原文](C0007-COMPOSITE.md)记号。$M$ 固定为充分大偶数，$L=\log M$，$m=M-n$，中段 $I=[\lceil M/4\rceil,\lfloor3M/4\rfloor]$ 长 $N$，块长 $H=\lfloor\sqrt M\rfloor$，完整块数 $J=\lfloor N/H\rfloor$。格 $B=B_{j,a}$ 按模 35 切出，只用 $(a(M-a),35)=1$ 的格。$B^\circ$ 为其中奇位置，是模 70 的单个互素类，反射后仍然如此。记 $c=70/24$，$\tau=23/12$，$\vartheta(n)=\mathbf1_{\mathbb P}(n)\log n$。

固定 $0<\beta<1/6$，$U=\lfloor M^{\beta/2}\rfloor$，$V=\lfloor M^\beta\rfloor$。令

$$
G_x^0(n)=\sum_{\substack{q\le x\\(q,70)=1}}\frac{\mu(q)c_q(n)}{\varphi(q)},
 \qquad A(x)=G_x^0(1),\qquad
 \lambda(n)=\frac{c^{-1}\log n-A(U)}{A(V)-A(U)}.
$$

在模 70 互素位置 $P(n)=c[(1-\lambda(n))G_U^0(n)+\lambda(n)G_V^0(n)]$，其他位置置零。$R=P-\vartheta$，$T_B=\sum_B R(n)R(m)$，$G_B=\sum_B\vartheta(n)\vartheta(m)$。

**系数和端点。** 对平方自由 $q$，$W_q=\mu(q)c_q/\varphi(q)$ 在每个 $p\mid q$ 上的局部因子为 $-1$（命中）或 $1/(p-1)$（未命中）。素数 $n>V$ 处确有 $P(n)=\log n$。由第 2 节的调和和，

$$
A(x)=c^{-1}\log x+C_{70}+O(x^{-1/4}),\qquad
 \lambda(n)=\lambda_*+O_\beta(L^{-1}),\quad \lambda_*=\frac2\beta-1.
$$

每个完整块和反射段分别冻结系数，变动 $O_\beta(H/(ML))$。冻结后去掉 $c$ 的权为 $\sum_{q\le V} t_q W_q$，其中与 70 不互素的分母取零。由 $c_q(n)=\sum_{d\mid(q,n)}d\mu(q/d)$，其约数系数恰为

$$
a_d=\frac{\mu(d)d}{\varphi(d)}
     \sum_{(j,d)=1,\ dj\le V}\frac{\mu^2(j)t_{dj}}{\varphi(j)}
     \ll_\beta L^2.
$$

于是 $P,G_x^0,R\ll M^{o(1)}$（此处 $x\le V$）。冻结和末块的乘积费用共 $O(HM^{o(1)})$。末块不必有与完整格相同的相对误差。

**短段输入。** [Koukoulopoulos 定理 1.2](https://arxiv.org/pdf/1405.6592#page=3) 直接用真素数对数权，以模数内互素类的最大误差 $E$ 计。取 $Q=70V,\ x\asymp M,\ \theta=\log_x H,\ \epsilon=\min(1/12,1/6-\beta)$。有 $\theta\ge1/6+2\epsilon$，跨过 $1/2$ 两侧的 $\alpha\le1/6$，且 $2\beta<1/3-\epsilon$，故 $Q^2\le H/x^{\alpha+\epsilon}$。三个倍长区间覆盖 $[M/8,M]$，得到 $\int\sum_{q\le Q}E(y,H;q)dy\ll HM/L^K$。把完整块写为 $(s,s+H]$，按 $y\in[s,s+\Delta]$ 平均，$\Delta=H/L^{D+7}$。同一方向各小段不交，每个模数的端点费用 $O((\Delta/q+1)L)$，故两方向分别有

$$
L^2\left(\frac{HM}{\Delta L^K}+\frac MH(\Delta L^2+VL)\right)
 \ll M/L^D,\qquad K=2D+12.
$$

这里允许对每格取绝对值，取 $D>0$ 任意固定。反射段的起点为 $M-s-H-1$，无需与原块对齐。

**两个混合项。** 对 $\vartheta(n)P(m)$，$d\mid m$ 与 $n\in B^\circ$ 合成模 $70d$ 的一类。$(d,M)>1$ 时命中的真素数只能整除 $d$，与中段矛盾。否则主项为 $H/(24\varphi(d))$。换为 $m$ 作素数时同样成立，但要用另一张冻结表。将约数合回 $q$，局部值是 $p\mid M$ 时 $1/(p-1)$，否则 $-1/(p-1)^2$，故主项均为 $cH\sum t_qs_q/24$，其中 $s_q=\mu^2(q)c_q(M)/\varphi(q)^2$。

**双辅助项。** $d\mid n,e\mid m$ 相容当且仅当 $(d,e)\mid M$。此时计数为 $|B^\circ|/[d,e]+O(1)$，方括号表示最小公倍数。全部取整代价 $O_\beta((M/H)V^2L^4)$。主密度才可以按完整周期相乘，频率须相等，得到 $c^2|B^\circ|\sum t_qt'_q s_q$。对三项都可用

$$
\sum_{q>U}|s_q|\le U^{-1/2}
 \prod_{p\mid M}(1+\sqrt p/(p-1))
 \prod_{p\nmid M}(1+\sqrt p/(p-1)^2)\ll_\epsilon U^{-1/2}M^\epsilon .
$$

这里取新的 $\epsilon<\beta/4$。用 $cH/24=c^2H/70$ 和 $|B^\circ|=|B|/2+O(1)$，三项都以 $S|B|$ 为主项。$S=(c^2/2)\sum_{(q,70)=1}s_q$。由 $G_B=T_B+\sum_B(\vartheta P'+P\vartheta'-PP')$ 得

$$
G_B=S|B|+T_B+e_B,\qquad \sum_B|e_B|\ll_{\beta,D} M/L^D. \tag{N2}
$$

撇号指反射。没有对 $M$ 平均。素数幂保留在 $R$ 的合数部分。

**常数。** 由 $p=3$ 的 $3/4$ 与 $p\ge11$ 的总扣减 $\le\sum_{j\ge5}(2j)^{-2}\le1/18$，有 $S\ge20825/6912$。还可将全部奇数 $p\ge11$ 改成 $p\equiv\pm1\bmod6$ 两列，扣减至多

$$
\sum_{j\ge2}\big((6j-2)^{-2}+(6j)^{-2}\big)
 \le\frac1{6(10-3)}+\frac1{6(12-3)}=\frac8{189}.
$$

用凸函数在中心单位段的积分上界。于是可取

$$
S_0=\frac{c^2}{2}\frac34\frac{181}{189}=\frac{31675}{10368}>3.05,\qquad
 S\asymp M/\varphi(M)\ll 1+\log L .
$$

后两界由 Euler 因子和 Mertens 定理（在 $L$ 处分开）得到。$u$ 为可用余类数。由[档案式 (5)](../conjectures/C0007.md)、取正部的稳定性，

$$
D_\Lambda=\frac{11(48-2u)}{840}
  +\frac1N\sum_B[-T_B-(S-\tau)|B|]_++o(1).
$$

由 $[x-a]_+\le [x]_+^2/(4a)$，以原来的 $S-\tau>13/12$ 代入确得 $3/13$ 和 $481/420$。若用 $S_0$，则 (24) 中 $V_-$ 的充分上界可增至 $4(S_0-\tau)\cdot37/140=436711/362880$，还可逐目标保留 $S,u$。原 (19)–(24) 未发现影响结论的错误。以上增量只放宽充分条件，不提供该平方和上界。

## 2. 逐行判号及其限度

对 $(n,70)=1$ 令 $w=\prod_{p\mid n,\ p\le V}p$，$A_b(x)=\sum_{j\le x,(j,b)=1}\mu^2(j)/\varphi(j)$，$x<1$ 时取零。把 $q$ 按与 $w$ 的公因数拆开，有

$$
G_X^0(n)=\sum_{d\mid w}\mu(d)A_{70w}(X/d),\qquad X=U,V. \tag{N3}
$$

合数时 $R/c=\lambda G_V^0-(\lambda-1)G_U^0$。这给出任意多个底数的有限判据。幂次只借 $\lambda(n)$ 影响判号，不能再次把同一底数放入子集。

对 $b=70$ 或 $70p$（$p\nmid70$），一致有 $A_b(x)=\varphi(b)(\log x)/b+C_b+O(x^{-1/4})$，$C_b=O(1)$，$x\ge1$。因为相应 Dirichlet 级数除以 $\zeta(1+s)$ 后，局部多项式为

$$
1-X/r\ (r\mid b),\qquad
 1+(X-X^2)/(r(r-1))\ (r\nmid b),\qquad X=r^{-s}.
$$

系数按 $k^{1/3}$ 加权绝对可和，单个额外 $p$ 不破坏一致性。卷回 $1/j$，用调和和与尾部界即得。

* $w=1$ 的合数有 $R=\log n>0$。真素数是零。$w=p$ 时 $G_X^0=A_{70p}(X)-A_{70p}(X/p)$。若 $p\le\sqrt U$，两截点均为 $(\varphi(70p)/(70p))\log p+O(U^{-1/8})$。若 $p>\sqrt U$，两截点分别为同一系数乘 $\log\min(p,X)$ 加 $O(1)$。因 $\lambda>1$ 且有界，均给 $R\gg_\beta\log p>0$（充分大 $M$）。这包括所有与 70 互素的半素数及合数素数幂，其至少一个底数大于 $V$ 或只有一个底数。与 70 不互素时 $R=0$。
* $w=pq$ 可在 (N3) 直接取四项。对于任意固定个数的底数，用上述调和和（有限个额外局部因子）可把每个 $A_{70w}(X/d)$ 换为 $\varphi(70w)/(70w)\log_+(X/d)+O_{\omega(w)}(1)$。这里 $\log_+x=\max(0,\log x)$。若 $w\le U$ 且 $\omega(w)\ge2$，所有一次和常数项都消失。离开截点时还有

$$
|R(n)|\ll_{\beta,\omega(w)}(w/U)^{1/4}. \tag{N4}
$$

* 用 $\log_M d=(\log d)/L$，定义

$$
F_x(n)=\sum_{d\mid n}\mu(d)(x-\log_M d)_+,\qquad
  F(n)=\lambda_* F_\beta(n)-(\lambda_*-1)F_{\beta/2}(n).
  \tag{N5}
$$

  若 $\omega(w)$ 有界，$R(n)=L(\varphi(w)/w) F(n)+O_{\beta,\omega(w)}(1)$ 对合数成立。$w=pq$、$a=\log_M p,\ b=\log_M q$ 时

$$
F_x(n)=\min(a,b,x,(a+b-x)_+).
$$

  故 $a,b\le\beta/2$ 且 $a+b>\beta/2$ 时 $F<0$。两者都大于 $\beta/2$ 时，以 $a+b=\beta+(\lambda_*-1)\beta/(2\lambda_*)$ 为分界，下负上正。等号及小值带用 (N3)。对三个或更多底数仍按全部子集计算，不能只看奇偶。例如三枚互异底数都接近 $0.21\beta$ 时，$F_\beta=0,\ F_{\beta/2}=-0.13\beta+o(1)$，故为正。都接近 $0.45\beta$ 时，$F_\beta=-0.35\beta+o(1),\ F_{\beta/2}=0.35\beta+o(1)$，故为负。可按素数定理在相应幂次的倍长段取素数，再乘一个大素数放进中段。这里讨论单端，没有指定反射端。

**有限尺度例外。** $M=65536,\ \beta=4/25$ 时 $U=2,V=5$，只有分母 $1,3$。若 $3\mid n$ 且与 70 互素，$P(n)=c(1-\lambda(n))<0$。第 8 节的实测包含这一情形。因此单底数正号没有免去“充分大”的限制。

## 3. 双端与四端的绝对值上界

以下把[截断变化笔记 §2](../research-diffraction/MULTISCALE.md)中一端为真素数的阶梯积分改为**每端都可含很多素因子**。关键是先在每个小素因子集内部保留 Möbius 符号，再把所得非负上界用中国剩余定理合并。直接把两份单端均值相乘不成立。

取 $k=2,4$。两点用根 $a_i=0,M$，四点用 $0,M,-h,M-h$，写 $n_i=|n-a_i|$。限 $n_i\in I$，四点时 $0<|h|<M/2,\ 70\mid h$。只用一个模 70 的等差段，各端都与 70 互素。长度参数 $Y$ 指包含该段的普通整数区间长度的上界，双端取 $H$，四端取 $M$。允许缩短或为空。定义

$$
\Delta_*=\prod_{i<j}|a_i-a_j|,\quad
 \nu_p=\#\{a_i\bmod p\},\quad
 \mathcal S_k=\prod_{\substack{p>k\\p\nmid70}}(1-1/p)^{-(k-\nu_p)} .
$$

$\mathcal S_2\asymp S$。$\mathcal S_k\ll(1+\log L)^k$，因为 $\Delta_*\le M^{O(1)}$。不把 $p\le k$ 的局部零因子放进上界。

**绝对估计。** 令 $Q(n)=L F(n)$，$Q_c(n)=\mathbf1_{n\ {\rm composite}}Q(n)$。记 $\sum^\circ$ 为上面等差段求和。在任意固定 $0<\sigma<\delta_0=3/2-\sqrt2$ 下，

$$
\begin{aligned}
 \sum^\circ\mathbf1_{P^-(\prod n_i)\le M^\rho}
       \prod_i (|P(n_i)|+|Q(n_i)|)&\ll Y\mathcal S_k\rho^\sigma,
       &&1/L\le\rho\le1,\\
 \sum^\circ\left|\prod_i R(n_i)-\prod_i Q_c(n_i)\right|
       &\ll Y\mathcal S_k L^{-\sigma}. &&
\end{aligned} \tag{N6}
$$

常数允许依赖 $\beta,\sigma$。单端 $P=R$ 只在合数上用。这里 $\rho=1$ 包含全部。证明分三步，给出细节以便核查短格内四舍五入与共享底数的费用。

### 3.1 单独列出能同时命中不同位置的素数

置 $b_i=\prod_{p\mid (n_i,\Delta_*)}p,\ b=[b_1,\ldots,b_k]$，$r_i=\operatorname{rad}(n_i)/b_i$。$r_i$ 两两互素，且都与 $\Delta_*$ 互素。固定小常数 $a>0$ 使

$$
8a<\beta/2,\qquad k(\beta+4a)+4a<\log_M Y
$$

对充分大 $M$ 成立。可统一对两种 $k$ 选取。若 $b>M^a$，每个可能的 $b\mid\Delta_*$ 及其分配至多给出 $O(Y/b+1)$ 个位置。共有 $M^{o(1)}$ 种分配，所有截断和均为 $M^{o(1)}$，这部分有固定幂次节省。其余固定 $b_i$，不相容者直接计零。

还允许在每个 $r_i$ 上指定一个因子 $e_i$，为 1 或一枚 $\le M^a$ 的素数，置 $r_i'=r_i/e_i$。令 $d_i\mid r_i'$，$d_i$ 平方自由，$d_i\le M^{\beta+2a}$。若还要求每个 $r_i'$ 中所有 $\le\exp Z_i$ 的素数都整除 $d_i$，$1\le Z_i\le L$，则位置数至多

$$
C\,\frac{Y\mathcal S_k}{b}
 \left(\frac b{\varphi(b)}\right)^k
 \prod_{i=1}^k\frac{J_0(e_i)^k J_0(d_i)^k}{e_i d_i Z_i},
 \qquad J_0(d)=d/\varphi(d). \tag{N7}
$$

这里及以下只对实际可行的约数使用计数，再在非负数值和中放宽互素条件。

事实上指定整除后模数为 $70b\prod_i e_i d_i$。剩余参数区间的预算 $Y/(70b\prod_i e_i d_i)\gg M^{3a}$。对未指定素数 $p>k,\ p\nmid70$，筛去 $Z_i\ge\log p$ 的根。若 $p\mid\Delta_*$ 也照筛，因为所有对应的 $b_i$ 已固定。最多 $k$ 个根，相对各端独立局部积 $(1-1/p)^{\#\{i:Z_i\ge\log p\}}$ 的上界损失至多 $(1-1/p)^{-(k-\nu_p)}$。指定模数中的素数直接跳过，支付上式 $J_0^k$。将筛限先截至 $M^{a/4}$，用 [Ford 讲义定理 3.6](https://ford126.web.illinois.edu/sieve2023.pdf#page=38) 上筛，水平 $M^a$。局部密度 $\le\min(k/p,1-1/(k+1))$ 满足该书 $(\Omega)$，取整余项 $\ll\sum_{d\le M^a} k^{\omega(d)}\ll M^a L^{k-1}$ 可吸收。Mertens 乘积给各端 $1/Z_i$，截短至 $\min(Z_i,aL/4)$ 只损固定常数。这样得到 (N7)，并未把完整周期当作等差段。

### 3.2 保存内部抵消的非负上界

记 $m_x(r)=\sum_{d\mid r,d\le x}\mu(d)$。取 $M^{\beta/2-3a}\le x\le M^\beta$，$1\le W\le L$，$r$ 平方自由。在 $P^-(r)>e^W$ 下，$|m_x(r)|$ 有形如

$$
\sum_{d,Z} A_{d,Z}\mathbf1_{d\mid r}\,
 \mathbf1_{\{p\mid r,\ p\le e^Z\ \Rightarrow\ p\mid d\}},\qquad A_{d,Z}\ge0
$$

的上界。各项 $d\le M^{\beta+2a}$，$W\le Z\le L$，且对任意 $\sigma'<\delta_0$ 为正有

$$
\sum_{d,Z} A_{d,Z}\frac{J_0(d)^k}{dZ}
 \ll\frac1W(W/L)^{\sigma'}. \tag{N8}
$$

这个和称为上界的费用。由 (N7)，各端上界可以相乘，费用相乘后另付 (N7) 中的公共部分。若只需 $O(1/W)$ 且 $L/W$ 有界，直接用所有 $d\le M^\beta$、$P^-(d)>e^W$，$Z=W$，由
$\prod_{e^W<p\le M}(1+J_0(p)^k/p)\ll L/W$ 得证，此时连 $x$ 的下限也可去掉。

设 $D=L/W$ 充分大，取 $Z=aL/(100(1+\log D))>W$，令 $t$ 为 $r$ 在 $(e^W,e^Z]$ 中所有素因子之积。

* 若 $t>M^a$，按递增次序乘入其底数，取首次越界的 $h$，则 $M^a<h\le M^{2a}$。放宽到所有这样的 $h$，并以 $e\mid r,\ e\le x$ 上界约数和。列出 $d=[h,e]$，筛到 $W$。按 $e$ 是否与 $h$ 共用素因子，有费用

$$
\ll\frac{D}{W}\sum_{h>M^a}\frac{J_0(h)^k 2^{\omega(h)}}h
   \ll\frac{D}{W}e^{-aL/Z}(Z/W)^2.
$$

  $h$ 仅用该素数段。末步乘 $h^{1/Z}$，用 $\sum_{p\le e^Z}(p^{1/Z}-1)/p\ll1$。
* 若 $t\le M^a$，列出 $d=tv$，$v\le x,\ P^-(v)>e^Z$，筛到 $Z$，系数为 $|U_t(\log(x/v))|$，其中

$$
U_t(s)=\sum_{h\mid t,\ \log h\le s}\mu(h).
$$

  这一步来自先求 $h$ 的和再取绝对值。$t=1$ 的费用 $\ll L/Z^2$。若 $t>1$，支撑在 $[0,\log t]$，故 $v\ge x/t\ge M^{\beta/2-4a}$。在每段常值区间对 $v$ 上筛，水平 $M^a$，禁去 $\le e^Z$ 的零类。任意子段长 $l$ 的上界为 $O(l/Z+M^a)$，且 $J_0(v)^k\ll1$。分部求和后

$$
\sum_{P^-(v)>e^Z}\frac{J_0(v)^k}v |U_t(\log(x/v))|
  \ll \frac1Z\int |U_t(s)|\,ds+
        M^{-\beta/2+5a}4^{\omega(t)} .
$$

  闭开端均可，单点同计。误差乘 $J_0(t)^k/t$ 求和只损固定对数幂。

为计算主费用，用

$$
\sum_{\substack{t>1\ {\rm sf}\\p\mid t\Rightarrow e^W<p\le e^Z}}
 \frac{J_0(t)^k}t\int |U_t(s)|\,ds
 \ll (WZ)^{1/2}(Z/W)^{\sqrt2}. \tag{N9}
$$

这里 sf 指平方自由。给出与[原阶梯引理](../research-diffraction/MULTISCALE.md)衔接的证明。取 $\lambda=1/\sqrt2$。对 $t>1$，$i\xi\widehat U_t(\xi)=\prod_{p\mid t}(1-p^{-i\xi})$。Plancherel 后按 $\lambda^{\omega(t)}J_0(t)^k/t$ 加权，平方积分之和是

$$
\frac1{2\pi}\int_{\mathbb R}\frac{P(\xi)-1}{\xi^2}d\xi,\quad
 P(\xi)=\prod_{e^W<p\le e^Z}\left(1+\lambda\frac{J_0(p)^k}p|1-p^{-i\xi}|^2\right).
$$

在 $x=|\xi|\le1/Z$，$P-1\ll x^2Z^2$。中段 $1/Z<x\le1/W$，$P\ll(xZ)^{2\lambda}$。高段 $x>1/W$，$P\ll(Z/W)^{2\lambda}(2+x)^{\lambda/2}$。中段把 $p\le e^{1/x}$ 用二次界，其余用余弦和。具体地，从 $T=\max(W,1/x,2,(2+x)^{1/4})$ 到 $Z$，由素数定理的经典对数余项与分部求和，$\sum\cos(x\log p)/p=\int_T^Z\cos(xv)dv/v+O((1+x)T^{-6})=O(1)$（非空时）。$1/x$ 以上、$T$ 以下的余弦按 $-1$ 下界，至多另损 $\frac14\log(2+x)+O(1)$。$J_0(p)^k=1+O_k(1/p)$ 不改变指数。积分得 $\ll W(Z/W)^{2\lambda}$。相反权的支撑质量至多
$\sum \lambda^{-\omega(t)}J_0(t)^k(\log t)/t\ll Z(Z/W)^{1/\lambda}$。Cauchy 即得 (N9)。

于是 $t>1$ 主费用为 $O(W^{-1}(W/Z)^{\delta_0})$，小于 (N8) 的右端。$t=1$ 和大 $t$ 的费用也满足 (N8)。这里余量来自 $\sigma'<\delta_0$。这一证明只需一变量素数定理，不需要对 $\mu$ 在两条线性式上的平均作假设。

### 3.3 从阶梯到两档 Ramanujan 和

先考虑 $T_x(n)=\sum_{d\mid n}\mu(d)\log_+(x/d)$，$x=M^{\beta/2}$ 或 $M^\beta$。为减少记号，本段用单端费用，合并时始终用 (N7)。

1. 若 $b_i=1$ 且最小底数 $p\le M^a$，以 $p=e_i$ 提出，精确有

$$
T_x(n_i)=\int_{x/p}^x m_s(r_i')\,ds/s .
$$

   对 $W<\log p\le2W$，$W=1,2,4,\ldots$，保留 $P^-(r_i')>e^W$。按 (N8) 及 $\sum J_0(p)^k/p\ll1$，一层费用 $\ll(W/L)^{\sigma'}$，因为积分长至多 $2W$。几何求和得总费用 $O(1)$，限 $p\le M^\rho$ 时为 $O(\rho^{\sigma'})$。若 $p>M^a$，直接用 $L\sum_{d\mid r_i,d\le x}1$ 和 $W=aL$ 的粗界，得 $O_a(1)$。$p=2$ 已排除。
2. 对 $b_i>1$，选一枚 $p\mid b_i$，展开其余指定底数，得到

$$
T_x(n_i)=\sum_{e\mid b_i/p}\mu(e)
          \int_{x/(ep)}^{x/e}m_s(r_i)\,ds/s.
$$

   取 $W=1$，费用 $\ll 2^{\omega(b_i)}(\log b_i)L^{-\sigma'}$。固定 $b>1$ 时至少一端获此节省。把 $b_i$ 的分配、$J_0(b)^k$ 和全部对数费用相加，只损 $(1+\log L)^{O_k(1)}$。确实，对每个固定 $C$，

$$
\sum_{b\mid\operatorname{rad}\Delta_*} \frac{C^{\omega(b)}(1+\log b)^k}b
   \ll_{k,C} (1+\log L)^{O_{k,C}(1)}. \tag{N10}
$$

   用 $(1+\log b)^k\ll_k(1+\log L)^k b^{1/\log L}$，在 $L$ 处分开 Euler 积。$p>L$ 的素因子只有 $O(L/\log L)$ 枚，每项增量 $O_C(1/L)$。这避免了对共用小底数错误地支付 $1/p^2$。
3. 对 $M^{\beta/2-2a}\le x'\le M^\beta$，单独一项 $|m_{x'}(n_i)|$ 总可按 $e\mid b_i$ 展成 $|m_{x'/e}(r_i)|$ 的和。取 $W=1$，费用 $\ll2^{\omega(b_i)}L^{-\sigma'}$。若若干端用这种阶梯，其余端用 $T_x$，只要有一端是阶梯，即有总界 $O(Y\mathcal S_k L^{-\sigma'}(1+\log L)^{O_k(1)})$。积分参数允许各端不同。所有上界均非负，可先对每个标签和每个截点应用后再积分。

最后给出从 $G_x^0$ 到 $T_x$ 的误差细节，避免把有跳跃的分母硬窗直接当成光滑权。对 $(n,70)=1$，令 $b_n(j)$ 为上文局部多项式的乘法系数，取 $b=70n$。逐素数相乘给

$$
G_x^0(n)=\sum_j b_n(j)\sum_{d\mid n}\mu(d) A_{\rm harm}(x/(jd)),
 \quad A_{\rm harm}(y)=\sum_{l\le y}1/l,\quad
 \sum_j b_n(j)=\varphi(n)/(cn).
$$

设 $K=\exp((\log L)^3)$。有 $\sum_{j\le K}\sup_n|b_n(j)|\ll\log K$，由局部绝对上界 $1+1/p+1/(p(p-1))$ 即得。又有 $\sup_n\sum_{j>K}|b_n(j)|\ll_A L^{-A}$，证明同 (N10)，对 $p\nmid70n$ 的局部绝对积在 Rankin 权 $j^{1/\log L}$ 下仍有界。

在 $y\ge L^{100}$ 把 $A_{\rm harm}(y)-\log_+y$ 换成 Euler 常数，其余保留。新差函数在 $y<1$ 为零，总变差 $\ll\log L$，因而对 $j\le K$，求和后只需总变差这么大的阶梯组合，截点在 $[x/(KL^{100}),x]$。再用积分把 $T_{x/j}$ 换成 $T_x$，每个 $j$ 另付 $\log K$ 倍阶梯费用。这里优先对 $j$ 取系数上确界，逐个截点固定后才用上一步。舍去的尾和及调和误差逐行至多
$O(L^{-90}\sum_{d\mid n,d\le V}1)$。在乘积中这些误差可以直接支付。事实上

$$
\sum^\circ\prod_i\sum_{d\mid n_i,d\le V}1\ll
 Y L^k(1+\log L)^{O_k(1)}+O(V^k).
$$

按 CRT，每个素数处若不整除 $\Delta_*$，只可选一端，允许高次幂的密度因子 $\le1+k/(p-1)$。其余素数代价 $1+O_k(1/p)$，同 (N10)。其余原函数以 $O(L^2)$ 倍约数和控制即可。

综上可将每端 $cG_x^0(n_i)$ 在乘积绝对误差 $O(Y\mathcal S_k L^{-\sigma})$ 内换成 $(\varphi(n_i)/n_i)T_x(n_i)$，其中 $\sigma<\sigma'<\delta_0$。在最小底数 $\le L^3$ 部分用前两步，其他位置 $1-\varphi(n_i)/n_i\ll L^{-2}$。因此可删掉这个因子，$\lambda(n_i)$ 也可换成 $\lambda_*$。乘回合数指示只会缩小绝对误差。由 $T_{M^x}=LF_x$，证得 (N6) 和 (N1)。

## 4. 删行以后，负端还需要哪些底数

设 $0<\sigma<\delta_0$。对完整可用格，以 $O_{\beta,\sigma}(S|B|L^{-\sigma})$ 为**绝对**误差，可去掉与 $M$ 不互素或非平方自由的任一端。前者见 (N10) 及其后的阶梯转移。后者中 $p\le L^{100}$ 的重复底数已由 (N1) 处理，使用稍大的指数。$L^{100}<p\le M^a$ 时在 §3.3 最后的粗约数积上额外要求 $p^2\mid n_i$，局部因子 $\ll_k p^{-2}$，因为
$\sum_{j\ge2}(j+1)^k p^{-j}\ll_k p^{-2}$。故加上 $L^{2k}$ 的权仍够，取整至多 $M^a V^k$ 乘对数幂。对 $p>M^a$，按 $p\asymp D$，数 $p^2 v\in I$ 在给定普通段内的次数。先定 $p$ 或先定 $v\ll M/D^2$，上界分别为 $O(Y/D+D)$、$O(Y/D+M/D^2)$。两者取小，第二项至多 $M^{1/3}$，乘 $M^{o(1)}$ 仍有幂次节省。四点版本同证，删去与 $\Delta_*$ 不互素的任一端。

因此在此误差内，负乘积只须考虑平方自由合数，且 $F(n)F(m)<0$。确切地，

$$
\sum^\circ \left|[-R(n)R(m)]_+ -
 \mathbf1_{\mathcal A}L^2[-F(n)F(m)]_+\right|\ll S|B|L^{-\sigma}, \tag{N11}
$$

其中 $\mathcal A$ 要求两端均为合数、$nm$ 平方自由且与 $M$ 互素。正部及带符号版本也成立。$F$ 的负端必须有至少两枚不同的 $\le V$ 底数且其全积 $>U$。若全积 $\le U$，所有子集在两个截点都展开完，二阶及以上差分消去一次函数。若另限该端只有两枚 $\le V$ 底数，则其中至少一枚 $>M^{\beta/4}$。底数更多时不能照用这个最后的数值。

在 (N11) 中再要求 $P^-(nm)>M^\rho$ 只增加 $O(S|B|\rho^\sigma)$。剩余每端 $\Omega<1/\rho$，故也得到按重数的尾估计。若要把 $S$ 一并吸收，可取 $\rho=L^{-\epsilon}$，$0<\epsilon<1$，再以稍小指数记账。末块付总额 $O(HM^{o(1)})$ 即够。以上删除允许逐行选择。下一节的更小误差只允许先按格合并。

## 5. 有符号删区，两个一次偏差相消

记 $z=M^{1/v}$，$v$ 充分大且 $v\le C\log L$，$C$ 任意固定。置

$$
\Pi_z=\prod_{p\le z,\ p\nmid70}p,\quad D_z=\varphi(\Pi_z)/\Pi_z,\quad
 \alpha_X=D_z\sum_{s\mid\Pi_z,\ s\le X}\frac1{\varphi(s)},\quad
 A_i^z=(1-\lambda_i)\alpha_U+\lambda_i\alpha_V.
$$

$\lambda_i$ 是该格第 $i$ 端的冻结值。$A_i^z$ 随格变。令 $T_B(z)$ 只保留 $P^-(nm)>z$ 的行。任给 $0<d_0<1/6-\beta$ 和 $D>0$，有

$$
\sum_B\left|T_B(z)-T_B-S|B|(1-A_1^z)(1-A_2^z)\right|
 \ll S M e^{-d_0 v\log v}+M L^{-D}. \tag{N12}
$$

末格可任取段内冻结值。特别地，任给 $0<d_1<\min(\beta,1/6-\beta)$，

$$
\sum_B |T_B(z)-T_B|\ll S M e^{-d_1 v\log v}+ML^{-D}. \tag{N13}
$$

取 $\beta=1/12$ 即允许一切 $d_1<1/12$。要省任意预定 $D$ 个对数，只需 $v=C_D\log L/\log\log L$，$C_D$ 足够大。若 $v$ 固定，第一项须保留。这里 $v$ 与可用余类数 $u$ 无关。

**证明。** 在 (N2) 的两项混合和及双辅助和中也加入相同的两端粗糙限制。真配对不变。在保留位置上只展开 (21) 的 $P^-(d)>z$ 部分，$|a_d|\ll L$，因为 $d/\varphi(d)\le\exp(O(L/z))$。每个约数条件单独对非负计数用筛，保留主项的系数符号。取 $d_0<d'<1/6-\beta$，用 [Ford 定理 3.6](https://ford126.web.illinois.edu/sieve2023.pdf#page=38)，水平 $M^{d'}$。

* 对 $\vartheta(n)P(m)$，若 $(d,M)=1$，基准为 $H/(24\varphi(d))$。筛掉 $p\mid m$ 的局部密度为 $1/(p-1)$（$p\nmid70M$）或 0（$p\mid M$）。筛的余项是模 $70dr$ 的真素数余类误差，$r\mid\Pi_z,\ r\le M^{d'}$。每个实际 $dr$ 的分法唯一。因为 $\beta+d'<1/6$，§1 对全部格的费用仍可省任意次对数。另一项方向交换。
* 对 $P(n)P(m)$，基准为相容时的 $|B^\circ|/[d,e]$。局部禁类密度为 $(2-\mathbf1_{p\mid M})/p$。总取整费 $\ll(M/H)V^2 M^{d'}L^{O(1)}$，因 $2\beta+d'<1/2$ 可吸收。两种密度都满足上筛和下筛的维数条件，$p\mid70$ 取 0。
* 筛的相对误差是 $\exp(-d'v\log v+o(v\log v))$。只在这里取约数系数的绝对值。记 $S_z=(c^2/2)\prod_{p\le z,\ p\nmid70}(1+s_p)$。两个剩余密度分别为 $D_z(2S_z/c^2)$ 和 $D_z^2(2S_z/c^2)$。$LD_z\ll v$。混合项的粗糙约数调和和 $\ll v$，双辅助项按 $1/[d,e]$ 计的调和和 $\ll v^3$，由 $\prod_{z<p\le V}(1+3/p)\ll v^3$。故损失仅为 $v$ 的固定幂，可用 $d'-d_0$ 吸收。先对含全部小因子的约数和取绝对值则没有这个推论。

现在合回原分母。一个分母唯一写成 $sq$，$s\mid\Pi_z,\ P^-(q)>z$。粗糙位置上 $W_s=1/\varphi(s)$，去掉 $c$ 后 $W_q$ 的系数为 $b_i(q)=\sum_{s\mid\Pi_z}t_{i,sq}/\varphi(s)$。$D_z b_i(1)=A_i^z$，$D_z|b_i(q)|\ll1$。CRT 下大素数各局部平均仍如 §1。因此两个混合主项为 $S_z|B| A_i^z$，双辅助主项为 $S_z|B| A_1^z A_2^z$，以上都已略去 $q>1$ 的项及取整。其余大分母所付相对代价至多

$$
\sum_{q>1,\ P^-(q)>z}|s_q|
 \le\exp\left(O\left(\sum_{p>z,\ p\mid M}p^{-1}+\sum_{j>z} j^{-2}\right)\right)-1
 \ll L/z.
$$

这也允许 $S_z$ 换成 $S$。由于 $v\le C\log L$，该项可吸收。按 $1+1-1$ 与 (N2) 相减，留下的恰是 (N12) 中的**乘积**。

最后 $\alpha_X$ 是以 $1/\varphi(s)$ 归一的截断质量。令 $t=\log v/\log z$，则

$$
1-\alpha_X\le X^{-t}\prod_{p\mid\Pi_z}\left(1+\frac{p^t-1}p\right)
 \le X^{-t}e^{O(v)}.
$$

末步用 $p^t-1\le(v-1)\log p/\log z$ 和 $\sum_{p\le z}(\log p)/p\ll\log z$。故 $|1-A_i^z|\ll_\beta\exp(-(\beta/2)v\log v+O(v))$。两端相乘给 (N13)。没有假设被删的正、负质量分别这么小。

### 5.1 被删部分的主项确实为负

还可以反向利用 (N12)。固定 $0<\beta<1/12$，让 $v\to\infty$ 且 $v\le C\log L/\log\log L$，令 $b_X=1-\alpha_X$。有

$$
b_U=\exp(-(\beta/2+o(1))v\log v),\qquad b_V=o(b_U).
$$

上界已证。下界只用一个**有限乘积测度**。按概率 $D_z/\varphi(s)$ 取 $s\mid\Pi_z$，则 $p\mid s$ 的概率是 $1/p$，且各素数的选择独立。这里的独立性是辅助系数的精确因式分解，未用于真实整数的反射关系。

令 $\delta=1/\log v$，只在 $z^{1-\delta}<p\le z$ 要求恰好取
$r=\lfloor \beta v/(2(1-\delta))\rfloor+1$ 枚素数。其他素数任意，这已使 $s>U$。该段 $H_1=\sum 1/(p-1)\asymp\delta$，由 Mertens 误差 $O(1/\log z)$ 一致得到。所有未取的基准乘积 $\prod(1-1/p)$ 有绝对正下界。$r$ 次基本对称和至少为

$$
\frac{H_1^r}{r!}
 \left(1-\binom r2\,\frac{\max 1/(p-1)}{H_1}\right),
$$

因为有序取样中任意重复可按一对相等的位置上界。括号为 $1-o(1)$，从而下界为 $\exp(-(\beta/2+o(1))v\log v)$。

于是 $1-A_i^z=-(\lambda_*-1+o(1))b_U$，对所有格一致。选 $\beta<d_0<1/6-\beta$，再取 $D>C\beta+2$，得到

$$
\boxed{\displaystyle
 \sum_B\left|
 \sum_{\substack{n\in B\\P^-(nm)\le z}}R(n)R(m)
       +(\lambda_*-1)^2 b_U^2 S|B|\right|
   =o(S M b_U^2).} \tag{N13a}
$$

即除总长度 $o(M)$ 的格外，该批行的净贡献为负。若先固定充分大的 $v$ 再令 $M\to\infty$，上述相对误差的上极限随 $v\to\infty$ 趋零。对单个固定 $v$ 不声称相对误差随 $M$ 趋零。$b_U^2$ 比原封顶差距的相对尺度小，故这个负偏差本身不足以造成固定幅度的整体越界。$\beta\ge1/12$ 时现有筛误差不足以由 (N12) 这样判号。

## 6. 在指定的真实合数子族上算出相反主项

这节不从 $G_B$ 反推。所有位置都先由一个真约数保证为合数。可在同一完整格上得到正、负两个方向的主项。

### 6.1 约数条件下的局部乘积

沿用 §3 两点或四点及长度预算 $Y$。固定一个模 70 类，只保留各端皆与 70 互素的普通区间内位置，个数记 $J_*$。固定 $\eta>0$。在第 $i$ 端指定 $d_i\mid n_i$，$d_i>1$ 平方自由，素因子 $>M^\eta$，$d_i\le M^{\gamma_i}$，$d_i$ 两两互素且与 $\Delta_*$ 互素。要求

$$
k\beta+\sum_i\gamma_i<\liminf\log_M Y.
$$

对每个 $f\mid d_i$，要求 $\log_M f$ 与 $\beta/2,\beta$ 的距离均 $\ge\eta$。令

$$
t(f)=\begin{cases}1&f\le U,\\\lambda_*& U<f\le V,\\0& f>V,\end{cases}
 \qquad \kappa(d)=\sum_{f\mid d}\mu(f)t(f),\qquad
 \mathfrak C_k=\prod_{p\nmid70}\frac{1-\nu_p/p}{(1-1/p)^k}. \tag{N14}
$$

$\mathfrak C_2=2S/c^2$，$\mathfrak C_4$ 允许为零，且 $0\le\mathfrak C_k\ll\mathcal S_k$。允许用任意模至多 1 的系数 $v(\mathbf d)$ 对指定组合求和。则

$$
\sum_{\mathbf d}v(\mathbf d)
 \sum_{\substack{n\ {\rm 在该段该类}\\d_i\mid n_i\ \forall i}}\prod_i R(n_i)
 =J_* c^k\mathfrak C_k
 \sum_{\mathbf d}v(\mathbf d)\prod_i\frac{\kappa(d_i)}{d_i}
 +O_{\beta,\eta,\boldsymbol\gamma}(Y\mathcal S_k/L). \tag{N15}
$$

若某端 $d_i\le M^{\beta/2-\eta}$，主项为零。整除条件都是真的，但同一行可命中多个组合。误差已覆盖全部组合，不能再给每一行乘任意符号。

**证明。** 每一端的可选约数个数被 $2^{1/\eta}$ 控制。用 (N6) 证明中对两种 $G_x^0$ 的绝对乘积上界，逐端将 $\lambda(n_i)$ 换为 $\lambda_*$，误差如 (N15)。若保留原系数，亦可在下一步按子段分部求和。指定后 $R=P$。展开 $k$ 个约数和，CRT 取整总费
$O(M^{k\beta+\sum_i\gamma_i}L^{2k})$，可吸收。主密度为 $1/\prod d_i$ 乘给定同余条件后的局部平均。

对未指定的素数 $p$，给定选入 $p$ 的端点集合 $A$，局部平均是

$$
m_p(A)=\frac1p\sum_{x\bmod p}
       \prod_{i\in A}\frac{1-p\mathbf1_{x=a_i\bmod p}}{p-1}.
$$

空集给 1，单点给零。若 $|A|\ge2$，在 $p\nmid\Delta_*$ 时不同根互斥，故 $|m_p(A)|\ll_k p^{-|A|}$，一般也有 $\ll_k 1/p$。若未指定素数的并积超过 $M^{\eta/2}$，全部绝对费用至多

$$
\ll M^{-\eta/4}\prod_{p\mid\Delta_*}(1+C_k/\sqrt p)
      \prod_{p\nmid\Delta_*}(1+C_k/p^{3/2})=M^{-\eta/4+o(1)}.
$$

指定素数 $p\mid d_i$ 的根已固定，第 $i$ 端选入它给 $-1$，其余端选入它各给 $1/(p-1)$。后者只要出现一次就有 $O_{\eta,k}(M^{-\eta})$ 的局部损失，指定素数总个数有界。其余项中，未指定并积不超过 $M^{\eta/2}$ 时不会移动任何 $t(f)$ 的档位。因此指定部分正好给 $\prod_i\kappa(d_i)$。把未指定部分补全，逐素数合并为

$$
\sum_{A\subseteq[1,k]}m_p(A)=
 \frac1p\sum_{x\bmod p}\prod_i \frac p{p-1}\mathbf1_{x\ne a_i\bmod p}
 =\frac{1-\nu_p/p}{(1-1/p)^k}.
$$

补入指定素数处的这个因子只损 $O_{\eta,k}(M^{-\eta})$ 的相对量。即使另有局部零因子也无需除以它。最后 $\sum_{\mathbf d}1/\prod d_i\ll_{\eta,k}1$，由有限幂次区间内的素数倒数和。证毕。

### 6.2 一族负相关和一族正相关

选 $0<\epsilon<\min(\beta/40,(1/2-3\beta)/8)$，记 $b_0=\beta/2$。对 $j=2,3$，令 $\mathcal D_j$ 为从素数段

$$
M^{(b_0+\epsilon)/j}<p\le M^{(b_0+2\epsilon)/j}
$$

中取 $j$ 枚不同素数的乘积。令 $D_j(t)=\sum_{d\in\mathcal D_j,d\mid t}1$，这里只在本节用这个计数。所有真子积都 $<U$ 且有固定指数余量，全集在 $(U,V]$。因而

$$
\kappa(d)=(-1)^j(\lambda_*-1),\qquad
 \sum_{d\in\mathcal D_j}1/d=m_j+O_\beta(1/L),\quad
 m_j=\frac1{j!}\left(\log\frac{b_0+2\epsilon}{b_0+\epsilon}\right)^j .
$$

上式常数也允许依赖 $\epsilon$。一个指定素数若整除 $\Delta_*$，去掉对应行只损 $O(Y M^{-\eta+o(1)})$，因为这样的素数个数有界，每个占 $O(Y/p+1)$ 行，每行 $M^{o(1)}$。不同端重合的指定素数必整除 $\Delta_*$。主项中的重复底数和排除底数同样只损固定幂次。

取 $k=2$，则 $2\beta+2(b_0+2\epsilon)<1/2$。对每个完整可用格及 $i,j\in\{2,3\}$，

$$
\boxed{\displaystyle
 \sum_{n\in B}D_i(n)D_j(m)R(n)R(m)=
 S|B|\big((-1)^{i+j}(\lambda_*-1)^2m_i m_j+O_{\beta,\epsilon}(1/L)\big).} \tag{N16}
$$

这里用了 $J_*=|B^\circ|$。$D_iD_j$ 有只依赖参数的常数上界。先用 $i=2,j=3$，再用 $i=j=2$，由 (N1) 得

$$
\sum_{n\in B}[-R(n)R(m)]_+\asymp_{\beta} S|B|,\qquad
 \sum_{n\in B}[R(n)R(m)]_+\asymp_{\beta} S|B|. \tag{N17}
$$

这两式可以固定一种只依赖 $\beta$ 的 $\epsilon$。净负量是真实存在的指定组合加权量。**没有**声称 (N16) 的每一行皆同号，亦没有把重叠组合当成互不相交的行。若把 (N17) 左式直接用作格子亏损，连已知 $T_B$ 接近零的情形都可能严重高估。

还有一个计数后果。先固定足够小的 $\rho>0$，按 (N1) 删去小底数，再按 §4 删去重复底数。余下每端 $|P(n)|\ll_{\beta,\rho}L$，由 (N3) 和 $\omega(w)\le1/\rho$ 得到。因此每个完整格内，两种符号各有 $\gg_\beta S|B|/L^2$ 个不同位置，甚至可限于上述各自的指定族。可进一步要求 $|R(n)R(m)|\gg_\beta L^2$，因为双端 $M^\rho$ 粗糙的总位置数由 (N7) 的空标签上筛（或直接筛两根）至多 $O_\rho(S|B|/L^2)$。在使用 (N7) 时已去掉与 $M$ 不互素的行，故 $b=1$。

取 $k=4$，$4\beta+4(b_0+2\epsilon)<1$。对每一实际移位 $0<|h|<M/2,\ 70\mid h$，每端取 $j_i\in\{2,3\}$，

$$
\sum^\circ\prod_{i=1}^4 D_{j_i}(n_i)R(n_i)
 =J_* c^4\mathfrak C_4(\lambda_*-1)^4
      (-1)^{\sum j_i}\prod_i m_{j_i}
      +O_{\beta,\epsilon}(M\mathcal S_4/L). \tag{N18}
$$

例取 $h\asymp M^{3/4}$，整个同时可用普通区间上 $J_*\asymp M$。若 $3\mid Mh$，四个根模 3 至多占两类，$\mathfrak C_4\asymp\mathcal S_4$。否则它恰为零。这里 (N18) 只对**全段或单个子段**有此精度，不能把右端误差按 $\asymp\sqrt M$ 个短段相加。它也不判定四点积为正时究竟两对都负还是两对都正。

### 7.1 由合数决定权重

记 $l$ 为**块编号差**，$h$ 为**整数差**。取完整可用格，令

$$
X(n)=-R(n)R(M-n)/S,\quad x_B=\frac1{|B|}\sum_B X(n),\quad
 z_B^T=\pi(1-S(1-x_B)/\tau),\qquad
 w_B=\begin{cases}z_B^T/x_B& x_B>0,\\0&x_B\le0,\end{cases}
 \tag{N19}
$$

其中 $\pi(t)=\min(1,[t]_+)$。因 $S\ge\tau$ 有 $0\le z_B^T\le[x_B]_+$，故 $0\le w_B\le1$ 且 $w_B x_B=z_B^T$。这张权表只需合数反射量，计算它仍需算术输入。由 (N2)，$z_B^T$ 与[跨块原式](C0007-BLOCKS.md)的 $z_B$ 平均绝对差为 $O_D(L^{-D})$。不必断言每个完整格都如此。

令 $B=B_{j,a}, B'=B_{j+l,a}$ 皆为完整可用格，$l>0$。定义

$$
\mathcal W_l(h)=\sum_{B,B'}w_Bw_{B'}
       \sum_{n\in B,\ n+h\in B'} X(n)X(n+h).
$$

用 $X_+X'_+-X_-X'_-$ 代替 $XX'$ 得 $\mathcal V_l(h)$，这里 $X_\pm=[\pm X]_+$，$X'=X(n+h)$。$X_+$ 表示原反射乘积为负。令 $B_0=H/35$（仅本节是格长标尺），则

$$
\frac{\sum_h\mathcal W_l(h)}{uJ B_0^2}
 = C_l+O_D(L^{-D}),\qquad
 \sum_h\mathcal V_l(h)\ge\sum_h\mathcal W_l(h). \tag{N20}
$$

第一式先求全部 $h$，每对格得到 $|B||B'| z_B^Tz_{B'}^T$。第二式也只在**求和后**断言。若 $w_Bw_{B'}>0$，记两格的正、负质量为 $A,B_-,A',B'_-$，则 $A\ge B_-, A'\ge B'_-$，所以
$AA'-B_-B'_-\ge(A-B_-)(A'-B'_-)$。这一步保留了两对正积的扣款。

实际上可把 (N20) 的两个和都限于 $P^-(\prod_i n_i)>M^\rho$、各端平方自由、同一对的两端互素，费用至多 $O(uJB_0^2\rho^\sigma)$。固定权 $w$ 不变。证明是 (N1)、§4 与两格绝对质量相乘。若 $3\nmid M$ 且 $3\nmid h$，$0,M,-h,M-h$ 模 3 覆盖所有类，所以这种保留自动要求 $3\mid h$（取 $M^\rho\ge3$）。所有有贡献的 $h$ 都有 $70\mid h$，只限 $35\mid h$ 不够。

### 7.2 防止全部质量堆在少数整数差上

对 $0<h<M/2$，由 (N6) 的四端界，有

$$
\frac{|\mathcal W_l(h)|+|\mathcal V_l(h)|}{N}
 \ll \frac{\mathcal S_4}{S^2}
 \ll [J_0(h)J_0(M-h)J_0(M+h)]^3. \tag{N21}
$$

对删除任意行以后的版本也成立。每个 $n$ 只落入一个左格。对 $p\mid M,\ p\nmid h$ 有 $\nu_p=2$，损失由 $S^2$ 支付。$p\nmid M$ 时，除非 $p\mid h(M-h)(M+h)$，根全不同。剩余损失至多三次幂。$p\mid70$ 与 $p\le4$ 都已是固定常数。

对任意长 $O(H)$ 的 $h$ 段，上式最右端的平方和 $\ll H$。由 Hölder 只需 $J_0(t)^{18}$ 的和。展开为 $\sum_{d\mid t}b_d$，其中 $b_d$ 非负、支撑于平方自由数、$b_p=(1-1/p)^{-18}-1\ll1/p$，乘性延拓。于是 $\sum b_d/d<\infty,\ \sum_{d\le2M}b_d\ll L^{O(1)}$，在短段上按 $O(H/d+1)$ 求和即得。故某个 $l$ 的读数不能只由 $o(H)$ 个 $h$ 提供非零比例。

### 7.3 越界的必要后果

设沿一列偶数 $D_\Lambda>1/2+\epsilon_0$，$\epsilon_0>0$ 固定。由[原文 (25)–(27)](C0007-BLOCKS.md)，对每个 $1\le d=o(J)$ 都能在 $l=d,2d,3d$ 中取到

$$
C_l\ge q_u+70\epsilon_0/(3\tau u)-o(1),\qquad q_u\ge11/230. \tag{N22}
$$

下述结论也适用于给定 $M$ 内任何已知 $C_l$ 有固定正下界的情形。先取固定且充分小的 $\rho>0$，使 (N20) 的删行费用小于下界的一半。把删行后读数加上上标 $\rho$。因 $uJB_0^2\asymp NH$，两种读数各自的总和均 $\gg NH$。整数差位于 $((l-1)H,(l+1)H)$。低于 $c_1N$ 的项合计至多 $2Hc_1N$，取 $c_1$ 足够小，余项用 (N21) 和 Cauchy，推出

$$
\boxed{\displaystyle
 \#\{h:\mathcal V_l^\rho(h)\ge c_1 N\}\gg H,\qquad
 \#\{h:\mathcal W_l^\rho(h)\ge c_1 N\}\gg H .} \tag{N23}
$$

两份集合无需相同。第一份要求**两个负积的加权质量超过两个正积的加权质量**。每端 $|R|\ll_{\beta,\rho}L$，所以对第一份中的每个 $h$，至少 $\gg_{\beta,\rho} NS^2/L^4$ 个不同的起点 $n$ 同时有两个负积。四个位置都为粗糙平方自由合数。每对各有一端具有至少两枚 $\le V$ 的不同底数。还可要求这些底数的全积越过 $U$，由 (N11) 同样先扣掉不符的行。若要求四端之间也无共用底数，可用 §4 的四端版本去掉与 $\Delta_*$ 不互素的行，每个 $h$ 的费用为 $O(NL^{-\sigma}(1+\log L)^3)=o(N)$。

取 $K\le d<2K,\ 1\le K=o(J)$。同一 $l$ 来自至多三个 $d$，同一 $h$ 落在至多两个 $l$ 的开区间内。故两种版本都给出 $\gg KH$ 个不同的整数差。$K\to\infty$ 时均有 $h\asymp KH$，$K$ 有界时也可再删掉 $o(H)$ 或足够小比例的最小 $h$。取 $K=\lfloor\sqrt J\rfloor$ 即 $M^{3/4}$，取 $K\asymp M^\theta,\ 0<\theta<1/2$ 则为 $M^{1/2+\theta}$。取固定块差得平方根尺度。当 $3\nmid M$ 时，上述两批均要求 $210\mid h$。$3\mid M$ 时，模 3 不再给这一必要条件。

**第一项未证的估计。** 若对每个充分大偶数，能选一段 $K=o(J)$ 将

$$
\frac1K\sum_{K\le d<2K}
 \frac{\sum_h(3\mathcal W_d(h)+2\mathcal W_{2d}(h)+\mathcal W_{3d}(h))}
      {6uJB_0^2}
$$

压到 $q_u+o(1)$，就足够。也可用能排除 (N23) 第一份结论的上界。前者与原 $Q_d$ 的平均只差 $o(1)$，没有把它当成独立输入。(N21) 只给有界，(N18) 有规律的标记也没有覆盖按净亏损选取的 $w_Bw_{B'}$。固定移位下计算真素数的一般差值相关，同样没有给出这些位置、权和固定和值同时受限的结果。

### 8.1 用到的定理和未能直接代入的结果

* [Koukoulopoulos，Primes in short arithmetic progressions，定理 1.2](https://arxiv.org/pdf/1405.6592#page=3) 是 (N2)、(N12) 的真素数输入。余类在模数内取最大，起点按积分平均。固定 $M$ 的分格转换见 §1。没有使用其存在素数的较宽范围替代渐近式。
* [Ford，Sieve methods，§2 的维数条件及定理 3.6](https://ford126.web.illinois.edu/sieve2023.pdf#page=38) 的有界筛权可分别用于每项非负计数。(N7) 只需上界，(N12) 同时需上下界。阶梯积分所用 Mertens 估计和素数定理经典余项可对读 [Tao 解析数论讲义 2](https://terrytao.wordpress.com/2014/12/09/254a-notes-2-complex-analytic-multiplicative-number-theory/)。[Henriot 定理 5](https://arxiv.org/pdf/1102.1643#page=6) 提供判别式一致的非负函数上界背景，不能把它直接用于有符号的 $R$。本篇对碰撞素数单列计数。
* [Goldston、Yıldırım 第二篇式 (1.1) 和定理 1](https://arxiv.org/pdf/math/0412366#page=5) 的 $\lambda_R$ 对应单截点、全分母的近似，所述相关为至多三阶，位移上限 $N^{1-\epsilon}$。[第三篇定理 1.1](https://arxiv.org/pdf/math/0209102#page=2) 是 $\Lambda_R$ 的一般阶相关，定理要求各移位至多 $R$。把 $M-n$ 改成 $n-M$ 并不使 $M$ 小于分母截点。[Fiorilli 的定义与定理 1.5](https://arxiv.org/pdf/1508.07309#page=2) 也是参考波的来源和对照，非本文的固定短格四点结论。
* [Granville、Koukoulopoulos、Maynard 定理 1.6](https://arxiv.org/pdf/1606.06781#page=12) 按阈值内素因子个数分析平滑 Möbius 约数和的偶次矩。其变量为单端 $n<x$。本篇没有把单端尾界相乘。(N8) 采用了项目[临界带](../research-diffraction/CRITICAL-BAND.md)的 Fourier 阶梯方法，(N12) 的平滑数尾与[联合筛法粗糙余项](CROSS-PAIR-ROUGH-CORE.md)有相同的截断问题。
* [Matomäki、Radziwiłł、Tao 定理 1.3](https://arxiv.org/pdf/1707.01315#page=8) 在 $X^{8/33+\epsilon}\le H'\le X^{1-\epsilon}$ 的移位窗中给几乎所有移位的二点渐近式。第 (iv) 项的例外对象为和值，第 (i) 项只固定差，并没有同时保留 $n,M-n$ 和按格选择的权。[Green、Tao 第 1 节](https://arxiv.org/pdf/math/0606088) 的有限复杂度假设也排除同一对内仿射相关的两式。[Ford、Maynard 的 Type II 条件](https://arxiv.org/pdf/2407.14368#page=2) 允许两列独立的约数有界系数，需要额外验证，(N15) 只处理每端已指定真因子的项。

### 8.2 有限样本

使用本机已有包路径，无需为此联网。

程序逐分母和逐子集用分数各算一次 (N3)，按实际素性核对 $P$，逐格检查 $G_B-T_B$ 等于两个混合项减双辅助项。取 $\beta=4/25$，下表取全部可用格含末格。倒数第二列先逐行取反射积负部，末列才是逐格的 $[-T_B]_+$。两列都除以 $N$，均**未扣** $(S-\tau)|B|$，均非 $D_\Lambda$。数字为球区间中点的近似。

| $M$ | $U,V$ | 负端恰一底数的负积位置 | 负端恰两底数的负积位置 | 逐行 | 逐格 |
|---:|---:|---:|---:|---:|---:|
| 65536 | 2,5 | 2710 | 0 | 10.212329 | 8.079098 |
| 65538 | 2,5 | 0 | 0 | 0 | 0 |
| 262144 | 2,7 | 11736 | 0 | 15.460423 | 11.761667 |
| 4194304 | 3,11 | 45454 | 18182 | 37.714726 | 20.971028 |
| 4194306 | 3,11 | 36366 | 27238 | 37.718392 | 20.830138 |

底数只数 $\le V$ 的不同底数，位置有方向。$65538$ 的 $3\mid M$ 使两端同时命中或同时避开唯一有效底数 3。这里先判每项非负，故两个零值是精确的。与其相邻的 $65536$ 并不如此。

另用 $M=2^{112},\ \beta=1/7,\ (U,V)=(256,65536)$，只在五个给定底数集上造真实合数取样。依次取 $\varnothing,(13),(19,23),(11,13,17),(131,137)$，得到 $R/L$ 约为 $0.99107143,0.02203570,0.32753519,-0.22158098,-0.16026474$。其中 $(19,23)$ 的一次核为负，实际值为正，说明有限尺度不能用主核越过误差带直接判号。

在同一大目标上，冻结 $\lambda$ 于中点。用 $d_1=323$、$d_2=429$ 或 $667$ 作**完整周期**检验。给定 $d_i\mid n_i$，令 $D=d_1d_2$，对 $(q,70D)=1$ 把每端原分母写成 $qt,\ t\mid D$，条件系数为

$$
b_i(q)=\sum_{t\mid D,\ qt\le V}
 t_{qt}\frac{\mu((t,d_i))}{\varphi(t/(t,d_i))}.
$$

条件均值除以 $c^2$ 恰为 $\sum_q s_q b_1(q)b_2(q)$，分别为 $-158.8979469$ 与 $81.27303810$ 附近。程序中标为“首项”的对照值只用冻结后的 $\lambda$ 和排除 $D$ 的有限 $s_q$ 和。这些标签含小素数，并未在有限样本上假定 (N15) 误差小。另对 $M=10000,10002,10010$ 中的四组 $(M,h)$、两端或四端、指定与不指定两类，分母遍历 429 的全部约数，逐位置周期计数与逐素数积共 33280 组整数检查通过。程序没有枚举 $2^{112}$ 的中段，也没有计算零点。

以上属于本地研究记录，未形式化，未向研究台或外部发布。
