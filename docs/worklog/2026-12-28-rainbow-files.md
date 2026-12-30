# 配对和限额研究的文件清单

整理　**Le Cao**　·　[首页](../../README.md) · [总索引](../README.md) · [推导、计算与复核记录](README.md)

*阶段记录。结论以当时的输入、参数和核验范围为限。*

四店演示 · [按问题选方法](../assets/RAINBOW-SELECTION.md) · [分层限额定理](../assets/RAINBOW-LAMINAR.md) · [逐批复算记录](2026-12-28-rainbow-next.md)

同一个文件只占一行，批次栏保留它出现的各批。合计 197 个文件，其中 191 个新建，6 个修改。没有删除文件。只计下表提交中本次任务的路径，不计其他工作、构建缓存和本地大证书。以下编号是本轮归类，和研究台任务号无关。

## 从哪一页开始

- 想先看懂一个小例子，可以点四家店。把总上限从 1 辆提高到 2 辆，观察最坏规则如何切换。第二页给出交叉限额导致错误合并的最小例子。
- 想选技术路线，可以看[方法总览](../assets/RAINBOW-SELECTION.md)。五行配对的检验用的是有限公式、求解器及独立重放。不同菜单的最小值证明用的是局部比较加权。前者处理端点冲突，后者处理按资源用量计数的菜单。
- 想确认验证深度，可以看[工作记录](2026-12-28-rainbow-next.md)。本轮 92 个新增 Lean 模块的 702 条声明已单独做过公理检查。声明包含定义、辅助引理和定理，数量不代表独立研究结论数。整合时累计重放 166 个模块、1,564 条声明，最终程序回归为 172 项。文档中标注的纸面归约、大整数计算与有限边界另行核验。

## 本地批次

| 批次 | 提交或内容 | 范围 |
| ---: | --- | --- |
| 1 | 原版本 | 证明任意图保序禁配的封顶下界及互补指数的整盒插值，核对循环群递推 |
| 2 | 原版本 | 给出带孔平移的首败公式、逐状态核验及有界时距禁配的长期策略 |
| 3 | 原版本 | 按来源累计占用代价并递推拥挤子集，证明临场保留数的四次方根余量 |
| 4 | 原版本 | 按共同中心与两端次序处理混合配对，加入坐标覆盖和割点拼接 |
| 5 | 原版本 | 证明共用多行时的精确门槛、放大规律和匹配条件，加入按小表拼解的算法 |
| 6 | 原版本 | 证明有序配对的任意混合环与路径禁配锐界并核验按行计数 |
| 7 | 原版本 | 用全实根和矩阵特化保留任意图上一张自由斜率表 |
| 8 | 原版本 | 用二阶网格矩排除整族配对冲突并精确核验四行连续幂 |
| 9 | 原版本 | 证明五行内任意混合有序配对并独立重放全部反例公式 |
| 10 | 原版本 | 用末组余量和同型最坏删法处理共享容量，并核对五百人精确门槛 |
| 11 | `213005230` | 证明异型菜单切换次序和两方案最小值，用有理区间核定万亿组临界容量 |
| 12 | 原版本 | 为多档共享名额给出整数链证明、正反次序检验和整段容量算法 |
| 13 | 原版本 | 刻画多层限额的最坏计数和交叉反例，验证异型分区合并及四顺序证明 |
| 14 | 索引 | 本页、方法总览和复算记录互链 |

## 推导、演示与运行记录

