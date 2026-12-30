# C　测量设计与统一恢复

整理　**Le Cao**　·　[首页](../../README.md) · [总索引](../README.md) · [第四版目录](README.md)

[分册目录](README.md) · [新增和修订](changes.md) · [基础模型和历版推导](C-models.md) · [本批验收 3 题](C-verified.md)

## 先确定检验空间，再比较恢复误差

**跨空间迁移。** 设 $E,F$ 为实赋范空间，$T_k:E\to F$ 为线性收缩。若线性映射 $Q:F^K\to E$ 满足 $Q((T_kx)_k)=x$，且对一切 $r\ge0$ 有

$$
(\forall k,\ \|u_k\|\le r)\quad\Longrightarrow\quad \|Q(u)\|\le gr,
$$

则对 [C119](../assets/SPACE-TRANSFER.md) 的共同线性先验、读数与输出模型，逐坐标调用 $F$ 上误差倍数为 $L$ 的同一规则，再用 $Q$ 合并，误差倍数至多为 $gL$。内层规则无需线性。这个上界本身不保证最优。

**不等半径球。** 先检查两两距离，再按半径表选组。[C120](../assets/BALL-TESTS.md) 的归一化证书给出 $V\ge4$ 和同一个向量 $z$，使 $\|z\|\le V$ 且 $\|z-(V-2)y_j\|\le Vt_j$。于是 $z/(V-2)$ 同时落入按 $V/(V-2)$ 放大的各球。未选各组在原尺度下不一定相交。选组算法见 [C121](../assets/FAST-BALLS.md)，批量扩充的判据见 [C122](../assets/BALL-EXTENSIONS.md)。

**低维检验。** [C135](../assets/MOMENT-FACE.md) 讨论单个全观测模型、五行目标、两个输出，允许对每个至多二维的实赋范检验空间分别选最佳规则。文中构造的有理数据能实现指定的正实代数最优值。[C136](../assets/MOMENT-SURFACE.md) 将问题扩展到二元多项式，并对特定表的目标可行域给出半正定表示障碍。多元构造和一般有理表的代数次数界见 [C137](../assets/RANK-POLYNOMIAL.md) 与 [C138](../assets/RANK-DEGREE.md)。这些完整纸面论证不在本批三道验收题的结论范围内。

## 分篇索引

本卷共 138 篇。点击篇名查看完整证明、假设或算例。

### 本版新增

