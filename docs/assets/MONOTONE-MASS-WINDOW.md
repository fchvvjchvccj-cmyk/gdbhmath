# 用两个交叉端点控制全窗的平方根误差

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-m)　·　[50　素数幂计数与数值证书](../INDEX.md#t50)

[同专题](../MATH-ASSET-ATLAS.md#group-8)　·　[数学资产库](../MATH-ASSETS.md)

设 $F$ 非负非减，$0<l\le r$，$0\le L\le F(l)$，$U\ge F(r)$，$d>0,C\ge0$。只要

$$
(dU-l)_+^2\le C^2d^2l,\qquad(r-dL)_+^2\le C^2d^2r,
$$

就对全窗有 $|F(x)-x/d|\le C\sqrt x$。

**两侧的最坏点不同。** 偏高方向用 $U/\sqrt x-\sqrt x/d$，它随 $x$ 下降。偏低方向用 $\sqrt x/d-L/\sqrt x$，它随 $x$ 上升。分别在左端和右端代入并乘以正数后，只需检查正部。若 $F$ 只在离散点列定义，相同论证仍然成立。

**实现时的差别。** 自然数截断减法正好给出正部。改用有符号整数时先取正部再平方，否则本来自动满足的一侧会出现额外限制。把所有输入按公共尺度化为整数时，$L$ 向下取整、$U$ 向上取整。常数 $d$ 和端点在这一步保持精确。若 $C$ 也需近似，为认证原目标应向下取整。

**推导线索**　Task99Arithmetic.lean 的 `massWindowOK`、Task99Grid.lean 的 `checkGrid_sound`。
