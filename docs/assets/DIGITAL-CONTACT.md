# 指数权的临界尺度与全局最高点

整理　**Le Cao**　·　[首页](../../README.md) · [总索引](../README.md) · [E20　数位筛与平方比较](../five-research/E.md)

[相对误差与低次比较](DIGITAL-RELATIVE.md) · 次数上下界 · 精确接触阶 · 整段有限证书 · [复算记录](../worklog/2026-12-27-digit-weights.md)

令 $T_j(\cos\theta)=\cos(j\theta)$，取固定、非常数实多项式 $V=\sum_{j=0}^p a_j T_j$。定义

$$
E_d(t)=\inf_{\deg Q\le d}\|1-e^{-tV}Q\|_{\infty,[-1,1]},\qquad
 D(\theta)=\sum_{j=1}^p j a_j\cos(j\theta),\quad \tau=\max D .
$$

**决定误差能否趋零的是全局最高点附近的变化阶数。** 对圆周上每个全局最高点 $\theta_i$，取

$$
\tau-D(\theta_i+y)=c_i y^{m_i}+O(y^{m_i+1}),\quad c_i>0 .
$$

这些 $m_i$ 都为正偶数。令 $m=\min_i m_i$。对任意 $t\to\infty$ 和相应整数次数 $d$，

$$
\boxed{\quad E_d(t)\longrightarrow0
 \quad\Longleftrightarrow\quad
 \frac{d-t\tau}{t^{1/(m+1)}}\longrightarrow+\infty .\quad} \tag{1}
$$

对任意固定 $0<\epsilon<1$，达到这个相对误差的最小次数满足

$$
d_\epsilon(t)=t\tau+O_{V,\epsilon}(t^{1/(m+1)}). \tag{2}
$$

例如 $V=4T_1-T_2/2$，$D=3-2(1-\cos\theta)^2$，唯一峰值的接触阶为 4，故临界线是 $3t$，尺度为 $t^{1/5}$。下标互素、系数同号、最高点唯一等条件都没有出现在 (1) 中。若 $V$ 是常数，零次多项式可精确表示权重。

[多峰证明](DIGITAL-LOCAL.md)进一步给出每个固定标准化参数上的误差极限。多个全局峰中分别按各自尺度计算，再取最大误差。二阶接触和整数格使用[同一条临界曲线](DIGITAL-SCALING.md)。上述四阶例子在 $t=10^9$ 时，1% 下的最低次数已由[直接积分证书](DIGITAL-CAYLEY.md)判定为 3,000,000,205。

## 1　两圈上的概率平均

沿用[相对误差第 2 节](DIGITAL-RELATIVE.md)的

$$
A(z)=\exp\left(t a_0+t\sum_{j=1}^p a_j z^j\right),\qquad
 g(z)=z^d\exp\left(\tfrac t2\sum_{j=1}^p a_j(z^{-j}-z^j)\right).
$$

在单位圆上 $g=z^d|A|/A,\ |g|=1$。令 $s>0,\ r=e^{-s}$，写 $g_r(z)=g(rz)$，$\mathcal P_r$ 为乘子 $r^{|k|}$ 的圆周 Poisson 平均。它不增大一致范数，算子范数为 1。取

$$
U(s)=\max_\theta\sum_j a_j\sinh(js)\cos(j\theta),\quad
 M=\|g_r\|_\infty=\exp(-ds+tU(s)).
$$

**两圈界。** 若 $M<1$，则

$$
E_d(t)\le \frac{2M}{1-M}. \tag{3}
$$

此界避免在临界尺度上直接对负频率尾取绝对值求和。

从 $u=v=0$ 开始，反复同时更新

$$
u'=\mathcal P_r(g_r-g_r^2\bar v),\qquad
 v'=\mathcal P_r(g-g^2\bar u).
$$

两次更新后，两份差的一致范数的最大值至多缩小为原来的 $M^2$ 倍，因此收敛到唯一不动点。各步 Fourier 系数均为实数，并保持

$$
\widehat u(k)=r^k\widehat v(k).
$$

事实上，$\widehat{g_r^2}(j)=r^j\widehat{g^2}(j)$，乘 $\widehat v(j-k)$ 并求和，恰好提出公因子 $r^k$。这些展开在每一步都绝对可和，取极限用一致收敛即可。

