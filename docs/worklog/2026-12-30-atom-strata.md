# 2026-12-30　指定正步表的次数和主族

整理　**Le Cao**　·　[首页](../../README.md) · [总索引](../README.md) · [推导、计算与复核记录](README.md)

*阶段记录。结论以当时的输入、参数和核验范围为限。*

[原路线及研究台查重](2026-12-30-atom-fiber.md) · [平移门槛](2026-12-30-atom-transfer.md) · [完整区间](2026-12-30-atom-census.md) · [指定正步表证明](../assets/RAINBOW-ATOM-STRATA.md)

## 结果与范围

保留原来的标签极小配平模型。正侧只要给出一张非空允许表，每种类型都能反复使用。负侧仍使用完整区间和全部标签。商群常数与开放类型数决定次数，最高差分还要乘上缺口表数、商群有序极小列数、提升数与第二类斯特林数。本批没有认领或发布单题，没有向研究台上传证明或猜想。

## 算法

1. 取 $S$ 中最轻的 $g=(x,a)$，在 $G/\mathbb Zg$ 上以允许步为边、重量为代价做最短路。可达点构成子群，因为在有限群中每个逆元都是非负倍。它的完整原像是 $\mathbb ZS$。对某个可达点，从其最低重量起，每增加 $x$ 对应加一份 $g$，所以所有同投影、正重量而更轻的点恰为缺口。沿这一方向做加法必须同时调整标签。
2. 从各单点表出发，加入一个尚未出现的类型后补齐 $\mathbb ZS\cap U$，按补齐后的表去重。任何封闭目标都能沿此过程到达。再按上述可达子群取陪集，得到共同商群 $Q_S$。
3. 递推状态为商群前缀的子和集合 $A$，含零元。追加 $z$ 当且仅当 $-z\notin A$，新集合为 $A\cup(A+z)$，其大小严格增加。不同的 $z$ 达到同一状态时保留重数。最长路径长度加一就是商群常数。每条最长路径末尾补入总和的相反数，与有序最长极小列一一对应。循环群直接取阶与欧拉函数。长度达到群阶的极小列沿任何排序的部分和列满全群，交换相邻两项只能改变一个中间部分和，故所有项相同且是生成元。
4. 计缺口表时，状态 $A$ 要求剩余每个非空子和都在 $A$。最初为全体缺口。选出最小项 $v$ 后，更新为 $\{z\in A:z\ge v,\ z+v\in A\}$。按重量、标签的字典序排列，任意非空和的重量至少为所选单项的重量。这个更新同时检验用和不用 $v$ 的分支，也避免了排列重复。
5. `--leading` 只求主族，`--detail` 加上各封闭子表的得分和主族缺口。`--law` 输出总公式，`--lengths` 加上按负项个数分开的结果。求每条曲线时使用同一个已证起点和次数上界，实际次数可更低。多项式按原变量比较周期，再从零回查例外。一次直接查询超过采样窗口时改用牛顿求值。输入大小、最小公倍数、群上的子和状态数和基准重数表数都会影响资源消耗。`--verify` 在相同参数下逐字段复算，独立检验另由检查脚本完成。

## 命令与检查点

按本机指南先设置进程目录。沿用  和  做增量开发。

* `check-strata-full-1.log` 核对 495 次正表测试，按标签群和实际正表去重为 459 张。包含 7,524,650 对原坐标等和表、2,030 个主族、2,230 条分长度曲线、14,291 个样本，其中 2,404 个留出复核。额外检查复合缺口、斯特林递推和无效输入。独立商群使用整数坐标模 $xh$ 的直积群再取商，因为 $h(x,a)=(xh,0)$。用逐层可达表、无序枚举加排列数与主算法对照。
* `check-census-full-3.log` 回归原计数器，16 组、89 个表项、1,520,980 个等和对、4,608 个极小对。14 组公式、1,555 个样本、312 个留出样本、156 个大数点和 46 次正负互换均通过。代数与无效输入检查也通过。
* `strata-k.json` 给出缺标签例的定长公式。`strata-25-small.json` 给出正表 2 和 5 时的公式。两例的最高差分分别为 38 和 128。
* 统一专项  在 2026-12-30 09:03:35 UTC 写出 `finished.txt`，构建在 。312 个 Lean 模块全部重新编译并由 `leanchecker -v` 重放，其中 34 个为本批新增。1,824 项公开声明的公理并集为 `propext`、`Classical.choice` 和 `Quot.sound`。

