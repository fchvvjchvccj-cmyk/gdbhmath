# 局部平方根与立方根能否同时移动

整理　**Le Cao**　·　[首页](../../README.md) · [总索引](../README.md) · [素数分拆、量子方法与筛法](../contents/research-quantum.md)

2026-12-16 · 第二轮 · [第一轮](CROSS-PAIRS.md) · [分区优化](CROSS-PAIR-MESH.md) · [匹配下界](CROSS-PAIR-CYCLES.md) · [容量](CROSS-PAIR-CAPACITY.md) · [逐点解析归约](CROSS-PAIR-BILINEAR.md)

**结论。** 题设的两个误差上界均成立。平方根误差来自每段两个独立的短区间限制，立方根误差来自三个。这个结论对真实端点的任意子集逐个偶数成立。要取得第一笔节省，须保留大素因子出现在哪一段的信息。只让小模数分段而仍用原来的六项，即使把原六项也按行区间报告，仍可能损失一整个对数。以下是纸面证明。

## 1. 局部权与系数

取充分大偶数 $M$，$z=M^{6/25}$，$h=M^{7/25}$，$C=M^{1/3}$，$D=\sqrt M$，$L=\log M$，$U=(M/\varphi(M))M/L^2$。$R$ 是 $[M/2,M)$ 中最小素因子至少为 $z$ 且 $M-q$ 为素数的行。取任意 $\mathcal A\subseteq R$，$P$ 数其中的素数，$\mathcal A=R$ 时即 $G(M)$。分成 $K$ 个连续正长半开区间 $I_j=[A_j,B_j)$，记

$$
a_j=A_j/M,\quad b_j=B_j/M,\quad \delta_j=b_j-a_j,\quad
 \ell_j=\log(b_j/a_j)\asymp\delta_j,\quad
 D_j=\sqrt{B_j},\quad Y_j=A_j/D_j.
$$

立方根阈值 $c_j$ 可取全局的 $C$，或独立地取 $A_j^{1/3}\le c_j\le B_j^{1/3}$。$F_j(d)$ 数 $\mathcal A\cap I_j$ 中的倍数。下文作因子的小写 $p,a,b,c,d'$ 均为素数，$d$ 可为合数。对 $q\in I_j$ 定义

$$
x=\#\{p\mid q:z\le p\le c_j\},\quad
 y=\#\{p\mid q:c_j<p\le D_j\},\quad r=x+y,\quad
 n=\#\{z\le a<b:ab\mid q,\ ab<Y_j\}.
$$

设 $T_j=\sum_{\mathcal A\cap I_j}xy$，$N_j=\sum_{z\le a<b,\ ab<Y_j} F_j(ab)$。得到线性规划的可行系数

$$
\boxed{\quad w_j=1-r+n+xy,\quad
 \mathcal L_j=F_j(1)-\sum_{z\le p\le D_j}F_j(p)+N_j+T_j,\qquad
 \mathcal L_{\mathcal I}=\sum_j\mathcal L_j\le P.\quad} \tag{1}
$$

常数列为 1，单素数列为 $-1$，严格低于 $Y_j$ 的异底双素数列为 1，跨切点列为 1，其余均为零。若提供每行所有素因子的整除列而不提供已聚合的 $xy$，后者等于对 $z\le a\le c_j<b\le D_j$ 的 $F_j(ab)$ 求和。因 $z c_j>D$ 且 $c_jD_j<M/2$，每个实际命中都满足 $D<ab\le q/z<M/z$。模数大于 $M/z$ 的列可省。

## 2. 逐行验证，包括重数

对整段有

$$
D/2\le Y_j<\sqrt{A_j}\le\sqrt q<D_j,\qquad Y_j D_j=A_j\le q.
$$

$z^5>M$，故按重数最多四因子。下表中同一行的不同字母底数互异，$r$ 只数可见底数。三因子行的“同侧”指实际底数全在 $[z,c_j]$ 或全在 $(c_j,D_j]$。末列是精确余量。

