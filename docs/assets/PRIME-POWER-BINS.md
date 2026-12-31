# 只数普通素数，单列高次幂，仍能夹住对数质量

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-p)　·　[50　素数幂计数与数值证书](../INDEX.md#t50)

[同专题](../MATH-ASSET-ATLAS.md#group-8)　·　[数学资产库](../MATH-ASSETS.md)

在 $1\le l\le r$ 的任意整数子集中，对每个素数幂 $p^a$ 计 $\log p$。设子集中普通素数个数为 $m$，高次幂的底数对数之和为 $H$。总质量 $F$ 满足

$$
m\log l+H\le F\le m\log r+H,\qquad
\text{区间宽度}\le m(r-l)/l .
$$

第一步由单调性，第二步用 $\log(1+t)\le t$。若只能给出 $H$ 的有理区间，宽度再加该区间长度。各剩余类可独立求和，区间交界处的跳点须只归入一边。

**怎样分配精度。** 已知 $m\le M$，希望普通素数项不确定度至多 $\varepsilon$，取 $M(r-l)\le\varepsilon l$ 即够。空类无需读端点。例取 $[8,13]$，普通素数为 11、13，另外 8、9 分别贡献 $\log2,\log3$。若将 8 当作一枚普通素数计 $\log8$，区间下界就可能失真。

**推导线索**　Task99CountCore.lean 的 `Bin.mass`。
