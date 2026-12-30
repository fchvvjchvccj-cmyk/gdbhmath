# C0019　多列同时过筛时，共同的大素因子怎样记账

整理　**Le Cao**　·　[首页](../../README.md) · [总索引](../README.md) · [D61　五次方根筛与奇偶性](../five-research/D.md)

2026-12-29 · [档案](../conjectures/C0019.md) · [索引](../conjectures/README.md) · 复算 · Lean · [记录](../worklog/2026-12-26-rough-parity.md)

**用途。** [真实交集篇](C0019-TUPLES.md)只需一列粗数，其他平移位置都要求素数。若考察第二排标记各层之间能否互相替代，两列甚至更多列都要允许合数。这里给出具有同一均方指数的主项。特别要区分两个位置在整数上相同，和它们只在某个素数处同余。前者不在本估计内，后者在主项里有共同标记。使用[项目零点条件](C0019-LEAN.md)，当作假设，解析推导在纸面。

## 1　定义和结论

$N$ 充分大，$I=(N/3,2N/3)$，$I_*=(N/6,5N/6)$，$L=\log N$，$H=\lfloor N^\beta\rfloor$，$1/2<\beta<1$。写 $z=N^{1/5}$，$D=\lfloor N^{1/4}\rfloor$，$\mathcal P=\{p\text{ 素数}: z<p\le D\}$。$A_j(u)$ 是 $P^-(u)>z,\ \Omega(u)=j$ 的指示，$j=1,2,3,4$。$F_j=F_{j,1/5}$ 用[校正篇式 (4)](C0019-CALIBRATE.md)，置 $F_0=0$。对正整数 $d$ 定义

$$
F_{j;d}(u)=F_j(u)-\sum_{p\mid d,\ p\in\mathcal P} F_{j-1}(u/p).
 \tag{1}
$$

对 $u\in I_*$，$F_1(u)=1/\log u$。$d\le D$ 时括号内至多一个标记，扩展到所有分母时仍按**和**保留。

固定 $m\ge1$，取 $u_i=\psi_i(x)+v_i$，$\psi_i(x)=x$ 或 $N-x$，$|v_i|\le 10H$，令 $r_i$ 为 $u_i=0$ 的根，$r_0=0$。各移动列的层数 $j_i\in\{1,2,3,4\}$ 固定，锚定在 $x$ 的一列为素数。写

$$
T(\mathbf v)=\sum_{x\in I,\ x\ {\rm prime}}\prod_{i=1}^m A_{j_i}(u_i).
$$

对各素数 $p$ 取 $S_p\subset\{0,\ldots,m\}$，只有有限个非空，$d_i=\prod_{p:i\in S_p}p$。记

$$
E_{p,S}=\frac1p\sum_{x\bmod p}
   \prod_{i\in S}\left(\frac p{p-1}\mathbf1_{x\not\equiv r_i\bmod p}-1\right).
$$

定义分组主项

$$
M(\mathbf v)=
 \sum_{x\in I\cap\mathbb Z}\frac1{\log x}
  \sum_{(S_p)}\left(\prod_p E_{p,S_p}\right)
     \prod_{i=1}^m F_{j_i;d_i}(u_i).
 \tag{2}
$$

当 $0,r_1,\ldots,r_m$ 是互异整数时，分组和绝对收敛。只在这种位移上求和，有

$$
\boxed{\displaystyle
 \sum_{\mathbf v}^{*}|T(\mathbf v)-M(\mathbf v)|^2
       \le H^{m-1}N^{5/2+o(1)}.}
 \tag{3}
$$

三处平移的应用是两个有序标记在同一张双素数表上的内积。式 (3) 的右边容得下指定一个位移的异常，须保留这个限制。

## 2　单列的近似

仍写 $c_d(u)=\sum_{a\bmod d,(a,d)=1} e(au/d)$，$e(t)=\exp(2\pi i t)$。令

