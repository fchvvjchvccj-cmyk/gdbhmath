# 交替余弦和截到第几项，等于把三角和平均多远

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-t)　·　[20　抽样、频谱与有符号能量](../INDEX.md#t20)

2026-12-15 · [数学资产库](../MATH-ASSETS.md) · [交替余弦展开](TRIANGLE-SPECTRUM.md) · [反射窗](REFLECTED-WINDOWS.md) · [分频段估计的限度](BAND-CANCELLATION-TEST.md)

**用途。** 固定 $N$ 建立的余弦展开只看到前 $N-1$ 项。把三角和的终点从 $N$ 移到 $N+t$ 却要用到更多项。第 1 节给出两者之间的精确修正。它允许在同一组频率上研究许多不同半径的局部平均。

**结论。** 在前缀均方和逐窗方差两项假设下，前 $K$ 项交替和等于半径约 $N/K$ 的三角加权平均，误差为 $O(N\log^2(2K))$。因此，对每个 $N$ 给出 $O(N\log^2 N)$ 上界，与对每个 $N$ 的每一段连续频率给出同阶上界等价。若对每个倍频段再要求少一个对数，[分频段反例](BAND-CANCELLATION-TEST.md)说明这会额外排除一些序列。

全文为纸面推导，未作 Lean 核验。除第 4 节讨论真实素数时引用的估计外，均使用明确列出的序列条件。

## 1. 平移后的三角矩阵

取正整数上的实列 $u$，在非正整数处补零。写
$P(t)=\sum_{n=1}^t u_n$，$t\le0$ 时为零。固定 $N\ge2$，$m=N-1$，$q=2m+1$。记

$$
\begin{aligned}
T(n)&=\sum_{a,b\ge1,\ a+b\le n}u_a u_b,\qquad
\theta_j=(2j-1)\pi/q,\\
F_j&=\sum_{a=1}^m u_a\cos((a-\tfrac12)\theta_j),\qquad
s_j=(-1)^{j-1}b_j,\qquad b_j=\frac{2|F_j|^2}{q\sin(\theta_j/2)} .
\end{aligned}
$$

由[交替余弦篇式 (1)](TRIANGLE-SPECTRUM.md)，$\sum_{j=1}^m s_j=T(N)$。**本篇所有 $s_j$ 都用同一个 $N$ 定义**，右侧 $T(n)$ 则始终使用原来的整列 $u$。

对 $0\le r<m$、$1\le t\le m$ 定义

$$
Q_r=P(N+r)-P(N-1-r),\qquad
D_t=\sum_{r=0}^{t-1}P(t-r)Q_r,\qquad D_0=0 .
$$

则有精确恒等式

$$
\boxed{\displaystyle
2\sum_{j=1}^m s_j\cos(t\theta_j)
=T(N-t)+T(N+t)-2(D_t-D_{t-1}).}
\tag{1}
$$

**矩阵证明。** 在 $1\le a,b\le m$ 上取

$$
K_t(a,b)=\mathbf1_{a+b\le N-t}+\mathbf1_{a+b\le N+t}
-\mathbf1_{|a-b|\ge N-t}.
$$

固定 $j$，写 $c(a)=\cos((a-\tfrac12)\theta_j)$，
$C(k)=\sin(k\theta_j)/(2\sin(\theta_j/2))$。对 $0\le k\le m$，$C(k)=\sum_{a=1}^k c(a)$。另有 $C(-k)=-C(k)$ 和 $C(q-k)=C(k)$。令 $k=N-a$，则

$$
(K_tc)(a)=C(k-t)+C(k+t)
=2\cos(t\theta_j)\frac{(-1)^{j-1}}{2\sin(\theta_j/2)}c(a).
$$

看两个越界情形即可核对减号。若 $k-t<0$，需要扣去 $b\le a+t-N$ 的前缀。若 $k+t>m$，用 $C(q-k-t)$ 替代截断值 $C(m)$，需要扣去 $b\ge a+N-t$ 的尾段。两者正好组成 $|a-b|\ge N-t$。余弦向量正交且范数平方为 $q/4$，故二次型 $u_{[1,m]}^\mathsf T K_tu_{[1,m]}$ 等于 (1) 左端。

**补回原序列。** 在 $a+b\le N+t$ 中，$t\le m$ 保证两个下标不可能都超过 $m$。补回越界部分的代价是
$2\sum_{b=1}^t u_b(P(N+t-b)-P(m))$。还要补回减去的角部，其值为
$2\sum_{b=1}^t u_b(P(m)-P(N-t+b-1))$。合并得

$$
2\sum_{b=1}^t u_b Q_{t-b}=2(D_t-D_{t-1}).
$$

**端点检查。** $t=1$ 的修正量为 $2u_1u_N$。例如 $N=2$，左端只看到 $u_1^2$，而 $T(3)=u_1^2+2u_1u_2$。不扣这项就会把 $u_2$ 错带到左端。

## 2. 任意对称加权平均只需控制权重的差分

给实数 $h_0,\ldots,h_m$，令 $h_{m+1}=0$，
$W(\theta)=h_0+2\sum_{t=1}^m h_t\cos(t\theta)$。将 (1) 乘以 $h_t$ 后求和得

$$
\boxed{\displaystyle
\sum_{j=1}^m s_j W(\theta_j)
=\sum_{t=-m}^m h_{|t|}T(N+t)
-2\sum_{t=1}^m(h_t-h_{t+1})D_t .}
\tag{2}
$$

假设有前缀均方界

$$
\sum_{r=1}^{Y}|P(r)|^2\le C_0Y^2 \qquad(Y\ge1).
\tag{3}
$$

此时 $\sum_{r=0}^{t-1}|Q_r|^2\le 2\sum_{r=0}^{2N}|P(r)|^2$，因为两侧下标各自互异，且分处 $N$ 的两侧。由柯西不等式，$|D_t|\ll C_0Nt$。所以 (2) 的修正量至多为常数乘

$$
C_0 N\sum_{t=1}^m t|h_t-h_{t+1}|.
\tag{4}
$$

若 $h_t$ 非负、单调不增且 $h_0+2\sum_{t=1}^m h_t=1$，则最后的和恰为 $\sum_{t=1}^m h_t\le1/2$。此时误差为 $O(C_0N)$，与所选半径无关。这里没有使用 $P(N)$ 的单点上界。

**等权平均。** 对 $1\le H\le m$，取 $h_t=\mathbf1_{t\le H}/(2H+1)$。修正量只有 $2D_H/(2H+1)$ 一项，$W(\theta)=\sin((H+1/2)\theta)/((2H+1)\sin(\theta/2))$。

**三角加权平均。** 对整数 $1\le H\le N$，取 $h_t=(H-t)_+/H^2$。记

$$
\begin{aligned}
\Phi_H(\theta)&=\left(\frac{\sin(H\theta/2)}{H\sin(\theta/2)}\right)^2,\qquad
S_H(N)=\sum_{j=1}^m s_j\Phi_H(\theta_j),\\
M_H(N)&=\frac1{H^2}\sum_{|t|<H}(H-|t|)T(N+t).
\end{aligned}
$$

长为 $H$ 的几何级数取模平方即得 $W=\Phi_H$。由 (2)，

$$
S_H(N)=M_H(N)-\frac{2}{H^2}\sum_{t=1}^{H-1}D_t
=M_H(N)+O(C_0N).
\tag{5}
$$

$H=1$ 时两边都等于 $T(N)$。加倍时
$\Phi_H-\Phi_{2H}=\Phi_H\sin^2(H\theta/2)\ge0$。这个差分可用来比较相邻尺度中交替符号的作用。

## 3. 把锐截断换成三角加权平均

除 (3) 外，再假设在本次输入上有倍频段界

$$
B_K=\sum_{K\le j<2K,\ j\le m} b_j
\le C_1m\log^2(2K)\qquad(K=1,2,4,\ldots,\ K\le m).
\tag{6}
$$

对任意整数 $1\le J\le m$，取 $H=\lfloor m/J\rfloor$。有

$$
\boxed{\displaystyle
\sum_{j=1}^J s_j=M_H(N)+
O\bigl(C_0N+C_1m\log^2(2J)\bigr).}
\tag{7}
$$

**证明。** 由 $\Phi_H$ 的余弦展开，$0\le1-\Phi_H(\theta)\ll H^2\theta^2$。又对 $0<\theta\le\pi$ 有 $\Phi_H(\theta)\ll(H\theta)^{-2}$。结合 $H\asymp m/J$ 和 $\theta_j\asymp j/m$，得到

$$
|\mathbf1_{j\le J}-\Phi_H(\theta_j)|
\ll\begin{cases}
(j/J)^2&j\le J,\\
(J/j)^2&j>J .
\end{cases}
$$

按 $K=2^k$ 分段。含 $J$ 的段用 (6)，其余段到该段每远一层，系数按 $4^{-1}$ 衰减。由 $\sum_{\ell\ge0}4^{-\ell}(\log(2J)+\ell)^2\ll\log^2(2J)$ 得 $\left|\sum_{j\le J}s_j-S_H(N)\right|\ll C_1m\log^2(2J)$，再用 (5)。

**量词。** 若 (3)、(6) 对每个 $N$ 有统一常数，则

$$
\boxed{\displaystyle
|T(N)|\ll N\log^2(2N)\ \text{对所有 }N
\quad\Longleftrightarrow\quad
\max_{1\le a\le b\le m}\left|\sum_{j=a}^{b}s_j\right|
\ll N\log^2(2N)\ \text{对所有 }N .}
\tag{8}
$$

正向用 (7) 控制每个前缀，再将两个前缀相减。平均涉及的终点小于 $2N$。反向取整个频段。单独一个 $T(N)$ 很小，不能保证其邻域平均也小。

## 4. 对真实权能用到哪里

若取 $u_n=\Lambda(n)-1$，在黎曼猜想（RH）下，[Goldston–Suriajaya 式 (16)](https://arxiv.org/pdf/2110.14250#page=3) 给出 (3)。[式 (17)](https://arxiv.org/pdf/2110.14250#page=4) 给出逐窗方差，经[交替余弦篇第 4 节](TRIANGLE-SPECTRUM.md)得到 (6)。所以 (7) 和 (8) 在 RH 下可用，无须先假设对关联上界。由[高次幂篇式 (2)、(10)](PRIME-POWER-WINDOWS.md)，只用素数对数权减 1 时，两侧换权各付 $O(N)$。

**怎样复用给替代权。** 对任意实列，(3) 加上下列内部窗估计也足以推出 (6)，

$$
E_h(u;X)=\frac1h\sum_{t=1}^X|P(t)-P(t-h)|^2\ll X\log^2(2X/h)
\qquad(1\le h\le X).
\tag{9}
$$

因为交替余弦篇式 (6) 所需的前向差分只需在 $hE_h(u;X)$ 中保留右端点 $h,\ldots,X$。这里的额外信息是每个频段的绝对质量。对符号抵消的上界仍须另证。

**一个容易混淆的加强。** (8) 控制单个连续区间的最大值。把不同区间的绝对值先取出再相加，可能多出一个对数。[分频段反例](BAND-CANCELLATION-TEST.md)给出同一条无限序列上的差距。