| 类型 | 条件或理由 | $\mathbf1_{\mathbb P}-w_j$ |
| --- | --- | ---: |
| 素数 | $r=n=0$ | 0 |
| $a^2$ | $a=\sqrt q<D_j$，不取平方对 | 0 |
| $ab,\ a<b$ | $a\le D_j$，若两者可见则均 $\ge Y_j>c_j$ | $\mathbf1_{b\le D_j}$ |
| $a^3$ | 只有一个底数 | 0 |
| $a^2 b,\ b>D_j$ | $a^2< D_j$ | 0 |
| $a^2 b,\ b\le D_j$ | $a< D_j$，$n=0$ | $\mathbf1_{\rm 同侧}$ |
| $abc,\ a<b<c,\ c>D_j$ | $a,b<D_j/z<c_j$ | $\mathbf1_{ab\ge Y_j}$ |
| $abc,\ a<b<c\le D_j$ | $n=0$ | $2\mathbf1_{\rm 同侧}$ |
| $a^4$ | 无异底对 | 0 |
| $a^3 b$ | 唯一候选为 $ab$ | $1-n$ |
| $a^2 b^2$ | $ab=\sqrt q>Y_j$ | 1 |
| $a^2bc$ | $ab,ac$ 互补，另有 $bc$ | $2-n$ |
| $abcd'$ | 六对按互补分三组 | $3-n$ |

半素数的整个乘积不会进入 $n$ 或 $xy$。三因子全部可见时，两因子的积至少 $q/D_j\ge Y_j$。若跨组，正整数 $x,y$ 之和最多为 3，故 $xy=r-1$，否则 $xy=0$。局部立方根允许三个因子全部在右侧，表中已计入。特别地，若 $\sqrt q<c\le D_j$，另两因子都小于 $c_j$，仍按可见跨组行处理。$c>D_j$ 时才用 $q/c<D_j$。在 $a^2b$ 中 $a$ 一定可见。

四因子全小于 $M/z^3=h<c_j$。一项双因子乘积若严格小于 $Y_j$，互补乘积必严格大于 $D_j$。因此四个不同底数时 $n\le3$，三个底数时 $n\le2$，两底数时 $n\le1$。这也处理了两个乘积都在 $[Y_j,D_j]$ 的情形。$p=D_j$ 算可见，$p=c_j$ 归左，$ab=Y_j$ 不加，包含 $q=A_j$，不包含 $q=B_j$。没有使用端点取整的概率假设。

## 3. 区间容量和两次、三次宽度因子

为直观看清累积误差，先给出比对数幂范围更宽的版本。固定 $0<\eta<6/25$，设每段 $\delta_j\ge M^{-6/25+\eta}$。所有常数可依赖 $\eta$。对素因子均至少为 $z$ 的 $1\le d\le M/z$ 有

$$
F_j(d)\ll_\eta \delta_j U/d. \tag{2}
$$

写 $q=dt$，取 $J=\lfloor M^{\eta/12}\rfloor$。$t$ 的区间长 $\delta_j M/d\ge M^\eta$。在素数 $s\le J$ 上禁用 $0,Md^{-1}\bmod s$ 两类，恰在 $s\mid M$ 时合并。反射素数 $\le J$ 的例外至多 $J$ 个。按[有限筛式 (1)、(2)](../assets/SIEVE-OVERLAP.md)用两个 $\lfloor\sqrt J\rfloor$，得到

$$
F_j(d)\ll_\eta \delta_j U/d+O(J^6+J+1).
$$

$J^6\le M^{\eta/2}$，主界至少 $M^\eta/L^2$。**误差在每个 $(j,d)$ 处先吸收**，之后无须再对整批模数分别加一次相同误差。

对 $Z\ge z/4$、长度 $\ll\delta_j Z$、位置在 $[Z/4,4Z]$ 的素数段，倒数和 $\ll_\eta\delta_j/L$。将短段外扩到同阶长度后，对整数用同一有限筛禁零类，误差也可吸收。另有 $\sum_{z\le p\le M}1/p\ll1$，由二倍分段得到。因而

$$
\sum_{Y_j\le p\le D_j}\frac1p+
 \sum_{\substack{z\le a<b\\Y_j\le ab\le D_j}}\frac1{ab}
 \ll_\eta\delta_j/L . \tag{3}
