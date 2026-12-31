# 用连续频率的 Gram 矩阵精确检测容量缺口

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-f)　·　[52　衍射、双谱与反射算子](../INDEX.md#t52)

[同专题](../MATH-ASSET-ATLAS.md#group-10)　·　[数学资产库](../MATH-ASSETS.md)

在 $H$ 个位置中允许集合 $U$，需 $1\le s\le H$ 个位置。令 $F_{tn}=H^{-1/2}e^{2\pi itn/H}$，$0\le t<s,0\le n<H$。令 $P_U$ 为坐标投影，$K=FP_UF^*$。则

$$
0\preceq K\preceq I,\qquad \dim\ker K=(s-|U|)_+ .
$$

因为 $F$ 行正交归一，选出的任意 $k\le s$ 列在前 $k$ 行形成非退化 Vandermonde 阵，秩恰为所需的较小者。若跳着取频率，模 4 取行 0、2 与列 0、2 就会退化。

**条件数警告。** 若 $U$ 恰为连续的 $s$ 点，取它们所在圆弧的中点 $\zeta$，多项式 $(z-\zeta)^{s-1}$ 的系数范数至少一。用共轭系数作试向量，各采样点评价值至多 $(\pi s/H)^{s-1}$，故最小特征值至多 $(s/H)(\pi s/H)^{2s-2}$。这给出满秩但近乎奇异的抽象例子，并未假定特定算术支撑一定连续。

**推导线索**　[QUANTUM-CRITICAL](../research-quantum/QUANTUM-CRITICAL.md) §1。
