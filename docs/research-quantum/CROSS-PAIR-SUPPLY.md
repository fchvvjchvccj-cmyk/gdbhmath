# 先合并反射双线性和，再估计两个遗漏区域

整理　**Le Cao**　·　[首页](../../README.md) · [总索引](../README.md) · [素数分拆、量子方法与筛法](../contents/research-quantum.md)

2026-12-16 · 第三轮 · [索引](CROSS-PAIRS.md) · [原式 (1)–(5)](CROSS-PAIR-BILINEAR.md) · [同余信息的限制](CROSS-PAIR-PARITY.md) · [模数限制](CROSS-PAIR-MODULUS.md)

本篇研究完整 $R$。$M$ 为充分大偶数，$z=M^{6/25}$，$C=M^{1/3}$，$D=\sqrt M$，$Y=D/2$，$L=\log M$，$W=M/\varphi(M)$，$U=WM/L^2$。取 $\rho=\mathfrak S(M)$，$V(I)=\rho|I|/L^2$，$V_M=\rho M/(2L^2)\asymp U$。适用于任意子集的结论单独注明。以下是项目纸面推导，未作 Lean 核验。

## 1. 式 (5) 左减右的主项究竟是什么

令 $Z=z^2=M^{12/25}$，$H_0=M/(zC)=M^{32/75}$，$\mathcal C=\mathbb P\cap(C,Z]$，$\omega_c=1+\mathbf1_{c>H_0}$。$Z$ 不会是素数，因为 $Z^{25}=M^{12}$。用原文式 (2) 在 $\kappa=.48,\sigma=\tau=1/125$ 的情形，$K_c$ 计 $cp\in[M/2,M)$ 且 $p,M-cp$ 均素。记

$$
\Xi=\mathcal L_{\rm base}+F_\omega+\mathcal D_\omega-\mathcal V_\omega,\qquad
 \mathcal L_{\rm base}=F(1)-\sum_{z\le p\le D}F(p)+
                  \sum_{z\le a<b,\ ab<Y}F(ab).
$$

下文因子字母均指素数。先合并同一 $F(p)$。其系数在 $[z,C],(C,H_0],(H_0,Z],(Z,D]$ 依次是 $-1,0,+1,-1$。再合并同一行。对任意固定 $B>0$，

$$
\Xi=\mathcal L_{\rm base}+\sum_{c\in\mathcal C}\omega_c(F(c)-K_c)
       +O_B(M/L^B).
$$

原文的误差已经对实际模数求绝对和，乘至多 2 不会再付一次模数个数。半素数命中精确消失。四因子最大底数 $<M^{.28}<C$，因此剩下的供给全是三因子。

令 $a\le b\le c$ 为三因子的有序表，保留重数，$r$ 为不同底数个数。定义

$$
\begin{aligned}
 N_-&=\#\{q=abc\in R:a<b\le C<c\le H_0\},\\
 N_+&=\sum_{\substack{q=abc\in R\\ Z<c\le D}}(1+\mathbf1_{a<b}),\\
 R_{\rm sq}&=\#\{q=a^2c\in R:H_0<c\le Z\}.
 \end{aligned}
$$

以 $\mathscr E=G-\mathcal L_{\rm base}-T_\times=B_R+C_R+J_R\ge0$ 记[原三项误差](../assets/CROSS-CUBE-SIEVE.md)，有 $\mathscr E\ll U/L$。则

$$
\boxed{\quad \Xi=G-\mathscr E-N_--N_++R_{\rm sq}+O_B(M/L^B).\quad} \tag{1}
$$

**逐行核对。** 若 $c\le C$ 或 $c>D$，两个供给都为零。后一情形 $b<D/z<C$。若 $C<c\le D$，跨组供给恰为 $r-1$，三底相异时是 2，有重底时是 1。

