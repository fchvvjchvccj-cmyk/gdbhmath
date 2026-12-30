# 指数权需要多少次多项式

整理　**Le Cao**　·　[首页](../../README.md) · [总索引](../README.md) · [E19　数位筛与平方比较](../five-research/E.md)

[所有实多项式的临界尺度](DIGITAL-CONTACT.md) · [多个最高点的误差极限](DIGITAL-LOCAL.md) · [大倍率直接计算](DIGITAL-CAYLEY.md) · 临界次数计算器 · 整区间误差证书 · 有限样本 · Lean 交错下界 · [数位筛接口](DIGITAL-MIXED.md) · [复算记录](../worklog/2026-12-27-digit-weights.md)

**问题。** 已知某个取样规则对所有低次多项式保留平均值的双侧常数。将每个点的权重改乘 $\exp(tV(X))$，其中 $X$ 是取值在 $[-1,1]$ 的有界统计量。希望用尽可能少的次数把这种重新加权包含在原有比较中。点上的权重之比可以随规模指数增长。

**答案。** 设 $T_j(\cos\theta)=\cos(j\theta)$，$V=\sum_{j=0}^p a_j T_j$ 是固定实多项式。定义

$$
D_V(x)=\sum_{j=1}^p j a_j T_j(x),\qquad
 \tau(V)=\max_{-1\le x\le1}D_V(x). \tag{1}
$$

对整个区间上的相对误差，临界次数为 $t\tau(V)+o(t)$。当 $t\to\infty$，留任意固定比例的正余量，误差指数趋零。若少固定正比例，最佳误差指数趋向 1。这个结论允许系数有任意符号。它刻画的是用单变量多项式在**整段区间**上一致代替指数权的费用。只需覆盖离散取值、或原分布另有结构时，不能据此排除更便宜的方法。整数值的统计量见[整数格临界曲线](DIGITAL-LATTICE.md)与[代入规则](DIGITAL-LATTICE-CERT.md)。

例如 $V=T_1-T_2/4$ 时，$D_V(x)=3/4-(x-1/2)^2$。直接按各项费用求和得到 $3/2$，联合计算得 $3/4$。另一个常用例子是在 $[0,L]$ 上逼近 $e^x$。令 $x=L(1+y)/2$，常数因子不影响相对误差，故临界次数为 $L/2$。第 4 节还给出误差趋零的准确尺度和最佳误差的渐近等价式。

临界线附近还有更精确的判断。若 $V$ 非常数，记 $m$ 为 $\tau-D_V(\cos\theta)$ 在所有零点处的**最小消失阶**。最佳相对误差趋零，当且仅当 $(d-t\tau)/t^{1/(m+1)}\to+\infty$。对于固定 $0<\epsilon<1$，最低次数为 $t\tau+O_{V,\epsilon}(t^{1/(m+1)})$。证明、平坦峰的例子、计算接触阶的算法及有限上下界见[两圈估计](DIGITAL-CONTACT.md)。这里保留 Fourier 级数法，它还能在第 4 节给出误差的主常数。

