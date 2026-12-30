# C0019　用小因子区间单独限制各层一同偏离的例外

整理　**Le Cao**　·　[首页](../../README.md) · [总索引](../README.md) · [D66　五次方根筛与奇偶性](../five-research/D.md)

2026-12-29 · [档案](../conjectures/C0019.md) · [索引](../conjectures/README.md) · 有理及整数复核 · 有限引理 · [记录](../worklog/2026-12-26-rough-parity.md)

**只针对一种情形。** 如果一个越线集合沿所有固定素因子大小区间都呈现[同一个交替比例](C0019-REFLECTION.md)，那么在下面的解析输入下，它到 $X$ 的个数为 $O_\epsilon(X^\epsilon)$，这里 $\epsilon>0$ 可任意小。该结论也适用于前篇的全部指定合数整除读数沿这个集合趋零的情形。没有假定这个集合一定存在。

还有一个可定量检查的版本。指定任意小的正指数后，除去至多相应幂次的偶数，**每个大越线点上有一个预先指定的、只用合数配对的带号整除读数大于 $.8$**。更换指数时要换读数。同一批全部越线点的计数上界仍见[定向标记](C0019-DIRECTED.md)。没有把该上界一并降至任意小幂，也没有排除单点。

计数结论使用项目的狄利克雷零点条件，以及 Andrew D. Droll [详细证明 v0.2.0](https://github.com/2batsloverandomartifactromps-dotcom/goldbach-frontier/blob/v0.2.0/papers/goldbach-exceptional-set-detailed-proofs.tex)（[CC BY 4.0](https://github.com/2batsloverandomartifactromps-dotcom/goldbach-frontier/blob/v0.2.0/papers/README.md)）的整侧素数乘积盒、模型和能量估计，具体范围见 §4。逐个偶数的代数与读数误差 §2–3 不用这组输入。

## 1　只另看一种二因子配对

沿用[双向反射](C0019-REFLECTION.md)的归一化，$N$ 为偶数，$I=(N/3,2N/3)$，$L=\log N$，$U=\mathfrak S(N)N/(3L^2)$，

$$
[B,C]=U^{-1}\sum_{q\in I} B(N-q)C(q).
$$

$Y_j$ 是最小素因子大于 $N^{1/5}$ 且恰有 $j$ 个素因子的整数，计重数。$P=Y_1$，$V=Y_2/y,\ y=b_2(5)=\log4$。$z=b_3(5),\ f=b_4(5)$。取 $0<\theta\le1/6$，令

$$
u=\theta/8,\qquad v=7\theta/8,\qquad
 W_\theta(q)=
  \sum_{\substack{q=\ell p,\ \ell,p\ {\rm prime}\\ N^u<\ell\le N^v}}
       \frac{\log\ell\log p}{(v-u)L^2},\qquad H_\theta(N)=[V,W_\theta].
 \tag{1}
$$

$v<1/5$。在充分大的中央区间中，小因子与大因子绝无混淆。$W_\theta$ 的单列质量恰为 1，指 $\sum_{q\in I}W_\theta(q)\sim N/(3L)$。乘上的两个对数恰好消去素数密度的两个倒数。

对任意固定 $\tau>0$，令

$$
\mathcal B_{\theta,\tau}(X)=
 \{N\in[X,2X]\cap 2\mathbb Z: |H_\theta(N)-1|\ge\tau\}.
$$

在上述计数输入下，对充分大 $X$，有

$$
\#\mathcal B_{\theta,\tau}(X)\le X^\theta,\qquad
 \|\pi^{*k}\|_2^2\ge X^{-\theta}\quad
 (1\le k\le c_{\theta,\tau}\log X/\log\log X).
 \tag{2}
$$

$\pi$ 是此集合上的任意概率，左边为两组各 $k$ 次独立取样等和的概率。不存在点时后半项没有要检查的概率。$k=1$ 取均匀概率即给数量界。

**为何专门抓住交替比例。** 在满足[前篇 (11)](C0019-REFLECTION.md)的一列越线点上，$H_\theta(N)=x_N+o(1)$，$x_N=[P,P]\le .598851119+o(1)$。这一项是两侧层数之和为偶数的情形。因 $\theta$ 固定，(1) 的份额权可以用固定内部盒从两面逼近。故最终 $H_\theta(N)<.60$，可取 $\tau=.4$。即便只知道 $x_N\le .59886$ 且 $|H_\theta-x_N|\le .001$ 也够。对满足交替比例的**同一个集合**，逐个选 $\theta$，用 (2) 按二倍区间相加即得开头的任意小幂结论。这里没有把逐个 $\theta$ 的起点当成一致起点。

## 2　用整除次数区分另外的越线点

沿用前篇 (6) 的

$$
\begin{aligned}
 t&=.39968,\quad \kappa=938/2187,\quad b=1+z+\kappa(y+f),\quad
 d=1+z-\kappa(y+f),\\
 \mathcal D&=P+Y_3-\kappa(Y_2+Y_4),\qquad R=R_{18},\\
 \Delta&=[P,R]+[V,R]-2B_{18},\qquad |\Delta|\le 2h+o(1),\quad h=.00000013 .
 \end{aligned}
$$

这里 $R_s$ 表示没有不超过 $N^{1/s}$ 的素因子，$B_s$ 为其单列质量。令

$$
F=R-P-Y_3+\kappa Y_4,\qquad
 L_{\theta}(V)=2-H_\theta-[V,P],\qquad
 \mathcal C_\theta=-L_2(F)/y+L_3(V)+\kappa L_4(V)-bL_{\theta}(V).
$$

$F,V$ 为两种合数列，$L_j$ 定义见[前篇 (4)](C0019-REFLECTION.md)。有精确恒等式

$$
-\frac{J-tS}{(1+t)U}=[P,\mathcal D]=d+b(H_\theta-1)+\Delta-\mathcal C_\theta.
 \tag{3}
$$

确实，前篇 (7) 中令 $p=q=0$，其 $F$ 为本篇 $F+bV$。再把 $X=[V,V]$ 换成 $H_\theta$，用 $L_2(V)/y-L_\theta(V)=H_\theta-X$ 补回差额。

### 2.1　不用投影的读数

保持[逐层合并 (2)、(6)、(8)](C0019-TELESCOPE.md)的定义，以 $R_{i,N}^{B}$ 表示源列改为 $B$ 的整段读数，全部使用

$$
E_N^B(m)=\sum_{\substack{q\in I\\m\mid q}}B(N-q)
                   -\frac{\sum_{q\in I}B(q)}{\varphi(m)},\qquad (m,N)=1.
$$

实际配对只需 $B=F,V$。取单纯形 $\Delta_j$ 上均匀概率 $\pi_j$，期望写作 $P_j$。定义

$$
\begin{aligned}
 f_j(s)&=\frac{\mathbf1_{\min s_i>1/5}}{j!(j-1)!\prod_i s_i}
           &&(j=2,3,4),\\
 f_{\theta}(s_1,s_2)&=\frac{\mathbf1_{u<\min(s_1,s_2)\le v}}{2(v-u)} .
 \end{aligned}
$$

$f_\theta$ 的均值为 1，方差为 $2/(3\theta)-1$。用 $\log q$ 替换 $\log N$ 作份额分母，只改变两个宽度为 $O(1/L)$ 的边界及相对 $O(1/L)$ 的权重。由[反射 §2](C0019-REFLECTION.md)的上界和固定薄带逼近，在极限密度中仍为 $f_\theta$。

对 $a=2,3,4,\theta$，设起始层 $j_a$ 分别为 $2,3,4,2$。$G_{a,i}$ 在 $i<j_a$ 取零，在 $i=j_a$ 取 $f_a$，以后按 $\mathcal T_i$ 递推，即平均合并任意两份。给定 $C\ge8$，取

$$
M=1+\left\lceil C/\sqrt\theta\right\rceil,\qquad
 Z_{\theta,C}(N)=\sum_{i=1}^{M-1} i!\left\{
 R_{i,N}^{F}(1-G_{2,i}/y)
 +R_{i,N}^{V}(1+\kappa y+G_{3,i}+\kappa G_{4,i}-bG_{\theta,i})
 \right\}.
 \tag{4}
$$

此处每个 $R$ 均按[前篇 (9)](C0019-REFLECTION.md)的固定规则截去模数顶端。为避免同名字母，令该处的系数上界取

$$
C'=\sum_{i=1}^{M-1} i!\left(1+4/y+1+\kappa y+4+4\kappa+b/(2(v-u))\right),
 \qquad \eta=10^{-66}(1+C')^{-2}.
$$

于是 $\sqrt N e^{-\sqrt L}<m<N^{1-\eta}$，配对项两端均为合数，截顶损失的上极限小于 $10^{-10}$。所有函数及整数 $M$ 都先于 $N$ 固定。

### 2.2　误差

不作多项式投影，直接对四项用[逐层合并 (8)](C0019-TELESCOPE.md)。在第 $i$ 层得到的权为 $G_{a,i}-P_{j_a}(f_a)$，因为常数项从第一层就开始扣。代入 $\mathcal C_\theta$ 即得 (4)，其中 $b-z-\kappa f=1+\kappa y$。第 $M$ 层剩余项用**方差**，合并保持均值，故 (7) 的连乘可以直接乘起始方差。令 $s_j^2=j(j-1)\operatorname{Var}_{\pi_j}(f_j)$。源列 $F,V$ 的密度宽度可分别取 $h+4(1+\kappa)$ 和 $4/y$。由[反射 (5)](C0019-REFLECTION.md)的同一论证，

$$
\begin{aligned}
 \limsup_N |\mathcal C_\theta-Z_{\theta,C}|
 &\le 10^{-10}+
 \frac{a_1+a_2/\sqrt\theta}{\sqrt{M(M-1)}},\\
 a_1&=\frac{h+4(1+\kappa)}{2y}s_2+\frac2y(s_3+\kappa s_4)<7.033,\\
 a_2&=\frac{2b}y\sqrt{4/3}<3.344.
 \end{aligned} \tag{5}
$$

由 $\sqrt\theta<.409$ 和 $(M-1)\sqrt\theta\ge C$，分式严格小于 $6.23/C$。

## 3　同一个偶数上的两个选择

由 (3)–(5)，对每个充分大的偶数，**不使用** (2) 的前提就有

$$
\left|Z_{\theta,C}-d-\frac{J-tS}{(1+t)U}-b(H_\theta-1)\right|
       <6.23/C+.000001 .
 \tag{6}
$$

特别地，若 $J>tS$，则 $H_\theta<.99999$，或 $Z_{\theta,C}$ 超过下表所列门槛。用 $d>.80512,\ b<2.008$，逐行比较 $.80509-6.23/C$ 即可。若 $H_\theta\ge.99999$，可同时得到全部九个结论。

| $C$ | 8 | 12 | 16 | 21 | 30 | 60 | 120 | 1300 | 13000 |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| $Z_{\theta,C}$ 严格下限 | .026 | .285 | .415 | .508 | .597 | .701 | .753 | .8 | .8046 |

例如取 $\theta=.01$。在 (2) 的解析输入下，除去 $[X,2X]$ 中至多 $X^{.01}$ 个偶数，每个越线点都要求 211 层的读数大于 $.508$，13001 层的读数大于 $.8$。这两个层数是固定权重生成式的参数。没有给出对应的有效起点，也没说如此大的系统适于逐数展开。

更强的是，在 (2) 的例外之外，取 $\tau=10^{-5}$ 后 $Z_{\theta,C}$ 与 $d+(J-tS)/((1+t)U)$ 的差小于 $6.23/C+.00003$。因此单独压低带号读数仍然需要额外的数学信息。不能把“读数大的点”也计入 (2) 已压小的集合。

## 4　小因子区间为什么能另取任意小的指数

这里证明 (2)。[原来的定向证明](C0019-DIRECTED.md)需要在标记的一侧筛掉小素数。现在这一侧的两个因子已经分别给定，可直接把较小素数作为 II 型短侧，完全省去筛的停止前缀。须另行解决模型模数比小素数还大的问题。

### 4.1　参数和配对窗口

用[两种尺度和梯形窗](C0019-TENSOR.md)，局部尺度记为 $x\asymp X$，$L_x=1+\log(2x)$。将 $W_\theta$ 一侧的整数 $n$ 限于固定区间 $K\subset[.3x,.8x]$，整侧为 $m=N-n$，在所选梯形窗的恒一段。先取固定的足够窄内外近似

$$
u',v'\text{ 分别接近 }u,v,\qquad
 1/5\text{ 的两端近似均大于 }.18 .
$$

在右边使用非负权

$$
W(n)=\frac{\mathbf1_K(n)}{(v-u)\log x}
     \sum_{\substack{n=\ell p,\ \ell,p\ {\rm prime}\\x^{u'}<\ell\le x^{v'}}}
        \log\ell\log p .
 \tag{7}
$$

整侧用 Droll `prop:prime-box-whole` 中的二因子盒，乘 $\log x$ 和 $1/y$，含原梯形窗。盒按两个位置计后除以 2。该命题的辅助下限参数取 $7/50$，与下述 $\theta$ 无关。平方行只损失 $O(\sqrt x(\log x)^2)$。两侧均在真实非负和上作内外夹逼，左右乘的两个对数按 $(\log x)^2/L^2=1+O(1/L)$ 恢复到 (1)。

取

$$
a=15\theta/16,\quad r=\theta/32,\quad \lambda=\theta/512,\quad
 \varepsilon=\theta/16384,\quad \nu=\theta/32,\quad R_*=\lfloor x^{2\nu}\rfloor .
 \tag{8}
$$

有 $11\varepsilon<\lambda,\ 4\lambda+6\varepsilon<r,\ 2\lambda<1/8$。取上述逼近足够窄使

$$
\max(r,2\nu)<u'<v'<a-\lambda<a<\theta,\qquad v'<1/5 .
$$

使用 Droll 的一般转移 `prop:general-branch-closing`、`prop:general-energy-transfer`，其参数为 $0<a<1/2$，低弧高度 $x^\nu$。**不**将原文后面为特定标记筛附加的 $a>1/30$ 直接删去套用。这里按一般转移的条件逐项核查。

### 4.2　模型模数也要跟着缩小

令 $g_R$ 为 Droll `eq:model-defs` 的截断 Ramanujan 模型。原二因子整侧 $B$ 有剖面 $\rho$，$\|\rho\|_{\rm BV}\ll1$，$\rho(m)=\mu_B w(m)+O(1/\log x)$，其中 $\mu_B$ 是近似盒的质量，随近似收紧趋向 1。此处改用

$$
F=\widehat{B-\rho g_{R_*}},\qquad
  F_d=\widehat{B-\rho u_d},\qquad
  u_d(m)=d\mathbf1_{(d,m)=1}/\varphi(d)
$$

在 $1\le m\le2x$ 上定义，与 §2 的合数列 $F$ 分属不同局部记号。这样 (7) 中两枚素数均大于 $R_*$。检查一般转移中的四项整侧条件。

1. `(N)` 由 Parseval、两侧 $O(\log x)$ 的点值及 `lem:model-properties` 第 3 项给出 $\|F\|_2\|\widehat W\|_2\ll x L_x^2$。取 $K_0=2$，大谱阈值 $\eta_0=L_x^{-5}$。
2. `(L)` 对低于 $x^\nu$ 的全部弧成立。原截点 $R_0=\lfloor x^{1/30}\rfloor$ 在高度小于 $x^{1/60}$ 上有全域平方积分 $\ll x^{1-1/200}$。由 $\nu\le1/60,\ 2\nu\le1/30$，在现在低弧的相应既约分数 $c/q$ 处 $q\le R_*$。对分数偏移量 $\beta$ 有 $|\beta|\le(2qR_0)^{-1}$。将 `lem:model-properties` 第 4 项用于 $R_*,R_0$ 的每个前缀，主项相同，作分部求和乘 $\rho$ 后差为 $O(L_x^3 x^{1/30})$。将该平方界乘以不超过 1 的低弧测度，仍有足够节省。
3. `(E)` 用同一引理第 5 项对 $R_*$ 作全圆步长包络，任取固定 $0<2\epsilon_{\rm env}<\nu$。这一步未要求 $a>1/30$。
4. `(Wn)` 中的函数 $F_d$ 根本没有改动。采用原二因子盒的 `(WF4)`，$\kappa_0=1/8$。严谨地说，在 `prop:prime-box-whole` 中只须先取该文允许的一组固定参数，例如指数 $1/5$ 和充分小的分解参数。所取的全域低弧界、范数和步长窗界对目标子集没有限制，随后单独用于 (8)。

在 (7) 将 $\ell,p$ 分成二进盒，$\ell$ 的尺度 $J$ 满足 $x^r/2<J\le x^{a-\lambda}/4$。两段乘积的下尺度至多 $2x$，大段下尺度至少 2。总乘积区间 $K$ 由 `lem:mode-separation` 分离。一种直接做法是把 $\ell$ 的下标与依赖 $p$ 的上端下标作整数比较，对差用长度超过二倍下标范围的循环群展开，系数绝对和 $O(L_x)$。区间是两个上端之差。故每个矩形的模式系数绝对和以及两个因子序列的上确界均至多 $x^\varepsilon$，共有 $O(L_x^2)$ 个矩形。`(D)` 中薄项为零，没有 I 型余项。

### 4.3　模型卷积的主项

对每个 $d\le R_*$ 和每个固定 $\ell$ 有 $(\ell,d)=1$。给定剩余类，$p$ 只落在一个区间和一个剩余类。该类若非既约则无贡献。对既约类，按项目零点条件的素数等差数列估计，(7) 在 $K$ 中任一前缀的剩余类总量与前缀总量除以 $\varphi(d)$ 之差至多

$$
\ll_\theta L_x^{O(1)}\sum_{\ell\le x^{v'}}\sqrt{x/\ell}
   \ll_\theta x^{(1+v')/2} L_x^{O(1)}.
$$

系数 $1/(v-u)$ 固定，和可以放宽到整数。乘模型绝对系数和 $O(R_* L_x^2)$ 后仍有幂节省。对 (7) 的总质量，用素数定理和 $\sum_{x^{u'}<\ell\le x^{v'}}(\log\ell)/\ell=(v'-u')\log x+o(\log x)$，得 $(v'-u')|K|/(v-u)+o(x)$。

故由模型恒等式及有限分部求和，在本区间的恒一窗上

$$
((\rho g_{R_*})*W)(N)
   =\mathfrak S(N)\left(\mu_B\,\frac{v'-u'}{v-u}|K|+o(x)\right).
 \tag{9}
$$

用 $\mathfrak S_{R_*}(N)=\mathfrak S(N)+o(1)$ 对偶数一致。可由 $|c_q(N)|\le(q,N)$ 和 $1/\varphi(q)^2\ll_\epsilon q^{-2+\epsilon}$，提取 $R_*^{-1/2}$ 后按 $d\mid N$ 求和，总损失至多 $R_*^{-1/2}x^{o(1)}$。内外近似的总误差先固定为 $\tau$ 的足够小倍数。若 (1) 偏离超过门槛，则有限个固定配对之一有同方向的卷积误差至少为固定正数乘 $x$。这用到了 $\mathfrak S(N)$ 在偶数上有一致正下界。

### 4.4　相同方向、增长阶数和任意概率

对固定局部尺度、固定盒和固定误差方向的一部分，设 $A$ 为其中任意非空集，$\mu$ 为均匀概率。若 $\|\mu^{*k}\|_2^2\le x^{-a}$，上述一般转移在固定 $k$ 时即给
$\int |F\widehat W\widehat\mu|=o(x)$，与同方向背离矛盾。对增长的 $k$，按[定向证明 §6.2](C0019-DIRECTED.md)核查参数如下。

* 在 $\{|\widehat\mu|<\eta_0\}$ 上用范数乘积，低弧用 §4.2 第 2 项。在其余谱上，Droll `lem:ktuple-schur-triples` 的高度估计给

$$
\int_{|\widehat\mu|\ge\eta_0,\ \mathcal B\ge x^\nu}
        (x/\mathcal B)^2
   \ll L_x^{10k}x^{1+o(1)}(x^{-\nu}+x^{-a}),
$$

  其中 $\mathcal B$ 是 Farey 高度。支撑直径 $O(kx)$ 只在约数函数最大值及对数中出现。取 $k\le c\log x/\log\log x$ 且 $c$ 充分小，使 $L_x^{10k}\le x^\zeta$，$\zeta<\min(\lambda/4,\nu/4)$，并取 $\epsilon_{\rm env}<\nu/8$。由步长包络，留下有足量积分且对所有 $d$ 均有 $|F|\le2|F_d|$ 的部分。
* 对 II 型每个矩形，Schur 行和低于 $x^{-\lambda}J$ 的部分，每模式平方积分至多 $O(L_x^{10k}x^{1+4\varepsilon-\lambda})$。这里使用概率归一化。计入系数绝对和平方与矩形数后仍有幂节省。因 $J\le x^{a-\lambda}/4$，等和的对角贡献可以剔除。剩余的大行和给某个 $1\le d\le kx/J$，在 $\|d\alpha\|\le2x^{2\lambda}/J$ 上的 $|F|^2$ 积分至少为 $x^{1-2\lambda-6\varepsilon-o(1)}$，见原文 `prop:general-energy-transfer` 证明中的取步长步骤。用 $k\le2x^{2\lambda}$、$k<J$ 后，步长窗界给上界

$$
\ll xL_x^{O(1)}(2x^{2\lambda}/J+x^{-1/8}).
$$

  这与 $J>x^r/2$、$4\lambda+6\varepsilon<r$ 和 $2\lambda+6\varepsilon<1/8$ 矛盾。

因此每个同方向部分的每个子集均有 $\|\mu^{*k}\|_2^2>x^{-a}$。取任意概率 $\pi$，先选质量最大的一部分，再舍去单点小于 $X^{-2}$ 的项，最后按质量作二进分组。某组上的均匀概率 $\mu$ 满足 $\pi\ge c_0\mu/\log X$，其中 $c_0$ 可依赖 $\theta,\tau$。非负卷积给

$$
\|\pi^{*k}\|_2^2\ge(c_0/\log X)^{2k}\|\mu^{*k}\|_2^2 .
$$

由 $\theta-a>0$ 再缩小允许的 $c_{\theta,\tau}$，得到 (2)。

## 5　验证范围和小数边界

核对程序用 44、56 两档有理数包围核验 (5)，先从平方积分减均值平方。两系数分别约为 $7.03271717,3.34351474$。对 44 个对称矩阵坐标及常数核对 (3)。九组网格查带宽、方差和参数，九档门槛全用有理数。没有实际展开万层系数。

在 $\theta=1/6$ 时，分别通过分解每个整数和先列举小素数两种方式生成 (1) 的真实配对。下面列未加权的配对数，仅用于检查下标及端点。

| $N$ | 8400 | 8402 | 50000 | 149998 | 150000 |
|---|---:|---:|---:|---:|---:|
| 配对数 | 0 | 52 | 227 | 691 | 0 |

在 8400 处，合格奇素数 $\ell$ 只有 3，而 $3\mid N$，故另一端也被 3 整除。150000 处合格奇素数是 3、5，同样全部整除目标。小表中的零项不说明 C0019 越线，也不否定 (2)。

Lean核对参数、带宽方差、替换符号、逐层合成、平方误差及越线门槛。整段读数的极限论证和 Droll 引理的应用仍为纸面推导。没有将外部结果的状态改为本项目已验证的定理。