* $b>C$ 迫使 $c<H_0$。不同的大底数各付一次，$b=c$ 时也只付一次。恰好补齐。
* $b\le C$ 时只有 $c$ 可付。低段付 1，$a<b$ 时少 1。中段 $H_0<c\le Z$ 付 2，$a=b$ 时多 1。高段 $Z<c\le D$ 付 0，少 $1+\mathbf1_{a<b}$。
* $c>H_0$ 时 $b<C$，所以两个高段不会漏掉大底数的第二次命中。$R_{\rm sq}\ll U/(zL)$ 见原文式 (1)。平方、立方、四次幂和其余重复结构已在 $\mathscr E$ 中按原式计入。

这说明仅限制两端的共同偏差并没有单独给出 (5)。原式要求素数行超过两个额外的非负合数计数，还要留正比例余量。

## 2. 逐点常数与一个消除低段损失的筛权

在 $u=\log_M a,v=\log_M b,w=1-u-v$ 的平面定义

$$
c_-=\iint_{\substack{.24\le u\le v\le1/3\\1/3<w\le32/75}}
     \frac{du\,dv}{uvw},\qquad
 c_+=2\iint_{\substack{.24\le u\le v\\ .48<w\le .50}}
     \frac{du\,dv}{uvw}.
$$

第二个区域自动 $v<1/3$。逐个充分大偶数有

$$
N_-\le(4c_-+o(1))V_M,\qquad N_+\le(4c_++o(1))V_M. \tag{2}
$$

对每个固定 $B>0$，除 $[X,2X]$ 内 $O_B(X/\log^B X)$ 个偶数外，两者分别是 $(c_\pm+o(1))V_M$。

**依据和边界。** 用[相位方向素数乘积上界筛式 (4)、(5)](PHASE-SIEVE.md)。把实际三个坐标以公比 $1+L^{-P}$ 划格，在所有固定切点处另切，取 $P>12$。尺度均大于 $M^{1/5}$，盒内乘积 $\asymp M$，格数为固定对数幂。反射端只筛一维，乘积序列平均分布到 $\sqrt M/L^{C_H}$，平方权支撑至其平方根，得每盒 $(4+O_H(\log L/L))\rho/L$ 乘无反射元组数，加 $O_H(M/L^H+M^{1/4})$。先定 $P$ 再选 $H$。整行边界外溢 $O(ML^{-P}+1)$ 个整数，每个至多 $3!$ 个标号。排序可先对前两位对称化再除 2，重复底数行总数 $\ll M/z$。固定乘积 $t\in[M/2,M)$ 时第三个指数为 $1-u-v+O(1/L)$。偏差只改变宽 $O(1/L)$ 的边界和积分内 $O(1/L)$ 的相对权。由素数定理分部求和，无反射数量为 $(c_\pm+o(1)) M/(2L)$。对数幂格足以给有界变差的积分，亦可先固定 $a,b$ 对 $c$ 作区间素数计数。故得 (2)。匹配主项由[平均度数引理](../assets/REFLECTED-PRIME-DEGREES.md)逐盒去对数权，先移去 $M-t<M/L^P$ 及行端点薄带，再取更细的内格。引理同时覆盖全部格的位置，不要求某个给定偶数满足渐近式。

低段面积 $(1/3-.24)^2/4$。在未对前两位排序的三角形上，$\log(uvw)$ 为凹函数，最小值在顶点，$uvw\ge(.24)(1/3)(32/75)$。高段面积 $(.04^2-.02^2)/4$，顶点给 $uvw\ge(.24)(.26)(.50)$。因此

$$
c_-\le49/768,\qquad c_+\le1/52,\qquad
 c_-+c_+\le829/9984<1/12.
$$

于是得到原式的一条**逐点负下界**和一条**几乎处处正下界**，

$$
\boxed{\quad \Xi\ge G-(829/2496+o(1))V_M,\qquad
    \Xi>(11/12)V_M\ \text{对几乎所有偶数}.\quad} \tag{3}
$$

