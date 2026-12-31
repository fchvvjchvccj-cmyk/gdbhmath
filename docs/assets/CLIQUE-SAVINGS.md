# 完全子超图分拆的精确节省量

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-c)　·　[44　横截、有限域染色与超图分拆](../INDEX.md#t44)

[同专题](../MATH-ASSET-ATLAS.md#group-2)　·　[数学资产库](../MATH-ASSETS.md)

$r$ 一致超图有 $m$ 条边，允许部件为单边或 $r+1$ 点上的完整 $r$ 图，要求每边恰用一次。记 $\nu$ 为边不交大团的最大个数，$\tau$ 为击中所有大团所需的最少边数。最少部件数为

$$
P=m-r\nu,\qquad \nu\le\tau\le(r+1)\nu .
$$

每个大团用掉 $r+1$ 边，净省 $r$ 件。任何打包都能用剩余单边补全，每个分拆取出大团也确为打包。打包中每团要单独被击中，极大打包的全部边又能击中所有团，故得夹界。

**与极值数的接口。** 记同顶点数下无大团的最大边数为 $E$。删除击中集后 $m-\tau\le E$。若能证 $\tau\le r\nu$，便有 $P\le E$。单用极大打包则只能得到 $P\le E+\nu$。要缩小这一项，可以尝试[配对覆盖](PAIR-COVER-DUAL.md)。若允许部件重叠，节省等式便失去根据。

**推导线索**　ErdosP719Reductions.lean 的 `packing_of_partition`。
