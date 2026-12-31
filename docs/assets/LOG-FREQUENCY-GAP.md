# 前缀、虚轴均方与三角和稳定性之间，两条逆推都不成立

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-l)　·　[18　同零点改权与反推](../INDEX.md#t18)

2026-12-16 · [数学资产库](../MATH-ASSETS.md) · [梅林判据](MELLIN-STABILITY.md) · [消矩引理](MOMENT-CORRECTIONS.md) · [比值受限的反推](BOUNDED-QUOTIENT.md)

**用途。** [梅林篇](MELLIN-STABILITY.md)给出了从虚轴到前缀再到三角和的充分条件。这里用两份真实素数改权检验其逆命题。构造没有使用 RH。以下为纸面证明，待独立复核。

## 1. 结论

沿用梅林篇的记号，$L_X=\log(2X)$，$P(x)=\sum_{n\le x}e(n)$，$D(s)=\sum e(n)n^{-s}$，并记

$$
Q(X)=\int_1^X|P(x)|^2\frac{dx}{x},\qquad
K(T)=\frac1{2\pi}\int_{-T}^T\left|\frac{D(it)-D(0)}{it}\right|^2dt.
$$

对 $\lambda=3,4$ 各有一份固定的素数改权，满足

$$
\begin{aligned}
Q(X)&\ll L_X^{2\lambda-2},&
Q(X_j)&\asymp L_{X_j}^{2\lambda-2},\\
K(T)&\ll T^{\lambda-1}\quad(T\ge2),&
K(T_j)&\asymp T_j^{\lambda-1},\qquad T_j\asymp L_{X_j}^2 .
\end{aligned}
\tag{1}
$$

其中 $X_j\to\infty$。两份改权都有 $|e(p)|\le(\log p)/4$，$e(p)/\log p\to0$。令 $z=\Lambda-1$。对每个固定 $A>0$，两种符号都有

$$
\boxed{\displaystyle
\max_{N\le X}|T_{z\pm e}(N)-T_z(N)|\ll_A X/L_X^A.}
\tag{2}
$$

此外，任给 $\epsilon>0$，构造时都能使相应的同零点函数满足 $\sup_{\Re s\ge1/2}|Z_\pm(s)/\zeta(s)-1|\le\epsilon$。

| 参数 | 这份改权说明什么 |
| --- | --- |
| $\lambda=3$ | $Q(X)\ll L_X^4$，但 $K(T_j)\asymp T_j^2$，故前缀预算推不回虚轴预算 |
| $\lambda=4$ | $Q(X_j)\asymp L_{X_j}^6$，但 (2) 仍成立，故三角和变化小推不回前缀预算 |

这里评价的是一份固定改权的稳定性。[比值受限篇](BOUNDED-QUOTIENT.md)研究对整类改权逐份成立时能推出什么，量词不同。

## 2. 放置具有长平台的前缀

取迅速增长的整数 $Y=Y_j$，记 $L=L_Y$，使 $L_{Y_{j+1}}\ge L_{Y_j}^2$。这一代设

$$
a=2Y,\qquad \rho=1/10,\qquad u_p=\rho^{-1}\log(p/a),\qquad
d=\lceil L^2\rceil,\qquad m=L^\lambda .
$$

将 $[-1,1]$ 分成[消矩引理](MOMENT-CORRECTIONS.md)的 $\lceil C_0d\rceil$ 个等长格，记格宽为 $\Delta$。中间测量取在 $0\le u_p\le\Delta/32$。每个格子中取离 0 最远的四分之一段作为修正区间，若两端同样远则任选一端。这些段均在 $|u_p|\ge\Delta/4$ 处。相邻段的公共端点只给一侧使用。

**每段都能放下足够的权。** 所有段在原坐标长度均为 $\asymp Y/d$，落在 $[1.7Y,2.4Y]$。由[素数定理的经典余项](https://dlmf.nist.gov/27.12#E5)作分部求和，再用[高次素数幂上界](PRIME-POWER-WINDOWS.md)，对任意固定 $B>0$，

$$
|\theta(x)-x|+|\psi(x)-x|\ll_B x/\log^B(2x)\qquad(x\ge2).
\tag{3}
$$

具体地，$\theta(x)=\pi(x)\log x-\int_2^x\pi(t)dt/t$，将 $\pi$ 的主项代入得到 $x+O(1)$。余项可先多取两个对数幂，在 $\sqrt x$ 处分段积分。取 $B=4$，两端误差小于段长的一半，故每段素数总对数权 $\gg Y/d$。

将每段内的对数权除以本段总权，得到中间概率测度 $\mu_*$ 与各格的 $\mu_i$。用消矩引理取 $\sum|\lambda_i|\le4$，令

$$
v_j=m\left(\mu_*-\sum_i\lambda_i\mu_i\right).
$$

它消去 $u_p$ 的 $0$ 至 $d$ 次矩。总绝对质量至多 $5m$，逐点相对改变量为 $O(md/Y)$。记 $P_j(x)=\sum_{p\le x}v_j(p)$，则

$$
\boxed{\displaystyle
\int_1^\infty |P_j(x)|^2\,\frac{dx}{x}\asymp m^2/d.}
\tag{4}
$$

**上界**由[消矩篇式 (2)](MOMENT-CORRECTIONS.md)和 $x\asymp Y$ 给出。**下界**来自两个无修正区间 $-\Delta/4<u<0$ 和 $\Delta/32<u<\Delta/4$。前缀在这两段各自恒定，常数之差为 $m$。至少一段上绝对值达到 $m/2$。每段的对数长度 $\gg 1/d$，即得 (4)。

## 3. 规范化与三角和

置 $e_0=\sum_j v_j$。在素数 2 增加 $b=-2\log 2\sum_p e_0(p)/(p\log p)$，令 $e=e_0+b\mathbf1_{\{2\}}$。由于 $\sum_j L_{Y_j}^\lambda/\sqrt{Y_j}$ 可以通过推迟首代而任意小，$\sum |e(p)|/(\sqrt p\log p)$ 也可任意小，且所有改动的相对幅度均可限制到 $1/4$ 以内。

由[消矩篇式 (4)](MOMENT-CORRECTIONS.md)，$D(s)=b2^{-s}+\sum_j D_j(s)$ 为整函数，其中 $D_j(s)=\sum_p v_j(p)p^{-s}$。在 $0\le\Re s\le2$ 上，

$$
|D(s)|\ll(1+|s|)^{\lambda/2}.
$$

事实上，$d\le 2(1+|s|)$ 的各代绝对质量之和为此量级。更晚各代用 $\rho=1/10$ 和阶乘下界得到 $O(m2^{-d})$，一致可和。在任意其他固定竖带内多出的 $Y^C$ 也不影响紧集一致收敛。对 $-D$ 取在 1 为零的原函数 $E$，修正项保证它在 $\Re s>1/2$ 恰为 $\sum_p(e(p)/\log p)p^{-s}$。所以 $Z_\pm=\zeta\exp(\pm E)$ 有所述的比值控制、相同的零点、极点及留数。

各代前缀支撑不交，且修正项给前缀加了常数 $b$。它对 $Q(X)$ 的单独贡献为 $O(L_X)$，在每个新平台上两个常数的差仍为 $m$。由 (4) 逐代求和，取 $X_j=3Y_j$，得到 (1) 中 $Q$ 的两条界。

最后 $S(X)=\sum_{p\le X}|e(p)|\ll L_X^\lambda$。由 (3) 在 $t\le\sqrt X$ 与 $t>\sqrt X$ 分开估计，对任意固定 $B$ 有 $\max_{t\le X}|\psi(t)-t|\ll_B X/L_X^B$。而三角和变化至多

$$
2S(X)\max_{t\le X}|\psi(t)-t|+S(X)^2.
$$

取 $B>A+\lambda$，即得 (2)。

## 4. 为什么很低的虚轴高度就能看见远处的平台

写 $F_j(t)=D_j(it)/(it)$，在 0 取极限，范数采用 $dt/(2\pi)$。由 (4) 和对数坐标上的 Parseval，

$$
\|F_j\|_2^2\asymp m^2/d,\qquad
\int_{|t|>Cd}|F_j(t)|^2\,\frac{dt}{2\pi}
\ll m^2/(Cd).
$$

后一式只用 $|D_j(it)|\le5m$。固定足够大的 $C$，则 $T_j=Cd$ 已能保留本代固定比例的平方范数。单独平移 $P_j(e^u)$ 只改变傅里叶相位，故平台位于 $u\asymp\log Y$ 不要求频率高达 $Y$。

**避免不同代互相抵消。** 当 $d\ge 2(1+T)$ 时，对 $|t|\le T$ 用消矩后的阶乘余项并约去一个 $t$，得到 $|F_j(t)|\ll m2^{-d}$。因此对 $T=T_j$，更晚各代在该频段的范数之和是 $o(1)$。较早的范数之和为 $O(\sum_{i<j}L_{Y_i}^{\lambda-1})=o(L_{Y_j}^{\lambda-1})$。又 $D(0)=b$，修正项给出的 $b(2^{-it}-1)/(it)$ 有有限全轴范数。由反三角不等式，得到 $K(T_j)\gg m^2/d\asymp T_j^{\lambda-1}$。

对一般 $T$，把 $d\le 2(1+T)$ 的各代按全轴范数相加，至多 $O(T^{(\lambda-1)/2})$。其余代由前述指数衰减，范数之和为 $O(1)$。平方即得 (1) 的最后一个上界。

**结论的边界。** 这些例子在原整数轴上挪动的质量仅为对数幂。它们用于区分充分条件，没有制造真实素数分拆的缺口，也不违反[短块篇](SHORT-PRIME-BLOCKS.md)给出的普遍预算门槛。
