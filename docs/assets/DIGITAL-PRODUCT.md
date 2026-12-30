# 独立偏置下低次平方比较的精确分界

整理　**Le Cao**　·　[首页](../../README.md) · [总索引](../README.md) · [E17　数位筛与平方比较](../five-research/E.md)

[适用于一般相互作用的充分条件](DIGITAL-GIBBS.md) · 判定边界 · 接入已有比较 · 有限点集 · [复算记录](../worklog/2026-12-27-digit-weights.md)

## 1　什么能从原比较中推出

令 $\mu$ 为 $n$ 个符号位的均匀概率。原有取样规则用 $0\le g_n\le B_n$ 表示，其中 $B_n$ 至多为 $n$ 的一个固定次幂，且对任意实多项式 $Q$，

$$
a\mathbb E_\mu Q^2\le\mathbb E_\mu g_n Q^2\le A\mathbb E_\mu Q^2
 \qquad\text{只要 }\deg Q\le\lfloor\gamma n\rfloor. \tag{1}
$$

假定 $a,A$ 是固定正常数，$0<\gamma<1/2$。给定 $0\le\delta\le1/2,\ 0\le\eta<1$，考虑所有独立分布 $\nu$，各位取 $+1$ 的概率任取在 $[1/2-\delta,1/2+\delta]$。目标是对所有 $\deg P\le\lfloor\eta n\rfloor$ 仍有

$$
(a-o(1))\mathbb E_\nu P^2\le\mathbb E_\nu g_nP^2
 \le(A+o(1))\mathbb E_\nu P^2. \tag{2}
$$

**精确判据。** 若 $\eta\le\gamma$，定义

$$
\delta_*=\sqrt{\gamma(1-\gamma)}(1-2\eta)
 -\sqrt{\eta(1-\eta)}(1-2\gamma). \tag{3}
$$

从 (1) 和密度上界能对全类保证 (2)，当且仅当

$$
\boxed{\quad\eta\le\gamma,\quad
   \delta<\delta_*\quad\text{或}\quad
   \eta=\gamma,\ \delta=0 .\quad} \tag{4}
$$

最后一项只是均匀分布本身。除去它，等号 $\delta=\delta_*$ 也可能失败。失败的含义很强。存在原比较两端都能取 $1+o(1)$ 的例子，使新比较的**上界系数趋于无穷**。反例可使 $B_n$ 的增长慢于任意预先给定的发散上界。第 5 节还把反例转换成等权点集。这些反例作用在抽象取样规则上，不说明某个特定筛余集失效。正向结论还允许 $\log(1+B_n)=o(n)$。

例如 $\gamma=1/188$，$\eta=1/2000$ 时，$\delta_*$ 在 $0.0505482606399470$ 与 $0.0505482606399471$ 之间。于是概率区间 $[0.45,0.55]$ 可行。当 $\gamma=1/5,\eta=1/17$，有 $\delta_*=18/85$，这是非平凡的等号例子。程序先作符号检查再平方两次判定 (3)，边界不靠浮点阈值。

### 2.1　角度相加

写

$$
p=\tfrac12-\sqrt{\tfrac14-\delta^2},\qquad
 \alpha_u=\arcsin\sqrt u .
$$

那么 $\sin(2\alpha_p)=2\delta$。由正弦差角公式，在 $\eta\le\gamma<1/2$ 下，严格条件恰好是 $\alpha_p+\alpha_\eta<\alpha_\gamma$。此时

$$
\Psi(p,\eta)=(\sqrt{p(1-\eta)}+\sqrt{(1-p)\eta})^2<\gamma .
$$

在每一位取按 $\nu_i$ 正交归一的常数和一次函数。乘 $h=\sqrt{d\nu/d\mu}$ 之后，它们在均匀空间中变为两个正交单位向量。原常数转到的方向和均匀常数的夹角正弦平方为 $p_i=1/2-\sqrt{\nu_i(+1)\nu_i(-1)}\le p$。逐位张量基下，$hP$ 至多有 $\deg P$ 个位置用了第二个向量。均匀 Walsh 次数算子 $N$ 的每一项只作用一位，因而作用一次，第二个向量出现次数增加至多一。由[二维投影估计](DIGITAL-GIBBS.md)可知，在至多 $vn$ 个第二向量的子空间上，$N/n$ 的压缩范数至多 $\Psi(p,v)$。

