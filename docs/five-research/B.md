# B　有限选择、整数配额与极小配平

整理　**Le Cao**　·　[首页](../../README.md) · [总索引](../README.md) · [第四版目录](README.md)

[分册目录](README.md) · [新增和修订](changes.md) · [基础模型和历版推导](B-models.md) · [本批验收 5 题](B-verified.md)

## 标签群相同大小，计数次数仍可能不同

固定有限交换群 $H$，记 $h=|H|$、$\nu=|\ker(2:H\to H)|$。在 $\mathbb Z\oplus H$ 上，正侧用 $[1,p]\times H$，负侧整项取反后用 $[1,r]\times H$。两边均为非空多重集，向量和相同，且不能再拆成两对非空配平表。固定方向，重复项不区分位置。设负侧有 $b=s+1\ge2$ 项。

$$
2c=2+(s-1)(h+1)+
\begin{cases}
0,&s\text{ 为奇数},\\
\min(\nu-1,s-1),&s\text{ 为偶数}.
\end{cases}
$$

在 $ph>2c$ 时，计数随 $r$ 最终成为准多项式，每个余类的次数均为 $ph-c$。例如 $p=6,b=5$ 时，$C_4$ 的次数为 $15$，$C_2\oplus C_2$ 的次数为 $14$。差别来自二倍映射的核。

从 [B100](../assets/RAINBOW-ATOM-GUIDE.md) 选择模型。查询某个目标的子和看 [B101](../assets/RAINBOW-FIBER-ENDS.md) 和 [B102](../assets/RAINBOW-FIBER-SOLVE.md)，安全平移看 [B103](../assets/RAINBOW-ATOM-TRANSFER.md)。统一计数、指定表、固定项数和反射配对依次见 [B104](../assets/RAINBOW-ATOM-CENSUS.md)、[B105](../assets/RAINBOW-ATOM-STRATA.md)、[B106](../assets/RAINBOW-ATOM-LENGTH.md)、[B107](../assets/RAINBOW-ATOM-DENSE.md)。[B108](../assets/RAINBOW-ATOM-SECOND.md) 的次高次系数与最小周期应按文中另列的范围引用。

## 分篇索引

本卷共 108 篇。点击篇名查看完整证明、假设或算例。

### 本版新增

| 编号 | 研究文稿 | 版本 |
| --- | --- | --- |
| B100 | [怎样把带标签的配平问题化成有限计算](../assets/RAINBOW-ATOM-GUIDE.md) | 新增 |
| B101 | [只查两个最低子和，怎样确定整个余类](../assets/RAINBOW-FIBER-ENDS.md) | 新增 |
| B102 | [有标签子和的查询、计数和见证恢复](../assets/RAINBOW-FIBER-SOLVE.md) | 新增 |
| B103 | [同向增补一项，什么时候所有配平选择都不变](../assets/RAINBOW-ATOM-TRANSFER.md) | 新增 |
| B104 | [联合极小列的精确计数](../assets/RAINBOW-ATOM-CENSUS.md) | 新增 |
| B105 | [指定正步表的极小配平计数](../assets/RAINBOW-ATOM-STRATA.md) | 新增 |
| B106 | [固定负项数时，哪些配平对能一直增加](../assets/RAINBOW-ATOM-LENGTH.md) | 新增 |
| B107 | [反射配对给出带标签的定长次数](../assets/RAINBOW-ATOM-DENSE.md) | 新增 |
| B108 | [完整正步表的次高次系数和最小周期](../assets/RAINBOW-ATOM-SECOND.md) | 新增 |

### 沿用编号

