# 给定目标范数，低维恢复规则怎样组合

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-v)　·　[C125　测量设计与统一恢复](../five-research/C.md#c125)

[精确无损门槛](EXACT-BLOCKS.md) · [两档维数的全局比较](DIMENSION-RATIO.md) · [单一来源空间](SPACE-TRANSFER.md)

已知一项任务在所有至多 $d$ 维实赋范空间都有误差保证，要把已有算法用到一个**指定**的 $D$ 维空间 $E$。本篇给出最坏损失的精确表示、一般上界、欧氏空间闭式，以及怎样实际拆读数与合并答案。若只在某一个低维范数上有算法，请用[固定来源的公式](SPACE-TRANSFER.md)。

## 1　只需分解一个恒等映射

取[空间迁移模型](SPACE-TRANSFER.md)的任意题 $\mathcal P$。矩阵作用于向量的编号，模型、参数和误差尺度都可以未知。每个空间允许另选规则，可以非线性。记 $L_E$ 为目标范数的最优倍数，$L_{\le d}$ 为至多 $d$ 维所有实赋范空间的最优倍数的上确界。令 $X=E^*$，$1\le d\le D=\dim E$。定义

$$
g_d(E)=\sup_{\mathcal P:\ 0<L_{\le d}<\infty} L_E/L_{\le d}.
$$

输出数在此处不设上限。

**定理一。** 取 $X$ 上有限多个线性算子 $S_j$，则

$$
\boxed{\quad g_d(E)=\inf_{\sum_j S_j=I_X,\ \operatorname{rank} S_j\le d}
       \ \max_{x\in B_X}\sum_j\|S_jx\|_X.\quad}                              \tag{1}
$$

若 $B_X=\operatorname{conv}\{\pm v_i\}_{i=1}^m$，只需在 $v_i$ 上取最大。此时最优分解可以取到，项数至多 $D^2+m$。有一道达到最坏比值的全观测单模型题，只需 $D$ 个读数、至多 $m$ 个目标、输出秩至多 $m-D$。对一般范数，上确界即使只取整数系数题也不变。

**从分解得到算法。** 令 $Y_j=\operatorname{im}S_j\subset X$，略去零算子。在 $G_j=Y_j^*$ 上调用已有算法，输入为原读数逐个限制到 $Y_j$。这个限制是收缩，且与所有给定矩阵交换，所以每种可行解释、同一个原始尺度在新读数下仍可行。把 $S_j$ 视为 $X\to Y_j$，将各次输出经 $S_j^*$ 送回 $E$ 后相加。因为算子之和是恒等，合并后的每条残差正好是同样合并的各次残差。与任意 $x\in B_X$ 配对，绝对值至多原有低维保证乘 $\sum_j\|S_jx\|_X$。这还处理了低维保证为零的情形。

**多面体情形的对偶。** 写 $V$ 的行是 $v_i^\top$。对任意算子 $S$ 记 $c_i(S)=\|S v_i\|_X$。考虑所有 $(S,c(S))$ 在 $\operatorname{rank}S\le d$ 下生成的凸锥，另加入 $(0,\mathbb R^m_+)$。它闭，因为用后 $m$ 项之和为一截取的生成元集紧，$v_i$ 张满空间保证了 $S$ 有界。其元素正是有限和，锥版本的卡拉泰奥多里定理给出所述项数上界。令 $r$ 为使 $(I,r\mathbf1)$ 入锥的最小数。它有限，因为可用秩一分解。对任意 $b<r$，将 $(I,b\mathbf1)$ 与锥分离。可得矩阵 $A$ 和 $w\ge0$，使

$$
\operatorname{tr}(SA)\le\sum_i w_i\|S v_i\|_X
       \quad(\operatorname{rank} S\le d),\qquad
  \operatorname{tr}A>b\sum_i w_i .
$$

若权和为零，对两种符号的矩阵单位测试即得 $A=0$，矛盾。故可令权和为一。同样的矩阵单位测试使 $A$ 有界，令 $b\uparrow r$ 即有

$$
\operatorname{tr}A=r,\quad \sum_i w_i=1,\quad
   \operatorname{tr}(SA)\le\sum_i w_i\|S v_i\|_X
       \quad(\operatorname{rank} S\le d).                                   \tag{2}
$$

反向，对任意分解逐项加和便见迹不超过代价。

**实现为一道题。** 删除零权行，余 $m'$ 行，$W=\operatorname{diag}(w_i)$。由 (2) 对在这些 $v_i$ 上为零的秩一算子及其负算子测试，$A$ 每一列都在这些方向的线性包内。所以可写

$$
A=\sum_i w_i v_i z_i^\top,\qquad
     \operatorname{im} C=\ker(V^\top W),
$$

其中 $C$ 各列独立，$V$ 在此只含余下行。输出秩 $m'-\operatorname{rank}V\le m-D$，因为每删一行秩至多减一。

在任意 $G$ 中读入线性映射 $T:E\to G$ 在固定基上的值。先验为 $\|T\|\le\varepsilon$，只需对 $B_E$ 的顶点作要求。目标为

$$
\|Tz_i-C_i y\|_G\le L\varepsilon .
$$

对 $G=E$ 的恒等读数，泛函 $w_i v_i$ 消去输出项，给出 $L_E\ge\operatorname{tr}A=r$。对 $\dim G\le d$，归一化 $\|T\|\le1$。任何消去输出的泛函组 $f_i\in G^*$ 都可写成 $f_i=w_i Rv_i$，其中 $R:X\to G^*$ 线性。这由 $\ker C^\top=\operatorname{im}(WV)$ 逐坐标得到。因此

$$
\sum_i f_i(Tz_i)=\operatorname{tr}(T^*R A)
       \le\sum_i w_i\|T^*R v_i\|_X\le\sum_i\|f_i\|_{G^*}.
$$

第一处不等式用 $\operatorname{rank}(T^*R)\le d$。由最大范数直积的距离对偶，低维最小误差至多一。零尺度时 $T=0$。与先前算法合并得到 $L_{\le d}=1$、$L_E=r$，证明 (1)。

**一般范数和整数数据。** 若两个空间有失真至多 $a$ 的同构，则任意同一题在两空间的最优倍数相差至多因子 $a$，由来回换坐标得到。对偶同构共轭 (1) 中的算子，也使右端至多变化因子 $a$。以失真趋于一的有理多面体逼近 $E$ 即得一般等式。对有理多面体，在上述构造中保持正权支持，取有理正权 $w'_i$ 逼近 $w_i$、有理 $z'_i$ 逼近 $z_i$，再按新权重取有理核基。若 $|w_i/w'_i-1|\le\eta$ 且 $\|z_i-z'_i\|_E\le\eta$，则

$$
\sum_i w'_i z_i'{}^\top S v_i
 \le \left[1+2\eta+\eta\max_i\|z_i\|_E\right]\sum_i w'_i\|S v_i\|_X
$$

对所有秩至多 $d$ 的 $S$ 成立。恒等读数的下界趋于 $r$。逐行同乘正公分母即得整数题。这里没有假设最优分解的矩阵必为有理数。

## 2　一次删去多个方向

**定理二。** 令 $s=D-d$。对任意输出秩上限 $p\ge1$，

$$
g_d(E)\le \frac Dd\left(1+\frac{s}{\sqrt{d+1}}\right),\qquad
 K_p(d,D)\le\min\left\{
   \frac{D+\sqrt{pD(D+p-1)}}{D+p},\
   \frac Dd\left(1+\frac{s}{\sqrt{d+1}}\right)\right\}.                     \tag{3}
$$

$K_p(d,D)$ 的定义与第一支见[有限维数比较](DIMENSION-RATIO.md)。第二支随实际维数从 $d$ 到 $D$ 单调增加。特别地，对所有 $p$，

$$
K_p(d,D)-1\le(2+2\sqrt2)\frac{D-d}{\sqrt D}.
$$

$d\ge D/2$ 时把第二支减一后逐项估计，$d<D/2$ 时第一支至多 $\sqrt D$。只差一维时，第二支正好为 $1+1/(\sqrt D-1)$。一般维数差下未断言这个量级总能取到。

**体积取样。** 在 $X$ 内选欧氏坐标和有限个接触点 $v_i$，使 $B_X$ 包含于欧氏单位球，$|v_i|_2=\|v_i\|_X=1$ 且 $\sum_i w_i v_i v_i^\top=I/D$，其中 $w_i$ 为概率权。存在性见[接触点的行列式证明](DIMENSION-RATIO.md)。下面的取样和矩公式只要求欧氏二阶矩等式及 $v_i\in B_X$，允许长度不同。按格拉姆行列式配权属于经典的[体积采样方法](https://sites.math.rutgers.edu/~nhf12/expmath/BENISRAEL-MATRIX-VOLUME-MAR-2-2017.pdf#page=183)。这里直接推导恢复所需的矩等式。

从空集开始，若已取 $j$ 项，记向其张成空间的欧氏正交投影为 $Q$。下一项取 $i$ 的概率为

$$
\frac{D w_i |(I-Q)v_i|_2^2}{D-j}.
$$

二阶矩等式保证总和为一。新增投影矩阵的条件均值为 $(I-Q)/(D-j)$，所以 $s$ 步后 $\mathbb E Q=(s/D)I$。各步距离平方之积等于格拉姆行列式，故有序结果交换不变，无序 $s$ 元组 $J$ 的概率为

$$
\frac{D^s}{\binom Ds}\det(\langle v_a,v_b\rangle)_{a,b\in J}
                                   \prod_{j\in J} w_j .                     \tag{4}
$$

删去随机次序中的任一固定位置，仍是 $s-1$ 步的分布。令 $S_J$ 等于 $(I-Q)$ 乘该组概率再乘 $D/d$，便得 (1) 的一个分解。

**关键的系数估计。** 对固定 $x$ 写 $Qx=\sum_{i\in J}\alpha_i v_i$。指定有序样本的一个位置，设其余 $s-1$ 项张成空间的正交补投影为 $P$，该位置取到 $i$，令 $r_i=|P v_i|_2$。只可能取到 $r_i>0$ 的方向，且

$$
\alpha_i=\langle x,Pv_i\rangle/r_i^2,\qquad
 \Pr(i\mid P,\text{其余样本})=D w_i r_i^2/(d+1).
$$

于是

$$
\begin{aligned}
 \mathbb E(\alpha_i^2 r_i^2\mid\text{其余样本})
       &=|Px|_2^2/(d+1),\\
 \mathbb E(r_i^{-2}\mid\text{其余样本})
       &=D\sum_{a:\,|Pv_a|_2>0} w_a/(d+1)\le D/(d+1).
 \end{aligned}                                                               \tag{5}
$$

去掉条件后，第一式是 $|x|_2^2/D$，因为 $\mathbb E P=(d+1)I/D$。对 $|\alpha_i|r_i$ 和 $1/r_i$ 用柯西不等式，得
$\mathbb E|\alpha_i|\le |x|_2/\sqrt{d+1}$。因此

$$
\sum_J\|S_J x\|_X\le
      \frac Dd\left(\|x\|_X+\frac{s\,|x|_2}{\sqrt{d+1}}\right).
$$

在 $B_X$ 上取最大即得 (3)。$s=0$ 时直接取恒等。

**距离因子不能漏掉。** 对 $D=3,s=2$，以总概率 $1/8$ 等权取三个坐标方向，余下 $7/8$ 等权取四个首坐标为正的单位符号方向 $(1,\pm1,\pm1)/\sqrt3$。各自二阶矩都是 $I/3$。取 $x=e_1$，先取 $u$ 再取 $v$，则

$$
\mathbb E|\alpha_v|
   =\tfrac32\sum_{u,v}w_u w_v|\langle e_1,(I-uu^\top)v\rangle|
   =\frac{5}{64}+\frac{7}{8\sqrt3}>\frac1{\sqrt3}.
$$

按 $v$ 的两类分别求和即可复核。故一般不能把每一位置的估计改成 $|x|_2/\sqrt D$。这只针对该估计，未排除用其他分解进一步收紧 (3)。

## 3　欧氏目标空间的精确值

令

$$
b_n=\frac{n\,\Gamma(n/2)}{\sqrt\pi\,\Gamma((n+1)/2)} .
$$

这里 $\Gamma$ 是欧拉伽马函数。**定理三**给出

$$
\boxed{g_d(\ell_2^D)=b_D/b_d.}                         \tag{6}
$$

例如 $g_{15}(\ell_2^{16})$ 为 $134217728/(41409225\pi)\approx1.0317225141$。相同测试维数对某些 16 维多面体范数至少损失[约 $10.26\%$](DIMENSION-RATIO.md)。式 (6) 的分母仍允许所有低维实范数。

任取秩不超过 $d$ 的矩阵 $S$，取均匀球面向量 $u$，令 $P_d$ 为前 $d$ 坐标投影。奇异值分解后，$\mathbb E|Su|_2$ 是前 $d$ 个奇异值（不足补零）的对称凸函数。把这 $d$ 个数置换后平均，不会增加它。奇异值之和至少为迹的绝对值，故

$$
\mathbb E|Su|_2\ge
       |\operatorname{tr}S|\,\mathbb E|P_d u|_2/d .
$$

在 (1) 中求和，得到下界 $(D/d)\mathbb E|P_d u|_2$。反向，随机正交旋转 $P_d$ 后，投影均值为 $dI/D$，在每个单位方向的范数均值相同。可用有限分解逼近这个平均。将投影的紧集分成直径至多 $\eta$ 的有限块，每块取一个代表按概率加权，再乘 $D/d$。为使矩阵和精确等于恒等，对每项取所有符号置换矩阵的共轭平均，平均后矩阵是由迹确定的标量矩阵，代价上界至多增加 $D\eta/d$。令 $\eta\downarrow0$。

最后取标准高斯向量 $g=Ru$，极坐标积分给出长度 $R$ 与 $u$ 独立，$n$ 维长度均值为 $\sqrt2\,\Gamma((n+1)/2)/\Gamma(n/2)$。将前 $d$ 坐标长度均值除以 $D$ 维长度均值即得所需球面期望，证明 (6)。程序只用 $b_1=1,\ b_2=4/\pi,\ b_{n+2}/b_n=(n+2)/(n+1)$。

## 4　两个能直接认定最优的多面体例子

**零和截面。** 令 $H_D=\{x\in\mathbb R^{D+1}\mid\sum x_i=0\}$，用最大范数。则

$$
g_d(H_D)=\frac{D}{\max(d,(D+1)/2)} .                         \tag{7}
$$

它有 $D+1$ 对方向。由定理一，达到最坏比值的题只需一个输出，所以[单输出定理](BALL-TESTS.md)给出上界。同一篇的全观测整数题在恰好这个 $H_D$ 达到下界。用前 $D$ 个坐标作基，方向表取单位阵各行再加全一行。更一般地，只要 $D$ 维目标范数最多由 $D+1$ 个绝对值的最大值给出，无论输出多少，(7) 都是上界。

**一范数和标量算法。** 对 $E=\ell_1^D$，$B_X$ 是符号立方体。令 $\epsilon_i$ 独立等概率取 $\pm1$，则

$$
g_1(\ell_1^D)=\mathbb E|\epsilon_1+\cdots+\epsilon_D|.
$$

确实，写 $S=ab^\top$，有 $\mathbb E\|S\epsilon\|_\infty=\|a\|_\infty\mathbb E|b^\top\epsilon|$。对 $|b_i|$ 的全部置换用凸性，后一个期望至少为 $\|b\|_1\mathbb E|\sum_i\epsilon_i|/D$。再用 $|\operatorname{tr}S|\le\|a\|_\infty\|b\|_1$，对分解求和得下界。上界用所有 $\epsilon\epsilon^\top$ 等权平均，恰为恒等，在各符号顶点上代价相同。此标量值也是[固定来源问题](SPACE-TRANSFER.md)的一个特例。

## 5　计算、复核与使用

输入 `solve.py`，字段 `vectors` 指 $E$ 的范数方向，$\|x\|_E=\max_i|v_i^\top x|$。每个整数或有理数字符串均按分数处理。

```json
{"model":"volume_rank","source":1,"vectors":[[1,1,1,1],[1,1,1,-1],[1,1,-1,1],[1,1,-1,-1],[1,-1,1,1],[1,-1,1,-1],[1,-1,-1,1],[1,-1,-1,-1]]}
```

默认方向等权。也可给 `weights`，非负、和一且正权方向张满空间。算法使用度量
$G=(D\sum w_i v_i v_i^\top)^{-1}$。这是满足二阶矩条件的坐标。若 $b^2=\max_i v_i^\top G v_i$ 大于一，`envelope` 将 (3) 第二支括号内的 $s$ 乘 $b$，只对该次体积分解作保证。定理二对任意范数的界仍成立，但可能需要另一组权重才能由此程序给出。

程序枚举 (4) 的子集，将相同投影合并，逐项求出 $P v_i$ 的原子表示 $\sum_a B_{ia}v_a$，使 $\sum_a|B_{ia}|$ 最小。`volume_cost` 是原体积配权的精确代价。默认另求

$$
\min\ \max_i\sum_j\lambda_j\|P_j v_i\|_X,\qquad
                 \sum_j\lambda_j P_j=I,\qquad\lambda_j\ge0 .
$$

`upper` 是给定候选投影内的结果，只保证 (1) 的上界。`optimize=false` 可跳过重新配权。在上例中两步分别给出 $15/8$ 与 $3/2$，后一项由第 4 节确认为全局最优。`rank_plan` 将输入改为 `vectors,source,operators`，可对任意给定的有限个低秩矩阵做同样优化，无须它们都是投影。

`verify_rank_plan` 给 `instance,answer`，仅用有理矩阵算术验证每项的秩、原子表示、总和与 `upper`，无需重算规划，不为候选来源或最优性背书。`rank_read` 给同样两项及 `observed`，返回各次读数和子空间基 $F$，每项的低维范数为 $\|y\|=\min_{F^\top x=y}\|x\|_E$。可选 `expand=true` 还由多面体顶点给出该范数的方向表。改给 `outputs` 时合并各次答案，输出行数需一致。`limit` 默认三百万，约束主要表格和枚举规模。体积枚举有组合开销，不能由此推断大维输入都能快速求解。

```json
{"model":"hilbert_rank","source":15,"target":16}
```

`coefficient` 乘 $\pi$ 的 `pi_power` 次幂为 (6) 的精确值，`lower,upper` 用 $\pi=16\arctan(1/5)-4\arctan(1/239)$ 的交错级数给有理包围。此入口无须输入多面体。通用 `dimension_ratio` 另列 `volume_upper`，不需要预先知道目标范数。
