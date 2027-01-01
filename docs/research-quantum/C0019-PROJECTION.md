# C0019　平方根以下的最佳线性约数近似能看见多少奇偶信息

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[C0019 专题](../contents/research-quantum.md#file-c0019)　·　[哥德巴赫问题与筛法奇偶性](../contents/2027-01-01.md#area-1)

2027-01-01 第二轮 · [同分母求和](C0019-DENOMINATORS.md)

**纸面定理。** 在全体中央整数上，以平方误差衡量近似质量。可以事后选择所有约数的任意实系数。相同的约数空间能解释第五根过筛指示的 $96.39\%$ 以上的平方能量，但对乘上刘维尔符号后的列，能解释的部分不到 $0.476\%$。这一版本无须 GRH。在 Dirichlet GRH 下，扩大到每个小模数的**全部剩余类**也有同一个极限。

本篇不对已经选出真素数的行取平均，误差也不只在通过第五根筛的位置计算。和[筛后整除判别](C0019-HALF.md)或[逐行有界的改权](C0019-CALIBRATE.md)的目标不同。§5 说明如何精确接回反射配对。

## 1　模型和答案

令 $I=(N/3,2N/3)\cap\mathbb Z$，$T=|I|$，$L=\log N$，$t=1/5$。对 $1\le j\le4$ 令 $X_j(n)$ 是 $I$ 中 $P^-(n)>N^t$ 且 $\Omega(n)=j$ 的指示，计重数，$X_1=P$ 是真素数指示。固定非零实向量 $w$，令 $F=\sum_j w_jX_j$。取 $D=\sqrt N/L^C$，$C$ 为充分大的固定常数。考虑两个子空间

$$
\mathcal V=\operatorname{span}\{\mathbf1_{d\mid n}:d\le D\},\qquad
 \mathcal A=\operatorname{span}\{\mathbf1_{n\equiv a\bmod d}:d\le D,\ a\bmod d\}.
$$

内积是 $I$ 上的未加权求和。对正交投影 $\Pi$，能解释的比例定义为

$$
\frac{\|\Pi F\|_2^2}{\|F\|_2^2}
     = 1-\min_{G\in\operatorname{im}\Pi}
                      \frac{\sum_{n\in I}|F(n)-G(n)|^2}{\sum_{n\in I}|F(n)|^2}.
$$

对 $\mathcal V$ 无条件、对 $\mathcal A$ 在 H 即 Dirichlet GRH 下，此比值有相同极限。下列是极限的严格包围。

| 列 | $w$ | 能解释的比例 |
|---|---|---|
| 第五根过筛 | $(1,1,1,1)$ | $(.9639,.9648)$ |
| 过筛后乘刘维尔符号 | $(-1,1,-1,1)$ | $(.004708,.004756)$ |
| 两素因子层 | $(0,1,0,0)$ | $(.4802,.4805)$ |
| $500(J-.398S)$ 对应的补数列 | $(-699,301,-699,301)$ | $(.1368,.1371)$ |
| 真素数 | $(1,0,0,0)$ | $1/2$ |

### 1.1　任意四层权的公式

沿用[单纯形积分](C0019-COMPOSITE.md)的 $b_j(s)$。置 $b_j(s)=0$ 当 $j\le0$ 或 $s\le j$。在下文出现的参数上令

$$
\alpha=1/2,\quad b=\sum_jw_j b_j(5),\quad H_w=\sum_jw_j^2 b_j(5),
 \quad u(x)=\frac{\sum_jw_j b_{j-1}(5(1-x))}{1-x},\quad
 v(x)=\frac{\sum_jw_j b_{j-2}(5(1-x))}{1-x}.
$$

令

$$
c(s)=s-\int_t^s (s-y)\frac{dy}y
       \quad (s\ge t), \qquad c(s)=s\quad(0\le s<t).
$$

在 $s\le.3$ 时 $c$ 非负且递增，因为后段的导数为 $1-\log(s/t)>0$。定义两个正测度

$$
d\nu_1(x)=\mathbf1_{t\le x\le\alpha}\,c(\alpha-x)\frac{dx}x,\qquad
 d\nu_2(x,y)=\frac12\mathbf1_{x,y\ge t,\ x+y\le\alpha}
                              (\alpha-x-y)\frac{dx\,dy}{xy}.
$$

记 $c_0=\alpha-\int d\nu_1-\int d\nu_2$。则极限等于 $G_w/H_w$，其中

$$
\boxed{\displaystyle
   G_w=c_0 b^2+\int (b-u(x))^2\,d\nu_1
       +\iint(b-u(x)-u(y)+v(x+y))^2\,d\nu_2 .}                      \tag{1}
$$

这些项依次来自分母中有零、一、两枚超过第五根的素数。$c_0$ 非负也由下文的计数证明。

## 2　约数空间的投影

以 $c_d(n)=\sum_{a\bmod d}^*\mathrm e(an/d)$ 记 Ramanujan 和。由约数展开及反演，$c_d$ 与 $\mathbf1_{d\mid n}$ 张成同一空间。在 $\mathbb C^I$ 中令

$$
e_\xi(n)=\mathrm e(\xi n)/\sqrt T,\quad
  \xi=a/d\bmod 1,\ (a,d)=1,\ d\le D .
$$

所有频率间距至少 $D^{-2}$，几何级数和逐行绝对求和给 Gram 矩阵与单位阵的算子范数距离

$$
\eta\ll D^2\log(2D)/T.
$$

具体地，从一个频率向圆两侧数第 $j$ 个点，到中心距离至少 $j/D^2$，单项内积至多 $O(D^2/(jT))$。取充分大 $C$ 则 $\eta=o(1)$。将每一分母下的系数方向压到单位常向量，仍有同一界，所对应的函数恰为 $c_d/\sqrt{T\varphi(d)}$。所有列关于复共轭对称，实列的最佳投影为实数列。

令 $m_d(F)=\sum_{n\in I}F(n)c_d(n)$。若 $U$ 的列为上述压缩后的向量，正交投影为 $U(U^*U)^{-1}U^*$，和 $UU^*$ 的算子范数距离 $O(\eta)$。于是

$$
\|\Pi_{\mathcal V}F\|_2^2
       =\frac1T\sum_{d\le D}\frac{m_d(F)^2}{\varphi(d)}
             +O(\eta\|F\|_2^2).                                     \tag{2}
$$

该式也给出近最优的具体约数权
$\sum_{d\le D}m_d(F)c_d(n)/(T\varphi(d))$。
由素数定理按有序乘积积分，$\|F\|_2^2=(H_w+o(1))T/L$。

### 2.1　计算每个分母的系数

对平方自由 $d\le D$，写 $\mathcal P_d=\{p\mid d:p>N^t\}$，$x_p=\log p/L$。因 $3t>\alpha$，至多两枚。一致地

$$
\frac L T\,m_d(F)=\mu(d)
 \left[b-\sum_{p\in\mathcal P_d}u(x_p)
       +\sum_{\{p,q\}\subset\mathcal P_d} v(x_p+x_q)\right]+o(1).
                                                                         \tag{3}
$$

事实上对粗数 $n$，
$c_d(n)=\mu(d)\prod_{p\in\mathcal P_d}(1-p\mathbf1_{p\mid n})$。
固定其中 $k$ 枚的乘积 $e$，$x=\log e/L$，$n=e m$ 给出

$$
\frac{eL}{T}\sum_{e\mid n}X_j(n)
                =\frac{b_{j-k}(5(1-x))}{1-x}+o(1).
$$

这里 $m\in I/e$，筛限仍是 $N^t$，实际可取的因子数至少为一，因为 $e\le\sqrt N$。不额外要求 $(m,e)=1$。这个估计可以在 $0\le x\le1/2$ 一致使用。把剩余乘积按有序元组计数后除以 $(j-k)!$，重复因子引起的误差至多 $O((N/e)N^{-t})$。非空的各素数轴下端均为固定正幂。以素数定理逐轴换积分，先固定其余因子，误差按倒数调和和相加，均省任意固定对数幂。再用乘积长度及因子对数份额换元，截点在 $O(1/L)$ 内变动，所处紧集上密度有界。$j-k=1$ 时不靠近单因子临界点。这个证明在其余层刚出现或消失时同样适用。

对非平方自由 $d$，若存在 $p\le N^t$ 且 $p^2\mid d$，则 $m_d(F)=0$。否则至多一枚大素数平方 $p^2\mid d$，不能再有别的大素因子。用 $c_{p^2}(n)=p^2\mathbf1_{p^2\mid n}-p\mathbf1_{p\mid n}$ 和同一单列计数得 $m_d(F)\ll_w T/L$。这些分母的 $1/\varphi(d)$ 总和 $\ll L^{O(1)}\sum_{p>N^t}p^{-2}=o(1)$，故可略去。

### 2.2　分母中的大素数如何分布

对 $d\le D$ 赋质量 $\mu^2(d)/(L\varphi(d))$。总质量趋于 $\alpha$。这里用

$$
\sum_{d\le X}\frac{\mu^2(d)}{\varphi(d)}
                    =\log X+O(1)\qquad (X\ge1).
$$

直接证明是将该序列写成 $1/n$ 与乘性序列 $h$ 的 Dirichlet 卷积，局部只有 $h(p)=1/(p(p-1)), h(p^2)=-1/(p(p-1))$ 两个非恒定项。$\sum h(n)=1$ 且 $\sum |h(n)|\log(2n)<\infty$，用调和和即可。

给每个大素因子贴一次标记，固定 $p$ 后余下模数的总质量贡献
$\{\log(D/p)+O(1)+O(L/p)\}/(L(p-1))$，最后一项由剔除同一素数产生。因此单标记质量的极限密度为 $(\alpha-x)dx/x$。对无序双标记同理，得到 $\nu_2$。这两步只需对 $\sum 1/p$ 使用 Mertens，固定对数幂的截断改变量在极限中消失。没有三标记，故从单标记扣掉双标记的两条边际正好得到 $\nu_1$。未标记的质量为 $c_0$。由 (3) 及 (2) 得 (1)。

## 3　允许所有剩余类时

本节使用 H。把 $\mathcal V$ 换成 $\mathcal A$ 时，除 $O(\eta\|F\|^2)$ 误差外多出的平方能量为

$$
\frac1T\sum_{d\le D}\sum_{a\bmod d}^*
           \left|\widehat F(a/d)-m_d(F)/\varphi(d)\right|^2.          \tag{4}
$$

在模 $d$ 的每组 $(v,d)=g$ 内先减去各类计数的共同均值。被减去的向量在所有既约频率上的 Fourier 值相等，故为 $m_d(F)/\varphi(d)$。剩余部分按所有频率 Parseval，代价为 $d$ 乘以各类偏差平方和。后者 $\ll_w NL^{O(1)}$。

为核实最后一步，对 $g\mid d$，只要 $X_j$ 有贡献，写 $n=gu$。剩余的 $u$ 有 $j-\Omega(g)\ge1$ 个素因子，且 $(u,d/g)=1$。有效的 $g$ 只由 $d$ 的有界多个大素数生成。对每枚模 $d/g$ 的非主特征 $\chi$ 有

$$
\left|\sum_{\substack{u\in I/g\\P^-(u)>N^t,\ \Omega(u)=j-\Omega(g)}}
                                     \chi(u)\right|
                       \ll \sqrt{N/g}\,L^{O(1)} .                    \tag{5}
$$

不能把重复因子的一般人数界直接用到平方根精度。为此以形式变量 $z$ 展开

$$
\prod_{N^t<p\le N}(1-z\chi(p)p^{-s})^{-1}
  =\exp\left(\sum_{\nu\ge1}\frac{z^\nu}{\nu}
       \sum_{N^t<p\le N}\chi(p)^\nu p^{-\nu s}\right).
$$

只取到四次，因子数固定。每个幂轴 $p^\nu$ 在二倍区间 $V$ 中时，$\nu=1$ 用[协方差篇 (8)](C0019-COVARIANCE.md)，$\nu\ge2$ 用 $O(\sqrt V)$ 个位置的平凡界，无须 $\chi^\nu$ 非主。乘积窗以半整数 Perron 分离，实部 $1/L$，高度 $N^5$，只付固定对数幂。形式级数每个单项由此均满足 (5)。按单位群 Parseval 后得所称偏差平方和界。故 (4) 至多 $D^2 L^{O(1)}=o(T/L)$。同一证明可在 $C$ 取大时做到任意预定对数精度。

## 4　数值包围

运行程序 `check_rough_parity_projection.py`。程序的判定只用整数和有理数，显示的十进制端点另向外取整。以 $m=1024$，份额网格宽 $1/(10m)$，$b_j$ 的自变量网格宽 $1/(2m)$。

* 对 $1\le x\le4$，以 $z=(x-1)/(x+1)$ 展开 $\log x=2\sum_{k\ge0}z^{2k+1}/(2k+1)$。算至 79 次，余量不超过 $2z^{81}/(81(1-z^2))$。以 $10^{15}$ 为单位分别向上下取整。
* 由 $b_2(s)=\log(s-1)$（$s\ge2$）及 $b_j(s)=\int_{j-1}^{s-1}b_{j-1}(u)du/u$ 的正递推，用每个格两端的单调性界住分子和分母。对带正负系数的和按实际符号取上下端。
* 单标记测度在格内用 $c$ 的单调性，双标记按两坐标的单调性。跨出三角形的格以下界零和整格上界包住。系数区间跨零时平方下界取零。最后由 $\alpha$ 扣掉两种标记质量，给出 $c_0$ 的区间并计算 (1)。

程序还对 $(-699,301,-699,301)$ 验证 $b<0$ 及 $2b^2/(H_w-G_w)>.9464^2$。它核实极限常数，未对渐近误差给出有效起点。

## 5　接回固定偶数的反射

令 $RF(n)=F(N-n)$，$F^\perp=(1-\Pi)F$，$P^\perp=(1-\Pi)P$。下式对 $\Pi_{\mathcal V}$ 无条件成立，对 $\Pi_{\mathcal A}$ 在 H 下成立。给定任意 $A>0$，$C$ 取充分大，则

$$
\boxed{\displaystyle
 \langle P^\perp,RF^\perp\rangle=
    \sum_{n\in I}P(N-n)F(n)
     -\frac{|P|\,\sum_n F(n)}{T}\mathfrak S(N)+O_{w,A}(NL^{-A}).}      \tag{6}
$$

其中 $|P|$ 为素数个数，$\sum F$ 是带号总量。**两个模型的空间性质不同。** $\mathcal A$ 在反射下不变，$\mathcal V$ 通常不具有这个性质，以下证明对 $\mathcal V$ 的交叉项另行估计。

令 $p_0=\sum_{d\le D}|P|\mu(d)c_d/(T\varphi(d))$，$f_0=\sum_{d\le D} m_d(F)c_d/(T\varphi(d))$。因 $d$ 小于所有候选素数，$m_d(P)=|P|\mu(d)$。由 §2 的 Gram 界，$p_0,f_0$ 与各自投影之差的二范数至多 $O(\eta)$ 乘原列二范数。于是 (6) 左侧可先换成 $\langle P-p_0,R(F-f_0)\rangle$，选择大 $C$ 可支付误差。

记 $M=|P|\mathfrak S(N)(\sum F)/T$。由[同分母篇 §4](C0019-DENOMINATORS.md)的证明，直接用未加对数权的各层进展估计，得

$$
\langle p_0,RF\rangle=M+O_{w,A}(NL^{-A}).
$$

求和至 $D$ 的奇异级数尾部用该篇 §6 的带权绝对收敛估计。另一方面，由素数的 Bombieri–Vinogradov 和同一约数展开，

$$
\langle P,R f_0\rangle=
     \frac{|P|}T\sum_{d\le D}\frac{m_d(F)\mu(d)c_d(N)}{\varphi(d)^2}
                          +O_{w,A}(NL^{-A}).                        \tag{7}
$$

这里对**全部**分母（不要求平方自由）都有
$\sum_{h\mid d,(h,N)=1}h\mu(d/h)/\varphi(h)=\mu(d)c_d(N)/\varphi(d)$，因为当 $p^2\mid d$ 而 $p\nmid N$ 时局部两项相消，$p\mid N$ 时局部直接为零。由 §2.1，$m_d(F)/T$ 一致有界，足以累加绝对误差。最后对 $\langle p_0,R f_0\rangle$ 用全部既约频率的 Gram 界，在 $R$ 下每个频率取负并乘一个单位相位。等频项**正好是 (7) 右端的有限主和**，其余成本 $O_w(\eta T/L)$。这两项相减即得 (6)。H 下的 $\mathcal A$ 版本还可直接用 §3 及正交投影的嵌套性。

**单侧应用。** 取 $w=(-699,301,-699,301)$，则 $\sum P(N-n)F(n)=500(J-.398S)$。记

$$
\rho_N=\frac{\langle P^\perp,RF^\perp\rangle}
                        {\|P^\perp\|_2\,\|F^\perp\|_2}.
$$

由 (1)、(6)、$|P|\sim T/L$ 得到，若 $1/11$ 预筛的 $7/3$ 检验失守，即必有 $J>.398 S$，则

$$
\boxed{\displaystyle
    \rho_N\ge
     \left(\frac{-b}{\sqrt{(H_w-G_w)/2}}-o(1)\right)
                      \frac{\mathfrak S(N)}L
                  >.9464\,\frac{\mathfrak S(N)}L .}                  \tag{8}
$$

因此只需对某个固定而足够大的 $C$ 证明反向的非严格上界，就能通过该检验。若只针对 $\mathcal V$，这里完全不需要 H。注意 $\mathfrak S(N)/L\to0$，所以 $\rho_N=o(1)$ 本身不够。两个投影的能量差异也不能给出该带号相关的小上界。

**范围。** 这给出了最佳线性平方近似的极限和净偏差所在的位置。若允许先按粗数条件选择行、取非线性组合、分别对许多子区间使用不同模型，或使用超过本文上限的模数，则不能直接使用这里的最优性。

## 6　更强的逐行结论，允许事后按真素数选行

本节只用 $\Pi=\Pi_{\mathcal V}$，不需要 H。令 $\Lambda_*(n)=\sum_j(-1)^j X_j(n)$，避免与冯·曼戈尔特函数混用。对充分大的 $N$，**每个** $n\in I$ 且 $P^-(n)>N^{1/5}$ 都有

$$
-.10<(\Pi\Lambda_*)(n)<.13,\qquad
       \lambda(n)(\Lambda_*-\Pi\Lambda_*)(n)>.87.                  \tag{9}
$$

若 $\Omega(n)=2$，上界还能换成 $.017$。这是真正的最小二乘解，不必略去例外行。于是对任意非负权 $\omega$，支持在这些粗数上，若 $\sum\omega\lambda>.398\sum\omega$，必有

$$
\sum\omega(\Lambda_*-\Pi\Lambda_*)>.268\sum\omega .
$$

特别允许取 $\omega(n)=P(N-n)\mathbf1_{P^-(n)>N^{1/5}}$。这一结论控制了扣掉预测值后的变化量，没有保证残差会抵消。

### 6.1　直接控制正规方程的系数

令 $\Pi F=\sum_{d\le D}x_d c_d/\varphi(d)$，$b_d=m_d(F)/T$。正规方程为

$$
x_d-b_d=\sum_{e\le D}E_{de}x_e,\qquad
 E_{de}=\mathbf1_{d=e}-\frac{\sum_{n\in I}c_d(n)c_e(n)}{T\varphi(e)}.
$$

在约数展开中把 $h\mid n,k\mid n$ 的数目换成 $T/[h,k]$，每对付至多一个单位。完整周期的正交性给出上式的对角主项。因此

$$
|E_{de}|\le \frac{\sigma_1(d)\sigma_1(e)}{T\varphi(e)},\qquad
 \epsilon=\max_d\sum_e|E_{de}|\ll D^2 L^3/T=o(1).
$$

这里 $\sigma_1$ 是约数和，用了 $\sigma_1(d)\le d(1+\log d)$ 和 $e/\varphi(e)\ll\log(2e)$。从最大坐标先得 $\max|x_d|\le\max|b_d|/(1-\epsilon)$，再得 $\max|x_d-b_d|\ll_w\epsilon/L$，因为 §2.1 给出 $\max|b_d|\ll_w1/L$。对每一个粗数 $n$，

$$
\sum_{d\le D}\frac{|c_d(n)|}{\varphi(d)}\le
 \sum_{\substack{h\mid n\\ h\le D}}\frac h{\varphi(h)}
                  \sum_{k\le D/h}\frac1{\varphi(k)}\ll L .
$$

粗数至多有十六个约数，且 $h/\varphi(h)$ 一致有界。内和由 $k/\varphi(k)=\sum_{r\mid k}\mu^2(r)/\varphi(r)$ 展开。因此显式近似 $f_0$ 在**每个**粗数上与最优解相差 $O_w(\epsilon)$。同样可逐行代入 (3) 中一致的 $o(1)$。

### 6.2　逐行公式

先允许任意固定的四层权 $w$。记 $\mathcal P(n)$ 为 $n$ 的不同素因子集合，$x_p=(\log p)/L$。以下函数的积分在区域为空时取零。单因子函数在 $x>\alpha$、双因子函数在 $x+y>\alpha$、平方项在 $2x>\alpha$ 时直接定义为零。其余范围中令

$$
\begin{aligned}
 B={}&\alpha b-\int_t^\alpha(\alpha-z)u(z)\frac{dz}z
       +\frac12\iint_{\substack{y,z\ge t\\y+z\le\alpha}}
                (\alpha-y-z)v(y+z)\frac{dy\,dz}{yz},\\
 A(x)={}&(\alpha-x)(u(x)-b)+\int_t^{\alpha-x}
                    (\alpha-x-y)(u(y)-v(x+y))\frac{dy}y,\\
 D_2(x,y)={}&(\alpha-x-y)(u(x)+u(y)-b-v(x+y)),\\
 D_{=}(x)={}&(\alpha-2x)(u(x)-v(2x)).
\end{aligned}
$$

则一致地

$$
\boxed{\displaystyle
 (\Pi F)(n)=B+\sum_{p\in\mathcal P(n)} A(x_p)
     -\sum_{\{p,q\}\subset\mathcal P(n)} D_2(x_p,x_q)
     -\sum_{p^2\mid n} D_{=}(x_p)+o(1).}                             \tag{10}
$$

**证明。** 对平方自由 $d$ 用 $c_d(n)\mu(d)=\prod_{p\mid(d,n)}(1-p)$，按从乘积中取出的素数个数分组。未取素数时对 (3) 的括号求加权平均，按 §2.2 的单标记和双标记给出 $B$。取出 $p$ 时强制 $p\mid d$，符号为负，$p/(p-1)=1+o(1)$。余模至多再有一枚大素数，未标记和单标记分别给出 $A$ 的两项。取出两枚时余模已无大素因子，得到 $-D_2$。这些极限一致，因为调和和的余项一致有界，所积函数在闭三角形上一致连续，移动边缘的一条宽 $\delta$ 的带只给 $O(\delta)$ 质量。具体可先在固定细网格上用 Mertens，再令网格宽趋零。$D$ 中的对数截断使 $\alpha$ 移动 $O_C(\log L/L)$，亦不影响结论。

还必须处理 $d=p^2s$，其中 $p>N^t$，$s$ 平方自由且没有大素因子。由 §2.1 的同一乘积计数，

$$
Lm_d(F)/T=\mu(s)(v(2x_p)-u(x_p))+o(1).
$$

若 $p^2\mid n$，则 $c_{p^2}(n)=\varphi(p^2)$，余下对 $s$ 求和给出 $-D_{=}$。若 $p\Vert n$，相应比值为 $-1/(p-1)$，贡献一致可略。其余情形为零。一个素数出现三次或四次也只给一个平方项，因为 $p^3>D$。这解释了为何不能照搬均方论证来删掉非平方自由分母。

**交叉核对。** 当 $w=(1,0,0,0)$ 时，(10) 为
$\alpha-\sum_{p\mid n}(\alpha-x_p)_++\sum_{p<q,\ pq\mid n}(\alpha-x_p-x_q)_++o(1)$。
这也可从 $m_d(P)=|P|\mu(d)$ 直接展开。对平方自由三因子行，互补项给出 $o(1)$，对二因子行给出较小份额加 $o(1)$，相等的两个因子也适用。

### 6.3　全体份额的区间证书与互补计数

取 $w=(-1,1,-1,1)$。逐行程序 以 `--mesh 1024` 沿用 §4 的整数包围。双重积分改为在有序格上遍历，每格的 $\alpha-x-y$ 截于零。检验了 $b<0,u>0,v<0$，从而每个加项和每项扣减量都非负。还验证

$$
\begin{aligned}
 -.036 &<B<-.035, & 0\le A(x)&<.052,\\
 0\le D_2(x,y)&<.065, &0\le D_{=}(x)&<.065,\\
 .033<A(x)&<.041+.08(x-.25) &&(.2\le x\le.4).
 \end{aligned}                                                       \tag{11}
$$

最后一式取仿射函数在每格的左端为下界。所有严格不等式均留有与 $N$ 无关的正余量。

现按重数列出 $j$ 个份额，和为 $1+O(1/L)$ 且小于 1。不同素数对与平方扣减各可指定一对不同的下标位置，互不占用同一对。若 $j=1$ 则只有常数。若 $j=2$，没有扣减，至多一个 $A$ 不是 $o(1)$，得上界 $.017$。若 $j=3$，至多一对和小于 $.5$，因为两对必共享一个大于 $.2$ 的份额。若有扣减，则至少一项 $A>.033$，故下界大于 $-.036+.033-.065$。上界为 $-.035+3(.052)$ 加 $o(1)$。

若 $j=4$，所有份额都在 $[.2,.4]$。对上界可将单因子正项按重数多计，仿射界给出 $-.035+4(.041)+o(1)<.13$。对下界，把六个下标对分成三组互补对，每组至多一个扣减量不是 $O(1/L)$。设有 $r$ 枚不同素数。

* $r=4$ 时至多扣三项，下界为 $-.036+4(.033)-3(.065)=-.099$ 加 $o(1)$。
* $r=3$ 时写成 $p,p,q,s$，$pp$ 与 $qs$ 互补，$pq$ 与 $ps$ 也可用不同的 $p$ 实现互补，故至多扣两项。
* $r=2$ 时若两素数各出现两次，两个平方互补，另有一项不同素数对。若重数为 $3,1$，只有一项平方和一项不同素数对。两种情形至多扣两项。由 (11) 的严格余量，下界严格超过 $-.036+2(.033)-2(.065)=-.10$。
* $r=1$ 时至多扣一项，结论相同。

这证明了 (9)。Lean 文件已验证有限最小二乘恒等式、正规方程逐坐标误差界、反射展开、给定行界后的符号保持和任意选行推论。式 (1)–(11) 的全部解析输入、分组和区间证书没有整体形式化。

**适用边界。** 全体整数上优化后再限制行次序很重要。若最初就在粗数行上训练，(9) 并不适用。小的实值预测可以通过符号阈值放大，故也没有证明所有分类器失效。