第二式另用[平均度数篇第 5 节](../assets/REFLECTED-PRIME-DEGREES.md)的有序加权分拆证明。在该节最后一步用 $M\mathfrak S(M)/L$ 代替固定比例的容许误差，把此前的对数节省提高两次幂以上，即得加权和 $(1+o(1))\rho M$。每个无序分拆至多贡献 $2L^2$，故 $G\ge(1-o(1))V_M$。这里常数留有严格空隙。第一式无须任何素数对下界。采用[另篇的色散输入](CROSS-PAIR-DISPERSION.md)还能略微减小第一式的负常数。

**可以精确去掉 $N_-$。** 直接按 $d=ab$ 合并，定义

$$
\mathcal A_0=\sum_{z\le a\le b,\ ab\le M^{2/3}}
 \sum_{\substack{q\in R,\ d\mid q\\ t=q/d\ge b,\ C<t<Z}}
  (\mathbf1_{a<b}+\mathbf1_{b<t}).
$$

因 $1<t<z^2$，粗糙性使 $t$ 必素。排序唯一，$ab\le q^{2/3}$，每个模数只需一段与一个严格端点。按第 1 节的同张行表，

$$
\mathcal A_0=\sum\omega_c(F(c)-K_c)-R_{\rm sq}+N_-,
 \qquad T_\times=\mathcal A_0+N_+ .
$$

于是完全不买原六项也有

$$
0\le G-\mathcal L_{\rm base}-\mathcal A_0
     =\mathscr E+N_+\le (1/13+o(1)) V_M. \tag{4}
$$

这是读数条件下的逐点下界。它把低段漏计和平方多付都在同一个有序计数里消掉。若已给 $T_\times$，原下界本身的误差已经更小。

**同一模数上限下另一条常数证书。** 令 $J_3$ 为[有序约数篇式 (1)](../assets/ORDERED-DIVISORS.md)的行权总和，原文已证 $0\le J_3-G\le6C_4$，五种重数型多计 $6,3,2,1,1$。仅取[乘积筛篇](PHASE-SIEVE.md)的四因子单纯形，有

$$
C_4\le (4\kappa_4+o(1))V_M,\quad
 4\kappa_4\le\frac{4(.04)^3}{24\cdot6\cdot(.24)^3(.28)}
 =\frac{25}{54432}.
$$

因此 $G\ge J_3-(25/9072+o(1))V_M$。这是对过计代价的上估，不保证 $J_3$ 超过代价。对实际有限证书，可将 $o(1)$ 版本换成各盒的实际 Selberg 平方权总和加小反射素数例外及重底上界，不能直接略去余项。

## 3. 新增窄盒中的独立约束

取 $I=[.60M,.70M)$，$\mathcal B_0=\{d=ab:z\le a<b,\ .50D\le ab\le .51D\}$，记

$$
H_\square=\sum_{d\in\mathcal B_0}F(d;I),\qquad
 N_\square=\#\{(a,b,c):ab\in\mathcal B_0,\ a<b,\ abc\in R\cap I,\ c\in\mathbb P\}.
$$

这里按粗糙模型和两个小因子无序计。若放宽到任意小素因子，以下下界仍可用，渐近常数只对这里的子盒。准许 $a=b$ 至多多出 $O(M/z)$ 个元组。对每个命中

$$
(20/17)D\le q/d<(7/5)D .
$$

所以真三因子行的最大素数超过 $D$，它在 $T_\times$、$F_\omega-K_\omega$ 两处都没有贡献。它在 $\mathscr E$ 正好损失 1。余因子若合成，则为两个素数的乘积，记这类标记数为 $E_\square$。同一四因子行每个合格 $d$ 独立计一次，故 $H_\square=N_\square+E_\square$。

置 $\lambda=\log(13/12)$，$h=\log(51/50)$，$A_\square=4\lambda h\,V(I)/L$。则

$$
\boxed{\begin{aligned}
  &\max(0,H_\square-(4\lambda+o(1))A_\square)
         \le N_\square\le \min(H_\square,(4+o(1))A_\square),\\
  &N_\square=(1+o(1))A_\square,\qquad
    E_\square=(\lambda+o(1))A_\square\qquad\text{对几乎所有偶数}.
 \end{aligned}} \tag{5}
