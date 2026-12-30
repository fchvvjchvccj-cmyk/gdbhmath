# C0019　完整真素数表中实际要补回多少平方项

整理　**Le Cao**　·　[首页](../../README.md) · [总索引](../README.md) · [D101　五次方根筛与奇偶性](../five-research/D.md)

2026-12-29 · [档案](../conjectures/C0019.md) · [索引](../conjectures/README.md) · 复算 · 有限引理 · [记录](../worklog/2026-12-26-rough-parity.md)

[全部真约数的恢复式](C0019-POWERS.md)将线性估计与实测之间的主要误差放在一枚平方上。这里对**全部**中央真素数位置估计该项，给出三种短窗及主项常数。某类误差在全集上确实达到这个量级，和能用这一批行构造两份所有列相同的子集，是两个问题。本篇只处理前者。

## 1　结论

$N\in[X,2X]$ 偶，$y=N^{1/5}$，$L=\log N$，$\mathcal L=\log X$，$I_N=(N/3,2N/3)$，$\mathfrak S(N)$ 用[原表记号](C0019-BALANCE.md)。令 $j=2,3,4$，$h=j-1$，$\rho=(5-h)/10$。按[上篇 (11)](C0019-POWERS.md)，$T_j$ 计以下补数，

$$
q=p^2 a_1\cdots a_h\in I_N,\qquad
 a_i\le y,\quad N-q\text{ 素},\qquad
 p>y\ (j<4),\quad p\le y\ (j=4).
 \tag{1}
$$

$p,a_i$ 为互异素数，$a_i$ 无序。置

$$
B_j(N)=\mathfrak S(N) N^{1-\rho}/L^{j+1}.
$$

任取固定 $\epsilon>0$ 和 $A>0$，对 $[X,2X]$ 内任意长 $H\ge X^{\theta_j+\epsilon}$ 的整数窗口，除 $O_{\epsilon,A}(H/\mathcal L^A)$ 个偶数外，

$$
T_j=(k_j+o(1))B_j(N).
 \tag{2}
$$

| $j$ | $\rho$ | $\theta_j$ | $k_j$ 的严格下端 | 严格上端 |
| ---: | ---: | ---: | ---: | ---: |
| 2 | $2/5$ | $3/5$ | 5.97865779 | 5.97865780 |
| 3 | $3/10$ | $3/8$ | 39.85771862 | 39.85771863 |
| 4 | $1/5$ | $8/33$ | 1.44549394 | 1.44549395 |

从而对原表的奇偶差 $J$、过筛数 $S$ 及[按真约数读取的 $V_J,V_S$](C0019-POWERS.md)，有

$$
\begin{aligned}
 J-V_J&=(k_4/2+o(1))B_4(N) &&(\theta=8/33),\\
 J-S-V_J+V_S&=(k_3+o(1))B_3(N) &&(\theta=3/8).
 \end{aligned}\tag{3}
$$

使用对应一档的窗口和例外数。两行分别由上篇 (12) 后的两个展开式推出。对同一目标任意两份真素数子集，若所有筛前真约数计数相同，则其奇偶差之差的绝对值至多为第一行右端。若 $S$ 也相同，可用第二行右端。因为上篇 (7)、(9) 的剩余权逐行非负，任何子集的总修正都在零与全集修正之间。

例子 $130691232-74776129=41^2\cdot29\cdot31\cdot37$ 属于 $T_4$，另端为素数，四个底数均不超过 $42$。这一行在 (3) 第一式的修正是 $1/2$，在第二式为零。原始计数并未改权。

## 2　平方步长的列估计

