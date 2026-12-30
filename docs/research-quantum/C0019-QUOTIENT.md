# C0019　每个目标的余商奇偶抵消与大模数平均

整理　**Le Cao**　·　[首页](../../README.md) · [总索引](../README.md) · [D114　五次方根筛与奇偶性](../five-research/D.md)

2026-12-30 · [档案](../conjectures/C0019.md) · [索引](../conjectures/README.md) · 复算 · 有限引理 · [记录](../worklog/2026-12-26-rough-parity.md)

固定大偶数 $N$，看所有 $p=N-dh$ 落在中央窗的素数。先按除数 $d$ 分开，对余商 $h$ 计素因子个数的奇偶。下文的条件性结论包括 $d=1$，这时每个目标的**全表**都有抵消。还可以先将 $d$ 限为大素数再累加逐个 $d$ 的绝对偏差。**没有在 $h$ 过第五根筛后获得相对于该行数的抵消。**

[Hughes 的预印本 §4–7](https://arxiv.org/pdf/2612.15815#page=23)提供有限矩阵输入。[Pouly 的预印本](https://hexagonmath.org/pdf/2612.08594v1#page=2)考虑固定位移、短余商上的公共任意权，含素模数情形。本文用[本地格计数](C0019-LATTICE.md)和[反射真素数比较](C0019-VAUGHAN.md)处理与目标同量级的位移，余商权只在所用的小素数上有乘法要求。没有把两篇预印本的固定位移结论直接用于增长的 $N$。

## 1　陈述

使用下文 §2 的零点输入和 §3 的有限算子输入。取固定的 $0<\rho<1/2,\ 0<\nu<1,\ 0<\epsilon<1$。记

$$
\begin{gathered}
 L=\log N,\quad \ell=\log L,\quad I=(N/3,2N/3),\\
 1/2\le D\le N,\quad H=N/D,\quad
 s=\min(L^\rho,\log H)/\ell,\qquad s\longrightarrow\infty,\\
 \mathcal D_0=\{D<d\le 2D:(d,N)=1\},\qquad
 \mathcal D_1=\{d\in\mathcal D_0:d>1,\ P^-(d)>N^\nu\}.
 \end{gathered}\tag{1}
$$

$P^-$ 为最小素因子，$P^-(1)=\infty$。取 $c=0,1$，用 $\mathcal D_c$ 或其任一子集。$\vartheta(n)=(\log n)\mathbf1_{n\in\mathbb P}$，$W_w=\prod_{p\le w}(1-1/p)^{-1}$，$\Lambda_w(n)=W_w\mathbf1_{P^-(n)>w}$。$w=L^B$，$B$ 是充分大的固定数。对任意公共的模至多 1 的乘法函数 $r$，一致有

$$
\boxed{\displaystyle
  \sum_{d\in\mathcal D_c}\sup_{J_d\subset I}
    \left|\sum_{dh\in J_d} r(h)
        \big(\vartheta(N-dh)-\Lambda_w(N-dh)\big)\right|
          \ll \frac{N}{L^c s^{1-\epsilon}}.}
 \tag{2}
$$

这里及下文 $h$ 为正整数，$J_d$ 可逐个选任意子区间，隐常数只依赖固定参数。给定参数后，$N,s$ 均足够大就成立。对 $r=1$ 可将 $\Lambda_w$ 换为 $d/\varphi(d)$。对 $r=\mu$ 或 $\lambda(h)=(-1)^{\Omega(h)}$ 可将 $\Lambda_w$ 换为零。特别地，任给 $\eta>0$，先取 $\rho$ 足够接近 $1/2$，再取足够小的 $\epsilon$，得

$$
\begin{aligned}
 &\sup_{J\subset I}\left|\sum_{\substack{p\in\mathbb P\\N-p\in J}}
                  \lambda(N-p)\right|\ll_\eta N L^{-3/2+\eta},\\
 &\sum_{\substack{N^\nu<d\le N^{1-\nu}\\d\in\mathbb P,\ d\nmid N}}
   \sup_{J_d\subset I}
   \left|\sum_{\substack{dh\in J_d\\ N-dh\in\mathbb P}}\lambda(h)\right|
        \ll_{\nu,\eta}N L^{-3/2+\eta}.
 \end{aligned}\tag{3}
$$

第一行取 $D=1/2$。第二行用 $O(L)$ 个二进段，$s\asymp L^\rho/\ell$，由 $c=1$ 额外的 $1/L$ 抵付段数。用 $1/\log(N-dh)$ 分部求和消去素数的对数。两式均可将 $\lambda$ 换成 $\mu$。第二行说明即使每一枚大素因子各自选最差的方向和区间，合计仍有抵消。它没要求 $h$ 是素数。

在 $\log H$ 较小的一端，例如果 $D\le N/\exp(\ell^{1+\eta})$，(2) 仍给 $o(N/L^c)$。这里没有主张对 $d$ 取最大值，也没有把任意多个全模数二进段合起来仅付一段的误差。

## 2　用实部大于七分之八的无零区替换原零点假设

本篇所用零点输入为**每一正模数的每一个狄利克雷 $L$ 函数在 $\Re s>7/8$ 非零，主特征在 1 的极点另计**。与 [OpenAI 数学仓库第 003 组的范围说明](https://github.com/openai/math/blob/0364b3e06d1c3b91010358658966a9ae79491f15/lean/docs/003.md#L6-L10)及[实际定理入口](https://github.com/openai/math/blob/0364b3e06d1c3b91010358658966a9ae79491f15/lean/OAI/NumberTheory/DirichletL/Nonvanishing.lean#L18-L26)相符。核对的是 `OAI.DirichletCharacter.LFunction_ne_zero_of_seven_eighths_lt_re` 及调用的最终装配，未在本机重新构建该仓库的完整依赖链。本篇明确把这条陈述作为输入。它也由[项目原零点假设](C0019-LEAN.md)和经典的实部 1 非消失给出。

对模 $m$ 的特征 $\chi$，非主时令 $F=L(s,\chi)$，主时令 $F=(s-1)L(s,\chi)/s$ 并在 1 取可去值。在 $2+iT$ 为心、半径 $1.12$ 的圆盘中 $F$ 非零，非主特征由部分和 $\ll m$ 求和，主特征用 $\zeta$ 的部分求和公式及有限 Euler 因子，均有 $|F|\ll (m(2+|T|))^C$。中心以 Euler 级数定对数，主特征再加有界的对数修正。用 Borel–Carathéodory 在半径 $1.11$ 上得 $|\log F|\ll\log(2m(2+|T|))$。半径 $.5$ 上由绝对收敛得 $O(1)$。在 $\log F$ 上用 Hadamard 三圆定理，半径 $1.07$ 上得 $O(\log(2m(2+|T|))^\alpha)$，其中某个绝对的 $\alpha<1$ 即够。再用 Cauchy 估计，在 $.93\le\sigma\le 2$ 上有

$$
\frac1{|L(\sigma+iT,\chi)|}\ll_\delta(m(2+|T|))^\delta,\qquad
 |F'/F|\ll\log(2m(2+|T|))
 \tag{4}
$$

对任意 $\delta>0$ 成立。主特征的倒数取在极点为 0。可对照[复解析乘法数论讲义](https://terrytao.wordpress.com/2014/12/09/254a-notes-2-complex-analytic-multiplicative-number-theory/)。

沿用[反射主弧 §4](C0019-ARCS.md)的半整数 Perron，移动至 $15/16$，对 $-L'/L$ 在主特征时计入唯一留数。扣高次幂并分部求和，得

$$
\sum_{p\le x}\chi(p)=\mathbf1_{\chi=\chi_0}\operatorname{Li}(x)
                   +O\big(x^{15/16}\log^2(2mx)\big),\qquad x\ge2 .
 \tag{5}
$$

这里取 $\operatorname{Li}(x)=\int_2^x dt/\log t$。因此[反射主弧 (9)、(11)](C0019-ARCS.md)只须把两处节省的指数 $1/4$ 改成 $1/16$，大值族参数取 $C_0>32P+64$，仍可省任意固定对数幂。该篇主特征的光滑卷积估计沿用。[邻近斜率 §2](C0019-SLOPES.md)的小模数计数也可用 (5)，将其中 $s_1$ 下限再乘 16 即可。上述替换只针对这个证明链。

对 $r=\mu,\lambda$，特征扭曲级数分别为 $1/L(s,\chi)$ 和 $L(2s,\chi^2)/L(s,\chi)$。用 (4)，在 $m\le H^C$、$x\le H$ 时以实部 $1+1/\log H$、高度 $H^2$ 作同样的半整数 Perron，得到 $\sum_{n\le x}r(n)\chi(n)\ll_C H^{.95}$。确切说，截断误差用系数模至多 1 及端点距整数至少半单位计为 $O(\log^2(2H))$，移线后竖边为 $O_\delta(H^{15/16+(C+2)\delta}\log(2H))$，横边合计为 $O_\delta(H^{-1+(C+2)\delta})$。取 $(C+2)\delta<.005$。从而任意余类均有

$$
\left|\sum_{\substack{h\in K\\ h\equiv a\bmod m}}r(h)\right|
          \ll_C H^{.95},\qquad K\subset[1,H],\quad m\le H^C .
 \tag{6}
$$

事实上令 $g=(a,m),h=gv$，对模 $m/g$ 的单位类展开特征。$\lambda$ 可直接提出 $\lambda(g)$。$\mu$ 还要乘 $\mathbf1_{(v,g)=1}$，即把特征再乘上模 $g$ 的主特征，可视为模 $m$ 的特征。系数的绝对和至多 1。这也适用于 $a=0$。

## 3　乘数带上端的扩大

用[反射二阶矩 §2](C0019-OPERATOR.md)所列的 [Hughes 引理 26、27 和定理 24 证明内的压缩范数界](https://arxiv.org/pdf/2612.15815#page=27)，采用[该文 §4 允许的参数](https://arxiv.org/pdf/2612.15815#page=23)。具体把原 (7) 右侧第一项换成 $L^{\rho-A_0}$，保持其余两项的形式。所用的是激发数至多 $KR$ 的压缩界，定理最终的一条矩界单独不够。取

$$
\begin{gathered}
 0<\kappa<\min\{\rho,(1-2\rho)/3\},\quad
 J_0=\lfloor L^\kappa\rfloor,\quad R=\lceil L^{\rho+2\kappa}\rceil,\quad f=L^{C_0},\\
 \log f\le w_1,\quad w_{i+1}\ge16w_i,\quad 2w_K\le L^\rho,\qquad
 \mathcal P_i=(e^{w_i},e^{2w_i}]\cap\mathbb P .
 \end{gathered}\tag{7}
$$

$f$ 只作统一下限，$f\le\exp(L^\kappa)$，无需同样限制第一段的实际左端。$J_0$ 对应原文的 $J$。取 $A_0>E+4,\ \kappa K>2E+6$，再取 $C_0$ 充分大，则 $R\le L,\ R(J_0+1)^{-K}<1,\ f\ge L^{4K+1}$，仍有[原二阶矩 (8)](C0019-OPERATOR.md)。列出每个依赖尺度的地方。

* 不合格测度界用 $(J_0+1)^K\exp(2\sum_{i<i_*}w_i)\le\exp(w_{i_*}/6)$，由 $C_0$ 足够大及比率 16 成立。列表抽样中漏掉整除 $N$ 的素数的代价仍为 $O_K(J_0(2+L)/f)$。
* 每条路径所用不同素数之积的对数为 $O_K(L^{2\rho+2\kappa})$，$\log(d_0Y)\ll_K L^{\rho+\kappa}$。原 (13) 变成 $O_K(L^{2\rho+3\kappa})=o(L)$。故[格分组 (20)](C0019-LATTICE.md)的幂次余量足以吞下所有路径和系数。单块的状态数及归一化因子均为 $\exp(O_K(L^{\rho+\kappa}))$ 以内，仍被坏块代价 $L^{-2R}$ 吸收。
* $Y=N^{o(1)},\ Y\gg f,\ Y\ll\exp(O_K(L^\rho))$，小于过筛轴的 $Z=\exp(L^{.9})$。原 (18)–(22) 中的约数矩和零行列式项照旧。主弧用 §2。[反射真素数比较 §2–5](C0019-VAUGHAN.md)的 $U,E,Z$ 无需改变，那里的大筛截点 $R_0\le f^{1/10}$ 只需 $C_0$ 足够大。

所以任取 $A>0$，按所需精度先选 $K$、$B$ 再增大 $C_0>B+30$，$a\in\mathcal A$ 为 (7) 每段各取一枚相乘且 $(a,N)=1$，$|\xi(p)|\le1,\ \xi(a)=\prod_{p\mid a}\xi(p)$，有

$$
\sum_{(V,N)=1}\sup_{J\subset I}
   \left|\sum_{a\in\mathcal A,\ aV\in J}
          \xi(a)\Delta(aV)\right|\ll_A NL^{-A},
 \qquad \Delta(x)=\vartheta(N-x)-\Lambda_w(N-x).
 \tag{8}
$$

下文仅用逐素数权。若要保留[整枚任意权](C0019-MASKS.md)，需用该篇 (5)、(6) 的分块输入，将 (5) 的 $.2$ 同样换成 $\rho$。

## 4　把余商逐个分摊

把素数按以下不相交的小段分组，

$$
u_j=C_0\ell\,2^j,\qquad
 \mathcal B_j=(e^{u_j},e^{2u_j}]\cap\mathbb P,\qquad
 j\ge0,\quad 2u_j\le\min(L^\rho,(\log H)/100).
 \tag{9}
$$

最后一段右端的对数 $\asymp s\ell$。段数 $m_0\ll1+\log s$。把全部这些素数从 $h$ 中除尽得到 $b(h)$。实际上 (2) 的比较式还允许

* $J_d$ 换为 $J_{d,b(h)}$，可对每一对 $d,b$ 独立选区间，再对各对的偏差取绝对值后相加；
* $r(h)$ 换为 $r_d(h)$，只要求模至多 1，存在公共的 $|\xi(p)|\le1$，对 (9) 内 $p\nmid v$ 有 $r_d(pv)=\xi(p)r_d(v)$。例如可乘上 $b(h)$ 与 $d$ 的任意联合有界权。

以上加强针对 (2) 保留模型的版本。下面证明这一版本，先用 $(h,N)=1$。真素数部分受影响的只有 $d=1,h=N/2$，因为若中央素数整除 $N$ 则为 $N/2$。模型部分共同素因子只能大于 $w$，每个 $d$ 代价
$\ll W_w H\sum_{p\mid N,\ p>w}1/p\ll H\ell L/w$，可以忽略。

把含有 $h$ 的素因子的段称为占用段。在段号模 4 的四类中选最早有 $K$ 个占用段的类，即余数最小的合格类，再取该类最前 $K$ 个占用段。称为选段成功，所选段指标记为 $T$。如无此类，称为遗漏。相邻所选段指标差至少 4，所以能用 (7)。若遗漏，至多 $4(K-1)$ 个段被占用。

令 $\omega_i(v)$ 计 $v$ 在第 $i$ 段的不同素因子数。对成功的 $h$，在所选各段中各取一枚整除 $h$ 的素数相乘得 $a$，写 $h=av$。用以下和代替 $r_d(h)$，

$$
\sum_{\substack{a\mid h,\ a\in\mathcal A_T\\v=h/a}}
       \xi(a)\,r_d(v)\prod_{i\in T}\frac{1}{1+\omega_i(v)}.
 \tag{10}
$$

如果各选中段内没有素数平方整除 $h$，则各项相同，恰好总计一次。若一段内有 $u$ 个不同素因子，其中 $t$ 个至少出现两次，则该段归一化权的总和为

$$
\frac{u-t}{u}+\frac{t}{u+1}=1-\frac{t}{u(u+1)}\le1 .
 \tag{11}
$$

故即使有平方，(10) 的模仍不超过 1。所有带平方误差按 $|\Delta|\ll L$ 与 $\sum_{p>f}p^{-2}\ll1/f$ 计，至多 $O(NL/f)$，此处没有对选段方案重复收费。

反向固定所选 $T$ 和 $v$。$h$ 的占用段集合正好是 $v$ 的占用段集合与 $T$ 的并。故选段规则可以**在求和 $a$ 之前**确定，$b(h)=b(v)$。现在固定 $V=dv$。每个 $d\mid V$ 的允许区间不同，但全部能用 (8) 的同一个上确界。先对每个 $d,b$ 取相位，再交换求和，对固定 $T$ 只需估计

$$
\sum_{(V,N)=1}\tau(V)
 \sup_{J\subset I}\left|\sum_{a\in\mathcal A_T,\ aV\in J}
                  \xi(a)\Delta(aV)\right|.
 \tag{12}
$$

对 $\tau(V)\le L^{12}$ 用 (8) 取 $A=20$。其余项由 $\tau(V)\le\tau(V)^2 L^{-12}$ 及普通约数二阶矩，合计

$$
\ll L^{-11}\sum_{a\in\mathcal A_T}\sum_{V\le N/a}\tau(V)^2
             \ll_K NL^{-8}.
 \tag{13}
$$

这里 $\sum_{a\in\mathcal A_T}1/a\ll_K1$。全部选段方案仅 $O_K((1+\log s)^K)$ 个。至此，成功部分的偏差已是 $O(NL^{-7})$。这一步本身可使节省的对数幂任意大，只需同时增大 $A,B,K,C_0$ 和截断约数个数的幂次。

## 5　遗漏的总量

对遗漏行按绝对值计费。任取至多 $4(K-1)$ 个段免检，余下的素数集合记为 $\mathcal P$，要求 $h$ 不被 $\mathcal P$ 中任何素数整除。只须把 $O_K((1+\log s)^{4K})\ll_{\epsilon,K}s^\epsilon$ 种选择相加。由 Mertens 乘积，每一整段的乘积趋于 $1/2$，所以

$$
\prod_{p\in\mathcal P}(1-1/p)\ll_K 1/s .
 \tag{14}
$$

本节给每一选择的两项非负和上界 $O(N/(L^cs))$。用[筛法基本引理与推论 19](https://terrytao.wordpress.com/2015/01/21/254a-notes-4-some-sieve-theory/)，每素数至多禁两个余类，在 2 处至多禁一个。具体在长度至多 $O(X)$ 的区间中，筛素数不超过 $X^{.05}$，取水平 $X^{1/4}$。主项至多为常数乘 $X$ 及局部允许比例的乘积。每个平方自由模数 $e$ 的计数余项为 $O(2^{\omega(e)})$，总余项 $O(X^{1/4}\log(2X))$ 可吸收，因允许比例的乘积至少是常数乘 $(\log(2X))^{-2}$。这里 $X$ 取下述实际筛变量的上限尺度。

### 5.1　$D\le\sqrt N$ 时先固定 $d$

筛 $h\le H$。对 $\vartheta$ 要求 $N-dh$ 避开 $p\le N^{.02}$，最后乘以 $L$。对 $\Lambda_w$ 要求它避开 $p\le w$，最后乘以 $W_w$。两者同时要求 $h$ 避开 $\mathcal P$。由于 $(d,N)=1$，$p\mid d$ 时第一种线性式无根，否则有一根。两种根在 $p\mid N$ 时可重合，重合只涉及 $p>f$，额外因子 $\ll\exp(O(L/f))$。其余交叠处用 $1-2/p\le(1-1/p)^2$。因此每个 $d$ 的两项上界都是

$$
\ll \frac{H}{s}\frac{d}{\varphi(d)} .
 \tag{15}
$$

全体 $d$ 的 $d/\varphi(d)$ 之和 $\ll D$，由展开 $\sum_{e\mid d}\mu^2(e)/\varphi(e)$ 即得。$c=1$ 时只要非空便有 $2D>N^\nu$，用一维上筛至 $N^{\nu/100}$ 得 $\#\mathcal D_1\ll_\nu D/L$，每个 $d/\varphi(d)\ll_\nu1$。两种情形均得所需的界。

### 5.2　$D>\sqrt N$ 时先固定 $h$

仍有 $(h,N)=1$。在 $d$ 上同时筛 $N-dh$，$c=1$ 时另筛 $d$ 至 $N^{\min(\nu,.02)}$。第一项筛限和乘回权如上。$p\mid h$ 时第一式无根，$p\mid N$ 时根可能与 $d$ 的根重合。放宽 $(d,N)=1$ 只增大计数，得到两项各自的上界

$$
\ll_\nu \frac{D}{L^c}\frac{h}{\varphi(h)}
                         \left(\frac{N}{\varphi(N)}\right)^c .
 \tag{16}
$$

当 $c=1$ 时，若此处丢掉 $h$ 与 $N$ 的互素条件，可能多出一个无界因子。准确的补偿是

$$
\sum_{\substack{h\le H,\ (h,N)=1\\p\in\mathcal P\Rightarrow p\nmid h}}
             \frac{h}{\varphi(h)}\ll_K
             \frac Hs\,\frac{\varphi(N)}{N}.
 \tag{17}
$$

展开 $h/\varphi(h)=\sum_{e\mid h}\mu^2(e)/\varphi(e)$。对 $e\le H^{1/5}$，只需与受禁素数互素的 $e$，筛 $h/e\le H/e$ 避开 $\mathcal P$ 和所有不超过 $H^{.01}$ 且整除 $N$ 的素数。重叠处均大于 $f$，额外乘积为 $1+O(L/f)$。缺少的大素因子乘积代价为 $1+O(L/H^{.01})$，因为 $\log H\ge s\ell$。用 (14) 与 $\sum_e1/(e\varphi(e))<\infty$ 即够。较大 $e$ 的尾部 $\ll H^{9/10}$，可用 $\varphi(e)\gg\sqrt e$ 并利用 $s\le L^\rho,\ N/\varphi(N)\ll\ell$。由 (16)、(17) 得所需上界，完成 (2) 及 §4 的加强版本。

## 6　模型中的三种权

现在每个 $d$ 只用一个区间 $J_d$。在 $h$ 上筛 $N-dh$ 至 $w$。用[筛法基本引理 17](https://terrytao.wordpress.com/2015/01/21/254a-notes-4-some-sieve-theory/)的上下权，水平 $H^{.01}$，筛参数 $\log H/(100\log w)\ge s/(100B)$。素数 $p\mid d$ 的局部密度为零，其余为 $1/p$，乘回 $W_w$ 得

$$
W_w\prod_{\substack{p\le w\\p\nmid d}}(1-1/p)
    =\frac{d}{\varphi(d)}(1+O(L/w)).
 \tag{18}
$$

上下权的主项相对误差 $O(\exp(-s/(100B)))$，各自的余项乘回后 $O(W_w H^{.01})$。可把实区间长度换成整数点数，代价在这个余项以内。于是 $r=1$ 的主项替换成立。

对 $r=\mu,\lambda$，先把模型指示函数换成上权。因为 $|r|\le1$，误差至多是未加 $r$ 的上下权之差。上权展开为至多 $H^{.01}$ 个模至多 $H^{.01}$ 的余类，系数模至多 1。由 (6) 得

$$
\sup_{J_d\subset I}\left|\sum_{dh\in J_d}r(h)\Lambda_w(N-dh)\right|
  \ll_B \frac{d}{\varphi(d)} H\exp(-s/(100B))
                      +W_w H^{.96}.
 \tag{19}
$$

把 (18)、(19) 按 (15) 下方的 $d$ 计数加总。该计数仅依赖 $D$ 及 $\mathcal D_c$ 的定义，同样适用于 $D>\sqrt N$。$\ell H^{-.04}$ 比任意固定的 $s$ 负幂都小。由此完成 §1 各式。若要把 $\vartheta$ 换成 von Mangoldt 函数，对每个高次素数幂 $t$，$d$ 的数目不超过 $\tau(N-t)$，总费用 $O_\epsilon(N^{1/2+\epsilon})$，其中 $\epsilon$ 可独立取小。

## 7　有限复算与结论的适用尺度

程序用 3 到 97 的奇素数，每两枚组成一段，选两段。只测试组合与余类恒等，不满足 (7) 的渐近间隔。第一种算法从 $d,h$ 出发，用 (11) 乘上 $\lambda(h)$。第二种先固定选段和 $V$，重建占用段，按 $d\mid V$ 拆分后枚举 $a$。两种方法对所有 $d,b$ 分别比较有理数。取依赖 $d,b$ 的不同区间，测试权为 $8t\mathbf1_{t\in\mathbb P}-35\mathbf1_{(t,210)=1}$，$t=N-dh$。另用 $\mu,\lambda$ 逐余类核对 $w=7$ 的完整容斥，包括 (6) 中非单位余类的修正。

| $N$ | $d$ 范围，限与 $N$ 互素 | 成功行 | 其中有多种选法 | 其中需 (11) 修正 | 展开项数 | 各组带号和的绝对值之和 |
|---|---|---:|---:|---:|---:|---:|
| 4096 | 1 | 54 | 3 | 13 | 57 | $164675/3$ |
| 30720 | 1 | 83 | 4 | 11 | 87 | $11310821/3$ |
| 262144 | 1 | 2833 | 325 | 693 | 3164 | $581265479/3$ |
| 262144 | $(64,128]$ | 1103 | 85 | 218 | 1188 | $203713113/2$ |
| 262144 | $(512,1024]$ | 1000 | 0 | 136 | 1000 | $189517216$ |

Lean检查分组间隔、存在性、分摊、重因子损失、求和、筛权误差和参数余量等 16 条有限引理。外部解析输入、(2) 和 (3) 的完整渐近论证未形式化。

回到 [C0019](../conjectures/C0019.md)，当 $d=1$ 时，过第五根筛的每一个 $h$ 都没有 (9) 的素因子，全在遗漏部分。更一般地，若 $dh$ 过第五根筛也一样。即使把 (3) 的节省取到任意接近半个对数幂，误差相对于原表 $U=\mathfrak S(N)N/(3L^2)$ 仍然过大。不能据此认定原表逐偶数无例外。