$$

对双和先固定 $a$，$b$ 的比值范围至多 $D_j/Y_j=e^{\ell_j}$，非空时 $Y_j/a\ge z/2$。这一步不能只用带 $O(1/L)$ 余项的全段 Mertens 公式相减。

**平方根误差。** 暂把含重因子行全数另计。双可见半素数的两个底数均在 $[Y_j,D_j]$。不可见最大因子的三因子行若有损失，必有 $Y_j\le ab<D_j$。四不同底数的每个损失组可分配给较小的互补对，它位于 $[Y_j,\sqrt q]$，不同组取不同对。故由 (2)、(3)，每段至多 $O_\eta(U\delta_j^2/L)$。

**立方根误差。** 若用固定 $C$，全右不可能，全左使三个因子均在 $[C/2,C]$，取两个不同底数用 (2) 即得各段 $O(\delta_j U/L^2)$。局部取 $r_j=c_j^3/M\in[a_j,b_j]$。全左则三个因子均在 $[A_j/c_j^2,c_j]$，全右则均在 $(c_j,B_j/c_j^2)$。两段相对宽度分别由 $\log(r_j/a_j),\log(b_j/r_j)$ 控制。任取两个不同底数，乘积 $\ll M^{2/3}$，用 (2) 后对两个底数各取一次短段倒数和。每段得到 $O_\eta(U\delta_j^3/L^2)$，即使切点极贴端点也可按全宽外扩。这里用来证明上界的 $F_j(ab)$ 不要求作为输入读出。

**重因子。** 所有段合起来，每行余量至多 3，出现重因子必有 $p^2\mid q,\ z\le p\le D$。对 $p^2\le M/z$ 用全段容量，$\sum_{p\ge z}p^{-2}\ll1/(zL)$。$p^2>M/z$ 时只可能有 $q=p^2$，至多 $D$ 行，也可吸收。故总费用 $O(U/(zL))$。这项合并上界和[信息方向的 $J$](../assets/CROSS-CUBE-SIEVE.md)定义不同，包含局部边界上的重因子行。

综上，对每个充分大偶数和每个 $\mathcal A\subseteq R$ 有

$$
\boxed{\displaystyle
 0\le P-\mathcal L_{\mathcal I}\ll_\eta U
 \left(\frac{\sum_j\delta_j^2}{L}
 +\begin{cases}L^{-2}&c_j=C,\\
 L^{-2}\sum_j\delta_j^3 & c_j^3\in[A_j,B_j]\end{cases}
 +\frac1{zL}\right).} \tag{4}
$$

等分时 $\sum\delta_j^2=1/(4K)$，$\sum\delta_j^3=1/(8K^2)$。两条猜想都成立，包含任意固定 $A$ 下 $1\le K\le L^A$。固定 $C$ 取 $K\asymp L$ 时达到 $O(U/L^2)$，局部取 $K\asymp L^2$ 时达到 $O(U/L^3)$。立方根改动单独不能消掉第一项。若有更窄的分段，(2) 需另证，不把上述区间长度条件删去。

## 4. 真正需要购买哪些读数

记 $\mathcal L_\times$ 为第一轮固定平方根与固定立方根权，$x_0=\#\{p\mid q:z\le p\le C\}$，$Y=D/2$。定义三个改变量

$$
\begin{aligned}
 P_s&=\sum_j\sum_{D_j<p\le D} F_j(p),&
 P_d&=\sum_j\sum_{\substack{z\le a<b\\Y\le ab<Y_j}}F_j(ab),\\
 Z_s&=\sum_j\sum_{q\in\mathcal A\cap I_j}
 x_0(q)\#\{p\mid q:D_j<p\le D\}.
 \end{aligned}
$$

再令 $Z_c$ 为保持 $D_j$ 时，把 $C$ 换成 $c_j$ 的跨组对数净变化。则

$$
\boxed{\quad
 \mathcal L_{\mathcal I}=\mathcal L_\times+P_s+P_d-Z_s+Z_c,\qquad
 \sum_j T_j=T_{13}+T_{23}-Z_s+Z_c.\quad} \tag{5}
$$