选 $\lambda>0$ 使 $q=\Psi(p,\eta+\lambda)<\gamma$，$m=\lfloor\lambda n\rfloor$。在上述子空间内可以连续应用压缩算子 $m$ 次，结果与直接作用 $(N/n)^m$ 完全相同。因此

$$
\sum_{|S|>\lfloor\gamma n\rfloor}|\widehat{hP}(S)|^2
 \le (q/\gamma)^{2m}\mathbb E_\nu P^2. \tag{5}
$$

再用[投影比较](DIGITAL-TILT.md)即得 (2)。自由位数不足 $n$ 时，充分条件仍成立，可补入公平位。原假设下若只控制 $\sum_i p_i\le pn$，(5) 也成立，因为二维投影估计只用到该和的上界。允许某些位确定时，任选正交补即可，乘 $h$ 后的多项式仍支撑在所需层数内。反向例子只用同分布的位，因此在只给平均费用时也是精确分界，只需将 (3) 中的偏差取为 $\delta=\sqrt{p(1-p)}$。程序可直接用 `--mean-cost` 检验。

### 2.2　短表上的逐层上界

下面保留早期的逐层估计，便于核对改进幅度。现行[有限算法](DIGITAL-PROJECTION.md)直接求最坏截断误差。若还保留点集，可用[同阶矩阵](DIGITAL-CENTERED.md)继续收紧。原次数接近临界线时，所需的精确余量分别见[固定评分次数](DIGITAL-WINDOW.md)和[线性评分次数](DIGITAL-SHARP.md)。

在 $n$ 位的具体点集上，记原平方比较的最高次数为 $D$，评分次数 $d\le D$。各 $p_i\le p$ 时，张量基变换矩阵的 $(S,T)$ 元的绝对值不超过 $p^{|S\triangle T|/2}$。若有退化概率，常数方向乘平方根后仍为单位向量，补任一正交向量即可。$hP$ 仍在所需的低层空间。

对 $k>D,\ j\le d$，取 $|S|=k, |T|=j$ 的块。给定 $T$，上述非负上界的列和是

$$
b_{k,j}=p^{(k-j)/2}
 \sum_{i=\max(0,j+k-n)}^j \binom ji\binom{n-j}{k-i}p^{j-i}.
$$

所有行和相等，等于 $b_{k,j}\binom nj/\binom nk$。由 Cauchy，算子范数平方至多为最大行和与最大列和之积。对每一输出层用一次 Cauchy，再对输出层求和，截断损失的平方比例至多

$$
\epsilon=\min\left(1,\sum_{k>D,\ j\le d}
   \frac{\binom nj}{\binom nk} b_{k,j}^2\right). \tag{6}
$$

令 $B=2^n/|E|$，$g=B1_E$。对原输入 $a,A$，由三角不等式，(2) 的有限版常数可取

$$
a'=(\sqrt{a(1-\epsilon)}-\sqrt{B\epsilon})_+^2,\qquad
 A'=\min\big(B,(\sqrt A+\sqrt{B\epsilon})^2\big).
$$

$P=1$ 也受此控制，所以若 $a'>0$，改用 $\nu$ 在 $E$ 上的条件概率，比较常数为 $a'/A',A'/a'$。在[24 位的实例](../worklog/2026-12-27-digit-weights.md)中，$D=2,d=1,\delta=1/20$，(6) 给出 $\epsilon<0.005085$。第一套常数可取 $0.4512,1.7563$，按条件概率归一后可取 $0.2569,3.8919$。这一步只使用原表的整数矩阵证书和有理运算。

## 3　越过分界时的反例

先说明严格越界的情形。记 $X=\sum_i x_i$，在均匀分布的正交基中，$X$ 的各项切换一个位置的常数向量与符号向量。对次数至多 $u n$ 的归一向量 $v$，设其频谱中每位被选概率为 $v_i$。则

