# 从对数乘积到整组正项变化

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-c)　·　[曲线等和、局部幂和与多线性映射](../contents/2027-01-01.md#area-2)

2027-01-01 · [工具总览](CURVE-TOOLS.md) · [对偶估计的底稿](CURVE-VALUATION-UPPER.md) · [局部华林数](CURVE-WARING.md) · [二项式矩法](CURVE-POSITIVE.md)

## 1　结论和难点

固定素数 $p$、正整数 $f,m$、实数 $C>0$，$p\nmid m$，$k=mp^a$，$P=a+2$。允许 $\mathcal O$ 遍历剩余次数 $f$、分歧指数 $e\le Cp^a$ 的局部整数环。取一致化元 $\pi$，$v(p)=1$。在 $R=\mathcal O/p^P\mathcal O$ 中取

$$
H=\{u^k:u\in1+\pi^T\mathcal O\}\bmod p^P,\qquad
 V=\langle h-1:h\in H\rangle_{\rm add}.
$$

下设 $T$ 为充分大的固定整数，$T\ge\max(1,Cp^4)$ 即可。实数估计中的对数均以 $p$ 为底。

**定理 1。** 对所有这些环，存在与目标无关的整数 $M$ 使得

$$
\boxed{\quad V=M(H-1),\qquad M\le p^{O_{p,f,m,C,T}(\sqrt P\log P)}.\quad}   \tag{1}
$$

等号右侧是固定项数的正和，允许重复和不动。$V$ 可以有指数级多的加法生成元，不能逐个代表付费。本篇把绝大多数方向放在能同时调整的子群里。剩下的群由少量可用的正项生成，而且这些项的阶也较小。

证明使用 [Davidson 配套论文第 10 节](https://arxiv.org/src/2611.38310v5/anc/local_solubility.pdf#page=22)对对数乘积按共同平移分组的思路和[本地反向界](CURVE-VALUATION-UPPER.md)的加权收缩。需补三件事。对偶检验作用在一个由导数生成的子群上，**不预设它消掉所有单位变化**。从只含一个任意输入的乘积估计，恢复全部高位输入的乘积，并保留足够多的整除余量。最后用这些余量直接解一组正项方程。此处没有用到剩余次数为 1 或驯分歧的假设。

## 2　生成元与两类输入

写 $\mathcal Z$ 为最大非分歧子域中所有非零 Teichmüller 代表，$z^{[r]}$ 表示在 $\mathcal Z$ 上作 $r$ 次 Frobenius，允许 $r$ 为负。令

$$
E_p(X)=\exp\Big(\sum_{r\ge0}X^{p^r}/p^r\Big),\qquad
 Q_{i,z}=\sum_{j\ge-a}p^{-j}z^{[a+j]}\pi^{i p^{a+j}},\quad i\ge1.
$$

用到的 Artin–Hasse 指数的整性可由形式恒等式

$$
E_p(X)=\prod_{p\nmid n}(1-X^n)^{-\mu(n)/n}
$$

直接看出。两边取形式对数比较系数即可，右边指数都在 $\mathbb Z_p$，故二项式系数整。又 $E_p(X)=1+X+O(X^2)$，逐位生成 $1+\pi^T\mathcal O$ 只需各 $E_p(z\pi^i)$，$i\ge T$。在有限商里 $i\ge Pe$ 的输入可删除。对 $i\ge T$ 记

$$
h_{i,z}=E_p(z\pi^i)^k=\exp(m Q_{i,z}),\qquad g_{i,z}=h_{i,z}-1.
$$

写 $s=-j$，$Q_{i,z}$ 每一项的赋值至少为

$$
s+(i/C)p^{-s}\ \ge\ \max(4,|s|).
$$

这里 $s+(i/C)p^{-s}\ge\log(i/C)$，而 $s<0$ 时指数项还足够大。故右侧指数收敛且 $g_{i,z}\in p^4\mathcal O$。等式可以把 $E_p(X)^k$ 的形式指数逐项代入，因为任意多项乘积的估值扣除阶乘后仍随项数趋于无穷，固定项数时也只有有限多个低估值项。无需把 $p$ 进指数用于 $E_p(z\pi^i)$ 本身。

取两个参数 $q=\lceil c\log P\rceil,\ I=\lceil P^B\rceil$。下面先给出常数与 $c,B$ 无关的估计，再依次选 $c,B$。取 $B\ge 12$，只考虑充分大的 $a$。以下构造均可理解为在 $\mathcal O$ 里先算再投影到 $R$。

* $H_0$ 是 $T\le i\le I$ 的 $h_{i,z}$ 生成的乘法群，$R_0=\langle H_0\rangle_{\rm add}$ 是含 1 的子环。
* $\mathcal L_0$ 是对应 $Q_{i,z}$ 的加法张成，$\mathcal L_1$ 用全部 $i>I$。模 $p^P$ 后两组都是有限的。确实 $i\ge Pe$ 时第 $r$ 个普通下标的项赋值至少为 $a-r+Pp^r\ge P$。
* 设

$$
\mathcal M=R_0\big(p^q\mathcal L_0+\mathcal L_1\big)\subset R .          \tag{2}
$$

这里的乘积取所有乘积的加法群。$\mathcal M$ 在乘 $R_0$ 下稳定。它暂时只是导数给出的群，尚未证明能用正项得到。

取任一 $\mathbb Z_p$ 线性映射 $\lambda:\mathcal O\to\mathbb Z_p$，满足 $\lambda(\mathcal M)\equiv0\bmod p^P$，按线性延至分式域。以下等式涉及 $\lambda$ 时均用实际提升。若所有这样的 $\lambda$ 都把某个整元送入 $p^P\mathbb Z_p$，它模 $p^P$ 就属于 $\mathcal M$，这是有限模的对偶性。并且 $v_p\lambda(x)\ge\lfloor v(x)\rfloor$。

## 3　从只有一项任意的乘积恢复所有尺度

对 $t\in\mathbb Z[1/p]_{>0}$ 定义 $n(t)$ 为去掉 $p$ 幂部分的正整数，$t=p^{v_p(t)}n(t)$。定义

$$
b(t,z)=
 \begin{cases}
 \lambda(z^{[a]}\pi^{p^a t})&p^a t\in\mathbb Z,\\
 0&\text{否则},
 \end{cases}
 \qquad
 B_d(t,z)=\sum_{j\in\mathbb Z}p^{-dj} b(p^j t,z^{[j]}).
$$

特别地 $v_p b(t,z)\ge t/C-1$，$B_d(pt,z^{[1]})=p^d B_d(t,z)$。再记

$$
S_d(\boldsymbol x,\boldsymbol z)=
 \sum_{\boldsymbol j\in\mathbb Z^d}p^{-\sum j_i}
 b\Big(\sum p^{j_i}x_i,\prod z_i^{[j_i]}\Big).
$$

各和无条件收敛，因单个求和指标产生的下界 $p^{j_i}x_i/C-j_i$ 向两端均趋于正无穷。

**引理 1。** 存在仅依赖 $p,C,T$ 的常数 $C_1$，对 $1\le d\le P$ 一致有

$$
v_p B_d(t,z)\ \ge\
 P-q-C_1 d\log P+d\log t-\log n(t).                                  \tag{3}
$$

这里及第 4 节中的常数与选取的 $c,B$ 无关。

**证明第一步。** 先证明只在 $n(x_i)\le pM_*$（$i>1$）下使用的式子，其中 $M_*=p^{\lceil8\log P\rceil}$。第一项可以任意大。

$$
v_p S_d(\boldsymbol x,\boldsymbol z)\ \ge\
      P-q-O_{p,C,T}(d\log P)+\sum v_p(x_i).                            \tag{4}
$$

若 $x_i=p^{v_i}n_i$，平移 $j_i$ 把每个 $x_i$ 换成 $n_i$ 并把 $z_i$ 换成 $z_i^{[-v_i]}$，总因子为 $p^{\sum v_i}$。因此只需考虑整数 $n_i$。直接展开 $Q_{n_i,z_i}$ 的乘积得到所有 $j_i\ge-a$ 的项。补入任一 $j_i<-a$ 的项时，该项的赋值仍至少为 $P-O_{p,C}(d)$，因该指标单独提供 $a+1$ 位，其余每项至少 $\log(1/C)$，还需扣取整的一位。

对小于 $T$ 的 $n$，用恒等式

$$
Q_{pn,z^{[1]}}=pQ_{n,z}-p^{a+1}z\pi^n
$$

把它提高到 $[T,pT)$。每个因子仅损失 $O_{p,T}(1)$ 位，含误差的乘积赋值仍至少 $P-O_{p,C,T}(d)$。这样除第一项外，已全部是低位输入，因 $pM_*\le I$。第一项乘上 $p^q$ 后在 (2) 内。对其余 $d-1$ 项使用

$$
Q_{n,z}=m^{-1}\sum_{\nu\ge1}(-1)^{\nu-1}g_{n,z}^\nu/\nu .
$$

分子乘第一项后，$\lambda$ 的像至少有 $P-q$ 位，因为所有这些 $g$ 都在 $R_0$。设各次数之和为 $u$，分母损失不超过 $(d-1)\log u$，同时分子的赋值又至少为 $4u$。$u\le2P$ 直接估计，$u>2P$ 时用 $4u-(d-1)\log u$ 递增。$d=1$ 无须展开。以上给出 (4)。

**第二步。** 为免对 $d$ 的依赖不清，下面写出[加权收缩](CURVE-VALUATION-UPPER.md)在这里的参数。取

$$
F_d(t,z)=t^d |B_d(t,z)|_p/W(n(t)),\quad W(n)=1+(n/P^{24})^\alpha,
 \quad \alpha=1-1/P .
$$

同时对 $t,z$ 取上确界 $K_d$，它由 $p\sup_{u>0}u^d p^{-u/C}$ 控制。因此可归一到 $1\le t<p$。如 $d=1$，直接用 $B_1=S_1$ 及 (4)，因 $v_p(t)=\log t-\log n(t)$。如 $d\ge2$ 且 $n(t)>p^{3P}$，有

$$
F_d(t,z)\le p^{1+O_{p,C}(d\log(d+1))}P^{24}p^{-3P+3}
            \le p^{-P+O_{p,C}(d\log P)}.
$$

以下取 $n=n(t)\le p^{3P}$。置

$$
\rho=\frac{(n/P^{24})^\alpha}{W(n)},\qquad
 \beta=1-\alpha\rho\ge1/P,\quad
 r_1^*=\frac{\beta}{d-1+\beta},\quad r_i^*=\frac1{d-1+\beta}\ (i>1).
$$

取 $x_i=\lfloor M_* t r_i^*\rfloor/M_*$（$i>1$），$x_1=t-\sum_{i>1}x_i$，$r_i=x_i/t$。各比例的相对误差不超过 $\epsilon=2P^3/M_*$。$n(x_i)\le pM_*$ 对 $i>1$ 成立，第一项有 $n(x_1)\le p\max(M_*,n)$。令 $z_1=z$，其余为 1。由 (4) 及 $n/W(n)\le P^{24}n^{1/P}\le p^3P^{24}$ 得

$$
t^d |S_d(\boldsymbol x,\boldsymbol z)|_p/W(n)
             \le p^{-P+q+O_{p,C,T}(d\log P)} .                         \tag{5}
$$

**第三步。** 按 $j_i-j_1$ 分组，令 $u_i=p^{j_i-j_1}$，$u_1=1,\ r=\sum r_i u_i$。共同平移项就是 $B_d(t,z)$，其他每一组等于 $(\prod u_i)^{-1}B_d(tr,z)$。第二个自变量保持为 $z$，因为仅第一项含非平凡的剩余域系数。各非共同平移项在归一化后的模至多为

$$
K_d\,\frac{\prod u_i}{r^d}\frac{W(n(tr))}{W(n)} .
$$

重复[加权收缩式 (7)–(8)](CURVE-VALUATION-UPPER.md)的算术几何平均估计，取 $D=P$，以 $P^{24}$ 作权重尺度。最后两个因子的乘积至多为

$$
(1-\epsilon)^{-d}
 \left(1-\frac1{25P^2}+3P(pM_*/P^{24})^\alpha\right)
 \le 1-\frac1{100P^2}.
$$

所用事实只有 $\beta\ge1/P$，各 $u_i$ 为 $p$ 的幂，除第一个分量外的分母不超过 $M_*$，以及 $\epsilon P=o(P^{-2})$。超度量不等式和 (5) 现在给出

$$
K_d\le\max\{p^{-P+q+O_{p,C,T}(d\log P)}, (1-1/(100P^2))K_d\}.
$$

由 $K_d<\infty$ 得第一项的界。再用 $W(n)\le2n$ 即为 (3)。这里保留 $d$ 而未把误差换成 $P\log P$，下一步才可以单独处理二次及更高次的变化。

## 4　全部高位因子，以及一次完整的正项提升

**引理 2。** 对 $2\le d\le P,\ n_i\ge T$，有

$$
v_p\lambda\Big(\prod Q_{n_i,z_i}\Big)
 \ge P-q-C_2 d\log P+
      \min_{1\le \nu\le d}\sum_{i\ne \nu}\log n_i .                         \tag{6}
$$

取 $C_2$ 足够大但不依赖 $c,B$。

**证明。** 在 $S_d(\boldsymbol n,\boldsymbol z)$ 中按各指标同时平移的等价类分组，每类选择 $\min_i j_i=0$ 的代表。令 $t=\sum p^{j_i}n_i$，$z=\prod z_i^{[j_i]}$。该组等于
$p^{-\sum j_i} B_d(t,z)$。$t$ 为正整数，$n(t)\le t$。由 (3)，除头三项以外的余量至少为

$$
(d-1)\log t-\sum j_i
   =\sum_{i\ne \nu}(\log t-j_i)\ \ge\ \sum_{i\ne \nu}\log n_i
       \qquad(j_\nu=0).
$$

右边的 $\nu$ 指选中的任一最小下标位置。这里并未丢掉所有 $n_i$ 的大小，只丢掉一个。把 $S_d$ 改回实际的 $Q$ 乘积时，任一 $j_i<-a$ 的项由该位置单独提供 $a+1$ 位，其余位置各提供至少 $\log(n_l/C)$，最后至多扣一位取整，故也满足 (6)。

**选取常数。** 例如取 $c>4C_2+10,\ B>c+4C_2+20$，同时 $B\ge12$。若 $d$ 个因子来自 $p^q\mathcal L_0$，式 (6) 右端再增加 $dq$。若全部来自 $\mathcal L_1$，最后一项至少为 $(d-1)B\log P$。两种情形都给出，对任意同批的 $Z_1,\ldots,Z_d$，

$$
v_p\lambda(Z_1\cdots Z_d)\ge P+1+v_p(d!).
$$

先对各批生成元证明再用多线性。若 $d>P$，$v(Z_1\cdots Z_d)\ge4d$ 已足够。故所有 $d\ge2$ 有

$$
\frac{Z_1\cdots Z_d}{d!}\in p\mathcal M
                         \quad\bmod p^P.                               \tag{7}
$$

这里必须先确认除以 $p\,d!$ 后仍为整元，再对每个 $\lambda$ 用 (2) 后面的对偶判据。单独知道一个线性像在模 $p^P$ 下为零并不能除以 $p$。把任一 $m$ 倍的因子代入也成立。

**引理 3。** 从 $H_0$ 中抽出 $r_0$ 个能加法生成 $R_0$ 的元素 $w_1,\ldots,w_{r_0}$。给每个元素两处位置，初值均为 $w_i$，可同时做到

$$
\mathcal M=
 \left\{\sum_{i=1}^{r_0} w_i\big(\exp X_i-1+\exp Y_i-1\big):
     X_i\in m p^q\mathcal L_0,\quad Y_i\in m\mathcal L_1\right\}
                  \bmod p^P .                                         \tag{8}
$$

$X_i,Y_i$ 均取实际线性组合的提升。每个 $w_i\exp X_i,w_i\exp Y_i$ 都在 $H$，故 $\mathcal M\subset V$。

**证明。** 将两批变量用实际生成元和 $\mathbb Z_p$ 系数参数化。线性部分 $L=\sum_i w_i(X_i+Y_i)$ 在模 $p^P$ 下张成 $\mathcal M$，且参数到该群的映射为加法满射。设指数和为 $F$，参数向量为 $z$。由 (7) 和 $R_0$ 稳定性，

$$
F(z+p^l h)-F(z)\equiv p^l L(h)\pmod{p^{l+1}\mathcal M},\qquad l\ge0 .
$$

展开各次齐次式，非线性变化中的每个乘积都带至少一个 $p^l$，(7) 还提供一个 $p$。这里 $l=0$ 也成立。**两批输入独立放在两个位置**，所以没有要求混合的 $X_iY_i$ 满足 (7)。从零开始，若当前误差在 $p^l\mathcal M$，取 $h$ 使 $p^l L(h)$ 等于该误差，便进入 $p^{l+1}\mathcal M$。做 $P$ 次即达到目标。

系数可取非负整数代表，因为调整 $p^P$ 倍的系数不改变指数模 $p^P$ 的值，且每个指数的生成元都是 $h_{n,z}$ 或其 $p^q$ 次幂的对数。这说明 (8) 通过替换实际正项实现。初值会在最后统一扣除。

## 5　低位余项的阶

**引理 4。** 存在 $H_*\ll_{p,f,m,C,T}\sqrt P\log P$ 使

$$
p^{H_*}(w-1)\in\mathcal M\qquad(w\in H_0).             \tag{9}
$$

**证明第一步。** 写 $D=\lceil 2\sqrt P\rceil$。由 (3)，对 $1\le d\le D$ 有

$$
v_p B_d(t,z)\ge P-H'+d\log t-\log n(t),
 \qquad H'=q+C_1D\log P .
$$

于是对所有 $t,z$，

$$
v_p b(t,z)\ge P-H'-D\max(0,-\log t)-\log n(t).                        \tag{10}
$$

为了说明不同剩余类的作用，直接重写斜率论证。令 $b_j=v_p b(p^j t,z^{[j]})$，$m_d=\min_j(b_j-dj)$。如果 $b_0$ 小于 (10) 右边，则每个 $m_d$ 必至少有两个极小点，否则 $v_p B_d(t,z)=m_d$，矛盾。用 $l_d,r_d$ 表示最左和最右极小点，比较相邻斜率得

$$
l_{d+1}\ge r_d\ge l_d+1,\qquad m_{d+1}\ge m_d-l_{d+1}.
$$

由 $b_j\ge p^j t/C-1$，所有极小点都不大于
$J=\lceil\max(0,-\log t)+2\log P\rceil+O_{p,C}(1)$。事实上反例要求 $D\max(0,-\log t)<P$，在 $j>J$ 时指数项已超过 $P+Dj+1$。由于每个非零 $b(p^jt,z^{[j]})$ 都是整元，从 $m_1\ge-l_1\ge D-1-J$ 出发，代入 $l_d\le J-D+d$，得 $m_D\ge D(D-1)/2-DJ$，严格大于 (10) 右边。这就排除了反例。

**第二步。** 任取 $g=h_{i,z}-1$，写成整系数幂级数 $g=\sum_{j\ge1} C_j\pi^j$，$C_j\in\mathcal O_0$。由对 $E_p(zX^i)^k$ 求导有

$$
v(C_j)\ge s_j=\max(0,a-v_p(j)).
$$

$C_j/p^{s_j}$ 是整元，可按 $\mathbb Z_p$ 展开成 Teichmüller 代表的线性组合，因为这些代表模 $p$ 包含一组剩余域基。因此对任意这样的整系数乘在 $\pi^N$ 之前，都能用 (10)，其中 $t=N/p^a$。对 $D+1$ 个因子的乘积取一项，令 $j_l$ 为各因子中的指数，$N=\sum j_l$。非零贡献只需 $N<Pe$，所以

$$
t\ge p^{-\min_l s_{j_l}},\qquad
 n(t)\le CP\,p^{\max_l s_{j_l}},\qquad
 \sum_l s_{j_l}\ge D\min_l s_{j_l}+\max_l s_{j_l}.
$$

于是 $v_p\lambda(g^{D+1})\ge P-H'-O_C(\log P)$。取整数 $H''=H'+O_C(\log P)$ 向上取整，由对偶性

$$
p^{H''}g^{D+1}\in\mathcal M.                                           \tag{11}
$$

式 (10) 能用于所有系数的原因是它对同一 $\lambda$ 和**所有** $z$ 一致成立。

**第三步。** 对低位生成元 $g$ 有 $p^q\log(1+g)\in\mathcal M$。模 $p^P$ 可在次数 $P$ 截断，且 $q\ge\log P$，所以

$$
p^q g\in g^2R_0+\mathcal M .
$$

用 $\mathcal M$ 在乘 $R_0$ 下稳定，归纳得 $p^{qD}g\in g^{D+1}R_0+\mathcal M$，再用 (11)。将 $w-1$ 展为这些 $g$ 的 $R_0$ 线性组合，取 $H_*=H''+qD$ 即得 (9)。

## 6　低位中心只需多少个

**引理 5。** $r_0$ 可取到

$$
r_0=\operatorname{rk}R_0\le p^{O_{p,f,C,B}(\sqrt{P\log P})}. \tag{12}
$$

**证明。** 低位中心是 $\exp(m\sum c_{i,z}Q_{i,z})$，$T\le i\le I$，$c_{i,z}$ 为非负整数。把指数级数第 $l$ 次的乘积逐项展开。每个因子给一个整数 $s=a-r\le a$，幂次为 $i p^{a-s}$，计入系数后的估值至少为

$$
y=s+i p^{a-s}/e\ge\max(4,|s|).
$$

设总幂次为 $N$。扣除 $v_p(l!)\le l$ 后若模 $p^P$ 未消失，则 $\sum y<P+l$，所以 $l<P/3,\ \sum |s|<2P,\ N/e=\sum(y-s)<4P$。单个展开项是整元，尽管它写在 $\pi^N$ 前的系数可有分母。

按 $s$ 从大到小，单列前 $L=\lceil\sqrt{P/\log P}\rceil$ 个 $(s,i)$，不足时就全部列出。每个位置只有 $O(P^{B+1})$ 种选择。余下的 $s$ 至多为 $J=\lfloor 2P/(L+1)\rfloor$，对应幂次之和均为 $p^{a-J}$ 的倍数且小于 $4Pe$。这里 $a>J$ 对充分大 $a$ 成立。因此不同的总幂次 $N$ 至多为

$$
(1+O(P^{B+1}))^L(1+4CPp^J)=p^{O(\sqrt{P\log P})}.
$$

每个 $N$ 的所有贡献都在 $\mathcal O_0\,p^{-\lfloor N/e\rfloor}\pi^N$ 内，这个群的像只需至多 $f$ 个加法生成元。利用子群秩不增，得到 (12)。最后可从 $H_0$ 本身抽出 $r_0$ 个生成元，只需先在 $R_0/pR_0$ 上选基。

## 7　合并

$\mathcal M\subset V$ 由 (8) 成立。每个单位幂 $h\in H$ 都是 $w\exp Y$ 的形式，$w\in H_0,\ Y\in m\mathcal L_1$。由 (7) 及 $R_0$ 稳定性有 $w(\exp Y-1)\in\mathcal M$。故 $V/\mathcal M$ 由低位的 $w-1$ 生成。它是 $R_0$ 的一个子群的像，秩至多 $r_0$，指数由 (9) 至多 $p^{H_*}$。

用 (8) 预留 $2r_0$ 个中心，先从目标扣去所有初值 $w_i-1$。再在商群中抽取至多 $r_0$ 个 $w-1$ 作为生成元，每个用 $0,\ldots,p^{H_*}-1$ 之间的非负系数。剩余误差落在 $\mathcal M$，按 (8) 改变预留项。总数可取

$$
M=2r_0+r_0(p^{H_*}-1).
$$

未用的位置令 $h=1$。结合 (12) 证明 (1)。有限个小 $a$ 可用有限环阶的统一上界吸收。

## 8　怎样分开核验

Lean 模块中的 `CurveLift.stepwise` 证明抽象的有限步提升，`CurveLift.two_groups` 允许两批的非线性误差落在共同的像内。取目标群为 $R$ 的加法群，参数群取两批系数向量，$n=P$。第 4 节的 (7) 和 $R_0$ 的稳定性给出两个增量前提。这一步以及 (3)、(6)、(9)、(12) 仍须按纸面证明检查。

在 $p=2,\ \pi^e=2,\ k=2^a>2e$ 时，构造程序另可从 $T=1$ 起直接验一个充分条件。各 $Q_i$ 项的赋值至少为 2，指数收敛。把截点 `cut` 及低位缩放位数 $q$ 指定为整数，对每批的每个 $d\ge2$ 检验

$$
(Z_1/2)\cdots(Z_d/2)\in\mathcal M .
$$

因 $v_2(d!)\le d-1$，这足以推出 (7)。用乘积生成的加法群逐次计算，$d\ge P$ 时乘积为零。每个低位中心 $w$ 的变化 $w(h_i-1)$ 按相对阶预留位置，用 $wh_i$ 替换 $w$。最后两批分别做提升。若充分条件未通过，程序拒绝这组截点与缩放参数，不能据此否定其他选取。

`--variation` 接收单位幂差之和的幂基坐标，省略时取零。输出还含每个正项的常数 1。上例有 21 个中心，$\log_2|\mathcal M|=125,\ \log_2|V|=144$，构造给出 76 项的统一长度。这里没有证明 76 最小。独立检查用有理数系数递推复算 Artin–Hasse 指数，以另一种群消元比较 $V$，再逐根乘方核对。六个环共 81 个目标，其中 $a=e=3$ 枚举了全部 16 个目标，另有三组较弱参数被正确拒绝。