$Z_s$ 只涉及原 $13$ 中大底数在 $(\sqrt{M/2},D]$ 的部分。事实上其余两因子各 $<D/z<h$。移动立方根不改变已有跨组行的权，除非三个因子全部进入全左或全右的情形。故 $Z_c$ 可有符号，非零只在三个因子都与 $C$ 同阶的行，$|Z_c|\ll U/L^2$，而 $Z_s\ll U/L$。取 $c_j=B_j^{1/3}$ 时 $Z_c\ge0$。固定 $C$ 时 $Z_c=0$。只给一个新联合整数，可以选 $\sum_jT_j$ 或 $Z_s-Z_c$，小模数分段一侧仍须付费。

* **按整张表。** 若每段提供全部 $F_j(d),d\le D$，非平凡可能非零的模数只有素数、双素数及平方，每段 $O(D/L)$ 项。费用 $O(KD/L)$ 加一个联合总数。$F(1)$ 已有时不需另读分段行数。
* **按预设区间。** $D_j$ 递增。若 $Y_j$ 也递增，每个 $p$ 的 $P_s$ 只读一个前缀，每个 $ab$ 的 $P_d$ 只读一个后缀。等距、等比和下篇的均分平方根或立方根均满足。任意分区可对每个 $ab$ 合并连续段，最坏仍按 $K$ 计。若 $c_j$ 单调，每对 $a<b$ 的 $a\le c_j<b\le D_j$ 也只需一个区间。于是小模数只须 $O(D/L)$ 个额外区间读数，与 $K$ 无关。全局 $F$ 无法自行拆分。
* **大模数。** 直接展开 $\sum_j T_j$ 的上界为 $M/z$。也可将三因子按重数排 $a\le b\le c$。$b>h$ 读 $d=ab$，留下 $t=q/d\ge b$ 且 $t\le D_j,\ a\le c_j<t$。$b\le h$ 读 $d=ac$，留下 $a\le t\le h$ 且 $c_j<c\le D_j$。两种条件互斥，命中时三底数给 2，两底数给 1，纯幂给零。前者 $d>M^{0.52}$ 且 $d\ll M^{2/3}$，后者 $d>z(M/2)^{1/3}$ 且 $d^2\le qc<M^{3/2}$。余因子 $1<t<z^2$ 的素性由预筛保证。直接按段计每个 $d$ 只用 $O(K)$ 个区间。对单调切点，条件 $t>c_j$ 的段内截断不宜误并成一个区间。若改为原始跨组对直接展开，则上项的单区间性质适用。
* **复用已有 $T$。** 仅求 $Z_s$ 时按 $a\le b<c$ 取 $ac$，$a,b$ 是两小因子，$D_j<c\le D$，以 $t=q/(ac)\ge a$ 区分权 1 或 2。$a< M^{1/4}$ 且 $c\asymp D$，故至多 $O(M^{3/4}/L^2)$ 个模数，每个只需有界个区间。$Z_c$ 则只需在三个底数都与 $C$ 同阶时改用原始对，取两条切线的差。可将求和限制在这两因子均在 $[C/3,3C]$ 且余因子也在同段的行，因其余行净差为零。共 $O(M^{2/3}/L^2)$ 个双因子模数，若切点单调，每个只需有界个区间。这里 $D_j$ 已自动覆盖这三个因子。
* **按传输。** 已给原 $O_1$ 时可只传一个带符号的 $P_s+P_d-Z_s+Z_c$。它的绝对值 $\ll U/L$，量化到 $O(U/(KL))$ 误差只需 $\log_2 K+O(1)$ 位，编码前须有有效的已知范围，也可用第一轮可见的有限误差上界和本篇各段上界计价。生成这一数仍需要同一行上的联合信息。[回路篇](CROSS-PAIR-CYCLES.md)给出相应的最坏比特下界。

若估计 $S,V,N,T$ 四个合并量，分别控制正项高估、负项低估的总和 $e$，严格证书为 $\lceil\widehat S-\widehat V+\widehat N+\widehat T-e\rceil$，可再与零取大。分段读数误差只知绝对值时取系数绝对值加权求和。共用误差应先按 (5) 合并再估。要保持 (4) 的精度，合并后的误差须为相应量级或更小。将预筛展成小素因子集合的容斥后，显式模数 $d$ 还要乘 $e'$，有效 $de'$ 可接近 $M$。

