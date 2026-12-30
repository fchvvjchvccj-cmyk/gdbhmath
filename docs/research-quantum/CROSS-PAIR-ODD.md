# 第五轮 · 奇特征混合矩、两种尺度和同一零点的消去

整理　**Le Cao**　·　[首页](../../README.md) · [总索引](../README.md) · [素数分拆、量子方法与筛法](../contents/research-quantum.md)

2026-12-16 · [总表](CROSS-PAIRS.md) · [四段模数](CROSS-PAIR-STRIPS.md) · [反射权](PHASE-REFLECTION.md)

外部原文为 Li、Liu 的预印本 [A conditional proof of the Goldbach conjecture，Hexagon 2612.01076v1](https://hexagonmath.org/2612.01076v1)。本篇只用其投影思路、经典狄利克雷函数方程和光滑显式公式，不引用其猜想作为已证输入。第 1–3 节及第 4 节的函数方程配对无条件。把所有零点写在临界线上并短截断才用 GRH。第 6 节给出未证的混合关联条件。

## 1. 原文的量词与有限混合投影

* [第 1.3 节式 (1.9)–(1.13)](https://hexagonmath.org/pdf/2612.01076v1#page=5) 的 PC 对固定光滑对称权 $\phi$ 和同一目标模数 $M$，平均全部奇特征，包括非本原特征。每对零点都来自同一个诱导本原 $L$ 函数，带重数、相位 $M^{i(\tau-\tau')}$ 及两个 Mellin 权。所需二阶量为 $c_\phi\log M+\ell_\phi-c_\phi\mathfrak S(M)+o(1)$，保留加性常数精度。
* [第 2 节](https://hexagonmath.org/pdf/2612.01076v1#page=7) 的 Hardy 算子先扣除对角与 Beta 模型。核的有符号二次型给真实残差。GRH 给解析延拓，假设 S 另给谱范数控制。S 中的辅助谱零点与 Dirichlet 零点要分开。仅有相对渐近不能无条件替代 PC 的加性精度。
* [第 3 节引理 3.1、3.5](https://hexagonmath.org/pdf/2612.01076v1#page=17) 的有限正交无须 GRH。在初始双 Dirichlet 级数上有正负三族移位，插入支撑后才只留一次反射。[第 8 节命题 8.1、式 (8.6)](https://hexagonmath.org/pdf/2612.01076v1#page=54) 补回平凡零点、有限 Euler 因子和素数幂。在作者的 GRH 条件下，PC 与相同权下加性 $o(1)$ 的加权哥德巴赫渐近等价。未从普通零点间距统计导出 PC。

记 $L=\log M,\ D=\sqrt M,\ \rho=\mathfrak S(M)$。写 $\mathbb E^-$ 为乘 $2/\varphi(M)$ 的模 $M$ 奇特征和，$\widehat u_\chi=\sum_{1\le n<M}u(n)\chi(n)$，非单位上特征值为零。任意两列允许复数。全特征正交乘选择子 $(1-\chi(-1))/2$，给

$$
\boxed{ Q^-(u,v)=\frac1M\mathbb E^-\widehat u_\chi\overline{\widehat v_\chi}
  =\frac1M\sum_{(n,M)=1}u(n)
          \big(\overline{v(n)}-\overline{v(M-n)}\big). } \tag{1}
$$

这里求和在 $1\le n<M$。同余 $n\equiv m$ 只能相等，$n\equiv-m$ 只能和为 $M$。单位上的反射算子记为 $R$，对应矩阵 $I-R$，反对称子空间上特征值为 2，对称子空间上为 0。混合项本身不要求非负。

在[窄盒](CROSS-PAIR-ROUGH.md)取 $I=[.60M,.70M),\ I'=M-I$。$u=b_E,b_4,b_H=b_E+b_4$ 或任意预先给定的有界筛权乘 $\mathbf1_I$，取 $v=\Lambda\mathbf1_{I'}$，则对角完全消失。$I'$ 中的素数不整除大偶数 $M$，因为唯一可能的商为 3，此时 $M/3$ 为偶数。故

$$
-M Q^-(u,v)=\sum_{q\in I}u(q)\mathbf1_{\mathbb P}(M-q)\log(M-q)
        + O(\|u\|_\infty\sqrt M L).
$$

取 $v=\mathbf1_{\mathbb P}\mathbf1_{I'}$ 给精确计数。若 $u$ 已含反射素性，这个投影等式没有独立估计价值。用 $b_H-b_4$ 后四因子项完全消去，不能再从两项分别加一次收益。

## 2. 真实三素数积只需带乘积扭转的同一函数零点对

令 $\mathcal B=\{d=ab':M^{.24}\le a<b',\ .50D\le d\le.51D,\ a,b'\text{ 素数},\ (d,M)=1\}$。选实光滑函数 $0\le F\le1$ 紧支撑在 $(.60,.70)$，$G$ 紧支撑在 $(.30,.40)$，在 $1-\operatorname{supp} F$ 上等于 1。定义

$$
W_F=\frac1M\sum_{d\in\mathcal B}\sum_{c\ge1}
   \Lambda(c)\Lambda(M-dc)F(dc/M)G(1-dc/M),\quad
 P_\chi(X,F)=X^{-1/2}\sum_{k\ge1}\Lambda(k)\chi(k)F(k/X).
$$

只取正反射端。对每个 $d$，$X_d=M/d$。将 $c$ 的特征提升为 $\chi(dc)$，得到

$$
W_F=-\mathbb E^-\sum_{d\in\mathcal B}
       \frac{\chi(d)}{\sqrt d}P_\chi(X_d,F)\overline{P_\chi(M,G)}
       +O_F(M^{-1/2}L^2). \tag{2}
$$

误差只含 $n=M-dc$ 为非单位的素数幂，每个 $q$ 有有界个 $\mathcal B$ 约数。删去 $c$ 为真幂的项另损 $O(M^{-1/4}L^2)$，因为 $c\asymp D$ 且 $|\mathcal B|\ll D/L$。被 $(d,M)=1$ 排除的 $d$ 对真反射素数没有贡献。

记 $N_F$ 数 $N_\square$ 中带 $F(q/M)$ 的行。由两端长度与原无条件上界 $N_\square\ll T_E$，

$$
W_F=\frac{L^2}{2M}N_F+O\left(\frac{LT_E}M+M^{-1/4}L^2\right),\qquad
 B_E=\frac{\rho}{10}\sum_{d\in\mathcal B}\frac1d
    \sim\frac{L^2 T_E}{2M}\asymp\rho/L . \tag{3}
$$

这里 $B_E$ 是**整盒**尺度。只用未反射体积 $\sum 1/d\sim2\log(13/12)\log(51/50)/L$，公因子异常的倒数和为幂次小量。$F$ 若取平顶，比较主量为 $10 B_E\int F$。式 (2) 的 $d$ 有约 $\sqrt M/L$ 个，只把每一列的显式公式误差按最坏值求和可能超过 $B_E$。

## 3. 显式公式与非本原局部项

以下 $s$ 表示诱导本原奇特征 $\chi^*$ 的非平凡零点，每份重数分别编号。写 $\widetilde F(s)=\int_0^\infty F(x)x^{s-1}dx$，

$$
Z_\chi(X,F)=\sum_s X^{s-1/2}\widetilde F(s),\qquad
 P_\chi(X,F)=-Z_\chi(X,F)-A_\chi(X,F).
$$

与[原文命题 8.1](https://hexagonmath.org/pdf/2612.01076v1#page=54)同一光滑显式公式，去掉 GRH 时保留 $s$ 的实部。直接从 $-L'/L$ 的 Mellin 积分移线，非主奇特征无极点。非平凡零点按重数取留数，平凡零点 $-1,-3,\ldots$ 给

$$
A_\chi(X,F)=X^{-3/2}\int F(u)\frac{u^{-2}}{1-(Xu)^{-2}}\,du
 +X^{-1/2}\sum_{\substack{p\mid M\\p\nmid\operatorname{cond}(\chi^*)}}
 \log p\sum_{k\ge1}\chi^*(p)^k F(p^k/X). \tag{4}
$$

各次移线取避开零点的高度。由[原文引理 3.3 的局部零点数与对数导数展开](https://hexagonmath.org/pdf/2612.01076v1#page=20)，每个单位段可取离零点纵坐标 $\gg1/\log(M(2+|t|))$ 的高度，固定条带内水平边至多损固定对数幂。左边沿负偶数，用函数方程和紧支撑 $Xu>1$，分部积分后按 $\min(Xu)$ 的负幂趋零。先固定 $X,M$ 完成移线。绝对收敛由条带内 Mellin 快衰减给出。最后删掉上式列出的 Euler 因子。本文各固定权支撑的端点比都小于 2，故每个 $p$ 至多一个幂。

定义

$$
\mathcal Z_F=\mathbb E^-\sum_{d\in\mathcal B}
     \frac{\chi(d)}{\sqrt d} Z_\chi(X_d,F)\overline{Z_\chi(M,G)} .
$$

有无条件界

$$
\boxed{ W_F=-\mathcal Z_F+O_{F,G}(M^{-1/4}L^2). }\tag{5}
$$

证明时先用 $P$ 代替 $Z$ 再展开 (4)。按尺度的支撑，$P_\chi(X_d,F)$ 和 $P_\chi(M,G)$ 的奇特征均方各 $\ll L$，由 (1) 与素数计数上界即可。长端的 $A_\chi(M,G)\ll L/\sqrt M$，短端的平凡零点 $\ll D^{-3/2}$，连同两端 $A$ 乘积用 $\sum d^{-1/2}\ll M^{1/4}$ 即够。

须单独估短端 Euler 因子乘长端 $P$。固定 $p^e\Vert M,\ M'=M/p^e$。诱导导子不含 $p$ 正好表示特征从 $M'$ 提升，奇性不变，归一化平均多因子 $1/\varphi(p^e)$。在 $M'$ 上 $\chi^*(p^k)=\chi_{M'}(p^k)$。对每个 $d,p^k$，长端整数 $n$ 必须满足 $n\equiv\pm dp^k\bmod M'$，且 $(n,M)=1$，至多 $O(p^e)$ 个。若 $M'\le2$ 则无奇特征。因 $p^e/\varphi(p^e)\le2$，乘 $1/\sqrt{dX_dM}=1/M$ 后每个 $d$ 至多 $O(L^2/M)$。这一步避免了先逐特征取绝对值的损失。

这与信息方向[小模数正交](../assets/ZERO-ODD-MOMENT.md)和整数方向[有限 Euler 因子](../research-integrality/ODD-ZEROS.md)的处理有重合。本篇保留短尺度 $X_d$，并且把 $d$ 乘进剩余类。量子相位方向的[余因子谱投影](PHASE-MIXED-ZEROS.md)用粗糙合数列，本文固定窄盒内的 $ab'$ 后用两列 Mangoldt 权。

## 4. 同一份零点在混合矩中消失到幂次精度

先按函数方程对应的零点配对。复共轭端的零点属于 $\overline{\chi^*}$，用 $s\leftrightarrow 1-s$ 匹配同一份，重数相同。GRH 下这恰是展开 $Z\overline Z$ 时两个编号相同的项。没有假定不同编号的纵坐标不同。取

$$
\mathcal I_F=\mathbb E^-\sum_{d\in\mathcal B}\chi(d)
       \sum_s d^{-s}\widetilde F(s)\widetilde G(1-s).
$$

则

$$
\boxed{\quad|\mathcal I_F|\ll_{F,G} L/D.\quad} \tag{6}
$$

**证明。** 令 $H(x)=\int_0^\infty G(xu)F(u)\,du$。其 Mellin 变换是 $\widetilde G(z)\widetilde F(1-z)$，支撑在 $(3/7,2/3)$，端点比小于 2。由函数方程，将内和写成

$$
d^{-1}\sum_{s'\ {\rm of}\ \overline{\chi^*}}d^{s'}\widetilde H(s')
  =-d^{-1}\sum_j\Lambda(j)\overline{\chi^*}(j)H(j/d)
   +O_H(d^{-2}).
$$

这是本原显式公式。$j<2d/3<d$ 且 $j+d<M$。对 $(j,M)=1$ 部分，奇特征正交严格给零。若 $(j,M)>1$，只能有 $j=p^k,\ p\mid M$，且导子不含 $p$。按第 3 节降至 $M'$，非零要求 $M'\mid d\pm j$，故 $p^e\ge M/(2d)\gg D$。此时平均至多 $1/\varphi(p^e)\ll1/D$，每个 $p$ 至多一个幂。用 $\sum_{p\mid M}\log p\le L$，对 $d$ 求和即得。若 $M$ 的每个素数幂因子均小于 $M/(2\max\mathcal B)$，有限 Euler 项也消失，平凡零点与特征无关且 $\mathbb E^-\chi(d)=0$，此时配对项精确为零（空盒直接为零）。

## 5. GRH 下只需低高度的异编号扭转对

只在本节令 $s=1/2+i\tau$，在单个模数 $M$ 假定导子整除 $M$ 的本原奇特征满足 GRH。写

$$
A_\chi(t)=\sum_{d\in\mathcal B}\chi(d)d^{-1/2-it},\qquad
 \mathcal Z^{\rm off}_F(T)=\mathbb E^-
 \sum_{\substack{j\ne k\\|\tau_j|,|\tau_k|\le T}}
 M^{i(\tau_j-\tau_k)}
 A_\chi(\tau_j)\widetilde F(1/2+i\tau_j)
 \overline{\widetilde G(1/2+i\tau_k)} .
$$

每对均来自同一 $\chi^*$。对任意固定 $\epsilon,N>0$，

$$
\boxed{\quad \frac{N_F}{T_E}
   =-\frac{\Re\mathcal Z_F^{\rm off}(L^\epsilon)}{B_E}
          +O_{F,G}(1/L)+O_{F,G,\epsilon,N}(L^{-N}).\quad} \tag{7}
$$

在 $O(1/L)$ 项用 $L^2T_E/(2M)=B_E(1+O(1/L))$，由逐 $d$ 的素数定理直接得。保留 $W_F$ 时 (5)、(6) 和截断只损任意固定对数精度。

**为何高度可低至任意固定对数幂。** 对固定实 $t$，(1) 给

$$
\mathbb E^- |A_\chi(t)|^2=\sum_{d\in\mathcal B}1/d\ll1/L,\qquad
 \mathbb E^- |A'_\chi(t)|^2\ll L .
$$

进一步对 $D^{it} A_\chi(t)$ 求导，此时只乘 $\log(D/d)=O(1)$，导数均方也 $\ll1/L$。因此在任意单位段 $J$，$\mathbb E^-\sup_{t\in J}|A_\chi(t)|\ll 1/\sqrt L$，由端点值加导数绝对值积分即可。每个单位段内每个特征有 $O(\log(M(2+|t|)))$ 个零点。两个 Mellin 权任意次衰减，用上述上确界处理随特征移动的点，双和任一尾 $\ll_{F,G,R} L^{3/2}(1+T)^{-R}$，$R$ 任取。先用高度截断保留全部编号，再删去相同编号，或从全部异编号直接截断，均可。单用 $|A_\chi|\le\sum d^{-1/2}$ 会损失幂次。这个估计没有减少必须平均的特征数。

**无需 GRH 的有限高度选择。** 对第 6 节的固定平台，可用[相位组的快衰减权](PHASE-ZERO-PROJECTION.md)。在 $\log x$ 上构造，阶跃导数正比于 $\exp(-t^{-a}-(1-t)^{-a})$ 于 $0<t<1$，区间外为零，固定正整数 $a$。在 $t>0$ 用半径 $c_a t$ 的 Cauchy 圆得 $e^{-t^{-a}}$ 的 $k$ 阶导数界 $k!(c_a t)^{-k}\exp(-t^{-a}/2)$。取上确界并用乘积公式给 $C_a^{k+1}(k!)^{1+1/a}$。对 $x^\sigma$ 在对数坐标上同理，$0\le\sigma\le1$。故分部积分后取 $k\asymp_a|\tau|^{a/(a+1)}$、常数足够小，有 Mellin 衰减 $\ll\exp(-c|\tau|^{a/(a+1)})$。取任意固定 $\epsilon>0,\ a>1/\epsilon$。将 (5) 的两边零点保留实际实部，截到 $T=L^{1+\epsilon}$，由逐段计数和粗界 $\sum d^{-1/2}\ll M^{1/4}$，误差至多 $M^{O(1)}\exp(-c' T^{a/(a+1)})$，足付任意幂次。函数方程配对的两端同高，(6) 的尾也同样小。这里不能把两边都直接写成纯相位。另见衍射方向的[带滤波短截断](../research-diffraction/ZERO-FILTER.md)，其长列均方结论不自动包含 $d$ 随零点变化的扭转。

## 6. 额外关联假设与四段偏差

例如选固定 $F$ 在 $[.605,.695]$ 上为 1，取相应 $G$。以下为**额外假设**，尚无逐点证明，

$$
-\Re\mathcal Z_F^{\rm off}(L^\epsilon)\ge .74 B_E. \tag{8}
$$

由 (7) 得 $N_\square\ge N_F\ge(.74-o(1))T_E$。因 $H_\square\ge N_\square,\ T_H/T_E=1+\log(13/12)+o(1)$，[四段篇式 (1a)](CROSS-PAIR-STRIPS.md)给

$$
D_{E,4}/T_E\le1.09721-.74+o(1)<.38,\qquad
 D_{H,4}/T_H\le1.09721-\frac{.74}{1+\log(13/12)}+o(1)<.42 .
$$

这里两个结论用同一正供给各推一次。只求窄盒半份供给时，(8) 的常数改为任一固定 $>.5$ 即可。用未截断的 $\mathcal Z_F-\mathcal I_F$ 和函数方程编号，(5)、(6) 也给无 GRH 版本的条件归约。对几乎所有目标，由[原平均度数](CROSS-PAIR-LOCALIZATION.md)分部求和得 $N_F/T_E=10\int F+o(1)\ge.9+o(1)$，例外 $O_B(X/\log^B X)$。故未截断条件在这些目标上无条件成立，短截断还需所述 GRH。

**区别。** 本文只对 $c$ 和 $n$ 使用显式公式，将 $ab'$ 保留为扭转多项式。故不必先求四重零点相关，却仍需控制随 $\chi,\tau_j$ 改变的系数 $A_\chi(\tau_j)$。普通的归一化间距统计、跨不同 $L$ 函数配对以及预印本固定对称权的无扭转 PC 都没有在此给出 (8)。事实上将 $A_\chi$ 换成常数 1 并保留本文这对不重叠的权，(1) 反射出来的是两素数计数。若只保留一个向量的范数和对角，改变另一向量的相位即可改变混合实部，这只是线性代数层面的信息限制。本文没有证明算术猜想之间的逻辑独立性。
