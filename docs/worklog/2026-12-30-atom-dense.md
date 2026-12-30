# 2026-12-30　反射配对与六批合并验证

整理　**Le Cao**　·　[首页](../../README.md) · [总索引](../README.md) · [推导、计算与复核记录](README.md)

*阶段记录。结论以当时的输入、参数和核验范围为限。*

[按输入选方法](../assets/RAINBOW-ATOM-GUIDE.md) · [反射配对定理](../assets/RAINBOW-ATOM-DENSE.md) · [定长一般式](../assets/RAINBOW-ATOM-LENGTH.md) · [研究台与本地查重](2026-12-30-atom-fiber.md) · [本次工作总结与逐文件清单](#本次工作总结)

## 结果与实现

完整正表 $[1,p]\times H$ 中，负项数固定为 $s+1$。若 $ph>2c$，次数为 $ph-c$。其中 $c$ 只取决于 $s$、群阶及二阶核大小。若 $ph>2c+2$，首项乘以次数的阶乘和 $(p!)^{|H|}$ 之后是与 $p$ 无关的整数。具体公式、证明与严格不等式的用途见[定理页](../assets/RAINBOW-ATOM-DENSE.md)。

* 缺省只求次数。`min_p` 与 `scaled_min_p` 是两条充分条件给出的最小正步上限，不主张所有更小的输入都会失败。程序对范围之外的请求报错。此时可改用允许任意正表的求解器。
* `--scaled` 给出首项系数乘以两个阶乘因子后的整数。`--leading` 另给约分分数。巨大上限用前者即可，直接展开阶乘可能超过内存或解释器的十进制位数限制。`--detail` 展开非平凡的标签合并及配对。配对选择的最坏情况仍为指数级，主要受负项数和群阶影响。
* `multisets` 为最优小负表数，`choices` 为它与合格开放表的组合数，`frames` 再计入未开放基准表，`states` 为所用算法实际检查的搜索状态数。`terms` 的 `copies` 是归一化后第二种标签在小表中的重数。若无需第二种标签则为零。
* 检验器 `direct` 只枚举前 $s$ 层，把 $s$ 个单位步的标签和各层非负可达集直接列出。按从少到多的删减数遍历所有候选表，直到首次有解的那一层全部结束。逐一加入未开放类型并检查全部小子和。若加入某种正项后可达集完全不变，则该项可开放，违反删减数最少。这个检验器没有用互补配对、二阶核合并、标签平移或基准表的二次幂公式。另一组对照直接在整个正表上调用一般定长算法，覆盖只有次数公式适用的边界。

## 实际命令与检查点

先按本地指南设置进程目录。增量开发使用  和 。统一复核使用独立的运行和构建编号。重放须更换已使用的编号。

* `check-dense-full-1.log` 的 15 组原始枚举检查 139,608 张低层表，得到 435 个实际分组。通用定长法核对 86 个次数，其中 64 个比较首项，22 个只核对次数。另有 47 组三负项闭式与逐对枚举、62,750 组无标签区间和 9 个无效输入对照，全部通过。
* $p=6,b=5$ 的 $C_4$ 例检查 50,643 张低层表，删去 9 种，16 个分组，缩放首项为 1536。$C_2^2$ 例检查 58,651 张低层表，删去 10 种，56 个分组，缩放首项为 13056。两者的次数分别为 15、14。$p=10^{15},H=C_2^2,b=5$ 的结果见 `20261230-dense-python/dense-3.log`。
先逐个核对 `20261230-strata-full` 和 `20261230-length-lean` 共 345 份 Lean 依赖源码摘要。`finished.txt` 的时刻为 09:26:19 UTC。开发期间改过递归参数、定理名、已弃用的化简写法与未使用的局部变量。上述数字来自修正后重放。
* `20261230-dense-python` 于 09:30:33 UTC 结束。新加入专项脚本的 6 个示例及完整复算全部通过。 为运行汇总， 保留逐项结果。全新环境可用  从头合并核验。

## 公开数据对照与检索边界

在[第一批记录](2026-12-30-atom-fiber.md)的研究台和本地检索基础上，补查 `primitive partition identities`、`fixed length`、`Graver basis`、`minimal zero-sum sequences over integer intervals` 等组合。无标签、两侧上限相同的极小分拆恒等式有[早期论文](https://mathweb.ucsd.edu/~ronspubs/96_02_primitive_partition.pdf)与[Köppe 的枚举页](https://math.ucdavis.edu/~mkoeppe/art/ppi/index.html)。本机在 `tools/rainbow_selection` 的模块路径下导入 `Layout` 和 `Census`，对 `p=1,...,7` 求 `Census(Layout(p),p).run()[-1]`，得 1、4、13、34、99、210、559。先扣掉 $p$ 个两侧相同的单项，再除以 2 合并方向，$p=2,\ldots,7$ 的结果与 [OEIS A089040](https://oeis.org/A089040) 一致。该序列的 $p=3$ 样例也计入上限 2 内的恒等式。这个对照不能验证有标签的全部结论。

未发现所读资料中有直接给出本篇同一带标签定长公式的陈述。检索并不穷尽文献，也没有据此认定优先权。本轮不提出未证猜想，未认领、报备、提交或公开发布研究台单题。

## 本次工作总结

六批工作从最低子和的两端判据出发，得到同向平移门槛、配平对计数、指定正步表的主族、定长次数和带标签完整表的反射公式。新增与更新的文件按路径合并后为 190 份，143 份 Lean 证明、30 份工具和 17 份项目文档。187 份新建，3 份更新。末尾清单为本次总结的逐文件说明，每项链接到实际源文件。

* 本地前五批提交依次为 原版本、原版本、原版本、原版本 和 原版本。本日志与反射配对同在第六批。仓库中有其他任务的并行提交，逐批按本次精确路径核对。
* Lean 的 312、33、14 个模块分三批独立复核，对应公开声明数 1,824、141、70。合并后的 359 个不同模块与最终专项清单相等，2,035 项公开声明的公理并集仅含 `propext`、`Classical.choice` 和 `Quot.sound`。开发中的主要问题和重跑情况见各批日志，曾修正大整数多项式打包宽度、专项清单语法及一个原坐标检验器的负标签方向。
* 反射配对的次数已形式化。定长首项的进一步压缩、四族计数与次高次系数的最小周期仍为纸面推导，另有独立测试。给定间距的组合归约仍未证明三道应用题的所有素数量词。

### 项目文档

* [RAINBOW-FIBER-ENDS.md](../assets/RAINBOW-FIBER-ENDS.md)（新建）给出纸面证明、锐界和无条件推广的反例，并链接到增补一项的平移判据与本轮方法指南。
* [RAINBOW-FIBER-SOLVE.md](../assets/RAINBOW-FIBER-SOLVE.md)（新建）说明恢复、计数、接口与三道开放题的适用条件。
* [RAINBOW-TAIL-QUOTIENT.md](../assets/RAINBOW-TAIL-QUOTIENT.md)（更新）从原有商群方法链接到两端判据。
* [2026-12-30-atom-fiber.md](2026-12-30-atom-fiber.md)（新建）记录研究台检索、复核及本批文件。
* [2026-12-30-atom-transfer.md](2026-12-30-atom-transfer.md)（新建）记录运行方法和本批逐文件变更。
* [RAINBOW-ATOM-TRANSFER.md](../assets/RAINBOW-ATOM-TRANSFER.md)（新建）记录统一界、精确门槛、适用条件和证明，并链接到全体多重集的计数定理。
* [RAINBOW-ATOM-CENSUS.md](../assets/RAINBOW-ATOM-CENSUS.md)（新建）说明计数定理、两种主族和完整证明，并链接指定正表的公式。
* [2026-12-30-atom-census.md](2026-12-30-atom-census.md)（新建）保存用法、验证结果、限制及文件清单。
* [RAINBOW-ATOM-STRATA.md](../assets/RAINBOW-ATOM-STRATA.md)（新建）说明次数、最高差分、主族、例子和证明范围，并链接定长次数与前两次系数。
* [2026-12-30-atom-strata.md](2026-12-30-atom-strata.md)（新建）记录算法、复核与逐文件改动。
* [RAINBOW-TAIL-TWO.md](../assets/RAINBOW-TAIL-TWO.md)（更新）补上偶数零标签方向的准确常数与证明链接。
* [RAINBOW-ATOM-LENGTH.md](../assets/RAINBOW-ATOM-LENGTH.md)（新建）说明定长次数、首项、增长范围及证明，并给出完整带标签区间公式的入口。
* [RAINBOW-ATOM-SECOND.md](../assets/RAINBOW-ATOM-SECOND.md)（新建）说明四族的精确计数、余项次数和周期。
* [2026-12-30-atom-length.md](2026-12-30-atom-length.md)（新建）记录命令、验证范围和逐文件说明。
* [RAINBOW-ATOM-DENSE.md](../assets/RAINBOW-ATOM-DENSE.md)（新建）给出反射配对的证明、首项公式、边界和标签合并方法。
* [RAINBOW-ATOM-GUIDE.md](../assets/RAINBOW-ATOM-GUIDE.md)（新建）根据给定输入引导选择证明与求解器，标明适用条件。
* [2026-12-30-atom-dense.md](2026-12-30-atom-dense.md)（新建）记录本批实验、研究范围、合并验证和六批逐文件清单。

### 工具、检查与统一入口

* quota_fiber.py（新建）商群运算、两端索引与见证恢复。
* quota_fiber_count.py（新建）按重数或负项位置计数并支持编号反查。
* quota_fiber_solve.py（新建）读写有符号标签表并复验输出。
* check_quota_fiber.py（新建）与独立的完整坐标枚举及大数例比较。
* verify.ps1（更新）登记本轮新增的证明、检查脚本、求解器示例与逐字段复算。
* quota_transfer.py（新建）显式构造、固定方向的有限搜索及全方向最大化。
* quota_transfer_solve.py（新建）输出门槛、反例、平移前后两张表和拆分。
* check_quota_transfer.py（新建）用未压缩的搜索、位集及配平程序校验。
* quota_census_tables.py（新建）截断参数、主族、投影枚举和不降序列计数，并按实际正表提供重量、次数和首项接口。
* quota_census.py（新建）一次算出一整段上限的精确计数，支持指定正表和按负项总数分类。
* quota_census_law.py（新建）整数提取周期与起点，计算大参数和主项，支持实际次数和指定长度的零主项，复用原牛顿求值。
* quota_census_solve.py（新建）单点、列表、公式、主族和逐字段核对入口。
* check_quota_census.py（新建）以原始坐标、留出周期和有理插值交叉核验。
* quota_strata_group.py（新建）用最短路、陪集、位集和缺口递推提取主族数据。
* quota_strata.py（新建）计算指定正表的次数、最高差分和定长占比。
* quota_strata_solve.py（新建）查询计数、定长表、公式和主族，支持 JSON 复算。
* check_quota_strata.py（新建）用原坐标、直积模群与直接枚举独立核验。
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
* quota_dense.py（新建）实现直接次数公式、互补对选择和与正步上限无关的首项计数。
* quota_dense_solve.py（新建）提供次数、首项缩放整数、分数及复核命令。
* check_quota_dense.py（新建）与原始低层表穷举、一般定长法和三项闭式对照。

### 两端判据与恢复的 Lean 文件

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

### 平移门槛的 Lean 文件

* QuotaTransfer.lean（新建）一般的平移判据及只用两个负项的反例。
* QuotaTransferPairs.lean（新建）取与不取指定位置的对称性、单调性和极小性等价。
* QuotaTransferFinite.lean（新建）固定方向逐类型的回返条件。
* QuotaTransferBlocks.lean（新建）按可提取块数计分并两层抽块。
* QuotaTransferWeight.lean（新建）投影零和的重量下界和同余分块。
* QuotaTransferUpper.lean（新建）全方向共同适用的重量界。
* QuotaTransferLower.lean（新建）循环群的精确公式及相邻步长构造。
* QuotaTransferExponent.lean（新建）用群指数判定有限性。
* QuotaTransferBrief.lean（新建）小上限时对短零和界的双向归约。
* QuotaTransferKlein.lean（新建）双模二的满步、次大步及其余方向界。
* QuotaTransferStep.lean（新建）将双模二各方向的上界合并为两档。
* QuotaTransferSplit.lean（新建）用一列和删末项后的子列同时给出下界。
* QuotaTransferSharp.lean（新建）双模二两档门槛的充要条件。

### 全体计数的 Lean 文件

* QuotaCensusTrim.lean（新建）截短重数与短见证的双向复制。
* QuotaCensusShape.lean（新建）带权标签表的配平选择保持。
* QuotaCensusAvoid.lean（新建）大项真段的投影禁区。
* QuotaCensusGrid.lean（新建）前缀与可增补类型的单射。
* QuotaCensusDegree.lean（新建）乘积界及取等条件。
* QuotaCensusLeaders.lean（新建）单位步与满阶负侧的结构。
* QuotaCensusCyclic.lean（新建）满阶强制单正类型和循环标签群。
* QuotaCensusSection.lean（新建）有限计数集合与按键分组。
* QuotaCensusRemove.lean（新建）按正类型实际重数拆分。
* QuotaCensusWindow.lean（新建）大项窗口和多重集平移。
* QuotaCensusShift.lean（新建）窗口双射与一次差分。
* QuotaCensusDifference.lean（新建）高阶差分消失的运算规则。
* QuotaCensusBase.lean（新建）无自由变量的边界与重量界。
* QuotaCensusLaw.lean（新建）单组差分消失阶数。
* QuotaCensusNewton.lean（新建）二项式外推。
* QuotaCensusIndex.lean（新建）位置编号与多重集之间的转换。
* QuotaCensusPair.lean（新建）联合极小多重集及其长度、乘积界。
* QuotaCensusExtend.lean（新建）允许任意增补时的下端条件。
* QuotaCensusLevel.lean（新建）配平后的两端和开放方向不变性。
* QuotaCensusGuard.lean（新建）按两份非空分拆检验极小性。
* QuotaCensusPeriodic.lean（新建）未配平时的许可条件与平移。
* QuotaCensusClip.lean（新建）截取正重数和负项重量并复原。
* QuotaCensusFrame.lean（新建）实际出现过的有限参数组。
* QuotaCensusFinite.lean（新建）全体解和参数组的有限性。
* QuotaCensusBijection.lean（新建）每组的计数双射。
* QuotaCensusStart.lean（新建）合并未开放和开放类型的扣减。
* QuotaCensusGlobal.lean（新建）任意指定正类型表的全局差分上界。
* QuotaCensusBounds.lean（新建）最小公倍数、重量和起点。
* QuotaCensus.lean（新建）无条件版本与标签常数版本的牛顿展开。
* QuotaCensusIterate.lean（新建）高阶差分逐项分配。
* QuotaCensusPositive.lean（新建）递推每个分支的非负性。
* QuotaCensusLast.lean（新建）单负项最后一个类型的严格正性。
* QuotaCensusWitness.lean（新建）逐步删去正类型后的正贡献。
* QuotaCensusColumns.lean（新建）所有分组与总数的逐阶符号。
* QuotaCensusFull.lean（新建）全类型达到截断上限的分组。
* QuotaCensusExact.lean（新建）次数恰为正类型总数。

### 指定正表的 Lean 文件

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

### 定长与前两次系数的 Lean 文件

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

### 反射配对的 Lean 文件

* QuotaDenseWindow.lean（新建）证明正步表过半时，所有超出窗口的向量可达。
* QuotaDenseMirror.lean（新建）在小表总和的反射下标出禁用类型并计数。
* QuotaDenseBudget.lean（新建）从配对和乘积界分别控制一大项与多大项。
* QuotaDenseSteps.lean（新建）按小表重量取真子和并证明最少层数。
* QuotaDenseTwice.lean（新建）证明二阶核在中央一层强制留下多少缺口。
* QuotaDenseMixed.lean（新建）证明总标签不在二倍像时每层至少有两个子和。
* QuotaDenseUpper.lean（新建）合并上界并处理两倍删减数附近的整数取整。
* QuotaDenseChoice.lean（新建）在互补类型中选取较重一侧并证明计数恒等式。
* QuotaDenseBuild.lean（新建）把选出的子表与重类型拼成开放表。
* QuotaDenseSafe.lean（新建）排除该开放表产生禁用子和的所有情形。
* QuotaDenseSeed.lean（新建）计算全同单位标签的缺口上界。
* QuotaDenseShift.lean（新建）把一个单位项改成二倍像外的标签，构造第二种取等小表。
* QuotaDenseLower.lean（新建）在两类小表中取优，完成次数下界与取等。
* QuotaDense.lean（新建）给出完整正表的带标签次数、精确差分与牛顿公式。
