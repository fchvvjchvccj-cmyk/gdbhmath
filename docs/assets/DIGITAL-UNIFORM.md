# 从常数到线性次数共用的一条尾部公式

整理　**Le Cao**　·　[首页](../../README.md) · [总索引](../README.md) · [E32　数位筛与平方比较](../five-research/E.md)

[有限投影](DIGITAL-PROJECTION.md) · [积分与固定比例](DIGITAL-EDGE.md) · [任意次数的实际增量](DIGITAL-ALL-DEGREES.md) · 计算器 · [复算](../worklog/2026-12-27-digit-weights.md)

设 $\Psi(u,a)=(\sqrt{u(1-a)}+\sqrt{(1-u)a})^2$。考虑[有限极值](DIGITAL-PROJECTION.md) $R(n,u,d,D)$，即以参数 $u$ 的二项分布为底，次数至多 $d$ 的全部非零一元多项式平方在 $k>D$ 上的最大质量比例。它也等于二元旋转在相应层间的算子范数平方。

下文 $u$ 可取在 $(0,1)$ 的固定紧子区间，$a=d/n$ 满足 $0\le a\le1-u-c_0$，其中 $c_0>0$ 固定。允许 $d$ 任意依赖 $n$，包括固定、与 $\log n$ 同阶、次线性增长、线性增长和不同规模交替出现。所有 $o(1)$ 在所述范围内沿任意满足条件的序列成立。

## 1　公式和反解

定义

$$
\beta=\Psi(u,a),\qquad l=\sqrt{u(1-u)},\qquad g=\sqrt{\beta(1-\beta)},\qquad
 V=\sqrt{n l g},\qquad m=\frac{d l(1-a)}g.
$$

$m$ 可为非整数。对 $z>0$，记

$$
\begin{aligned}
 H&=\sqrt{z^2+4m},& c&=\frac{2z}{H+z},\\
 T(z)&=\frac{zH}2-2m\,\operatorname{arsinh}\frac{z}{2\sqrt m},
 &C_d&=\sqrt{d/m}\,(d/e)^d/d!,\\
 K(z)&=n\beta+V(H-2\sqrt m),&
 h(z)&=V/z .
 \end{aligned} \tag{1}
$$

$d=0$ 时取 $T=z^2/2,\ C_0=1$，其余各式直接可用。特别地 $c=1$。令

$$
\mathscr L(z)=T(z)+\log\left(\sqrt{2\pi}\, z c^2/C_d\right).
$$

因 $T'(z)=z^2/H>0$ 且 $c$ 不减，$\mathscr L$ 从负无穷严格递增至正无穷。

**统一尾部。** 给定 $B\to\infty,\ L=\log B=O(\log n)$，用唯一正解 $\mathscr L(z)=L$。对任意有界实数 $t$ 和 $D=K(z)+th(z)+O(1)$，

$$
\boxed{B R(n,u,d,D)=e^{-t}+o(1).} \tag{2}
$$

特别地，要把投影损失压到 $\epsilon/B$ 以内，$\epsilon>0$ 固定，最低 $D$ 为

$$
K(z)-h(z)\log\epsilon+o(h(z)).
$$

此处 $h(z)\to\infty$。这是一个给出精确主位移的渐近式。确定相邻整数仍应用有限界。公式也可写成

$$
R(n,u,d,K(z)+O(1))\sim
 \frac{C_d}{\sqrt{2\pi}\,z c^2}e^{-T(z)}\qquad
 \big(T(z)\to\infty,\ T(z)=O(\log n)\big). \tag{3}
$$

已有两个端点都包含在内。固定 $d$ 时 $z\to\infty$，令 $y=(K(z)-nu)/(\sqrt n\,l)$，则 $y^2=z^2+4d+o(1)$，(3) 变为 $y^{2d-1}e^{-y^2/2}/(d!\sqrt{2\pi})$。若 $a$ 有正下界，记 $\sigma^3=l\beta(1-\beta)/\sqrt{a(1-a)}$，则

$$
K(z)=n\beta+xw+\frac{\log C_*}{2b}h_0+o(h_0),\quad
 h(z)\sim h_0/(2b), \tag{4}
