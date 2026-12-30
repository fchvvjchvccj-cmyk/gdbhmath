# 2026-12-29 · 局部共享配额、损失价格和镜像素数全表

整理　**Le Cao**　·　[首页](../../README.md) · [总索引](../README.md) · [推导、计算与复核记录](README.md)

*阶段记录。结论以当时的输入、参数和核验范围为限。*

[主文](../assets/RAINBOW-POOLS.md) · [最小破坏](../assets/RAINBOW-POOL-DAMAGE.md) · [关联森林](../assets/RAINBOW-POOL-TREE.md) · [双分组](../assets/RAINBOW-POOL-MENUS.md) · [四间距](../assets/RAINBOW-POOL-MIRROR.md) · [程序示例](../assets/RAINBOW-POOL-EXAMPLES.md)

## 1 研究范围

从[无爪多表的局部保证](../assets/RAINBOW-MANY-TABLES.md)出发，研究各表分布在不同批次、各批只供部分请求时如何合并。在每池可以免掉最高一笔启用费的模型中给出顺序充分条件、该条件的完整反证及精确破坏成本。森林和统一费用下有实际可行性的充要结论。普通配对每池限两类时给出全体表的最坏例。

第二个入口是在实际资源上做两套独立分组。对 $N=1201200$ 的四间距镜像素数全表，先禁资源后选配额，已求出每类从 1 到 1064 的精确容错数。完整候选比预裁剪的候选多，两个实例的上限不可混用。具体数值属于有限计算。

本轮仅本地研究。采用研究台公开题目检索、固定官方快照及本地工作区作为查重范围。没有将新命题以猜想提出。

## 2 本地与研究台核对

优先比对使用相同关键词的命题与代码，再检查数学条件是否相同。