## 5. 一项可截断的平方根修正

原 $O_1$ 已有而新联合查询昂贵时，取 $0\le s\le L/100$，在 $Z_s$ 的选对规则中只保留较小因子 $a\le R_s=M^{1/4}e^{-s}$ 的部分，记为 $Z_s^{\rm read}$。下标 $s$ 在 $Z_s$ 原指平方根，截断参数仅用于本节。其余部分用已有的

$$
Q_s=\sum_{\substack{R_s<a\le b\\ab<D}}(1+\mathbf1_{a<b}) F(ab)
$$

上界。因为 $c>D_j$ 迫使 $ab=q/c<D_j\le D$，包括 $a=b$ 也在 $O_0$ 中。把 (5) 中的 $-Z_s$ 换成 $-Z_s^{\rm read}-Q_s$ 仍逐行安全。$a,b$ 均在 $[M^{1/4}e^{-s},M^{1/4}e^s]$，由两次倒数和及容量有

$$
0\le Q_s\ll U(s+1)^2/L^2 .
$$

还可先固定 $a$，只计 $D/2\le ab<D$，因为原损失必有 $ab=q/c\ge D/2$。这一版记为 $Q_s'$，则 $Q_s'\ll U(s+1)/L^2$。所需新平方根联合模数上界降至 $M^{3/4}e^{-s}$。例如 $K\asymp L$，任意固定 $s$ 保持 $O(U/L^2)$ 的精度。此法节省的是大模数尾部，仍不允许把预筛成本忽略。

## 6. 另一种预算下，跳过平方根误差

若允许小模数各自再读一个以 $d^2$ 为端点的区间，就保留原来的

$$
H=\sum_{d\le D}\mu(d)F(d;[d^2,M)),\qquad
 X_{\mathcal I}=\sum_j\sum_{q\in\mathcal A\cap I_j}
 \#\{a<b:ab\mid q,\ a\le c_j<b\le\sqrt q\}.
$$

则对局部立方根切点有

$$
\boxed{\quad 0\le P-H-X_{\mathcal I}
 \ll_\eta U\left(L^{-2}\sum_j\delta_j^3+(zL)^{-1}\right).\quad} \tag{6}
$$

这在等分 $K\asymp L$ 时给 $O(U/L^4)$。它比公共分段观测多用了随模数变的端点和相应的联合条件，不能替代式 (4) 的成本说明。

证明可从[精确移动立方根恒等式](../assets/CROSS-CUBE-SIEVE.md)出发。与 $q^{1/3}$ 相比，$c_j$ 在两因子和四因子行都不产生跨组对。三因子若有一个在 $\sqrt q$ 以上，余下底数均小于两个切点。其余三因子中非纯幂时，逐行 $q^{1/3}$ 的跨组数恰为不同底数个数减一，$c_j$ 要么给同一个数，要么在全左或全右时给零。纯幂两者均零。故损失非负，且由第 3 节的两个短素数段估计加原重因子项即得。若已知原来的 $J$，再加 $J$ 仍是下界，全左全右的两底数行也用两个不同底数估计，此时可去掉 $(zL)^{-1}$。

对于单调 $c_j$，$a\le c_j<b$ 是连续的段号，和 $q\ge b^2$ 求交仍是一个区间。直接按模数实现时，$H$ 只需 $O(D/L)$ 条非零候选区间，$X_{\mathcal I}$ 可合并成一个整数，逐对展开的上限为 $M/z$。也可先用[原来的选对换序](../assets/CROSS-CUBE-SIEVE.md)读取 $X_*$，再在三个底数均与 $C$ 同阶时作切点差分，差分的模数仅为 $O(M^{2/3})$，全程最大显式模数 $<M^{3/4}$。若进一步允许 $c_j$ 换成逐行 $q^{1/3}$，加上原来的 $J$ 就精确，属于已知结果。公共立方根分段下的精度限制见[回路篇第 6 节](CROSS-PAIR-CYCLES.md)。
