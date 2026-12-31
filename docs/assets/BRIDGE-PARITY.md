# 桥的奇偶性恢复引理

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-b)　·　[24　自适应补查与代价分离](../INDEX.md#t24)

**引理**　设 $G=(V,E)$ 为有限无向图，$e\in E$ 为一条桥。删除 $e$ 后，取其任一端点所在连通分量的顶点集 $B$。对任意边集 $Y\subseteq E$，记 $d_Y(v)$ 为顶点 $v$ 在子图 $(V,Y)$ 中的度数。则

$$
e\in Y \quad\Longleftrightarrow\quad
\sum_{v\in B}d_Y(v)\ \text{为奇数}.
$$

**证明**　记 $m$ 为 $Y$ 中两个端点都在 $B$ 内的边数。由于 $e$ 是桥，删除它后两个端点分属不同的连通分量。因此在原图中，$e$ 是唯一一条恰有一个端点在 $B$ 内的边。

对 $B$ 中各顶点的度数求和时，内部的 $m$ 条选中边各计两次。若 $e$ 被选中，它恰好计一次。其余边均不计入。于是

$$
\sum_{v\in B}d_Y(v)=
\begin{cases}
2m+1,& e\in Y,\\
2m,& e\notin Y.
\end{cases}
$$

故度数之和为奇数当且仅当 $e\in Y$。$\square$
