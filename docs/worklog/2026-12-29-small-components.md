# 2026-12-29 · 有界跨度整数和集与双色配额

整理　**Le Cao**　·　[首页](../../README.md) · [总索引](../README.md) · [推导、计算与复核记录](README.md)

*阶段记录。结论以当时的输入、参数和核验范围为限。*

[结论总览](../assets/RAINBOW-BANDSUM.md) · [最大缺口](../assets/RAINBOW-BANDSUM-SHARP.md) · [配额算法](../assets/RAINBOW-BANDSUM-ATTACK.md) · [镜像实例](../assets/RAINBOW-BANDSUM-MIRROR.md) · [复现用法](../assets/RAINBOW-BANDSUM-EXAMPLES.md)

## 1 任务范围与查重

接续[四间距非等额配额](2026-12-29-mixed-quotas.md)。研究台公开任务只作近邻比较。本轮新增的是有证明的结果、反例和有限算例，没有提出待归档的新猜想。

* 用  与现有 scan.py 查本地 原版本 的 5,730 份匹配范围内文件，72 份命中。统计在 `local-controls.json`。
* 研究台对应的官方证明仓库沿用归档 原版本，逐成员读 193,645 个文件，108 份命中。统计在 `official-controls.json`，近邻片段保存在 `controls-neighbors.jsonl`。本地副本位于 。
* `query.py` 与 `pages.py` 用  逐页只读检索。36 个词包括整数和集、余类区间相关词、精确匹配、双色配额、删点容错等。分页在 `lookup/`，合计 409 条，去重后 343 个题号。
* 研究台近邻包括 `L-goldbach-hpz81a-blocks`、`L-goldbach-hpz81a-slack`、`L-goldbach-hpz81a-jump` 的分块、余量和步长，`L-erdos-hgt2-partial-class-matching` 的匹配判据，以及 `L-mols-ten-sumset-integer-lower-bound` 的和集大小下界。本地重点核对[偏移包络](../assets/OFFSET-HULL.md)、[取满和内部层](../assets/RAINBOW-QUOTA-RESILIENCE.md)、[多分组](../assets/RAINBOW-RELAY.md)。
* [同一集合的迭代和集](https://arxiv.org/abs/2006.01041)与[多集合相加后的长区间](https://math.haifa.ac.il/seva/Papers/BLInts.pdf#page=4)是相邻文献。这里求不同整数集的**所有非空余类**的最大内部缺口和最少指定跨度表数。在已检查范围内未见相同结论。关键词检索和固定版本无法排除未命中、异名、新增或未公开结果，不宣称全球首次。

## 2 本地版本、路径和命令

Mathlib 依赖用 。单线程验证。开发阶段的探针和日志在 ，编译产物在 。

下述两个专项运行已完成。前一次覆盖 15 个模块，后一轮包含全部 34 个模块，以后者为准。复现时不要重用原编号，去掉 `-RunId` 由脚本分配新编号。

最终检查点是 ，完成时刻为 `2026-12-29T04:06:21Z`。该目录的 `passed.sha256`、`sources.sha256`、`axioms.log` 及各模块的编译和重放日志记录了源文件哈希和通过范围。构建在 。命令由专项脚本执行，全部 34 个模块通过本地编译与内核重放，271 个公开声明通过脚本的公理检查。校验期间输入哈希未改变。

## 3 Lean 覆盖范围

以下链接全部省略共同的文件名前缀 `BandSum`。

* 端点、相邻差、等跨度归纳、可持续追加的余量条件，Basic、Gaps、Span、Pile、Equal、Buffer。
* 正反端点、总跨度过大必可压缩、后续判断，Ends、Profile、Split、Stable。
* 整数凹序列的有限斜率、区间层与全称预算、线性证书、三千组算术，Slopes、Interval、Robust、Hull、Example。
* 二元归约、极小表族、额外位移总量、公共因子与最大缺口，Binary、Minimal、Premium、Budget、Coset、Discount、Rate、Sharp。
* 互质整数间隔的初等计数，OddPrimes、Hits、Sieve、Density、Length、Arithmetic、Factors。
* 最优门槛、统一反例、高重数截断和端点构造，Optimal、Witness、Repeated、Truncate。

核心入口为 `BoundedSum.optimal_mesh`、`BoundedSum.optimal_hit`、`BoundedSum.attain`、`BoundedSum.sharp_threshold`。这些是量化到任意有限整数表的 Lean 证明，输入为已平移、按指定跨度和其余表分组的形式。`BoundedSum.compressed`、`BoundedSum.short_end` 支持大重数程序。图的交错路径推导、按点覆盖折叠顶点、凹包算法、镜像素数完整性和程序实现的正确性没有整体形式化。`Example` 模块从已列出的七个不等式证明算术结论，不负责证明这些不等式描述了原图。

## 4 程序与复核数目

* 整数形状和状态、一般双色图、上凹包判据由直接枚举复查。147,456 个端点判定，19,425 个顺序前缀，350 个旧门槛临界例，$h=1,\ldots,7$ 的单侧形状数分别为 2、4、17、71、367、1,485、7,451。动态规划对照 1,200 个状态输入、71,044 份组合。空目录且价格上界为零的分支曾错误接受同价见证，修正后通过全部复算。
* 四个顶点上每对端点允许无边、仅红、仅蓝、双色四种情况。4,096 张图共 57,344 次许可集查询，另有 340 张至多十点的小图、2,720 次查询，均和先枚举原始匹配再取所有删点集的结果一致。40,001 个顶点的星形例子最低费 40,000。上凹包检查 1,600 组，充分条件通过 620 组并核对 2,265 个预算，其余 980 组保留未判定状态。
* 高重数程序与最优缺口核验的 `band-sharp.log` 记录按相同和集去重后的 380,671 项缺口及端点检查。完整正跨度表输入上限 $(h,n)$ 分别为 $(4,9),(5,7),(6,5),(7,4)$，二元表再做 $(10,9)$。另有 17,184 个确实等于理论上界的例子。高重数小输入 1,000 组中，911 组压缩，89 组走完整位集，共 126,683 个目标、3,636 个名次以及 4,000 个区间。$10^{30}$ 份样例从另外 14 个偏移复算各段。
* 查表常数、现场构造、逐数试除及整数动态规划分别给出公式、构造与独立核对。`band-curve.log` 的 57 个得分方向共 144,986 个预算位置，全部与原始损失表逐预算合并结果一致。许可区间统计使用整数公式逐总量求和，没有逐条生成数百亿个输入。
* `band-primes-3000-stress.log` 和 `band-primes-3000-destroy.log` 分别是 1,256 个禁号时的一份实际选法、1,257 个禁号时的失效名单。再禁的素数为 168743。按间距递增依次有 758、884、700、658 组。
* 还读回了 1,111 组、2,100 组的临界取法与失败名单，以及初始不能选出 4,256 组且间距 18 至少 1,473 组的例子。具体参数见[使用说明](../assets/RAINBOW-BANDSUM-EXAMPLES.md)和专项脚本。
