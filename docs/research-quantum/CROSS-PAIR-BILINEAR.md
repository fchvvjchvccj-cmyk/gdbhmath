# 逐点估计反射素数和时，可以无条件消去哪一部分

整理　**Le Cao**　·　[首页](../../README.md) · [总索引](../README.md) · [素数分拆、量子方法与筛法](../contents/research-quantum.md)

2026-12-16 · [第一轮的双线性和与常数](CROSS-PAIR-ANALYSIS.md) · [半素数容量](CROSS-PAIR-CAPACITY.md) · [移动边界](CROSS-PAIR-LOCAL.md)

用 $L=\log M,\ W=M/\varphi(M),\ U=WM/L^2,\ C=M^{1/3},\ D=\sqrt M,\ z=M^{.24}$。本篇取完整 $R$。$\rho=\mathfrak S(M)$ 是[第一轮定义](CROSS-PAIR-ANALYSIS.md)的二元奇异级数，$V_M=\rho M/(2L^2)\asymp U$。以下是利用已知定理的纸面推导。第 1–3 节的估计对每个充分大偶数成立，保留了一个尚不能控制正负的相关和。第 4 节验证候选常数时另外使用目标平均。并未取得逐点正比例分拆下界。

## 1. 不必涵盖整个跨组区间

第一轮的反射双线性和为

$$
T_\times=\sum_{\substack{C<c\le D\\c\in\mathbb P}}
 \sum_{M/(2c)\le n<M/c} b(n)\mathbf1_{\mathbb P}(M-cn),
 \qquad b(n)=\sum_{\substack{ar=n,\ a,r\in\mathbb P\\z\le a\le C,\ r\ge z}}1.
$$

固定 $c$ 后 $n<M^{2/3}<z^3$。在预筛后 $n$ 只能是素数或两个素数之积。令

$$
\mathcal C=\mathbb P\cap(C,M^{12/25}],\qquad
 \omega_c=1+\mathbf1_{c>M^{32/75}},\qquad
 K_c=\#\{p\in\mathbb P:M/2\le cp<M,\ M-cp\in\mathbb P\}.
$$

$K_c$ 中的 $p\ge M^{.52}/2>z$，故恰是 $F(c)$ 中应剔除的半素数命中。由一次分解得到

$$
\boxed{\quad T_\times\ge
 \mathcal H:=\sum_{c\in\mathcal C}\omega_c(F(c)-K_c)-R_{\rm sq},
 \qquad 0\le R_{\rm sq}\ll U/(zL).\quad} \tag{1}
$$

$R_{\rm sq}$ 数 $c>M^{32/75}$ 且 $n=a^2$ 的实际命中，仅在 $\mathcal C$ 内取 $c$。有限判据可用 $\sum_{z\le a\le C}F_R(a^2)$ 或 $\sum_{a\in\mathbb P,\ a\ge z}\lfloor M/a^2\rfloor$ 上界代替。前者可能需要超平方根模数。

事实上对 $n=ar$ 至少有一个底数 $\le C$，否则 $car>M$。当 $c>M^{32/75}=M/(zC)$ 时两个底数都 $<C$，若异底，$b(n)=2$，若同底只给 1。对 $c$ 逐个支付不会重用边。平方行用 $a^2\le C^2$ 的容量及素数倒数平方尾界。只留该段的理由是，$c$ 最大只到 $.48$ 次幂，可在 $1/2$ 以下另外留出两份正指数。若要兼容所有局部切点，可以把双倍门槛提高到 $2^{1/3}M^{32/75}$。单倍区内当三因子全部大于局部切点时还须另扣全右行的命中，或直接取局部上端切点 $c_j=B_j^{1/3}$ 使全右不可能。

## 2. 两个可移动参数的逐点公式

设 $\mathcal K=\{1\}$，此时 $\kappa=0$，或 $\mathcal K$ 为不超过 $M^\kappa$ 的一批素数，每个都大于 $\max(M^\sigma,M^\tau)$。取固定正参数满足

$$
X_1=M^\sigma,\quad Y_1=M^\tau,\qquad
 \kappa+\sigma+\tau<1/2 .
$$

