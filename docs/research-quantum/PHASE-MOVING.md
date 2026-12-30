# 移动平方根阈值与两种局部干扰

整理　**Le Cao**　·　[首页](../../README.md) · [总索引](../README.md) · [素数分拆、量子方法与筛法](../contents/research-quantum.md)

2026-12-16 · 第二轮 · [索引](README.md) · [边界与共同误差](PHASE-INTERFERENCE.md) · [恢复下界](PHASE-RECOVERY.md) · [解析常数](PHASE-SIEVE.md)

**等级 B，纸面证明。** 第 1、2 节用整数分解。第 3 节的上界对每个充分大的偶数成立。第 4 节的渐近式才需要剔除例外偶数。本篇的 $K$ 是区间数，立方根记为 $C$。$\mathcal L_0$ 始终指[跨立方根篇式 (1)](../assets/CROSS-CUBE-SIEVE.md)含 $T_\times$ 的下界。

## 1. 两个投影，含所有等号

令 $M$ 为充分大的偶数，

$$
z=M^{6/25},\quad L=\log M,\quad W=M/\varphi(M),\quad U=WM/L^2,
 \quad D=\sqrt M,\quad Y=D/2,\quad C=M^{1/3}.
$$

记 $\mathcal Q=\{M/2\le q<M:P^-(q)\ge z\}$，$R=\{q\in\mathcal Q:M-q\in\mathbb P\}$。用 $\mathcal A$ 表示任意被选子集，$P=P(\mathcal A)$ 是其中素数数目，$P(R)=G(M)$。设 $j=1,\ldots,K$，

$$
h=M/(2K),\quad A_j=M/2+(j-1)h,\quad B_j=A_j+h,\quad I_j=[A_j,B_j).
$$

底数均取素数，$\Omega$ 计重数。对一个切点 $T$，先约定大因子集合为 $(T,\infty)$ 或 $[T,\infty)$，写

$$
m=\Omega(q)+\sum_{\ell\ {\rm 大}}\nu_\ell(q),\qquad
 f_u(q)=u^{m},\qquad Z_u=\sum_{q\in\mathcal A\cap I_j}u^{m-3}.
$$

固定切点、端点约定和 $|u|=1$ 后，$f_u$ 在所有正整数上完全乘法。对不同区间使用不同函数，拼接后的行函数通常不再完全乘法。

**定理 1。** 取下端大因子 $\ell\ge\sqrt{A_j}$、上端大因子 $\ell>\sqrt{B_j}$。令 $\omega=e^{2\pi i/3}$，$P_j^\pm(q)=(1+2\Re(\omega^{m_j^\pm(q)+1}))/3$。在 $\mathcal Q\cap I_j$ 逐行有

$$
\boxed{
 P_j^-(q)=\mathbf1_{\mathbb P}(q),\qquad
 P_j^+(q)-P_j^-(q)=
 \mathbf1_{\{q=ab,\ a\le b\le\sqrt{B_j},\ a,b\in\mathbb P\}} .}
 \tag{1}
$$

证明。$q<z^5$。对整个 $Y\le T\le2D$，素数行的指数均为 2。三因子行不可能有两个大因子，因为 $Y^2 z>M$。四因子行的每个底数 $<M/z^3=M^{0.28}<Y$。所以三因子指数为 3 或 4，四因子指数为 4。半素数按有零、一、两个大因子分别取 2、3、4。投影只选指数 2。下端时若两个因子均小则 $q<A_j$，矛盾。上端时不可能两个都大，均小恰为 (1) 所列。证毕。

若 $q=a^2=A_j$，下端两次计大给 4，上端给 2。若误把下端大改为严格大于，就会误收该平方。若 $b^2=B_j$ 且 $a<b$，该行仍可在本区间，上端等号必须算小。$q=B_j$ 归下一段或超出全集。纯立方、纯四次幂和不同底数的高次幂均已被重数论证覆盖。

