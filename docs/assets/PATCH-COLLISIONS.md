# 看完数据再选覆盖块，何时仍能用碰撞数作界

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-p)　·　[46　六阶能量、碰撞计数与格点](../INDEX.md#t46)

[同专题](../MATH-ASSET-ATLAS.md#group-4)　·　[数学资产库](../MATH-ASSETS.md)

有限点集 $V$ 带非负权 $w_x$，固定有序关系 $R$。选至多 $d$ 个块，每块的任意有序点对都满足 $R$，包括自身。令 $U$ 为其并，则

$$
w(U)^2\le d\sum_{(x,y)\in R}w_xw_y.
$$

把每个被覆盖点交给第一个覆盖它的块，各块实收权为 $m_i$。分配后内部有序对互不重复，故 $\sum m_i^2$ 不超过右侧的关系权之和，柯西不等式给出结论。若只有异点对受控，应在关系权上加 $\sum_{x\in U}w_x^2$。不能把重叠块原有质量直接平方相加。

**何时紧。** $R$ 恰为 $d$ 个等重不交团的内部关系时取等。若选块后还改变了 $R$，结论对最终关系依然成立，但先前对另一个关系的计数不能拿来代入。

**推导线索**　PrimeReciprocalFloorSixthEnergyAdaptiveCover.lean 的 `Patches.bound`。