$$
|\langle v,Xv\rangle|/n\le \frac2n\sum_i\sqrt{v_i(1-v_i)}
 \le 2\sqrt{u(1-u)}\qquad(0\le u<1/2).
$$

这是对每位的两个分量用 Cauchy 后，再用凹性和 $\sum v_i\le un$。记 $x_0=2\sqrt{\gamma(1-\gamma)}$。对任意常数 $y>x_0$ 和 $\deg Q\le\gamma n$，

$$
\mathbb E_\mu 1_{\{X>ny\}}Q^2\le e^{-c n}\mathbb E_\mu Q^2 . \tag{7}
$$

选 $\gamma<u<1/2$ 使右侧压缩范数界小于 $y$。乘 $X$ 每次至多增加一次，故可连续取 $\lfloor (u-\gamma)n\rfloor$ 阶矩来证 (7)。

设 $\eta\le\gamma,\ \delta>\delta_*$。可以取 $0\le b\le 2\delta,\ b<1$ 和 $0\le\beta\le\eta$，使

$$
2\alpha_\gamma<\arcsin b+2\alpha_\beta<\pi/2 .
$$

若 $\eta>0$ 可令 $\beta<\eta$，若 $\eta=0$ 则 $\beta=0$。若 $\eta>\gamma$，直接取 $b=0,\ \gamma<\beta<\min(\eta,1/2)$。令 $\nu$ 为各位均值为 $b$ 的乘积分布。在每位 $L^2(\nu_i)$ 中取单位向量

$$
v_i=\sqrt{1-\beta}+\sqrt\beta\,(x_i-b)/\sqrt{1-b^2}.
$$

于是 $v^2\nu$ 仍为乘积，其中 $v=\prod_i v_i$，每位均值为

$$
x_1=b(1-2\beta)+2\sqrt{(1-b^2)\beta(1-\beta)}
     =\sin(\arcsin b+2\alpha_\beta)>x_0.
$$

$v$ 的次数分布为 $\mathrm{Bin}(n,\beta)$。故向 $\lfloor\eta n\rfloor$ 次以下投影并归一，得到与 $v$ 的二范数距离趋零的 $P$。若 $\beta=\eta=0$，直接取 $P=1$。取 $x_0<y<x_1$，由大数定律 $\mathbb E_\nu 1_{\{X>ny\}}P^2\to1$，而 (7) 控制所有原评分。故 $g_n=1+K_n1_{\{X>ny\}}$ 给出反例，$K_n\to\infty$ 可任意慢。

## 4　为何正偏置处的等号也不够

这里 $0\le\eta<\gamma<1/2,\quad b=2\delta_*>0$。上一节的两个位置恰好重合，需要比较同一位置附近的指数矩。下面给出证明所需的精度。

### 4.1　一位矩阵及其指数率

记 $\nu_b$ 为均值 $b$ 的同分布独立位。对 $0\le u<1/2$ 设

$$
M_{b,u}(t)=
 \max_{\deg P\le\lfloor un\rfloor,\ \mathbb E_{\nu_b}P^2=1}
 \mathbb E_{\nu_b}e^{tX}P^2 .
$$

先设 $u>0$。令 $r=1-2u,\ s=2\sqrt{u(1-u)},\ c=\sqrt{1-b^2},\ x=r b+s c$，并要求 $r c>b s$。这对 $(b,u)=(0,\gamma)$ 及 $(2\delta_*,\eta)$ 都成立，此时 $x=x_0$。令

$$
z=\operatorname{arcsinh}\left(\frac{r c\sinh t}{s\sqrt{1+c^2\sinh^2 t}}\right)
   -\operatorname{artanh}(b\tanh t),\qquad
 h=\operatorname{arcsinh}\frac{c\sinh t}{s},\quad F_{b,u}(t)=h-r z .
$$

当 $t>0$ 足够小，$z=t(rc/s-b)+O(t^3)>0$。在每位的常数和归一化一次基上，置