| 批次 | 改动 | 文件 | 内容 |
| --- | --- | --- | --- |
| 1、7、8 | 修改 | [RAINBOW-ALGEBRA.md](../assets/RAINBOW-ALGEBRA.md) | 补充整盒插值和表长有余时的计数推导。 |
| 1 | 修改 | [RAINBOW-PROJECTION.md](../assets/RAINBOW-PROJECTION.md) | 补充任意图上的保序禁配计数与循环群应用。 |
| 1、2、3、4、5、6、7、8、9、10、11、12、13、14 | 新建 | [2026-12-28-rainbow-next.md](2026-12-28-rainbow-next.md) | 记录查重范围、命令、反例、输出摘要、验证范围和已修复的回归问题。 |
| 2、3 | 新建 | [RAINBOW-ONLINE-PRICES.md](../assets/RAINBOW-ONLINE-PRICES.md) | 说明“当场删表后如何保护未来各行”。 |
| 2 | 修改 | [RAINBOW-RESERVES.md](../assets/RAINBOW-RESERVES.md) | 补充不可撤销选择下的删量保证和适用条件。 |
| 2 | 修改 | [RAINBOW-WINDOWS.md](../assets/RAINBOW-WINDOWS.md) | 补充带孔平移窗口的首次失效和精确门槛。 |
| 4、6、9 | 新建 | [RAINBOW-COORDINATES.md](../assets/RAINBOW-COORDINATES.md) | 说明“配对时怎样换坐标、分组和拼接”。 |
| 4、5、6、7、8、9、10、11、12、13、14 | 修改 | [RAINBOW-SELECTION.md](../assets/RAINBOW-SELECTION.md) | 按实际问题链接数学推导、例子、求解器和复核记录。 |
| 5 | 新建 | [RAINBOW-BOX-CONSTRUCTIONS.md](../assets/RAINBOW-BOX-CONSTRUCTIONS.md) | 说明“共用两行时的精确构造、放大和多维推广”。 |
| 5 | 新建 | [RAINBOW-BOX-WIDTH.md](../assets/RAINBOW-BOX-WIDTH.md) | 说明“每列多两格，怎样一次判定任意表长”。 |
| 5 | 新建 | [RAINBOW-GLUING.md](../assets/RAINBOW-GLUING.md) | 说明“几组问题共用同一批选择，怎样保证拼得起来”。 |
| 6、9 | 新建 | [RAINBOW-CYCLES.md](../assets/RAINBOW-CYCLES.md) | 说明“正负斜率随便混，连成一圈也能选满”。 |
| 6 | 新建 | [RAINBOW-PATHS.md](../assets/RAINBOW-PATHS.md) | 说明“把长链压到两头，再数分叉处的选法”。 |
| 7、8 | 新建 | [RAINBOW-TRANSFER.md](../assets/RAINBOW-TRANSFER.md) | 说明“留一张表自由选斜率”。 |
| 8、9 | 新建 | [RAINBOW-POWER-FOUR.md](../assets/RAINBOW-POWER-FOUR.md) | 说明“四张表的斜率是连续三次幂和一个自由数”。 |
| 8 | 新建 | [RAINBOW-SECOND-MOMENTS.md](../assets/RAINBOW-SECOND-MOMENTS.md) | 说明“当中心系数为零时，再看两层”。 |
| 9 | 新建 | [RAINBOW-ORDERED-BLOCKS.md](../assets/RAINBOW-ORDERED-BLOCKS.md) | 说明“每人挑一对号码，五人任意混排的精确保证”。 |
| 9 | 新建 | 2026-12-28-ordered-proofs.tsv | 列出 98 份有序配对反例公式及证明的摘要，供逐份复核。 |
| 10 | 新建 | [RAINBOW-FIVE-HUNDRED.md](../assets/RAINBOW-FIVE-HUNDRED.md) | 说明“五百人挑一千个号码，每人可任删几对”。 |
| 10、11 | 新建 | [RAINBOW-SHARED-CAPACITY.md](../assets/RAINBOW-SHARED-CAPACITY.md) | 说明“一种公共名额，许多小组的最坏删法”。 |
| 10 | 新建 | [RAINBOW-TERMINAL.md](../assets/RAINBOW-TERMINAL.md) | 说明“把最难安排的一批留到最后，怎样算出可删几项”。 |
| 11、12 | 新建 | [RAINBOW-CAPACITY-ORDER.md](../assets/RAINBOW-CAPACITY-ORDER.md) | 说明“任意名额数，哪些组必须先切换”。 |
| 11 | 新建 | [RAINBOW-CAPACITY-THRESHOLD.md](../assets/RAINBOW-CAPACITY-THRESHOLD.md) | 说明“从五百组到万亿组，怎样核定临界名额”。 |
| 12、13 | 新建 | [RAINBOW-CAPACITY-CHAINS.md](../assets/RAINBOW-CAPACITY-CHAINS.md) | 说明“只核对几条顺序，怎样证明所有菜单中的最坏结果”。 |
| 12 | 新建 | [RAINBOW-FOUR-ORDERS.md](../assets/RAINBOW-FOUR-ORDERS.md) | 说明“四条固定顺序，解决一族任意规模的公共名额问题”。 |
| 12 | 新建 | [RAINBOW-OPPOSITE-ORDERS.md](../assets/RAINBOW-OPPOSITE-ORDERS.md) | 说明“两条相反的顺序，直接用整数证明最坏安排”。 |
| 13 | 新建 | [RAINBOW-DISTRICT-ORDERS.md](../assets/RAINBOW-DISTRICT-ORDERS.md) | 说明“每区的门店数不同，怎样用四条顺序证明全市最坏结果”。 |
| 13 | 新建 | [RAINBOW-LAMINAR.md](../assets/RAINBOW-LAMINAR.md) | 说明“多层限额下，最坏的安排有多少种”。 |
| 13 | 新建 | rainbow-selection-demo.html | 离线点选四家店、切换全市容量并查看全部组合，另演示交叉反例。 |
| 14 | 新建 | [2026-12-28-rainbow-files.md](2026-12-28-rainbow-files.md) | 逐项链接本轮文件，列出研究批次和核验范围。 |

