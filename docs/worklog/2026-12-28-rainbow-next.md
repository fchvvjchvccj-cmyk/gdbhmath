# 继续核对配对、计数、临时删表和多方共用表

整理　**Le Cao**　·　[首页](../../README.md) · [总索引](../README.md) · [推导、计算与复核记录](README.md)

*阶段记录。结论以当时的输入、参数和核验范围为限。*

[本轮逐文件清单](2026-12-28-rainbow-files.md) · 打开四店演示 · [先看能用在哪些问题上](../assets/RAINBOW-SELECTION.md) · [共同选择的日期地点例子](../assets/RAINBOW-GLUING.md) · [一次判定整族表长](../assets/RAINBOW-BOX-WIDTH.md)

- 日期为 2026-12-28。本轮只做本地研究，不发题、不交证、不推送。
- 基线为 原版本。按本地计算指南设置目录，所有临时文件都在 。本机有其他工作并发，Lean 用单线程，未停止其他进程。
- 证明入口见[保序禁配与循环群](../assets/RAINBOW-PROJECTION.md)、[互补指数与插值](../assets/RAINBOW-ALGEBRA.md#先看表长有富余时能多得到什么)、[带孔窗口](../assets/RAINBOW-WINDOWS.md)。

## 同已有资产的关系

沿用[上一批记录](2026-12-27-rainbow-selection.md)和  的 32,697 个跨台任务摘要。另按反链、相对位置、表示次数、在线选择、配对和列表冲突六类线索筛查。归档为 。对命中的 42 份邻近材料重新读取并按记录的 SHA-256 核对。筛查依据是已取到的公开版本和关键词，不能保证涵盖未公开内容、异名写法及后续新提交。

- [研究台的链分解](https://github.com/CGandGameEngineLearner/goldbach-proofs/blob/fad407b16b4bf75ab64e305a2370bed8cbe5ed9d/lean/Conjectures/Goldbach/Dilworth1950PosetChainDecomposition.lean)可用于理解禁配表分拆。这里新做的部分是任意旧选择上插入一列时的分级与损失估计，以及不要求后邻成团的多行封顶计数。
- [研究台的 Pollard 定理](https://github.com/CGandGameEngineLearner/goldbach-proofs/blob/fad407b16b4bf75ab64e305a2370bed8cbe5ed9d/lean/Conjectures/Goldbach/Shao2014Density5over8VinogradovAndSharpness/PollardTransference.lean#L155)已经覆盖素数模的两表重表示。因此只把它当作输入。将其用于各旧平移类、扣除相对禁差并把饱和后的配额传回旧表，得到多行递推。合数情形另给出最小加法阶证明。
- 本地 `ReciprocalSelection` 已能选一点。给任意测试多项式补互补因子，再用 `ProjectionRank` 中的观测集合记号，得到整盒插值与选法计数。上述整套推广在本轮核对的材料中未见同样结论。没有作全网首创判断。

## 计数实测

 通过。日志 `check_chain_quota.json`。独立核对 4,672 张二元禁配表的最小保序分解，4,251 个可用配额的实际等级子集，1,911 个多行有序随机例，360 次全部添表排列，375 个整数禁差例，2,149 个随机循环群例，96 个区间取等例和 16 个错误输入。模 2 至 7 的所有非空两表，对 56,972 种参数按表示数先删最重的差，检查 160,910 个配额，其中 81,307 个取等。随机种子 341284。

[GN43](https://www.goldbach.tech/?lang=zh&lemma=L-goldbach-gn43-rainbow-separated-calipers) 实例取 $N=25\,165\,824$，来自上轮已双算的 `prime.jsonl`，SHA-256 为 `ac1feba54a1dd38e9b7c1d13243d15d347748def53663e17c907a9a4d95a1dc2`。第 $j$ 行的两端为 $x_j,x_j+6j$。对 $i\ne j$，冲突只可能在 $x_i-x_j\in\{0,6j,-6i,6(j-i)\}$，是四条保序图。按 576 张表从短到长加入，从零开始编号，余量 $a_i=q_i-4i$ 最小为 1,557。令 $N_0=\prod a_i$，$N_1=N_0-\prod(a_i-1)$。两数均为 1,970 位，首 14 位分别为 `73616616412289`、`15526317395837`。因此不同相对位置超过 $1.55\times10^{1969}$ 种，超过直接以 $N_0$ 除以最短表长所得保证的 328 倍。完整整数保存在日志。这是该实例的保证，与证明所有偶数都有足够多的素数起点相隔一步。

五环、每表 4 项、每边禁相等，用上轮 `project.py` 预算 1,000,000 逐层算秩，$k=1,2$ 均完成，得到 209、239。保序法给 192、216。前者对该小题更强，后者可以按图直接大规模计算。

对 `StrictQuota`、`StrictQuotaStep`、`StrictQuotaTower`、`ReciprocalRank` 依次运行  和 `leanchecker -v <模块>`。四个模块的内核重放通过，`AuditCounts.log` 检查 42 条声明，只有标准公理。源文件哈希见 `AuditCounts.sha256`。

## 带孔平移和任意禁配图的临场删表

上一批 [§7 的五行例子](../assets/RAINBOW-WINDOWS.md)只有一对间隔。现在按实际到达的信息和可否临时跳行分别处理，在[同文 §8–9](../assets/RAINBOW-WINDOWS.md)给任意有限形状的精确倒推、永久策略和两个间隔的首败公式。另见[任意禁配图上的长期选择](../assets/RAINBOW-ONLINE-PRICES.md)，对时距至多 $M$、每两行至多 $h$ 对冲突、单项未来总损失有界的图，保留量有平方根首项，等重连续间隔给出匹配的首项下界。没有把提前看到删法的静态保证移植到临场场景。

- ，日志 `check_hole_game.json`。两间隔闭式和完整倒推对照 90 组。独立枚举原始位置、展示和应手，连续、临时跳行分别 780 组，截到 5 行，短间隔跳行另算到 6 行。比较精确门槛与充分界 172 组，实际检查 45 手永久应对，拒绝 8 个错误输入和 3 份错标签。连续间隔 $M=2$ 至 9 另用未分组向量迭代到稳定或失败。随机种子 762181。
- ，日志 `check_future_prices.json`。181 组连续间隔族都核算直接参数和任意历史上界。132 份按层、110 份价格证书，97 个展开到实际整数位置的容量反例，350 张随机图对照一次和两次回看，13 个错误输入。对有限图实际走 1,080 步按层、2,580 步价格、2,580 步任意历史，按每行最后新增的占用重新核算折扣和总价。统计量种子 420284，选取种子 271863。
- 沿用上面的严格编译和内核重放命令，新增 `TwoDelayObstruction`、`TwoDelayLimit`、`JumpDelayGame`、`JumpDelayLimit`、`HoleRanks`、`FuturePrice`、`FuturePressure`、`FutureLayers`、`FutureObstruction`。9 个模块通过，`AuditWindows.log` 的 73 条声明逐项核名和公理白名单，源文件哈希见 `AuditWindows.sha256`。两个间隔的闭式以预约时刻博弈为对象。逐状态判据以合法后继集合为输入。价格和按层论证已形式化关键不等式与容量推论，位置归约、一般图到数值假设、逐行迭代及渐近推论见纸面证明。未向研究台执行写操作。

“临时删、在线选择、相对位置、反链、仿射配对、端点互异、禁差”分别返回 1、1、23、13、25、8、2 项，其余“带孔窗口、平移代表、保序禁配、在线匹配、彩虹匹配、临时跳行、禁配图、多重冲突”均为 0 项。核读相邻题面，[等长窗口三分法](https://www.goldbach.tech/?lang=zh&lemma=L-goldbach-window-deletion-trichotomy)是上一轮等长实心窗口，[阈值证书](https://www.goldbach.tech/?lang=zh&lemma=L-mols-ten-prophet-threshold-certificate)处理期望值，[两表禁差](https://www.goldbach.tech/?lang=zh&lemma=L-goldbach-two-list-restricted-sums)关心和值，有序匹配三题关心单色非嵌套匹配。查询尚未发现相同的带孔首败分类或任意时距图的临场公式。搜索词、取样源和未公开工作均限制查重结论。

已把新模块、检查脚本、可验证样例接入 `tools/rainbow_selection/verify.ps1`。复核 ，对应目录中 76 份标准输出、所有错误日志为空，`finished.txt` 已写出，`future-price-checks.log` 和 `hole-checks.log` 与各自单独的 JSON 一致，原 `price-checks.log` 保留 800 例。Lean 采用上面两批增量重放，未重复编译上一轮已通过的模块。

## 继续收紧临场保留数

详见[方法笔记 §7–9](../assets/RAINBOW-ONLINE-PRICES.md)。将末批中过于拥挤的行单独取出来，按更小的空项数递推，可给出任意大小完全有序冲突子图的反例，前提是指定的冲突端点独立。正向给每个单位附加来源行负担，逐层累加。在每次选择至多影响一个未来位置时，最坏图和连续间隔族都有 $\sqrt{hkM}+\Theta_{h,k}(M^{1/4})$ 的门槛。极限推导见纸面证明。并未确定四次方根项的最佳常数。

以每种间隔一条通道、每行一项、最大间隔一百万为例，先前的 1,001 至 1,151 收紧到 **1,012 至 1,063**。留 1,011 项时 999,593 行就足够迫败。保留 1,063 项时在高度 1,000 会要求总费用至少 2,007,040，而总额只能有 2,000,000。两个整数论证也已分别编写成本地 Lean 证明。四项需求、每间隔三条通道、同样跨度时，区间从 3,464 至 3,874 收紧到 3,505 至 3,705。

- ，见 `check_future_ladder.json`。核过 46,800 组前缀截断与二次式尾项、443 组容量上限、61 份逐层计算、309 份被拒绝的错误数字。跨度 $10^{42}$ 时触发 20 万项预算，仍可用未展开尾项的保守上界。小图直接核验 1,583 个应答节点，其中终局 914 个，220 个终局进入第二批及以后。另对 284 局按实际整数位置逐项核验 51,387 行，最深三批，种子 64271。核对 66 个加入其他冲突并穿插行的子图，拒绝 198 个违规子图。
- ，77 份标准输出，错误日志全空，核对 `finished.txt` 和百万跨度输出。旧的 172 组精确门槛比较继续成立。另有 137 张逐层计费证书和 1,080 步实际出手使用新判据。比对整层计价时发现原取样起点可能跳过多重通道中已可开始计费的几层，改从 $\max(1,\lfloor W/\lceil B/h\rceil\rfloor)$ 开始。
- 按本记录首批同样的编译、重放与公理白名单流程核对 `FutureSuffix`、`FutureAttack`、`FutureLedger`、`FutureLadder`、`FutureTrace`、`FutureMillionLower`、`FutureMillionUpper` 共 7 模块。`AuditLadder.log` 含 55 条声明，源文件哈希见 `AuditLadder.sha256`。形式化达到抽象攻击、整条轨迹和两端具体数字。将原始整数位置和逐步选项归约到它们的论证在方法笔记中。脚本代码未形式化。

## 混合配对、坐标和分块

见[方法及证明](../assets/RAINBOW-COORDINATES.md)。共同不动点法去掉正负斜率混用时对积和式非零的要求，按实际邻居数给行长。另有不要求共同中心的两端选取法，能处理一张嵌套表或合起来可按包含排序的嵌套表。用割点处可延伸值的个数把各块定理拼起来。任意冲突表也可以按候选分量恢复整数坐标，用匹配和覆盖奇偶性算禁和、禁差的总费用。尚未解决任意图、任意中心与任意多个正负斜率组合的统一门槛。

沿用首批严格编译、内核重放及逐条公理检查。`PairCharts`、`PairLogLabel`、`PairCommonCenter`、`ModeAllocation`、`OffsetMenu` 共 27 条声明，见 `AuditChart.log`。`ChoiceGluing`、`PeelChoice`、`NestedEnds`、`NestedSweep` 共 19 条声明，见 `AuditNested.log`。同名 `.sha256` 记录源文件哈希。Lean 证明公共标号、共同中心、选组与禁式覆盖的充分性、只共用一行的拼接、两头扫描的全图结论。最小费用奇偶性、消元及程序另有笔记论证和独立实测。

- ，见 `check_coordinate_modes.json`。三乘三与四乘四的全部 66,048 张二分图逐一穷举最小费用。初始强制差数为奇数而可以翻转的分别 36、384 张，确需多一份的分别 18、512 张。独立矩阵秩核对 450 次标号，307 次可分。种子 980237，1,000 个随机冲突实例直接枚举得到 629 个可解，自动方案证明其中 415 个，手给随机组证明 327 个，合计判据命中 242 个。320 组有理共同中心全部选满，含 285 组混合符号。拒绝 27 个错输入及证书。把四条单调对应不能保证有解的反例列成 12 条部分匹配，逐一核对 125 个选法。
- `scrambled` 用种子 7215、17043 生成两类完整改名数据，行数 3、4、6、10、16、24。保留两张 24 行数据的置换、选表序列和实际 24 对结果。旧 `solve(data,0)` 在全匹配六例与混排较大的三例未直接找到解，`coordinate_modes.solve(data,1)` 全部给解，重新核对原始端点。节点一至多访问一次回溯根。其余旧程序的代数开关不在这次对比中。
- ，见 `check_nested_sweep.json`。对 1 至 6 点全部 33,867 张简单图，检查每条边恰在一块、拼接时只有一个公共顶点，同时用逐点删除后的连通分量独立核对划分。700 个子列最大长度核验。种子 134187，1,100 个随机实例逐对检查，另有 150 行树，149 个块共调用 711 次局部扫描。旧三行不能安全开始的例子仍返回 `unknown`。
- ，85 份日志，错误文件全空。`finished.txt` 已生成，两份新增测试输出与单项运行的 JSON 等同。存在性、实际下标、两端选取三种命令行输出均经 `--verify` 复核。

共同不动点、分组选择、交错圈、混合斜率、保序匹配各 0 项。禁和 4 项、最小点覆盖 1 项、二分图最小 2 项、双连通块 2 项、共同中心 5 项、嵌套配对 1 项、坐标覆盖 1 项。直接用到的是[研究台 Kőnig 定理](https://www.goldbach.tech/?lang=zh&lemma=L-goldbach-konig-1931-bipartite-matching-vertex-cover)的最小基数等于最大匹配。本地 [SIGN-LEADING](../assets/SIGN-LEADING.md)、[SIGN-LAYERS](../assets/SIGN-LAYERS.md) 用最小顶点覆盖处理相反窗口，并不把禁差和禁和分别向上取半。

## 多方同时延伸到几张共用表

[主文](../assets/RAINBOW-GLUING.md)把每一方的失败范围放在同一张表上，以禁止同色子盒刻画原问题。局部子问题只需要按请求给一个证人。共用一行的“坏项数相加”是它的一维情形。[二维构造](../assets/RAINBOW-BOX-CONSTRUCTIONS.md)处理均衡、成组和全比例放大。[任意宽度公式](../assets/RAINBOW-BOX-WIDTH.md)用不交标签的匹配处理一色供应过多的情况，另给互补标签的奇偶修正。命令和输入格式见[主文 第 7 节](../assets/RAINBOW-GLUING.md)。

### 和既有方法怎样衔接

沿用第一批固定快照。详见 `local-boxes.json` 和 `official-boxes.json`。再次提取去掉迁移副本等的 103 份附近源文件，核对原记录的 SHA-256，文件见 `boxes-source/`，`boxes-source-index.json` 另摘录其中 71 份的相邻文本。

- [研究台 Kővári–Sós–Turán 界](https://github.com/CGandGameEngineLearner/goldbach-proofs/blob/fad407b16b4bf75ab64e305a2370bed8cbe5ed9d/lean/Conjectures/Goldbach/KovariSosTuran1954ZarankiewiczBipartiteBound.lean#L32)有单色的共同邻域双计数。这里用到这个基础计数，保留相邻二项式的整数差分，另做多方同时可用数、空位与违例的加维递推、达到等号的分组和放大构造。
- [P643](https://github.com/CGandGameEngineLearner/goldbach-proofs/blob/fad407b16b4bf75ab64e305a2370bed8cbe5ed9d/lean/Conjectures/Erdos/P643.lean#L20676)中用横截块代替 Baranyai 分解，问题是重复的不交并。这里的均衡论证允许附加标签、不同子集大小、部分供应和各轴保持，解决把指定子盒分到模板中。Hall 匹配定理本身直接用 Mathlib。
- 本地 `ChoiceGluing` 只需去掉每块不能延伸的至多指定项数。共用多行后，简单相加会漏掉小子盒和任意删法的要求。新的 `join_blocks` 把共同解和全部私有行放回原冲突表检查。

`lookup/` 的“单色矩形”共 203 项，202 项来自对数秩组，1 项来自数学百科。“Ramsey”共 53 项。“单色子矩阵、Zarankiewicz、Baranyai、共同选择”依次为 1、3、1、4 项。另查“单色长方形、单色盒、单色方格、盒子拉姆齐、二分拉姆齐、网格拉姆齐、矩形染色、禁止矩形、单色子盒、单色方阵、二分图拉姆齐、多色矩形”均无返回。上述检索范围内未找到相同的多维递推连同构造，或相同的按表长分段匹配和补集修正。经典矩形结论、均衡交换、路径计数和匹配原理本身不当作首创。关键词筛查不能排除用别的表述已经出现的结果。

### 核验范围

同第一批的本地单线程严格 Lean 命令逐个编译，随后 `leanchecker -v` 重放，检查每个公开声明的依赖。每组都有同名的 `.lean`、`.log` 和 `.sha256` 清单。

| 日志前缀 | 模块 | 声明数 | 已核到哪一步 |
| --- | --- | ---: | --- |
| `AuditBoxes` | `BoxIncidence`、`BoxSchedule`、`BoxPackets`、`BoxThreshold`、`BoxSlope`、`BoxRectangle`、`BoxFive`、`BoxFiveLift`、`FiveCells`、`FiveTemplates`、`FiveExact` | 106 | 加维上下界和精确最小值，整数差分，五乘五的两重强制、两个有限模板、分组及第三、第四行临界值 |
| `AuditHarvest` | `BoxHarvest`、`BoxPeriod` | 15 | 逐块提前结束的正确性，次可加数列到达有理下界后的稳定性及五乘五放大的单色上界 |
| `AuditWidths` | `BoxMatch`、`BoxParity`、`BoxRoute` | 24 | 右侧子集的余量推出单射匹配，点权对和界及完整列数，等频路径推出子集余量 |

一般均衡交换、放大时的完整排列、具体的子集路径对称性、将原始列归约到点权，以及程序实现还有纸面与可执行核验，未宣称全部形式化。`FiveCells` 使用 `decide +kernel`。所有八组本地审计逐项核名和比对源文件哈希，共 45 个模块、361 条声明，没有超出 `propext`、`Classical.choice`、`Quot.sound` 的依赖。

- `check_boundary_boxes`，种子 60741。对照 7,750 个整数上界、8,191 次子集编号。小型二色问题独立枚举 495 例，其中 62 例有正保证，所测下界都达到实际值。临界表一至五维分别展开 456、393、249、231、156 例。800 张任意矩形进行了 5,481 次交换，原始均衡法与下界相等 516 次。等费的 224 组全相等。同比放大检查 650 份压缩证书，588 份另行全部展开，五乘五奇偶性另核 80 例和一份 3,001 倍的输入。拒绝 25 个错误样本。
- `check_box_width`，种子 184503。枚举 3,272 个右侧子集，1,981 种剩余供应的分组，68,424 组点权。互补标签核对 483 个表长，12 组直接枚举完整列、1,348 个不同剩余状态，有 48 组奇差参数严格改变门槛。七项例子计算 14,175 个宽度，166 次展开原图，另算 $10^{70}$ 倍。随机 640 组，原始尺度有 192 组全宽度判据未决，放大后另测 2,750 次充分条件。原尺度或达到充分倍数的 1,062 次展开中，350 次严格改进原逐列构造。拒绝 14 份错误证书。
- `check_packet_boxes`，种子 624046。对 $5\times5$ 的满表按首列和其余列置换对称性压缩，枚举 157,080 例，45 例恰有两矩形。逐层独立核对 $5\times5\times101$、$5\times16\times1801$、$7\times29\times11369$，体积 2,525、144,080、2,307,907，分别留下 1、2、3 个位置。标签用量分别为 200、3,600、34,104，恰好各用一次。另有 48 个五乘五变预算例，三种非等费输入共 32,295 个标签，80 份高维展开、600 个点查询、17 个拒绝例。
- `check_join_blocks`，种子 201492。核对 240 个单表次序、300 个随机例、40 次所有次序对照和 12 张实际冲突图。五乘五的私有行例，只有共用下标 $(4,4)$ 可以成功。关闭全表展示，只答小盒，在前两张三维极端例中分别询问 1,264 和 144,084 次，完整找回唯一的一组和仅有的两组。另拒绝 10 个错误样本。

### 集成复算与续算位置

使用 。最终目录  内 103 份标准输出非空，对应错误日志全部为空，`finished.txt` 为 `2026-12-28T10:07:32.6999056Z`。此次集成只执行 Python，Lean 核验用上述八批增量记录。

在较早一轮 `20261228-rainbow-boxes` 中有 100 份输出。当时尚未加入任意宽度的结果。加入后三份新增输出是 `box-width-checks`、`parity-grid` 和 `parity-grid-verify`。中间一次 `20261228-rainbow-pin` 复核期间正好修正了 `BoxRoute.lean` 的求和次序，源码一致性检查报告此文件变更，未作为完成记录。最后一轮定稿 103 份输出逐字节相同，四份直接测试的 JSON 也与单独运行相符。

本批在 `lean/` 增加上表的 16 个模块，在 `tools/rainbow_selection/` 增加 `boundary_boxes.py`、`packet_boxes.py`、`join_blocks.py`、`box_width.py` 以及对应的四个测试，更新 `verify.ps1`。文档入口是 [RAINBOW-SELECTION](../assets/RAINBOW-SELECTION.md) 和本节列出的三篇新笔记。没有研究台写入。

## 任意混合环、细分图和逐对计数

本批承接 原版本 之前的有序子表方法。第四批中三行卡住的记录保留为当时程序的行为。[混合环](../assets/RAINBOW-CYCLES.md)已经补足该例及同类任意长度的问题。[路径与分叉](../assets/RAINBOW-PATHS.md)用到另一个事实，全禁矩形两侧的权重和界可沿长链接续。再用两端总接触数，把各条路收缩为至多 6、12 或 24 个禁配。例子全部可取到等号。逐边计数适用于一般的二元冲突。

其中 `Hpw23sCrossInvert` 处理两点间整块禁配的计数反演，`UniformSubdivisionsRegularAndHighMinDeg` 研究细分子图。已有链分解和局部相容问题可作基础。沿用旧批的“嵌套配对、双连通块、保序禁配、仿射配对、混合斜率”检索。在已查范围内没有见到这里的三个数连同锐例、混合环的集合封闭证明或这组细分图门槛。不把布尔关系复合、沿路径回代或删点归纳等一般手法当作新发现。

新增 28 条声明，从三段覆盖归纳到任意多段、全禁矩形沿中间表拼接、实际方案集的计数递推、有向费用推出乘积界、数值上界推出高连接主行的方案数。9 批合计 50 个模块、389 条公开声明。严格编译、`leanchecker -v` 重放、逐项公理和源码摘要检查均通过。可接受公理范围同前。具体端点几何、有限模式穷举和算法实现未全部转写为 Lean。

没有开优化开关，所有断言均参与检查。

- `check_ordered_cycles` 计算 197 个递增端点词、147 与 7,783 个矩阵。连续递增段保留数为 778、780、780。三种段的代表数为 27、53、42，合并后迭代 46、53、44，检查非零对角及集合封闭。三角形单列 8,989 种。探索时另用 `mix_relation.py`、`relax.py`、`cycleclose.py` 等按不同方式核对矩阵族。正式证明不依赖这些探针。
- `check_nested_sweep` 种子 134187，加入 3 至 9 行所有 1,016 种类型次序，21、128、1,024 行各一张大环，80 张共享割点的多环图。新测试合计调用环求解 7,598 次，核对局部冲突 192,066 次。所有实际解按原表再验。旧三角形现在返回 `(1,7),(2,3),(4,5)`。
- `check_path_budget` 枚举 49,729 个需要继续检查的计数对，12 个需检查 20 次接触全部用满时的几何。复核 585 个候选排列，剩两种，各有两种对面计数，全部按唯一留项排除。
- `check_path_routes` 种子 302611，四种等号情形和 3,000 个随机路径，共 60,963 组端点选择，2,792 组不可补齐。850 张小图直接枚举 120,204 次，505 张有解，全部找回，482 张得到正计数保证并拒绝 482 份改错下界。另测纯环、平行路、空表和模 7 输入。主行完全图 23 点，细分后 276 行，3,498 个实际禁配，计数下界和实选方案均按原表复核。

本批增量集成命令 。完成时间 `2026-12-28T10:55:18.8634196Z`。和前一批相比，九份新输出为三个测试和三对求解、验证命令。旧输出中仅 `nested` 和 `nested-checks` 因加入环的统计和测试而变化。四份独立 JSON 与集成测试相同。

文件包括上面五个 Lean 模块、`tools/rainbow_selection/` 中的 `nested_sweep.py` 及其检查、`path_routes.py` 及其检查、`check_ordered_cycles.py`、`check_path_budget.py` 和 `verify.ps1`。补充 [总览](../assets/RAINBOW-SELECTION.md)、[坐标篇](../assets/RAINBOW-COORDINATES.md)、混合环和路径两篇笔记及本记录。

## 留一张表自由选斜率

[证明](../assets/RAINBOW-TRANSFER.md)从每条边的四个最高次端点差出发，先用一个有全部实根的参数范围，再用插值和列空间转移。只读查询“插值矩阵、代数无关、多项式余式、组合零点”依次为 5、4、1、11 项。“全实根、特化原理、秩下降、矩阵特化、斜率配对、交错实根、零点转移、无公共根、结果式”未返回题目。其它检索按前几批口径。

这次又用两组关键字比对同一公开版本。`official-jets-original.json` 是二阶矩和插值筛查，193,645 份命中 272 份。`official-split.json` 是矩阵秩、实根和配对筛查，193,645 份命中 155 份。`local-split.json` 读取本地 5,030 份命中 77 份。探索脚本误用了先前两个缓存文件名，已分开存放两份公开版结果，`split-survey-fixed.py` 改正了目标路径。较早的本地二阶筛查只保留 `jets-survey.log` 中的 4,992 份、50 个命中的计数，重新以 `local-jets-fresh.py` 筛查的 5,039 份、51 个命中见 `local-jets-fresh.json`。

`split-near.py` 重读两组命中的 11 份相邻公开源文件，逐一查 SHA-256。原件见 `split-near/`，摘录及对应关系见 `split-near.json`。

- [Green–Tao 普通直线的 Sylvester 矩阵](https://github.com/CGandGameEngineLearner/goldbach-proofs/blob/fad407b16b4bf75ab64e305a2370bed8cbe5ed9d/lean/Conjectures/Goldbach/GreenTao2013OrdinaryLinesDiracMotzkin/BezoutSylvester.lean#L29)用两式的系数移位和共根推出行列式为零。这次把一批辅助式放到同一列空间，允许不同根选择不同的辅助式，在整族可能的冲突上只控制转移分母。
- [研究台的局部插值](https://github.com/CGandGameEngineLearner/goldbach-proofs/blob/fad407b16b4bf75ab64e305a2370bed8cbe5ed9d/lean/Conjectures/Goldbach/OaiDec12B17TrdegGeRationalrank/Part008LocalInterpolation.lean#L650)和[共框架比较](https://github.com/CGandGameEngineLearner/goldbach-proofs/blob/fad407b16b4bf75ab64e305a2370bed8cbe5ed9d/lean/Conjectures/Goldbach/OaiDec12B17TrdegGeRationalrank/Part084MeasurementComparison.lean#L24)处理不同的插值与特化对象。`PairMoment` 的若干同名命中在讨论加权行超额或数论平均。相关范围内未发现这里的全实根范围、自由行特化和高度门槛的组合，也未发现第 7 节的满次数与短关系配合。不能排除其它写法及筛查版本以外的结果。

新增 `SplitSign`、`SplitInterpolation`、`RankTransfer`、`SplitHeight` 四个模块，扫描总误差、在互异根上按需插值、伴随矩阵提取和按列计价。`AuditTransfer` 共 14 条声明，十批累计 54 个模块、403 条声明，全部严格编译、内核重放、按名检查公理与源文件摘要。各子式在实际配对中的提取、实根位置、特化不等式和满次数推论仍有纸面证明。

逐边系数与 70 次独立积和式、180 次整网格差分对照。220 张带符号的参数图共 382 个变号区间，440 次倒数检查。另验二至八行幂次门槛的两侧、重复幂次、探测点与 14 个拒绝输入。开发时倒数对照的预测式曾直接比较绝对值，已修正为同时考虑绝对值及其倒数。一般曲线例的高度上界为 3,408 位，正例用 $2^{4000}$。

完成于 `2026-12-28T11:18:17.5931508Z`。较前一批只有五份新增日志，`slope-transfer-checks` 与单独测试一致。交付包含上述四个 Lean 模块，`tools/rainbow_selection/` 下 `slope_transfer.py`、`check_slope_transfer.py`、`verify.ps1`，以及 [方法总览](../assets/RAINBOW-SELECTION.md)、[代数篇](../assets/RAINBOW-ALGEBRA.md)、特化篇与本记录。

## 从中心系数到两层高阶读数

见[二阶矩与整族证书](../assets/RAINBOW-SECOND-MOMENTS.md)、[四行连续幂的逐步排除](../assets/RAINBOW-POWER-FOUR.md)。延用上一节同一公开版本的插值、矩、配对和结式筛查。`lookup/` 里“组合零点定理、二阶插值、二阶矩阵、系数公式”的返回数依次为 10、0、28、85。旧库的 PairMomentAffine 读取单个中心项，WeightedSelection 利用其它单项式缺某个次数，SplitInterpolation 在不同根上组合多项式。本批补上高两层的精确系数、方差列、平方乘积的一维核检查和自由行商环消元。上述范围内没有查到这组推导。单独用插值、结式、矩阵秩或余子式均是已有方法，不主张整体或部件的全球优先权。

**本地版本与验证。增量严格编译和 `leanchecker` 重放 `CenteredMoments`、`CenteredGrid`、`MomentEquations`、`MomentObstruction`、`MomentDescent`。`AuditMoments` 共 40 项，累计十一批 59 个新模块、443 项声明。逐条核对公理清单与 SHA-256。整个四行消元和实验数值仍由纸面推导与标准库精确计算提供。

小型复算以  运行。结果、独立复算与日志保存在 。

- `check_second_moments` 取种子 664231。逐边乘法和完全图外积对照 160 次，80 张格子直接加权计算 20,760 个点，包含对称的和值节点、独立间距平方与稀疏图。检查了 14 个非法输入、5 份篡改结果与不确定结果。3 至 7 行分裂证书的模数为 11、19、101、499、331。
- `check_moment_quotient` 取种子 584021。在有重复根的分裂式上随机对照 260 个矩阵，190 个满足判据，70 个未通过。再把完整矩阵在 92 个点代回。3 至 7 行的另一套证书用 13、31、37、23、37，均在素域没有根。另验重根、不同因式换主元、亏一核的非零二阶子式、同余改写、缺边和篡改。
- `check_power_four` 取种子 823308。校对 160 个整数卷积、240 个商环乘法、30 个小结果式和 90 次数值 Sylvester 行列式。12 组双变量或边界矩阵与原边乘积对应，105 个主列组的规范化值统一。三行连续曲线用 385 个点，底数负一的边界用 33 个点。负一边界的五个次数为 5、14、24、25、26。
-  完成于 `2026-12-28T12:12:47.9065345Z`，128 份输出全非空、错误流全空，213 项源码摘要相符。与 `transfer` 相比只有新增的三份测试结果和四对示例日志。加入完整行列式独立复核后改用 `20261228-rainbow-direct`，完成于 `2026-12-28T12:22:26.6822586Z`。

### 大整数网格和结式的独立复算

正式网格使用 $y=-89,\dots,-1$。横坐标均为 $-259,\dots,259$。每套 46,191 个点。519 份 `grid/x*.json` 均已复读并验摘要，最后一份为 `x259.json`。恢复后网格外检查通过。`power_exact.json` 与 `determinant.json` 的 36,500 个系数逐项相同，其中 35,843 个非零。正式版 `resultant.json` 的 1,981 项与原型 `power_resultant.json` 第三项完全相同。生成、恢复和证书阶段的日志分别为 `grid-stage`、`grid-resume`、`certificate-stage`，错误流为空，最后一阶段于 `2026-12-28T11:54:14Z` 完成。

| 紧凑 JSON，去末尾换行 | SHA-256 |
| --- | --- |
| 349 项系数表 | `ed62de214ab5a2b78caf38a252f0827cbf0eae91d6f4aac96586a35c6fc14261` |
| 规范化行列式 $\Delta$ | `13665e4d11499c6df4a4b8f18d494ef747273268127e9bf6fd3a93b4cba59148` |
| 本原结式 $R$ | `0bd881b2f2e70dafcc07746d3ade55ad2fa6077ceb49f5ee2d098495a73e76ed` |
| 余下的 1338 次因式 $H$ | `dc371ba5b7414623bfed482a9cb6c3470b8488ea7dac338cede13935bc152051` |

`grid-sources.json` 与 `power-sources.json` 保存使用的源码摘要。`power-result.json` 中模 1009 的 14 处非零检验通过。间距边界取前八行，和值边界的四次方程组取零起 0 至 10、12 至 15 行。完整 75 阶 Sylvester 行列式另由 `power_sylvester.py` 在 -999 到 999 的 1,999 个点直接求值。1,997 个非零点给出的公因数完全相同，为 485 位二进制整数，另两点同时为零。原式总次数上界 1,998，故该核对覆盖整式。精确公因数、源文件哈希与结式哈希均在 `sylvester-result.json`。这一步绕开伪除和打包乘法。

文件除上述五个 Lean 模块及三份测试外，包括 `tools/rainbow_selection/` 中的 `moment_layers.py`、`moment_quotient.py`、`second_moments.py`、`power_polys.py`、`power_quotient.py`、`power_frames.py`、`power_grid.py`、`power_roots.py`、`power_certificate.py`、`power_sylvester.py` 和 `verify.ps1`。文档更新了方法总览、代数篇、特化篇、本记录，新增二阶矩和连续幂两篇。
## 四行、五行的任意混合有序配对

[证明及例子](../assets/RAINBOW-ORDERED-BLOCKS.md) · 逐图清单 · 反读公式 · 独立重放

四人完全图的七起点、五人完全图的九起点现在都允许任意非零实数斜率和任意截距。非完全图按实际邻居数收费。实质结论是 N、P 两类表可安排任意不超过五行的小块，进而沿割点拼接。原连续幂证明保留作代数途径。

### 来源和边界

`read-ord-near.py` 复读 68 份并逐项对照摘要。原文在 `lookup/ord-*.json`。

[研究台的有序匹配](https://github.com/CGandGameEngineLearner/goldbach-proofs/blob/fad407b16b4bf75ab64e305a2370bed8cbe5ed9d/lean/Conjectures/ArxivProblems/OrderedMatching.lean)处理二着色中找同色、不嵌套的匹配，门槛为 $3n-1$。这里每行都有自己的表，须各选一项，类型可混合，给定图决定哪些选择要避开。本地的 `OrderedPacking`、`NestedEnds` 和环转移是本次归约的输入。单位传播本身和图同构约化是已有工具。此范围未找到相同的小块结论，不排除异名、非公开及更新内容。

### 复算入口与实际检查点

沿用文件开头与本地计算指南的环境设置。在项目根执行。 为 ， 为 ，传给命令时用绝对路径。

已有检查点时 `--resume` 重建公式并检查摘要，`--replay` 重新运行独立检查器。`--cases` 接受若干图名，分片时各片名字要互斥。第三行反读所有公式，比较重放记录、文件和程序摘要，另对检查器试了两个有效例及 19 个无效例。最后一行是当时整套回归，另跑应用新编号。

每图目录有 `instance.cnf`、`proof.lrat`、`check.log`、`check.err` 和通过后写入的 `checked.json`。全局 `catalogue.json`、`sources.json`、`audit.json`、`proofs.tsv` 已检查。清单 SHA-256 为 `b3581a5e0eb396472694ca6d6cf558dc5497a46c14dd32c4981cd0e2e5d91700`。检查器二进制 SHA-256 为 `4fb419cf7d41f20766e74fa6b036005d56eedf051c17634877610f11fc0bfb0c`。源码与选项相同也可能产生不同证明，复现依据是对应公式上的实际空行推导。
- 四行七份及五行完全图三份复用了探索阶段的成功证明，全部以正式生成器重建并逐字节比对公式，再用正式检查器重放。原始来源由 `origin.json` 指明。`5n2-all` 来自 ，另加 `--unsat`，单图 1,472,615 次加行，空行编号 2,077,300。未结束的探索和超时不计为证明。
- 其余 88 图以 `--lrat --no-binary --unsat` 跑三片，均完成。按 `catalogue.json` 的零起下标，各片依次为 `7 22 26 13 18 29 12 21 33 49 55 58 65 31 41 44 51 63 36 47 76 79 69 81 84 68 74 87 94 92`、`10 24 27 8 16 19 14 37 53 56 59 34 42 45 61 64 32 40 48 66 77 80 72 82 70 85 90 88`、`15 25 28 11 17 23 9 20 30 38 54 57 60 39 43 50 62 35 46 52 71 78 86 67 75 83 73 93 91 89`。本轮日志 `orders-0.log` 至 `orders-2.log` 与各片逐项一致，末项分别是 `5n4-04`、`5n3-01`、`5n4-01`。所有片的错误流为空。
- `check-catalogue-final.log` 写明 98 份全部核对通过，共 1,695,686 个变量，1,444,248 个辅助门，17,700,204 条子句，318,343 种完整下标组，82,574 个损失阈值，40,746,860 条加行，1,495,474,956 个正提示，LRAT 共 13,374,469,914 字节。程序只信到推出空行的前缀。目录删点后的所有割独立复核。没有把这次计算转写为完整 Lean 定理。
- `lean/OrderEncoding.lean`、`UnitRefutation.lean`、`BlockObstruction.lean`、`WidestPair.lean` 共 21 项声明，严格编译和 `leanchecker -v` 通过，`AuditOrder` 公理仅标准三项范围内。本批形成  的 131 份非空输出、空错误流和 219 份匹配的源码摘要。`nested_sweep.py` 新增卡住时整组求解，`check_ordered_blocks.py` 对 33,792 个实例和 681 行混合图实际选取并复核。第五行有九项的小例，5,625 次完整尝试中恰有 57 种选法。

## 大图分组和共享名额

[最后一组及最优余量](../assets/RAINBOW-TERMINAL.md) · [同步最坏删法及一个名额的精确算法](../assets/RAINBOW-SHARED-CAPACITY.md) · [五百人门槛及全部输入](../assets/RAINBOW-FIVE-HUNDRED.md)

查重在探索目录执行 `cap-scan.py`，本地文本 5,098 份，分共享容量、对数凹性和同类替换三组命中 21、9、0 份。前述同一版公开文本 193,645 份分别命中 5、18、6 份，合计去重 29 份。清单 `local-repeated-cap.json`、`official-repeated-cap.json`。相邻的[逐边最坏删法](https://www.goldbach.tech/?lang=zh&lemma=L-goldbach-hpz66a-expose)和[分块负相关](https://www.goldbach.tech/?lang=zh&lemma=L-goldbach-hpz71m-blocks)均保留原题范围。未见用同一局部菜单的任意多份独立删法求共享名额最小值的上述整套结论。

- `terminal_blocks.py` 实现最佳瓶颈顺序、强连通组枚举、三种外部损失、实际证人和解数下界。`check_terminal_blocks.py` 对照实际下标积、全部小割和全部小组次序。三组小例宽度 1 至 5 的最优余量为 $-1,-1,0,1,2$。100 组时所有 3,100 个候选强连通子集都走到，检查实际证人 500 对且端点互异。
- `shared_capacity.py`、`capacity_lines.py` 求同型最小值及单名额的分段直线。两个同名 `check_` 脚本分别核对 4,982 组直接枚举和 1,431 组小包络族，后者包含 8,774 次查询。500 个异型组每组两条直线的紧例共做 129,741 次合并，最终 501 支。
- `AuditTerminal` 四模块 25 项声明，`AuditRepeated` 七模块 56 项。`lean/CommonWorst.lean` 的 `CommonWorst.worst` 覆盖区间支撑、对数凹、同型可比的非负整数情形，在假设存在合法选择时直接给出最优同型选择。计数表结构带非空支撑，全零表或全零权重在程序中先按平凡情况处理。`lean/CapacityLines.lean` 给出交叉排除和合并长度不等式。以上十一模块全部经严格编译、`leanchecker -v` 和标准公理核查。

### 五人删表的有限枚举

仍用本篇开头的本地目录设置。Windows，g++ 16.2.0。 取 ，、 仍同上。单片没有更细的检查点，缺一片只需重跑对应 `d`。

`manifest.json` 留有编译时的源码与二进制 SHA-256，`profile-0.json` 至 `profile-3.json` 全过。每行删两对、三对分别穷举 40,567,296 和 2,163,589,120 种删法。删三对用逐行最多能杀掉多少方案给出剪枝上界，再独立找齐全部九个下边界点及每个点的实现。最后一行的正式输出 `check_group_profiles.json` 中 `compared_compiled=true`，100 组的全部 101 个容量逐一核对。删四对的手列反例独立重算为 $(0,40)$。

### 本批整套回归

两次独立运行的 `sources.sha256` 逐字节一致，内容摘要 `49a1f31dfa7f7aa0c800f9f42ad58188186200bc1b0bcd9151a845d43285f904`。 的 143 份输出非空，143 份错误流为空。与前一批相同的 131 份结果逐字节相同。 从新目录严格编译，148 份编译日志没有警告，`passed.sha256` 逐条同源且全部重放通过，`Audit.lean` 和 `axioms.log` 顺序逐项吻合。1,407 项声明只涉及 `propext`、`Classical.choice`、`Quot.sound` 的子集。完成时间为 2026-12-28 14:10:28 UTC。此处统计含前期模块，本轮从保序计数到共享名额新增的增量检查是 74 模块、545 项声明。

## 异型菜单、任意容量与临界名额

[切换次序和两方案公式](../assets/RAINBOW-CAPACITY-ORDER.md) · [临界值推导、两端核验及三种尺度](../assets/RAINBOW-CAPACITY-THRESHOLD.md)

- `order-scan.py` 在探索目录复用固定公开归档，按切换与临界、倾斜与局部极限、第一类斯特林数三类检索。`local-ordered-cutoff.json` 是本地 5,125 份中的 32 份命中（含新文件），`official-ordered-cutoff.json` 为 193,645 份中的 49 份命中。最接近的[行列缺口最坏前缀](https://www.goldbach.tech/?lang=zh&lemma=L-goldbach-hpq18s-margin-stair)比较指定行、自由行的总行长与列容量。[第一类斯特林数加权尾部](https://www.goldbach.tech/?lang=zh&lemma=L-goldbach-fixed-even-stirling-weighted-high-order-tail-bound)使用同族计数。这里 $e_s$ 也可记作无符号第一类斯特林数 $c(n+1,n+1-s)$，由两者的乘法递推可见。此次求的是按名额验收时最坏菜单的结构与平台第一次出现的整数位置。
- 在  保存 `check_switches.json`、`check_critical.json`，错误流为空。使用  及 。前者逐份穷举 8,460 例、109,563 个组合，逐子集核对 288 套规则、2,192 个可行子集，另验证 3,000 步完全无关时计数为 $2^{3000}$。两方案公式的充分条件筛出 382 组、3,832 个组合。反例包括两个区间不相交漏掉 34 以及只看对数凹漏掉 40。
- 第二个程序用 42 项精确分数级数及几何余项另做区间，核对 180 个对数、23,092 个前缀和界、5,876 个目标界和 445 个转折区间。五个大例全部在相邻两次比较间取得严格分离，并测试切点被替换后不能验证。$D=126$ 时，组数 500、1,000、百万、十亿、万亿的临界容量依次为 380、675、322,137、215,829,389、163,192,385,121。500 和 1,000 还直接比较了展开系数形成的整数。
- 五个 Lean 文件 `CapacitySwitch`、`PrefixRatios`、`PrefixTotals`、`BinaryPrefix`、`BinaryMinimum` 另行按本篇开头相同增量设置严格编译、内核重放，`AuditSwitch` 中 42 项声明按原次序对照公理，只见标准三项子集。`BinaryMinimum.formula` 对递归计数给出任意组数和容量的精确值及达到它的策略。它们独立于上一节的 148 个模块回归，不计入其中。对数界和渐近式仍为纸面推导。

### 命令行及复算证据

实际输入、输出及三份复核报告都在 ，共同目录设置见开头。运行下列等价命令可重建。`--verify` 对临界点按有理数重新比较，对两个有限算法重新求值并核对整份结果。两份含 501 个值的曲线逐格相同。

## 多档菜单的下界证明和整段容量

[完整推导和证书](../assets/RAINBOW-CAPACITY-CHAINS.md) · [正反两条顺序](../assets/RAINBOW-OPPOSITE-ORDERS.md) · [四条顺序的统一保证](../assets/RAINBOW-FOUR-ORDERS.md)

**从哪里出发。** 接上节的前缀排序。若每个组在别的组都取低档或都取高档时跟着取同一档，上下界都不收缩，新例子甚至保留所有 $2^n$ 个组合。利用之前同型压缩里的二阶子式，推出不同菜单的对数次模性。将它与 [Bach 的有限链排序方法](https://arxiv.org/pdf/1511.00394#page=18)结合，再处理取整、平局、可核验的整数权重和曲线跳段。正反路径中点法还用到 [Marcus 与 Lopes 的对称函数商凹性](https://doi.org/10.4153/CJM-1957-037-9)。经典工具各有来源。此次查的是从这些计数表到完整证书和容量分段的组合。

相近项包括 `L-goldbach-hpk18a-pin-submodular` 的多点预算、`L-goldbach-gh002-all-child-cut-oracle` 的割和换父，以及 `L-bsd-closure-continuous-submodular-minimizer-exists-complete-lattice` 的极小元格。`opposite-lookup.py` 的 17 个词和 `extra-ratios.py` 的其余分页共返回 392 个不同任务，见 `lookup/opposite-*.json`、`lookup/more-Lopes-*.json`。核对了 `L-caccetta-haggkvist-css-order-ten-floor` 的正反序、`L-center-manuscripts-rank-weak-from-connected-circle-harmonic-mean` 的调和平均等。子串匹配还会把 `slopes` 算进 `Lopes`。
- `lattice-scan.py` 扫本地版本 原版本 的 5,139 份和前述固定公开版的 193,645 份，相关材料去重后为 45、102 份。`opposite-scan.py` 扫本地版本 `213005230` 的 5,146 份和同一公开版，去重为 11、32 份。结合已读到的邻近材料，在这个范围内未见同一整套结果。无法排除异名、未公开或更新后的工作。

**数值和反例。`--run-id` 指定新目录，若要复算请换一个未使用的编号。

1. 5,447 个小博弈、5,754 次换基，逐个核对上下界。1,650 个多档实例逐份穷举共 96,043 种安排，分别打开和关闭范围收缩检查结果。620 个小二档例子的 7,628 种目标各试四种方法，30,512 次查询中四种方法分别证出 484、285、561、561 个，与穷举相符。正值区间另验 893 个点、75 次档位变化。两个组的 $6,9,8,6$ 并列例子，直接混合乘法边际没有正整数解，整数化后权重 46 和 49 足够。91 位相邻整数例子确实触发了 302 位重算。
2. 660 条小曲线核对了 6,222 个容量、190,677 种组合和 1,393 段。五人组例子把容量上限扩到万亿时，查询 18 个点后保留 4 份证明。十万组例子只查询 4 个点。最初逐次约分的调和中点测试太慢，旧探测信息保留在 `curve-obsolete.json`，原 `check_curve.json` 未完成不计。确认它是本轮无检查点的旧探测后已结束，换成先试极端条件和分治交叉乘积。最终单独在十万组、容量一、全高目标上强制 `opposite.solve(..., method="midpoint")` 通过，`check_harmonic.txt` 记录约 127.88 秒。
3.  有 16 份 JSON。100 和 160 组原有 $2^{100},2^{160}$ 个组合，预收缩未删除任何组合。整数链分别用 11、13 条顺序，换基 1,161、2,654 次。`raw_chain.py` 独立逐份卷积和 42 项有理级数重算 1,102、2,082 次成本，全部局部差距严格为正。十万组的两条重排顺序也给出严格证明，按分治乘积独立算出的最小数有 1,077,836 位，首 16 位为 `1500343242574042`，十六进制表示摘要为 `d4cc5df56b6d90d1bb8c53713f719532dc931e7814b923364880937b2ed65b0d`。
4. 3 至 159 组的四顺序局部不等式用两种整数算法核对全部 12,717 项。160、十万、百万组三次若只用原始顺序和倒序，分别有 23、14,251、142,512 项不能直接给出严格号，添上半圈平移及其倒序后逐项严格通过。百万组只计算了局部比较。$n\ge160$ 的统一论证见推导，`PriceAverage.wide` 对其中偏差估计到乘积的代数环节给出 Lean 证明。
5. 另起 `20261228-order-recheck` 重跑大型实例，全部 16 份 JSON 与第一次逐字节相同。

十万组完整曲线输入和结果在 ，生成含自检约 16.65 秒，单独重放约 6.91 秒。容量 0、1、2、100,000 的证书分别确定区间 $[0,1]$ 取全高，$[2,100000]$ 取全低。指的是最坏选择，计数本身仍会变化。

### 整合复核

统一入口增加 `-CapacityOrderOnly`。首次整合的 `20261228-rainbow-chain-subset` 在重放示例时漏传 `--all-capacities`，改用 `-ReplayOptions` 同步传入该项和验收核。保留首次失败日志，不计入通过次数。之后运行

- 两次均有 `finished.txt`。全套程序 162 份非空输出、162 份空标准错误。原有 143 份输出与 `20261228-rainbow-capacity` 逐字节一致，新增 19 份与专项运行逐字节一致。全套 `sources.sha256` 的 SHA-256 为 `3efeaa49375b45b2a53feb88ff1d24272436d3a9cfd6db175756800e7232a36d`。
- 用 `20261228-rainbow-kernel` 的 148 个模块和 `20261228-rainbow-chain-kernel` 的 13 个模块合并检查。重合的是 `ProfileMix`、`LoadWeights`。159 份通过内核重放的源码与上面清单一致。1,407 和 102 条公开声明重合 16 条，合计 1,493 条，公理检查只见 `propext`、`Classical.choice`、`Quot.sound` 的子集。两批保留各自的 `passed.sha256`、`Audit.lean` 和 `axioms.log`。本轮新增的 85 个模块另在探索目录分 17 组检查，共 631 条声明。
- 这批新写六个模块，`LoadMinor`、`ChainProof`、`ChainProduct`、`ChainRounding`、`PriceAverage`、`ChainWindow` 共 44 条。正式化范围逐项列在各证明页，有限博弈存在性、对数级数界、算法实现和大样本输出没有合成一条端到端的 Lean 定理。

## 多层限额和整区合并

离线四店演示 · [分层范围的精确判据](../assets/RAINBOW-LAMINAR.md) · [任意区数和各区店数的整数构造](../assets/RAINBOW-DISTRICT-ORDERS.md)

**成果和边界。** 把单层卷积改为每个节点先合并子树，再乘该层的验收权重。两店的有序表沿分支向上传，外部权重从根向下传，在两店第一次汇合处做二阶比较。每个叶可以独立选几档，最高和最低最优方案都保持树的对称性。只写一次相同区块，记录重复数，依然得到原问题的最小值。全市总名额移动时可以跳段，内层名额单独改变不能套用同一方向。若范围交叉，三个店就可使合并对称店的误差超过任意给定倍数。结论针对普遍保证，不判断某份具体交叉输入必定失败。

**同旧资产的关系。** 研究台没有收到新题或新证明。只读查看 `v3 tasks --status all -q 词 --limit 50 --json`。重点核对 `L-goldbach-hpz78v-cut` 的层状割与首坐标去重，`L-log-rank-route-laminar` 的矩形结构，以及 `L-goldbach-gn31-ordered-parallel-tracks`、`L-goldbach-gn46-fixed-contact-quadratic-transport`。首坐标限制本身可能与原集合交叉。[原有的反射表笔记](../assets/TAIL-SIGN-CUTS.md)研究的是各筛限的最少违规端点数。

`nested-scan.py` 对本地 原版本 所在工作区 5,164 份数学文本和上述公开固定版 193,645 份逐项筛查，命中 6、52 份。见 `local-nested-count.json`、`official-nested-count.json`。邻近的 `Hpu18aNestedSign.lean` 涉及层状族上的对合，`Erdos/P1087/Cuts.lean` 和 `Transport.lean` 使用割的层状性，`LogRank/RouteLaminar.lean` 是另一类矩形问题。见 `tracked-tree-formulas.json`、`official-tree-formulas.json`。按命中结果补查 `lookup/tree-extra-hpz78v.json` 和 `lookup/tree-extra-hpu18a.json`。`L-goldbach-hpz78v-threshold` 求使无配对表可行所需的最小统一扩容量，`L-goldbach-hpu18a-nested-sign` 用两套层状族做符号平衡。在这些可查范围内没有看到从逐叶计数表、分层限额到最坏组合压缩和反例分界的同一套推导。关键词和公式都可能漏检，未作全球原创性判断。

**算法和正式复算。`--run-id` 指定新的目录编号。保留已有输出，重做时换新编号。

- 树形程序和合区程序共用已有的整数链、单纯形和双向乘积。将 lattice.py 的求解与复核、curve.py 的分段和端点复核分离出接收计数模型的入口。单层原有命令不变。
- 逐份展开使用种子 861493。1,600 个分层例子的 26,754 种规则组合、612,922 对方案直接核对。1,107 例存在重复，837 例最小值为正。开关收缩各做一次，共返回 1,526 份零值、945 份单点、729 份加权链证书。1,200 条曲线共 1,862 段，逐一核对 10,791 个容量点和 202,251 份组合计数。拒绝 16 个无效输入或篡改报告。四店例子核对 16 个选择。四个位置上排除单点、全体、空集后剩 10 个非平凡集合，全部 1,024 个子族中有 26 个层状族，逐一测试非平凡上限的 42 种搭配，另外 998 个均嵌入 $45,36,36,45$。十万区各有两家相同的店，容量 0、1、2、5 和全放开，对照独立的二项式和。万亿份单点用量重复的例子只核对零值分段，不展开万亿行。
- 区域构造使用种子 980037。140 组小例直接展开 6,932 种规则，2,988 次查询中 413 次证出最优，其中 341 次严格，另拒绝 6 份错误输入或报告。对 $3\le n<160$ 的 12,717 个位置，再按统一的 $T-1/32$ 逐一检查两个独立的外部价格算法与四条顺序的乘积。前一批的有限检查用的是另一门槛，没有直接挪用。
-  的 `stores-*.json`、`proof-*.json`、`check-*.json` 保留 3、20、160、十万区输入和证据。前两项另有 `general-*.json`。十万区共有五十万家店，只有原始顺序和倒序时 9,433 处未通过，增加半圈后全部严格通过。显式最小值有 6,406,888 位，开头是 `3744364241455778`，共 21,283,220 个二进制位。`minimum` 字段十六进制字符串的 SHA-256 为 `443baff99e9edaa5ca003592a7bdb814f71ec639f3defd287225d8e82bda8121`。从区号独立求两阶矩并分治相乘，完整整数相等。`20261228-order-tree-recheck` 重跑的 15 份 JSON 与原结果逐字节相同，`finished.json` 的 SHA-256 为 `dc33af08d178ede4d7fbfefcf4f7e05fb665147cd55bd2050030ad5296db265c`。单独命令行复核通过，见 `tree-huge-cli.json`、`tree-split-cli.json`。20 区折平后的 `tree-lattice20.json` 与树算法选择、最小值、证书一致。
- 统一入口两次均写出 `finished.txt`。新增 10 项程序检查。`20261228-rainbow-tree-regression` 全部 172 份输出非空、对应标准错误均空。上轮的 162 份逐字节一致，专项的 29 份输出也与完整运行一致。
- `20261228-rainbow-tree-kernel` 的 20 份模块、173 条声明与先前 `20261228-rainbow-kernel` 的 148 份模块、1,407 条声明合并，扣除重合的 `ProfileMix`、`LoadWeights` 和 16 条声明，内核重放覆盖 166 份现有源码，公理检查覆盖 1,564 条声明。各程序、源码、重放清单和 `Audit.lean` 的声明名逐一对齐。公理只用标准三者的子集。本轮新增的 92 份 Lean 在探索目录有 19 组独立核对记录，共 702 条声明。
- 新增 `TreeLoads`、`TreePaths`、`SymmetricMinimum`、`QuotaCrossing`、`DistrictPowers`、`TreeTests`、`TreeExtremes` 七个模块，共 71 条声明。核对了卷积和验收、任意层路径传递、对称最优点、交叉反例及无界倍数、幂次上下界、局部条件的必要性、最小值三点不等式。一般树到路径的归约、支撑左右端、区域参数化及其有限边界检查仍使用文中证明和程序。没有把整个树形输入解析、证明搜索或大整数实算形式化。
- 演示在隔离的本地 Chrome 无头实例中加载。用测试副本将具体用车情况全部枚举，对照页面计算。核对 48 个规则与容量组合、192 次门店切换、29 个交叉参数值及两种模式。页面宽度 320、380、412、532、775、776、860、1,082、1,182 像素，另检查横向溢出。演示为一个静态文件，不使用外部资源。
