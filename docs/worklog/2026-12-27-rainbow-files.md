# 多表选择工具的文件与定理入口

整理　**Le Cao**　·　[首页](../../README.md) · [总索引](../README.md) · [推导、计算与复核记录](README.md)

*阶段记录。结论以当时的输入、参数和核验范围为限。*

2026-12-27 · [方法总览](../assets/RAINBOW-SELECTION.md) · [运行记录、数据和边界](2026-12-27-rainbow-selection.md)

下列文件均为本轮新建，只有第一项公共索引为局部更新。每个 Lean 链接定位到一个可复用声明，实际假设以该文件的定义和上文变量为准。证明和可执行程序分开列出。

## 文档

| 文件 | 内容 |
| --- | --- |
| [MATH-ASSETS.md](../MATH-ASSETS.md) · 更新 | 在多表配对与同时凑和小节中加入各篇入口 |
| [RAINBOW-SELECTION.md](../assets/RAINBOW-SELECTION.md) · 新建 | 按候选类型选择判据，比较研究台原有门槛 |
| [RAINBOW-ALGEBRA.md](../assets/RAINBOW-ALGEBRA.md) · 新建 | 互补指数、二点矩与斜率判别 |
| [RAINBOW-FIBERS.md](../assets/RAINBOW-FIBERS.md) · 新建 | 偶次数的水平选择和多张表共同有根 |
| [RAINBOW-TRANSFERS.md](../assets/RAINBOW-TRANSFERS.md) · 新建 | 任意次数的结式、份额与守恒转移 |
| [RAINBOW-TOTALS.md](../assets/RAINBOW-TOTALS.md) · 新建 | 禁差下的不同和值数和可取证人 |
| [RAINBOW-PROJECTION.md](../assets/RAINBOW-PROJECTION.md) · 新建 | 多种观测、类内计数和整体平移类 |
| [RAINBOW-PATTERNS.md](../assets/RAINBOW-PATTERNS.md) · 新建 | 相对位移、森林扣重与分阶段解数 |
| [RAINBOW-MENUS.md](../assets/RAINBOW-MENUS.md) · 新建 | 多种容量、按资源分别计价和临时删除 |
| [RAINBOW-RESERVES.md](../assets/RAINBOW-RESERVES.md) · 新建 | 匹配亏缺、在线策略和四组映射的分层构造 |
| [RAINBOW-WINDOWS.md](../assets/RAINBOW-WINDOWS.md) · 新建 | 同时最小的前缀、三个精确门槛和有缺口的同形平移 |
| [核验记录](2026-12-27-rainbow-selection.md) · 新建 | 研究台查重、输入约定、全量重跑、有限证人和未覆盖范围 |
| [本清单](2026-12-27-rainbow-files.md) · 新建 | 列出本轮源文件、定理入口和程序用途 |

## Lean 证明

以下 74 份均为新建。每行列出文件名和一个入口。

