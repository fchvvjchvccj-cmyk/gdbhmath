# C　测量设计与统一恢复

整理　**Le Cao**　·　[首页](../../README.md) · [总索引](../README.md) · [专题导读](README.md)

[分册目录](README.md) · [编号说明](changes.md) · [基础模型和历版推导](C-models.md)

## 比较恢复误差前要固定的条件

**读数与输出。** 先说明哪些模型共享同一份读数，恢复规则能否获知真实模型，以及允许分别选择输出还是必须给出一个共同输出。

**误差尺度。** 若输出必须同时接近多个目标，需注明目标空间的范数、各目标的容许半径及放大倍数的定义。比较两种恢复规则时应使用相同的误差标准。

**低维检验。** 单个全观测模型可以分别限制行数、输出数量和检验空间维数。比较两个误差界时，需先固定允许的检验空间和恢复规则。

[基础模型与历版推导](C-models.md)

延伸阅读　[低秩恢复、代数次数与精确判定](../contents/new-notes.md#group-1)

## 分篇索引

本卷收录 136 篇，沿用原编号。

| 编号 | 研究文稿 |
| --- | --- |
| <a id="c01"></a>C01 | [随机符号误差与对抗性扰动下的统一恢复理论](../assets/UNIFORM-RECOVERY-SCOPE.md) |
| <a id="c02"></a>C02 | [用最高阶交错差恢复带权表，逐线负载的精确门槛](../assets/CONTRAST-RECOVERY.md) |
| <a id="c03"></a>C03 | [逐轴取分位数，在任意低阶交互背景下恢复异常](../assets/INTERACTION-RECOVERY.md) |
| <a id="c04"></a>C04 | [从未知的干净位置恢复稠密异常](../assets/BALANCED-RECOVERY.md) |
| <a id="c05"></a>C05 | [重标号测量的方差、反演与最少读数](../assets/ORBIT-MEASUREMENTS.md) |
| <a id="c06"></a>C06 | [从最高阶交错差到打包数的奇偶公式](../assets/STEINER-PARITY.md) |
| <a id="c07"></a>C07 | [随机符号下恢复任意幅度，所需干净位置的两侧界](../assets/RANDOM-RECOVERY.md) |
| <a id="c08"></a>C08 | [从标签分布直接求最优解码器](../assets/OPTIMAL-QUANTILES.md) |
| <a id="c09"></a>C09 | [从两点限制构造精确解码器及联合凸损失](../assets/OPTIMAL-LINEAR-RECOVERY.md) |
| <a id="c10"></a>C10 | [带任意异常的两参数拟合，排序求出精确最坏误差](../assets/OPTIMAL-TREND.md) |
| <a id="c11"></a>C11 | [共享测量边时的精确恢复与泊松临界窗口](../assets/GRAPH-SIGN-RECOVERY.md) |
| <a id="c12"></a>C12 | [独立标签下的有限样本最优恢复](../assets/OPTIMAL-REGULAR-SIGNS.md) |
| <a id="c13"></a>C13 | [任意线性背景的成功率与噪声放大曲线](../assets/OPTIMAL-SIGN-FAMILY.md) |
| <a id="c14"></a>C14 | [完全图能承受的最大改写数与最优噪声代价](../assets/COMPLETE-BUDGET.md) |
| <a id="c15"></a>C15 | [成对测量的有限概率界](../assets/REPEATED-MEASUREMENTS.md) |
| <a id="c16"></a>C16 | [预先设计成对测量，最少需要多少次](../assets/MEASUREMENT-DESIGN.md) |
| <a id="c17"></a>C17 | [百万点、95% 成功率的最小测量总数](../assets/MILLION-DESIGN.md) |
| <a id="c18"></a>C18 | [预先选点对，达到目标成功率最少要测多少次](../assets/MEASUREMENT-PLAN.md) |
| <a id="c19"></a>C19 | [给定点数和预算，构造一张测量图](../assets/CYCLE-DESIGN.md) |
| <a id="c20"></a>C20 | [二点割与不规则测量图的次数上界](../assets/PAIR-PRICES.md) |
| <a id="c21"></a>C21 | [预定测量预算的二阶公式](../assets/BUDGET-SERIES.md) |
| <a id="c23"></a>C23 | [拆边后最优恢复率不会下降](../assets/SPLIT-MEASUREMENTS.md) |
| <a id="c25"></a>C25 | [哪些线性读数可以替换或省去](../assets/LINEAR-SPLIT.md) |
| <a id="c26"></a>C26 | [重复线性测量只用正负计数求最优恢复率](../assets/COUNT-FAMILY.md) |
| <a id="c27"></a>C27 | [单次合计测量为什么可能胜过拆开的两次测量](../assets/SIGN-LAYERS.md) |
| <a id="c28"></a>C28 | [从重复读数的首项计数到二维与多项式采样设计](../assets/SIGN-LEADING.md) |
| <a id="c29"></a>C29 | [从容错目标反求最少测量次数](../assets/SAMPLE-ORDER.md) |
| <a id="c30"></a>C30 | [固定错误概率下，测量设计能把失败率降到多少](../assets/DIRECTION-BOUNDS.md) |
| <a id="c31"></a>C31 | [联合残差范数与逐项凸损失的恢复极限](../assets/JOINT-RESIDUAL.md) |
| <a id="c32"></a>C32 | [接近改写临界点时的最优失效率](../assets/RECOVERY-WINDOW.md) |
| <a id="c33"></a>C33 | [有序多项式测量的两遍精确恢复](../assets/POLYNOMIAL-STREAM.md) |
| <a id="c34"></a>C34 | [连续扰动下，多少条测量能区分两个真值](../assets/STABLE-VISIBILITY.md) |
| <a id="c35"></a>C35 | [含连续噪声的分组重测与整周期恢复](../assets/STABLE-HARMONIC.md) |
| <a id="c36"></a>C36 | [一条线性约束下，重测次数怎样分配](../assets/BALANCE-ALLOCATION.md) |
| <a id="c37"></a>C37 | [多条线性约束下，如何恢复同一组合法参数](../assets/PROPER-RECOVERY.md) |
| <a id="c38"></a>C38 | [相容输出的三个例子](../assets/PROPER-EXAMPLES.md) |
| <a id="c39"></a>C39 | [多约束恢复的临界改写比例与最优失败指数](../assets/PROPER-THRESHOLD.md) |
| <a id="c40"></a>C40 | [多约束恢复在临界改写量附近的最优成功率](../assets/PROPER-WINDOW.md) |
| <a id="c41"></a>C41 | [用最密诱导子图决定能承受多少次改写](../assets/DENSE-RECOVERY.md) |
| <a id="c42"></a>C42 | [临界中心的三角形常数与长圈的极值分布](../assets/TRIANGLE-WINDOW.md) |
| <a id="c43"></a>C43 | [相容恢复的临界波动和两侧中偏差](../assets/PROPER-DEVIATIONS.md) |
| <a id="c44"></a>C44 | [相容恢复的测量分配与超临界成功率](../assets/PROPER-DESIGN.md) |
| <a id="c45"></a>C45 | [四方向相容测量的最优分配](../assets/OCTAGON-DESIGN.md) |
| <a id="c46"></a>C46 | [四方向的有限样本保证和相容恢复算法](../assets/OCTAGON-FINITE.md) |
| <a id="c47"></a>C47 | [两个角色之间的分流何时可以消去](../assets/PROPER-EXCHANGE.md) |
| <a id="c48"></a>C48 | [从临界冲突图到最优成功率的可计算区间](../assets/PROPER-GAUSSIAN.md) |
| <a id="c49"></a>C49 | [用面上的递推计算高斯多面体概率](../assets/GAUSSIAN-FACES.md) |
| <a id="c50"></a>C50 | [从相对熵冲突得到有限失败率界和相容恢复器](../assets/PROPER-ENTROPY.md) |
| <a id="c51"></a>C51 | [用投影体积同时估计最优失败率的上下界](../assets/CONFLICT-VOLUME.md) |
| <a id="c52"></a>C52 | [用互补秩精确处理森林上的差测量](../assets/FOREST-RANKS.md) |
| <a id="c53"></a>C53 | [等长树的最优失败概率，含整数修正和改写规模的过渡](../assets/TREE-TAILS.md) |
| <a id="c54"></a>C54 | [任意有限差测量图的精确冲突判据和恢复器](../assets/GRAPH-ENVELOPE.md) |
| <a id="c55"></a>C55 | [哪些环会改变最优恢复的失败率](../assets/GRAPH-TAILS.md) |
| <a id="c56"></a>C56 | [加权正则网络的失败率，何时由分块决定，何时首项相同](../assets/REGULAR-TAILS.md) |
| <a id="c57"></a>C57 | [每点测量次数有上限时，怎样布图才达到最优量级](../assets/NETWORK-SCALES.md) |
| <a id="c58"></a>C58 | [循环相邻的有序队列怎样交错才能使加权代价最小](../assets/CHAIN-ORDER.md) |
| <a id="c59"></a>C59 | [零改写环形网络的最优首项与固定分组恢复](../assets/RING-LEADING.md) |
| <a id="c60"></a>C60 | [一条额外改写何时改变环形网络的最优排序](../assets/EDITED-RING.md) |
| <a id="c61"></a>C61 | [有滑动窗口的循环队列排序，有限状态定理与可复核最优证书](../assets/CYCLE-SCHEDULE.md) |
| <a id="c62"></a>C62 | [任意固定改写次数下等加权度单环的最优首项](../assets/PERIODIC-RING.md) |
| <a id="c63"></a>C63 | [能否把局部正态波动拼成守恒流，以及不能拼合时能省多少](../assets/FLOW-GRAM.md) |
| <a id="c64"></a>C64 | [由两个共用顶点构造严格优于合并秩的规则](../assets/TWO-CUT.md) |
| <a id="c65"></a>C65 | [独立块上的最优恢复，有限精确算法和相对误差保证](../assets/BLOCK-PLAN.md) |
| <a id="c66"></a>C66 | [重复单元何时不再改善最优恢复](../assets/BLOCK-TRANSFER.md) |
| <a id="c67"></a>C67 | [割点分解，有限冲突的局部充要条件](../assets/BLOCK-COVER.md) |
| <a id="c68"></a>C68 | [一条任意改写下的最短双环定理](../assets/UNIT-BICYCLE.md) |
| <a id="c69"></a>C69 | [正则网络最优失败率的首项，增长的改写次数与平方根尺度](../assets/FLOW-LIMIT.md) |
| <a id="c70"></a>C70 | [有割点和弱边时最优失败率的非零首项](../assets/BLOCK-LIMIT.md) |
| <a id="c71"></a>C71 | [每点有上限时的全局最优首项，两个三角形之间如何分配次数](../assets/OPTIMAL-BRIDGE.md) |
| <a id="c72"></a>C72 | [为什么不能把整数恢复门槛换成实数](../assets/BRIDGE-PHASE.md) |
| <a id="c73"></a>C73 | [从桥比例到实际读数，有限规则、风险区间和首项保证](../assets/BRIDGE-RECOVERY.md) |
| <a id="c74"></a>C74 | [有限改写下的逐行计价，怎样给所有恢复器做上下界](../assets/CYCLE-CHARGE.md) |
| <a id="c75"></a>C75 | [带符号方向的最优风险何时可以直接相加](../assets/PAIR-SEPARATION.md) |
| <a id="c76"></a>C76 | [限制测量方向种类时怎样分配全部读数](../assets/REPEAT-PLAN.md) |
| <a id="c77"></a>C77 | [重复多项式采样的分位数恢复](../assets/REPEAT-READ.md) |
| <a id="c78"></a>C78 | [重复测量中均分何时最优，何时必须调换](../assets/REPEAT-PHASE.md) |
| <a id="c79"></a>C79 | [读数只能追加时，预留多少余地才合适](../assets/REPEAT-PREFIX.md) |
| <a id="c80"></a>C80 | [非对称误差下的方向匹配与统一恢复](../assets/PAIR-MASS.md) |
| <a id="c81"></a>C81 | [赔率不同的方向何时也能精确合并](../assets/PAIR-TILT.md) |
| <a id="c82"></a>C82 | [非同分布读数的固定排名何时对所有规则最优](../assets/RANK-GUARD.md) |
| <a id="c83"></a>C83 | [用加权子集的换位界处理相关标签和排名区间](../assets/INTERVAL-MATCH.md) |
| <a id="c84"></a>C84 | [任意多份非均匀随机子集的无交耦合](../assets/SLICE-PACKING.md) |
| <a id="c85"></a>C85 | [隐藏的潜在故障位置与固定排名的尖锐门槛](../assets/HIDDEN-POOL.md) |
| <a id="c86"></a>C86 | [普通读数与特殊读数怎样合并才最优](../assets/BULK-RANK.md) |
| <a id="c87"></a>C87 | [事前固定保留位置会损失多少成功率](../assets/STATIC-GAP.md) |
| <a id="c88"></a>C88 | [两组可交换读数中，按排名取舍的最大优势](../assets/TWO-GROUP-GAP.md) |
| <a id="c89"></a>C89 | [多条改写限额同时生效时，怎样判断两份解释能否相遇](../assets/QUOTA-RANK.md) |
| <a id="c90"></a>C90 | [改写预算和分组方式如何改变固定排名的损失](../assets/GROUP-GAP.md) |
| <a id="c91"></a>C91 | [两组读数在任意改写预算下的阶梯规划](../assets/STAIR-RANK.md) |
| <a id="c92"></a>C92 | [按组扫描联合计数表的精确算法](../assets/SLICE-RANK.md) |
| <a id="c93"></a>C93 | [三组可交换读数的精确计算分界](../assets/THREE-GROUPS.md) |
| <a id="c94"></a>C94 | [两个任意长的读数组之外，多少个位置会改变计算难度](../assets/SHORT-GROUPS.md) |
| <a id="c95"></a>C95 | [三组恢复与任意二元二次评分的双向转换](../assets/PATH-REDUCTION.md) |
| <a id="c96"></a>C96 | [两组计数沿对角线扫描时，短组模式数怎样决定难度](../assets/COLOR-RANK.md) |
| <a id="c97"></a>C97 | [改写数、短组模式数和单行零数的共同时间界](../assets/COLOR-TABLE.md) |
| <a id="c98"></a>C98 | [未知误差半径的欧氏联合恢复](../assets/WEIGHTED-BALLS.md) |
| <a id="c99"></a>C99 | [三份解释共用读数的七条整数判据](../assets/SHARED-EDITS.md) |
| <a id="c100"></a>C100 | [多份解释的改写预算取整损失](../assets/EDIT-DISCREPANCY.md) |
| <a id="c101"></a>C101 | [由测量边界直接求欧氏联合恢复的最优成功率](../assets/JOINT-RAYS.md) |
| <a id="c102"></a>C102 | [只有一条线性关系时，欧氏联合恢复最多多付多少](../assets/ONE-RELATION.md) |
| <a id="c103"></a>C103 | [一个特殊坐标如何改变最优误差和证明长度](../assets/SPECIAL-COORDINATE.md) |
| <a id="c104"></a>C104 | [任意单条线性关系的带证书近似与坐标压缩](../assets/RELATION-APPROX.md) |
| <a id="c105"></a>C105 | [强制使用一个线性公式，欧氏恢复最坏会损失多少](../assets/LINEAR-PENALTY.md) |
| <a id="c106"></a>C106 | [固定测量数或独立冗余数时，线性恢复的最坏损失](../assets/REDUNDANCY-PRICE.md) |
| <a id="c107"></a>C107 | [多条关系的最优欧氏恢复可以预先制成连续分段线性表](../assets/RESIDUAL-FAN.md) |
| <a id="c108"></a>C108 | [多面体模型并存时的最优连续规则与全局稳定性](../assets/POLYHEDRAL-RULE.md) |
| <a id="c109"></a>C109 | [固定任意条独立关系时，全部坐标恢复的完全多项式近似](../assets/FIXED-RELATIONS.md) |
| <a id="c110"></a>C110 | [用可达残差代替全部盒角](../assets/RELATION-STATES.md) |
| <a id="c111"></a>C111 | [未知误差尺度下的欧氏恢复](../assets/EUCLIDEAN-RECOVERY-RESULTS.md) |
| <a id="c112"></a>C112 | [只比较相对差值时，检验少量解释的精确代价](../assets/SHORT-CYCLES.md) |
| <a id="c113"></a>C113 | [从目标方向构造统一恢复规则](../assets/TARGET-NORMALS.md) |
| <a id="c114"></a>C114 | [不等尺度、多模型与任意重复次数的联合恢复](../assets/GROUPED-LIFT.md) |
| <a id="c115"></a>C115 | [多种模型、未知误差尺度与跨空间最优恢复](../assets/ADAPTIVE-LIFT.md) |
| <a id="c116"></a>C116 | [两个模型的最优恢复常数能有多高的代数次数](../assets/ALGEBRAIC-LIFT.md) |
| <a id="c117"></a>C117 | [跨赋范空间的最优恢复与同读数解释数](../assets/UNIVERSAL-LIFT.md) |
| <a id="c118"></a>C118 | [未知尺度下的模型数锐界与直接读数算法](../assets/RANK-LIFT.md) |
| <a id="c119"></a>C119 | [把恢复算法从一种范数迁移到另一种范数](../assets/SPACE-TRANSFER.md) |
| <a id="c120"></a>C120 | [给定全部半径后，哪些球交检查就够了](../assets/BALL-TESTS.md) |
| <a id="c121"></a>C121 | [固定半径的快速算法和线性大小的选组计划](../assets/FAST-BALLS.md) |
| <a id="c122"></a>C122 | [新增一批球，原来的最坏保证会不会变差](../assets/BALL-EXTENSIONS.md) |
| <a id="c123"></a>C123 | [多个耦合输出，低维检验能保证到什么程度](../assets/OUTPUT-RANK.md) |
| <a id="c124"></a>C124 | [给定方向，几个系数能使消去关系唯一](../assets/DIRECTION-RANK.md) |
| <a id="c125"></a>C125 | [给定目标范数，低维恢复规则怎样组合](../assets/VOLUME-RANK.md) |
| <a id="c126"></a>C126 | [双向坐标范数的完整损失公式与共同均值不等式](../assets/SPOKE-RANK.md) |
| <a id="c127"></a>C127 | [低维检验何时完全无损，至少几个输出会暴露差距](../assets/EXACT-BLOCKS.md) |
| <a id="c128"></a>C128 | [所有测量方案的最坏维数损失，能由多大一道题达到](../assets/COMPACT-RANK.md) |
| <a id="c129"></a>C129 | [从指定测试维数到指定目标维数](../assets/DIMENSION-RATIO.md) |
| <a id="c130"></a>C130 | [用对称矩阵证明低维恢复的精确值](../assets/RANK-PENCIL.md) |
| <a id="c131"></a>C131 | [零和截面上，矩阵上界与真实值相差多少](../assets/PENCIL-PROFILE.md) |
| <a id="c132"></a>C132 | [一道题在所有低维实范数中的代价](../assets/RANK-SLICE.md) |
| <a id="c133"></a>C133 | [固定测量方向与输出关系，反求最难的目标](../assets/TARGET-ENVELOPE.md) |
| <a id="c134"></a>C134 | [把所有可能的核方向分区，逐区证明恢复上界](../assets/KERNEL-COVER.md) |
| <a id="c135"></a>C135 | [五行有理恢复题怎样实现任意正实代数数](../assets/MOMENT-FACE.md) |
| <a id="c136"></a>C136 | [五行恢复题中的二元多项式与半正定表示障碍](../assets/MOMENT-SURFACE.md) |
| <a id="c137"></a>C137 | [全观测恢复的多元多项式构造](../assets/RANK-POLYNOMIAL.md) |
| <a id="c138"></a>C138 | [有理全观测恢复值的代数次数](../assets/RANK-DEGREE.md) |

[返回分册目录](README.md)
