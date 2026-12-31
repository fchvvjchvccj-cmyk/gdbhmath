# A　分拆、区分与匹配极值

整理　**Le Cao**　·　[首页](../../README.md) · [总索引](../README.md) · [专题导读](README.md)

[分册目录](README.md) · [编号说明](changes.md) · [基础模型和历版推导](A-models.md)

## 数一个指定点集能碰到多少行

考虑 $n$ 点上的集合族，每行的大小在 $1$ 与 $k$ 之间，匹配数为 $t\ge1$。对任意点 $x$，删去 $x$ 及所有含 $x$ 的行后，匹配数仍等于 $t$。令 $\mathcal Y$ 表示其中全部 $j$ 元行。

在 $n\ge k(t+1)-1$、$j\ge3$ 下，若 $j=3$ 时 $k\ge5$，或 $j\ge4$ 时 $k\ge1+j(j-1)$，则对任意 $0\le h\le t+1$ 和 $h$ 元点集 $S$ 有

$$
\begin{aligned}
\#\{Y\in\mathcal Y:Y\cap S\ne\varnothing\}
&\le F(h),\\
F(h)&=\sum_{i=1}^h\left[
\binom{n-i}{j-1}-
\binom{n-k(t+1)+(k-1)i}{j-1}\right].
\end{aligned}
$$

同一构造可使各个 $h$ 的最优界同时达到，且 $|\mathcal Y|\le F(t)$。这里计算的是不同的行，一行即使碰到 $S$ 中的多个点也只计一次。给出的参数范围是充分范围。

## 分篇索引

本卷收录 71 篇，沿用原编号。

