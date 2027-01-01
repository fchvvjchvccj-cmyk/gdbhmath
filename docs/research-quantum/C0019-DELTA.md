# C0019　用 δ 展开隔开大分母和少数小导子

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[C0019 专题](../contents/research-quantum.md#file-c0019)　·　[哥德巴赫问题与筛法奇偶性](../contents/2027-01-01.md#area-1)

2027-01-01 第二轮 · [协方差](C0019-COVARIANCE.md) · [离散采样](C0019-DENOMINATORS.md)

**纸面推导，需独立复核。** 这里用经典的圆法 δ 恒等式。重点是对真素数和第五根粗数层，在**固定的目标**处追踪变宽的弧、异常特征和大分母。给出的高分母和只在既约分子处取值，没有选用素数分母。其两列和乘积特征可同时去掉低导子，第三处的阈值须计入 $(q,N)$。全部结论都没有给出所剩相位的单侧上界。

## 1　精确的剩余问题

用[同分母篇](C0019-DENOMINATORS.md)的 $N,L,I,P,B,\widehat P,\widehat B,M_B,c_q$，允许 $B$ 为四层中任一层，$C_j=\sum_n B(n)P(N-n)$。令 $w$ 为固定非负光滑函数，紧支撑于 $(1,2)$，$\int w=1$。定义

$$
\begin{aligned}
 QX&=N,\qquad W_Q=\sum_{d\ge1}w(d/Q),\qquad
 U(y)=\sum_{j\ge1}\frac{w(j y)}j,\quad c=\int_1^2 w(u)\frac{du}u,\\
 V(x)&=c-\sum_{j\ge1}\frac{w(|x|/j)}j,\qquad
 \mathcal D(Q)=\frac1{W_Q}\sum_{Q/L^b<q<2Q}\frac{U(q/Q)}q
      \sum_{a\bmod q}^{*}\widehat P(a/q)\widehat B(a/q)\mathrm e(-aN/q).
 \end{aligned}                                                      \tag{1}
$$

取固定 $A>0$、$0<\delta<2/5$，$b$ 只需按 $A$ 取充分大。结果有两种。

* H 即 Dirichlet GRH 下，$N^\delta\le X\le\sqrt N/L^C$，$C$ 按 $b,A$ 充分大，有

$$
C_j-M_B\mathfrak S(N)=\mathcal D(Q)+O_A(NL^{-A}).             \tag{2}
$$

* 无条件，$N^\delta\le X\le N^{2/5-\epsilon}$，$\epsilon>0$ 固定，有

$$
C_j-M_B\mathfrak S(N)=\mathcal D(Q)+\mathcal E(Q)+O_A(NL^{-A}).\tag{3}
$$

$\mathcal E$ 在 §4 明确写成至多 $L^{O_{A,\epsilon}(1)}$ 个本原特征的贡献，包含它们提升到全部有关分母后的实际积分。它们的导子可要求大于任意预定的对数幂，没有删掉任何目标。**项数少不保证总贡献小。** 常数可依赖 $\delta,\epsilon,w$ 和所要求的对数幂。

这和[协方差篇 (2)](C0019-COVARIANCE.md)定义的和不同。式 (1) 只取既约加法频率，权 $U$ 有另一层求和，不能把 (3) 解释成无条件证明了该篇的原式。若 $1/11$ 预筛的 $7/3$ 检验失守，对 $j=2$，[前轮估计](C0019-SEMIPRIME.md)要求 (2) 或 (3) 右端去掉误差后大于 $.10780\,\mathfrak S(N)N/(3L^2)$。这个条件对每个允许的 $Q$ 都必要。

## 2　两段分母之间可以空出一整段

对任意整数 $h$ 有有限恒等式

$$
W_Q\mathbf1_{h=0}=
  \sum_{q,j\ge1}\frac{c_q(h)}{qj}
       \left[w(qj/Q)-w\!\left(\frac{|h|}{qjQ}\right)\right].         \tag{4}
$$

实际上 $\sum_{q\mid d}c_q(h)=d\mathbf1_{d\mid h}$，按 $d=qj$ 合并。当 $h\ne0$，正约数与余商互换即抵消。零差时第二项全为零。$W_Q=Q+O_M(Q^{-M})$ 由 Poisson 求和。对 $w(y)/y$ 用同法给出 $U(z)-c=O_M(z^M)$，$0<z\le1$。由[协方差篇 §4](C0019-COVARIANCE.md)的 $\Theta$，$V(x)=-\Theta'(|x|)$，所以 $\int_\mathbb R V=1$。对 $|x|$ 大时的和写成
$|x|^{-1}\sum_{j\ge1} k(j/|x|)$，$k(v)=w(1/v)/v$ 是正半轴光滑紧支撑函数。Poisson 后任意次求导仍快速衰减，零附近 $V=c$，故 $V$ 是 Schwartz 函数。写 $\widehat V(u)=\int V(x)\mathrm e(-ux)dx$。

把 $h=t+n-N$ 代入，对 $P(t)B(n)$ 求和。$|h|<N$，故 $q>X$ 时只有第一项。令 $D_0=XL^b$，对 $q\le D_0$ 把 $U(q/Q)$ 换成 $c$，此处 $D_0<Q/L^b$。留下的低分母部分，精确到可任意缩小的误差，为

$$
\mathcal L=\frac Q{W_Q}\sum_{q\le D_0}\sum_{a\bmod q}^*
   \int_\mathbb R \widehat V(qQ\beta)
       \widehat P(a/q+\beta)\widehat B(a/q+\beta)
                         \mathrm e(-N(a/q+\beta))\,d\beta .           \tag{5}
$$

换元的 $qQ$ 抵消 (4) 中的 $1/q$。这是连续积分，不能直接代入等宽的离散采样定理。

误差核对如下。对 $q\asymp D$，由加法大筛及 Cauchy，(1) 形式的和即使先对各分子项取绝对值也至多

$$
\ll N L^{O(1)}(X/D+D/Q)\max |U(q/Q)|.              \tag{6}
$$

用 $D^{-2}$ 量级间距和几何级数的行和界即够。对 $D\le D_0$，把末项改成 $O((D/Q)^2)$ 即付得起替换成本。对 $D_0<q\le Q/L^b$，最大权有界，两个比值都至多 $O(L^{-b})$。故

$$
C_j=\mathcal D(Q)+\mathcal L+O_A(NL^{-A}).
$$

所有尺度均可在二倍段端点切开。依次选大 $b,C$，后文的对数损失也能支付。

## 3　变宽弧中的主项

先限制 (5) 到 $|qQ\beta|\le L^2$。按 $q\asymp D$、$|qQ\beta|\asymp H$ 二倍分段，模 1 后覆盖重数 $\ll1+HD/Q$，这是既约分数的间距给出的，包含跨越整个周期的情形。Parseval 和 Cauchy 给出尾部 $\ll_M N\sum_{H\ge L^2}H^{-M}(1+H)L$，$M$ 可任取。保留部分对每段只用常数重数。以下把 $\widehat P$ 的主项取为

$$
\frac{\mu(q)}{\varphi(q)}G(\beta),\qquad
     G(\beta)=\int_I \mathrm e(\beta t)\frac{dt}{\log t}.
$$

单独处理主项时也可恢复全实线，因 $\int|G|^2\ll N$，
$\sum_{q\le D_0}\sum_a^*\mu^2(q)/\varphi(q)^2\ll L$，仍用上述覆盖界。

由反演和对 $a$ 求和，主项除去 $Q/W_Q$ 后为

$$
\sum_{q\le D_0}\frac{\mu(q)}{\varphi(q)}
            \sum_n B(n)c_q(N-n)\,g_q(N-n),\qquad
 g_q(s)=\frac1{qQ}\int_I V((t-s)/(qQ))\,\frac{dt}{\log t}.
$$

函数 $g_q$ 的上确界和总变差均 $\ll 1/L$，由卷积的一范数界。故可直接使用[协方差篇 (15)](C0019-COVARIANCE.md)的分层进展估计，证明对每层相同，$D_0\le\sqrt N/L^{C-b}$。展开约数后各进展误差的总系数 $\ll L^2$。得到

$$
\sum_{q\le D_0}\frac{\mu^2(q)c_q(N)}{\varphi(q)^2}
                       \sum_n B(n)g_q(N-n)+O_A(N L^{-A}).
$$

对 $q>N^{\delta/2}$，奇异级数的带权绝对尾部省固定幂，见[同分母篇 §6](C0019-DENOMINATORS.md)。对其余 $q$，$qQ\le N^{1-\delta/2}$，利用 $\int V=1$ 和平移一段距离 $v$ 后有界变差函数在整数点的差绝对和 $\ll (1+|v|)\mathrm{Var}(g)$，得内和 $M_B+O((1+qQ)/L)$。因此主项为 $M_B\mathfrak S(N)+O_A(NL^{-A})$。

## 4　低分母只剩哪些本原特征

在 $q\asymp D$（取 $D\le q<2D$）置

$$
T=1+XL^2/D,\qquad DT\ll XL^{b+2}.
$$

对本原特征 $\xi\bmod f$，含导子 1 的主特征，写

$$
S_\xi(\beta)=\sum_{p\in I}\xi(p)\mathrm e(\beta p)
                              -\mathbf1_{f=1}G(\beta)
$$

其中 $p$ 限素数。若 $\chi\bmod q$ 由 $\xi$ 诱导，$\tau_q(\chi)=\sum_{u\bmod q}\chi(u)\mathrm e(u/q)$，则 (5) 的第一列减主项后为

$$
\frac1{\varphi(q)}\sum_{\chi\bmod q}
               \tau_q(\bar\chi)\chi(a) S_\xi(\beta).                 \tag{7}
$$

所有 $p>q$。由诱导高斯和公式 $|\tau_q(\chi)|\le\sqrt f$，可直接把与 $q/f$ 互素的限制容斥展开，只有 $q/f$ 平方自由且与 $f$ 互素时才可能不为零。**定义 $\mathcal E(Q)$** 为 (5) 限 $|qQ\beta|\le L^2$ 并将第一列换成 (7) 中 $\xi\in\mathcal B$ 的部分。$\mathcal B$ 在下文给定，在 H 下取空集。共轭特征一起处理，故和为实数。

由对 $a$ 的正交和 $\sum_{q\asymp D,f\mid q} f/\varphi(q)\ll L^2$，再由 (5) 中另一列的覆盖界和 Cauchy，只需对任意所需的 $A_1$ 证明

$$
\sum_{f\le 2D}\ \sum_{\substack{\xi\bmod f\ \mathrm{primitive}\\\xi\notin\mathcal B}}
       \int_{-T/N}^{T/N}|S_\xi(\beta)|^2d\beta
                       \ll_{A_1} N L^{-A_1}.                       \tag{8}
$$

H 下，[协方差篇 (8) 及 Mellin 分离](C0019-COVARIANCE.md)给 $S_\xi\ll\sqrt{NT}L^{O(1)}$。左边至多 $D^2T^2 L^{O(1)}$，取 $C$ 充分大即可。至此即得 (2)。

### 4.1　无条件情形的带宽和高度

仍用[同分母篇 §5.1](C0019-DENOMINATORS.md)的显式公式，以 $N$ 至 $2N$ 之间避零的高度截断，按特征分别选择。保留每个零点的积分核，部分求和给

$$
S_\xi(\beta)=
   -\sum_{\rho}\int_I x^{\rho-1}\mathrm e(\beta x)\frac{dx}{\log x}
        +O((\sqrt N+T)L^{O(1)}) .                                   \tag{9}
$$

此处求和含本原 $L$ 函数（导子 1 为 $\zeta$）的截断非平凡零点。为明确一致性，先对任意前缀以半整数端点给出 $\Lambda$ 的区间差公式，余项 $O(L^{O(1)})$。移回实端点至多移动一个整数，零点积分各自的被积函数模至多常数，移动时不能直接按全部零点个数放大。可以改为直接在**任意实端点**使用截断 Perron，距离最近整数的一项付 $O(L)$，其余按距离调和求和付 $O(L^2)$。这样无需移动零点积分。乘 $\mathrm e(\beta x)/\log x$ 的总变差成本 $O(1+T)$。最后直接删去素数幂，不带 $T$ 因子。因 $T\ll X L^2<\sqrt N$，该误差在 (8) 中至多 $D^2 T L^{O(1)}\ll X^2 L^{O(1)}$。

把实部切成宽至多 $1/L$ 的格，另在 $3/5$ 切开，记下端为 $\sigma$；高度按二倍段 $H$ 分组，首段包含 0。记 $Z_*(\sigma,2D,H)$ 为未排除本原特征上实部至少 $\sigma$、高度至多 $H$ 的零点总数。每格每段对 (8) 的贡献至多

$$
L^{O(1)}N^{2\sigma-1}Z_*(\sigma,2D,H)\min(1,T/H).                  \tag{10}
$$

证明如下。

* 在 $H\le 100T$，将 $\beta$ 积分扩大到实线，对每个特征先合并零点再 Plancherel。两枚零点的核内积由 $v=\log x$ 及一次分部积分至多 $O(N^{2\sigma-1}/(1+|\gamma-\gamma'|))$。每单位高度 $O(L)$ 枚零点，故只损失对数幂。这里没有乘上全段高度。
* 在 $H>100T$，相位 $\gamma\log x+2\pi\beta x$ 导数的模 $\gg H/N$，一次分部积分给单个核 $O(N^\sigma/H)$。每个特征每段至多 $O(H L)$ 枚，再用 Cauchy 并乘积分长度 $2T/N$，得 $T/H$。

$\sigma\le3/5$ 时总计数 $O(D^2 H L)$，故 (10) 至多 $N^{1/5}D^2 T L^{O(1)}\ll N^{1-2\epsilon}L^{O(1)}$。其余用 [Montgomery 零密度两段式](https://arxiv.org/pdf/2306.13626#page=14) 的共同上界 $L^{O(1)}(D^2 H)^{(5/2)(1-\sigma)}$。此处 $(5/2)(1-\sigma)\le1$，所以可把 $H$ 换成 $T$ 并删去最小值。因 $D^2T\ll X^2 L^{O(1)}$，结果为

$$
\ll N^{1-5\epsilon(1-\sigma)} L^{O(1)} .
$$

各块用 Cauchy 合并只再付对数幂。

### 4.2　异常集合

取充分大的固定 $K$。把导子不超过 $2D_0$ 且存在实部至少 $1-K\log L/L$、高度至多 $4N$ 的非平凡零点的本原特征列为 $\mathcal B$。上段同一零密度定理给 $|\mathcal B|\ll L^{O_K(1)}$。未排除特征的各非空格都有足够的对数节省。对任意固定 $J$，$f\le L^J$ 的特征在 $10\le|\gamma|\le4N$ 由 [Khale 定理 1.1 和同页的 $\zeta$ 零点禁区](https://arxiv.org/pdf/2210.06457#page=1) 排除该窄带。$|\gamma|<10$ 由经典零点禁区和 Siegel 定理对实零点的下界 $1-\beta\gg_\eta f^{-\eta}$，取 $\eta<1/(2J)$ 即可。这一步非有效。没有假定所有大导子的极近零点都不存在。

由 (8) 得 (3)。只在 $|\gamma|\le L^J$ 筛异常零点一般不够，因为 (5) 所用宽度足以接收比固定对数幂高得多的零点。

## 5　大分母部分无条件去掉三个低导子方向

本节独立于 §4。只需 $\sqrt N L^C\le Q\le N^{1-\delta}$，$b$ 已定，取 $C$ 充分大。对每个 $q$ 在单位群上作如下展开，归一化基为 $\chi/\sqrt{\varphi(q)}$，

$$
\widehat P(a/q)=\sum_\chi u_{q,\chi}\frac{\chi(a)}{\sqrt{\varphi(q)}},
 \qquad
 \widehat B(a/q)=\sum_\psi v_{q,\psi}\frac{\psi(a)}{\sqrt{\varphi(q)}} .
$$

这里两列都用正号，所以第三处是**乘积**特征。取 $Y=L^F$，$F$ 按 $A,b$ 足够大。将 (1) 的内和换成

$$
\sum_{\substack{\chi,\psi\bmod q\\\text{满足 (11)}}}
    u_{q,\chi}v_{q,\psi}
       \frac1{\varphi(q)}\sum_{a\bmod q}^{*}
                   (\chi\psi)(a)\mathrm e(-aN/q)
$$

其中同时要求

$$
f_\chi>q/Y,\qquad f_\psi>q/Y,\qquad
   f_{\chi\psi}>\frac q{(q,N)\tau(q)^3Y}.                            \tag{11}
$$

$\tau(q)$ 为正约数个数。替换后 $\mathcal D(Q)$ 的误差 $O_A(N L^{-A})$。如果 $q$ 与 $N$ 有很大的公因子，第三项可退化，这里没有宣称三个导子对一切模数都同样大。

**两列。** 先在 $R\le q<2R$ 内估计一列，$R$ 介于 $Q/(2L^b)$ 和 $2Q$。由加法大筛，两列的系数平方总和分别 $\ll R^2 N L^{O(1)}$。两列只在排除非单位时不同。所有 $p\in I$ 与 $q$ 互素。对 $B$，把与 $q$ 不互素的 $n$ 用容斥拆成 $r\mid n,r\mid q$，其中 $r>N^{1/5}$，且只用大素数的平方自由乘积。每个 $q$ 的这种 $r$ 有界多个。固定 $r$ 后写 $n=rm$，$q=rd$，既约 $a/d$ 至多被重复 $r$ 次。故这一部分的总平方成本为

$$
\ll L^{O(1)}\sum_{N^{1/5}<r\le 2R}
              r\left(N/r+R^2/r^2\right)N/r
 \ll L^{O(1)}(N^2+R^2N^{4/5}).                                      \tag{12}
$$

此处是**平方和**，到最后须开方。

对只留单位的列 $Z=P$ 或 $B$，其特征系数为
$\tau_q(\bar\chi)\sum_n Z(n)\chi(n)/\sqrt{\varphi(q)}$。写 $q=kf$，$f=f_\chi$。$f\le q/Y$ 时 $k\ge Y$，由高斯和界，平方所带权至多 $O(L/k)$。固定 $k$，对 $f\le2R/k$ 的本原特征使用乘法大筛，整数列为 $Z(n)\mathbf1_{(n,k)=1}$，与 $f$ 无关。总成本

$$
\ll NL^{O(1)}\sum_{Y\le k\le 2R}\frac1k(N+R^2/k^2)
 \ll L^{O(1)}(N^2+R^2N/Y^2).                                       \tag{13}
$$

乘法大筛这里也可从加法大筛导出，因本原特征的高斯和模为 $\sqrt f$。两式均可用于原列的低导子投影，因正交投影不放大范数。双线性型是单位群上的逐点相乘并加相位，算子范数至多 1。故 (12)–(13) 与另一列的总平方界、$U(q/Q)/(qW_Q)\ll1/(RQ)$ 合起来足够，代价 $\ll N L^{O(1)}(\sqrt N/Q+1/Y+N^{-1/10})$。

**乘积导子。** 在两列先投影后，若只保留 $f_{\chi\psi}\mid h$，$h\mid q$，恰相当于把相位换成在所有 $u\equiv1\bmod h$ 的单位上平均的 $\mathrm e(-uaN/q)$。由[协方差篇 (20)](C0019-COVARIANCE.md)，$a$ 为单位，此平均的模至多

$$
\ll L\,\tau(q)\frac hq(q,N).
$$

对精确导子先 Möbius 反演，再将导子求和至 (11) 末项的下限，至多付 $\tau(q)^2$，故算子范数 $\ll L/Y$。对两列再用大筛总平方和，逐段相加即可。这里没有按每枚特征对取绝对值。

## 6　可检验的边界

* (2) 在 H 下可取 $Q=\sqrt N L^C$。与前一篇不同，这里保留加法分子的单位群，每个分母内的特征都在该群上展开。
* (3) 可以取 $Q=N^{3/5+\epsilon}$，须满足 $\delta\le2/5-\epsilon$。低分母异常部分依旧需要带号处理。没有把原有大模数协方差的 H 假设直接删除。
* 遇到不同层的固定线性组合，(4)–(13) 仍成立，右端主项相应线性组合。权可以取含负号的 $(-699,301,-699,301)$，此时左侧改用 $500(J-.398S)$ 及同一组合的主项。所有结论均要求两列保留真实的整数结构。
* Lean 有限引理验证 (4) 合并后的两种情形、分母与带宽的乘积界和总平方成本的有限推论。本地核对用于有限等式。零密度、变宽积分以及大筛归约属于纸面推导。

## 7　对两素因子层进一步缩小异常导子

这是 (3) 的无条件加强，只在 $j=2$ 使用。存在固定的 $K_1=K_1(A,\epsilon,\delta,b)$，使 $\mathcal E$ 中只需保留

$$
f/(f,N)\le L^{K_1}.                          \tag{14}
$$

换言之，异常本原导子有一个至多为固定对数幂的因子，除去它以后整除目标。没有排除这样的目标。以下在常数依赖次序上先选 §4 的集合，再选 $K_1$。这个加强利用了**两枚**真素数的乘积结构，特别是较长的一轴至少有平方根量级。

### 7.1　从单个特征到短轴上的单位类

固定 $\xi\bmod f$ 及其在 $q\le D_0$ 上的提升 $\chi$，置

$$
h=q/(q,N),\qquad
 K(n)=\frac1{\sqrt{\varphi(q)}}\sum_{a\bmod q}^*
                  \chi(a)\mathrm e(a(n-N)/q),\qquad
 Z(\beta)=\sum_n B(n)K(n)\mathrm e(\beta n).
$$

这里 $K(n)$ 表示有限核，和 §4.2 的常数无关。令 $T=1+XL^2/q$。将证明对某个 $c_\epsilon>0$ 一致有

$$
\int_{|\beta|\le T/N}|Z(\beta)|^2d\beta
                    \ll N L^{O(1)}(h^{-1}+N^{-c_\epsilon}).          \tag{15}
$$

先看 $n$ 为单位。令 $F(a)=\chi(a)\mathrm e(-aN/q)$，在单位群上按归一化内积 $1/\varphi(q)$ 展为 $\sum_\psi b_\psi\psi(a)$。只可能出现 $\psi=\chi\theta$，其中 $\theta$ 通过模 $h$，因为附加相位只依赖 $a\bmod h$。模 $q$ 单位群到模 $h$ 单位群的映射等纤维。相位在模 $h$ 为既约频率，故 $|b_\psi|\le\sqrt h/\varphi(h)$。再对 $a$ 求和得

$$
K(n)=\sum_{\theta\bmod h}d_\theta\overline{\chi(n)}\overline{\theta(n)},
 \qquad |d_\theta|\le\frac{\sqrt h}{\varphi(h)}\sqrt{\frac q{\varphi(q)}}
                    \ll L^{O(1)}/\sqrt h.                            \tag{16}
$$

右边在非单位上为零。对每个固定实数 $u$，短轴 $r\asymp M$、任意系数 $|a_r|\le1$，单位群正交给

$$
\sum_{\theta\bmod h}|d_\theta|^2
    \left|\sum_r a_r\bar\chi(r)\bar\theta(r) r^{iu}\right|^2
         \ll L^{O(1)}M^2(1/h+1/M).                                  \tag{17}
$$

事实上每类至多 $O(1+M/h)$ 行。只要在这一步仍按模 $q$ 取全部特征，就会把 $1/M$ 放大成 $(q,N)/M$，大公因子时会丢掉这个结论。

### 7.2　长轴同时支付频率窗口

令 $H=T N^{1/25}$。若 $a_n$ 在 $I$ 上、$|a_n|\le N$，则

$$
\int_{|\beta|\le T/N}\Big|\sum a_n\mathrm e(\beta n)\Big|^2d\beta
   \ll \frac1N\int_{|\tau|\le H}
                   \Big|\sum a_n(n/N)^{i\tau}\Big|^2d\tau+O(N^{-10}).\tag{18}
$$

证明时将 $\eta(x)\mathrm e(vx)$ 作 Mellin 反演，$\eta$ 光滑、在 $[1/3,2/3]$ 为 1、紧支撑在正半轴，$v=N\beta$。$|\tau|>H$ 时反复非驻相分部积分，对 $|v|\le T$ 一致省任意 $N$ 幂。在保留段，先把特征和的截断函数作 $\log x$ 的逆 Fourier 变换，再乘 $\eta(x)/x$，最后对 $x$ 作普通 Fourier 变换。两次 Plancherel 及支撑上 $x\asymp1$ 给出右边。这里没有再损失一个 $T$。

在单位行上将 $B$ 写成有序两素数乘积的一半加平方修正的一半。平方的贡献用 $|K(n)|\le \sqrt q$、至多 $O(\sqrt N)$ 个数，直接在 (15) 付 $O(qT)$。把两轴按二倍段划分，较短轴为 $M$、长轴为 $V_1$，$M\gg N^{1/5},\ V_1\gg\sqrt N,\ MV_1\asymp N$。每轴保留素数及第五根限制。用半整数端点的 Perron 分离乘积限制，实部 $1/L$、高度 $N^{10}$。误差由端点距离至少 $1/2$ 直接支付，每对 $O(N^{-9})$，绝对积分权重 $O(L)$。对每个 Perron 参数，实幂和附加相位均可吸入有界系数。

对长轴 $s\asymp V_1$ 的系数 $|b_s|\ll1$ 有

$$
\int_{-H}^{H}\sum_{\theta\bmod h}
    \left|\sum_s b_s\bar\chi(s)\bar\theta(s)s^{i\tau}\right|^2d\tau
       \ll L^{O(1)}(hH+V_1)V_1\ll L^{O(1)} V_1^2 .                  \tag{19}
$$

单位群正交后，对角付 $O(hHV_1)$，同类的不同 $s,s'$ 付 $O(hV_1/|s-s'|)$，再按 $h$ 的倍数求和。末步用
$hH\le qH\ll X L^{b+2} N^{1/25}\ll N^{.44}L^{b+2}$。这正是可以同时处理变宽弧的原因。对 $\theta$ 用 Cauchy，将 (17) 的逐点界与 (19) 的积分界相乘，经 (18) 除以 $N$，得到 (15) 的单位部分。对 Perron 参数用积分三角不等式，二倍段合并只付固定对数幂。

非单位时必有 $p\mid(q,n)$ 且 $p>N^{1/5}$。全环 Parseval 给 $\sum_{n\in I}|K(n)|^2\ll N$，故 Cauchy 后在 (15) 付 $O(NT/p)$，可能的 $p$ 有界多个。因 $q\ge p$ 且 $X\le N^{2/5-\epsilon}$，有 $T/p\ll N^{-1/5}+N^{-\epsilon}L^2$。这完成了 (15)。

### 7.3　合并所有提升

对某一 $\xi$，其异常积分由 (5)、(7) 给出，每个 $q$ 的系数模至多 $O(\sqrt{f/\varphi(q)})$，被积函数除有界权和单位相位外是 $S_\xi(\beta)Z(\beta)$。在 $q\asymp D$ 内用 Cauchy，第一份平方取

$$
\sum_{\substack{q\asymp D\\ f\mid q}}\frac f{\varphi(q)}
             \int_{|\beta|\le T_q/N}|S_\xi(\beta)|^2\,d\beta
               \ll NL^{O(1)}
$$

其中 $T_q=1+XL^2/q$，由 Parseval。**第二份不能无权累加所有提升。** 直接用上述分配会损失 $\sqrt{D/f}$。为消掉这一步损失，分两类处理下述算术因子。

下面证明正确的第二份平方界。记 $h_f=f/(f,N)$。只需考虑 $q=fk$，$k$ 平方自由且 $(k,f)=1$，因为其余 (7) 中高斯和为零。将证

$$
\sum_{\substack{q=fk\asymp D\\\mu^2(k)=1,\ (f,k)=1}}
           \int_{|\beta|\le T_q/N}|Z(\beta)|^2d\beta
            \ll N L^{O(1)}(h_f^{-1}+N^{-c'_\epsilon}).             \tag{20}
$$

先对单位行的有序乘积证明。写 $h=h_f h_k$，$h_k=k/(k,N)$。在 (16) 中将 $\theta$ 按其模 $h_k$ 部分的本原导子 $l\mid h_k$ 分组，记 $m=k/l$。因 $(k,f)=1$，$\chi\theta$ 的导子为 $d l$，某个 $d\mid f$。故高斯和给出比 (16) 更强的

$$
|d_\theta|^2\ll L^{O(1)}\frac{1}{h}\frac{d l}{f k}
                \le L^{O(1)}\frac1{h m}.
$$

固定 $l$ 时 $\theta$ 都通过模 $h_f l$，故 (17) 的右端可换成

$$
L^{O(1)}M^2\frac{1+h_f l/M}{h m}
       \ll L^{O(1)}M^2\left(\frac1{h_f k}+\frac1{mM}\right).        \tag{21}
$$

这是因为 $h\ge h_f l$ 且 $lm=k$。各组相加再平方至多损失 $\tau(k)$。

* 若 $h_f l\le M$，(21) 只用第一项。长轴仍用 (19)，每个 $q$ 每组成本 $\ll N L^{O(1)}/(h_f k)$。用 $\sum_{k\le 2D/f}\tau(k)^2/k\ll L^4$ 即可。这里不能损失任意 $N^{o(1)}$。
* 若 $h_f l>M$，(21) 只用第二项。此时 $D\gg M$。取公共上端 $T_*=1+XL^2/D$ 和 $H_*=T_*N^\nu$，将 §7.2 中的 $1/25$ **同时缩小**为 $\nu=\min(\epsilon/4,1/25)$，(18) 只需把分部积分次数相应加大。固定 $m,d$，对所有 $k=ml$ 的长轴联合使用乘法大筛。长轴系数额外带 $\mathbf1_{(s,mf/d)=1}$，因为 $\chi\theta$ 由模 $dl$ 的本原特征提升。该限制现在与 $l$ 无关。每个本原特征只出现一次，因为其导子确定 $l$，从而确定 $q$，提升和 $\theta$ 均唯一。逐 $\tau$ 用大筛，再对长 $2H_*$ 的区间积分，(19) 的联合替换上界为

$$
\ll L^{O(1)} H_*(V_1+D^2/m^2)V_1,
$$

因为 $dl\le 2D/m$。短轴乘 $M^2/(mM)$，再除 $N$，对 $m$ 作调和求和，$d\mid f$、$\tau(k)$、各分段和 Perron 积分合计损失 $N^{o(1)}$。总成本至多

$$
N^{1+o(1)}\left(\frac{H_*}{M}+\frac{D^2H_*}{N}\right)
 \ll N^{1+o(1)}\left(N^{\nu- \epsilon}+N^{\nu-1/5-2\epsilon}\right).
$$

这里 $D\gg M\gg N^{1/5}$，$D\le XL^b$，且 $X\le N^{2/5-\epsilon}$。这部分确实有固定幂节省。

平方修正按 $q$ 累加 $O(qT_q)$，至多 $X^2L^{O(1)}$。对非单位行，若 $p\mid f$，§7.2 的界累加后为 $\ll NL^{O(1)} X/(fp)$，有幂节省。若 $p\mid k$，由中国剩余定理及本原高斯和

$$
|K(n)|\le L^{O(1)} |c_k(n-N)|/\sqrt k .
$$

对 $p\mid n$，因 $k$ 平方自由，$|c_p(n-N)|\le(p,N)$。对 $k/p$ 展开约数和，$p$ 与每个约数 $r$ 互素，同时满足 $p\mid n,r\mid n-N$ 的数目 $\ll N/(pr)$，因 $pr\le k<N$。故

$$
\sum_{n\in I,\ p\mid n}|K(n)|
             \ll N L^{O(1)}\tau(k)\frac{(p,N)}{p\sqrt k}.
$$

可能的 $p$ 每个 $q$ 有界多个。平方乘 $T_q/N$ 后，$p\nmid N$ 时对 $k$ 用调和和与 $p^{-2}\le N^{-2/5}$。$p\mid N$ 时，$p>N^{1/5}$ 的这种素数有界多个，$k$ 必为其倍数，$\sum_{k\asymp D/f,p\mid k}1/k\ll1/p$，且 $T_q\ll L^{O(1)} X/p$。两者总成本均至多 $N^{1+o(1)}XN^{-2/5}$。这完成 (20)。

于是每个 $\xi$ 的贡献 $\ll N L^{O(1)}(h_f^{-1/2}+N^{-c'_\epsilon/2})$。异常特征总数只付固定对数幂，故选择足够大的 $K_1$ 即得 (14)。特别地，对与全部异常导子互素的目标，(3) 可以直接删去 $\mathcal E$。不能一般地对任意 $N$ 做此删除。即使删除，仍有 (1) 的大分母带号和要控制。

**复核重点。** §7 的大筛必须对全部提升一起使用。单独的 (15) 并不蕴含 (20)。这一加强是本次追加的纸面论证，未作整体 Lean 核验。

## 8　平移版本

同一归约也适用于素数间距。取非零偶数 $a_0$，$|a_0|\le N/6$。改令 $P$ 为 $I+a_0$ 上的真素数指示，左边用 $\sum_n B(n)P(n+a_0)$，主项改成

$$
\mathfrak S(|a_0|)\sum_n\frac{B(n)}{\log(n+a_0)}.
$$

在 (1) 和 (5) 中第二列的频率取负，目标相位中的 $N$ 换为 $a_0$。在 (11)、(14) 的最大公因数中也作相同替换，$N$ 作为规模参数及第五根筛限的基数保持不变。第二列仍以 $a$ 的正特征基展开，所以 (11) 依然使用乘积特征。

验证时在 (4) 代入 $t-n-a_0$。两个轴均在 $[N/6,5N/6]$，相位估计只需加宽固定光滑截函数。§3 的进展换成 $n\equiv-a_0$，非单位行仍须与非零 $a_0$ 共享超过第五根的素数。奇异级数的带权绝对尾部对 $1\le|a_0|\le N/6$ 一致。§7 的有限核改为在 $-n$ 取值，模 $h$ 的支持和非单位估计不变。故 (2)–(3) 和两因子加强的证明逐步适用。$j=1,a_0=2$ 给出孪生素数配对的归约，但不包含 §7 的两因子加强，也没有估出所剩带号和。
