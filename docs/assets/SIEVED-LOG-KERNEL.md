# 只在可能有素数幂的位置插值，怎样缩短所需频带

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-s)　·　[55　筛后插值与短频带谱恢复](../INDEX.md#t55)

2026-12-18 · [数学资产库](../MATH-ASSETS.md) · [有限上界筛](SIEVE-OVERLAP.md) · [单段谱恢复](WEIL-SINGLE-BAND.md) · [分辨率下界](SIEVED-BAND-RESOLUTION.md)

## 1. 要隔开的点有哪些

原[逐原子反演](../research-quantum/PHASE-1-WEIL.md)把窗宽压到相邻整数的对数间隔以内。这里保留一整个短区间，只在可能有冯·曼戈尔特权的其他位置强制函数值为零。所需的小素数清单和可达到的精度都显式计入。

令 $M$ 充分大，$L=\log M$，对数均为自然对数，取

$$
L\log L\le W\le M^{1/3},\qquad
 z=W^{1/12},\qquad K=\lceil W/\log W\rceil .
$$

因而 $K\gg L$。在 $[2,2M]$ 的整数中取集合

$$
\mathcal A_z=\{m:P^-(m)>z\}\ \cup\
               \{p^j:p\le z,\ p\text{ 为素数},\ j\ge1\}.
$$

$P^-$ 表示最小素因子。用小于等于 $z$ 的素数筛出第一类，再放回第二类即可。无需判定大于 $z$ 的候选是否为素数。每个 $\Lambda(m)\ne0$ 的位置都在其中，含所有高次幂。

取 $2\le n\le M$，允许在构造前按 $n$ 选择

$$
0<h\le1/10,\qquad nh\le 2W .
$$

定义 $v_m=\log(m/n)/h$，并用 $\widehat f(s)=\int f(v)e^{isv}\,dv$。以下推导得到实函数 $f_n\in C_c^\infty(-1,1)$，满足

$$
\boxed{\quad f_n(0)=1,\qquad
       f_n(v_m)=0\quad(m\in\mathcal A_z,\ m\ne n).\quad} \tag{1}
$$

同一绝对常数 $C$ 下，对 $0\le j\le K$ 及 $|\Im s|\le1$ 有

$$
\|f_n^{(j)}\|_1+\|f_n^{(j)}\|_\infty\le e^{CK}(CK)^j,
 \qquad
 |\widehat f_n(s)|\le e^{CK}
       \min\{1,(CK/|s|)^K\}.                                  \tag{2}
$$

在零点取第一支。对每个固定 $A>0$ 取充分大的常数 $C_A$，则

$$
\int_{|s|\ge C_AK}|\widehat f_n(s)|\,ds\le e^{-AK},\qquad
 \int_{\mathbb R}|\widehat f_n(s)|\,ds\le e^{O(K)}.             \tag{3}
$$

式 (3) 中的积分取实轴。换回对数变量，所需半带宽为 $C_AK/h$。全部为纸面推导，待独立复核。

## 2. 控制节点数还不够

只保留 $0<|v_m|\le1$ 且 $m\in\mathcal A_z$ 的节点，记为 $\mathcal V_n$。对它们同时有

$$
d=|\mathcal V_n|\ll K,\qquad
 \sum_{v\in\mathcal V_n}\log(1/|v|)\ll K.                       \tag{4}
$$

第二式管住节点靠近中心产生的插值放大。只用最小间隔逐项估计会多出 $\log W$。

令 $N(r)$ 计 $0<|v_m|\le r$ 的节点，$0<r\le1$。它们满足 $0<|m-n|\le 4Wr$，故 $r<1/(4W)$ 时没有节点。$r<W^{-1/2}$ 直接用 $N(r)\le 8Wr$。对 $W^{-1/2}\le r\le1$，有

$$
N(r)\ll Wr/\log W+z.                                           \tag{5}
$$

事实上，第一类候选在长 $O(Wr)$ 的区间中避开每个 $p\le z$ 的一个剩余类。用[有限筛式 (1)、(2)](SIEVE-OVERLAP.md)，取 $D=\lfloor W^{1/16}\rfloor\le z$ 和单个调和因子 $H_D$，上界为 $O(Wr/\log W+D^6)$。这里 $D^6\le W^{3/8}$ 可吸收。第二类中固定一个底数，相邻幂之比至少为 2，而整个窗口两端之比至多 $e^{2h}<2$，故每个底数至多一次。由 $N(1)$ 及

$$
\sum_{v\in\mathcal V_n}\log(1/|v|)
   =\int_0^1 N(r)\frac{dr}{r}
   \ll\sqrt W+W/\log W+z\log W
$$

得 (4)。这个证明对落在整数上的窗口边界也适用。

## 3. 一个能直接写出的光滑插值核

取 $P_n(v)=\prod_{\xi\in\mathcal V_n}(1-v/\xi)$。在复圆盘 $|v|\le2$ 上，每个因子至多 $3/|\xi|$，由 (4) 有 $|P_n(v)|\le e^{C_0K}$。对 $|v|\le1$ 在半径 1 的圆上作柯西估计，得到

$$
|P_n^{(j)}(v)|\le e^{C_0K}j!\le e^{C_0K}K^j,\qquad 0\le j\le K .
$$

取非负光滑函数 $\eta$ 支撑在 $(-1/8,1/8)$，积分为 1。令 $b_K$ 为 $[-1/(8K),1/(8K)]$ 上的均匀概率密度，置

$$
g_K=\mathbf1_{[-1/2,1/2]}*\eta*b_K^{*K},\qquad f_n=P_n g_K .
$$

$g_K$ 支撑在 $[-3/4,3/4]$，在 $[-1/4,1/4]$ 上恒为 1。每次求导分配给一个不同的方窗，其分布导数的总变差为 $8K$。故 $j\le K$ 时，$\|g_K^{(j)}\|_\infty\le(8K)^j$。乘积求导即给 (1) 和 (2) 的第一式。

分部积分 $K$ 次，因 $|e^{isv}|\le e$，得到 (2) 的第二式。把它从 $C_AK$ 积到无穷即可得到 (3)。同样的证明适用于附加一个在复圆盘 $|v|\le2$ 内全纯、有界的因子，右边另乘其上界。这一项将用于处理显式公式的解析部分。

**复用范围。** 只要某组已知候选节点满足 (4)，第 3 节就可原样使用。筛法仅用来证明当前候选满足这两个约束。核的幅度预算为 $e^{O(K)}$，不能只记录频带宽度而略去这一项。
