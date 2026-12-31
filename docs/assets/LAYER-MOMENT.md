# 大值计数到截断高阶矩的三种临界行为

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-l)　·　[46　六阶能量、碰撞计数与格点](../INDEX.md#t46)

[同专题](../MATH-ASSET-ATLAS.md#group-4)　·　[数学资产库](../MATH-ASSETS.md)

有限列 $0\le u_i\le B$，$B>0$。假设 $1\le z\le Z$ 时 $\#\{i:u_i>B/z\}\le Rz^\alpha$。对任意 $p>0$，

$$
\sum_{u_i>B/Z}u_i^p\le RB^p\left[Z^{\alpha-p}+p\int_1^Z z^{\alpha-p-1}\,dz\right].
$$

对每个过线值从底座 $(B/Z)^p$ 积起，余下写成从 $B/Z$ 到该值的 $pt^{p-1}$ 积分。交换有限和与积分并令 $z=B/t$ 即得。底座项不能丢，否则一批贴近阈值的值会被低估。

**临界点。** 当 $\alpha<p$ 时括号有统一上界，当 $\alpha=p$ 时为 $1+p\log Z$，当 $\alpha>p$ 时为幂次增长。原型 $u_i=v_i^2,\alpha=7,p=6$ 给出 $(7Z-6)RB^6$。这是在整个实阈值区间均有计数上界时得到的常数。只有二进端点时要另计分层损失。

**推导线索**　PrimeReciprocalFloorSixthEnergyTaylorLevels.lean 的 `tail_bound`。