$$

其中 $x=(3/4)^{2/3}\sigma$，$b=3/(4x)$，$C_*=1/(12\pi)$，$h_0=(n/(L-\log L))^{1/3},\ w=h_0(L-\log L)$。这也可由[线性次数的尾部 (2)](DIGITAL-EDGE.md)及 (2) 在两侧夹逼得到。对 $d$ 与 $L$ 同阶时，不能直接套用其中任意一个端点。

## 2　将鞍点改用一个实参数表示

以下先设 $d\ge1$。写 $s=\sqrt u,\ b_0=\sqrt{1-u}$，$\tau=\sqrt{a/(1-a)}$。记 $\zeta>0$ 由

$$
z=2\sqrt m\sinh\zeta
$$

决定，则 $H=2\sqrt m\cosh\zeta,\ c=1-e^{-2\zeta}$，且

$$
T=m(\sinh(2\zeta)-2\zeta),\qquad
 v=K(z)/n=u+(1-2u)a+2l\sqrt{a(1-a)}\cosh\zeta. \tag{5}
$$

令 $t_\pm=\tau e^{\pm\zeta}$，$f(t)=\log((s+b_0t)/(b_0-st))$。在[积分公式第 2、4 节](DIGITAL-EDGE.md)中，旋转参数改记为 $u$，行列比例分别为 $v$、$a$。外侧圆半径 $r$、最优指数 $I$、二阶导数 $J$、行列衰减率 $\xi,\zeta$ 满足

$$
\begin{aligned}
 \log r&= f(t_+),&
 2\xi&= f(t_+)-f(t_-),\\
 J&=l(1-a)(s+b_0t_+)(b_0-st_+)(1-e^{-2\zeta}),&
 dI&=\xi\,dv-\zeta\,da.
 \end{aligned} \tag{6}
$$

的确，$A_1=u+lt_+,\ A_2=1-u+l/t_+$。加权和 $(1-a)A_1+a A_2$ 为 $v$，还可分解成 $(1-a)(s+b_0t_+)(s+b_0t_-)$，$1-v$ 同理。代入即给出 (6)。$f'(\tau)=(1-a)/g$。这里的 $dI$ 是微分。

### 2.1　参数范围与统一误差

$m\asymp d$。对所有 $T\to\infty,\ T=O(\log n)$，有

$$
\begin{array}{ll}
 0<\zeta\le1:\quad T\asymp d\zeta^3,\quad c\asymp\zeta,\\
 \zeta\ge1:\quad T\asymp d e^{2\zeta},\quad c\asymp1.
 \end{array}
$$

另一方面，$\sqrt{2\pi}\,z c^2/C_d\asymp d\sinh\zeta\,c^2$，因为 $\sqrt{2\pi d}(d/e)^d/d!$ 上下有固定正界。第一种范围该量与 $T$ 同阶，第二种与 $\sqrt{dT}$ 同阶。故 $\mathscr L(z)=L\to\infty$ 等价于在相应解上 $T=L+O(\log L)$，其中 $T$ 有界时 $\mathscr L$ 有统一上界。两种范围同时有

$$
v-\beta=O(\sqrt{T/n}),\qquad h(z)\asymp
 \begin{cases}
 \sqrt n\,d^{-1/6}T^{-1/3}&(0<\zeta\le1),\\
 \sqrt{n/T}&(\zeta\ge1).
 \end{cases} \tag{7}
$$

并且 $K(z)-n\beta\asymp Th(z)$。$t_\pm-\tau=o(1)$，$t_+$ 与 $b_0/s$ 相隔固定距离，$J\sim l g c$。这些结论也说明 (6) 有定义。

为得到指数的加性 $o(1)$，对 $f$ 的对称差商在中点 $\tau\cosh\zeta$ 展开。其与 $f'(\tau)$ 的误差为 $O(\tau(\cosh\zeta-1)+\tau^2\sinh^2\zeta)$，第二项同样为 $O(v-\beta)$，因为 $\tau(1+\cosh\zeta)$ 有界。于是

$$
\xi=\frac{\sqrt{a(1-a)}}g\sinh\zeta\big(1+O(v-\beta)\big)
 =\frac{z}{2V}\big(1+O(v-\beta)\big).
