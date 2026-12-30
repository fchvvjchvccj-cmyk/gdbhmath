# 从反射粗糙数到素数，直接扣款的极限和反向切换

整理　**Le Cao**　·　[首页](../../README.md) · [总索引](../README.md) · [素数分拆、量子方法与筛法](../contents/research-quantum.md)

2026-12-16 · 第四轮 · [总索引](CROSS-PAIRS.md) · [上一轮供给篇第 6 节](CROSS-PAIR-SUPPLY.md) · [合并后的高模数项](CROSS-PAIR-FORBIDDEN.md) · [平均与整数交换](CROSS-PAIR-LOCALIZATION.md)

以下均为纸面推导。$M$ 是充分大偶数，$L=\log M$，$D=\sqrt M$，$z=M^{.24}$，$\rho=\mathfrak S(M)$，$V(I)=\rho|I|/L^2$，$V_M=V([M/2,M))$。本轮记 $n=M-q$。所有反射端限制都施于真实整数 $n$。首轮的 $C_j$ 数 $q$ 的因子，以下 $S_j$ 数 $n$ 的因子。

## 1. 统一三种输入

先不筛 $n$，对 $q$ 取下列任一非负有界权 $b$。字母 $a,b',c,e,f$ 用作因子时均为素数。

* $b_W$ 取[供给篇式 (9)](CROSS-PAIR-SUPPLY.md)的原加权区。$M/2\le q<M$ 是三个不同的 $\ge z$ 的素数之积，各在 $(M^{1/3},M^{.48}]$ 的底数再按是否超过 $M^{32/75}$ 分别给 1 或 2，逐行加总。单行至多 2，因为两底数超过立方根时较大的也小于 $M^{32/75}$。
* 设 $I=[.60M,.70M)$，$\mathcal B_0=\{d=ab':z\le a<b',\ .50D\le d\le.51D\}$。$b_E$ 数 $q\in I,\ d\in\mathcal B_0,\ q=dc$，故 $c\in[20D/17,7D/5)$，分解唯一。
* $b_H$ 数 $q\in I,\ d\in\mathcal B_0,\ d\mid q,\ P^-(q)\ge z$ 的命中。逐标记分成 $b_E$ 和 $b_4$，后者要求 $q=d ef,\ z\le e\le f$。同一行可有多个 $d$，不去掉其标记。

取 $X_b=\sum b(q)$，$T_b=\rho X_b/L$，$\lambda=\log(13/12)$，$h=\log(51/50)$，$A_\square=4\lambda h V(I)/L$。记

$$
S_j(b;\alpha)=\sum_{\substack{n=M-q\ge2,\ P^-(n)\ge M^\alpha\\
                         \mu^2(n)=1,\ \Omega(n)=j}} b(q).
$$

省略 $\alpha$ 表示 $.24$。$S_1(b_E)=N_\square$，$S_1(b_H)=H_\square$，$n$ 在这两个盒中均大于 $z$。原加权区若放回 $n<z$ 的素数，增量 $O(z)$，不影响所述精度。由[三因子积分](CROSS-PAIR-BILINEAR.md)及[新盒体积](CROSS-PAIR-SUPPLY.md)，

$$
T_W=(J+o(1))V_M,\quad J\ge .2724,\qquad
 T_E=(1+o(1))A_\square,\quad T_H=(1+\lambda+o(1))A_\square. \tag{1}
$$

这里 $T_W,T_E,T_H$ 分别简记相应的 $T_b$，$X_W,X_E,X_H$ 也如此。三种权在任意子段都可用供给篇末尾的有界乘积列分布。四因子标记分成前后两对，各对内排序并处理等号。因 $d$ 切点附近相对宽 $L^{-P}$ 的误带涉及 $O(ML^{-P}+D)$ 个整数，按供给篇的除数权二次矩处理即足够。具体地，若误带有 $E$ 个整数，各模数总命中至多 $\sum_{q\ {\rm 在误带}}\tau(M-q)\ll(E M L^3)^{1/2}$，再加主项 $O(EL)$，取足够大的 $P$。$\omega_0$ 数不同素因子。

