# 第四轮补充 · 带半素数扭转的两尺度低零点

整理　**Le Cao**　·　[首页](../../README.md) · [总索引](../README.md) · [衍射、频谱与临界距离](../contents/research-diffraction.md)

2026-12-16 · [索引](README.md) · [联合筛法原式 (2)–(8)](../research-quantum/CROSS-PAIR-ODD.md) · [解析滤波器](ZERO-FILTER.md)

B 类纸面推导。复核联合筛法提交 95e6d3403 的第 4、5 节。原来的函数方程配对与 GRH 下的短截断成立。下面另证保留实部、两列都滤波时的无条件短截断。没有证明异编号项的符号。

## 1. 记号、配对和结论

沿用联合筛法 $\mathcal B$、$D=\sqrt M$、$L=\log M$、$X_d=M/d$，特别是 $.50D\le d\le.51D$、$(d,M)=1$、$d$ 为两个不同素数的积。只需 $|\mathcal B|\le D$。$F,G$ 均取实光滑紧支撑，分别支撑在 $(.60,.70)$、$(.30,.40)$。记

$$
W_F=\frac1M\sum_{d\in\mathcal B}\sum_{dc<M}
 \Lambda(c)\Lambda(M-dc)F(dc/M)G(1-dc/M).
$$

以 $\mathbb E^-$ 表示模 $M$ 的全部奇特征平均，$\|\cdot\|_-$ 为均方根。用实际非平凡零点 $s_j$ 的同一本原诱导清单，按重数编号。把 $s_j$ 对应到 $s_{j^*}=1-\overline{s_j}$，在相等的重数间取反向一致的双射，在线时约定 $j^*=j$。这是[函数方程](https://dlmf.nist.gov/25.15)和复共轭合用的结果。若第二列已经写成共轭特征的零点，则配 $1-s_j$，两种写法等价。

令 $K_T(z)=\exp(-e^{-T/2}\cos z)$，$k_j=K_T(s_j-1/2)$，定义

$$
\mathcal Z^\#_{\rm off}(T)=
 \mathbb E^-\sum_{\substack{|\Im s_j|,|\Im s_k|\le T\\ k\ne j^*}}
 M^{s_j+\overline{s_k}-1}
 \left(\sum_{d\in\mathcal B}\chi(d)d^{-s_j}\right)
 \widetilde F(s_j)\overline{\widetilde G(s_k)}\,k_j\overline{k_k}.
$$

对任意固定 $\epsilon,B>0$，有

$$
\boxed{\quad W_F=-\Re\mathcal Z^\#_{\rm off}(L^\epsilon)
                   +O_{F,G,\epsilon,B}(L^{-B}).\quad} \tag{1}
$$

这里未假设 GRH。若只核验所有用到的本原奇特征在此高度内的零点在线，可去掉两个滤波因子，且按 $k\ne j$ 求和。没有在未知实部时去掉滤波。

## 2. 原有配对与高度的复核

配对时 $M^{s_j+\overline{s_{j^*}}-1}=1$。令 $H(x)=\int_0^\infty G(xu)F(u)du$，有 $\widetilde H(z)=\widetilde G(z)\widetilde F(1-z)$，支撑在 $(3/7,2/3)$。不带滤波的配对项对固定 $d,\chi$ 为

$$
\frac{\chi(d)}d\sum_{s'\text{ 属于 }\overline{\chi^*}}d^{s'}\widetilde H(s').
$$

本原显式公式的非平凡部分对应 $-d^{-1}\chi(d)\sum_j\Lambda(j)\overline{\chi^*}(j)H(j/d)$，平凡修正是 $O(d^{-2})$ 且与特征无关。单位 $j$ 需 $j\equiv\pm d\bmod M$，支撑排除两者。非单位 $j=p^a$、$p^e\Vert M$ 时需降模至 $M'=M/p^e$，平均带 $1/\varphi(p^e)$，且 $M'\mid d\pm j$。因 $0<j<d$ 得 $p^e\ge M/(2d)$，每个 $p$ 至多一幂。故总贡献 $\ll L/D$，与原文一致。平凡项平均为零，因为 $d\not\equiv\pm1\bmod M$。

在线时令 $A_\chi(t)=\sum_{d\in\mathcal B}\chi(d)d^{-1/2-it}$。奇特征正交对 $D^{it}A_\chi(t)$ 及其导数的均方都给 $O(\sum 1/d)$，导数只产生有界的 $\log(D/d)$。每单位段上的上确界的均值可用一个端点加导数绝对值积分，至多 $O((\sum1/d)^{1/2})$。配合每单位段的双边零点计数和任意阶 Mellin 衰减即得原文的尾界，原盒用 $\sum1/d\ll1/L$。若仅核验低处在线，比较截断范围内带滤波与不带滤波的差也足够。两端高度均 $\le T/4$ 时额外乘 $O(e^{-T/4})$，余项按上述单位段从 $T/4$ 起算，代价 $\ll_A L^2 T^{-A}$。截断内删除配对项不影响这个绝对值证明。

原文不滤波的特选 Gevrey 权结论也相容。若衰减为 $\exp(-c|t|^{a/(a+1)})$，$a>1/\epsilon$，取 $T=L^{1+\epsilon}$ 得 $T^{a/(a+1)}\gg L^{1+\delta}$，某个 $\delta>0$，故可支付逐项取绝对值的固定幂次费用。对一般光滑权使用更低的 $T$ 需下面两步。

## 3. 短列先按同一乘积合并

按[有限高度篇](ZERO-FILTER.md)记 $Z^\#_{\chi,T}(X,F)$ 为保留 $|\Im s|\le T$ 的 $X^{s-1/2}\widetilde F(s)K_T(s-1/2)$ 之和。记 $Z_\chi(X,F)$ 为不滤波的全和。设

$$
U^\#_\chi=\sum_{d\in\mathcal B}\frac{\chi(d)}{\sqrt d} Z^\#_{\chi,T}(X_d,F),\qquad
 U_\chi=\sum_{d\in\mathcal B}\frac{\chi(d)}{\sqrt d} Z_\chi(X_d,F).
$$

证 $\|U^\#-U\|_-\ll_{B,F,\epsilon}L^{-B}$。

令 $v$ 是 $\widetilde F(s)K_T(s-1/2)$ 的 Mellin 逆，$r=v-F$。由有限高度篇 (3)，$|r(u)|\ll_{A,F}T^{-A}(1+u)^{-3/2}$。对带滤波和原权各从 $3/2$ 线移到 $-1/2$ 线，先用本原特征。余积分合计
$\ll L\sum_d d^{-1/2}X_d^{-1}\ll L M^{-1/4}$，滤波高尾合计
$\ll \sqrt M L\exp(-c e^{T/2})\sum_d 1/d$。这里没有把高处未滤波的零点逐个删除，而是将原权的完整显式公式与改权后的公式相减。

在差权 $r$ 上将 $\chi^*$ 换成 $\chi$。每个 $p\mid M$ 的素数幂列按 $p^k\le X_d$ 与更高幂分开，连同 $\log p$ 的总和 $\ll_{A,F}T^{-A}L$。因 $\sqrt{dX_d}=\sqrt M$ 且 $|\mathcal B|\le D$，累计误差 $\ll_{A,F}T^{-A}L^2$。仅余

$$
\frac1{\sqrt M}\sum_{q\ge1}\chi(q)b(q)r(q/M),\qquad
 b(q)=\sum_{d\in\mathcal B,\ d\mid q}\Lambda(q/d).
$$

这时列权已对所有特征相同。置 $v_q=(1+q/M)^{-3/2}$，任一余数类上 $\sum v_q\ll1$。全特征正交和类内 Cauchy 给上式的奇特征均方至多

$$
\ll_{A,F}\frac{T^{-2A}}M\sum_{q\ge1}|b(q)|^2v_q
 \ll_{A,F} T^{-2A} L^2 .
$$

最后用 $0\le b(q)\le\sum_{t\mid q}\Lambda(t)=\log q$ 后作倍长和。这种合并也见[相位方向的余因子证明](../research-quantum/PHASE-LOW-HEIGHT.md)。取 $A$ 足够大即证。

同一估计用于 $F$ 本身，并把非本原 Euler 项按上述粗界加回，给 $\|U\|_-\ll_F L^2$。长列 $Z_\chi(M,G)$ 的均方根 $\ll_G\sqrt L$，由普通显式公式与单位类正交得到。长列滤波差用有限高度篇 (1) 和原始 Euler 修正得到任意对数幂。于是混合内积换两列的损失都小于任意预定对数负幂。结合[原文式 (5)](../research-quantum/CROSS-PAIR-ODD.md)，得 (1) 保留所有编号的版本。还要证删去滤波配对无害。

## 4. 滤波后的同份配对不能沿用紧支撑

由于 $K_T$ 是实系数偶函数，$k_j\overline{k_{j^*}}=k_j^2$。先把配对延至所有高度，$d^{-\Re s}\le1$，损失 $\ll D L\exp(-c e^{T/2})$。这时第 2 节的 $H$ 改成 $H_T$，其 Mellin 变换为
$\widetilde H(z)K_T(z-1/2)^2$。用 0 线与 $3/2$ 线得
$|H_T(u)|\ll_{F,G}(1+u)^{-3/2}$。移到 $-1/2$ 线后，配对等于

$$
-\mathbb E^-\sum_{d\in\mathcal B}\frac{\chi(d)}d
 \sum_{j\ge1}\Lambda(j)\overline{\chi^*}(j)H_T(j/d)
 +O_{F,G}(L D^{-1/2}) .
$$

余积分按 $\sum_d L d^{-3/2}$ 计。此处 $H_T$ 已非紧支撑。

* 单位 $j$ 在 $j=d$ 时因 $d$ 为两个不同素数的积而有 $\Lambda(d)=0$。其余 $j\equiv\pm d\bmod M$ 可写成 $kM\pm d$、$k\ge1$。故总贡献 $\ll\sum_d d^{-1} L (d/M)^{3/2}\ll L D^{-3/2}$。
* 非单位 $j=p^a,\ p^e\Vert M$。如第 2 节降模，若不为零则 $M'\mid d\pm j$ 且 $j\ne d$，故 $1/\varphi(p^e)\le2(d+j)/M$。每个 $d$ 的贡献至多

$$
\ll\frac1M\sum_{p\mid M}\log p\sum_{a\ge1}(1+p^a/d)^{-1/2}\ll L^2/M .
$$

其中 $p^a\le d$ 部分按幂数计，大于 $d$ 的部分为几何尾。求和得 $O(L^2/D)$。

因此带滤波的配对项至多 $O_{F,G}(L D^{-1/2}+L^2/D)$ 加双指数尾，足以证明 (1)。这是比原权配对的 $O(L/D)$ 更宽的界，只用于证明任意对数精度。其关键是单位类中心的 $\Lambda(d)=0$ 和非单位类的降模费用。推广到素数幂扭转时中心项须重新计算。

**范围。** 式 (1) 保留原来的有符号异编号混合矩。把它代入联合筛法式 (3) 即可在其式 (7) 中使用实际低零点的滤波版本。既没有把该混合矩当成免费观测，也没有证明其第 6 节要求的 $.74B_E$ 下界。

## 5. 同一特征的实部与纵坐标共同偏移

以下另给测量定理。清单与原始截断归属固定，对同一 $\chi$ 的每个低零点统一改成 $s_j+u_\chi$，$u_\chi$ 允许为复数，也允许仅依赖导子。偏移作用在每个出现 $s_j$ 的因子上。设 $\mathcal K$ 为任意固定的单位整数子集，$1\le k\le M/2$。令

$$
Y_\chi(u)=\sum_{|\Im s_j|\le T} M^{s_j+u-1/2}
 \widetilde F(s_j+u)K_T(s_j+u-1/2)
 \sum_{k\in\mathcal K}\chi(k)k^{-s_j-u}.
$$

取 $T=L^\epsilon$ 或 $C\log L,\ C>2$ 固定。对固定光滑内支撑权，有

$$
\boxed{\ \|Y_\chi(u_\chi)-Y_\chi(0)\|_-\ll_F hL^2,\qquad
    \max_\chi |u_\chi|\le h\le1/(2L).\ } \tag{2}
$$

这里不假设临界线。对[相位方向第 2 节的盒卷积平台](../research-quantum/PHASE-LOW-HEIGHT.md)也成立。证明中只需其带上 Mellin 变换竖向可积，以及逆变换 $v$ 的上一节衰减。具体地，对该平台固定做两次分部积分，分布导数的 $L^1$ 范数至多 $O((1+T)^2)$。更精确地，移线积分允许这一因子乘 $L$，在该方向 $\max k\ll M^{7/8}$ 时由 $M^{-1/8}$ 吸收。逆变换界则用该篇式 (4)。平台版本只声称其原有的 $k$ 范围和 $T=C_A\log L$。

先取一个所有特征共用的复数 $|u|=1/L$，在显式公式中使用测试函数
$X_k^u x^u v(x)$，$X_k=M/k$，$v$ 的 Mellin 变换为 $\widetilde F(s)K_T(s-1/2)$。于是物理列的新增因子恰为 $t^u$，$t$ 是 $\Lambda(t)$ 所在整数。移线仍在原来的 $3/2,-1/2$ 之间，滤波器满足 $\cos(1+1/L)>0$，高尾仍为双指数小量。左线上的余因子多项式均方根

$$
M^{-1}\left\|\sum_{k\in\mathcal K}\chi(k)k^{1/2-i\tau}(M/k)^u\right\|_-
 \ll M^{-1}\Big(\sum_{k\in\mathcal K} k\Big)^{1/2}.
$$

故左线总共 $O_F(L)$。按 $n=kt$ 合并后的模 $M$ 列绝对系数在除以 $\sqrt M$ 前至多

$$
(1+n/M)^{-3/2}n^{1/L}\log n\ll(1+n/M)^{-5/4}\log(2n).
$$

每个余数类上绝对和 $O(L)$，所以特征均方根 $O(L)$。

非本原修正沿用相位方向第 4 节的降模法。固定 $p^e\Vert M,\ t=p^j,\ B=M/t$，在 $M'=M/p^e$ 上按类求 $v(k/B)$ 的绝对和，每类 $\ll1+B/M'$，总和 $\ll B$，由非负递减上界的积分比较可知。还原 $\log p$、$t^u$ 和降模比例，均方根至多

$$
\ll_F (\log p)t^{1/L}
   \left((tp^e)^{-1/2}+t^{-1}\right).
$$

先对 $j$ 作几何求和再对 $p\mid M$ 求和，合计 $O_F(L)$。因此在整个圆周上 $\|Y(u)\|_-\ll_F L$。

为允许不同特征的偏置不同，将整个向量在 0 展成幂级数。Cauchy 积分和 Minkowski 给第 $r$ 个向量系数的均方根 $\ll_F L^{r+1}$。逐列乘 $u_\chi^r$ 再从 $r=1$ 求和即得 (2)。这一步不能直接把依赖特征的 $t^{u_\chi}$ 放进全族正交式。

**无扭转的平方均值更稳定。** 对 $\mathcal K=\{1\}$ 和固定光滑权，取 $V_\chi(u)=M^{-u}Y_\chi(u)$。同理在固定圆 $|u|=1/8$ 上有 $\|V(u)\|_-\ll_F\sqrt L$。物理列用 $x^u v(x)$，$x=t/M$，可由 $g(x)=x^{-1/8}(1+x)^{-5/4}$ 乘常数上盖。$t\le M$ 时每类仅一个整数，$M^{-1}\sum_{t\le M}\Lambda(t)^2(t/M)^{-1/4}\ll L$。$t>M$ 时每类的 $\Lambda g$ 和 $\ll L$，所有类总和 $\ll M$。两界都由 Chebyshev 按倍长求和。非本原幂次在 $t\le M$ 至多再乘 $M^{1/8}$，由 $M^{-1/2}L^2$ 吸收，高幂按几何级数估计。移线和高尾仍可用，因为 $\cos(9/8)>0$。

设 $h_\beta=\sup|\Re u_\chi|\le1/L,\ h=\sup|u_\chi|\le1/16$。在固定圆上再用一次向量 Cauchy 估计，得

$$
\|Y_\chi(u_\chi)-M^{u_\chi}Y_\chi(0)\|_-\ll_F h\sqrt L,\qquad
 \boxed{\ \left|\mathbb E^-|Y_\chi(u_\chi)|^2-\mathbb E^-|Y_\chi(0)|^2\right|
  \ll_F hL+h_\beta L^2.\ } \tag{3}
$$

第二式用 $|M^{u_\chi}|^2=e^{2L\Re u_\chi}$。纵坐标共同漂移的主相位在平方中消去，实部偏置仍放大。式 (2)、(3) 控制整列及其均方，未逐项控制把错位后的配对项单独扣除的误差。若在共同偏置上另有各零点独立的复坐标残差，须另外付[有限高度篇第 5 节](ZERO-FILTER.md)类型的最坏误差，不能直接删除 $\sqrt M$ 因子。
