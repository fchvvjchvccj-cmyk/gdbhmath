# 第五轮 · 只用较小素数的临界容量比较

整理　**Le Cao**　·　[首页](../../README.md) · [总索引](../README.md) · [素数分拆、量子方法与筛法](../contents/research-quantum.md)

2026-12-16 · [总表](CROSS-PAIRS.md) · [四段偏差](CROSS-PAIR-STRIPS.md) · [原临界缺额](../assets/ZERO-REFLECTED-MARGINS.md) · [三种边际](CROSS-PAIR-THREE-MARGINS.md)

本篇为无条件纸面推导。把[信息下限方向第 3 节](../assets/ZERO-REFLECTED-MARGINS.md)的临界库存差改写为只需合数的两项误差。逐个偶数的充分条件和几乎所有偶数的证明分开。全篇的 $n=M-q$ 在 $(.30M,.40M]$。不预置其中任何素数的位置或与 $q$ 的配对数量。

## 1. 把总库存降到可独立估计的筛限

取 $b=b_E$ 或 $b_H$，见[窄盒](CROSS-PAIR-ROUGH.md)。$L=\log M,\ \rho=\mathfrak S(M),\ X_b=\sum b,\ T_b=\rho X_b/L$。设 $Y=\exp(\sqrt L)$，$Z=M^{\gamma_*}$，其中 $1/4<\gamma_*<1/3$ 满足

$$
R_c(\gamma_*)=1,\qquad R_c(s)=c_2(s)+c_3(s)
$$

且 $.28<\gamma_*<.29$。写 $Q_y$ 为 $P^-(n)\ge y$ 的 $b$ 总权，$C_y$ 为其中的合数权，暂含重复底数。定义 $R(u)=\sum_{j\ge1}c_j(1/u)=u\omega_{\rm B}(u)$ 及

$$
\bar C_y=\rho \sum_{q} b(q)\frac{R(\log n/\log y)-1}{\log n},
 \qquad e_y=C_y-\bar C_y,\qquad
 T_b^\natural=\rho\sum_q b(q)/\log n .
$$

这里 $y=Y,Z$。$\bar C_y$ 用无反射乘积权和实积分，不读 $n$ 的素性。定义中的减 1 是去掉单坐标积分 $c_1$。两个 $C_y$ 均可只用至少两个素数的乘积，所有因子必 $\le .40M/Y$。

对每个充分大的偶数，任意固定 $A>0$，有

$$
\begin{aligned}
 Q_Y&=\rho X_b e^{-\gamma_E}/\log Y+O_A(M/L^A),\\
 S_1(b)&=T_b^\natural-e_Y+O_A(M/L^A),\\
 S_1(b)-C_Z&=T_b^\natural-\bar C_Z-e_Y-e_Z+O_A(M/L^A).
 \end{aligned} \tag{1}
$$

最后一式可以从 $Q_Y-(C_Y-C_Z)-2C_Z$ 直接计算，临界合数在这个**差额**中系数为 $-2$。只求 $S_1$ 时系数为 $-1$。

**下筛精度。** $Q_Y$ 用小于 $Y$ 的素数容斥至相邻两层，深度 $\lceil(\log L)^2\rceil$ 和下一层。实际模数 $\le\exp(O(\sqrt L(\log L)^2))=M^{o(1)}$，每模数系数绝对值至多 1。两级主量差由 $\sum_{p<Y,p\nmid M}1/(p-1)\ll\log L$ 与阶乘给任意对数节省。用[三、四素数乘积盒分布](CROSS-PAIR-SUPPLY.md)控制总绝对误差。$p\mid M$ 且 $p<Y$ 时因 $q$ 粗糙不可能命中。主乘积

$$
\prod_{p<Y,p\nmid M}(1-1/(p-1))
 =\rho e^{-\gamma_E}/\log Y+O_A(L^{-A})
$$

由素数定理带任意对数精度的 Mertens 乘积及 $\sum_{p\mid M,p\ge Y}1/p\ll L/Y$ 得到。$\gamma_E$ 为欧拉常数。

