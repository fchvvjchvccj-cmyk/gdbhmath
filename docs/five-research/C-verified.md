# 测量设计与统一恢复 · 已验收命题

整理　**Le Cao**　·　[首页](../../README.md) · [总索引](../README.md) · [第四版目录](README.md)

[验收目录](verified.md) · [本卷目录](C.md)

以下采用研究台公开的中文题面，保留原有量词、上下界及例外情形。可点击题名查看正式声明。

## 1　[多模型恢复的跨空间误差传递](https://www.goldbach.tech/problems/ai-foundations/?lang=zh&lemma=L-ai-foundations-probe-reconstruction-transfer)

跨空间的多模型恢复。线性收缩族 T 把 E 中的向量分别送入 F，线性 Q 能复原每个向量，且对逐坐标半径 r 有 g 倍界。给出共享同一读数算法的任意多组实矩阵，每组以 A 限定先验，用 D 测量，比较 B 的目标与输出的 C 组合。证明逐探测调用 F 上任意 L 倍规则，再用 Q 合并，就同时得到 E 上 gL 倍规则，允许零尺度。

相关推导见 [C119](../assets/SPACE-TRANSFER.md)。

## 2　[不等半径球的加权合成与同时误差界](https://www.goldbach.tech/problems/ai-foundations/?lang=zh&lemma=L-ai-foundations-radius-weighted-group-reconstruction)

不等半径球的加权合成。参照球是实赋范空间的单位球，其余半径 tᵢ≥1，各球心满足两两距离界。给定参照球中的有限组见证 xₖ、非负权 vᵢ、gₖ、a 和每个球对各组的遗漏质量 mⱼₖ。只要未被完全遗漏就要求 xₖ 在第 j 球内。令 B=∑vᵢtᵢ，V=2a+B+∑vᵢ+∑gₖ≥4。若每行满足 a+B−vⱼtⱼ+∑mⱼₖ≤1+tⱼ，证明同一向量 z=∑vᵢyᵢ+∑gₖxₖ 满足 ‖z‖≤V 和 ‖z−(V−2)yⱼ‖≤Vtⱼ。

相关推导见 [C120](../assets/BALL-TESTS.md)。

## 3　[批量添加半径的对偶可行性判据](https://www.goldbach.tech/problems/ai-foundations/?lang=zh&lemma=L-ai-foundations-batch-radius-dual-extension)

批量扩充半径表的对偶判据。相对新半径 tⱼ≥1，旧乘子 a、旧行权总量 b 和组权 c 非负，R=a+b+c\>2。在保留原列预算、组权总量下限及原目标值下限时，允许把 a 的一部分分配到新增行。证明新列同时可行，当且仅当半径一的重数 m 满足 m(R−2)≤a 且所有大于一的新半径至少为 R−1。

相关推导见 [C122](../assets/BALL-EXTENSIONS.md)。