令 $E_j$ 为 (1) 右侧的总数，$E(K)=\sum E_j$，$Q_2$ 为所选平方半素数的总数。则 $E(1)-Q_2$ 恰为两个不同素因子均不超过 $D$ 的半素数总数。分区加细时 $E$ 不增，前提是新分割细化旧分割。任意 $K$ 与 $K+1$ 不必嵌套。每次细分始终保留所有平方。

## 2. 同一对复数还给出第二个量

记 $D_j^\pm$ 为 $m_j^\pm=4$ 的行数，$J_j^{(4)}=D_j^--D_j^+$。这是非负数，精确等于以下两类之和。

* $q=ab$，$a\le b$ 且 $a\ge\sqrt{A_j}$，允许 $a=b$。
* $q=abc$，按重数排序 $a\le b\le c$，$\sqrt{A_j}\le c\le\sqrt{B_j}$。

四因子在两个读数中相消。记 $\Delta Z=Z_u^+-Z_u^-$，则

$$
\Delta Z=(\bar u-1)E_j+(1-u)J_j^{(4)}. \tag{2}
$$

这由三种取值 $\bar u,1,u$ 逐行相减得到。平方同时属于两个集合，故贡献 $\bar u-u$。取 $u=i$，

$$
E_j=-\tfrac12(\Re\Delta Z+\Im\Delta Z),\qquad
 J_j^{(4)}=\tfrac12(\Re\Delta Z-\Im\Delta Z).
$$

所以一次复差可分别看见两类干扰。素数在所有这些差中贡献零。只测差值不能从无到有获得素数总数。

## 3. 所有大偶数的一致上界

**定理 2。** 对每个固定 $0<\epsilon<1/2$、所有充分大偶数、所有整数 $1\le K\le M^{1/2-\epsilon}$ 和全部 $\mathcal A\subseteq R$，一致有

$$
E_j+J_j^{(4)}\ll_\epsilon\frac{U}{K^2 L},\qquad
 \boxed{\quad E(K)+\sum_j J_j^{(4)}\ll_\epsilon\frac{U}{K L}.\quad} \tag{3}
$$

对 $\mathcal A\subseteq\mathcal Q$，把 $U$ 换成 $M/L$ 即可。对仅要求 $K\le L^A$ 的情形，上界常数可绝对，起点依赖固定的 $A$。

**两个短段上界。** 长度 $\ll H$ 的实区间，$H\ge M^\epsilon$。筛限 $J=\lfloor M^{\min(\epsilon,0.2)/12}\rfloor$。候选整数 $r$ 若无小于 $z$ 的素因子，其数目 $\ll_\epsilon H/L$。另要求 $M-dr$ 为素数，且 $d$ 的所有素因子 $\ge z$，则数目 $\ll_\epsilon WH/L^2$。确实对素数 $s\le J$ 禁 $0$ 和 $Md^{-1}$，重合恰在 $s\mid M$。用[第一轮有限筛证明](PHASES.md)中的一份或两份调和和，主项分别为上述两界，另加 $O(J^6+J)$，末项单列 $M-dr\le J$。可将 $\epsilon$ 换成稍小常数以容许 $H\gg M^\epsilon$。这只用短区间的**上界筛**，不要求短区间素数渐近式。

**应用。** 半素数两类的任一位置以及所列三因子的最大因子均落在

$$
[A_j/\sqrt{B_j},\ B_j/\sqrt{A_j}]\subset[Y,2D].
$$

长度 $\ll D/K$。先在此段筛一个素数 $d$，选择数 $\ll_\epsilon D/(KL)$。对每个 $d$，余因子 $r=q/d$ 落在 $[A_j/d,B_j/d)$，长度 $\asymp D/K$。按第二个短段上界，允许 $r$ 是任意筛后数，至多 $\ll_\epsilon WD/(KL^2)$。相乘求和即得 (3)。无需查每个余因子的素性，也不用枚举联合大模数。这里的放宽只给上界。