## 2. 直接扣除为什么不够

令 $t_j=1-\sum_{i<j}t_i$，

$$
c_1(\alpha)=1,\qquad
 c_j(\alpha)=\frac1{j!}\int_{\min_i t_i\ge\alpha}
                    \frac{dt_1\cdots dt_{j-1}}{t_1\cdots t_j}
 \quad(j\ge2).
$$

积分在 $t_i$ 指数空间，用前 $j-1$ 个坐标的普通测度。去掉相同底数损失 $O(M^{1-\alpha})$。对固定的 $\alpha=.24,.28,1/7$，任意固定 $B>0$，在 $[X,2X]$ 除去 $O_B(X/\log^B X)$ 个偶数后，所有三种权及每种可行 $j$ 同时满足

$$
S_j(b;\alpha)=(c_j(\alpha)+o(1))T_b .\tag{2}
$$

证明见[平均篇第 1、2 节](CROSS-PAIR-LOCALIZATION.md)，没有使用逐个目标的素数对渐近式。$c_j$ 的无反射一维版本可对照 [Matomäki、Zuniga-Alterman 引理 2.2](https://arxiv.org/pdf/2405.19063#page=3)。特别地

$$
c_2(\alpha)=\log\frac{1-\alpha}{\alpha},\quad
 c_3(\alpha)=\frac13\int_\alpha^{1-2\alpha}
       \frac{\log((1-t-\alpha)/\alpha)}{t(1-t)}\,dt.
$$

在 $\alpha=.24$，由三角形面积和乘积的极值得

$$
c_2=\log(19/6),\qquad
 .1764=\frac{27(.28)^2}{12}\le c_3\le
 \frac{(.28)^2}{12(.24)^2(.52)}<.219,\qquad
 c_4\le\frac{25}{217728}.
$$

所以 $S_2+S_3$ 的主项系数大于 $1.3264$，这里用 $\log(19/6)>1.15$。仅以 $3/20$ 作 $S_{\le3}$ 的下界，再扣一个对所有目标成立的常数上界，**即使用最有利的典型值也差超过 $1.1764$**。这只否定这种逐项拼接。$S_{\le3}$ 本身的典型系数是 $1+c_2+c_3$，三项相关性在此次拼接中丢失了。

## 3. 窄盒逐点改进和一类最优权

对每个充分大偶数，三种权都有

$$
\begin{aligned}
 \sum_{j=1}^4 S_j(b)&\ge(4\lambda-o(1))T_b,\\
 S_4(b)&\le(2\lambda+o(1))T_b,\\
 S_1(b)+\sum_{\substack{n\ {\rm squarefree},\ P^-(n)\ge z\\
                    \Omega(n)=2,3}}
           b(M-n)(1-H(n))&\ge(2\lambda-o(1))T_b,\qquad
 H(n)=\sum_{\ell\mid n} h_0(\log_M\ell),\quad
 h_0(t)=\frac{(.26-t)_+}{.04}.
 \end{aligned}\tag{3}
$$

$\ell$ 取素数。特别是 $S_{\le3}>.16T_b$，因为 $\log(13/12)>.08$，可用 $\log x=2\sum_{k\ge0}((x-1)/(x+1))^{2k+1}/(2k+1)$。这加强了上一轮 $3/20$。保留 $1-H$ 是有符号不等式的原式，二、三因子上的扣款不可重复加回。

**证明。** 用水平 $M^\nu$，$.48<\nu<.5$。[线性下筛](https://arxiv.org/pdf/2405.19063#page=5)给 $2\log(\nu/.24-1)/\nu$，局部密度为 $\mathbf1_{\ell\nmid M}/(\ell-1)$，条件见[上一轮第 6 节](CROSS-PAIR-SUPPLY.md)。反射端平方与 $n=1$ 只损 $O(1+M/z)$。对四因子，$\sum\log_M\ell\le1$ 给 $H(n)\ge1$。固定 $\ell\in[z,M^{.26})$，对 $n/\ell$ 上筛到 $(M^\nu/\ell)^{1/2}$。合并实际模数 $\ell d$ 时 $\ell$ 是唯一 $\ge z$ 的因子，$\ell\mid M$ 的例外以 $O(ML/z)$ 吸收。逐个固定 $\nu$ 取极限上界，再令 $\nu\uparrow.5$，得到所有粗糙反射行上 $H$ 的总成本至多

$$
\left(2\int_{.24}^{.26}\frac{h_0(t)}{t(.5-t)}\,dt+o(1)\right)T_b
 =(2\lambda+o(1))T_b.
$$

等号来自分母关于 $.25$ 对称，$h_0(t)+h_0(.5-t)=1/2$。扣去 $H$ 后四因子系数非正，素数端 $\ell<M^{.26}$ 若落入权内只会减小左边计算的筛和，放回安全。这里实际水平始终低于平方根。

**限制引理。** 若 $h\ge0$ 连续，要求对所有 $t_i\ge.24,\ \sum_{i=1}^4 t_i\le1$ 有 $\sum_i h(t_i)\ge1$，并以同一单素数上筛逐项支付，则其在 $[.24,.26]$ 内的费用至少 $2\lambda$。取 $(t,t,.5-t,.5-t)$，得 $h(t)+h(.5-t)\ge1/2$，对称积分即可。只要求互异指数且总和严格小于 1 时取极限。故仅在这一连续覆盖与逐项计费模型中达到最优。下节改变了筛选对象，不受此限制。

## 4. 交换两侧后，原加权区的四因子费用低于千分之三

以真实反射四因子为起点。对每个充分大偶数，

$$
\boxed{\quad S_4(b_W)\le
       (8\log(13/6)c_4+o(1))V_M<.003\,T_W,\qquad
       S_{\le3}(b_W)>.317\,T_W.\quad} \tag{4}
$$

实际上 $4\lambda-8\log(13/6)c_4/.2724>.317$。这里 $c_4=c_4(.24)$。

**证明。** $n\le M/2$ 取四个不同的 $\ge z$ 素数之积。无其他限制的行数 $X_4=(c_4+o(1))M/(2L)$，由逐坐标素数定理及分部求和。可先去掉 $n\le M/L^{P}$ 的部分，最终目标误差按行数计足够，$P$ 任取大。所有剩余盒的尺度乘积至少 $M/L^P$，乘法大筛在固定 $\nu<.5$ 的幂余量下仍给任意对数精度。每个欲计的 $q$ 有一个最小素因子 $a\in[z,M^{1/3}]$，且 $q/a$ 无小于 $z$ 的素因子。放宽到所有这样的 $a$，再以单行上界 2 支付。此处不再要求余商恰为半素数。

固定 $a\nmid M$，令 $t=\log_M a$。在 $a\mid M-n$ 的列中只筛 $(M-n)/a$，水平 $M^\nu/a$，筛至 $(M^\nu/a)^{1/2}<z$。所用小素数不含 $a$，也不含整除 $M$ 的素数。余项按实际模数 $ad$ 求和，由 $a$ 唯一可辨及乘积盒平均分布吸收。$a\mid M$ 的例外合计 $\ll ML/z$。一维上筛参数为 2，逐 $a$ 的主项上界为

$$
(2+o_\nu(1))\frac{\rho X_4}{L(a-1)(\nu-t)} .
$$

这是主项，余项只在全部 $a$ 求和后声称可略。对 $a$ 分部求和并令 $\nu\uparrow.5$，含行权 2 的常数为

$$
4\int_{.24}^{1/3}\frac{dt}{t(.5-t)}=8\log(13/6).
$$

用 $c_4\le25/217728$、$\log(13/6)<.78$ 以及 (1) 即得 (4)。此法也同时界定任一 $q$ 侧只要求粗糙、含上述因子且权至多 2 的区域。**窄盒缺一份对数**，因为放开第二个因子后没有保留 $ab'$ 的定比条件，$V_M$ 级上界不能作 $A_\square$ 级上界。

## 5. 真实窄盒的目标和已证范围

[原混入量界](CROSS-PAIR-SUPPLY.md)仍给 $0\le H_\square-N_\square\le(4\lambda+o(1))A_\square$，来自 $q$ 的四因子。式 (3)、(4) 中的 $S_4$ 则在 $n$ 侧，不能混合扣除。由 (1)、(2)

$$
H_\square=(1+\lambda+o(1))A_\square,\qquad
 N_\square=(1+o(1))A_\square
$$

同时成立于上述好目标。短目标窗内 $N_\square$ 还可直接用[相位方向式 (7)](PHASE-SIGNED.md)，即 $X^{1/3+\epsilon}\le H_0\le X^{1-\epsilon}$ 时在 $(X,X+H_0]$ 只有 $O_{\epsilon,B}(H_0/\log^B X)$ 个例外，因而 $H_\square\ge A_\square/2$ 在同一范围成立。此步仅复用对方的纸面结果。逐个目标的充分条件和代价在[禁类篇](CROSS-PAIR-FORBIDDEN.md)给出。

## 6. 只在窄盒标记上消去四因子

对每个 $q\in R\cap I$ 置 $h_\square(q)=\sum_{d\in\mathcal B_0}\mathbf1_{d\mid q}$。沿用[相位方向的计重投影](PHASE-FOUR.md)，$k_0(q)=\sum_{z\le p\le M^{.28}}\nu_p(q)$，$p$ 为素数。若 $h_\square>0$，两个底数均不超过 $.51 M^{.26}$，余商若为素数则大于 $D$，否则另外两个因子均小于 $1.4M^{.26}$。故只有 $k_0=2,4$。定义

$$
Z_\square=\Re\sum_{q\in R\cap I} h_\square(q)i^{k_0(q)} .
$$

逐行精确有

$$
N_\square=(H_\square-Z_\square)/2,\qquad
 E_\square=(H_\square+Z_\square)/2. \tag{5}
$$

四因子带几个 $d$ 就扣几次。$a^3b'$、$a^2(b')^2$ 必须计重，纯四次幂没有异底标记。全体 $R$ 的无标记实相位不能直接代入。两读数的绝对误差各为 $e_H,e_Z$ 时下界减去 $(e_H+e_Z)/2$ 即可。

若只用普通整除读数，有另一实现

$$
E_\square=\sum_{d\in\mathcal B_0}
     \sum_{\substack{z\le e\le\sqrt{.70M/d}\\e\ {\rm prime}}}
       F(de;\ I\cap[de^2,M)).
$$

因 $q/(de)\ge e$ 且 $z^5>M$，余商必素。只读较小的 $e$，平方取一次，$e\mid d$ 时也用 $de$。模数至多 $\sqrt{.357}M^{3/4}$，每个模数最多三个指定的 $e$。由 (1) 前的窄盒定义和[原体积计算](CROSS-PAIR-SUPPLY.md)，$\#\mathcal B_0\ll D/L$，故至多 $O(M^{3/4}/L^2)$ 个区间。两种实现都以已筛的 $R$ 为输入。它们没有给 $H_\square$ 本身的逐点下界。

若从未筛的反射素数列开始，记 $\Pi(m)=\#\{q\in I:m\mid q,\ M-q\in\mathbb P\}$，则

$$
H_\square=\sum_{d\in\mathcal B_0}
    \sum_{u\mid\prod_{p<z}p}\mu(u)\Pi(du).
$$

此处所有 $p$ 为素数，$(d,u)=1$，实际模数 $du<.70M$。由 $\ge z$ 的部分可恢复 $d$，故合并后每个模数系数的绝对值至多 1。若 $(du,M)>1$，反射素数必须等于该公因数，至多一个位置。不能把普通 $d\asymp D$ 的分布界直接用于整个展开，也不能将每个模数的 $O(1)$ 误差无条件忽略。总有符号误差 $o(A_\square)$ 足以保留固定余量。由[对数矩篇式 (6)](CROSS-PAIR-LOG-MOMENTS.md)另可转向筛 $n$ 的一条充分条件，其最大模数与这里的 $du$ 分开核算。
