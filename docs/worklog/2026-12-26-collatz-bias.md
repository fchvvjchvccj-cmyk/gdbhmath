# 考拉兹逆像计数的逐末点二阶界

整理　**Le Cao**　·　[首页](../../README.md) · [总索引](../README.md) · [推导、计算与复核记录](README.md)

*阶段记录。结论以当时的输入、参数和核验范围为限。*

2026-12-26 · [C0015](../conjectures/C0015.md) · [研究台](https://www.goldbach.tech/problems/collatz/?lang=zh&lemma=L-collatz-inverse-sublinear-bias) · [出题说明](https://github.com/Esythium/goldbach-proofs/blob/d85e26421826c4ab355f571fb1e00c24cccb9165/research/proposals/collatz-round3/guides/inverse_extra.md)

题号 `L-collatz-inverse-sublinear-bias`。已获研究台正式验收，结算 239 分。下文给出纸面推导、[Lean 证明结构](#9-lean-证明和续接位置)和[官方验收记录](#11-官方验收)。

## 1. 结论和已核对的起点

令 $T$ 为偶数减半、奇数取 $(3x+1)/2$ 的快捷步，$F(n,k,z)$ 为前 $n$ 个输入恰有 $k$ 个奇数、第 $n$ 步等于 $z$ 的正整数起点数。对 $3\nmid z$，令 $a<b$ 是 $1,\ldots,6$ 中使 $2^i z\bmod9\in\{4,7\}$ 的两个位置，$g(z)=(7-a-b)/2$。逐一检查 $z\bmod9=1,2,4,5,7,8$ 得 $(a,b)=(2,4),(1,3),(2,6),(3,5),(4,6),(1,5)$。

要证明存在绝对常数 $M,C$，使所有 $n\ge Mk,\ k\ge2,\ 3\nmid z$ 满足

$$
\left|\frac{2\cdot3^{k-1}F(n,k,z)}{\binom nk}-1-g(z)\frac kn\right|\le C(k/n)^2. \tag{1}
$$

本地的 PF06 周期分段 适合处理固定周期的端点，但它的误差含周期本身。[剩余类平均](../assets/RESIDUE-TRANSFER-SPECTRUM.md) 的转移矩阵和本题不同。研究台验证索引中 `Conjectures.Collatz.Inverse` 开头的模块有 71 个。实际用到下列已证结果。

* [FourthFibreDecay](https://github.com/CGandGameEngineLearner/goldbach-proofs/blob/main/lean/Conjectures/Collatz/FourthFibreDecay.lean) 的 `FourthLift.tails` 按第一段逆间距分解计数。`FourthLift.indiv` 说明有过奇步的末点与 3 互素。
* [InverseEndpointBias](https://github.com/CGandGameEngineLearner/goldbach-proofs/blob/main/lean/Conjectures/Collatz/InverseEndpointBias.lean) 在 $L\ge4,\ k\le3^{L(L+1)/2},\ n\ge3^{L+4}k$ 时给出 (1)，可取 $C=400$。这里只把它用于一个固定有限深度范围。该文件已经包含了 `MX` 的混合计数递推，不能再简单叠加另一个含有同名声明的 `InverseMixedDifference`。
* [InverseGeometricTest](https://github.com/CGandGameEngineLearner/goldbach-proofs/blob/main/lean/Conjectures/Collatz/InverseGeometricTest.lean) 给出 (1) 的必要条件，[InverseFiniteProbes](https://github.com/CGandGameEngineLearner/goldbach-proofs/blob/main/lean/Conjectures/Collatz/InverseFiniteProbes.lean) 给出加权侧的检验。本证明保留每组的总长，最后直接估计硬截断的系数，不需要逆用必要条件。

核心是让一个固定深度以上的**全部**新频率的贡献可求和。每次处理固定个数的奇位置。两个可独立移动的位置使各分支权重的和至多为 1。第三个位置在适当尺度给出可任意放大的严格扣减。接近零频率时，非主分支短时间内跟随分母固定的非零有理数，这控制了长时间累加的误差。

## 2. 硬截断需要的估计

写 $e(u)=\exp(2\pi i u)$，$\|u\|$ 为到最近整数的距离，角变量取在 $\mathbb R/\mathbb Z$。令 $\Sigma f(n)=\sum_{m<n} f(m)$，$B_k(n,z)=3^k F(n,k,z)$，$B_0(n,z)=1$（$z>0$）。逆读一段 $b$ 步时，先逆用偶支 $b-1$ 次，然后到 $(2^bz-1)/3$。若 $2^b z\equiv1\bmod3$，此数是正奇数。否则没有这条路。故对 $j\ge0$，

$$
B_{j+1}(n,z)=\sum_{b=1}^n (L_b B_j(n-b,\cdot))(z),\qquad
 L_b f(z)=3{\bf1}_{2^bz\equiv1\ (3)} f((2^bz-1)/3).
$$

前面尚有奇步时，落到 3 的倍数会自动给出零。这个卷积与 $\Sigma$ 交换。置 $D_j=B_j-\Sigma B_{j-1}$（$j\ge1$），则 $D_1(n,z)=\sum_{b=1}^n(L_b 1(z)-1)$，且 $D_{j+1}=L*D_j$。记 $d_{j,h}$ 为 $D_j$ 中总间距恰为 $h$ 的部分，即 $D_j(n,z)=\sum_{h\le n}d_{j,h}(z)$。

对 $0<p<1$，定义

$$
A_j(p)=\sum_{h\ge j}p^j(1-p)^{h-j}\sup_{z>0}|d_{j,h}(z)|.
$$

下文证明存在一个固定大整数 $r$，使当 $p$ 充分小时

$$
\sum_{j>r}(j+1) A_j(p)\ll p^2. \tag{2}
$$

所有隐常数允许依赖选定的绝对常数，均与 $p,n,k,z$ 无关。

先看 (2) 为什么够用。取 $p=k/n$，写 $b(m,l)=\binom ml p^l(1-p)^{m-l}$（$m<l$ 时为零）。对任意 $h\le n$ 与 $j\le k$，

$$
b(n-h,k-j)\le(4j+2)b(n,k). \tag{3}
$$

事实上，固定 $k$ 时 $b(m,k)$ 在 $m=n$ 达到最大值，比较相邻两项即可。取 $u=\lfloor j/p\rfloor$，$j$ 是二项分布 $\mathrm{Bin}(u,p)$ 的众数，均值至多 $j$，所以 $b(u,j)\ge 1/(4j+2)$。将两个独立的二项分布相加，得到 $b(n,k)\ge b(n-h+u,k)\ge b(n-h,k-j)b(u,j)$。

于是

$$
|\Sigma^{k-j}D_j(n,z)|\le\sum_{h\le n}\binom{n-h}{k-j}|d_{j,h}(z)|
 \le (4j+2) A_j(p)\binom nk .
$$

又 $B_k=\Sigma^{k-r}B_r+\sum_{j=r+1}^k\Sigma^{k-j}D_j$。固定 $r$，由首节已证定理，对所有 $m\ge2$ 有

$$
\left|\tfrac23 B_r(m,z)-\binom mr-g(z)\binom{m-1}{r-1}\right|
 \le C_r\binom{m-2}{r-2}.
$$

这里用到 $(r/m)^2\binom mr\le2\binom{m-2}{r-2}$。已证定理范围以下的 $r\le m<3^{L+4}r$ 用 $F(m,r,z)\le\binom mr$ 一并放大常数，后一个界由逆间距递推归纳得到。$m<r$ 时三项皆零，负上标的二项式约定为零。逐次求和使三项依次变成 $\binom nk,\binom{n-1}{k-1},\binom{n-2}{k-2}$ 对应的项。结合 (2)、(3) 即得 (1)。$2\le k\le r$ 直接用首节已证定理。只须选择 $M$ 足够大使 $1/M$ 落入 (2) 的有效范围，且 $M\ge 3^{L+4}$，其中一次选定 $L\ge4$ 使 $r\le 3^{L(L+1)/2}$。

## 3. 每次提升 $r$ 层频率

对字符 $e_x(z)=e(xz)$，有

$$
L_b e_x=\sum_{3y=x}e(-y)e_{2^b y}.
$$

等式由三个三次单位根求和得到。$L_b1-1$ 对应 $x=0$ 时只保留 $y\ne0$。连续作用 $r$ 次，按从内到外记间距 $b_1,\ldots,b_r$，总长 $h$。把最终频率写作 $2^h y$，则 $3^r y=x$，相位因子为

$$
e\left(-y\left(3^{r-1}+\sum_{i=0}^{r-2}3^{r-2-i}2^{s_i+1}\right)\right),\qquad
 s_i=b_1+\cdots+b_{i+1}-1.
 \tag{4}
$$

这里 $0\le s_0<\cdots<s_{r-2}\le h-2$。所有频率的分母都是 3 的幂，乘 2 是置换。对固定的间距，每个 $y$ 恰好对应一条提升路径，沿该路径的第 $i$ 个根由 $3^{r-i}2^{b_1+\cdots+b_{i-1}}y$ 给出（$i=1,\ldots,r$）。因此同一总长的各项可在取绝对值之前合并。

用 $Q=3^r$。把频率 $x$ 按 $X=2Qx$ 分组，每组恰有 $Q$ 个频率。新组由 $Q\alpha=X$ 标记，输出组为 $2^h\alpha$。定义

$$
w_h(X,\alpha)=\max_{Q\beta=\alpha}
 \left|\mathbb E_S\, e\left(\beta\sum_{i=0}^{r-2}3^{r-2-i}2^{s_i}\right)\right|,
 \qquad Q\alpha=X .
 \tag{5}
$$

$S$ 是 $\{0,\ldots,h-2\}$ 的均匀 $(r-1)$ 元子集，按升序排列。这里 $\beta=2y$，(4) 的固定相位不影响模。用 $q=1-p$，令

$$
P_h=\binom{h-1}{r-1}p^r q^{h-r}\quad(h\ge r),\qquad
 \mathcal K f(X)=\sum_{h\ge r}P_h\sum_{Q\alpha=X} w_h(X,\alpha) f(2^h\alpha),
 \qquad U_j=\mathcal K^j1 .
 \tag{6}
$$

$P$ 是独立成功概率 $p$ 的试验中第 $r$ 次成功所需的总次数。给定 $h$，前 $h-1$ 位的成功位置正是 (5) 中的 $S$。

说明分组的代价。某一组中每个频率的系数模至多 $a$，固定一组间距的总长 $h$ 并取其条件平均后，新组 $2^h\alpha$ 内的每个系数模至多 $a w_h(X,\alpha)$。因为给定输出频率可反求 $y$ 和输入频率 $x=Qy$，不会在同一输出频率上额外累加 $Q$ 次。再迭代 $m$ 组，对各组总长加几何权，最后对所有输出系数的模求和，至多为 $Qa U_m(X)$。这里先按各组的总长分别取模，因而也控制了先按全部总长合并再取模的结果。

以下固定 $r$ 足够大。记 $t(X)$ 为使 $2^t\|X\|\ge1/4$ 的最小非负整数，$X\ne0$。若 $3^dX=0$，则 $t(X)\le2d$。本证明的主估计为

$$
\sum_{j=0}^N(d+D+rj)U_j(X)\le (d+D)^2,\qquad
 X\ne0,\quad 3^d X=0,\quad N\ge0,\quad D=K/p ,
 \tag{7}
$$

其中 $K$ 是固定大常数。只对非零的三幂分母频率要求 (7)。

## 4. 两个自由位置与各分支的总权

下文 $O_r(\cdot)$ 允许含后来固定的、只与分组有关的巨大常数。取 $H=2\cdot3^{2r}$。区间分割成长度为 $H$ 的完整小段，余下不足 $H$ 的部分另放。还可预先抽出一个长度有固定上界的指定区间，再在两侧分段。一个完整小段若恰含一个选中的位置，就称这个位置可自由移动。固定每段的选中数，各段内的选择彼此独立，且各位置的升序编号所在的段也已确定。

当 $r$ 足够大，没有两个可自由移动位置的概率为 $O_r(h^{-6})$。事实上，把余段及指定区间合在一起，大小有固定上界。其外若只有至多一个单占段，非空完整段数至多 $\lfloor r/2\rfloor$。选出这些段和段内的点，总计 $O_r(h^{\lfloor r/2\rfloor})$ 种，分母为 $\binom{h-1}{r-1}$。小的 $h$ 放大常数即可。

对每个 $\alpha$ 任取 (5) 中一个最大化的 $\beta_\alpha$。一个可自由移动位置 $s_i$ 给出因子

$$
a_i(\alpha)=\frac1H\sum_{s\ \text{在该段内}}e(3^{r-2-i}2^s\beta_\alpha).
$$

有 $\sum_\alpha|a_i(\alpha)|^2\le1$。确实，不同 $\alpha$ 的 $\beta$ 之差为 $c/3^{2r}$ 且 $3^r\nmid c$。乘 $3^{r-2-i}$ 后，既约分母至少为 9。模 $3^l$ 的二幂遍历全部单位，周期为 $2\cdot3^{l-1}$（也可由 $v_3(4^{3^m}-1)=m+1$ 归纳）。在 $l\ge2$ 时单位上的本原加性字符和为零，直接从全和中减去 3 的倍数之和即可。因此这些相位向量在均匀内积下两两正交且长度为 1。对常向量用贝塞尔不等式得所述结论。

对两个独立位置应用柯西不等式，$\sum_\alpha|a_i(\alpha)a_j(\alpha)|\le1$。其余因子只按模至多 1 估计。坏的分段用平凡界 $Q$。先选定各个最大化代表再作条件期望，得到

$$
\sum_{Q\alpha=X} w_h(X,\alpha)\le1+O_r(h^{-6}).
 \tag{8}
$$

若指定区间恰有一个位置，而且该位置对每个可能代表都给出模至多 $1-\delta$ 的因子，那么在相应条件下可把 1 改成 $1-\delta$。此扣减也可依赖于指定区间左侧的成功次数。

在 $X=0$ 时，对每个 $\alpha\ne0$，一个可自由移动位置已经给出零，故非零分支总权为 $O_r(h^{-6})$。对一般 $X$，取有符号代表 $x\in[-1/2,1/2]$，把 $\alpha=x/Q$ 称为主分支。逐项比较 (5) 与 $X=0$，得

$$
\sum_{\alpha\ne x/Q} w_h(X,\alpha)
 \ll_r h^{-6}+2^h\|X\|. \tag{9}
$$

比较时把各个 $\beta$ 同时平移 $x/Q^2$ 即可。一般地，将 $X$ 平移 $\epsilon$，配对对应的 $\alpha,\beta$，权重之差至多 $O_r(\min(1,2^h|\epsilon|))$，对应输出点相距至多 $2^h|\epsilon|$。

同一个分段论证适用于首组的 $r<j_0\le2r$ 次提升。此时 (4) 以 $x=0$ 起步，只保留分母恰为 $3^{j_0}$ 的 $y$，因为第一次取非零根。每个自由位置的相位分母至少为 9。故总长固定为 $h$ 时，每个条件平均系数的模为 $O_r(h^{-6})$。对任何固定 $l\ge7$，第 $l$ 次成功时间 $H_l$ 满足

$$
\mathbb E H_l^{-6}\ll_l p^6,\qquad
 \mathbb E H_l=l/p,\qquad
 \mathbb E H_l^2\ll_l p^{-2}. \tag{10}
$$

第一式可用 $h^{-6}\binom{h-1}{l-1}\ll_l\binom{h-7}{l-7}$ 后求和，后两式来自独立几何变量之和。

现在看 (7) 怎样推出 (2)。每个 $j>r$ 唯一写成 $j=j_0+mr$，其中 $r<j_0\le 2r$。首组后所有 $X=2Qx$ 都非零且 $3^rX=0$。按首组总长平均，其各组系数模上界为 $O_r(p^6)$。用 (6) 和分组估计，

$$
A_{j_0+mr}(p)\ll_r p^6\sum_{3^r X=0,\ X\ne0} U_m(X).
$$

由 (7)，乘 $j+1$ 后对 $m$ 求和至多为 $O_r(p^6(r+D)^2)=O_r(p^4)$，这比 (2) 所需的还小。

## 5. 一个位置能产生多大的扣减

先记下两个初等事实。

1. 对 $Z\sim\mathrm{Bin}(n,p)$，记 $\mu=np,\ \sigma^2=\mu(1-p)\ge1$。均值两侧的区间 $[\mu+\sigma/8,\mu+16\sigma]$ 和 $[\mu-16\sigma,\mu-\sigma/8]$ 各有至少 $c_0=1/100$ 的概率。确实，令 $Y=Z-\mu$。独立展开得 $\mathbb E Y^4\le \sigma^2+3\sigma^4\le4\sigma^4$。由 Hölder 不等式，$\mathbb E|Y|\ge\sigma/2$，所以正负部的期望各至少 $\sigma/4$。在正部扣去 $0\le Y<\sigma/8$ 后用柯西不等式，得 $\Pr(Y\ge\sigma/8)\ge1/64$，再扣去 $1/256$ 的切比雪夫尾界即可。负部同理。二项分布的质量在整数 $i\le\mu$ 的范围内随 $i$ 不减。
2. 给定任意整数 $J$，可取 $J$ 对正整数 $a_j,b_j$ 及正整数 $\ell_j$，使

$$
1/8\le2^{\ell_j}|2^{a_j}/3^{b_j}-1|<1/4,\qquad
 \ell_{j+1}\ge\ell_j+8,\quad \ell_1\ge4 .
$$

取 $\log_2 3$ 的有理逼近，使非零差 $|a-b\log_2 3|$ 任意小，再逐个选取即可。无理性来自 2 和 3 的素因子不同。这里只需有限次抽屉原理。

**扣减引理。** 给定任意大的绝对常数 $A$，可先选整数 $m_0$，再选充分大的 $r$。对所有充分小的 $p$，设

$$
B=\lfloor r/p\rfloor,\qquad U=\lceil m_0/p\rceil .
$$

存在常数 $c>0$ 使

$$
U_1(X)\le 1-cp \quad(t(X)\le B),\qquad
 U_1(X)\le 1-Ap \quad(U\le t(X)\le B). \tag{11}
$$

增大 $r$ 时仍可做到第二式，第一式中的 $c$ 可随 $r$ 变小。

证明第一式。设 $t=t(X)$，$x$ 为有符号代表。把位置 $t,t+1$ 作指定区间。当这两个位置中恰有一个成功且第 $r$ 次成功在区间右侧时，左边若有 $i$ 次成功，移动这一点的两个相位之差（以整圈为 1）为

$$
2^t(x+b)/3^{r+2+i}\pmod1,\qquad b\in\mathbb Z,\quad 0\le i\le r-2 .
$$

理由是所有代表 $\beta$ 均可写成 $(x+b)/3^{2r}$。将相位之差乘以 $3^{r+2+i}$ 后到整数距离至少 $1/4$，故原距离至少 $1/(4\cdot3^{2r})$。两个单位向量的平均模有固定正扣减。所述事件的概率为 $2pq\Pr(\mathrm{Bin}(t,p)\le r-2)$，后一个概率由 $t\le B$ 和事实 1 作用于 $\mathrm{Bin}(B,p)$ 得到统一正下界。分段的坏情形平均只有 $O_r(p^6)$，故 (11) 第一式成立。

第二式需要**与 $r$ 无关**且可任意放大的系数。先选事实 2 中的 $J$，取 $m_0$ 充分大使得当 $\mu\ge m_0/2,\ p\le1/2$ 时

$$
\sigma/8>\max_j b_j+3,\qquad \mu-16\sigma>0.
$$

随后取 $r$ 足够大，特别是 $\sqrt{r/2}/8>m_0+10$。对于 $0\le i\le r-2$，写

$$
q_i=3^{r+2+i},\quad n_i=\lceil\log_2 q_i\rceil,\quad
 v_i=2^{n_i}2^t x/q_i,\qquad 1/4\le|v_i|\le 1.
$$

对每个 $j$，把整数 $s=t+n_i+\ell_j+u$、$|u|\le2$ 作为一组候选位置。若其中有一个满足 $\|2^s x/q_i\|\ge1/64$，记该 $j$ 在 $i$ 处成功。设成功数为 $N_i$。

任意 $i$ 与 $i+b_j$ 都在范围内时，$j$ 至少在两者之一成功。实际上，比较

$$
2^{\ell_j}v_i,\qquad 2^{\ell_j}v_i\,2^{a_j}/3^{b_j}.
$$

两者之差的绝对值在 $[1/32,1/4]$ 内。第一项属于 $i$ 的候选，第二项属于 $i+b_j$ 的候选，因为 $|n_i+a_j-n_{i+b_j}|\le2$。若两项到整数的距离都小于 $1/64$ 即矛盾。

在 $t$ 两侧取固定的大区间 $I=[t-W,t+W]$。$W$ 选到容纳所有候选及其后继，并满足下面对非零剩余类的要求。它仅依赖于已固定的常数。取 $p$ 足够小使 $U>2W$。给定左边有 $i$ 次成功、$I$ 中恰有一次、第 $r$ 次在 $I$ 的右边。对任一代表 $b$，该位置的条件平均模满足

$$
\left|\frac1{|I|}\sum_{s\in I} e(2^s(x+b)/q_i)\right|
 \le 1-\frac{\delta N_i}{|I|},\qquad
 \delta=2-2\cos(\pi/64)>0. \tag{12}
$$

当 $q_i\mid b$ 时，每个成功的 $j$ 取一个候选及其后继。这些对互不重叠，每对相位差到整数距离至少 $1/64$，因而模和至多 $2-\delta$。当 $q_i\nmid b$ 时，左半段 $s\le t$ 中 $2^s b/q_i$ 到整数距离至少 $1/q_i$，加入 $2^s x/q_i$ 后仍至少 $1/(2q_i)$。在这半段取不交相邻对，每对有至少 $2-2\cos(\pi/(2\cdot3^{2r}))$ 的扣减。选 $W$ 足够大使总扣减达到 $\delta J$。这证明了 (12)，且对所有最大化代表同时有效。

令 $Z\sim\mathrm{Bin}(t-W,p)$，此时 $m_0/2\le\mu\le r$。在事实 1 的左区间内，$i+b_j\le\mu-2\le r-2$，且 $\Pr(Z=i+b_j)\ge\Pr(Z=i)$。把相距 $b_j$ 的两个编号配起来，每个编号最多用两次，故

$$
\sum_{i=0}^{r-2}\Pr(Z=i)N_i\ge c_0 J/2 .
$$

对 (8) 的条件估计再乘上 (12) 所给的因子，平均后总扣减至少为

$$
p q^{|I|-1}\delta\sum_{i=0}^{r-2}\Pr(Z=i)N_i-O_r(p^6).
$$

这里 $|I|p q^{|I|-1}$ 是区间内恰有一次成功的概率。对 $i\le r-2$，第 $r$ 次成功自动在区间右侧。$J$ 取到 $\delta c_0J/4>2A$ 即可。由此得到 (11)。

## 6. 靠近低分母有理数时的比较

下文 $r$ 已固定，$D=K/p$ 中的 $K\ge r$ 也固定，最终只把 $p$ 取得足够小。记

$$
V_N(d,X)=\sum_{j=0}^N(d+D+rj)U_j(X),\qquad S=d+D .
$$

这些量满足 $V_0=S$ 和

$$
V_N(d,X)=S+\mathcal KV_{N-1}(d+r,\cdot). \tag{13}
$$

先证一个不需要 (7) 的连续性估计。存在常数 $C_1>1$ 与 $p$ 无关，使

$$
|U_j(X)-U_j(Y)|\le C_1^j\|X-Y\|^{p/4}. \tag{14}
$$

事实上 $\sup U_j\le Q^j$。按 (9) 后的平移比较，配对两组分支后，权重差乘 $Q^j$ 与函数值差都可用 $\|X-Y\|^{p/4}2^{hp/4}$ 乘固定常数的 $j+1$ 次幂控制。所需的矩一致有界，因为

$$
\mathbb E\,2^{pH_r/4}=\left(\frac{p\,2^{p/4}}{1-q2^{p/4}}\right)^r\le 4^r
$$

对充分小的 $p$ 成立。严格地说，若第 $j$ 步的 Hölder 常数为 $L_j$，由此得 $L_{j+1}\le C_r(Q^j+L_j)$，$L_0=0$，即 (14)。

**比较引理。** 假定 (7) 对所有截断阶数至 $N$ 成立。若 $X,Y$ 均为非零三幂分母频率，$3^dX=0,\ 3^rY=0,\ d\ge r$，且

$$
\|X-Y\|\le2^{-t/2},\qquad 0\le t\le 2d ,
$$

则

$$
V_N(d,X)/S^2\ll_r D/S+D^2/(1+pt)^2. \tag{15}
$$

取充分小的固定 $\eta>0$，令 $l=\lfloor\eta pt\rfloor$。$l<4$ 时由 (7) 直接成立。否则由 (14)，$0\le j\le l$ 时 $|U_j(X)-U_j(Y)|\le\exp(-c_1pt)$，其中 $c_1>0$。因而

$$
\sum_{j\le\min(l,N)}(r+D+rj)U_j(X)\ll_r D^2 .
$$

对 $Y$ 用了 (7)，误差只需估计 $(1+pt)(D+r+rpt)\exp(-c_1pt)$。把权改成 $S+rj$，总和至多 $O_r(SD)$。若 $N>l$，在 $l/2\le i\le l$ 内可找出 $U_i(X)\ll_r D^2/l^2$。余下从 $i$ 开始的和是 $\mathcal K^i[V_{N-i}(d+ri,\cdot)](X)$。从非零三幂分母点出发，任意输出仍非零，分母至多增大 $3^r$ 倍。由 (7) 这个和至多为 $(S+ri)^2 U_i(X)$，而 $i\le 2\eta pd$。两部分合并得到 (15)。

## 7. 长时间靠近零的分支

现在对 $N$ 同时归纳证明 (7) 和一个加强估计。以下具体数值只是留出余量。取

$$
a=100,\qquad b=32,\qquad A c_0>4a .
$$

先据第 5 节固定 $r,m_0,c$，再取 $K$ 充分大。除 (7) 外，要求当 $t=t(X)>B$ 时

$$
V_N(d,X)\le S^2 f_S(t),\qquad
 f_S(v)=1-ap+bp\,v/S+p\,v/(v+1/p),\quad v\ge0 . \tag{16}
$$

因为 $t\le2d$ 且 $a>2b+1$，有 $1-ap\le f_S(t)\le1$。$N=0$ 时结论显然成立。设对截断阶数小于 $N$ 已经成立。对 $t\le B$，由 (11)、(13) 和归纳假设得到

$$
V_N(d,X)\le S+(S+r)^2(1-cp)\le S^2.
$$

在 $U\le t\le B$ 时更有 $V_N(d,X)\le S^2(1-Ap/2)$。只需 $K$ 大到 $(3r+1)/K<\min(c,A/2)$。这些估计对 $N=0$ 也成立，取 $p$ 充分小即可。以下在 (11) 中预留一倍余量，即需要时用 $2A$ 得上述区间内的因子 $1-Ap$。

设 $t>B$，记

$$
n_*=t-B+2r,\qquad
 \lambda=f'_S(t)=bp/S+1/(t+1/p)^2,\qquad
 L(h)= f_S(t)-\lambda(\min(h,B)-2r).
$$

$f_S$ 是凹函数，$L(h)\ge1-ap$，因为 $\lambda B\le\lambda t\le f_S(t)-f_S(0)$。把 (13) 中每个子项按 $(S+r)^2$ 归一化。

**第一种情况，$h<n_*$。** 主分支的下一点为 $2^h x/Q$，此时 $h<t$ 且

$$
t-h\le t'=t(2^hx/Q)\le t-h+2r,\qquad t'\ge B-2r\ge U .
$$

若 $t'>B$，用 (16) 的归纳假设和 $f_{S+r}\le f_S$。若 $t'\le B$，用加强的区间估计 $1-Ap\le f_S(t')$。由切线不等式，两者都至多为 $L(h)$，主分支权重至多 1。

说明这里非主分支总共消耗多少。若 $h\le t/2$，各个非主分支的子点距某个非零 $3^r$ 分母点至多 $2^{-t/2}$。用 (15) 于截断阶数 $N-1$，再用 (9)、(10)，得到平均贡献

$$
\ll_r (p^6+2^{-t/2})\left(D/S+D^2/(1+pt)^2\right).
$$

若 $t/2<h<n_*$，直接用 (7) 的归纳假设和 (9)。这时 $h^{-6}\le 2^6/t^6$，$2^{h-t}\le2^{2r-B}$，且 $\Pr(H_r>t/2)\ll_r(1+pt)^{-2}$。故两段合计为

$$
o(1)\left(\frac1S+\frac p{(1+pt)^2}\right) \quad(p\to0), \tag{17}
$$

一致于 $t>B,\ d,\ N$。例如 $D=K/p$ 下第一段的两项各为 $O_{r,K}(p^5/S)$ 和 $O_{r,K}(p^4/(1+pt)^2)$。指数尾小于任意固定的 $p$ 幂。

**第二种情况，$h\ge n_*$。** 对所有分支先用 (7) 归纳假设和 (8)。在 $n_*\le h\le t-U$ 时主分支满足 $U\le t'\le B$，所以可再扣掉 $Ap$ 乘主分支权重。为避免假设此权重接近 1，直接用 (9) 得该区间的上界

$$
1-Ap+O_r(h^{-6}+2^{h-t}).
$$

确切说，先对主分支权重用上界 1，对其余分支用 (9)。区间外的上界为 $1+O_r(h^{-6})$。这些误差的平均也属于 (17)。若 $t\le2B$ 则直接用 (10)，否则 $n_*>t/2$。另有 $2^{h-t}\le2^{-U}$ 乘以 $\Pr(H_r\ge n_*)$，用同样的二阶矩估计。

给定 $H_r\ge n_*$，在 $n_*-1$ 个时刻以后至多还需要 $r$ 次成功。接下来独立的 $B-U-2r$ 个时刻至少有 $r$ 次成功的概率不小于 $c_0$。这是事实 1 的右区间估计，因为均值为 $r-m_0-O_r(p)$，选 $r$ 足够大可使 $\sigma/8>m_0+2$。故

$$
\Pr(n_*\le H_r\le t-U)\ge c_0\Pr(H_r\ge n_*).
$$

从而第二种情况下的总贡献至多为 $(1-Ac_0 p)\Pr(H_r\ge n_*)$ 加 (17)，可用相应的 $L(h)$ 平均值加 (17) 控制。

**结束归纳。** 有 $\mathbb E\min(H_r,B)-2r\ge r/(4p)$。例如 $H_r$ 的方差为 $rq/p^2$，用切比雪夫不等式排除 $H_r<r/(2p)$ 即可。因此

$$
\mathbb E L(H_r)\le f_S(t)-\frac{8r}S-\frac{rp}{4(1+pt)^2}.
$$

吸收 (17) 后，由 (13)

$$
V_N(d,X)\le S+(S+r)^2(f_S(t)-6r/S)\le S^2 f_S(t).
$$

最后一步用 $r\le S,\ f_S(t)\le1$。这闭合了 (16) 及 (7)，经第 4 节和第 2 节推出 (1)。

常数顺序为 $a,b,A$，配对数 $J$ 及各对二、三幂，$m_0$，$r$，分段与窗口长度，$K$，最后选定足够小的 $p_0$。由此选出的 $M,C$ 在全题中固定。这里没有给出实用大小的常数，也不涉及一般考拉兹轨道是否收敛。

## 8. 本地核验记录

目标入口为 `lean/Conjectures/Collatz/InverseSublinearBias.lean`。冻结命题的 UTF-8 SHA-256 为 `950327324ee1f3f63c09fdc2a0fd1213f22a39bfcec245c169d87918c6c66025`。

本地复用  中的锁定缓存。取 `prepare.json`、`imports-full.json`、`endpoint.log` 核对命题与各文件摘要。依次在 `public/` 中用  编译 `ReturnQuotient`、`ReturnShift`、`GapRank`、`ReturnUnits`、`FourthFibreDecay`、`InverseEndpointBias`，6 个模块均成功，见 `up-build.log`。最后一个模块的源码 SHA-256 为 `fb70f9cea00bbd15998b0d5faf276150627775f6b30ba8c97414e2b4c04a53d9`。

在研究主仓运行 。独立检查脚本 的四部分全部通过。正向枚举与递推比较 1,320 例，用本原字符整和检查精确长度差 1,938 例，分组重数及正交性检查 20,934 例，硬截断系数的有理数比较 192,511 例。日志为 `check.log`。这些有限检查只用于核对公式。纸面论证、Lean 编译和研究台裁决分别记录。

## 9. Lean 证明和续接位置

与本地 `origin/main` 的差异限于 `lean/Conjectures/Collatz/InverseSublinearBias.lean` 及同名目录中的 37 个辅助模块，共 5,173 行。

| 对应章节 | Lean 模块及结论 |
| --- | --- |
| 1–2 | `Initial`、`Cutoff`、`Binomial`、`Hard` 把冻结命题归约到精确长度的加权误差。`Packet.combine` 合并首组估计和后续统一界。 |
| 3–4 | `Lift` 和 `Kernel` 处理字符与组内置换。`Orthogonal` 调用 `MX.pow_bij`，`Savings.joint` 按末段成功次数递推，`First.first_estimate` 得首组六阶界。 |
| 5 | `Moments` 用四次多项式截取均值单侧概率。`Scales` 用有限抽屉原理选择二、三幂。`Regime.select_regime` 同时得到两档扣减。 |
| 6 | `Smooth` 在整数尺度上估计两频率的差，`Shadow.comparison` 以加权平均控制所有后续轮次。 |
| 7 | `Leak`、`Barrier`、`Guard`、`Absorb` 控制误差并逐轮递推。`Finish` 的 `SubBias.uniform` 给出 (7)，`SubBias.result` 经硬截断得到 (1)。入口把计数定义换回冻结题面。 |

Lean 内部的坐标 `x` 对应本文的 $X/2$，`residual x` 取 $\operatorname{round}(2x)-2x$。`cap` 保留二项系数，所有长度和直接在任意有限上限内估计，常数与上限无关。形式化中用两段常数的下界替换第 7 节的 $\min(h,B)$，结合一阶矩得到斜率项至少 $r/(5p)$ 的系数，这已足以吸收误差。

复用本地锁定的 Mathlib，单线程，输出位于 ，日志和各文件摘要见 `clean01/steps.log`、`clean01/manifest.json`。校验参数为 `-j1 -DautoImplicit=false -DrelaxedAutoImplicit=false -DmaxHeartbeats=4000000 -DmaxSynthPendingDepth=3 --tstack=131072`，本题文件另加 `-DwarningAsError=true`。`clean01/Frozen.lean` 直接用 `prepare.json` 的原始 `gap.statement` 重写目标，以入口定理作证并打印公理依赖。

**维护期间的有限核验。** 6 个上游模块的摘要逐个核对通过。38 个本题文件共 216,176 字节，全部严格重编成功。冻结命题独立复核退出码 0，`clean01/frozen.log` 只列出 `propext`、`Classical.choice`、`Quot.sound`。未使用占位证明或自设公理。该记录不表示官方核验通过。

**首次暂停时的记录。** 研究台在数据库迁移期间对 `submit --dry-run` 返回 `503 maintenance`，没有直传、公开推送或 PR。本地 `origin/main` 来自 12 月 12 日，未收录 `InverseEndpointBias.lean`。CLI 2.13.0 的 Git 分支静态检查要求在检出树或稀疏索引中看到该模块。维护恢复后的处理见第 10 节。

2026-12-26 恢复后按[研究台参与说明](https://www.goldbach.tech/join-zh.txt)再次取题，`live-prepare.json` 的题号、模块、文件、冻结命题和指定导入与首次准备结果相同。采用官方支持的 ZIP 源码包流程，在线核对上游模块，保留原提交历史和全部文件路径。

首次打包时，Git 在 Windows 上自动把换行改为 CRLF。归档命令单次指定 `core.autocrlf=false`，不改全局配置。在线预检还将 `Leak.lean` 两个证明行首的 `add_nonneg` 标为禁用标记。将 `noise_nonneg`、`leakC_nonneg` 改为展开定义后用 `positivity`，定理、假设、常数均未改动。此次证明提交为 原版本。

用  核对之前的摘要并复制未改动模块的编译产物。重编 `Leak`、`Barrier`、`Guard`、`Absorb`、`Finish`、入口和冻结命题探针。结果见 `upload02/steps.log`、`upload02/frozen.log`，仍只依赖三个标准公理。将 ZIP 的所有文件逐个与 `upload02/manifest.json` 及  比对，共 38 个文件、216,200 字节。源码清单 SHA-256 为 `6ead037f310cc50e06a89ffa753771ef11bec87bc403b7894aa5806ad5dc8310`。

后续查询用回执给出的同一路径，勿重复提交。

`pack-dry2.json` 返回 `preflight=PASS`、`statement_matched=true`。北京时间 2026-12-26 20:54:20，研究台返回 `received=true`，提交编号 原版本，登记时锁定 238 分。未公开推送或发起 PR。

## 11. 官方验收

**2026-12-26 20:57:07（北京时间），研究台正式裁决 `ACCEPTED`。** [题目页](https://www.goldbach.tech/problems/collatz/?lang=zh&lemma=L-collatz-inverse-sublinear-bias)已登记为 `proved`。官方编译 38/38 通过，LECK 独立内核复核 38/38 通过。公理清单为 `Classical.choice`、`Quot.sound`、`propext`。

用同一回执的控制面编号进一步核对提交与题目归属。

- `control-accepted.json` 返回 `state=accepted`、`points_awarded=239`、`elapsed_ms=163112`。登记时的 238 分与结算时的 239 分分别按原字段记录，最终采用后者。服务端返回的 38 个文件的路径和 SHA-256 均与本机 `upload02/manifest.json` 匹配。
- `final-task.json` 的 `canonical_submission_id` 和 `verified_proof.submission_id` 均与上述控制面编号相同。题目当前计分为 239，已验收定理为 `Conjectures.Collatz.InverseSublinearBias`。影响记录确认采用了 `Conjectures.Collatz.InverseEndpointBias`。
- 官方 `resolved_sha256` 和本地入口文件的 SHA-256 均为 `5f791cfa649529e5bd2556552be7e639367c66bacaecc3ee3669b23fcf482eeb`。