* `review.py` 复用 scan.py 的数学文件范围和安全逐成员读取。`local-pools.json` 的本地基准为 原版本，含未跟踪且不受忽略的数学文本。5627 份中初筛 101 份，池、分配、判据三组各命中 60、44、2 份，组间可重复。
* `official-pools.json` 使用[官方固定快照](https://github.com/CGandGameEngineLearner/goldbach-proofs/tree/fad407b16b4bf75ab64e305a2370bed8cbe5ed9d)，沿用 。193645 份中命中 39 份，三组为 30、1、8。近邻如 [DittertMaximum 的容量 Hall 引理](https://github.com/CGandGameEngineLearner/goldbach-proofs/blob/fad407b16b4bf75ab64e305a2370bed8cbe5ed9d/lean/Conjectures/ArxivProblems/DittertMaximum/Part2.lean#L468)处理普通容量约束。
返回 14 条，按完整编号去重为 12 题。`query.py` 再检索超图拟阵、稀疏拟阵、分层价格、配额向量、镜像素数、两套分组等方向 32 个词，返回 9 条不同题目。原始分页放在 `lookup/`，各次总数均未超过 50。实际调用为 。
* `L-mols-ten-transportation-supply-demand-identity` 与 `L-mols-ten-min-cost-flow-potential-optimality` 涉及运输和费用势。`L-goldbach-mixed-sum-gap-packing` 涉及不同类型配对，`L-goldbach-hpz34v-residual` 涉及前后两次选择与专用区。它们的条件与这里的池内激活费用、紧集分层及禁号后任选一套分组有别。本地近邻有[位置割](../assets/SLOT-CUTS.md)、[共用容量](../research-geometry/SHARED-CAPACITY.md)与[多阶段缩表](../assets/RAINBOW-MANY-PATTERNS.md)。

补充筛查 `control.py` 以固定字串分批扫描，`local-controls.json` 的基准为 原版本。本地 5680 份命中 90 份，已包含本轮工作中的文件。`official-controls.json` 的同一官方快照中命中 284 份。252 份涉及裸数字 `1201200` 或带千位分隔的写法，未据字串认定命题相同。其余近邻多为相交次模性、拟阵并、取整与容量估计。附加筛查的摘要值按小写化后的正文计算，只供检索。

上述比对范围内未发现相同的完整推导。不同符号、未索引材料和非公开内容可能漏检。一般 Hall 条件、运输消圈、紧集论证和拟阵秩公式已有背景，[单位需求与已有秩公式的对应](../assets/RAINBOW-POOL-DAMAGE.md#5-适用边界与已有结果)另作说明。这里没有提出全球首创主张。

## 3 复算

专项入口使用  的 Mathlib 依赖。单线程，`-DautoImplicit=false -DrelaxedAutoImplicit=false --tstack=131072 -DmaxHeartbeats=1800000 -DwarningAsError=true`。本次提取结果和回放均完成。

`passed.sha256` 有 42 个逐模块检查点。`sources.sha256` 记录 185 项输入。完成标记 `finished.txt` 的 UTC 时间为 `2026-12-29T01:11:42.9337200Z`。完成后再次按记录核算两个清单，全部相符。
* 复用 `ManyChains` 至 `ManyPairs` 共 17 个依赖模块。另有下表 25 个 `Pool` 模块。每个模块经 `lean` 和 `leanchecker -v`，`Audit.lean` 对共 433 个公开声明运行 `#print axioms`，其中 `SharedPools` 下 217 个。结果只用标准公理 `propext`、`Classical.choice`、`Quot.sound` 的子集。声明包括定义、结构和定理，数量不等于新定理数。

| 模块组 | 文件与内容 |
| --- | --- |
| 缺额、顺序及分块 | Cuts、Order、Blocks |
| 桥边递归和计费 | Split、Transport、Orientation、Forest、Budget、Rebate、Supply |
| 应用于无爪候选 | Local、Tables |
| 反证与反向运输 | Barrier、Reverse |
| 紧集、容错与同时取等 | Thin、Damage、Radius、Levels |
| 森林必要性与循环配对限制 | Connected、Closed、Tree、Cycle |
| 一套或两套资源分组 | Slots、Overlap、Menus |

## 4 程序对照

小例与直接解法的结果见 `pool-test-*.log`。以下随机部分都用固定种子，保证可复算。

| 检验 | 规模 | 结果 |
| --- | ---: | --- |
| `orders` | 27648 组 | 三行六个顺序全部对照。16483 组有顺序，11165 组无顺序。有顺序的实例中恰一顺序的有 694 组 |
| `plans`，种子 592791 | 5000 组 | 对照整数分配穷举。可行 1708，不可行 3292。104 组可行但无顺序，141 组分支，累计 9497 个节点 |
| `damage`，种子 129431 | 800 组 | 400 组分层价格。逐一核对 13016 个剩余容量向量，固定组及全局均一致。244 组首次成本为正 |
| `trees`，完全小例 | 63 种无环结构 | 567 个参数组合、11598 个剩余向量，逐一对照实际整数分配 |
| `trees`，种子 982333 | 2000 组 | 两坐标递推与通用损失公式一致，其中 1074 组成本为正 |
| `large` | 1001 行、100 行 | 星形例为 501，私人池与公共池例为 51 |
| `menus`，种子 22297 | 1000 组 | 544 组证明成功，其中 25 组需要联合计数，检查 4445 份实际禁用名单 |
| `validation` | 13 项 | 坏输入或错误证据全部拒绝 |

四间距复核的 `pool-curve.log` 含 53 对分组全部行组计数。1064 档的上界破坏策略与下界保证全部相等，联合余量最小为 1。`pool-full-tables.log` 还导出原始候选和两套分组，直接交给通用检查器核验 256。

`mirror-53.md` 汇总 53 对分组的余量，`mirror-4000.md` 记录禁用 256 个素数后的实际四千组。后者从文档读回全部行与禁用名单，对照 `pool-mirror-1000.log` 逐项相等，并再运行 `check_answer`。其 SHA-256 为 `9e08f0ea8436c0696951b1da100b84458bb98bdba0b250a77f66b7fb8f526ad7`。这两个导出件未作为证明前提。

## 5 证据边界

顺序条件是一般图的充分条件。统一收费的森林中才由本文证明它与实际带费分配等价。对任意收费的去环分支、森林上的两坐标动态规划以及价格输入转层给出纸面推导和程序对照。三者的具体代码未做形式验证。素数数值在上述固定输入上复算，未把筛法、分组文件和所有递推值送入 Lean。