| 编号 | 研究文稿 | 版本 |
| --- | --- | --- |
| B01 | [有限表的选择、计数与分层容量](../assets/RAINBOW-THEOREMS.md) | 沿用 |
| B02 | [多张表怎样同时选择、计数和控制资源占用](../assets/RAINBOW-SELECTION.md) | 沿用 |
| B03 | [配对选择的三种代数判据](../assets/RAINBOW-ALGEBRA.md) | 沿用 |
| B04 | [配对时怎样换坐标、分组和拼接](../assets/RAINBOW-COORDINATES.md) | 沿用 |
| B05 | [正负斜率随便混，连成一圈也能选满](../assets/RAINBOW-CYCLES.md) | 沿用 |
| B06 | [每人挑一对号码，五人任意混排的精确保证](../assets/RAINBOW-ORDERED-BLOCKS.md) | 沿用 |
| B07 | [把长链压到两头，再数分叉处的选法](../assets/RAINBOW-PATHS.md) | 沿用 |
| B08 | [四张表的斜率是连续三次幂和一个自由数](../assets/RAINBOW-POWER-FOUR.md) | 沿用 |
| B09 | [当中心系数为零时，再看两层](../assets/RAINBOW-SECOND-MOMENTS.md) | 沿用 |
| B10 | [从一个非零系数到很多不同的观测值](../assets/RAINBOW-PROJECTION.md) | 沿用 |
| B11 | [从每张表选一个多项式水平，避开公共根](../assets/RAINBOW-FIBERS.md) | 沿用 |
| B12 | [有禁差的多张表能凑出多少种总和](../assets/RAINBOW-TOTALS.md) | 沿用 |
| B13 | [留一张表自由选斜率](../assets/RAINBOW-TRANSFER.md) | 沿用 |
| B14 | [不同次数的方程怎样分摊排除公共根的代价](../assets/RAINBOW-TRANSFERS.md) | 沿用 |
| B15 | [平移集合时怎样避免多重覆盖](../assets/RAINBOW-PATTERNS.md) | 沿用 |
| B16 | [多行取位的三种精确门槛](../assets/RAINBOW-WINDOWS.md) | 沿用 |
| B17 | [不可撤销的逐行选择能承受多少临时删除](../assets/RAINBOW-RESERVES.md) | 沿用 |
| B18 | [当场删表后如何保护未来各行](../assets/RAINBOW-ONLINE-PRICES.md) | 沿用 |
| B19 | [几组问题共用同一批选择，怎样保证拼得起来](../assets/RAINBOW-GLUING.md) | 沿用 |
| B20 | [每列多两格，怎样一次判定任意表长](../assets/RAINBOW-BOX-WIDTH.md) | 沿用 |
| B21 | [共用两行时的精确构造、放大和多维推广](../assets/RAINBOW-BOX-CONSTRUCTIONS.md) | 沿用 |
| B22 | [把最难安排的一批留到最后，怎样算出可删几项](../assets/RAINBOW-TERMINAL.md) | 沿用 |
| B23 | [一种公共名额，许多小组的最坏删法](../assets/RAINBOW-SHARED-CAPACITY.md) | 沿用 |
| B24 | [五百人挑一千个号码，每人可任删几对](../assets/RAINBOW-FIVE-HUNDRED.md) | 沿用 |
| B25 | [每行选一个集合，让每种资源都不超容量](../assets/RAINBOW-MENUS.md) | 沿用 |
| B26 | [任意名额数，哪些组必须先切换](../assets/RAINBOW-CAPACITY-ORDER.md) | 沿用 |
| B27 | [只核对几条顺序，怎样证明所有菜单中的最坏结果](../assets/RAINBOW-CAPACITY-CHAINS.md) | 沿用 |
| B28 | [从五百组到万亿组，怎样核定临界名额](../assets/RAINBOW-CAPACITY-THRESHOLD.md) | 沿用 |
| B29 | [两条相反的顺序，直接用整数证明最坏安排](../assets/RAINBOW-OPPOSITE-ORDERS.md) | 沿用 |
| B30 | [多层限额下，最坏的安排有多少种](../assets/RAINBOW-LAMINAR.md) | 沿用 |
| B31 | [四条固定顺序，解决一族任意规模的公共名额问题](../assets/RAINBOW-FOUR-ORDERS.md) | 沿用 |
| B32 | [每区的门店数不同，怎样用四条顺序证明全市最坏结果](../assets/RAINBOW-DISTRICT-ORDERS.md) | 沿用 |
| B33 | [线性整数约束下，哪些量必定负相关](../assets/RAINBOW-INTEGER-FIBERS.md) | 沿用 |
| B34 | [任意人数的混合配对，号码总数只多两个](../assets/RAINBOW-ORDERED-DENSE.md) | 沿用 |
| B35 | [两套方案之间能替换多少项，换完至少要多大的批次](../assets/RAINBOW-EXCHANGE.md) | 沿用 |
| B36 | [两张匹配表的精确门槛，任意一张额外请求表](../assets/RAINBOW-TWO-MATCHINGS.md) | 沿用 |
| B37 | [两种指定和值在有限群中何时可以任意混用](../assets/RAINBOW-TWO-SUMS.md) | 沿用 |
| B38 | [多出多少备用项，最坏要同时换多少项](../assets/RAINBOW-GIRTH.md) | 沿用 |
| B39 | [备用数为一至九时的整数围长证明](../assets/RAINBOW-GIRTH-CERTIFICATES.md) | 沿用 |
| B40 | [同时检查许多种换法时，可能被挡两次的候选有多少](../assets/RAINBOW-CLAW-COUNT.md) | 沿用 |
| B41 | [多张候选表按指定人数同时配对](../assets/RAINBOW-MANY-TABLES.md) | 沿用 |
| B42 | [从子表保证到计数下界和任意禁组](../assets/RAINBOW-MANY-PATTERNS.md) | 沿用 |
| B43 | [多张表的素数实例和程序用法](../assets/RAINBOW-MANY-EXAMPLES.md) | 沿用 |
| B44 | [两色配对最少删几个号码会失败](../assets/RAINBOW-QUOTA-RESILIENCE.md) | 沿用 |
| B45 | [多张表怎样控制一组指定候选同时入选的风险](../assets/RAINBOW-RISK.md) | 沿用 |
| B46 | [不同长度禁组的计数不等式](../assets/RAINBOW-RISK-COUNT.md) | 沿用 |
| B47 | [43 项的覆盖例子、四种间距的素数表和复算入口](../assets/RAINBOW-RISK-EXAMPLES.md) | 沿用 |
| B48 | [局部共享候选时怎样分配多类配额](../assets/RAINBOW-POOLS.md) | 沿用 |
| B49 | [关联图无环时的精确分配与容错](../assets/RAINBOW-POOL-TREE.md) | 沿用 |
| B50 | [任意大小的资源组合怎样抗禁用](../assets/RAINBOW-POOL-MENUS.md) | 沿用 |
| B51 | [共享容量的精确失效门槛](../assets/RAINBOW-POOL-DAMAGE.md) | 沿用 |
| B52 | [四种间距的镜像素数组合能承受多少个禁号](../assets/RAINBOW-POOL-MIRROR.md) | 沿用 |
| B53 | [共享池与资源分组的复算方法](../assets/RAINBOW-POOL-EXAMPLES.md) | 沿用 |
| B54 | [同一份禁用名单下，怎样保证总有一套分组能用](../assets/RAINBOW-RELAY.md) | 沿用 |
| B55 | [多套分组同时失效的最低费用](../assets/RAINBOW-RELAY-COVER.md) | 沿用 |
| B56 | [用全色面排除多套分组同时失效](../assets/RAINBOW-RELAY-FACES.md) | 沿用 |
| B57 | [一条分组路径能保证哪些配额](../assets/RAINBOW-RELAY-RANGE.md) | 沿用 |
| B58 | [四类镜像素数配额不同，能承受多少次任意禁用](../assets/RAINBOW-RELAY-MIRROR.md) | 沿用 |
| B59 | [抗禁用程序的输入、输出和复核](../assets/RAINBOW-RELAY-EXAMPLES.md) | 沿用 |
| B60 | [一次从每组取一个数，怎样知道总和有没有空档](../assets/RAINBOW-BANDSUM.md) | 沿用 |
| B61 | [不同整数表相加的余类端点与缺口](../assets/RAINBOW-BANDSUM-PROOF.md) | 沿用 |
| B62 | [怎样把每个分量的最坏损失合成整条曲线](../assets/RAINBOW-BANDSUM-HULL.md) | 沿用 |
| B63 | [让全部许可配额失效的最低费用](../assets/RAINBOW-BANDSUM-ATTACK.md) | 沿用 |
| B64 | [镜像素数四元组按间距分成两类的全部禁号门槛](../assets/RAINBOW-BANDSUM-MIRROR.md) | 沿用 |
| B65 | [每种跨度要重复几次，余类内部才一定没有缺口](../assets/RAINBOW-BANDSUM-SHARP.md) | 沿用 |
| B66 | [高重数和集、配额禁用与镜像素数程序](../assets/RAINBOW-BANDSUM-EXAMPLES.md) | 沿用 |
| B67 | [四类配额的精确容错数](../assets/RAINBOW-FACETS.md) | 沿用 |
| B68 | [两类取满时的四条奇偶判据](../assets/RAINBOW-FACETS-PAIR.md) | 沿用 |
| B69 | [三类或四类并列最高时没有缺口](../assets/RAINBOW-FACETS-TIES.md) | 沿用 |
| B70 | [有正余量时的整数取整](../assets/RAINBOW-FACETS-ROUND.md) | 沿用 |
| B71 | [取满时的两种整数调整](../assets/RAINBOW-FACETS-FLOW.md) | 沿用 |
| B72 | [查数量、生成禁号与核验实际匹配](../assets/RAINBOW-FACETS-EXAMPLES.md) | 沿用 |
| B73 | [固定若干总数后，怎样保证中间每一个整数都能取到](../assets/RAINBOW-ATOMS.md) | 沿用 |
| B74 | [只固定一个整数总数时的精确公式](../assets/RAINBOW-ATOMS-PRICE.md) | 沿用 |
| B75 | [还要保持奇偶或其他余数时](../assets/RAINBOW-ATOMS-TAGS.md) | 沿用 |
| B76 | [固定两个整数总数，怎样把缺口限制在容量的三次方](../assets/RAINBOW-ATOMS-PLANE.md) | 沿用 |
| B77 | [从改动种类到实际可行选法](../assets/RAINBOW-ATOMS-SOLVE.md) | 沿用 |
| B78 | [两行整数条件的行列式上界与可直接调用的 Lean 定理](../assets/RAINBOW-ATOMS-DETERMINANT.md) | 沿用 |
| B79 | [固定两个总数，其中一个只能按指定步长变动](../assets/RAINBOW-ATOMS-STRIDE.md) | 沿用 |
| B80 | [极小整数零和列中的交换计数](../assets/RAINBOW-ATOMS-SWAP.md) | 沿用 |
| B81 | [两档精确公式的剩余情形](../assets/RAINBOW-ATOMS-MAJORITY.md) | 沿用 |
| B82 | [固定两个整数总数时第一项只有两档的精确公式](../assets/RAINBOW-ATOMS-PAIR.md) | 沿用 |
| B83 | [给定增减上限，最难拆开的配平方案有多大](../assets/RAINBOW-COPRIME.md) | 沿用 |
| B84 | [极小整数零和列的互素矩形定理](../assets/RAINBOW-COPRIME-PROOF.md) | 沿用 |
| B85 | [增减方向的线性计价、精确门槛与计算方法](../assets/RAINBOW-COPRIME-USE.md) | 沿用 |
| B86 | [同一张互素点表，怎样同时控制两侧项数和配平总量](../assets/RAINBOW-MASS.md) | 沿用 |
| B87 | [同一个互素点同时控制项数和总量的证明](../assets/RAINBOW-MASS-PROOF.md) | 沿用 |
| B88 | [步长和标签一起配平，怎样找出全部最优方案](../assets/RAINBOW-MASS-TAGS.md) | 沿用 |
| B89 | [两侧同时交换时，部分和能多占多少位置](../assets/RAINBOW-JOINT-SWAP.md) | 沿用 |
| B90 | [总量刚好达到项数乘积，或只多一时，能有哪些数列](../assets/RAINBOW-EXCESS.md) | 沿用 |
| B91 | [固定两侧项数和共同总量，什么时候只有两类解](../assets/RAINBOW-LAYERS.md) | 沿用 |
| B92 | [一侧很长时，逐个步长就能判定不可约性](../assets/RAINBOW-LONG.md) | 沿用 |
| B93 | [给定两边项数、总量和步长上限，怎样数完所有不可约方案](../assets/RAINBOW-COUNT.md) | 沿用 |
| B94 | [固定短列项数和余量，长列的计数怎样变化](../assets/RAINBOW-SERIES.md) | 沿用 |
| B95 | [多组同素数幂标签下，什么时候能取满乘积上界](../assets/RAINBOW-MASS-GROUPS.md) | 修订 |
| B96 | [两个模二标签下，一份整数配平列什么时候能变成联合极小列](../assets/RAINBOW-TWO-BITS.md) | 沿用 |
| B97 | [双模二标签的取等计数、任意整数计价与三坐标反查](../assets/RAINBOW-TWO-BITS-USE.md) | 沿用 |
| B98 | [一侧上限固定时，怎样把大总量问题降到有限交换群](../assets/RAINBOW-TAIL-QUOTIENT.md) | 修订 |
| B99 | [两个模二标签的长区间公式和全部取等列](../assets/RAINBOW-TAIL-TWO.md) | 修订 |

[返回分册目录](README.md)