| 文件和入口 | 用途 |
| --- | --- |
| ReciprocalSelection.lean · `Certificate.select` | 用互补指数构造可相乘的列表选择证书 |
| PairedAvoidance.lean · `graph` | 把逐边成对禁式合并为图上的次数预算 |
| RainbowPairs.lean · `on_graph` | 在冲突图中混合指定和值和指定差 |
| RainbowArithmetic.lean · `prime_sums` | 还原自然数无序对并接到素数端点 |
| TranslatedAvoidance.lean · `pack` | 按实际差集计算平移禁配的次数 |
| KernelSelection.lean · `differences` | 用有向冲突分层逐步选值 |
| OrderedPacking.lean · `increasing` | 按排序处理嵌套表和递增表 |
| RainbowResidual.lean · `hpz59s` | 将未选间距的总损失分解到每一行 |
| PairMomentCompression.lean · `compression` | 将二点列交错和压成半阶积和式 |
| PairMomentSelection.lean · `moment_selection` | 从二点矩提取互不重叠的配对 |
| PairMomentSkew.lean · `skew_selection` | 只检查二点矩的反对称部分 |
| PairMomentAffine.lean · `affine_selection` | 用斜率矩阵判断仿射端点的选择性 |
| PairMomentRoots.lean · `root_selection` | 根据二次根和与根积构造配对 |
| PairMomentTwoTypes.lean · `mixed_field` | 把两种不同类型的列化为一元系数 |
| PermutationDifferences.lean · `sample_divisible` | 证明互不重复的整数抽样的差分整除性 |
| PermutationAverages.lean · `permutation_divisible` | 把局部抽样的整除结论推到全排列 |
| PerturbedPermanent.lean · `nonzero` | 控制整数矩阵逐级扰动后的积和式 |
| PairMomentUnit.lean · `affine_unit_selection` | 把有理斜率的同余条件接到仿射选择 |
| WeightedSelection.lean · `lift_selection` | 用逐坐标极大单项式作插值并转移数域 |
| EvenFiberMatrix.lean · `certified_head` | 用奇偶移位与倒序列表处理最高权块 |
| EvenFiberAvoidance.lean · `select` | 以公共根给出的核向量排除相交 |
| EvenFiberGraph.lean · `levels` | 证明偶次数方程在图上的半次数门槛 |
| EvenFiberTriple.lean · `triple_select` | 用标号关系处理三张表共同有根 |
| PairMomentProfile.lean · `roots_by_profile` | 允许不同表有不同的插值门槛 |
| PairMomentParity.lean · `parity_affine` | 按奇偶幂拆分任意两类仿射候选 |
| PairMomentSplit.lean · `split_roots` | 跳过中间幂次以分开相邻的两档门槛 |
| SignedBinomial.lean · `nonzero` | 用同幂向量下的翻转奇偶控制符号 |
| BinomialResultant.lean · `compute` | 递推计算首一二项式的结式 |
| FiberResultant.lean · `principal` | 提取任意次数的水平参数结式最高权项 |
| FiberOrientation.lean · `select` | 按两端次数的最大公因数拆份定向 |
| FiberRounding.lean · `select` | 给奇数份的结式边补因子再分配 |
| FiberTransfers.lean · `balanced` | 由边上整数转移量的守恒控制符号 |
| VandermondeStaircase.lean · `staircase` | 提取奇次范德蒙德幂的阶梯系数 |
| SeparatedRanks.lean · `endpoint` | 按带行号的整数得分确定唯一端点 |
| GridPowers.lean · `unique` | 由单个非零列表点评估指定最高层系数 |
| EvenTotal.lean · `coefficient` | 计算偶次范德蒙德幂与总和的混合系数 |
| OddTotal.lean · `coefficient` | 用反对称性定位奇次情形的阶梯 |
| PackingTotals.lean · `Fits.card` | 从非零系数得到受限总和数下界 |
| DiffTotals.lean · `avoid` | 在禁差条件下避开指定和值 |
| FiberTotals.lean · `avoid` | 在同次数水平选择中加入总和限制 |
| SparseTotals.lean · `Test.card` | 将图系数证书转化为不同和值数 |
| FallingTotals.lean · `certificate` | 用下降阶乘消去总和的高次幂 |
| FallingSubdivision.lean · `split` | 在边上加入一对新顶点并保留证书 |
| FallingLift.lean · `graph` | 用同余条件放大图上已有的非零系数 |
| ProjectionRank.lean · `bound` | 计算多种共同观测的秩下界 |
| ProjectionQuota.lean · `capped` | 按观测值限制每类计入的解数 |
| QuotaOperators.lean · `lower` | 用沿公共平移方向的降阶算子控制秩 |
| TwoRestricted.lean · `prime` | 证明奇素域中两表任意禁差的和值下界 |
| PatternCount.lean · `count` | 借助被删坐标的恢复计算坏模式影响 |
| ShiftPatterns.lean · `cyclic` | 把逐行计数用于循环群上的平移避重 |
| PatternForest.lean · `plentiful` | 用森林边上的两两相交扣除重复模式 |
| PatternStages.lean · `plenty` | 逐阶段递推选择数量并避免除法误差 |
| MenuLoss.lean · `loss` | 核算碰到饱和资源的候选损失 |
| DoublePacking.lean · `initial` | 由总占用数和饱和数控制容量二的选择 |
| MenuPotential.lean · `count` | 分别给每种资源定价并计数抗删方案 |
| MenuOrder.lean · `optimal` | 证明倒推价格时频率排序的最优性 |
| ReserveCut.lean · `exact_bound` | 用亏缺刻画旧选择占用后的最坏余量 |
| ReserveChain.lean · `survives` | 建立逐行选择、最小前缀与抗删计数 |
| ReserveCover.lean · `test` | 证明按未来用途交换后单步胜负等价 |
| ReserveSwitch.lean · `delete_first` | 在用途包含链内移动删项和选项 |
| WindowReserve.lean · `uniform` | 用相邻窗口的截断重叠给出统一保留量 |
| WindowSharp.lean · `sharp` | 用周期删项给出不限制行数的尖锐反例 |
| SlotWeights.lean · `select` | 用分数权重和行内虚位保证各行的不同类配额 |
| OrbitQuota.lean · `translated` | 把出场次数与最大若干类的大小接到平移形状 |
| OrbitSharp.lean · `sharp` | 在带孔长条上构造保留量少一的反例 |
| IntervalReserve.lean · `attain` | 在所有前缀同时达到最小并集 |
| IntervalHall.lean · `criterion` | 证明非等长区间的抗删多份匹配充要条件 |
| WindowGrowth.lean · `split` | 推导给定跨度和行数时的最优间距分拆 |
| WindowSpread.lean · `lower` | 证明最小间距时的最大并集达到最坏值 |
| WindowHorizon.lean · `criterion` | 以三个线性不等式判断固定行数的静态保证 |
| WindowTrace.lean · `reaches` | 定位无限射线试走中最后若干个已占块 |
| WindowGame.lean · `game` | 证明试走与有限窗口的对抗游戏等价 |
| WindowDelay.lean · `horizon` | 反推临时删除下最早可能失败的行号 |
| WindowHistory.lean · `sharp` | 在每一行构造无法延续的最坏合法历史 |