$$

在 (5) 中保持 $a$ 不变，从 $\zeta=0$ 积分 $\xi\,dv$，得到

$$
2nI=T\big(1+O(v-\beta)\big)=T+o(1). \tag{8}
$$

这里用到 $T^{3/2}/\sqrt n\to0$。同时 $nI$ 在 $k=nv$ 变化一个单位时的导数为 $\xi=o(1)$。

对 $z$ 作小变动，$dK/dT=V/z=h(z)$，而 $d\log z/dT=H/z^3=O(1/T)$，$0\le d\log c/d\log z\le1$。在 $T$ 改变有界量时 $h$ 的相对变化为 $o(1)$，对数前因子只改 $o(1)$。所以只要证明 (3)，便得到 (2)，并可将非整数切口换成最近的整数。$d=0$ 时这些微分关系也成立，(3) 直接由[固定次数式 (4)](DIGITAL-WINDOW.md)对二项尾部的同一证明得到，Stirling 余项对 $u$ 一致。

## 3　对整个角块的相对误差

沿用[旋转矩阵 (3)](DIGITAL-EDGE.md)的 $M_{kj}$，首行 $k_0$、末列 $d$，记 $v=k_0/n$。取 $k_0=K(z)+O(1)$ 时可重新按 (1) 选 $z$ 使 $K(z)=k_0$，由前节只改 $o(1)$ 的对数。下面的比较在算子范数及 Hilbert–Schmidt 范数下都成立，

$$
M_{k_0+i,d-j}=
 M_{k_0,d}\exp(-\xi i-\zeta j)+\mathcal E_{ij},
 \quad
 \|\mathcal E\|_{\rm HS}=o\!\left(
 \frac{M_{k_0,d}}{\sqrt{(1-e^{-2\xi})(1-e^{-2\zeta})}}\right).
 \tag{9}
$$

这里 $i,j\ge0$，越界的所求矩阵以零补齐。这个断言指全对称链，足以求出 $R$，还将在[实际增量](DIGITAL-ALL-DEGREES.md)中用于每条不同的链。

### 3.1　不能略掉小阶乘的误差

令 $c_d=\sqrt{2\pi d}(d/e)^d/d!$。在首行末列处有

$$
M_{k_0,d}^2\sim
 \frac{c_d}{2\pi n l\sqrt{a(1-a)}\, c}\,e^{-2nI}. \tag{10}
$$

将指数 $e^{-nI}$ 提出后，归一二项系数的剩余前因子平方为
$(1+O(1/n))\,c_d\sqrt{v(1-v)/(a(1-a))}$，
因为 $n-d,k_0,n-k_0$ 都与 $n$ 同阶，只有 $d!$ 可能不能用 Stirling 主项替换。

在最优圆上按 $\theta=y/\sqrt{nJ}$ 换元。由[模平方估计 (4)](DIGITAL-EDGE.md)，全圆受到 $e^{-c_1y^2}$ 支配。首项为 $e^{-y^2/2}$，需要检查当 $a$ 很小时，对数展开仍有统一余项。在 $|\theta|\le c_2 t_+$ 上可用两个线性因子的连续对数，三阶导数总界为 $C(1+a/t_+^3)$，因为第二因子的对数导数规模为 $O(1/t_+)$。此时 $t_+\sqrt{nJ}\asymp\sqrt{d c}\, e^\zeta\to\infty$，而

$$
\frac{1+a/t_+^3}{\sqrt n\,J^{3/2}}
 \le C\left(\frac1{\sqrt{n c^3}}+
        \frac{e^{-3\zeta}}{\sqrt{d c^3}}\right)\longrightarrow0.
$$

在 $\zeta\le1$ 时用 $d\zeta^3\asymp T$，否则用 $de^{2\zeta}\asymp T$。支配收敛给出归一积分 $\sim1/\sqrt{2\pi nJ}$ 且为正，代入 $J\sim l g c$ 得 (10)。

### 3.2　局部的一致性

