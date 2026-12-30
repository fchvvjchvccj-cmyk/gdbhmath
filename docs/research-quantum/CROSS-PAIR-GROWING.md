# 第六轮 · 不依赖真配对下界的全块失败区间

整理　**Le Cao**　·　[首页](../../README.md) · [总索引](../README.md) · [素数分拆、量子方法与筛法](../contents/research-quantum.md)

2026-12-16 · [模型](CROSS-PAIR-POWER-BLOCKS.md) · [逐块上界](CROSS-PAIR-HYPERBOLA.md) · [入口](CROSS-PAIRS.md)

以下为无条件纸面证明。符号 $H=2^k,\ M=H^2,\ l=\log H$。允许 $c$ 随目标改变。把实际筛限记为 $y=cH$，素因子须**严格大于** $y$。这一范围中合格合数不再限于两个底数。

## 1. 结论

对任意固定 $0<\alpha<2/5$，每个足够大的 $M=4^k$ 同时满足

$$
\boxed{\quad
 0<c\le H^{\alpha-1}\quad\Longrightarrow\quad
    B_j(c)\gg_\alpha H/l\quad(\text{所有 }j),\qquad G_{\min}(M,c)=0 .
 \quad} \tag{1}
$$

于是对每个固定 $\epsilon>0$，充分大时 $c_{\rm crit}(M)>H^{-3/5-\epsilon}=M^{-3/10-\epsilon/2}$，允许右侧阈值集合为空。该结论不能排除任何固定正 $c$ 的渐近正性。若 $cH$ 固定或仅为对数幂，则断言适用。

只构造大端 $q\in J_j$ 的合格合数，要求 $q=rs$，$r$ 为某个略大于 $H^\alpha$ 的素数，$s$ 筛至 $H^\alpha$。若逐个 $r$ 直接按区间长度 $H/r$ 下筛，筛参数超过 2 要求 $1-\alpha>2\alpha$。下面利用不同 $r$ 之间的共同取整误差将 $1/3$ 处的限制推开。计算重叠只需低阶上界。

第 2 节先给直接证明的 $3/8$，第 3 节是对分布水平的通用下筛应用。第 4 节将第 2 节的误差估计替换为先合并频率、再对分数分组的版本，从而得到本篇所述 $2/5$。

## 2. 取整误差的平均，先取 $\alpha<3/8$

固定

$$
\max(\alpha,1/3)<\beta_0<\beta_1<3/8,\qquad
 \max(2\alpha,2/3)<\nu<3/4.
$$

$R\le r<2R$ 在 $[H^{\beta_0},H^{\beta_1}]$ 内，$\mathcal P_R$ 为其中素数。$W$ 是任一大端块，以实半整数端点 $x_1,x_2$ 表示整数集合，$x_i\asymp H^2,\ x_2-x_1=H+O(1)$。定义

$$
A_d=\sum_{r\in\mathcal P_R}\#\{s:rs\in W,\ d\mid s\},\qquad
 X_R=(x_2-x_1)\sum_{r\in\mathcal P_R}1/r.
$$

对某个仅依赖固定参数的 $\eta>0$ 有

$$
\boxed{\quad
 \sum_{d\le H^\nu}|A_d-X_R/d|\ll H^{1-\eta}.
 \quad} \tag{2}
$$

只对 $s$ 的整除性求和，允许 $r\mid d$。此处两列没有互素假设。

