# 2026-12-30　联合极小多重集计数

整理　**Le Cao**　·　[首页](../../README.md) · [总索引](../README.md) · [推导、计算与复核记录](README.md)

*阶段记录。结论以当时的输入、参数和核验范围为限。*

[定理与证明](../assets/RAINBOW-ATOM-CENSUS.md) · [上批](2026-12-30-atom-transfer.md) · [研究台检索基线](2026-12-30-atom-fiber.md)

## 目标与实现

固定正步上限和有限交换群，计算随负步上限变化的全部联合极小列数。重复类型不区分位置，负侧整向量取反。全局次数和起点已形式化。首项系数的解析推导和程序正确性另用手稿与独立小例核对。

* 一份负项时用无界背包计算。其余情况按每个正类型的重数截在 $C$ 分类。没有开放类型时直接保留正表的全部子和，依序加入负项，最后一项由总和决定。只需检查不含末项的非空子表，涉及末项时可看补集。
* 有开放类型时沿最轻的开放方向取商，记录每个可达投影的最低重量。实现可用这些最低重量的最大值与 1 的较大者作为分组门槛，它不超过理论的 $L$。高于门槛只看投影，乘积界中的两份大项仍能分别通过两端条件。低项递归时，一旦出现通过下端的子表，补集重量达到门槛就可排除该分支。这里使用的是另一边投影自动可达这一事实。
* 若全是低项，则用两端判据。若尚有大项，低项的非空子表必须全部通不过下端。投影枚举要求大项的任何非空真子表加任意低项子表都不能落入正侧投影。大项全选时检查补集即可。对同投影的重复项按重量不降排列，可能重量在步长为 $x$ 的等差数列上。取 $m$ 个在 $[0,b]$ 中的不降整数，其和的生成函数为 $\prod_{j=1}^m(1-z^{b+j})/(1-z^j)$，可按是否使用上端 $b$ 归纳验证。用此分布与正侧扩充数配对，按实际最大负步累加。
* 每个余类取 $n+1$ 个样本。先按原变量 $r$ 的幂次展开，将系数统一乘以 $n!D^n$。对整行系数求最短重复段，不能直接比较各自平移过的牛顿系数。若另有准周期 $d$，沿 $\operatorname{lcm}(d,D)$ 的每条进程有无穷多个相等点，故所需的多项式完全相等，也有周期 $\gcd(d,D)$。所以比较 $D$ 的因子即可得到真正最小周期。用这些多项式回查全部较小上限，最后一个例外后即为最早非负起点。
* 输出的 `law.rows[i]` 按 $r=i+\text{period}\cdot t$ 的 $\binom tj$ 排列，从 `law.start` 起有效。更早的数存入 `law.prefix`。理论起点后的前向差分非负，向零反推的系数无需有此符号。`--leaders` 的单负项族用有理生成函数的奇偶抽取，较大整式用整字节打包相乘。

## 使用

沿用  和  做单文件开发，复核目录另外编号。没有认领单题、报备、研究台提交或对外发布。

单点查询在正负上限都为正时可交换两侧以缩小固定上限，输出中 `swapped` 明示是否交换。`--law` 和 `--table` 保持给定方向。定向全计数的基准重数表有 $(C+1)^{ph}$ 种，最小公倍数也可能很大。全计数适合较小的固定上限与群。`--leading` 直接输出理论界和最高次系数，`--leaders` 只求主族，均不遍历全部截断表。

## 核验与检查点

* 单独核验先比对 `20261230-fiber-full` 的 229 个模块摘要。新目录 `20261230-census-lean` 中 36 个模块、226 项公开声明通过。只允许 `propext`、`Classical.choice`、`Quot.sound`。单线程，`-DautoImplicit=false -DrelaxedAutoImplicit=false --tstack=131072 -DmaxHeartbeats=1800000 -DwarningAsError=true`。
*  通过 247 个调用。第一次生成清单时换行有误，解析失败，修正分组后重新运行。全量重编可去掉 `-PythonOnly`。
* 第一次 `--full` 中的随机整式测试发现一个输入平移后全为零时打包宽度不足。修正后宽度同时覆盖两个输入系数和乘积和。`check-census-full-2.log` 中 16 组带号原始枚举共有 89 个表项，比较 1,520,980 个等和对，其中极小对 4,608 个。14 组公式、1,555 个样本中保留 312 个不用来求式，另以独立拉格朗日插值核对 156 个大参数，交换两侧核对 46 次。不降整数、整式、周期的独立检查分别为 120、80、119 组。12 个无效输入全部被拒绝。
* `census-compared.log` 和 `reduced-*.json` 为改进统一起点后的小例。无标签时 $p=1,2,3,4,5,6$ 的最小周期依次为 1、2、6、12、60、60，最早起点为 0、0、0、2、7、14。$r=100$ 的精确数为 100、3875、48807、338654、1584469、5681935。$p=1,H=C_2^2$ 从 $r=2$ 起以 $\binom rj$ 表示的系数为 5、26、88、68、1，例外为 0、30。各组只需从头复算各自的有限窗口，没有待续算的长任务。

## 逐文件变更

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
* quota_census_tables.py（新建）截断参数、主族、投影枚举和不降序列计数。
* quota_census.py（新建）一次算出一整段上限的精确计数。
* quota_census_law.py（新建）整数提取周期与起点，计算大参数和主项。
* quota_census_solve.py（新建）单点、列表、公式、主族和逐字段核对入口。
* check_quota_census.py（新建）以原始坐标、留出周期和有理插值交叉核验。
* verify.ps1（更新）纳入计数证明和命令行复验。
* [RAINBOW-ATOM-TRANSFER.md](../assets/RAINBOW-ATOM-TRANSFER.md)（更新）链接到全体多重集的计数定理。
* [RAINBOW-ATOM-CENSUS.md](../assets/RAINBOW-ATOM-CENSUS.md)（新建）说明计数定理、两种主族和完整证明。
* [2026-12-30-atom-census.md](2026-12-30-atom-census.md)（新建）保存用法、验证结果、限制及文件清单。
