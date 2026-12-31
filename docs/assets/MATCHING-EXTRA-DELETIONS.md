# 分拆匹配允许多删点后的精确判别距离

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-m)　·　[10　共享支撑下的量子判别](../INDEX.md#t10)

2026-12-16 · [数学资产库](../MATH-ASSETS.md) · [原匹配篇式 (6)](PRIME-STATE-MATCHINGS.md) · [等质量定理](EQUAL-MASS-DELETIONS.md) · [素数态应用](PRIME-STATE-THRESHOLDS.md)

## 1. 两份起原公式不变

原态是 $P$ 个点的均匀纯态，图有 $r$ 条互不相交的普通边、$l$ 个必须删除的自环点、$h=P-2r-l$ 个孤立点。令 $s=h+r>0$。保留任意非空独立集 $I$，收到 $m$ 份同一个等幅条件态。删法可随机，统一检验不知道删法。记 $D_{{\rm del},m}$ 为原态和允许混合的最小迹距离，$D_{{\rm max},m}$ 为只准保留 $s$ 个点时的距离。

所有极大独立集都保留全部孤立点、每条边恰选一端。对每条边独立等概率选端点，由对称性，任一极大集与随机极大集的交集大小均为 $s-J$，其中 $J\sim\operatorname{Bin}(r,1/2)$。因此[等质量篇](EQUAL-MASS-DELETIONS.md)的向量凸包最优性条件逐项取等。对每个 $m\ge2$，

$$
\boxed{\displaystyle
 D_{{\rm del},m}=D_{{\rm max},m}
     =t(A_m,B_m),\quad
 A_m=(s/P)^m,\qquad B_m=\mathbb E(1-J/s)^m,} \tag{1}
$$

其中 $t(A,B)=(1-B+\sqrt{(1+B)^2-4A})/2$。原匹配篇只给了恰删最少的精确值。这里的扩充包括只留单点的删法，没有令算法预先知道保留数。若全图无边则距离为零。

## 2. 一份时的分界

若 $r=0$，只需排除自环，距离为 $\sqrt{l/P}$。若 $h=0$ 且 $r>0$，原式 $t(A_1,B_1)$ 仍准。一般取 $rh>0$，写

$$
x=\sqrt{r/s},\quad t=t(A_1,B_1),\quad
 A_1=s/P,\quad B_1=1-r/(2s).
$$

则

$$
\boxed{\displaystyle
 D_{{\rm del},1}=t\quad\Longleftrightarrow\quad
 t\ge x(1+x)/2.} \tag{2}
$$

严格低于阈值时，最坏混合只需两族。第一族保留所有孤立点并每边留一端。第二族删掉全部孤立点并每边留一端。两族内部各自对所有方向均匀抽样。

**证明。** 先取第一族的最优测试向量。将坐标整体乘 $\sqrt P$，其在孤立点和普通端点上分别等于

$$
c=1-1/(t+B_1),\qquad d=1-1/(2(t+B_1)).
$$

自环位为 1。由 $t+B_1\ge1$ 有 $0\le c\le d$。任一删法若保留 $u$ 个孤立点和 $k$ 个不同边的端点，重叠略去公共系数后为

$$
\frac{cu+dk}{\sqrt{u+k}},\qquad 0\le u\le h,\quad0\le k\le r,\quad u+k>0.
$$

对 $k$ 单调不减，故取 $k=r$。余下关于 $u$ 的导数与 $cu+(2c-d)r$ 同号，只需比较 $u=0,h$。这也直接处理了 $h=0$ 的情形。两端比较得

$$
\sqrt r\,d\le (hc+rd)/\sqrt s
 \quad\Longleftrightarrow\quad x(t+B_1-1/2)\le t .
$$

用 $0<x<1$ 消去 $1-x$ 即 (2)，必要性来自[扩充判据](EQUAL-MASS-DELETIONS.md)式 (2)。

## 3. 低于阈值时的显式值

令 $z=x/(1+x)$，$K=hz^2+2r$，$H=hz+2r$。在 $t<x(1+x)/2$ 时，$D_{{\rm del},1}$ 恰是下列矩阵的最大特征值

$$
\boxed{\displaystyle
 \begin{pmatrix}
 (H^2/P-r)/K & H\sqrt l/(P\sqrt K)\\
 H\sqrt l/(P\sqrt K)&l/P
 \end{pmatrix}.} \tag{3}
$$

无自环时右下角可省去，答案为 $2x(1+x)/((1+x^2)(3+x))$。

**为什么只混合两族便够。** 以权 $\alpha$ 选第一族，其余选第二族，得替代混合 $\sigma_\alpha$。原态记 $\rho$。$\rho-\sigma_\alpha$ 的正特征值 $t_\alpha$ 为单根且始终为正，因为投影到原态至少给优势 $1-s/P$。其特征向量可用 $(t_\alpha I+\sigma_\alpha)^{-1}\mathbf1$，随 $\alpha$ 连续。由置换对称性，孤立和普通坐标各为常数 $c_\alpha,d_\alpha$。在 $\alpha=0$，这两值是 $1/t_0,1/(t_0+1/2)$，故 $c_0>z d_0$。在 $\alpha=1$，二者与上一节的 $c,d$ 成同一正比例，且 $c_1<z d_1$。故某个内点有 $c_\alpha=z d_\alpha$。此时

$$
t_\alpha c_\alpha+\alpha(h c_\alpha+r d_\alpha)/s=1
$$

保证两坐标皆正。于是上一节的极值论证适用，两族重叠相同且最大。这个投影和混合已互为最优。

在孤立点取 $z$、全部普通端点取 1、自环取 0 的向量长度为 $\sqrt K$。归一化后与自环上的单位常数向量组成正交基。最优特征向量落在此空间中。每种极端删法与第一基向量的重叠为 $\sqrt{r/K}$，与第二个重叠为 0。压缩 $\rho-\sigma_\alpha$ 即得 (3)。由于包含原矩阵的最大特征向量，压缩保留最大特征值。

**例子。** $P=3,r=h=1,l=0$ 时 $x=1/\sqrt2$。仅准最大集时 $t=(1/4+\sqrt{19/48})/2<1/2$，阈值 $x(1+x)/2>1/2$。允许多删后 (3) 严格小于 $t$。这也给[等质量定理](EQUAL-MASS-DELETIONS.md)中副本数不能降到 1 的例子。全篇为纸面推导。