对 $k\in\mathcal K$ 及任意区间 $I\subseteq[M/2,M)$，记 $K_k(I)$ 数 $kp\in I$ 的素数 $p$，并要求 $M-kp$ 为素数。$K_1$ 在全段正好是 $G$。记

$$
\begin{aligned}
 A_\tau(n)&=\sum_{d\mid n,\ d<Y_1}\mu(d),\\
 \mathcal D_k(I)&=\sum_{\substack{m\in\mathbb P,\ m\ge X_1\\ n\ge Y_1,\ kmn\in I}}
 \frac{\log m}{\log(mn)} A_\tau(n)\mathbf1_{\mathbb P}(M-kmn),\\
 \mathcal V_k(I)&=\mathbf1_{(k,M)=1}\frac{\rho}{\varphi(k)}
 \int_{I\cap[M/2,M-2]}\frac{dt}{\log(t/k)\log(M-t)} .
 \end{aligned}
$$

$n$ 在此遍历整数，无预筛。以下 $B>0$ 可任取，隐含常数依赖固定指数和 $B$。

$$
\boxed{\qquad
 \sum_{k\in\mathcal K}\sup_I
 |K_k(I)-\mathcal V_k(I)+\mathcal D_k(I)|\ll_B M/L^B .
 \qquad} \tag{2}
$$

这个估计把无条件可处理的 Type I 部分与剩余的有符号和分开。$k=1$ 时是一个质数变量和一个带截断 Möbius 权的整数变量。$k$ 也遍历素数时是三变量和，并非任何现成 Type III 定理都适用。各 $k$ 的区间可以不同，(2) 不是对 $M$ 的平均。

### 证明第一步，代数与高次素数幂

