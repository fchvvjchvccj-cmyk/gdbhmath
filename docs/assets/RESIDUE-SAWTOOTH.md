# 中心三角和在各余数类上的周期偏差

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-r)　·　[03　中心三角和的短区间振荡](../INDEX.md#t03)

2026-12-15 · [数学资产库](../MATH-ASSETS.md) · [实半径与短区间平均](TRIANGLE-ABEL.md) · [正负大值](TRIANGLE-OSCILLATION.md) · [真实素数分拆](PRIMORIAL-PAIRS.md)

**结果。** 把同一段连续整数内的中心三角和按模 $q$ 分组。每组相对于全体平均的偏差，可以用若干个周期为 $d\mid q$ 的锯齿函数的非负加权和表示，外加一个由原序列分布误差控制的余项。主项最大值恰在余数 0，最小值恰在余数 $-1$。对真实 $\Lambda-1$，可无条件让这两个极值的绝对值达到 $(e^\gamma/4+o(1))\log\log X$，其中 $\gamma$ 为欧拉常数。

第 1 至 3 节只用有限和。第 4 节调用带可能例外零点的算术级数素数定理。这里给出纸面推导，未作 Lean 核验，未判断文献优先权。

## 1. 先把两列数的分布误差传递到三角域

设 $X\ge2$、$1\le H\le X$、$q\ge2$ 均为整数。记

$$
I=(X-H,X]\cap\mathbb Z,\qquad W=\frac{X^2-(X-H)^2}{2}.
$$

余数下标都在 $\mathbb Z/q\mathbb Z$ 中取值。对正整数上的实序列 $v$ 和一组实数 $\alpha_s$，定义

$$
V_s(y)=\sum_{\substack{1\le a\le y\\a\equiv s\pmod q}}v(a),\qquad
D=\sup_{0\le y\le X}\sum_{s\bmod q}|V_s(y)-\alpha_s y|.
$$

这里 $y$ 可以取实数。假设 $\sum_{a\le X}|v(a)|\le C X$，$\sum_s|\alpha_s|\le C$。令 $G_v(n)=\sum_{a,b\ge1,\ a+b=n}v(a)v(b)$。则

$$
\boxed{\sum_{r\bmod q}\left|
\sum_{\substack{n\in I\\n\equiv r\pmod q}}G_v(n)
-W\sum_{s\bmod q}\alpha_s\alpha_{r-s}
\right|\le 4C XD .}
\tag{1}
$$

**证明。** 先计算截止于 $Y\le X$ 的三角域。固定第一个加数 $a$，第二个加数给出 $V_{r-a}(Y-a)$。用 $\alpha_{r-a}(Y-a)$ 替换时，对全部 $r$ 的绝对误差之和至多为 $D\sum_{a\le Y}|v(a)|\le CXD$。剩余项等于

$$
\sum_s \alpha_{r-s}\sum_{\substack{a\le Y\\a\equiv s\pmod q}}v(a)(Y-a)
=\sum_s\alpha_{r-s}\int_0^Y V_s(t)\,dt .
$$

再次替换后得到 $Y^2\sum_s\alpha_s\alpha_{r-s}/2$，全部 $r$ 的误差和至多 $C XD$。两次截止相减即得 (1)。这里把误差先对余数求和，后面由差分还原原函数时无需再损失一个 $q$。

## 2. 中心化和一次离散求和

设 $w$ 为非负权，$\sum_{n\le X}w(n)\le C X$，$z(n)=w(n)-1$。用

$$
u_s=\frac{\mathbf1_{(s,q)=1}}{\varphi(q)},\qquad
D_w=\sup_{0\le y\le X}\sum_s
\left|\sum_{\substack{1\le a\le y\\a\equiv s\pmod q}}w(a)-u_s y\right|.
$$

取 $v=z$、$\alpha_s=u_s-1/q$ 时，$D\le D_w+q$，因为每类中普通整数的计数误差不超过 1。定义

$$
\begin{aligned}
g_q(r)&=q\sum_s u_s u_{r-s},\\
T(n)&=\sum_{a,b\ge1,\ a+b\le n}z(a)z(b),\\
A_r&=\frac qW\sum_{\substack{n\in I\\n\equiv r\pmod q}}T(n),
& B&=\frac1W\sum_{n\in I}T(n)=\frac1q\sum_r A_r .
\end{aligned}
$$

这里归一化用 $W$，等于平面条带的面积。它与 $\sum_{n\in I} n$ 相差 $H/2$。设 $b_q$ 是下面两个条件唯一确定的周期函数

$$
b_q(r)-b_q(r-1)=g_q(r)-1,\qquad
\sum_{r\bmod q}b_q(r)=0 .
\tag{2}
$$

因 $\sum_r g_q(r)=q$，差分沿一圈的总和为零，所以这样的函数存在。则同时对所有 $r$ 有

$$
\boxed{A_r=B+b_q(r)+O_C\left(\frac{q(D_w+q)}H\right).}
\tag{3}
$$

**证明。** 由 $T(n)-T(n-1)=G_z(n)$，对 $n\in I$ 中的余数 $r$ 求和。第二项平移一格会多取左端 $T(X-H)$、少取右端 $T(X)$，各自只影响一个余数。由 $\sum_s\alpha_s=0$ 和前缀误差，$\max_{t\le X}|\sum_{n\le t}z(n)|\le D_w+q$，所以这两项的绝对值至多为 $(C+1)X(D_w+q)$。又有 $q\sum_s\alpha_s\alpha_{r-s}=g_q(r)-1$。因此由 (1) 及 $W\ge XH/2$，

$$
\sum_r |A_r-A_{r-1}-(g_q(r)-1)|\ll_C q(D_w+q)/H.
$$

函数 $A_r-B-b_q(r)$ 的均值为零，最大绝对值至多为沿一圈的总变差。代入 (2) 即得 (3)。

## 3. 解出偏差的形状和最大值

以下取 $q$ 为平方自由数。中国剩余定理把 $g_q$ 分解为各素数处的局部因子。模 $p$ 下，两个非零数之和为 $r$ 的有序表示数是 $p-1$ 或 $p-2$，取决于 $p\mid r$ 是否成立。于是

$$
g_q(r)=\prod_{p\mid q}
\left(1-\frac1{(p-1)^2}+\frac{p\mathbf1_{p\mid r}}{(p-1)^2}\right)
=\sum_{d\mid q}\lambda_d\, d\mathbf1_{d\mid r},
$$

$$
\lambda_d=\prod_{p\mid d}\frac1{(p-1)^2}
\prod_{\substack{p\mid q\\p\nmid d}}\left(1-\frac1{(p-1)^2}\right).
$$

所有 $\lambda_d\ge0$ 且总和为 1。若 $2\mid q$，则奇数 $d$ 的系数为零。记 $[r]_d$ 为 $0,\ldots,d-1$ 中与 $r$ 同余的数。函数 $(d-1)/2-[r]_d$ 均值为零，向前走一格的差为 $d\mathbf1_{d\mid r}-1$，故

$$
\boxed{b_q(r)=\sum_{d\mid q}\lambda_d\left(\frac{d-1}2-[r]_d\right),\qquad
b_q(0)=-b_q(-1)=\frac12\left(\frac q{\varphi(q)}-1\right).}
\tag{4}
$$

最后一步用 $\sum_d d\lambda_d=g_q(0)=q/\varphi(q)$。各项都在 0 处最大、在 $-1$ 处最小。由于 $\lambda_q>0$，这两个极值在模 $q$ 下各自唯一。此外 $b_q(-1-r)=-b_q(r)$。由 (2) 和 $g_q\ge0$，对每个整数 $j\ge0$ 有

$$
b_q(j)\ge b_q(0)-j,\qquad
b_q(-1-j)\le -b_q(0)+j .
\tag{5}
$$

例如 $q=6$ 时，按 $r=0,\ldots,5$ 排列，$g_q$ 依次为 $3,0,3/2,0,3/2,0$，$b_q$ 为 $1,0,1/2,-1/2,0,-1$。差分从 $r=-1$ 走到 $r=0$ 的跃升是 2。

## 4. 对真实素数幂选择一个可用的模数

**结论。** 取 $w=\Lambda$。存在绝对常数 $\kappa>0$，使每个充分大的 $X$ 都有一个偶的平方自由数 $q=q(X)$，同时满足

$$
\begin{aligned}
&\log q\asymp\sqrt{\log X},\qquad
q\le \exp(\kappa\sqrt{\log X}),\\
&\frac q{\varphi(q)}=(e^\gamma/2+o(1))\log\log X,\\
&\frac{q^2(D_w+q)}H=o(1)
\qquad\left(\tfrac12 X e^{-\kappa\sqrt{\log X}}\le H\le X\right).
\end{aligned}
\tag{6}
$$

同一个 $q$ 可用于整段窗长范围。最后一行比 (3) 所需的精度多保留一个 $q$，供[拆到单个加数余数类](PRIMORIAL-PAIRS.md)使用。缩小 $\kappa$ 后按下文重新选 $q$ 即可。

**算术输入。** 由 [Strömbergsson 讲义第 222 页定理 15.1，式 (509)](https://www2.math.uu.se/~ast10761/analtalt08/www_notes.pdf#page=222)，对固定的当前模数 $Q$，在所有互素类 $a$ 上有统一公式

$$
\psi(y;Q,a)=\frac{y}{\varphi(Q)}
-\frac{\overline{\chi_1}(a)y^{\beta_1}}{\varphi(Q)\beta_1}
+O\left(y e^{-c\sqrt{\log y}}\right)\qquad(y\ge2).
\tag{7}
$$

第二项仅在该模数有例外实特征时出现，至多有一个。这里例外零点按讲义定义 14.2 满足 $\beta_1>1-c'/\log Q$。对 $2\le y\le X$，将误差统一写成 $O(X e^{-c_*\sqrt{\log X}})$，其中 $c_*>0$ 是绝对常数。对 $y\le\sqrt X$ 直接用 $O(\sqrt X)$，对更大的 $y$ 缩小指数常数即可。

**删除至多一个素因子。** 置 $L=\sqrt{\log X}$，固定 $0<\kappa<c_*/8$，取 $y_0=\kappa L/2$ 和 $Q=\prod_{p\le y_0}p$。由素数定理 $\log Q\sim y_0$。若无例外项，取 $q=Q$。若有，将模 $Q$ 的特征按中国剩余定理写成各个模 $p$ 的局部特征之积。令 $\ell$ 是局部特征非主的最大素数，取 $q=Q/\ell$。模 2 的单位群平凡，所以不会删去 2。

对每一个模 $q$ 的互素类，把 (7) 按模 $Q$ 的全部互素提升相加。被删去那一维的非主特征对所有单位求和为零，故例外项完全消失。未计入模 $Q$ 互素类的 $\Lambda$ 权只能来自 $p\mid Q$ 的幂，总量至多 $\omega(Q)\log X$。这也控制了模 $q$ 非互素类的贡献。合计得到

$$
D_w\ll Q X e^{-c_*L}+\omega(Q)\log X+1.
\tag{8}
$$

这里 $\omega(Q)$ 是不同素因子个数，末尾的 1 涵盖 $y<2$。结合 $Q\le e^{\kappa L}$ 和窗长下限，(6) 的最后一行成立。

**为什么不损失主常数。** 如例外项沿无穷多个 $X$ 出现，则这些 $X$ 上 $\ell\to\infty$。否则存在一条子列，使所有非主分量都来自固定的有限素数集。相应的原始特征只有有限多个。诱导特征额外的 Euler 因子在实轴 $s>0$ 上不为零，而这些有限个非主原始 $L$ 函数在 $1$ 处都不为零，故不能有 $\beta_1\to1$。这里使用[同一讲义第 1 章式 (28) 的非消失结论](https://www2.math.uu.se/~ast10761/analtalt08/www_notes.pdf)和[第 221 页的诱导公式](https://www2.math.uu.se/~ast10761/analtalt08/www_notes.pdf#page=221)。因此删去该素因子使 $Q/\varphi(Q)$ 乘上 $1-1/\ell=1-o(1)$，且 $\log q=\log Q+O(\log y_0)$。由 [Mertens 乘积公式，Granville 第 2.13 节](https://dms.umontreal.ca/~andrew/Courses/Chapter2.pdf#page=16)，

$$
\frac q{\varphi(q)}=(1+o(1))e^\gamma\log y_0
=(e^\gamma/2+o(1))\log\log X .
$$

这证明了 (6)。选模数是存在性论证，没有声称给出一份已计算的例外特征清单。

**读法。** (3)、(4)、(6) 共同决定了两类相对于平均值的偏移。只靠它们还不知道平均值 $B$ 的符号，也不知道某个指定 $n$ 的分拆数。前一个问题见[短区间振荡](TRIANGLE-OSCILLATION.md)，后一个问题能得到的批量下界见[分拆篇](PRIMORIAL-PAIRS.md)。