当 $i\le C/\xi,\ j\le C/\zeta$，若 $\zeta\to\infty$ 则只有 $j=0$。否则 $d\to\infty$，$j/d=o(1)$。由[鞍点单调性](DIGITAL-EDGE.md)，沿这段变化 $\xi,\zeta$ 只增。只要 $v$ 与 1 保持固定间隔，$J\gg c$，这是因 (6) 中 $(b_0-st_+)$ 有固定正下界，由 $1-v$ 的分解得到。还可由该文的导数式得到界

$$
|\partial_v\xi|\le C'/c,\quad
 |\partial_a\xi|=|\partial_v\zeta|\le C'/(t_+c),\quad
 |\partial_a\zeta|\le C'(1/a+1/(t_+^2 c)).
$$

当 $\zeta$ 有界时 $t_+\gg\sqrt a$，这里 $a$ 可用初值。曲率带来的指数误差至多

$$
C''\frac{i^2+j^2/a}{n c}=O(1/T).
$$

当 $\zeta\to\infty$ 只需第一项，仍是 $O(1/T)$。同时 $\zeta$ 有界时，变化量为 $O(1/(d\zeta c))=o(\zeta)$，故 $c$ 的相对变化趋零。若 $\zeta\to\infty$，$c$ 本身趋于一。这样 $nI$ 的增量恰为 $\xi i+\zeta j+o(1)$，其余前因子相对变化趋零。(10) 的证明在新位置仍适用，因为 (8) 的主指数只改变有界量，或直接用同样的 $d,c,t_+$ 估计。局部秩一近似得证。

### 3.3　尾部的维数常数

先看 $k/n$ 与 1 相隔固定正数的区域。对 $j\le d$，将[指数凸性界 (9)](DIGITAL-EDGE.md)和圆周模长估计应用于各项，得到

$$
|M_{k_0+i,d-j}|\le C M_{k_0,d}
       \left(\frac d{d-j+1}\right)^{1/4}e^{-\xi i-\zeta j}. \tag{11}
$$

常数可吸收 $j=0$ 时的固定比值。这里 Stirling 上界用 $d-j+1$ 替代可能为零的 $d-j$。当 $j=d$，单个二项列可直接用 $J=v(1-v)$，指数也由连续性给出。因 $d\zeta\to\infty$ 且 $d\zeta\gg d^{2/3}$，$(d/(d-j+1))^{1/4}$ 可被 $C e^{\zeta j/2}$ 吸收。事实上 $j\le d/2$ 时本就有界，余下用 $\zeta j\ge d\zeta/2$。当 $k/n$ 接近一时，与边缘有固定正间隔，指数 $I$ 一致为正，故这部分总平方和与主项相比可忽略。此处用到 $T=O(\log n)$。

因此 (11) 对角块外侧给出可求和的几何界。先在 $\xi i+\zeta j\le C$ 上用第 3.2 节，再令 $C\to\infty$ 即得 (9)。两方向的有效长度均被实际矩阵覆盖，因为 $(n-k_0)\xi\to\infty,\ d\zeta\to\infty$。计算秩一矩阵的平方范数，

$$
R\sim\frac{M_{k_0,d}^2}{2\xi c}
 \sim\frac{c_d e^{-T}}{4\pi m\sinh\zeta\, c^2}
 =\frac{C_d e^{-T}}{\sqrt{2\pi}\,z c^2}.
$$

得到 (3)。对数中的 $c^2$ 有两种来源，一次是单个矩阵元的高斯前因子，另一次是对末端列求和。忽略任意一次都不能同时处理固定和线性两个端点。

## 4　改变链起点时的估计

以下仍取 $d\to\infty$，且 $a\to0$。设同一个切口 $k_0$，将 $n,d,k_0$ 分别改成 $n-2j,d-j,k_0-j$，即取[第 $j$ 层开始的链](DIGITAL-SHARP.md)。相应的平方范数记为 $R_j$。有

- 如果 $\zeta$ 有界，对 $0\le j\le C/\zeta$，$R_j/R_0=e^{-2\zeta j}(1+o(1))$。
- 如果 $\zeta\to\infty$，则 $R_1/R_0\to0$。

