# H　图与序列重构、周期级数

整理　**Le Cao**　·　[首页](../../README.md) · [总索引](../README.md) · [第四版目录](README.md)

[分册目录](README.md) · [新增和修订](changes.md) · [本批验收 7 题](H-verified.md)

## 先分清数据能识别的对象

**序列。** 在 $2\ne0$ 的整环上，[H01](../assets/PAIR-SEQUENCE.md) 使用无序端点对与指定连续窗口的平方和。对长度为 $n$ 的前缀表 $p$，数据允许的整体反向为 $i\mapsto p(n)-p(n-i)$。这项唯一性允许整体反向。

**树。** 两棵树对任意色数的正常染色生成多项式若相同，且第一棵树有不同顶点 $r,s$，使任一子集的大小及度数和共同决定其包含 $r,s$ 中几个顶点，则两树同构。充分条件之一为 $d(r)\ge d(s)$ 且 $d(r)+2d(s)>n+1$。双标记重构与度数和发生冲突时的做法见 [H04](../assets/PAIR-TREE.md)、[H05](../assets/PAIR-PEEL.md)。普通色对称函数对任意树的识别问题仍须另证。

**周期级数。** 设 $n=2^{u+1}3^{v+1}q$，$u,v\ge0$ 为整数，$q\ge5$ 为素数，$w=\varphi(n)/2$。若 $k\ge1$ 为整数，非零有理值 $n$ 周期序列 $f$ 满足 $f(-a)=(-1)^k f(a)$，且支撑模 $n$ 落在 $\{\pm1,\dots,\pm w\}$，则按自然顺序求和的 $\sum_{t\ge1} f(t)/t^k$ 收敛且非零。见 [H16](../assets/PAIR-PERIODIC.md)、[H17](../assets/PAIR-TOWERS.md)。更多模数和双伽马函数结论须核对 [H18](../assets/PAIR-ALIGNED.md) 至 [H21](../assets/PAIR-DIGAMMA.md) 各自的条件。[H22](../assets/PAIR-SIGNS.md) 另问所有位置都取正负一时，何时有普通顺序收敛且和为零的调和级数。

## 分篇索引

本卷共 22 篇。点击篇名查看完整证明、假设或算例。

### 本版新增

| 编号 | 研究文稿 | 版本 |
| --- | --- | --- |
| H01 | [无序前后缀和与窗口平方和，怎样恢复整条序列](../assets/PAIR-SEQUENCE.md) | 新增 |
| H02 | [只用一个独立集计数恢复任意带编号图](../assets/PAIR-GRAPH.md) | 新增 |
| H03 | [任意固定阶的无序整数表，一次对称乘积测量恢复](../assets/PAIR-HIGHER.md) | 新增 |
| H04 | [两个同名标记，四列计数恢复整棵树](../assets/PAIR-TREE.md) | 新增 |
| H05 | [度数和发生冲突时，怎样继续恢复树](../assets/PAIR-PEEL.md) | 新增 |
| H06 | [没有标记时，从两层计数分离不同装饰](../assets/PAIR-DECORATION.md) | 新增 |
| H07 | [读出一条边两端各自的度数与叶邻居数](../assets/PAIR-ADJACENT.md) | 新增 |
| H08 | [从普通色对称函数逐层读出路径长度和两端度数](../assets/PAIR-LENGTHS.md) | 新增 |
| H09 | [一次删点导数消去任意一对同度分枝的歧义](../assets/PAIR-DERIVATIVE.md) | 新增 |
| H10 | [一般图中的环、回路和平行路径](../assets/PAIR-NETWORK.md) | 新增 |
| H11 | [三阶展开恢复任意重数的分枝](../assets/PAIR-POLES.md) | 新增 |
| H12 | [给内路安排多长，才能从无标记统计找回主干](../assets/PAIR-CYCLOTOMIC.md) | 新增 |
| H13 | [任意固定小标签下，最长大标签的代价由禁差集合控制](../assets/PAIR-PACKING.md) | 新增 |
| H14 | [短区间余切独立性与二元整除计数的最优量级反演](../assets/PAIR-DIVISORS.md) | 新增 |
| H15 | [怎样用有限次秩检查覆盖所有正整数阶](../assets/PAIR-POWER.md) | 新增 |
| H16 | [连续半欧拉区间上的余切导数基与周期级数非消失](../assets/PAIR-PERIODIC.md) | 新增 |
| H17 | [三个素因子上的连续基与有限层归约](../assets/PAIR-TOWERS.md) | 新增 |
| H18 | [两个奇素数相差一个符号时的三因子连续基](../assets/PAIR-ALIGNED.md) | 新增 |
| H19 | [三个奇素因子的连续基与固定大小的剩余检验](../assets/PAIR-ODD.md) | 新增 |
| H20 | [固定两个奇素数后，三个任意幂次只需检查有限多个模数](../assets/PAIR-AXES.md) | 新增 |
| H21 | [不限制奇偶性的周期调和级数与连续双伽马函数基](../assets/PAIR-DIGAMMA.md) | 新增 |
| H22 | [全符号周期的零调和和：任意奇部的构造和反向判定](../assets/PAIR-SIGNS.md) | 新增 |

[返回分册目录](README.md)
