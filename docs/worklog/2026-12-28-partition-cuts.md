# 2026 年 12 月 28 日　跨列选择、单调区分规则和多重集合染色

整理　**Le Cao**　·　[首页](../../README.md) · [总索引](../README.md) · [推导、计算与复核记录](README.md)

*阶段记录。结论以当时的输入、参数和核验范围为限。*

[按题型找结果和算例](../assets/PARTITION-CUT-GUIDE.md) · [观察规则和多重集合染色的进展](#观察规则和多重集合染色的进展)

[文件清单](2026-12-28-partition-cut-files.md) · [非平凡匹配及最新验证范围](#非平凡匹配的交替层及数值判据) · [各阶数的删点界](../assets/PARTITION-CUT-FULL-LAYERS.md)

**后续结果。** 直接查阅[允许缺行的恢复](../assets/PARTITION-CUT-NEAR-BLOCK.md)、[核与像](../assets/PARTITION-CUT-ANNIHILATOR.md)、[多行外幂非平凡极值](../assets/PARTITION-CUT-EXTERIOR-MATCHING.md)、[多重并集与压缩稳定性](../assets/PARTITION-CUT-UNION-STABILITY.md)、[同时转移多个子空间族](../assets/PARTITION-CUT-EXTERIOR.md)、[删少数点后控制随机差集](../assets/PARTITION-CUT-SPREAD.md)及[净覆盖与负担分配的主项](../assets/PARTITION-CUT-CHORE-PANEL.md)。下文按先后记录推导和检验，较早的 $927\cdot 2^d$ 仍是有效上界。

## 跨列净收益

若每个供应者单独用自己的包都能做到「并集点数减包数至少 $d$」，那么供应者数超过 $927\cdot2^d$ 时，可以每人至多出一包，仍达到同样的目标。**允许每个供应者的包彼此重叠，允许不同供应者拥有完全不同的点集。** 这给出了一个可脱离特定分配题使用的组合定理。[证明的五个步骤](../assets/PARTITION-CUT-UNIFORM.md)对应 Lean 入口 `rainbow_gain`。

一个应用是单调负担分配。对 $n$ 人、$n+d$ 项任务，每人的价值是任务集合的任意非增实值函数。若 $n\ge928\cdot2^d$，存在一份分配，同时保证每个人得到自己分成 $n$ 份时所能保证的最差份价值。个人的分割方案无需一致。这个取值回答了 [Feige 附录 B 问题 24](https://arxiv.org/pdf/2610.06125)和 [AFTD OP-4567](https://rainwangphy.github.io/aftd-platform/problems/#OP-4567)所问的一致常数存在性。见 `uniform_mms`。本机按 [AFTD 的定义](https://rainwangphy.github.io/aftd-platform/d/mms_exists_monotone_chores/)重写了分配函数、个人基准和量词，没有使用该平台的导入环境或提交渠道。

有三种可分别复用的操作。

1. 先找出哪些包拥有足够多的替代者。只要求替代者保住当前得分所需的点。把其余包留到最后，可减少每个局部障碍需要控制的空间。
2. 把暂时不能替换的两包分到两边，其他包任意选边。用两边的费用各自分档。两列若出现同一标记，两种相反拼法的得分之和有保证，至少一种达标。因此无解时只需对标记计数。按块数不同、支撑不同的列共同计数，避免按列长再损失随 $d$ 增大的因子。
3. 把其余点留空处理，给不同图样按同一顺序删项。还可把大量接近最优的图样投到一个共同坐标集，在奇点上给每张图样单独计费。不同支撑间的冲突能转化成未占用点的数量。这里已经不需要有供应者或分配问题。

## 适用范围和证明强度

| 想控制的量 | 结果与入口 | 核查程度 |
|---|---|---|
| 覆盖净收益，单位费用 | [任意菜单与负担分配](../assets/PARTITION-CUT-UNIFORM.md)，$927$ 和 $928$ | 两个结论均有完整本地 Lean 证明 |
| 想减小列数门槛 | [覆盖的精细估计](../assets/RAINBOW-COVER-GAIN.md)，所有 $d\ge1$ 用 $16\cdot2^d$ 即可。$d\ge960$ 的改进见[边界估计](../assets/PARTITION-CUT-BOUNDARY.md) | 纸面证明，部分 Lean 引理，有限段另作精确整数复算 |
| 分别报价或按线性秩计分 | [变价与子空间](../assets/PARTITION-CUT-PRICES.md)，每列有一份净收益至少 $d$、相对单位费用共多付至多 $s$ 的方案。令 $D=d+s$，超过 $1478\cdot2^D$ 列即可保证净收益至少 $d$、总价至多 $D+\lfloor D/12\rfloor$ | 纸面证明。集合版附求解器。四阶拟阵反例说明任意秩函数并不适用 |
| 所取的块必须两两不交，或所取子空间构成直和 | [一次保留单点与切分计数](../assets/PARTITION-CUTS.md)，每列 $k$ 块，维数总和至多 $k+d$。最大无解列数不超过 $\max\{k-1,2^d+O(\rho^d)\}$，某个绝对常数 $\rho<2$ | 集合的切分、约简有 Lean 引理。直和、外代数计数及完整渐近推导在笔记中 |
| 至少命中两个目标的覆盖数组 | [同一证明的第 6 节](../assets/PARTITION-CUTS.md)，所有 $2\le k\le N$ 同时有 $\sigma_k(N,k;k-2)=k+5$ 当 $11\le N\le15$，$=k+6$ 当 $16\le N\le35$ | 纸面约简与四次有限极值搜索。给出见证和两种搜索的记录 |
| 允许不同删项与纠错半径的部分图样 | [删项、容量与接近等号的约束](../assets/PARTITION-CUT-STABILITY.md)，共同排序使冲突损失按两侧删项数的最大值计算 | 容量不等式有完整 Lean 证明，后续共同支撑上的块结构和方差是纸面推导 |
| 近乎填满时的结构和双重覆盖成本 | [支撑稳定性及奇点投影](../assets/PARTITION-CUT-BOUNDARY.md)，$1-\max p_S\le44\sqrt z(1-\sum p_S)$。$\sqrt z$ 量级最优。令 $M=2^k$，$k\ge32$，$1\le j\le k-4$，从每点参与 $k+1$ 次中至少省 $j$ 次的准确条件是 $M-n\ge1+jk-j(j+1)/2$ | 纸面推导，边界分摊与投影直接枚举核对。覆盖图个数不限 |

以上每种计数的目标都要单独核对。不交选择与净收益目标可在同一个输入上给出相反答案。[实例](../assets/RAINBOW-COVER-GAIN.md)给出了两个方向的反例。还没有得到对所有 $d$ 的最大无解列数精确值，也没有解决 [AFTD OP-4568](https://rainwangphy.github.io/aftd-platform/problems/#OP-4568) 所问全部参数。

### 本地与研究台

同时有其他工作，计数包含扫描时已有的未跟踪数学文本，不对应一个静止的 Git 树。原有的[抗删选择](../assets/RAINBOW-RESERVES.md)、[资源菜单](../assets/RAINBOW-MENUS.md)、[私有点](../assets/PRIVATE-POINTS.md)、[平均值逼紧](../assets/TIGHT-AVERAGES.md)和[数字混合](../assets/DIGITAL-MIXED.md)提供了可比较的输入条件。本轮比较的是从每列自己的达标解到跨列解的列数界，以及两处冲突下的可变支撑图样。[二分图状态检验](../assets/BIPARTITE-STATE-CUTS.md)中用到的是二分图点覆盖，和用多个二部图覆盖完全图的边有不同的目标。
- 读过[研究台中文说明](https://www.goldbach.tech/join-zh.txt)。另读 `v3 desk list --json` 的 56 个研究台和 [公开验证导入清单](https://www.goldbach.tech/verified-imports.json)。读取了哥德巴赫、零错误码、样本压缩、人工智能基础、Turán 超图、Steiner 系统及完美因子题库目录，目录修订号 原版本。本次是跨题工具研究，未选取单一冻结任务，未报备、发题或外部提交。
- 用比对脚本扫描已有的[官方源码快照](https://github.com/CGandGameEngineLearner/goldbach-proofs/tree/424f405a821aeaa6ee7f1965aa65be64baa36949)，按模块名和原始文件 SHA256 对比。首轮扩充词表扫描 `survey-expanded` 含本地 4909 个文本、2880 个 Lean 文件，官方 191437 个文本、190559 个 Lean 文件。161732 个验证清单条目中 154325 个字节一致，720 个同名不同散列，6687 个不在该版本。命中的 50 个本地和 1801 个官方文件是筛出的候选。搜索策略属于词表加重点复读，有些同义命题可能不含任何检索词。
- [研究台加权集合对不等式](https://github.com/CGandGameEngineLearner/goldbach-proofs/blob/424f405a821aeaa6ee7f1965aa65be64baa36949/lean/Conjectures/Goldbach/Bollobas1965TwoFamiliesInequality.lean)与清单字节一致。通过 `VerifiedPairs.lean` 实际导入并证明 `weighted_cuts`，把切分碰撞排除转成允许不同支撑大小的加权和。另比较了 [MolsTen 中的单向集合对](https://github.com/CGandGameEngineLearner/goldbach-proofs/blob/424f405a821aeaa6ee7f1965aa65be64baa36949/lean/Conjectures/MolsTen/BollobasSkewSetPairsBound.lean)和 [ZeroErrorCodes 的球覆盖](https://github.com/CGandGameEngineLearner/goldbach-proofs/blob/424f405a821aeaa6ee7f1965aa65be64baa36949/lean/Conjectures/ZeroErrorCodes/SphereCovering.lean)。加权和是一个独立分支。跨列净收益的完整证明只需 Mathlib。

### 公开文献

- [Feige 的引理 8、10、12、13 及附录 B](https://arxiv.org/pdf/2610.06125)已有单点回填、按供应者数分类和反链估计。[AFTD OP-87](https://rainwangphy.github.io/aftd-platform/blog/2026-12-27-op-87/)已有固定底集物品分配的双色切分与碰撞。本轮把替换所需的覆盖收益和能承担的费用分别保存，双向拼接的总收益够用即可。由此能统一列长不同、允许交叠且事先没有共同底集大小限制的输入。
- [Rado 型缺额公式](https://opus.bibliothek.uni-augsburg.de/opus4/frontdoor/deliver/index/docId/37842/file/Jungnickel_Transversaltheorie.pdf#page=30)、[外代数上的影](https://arxiv.org/abs/1907.06019)、[代表族](https://arxiv.org/abs/1304.4626)和[图的彩虹匹配](https://web.math.princeton.edu/~mchudnov/rainbowmatchings.pdf)各有独立先例。本次使用了可同时承受删列的公共空间、依块数而变的混合拼接以及两个方向的影估计。
- [Haas、Schlage-Puchta 和 Quistorff](https://www.mathematik.uni-rostock.de/storages/uni-rostock/Alle_MNF/Mathematik/Struktur/Lehrstuehle/Algebra/papers/Codes_via_Partitions.pdf)已经给出了覆盖数组等价、二分构造及截至 10 的一批精确值。这里的新计算把较大问题约简到 7、8、9 个点上的小问题，包含列数和字母数不相等的矩形情形。
- [AFTD 的部分二元词体积界](https://rainwangphy.github.io/aftd-platform/d/binary_partial_word_cube_volume_bound/)与[最小出现次数](https://rainwangphy.github.io/aftd-platform/d/binary_partial_word_cube_minimum_incidence/)已处理一次冲突。[Alon](https://www.cs.tau.ac.il/~nogaa/PDFS/bipcov.pdf)与 [Kim、Lee](https://arxiv.org/abs/2304.11691)已有多重二部图覆盖和容量估计。本轮双重覆盖使用了支撑变化造成的缺口、向奇偶两类投影的计费以及 [Harper 等周定理](https://arxiv.org/abs/1808.02572)的初始层。任意端点记边的不等式可对照[稳健型 Talagrand 不等式](https://arxiv.org/abs/2204.06686)。

- [AFTD OP-4569](https://rainwangphy.github.io/aftd-platform/blog/2026-12-28-op-4569/)当天公布了精确分割全集的门槛，使用按大小扫描并保留带列号的代表。它允许不用一些列，所有选中的包必须不交且并集是全集。净覆盖允许交叠，按并集减去包数计分。不交选择要求选满指定块数，可以留下未覆盖点。三个条件不能直接交换。

截至核对时，所查材料中未见上述完整组合定理和精确阶梯的同式先例。这个结论只限已查范围。公开问题页面的标记、本地内核通过、文献优先权和外部裁决分别需要不同证据。没有将检索空白计为已获首解。

### 后续的图乘积与单调规则

- 增补同义词后，`survey-multicover` 扫描本地 4966 个文本（2906 个 Lean 文件）和同一批官方文本，命中候选各为 90、1929 个，包含已加到两个索引的本轮内容。官方侧新增几何候选 8 个、删位等词候选 122 个，类别有重叠。同名不同散列或快照缺失的条目中没有仅按名称能匹配本轮词表的模块。仍不能因此排除其他写法。
- 本地 `Pf06Krawtchouk.lean`已有二值符号表按阶求和的递推。[研究台的单次正交证书](https://github.com/CGandGameEngineLearner/goldbach-proofs/blob/424f405a821aeaa6ee7f1965aa65be64baa36949/lean/Conjectures/MolsTen/LovaszThetaCertificateBound.lean)和[奇圈乘积](https://github.com/CGandGameEngineLearner/goldbach-proofs/blob/424f405a821aeaa6ee7f1965aa65be64baa36949/lean/Conjectures/ZeroErrorCodes/LovaszOddCycles.lean)提供参考，后者 SHA256 为 `75c42f500869960cc060796d8a938b55e8daf0cc223844d5198b89373408311c`，与验证导入清单一致。新证明直接使用 Mathlib，未依赖上游模块的私有定义。
- [单调区分规则](../assets/PARTITION-CUT-RULES.md)给出两个方向保值的转换，允许图不相同、门槛随组变化。[逐图样的正交分解](../assets/PARTITION-CUT-ORTHOGONAL.md)适合各自有支撑、半径、删项和允许错误集合的输入。[无三角形的递推](../assets/PARTITION-CUT-TRIANGLE.md)先按一轮中的邻点缩小对象集，再利用出现次数的奇偶性。

## 本地复现

所有日志在  下，所有构建文件在项目  下。调查目录用 `20261228-universal-methods`。依赖位于 ，解析时使用  中的版本。

### 直接运行

以下命令中 `-FetchSource` 仅下载用于比对的两个公开证明，核对散列后在本机编译。本机已有这两个文件时省略此选项即可。

复核脚本允许 `-MathlibLake` 指向实际依赖路径。`-LocalOnly` 略去外部模块及其接口，`-SkipLean` 只运行搜索和程序，`-SkipSearch` 只做 Lean 核验。`-Bundle` 另生成只导入 `Mathlib.Tactic` 的独立证明 `CombinedChores.lean`、`CombinedRules.lean`、`CombinedRamsey.lean`、`CombinedTables.lean` 和 `CombinedStar.lean`，可离开项目编译。`-RepeatWithoutSymmetry` 会重新执行一遍关闭第二列对称性约简的完整搜索。

### 源码和结果如何对应

| 位置 | 用途 |
|---|---|
| 切分、删点、保留单点 | 无解时混合两列的交叉限制、切分容量、次模不等式和单点回填 |
| 净收益、部分图样 | 冲突损失、半容量、不同删项与半径 |
| 备用供应、小包计数、普通列 | 替换、稀少供应的计数、双色切分的两个价格档及 `uniform_gain` |
| 重叠菜单、单调负担 | 缩包与还原、实际分配、个人最大最小份额 |
| 阈值、固定首列的分割搜索、程序核对 | 覆盖数组数值、剩余小问题、独立算术和小例穷举 |
| 不交求解器、代表族、净覆盖、变价 | 按输入选用单点回填、代表族压缩、精确找解，返回原列和包的标识。给出分配时需要输入已有的个人分割 |
| 二部图覆盖、分摊与构造检查 | 整数上下界、精确区间、具体逐轮部号、无图数限制的极小例核对 |

### 检查点与可重算范围

已有源码包  的大小为 1355500455 字节，SHA256 为 `b499851d90846657f4dccc18041a3c2587e43fce49eb0fabf76396e41ea3aae6`。实际导入的集合对源码为 `e191c5c8b3cd2945bb9b6e099ef8bcbddfbca542a57263fd7fb76574f960f07a`。缺少整包时可只查本地文本，或用 `-FetchSource` 只取实际导入的两个文件。
- 调查用的可复算参数如下。将 `survey-recheck` 换成未使用的目录名即可另存一份。

- `20261228-partition-audit03` 已完成早期版本的两种搜索及内核重放。`20261228-partition-audit04` 使用 `-SkipSearch -Bundle`，已通过 71 项公理检查，主要覆盖负担分配的完整证明。新的 `PartitionCutTrim` 把列内不交条件去掉。
- `20261228-partition-audit05` 使用 。其中 `small.jsonl` 和 `small-ns.jsonl` 各含四个极值、逐层节点数及下界见证。`check.json` 为程序核对结果。各证明的日志后缀分别是 `.compile.log`、`.replay.log`。`passed.sha256` 只记录内核重放成功且核对前后字节不变的模块。各小搜索可以从首列重算，未把中间节点数当作穷尽证明。

| 点数和首列大小 | 候选列数 | 第二列代表数 | 节点数 | 去掉第二列对称性后的节点数 | 两次最大无解列数 |
|---|---:|---:|---:|---:|---:|
| 7，2、2、3 | 105 | 9 | 1731 | 4476 | 6 |
| 8，2、2、4 | 490 | 20 | 306798 | 1158835 | 12 |
| 8，2、3、3 | 490 | 21 | 848312 | 3222607 | 14 |
| 9，2、2、2、3 | 1260 | 21 | 7760510 | 63340771 | 9 |

第五次核查已完成。十个本地模块、合并证明、研究台加权集合对原模块及其本地接口均通过 `leanchecker`。`#print axioms` 涵盖 77 个声明，均只使用 `propext`、`Classical.choice`、`Quot.sound` 的子集。合并证明 `CombinedChores.lean` 为 65392 字节，SHA256 为 `ad4f993817351439c836d6e84e6b0dca9344b094c5b8cc84140ed176597e9da7`。

### 有限核对的含义

- 比对了 152419 个小分割实例。另在其中 131944 个实例上复查负担判据，两种判据产生 2565 次不同结论。2500 个混合输入共判定 5000 次。单点供应枚举 72826 个菜单、316090 次删列。代表族检查 105 组，逐一核对 25749 个延拓，剔除 5638 个候选。还跑了 $k=1024,d=12$ 的正例和反例。
- 净收益检查了 4000 个输入。变价对照 7500 个跨列选择、6294 个单列问题和 20 个下界族。强制触发消元的例子删去 101 个候选后仍保留见证。关于系数 16 的最差比值为 $2111439611/2^{27}$。严格改进的整数比较覆盖 $960\le d<2304$，最多接近上限的一项为 $d=960$。其余无限段使用证明中的几何估计。
- 删项计数直接核对 3078 个允许区域、51010 对可分离区域，其中 9476 对会被两侧删项数相加的条件漏掉。在四维以内有 3432 个满足双重冲突且非空的图样族，等号 52 个。
- 稳定性和投影检查合计 3599 族，含上面全部 3432 族。核查方向优先级 54108 次、单坐标投影 14711 次、支撑前缀 12155 次、边界分摊 56242 次、奇偶投影 103248 次、逐图样收费 341099 次。无图数限制的直接递推给出 $n=2,3,4,5$ 时最小费用为 $4,9,12,19$，状态数为 3、12、172、8797。
- 直接构造核对二元的 682640 对顶点、多元的 1649040 对顶点，另用枚举复算 2047 个闭邻域。精确阶梯在 $32\le k\le128$ 上检查 14647 个区间端点参数。大实例按公式判定，无需生成所有顶点。

数值核对能发现实现错误，不能替代其余无限参数的证明。本文没有提出待发布的新猜想，讨论的公开问题均在原文中注明。

## 观察规则和多重集合染色的进展

[按题型选工具](../assets/PARTITION-CUT-GUIDE.md)列出三类工作。这里专门记录后两类的范围和来源。

| 使用的输入 | 可以得到什么 | 证明状态 |
|---|---|---|
| 每个位置有自己的混淆图，任何向上封闭的成功规则 | [按位置集合做规划](../assets/PARTITION-CUT-RULES.md)。满足倒数和条件时，[最贵失败集](../assets/PARTITION-CUT-SINGLETON.md)直接给普通 Lovász 数的闭式 | 向量与小表的双向转换、权重构造、满足相应证书条件时的闭式均在 Lean 中。非负版本的额外前提见原文 |
| 每个位置至多有两个相互能区分的对象 | [逐组三点取整](../assets/PARTITION-CUT-TRIANGLE.md)。$d=3,5,7,9$ 时 $R(3;2d,d)=9,13,17,21$，所有奇数 $d\ge9$ 有 $R\le2\lfloor6d/5\rfloor+1$ | 包括实际集合染色的上下界均已在 Lean 中证明。五边形六次观察至少成功三次的实际最大值为 8 |
| $k$ 点全体边的公共颜色数 | [固定区间证明](../assets/PARTITION-CUT-CRITICAL.md)给出临界上界、一般下界和只给极限比值时的两个不同阶。[允许部数增长](../assets/PARTITION-CUT-MOMENTS.md)给局部误差和显式算法。[一个点周围的秩](../assets/PARTITION-CUT-STAR.md)给统一上界 $r+O_k(r-s)$，适用 $s/r\ge(k-2)/(k-1)$ 且 $t-1\le r\Phi(s/r)$ | 一般估计为纸面证明，最后两篇用到 [Reiher 定理](https://annals.math.princeton.edu/2016/184-3/p01)。编辑与秩、三角形的初等缺色判别、各临界折点的三角形上界有单独 Lean 证明 |
| 三角形、两相邻部数均为素数幂 | [二元三元的偏移表](../assets/PARTITION-CUT-SHIFTS.md)和[异域补偿](../assets/PARTITION-CUT-ADJACENT.md)。固定在开段内的闭子区间，$D=\max(0,r\Phi(s/r)-t+1)$。下界为 $\Omega(\min\{r/(\log r)^2,r/(D+1)\})$ | 有限域计数、指数矩、带保留表的合并、各组的补偿不等式已在 Lean 中。整数余数分配、渐近估计和具体扩域的实现分别看纸面推导和小例复算 |

### 二次查重与引文

- 再扩充词表，`survey-rules` 覆盖本地 4994 个文本（2916 个 Lean 文件），本地和官方各有 169、2135 个候选。最后一轮 `survey-critical` 覆盖本地 5024 个文本（2925 个 Lean 文件）及官方 191437 个文本（190559 个 Lean 文件）。候选 176、2280 个。与验证清单的 154325、720、6687 三种关系未变。各批次数量不能相加。排除了本轮文件前缀，两个既有索引中已写入本轮的摘要，按自身命中处理。
- 查重的 `critical-inspect.py` 另将 `rounds`、`critical`、`columns` 三组的词形和文件散列写入 `survey-critical/*-matched.jsonl`。官方三组分别命中 10、35、128 个文件。`setcoloring` 含 `coset_coloring` 等片段，`quadraticshift` 的 26 个命中多属多项式平移和指数和。重点区分了 [Erdős 1017 的多部图模型](https://github.com/CGandGameEngineLearner/goldbach-proofs/blob/424f405a821aeaa6ee7f1965aa65be64baa36949/lean/Conjectures/Erdos/P1017/Part047.lean)和 [MolsTen 的差矩阵与正交阵列](https://github.com/CGandGameEngineLearner/goldbach-proofs/blob/424f405a821aeaa6ee7f1965aa65be64baa36949/lean/Conjectures/MolsTen/DifferenceMatrixOrthogonalArray.lean)。本地[校准](../assets/BOUNDED-CALIBRATION.md)和正交阵列投影的接口使用同类基础工具。以上均未查到把多色临界约束同时压到二点、三点后在单顶点处取秩的相同推导。
- 对 [Goodman](https://github.com/CGandGameEngineLearner/goldbach-proofs/blob/424f405a821aeaa6ee7f1965aa65be64baa36949/lean/Conjectures/TuranHypergraphs/GoodmanMonochromaticTriangles.lean)、单次 Lovász 证书、五边形、奇圈分别核对散列，记录为 `cross-verify-shas.log`。Goodman 文件 SHA256 为 `63dda7ebf72d81059b13a6eb8907043a01c6cc3bbc3fb0e3d359b08f2a12dc01`。通过本地接口实际导入，证明按颜色合计的三角形预算。与加权集合对一样，独立证明不需要从它导入私有定理。
- 参照 [Conlon、Fox、Pham、Zhao 的公开稿第 3 页](https://www.its.caltech.edu/~dconlon/set-colorings2.pdf#page=3)和 [arXiv 第二版](https://arxiv.org/pdf/2305.14132v2#page=3)。本轮的奇数结论与定理 1.4 的上界及偶数取等例相容。定理之后关于全部整数的渐近表述若按逐项成立理解，会受奇数子列限制。查读相关引文见[三角形笔记](../assets/PARTITION-CUT-TRIANGLE.md)，OpenAlex 引用清单留在 `ram-ref*.json`。临界问题取自 [Chen 等第 7 节](https://arxiv.org/pdf/2611.15376#page=21)。按组合规则、混合字母表和等号条件检索的先例见[单调规则](../assets/PARTITION-CUT-RULES.md)与[闭式](../assets/PARTITION-CUT-SINGLETON.md)。
- 已区分本地无同式、官方快照无同式、检索范围内未见同式、全球首创四件事。没有办法从本次词表、若干公开文献和引用清单断定从未有人提出。也未向任何平台提交或公开结果。

### 后续源码对应

| 位置 | 职责 |
|---|---|
| 正交分解、半径、五边形、Gram | 直接按允许错误集合计量，处理各类别的内积数据 |
| 规则、还原、类别、五边形证书、反演、闭式 | 在小表与组合图证书之间转换，按最贵失败集截断 |
| 三角形、逐轮、半数门槛、实际八行、奇数、稠密情形、精确值 | 轮数缩减、取整、临界端点排除与构造 |
| 迹与秩、缺色集合 | 两种不同的低秩矩阵及有限不等式 |
| 有限平均、控制方向、二次式、合表、补偿 | 两点、三点、保留指定列的可选偏移表以及异域补偿 |
| 规划、闭式、对照 | 生成与检查小表，测试通过、失败及另外可取等的输入 |
| 折线、批次、对照、分组、对照、交集、对照 | 折线、实际见证、恢复分组、显式上界、三元计数与多点延拓的独立检查 |
| 二元三元表、对照、相邻域、对照 | 精确整数计划、方向证书、边颜色与每组三点的实际计数 |

### 后续复核命令和已核查的检查点

每次运行在  和  下使用不同的编号。复跑前换新编号以保留前一份记录。全套运行在后台耗时较长，单份证明可选下列四个开关之一。

- `20261228-partition-audit06` 使用 `-Bundle -RepeatWithoutSymmetry`，26 个当时的本地模块、三个合并文件、两份官方源码和两份接口，重放 33 份文件，检查 245 条声明。`20261228-odd-ramsey02` 使用 `-RamseyOnly`，重放含四个精确值的六模块合并稿并检查 67 条声明。`20261228-offset-tables01` 使用 `-TablesOnly`，五个模块合并重放，检查 26 条声明。`20261228-star02` 使用 `-StarOnly`，两个模块合并重放，检查 31 条声明。不同批次含重叠引理。当前 `-StarOnly` 还含四点内积引理。
- `20261228-partition-tests07` 用 `-SkipLean -RepeatWithoutSymmetry`，覆盖相邻域之前和相邻域本身的程序。`20261228-partition-audit08/check.json` 增加分组恢复。调查目录中的 `star-01.json` 由  生成。所有计算均在本机进行。
- 规划对照共 1552 组小参数，包含各维至 4 个位置的非空单调规则，其中 884 组符合倒数和条件，总计 1546 组取到所比较的界。构造法能覆盖其余输入中的 398 组。等参数检查 1620 组，混合门槛检查 5138 组，两次成功的附加检验 791 组。五边形实例核查 8 行的 28 个点对。
- 折线的 2529 组斜率、33866 张标号图（含 6227 张无三角形图）、406392 组图与参数、600 组总编辑误差核对均通过。两种有限域合并另复算 49653 个域恒等式、2143 组禁值数、13044 个方向、384 组计划的 5051 步。实际六份表逐边检查，$r$ 最大为 128011。有向量方向数量和批次计划的样本没有默认展开整张表。
- 团密度与恢复分组另枚举 1099 张至多五个点的简单图、5495 次分组、7945 个小顺序、13188 次局部不等式、42894 份满足输入条件的小着色。交集法另枚举 123299 份小着色，72738 份的最大共色数小于每边颜色数，3444 份恰为中心参数。460 组参数共检查 640 份有限证书，其中 451 组的判别比第 5 节的分组上界更小。延拓公式另核对 8190 个互异前缀、95508 步有色延拓、270 张以一个点为中心的矩阵。

### 四点加强与点对图

- `20261228-partition-audit08` 用 `-Bundle -RepeatWithoutSymmetry`。33 个本地模块、四个合并文件、两个官方模块及其两个接口共 41 份，全部通过内核重放及 290 个声明的公理检查。此批还没有包含单独的 `PartitionCutStar` 和 `PartitionCutCross`。合并的奇数定理与偏移表分别为 `f069fbd63cb1faf66ee72fc70309a1ba31d7d93b7cc714260e6cfe38a4ca6ba3` 和 `7419ab648706a059b07eb816fcd86a690c83559fa196439c144c960da5da9ea7`。
- [不相邻边的计数](../assets/PARTITION-CUT-FOUR.md)对 $k\ge4$ 的高密度临界段进一步给出 $o(r)$。由配对平方和引理约束三种配对的负相关。四点核对枚举全部 64 种单色缺边图，其中恰有 15 种闭合。检查全部 4096 对四点图的归一化交叉下界，其中 443 对取等。另在 16 份小着色上核查 18312 个有放回四元组、5376 个互异四元组，12 份出现负协方差。记录为调查目录中的 `four-01.json`。
- [可补回点对的计数](../assets/PARTITION-CUT-PAIRS.md)用[匹配矩阵的秩](https://www.or.uni-bonn.de/~held/combo/1415/lecturenotes/CombOpt.pdf#page=10)和[两族的外代数影](https://people.maths.ox.ac.uk/scott/Papers/twofamilies.pdf)消去所有可补回的二元位置。将少一个匹配的情形压成一个系数向量，可让 $k$ 随 $d$ 改变而保留精确界。取消供应次数且允许至多两块大于二元时，给出了 $d\ge14$ 的 [OP-4568](https://rainwangphy.github.io/aftd-platform/problems/#OP-4568) 子类。一般定理为纸面证明。
- 构造与界和独立程序按  运行。首次较大图的搜索缓存过大，结束了本轮自己的测试，保留 `pairs-01-resource.log`。随后把缓存限制到每图 65536 项，六点图全枚举，七到九点图抽样。候选超过 33 的 66 个大实例只检验固定种子的 33 个候选，未作为全称证明。`pairs-02.json` 核查 44551 组整数参数、49 份构造、3126 列和 1607223 对跨列选择，23 份直接枚举全部可达并集，22 份符合供应条件的实例加一列后都有解。1298 张图逐项比较 35343 个外积单项式和 81864 种删点的最大匹配。另对有候选的 5726 组图与参数核对带权两族不等式，最大缓存仅 2538 项。

- `20261228-partition-audit09` 用 `-Bundle -RepeatWithoutSymmetry`。35 个本地模块、五个合并稿、两份官方源码与两份接口，共 44 份通过内核重放。`axioms.log` 检查 326 个声明，未引入标准三项以外的公理。`CombinedStar.lean` 这次包含四点的配对平方和，其 SHA256 为 `a27d3696e0e29c8cb4a6ad595ebc9af9bf4cd0633635d1a42315cf987207f7cc`。本轮的 `check.json` 包含四点计数，点对构造的程序是在该批启动后接入，单独的结果见上条。

### 任意大小的自由块和一部分点对

- [特征二的消元与混合块计数](../assets/PARTITION-CUT-MIXED.md)把所有可补回块放进同一个除幂生成式。二次部分只占 $2R$ 个变量，剩余高次部分经过换元消去混合项，单侧不可增广使配对只剩常数与一次系数。第二种计数单独保留指定点对，两者同时取小，允许约三分之二的位置使用任意大小的块。对照了 [Stacks 的除幂](https://stacks.math.columbia.edu/tag/07H4)和 [Greuel、Pfister 的分裂引理](https://arxiv.org/abs/2507.17078)。对照来源用于说明代数背景，本文有限代数中的换元、匹配与两族计数均给出推导。
- 上界按  和  执行。独立复核按  执行，结果在调查目录的 `mixed-blocks-01.json`。检查了 2016 组例外列的权重、3240 条层间差分、2546 个有限代数输入中的 14385 步换元和 41888 个双线性配对。有限段遍历 74817 组参数共 6920184 个匹配数，余下的无限段另检查 3071 个 $r$ 及 6142 处有理数比较。此处的定理和代数恒等式尚未作完整 Lean 形式化。

- 复查同日公开的 [AFTD OP-4569](https://rainwangphy.github.io/aftd-platform/blog/2026-12-28-op-4569/) 后，将按大小保留代表的步骤改为只看子块，并在三块总大小界处截断。代表的供应列全都不同。`mixed-blocks-02.json` 对应这一版不指定 $R$ 的程序，已将 $d$ 的统一起点改到 66，有限段 76987 组参数、6977536 个 $R$，最大比值 $12306981033/12313393183$。指定高供应点对匹配数的版本仍用原来的加权例外数。两种匹配数不能混用。

### 混合块第一式的内核证明

- 有向与双向终式从有限集合出发构造独立不定元，证明不消项和匹配数对应的最低次数，再调用自动消元。不需要调用者提供消元证书。变量拆分、一步换元、最低次与除幂一起保证每次恰可消去两个原坐标。
- 非齐次两族计数给出线性检验形式。平方零代数用子集移位算子建模。除幂保证乘积、换元后仍能数匹配。配对递推把每个消去的点对记成两个坐标。以上九个模块在复核脚本中可合成一份只依赖 Mathlib 的文件。
-  通过。 的 SHA256 为 `b4cf0d946ff242c79a075e8b7130e151157b5852819caff2c7e1ec5eafd35ecb`。九个模块合并后以警告视为错误编译，内核重放和 135 个声明的公理检查通过。此处只主张式 (1) 的形式证明。

### 两个上界的统一验证与补充比对

- 全套 `20261228-partition-audit10` 已算出 `check.json`。改后用  重跑，核对 152419 组分割、316090 组单点删列及包括点对和混合块的全部程序。44 份本地模块、六份合并稿、两个研究台模块和两个接口共 54 份文件通过内核重放，公理清单有 461 条。此批的合并稿包含混合块第一式。
- `20261228-square03` 用 `-SquareOnly` 验证第二式。新增读取顶次、消元次数分层、低次配对和切分剩余块。在非零处先乘一个因子再读取系数，因而不要求把底集补满。十三个模块合并重放、192 个声明的公理检查通过。`CombinedSquare.lean` 的 SHA256 为 `dc0e9d73992d03f5d02bd57f4602f5a75c926e16201e670d9d54851e2a3d7e19`。
扫描本地 5089 份文本及 2954 份 Lean 文件，研究台版本 191437 份文本及 190559 份 Lean 文件。除幂与平方零命中 14、432 份，外代数与匹配 42、320 份，不交见证 0、4 份。词组之间可重复。`review_div.log` 保留交叉词组的候选路径，`divnear-selected.txt` 是二次筛选的 13 份 `Conjectures` 文件的命中行摘记，不是通读所有证明。
- 最容易混淆的 [Nc01 第 333 行](https://github.com/CGandGameEngineLearner/goldbach-proofs/blob/424f405a821aeaa6ee7f1965aa65be64baa36949/lean/Conjectures/TriangleLogSaving/Nc01.lean#L333)用外积算余子式，[第 469 行](https://github.com/CGandGameEngineLearner/goldbach-proofs/blob/424f405a821aeaa6ee7f1965aa65be64baa36949/lean/Conjectures/TriangleLogSaving/Nc01.lean#L469)由正权半集得到反链。[P1062](https://github.com/CGandGameEngineLearner/goldbach-proofs/blob/424f405a821aeaa6ee7f1965aa65be64baa36949/lean/Conjectures/Erdos/P1062.lean#L14629)的外幂用于复合矩阵。[WuPart008](https://github.com/CGandGameEngineLearner/goldbach-proofs/blob/424f405a821aeaa6ee7f1965aa65be64baa36949/lean/Conjectures/Goldbach/SynthWu2008ChenDoubleSieveConstant0836/WuPart008.lean#L392)的除幂把实数卷积幂除以阶乘。本地[配对选择](../assets/RAINBOW-ALGEBRA.md)按总次数保留等阶矩的外积基。上述用法中未见本文的混合匹配配对与自动消元结论。术语比对无法排除不同表述、其他版本和未公开工作。

### 从原始列到统一门槛的 Lean 证明

- `20261228-square04` 继续使用 `-SquareOnly`。新增抽取代表、未被选列的约简和原始列的上界。十六个模块合并重放，218 条声明通过，合并稿 SHA256 为 `71b0e9d2cc8a2d3b4efa52fd266d90637fb01e564a7ed5a77bf172d7674bb5c1`。
- `20261228-square05` 用 `-SquareOnly` 检查[混合块定理 A](../assets/PARTITION-CUT-MIXED.md)。本轮新增中央层与奇偶比较、有限核验、例外的递推、二项式尾和与单调性、分界点比较、1079 行证书和无穷段及最终定理。23 个模块组成的 `CombinedSquare.lean` 重放通过，`mixed_columns` 在内的 285 条声明通过公理检查。SHA256 为 `c40b25e8fdf23ceb1fd2f7b412b4fb2b82b3a7309ee9de79e49e4810e8e8facd`。首版在一处乘法正规化有技巧提示，随后改为显式等式与 `ring_nf`。这份本地合并稿超过 128 KiB，只用于本地单独复核。分模块源文件和维护路径均保留。
- 计算程序可用  反求公式所需点对数。第一式与第二式分别单调，只需二分寻找交点。反求时按奇偶性再分两次。`mixed-blocks-03.json` 的独立复算包括 23375 份参数表的 339575 个匹配数和 50361 个反求输入，检查了并列最小位置及每一个临界上限两侧。

### 度数平方和、带权二分与奇数次区分

- [二分定理](../assets/PARTITION-CUT-BIPARTITE.md)把同侧无向边数控制在 $\sum_x(N-2d_x)^2/N$ 以内，五边形的等大扩张取等。它也适用于顶点权重，并把奇数 $d$ 的集合染色上界降至 $2\lfloor(27d+26)/23\rfloor+1$。与[旧的奇数上界](../assets/PARTITION-CUT-TRIANGLE.md)逐项取小。
- 局部代数核对八个端点。有理权重、逐点取整、两邻域、五点回路、按单邻域和按两个邻域的上界组成带权结论。等权化转成自然数式，加奇偶位从逐轮条件导出上界。
- 实际求割按条件期望决定每个点的位置。 的复核记入 `bipartite01.json`。1 至 7 个点的 139729 张带标号无三角形图全数通过，另有 11256 个加权样本，32 个两侧等大的完全二部图删匹配的样本，以及 10000 个奇数门槛。六点以下含六点的等权图、所有加权小样本另枚举了全部割求最优值。
- 查重程序增加二分代价和度数两组词，沿用上文的版本与清单，输出 `survey-maxcut`。扫描本地 5091 份文本和 2954 份 Lean 文件，固定版本官方 191437 份文本和 190559 份 Lean 文件。二分词组命中 3、53 份，度数相关命中 31、1422 份。候选命中行见 `maxcut-col-near.json`，保留二分和分组相关的 180 份文件摘记。按行再次匹配会漏掉跨行的词。已另查本地[七点度数计数](../assets/STEINER-PARITY.md)，以及官方 [最大割保留一半](https://github.com/CGandGameEngineLearner/goldbach-proofs/blob/424f405a821aeaa6ee7f1965aa65be64baa36949/lean/Conjectures/MolsTen/MaxCutHalfEdges.lean#L3)、[局部最优割](https://github.com/CGandGameEngineLearner/goldbach-proofs/blob/424f405a821aeaa6ee7f1965aa65be64baa36949/lean/Conjectures/MolsTen/MaxCutLocalOptimumHalf.lean#L3)及 [P585 的剪枝](https://github.com/CGandGameEngineLearner/goldbach-proofs/blob/424f405a821aeaa6ee7f1965aa65be64baa36949/lean/Conjectures/Erdos/P585/Sec3Regularization.lean#L12)。它们未给出本文的平方和界。外部文献与适用范围见[证明第 1 节](../assets/PARTITION-CUT-BIPARTITE.md)。
- `20261228-partition-audit12` 在构造 `CombinedRules` 时中断。新写五点回路曾和本轮五边形模块重名，回路单独改用 `PartitionCutBonus`，五边形从上批合并稿还原到原始 SHA256 `bf5de37e9b9ff358ca9a9c35cee62e008cf20aa658b09898311a51d4a568582e`。已对复核工具增加模块重放至合并之间的散列检查。
-  已重跑全部旧程序和新增的二分证明。68 个本地模块、六份合并稿、两个研究台模块、两个接口共 78 份全部重放，724 项公理检查通过，编译日志均为空。`CombinedSquare.lean` 的 SHA256 为 `cabfa199a9c6b927c5ac0bdbd9cffc776f563dac95e6509b1bade4ddca574e37`，`CombinedRamsey.lean` 为 `75d78a5eaec88c2fb5ebdc66766e4327b3201e82f3f75c6937c2ef424fbfb8d3`。本批启动时还未将 `check_bipartite` 和 `check_prefix_tables` 接到 `check.py`。

### 相邻素数幂临界区只损失一层对数

- [按前缀首次分开删色](../assets/PARTITION-CUT-PREFIX.md)把三角形临界下界提升到 $\Omega(\min(r/\log r,r/(D+1)))$，适用相邻部数均为素数幂且密度留在开线段的固定闭子区间内。自动涵盖 $D\ge\log r$ 时的同阶界。没有达到有界差额的线性下界。同步在[一般临界证明](../assets/PARTITION-CUT-CRITICAL.md)、[三元和二元表](../assets/PARTITION-CUT-SHIFTS.md)、[相邻素数幂表](../assets/PARTITION-CUT-ADJACENT.md)及[读者入口](../assets/PARTITION-CUT-GUIDE.md)标出后续结果。
- 整数计划与颜色位集、独立枚举已接入总检查。 见 `check-prefix01.json`。检查 720 组任意输入余数、34848 层；13 张改写坐标表、247554 对点、88458 组三点共线关系；21624 个大域点对和 512536 组三点的低位实际贡献。四个完整实例另从每条边的最终十六进制颜色集合复核，外加 $q=4,r=492089$ 的一组首尾点对和三点全检查，见 `prefixexamples_check.log`。`prefixtry01.log` 和 `prefixtry02.log` 留存首版及加快长批次长度核验后的试算，含一些无法用给定拆分达标的短表。
- 目前形式化的具体范围与文件入口见[第 8 节](../assets/PARTITION-CUT-PREFIX.md)。新增模块为按位进位、进位信息、区间分层、组号单射及反向共线、单层计数、整数剩余类、全部层的递推、总长和保留量、累计补偿。

-  完成。重放 77 个本地模块、六份合并稿、两个官方模块、两个接口，共 87 份，817 个声明通过公理核对，87 个编译日志全为空。`CombinedTables.lean` 的 SHA256 为 `b679f32613c630a33e803e59af38636e5fd75f15721d222d234ad6053bb089a8`。其他五份合并稿沿用上批内容。本次还运行了已接入总检查的带权二分和前缀表计算。此时尚未接入下节的偏导定理。

### 通过偏导把可补齐的集合对变成二分图点覆盖

- [偏导与点覆盖](../assets/PARTITION-CUT-JACOBIAN.md)给出一个可在任意窗口上使用的集合对计数定理。选择最大短块匹配并按接触点增加窗口，在 $116\le k\le d$、每列 $k$ 个不交块、每块至少两点时，只需每列 $k-2$ 个二元块或三元块，超过 $B(d)$ 列就一定可以从不同列各取一块，凑成 $k$ 个不交块。允许没有二元块。来自这个证明的另一个结果是带费用的点覆盖上界。它允许大块继续参加补法，费用版及其中允许大块比例的参数表为纸面证明。没有证明无限制的 OP-4568。
- 新增的 Lean 核心依次为形式偏导、权重、最高项、投影、单侧定理、互补系数、稀疏展开、补足坐标、两侧配对、点覆盖。处理数量的部分为形状质量、局部形状、有理界、不交并、层数、匹配接触、附加组、短块计数、平方估计、指数递推、列定理。同时更新[用法入口](../assets/PARTITION-CUT-GUIDE.md)、[混合块后续](../assets/PARTITION-CUT-MIXED.md)、[数学资产库](../MATH-ASSETS.md)及[日志索引](README.md)。
- 点覆盖及反求的三组示例按[命令说明](../assets/PARTITION-CUT-JACOBIAN.md)实际运行。见 `jac-short-1000.json`、`jac-short-250.json`、`jac-window-example.json` 和 `jac-window-answer.json`。例中有 585 种形状、62 条边，点覆盖与匹配均为 38，集合对上界 1330。 的复核见 `check-jacobian01.json`、`check-jacobian02.json`。使用前缀和后输出不变，已接入总检查。包括 10605 个宽度、40470 组代表数比较、916 组反求、四点上全部 2048 个自由块族和 799 个带费用样本。910 组进行了非平凡的交叉排除检查，代数恒等检查共 880947 次。试算 `tripleProof01.log` 中 $b=64,r=134$ 的初选起点未通过，未列入成品，最终十档见 `STEPS`。
- 查重补入偏导与影子两组词，输出 `survey-jacobian`。本地 5101 份文本中有 2956 份 Lean，命中 0、3 份。固定版本官方 191437 份文本中有 190559 份 Lean，命中 226、33 份。按前述办法与核验清单逐路径比对，154325 份相同、720 份有变、6687 份缺失。`jacSurveyNear.py` 提取所有影子及与别组词同时出现的偏导文件，`jacSurveyCheck.py` 按压缩包复核 40 份并保存 `jac-extract.json`。比较了 [P776 的整层影子](https://github.com/CGandGameEngineLearner/goldbach-proofs/blob/424f405a821aeaa6ee7f1965aa65be64baa36949/lean/Conjectures/Erdos/P776/UniformB.lean#L16)、[子空间的对偶](https://github.com/CGandGameEngineLearner/goldbach-proofs/blob/424f405a821aeaa6ee7f1965aa65be64baa36949/lean/Conjectures/Goldbach/Schmidt1972SubspaceSimultaneousApproximation/HeightDuality.lean#L504)、[偏导的范数](https://github.com/CGandGameEngineLearner/goldbach-proofs/blob/424f405a821aeaa6ee7f1965aa65be64baa36949/lean/Conjectures/MathEncyclopedia/PerfectFieldResolution/Book012.lean#L769)及[乘法与微分的伴随](https://github.com/CGandGameEngineLearner/goldbach-proofs/blob/424f405a821aeaa6ee7f1965aa65be64baa36949/lean/Migrated/lsernau/grh-lean/grh_show_term/src/Lib/GLn/SchurModule/Basic.lean#L714)。它们没有给出本文从补法导出偏导乘积为零、再控制两侧形状的方法。其他相关文献见证明第 8 节。这里的范围不足以认定全球首创。
- 复核脚本的 `-JacobianOnly` 已分别完成 `20261228-jacobian01` 至 `03`。三版分别有 56、61、138 项公理检查，均已重放。最后一版包含完整的短块列定理，`CombinedJacobian.lean` 共 220271 字节，SHA256 为 `7cb3f2f350d67775148de9d410ffb1c2e76aa2b899145a55c1b62dd6b3b0b461`。

-  已完成。98 个本地模块、七份合并稿、两个研究台模块和两个接口共 109 份通过重放，955 个声明通过公理核对。109 个 `.compile.log` 均为空。七份合并稿的散列与此前分别通过的版本相同，见 `passed.sha256` 末 11 行。两个版本的有限搜索和接入偏导检查后的总程序都已完成。尚未包含后面的指定点计数。

### 不限制最大块大小时的统一界

- [用点的出现次数控制不交列数](../assets/PARTITION-CUT-HITS.md)给出 $k\ge65538$ 的 OP-4568 整段。所有 $k,d$ 允许单点时还有 $\max\{k-1,384 B(d)\}$ 的共同上界。代入[覆盖矩阵的转换](../assets/PARTITION-CUTS.md)，得到最少行数在 $k+D(N)-9$ 和 $k+D(N)$ 之间。已更新[读者入口](../assets/PARTITION-CUT-GUIDE.md)、[数学资产索引](../MATH-ASSETS.md)和[日志索引](README.md)。这些结论先按纸面证明记录。`tailwidth01.log` 是最初用中央二项系数和累积尾部比值的探路试算，最终以边界求和代替。`tiltbound01.log`、`tiltbound02.log` 是小参数及中央层比值试算。
- 刷新本地和官方扫描的词表，增加反链测度、符号、匹配接触。仍用前述固定快照，输出 `survey-tilt`。本地 5136 份文本含 2966 个 Lean 文件，三组词分别命中 3、52、4 份，去重 58 份。官方 191437 份文本含 190559 个 Lean 文件，命中 187、279、5 份，去重 456 份。`tiltNear.py` 按同时命中或接触词筛得本地 9、官方 31 份；`tiltExtract.py` 对上述 456 个官方文件逐个复核 SHA256 后保留各自前 24 条命中，见 `tilt-extract.json`、`tiltFocus.log`。
- 查看了 [Cuts 的反链纤维](https://github.com/CGandGameEngineLearner/goldbach-proofs/blob/424f405a821aeaa6ee7f1965aa65be64baa36949/lean/Conjectures/Cuts/Taskf81caa01383b0450ec691026.lean#L128)、[布尔立方体的边等周不等式](https://github.com/CGandGameEngineLearner/goldbach-proofs/blob/424f405a821aeaa6ee7f1965aa65be64baa36949/lean/Conjectures/EmberEdisonNumberTheory/OaiGaussianMoatFiniteSieve/GaussianMoat/BooleanCube.lean#L144)、[P792 中的 Sperner 应用](https://github.com/CGandGameEngineLearner/goldbach-proofs/blob/424f405a821aeaa6ee7f1965aa65be64baa36949/lean/Conjectures/Erdos/P792.lean#L3832)、[部分横截线](https://github.com/CGandGameEngineLearner/goldbach-proofs/blob/424f405a821aeaa6ee7f1965aa65be64baa36949/lean/Conjectures/MolsTen/LatinPartialTransversalHalf.lean#L3)等摘记。新证明在切分上构造两种非均匀权，再把同一点出现在多行的频率和平方零的维数估计相比较。所查记录中未见相同的完整推导，未作首创性断言。

- 已补上 33 个模块的直接证明。第一版 `large_columns` 的门槛为 55298，第二版降至 9902，同时证明无解时 $100N\le97B(d)$。两版都用 ，第二次改用 `20261228-hits02`。单次合并前 19 个平方零模块和 33 个新模块，均已重放并完成 227 项公理检查。两份 `CombinedHits.lean` 大小分别为 250053、250250 字节，SHA256 分别为 `633b81a48f2b02e0663892cb85224324c102b4790bf85fea030ba90785a37bdd` 和 `bbefeedb1666027f1657de560923cda37bd85090a2653b9057c54f654ab4d988`。
- 第二版仅对实际选出的点数扣去 $55\%$。当没有任何点的出现率超过一半时，余弦法每个标签至少贡献 $0.2$。这使平均误差从 $0.086r$ 放宽到 $0.196r$，指数从 $1/4096$ 提高为 $1/900$。本地更新了上述证明和索引。`HitThresholdTrial1.log` 检查小参数余量，小参数逐项表和全部无单点情形已分别编译，尚未计入 `hits02`。

- 又运行 `-HitsOnly`，新编号 `20261228-hits03`。43 个新增模块与单点供应及 19 个平方零相关依赖一起合并，294417 字节，SHA256 为 `2274d3ea07de45b24012521554da0fecffa974482f13a55f4fd772d6acec1fbb`，内核重放及 268 项公理检查通过。包括单点回填、空符号、共同二分和七行界。其余具体模块及不同于纸面证明的估计写在[说明第 9 节](../assets/PARTITION-CUT-HITS.md)。
- `20261228-hits04` 将负担分配中定义的个人份额与物品分配连起来。45 个本组模块和依赖合成 `CombinedHits.lean`，367134 字节，SHA256 为 `56ad6e69cd8549cc2aedcddb4bb32ce2873b67d531442482fc86fc971d43573b`，已重放并通过 281 项公理检查。物品分配与完整块、反例估价和物品数门槛得到 $n+D(n)-8\le\mu(n)\le n+D(n)-1$。更新了[净覆盖第 5.2 节](../assets/RAINBOW-COVER-GAIN.md)和数学入口。外部对照见[第 10 节](../assets/PARTITION-CUT-HITS.md)，公开检索另查 OP-87 以及 2026 年 12 月 Bai 预印本的具体结论，文献全文检索接口当时不可用，改用公开网页和论文。
- 计算工具与独立检查已接入总检查和原有行数查询。开发记录 `HitProfile1.log`、`HitTestTable1.log`。 得 `check-hits01.json`，共 2080 组小参数、10927 组带依赖反链、6551 组指定点整数界、277861 个目标向量和 16643 种逐件分配。`witnessHit01.json` 和 `boundsHit01.json` 保存万亿列的两列证书及百万人情形的行数。对应命令见第 11 节和 。

### 不同底集、任意相关的部分图样及两层切分

- [各列单独限长](../assets/PARTITION-CUT-LOCAL.md)给出任意底集下的常数倍列数界。用两次 Vandermonde 投影，第 4 节同时替换多个小块，第 3.3 节固定不同补块中的指定点。第 2、6、7 节的 15 个 [Lean 模块](../assets/PARTITION-CUT-LOCAL.md)已在  中逐文件编译。按本记录开头的开发命令、相同 Lean 及依赖版本，开发日志为 `PartitionCutCylinder*.log`。初版有决策实例化、乘积比较的定理名和若干语法问题，已修正再编译。两次投影的整条推导为纸面证明。
- 还核对了边际证书生成程序和独立验证。第 7.1 节给出具体输入和命令。测试包含 32675 个图样对（5570 个合格）、63240 个二元表下限、1208 个有理权重下限、400 个双向比较、384 次精确导数及 15 个应拒输入或错误证书。512 位负相关示例按 256 组独立的二元联合分布处理，不展开完整空间。
- [两层切分的改进](../assets/PARTITION-CUT-SLICES.md)仅在 $u=\lceil5r/8\rceil$ 和中央层上取期望，新的余弦估计对三个相同的非零系数取等。四组参数在 `LocalRadiusTrial2.log`、`LocalRadiusTrial3.log` 内以有理数比较。第 3 次检查将两种底集均改用 $B(d+5)$ 检查 $2\le d<400$ 的全部 79401 组，各自与 $B(d)$ 的最大比值都小于 18。公共底集的物品分配及覆盖矩阵误差为 5，各列单独限长时用 $B(d+6)$，这些更强的数值当时仅有纸面证明与有限计算。
- 查重工具增加部分图样、重采样和代表族词组。本地 5201 份文本中有 2976 份 Lean，三组分别命中 11、0、2 份，去重 12 份。官方 191437 份文本含 190559 份 Lean，分别 135、60、33 份，去重 227 份。与清单相同、变动和缺失三类仍为 154325、720、6687 份。`CylinderLocal1.py`、`CylinderExtract1.py` 核查路径及散列，保留命中行。`CylinderReview1.py` 对根目录文件的分段假设有误，已在 `CylinderReview2.py` 修正。`CylinderReview3.py` 排除 `sin_ge_sub_cube` 被连读为子立方体等误命中。`CylinderNearProofs1.py` 对五个模块重验并摘出定理，存 `CylinderNearProofs.json`。
- 本地[数位子立方体](../assets/DIGITAL-TRANSFER.md)与[按叶读位](../assets/DIGITAL-MIXED.md)使用同一类部分赋值，目标在检验特定函数。官方 [P82 的独立坐标拼接](https://github.com/CGandGameEngineLearner/goldbach-proofs/blob/424f405a821aeaa6ee7f1965aa65be64baa36949/lean/Conjectures/Erdos/P82/Part000.lean#L1191)处理互补坐标上的事件，[P82 的条件重采样](https://github.com/CGandGameEngineLearner/goldbach-proofs/blob/424f405a821aeaa6ee7f1965aa65be64baa36949/lean/Conjectures/Erdos/P82/Part027.lean#L305)按划分个数控制密度。[P585](https://github.com/CGandGameEngineLearner/goldbach-proofs/blob/424f405a821aeaa6ee7f1965aa65be64baa36949/lean/Conjectures/Erdos/P585/RegularSubgraphs.lean#L157)给出全为正位的独立概率。[P1144 的影响量](https://github.com/CGandGameEngineLearner/goldbach-proofs/blob/424f405a821aeaa6ee7f1965aa65be64baa36949/lean/Conjectures/Erdos/P1144/Part07.lean#L2934)及 [LogRank 的高斯噪声](https://github.com/CGandGameEngineLearner/goldbach-proofs/blob/424f405a821aeaa6ee7f1965aa65be64baa36949/lean/Conjectures/LogRank/ImprovedGeneralRectangleExponent.lean#L26508)也分开比较。
- 公开先例包括 [Margulis–Russo 求导](https://www.math.bgu.ac.il/~yadina/percolation.pdf#page=51)、[乘积测度的 LYM](https://curis.ku.dk/ws/files/476548167/A_LYM_INEQUALITY.pdf#page=1)、[集合对变体](https://www.sciencedirect.com/science/article/pii/S0195669824000684)以及[拟阵代表集](https://arxiv.org/abs/1304.4626)。这里检验的是任意相关分布下以每个图样自己的边际为条件的乘积不等式，以及它和指定点估计的结合。上述文件和这些检索中没有发现相同完整表述。部分名称相似，可能有遗漏，不能据此判定首创性。

### 整体重放与两层版本的补充复核

-  在七行界版本完成。两个搜索模式均核对 152419 组小分割、316090 组单点删列，143 个本地文件、8 份合并文件、2 个官方文件和 2 个接口一共 155 项的散列写入 ，1236 个声明通过公理检查。
- 再按同一命令前缀加 `-RunId 20261228-cylinder01 -CylinderOnly`，独立重放 `CombinedCylinder.lean`，78767 字节，SHA256 为 `3979ad060da65cb5d4d1b3d834da8805a6e82fccc6a9a6e46ad26c0369c02f66`，115 个声明的公理检查通过。
- 两层界及参数证书、逐项比较的命令见[第 7 节](../assets/PARTITION-CUT-SLICES.md)。以 `certificates` 和 `check_slices.py` 生成 `SliceTrials1.json` 和 `check-slices1.json`。79401 个参数对、7593 个抽样检查和 3002 个符号和通过，两处取等。已将两层结果用于统一查询，在 `check_hits.py` 增加大参数及覆盖误差检查，并在 `check.py` 接入概率及两层检查。保留七行证明中与 $20d^2$ 配套的旧公式。
- 余弦下界、选点、单层估计及必要条件已通过逐文件编译。这里直接比较任意有向行的互补两层，使没有归入补块的位相消。参考匹配的权重允许连续调整。仍使用本记录的开发环境，日志为 `PartitionCutSlice*.log`。`SliceMathProbe1.lean` 记录库接口探针，未找到的名字未用于证明。

-  在引入纸面公式后完成，两个模式各 152419 组小分割和 316090 组单点删列。下一版加入 Lean 证明中的 30 倍界和双向密度，`check-slices02.json`、`check-hits02.json` 重新核对。`SliceTabTrial2.py` 独立先比较 $d<66$ 的门槛再由内核认证。`LocalSlice100.json`、`CoreSlice4002.json`、`GoodsSlice1M.json` 来自说明第 7 节的示例。百万人时最大保证件数介于 1000019 与 1000021 之间。
-  完成。合并本组 31 个模块与依赖，`CombinedSlices.lean` 共 461224 字节，SHA256 为 `139564b1a0ddeb558ca1c12236e999dd94b520cb3c90ba57a8b451e53f3b17ed`，内核重放及 138 项公理检查通过。[各个入口与数值差别](../assets/PARTITION-CUT-SLICES.md)详见第 8 节。无单点定理将门槛降到 4002 并给出 $10N\le9B(d)$，允许单点给出 $30B(d)$ 与 $B(d+5)$ 的较小者（还要考虑列数不足）。覆盖矩阵和单调物品的误差都为 5。不同底集的列数上界仍需按第 2 至 6 节的纸面论证使用。

## 后续核验与公开版本更新

上一轮全套运行  已结束。该快照有本地模块 189 个、合并文件 10 个、研究台及接口各 2 个，合计 203 次编译及重放，1489 个声明通过公理核对。两种搜索模式各检查 152419 组小分割和 316090 组单点删列。后面另列新增模块的独立检查，不把较早的数量算成新快照的核验。本节的  表示绝对路径 ，运行前使用本地设置。

### 两次公开源对照

先用新增的反链、删点、增广路词表扫描旧版本。本地 5249 份文本中三类命中 1、5、75，旧版上游 191437 份中 6、23、29。`FlatSurvey1.log`、`FlatExtract1.py` 保留逐项去重核对。首次流式取新版时中断，未把片段当成完整样本。改为保存[官方源码包](https://codeload.github.com/CGandGameEngineLearner/goldbach-proofs/tar.gz/8fdb6729525cdfdd8354c8484d51fbd606be2602)后离线读完。新版是 原版本，包大小 1561169817 字节，SHA256 为 `12b89fdc80915cac74073773d29a8d3e6549b3851bf9c510b16e8a9a1fdc9c4f`。[公开核验表](https://www.goldbach.tech/verified-imports.json)复取于 2026-12-28 22:33 UTC，SHA256 为 `ebecccedf7cc164b624457dc53e66036b8a6098dc6c13b473a02f25b48a0b250`，166337 项。`FlatFresh2.py` 生成 `survey-flat/fresh/records2.jsonl`，全路径、大小与散列均保留。234 个样本压缩模块已查到对应的核验版本。稳定压缩的删点条件能用来生成选择规则。

**后来的公开清单出现了四组与较早成果重合的定理。** [跨列收益与负担](https://github.com/CGandGameEngineLearner/goldbach-proofs/blob/8fdb6729525cdfdd8354c8484d51fbd606be2602/lean/Conjectures/ArxivProblems/RainbowCoverAndChores.lean#L1424)、[混合块](https://github.com/CGandGameEngineLearner/goldbach-proofs/blob/8fdb6729525cdfdd8354c8484d51fbd606be2602/lean/Conjectures/ArxivProblems/MixedBlockRainbow.lean#L1623)、[奇数调色板](https://github.com/CGandGameEngineLearner/goldbach-proofs/blob/8fdb6729525cdfdd8354c8484d51fbd606be2602/lean/Conjectures/ArxivProblems/OddPaletteTriangleBound.lean#L2149)及[公共调色板](https://github.com/CGandGameEngineLearner/goldbach-proofs/blob/8fdb6729525cdfdd8354c8484d51fbd606be2602/lean/Conjectures/ArxivProblems/CommonPaletteRankBound.lean#L518)。`FlatMirrors3.py`、`FlatMirrors4.py`、`FlatExamples1.py` 核过声明及散列。保留这些本地证明供调用，不再将四者列为本轮独有的方法。由快照的先后不能判定署名或首创时间。

对[分层链方法](../assets/PARTITION-CUT-GUARDS.md)又扩了三个词组。以下命令记入 `GuardSurvey1.log`，复算时换未使用过的目标目录。

本地 5309 份数学文本含 3026 个 Lean 文件，排除本轮自产物。官方 201379 份文本合计 5514756677 字节，含 200497 个 Lean 文件。核验表中按路径及散列完全相同 164258 项，同名内容不同 725 项，缺路径 1354 项。三组新词 `guards/profiles/flags` 本地命中 0、0、0，上游 7、6、8。`GuardNear1.py` 对 21 个命中重新读取原文件并验散列，`GuardNear2.py` 提取相邻声明，`survey-guards/near.json` 保存定位行。最相近的是 [P776 普通反链剖面的下影递推](https://github.com/CGandGameEngineLearner/goldbach-proofs/blob/8fdb6729525cdfdd8354c8484d51fbd606be2602/lean/Conjectures/Erdos/P776/Base.lean#L2688)和 [P1110 的反链部分](https://github.com/CGandGameEngineLearner/goldbach-proofs/blob/8fdb6729525cdfdd8354c8484d51fbd606be2602/lean/Conjectures/Erdos/P1110/Entropy.lean#L908)。检查时区分了不交并、图独立集、复形上的标记链等同名术语。`GuardHashRefs1.py` 确认研究台的 Bollobás、Goodman、Lubell 三个直接依赖在新版源码、核验表和本机副本中逐个一致。只对命中项做了针对性阅读，词表和公开包都不能保证覆盖全部同义结果。

### 删点、匹配与受保护的子链

* [删点计数](../assets/PARTITION-CUT-FLOW.md)从给定最优选择稳定性推出加权二阶矩恒等式。图匹配的中间结果使用两份匹配在交替分量上的交换。 的 `check-flow2.json` 包含三点上 4096 张候选表，其中 246 张成立，另有 1100 个至多五点图、84073 次删点等。 检查 21 个新增模块的 171 个声明，合并文件 162238 字节，SHA256 为 `df8d2428527e13ce300aed3c41cef227ccb19c6af999deb7fa69d31722992ac3`。内核重放通过。[大块至多两个，二元包不限](../assets/PARTITION-CUT-CHORE-PAIRS.md)在此之外处理支撑不同、匹配不最优等情形，整体仍按纸面论证使用。
* 带标记的任意选层不等式有一份独立的上下区间双计数证明。 复核前 17 个模块，合并文件 66115 字节，SHA256 为 `9772306e7b86bf21a1c5aa2dfdc35dbff4b70f57519b6337d6098000226815cd`，内核重放和 103 项声明检查通过。`GuardOfficialLym1.log` 与 `GuardVerifieda.log` 记录实际接入时的独立编译。
*  的 `GuardCheck2.json` 检查了四点以下及四点布尔格、三维二元子空间格、两坐标部分赋值格的所有事件族和所有标记大小。原始标记顺序有两例未达最优，`GuardMiss1.py` 复现。按已使用次数平衡坐标后，490 组小权重样本取等。保留独立抽样的 `GuardHold1.py`，随机种子 `202612282330`，每点同层权为 0 至 100 的整数，四点 2500 组中 2459 组取等，最差比例 $403/441$。算法不保证总取等。`GuardExamples2.log` 记录[使用说明](../assets/PARTITION-CUT-GUARDS.md)第 6 节的算例。
*  扩至 43 个模块。合并文件 129344 字节，SHA256 为 `f92c761c441e73a1ab19c69f65319c873502a016a2b9e05bdfe8ee6e5f7354a7`。内核重放及 227 个声明的公理检查通过。一般分层系统的 `approximate` 与布尔格的 `boolean` 均含上界和 $1/e$ 下界。实际范围见[声明对照](../assets/PARTITION-CUT-GUARDS.md)第 8 节。

### 非均匀概率、价格和辅助链，2026 年 12 月 29 日

运行前设置项目的临时、缓存和状态目录，数值库的 `OPENBLAS_NUM_THREADS`、`OMP_NUM_THREADS`、`MKL_NUM_THREADS` 均取 1。链价格求解需要 SciPy，逐项验价、其余新脚本仅用标准库与项目代码。没有长任务需要从中间状态续算。缺少算例 JSON 时重新运行相应命令即可。

* [任意允许秩规则](../assets/PARTITION-CUT-WINDOWS.md)及前缀程序。 的 `PatternCheck1.json` 穷举 12698304 个“集合族与规则”组合，覆盖 421 组维数、标记数和规则。1263 个精确最优值中有 1223 个被构造取到，另查 2316 次赋级、五秩无标记的 7580 个下闭族、160 组随机输入、19 个拒绝项、5355 个窗口例子及其中 1140 个相对估计。`patterns.py --example NAME --construct --details` 的 `NAME` 取 `gap`、`overlap`、`progression`，留在 `Pattern-NAME-1.json`。三例各有 346、350、357 个入选点，链分解分别有 45、17、31 个非零项。
* [非均匀抽样](../assets/PARTITION-CUT-PRODUCT.md)及[逆向判别](../assets/PARTITION-CUT-LAYERS.md)。 的 `ProductCheck1.json` 在 450 组参数上穷举 35950 个坐标分割，另检查 1250 次根式比较。种子 `202612290603`。在零至四个坐标上，给出 2730 组输入和 114871010 个“输入与事件族”组合。2544 组的构造达到精确最优，2455 组上下界相等，构造最差为最优的 $49/59$。另有 1093 次逐标记赋级、300 组有符号计数、7744 个对数凹前缀、3264 个等秩项和 1216 个仿射上界。公平抽样的四个两层切换例子用有理区间核验，在 6400 个点、80 个标记时比单一最佳层至少提高 19.7596%。`product.py --example NAME --scan --chain --construct --details` 取 `mixed`、`gap`、`progression` 后的记录为 `Product-NAME-3.json`，`rare` 只用 `--details`。
* [链价格和分支](../assets/PARTITION-CUT-CHAIN-PRICES.md)的  按 `mixed`、`priced`、`points`、`split` 生成 `ChainPrice-NAME-2.json`。换用 `--audit PATH` 逐份核验。四个精确值分别为 $29239/41472,241/384,40,8$。最末例的线性松弛值 9 不能达成，分支给两份上界后才闭合。 的 `PriceCheck1.json` 记录 60 次与穷举相合、1000 张标记菜单和 16 个拒绝项，种子 `202612290611`。`PriceMax1.py`、`PriceClique1.py`、`PriceClique2.py` 是定型前的数值比较，证明以有理复核为准。
* [小偏序的加权覆盖和标记价格](../assets/PARTITION-CUT-PRODUCT-ORDER.md)。 取 `forks`、`priced`、`free` 并另对 `large` 省略构造，证书为 `Order-NAME-1.json`。用 `--audit PATH` 逐份重算。 的 `OrderCheck1.json` 留下 1200 张流量表的独立覆盖比较、300 个小图根、1200 次抽样、另 100 个随机乘积和 99 个确定族的 906 个实际成员、11 个拒绝项，种子 `202612290620`。
* [有限辅助链不等式及中央带](../assets/PARTITION-CUT-LIFT.md)。 扩到 52 个模块，合并文件 149574 字节，SHA256 为 `7aafb886443450e2f69df9da54fe146a64c6b4ad3ba9d51d8d312e08a0606efc`，内核重放和 256 个声明的公理检查通过。连续链有符号计数、按标记计价、辅助链上界是本次增加的通用入口。非均匀抽样的量级、相对判据、正态极限以及程序输出的具体数值仍分别按纸面推导和有理计算处理。

普通乘积的分层链见 [Yehuda 与 Yehudayoff](https://arxiv.org/pdf/2509.01160#page=2)，伯努利分解的既有用法见 [Aizenman 等](https://arxiv.org/abs/0707.0095)。最小方差表示见 [Engel](https://www.sciencedirect.com/science/article/pii/S0195669886800038)。[Beauchamp 的中央带预印本](https://hexagonmath.org/pdf/2612.06062v1)已给有统一原子下界的普通限高族的一致相对精度。这里再处理每个成员自选保留坐标、任意价格的预算、辅助链上的标记损失以及由实际流量控制稀有状态。先行材料与本轮推导各自的假设写在相关页面。这些比较无法保证从未有人提出等价结果。

### 多个大包、短点表和覆盖费用，2026 年 12 月 29 日

两份证明分别是[合并多条路](../assets/PARTITION-CUT-CHORE-BLOCKS.md)与[只记录降价所需的点](../assets/PARTITION-CUT-CHORE-DROP.md)。前者保留原始配对，后者允许重盖并得到更广的适用范围。两种上界都是纸面定理，内核与有限检查范围如下。

32768 组跨边输入中 14567 组可行。27247 组小包交图有 5928 份见证，其中 303 份合并了不止一条路，1871 次另用子集法核对。再试 1400 组长路径，369 组合并多路。600 组邻域的 35370 种颜色直接计数。由最少包数搜索得到 311 组系统、891 行、7622 个切分，含 543 行补单点、140 行有备用大包，做了 26778 次严格增标、628 次点表和 10902 次局部费用复核，拒绝 13 项错误输入。`chore_blocks.py --example NAME` 取 `outside`、`paths`、`cube`，记录为 `ChoreBlocks-NAME-1.json`。
* ，种子 `202612290727`，`ChoreDropCheck1.json`。5739 个交图例子得到 5117 个降价、622 个配对。3200 个允许右侧重叠的例子得到 2076 个降价、1124 个配对，47 次需缩小原障碍。另查 32 个取等系列的 328 次单点恢复、7571 次参数穷举和 21 个拒绝项。`chore_drop.py --example NAME` 取 `sharp`、`overlap`、`inject`，存为 `ChoreDrop-NAME-1.json`，逐个用 `--audit PATH` 复核。不需要从中间状态续算。
* Lean 4.36.0，。56 个模块，合并文件 162896 字节，SHA256 为 `012a045a415d78d036fee9b3a2634852a7cf7a363ad5c5f1e5c425ac21f3d890`，重放内核并检查 281 个声明的公理。新增私有点、极小节省、整行恢复及子立方体的条件计数。未将全部概率、删行与渐近推导形式化。
* `DropHead1.py` 在 07:29 UTC 复取[公开核验表](https://www.goldbach.tech/verified-imports.json)，保存 `survey-drop/imports.json`，SHA256 为 `77346818ab2949d1d034970a94e14c6d440affbc9ac16ce7434c31af9329526b`，共 169058 项。上次的 166337 项在此次逐个一致，新增 2721 项，路径见 `survey-drop/changed.txt`。本次读取的上游头为 原版本。仅由新名称不能排除同义结果。

## 12 月 29 日　预留第三列、禁止差集和一般净覆盖

继续使用本地目录 ，下文记为 。没有研究台提交。本地的一般原理研究没有选择新的冻结任务。证明正文分别见[第三列和主项](../assets/PARTITION-CUT-CHORE-PANEL.md)、[有限门槛](../assets/PARTITION-CUT-CHORE-CORE.md)、[短差集的初等估计](../assets/PARTITION-CUT-DIFFERENCES.md)与[删坐标定理](../assets/PARTITION-CUT-SPREAD.md)。

`chore_panel.py threshold 124`、`chore_panel.py mix 输入` 实际结果见 `PanelThreshold.json`、`PanelMix.json`。前者用整数得到上界低于下一下界，后者实际返回 12、3、48 三包。全部参数的主项与有限门槛为纸面证明。
*  的 `ThirdDiff2.json` 有 194 个下闭族、931 次穷举、589 次上下界相合、2435 次剖面核对和 2793 次无效证书拒绝。 的 `ThirdSpread2.json` 有 1846 个输入、569 次错误计数拒绝、500 次分散提取、768 个噪声样本、504 次乘积分布和 99 次区间上界核对。`UnionExamples1.py` 实跑文中例子，`PanelDiff.json` 得到精确值 6，`PanelSpread.json` 得到删点掩码 3。
* Lean 4.36.0，。九个 `PartitionCutThird*.lean` 合并为 `CombinedThird`，SHA256 为 `91C646B12215803349E8537E14943E35F60AF65972A36E5508065B6576E11BC9`，51 个声明通过内核重放和公理检查。可直接核对的充分条件为 $13220\cdot2^d<n\lfloor\sqrt{d+1}\rfloor$。更精细的系数 1 不在此合并证明中。

## 12 月 29 日　多重并集和外代数

[初版及强稳定性](../assets/PARTITION-CUT-MULTIPLE-UNION.md)、[加权版](../assets/PARTITION-CUT-WEIGHTED-UNION.md)、[扩大到系数 16](../assets/PARTITION-CUT-UNION-16.md)与[跨颜色、维数和需求的转移](../assets/PARTITION-CUT-EXTERIOR.md)是相互衔接的纸面推导。最早用按重复份数平均分离候选边界，再按例外成员的局部位置选择重复次数。混合大小时改成给定一整段的命中数以后再取小窗口。扩大范围时保留外侧命中数上取整，并用八项循环核对两条级数。上述四份文档注明对应前人工作，未声称排除所有更早研究。

* ，种子 `2026122901`。`UnionTests1.json` 复核强稳定性版，`UnionTests2.json` 再检查系数 16 的估计。共 98120 组行直接枚举逐项减小后的并，65536 个四点底集上的族逐一检查左压缩，3471 次逐坐标重算偏差和窗口，270 次按定义数候选，32 对常用阈值用有理数两侧夹逼。另有 45649 个小型压缩下闭族上取 183 次极值，全部在充分范围以外，仅作探索性验证。范围内检验了最优下标变化、整数权精确并列、负例和指数常数。`UnionExamples1.py` 实跑文中的三组统一大小、联合加权、独立抽样和覆盖恢复例子。`Union3.json`、`Union15.json`、`Union27.json` 分别得到 0、1、2 这三个不同下标。
* ，种子 `2026122902`，`ExtTest1.json`。在二元域的三维空间上取全部 128 个二维子空间族，回代 8470 组见证。另在有理数和二、三、五、七元域检验 225 组等维输入与 1350 次回代，260 组混合输入与 1560 次回代，其中消元结果的展开有 525 个含有补充向量。用普通高斯消元和全排列行列式独立核对。验证 42 个取等例，拒绝 12 类无效输入。 的演示见 `ExtDemo1.json`。有限实验不代替任意域的纸面证明。

## 12 月 29 日　源码快照及三个方向的定向查重

* `PanelHead1.py` 于 08:41:57 UTC 读取[研究台公开核验表](https://www.goldbach.tech/verified-imports.json)，`survey-support/imports.json` 共 169251 项，SHA256 为 `ae618ddaa2bb4b659fbb3f992ed1539ca4936399c3128749088a61b3260273b0`。与上轮 169058 项逐项一致，新增 193 项。
* `PanelSurvey1.py`、`UnionSurvey1.py`、`ExteriorSurvey1.py` 分别用本轮查重词表的净覆盖和差集、多重交并、外代数与双族三个方向扫描。本地剔除本轮自身文件，三个时点分别读 5698、5713、5715 份文本，命中或列为单独核对的样本分别有 77、64、21 份。上游每次读 204316 份文本、5662624884 字节，其中 203437 个 Lean 文件。167164 项与研究台核验表字节一致，733 项同名哈希不同，1354 项未匹配到源码路径。相关输出在 `survey-support`、`survey-union`、`survey-exterior` 下的 `*-new.jsonl`、`*-new-stats.json`。样本计数依次为 310、391、642。没有把不匹配、仅跟踪到名字或未读到正文的部分算作已核验。
* `UnionHitsLocal.py`、`UnionAnalysis1.py`、`UnionCloser1.py`、`UnionP1020.py` 对命中词、上下文和重叠来源复查。上游七个多重并集主词命中使用 `unionCondition`、`unionProperty` 等同名表达，未发现上述参数结论。本地 `FIVE-RESEARCH-THEORIES.md` 收录本轮若干早期推导，原有首项影子和两族消元不能作为新方法重复计算。外代数方向主要命中一般外幂、无关的平移、其他子空间对和代表族使用。与本题实质相关的 [RainbowCoverAndChores](https://github.com/CGandGameEngineLearner/goldbach-proofs/blob/86efa1c3606dc86a8b8dbd7b0a41b50cf8cb8d43/lean/Conjectures/ArxivProblems/RainbowCoverAndChores.lean) 是覆盖问题的来源之一。[P1020](https://github.com/CGandGameEngineLearner/goldbach-proofs/blob/86efa1c3606dc86a8b8dbd7b0a41b50cf8cb8d43/lean/Conjectures/Erdos/P1020.lean) 的入口哈希 `a7d9f163429ea428e594236fdf07aa320421e1ae6c8c7f77acc40944c4bdc62f` 与核验表一致，提供集合匹配结论，已在子空间转移的 (5) 中实际使用。上游完整证明的本地内核重跑与入口哈希核对是两件不同的事。
* 文献查重另见各篇的具体链接和参数换算，特别是 [Frankl、Kupavskii](https://arxiv.org/abs/1901.09278)、[Ma](https://arxiv.org/abs/2612.29659)、[Kupavskii、Shubin](https://arxiv.org/abs/2612.36093) 和 [Scott、Wilmer](https://arxiv.org/abs/1907.06019)。网页与关键词复核均不能排除别名、异语言、未公开材料及未覆盖文献。

## 12 月 29 日　多重并集的第一个完整内核复核版本

* [完整参数和式 (26) 至 (29)](../assets/PARTITION-CUT-UNION-STABILITY.md)使用与系数 16 相同的假设。最邻近的两层单独收费。将行固定，平均被命中点所在的窗口，再用内部落空矩扣除全部不命中的代价。这一步使每侧相邻层在 $8m\le s$ 时的费用降至 $(m/s)^2 M/25$。合并后把压缩族的加权对称差常数从 11 降至 2，外部质量常数降至 $1/2$。除输入族已经压缩的稳定性以外，还证明对任意合法族取到的最大值为显式候选的有限最大值。较早各段中的上界保留作为推导历史。
* 按本记录的 Lean 设置，新增模块从 `lean/PartitionCutUnionRow.lean` 至 `lean/PartitionCutUnionUniform.lean`，按照 verify.ps1 中  的依赖顺序编译。逐项运行从  中的 `PartitionCutUnion*.log` 追溯，产物在 。合并 50 个模块，仅保留 Mathlib 导入， 为 188289 字节，编译日志为空，`leanchecker -v CombinedUnion` 成功，`Audit.lean` 核对 418 个声明，仅允许 `propext`、`Classical.choice`、`Quot.sound`。当时的末端声明是 `uniform_max`，一般权的上界和稳定性分别为 `Setup.upper` 与 `Setup.stable`。等号的逐次撤销在这个版本只给出了纸面证明。
*  的 `UnionTests3.json` 将常用分界改为 $1810sj\le n-q$，`UnionTests4.json` 在此基础上复核新系数 2 的有理数常数、相邻层估计及两种权重判据的分流。其余计数与前次一致，三组 $q=200,s=64,k=50$ 的极大下标分别是 0、1 和 2。$n=300000,q=129,s=128$，仅大小 1 和 129 有权，依次为 1 和 $2^{129}$，系数 16 的检验在第一层失败，而系数 64 只需检验零层。保留这种输入的旧稳定性系数 3。

## 12 月 29 日　撤销压缩和所有合格权重的同一证书

* 采用[统一的零权处理](../assets/PARTITION-CUT-UNION-STABILITY.md)。`20261229-union02` 合并 58 个模块，215016 字节，SHA256 为 `A489DF8358D9BD23ABA959DC948C1E1FFECCFCF6FFB5F5F43FC228551A3AE918`，通过编译、内核重放和 469 个声明的公理检查。包含 Setup.equality。
* [式 (30) 至 (32)](../assets/PARTITION-CUT-JOINT-MARGIN.md)收紧八项费用，将压缩稳定性常数降至 $33/17$。一组候选概率还能同时控制 **所有** 合格权重下的质量及平均越界量。同一组混合系数通过先对有限多行最小化平方不足，再用紧性完成无限多行的推导。 合并 62 个模块，228491 字节，SHA256 为 `40E2C48BC43BBF9550F1F85519F410FF8BAAC54C198CA1F455E637F3A78E7CE6`，编译、内核重放和 504 个声明的公理检查均通过。`UnionTests5.json` 来自 ，补查 16 项稳定性算术及两种权重判据。
* ，种子 `2026122903`，见 `JointTest1.json`。625 个两行两列整数矩阵由独立区间判据核对，其中 22 个输出正的双列比例，234 个无解。另有 400 个随机有理规划的证书和迭代检查，400 个压缩族的 2600 次交集计数，300 次带重生成行和直接枚举并集的比较，120 次落空矩阵与权检验的对照，以及 14 项无效输入或篡改证书的拒绝测试。`JointCli1.py` 实跑正反两类矩阵、权锥和巨大底集的四个命令行例子，全部用 `--verify` 从输入重新核对；`JointWalk.json` 在两轮后精确得到各一半。`JointPass2.py`、`JointPass3.py` 分别检验两种约束排列和停止策略，代码保留严格正可行目标时提前返回。程序不依赖外部线性规划库。
* [Li、Lv、Wen 的工作](https://arxiv.org/abs/2609.05848)处理有限域上多族交维数的乘积上界，[Wu、Feng 的工作](https://arxiv.org/abs/2608.29512)处理不同偏置下的两族交问题。这里的原子选取转移和单族多重并集加权补偿分别有自己的假设与目标。未用关键词命中数替代定理对照。

## 12 月 29 日　从满秩投影到原始空间

* [外幂取等的恢复](../assets/PARTITION-CUT-EXTERIOR-RIGIDITY.md)从一组满秩投影出发，用指定的内乘和输出单项只读取最低增量上的改动。多点改动被隔离，单点改动只留下换基自由度。对两行检验 [Scott、Wilmer 式 (2.16)](https://arxiv.org/pdf/1907.06019#page=10) 的相同内乘列，结合[完全交定理原文](https://www.math.uni-bielefeld.de/ahlswede/homepage/public/122.pdf#page=2)。多行用混合次数独立内乘，并接入上面的并集取等结果。论文与相邻工作的已查范围见正文第 8 节，未将张成维数与原始子空间个数混同。此段为纸面证明。
穷举四维二元域外二次幂中 1395 个三维子空间，135 个自正交取等。四维二元域上 63 条外二次幂直线在两行、三行条件下分别通过 63、35 条，三元域上两行和四行各通过 364 条中的 130 条。核对全部 512 个三行给定投影的二元图空间，8 个通过。1024 种指定剪切全部复原，另有 48 组含有理数、不同素域和自动识别的恢复，1074 组随机输入，4788 个单系数改动的违规见证，26 项无效输入或篡改证书。所有输出直接核验，另以有序元组和普通矩阵独立复核全部小型穷举及部分较大实例，具体抽样见测试。
* `RigidEarly1.py` 先行检查 2085 组输入。`RigidCli1.py` 用  及 `--verify 输出` 检查 `RigidGood`、`RigidBad`、`RigidPair`、`RigidLine`、`RigidMiddle` 的 `.in.json` 和 `.json`。在内置例子另加坐标 3、4 构成的二维空间后，返回行号 12、6、9、5，最后一行内乘第一个坐标泛函，外积非零。`RigidPair` 共同内乘前后两组三点的第一个坐标泛函之和。

## 12 月 29 日　近极值、核像增长及非平凡匹配

本地 5799 份文本、50489222 字节、3216 个 Lean 文件，关键词样本 8。官方快照 204316 份文本、5662624884 字节，167164 个核验入口逐字节相符，733 个不符，1354 个未取得。样本 52 个，其中外幂取等关联词 41、交集间隔 10，另取 P1020。用 `RigidHits1.py` 复看命中，包含同一工作在其他文档中的摘录、不同意义的消去空间、纯数值巧合等。未从这些命中确认下述完整工具已有同款实现。这是关键词和相邻定理核对，不保证全面覆盖。已发表的两行界、数列、词典序和下影定理逐一在正文标明。
* [边界有缺失时的恢复](../assets/PARTITION-CUT-NEAR-BLOCK.md)及  见 `NearTests1.json`，种子 2026122907。53 组小参数中穷举 16466 个合法族，8726 个在末候选外，撤销压缩核对 489 次。另直接生成 53 个非平凡下界例。42 次缺行、混合行和换基恢复均用行列式与独立秩核对，其中 21 次自动定坐标，36 次可用局部定理。另有 13 次拒绝检查和 6 项权重测试。`NearEarly1.py` 测了更大参数，`NearDemo1.json` 是 `uniform 1000 8 3 4`。
* [核和像的共同增长](../assets/PARTITION-CUT-ANNIHILATOR.md)及  见 `AnnTest3.json`，种子 2026122905。7768 个小下影，800 次逐项和分段对照，500 组输入次数表，2369 个显式多重集分解步骤，1499 个秩算例，756 层矩阵，17 个混合禁令和 9 次拒绝检查。相对 `AnnTest2.json` 增加 34 项 $t=k=n-d$ 的边界检查，程序在零步取影时保持每个分量中的空集。`AnnDemo1.json` 保存 `reduce` 的两轮输出。
* [外幂多行非平凡匹配](../assets/PARTITION-CUT-EXTERIOR-MATCHING.md)及 ，见 `HMTests1.json`，种子 2026122906。四维二元域的 1395 个三维二次空间中，1260 个不自正交，15 个有一次公共因子，其余 120 个均恢复出非平凡取等模型。2969 次门槛算术，39 次随机换基后恢复完整逆像，两次拒绝特征不为二时的偶数次非法提升，另有 15 项拒绝检查。`HMEarly1.py` 检查多个次数的提升，`AnnThreshold1.py` 只作离散探索，不据此断言单调。
`NearShort.in.json`、`NearShort.json`、`NearShort.verify.json` 检查缺行的 16 维子空间，`NearMass`、`NearLarge` 分别计算混合有理权和 $n=10^6$ 的界。`AnnOrder`、`AnnRank`、`AnnTop`、`AnnMatrix` 检查四种计数，`HMProof`、`HMProof.verify` 核对特征二的三行证书，`HMBigger` 检查 $n=408,k=4,s=3$ 只有后一步达到门槛的情形。这三篇的外代数结论为纸面证明。

## 12 月 29 日　把缺行恢复写为 Lean 定理

* 先选一行，再按未覆盖的内部点每组至多 $a$ 点依次补行。可以随已用的外部点改变内部选择。有关定理和文件的对应见[形式化范围](../assets/PARTITION-CUT-NEAR-BLOCK.md#形式化到哪一步)。只数固定大小的行即可强制原始混合族整体在同一个候选内，超过门槛时核心还可由频数唯一识别。以前各候选只需计其边界，先前文档和运行中的整块费用仍是有效的较松上界。
*  合并 73 个模块，267479 字节，SHA256 为 `A2A80A623C0B56BD4463B40E116853BE7C1E1BF6AEE6CDDBD73010152142C03D`，编译、内核重放、566 个声明的公理检查通过。末端含 `Reserve.unique`、`last_exact`、`Setup.near` 和 `last_unique`。
* 程序的 `direct` 是指定点公式，`inner` 另允许用交叉并集定理，`outer` 另用不交图谱。公式 (1) 的第二个简化条件从 $p\le(s-3)r$ 放宽到 $p\le(s-2)r$。在覆盖外只需一行负责第一个指定点，第二点已在原覆盖中。`NearTests2.json` 在上次数据之外另核对 22007 个接近缺行上限的内部族，323586 次指定两点分到不同行，147 组不同次数的加权求和。`NearLarger2.json` 的 $n=10^6,q=13,s=4,k=5$ 非平凡上界为 $2\,000\,150\,999\,811$，`NearDemo2.json` 的 $n=1000,q=8,s=3,k=4$ 上界为 $14995$。

## 12 月 29 日　保留无小覆盖，恢复完整方向和非平凡匹配的线性范围

没有选择或提交某个冻结题目。

* [任意域的两行分类](../assets/PARTITION-CUT-PAIR-CLASSIFICATION.md)在 $k\ge4$ 时用坐标模型的一次方向传回二次倍数，在 $k=3$ 时用四维投影及相邻商空间。不同特征的两种取等模型和中间维数在正文区分。接入原先的多行秩检验后， 的 `HMTests2.json` 中有 2959 个逐层数值检查，2167 个通过该充分条件。
* [一次方程和真实的非坐标例](../assets/PARTITION-CUT-TANGENT.md)把整行禁令的一组同指标增量改动精确实现。 的 `TanTest1.json` 有 160 个随机测试，种子 2026122908，直接核查 266 次轨道切空间秩增加及 225 个附加解。`TanEarly1.py` 另检查到 $n=13,k=6$。正文交代环面图的文献背景，图上顶点的含义不同。
* [没有公共小覆盖的转移](../assets/PARTITION-CUT-COVER-TRANSFER.md)适用于多色、不同次数和符合总损失条件的逐位置收缩。 的 `CovTests1.json` 穷举 2825 个四维二元空间的二次子空间，各测两种长度。2311 个组合不满足禁令，余下产生 867 个坐标证书、2472 个覆盖证书。443 个确实无小覆盖的输入均有坐标解。另测 60 组换基与混合输入、16 项拒绝，种子 2026122908。`CovExample1.json`、`CovVerify1.json` 为默认输入的构造及核验。
* [完整逆像恢复与统一门槛](../assets/PARTITION-CUT-FULL-LIFT.md)给损失上界、精确的全保留判据、门槛前一维的反例和损失无界构造。 的 `LiftXTests2.json` 包含 64 个族、43 次并集图、142 次显式矩阵、9 次换基、14 个实际反例、269 组偶圈参数和 12 项拒绝，种子 2026122909。`LiftXDirect1.py` 检查 5、7、8、9、10 维的例子。20 维五元集反例实际补成 5384 条边且没有三匹配，过指定点的 3624 条，余下 9868 条不过该点的缺边逐项验证。`LiftCoverTanCli1.py` 最后误把总维数当下一次可用的商维数被拒绝。`LiftCoverTanCli2.py` 改用满足条件的特征二六维输入，`TanCli2`、`TanCliCheck2`、`TanCliTriangle2`、`LiftCli2`、`LiftCliCheck2`、`LiftCliReal2`、`LiftCliSharp2`、`LiftCliMatrix2`、`CovCliCheck2` 各 JSON 输出及相应证书均通过。
* [线性范围与取等](../assets/PARTITION-CUT-SHIFTED-MATCHING.md)在一次较低次数的族上调用 P1020，用嵌套不交样本命中数的二阶矩、六条外部行的分组与有理端点完成 $n\ge(16(s-1)/9+12)k$ 的估计。原论文 [Frankl 和 Kupavskii 定理 3](https://arxiv.org/pdf/1607.06126#page=4)已给出主系数 $2+o(1)$ 的集合上界。外幂部分接上上述转移与两类恢复。二次外幂则由图论处理所有 $n\ge2s$。图与整块分支接入后，`HMTests3.json` 有 2915 个旧秩门槛步骤，其中 1034 个通过该条件，其余步骤的失败不等于综合算法失败。
* [逐项样本和平均](../assets/PARTITION-CUT-MATCHING-SAMPLES.md)的  对应 `SamplesTests1.json`，种子 2026122910。1280374 个样本计数、63964 次删点恢复、229720 个具体集合、168 组分组容斥、120 组平均下界、14534 项标量端点、966 组参数，另逐个试了 20244 个高度。遍历六点图的 32768 种可能，2803 张符合约束，最大者 6 张。26 个模型与 72 个损坏证书测试通过。`SampEarly1.py` 只用于定位候选，`SampStats1.py` 直接检查选定参数。`NewHmCli1.py` 逐个运行 `matching_samples.py 1027 6 101`、`exterior_matching.py bounds n 6 101 --compact` 的 $n=1026,1027,1139$ 以及 $n=7,8,9$ 的二次三行界，还核验了整块和完整逆像的命令行证书。输出分别见 `SampCert1027`、`SampHM*`、`SampGraph*`、`HMBlock*`、`HMInv*`。

## 非平凡匹配的交替层及数值判据

本段为 12 月 29 日收尾记录。本次没有向研究台报题或提交证明。

**来源与查重。** `LiftMatchSurvey1.py`、`LiftMatchSurvey1.log` 和 `LiftSummary1.log` 复用 `survey-support/source-86efa1c.tar.gz`。本地检索 5905 份文本共 51220160 字节，两个关键词命中未给出这里的结论。官方快照 204316 份文本共 5662624884 字节，167164 个入口与核验记录的散列相同，733 个有差异。定向检索命中 132 份，包含 P1020 的 122 份源码。以下使用[固定版本](https://github.com/CGandGameEngineLearner/goldbach-proofs/blob/86efa1c3606dc86a8b8dbd7b0a41b50cf8cb8d43/lean/Conjectures/Erdos/P1020.lean)内部的弦不等式和链接界。二元层原有的全局定理、普通匹配结果、同时移动等已有方法已在相应文档注明。检索有范围限制，尚不能确认国际优先权。

| 结果及复核入口 | 本机证据与边界 |
|---|---|
| [随机分块](../assets/PARTITION-CUT-RANDOM-BLOCKS.md)、[共同度与匹配计数](../assets/PARTITION-CUT-MATCHING-MOMENTS.md)、[高点度覆盖](../assets/PARTITION-CUT-DEGREE-COVER.md) |  得 `MomentChecks1.json`。7294 组数组、66624 张图、315 组加权、650 个宽度、12 项拒绝。 合并 25 个模块，重放和 171 个声明的公理检查通过。 |
| [从两层递推到所有维数](../assets/PARTITION-CUT-TWO-LAYERS.md)、[截断与匹配证书](../assets/PARTITION-CUT-MATCHING-CORE.md)、[显式尾段](../assets/PARTITION-CUT-MISSING-STAR.md)、[大底集](../assets/PARTITION-CUT-MATCHING-TRANSITION.md) | `check_matching_core.py` 的 `CoreCheck1.json` 有 21760 个左移族、9366 个可行族、206632 次成员检查、24725 次编号检查、19 个拒绝例。`check_matching_transition.py` 的 `TailCheck1.json` 核对 4340 组参数、364 个有理比较及 117 项破损输入。大底集的另一个证明使用近期预印本。 |
| [三元全参数](../assets/PARTITION-CUT-TRIPLES.md)、[四元及五元的小参数](../assets/PARTITION-CUT-SHORT-LAYERS.md) | 生成和重放命令见两篇正文。`CoreTriplesA` 对应 `TripleAll1.jsonl`、`TripleReplay1.jsonl` 和 `TripleProofArith1.log`，49 份、4915 节点、2411 个匹配见证。`FourFullReplayB1.jsonl` 中 39 份、111761 节点、55416 个匹配见证，另有 `FourAll1` 和 `FourAll2`。`FiveRepB.jsonl` 中 9 份、213715 节点、105935 个匹配见证，五元这一组只覆盖禁止匹配大小 3 至 5。汇总见 `ShortSumm1.log`。 |

| [二元层](../assets/PARTITION-CUT-FULL-PAIRS.md)、[四元二次交点](../assets/PARTITION-CUT-RESILIENT.md)、[线性范围内的精确分类](../assets/PARTITION-CUT-RESILIENT-SHARP.md) |  见 `ResilientCheck1.json`。3312 组大小、5007 个交点、42 个显式族、34930 个小族，其中 9084 个耐删。18176 份分块、9011 个逐点集检查、14 项拒绝。四元反例针对 [Frankl 定理 4.2 后的改进建议](https://www.renyi.hu/~pfrankl/2016-5.pdf#page=16)，不影响原定理。 |

**Lean 范围。** 较早的 `20261228-partition-audit17` 核验 1489 个声明。上面与前文记录的匹配、并集等分组复核有重叠，不将计数相加。新增的极值分类仍是组合论证，有限部分由独立程序核验证书。未对收尾版本重新进行全包内核重放。研究台已有普通匹配的核验不替代新结果的证明。

外部依赖验证脚本固定源码散列、编译器、参数和 Mathlib。初次 `StationBuild1.log` 的收尾记录为 67 个模块。2026-12-30 从实际断点续跑，固定版本 P1020 的 **122 个模块和 8 个本地模块均已完成编译及内核重放**，包括完整对接入口。本机复核不代表研究台裁决。

对入口运行 `leanchecker -v Conjectures.Erdos.P1020` 时两次返回 3221225477。检查 Lean 4.36.0 的 `LeanChecker.lean` 发现它把入口当作前缀，额外为已单独重放的子模块创建任务。改用单模块入口调用同版本 `LeanChecker` 的 `replayFromImports`，并检查成功标记。之前的失败不计入通过数，尚不能单凭退出码确认操作系统层的具体原因。 记录成功退出，`FinalStationStamps.log` 另查全部 130 份源码、编译结果及散列。断点见  和同目录各模块 `.ok`。

**未采用的计算。** `CoreSixB` 中六元的下一层触及搜索上限。这些输出没有进入极值判定程序或证明。看到未完成的分支不能推断参数有反例。已核验的命令、参数和日志按上表保留。