$$

第一行对每个充分大的偶数成立，$4\lambda<1/3$。例如逐点证明 $H_\square\ge A_\square/2$ 就能推出 $N_\square>A_\square/6$。尚未证明这个输入。这个盒子的自然尺度只有 $V_M/L$，不能单独补出固定比例的 $V_M$。

**常数推导。** 与[相位方向同轮第 3 节](PHASE-SUPPLY.md)的 $N_E$ 主项一致。这里另计算混入量并把所有命中用于第 4 节的容量。无反射条件下，

$$
\sum_{d\in\mathcal B_0}\frac1d=
 \frac hL\int_{.24}^{.25}\frac{du}{u(.50-u)}+O(L^{-2})
 =\frac{2\lambda h}{L}+O(L^{-2}).
$$

固定 $a$ 后 $b$ 在定比 $51/50$ 的区间，端点 $a\approx M^{1/4}$ 的排序截断只影响 $O(L^{-2})$。固定 $d$ 时，$I/d$ 中素数有 $(2+O(1/L))|I|/(dL)$ 个。粗糙半素数有 $(2\lambda+O(1/L))|I|/(dL)$ 个，因固定较小因子 $e$ 后对 $f$ 使用素数定理，积分仍是上面同一积分。$e$ 靠近 $\sqrt{q/d}$ 的定比带只影响相对 $O(1/L)$。故两类无反射主量之比为 $\lambda$。按第 2 节的盒筛与平均度数，分别乘上界 $(4+o(1))\rho/L$ 或平均值 $(1+o(1))\rho/L$。额外的 $ab$ 两个端点可用完整小格包住，每端误带至多 $O(DL^{-P}+1)$ 个整数乘积，每个乘积最多 $O(D)$ 个余数选择，仍可忽略。$4\log(1+1/12)<1/3$。

## 4. 哪些部分可以无损地加到证书上

有一条比从 $H_\square$ 里辨认真三因子更直接的用法。令

$$
\mathcal B=\{ab:z\le a<b,\ Y\le ab\le D\},\qquad
 u_d=F(d;(dD,M)),\quad U_>=\sum_{d\in\mathcal B}u_d .
$$

每个命中都满足 $q/d>D$ 且 $d<\sqrt q$。三因子必是最大底数超出 $D$ 且小对不低于 $Y$。四因子每个命中都在平方根边界的小端。由[三项分解](../assets/CROSS-CUBE-SIEVE.md)，$B_R\ge U_>\ge H_\square$。所以 (4) 的右侧筛权能再加整个 $U_>$，包括混入的四因子命中，不用先减 $E_\square$。

还可复用[互补约数图](../research-geometry/SEPARATION.md)的去平方版本。令每个 $\mathcal B$ 点容量为 $F(d)-u_d$，每个 $p\in[Y,D]$ 素数点容量为 $F(p)$，边只取不同的两双因子点或一双因子点和一素数点，要求乘积在许可域内。每边容量 1。令最大整数边数为 $\mu_{\rm red}$。则对任意隐藏子集，实际边在 $d$ 处一定满足 $q\le dD$，所以仍可装入缩小后的容量。逐行的 $B_A+J_A$ 支付原式相同，故

$$
\boxed{\quad P(A)\ge\mathcal L_{\rm base}(A)+\mathcal A_0(A)
   +F_A(\mathcal B)-\mu_{\rm red}
 \ \ge\ \mathcal L_{\rm base}(A)+\mathcal A_0(A)+U_>(A).\quad} \tag{6}
$$

这里 $F_A(\mathcal B)=\sum_{d\in\mathcal B}F_A(d)$。原 $T_\times$ 已给时，(6) 两处均可将 $\mathcal A_0$ 提至 $T_\times$。每条边至少消费一份双因子容量。新上限不增大旧最大边数，故证书逐点不弱于原匹配。不能再额外加 $U_>$ 或 $H_\square$。$J$ 已用于删除平方顶点。

