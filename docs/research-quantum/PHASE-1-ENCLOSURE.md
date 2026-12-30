# 方向一 · 用有限零点清单包围整个局部硬截断

整理　**Le Cao**　·　[首页](../../README.md) · [总索引](../README.md) · [素数分拆、量子方法与筛法](../contents/research-quantum.md)

2026-12-17 · [谱反演](PHASE-1-WEIL.md) · [实验与复算](PHASE-1-VERIFY.md) · 实现

**目的。** 给定一个 $M$ 的局部正定性，对所有扩张同时比较

$$
\int_{[-T,T]}f\,d\nu_\theta
 \quad\text{和}\quad
 \sum_{|\gamma|\le T} f(\gamma).
$$

这里 $\gamma$ 表示 $\xi(1/2-i\gamma)=0$ 的复参数。只在核验过的低段把它当实数。两个量不假定相等。我们构造两个非负矩，先把局部谱的质量压进各低零点的邻域，再估计邻域内的总质量与一阶位移。给出的误差对所有 $|f|\le1$、$\operatorname{Lip}(f)\le a+1/4$ 的实函数有效，包括每一个 $f_y(t)=\widehat\phi(t/M)\cos(t\log y)$。测试 $\phi$ 的积分至多 $1/2$，导数预算由 $\int|v|\phi(v)dv$ 给出。

## 1. 矩从哪里来

取实轴上实值的整函数 $g$，像第 2 节一样由 sinc 幂乘实多项式构成，指数型严格小于 $a$，实轴衰减至少 $O((1+|t|)^{-2})$。对实 $c$ 有

$$
\int g(t)^2d\nu_\theta=\sum_\gamma m_\gamma g(\gamma)^2,\qquad
 \int(t-c)^2g(t)^2d\nu_\theta=\sum_\gamma m_\gamma(\gamma-c)^2g(\gamma)^2. \tag{1}
$$

左侧非负。右侧是解析平方，高处允许复数，取模只用于上界。