对算术函数用 $*$ 表 Dirichlet 卷积，下标 $<$ 分别指 $\mu$ 截在 $Y_1$ 以下、$\Lambda$ 截在 $X_1$ 以下。由 $\mu*1$ 为单位及 $\Lambda*1=\log$，得 [Vaughan 恒等式](https://encyclopediaofmath.org/wiki/Vaughan_identity)的形式

$$
\Lambda=\mu_<*\log-\mu_<*1*\Lambda_<+
 \Lambda_<+\Lambda_\ge*\mu_\ge*1.
$$

直接展开即可。代入 $s=q/k\ge M^{1-\kappa}/2$，除以 $\log s$。单独的 $\Lambda_<$ 不出现，$(\mu_\ge*1)(n)$ 在 $n\ge Y_1$ 等于 $-A_\tau(n)$，其余为 0。故最后一项给出负号。

左边的 $\Lambda(s)/\log s$ 替代素性指示量，合计只多算 $\ll M^{(1+\kappa)/2}L$ 个高次幂。最后一项中去掉 $m=p^e\ge X_1,e\ge2$ 也只损失幂次小量。确实，$|A_\tau(n)|\le d(n)\ll_\epsilon M^\epsilon$，$d$ 为约数个数。后一界由大素数处 $e+1\le p^{\epsilon e}$ 以及有限个小素数处吸收常数得到。按二倍段计高次幂个数，$\sum_{m=p^e\ge X_1,\ e\ge2,\ m\le M}1/m\ll L/\sqrt{X_1}$。再用 $\sum_k 1/k\ll L$，取 $\epsilon<\sigma/4$ 即足。$k\mid M$ 的素数 $k$ 只可能有 $M-q=k$，可直接删去，费用 $O_\epsilon(M^\epsilon L)$，因为这样的 $k$ 至多 $O(L)$ 个。

### 证明第二步，按实际模数控制 Type I 误差

$M-q$ 在剩余类 $M\bmod kd$ 或 $M\bmod kde$ 中，$d<Y_1,e<X_1$。第一项的权是 $\mu(d)(1-\log d/\log(q/k))$，第二项的权是 $-\mu(d)\Lambda(e)/\log(q/k)$。权重对 $q$ 的上确界和全变差按绝对值加总，每个实际模数至多 $O(L)$。因为素数 $k>\max(X_1,Y_1)$ 在该模数中唯一可认出，固定 $de$ 时 $\sum_{e\mid de}\Lambda(e)=\log(de)$。若 $(M,kde)>1$，反射素数只能等于公共素因子，按每个模数至多 $O(L)$ 个候选直接付费。第一项同理。

对其余项，由 [Bombieri–Vinogradov 定理的最大端点形式](https://personal.science.psu.edu/rcv4/Bombieri.pdf#page=3) 和分部求和，可用 $dt/(\varphi(kde)\log(M-t))$ 替代反射素数计数，第一项删去 $e$。具体地，最大模数 $Q=M^{\kappa+\sigma+\tau}$，带 $\Lambda$ 的总误差为 $\ll_H ML^{-H}+\sqrt M Q\log^6(MQ)$。去高次幂只另付 $O(Q\sqrt M L^2)$，部分求和与区间截断只有固定对数幂损失。严格的指数余量允许 $H$ 任意加大，完成所有 $k$ 的绝对误差求和。

### 证明第三步，核对主项常数

对 $N\le M^2$，令

$$
U_N(Y)=\sum_{\substack{d<Y\\(d,N)=1}}\frac{\mu(d)}{\varphi(d)},\qquad
 V_N(Y)=\sum_{\substack{d<Y\\(d,N)=1}}\frac{\mu(d)\log d}{\varphi(d)} .
$$

$Y\in[M^{\tau/2},M]$ 时一致有 $U_N(Y)\ll_H L^{-H}$，$V_N(Y)=-\mathfrak S(N)+O_H(L^{-H})$，奇数时取 $\mathfrak S(N)=0$。为免把随目标变化的互素条件当作固定模数，给出推导。对 $\Re s>0$，

$$
\sum_{(d,N)=1}\frac{\mu(d)}{\varphi(d)d^s}
 =\frac{H_N(s)}{\zeta(1+s)},\quad
 H_N(s)=\prod_{p\mid N}(1-p^{-1-s})^{-1}
 \prod_{p\nmid N}\frac{1-p^{-s}/(p-1)}{1-p^{-1-s}}.
$$

$H_N(0)=\mathfrak S(N)$，局部因子在 $p\nmid N$ 处为 $1-1/(p-1)^2$。记 $h_N$ 为 $H_N$ 的 Dirichlet 系数。展开局部因子得 $\sum |h_N(d)|\ll N/\varphi(N)\ll L$，以及
$\sum |h_N(d)|d^{1/4}\ll\exp(O(L^{1/4}))$。后一式在 $p\nmid N$ 处由 $\sum p^{-7/4}<\infty$，在 $p\mid N$ 处由至多 $O(L)$ 个不同底数的 $p^{-3/4}$ 之和得到。前式也可将 $p\mid N$ 按从小到大排列，用第 $i$ 个至少 $i+1$。

对卷积 $h_N*(\mu(n)/n)$，先去掉 $h_N$ 下标大于 $\sqrt Y$ 的尾，用上述 $1/4$ 次矩，任意固定个对数均可吸收。其余下标上，内和截断至少 $\sqrt Y$。[Mertens 函数的无条件衰减](https://arxiv.org/pdf/2208.06141#page=3)和分部求和给 $\sum_{n<x}\mu(n)/n=O_H((\log x)^{-H})$、$\sum_{n<x}\mu(n)\log n/n=-1+O_H((\log x)^{-H})$。常数由 $1/\zeta(1+s)=s+O(s^2)$ 及其一阶导数在右侧取极限得到。合并得上述两式，含 $h_N$ 的对数矩时同样先用 $1/4$ 次矩去尾。

第一项密度的系数是

$$
\frac{1}{\varphi(k)}
 \left(U_M(Y_1)-\frac{V_M(Y_1)}{\log(t/k)}\right).
$$

此处 $U_N(Y),V_N(Y)$ 的带括号记号仅指刚定义的截断和，与前文不带参数的两个尺度有别。因此第一项给出 $\mathcal V_k$。第二项中 $e=p^j$ 且 $(e,M)=1$，对 $d$ 求和须处理公因子，准确公式为

$$
\sum_{\substack{d<Y_1\\(d,M)=1}}\frac{\mu(d)}{\varphi(de)}
 =\frac1{\varphi(e)}\left(U_M(Y_1)+
 \frac{U_{Mp}(Y_1/p)}{p(p-1)}\right).
$$

这是因为 $p\mid d$ 时还有系数 $1-1/p$。$p\le\sqrt{Y_1}$ 时两项都有任意对数幂节省，较大 $p$ 的第二项用 $|U_{Mp}(Y_1/p)|\le O(L^2)$ 和 $p(p-1)\gg Y_1$。最后 $\sum_{e<X_1}\Lambda(e)/\varphi(e)\ll L^3$，$\sum_k1/\varphi(k)\ll L^2$，充分。故第二项主密度可忽略，(2) 得证。

## 3. 无条件的相消、传递和待攻的不等式

**一段单独可以消去的和。** 第二步只对 $kd$ 用一次，不用 Vaughan 的其余各项。对固定 $\tau>0$，任意素数集 $M^\tau<k\le M^{1/2-\tau-\epsilon}$ 有

$$
\sum_k\sup_I\left|
 \sum_{kn\in I} A_\tau(n)\mathbf1_{\mathbb P}(M-kn)
 \right|\ll_{B,\epsilon,\tau}M/L^B. \tag{3}
$$

同样可乘有界且有界总变差的权。主项只含 $U_M(Y_1)$，小于任意指定的对数幂。$k\mid M$ 的例外按上文直接处理。比如 $\tau=.15$ 时覆盖从 $C$ 到 $M^{.34}$ 的素数段。对 $P^-(n)\ge z$ 的行 $A_\tau(n)=1$，(3) 的抵消来自未通过预筛的行。若 $n$ 有小于 $Y_1$ 的素因子，且所有这类不同素因子的乘积小于 $Y_1$，则 $A_\tau(n)=0$，因为小约数和已经完整容斥。这定位了剩余符号来自哪里，删掉预筛外各项会破坏 (3)。

**参数传递。** 对两组满足 (2) 的指数，$\sum_k\sup_I|\mathcal D_k^{(1)}(I)-\mathcal D_k^{(2)}(I)|\ll_B M/L^B$，由同一个 $K_k-\mathcal V_k$ 相减即得。特别地对 $k=1$ 可把 $(\sigma,\tau)=(.24,.24)$ 换成 $(.48,.01)$，把一个素数变量推到接近平方根。两式之差可估计，仍可能有相同的主尺度偏差。若存在无分拆偶数，在这个偶数上对每个允许的固定参数对，都必须有 $\mathcal D_1=\mathcal V_1+O_B(M/L^B)$。只证明切点间差分很小不会排除这种情况。

**直接控制总和。** 以下省略全区间参数。$\mathcal V_1=V_M+O(U/L)$，用 $\log t=L+O(1)$，并在 $M-t\ge\sqrt M$ 上积分 $\log(M/(M-t))$，另一小段按长度估计。于是若能证明 $\mathcal D_1\le(1-\epsilon)\mathcal V_1$ 一致成立，就有正比例下界。反过来正比例下界也推出某个这样的 $\epsilon$。这是等强归约，未宣称取得节省。结合[局部篇式 (4)](CROSS-PAIR-LOCAL.md)，等分、移动两根且 $K$ 为对数幂时

$$
\mathcal L_{\mathcal I}=\mathcal V_1-\mathcal D_1+O(U/(KL)).
$$

这里保留积分主项，若提前把它换成 $V_M$ 会丢掉第二轮要求的精度。

**只控制三因子供给。** 取 $\mathcal K=\mathcal C,\ \kappa=.48,\ \sigma=\tau=1/125$，实际 Type I 模数至多 $M^{.496}$。记 $F_\omega=\sum\omega_cF(c)$，$\mathcal D_\omega=\sum\omega_c\mathcal D_c$，$\mathcal V_\omega$ 同理。由 (1)、(2)，对每个充分大偶数

$$
\boxed{\quad
 T_\times\ge F_\omega+\mathcal D_\omega-\mathcal V_\omega-R_{\rm sq}-O_B(M/L^B).
 \quad} \tag{4}
$$

$F_\omega$ 仍有预筛条件。若希望完全写成未预筛和，可用 (3)（本参数下适用）将它换成
$-\sum_{c\in\mathcal C}\omega_c\sum_{cn\in[M/2,M),\,P^-(n)<z} A_\tau(n)\mathbf1_{\mathbb P}(M-cn)$
加 $O_B(M/L^B)$。这并不自动给出正号。

令 $\mathcal L_{\rm base}=F(1)-\sum_{z\le p\le D}F(p)+\sum_{z\le a<b,\,ab<D/2}F(ab)$。充分条件可以只写一条

$$
\mathcal L_{\rm base}+F_\omega+\mathcal D_\omega
 \ \ge\ \mathcal V_\omega+\epsilon V_M . \tag{5}
$$

若某固定 $\epsilon>0$ 对每个充分大偶数成立，由 (4) 有 $G\gg_\epsilon U$。这一次把同一 $F(c)$ 的系数先合并，在单倍段恰好为 0，双倍段变为 $+1$，不应重复支付相反符号的估计误差。(5) 是充分条件，可能比直接用 $\mathcal D_1$ 更强。

原分拆目标 $T_\times\ge V_M/4,\ \mathcal L_{\rm base}\ge-V_M/5$ 的净余量恰为 $V_M/20$。用 (4) 的充分版本时，要给 $R_{\rm sq}$、截断误差和实际读数的单侧误差留严格余量。若只证明 $F_\omega+\mathcal D_\omega-\mathcal V_\omega\ge V_M/4$，得到的是 $T_\times\ge V_M/4-o(V_M)$，配合第二条仍足以推出正性，但不足以声称第一条原式逐字成立。

## 4. 新条件在主项层面是否还有空间

从 (2) 的显式积分和素数定理分部求和，

$$
\mathcal V_\omega=
 V_M\left(\int_{1/3}^{12/25}\frac{dv}{v(1-v)}
 +\int_{32/75}^{12/25}\frac{dv}{v(1-v)}
 + O(1/L)\right)=V_M\big(\log(387/169)+O(1/L)\big).
$$

$\varphi(c)=c-1$ 可换成 $c$，损失为幂次小量。$c\mid M$ 的有限例外同样可忽略，积分内 $\log(t/c)=L(1-\log_M c)+O(1)$，反射端去权同上。

单独核验 (1) 的左段供给。由[第一轮盒积分证明](CROSS-PAIR-ANALYSIS.md)或[本轮体积转换](CROSS-PAIR-MESH.md)，对几乎所有偶数，

$$
\mathcal H=(J+o(1))V_M,\qquad
 J=\int_{1/3}^{12/25}
 (1+\mathbf1_{v>32/75})
 \int_{6/25}^{(1-v)/2}\frac{du\,dv}{uv(1-u-v)}.
$$

此处 $v$ 对应已指定的 $c$，$u$ 对应其余两个因子中较小者。只按这两个因子内部排序，不与 $c$ 再排序。$u$ 的真实上限多出 $\log_M(q/M)/2=O(1/L)$，边带只产生 $o(1)$。重复底数行亦可忽略。由于三个因子的指数和为 1，倒数权至少为 27，两个三角带的总面积为

$$
\frac{14^2+7^2-2\cdot3^2}{4\cdot75^2}=\frac{227}{22500}.
$$

故 $J\ge27\cdot227/22500=0.2724>1/4$。这里是**解析面积下界**，不需数值积分，也未调用哥德巴赫分拆下界。它表明即使把最大外层素因子降至 $M^{.48}$，保守的两档支付在平均上仍留有余量。例外集大小同前，任意固定 $R_0$ 可取 $O_{R_0}(X/\log^{R_0}X)$。尚未排除全部潜在反例恰在例外集中。

## 5. 哪些方法实际用到了，哪些仍受限制

* **Buchstab 与陈氏切换。** (1) 中余数 $n<z^3$ 时可把预筛后的数精确分成素数和半素数，先切换到对 $K_c$ 的上界。若只对 $F(c)$ 的余因子作一维线性下筛，可用模数水平 $M^{1/2-o(1)}/c$，筛到 $z$ 时 $s\le (1/2-1/3)/.24+o(1)<2$。[Matomäki 与 Zuniga Alterman 引理 2.5 和式 (5)](https://arxiv.org/pdf/2405.19063#page=5)的下筛函数在这里为零。即使假想外层模数水平为 $M^{5/8}$，同一直接做法仍给零。这个限制针对这种直接下筛，不排除更细的切换。
* **色散、大筛和 Kloosterman 和。** (2) 先把实际模数合并，使用最大端点型 BV。若转向超平方根，[Lichtman 定理 1.7](https://arxiv.org/pdf/2309.08522#page=4)对大剩余 $|a|<x^{1+\epsilon}$ 给的是另一指数 $(5-\theta)/8-\epsilon$，且有三重良分解要求。[Pascadi 的定义 1.1 和大剩余说明](https://arxiv.org/pdf/2505.00653#page=4)也须区分小剩余和随 $M$ 增长的剩余。特别是任意三重良分解权在水平 $Q$ 必支撑于最大素因子 $\le Q^{1/3}$ 的整数，取三档都为 $Q^{1/3}$ 即证。这里直接读 $c d$ 有因子 $c>M^{1/3}$，在 $Q\le M$ 上连此必要条件都不满足。不能靠把和写为三重便代入。
* **剩余的色散目标。** 若要单独给 $\mathcal D_\omega$ 下界，一个充分的二次矩输入为 $\sum_{c\in\mathcal C}\omega_c\varphi(c)|\mathcal D_c|^2\le \epsilon^2 V_M^2/\sum_{c\in\mathcal C}\omega_c/\varphi(c)$。用 Cauchy 可得 $|\mathcal D_\omega|\le\epsilon V_M$。这个输入可能过强，特别是 $\mathcal D_c$ 的负偏差可与 $F(c)$ 正偏差抵消。应先考虑 (5) 的单侧和。双线性权 $A_\tau$ 的阶数或常规除数界不能提供所需的符号。[Ford–Maynard 的 Type I、II 框架](https://arxiv.org/pdf/2407.14368#page=1)也须逐项核对输入范围。
* **异常集。** (2) 的参数传递在同一 $M$ 上成立，把一个例外传给很多切点，但不改变 $M$。度数引理的小弧部分是在不同 $M$ 上用 Bessel 不等式。没有把同一目标的许多切点当成许多独立的异常偶数。

## 6. 与参考波反射余项对齐

取[晶体衍射方向式 (5)](../research-diffraction/ARITHMETIC-BISPECTRUM.md)的 $N=M$，$f(n)=\mathbf1_{\mathbb P}(n)\log n$（$1\le n<M$），$E_Q=f-\sum_{q\le Q}\mu(q)c_q/\varphi(q)$，其中 $c_q$ 为 Ramanujan 和。固定 $0<\theta<1/2$，$Q=\lfloor M^\theta\rfloor$。在本文式 (2) 取 $k=1$，固定 $\sigma,\tau>0$ 且 $\sigma+\tau<1/2$。记 $J_M=[M/2,M-2]$，$w(t)=\log t\log(M-t)$。把 $\mathcal D_1$ 看作在 $t=mn$ 处累加原权的有符号测度。则对任意固定 $A>0$，

$$
\boxed{\displaystyle
 \sum_{1\le n<M}E_Q(n)E_Q(M-n)
 +2\int_{J_M}w(t)\,d\mathcal D_1(t)
 =O_{A,\theta,\sigma,\tau}(M/L^A).}
$$

证明只需换权。式 (2) 的区间上确界控制累积误差。$w$ 在 $J_M$ 上非负递减，因为 $u\log u$ 在 $u\ge2$ 递增，故 $\|w\|_\infty+\operatorname{Var}_{J_M}w\ll L^2$。取 $B=A+3$ 后分部求和，得

$$
\begin{aligned}
 (f*f)(M)
 &=2\int_{J_M}w\,dK_1-\mathbf1_{\mathbb P}(M/2)w(M/2)\\
 &=\rho(M-4)-2\int_{J_M}w\,d\mathcal D_1
 -\mathbf1_{\mathbb P}(M/2)w(M/2)+O(M/L^A).
 \end{aligned}
$$

这里 $*$ 表示加法卷积。第一行把无序表示改为有序表示，恰需扣一次中点。第二行用 $w\,d\mathcal V_1=\rho\,dt$ 和 $2|J_M|=M-4$。与参考波式 (5) 相减，$4\rho+O(L^2)$ 可并入误差。此推论沿用两篇的纸面估计。它说明两个余项在上述精度下携带同一偏差，未给出任一项的单侧控制。