**完整性。** 取精确许可图，即边积属于 $R$。对完整 $R$，所有允许边同时出现，因每个点在给定行上互补数唯一，所以 $\mu_{\rm red}$ 等于边总数。任意子集则可能有未用的许可边。完整 $R$ 上 $d\in\mathcal B$ 的剩余度差恰计互补数为平方或与 $d$ 相同的命中。确实 $Y\le q/d\le D$ 时互补数只能是素数、异底双素数或平方，$d=q/d$ 的自环另须扣出。即

$$
F(d)-u_d-\deg(d)=
 \#\{q\in R:d\mid q,\ q/d\le D,\ q/d\text{ 为平方}\}
 +\mathbf1_{d^2\in R}. \tag{7}
$$

自环项是 $q=d^2$，其中 $q/d=d$ 有两个不同底数。精确图需要逐边检查反射端点，按整行实现可到 $M$，不属于廉价区间读数。只知道外包图时仍有 (6)，无 (7) 的等号。

**匹配的精确剩余量。** 写 $E_A^0$ 为去掉平方顶点后积属于 $A$ 的边集，$S_{DD}(A)$ 数两异底均 $\le D$ 的半素数，$J_>(A)$ 数 $q=a^2bc\in A,\ b<c,\ bc>a^2,\ bc>D$，允许 $a=b$ 或 $a=c$。有

$$
B_A+J_A=F_A(\mathcal B)-|E_A^0|+S_{DD}(A)+J_>(A). \tag{8}
$$

半素数没有双因子点，只有 $S_{DD}$ 留下损失。三因子若有双因子点，其补数为唯一的大素数，超过 $D$ 则损失 1，否则成边。四因子的每个双因子点 $d\le\sqrt q$ 正好对应一次边界损失。大端 $d>\sqrt q$ 若互补数非平方，恰有一条边抵消它；若为平方，恰由 $J$ 的一次命中支付。$J$ 的大端 $bc>D$ 时它不在图中，形成 $J_>$。$d=\sqrt q$ 只计一次且无环。这里 $J_>\le J\ll U/(zL)$。对完整真图，原跨组权加匹配增益后只剩 $S_{DD}+C_R+J_>$；若逐边判定也收费，不能把这条等式视为低模数恢复。

## 5. 共同偏差与新增信息

* 换 Vaughan 的截断点、按[相位方向式 (12)](PHASE-ANALYSIS.md)换展开端、按[双线性篇第 6 节](CROSS-PAIR-BILINEAR.md)换成对数权反射残差，三者均可用同一个真实计数消去。换权需要 $2\log t\log(M-t)$ 和中点修正。两边的小误差不限制共同项的符号。[临界带绝对矩](../research-diffraction/CRITICAL-BAND.md)确实比混合项强，但[同余替代篇式 (5)、(6)](CROSS-PAIR-PARITY.md)说明连这条估计也容许共同偏差达到全负主量。
* (1) 中的两个非负计数只含合数。按实际因子盒计算其体积和上界筛，才得到 (2) 的额外数值限制。式 (5) 中若实测 $H_\square$，它另需每个双因子标签一个预定区间，至多 $O(D/L)$ 个标签。要保留常数间隙，所有这些读数的合并单侧误差需小于相应余量，$o(V_M/L)$ 足够。全段式 (5) 的原目标若有固定正余量，合并误差 $o(V_M)$ 足够。预筛展开依然能产生接近 $M$ 的实际模数。
* (7)、(8) 对完整图给出饱和约束。[同余替代篇式 (4)](CROSS-PAIR-PARITY.md)另给一条真反射端独有的同位置约束。当前没有对这几项作出足以迫使 $\Xi>0$ 的联合下界。

## 6. 真实整数上的逐点正供给，反射端放宽到三因子