**积分端。** 对 $u\asymp\sqrt L$，$R(u)=u e^{-\gamma_E}+O_A(L^{-A})$。为避免把此式当成真实反射端供给，给出纯积分证明。[对数矩篇第 4 节](CROSS-PAIR-LOG-MOMENTS.md)的振幅递推给 $\omega_{\rm B}$ 一个极限，距极限至多 $1/(2(\lfloor u\rfloor)!)$。若 $h(x)=\mathbf1_{x\ge1}/x$，按 $j$ 个实坐标卷积有 $\omega_{\rm B}(u)=\sum_{j\ge1} h^{*j}(u)/j!$，在 $u<1$ 延为零。故

$$
\int_0^\infty\omega_{\rm B}(u)e^{-su}du
   =\exp\left(\int_s^\infty e^{-v}dv/v\right)-1 .
$$

括号内为 $-\log s-\gamma_E+o(1)$，由 $\Gamma'(1)=-\gamma_E$ 分部积分即得。乘 $s$ 令 $s\downarrow0$ 确定极限。结合 $S_1=Q_Y-C_Y$ 即证 (1)。这一步完全没有调用 $n$ 窗的素数计数。

## 2. 临界缺额和移动临界线

在本节取 $b=b_E$。令 $\kappa=-\gamma_*R_c'(\gamma_*)>0$。$c_2=\log((1-s)/s)$ 有严格负导数，$c_3$ 的单纯形积分在内点光滑递减。由于 $n$ 在内段，

$$
T_E^\natural-\bar C_Z
  =\frac{\kappa\rho}{L^2}\sum_q b_E(q)\log(M/n)+O(T_E/L^2).\tag{2}
$$

更准确地，令

$$
\mu_I=10\int_{.30}^{.40}\log(1/u)\,du,\qquad
 Z_\beta=\exp(\gamma_* L+\beta)
$$

其中 $\beta$ 固定有界。逐个 $d=ab'$ 对 $c$ 用素数定理和分部求和，$\sum b_E(q)\log(M/n)=(\mu_I+O(1/L))X_E$。于是

$$
T_E^\natural-\bar C_{Z_\beta}
   =\kappa(\mu_I+\beta/\gamma_*)T_E/L+O(T_E/L^2). \tag{3}
$$

整体库存的主项翻转位置是 $\beta=-\gamma_*\mu_I$。在同一位置逐行消除偏移则应改用 $y(n)=n^{\gamma_*}$，因为此时 $R_c$ 的自变量恒为 $\gamma_*$。整体翻转不保证任意位置分段上都翻转。

**每个偶数的充分条件。** 若对某固定 $\eta>0$ 有

$$
e_Y+e_Z\le(\kappa\mu_I-\eta)T_E/L, \tag{4}
$$

则 $N_\square\ge C_Z+(\eta-o(1))T_E/L>0$。用 $Q_Y$ 的实际相邻容斥下界并减去合数上界也可给有限证书。若只求半盒供给，$e_Y\le(.5-\eta)T_E$ 就够。再与[四段篇式 (1a)](CROSS-PAIR-STRIPS.md)合用，分别有

$$
e_Y/T_b<.32279-\eta\quad(b=b_H),\qquad
 e_Y/T_b<.28279-\eta\quad(b=b_E)
$$

足以推出 $D_{H,4}<.42T_H$、$D_{E,4}<.38T_E$。各自只要求本列的前提。没有证明这些逐点误差条件。精确读完 $C_Y$ 再相减仍是筛到素数的等价工作。式 (4) 的意义是把需要的单侧估计写在全由较小素数相乘的支撑上。

## 3. 无须先估计 $N$ 的平均证明

任给固定 $A,B>0$，除 $[X,2X]$ 内 $O_{A,B}(X/\log^B X)$ 个偶数外，

$$
|e_Y|+|e_Z|\ll_{A,B} M/L^A . \tag{5}
$$

同样适用于任意固定有限组 $\beta$。关键是允许反射合数的底数个数随 $M$ 增长。以下证明只对 $j\ge2$ 使用素数乘积。