在不动点处有
$\widehat u(k)=r^{k+|k|}\widehat{(g-g^2\bar u)}(k)$。所以 $Y=g-u-g^2\bar u$ 没有负频率。$Y=g^2\bar Y$，从而 $z^{-d}AY$ 在圆上为实偶函数，最低频率不小于 $-d$，就是 $\cos\theta$ 的至多 $d$ 次实多项式。它的相对误差为 $2\operatorname{Re}(u/g)$。由
$\|u\|_\infty\le M+M^2\|v\|_\infty$ 和 $\|v\|_\infty\le1+\|u\|_\infty$ 得到 (3)。有限卷积的半径消去与最后的不等式见 Lean。

## 2　充分性与固定误差的上界

设 $F(\theta)=\sum a_j\sin(j\theta)$，则 $F'=D$，

$$
U(s)=\max_\theta\operatorname{Im}F(\theta+\mathrm i s)
 =\max_\theta\int_0^s\operatorname{Re}D(\theta+\mathrm i v)\,dv .
$$

对小的正 $s$ 有

$$
U(s)\le s\tau+C_V s^{m+1}. \tag{4}
$$

证明如下。离开所有最高点的固定邻域，有 $D\le\tau-c$，小虚部下由连续性仍有余量。在 $\theta_i$ 附近写 $y=\theta-\theta_i$，解析展开为
$D(\theta_i+w)=\tau-c_i w^{m_i}+O(|w|^{m_i+1})$。若 $|y|\ge K v$，取足够大的固定 $K$，则 $\operatorname{Re}(y+\mathrm i v)^{m_i}\ge |y|^{m_i}/2$。缩小邻域后高次项可被主项吸收。若 $|y|<K v$，实部至多为 $\tau+O(v^{m_i})$。取各个最高点中的最小阶后积分即得 (4)。

取 $s=t^{-1/(m+1)}$，于是 $ds-tU(s)\ge (d-t\tau)s-O_V(1)$。由 (3) 得 (1) 的充分性。若只求固定精度，右侧大于等于 $\log(1+2/\epsilon)$ 就够，得到 (2) 的上界。

## 3　为何有界的标准化余量还不够

若 (1) 右侧不成立，则沿一条子序列可将 $d$ 增至 $d_*=\lceil t\tau+A_0 t^{1/(m+1)}\rceil$，其中 $A_0$ 为固定正常数。次数增大只会降低最佳误差。反设有次数至多 $d_*$ 的 $Q_t$ 使相对误差趋于零。构造

$$
Y_t(z)=z^{d_*}Q_t((z+z^{-1})/2)/A(z).
$$

原点奇点可去。单位圆上 $Y_t$ 与相位 $g$ 的距离一致趋零，这里的 $g$ 使用 $d_*$。由最大模原理，整个闭单位圆盘上 $|Y_t|\le2$。

取一个接触阶为 $m$ 的最高点 $\theta_0$，令 $h=t^{-1/(m+1)}$。在上半平面定义

$$
B_t(w)=Y_t(e^{\mathrm i(\theta_0+hw)})/g(e^{\mathrm i\theta_0}).
$$

这些解析函数一致有界于 2。对实 $u$ 属于任意有界区间，归一化相位的角度变化为

$$
(d_*-t\tau)hu+t\int_0^{hu}(\tau-D(\theta_0+v))\,dv
 \longrightarrow A_0u+\frac{c_0}{m+1}u^{m+1},
$$

一致于该区间。因此 $B_t(u)$ 在实轴局部一致趋于整函数

$$
B(w)=\exp\left(\mathrm i A_0 w+\mathrm i c_0 w^{m+1}/(m+1)\right)
$$

的边界值。

为避免从边界收敛直接跳到域内收敛，用 Montel 定理取上半平面内局部一致收敛的子列，极限为 $B_*$。在单位上半圆盘的边界对 $B_t-B$ 写 Cauchy 积分。直径上的积分趋零，上半圆弧的积分由有界控制收敛。对下半圆盘内任一点，原积分为零，故只剩上半圆弧的极限积分为零。这个弧积分关于取值点在整个开圆盘内解析，由恒等定理它也在上半圆盘内为零。再用一次 Cauchy 公式得 $B_*=B$，进而在上半平面处处相等。

但在 $\arg w=3\pi/(2(m+1))$ 的射线上，$B$ 的模趋于无穷，矛盾。这证明了必要性。论证只用一个最高点附近的相位，因而其他峰的振荡抵消不会破坏结论。

## 4　从非负核得到必要次数

设 $Q$ 为正多项式，次数至多 $d$，$H(\theta)=\log Q(\cos\theta)$。以 $\mathcal D$ 表示圆周上的乘子 $|j|$。对任意非负、圆周平均为 1 的光滑核 $K$ 有

$$
K*\mathcal D H\le d .
$$