| 编号 | 研究文稿 | 版本 |
| --- | --- | --- |
| C109 | [固定任意条独立关系时，全部坐标恢复的完全多项式近似](../assets/FIXED-RELATIONS.md) | 新增 |
| C110 | [用可达残差代替全部盒角](../assets/RELATION-STATES.md) | 新增 |
| C111 | [未知误差尺度下的欧氏恢复](../assets/EUCLIDEAN-RECOVERY-RESULTS.md) | 新增 |
| C112 | [只比较相对差值时，检验少量解释的精确代价](../assets/SHORT-CYCLES.md) | 新增 |
| C113 | [从目标方向构造统一恢复规则](../assets/TARGET-NORMALS.md) | 新增 |
| C114 | [不等尺度、多模型与任意重复次数的联合恢复](../assets/GROUPED-LIFT.md) | 新增 |
| C115 | [多种模型、未知误差尺度与跨空间最优恢复](../assets/ADAPTIVE-LIFT.md) | 新增 |
| C116 | [两个模型的最优恢复常数能有多高的代数次数](../assets/ALGEBRAIC-LIFT.md) | 新增 |
| C117 | [跨赋范空间的最优恢复与同读数解释数](../assets/UNIVERSAL-LIFT.md) | 新增 |
| C118 | [未知尺度下的模型数锐界与直接读数算法](../assets/RANK-LIFT.md) | 新增 |
| C119 | [把恢复算法从一种范数迁移到另一种范数](../assets/SPACE-TRANSFER.md) | 新增 |
| C120 | [给定全部半径后，哪些球交检查就够了](../assets/BALL-TESTS.md) | 新增 |
| C121 | [固定半径的快速算法和线性大小的选组计划](../assets/FAST-BALLS.md) | 新增 |
| C122 | [新增一批球，原来的最坏保证会不会变差](../assets/BALL-EXTENSIONS.md) | 新增 |
| C123 | [多个耦合输出，低维检验能保证到什么程度](../assets/OUTPUT-RANK.md) | 新增 |
| C124 | [给定方向，几个系数能使消去关系唯一](../assets/DIRECTION-RANK.md) | 新增 |
| C125 | [给定目标范数，低维恢复规则怎样组合](../assets/VOLUME-RANK.md) | 新增 |
| C126 | [双向坐标范数的完整损失公式与共同均值不等式](../assets/SPOKE-RANK.md) | 新增 |
| C127 | [低维检验何时完全无损，至少几个输出会暴露差距](../assets/EXACT-BLOCKS.md) | 新增 |
| C128 | [所有测量方案的最坏维数损失，能由多大一道题达到](../assets/COMPACT-RANK.md) | 新增 |
| C129 | [从指定测试维数到指定目标维数](../assets/DIMENSION-RATIO.md) | 新增 |
| C130 | [用对称矩阵证明低维恢复的精确值](../assets/RANK-PENCIL.md) | 新增 |
| C131 | [零和截面上，矩阵上界与真实值相差多少](../assets/PENCIL-PROFILE.md) | 新增 |
| C132 | [一道题在所有低维实范数中的代价](../assets/RANK-SLICE.md) | 新增 |
| C133 | [固定测量方向与输出关系，反求最难的目标](../assets/TARGET-ENVELOPE.md) | 新增 |
| C134 | [把所有可能的核方向分区，逐区证明恢复上界](../assets/KERNEL-COVER.md) | 新增 |
| C135 | [五行有理恢复题怎样实现任意正实代数数](../assets/MOMENT-FACE.md) | 新增 |
| C136 | [五行恢复题中的二元多项式与半正定表示障碍](../assets/MOMENT-SURFACE.md) | 新增 |
| C137 | [全观测恢复的多元多项式构造](../assets/RANK-POLYNOMIAL.md) | 新增 |
| C138 | [有理全观测恢复值的代数次数](../assets/RANK-DEGREE.md) | 新增 |

### 沿用编号