$$
L_t=\begin{pmatrix}\cosh t+b\sinh t&c\sinh t\\c\sinh t&\cosh t-b\sinh t\end{pmatrix},\quad
 D_z=\operatorname{diag}(1,e^{-z}),\qquad B=D_z L_t D_z.
$$

$L_t$ 是乘 $e^{tx_i}$ 的矩阵。$B$ 的行列式为 $e^{-2z}$，迹的一半为
$e^{-z}(\cosh t\cosh z+b\sinh t\sinh z)=e^{-z}\cosh h$，故两个特征值为 $e^{-z\pm h}$。最大特征值的正单位特征向量为 $(\sqrt{1-u},\sqrt u)$。例如，两对角元之差除以特征值差为

$$
\frac{\cosh t\sinh z+b\sinh t\cosh z}{\sinh h}=r .
$$

在阶数至多 $\lfloor un\rfloor$ 的张量基上，$(D_z^{-1})^{\otimes n}$ 的范数至多 $e^{zun}$。因此

$$
M_{b,u}(t)\le e^{n F_{b,u}(t)} . \tag{8}
$$

### 4.2　在临界附近保留足够大的下界

取 $t\downarrow0,\ nt^3\to\infty$。有一个只依赖 $b,u$ 的常数 $C_2>0$ 使

$$
M_{b,u}(t)\ge C_2(nt^3)^{-1/2}e^{nF_{b,u}(t)}. \tag{9}
$$

关键是保留靠近 $un$ 的许多层。只用一个次数层会损失 $n$ 的幂，无法覆盖任意缓慢发散的密度上界。

将 $B$ 除以最大特征值，得到 $e^{-2h}I+(1-e^{-2h})vv^{\mathsf T}$，其中 $v=(\sqrt{1-u},\sqrt u)$。在正交基下标的零一空间中，用 $\mathrm{diag}(v)$ 作相似变换，正好是以概率 $a_t=1-e^{-2h}\asymp t$ 重新按参数 $u$ 抽取该下标，否则保持原值的转移矩阵。

令 $W$ 为整数区间 $[\lfloor un\rfloor-\lfloor1/t\rfloor,\lfloor un\rfloor]$。把 $v^{\otimes n}$ 限制在总下标数 $Z\in W$ 的那些坐标并归一化，得到向量 $w$。归一化矩阵的张量幂在 $w$ 上的二次型为
$\Pr(Z'\in W\mid Z\in W)$，其中 $Z'$ 为各位独立经过上述转移后的总数，初始位为独立 $\mathrm{Ber}(u)$。取 (8) 中的测试向量为 $D_z^{\otimes n}w$ 再归一化，它支撑在所需层内，平方范数在归一化前至多为 $e^{-2z(un-1-1/t)}$。于是只需给该条件概率证明下界 $C_3/\sqrt{nt^3}$，因为 $z/t$ 有界。

给定 $Z=k\in W$，有 $Z'=k+U-V$，其中

$$
U\sim\mathrm{Bin}(n-k,a_t u),\qquad V\sim\mathrm{Bin}(k,a_t(1-u))
$$

独立。两者均值和方差均与 $nt$ 同阶，且 $|\mathbb E(Z'\mid k)-k|=a_t|un-k|=O(1)$。以至少 $3/4$ 的概率，$V$ 离其均值不超过两倍标准差。对这样的 $V$，每一个使 $Z'\in W$ 的目标 $U$ 都离其均值至多 $C_4\sqrt{nt}$，因为 $1/t=o(\sqrt{nt})$。

在这个范围中，$U$ 的每个整数质量至少为 $C_5/\sqrt{nt}$。确实，切比雪夫不等式先在两倍标准差内给出一个这样的点。再沿相邻点用二项质量比 $(m-j)p'/((j+1)(1-p'))$，其中 $m=n-k,\ p'=a_t u$。该比在所需区间为 $1+O(1/\sqrt{nt})$，连乘 $O(\sqrt{nt})$ 次只损失常数。最后对 $|W|\asymp1/t$ 个目标求和即得 (9)。

### 4.3　三次项不同与截断

