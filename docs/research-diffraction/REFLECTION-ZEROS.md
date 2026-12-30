# 第六轮 · 两列 ζ 零点的交叉谱、截高和共同漂移

整理　**Le Cao**　·　[首页](../../README.md) · [总索引](../README.md) · [衍射、频谱与临界距离](../contents/research-diffraction.md)

2026-12-16 · [索引](README.md) · [双频核](REFLECTION-KERNEL.md) · [前轮固定权](ZERO-FILTER.md)

B 类纸面公式。以下只用 Riemann ζ，保留每个非平凡零点的实际实部和重数。不使用 RH、简单零点假设或 $1/\zeta'(\rho)$ 的矩猜想。所得高度为一种充分成本，没有证明最小高度，也没有把留数表视为免费资料。

## 1. 保持整数位置的 Mellin 检验函数

写 $e(x)=\exp(2\pi ix)$。取实偶 Schwartz 函数 $\psi$，其 Fourier 变换光滑、支撑在 $[-1,1]$，且 $\psi(m)=\mathbf1_{m=0}$ 对所有整数成立。可把正于 $[-1/2,1/2]$ 的非负光滑偶函数 $\omega$ 支撑在 $(-1,1)$，取 $\widehat\psi(\xi)=\omega(\xi)/\sum_{j\in\mathbb Z}\omega(\xi+j)$。周期化恒为 1 即得。固定 $\chi\in C_c^\infty((1/2,2)),\ \chi(1)=1$。对整数 $m\ge1$ 定义

$$
f_m(x)=\chi(x/m)\psi(x-m),\qquad
 H_m(s)=\int_0^\infty f_m(x)x^{s-1}\,dx.
$$

于是 $f_m(n)=\mathbf1_{n=m}$，在 $\Re s=2$ 上绝对收敛地有

