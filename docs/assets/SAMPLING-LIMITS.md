# 为什么抽样间距和平均半径不能任意超过对数平方

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-s)　·　[20　抽样、频谱与有符号能量](../INDEX.md#t20)

2026-12-15 · [数学资产库](../MATH-ASSETS.md) · [抽样判据](TRIANGLE-SAMPLING.md) · [成对零和块](PAIRED-SCALE-BLOCKS.md) · [余弦和与局部平均](TRIANGLE-MEANS.md)

**结论。** 在非负权、前缀均方和逐窗方差界允许的一般模型中，若要从抽样点上的三角和界推出所有终点的相同上界，间距 $O(\log^2 N)$ 既充分又必要。即使检查全部终点，把平均半径统一增大到 $\log^2 N$ 的一个趋于无穷的倍数，也可能漏掉超界值。

这里的必要性针对**对该类序列通用**的判据。构造使用奇合数，不能限制利用真实素数的额外结构时可以达到的间距。本文为纸面证明，未作 Lean 核验。

## 1. 定理，两个限制可以用同一个例子检验

令 $R(x)=\log^2(2x)$，给定无限递增的整数抽样集 $\Gamma=\{N_1<N_2<\cdots\}$ 以及实函数 $G$，假设

$$
\limsup_{i\to\infty}\frac{N_{i+1}-N_i}{R(N_i)}=\infty,\qquad
1\le G(n)\le n,\qquad \frac{G(n)}{R(n)}\longrightarrow\infty .
\tag{1}
$$

不要求 $G$ 单调。存在固定奇合数集 $\mathcal A$，令
$v_n=(\log n)\mathbf1_{\mathcal A}(n)-1$，
$P(t)=\sum_{n=1}^t v_n$，$t\le0$ 时为零，
$T(n)=\sum_{a,b\ge1,\ a+b\le n}v_a v_b$。则

$$
\begin{aligned}
|P(X)|&\ll X^{1/8},\\
\sum_{t=1}^X|P(t)-P(t-h)|^2&\ll hX\log^2(2X/h)\qquad(1\le h\le X),\\
\limsup_{n\to\infty}\frac{T(n)}{nR(n)}&=\infty .
\end{aligned}
\tag{2}
$$

同时每个固定模数 $d$ 的互素类加权总量为 $X/\varphi(d)+O_d(X^{1/8})$，而

$$
\boxed{\displaystyle
|T(n)|\ll n\log(2n)\qquad(n\in\Gamma).}
\tag{3}
$$

还有更强的性质。对实数 $H\ge1$，任取支撑在 $|t|<n$ 的权，满足

$$
|p(t)|\le \frac{C}{H}(1+|t|/H)^{-2}.
\tag{4}
$$

以下两个范围内都一致有

$$
\boxed{\displaystyle
\sum_{|t|<n}|p(t)T(n+t)|\ll_C n R(n).}
\tag{5}
$$

- 若 $n\in\Gamma$，允许全部 $H\ge1$。
- 若 $n$ 任意，允许全部 $H\ge G(n)/2$。

因此在样本点上连同所有半径的局部平均一起检查，仍无法补回遗漏的峰值。若只研究第二条而没有指定 $\Gamma$，可以任取一组满足 (1) 的稀疏抽样点。

## 2. 在抽样空隙中选择中心

取相邻样本的中点并向下取整。由 (1) 可沿子列选出整数 $Y_\ell\to\infty$，依次至少增长八倍，且

$$
D_\ell=\min(Y_\ell/8,\operatorname{dist}(Y_\ell,\Gamma)),\qquad
D_\ell/R(Y_\ell)\to\infty .
$$

确实，若样本间距不超过左端点，中心与左端点的对数同阶。若间距更大，中心到最近样本的距离已经与中心同阶。丢弃有限初项后，两种情形都满足要求。

写 $Y=Y_\ell$，设
$G_\ell^*=\inf_{n\ge Y/3}G(n)$，下确界只取整数 $n$。由 $G(n)/R(n)\to\infty$ 且 $R$ 递增，$G_\ell^*/R(Y)\to\infty$。取所有处于下列区间的二次幂 $h$ 组成 $\mathcal H_\ell$，

$$
1024 R(Y)\le h\le
\min\{Y^{1/8},D_\ell/8,G_\ell^*/8\}.
\tag{6}
$$

于是 $\#\mathcal H_\ell\to\infty$，即使 (1) 中的比值只沿极稀疏的子列缓慢增大，这一点仍成立。记最大尺度为 $h_\ell^*$。

## 3. 在每个中心附近叠加同号贡献

使用[成对零和块第 2 至 5 节](PAIRED-SCALE-BLOCKS.md)的图样、共同随机符号和取整步骤。为明确这里改动的参数，写

$$
A_\ell=\frac12 YR(Y),\qquad
B_{\ell,h}=\lfloor YR(Y)/h^2\rfloor,\qquad
c_{\ell,h}=A_\ell/(B_{\ell,h}h^2).
$$

每个 $h$ 在 $(3Y/8,7Y/16]$ 中放 $B_{\ell,h}$ 个长 $2h$ 的左块，并在 $a\mapsto Y-a$ 下放反向的右块。所有指定贡献取正号。复用原证明需要以下核对。

1. $h\le Y^{1/8}$ 保证 $|c_{\ell,h}|\le1$。每侧总长度至多 $2YR(Y)\sum_{h\in\mathcal H_\ell}1/h\le Y/256$，端点取整后仍能放下。各代互不相交。反射只用到 $Y$ 是整数。
2. 单块的前缀高度至多 $h$。任意窗长 $s$ 下，每代的单窗能量仍至多为
   $C YR(Y)\sum_{h\in\mathcal H_\ell}\min(s/h,h/s)\ll YR(Y)\min(1,Y^{1/8}/s)$。这里按二次幂求和即可。合并各代并在 $s=\sqrt X$ 分开估计，得到 (2) 的逐窗界。
3. 每一对块共用一个随机符号。翻转对 $T(n)$ 的影响仍为 $O(n^{1/4})$，得同样的可求和尾概率。一次固定全部符号后，误差为 $O(n)$。再用[奇合数取整引理](ODD-LOG-WEIGHTS.md)，误差为 $O(n\log(2n))$，并得到 (2) 的前缀和方差结论及固定模数分布。

因此有一份固定的输入使

$$
T(n)=\sum_\ell A_\ell\sum_{h\in\mathcal H_\ell}\Psi_h(n-Y_\ell)
+O(n\log(2n)),
\tag{7}
$$

其中 $\Psi_h(0)=1$，$|\Psi_h|\le2$，$|t|\ge2h$ 时 $\Psi_h(t)=0$。在 $n=Y_\ell$，主项为 $A_\ell\#\mathcal H_\ell$，所以 (2) 的无界比值成立。在 $n\in\Gamma$，因 $2h_\ell^*\le D_\ell/4$，所有主项都消失，得到 (3)。

## 4. 为什么任意更宽的平均也会漏掉峰值

(4) 保证权的绝对值总和为 $O(C)$。式 (7) 中的误差在 (5) 左端只贡献 $O_C(n\log(2n))$。每个尺度的函数 $\Psi_h$ 至多在 $4h$ 个位置非零。对同一中心先加总各尺度的绝对质量，用 $\sum_{h\in\mathcal H_\ell}h\le2h_\ell^*$ 得到上界 $O(A_\ell h_\ell^*)$。

若这一个中心的主项在 $[1,2n-1]$ 上非零，则 $Y_\ell\le3n$，因为 $2h_\ell^*\le Y_\ell/32$。分两种情形。

- **平均半径足够大。** 若 $H\ge G(n)/2$，则 $n\ge Y_\ell/3$ 给出 $H\ge G_\ell^*/2\ge4h_\ell^*$。用 $\max|p|\le C/H$，这一中心至多贡献 $O_C(A_\ell)$。
- **终点是抽样点。** 若 $n\in\Gamma$，则中心的整个贡献区间与 $n$ 相距至少 $D_\ell-2h_\ell^*\ge3D_\ell/4$。由 (4)，这一中心至多贡献
  $O_C(A_\ell(h_\ell^*/H)(1+D_\ell/H)^{-2})=O_C(A_\ell)$，对全部 $H$ 一致。

因 $Y_\ell$ 至少按几何级数增长，$\sum_{Y_\ell\le3n}A_\ell\ll nR(n)$，证得 (5)。这里在取绝对值后就能估计，平均中的正负抵消没有参与。

## 5. 回到频率，哪些检验仍看不到这个例子

取 $m=n-1$，以同一个 $n$ 定义[局部平均篇](TRIANGLE-MEANS.md)的交替余弦系数 $s_j(n)$。由 (2)，该篇所需的前缀均方及倍频段界都成立。对 $1\le J\le m$，取 $H=\lfloor m/J\rfloor$。三角权 $(H-|t|)_+/H^2$ 满足 (4)，故由该篇式 (7) 与这里的 (5) 得到

$$
\left|\sum_{j=1}^J s_j(n)\right|\ll nR(n)
$$

在下列两个范围内一致成立。

| 检查哪些终点 | 可以同时通过的检验 |
| --- | --- |
| $n\in\Gamma$ | 全部 $1\le J\le m$ 的前缀，以及任意连续频段 |
| 任意 $n$ | 全部 $1\le J\le m/G(n)$ 的前缀，包括它们之间的差 |

第二行用了 $\lfloor m/J\rfloor\ge G(n)/2$。所以即使对所有 $n$ 检查前 $o(n/\log^2 n)$ 个频率的全部部分和，在一般模型中仍可能漏掉超界值。这里给定具体的截止函数之后构造相应的序列。没有要求一份反例同时对所有截止函数奏效。

**一个具体选择。** 固定 $\delta>0$，取 $N_i=\lfloor i\log^{2+\delta}(2i)\rfloor$ 的严格递增正整数尾段，$G(n)=\log^{2+\delta}(2n)$，只需在有限初项把 $G$ 截到 $[1,n]$。相邻样本的空隙与 $\log^{2+\delta}N_i$ 同阶，(6) 中有 $\asymp_\delta\log\log Y$ 个尺度。于是可在漏检的中心得到
$T(Y)\asymp_\delta Y\log^2 Y\log\log Y$。这给出了超过原目标的具体倍数。

合并[抽样判据第 1 节](TRIANGLE-SAMPLING.md)，在所列一般假设下，样本点上原始 $T(n)$ 的上界能统一推出全体终点的同阶上界，当且仅当样本的相邻间距为 $O(\log^2(2n))$。对真实素数使用更稀疏的样本，需要另外给出可以排除本构造的算术信息。
