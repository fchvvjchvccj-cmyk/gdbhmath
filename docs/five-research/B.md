# B　有限选择、整数配额与极小配平

整理　**Le Cao**　·　[首页](../../README.md) · [总索引](../README.md) · [专题导读](README.md)

[分册目录](README.md) · [编号说明](changes.md) · [基础模型和历版推导](B-models.md) · [本批验收 5 题](B-verified.md)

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

[查看定长计数及子和判据的正式题面](B-verified.md)

[返回分册目录](README.md)