## 程序与独立核验

各命令的具体位置见[运行记录](2026-12-27-rainbow-selection.md)。

| 文件 | 用途 |
| --- | --- |
| check.py | 独立小规模穷举、反例、代数恒等式与可追溯构造测试。 |
| check_fibers.py | 独立穷举小移位表、验证带标号图的秩公式，并用插值复算完整行列式的中心系数。 |
| check_packets.py | 对照逐份乘法、全部顶点割、完整结式行列式和有理数根判定，测试按份定向工具。 |
| check_patterns.py | 直接枚举相对模式、合法布局、森林与候选组合，交叉核对分阶段计数和限容量选择。 |
| check_pricing.py | 逐标签穷举不等容量的实例，并核验每个计价步骤承诺的可用标签数。 |
| check_profiles.py | 交叉检验逐表门槛、跳幂证书、全外积与关闭回溯的实例。 |
| check_projection.py | 比较逐层秩、带权删点闭式、原表穷举与两张表的尖锐禁差下界。 |
| check_reserves.py | 逐项枚举行序、前缀和临时删项，对照匹配余量、分池与在线博弈的结论。 |
| check_shapes.py | 核对任意形状的实际分配、同余类保证和坏例，并穷举非等长区间的每个前缀。 |
| check_totals.py | 直接逐因子乘法、逐点穷举和封闭公式三路核对稀疏图与完全图的总和证书。 |
| check_windows.py | 直接枚举删表、在线博弈和合法历史，另以逐行扫描复算大规模门槛算法。 |
| coefficients.py | 仿射斜率与二点矩的非零判据。有限域用素数域，特征零用精确分数。 |
| collect.py | 保留少量不同总和的实际证人。每个分隔集只保留所需数目加禁用总和数。 |
| eliminate.py | 按顶点消元，用带代价的线性基计算稀疏图上最优的总和系数证书。 |
| fibers.py | 从列表选择任意正次数多项式的水平，用结式或移位表证明存在性，用有理多项式最大公因式复核实际选择。 |
| flow.py | 禁差选择的容量分配、势函数和逐层构造。只用整数或精确分数。 |
| frames.py | 为偶次方程的公共根约束分配移位行。用有理数消元构造，用带标号的图核验。 |
| frontier.py | 将每行最后出现时的累积次数转成下降阶乘，读出稀疏图所能保证的总和数。 |
| intervals.py | 任意整数区间同时删项后的最小并集。用不交整段和一条取等的区间子链相互核对。 |
| joint_cases.py | 独立生成四组素数窗口。核验合计容量二、合计容量三以及指定行序的最大在线删除量。 |
| lane_cases.py | 核对四组素数映射。先划互不相交的候选池，再逐行保留足以在线抗删的前缀。 |
| layers.py | 把每组互不相交的位置先作在线筛选，再用剩余容量处理暂未接纳的行。 |
| menus.py | 逐行选一个资源集合，限制每个资源最多使用 p 次。也可直接输入循环平移数据。 |
| online.py | 顺序取位、临时删项。用以后各行对位置的需要比较两种选择，并保留可重放的策略。 |
| packets.py | 任意正次数的公共根避让。定向、割上整除、二进标号和最高权系数的精确复核。 |
| patterns.py | 循环群中把多行集合各平移一次，避免任一点出现 r 重覆盖。 |
| pools.py | 把两批各自互不相交的候选组成尽量大的互不相交池，兼顾两侧的区间需求。 |
| pricing.py | 每种资源容量可不同。由未来逐行倒推价格，给出限容量选择、抗删和计数证书。 |
| prime_cases.py | 按两道公开题的原始量词生成有限证人，用另一套整除检查逐项复核。 |
| profiles.py | 不同表长的二点矩选择。给定幂次和门槛，用外代数保留所有可能的最高阶乘积。 |
| project.py | 统计多个线性观测的不同联合取值。计算截断多项式环中的逐次秩下界。 |
| relative.py | 按整体平移分组，每类保留至多 k 个选择。利用可逐点消去的图计算联合下界。 |
| reserves.py | 为顺序取位问题建立精确余量证书。支持多份需求、在线删除和最短合格前缀。 |
| scan.py | 逐文件筛查本地和官方数学文本，输出可重查的候选路径与统计。 |
| shapes.py | 平移带孔整数形状。每行取不同余数的若干位置，所有行的实际位置互不重叠。 |
| solve.py | 精确的列表选择工具。输入为 JSON，默认先构造，再按给定节点数穷举。 |
| targets.py | 在一维区间或二维整数网格中，删点后为任意多个偶数大小的组同时凑定和。 |
| totals.py | 禁差、平移块和同次方程的受限总和。给出可行总和的种数下界，也能查找避开指定总和的证人。 |
| windows.py | 计算等长窗口的精确抗删门槛。只对常数条直线分段，不展开行号和位置。 |

外部已有的 斜率符号复算程序 只作为交叉检查依赖。