| 编号 | 研究文稿 | 版本 |
| --- | --- | --- |
| C01 | [随机符号误差与对抗性扰动下的统一恢复理论](../assets/UNIFORM-RECOVERY-SCOPE.md) | 沿用 |
| C02 | [用最高阶交错差恢复带权表，逐线负载的精确门槛](../assets/CONTRAST-RECOVERY.md) | 沿用 |
| C03 | [逐轴取分位数，在任意低阶交互背景下恢复异常](../assets/INTERACTION-RECOVERY.md) | 沿用 |
| C04 | [从未知的干净位置恢复稠密异常](../assets/BALANCED-RECOVERY.md) | 沿用 |
| C05 | [重标号测量的方差、反演与最少读数](../assets/ORBIT-MEASUREMENTS.md) | 沿用 |
| C06 | [从最高阶交错差到打包数的奇偶公式](../assets/STEINER-PARITY.md) | 沿用 |
| C07 | [随机符号下恢复任意幅度，所需干净位置的两侧界](../assets/RANDOM-RECOVERY.md) | 沿用 |
| C08 | [从标签分布直接求最优解码器](../assets/OPTIMAL-QUANTILES.md) | 沿用 |
| C09 | [从两点限制构造精确解码器及联合凸损失](../assets/OPTIMAL-LINEAR-RECOVERY.md) | 修订 |
| C10 | [带任意异常的两参数拟合，排序求出精确最坏误差](../assets/OPTIMAL-TREND.md) | 沿用 |
| C11 | [共享测量边时的精确恢复与泊松临界窗口](../assets/GRAPH-SIGN-RECOVERY.md) | 沿用 |
| C12 | [独立标签下的有限样本最优恢复](../assets/OPTIMAL-REGULAR-SIGNS.md) | 沿用 |
| C13 | [任意线性背景的成功率与噪声放大曲线](../assets/OPTIMAL-SIGN-FAMILY.md) | 沿用 |
| C14 | [完全图能承受的最大改写数与最优噪声代价](../assets/COMPLETE-BUDGET.md) | 沿用 |
| C15 | [成对测量的有限概率界](../assets/REPEATED-MEASUREMENTS.md) | 沿用 |
| C16 | [预先设计成对测量，最少需要多少次](../assets/MEASUREMENT-DESIGN.md) | 沿用 |
| C17 | [百万点、95% 成功率的最小测量总数](../assets/MILLION-DESIGN.md) | 沿用 |
| C18 | [预先选点对，达到目标成功率最少要测多少次](../assets/MEASUREMENT-PLAN.md) | 沿用 |
| C19 | [给定点数和预算，构造一张测量图](../assets/CYCLE-DESIGN.md) | 沿用 |
| C20 | [二点割与不规则测量图的次数上界](../assets/PAIR-PRICES.md) | 沿用 |
| C21 | [预定测量预算的二阶公式](../assets/BUDGET-SERIES.md) | 沿用 |
| C22 | [C0022　独立对称符号下经过第三点拆边的单调性](../conjectures/C0022.md) | 沿用 |
| C23 | [拆边后最优恢复率不会下降](../assets/SPLIT-MEASUREMENTS.md) | 沿用 |
| C24 | [C0023　对称独立符号下的一般线性测量拆分](../conjectures/C0023.md) | 沿用 |
| C25 | [哪些线性读数可以替换或省去](../assets/LINEAR-SPLIT.md) | 沿用 |
| C26 | [重复线性测量只用正负计数求最优恢复率](../assets/COUNT-FAMILY.md) | 沿用 |
| C27 | [单次合计测量为什么可能胜过拆开的两次测量](../assets/SIGN-LAYERS.md) | 沿用 |
| C28 | [从重复读数的首项计数到二维与多项式采样设计](../assets/SIGN-LEADING.md) | 沿用 |
| C29 | [从容错目标反求最少测量次数](../assets/SAMPLE-ORDER.md) | 沿用 |
| C30 | [固定错误概率下，测量设计能把失败率降到多少](../assets/DIRECTION-BOUNDS.md) | 沿用 |
| C31 | [联合残差范数与逐项凸损失的恢复极限](../assets/JOINT-RESIDUAL.md) | 沿用 |
| C32 | [接近改写临界点时的最优失效率](../assets/RECOVERY-WINDOW.md) | 沿用 |
| C33 | [有序多项式测量的两遍精确恢复](../assets/POLYNOMIAL-STREAM.md) | 沿用 |
| C34 | [连续扰动下，多少条测量能区分两个真值](../assets/STABLE-VISIBILITY.md) | 沿用 |
| C35 | [含连续噪声的分组重测与整周期恢复](../assets/STABLE-HARMONIC.md) | 沿用 |
| C36 | [一条线性约束下，重测次数怎样分配](../assets/BALANCE-ALLOCATION.md) | 沿用 |
| C37 | [多条线性约束下，如何恢复同一组合法参数](../assets/PROPER-RECOVERY.md) | 修订 |
| C38 | [相容输出的三个例子](../assets/PROPER-EXAMPLES.md) | 沿用 |
| C39 | [多约束恢复的临界改写比例与最优失败指数](../assets/PROPER-THRESHOLD.md) | 沿用 |
| C40 | [多约束恢复在临界改写量附近的最优成功率](../assets/PROPER-WINDOW.md) | 沿用 |
| C41 | [用最密诱导子图决定能承受多少次改写](../assets/DENSE-RECOVERY.md) | 沿用 |
| C42 | [临界中心的三角形常数与长圈的极值分布](../assets/TRIANGLE-WINDOW.md) | 沿用 |
| C43 | [相容恢复的临界波动和两侧中偏差](../assets/PROPER-DEVIATIONS.md) | 沿用 |
| C44 | [相容恢复的测量分配与超临界成功率](../assets/PROPER-DESIGN.md) | 沿用 |
| C45 | [四方向相容测量的最优分配](../assets/OCTAGON-DESIGN.md) | 沿用 |
| C46 | [四方向的有限样本保证和相容恢复算法](../assets/OCTAGON-FINITE.md) | 沿用 |
| C47 | [两个角色之间的分流何时可以消去](../assets/PROPER-EXCHANGE.md) | 沿用 |
| C48 | [从临界冲突图到最优成功率的可计算区间](../assets/PROPER-GAUSSIAN.md) | 沿用 |
| C49 | [用面上的递推计算高斯多面体概率](../assets/GAUSSIAN-FACES.md) | 沿用 |
| C50 | [从相对熵冲突得到有限失败率界和相容恢复器](../assets/PROPER-ENTROPY.md) | 沿用 |
| C51 | [用投影体积同时估计最优失败率的上下界](../assets/CONFLICT-VOLUME.md) | 沿用 |
| C52 | [用互补秩精确处理森林上的差测量](../assets/FOREST-RANKS.md) | 沿用 |
| C53 | [等长树的最优失败概率，含整数修正和改写规模的过渡](../assets/TREE-TAILS.md) | 沿用 |
| C54 | [任意有限差测量图的精确冲突判据和恢复器](../assets/GRAPH-ENVELOPE.md) | 沿用 |
| C55 | [哪些环会改变最优恢复的失败率](../assets/GRAPH-TAILS.md) | 沿用 |
| C56 | [加权正则网络的失败率，何时由分块决定，何时首项相同](../assets/REGULAR-TAILS.md) | 沿用 |
| C57 | [每点测量次数有上限时，怎样布图才达到最优量级](../assets/NETWORK-SCALES.md) | 沿用 |
| C58 | [循环相邻的有序队列怎样交错才能使加权代价最小](../assets/CHAIN-ORDER.md) | 沿用 |
| C59 | [零改写环形网络的最优首项与固定分组恢复](../assets/RING-LEADING.md) | 沿用 |
| C60 | [一条额外改写何时改变环形网络的最优排序](../assets/EDITED-RING.md) | 沿用 |
| C61 | [有滑动窗口的循环队列排序，有限状态定理与可复核最优证书](../assets/CYCLE-SCHEDULE.md) | 沿用 |
| C62 | [任意固定改写次数下等加权度单环的最优首项](../assets/PERIODIC-RING.md) | 沿用 |
| C63 | [能否把局部正态波动拼成守恒流，以及不能拼合时能省多少](../assets/FLOW-GRAM.md) | 沿用 |
| C64 | [由两个共用顶点构造严格优于合并秩的规则](../assets/TWO-CUT.md) | 沿用 |
| C65 | [独立块上的最优恢复，有限精确算法和相对误差保证](../assets/BLOCK-PLAN.md) | 沿用 |
| C66 | [重复单元何时不再改善最优恢复](../assets/BLOCK-TRANSFER.md) | 沿用 |
| C67 | [割点分解，有限冲突的局部充要条件](../assets/BLOCK-COVER.md) | 沿用 |
| C68 | [一条任意改写下的最短双环定理](../assets/UNIT-BICYCLE.md) | 沿用 |
| C69 | [正则网络最优失败率的首项，增长的改写次数与平方根尺度](../assets/FLOW-LIMIT.md) | 沿用 |
| C70 | [有割点和弱边时最优失败率的非零首项](../assets/BLOCK-LIMIT.md) | 沿用 |
| C71 | [每点有上限时的全局最优首项，两个三角形之间如何分配次数](../assets/OPTIMAL-BRIDGE.md) | 沿用 |
| C72 | [为什么不能把整数恢复门槛换成实数](../assets/BRIDGE-PHASE.md) | 沿用 |
| C73 | [从桥比例到实际读数，有限规则、风险区间和首项保证](../assets/BRIDGE-RECOVERY.md) | 沿用 |
| C74 | [有限改写下的逐行计价，怎样给所有恢复器做上下界](../assets/CYCLE-CHARGE.md) | 沿用 |
| C75 | [带符号方向的最优风险何时可以直接相加](../assets/PAIR-SEPARATION.md) | 沿用 |
| C76 | [限制测量方向种类时怎样分配全部读数](../assets/REPEAT-PLAN.md) | 沿用 |
| C77 | [重复多项式采样的分位数恢复](../assets/REPEAT-READ.md) | 沿用 |
| C78 | [重复测量中均分何时最优，何时必须调换](../assets/REPEAT-PHASE.md) | 沿用 |
| C79 | [读数只能追加时，预留多少余地才合适](../assets/REPEAT-PREFIX.md) | 沿用 |
| C80 | [非对称误差下的方向匹配与统一恢复](../assets/PAIR-MASS.md) | 沿用 |
| C81 | [赔率不同的方向何时也能精确合并](../assets/PAIR-TILT.md) | 沿用 |
| C82 | [非同分布读数的固定排名何时对所有规则最优](../assets/RANK-GUARD.md) | 沿用 |
| C83 | [用加权子集的换位界处理相关标签和排名区间](../assets/INTERVAL-MATCH.md) | 沿用 |
| C84 | [任意多份非均匀随机子集的无交耦合](../assets/SLICE-PACKING.md) | 沿用 |
| C85 | [隐藏的潜在故障位置与固定排名的尖锐门槛](../assets/HIDDEN-POOL.md) | 沿用 |
| C86 | [普通读数与特殊读数怎样合并才最优](../assets/BULK-RANK.md) | 沿用 |
| C87 | [事前固定保留位置会损失多少成功率](../assets/STATIC-GAP.md) | 沿用 |
| C88 | [两组可交换读数中，按排名取舍的最大优势](../assets/TWO-GROUP-GAP.md) | 沿用 |
| C89 | [多条改写限额同时生效时，怎样判断两份解释能否相遇](../assets/QUOTA-RANK.md) | 沿用 |
| C90 | [改写预算和分组方式如何改变固定排名的损失](../assets/GROUP-GAP.md) | 沿用 |
| C91 | [两组读数在任意改写预算下的阶梯规划](../assets/STAIR-RANK.md) | 沿用 |
| C92 | [按组扫描联合计数表的精确算法](../assets/SLICE-RANK.md) | 沿用 |
| C93 | [三组可交换读数的精确计算分界](../assets/THREE-GROUPS.md) | 沿用 |
| C94 | [两个任意长的读数组之外，多少个位置会改变计算难度](../assets/SHORT-GROUPS.md) | 沿用 |
| C95 | [三组恢复与任意二元二次评分的双向转换](../assets/PATH-REDUCTION.md) | 沿用 |
| C96 | [两组计数沿对角线扫描时，短组模式数怎样决定难度](../assets/COLOR-RANK.md) | 沿用 |
| C97 | [改写数、短组模式数和单行零数的共同时间界](../assets/COLOR-TABLE.md) | 沿用 |
| C98 | [未知误差半径的欧氏联合恢复](../assets/WEIGHTED-BALLS.md) | 修订 |
| C99 | [三份解释共用读数的七条整数判据](../assets/SHARED-EDITS.md) | 沿用 |
| C100 | [多份解释的改写预算取整损失](../assets/EDIT-DISCREPANCY.md) | 沿用 |
| C101 | [由测量边界直接求欧氏联合恢复的最优成功率](../assets/JOINT-RAYS.md) | 沿用 |
| C102 | [只有一条线性关系时，欧氏联合恢复最多多付多少](../assets/ONE-RELATION.md) | 沿用 |
| C103 | [一个特殊坐标如何改变最优误差和证明长度](../assets/SPECIAL-COORDINATE.md) | 沿用 |
| C104 | [任意单条线性关系的带证书近似与坐标压缩](../assets/RELATION-APPROX.md) | 修订 |
| C105 | [强制使用一个线性公式，欧氏恢复最坏会损失多少](../assets/LINEAR-PENALTY.md) | 沿用 |
| C106 | [固定测量数或独立冗余数时，线性恢复的最坏损失](../assets/REDUNDANCY-PRICE.md) | 沿用 |
| C107 | [多条关系的最优欧氏恢复可以预先制成连续分段线性表](../assets/RESIDUAL-FAN.md) | 修订 |
| C108 | [多面体模型并存时的最优连续规则与全局稳定性](../assets/POLYHEDRAL-RULE.md) | 修订 |

[返回分册目录](README.md)
