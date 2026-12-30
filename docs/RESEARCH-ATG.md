# 算术张量几何与项目选题

整理　**Le Cao**　·　[首页](../README.md) · [总索引](README.md) · [专题综述与选题](contents/overview.md)

2026-12-15 · [研究提要](RESEARCH.md) · [数学资产库](MATH-ASSETS.md)

**优先研究 Erdős #137 的三项情形。** 它恰好也是 #366 中较大数为平方的情形。采用 OpenAI 12 月 14 日手稿的高度界后，可以按 Pell 方程的指数分段。指数至少为 19 的部分只需检查至多 3,276 个参数对。指数 1 至 18 仍是主要困难。若目标是直接研究张量谱不等式，优先看第 5 节。

下表按本项目的切入条件排序。这里的“开放”表示在所查题面、论文和公开证明记录中，未找到覆盖所列问题的完整解答。文献更新可能有滞后。下文将外部手稿的主张、由它们推出的条件性结论和建议先做的工作分开。未独立重验外部证明或计算证书，也不主张本文的归约具有优先权。

| 顺序 | 问题 | 可用的项目积累 | 首先要解决的困难 |
|---|---|---|---|
| 1 | Erdős #137，三个连续正整数的乘积能否为强数 | Lucas 递推、局部筛、分段证书 | 奇数中心的两邻项共用因子 2 |
| 2 | Erdős #365(ii)，相邻强数对的个数是否至多为对数的固定次幂 | 幂轨道、同余、按首次出现的指数计数 | 控制有解的不同平方自由参数的个数 |
| 3 | Erdős #366，强数之后能否紧跟一个 3-full 数 | 前两题的 Pell 方程和局部条件 | 较大数不为平方且较小数有恰好二重的素因子 |
| 4 | $\pi$ 的简单连分数部分商是否无界 | 斜率代价和逐行总变差判据 | 需要捕捉小于任意固定幂次的波动 |
| 5 | 固定误差下 $T$ 态的最优近似稳定子秩指数 | 加权汉明距离、分层计数、子集提取 | 同时控制低重量码字和误差传播 |

## 方法适用的范围

