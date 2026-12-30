# 从块内的方差推得不交匹配的数量下界

整理　**Le Cao**　·　[首页](../../README.md) · [总索引](../README.md) · [A61　分拆、区分与匹配极值](../five-research/A.md)

[重复抽样与熵](PARTITION-CUT-RANDOM-BLOCKS.md) · [非平凡匹配](PARTITION-CUT-MATCHING-TRANSITION.md) · [研究记录](../worklog/2026-12-28-partition-cuts.md)

给定所有点的度数和边数，能否直接保证有许多组两两不交的边？如果已知不交组极少，又能否反推出高点度？下面的同一个不等式可双向使用。它适用于非负权重，不要求移位、不要求块独立，也不需要知道族中哪两条边相交。

## 1　适用于随机数组的两个有限不等式

在任意有限概率空间中取 $b$ 个非负随机数 $X_1,\ldots,X_b$。任选 $l$ 个**不同**的位置，把这 $l$ 个数的乘积取平均，再对整个数组的随机性取期望，记结果为 $P_l$。令

$$
\mu=P_1,\quad U=\mathbb E\left[\frac1b\sum_i X_i^2\right],\quad
 v=U-\mu^2,\qquad [u]_+=\max(0,u).
$$

对 $2\le l\le b$ 有

$$
\boxed{\quad
 P_l^{\,2/l}\ \ge\
 \left[\frac{(b-1)P_2-(l-2)U}{b-l+1}\right]_+
 \ \ge\
 \left[\mu^2-\frac{l-1}{b-l+1}\,v\right]_+ .\quad}                  \tag{1}
$$

两道界对全常数数组都取等。当恰有 $l-1$ 个位置同为一个正常数、其余为零时两道界也取等。因此只用末项这种形式，$v$ 前面的系数不能减小。若各次分块的总和固定，后一个不等式是等式。这个形式允许任意一组块内分布和任意的外层混合，能直接用于对称和、加权匹配或带抽样设计的计数。

**证明。** 先固定一组数 $x_i$，写 $S=\sum_i x_i$、$T=\sum_i x_i^2$，基本对称和为 $e_j$，$A_j=e_j/\binom bj$。要证

$$
A_l^2 \ge
            \left[\frac{S^2-(l-1)T}{b(b-l+1)}\right]_+^{\,l}.       \tag{2}
$$

只需考虑 $S^2>(l-1)T$。记 $e_j^{(-i)}$ 为删去第 $i$ 个位置的对称和。对 $1\le j<l$，

$$
\sum_i x_i e_{j-1}^{(-i)}=j e_j,\qquad
 (j+1)e_{j+1}=S e_j-\sum_i x_i^2 e_{j-1}^{(-i)} .
$$

$j\ge2$ 时 $e_{j-1}^{(-i)}-e_{j-1}^{(-r)}=(x_r-x_i)e_{j-2}^{(-i,-r)}$，$j=1$ 时差为零。以 $x_i$ 为权，同一位置的 $x_i$ 与 $e_{j-1}^{(-i)}$ 协方差非正，故最后一项至多为 $T j e_j/S$。即

$$
A_{j+1}\ge A_j R_j,\qquad R_j=\frac{S^2-jT}{S(b-j)} .
$$