逐根写 $\zeta=(w+w^{-1})/2,\ |w|<1$。该根对 $1-\mathcal D\log|\cos\theta-\zeta|$ 的贡献是两个平移 Poisson 核的平均，推导见[相对误差第 3 节](DIGITAL-RELATIVE.md)。因此卷积保持不等号。若相对误差至多 $\epsilon<1$，令 $M_\epsilon=\frac12\log((1+\epsilon)/(1-\epsilon))$，则

$$
d\ge t\max_\theta (K*D)(\theta)-M_\epsilon\|\mathcal D K\|_1 . \tag{5}
$$

这里所有积分都用圆周概率。减去常数后 $H-tV(\cos\theta)$ 的一致模不超过 $M_\epsilon$，且 $\mathcal D$ 消去常数。

### 4.1　带限核及固定误差下界

若 $K$ 的频率支撑在 $[-b,b]$，则 $\|\mathcal D K\|_1\le b$。$b=0$ 时显然。对 $b\ge1$，取 Fejér 核 $F_b(\theta)=b^{-1}|1+\cdots+e^{\mathrm i(b-1)\theta}|^2$，给半格点 $(2l+1)\pi/b$ 权重 $F_b((2l+1)\pi/b)/b$，$0\le l<b$。所得概率 $\nu_b$ 在 $|j|\le b$ 满足 $\widehat\nu_b(j)=1-2|j|/b$。对 $0\le j\le b$，离散平均只保留 $j$ 和 $j-b$ 两个频率，后者反号，超过支撑的项按零处理。故 $\mathcal D K=b(K-\nu_b*K)/2$，两项均为非负、积分为一。

选正整数 $l$ 使 $2l>m+1$，令

$$
K_{N,l}(y)=c_{N,l}\left|1+e^{\mathrm i y}+\cdots+e^{\mathrm i(N-1)y}\right|^{2l}
$$

并归一化。其次数为 $l(N-1)$。因为未归一化的基和之模至多为 $\min(N,\pi/|y|)$，且在 $|y|\le1/N$ 至少为 $2N/\pi$，有

$$
K_{N,l}(y)\ll_l N(1+N|y|)^{-2l},\qquad
 \int_{-\pi}^{\pi}|y|^m K_{N,l}(y)\frac{dy}{2\pi}\ll_{m,l}N^{-m}.
$$

在阶数为 $m$ 的全局最高点，卷积值至少为 $\tau-O_V(N^{-m})$。把 $N\asymp t^{1/(m+1)}$ 代入 (5)，得到 (2) 的下界。若最高点阶数不同，必要次数下界还可以用其中**最大**的阶数，因 (5) 可在任意一个峰处应用。

计算时不展开长数组。核的第 $j$ 个系数除以零次系数，等于
$(1+z+\cdots+z^{N-1})^{2l}$ 在 $l(N-1)-|j|$ 和 $l(N-1)$ 处的系数比。用 $(1-z^N)^{2l}(1-z)^{-2l}$ 即得有限二项式和，项数至多 $l$。因此只需计算 $V$ 中实际出现的有限多个频率。

### 4.2　有理半径与平滑核

取有理 $R>1,\ s=\log R$。在 (3) 中，$\sinh(js)=(R^j-R^{-j})/2$ 全为有理数。若 $a_j,t$ 有理，可用 Bernstein 细分给 $tU(s)$ 求上界，再用 $\log R$ 下界和 $\log(1+2/\epsilon)$ 上界。于是

$$
\left\lceil\frac{tU(s)+\log(1+2/\epsilon)}s\right\rceil
$$

给出充分次数。保留 $U$ 而不先给每一项取绝对值，能看见平坦峰处的抵消。

必要次数还可用核 $K=(1-\sinh(s)\partial_s)\mathcal P_{e^{-s}}$。因为 $|\partial_s\log\mathcal P_{e^{-s}}|\le1/\sinh s$，它非负且均值为一。其乘子为 $(1+|j|\sinh s)R^{-|j|}$，也是有理数。令 $r=1/R$，以 $z=re^{\mathrm i\theta}$ 展开，

$$
\mathcal D K=2\operatorname{Re}
 \left(\frac z{(1-z)^2}+\sinh s\,\frac{z(1+z)}{(1-z)^3}\right).
$$

利用 $\int |1-z|^{-2}\,d\theta/(2\pi)=1/(1-r^2)$ 和 $|(1+z)/(1-z)|\le(1+r)/(1-r)$，有
$\|\mathcal D K\|_1\le(2+\cosh s)/\sinh s$。代回 (5) 即可。对数外包和幂函数的试点都使用有理运算。