## 容量和切换次序程序

| 批次 | 改动 | 文件 | 内容 |
| --- | --- | --- | --- |
| 11 | 新建 | check_critical.py | 从精确系数和独立的有理区间复核临界名额。 |
| 11 | 新建 | check_switches.py | 逐份穷举对照切换次序和两方案公式，包括零值、平局、容量跳跃和失效样例。 |
| 11 | 新建 | critical.py | 用有理上下界精确比较两种全局安排的临界名额。 |
| 11 | 新建 | switches.py | 按切换次序处理任意容量下的二元用量表。 |
| 11 | 新建 | two_plans.py | 比较固定安排与使用名额安排的精确前缀和。 |
| 12 | 新建 | chain_game.py | 在有限条链上求最强的整数加权下界，同时给出下一条链所需的边缘分布。 |
| 12 | 新建 | check_curve.py | 逐容量穷举，比较单调分段证明。 |
| 12 | 新建 | check_lattice.py | 验证整数链证书、单纯形边缘分布和两条相反顺序。 |
| 12 | 新建 | check_spread.py | 核验两个名额的分离区间族、四条固定顺序及有限边界。 |
| 12、13 | 新建 | curve.py | 输出单层及分层问题的最坏选择分段和端点证书。 |
| 12、13 | 新建 | lattice.py | 生成与验证整数链证书，提供分层程序共用的模型入口。 |
| 12 | 新建 | opposite.py | 按正反路径及中点判据验证两档菜单的全局最优性。 |
| 12 | 新建 | raw_chain.py | 直接从计数表卷积并核对原成本的加权对数差。 |
| 13 | 新建 | check_districts.py | 逐店穷举，再独立检验任意区内店数的整数构造与四条固定顺序。 |
| 13 | 新建 | check_laminar.py | 展开每一份副本和每个用量，独立检查分层计数、对称压缩、曲线以及交叉限额反例。 |
| 13 | 新建 | districts.py | 折叠区内重复菜单，用循环起点和倒序核对最坏选择。 |
| 13 | 新建 | laminar.py | 解析多层限额，计算最少安排数和根容量分段。 |

## 有序配对和证明重放程序

| 批次 | 改动 | 文件 | 内容 |
| --- | --- | --- | --- |
| 9 | 新建 | cases.py | 按保留行类型的同构关系生成四、五行图目录。 |
| 9 | 新建 | check_catalogue.py | 核对图目录、反读每份反例公式、核对独立传播记录及摘要，另做检查器负例测试。 |
| 9 | 新建 | check_rup.cpp | 独立读取正提示证明，重放反向单位传播和删除步骤。 |
| 9 | 新建 | decode.py | 独立反读布尔公式，核对每一类条件和变量含义。 |
| 9 | 新建 | generate.py | 把嵌套表与递增表的反例编码成合取范式。 |
| 9 | 新建 | verify.py | 逐个生成、求解、独立重放四行和五行配对的反例公式。 |
| 10 | 新建 | five_profiles.cpp | 独立枚举五人实例的删表计数，并区分是否用到公共号码零。 |

## 选表和联合核验程序

