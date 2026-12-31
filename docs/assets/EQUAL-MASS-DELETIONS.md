# 共同删法的多份副本，何时只看极大保留集就够了

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-e)　·　[10　共享支撑下的量子判别](../INDEX.md#t10)

2026-12-16 · [数学资产库](../MATH-ASSETS.md) · [原支撑判别](SUPPORT-STATE-TESTS.md) · [分拆匹配应用](MATCHING-EXTRA-DELETIONS.md) · 纸面推导，待独立复核

## 1. 一个共同内积的有限公式

设 $a$ 为单位向量，$\psi_i$ 为有限个单位向量。可选相位使 $\langle a,\psi_i\rangle=\sqrt A$，$0<A<1$，且每对 $\langle\psi_i,\psi_j\rangle$ 都是非负实数。令 $D$ 为 $aa^*$ 到 $\{\psi_i\psi_i^*\}$ 凸包的最小迹距离，迹距离取迹范数的一半。由[支撑篇式 (1)](SUPPORT-STATE-TESTS.md)的纯态判别论证，等先验的统一最优成功率是 $(1+D)/2$。下文直接给出最优测量。

先在**向量**凸包中找最短向量 $v=\sum_i\pi_i\psi_i$。写

$$
B=\|v\|^2=\min_{\pi_i\ge0,\ \sum\pi_i=1}\sum_{i,j}\pi_i\pi_j
                       \langle\psi_i,\psi_j\rangle,\qquad A\le B\le1.
$$

则

$$
\boxed{\displaystyle
 D=t(A,B)=\frac{1-B+\sqrt{(1+B)^2-4A}}2.} \tag{1}
$$

等价地 $(1-t)(t+B)=A$，$t>0$，$t+B\ge1$。令 $C=t+B$，$w=a-(\sqrt A/C)v$。测到 $ww^*/\|w\|^2$ 时猜原态。最坏混合可取 $\sigma=\sum_i\pi_i\psi_i\psi_i^*$。

**证明。** 令 $g_i=\langle v,\psi_i\rangle$。沿向量凸包中的线段求导得 $g_i\ge B$，正权点全部等号。又 $g_i\le1$。于是

$$
\langle a,w\rangle=t,\qquad
 0\le\langle\psi_i,w\rangle=\sqrt A(1-g_i/C)\le \sqrt A\,t/C .
$$

正权点给上端。代回得 $(aa^*-\sigma)w=tw$。差矩阵在 $a^\perp$ 上非正且迹为零，故迹距离恰为 $t$。上述投影对每个替代态的接受概率都不超过对 $\sigma$ 的接受概率，因而确实统一最优。这也说明共同内积条件下只需解一个凸二次最小化，无须假定支撑有传递对称群。

**扩充判据。** 加入其他单位向量 $\psi$ 后，$D$ 不变当且仅当每个新向量都满足

$$
|\langle w,\psi\rangle|\le\sqrt A\,t/C . \tag{2}
$$

充分性来自同一投影。若某一项越界，在 $\sigma$ 中以权 $\epsilon$ 混入该纯态。最大特征值为单根，其右导数是
$(\langle w,\sigma w\rangle-|\langle w,\psi\rangle|^2)/\|w\|^2<0$。因此小量混合严格降低距离。允许新混态时把平方重叠改成相应期望即可。

## 2. 等质量支撑的闭包定理

取基准单位向量 $a_0$，坐标质量 $p_x=|a_0(x)|^2>0$，记 $p(I)=\sum_{x\in I}p_x$。设所有按包含关系极大的合法保留集 $I$ 都有相同质量 $p(I)=s\in(0,1)$。给定 $m$ 份，原态向量 $a=a_0^{\otimes m}$，只删点的替代向量为

$$
\psi_I=(P_I a_0/\sqrt{p(I)})^{\otimes m}.
$$

要求全部副本共用同一删法。极大集之间的 Gram 矩阵为 $(p(I\cap K)/s)^m$，且 $A=s^m$。

**定理。** 只要 $m\ge2$，将所有极大集的任意非空子集也纳入替代族，距离仍由极大集的 (1) 给出。更精确地，对 $J\subseteq I$，$p(J)=xs$，$0<x\le1$，

$$
\boxed{\quad
 0\le\langle\psi_J,w\rangle
 \le x^{m/2-1}\langle\psi_I,w\rangle .\quad} \tag{3}
$$

**证明。** 对按最优 $\pi$ 抽到的极大集 $K$，记 $y=p(I\cap K)/s$，$z=p(J\cap K)/p(J)$。有 $x(1-z)\le1-y$。函数 $u\mapsto1-(1-u)^m$ 递增、凹、在零点为零，故

$$
x(1-z^m)\le1-y^m.
$$

对 $K$ 取期望，利用 $C\ge1$，得 $0\le C-\mathbb E z^m\le(C-\mathbb E y^m)/x$。直接代入

$$
\langle\psi_J,w\rangle
 =x^{m/2}\frac{\sqrt A}{C}(C-\mathbb E z^m).
$$

即得 (3)。$m\ge2$ 时 $x^{m/2-1}\le1$，再用 (2)。若 $m>2$，对真子集给出严格的上界余量。$m=1$ 时同一证明中的指数为负，[单份反例](MATCHING-EXTRA-DELETIONS.md)说明结论确会失败。

## 3. 可以直接复用的情形

* 若每个互不相交的块必须保留固定个数，块内各点等权，另有必删和自由位置，则所有极大集等质量。若每块最多保留一个且各块独立，均匀选代表使不同极大集的内积行和相同，直接取均匀 $\pi$。
* 更一般地，即使保留规则没有对称性，选择任意候选 $\pi$，检查各 $g_i\ge B$ 即可认证最优性。只知道各坐标保留概率通常不足以算 $B$，因为 $m>1$ 时还需交集的 $m$ 次矩。
* 若设整体质量 $s=1$，原态已在合法族内，距离为零。若允许在保留集上重分配振幅，或不同份使用不同支持，(3) 的内积表达不再适用。三类改权承诺的区别见[纠缠篇](MATCHING-ENTANGLEMENT.md)。
