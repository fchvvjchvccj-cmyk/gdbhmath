# 2026-12-29 从互素矩形到总量、带标签取等和精确计数

整理　**Le Cao**　·　[首页](../../README.md) · [总索引](../README.md) · [推导、计算与复核记录](README.md)

*阶段记录。结论以当时的输入、参数和核验范围为限。*

接续 原版本 的[二坐标矩形](../assets/RAINBOW-COPRIME.md)。这里逐项记录继续推导、实现和核验的结果。

## 可以直接复用的结论

1. [三坐标矩形](../assets/RAINBOW-MASS.md)和[证明](../assets/RAINBOW-MASS-PROOF.md)。对步长上限 $p,r$，同一个互素点 $(w,v)$ 同时支配正负项数与配平总量 $(m,n,P)\le(w,v,wv)$。每个前沿点有唯一实现。最大总量在非方形矩形内只有一个实现。方形边长为 1、2、至少 3 时，分别有 1、3、2 个实现。$p=66,r=936$ 时，最长 999 项有两种实现，最大总量 61,446 有一种，只有 997 项。
2. [标签与计价](../assets/RAINBOW-MASS-TAGS.md)。把非负权代入同一张表。用普通极小块亏损逐个约束联合极小列中的配平子集，再换动相同步长的位置，得到循环群标签的取等判据。单侧权和二阶正方形的特殊情形分开处理。
3. [双侧交换](../assets/RAINBOW-JOINT-SWAP.md)、[余量为零或一](../assets/RAINBOW-EXCESS.md)和[小正余量分类](../assets/RAINBOW-LAYERS.md)。$E=P-mn$。把两侧可交换的位置放在同一张部分和表上。对 $0<E<\min(m,n)$ 给出两族充要条件及大项的最优下界，等号门槛有反例。判定和计数都可用重数输入。
4. [三坐标计数](../assets/RAINBOW-COUNT.md)、[长列判定](../assets/RAINBOW-LONG.md)和[最终准多项式](../assets/RAINBOW-SERIES.md)。任意余量有有限算法。列足够长时，留下一个大项，把不可约性降成同余及最大若干项的逐项不等式。固定短列项数及余量后，无步长限制时给出可计算的起点、系数和最小准周期。文中起点保证有效，不要求最早。

Lean 文件给出结构定理和长列证书的证明。验证清单包含此前已入库的基础模块。它是本地跨题工具库，没有选定某一道冻结题或生成研究台提交包。

## 比对范围和出处

