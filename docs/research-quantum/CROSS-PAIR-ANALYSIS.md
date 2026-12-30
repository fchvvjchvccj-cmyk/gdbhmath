# 跨立方根的联合项有多大，哪些模数真正需要

整理　**Le Cao**　·　[首页](../../README.md) · [总索引](../README.md) · [素数分拆、量子方法与筛法](../contents/research-quantum.md)

2026-12-16 · [逐行筛权](CROSS-PAIRS.md) · [信息量](CROSS-PAIR-DATA.md) · [文献与量子方法](CROSS-PAIR-SOURCES.md)

第二轮进一步将式 (2) 中 $c$ 的上限降至 $M^{.48}$ 来做单侧估计。计入双倍支付及平方修正后，几乎所有目标的主项系数仍至少为 $0.2724$。[逐点解析归约](CROSS-PAIR-BILINEAR.md)给出无条件可处理的模数范围和未控制的相关和，第 4 节的两个逐点猜想仍待证明。

沿用筛权篇记号，$z=M^{0.24}$，$h=M^{0.28}$，$K=M^{1/3}$，$D=\sqrt M$，$Y=D/2$。除第 2 节外取完整的真实 $R$。第 3 节给出几乎所有偶数的估计，依赖项目的[平均度数篇](../assets/REFLECTED-PRIME-DEGREES.md)。第 4 节只有充分条件，未从平均结果推出逐点正性。下文的解析推导均未形式化。

## 1. 三种不同的成本

**直接按整除模数计。** 令 $\mathcal E$ 为 $z\le a\le K<c\le D,\ ac\le M/z$ 的素数对。写 $F$ 到更大模数时仍保留同一预筛。

$$
T_\times=T_{13}+T_{23}=\sum_{(a,c)\in\mathcal E} F(ac),\qquad
 M^{43/75}<ac\le M^{19/25}. \tag{1}
$$

这里 $43/75=0.24+1/3$。因此 $q/(ac)<M^{32/75}<z^2$，而 $q/(ac)>1$。余因子在 $R$ 上必为素数。反过来，若余因子是 $\ge z$ 的素数，整行自动通过预筛。因此可将预筛完全写成第三个因子的素性和大小要求，得到

$$
\boxed{\quad T_\times=
 \sum_{\substack{K<c\le D\\c\in\mathbb P}}
 \sum_{M/(2c)\le n<M/c} b(n)\,\mathbf1_{\mathbb P}(M-cn),\qquad
 b(n)=\sum_{\substack{ar=n\\z\le a\le K,\ r\ge z\\a,r\in\mathbb P}}1 .\quad} \tag{2}
$$

这是有角色区分的乘积 $q=arc$。若 $a=r$ 或 $c=r$，仍只给对应的数值对一次。若三个因子互异，可有两种选择，恰与 $xy$ 一致。$0\le b(n)\le2$，$Y\le n<M^{2/3}$。按 $c$ 固定仅有 $c\le D$，换来的条件是 $n$ 带半素数权。按 $n$ 固定则 $M-cn$ 与 $c$ 均须为素数。普通无权等差数列素数计数不能直接估计任一版本。

**展开预筛。** 对只含 $\ge z$ 素因子的 $d$，写 $P_{<z}=\prod_{\ell<z,\ \ell\in\mathbb P}\ell$。则

$$
F(d)=\sum_{\substack{e\mid P_{<z}\\de<M}}\mu(e)
 \#\{p\le M/2:p\in\mathbb P,\ p\equiv M\bmod de\}. \tag{3}
$$

因为 $(d,e)=1$，且 $q=M-p$。若 $(M,de)>1$，不能直接套用互素类主项，满足同余的素数只能是公共素因子。式 (3) 的非空模数上界是 $M$，没有统一停在 $D$。若将 $e$ 截到 $E_d$，最大显式模数 $<M$ 且 $\le\max_d d E_d$，必须另付截去部分的有符号误差或用已证的上下筛替换。对每个 $m=de$，$d$ 是它的全部 $\ge z$ 的素因子幂的乘积，分解唯一。将筛权篇式 (2) 中的 $T_\times$ 先按本篇式 (1) 写成 $F(ac)$ 之和，再统一按式 (3) 展开，合并后每个模数的系数绝对值至多 1。尽管没有大的重复系数，仍需控制整个模数范围。用 (2) 可完全避开对 $T_\times$ 作 (3)，不能同时消去 $\mathcal L_0$ 中的筛后条件。

## 2. 改按一对因子收费，最大显式模数可降为四分之三次幂

这一节允许任意 $\mathcal A\subseteq\mathcal Q$，仍令 $B=M/L$，在真端点时令 $B=U_M$。只讨论恢复 $T_\times$ 的等价或单侧读法，不把这些新增大模数计入原有 $F(d),d\le D$。

