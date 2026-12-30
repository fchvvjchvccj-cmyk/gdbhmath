# 数学资产图谱 · 从项目原题到独立引理

整理　**Le Cao**　·　[首页](../README.md) · [总索引](README.md) · [专题综述与选题](contents/overview.md)

2026-12-18　·　[数学资产库](MATH-ASSETS.md)　·　[原始材料与声明目录](asset-sources/README.md)　·　[有限复核范围](#finite)

本轮收录 80 篇，分为 12 组。选取标准是能独立写出输入、结论、论证和适用边界。同一证明的分片、参数扫描与复现日志留在[来源目录](asset-sources/README.md)。专题间有依赖时，正文给出所用的结论。

**核验口径**　本表第三列按正文逐项做纸面复核，列出左右证明成败的步骤。包括已有命题的重述、替代证明、一般化及反例，不作外部首创判断。引用 Lean 是为了定位原声明，凡改变假设、常数或对象的推广均按纸面论证处理。本轮未能连接项目计算环境，未运行有限复核或重编 Lean。来源中的大规模枚举和数值界没有作为本轮实测结果。

## 2026 年 12 月 27 日补充

以下补充另计，核验范围见各自的研究记录。

| 适用输入 | 方法 | 复核 |
| --- | --- | --- |
| 多条正奇数一次式同时受数位条件限制 | [数位筛、逐素因子权与允许位数](assets/DIGITAL-SIEVE.md) · [输入式子选参数](../tools/digital_sieve/README.md) | [两套积分、八份样本证书与 Lean 有限引理](worklog/2026-12-27-digital-sieve.md) |
| 全表大多数位置都是异常，幅度不受限 | [未知干净点的精确证书](assets/BALANCED-RECOVERY.md) | [独立随机符号的充分界和必要界](assets/RANDOM-RECOVERY.md) |
| 逐行筛权、数位阈值、凸包见证或指定颜色配额 | [OpenAI 数学库与四类问题的对照及推论](assets/OPENAI-FOUR-LINES.md) | [有理区间、见证压缩、素数配对与掩码枚举](worklog/2026-12-27-openai-four-lines.md) |
| 约数截点、混合斜率、整批边受损或任意数位事件 | [不交矩形的二次变差、交错列、路径批次与汉明邻域](assets/OPENAI-VARIATION.md) | [四类独立检查](worklog/2026-12-27-openai-variation.md) |
| 合数对计数、二次根配对、数位约束或固定邻居重测 | [一次标记的双向筛界、奇周期表长、间隔权及重测窗口](assets/OPENAI-MARKED.md) | [常数、行列式及局部概率复算](worklog/2026-12-27-openai-marked.md) |
| 四因子互补、决定树叶上打分、总测量次数或禁差负担 | [短窗例外界、混合数位筛、三邻居图与两种公共基](assets/OPENAI-DUAL.md) | [有理余量、图构造与计数复核](worklog/2026-12-27-openai-dual.md) |
| 依互补对分段、整数格点指数权、三邻居次项或多重冲突 | [分段标记、整数格逼近和两种图估计](assets/OPENAI-CONDITIONAL.md) | [有理余量、交错点与小割复算](worklog/2026-12-27-openai-conditional.md) |
| 需要判断恢复定理的假设和适用边界 | [随机符号误差与对抗性扰动下的统一恢复（独立分享版）](assets/UNIFORM-RECOVERY-SCOPE.md) | [距离判据与受限测量的证明](assets/SAMPLE-ORDER.md) |
| 组内有未知常数，符号可相关、幅度任意 | [最优分位数和精确极限](assets/OPTIMAL-QUANTILES.md) | [联合计数、带改写预算的例子](worklog/2026-12-27-recovery-geometry.md) |
| 线性目标、稀疏向量、多个凸模型或区间标签 | [精确最坏误差、全半径解码与凸损失](assets/OPTIMAL-LINEAR-RECOVERY.md) | [有理数见证与独立核验](worklog/2026-12-27-recovery-geometry.md) |
| 直线、截距、外推或两参数线性拟合中有任意异常值 | [最优放大倍数与排序算法](assets/OPTIMAL-TREND.md) | [一万点实测](worklog/2026-12-27-recovery-geometry.md) |
| 只观测顶点间的差，多处读数共用端点 | [全割判据、流证书和泊松临界窗口](assets/GRAPH-SIGN-RECOVERY.md) | [小图穷举和随机图验证](worklog/2026-12-27-recovery-geometry.md) |
| 独立异质标签下的有限图、区间和、流及可缩放的线性模型 | [最优两侧代价、仙人掌图等号与路径压缩](assets/OPTIMAL-REGULAR-SIGNS.md) | [六点以内的连通图全集和万点路径](worklog/2026-12-27-recovery-geometry.md) |
| 误差符号相关、目标任意、既有改写又有连续噪声 | [任意线性观测的最优成功率与误差曲线](assets/OPTIMAL-SIGN-FAMILY.md) | [小图与独立规划核对](worklog/2026-12-27-recovery-geometry.md) |
| 多条线性读数替换一条，或网络和守恒表需要压缩费用 | [偶支撑覆盖与无损删行](assets/LINEAR-SPLIT.md) · [拆分反例和概率分界](assets/SIGN-LAYERS.md) | [正则替换、反例证明及整表计数](worklog/2026-12-27-recovery-geometry.md) |
| 重复读数按组交换，允许相关计数、改写及连续扰动 | [按计数选最优族与排序解码](assets/COUNT-FAMILY.md) | [小例全展开和百万条实际输入](worklog/2026-12-27-recovery-geometry.md) |
| 允许选择测量方向或采样次数，要求失效率达到指定阶数 | [分组首项与选点](assets/SIGN-LEADING.md) · [精确预算和多项式恢复](assets/SAMPLE-ORDER.md) | [Lean 预算公式、分配与插值核验](worklog/2026-12-27-recovery-geometry.md) |
| 给定单向错误概率和改写数，比较任意实线性设计 | [固定维数的最优失败率量级和多方向有限界](assets/DIRECTION-BOUNDS.md) | [二维整表、高维计数和百万次测量的大整数核对](worklog/2026-12-27-recovery-geometry.md) |
| 完全图承受最大改写数，仍需估计所有点对的差 | [最优匹配计数、短路径中位数和大图查界](assets/COMPLETE-BUDGET.md) | [101 点解码与百万点概率界](worklog/2026-12-27-recovery-geometry.md) |
| 同一对可以反复测量，想知道任意算法的上限 | [经过第三点拆边和最紧树上界](assets/SPLIT-MEASUREMENTS.md) | [固定邻居的重测轮数](assets/REPEATED-MEASUREMENTS.md) |
| 事先选择测量点对，优化总次数或每点次数 | [奇数度分配、辅助点和渐近最优设计](assets/MEASUREMENT-DESIGN.md) | [百万点、成功率 95% 的最小总次数](assets/MILLION-DESIGN.md) |
| 给定点数、出错率和目标成功率，直接找最少次数 | [测量规划器和 17 个精确例子](assets/MEASUREMENT-PLAN.md) | [循环图步长、谱和超大规模存在性证书](assets/CYCLE-DESIGN.md) |
| 重复测同一对的代价有多大，次数如何分配 | [二点割与不规则图的端点计费](assets/PAIR-PRICES.md) | [临界预算精确到二阶的公式](assets/BUDGET-SERIES.md) |
| 只能重标号后测总分，或需要严格超过均值 | [交数、方差和最少读数](assets/ORBIT-MEASUREMENTS.md) | [公式、实例与复算](worklog/2026-12-27-cross-family.md) |
| 各背景项只看少数坐标，异常可占每条线近一半 | [坐标替换和逐轴分位数](assets/INTERACTION-RECOVERY.md) | [八点设计、Lean 与大表整数复核](worklog/2026-12-27-cross-family.md) |
| 有限表中的逐线稀疏异常，背景各项均漏掉至少一轴 | [交错差、恢复门槛与噪声证书](assets/CONTRAST-RECOVERY.md) | [跨题实验与 Lean 定理](worklog/2026-12-27-cross-family.md) |
| 各阶集合族中的不共面打包 | [整数分层与共享面的奇偶性](assets/STEINER-PARITY.md) | [从纠错到打包见证](worklog/2026-12-27-cross-family.md) |
| 多组局部统计要求同时配平 | [有界配平](assets/BOUNDED-CALIBRATION.md) | [三个门槛](worklog/2026-12-27-calibration.md) |
| 多模数计数相等，估计跨度 | [单位根重数](assets/CYCLOTOMIC-MULTIPLICITY.md) | [整数证书](worklog/2026-12-27-multiplicity.md) |
| 从完整余类直方图恢复原表 | [余类逐行恢复](assets/RESIDUE-RECOVERY.md) | [解码与复核](worklog/2026-12-27-recovery.md) |

## 2026 年 12 月 29 日专题汇编

[五项研究的定理、证明与适用范围](five-research/README.md)按适用条件整理五组成果。以下补入此前未单列的原稿。集合分拆与图论另见[分拆选用指南](assets/PARTITION-CUT-GUIDE.md)，筛法奇偶性另见 [C0019](conjectures/C0019.md)。复算范围按[工作日志](worklog/README.md)逐项区分。

| 适用问题 | 专题推导 |
| --- | --- |
| 有序配对 | [定理汇编](assets/RAINBOW-THEOREMS.md) · [坐标与拼接](assets/RAINBOW-COORDINATES.md) · [混合环](assets/RAINBOW-CYCLES.md) · [五行分类](assets/RAINBOW-ORDERED-BLOCKS.md) · [路径压缩](assets/RAINBOW-PATHS.md) |
| 代数计数与在线删表 | [连续幂斜率](assets/RAINBOW-POWER-FOUR.md) · [格点二阶矩](assets/RAINBOW-SECOND-MOMENTS.md) · [自由斜率](assets/RAINBOW-TRANSFER.md) · [在线保留量](assets/RAINBOW-ONLINE-PRICES.md) |
| 共用表的延伸数 | [拼接条件](assets/RAINBOW-GLUING.md) · [矩形宽度](assets/RAINBOW-BOX-WIDTH.md) · [放大构造](assets/RAINBOW-BOX-CONSTRUCTIONS.md) · [末组余量](assets/RAINBOW-TERMINAL.md) |
| 共享名额与临界容量 | [最坏删法](assets/RAINBOW-SHARED-CAPACITY.md) · [五百人算例](assets/RAINBOW-FIVE-HUNDRED.md) · [档位次序](assets/RAINBOW-CAPACITY-ORDER.md) · [链证书](assets/RAINBOW-CAPACITY-CHAINS.md) · [临界名额](assets/RAINBOW-CAPACITY-THRESHOLD.md) |
| 分层限额 | [正反顺序](assets/RAINBOW-OPPOSITE-ORDERS.md) · [层状族判据](assets/RAINBOW-LAMINAR.md) · [四条顺序](assets/RAINBOW-FOUR-ORDERS.md) · [异型分区](assets/RAINBOW-DISTRICT-ORDERS.md) |
| 一般实矩阵和多项式测量 | [联合残差范数](assets/JOINT-RESIDUAL.md) · [临界失效率](assets/RECOVERY-WINDOW.md) · [两遍解码](assets/POLYNOMIAL-STREAM.md) |
| 有界连续扰动 | [可见数](assets/STABLE-VISIBILITY.md) · [分组重测](assets/STABLE-HARMONIC.md) · [最优分配](assets/BALANCE-ALLOCATION.md) |
| 多约束的共同输出 | [相容性判据](assets/PROPER-RECOVERY.md) · [三组实例](assets/PROPER-EXAMPLES.md) · [临界比例与失败指数](assets/PROPER-THRESHOLD.md) |
| 相容恢复临界窗口 | [高斯变分](assets/PROPER-WINDOW.md) · [最密子图](assets/DENSE-RECOVERY.md) · [三角形与长圈](assets/TRIANGLE-WINDOW.md) |
| 数位检验 | [允许位数](assets/DIGITAL-FAMILY.md) · [固定分母](assets/DIGITAL-TRANSFER.md) · [频率估计](assets/DIGITAL-FREQUENCIES.md) · [相邻变化](assets/DIGITAL-GAPS.md) · [阈值事件](assets/DIGITAL-TESTS.md) |
| 总高度筛权 | [等额扣分](assets/DIGITAL-CAP.md) · [最优整数限额](assets/DIGITAL-THRESHOLDS.md) · [高维渐近展开](assets/DIGITAL-AIRY.md) |
| 逐素因子筛权 | [系数选择](assets/DIGITAL-FACTORS.md) · [幂和构造](assets/DIGITAL-POWERS.md) · [有限计数矩阵](assets/DIGITAL-SPECTRUM.md) · [平方根项](assets/DIGITAL-CONSTANT.md) |
| 更换分布 | [自适应读位](assets/DIGITAL-MIXED.md) · [相关分布](assets/DIGITAL-TILT.md) · [独立偏置](assets/DIGITAL-PRODUCT.md) · [相互作用图](assets/DIGITAL-GIBBS.md) |
| 连续区间上的指数权 | [相对逼近](assets/DIGITAL-RELATIVE.md) · [接触阶](assets/DIGITAL-CONTACT.md) · [多峰极限](assets/DIGITAL-LOCAL.md) · [大次数判定](assets/DIGITAL-CAYLEY.md) |
| 整数格上的指数权 | [临界曲线](assets/DIGITAL-LATTICE.md) · [次数证书](assets/DIGITAL-LATTICE-CERT.md) · [有理夹逼](assets/DIGITAL-CURVE.md) · [共同尺度](assets/DIGITAL-SCALING.md) |
| 投影损失 | [线性次数](assets/DIGITAL-EDGE.md) · [三对角矩阵](assets/DIGITAL-PROJECTION.md) · [实际点集](assets/DIGITAL-CENTERED.md) · [有限投影压缩](assets/DIGITAL-COMPRESSED.md) |
| 评分次数随规模变化 | [固定次数](assets/DIGITAL-WINDOW.md) · [线性余量](assets/DIGITAL-SHARP.md) · [统一尾部](assets/DIGITAL-UNIFORM.md) · [全次数判据](assets/DIGITAL-ALL-DEGREES.md) · [最坏构造](assets/DIGITAL-COMPENSATION.md) |
| 按汉明重量分层 | [全层判据](assets/DIGITAL-LAYERS.md) · [降次乘数](assets/DIGITAL-LAYER-PRICE.md) · [多段区间](assets/DIGITAL-LAYER-BANDS.md) |

## 按问题选入口

- **选不出整数组合。** 先排查[分数可行性](assets/QUOTA-PREFIX.md)，再看[强制物件](assets/FORCED-OMISSION.md)和[奇偶孔洞](assets/MARK-PARITY-GAP.md)。若已知二值读数，可直接算[最小双占数](assets/MARK-DISTANCE.md)。
- **想证明计数不能太大。** 先选[覆盖与碰撞](assets/PATCH-COLLISIONS.md)或[纤维剥离](assets/FIBER-PEELING.md)，再按实际输入选择[整数重数尾界](assets/INTEGER-MULTIPLICITY-TAIL.md)或[连续阈值的高阶矩界](assets/LAYER-MOMENT.md)。
- **担心观测不够。** 从[完全相同的边际](assets/PARITY-FIBER.md)和[共享偏差](assets/SHARED-BIAS-RADIUS.md)找反例。若有已知锚点，可用[强度的奇差恢复](assets/ANCHOR-DIFFRACTION.md)。有生成步长时再试[倍频校正](assets/PHASE-CORRECTION.md)。
- **需要独立复核。** 先明确[循环卷积何时绕回](assets/MOMENT-NO-WRAP.md)，再处理[中点修正](assets/MASKED-CONVOLUTION.md)、[有理阈值](assets/RECIPROCAL-ROUNDING.md)与[对数外包](assets/POWER-BOX.md)。

[1　定长和值与多组分配（8）](#group-1)

[2　横截、有限域染色与超图分拆（7）](#group-2)

[3　禁子集和、倒数和与证书（9）](#group-3)

[4　六阶能量、碰撞计数与格点（9）](#group-4)

[5　循环覆盖与孤独跑者（6）](#group-5)

[6　Lucas 递推、幂表与代数恒等式（6）](#group-6)

[7　有限查询、逐位运算与批量检验（6）](#group-7)

[8　素数幂计数与数值证书（4）](#group-8)

[9　整数恢复、分块与共享误差（6）](#group-9)

[10　衍射、双谱与反射算子（7）](#group-10)

[11　随机删点、筛权读数与独立校验（6）](#group-11)

[12　跨题复用的代数与极值引理（6）](#group-12)

<a id="group-1"></a>

## 1　定长和值与多组分配

| 笔记 | 可复用的结论 | 纸面复核要点 |
|---|---|---|
| [不等大小的分组只要检查一条前缀链](assets/QUOTA-PREFIX.md) | 分数分配的充要判据，以及能指明哪一批组冲突的排序法 | 排序只用于查可行性。比较支撑函数时必须对费用重新排序。 |
| [带不对称容差的整数目标修正](assets/QUOTA-BOX.md) | 先算目标本身最少要改多少，再单独处理整件分组 | 所有未升满的坐标都落入紧集之并，补集上界给出最后所需的下界。 |
| [只交换数值相邻的两项，如何控制所有组的误差](assets/SWAP-DISCREPANCY.md) | 分组误差最多为组数减一乘最大间距的一半，允许负整数 | 误差切口若大于最大数值间距，高误差组只能占最小的一段，和的符号矛盾。 |
| [从接近最小的子批和值锁定必须使用的物件](assets/FORCED-OMISSION.md) | 总和与前缀强制条件相撞，即使所有和值界严格也能无解 | 七件总和 28，目标总和 24。剩下的 4 与唯一的低端表示冲突。 |
| [两套匹配怎样按任意比例接合](assets/MATCHING-INTERPOLATION.md) | 无交替圈时每种混合数都可达，可用于相邻和值插值 | 蓝多路径的部分前缀不超支，整条完成后才能抵消红多路径的额外一条。 |
| [删点破坏定和数对时怎样扣回重复损失](assets/REFLECTION-REBATE.md) | 精确分清无效删除、双删和中心自配 | 自配中心先剔除，双删两端只退一对，不能同时当作两个无效删除。 |
| [同时移动两个端点后的定长子集和有几段](assets/TWO-END-SUMS.md) | 四个区间给出全覆盖的精确条件，也能直接读出每个缺口 | 中间两层可能互换顺序，四层相接需要同时检查三个条件。 |
| [偶数个不同整数凑定和的精确抗删除次数](assets/ROBUST-EVEN-SUMS.md) | 两端余量的较小者除以项数后下取整，得到最大可承受删点数 | 窗口右移后平移整个项数，端点恰好相遇。等长中心情形单独处理。 |

<a id="group-2"></a>

## 2　横截、有限域染色与超图分拆

| 笔记 | 可复用的结论 | 纸面复核要点 |
|---|---|---|
| [用局部权重保证每一组都拿到不同代表](assets/INCIDENCE-PRICES.md) | 需求不等、候选重叠时的 Hall 证书 | 复制需求后对任意部分副本也要计入其涉及的完整组，候选并集保持不变。 |
| [把互斥块压成点再选独立横截](assets/CONFLICT-BLOCKS.md) | 最大跨组度一的推广与临界反例 | 按不同块数分配权重。多个同组点落在一块时不能重复记数。 |
| [抛物线染色迫使每个非零差至少出现三次](assets/PARABOLA-DIFFERENCES.md) | 用两个平方平移的交叠排除过小的省略截距集 | 非零差给出恰好域阶减一组有序解，每个交点至多对应四组解。 |
| [单色团外缺失的颜色必须由外部边支付](assets/FOREIGN-PALETTE.md) | 按外点数给出公共缺色上界及满团的二选一结构 | 公共缺色只能由外点内部边补齐。满团的额外一条边可用原团色。 |
| [完全子超图分拆的精确节省量](assets/CLIQUE-SAVINGS.md) | 把部件数优化变成边不交打包，并用极值数夹住答案 | 分拆可逆地还原为大团打包与所有剩余单边，节省量是每团边数减一。 |
| [一条边至多服务两团时的精确覆盖对偶](assets/PAIR-COVER-DUAL.md) | 最小击中数等于团数减去冲突图最大匹配数 | 把集合指派到击中点后，双重指派必然互不共点。三重出现是失效边界。 |
| [按共面次数分层的击中集预算](assets/LAYERED-HITTING.md) | 以每层剩余规模加权，精确找回高重数覆盖的节省 | 四重以上先按至少四次结算，三重层与二重层用不同的剩余图界。 |

<a id="group-3"></a>

## 3　禁子集和、倒数和与证书

| 笔记 | 可复用的结论 | 纸面复核要点 |
|---|---|---|
| [有限合法种子的最优超递增续接](assets/GEOMETRIC-CONTINUATION.md) | 严格倒数和阈值只需有限见证，几何尾项还能给出定量余量 | 当前总和加一逐步至少翻倍。严格阈值允许取有限前缀。 |
| [可达和位图允许向哪一边出错](assets/ONE-SIDED-BITSET.md) | 超集位图足以认证合法性，并能安全截断与分批续扫 | 正性保证截断的高位不会重新成为低位，扩容则必须补足历史。 |
| [把倒数和阈值变成可复核的整数比较](assets/RECIPROCAL-ROUNDING.md) | 上下双向余数界、严格阈值和自适应精度停止条件 | 余数只要有一个非零，整数下界取等也可证明严格超过阈值。 |
| [多组等差段的组距与偏移分离](assets/OFFSET-HULL.md) | 把重复试组距改为一次与组距无关的二维极值递推 | 固定取数后同组最左和最右列分别给出两端。区间内部仍可能有洞。 |
| [两段共用一次删除清单的分支原理](assets/SHARED-DELETIONS.md) | 允许每种删法有自己的交点，避免同时扣两次最坏损失 | 88 与 99 分属两种删除情形，所用区间来自原文的输入引理。 |
| [不同项数的下标和怎样拼成连续整数段](assets/CARRY-BRIDGE.md) | 区分相邻与重叠，准确计算进位时遗漏的整数个数 | 新增起点位移先减去多余宽度。整段宽度比整数点数少一。 |
| [等差骨架的存活差如何封锁整个禁区](assets/DIFFERENCE-VETO.md) | 将逐点排除换成差图路径的精确最小删点数 | 差图按余类分解为路径，隔点删除和不交相邻配对给出同一阈值。 |
| [带高度截止的区间族有一个最小面积预算](assets/AREA-DUAL.md) | 用逆包络给出最优非增势函数，并说明区间有空隙时如何结算 | 右端下和从下逼近包络积分，空隙依赖势函数非增。 |
| [倒数和下界怎样倒推出第几个入选下标](assets/RANK-MASS.md) | 把权重证据转成逐秩位置上限，可用半格对数界快速排除 | 已知基数时尾段恰取总数减秩再加一项，半格积分取上界。 |

<a id="group-4"></a>

## 4　六阶能量、碰撞计数与格点

| 笔记 | 可复用的结论 | 纸面复核要点 |
|---|---|---|
| [看完数据再选覆盖块，何时仍能用碰撞数作界](assets/PATCH-COLLISIONS.md) | 允许覆盖重叠、权重不一和分块次序依赖数据 | 先将重叠点唯一归组才可累加内部有序对，异点关系要加回对角。 |
| [坏纤维可以反复删，损失却只按投影数计](assets/FIBER-PEELING.md) | 允许一个投影上的删除破坏另一个投影刚满足的条件 | 同一投影每个值只能负责一次删除，重组不会改变坏纤维。 |
| [不同素分母标签的近碰撞何时只能来自重排](assets/PRIME-LABEL-GAP.md) | 用实际出现的不同分母乘积代替统一的十二次幂 | 重数差严格小于对应分母。九项同和反例同时保持长度与和。 |
| [混合标签的碰撞能量为何不超过某个纯标签](assets/ENERGY-SYMMETRIZE.md) | 复制标签不降低极大值，换到同一张表即可达最大值 | 复制两种标签中的任一种都仍在最大值处，只要同一表库可用。 |
| [从精确碰撞推到带误差的全部近碰撞](assets/COLLISION-KERNEL.md) | 核可求和时只付一个常数，截断误差来自两个方向 | 核按带符号差求和。下取整误差在开端点处需用上取整减一。 |
| [离散 Fourier 矩究竟数到了哪些碰撞](assets/MOMENT-NO-WRAP.md) | 模数临界处的绕回误差、重数保留与非负上界 | 临界模数只多出两个极端常值行方向，重数按有序行相乘。 |
| [大值计数到截断高阶矩的三种临界行为](assets/LAYER-MOMENT.md) | 用连续层积分保留阈值边界，直接读出十二次矩损失 | 连续积分必须加上阈值底座，七次尾数界配六次矩得到线性损失。 |
| [近似公共零点如何迫使整数行列式消失](assets/WEIGHTED-DETERMINANT.md) | 用最大系数所在行承受求值误差，并跟踪非均匀列尺度 | 替换行后其他行项因重复而消失。整数消失判据必须严格小于一。 |
| [两两行列式有公因子时的半平面格点数量界](assets/INDEXED-AREA.md) | 由最大面积平行四边形和陪集数得到线性界，允许同射线多点 | 用生成格的余体积除最大行列式，正半面确保正负副本不交。 |

<a id="group-5"></a>

## 5　循环覆盖与孤独跑者

| 笔记 | 可复用的结论 | 纸面复核要点 |
|---|---|---|
| [用两两交数反推某一行必有多少私有点](assets/PRIVATE-POINTS.md) | 高重数只需集中到少数点，就能算出排除阈值 | 余量 14 集中为 10 与 4 只给出交数上界 138，139 是另外的输入。 |
| [循环窗口只需保留哪些起点](assets/CYCLIC-OFFSETS.md) | 短窗极大命中集的唯一代表与可同时删除的支配规则 | 相异起点互含将要求两段正向距离之和至少为一整圈，单候选例外保留。 |
| [一整组候选作为首行时怎样一次排除](assets/SUFFIX-GAIN.md) | 公共部分、方向互斥和低收益截断可以同时使用 | 后续可用点只扣共同部分，需求量则扣首行全部收益。 |
| [按方向计费的覆盖证书与分数可行性](assets/WEIGHTED-DIRECTION-COVER.md) | 所有非负点权检验通过究竟说明什么 | 非负分离方向刻画分数可行。两个三角形给出整数缺口。 |
| [离散避让点数怎样转成连续时间测度](assets/GRID-LIFT.md) | 带辅助速度和任意相位的分层换元公式 | 每个固定层都要重新使用对任意相位成立的网格界。 |
| [两条循环等差窗口的交数表及两个校验恒等式](assets/WINDOW-INTERSECTIONS.md) | 方向归一化以后只需计算一个差的频数表 | 交换两列要同时反向并除以方向比，差频总数为窗口长度的平方。 |

<a id="group-6"></a>

## 6　Lucas 递推、幂表与代数恒等式

| 笔记 | 可复用的结论 | 纸面复核要点 |
|---|---|---|
| [差的阶两两互素时，见证图一定是森林](assets/ORDER-FOREST.md) | 从每个阶只取一条边，得到最少见证顶点数和取等构造 | 圈上消去其他阶需要两两互素。模六三角形给出失效例子。 |
| [平方迹的全部歧义及其消除条件](assets/SQUARED-TRACE.md) | 把符号与取逆两重对称分开，刻画至多四元的纤维 | 先分解迹差再分解平方差，模十五有零因子时不能逐因子判零。 |
| [什么时候连续平方不会继续合并起点](assets/SQUARING-ORBITS.md) | 去掉符号后仍保持单射的精确群阶条件 | 奇数阶像集上的平方为双射，模五第二轮出现新合并。 |
| [二次范数曲线上的双角更新只需两次平方](assets/NORM-DOUBLING.md) | 给出任意参数的无除法恒等式与偏离曲线时的误差 | 将偏差代回两次平方后，核对交叉项与残差平方项符号。 |
| [共分母下怎样证明一个新读数不能免费线性合成](assets/RATIONAL-HEIGHT.md) | 用既约高度排除仿射重用，区分形式恒等式与有限点相等 | 约分只能降低高度。有限域取值相同不保证形式有理函数相同。 |
| [一张平方表服务哪些指数，能节省多少乘法](assets/SHARED-POWER-TABLE.md) | 分开记最高位费用和各输出的非零位合并费用 | 公共子块本身只生成一次，须扣除其预处理费用。 |

<a id="group-7"></a>

## 7　有限查询、逐位运算与批量检验

| 笔记 | 可复用的结论 | 纸面复核要点 |
|---|---|---|
| [只跟踪首次偏离，怎样计数整棵自适应判定树](assets/EXCEPTION-PATH.md) | 普通判零次数只付线性代价，任意布尔查询付分支代价 | 首次命中后其下全部输入已计费，普通二分才复制剩余预算。 |
| [非恒定有理读数拉回有限异常集的成本](assets/FIBER-PULLBACK.md) | 不先消分母也能处理重根与不定点 | 共享根按公因子一次计入，不把不定点自动当成商的合法输入。 |
| [交换环上用一棵首一多项式树同时验证所有取值可逆](assets/MONIC-SWEEP.md) | 不用插值，也不要求采样点差可逆 | 子模整除父模，环上没有点差可逆假设。单位积的逆可逐项构造。 |
| [带负常数的逐位加法怎样只用非负进位表](assets/BIASED-CARRY.md) | 任意进制的偏置编码与位数无关的不变量 | 每步真实进位等于编码减固定偏置，末位不能无故丢弃。 |
| [高位一开始相同，至少要跨切口传多少信息](assets/CUT-TRANSCRIPT.md) | 把算术上的输出分离与机器模型中的控制字容量分开 | 同高位初态和同控制序列决定同输出，随机带须独立于输入。 |
| [多条同余筛选的间距与窗口容量](assets/COUPLED-SPACING.md) | 模数共享因子时先判相容，再用最小公倍数计算密度 | 先验最大公因子整除条件，周期是最小公倍数。 |

<a id="group-8"></a>

## 8　素数幂计数与数值证书

| 笔记 | 可复用的结论 | 纸面复核要点 |
|---|---|---|
| [用两个交叉端点控制全窗的平方根误差](assets/MONOTONE-MASS-WINDOW.md) | 正部平方消除根号，保留正确端点与整数舍入方向 | 偏高方向取左端，偏低取右端，先截断负部再平方。 |
| [不展开巨幂，怎样用整数尾数认证对数](assets/POWER-BOX.md) | 重复平方、向外舍入与可从末态读取的误差界 | 每次裁掉的尾数位必须加到翻倍后的指数里，上端向外取整。 |
| [只数普通素数，单列高次幂，仍能夹住对数质量](assets/PRIME-POWER-BINS.md) | 把昂贵的逐项对数改成每段两个端点与少量幂底数 | 高次幂只贡献底数对数。8 和 9 各计一项。 |
| [分段筛只存一个素因子就能恢复所有素数幂跳点](assets/POWER-JUMPS.md) | 筛标记可覆盖写，零标记与区间左端须满足不同条件 | 未标记的合数会与其最小素因子矛盾，0 和 1 必须排除。 |

<a id="group-9"></a>

## 9　整数恢复、分块与共享误差

| 笔记 | 可复用的结论 | 纸面复核要点 |
|---|---|---|
| [一个二值读数怎样精确抬高最少双占数](assets/MARK-DISTANCE.md) | 从最近的最小层实现出发，统一处理区间外与内部的洞 | 降配对与升读数分别给两个方向，第二步不需要最小层连续。 |
| [饱和双边槽的奇偶洞和精确松弛代价](assets/MARK-PARITY-GAP.md) | 一个附加整数读数使凸包与整数最优恰差一的充要条件 | 凸包先取还是后取决定奇偶洞是否保留，平台内差值至多一。 |
| [重复测量何时完全不能降低最坏误差](assets/SHARED-BIAS-RADIUS.md) | 共享输入偏差的精确二点半径与输出端共偏置的差别 | 两种假设各自允许一份偏差，单个假设内所有通道共用它。 |
| [只允许补一位时，怎样逐行最大化有效修正](assets/CLIPPED-CORRECTION.md) | 负损失分层、剩余代价和逐行有效性三者的关系 | 逐行有效时截断最优，观测不足时须取同一标签下的最小损失。 |
| [二元多维表固定全部少一维边际后只剩一条整数线](assets/PARITY-FIBER.md) | 给出全部可行表、单位容量切换和一个额外读数的精确分辨力 | 每条二点线的差表反号，所有顶点的奇偶性与传播路径无关。 |
| [两个单独失败的观测怎样共同排除零侧](assets/JOINT-SEPARATION.md) | 有限模型下的临界误差、共同见证与逐坐标下界的区别 | 先固定同一个坏候选再比较各通道，闭球临界值仍保留坏点。 |

<a id="group-10"></a>

## 10　衍射、双谱与反射算子

| 笔记 | 可复用的结论 | 纸面复核要点 |
|---|---|---|
| [单个异类参考点让强度谱恢复整个集合](assets/ANCHOR-DIFFRACTION.md) | 从唯一偶素数推广到可分离的差集，给出半单位噪声界 | 正差必须与候选内部差及反向参考差同时隔离，半单位界严格。 |
| [不用逐个还原成员，也能从强度读出指定偶数的配对数](assets/HALF-PERIOD-PAIRS.md) | 半周期平移分开交叉项，再用平方把差频换成和频 | 半周期平移留下交叉项，正频只读正向平方，中心单独计一次。 |
| [倍频对角和一列生成步长为何能校正全体相位](assets/PHASE-CORRECTION.md) | 任意循环群上的一致角误差界，不要求倍频可逆 | 校正递推只沿倍频正向走，生成步长确保最大角可传播到全群。 |
| [稀疏双谱列的均方误差能锁定多少 Fourier 质量](assets/STEP-SPECTRAL-GAP.md) | 把步长选取归结为特征标间的最小分离度 | 方差下界控制最大模平方，不能直接当作绝对相位误差。 |
| [如何由对角双谱稳定恢复全部非零模长](assets/MAGNITUDE-INVERSE.md) | 显式逆级数、一致误差常数和偶数阶的区别 | 最大范数下不需倍频可逆，其他范数的置换论证要用奇数阶。 |
| [用连续频率的 Gram 矩阵精确检测容量缺口](assets/FOURIER-CAPACITY.md) | 零特征值重数是短缺量，满秩却不保证数值容易判断 | 连续频率的前几行构成非退化方阵，任意频率抽样可能失秩。 |
| [两个投影夹住交换算子，哪些谱数据恰好给出交集与并集](assets/COMPRESSED-SWAP.md) | 单占和双占的谱指纹可以分别读出，谱隙本身无法计数 | 每个双允许块贡献两个相反特征值，单允块只对第二算子贡献半权。 |

<a id="group-11"></a>

## 11　随机删点、筛权读数与独立校验

| 笔记 | 可复用的结论 | 纸面复核要点 |
|---|---|---|
| [共用一张随机删点表时，两个和值同时消失的精确概率](assets/RANDOM-PAIR-LOSS.md) | 用两状态递推处理不同保留率、强制中点和零概率事件 | 先强制删中点，再处理路径。三点链给出八分之五而非十六分之九。 |
| [从两目标联合缺失概率得到失守目标总数的精确方差](assets/RANDOM-LOSS-COUNT.md) | 不假设目标独立，给出至少失去一个目标的上下界 | 分别计对角及两次无序异目标对，二阶矩为零时不作除法。 |
| [两个宽度的正核怎样给中心系数最强的线性下界](assets/TWO-WIDTH-CENTER.md) | 非中心最大比值决定消元系数，附不等噪声预算 | 离中心最近一层决定最小系数，误差刚好取等不能判正。 |
| [消掉前几层邻点后，怎样用正矩夹住中心质量](assets/DISCRETE-CENTER-FILTER.md) | 把离散支撑转化为交替方向的多项式界并传播矩误差 | 根处权为零，外侧每个因子为负，尾界按阶乘平方下降。 |
| [如何用两次部分标记单侧逼近全标记读数](assets/MARKING-EXTRAPOLATION.md) | 消去三重项，四重项留下符号确定的误差 | 对零至四个位置分别展开，线性外推保留负的四重项。 |
| [端点筛选随目标改变时，怎样复用一次整数卷积](assets/MASKED-CONVOLUTION.md) | 对变化行作稀疏修正，用中点与奇偶性查错 | 修正仅限变化行，但每行的另一端仍要用当前目标重新定位。 |

<a id="group-12"></a>

## 12　跨题复用的代数与极值引理

| 笔记 | 可复用的结论 | 纸面复核要点 |
|---|---|---|
| [单位根的幂差由指数差与周期的最大公因子决定](assets/ROOT-DIFFERENCE-IDEAL.md) | 允许环含零因子，比较的是主理想而非元素取值 | 在商环里应用整数线性组合，负幂因原元素可逆而有定义。 |
| [单位根差生成的理想什么时候等于自己的平方](assets/ROOT-IDEMPOTENT.md) | 平均投影给出显式幂等生成元，并解释周期不可逆时的失败 | 平均元可定义是关键，模四取正负一给出周期不可逆反例。 |
| [多个元素怎样共同见证一个周期不能再缩短](assets/COLLECTIVE-ORDER.md) | 每个素因子可由不同元素负责，精确结论是最小公倍数 | 群元素可以不同，结论仅为共同周期。三个字母上的对称群无六阶元素。 |
| [已知和与项数时，互异格点的二阶矩能缩到多窄](assets/GRID-MOMENT-EXTREMES.md) | 同一对极值序列同时控制所有凸代价和凹对数和 | 固定和后偏移只能按非降序调整，向两端交换与向中间交换方向相反。 |
| [整数重数的尾计数如何等价控制碰撞能量](assets/INTEGER-MULTIPLICITY-TAIL.md) | 给出恰当的对数损失和不能统一删掉它的例子 | 尾函数的相邻差非负，能构造真实整数直方图，但未强加算术来源。 |
| [把最小物件交给哪一组才不会破坏所有子批的和值界](assets/ENDPOINT-ELIGIBILITY.md) | 一次找出全部可接收端点的组，明确组缩至空组时的条件 | 包含接收组的子批余量保持，其他子批扣除其件数，空组也要查。 |

<a id="finite"></a>

## 有限复核方案与状态

各组的检验范围如下。脚本在发现首个不一致时报告参数。所有组均为**待执行**，脚本的存在不代表检验通过。

| 入口 | 对照方法与范围 |
|---|---|
| `test_endpoints` | 两组大小 2 至 5 和不小于前者的 2 至 6，端点改动各 0 至 9，直接列举定长和值 |
| `test_deletions` | 原长 2 至 11，全部删法，核对偶数定长和值、存活差与定和配对退款 |
| `test_shared` | 从 34 项删三项的每份清单，按项数独立求下标和，检查 88 与 99 的分支 |
| `test_marks` | 单块一至三槽，列举每侧许可、标记、所有选择，按配额与读数直接取最小双占数 |
| `test_squares` | 3 至 31 的奇素数，检查平方平移、平方迹与平方轨道。另查模 15 反例 |
| `test_coverage` | 圈长 1 至 9 的全部非空目标子集及短窗，另列 3 至 6 行覆盖五点的重数向量 |
| `test_digit_and_norm` | 进制 2 至 11、偏置 0 至 5，与有符号除法比较。另枚举模 2 至 15 的范数残差 |
| `test_indexed_area` | 三列五行格点中的二至七点子集，取实际行列式公因子检验面积界 |
| `test_window_and_moment` | 小素域实际窗口交表。另取三个整数键、权重 1 至 3、行长 1 至 4，检查临界模数与下一模数 |
| `test_readout` | 六分点的两种标记率、两种核宽度，用有理数逐项核对，另查离散中心滤波前九阶 |
| `test_random_pair_loss` | 1 至 8 的全部保留子集与 2 至 16 的所有不同目标对，精确概率对照路径递推 |

这些检查用于抓边界错误，即使全部通过也不推出任意参数下的正确性。若要引用原论文的 443 点结果、研究日志的有限数值，仍需查阅各自的输入和验证记录。
