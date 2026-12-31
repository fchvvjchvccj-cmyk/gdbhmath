# 零侧自信息的首项与奇特征检验的典型通过率

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-z)　·　[38　零配对模型与频谱检验](../INDEX.md#t38)

第五轮 · [总表](ZERO-PAIR-INFORMATION.md) · [组合计数与记号](ZERO-PAIR-ENTROPY.md) · [投影与截断](ZERO-ODD-MOMENT.md)

以下为条件纸面定理。假定 $\mathrm{GRH}(m)$ 以控制位置小模数的真实块配额。取 $m=2$ 时这里只需 RH。若 $m\mid M$，这项已包含在谱比较所用的 $\mathrm{GRH}(M)$ 中。对一般 $m$ 不能省去这一说明。$M$ 为充分大偶数。$\mathfrak S=\mathfrak S(M)$ 采用有序表示的规范化

$$
\mathfrak S=\prod_p\frac{1-\nu_p/p}{(1-1/p)^2},\qquad
 \nu_p=|\{0,M\bmod p\}|.
$$

因 $M$ 偶，$\nu_2=1$，$\mathfrak S\gg 1$ 且 $\mathfrak S\ll\log L$。设 $0\le c<\lambda=1-\beta$，$t=\max(1,\lfloor c\log L\rfloor)$。不作任何真实素数对下界的假设。

## 1. 两个结论

在加指定模数的谱检验前，有

$$
\boxed{\log_2(Z/Z_0)=(1+o(1))\frac{\mathfrak S M}{2L^2\log 2}.} \tag{1}
$$

即使 $Z_0$ 本身仍有 $\log_2 Z_0\sim(1-\beta)S\log_2 L$，其占比已指数小。系数 $1/2$ 来自无序反射边。定义

$$
q_{\rm typ}=D_*-c_w\mathfrak S,\qquad
 d_c=\lambda-c(1+\log(\lambda/c))\quad(0<c<\lambda),\qquad d_0^{\,*}=+\infty .
$$

在下文 $c=0$ 时用 $d_0^{\,*}$ 代替 $d_c$。任取固定 $0<b<d_c$，置 $\rho=L^{-b}$。均匀条件先验下存在常数 $k_w>0$，使

$$
\boxed{\Pr(|Q_X-q_{\rm typ}|>\rho)
 \le\epsilon_\rho=2\exp\{-k_w\rho^2 M/(L^2\mathfrak S)\}.}       \tag{2}
$$

令 $u=|\widehat C-q_{\rm typ}|$。则 $\eta\ge u+\rho$ 给 $N/Z\ge1-\epsilon_\rho$，$\eta<u-\rho$ 给 $N/Z\le\epsilon_\rho$。区间内可用[精确有限式](ZERO-PAIR-ENTROPY.md)计算。第一种情形的熵下降至多 $-\log_2(1-\epsilon_\rho)$。第二种在 $N>0$ 时熵下降至少 $\log_2(1/\epsilon_\rho)$。

**与 Li–Liu 的关系。** 再假定 $\mathrm{GRH}(M)$，取 $\widehat C=C_{w,T}$、$T=L^a$、$a>0$ 固定。原文 [§1.3 和定理 1.2](https://hexagonmath.org/pdf/2612.01076v1#page=5) 已经给出 PC 与真加权哥德巴赫渐近的等价。由[真表误差式 (3)](ZERO-ODD-MOMENT.md)和原文对角线公式，PC 等价于 $u=o(1)$。由 (2) 又等价于以下先验陈述

> 对每个固定 $\eta>0$，满足 $|Q_X-C_{w,T}|\le\eta$ 的候选比例趋于 1。

逆向若某子列 $u\ge\epsilon>0$，取 $\eta=\epsilon/3$ 则该比例反趋于零。这里限制为同一固定 $w$、同一序列的模数，概率只取在候选表上。$q_{\rm typ}$ 对应的是模型的典型值，尚无理由仅由模型断言真实谱中心接近它。

**判存和位置恢复的定量分离。** 假设 PC，取固定 $0<\eta<c_w\inf_{M\text{ 偶}}\mathfrak S(M)$。充分大时真表通过、$N_0=0$，且 $N/Z\ge 1-\epsilon_\rho$。原来消灭全部零侧所排除的比例至少为 $Z_0/Z$，熵下降却为 $o(1)$ 比特。若中心和容差满足零侧全留且 $\eta\ge u+\rho$，则 $\log_2(N/N_0)$ 仍有 (1) 的首项。PC 只有 $o(1)$ 精度时，不可随意把固定的 $\eta$ 换成任意趋零序列来断言典型通过。

## 2. 真实配额的平均控制

给出所需短块估计的推导，以避免假定每个短区间都有素数。任取固定 $B>0$。除去总长度 $o(M/L^B)$ 的块，其余长为 $H\asymp h$、左端为 $x\ge J$ 的各块对所有既约类均有

$$
a_i=\frac{H}{\varphi(m)\log x}(1+O_B(L^{-B})).                 \tag{3}
$$

可预先在估计中使用任意更大的 $B$。以下只用 $\mathrm{GRH}(m)$，没有借用分拆定理。

**证明。** 在 $x\asymp X$ 的二倍段上，$X\gg M/L^2$。取足够大的固定 $K$，设 $\xi=h/(XL^K)$。对相对长度 $v\asymp h/X$ 取步长 $\xi$ 的格。用 $[1,1+v]$ 的光滑截断 $g$，仅两端 $O(\xi)$ 带改变，$0\le g\le1$，第 $j$ 阶导数 $O_j(\xi^{-j})$。在临界线上其 Mellin 变换满足 $|\widetilde g(1/2+it)|\ll_j v(1+\xi|t|)^{-j}$。对本原特征使用[光滑显式公式](https://webusers.imj-prg.fr/~harald.helfgott/anglais/PartIV.pdf#page=48)，主特征用 $\zeta$ 在 1 的留数。扣除 $\mathbf1_{\rm principal}x\int g$ 后，$\sum_n\Lambda(n)\chi(n)g(n/x)$ 的非平凡零点项是

$$
-\sqrt x\sum_\gamma\widetilde g(1/2+i\gamma)x^{i\gamma}.
$$

平凡零点贡献 $O(1)$，因支撑在 1 附近且 $x\gg M/L^2$，负整数处的几何衰减可求和。诱导时删去 $p\mid m$ 的幂次用 $O(L^2)$ 覆盖。

令 $B_j$ 是区间 $[j,j+1)$ 内上述变换绝对值之和。平滑放宽 $\log(x/X)$ 的积分区间，由傅里叶变换的快速衰减，零点项的均方（测度 $dx/X$）至多

$$
O\left(X\sum_{j,k\in\mathbb Z}B_j B_k(1+|j-k|)^{-2}\right)
 \ll X\sum_j B_j^2\ll Xv^2\xi^{-1} L^2\ll h L^{K+2}.
$$

末式用[单位段零点上界](https://arxiv.org/abs/2005.02989)，$\zeta$ 的同阶上界也由经典零点计数式得到。二倍段以常数倍扩张允许端点微移。

若某块的某特征的原始尖截和偏离主项超过 $h/L^D$，则在其左端向右长 $\asymp h/L^K$ 的整个起点段内，选最近相对长度格点后仍偏离至少一半。端点与平滑带只能影响 $O((1+h/L^K)L)$，取 $K>D+3$。起点段互不相交。由均方界，对 $O(L^K)$ 个长度、至多 $L^{A_0}$ 个特征和各二倍段求并，坏块总长 $\ll(M/h)L^{O_{K,D,A_0}(1)}$。所有真素数幂（指数至少 2）的总对数权 $\ll\sqrt M L^2$，再去掉幂次权超过 $h/L^D$ 的块只损 $O(\sqrt M L^{D+2})$ 长度。对其余块用特征正交，$\log n=\log x+O(h/x)$。先取 $D>B+A_0+4$，得 (3)。坏块总长比任意固定负对数幂的 $M$ 小。此证明允许预先指定任意符合长度条件的分割。

## 3. 禁类与稀疏乘积剔除

令 $V=\prod_{p\le y}(1-1/p)\asymp L^{-\beta}$，$V_2=\prod_{p\le y}(1-\nu_p/p)$。直接有限容斥给既约格内粗糙位数 $HV/\varphi(m)$，相对误差小于任意固定负对数幂。全区两端都粗糙的密度为 $V_2$，同样精度用于长度 $\asymp M$ 的子段或有界变差的光滑权。具体取相邻奇偶阶 $\asymp\ell^2$，尾部 $\le (O(\ell))^{\lfloor\ell^2\rfloor}/\lfloor\ell^2\rfloor!$，取整损失 $(1+2y)^{O(\ell^2)}=M^{o(1)}$。把 $m$ 的素因子从单端禁类乘积拿出即得 $HV/\varphi(m)$。又

$$
V_2/V^2=\mathfrak S\big(1+O(L/y)\big),
$$

因未除尽的非例外 Euler 因子损失 $O(1/y)$，大于 $y$ 且整除 $M$ 的素因子倒数和 $O(L/y)$。

$c=0$ 时粗糙槽不再受乘积约束。若 $0<c<\lambda$，被短乘积单射剔除的数在 $(y,Y]$ 中的不同底数至多 $t$ 个，$Y=\exp(L/\ell^4)$。用[组合篇第 3 节](ZERO-PAIR-ENTROPY.md)的指定底数容斥，单格的损失相对粗糙槽数至多

$$
L^{-\lambda+o(1)}\sum_{j\le t}\frac{((\lambda+o(1))\ell)^j}{j!}
 \le L^{-d_c+o(1)}.
$$

对双粗糙的同一估计只额外禁止另一端在 $p\le y$ 的零类。$y<p\le Y$ 上只筛要考察的那一端，故同一比率成立。两端相加即够。记 $\mathcal R$ 为相对误差 $L^{-d_c+o(1)}$，$c=0$ 时换成任意固定负对数幂。

于是好格内每个允许位置的参照概率为

$$
p_i=\frac{1+O(\mathcal R+L^{-B})}{V\log n}.
$$

这比假定真素数在一切短间隔内均匀弱，且只用于模型的选位概率。

## 4. 求和与集中

先算零侧。忽略冻结端的 $O(M/L^3)$ 条边和中心。两端均自由时，除坏块外 $\log n,\log(M-n)=L+O(\log L)$。去掉两端长 $J$ 的区段在双粗糙槽数中相对损失 $o(1)$，可直接对内段作容斥。其余无序允许边共 $(1+o(1))MV_2/2$ 条。各条 $\pi_e=(1+o(1))/(V L)^2$，故 $\sum_e\pi_e\sim\mathfrak S M/(2L^2)$。坏块以其总长支付。所有非冻结位置的 $p_i\le L^{-\lambda+o(1)}$，所以 $\mathcal I\sim\sum_e\pi_e$。应用[组合篇式 (2)](ZERO-PAIR-ENTROPY.md)即得 (1)。

再算有序加权反射量。参照分布下，两端的 $\log n$ 和 $\log(M-n)$ 与占用率分母逐点相消。中心不是单位，删 $p>y$ 且 $p\mid M$ 命中项的代价 $\ll_w L^3/y$。由双粗糙密度、坏块及乘积剔除估计，

$$
\mathbb E_{\rm Ber}G_w(X)=c_w\mathfrak S+
 O_w(\mathfrak S(\mathcal R+L^{-B})+L^3/y).
$$

可先提高 $B$ 使总误差 $o(\rho)$。每个独立无序边贡献在 $[0,O_w(L^2/M)]$，方差和 $\ll_w L^2\mathfrak S/M$。由[有界和 Bernstein 不等式](https://www.ub.edu/focm2017/slides/Tropp.pdf#page=12)，偏离均值 $\rho/2$ 的概率至多 $2\exp(-k'_w\rho^2M/(L^2\mathfrak S))$。按格总量条件化最多乘 $\exp(R_0)$，其中 $R_0=o(\rho^2M/(L^2\mathfrak S))$。条件化后[对角线式 (4)](ZERO-ODD-MOMENT.md)的一致误差也为 $o(\rho)$，减小常数即得 (2)。

## 5. 合数槽稀少时的另一条首项

在 $-1<f<0$ 区域，另假设真实无序分拆数 $G_*\gg M/L^2$。对好格，由 (3) 和组合篇的上下界，$1-p_i=L^{f+o(1)}$。触及坏块或冻结区的真配对共 $o(G_*)$。其余每个真配对对 $\mathcal I$ 贡献 $(-f+o(1))\log L$。至少一端为自由合数的双自由边数 $\le M L^{-2+f+o(1)}$，冻结真位至多 $O(M/L^3)$ 条边，均只贡献低阶项。由组合篇式 (2)，

$$
\boxed{\log_2(Z/Z_0)=(-f+o(1))G_*\log_2 L .}          \tag{4}
$$

若零侧全保留且真表通过留有 $\delta_{\rm blk}$ 余量，则 $\log_2(N/N_0)$ 也有 (4) 的首项。为此把组合篇式 (5) 的代价再压低。在好格要求 $k_i$ 个真实配对端及非单位真位都入选，$k_i/a_i\le L^{-1+o(1)}$。其负对数代价为

$$
\sum_{j<k_i}\log(1+b_i/(a_i-j))\le k_i L^{f+o(1)} .
$$

固定所有与新配对有关的合数槽为空，再固定非单位合数为空，每格至多 $d_0 L^{-2+f+o(1)}$ 个，远小于 $b_i$，每个至多支付 $O(\log L)$。此处 $d_0=h/m$。坏格可整格固定真值，总代价比任意固定负对数幂的 $M$ 小。由此 $\log_2(Z/N)\le M L^{-2+f+o(1)}$，低于 (4) 首项。这个更小的代价上界对任意固定 $f<0$ 也成立，证明只用真配对的上界。式 (4) 仍需另给真配对下界。

在其余 $f\ge0$ 区域，组合篇的双合数槽下界配 (3) 给好格上 $\sum_e\pi_e\ge M L^{-2-o(1)}$，故 $\log_2(Z/Z_0)=M L^{-2+o(1)}$。当 $c\ge\lambda$ 时，本篇没有给出 (1) 的精确系数或 (2) 的集中中心。以上结果全都不把真素数表假定为随机先验的典型样本。
