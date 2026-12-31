# 逐素因子选择系数，降低线性项

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-d)　·　[E11　数位筛与平方比较](../five-research/E.md#e11)

[数位筛主文](DIGITAL-SIEVE.md) · [等额扣分](DIGITAL-CAP.md) · [有限维幂和构造](DIGITAL-POWERS.md) · 通用界的有理复算

**后续加强。** 本文先用一次配方锁定平方根量级。[计数矩阵](DIGITAL-SPECTRUM.md)进一步确定了最佳门槛的变分表达式和收敛速度。[交互项证书](DIGITAL-CONSTANT.md)把下文的通用上界改进为 $\lfloor k\log(2k)+2.8584\sqrt k\rfloor$，并可保留有限维修正。另有[幂和权的显式参数](DIGITAL-POWERS.md)，例如 $k=100$ 时总限额为 555。

**要用哪条结论。** 原来 $H_d$ 的系数只看 $\log d$。现在总高度接近的两个除数，可以按各自的素因子分布赋予不同的系数。保持等额扣分、平方权、严格分母条件及正主项准则。记 $R_k^{\rm all}$ 为允许任意实除数系数后，这套准则能给出的最小整数。令 $d_*=(\sqrt{1+4k}-1)/2$。本文证明

$$
\left\lfloor k\log(2k)+d_*+k\log(1+1/d_*)\right\rfloor
\ \le\ R_k^{\rm all}\ \le\,
\left\lfloor k\log(2k)+\tfrac12+2\sqrt{3k}\right\rfloor . \tag{1}
$$

上界构造同时满足数位频率转移，故[主文式 (1)](DIGITAL-SIEVE.md)可取右端的总素因子限额。下界连不满足数位转移要求的任意除数系数也覆盖。特别地，

$$
R_k^{\rm all}=k\log(2k)+\Theta(\sqrt{k}).
$$

由[只看总高度时的展开](DIGITAL-AIRY.md)和[两种扣分的比较](DIGITAL-CAP.md)，逐因子规则相对只看总高度的等额筛，节省
$(1+\gamma-2\log2)k+O(\sqrt k)$ 个素因子。这里 $1+\gamma-2\log 2$ 约为 $0.19092$。比较的是文中定义的方法。真实元组能否含更少素因子是另一个问题。

| $k$ | (1) 的必要限额 | (1) 的充分限额 | 另一条可用构造 |
| --- | --- | --- | --- |
| 1 | 2 | 4 | [等额筛](DIGITAL-CAP.md)可到 2 |
| 2 | 5 | 8 | 等额筛可到 5 |
| 3 | 8 | 11 | 等额筛可到 8 |
| 10 | 35 | 41 | [幂和筛](DIGITAL-POWERS.md)可到 36 |
| 100 | 549 | 564 | 见幂和筛的参数表 |
| 1,000 | 7,663 | 7,710 | 此表未优化有限维系数 |
| 10,000 | 99,234 | 99,381 | 同上 |

前 3 维因匹配构造而知道精确整数。其余维数若两侧未合拢，不把可达值标成最优值。

## 1　通用接口

沿用 $0<\tau<s<1/2$、$1+2s<v<2$、$y=N^{1/v}$、$z=y^\tau$、$\lambda=R+1-k$。对 $\max(2,k)<p\le y$ 写 $f_p=k/p,\ g_p=f_p/(1-f_p),\ u_p=\log p/\log y$。令 $\mathcal D$ 为这些素数所有无平方因子乘积，含 1。记 $t_d=\sum_{p\mid d}u_p$。对任意实数 $a_d$，在 $t_d>s$ 时必须为零。定义

$$
A=\sum_{d\in\mathcal D}a_d H_d,\qquad
M=\sum_d g(d)a_d^2>0,\qquad
Q=\sum_p f_p\sum_{p\nmid d}g(d)(a_d-a_{pd})^2.
$$

$Q$ 是未加小素数修正的总扣分。$Q_\tau$ 只保留 $u_p\le\tau$ 的项。由[主文式 (3)](DIGITAL-SIEVE.md)，归一化周期主项是

$$
\lambda-\frac{Q+(\lambda-1)Q_\tau}{M}. \tag{2}
$$

这里的准则要求某组固定参数使 (2) 在 $N\to\infty$ 时有正下极限，系数可随 $N$ 改变。若还要推出数位比较，以下充分条件可以直接沿用主文的证明，常数允许依赖于固定的维数与权函数。

- $M\gg G=\sum_{t_d\le s}g(d)$，且 $|a_d|\le U$。
- 当 $p\nmid d$ 时 $|a_d-a_{pd}|\le L u_p$。或只在跨越 $t_d=s$ 的窄带内失去这个条件，见[幂和构造](DIGITAL-POWERS.md)。

这些条件保证正部为 $O(G^2)$，非零频率合并后的系数为 $O(G K_k^{\omega(q)}/q)$。下界证明对 $M$ 的大小和 $a$ 的平滑性没有要求。

## 2　配方给出与维数无关的运算规则

任取 $\beta>0$，置 $x_p=\beta u_p,\ h_p=1/(1+x_p)$。对单条边 $d,pd$ 写 $a=a_d,\ b=a_{pd},\ f=f_p,\ g=g_p,\ x=x_p$。直接配方得

$$
\begin{aligned}
 f(a-b)^2+xg b^2={}&
 \frac{fx}{1+x}(a^2+g b^2)
 +f(1+x)(b-a/(1+x))^2
 +\frac{fgx^2}{1+x} b^2 .
\end{aligned}\tag{3}
$$

关键是 $g-f=fg$。每条边乘 $g(d)$ 后求和。对每个固定 $p$，$a^2+g b^2$ 恰好把全部除数数一次。于是

$$
\begin{aligned}
Q +\sum_d g(d)a_d^2\beta t_d
={}&M\sum_p \frac{f_p x_p}{1+x_p}\\
&+\sum_p f_p(1+x_p)\sum_{p\nmid d} g(d)(a_{pd}-h_p a_d)^2\\
&+\sum_d g(d)a_d^2\sum_{p\mid d}\frac{f_p x_p^2}{1+x_p}.
\end{aligned}\tag{4}
$$

右边首项除以 $M$ 后趋于 $k\log(1+\beta)$。末项非负，且对支撑内全部 $d$ 一致有
$\sum_{p\mid d} f_p x_p^2\le \beta^2 k s\sup_p(\log p/p)/\log y=o(1)$。
因此只需控制中间的平方余项和 $d$ 离支撑边界的距离。

## 3　被支撑强制消失的系数给出下界

取 $\beta=k/s$，令 $\ell_d=\beta(s-t_d)\in[0,k]$。对任意 $p\nmid d$，只要 $x_p>\ell_d$ 就有 $a_{pd}=0$，(4) 中这条边的余项变为 $g(d)a_d^2 f_p/(1+x_p)$。其余平方项全部丢掉。因而

$$
\frac QM\ \ge\ k\log(1+\beta)-\beta s+
\min_{t_d\le s}\left(\ell_d+
\sum_{\substack{x_p>\ell_d\\p\nmid d}}\frac{f_p}{1+x_p}\right)+o(1).
$$

先把求和条件收紧为 $x_p>\max(\ell_d,1/10)=a$。被排除的 $p\mid d$ 在这个区间至多 $10k$ 个，各项 $o(1)$。由素数对数加权和与分部求和，剩余和一致等于

$$
k\int_a^\beta\frac{dx}{x(1+x)}+o(1)
=k\log(1+1/a)-k\log(1+1/\beta)+o(1).
$$

一致性只在远离零的紧区间上需要。函数 $\ell+k\log(1+1/\ell)$ 在 $\ell=d_*$ 处最小，因为导数为 $1-k/(\ell(\ell+1))$。当 $\ell<1/10$ 时，$k\log11>2\sqrt k$，而取 $\ell=\sqrt k$ 已给出不超过 $2\sqrt k$ 的值，故截断没有削弱该下界。

将 $\beta=k/s$ 代回并使用 (2) 得

$$
R+1>k+\liminf Q/M\ge k\log(k/s)+d_*+k\log(1+1/d_*).
$$

$s<1/2$ 即得 (1) 左端。这里完全没有假设同一高度的除数系数相同。

## 4　构造时让所有素因子各自选择衰减

先固定 $s<1/2$。取参数 $r>0,\ \beta=r/s$。取非负函数 $\phi(w)=w e^{-a w}$（$w\ge0$），$w<0$ 时令它为零，其中 $a>0$ 将在最后选定。依照 (4) 的平方项，令

$$
a_d=\phi(r-\beta t_d)\prod_{p\mid d}\frac1{1+\beta u_p} . \tag{5}
$$

对于同一乘积高度，因子的大小分配仍影响乘积项。这个权有三个直接性质。

1. 它在 $t_d\ge s$ 为零，在支撑内有界。$\phi$ 在全实线上 Lipschitz，$1-h_p\le\beta u_p$，故有第 1 节的差分界。
2. 对 $t_d\le s/2$，乘积至少 $e^{-\beta t_d}\ge e^{-r/2}$，且 $\phi$ 在 $[r/2,r]$ 上有正下界。因此 $M\asymp G$。
3. $Q_\tau/M\ll\sum_{u_p\le\tau}f_p u_p^2\ll_k\tau^2+o(1)$，这里的隐常数也允许依赖固定的 $r,s,a$。故只要 $Q/M$ 有严格余量，便可最后再选 $\tau$。

现在须证明有某个固定 $r$ 足够好。难点在于 $r$ 同时改变所有素数的系数，不能直接将不同概率模型下的比值取平均。下一步引入一个对所有固定 $r$ 都相同的极限分布。

### 4.1　统一概率模型

为求比值，把素数扩充到所有 $p>\max(k,2)$，仍取 $x_p=\beta\log p/\log y$，$h_p=1/(1+x_p)$。按概率

$$
\rho_p=\frac{g_p h_p^2}{1+g_p h_p^2}
$$

独立选入素数，记 $X_y$ 为选中素数的 $x_p$ 之和，$Z_y=\prod_p(1+g_p h_p^2)$。固定 $y$ 时 $\sum g_ph_p^2<\infty$，由与 $\sum_{m\ge2}1/(m\log^2m)$ 比较即得。因此几乎处处只选入有限项。若选入 $p>y$ 则 $X_y\ge\beta>r$，所有相关函数都为零。于是

$$
M/Z_y=\mathbb E\phi(r-X_y)^2.
$$

记 $w_r(x)=\phi(r-x)$。设 $X_{y,-p}$ 不含坐标 $p$。(4) 中平方余项除以 $Z_y$ 正好是

$$
\sum_{p\le y}
\frac{f_p h_p}{1+g_p h_p^2}
\mathbb E \big(w_r(X_{y,-p}+x_p)-w_r(X_{y,-p})\big)^2 . \tag{6}
$$

此处以及后文的素数均略去 $\le\max(k,2)$ 的素数。把分母 $1+g_p h_p^2$ 换为 1，同时把 $X_{y,-p}$ 换为 $X_y$，总代价
$\ll_{k,r,s,a}\sum_p f_p g_p\min(x_p^2,1)=o(1)$，
由逐项收敛和可和控制得出。

**共同极限。** 随 $y\to\infty$，$X_y$ 在分布上收敛到非负随机变量 $X$，对每个固定 $\beta$ 都有相同的 Laplace 变换

$$
\mathbb E e^{-tX}=
\exp\left(k\int_0^\infty\frac{e^{-tx}-1}{x(1+x)^2}\,dx\right),\qquad t\ge0. \tag{7}
$$

给出推导以避免将独立模型和数位样本的分布混为一谈。由 $\sum_{p\le Y}(\log p)/p=\log Y+O(1)$，在 $x_p$ 轴上测度 $\sum_p f_p x_p\delta_{x_p}$ 的累积分布与 $k\,dx$ 的差一致为 $O_{k,\beta}(1/\log y)$。因此对连续且有界变差的可积核可用分部求和。特别地 $\mathbb E X_y\le\sum g_p x_ph_p^2=k+o(1)$，因为 $g_p-f_p=O_k(p^{-2})$。这给出紧性。

对 $\mathbb E e^{-tX_y}$ 的乘积取对数，用 $\rho_p=f_p h_p^2+O_k(p^{-2})$。二次余项和替换误差均由常数乘 $\sum p^{-2}\min(1,x_p)$ 控制，趋于零。对核 $(e^{-tx}-1)/(x(1+x)^2)$ 分部求和就得 (7)。各弱极限因具有相同的变换而相同，亦可将 $e^{-X}$ 视作 $[0,1]$ 值变量，借全部整数矩和多项式一致逼近证明唯一性。

对 (6) 同样可取极限。在 $x\ge\eta>0$ 上，平移差分平方随 $x$ 一致等度连续，可先用有限网。在 $0<x<\eta$ 由 $O(x^2)$ 控制，误差 $O(\eta^2)+o(1)$。记 $m_r=\mathbb E w_r(X)^2>0$。正性也可从 $M\gg G$ 及 $Z_y\ll_{k,\beta}G$ 看出，后者对 $p\le y$ 用素数倒数和，对 $p>y$ 用可积的尾核。将这些极限代入 (4)，便有

$$
\begin{aligned}
m_r \lim_{y\to\infty} Q/M
={}&[k\log(1+r/s)-r]m_r
 +\mathbb E[(r-X)w_r(X)^2]\\
&+k\int_0^{r/s}\mathbb E\big(w_r(X+x)-w_r(X)\big)^2\frac{dx}{x(1+x)} .
\end{aligned}\tag{8}
$$

### 4.2　平移平均与显式上界

先对所有 $r>0$ 用凹函数的最大值
$k\log(1+r/s)-r\le k\log(k/s)-k+s$，再把 (8) 最后一项的上限放大到无穷。对所得三个非负质量或代价分别在 $r>0$ 上积分。$X$ 的分布与 $r$ 无关。固定 $X$ 后用 $w=r-X$ 换元，借 $\phi(w)=0$（$w<0$）和 Tonelli 定理，得到

$$
\int_0^\infty m_r\,dr=\int_0^\infty\phi(w)^2dw=\frac1{4a^3},
\qquad
\frac{\int_0^\infty w\phi(w)^2dw}{\int_0^\infty\phi(w)^2dw}=\frac{3}{2a}.
$$

平移相关系数为
$\langle\phi,\phi(\cdot-x)\rangle/\|\phi\|_2^2=(1+ax)e^{-ax}$。故最后一项积分再除以总质量至多

$$
2k\int_0^\infty\frac{1-(1+ax)e^{-ax}}{x^2}\,dx=2ka ,
$$

最后一步为分部积分。于是至少有一个固定 $r$ 满足

$$
\lim Q/M\le k\log(k/s)-k+s+\frac{3}{2a}+2ka .
$$

取 $a=\sqrt{3/(4k)}$，末两项之和为 $2\sqrt{3k}$。$s$ 从左趋近 $1/2$，选择 (1) 右端整数 $R$，由 $R+1$ 严格大于未取整的右端，可依次固定 $s,r,v,\tau$。由 (2) 及数位转移得上界。这里不需要对随位数改变的 $r$ 作一致估计。

下界中的 $d_*=\sqrt k-1/2+O(k^{-1/2})$，故 (1) 的下端未取整时为 $k\log(2k)+2\sqrt k-1/2+O(k^{-1/2})$。上下界锁定了平方根量级。该项极限常数的数值夹逼见[后续推导](DIGITAL-CONSTANT.md)。

## 5　可计算部分的边界

- 对 (1) 两端分别作有理数外包。平方根用整数开方，对数先约化到二倍以内，再用级数及余项。
- 上界由平均论证证明**存在**合适的 $r$，这个命令没有输出使 (8) 近最优的 $r$，也没有声称给出了起效位数。
- 需要明确每个系数和可测次数时，见[幂和构造](DIGITAL-POWERS.md)。它在有限维中常给出比通用右端更小的限额。该方向的最优限额只能从已闭合的上下界读出。
