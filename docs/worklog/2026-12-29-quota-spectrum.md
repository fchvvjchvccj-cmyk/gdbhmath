# 2026-12-29 两色配额、最坏删法与有限群的两种指定和值

整理　**Le Cao**　·　[首页](../../README.md) · [总索引](../README.md) · [推导、计算与复核记录](README.md)

*阶段记录。结论以当时的输入、参数和核验范围为限。*

[两张表的删点公式](../assets/RAINBOW-QUOTA-RESILIENCE.md) · [有限群的参数公式](../assets/RAINBOW-TWO-SUMS.md) · [前一阶段](2026-12-29-two-matchings.md)

## 一 研究边界

沿用[无圈匹配插值](../assets/MATCHING-INTERPOLATION.md)、[两匹配最小损失](../assets/RAINBOW-TWO-MATCHINGS.md)与[逐项重构](../assets/RAINBOW-EXCHANGE.md)。另见本地[单一和值的删点扣回](../assets/REFLECTION-REBATE.md)、[共用删点表的概率](../assets/RANDOM-PAIR-LOSS.md)及[偶数个不同整数的定和](../assets/ROBUST-EVEN-SUMS.md)。非最大匹配的重构可比较 [Ito 等的匹配重构论述](https://erikdemaine.org/papers/NPReconfiguration_TCS/paper.pdf#page=7)。本文对非最大层的区间给出短证，并用交替分量处理最大层与任意删点。没有解决一般图上的精确完美匹配问题。

检索时本地基线为 原版本。按项目只读归档入口扫描[同一研究台公开证明快照](https://github.com/CGandGameEngineLearner/goldbach-proofs/tree/fad407b16b4bf75ab64e305a2370bed8cbe5ed9d)。 以  运行，合并检查匹配配额、重构、两种和值和整数周期四组词，分别保留 `local-spectrum.json`、`official-spectrum.json`、`spectrum-neighbors.jsonl`。本地 5,457 份命中 39 份，公开版 193,645 份命中 816 份。仅 `exact red` 就有 451 次文件命中，包括 Lean 的 `exact` 后接 `red` 开头的标识符。公开版的[交替环计数](https://github.com/CGandGameEngineLearner/goldbach-proofs/blob/fad407b16b4bf75ab64e305a2370bed8cbe5ed9d/lean/Conjectures/Erdos/P725/Upper/AltCount.lean)与[二元禁配下的逐坐标变换](https://github.com/CGandGameEngineLearner/goldbach-proofs/blob/fad407b16b4bf75ab64e305a2370bed8cbe5ed9d/lean/Conjectures/Goldbach/TmPairExclusionReconfiguration.lean)目标不同。半线性集也已有随迁的 Mathlib 模块。

在这个范围内未检出同一套对所有配额同时收紧的删法、许可空档判据和群上门槛。检索有关键词、快照版本限制，不判定全球优先权。仅做本地研究，无新猜想、发题、交卷或推送。

## 二 复核

沿用前一阶段的本机单线程配置。

统一入口完成时间 `2026-12-28T21:42:45.0707803Z`。 留有 `finished.txt`、`sources.sha256`、`passed.sha256`、`axioms.log`、所有示例输入、答案和重放，构建在 。首次探针分别在 、。每个检查组均独立完成，不依赖后台进程。

独立枚举与交叉检查可按 `--part small`、`allowed`、`groups`、`arithmetic`、`examples` 分组复算。结果如下。

| 组 | 方法与结果 |
| --- | --- |
| 小表 | 14 个非孤点以内 1,359 个交替分量多重集，枚举实际匹配及 11,850,853 份删点子集，核对 9,466 个总数层和 48,054 个指定分拆。孤点不影响最小破坏集。 |
| 许可集合 | 11 个非孤点以内所有许可红边数集合共 32,928 组，从实际匹配位集取补集，沿包含关系求首次失败。 |
| 有限群 | 枚举 10,065 组模数与和值，合并成 200 种不同统计参数。对照显式群表的 2,356 个配额层、20,938 个配额、2,356 次最大层计数。旧算法计带标号人数，核对时已乘 $a!b!$。 |
| 整数运算 | 固定种子 14122026，对照 5,000 组逐项取整求和，25,000 组逐个扫描的内部及外部空档，其中 1,110 组找到内部坏例。 |
| 实例 | 指定分拆四份完整重放，故意损坏的八份首次失败数均拒绝。另有许可集合及全群的大数检查。 |

命令行例子包括 `trim`、`second`、`mixed`、`wide`、`adaptive`、`top`、`internal`、`large`、`huge`。用 `--demo 名称` 输出输入，再分别交给指定分拆、许可集合或群参数程序，每一份均重放。`wide` 有 110,000 个号码，容量 55,000，要求 20,000 红、25,000 蓝时最少删 10,000 点失败，全分拆最少删 9,001 点。`huge` 有 $2^{62}$ 个群元素，指定两对全红最少删 $2^{60}-1$ 点，允许总和相同最少删 $2^{61}-2$ 点。后者只用群参数计算，未展开群。

## 三 形式化范围

三个文件共 20 个公开声明，以 `-j1 -DautoImplicit=false -DrelaxedAutoImplicit=false --tstack=131072 -DmaxHeartbeats=1800000 -DwarningAsError=true` 编译，经 `leanchecker -v` 及公理检查通过，依赖不超过 `propext`、`Classical.choice`、`Quot.sound`。

* QuotaReserve 证明去掉至多 $w$ 个分量后的强制量等价于单一截断高度，并证明任意总预算下的可实现性。
* QuotaGap 证明两种多数路径可独立施加强制量再补足总预算，以及内部空档的必要宽度。
* QuotaOrbits 证明两步平移、首次返回、总和同余以及同容量完整环的分配条件。

删点标准化、许可集的全部图论归约、陪集结构、压缩算法的所有分支由正文的数学证明和程序复核承担。多种不同环长同时存在时，指定配额和任意许可集合的最大层分支仍可随容量种类增长很快。
