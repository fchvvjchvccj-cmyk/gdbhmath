# 一条分组路径能保证哪些配额

整理　**Le Cao**　·　[首页](../../README.md) · [总索引](../README.md) · [B57　有限选择、整数配额与极小配平](../five-research/B.md)

[多套分组](RAINBOW-RELAY.md) · [全色面](RAINBOW-RELAY-FACES.md) · [最小破坏价](RAINBOW-RELAY-COVER.md) · [配额范围](RAINBOW-RELAY-RANGE.md) · [四间距实例](RAINBOW-RELAY-MIRROR.md) · [用法](RAINBOW-RELAY-EXAMPLES.md) · [复核记录](../worklog/2026-12-29-mixed-quotas.md)

## 1 把实际需求与分组检查分开

记行集为 $I$，每行需求为正整数，$a(S)=\sum_{i\in S}a_i$，禁用预算为非负整数 $d$。对一族可能的 $(a,d)$，预先给一个非空行组上界表 $H$，满足

$$
a(S)+d\le H(S)\qquad(\varnothing\ne S\subseteq I). \tag{1}
$$

$H$ 是用来检查分组的目标，$H_M$ 是某套分组实际能提供的位置数。两者的定义不同。

**定理 1。** 固定两个行组族 $\mathcal R,\mathcal L$。若有一列分组 $M_0,\ldots,M_n$ 满足以下条件，则 (1) 中每个需求向量、预算及预算内任意一份名单，都至少留下一套可用分组。

* 首套对所有 $S\in\mathcal L$ 满足 $H_{M_0}(S)\ge H(S)$。末套对所有 $S\in\mathcal R$ 满足同一要求。
* 在两族以外的每个非空行组上，所有分组都满足该要求。
* 每一步 $j<n$，对 $S\in\mathcal R$ 和 $T\in\mathcal L$ 要求 $S\cap T=\varnothing$，并给出两套相应位置的[交叠图点覆盖](RAINBOW-RELAY.md)，大小为 $c$，满足

$$
H(S\cup T)+c\le H_{M_j}(S)+H_{M_{j+1}}(T)+1. \tag{2}
$$

**证明。** 三条位置供给要求使首套实际短缺只能来自 $\mathcal R$，末套只能来自 $\mathcal L$，中间也只能来自这两族。若相邻两套同时发生所指短缺，损失的位置数之和至少是

$$
H_{M_j}(S)+H_{M_{j+1}}(T)+2-a(S)-a(T)
 \ge 1+c+d.
$$

而给定覆盖使该和至多是 $c+d$。沿路径由首至尾不可能始终短缺。$\square$

## 2 每一行已有最低需求时

设 $b_i\le a_i$，$a(I)+d+h\le M$，其中 $h\ge0$。则

$$
a(S)+d\le M-h-b(I\setminus S). \tag{3}
$$

若只需保护一个左端行组 $S$ 和一个右端行组 $T$，还可用特别的端点上界。例如左端位置数至少为 $L+\min(h,l)$。当

$$
a(I)+a(S)+2d\le M+L,\qquad M\le L+2l+b(I\setminus S)+1,
$$

且 $h=M-a(I)-d$ 时，左端就够。事实上第一式给 $a(S)+d\le L+h$。若 $h>l$，则 $h\ge l+1$，代入 (3) 得 $a(S)+d\le L+l$。右端同理。于是沿途普通行组和相邻交叠只需用 (3) 检查一遍。详见 RelayRange。

## 3 各类数量接近时的通用上界

给每一行一个非负整数偏差 $z_i$。假定对某个公共基数 $m$ 有 $m\le a_i\le m+z_i$。若全体偏差同为 $\Delta$，取最小需求为 $m$ 即得到极差至多 $\Delta$ 的情形。记 $n=|I|$，参考组 $W\subseteq I$ 有 $r$ 行，目标组 $S$ 有 $k$ 行，且

$$
a(I)+d\le T,\qquad a(W)+d\le Y.
$$

**定理 2。** 当 $r\le k$ 时，

$$
(n-r)(a(S)+d)\le (k-r)T+(n-k)\big(Y+z(S\setminus W)\big). \tag{4}
$$

若 $r<n$ 可除以 $n-r$ 向下取整。参考组与目标组不必互相包含。对任意整数 $w\ge0$，下列两式一起也足以推出 $a(S)+d\le b$。

$$
T\le b+(n-k)(w+1),\qquad Y+(k-r)w+z(S\setminus W)\le b. \tag{5}
$$

**证明。** 记 $x=a(S)+d$。从总量中扣去组外每行的最低数，得 $x+(n-k)m\le T$。在 $S,W$ 的差额中把公共项消去，给 $S\setminus W$ 用上界，给 $W\setminus S$ 用下界，得 $x\le Y+(k-r)m+z(S\setminus W)$。前一式乘 $k-r$，后一式乘 $n-k$ 再相加就是 (4)。按 $m\ge w+1$ 与 $m\le w$ 分开即得 (5)。$\square$

## 4 只有一个参考组时的精确最大值

有时 (4) 向下取整仍偏大。这里给出一个能直接取等的整数计算。固定 $d$，仅施加本节前述的全体上界、参考组上界和逐行宽度，公共基数允许取任意正整数。令

$$
\mathcal M=\{m\ge1: nm+d\le T,\ rm+d\le Y\}.
$$

若 $\mathcal M=\varnothing$ 就没有这样的需求。否则，**对任一非空 $S$，不要求 $r\le k$**，精确最大值为

$$
\max_{m\in\mathcal M}
 \min\{km+d+z(S),\ T-(n-k)m,\ Y+(k-r)m+z(S\setminus W)\}. \tag{6}
$$

**取等证明。** 固定合格的 $m$，先令各行全取 $m$。只增加 $S$ 内的行，令 $U=T-d-nm$、$V=Y-d-rm$。可以增加的总数至多是

$$
\min\{U,\ z(S\setminus W)+\min(V,z(S\cap W))\}.
$$

先把增量放到 $S\setminus W$ 内，达到各行偏差上限或用完整体余量为止。若尚有余量，再往 $S\cap W$ 内放，直至受三种容量之一限制。每行增量在整数区间内任取，因此可达到上式。把基数加回即为 (6)。三条仿射函数的下包络是凹的，检查区间端点与区间内每个交点相邻的整数就足够。

**整数界严格改进的例子。** 取 $n=5$，$W=\{1\}$，$S=\{1,2,3\}$，$d=0$，$T=30$，$Y=6$，统一偏差为 3。式 (4) 只给出 21。式 (6) 中的两项 $30-2m$ 与 $12+2m$ 在 $m=4.5$ 相交。若 $m\le4$，后一项至多为 20。若 $m\ge5$，前一项至多为 20。需求 $(6,7,7,5,5)$ 达到 20，所以最大值恰为 20。

## 5 与四行实例的衔接

对[四间距镜像素数](RAINBOW-RELAY-MIRROR.md)，取 $\mathcal R=\{\{24\}\}$，$\mathcal L=\{\{6\},\{12\}\}$。高配额区域使用 (3)，极差受限的区域使用 (4)，在两条相邻条件之间还利用一项联合上界。按照剩余位置数分层，每层只需检验一条长度至多八套的路径。

RelayEnvelope 证明定理 1，RelayWidths 证明定理 2 和分界数判据。RelayBand 把四行实例化为有限上界表。第 4 节为纸面证明。
