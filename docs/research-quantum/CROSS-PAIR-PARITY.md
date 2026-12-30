# 固定反射中心的同余检验能否排除奇偶替代

整理　**Le Cao**　·　[首页](../../README.md) · [总索引](../README.md) · [素数分拆、量子方法与筛法](../contents/research-quantum.md)

2026-12-16 · 第三轮 · [索引](CROSS-PAIRS.md) · [式 (5) 的逐行分解](CROSS-PAIR-SUPPLY.md) · [参考波的混合项](../research-diffraction/ARITHMETIC-BISPECTRUM.md)

**适用范围。** 本文给出一个逐目标的替代模型，保留 $q$ 的实际整数、素因子表和反射位置，只把下半段 $p=M-q$ 的素性换成 0–1 标签。它同时通过一批精细的同余检验而不提供任何奇数个素因子的补数。这限定了只用这些检验的证明路线。替代标签允许落在合数上，不声称是 $R$ 的子集、真实素数表或哥德巴赫反例。构造按 $M$ 改变。以下是纸面推导。

**同期对照。** [相位方向](PHASE-PARITY.md)也在 $[.60M,.70M)$ 得到以 Liouville 函数作奇偶选择的单位权模型，预筛到更大的 $\exp(L^{1/10})$，并估计相位负项。本篇取整个下半段，将指定反射类的检验延伸到任意固定小于 1 的指数，另给同位置分离式 (4)。

## 1. 要通过哪些检验

令 $M$ 为充分大偶数，$L=\log M,\ y=\exp((\log L)^2),\ z=M^{6/25}$。对 $1\le p\le M/2$ 取实数权 $f(p)$，$p$ 在本篇作整数下标时不预设素性。设

$$
D_f(d,a;I)=\sum_{\substack{p\in I\\p\equiv a\bmod d}} f(p)
 -\frac{\mathbf1_{(a,d)=1}}{\varphi(d)}|I|,\qquad I\subset[1,M/2].
$$

长度取实长度，开闭任意。固定 $A>0,\ 0<\delta<1/2$。存在同一张 0–1 表 $\mathcal P^\flat_M$，写 $f(p)=\mathbf1_{\mathcal P^\flat_M}(p)\log p$，它满足

$$
\boxed{\begin{aligned}
 &\sum_{d\le M^{1/2-\delta}}\max_{(a,d)=1}\sup_I |D_f(d,a;I)|
       \ll_{A,\delta} ML^{-A},\\
 &\sum_{d\le M^{1-\delta}}\sup_I |D_f(d,M;I)|
       \ll_{A,\delta} ML^{-A}.
 \end{aligned}} \tag{1}
$$

* 每个选中位置 $p>M/y$ 都与 $\prod_{\ell\le y}\ell$ 互素（乘积取素数）。$p\le M/y$ 和 $p=M/2$ 整段或单点留空。
* 对每个选中位置，补数 $q=M-p$ 的 **真实** $\Omega(q)$ 为偶数。因而 $\mathcal R^\flat=\{q=M-p:p\in\mathcal P^\flat_M,\ P^-(q)\ge z\}$ 只含二、四因子行。用真实因子算的 $G$、原加权三因子供给、窄盒三因子数 $N_\square$、$T_\times$ 都为零。第四轮补注，窄盒全命中 $H_\square$ 仍可包含四因子，见[局部禁类篇第 3 节](CROSS-PAIR-LOCALIZATION.md)。
* (1) 第一行只要求互素类。第二行包含非互素的指定类，且覆盖全部临界分母和任意固定小于 1 的指数。它是模型性质，未假设真实素数具有第二行的全范围分布。两式都在展开预筛前，不能把它们理解成所有筛后 $F$ 相同。

### 证明所需的 Liouville 平均引理

令 $\lambda(n)=(-1)^{\Omega(n)}$。对固定 $0<\beta<1/2$、$H>0$、整数 $k\ge0$ 有

$$
\sum_{m\le X^\beta}\tau(m)^k
 \max_{b\bmod m}\sup_{J\subset[1,X]}
 \left|\sum_{\substack{n\in J\\ n\equiv b\bmod m}}\lambda(n)\right|
 \ll_{\beta,H,k} X(\log X)^{-H}. \tag{2}
