# 线性次数的截断误差、整数修正和指数尾部

整理　**Le Cao**　·　[首页](../../README.md) · [总索引](../README.md) · [E26　数位筛与平方比较](../five-research/E.md)

[精确有限算法](DIGITAL-PROJECTION.md) · [固定评分次数](DIGITAL-WINDOW.md) · [实际平方平均的精确余量](DIGITAL-SHARP.md) · 曲线核验 · 有限判定 · [复算记录](../worklog/2026-12-27-digit-weights.md)

## 1　直接可用的公式

令 $R=R(n,p,d,D)$ 为[精确有限损失 (1)](DIGITAL-PROJECTION.md)。本篇假设 $(p,a)$ 留在 $0<p<1,\ 0<a<1-p$ 内的任一紧集，其中 $a=d/n$。记

$$
\begin{aligned}
 \beta&=\Psi(p,a)=(\sqrt{p(1-a)}+\sqrt{(1-p)a})^2,\\
 \sigma^3&=\frac{\sqrt{p(1-p)}\,\beta(1-\beta)}{\sqrt{a(1-a)}},
 &h&=\sigma n^{1/3},\\
 \kappa&=1-p+\sqrt{p(1-p)(1-a)/a},&
 z&=(D+1-n\beta)/h .
 \end{aligned}
$$

令 $H_s$ 是半轴 $L^2(0,\infty)$ 上核为 $\operatorname{Ai}(s+x+y)$ 的算子，$\mathcal R(s)=\|H_s\|^2$。$\mathcal R$ 从 1 严格递减到 0。在任一有界的 $z$ 区间上，

$$
\boxed{R=\mathcal R(z-\kappa/h)+O(h^{-2}).} \tag{1}
$$

因此对固定 $\epsilon\in(0,1)$，若 $T=n\beta+h\,\mathcal R^{-1}(\epsilon)+\kappa-1$，使 $R\le\epsilon$ 的最小截断次数在 $\lceil T-C/h\rceil$ 与 $\lceil T+C/h\rceil$ 之间，$C$ 为足够大的常数。只在无法忽略舍入影响时才需要保留这两端。实际整数判定用有限算法，不依赖未知的 $C$。

在右尾 $z\to+\infty,\ z=o(n^{4/15})$，

$$
\boxed{R\sim \frac{\exp(-4z^{3/2}/3)}{16\pi z^{3/2}}.} \tag{2}
$$

第 4 节还给出 $D/n$ 与 $\beta$ 有固定正间隔时的等价式。当 $z\to-\infty$ 时，由次数单调性和 (1) 可知 $R\to1$。

曲线程序的有理外包给出

$$
0.03055701264195870627<\mathcal R(0)<0.03055701264195870635.
$$

例如各位概率偏差不超过 $3/10$ 时，$p=1/10$。取 $a=1/50$，则 $\beta=1/5$，$h^3=12n/35$，$\kappa=3$。在 $n=630000,\ D=125999$ 时 $z=0$，有限损失约 $0.03403354$，用 $-\kappa/h=-1/20$ 得 $0.03405477$。两者之差约 $2.12\cdot10^{-5}$。

