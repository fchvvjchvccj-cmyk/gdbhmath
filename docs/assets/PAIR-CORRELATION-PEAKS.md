# 多少个同量级的峰足以控制零点对关联的单点值

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-p)　·　[28　条件归约和覆盖障碍](../INDEX.md#t28)

2026-12-15 · [数学资产库](../MATH-ASSETS.md) · [有符号反射窗](REFLECTED-WINDOWS.md) · [截断点与方差判据](WINDOW-ENERGY-CRITERIA.md) · [有限域矩形放大](RECTANGLE-AMPLIFICATION.md)

**用途。** 已知每个单位区间上的积分有统一上界，想控制指定频率的函数值。对 Montgomery 的核，一个高值至少占据宽度约 $1/\log T$ 的一段区间。若这个值还能在同一个单位区间内的许多分离频率上重现，就可以用同一份积分上界同时限制它们。目标频率为 $\alpha$ 时，足够的重现次数为 $\gg(\log T)/\alpha$。

**状态。** 下文给出纸面推导，未做 Lean 核验。第 3 节给出足够的重现次数。**真实零点是否满足这条传播条件仍待证明。** 第 4 节给出有限域中的来源，第 5 节说明两个直接推广为什么失效。

## 1. 要控制哪个量

取充分大的 $T$，记 $L=\log T$，对数均为自然对数。$\gamma$ 遍历黎曼 $\zeta$ 函数非平凡零点在 $(0,T]$ 内的纵坐标，按重数计。设

$$
w(u)=\frac4{4+u^2},\qquad
F(x,T)=\sum_{\gamma,\gamma'}x^{i(\gamma-\gamma')}w(\gamma-\gamma'),\qquad
G_T(\alpha)=\frac{2\pi}{TL}F(T^\alpha,T).
$$

$F$ 采用 [Goldston–Suriajaya 式 (22)](https://arxiv.org/pdf/2110.14250#page=4) 的记法，$G_T$ 对应 [Carneiro、Chandee、Chirre、Milinovich 第 1.2 节](https://arxiv.org/pdf/2108.09258#page=2) 的 $F(\alpha,T)$。下文引用的式号以这两篇预印本为准。

[Goldston–Suriajaya 定理 5(B) 的附加条件 (29)](https://arxiv.org/pdf/2110.14250#page=5) 换元后为

$$
F(x,T)\ll T\log x\quad(T\le x\le T^{\log T})
\quad\Longleftrightarrow\quad
\boxed{G_T(\alpha)\ll\alpha\quad(1\le\alpha\le L).} \tag{1}
$$

常数必须对整个区间一致。只在 $1\le\alpha\le 2$ 上取得界，或者对每个固定 $A$ 在 $[1,A]$ 上取得依赖 $A$ 的界，都没有覆盖式 (1)。

## 2. 两个已知输入怎样配合

### 核保证高值附近仍然够大

令 $S_T(v)=\sum_\gamma e^{iv\gamma}$。把
$\int_{\mathbb R}e^{-2|v|}e^{iuv}\,dv=w(u)$
代入有限双和，得到

$$
G_T(\alpha)=\frac{2\pi}{TL}
\int_{\mathbb R}e^{-2|v-\alpha L|}|S_T(v)|^2\,dv.
$$

因此 $G_T$ 非负。比较两个平移后的核，三角不等式给出

$$
e^{-2L|h|}G_T(\alpha)
\le G_T(\alpha+h)\le e^{2L|h|}G_T(\alpha). \tag{2}
$$

这一步对任意有限实数多重集都成立，无须黎曼猜想，也无须点间距下界。下文称一个达到指定高度的点为峰，不要求它是局部极大点。

### 单位区间积分对位置一致有界

在黎曼猜想（RH）下，对充分大的 $T$ 有绝对常数 $C$ 使

$$
\sup_{b\in\mathbb R}\int_b^{b+1}G_T(u)\,du\le C. \tag{3}
$$

[Carneiro 等人定理 9](https://arxiv.org/pdf/2108.09258#page=11)给出 $b\ge1$ 时更精细的区间界。为避免把固定区间的渐近式直接套到随 $T$ 移动的区间，这里另给式 (3) 的短证明。

令 $\tau(t)=(1-|t|)_+$，$c=b+1/2$。在 $[-1/2,1/2]$ 上有 $2\tau\ge1$。把 $G_T$ 展开为非负系数的有限指数和，因
$\int\tau(t)e^{iut}dt=(\sin(u/2)/(u/2))^2\ge0$
（$u=0$ 时取极限值），每个平移相位的实部至多为一，故

$$
\int_b^{b+1}G_T(u)\,du
\le 2\int_{-1}^{1}\tau(t)G_T(c+t)\,dt
\le 2\int_{-1}^{1}\tau(t)G_T(t)\,dt.
$$

由 [Goldston–Suriajaya 式 (23)](https://arxiv.org/pdf/2110.14250#page=5) 和偶性，$|t|\le1$ 时
$G_T(t)\ll L e^{-2L|t|}+|t|$。右端积分为 $O(1)$，证明了对所有 $b$ 的一致性。

## 3. 可以直接复用的分离点估计

**引理。** 固定 $d>0$。若 $\beta_1,\ldots,\beta_K$ 落在一个长度为一的区间内，任意两点距离至少 $d/L$，则在式 (2)、(3) 下，对 $L\ge d$ 有

$$
\boxed{\displaystyle
\sum_{j=1}^K G_T(\beta_j)\le\frac{2CL}{1-e^{-d}}.} \tag{4}
$$

**证明。** 以各点为中心取半径 $d/(2L)$ 的区间。它们内部互不相交，总体落在一个长至多 $1+d/L\le2$ 的区间内。由式 (2)，每个小区间贡献至少

$$
G_T(\beta_j)\int_{-d/(2L)}^{d/(2L)}e^{-2L|h|}\,dh
=\frac{1-e^{-d}}{L}G_T(\beta_j).
$$

把贡献相加，再对覆盖它们的两个单位区间使用式 (3) 即得。

**条件推论。** 给定 $1\le\alpha\le L$。只要能找到上述分离点，使
$G_T(\beta_j)\ge\eta_j G_T(\alpha)$，其中 $0\le\eta_j\le1$，就有

$$
G_T(\alpha)\sum_j\eta_j\le \frac{2CL}{1-e^{-d}}.
$$

因此，若对所有充分大的 $T$ 和全部目标 $\alpha$ 都能做到 $\sum_j\eta_j\ge c_0 L/\alpha$，其中 $c_0,d>0$ 固定，就得到式 (1)。允许包含分离点的单位区间随 $T,\alpha$ 改变。若每个点都保留原高度的固定正比例，则足够的点数为 $K\gg L/\alpha$。

| 目标频率 | 足够的同量级分离点数 | 能看出的限制 |
| --- | --- | --- |
| $1\le\alpha\le 2$ | $\gg L$ | 只知道原峰附近的一小段，仍差一个对数 |
| $\alpha=\sqrt L$ | $\gg\sqrt L$ | 保留的高度比例若下降，须按 $\sum_j\eta_j$ 重新核算 |
| $\alpha\asymp L$ | 一个 | 直接用式 (4) 的单点界即可 |

**容许误差。** 若只得到 $G_T(\beta_j)\ge\eta_j G_T(\alpha)-e_j$，其中 $e_j\ge0$，则把式 (4) 右端加上 $\sum_j e_j$ 即可。只要 $\sum_j e_j\ll L$，相同门槛仍然足够。例如 $\asymp L/\alpha$ 个分离点各有 $O(\alpha)$ 的加性误差时，总误差仍在允许范围内。

**计数限制。** 这些点数是充分条件。式 (1) 本身没有指定产生分离点的变换。若分散在 $m$ 个单位区间，逐区间套用式 (4) 会损失因子 $m$。若只在同一段宽 $O(1/L)$ 的峰内加密采样，满足给定间距的点数仍为 $O_d(1)$。

## 4. 有限域中的来源与可迁移部分

素性证书仓库 Lucas 第 41 轮 §1.1 给出有限直积上的纸面论证。以下拆出最后的轨道计数，方便独立检查它需要什么。

固定正整数 $s$ 和 $0<\epsilon<1$。设 $p$ 为充分大的奇素数，$R=(\mathbb F_{p^2})^s$，$U=\{u\in\mathbb F_{p^2}^\times:u^{p+1}=1\}$，$A\le U^s$，$\mu$ 为 $A$ 上的均匀概率。原文要求各坐标像、任意两不同坐标的积像和商像均至少有 $p^\epsilon$ 个元素。前面的卷积展平论证使用加性能量、Balog–Szemerédi–Gowers 定理和加法覆盖，目标是在 $k=O_{s,\epsilon}(1)$ 次倍增后使 $\nu=\mu^{*2^k}$ 满足
$\|\nu\|_2^{-2}>p^{2s-\epsilon/2}$。这里取加性卷积和计数测度。

**在给定这条范数界后**，写 $\widehat\nu(\chi)=\sum_{x\in R}\nu(x)\chi(x)$。乘以 $a\in A$ 保持 $\nu$ 不变，所以 $\widehat\nu(\chi(a\,\cdot))=\widehat\nu(\chi)$。非平凡加性特征至少在一个坐标上非平凡，该坐标上不同的非零乘子给出不同特征，故轨道大小至少为 $p^\epsilon$。由 Plancherel，

$$
p^\epsilon|\widehat\nu(\chi)|^2
\le\sum_{\chi'}|\widehat\nu(\chi')|^2
=p^{2s}\|\nu\|_2^2<p^{\epsilon/2}.
$$

再用 $\widehat\nu=\widehat\mu^{\,2^k}$，得 $|\widehat\mu(\chi)|< p^{-\epsilon/(4\cdot 2^k)}$。这里只复核了这个条件推论，未重新证明原文所需的展平估计。

在零点问题中，式 (3) 代替平方和上界，式 (2) 使一个点的高度产生可积分的贡献。**仍需单独证明的步骤是从指定频率产生足量的分离频率，并保证它们保留足够的高度。** [矩形放大](RECTANGLE-AMPLIFICATION.md)中复制的是有限域上的窗口值，所用乘法条件也需要独立核对。

### 另外两种频率工具的适用范围

`LucasFrequency.joint` 可以保留旧事件的真实总质量。设在有限集上 $u=\sum_i c_i f_i$、$v=m+\sum_j d_j g_j$，并且每对都有 $|\sum_z f_i(z)g_j(z)|\le E$。直接展开并用三角不等式得

$$
\left|\sum_z u(z)v(z)-m\sum_z u(z)\right|
\le E\left(\sum_i|c_i|\right)\left(\sum_j|d_j|\right).
$$

这条引理需要事先给出混合和上界。若用于指数相位，频率和为零的组合可能贡献整个集合的大小，应先把它们单列。用复内积时须把共轭放进相应的因子。

`E0a-ray` 的同时逼近 对任意 $k$ 个实数 $\theta_i$ 和整数 $Q\ge2$，可找到 $1\le d\le Q^k$，使每个 $d\theta_i$ 离整数至多 $1/Q$。把 $0,\ldots,Q^k$ 对应的小数部分向量分入 $Q^k$ 个边长 $1/Q$ 的方盒，同盒两项相减即可。取 $\theta_i=\gamma_i L/(2\pi)$，只说明选定的 $k$ 个相位可在某个平移量上近似重合。它没有保证平移落在同一单位区间、控制其余频率或产生第 3 节要求的分离点数。

## 5. 两项不能略过的反向检查

**等距且单位平均受控，仍可有高峰。** 取模型点
$\gamma_j=2\pi j/L$，$1\le j\le J=\lfloor TL/(2\pi)\rfloor$，按第 1 节公式定义 $G_T^{\rm mod}$。各相位为 $e^{2\pi i\alpha(j-k)}$。任意单位区间积分都只剩对角项，故

$$
\int_b^{b+1}G_T^{\rm mod}(\alpha)\,d\alpha
=\frac{2\pi J}{TL}\le1.
$$

但 $\alpha=2$ 时所有相位等于一。仅保留 $|j-k|\le L/(2\pi)$ 的 $\gg JL$ 对，每项权重至少为 $4/5$，得到 $G_T^{\rm mod}(2)\gg L$。这组模型点满足式 (2)、(3) 且间距恰为 $2\pi/L$，仍不满足式 (1)。它们没有真实零点的全部算术性质，例如在 $\alpha=1$ 处同样共振，与式 (23) 的真实零点估计不符。

**精确缩放无法照搬。** 固定 $T$。若对某个实数 $a$ 和所有实数 $\alpha$ 都有 $G_T(a\alpha)=G_T(\alpha)$，且 $|a|\ne1$，用 $a$ 或 $1/a$ 反复收缩到零，连续性迫使 $G_T$ 为常数。$a=0$ 时直接得到同一结论。只要存在两个不同纵坐标，有限和逐项求导给出

$$
G_T''(0)=-\frac{2\pi L}{T}
\sum_{\gamma,\gamma'}(\gamma-\gamma')^2w(\gamma-\gamma')<0.
$$

因此全局实数缩放只剩 $\pm1$。即使只要求同一个 $a$ 在某个开区间上给出精确等式，结论也一样。因为两边都是有限指数和，在该区间相等就处处相等。这条排除不涉及依赖目标点的单次比较或允许误差的不等式。

## 6. 对中心三角和能推出什么

令 $\Lambda$ 为冯·曼戈尔特函数，$\psi(x)=\sum_{n\le x}\Lambda(n)$。在 RH 下若补齐第 3 节的传播条件，则由式 (1) 和 [Goldston–Suriajaya 定理 5(B)](https://arxiv.org/pdf/2110.14250#page=5) 得

$$
\int_0^x|\psi(t+h)-\psi(t)-h|^2\,dt\ll hx\log x
\quad(1\le h\le x,\ x\ge2),
\qquad
|\psi(N)-N|\ll\sqrt N\log^{3/2}N.
$$

同一定理还给出 $\mathcal E(N)\ll N\log^2N$。[式 (12)](https://arxiv.org/pdf/2110.14250#page=3) 的带符号积分展开后，正交性恰好保留 $a+b=n\le N$，半径因子 $r^{a+b-n}$ 等于一。由[式 (18)](https://arxiv.org/pdf/2110.14250#page=4) 得到

$$
\left|\sum_{\substack{a,b\ge1\\a+b\le N}}
(\Lambda(a)-1)(\Lambda(b)-1)\right|
=|E(N)|\le\mathcal E(N)\ll N\log^2N.
$$

**两条路线的区别。** 峰值传播这条路仍需通过式 (1) 的对关联上界。[反射窗路线](REFLECTED-WINDOWS.md)直接分解带符号的三角和，可以尝试保留各项的正负抵消。这里没有从三角和反推出式 (1)，也没有从 $\mathcal E(N)$ 的上界推出每个截断点的全部补零长窗能量界。后者会额外约束 $\psi(N)-N$，见[截断点与方差判据](WINDOW-ENERGY-CRITERIA.md)。

[官方题面](https://github.com/CGandGameEngineLearner/goldbach-proofs/blob/c6a5a42cd0b842eec733443a0beacaa839792dba/research/problems/goldbach/routes/rh-grh-windows/tasks/L-goldbach-centered-triangle-log-saving.json)控制的是保留素数幂的累加量，不能据此断言每个指定偶数都有素数表示。