* 研究开始时读取[官方参与说明](https://www.goldbach.tech/join-zh.txt)，按项目要求运行 。
* 用 scan.py 的读取逻辑逐成员查本机研究台快照 ，版本 原版本。两轮各读 193,645 份数学文本，分别命中 273 和 260 份。第二轮含本轮早期成果。检索为固定字串，组间有交叠。初筛摘要使用小写转换后的字节，核看原始材料时另取原始摘要，见 `more/neighbors/checked.jsonl`。
* 接近的研究台成果有 `L-goldbach-primitive-gain-divisor` 的平面行列式收益界、`L-goldbach-two-totals-cyclic-gap` 的带标签插值、`L-goldbach-hpz83a-trade` 的固定两总量交换。它们解释了为何同时跟踪项数、总量和标签。`JointSwap.lean` 处理素数指示函数协方差。上述命中数包含大量同名异义结果。
* [Sissokho 定理 1.3](https://arxiv.org/abs/1401.0715) 已给出 $P\ge mn$。[Girard 与 Plagne 定理 1](https://arxiv.org/abs/2601.07950) 处理长度极值。分拆与系数提取可对照 [DLMF §26.9](https://dlmf.nist.gov/26.9) 和 [Bostan 与 Mori](https://arxiv.org/abs/2008.08822)。本轮区分已有的下界、长度结论和这里证明的三坐标支配及逆向结构。有限快照、关键词与文献检索不能证明发表优先权。

## 复算

以下是复算方式。

正式核验使用每批独立的  和 。编译后用 `leanchecker` 重放内核并检查公开声明的公理依赖，只允许 `propext`、`Classical.choice`、`Quot.sound`。进度见 `sources.sha256`、`passed.sha256`、`axioms.log`、`finished.txt`。各批在各自版本运行，后批覆盖前批模块。

| --- | ---: | ---: | ---: | --- |
| `20261229-atom-structure-full` | 82 | 565 | 99 | 12:25:03 |
| `20261229-atom-tags-full` | 93 | 623 | 109 | 12:54:34 |
| `20261229-atom-joint-full` | 112 | 770 | 127 | 13:49:00 |
| `20261229-atom-layers-full` | 138 | 893 | 165 | 15:19:01 |

另一次 `20261229-atom-layers-python` 使用 `-PythonOnly`，通过 165 条命令。

## 独立实验与检查点

下表日志相对 。统计对象为有向多重集，位置排列不另计。

| 日志 | 独立对照及结果 |
| --- | --- |
| `full.log` | 两侧降序、异号递补、子集和位集与首次回零的枚举不预设待检界。上限 12 的 18,582 个极小块与旧枚举双向一致。3,168 组计分和同余门槛，4,545,068 次逐块比较。7,260 个边长至多 120 的矩形共 26,645,410 个整数点。 |
| `census27.log` | 正项最大值 1 到 27 共 33,073,633 个非零步长极小块。$P=mn$ 有 10,881 个，前沿纯块 459 个，严格支配的例外 1 个。 |
| `reference17.log`、`reference.log` | 上限 17、23、27 的公开分拆表分别有 181,514、3,210,736、16,536,803 行。本地按同一方向剔除平凡对、编码、分片排序，三档逐向量一致。 |
| `tag-check.log` | 44 组矩形和模数，264 组计价，联合极小多重集 15,955 个，非零公共子集和 63,729 个，逐权最优 1,183 个。拒绝坏输入及篡改 59 例。二阶正方形纯总量在模 1 至 5 下分别有 3、12、54、96、300 种最优方案，末组筛过 21,020,704 对。 |
| `side-check.log` | 55 组参数，联合极小多重集 16,793 个，按方向累计最优 600 个，另一侧项数判定 570 次，拒绝篡改 18 例。 |
| `excess-final.log` | 总量至多 19 的 601,944 对中不可约 11,365 对。步长至多 14 的 66,552 个极小块有 895,514 个交换配对，281,124 个强于单侧最大值，104,514 个用到非空双换格，正乘积取等 360 个。余量零与一共 76,832 次查询，可达 15,173 次。 |
| `layers-final.log` | 分拆双向编号 61,939 个。总量至多 20 的小正余量配平对 23,900 个，其中不可约 136 个。最大步长至多 22 时，3,912,690 个极小列里小正余量 2,724 个，大项取等 1,364 个。211,904 次矩形与三坐标查询，25,066 次逐例编号回查。正向构造 109,724 个，扣除 176 次重复后为 109,548 个。两侧项数均为 121 位且 $E=120$ 的样例有 7,381,446,068 种。 |
| `count-final.log` | 盒内分拆双向编号 184,736 个。总量至多 20 且满足乘积界的 115,083 对里有 15,544 个不可约对，核对 1,787 个查询。中间范围 8 组共 54,061,503 对，10 个长列算例对照一般判定。另对长列作 1,072 次保总量扰动，85 个不可拆、987 个可拆。 |
| `series-full.log` | 系数表和最小准周期核对 102 组，计数对照 703 次，递推核对 4,612 次，大数 12 例，拒绝坏输入 5 例。 |

脚本锁定内容摘要，原表按较大数所在的一侧定向。把两个方向及 27 个平凡对补回，$2\times16,536,803+27=33,073,633$。分片在 `vectors17/`、`vectors23/`、`vectors27/`，最后核对点为 `comparison-17-23-27-2-27.json`。数据和日志只留本机。

`count-timed.log` 中 $m=5,n=10^{18},E=5$，两侧上限都设为 $mn+E$。使用一般商余算法及独立不可约性检查耗时约 121.59 秒，长列证书约 0.0081 秒。两边共用纯倍数族的分拆系数，另有 45 个非倍数方案，合计 `1388888888888888922222222222222222494444444444444445311111111111111157` 个。这是当时开发版本在该机的单次观测，后续把重用部分提取为 `profiles`，未据此估计普遍加速比。

### 说明与记录

* [RAINBOW-ATOMS-SOLVE.md](../assets/RAINBOW-ATOMS-SOLVE.md)
* [RAINBOW-ATOMS-SWAP.md](../assets/RAINBOW-ATOMS-SWAP.md)
* [RAINBOW-ATOMS-TAGS.md](../assets/RAINBOW-ATOMS-TAGS.md)
* [RAINBOW-ATOMS.md](../assets/RAINBOW-ATOMS.md)
* [RAINBOW-COPRIME-USE.md](../assets/RAINBOW-COPRIME-USE.md)
* [RAINBOW-COPRIME.md](../assets/RAINBOW-COPRIME.md)
* [RAINBOW-COUNT.md](../assets/RAINBOW-COUNT.md)
* [RAINBOW-EXCESS.md](../assets/RAINBOW-EXCESS.md)
* [RAINBOW-JOINT-SWAP.md](../assets/RAINBOW-JOINT-SWAP.md)
* [RAINBOW-LAYERS.md](../assets/RAINBOW-LAYERS.md)
* [RAINBOW-LONG.md](../assets/RAINBOW-LONG.md)
* [RAINBOW-MASS-PROOF.md](../assets/RAINBOW-MASS-PROOF.md)
* [RAINBOW-MASS-TAGS.md](../assets/RAINBOW-MASS-TAGS.md)
* [RAINBOW-MASS.md](../assets/RAINBOW-MASS.md)
* [RAINBOW-SERIES.md](../assets/RAINBOW-SERIES.md)
* [2026-12-29-atom-structure.md](2026-12-29-atom-structure.md)

### Lean 证明

* QuotaEvenGap.lean
* QuotaJointArc.lean
* QuotaJointBalance.lean
* QuotaJointBound.lean
* QuotaJointGrid.lean
* QuotaJointLane.lean
* QuotaJointMinority.lean
* QuotaJointPairs.lean
* QuotaJointSharp.lean
* QuotaJointTile.lean
* QuotaLayerBand.lean
* QuotaLayerBudget.lean
* QuotaLayerExact.lean
* QuotaLayerForms.lean
* QuotaLayerLarge.lean
* QuotaLayerLimit.lean
* QuotaLayerMultiple.lean
* QuotaLayerPad.lean
* QuotaLayerPeel.lean
* QuotaLayerRare.lean
* QuotaLayerRecover.lean
* QuotaLayerResidues.lean
* QuotaLayerReturn.lean
* QuotaLayerSharp.lean
* QuotaLayerStart.lean
* QuotaLayerStep.lean
* QuotaLayerTop.lean
* QuotaLayerWindow.lean
* QuotaLayerZero.lean
* QuotaMassArcs.lean
* QuotaMassBand.lean
* QuotaMassBonus.lean
* QuotaMassBox.lean
* QuotaMassBundles.lean
* QuotaMassBundleTags.lean
* QuotaMassFirst.lean
* QuotaMassFlat.lean
* QuotaMassFrontier.lean
* QuotaMassFull.lean
* QuotaMassOptimum.lean
* QuotaMassPowers.lean
* QuotaMassProduct.lean
* QuotaMassRigid.lean
* QuotaMassRows.lean
* QuotaMassSizes.lean
* QuotaMassSplit.lean
* QuotaMassStart.lean
* QuotaMassTies.lean
* QuotaMassTwo.lean
* QuotaMassUnit.lean
* QuotaMassUnitExact.lean
* QuotaMassUnitShape.lean
* QuotaMassWitness.lean
* QuotaPacketCopies.lean
* QuotaPacketCross.lean
* QuotaPacketFold.lean
* QuotaPacketLoss.lean
* QuotaPacketMissing.lean
* QuotaPacketModel.lean
* QuotaPacketOrder.lean
* QuotaPacketPeak.lean
* QuotaPacketResidue.lean
* QuotaPacketSide.lean
* QuotaPacketSlope.lean
* QuotaPacketSwap.lean
* QuotaProtect.lean
* QuotaShareForce.lean
* QuotaShareGiant.lean
* QuotaShareLong.lean
* QuotaShareOffset.lean
* QuotaShareRange.lean
* QuotaShareResidue.lean
* QuotaShareRule.lean

### 程序与核验

* check_quota_count.py
* check_quota_excess.py
* check_quota_layers.py
* check_quota_mass_tags.py
* check_quota_mass.py
* check_quota_series.py
* check_quota_side.py
* check_quota_tables.py
* quota_box.py
* quota_candidates.py
* quota_count.py
* quota_excess.py
* quota_frontier.py
* quota_layers.py
* quota_long.py
* quota_mass_tags.py
* quota_mass.py
* quota_series.py
* quota_side.py
* verify.ps1