`potential.py --finite`把 $t$ 吸收进输入系数，另试[三阶 Taylor 界和通用下界](DIGITAL-RELATIVE.md)，取最强的已核验两端。试点不要求全局最优。若 `upper_R` 或 `lower_R` 非空，就采用对应的有理半径。若 `kernel` 非空，下端用 4.1 节的核。其余使用 `taylor_upper_s` 或 `taylor_lower_s`。大尺度不展开逼近多项式。需要实际多项式系数和相邻次数的严格见证时，用 `relative.py --target`。

## 5　怎样精确找出接触阶

`contact.py`不从近似最大值猜根的重数。令
$P(y)=\sum_j j a_j T_j(2y-1)$，取 $y=(1+\cos\theta)/2$。

1. 单独拿出 $P'$ 在 0、1 的根。若其重数为 $b$，端点的角度接触阶为 $2(b+1)$。用多项式最大公因式分解其余导数，记 $q_i$ 为所有重数恰为 $i$ 的根对应的无重因子。内部极大点只可能来自奇数 $i$，阶为 $i+1$。
2. 对有内部实根的候选因子令 $q=\prod q_i$。在模 $q$ 的空间中考虑乘以 $P$ 的线性算子。其特征值是各根处的函数值。第 $k$ 次幂的迹为 $P^kq'\bmod q$ 的 $\deg q-1$ 次系数，因为 $q$ 首一且无重根，在各根上作 Lagrange 插值即可证明。由 Newton 恒等式计算特征多项式，再乘上两个端点值的线性因子并去重。
3. 用 Sturm 变号数将包含最大值的开区间缩至恰有一个不同的候选数值。候选数值还可能来自区间外的根，故每次分割时用实际可达性选择一侧。分割点 $v$ 选在候选值以外。对每个 $q_i$，从 $q_i,q_i'(P-v)\bmod q_i$ 开始作负余式链。0 处变号数减 1 处变号数，等于内部各实根 $x$ 上 $\operatorname{sgn}(P(x)-v)$ 的和。理由是中间项过零时相邻两项异号，首项过简单根时变号数的下降量恰为该符号。再用 $P-v$ 换成 1 计算根数，二者相加除以 2 得到严格高于分割点的根数。
4. 最后用开区间左端作同一个符号查询，连同端点逐类保留。所有剩下的点都达到实际最大值，即使多个峰同高也全部保留。若所有候选接触阶本就相同，可直接返回。

`contacts` 是各个不同的角度接触阶。`transition_power` 为 (1) 中的 $1/(m+1)$。这个指数描述的是固定形状随倍率放大的极限，不能将它当成某个有限精度所需加上的整数。

## 6　非多项式的版本

还可取连续实偶对数轮廓 $V(\cos\theta)$，只要求它的圆周乘子 $\mathcal D V$ 为一个连续函数 $D$。这里按 Fourier 系数定义，常数项为零。记 $\tau=\max D$，则固定正比例余量的分界仍为 $\tau$。当 $d/t\ge\tau+\eta$，$\eta>0$，有 $E_d(t)\to0$。当 $d/t\le\tau-\eta$ 时最佳相对误差趋向 1。

对下界，只需先在 (5) 中固定一个充分窄的非负带限核，使 $\max(K*D)>\tau-\eta/2$。这迫使 $M_\epsilon$ 至少按 $t$ 线性增长。对上界令 $P_h=\mathcal P_{e^{-h}}*$，用 $V_h=2P_h V-P_{2h}V$。由

$$
V-P_hV=\int_0^h P_v D\,dv
$$

及 Poisson 平均对连续函数的一致逼近，$\|V_h-V\|_\infty=o(h)$。积分恒等式逐个 Fourier 系数成立，两侧连续。$V_h$ 在宽度 $h$ 的开带内解析。对 $s=h/2$，$\operatorname{Re}D_h(\theta+\mathrm i v)$ 在 $0\le v\le s$ 一致趋向 $D(\theta)$，因为它等于 $P_{h-v}D+P_{h+v}D-(P_{2h-v}D+P_{2h+v}D)/2$。所以 $U_h(s)\le s(\tau+o(1))$。

固定 $B>0$，令 $h=B/t$。此时 $t\|V_h-V\|_\infty=o(1)$，由 (3) 对 $V_h$ 的上界，原权误差的上极限至多 $2/(\exp(B\eta/4)-1)$。再令 $B\to\infty$。这一步不需要 $D$ 的傅里叶系数绝对可和，也没有从连续性推出 (1) 的更精细尺度。程序仅处理有限的有理切比雪夫输入。
