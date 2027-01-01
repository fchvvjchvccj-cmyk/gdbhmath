# 哪些 Frobenius 权重能由多项式根数精确实现

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-s)　·　[双边大筛与稀疏算术](../contents/2027-01-01.md#area-5)

2027-01-01 · [读数总篇](SPARSE-ARITHMETIC-PROFILES.md) · [从多项式算强度](SPARSE-ARITHMETIC-FROBENIUS.md) · [首迹](SPARSE-ARITHMETIC-TRACES.md) · [非整数权重的另一种实现](SPARSE-ARITHMETIC-CODING.md)

## 1　一个带有限终点的反问题

已知有限伽罗瓦扩张 $E/\mathbb Q$、$G=\operatorname{Gal}(E/\mathbb Q)$ 及非负整数值类函数 $w$。希望对几乎所有素数，先看 $p\bmod m$，再用一个整系数多项式读取 $n\bmod p$。要求

$$
\#\{x\bmod p:F_a(x)\equiv0\bmod p\}
            =w(\mathrm{Frob}_p),\qquad a=p\bmod m .                    \tag{R1}
$$

模数和各单位类上的多项式都预先固定。允许 $F_a=1$，忽略有限多个素数。分裂域、次数及系数不限。不允许先查询 $\mathrm{Frob}_p$ 再挑多项式，那样任意有界整数表都能用若干一次式实现。

本篇给出纸面判据。它把**未知的全部模数、任意辅助分裂域、任意次数**缩成有限组非负整数线性方程，还能给出构造。它适用于多张权重表的互斥实现。下面的结论没有用到算术张量曲线。

设 $F$ 为 $E^{[G,G]}$ 的导子，即其嵌入分圆域所需的最小模数。可取 $F=1$，否则 $F$ 不会恰被 2 整除一次。令

$$
B=\max(1,\max_g w(g)),\qquad
     M=F\prod_{\ell\mid F}\ell^{\lfloor\log_\ell B\rfloor},
                 \qquad\ell\ \text{只取素数}.                         \tag{R2}
$$

记 $m$ 可行表示存在 (R1)。则

$$
\boxed{\quad m\ \text{可行}\quad\Longleftrightarrow\quad
                   \gcd(m,M)\ \text{可行}.\quad}                       \tag{R3}
$$

故存在任意解等价于 $M$ 本身可行，所有按整除关系极小的模数都在 $M$ 的约数中。不能一般地只测 $F$，第 5 节有导子 24、必须用 16 的例子。

**固定 $m$ 的检验。** 置 $A_m=(\mathbb Z/m\mathbb Z)^\times$，$H_m=\operatorname{Gal}(E\mathbb Q(\zeta_m)/\mathbb Q)$，用限制相容的 $(g,a)\in G\times A_m$ 表示元素。对 $H_m$ 的子群取共轭类代表 $J$，计算

$$
b_J(g,a)=\#\{xJ\in H_m/J:(g,a)xJ=xJ\}.
$$

对每个 $a$ 分别求解

$$
\boxed{\quad\sum_J c_{a,J} b_J(g,a)=w(g)
        \quad\text{对所有与 }a\text{ 相容的 }g,\qquad
                c_{a,J}\in\mathbb Z_{\ge0}.\quad}                    \tag{R4}
$$

每个 $a$ 都有解是充要条件。删去在这一组行上全零的列后，$c_{a,J}\le B$。因而连穷举也有明确终点。若要最低次数，以 $\sum_J[H_m:J]c_{a,J}$ 为目标逐类最小化即可。只给群的抽象乘法表还不够，输入须包含导子和相应的阿贝尔商限制映射。

## 2　为何可以排除任意远的辅助分裂域

[多项式的根数等于 Frobenius 固定点数](https://www.college-de-france.fr/media/jean-pierre-serre/UPL9140953003901187132_14___Lectures_on_N_X.pdf#page=36)。[有限群集合分解为陪集轨道](https://ncatlab.org/nlab/files/tomDieckRepresentationTheory.pdf#page=86)也属经典事实。难点在于 (R1) 只在一个同余类上限制 $F_a$，不能从某个元素处的等号直接断定整个核都逐点固定所有根。

设已有 $F_a$，取无重因子的部分。把其分裂域并入上述复合域，所得群为 $\widetilde H$，到 $H_m$ 的核为 $N$。根集为 $X$。由 [Chebotarev 定理](https://arxiv.org/abs/1803.02823)，每个 $(g,a)$ 的**每个提升**都固定恰好 $w(g)$ 个点。于是对任意提升 $h$，

$$
w(g)=\frac1{|N|}\sum_{u\in N}\#X^{hu}
          =\operatorname{tr}\left(h\ \middle|\ \mathbb C[X]^N\right)
          =\#(N\backslash X)^{(g,a)} .                               \tag{R5}
$$

中间是平均投影，最后用 $N$ 的轨道和作基。$N\backslash X$ 是真正的 $H_m$ 集合，大小不超过 $|X|$。分解为传递轨道就得到 (R4)，而且平均过程中没有引入分数系数。只在相容的行上相等已足够。

反向，对每个 $J$ 取复合域中 $J$ 的不动域的本原元。其最小多项式的根是 $H_m/J$。将所需副本平移后相乘，避开重根，清分母，即可实现 (R4)。可令所有根非零，故素数样本中的单位根数也相同。构造的次数等于目标函数值，结合 (R5) 就证明了次数最小化的断言。

还有两个有用的选择。

* 有限张表同时实现时，各表独立求解，在所有副本间避开公共根。删去有限多个结式素因子后，同一 $p$ 的余数实现互斥标记。若同一类上允许读多个多项式整除的布尔组合且无命中时跳过，按不同不可约因子分解，除有限个素数外一次只会命中一个不同因子，仍回到 (R1)。
* 要同时用于许多整数平移时，可用有理数平移使不同副本间任意两根之差都不是整数。每个已选根和待选根只排除至多一个模 $\mathbb Z$ 的有理平移类。同一不可约多项式的两根不可能相差一个非零有理数，因为循环作用某个把一根送到另一根的群元素会不断加上该差。最后清分母不改变根。这样满足[平移时的结式条件](SPARSE-ARITHMETIC-FROBENIUS.md)。

## 3　为何未知模数只需查到 (R2)

[Kronecker–Weber 定理](https://kskedlaya.org/cft/sec_kronweb.html)给出 $F$ 的存在。分圆域交等于最大公因数对应的分圆域，可由复合域为最小公倍数对应的域和次数公式得到。因此

$$
E\cap\mathbb Q(\zeta_m)
      \subseteq\mathbb Q(\zeta_{\gcd(m,F)}).
$$

这也说明任何容纳最大阿贝尔子域的分圆模数都是 $F$ 的倍数。参见[导子与分圆子域](https://math.mit.edu/classes/18.785/2017fa/LectureNotes20.pdf#page=1)。

**先去掉新素数。** 把 $m$ 拆成只含 $F$ 的素因子的部分 $m_0$ 和与 $F$ 互素的部分 $m_1$。由上面的交域关系，
$H_m=H_{m_0}\times A_{m_1}$。对于每个 $a_0$ 只取 $a=(a_0,1)$ 的解，把对应集合限制到 $H_{m_0}\times\{1\}$，即得模 $m_0$ 的解。

**再限制每个素数的指数。** 写 $H=H_{m_0}$，$U=\ker(H\to G)$。它在直积表示中是 $\{1\}\times A_{m_0}$ 的子群，因而在 $H$ 中居中。固定一个单位类及其 (R4) 的解，只保留在相应行上有贡献的传递集合 $H/J$。$U$ 在这个集合上每条轨道的长度均为

$$
t=[U:U\cap J].
$$

任一元素的固定点集都是 $U$ 轨道的并。选一条这一列为正的行，因所有系数非负，立刻得到 $t\le B$。**这是有限截断的关键。** 若允许两个多项式的根数相减，正项本身没有这个界。

对 $\ell\mid F$，记 $e=v_\ell(m_0)$，$b=v_\ell(F)$。只需处理 $e>b$。在 $\ell$ 分量上取 $1+\ell^b\mathbb Z\bmod\ell^e$，其他分量取 1，$G$ 分量也取 1。这是 $U$ 的一个 $\ell$ 子群。它在 $U/(U\cap J)$ 中的像阶至多 $\ell^{\lfloor\log_\ell B\rfloor}$，故其次方 $\ell^{\lfloor\log_\ell B\rfloor}$ 后的全部元素都平凡作用。对于奇 $\ell$ 有 $b\ge1$，对 $\ell=2$ 有 $b\ge2$。这时 $1+\ell^b$ 模 $\ell^e$ 的阶是 $\ell^{e-b}$，因为二项式展开给

$$
v_\ell((1+\ell^b)^{\ell^j}-1)=b+j .
$$

所以这一步恰好消掉了在该分量上模 $\ell^{b+\lfloor\log_\ell B\rfloor}$ 为 1 的更深子群，超过 $e$ 时理解为平凡子群。

合并各分量，$H_{m_0}\to H_{\gcd(m,M)}$ 的整个核在每个保留的轨道上都平凡作用。相容性只看与 $F$ 的公因数，截去这些高次幂没有改变它。给定低模单位类任选一个高模提升，取其解降到商群即可。反向只需让更细的单位类沿用原多项式。这证明 (R3)。

## 4　任意奇素数次数和任意偶矩的精确实现

固定奇素数 $\ell$、正整数 $r$。令 $E$ 为 $X^\ell-2$ 的分裂域，$h(g)$ 为 $g$ 在这 $\ell$ 个根上的不动点数，$\chi(g)=h(g)-1$。取 $w(g)=|\chi(g)|^{2r}$。则有更明确的分类

$$
\boxed{\qquad m\text{ 可行}\quad\Longleftrightarrow\quad \ell\mid m .
                                                        \qquad}       \tag{R6}
$$

**群与权重。** 令 $\alpha=2^{1/\ell}$。由 Eisenstein 及 $\ell$ 与 $\ell-1$ 互素，$E=\mathbb Q(\alpha,\zeta_\ell)$ 的次数为 $\ell(\ell-1)$。在根 $\alpha\zeta_\ell^j$ 的下标上，$G$ 恰为全部仿射变换 $j\mapsto uj+v$。平移子群 $N$ 是交换子群，因为与一个 $u\ne1$ 的伸缩作交换子可得到每个平移。$E^N=\mathbb Q(\zeta_\ell)$。

| 元素 | 个数 | $h$ | $w$ |
|---|---:|---:|---:|
| 恒等 | $1$ | $\ell$ | $(\ell-1)^{2r}$ |
| 非恒等平移 | $\ell-1$ | $0$ | $1$ |
| $u\ne1$ | $\ell(\ell-2)$ | $1$ | $0$ |

**必要性。** 若 $\ell\nmid m$，则 $E\cap\mathbb Q(\zeta_m)=\mathbb Q$。取单位类 $a=1$，按 (R4) 把集合限制到 $G\times\{1\}$，于是 $w$ 必为一个 $G$ 集合的固定点数。因 $N$ 之外都为零，每个稳定子都包含在 $N$ 中。$N$ 的阶为素数，故轨道只能是正则轨道或 $G/N$。一个非恒等平移在每个轨道上的不动点数只能是 0 或 $\ell-1$，总数不可能是 1。这也排除了把无同余筛的多项式次数任意增大的办法。

**充分性及最低次数。** 只取 $p\equiv1\bmod\ell$，其余类跳过。在此类取

$$
k=\frac{(\ell-1)^{2r}-1}{\ell},\qquad
     F_{\ell,r}(X)=(X+1)\prod_{b=1}^k(X^\ell-2b^\ell).              \tag{R7}
$$

$k$ 是正整数。每个因子的根集是原根集乘 $b$。除有限个坏素数外各因子根互异，根数为 $1+k h$。这一类中 $h=0$ 或 $\ell$，代入正好是 $w$。在 $p\not\equiv1\bmod\ell$ 处 $w=0$。次数为 $(\ell-1)^{2r}$，已达完全分裂素数所要求的下界。任意两个不同根之差还都不可能为整数。若 $b\alpha\zeta_\ell^i-c\alpha\zeta_\ell^j$ 为非零有理数，则 $\alpha\in\mathbb Q(\zeta_\ell)$，矛盾。与 $-1$ 的差同理。

**这确实连接了自守首迹。** 非平凡平移特征在伸缩群作用下有 $\ell-1$ 个不同的共轭。诱导到 $G$ 后，特征标在 $N$ 上是全部非平凡平移特征之和，在 $N$ 外为零，正好为 $\chi$。由类域论和平移子群对应的有限阶 Hecke 角色，再用[循环自守诱导定理，Harris 讲义第 1–2 页](https://webusers.imj-prg.fr/~michael.harris/SatoTate/notes/Monomialreps.pdf#page=1)，得到 $\mathbb Q$ 上秩 $\ell-1$ 的酉尖点表示。因有限阶角色在正实连通分量上平凡，其诱导的中心角色在正实标量上平凡。好素数的首迹是 $\chi(\mathrm{Frob}_p)$。该解释依赖现成的诱导定理。根数恒等和以下强度仅用有限群计算和 Chebotarev。

由上表，整数上的 (R7) 精确实现 $|T_p|^{2r}/p$，素数上的概率改用 $p-1$，强度均为

$$
\rho_{\ell,r}=\frac{(\ell-1)^{2r}+\ell-1}{\ell(\ell-1)}.     \tag{R8}
$$

例如 $\ell=3,r=1$ 时只须在 $p\equiv1\bmod3$ 读 $p\mid(n+1)(n^3-2)$。$r=2$ 时用 5 个三次因子，强度从 1 变成 3。由[首迹应用 (A9)](SPARSE-ARITHMETIC-TRACES.md)，在这批实际素因子上计算 $E_2$，主峰分别为 $K_1\log L/L$ 和 $3K_2\log L/L^3$，$K_r$ 要按各自略去的坏素数和概率重算。对 $H$ 个平移同时使用 (R7)，由[多项式窗口](SPARSE-ARITHMETIC-FROBENIUS.md)，集中指数是 $H\rho_{\ell,r}$。这里 $\ell,r$ 固定。

**更一般的必要条件。** 若 $N=[G,G]$ 阿贝尔，$w$ 在 $N$ 外为零且在 $N$ 内某点 $n_0$ 的值为 1，则可行必有 $E^N\subseteq\mathbb Q(\zeta_m)$。取 (R4) 中 $a=1$ 的集合，限制到 $G_0=\operatorname{Gal}(E/E\cap\mathbb Q(\zeta_m))$。只有一个点受 $n_0$ 固定，$N$ 可交换，故整个 $N$ 固定这个点。其稳定子又包含在 $N$ 内。若 $G_0$ 更大，则整个 $G_0$ 轨道都被正规子群 $N$ 固定，矛盾。若另有 $G$ 集合在 $N$ 上的固定点数为 $w|_N$，此必要条件也充分，只在对 $E^N$ 限制平凡的同余类上使用该集合的多项式即可。

## 5　为什么不能把 (R2) 直接改成阿贝尔导子

这里有一个可以手算也可以穷举的反例。用 $D_4$ 表示正方形的八元对称群。令

$$
\alpha=3^{1/4},\quad E_0=\mathbb Q(i,\alpha),\quad
    K=\mathbb Q(\zeta_{16})^+ .
$$

第一域的群是 $D_4=\langle u,s\rangle$，$u$ 将 $\alpha$ 送至 $i\alpha$ 且固定 $i$，$s$ 是复共轭。确实 $\mathbb Q(\alpha)$ 是实四次域，添 $i$ 后有八个自同构。其最大阿贝尔子域为 $\mathbb Q(i,\sqrt3)=\mathbb Q(\zeta_{12})$。第二域是循环四次域，取 $\tau$ 为指数 5 的作用，其唯一二次子域为 $\mathbb Q(\sqrt2)$。前一域的三个二次子域都不是它，故两域相交于 $\mathbb Q$。

令 $E$ 为 $E_0K$ 中 $\langle(u^2,\tau^2)\rangle$ 的不动域。则

$$
G=(D_4\times\langle\tau\rangle)/\langle(u^2,\tau^2)\rangle,
       \qquad z=[(1,\tau)],\qquad w=4\mathbf1_{\{z\}} .
$$

这里 $|G|=16$，$z$ 是四阶中心元，$[G,G]=\langle z^2\rangle$。最大阿贝尔子域是 $\mathbb Q(\zeta_{12},\sqrt2)=\mathbb Q(\zeta_{24})$，导子 $F=24$。在该域上 $z$ 的作用为指数 $13\bmod24$，固定 $\zeta_{12}$，反转 $\sqrt2$。

**全部可行模数恰为 16 的倍数。** 若 $16\nmid m$，取 $a\equiv5$ 模 $m$ 的 2 幂部分，奇数部分取 1。该元素的平方为 1。因 $E\cap\mathbb Q(\zeta_m)\subseteq\mathbb Q(\zeta_{\gcd(24,m)})$，$z$ 和 $z^{-1}$ 都与 $a$ 相容。$H_m$ 中的 $(z,a)$ 和 $(z^{-1},a)$ 互逆，任何置换的固定点集和其逆的固定点集相同，故 (R4) 不可能取到 4 和 0。特别地，单用导子 24 不可行。

模 16 时只需下表，其余单位类均用常数 1。

| $p\bmod16$ | $F_a(X)$ | 所需的 $\mathrm{Frob}_p$ 在 $E_0$ 上的作用 |
|---|---|---|
| 5 | $X^4-3$ | $1$ |
| 13 | $X^4-12$ | $u^2$ |

两行都有 $p\equiv1\bmod4$，故 Frobenius 固定 $i$，每组四个根要么全固定，要么全不固定。在 $K$ 上两行分别为 $\tau,\tau^3$。第二行用到 $\alpha\sqrt2$ 是 $X^4-12$ 的根，且 $p\equiv5\bmod8$ 使 $\sqrt2$ 变号。故分别恰在 $(1,\tau)$ 和 $(u^2,\tau^3)$ 时给四个根，它们在 $G$ 中同为 $z$。其他单位类不可能落在 $z$，因为 $z$ 固定 $i$ 并反转 $\sqrt2$。这是双向验证。

这个例子的强度是 $4/16=1/4$。对 $p>3$，每个余数类上的多项式都可直接用来判定 $n$ 的整除性。它说明仅知道每个共轭类在阿贝尔商上落在哪一类，尚不足以反推所需的最小模数。

## 6　同一分裂域上的全部权重共用一个模数

(R2) 对小权重有用。还有一个完全不依赖 $B$ 的第二截断。记 $\exp G$ 为群中元素阶的最小公倍数。对每个素数 $p\mid F$，令

$$
\begin{aligned}
  b_p&=v_p(F),\qquad \lambda_p=\begin{cases}1&p>2,\\2&p=2,\end{cases}\\
  s_p&=\max\left(\{v_p(\exp G)\}\cup
                      \{v_p(q-1):q\mid F,\ q\ne p,\ q\text{ 素}\}\right),\\
  c_p&=\begin{cases}
       b_p& b_p=\lambda_p,\\
       b_p+2\max(s_p-1,0)& b_p>\lambda_p ,
       \end{cases}
       \qquad M_G=\prod_{p\mid F}p^{c_p}.
 \end{aligned}
$$

则对**所有非负整数值类函数**，同时成立

$$
\boxed{\quad m\text{ 可行}\quad\Longleftrightarrow\quad
         \gcd(m,M_G)\text{ 可行}\quad\Longleftrightarrow\quad
         \gcd(m,M_G,M)\text{ 可行}.\quad}                             \tag{R9}
$$

特别地，$F$ 在每个奇素数处指数至多 1、在 2 处指数至多 2 时，根本不必测试 $F$ 以外的模数。此处有第三节所用的非负整数条件。下面给一个无需估计 $w$ 的证明。

**拆出一个循环分量。** 先如第 3 节删去 $F$ 之外的素数。固定 $p$，略去各记号的下标，设当前模数的 $p$ 指数为 $e>c$。在 $A_{p^e}$ 中拆出

$$
P=1+p^\lambda\mathbb Z\bmod p^e .
$$

它是循环群，补因子在奇素数时是阶 $p-1$ 的单位根群，在 $p=2$ 时取 $\{\pm1\}$。这一分解在降低 $e$ 到 $c$ 时相容。奇素数的补因子也可从模 $p$ 的每个非零类唯一提升 $X^{p-1}=1$ 得出。将 $H_m$ 写为 $R\times P$ 的子群，$R$ 取 $G$、这个补因子和所有其他素数的单位群的直积。$v_p(\exp R)\le s$。这是上界，当前模数可以缺少 $F$ 中的某些素数。其他素数的高次幂不会增加这一上界。

对 $b\le j\le e$，用 $K_j$ 表示 $R$ 分量为单位元、$P$ 分量模 $p^j$ 为 1 的子群。它在 $H_m$ 中居中，且 $K_c$ 正是降模的核。若 $u\in P$ 非平凡，写 $d=v_p(u-1)<e$。只要某个 $J$ 中含有 $P$ 分量为 $u$ 的元素，把它提升到 $p^{s-v_p(\exp R)}\exp R$ 次幂，就得到纯 $P$ 元素，其生成的子群是深度 $\min(e,d+s)$ 处的全部主单位。这里使用第 3 节的二项式计算。因此只要 $d+s\le j$ 且 $j\ge b$，就有 $K_j\subseteq J$。

**逐个低模单位类构造。** 低模数指把 $p^e$ 换成 $p^c$ 后的模数，其他分量不变。令 $c_0=b+\max(s-1,0)$，当 $b=\lambda$ 时改取 $c_0=b$。固定低模单位类，记它的主单位分量为 $u_0$。

1. 若 $u_0\not\equiv1\bmod p^{c_0}$，取该类任意高模提升。这种情况只有 $b>\lambda$ 才可能。对于高模解中有贡献的每个 $H_m/J$，某个元素经共轭落入 $J$。共轭不改变主单位分量，其深度 $d<c_0$，所以 $d+s\le c$。故 $K_c\subseteq J$，直接降模即可。
2. 若 $u_0\equiv1\bmod p^{c_0}$，改用**主单位分量恰好为 1** 的高模类，其余分量照旧。它未必提升了指定的低模类，但与原来相容的 $g$ 完全相同，因为相容性只用到 $b$。对这一高模类的每个轨道分别处理。
   * 若 $J$ 中有主单位分量深度 $<b$ 的元素，则 $b>\lambda$ 且 $K_{c_0}\subseteq J$。这一轨道能降模，同时无法区分低模给定的 $u_0$ 与 1。
   * 否则 $\operatorname{pr}_P(J)\subseteq\operatorname{pr}_P(K_b)$。令 $J_1$ 为 $J$ 中主单位分量恰好为 1 的子群，置 $J'=J_1K_b$。对于主单位分量为 1 的任意 $h$，其共轭类与 $J,J'$ 的交均等于与 $J_1$ 的交。由固定陪集计数，

$$
b_J(h)=\frac{|J'|}{|J|}b_{J'}(h)
            =\frac{|K_b|}{|\operatorname{pr}_P J|}b_{J'}(h).          \tag{R10}
$$

     比值为正整数，不需要假设 $J\subseteq J'$。用这个数目的 $H_m/J'$ 代替原轨道。$K_b$ 在新集合上平凡作用，故降模后在指定 $u_0$ 上给出原先在 1 上的数值。新集合的总点数恰等于原轨道的点数。

每一低模类都有了可行解。逐素数应用上述构造，再结合 (R3) 即得 (R9)。全程都没有增加各单位类中的最大次数。如果求解目标是所有单位类中多项式次数的最大值尽量小，截断也保持这一最优值。

## 7　一个群上的所有可实现规则组成有限生成的加法半群

固定 $E$，只用 $M_G$。将 (R4) 中的 $w(g)$ 也视为未知量，每个共轭类用一个变量，连接所有单位类的等式。得到一组**齐次**整系数线性方程，未知量全部要求非负整数。其解投影到 $w$ 坐标，按 (R9) 正好是允许任意同余模数时的全部权重。

这个集合由有限多张表在逐项加法下生成。确实，方程的全体非零非负整数解在逐坐标偏序下只有有限多个极小元。证明是任一无限向量列在第一坐标上可抽出无限非降子列，再逐坐标抽取，最后任意前后两项可比。对非零解减去一个在它之下的极小解，仍是非负整数解，坐标和严格减小。归纳后投影即可。加法在多项式一侧由错开根集后相乘实现。这里的存在性证明不要求实际枚举整个生成集。

还有一个只需有理线性规划的判断。给定非负整数表 $w$，若允许把所有权重共同乘一个正整数，则**存在某个倍数可以实现**，当且仅当 (R4) 在 $M_G$ 上有非负有理数解。正向由 (R9) 降模后除以倍数，反向清掉全部分母即可。相反，判断原表本身必须保留整数条件。例如第 4 节中无同余筛时的平移点值为 1，已被整数整除性排除。

第 5 节还给出一个即使允许任意模数也不能省去整数条件的例子。取 $w'=\mathbf1_{\{z\}}$。在任何与 $z$ 相容的单位类上，$(z,a)$ 都是 $H_m$ 的中心元。若它在一个传递轨道上有固定点，则整个轨道都固定。要使总数为 1 只能用一个单点轨道，而相同单位类也与 $z^{-1}$ 相容，单点轨道会在该处贡献 1，矛盾。故 $w'$ 不可行，$4w'$ 却可行。

## 8　程序与独立核验

roots.py 中 `modulus_bound` 和 `universal_bound` 分别给出 (R2) 和 (R9)。第 5 节的两个上界为 288 和 96。有限群由元素表和乘法给出。`Group.minimize` 求部分行上的非负整数组合，边的代价是轨道大小。先枚举子群共轭类，再按已覆盖的向量寻找最小总代价。每次只需选能推进首个有缺额坐标的列，因为列相加可交换。合并相同投影时保留最小次数的列。`Group.solve` 按单位类分开求解。返回的子群是构造不动域的依据，程序不代替分裂域、导子和本原元计算。

```python
from tools.sparse_profiles.roots import affine, modulus_bound, universal_bound, quartic

assert modulus_bound(24, 4) == 288
assert universal_bound(24, 4) == 96
s3 = affine(3)
weight = lambda g: (sum((g[0]*i + g[1]) % 3 == i for i in range(3))-1)**2
assert s3.minimize({g: weight(g) for g in s3.elements}) is None
assert s3.solve(lambda g: g[0], weight)[1].degree == 4

h = quartic(16)
sol = h.solve(lambda g: g[3], lambda g: 4*int(g[:3] == (0, 0, 1)))
assert {a for a, plan in sol.items() if plan.degree} == {5, 13}
```

相应程序实际枚举 288 的全部 18 个约数，依次为每个单位类计算最低次数。可行的是 16、32、48、96、144、288，所需最大次数均为 4。另用逐根计数在 $3<p\le5000$ 的 667 个素数上核对第 4、5 节的实现。七组 $(\ell,r)$ 在排除预先指定的坏素数后全数相符，另有独立记录。

Lean 核验中的 `fixed_on_orbits` 用显式双射证明 (R5) 的计数版，`central_prime_power` 证明有贡献的传递集合上中心素数幂作用的截断，`inverse_fixed` 证明互逆作用的不动点条件相同。数域、主单位群的结构、(R9) 和具体例子的整体证明仍属纸面推导。