$$
K_j(u)=\sum_{d\le D}\frac{\mu(d)c_d(u)}{\varphi(d)}F_{j;d}(u)
 \quad (u\in I_*).
$$

$A_j,K_j$ 在此宽窗外补零。由[校正篇式 (5)](C0019-CALIBRATE.md)，每个 $F_{j;d}$ 在宽窗上的上界和总变差均为 $O(1/L)$，常数不依赖 $d\le D$。宽窗只将端点改动一个常数倍，密度估计的证明相同。由 Ramanujan 和的约数展开，$|K_j|\le N^{o(1)}$。并且

$$
\|\widehat{A_j-K_j}\|_\infty\le N^{3/4+o(1)} .
 \tag{4}
$$

取狄利克雷近似 $\alpha=a/b+\theta$，$(a,b)=1$，$b\le\lfloor\sqrt N\rfloor$，$b|\theta|\le1/\lfloor\sqrt N\rfloor$。对 $A_j$ 的和按与 $b$ 的公因子分。单位项用[校正篇式 (6)](C0019-CALIBRATE.md)，得到 $\mu(b)/\varphi(b)$ 乘 $F_j(u)e(\theta u)$ 的积分。误差 $N^{3/4+o(1)}$，其中互素附加项只在 $b>z$ 时才出现。公因子含两个以上素因子（按重数）时至多 $O(N^{3/5+o(1)})$ 行。若公因子恰为素数 $p>z$，置 $u=pn$，再用同一式，主项为

$$
\frac{\mu(b/p)}{p\varphi(b/p)}
    \int_{I_*} F_{j-1}(u/p)e(\theta u)\,du .
$$

若 $p>D$ 则直接用 $O(N/p)$。$j=1$ 时该项为空。$p\le D$ 时尺度 $N/p\ge N^{3/4}$，余项仍在 (4) 范围内。

若 $b>D$，全部主项为 $O(N^{1+o(1)}/b)$，已经足够。若 $b\le D$ 且 $p\mid b$ 参与标记，则 $\mu(b/p)/\varphi(b/p)=-(p-1)\mu(b)/\varphi(b)$。把 $(p-1)/p$ 换成 1 的损失至多 $N^{3/5+o(1)}$。这样得到 (1) 的系数。将积分换成和的误差 $O(1+N|\theta|)$。$K_j$ 的其余简分数与 $\alpha$ 的圆周距离至少 $1/(2bD)$，互距至少 $D^{-2}$，由分部求和总费用 $\ll bD+D^2L$。故得 (4)。

## 3　同时移动的密度如何处理

逐个用 $K_j$ 替换 $A_j$，按[真实交集篇 §3](C0019-TUPLES.md)的 Parseval 论证，平方费用已在 (3) 的预算内。下面要算替换后的主项，密度 $F_{j_i;d_i}(u_i)$ 同时依赖分母和位移，故不能在对位移使用大筛时把它当成固定系数。

记 $M_0=8N$，在此循环群上把 $F_{j;d}$ 截在 $I_*$ 内，作有限展开

$$
F_{j;d}(u)=\sum_{-M_0/2<h\le M_0/2} f_{j;d}(h)e(hu/M_0),
 \qquad |f_{j;d}(h)|\ll (1+|h|)^{-1}.
 \tag{5}
$$

这是有界变差和分部求和。固定 $\mathbf h$ 后，用 $u_i=\epsilon_i(x-r_i)$，$\epsilon_i=\pm1$。取 $c_{d_i}(u_i)=c_{d_i}(x-r_i)$ 中的简分数 $\alpha_i$，令

$$
\eta=\sum_i\alpha_i\bmod1=a/b,\quad
 \theta=\sum_i\epsilon_i h_i/M_0,\qquad
 w=\prod_i\frac{\mu(d_i)}{\varphi(d_i)} .
$$