## 逐文件变更

* QuotaStrataQuotient.lean（新建）同时商掉开放类型生成的子群，证明商群有限。
* QuotaStrataLength.lean（新建）定义商群常数、得分和最大得分。
* QuotaStrataHigh.lean（新建）高重量目标的投影判据。
* QuotaStrataFree.lean（新建）高项删去一项后无非空零和。
* QuotaStrataStep.lean（新建）用实际类型的公倍数选择余类提升。
* QuotaStrataUpper.lean（新建）按最大得分证明次数上界。
* QuotaStrataLift.lean（新建）在单项边界将目标补入窗口。
* QuotaStrataOne.lean（新建）单个高项的严格正性。
* QuotaStrataMany.lean（新建）按许可投影逐项构造正差分。
* QuotaStrataAtom.lean（新建）将极小投影列提升为许可条件。
* QuotaStrataLower.lean（新建）任意非空子表的得分可取到。
* QuotaStrata.lean（新建）精确次数、逐阶非负性和牛顿公式。
* QuotaStrataCover.lean（新建）满长投影列的非零子和覆盖。
* QuotaStrataExclude.lean（新建）排除基准表与小项的非零投影差。
* QuotaStrataGap.lean（新建）定义缺口表并证明分拆检验。
* QuotaStrataClosed.lean（新建）最高分只在生成子群封闭的子表上取得。
* QuotaStrataExtremes.lean（新建）最高次分组的正表、大项和小项结构。
* QuotaStrataLeader.lean（新建）从实际取等反推缺口条件。
* QuotaStrataWords.lean（新建）定义有序计数与斯特林因子。
* QuotaStrataRange.lean（新建）单步单项区间的精确增量。
* QuotaStrataFirst.lean（新建）最高差分归纳的初值。
* QuotaStrataStrip.lean（新建）证明窗口内相移给出置换。
* QuotaStrataUniform.lean（新建）投影等大和窗口提升数。
* QuotaStrataRows.lean（新建）最高差分中减少一个正类型的分支。
* QuotaStrataThin.lean（新建）消去含多个低窗口项的分支。
* QuotaStrataColumn.lean（新建）固定首项并合并投影词数。
* QuotaStrataFactor.lean（新建）任意投影许可条件的最高差分公式。
* QuotaStrataProjection.lean（新建）将主族分拆条件化成投影极小性。
* QuotaStrataReduction.lean（新建）证明分组计数等于相应投影计数。
* QuotaStrataRealize.lean（新建）缺口重量界与主族的反向构造。
* QuotaStrataTerm.lean（新建）单张正子表和单张缺口表的贡献。
* QuotaStrataMax.lean（新建）排除低于总次数的分组。
* QuotaStrataClass.lean（新建）主族与缺口表的一一对应及有限性。
* QuotaStrataLeading.lean（新建）对所有主族求和得到共同最高差分。
* quota_strata_group.py（新建）用最短路、陪集、位集和缺口递推提取主族数据。
* quota_strata.py（新建）计算指定正表的次数、最高差分和定长占比。
* quota_strata_solve.py（新建）查询计数、定长表、公式和主族，支持 JSON 复算。
* check_quota_strata.py（新建）用原坐标、直积模群与直接枚举独立核验。
* quota_census.py支持指定正表和按负项总数分类。
* quota_census_tables.py按实际正表提供重量、次数和首项接口。
* quota_census_law.py支持实际次数和指定长度的零主项，复用原牛顿求值。
* verify.ps1接入新模块、专项检查和五种命令行结果复算。
* [RAINBOW-ATOM-CENSUS.md](../assets/RAINBOW-ATOM-CENSUS.md)从完整区间定理链接到指定正表的公式。
* [RAINBOW-ATOM-STRATA.md](../assets/RAINBOW-ATOM-STRATA.md)（新建）说明次数、最高差分、主族、例子和证明范围。
* [2026-12-30-atom-strata.md](2026-12-30-atom-strata.md)（新建）记录算法、复核与逐文件改动。