| 批次 | 改动 | 文件 | 内容 |
| --- | --- | --- | --- |
| 1 | 新建 | chain_quota.py | 对任意冲突图计算分组封顶下界。 |
| 1 | 新建 | check_chain_quota.py | 逐个生成选法、实际分组和小偏序的 k 层子集，独立检查封顶界及其适用条件。 |
| 2 | 新建 | check_future_prices.py | 独立核对有限证书、逐步选择器和连续间隔族的容量反例。 |
| 2 | 新建 | check_hole_game.py | 用实际位置和每一种当场删法对照带孔平移博弈，不经过用途签名或链合并。 |
| 2、3 | 新建 | future_prices.py | 求有界时距临时删表的价格证书与可执行策略。 |
| 2 | 新建 | hole_game.py | 检查带孔平移的在线删表策略和失败证据。 |
| 2、3、4、5、6、7、8、9、10、12、13 | 修改 | verify.ps1 | 整合各批 Lean 编译、内核重放、声明审计和程序重放，提供容量专项入口。 |
| 3 | 新建 | check_future_ladder.py | 对照整张容量表、逐个整数位置的对抗过程和从零开始的全层计价。 |
| 3 | 新建 | future_ladder.py | 沿占用高度传递来源行的代价，并在两两有独立冲突的行中递推必要条件。 |
| 4 | 新建 | check_coordinate_modes.py | 用枚举、独立秩检验和真实配对核对坐标覆盖与选组算法。 |
| 4、6 | 新建 | check_nested_sweep.py | 独立按删点后的连通性核对分块，再用逐对检查复核各类混排。 |
| 4 | 新建 | coordinate_modes.py | 给各行分组，以整数坐标覆盖实际冲突。 |
| 4、6、9 | 新建 | nested_sweep.py | 从两端选取配对，检查嵌套次序并组合各块方案。 |
| 4 | 新建 | offset_cover.py | 用禁差和禁和覆盖具体的冲突格，按每种禁式两条为一份精确计算最低费用。 |
| 5 | 新建 | boundary_boxes.py | 统计任意多个约束块共用若干张表时可同时延伸的边界元组。 |
| 5 | 新建 | box_width.py | 当每列比全部基础份额多两格，用不交子集的匹配判断所有表长的精确余量。 |
| 5 | 新建 | check_boundary_boxes.py | 独立检查共享行的切片上界、临界着色、取整和同比放大构造。 |
| 5 | 新建 | check_box_width.py | 独立复核固定第一维时的匹配条件、互补标签的奇偶修正和全部临界排法。 |
| 5 | 新建 | check_join_blocks.py | 以实际局部解回调、任意坏集和分块冲突图核对提前停止规则。 |
| 5 | 新建 | check_packet_boxes.py | 不依赖切片排法，复核每个初始模板、三维反例和多维临界数。 |
| 5 | 新建 | join_blocks.py | 只向各块询问小子表，用已知的局部解拼出共同选择。 |
| 5 | 新建 | packet_boxes.py | 把强制同时出现的单色子盒分组，构造多张共用表的精确临界例子。 |
| 6 | 新建 | check_ordered_cycles.py | 对照长环结构和小环穷举，检查任意长度的混合环判据。 |
| 6 | 新建 | check_path_budget.py | 核验收缩一条内部都为二度点的路径后，端点间坏配对数的统一上界。 |
| 6 | 新建 | check_path_routes.py | 直接按全表枚举及前后标签核对路径压缩、端点损失、主行方案数和回代。 |
| 6 | 新建 | path_routes.py | 把二度行压成端点约束，计算可延伸的端点方案数下界，再按需找出实际方案。 |
| 7 | 新建 | check_slope_transfer.py | 核对斜率特化证书、中心系数、隔离区间与逐参数矩阵秩。 |
| 7 | 新建 | slope_transfer.py | 固定任意图和一组整数系数斜率曲线，验证一张自由行的特化条件。 |
| 8 | 新建 | check_moment_quotient.py | 验证不分裂、重根、互补主元、稀疏图以及同一剩余类内的无穷多斜率。 |
| 8 | 新建 | check_power_four.py | 核对四行边界、核基选择、整数运算和商环运算，另附连续三行二阶证明。 |
| 8 | 新建 | check_second_moments.py | 逐点插值、逐边相乘与外积交叉核对二阶矩，验证自由斜率整族的证明。 |
| 8 | 新建 | moment_layers.py | 从有序二点配对中提取零阶、一次和二次矩。 |
| 8 | 新建 | moment_quotient.py | 在商环中整批检验中心式的根，无需先完全分解。 |
| 8 | 新建 | power_certificate.py | 核验连续幂与任意第四行配对的整系数消元证书。 |
| 8 | 新建 | power_frames.py | 生成四行幂次问题的二阶矩阵、规范化行列式和固定底数的边界证书。 |
| 8 | 新建 | power_grid.py | 在负整数网格上生成四行配对的精确行列式，独立保存每个已完成的横坐标。 |
| 8 | 新建 | power_polys.py | 提供连续幂配对证书所需的整系数运算。 |
| 8 | 新建 | power_quotient.py | 用有限商环同时验算一元多项式的全部根。 |
| 8 | 新建 | power_roots.py | 在一元多项式的所有复根上同时排除二阶矩方程的非零解。 |
| 8 | 新建 | power_sylvester.py | 直接计算完整的稀疏 Sylvester 行列式，独立复核四行证明的结式。 |
| 8 | 新建 | second_moments.py | 用一次、二次插值矩保证整族仿射配对。 |
| 9 | 新建 | check_ordered_blocks.py | 逐个带标号图核对选法，再核对不能先挑一两行的实例和由许多小块拼成的图。 |
| 10 | 新建 | capacity_lines.py | 至多一个共享名额的精确最坏计数。 |
| 10 | 新建 | check_capacity_cuts.py | 用位集合与逐行可删上界，再核对每行删三项的全部下边界和删四项的阻塞。 |
| 10 | 新建 | check_capacity_lines.py | 枚举不同团队的独立删法，与单名额下包络、断点、真实下标证人逐项核对。 |
| 10 | 新建 | check_five_capacity.py | 用合法选法的位集合独立计算五人小组的全部删除剖面。 |
| 10 | 新建 | check_group_profiles.py | 比较不同方法得到的五人小组最坏计数，逐份核对达到下界的删法和容量转折。 |
| 10 | 新建 | check_shared_capacity.py | 直接枚举同型和异型的独立选择，核对共享容量最坏数及必要假设。 |
| 10 | 新建 | check_terminal_blocks.py | 独立枚举有向子图、分组次序、外部选择、匹配割和真实选法。 |
| 10 | 新建 | shared_capacity.py | 同步重复组的代表并核验公共名额下的最少选法。 |
| 10 | 新建 | terminal_blocks.py | 先确定最后一组，计算最优统一余量和瓶颈子族。 |