$j=0$ 时也成立，且为等式。这类逐项递推与 Moon–Moser 的团数下界有关，参见 [Reiher 对式 (1.1) 的回顾](https://arxiv.org/pdf/1212.2454#page=3)。这里另须保留不放回的 $b-j$ 并控制不同数组混合后的结果。

令 $m=l-1$。当 $i+j=m$ 时，

$$
R_iR_j\ge\frac{S^2-mT}{b(b-m)} .
$$

清分母后，左减右的分子为
$i j\,(bT-S^2)\bigl((b-m)T+S^2\bigr)\ge0$。把所有因子正序和逆序相乘，即得 (2)，奇数个因子也无需单独处理。现在对凸函数 $[u]_+^{l/2}$ 用 Jensen 不等式。代入 $\mathbb E S^2=bU+b(b-1)P_2$ 和 $\mathbb E T=bU$ 得 (1) 的第一步，再用 $\mathbb E S^2\ge b^2\mu^2$ 得第二步。

在 Lean 中，标记计数、重复项、比值递推和因子配对从有限和证明 (2)。混合和矩形式处理任意有限概率权重，结论写成两边取 $l$ 次幂的形式。

## 2　只用各点度数的精确参数界

在 $[N]$ 的 $k$ 元层上给非负权函数 $f$，令 $\mu=\mathbb E f$，$V=\operatorname{Var}f$。把 $P_l$ 解释为在均匀抽出的有序 $l$ 条不交行上，权重乘积的期望。令 $2\le l\le b\le N/k$，取 $k\le d\le N/b$ 的整数。均匀抽 $b$ 个两两不交的 $d$ 点块，$X_i$ 为第 $i$ 块中所有 $k$ 元行的权重均值。在给定各块后，每个选中的位置独立抽一行，平均乘积便是相应的 $X_i$ 的乘积。去掉条件时得到的有序不交行均匀，因为对所有点置换不变。故第 1 节的 $P_l$ 就是这里的 $P_l$。

记 $p=k/N,\ \delta_i=\mathbb E(f(A)\mid i\in A)$，写

$$
V_1=\frac{N-1}{N(1-p)}\sum_{i=1}^N p(\delta_i-\mu)^2,\quad
 \lambda_j=\frac{(k)_j(N-d)_j}{(d)_j(N-k)_j},\quad
 \kappa_j=\frac{(-1)^j(k)_j}{(N-k)_j} .
$$

下标为下降阶乘。只用 $1\le j\le k$。记 $V_j$ 为含指定点集的指标按次数正交分层后 $f$ 在第 $j$ 层的平方范数。由[均匀限制与点度的计算](PARTITION-CUT-RANDOM-BLOCKS.md)及[不交平均算子](PARTITION-CUT-SHIFTED-MATCHING.md)，

$$
U=\mu^2+\sum_{j=1}^k\lambda_j V_j,\quad
  P_2=\mu^2+\sum_{j=1}^k\kappa_j V_j,\quad \sum_{j=1}^k V_j=V .
$$

所以，对每个 $b,d$ 都有

$$
\boxed{\quad
 P_l^{2/l}\ge \left[\mu^2 + c_1 V_1 +
                             \min_{2\le j\le k} c_j\ (V-V_1)\right]_+,\quad
         c_j=\frac{(b-1)\kappa_j-(l-2)\lambda_j}{b-l+1} .\quad}       \tag{3}
$$

$k=1$ 时去掉最后一项。已知更高层能量时可逐项保留。若已知实际的 $P_2$，还可以直接在 (1) 中使用。一个更短的式子是

$$
P_l^{2/l}\ge\left[\mu^2-\frac{l-1}{b-l+1}
      \left(\lambda_1 V_1+\lambda_2(V-V_1)\right)\right]_+.          \tag{4}
$$

因 $\lambda_j$ 随次数不增。对固定 $b$ 应取 $d=\lfloor N/b\rfloor$，因为这只会减小每个 $\lambda_j$。当 $f$ 为指标时 $V=\mu(1-\mu)$，上式所需的输入只剩 $N,k,l$、边数和度数的平方和。若下界为 $L$，则至少有

$$
\left\lceil\frac{\prod_{i=0}^{l-1}\binom{N-ik}k}{l!}\,
                  L^{l/2}\right\rceil
$$

组无序 $l$ 匹配。$l$ 为奇数时也能用整数平方比较来算这个向上取整。

**形式核对。** 谱公式的 `spectrum` 在有限集合上从头证明三个统计量的共同能量展开，包含后面 (7) 的每一阶共度。归一化系数以二项式比值表示。块内抽样的 `sample_inside` 逐条计算每组不交小行的延拓数。匹配结论的 `simultaneous` 给出对全部合法参数同时成立的

$$
\left[\sum_{j=0}^k c_j V_j\right]_+^{\,l}\le P_l^2 ,
        \qquad V_0=\mu^2,\quad c_0=1 .
$$

这里 $j=0$ 的系数和能量直接取共度零次的公式。Lean 的匹配按无序集合计，定义见有序标记的计数及匹配数。抽样得到同一个平均乘积。未知能量取最小系数、优化端点和后面的渐近推论另见纸面推导。

## 3　稀疏匹配的精确首项和达到例

以下取指标函数，写 $\sigma=N/k,\ m=l-1,\ a=m/\sigma$，假定 $\sigma\to\infty,\ 1\le m=o(\sigma)$。令 $\delta=\max_i\delta_i$。取
$b=\lceil\sqrt{m\sigma}\rceil,\ d=\lfloor N/b\rfloor$，最终 $l\le b\le\sigma$。有

$$
\frac m{b-m}\le\sqrt a\,(1+O(\sqrt a)),\qquad
 \lambda_1\le k/d\le\sqrt a\,(1+O(\sqrt a)),\qquad
 \lambda_2\le\lambda_1^2 .
$$

这里使用 $1/b\le\sqrt a,\ b/N=O(\sqrt a)$，故取整不影响估计。由 (4) 和 $V_1\le V\le\mu$ 得

$$
P_l^{2/l}\ge \mu^2-aV_1-O(a^{3/2}\mu).                 \tag{5}
$$

若 $\mu\to0$，[点度的熵估计](PARTITION-CUT-RANDOM-BLOCKS.md)给出 $V_1\le(\delta+o(1))\mu$。也可用[四次展开的式 (3)](PARTITION-CUT-DEGREE-COVER.md)，误差显式为 $O(p+\sqrt{\mu})\mu$。这是对变化的 $\delta$ 也成立的陈述，可取 $\delta$ 收敛的子列，先用任意严格大于其极限的正常数作统一上界。若 $\mu=0$，直接用零。

**推论。** 只要 $P_l^{1/l}=o(a)$，就有

$$
\boxed{\quad \mu\le(\delta+o(1))\,m/\sigma .\quad} \tag{6}
$$

先由 (5) 及 $V_1\le\mu$ 知 $\mu=O(a)$，再代入熵估计，解二次式即得。具体地，取误差使 $u=\delta+o(1)\ge0$，则 $\mu^2\le au\mu+P_l^{2/l}$ 蕴含 $\mu\le au+P_l^{1/l}$。特别地 $P_l\le e^{-c\sigma}$、$c>0$ 固定时满足假设，因为 $\sigma/l\to\infty$ 且 $m\ge l/2$。这比[重复抽样式 (6)](PARTITION-CUT-RANDOM-BLOCKS.md)多给出对实际最大点度的依赖，且无需事先假定密度趋零。

**首项达到。** 对任意固定 $0<\theta\le1$ 和 $k\ge2$，指定 $m$ 个中心，取恰好命中一个中心且余下 $k-1$ 点属于指定子族的全部行。子族从其余 $N-m$ 点的 $k-1$ 元层取比例 $\theta+o(1)$ 即可。中心的相对度为 $\theta+o(1)$，外部点的相对度至多 $(k-1)m/(N-1)=o(1)$，总密度为 $(\theta+o(1))m/\sigma$，而 $P_l=0$。故 (6) 对每个固定最大点度都给出最优的首项。

反方向也有定量信息。例如当 $\mu\ge c a$，$\delta\le d_0<c$ 且 $\mu\to0$ 时，

$$
P_l\ge\mu^l\bigl(1-d_0/c-o(1)\bigr)^{l/2} .
$$

因此能在同一尺度上区分零匹配、稀有匹配和大量匹配。这个用途只涉及给定的 $k$ 元层，与非平凡匹配证明中的压缩、稳定性预印本及外幂分类无关。

## 4　已知更多共度时如何提高下界

精确计算程序可以仅用总边数，可以再给各点度数的平方和，也可按顺序再给点对、三元组等共度的平方和。设

$$
d(I)=\sum_{A\supseteq I} f(A),\qquad C_t=\sum_{|I|=t}d(I)^2.
$$

对 $t\le k$，下式从左到右依次确定 $V_1,\ldots,V_t$，

$$
\frac{C_t}{\binom Nt \binom{N-t}{k-t}^2}
     =\mu^2+\sum_{j=1}^t\frac{(t)_j(N-k)_j}{(k)_j(N-t)_j}\,V_j.       \tag{7}
$$

因为左边是从 $k$ 元层向 $t$ 元层取条件均值后的平方范数。把 $t$ 元层的平均送到 $k$ 元层再取伴随，得到第 2 节所用的分层系数。把两算子反过来相乘时，在第 $j\le t$ 层有同一系数。直接看指定 $j$ 点的指标，它被向下平均后模掉低次项时的系数为 $(N-k)_j/(N-t)_j$，向上为 $(t)_j/(k)_j$。商去前 $t$ 层后算子为零。最末一层的能量也可以由总方差补出。

计算 (3) 时只需把已经确定的每层分别计入，余下的能量放在未定层中最小的 $c_j$ 上。第一个未定层是奇数次时，它已给出最小系数。若为偶数，只须再看下一层（若还有）。这是因为 $\kappa_j$ 交错变号，绝对值不增，而 $\lambda_j$ 非负不增。对固定 $d$，有 $\kappa_j\le\lambda_j$，因为 $2d\le N$。写

$$
c_j=\kappa_j+\frac{l-2}{b-l+1}(\kappa_j-\lambda_j)
$$

即可看出 $b$ 取相同 $d=\lfloor N/b\rfloor$ 的最大值最好。因此只查取整结果改变前的端点，次数至多 $2\sqrt{N}$。这是计算次数上界，未将大整数运算视为常数开销。$l=2$ 时 $b$ 对结果无影响。

### 4.1　可复算的实例

在 $256$ 点上取 $32$ 元集，规定两半各选 $16$ 点。共有 $g=\binom{128}{16}^2$ 条，所有点等度。以下命令只告诉程序 $N,k,l,g$ 和度数平方和 $256(g/8)^2$，**没有**给出分成两半的结构。

第一例在 $b=3,d=85$ 时，保证至少 $3.7364\times10^{112}$ 组无序三匹配。实际数等于 $\binom{128}{16}^2\binom{112}{16}^2\binom{96}{16}^2/6$，保证数占约 $64.78\%$。只给边数时 (3) 给零。给同样的点度而限定 `--blocks 8`，相当于每块刚好一行，保证数只占实际数约 $0.625\%$。这个例子能直接看出改变块大小的效果，保证对任何同样边数的正则族成立。64.78% 这一比较用到了该特例的真实计数，不能套在别的族上。

第二例取五维三元仿射空间的直线。共有 243 个点、9801 条三元行，每个点度数为 121，每对点属于唯一一条直线。程序只用这两层的平方和，即可保证至少 19786416845103559076823014463337 组无序十匹配。只给第一层时本界为零。

### 4.2　输入与输出的边界

* `summary N k l mass [C1 C2 ...]` 用于汇总量。给非零一权重时另给 `--weight-squares`，表示 $\sum_A f(A)^2$。数字用整数或精确分数字符串。程序检查范围、已知能量和整数约束，结论仍以数据确实来自相应集合族为条件，未解决共度的可实现性判别。
* `family 文件` 读取含 `N,k,l,rows` 的 JSON 对象。每一行是从 1 编号的不同点，不得有重复行。可选 `weights` 为同长的零一之间行权，`order` 为共度统计的最高阶，默认只算到点度。该模式还报告前 $l-1$ 个点、实际漏行数和[按度排序的反向匹配保证](PARTITION-CUT-DEGREE-COVER.md)。$k=1$ 时后者也成立，直接用该文 (4) 即得 $P\ge R$。
* `probability_root_squared` 是 $P_l^{2/l}$ 的有理数下界。零一权重另有 `guaranteed_matchings`，表示 (3) 保证的无序匹配数。`degree_lower_count` 若出现则是由漏行数所得的另一项独立保证。可取两者较大值。零表示相应下界无法保证正数。
* 测试程序独立枚举小图和带权匹配，按所有真实子块的均值核对 (7)，再对所有合法块数与程序选择的端点作比较。