下面保留三个实际素数 $a,b,c$ 及其全部位置限制，只把 $n=M-abc$ 必须为素数放宽为

$$
n\ge2,\quad P^-(n)\ge z,\quad n\text{ 平方自由},\quad \Omega(n)\le3 .
$$

这不是 $R$ 内的计数。设 $b_0(q)$ 取以下两种非负权之一，均先不看反射端。

1. 新盒 $q\in I$ 的 $a<b,\ d=ab\in\mathcal B_0$ 且 $q/d$ 为素数，权 1。
2. 原加权区的三异底 $q=abc$，因子均 $\ge z$，$M/2\le q<M$，权为所有落入 $\mathcal C$ 的因子之 $\omega$ 和。这与[第二轮式 (1)](CROSS-PAIR-BILINEAR.md)的三异底供给相同。

记 $X_0=\sum_q b_0(q)$，$S_{\le3}(b_0)$ 为有上述反射端限制的加权和。对每个充分大偶数都有

$$
\boxed{\displaystyle
 S_{\le3}(b_0)\ge
 \left(4\log(13/12)-\frac{25}{156}-o(1)\right)\frac{\rho X_0}{L}
 >\frac3{20}\frac{\rho X_0}{L}.} \tag{9}
$$

因此新盒大于 $3A_\square/20$，原加权区大于 $V_M/25$，两处均可提高充分大起点。前者用第 3 节的无反射体积，后者用[原加权区第 4 节](CROSS-PAIR-BILINEAR.md)的无反射积分 $J\ge.2724$，$(3/20)\cdot.2724>1/25$。这里不调用该节的反射平均分拆式。

**第一步，强制反射端粗糙。** 容许的 $q$ 权有界，真素数坐标已给。记 $A(d)=\sum_{d\mid M-q}b_0(q)$。对 $(d,M)=1$ 用 $g(d)=1/\varphi(d)$，仅在平方自由模数上使用。由[乘积盒平均式 (4)](PHASE-SIEVE.md)，固定 $\nu<1/2$ 可取任意对数精度的

$$
\sum_{\substack{d\le M^\nu\\(d,M)=1}}\mu^2(d)\,3^{\omega_0(d)}
       |A(d)-X_0g(d)|\ll_H M/L^H ,
$$

其中 $\omega_0$ 数不同素因子。可先对整小格用该式，再夹住端点。对行端点误带逐模数用 $O(ML^{-P}/d+1)$。对 $ab$ 切点误带不能逐模数照付全带个数。若误带涉及 $E$ 个整数 $q$，则实际读数的带权和至多
$\ll\sum_{q\text{ 在误带}}4^{\omega_0(M-q)}
\ll(E M L^{15})^{1/2}$，
由 Cauchy–Schwarz 和 $16^{\omega_0(n)}\le\tau_{16}(n)$。主量误差至多 $O(E L^3)$。第 3 节给 $E\ll ML^{-P}+\sqrt M$，取 $P$ 足够大后再提高格内精度。重复底数删去时也用此估计。$\ell<z$ 若整除 $M$ 则不能整除 $n$，在筛素数中去掉。对余下的素数用一维线性下筛，短段条件与[同余篇第 3 节](CROSS-PAIR-PARITY.md)相同，得粗糙反射端的加权量至少为

$$
\left(\frac2\nu\log(\nu/.24-1)-o_\nu(1)\right)\frac{\rho X_0}{L}
 \qquad(.48<\nu<.50).
$$

去掉 $n=1$ 及重复素因子至少 $z$ 的位置只损失 $O(1+M/z)$。余下 $n$ 至多有四个素因子。

**第二步，扣除四因子。** 对平方自由四因子 $n$，因 $\sum_{\ell\mid n}\log_M\ell=\log_M n\le1$，有逐行覆盖

$$
\mathbf1_{\Omega(n)=4}\le
 \sum_{\substack{\ell\mid n\\ z\le\ell<M^{.26}}}
     \frac{.26-\log_M\ell}{.04}
 \quad\text{在筛后平方自由行上}.
