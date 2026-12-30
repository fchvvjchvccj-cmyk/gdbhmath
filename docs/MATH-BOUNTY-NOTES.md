# 公开悬赏选题用到的 426 篇数学笔记

整理　**Le Cao**　·　[首页](../README.md) · [总索引](README.md) · [专题综述与选题](contents/overview.md)

2026-12-24 · [返回选题与奖金条件](MATH-BOUNTIES.md) · [数学资产库](MATH-ASSETS.md)

按本次选题的主要用途分组，每篇只列一次。覆盖 `docs/assets/` 的全部 Markdown 笔记，逐篇查过标题，并对全文检索主题词。与候选题直接相关的条目另读了假设和结论。下表表示检索范围，不评价每篇证明的正确性或发表档次。

401 篇已有 Git 跟踪路径。另 25 篇只在核对时的工作区，标为并保留相对 `docs/` 的路径，方便在原机查找。清单不包含计算数据、独立工作日志和其他目录里的研究稿。

| 主题 | 篇数 |
|---|---:|
| [差集、和集与加法计数](#group-1) | 24 |
| [循环打包、窗口与覆盖](#group-2) | 15 |
| [图、集合族、匹配与分配](#group-3) | 32 |
| [整数运算、幂表与证书](#group-4) | 18 |
| [素数分拆、删点和邻近目标](#group-5) | 72 |
| [整除、因子分配与筛法](#group-6) | 53 |
| [反射、相位与频带恢复](#group-7) | 58 |
| [量子、查询与判别](#group-8) | 65 |
| [取整、逼近与多尺度估计](#group-9) | 25 |
| [三角和、增量与谱矩](#group-10) | 42 |
| [平方根分块、零配对与观测](#group-11) | 22 |

<a id="group-1"></a>

## 1　差集、和集与加法计数（24 篇）

差基、八维帽集。可以先查差值是否有唯一表示、删点后还剩多少对。有限群上的均匀表示需要另外核对群和权重。

- [哪些有限阿贝尔群允许任意大小的均匀和表示](assets/BALANCED-GROUPS.md)
- [不同项数的下标和怎样拼成连续整数段](assets/CARRY-BRIDGE.md)
- [从精确碰撞推到带误差的全部近碰撞](assets/COLLISION-KERNEL.md)
- [给定各集合的大小，让每个和出现得尽量一样多](assets/CYCLIC-SUMS.md)
- [等差骨架的存活差如何封锁整个禁区](assets/DIFFERENCE-VETO.md)
- [混合标签的碰撞能量为何不超过某个纯标签](assets/ENERGY-SYMMETRIZE.md)
- [坏纤维可以反复删，损失却只按投影数计](assets/FIBER-PEELING.md)
- [有限合法种子的最优超递增续接](assets/GEOMETRIC-CONTINUATION.md)
- [已知和与项数时，互异格点的二阶矩能缩到多窄](assets/GRID-MOMENT-EXTREMES.md)
- [整数重数的尾计数如何等价控制碰撞能量](assets/INTEGER-MULTIPLICITY-TAIL.md)
- [大值计数到截断高阶矩的三种临界行为](assets/LAYER-MOMENT.md)
- [端点筛选随目标改变时，怎样复用一次整数卷积](assets/MASKED-CONVOLUTION.md)
- [离散 Fourier 矩究竟数到了哪些碰撞](assets/MOMENT-NO-WRAP.md)
- [多组等差段的组距与偏移分离](assets/OFFSET-HULL.md)
- [可达和位图允许向哪一边出错](assets/ONE-SIDED-BITSET.md)
- [抛物线染色迫使每个非零差至少出现三次](assets/PARABOLA-DIFFERENCES.md)
- [看完数据再选覆盖块，何时仍能用碰撞数作界](assets/PATCH-COLLISIONS.md)
- [用投影和闭路切割构造前缀和互异的排列](assets/PREFIX-PATHS.md)
- [固定大小的和集，怎样用两次投影迫出额外碰撞](assets/QUOTIENT-FIBERS.md)
- [倒数和下界怎样倒推出第几个入选下标](assets/RANK-MASS.md)
- [把倒数和阈值变成可复核的整数比较](assets/RECIPROCAL-ROUNDING.md)
- [删点破坏定和数对时怎样扣回重复损失](assets/REFLECTION-REBATE.md)
- [偶数个不同整数凑定和的精确抗删除次数](assets/ROBUST-EVEN-SUMS.md)
- [同时移动两个端点后的定长子集和有几段](assets/TWO-END-SUMS.md)

<a id="group-2"></a>

## 2　循环打包、窗口与覆盖（15 篇）

七环码和差基。交数表可以逐坐标使用，二维最优构造的结论有形状和维度限制。

- [带高度截止的区间族有一个最小面积预算](assets/AREA-DUAL.md)
- [多条同余筛选的间距与窗口容量](assets/COUPLED-SPACING.md)
- [循环窗口只需保留哪些起点](assets/CYCLIC-OFFSETS.md)
- [从相邻行的缺额到一整圈的精确打包数](assets/CYCLIC-ROW-PACKING.md)
- [离散避让点数怎样转成连续时间测度](assets/GRID-LIFT.md)
- 少放几个三点形状，到最近的最优打包有多远　`assets/HEXAGON-STABILITY.md`
- [两两行列式有公因子时的半平面格点数量界](assets/INDEXED-AREA.md)
- [按共面次数分层的击中集预算](assets/LAYERED-HITTING.md)
- [点集自己确定的方向，哪些没有长直线](assets/MISSING-LINES.md)
- [候选点有空缺时，怎样让上下两种证明共用样本](assets/ORDERED-COVER.md)
- [用两两交数反推某一行必有多少私有点](assets/PRIVATE-POINTS.md)
- [有限域二阶矩能控制哪个步长？矩形放大及其边界](assets/RECTANGLE-AMPLIFICATION.md)
- [一整组候选作为首行时怎样一次排除](assets/SUFFIX-GAIN.md)
- [按方向计费的覆盖证书与分数可行性](assets/WEIGHTED-DIRECTION-COVER.md)
- [两条循环等差窗口的交数表及两个校验恒等式](assets/WINDOW-INTERSECTIONS.md)

<a id="group-3"></a>

## 3　图、集合族、匹配与分配（32 篇）

精确覆盖、灯泡棋、图染色和帽集换点。检查是要求恰盖一次、至少一次，还是要求互不相交。

- [只看顶点分组，怎样核对带容量的最大匹配](assets/CAPACITATED-MATCHING.md)
- [完全子超图分拆的精确节省量](assets/CLIQUE-SAVINGS.md)
- [把互斥块压成点再选独立横截](assets/CONFLICT-BLOCKS.md)
- 把一条闭路从两个起点各走一次　`assets/DOUBLE-LIFT.md`
- [把最小物件交给哪一组才不会破坏所有子批的和值界](assets/ENDPOINT-ELIGIBILITY.md)
- [从接近最小的子批和值锁定必须使用的物件](assets/FORCED-OMISSION.md)
- [单色团外缺失的颜色必须由外部边支付](assets/FOREIGN-PALETTE.md)
- [用小子集的加权覆盖证明一整类策略有效](assets/FRACTIONAL-GAME.md)
- [用局部权重保证每一组都拿到不同代表](assets/INCIDENCE-PRICES.md)
- [分层选边时，边际总误差怎样直接换成路径损失](assets/LAYERED-FLOW-LOSS.md)
- [局部检验怎样共用一个见证](assets/LOCAL-WITNESSES.md)
- [一个二值读数怎样精确抬高最少双占数](assets/MARK-DISTANCE.md)
- [饱和双边槽的奇偶洞和精确松弛代价](assets/MARK-PARITY-GAP.md)
- [两套匹配怎样按任意比例接合](assets/MATCHING-INTERPOLATION.md)
- [奇长迹能装下多少条，怎样证明没有漏掉](assets/ODD-TRAIL-DUAL.md)
- [一条边至多服务两团时的精确覆盖对偶](assets/PAIR-COVER-DUAL.md)
- [二元多维表固定全部少一维边际后只剩一条整数线](assets/PARITY-FIBER.md)
- [带不对称容差的整数目标修正](assets/QUOTA-BOX.md)
- [不等大小的分组只要检查一条前缀链](assets/QUOTA-PREFIX.md)
- [从平均度数到互不重复的整数分配](assets/REFLECTED-FACTOR-FLOWS.md)
- 任意比例的精确分配，固定深度与所有深度的最优解　`assets/ROBUST-SERIES.md`
- [用一张空位匹配表同时控制配对数和各格封顶权重](assets/SLOT-CUTS.md)
- [逐块计数失效的第一层，怎样分类全部取等族](assets/STEINER-BOUNDARY.md)
- 对未入族的块也做条件平均，迫使一个点对几乎填满　`assets/STEINER-DENSE-PAIRS.md`
- 四元组打包达到四分之三端点时，两组均分为何不可能　`assets/STEINER-ENDPOINT.md`
- 把重复覆盖的块单列出来，继续分类 Steiner 打包的取等族　`assets/STEINER-OVERLAP.md`
- [平均下界取等时，四元组打包会留下什么结构](assets/STEINER-PACKING.md)
- [从每个子集的一小块好结果推到全体，最少损失多少](assets/SUBSET-EXTRACTION.md)
- [只交换数值相邻的两项，如何控制所有组的误差](assets/SWAP-DISCREPANCY.md)
- [同一批路径怎样同时控制端点用量和内部顶点负担](assets/TAIL-FLOW-CAPACITY.md)
- [怎样从平均值提取局部等式和排除证书](assets/TIGHT-AVERAGES.md)
- [容量事先未知时，不可拆物件最少需要多少余量](assets/UNIVERSAL-CAPACITY.md)

<a id="group-4"></a>

## 4　整数运算、幂表与证书（18 篇）

Santa 2026。共享中间值可用，取模计算和无限寄存器成本不能直接作为比赛成绩。

- [带负常数的逐位加法怎样只用非负进位表](assets/BIASED-CARRY.md)
- [多个元素怎样共同见证一个周期不能再缩短](assets/COLLECTIVE-ORDER.md)
- [高位一开始相同，至少要跨切口传多少信息](assets/CUT-TRANSCRIPT.md)
- [折叠合数后，哪些模数能把所有点分开](assets/FOLDED-MODULI.md)
- [交换环上用一棵首一多项式树同时验证所有取值可逆](assets/MONIC-SWEEP.md)
- [用两个交叉端点控制全窗的平方根误差](assets/MONOTONE-MASS-WINDOW.md)
- [二次范数曲线上的双角更新只需两次平方](assets/NORM-DOUBLING.md)
- [证明整段数值都合格，最少需要查哪些点](assets/OPTIMAL-CHECKPOINTS.md)
- [差的阶两两互素时，见证图一定是森林](assets/ORDER-FOREST.md)
- 何时能用一张移位表消去所有乘法进位　`assets/PERIODIC-CARRIES.md`
- [不展开巨幂，怎样用整数尾数认证对数](assets/POWER-BOX.md)
- [分段筛只存一个素因子就能恢复所有素数幂跳点](assets/POWER-JUMPS.md)
- 图上幂方程的精确解数与短关系　`assets/POWER-ORBITS.md`
- [只数普通素数，单列高次幂，仍能夹住对数质量](assets/PRIME-POWER-BINS.md)
- [单位根的幂差由指数差与周期的最大公因子决定](assets/ROOT-DIFFERENCE-IDEAL.md)
- [单位根差生成的理想什么时候等于自己的平方](assets/ROOT-IDEMPOTENT.md)
- [一张平方表服务哪些指数，能节省多少乘法](assets/SHARED-POWER-TABLE.md)
- [什么时候连续平方不会继续合并起点](assets/SQUARING-ORBITS.md)

<a id="group-5"></a>

## 5　素数分拆、删点和邻近目标（72 篇）

可借鉴删点后重计与重叠控制。有些界要求目标足够大，无法直接保证某一份有限构造达标。

- [指数平滑后，用完整分拆的均方替换任意一侧的素数权](assets/ABEL-PRIME-TRANSFER.md)
- [比值可以任意接近 1，交叉项稳定性等价于多强的素数计数误差界](assets/BOUNDED-QUOTIENT.md)
- [相隔固定距离的几个偶数，素数分拆数能同时多到什么程度](assets/COINCIDENT-GOLDBACH-PEAKS.md)
- [同一批偶数同时适用的模数、余数类和加数区间](assets/COMMON-GOLDBACH-TARGETS.md)
- [保留至少 1−δ 比例的素数，最多能让多少偶数失去分拆](assets/DENSE-PRIME-LOSSES.md)
- [一段连续偶数的分拆可以怎样避免重复使用素数](assets/DISJOINT-PRIME-PAIRS.md)
- [一个哥德巴赫反例要传到多少个不同的偶数](assets/EXCEPTION-PROPAGATION.md)
- [例外实零点怎样影响指定余数类里的素数分拆](assets/EXCEPTIONAL-CLASS-FACTOR.md)
- [一份傅里叶误差同时控制所有区间和同模余数类的配对](assets/FOURIER-PAIR-TRANSFER.md)
- [二元哥德巴赫例外集，哪些输入能用于哪种传播](assets/GOLDBACH-ENERGY-INPUTS.md)
- [固定一个偶数，连续多份分拆的间距向量有多少种](assets/GOLDBACH-GAP-PATTERNS.md)
- [从很少的删点反推共同余数，及随机目标的对照](assets/GOLDBACH-LOSS-INVERSE.md)
- [同时清空多个偶数的全部素数分拆，最少要删多少素数](assets/GOLDBACH-OVERLAP-COST.md)
- [两端都能测相位时，怎样构造补数素性相反的真素数分布](assets/GOLDBACH-PHASE-TEST.md)
- [沿真素数列观察补数，配对与非配对会切换多少次](assets/GOLDBACH-PRIME-RUNS.md)
- [同一个偶数的不同素数分拆，端点能挤得多近](assets/GOLDBACH-SPACING.md)
- [允许选择步长时，三个相邻能量层之间有多少条素数路径](assets/GOLDBACH-TRANSITION-GRAPH.md)
- [均匀抽取全部真配对时，可以用哪些邻近素数作对照](assets/GOLDBACH-UNIFORM-COUPLING.md)
- [清空一个指定偶数的素数分拆，三角和至少要变化多少](assets/HALF-JUMP.md)
- [从真素数中删去极少一部分，可以制造多孤立的例外](assets/ISOLATED-EXCEPTIONS.md)
- [同一对替代权的孤立缺口、零点统计与分拆增量](assets/ISOLATED-JUMP-MODEL.md)
- [选取因子大小作为权重，怎样缩小两个偶数的分拆增量误差](assets/LOG-DIVISOR-TRANSFER.md)
- [奇合数上的对数权，固定模数误差与分拆空区间的最优量级](assets/LOG-WEIGHT-ROUNDING.md)
- [固定亏损格以后，多少邻近偶数能把配对补到封顶线](assets/NEARBY-CELL-RECOVERY.md)
- [固定反射中心，两侧短窗的低相位有符号平均与强制跳幅](assets/NEARBY-PHASE-AVERAGES.md)
- [更短邻窗里的真配对标签，怎样边匹配矩边接近均匀抽样](assets/NEARBY-PRIME-LABELS.md)
- [一段邻近偶数的真分拆能同时覆盖多少互异素数](assets/NEARBY-PRIME-MATCHINGS.md)
- [对数权的前缀误差为一个对数时，分拆缺口最长有多长](assets/ODD-LOG-WEIGHTS.md)
- [每对只抽一个端点，精确扣除重复使用符号的代价](assets/ONE-ENDPOINT.md)
- [给相邻分拆相反的选择，两份素数子集同时出现孤立缺口](assets/PAIRED-DELETIONS.md)
- [预先指定哪些邻近偶数没有分拆，同时保留各固定特征的零点](assets/PRESCRIBED-GAPS.md)
- [删除与加倍的平方代价，为什么整数补偿多付一倍](assets/PRIME-BALANCE-PRICE.md)
- [保留所有素数，只微调极少数对数权，中心三角和可以改变多少](assets/PRIME-BLOCK-PERTURBATIONS.md)
- [让素数的傅里叶近似同时保留指定模数和可能的例外特征](assets/PRIME-FOURIER-MODEL.md)
- [把一整段真实增量与独立素数余数配在一起](assets/PRIME-HIT-COUPLING.md)
- [不同素分母标签的近碰撞何时只能来自重排](assets/PRIME-LABEL-GAP.md)
- [同一份素数权扰动，在线性检验中能有多小](assets/PRIME-LINEAR-TESTS.md)
- [从冯·曼戈尔特权换到素数对数权，三角和改变多少](assets/PRIME-POWER-WINDOWS.md)
- [同时配平全部小模数，能否保留真实整数和单位权](assets/PRIME-REMAINDER-DESIGNS.md)
- [在对数长度上平均，把前缀平方和转成三角和上界](assets/PRIME-SMOOTHING.md)
- [只在两段素数上挪动等量权重，能反推出多强的前缀界](assets/PRIME-WEIGHT-PROBES.md)
- [在短区间里同时指定两个素数的接近程度和第一个加数的余数类](assets/PRIMORIAL-PAIRS.md)
- [一个偶数的全部许可余数类同时有多少个接近等分的素数对](assets/PRIMORIAL-SIMULTANEOUS.md)
- [从两目标联合缺失概率得到失守目标总数的精确方差](assets/RANDOM-LOSS-COUNT.md)
- [共用一张随机删点表时，两个和值同时消失的精确概率](assets/RANDOM-PAIR-LOSS.md)
- [随机抽多少个邻近偶数，才要删掉固定比例的中段素数](assets/RANDOM-SUM-DELETIONS.md)
- [随机选取邻近和值，为什么素数分拆图局部趋向泊松树](assets/RANDOM-SUM-TREES.md)
- [反射素数一侧的乘性权上界，怎样同时处理小于一和大于一的局部权](assets/REFLECTED-FACTOR-SIEVE.md)
- [多个反射中心共用端点时，如何平衡同余类里的删点和补偿](assets/REFLECTED-PRIME-BLOCKS.md)
- [平均控制 $M=ab+p$ 中每个因子可选的素数端点](assets/REFLECTED-PRIME-DEGREES.md)
- [一次交替染色同时最小化所有窗长的反射代价](assets/REFLECTION-PARITY.md)
- [反复命中的素数怎样限制整段覆盖](assets/REPEATED-PRIME-COVER.md)
- [一个目标集合的许可余数能有多集中](assets/RESIDUE-HIGH-MOMENTS.md)
- [在真实半素数行上，两个因子的剩余类怎样分布](assets/RESIDUE-PAIR-DISTRIBUTION.md)
- [删除共同边后，同余分组对真实分拆增量要多算多少](assets/RESIDUE-PAIR-OBSTRUCTION.md)
- [同余分组至少漏掉多少允许的因子对](assets/RESIDUE-TRANSFER-SPECTRUM.md)
- [用同一个模数给两侧的素因子分组，何时能消掉全部边误差](assets/RESIDUE-TRANSFER.md)
- [一个偏移表至少要多大，才能让每个目标都碰到多项式素值](assets/SHIFT-TABLES.md)
- [一个合数有多个小因子，怎样合并证据而不重复用边](assets/SHIFTED-EDGE-WITNESSES.md)
- [让另一目标必为合数时，每个素因子还有多少伙伴](assets/SHIFTED-PRIME-DEGREES.md)
- [只用对数幂长度的素数块检验四次对数门槛](assets/SHORT-PRIME-BLOCKS.md)
- [把短区间素数均方转到每个反射中心，保留左端绝对值](assets/SHORT-REFLECTION-TRANSFER.md)
- [多个素数条件有多少重合，怎样保留每个素数处的碰撞](assets/SIEVE-OVERLAP.md)
- [两个不同偶数的真实变化行能否接成大量交替迹](assets/SIGNED-FACTOR-CHAINS.md)
- [从单端半素数和短段素数对得到反射槽的容量](assets/SLOT-PROFILE.md)
- [强制一对和控制平均亏损的筛限相差多远](assets/SLOT-THRESHOLDS.md)
- [从单个例外到低加法能量的平方位移集合](assets/SQUARE-SHIFT-ENERGY.md)
- [平方位移会解开多少个原来的合数补数](assets/SQUARE-SHIFT-SIEVE.md)
- [对数步数铺满短区间，以及反例必须产生的合数偏差](assets/SQUARE-SHIFT-STABILITY.md)
- [分拆增量上界多算的每一个单位从哪里来](assets/TRANSFER-WEIGHTS.md)
- [用有理欧拉因子制造分拆缺口，同时保留每个固定特征的右半平面零点](assets/TWISTED-PRIME-WEIGHTS.md)
- [覆盖大多数分拆窗口需要多少条代表数列](assets/WINDOW-COVERING-NUMBERS.md)

<a id="group-6"></a>

## 6　整除、因子分配与筛法（53 篇）

适用于素数、约数及同余题的必要条件。筛过有限区间通常不足以领取要求全称证明的奖金。

- [逐次补查整除次数，为什么通常至少要查剩余素因子的一半](assets/ADAPTIVE-PRIME-QUERIES.md)
- [按权重给素数分组，估计一行能透露多少余数信息](assets/BAND-ENTROPY.md)
- [给定有限段的全部整除信息后，共同平移方向仍有光滑密度](assets/CONDITIONAL-SAWTOOTH.md)
- [六项联合统计的整数碰撞与真实端点供应](assets/CROSS-CUBE-COLLISIONS.md)
- [跨立方根的一项联合计数能消掉多少歧义](assets/CROSS-CUBE-SIEVE.md)
- [用置换的循环构造两批小模数计数完全相同的整数](assets/CYCLE-COLLISIONS.md)
- [约数偏差的尾部，为什么每个低于二阶的矩都可能漏掉缺口](assets/DIVISOR-DEFECT-TAILS.md)
- [用约数恒等式的均方偏差识别分拆缺口](assets/DIVISOR-DEFECT.md)
- [从全部真约数退回一点，误差为什么按宽度的平方增长](assets/DIVISOR-ENDPOINT.md)
- [不逐个查大素因子，改查小因子的区间计数](assets/DIVISOR-TAIL-OBSERVATIONS.md)
- [每个模数只留一个整除总数，素数个数能还原到多准](assets/DIVISOR-TOTALS.md)
- [覆盖一批补数，至少要动用多少种大素因子](assets/FACTOR-COVER-COST.md)
- [用对数比的奇次矩消掉全部双因子命中](assets/FACTOR-LOG-MOMENTS.md)
- [改变素数端点后，哪些合数见证可以同时配给不同的行](assets/FACTOR-MATCHING.md)
- [对数比用多少阶奇多项式才能达到整数精度](assets/FACTOR-MOMENT-DEGREE.md)
- [素数与多因子补数的余数分布，无权抽样也有任意对数精度](assets/FACTOR-RESIDUE-BOXES.md)
- [只看到平方根，如何用同一行的联合余数精确数出素数](assets/FACTOR-RESIDUE-COUNT.md)
- [已知一份整除计数，能确定多少个素数](assets/FIXED-DIVISOR-DATA.md)
- [把整除条件截到平方根，损失集中在哪些补数](assets/HALF-DIVISORS.md)
- [预先选哪些素因子，才能对所有数据都恢复答案](assets/HIDDEN-FACTOR-BRIDGES.md)
- [有一笔补查预算，怎样选点最能收紧分拆上界](assets/HIDDEN-FACTOR-CUTS.md)
- [再查一个大素因子，究竟能消掉哪些误差](assets/HIDDEN-FACTOR-TRAILS.md)
- [用最大素因子确定最后一项，精确还原素数计数](assets/ORDERED-DIVISORS.md)
- [只命中一次的素数能排出多少种可区分的窗口](assets/PERMUTATION-OBSTRUCTION.md)
- [短乘积区间中真实反射端点的平均度数](assets/POSITION-BOX-AVERAGES.md)
- [单个位置区间内的整数交换与四类乘积](assets/POSITION-INTEGER-TRADES.md)
- [第二轮 · 位置分区能恢复多少素数结构](assets/POSITION-OBSERVATIONS.md)
- [从多项式长的位置块到短块，伪素数还剩多少种排列](assets/POSITION-PSEUDOPRIMES.md)
- [半素数链上的每个补数都可以有真实素数端点](assets/PRIME-ENDPOINT-CHAINS.md)
- [保持小模数总数不变，掩盖一个分拆至少要改多少行](assets/PRIME-ENDPOINT-EDITS.md)
- [四因子行的六种双因子计数怎样同时抵消](assets/PRIME-ENDPOINT-QUADS.md)
- [加上真实素数端点后，整除总数仍能漏掉多少分拆](assets/PRIME-ENDPOINT-RESOLUTION.md)
- [对指定偶数，哪些半素数能替换掉一行真分拆](assets/PRIME-ENDPOINT-TRAILS.md)
- [给三因子补数更换因子，同时保持另一端为素数](assets/PRIME-ENDPOINT-TRIPLES.md)
- [看过目标再选乘积区间，七类真实候选的小模数分布](assets/PRIME-REMAINDER-BOXES.md)
- [仅从一段带误差的分拆数读回起点的小素数余数](assets/PRIME-RESIDUE-RECOVERY.md)
- [只查下一项的同余类，用多行权重排除假命中](assets/PRIME-WEIGHT-TESTS.md)
- [全部真约数都看得见时，素数幂还能造成多大歧义](assets/PROPER-DIVISOR-POWERS.md)
- [随机选择下一项，能否少查一些素因子](assets/RANDOM-FACTOR-QUERIES.md)
- [有理权的临界截断，幂次之外还能少查多少](assets/RATIONAL-FACTOR-THRESHOLD.md)
- [一个光滑有理权，何时向下取整就能数出素数行](assets/RATIONAL-FACTOR-WEIGHT.md)
- [共分母下怎样证明一个新读数不能免费线性合成](assets/RATIONAL-HEIGHT.md)
- [用一张有理式表搬动素数端点，需要多少条公式](assets/RATIONAL-TRANSFER.md)
- [从原乘性系数看缺口，先排除小素因子再量方差](assets/ROUGH-COEFFICIENT-VARIANCE.md)
- [筛后补数的重数、奇偶与两因子计数](assets/ROUGH-PARITY.md)
- [两条半素数链给出临界模数处仍然存在的误差](assets/SEMIPRIME-CHAINS.md)
- [用整除次数之差给两个偶数的分拆增量作证](assets/SIGNED-DIVISOR-TRANSFER.md)
- [平方自由约数的反射和，主项里的局部因子](assets/SQUAREFREE-REFLECTION.md)
- [截断接近全部真约数时，未计全的合数行有多少](assets/TAIL-DEGREE-PROFILE.md)
- [接近全部真约数时，几乎每两个未计全的合数就能掩盖一个素数](assets/TAIL-PAIRING-LIMIT.md)
- [旧侧完全固定时，分段补查还要多少次](assets/TAIL-QUERY-LOWER.md)
- [从平方根到全部真约数，两种补查方式相差多少](assets/TAIL-QUERY-RANGE.md)
- [带复相位的小约数主项与剥去小素因子的误差](assets/TWISTED-SMALL-DIVISORS.md)

<a id="group-7"></a>

## 7　反射、相位与频带恢复（58 篇）

可参考精确读数、相位和信号处理。当前入围题的交付是具体有限构造或可执行程序，单有谱估计不能交卷。

- [单个异类参考点让强度谱恢复整个集合](assets/ANCHOR-DIFFRACTION.md)
- [每一段都小，各段绝对值相加仍会多一个对数](assets/BAND-CANCELLATION-TEST.md)
- [C0005 方向三　一张整数表上正比例行可以独立调到哪些数值](assets/C0005-03-BOX.md)
- [C0005 方向三　恢复反射行的经典与量子消息长度](assets/C0005-03-COST.md)
- [方向三 · 真表所在的量化报告能否保证 51%](assets/C0005-03-FINITE.md)
- [方向三 · 预测整行符号需要多少信息](assets/C0005-03-INFORMATION.md)
- [稠密整数位置上的对数子集和，怎样逐级填满粗调误差](assets/C0005-03-MESH.md)
- [C0005 方向三　正比例行中怎样留下只命中一行的位置](assets/C0005-03-PRIVATE.md)
- [方向三 · 同一张候选表能独立改变多少个整行符号](assets/C0005-03-ROWS.md)
- [C0005 方向三　把两种符号都放在带大素因子的约数上](assets/C0005-03-SUPPLY.md)
- [C0006 第九轮 C 组　选择步长的一位信息](assets/C0006-C.md)
- [C0006 第十轮 C 组　分段奇偶读数的极值与恢复精度](assets/C0006-C10.md)
- [C0006 第十一轮 C 组　联合读数能排除哪些低素数质量分布](assets/C0006-C11.md)
- [反射素数对的分格误差，允许看过数据再选区间和模数](assets/C0007-ADAPTIVE-GRIDS.md)
- [公开反射格子后，能否分清真素数对和预筛样本](assets/C0007-PAIR-TEST.md)
- [为什么只凭相位包络还不能再降低倍长窗的对数指数](assets/DYADIC-ENVELOPE-BARRIER.md)
- [倍长窗负部的最坏恢复误差，为什么出现三次对数](assets/DYADIC-LINEAR-LIMIT.md)
- [把反射倍长窗的负部压到有限相位矩阵](assets/DYADIC-PHASE-MATRIX.md)
- [倍长窗相位有误差时，平方根损失能否消去](assets/DYADIC-PHASE-NOISE.md)
- [倍长窗可以把莫比乌斯截点移到平方根附近](assets/DYADIC-REFLECTION-CUTOFF.md)
- [每个短目标窗口内，倍长窗亏损和反射相位同时很小](assets/DYADIC-SHORT-TARGETS.md)
- [倍长窗的负部，有限平移、输运和取样误差](assets/DYADIC-SIGN-WINDOWS.md)
- [每个偶数的真实倍长窗，平方积分如何省下对数幂](assets/DYADIC-TRUE-ENERGY.md)
- [真实反射列只需固定个数的非零相位就能检验固定余量](assets/FIXED-PHASE-BAND.md)
- [固定同一张稀疏表，短窗平方和可以漏掉无穷多个中心](assets/FIXED-REFLECTION-SPIKES.md)
- [用连续频率的 Gram 矩阵精确检测容量缺口](assets/FOURIER-CAPACITY.md)
- [反射素数与广义冯·曼戈尔特权，高阶矩偏离主项多少](assets/GENERALIZED-REFLECTION-MOMENTS.md)
- [不用逐个还原成员，也能从强度读出指定偶数的配对数](assets/HALF-PERIOD-PAIRS.md)
- [补回全部约数后，反射和在对数相位上只有多项式增长](assets/JORDAN-REFLECTION-BOUND.md)
- [如何由对角双谱稳定恢复全部非零模长](assets/MAGNITUDE-INVERSE.md)
- [整段低频缺失时，恢复反射总和要付指数精度](assets/MISSING-LOW-BAND.md)
- [先合并同一乘积能消掉多少绝对质量](assets/MOBIUS-CELL-MASS.md)
- [如果大偶数没有分拆，哪些非零相位必须出现大值](assets/MOBIUS-LOW-PHASES.md)
- [真实莫比乌斯反射表的相位上界，从零频一直到高频](assets/MOBIUS-PHASE-ENVELOPE.md)
- [用分散的小区间消去许多矩，保留中间一次测量](assets/MOMENT-CORRECTIONS.md)
- [奇偶替代表的相位轮廓与倍长窗亏损，逐行归一化校验](assets/PARITY-PHASE-PROFILE.md)
- [倍频对角和一列生成步长为何能校正全体相位](assets/PHASE-CORRECTION.md)
- [去掉零频附近一段以后，反射相位的二次积分仍有多大](assets/PHASE-ENERGY-THRESHOLD.md)
- [哥德巴赫反例迫使哪个方向偏大，非负相位权的最优常数](assets/POSITIVE-PHASE-WEIGHTS.md)
- [把三角域的有符号和拆成反射窗口内积](assets/REFLECTED-WINDOWS.md)
- [看完反射表后再选分段，各段和的平方总量仍有统一上界](assets/REFLECTION-BLOCK-ENERGY.md)
- [缺失整段低频时，怎样选非等距采样点并控制噪声常数](assets/REFLECTION-GAP-SAMPLING.md)
- [低分拆目标的相位不能在太多尺度上同时指数衰减](assets/REFLECTION-LOG-INTEGRAL.md)
- [实频段上的乘性权矩，怎样去掉高频附加幂](assets/REFLECTION-PHASE-MEANS.md)
- [若某段没有分拆，偏大的反射相位必须占多长的频带](assets/REFLECTION-PHASE-MEASURE.md)
- [在每个短目标窗内，同时控制任意不交分组的反射平方和](assets/SHORT-REFLECTION-BOXES.md)
- [在更短的目标窗口里，每行能否长期保持同一方向](assets/SHORT-SIGNED-ROWS.md)
- [筛后对数位置的带宽与误差，连续相位观测能分清什么](assets/SIEVED-BAND-RESOLUTION.md)
- [只在可能有素数幂的位置插值，怎样缩短所需频带](assets/SIEVED-LOG-KERNEL.md)
- [稀疏双谱列的均方误差能锁定多少 Fourier 质量](assets/STEP-SPECTRAL-GAP.md)
- [从 Turán 常数到有限相位列表，怎样选弧长和截断次数](assets/TURAN-PHASE-TRANSFER.md)
- [两个宽度的正核怎样给中心系数最强的线性下界](assets/TWO-WIDTH-CENTER.md)
- [近似公共零点如何迫使整数行列式消失](assets/WEIGHTED-DETERMINANT.md)
- [一份谱怎样压成分段矩，供所有整数位置共用](assets/WEIL-BAND-MOMENTS.md)
- [谱记录的错位、缺失和整段损坏，如何分开计费](assets/WEIL-BAND-ROBUSTNESS.md)
- [从位置误差到反射行和与分格配对，哪些错误真的要付费](assets/WEIL-REFLECTION-READOUT.md)
- [从一段可平移的谱同时恢复全部冯·曼戈尔特权](assets/WEIL-SINGLE-BAND.md)
- [从相邻非零频率恢复零频，最佳误差的首项](assets/ZERO-MODE-CHEBYSHEV.md)

<a id="group-8"></a>

## 8　量子、查询与判别（65 篇）

已考虑判别、信息下界与成本模型。未找到能按这批结论本身验收并按题付款的短时任务。

- [正反两向使用反射积，Q 次制备查询覆盖 Q+1 个时钟位置](assets/BIDIRECTIONAL-AMPLITUDE.md)
- [二分图上未知删法的单份量子判别，可以逐层做加权点覆盖](assets/BIPARTITE-STATE-CUTS.md)
- [桥的奇偶性恢复引理](assets/BRIDGE-PARITY.md)
- [只允许补一位时，怎样逐行最大化有效修正](assets/CLIPPED-CORRECTION.md)
- [给相邻时钟位置重新配权，求出最小的有限长度方差](assets/CLOCK-PATH-OPTIMUM.md)
- [正交时钟的一次无偏读数，最坏相对方差的首项为 π²/q²](assets/CLOCK-VARIANCE-LIMIT.md)
- [同一行能相干读多少次，恰好决定了要保留哪些余数](assets/COHERENT-REMAINDERS.md)
- [隐藏的是同一行时，相干余数查询能看见哪些分布](assets/COHERENT-RESIDUES.md)
- [两个投影夹住交换算子，哪些谱数据恰好给出交集与并集](assets/COMPRESSED-SWAP.md)
- [倍长窗只读单个窗口时，随机和量子最坏误差各有多大](assets/DYADIC-POINT-QUERIES.md)
- [每个偶数的倍长窗符号信息都趋于零，独立副本数的统一下界](assets/DYADIC-SIGN-DECAY.md)
- [共同删法的多份副本，何时只看极大保留集就够了](assets/EQUAL-MASS-DELETIONS.md)
- [只跟踪首次偏离，怎样计数整棵自适应判定树](assets/EXCEPTION-PATH.md)
- [一行只问一次时，地址数与独立行数各付一个平方根](assets/FRESH-REMAINDER-QUERIES.md)
- [恢复连续区间里的整数，允许犯错与要求精确的代价](assets/INTEGER-ERROR-FLOOR.md)
- [两个单独失败的观测怎样共同排除零侧](assets/JOINT-SEPARATION.md)
- [只删点的最优量子检验，如何用有限半径邻域逼近](assets/LOCAL-DELETION-TESTS.md)
- [将绝对值分解成各尺度成功概率之差，并使总成功概率有界](assets/LOCALIZED-ABSOLUTE.md)
- [如何用两次部分标记单侧逼近全标记读数](assets/MARKING-EXTRAPOLATION.md)
- [同一张匹配上的多份输入，允许纠缠能让替代态靠近多少](assets/MATCHING-ENTANGLEMENT.md)
- [分拆匹配允许多删点后的精确判别距离](assets/MATCHING-EXTRA-DELETIONS.md)
- [稀疏匹配的可分替代态，临界距离化为一个振幅比](assets/MATCHING-PRODUCT-LIMIT.md)
- [不用环境维数，用一张向量表和相对熵控制带符号混合态](assets/MIXED-STATE-CUTOFF.md)
- [非对易混合态在所有谱截点上的平方和与总余量](assets/MIXED-STATE-SCALES.md)
- [从原始莫比乌斯行估计负质量，稀疏性省下半个对数幂](assets/MOBIUS-QUERY-COST.md)
- [反射和的负质量等于多猜对的符号质量](assets/MOBIUS-SIGN-CHANNEL.md)
- [真莫比乌斯反射列的逐组稀疏性和可生成的地址分布](assets/MOBIUS-SPARSE-ADDRESSES.md)
- [邻近偶数同时失去分拆时，素数态能以多大概率看出来](assets/NEARBY-PRIME-STATES.md)
- [用有限个谱矩估计负部，精确跳过零特征值](assets/NEGATIVE-SPECTRAL-MOMENTS.md)
- [先按组求均值再取负部，只用全表平均稀疏度](assets/NESTED-SIGN-MEANS.md)
- [用长窗恢复证明短窗的下一项仍然难预测](assets/NOISY-PREDICTION-LOWER.md)
- [余弦的均方误差下界，允许有偏读数和非正交的频率系数](assets/PHASE-POLYNOMIAL-RISK.md)
- [单个报告的最优区间与所有报告的最少查询次数](assets/POSITION-FINITE-CERTIFICATES.md)
- [给定逐项观测精度，下一项分拆数的最优预测误差](assets/PREDICTION-RISK.md)
- [漏掉部分素数，怎样仍然达到预测上界](assets/PREDICTION-SCREEN.md)
- [观测的比特数、计数熵与量子判别](assets/PRIME-OBSERVATION-CHANNELS.md)
- [相位信道的分辨率，每次重抽位置与保留同一位置差多少](assets/PRIME-PHASE-CHANNEL.md)
- [一张素数态同时失去多组分拆，能否用统一测量发现](assets/PRIME-STATE-COST.md)
- [单个偶数的分拆匹配，未知删法与多份副本](assets/PRIME-STATE-MATCHINGS.md)
- [多个稀疏分拆目标的素数态，达到固定成功率需要多少份](assets/PRIME-STATE-THRESHOLDS.md)
- [带符号矩阵的向量和能把量子判别优势压到多小](assets/QUANTUM-SIGN-ENTROPY.md)
- [先公开一份目标提示，再发送量子态，判号需要多少总信息](assets/QUANTUM-SIGN-FEEDBACK.md)
- [把窗口编号编码为量子态，什么信息会损失](assets/QUANTUM-SIGN-LOSS.md)
- [量子补查整除表，何时判零能比计数便宜](assets/QUANTUM-TAIL-QUERIES.md)
- [标准振幅估计取几次中位数才保住小概率的均方界](assets/RARE-AMPLITUDES.md)
- [逐组稀疏时，负部估计只付一次对数因子](assets/RARE-MEAN-LAYERS.md)
- [先放大稀少的正负事件，再估计各组均值的负部](assets/RARE-SIGNED-MEANS.md)
- [在短窗口中猜莫比乌斯符号，量子编码要携带多少行号信息](assets/REFLECTION-INFORMATION.md)
- [真反射行的符号，允许目标先发提示再编码行号](assets/REFLECTION-SIGN-FEEDBACK.md)
- [多行相干判别可以用多少枚偏硬币模拟](assets/REMAINDER-COIN-BOUND.md)
- [只问小模数，找回同一个整数要多少次量子查询](assets/REMAINDER-IDENTIFICATION.md)
- [一次叠加查询能合并多少对余数的微小偏差](assets/RESIDUE-INTERFERENCE.md)
- [重复测量何时完全不能降低最坏误差](assets/SHARED-BIAS-RADIUS.md)
- [两段共用一次删除清单的分支原理](assets/SHARED-DELETIONS.md)
- [同一个组号的两次抽样能读出什么](assets/SIGN-COPIES.md)
- [用路径矩阵测量相位，一次取得无偏且在两端精确的概率读数](assets/SINE-CLOCK.md)
- [只给前若干个切比雪夫矩，负部积分最多能准到哪里](assets/SPECTRAL-MOMENT-LIMITS.md)
- [删除位置未知时，怎样用同一次测量判别所有替代态](assets/SUPPORT-STATE-TESTS.md)
- [对称纯态的统一判别，允许不同乘积因子不会进一步缩短距离](assets/SYMMETRIC-PRODUCT-TESTS.md)
- [同一候选表的尾项、混合矩与不可见位置](assets/TAIL-SIGN-BLIND.md)
- [一张整数表同时达到所有更高筛限的最少违规数](assets/TAIL-SIGN-CUTS.md)
- [第七轮 · 符号恢复、尾项的不可见位置与判存成本](assets/TAIL-SIGN-INFORMATION.md)
- [第七轮 · 莫比乌斯尾项的符号抵消和标签选择](assets/TAIL-SIGN-MASS.md)
- [隐藏的共同约束能把候选集压到多小](assets/WEIGHTED-CUTS.md)
- [每次最多合并 b 个成员位，判存、计数、定位各需多少次](assets/ZERO-MASK-COST.md)

<a id="group-9"></a>

## 9　取整、逼近与多尺度估计（25 篇）

可用于检查取整边界与数值精度。没有把极限分布结论当作有限实例的最坏情形保证。

- [同一份随机选择怎样同时控制所有窗口长度](assets/ALL-SCALES.md)
- [在交替标签上匹配两套矩，同时限制每个点的概率](assets/ALTERNATING-MOMENT-MATCHING.md)
- [精度与整段模拟长度的关系](assets/COUPLING-SCALES.md)
- 曲线取整后有多少个例外余数　`assets/CURVED-ROWS.md`
- 在斜率变量上求四阶导数，改进逐行取整分布　`assets/DUAL-CURVATURE.md`
- [固定截断点最多损失两个对数，这个阶可以达到](assets/ENDPOINT-LOSS.md)
- 改变斜率以后，坏参数集可以有多大　`assets/EXCEPTIONAL-TILTS.md`
- 同时接近两批有理数的平移有多少　`assets/FAREY-OVERLAP.md`
- [非恒定有理读数拉回有限异常集的成本](assets/FIBER-PULLBACK.md)
- 取整分布的两种障碍，直线斜率与零曲率集　`assets/FLAT-SLOPES.md`
- [多个增量的联合分布可以集中在零维集合上](assets/INCREMENT-DIMENSION.md)
- 一次输入的多个取整读数能否同时接近均匀　`assets/QUOTIENT-DIGITS.md`
- 许多平移同时接近有理数，能否反推公共部分　`assets/RATIONAL-SHIFTS.md`
- [同时配平余数格和查询二次矩的整数子集](assets/REMAINDER-GRAM-ROUNDING.md)
- [为什么抽样间距和平均半径不能任意超过对数平方](assets/SAMPLING-LIMITS.md)
- 用一个整数最小值识别取整分布的临界指数　`assets/SLOPE-COST.md`
- 平方取整的两个均匀性阈值　`assets/SQUARE-DIGITS.md`
- [只用三个窗长就能推翻全尺度常数 2](assets/THREE-SCALES.md)
- 在同一个严格凸函数中安排多段不同的例外维数增长　`assets/TILT-ENVELOPES.md`
- 光滑函数取整的例外斜率集与 Hausdorff 维数增长　`assets/TILT-GROWTH.md`
- 首次出现例外，怎样限制之后的例外维数　`assets/TILT-ONSET.md`
- 光滑严格凸函数的例外维数可以连续指定　`assets/TILT-SPECTRUM.md`
- 同时估计峰值两侧，把全窗长常数降到 7.92 以下　`assets/TWO-SIDED-WINDOWS.md`
- [所有窗长同时受控，把统一常数从 65 降到 10.5 以下](assets/WINDOW-MARTINGALE.md)
- [整数乘积比、全部窗长和二次幂窗长](assets/WINDOW-PRODUCTS.md)

<a id="group-10"></a>

## 10　三角和、增量与谱矩（42 篇）

对照渐近估计与高阶矩题。未将区间平均、单侧渐近或有条件结果外推为完整解。

- [同一组平衡符号，同时控制三角和误差与全部频率](assets/BALANCED-TRIANGLE-ERROR.md)
- [临界线上，商的对数与它的导数能区分哪些缺口](assets/CRITICAL-DEFECT-MEAN.md)
- [素数连乘模数的锯齿偏差为什么出现 Dickman 函数](assets/DICKMAN-SAWTOOTH.md)
- [消掉前几层邻点后，怎样用正矩夹住中心质量](assets/DISCRETE-CENTER-FILTER.md)
- [同一组随机余数怎样给出整列三角和增量](assets/GOLDBACH-INCREMENT-PROCESS.md)
- [只看前一段分拆数，能把后一段预测到什么精度](assets/INCREMENT-PREDICTION.md)
- [三角和增量的有理频率、截断能量和无限观测](assets/INCREMENT-SPECTRUM.md)
- [前缀、虚轴均方与三角和稳定性之间，两条逆推都不成立](assets/LOG-FREQUENCY-GAP.md)
- [负对数导数多出一个整函数时，怎样从竖线均方控制三角和](assets/MELLIN-STABILITY.md)
- [多少个同量级的峰足以控制零点对关联的单点值](assets/PAIR-CORRELATION-PEAKS.md)
- [用成对的零和块指定三角和在不同尺度的贡献](assets/PAIRED-SCALE-BLOCKS.md)
- [扰动总量、前缀平方和与三角和损失之间的定量关系](assets/PERTURBATION-ENVELOPE.md)
- [二次相位分块使三角和小而窗口能量大](assets/QUADRATIC-BLOCKS.md)
- [中心三角和在各余数类上的周期偏差](assets/RESIDUE-SAWTOOTH.md)
- [余数类偏差的精确均方与双指数尾部](assets/RESIDUE-TAILS.md)
- [知道所有三角和的上界，能反推多少窗口能量](assets/REVERSE-WINDOW-ENERGY.md)
- [真实分块素数计数、有限高度零点与零配对序列](assets/RH-BLOCK-FIBERS.md)
- [零点、重数和留数完全相同，中心三角和仍可分离](assets/SAME-ZEROS.md)
- [把完整周期上的锯齿估计用于远短于周期的整数段](assets/SAWTOOTH-BLOCKS.md)
- [随机余数的锯齿极限具有光滑密度](assets/SAWTOOTH-DENSITY.md)
- [三角和很小，逐窗方差合格，窗能量总和仍可多一个对数](assets/SIGNED-ENERGY-GAP.md)
- [平方迹的全部歧义及其消除条件](assets/SQUARED-TRACE.md)
- 用整数差的整除性判断正交性，再给出幂迹的显式下界　`assets/TRACE-DIGITS.md`
- [用有限个单侧迹估计控制谱半径](assets/TRACE-GROWTH.md)
- [只知道迹的单侧界，连续查到第几次幂才够](assets/TRACE-HORIZON.md)
- 零散次数的幂迹何时必须出现正值　`assets/TRACE-PAIRING.md`
- 共轭封闭的正交列有多少种，如何给幂迹反例去重　`assets/TRACE-SPECTRUM-COUNT.md`
- [中心三角和的单侧判据和趋近于零的短区间平均](assets/TRIANGLE-ABEL.md)
- [减去窗口平均后，真实三角和的数值怎样分布](assets/TRIANGLE-LOCAL-LAW.md)
- [真实中心三角和在对数幂长度内的统一局部近似](assets/TRIANGLE-LOCAL-MODEL.md)
- [中心三角和的正负大值都能连续保持任意固定对数幂步](assets/TRIANGLE-LONG-RUNS.md)
- [连续若干步的最小累计变化及其附近的概率](assets/TRIANGLE-LOWER-EDGE.md)
- [交替余弦和截到第几项，等于把三角和平均多远](assets/TRIANGLE-MEANS.md)
- [中心三角和在一个大跳跃左右各怎样变化](assets/TRIANGLE-NEIGHBORS.md)
- [同一短区间内，中心三角和能否同时取到很大的正值与负值](assets/TRIANGLE-OSCILLATION.md)
- [按对数平方的间距抽取终点，每个终点只检查一个频段](assets/TRIANGLE-SAMPLING.md)
- [中心三角和的平移均方、近似周期与平均窗误差](assets/TRIANGLE-SHIFT-VARIANCE.md)
- [三角和的交替余弦展开与窗口能量](assets/TRIANGLE-SPECTRUM.md)
- [从几乎每个起点看中心三角和的正负涨落、极差与高点数](assets/TRIANGLE-TYPICAL-EXTREMES.md)
- [三角和的局部总变差与正负大值点数](assets/TRIANGLE-VARIATION.md)
- [四种窗口判据无需黎曼猜想，最差的截断点也能定量控制](assets/WINDOW-AVERAGES.md)
- [每段选一个截断点，怎样同时控制三角和与素数计数误差](assets/WINDOW-ENERGY-CRITERIA.md)

<a id="group-11"></a>

## 11　平方根分块、零配对与观测（22 篇）

可检索观测不足和反例构造。抽象表允许的变动必须符合原题的实际输入约束。

- [平方根反射块的精确分布、临界点与判存证书](assets/ROOT-PAIR-COUNT.md)
- [首块、全局极值和临界窗口的条件预测](assets/ROOT-PAIR-CRITICAL.md)
- [平方根分块的总熵积分及配对分布的对数估计](assets/ROOT-PAIR-ENTROPY.md)
- [第六轮 · 平方根分块、零配对概率与最坏判存](assets/ROOT-PAIR-INFORMATION.md)
- [第三轮 · 排除零模型所需的观测](assets/ZERO-DECISION.md)
- [第四轮 · 判存的离散信息成本](assets/ZERO-DISCRETE.md)
- [局部禁类与有限长度乘积唯一性怎样压缩零配对候选](assets/ZERO-FACTOR-FIBERS.md)
- [自适应取模后，多少个交换还能自由指定](assets/ZERO-MODULAR-TREES.md)
- [用半素数链补齐局部矩交换中被全局方根看见的列](assets/ZERO-MOMENT-ARMS.md)
- [奇特征二阶矩的截断、真表误差与判存半径](assets/ZERO-ODD-MOMENT.md)
- [已知旧目标没有分拆，怎样利用这个额外条件](assets/ZERO-OLD-TARGET.md)
- [1764900，七行报告的一个比特与唯一可行的单查询模数](assets/ZERO-ONE-BIT.md)
- [同一个二阶矩的两种特征预算](assets/ZERO-PAIR-CHARACTERS.md)
- [固定真实块计数后的零配对概率与二阶矩检验](assets/ZERO-PAIR-ENTROPY.md)
- [第五轮 · 零点对关联能为哥德巴赫判存补充多少信息](assets/ZERO-PAIR-INFORMATION.md)
- [零侧自信息的首项与奇特征检验的典型通过率](assets/ZERO-PAIR-TYPICAL.md)
- [保留真实短程关联和截断零点检验时，仍有多少零配对串](assets/ZERO-PATTERN-FIBERS.md)
- [判存、计数和身份的分离，闭噪声的临界点](assets/ZERO-PHASE-TESTS.md)
- [每个小模数独立选前缀仍会漏掉零侧交换](assets/ZERO-PREFIX-BUDGET.md)
- [反射端判存的局部边际与临界缺额](assets/ZERO-REFLECTED-MARGINS.md)
- [有限个复频率、乘法相位及真实端点的零侧碰撞](assets/ZERO-SPECTRAL-MASKS.md)
- [公布所有重底位置之后，可见底数二阶矩还值多少](assets/ZERO-SQUARE-MOMENT.md)
