# 按对数平方的间距抽取终点，每个终点只检查一个频段

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-t)　·　[20　抽样、频谱与有符号能量](../INDEX.md#t20)

2026-12-15 · [数学资产库](../MATH-ASSETS.md) · [局部平均的精确修正](TRIANGLE-MEANS.md) · [抽样尺度的反例](SAMPLING-LIMITS.md) · [只用素数的余弦公式](TRIANGLE-SPECTRUM.md)

**可直接用的判据。** 记 $R(x)=\log^2(2x)$。对中心化素数对数权，在黎曼猜想（RH）下，要把每个 $T(n)$ 控制到 $O(nR(n))$，只需在
$N=\lfloor k\log^2(2k)\rfloor$ 这些终点上，各估计一个确定的交替余弦和。每个和只用前 $O(N/R(N))$ 项。第 4 节给出只含素数的完整公式。

这里同时减少了需要检验的终点和频率。仍需证明这些被选中的和有足够抵消。本文为纸面归约，未作 Lean 核验。

## 1. 非负权给出单向变化界

取正整数上的实列 $u_n=w_n-1$，假设 $w_n\ge0$ 且 $\sum_{a\le x}w_a\ll x$。记
$P(t)=\sum_{a=1}^t u_a$，$T(n)=\sum_{a,b\ge1,\ a+b\le n}u_a u_b$。直接作差得

$$
T(n)-T(n-1)=
\sum_{a=1}^{n-1}w_aw_{n-a}-2\sum_{a=1}^{n-1}w_a+(n-1)\ge-Cn .
\tag{1}
$$

所以 $1\le a\le b\le3n$ 时 $T(b)\ge T(a)-3Cn(b-a)$。另外 $|T(n)|\ll n^2$，因为 $\sum_{a\le n}|u_a|\ll n$。

设无限抽样集 $\Gamma=\{N_1<N_2<\cdots\}$ 满足

$$
N_{i+1}-N_i\ll R(N_i).
\tag{2}
$$

例如 $N_i=\lfloor i\log^2(2i)\rfloor$ 去掉有限初项即可，间距由实函数的导数估计，且 $[X,2X]$ 中只有 $O(X/R(X))$ 个样本。若在 $\Gamma$ 上已知 $|T(N)|\ll NR(N)$，用右边的样本控制正值、左边的样本控制负值，便对所有 $n$ 得到 $|T(n)|\ll nR(n)$。这里只用了 (1)，没有假定每次跳升也只有 $O(n)$。

## 2. 抽样点上还可以只看平均

对每个充分大的 $N\in\Gamma$，给定非负权 $p_N(t)$，支撑在 $|t|<N$，总和为 1，且有一致常数使

$$
\sum_t |t|p_N(t)\ll R(N).
\tag{3}
$$

记 $M(N)=\sum_t p_N(t)T(N+t)$。则

$$
\boxed{\displaystyle
|T(n)|\ll nR(n)\ \text{对所有 }n
\quad\Longleftrightarrow\quad
|M(N)|\ll NR(N)\ \text{对所有充分大的 }N\in\Gamma .}
\tag{4}
$$

正向由非负性和 $N+t<2N$ 得到。反向若权只在 $|t|\le C'R(N)$ 上非零，只需在目标左右略远处各取一个样本，让平均区间完全位于所需的一侧。以下证明也处理有长尾的权。

令 $M_*(x)=\max_{1\le k\le x}|T(k)|$。选一个足够大的固定数 $B$。若 $T(n)\ge0$，取不小于 $n+BR(n)$ 的第一个样本 $N$。由 (2)，$N-n=O_B(R(n))$，且充分大时 $2N<3n$。对 $N+t\ge n$ 由 (1) 得
$T(N+t)\ge T(n)-3Cn(N+t-n)$。其余点总权 $\delta$ 由 (3) 至多为 $C'/B$，这些点的函数值至少为 $-M_*(3n)$。因此

$$
M(N)\ge(1-\delta)T(n)-O_B(nR(n))-\delta M_*(3n).
$$

若 $T(n)<0$，取不超过 $n-BR(n)$ 的最后一个样本，反向使用 (1) 得同样的绝对值结论。固定 $B$ 使 $\delta/(1-\delta)\le\eta<1/9$。由假定的样本界，吸收有限初段后得到

$$
M_*(x)\le C_B xR(x)+\eta M_*(3x).
$$

迭代 $k$ 次，余项至多为 $O((9\eta)^kx^2)$，趋于零。其余项由 $\sum_{j\ge0}(3\eta)^j(1+j)^2<\infty$ 控制，证得 (4)。这一步允许样本的平均用到尚未估计的较大终点。

## 3. 一个频率严格截断的正权平均

本节只在上述假设外加入前缀均方界

$$
\sum_{t=1}^X|P(t)|^2\ll X^2 .
\tag{5}
$$

设 $m=N-1$，$q=2m+1$，$\theta_j=(2j-1)\pi/q$。用[局部平均篇](TRIANGLE-MEANS.md)的记号

$$
s_j(N)=(-1)^{j-1}\frac{2}{q\sin(\theta_j/2)}
\left|\sum_{a=1}^m u_a\cos((a-\tfrac12)\theta_j)\right|^2.
$$

对 $1\le K\le q/4$ 取 $H=q/K$，在整数 $|t|\le m$ 上定义

$$
B_K(t)=\sum_{a=0}^{K-1}e^{2\pi iat/q},\quad
p(t)=Z^{-1}\cos(\pi t/q)|B_K(t)|^4,\qquad
Z=\sum_{|t|\le m}\cos(\pi t/q)|B_K(t)|^4 .
$$

因 $|t|<q/2$，所有权非负，且 $p(-t)=p(t)$。有

$$
p(t)\ll H^{-1}(1+|t|/H)^{-4},\qquad
\sum_{t=1}^m t|p(t)-p(t+1)|\ll1,\qquad p(m+1)=0 .
\tag{6}
$$

**验证。** 将 $t$ 暂看作实数。几何级数及其正弦表达式给出
$|B_K(t)|\ll K/(1+|t|/H)$，且 $|t|\le H/8$ 时 $|B_K(t)|\gg K$。故 $Z\asymp HK^4$。在 $|t|\le H$ 上直接对和式求导有 $|B'_K(t)|\ll K/H$。在 $H<|t|\le q/2$ 上对
$e^{\pi i(K-1)t/q}\sin(\pi Kt/q)/\sin(\pi t/q)$ 求导，得到
$|B'_K(t)|\ll K/|t|+q/t^2\ll K/|t|$。于是延拓后的权满足
$|p'(t)|\ll H^{-2}(1+|t|/H)^{-4}$。逐格积分即得第二式，末格只需积分到 $q/2=m+1/2$，那里余弦因子为零。

由 (6)，$\sum_t|t|p(t)\ll H$。另一方面，对整数 $d$ 记

$$
C_K(d)=\sum_{r\in\mathbb Z}(K-|r|)_+(K-|d-r|)_+,\qquad
W_j=\frac{q}{2Z}\big(C_K(j-1)+C_K(j)\big).
$$

则有

$$
\boxed{\displaystyle
\sum_{|t|\le m}p(t)T(N+t)
=\sum_{j=1}^{2K-1}W_j s_j(N)+O(N),\qquad 0\le W_j\le1 .}
\tag{7}
$$

**频率为何到此为止。** $|B_K(t)|^4$ 在整数频率 $d$ 上的展开系数正是 $C_K(d)$，只在 $|d|\le2K-2$ 非零。把 $\cos(\pi t/q)\cos(t\theta_j)$ 写成频率 $j-1$ 和 $j$ 的余弦平均，再对连续 $q$ 个整数求和，便得 $\sum_t p(t)\cos(t\theta_j)=W_j$。因 $j\le m$ 且 $K\le q/4$，没有高频折回。非负系数公式给下界，概率权的余弦平均给上界。由[局部平均篇式 (2) 至 (4)](TRIANGLE-MEANS.md)和 (5)、(6) 即得 (7)。

取 $K=\lfloor q/R(N)\rfloor$，则 $R(N)\le H\le2R(N)$ 对充分大的 $N$ 成立。结合 (4)、(7)，**只需在每个样本点估计一次** $\sum_{j=1}^{2K-1}W_j s_j(N)$。这条带权版只用 (1) 所需的非负性和总质量界、(5) 的前缀均方界，无需逐窗方差假设。

## 4. 去掉频率权重，写成只含素数的判据

若再有对所有 $1\le h\le X$ 的逐窗界
$\sum_{t=1}^X|P(t)-P(t-h)|^2\ll hX\log^2(2X/h)$，则由[局部平均篇式 (7)](TRIANGLE-MEANS.md)，取

$$
J_N=\lfloor m/R(N)\rfloor,\qquad H_N=\lfloor m/J_N\rfloor
$$

得到 $\sum_{j=1}^{J_N}s_j(N)=M_{H_N}(N)+O(NR(N))$，其中 $M_{H_N}$ 采用权重 $(H_N-|t|)_+/H_N^2$。因 $H_N\asymp R(N)$，(4) 适用。故也可以把 (7) 中的加权频率和换成前 $J_N$ 项之和。

现在取 $u_n=(\log n)\mathbf1_{\mathbb P}(n)-1$。正权总量由切比雪夫界控制。RH 下，[Goldston–Suriajaya 式 (16)、(17)](https://arxiv.org/pdf/2110.14250#page=3) 及[换权篇第 3 节](PRIME-POWER-WINDOWS.md)给出所需的前缀均方和逐窗界。[换权篇式 (2)](PRIME-POWER-WINDOWS.md)又使两种中心三角和只差 $O(N)$。

令 $A_N=\exp((\log m)^{2/3})$。由[交替余弦篇式 (8)](TRIANGLE-SPECTRUM.md)按二次幂加总，再用[换权篇式 (10)](PRIME-POWER-WINDOWS.md)，$j\le A_N$ 的绝对质量至多 $O(m\log^3(2A_N)+N)=O(NR(N))$。记

$$
C_j(N)=\sum_{p\le m,\ p\in\mathbb P}(\log p)\cos((p-\tfrac12)\theta_j)
-\frac{(-1)^{j-1}}2\cot(\theta_j/2).
$$

第二项恰好扣掉常数列在这一频率上的余弦和。因此在 RH 下，对所有 $n$ 证明中心化冯·曼戈尔特权的 $T(n)\ll n\log^2(2n)$，等价于对所有充分大的 $N\in\Gamma$ 证明

$$
\boxed{\displaystyle
\left|\frac2q\sum_{A_N<j\le J_N}
\frac{(-1)^{j-1}|C_j(N)|^2}{\sin(\theta_j/2)}\right|
\ll NR(N).}
\tag{8}
$$

例如只取 $N=\lfloor k\log^2(2k)\rfloor$。每个样本只需控制整个指定频段的有符号和。与[原来的频率判据](TRIANGLE-SPECTRUM.md)相比，最高频率由约 $N/\log N$ 降至约 $N/\log^2 N$，终点也只需检查上述子列。这里没有估计实际计算复杂度。

**范围。** (8) 给出了仍待证明的算术命题。抽样尺度若继续放宽，[反例篇](SAMPLING-LIMITS.md)说明对一般满足上述统计界的序列会出现什么问题。即使 (8) 成立，从累加量推出逐点正表示仍需其他信息。