在证明中暂令 $j$ 连续变化。用 $N=n-2j,\ a_j=(d-j)/N,\ v_j=(k_0-j)/N$ 记新的参数，带下标的鞍点量均在此处计算。由 (6)，

$$
\frac{d}{dj}(N I_j)=-2I_j+(1-2a_j)\zeta_j+(2v_j-1)\xi_j . \tag{12}
$$

若 $\zeta$ 有界，由 (5) 微分，$\zeta_j$ 在这段的相对变化为 $O_C(1/(d\zeta^3))=o(1)$。细节是 $\cosh\zeta_j$ 的改变量为 $O_C(j/d)$，先由此和 $\cosh\zeta-1\gg\zeta^2$ 保证仍在可比范围，再比较双曲余弦的导数。在这段上 $\xi_j/\zeta_j=O(\sqrt a)$，$I_j/\zeta_j=O(a)$。所以 (12) 等于 $(1+o(1))\zeta$。所有前因子的相对变化趋零，第一条成立。若 $\zeta\to\infty$，只需 $0\le j\le1$。由 (5)，$\cosh\zeta_j/\cosh\zeta=1+O(1/d)$，$\zeta_j=\zeta+o(1)$，$\xi_j=o(1)$，$I_j=O(T/n)$。故 (12) 的积分趋于正无穷，前因子之比有界。对新参数仍有 $T_j\asymp T$，可用 (9)、(10) 比较。

所有更晚的链可由前面的链控制，理由是插入一个反对称对保持旋转、双边层数同时增加一。特别地，在 $\zeta$ 有界时可在 $j=\lceil C/\zeta\rceil$ 切去后续各链，使算子范数至多 $O(e^{-C})$ 倍主尺度。这里逐次取 $n\to\infty$ 再令 $C\to\infty$，对有界而不趋于零的 $\zeta$ 允许把常数窗口再加一列。

## 5　数值区间约束的是公式值

计算器在 `--cost` 模式输出 $K,h$ 和 $K-h\log(\text{gain})$。在 `--product` 模式，按[实际增量 (2)](DIGITAL-ALL-DEGREES.md)计算 $D_*,H_*$ 和 $D_*-H_*\log(\text{gain})$。这些区间**没有包含渐近定理的余项**，因此标记为 `asymptotic-only`。需要在给定整数上核验 $R$ 时另用[三对角法](DIGITAL-PROJECTION.md)或[压缩法](DIGITAL-COMPRESSED.md)。

定点计算以 $q=2^b$ 作公分母，四则运算及整数开方分别向两端舍入。对数先提出二的幂，对 $1\le x\le2$ 用

$$
y=(x-1)/(x+1),\qquad
 \log x=2\sum_{j\ge0}y^{2j+1}/(2j+1).
$$

保留 $k=\lfloor(b+7)/3\rfloor$ 项后尾和至多 $3\cdot3^{-2k-1}\le1/q$。若先发现下一幂的上端不超过一个单位，余项可按该上端的三倍计。负指数按正指数的倒数计算，若 $x<-(b+1)$ 则 $0<e^x<1/q$。$\pi$、指数和大阶乘的余项同[二项尾部第 4 节](DIGITAL-PROJECTION.md)。当 $1\le d\le2b$ 直接取整数 $d!$，更大时把 $\log C_d$ 写成 $-\tfrac12\log(2\pi m)-\rho(d)$，其中 $\rho$ 为对数 Stirling 余项。

十进制 Newton 法只产生初值。复核时用给定的二进制有理端点分别验证 $\mathscr L(z)-\log B$ 的严格负号和正号，借助单调性得到根的区间。用 $V z^2/(H+2\sqrt m)$ 计算位移，避免大数相减。

在实际增量公式中还须精确计算 $\lfloor n\beta\rfloor$。对整数 $0\le k\le n/2$，令 $x=n/2-k,\ y=4\delta^2 d(n-d),\ z'=(n-2d)^2(1/4-\delta^2)$。则 $n\beta\ge k$ 等价于 $x+\sqrt y\ge\sqrt{z'}$，也就等价于 $t=z'-x^2-y\le0$ 或 $4x^2 y\ge t^2$。二分全用有理运算，恰在整数的情况也包含在内。