随次数变化的指数权属于既有的加权逼近问题。关于极值测度与可逼近性的联系，可参看 [Totik 1999 年的论文](https://www.sciencedirect.com/science/article/pii/S0021904598933196)。关于限制区间与极值多项式，可参看 [Lubinsky 综述第 6 节](https://www.math.auckland.ac.nz/sat/papers/8/8.pdf#page=40)。以下直接用圆周 Fourier 展开证明所需判断，给出明确的误差估计、计算接口和交错证书，不作全球首次的判断。

## 1　怎样把结果接到低次检验上

记

$$
E_d(t,V)=\inf_{\deg Q\le d}\ \max_{-1\le x\le1}|1-e^{-tV(x)}Q(x)|.
$$

若已有可以检验至 $\delta n$ 次的非负多项式比较，令 $X_i$ 是任意次数至多 $r_i$ 且 $|X_i|\le1$ 的统计量。$\sigma_i\ge0$ 固定，项数固定，$F$ 为非负多项式，次数至多 $\eta n$。定义

$$
W=\exp\left(n\sum_i\sigma_i V_i(X_i)\right).
$$

只要

$$
\eta+\sum_i r_i\sigma_i\tau(V_i)<\delta, \tag{2}
$$

同一个比较即可用于 $WF$，常数只需乘 $1+o(1)$。分别用次数略大于 $n\sigma_i\tau(V_i)$ 的多项式逼近各项，再将 $X_i$ 代入。相对误差统一趋零保证乘积仍为正，结论不涉及不同统计量之间的独立性。

若输入是次数至多 $\gamma n$ 的平方比较，取 $F=P^2$，$\deg P\le\eta n$。改为逼近 $W^{1/2}$，只需

$$
\eta+\tfrac12\sum_i r_i\sigma_i\tau(V_i)<\gamma . \tag{3}
$$

代入后再乘 $P$，最后整体平方。也可使用[相关分布下的平方比较](DIGITAL-TILT.md)。因此可以依次进行读位、条件分块采样、指数重加权和多项式平方打分。程序会区分 (2)、(3)，同一项两种模式的评分次数含义不同。

**数值例子。** 对[两条允许的一次式](DIGITAL-SIEVE.md)，取限额 5、筛限 $N^{1/67}$。可用 $\gamma=1/188$ 的平方比较。若 $X$ 是任意有界于 $[-1,1]$ 的一次统计量、$V=T_1-T_2/4$，则可取 $W=\exp(nV(X)/80)$，再乘次数至多 $\lfloor n/2000\rfloor$ 的实多项式的平方。因为

$$
1/2000+3/640=83/16000<1/188.
$$

若先读 $n/72$ 位，再用两组条件独立、条件概率偏差至多 $1/25$ 的分布，可用 $\gamma=1/50000$。同一 $V$ 下可取 $W=\exp(nV(X)/25000)$，再乘 $\lfloor n/250000\rfloor$ 次的平方评分，因为 $19/10^6<1/50000$。以上两例的次数比例都以原始 $n$ 为分母。

### 2.1　把负频率消掉，同时保留实值性

令 $z=e^{i\theta}$，定义

$$
A(z)=\exp\left(t a_0+t\sum_{j=1}^p a_j z^j\right),
 \quad g(z)=z^d\exp\left(\tfrac t2\sum_{j=1}^p a_j(z^{-j}-z^j)\right).
$$

在单位圆上 $|A|=e^{tV(\cos\theta)}$，$g=z^d|A|/A$ 且 $|g|=1$。在 Fourier 系数绝对可和的空间中工作。记 $\|u\|_{\mathcal A}=\sum_k|\widehat u(k)|$，$P_-$ 保留严格负次，定义实线性对合 $Ju=g^2\overline u$。有 $Jg=g$。记

$$
A_-=\|P_-g\|_{\mathcal A},\qquad B_-=\|P_-g^2\|_{\mathcal A}.
$$

若 $B_-<1$，可在仅含负频率的空间中解

$$
h+P_-Jh=P_-g.
$$

原因是 $\bar h$ 只有正频率，故 $\|P_-Jh\|_{\mathcal A}\le B_-\|h\|_{\mathcal A}$，迭代收敛，$\|h\|_{\mathcal A}\le A_-/(1-B_-)$。输入 Laurent 系数全实，解的系数也全实。令 $Y=g-h-Jh$，则 $P_-Y=0,\ JY=Y$。于是

$$
Q=z^{-d}A Y,\qquad
 1-\frac{Q}{|A|}=2\operatorname{Re}(h/g).
$$

$Q$ 为实值，且没有低于 $-d$ 的频率，因此也没有高于 $d$ 的频率。因 Fourier 系数全实，$Q$ 是偶函数，即为 $\cos\theta$ 的至多 $d$ 次实多项式。得到有限界

$$
E_d(t,V)\le\frac{2A_-}{1-B_-}. \tag{4}
$$

这个步骤也适用于其他具有这种解析因子 $A$ 的正偶权，只要 $A,A^{-1}$ 的 Taylor 系数绝对可和、系数实，且相位 $g=z^d|A|/A$ 的 Fourier 系数绝对可和。下面的次数估计针对多项式指数权。仅截断 $g$ 的负频率不能保证 $Q$ 为实值，对合修正用于补齐这一步。

### 2.2　圆周半径与严格余量

取任意 $s>0$，在半径 $e^{-s}$ 上用 Cauchy 公式。令

$$
U(s)=\max_\theta\sum_{j=1}^p a_j\sinh(js)\cos(j\theta),\qquad
 I=ds-tU(s).
$$

则 $|\widehat g(-k)|\le e^{-I-ks}$，$k\ge1$。对 $g^2$ 将 $I$ 换为 $2I$。因此

$$
A_-\le\frac{e^{-I}}{e^s-1},\qquad
 B_-\le\frac{e^{-2I}}{e^s-1}. \tag{5}
$$

对 $0<s\le1/p$，令 $L_3=\sum_j j^3|a_j|$，由 $\sinh u-u\le u^3/5$ 对 $0\le u\le1$ 成立，有

$$
U(s)\le s\tau(V)+s^3 L_3/5 . \tag{6}
$$

这里可将从三次起的幂级数按公比 $1/20$ 放大。若 $d/t$ 大于 $\tau(V)$ 一个固定量，先固定充分小的 $s$，就有 $I\gg t$。

`potential.py`将 $D_V(2y-1)$ 写成 $[0,1]$ 上的 Bernstein 系数。控制点的最大值是上界，两个端点值及 0 的最大值是下界，0 可用是因为 $D_V(\cos\theta)$ 的平均为零。每次在上界最大的区间做有理二分，直到全局上下界间距不超过 $2^{-\mathrm{bits}}$。固定次数下小区间内的控制点与端点差是区间长度的 $O_V(1)$ 倍，这由将多项式在左端的有限 Taylor 展开转成 Bernstein 基可知。因此二分必停。

接入原比较后，程序为每项预留正的次数余量。`order` 规定取 $d=\lceil n\,\mathrm{order}\rceil$，`contour` 给出 $s$，`decay_lower` 给出 $I/n$ 的正下界。将 (5) 的分母换成较小的 $s$ 即可完全以有理参数给出衰减率。多个向上取整只增加固定次数。

## 3　反向估计为何给出同一阈值

设 $Q$ 为正多项式，次数 $m\le d$。设 $\mathcal P_s$ 是圆周上的 Poisson 核，按圆周概率卷积，Fourier 乘子为 $e^{-s|j|}$。定义

$$
\mathcal B_s=(1-s\partial_s)(-\partial_s)\mathcal P_s *,
 \qquad \mathcal B_s(\cos j\theta)=j(1+js)e^{-js}\cos j\theta \quad(j\ge1).
$$

对一切 $s>0$ 有

$$
\mathcal B_s\log Q(\cos\theta)\le m,\qquad
 \|\mathcal B_s f\|_\infty\le (5/s)\|f\|_\infty. \tag{7}
$$

为证第一式，把每个根 $\zeta$ 写成 $(w+w^{-1})/2$，取 $|w|<1$ 的那个原像。根不在 $[-1,1]$ 上。由
$\cos\theta-\zeta=-(1-wz)(1-w/z)/(2w)$，写 $w=e^{-u+i\phi}$，该根对 $\log Q(\cos\theta)$ 的贡献除常数外为

$$
-2\sum_{j\ge1} \frac{\operatorname{Re}(w^j)}{j}\cos j\theta.
$$

于是 $1-(-\partial_s)\mathcal P_s*\log|\cos\theta-\zeta|$ 是 $\mathcal P_{s+u}(\theta\pm\phi)$ 两项的平均。核
$\mathcal P_v(y)=\sinh v/(\cosh v-\cos y)$ 满足
$|\partial_v\log\mathcal P_v|\le1/\sinh v\le1/v$，因为 $|1-\cosh v\cos y|\le\cosh v-\cos y$。再作 $1-s\partial_s$ 后仍非负。逐根相加即得第一式。第二式用同一导数界和

$$
|\partial_s^2\log\mathcal P_s|
 \le \frac1{\sinh^2s}+\frac1{\cosh s-1}\le\frac3{s^2}.
$$

故 $|\partial_s^2\mathcal P_s|\le4\mathcal P_s/s^2$，对卷积核取绝对积分即可。

若相对误差至多 $\epsilon<1$，则 $\log Q-tV$ 减去某个常数后绝对值至多 $M_\epsilon=\tfrac12\log((1+\epsilon)/(1-\epsilon))$。在 $D_V$ 的最大点应用 (7)，利用 $1-(1+u)e^{-u}\le u^2/2$ 得

$$
\boxed{d\ge t\tau(V)-\tfrac12 t L_3 s^2-5M_\epsilon/s.} \tag{8}
$$

取 $s=t^{-1/3}$，固定精度时次数至少为 $t\tau(V)-O_{V,\epsilon}(t^{1/3})$。若 $d/t\le\tau(V)-c$，选固定小 $s$，可得 $M_\epsilon\gg_c t$，即 $1-\epsilon$ 指数小。零多项式给出上界 1。

**临界附近。** 若 $D_V(\cos\theta)$ 的每个全局最大点的二阶导数都严格为负，那么固定 $\epsilon\in(0,1)$ 时所需最小次数为

$$
d_\epsilon(t)=t\tau(V)+O_{V,\epsilon}(t^{1/3}). \tag{9}
$$

下界已有。上界在 (5) 中保留圆周积分。$D_V(\cos\theta)$ 离最大值的差至少是到最近最大点的圆周距离平方乘固定正常数。这由最大点附近的 Taylor 公式及余下紧集上的严格间距得到。于是 (6) 给出的系数上界可再乘 $O_V((ts)^{-1/2})$，对 $g^2$ 也一样。取 $s=t^{-1/3}$ 和 $d\ge t\tau(V)+C t^{1/3}$ 时，这个因子抵消几何和中的 $1/s$。选充分大的 $C$ 即可。若不假定非退化，仅用 (5)、(6)，取 $s=(\log t/t)^{1/3}$，仍得固定误差时的上界 $t\tau(V)+O_V(t^{1/3}(\log t)^{2/3})$。

[两圈估计](DIGITAL-CONTACT.md)消掉了这里的对数损失，亦可处理所有峰都退化时小于 $1/3$ 的指数。

## 4　非负切比雪夫系数时的最佳相对误差

这里进一步给出一个可以检查主常数的结论。假设 $V$ 非常数，$j\ge1$ 时 $a_j\ge0$，且 $\gcd\{j\ge1:a_j>0\}=1$。于是 $\tau=\sum j a_j$。设 $t\to\infty$，$d/t$ 有界，且

$$
(d-t\tau)/t^{1/3}\longrightarrow+\infty .
$$

唯一选择 $s>0$ 使

$$
d=t\sum j a_j\cosh(js),\qquad v=t\sum j^2a_j\sinh(js),\qquad
 I=ds-t\sum a_j\sinh(js).
$$

则有

$$
\boxed{ E_d(t,V)=(1+o(1))\frac{e^{-I}}{\sinh s\,\sqrt{2\pi v}} .} \tag{10}
$$

特别地 $V(x)=x$ 时，$d=t\cosh s,\ v=\sqrt{d^2-t^2},\ I=ds-v$。此时也允许 $d/t$ 不有界。对 $[0,L]$ 上的 $e^x$，代入 $t=L/2$。若正系数的下标有公因数 $m>1$，可先将角度按 $2\pi/m$ 的平移平均。次数不被 $m$ 整除的余弦项消失，权重不变，误差不增。由此约化到 $V(x)=W(T_m(x))$、次数 $\lfloor d/m\rfloor$ 的问题。

### 4.1　负频率尾趋近几何列

设 $q=e^{-s},\ C=e^{-I}/\sqrt{2\pi v}$。将 $g$ 的系数积分移到半径 $q$，得

$$
\widehat g(-k)=\frac{e^{-I-ks}}{2\pi}
 \int_{-\pi}^{\pi} e^{-R(y)}
 \exp\left(i\left[(d+k)y-t\sum a_j\cosh(js)\sin(jy)\right]\right)dy,
$$

其中 $R(y)=t\sum a_j\sinh(js)(1-\cos jy)$。有 $R(y)\gg_V v y^2$。确实在零点附近由 Taylor 公式，在其余部分由正下标互素以及 $s$ 的有界性得到。$s\downarrow0$ 时 $\sinh(js)/s\to j$ 仍成立。仅一个一次项时这是 $1-\cos y\gg y^2$，没有 $s$ 的上界要求。

令 $y=u/\sqrt v$。固定 $u$ 时

$$
R(y)=u^2/2+O_V(u^4/v),\qquad
 |\text{相位}|\le k|u|/\sqrt v+O_V(d|u|^3/v^{3/2}).
$$

在假设下 $v\to\infty,\ d/v^{3/2}\to0,\ s\sqrt v\to\infty$。当 $s$ 趋于零，用 $d-t\tau\asymp ts^2,\ v\asymp ts$ 即知。一次项且 $s$ 无界时，$v\sim d$ 仍满足这三项。由高斯控制收敛，对 $1\le k\le M\max(1,1/s)$，固定 $M$ 时一致有 $\widehat g(-k)=(1+o(1))C q^k$。所有 $k$ 另有 $O_V(C q^k)$ 上界。让 $M$ 增大，故

$$
\sum_{k\ge1}|\widehat g(-k)-Cq^k|=o(C q/(1-q)).
$$

对 $g^2$ 将 $d,t,v,I$ 同时加倍，给出 $B_-=o(1)$。

### 4.2　把首项做成交错误差

令

$$
h_0(z)=\frac{Cq}{1-q^2}\frac{1-qz}{z-q},\qquad H=\frac{Cq}{1-q^2}.
$$

其负频率为 $Cq^k$，常数项为 $-Hq$，圆周上模恒为 $H$，且 $\|h_0\|_{\mathcal A}\le3H$。因 $\bar h_0$ 没有负频率，$\|P_-Jh_0\|_{\mathcal A}\le B_-\|h_0\|_{\mathcal A}=o(H)$。按第 2 节的可逆算子求纯负频率校正 $u$，使

$$
(1+P_-J)u=P_-(g-h_0-Jh_0),\qquad \|u\|_{\mathcal A}=o(H).
$$

用 $h=h_0+u$ 得到次数不超过 $d$ 的实多项式，相对误差为

$$
2H\cos\left(d\theta-t\sum a_j\sin(j\theta)
                 +\arg\frac{z-q}{1-qz}\right)+o(H).
$$

余项在整圆上一致。第一个相位的导数是 $d-tD_V(\cos\theta)>0$，末项的导数为 $(1-q^2)/|z-q|^2>0$。从 $0$ 到 $\pi$ 总相位从 0 增到 $(d+1)\pi$。故有 $d+2$ 个交错点，误差绝对值均至少为 $2H-o(H)$。若另一个 $d$ 次多项式有更小的一致误差，二者之差会在相邻交错点间产生 $d+1$ 个不同的根，矛盾。由于 $2H=C/\sinh s$，得到 (10)。

### 4.3　误差趋零的准确尺度

在本节系数条件下，$E_d(t,V)\to0$ 当且仅当 $(d-t\tau)/t^{1/3}\to+\infty$。充分性来自 (10) 与次数单调性，必要时可先将 $d$ 截到 $\lceil t(\tau+1)\rceil$。

为证必要性，固定足够大的常数 $A$，取 $d_*=\lceil t\tau+A t^{1/3}\rceil$，仍按 4.1 节选取 $s,v,I$。此时 $s\asymp_V\sqrt A\,t^{-1/3},\ v\asymp_V\sqrt A\,t^{2/3}$，$I=O_V(A^{3/2})$。对 $1\le k\le2/s$，有

$$
\widehat g(-k)\gg_V e^{-I-ks}/\sqrt v .
$$

具体地，去掉相位后，积分在 $|y|\le1/\sqrt v$ 的部分至少为 $2e^{-1/2}/\sqrt v$，因为 $R(y)\le v y^2/2$。相位的实部损失由 $1-\cos u\le u^2/2$ 控制，积分至多为 $O_V((d_*^2/v^3+k^2/v)/\sqrt v)$。括号内是 $O_V(A^{-3/2})$，所以选定足够大的 $A$ 即可。

令 $m=\lfloor1/s\rfloor$。对任意次数至多 $d_*$ 的 $Q$，$z^{d_*}Q/A(z)$ 没有负频率。将它与 $g$ 之差乘 $z(1+z+\cdots+z^{m-1})^2/m$ 在圆周平均，乘子的绝对平均为 1，因而

$$
E_{d_*}(t,V)\ge
 \frac1m\left|\sum_{i,j=0}^{m-1}\widehat g(-1-i-j)\right|
 \gg_V m e^{-I-2}/\sqrt v.
$$

右侧对固定的 $A$ 有正下界。若原序列的标准化余量沿某子列有界于上，取更大的固定 $A$ 并用单调性，就不能趋零。

## 5　有限次数的可审计证书

`relative.py`直接寻找最小相对误差的上下界。它有两种参数化方式。

| 输入 | 证书给出的多项式 |
| --- | --- |
| `--length L` | $0\le x\le L$，以 $y=x/L$ 代入 $P(y)$ 近似 $e^x$ |
| `--potential a0,a1,...` | $-1\le x\le1$，以 $y=(x+1)/2$ 代入 $e^{\rm shift}P(y)$ 近似 $e^{V(x)}$ |

$P(y)=\sum_j c_j y^j/S$，`coefficients` 从常数项开始，$S$ 是 `scale`。第二种的 `shift` 为 $a_0-\sum_{j>0}|a_j|$。为核验时只用非负指数，令 $Q(y)=V(2y-1)-\mathrm{shift}$，第一种则用 $Q(y)=Ly$。要包住的误差为 $P(y)e^{-Q(y)}-1$。

**候选。** 在 $d+2$ 个给定的点上令误差正负交替且幅度相同。令 $w_i=\prod_{j\ne i}(y_i-y_j)^{-1}$，则

$$
E=-\frac{\sum_i w_i e^{Q(y_i)}}{\sum_i(-1)^i w_i e^{Q(y_i)}}.
$$

这是插值多项式的 $d+1$ 次系数为零的条件。由前 $d+1$ 个值作差商插值，求新的临界点，再交换。若临界点多于 $d$ 个，按相反符号依次选择，保留尽可能大的最小幅度。候选使用 mpmath。它的求根和收敛判断都不作为证书依据。

**上界。** 临界点来自整数多项式 $D=P'-Q'P$ 清除正分母后的根。`roots` 中的整数对同除以 `grid`，得到严格分离的变号区间。次数本身不足以排除额外根时，把 $D$ 转成 Bernstein 系数。对 $y=u/(1+u)$，$(1+u)^{\deg D}D(y)$ 的升幂系数是 Bernstein 系数乘正二项式系数。由笛卡尔变号法则，变号数是开区间内根数的上界。二分时单独计入恰好等于分割点的根。只有证明根数上界等于已找到的变号区间数，才会接受。多重根或难分离的情形可能使搜索失败。

在每个根区间及两端点，用左端的精确多项式值和区间宽度乘 $\sum j |c_j|/S$ 包住 $P$，同理包住 $Q$。若无法保证 $P$ 在这些区间上为正，就拒绝。对指数先除以二的幂至 $[0,1/2]$，逐项以整数向外取整，余项不超过末项。随后逐次平方并向外取整。这样在所有可能取到极值处都获得了严格有效的闭区间。`error_upper` 是所给多项式的一致相对误差上界。

**下界。** 从上述区间中找出 $d+2$ 个已确定交错符号的见证，取各自离零距离下界的最小值。`error_lower` 对任何同次数实多项式成立。用到的交错根数论证已在 `relative_alternation` 内核重放。只要上下界严格夹住目标精度，就能判定这一次数是否足够。不能用稠密网格上的点值替代全区间核验。

| 目标 | 次数 | 最佳一致相对误差的约值 |
| --- | ---: | ---: |
| $e^x,\ x\in[0,64]$ | 32 | 0.327337760761935 |
| 同上 | 40 | 0.00230552507087217 |
| 同上 | 64 | $8.8090130990\cdot10^{-15}$ |
| $e^{20T_1-5T_2},\ x\in[-1,1]$ | 15 | 0.398173874872273 |
| 同上 | 18 | 0.0886168951737894 |
| 同上 | 25 | 0.000803288574222881 |

**直接求最小整数次数。** 指定 `--target` 时，先以 (1) 估计中心，从这里向可行或不可行的方向倍增步长，再二分。若目标落入某个误差包络内，增加工作精度重新求解。输出包含相邻两份证书，当前次数的误差上界不超过目标，`previous` 的下界严格大于目标。零次已够用时省去后一份。搜索若未能证明严格分离会报错退出。

若 $V$ 的非零正下标的最大公因数为 $h>1$，按第 4 节所说的平均降到 $\lfloor d/h\rfloor$ 次，再以切比雪夫多项式作精确代换。这个降维只用对称性，不要求系数同号。此时实际多项式次数可小于所测试的 `degree`。证明下界时仍需 `degree` 加两个交错点。代入其他统计量时可用实际次数，即 `coefficients` 的长度减一。

| 目标相对误差为 1% | 已证最低次数 | 前一次数的下界大于 | 该次数的上界小于 |
| --- | ---: | ---: | ---: |
| $e^x,\ x\in[0,64]$ | 39 | 0.01022497 | 0.00494289 |
| $e^{20T_1-5T_2}$ | 22 | 0.01226426 | 0.00622069 |
| $e^{4T_2}$ | 14 | 0.03258147 | 0.00851126 |
| $e^{2T_3}$ | 15 | 0.01449612 | 0.00245645 |

对于过大而不适于展开系数的情形，`potential.py --finite`用[非负核和两圈上的概率平均](DIGITAL-CONTACT.md)夹住最低次数。这个选项输入的系数已经包含倍率 $t$。例如 $V=4T_1-T_2/2,\ t=10^9$，目标为 1% 时，所得区间是 $[2\,999\,999\,992,3\,000\,000\,331]$。继续用 [`large_degree.py` 的有理包络和共形求积](DIGITAL-CAYLEY.md)核对相邻次数，最低次数恰为 3,000,000,205。

**接有限样本。** 设已有样本平方比较 $a\mathbb E P^2\le\mathbb E_E P^2\le A\mathbb E P^2$，至多 $d$ 次。若 $Q_i$ 近似第 $i$ 个权的**平方根**，相对误差至多 $\epsilon_i<1$，统计量的次数为 $r_i$、取值在相应区间内，则 $\deg P+\sum_i r_i\deg Q_i\le d$ 时，实际权重乘积 $W$ 满足

$$
a\lambda\,\mathbb E WP^2\le\mathbb E_E WP^2
 \le (A/\lambda)\mathbb E WP^2,\qquad
 \lambda=\prod_i\left(\frac{1-\epsilon_i}{1+\epsilon_i}\right)^2. \tag{11}
$$

这来自将原比较用于 $P\prod_i Q_i$ 后逐点夹逼。若两侧还分别除以相应的 $W$ 均值且 $a>0$，常数变为 $a\lambda^2/A$ 和 $A/(a\lambda^2)$。程序分别报告两套常数。

[24 位样本](../worklog/2026-12-27-digit-weights.md)含 1,017,556 个点。对全体取值在 $[0,2/5]$ 的一次统计量 $X$ 和任意一次评分 $P$，令 $W=e^{2X}$。由一次近似及二次平方比较，(11) 的两端可取 $0.8924,1.1163$，分别按权归一化后可取 $0.7995,1.2508$。这里取的是向外舍入。例子只涉及这一张有限表。

第 2 至 4 节的复分析与渐近等价式是纸面证明。有限证书既不依赖渐近等价式，也不依赖筛法已有有效起点。生成与复核命令、实际精度、上游版本及验证边界见[工作记录](../worklog/2026-12-27-digit-weights.md)。