**大弧输入。** 固定冻结的 $y$，$y\asymp\exp(\sqrt{\log X})$ 或 $y\asymp X^{\gamma_*}$。在 $t\asymp X$ 的反射窗用 $f_y(t)$ 指示 $P^-(t)\ge y$ 的合数。对 $r\le\log^K X,(a,r)=1,|\xi|\le\log^K X/X$ 及窗内任意子段 $J$，

$$
\sum_{n\in J}f_y(n)e(n(a/r+\xi))
 =\frac{\mu(r)}{\varphi(r)}
   \int_J \frac{R(\log t/\log y)-1}{\log t} e(\xi t)\,dt
       +O_{K,N}(X/\log^N X), \tag{6}
$$

其中 $e(x)=\exp(2\pi i x)$。若 $y$ 跨目标窗变化，可按固定常数倍的 $X$ 取外包。去除重复底数和在有标号积分的素数和中放回重复项，误差分别至多 $O(X/y)$，因除以 $j!$ 后每个整数的重复计数至多 1。

对 $2\le j\le\log(3X)/\log y$ 的有标号和，给每个坐标分配一个模 $r$ 的单位类。按坐标逐一替换为 $dx/(\varphi(r)\log x)$。固定其余坐标乘积 $P$ 后，单坐标上限不超过 $3X/P$ 且不超过 $3X/y$。因 $\log y\gg\sqrt{\log X}$，[Siegel–Walfisz](https://tigerweb.towson.edu/akumchev/distributionofprimesnotes.pdf#page=10) 与分部求和给每个替换的误差 $\ll_{K,N'}(X/P)\log^{-N'} X$，可任取 $N'$。先固定其余坐标的实际素数或连续值，只对**正在替换的一个坐标**累加 $\varphi(r)$ 个余类的误差。其他坐标取总变差后要么是素数和，要么对全部余类积分，后一种的 $1/\varphi(r)$ 抵消类数。故所有 $j$ 的总损失最多另乘

$$
\log^K X\sum_{j\ge2}\frac{j}{j!}
 \left(\sum_{y\le p\le3X}p^{-1}+\int_y^{3X}\frac{dv}{v\log v}\right)^{j-1}
 \ll(\log X)^{K+O(1)}.
$$

这避免了 $\varphi(r)^j$ 或每个坐标各用一套网格。单位群乘积均匀，故最后只余一个 $\mu(r)/\varphi(r)$。以乘积为 $t$ 作雅可比变换给 (6)。实际所需坐标远小于 $M$，取实际窗口时每个至多 $.40M/Y$。

**转移。** 用[局部平均度数第 1 节](CROSS-PAIR-LOCALIZATION.md)的圆法，$q$ 侧照旧分有界个素数坐标。反射端 $f_y$ 是 0–1 权，小弧的 Bessel 上界逐字适用。大弧用 (6)，连续密度有界变差，因 $R(u)$ 单调且 $R(u)=O(u)$。把 $y$ 与两个窗口边界冻结到相对间距 $\log^{-P}X$ 的网格。改变 $y$ 的一格所涉及的整数至多 $O(X\log^{-P}X+X/y)$，由过线因子的倍数界。连续密度用 $R'(u)=\omega_{\rm B}(u-1)$ 有界得到相同所需精度。先选 $P$ 再提高固定格的对数精度。由此得 (5)。全程没有使用真反射素数的供应渐近式。

代回 (1)–(2)，$N_\square-C_Z\sim\kappa\mu_I T_E/L$。要求平方自由只改 $O(M/Z)$ 行。在[原双边际定理](../assets/ZERO-REFLECTED-MARGINS.md)的整数流条件下，$H_{\gamma_*}$ 与这个较小库存至多差 $O_A(M/L^A)$ 行，故独立复得

$$
N_\square-H_{\gamma_*}\sim\kappa\mu_I T_E/L .
$$

这里最后一次调用双边际配平只为识别 $H_{\gamma_*}$。对三类二元边际同时给出时，库存至少短缺这么多，不能单凭库存断言等号。[后续三边际篇](CROSS-PAIR-MARGIN-MIXING.md)通过换轴、傅里叶估计和整数流另证等号精度。