$$
\mu(m)=\frac1{2\pi i}\int_{(2)}\frac{H_m(s)}{\zeta(s)}\,ds,\qquad
 \Lambda(m)=\frac1{2\pi i}\int_{(2)}H_m(s)\frac{-\zeta'}{\zeta}(s)\,ds. \tag{1}
$$

这里 $\int_{(2)}$ 向上且不含归一化因子。所需级数分别是 $\sum\mu(n)n^{-s}$ 和 $\sum\Lambda(n)n^{-s}$，可由 Euler 乘积及其对数导数直接验证。

在固定竖带 $-1\le\sigma\le2$ 有

$$
|H_m^{(j)}(\sigma+it)|\ll m^{\sigma-1}\log^j(2m)
$$

由支撑和 $\|\psi\|_1$ 得到。另有对任意整数 $N\ge1$，

$$
|H_m(\sigma+it)|\ll_N m^\sigma |t|^{-N},
 \qquad |t|\ge 40m . \tag{2}
$$

证明时先展开 $\psi$ 的 Fourier 积分，令 $x=me^u$。相位 $tu+2\pi\xi me^u$ 的一阶导数模至少 $|t|-4\pi m>|t|/2$，高阶导数 $O(m)$，平滑幅度支撑固定，反复分部积分即得。一次 $s$ 导数只多 $O_N(\log(2m))$ 的因子，以上估计在稍宽竖带也成立。直接用普通单位宽度截断再逐项求导通常只给 $(m/|t|)^N$，这里的带限插值使常数倍高度已可取任意幂次精度。

## 2. 好高度与多重极点

对任意充分大 $T_0$，存在 $T\in[T_0,T_0+1]$ 使 $-1\le\sigma\le2$ 上

$$
|\zeta(\sigma\pm iT)^{-1}|+|\zeta'/\zeta(\sigma\pm iT)|\ll T^C
 \tag{3}
$$

其中 $C$ 为绝对常数。说明证明，避免默认零点间距下界。使用[局部零点计数与对数导数展开](https://terrytao.wordpress.com/2014/12/09/254a-notes-2-complex-analytic-multiplicative-number-theory/)及[函数方程](https://dlmf.nist.gov/25.4)。在高处固定宽带中

$$
\frac{\zeta'}{\zeta}(s)=
 \sum_{|\gamma-t|\le1}\frac1{s-\rho}+O(\log(2+|t|)),\qquad
 \#\{\rho:|\gamma-t|\le 3\}\ll\log(2+|t|),
$$

计重。第一式亦可由完成函数的 Hadamard 对数导数在 $s$ 和 $2+it$ 相减得到。远处各差 $O((t-\gamma)^{-2})$，分单位段求和，Gamma 导数用 Stirling。对 $u\in[T_0,T_0+1]$ 积分 $\sum_{|\gamma-T_0|\le3}\log^+(1/|u-\gamma|)$，总量 $O(\log T_0)$，故可使该和在 $T$ 处也满足此界。每个距离至少 $T^{-O(1)}$。沿横边从 $2+iT$ 积分对数导数实部，每个近零点造成的 $\log|1/\zeta|$ 增量至多 $O(1)+\log^+(1/|T-\gamma|)$。故得 (3)，下边由共轭得到。

设 $m_\rho$ 是一个不同零点 $\rho=\beta+i\gamma$ 的重数，写

$$
\frac1{\zeta(s)}=\sum_{j=1}^{m_\rho}\frac{c_{\rho,j}}{(s-\rho)^j}+O_\rho(1),\qquad
 c_{\rho,j}=\frac{1}{(m_\rho-j)!}
 \left(\frac{d}{ds}\right)^{m_\rho-j}\!
 \left.\left(\frac{(s-\rho)^{m_\rho}}{\zeta(s)}\right)\right|_{s=\rho}.
$$

用 $F_\mu=1/\zeta,\ F_\Lambda=-\zeta'/\zeta$。定义左边项

$$
I_{a,m}(T)=\frac1{2\pi i}\int_{-1-iT}^{-1+iT}H_m(s)F_a(s)\,ds,\quad a=\mu,\Lambda .
$$

在好高度 $T\ge 40m$，对任意固定 $B>0$，

$$
\begin{aligned}
 A_m(T)&= I_{\mu,m}(T)+
   \sum_{|\gamma|<T}\sum_{j=1}^{m_\rho}
   c_{\rho,j}\frac{H_m^{(j-1)}(\rho)}{(j-1)!}
   =\mu(m)+O_B(T^{-B}),\\
 B_m(T)&= I_{\Lambda,m}(T)+H_m(1)
   -\sum_{|\gamma|<T}m_\rho H_m(\rho)
   =\Lambda(m)+O_B(T^{-B}).
 \end{aligned} \tag{4}
$$

两和按不同零点遍历，包含正负纵坐标。由 (1) 在矩形中移线，(2)(3) 使横边与原直线尾合计 $\ll_N m^2 T^{C+1-N}$。$s=1$ 在第一列是零点，在第二列给正留数 1。尚未跨越平凡零点 $-2,-4,\ldots$。在左边由函数方程，
$|F_\mu(-1+it)|\ll(1+|t|)^{-3/2}$，
$|F_\Lambda(-1+it)|\ll\log(2+|t|)$，小高度由连续性补齐。左边积分已显式保留。简单零点仅是 $c_{\rho,1}=1/\zeta'(\rho)$ 的特例。误差按完整矩形计算，未逐个绝对求和无穷留数。

## 3. 转成加法交叉谱

令 $Y_r=\lfloor(M-1)/r\rfloor,\ D=\lfloor M^{1/3}\rfloor$，选好高度 $T_r\in[50Y_r,50Y_r+1]$、$T_P\in[50M,50M+1]$。也可全部共用 $T_P$。对任意 $B>0$，

$$
C_r(M)=\sum_{D<d\le Y_r} A_d(T_r)B_{M-rd}(T_P)+O_B(M^{-B}). \tag{5}
$$

这是先在两条 Mellin 线上分别定位整数，再作加法卷积。$Y_r\gg M^{1/3}$，先把 (4) 的精度指数提高即可吸收项数及 $\Lambda$ 的大小。若在 (5) 中保留两列各一个非平凡零点，得到

$$
-\sum_{|\gamma|<T_r,\ |\gamma'|<T_P}
 \sum_{j=1}^{m_\rho} \frac{c_{\rho,j}m_{\rho'}}{(j-1)!}
 \partial_s^{j-1}\mathcal H_r(\rho,\rho'),\qquad
 \mathcal H_r(s,t)=\sum_{D<d\le Y_r}H_d(s)H_{M-rd}(t).
 \tag{6}
$$

导数先作用于第一变量再代入。另有 (4) 的两条左线、$1$ 的留数和它们的混合项，不能无条件删去。等价地 $\mathcal H_r$ 是
$(\sum_d H_d(s)e(rd\alpha))(\sum_{1\le n<M}H_n(t)e(n\alpha))$
在 $M$ 的 Fourier 系数，$d$ 的上下限同上。普通 Dirichlet 级数相乘得到乘法卷积，缺少这里的 $rd+n=M$。

把 (5) 代入[双频式](REFLECTION-KERNEL.md)的平方和，对 $V$ 仍可做到任意 $O_B(M^{-B})$ 绝对截尾误差。两列都取非平凡零点的部分相乘后有四个零点编号。核分别依赖 $\beta,\gamma,\beta',\gamma'$、留数和两个绝对位置的对数。[Montgomery 的对关联](https://public.websites.umich.edu/~hlm/paircor1.pdf)只提供特定加权差统计，并不提供 (6) 的权。普通三点差也不恢复绝对原点或 Laurent 系数。若改用 Dirichlet 族，除零点本身还需模数、特征及局部因子，族内对关联与两列相乘之间仍隔着这个位置投影。

独立零点记录数在共用高度下为 $O(M\log M)$（计重），大致规模由[零点计数](https://dlmf.nist.gov/25.10)给出。每个编号在多个位置重复使用。此为数据量，未给出小于直接筛法的运行时间。上轮固定权的低高度结论不能直接用于 (5) 中所有单位位置。

## 4. 有限精度和共同漂移

先假定高度以内的清单与重数准确，零点不随扰动进出清单。$|\delta\rho|\le h$ 同时容许实部与纵坐标变化。设 $|\delta c_{\rho,j}|\le e_{\rho,j}$，约定记录的是极点中心随之移动后的主部系数，$h\le1/\log(2M)$。令 $l_m=\log(2m)$。由第 1 节和均值积分，第一列有限和的独立误差至多常数倍

$$
\sum_{|\gamma|<T_r}\sum_{j\le m_\rho}
 m^{\beta-1} e^{h l_m}\frac{l_m^{j-1}}{(j-1)!}
 (e_{\rho,j}+h l_m |c_{\rho,j}|).
 \tag{7}
$$

第二列的零点误差相应为 $\ll h l_m e^{h l_m}\sum_{|\gamma|<T_P}m_\rho m^{\beta-1}$。相对于临界线权，实部带来的因子为 $m^{\beta-1/2}$。没有从截高推得第一列的无条件逐零点位数预算。若两个简单零点非常近，独立估计可能很差。可改为沿包围一簇零点的小轮廓积分，轮廓上 $F_\mu$ 的一致误差 $\eta$ 造成的簇误差至多 $\eta\,{\rm length}(\Gamma)\sup_\Gamma|H_m|/(2\pi)$，无需分割近根。若误差只给在 $\zeta$ 而非其倒数上，仍须支付边界最小模的代价。

**共同漂移定理。** 在任一列的同一清单中，若所有非平凡零点同移复数 $u$，$|u|\le h$，主部系数保持原值，$H_m(1)$ 和左边积分不动，则第一列与第二列每个位置的变化分别满足

$$
|\delta A_m|\ll h l_m,\qquad |\delta B_m|\ll h l_m^2. \tag{8}
$$

两列可各用一个不同的漂移。该模型针对同一坐标系的标定误差，不包括逐零点重新独立估计留数。

证明时在原轮廓上将 $H_m(s)$ 换成 $H_m(s+u)-H_m(s)$。所得非平凡留数恰为所求差，包括高阶导数。原直线上的总值为 $(m^u-1)\mu(m)$ 或 $(m^u-1)\Lambda(m)$，大小符合 (8)。横边与原直线尾由 (2) 的导数版为 $O_B(h T^{-B})$。第二列需扣除 $H_m(1+u)-H_m(1)\ll h l_m$。左边在 $|t|\le40m$ 用 $O(h l_m m^{-2})$ 乘上述 $F_a$ 界积分，外部用 (2) 的导数版，均符合 (8)。整个过程避免了对 $|1/\zeta'(\rho)|$ 单独求和。

最后若两列每个位置的总误差上限为 $a,b$，包括左线求积、主项和截尾误差，则

$$
|\delta C_r|\le Y_r(La+b+ab),\qquad
 |\delta\sqrt V|\ll M\sqrt L(La+b+ab),\qquad
 |\delta E|,\ |\delta N_S|\ll ML^2(La+b+ab).
$$

最后一项按实部计 $N_S=\sum_s[-T_s]_+$。共同漂移时，忽略可另压低的求积及截尾误差，分别得到 $O(hY_r L^2),O(hML^{5/2}),O(hML^4)$。例如 $h=o(L^{-9/2})$ 使 $\sqrt V$ 的扰动为 $o(M/L^2)$。这只保证读取该尺度的稳定性，未给出真值大小。