| 编号 | 研究文稿 |
| --- | --- |
| <a id="a01"></a>A01 | [从题目条件选工具](../assets/PARTITION-CUT-GUIDE.md) |
| <a id="a02"></a>A02 | [用两块之间的切分控制彩虹匹配](../assets/PARTITION-CUTS.md) |
| <a id="a03"></a>A03 | [两件包可以补回时，怎样消去全部备用位置](../assets/PARTITION-CUT-PAIRS.md) |
| <a id="a04"></a>A04 | [不同大小的备用块如何一起消去](../assets/PARTITION-CUT-MIXED.md) |
| <a id="a05"></a>A05 | [按覆盖节省的名额计数](../assets/RAINBOW-COVER-GAIN.md) |
| <a id="a06"></a>A06 | [各列独自能做到的覆盖，何时能改成每列至多选一包](../assets/PARTITION-CUT-UNIFORM.md) |
| <a id="a07"></a>A07 | [包的费用不同，如何从各列方案中拼出跨列方案](../assets/PARTITION-CUT-PRICES.md) |
| <a id="a08"></a>A08 | [允许缺席、删位和不同错误集合的正交计数](../assets/PARTITION-CUT-ORTHOGONAL.md) |
| <a id="a09"></a>A09 | [只固定部分坐标的图样，何时能接近容量上限](../assets/PARTITION-CUT-STABILITY.md) |
| <a id="a10"></a>A10 | [近乎填满的二元图样，大部分必须固定同一组坐标](../assets/PARTITION-CUT-BOUNDARY.md) |
| <a id="a11"></a>A11 | [多次观察如何组合，只用各位置的 Lovász 数就能计算](../assets/PARTITION-CUT-RULES.md) |
| <a id="a12"></a>A12 | [哪些位置足以区分两个对象，何时能直接写出 Lovász 数](../assets/PARTITION-CUT-SINGLETON.md) |
| <a id="a13"></a>A13 | [奇数次区分的上界及集合染色 Ramsey 数](../assets/PARTITION-CUT-TRIANGLE.md) |
| <a id="a14"></a>A14 | [度数偏离一半，最多要删多少条边才能二分](../assets/PARTITION-CUT-BIPARTITE.md) |
| <a id="a15"></a>A15 | [从单图稳定性推出多重集合染色的临界上界](../assets/PARTITION-CUT-CRITICAL.md) |
| <a id="a16"></a>A16 | [从任意阶的团密度差额恢复划分，允许部数增大](../assets/PARTITION-CUT-MOMENTS.md) |
| <a id="a17"></a>A17 | [把多点公共颜色数转为一个顶点周围的秩界](../assets/PARTITION-CUT-STAR.md) |
| <a id="a18"></a>A18 | [用不相邻的两条边控制高密度段](../assets/PARTITION-CUT-FOUR.md) |
| <a id="a19"></a>A19 | [用二次偏移控制三元观察，用二元划分补足每一对](../assets/PARTITION-CUT-SHIFTS.md) |
| <a id="a20"></a>A20 | [在不同的有限域中共用分组，配平两种观察的次数](../assets/PARTITION-CUT-ADJACENT.md) |
| <a id="a21"></a>A21 | [只在第一次分开的那一层删色](../assets/PARTITION-CUT-PREFIX.md) |
| <a id="a22"></a>A22 | [两个大块以外均为二元块的净覆盖](../assets/PARTITION-CUT-CHORE-PAIRS.md) |
| <a id="a23"></a>A23 | [每列只约束自己的点，怎样控制跨列不交选择](../assets/PARTITION-CUT-LOCAL.md) |
| <a id="a24"></a>A24 | [只用两层切分估计集合对](../assets/PARTITION-CUT-SLICES.md) |
| <a id="a25"></a>A25 | [在删点后最优选择不变的方向上计数](../assets/PARTITION-CUT-FLOW.md) |
| <a id="a26"></a>A26 | [通过偏导和点覆盖控制可补齐的集合对](../assets/PARTITION-CUT-JACOBIAN.md) |
| <a id="a27"></a>A27 | [用点的重复出现次数估计不交选择的列数](../assets/PARTITION-CUT-HITS.md) |
| <a id="a28"></a>A28 | [只在保留指定点的区间内限制链](../assets/PARTITION-CUT-GUARDS.md) |
| <a id="a29"></a>A29 | [按可保留的标记给链计价](../assets/PARTITION-CUT-CHAIN-PRICES.md) |
| <a id="a30"></a>A30 | [独立但不同概率抽样下的标记区间](../assets/PARTITION-CUT-PRODUCT.md) |
| <a id="a31"></a>A31 | [任意价格的保留坐标与独立偏序的乘积](../assets/PARTITION-CUT-PRODUCT-ORDER.md) |
| <a id="a32"></a>A32 | [把普通偏序的链上界用于逐点选择保留坐标的情形](../assets/PARTITION-CUT-LIFT.md) |
| <a id="a33"></a>A33 | [什么时候完整秩层同时对所有规则渐近最优](../assets/PARTITION-CUT-LAYERS.md) |
| <a id="a34"></a>A34 | [把带标记的局部禁链问题化为短整数区间上的选点](../assets/PARTITION-CUT-WINDOWS.md) |
| <a id="a35"></a>A35 | [每列允许若干大包的跨列净覆盖](../assets/PARTITION-CUT-CHORE-BLOCKS.md) |
| <a id="a36"></a>A36 | [大包的共同点集与有限门槛](../assets/PARTITION-CUT-CHORE-CORE.md) |
| <a id="a37"></a>A37 | [跨列净覆盖的主项与单调负担分配](../assets/PARTITION-CUT-CHORE-PANEL.md) |
| <a id="a38"></a>A38 | [只记录使补包数下降的点](../assets/PARTITION-CUT-CHORE-DROP.md) |
| <a id="a39"></a>A39 | [删去少数坐标后，随机差集能否落在指定族中](../assets/PARTITION-CUT-SPREAD.md) |
| <a id="a40"></a>A40 | [只禁止一族差集，仍能逼近中央层](../assets/PARTITION-CUT-DIFFERENCES.md) |
| <a id="a41"></a>A41 | [多重并集的精确极值与稳定性](../assets/PARTITION-CUT-MULTIPLE-UNION.md) |
| <a id="a42"></a>A42 | [多重并集的扩大范围，允许 $sk\ge16q$](../assets/PARTITION-CUT-UNION-16.md) |
| <a id="a43"></a>A43 | [多重并集的加权定理与同时比较](../assets/PARTITION-CUT-WEIGHTED-UNION.md) |
| <a id="a44"></a>A44 | [多重并集的同时比较与可验算证书](../assets/PARTITION-CUT-JOINT-MARGIN.md) |
| <a id="a45"></a>A45 | [多重并集的稳定性，系数 2](../assets/PARTITION-CUT-UNION-STABILITY.md) |
| <a id="a46"></a>A46 | [离极值还差多少时，全部成员已经落在同一个候选内](../assets/PARTITION-CUT-NEAR-BLOCK.md) |
| <a id="a47"></a>A47 | [多组子空间的独立选取限制如何同时转成集合问题](../assets/PARTITION-CUT-EXTERIOR.md) |
| <a id="a48"></a>A48 | [同时计算外代数矩阵的核和像，控制每一阶新生成元](../assets/PARTITION-CUT-ANNIHILATOR.md) |
| <a id="a49"></a>A49 | [由外幂的一块满秩坐标恢复整个子空间](../assets/PARTITION-CUT-EXTERIOR-RIGIDITY.md) |
| <a id="a50"></a>A50 | [任意域上非平凡自消去外幂空间的全部取等情形](../assets/PARTITION-CUT-PAIR-CLASSIFICATION.md) |
| <a id="a51"></a>A51 | [没有共同小覆盖时，从多色外幂转到集合族](../assets/PARTITION-CUT-COVER-TRANSFER.md) |
| <a id="a52"></a>A52 | [退化到完整逆像后，原空间能丢掉多少个完整方向](../assets/PARTITION-CUT-FULL-LIFT.md) |
| <a id="a53"></a>A53 | [从坐标极值例的一阶方程把秩结论传回原空间](../assets/PARTITION-CUT-TANGENT.md) |
| <a id="a54"></a>A54 | [外幂的多行匹配，非平凡极值与取等空间](../assets/PARTITION-CUT-EXTERIOR-MATCHING.md) |
| <a id="a55"></a>A55 | [非平凡匹配的显式线性范围与外幂等号](../assets/PARTITION-CUT-SHIFTED-MATCHING.md) |
| <a id="a56"></a>A56 | [如何把非平凡匹配的统一门槛换成单组参数检验](../assets/PARTITION-CUT-MATCHING-SAMPLES.md) |
| <a id="a57"></a>A57 | [非平凡匹配的两个候选，在底集充分大时确定极值和全部等号](../assets/PARTITION-CUT-MATCHING-TRANSITION.md) |
| <a id="a58"></a>A58 | [去掉完整点后，最高一层链接的缺失给出统一有效界](../assets/PARTITION-CUT-MISSING-STAR.md) |
| <a id="a59"></a>A59 | [取度数最大的若干点后，还剩多少条边](../assets/PARTITION-CUT-DEGREE-COVER.md) |
| <a id="a60"></a>A60 | [在互不相交的随机块内重复取样](../assets/PARTITION-CUT-RANDOM-BLOCKS.md) |
| <a id="a61"></a>A61 | [从块内的方差推得不交匹配的数量下界](../assets/PARTITION-CUT-MATCHING-MOMENTS.md) |
| <a id="a62"></a>A62 | [两个相邻底集大小足以控制整段非平凡匹配问题](../assets/PARTITION-CUT-TWO-LAYERS.md) |
| <a id="a63"></a>A63 | [把一整类不交问题缩到第一层，并输出可逐行核验的有限证明](../assets/PARTITION-CUT-MATCHING-CORE.md) |
| <a id="a64"></a>A64 | [三元集非平凡匹配问题的全参数公式](../assets/PARTITION-CUT-TRIPLES.md) |
| <a id="a65"></a>A65 | [删去任意一点仍有最大匹配时，能有多少条二元边](../assets/PARTITION-CUT-FULL-PAIRS.md) |
| <a id="a66"></a>A66 | [删点保持匹配数的均匀族，四元时需要二次规模](../assets/PARTITION-CUT-RESILIENT.md) |
| <a id="a67"></a>A67 | [删去一个点仍有最大匹配，线性范围内只需比较两个模型](../assets/PARTITION-CUT-RESILIENT-SHARP.md) |
| <a id="a68"></a>A68 | [四元集和五元集的非平凡匹配，交替区间的有限证明](../assets/PARTITION-CUT-SHORT-LAYERS.md) |
| <a id="a69"></a>A69 | [四元集非平凡匹配的全参数解，及逐层排除的方法](../assets/PARTITION-CUT-QUADRUPLES.md) |
| <a id="a70"></a>A70 | [耐删族的三元边，按任意指定点集作精确计数](../assets/PARTITION-CUT-FULL-TRIPLES.md) |
| <a id="a71"></a>A71 | [耐删族每一层的精确极值与碰点曲线](../assets/PARTITION-CUT-FULL-LAYERS.md) |

[返回分册目录](README.md)