**有预定区间时精确。** 对每个 $xy=d$，$z\le x\le y\le D$，$x,y$ 为素数，$M^{0.52}<d<M^{3/4}$，令 $t=q/d$。只在 $d\mid q$ 时使用下表。这里的 $x,y$ 临时表示底数。

| 选择的数值对 | 对 $t$ 的限制 | 加入的权 |
| --- | --- | ---: |
| $y>h$ | $t\ge y,\ K<t\le D$ | $1+\mathbf1_{x<y<t}$ |
| $x\le h,\ K<y\le D$ | $x\le t\le h$ | $1+\mathbf1_{x<t<y}$ |

其余权为 0。两个条件互斥。$t$ 必为素数，因为 $1<t<M^{0.48}=z^2$。对有贡献的行按重数排序为 $a\le b\le c$。跨组要求 $K<c\le D$，且至少一个 $\le K$，后者从 $q<M$ 自动成立。

* $b>h$ 时选择 $d=ab$，是第一行。$d>M^{0.52}$ 且 $d=q/c<M^{2/3}$。
* $b\le h$ 时选择 $d=ac$，是第二行。$d>zK>M^{0.52}$ 且 $d^2\le qc<M^{3/2}$。

反推亦成立。两种规则分别留下最大、居中因子，重数相同也只会选到唯一的数值对。三底数加 2，两底数加 1，恰为 $xy$ 在筛权篇中的原义。对每个 $d$，上表权 $v_d(q)$ 只需以 $dx,dy,dh,dK,dD$ 切开区间，等号单列。所以可把 $T_\times$ 精确写成有界个预定区间的 $F(d;I)$ 之和，每个显式 $d$ 恰含两个计重素因子。与[最大因子递推](../assets/ORDERED-DIVISORS.md)相比，这里避免用三个素因子的模数，依靠的是跨组条件自动排除四因子行。

**只有总数时单侧。** 对 $q\in[M/2,M)$ 的实变量取 $v_d^-=\min v_d(q)$，$v_d^+=\max v_d(q)$。上下包络给出

$$
\sum_d v_d^- F(d)\le T_\times\le\sum_d v_d^+ F(d),\qquad
 \sum_d(v_d^+-v_d^-)F(d)\ll B/L . \tag{4}
$$

有变化必有 $dx,dy,dh,dK,dD$ 中一项落在 $[M/2,M]$。对 $dx=x^2 y$ 固定 $y$，则 $x$ 的范围端点比至多 $\sqrt2$。对 $dy$ 固定 $x$，其余三类也固定 $x$，得到端点比至多 2 的 $y$ 段。于是 $\sum 1/d\ll1/L$，平方项可直接计入有序求和。用筛权篇容量 $F(d)\ll B/d$ 即得。将式 (4) 左端代入 $\mathcal L_\times$ 仍有同阶单侧误差。它与直接给出 $T_\times$ 的区别是另买了许多筛后整除总数。

**不能随意把指数再固定降低。** 只允许整批 $F(d)$ 且要求在所有子集上以 $o(B)$ 误差恢复 $T_\times$ 时，固定的指数 $3/4-\delta$（$\delta>0$）不足。否则与 $\mathcal L_0$ 组合就以 $o(B)$ 恢复 $P$，同[一般域下界](../assets/DIVISOR-TOTALS.md)矛盾。对真端点好目标，引用[四因子分配下界](../assets/PRIME-ENDPOINT-QUADS.md)有同一推论。只需在两篇允许范围内取更小固定 $\delta$ 再用单调性。后一推论依赖该项目长证明，未在此逐步重证。此结论不限制式 (2) 那种带额外素性权的输入。

## 3. 改进幅度，保留真实端点的目标平均

定义

$$
\rho(M)=2\prod_{\ell>2}\left(1-\frac1{(\ell-1)^2}\right)
             \prod_{\ell\mid M,\ \ell>2}\frac{\ell-1}{\ell-2},\qquad
 V_M=\frac{\rho(M)M}{2L^2}\asymp U_M ,
$$

$\ell$ 取素数。比较 $\rho$ 与 $W$ 时，每个奇素数的额外比率为 $1+O(1/\ell^2)$，故常数一致。令

$$
\mathcal P=\{(u,v):6/25\le u\le1/3,\quad 1/3<v\le1/2,\quad u+v\le19/25\},
 \qquad I=\iint_{\mathcal P}\frac{du\,dv}{uv(1-u-v)}.
$$

**定理。** 固定任意 $R_1>0$。除 $[X,2X]$ 内 $O_{R_1}(X/\log^{R_1}X)$ 个偶数外，有

$$
T_\times=V_M\left(I+O(1/L)\right),\qquad
 \mathcal L_\times-H=V_M\left(I+O(1/L)\right),\qquad
 \frac13<I<\frac5{12}. \tag{5}
