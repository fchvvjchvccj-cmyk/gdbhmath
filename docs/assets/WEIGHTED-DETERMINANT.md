# 近似公共零点如何迫使整数行列式消失

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-w)　·　[46　六阶能量、碰撞计数与格点](../INDEX.md#t46)

[同专题](../MATH-ASSET-ATLAS.md#group-4)　·　[数学资产库](../MATH-ASSETS.md)

设 $A$ 是 $n$ 阶实矩阵，$|A_{ij}|\le B_j$，$B_j>0$。非零向量 $v$ 满足 $|(v^TA)_j|\le\epsilon_j$。则

$$
|\det A|\le\frac{(n-1)!}{\|v\|_\infty}\left(\prod_j B_j\right)\sum_j\epsilon_j/B_j.
$$

选 $|v_k|$ 最大的一行，以 $v^TA$ 替换。新行列式为 $v_k\det A$，因其他行产生重复行。沿新行展开，各余子式至多为相应列界乘积的 $(n-1)!$ 倍。

**应用。** 若矩阵是移位多项式的系数列，取 $v=(1,z,\ldots,z^{n-1})$，误差就是各列在 $z$ 的求值。整数矩阵在右端严格小于 1 时必奇异。若预先缩放了行列，必须把原行列式的最小非零尺度也乘上相应缩放因子。用 Sylvester 矩阵时还要检查两式实际次数，避免补零造成的退化。

**推导线索**　PrimeReciprocalFloorSixthEnergyWeight.lean 的 `determinant_bound`。