Krawtchouk 核的 Airy 极限与离散正交多项式集成的关系可参阅 [Johansson](https://arxiv.org/abs/math/0306216)。下文针对 (1) 的算子范数、常数修正和大偏差前因子直接推导。涉及的 Airy 函数性质见 [DLMF 积分表示](https://dlmf.nist.gov/9.5)和[渐近式](https://dlmf.nist.gov/9.7)。$\mathcal R$ 和[均匀相对逼近的曲线](DIGITAL-CURVE.md)用到相近的积分算子，但一个取平方范数，一个解决一致逼近问题。

## 2　系数积分和鞍点

写 $s=\sqrt p,\ c=\sqrt{1-p}$，对输入下标 $j$ 和输出下标 $k$ 记 $u=j/n,\ v=k/n$。由[对称约化](DIGITAL-PROJECTION.md)，$R$ 恰好是下列矩阵在 $j\le d,\ k\ge D+1$ 这块上的算子范数平方，

$$
M_{kj}=\sqrt{\binom nj/\binom nk}\ [x^k]\,(c+sx)^{n-j}(cx-s)^j. \tag{3}
$$

因为在对称张量上，把每个第二坐标记为变量 $x$，归一化的第 $j$ 层对应 $\sqrt{\binom nj}x^j$，旋转后即得 (3)。

令 $E(u)=-u\log u-(1-u)\log(1-u)$，在 $r>s/c$ 上取

$$
F(u,v,r)=\tfrac12(E(u)-E(v))+(1-u)\log(c+sr)+u\log(cr-s)-v\log r .
$$

把 $r$ 换为 $re^{i\theta}$，靠近零角度使用连续对数，积分时则始终用原多项式。对数半径的导数记为下标 $w$。令

$$
A_1=\frac{sr}{c+sr},\qquad A_2=\frac{cr}{cr-s},\qquad
 b(r)=(1-u)A_1+u A_2 .
$$

于是 $F_w=b(r)-v$，$F_{ww}=(1-u)A_1(1-A_1)+u A_2(1-A_2)$。记 $\beta_u=\Psi(p,u)$，$r_u=\sqrt{\beta_u/(1-\beta_u)}$，$\sigma_u$ 为将 $a$ 换成 $u$ 后的尺度常数。对于 $0<u<1-p$，

$$
c+s r_u=\sqrt{(1-u)/(1-\beta_u)},\qquad
 c r_u-s=\sqrt{u/(1-\beta_u)} .
$$

因此 $b(r_u)=\beta_u$，$F_{ww}(r_u)=0$。对 $r>r_u$ 有 $F_{ww}>0$，由 $(cr-s)/(c+sr)>\sqrt{u/(1-u)}$ 得到。$b(r)$ 此时严格增至 1，故对 $v>\beta_u$ 有唯一外侧鞍点。

**圆周的绝对值。** 将 (3) 的两个因子的模平方除以正实点处的值，分别得到 $1-2A_i(1-A_i)(1-\cos\theta)$。由 $1+x\le e^x$，整圈的相对模不超过

$$
\exp(-nF_{ww}(1-\cos\theta)). \tag{4}
$$

在 $u,v$ 均远离 0 和 1 时，除去 $e^{nF}$ 的积分，Stirling 公式给出的剩余前因子为

$$
(1+O(n^{-1}))\left(\frac{v(1-v)}{u(1-u)}\right)^{1/4}. \tag{5}
$$

在端点也可用 $\sqrt{n+1}$ 粗界，因为 $\binom nj e^{-nE(u)}$ 介于 $1/(n+1)$ 和 1，这正是参数 $u$ 的二项分布的众数质量。

**四次项。** 由 $\partial_w A_i=A_i(1-A_i)$，在 $r=r_u$ 有

$$
F_{www}=2\sigma_u^3,\qquad
 F_{wwww}=-\frac{6\sigma_u^6}{\beta_u(1-\beta_u)} .
$$

具体地，加权后的两项二阶导数为 $\pm sc\sqrt{\beta_u(1-\beta_u)}$，$A_2-A_1=\sqrt{\beta_u(1-\beta_u)}/\sqrt{u(1-u)}$，$1-A_1-A_2=-sc/\sqrt{u(1-u)}$。故

$$
F(u,v,r_u e^w)=\tfrac12 D_{\rm KL}(v\Vert\beta_u)
 -(v-\beta_u)w+\sigma_u^3 w^3/3
 -\frac{\sigma_u^6w^4}{4\beta_u(1-\beta_u)}+O(|w|^5). \tag{6}
$$

这里 $D_{\rm KL}(v\Vert b)=v\log(v/b)+(1-v)\log((1-v)/(1-b))$。当 $u,p$ 留在开始给定的紧域内，复邻域和余项常数均可取一致。

## 3　把半个格宽和四次项同时保留

先看 $u$ 靠近 $a$，令 $h_u=\sigma_u n^{1/3}$，$x=(k-n\beta_u)/h_u$，$g_u=sc/\sqrt{u(1-u)}$。取圆周半径为 $r_u e^{1/h_u}$，用 $\zeta=1+i h_u\theta$ 作变量。在 $x$ 下方有界且 $x=O(\log h)$ 的范围内，(6) 的指数 $nF$ 为

$$
\zeta^3/3-x\zeta +\frac{g_u}{4h_u}(x^2-\zeta^4)
 +O\!\left(h_u^{-2}(1+|x|^3+|\zeta|^5)\right).
$$

这是因为相对熵的二次项正好给出 $g_u x^2/(4h_u)$。令 $\beta'_u=\sqrt{\beta_u(1-\beta_u)/(u(1-u))}$。由 (4) 及 (5)，

$$
\frac{h_u M_{kj}}{\sqrt{\beta'_u}}=
 \operatorname{Ai}(x)-\frac{g_u}{2h_u}\operatorname{Ai}'(x)
 +O\big(h_u^{-2}(1+|x|)^8 e^{-x}\big). \tag{7}
$$

事实上第一项在 $\Re\zeta=1$ 上按 $d\zeta/(2\pi i)$ 积分给出 $\operatorname{Ai}(x)$，四次项用 $\operatorname{Ai}^{(4)}=x^2\operatorname{Ai}+2\operatorname{Ai}'$。可先限 $|\Im\zeta|\le h_u^{1/12}$，指数展开到一阶后的误差由高斯乘固定多项式控制。其余部分在 (4) 中用 $F_{ww}\asymp h_u^{-1}$，给出可忽略的高斯尾。前因子从 $v$ 换成 $\beta_u$ 的误差为 $O((1+|x|)h_u^{-2})$。

记 $k_0=D+1,\ \ell=k-k_0\ge0,\ m=d-j\ge0$。用步长 $\Delta_1=1/h,\ \Delta_2=\beta'_a/h$ 分别将两端序列等距嵌入半轴上的分段常值函数。对应矩阵核是 $M_{kj}/\sqrt{\Delta_1\Delta_2}$。当 $(\ell+m)/h=O(\log h)$ 时，写 $y=(\ell+m)/h$，就有

$$
x=z+\ell\Delta_1+m\Delta_2+O((1+y)^2/h^2),
 \qquad
 \frac{h\sqrt{\beta'_u}}{h_u\sqrt{\beta'_a}}=1+O(y/h^2).
$$

代回 (7)，把网格点换到各自的中点，得到矩阵核

$$
\operatorname{Ai}\left(z-\frac{\kappa}{h}
   +(\ell+\tfrac12)\Delta_1+(m+\tfrac12)\Delta_2\right)
 +O\big(h^{-2}(1+y)^{10}e^{-c_1 y}\big),
$$

其中

$$
\kappa=\frac{1+\beta'_a+g_a}{2}
 =1-p+\sqrt{p(1-p)(1-a)/a}.
$$

给出所用的尾界。在 $v-\beta_u=\omega>0$ 较小且 $u$ 在固定小邻域内时，取 $w=c_2\sqrt\omega$，$c_2$ 为足够小的正数，由 (6) 有 $F\le-c_3\omega^{3/2}$。当 $y$ 足够大时 $\omega\gg y/h^2$，因 $\beta'$ 有正下界。因此 $y>C_4\log h$ 的这部分矩阵即使用 $\sqrt{n+1}$ 及至多 $(n+1)^2$ 个元素计，平方和也比任意负幂小。剩下与 $(a,\beta)$ 分离的区域满足 $v-\beta_u\ge c_5>0$，用下一节的外侧鞍点界，或在分离区域的近边先取固定小正 $w$ 再用鞍点单调性，得到一致指数衰减。Airy 核自身的尾部同样可忽略。

将中点值换成相应矩形内的平均值，只付同阶误差，因核的二阶导数在右端指数衰减。每格误差的平方乘面积求和，得到 Hilbert–Schmidt 误差 $O(h^{-2})$。最后，令 $P,Q$ 为两个半轴上向格子常值函数的正交投影，$H=H_{z-\kappa/h}$。由核的一阶偏导平方可积，$\|(1-P)H\|,\ \|H(1-Q)\|=O(h^{-1})$，在每格上用积分与 Cauchy 即可。先在值域正交分解，再对伴随同样做，有

$$
0\le\|H\|^2-\|P H Q\|^2
 \le\|(1-P)H\|^2+\|P H(1-Q)\|^2=O(h^{-2}).
$$

所以换到分段常值后的平方范数也保留二阶精度，证得 (1)。

## 4　右尾的等价式，包括固定比例的大偏差

取 $b=(D+1)/n>\beta$，$b$ 与 1 保持固定距离，且 $z\to\infty$。在第 2 节取 $u=a,v=b$ 及唯一外侧鞍点 $r$。令

$$
I=-F(a,b,r),\quad J=F_{ww}(a,b,r),\qquad
 \xi=\log\left(r\sqrt{(1-b)/b}\right),\quad
 \zeta=\log\left(\frac{cr-s}{c+sr}\sqrt{\frac{1-a}a}\right).
$$

则

$$
\boxed{R\sim
 \sqrt{\frac{b(1-b)}{a(1-a)}}\
 \frac{e^{-2nI}}{2\pi n J(1-e^{-2\xi})(1-e^{-2\zeta})}.} \tag{8}
$$

**鞍点单调性。** 让 $a,b$ 改为 $u,v$，在外侧解上对最优指数微分，$\partial_v I=\xi,\ \partial_u I=-\zeta$。在 $v=\beta_u$ 处两者都为零。$J=v(1-v)-u(1-u)(A_2-A_1)^2$，所以

$$
\partial_v\xi=1/J-1/(2v(1-v))>0,\quad
 -\partial_u\xi=\partial_v\zeta=(A_2-A_1)/J>0,\quad
 -\partial_u\zeta=1/(2u(1-u))+(A_2-A_1)^2/J>0.
$$

因而 $I,\xi,\zeta$ 在外侧均严格正。对 $k\ge k_0,\ j\le d$ 有

$$
nI(j/n,k/n)\ge nI(a,b)+\xi\ell+\zeta m. \tag{9}
$$

端点 $u=0$ 或 $v=1$ 用连续极限即可，前者在 $v>p$ 时取 $A_1=v$，后者令 $r\to\infty$。这也证明上一节在分离区域所用的指数衰减。更具体地，$I$ 从 $v=\beta_u$ 到右侧严格增加，故在 $0\le u\le a,\ v-\beta_u\ge c_5$ 的闭集上有一致正下界。

**局部积分。** 写 $\tau=\sqrt{b-\beta}$。在假定范围内 $J,\xi,\zeta\asymp\tau$，临近边界时由 (6) 以及 $b(r)=b$ 得到，离开边界后用连续性。因 $n\tau^3\to\infty$，(4) 配合 $\theta=w/\sqrt{nJ}$，给出以 $e^{-c_6 w^2}$ 为上界的支配收敛，三次误差在固定 $w$ 上为 $O((nJ^3)^{-1/2}|w|^3)$。于是

$$
M_{k_0,d}\sim
 \left(\frac{b(1-b)}{a(1-a)}\right)^{1/4}\frac{e^{-nI}}{\sqrt{2\pi nJ}} .
$$

这对 $\ell+m\le C/\tau$ 的格点也一致成立，只需在对应参数重新取鞍点。上述偏导显示指数线性化的总误差为 $O_C(1/(n\tau^3))$，$J$ 的相对变化也在同一量级，因为 $J$ 的一阶偏导为 $O(1/\tau)$。因此局部矩阵等价于秩一矩阵

$$
M_{k_0,d}e^{-\xi\ell-\zeta m}.
$$

在参数保持于内部的其余区域，用 (4) 控制积分为 $O((n\tau)^{-1/2})$，再用 (9)。该区域中 $\ell+m>C/\tau$ 的平方和相对秩一主项为 $O(e^{-c_7 C})$。靠近外边界时 $\ell+m\gg n$，粗前因子 $\sqrt{n+1}$ 已足够。令 $C\to\infty$，Hilbert–Schmidt 误差相对秩一矩阵的范数趋零。计算两条几何级数即得 (8)。

当 $b-\beta=\tau^2\to0$ 时，令 $w_0=\tau/\sigma^{3/2}$。由 (6)，鞍点的对数位移为 $w_0+O(w_0^2)$。将位移用 $w_0$ 替换，因前三次部分在该点导数为零，只付 $O(w_0^5)$。相对熵的二次项和四次项恰好抵消，故

$$
I=\tfrac23\sigma^3 w_0^3+O(w_0^5),\quad
 J\sim2\sigma^3 w_0,\quad \xi\sim w_0,\quad\zeta\sim\beta'_a w_0 .
$$

于是 $n\sigma^3 w_0^3=z^{3/2}$，$n w_0^5=O(n^{-2/3}z^{5/2})$，(8) 给出 (2)。这一步若只保留到三次项而不核对抵消，会损失一部分可用范围。

## 5　临界函数的严格单调性和反解

$H_s$ 自伴且为 Hilbert–Schmidt 算子。它在整个实轴上的对应变换是一次反射配合模为 1 的 Fourier 乘子，故范数至多 1。把实轴变量两端各移 $s/2$，正半轴的算子正好是将全轴 Airy 变换限制在 $[s/2,\infty)$ 两次。由投影强收敛及右端衰减，$s\to-\infty,+\infty$ 时 $\mathcal R$ 分别趋向 1、0。若两个不同位置范数相等，将较小半轴上的极大向量补零，输出必在多出的开区间上为零。输出整函数，故处处零，矛盾。整函数性由核在复紧集平移后向右仍一致快速衰减得到。

为从 (1) 得到 $O(1/h)$ 的次数误差，还需排除逆函数斜率无穷大。下面给出证明。令 $A=H_s^2$，$f_s(x)=\operatorname{Ai}(s+x)$，对核的中间积分求导得到 $A'=-f_s\otimes f_s$。微分表达式

$$
\mathcal L_s y=(xy')'-x(x+s)y
$$

在核的两变量上给出相同结果，这是 Airy 方程的直接推论。对光滑且连同各阶导数在右端快速衰减的函数，零点的边界项有因子 $x$，所以 $\mathcal L_s$ 对称并与 $H_s,A$ 交换。任一非零特征值的特征函数都由积分表达式得到上述光滑性及整函数性。无需在全空间上指定微分算子的自伴定义域。

任取 $A$ 的正特征值对应的有限维特征空间，$\mathcal L_s$ 在上面可正交对角化。其每个非零特征函数的零点处函数值非零，因为将微分方程按幂级数比较，第 $j+1$ 个系数乘 $(j+1)^2$ 后由之前的系数唯一决定。相同特征值的解析解因此也至多一维。因为 $H_s$ 与两者都交换，每个这样的单位向量 $\phi$ 满足 $H_s\phi=\lambda\phi,\ \lambda\ne0$，从而 $\langle f_s,\phi\rangle=\lambda\phi(0)\ne0$。

现固定该空间的两个 $\mathcal L_s$ 特征向量 $\phi,\psi$，对交换等式 $\langle\mathcal L_u\phi,H_u^2\psi\rangle=\langle H_u^2\phi,\mathcal L_u\psi\rangle$ 在 $u=s$ 处求导。$\mathcal L_u'$ 的两项因 $A$ 的特征值相同而相消，余下为

$$
(\mu_\phi-\mu_\psi)\langle f_s,\phi\rangle\langle f_s,\psi\rangle=0 .
$$

故该特征空间只能一维。特别地，最大特征值单重，取单位特征向量 $\phi_s$，得到

$$
\mathcal R'(s)=-|\langle f_s,\phi_s\rangle|^2<0.
$$

这也可用相邻两点的最大向量分别测试 Rayleigh 商来证。连续紧算子族在单重点附近的单位最大向量可调符号使之连续，直接由谱隙和范数连续性得到。以上论证给出 (1) 后关于反解和取整的结论。

## 6　如何核对数值

程序沿用[曲线求积第 3、4 节](DIGITAL-CURVE.md)的有理指数、积分误差和有限正交投影。此处只用单倍相位 $\exp(i(sz+z^3/3))$，故在高度 $v$ 取 $M(v)=\exp(v^3/3-sv)$。步长 $1/12$，保留 $-84\le j\le84$，$a_j=1-ij/12$。核只依赖两变量之和，系数密度在正半轴上的一范数误差控制算子范数，因为每一行和每一列的绝对积分都不大于该值。

将第 $j$ 项 $e^{-a_j x}$ 投影到前 $N$ 个 $\sqrt{2b}e^{-bx}L_l(2bx)$，这里 $b=2$，$N$ 默认为 144。投影系数和尾部二范数分别为

$$
\frac{\sqrt{2b}}{a_j+b}\left(\frac{a_j-b}{a_j+b}\right)^l,\qquad
 \frac1{\sqrt2}\left|\frac{a_j-b}{a_j+b}\right|^N .
$$

因此共用核验函数取 `dilation=2, doubled=False`，所得实对称矩阵 $T$ 按 $10^{28}$ 缩放并给出 $\|T-H_s\|\le e$。以下按已除去缩放的矩阵书写。

取整数试探向量后归一为 $v$，令 $l=\|Tv\|^2,\ m=\|T^2v\|^2,\ q=\operatorname{tr}(T^2)$。$\|T\|^2$ 在 $[l,q]$ 内。若 $2l>q$，则上界还能取 $l+(m-l^2)/(2l-q)$。因为除最大特征值外，$T^2$ 的特征值都不超过 $q-l$。对任一自伴矩阵 $A$，若除最大值 $M$ 外特征值都不超过 $b<\langle v,Av\rangle=c$，则

$$
0\ge\langle v,(M-A)(A-b)v\rangle=(M-c)(c-b)-(\|Av\|^2-c^2).
$$

代入即得。

在负移位较大处也可对 $T$ 和 $-T$ 分别取正 Rayleigh 商 $l_+,l_-$。除最大、最小特征值外，其余特征值绝对值至多 $\sqrt{q-l_+^2-l_-^2}$。在相应方向上小于试探商时就用上式，否则用平方和扣去对侧下界。两方向各取上界后取平方的较大者。两种办法的向量都只为选参，重算只用整数乘法和有理数比较。若得 $\|T\|^2\le U$，换回 $H_s$ 至多再付 $e(2\sqrt U+e)$。程序向外取整至 $10^{-22}$，没有断言任意移位都能达到这个精度。

## 7　转回原取样规则能说明什么

取 $B\to\infty$ 至多多项式增长，$L=\log B$。由 (2)，当

$$
4z^{3/2}/3=L-\log L+c+o(1)
$$

时，$B R\to e^{-c}/(12\pi)$。特别地，原次数在 $n\beta$ 上再加 $\lambda n^{1/3}L^{2/3}$，若 $\lambda>(3/4)^{2/3}\sigma$ 且有固定余量，则 $BR\to0$，[投影转移](DIGITAL-PROJECTION.md)可保留原常数到 $o(1)$。

这里还有同阶的必要性。假定 $p,a$ 固定于内部，$0<p<1/2$，$\beta<1/2$，$d=\lfloor an\rfloor$，取 $\delta=\sqrt{p(1-p)}$。写

$$
r=\tfrac12+\delta,\quad v=\Psi(1/2,\beta)=\Psi(r,a),\quad
 \sigma_0=\sigma(1/2,\beta),\quad\sigma_1=\sigma(r,a),\quad
 q=\partial_2\Psi(1/2,\beta)>0.
$$

角度相加给出 $a<1-r$，且 $\sigma_1^3=\sigma_0^3+q^3\sigma(p,a)^3$，后者也可直接代入验证。若

$$
\lambda<(3/4)^{2/3}(\sigma_1-\sigma_0)/q,
$$

取 $\lambda q+(3/4)^{2/3}\sigma_0<\lambda'<(3/4)^{2/3}\sigma_1$，并可取 $\lambda'>0$。在物理层数超过 $nv+\lambda'n^{1/3}L^{2/3}$ 的事件 $E$ 上令 $g=B$，其余为 1。对 $D=n\beta+\lambda n^{1/3}L^{2/3}+O(1)$，分别用 (2) 处理参数为 $1/2$、次数为 $D$ 和参数为 $r$、次数为 $d$ 的层数尾部。前者 $B R\to0$，后者 $B R\to\infty$。由于 $v>r$，普通质量 $\mathbb E_\nu g=1+o(1)$。由[精确的层数极值](DIGITAL-PROJECTION.md)可知，即便除以此质量也会有评分使上界失效。

单用投影范数的充分系数与反例的必要系数有间隔。[实际转移证明](DIGITAL-SHARP.md)进一步利用原比较在各物理层的限制，证明上面较小的系数就是临界系数，并保留 $L-\log L$ 的修正。[层权补偿](DIGITAL-COMPENSATION.md)解决原比较两端都趋于一时的最坏增量。本文 (1)、(2)、(8) 对应投影损失本身。固定评分次数下实际转移的精确常数另见[固定次数证明](DIGITAL-WINDOW.md)。