[OpenAI 的发布记录](https://github.com/openai/math/blob/main/history.md#december-14-2026)将 12 月 14 日的第 385 组手稿列为算术张量几何的后续发展。第 1 至 3 节用的是这一研究路线给出的数论不等式，包括[等差数列的谱高度估计](https://github.com/openai/math/blob/main/preprints/The-Erdos-Mollin-Walsh-conjecture-and-gaps-in-powerful-progressions-December-14-2026/build/main.tex#L12957-L13036)及较早的[有效 abc 界](https://github.com/openai/math/blob/main/preprints/The-abc-conjecture-December-11-2026/build/main.tex#L117-L137)。第 4 节用曲线周期的子空间定理。第 5 节直接用共享指标张量的相关性不等式。

[算术张量几何原稿](https://github.com/openai/math/blob/main/preprints/Arithmetic-tensor-geometry-December-11-2026/build/main.tex#L234-L267)的双误差估计要求逐项控制二进制分母、二的幂整除性和 Frobenius 范数。[本项目的共享代价笔记](worklog/2026-12-12-faster-uniform-bit-race.md#共享代价和算术张量几何)已经指出，一般奇模运算与双栈程序尚缺满足这些条件的张量表示。这里不据此断言程序的时间下界。

## 1. Erdős #137 的三项情形

若正整数的每个素因子重数都至少为 $k$，就称它为 $k$-full 数。强数指 $2$-full 数，1 也算。强数允许不同素因子的重数互素，例如 $72=2^3\cdot3^2$。

[原题](https://github.com/google-deepmind/formal-conjectures/blob/main/FormalConjectures/ErdosProblems/137.lean#L28-L35)问是否存在某个 $k\ge3$，使连续 $k$ 个正整数的乘积为强数。先研究 $k=3$，即是否存在 $N\ge2$ 使

$$
(N-1)N(N+1)=N(N^2-1)
$$

为强数。一个例子就能肯定回答原题。即使排尽三项，仍需研究更长乘积。[12 月 13 日的 Lean 结果说明](https://zenodo.org/records/25134529)报告了有限性，有限性允许存在例子。[三项问题的公开进度](https://aixiv.online/problems/erdos-137)还列出了带附加条件的枚举。

### 为什么解决 #364 后还有问题

$\gcd(N,N^2-1)=1$，所以要求等价于 $N$ 和 $N^2-1$ 都为强数。若 $N$ 偶，则三项两两互素，三项各自都必须是强数。这一支由 [OpenAI 手稿定理 1.1](https://github.com/openai/math/blob/main/preprints/The-Erdos-Mollin-Walsh-conjecture-and-gaps-in-powerful-progressions-December-14-2026/build/main.tex#L238-L273)声称排除。这也是本报告不再推荐 #364 的原因。

若 $N$ 奇，恰有一个邻项 $E$ 被 4 整除，另一个为 $2O$，其中 $O$ 奇。因两邻项的最大公因数为 2，此时完整条件为 $N,E,O$ 都是强数。单独的 $2O$ 一定含有恰好一次的 2，但乘积中的 2 已经足够多。手稿[有限枚举的命题](https://github.com/openai/math/blob/main/preprints/The-Erdos-Mollin-Walsh-conjecture-and-gaps-in-powerful-progressions-December-14-2026/build/main.tex#L14276-L14286)对步长 1 要求中心被 4 整除，对奇中心枚举的是步长 2，均未直接覆盖这一支。

**和 #366 的精确关系。** 在 #366 记较大数为 $m=n+1$。若 $m=N^2$，其素因子重数全为偶数，达到 3 就至少为 4。因此

$$
\big(n\text{ 为强数},\ m=N^2\text{ 为 3-full 数}\big)
\iff
\big(N^2-1\text{ 和 }N\text{ 均为强数}\big).
$$

[Jain 的枚举报告](https://aixiv.online/abs/2612.04352)排除了 $m\le10^{31}$ 的正向解。接受该计算时，本题可直接取 $N>\sqrt{10^{31}}$。该报告另外排除了最大项不超过 $10^{31}$ 且三项中有一项为 3-full 数的情形。后一个条件不能删去。

### 从新手稿得到的条件性范围

写 $P(t)=\prod_{p\parallel t}p$，空积为 1。定理 1.2(ii) 直接给出 $P(N)P(N^2-1)>N^{5/3-\sqrt{5/2}}/2345$。更适合筛选的是同篇手稿的 [Progressions 定理](https://github.com/openai/math/blob/main/preprints/The-Erdos-Mollin-Walsh-conjecture-and-gaps-in-powerful-progressions-December-14-2026/build/main.tex#L12985-L13036)。定义

$$
T(N)=\prod_{p^3\mid N}p,\qquad
E_+(N)=\prod_{p^e\parallel N,\ e\ge4}p^{e-3},\qquad
W_*(N)=N T(N)^{3.09}E_+(N)^{1.801}.
$$

代入手稿中的 $D=1,\ b=\sqrt3,\ v_2(N)=0$。由于两个 $P$ 都等于 1，得到 $A_0\ln W_*(N)<15.625$。[常数界](https://github.com/openai/math/blob/main/preprints/The-Erdos-Mollin-Walsh-conjecture-and-gaps-in-powerful-progressions-December-14-2026/build/main.tex#L13978-L13985)给出 $A_0>0.171724$，而 $132\cdot0.171724\cdot0.693>15.625$。唯一写成 $N=r^2s^3$，其中 $s$ 为奇重数素因子的乘积，故 $s\mid T(N)$。于是

$$
s^{6.09}\le Ns^{3.09}\le W_*(N)<2^{132},
\qquad s<2^{22},\quad r<2^{66}.
$$

这里 $s$ 和 $r$ 可以有公因子。$2^{22}$ 只限制 $s$，中心数仍然很多。手稿给三项各自为强数时的更小上界 $2^{112.15}$ 用了另一列常数，不能套在这里。

### 第一段可以怎样核验

将 $N^2-1$ 唯一写成 $D y^2$，其中 $D>1$ 平方自由。这里的 $D$ 是新的 Pell 方程参数。$D=1$ 会使两个正平方相差 1。逐素数看奇重数，$N^2-1$ 为强数当且仅当 $D\mid y$。设 $\epsilon_D=a+c\sqrt D$ 为整数系数、范数 1 的最小大于 1 的单位。由 Pell 方程的解结构，存在正整数 $j$ 满足

$$
N+y\sqrt D=\epsilon_D^j,\qquad
\epsilon_D^j=N+\sqrt{N^2-1}<2^{133}.
$$

因 $\epsilon_D\ge 2+\sqrt3$ 且 $(2+\sqrt3)^{71}>2^{133}$，故 $j\le70$。若 $j\ge19$，则 $\epsilon_D<2^7$，所以 $2\le a=(\epsilon_D+\epsilon_D^{-1})/2\le64$。这一步允许直接枚举整数 $a$，无须预制基本单位表。

1. 对 $2\le a\le64$，把 $a^2-1$ 写成 $Dc^2$，$D$ 平方自由。允许非基本单位只会引入重复。
2. 对 $19\le j\le70$，由 $N_0=1,N_1=a$ 和 $N_{i+2}=2aN_{i+1}-N_i$ 得到 $N_j$。同一递推取 $y_0=0,y_1=c$ 得到 $y_j$。
3. 筛去越界或 $D\nmid y_j$ 的情形。对剩余中心，若能给出一个素数 $p$ 使 $p\parallel N_j$，就可排除。找不到这样的素数时需要继续判定，不能按无解处理。

**总计至多 $63\cdot52=3\,276$ 个参数对，尚未执行。** 若把起点降至 $j=7$，同理 $\epsilon_D<2^{19}$，故 $a\le 2^{18}$。这样可用少于 $2^{24}$ 个参数对覆盖整个 $7\le j\le70$ 区间。这个计数没有估算单次素因子判定的成本。

### 低指数时怎样沿 Lucas 递推提前排除

写 $j=2^e k$，其中 $k$ 奇，取 $A=N_{2^e}$。下面两个信息可合并使用。

- 展开 $\epsilon_D^j$ 得 $y_j\equiv ja^{j-1}c\pmod D$。由 $\gcd(a,D)=1$ 和 $D\mid y_j$ 得 $D/\gcd(D,c)\mid j$。
- 在 $(A+\sqrt{A^2-1})^k$ 的有理部分里，只有一项含 $A$ 的一次幂，其余都被 $A^3$ 整除。因此 $N_j\equiv(-1)^{(k-1)/2}kA\pmod{A^3}$。若 $p\parallel A$ 且 $p\nmid k$，则 $p\parallel N_j$，矛盾。故 $P(A)\mid k$。

又因 $A^2-Dy_{2^e}^2=1$，有 $\gcd(A,D)=1$，故必要条件为

$$
\boxed{P(N_{2^e})\,\frac{D}{\gcd(D,c)}\mid j.}
$$

例如 $j$ 为奇素数时，$P(a)$ 和 $D/\gcd(D,c)$ 至少一个等于 1，另一个只能取 1 或 $j$。当 $j$ 为 2 的幂时，第二个筛选条件退回检查 $N_j$ 本身。特别是 $j=1$ 要求 $D\mid c$ 且 $a$ 为强数，不能用一般的周期长度估计排除。可对照 [Sayım 的 Pell 研究及勘误](https://github.com/berkay-yueksel-sayim/erdos-364-365-powerful-numbers-pell)核查已有范围。

**项目中可复用的部分。** [Lucas 递推和共享计算](worklog/2026-12-12-faster-uniform-bit-race.md#共享代价和算术张量几何)可用于同时生成多项，[分段证书](worklog/2026-12-07-task-99-certificate.md)可借用区间覆盖与逐段见证的组织方法。低指数时可借鉴[筛条件的重合计数](assets/SIEVE-OVERLAP.md)。对任意奇素数 $p$，三项条件在模 $p^2$ 下恰好禁止 $3(p-1)$ 个类，每个 $0,\pm1\bmod p$ 的根只保留对应的模 $p^2$ 根。转成 $N_j(a)$ 后须重新数原像和重合。原笔记中模素数的估计不能原样代入模素数平方。

## 2. Erdős #365(ii) 的相邻强数对计数

[题面第 ii 问](https://github.com/google-deepmind/formal-conjectures/blob/main/FormalConjectures/ErdosProblems/365.lean#L82-L89)要求判断

$$
A(X)=\#\{1\le n\le X:n,n+1\text{ 均为强数}\}
\ \stackrel{?}{\ll}\ (\log X)^C
$$

是否对某个绝对常数 $C$ 成立。第 i 问已有反例 $(12167,12168)$，两项均非平方。[11 月的计数手稿](https://hexagonmath.org/pdf/2611.00602v1#page=1)给出 $O_\varepsilon(X^{1/4+\varepsilon})$。[已有 Pell 分类工作](https://doi.org/10.5281/zenodo.23127704)也应列入后续查重范围。

### 把计数准确地转成首次出现的指数

写 $n(n+1)=D z^2$，$D$ 平方自由且大于 1。因两项互素，两项均为强数等价于 $D\mid z$。令 $t=2n+1,\ y=2z$，得到

$$
t^2-Dy^2=1,\qquad 2D\mid y.
$$

反过来，任一正解满足该整除条件时 $t$ 必为奇数，取 $n=(t-1)/2$ 即可。这里比第 1 节的 $D\mid y$ 多了一个 2。

仍令 $\epsilon_D=a+c\sqrt D$ 为最小正 Pell 单位，$\epsilon_D^j=t_j+y_j\sqrt D$。则

$$
2D\mid y_j\iff h_D\mid j,\qquad h_D=\frac{2D}{\gcd(2D,c)}.
$$

对奇素数 $p\mid D$，展开得 $y_j\equiv ja^{j-1}c\bmod p$，且 $p\nmid a$。若 $D$ 为偶数，则 $a$ 奇、$c$ 偶，后一事实由模 4 可见。此时上述展开对模 4 仍成立。若 $D$ 奇且 $c$ 偶，所有 $y_j$ 均偶。若 $D,c$ 均奇，$a$ 偶，模 2 有 $\epsilon_D\equiv\sqrt D$ 和 $(\sqrt D)^2\equiv1$，恰好偶数次幂的 $y_j$ 为偶。合并即得断言。

记 $Z_X=2X+1+2\sqrt{X(X+1)}$。每个正整数 $n$ 唯一决定 $D$，因此

$$
A(X)=\sum_{\substack{D>1\\D\ \mathrm{squarefree}}}
\left\lfloor\frac{\ln Z_X}{h_D\ln\epsilon_D}\right\rfloor .
$$

每个非零项在 1 与 $O(\log X)$ 之间。**原问题等价于证明满足 $h_D\ln\epsilon_D\le\ln Z_X$ 的不同 $D$ 只有 $(\log X)^{O(1)}$ 个。** 例如 $D=2$ 时 $\epsilon_D=3+2\sqrt2$，$h_D=2$，平方得 $17+12\sqrt2$，对应 $(8,9)$。

### 算术高度能把问题推到哪里

若采用[有效 abc 手稿](https://github.com/openai/math/blob/main/preprints/The-abc-conjecture-December-11-2026/build/main.tex#L128-L137)，因 $D\mid z$，

$$
\operatorname{rad}(n(n+1))=\operatorname{rad}(z)\le z
=\sqrt{n(n+1)/D}.
$$

将 $1+n=n+1$ 代入 abc，对于任意 $\varepsilon>0$ 得 $D\ll_\varepsilon (X+1)^{2\varepsilon/(1+\varepsilon)}$。结合上式可推得对每个固定 $\eta>0$ 有 $A(X)\ll_\eta X^\eta$。不能让 $\eta$ 随 $X$ 任意趋零而忽略常数。

**建议攻关小指数。** 若 $h_D\ge\ln Z_X/\ln\ln Z_X$，就有 $\epsilon_D\le\ln Z_X$，故 $D<(\ln Z_X)^2$，这一部分已足够小。可以从 $h_D=1,2$ 开始，研究基本单位第二个系数被 $D$ 的大部分素因子整除时，满足高度界的 $D$ 有多稀少。[幂轨道笔记](assets/POWER-ORBITS.md)能组织固定参数下的幂关系，跨不同 $D$ 的稀疏性还需新估计。

## 3. Erdős #366 的非平方分支

[原问题](https://github.com/google-deepmind/formal-conjectures/blob/main/FormalConjectures/ErdosProblems/366.lean#L27-L39)要求 $n>0$ 为强数且 $m=n+1$ 为 3-full 数。[Jain 的手稿](https://zenodo.org/records/25139770)及其[公开摘要](https://aixiv.online/abs/2612.04352)称 $m\le10^{31}$ 时，仅 $8,12167$ 这两个 3-full 数有强数邻居，且强数均在右边。方向相反，不能回答原问题。

**两项可用的条件性限制。**

- 对 $1+n=m$，有 $\operatorname{rad}(nm)\le n^{1/2}m^{1/3}<m^{5/6}$。在[有效 abc 界](https://github.com/openai/math/blob/main/preprints/The-abc-conjecture-December-11-2026/build/main.tex#L117-L137)取 $\varepsilon=1/6$ 后，根基项小于 $m^{35/36}$，只剩 $m\le\operatorname{tow}_6(7\cdot10^{15})$，其中 $\operatorname{tow}_0(x)=x,\ \operatorname{tow}_{i+1}(x)=2^{\operatorname{tow}_i(x)}$。这个上界远大于可行的穷举范围。
- 如果 $n$ 也为 3-full 数，则 $1+n-m=0$ 是三个两两互素的 3-full 整数之和。[OpenAI 对恰好三重素因子的推论](https://github.com/openai/math/blob/main/preprints/Beals-conjecture-and-primes-of-order-three-December-14-2026/build/main.tex#L3014-L3019)要求其中至少两项各有一个重数恰为 3 的素数 $p\ge5$。1 没有素因子，所以 $n,m$ 都必须有这种素数。若 $n$ 有恰好二重的素因子，该推论的假设就不满足。

**可操作的剩余问题。** 平方分支见第 1 节。对非平方 $m$，按奇重数素因子分解

$$
m=D^3t^2,\qquad n=b^3u^2,\qquad D^3t^2-b^3u^2=1,
$$

其中 $D>1$ 和 $b$ 都平方自由，$\gcd(b,D)=1$。还要对 $p\mid t,\ p\nmid D$ 要求 $v_p(t)\ge2$，否则 $m$ 只满足强数条件。对每个奇素数 $p\mid D$，$-b$ 必须是模 $p$ 的二次剩余。对每个奇素数 $p\mid b$，$D$ 必须是模 $p$ 的二次剩余。

可从 $b=1$ 开始，此时 $n$ 是平方。固定 $D$ 后要解 $u^2-D(Dt)^2=-1$，可先排除含 $3\bmod4$ 素因子的 $D$。余下可用[幂轨道](assets/POWER-ORBITS.md)整理负 Pell 方程解在各个模数下的周期，再检查 $t$ 的额外重数条件。固定 $D$ 的排除不能代替对全部 $D$ 的证明。

## 4. $\pi$ 的连分数部分商是否无界

[TheoremDB P2848](https://theoremdb.org/statements/P2848/) 与 [MathOverflow 上关于 $\pi$ 的 Markov 常数的讨论](https://mathoverflow.net/questions/424159/markov-constant-of-pi)询问的核心是

$$
\liminf_{d\to\infty}d\|d\pi\|\stackrel{?}=0,
$$

其中 $\|x\|$ 表示到最近整数的距离。这等价于 $\pi$ 的简单连分数部分商无界。即使知道无理性指数为 2，也不能据此回答。二次无理数的无理性指数也为 2，但部分商有界。

### 项目中已经有一个等价判据

取[斜率代价](assets/SLOPE-COST.md) $H_B(t)=\min_{d\ge1}(d+B\|dt\|)$，$B,d$ 取正整数。对 $t=\pi$，原问题等价于

$$
\liminf_{B\to\infty}\frac{H_B(\pi)}{\sqrt B}=0.
$$

从代价条件推回连分数问题可用算术几何平均不等式 $d+B\|dt\|\ge2\sqrt{Bd\|dt\|}$ 得到。反向取使 $d\|dt\|\to0$ 的分母列，再取 $B$ 为最接近 $d/\|dt\|$ 的整数。

有一个完全离散的等价问题。令 $X$ 在 $\{0,\ldots,B-1\}$ 上均匀，给定 $X\bmod q=a$，观察 $\lfloor\pi X\rfloor\bmod q$ 的条件分布，记它与均匀分布的总变差为 $d_a$。**能否找到 $B\to\infty$ 和 $q=o(\sqrt B)$，使 $\min_a d_a\to1$？**

若 $H_B=o(\sqrt B)$，可选整数 $q$ 使 $H_B=o(q)$ 且 $q=o(\sqrt B)$。每行至多占 $2H_B$ 个格，故 $d_a\ge1-2H_B/q$。反之，若部分商有界，[直线斜率判据第 1 至 2 节](assets/FLAT-SLOPES.md)给出所有这类序列上 $\max_a d_a\to0$。

### 新子空间定理留下的缺口

若采用 OpenAI 第 382 组的[曲线周期子空间定理说明](https://github.com/openai/math/blob/main/lean/docs/382.md)和[整数向量版命题](https://github.com/openai/math/blob/main/lean/ComparatorChallenges/CurvePeriodSubspace.lean)，可得对任意固定 $\varepsilon>0$，

$$
n|n|_2\|n\pi\|\gg_\varepsilon n^{-\varepsilon},\qquad
|n|_2=2^{-v_2(n)}.
$$

这里引用的命题文件用于比对陈述。推导中取 $a$ 为最接近 $n\pi$ 的整数，在无穷处用 $X,\pi X-Y$，在 2 处用 $X,Y$。乘积为 $n\|n\pi\||n|_2|a|_2$。由于 $|a|_2\le1$ 且向量高度与 $n$ 同阶，若上式失效，子空间定理将无穷多个这样的向量限制在有限条有理直线上，与 $a/n\to\pi$ 矛盾。

因此对任意固定 $A,\eta>0$，充分大的 $B$ 上有

$$
H_B(2^j\pi)\ge B^{1/2-\eta}\qquad(0\le j\le A\log_2 B).
$$

事实上抽屉原理使最优 $d\le2\sqrt B+1$。取 $n=2^jd$，有 $n|n|_2\le d$ 且 $n\ll B^{A+1/2}$，在前式取足够小的 $\varepsilon$ 后用算术几何平均不等式即可。

**下一步要寻找接近临界尺度的下降。** 例如哪怕仅找到一列 $H_B(\pi)\le\sqrt B/\log\log B$ 也够。这是一个充分条件。若允许改变 $j$，还有较弱的 [2 进 Littlewood 猜想](https://arxiv.org/abs/2506.04110)在 $\pi$ 处的实例，

$$
\inf_{n\ge1} n|n|_2\|n\pi\|
=\inf_{j\ge0,\ d\ge1}d\|d\,2^j\pi\|\stackrel{?}=0.
$$

等式由分离 $n$ 的 2 次幂因子得到。$\pi$ 的部分商无界将直接给出右侧为零，只需取 $j=0$。允许 $j$ 变化得到的结果不能直接推回固定斜率。

## 5. 固定误差下 $T$ 态的最优近似稳定子秩指数

这是五题中最直接使用算术张量几何本身的一题。设

$$
|T\rangle=(|0\rangle+e^{i\pi/4}|1\rangle)/\sqrt2,\qquad
c_\delta=\liminf_{n\to\infty}\frac{\log_2\chi_\delta(T^{\otimes n})}{n}.
$$

固定 $0<\delta<1$，$\chi_\delta$ 是以欧氏误差至多 $\delta$ 逼近目标态所需的最少稳定子态个数，允许任意复线性组合。**问题是确定 $c_\delta$。**

[Lu 与 Ding 的定理 1.1 及引言](https://hexagonmath.org/pdf/2612.01599v1#page=1)在采用 OpenAI 平面谱与相关性定理的前提下，结合已有抽样上界给出

$$
0.0034523\ldots=\frac{561}{162500}
\le c_\delta
\le-\log_2\cos^2(\pi/8)=0.2284466\ldots .
$$

[Labib 与 Russo](https://arxiv.org/abs/2612.22763)也报告了 $T$ 态的正指数下界 $0.003403$。因此不宜继续把“证明某个正指数”列成无人处理的目标。

[OpenAI 的共享指标相关性定理](https://github.com/openai/math/blob/main/preprints/Arithmetic-tensor-geometry-December-11-2026/build/main.tex#L2376-L2389)对共享指标乘积 $Y$、同形张量 $X$ 和正的归一化内积绝对值 $\gamma$，在相应谱系统假设下给出

$$
w(Y)\le\sup_H H(X)+\Delta(S)\log_2(\gamma^{-2}).
$$

其中 $w(Y)$ 是共享指标的几何代价，$\Delta(S)$ 为相应几何系数。上确界遍历整套允许的谱系统。用此式做下界时，必须控制同一个构造的谱代价和与目标的相关性。

**值得先攻一个编码问题。** [Lu 与 Ding 第 6 节](https://hexagonmath.org/pdf/2612.01599v1#page=12)用二元矩阵 $G\in\mathbb F_2^{h\times L}$，取 $L=m/19,\ h=\lfloor0.01836m\rfloor$。令 $F$ 为该文式 (6.1) 中平衡两类误差后得到的函数。他们需要控制的量满足

$$
\sum_{0\ne k\in\mathbb F_2^h}2^{-m F(\mathrm{wt}(kG)/L)}=o(1).
$$

可先研究在保持其余误差估计有效时，能否提高允许的 $h/m$，或对多组修正张量同时估计以减少逐项求和的损失。

- [加权切割计数](assets/WEIGHTED-CUTS.md)提示检查每列的贡献。当没有零列时，每列在全部 $k$ 上恰好一半为 1，因而 $\sum_{k\ne0}\mathrm{wt}(kG)=L2^{h-1}$。均值已经固定，需要控制低重量码字的数量。原文[第 8 节](https://hexagonmath.org/pdf/2612.01599v1#page=16)也明确讨论了逐项估计的限制。
- [子集提取](assets/SUBSET-EXTRACTION.md)适用于不交并上的次可加量。要借它控制修正项，需对任意剩余子集找到占固定比例、联合代价较小的一组，并验证所选量的次可加性。只证明全体的平均重量无法提供这一条件。

## 选题建议与核验边界

优先把第 1 节的 $19\le j\le70$ 写成有覆盖证明的有限判定，再决定是否投入低指数分支。若更关注原创理论，第 2 节中小 $h_D$ 对应的不同 $D$ 的计数更值得投入。若希望直接改进张量谱的应用，第 5 节有明确的公开数值可供比较。

本次只做题面核对、文献比对和纸面推导。3,276 是一个子区间的参数对上限，并非找到的解数或已完成的检验数。未运行枚举、构建或 Lean 验证，未向研究台报备或提交。
