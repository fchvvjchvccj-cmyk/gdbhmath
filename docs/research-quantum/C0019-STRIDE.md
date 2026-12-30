# C0019　在等差数列里找可能成群的例外

整理　**Le Cao**　·　[首页](../../README.md) · [总索引](../README.md) · [D76　五次方根筛与奇偶性](../five-research/D.md)

2026-12-29 · [档案](../conjectures/C0019.md) · [索引](../conjectures/README.md) · 整数和有理核对 · 有限引理 · [工作记录](../worklog/2026-12-26-rough-parity.md)

**有条件的纸面推导。** 沿用[定向标记篇](C0019-DIRECTED.md)的项目零点假设 $H$、[Droll 详细证明 v0.2.0](https://github.com/2batsloverandomartifactromps-dotcom/goldbach-frontier/blob/v0.2.0/papers/goldbach-exceptional-set-detailed-proofs.tex)（[CC BY 4.0](https://github.com/2batsloverandomartifactromps-dotcom/goldbach-frontier/blob/v0.2.0/papers/README.md)）的谱分解和能量转移、Yafu Wang [命题 5.2](https://hexagonmath.org/pdf/2612.00686v1#page=22) 和 [§3–4 的解析估计](https://hexagonmath.org/pdf/2612.00686v1#page=15)。本文改动 Wang 两光滑变量估计的目标支撑，另用 §2 列出的新旧形式理论。所有谱输入都按其解析陈述使用。没有预设哥德巴赫无表示者的结论适用于本题。

## 1　结论

沿用 $N/3<q<2N/3,\ P^-(q)>N^{1/5},\ N-q$ 为素数的真实表，$S$ 是行数，$J$ 是 $(-1)^{\Omega(q)}$ 的和，$U=\mathfrak S(N)N/(3\log^2 N)$。定义

$$
\mathcal E=\{N\in[X,2X]\cap2\mathbb Z:J-.39968 S\ge-.0011U\}.
$$

一段等差数列用 $\mathcal P=\{b+Dj:0\le j<L,\ j\in\mathbb Z\}$ 表示，$D$ 是正整数。以下允许的范围为

$$
L\le X^{.79536},\qquad D\le X^{.20466}.
 \tag{1}
$$

数列的实际跨度可以达到整个考察区间。对充分大 $X$，一致有

$$
\#(\mathcal P\cap\mathcal E)\le X^{.1599}.
 \tag{2}
$$

特别地，若 $X^{.20464}\le D\le X^{.20466}$，则每个模 $D$ 的剩余类在整个 $[X,2X]$ 中都满足 (2)。长度多出的一个端点由下述固定倍数版吸收。公差没有平方自由或素数限制。

[原来的短区间结果](C0019-DIRECTED.md)允许长度 $X^{.795}$，只按两端距离算。这里是按数列中有多少个候选位置算。对任意预先固定的常数 $C_0$，(1) 两项都可另乘 $C_0$，充分大起点可随之变动。仍未得到对整段所有偶数的 $.1599$ 上界，也没有排除单独的例外。

**可用不同的公差，还可分数覆盖。** 取支撑于 $\mathcal E$ 的任意概率 $\pi$，$1\le k\le c\log X/\log\log X$，$c>0$ 固定且充分小。对 $f=\pi^{*k}$ 的任意有限非负分解 $f=\sum_i f_i$，只要每个 $f_i$ 分别支撑在一段满足 (1) 的数列上，就有

$$
\left(\sum_i\|f_i\|_2\right)^2\ge X^{-.1599}.
 \tag{3}
$$

星号为整数加法卷积，二范数按点计。不同数列可重叠。若 $k$ 项和的支撑能被这些数列以非负权 $w_i$ 逐点覆盖，即每点覆盖总权至少为 1，记 $C=\sum_i w_i$，则

$$
\|\pi^{*k}\|_2^2\ge X^{-.1599}/C .
 \tag{4}
$$

若 $\pi$ 本身就在一条满足 (1) 的数列上，还有 $\|\pi^{*k}\|_2^2\ge X^{-.1599}$，不必除以 $k$。当 $k=1$ 并取均匀分布即得 (2)。对[整段较窄的集合](C0019-DIRECTED.md)而言，若 $C<X^{.0026}$，(4) 强于原来的 $X^{-.1625}$。它不要求所有加数沿同一个方向等距排列。

### 2.1　一个固定水平下的系数恒等式

用 [Wang 式 (3.5)–(3.9)](https://hexagonmath.org/pdf/2612.00686v1#page=15) 的正规化，$\rho_F(n)$ 是无穷远尖点的系数。若用 $\sqrt n\,\rho_F^{\rm Whittaker}(n)$ 的记号，以下的 $\rho_F(n)$ 已含 $\sqrt n$。这里 $n>0$。水平记作 $R$，中心特征平凡，$\vartheta=7/64$。

用以下标准输入。各 $n$ 无关的谱权保持原状。

* [Assing、Blomer、Li §3，特别是式 (3.3)](https://arxiv.org/pdf/2005.13915#page=8) 中固定水平的新旧形式分解。对本原水平 $Q\mid R$ 的新形式 $F$，按水平 $R$ 归一化，记移位形式为 $F_b$，$b\mid R/Q$。在 Maass 情形 $F_b(z)=F(bz)$，全纯时用相应权的归一化。$F_b$ 与 $F$ 同范数，$\rho_{F_b}(n)=\sqrt b\,\mathbf1_{b\mid n}\rho_F(n/b)$。旧空间有标准正交基 $F^{(g)}=\sum_{b\mid g}\xi_g(b)F_b$，$g\mid R/Q$，系数 $\ll_\epsilon R^\epsilon$。同一个 $F$ 的不同 $F_b$ 不要求正交。
* [Blomer、Harcos、Michel §2.1.2–3](https://www.epfl.ch/labs/tan/wp-content/uploads/2018/10/BlomerHarcosMichel_revised.pdf#page=6) 的 Hecke 乘法与特征值界。对新形式 $\rho_F(n)=\rho_F(1)\lambda_F(n)$，$|\lambda_F(n)|\le \tau(n)n^\vartheta$，$\tau$ 为约数个数。素数幂递推的次项系数是 $\chi_Q(p)=\mathbf1_{p\nmid Q}$。全纯谱的指数可取零。
* 连续谱在固定实参数上用本原特征对的 Eisenstein 级数。见 [Assing、Blomer、Li 第 11 页](https://arxiv.org/pdf/2005.13915#page=11) 和 [Young 引理 8.3](https://arxiv.org/pdf/1710.03624#page=22)、[§8.5](https://arxiv.org/pdf/1710.03624#page=26)。两移位内积公式取同一移位即同范数，正交化仍适用。系数由两条特征和虚幂作约数卷积，满足同样递推和更小的特征值上界。谱二次和与所选正交基无关。

设系数 $a_m$ 只在 $M<m\le2M$ 且 $d\mid m$ 时有值。先处理一个旧移位 $b$。取 $u=(b,d),\ b'=b/u,\ d'=d/u$，则 $b\mid dn$ 当且仅当 $b'\mid n$。有

$$
\boxed{\displaystyle
 \sum_m a_m\rho_{F_b}(m)=\sqrt u\sum_{\ell\mid d'}
        \mu_{\rm Mob}(\ell)\chi_Q(\ell)\lambda_F(d'/\ell)
               \sum_j a_{d\ell j}\rho_{F_{b'}}(j).}
 \tag{5}
$$

确实，在左边写 $m=dn,\ n=b'h$，得 $\sqrt b\sum_h a_{db'h}\rho_F(d'h)$。对每个素数幂用递推，或对 Hecke 乘法反演，得到

$$
\rho_F(d'h)=\sum_{\ell\mid(d',h)}
       \mu_{\rm Mob}(\ell)\chi_Q(\ell)\lambda_F(d'/\ell)\rho_F(h/\ell).
$$

取 $j=b'h/\ell$，再放回 $F_{b'}$。这一步收回 $\sqrt{b'}$，只余 $\sqrt u$。因 $b\mid R$，最终代价不超过 $(d,R)^{1/2}d^\vartheta$ 乘约数函数固定次幂。公式 (5) 使用的是旧形式本身的傅里叶展开，没有在坏素数处擅自将旧形式当作 Hecke 特征形式。

### 2.2　对两个谱下标的估计

令 $U_0\ge1$ 为谱参数，与 §1 的 $U$ 区别开。沿用 Wang 定义

$$
G_R(a)=\sum_{m,n}|a_ma_n|(R,m,n)^{1/2},\qquad
 \mathcal D_R(a;U_0)=\|a\|_2+\frac{(MU_0)^{1/4}}{\sqrt R}G_R(a)^{1/2}.
$$

在 Wang 命题 3.1 的三个普通谱平方均值和例外谱加权平方均值中，若 $a$ 支撑于 $d$ 的倍数，取平方根后可以改用

$$
\mathcal D_{R,d}(a;U_0)=(R,d)^{1/2}d^\vartheta\left(
   \|a\|_2+\frac{(MU_0/d)^{1/4}}{\sqrt R}G_R(a)^{1/2}\right)
 \tag{6}
$$

代替 $\mathcal D_R$，仍带原来的任意小幂因子。普通谱取 $U_0=1$，保留高度因子。

证明时先固定 $Q,g,b,\ell$，用 (5) 和特征值上界。对所有相应的新形式，$F_{b'}$ 在各自的旧空间中都是单位向量，不同本原形式的旧空间正交。故可由 Bessel 不等式把系数的平方和放大到整个水平 $R$ 的平方和，谱参数不变。连续谱逐个参数作相同操作后积分。新的序列 $a'_j=a_{d\ell j}$ 具有 $\|a'\|_2\le\|a\|_2,\ G_R(a')\le G_R(a)$，长度尺度为 $M/(d\ell)$。有贡献时该尺度至少为 $1/2$。对新序列用原命题 3.1，最后用三角不等式合并 $Q,g,b,\ell$，这只有 $(Rd)^{o(1)}$ 项。由此得到 (6)。

在[王文定理 3.2 的证明](https://hexagonmath.org/pdf/2612.00686v1#page=16)中，先完成两变量 Fourier 分离。无穷远一端的相位变化仅将 $a_m$ 乘模为 1 的数，仍支撑在 $d$ 的倍数。以 (6) 替换原命题 3.1 这一步。另一尖点使用的估计和核的尺度都不改变。于是设 $C_*=H\sqrt R,\ MJ_0\le C_*^2$，$M,J_0\ge1/2,\ H\ge1$，定理中两频 Kloosterman 均值的上界可取

$$
(2+RHMJ_0U_0)^\epsilon\|w\|_{C^6}
 C_*\sqrt{1+J_0/R}\,\|\beta\|_2
        (1+H^2/(MU_0))^\vartheta\mathcal D_{R,d}(a;U_0)
 \tag{7}
$$

乘依赖 $\epsilon$ 的常数。这里 $\beta$ 是另一序列，$w$ 是定理所用的光滑权。特别地，核外的 $M$ 和假设 $MJ_0\le C_*^2$ 都用原值。只在谱二次和内部缩短系数支撑。

## 3　额外公因子费用如何平均掉

回到[王文 §4 第 3、4 步](https://hexagonmath.org/pdf/2612.00686v1#page=19)的水平 $R=c_0n_1n_2$，$n_i\asymp F_0,\ g=(n_1,n_2)$。$c_0$ 为固定的小因子。让 $n_i$ 从 1 到 $T=\lfloor 2F_0\rfloor$ 只放大所需的非负和。以下对任意正整数 $d$ 成立，

$$
\begin{aligned}
  \sum_{n_1,n_2}(R,d)&\le c_0 T^2\tau(d)^2,\\
  \sum_{n_1,n_2}g(R,d)^{1/2}
      &\le \sqrt{c_0}\,T^2(1+\log T)\tau(d)^4 .
 \end{aligned}
 \tag{8}
$$

第一项由 $(R,d)\le c_0(n_1,d)(n_2,d)$ 和 $\sum_{n\le T}(n,d)\le T\tau(d)$。第二项将 $g$ 换为共同约数 $k$ 的和，各 $\sqrt{(n_i,d)}$ 换成共同约数的平方根之和。对 $k\mid n_i,\ a_i\mid n_i$ 有至多 $T/[k,a_i]$ 个位置，方括号表示最小公倍数。因此除去 $\sqrt{c_0}T^2$ 后的上界为

$$
\sum_{a_1,a_2\mid d}\frac1{\sqrt{a_1a_2}}
     \sum_{k\le T}\frac{(k,a_1)(k,a_2)}{k}.
$$

再按 $p\mid a_1,\ q\mid a_2$ 展开两个公因子，$[p,q]\mid k$ 且 $pq/[p,q]=(p,q)\le\sqrt{a_1a_2}$。对四个约数求和即得 (8)。

设 $a_m$ 不依赖 $n_1,n_2$，指标大小及 $c_0,d$ 都在局部尺度 $x$ 的固定幂内。由 (8) 第一项与 Cauchy 不等式，

$$
\sum_{n_1,n_2}(R,d)^{1/2} G_R(a)
   \ll c_0T^2 x^{o(1)}\|a\|_1^2.
$$

确实，固定 $m,n$ 后，分别用 $d$ 和 $(m,n)$ 代入第一项再取几何平均即可。与 (8) 第二项配合给出

$$
\begin{aligned}
 \sum_{n_1,n_2}\sqrt g\,(R,d)^{1/2}
   &\ll c_0^{1/2}T^2x^{o(1)},\\
 \sum_{n_1,n_2}\sqrt g\,(R,d)^{1/2}G_R(a)^{1/2}
   &\ll c_0^{3/4}T^2x^{o(1)}\|a\|_1 .
 \end{aligned}
 \tag{9}
$$

第一行也可直接用 $\sum g\ll T^2(1+\log T)$。第二行是在 Cauchy 的两个因子中各留 $(R,d)^{1/4}$。用最大公因子的一致逐项上界会丢掉这里所需的节省。

## 4　把普通长度改为数列里的项数

这一节只更新[王文定理 1.3(b)](https://hexagonmath.org/pdf/2612.00686v1#page=6)中目标集的形状。以 $x$ 为局部尺度。保留其余条件，包括短变量系数的[式 (4.1)](https://hexagonmath.org/pdf/2612.00686v1#page=17)、两个光滑变量各取常数或对数、总乘积区间、宽 Farey 高度和大谱阈值 $\eta$。只需以下参数，

$$
\alpha_0=.15987,\quad y=.278774,\quad
 \kappa=.20464,\quad \sigma=10^{-7},\quad
 \lambda=\alpha_0-\sigma=.1598699 .
 \tag{10}
$$

短变量尺度 $Y\le x^y$，大谱高弧下限取 $x^{1/60}$。目标 $A\subset[x,2x]$，$m=\#A\ge x^{\alpha_0}$，且 $A$ 在满足 (1) 的数列中，允许常数倍。令公差 $D=x^\delta$，取

$$
s=\max(\sigma,\kappa-\delta),\qquad
 \kappa\le s+\delta\le .2046601+o(1).
 \tag{11}
$$

### 4.1　差的频率与截断

将目标按直径至多 $x^{1-s}$ 分块，记非空部分为 $A_i$。若 $s>\sigma$，则 $D x^{.79536}=x^{1-s}$，只需有界多个块。否则全段也只有 $O(x^\sigma)$ 块，常数倍已计入。沿用原证明的正主控函数

$$
V_A(\xi)=\frac1{\eta^2 m}
        \sum_i\frac{|\widehat{\mathbf1_{A_i}}(\xi)|^2}{\# A_i}
          =\sum_f v_f\,\mathrm e(f\xi).
$$

它在 $|\widehat{\mathbf1_A}|\ge\eta m$ 上至少为 1。每个固定差在块内至多出现 $\# A_i$ 次，所以

$$
v_f\ge0,\quad \sum_f v_f=\eta^{-2},\quad
 \max_f v_f\ll\eta^{-2}x^{-\lambda},\quad
 v_f\ne0\Longrightarrow |f|\le x^{1-s},\ D\mid f .
 \tag{12}
$$

这里同时保留实际差的长度与公差整除信息。取 $s$ 的极小下限是为了保证后面的 $MJ_0\le C_*^2$，即便数列横跨整个区间也不直接取 $s=0$。

在原证明第 2 步，标记光滑变量有一边的尺度超过 $x^{(1-\alpha_0)/2+r}$ 时，合并另外两边的普通 I 型界只需 $m\ge x^{\alpha_0}$。以下 $r>0$ 是任意取得充分小的光滑及分壳参数。其余情形，宽 Farey 低分母或大公因子部分的非主项平方积分为 $O(x^{1-r+o(1)})$，使用 (4.1)，这一步在乘 $V_A$ 之前完成。原证明的平滑替代、单位均值及边界误差均未使用 $A$ 的形状，范围仍由 $\alpha_0<1/6,\ y<1/4+9\alpha_0/50<7/25$ 保证。

### 4.2　代入两频均值

在[原证明第 3–4 步](https://hexagonmath.org/pdf/2612.00686v1#page=19)保留的分母壳，固定其五个约数下标和 $g_0\mid V,\ V\le x^r$，写 $q=g_0h,\ c_0=V/g_0,\ h\asymp H$，$x^{1/2-2r}/2\le H\le\sqrt x$。两次 Poisson 求和和单位提升后，非零差频率只留 $g_0\mid f$。写 $m'=|f|/g_0$，则

$$
d=\frac{D}{(D,g_0)}\mid m',\qquad D x^{-r}\le d\le D .
 \tag{13}
$$

注意 $d$ 对整壳固定。各符号和二倍段 $m'\asymp M$ 上，系数序列 $a_{m'}$ 是 $v_{\pm g_0m'}$ 乘单位相位，独立于 $n_1,n_2$。由 (12) 得 $\|a\|_1\le\eta^{-2}$，$\|a\|_2\ll\eta^{-2}x^{-\lambda/2}$，$M\le x^{1-s}$。

短变量约去固定公因子后的长度记作 $F_0$，$x^{\alpha_0-3r}\ll F_0\le x^y$。沿用原文行列式 $k_1n_2-k_2n_1$ 的分组。$|k_i|\ll F_0 x^{25r}$，其非零行列式二倍段尺度 $J_0\ll F_0^2x^{25r}$，对应系数的二范数至多 $F_0\sqrt g\,x^{O(r)+o(1)}$。由 $R=c_0n_1n_2$，

$$
J_0/R\ll x^{25r},\qquad
     MJ_0/(H^2R)\ll x^{-s+29r}<1 .
$$

最后一步先取 $29r<\sigma/2$。取 $U_0=x^{1-s}/M$，于是 $(1+H^2/(MU_0))^\vartheta\ll x^{s\vartheta}$。将 (7) 代入并用 (9) 求和。和原文一样先除去共同的提升因子 $g_0$，再除以 $H^2F_0^2$，非退化项上界为

$$
\begin{aligned}
 &\ll\eta^{-2}x^{s\vartheta+O(r)+o(1)}
 \frac{F_0^2}{H}d^\vartheta
     \left(x^{-\lambda/2}+\frac{x^{(1-s)/4}}{d^{1/4}F_0}\right)\\
 &\ll\eta^{-2}x^{O(r)+o(1)}
 \left(x^{2(y-1/4)+\vartheta(s+\delta)-\lambda/2}
       +x^{y-1/4-(1/4-\vartheta)(s+\delta)}\right).
 \end{aligned}
 \tag{14}
$$

(9) 的 $c_0$ 幂次已用 $c_0\le x^r$ 吸收。第一项对 $d$ 用上界，第二项用下界，不能分别从两项中同时拿足整个 $d^{1/4}$ 的节省。对照 Wang 式 (4.2)，现在两项中都出现 $s+\delta$。

退化项直接按原文分开。差与行列式都为零时用 $v_0$，得指数 $-\lambda$。差为零而行列式非零时，Ramanujan 和的绝对值不超过模数与该行列式的最大公因数，合计指数 $2(y-1/4)-\lambda$。只有行列式为零时，用 $\sum v_f=\eta^{-2}$ 和零行列式纤维数，另有 $H^{-1}$ 节省。这里同样略去 $\eta^{-2}x^{O(r)+o(1)}$ 因子。

两条主要不等式如下，取固定倍数导致的 $o(1)$ 另计。

| 项 | 最不利的 $s+\delta$ | 指数上界 |
| --- | ---: | ---: |
| (14) 第一项 | .2046601 | $-.0000022515625$ |
| (14) 第二项 | .20464 | $-.0000035$ |
| 差为零、行列式非零 | 无关 | $-.1023219$ |

先固定参数再把 $r$ 取得足够小，原文的固定次导数、分壳和求和成本都可吸收。还原 $(D'_1D'_2/H)^2$、$g_0$、$H^2F_0^2$ 和宽度 $O(x^{-1+r})$ 的积分，同原证明得到某个 $\zeta>0$ 使

$$
\int_{\{|\widehat{\mathbf1_A}|\ge\eta m,\ \mathcal B\ge x^{1/60}\}}
         |T(\xi)|^2\,d\xi\ll\eta^{-2}x^{1-\zeta}.
 \tag{15}
$$

这里 $T$ 与王文定理 1.3(b) 中的两光滑变量和完全相同。固定整数前缀乘一枚区间素数的短序列仍使用该定理末句对 (4.1) 的核查。我们改变的是证法中的主控函数和固定水平谱估计。直接将 (1) 的公差上限改为 $x^{.205}$，(14) 第一项在 $s+\delta=.205$ 已为正，本文未使用这种放宽。

## 5　接回原有证书

沿用[定向标记篇第 2–6 节](C0019-DIRECTED.md)的短组 $t=.1599,\ v=.27877,\ c_0=.34$，此处的 $c_0$ 为原表的切面。§4 代替那里的两光滑变量估计。短组里的定向三因子估计本来就用 Wang 命题 5.2 的整段参数 $\alpha_0=.15987$，没有用目标直径带来的加强。普通标记、停止项、主项、切面和反射比较均不变。短表的 286 种行和 33 列给出主项上端小于 $-.00124954$。仍可选固定精度吸收 $.0011$ 以外的余量。

为说明 (3) 的量词，取任一局部尺度 $x\asymp X$ 上同一个偏差方向的非空目标子集 $A$，$\nu$ 为其均匀概率，$F=\nu^{*k}$。反设 $F=\sum_i F_i$ 是如 §1 所述的分解，且 $\sum_i\|F_i\|_2\le x^{-a/2}$，取 $a=.159885$。于是 $\|F\|_2^2\le x^{-a}$。每个 $F_i$ 按长度 $x$ 切段。因 $F$ 的支撑直径为 $O(kx)$，每片至多切成 $O(k)$ 段。各段二范数的总和至多 $O(\sqrt k)x^{-a/2}$。平移每段到 $[x,2x]$ 后保留了原公差和 (1) 的常数倍。只在使用谱模的估计时作此平移。

按[超水平集的混合](C0019-BRIDGE.md)把每段精确写成非负组合。少于 $x^{\alpha_0}$ 个点的层在段内嵌套，合计质量至多 $O(\sqrt k)x^{(\alpha_0-a)/2}$。取 $\eta_0=(1+\log(2x))^{-5}$，当 $k\le c\log X/\log\log X$ 且 $c$ 足够小时，这个质量小于 $\eta_0^k/2$。其余每层可用 (15) 或命题 5.2。若 $\sigma_1$ 是相应高弧平方测度，固定一层的均匀概率 $\nu_B$ 满足 $\sigma_1\{|\widehat\nu_B|\ge u\}\le D_1/u^2$，在 $G=\{|\widehat F|\ge\eta_0^k\}$ 上按分布函数积分给

$$
\int_G |\widehat\nu_B|\,d\sigma_1\le2\sqrt{D_1\sigma_1(G)} .
$$

组合系数总和至多 1，三角不等式给 $\sigma_1(G)\le16D_1\eta_0^{-2k}$。这部分不依赖分解的项数。固定前缀增长和光滑费用按定向篇先取足够小，$c$ 再压小。其余谱预算只用原 $A$ 的直径 $O(x)$ 和 $\|F\|_2^2\le x^{-a}$，遂得同方向矛盾。

对任意概率 $\pi$，先按有限偏差方向取最重一部，删去单点质量低于 $X^{-2}$ 的部分，再作二进分层，可得某个均匀概率 $\nu$ 逐点满足 $\pi\ge c_1\nu/\log X$。故 $f=\pi^{*k}\ge(c_1/\log X)^kF$。把每个 $f_i(n)$ 乘 $F(n)/f(n)$，零分母处取零，就得到 $F$ 的非负分解。由 $t-a>0$，进一步缩小 $c$ 可把上述损失及一个 $O(k)$ 因子一并吸收，得 (3)。若 $\pi$ 本身就在一条数列上，则和在同一公差的至多 $O(k)$ 段数列内，Cauchy 的损失也由这一余量吸收。

最后用本地[按方向的分数覆盖](../assets/WEIGHTED-DIRECTION-COVER.md)的分摊思路。这里只需给定的权重，不限制同一方向使用次数。令 $m(n)=\sum_{i:n\in\mathcal P_i}w_i\ge1$，取 $f_i(n)=w_i\mathbf1_{n\in\mathcal P_i}f(n)/m(n)$。只在支撑内取值。略去零权项，

$$
\left(\sum_i\|f_i\|_2\right)^2
        \le C\sum_i\|f_i\|_2^2/w_i
        = C\sum_n f(n)^2/m(n)\le C\|f\|_2^2.
$$

由此得 (4)。例如单点支撑允许全部这些结论，故无法借此推出该单点不存在。

## 6　复核范围

程序以整系数多项式和人工构造的局部系数检验 (5)，包含坏素数和公因子，按有限区间核对 (8) 中的约数比较、同差分块、(13) 和指数余量。另读取原短表已有质量区间，核对 81796 项比较及主项上端，未重复积分。Lean 的 25 条引理包含一般素数幂递推、除去公因子的指标变化、若干费用不等式与参数。没有形式化外部谱理论、(6)–(9) 的完整推导、(15) 或解析转移。
