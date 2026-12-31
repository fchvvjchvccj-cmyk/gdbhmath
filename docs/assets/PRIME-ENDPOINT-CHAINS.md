# 半素数链上的每个补数都可以有真实素数端点

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-p)　·　[23　真实端点的最大歧义](../INDEX.md#t23)

2026-12-16 · [数学资产库](../MATH-ASSETS.md) · [上轮的半素数链](SEMIPRIME-CHAINS.md) · [临界指数](DIVISOR-TOTALS.md) · [本轮总表](PRIME-ENDPOINT-RESOLUTION.md)

**推进的一步。** 原构造在相邻的素数层之间使用完全二部图。现在只允许 $M-ab$ 为素数的边。用[平均度数引理](REFLECTED-PRIME-DEGREES.md)和[平衡分配引理](REFLECTED-FACTOR-FLOWS.md)，可以为几乎所有偶数在这个稀疏图上接出需要的链。下文是纸面推导，未作 Lean 核验。

## 1. 给定真实素数端点后的最大差值

固定 $0<\alpha<1/2$，写 $z=M^\alpha$，$H=M/z$，$L=\log X$，$M\in[X,2X]$ 为偶数。记

$$
\begin{aligned}
\mathcal R_M&=\{q\in [M/2,M)\cap\mathbb N:M-q\in\mathbb P,\ P^-(q)\ge z\},\\
F_{\mathcal A}(d)&=\#\{q\in\mathcal A:d\mid q\},\qquad
P(\mathcal A)=\#(\mathcal A\cap\mathbb P),\\
\Delta_M^*(D)&=\max_{\substack{\mathcal A,\mathcal B\subseteq\mathcal R_M\\
 F_{\mathcal A}(d)=F_{\mathcal B}(d)\ (1\le d\le D)}}
 |P(\mathcal A)-P(\mathcal B)|.
\end{aligned}
$$

$P^-$ 表示最小素因子。$P(\mathcal R_M)$ 正是无序素数分拆数 $G(M)$。仍用 $U_M=(M/\varphi(M))M/\log^2 M\asymp\mathfrak S(M)X/L^2$。

**结论。** 对固定的 $A,R>0$，除至多 $O_{\alpha,A,R}(XL^{-R})$ 个偶数外，同时有

$$
\boxed{\displaystyle
\Delta_M^*((1-\eta)H)\asymp_{\alpha,A,R}\eta^2 U_M/L
\qquad (L^{-A}\le\eta\le1/2).}
\tag{1}
$$

若 $k=\lceil1/\alpha\rceil-1$，$\gamma=1-1/k$，还同时有

$$
\boxed{\displaystyle
\Delta_M^*(D)\asymp_{\alpha,R} U_M/L
\qquad (M^\gamma\le D\le H/2).}
\tag{2}
$$

两处下界的两批数均可取为不相交，一侧全为两个不同素数的乘积。$G(M)$ 的定义涉及**整份** $\mathcal R_M$，本篇比较的是从中取出的两批数据。

## 2. 区间位置和容量

沿用[端点过渡篇第 3 节](DIVISOR-ENDPOINT.md)的位置。令 $T=\sqrt{3M/4}$，$g=6/5$，$R_j=Tg^j$，$S_j=Tg^{-j}$，$J$ 为满足 $R_J\le27H/40$ 的最大下标。则 $R_J>9H/16$，$S_J\ge10z/9$。每条臂从外到内取如下各段的素数，

$$
E,\ B,\ R_J,\ S_J,\ R_{J-1},\ S_{J-1},\ldots,R_1,S_1,R_0.
$$

其中

$$
E=((1-\eta/2)H,(1-\eta/3)H),\qquad
B=((1+\eta/12)z,(1+\eta/6)z).
$$

$R_j,S_j$ 代表 $(R_j,1.01R_j)$ 和 $(S_j,1.01S_j)$。**每个区间按实数中点分成两段**，一段给左臂，一段给右臂，两个 $R_0$ 层再相连。中点可舍去。这种分法让两臂都满足度数引理的区间条件。

如原几何计算所示，所有层两两不交，顶点都大于 $z$。相邻两层的乘积在 $[M/2,M)$，且 $E,B$ 两层的最大乘积至多 $(1-\eta/6)M$，其他各段离 $M$ 至少固定比例。最外层 $E$ 全在 $D=(1-\eta)H$ 以上。各层长度均至少为自身尺度的固定对数负幂，所有相邻两层长度的乘积至少为 $c_0\eta^2M$，其中 $c_0>0$ 为绝对常数。层数为 $O_\alpha(L)$。

## 3. 删去合数端点后，仍能取出足够多的链

令 $\rho=\mathfrak S(M)$。只在 $M-ab$ 为素数时连接相邻层顶点 $a,b$。由唯一分解和各层互不相交，一个整数最多对应一条边。故[分配篇式 (1)](REFLECTED-FACTOR-FLOWS.md)中可取全部 $\tau_e=1$。取 $P=10$，在平均度数引理给出的同一批好 $M$ 上，分配篇式 (2)–(3) 提供各相邻段的质量，逐点相对误差 $O(L^{-10})$，且

$$
\max_{e,a,b}g_e(a,b)\ll \frac{L^3}{\rho \eta^2 M}.
$$

长度为 $O(L)$，故取 $K=\lfloor c_1\rho\eta^2 M/L^3\rfloor$，$c_1$ 足够小，由分配篇第 3 节得到 $K$ 条互不共边的完整路径。这里没有要求每个顶点都连接很多指定邻点，也没有把度数均值当成逐点度数下界。

从左向右按段编号，奇数段放入 $\mathcal B$，偶数段放入 $\mathcal A$。共有 $4J+5$ 段，所以 $\mathcal B$ 多 $K$ 个半素数。在 $\mathcal A$ 中添入 $K$ 个不同的素数补数 $q$，仍要求 $M-q$ 为素数。由[度数篇第 5 节](REFLECTED-PRIME-DEGREES.md)，同一个 $M$ 上有 $\gg U_M$ 个可用的真分拆，足够补齐。

现在 $d=1$ 的计数相等。对素数 $d\le D$，新增素数和最外层均不可见，其余每个内部顶点的左右度数相等且段的颜色相反。对合数 $1<d\le D$，所有计数都为零，因为半素数自身至少为 $M/2>D$。所以两组都在 $\mathcal R_M$ 内，所有小模数的整除总数完全相同，而素数个数相差 $K$。

## 4. 上界及统一性

[端点过渡篇式 (2)](DIVISOR-ENDPOINT.md)对真实端点给出了误差 $O(\eta^2 U_M/L+\sqrt M/L)$ 的线性估计。两组有相同输入，减去同一估计量，$\sqrt M/L$ 在本范围内可吸收。这证明 (1) 的上界。取 $\eta=1/2$ 得到 (2) 的下界，因 $D$ 下降时 $\Delta_M^*$ 不减。再用[总数篇式 (1)](DIVISOR-TOTALS.md)在指数 $\gamma$ 的上界即得 (2)。此处 (2) 只用了固定宽度，常数和例外数可独立于参数 $A$。

平均度数引理在所有允许区间上一致。对一个好 $M$，可为任意 $\eta$ 分别取一次路径，无需同一组路径服务于全部宽度。若要把 $\log X$ 与 $\log M$ 互换，可在度数引理和端点过渡上界中先将允许的对数指数放大 1。