$$

这里 $\ell$ 取素数。$\ell\mid M$ 的全部例外由 $\sum_{\ell\mid M,\ell\ge z}O(M/\ell)\ll ML/z$ 支付。对每个其他 $\ell$，记 $t=\log_M\ell$，固定这项后用水平 $M^\nu/\ell$ 的上筛。只需筛到 $(M^\nu/\ell)^{1/2}<z$，此时上筛参数恰为 2，故主量上界为

$$
\frac{\rho X_0}{L}\frac{2+o_\nu(1)}{(\ell-1)(\nu-t)}.
$$

筛余项用第一步的同一张误差表。实际模数 $\ell d\le M^\nu$，$d$ 的素因子都小于 $z$，故 $\ell$ 可唯一识别。大素数的固定权至多 $1/2$。对 $\ell$ 分部求和，先取固定 $\nu$ 的上极限，再令 $\nu\uparrow1/2$，四因子常数至多

$$
\frac{2}{.04}\int_{.24}^{.26}\frac{.26-t}{t(.50-t)}\,dt
 \le \frac{(.02)^2}{.04\cdot.24\cdot.26}=\frac{25}{156}.
$$

结合 $\log(1+x)\ge x-x^2/2$ 即得 (9)。这里使用的是原始素因子对同一反射整数的约束。若要把 (9) 升为原盒内的真素数下界，还要控制反射端恰有两个或三个素因子的总量。它们都可能占据整个已证下界。

### 附核，式 (9) 用的盒估计

为便于单独检查 (9)，这里给出[乘积盒平均式](PHASE-SIEVE.md)在本篇的短证。先在一个有标号矩形上计算，不带 $3^{\omega_0(d)}$。每个坐标是一段尺度至少 $M^{1/5}$ 的素数，所有实乘积 $\asymp M$。取一非空真子集与其补集，得两列有界卷积系数，尺度 $A,B$ 满足 $AB\asymp M$，$A,B\ge M^{1/5}$。正交展开中，主特征少掉的非互素元组逐模数 $O(M^{4/5})$，因为模数只有有界个大素因子。除以 $\varphi(d)$ 后总损失 $O(M^{4/5}L)$。

非主特征按导子 $f$ 写 $d=kf$，两列都先加与 $k$ 互素的限制。$f\le L^J$ 时回到各个素数坐标，对其中一个用 Siegel–Walfisz 及分部求和，剔除 $k$ 的素因子只损失有界项。对每个固定 $J$，选足够高的精度可吸收全部 $f$ 与 $\sum_k1/\varphi(k)\ll L$。若 $F<f\le2F$、$F\ge L^J/2$，用 $\varphi(kf)\ge\varphi(k)\varphi(f)$，固定 $k$，Cauchy–Schwarz 和两次[乘法大筛定理 2](https://users.renyi.hu/~gharcos/large_sieve.pdf)给出此块的上界

$$
\ll \frac{\sqrt{(F^2+A)(F^2+B)AB}}{F\varphi(k)}
 \ll\frac{M/F+M/\sqrt A+M/\sqrt B+F\sqrt M}{\varphi(k)} .
$$

最后一项用 $F\le M^\nu$，其余先增大 $J$，求和只多 $O(L^2)$。若需第 2 节的平方根水平，把 $M^\nu$ 换为 $\sqrt M/L^{C_H}$ 并增大 $C_H$。最后记单个绝对误差为 $e_d\ll M/\varphi(d)$，由

$$
(\sum_d3^{\omega_0(d)}e_d)^2
 \le(\sum_de_d)\sum_d9^{\omega_0(d)}e_d
 \ll(\sum_de_d)ML^9
$$

得到所用加权版本。末步欧拉积每个素数的因子至多 $1+9p/(p-1)^2$。该证明只对有标号小格分离变量，排序用交换坐标的对称性并另删相等底数，乘积边界另由第一步误带估计处理。