此时 $x$ 上只需求 $\widehat P(\eta+\theta)$，$P$ 为 $I$ 内素数指示。位移相位为 $e(-\sum_i\alpha_i r_i)$ 乘依赖 $\mathbf h,\mathbf v$ 的共同单位因子。令 $U=\mathbf1_I/\log x$，约定只在 $I$ 上求值。我们将 $\widehat P(\eta+\theta)$ 换成

$$
\mathbf1_{b\le D}\,\frac{\mu(b)}{\varphi(b)}\widehat U(\theta).
 \tag{6}
$$

证明此替换费用至多 $H^m N^{3/2+o(1)}$。以下把 (5) 的系数上界 $\omega(\mathbf h)=\prod_i(1+|h_i|)^{-1}$ 提到外面，剩下的系数一致有界。对每个 $\mathbf h$，在位移上作大筛，再按 $\eta$ 使用[真实交集篇式 (6)](C0019-TUPLES.md)。若以 $E_b(\eta,\theta)$ 记替换的差，所得平方界为

$$
H^m N^{o(1)}
 \sum_{b\le D^m}b^{-2}\sum_{a\bmod b}^{*}|E_b(a/b,\theta)|^2 .
 \tag{7}
$$

星号取简分数。$b>D$ 时按 $B<b\le2B$ 分段，统一平移 $\theta$ 不改变频率的互距，按普通大筛给每段 $B^{-2}(N+B^2)N^{1+o(1)}\le N^{3/2+o(1)}$。下分两种情况处理 $b\le D$。

**小偏移。** 若 $\max_i|h_i|\le \sqrt N/m$，则 $|\theta|\le1/(8\sqrt N)$。对 $P$ 用 (4) 在 $I$ 上的素数层版本。$K_1$ 和 $\eta$ 匹配的分数给出 (6)，其他分数距 $\eta+\theta$ 至少 $7/(8D^2)$，总费用 $\ll D^2 L$。于是 $|E_b|\le N^{3/4+o(1)}$。又 $\sum_{b\le D}\varphi(b)/b^2\ll L$，足够。

**大偏移。** 此处单个 $\theta$ 可能把另一个大峰搬过来，改在偏移量上取平均。将有符号整数 $h_i$ 分为单点零和正负各自的二倍段，取一段最长尺度 $R\gg_m\sqrt N$ 的坐标，其他先固定。若切点穿过一段，可放大到整个二倍段。对每个固定 $\eta$，用长度 $M_0$ 的 Parseval，

$$
\sum_{h_i\text{ 在此段}} |\widehat P(\eta+\theta)|^2
 \le M_0\sum_x |P(x)|^2\ll N^2 .
$$

因为这个坐标走过的频率在循环群上互异。对 (6) 也一样。除以 $R$ 后 $\ll N^{3/2}$。在这个坐标的和中 $\omega$ 含 $O(1/R)$，用柯西先合并这一段再取平方，正好给出刚算的平均。亦可把 (7) 对 $\mathbf h$ 以 $\omega$ 作加权平均，$\sum\omega\ll L^m$。各段总费用满足声称的界，且 $H^m N^{3/2}\le H^{m-1}N^{5/2}$。

## 4　整周期公式

换成 (6) 后合回 (5)。多出分母 $d_0=b\le D$ 和频率 $\alpha_0=-\eta$，故在 $\sum_{i=0}^m\alpha_i=0$ 下求和。按每个素数出现在哪些分母中分组，求完分子和即得 (2) 的形式，暂时 $d_0,\ldots,d_m\le D$。在同一组内各 $F_{j_i;d_i}$ 不依赖分子。

如[真实交集篇 §5](C0019-TUPLES.md)，对于任意固定小 $\delta>0$，将某个 $d_i^{1-\delta}$ 乘入分组的绝对和。$p$ 不整除任意两根之差时，空项以外的总预算 $O_m(p^{-1-\delta})$。其余处是 $O_m(p^{-\delta})$，只涉及 $O_m(L/\log L)$ 个素数。每个密度的 $1+\omega(d_i)$ 项数（此处 $\omega(d_i)$ 指不同素因子个数）至多 $2^{\omega(d_i)}$，可在每个非空局部项多付 $2^{m+1}$。故加权总和为 $N^{o(1)}$。这给绝对收敛以及任一分母大于 $D$ 的尾界 $N^{3/4+o(1)}$，已包括 $x$ 求和。得 (2)、(3)。

