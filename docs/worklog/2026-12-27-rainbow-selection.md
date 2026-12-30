# 不共点选择、整数差分与多组目标的核验

整理　**Le Cao**　·　[首页](../../README.md) · [总索引](../README.md) · [推导、计算与复核记录](README.md)

*阶段记录。结论以当时的输入、参数和核验范围为限。*

2026-12-27 · [方法和边界](../assets/RAINBOW-SELECTION.md) · [代数推导](../assets/RAINBOW-ALGEBRA.md) · [公共根篇](../assets/RAINBOW-FIBERS.md) · [在线选择](../assets/RAINBOW-RESERVES.md) · [所有文件与定理入口](2026-12-27-rainbow-files.md) · 本地复核脚本

本轮要找本地与研究台上未见的整类方法。对照公开题和已核验模块，提取一般数学工具，在本地独立证明和验证。初次研究未对外提交。随后获授权发布三题，证明与计分见 §12。本文列举的数学成果按公开可查范围判断，没有作外部文献优先权判断，也无法覆盖私人研究或尚未公开的证明。

## 1　对照范围

本地起始提交为 原版本。参与说明站点直接读取遇到 HTTP 406，改读官方仓库。已运行一次 ，当时该题库返回总数 1,807。 返回 134 项。跨题库用 ，两批 13 和 20 个查询逐一确认没有未取完的分页，共 161 道不同题面。

- 第一批为 `rainbow`、`gap-marriage`、`nested matching`、`monotone matching`、`disjoint pairs`、`affine pairs`、`combinatorial nullstellensatz`、`confluent vandermonde`、`mixed vandermonde`、彩虹匹配、不共端点、配对表、积和式。
- 第二批为 `forbidden differences`、`forbidden difference`、`balanced odd cycle`、`kernel perfect`、`gain graph`、`correspondence coloring`、`list coloring`、`list colouring`、有向奇圈、禁差、不交平移、差约束、`reciprocal polynomial`、`permanent perturbation`、`rook polynomial`、`disjoint translates`、`pairwise disjoint translates`、`rainbow gap`、`gap marriage`、`potential assignment`。

