# 2026-12-30 多个标签同时配平时的取等、分类与计价

整理　**Le Cao**　·　[首页](../../README.md) · [总索引](../README.md) · [推导、计算与复核记录](README.md)

*阶段记录。结论以当时的输入、参数和核验范围为限。*

本阶段将交换原值相等的两个位置和分解普通极小块结合，研究步长与多项余数需要同时配平的情形。仍在开发跨题工具，没有领用或提交单题。

## 结论与使用边界

1. [同素数幂标签的取等](../assets/RAINBOW-MASS-GROUPS.md)。普通互素矩形的最优值为 $W$，标签群 $H$ 有同素数幂阶的循环因子，$D=1+\sum_i(q_i-1)$。非平凡因子至少两个时，在文中指定的权重条件下，联合上界 $DW$ 可达当且仅当端点中有普通最优点。另给出不取满时可核验的补项下界。比如 $(66,936)$ 带两个模二标签，原来的无标签精确值为 61,446。本阶段用补项给出 123,816 的可行例，用取等判据把带标签总量限制在 184,337 以内。
2. [双模二的完整判据](../assets/RAINBOW-TWO-BITS.md)。固定整列的整数步长，较小的步长上限至多二。判定有没有一种贴标签方式能得到联合极小列。允许重复零步，给出构造和阻碍。对两侧上限 $2,r$ 且 $r\ge3$，同时支配两侧项数和总量只需三个可达点。
3. [整数计价与双向编号](../assets/RAINBOW-TWO-BITS-USE.md)。分开计算取等处的全部带标签多重集，以及指定两侧项数、总量、零步数后可以贴标签的整数多重集。任意整数线性计价只需比较固定个数的端点。价格为负或零时照常适用。举例来说，上限 $2,3$ 的最大总量为 14，有 24 种贴法。额外允许每个零步收益 5 时最高收益为 17，插值需 16 个自由位置。

Lean 覆盖交换所需的平移差与矩、同素数幂群取等、补项构造的抽象条件、双模二判据含零步版本，以及无零步三点检验和相应插值。一般整数权的端点算法、取等处的贴法数、分拆计数和程序的实现细节由文字论证与本机对照核验支持。

## 依据与检索

[上阶段的两轮检索](2026-12-29-atom-structure.md)中，第二轮实际查阅了研究台快照里的 `Olson1969DavenportConstantPGroup.lean`、其辅助模块 `ZeroSum.lean` 及 `Olson1969DavenportConstantPGroups.lean`。快照版本 原版本。研究台注明的上游为 Claudiu G. Pop、George C. Rad、George C. Țurcaș 的 [Davenport_Project](https://github.com/CiprianRad/Davenport_Project/tree/5f1aed343b3ee6f0262c163262cdaa61bbf8a78d)。这里从 [Olson 的长度定理](https://www.sciencedirect.com/science/article/pii/0022314X69900213)使用的群代数思路出发，独立展开平移差，比较删去不同位置的矩。分拆系数可对照 [DLMF `26.9](https://dlmf.nist.gov/26.9)。有限的查重范围不足以断定首创。

## 复算

依赖沿用 。内存 16 GB，单线程 Lean，开发日志和产物接续 `20261229-atom-structure`。运行前按本地计算指南核对资源及同名进程。

* `group-full.log` 全部通过。先与旧的独立枚举逐向量比较 7 组共 20,409 个结果。另有 13 组不同步长及标签上限共 564,632 个联合极小多重集，逐组检查六种权重。
* 双模二的 17 个有向矩形合计 975,596 个带标签的联合极小多重集，含零步。3,876 组计价和 24,300 组指定 $(m,n,P,z)$ 的查询全部相符，逐个检查 8,821 个整数多重集的编号与反查。不同试验使用的多重集有重叠，各组样本数分别报告。以 $2,3$ 为例，零步数从 0 到 3 各有 4,109、2,977、465、1 个结果，合并去标签后为 128 个。
* 拒绝 26 组错误输入和篡改。取 $r=m=10^{120}+1,n=5,P=2r$，计数为 478 位十进制整数，首个、中间和末个编号反查一致。大数构造使用压缩重数，未展开长列。

* 正式独立核验 `20261230-atom-groups-full` 于 UTC 2026-12-29 17:14:48 结束，本机日期为 12 月 30 日。全套 176 个模块重新编译并通过 `leanchecker` 内核重放，1,073 项公开声明逐项读取公理依赖，仅见 `propext`、`Classical.choice`、`Quot.sound`。对照  的 `sources.sha256` 和 `passed.sha256` 复核了 380 个输入及 176 个已通过的模块，未发现内容变化。目录还保留 `Audit.lean`、`axioms.log`、分模块的编译与重放日志、`finished.txt`，完整构建位于 。

### 说明与记录

* [RAINBOW-ATOMS-TAGS.md](../assets/RAINBOW-ATOMS-TAGS.md)
* [RAINBOW-COPRIME-USE.md](../assets/RAINBOW-COPRIME-USE.md)
* [RAINBOW-MASS-GROUPS.md](../assets/RAINBOW-MASS-GROUPS.md)
* [RAINBOW-MASS-TAGS.md](../assets/RAINBOW-MASS-TAGS.md)
* [RAINBOW-TWO-BITS-USE.md](../assets/RAINBOW-TWO-BITS-USE.md)
* [RAINBOW-TWO-BITS.md](../assets/RAINBOW-TWO-BITS.md)
* [2026-12-30-atom-groups.md](2026-12-30-atom-groups.md)

### Lean 证明

* QuotaGroupAchieve.lean
* QuotaGroupAnchor.lean
* QuotaGroupAppend.lean
* QuotaGroupAssign.lean
* QuotaGroupAttach.lean
* QuotaGroupAttain.lean
* QuotaGroupBit.lean
* QuotaGroupBorder.lean
* QuotaGroupClassify.lean
* QuotaGroupCoordinates.lean
* QuotaGroupCore.lean
* QuotaGroupDouble.lean
* QuotaGroupExact.lean
* QuotaGroupExpand.lean
* QuotaGroupExtra.lean
* QuotaGroupFiber.lean
* QuotaGroupFive.lean
* QuotaGroupFixed.lean
* QuotaGroupGenerators.lean
* QuotaGroupMaxParts.lean
* QuotaGroupMiddle.lean
* QuotaGroupModel.lean
* QuotaGroupMoment.lean
* QuotaGroupNoFive.lean
* QuotaGroupObstacle.lean
* QuotaGroupOneBit.lean
* QuotaGroupPeak.lean
* QuotaGroupRealize.lean
* QuotaGroupShort.lean
* QuotaGroupSingle.lean
* QuotaGroupSmall.lean
* QuotaGroupSplits.lean
* QuotaGroupSum.lean
* QuotaGroupSwap.lean
* QuotaGroupTest.lean
* QuotaGroupTight.lean
* QuotaGroupUniform.lean
* QuotaGroupZeros.lean

### 程序与核验

* check_quota_group.py
* quota_group_count.py
* quota_group_enum.py
* quota_group_price.py
* quota_group_two.py
* quota_group.py
* verify.ps1