对 $u>0$，直接微分得

$$
F'_{b,u}(t)=\frac{rb+cs\cosh t\sqrt{1+c^2\sinh^2 t/s^2}}{1+c^2\sinh^2 t}.
$$

利用 $s^2+c^2-2cs x=1-x^2$，展开为

$$
F_{b,u}(t)=x t+\frac{c(1-x^2)}{6s}t^3+O(t^5). \tag{10}
$$

设 $F_0=F_{0,\gamma},F_1=F_{b,\eta}$。等号处的一次项相同，而 $F_1$ 的三次系数更大，因为 $cx_0-s=b(cr-bs)>0$，其中 $r,s$ 取自 $\eta$。两步代数见 `gibbs_cubic` 与 `gibbs_gain`。若 $\eta=0$，直接用 $P=1$，

$$
F_1(t)=\log(\cosh t+b\sinh t)=x_0t+(1-b^2)t^2/2+O(t^3),
 \qquad M_{b,0}(t)=e^{nF_1(t)} .
$$

因此对 $j=3$（$\eta>0$）或 $j=2$（$\eta=0$），有 $F_1(t)-F_0(t)=\kappa t^j+o(t^j)$，其中 $\kappa>0$。取 $l_n\to\infty,\ l_n=o(n)$，$t=(l_n/n)^{1/j}$，令

$$
H_n=\exp(tX-nF_0(t)).
$$

由 (8)，对 (1) 中的单位评分 $Q$ 有 $\mathbb E_\mu H_n Q^2\le1$。由 (9) 或零次公式，存在目标次数内的归一化 $P$ 使 $\mathbb E_{\nu_b}H_n P^2\ge\exp((\kappa+o(1))l_n)$。同一个 $P$ 由 (8) 在 $2t$ 处的界可得

$$
\mathbb E_{\nu_b}H_n^2 P^2\le \exp(n(F_1(2t)-2F_0(t)))\le \exp(C_6 l_n).
$$

固定足够大的 $C_6>0$，取

$$
g_n=1+\frac1{l_n}\min\big(H_n,\exp((C_6+1)l_n)\big).
$$

截断损失在目标平均中至多 $e^{-l_n}$，因为 $\min(u,B)\ge u-u^2/B$。因此原平方比较在 $[1,1+1/l_n]$ 内，而目标上界发散。任给发散上界，可让 $l_n$ 增长足够慢使 $g_n$ 始终在上界内（有限个初值可另取均匀分布）。若要求 $\mathbb E_\mu g_n=1$，除以其均值即可。这样也完成了对 (4) 等号的检验。

## 5　将反例取为等权点集

分界的必要性在一个更窄的类上仍然成立。可以取

$$
g_n=\frac{2^n}{|E_n|}1_{E_n},
$$

即所有入选点权重相同。甚至对任给 $B_n\to\infty$，可令 $2^n/|E_n|\sim B_n$，这里取 $B_n$ 至多为多项式。当 $\eta>0$，用 $\nu$ 在 $E_n$ 上的条件概率替换取样规则，目标比较仍然可以失败。$\eta=0$ 时两侧若分别归一化，常数评分的比较恒为等号，必要性针对的是原始质量。

**舍入。** 用第 3 或 4 节的反例 $g$，使 $g\le B_n$ 且 $\mathbb E_\mu g=1+o(1)$。令各点独立以概率 $g(x)/B_n$ 入选，得到 $\widetilde g=B_n1_E$。写 $d=\lfloor\gamma n\rfloor,\ D=\sum_{i\le d}\binom ni$，$\phi(x)$ 为所有次数至多 $d$ 的 Walsh 字符列向量，令

$$
A_x=2^{-n}\phi(x)\phi(x)^{\mathsf T},\quad
 \sum_x A_x=I,\quad A_x^2=\omega A_x,\quad \omega=D/2^n.
$$

因为 $\gamma<1/2$，$\omega$ 指数小，例如在二项式展开中取 $z=\gamma/(1-\gamma)$，有 $D\le(1+z)^n z^{-\gamma n}$。

有