## Lean 模块

| 批次 | 改动 | 文件 | 声明数 | 内容 |
| --- | --- | --- | ---: | --- |
| 1 | 新建 | ReciprocalRank.lean | 8 | 用互补多项式和正权平方和排除秩不足。 |
| 1 | 新建 | StrictQuota.lean | 13 | 在各坐标严格增加的偏序上给出封顶计数界。 |
| 1 | 新建 | StrictQuotaStep.lean | 11 | 估计删去部分保序图后单步还能保留多少选择。 |
| 1 | 新建 | StrictQuotaTower.lean | 10 | 逐张加表并传递封顶计数下界。 |
| 2 | 新建 | FutureLayers.lean | 10 | 估计按未来最高占用选取时的保留量。 |
| 2 | 新建 | FutureObstruction.lean | 3 | 利用共同目标的候选构造阻塞。 |
| 2 | 新建 | FuturePressure.lean | 5 | 沿行追踪未来请求的折扣总量。 |
| 2 | 新建 | FuturePrice.lean | 9 | 用非负价格累计对未来请求的影响。 |
| 2 | 新建 | HoleRanks.lean | 7 | 依据逐状态证书检查有限表博弈。 |
| 2 | 新建 | JumpDelayGame.lean | 10 | 刻画允许临时指定到达时刻的删表博弈。 |
| 2 | 新建 | JumpDelayLimit.lean | 11 | 确定可跳行双间隔问题的首次失效长度。 |
| 2 | 新建 | TwoDelayLimit.lean | 7 | 在双截止时刻约束下核验短步策略。 |
| 2 | 新建 | TwoDelayObstruction.lean | 11 | 用重复的两条通道构造双间隔阻塞。 |
| 3 | 新建 | FutureAttack.lean | 12 | 以完全连接的多批行建立对抗策略。 |
| 3 | 新建 | FutureLadder.lean | 10 | 推导首次到达危险占用高度前的分层约束。 |
| 3 | 新建 | FutureLedger.lean | 8 | 将每笔当前占用和来源行的原有占用一起计费。 |
| 3 | 新建 | FutureMillionLower.lean | 8 | 核验百万间隔所需保留数的下界。 |
| 3 | 新建 | FutureMillionUpper.lean | 6 | 核验百万间隔从 940 起递推 60 步的上界。 |
| 3 | 新建 | FutureSuffix.lean | 6 | 按顺序选择末尾的目标批次。 |
| 3 | 新建 | FutureTrace.lean | 5 | 核对移除当前行与增加占用的单步变化。 |
| 4 | 新建 | ChoiceGluing.lean | 5 | 证明只共用一行时各块的删量预算可以相加。 |
| 4 | 新建 | ModeAllocation.lean | 5 | 分配各行的候选组和所需局部预算。 |
| 4 | 新建 | NestedEnds.lean | 8 | 证明嵌套部分按包含比较时的混合选择。 |
| 4 | 新建 | NestedSweep.lean | 4 | 核验从两端逐步取对的条件。 |
| 4 | 新建 | OffsetMenu.lean | 6 | 从行内单射的整数坐标建立禁配表示。 |
| 4 | 新建 | PairCharts.lean | 4 | 将新坐标里的无冲突解还原成原候选对。 |
| 4 | 新建 | PairCommonCenter.lean | 3 | 用公共中心的固定倍率表示处理混合配对。 |
| 4 | 新建 | PairLogLabel.lean | 9 | 为有限个非零实数构造保留符号的对数标记。 |
| 4 | 新建 | PeelChoice.lean | 2 | 从任一非空余表可执行的一步得到全表方案。 |
| 5 | 新建 | BoxFive.lean | 6 | 限制五乘五二色表里只有一个单色矩形时的颜色数。 |
| 5 | 新建 | BoxFiveLift.lean | 9 | 由两个强制单色矩形推出共用三行的定量下界。 |
| 5 | 新建 | BoxHarvest.lean | 9 | 逐块保留能延伸的共同选择并计算剩余规模。 |
| 5 | 新建 | BoxIncidence.lean | 21 | 用出现次数约束共用多行的联合余量。 |
| 5 | 新建 | BoxMatch.lean | 7 | 以剩余容量的差距控制匹配构造。 |
| 5 | 新建 | BoxPackets.lean | 6 | 按组计数同色子盒并累计各组所占容量。 |
| 5 | 新建 | BoxParity.lean | 10 | 处理互补标签对应同一对点引起的奇偶修正。 |
| 5 | 新建 | BoxPeriod.lean | 6 | 用分段拼接的反例证明次可加性。 |
| 5 | 新建 | BoxRectangle.lean | 12 | 核对五乘五底面上的矩形计数。 |
| 5 | 新建 | BoxRoute.lean | 7 | 用有标签的路径构造容量匹配。 |
| 5 | 新建 | BoxSchedule.lean | 4 | 核对指定组的切片排法和容量限制。 |
| 5 | 新建 | BoxSlope.lean | 8 | 用二项式整数凸性估计所需的切片总数。 |
| 5 | 新建 | BoxThreshold.lean | 6 | 把普遍下界与逐组构造合并成精确门槛。 |
| 5 | 新建 | FiveCells.lean | 16 | 核对两种五乘五构造的有限模板。 |
| 5 | 新建 | FiveExact.lean | 7 | 给出一百组覆盖全部带色矩形的精确构造。 |
| 5 | 新建 | FiveTemplates.lean | 11 | 将模板中的两个矩形搬到指定位置。 |
| 6 | 新建 | CycleRelation.lean | 10 | 证明相容关系首尾相接时的闭环条件。 |
| 6 | 新建 | PathBudget.lean | 6 | 在中间表上合成端点相容关系。 |
| 6 | 新建 | PathPressure.lean | 4 | 用双向费用约束路径上各表的负担。 |
| 6 | 新建 | PathRecurrence.lean | 6 | 逐行回填并核对选择数递推。 |
| 6 | 新建 | PathSubdivision.lean | 2 | 把细分图上的内部路径转成端点约束。 |
| 7 | 新建 | RankTransfer.lean | 5 | 处理指定列与主元行在特化时的秩。 |
| 7 | 新建 | SplitHeight.lean | 4 | 估计分解过程的系数高度。 |
| 7 | 新建 | SplitInterpolation.lean | 3 | 将共同零点条件转成有次数界的组合。 |
| 7 | 新建 | SplitSign.lean | 2 | 用因子主项与剩余绝对值之和确定符号。 |
| 8 | 新建 | CenteredGrid.lean | 9 | 核对乘积插值权重提取中心项与高两次项的公式。 |
| 8 | 新建 | CenteredMoments.lean | 13 | 给出居中插值的额外两层矩。 |
| 8 | 新建 | MomentDescent.lean | 4 | 将有限域互素证书提升为特征零上的无公共根结论。 |
| 8 | 新建 | MomentEquations.lean | 7 | 把高两层矩公式用于中心总次数的多元式。 |
| 8 | 新建 | MomentObstruction.lean | 7 | 合并一次与二次条件，给出不可满足的代数判据。 |
| 9 | 新建 | BlockObstruction.lean | 7 | 证明先后处理两组时能使某一行受阻的条件。 |
| 9 | 新建 | OrderEncoding.lean | 4 | 核对两个有序位置间的布尔比较编码。 |
| 9 | 新建 | UnitRefutation.lean | 6 | 核验只用反向单位传播的证明步骤。 |
| 9 | 新建 | WidestPair.lean | 4 | 以极端位置的最宽嵌套对控制后续选择。 |
| 10 | 新建 | CapacityLines.lean | 7 | 将一个公共名额的非零局部计数化为直线代价。 |
| 10 | 新建 | CommonWorst.lean | 14 | 在同一菜单下用统一档位实现最坏选择。 |
| 10 | 新建 | LoadWeights.lean | 9 | 证明吸收固定组时仍保持对数凹性。 |
| 10 | 新建 | ProfileIntervals.lean | 5 | 核对局部支撑相加后仍为连续整数区间。 |
| 10 | 新建 | ProfileMinimum.lean | 4 | 在正最小值处逐份同步同类型的计数表。 |
| 10 | 新建 | ProfileMix.lean | 7 | 用二阶子式展开比较两个混合计数。 |
| 10 | 新建 | SharedLoad.lean | 10 | 对用量表按次数和组合总数求和。 |
| 10 | 新建 | TerminalCosts.lean | 6 | 按组内费用和组外费用分别计算剩余量。 |
| 10 | 新建 | TerminalGroups.lean | 13 | 核验从末组开始反向分解的条件。 |
| 10 | 新建 | TerminalSource.lean | 4 | 将候选末组缩到强连通的子组。 |
| 10 | 新建 | TerminalUse.lean | 2 | 用分组证书承受逐行基础删量和统一额外删量。 |
| 11 | 新建 | BinaryMinimum.lean | 7 | 用两个整体安排给出任意容量下的最小计数。 |
| 11 | 新建 | BinaryPrefix.lean | 10 | 将固定方案与占用名额的两档选择化为前缀问题。 |
| 11 | 新建 | CapacitySwitch.lean | 8 | 核验二元用量表切换的先后条件。 |
| 11 | 新建 | PrefixRatios.lean | 6 | 验证递增名额模型的前缀比递推。 |
| 11 | 新建 | PrefixTotals.lean | 11 | 将前缀比公式落实到乘积系数的部分和。 |
| 12 | 新建 | ChainProduct.lean | 6 | 以乘积边际代替对数，核对多条路径的共同下界。 |
| 12 | 新建 | ChainProof.lean | 9 | 用合法步骤集给出单链及混合顺序的全局不等式。 |
| 12 | 新建 | ChainRounding.lean | 8 | 证明对数取整和秩平方修正的最优性保证。 |
| 12 | 新建 | ChainWindow.lean | 5 | 核验移动容量的最优档位单调性和同端点插值。 |
| 12 | 新建 | LoadMinor.lean | 7 | 核对两份用量表与移动验收权重的二阶比较。 |
| 12 | 新建 | PriceAverage.lean | 9 | 以不同路径的价格偏差证明四条路径的严格乘积。 |
| 13 | 新建 | DistrictPowers.lean | 6 | 用非负余项的递推证明任意区内店数的幂次界。 |
| 13 | 新建 | QuotaCrossing.lean | 11 | 证明交叉限额的反例、三店数字和任意倍数差距。 |
| 13 | 新建 | SymmetricMinimum.lean | 4 | 证明存在由所有保成本对称变换固定的最大最优点。 |
| 13 | 新建 | TreeExtremes.lean | 5 | 证明最小最优点、展开后的唯一性和容量中点界。 |
| 13 | 新建 | TreeLoads.lean | 14 | 核验树形合并中卷积和逐项验收保序、保持对数凹。 |
| 13 | 新建 | TreePaths.lean | 18 | 核验任意深度的分支比较与根窗口移动。 |
| 13 | 新建 | TreeTests.lean | 13 | 用确定用量的局部表反推出三类必要条件。 |
