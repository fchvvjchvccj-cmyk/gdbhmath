# 有限选择、整数配额与极小配平 · 已验收命题

整理　**Le Cao**　·　[首页](../../README.md) · [总索引](../README.md) · [第四版目录](README.md)

[验收目录](verified.md) · [本卷目录](B.md)

以下采用研究台公开的中文题面，保留原有量词、上下界及例外情形。可点击题名查看正式声明。

## 1　[带标签极小配平的统一计数与定长次数](https://www.goldbach.tech/?lang=zh&lemma=L-goldbach-primitive-pair-growth-laws)

带标签极小配平的统一计数定理。有限交换群 H 阶 h，正整数 P，G=ℤ×H，权为首坐标。左侧取非空类型集 U⊆[1,P]×H 中的项，右侧任取 [1,r]×H 中的项。按重数计有向表对，要求右表非空、两表等和且右表非空真子表无左侧等和子表。记总数为 A(r)，右表恰有 n 项时记 Bₙ(r)。令 C=max(1,Ph−1)，L=CP，D 为 U 的权的最小公倍数，R=max(L−1,(C−1)∑ᵤw(u))。证明从 r≥R 起沿 D 的所有阶差分非负，正次数 k 的最高差分为跨余类同一正数，下一阶为零，值由 0 至 k 阶差分作牛顿展开，k=0 时沿 D 恒定。对非空 V⊆U 记 K 为 V 生成的子群，d 为 G/K 中极小零和列最长长度。A 的次数是 |V|+d−1 的最大值。Bₙ 的次数取 0 和所有 |V|+|F| 的最大值，其中 Z,F 为 G 上多重集，|Z|+|F|+1=n，Z 各权在 1 至 L−1 间。Z 的非空子和避开 V 的非负整数和，而任一 Z 子和加非空 F 子和避开 K。完整表时 A 的次数为 Ph。若 n=s+1、s≥1，e 为二倍映射核大小，令 a=(s−1)(h+1)+2，s 偶时另加 min(e−1,s−1)。若 a\<Ph，则 Bₙ 的次数为 Ph−⌊a/2⌋。

相关推导见 [B104](../assets/RAINBOW-ATOM-CENSUS.md)、[B105](../assets/RAINBOW-ATOM-STRATA.md)、[B106](../assets/RAINBOW-ATOM-LENGTH.md)、[B107](../assets/RAINBOW-ATOM-DENSE.md)。

## 2　[任意删项后子和可达的两端判据](https://www.goldbach.tech/?lang=zh&lemma=L-goldbach-hereditary-subset-sum-fibers)

任意删项后的两端子和判据。交换群 G 上给定整数权同态 w、投影 π 及 w(g)\>0，且核恰为 ℤg。有限位置表 s 外另留 c 个值为 g 的位置。证明下列条件等价。任删 s 中位置后，任意目标 y 可由剩余表含保留项选出，当且仅当 y 和总和减 y 各有一个同投影且权不大于自己的子和。另一条件是任取 s 的非空子表并逐项赋正负号，若投影和为零且没有非空真子表投影和为零，则带号和的权至多 (c+1)w(g)。

相关推导见 [B101](../assets/RAINBOW-FIBER-ENDS.md)。

## 3　[高总量表中对所有目标都有效的子和方向](https://www.goldbach.tech/?lang=zh&lemma=L-goldbach-dense-tagged-sum-endpoints)

高总量保证存在统一可用的子和方向。H 为有限交换群，位置表的值在 ℤ×H 中，首坐标为权，每项权介于 1 与正整数 p 之间。若总权严格超过 6|H|p²，证明可以从表内选一个值 g，使所有目标 y 同时满足如下判据。在按 ℤg 取商后，y 是子和当且仅当 y 与总和减 y 各自都有一个同投影且权不大于自己的子和。两个见证可以共用位置，无须事先给定 g 或相同项的重数。

相关推导见 [B101](../assets/RAINBOW-FIBER-ENDS.md)、[B102](../assets/RAINBOW-FIBER-SOLVE.md)。

## 4　[同向平移保持不可拆性的精确门槛](https://www.goldbach.tech/?lang=zh&lemma=L-goldbach-balanced-translation-threshold)

同向平移的精确安全门槛。交换群上有整数权同态 w，w(g)\>0，c 为非负整数，L 为正整数。左表由权在 1 至 p 间的任意位置表及 c 份 g 组成，右表为正权位置表，含指定权至少 L 的项 y，两表和相等。左侧添一份 g，右侧把 y 换成 y+g。证明对所有此类表保持极小性等价于每张权在 1 至 p 间且子和避开 g 至 (c+1)g 各正整倍的表总权严格小于 L+w(g)。极小指右侧没有可用左侧子和配平的非空真子表。条件成立时每个右侧位置子集的可配平性都不变，失败时已有仅两个右项的反例。

相关推导见 [B103](../assets/RAINBOW-ATOM-TRANSFER.md)。

## 5　[避开连续倍数的最优总权界](https://www.goldbach.tech/?lang=zh&lemma=L-goldbach-sharp-avoided-multiple-weights)

避开连续倍数的最优总权界。固定正整数 p 和非负整数 c。在 ℤ×H 中权为首坐标，令 B(H,L) 表示对任意权在 1 至 p 内的方向 g 及任意同样权范围的有限位置表，若无子和为 jg（1≤j≤c+1），则总权严格小于 L+w(g)。对有限交换群 H，正整数 e 消去全群且有元素阶为 e，证明存在正整数 L 满足 B 当且仅当 ep≤c+1。对任意整数 L，循环群 C\_d（d≥1）满足 B 当且仅当 dp≤c+1 且 L 至少为 p=1 时的 d−1 或 p≥2 时的 (p−1)(pd−2)。对 C₂² 令 x=max(1,p−1)，W=2px 加上 x=1 时的 p 或 x\>1 时的 x。证明 B 当且仅当 2p≤c+1 且 L 至少为 (c+1)x\<W 时的 W−x+1 或其余情形的 2px−x+1。

相关推导见 [B103](../assets/RAINBOW-ATOM-TRANSFER.md)。