$$
\mathbb E\left\|\sum_x(\widetilde g(x)-g(x))A_x\right\|
 \le B_n\sqrt{\pi/2}\ D^{1/(2n)}\sqrt{2n\omega}. \tag{11}
$$

给出直接证明。引入独立副本，利用范数凸性，用两份入选指标之差替换居中指标。差的联合分布在逐项独立变号下不变。给定两份指标，把它们的差吸入对称矩阵 $C_x$，有 $\sum_x C_x^2\preceq\omega I$。独立随机符号乘以独立标准正态绝对值即为标准正态，后者绝对值的均值为 $\sqrt{2/\pi}$。再用一次 Jensen，剩下只要控制 $Z=\sum_x G_x C_x$，其中 $G_x$ 为独立标准正态。

由一维正态分部积分，对 $m\ge1$，

$$
\mathbb E\operatorname{tr} Z^{2m}
 =\sum_x\sum_{j=0}^{2m-2}\mathbb E\operatorname{tr}(C_x Z^j C_x Z^{2m-2-j})
 \le(2m-1)\omega\,\mathbb E\operatorname{tr} Z^{2m-2}.
$$

在 $Z$ 的特征基中，逐项用加权算术几何平均把 $|\lambda_i|^j|\lambda_l|^{2m-2-j}$ 控制在两个 $(2m-2)$ 次幂的加权平均内。乘以 $|(C_x)_{il}|^2$ 并求和，利用对称性，每个 $j$ 的贡献至多是 $\operatorname{tr}(C_x^2 Z^{2m-2})$。$m=1$ 可直接求和。迭代至 $m=n$，用 $\|Z\|^{2n}\le\operatorname{tr} Z^{2n}$ 即得 (11)。

故以 $1-e^{-\Omega(n)}$ 的概率，所有原平方评分的比较误差都只增加 $o(1)$。常数评分给出 $B_n|E|/2^n=1+o(1)$。目标评分按 $\nu$ 归一，其 $\widetilde g$ 加权平均的期望仍然发散，坏事件对期望的贡献至多 $B_ne^{-\Omega(n)}$。所以有一列好点集使目标平均发散。除以实际的 $B_n|E|/2^n$ 不影响结论。

若 $\eta>0$，第 3 节可以取 $b<x_0$，并令 $y>x_0$，所以 $\mathbb E_{\nu_b}g=1+o(1)$，这是二项式大偏差估计的直接结果。第 4 节此时也有 $b<x_0$，且 $\log\mathbb E_{\nu_b}e^{t x_i}=bt+O(t^2)$，故同样成立。又因

$$
\operatorname{Var}\big(\mathbb E_{\nu_b}\widetilde g\big)
 \le B_n^2\sum_x\nu_b(x)^2=B_n^2((1+b^2)/2)^n,
$$

可把 $\mathbb E_{\nu_b}\widetilde g=1+o(1)$ 同时放入好事件。按目标分布下的条件概率归一化也不能恢复统一的平方比较。

## 6　工具核对了哪些部分

`gibbs.py` 计算 (3) 的有理外包和精确位置。令式 (3) 两项分别为 $\sqrt a,\sqrt b$。先检查 $a-b-\delta^2$ 的符号，再将其平方与 $4b\delta^2$ 比较即可。`position` 为 `inside`、`boundary` 或 `outside`。`guaranteed` 对平凡等号单独处理。只有可行时，`tilt.py` 才给出矩阶和尾比，供进一步叠加 `potential.py` 中的正权。

`gram.py` 已改用[精确截断及两端投影](DIGITAL-PROJECTION.md)，可与逐点相对逼近串联。第 2.2 节中相同的 24 位表，条件平均的区间由 $[0.2569,3.8919]$ 收紧到 $[0.4348,1.8945]$，加 `--centered 4` 后可取 $[0.9447,1.0553]$。式 (6) 及上述有限保证均要求逐位上界。给定平均费用的充分性只用于 (5)。分界反例的矩阵特征值、三次展开和阶数窗口均有独立核算步骤，关于极限的论证见本文，未完整形式化。
