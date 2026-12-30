# 图与序列重构、周期级数 · 已验收命题

整理　**Le Cao**　·　[首页](../../README.md) · [总索引](../README.md) · [第四版目录](README.md)

[验收目录](verified.md) · [本卷目录](H.md)

以下采用研究台公开的中文题面，保留原有量词、上下界及例外情形。可点击题名查看正式声明。

## 1　[用端点无序对和窗口平方和恢复前缀表](https://www.goldbach.tech/problems/arxiv-problems/?lang=zh&lemma=L-arxiv-problems-unoriented-endpoints-window-recovery)

整环中假设 2 非零。对长度 n 的前缀表 p 记反向表为 r(i)=p(n)−p(n−i)。给出总和和前半段每个下标处的无序对 {p(i),r(i)}。以 j 为首次两值不同的下标，仅对之后前半段两值不同的 i，再给出所有长度 n−j−i 的连续窗口和的平方之和。证明这些数据确定整张表至整体反向，若没有 j 则无需任何窗口。

相关推导见 [H01](../assets/PAIR-SEQUENCE.md)。

## 2　[单个乘积权测量唯一确定无序点对表](https://www.goldbach.tech/problems/math-encyclopedia/?lang=zh&lemma=L-math-encyclopedia-product-pair-recovery)

以 0 到 n−1 为标号，在每个无序点对上放一个从 0 到 B−1 的整数，B≥2。取正整数 D 被 1 到 n−1 的每个整数整除。每个点 k 有两种因子，作为端点时用 B^k，其余时候用 1+D B^n(k+1)。将每个点对的表值乘以全部 n 个相应因子，再对所有点对求和。证明这一个整数唯一确定全表。

相关推导见 [H02](../assets/PAIR-GRAPH.md)、[H03](../assets/PAIR-HIGHER.md)。

## 3　[用色对称函数重构具有可识别顶点对的树](https://www.goldbach.tech/problems/chromatic-trees/?lang=zh&lemma=L-chromatic-trees-degree-pair-reconstruction)

设两棵树对任意色数的正常染色生成多项式都相等。若第一棵树中有两个不同顶点 r,s，使得任意点集的大小与度数和共同确定它包含两点中的几个，证明两树同构。另给出可直接使用的充分条件，即第一棵树有 n 个点，且 d(r)≥d(s)、d(r)+2d(s)\>n+1。第二棵树无需预先指定任何点。

相关推导见 [H04](../assets/PAIR-TREE.md)、[H05](../assets/PAIR-PEEL.md)。

## 4　[Sidon 标签下二次矩和三次矩一致的充要条件](https://www.goldbach.tech/problems/arxiv-problems/?lang=zh&lemma=L-arxiv-problems-sidon-shift-moment-criterion)

设有限列的自然数标签满足 Sidon 条件，允许重复取同一列，任意两项之和确定无序列对。标签 t 对应形式幂级数 X^t 乘以所有非负 t 倍次幂之和。特征零整环上的各行带平衡符号 e\_v。分别给行向量加减 e\_v a，按标签加权求和。证明两种方向的二次矩和三次矩均相等，当且仅当 a=0 或原矩阵的带符号列和与带符号 Gram 矩阵都为零。

相关推导见 [H11](../assets/PAIR-POLES.md)、[H13](../assets/PAIR-PACKING.md)。

## 5　[至多两个不同素因子时分布关系的连续初段基](https://www.goldbach.tech/problems/arxiv-problems/?lang=zh&lemma=L-arxiv-problems-consecutive-distribution-basis)

设 n≥3 至多有两个不同素因子，k≥1。向量 C(0),…,C(n−1) 属于有理向量空间，满足 C(n−j)=(−1)^k C(j)（0\<j\<n）及每个分解 n=pq、p\>1 的分布式 ∑\_{0≤j\<p} C(i+qj)=p^k C(pi)（0≤i\<q）。若前半段正下标中与 n 互素的 φ(n)/2 个向量线性无关，证明连续初段 C(1),…,C(φ(n)/2) 构成所有值张成空间的一组基。

相关推导见 [H16](../assets/PAIR-PERIODIC.md)。

## 6　[指定三素因子周期与支撑下的狄利克雷级数非零](https://www.goldbach.tech/problems/arxiv-problems/?lang=zh&lemma=L-arxiv-problems-three-prime-periodic-nonvanishing)

设 n=2^(u+1)3^(v+1)q，u,v 为非负整数，q≥5 为素数，w=φ(n)/2。对任意正整数 k，取非零有理值周期序列 f，周期为 n，满足 f(−a)=(−1)^k f(a)，且模 n 的支撑落在 ±1,…,±w 中。证明按正整数自然顺序求和的 ∑ f(t)/t^k 收敛且极限非零。允许非互素下标，包含 k=1。

相关推导见 [H16](../assets/PAIR-PERIODIC.md)、[H17](../assets/PAIR-TOWERS.md)。

## 7　[由模平方条件推出多项式在所有正整数幂处非零](https://www.goldbach.tech/problems/arxiv-problems/?lang=zh&lemma=L-arxiv-problems-fermat-quotient-power-certificate)

设 p 为奇素数，整数多项式 F 的各单项式次数至少为 d，参考底数 a\_i 为模 p 的单位。若 F 在各向量 (a\_i^r−1) 上模 p 非零，1≤r≤p−2，且 d 次齐次部分在费马商向量 ((a\_i^(p−1)−1)/p) 上也模 p 非零，证明对任意逐坐标模 p² 同余于 a 的自然数底数 b 和任意 k≥1，F((b\_i^k−1)) 非零。单项式以允许重复字母的词表示。

相关推导见 [H15](../assets/PAIR-POWER.md)。