将 [C0007 第二十一轮 §3](C0007-R21-LOCAL.md) 按素底的矩阵换成平方步长。频率零点采用[稀疏目标 (2)](C0019-SPARSE.md)中从 [Matomäki、Radziwiłł、Tao 命题 3.4、4.1](https://arxiv.org/pdf/1707.01315v3#page=35)提取的局部估计。非零点用 Baier、Corrigan、Lynch、Zhao 的[第二版预印本第 2 页式 (1.5) 和定理 5](https://arxiv.org/pdf/2611.38704v2#page=2)。其中 (1.5) 为 Baier、Zhao 的界。保留此版本是因为 (1.6) 的指数影响 $j=3$ 的窗口。本篇无须项目零点条件，以下为纸面证明。

用 $z=\exp(\mathcal L^{1/10})$，$\mathrm e(x)=\exp(2\pi i x)$。令

$$
C_z(n)=\prod_{\ell<z,\ \ell\text{ 素}}\frac{\ell}{\ell-1}\mathbf1_{\ell\nmid n},
 \quad
 f(n)=\mathbf1_{X/4<n\le2X}(\mathbf1_{n\text{ 素}}\log n-C_z(n)).
 \tag{4}
$$

约定 $O_\infty(Z)$ 表示 $O_D(Z\mathcal L^{-D})$ 对任意预定 $D>0$ 成立。设 $P=X^\rho\mathcal L^{O(1)}$，$Y=X/P^2$，$p\sim P$ 表示 $[P,2P)$ 中的素数。取长度如 (2) 的整数窗口 $\mathcal J$。每个 $p$ 有独立选择的系数 $|w_{p,b}|\le1$，$|b|\le C Y$，$C$ 为固定常数。则

$$
\sum_{p\sim P}\ \sup_{w_p}
    \sum_{N\in\mathcal J}\max_{K}
        \left|\sum_{b\in K} w_{p,b} f(N-p^2 b)\right|^2
                      \ll_\infty P H Y^2 .
 \tag{5}
$$

$K$ 是区间，可以随 $N,p$ 和数据改变。系数在各目标共用，不能将上确界移进目标和。

### 2.1　从列权到非负四格和

矩阵 $M_p(N,b)=f(N-p^2 b)$，行取 $\mathcal J$，列含所有 $|b|\le(C+4)Y$，可直接在整数上补零。定义

$$
Q_p=\sum_{N,N'\in\mathcal J}
           \left(\sum_b M_p(N,b)M_p(N',b)\right)^2 .
$$

按[四阶迹 (8)](C0019-TRACE.md)的两次 Cauchy，或直接对列 Gram 矩阵比较，

$$
\left(\sum_N\left|\sum_b w_{p,b} M_p(N,b)\right|^2\right)^2
                      \le \|w_p\|_2^4 Q_p .
 \tag{6}
$$

行、列 Gram 矩阵的平方和相同。复权可分实虚部。将 $K$ 分成 $O(\mathcal L)$ 个二进块，对块作 Cauchy，再放到全部二进块。每层分块的 $\|w_p\|_2^2$ 总和为 $O(Y)$。因此 (5) 左端至多 $O(\mathcal L^2Y\sum_p\sqrt{Q_p})$，只要证明

$$
\sum_{p\sim P} Q_p\ll_\infty H^2 X^2/P^3 .
 \tag{7}
$$

### 2.2　零频不靠模数间距

令 $k=N'-N$，$f_k(n)=f(n)f(n+k)$，$\widehat u(\alpha)=\sum_n u(n)\mathrm e(n\alpha)$。列内积等于

$$
\sum_{n\equiv N\bmod p^2} f_k(n)
      =\frac1{p^2}\sum_{v\bmod p^2}
               \mathrm e(-vN/p^2)\widehat f_k(v/p^2).
 \tag{8}
$$

这里确实需要留足全部整数列。先将 $v=0$ 与其余部分分开，用 $(a+b)^2\le2a^2+2b^2$。

按[稀疏目标 §2](C0019-SPARSE.md)，

$$
\sup_\beta\int_{\|\alpha-\beta\|\le1/H}|\widehat f(\alpha)|^2\,d\alpha
            \ll_\infty X .
 \tag{9}
$$

分 $X/4,X/2,X,2X$ 三段使用该文 (2)。可取一个固定在 $8/33$ 与窗口指数之间且小于 1 的指数，放大频率弧。各段都用此处的 $z$，原证明的模型截断只用 $\log z\asymp\mathcal L^{1/10}$，素数幂总平方质量 $O(\sqrt X\,\mathcal L^3)$ 可直接删去。

给 $|k|<H$ 上的 $\widehat f_k(0)$ 各自选符号吸收绝对值，以这些符号作 Fourier 多项式 $R$。在长度 $1/H$ 的频率小弧上，$\sum_B\sup_B|R|^2\ll H^2$。用每弧平均值加总变差、$\|R\|_2^2\ll H$ 和 $\|R'\|_2\ll H^{3/2}$ 即得。由 (9) 和 Cauchy，

$$
\sum_{|k|<H}|\widehat f_k(0)|
 \le \|\widehat f\|_2\left(\int|\widehat f|^2 |R|^2\right)^{1/2}
                \ll_\infty H X .
$$

单项 $O(X\mathcal L^{O(1)})$，平方和 $\ll_\infty H X^2$。因此 (8) 的零频对 (7) 至多贡献 $O_\infty(H^2 X^2/P^3)$。

### 2.3　平方分母与普通素分母

固定 $k$，每个剩余类中 $N$ 的数目至多 $1+H/p^2$。非零频一整周期平方和等于 $p^{-2}\sum_{v\ne0}|\widehat f_k(v/p^2)|^2$。其中 $p\mid v$ 的部分是普通既约素分母，按[加法大筛命题 6](https://terrytao.wordpress.com/2015/01/10/254a-notes-3-the-large-sieve-and-the-bombieri-vinogradov-theorem/)用 $O(X+P^2)$。剩下的既约平方分母放宽到所有底数不超过 $2P$ 的平方分母，用[第二版的式 (1.5)–(1.6)](https://arxiv.org/pdf/2611.38704v2#page=2)。两项合起来的大筛常数可取

$$
\Delta\ll_\delta X^\delta
    \big(X+P^3+\min\{X\sqrt P,\ P^{3/2}X^{5/8}\}\big)
                    \qquad(\delta>0).
 \tag{10}
$$

因此非零频贡献至多

$$
\ll (1+H/P^2)\,H X\mathcal L^{O(1)}\Delta/P^2.
$$

除以 (7) 中的尺度，除对数幂以外为

$$
P\Delta/(HX)+\Delta/(PX).
 \tag{11}
$$

设 $\gamma=\max(0,3\rho-1,\min(\rho/2,3\rho/2-3/8))$。三档 $(\rho,\gamma)$ 依次是 $(2/5,1/5),(3/10,3/40),(1/5,0)$，均有 $\gamma<\rho$。要求 $H\ge X^{\rho+\gamma+\epsilon}$ 且满足 (9) 即可，先取足够小的 $\delta$。这正是三档窗口，证毕。若只用 (1.5)，第二档 $\gamma=1/10$，需将 $3/8$ 换成 $2/5$。

## 3　从任意列权回到真素数表

写 $u=p/N^\rho,\ x_i=a_i/y$。暂取有序的 $h$ 个小底数，所有底数最后按 $h!$ 去序。可限 $x_i\ge\mathcal L^{-B}$，$B$ 任取足够大。固定其余底数，对 $p$ 直接数整数，上界 $O(\sqrt{N/\prod a_i})$。有一个小底数出界，合计至多 $O(X^{1-\rho}\mathcal L^{-B/2})$。余下 $p\asymp X^\rho$ 允许乘除固定对数幂。重复底数在留下的范围内，直接数元组少一个固定正幂尺度，故忽略。

用公比 $1+\mathcal L^{-D}$ 的固定正轴网格分别切 $p,a_i$，$D$ 在 $B$ 后取得足够大。只保留整盒符合 (1) 的项。每个 $N$ 独立挑盒没有代价，因为全体盒数至多固定对数幂。各处边界的总损失可做成 $O(X^{1-\rho}/\mathcal L^C)$，$C$ 预给。确实遇到单轴界限的盒在该轴只有相对 $O(\mathcal L^{-D})$ 厚度，遇到总乘积边界则固定 $a_i$ 扫 $p$，也只有这个相对厚度。按整数计，其他尺度至多多出 $\mathcal L^{O_h(B)}$，取整误差有幂节省。

在每个完整盒中取 $b=\prod a_i$，$w_{p,b}$ 为允许的有序表示数除以 $h!$，并限制 $p$ 属于本盒。这是 (5) 中的权，$CY$ 可取足够大的绝对倍数以覆盖中央限制。由 Cauchy 和 Markov，除所述比例的例外目标外，所有选中的盒合计

$$
\sum_{p,a_i} f(N-p^2 a_1\cdots a_h)
                     \ll_\infty X^{1-\rho}.
 \tag{12}
$$

准确量词为先指定 (12) 的任意精度和例外精度，再选网格精度和 (5) 的节省。两倍段数和候选网格数可同时吸收。

**筛模型单独求和。** 在完整盒中固定 $p,a_2,\ldots,a_h$，令 $a_1$ 在相应素数区间变化，系数 $p^2a_2\cdots a_h$ 与所有 $<z$ 的素数互素。将 (4) 的排除式截到 $\lfloor(\log\mathcal L)^2\rfloor$ 层。截尾可按下一层的二项式计价，放宽 $a_1$ 为整数，每个平方自由模数至多一个剩余类，且模数均为 $X^{o(1)}$。故因子 $\big(\sum_{\ell<z}1/\ell\big)^k/k!$ 支付任意对数幂，取整项也可吸收。此处按自由轴算尾，不把这批稀疏位置放宽到所有 $q\le N$。

对留下的模数用 [Bombieri–Vinogradov 定理的素数形式，定理 17 和练习 24](https://terrytao.wordpress.com/2015/01/10/254a-notes-3-the-large-sieve-and-the-bombieri-vinogradov-theorem/)。与 $N$ 不互素的模数无解，余者各一个单位类。补齐主项的尾同样有阶乘节省。由此每个完整盒上的 $C_z$ 均值为

$$
\prod_{\ell<z}\frac{\ell}{\ell-1}
     \left(1-\frac{\mathbf1_{\ell\nmid N}}{\ell-1}\right)
       +O_\infty(1)=\mathfrak S(N)+O_\infty(1),
 \tag{13}
$$

乘积限素数，大素数尾用 $\sum_{\ell\mid N,\ell\ge z}1/\ell\ll L/z$。可先允许重复再扣除，点值只多对数幂。由 (12)、(13) 和 $\log(N-q)=L+O(1)$，还须求有序底数的总数。

## 4　体积和系数

令 $x=(x_1,\ldots,x_h)$，定义

$$
\mathcal D_h=\{0<x_i\le1,\ u>0,\ 1/3<u^2\prod x_i<2/3\},
$$

$h=3$ 时再限 $u\le1$。其他两档 $p>y$ 在留下的盒内自动成立。用素数定理在各轴求和，$\log p=\rho L+O_B(\log L)$，$\log a_i=L/5+O_B(\log L)$，总雅可比因子 $N^\rho y^h=N^{1-\rho}$。小 $x_i$ 段可按上节的逆平方根积分补回。因此 (2) 的系数为

$$
k_j=\frac{5^h}{\rho\,h!}\operatorname{vol}(\mathcal D_h),\qquad
 \operatorname{vol}(\mathcal D_h)=
 \begin{cases}
   2^h(\sqrt{2/3}-\sqrt{1/3}), & h=1,2,\\
   F(2/3)-F(1/3),&h=3,
 \end{cases}
 \tag{14}
$$

其中 $F(t)=8\sqrt t-t(7+3r+r^2/2)$，$r=-\log t$。前两档先积 $u$。末档对 $a=x_1x_2x_3$ 积分，三个均匀变量之积的密度为 $\tfrac12(\log a)^2$，可按 $-\log x_i$ 的三次卷积直接求出。以 $u\le1$ 截短后，$u^2a\le t$ 的体积是
$\int_0^1\min(1,\sqrt{t/a})(\log a)^2\,da/2=F(t)$。

程序用整数平方根和有余项的对数级数夹住 (14)，按剩余类核对 (6)、(8) 与非零频的两种分母费用，分解小表和按底数生成的四类结果逐行相同。Lean核对行列矩、系数代数与三档窗口指数。未形式化平方模数大筛、局部输入、素数分布及渐近证明。(3) 给出完整真表上这两项修正的典型大小，仍没有给 $3125 J-1249 S$ 逐目标的符号。