取 [官方仓库固定版本](https://github.com/CGandGameEngineLearner/goldbach-proofs/tree/424f405a821aeaa6ee7f1965aa65be64baa36949) 与 [研究台已核验模块清单](https://www.goldbach.tech/verified-imports.json) 分开比对。清单是会更新的链接。日志目录  内 `verified.json` 是 11:39 UTC 的本地快照，SHA-256 为 `3e5ffda2a1c0f11bb240d50ed3de3251c509833724eef8782f58b06da7312d17`。固定版本 原版本 的 `official.tar.gz` 为 1,355,500,455 字节，SHA-256 为 `b499851d90846657f4dccc18041a3c2587e43fce49eb0fabf76396e41ea3aae6`。原始题面在 `query-*.json` 和 `extra/query-*.json`，关键词在相应的 `queries.txt`。15 份近邻的独立摘要核验在 `sources.log`。

scan.py 按扩展名筛文字，另对两个二元集合的不交声明去空白匹配，保留机器命中供查读。`extended/` 轮本地读到 4,509 份文本，命中 45 份。固定版读到 191,437 份文本，其中 190,559 份 Lean，合计 5,026,754,721 字节。机器命中 2,193 份，其中 72 份出现二点对二点的不交写法，65 份含彩虹关键词，67 份含 Pfaffian，26 份含核或相关冲突图关键词。标签会重复。按模块名和源码 SHA-256，清单中 156,398 个模块有 154,324 份完全相符。余下 720 份同名但摘要不同，1,354 份缺文件，旧 `origin/main` 的补查也未匹配。因而结论只到**在已查范围未见同等通用结论**。关键词可能漏掉不同表述，候选数不代表人工精读篇数。

### 近邻与增量

| 可查的原材料 | 本轮的区别 |
| --- | --- |
| 本地[两种和值的匹配插值](../assets/MATCHING-INTERPOLATION.md)、[定长抗删除](../assets/ROBUST-EVEN-SUMS.md)、[一般分组](../RESEARCH-TARGETS.md) | 任意多张独立删过的表、任意多组偶数大小同时选择，一维统一区间和二维格多边形 |
| [XH09](https://github.com/CGandGameEngineLearner/goldbach-proofs/blob/424f405a821aeaa6ee7f1965aa65be64baa36949/lean/Conjectures/Goldbach/ExplorepHRainbowGapMarriage.lean) 与 [近素数打包的逐行引理](https://github.com/CGandGameEngineLearner/goldbach-proofs/blob/424f405a821aeaa6ee7f1965aa65be64baa36949/lean/Conjectures/Goldbach/RainbowNearPrimeCapacityPacking.lean#L1365) | 起点从 $4h-3$ 降至 $2h-1$，无序和值对从 $2h-1$ 降至 $h$，可混合、有指定冲突图 |
| [HPZ59s](https://github.com/CGandGameEngineLearner/goldbach-proofs/blob/424f405a821aeaa6ee7f1965aa65be64baa36949/lean/Conjectures/Goldbach/Hpz59sRainbow.lean#L344) | 总量 $2s(s-1)+s\max(4,2k)$ 改为逐间距 $2s$，合计 $2sk$，含尖锐反例 |
| [列表边染色核引理](https://github.com/CGandGameEngineLearner/goldbach-proofs/blob/424f405a821aeaa6ee7f1965aa65be64baa36949/lean/Conjectures/ListEdgeColouring/KernelPerfectListLemma.lean#L16) | 从同色冲突拓展到单值冲突，给禁差分配承担端、势与紧边，逐层构造核 |
| [组合零点定理的模素数接口](https://github.com/CGandGameEngineLearner/goldbach-proofs/blob/424f405a821aeaa6ee7f1965aa65be64baa36949/lean/Conjectures/Goldbach/Alon1999CombinatorialNullstellensatz.lean)、[多重图的 Vandermonde 恒等式](https://github.com/CGandGameEngineLearner/goldbach-proofs/blob/424f405a821aeaa6ee7f1965aa65be64baa36949/lean/Conjectures/ListEdgeColouring/MultigraphVandermondeScheimIdentity.lean) | 用互补次数平方和使局部证书可乘，允许不同的低次扰动 |
| [行列式积分](https://github.com/CGandGameEngineLearner/goldbach-proofs/blob/424f405a821aeaa6ee7f1965aa65be64baa36949/lean/Conjectures/Goldbach/HeineAndreiefVandermondeDet.lean)、[二元匹配中的 Pfaffian](https://github.com/CGandGameEngineLearner/goldbach-proofs/blob/424f405a821aeaa6ee7f1965aa65be64baa36949/lean/Conjectures/ArxivProblems/BinaryMatching/Pfaffian.lean) | 用各表独立的反对称矩，压为积和式，再用差分同余证明混合斜率判据 |

这些对照帮助定位问题和可转用的结构。本轮 Lean 证明直接基于 Mathlib 和本轮模块，未把对照文件当作新证明的依赖。同期其他研究转来的[配额锁定](../assets/OPENAI-FOUR-LINES.md)、[实数交错列判据](../assets/OPENAI-VARIATION.md)和[共同奇周期的跳幂结论](../assets/OPENAI-MARKED.md)归原笔记。这里沿用第一份的素数例作低于门槛的测试，沿用第二份的 `slope_sign` 作补充判断。

## 2　程序入口与输入约定

可选的逐资源线性规划搜索还需要 SciPy，复核已生成的有理数证书无需 SciPy。

**多表选择。** solve.py 用零起始的行号。若有 `edges` 就只在这些行之间禁止共用端点，省略则行行冲突。`blocked` 列出一律禁用的端点。默认在有理数上计算，分数写成字符串。`prime` 可指定不超过 2,147,483,647 的素数，端点按该模数归并，分母不可为零。候选对内必须是两个不同端点，相同的无序对自动去重。`sum`、`gap`、`affine` 和 `shape` 均搭配 `starts`，分别表示 $(t,q-t)$、$(t,t+d)$、$(t,ct+b)$ 与 $t+A$。其中 `affine` 写成 `["-5/3",7]` 这样的斜率截距数组。`shape` 仅在有理数上使用。无参数公式可用 `{"pairs":[[1,4],[2,5]]}`。

第三例是另一个入口，每个三元组 `[i,j,d]` 禁止 $x_i-x_j=d$，仅支持有理数。flow.py 给出承担端和势。默认先考虑全部记录，再尝试去掉在给定列表上永远不碰撞的记录。逐条最短增广路适用于中小图。$m$ 条记录、$n$ 行的朴素实现至多用 $O(nm^2+nm)$ 次松弛。容量不足的子图仅反驳这一种证书。

coefficients.py 负责斜率判别、二点矩消元与非零证人恢复。一般斜率直接展开限至 16 行。`--moments` 适用于至多 9 行的完全冲突二点表。`--nodes` 默认 100000，设为零可禁用回溯。节点限制只管回溯，不限制代数计算。输出状态按下表解释。

| 状态 | 含义 |
| --- | --- |
| `solved` | 找到证人且从输入表复核通过 |
| `partial` | 单调扫描给出部分证人与落选行的 `[行号,原行长,上界]` |
| `guaranteed` | 充分条件成立，但本次没有构造完整证人 |
| `unknown` | 搜索预算耗尽且没有存在证书 |
| `infeasible` | 有空行、完整搜索已穷尽，或全外积在连续幂次下为零 |

`--verify` 接受实际证人，也会对 `guaranteed` 从输入重算充分条件。若有二点矩权重还会重算低阶消去和积和式或加权行列式。它不对求解器给出的每一项诊断、搜索节点数或无解结论作证明。

**多组同时凑和。** targets.py 使用从 1 起算的整数区间或网格。长度、目标与点坐标都用数组，一维时仍用 `[x]`。每组 `size` 为正偶数。`erasures` 是保证抵抗的删除数，默认取 `deleted` 去重后的大小。构造返回针对给定删点集的一个证人。`outside` 只表示超出这份充分条件。

本例有 6 对请求，取抗删阈值 8。只用了 3 个矩形，凸包有 10 个顶点。前三组实际选点分别为 $(1,3),(3,5),(1,4),(5,7)$，$(1,2),(6,5)$ 和 $(1,5),(3,2),(4,1),(6,6),(4,4),(6,3)$。

## 3　完整复核

复用本机已经构建的 ，也可用 `-MathlibLake` 指定对应版本的 `.lake`。单线程逐模块编译与重放。复算时请换新编号，脚本拒绝覆盖现有日志和构建。

第一个完整检查点  记录 2026-12-27 13:41:51 UTC。构建位于 。18 份模块逐个以 `-j1 -DautoImplicit=false -DrelaxedAutoImplicit=false --tstack=131072 -DmaxHeartbeats=1800000 -DwarningAsError=true` 通过编译，再各运行一次 `leanchecker -v 模块名`。`Audit.lean` 对 203 项显式公开声明逐一 `#print axioms`，仅允许 `propext`、`Classical.choice`、`Quot.sound`。没有使用线上裁决。

`-LeanOnly` 单独核验 Lean。`-PythonOnly` 只跑程序。默认不带 `-PrimeCases`、`-IntervalCount` 时略过大样例与连续区间。可单独运行 ，或加 `--parts mixed residual flow` 选子集。check.py 在首次完整运行的 `checks.log` 中留下以下结果。

| 独立检查 | 实际结果 |
| --- | --- |
| 从 8 个端点生成 36 张达到门槛的表，带重复取三张 | 8,436 种多重集逐一直接穷举有解。两种扫描分别完成 4,153 和 4,200 种。余下 83 种关闭回溯，由矩证书和 Pfaffian 全部恢复 |
| 单调行的局部损失、间距残余 | 10,311 次行对候选检查。8 点与 7 个正间距的全部 32,768 种子集组合，选满 2,280 组，其余均符合逐色界 |
| 核、容量与最优定向 | 四点无自环有向图全部 4,096 种。4,000 组小定向与全部方向穷举对照，2,350 组整张紧图通过，5 组由实际层通过，1,645 组有容量亏缺 |
| 代数恒等式 | 35 种两类列积和式与直接展开、互补多项式系数和模素数值一致。45 组有理斜率、135 组整数扰动核对赋值或同余 |
| 权重与恢复 | 175 个加权和直接展开，95 个非零者逐一恢复，75 个小表对照完整权重空间，另测 6 组非线性表 |
| 通用选择 | 900 个随机输入对照穷举，612 有解、288 无解。既有 10 素数配额样例核实 6 个解 |
| 抗删与网格 | 10,879 个一维检查、23,900 个二维目标归属与直接动态规划对照，固定网格 861 种删两点方式，另测 $10^{30}\times10^{40}$ 网格 |

开发中首轮定向测试因随机表去重后容量缩小，错误地访问缺失的 `odd_free` 字段。改为生成足额不同候选。第二轮斜率测试把先命中整除判据的例子当成交错判据，改用 $(4,-2)$。临时公理探针 `pp.width` 选项在此版本无效，正式脚本按实际输出逐项解析。上述检查均经修正后重跑。程序还验证了伪造端点、矩值、残余计数以及若干失效边界。

## 4　两道素数题的有限证人

[GN43](https://www.goldbach.tech/?lang=zh&lemma=L-goldbach-gn43-rainbow-separated-calipers) 要求所有不小于 262,144 的偶数 $N$，行数 $h=\lfloor\log_2 N\rfloor^2$。[XH12](https://www.goldbach.tech/?lang=zh&lemma=L-goldbach-explorep-h-square-root-rainbow) 要求充分大的偶数，$h=\lfloor\sqrt N\rfloor$。两者都取 $G=\{x>3:2x<N,\ x,N-x\text{ 都是素数}\}$，第 $j$ 行取 $x,x+6j\in G$，全部端点互异。题面 SHA-256 依次为 `2bc47402a6a57e3a873537888beecb74af0d3e0e56d5605531eb2a0c9f2fdbb4`、`6ec3291bb696ccdbd7e8c1d5017bb2994da5668649910d1fc607939d78cc4024`，查询时均为公开未决状态。

prime_cases.py 用素数筛构造点集，详细样例按位交和直接逐个起点两种方法交叉核对行长。用递增扫描，必要时固定一个漏选行的候选，穷尽被挤出的至多两行在空闲点上的直接补位。复核不使用构造时的筛表和候选表，按行重算两端、范围、互异性和素数试除。两类题各自在自身的选择中要求互异。

| $N$ | $\lvert G\rvert$ | GN43 行数 / 最短表 | XH12 行数 / 最短表 | 按表示数可保证的最大前缀，旧 / 新 |
| ---: | ---: | ---: | ---: | ---: |
| 262,144 | 1,314 | 324 / 25 | 512 / 21 | 8 / 16 |
| 1,048,576 | 4,238 | 400 / 71 | 1,024 / 65 | 22 / 38 |
| 25,165,824 | 129,941 | 576 / 1,557 | 5,016 / 1,514 | 392 / 778 |

前缀在本次计算的行范围内求最大 $r$ 使前 $r$ 行最小值至少为 $4r-3$ 或 $2r-1$。第三例 GN43 的瓶颈是第 538 行，共 1,557 个起点，介于旧门槛 2,301 和新门槛 1,151 之间。六组实际证人全部生成且独立复核通过。三例日志 `prime.jsonl` 的 SHA-256 为 `ac1feba54a1dd38e9b7c1d13243d15d347748def53663e17c907a9a4d95a1dc2`。

另从 262,144 至 270,334 连续检查 4,096 个偶数。首次直接扫描在 262,538 的 XH12 第 386 行卡住。加入补位并在复查 197 条完整记录后续算。该例固定 $(2011,4327)$，将第 30 行起点从 4327 移到 96979，第 43 行起点从 2011 移到 90841。完整复核轮用新目录从头生成，GN43 未用换对，XH12 有 22 个 $N$ 记录了共 24 次补位。独立核对 $N$ 的完整序列、1,327,104 与 2,111,416 对证人，共 3,438,520 对。换对次数来自生成日志。`interval.jsonl` 的 SHA-256 为 `10966583555fc81cb902b1b7ff9a92139d7dfc2c9d6e1617436ac93344cce313`。

复算连续区间时去掉 `--verify`，使用新文件名。如中断，仅在每条记录都是完整 JSON 的前提下可用同一文件继续。复核器会先检查已有各项。验证指定区间时加 `--interval` 可拒绝遗漏、重排和截断。两道原题都仍缺无限范围的论证，未从有限数据推出渐近下界。

## 5　源码和筛查的复算位置

- 互补多项式与图上拼接由 ReciprocalSelection、PairedAvoidance、TranslatedAvoidance 实现。混合选择与自然数接口见 RainbowPairs、RainbowArithmetic。
- 分层、扫描与漏选界见 KernelSelection、OrderedPacking、RainbowResidual。
- 二点矩的三步见 PairMomentCompression、PairMomentSelection、PairMomentSkew。三类应用见 PairMomentAffine、PairMomentRoots、PairMomentTwoTypes。
- 赋值判据见 PermutationDifferences、PermutationAverages、PerturbedPermanent、PairMomentUnit。
- [数学资产目录](../MATH-ASSETS.md) 导向各篇推导和本记录。程序各文件见[入口清单](2026-12-27-rainbow-files.md)。临时输入、下载归档、机器命中与各轮测试日志保留在  下。若缺失归档，本地筛查仍可单独运行。

源目录只读取所列数学文本，不展开执行下载的源码。统计随并行工作区变化，本地轮次应以各自日志为准。

## 6　第二轮扩展与整套重跑

对照同一研究台归档，加入公共根、加权最高项、二次根对、结式和拟阵交等词。`fibers/desk-stats.json` 的文本总数、字节数与清单对应数同 §1，机器命中 2,698 份，其中公共根 137、结式或 Sylvester 加网格背景 448、加权极大单项式 2、拟阵或平衡圈关键词 2。后两份平衡圈记录分别命中说明文字和相邻标识符。`local-final/local-stats.json` 为另一次本地扫描，排除本轮独立模块、笔记、脚本后读到 4,563 份，机器命中 69 份。近邻包括本地 Sylvester 行列式估计以及公开 [Bézout 与 Sylvester 矩阵](https://github.com/CGandGameEngineLearner/goldbach-proofs/blob/424f405a821aeaa6ee7f1965aa65be64baa36949/lean/Conjectures/Goldbach/GreenTao2013OrdinaryLinesDiracMotzkin/BezoutSylvester.lean)和[结式张成](https://github.com/CGandGameEngineLearner/goldbach-proofs/blob/424f405a821aeaa6ee7f1965aa65be64baa36949/lean/Conjectures/Erdos/Ms19ResultantSpan.lean)。本轮关心的是选取一组水平、将奇偶幂移位成互补的两个块、按组分摊最高层和防止公共根。已有的结式知识、拟阵交和外积本身均不作为新结果。

- WeightedSelection 处理逐坐标极大的单项式、加权矩阵行列式与跨域传递。EvenFiberMatrix、EvenFiberAvoidance、EvenFiberGraph 和 EvenFiberTriple 证明多项式水平选择、图上半次数预算及三元例族。frames.py 计算移位表的分配和亏缺证明，fibers.py 负责水平选择与最大公因式核验。
- PairMomentProfile 支持各表不同门槛，PairMomentParity 和 PairMomentSplit 给奇偶与正负分组。profiles.py 由 `solve.py` 调用。同期笔记[共同奇周期根对](../assets/OPENAI-MARKED.md)的例子用于交叉测试。另有[多维箱格和负担计数](../assets/OPENAI-DUAL.md)扩展原先的多组凑和与定向，归原笔记。
- check_profiles.py 和 check_fibers.py 是独立小例与回归测试。

全新编译、内核重放通过 26 个模块，逐项读取 334 个显式公开声明，仅见 §3 所列三个标准公理。§3 的既有检查结果不变，§4 两份 JSONL 从头计算并复核，摘要与原记录完全相同。

| 新检查 | 结果 |
| --- | --- |
| 表长与配对唯一性 | 152 组正负幂标和 120 组奇偶幂标，枚举可行配对均唯一。46,784 种已排序表长检查是否存在分组 |
| 等阶外积 | 350 组直接行列式展开，140 组有理斜率各用两种分组。960 组有限表比较标准矩与外积，并比较全外积与穷举，536 有解、424 无解 |
| 移位表 | 600 组逐一算所有标签割，522 组另穷举全部方阵。77 成功、523 亏缺，共增广 51 次 |
| 公共根 | 169 对半次数、115 对互素边界、39 个三元配置、660 个完整行列式、324 个二元最大公因式对照、52 个插值系数与平方和对照、300 次随机求解 |

`unequal.json` 两行分别给定 $(-3,15)$ 与 $(3,-13)$，参数表为 $\{2,3,4,5\},\{5,6\}$。无回溯的 `--profile auto` 用 $4,2$ 两个门槛，行列式总和为 $-1$，解为 $(3,4),(2,5)$。不要求外积时只得到存在性证书。`fibers.json` 使用[公共根篇 §5](../assets/RAINBOW-FIBERS.md)的三元表。无回溯时给出宽度 4，用量 $(1,2,1)$。允许搜索后访问 4 个节点得到水平 $(1,1,2)$，前两条方程确有公共根，全组三条没有公共根。两种输出都通过重新载入输入的 `--verify`。

## 7　扩展筛查与相邻工作

用 §1 的同一版 CLI 继续按 `v3 tasks --status all -q 关键词 --limit 50 --offset 偏移 --json` 检索。跨题库各组保存在  下。逐项核对每个查询的所有页合计行数等于返回的 `total`，再按完整任务 ID 去重。各组内可能重复命中同一道题。

| 子目录 | 查询数 | 组内不同题面 | 首次出现的题面 |
| --- | ---: | ---: | ---: |
| 根目录 | 13 | 127 | 127 |
| `extra` | 20 | 34 | 34 |
| `rows` | 25 | 107 | 103 |
| `sums` | 17 | 52 | 50 |
| `lift` | 25 | 40 | 36 |
| `relative` | 23 | 30 | 30 |
| `patterns` | 26 | 196 | 195 |
| `menu` | 25 | 30 | 28 |
| `reserve` | 26 | 5 | 4 |
| `windows` | 23 | 23 | 22 |
| `orbits` | 30 | 44 | 42 |
| `intervals` | 27 | 44 | 41 |
| 共计 | 280 | — | 712 |

前九批共 200 次、607 道题面。后续补查 80 次，新增 105 道题面。`reserve` 和 `intervals` 都查过“区间匹配”，故实际使用 279 个不同检索词。

<details>
<summary>后十组实际查询词，前两组见 §1</summary>

- `rows`　disjoint roots、disjoint root、disjoint fiber、disjoint fibre、fiber packing、polynomial fibers、polynomial fibres、common root、polynomial level、avoiding roots、resultant、binomial product、list packing、weighted orientation、Alon-Tarsi、integer circulation、polynomial matching、matroid intersection、root avoidance、monomial selection、多项式水平、公共根、根集不交、拟阵交、最小公倍数分层。
- `sums`　restricted sumset、restricted sum set、restricted sums、restricted addition、restricted set of sums、Dias da Silva、Erdos-Heilbronn、Erdős-Heilbronn、Dyson conjecture、Vandermonde power、power of the Vandermonde、Morris identity、Cauchy-Davenport、限制和集、受限和集、限制加法、戴森恒等式。
- `lift`　falling factorial、descending factorial、falling factorials、graph polynomial、list chromatic sum、sum coloring、sum colouring、chromatic sum、coloring sumset、colouring sumset、restricted sums on graphs、polynomial method on graphs、graph Alon-Tarsi、treewidth、vertex elimination、graph subdivision、sum of list colors、sum of list colours、sumset on graphs、下降阶乘、图多项式、染色和、树宽、列表染色和、沿边禁差。
- `relative`　relative differences、relative displacement、distinct patterns、translation classes、up to translation、chordal graph、chordal graphs、simplicial vertex、perfect elimination、chromatic polynomial、truncated polynomial ring、zonotopal、joint sumset、joint image、relative sumset、list assignments、平移类、整体平移、相对位移、弦图、完美消除序、色多项式、联立和集。
- `patterns`　e66、relative shift pattern、shift patterns、multiplicity of translates、common translate、translates of sets、overlap of translates、covering multiplicity、relative shift、entropy compression、Rosenfeld、Wanless、local lemma、Lovász local lemma、Hunter bound、spanning tree bound、event union、avoiding patterns、overlap bound、平移集、平移模式、熵压缩、局部引理、共同位移、多重覆盖、相交模式。
- `menu`　capacitated coloring、capacitated colouring、capacitated packing、maximum congestion、bounded congestion、bounded load、bounded occurrence、packing integer program、packing with capacities、packing constraints、capacity constraints、hypergraph transversal、independent transversal、rainbow hypergraph、rainbow b-matching、covering multiplicities、forbidden configuration、survivor count、menu survival、greedy potential、资源容量、多重占用、表内频率、候选集合、出现次数上界。
- `reserve`　online matching、online list、online selection、online assignment、robust matching、robust transversal、extendable matching、matching extension、extend every、greedy matching、matching deficiency、hall deficiency、matching preclusion、transversal matroid、matroid union、interval matching、nested menus、prefix matching、adversarial deletion、four-lane、前缀匹配、在线匹配、抗删匹配、匹配扩张、区间匹配、匹配亏缺。
- `windows`　sliding windows、sliding window matching、interval transversal、interval transversals、interval bigraph、interval assignment、interval representatives、interval scheduling、window matching、matching in intervals、interval list、interval families、interval deletion、online intervals、adversarial erasure、equal length intervals、滑动窗口、区间横截、区间代表、区间调度、等长窗口、等长区间、窗口匹配。
- `orbits`　transversal of translates、disjoint representatives、distinct representatives、representative system、system of representatives、coset representatives、rainbow transversal、rainbow transversals、multiple transversal、disjoint transversals、multiple representatives、translated sets、orbit representatives、transversal packing、Hall's condition、Hall condition、fractional matching、bipartite rounding、list transversal、equitable list coloring、平移代表、互异代表、不同代表、代表系、横截集、轨道代表、平移族、彩虹横截、分数匹配、多重横截。
- `intervals`　interval stabbing、interval hitting、interval cover、interval packing、stabbing number、hitting intervals、interval quota、interval covering、consecutive ones、consecutive-ones、totally balanced、totally unimodular、Hall robustness、robust assignment、representatives of intervals、interval marriage、bipartite intervals、multiple covering、prefix ranks、区间刺点、区间覆盖、连续一性质、全幺模、区间多重覆盖、区间匹配、前缀秩、最小击中集。

</details>

第三轮 `stage-survey/desk-stats.json` 有 3,078 份机器命中。第四轮另查取位、匹配与在线删项，`reserve-survey/desk-stats.json` 为 3,168 份。相对位置 46，模式 1，投影 81，下降阶乘与相关背景 309，受限加法 11，稀疏图 18，匹配与保留相关 104。最后一组有 94 份命中同一个 Mathlib Hall 引理名称。各类统计互有重叠。官方文本、Lean 文件和字节总数同 §1。此次把内容摘要相同但模块路径改变也纳入核对。`moved.json` 追加 9 份清单内容，涉及 `Tf010` 下两份和 `OaiSharpHigherAbc` 下七份。按内容共对应 **154,333 / 156,398**，余下 2,065 份没有匹配到。对 720 份同路径异版的换行变体复核未增加对应数，见 `rehash.json`。本地 `final-local/` 一轮读 4,639 份、命中 82 份，`reserve-survey/local-stats.json` 读 4,645 份、命中 85 份。扫描排除本轮独立模块、笔记、脚本，既有的公共索引仍可能出现内容交叉。

| 可核对的来源 | 沿用的部分及本轮增量 |
| --- | --- |
| [WordsSumset](https://github.com/CGandGameEngineLearner/goldbach-proofs/blob/424f405a821aeaa6ee7f1965aa65be64baa36949/lean/Conjectures/Cuts/Refutee5c3436d2c0458700fba9da9/WordsSumset.lean) | 同一表在禁差下的和集。新界允许两个不同表，损失由 $2d$ 改为 $2\lceil d/2\rceil$，在奇素域给全范围等号例 |
| [投影和 Hilbert 函数](https://github.com/CGandGameEngineLearner/goldbach-proofs/blob/424f405a821aeaa6ee7f1965aa65be64baa36949/lean/Conjectures/CenterManuscripts/ModelProjectionHilbertFunction.lean)、[删边缩边](https://github.com/CGandGameEngineLearner/goldbach-proofs/blob/424f405a821aeaa6ee7f1965aa65be64baa36949/lean/Conjectures/MolsTen/ChromaticPolynomialDeletionContraction.lean) | 线性空间投影或色多项式已有处理。本轮对多张有限表同时观察多种量，按类截断计数，再对带禁差的弦图求整体平移类闭式 |
| [E66](https://github.com/CGandGameEngineLearner/goldbach-proofs/blob/424f405a821aeaa6ee7f1965aa65be64baa36949/lean/Conjectures/Erdos/E66AvoidRelativeShiftPatterns.lean) | 原有相对差模式总数界。本轮改看单行预算、最大生成森林扣重、分阶段递推，并用已占用资源的费用构造实际平移 |
| [HPZ44vExtend](https://github.com/CGandGameEngineLearner/goldbach-proofs/blob/424f405a821aeaa6ee7f1965aa65be64baa36949/lean/Conjectures/Goldbach/Hpz44vExtend.lean)、[HPZ44vCharge](https://github.com/CGandGameEngineLearner/goldbach-proofs/blob/424f405a821aeaa6ee7f1965aa65be64baa36949/lean/Conjectures/Goldbach/Hpz44vCharge.lean)、[本地空位亏缺](../assets/SLOT-CUTS.md) | 逐步计数、逐资源收费和匹配亏缺均有先例。本轮对能填满旧请求的所有填法计算最坏余量，证明固定次序下最小可行前缀的完备性。动态策略另用未来用途链缩小对抗搜索 |
| [HPZ83sWorst](https://github.com/CGandGameEngineLearner/goldbach-proofs/blob/424f405a821aeaa6ee7f1965aa65be64baa36949/lean/Conjectures/Goldbach/Hpz83sWorst.lean)、[HPZ78sDeficit](https://github.com/CGandGameEngineLearner/goldbach-proofs/blob/424f405a821aeaa6ee7f1965aa65be64baa36949/lean/Conjectures/Goldbach/Hpz78sDeficit.lean) | 对照可换旧匹配的最坏改动数、两组边际下最小交数。这里选中的位置不可撤回，本行删除只在本行有效 |
| [GN11](https://www.goldbach.tech/?lang=zh&lemma=L-goldbach-gn11-four-lane-load) | 原题按组控制素数的像。通过分池、两层或两轮处理，给出一个 $n$ 下控制四组合计占用且能抗删的三种证书，见 §9 |

`WordsSumset` 源码摘要为 `eb57eb218fa33877aa81a23e3523f2d1b39aa19a77f61d51ba1fd253a55c30c5`。`E66AvoidRelativeShiftPatterns` 为 `969e0b48abdfea072b13c725973b29d8fc96f6088785b37c832f0787bbc0013b`。`Hpz44vExtend` 为 `bf75c5d400fde67524850f05a8732db9ec9e6eb29b615c1c6035e4fc6ab36f66`。这三份均与清单相符。另有同期的[稀疏多重冲突渐近界](../assets/OPENAI-CONDITIONAL.md)和转来的[数学考古](https://github.com/YueNing0327/math-archaeology/blob/main/goldbach/README.md)逐点余项思路。后者有助于核对三重覆盖的新增损失。上述来源、Hall 定理、匹配增广路、差分约束、通用插值、秩方法和已知恒等式本身均不计为这里新找出的结果。

关键词查重不等价于逻辑等价性判定。本次只在可查、已对照的范围内没有发现相同的整套判据。

## 8　第三轮的推导、输入和完整核验

- [不同次数的结式](../assets/RAINBOW-TRANSFERS.md)由 SignedBinomial、BinomialResultant、FiberResultant、FiberOrientation、FiberRounding、FiberTransfers 支持。packets.py 负责分份、定向、余量、整数割和二进标号，由 `fibers.py` 调用，check_packets.py 直接展开验证。
- [有禁差的总和](../assets/RAINBOW-TOTALS.md)对应 VandermondeStaircase、SeparatedRanks、GridPowers、EvenTotal、OddTotal、PackingTotals，DiffTotals、FiberTotals、SparseTotals、FallingTotals、FallingSubdivision、FallingLift。totals.py 先检查统一界和特殊图，eliminate.py 与 frontier.py 分别用带代价的线性基和下降阶乘短级数消元。collect.py 按分隔集只保留一部分不同的局部和及对应的回溯指针。测试见 check_totals.py。
- [观测与平移类](../assets/RAINBOW-PROJECTION.md) 的线性独立性、类内配额及算子由 ProjectionRank、ProjectionQuota、QuotaOperators 支持。两表禁差尖锐下界的主体在 TwoRestricted。project.py 实算联合秩，relative.py 检查闭式的消去条件。测试见 check_projection.py。
- [平移模式](../assets/RAINBOW-PATTERNS.md) 对应 PatternCount、ShiftPatterns、PatternForest、PatternStages。[限容量选择](../assets/RAINBOW-MENUS.md) 对应 MenuLoss、DoublePacking、MenuPotential。patterns.py 核对平移，menus.py 算逐行保留量及抗删选择，pricing.py 核对逐资源风险与价格。测试见 check_patterns.py 与 check_pricing.py。

日志与编译分别在 、。结束标记为 2026-12-27 17:16:43 UTC。沿用 §3 的版本，另有 SciPy 1.18.1 和 NumPy 2.5.3。55 份模块从头编译和内核重放通过，660 项公开声明的公理检查通过。`passed.sha256` 和 `sources.sha256` 两个文件的摘要分别为 `0797cc859aa028015df052137475d57cfe67802bec6b3e98134363e172e12625` 与 `61da966c731e1d22bdeb76781113585d2953be4cb9da1864b9b8b28a46525bf3`。§4 两个证人文件再次从头生成及独立复核，摘要与前两轮一致。

| 额外日志 | 实测范围 |
| --- | --- |
| `packet-checks.log` | 729 组三角形中 489 组取得标号、141 组取得割、99 组有异号项。4,500 次完整割与展开检查，6,279 个 Sylvester 行列式，100 个最高权插值 |
| `total-checks.log` | 1,250 组最优消去，650 组原表，1,300 次不同值收集，500 棵树，240 个插点例，1,000 行固定随机树保证 2,002 个和值 |
| `projection-checks.log` | 550 个联合秩，728 个逐层和闭式对照，无合格顺序的 357 例另试全排列。296 个等号例。在模 3、5、7 上对照 2,078,517 组两表输入，含 17,139 组同表，另有 3,512 组取等检查 |
| `pattern-checks.log` | 720 组小群，2,534 棵树，23,380 个子集，900 个菜单实例，603 例删到保留量，295 组对抗删项共检查 3,210 步势。模 1,444 的固定散点有 16,616,547 的旧模式数下界，旧门槛为 2,085,136，新解数下界有 64 位 |
| `price-checks.log` | 800 组不同容量共查 6,780 个前缀，两种直接规则分别通过 416 和 1 组。另核过线性规划的有理价格 $4/9$。该表穷举 243 种有 146 个解 |

下列命令沿用 §2 的  变量，输入由 `verify.ps1` 写入对应日志目录。第三轮所有列出的正证书和证人都已从输入重新复核。

`packet-proof` 的三条方程按 $1,3,1$ 使用名额，不回溯。`total-proof` 至少产生 5 个受限和，再避开 6、7、8、9。实际 `collection` 找到 10、11、12 三个并穷尽其余值。`relative` 给出 14 类与类内最多取二的 18 个选择。`project` 从另一路得到各层秩 $1,3,5,5,3,1$，合计 18。`patterns` 的 8 行区间例得到 13,603,234,775,040 的阶段下界，实际平移为 $0,6,\ldots,42$。`menus` 的最少保留量为 $1,10,19,28,37,46,28,4$。`prices` 的计价例见[限容量篇 §3.2](../assets/RAINBOW-MENUS.md)。

开发中分份方向的检查曾对元组调用 `copy`，现先转成列表。价格例放大四份时原先的删项冗余不足，已改用每项 18 份、每行至少保留 51 个，并重新断言计数。两处修正后通过整套检查。程序输出与数学证明应分开理解，尤其弦图维数闭式、若干系数显式值、统一容量的闭式推导和程序实现仅有纸面论证或有限测试。

## 9　第四轮的最坏余量、在线策略和四组映射

[不可撤销的逐行选择](../assets/RAINBOW-RESERVES.md) 给出两种保证的差别。ReserveCut 处理旧请求全部填满情况下的最坏余量。ReserveChain 处理多份取位、最小子表和临时删除下的计数。ReserveCover 通过未来用途的单射和等大交换证明单步胜负等价。ReserveSwitch 证明沿用途包含链移动删项和取项的两个方向。MenuOrder 则为[一般资源计价 §3.3](../assets/RAINBOW-MENUS.md)证明倒推次序的最优性，并接入 `MenuPotential.Transfer`。

### 9.1　可单独运行的短例子

reserves.py 和 online.py 用相同格式。`rows` 的每一行列举不同的整数位置，不同表可共用位置。行号从零起，`order` 给出处理顺序，默认为输入顺序。`demand` 默认 1，`loss` 默认 0，均可逐行给值。`erased` 是实际删除的**位置值**，与 `pricing.py` 中使用标签序号不同。只给 `loss` 时仍计算整个删项保证，额外返回原表上的一种出手。

- 固定子表程序默认逐行保留最短合格前缀。`--mode full` 禁止剪短，`--mode peel` 另可更换行序。`blocked` 只否定指定保证，`no_full_order` 只排除保留完整行并允许任意合法出手的行序。第一组样例的前缀方案通过，完整行没有好顺序。复核器从匹配和亏缺割两端夹住最坏余量。
- 在线程序先试走。`winning` 或 `losing` 分别表示该顺序下存在应对策略或对手能强制失败。`trace` 是可直接重放的证书。若改用多链精确搜索则标 `game`，复核重跑搜索。`--budget` 默认十万次工作计数，零表示不限制该计数。递归栈上限仍生效。`unknown` 不作数学判断。
- 第三例按保留量排成 $1,0,2$，价格为 $1/16$。`--ordered` 要求剩余资源的实际出场频率沿顺序不增，且不超过指定阈值。

check_reserves.py 使用随机种子 71273。首轮独立结果在 。480 组小表复核三种模式 1,440 次，枚举 7,932 个前缀长度向量。35 组在输入顺序下通过剪短得到保证，875 个通过的模式结果另核计数下界。三种位置、三张非空表、每张表所有可行删量共 $12^3=1728$ 组，全枚举后再做 900 组含多份需求的输入。2,628 局与从头列出所有删法和取法的博弈对照，762 局胜、1,866 局负，单次试走判出 2,411 局，217 局用多链搜索。对正向试走另重放 2,093 个完整删项历史。对比两组分池最大值 600 次、区间配额 500 次、两轮构造 450 次，其中 170 次有证，280 次未判。另对 2,320 种行序比较有理数价格，对照 300 个二项分布闭式。程序还检查篡改的匹配、亏缺割、长度、余量、出手和预算不足等情况。

### 9.2　GN11 的三个独立文件

研究台任务 `L-goldbach-gn11-four-lane-load`，题面摘要 `c768432f814b04e6aa95a01dfbc74d4bbd27c069abd631002fe7619c9aa82e48`，查询时为公开未决状态。数学内容与可删上界见[在线选择 §6](../assets/RAINBOW-RESERVES.md)。先在  完成一轮。以下为同参数复算，写入时须换新目录以保护以前的证书。

| 证书 | 生成与复核内容 | 首次运行的 SHA-256 |
| --- | --- | --- |
| `case.json` | pools.py 和 lane_cases.py，不重用素数，删前保留至少 40 个可用候选，另核验 14 对冲突 | `98eb6c9992b7500d3d30ca974c1b4e4630a17c2d6b101267451629420d7272f1` |
| `drop.json` | joint_cases.py 的两层分池，每行删 45 对，合并最多占用 2 次 | `d5e41a15e490e2d4f98a8f7c3aec50b95b5db6c28f4fbb8baf987aed0a16cb1b` |
| `keep.json` | layers.py 和 joint_cases.py 的两轮选择，每行任意保留 34 对，合并最多占用 3 次 | `f2dd31f2731ef97794dbff9026b129278ed60b4ff21194003ceb1daeb1e8db26` |

输入以筛法和有序窗口生成。复核用试除枚举父首项，独立检查每个完整像、互补与距离。第二个复核程序另用素因子试除重建全部原始窗口，共 683,128 个候选。每份 `mapping` 列出 $[p,f_0(p),f_1(p),f_2(p),f_3(p)]$，按 $p$ 递增，共 2,628 行。三份实际出手共核过 31,536 个像。第一份用每个前缀中当前最先的 39 个空位作删项。第二份用单步胜证中的低用途段作删项。第三份的主组照此进行，剩余行删掉当前最先的可用候选。复核每次实际出手是额外检查，抗任意删法的依据是逐行证书。

### 9.3　第四轮全量核验

日志与编译分别在  和 。完成标记为 2026-12-27 18:22:54 UTC。通过 60 个模块的编译和内核重放，以及 719 项显式公开声明的公理检查。`passed.sha256` 和 `sources.sha256` 的摘要分别为 `5e1d00734a148328b7ef0ed0001aa9fa8fb34af3b3ec483b16f02e3d8086bc3a`、`7e882eeac83b4eac7c9fe94859917fc3a5494d5a55200618b2d01d93e953b282`。§4 的两份文件与 §9.2 的三份文件全部重新生成、核验，摘要与此前一致。

开发时，分池权重的一处试验曾用错循环下标，已修正并复验。Lean 初稿的旧版名称、多余参数和改写目标不符已在整套核验前改好。求解器报出 `unknown` 或“未判”的个数只反映该算法的判别范围。

## 10　第五轮的滑动窗口、区间和任意平移形状

[窗口篇](../assets/RAINBOW-WINDOWS.md) 中三种保证的计量单位都是每行删后保留的位置数。等长窗口的行数为上限，允许最早失败的子族短于这个上限。

- IntervalReserve 与 IntervalHall 给出同时最小的各前缀和多份请求的抗删充要条件。WindowGrowth、WindowSpread、WindowHorizon 将最坏等长子族化为三个线性不等式。
- WindowTrace、WindowGame 和 WindowDelay 从自动取最靠左的空位，推到最早失败行。WindowReserve、WindowHistory、WindowSharp 处理任意旧选择的逐行门槛及不限制行数时的反例。
- SlotWeights 的行内类别与虚位匹配、OrbitQuota 的最大若干类保证和 OrbitSharp 的周期性坏例适用于带孔形状。整数商余换坐标与有限群说明是纸面推导。静态算法加速、在线跳步及 $s<k$ 时任意历史门槛的必要性也见正文标注。
- windows.py 接受正整数 `width,step,take,rows`。`static` 是预知删表时的最小保留量，`any_history` 是之前任意合法选择都可继续时的最小保留量，`unbounded` 是不限制行数的最小保留量。某个保留量为 `null` 表示相应保证即使满表也达不到。可加 `--online` 计算对手逐行删项时的最小保留量。此处 `failure_at` 从 1 计，若为 `null` 表示给定保留量能一直应对。若 `keep` 为空则单列满表最早失败行。在线计算默认每次递推的段数预算为一百万，`--limit 0` 解除此限。
- intervals.py 接受 `intervals`，每项为 `[左端,右端,删项上限]`，左闭右开。`blocks` 是可同时满足各行最低保留数的最小点集，用不交半开段表示。`forcing` 按零起行号给出强迫下界的子族。
- shapes.py 要求 `shape`、`starts` 分别为互异整数的两个数组，`step` 为正，`take` 介于 1 和非空余数类数之间。第 $i$ 行平移量为 `step * starts[i]`。可选的 `erased` 逐行列出实际删掉的**平移后位置值**。普通模式在这个实际输入上找分配或给出不足割。`--obstruction` 对相同原形返回另一个少保留一项会失败的输入的压缩参数，不判定 `starts` 给出的那一组。普通验算只核证人或割。反例参数和窗口命令的验算会重算公式。

### 10.1　独立命令

沿用 §2 的环境、 和 。

第一例的三个保留量依次为 24、29、30。第二例最小点集有 9 个点，行 1、2、3 强迫至少 $15-6=9$ 个。最后一例原形各类大小为 $2,4,2,3$，单行保留量至少 7 时能取 2 个不同类别的位置。压缩坏例给出 50 个平移，每行留 6 个，理论总位置至多 99 个，按输入次序展开得到 95 个。需求为 100。

### 10.2　逐项核验

首轮两个脚本的日志为 、`check_windows-1.log`。两者按声明的固定种子运行。

| 脚本 | 检查内容 |
| --- | --- |
| check_shapes.py | 种子 314159。三行小原形全枚举 37,664 组，15,827 组有解，21,837 组给出不足割。达到统一门槛的 4,273 组全部可行。另有 1,323 组未达到统一门槛而通过加权检验。核查 1,399 个周期性反例、500 个较大分配、12,000 个前缀最小值和 500 个大坐标证书。五行分离例的 7,776 套预先删表均有解，穷举临时删项博弈则必败 |
| check_windows.py | 种子 271828。216 组行数和参数下，枚举含步长变化的 3,360 组小例，分别检查预先删表、动态博弈和任意历史。与逐位试走比较 30,328 次，其中 21,819 次得到有限最早失败行，8,509 次判可无限应对并试到 $q^2+1$ 行。10,000 组带符号取整和，6,000 组对照完整 $d,j$ 枚举，900 份反例用独立的非等长算法复核并集 |

另测 $q=10^{18}+19,\ s=10^9+7,\ k=999999937,\ n=10^{18}$。静态保留量为 999999929000000658，少一项时最早失败规模为 999999999000000030。只在这个大例上计算静态和任意历史门槛，没有实际生成 $10^{18}$ 行。测试另涵盖重复位移、超出原表的删除、同类重复、伪造割、错误门槛和预算耗尽的拒绝分支。窗口反向条件显式要求每行正需求。

### 11.1　相邻工作

补查的查询词和题数并入 §7。初版固定源码的 `shape-survey/` 机器命中 3,269 份，加入区间配额、选择与抗删关键词后，`final-survey/` 机器命中 3,336 份，其中 23 份窗口、94 份轨道或代表系、77 份区间相关。原始文本及字节数、清单对应数同 §7。本地这一轮读到 4,686 份文本，命中 143 份。命中数包含综述、重合词和与目标不同的同名概念。

| 已核对的工作 | 与本轮的关系 |
| --- | --- |
| 本地[最优检查点](../assets/OPTIMAL-CHECKPOINTS.md)、[空位亏缺](../assets/SLOT-CUTS.md) | 沿用前缀包围与空位计数。本轮对全部合法删法求逐前缀最小并集，再区分预知删表、对手临时删和任意历史 |
| 研究台 [HPZ76s 分层](https://github.com/CGandGameEngineLearner/goldbach-proofs/blob/424f405a821aeaa6ee7f1965aa65be64baa36949/lean/Conjectures/Goldbach/Hpz76sLevels.lean)、[最短改版](https://github.com/CGandGameEngineLearner/goldbach-proofs/blob/424f405a821aeaa6ee7f1965aa65be64baa36949/lean/Conjectures/Goldbach/Hpz76sDistance.lean)、[HPZ84a 区间均分](https://github.com/CGandGameEngineLearner/goldbach-proofs/blob/424f405a821aeaa6ee7f1965aa65be64baa36949/lean/Conjectures/Goldbach/Hpz84aMidpoint.lean) | 有符号区间和、两张表之间的修改及可行表前缀的中点。§10 对每个原区间分别删项，同时要求不同请求分得互异位置，给出固定行数下的精确最坏值 |
| 研究台[拉丁方部分横截](https://github.com/CGandGameEngineLearner/goldbach-proofs/blob/424f405a821aeaa6ee7f1965aa65be64baa36949/lean/Conjectures/MolsTen/LatinPartialTransversalAvoidance.lean)、[素数阶循环上的列表分离](https://github.com/CGandGameEngineLearner/goldbach-proofs/blob/424f405a821aeaa6ee7f1965aa65be64baa36949/lean/Conjectures/AntimagicGraphs/PrimeCycleListSeparation.lean) | 分别控制行列和符号的互异性、取值和循环线性组合的互异性。带孔形状中每行要取若干类别，且可独立删项，用最大的若干类求精确统一保留量 |

表中五份公开 Lean 文件的原始字节均与首版研究台清单对应。这里的新增结果指所列的具体命题、改进和构造。既有的 Hall 定理、区间贪心、前缀差与整点取整求和仍按通用基础使用。

首次对照发现每行需求超过窗口长度且步长更大时，任意出手一栏误给出一个可行值，已补上长度条件。修正后 1,125 组输入的三个门槛、最早失败规模与实际并集均和 `windows.py` 相符。另核过 736 与 320 像素显示宽度和实际行数变更。复核结果保存在 。

### 11.2　第五轮完整命令和形式化范围

在  从空目录开始，日志和证书放在 。复算请使用新编号。读入源码清单共 115 项，含一份仓库已存在的斜率测试依赖。74 个 Lean 模块全部通过严格编译与 `leanchecker` 重放，74 份编译日志均为空。逐一检查 861 项源文件显式声明，只见 `propext`、`Classical.choice`、`Quot.sound` 或无公理依赖。`passed.sha256` 的 SHA-256 为 `90f4631bd7d1eb4de2f036f135b5767c909363340b8ddfc8a72bbf8e9ebe262a`，`sources.sha256` 为 `2fe5ff036db9c5872641023713d1da027c9ebdc3a3ac9cdccd216d56a2f0e1e1`。

[逐文件清单](2026-12-27-rainbow-files.md)给每份证明标出一个具体声明。声明检查范围不含整个研究台题库、所有文中推论或可执行程序的正确性。特别是实际素数题的有限选择并不补足原题的无限范围。

第五轮于 2026-12-27 19:19:49 UTC 完成，`finished.txt` 已生成。对应 §4、§9.2 的 `prime.jsonl`、`interval.jsonl`、`case.json`、`drop.json` 和 `keep.json` 全部从头生成、独立核验，五份 SHA-256 与第四轮一致。连续样例依旧为 4,096 个偶数、3,438,520 对，XH12 中 22 个输入共用 24 次补位。§10 中三类短例与两个独立脚本均已在本轮重跑，统计相符。复核前后比对了全部 115 项输入源码。

### 11.3　更新快照

直连  未能连上 GitHub 的 443 端口。改用公开 REST 的 `commits/main` 读取[第二个固定版本](https://github.com/CGandGameEngineLearner/goldbach-proofs/tree/fad407b16b4bf75ab64e305a2370bed8cbe5ed9d)，提交时间 18:56:19 UTC。使用 `codeload.github.com` 上该提交的归档，长度 1,370,592,156 字节，SHA-256 为 `53683ae8788648f5ac8f86864d498116eed1e739c671cfb59189a6ee6827d0d3`。18:58 UTC 再运行 ，返回 136 项。保存当次 CLI 清单，SHA-256 为 `62d9039c7f87ddf32eb1997c653a188e08040a7d7832ff6f7792c17a78578e0f`，共 158,574 个模块。首版 156,398 个模块的旧键值都在其中，新增 2,176 个。

原始资料与这一步日志放在 。对两个归档中每个数学文本按路径计算原始字节摘要。只有路径与摘要同时相同才复用 `final-survey/` 的概念命中，其余重新调用 `scan.categories`。本地临时程序 `delta.py` 的 `before`、`after` 和 `combine` 三步依次建立两版索引、比对清单并汇总。独立复现第二版的完整文本筛查可用 。

第二版共扫描 193,645 份数学文本，其中 Lean 文件 192,767 份。相对第一版新增 2,208 份，改动 0 份，移去 0 份。增量概念命中 33 份，第二版合计命中 3,369 份。第二版单独与新清单按内容对上 156,507 份。两版合并后旧清单按内容对上 154,333 / 156,398，新清单对上 **156,507 / 158,574**，其余同名异版 722 份、未见同名文件 1,345 份。机器命中只用于筛候选，不能当作逐篇人工精读。在已核对的本地与研究台公开材料中未见这些相同的通用判据，不排除不同表述、未匹配版本或未公开的工作。

## 12　发布与权威核验

北京时间 2026-12-28，三项已证结果在哥德巴赫台的加性组合与堆垒数论路线公开。三份证明的最终裁决均为 **ACCEPTED**，公开题面均为 `proved`。下表时间为 2026-12-27 UTC。

| 题目 | 初始分 | 实得分 | 裁决时间 | Lean 文件数 | 本地证明提交 |
| --- | ---: | ---: | --- | ---: | --- |
| [混合和值与间距配对](https://www.goldbach.tech/?lang=zh&lemma=L-goldbach-mixed-sum-gap-packing) | 218 | 218 | 19:52:24 | 5 | 原版本 |
| [两张表的禁差和值下界](https://www.goldbach.tech/?lang=zh&lemma=L-goldbach-two-list-restricted-sums) | 196 | 58 | 19:53:27 | 14 | 原版本 |
| [窗口删除的三种判据](https://www.goldbach.tech/?lang=zh&lemma=L-goldbach-window-deletion-trichotomy) | 147 | 44 | 19:53:38 | 13 | 原版本 |

按最终要求在 100 至 300 的闭区间内逐题独立均匀抽取一次。该区间取代初定的 276 分和发题技能的建议分档，只用于本批。正式站预演、公开初始分和抽取值一致。三题初始分合计 561，控制面 `points_awarded` 合计 **320**。三份回执均无 GRH 依赖，内核重放只列出 `Classical.choice`、`Quot.sound` 和 `propext`。未推送分支或创建 PR。

| 题号 | 发题作业号 | 证明控制面编号 |
| --- | --- | --- |
| [L-goldbach-mixed-sum-gap-packing](https://www.goldbach.tech/?lang=zh&lemma=L-goldbach-mixed-sum-gap-packing) | 已归档 | 已归档 |
| [L-goldbach-two-list-restricted-sums](https://www.goldbach.tech/?lang=zh&lemma=L-goldbach-two-list-restricted-sums) | 已归档 | 已归档 |
| [L-goldbach-window-deletion-trichotomy](https://www.goldbach.tech/?lang=zh&lemma=L-goldbach-window-deletion-trichotomy) | 已归档 | 已归档 |

首轮全量详情遍历遇到限流，改用贡献者可见的全状态摘要，取得 32,697 条，其中主台 12,249 条。用冻结命题摘要核对旧题面 712 份及新取的近邻 22 份，去重后共 726 份。没有逐一精读全部任务。两表禁差题是 [Hou 与 Sun 的定理 1.1 和注记 1.1](https://www.impan.pl/shop/publication/transaction/download/product/83841#page=2) 的两表推论，题面已注明文献来源。窗口题的三种判据统一采用 `0 < k ≤ min(s,q)`。静态与任意历史判据覆盖所有满足间距的排法，在线判据针对每个给定排法。配对与窗口结论仍需实际的候选表输入。

每个子目录的 `accepted-summary.json` 为已验证检查点。更换了模块命名空间以便同时导入，窗口题最后一步用显式集合包含关系消除类型歧义。

- **混合和值与间距配对**。入口为 `lean/Conjectures/Goldbach/MixedSumGapPacking.lean`。同名子目录的辅助模块为 `PairedAvoidance`、`RainbowArithmetic`、`RainbowPairs`、`ReciprocalSelection`。
- **两张表的禁差和值下界**。入口为 `lean/Conjectures/Goldbach/TwoListRestrictedSums.lean`。同名子目录的辅助模块为 `DiffTotals`、`EvenTotal`、`GridPowers`、`OddTotal`、`PackingTotals`、`PairMomentAffine`、`PairMomentCompression`、`PairMomentSelection`、`ReciprocalSelection`、`SeparatedRanks`、`TwoRestricted`、`VandermondeStaircase`、`WeightedSelection`。
- **窗口删除的三种判据**。入口为 `lean/Conjectures/Goldbach/WindowDeletionTrichotomy.lean`。同名子目录的辅助模块为 `IntervalHall`、`IntervalReserve`、`ReserveChain`、`ReserveCover`、`ReserveCut`、`WindowGame`、`WindowGrowth`、`WindowHistory`、`WindowHorizon`、`WindowReserve`、`WindowSpread`、`WindowTrace`。

组装时运行 。逐题用研究台发布客户端执行 `desk_api.py post` 预演并比对，通过后才用 `--commit` 实际发布。首次查询把字段名当成作业号，修正为解析回执中的实际值后查回原作业，未重复发题。已有裁决可直接用最后一行只读复核。