**细分到极限时的障碍。** 若 $K\gg D$ 且 $h<\sqrt{M/2}$，异底半素数满足 $b^2-ab\ge b\ge\sqrt{M/2}>h$，所以 $E(K)=Q_2$。不能把含平方的 (3) 无限制外推到任意 $K$。取任意大奇素数 $a$，令 $M=a^2+3$，则 $a^2\in R$ 且对每个 $K$ 都被上端误收。此为逐点反例。

## 4. 完整候选的主项与 $1/K$ 的尖锐性

用

$$
\rho=2\prod_{\ell>2}\left(1-\frac1{(\ell-1)^2}\right)
 \prod_{\ell\mid M,\ \ell>2}\frac{\ell-1}{\ell-2},\qquad
 V_M=\rho M/(2L^2)\asymp U .
$$

这里 $\ell$ 取素数。定义面积

$$
H_j=B_j-A_j-A_j\log(B_j/A_j)
     =\int_{A_j/\sqrt{B_j}}^{\sqrt{B_j}}
       (\sqrt{B_j}-A_j/x)\,dx\asymp M/K^2 .
$$

**定理 3。** 固定 $A,R_0>0$，除 $[X,2X]$ 中 $O_{A,R_0}(X/\log^{R_0} X)$ 个偶数外，同时对 $1\le K\le L^A$、全部 $j$，完整 $R$ 上有

$$
E_j=\frac{2\rho H_j}{L^3}\left(1+O_A\left(\frac{\log L}{L}\right)\right).
 \tag{4}
$$

因此 $E(K)\asymp U/(K L)$。进一步，

$$
E(K)=\frac{V_M}{K L}
 \left(\log 2+O_A\left(\frac1K+\frac{\log L}{L}\right)\right).
 \tag{5}
$$

$K$ 固定时用 (4) 的面积常数更精确。无须假定每个大偶数都有分拆。

**矩形输入的复核。** 用[反射乘积平均度数引理](../assets/REFLECTED-PRIME-DEGREES.md)第 1 至 4 节，不用该篇的素数分拆下界。这里列出同一好目标足以处理所有窄盒的理由，也供[恢复篇](PHASE-RECOVERY.md)使用。对两个尺度 $\asymp D$ 的素数区间 $I,J$，相对长度 $\ge L^{-P}$，实乘积始终在 $[M/2,M-XL^{-P}]$ 内，记 $w(n)=\mathbf1_{\mathbb P}(n)\log n$。则

$$
\sum_{a\in I\cap\mathbb P}\log a
 \left|\sum_{b\in J\cap\mathbb P}\log b\, w(M-ab)
       -\rho\sum_{b\in J\cap\mathbb P}\log b\right|
 \ll_H \rho |I|\,|J| L^{-H} .\tag{6}
$$

$P,H$ 为预定常数，$|I|$ 表实长度。常数还允许依赖 $P,R_0$。以下步骤同样适用于两尺度 $A_0,B_0\ge X^\delta$、$A_0B_0\asymp X$。