证明用 [Suzuki 式 (1.3) 和命题 2.2](https://arxiv.org/pdf/2611.33001#page=2) 以及[反演篇 (2)](PHASE-1-WEIL.md)。$\operatorname{sinc}(bt)=\sin(bt)/(bt)$ 是 $[-b,b]$ 均匀概率密度的傅里叶变换，平移频率和乘多项式不扩大逆变换的支撑。$g,(t-c)g$ 都是支撑紧含于 $(-a,a)$ 的 $H_{\log}$ 函数的变换。严谨地，可各乘 $\widehat\psi(\epsilon t)$，其中 $\psi$ 为紧支撑、光滑、偶、实、积分一。小 $\epsilon$ 时对其平方用两显式公式，后令 $\epsilon\to0$。在 $|\Im t|\le1/2$ 上该因子一致有界。左侧用[单位带界](PHASE-1-LOWPASS.md)，右侧用下式支配。因实轴实值，解析延拓后平方没有多出模或共轭。

记 $w=1/2-i\gamma$。Hadamard 乘积在 1 和 0 的对数导数相减，常数消去，函数方程及 $\xi(s)=s(s-1)\pi^{-s/2}\Gamma(s/2)\zeta(s)/2$ 在 1 的展开给出

$$
\sum_\gamma m_\gamma \operatorname{Re}\frac{1}{w(1-w)}
 = 2+\gamma_E-\log(4\pi)<0.05 .
$$

用首个正纵坐标 $>14$，$|\Im\gamma|\le1/2$。令 $t=|\Re\gamma|$，分母实部 $\ge t^2$，模平方 $\le(t^2+1)^2$，故每项至少 $1/(2|\gamma|^2)$。于是 $\sum m_\gamma/|\gamma|^2<1$。这一步不需要高处 RH。

## 2. 有限数据及外部尾项

取 $U=32,\ h=1/4$，获得正负两侧至少到 $T+U+2$ 的全部零点，核验这一段实且单，计数含重数。程序取连续编号到额外越界点，使用 [FLINT 的编号零点接口](https://python-flint.readthedocs.io/en/latest/acb.html#flint.acb.zeta_zero) 和 [Arb 的编号定义](https://arblib.org/acb_dirichlet.html#riemann-zeta-function-zeros)，检查实部恰为 $1/2$ 和相邻球分离。最高读至 374 以下，亦在 [Platt–Trudgian 的已验证区间](https://arxiv.org/abs/2004.09765) 内。设

$$
\delta=\min(h,\tfrac12\min_\gamma|T-|\gamma||)>0
$$

其中最小值只须在清单取。检查相邻实零点距离 $>2\delta$。若恰卡截止点或检查失败，本证书不适用。

设 $m$ 为正整数，$b=a/(m+1)$。实现用 $\lfloor aU/2.72\rfloor$ 附近的整数，仅作选参，所有实际不等式再用球算术核对。对 $|c|\le T+h$ 取清单中 $|w-c|\le U$ 的实纵坐标 $w$ 构成集合 $Z_c$，临界球未分开时宁可收入。内点专用测试 $c=z$ 时另删 $z$ 自身。记 $d_w=|c-w|$，取

$$
g_c(t)=\operatorname{sinc}(b(t-c))^m\,\frac{\prod_{w\in Z_c}(t-w)}{D_c},
 \qquad
 B_c=\left[\frac{(U+|c|)\prod_{w\in Z_c}(U+d_w)}{|D_c|}
             \left(\frac{\cosh(b/2)}{bU}\right)^m\right]^2 . \tag{2}
$$

逐中心检查 $m\ge |Z_c|+2$ 与 $mb<a$。对未消去的外部零点，$x=|\gamma-c|\ge U$。用 $|\sin b(\gamma-c)|\le\cosh(b/2)$，$|\gamma|\le x+|c|$，$|\gamma-w|\le x+d_w$，得

$$
|\gamma\, g_c(\gamma)|\le \sqrt{B_c}\,U/x .
$$

这是把所有一次因子从 $U$ 放大到 $x$，至少还留一幂衰减。故 (1) 两个右侧外尾的绝对和分别至多 $B_c,U^2B_c$。高零点实部的成本在 $\cosh(b/2)$ 中。

## 3. 远离低零点的局部质量

对每个 $|z|\le T$ 的零点留出 $N_z=\{|t-z|<\delta\}$，这些区间不交并在截断内。其余点用中心 $c=j/2$、半宽 $h$ 的网格覆盖。取 $D_c=1$，不删任何零点。该格中需控制的点距每个 $w$ 至少 $\max(\delta,d_w-h)$，外侧零点到截断集也至少 $2\delta$。由 $\operatorname{sinc}(x)\ge1-x^2/6$ 及 $bh<1$，该格在余集的局部质量至多

$$
\frac{B_c}{(1-(bh)^2/6)^{2m}\prod_{w\in Z_c}\max(\delta,d_w-h)^2}. \tag{3}
$$

程序在分母中预合并该乘积。把所有相交格的界相加。正负中心的界相同，局部谱无需关于零对称。

## 4. 低零点邻域内的位移

取 $c=z$，删 $z$，令 $D_z=\prod_{w\in Z_z}(z-w)$，于是 $g_z(z)=1$。记 $B=B_z$。由 (1) 和 (2)，

$$
\left|\int g_z^2d\nu_\theta-1\right|\le B,\qquad
 \int(t-z)^2g_z^2d\nu_\theta\le U^2B .
$$

因此 $\int_{N_z}g_z^2d\nu_\theta$ 与 1 的差至多 $B(1+(U/\delta)^2)$。若此数小于 1，每个这样的邻域确有局部谱点，个数无需预设。又在 $N_z$ 上

$$
\ell=(1-(b\delta)^2/6)^m\prod(1-\delta/d_w)\le |g_z|\le V=\prod(1+\delta/d_w),\qquad
 |g'_z|\le D'=V\left(mb+\sum(d_w-\delta)^{-1}\right).
$$

这里用 sinc 的积分表示界导数。Cauchy 不等式给 $\int_{N_z}|t-z|g_z^2d\nu_\theta\le U\sqrt{B(1+B)}$。注意需要除以 $\ell$ 的正确次数。先估计 $\int_{N_z}g_z^2(f(t)-f(z))d\nu_\theta$，再用
$|1-g_z(t)^2|\le(1+V)D'|t-z|$。
**若直接用后一个估计和带 $g_z^2$ 的一阶矩，必须除以 $\ell^2$。** 等价地，两项共同采用保守界

$$
\left|\int_{N_z}f(t)d\nu_\theta-f(z)\right|
 \le B(1+(U/\delta)^2)+
 ((1+V)D'+mb+1)\,U\sqrt{B(1+B)}/\ell^2 . \tag{4}
$$

已核对 $mb+1>a+1/4$。程序以 (4) 的保守版本计费。

把 (3) 和 (4) 加总得到单个统一外包半径 $\Delta_T$。于是对所有 $\theta,y$ 同时有

$$
\left|\Lambda_T^\theta(y)-\left(P(y)-\frac{\sqrt y}{M}\sum_{|z|\le T} f_y(z)\right)\right|
 \le\frac{\sqrt y}{M}\Delta_T. \tag{5}
$$

即使 $T$ 低于首个零点也沿用 (3)。若附加 RH，由 [Suzuki 谱收敛](https://arxiv.org/pdf/2610.32704#page=1) 与[谱交错](https://arxiv.org/pdf/2611.33001#page=25)，这时 $\pi$ 谱在窗内为空，$0$ 谱只含零，给出独立小尺度核对。

## 5. 量词和适用边界

以上包围只需该 $a$ 的局部正定及列明的有限零点资料。无此正定性，(5) 括号内的有限和仍然定义了可计算的参考预测器，分数可以独立验证。证书没有用特征值对应同一编号的假设。它也没有逐个求出特征值和谱权重，不能把参考零点个数报成局部谱维数。$T$ 贴近零点、重数未分离、$m$ 不足或 $\ell$ 很小时，右侧可能无用。没有得到所有大 $M$ 的统一小误差率。

## 6. 一对相反纵坐标穿过截止线时，各行共用一个实系数

令 $z_j>0$ 按大小编号，保护宽度 $\kappa=0.01$。在正零点间的闭段 $[z_j+\kappa,z_{j+1}-\kappa]$ 只在上端计算 (3)(4)，首段左端取 1。因本批相邻间距足够大，$\delta=\kappa/2$。每个完整邻域在全段都被纳入，余集始终是上端余集的子集。于是同一半径 $\Delta$ 在整段有效。程序按上端球计算，核对向外取整后半径仍小于 $0.51\kappa$。

现在考虑 $T\in[z_j-\kappa,z_j+\kappa]$，仍取其右侧闭段的上端证书。在 $\pm z_j$ 两个邻域中分别取 $A_\pm=N_{\pm z_j}\cap[-T,T]$，定义

$$
c_\pm=\min\big(1,\int_{A_\pm}g_{\pm z_j}^2\,d\nu_\theta\big),\qquad
 \lambda=(c_++c_-)/2\in[0,1].
$$

对任意子集 $A\subset N_z$，从 $\int_A f$ 减去 $f(z)\int_A g_z^2$，第 4 节的一阶矩估计原样适用。将后一系数裁到 $[0,1]$ 至多多付 $B_z$，已包含在 (4)。余集仍由 (3) 覆盖。因 $f_y$ 偶，得到

$$
\left|\int_{[-T,T]} f_y\,d\nu_\theta
   -2\sum_{i<j} f_y(z_i)-2\lambda f_y(z_j)\right|\le\Delta .\tag{6}
$$

**同一个 $\lambda$ 对全部 $y$ 和行有效。** 不要求真的局部谱随 $T$ 连续，也不要求正负谱点成对。原子刚好碰到截止线时同样适用。

把 (6) 代入行和，得到两个参考端点预测值的仿射插值，误差 $\le W_r\Delta$，$W_r$ 见[量子读出篇](QUANTUM-1-SIGN.md)。连续高度程序在两个端点都付同一右侧界，对 $\lambda\in[0,1]$ 二分。每个子段取两个端点区间的凸包即可覆盖仿射值。符号固定的行照算，仍可变的行继续二分，剩一行或深达 24 时付全部未定绝对质量。所有叶的最坏上下界合并，无须假设任一比例可实现。这里对真值的访问仅用于覆盖所有可能得分，没有用它选择 $\lambda$ 或改变输出规则。此法跨过了第 2 节单点算法不能直接处理的贴线情况。
