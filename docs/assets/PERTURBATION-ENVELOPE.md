# 扰动总量、前缀平方和与三角和损失之间的定量关系

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-p)　·　[18　同零点改权与反推](../INDEX.md#t18)

2026-12-16 · [数学资产库](../MATH-ASSETS.md) · [反射窗](REFLECTED-WINDOWS.md) · [三角和反推能量](REVERSE-WINDOW-ENERGY.md) · [达到上界的素数分块](PRIME-BLOCK-PERTURBATIONS.md)

**主结论。** 写 $M=\sqrt X\log(2X)$。若素数权的改变量总和至多为 $Mg$，且前缀平方和、逐窗能量分别受 $M^3$、$M^2$ 控制，则改变量自身的三角和至多为 $O(M^2\log(2g))$。在 $4\le g\le X^{1/6}$ 的范围内，有支撑在真实素数上的例子达到这个尺度。对原权与改变量的交叉项，第 2 节另给出条件上界。

全文为纸面证明，未作 Lean 核验。界中的“总和”指绝对值的和。前缀平方和条件不可悄悄放宽到 $O(X^2)$，第 4 节解释原因。

## 1. 一个不依赖素数的多尺度引理

设 $f$ 为实列，在非正整数处补零。对整数 $X\ge1$，记

$$
\begin{aligned}
P_f(t)&=\sum_{n=1}^t f(n),\quad
E_H(f;X)=\frac1H\sum_{t=1}^X|P_f(t)-P_f(t-H)|^2,\\
U&=\sum_{n=1}^X|f(n)|^2,\quad
V=\sum_{t=1}^X|P_f(t)|^2,\quad
B=\max_{1\le H\le X} E_H(f;X).
\end{aligned}
$$

$P_f(t)=0$ 当 $t\le0$。若 $U>0$，对任意固定 $\alpha>0$ 都有

$$
\boxed{\displaystyle
\sum_{H=2^j\le2X}E_H(f;X)^\alpha
\ll_\alpha B^\alpha\left(1+\log_+\frac{UV}{B^2}\right),}
\qquad \log_+ t=\max(0,\log t).
\tag{1}
$$

若 $U=0$，左端为零。也可用 $U,V,B$ 的任意正上界替代右端三个参数，证明时直接使用这些上界。

**证明。** 由窗内柯西不等式、最大值定义和前缀差分，

$$
E_H(f;X)\le\min(HU,B,4V/H).
$$

$H>X$ 时有 $E_H=V/H\le E_X$，所以同样适用。对 $H<B/U$ 用第一项，从小到大为几何级数。对 $H>4V/B$ 用最后一项，从大到小也是几何级数。剩余的二次幂至多 $O(1+\log_+(UV/B^2))$ 个，各自使用 $B$。若两侧重叠，任取一侧的估计即可。

令 $T_{a,b}(N)=\sum_{r,s\ge1,\ r+s\le N}a(r)b(s)$，$T_f=T_{f,f}$。对 $N\le X$，取不小于 $X$ 的最小二次幂作末窗。[反射窗恒等式](REFLECTED-WINDOWS.md)给出

$$
|T_{a,b}(N)|\le
\sum_{H=2^j\le2X}\sqrt{E_H(a;X)E_H(b;X)} .
\tag{2}
$$

因此 (1) 取 $\alpha=1$ 可以控制 $T_f$，取 $\alpha=1/2$ 则可以在另一列有单窗上界时控制交叉项。

## 2. 支撑在素数上时，短窗可省一个对数因子

令 $w(n)=(\log n)\mathbf1_{\mathbb P}(n)$，$L=\log(2X)$，$M=\sqrt X L$。设 $0<\eta\le1$，$1\le g\le X^{1/6}$，改变量 $e$ 满足

$$
\begin{aligned}
|e(n)|&\le\eta w(n),\qquad
A=\sum_{n\le X}|e(n)|\ll\eta Mg,\\
\sum_{t\le X}|P_e(t)|^2&\ll\eta^2 M^3,\qquad
\max_{1\le H\le X} E_H(e;X)\ll\eta^2 M^2 .
\end{aligned}
\tag{3}
$$

则对 $\alpha=1,1/2$，有

$$
\boxed{\displaystyle
\sum_{H=2^j\le2X}E_H(e;X)^\alpha
\ll (\eta M)^{2\alpha}\log(2g).}
\tag{4}
$$

直接用 $U\le\eta LA$ 代入 (1) 会在对数内部多出一个 $L$。当 $g$ 增长很慢时，须避免这一步。

**证明。** 长 $H\ge X^{1/4}$ 的任一窗口在 $[1,X]$ 内含有的素数对数权至多 $CH$，由[有限筛篇式 (3)](SIEVE-OVERLAP.md)取一个偏移可得。故窗内绝对质量至多 $C\eta H$。各窗绝对质量的总和至多 $HA$，因而

$$
E_H(e;X)\ll\eta H A\ll\eta^2 H M g .
$$

若 $H<X^{1/4}$，用 $E_H\le H\eta L A$，对这些 $H$ 的 $\alpha$ 次方求和至多
$C(\eta^2 X^{1/4} L M g)^\alpha\ll(\eta M)^{2\alpha}$。末步用 $g\le X^{1/6}$。余下尺度使用

$$
E_H(e;X)\ll\eta^2\min(H M g,\ M^2,\ M^3/H).
$$

只有 $M/g\le H\le M$ 需要逐层使用 $M^2$，两侧均按几何级数求和，得到 (4)。

**应用。** 由 (2) 及 (4)，无条件有

$$
\max_{N\le X}|T_e(N)|\ll\eta^2 M^2\log(2g).
\tag{5}
$$

若另一列 $z$ 有 $\max_{1\le H\le X}E_H(z;X)\ll M^2$，则

$$
\boxed{\displaystyle
\max_{N\le X}|T_{z+e}(N)-T_z(N)|
\le 2\max_{N\le X}|T_{z,e}(N)|+\max_{N\le X}|T_e(N)|
\ll\eta M^2\log(2g).}
\tag{6}
$$

对 $z=w-1$，RH 下的[经典逐窗方差估计及换权](PRIME-POWER-WINDOWS.md)足以提供所需单窗界。这里没有先假定 $T_z$ 本身的目标估计。

## 3. 对数损失可以达到

**单个尺度 $X$。** 对充分大的 $X=4^J$，只取[素数成对分块](PRIME-BLOCK-PERTURBATIONS.md)的第 $X$ 代。取任意 $4\le g\le X^{1/6}$、$0<\eta\le1$。该篇式 (6)、(7) 保证 (3)，式 (5) 给出

$$
|T_e(X)|\asymp\eta^2M^2\log g .
$$

故 (5) 的全部参数依赖都可达到。若只比较当次改变的幅度，恒等式
$T_{z+e}+T_{z-e}-2T_z=2T_e$
说明两个符号至少有一个造成的变化不小于 $|T_e(X)|$。当 $\eta$ 固定时，(6) 中的 $\log(2g)$ 也不能一概去掉。这里没有证明 (6) 对趋零 $\eta$ 的一次幂最优。

**同一份无限扰动。** 令 $g(X)$ 为任意非减且趋于无穷的函数。取固定 $\eta=1$，在第 $Y=4^J$ 代使用

$$
g_Y=\min\{g(\lfloor Y/4\rfloor),Y^{1/6}\}
$$

并跳过 $g_Y<4$ 的初段。由分块位置，$[1,X]$ 只遇到 $Y\le8X/3$ 的代，故 $g_Y\le g(X)$。各代绝对质量相加至多 $C M_Xg(X)$，其中 $M_X=\sqrt X\log(2X)$。前缀平方和与单窗界仍满足 (3) 的量级。由该篇式 (9)，沿所有充分大的 $Y=4^J$ 有

$$
\frac{|T_{z\pm e}(Y)|-|T_z(Y)|}{Y\log^2(2Y)}
\gg\log g_Y\ \longrightarrow\infty.
$$

若还要相对扰动趋零，可在各代改取 $\eta_Y=(\log g_Y)^{-1/4}$，右端变成 $\gg\sqrt{\log g_Y}$，仍趋于无穷。

所以在 (3) 这一类附加控制下，若原权另有 (6) 所用的单窗上界，绝对质量 $O(M_X)$ 就足以把三角和的变化限制在目标量级内。把这个预算放宽任意趋于无穷的非减倍数，即使另保留真实素数支撑，也不再普遍足够。若放宽倍数大于 $X^{1/6}$，上面的构造只用截断后的预算，结论仍成立。

## 4. 只有普通前缀均方界时，能保证什么

单看自项，无论 (3) 是否成立，都有 $|T_e(N)|\le A^2$。但交叉项一般只能直接估计为

$$
|T_{z,e}(N)|=\left|\sum_{a<N}e(a)P_z(N-a)\right|
\le A\max_{t\le X}|P_z(t)|.
\tag{7}
$$

在 RH 下，若 $A\ll\sqrt X$，由 [Goldston–Suriajaya 定理 4 的素数计数误差界](https://arxiv.org/pdf/2110.14250#page=4)及 $\psi-\theta\ll\sqrt X$ 就足以把 (7) 控制到 $O(M_X^2)$。

**单向改变。** 若 $e$ 始终同号，而且对每个 $X$ 都有 $\sum_{t=1}^X|P_e(t)|^2\ll X^2$，则
$XA^2\le\sum_{t=X+1}^{2X}|P_e(t)|^2\ll X^2$，故 $A\ll\sqrt X$。单向删权和有增有减的扰动在这里出现区别。

**双向改变。** 若 $A\ll M_X$，但仅有前缀平方和 $O(X^2)$，则 (3) 的 $O(M_X^3)$ 假设还未给出。此时若想对所有这类扰动仍保证 (6) 中 $g=1$ 的结论，就会牵涉更强的素数计数误差界。具体双向归约见[两段扰动篇第 4 节](PRIME-WEIGHT-PROBES.md)。