$$

下面列清所用外部输入，尤其注意平均中心及非互素类。

1. [Granville–Shao，已发表定理 1.1(b)](https://doi.org/10.1017/fms.2018.14)（[原文第 3 页](https://www.cambridge.org/core/services/aop-cambridge-core/content/view/FDFD27B36BF017F5F7B246E274D44622/S2050509418000142a.pdf/when_does_the_bombierivinogradov_theorem_hold_for_a_given_multiplicative_function.pdf#page=3)）适用于 $\lambda$。它完全乘法，卷积逆为 $\mu^2$，两者的对数导数系数绝对值都不超过 $\Lambda$。限制到素数上是负素数指标，满足经典 BV。由[达文波特的 Möbius 指数和界](https://link.springer.com/article/10.1007/s00222-022-01153-6)和 $\lambda(n)=\sum_{r^2\mid n}\mu(n/r^2)$，对 $\lambda$ 也有一致的任意对数节省。确实 $r\le X^{1/4}$ 部分内和长度至少 $\sqrt X$，其余总和 $O(X^{3/4})$。加法特征正交给任意单类的绝对节省，故也给减去互素类平均的 Siegel–Walfisz 条件。由该定理得互素类减平均的 BV。
2. 该平均的分子是 $\sum_{(n,m)=1,n\le X}\lambda(n)$。用容斥和完全乘法把它写为 $\sum_{r\mid m}\mu(r)\lambda(r)\sum_{v\le X/r}\lambda(v)$。$m\le X^\beta$ 时每个内和有任意对数节省，$\sum_m\varphi(m)^{-1}\sum_{r\mid m}r^{-1}$ 至 $X$ 至多固定对数幂。因此去平均仍成立。
3. 最大端点由网格得到。步长 $X/\log^P X$，取 $P>H+4$，各非零网点仍有固定指数余量，在该处取更高的 BV 精度。残段逐模数用 $O(X/(m\log^P X)+1)$，求和足够。两前缀相减给任意区间。
4. 对任意类取 $g=(b,m)$，用 $\lambda(gv)=\lambda(g)\lambda(v)$ 变成 $m/g$ 的互素类。把最大值放宽为对 $g$ 求和，$X^\beta/g\le (X/g)^\beta$，$\log(X/g)\asymp_\beta\log X$，只再损失一份调和和。最后用 Cauchy–Schwarz，将带权和平方上界为无权和乘 $O(X\sum_{m\le X^\beta}\tau(m)^{2k}/m)$。欧拉积给后一个和至多固定对数幂，提高无权精度即得 (2)。

## 2. 同一张整数表的构造

令 $P_y=\prod_{\ell\le y}\ell$，$W_y=P_y/\varphi(P_y)\ll\log y$。对 $M/y<p<M/2$ 独立选取位置，概率为

$$
\frac{W_y}{\log p}\mathbf1_{(p,P_y)=1}(1+\lambda(M-p)).
 \tag{3}
$$

其余不选。$2W_y/\log(M/y)=o(1)$，所以确为概率。排除奇数个因子是逐行的，并未把 $\Omega$ 当作独立随机量。以下先证期望满足 (1)。

**截断。** 若 $(a,d)$ 有 $\le y$ 的公素因子，该类期望和主项同为零。其余所用类满足 $(a,d,P_y)=1$。对 $p\equiv a\bmod d$ 展开互素门，只取 $r\mid P_y,(r,d)=1$ 及 $\omega(r)\le k_0=\lceil\log L\rceil$。Bonferroni 余项由恰含 $k_0+1$ 个素因子的约数和控制，即使另乘 $\lambda$ 也用同一绝对界。所有相关 $r\le y^{k_0+1}=M^{o(1)}$，而

$$
\sum_{\substack{r\mid P_y\\\omega(r)=k_0+1}}\frac1r
 \le\frac{(\sum_{\ell\le y}1/\ell)^{k_0+1}}{(k_0+1)!}
 \ll_A L^{-A}
$$

对任意固定 $A$ 成立，$\ell$ 取素数。用 CRT 在交集内计数，余项每模数至多 $O_A((M/d)L^{-A}+M^{o(1)})$，可吸收 $W_y$。不含 $\lambda$ 的主项为

$$
\frac{|I\cap(M/y,M/2)|}{d}
 \prod_{\ell\le y,\ \ell\mid d}(1-1/\ell)^{-1}.
$$

对互素类改成 $|I|/\varphi(d)$ 的相对因子误差 $O(L/y)$，另付截掉的长度及端点。指定类 $(M,d)>1$ 若仍未去掉，必有 $\ell\mid M,\ell>y,\ell\mid d$。用 $\sum_{\ell\mid M,\ell>y}1/\ell\ll L/y$ 和逐模数平凡计数，总成本 $\ll ML^3/y+M^{1-\delta+o(1)}$。这里不把这批类的期望当作真零。

**任意互素类。** 含 $\lambda$ 的每个 $(d,r)$ 项在 $q=M-p$ 上是模数 $m=dr$ 的一个类，允许非互素，可用 (2)。$d\le M^{1/2-\delta}$ 时 $dr\le M^{1/2-\delta/2}$，同一 $m$ 至多有 $\tau(m)$ 种拆法。即使各 $d$ 单独选区间和剩余类，整个和仍可取任意对数节省。

**指定类的增益。** 此时 $q=dn$，且 $n\equiv M\overline d\bmod r$。这次模数仅为 $r$。由完全乘法提走 $\lambda(d)$，对每个 $d$ 直接在 $X=M/d\ge M^\delta$ 上用 (2)，$r\le X^{1/4}$ 对充分大 $M$ 成立。上界为 $O_{A,\delta}((M/d)L^{-A})$，求和再多留两份对数幂即可。它解释了 (1) 的两个不同指数。

**整数化。** 单点随机量在 $[0,L]$。对每个 $d,a,I$ 由独立有界变量的指数矩界，偏离期望超过 $10L\sqrt{(M/d+1)L}$ 的概率至多 $2e^{-100L}$。例如将每项除以 $L$，中心化后的指数矩至多 $\exp(t^2/8)$，相乘优化 $t$ 即得更强的界。模数、类和整数端点的选择只有 $O(M^4)$ 个，故有同一张表对全部选择合格。到 $M^{1-\delta}$ 的误差和 $\ll L^{3/2} M^{1-\delta/2}$，足够。表的选法不依赖 $A,\delta$，精度对应的充分大起点可以依赖它们。

## 3. 用这张表实际检验式 (5)

**先有普遍的供给。** 记 $S=|R|$。由[经典 BV 最大端点式](https://personal.science.psu.edu/rcv4/Bombieri.pdf#page=3)和[线性筛引理 2.5](https://arxiv.org/pdf/2405.19063#page=5)，真实集合对每个充分大目标有

$$
S\ge (4\log(13/12)-o(1)) V_M.
$$

用 (1) 第二行，替代模型甚至满足

$$
|\mathcal R^\flat|\ge ((25/12)\log3-o(1))V_M .
$$

确实，以反射端 $\log p$ 为权，未筛总主量 $M/2$，筛 $q$ 的小素因子，$\ell\nmid M$ 时局部密度 $1/(\ell-1)$，$\ell\mid M$ 取零。后者的例外用 (1) 非互素类总界或真实 $p\mid M$ 单独支付。短段逆乘积由 Mertens 乘积及 $\sum_{\ell\ge t}\ell^{-2}\ll1/t$ 给出一致的一维上界，删掉整除 $M$ 的素数只会减小它。全乘积为 $(1+o(1))e^{-\gamma_E}\rho/\log z$。取水平 $M^\nu$，真实端先固定 $\nu<1/2$ 让其趋近 $1/2$，模型取 $\nu=24/25$。$2<s=\nu/(6/25)\le4$ 时用 $f(s)=2e^{\gamma_E}\log(s-1)/s$，再除以最大权 $L$ 得系数 $2\log(s-1)/\nu$。模型结论无需真素数对下界。

**保住 Type I 之后。** (1) 对 $\log p$ 分部求和可还原无权计数，$p\ge2$ 时 $1/\log p$ 有界且总变差有界。因而[双线性篇式 (2)](CROSS-PAIR-BILINEAR.md)在把反射端换成 (3) 的表后仍成立。逐项理由如下。

* 展开的是 $q/k$ 侧真实素性，素数幂错误只用另一端权 $\le1$。Type I 项合并到实际模数 $m=kd$ 或 $kde$ 后，合计有界变差范数为 $O(L)$，$m\le M^{.496}$ 时由 (1) 第二行足够，也涵盖非互素类。外层素数 $k\mid M$ 贡献可直接剔除，因 $k>C$ 时每个至多 $M/k$ 个位置，带约数权仍为幂次小量。$k=1$ 无此例外。
* $K_c$ 仍按真实的余因子素性定义，故 $F(c)=K_c$ 对 $C<c\le Z$ 成立。$G^\flat=0$，原式 (5) 左减右 $\Xi^\flat=\mathcal L_{\rm base}^\flat+O_B(M/L^B)\le O_B(M/L^B)$，最后一步只用逐行筛权。此处 $T_\times^\flat=0$。另一方面 $\mathcal D_1^\flat=\mathcal V_1+O_B(M/L^B)$。两种参数传递、指定小模数混合项的消去都不排除这一端值。
* 对反射波 $R_q(t)=\mu(q)c_q(t)/\varphi(q)$，在下半段对 $f(p)R_q(M-p)$ 作混合检验。用[衍射篇式 (1) 的约数展开](../research-diffraction/ARITHMETIC-BISPECTRUM.md)，任意有界分母系数合并后每个 $d$ 至多 $O(L^2)$，故 (1) 第二行同样给出 $|I|\sum_{q\le Q}\lambda_q\mu^2(q)c_q(M)/\varphi(q)^2+O_A(M/L^A)$，$Q\le M^{1-\delta}$。这句话只论一个真实整数列位置上的反射混合项，不包括任意方向的同位置能量。

**同一张上下半段表。** 若还要求一张表自身无配对且小素数标签不变，可把 $p\le M/y$ 恢复成真素数，将 $(M/2,M-M/y)$ 也取真素数，上端 $[M-M/y,M)$ 及中点留空。小位置的反射被上端空段拦住，大于 $M/y$ 的入选下半段位置只能反射到实际合数。于是整表无和值 $M$。下半段改动对每模数至多 $(M/(yd)+1)L$，两条误差和仍满足 (1)。原加权区和新增盒的各素因子都小于 $M/y$，故各自的素性标记也是真的。新增盒仍为空，全段仅可能由 $p\le M/y$ 新增 $O(M/y)$ 个三因子行。上半段的普通互素类检验到 $M^{1/2-\delta}$ 用经典 BV，不能把下半段指定类的超平方根性质自动延伸到上半段。

## 4. 真反射素性确实排除了什么

对真实允许集合 $R$，$p=M-q$ 落在 $[1,M/2]$。若 $(M,q)>1$，则 $p\mid M$，这样的行至多 $\omega(M)$ 条。更强地，对每个真 $p$，每个 $2\le e\le\sqrt p$ 都不能整除 $p$。这一族同位置的非互素类约束与 (1) 的指定类不同。两者的差可定量看出。

在 $[M/4,M/2)$，模型由 (1) 的 $d=1$ 项有 $\gg M/L$ 个选中位置。它们可以同时满足其中真素数只有 $o(M/L)$ 个。由 (3) 单点概率 $\ll(\log L)^2/L$，真素数位置的期望命中数 $\ll M(\log L)^2/L^2$，用 Markov 与第 2 节的高概率事件取交即可。于是 $\gg M/L$ 个互异位置各有一个 $y<e\le\sqrt p$ 的素因子。真实端点在这些位置的总违规数为零。

**一个固定分母带就能分开。** 取固定 $0<\alpha<\beta<1/2$，$I_0=[M/4,M/2)$，令 $r$ 只取 $M^\alpha<r\le M^\beta$ 的素数。第 2 节的普通类证明对这一批 $p\equiv0\bmod r$ 仍可用，因 $r>y$，小素数门与 $r$ 互素，CRT 主密度变成 $1/r$，式 (2) 已允许非互素类。整数化事件也包括这些类。因此

$$
\sum_r\left|\sum_{p\in I_0,\,r\mid p} f(p)-|I_0|/r\right|
 \ll_{A,\alpha,\beta}M/L^A .
$$

真素数在这些类上全为零。以同位置波 $R_r(p)=(1-r\mathbf1_{r\mid p})/(r-1)$ 表示，取 $f_{\mathbb P}(p)=\mathbf1_{\mathbb P}(p)\log p$，得到

$$
\boxed{\quad
 \sum_r \sum_{p\in I_0} f(p)R_r(p)\ll_{A,\alpha,\beta} M/L^A,\qquad
 \sum_r \sum_{p\in I_0} f_{\mathbb P}(p)R_r(p)
 =(\log(\beta/\alpha)+o(1))|I_0| .\quad} \tag{4}
$$

第一式中两项主量逐 $r$ 抵消，$d=1$ 的误差乘 $\sum_r1/(r-1)=O_{\alpha,\beta}(1)$。第二式用素数定理和素数倒数和。即使取 $\alpha=.12,\ \beta=.24$，仍有 $(\log 2+o(1))M/4$ 的差。相比之下，换到反射波 $R_r(M-p)$ 后，第 3 节的混合主量一致。这说明同位置禁令是独立输入。如何让它在 $q=abc$ 的支撑上保留同阶约束仍待证明。

**局部化的限制。** 对任意只由 $q$ 决定的权 $b(q)$，在 $I_0$ 上逐项有

$$
\sum_r\sum_{p\in I_0}b(M-p)f_{\mathbb P}(p)R_r(p)
 =\left(\sum_r\frac1{r-1}\right)
   \sum_{p\in I_0}b(M-p)f_{\mathbb P}(p).
$$

因为真素数 $p>r$。取 $b$ 为新盒的无反射指示，右边已经是待证的对数加权供给。式 (4) 的全段分离不能在没有新估计时局部化成所需的下界。即使在全段，同位置禁令也只排除本文这张表，尚未排除一切其他模型。

对[模数篇](CROSS-PAIR-MODULUS.md)的交换则要用另一个区别。两侧本来都逐行具有真实素数端点，不能用单行的整除禁令排除。完整性要求所有合法合数行一律出现，例如[供给篇式 (7)](CROSS-PAIR-SUPPLY.md)的度数等号。任何删去一条 $q\in R$ 的子集都不能再保持完整 $F_R(1)$。反射 $q\mapsto M-q$ 改变半区，并不把粗糙合数行变回 $R$ 中的行。把已知全集作为先验确实消除了子集歧义，但若 $G=0$，所有这些饱和等号仍是定义的推论。要从完整性推出正性还须给某个饱和值以独立的数值界。

## 5. 再加上临界分母带的绝对一阶矩

本节复用衍射方向[临界带篇](../research-diffraction/CRITICAL-BAND.md)的傅里叶引理及[反射 Gram 篇](../research-diffraction/REFLECTED-GRAM.md)的两参考波估计。记 $l=\log L$，$\delta_0=3/2-\sqrt2$，$B_{u,v;Y}=\sum_{uY<j\le vY}R_j$，$1\le u<v\le2$，$G_Q=\sum_{j\le Q} R_j$。取第 3 节最后一段无配对的整张对数权表 $f^\#$。可以选同一次整数化，使对每个固定 $0<\epsilon<1/2$，一致于 $M^\epsilon\le Y\le M^{1-\epsilon}$ 和所有区间端点有

$$
\boxed{\displaystyle
 \sum_{p=1}^{M-1} f^\#(p)\,|B_{u,v;Y}(M-p)|
 \ll_\epsilon M L^{-\delta_0} l^{12}.} \tag{5}
$$

与指定类混合检验相比，这里先对每个补数取绝对值，不能直接由 (1) 得到。内层分母区间仍为全体补数共用。

**全整数版。** 先把临界带篇的外层素数改为全部整数，去掉对数权。对 $M^\eta\le T\le M^{1-\eta}$，固定 $0<\eta<1/2$，有

$$
\sum_{n<M}\left|\sum_{d\mid n,\ d\le T}\mu(d)\right|
 \ll_\eta M Z^{-\delta_0},\qquad Z=L/l^2 .
$$

这里 $n$ 取正整数。为明确改动，写 $n=tb$，$t$ 取尽 $n$ 中所有 $\le e^Z$ 的素因子幂，$b$ 及下文的 $v',m$ 无 $\le e^Z$ 的素因子。$t>M^{\eta/4}$ 的部分用临界带篇第 2.2 节的 Rankin 估计，损失 $O_A(M/L^A)$。其余按 $b=v'm$ 展开，保留 $U_t(s)=\sum_{h\mid t,\log h\le s}\mu(h)$ 的符号相消。固定 $t,v'$ 时仅需限制 $m\le M/(tv')$ 粗糙，一维上界筛给 $\ll M/(tv'Z)$ 个，因为 $tv'\le M^{1-3\eta/4}$。$t=1$ 贡献 $\ll M(1+L/Z)/Z$。对 $t>1$ 逐个阶梯区间用该篇第 2.2 节的粗糙倒数和估计，贡献至多

$$
\ll \frac{M}{Z^2}
   \sum_{t>1,\ P^+(t)\le e^Z}\frac1t\int |U_t(s)|\,ds
      + M^{1-3\eta/4+o(1)}.
$$

这里 $P^+$ 是最大素因子。该篇式 (3) 控制最后的积分和为 $O(Z^{1/2+\sqrt2})$，得所述界。再按该篇式 (5)–(7) 把分母波写为截断 Möbius 和，取 $k\le\exp(l^3)$，调和窗在 $L^{10}$ 后换成常数。系数质量 $O(l^3)$、总变差 $O(l)$，所有截点可取 $\eta=\epsilon/2$，尾误差只需 $\sum_{n<M}\tau(n)\ll ML$。所以

$$
\sum_{n<M}|B_{u,v;Y}(n)|\ll_\epsilon M Z^{-\delta_0}l^4 .
$$

**同一张表。** 由 (3) 有 $\mathbb E f(p)\ll l^2$。故随机部分的期望绝对矩 $\ll_\epsilon M Z^{-\delta_0}l^6$。由[逐约数展开](../research-diffraction/ARITHMETIC-BISPECTRUM.md)，每个整数上的波绝对值 $\ll L^2\tau(n)=M^{o(1)}$。独立有界变量的指数矩界给偏离期望超过 $M^{3/4}$ 的概率至多 $2\exp(-M^{1/2-o(1)})$。只需对 $O(M^2)$ 个整数分母区间取并集，可同时保留第 2、4 节的事件。确定性恢复的两端素数部分由临界带篇式 (1) 控制，取子集只减小绝对和。这就给出 (5)，也适用于有界变差的共同分母窗。原来的下半段随机表单独也满足 (5)。

**剩余反射项可以达到整份负主量。** 写 $\langle a,b\rangle_M=\sum_{1\le p<M}a(p)b(M-p)$，$E_Q^\#=f^\#-G_Q$，$\rho=\mathfrak S(M)$。固定 $0\le\beta<\delta_0$、$0<c<\delta_0-\beta$，取 $Q_0=\lfloor\sqrt M/L^{B_0}\rfloor$，$B_0$ 足够大。对 $Q_0\le Q\le\sqrt M\exp(L^\beta)$，

$$
\boxed{\begin{aligned}
 \langle f^\#,G_Q\rangle_M&=\rho M+O_c(M/L^c),\\
 \langle E_Q^\#,E_Q^\#\rangle_M&=-\rho M+O_c(M/L^c).
 \end{aligned}} \tag{6}
$$

在 $Q_0$ 处，下半段用 (1) 指定类，恢复小素数的成本见第 3 节。上半段用最大端点 BV，删去长度 $M/y$ 的末段，每模数只多付 $O((M/(yd)+1)L)$。合并按[首轮混合项式 (1)、(3)](../research-diffraction/ARITHMETIC-BISPECTRUM.md)得主量。新增的 $O_{B_0}(l+L^\beta)$ 个倍长区间用 (5)。再用反射 Gram 篇式 (1) 及奇异级数尾界，$\langle G_Q,G_Q\rangle_M=\rho M+O_c(M/L^c)$。第 3 节给出 $\langle f^\#,f^\#\rangle_M=0$，展开即证。

因此保留整张表的一致性、临界带的绝对一阶矩和参考波反射主项，仍未迫使残差大于 $-(1-\varepsilon)\rho M$。这个例子只约束明列的输入。下半段仍有合数被选中，违反第 4 节的同位置禁令。
