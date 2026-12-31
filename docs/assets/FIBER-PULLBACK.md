# 非恒定有理读数拉回有限异常集的成本

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-f)　·　[49　有限查询、逐位运算与批量检验](../INDEX.md#t49)

[同专题](../MATH-ASSET-ATLAS.md#group-7)　·　[数学资产库](../MATH-ASSETS.md)

域上多项式 $a,b$ 的次数至多 $G$，$b$ 非零，且对任意常数 $y$ 都有 $a-yb$ 非零。若非零多项式 $f$ 的次数为 $D$，则满足

$$
\exists y,\quad f(y)=0,\quad a(x)=yb(x)
$$

的不同 $x$ 至多 $GD$ 个。每个根 $y$ 给出至多 $G$ 个 $x$，对至多 $D$ 个不同根取并即可。允许重根，甚至允许 $a,b$ 同时为零。若真正取商，只会剔除候选。

**更紧的读法。** 若所有 $a-yb$ 共享次数 $c$ 的公因子，先把它的零点一次计入，余下每个根只需 $G-c$ 的预算，得到 $c+(G-c)D$。当 $f$ 没有域内根时直接取零。

作为[首次偏离计数](EXCEPTION-PATH.md)的子程序，读取 $a/b$ 后再判零，需把分母为零导致的单独分支另外处理。

**推导线索**　RaceCoupledRoots.lean 的 `rational`。
