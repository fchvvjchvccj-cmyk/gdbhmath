# 不用逐个还原成员，也能从强度读出指定偶数的配对数

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-h)　·　[52　衍射、双谱与反射算子](../INDEX.md#t52)

[同专题](../MATH-ASSET-ATLAS.md#group-10)　·　[数学资产库](../MATH-ASSETS.md)

设 $A=\{a\}\cup C$，所有 $x\in C$ 都比 $a$ 大且 $x-a$ 为奇数。记 $H=\sum_{x\in C}e^{2\pi i(x-a)\alpha}$，强度 $I=|1+H|^2$。写 $I'=I(\alpha+1/2)$，令 $J=(I-I')/2,\ K=(I+I')/2-1$。则

$$
J^2-2K=H^2+\overline H^2 .
$$

半周期平移使 $H$ 变号，故 $J=H+\bar H$ 且 $K=|H|^2$，展开得式。对偶数 $N>2a$，取频率 $N-2a$ 的系数，负频率部分没有贡献，得到 $A$ 中和为 $N$ 的有序对数，允许同一点两次。参考点与其他点的和为奇数，已经排除。

若求无序异点对，先减去中点 $N/2$ 的成员位再除二。例取 $A=\{2,3,5,7\}$，目标 10 的有序对有三对，异点无序对只有一对。零频与负频目标不能直接按此规则读取。

**推导线索**　[HOMOMETRIC](../research-diffraction/HOMOMETRIC.md) §2。