$$

第二式由[筛权篇式 (3)、(4)](CROSS-PAIRS.md)即得。这里没有用到 $G$ 的下界。将 $u$ 区间在 $7/25$ 处分开，同一证明分别给出 $T_{13},T_{23}$ 的主项，两个子域均有正面积。

**常数的有理夹界。** $\mathcal P$ 面积等于矩形面积减去右上角直角三角形面积，即 $7/450-(11/150)^2/2=193/15000$。三个正数 $u,v,1-u-v$ 和为 1，均在 $[6/25,1/2]$，故乘积至多 $1/27$，至少 $(6/25)(13/50)(1/2)=39/1250$。后一界可把两内点固定和向两侧移动以减小乘积，直至两个坐标触边。于是 $27\cdot193/15000\le I\le193/468$，得到式 (5) 的严格不等式。

**先去掉反射素数条件。** 用 $T_\times^0$ 表示在全体 $\mathcal Q$ 上的计数。按式 (2) 固定 $a,c$，余下的素数 $r$ 必须在

$$
[M/(2ac),M/(ac))\cap[z,\infty).
$$

当 $ac\le M/(2z)$，由带对数节省的[素数定理](https://tigerweb.towson.edu/akumchev/distributionofprimesnotes.pdf)，该段计数为

$$
\frac{M}{2acL}\left(\frac1{1-u-v}+O(1/L)\right),\qquad
 u=\log_M a,\quad v=\log_M c .
$$

因为下端至少 $z$，对数变化为 $O(1)$，误差一致。$M/(2z)<ac\le M/z$ 的边带先固定 $a$ 再对 $c$ 求倒数和，花费 $O(1/L)$，行数至多 $O(M/L^2)$。对任意 $6/25\le l\le r'\le1$，分部求和给 $\sum_{M^l\le p\le M^{r'}}1/p=\log(r'/l)+O(1/L)$，$p$ 取素数。对内外层分别分部求和，将两份倒数权替换为 $du/u,dv/v$，因 $1-u-v\ge6/25$，权和分段导数有界，斜边切点只分成有限段。边带补全同样花费 $O(1/L)$。故

$$
T_\times^0=\frac{M}{2L}\big(I+O(1/L)\big). \tag{6}
$$

这里 $a,c$ 的角色已固定，没有再除以 $2$ 或 $3!$。

**把反射条件放回来。** 令 $p=M-arc$，先用 $w(p)=(\log p)\mathbf1_{\mathbb P}(p)$，非正处为零。对任意实区间 $J\subseteq[M/2,M)$，记 $T^0(J)$ 为仅计 $arc\in J$ 的上式三元组数，$T^w(J)$ 为同批加权 $w(p)$ 的和。由[平均度数篇式 (2)](../assets/REFLECTED-PRIME-DEGREES.md)，在同一批好目标上有

$$
T^w(J)=\rho(M)T^0(J)+O(WM/L^5) \tag{7}
$$

对全部 $J$ 一致。以下给出从盒子到区间的细节。

1. 在 $[z,K],(K,D],[z,M/(zK)]$ 上分别给 $a,c,r$ 分格，比例宽度在 $[L^{-9},3L^{-9}]$，末尾过短的格并入前格。端点用互不重叠的约定。丢掉 $p<M/L^8$ 的末段和所有跨越所需乘积边界的格子。它们在原区间中的整数乘积共 $O(M/L^8+1)$ 个，每个有至多两个角色分解，加权也只损失 $O(WM/L^7)$。
2. 对每个内格用该引理，参数可取 $c_0=0.2$、宽度指数 $B_0=12$、$r_0=2$、精度指数 $H_0=10$。平均侧是 $c$，另一侧是 $a,r$。全部尺度和离 $M$ 的距离符合条件。先把平均绝对偏差用作和的偏差，得到带 $\log a\log c\log r$ 的左侧等于带同一权的右侧乘 $\rho$，相对误差 $O(L^{-10})$。一个格内各因子对数的相对变化 $O(L^{-10})$，非负性允许去权。空格直接略去。
3. 各格的误差按其主质量相加，合计 $\ll WL^{-10}T_\times^0$。统一性来自原引理对所有盒子同时成立，区间可随 $M$ 选。由此得 (7)。

最后要将 $\log p$ 换成 $L$。对 $t\ge0$，用 $J$ 限制 $p\le Me^{-t}$，有

$$
T^0(J)\ll M e^{-t}/L + M/L^5 . \tag{8}
$$

确实，固定 $a,c$ 后按长度 $\le Me^{-t}/(ac)$ 的区间数素数 $r\ge z$。用素数定理的两端误差 $O(M/(ac L^5))$，只需考虑 $ac\le M/z$，再求倒数和。允许非整数端点。对 $p\ge M/L^8$，有 $\log p\ge L/2$。将 (7)、(8) 代入 $\log(M/p)=\int_0^{8\log L}\mathbf1_{p\le Me^{-t}}\,dt$，得到

$$
\sum_{\substack{a,c,r\\p\ {\rm prime},\ p\ge M/L^8}}
 \log(M/p)\le\frac2L\int_0^{8\log L} T^w(J_t)\,dt\ll WM/L^2 .
$$

小 $p$ 仍按整数乘积数处理，成本 $O(M/L^7)$。因此 $L T_\times=\rho T_\times^0+O(WM/L^2)$，结合 (6) 得证。简单地取 $\log p=L+O(\log L)$ 会多损失一个 $\log L$，这里用尾区间平均去掉了它。

**所用项目引理的边界。** 其大弧在模数 $\le(\log X)^C$ 上用 Siegel–Walfisz，各乘数是单位，多个独立单位的乘积只给一份单位群平均。小弧先把乘数侧的非负平方和放宽为全整数，再用几何级数估计和对目标的 Bessel 不等式。后一步仅给目标平均。此处用到了该篇第 1–4 节，不需要第 5 节已有的真分拆数。式 (5) 的例外集可能包括所有假设反例。

## 4. 逐点正性还缺多少

**对某个 $M$ 的严格误差预算。** 设 $F(1),V,N_{<},T_\times$ 的估计分别为 $\widehat S,\widehat V,\widehat N,\widehat T$。只需控制 $S,N_{<},T_\times$ 被高估和 $V$ 被低估的幅度，分别记为 $e_S,e_N,e_T,e_V\ge0$。则

$$
G(M)\ge\max\big(0,\lceil\widehat S-\widehat V+\widehat N+\widehat T-e_S-e_V-e_N-e_T\rceil\big). \tag{9}
$$

若只有各 $F(d)$ 的绝对误差界 $\eta_d$，则前三项的充分预算为 $\eta_1+\sum_{\ell}\eta_\ell+\sum_{ab<Y}\eta_{ab}$，范围同筛权篇。对 $T_\times$ 可用 $e_{13}+e_{23}$，若已给合并项的误差就只减一次。式 (4) 的下包络改用 $\sum v_d^-\eta_d$。若有整项有符号误差界，可以直接替代逐项绝对值。若各项的绝对误差均不超过该项真值乘以同一 $\varepsilon_M=o(1)$（零项须精确），则总费用为 $o(U_M)$，因为每行的单素数、双因子和跨组对数都有固定上界。只知道每个模数的绝对误差都是 $o(U_M)$ 则不够。

**把剩余问题拆成两个量。** 对完整 $R$，写

$$
D_0=\mathcal L_0-(1-I)V_M,\qquad
 D_\times=\sum_{\substack{K<c\le D\\c\in\mathbb P}}
 \sum_{M/(2c)\le n<M/c}
 b(n)\left(\mathbf1_{\mathbb P}(M-cn)-\frac{\rho(M)}L\right).
$$

这里 $(1-I)V_M$ 是用 $\rho(M)/L$ 乘一般域 $\mathcal Q$ 中的 $\mathcal L_0$ 所得的首项。理由是一般域的素数数目为 $M/(2L)+O(M/L^2)$，再用式 (6) 和筛权篇式 (5)。对每个 $M$，仅由式 (6) 和代数就有

$$
\mathcal L_\times=V_M+D_0+D_\times+O(U_M/L). \tag{10}
$$

故若对每个充分大偶数分别有 $D_0\ge-\alpha V_M$，$D_\times\ge-\beta V_M$，固定 $\alpha+\beta<1$，就有 $G(M)\gg U_M$。**这是一条充分条件。** 它没有把两个偏差当作独立随机量。对合并偏差要求一致的正比例余量，与正比例分拆下界等强。

**一个较窄的待证猜想。** 单取 $T_\times\ge V_M/4$ 对所有充分大的偶数成立。式 (5) 在好目标上有这个余量，但没有覆盖全部偶数。这个猜想只要求 $q$ 为三因子合数与反射素数的相关下界。若再有独立估计 $\mathcal L_0\ge-V_M/5$，两者合用将给 $G\ge V_M/20$。后一个条件也没有证明。反过来，如果存在反例，则它必满足 $T_\times<V_M/4$ 或 $\mathcal L_0\le -V_M/4$，并且由单侧性有 $\mathcal L_0\le-T_\times$。

改进的意义在于隔离了一个有具体因子范围、可单独研究的双线性和。式 (5) 只保证在典型目标上补回了主尺度的一部分。既没有调用逐点 Hardy–Littlewood 公式，也没有由 RH 推出反射相关性。
