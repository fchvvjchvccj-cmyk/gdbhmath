# 给定逐项观测精度，下一项分拆数的最优预测误差

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-p)　·　[16　带噪预测与覆盖数](../INDEX.md#t16)

2026-12-16 · [数学资产库](../MATH-ASSETS.md) · [基础预测界](INCREMENT-PREDICTION.md) · [筛选上界](PREDICTION-SCREEN.md) · [信息下界](NOISY-PREDICTION-LOWER.md) · [整段模拟](COUPLING-SCALES.md)

**结论。** 在共享随机余数模型里，读完 $2k$ 项后，预测接下来第一个偶数位置的值。若每项允许 $1/(10^4k)$ 的任意误差，最优平均绝对误差的量级为 $1/(k\log\log k)$。若误差小到 $k^{-1-\delta}$，$\delta>0$ 固定，最优量级变成 $1/(k\log k)$。下面给出中间精度的同阶上下界和转给整数样本时的范围。均为纸面推导，待独立复核，未作 Lean 核验。

## 1. 隐藏什么，预测什么

各素数处独立取均匀余数 $r_p\bmod p$，全部位置共用。按[增量过程篇](GOLDBACH-INCREMENT-PROCESS.md)记

$$
C_2=\prod_{p>2}\left(1-\frac1{(p-1)^2}\right),\qquad
w_p=\log(1+1/(p-2)),\qquad
G_j=2C_2\mathbf1_{2\mid r+j}\exp\left(\sum_{p>2,\ p\mid r+j}w_p\right).
$$

这里 $p\mid r+j$ 指 $r_p+j\equiv0\bmod p$。令 $j_0\in\{1,2\}$ 使 $2\mid r+j_0$，有效位置为 $j_0+2i$。目标 $j_*=j_0+2k$。整数版本把 $r$ 换成 $n$ 来确定 $j_0,j_*$。两个版本都对原始样本确定的那个位置计分。

给定 $k\to\infty$、$0\le b\le\infty$，用自然对数，写

$$
u=\log k,\qquad \ell=\log u,\qquad
\tau=\frac{e^{-b}}{10^4 k},\qquad m=\ell+\min(b,u),\qquad z_*=\frac{k m}{u}.
$$

$b=\infty$ 时 $\tau=0$。预测者只知道参数、抽样规则和按顺序读到的 $x_1,\ldots,x_{2k}$，不知道余数和整数起点。给定原始列 $V$，允许误差满足 $|x_j-V_j|\le\tau$ 几乎处处，可以依赖隐藏样本和辅助随机性。预测者的私有随机性独立。定义

$$
\mathcal E_s(V;k,b)=
\inf_{\widehat g}\sup_{\text{允许的观测机制}}
\mathbb E|\widehat g(x)-V_{j_*}|^s,\qquad s=1,2.
$$

其中 $s=2$ 是均方误差。上界同样适用于精度更高或误差独立的观测，下界针对上述最坏观测机制。

## 2. 随机余数模型的量级

一致于 $b$ 有

$$
\boxed{\qquad
\mathcal E_s(G;k,b)\asymp\frac1{z_*^s u}
=\frac{u^{s-1}}{k^s m^s},\qquad s=1,2.
\qquad}
\tag{1}
$$

更具体地，存在同一确定性规则达到这两个上界。反向存在一个允许的观测机制，使每个预测者都满足

$$
\Pr\left(|\widehat g(x)-G_{j_*}|\ge c/z_*\right)\ge c'/u.
\tag{2}
$$

| 观测误差上限 | 最优平均绝对误差的量级 | 最优均方误差的量级 |
|---|---|---|
| $1/(10^4k)$ 或再除以 $(\log k)^a$，$a>0$ 固定 | $1/(k\ell)$ | $u/(k^2\ell^2)$ |
| $e^{-\sqrt u}/(10^4 k)$ | $1/(k\sqrt u)$ | $1/k^2$ |
| $k^{-1-\delta}$，$\delta>0$ 固定，或精确值 | $1/(ku)$ | $1/(k^2u)$ |

**上界。** [小素数恢复](PRIME-RESIDUE-RECOVERY.md)先给出 $p\le c k\ell/u$ 的全部余数。精度提高后，[素数权重检验](PRIME-WEIGHT-TESTS.md)只查还会在目标位置命中的类。[漏检代价篇](PREDICTION-SCREEN.md)把误差按 $p$ 的贡献计入一阶和二阶矩，余下的大素数按[基础预测篇第 2 节](INCREMENT-PREDICTION.md)截断。

**下界。** 当 $b$ 至少为 $u$ 的某个固定正比例时，$z_*\asymp k$。[基础预测篇第 4 节](INCREMENT-PREDICTION.md)给出过去完整命中表后，仍有条件概率合计 $\asymp1/u$ 的新命中，能把下一项分开至少 $c/k$。这里取无扰动观测。较粗精度下，[素数分组篇](BAND-ENTROPY.md)和[信息下界篇](NOISY-PREDICTION-LOWER.md)改看 $p\asymp z_*$，利用可容许的舍入证明 (2)。把 (2) 乘以 $(c/z_*)^s$ 得 (1) 的下界。

因此高精度下只读数值与读完整命中表对这项预测具有相同的误差量级。这不蕴含两种资料能相互恢复。

**通用的素数估计。** 本专题所用的素数定理可从[素数傅里叶模型第 2 节](PRIME-FOURIER-MODEL.md)所引定理取模数 1 得出。去掉素数幂的 $O(\sqrt t\log^2 t)$ 贡献，再作分部求和，得 $\sum_{p\le t}\log p\sim t$ 和 $\pi(t)\sim t/\log t$。因此在一段 $(t,2t]$ 上有 $\sum 1/p\asymp1/\log t$。需要精确倒数和常数的地方使用 [Mertens 乘积公式](https://dms.umontreal.ca/~andrew/Courses/Chapter2.pdf#page=16)，取对数时二次及以上项在 $p>t$ 的总和为 $O(1/t)$。

## 3. 哪些结论能转回真实分拆数

沿用[增量过程篇第 2、4 节](GOLDBACH-INCREMENT-PROCESS.md)。设 $L=\log X$，$R=\lfloor\exp(\lambda\sqrt L)\rfloor^{1/1000}$，$\lambda$ 取该篇允许的常数。$n$ 均匀取自 $J\cap\mathbb Z$，$J\subseteq(X/2,X]$，长 $H\ge X/R$。下表任取一列，观测和目标使用同一列。

| $V_j$ | 定义 |
|---|---|
| $\mathfrak S(n+j)$ | 用 $n$ 的余数代入 $G_j$ |
| $1+\Delta T(n+j)/n$ | $T(N)=\sum_{a,b\ge1,\ a+b\le N}(\Lambda(a)-1)(\Lambda(b)-1)$，$\Delta T(N)=T(N)-T(N-1)$ |
| $\mathcal R(n+j)/\mathcal I(n+j)$ | $\mathcal R(t)$ 为有序素数分拆数，$\mathcal I(t)=\int_2^{t-2}dx/(\log x\log(t-x))$ |

- **上界**对 $k\le L^A$、固定 $A>0$ 及所有 $b$ 成立。大素数检验一次只用少数指定位置，详见[漏检代价篇](PREDICTION-SCREEN.md)。
- **上下同阶**要求固定 $B>0$、$\tau\ge L^{-B}$ 以及 $k\le c_B L/m$，其中 $c_B>0$ 充分小。此范围内 (1)、(2) 可将 $G$ 换成 $V$，系数可依赖 $B$。真实素数列沿用含 Siegel 定理的估计，起算点非有效。

**下界转移的误差预算。** 用[耦合尺度篇式 (2)](COUPLING-SCALES.md)将 $1,\ldots,2k+2$ 的模型与整数列耦合。除去概率 $O_B(k^{-3/2})$ 后两列奇偶相同且每项相差至多 $\epsilon=\tau/8$。这里 $\epsilon z_*\le(\ell+1)/(8\cdot10^4u)=o(1)$。

在模型上用半径 $\tau/2$ 的下界机制，$b$ 只增大 $\log 2$，$z_*$ 仍同阶。给定整数样本，按上述条件分布抽出模型。若耦合成功就展示模型受扰后的过去，失败则展示原整数数据。这是合法观测，因为 $\epsilon+\tau/2\le\tau$。在成功事件两边预测输入相同，目标相差至多 $\epsilon=o(1/z_*)$。由 (2) 扣去 $O_B(k^{-3/2})=o(1/u)$ 即得所需下界。对任一固定预测者，允许噪声依赖整数起点时，也可在每个起点分别选定至少达到条件平均失败概率一半的一组允许观测。

**边界。** 精确的整数数据可能携带额外的离散信息，这个转移没有给出它的预测下界。整段同时拟合关心另一个事件，见[耦合尺度篇](COUPLING-SCALES.md)。所有真实分拆结论都取起点平均，不能推出逐偶数的正下界。