若要无条件在[原来对数幂的邻表](C0019-CORNERS.md)上使用本步骤，仍缺少对多列移动粗数的相同替换界。下文只在已述假设下使用。

## 5　两列同时标记时的局部算式

考虑 $m=3$，四根为 $0,V,r,t$。$x,V-x$ 要求为素数，另两列分别取第 $a,b$ 层。对一个素数 $p$，以 $L_p$ 记全部根给出的局部因子，即 $\sum_S E_{p,S}$。用 $L_p^{-r},L_p^{-t},L_p^{-r,-t}$ 表示从四个位置中删去相应位置后的因子。删的是位置，若别处余数相同仍须保留。$r$ 列取 (1) 的某个标记项，要在该素数处限制 $S$ 含 $r$ 的下标。$t$ 列同理。从不带标记到两列在同一素数处都取标记，四个系数依次是

$$
L_p,\quad L_p-L_p^{-r},\quad L_p-L_p^{-t},\quad
 L_p-L_p^{-r}-L_p^{-t}+L_p^{-r,-t}.
 \tag{8}
$$

(1) 的两个减号在双标记项给正号。不同素数处的选择可分别相乘。同一个素数处，最后一项除以 $L_p$ 和两个单独比值的乘积一般不同。例如模 5 的余数为 $(0,1,2,2)$，两个比值分别为 $1/5$，联合比值为 $9/25$。这只是有限局部例，实际取 $p>z$。

**按最后一个根展开。** 对 $p\ge5$，令 $k=\#\{0,V,r\bmod p\}$，$J(t)=\mathbf1_{t\equiv0,V\text{ 或 }r\bmod p}$，并记

$$
u_p(t)=\frac{pJ(t)-k}{(p-1)(p-k)},\qquad
 a_p=1-\frac{L_p^{-r,-t}}{L_p^{-t}} .
 \tag{9}
$$

以 $u_p^0$ 记只用 $0,V$ 两根定义的对应函数。用 $L_p^{-t}$ 除 (8) 的四项，顺序得到

$$
1+u_p,\qquad a_p+v_p,\qquad u_p,\qquad v_p,\qquad
 v_p=u_p-(1-a_p)u_p^0 .
 \tag{10}
$$

这里 $a_p$ 与 $t$ 无关。$u_p,v_p$ 的均值为零，且

$$
\mathbb E_{t\bmod p}|u_p(t)|^2=\frac{k}{(p-1)^2(p-k)},\qquad
 a_p=\begin{cases}
 1/p,&r\equiv0,V\bmod p,\\
 -k_0/(p(p-k_0-1)),&\text{其余情形},
 \end{cases}
 \quad k_0=\#\{0,V\bmod p\}.
 \tag{11}
$$

这些关系只需代入不同余数数目。特别地，$t\equiv r$ 给出 $u_p=1/(p-1)$。若 $r$ 还与 $0,V$ 同余，则 $v_p/u_p=1/p$。若 $r$ 与两者均不同余，则 $v_p/u_p=1+O(1/p)$。这两个情形对同一编号的检验很重要。

## 6　核对范围

程序在大一档检查 1799 种模 5、7、11 的局部情形，其中 1148 种的双标记比值不等于两次单标比值相乘。另按完整 35 和 385 周期分别从分母展开及按标记分组重建 6 个例子，并验单标费用和有限移频。Lean核对 13 条有理、实数和有限求和引理。多列傅里叶估计、平均误差及项目零点条件不在有限重放内。式 (3) 仍需不同整数根，不能在反射到同一个整数后代入它。
