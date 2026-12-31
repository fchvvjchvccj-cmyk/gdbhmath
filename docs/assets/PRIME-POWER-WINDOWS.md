# 从冯·曼戈尔特权换到素数对数权，三角和改变多少

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-p)　·　[20　抽样、频谱与有符号能量](../INDEX.md#t20)

2026-12-15 · [数学资产库](../MATH-ASSETS.md) · [反射窗恒等式](REFLECTED-WINDOWS.md) · [加法方差](WINDOW-ENERGY-CRITERIA.md) · [交替余弦展开](TRIANGLE-SPECTRUM.md)

**用途。** 若只想研究素数的配对，可以在中心三角和里去掉高次素数幂。下面先给出无条件的能量代价，再在黎曼猜想（RH）下写出修正项。关键一步是把开方后长度随位置变化的窗口，交给固定长度的均方估计处理。本文为纸面推导，未作 Lean 核验。

## 1. 结论与记号

以 $\mathbb P$ 表示素数集。对正整数 $n$ 写

$$
z_n=\Lambda(n)-1,\qquad v_n=(\log n)\mathbf1_{\mathbb P}(n)-1,\qquad
r_n=z_n-v_n=\sum_{\substack{p^k=n\\p\in\mathbb P,\ k\ge2}}\log p .
$$

各列在非正整数补零。记 $A_H^f(t)=\sum_{i=0}^{H-1}f_{t-i}$，并约定

$$
E_H(f;X)=\frac1H\sum_{t=1}^X |A_H^f(t)|^2,\qquad
I_X(f)=\sum_{H=2^j\le X}E_H(f;X),\qquad
T_{f,g}(N)=\sum_{a,b\ge1,\ a+b\le N} f_a g_b,\qquad T_f=T_{f,f}.
$$

**无条件。** 对充分大的整数 $X$，

$$
\boxed{ I_X(r)\asymp X,\qquad
\left|\sqrt{I_X(z)}-\sqrt{I_X(v)}\right|\ll\sqrt X .}
\tag{1}
$$

故对两种权，$I_X\ll X\log^2 X$ 等价。即使把每一项换成截到 $X$ 后在整条整数轴上求和的全窗能量，(1) 也成立。

**假定 RH。** 令 $G(t)=\sqrt t+t^{1/3}$，$g_n=G(n)-G(n-1)$。则

$$
\boxed{\displaystyle
T_z(N)-T_v(N)
=2\sum_{a=1}^{N-1} z_a G(N-a)-T_g(N)
+O(N^{3/4}\log^3(2N))=O(N).}
\tag{2}
$$

在 $O(N\log^2 N)$ 的精度下，可对任一种权估计三角和。式 (2) 更精确地分离了平方、立方和其余素数幂的影响。第 6 节还证明，在交替余弦展开中任选一组频率，换权的代价仍为 $O(N)$。这些估计均未给出 $T_z$ 或 $T_v$ 自身的目标上界。

## 2. 无条件的全窗估计

记 $\theta(y)=\sum_{p\le y}\log p$，$\psi(y)=\sum_{n\le y}\Lambda(n)$。下文使用 $\theta(y)\asymp y$（充分大的 $y$）及对每个固定 $k_0\ge2$ 的估计

$$
\sum_{k\ge k_0}\theta(X^{1/k})\ll_{k_0} X^{1/k_0}.
\tag{3}
$$

可从中心二项式系数直接得到这些界。先由
$\theta(2n)-\theta(n)\le\log\binom{2n}{n}\le2n\log2$
按二次幂求和得上界。再分出 $k=k_0$，余项至多 $O(X^{1/(k_0+1)}\log X)$，得 (3)。对每个素数幂 $p^j\le2n$，阶乘公式中
$\lfloor 2n/p^j\rfloor-2\lfloor n/p^j\rfloor\le1$，故
$\psi(2n)\ge\log\binom{2n}{n}\ge 2n\log 2-\log(2n+1)$。由 (3) 扣掉高次幂即得 $\theta$ 的下界。

把 $r$ 截在 $X$。对任意非负列 $f$，全窗平方和除以 $H$ 至多为
$(\max_t A_H^f(t))\sum_n f_n$，因为每个位置恰被覆盖 $H$ 次。分两部分使用此界。

- **平方。** 一段 $H$ 个正整数中的平方根落在至多 $L=\lfloor\sqrt H\rfloor+1$ 个连续整数内，最大值 $b\le\sqrt X$。其中 $p\le L$ 的素数总权为 $O(L)$。若 $b\ge L$，余下各素数均整除 $\binom bL$，其总权至多 $L\log(eb/L)$。所以平方部分的最大窗和为 $O(\sqrt H\log(2X/H))$，总权为 $O(\sqrt X)$。
- **三次及以上。** 对每个 $k\ge3$，一段内至多有 $1+H^{1/k}$ 个 $k$ 次幂，因为 $(a+b)^k-a^k\ge b^k$。按指数求和给出最大窗和 $O(H^{1/3}\log^2(2X))$，总权为 $O(X^{1/3})$。两者之积为 $O(\sqrt{XH})$，这里用了 $\log^2(2X)\ll X^{1/6}$。

把两部分分别平方估计再相加，得到对 $1\le H\le X$ 的上界

$$
E_H(r;X)\le \frac1H\sum_{t\in\mathbb Z}|A_H^{r\mathbf1_{[1,X]}}(t)|^2
\ll \sqrt{XH}\log(2X/H).
\tag{4}
$$

对二次幂求和为 $O(X)$。反向取最大二次幂 $H\le X$。对 $H/2\le t\le H$，内部窗至少含权 $\theta(\sqrt t)\gg\sqrt H$，此一窗长已给出 $\gg X$。对各窗口组成的向量用三角不等式即证 (1)。

**只知总权为何不够。** 把质量 $\sqrt X$ 全放在位置 1，每个长度 $H\le X$ 都给出 $E_H=X$，总和为 $\asymp X\log X$。式 (4) 利用了高次幂在短区间里的分布。

## 3. 固定长度的方差怎样处理开方后的变长区间

令 $P(n)=\theta(n)-n$，$P(0)=0$。本节起假定 RH。[Goldston–Suriajaya 式 (16)](https://arxiv.org/pdf/2110.14250#page=3) 和[式 (17)](https://arxiv.org/pdf/2110.14250#page=4)给出

$$
\sum_{0\le n\le Y}|P(n)|^2\ll Y^2,\qquad
\sum_{0\le n\le Y}|P(n+h)-P(n)|^2\ll hY\log^2(2Y/h)
\qquad(1\le h\le Y).
\tag{5}
$$

原式使用 $\psi$。取整数区间离散化，右端多计一个单位时把积分上限放到 $Y+1$ 即可。换成 $\theta$ 时，第一式由 (3) 直接转移。第二式中 $\psi-\theta$ 的增量平方总和至多 $h(\psi(2Y)-\theta(2Y))^2\ll hY$，因为每个高次幂至多出现 $h$ 次。

**变长区间引理。** 给定 $Y\ge1$、整数 $1\le L\le 2Y$ 及一批整数对 $0\le b_t\le a_t\le2Y$，每对有 $a_t-b_t\le L$。若两张端点表中每个值的重数各至多 $M$，则

$$
\sum_t |P(a_t)-P(b_t)|^2
\ll MYL\log^2(8Y/L).
\tag{6}
$$

证明时对每对加入临时端点 $a_t+s$，在 $1\le s\le L$ 上平均。用 $|x+y|^2\le2|x|^2+2|y|^2$，得到

$$
\sum_t |P(a_t)-P(b_t)|^2
\le\frac{4M}{L}\sum_{\ell=1}^{2L}\sum_{n\le2Y,\ n\ge0}
|P(n+\ell)-P(n)|^2.
$$

第一批差的起点为 $a_t$，长度为 $s$。第二批的起点为 $b_t$，长度为 $a_t-b_t+s$。在任一批中，指定起点和长度后至多有 $M$ 个 $t$，每个 $t$ 至多对应一个 $s$。套用 (5) 时可把尺度放到 $\lceil8Y\rceil$，再用
$\sum_{\ell\le2L}\ell\log^2(16Y/\ell)\ll L^2\log^2(8Y/L)$，得到 (6)。这条引理只需要 (5) 的增量界，对其他具有同一均方界的列也成立。

## 4. 用平滑计数替代平方和立方

固定 $k=2$ 或 3，令

$$
\rho_k(n)=\sum_{p^k=n}\log p-
\bigl(n^{1/k}-(n-1)^{1/k}\bigr).
$$

下面证明在所有整数 $1\le H\le X$ 上一致有

$$
\boxed{\displaystyle E_H(\rho_k;X)\ll_k X^{1/k}\log^2(2X/H).}
\tag{7}
$$

**左端。** 若 $t<H$，窗口和为 $P(\lfloor t^{1/k}\rfloor)+O(1)$。同一取整值出现 $O_k(H^{1-1/k})$ 次，用 (5) 第一式得未除以 $H$ 的总和为 $O_k(H^{1+1/k})$。

**分段。** 对 $H\le t\le X$，按 $U\le t<2U$ 分组，其中 $U=2^sH$。写 $Y=U^{1/k}$，$M_0=Y^{k-1}$。这一段的真实根差满足

$$
0\le t^{1/k}-(t-H)^{1/k}\le H/M_0 .
$$

这是因为两项的 $k$ 次幂之差等于根差乘以一个至少为 $t^{(k-1)/k}$ 的因子。

若 $H<M_0$，每窗至多有一个 $k$ 次幂。素数幂部分的平方和至多
$H\sum_{p\le2Y}\log^2p\ll HY\log(2Y)$，平滑部分至多 $U(H/M_0)^2\le HY$。由 $U/H>Y$，两部分合计 $\ll HY\log^2(2U/H)$。

若 $H\ge M_0$，取 $a_t=\lfloor t^{1/k}\rfloor$、$b_t=\lfloor(t-H)^{1/k}\rfloor$ 和 $L=\lceil H/M_0\rceil$。此时 $1\le L\le2Y$，$a_t-b_t\le L$。每个端点值至多出现 $O_k(M_0)$ 次，由相邻 $k$ 次幂的间距可知。窗口和为 $P(a_t)-P(b_t)+O(1)$。由 (6) 及 $M_0L\le2H$，本段的平方和为

$$
O_k(M_0YL\log^2(8Y/L)+U)
=O_k(HY\log^2(2U/H)).
$$

最后按 $U$ 合并，$\sum_{U=2^sH\le X}U^{1/k}\ll_k X^{1/k}$。除以 $H$ 即得 (7)。

## 5. 返回有符号三角和

记 $\rho=r-g$。四次及更高次幂的总权由 (3) 为 $O(X^{1/4})$，其单窗能量至多为总权的平方。结合 (7) 及 (5) 对 $\psi$ 的原式，

$$
E_H(\rho;X)\ll X^{1/2}\log^2(2X/H),\qquad
E_H(z;X)\ll X\log^2(2X/H).
\tag{8}
$$

第二式中 $t<H$ 的部分用前缀均方界。取 $X$ 为不小于 $N$ 的最小二次幂。因两列都在正整数上有支撑，[反射窗恒等式](REFLECTED-WINDOWS.md)的每个有效位置均落在 $[1,X]$ 内，故

$$
|T_{f,h}(N)|\le
\sum_{H=2^j\le X}\sqrt{E_H(f;X)E_H(h;X)} .
\tag{9}
$$

由 (8) 和 (9)，$|T_{z,\rho}(N)|\ll N^{3/4}\log^3(2N)$。由 (4)、(8) 和 $g=r-\rho$，$r+g$ 的单窗能量也至多 $O(X\log^2(2X/H))$，所以 $T_r-T_g=T_{\rho,r+g}$ 满足同一误差界。将二者代入

$$
T_z-T_v=2T_{z,r}-T_r,\qquad
T_{z,g}(N)=\sum_{a=1}^{N-1}z_a G(N-a)
$$

得到 (2) 的展开式。要证整体为 $O(N)$，直接用 (4)、(8)、(9) 得

$$
|T_{z,r}(N)|\ll
X\sum_{H=2^j\le X}(H/X)^{1/4}\log^{3/2}(2X/H)\ll X.
$$

又 $0\le T_r(N)\le(\sum_{n\le N}r_n)^2\ll N$。这里先按窗长估计交叉项再求和，保留了 $(H/X)^{1/4}$ 的衰减。

**平滑项还可以显式计算。** 令 $c=\tfrac12\int_0^1 t^{-1/2}(1-t)^{1/3}\,dt$。则

$$
T_g(N)=\frac{\pi}{4}N+2cN^{5/6}+O(N^{2/3}).
$$

将 $\sum_{a=1}^N g_aG(N-a)$ 与 $\int_0^N G'(t)G(N-t)\,dt$ 比较。每个单位格内第二因子的变化至多 2，总误差至多 $2G(N)$。积分中两个平方根给出 $\pi N/4$，两个交叉项由分部积分相等，两个立方根给出 $O(N^{2/3})$。

## 6. 任选一组余弦频率也能换权

设 $m=N-1$，$q=2m+1$，$\theta_j=(2j-1)\pi/q$。沿用[交替余弦篇](TRIANGLE-SPECTRUM.md)的非负系数

$$
b_j(f)=\frac{2}{q\sin(\theta_j/2)}
\left|\sum_{n=1}^m f_n\cos((n-\tfrac12)\theta_j)\right|^2 .
$$

在 RH 下有

$$
\boxed{\displaystyle \sum_{j=1}^m|b_j(z)-b_j(v)|\ll m .}
\tag{10}
$$

这比只控制整个交替和的变化更强。允许看过全部系数后再挑频率，也允许乘上任意模不超过 1 的系数。

**证明。** 记 $B_K(f)=\sum_{K\le j<2K,\ j\le m}b_j(f)$。交替余弦篇的 (8) 给出 $B_K(z)\ll m\log^2(2K)$。其中从圆周差分 $V_H$ 到 $B_K$ 的步骤适用于任意输入，取 $H=\max(1,\lfloor q/(8K)\rfloor)\asymp m/K$ 即有 $B_K(f)\ll V_H$。

为估计 $B_K(r)$，把 $r_1,\ldots,r_m$ 的前缀按该篇第 3 节延拓到圆周，记延拓结果为 $y$。一阶差分 $y_x-y_{x-1}$ 由四份带正负号的原列或倒序列及两处零组成。于是 $y_x-y_{x-H}$ 是这四份列各自的长度 $H$ 窗和之和。每份单独补零后支撑长度为 $m$，$m+H-1<2q$，在圆周上与整条整数轴的窗平方和相同。四项平方至多损失因子 4，故由 (4)

$$
B_K(r)\ll V_H\le\frac{16}H\sum_{t\in\mathbb Z}|A_H^{r\mathbf1_{[1,m]}}(t)|^2
\ll mK^{-1/2}\log(2K).
$$

由 $v=z-r$ 展开平方，在每段内用柯西不等式，得到

$$
\sum_{K\le j<2K,\ j\le m}|b_j(z)-b_j(v)|
\le 2\sqrt{B_K(z)B_K(r)}+B_K(r)
\ll m K^{-1/4}\log^{3/2}(2K).
$$

对 $K=1,2,4,\ldots$ 求和即得 (10)。因此可以在交替余弦篇的中间频段单独换权。

**适用边界。** (2) 控制的是 $a+b\le N$ 的中心化累加量。对相邻 $N$ 作差后，误差不能直接当作单个偶数的正下界。逐点去掉高次素数幂应另外数该偶数的配对，参见[异常传播篇](EXCEPTION-PROPAGATION.md)。
