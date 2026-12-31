# 整数格上多个指数的共同临界曲线

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-d)　·　[E21　数位筛与平方比较](../five-research/E.md#e21)

[有限求解和数位筛用法](DIGITAL-LATTICE-CERT.md) · [一阶临界位置](OPENAI-CONDITIONAL.md) · [连续区间](DIGITAL-CONTACT.md)

考虑整数 $0\le k\le n$。选任意有限个互异的 $r_j\in(0,1)$ 以及正整数 $m_j$，记

$$
\mathcal V=\left\{ f_k=\sum_j r_j^k P_j(k),\quad
    P_j\in\mathbb R[x],\quad\deg P_j<m_j\right\},\qquad
 E_n=\inf_{f\in\mathcal V}\max_{0\le k\le n}|1-f_k| .
$$

单个底数 $r$、$m=d+1$ 时，这就是用 $d$ 次多项式逼近 $r^{-k}$ 的最佳一致相对误差。参数表可以随 $n$ 改变。用三个数描述这张表，

$$
M=\sum_j m_j,\qquad L=\sum_j m_j\frac{1+r_j}{1-r_j},\qquad
 H^3=\sum_j m_j\frac{r_j(1+r_j)}{(1-r_j)^3}.
$$

**结论。** 假设 $r_j\le r_*<1$ 且 $H\to\infty$。无需底数彼此分离，也无需统一远离 0。存在同一个连续、严格递增的函数 $\mathcal E:\mathbb R\to(0,1)$，在 $-\infty,+\infty$ 的极限分别为 0 和 1，使得

$$
\boxed{E_n=\mathcal E\left(\frac{n-L}{H}\right)+o(1).} \tag{1}
$$

特别地，$E_n\to0$ 当且仅当 $(L-n)/H\to+\infty$，$E_n\to1$ 当且仅当 $(n-L)/H\to+\infty$。若 $n=L+o(H)$，误差收敛到一个严格介于 0 和 1 之间的常数。[临界数值的有理证书](DIGITAL-CURVE.md)给出 $0.33745806360634<\mathcal E(0)<0.33745806360637$，未使用闭式。

**放宽到趋近 1 的底数。** [变半径证明](DIGITAL-SCALING.md)给出更一般的充分条件 $\max_j(1-r_j)^{-1}=o(H)$，并证明同一条曲线适用于多种连续指数，同时算出两个尾部的主常数。

**反求次数。** 记 $a_\epsilon=\mathcal E^{-1}(\epsilon)$，$0<\epsilon<1$ 固定。对固定的单底数 $r$，最小次数有第二项

$$
d_\epsilon(n)+1
 =\frac{1-r}{1+r}
  \left[n-a_\epsilon\left(\frac{nr}{(1-r)^2}\right)^{1/3}\right]
   +o(n^{1/3}). \tag{2}
$$

例如 $2^k$ 的主项为 $n/3$，其余量的尺度为 $(2n)^{1/3}/3$。只需给临界主项上的括号加减 $\xi n^{1/3}$，$\xi>0$ 固定，取整后分别用 (1) 及严格单调性夹住最低次数，再令 $\xi\downarrow0$。

[原有的整数格推导第 2 节](OPENAI-CONDITIONAL.md)用 Blaschke 乘积找到了 $L$ 以及与 $L$ 相隔固定正比例时的两端。这里将该乘积当作序列的卷积算子，用平滑截断控制**一致范数**，再保留相位的三次项。Meixner 核的 Airy 渐近在 [Johansson 的论文第 3 节](https://arxiv.org/pdf/math/9903134#page=24)中有相关背景。下面给出本问题所需的直接证明，极限对象由最佳一致误差定义。本文不将它等同于某个随机矩阵分布函数。

## 1　极限问题与基本恒等式

取 Fourier 变换 $\widehat v(t)=\int_{\mathbb R}e^{ixt}v(x)\,dx$。定义算子 $\mathcal A$，

$$
\widehat{\mathcal A v}(t)=e^{-it^3/3}\widehat v(t).
$$

这是 Airy 函数的卷积算子。乘子和其逆的每阶导数均至多是多项式增长，故可作用于 Schwartz 函数及缓增分布。它保持实值，在 $L^2$ 上酉，伴随是逆。定义

$$
\mathcal E(a)=\inf_{F}\sup_{x\le a}|1-F(x)|,\qquad
 F\in C_b(\mathbb R,\mathbb R),\quad
 \operatorname{supp}(\mathcal A^{-1}F)\subset(-\infty,0]. \tag{3}
$$

这里支撑按分布理解。要证极限，须证明有限问题的近最优解可以抽出这样的极限，还要证明 (3) 的任意竞争者都能给出有限表上的近似。

令

$$
B(z)=\prod_j\left(\frac{z-r_j}{1-r_j z}\right)^{m_j}
     =\sum_{l\ge0} b_l z^l,\qquad b_l=0\quad(l<0).
$$

系数实且对每张有限参数表绝对可和。为方便，序列 $f\in\mathcal V$ 在负整数处补零。单位圆上 $|B|=1$，故双边卷积 $U v=b*v$ 在 $\ell^2(\mathbb Z)$ 上酉。以下两项尤为有用。

1. 对 $f\in\mathcal V$ 有 $(U^* f)_k=\sum_i b_{i-k}f_i=0$，只要 $k\ge0$。事实上 $f$ 的生成函数为 $Q(z)/\prod_j(1-r_jz)^{m_j}$，$\deg Q<M$。除以 $B$ 后在圆外解析且在无穷远消失，故圆上只有负次。
2. 任取有界实序列 $v$，若 $v_k=0$ 对 $k\ge0$ 成立，则 $(Uv)_i$ 限于 $i\ge0$ 属于 $\mathcal V$。对 $l\ge1$，将 $B$ 作部分分式展开可知 $b_l=\sum_j r_j^l Q_j(l)$，其中 $\deg Q_j<m_j$。代入并对 $k<0$ 求和即得。

令 $z=e^w$。对 $|\operatorname{Re}w|<-\log r_*$，取在 $w=0$ 消失的解析对数，有

$$
\log B(e^w)=M w+2\sum_j m_j\sum_{k\ge1}\frac{r_j^k}{k}\sinh(kw)
 =L w+H^3w^3/3+O_{r_*}(H^3 |w|^5). \tag{4}
$$

末项在 0 的固定小邻域成立。因为 $\sum_{k\ge1}k^4 r^k e^{k|w|}\ll_{r_*}r$ 且 $\sum m_jr_j\le H^3$。在单位圆上令 $\phi'(\theta)$ 为 $B(e^{i\theta})$ 的相位导数，则

$$
0\le L-\phi'(\theta)=
 \sum_j m_j\left(\frac{1+r_j}{1-r_j}-
 \frac{1-r_j^2}{(1-r_j)^2+r_j|1-e^{i\theta}|^2}\right)
 \le H^3 |1-e^{i\theta}|^2 . \tag{5}
$$

注意 $L\gg_{r_*} H^3$，所以 $L/H\to\infty$。

## 2　把有限表的上界传到临界位置附近的整个复平面

下文所有未标下标的估计常数只依赖 $r_*$、固定的光滑截断和所讨论的紧集。对每个 $f\in\mathcal V$，构造整函数 $F_H$，使得

$$
F_H((i-L)/H)=f_i\quad(i\in\mathbb Z),\qquad
 |F_H(x+iy)|\le C_A e^{-x}\|f\|_\infty \qquad (|y|\le A). \tag{6}
$$

这里 $\|f\|_\infty$ 暂取所有整数上的上确界，$H$ 充分大。这个一致估计是证明的关键。直接用 $\ell^2$ 代替 $\ell^\infty$ 会引入随表长增长的损失。

### 2.1　只在临界位置附近对系数插值

记 $R=e^{1/H}$。将系数的 Cauchy 积分延伸到复下标，

$$
b(\zeta)=\frac1{2\pi}\int_{-\pi}^{\pi}
 B(Re^{i\theta})\exp(-\zeta(1/H+i\theta))\,d\theta .
$$

当下标是整数时，所得恰为 $b_l$，包括负下标的零值。沿这个圆有

$$
|B(Re^{i\theta})|\le B(R)\exp(-c H^2\theta^2),\quad
 B(R)e^{-L/H}=O(1).
$$

第二式由 (4) 得到。对第一式，写 $t=|1-e^{i\theta}|^2$。每个因子的模平方与正实半径处模平方之比等于

$$
\frac{1+\frac{r R}{(R-r)^2}t}{1+\frac{r R}{(1-r R)^2}t}
 \le 1-\frac{r R(1-r^2)(R^2-1)}{(1+r R)^2(R-r)^2}t . \tag{7}
$$

这里用 $t\le4$。右侧减去的量至少为 $c\, r\theta^2/H$，而 $\sum m_j r_j\asymp H^3$。

设 $\Delta$ 为关于整数 $k$ 的向前差分。对 $z=x+iy,\ |y|\le A$，以及 $j=0,1,2$，有

$$
|\Delta^j b(L+Hz-k)|\le C_A H^{-1-j}e^{-x+k/H}. \tag{8}
$$

因为每一次差分只插入 $Re^{i\theta}-1$，其模至多为 $O(1/H+|\theta|)$。角度积分在换元 $u=H\theta$ 后由高斯乘 $e^{A|u|}(1+|u|)^j$ 控制。

### 2.2　平滑掉不需要的下标

取光滑实函数 $\chi$，在 $(-\infty,0]$ 上等于 1，在 $[1,\infty)$ 上等于零，值在 $[0,1]$。令

$$
u_z(k)=\chi(k/H)b(L+Hz-k),\qquad W_z=Uu_z .
$$

由 (8) 和有限差分乘积公式，

$$
\|u_z\|_2\ll_A e^{-x}H^{-1/2},\quad
 \|k u_z(k)\|_2\ll_A e^{-x} H^{1/2},\quad
 \|\Delta^2u_z\|_2\ll_A e^{-x}H^{-5/2}.
$$

这几项只需对 $k\le H$ 的几何列及其二次矩求和。对乘积 $B(e^{i\theta})\sum u_z(k)e^{ik\theta}$ 求导，由 Parseval 和 (5) 得

$$
\|(j-L) W_z(j)\|_2
 \le \|k u_z(k)\|_2+H^3\|\Delta^2u_z\|_2
 \ll_A e^{-x} H^{1/2}.
$$

用 Cauchy，配上权 $1+((j-L)/H)^2$，因其倒数之和为 $O(H)$，得到
$\|W_z\|_1\ll_A e^{-x}$。同一个估计给出局部一致可控的行尾。故

$$
F_H(z)=\sum_j W_z(j)f_j
$$

为整函数，并且满足 (6) 的上界。对 $z=(i-L)/H$，在和式中把卷积移到 $f$，得到 $\sum_k\chi(k/H)b_{i-k}(U^* f)_k$。由于 $(U^*f)_k=0$ 对 $k\ge0$ 成立，去掉 $\chi$ 不改变该和，而 $UU^* f=f$。这就证得插值性质。

### 2.3　恢复未观测的尾部

对固定的 $D>0$，当 $n\ge L-DH$ 时，有

$$
\|f\|_\infty\le C_D'\max_{0\le i\le n}|f_i| . \tag{9}
$$

反之，可取一列 $H\to\infty$，令左侧等于 1 而格点上的最大值趋零。由 (6) 和 Montel 定理，取局部一致收敛的子列，极限在 $(-\infty,-D)$ 上为零，因为格距 $1/H$ 趋零且左端 $-L/H\to-\infty$。于是整函数极限恒为零。但是最大模为 1 的序列项必定在 $i>n$，由 (6) 其标准化位置又不超过固定常数。它们留在一个紧区间中，矛盾。

取最佳近似时 $E_n\le1$，所以格点值的模不超过 2。若 $(n-L)/H\to+\infty$，由 (9)、(6) 得 $|f_n|\to0$，故 $E_n\to1$。若该比值趋于有限 $a$，则 (6)、(9) 使最佳近似在标准化坐标下有局部一致收敛的子列，极限 $F$ 在整个实轴上有界，且 $F(x)\to0$ 当 $x\to+\infty$。实轴有界性还用到格点变密，因每个有限实数都有邻近插值点，(9) 控制这些点的值。

## 3　有限问题向极限问题的传递

写 $a_n=(n-L)/H\to a\in\mathbb R$。取沿误差下极限的子列，用上一节得到整函数极限 $F$。对 $x\le a$，取格内邻近点知
$|1-F(x)|\le\liminf E_n$。只余核对 (3) 的支撑。

取 $\psi\in C_c^\infty((0,\infty))$ 实值，$v_k=\psi(k/H)$，$p_i=(Uv)_i$。由第 1 节 $\sum_i f_i p_i=0$。令

$$
x_i=(i-L)/H,\quad
 B_H(t)=B(e^{it/H})e^{-iLt/H},\quad
 \psi_H(t)=\frac1H\sum_k \psi(k/H)e^{ikt/H}.
$$

有

$$
p_i=\frac1{2\pi}\int_{-\pi H}^{\pi H} B_H(t)\psi_H(t)e^{-ix_i t}\,dt .
$$

由 (4)，$B_H(t)\to e^{-it^3/3}$，且 $|B_H|=1$。由 (5)，$|B_H'(t)|\le t^2$。对固定 $t$，$\psi_H(t)\to\widehat\psi(t)$。对 $|t|\le\pi H$，$\psi_H$ 和它的一阶导数都满足任意阶的统一衰减 $O_N((1+|t|)^{-N})$。这是因为相邻差分 $N$ 次带来 $H^{-N}$，而 $|1-e^{it/H}|\ge2|t|/(\pi H)$。导数对应于用 $ix\psi(x)$ 替换 $\psi$。

支配收敛给出 $\sup_i|p_i-\mathcal A\psi(x_i)|\to0$。为处理无限和，还需对尾部统一控制。对上述 Fourier 积分和其频域一阶导数用 Parseval，得

$$
H^{-1}\sum_i(1+x_i^2)|p_i|^2=O_\psi(1).
$$

这里 $B_H\psi_H$ 在区间两端带同一个由平移 $L$ 引入的相位差，恰被指数 $e^{-ix_i t}$ 抵消。或者直接在原圆周上对整数 Fourier 级数用减去 $L$ 的频率算子。因此 $H^{-1}\sum_{|x_i|>D}|p_i|\ll_\psi D^{-1/2}$ 对 $D\ge1$ 成立。

先截到紧区间，再令 $D$ 趋于无穷，得到

$$
0=\lim H^{-1}\sum_i f_i p_i=\int_\mathbb R F(x)\mathcal A\psi(x)\,dx .
$$

即 $\mathcal A^{-1}F$ 的支撑在非正半轴。这证明 $\mathcal E(a)\le\liminf E_n$。

## 4　从极限函数造回有限格点

本节处理反向不等式。主要困难是 (3) 对整条左半轴作一致估计。只核对临界位置的紧区间不足以构造一张完整的表。

### 4.1　先把输入做成左端常值、右端为零的光滑函数

取 (3) 的任意竞争者 $F$，其在 $x\le a$ 的误差上限为 $e$。令 $F_\delta$ 为 $F(x+t)$ 对支撑在 $(\delta,2\delta)$ 的光滑概率密度的平均。则 $q=\mathcal A^{-1}F_\delta$ 在 $[-\delta,\infty)$ 上为零。这里使用了平移与卷积交换。$q$ 和它的所有阶导数有界，因为也可将 $\mathcal A^{-1}$ 施于卷积核，所得是 Schwartz 函数，再与有界的 $F$ 卷积。对 $x\le a+\delta$，有

$$
|1-F_\delta(x)|\le e+o_{\delta\downarrow0}(1)
$$

只需用 $F$ 在 $a$ 的连续性处理新增的一小段。

取 $\chi_R(x)$ 在 $x\le-2R$ 时为零，$x\ge-R$ 时为一，由固定光滑截断按比例放大，值在 $[0,1]$。令
$q_R=1+\chi_R(q-1)$，则 $q_R$ 在远左为 1，在右端仍为零。我们有

$$
\big\|\mathcal A q_R-(1+\chi_R(F_\delta-1))\big\|_\infty=O_\delta(1/R). \tag{10}
$$

为证此式，令 $K$ 的 Fourier 变换为 $e^{-it^3/3}(1+t^2)^{-6}$。它在实轴上及其前三阶导数都绝对可积，所以 $K$ 有有限的绝对一阶矩。写 $\mathcal A f=K*(1-\partial_x^2)^6 f$。对乘积 $\chi_R(q-1)$ 求导，任何落在截断函数上的正阶导数都给 $O(1/R)$。将剩余截断因子移出卷积，损失由 $\|\chi_R'\|_\infty\int |xK(x)|dx$ 乘上有界的导数范数控制。因为 $\mathcal A1=1$，得到 (10)。

### 4.2　整条格线上的一致离散化

现在固定一个光滑实函数 $q$，在远左为 1，在 0 及其右方为零。令 $v_k=q(k/H)$，则 $f_i=(Uv)_i$ 在 $i\ge0$ 上属于 $\mathcal V$。有

$$
\sup_{i\in\mathbb Z}|(Uv)_i-\mathcal A q((i-L)/H)|\longrightarrow0. \tag{11}
$$

令 $l=\lfloor L\rfloor$，$D_k=v_k-v_{k-1}$，$\widehat D_H(t)=\sum_k D_k e^{ikt/H}$。因为 $D_k$ 是 $q'$ 在小格段上的积分，和第 3 节一样，$\widehat D_H$ 在 $[-\pi H,\pi H]$ 上有任意阶统一衰减，并逐点趋于 $\widehat {q'}(t)$。有恒等式

$$
(Uv)_i-v_{i-l}=\frac1{2\pi}\int_{-\pi H}^{\pi H}
 e^{-i(i-l)t/H}
 \frac{B(e^{it/H})e^{-ilt/H}-1}{H(1-e^{it/H})}\widehat D_H(t)\,dt . \tag{12}
$$

因为 $B(1)=1$，$(B(z)-z^l)/(1-z)$ 在单位圆上无奇点，系数绝对可和。对 $D$ 作卷积即得 (12)，避开了对左端常值序列直接取普通 Fourier 和的问题。

分式在 $t\ne0$ 时逐点趋于 $(e^{-it^3/3}-1)/(-it)$。在 $|t|\le1$ 上，分子由 (5) 沿弧积分至多为 $O(|t|/H+|t|^3)$。其余区间内分子不超过 2。因此去掉单位相位后的被积函数在 $L^1$ 中收敛。极限对应于 $(\mathcal A-I)q$，由对 $q'$ 的乘子公式直接得到。收敛一致于所有 $i$。又因 $q$ 一阶导数有界且 $(\mathcal A-I)q$ 是 Schwartz 函数，将 $l$ 换回 $L$ 不影响结论。

把 (11) 用于 $q_R$，先固定 $\delta,R$ 令 $H\to\infty$，再令 $R\to\infty,\delta\downarrow0$。由 (10)，$\limsup E_n\le e$。这证明了每个有限标准化位置上的收敛，并且第 3 节得到的整函数极限就是 (3) 的一个最优解。

## 5　极限严格介于 0 和 1 之间

固定 $a$。存在标准化位置趋于 $a$ 的表，例如一直取 $r=1/2$，增加重数，取最接近 $L+aH$ 的整数 $n$。第 3 节的整函数最优解在 $+\infty$ 趋于零。它不可能在半轴上恒等于 1，故 $\mathcal E(a)>0$。

为证严格小于 1，改用[整数格的有限维对偶](OPENAI-CONDITIONAL.md)。存在实多项式 $A(z)=\sum_{k=0}^n c_k z^k$，使

$$
\sum|c_k|\le1,\qquad B\ \text{的分子整除 }A,\qquad A(1)=E_n.
$$

事实上有限维最大范数下到子空间的距离等于消去该子空间的一范数单位球上对偶配对的最大值。这里消去 $r_j^k k^l$ 等价于在 $r_j$ 处有至少 $m_j$ 重零点。因此在单位圆盘内 $|A|\le|B|$，这是对 $A/B$ 用最大模原理所得。盘外有 $|A(z)|\le|z|^n$。

假设某列 $a_n\to a$ 且 $E_n\to1$。令

$$
G_H(w)=A(e^{w/H})e^{-nw/H}.
$$

在右半平面其模至多 1，在左半平面的固定紧集上由 (4) 有

$$
|G_H(w)|\le\exp\big(-a_n\operatorname{Re}w+\operatorname{Re}(w^3)/3+o(1)\big).
$$

所以有局部一致收敛子列，极限为实系数整函数 $G$，且 $G(0)=1$。对实 $s>0$ 有

$$
|G(s)|\le1,\qquad |G(-s)|\le e^{as-s^3/3}. \tag{13}
$$

另一方面 $\sum_{c_k<0}|c_k|\le(1-E_n)/2\to0$。对任意实 $u$ 和正整数 $j$，

$$
\sum_k c_k\left(2-2\cos((k-n)u/H)\right)^j\ge-4^j(1-E_n)/2 .
$$

展开左侧是 $G_H(i l u)$ 的固定有限线性组合，$-j\le l\le j$。取极限，这个组合非负。令 $u\to0$，除以 $u^{2j}$ 后等于 $G^{(2j)}(0)$。这是因为将同一差分作用在 $e^{w x}$ 时，最低非零项为 $x^{2j}u^{2j}$，其余低次系数全为零。故各偶数阶导数非负。整函数的 Taylor 展开给出 $G(s)+G(-s)\ge2$，与 (13) 在大 $s$ 时矛盾。这一步没有对有符号系数的高次矩直接交换极限。

## 6　两端、连续性和严格递增性

右端 $a_n\to+\infty$ 已由 (9) 得证。左端 $a_n\to-\infty$ 可由同一对偶在 $w$ 平面上估计。令 $s>0$ 满足 $s<-\log r_*$，对 $\log|A(e^w)e^{-nw}|$ 沿 $|w|=s$ 取次调和平均。右半圆上至多为零，左半圆上用 $\log|B(e^w)|-n\operatorname{Re}w$。由 (4) 在零点的幂级数，除一次项外只有正系数的奇次项。$\operatorname{Re}w^j$ 在左半圆上的积分除以 $2\pi$，对奇数 $j$ 等于 $(-1)^{(j+1)/2}s^j/(\pi j)$。故

$$
\log E_n\le
 \frac{-(L-n)s+(\log B(e^s)-Ls)/3}{\pi}. \tag{14}
$$

$E_n=0$ 时直接成立。取 $s=1/H$，由 (4) 知第二项有界，得到 $E_n\to0$。

现在令 $a_j$ 趋于任意有限或无穷位置。对每个 $j$，在固定底数 $1/2$ 的表中选充分大的重数使 $H\ge j$，标准化位置与 $a_j$ 之差小于 $1/j$，且有限误差与 $\mathcal E(a_j)$ 的差小于 $1/j$。这由固定 $a_j$ 时的收敛得出。再用已证明的任意序列收敛，即得 $\mathcal E$ 的连续性和端点极限。按子列取标准化位置在扩展实轴上的极限，于是也得到 (1) 的完整断言。

最后，取 $b<a$，令 $F$ 为 (3) 在 $a$ 处的整函数最优解，$e=\mathcal E(a)>0$。把 $F(x+t)$ 在 $0\le t\le a-b$ 上作均匀平均。所得函数 $F_1$ 仍然可行，在每个 $x\le b$ 处有 $|1-F_1(x)|<e$。若取等，原函数在整个正长度区间上只能恒为同一个边界值，从而处处为常数，这与它在正无穷处趋零及 $e<1$ 矛盾。该严格余量在任一紧区间上一致。

另选第 4.2 节的一个光滑 $q$，则 $F_0=\mathcal A q$ 可行且 $F_0(x)\to1$ 当 $x\to-\infty$。在远左段其误差小于 $e/2$。在余下的紧区间，给 $F_0$ 一个足够小的正权，与 $F_1$ 作凸组合，仍然保持严格余量。这个组合在整个 $x\le b$ 上的误差上确界小于 $e$。所以 $\mathcal E(b)<\mathcal E(a)$。

式 (1) 至 (3) 是解析推导。关于哪些有限代数已经内核重放、对数上界和有限重构行如何计算、怎样读出精确交错点，见[证书与用法](DIGITAL-LATTICE-CERT.md)。
