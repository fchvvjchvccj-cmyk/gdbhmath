# 整数表负相伴、供需耦合与交叉限额复核

整理　**Le Cao**　·　[首页](../../README.md) · [总索引](../README.md) · [推导、计算与复核记录](README.md)

*阶段记录。结论以当时的输入、参数和核验范围为限。*

[证明与适用条件](../assets/RAINBOW-INTEGER-FIBERS.md) · [总览](../assets/RAINBOW-SELECTION.md) · [上一轮](2026-12-28-rainbow-next.md)

- 本轮始于 2026-12-28 UTC，本机时间已进入 12 月 29 日。继续本地方法研究。未发布题目、未提交证明、未推送仓库。没有新增待证猜想。
本机另有工作在运行，未停止其进程。
单线程编译，逐文件内核重放。三次读取公开源均为流式本机读取，无须解包和执行外部源码。

## 一 本地及研究台查重

另查本地上轮  的 32,697 个跨库编号。编号不含完整题面，仅作检索线索。

| 筛查 | 本地数学文本 | 研究台公开数学文本 | 命中文件数（本地 / 公开） |
| --- | ---: | ---: | ---: |
| 有序匹配、增广路径、分层计数等 | 5,238 | 193,645 | 54 / 99 |
| 原始调整、列联表、负相伴与负回归等 | 5,250 | 193,645 | 3 / 1 |

两个本地快照含未跟踪文件，分别以 原版本 和 原版本 为当时的 HEAD。第二次的本地命中包含本轮已写出的初稿，另两份是[旧来源表](../research-integrality/SOURCES.md)与上一轮工作记录。

- 固定[研究台公开证明源](https://github.com/CGandGameEngineLearner/goldbach-proofs/tree/fad407b16b4bf75ab64e305a2370bed8cbe5ed9d)，复用 。探索目录依次运行  加 `review.py`、`scan_fibers.py`、`neighbors.py`。检索时复用只读归档入口。关键词和 SHA-256 见同目录 `local-extensions.json`、`official-extensions.json`、`local-fibers.json` 和 `official-fibers.json`，交叉复读的 100 个文件全部通过摘要核对，邻近行见 `official-neighbors/summary.json`。这些探索文件只保存在本机。
- [SignedWeightTransportEngine](https://github.com/CGandGameEngineLearner/goldbach-proofs/blob/fad407b16b4bf75ab64e305a2370bed8cbe5ed9d/lean/Conjectures/SierksmaTverberg/SignedWeightTransportEngine.lean#L10) 的 `nonnegative dependence` 是几何上的非负线性依赖，文本匹配到了后半部分。[OrderedMatching](https://github.com/CGandGameEngineLearner/goldbach-proofs/blob/fad407b16b4bf75ab64e305a2370bed8cbe5ed9d/lean/Conjectures/ArxivProblems/OrderedMatching.lean)证明两色图中的同色无嵌套匹配，要求和按表选一对不同。这两份材料均不能直接给出本轮结论。
- [外部论文第 3 节](https://arxiv.org/abs/2609.39917)启发了按和与差分组的做法。[IntervalUrns 的问题页](https://aviadr1.github.io/game-theory-lean/guides/research/IntervalUrns/CONTINGENCY_TABLES/)给出两个可对照的列联表方向。本轮证明将分组递归用于两任意函数和两组不同右端，用二点上的原始调整定符号。查重限于上述版本与关键词，不能排除其他名称、未公开材料和后续提交，不主张全球首创。

## 二 重放入口和结果

在仓库根运行

重新运行需换未用过的编号。`-PythonOnly` 可只跑算例，`-LeanOnly` 可只跑 Lean。完整复算已生成 `finished.txt`、`sources.sha256`、`passed.sha256`、各模块的 `compile.log` 和 `replay.log` 以及 `axioms.log`。`-j1 -DautoImplicit=false -DrelaxedAutoImplicit=false --tstack=131072 -DmaxHeartbeats=1800000 -DwarningAsError=true` 下 7 个模块编译成功，`leanchecker -v` 全部重放成功。132 项公开声明的公理依赖未超出 `propext`、`Classical.choice`、`Quot.sound`，没有占位证明和新增公理。逐定理对应关系见[证明覆盖表](../assets/RAINBOW-INTEGER-FIBERS.md#83-证明覆盖)。

核验程序以显式枚举、整数和有理数计算检查独立的有限实例。包括三列单方程系数来自 $[-2,2]$ 的全部非零向量、72 组四列二方程和一个两行三列模型。按右端分组，小截面直接查找中间点，检查原始调整和全部协方差矩阵项。对非空的候选组枚举上集，不需要对任意实函数抽样。两处可复现实例的随机种子为 7924 与 341。结果见 `integer-fibers.log`。

| 项目 | 核验数 |
| --- | ---: |
| 截面及对应的完整协方差矩阵分解 | 1,769 |
| 二点递归叶 | 22,901 |
| 联合质量表及两边所有边缘 | 1,886 |
| 上集对 / 四点不等式 | 16,500 / 45,981 |
| 产生严格正下界的坐标对 | 1,120 |
| 菜单模型 / 全部档位组合 / 启闭收缩分别重放 | 232 / 4,029 / 464 |
| 拒绝的损坏证书 / 不合条件输入 | 5 / 4 |

求解器的默认计数或方向比较预算为 500,000，固定分支数上限为 256，路径和主元操作预算分别为 2,000、40,000。达到上限返回 `unknown`。大例使用 `--no-contract`，分别用 `--demo common --columns 30`、`--demo varied --columns 40` 生成。输入、证书和复核输出依次为 `integer-common30-input.log`、`integer-common30.log`、`integer-common30-verify.log`，另一例把 `common30` 换成 `varied40`。两例 `--verify` 都重新运行通过。40 店实例 33 条顺序参与搜索，7 条留作最终证书。另按逐店一次多项式直接卷积，两个达界点的系数分别与 13 位、146 位的最小值一致。三种箱规的负三角形例分两支给出最小值 6。计算快照为两份最终证书，复核不需要恢复迭代现场。

原有分层交并不等式的适用范围保持不变。此处讨论固定方程与可调坐标，并提供能够辨认该结构的独立运行模式。定理 5 的任意档位推广、定理 6 的反向排序及定量界的细节目前为纸面证明。形式证明与程序分别核对其明确覆盖的部分。
