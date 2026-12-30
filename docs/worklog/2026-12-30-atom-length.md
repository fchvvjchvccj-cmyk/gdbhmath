# 2026-12-30　负项定长、双模二方向和完整表的前两次系数

整理　**Le Cao**　·　[首页](../../README.md) · [总索引](../README.md) · [推导、计算与复核记录](README.md)

*阶段记录。结论以当时的输入、参数和核验范围为限。*

[研究台检索与本地基线](2026-12-30-atom-fiber.md) · [指定正表与主族](2026-12-30-atom-strata.md) · [定长证明](../assets/RAINBOW-ATOM-LENGTH.md) · [四族与周期](../assets/RAINBOW-ATOM-SECOND.md)

## 结论与使用范围

* 在极小配平对里固定负项数，保留有限商群和标签。用可实现前缀给出精确次数与最高差分。增长的负项数构成从 1 开始的整数区间。无标签的任意允许表只需筛约数，完整区间只比较两项。双模二方向中偶数零标签的常数为 $x+2$，其余为 $2x+1$。
* 对完整正步表、至少五种正类型，从不同负项数取四个互斥族，给出逐点下界，剩余次数至少少二。次高次系数及其最小周期另有显式式子。四族和周期的分析是纸面证明，定长的分组、次数和双模二常数另有 Lean 证明。无外部认领、提交或发布。
* `--interval` 适用于无标签完整区间。`--spectrum` 不带负项数，只求增长范围。`--leading` 计算首项和各主族的占比，`--detail` 再显示分组细节。若 `rank=0`，`constant` 只表示最终恒定，允许常数为零，`zero` 则已知全零。全计数及早期例外可由 `quota_strata_solve.py --lengths --law` 求出。
* 解析分支以外，商群子和递推、正类型子表和基准重数枚举都可能很大。`quota_second_solve.py` 仅针对完整正表，不必取完整准周期的样本。轮换系数从余类 0 开始，`near_parts` 依次为三种近满长形状。`--verify` 复算相同输入，不等同于与独立算法对照。

## 命令与检查点

下列命令以仓库为当前目录。示例使用独立输出名，统一脚本再次核验时换用未使用的编号。

* 开发增量输出为 ，测试日志为 。`check-length-full-2.log` 记录 527 次曲线比较，按标签模数和实际正表去重 491 张。核对 2,421 个正次数、9,114 个余类首项、5,116 个主族、620 个恒定或空的长度、370 个无标签定长分组对照。另查 11,324 次完整区间与约数法、10 个无效输入、41 个独立枚举主族的 59 个分组和 182 个有序前缀、48 个单方向、229 组长前缀归一化。
* `check-second-full-2.log` 记录 10 组原始枚举，对比 1,774,011 对等和表，5,181 对极小，4 个族合计 1,475 对，37 次逐点检查。7 组完整公式合计 131 个余类、1,388 个样本及 131 个大参数点，另有 393 组最小周期与 6 个无效输入。首版检验器用负项重量的绝对值配未经取反的原标签，模 5 算例出现偏差。修正检验器后以上全套复核通过。四族计数实现未因此改变。
对比 `20261230-strata-full/passed.sha256` 的 312 个依赖源码摘要，再编译新加的 33 个模块，执行 `leanchecker -v` 和 141 项公开声明的公理审计。 于 09:08:45 UTC 写入 `finished.txt`，构建为 ，汇总为 `length-lean.log`。公理仅涉及 `propext`、`Classical.choice` 和 `Quot.sound`。在新环境中可直接运行  合并重放。
*  在 09:08:05 UTC 完成全部 276 次调用，汇总为 `length-python.log`。包括两份新检查和八种参数的打印与复算。统一脚本在结束时复核初始文件摘要。

## 逐文件变更

