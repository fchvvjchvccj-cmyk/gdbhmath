# 混合标签的碰撞能量为何不超过某个纯标签

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-e)　·　[46　六阶能量、碰撞计数与格点](../INDEX.md#t46)

[同专题](../MATH-ASSET-ATLAS.md#group-4)　·　[数学资产库](../MATH-ASSETS.md)

在有限交换群上，位置 $i$ 可选一张标签表 $f_i$，表把有限选项映到群元素。能量 $E$ 统计两行独立选项，其各位置标签之和相同的有序对数。设每个位置均可自由选同一有限表库。最大能量一定能在所有位置用同一张表时取得。

**局部不等式。** 记 $\chi$ 遍历群特征标，$A_f(\chi)=|\sum_x\chi(f(x))|^2$。特征标正交给出 $E=|G|^{-1}\sum_\chi\prod_i A_{f_i}(\chi)$。把其余位置的非负乘积作为权，柯西给出 $E(f,g)^2\le E(f,f)E(g,g)$，括号只显示变化的两位。

取最大值配置，若含两张不同表，向任一侧复制都仍取最大值。固定其中一张，逐个把其他位置改成它即可。也可直接用 Hölder 得 $E(f_1,\ldots,f_h)\le\prod_i E(f_i,\ldots,f_i)^{1/h}$。若各位置允许表库不同，复制可能越界。

**推导线索**　PrimeReciprocalFloorSixthEnergyLabelConvex.lean 的 `label_convex`。
