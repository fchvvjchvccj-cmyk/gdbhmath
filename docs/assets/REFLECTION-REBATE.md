# 删点破坏定和数对时怎样扣回重复损失

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-r)　·　[43　定长和值与多组分配](../INDEX.md#t43)

[同专题](../MATH-ASSET-ATLAS.md#group-1)　·　[数学资产库](../MATH-ASSETS.md)

有限整数集 $A$ 上数和为 $q$ 的无序异数对。令 $D=\{x\in A:q-x\in A,\ 2x\ne q\}$，删点集 $E\subset A$。删后对数恰为

$$
|D|/2-|E|+|E\setminus D|+\tfrac12|D\cap E\cap(q-E)|.
$$

因为反射在 $D$ 上拆成二元轨道。删一端只破坏一次，删两端应退回一次，轨道外的删除全额退回。这样多个预留区间可以先取并再计费，避免屡次扣回同一对。

若 $A=[a,b]$，初始数为 $\lfloor(|A|-|q-a-b|)_+/2\rfloor$。若 $E$ 包含区间 $[u,v]$，仅看这段内部的中心与双删，就可至少退回 $\lceil(v-u+1-|q-u-v|)_+/2\rceil$，其中奇数余项正来自中心。

**检验。** $A=[1,9],q=10$，删 $4,5,6$。初始四对，只有一对受损，中心与双删各退回一次。允许重复用同一个数的表示须另计中心。

**推导线索**　[RESEARCH-THRESHOLD](../RESEARCH-THRESHOLD.md) §2.3。
