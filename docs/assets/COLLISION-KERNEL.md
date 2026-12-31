# 从精确碰撞推到带误差的全部近碰撞

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-c)　·　[46　六阶能量、碰撞计数与格点](../INDEX.md#t46)

[同专题](../MATH-ASSET-ATLAS.md#group-4)　·　[数学资产库](../MATH-ASSETS.md)

有限对象有整数键 $m$ 和非负权，按键汇总为 $a_m$。精确碰撞能量 $E=\sum_m a_m^2$。对任意非负可求和核 $K$，

$$
\sum_{m,n}a_ma_n K(m-n)\le E\sum_{d\in\mathbb Z}K(d).
$$

固定差 $d$ 的和 $\sum_m a_ma_{m-d}$ 至多为 $E$，因为平移不改变平方和。逐差相加即得。若只取 $|d|\le H$，整数 $H\ge0$，代价为 $2H+1$。长区间上的常数序列让这个因子渐近不可改进。

**取整接口。** 每行 $j$ 项实数，键为各项向下取整后的和。真实行和减键在 $[0,j)$ 内。因此两行真实和相差至多 $\delta$ 时，键差绝对值严格小于 $\delta+j$，取 $H=\lceil\delta+j\rceil-1$ 即可。若先求和再取整，误差参数变成 1。两个约定不能混用。

**推导线索**　PrimeReciprocalFloorSixthEnergyFejerBridge.lean 的 `moment_le_energy`。
