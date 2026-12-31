# 多个稀疏分拆目标的素数态，达到固定成功率需要多少份

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-p)　·　[10　共享支撑下的量子判别](../INDEX.md#t10)

2026-12-16 · [数学资产库](../MATH-ASSETS.md) · [多目标单份结果](PRIME-STATE-COST.md) · [匹配的联合态](MATCHING-ENTANGLEMENT.md) · [可分极限](MATCHING-PRODUCT-LIMIT.md)

## 1. 三条判别曲线

设 $P=\pi(2X)$，原态为 $2X$ 以内全部素数的均匀纯态的 $m$ 份副本。写 $L=\log(2X)$、$F(N)=N/\varphi(N)$。给定公开的一组 $K$ 个不同偶数 $\mathcal A\subset[X,2X]$，假设对固定 $c_0>0$ 有

$$
S_N=\{p\in\mathbb P:N-p\in\mathbb P\},\quad
 |S_N|\ge c_0 XF(N)/L^2\quad(N\in\mathcal A),\qquad
 K\lambda_K=o(L),\quad\lambda_K=1+\log\log(3X/K).
$$

以 $p+q\in\mathcal A$ 连边，计入自环。替代者须在同一个独立集上制备输入，允许对选择作经典混合。采用[四种输入承诺](MATCHING-ENTANGLEMENT.md)，检验方可联合测量。设

$$
f=\frac1P\sum_{N\in\mathcal A}|S_N|,\qquad mf\to\lambda\in(0,\infty).
$$

**推论。** 对每一列满足以上假设的目标，最优等先验成功率趋于 $(1+T)/2$，其中 $T$ 取下表相应值。记 $t(A,B)=(1-B+\sqrt{(1+B)^2-4A})/2$。

| 输入承诺 | 距离极限 |
| --- | --- |
| 保留点等幅，可多删 | $T_D(\lambda)=t(e^{-\lambda/2},e^{-\lambda/4})$ |
| 同一改权态的独立副本，或各因子可不同的可分态 | $T_P(\lambda)=\min_{1\le c\le2}t(e^{-\lambda(1+(c-1)^2)/2},e^{-\lambda c^2/4})$ |
| 允许任意联合态 | $T_J(\lambda)$ 为 $\mathbb E_{N'\sim{\rm Pois}(\lambda)}(T_J+2^{-N'})^{-1}=1$ 的正根 |

对每个固定 $\lambda>0$，$T_J(\lambda)<T_P(\lambda)<T_D(\lambda)$。可分与相同副本在有限样本下也相等，见[对称纯态判别](SYMMETRIC-PRODUCT-TESTS.md)。以下为纸面推导，使用项目的有限筛估计。

## 2. 从真实分拆图取出一个匹配

[删点代价篇第 2、3 节](GOLDBACH-OVERLAP-COST.md)给出

$$
|S_N|\ll XF(N)/L^2,\qquad
 \left|S_N\cap\bigcup_{M\in\mathcal A,\ M\ne N} S_M\right|
 \ll_{c_0}|S_N|\,K\lambda_K/L .
$$

由素数定理、$K\le L$ 和 $F(N)\ll1+\log\log(3X)\ll\lambda_K$ 得 $K/L\ll f\ll K\lambda_K/L=o(1)$。去掉有公共端点的整条边，每个目标损失的普通端点数至多为该目标公共端点数的两倍。另去掉至多 $K=o(fP)$ 个自环。剩余的每条边在原图都是一个独立的连通分量。记其总数为 $r$，其余非孤立顶点占全表比例为 $\delta$，则

$$
2r/P=(1-o(1))f,\qquad r\to\infty,\qquad \delta=o(f).
$$

下界只要求破坏这 $r$ 条边，将其他顶点全算作孤立点。这放宽了替代族。上界先删掉那 $\delta P$ 个顶点，余下图恰为 $r$ 条边和一些孤立点。此时合法的替代态嵌回全表后仍然合法，等幅删点也保持等幅。两个原态的迹距离是 $\sqrt{1-(1-\delta)^m}\le\sqrt{m\delta}=o(1)$。因此，若 $D(P',r)$ 表示相同承诺和份数下的无自环匹配距离，

$$
D(P,r)\ \le\ D(\mathcal A)\ \le\
 D(P(1-\delta),r)+\sqrt{1-(1-\delta)^m}.
$$

两端匹配的 $m\cdot 2r/P'$ 均趋于 $\lambda$。[联合态和纠缠差距](MATCHING-ENTANGLEMENT.md)、[可分极限](MATCHING-PRODUCT-LIMIT.md)及[等幅公式](MATCHING-EXTRA-DELETIONS.md)给出表中各值。这里 $\sqrt{m\delta}=o(1)$ 足够。若求单份改权距离的 $f$ 级首项，需要[另一个上界](PRIME-STATE-COST.md)。

## 3. 从极限反解样本常数

取成功率 $2/3$，令 $m_i$ 为达到该值的最少份数，$i=D,P,J$。则

$$
\boxed{\displaystyle
 m_i=(\lambda_i+o(1))/f,\qquad T_i(\lambda_i)=1/3,
 \qquad 0<\lambda_D<\lambda_P<\lambda_J.} \tag{1}
$$

其中

$$
\lambda_D=4\log\frac{3}{1+\sqrt3}.
$$

确实令 $B=e^{-\lambda/4}$，则 $A=B^2$，解 $(2/3)(1/3+B)=B^2$ 即可。可分情形也只需解[一元极小条件](MATCHING-PRODUCT-LIMIT.md)与 $T=1/3$。

**根为何唯一。** 对联合态，用泊松变量相加耦合可见在每个固定正参数处，表中期望随 $\lambda$ 严格增加，故正根严格增加。由参数两侧夹逼得连续性。$\lambda$ 趋于 0 或无穷时，对固定 $t>0$，期望分别趋于 $1/(t+1)$ 或 $1/t$，故根分别趋于 0、1。

对另外两类，沿用可分极限篇的 $A,B,T$，取 $\beta=\lambda/2$。固定 $1\le c\le2$，求导得

$$
(2T+B-1)\partial_\beta T
 =(1-T)\left((1+(c-1)^2)T+\frac{(c-2)^2}2 B\right)>0.
$$

在紧区间取最小保持连续和严格递增。严格性可在较大参数的极小点比较两次取值。两端极限 0、1 对 $c$ 一致。于是三类各有唯一根，顺序由第 1 节严格不等式得到。

各类多一份时都可丢弃最后一份，得到原承诺允许的输入，所以最优成功率随份数不减。对 $0<\epsilon<\lambda_i$，在 $(\lambda_i\pm\epsilon)/f$ 附近取整分别应用第 1 节，夹住最少份数后令 $\epsilon\downarrow0$ 得 (1)。同一论证可把目标值替换为任意固定 $p_*\in(1/2,1)$，方程右边相应为 $2p_*-1$。

**使用边界。** $f$ 是按各目标计重的有序端点数除以表长。结论依赖公开目标本来就有足量分拆，也依赖获得输入态和允许联合测量。没有由量子测量给出逐偶数的分拆存在性，没有估计制态和实现最优测量的门数。