把 $a$ 侧的非负平方放宽到全部同尺度整数，按两个 $b$ 的差展开。每 $\lfloor d/2\rfloor$ 项分数部分间距 $\ge1/(2d)$，几何和界给 $\sum_a|\sum_b \log b\,e(abt)|^2\ll A_0B_0^2 L^3(B_0^{-1}+d^{-1}+A_0^{-1}+d/(A_0B_0))$。乘素数指数和后用 Bessel，平方和对 $M,a$ 合计 $\ll X A_0 B_0^2 L^{-H'}$，$F$ 够大时 $H'$ 可任取。不能删掉这一步的目标平均。
* 大弧半径 $L^F/X$。$a$ 与小分母互素，素数定理的 [Siegel–Walfisz 形式](https://tigerweb.towson.edu/akumchev/distributionofprimesnotes.pdf#page=10)分别给两个和以 $\mu(d)/\varphi(d)$ 乘连续积分。乘积条件使反演主积分等于 $|J|$。尾部 $\ll B_0 L^{-F}$ 要乘合并后的 $\mu(d)^2c_d(M)/\varphi(d)^2$，$c_d$ 为 Ramanujan 和。由 $\sum_{M\le2X}|c_d(M)|\le2X\tau(d)$（平方自由 $d$）及 $\sum d^{1/2}\tau(d)/\varphi(d)^2<\infty$，总绝对系数平均有界，超限尾部平均 $\ll L^{-F/2}$。先定 $F$ 再提高素数定理的精度。
* 对数权、除以实际段长、取更密的内外网格以及 Markov 并集界只损固定对数幂。具体先按 $P,H$ 选网格相对步长 $L^{-P'}$，$P'>P+H+10$。外扩后允许实乘积低至 $M/3$，上端余量至少减半。右端用非负性夹逼，左端绝对和放宽到外格。为网格数与例外集再选 $H',F$，得到 (6)。因而无须对依赖 $M$ 的分区另作独立性假设。

**面积换成行数。** 用有序素数 $(a,b)$，区域为 $a,b\le\sqrt{B_j}$、$A_j\le ab<B_j$，两尺度都 $\asymp D$。先去掉 $M-ab< M L^{-P_1}$，再用相对步长 $L^{-P_2}$ 的矩形网格，$P_1>2A+8,\ P_2>P_1+4$。边界邻域及末段总面积 $O(M L^{-P_1})$，其中整数点数也 $\ll M L^{-P_1}+D$。这是因为每个纵截面的端点变化 $O(D L^{-P_1})$，竖直边单列。矩形取全包含的格子，$P$ 取大于 $P_2+3$。对内格用 (6) 及素数定理，三个对数分别为 $L/2+O(1),L/2+O(1),L+O_A(\log L)$。有序数对的总数因而为 $4\rho H_j/L^3$ 乘 $1+O_A(\log L/L)$。对角线 $a=b$ 至多 $D$ 行，先除以 2 再补半份对角线即得 (4)。

最后 $H_j=h^2/(2A_j)+O(h^3/A_j^2)$，$\sum h/A_j=\log2+O(1/K)$，故 $\sum H_j=M\log2/(4K)+O(M/K^2)$。这也表明 $E_j$ 的局部阶与 $E(K)$ 的总阶相差一个 $K$。

## 5. 第二通道的面积常数与首项抵消

以下 $K\le L^A$。设 $\ell_j=\log(B_j/A_j)$，引入

$$
H'_j=B_j\ell_j-h,\qquad H'_j+H_j=h\ell_j,\qquad
 \lambda=\log(13/12).
$$

$H'_j$ 表示另一片区域的面积。记

$$
\mathcal E_j=\frac{2\rho}{L^3}H_j,\qquad
 \mathcal D_j=\frac{2\rho}{L^3}(H'_j+\lambda h\ell_j).
$$

$H_j,H'_j$ 都 $\asymp M/K^2$。对完整 $R$、定理 3 的同类好目标，同时有

$$
E_j=(1+O_A(\log L/L))\mathcal E_j,\quad
 J_j^{(4)}=(1+O_A(\log L/L))\mathcal D_j .\tag{7}
$$

对**每个**充分大偶数及所有 $\mathcal A\subseteq R$ 有

$$
E_j\le(4+O_A(\log L/L))\mathcal E_j,\quad
 J_j^{(4)}\le(4+O_A(\log L/L))\mathcal D_j .\tag{8}
$$

式 (8) 的显式因子需要[大筛篇](PHASE-SIEVE.md)第 2、3 节，只用那里独立于本节的盒子引理。若不追求常数，直接用定理 2 可把 $K$ 扩大至固定幂。

**计算。** 双大半素数的有序区面积为

$$
\int_{\sqrt{A_j}}^{B_j/\sqrt{A_j}}
       (B_j/x-\sqrt{A_j})\,dx=H'_j .
$$

同第 4 节，对角线忽略，除以二即得这一项的常数。三因子中大底数 $c\in[\sqrt{A_j},\sqrt{B_j}]$ 唯一，另两底数有序计再除二。无反射有序体积用素数密度 $dx/\log x$，换变量 $q=abc$ 后是

$$
\int_{A_j}^{B_j}dq\int_{\sqrt{A_j}}^{\sqrt{B_j}}\frac{dc}{c\log c}
      \int_z^{q/(cz)}\frac{da}{a\log a\log(q/(ca))}.
$$

内层令 $t=\log a/L$，上限是 $.26+O(1/L)$，$\log(q/c)=L/2+O(1)$。故内积分一致为

$$
\frac1L\left(\int_{.24}^{.26}\frac{dt}{t(1/2-t)}+O(1/L)\right)
 =\frac{4\lambda+O(1/L)}L .
$$

中积分是 $(1+O(1/L))\ell_j/L$。除二、乘反射密度 $\rho/L$，得到 $2\rho\lambda h\ell_j/L^3$。相同的 $\log(13/12)$ 也出现在[联合筛权的分区积分](CROSS-PAIR-MESH.md)，这里计的是阈值变化产生的三因子行。

**误差统一性。** 上述无反射积分可按相对步长 $L^{-P}$ 的乘积格替代，$P>2A+14$。单坐标格的素数计数按素数定理可达任意对数精度。始末截断可按实际切点另起格子，或将穿过端点的格子放入误差。对乘积端点误差，整数乘积数为 $O(ML^{-P})$，排列数有界。固定坐标端点 $x$ 的窄带内至多 $O(xL^{-P}+1)$ 个整数因子，余乘积至多 $O(M/x)$ 种且排列数有界，故同阶。对连续体积也可直接对 $q$ 或窄带坐标积分，多损的至多固定个对数幂。重底行 $O(M/z)$。由此连小至 $\asymp M/(K^2L^3)$ 的主项也允许上述精度。

好目标上，每个内格用 (6) 或其三坐标版本，去掉 $M-q<M L^{-2A-8}$ 的整数尾段即可，得 (7)。逐点取外格，在每格对反射端用[盒子上界式 (5)](PHASE-SIEVE.md)，倍数为 $4+O_A(\log L/L)$。把每格的对数精度选到超过格数的指数再加 $2A+10$，即得 (8)。两处都不需双素数分拆的正下界。

**一个能抵消首项的线性组合。** $u=i$ 时 $-\Im\Delta Z=E_j+J_j^{(4)}$。令 $\xi_j=\mathcal D_j/\mathcal E_j=H'_j/H_j+\lambda h\ell_j/H_j$，这些数有绝对正上下界。由 (7)，

$$
\sum_j |J_j^{(4)}-\xi_j E_j|
   \ll_A \frac{U\log L}{K L^2},\qquad
 -\sum_j\Im\Delta Z^{(j)}
  =\frac{2(1+\lambda)\log 2}{K L}\,V_M
       (1+O_A(\log L/L)).\tag{9}
$$

第二式用 $\sum_j\ell_j=\log2$，无需让 $K$ 趋于无穷。因此在好目标的完整 $R$ 上只测虚部，也能用 $-\Im\Delta Z^{(j)}/(1+\xi_j)$ 估计 $E_j$，合计误差比 $U/(KL)$ 多省约一个对数。相位差自身已经消掉素数，这一抵消不能证明分拆存在。任意子集可以只保留三因子通道，故不得把 (9) 用于任意被选子集。对每个指定偶数，本轮仅有 (8) 和较粗的 (3)。