**证明。** $d$ 分二倍段 $D\le d<2D$。当 $RD\le H^{1-\xi}$ 时直接按每对 $r,d$ 付 $O(1)$，$\xi>0$ 为稍后选的小常数。其余段在两个端点 $x$ 各用一次 [Erdős–Turán 不等式](https://www.cambridge.org/core/services/aop-cambridge-core/content/view/5F477D0891318DC5B434FC2A7A6E4EA8/S1446788700000860a.pdf)。逐 $d$ 锯齿和绝对值再相加至多

$$
\ll RD/J+\sum_{h\le J}\frac1h\sum_{d\asymp D}
       \left|\sum_{r\in\mathcal P_R}e(hx/(rd))\right|,\quad
 J=\lceil RD H^{2\xi}/H\rceil .
$$

取 $F=h x/(RD)$。在 $d$ 上用 Cauchy 并展开平方，只有 $r$ 仍受素数约束。对 $r\ne r'$ 写 $a=|r-r'|$，在 $d$ 上的相位 $h x(1/r-1/r')/d$ 二阶导数绝对值 $\asymp F a/(R D^2)$。由 [van der Corput 二阶导数界](https://people.math.harvard.edu/~elkies/M229.19/vdc.pdf)，内层 $d$ 和

$$
\ll (F a/R)^{1/2}+D(F a/R)^{-1/2}.
$$

每个距离至多 $O(R)$ 对，另付对角 $O(RD)$。开方得

$$
\sum_{d\asymp D}\left|\sum_{r\in\mathcal P_R}e(hx/(rd))\right|
 \ll RD\left(R^{-1/2}+F^{1/4}D^{-1/2}+F^{-1/4}\right).
$$

这里 $H^{2-\beta_1-\nu}\ll F\ll H^{1+2\xi}$。三项除以 $H$ 后的幂指数分别至多

$$
\beta_1/2+\nu-1,\qquad
 \beta_1+\nu/2-3/4+\xi/2,\qquad
 (5/4)(\beta_1+\nu)-3/2.
$$

第一、三项严格负，第二项因 $\beta_1<3/8,\ \nu<3/4$ 可取足够小 $\xi$ 使其严格负。截断费 $RD/J\le H^{1-2\xi}$。吸收二倍段与调和和的对数后证 (2)。最关键的是先保留同一个 $d$ 内的锯齿符号，外层才取绝对值。

## 3. 下筛、去重和反射损失

令 $y=H^\alpha$。对每个 $R$ 的非负列 $(r,s)$ 用[一维线性筛](https://terrytao.wordpress.com/2015/01/29/254a-supplement-5-the-linear-sieve-and-chens-theorem-optional/)，被筛列为 $s$，每个素数的密度为 $1/p$。取任意固定 $2<\sigma<\nu/\alpha$，筛去所有 $p\le y$，可把筛口取为 $\lfloor y\rfloor+1/2$ 以落实严格端点。所需展开模数 $\le H^\nu$，由 (2) 支付总误差。$f(\sigma)>0$ 及 Mertens 乘积给

$$
\#\{(r,s):rs\in W,\ r\in\mathcal P_R,\ P^-(s)>y\}
      \gg_\alpha X_R/l\gg_\alpha H/l^2 .
$$

这里 $s\gg H^{2-\beta_1}$，不会是 1。用全部互不相交的完整二倍段，有 $\gg_\alpha l$ 段。每个 $q$ 可被计入的不同 $r$ 至多 $2/\beta_0$，由它们的乘积不超过 $H^2$。故不同合格合数至少 $\gg_\alpha H/l$ 个。

还要扣除 $n=M-rs$ 为素数的行。固定 $r$，$s$ 的可选段长 $\ll H/r$。选 $0<\delta<\min(\alpha,(1-\beta_1)/3)$，令 $R_0=H^\delta$。筛去 $p\le R_0$ 上的 $s=0$ 与 $rs=M$ 两个类。$p=2$ 合为一类，其余均为两类，因为 $p<r$ 且 $M$ 为二的幂。反射小素数 $n\le R_0$ 另付 $O(R_0)$ 个不同位置。对余项用[有限双禁类权](CROSS-PAIR-LOCAL-CAPS.md)式 (1)，每个 $r$ 费用

$$
\ll_\delta \frac{H}{r l^2}+R_0^2(1+l)^2.
$$

在全部 $r$ 上，$\sum 1/r=O_\alpha(1)$ 且 $2\delta+\beta_1<1$，故总损失 $O_\alpha(H/l^2)$。即使两端都是合格合数，这里也只数大端的那个整数一次。$n=1$ 无须扣。由[逐块篇式 (4)](CROSS-PAIR-HYPERBOLA.md)，真实配对数 $R_j\ll H/l^2$。所以每个块的有效容量严格超过真实配对数。对更低的筛限用单调性，证 (1)。

## 4. 保留频率间的符号，将指数推进到 $2/5$

若先按 $h$ 取绝对值，第 2 节在 $\beta\to3/8$ 时受限于 $\beta+\nu/2<3/4$。以下保留每个 $d$ 内不同 $h$ 的相位，将 $h/r$ 当作一个既约分数。此步骤需要 $r$ 为素数或另有分数重数界。量子相位方向同期[第 4 节](PHASE-CRITICAL-SIEVE.md)也已得到 $\alpha<2/5$（该篇以 $M$ 为底，写成 $1/5$），分数组合与本节有重合。两篇处理锯齿余项分别用平滑上盖与下文的有限 Fejér 核。

重新选择参数

$$
\max(\alpha,1/3)<\beta_0<\beta_1<2/5,\qquad
 \max(2\alpha,2/3)<\nu<4/5.
$$

故 $\beta_1+2\nu<2,\ \beta_1+3\nu/4<1$。仍用第 2 节的 $R,D$，$r$ 始终是素数。小段 $RD\le H^{1-\xi}$ 如前。其余段取

$$
J=\lceil R D H^{2\xi}/H\rceil,\qquad
 w=D^2 H^{3\xi}/H^2 ,
$$

其中 $\xi>0$ 细小且固定。由上面两条严格不等式和 $\nu<1$ 可令

$$
J<R,\qquad R^2w\ge H^\xi,\qquad Rw=o(1),\qquad
 \beta_1+3\nu/4+3\xi/4<1 .
$$

**先证所需的频率合并界。** 每个端点 $x\asymp H^2$，每个二倍频率段 $1\le K\le J$，任意 $|a_{hr}|\le1$，有

$$
\boxed{\quad
 \sum_{d\asymp D}
  \left|\sum_{\substack{K\le h<2K,\ h\le J\\r\in\mathcal P_R}}
         a_{hr}\,e\left(\frac{x}{d}\frac h r\right)\right|
 \ll D K R\left((R^2 w)^{-1/2}+(H^{3\xi}/D)^{1/4}\right).
 \quad} \tag{3}
$$

负频率同理。系数不能依赖 $d$。所有分数均既约且互异，间距至少 $1/(4R^2)$。将长度 $\ll K/R$ 的分数范围切成宽 $w$ 的格，格数 $O(K/(Rw))$。按格取三角不等式，再同时在 $d$ 和格上用 Cauchy。左边平方至多

$$
\ll \frac{D K}{Rw}
 \sum_{\text{格}}\sum_{d\asymp D}
     \left|\sum_{\lambda=h/r\text{ 在格内}}a_{hr}e(x\lambda/d)\right|^2.
$$

内层对角 $\ll KRD$。非对角固定 $\lambda$，同格另一分数距其 $\Delta>0$。二阶导数估计对 $d$ 给

$$
\ll (x\Delta/D)^{1/2}+D(x\Delta/D)^{-1/2}.
$$

每侧第 $m$ 个邻居距离至少 $m/(4R^2)$，总个数 $O(R^2w)$。第一项直接取 $\Delta\le w$，第二项用 $\sum_{m\le N}m^{-1/2}\le2\sqrt N$。合计每个 $\lambda$ 付

$$
\ll R^2w\left((xw/D)^{1/2}+D(xw/D)^{-1/2}\right)
 \ll R^2w\sqrt{D H^{3\xi}} .
$$

乘 $O(KR)$ 个 $\lambda$，代回开方给 (3)。在这里若对不同频率先取绝对值，就失去了格内不同 $h$ 之间的乘积项和相应的对角节省。

**锯齿逼近不能在这一步直接用逐频率差异度。** 写 $\psi(t)=\{t\}-1/2$，则

$$
\psi(t)=-\sum_{1\le|h|\le J}\frac{e(ht)}{2\pi i h}
          +O\big(\min(1,(J\|t\|)^{-1})\big).
$$

离整数用几何和分部求和，近整数用成对正负频率及 $|\sin(2\pi h t)|\le2\pi h\|t\|$。整数点误差取 1。余项可用一个非负次数至多 $J$ 的三角多项式上盖，每个系数 $\ll\log(2J)/J$。具体地以

$$
F_m(t)=m^{-1}\left|\sum_{j=0}^{m-1} e(jt)\right|^2
$$

记 Fejér 核。取 $C J^{-1}\sum_{m=1,2,4,\ldots\le J}F_m(t)$。选择 $m\asymp\min(J,1/\|t\|)$ 且 $m\|t\|\le1/2$，就有 $F_m(t)\gg m$。傅里叶系数模长上界由每个核的系数至多 1 得到。

对每个 $d$，先对 $r$ 合并锯齿主项，对余项则先加非负上盖。分二倍频率段后每项系数至多 $O(\log(2J)/K)$，可以对主项与上盖的非零频率分别用 (3)。零频率仅付 $O(RD\log(2J)/J)$。于是段总误差至多

$$
\ll l^2\left(RD/J+H^{1-3\xi/2}
                  +H^{\beta_1+3\nu/4+3\xi/4}\right).
$$

每项均有严格幂节省，得到新范围的 (2)。第 3 节的去重、下筛和双禁类上筛只需 $\beta_1<1,\ \nu>2\alpha$，原样适用，证 (1)。实际最大整除乘数 $rd\le H^{\beta_1+\nu}<H^{6/5}$，可以超过单段长度。没有使用逐个 $r$ 的大模数分布。

在 $2/5$ 处，$Rw=o(1)$ 与最后的非对角节省同时趋紧。固定正 $c$ 时 $r,s$ 都在 $H$ 尺度，$H/r$ 为常数，仍不在这套下筛的适用范围。这是上述估计的限制，未主张是实际阈值。
