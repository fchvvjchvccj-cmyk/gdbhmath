# 指数逼近的共同尺度与两端等价式

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-d)　·　[E25　数位筛与平方比较](../five-research/E.md#e25)

[格点的原始证明](DIGITAL-LATTICE.md) · [临界曲线的有理证书](DIGITAL-CURVE.md) · [大次数的有限计算](DIGITAL-CAYLEY.md) · [非线性轮廓](DIGITAL-LOCAL.md)

本篇把指数底数向 1 移动，连接整数格和连续区间。用 $\mathcal E$ 表示[整数格第 1 节](DIGITAL-LATTICE.md)的 Airy 变分问题。用 $\mathcal C(b)=\mathcal E(-2^{1/3}b)$ 表示连续单指数常用的参数。$\mathcal E$ 严格递增，$\mathcal C$ 严格递减。

## 1　不用固定底数范围

在 $0\le k\le n$ 上，以 $\sum_j r_j^k P_j(k)$ 一致逼近 1，$r_j$ 互异且 $0<r_j<1$，$\deg P_j<m_j$。记最佳误差为 $E_n$。参数均可沿序列变化。令

$$
L=\sum_j m_j\frac{1+r_j}{1-r_j},\qquad
 H^3=\sum_j m_j\frac{r_j(1+r_j)}{(1-r_j)^3},\qquad
 \rho=\max_j\frac1{1-r_j}.
$$

只需 $\rho/H\to0$，就有

$$
E_n=\mathcal E((n-L)/H)+o(1). \tag{1}
$$

这要求没有单个极点占据整个三次尺度。同一个底数的许多重数可以共同占据它。若把这个条件整个删掉，结论会失败。例如单个底数 $r=e^{-2/n}$ 且 $m=1$ 时，$L=n+o(1)$ 而最佳误差为 $(e^2-1)/(e^2+1)>0.7$。这里按两端配平即可。[曲线核验](DIGITAL-CURVE.md)给出 $\mathcal E(0)<0.34$。

### 1.1　小角度与变半径路径

沿用[原证明](DIGITAL-LATTICE.md)的 Blaschke 乘积 $B$ 和卷积 $U$。现在 $H\to\infty$ 且 $L/H\ge H^2/\rho^2\to\infty$。原式 (5) 逐因子成立，无需改变。对于 $|w|\le1/(2\rho)$ 有

$$
\log B(e^w)=Lw+H^3w^3/3+O(H^3\rho^2|w|^5).
$$

事实上 $\sum k^4 r^k e^{k/(2\rho)}\ll r/(1-r)^5$。这由几何级数求导及 $1-r e^{1/(2\rho)}\gg 1-r$ 得到。于是每个固定 $H w$ 的极限都与原证明相同。把 $s=1/H$ 代入原式 (14) 也仍可行。

需要更换的是原证明第 2.1 节。半径固定时远处的积分上界可能无法抵消增长的 $H$。对 $-\pi\le\theta\le\pi$ 取

$$
w=s(\theta)+i\theta,\qquad s(\theta)=\max(1/H,|\theta|/4).
$$

这条路径在正实轴越过单位圆，仍在全部极点之内穿过正实轴。它绕原点一次，围成的域不含任何极点。以

$$
b(\zeta)=\frac1{2\pi i}\int B(e^w)e^{-\zeta w}\,dw
$$

代替原来的复下标插值。在整数处就是原系数，对负整数同样为零。折点不妨碍积分，且 $|dw|\le2\,d\theta$。

写 $\lambda=-\log r$。每个因子的对数模沿半径的导数为

$$
\partial_v \log\left|\frac{e^{v+i\theta}-r}{1-r e^{v+i\theta}}\right|
 =\operatorname{Re}\frac{\sinh\lambda}{\cosh\lambda-\cosh(v+i\theta)}.
$$

在 $0\le v\le|\theta|/4$ 上有 $1-\cosh v\cos\theta\ge c\theta^2$。当 $|\theta|\le\pi/2$，可用 $1-\cos\theta\ge 2\theta^2/\pi^2$ 及 $\cosh v-1\le v^2$。在余下部分左端至少为 1。因此该导数比 $(1+r)/(1-r)$ 至少小

$$
c'\frac{r(1+r)}{(1-r)^3}\frac{\theta^2}{1+C\rho^2\theta^2}.
$$

这是把实部先上界为 $\sinh\lambda/(\cosh\lambda-1+c\theta^2)$ 再相减所得。积分、按重数求和，设 $u=H|\theta|\ge4$，得到

$$
|B(e^w)e^{-Lw}|
 \le\exp\left(-c''\frac{u^3}{1+C(\rho/H)^2u^2}\right). \tag{2}
$$

当 $u\le4$ 时用局部展开直接控制。对于任意固定 $A$，先取足够大的 $u_0$，再取足够大的序列下标，(2) 在 $u\ge u_0$ 上至多为 $\exp(-(A+1)u)$。

### 1.2　整函数估计中的实部

原证明的光滑截断只用 $k\le H$ 的项。对 $z=x+iy$，在 $|y|\le A,\ x\ge-D$ 上，

$$
|\Delta_k^j b(L+Hz-k)|\ll_{A,D} H^{-1-j}e^{-x+k/H},
 \qquad 0\le j\le2,\quad k\le H.
$$

因为 $s\ge1/H$，移走 $e^{-x+k/H}$ 后，剩余实指数至多为 $(D+1)(Hs-1)$，虚部贡献至多为 $Au$。二者可被 (2) 吸收。每次差分插入 $e^w-1=O((1+u)/H)$。

于是[原第 2.2 节](DIGITAL-LATTICE.md)逐步给出整函数的上界，常数现在可以依赖实部下限 $-D$。这正好够用。局部紧性只需任意给定的紧集，恢复未观测尾部只用 $x\ge-D$，而向右的衰减只用 $x\ge0$。原第 3、4 节的传递仅使用固定频率的极限、相位导数界、$H\to\infty$ 及 $L/H\to\infty$，都已核对。第 5 节和严格单调性是关于同一个极限对象的结论。因此 (1) 包括标准化位置无界的情况。

## 2　任意多种连续指数

对每张有限参数表，在 $[0,T]$ 上用 $\sum_j e^{-\lambda_j x}P_j(x)$ 逼近 1，其中 $\lambda_j>0$ 互异且 $\deg P_j<m_j$，记最佳一致误差为 $E_{\rm cont}$。令

$$
L_c=2\sum_j m_j/\lambda_j,\qquad H_c^3=2\sum_j m_j/\lambda_j^3 .
$$

只要 $\max_j(1/\lambda_j)=o(H_c)$，就有

$$
\boxed{ E_{\rm cont}=\mathcal E((T-L_c)/H_c)+o(1).} \tag{3}
$$

对固定表在间距 $\Delta=T/n$ 的网格上取 $r_j=e^{-\lambda_j\Delta}$。则 $\Delta L\to L_c,\ \Delta H\to H_c,\ \Delta\rho\to\max_j(1/\lambda_j)$。每张固定表的网格最优误差收敛到连续最优误差。理由是取维数那么多个固定的内部插值点，利用[指数多项式的零点界](DIGITAL-LATTICE-CERT.md)得到可逆插值矩阵。其最近格点上的矩阵在网格加密时仍有有界的逆。最优拟合值在格点上绝对值至多为 2，故系数有界，按子列取极限得到整个区间上的拟合，另一个方向直接限于格点。

沿待研究的参数序列逐张加密，使最佳误差、标准化位置和 $\rho/H$ 与相应连续量各差不到序列下标的倒数。由 (1) 和 $\mathcal E$ 的连续性及端点极限得到 (3)。这个论证无需预先指定加密速度，尤其允许相邻两个指数非常接近。

## 3　单指数的换算

在 $[-1,1]$ 上以 $d$ 次实多项式逼近 $e^{t x}$ 的相对误差，等于在 $[0,2t]$ 上以 $e^{-u}P_d(u)$ 逼近 1 的误差。代入 $m=d+1$、$L_c=2m$、$H_c=(2m)^{1/3}$，当 $t\to\infty$ 时有

$$
E_d(t)=\mathcal C\big((d-t)(2/t)^{1/3}\big)+o(1),
 \qquad \mathcal C(b)=\mathcal E(-2^{1/3}b). \tag{4}
$$

在有界标准化位置上直接换算即可。无界时两种标准化量对应到相同的端点，$d$ 有界时可先用次数单调性比较到 $d=\lfloor t/2\rfloor$。

设 $b_\epsilon=\mathcal C^{-1}(\epsilon)$，$0<\epsilon<1$ 固定。记目标误差下的最低次数为 $d_\epsilon$。则

$$
\begin{aligned}
 [-1,1],\ e^{t x}:&\qquad d_\epsilon=t+b_\epsilon(t/2)^{1/3}+o(t^{1/3}),\\
 \{0,\ldots,n\},\ r^{-k}:&\qquad d_\epsilon+1=\frac{1-r}{1+r}
 \left[n+b_\epsilon\left(\frac{2nr}{(1-r)^2}\right)^{1/3}\right]+o(n^{1/3}).
 \end{aligned} \tag{5}
$$

第二行固定 $0<r<1$。两行都来自在临界参数的两侧用任意固定小余量夹逼，再令余量趋零。两式中使用的是**同一个**数。[有理证书](DIGITAL-CURVE.md)给出 $2.4314928930527<b_{0.01}<2.4314928930547$。要判定具体的最低整数次数，不能直接将 (5) 的前两项取整。连续区间可进一步用[实际相位上的积分证书](DIGITAL-CAYLEY.md)。

## 4　曲线两端的主常数

当 $a\to+\infty$，

$$
\boxed{\begin{aligned}
 \mathcal E(-a)&\sim
 \frac{\exp(-\sqrt2\,a^{3/2}/3)}{2^{3/4}\sqrt\pi\,a^{3/4}},\\
 1-\mathcal E(a)&\sim \tfrac12\exp(-2a^{3/2}/3).
 \end{aligned}} \tag{6}
$$

这些是极限函数自身的渐近式。(1) 的加性 $o(1)$ 不能在误差很小处直接替换成相对误差。

### 4.1　左端

令 $b=a/2^{1/3}$。沿任意 $b\to\infty$ 的序列，逐项取足够大的 $t$，令 $d$ 是最接近 $t+b(t/2)^{1/3}$ 的整数。由 (4) 及 $\mathcal C(b)>0$，可使 $E_d(t)/\mathcal C(b)$ 与 1 的差趋零。还可令 $t$ 任意快地增长。用[连续逼近式 (10)](DIGITAL-RELATIVE.md)中 $V(x)=x$ 的情形，写 $h=(2/t)^{1/3}$，$s=\operatorname{arcosh}(d/t)$，得到

$$
s\sim h\sqrt b,\quad ds-t\sinh s=2b^{3/2}/3+o(1),\qquad
 \sinh s\sqrt{2\pi t\sinh s}\sim 2\sqrt\pi\,b^{3/4}.
$$

中间的加性 $o(1)$ 可对每个固定 $b$ 先由 Taylor 展开令 $t$ 充分大。代入即得第一式。

### 4.2　右端上界的因子 $1/2$

固定 $a>0$，在 $0\le u\le 2d+(2d)^{1/3}a$ 上取 $Q_d(u)=e^{-u}P_d(u)$ 为最佳拟合，$\deg P_d\le d$。误差趋于 $\mathcal E(a)$。在 $[0,2d]$ 上 $|Q_d|\le2$。单位圆盘上的解析函数

$$
z^d P_d\big(d(1+(z+z^{-1})/2)\big)\exp(-d(1+z))
$$

在边界上模至多为 2。取 $v=2\operatorname{arsinh}((2d)^{-1/3}w)$，$z=e^{-v}$，则

$$
d(1+\cosh v)=2d+(2d)^{1/3}w^2,\qquad
 d(\sinh v-v)\longrightarrow2w^3/3.
$$

在任一固定紧集及充分大的 $d$ 下，$\operatorname{Re}w\ge0$ 时 $\operatorname{Re}v\ge0$，由上式与最大模原理得

$$
\left|\exp(d(\sinh v-v))Q_d(2d+(2d)^{1/3}w^2)\right|\le2.
$$

左半平面将 $w$ 换成 $-w$。因此 $Q_d(2d+(2d)^{1/3}x)$ 在复 $x$ 的每个紧集上一致有界。取整函数极限 $F$，有

$$
|1-F(x)|\le\mathcal E(a)\quad(x\le a),\qquad
 H(w)=e^{2w^3/3}F(w^2),\quad |H(w)|\le2\quad(\operatorname{Re}w\ge0).
$$

令 $s=\sqrt a$，$p_s(t)=s/(\pi(s^2+t^2))$，$\phi(t)=2t^3/3$，定义

$$
M_k=\int_{\mathbb R} p_s(t)e^{-i k\phi(t)}F(-t^2)\,dt .
$$

有界解析函数的半平面 Poisson 公式给出 $M_1=H(s)$。$k\ge2$ 时把被积函数写成 $p_s(t)e^{-i(k-1)\phi(t)}H(it)$，将积分线下移至 $t=x-i$。当 $s>2$ 时不跨过极点，移位后相位的模为 $\exp((k-1)(2/3-2x^2))$。竖边积分趋零，因此 $M_k=O_k(1/s)$，界对这里的所有 $H$ 一致。

再取 Fejér 核 $K_N(y)=1+2\sum_{k=1}^{N-1}(1-k/N)\cos(ky)$。把 $F(-t^2)$ 分别乘 $K_N(\phi(t))$ 和 $K_N(\phi(t)+\pi)$，以 $p_s$ 作平均。前者至多为 $2+o_N(1)$，因为 $0\le F\le2$ 而每个固定非零频率单独对 $p_s$ 的平均趋零，移线估计同上。后者至少为零。两者相减即

$$
4(1-1/N)H(s)\le 2+o_N(1).
$$

这里下标表示先固定 $N$ 再令 $s\to\infty$。因 $1-\mathcal E(a)\le F(a)=e^{-2a^{3/2}/3}H(s)$，最后令 $N\to\infty$ 得到所需上界。

### 4.3　右端下界的构造

这里按[格点变分式 (3)](DIGITAL-LATTICE.md)直接构造实函数。记 $\mathcal A$ 的 Fourier 乘子为 $e^{-it^3/3}$，变换中用 $e^{ixt}$。可行性等价于 $\mathcal A^{-1}F$ 的支撑在非正半轴。下文用到 Airy 函数的[微分方程和初值](https://dlmf.nist.gov/9.2)、[积分表示](https://dlmf.nist.gov/9.5)及[实轴渐近式](https://dlmf.nist.gov/9.7)。

**正的底函数。** 令 $0<\eta<1/2$，

$$
q(x)=(1-e^{\eta x})1_{x\le0},\quad
 F_0(x)=\mathcal A q(x)=\int_x^\infty (1-e^{\eta(x-y)})\operatorname{Ai}(y)\,dy.
$$

卷积在任一固定紧区间上绝对收敛，可先将输入截断到有限区间再按分布取极限。由于 $\widehat{q'}(t)=-\eta/(\eta+it)$，有

$$
\|F_0-q\|_\infty\le\frac{\eta}{\pi}
 \int_0^\infty\min(t^3/3,2)\frac{dt}{t^2}<0.53\eta .
$$

这里 $(e^{-it^3/3}-1)/(-it)$ 在零点可去，故差的变换确实是可积函数。$F_0$ 在负无穷处趋于 1。在 $x\le-1$ 上 $1-e^{-\eta}>0.7\eta$，从而 $F_0>0$。在 $x\ge-1$ 上由积分式知 $F_0>0$。具体地，$\operatorname{Ai}$ 在非负半轴上由方程、正的衰减渐近和凸性可知为正且递减。在 $0\le u\le1$ 上 $y(u)=\operatorname{Ai}(-u)$ 满足 $y''+y=(1-u)y$ 且初值、初斜率为正，正弦核的变参数公式排除了第一个零点。

**提供恰好一半的尾项。** 令 $\alpha=2^{-2/3}$，

$$
F_1(x)=-2\pi\operatorname{Ai}(\alpha x)\operatorname{Ai}'(\alpha x).
$$

这是有界可行函数。为核对支撑，写 $G(x)=\operatorname{Ai}(x)^2$。由 $G'''=4xG'+2G$，在 $\operatorname{Re}z>0$ 积分分部得到

$$
L(z)=\int e^{zx}G(x)\,dx,\qquad L'=(z^2/4-1/(2z))L.
$$

故 $L$ 是 $z^{-1/2}e^{z^3/12}$ 的常数倍，平方根在正实轴上取正。用 $\alpha^3=1/4$ 及 $F_1=-(\pi/\alpha)(G(\alpha x))'$，其双边 Laplace 变换是 $z^{1/2}e^{z^3/3}$ 的常数倍。从右半平面取分布边值并去掉 Airy 乘子，剩下的 $z^{1/2}$ 是 $1_{x<0}(-x)^{-1/2}$ 的分布导数的变换乘常数。这里 $z=\sigma+it$ 且 $0<\sigma\le1$ 时 $|e^{z^3/3}|\le e^{1/3}$，故取边值可在 Schwartz 测试函数上用支配收敛。

标准渐近式给出

$$
F_1(x)\sim\tfrac12 e^{-2x^{3/2}/3},\qquad
 F_1(-x)=\cos(2x^{3/2}/3)+o(1)\qquad(x\to\infty).
$$

$F_1$ 在非负半轴上为正且递减，求导即知。为了控制中间段，取 $R\ge1$ 并设

$$
G_R(x)=F_1(x)-\int_0^\infty R e^{-Ry}F_1(x+y)\,dy .
$$

向左平移保持可行，平均可先截断再取分布极限。$G_R$ 在 $x\ge0$ 上非负。对固定 $R$，$G_R(x)\sim F_1(x)$，因为上式积分与 $F_1(x)$ 之比由支配收敛趋零。令 $R\to\infty$ 时，$G_R$ 在任意紧集上一致趋零。

对 $X\to\infty$，还满足 $\sup_{R\ge1}|G_R(-X)|\le1+o(1)$。将积分截到 $0\le y\le X/2$，尾部为 $O(e^{-X/2})$。用上面的余弦渐近式，展开相位为 $2X^{3/2}/3-\sqrt X\,y+O(y^2/\sqrt X)$，二次矩一致有界。故差函数的主项是

$$
\operatorname{Re}\left[e^{2iX^{3/2}/3}
 \left(1-\frac{R}{R+i\sqrt X}\right)\right],
$$

其模不超过 1。

给定小 $\delta>0$，先选 $\eta$ 使 $0.53\eta<\delta/4$。在足够远的左端，$F_0+(1-\delta)G_R$ 一致落在 $[\delta/2,2]$ 内。在余下的非正紧段取 $R$ 充分大，仍有正下界且不超过 2。非负半轴上 $0<F_0\le0.53\eta$，$G_R$ 非负且在整个非负半轴上一致趋零，这也可由 $F_1$ 递减到零及紧集收敛得到。因此固定这样的 $R$ 后，全轴上界严格小于 2，并且当 $a\to\infty$ 时，在 $x\le a$ 上的下界至少是

$$
\left((1-\delta)/2-o(1)\right)e^{-2a^{3/2}/3}.
$$

最后一步在足够右侧用尾渐近和指数单调性，在余下部分用正下界。代回变分式，令 $\delta\downarrow0$，即得 (6)。

以上是解析推导。解析临界位置、临界曲线值的有理包络和给定有限次数的直接证书有各自的证明依据，验证范围见复算记录。
