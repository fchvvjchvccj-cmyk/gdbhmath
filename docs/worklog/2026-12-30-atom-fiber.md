# 2026-12-30　从商群刚性到所有余类的两端

整理　**Le Cao**　·　[首页](../../README.md) · [总索引](../README.md) · [推导、计算与复核记录](README.md)

*阶段记录。结论以当时的输入、参数和核验范围为限。*

[上轮](2026-12-30-atom-tail.md) · [主定理](../assets/RAINBOW-FIBER-ENDS.md) · [程序与用例](../assets/RAINBOW-FIBER-SOLVE.md)

## 研究台与本地基线

按[研究台参与说明](https://www.goldbach.tech/join-zh.txt)先查公开任务。另读入 59 个桌面条目。本次沿既定的配额插值、极小配平和有限商群路线做跨题研究，没有申领特定题、报备、提交证明或向外发布。

* 在  留存 `tasks.txt`、`desks.json`、`keys.txt`、`keys-fiber.txt`、每词原始响应及两张摘要表。两轮 22、21 个检索词，各取  的首批。按 ID 去重 142 项，其中 121 项已证明、20 项开放、1 项被反驳。这是关键词窗口，不能从中断言文献里没有同样结果。
* [重尾商群刚性](https://www.goldbach.tech/?lang=zh&lemma=L-goldbach-heavy-tail-quotient-rigidity)、[素数幂标签的端点](https://www.goldbach.tech/?lang=zh&lemma=L-goldbach-prime-power-label-endpoints)、[双模二标签与补齐](https://www.goldbach.tech/?lang=zh&lemma=L-goldbach-klein-labels-and-filling)、[带权极值](https://www.goldbach.tech/?lang=zh&lemma=L-goldbach-weighted-primitive-extrema)、[小超额形状](https://www.goldbach.tech/?lang=zh&lemma=L-goldbach-sharp-small-excess-forms)、[长分拆余数检验](https://www.goldbach.tech/?lang=zh&lemma=L-goldbach-long-partition-residue-test)和[增益公因子](https://www.goldbach.tech/?lang=zh&lemma=L-goldbach-primitive-gain-divisor)在该窗口均标为已证明。第一项 `prepare` 返回 `409 task_closed`。本批把原先保留至多一个位置的应用扩到保留整份最小表示，解决给定整表对任意目标的查询。
给定间距后的严格归约和缺口列在[应用说明](../assets/RAINBOW-FIBER-SOLVE.md#在研究台三个问题中可直接检验的部分)。
* 对导入表查 `Davenport`、`EGZ`、`Graver`、`HilbertBasis`、`IrreduciblePair`、`minimal_zero`、`subsequence_sum`、`ZeroSum`。按任务 ID 查哥德巴赫相关题的失败视图没有返回可用记录，无法判断有无历史失败。
官方本地快照  对应 原版本，193645 份命中 50 份。固定词见 `control-keys.txt`，结果见 `local-controls.json`、`official-controls.json`。快照早于当前任务查询，按原文子串匹配会遗漏同义表述。

文献对照包括 [Bringmann 与 Wellnitz 的稠密子集和方法](https://arxiv.org/abs/2010.09096)、[子集和中的长等差数列](https://arxiv.org/abs/2503.19299)和[不可约分拆恒等式](https://mathweb.ucsd.edu/~ronspubs/96_02_primitive_partition.pdf)。本文要求每个可达余类一直填到两个真实极端，并给出对任意删项的等价条件。上述对照不构成优先权鉴定。

## 复核与续算

单线程，运行号 `20261230-atom-transfer` 的编译物在  下同名目录，日志在  下同名目录。以下整组复核使用独立目录，重复执行时换新编号。

* 13 个新模块逐个通过 。逐文件哈希保存在 `passed.sha256` 中。另复核前一批输出的源码哈希，对上轮未单独重放的 36 个 `QuotaTail` 模块逐个运行 `leanchecker -v`，成功清单 `replay/done.txt`。加上 `20261229-atom-structure/tail-final/serial-passed.txt` 的 4 个，前批 40 个模块均已有重放记录。
* `check-full.log` 通过。计数器为 2282 次重数情形、129928 个目标、2786 张配平表、42306 个负项子多重集、2916 次半边总量情形、11683 次编号检查、264 次直接情形、1540 次滑窗、37 次下界检查、6 次大分段、135 位合格数及 20 个拒绝用例。计数器不是互斥分组。双模二复算原始文件为 `base.json`、`twice.json`，见使用说明的命令。
* 整组复核日志为 `20261230-atom-transfer/full.log`、`20261230-fiber-full/`。2026-12-30 06:37 UTC 全部完成，进程退出码 0。229 个模块逐一编译与独立内核重放，1365 项公开声明通过公理白名单审查，其中 94 项在 `QuotaMoves.Fiber` 下。构建期间曾修正 Lean 重写、类型推断及警告错误，以上为修正后的完整运行。

Lean 证明了抽象的两端判据、定理中标出的界、删项等价和按位置计数公式。未提出新猜想。

## 本批逐文件变更

* QuotaFiberFlip.lean（新建）将两次选择的差转为带号极小块。
* QuotaFiberJump.lean（新建）证明填隙与有符号极小增量界等价。
* QuotaFiberEnds.lean（新建）连接商群上下端与连续同型补项。
* QuotaFiberHeavy.lean（新建）从投影长度界推出同型项足够的情形。
* QuotaFiberDual.lean（新建）改用正向提升判定统一补项数。
* QuotaFiberSmall.lean（新建）最低表示的短化和预留。
* QuotaFiberBand.lean（新建）从分段总量推出所有余类的两端判据。
* QuotaFiberSplit.lean（新建）将配平极小性化为两份短检验。
* QuotaFiberCount.lean（新建）按投影计负项位置选择并处理交叠。
* QuotaFiberKlein.lean（新建）限定双模二方向步长时的严格总量上界。
* QuotaFiberModel.lean（新建）构造拆开末项的投影极小列。
* QuotaFiberSharp.lean（新建）给出双模二的下界模型和充要条件。
* QuotaFiberMass.lean（新建）用半边总量保证直接覆盖。
* quota_fiber.py（新建）商群运算、两端索引与见证恢复。
* quota_fiber_count.py（新建）按重数或负项位置计数并支持编号反查。
* quota_fiber_solve.py（新建）读写有符号标签表并复验输出。
* check_quota_fiber.py（新建）与独立的完整坐标枚举及大数例比较。
* verify.ps1（更新）把新增模块与命令行复算纳入极小列专项。
* [RAINBOW-FIBER-ENDS.md](../assets/RAINBOW-FIBER-ENDS.md)（新建）给出纸面证明、锐界和无条件推广的反例。
* [RAINBOW-FIBER-SOLVE.md](../assets/RAINBOW-FIBER-SOLVE.md)（新建）说明恢复、计数、接口与三道开放题的适用条件。
* [RAINBOW-TAIL-QUOTIENT.md](../assets/RAINBOW-TAIL-QUOTIENT.md)（更新）从原有商群方法链接到两端判据。
* [2026-12-30-atom-fiber.md](2026-12-30-atom-fiber.md)（新建）记录研究台检索、复核及本批文件。
