# 离散 Fourier 矩究竟数到了哪些碰撞

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-m)　·　[46　六阶能量、碰撞计数与格点](../INDEX.md#t46)

[同专题](../MATH-ASSET-ATLAS.md#group-4)　·　[数学资产库](../MATH-ASSETS.md)

有限表中每个选项有整数键 $a_x$ 和非负实权 $w_x$。记 $S(t)=\sum_x w_x e^{2\pi i t a_x/L}$，$L,m$ 均为正整数。则

$$
\frac1L\sum_{t=0}^{L-1}|S(t)|^{2m}=\sum_{d\in\mathbb Z} C(dL),
$$

其中 $C(u)$ 数两行各 $m$ 个有序选项的键和差为 $u$ 的总乘积权。把幂展开，频率平均是对应整除条件的指示函数，这也解释了重复键为何不能只记一次。

若所有键都在 $[A,B]$，取 $L>m(B-A)$ 才能仅凭跨度保证右边只剩 $C(0)$。临界 $L=m(B-A)>0$ 时，误差恰为 $2(W_AW_B)^m$，其中 $W_A,W_B$ 是两端全部权重，因为只有端点常值行才能走满跨度。

若只求精确碰撞的上界，非负权下任意模数都安全。复权可能使不同整数和在同一余类内相消。

**推导线索**　PrimeReciprocalFloorSixthEnergyBlockMoment.lean 的 `moment`。