* QuotaLengthSlice.lean（新建）按负项数切分真实多重集与分组。
* QuotaLengthBound.lean（新建）证明各组定长次数上界与统一起点。
* QuotaLengthExtract.lean（新建）提取小项和投影前缀的避让条件。
* QuotaLengthGuard.lean（新建）用保留一项的前缀反推分拆检验。
* QuotaLengthRealize.lean（新建）以开放表各取基准份数，实现正差分。
* QuotaLengthIndex.lean（新建）给出最大可实现得分的有限范围。
* QuotaLength.lean（新建）证明任意允许表的精确增长次数与牛顿公式。
* QuotaLengthPoints.lean（新建）证明新增子和与平移周期的关系。
* QuotaLengthGrow.lean（新建）用子和集增长限制剩余前缀长度。
* QuotaLengthPeriod.lean（新建）商掉小负表子和集的平移周期。
* QuotaLengthPlain.lean（新建）把无标签共同商转为整数整除。
* QuotaLengthDivide.lean（新建）对小项的整除部分再取商。
* QuotaLengthPool.lean（新建）给出各约数筛选表的得分上界。
* QuotaLengthRepeat.lean（新建）用重复小步和重复投影构造下界。
* QuotaLengthDivisors.lean（新建）证明约数最大值等于精确次数。
* QuotaLengthInterval.lean（新建）计算完整区间中合格倍数的个数。
* QuotaLengthCorners.lean（新建）把约数最大值化成两个候选。
* QuotaLengthExact.lean（新建）给出无标签完整区间的次数与牛顿展开。
* QuotaLengthBlock.lean（新建）将给定负项数时的分拆写成投影条件。
* QuotaLengthAccept.lean（新建）从许可投影和配平恢复极小性。
* QuotaLengthFactor.lean（新建）证明分组首项的斯特林乘积公式。
* QuotaLengthLeading.lean（新建）求和得到定长计数的最高差分。
* QuotaLengthAxis.lean（新建）把各大项和小项一起投到单方向商群。
* QuotaLengthSpectrum.lean（新建）证明增长范围与增长时的次数下界。
* QuotaLengthColors.lean（新建）证明六种非零颜色中的两个不相交同和对。
* QuotaLengthLines.lean（新建）从颜色回到互不相交的实际位置。
* QuotaLengthSix.lean（新建）排除六色余表的所有零色块只有同一非零像。
* QuotaLengthPairOff.lean（新建）成对压缩同色位置并保留无零和性。
* QuotaLengthMissing.lean（新建）按未达到的投影数证明三位颜色界。
* QuotaLengthEven.lean（新建）求偶数步长且零标签时的上界。
* QuotaLengthLower.lean（新建）给出任意标签下的商群长度下界构造。
* QuotaLengthBits.lean（新建）为双模二构造补充标签。
* QuotaLengthKlein.lean（新建）证明双模二单方向精确常数和定长增长范围。
* quota_length_divisors.py（新建）计算无标签完整区间与稀疏正表的次数。
* quota_length_axis.py（新建）计算逐方向常数和总增长范围。
* quota_length_group.py（新建）在轴商和共同商上计数，合并相同的子和状态。
* quota_length.py（新建）输出所有最高分分组及首项系数。
* quota_length_long.py（新建）用长前缀归一化和截短的生成函数计数。
* quota_length_solve.py（新建）提供定长次数、主族和增长范围的命令行入口。
* check_quota_length.py（新建）核对定长曲线、各方向、主族和归一化。
* quota_second.py（新建）计算完整正步表的前两次系数、次高次周期与四族数量。
* quota_second_solve.py（新建）提供前两次系数与逐点计数入口。
* check_quota_second.py（新建）直接枚举四族，独立恢复次高次系数并核对周期。
* verify.ps1接入定长证明、两个检查脚本与八种参数及其复算。
* [RAINBOW-ATOM-STRATA.md](../assets/RAINBOW-ATOM-STRATA.md)链接定长次数与前两次系数。
* [RAINBOW-TAIL-TWO.md](../assets/RAINBOW-TAIL-TWO.md)补上偶数零标签方向的准确常数与证明链接。
* [RAINBOW-ATOM-LENGTH.md](../assets/RAINBOW-ATOM-LENGTH.md)（新建）说明定长次数、首项、增长范围及证明。
* [RAINBOW-ATOM-SECOND.md](../assets/RAINBOW-ATOM-SECOND.md)（新建）说明四族的精确计数、余项次数和周期。
* [2026-12-30-atom-length.md](2026-12-30-atom-length.md)（新建）记录命令、验证范围和逐文件说明。
