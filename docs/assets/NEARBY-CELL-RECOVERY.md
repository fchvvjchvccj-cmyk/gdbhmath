# 固定亏损格以后，多少邻近偶数能把配对补到封顶线

整理　**Le Cao**　·　[首页](../../README.md) · [总索引](../README.md) · [数学笔记](README.md) · [60　邻近偶数的反射误差与恢复](../INDEX.md#t60)

2026-12-18 · [数学资产库](../MATH-ASSETS.md) · [C0007 式 (5)、(6)](../conjectures/C0007.md) · [同一中心的跨块亏损](../research-quantum/C0007-BLOCKS.md) · [短段转移](SHORT-REFLECTION-TRANSFER.md)

**结论。** 对每一个大偶数 $M$，先固定它的格子。除 $o(1)$ 比例的完整可用格外，每一格都在两侧各有正比例的邻近偶数，使该格的真配对权重超过原封顶线。若 $M$ 违反算术亏损界，可在它原来亏损的格子里同时找出很多这样的恢复。换成邻居自己的分块需要额外处理块长跳变。纸面推导，待独立复核。

## 1. 旧格上有一个与奇异级数无关的平均值

$H=\lfloor\sqrt M\rfloor$，$A=\lceil M/4\rceil$，在 $[A,M-A]$ 从左起每 $H$ 个位置为一块，完整块有 $J$ 个。按模 35 再分格，记 $B=B_{j,a}$，只取 $(a(M-a),35)=1$ 的 $u$ 个类。故 $15\le u\le24$。写 $\tau=23/12$，$c=35/24$。固定任一方向 $\sigma$，$\mathcal N=\{M+\sigma h:2\mid h,\ 1\le h\le T\}$，其中

* 无条件时 $M^{2/15+\epsilon}\le T\le\sqrt M$。
* 以 RH 为前提时 $(\log M)^2=o(T)$ 且 $T\le\sqrt M$。

$T$ 为偶数。对每个 $m\in\mathcal N$ 仍用原来的 $B$，记

$$
g_B(m)=\frac1{|B|}\sum_{p\in B}\vartheta(p)\vartheta(m-p).
$$

在这里 $\vartheta(p)$ 只计真素数，未要求 $m-p$ 留在原中段。则

$$
\boxed{\frac1{uJ}\sum_B
 \left|\frac2T\sum_{m\in\mathcal N}g_B(m)-\frac{35}{12}\right|=o(1).} \tag{1}
$$

证明时先乘回 $|B|$。由[短段转移式 (1)](SHORT-REFLECTION-TRANSFER.md)取 $W=\Theta=\vartheta$，各格的绝对误差加总为 $o(M)$，各格主项为 $2\sum_{p\in B}\vartheta(p)$。再用 [C0007 单边分块式 (6)](../conjectures/C0007.md)换成 $2c|B|$，同样只付 $o(M)$。因 $|B|=H/35+O(1)$ 且 $uJH\asymp M$，得到 (1)。

数值上 $2c-\tau=1$。这里没有把邻居限在 $m\equiv M\bmod35$。部分邻居会令该类变得不可用，它们的零贡献已在平均内。不能把固定 $M$ 的双端奇异级数当成这一平均的常数。

## 2. 由有符号平均得到逐格正比例

对任意 $0<\delta<1$，存在 $\kappa_\delta>0$，除 $o(uJ)$ 个格外，余下每一格在两个方向分别满足

$$
\boxed{\displaystyle
 \frac2T\#\{m\in\mathcal N:g_B(m)\ge\tau+\delta\}
 \ge\kappa_\delta .}                                             \tag{2}
$$

使用[有限筛式 (3)](SIEVE-OVERLAP.md)，将一个格放宽到完整的 $H$ 长区间，偏移为 $0,m$，可得 $0\le g_B(m)\ll F(m)$，其中 $F(m)=m/\varphi(m)$。这里 $\log H\asymp\log M$，两端对数及放宽余类只花常数。由 $F(m)\ll\mathfrak S(m)$ 和[邻近相位式 (2)](NEARBY-PHASE-AVERAGES.md)，$2\sum_m g_B(m)^2/T\le C$，常数与格无关。用 (1) 同时去掉两侧任一均值低于 $\tau+(1+\delta)/2$ 的格。合格的每个格在 (2) 集合上的平均贡献至少 $(1-\delta)/2$，由柯西可取 $\kappa_\delta=(1-\delta)^2/(4C)$。

固定这些好格后，对任意非空子集 $\mathcal B$ 和任意非负权 $w_B$（总权正），至少 $\kappa_\delta/2$ 比例的邻居同时使 $\mathcal B$ 中至少 $\kappa_\delta/2$ 比例的权重达到线。只需对命中指示函数加权后交换两次平均，再用它至多为 1。这里允许 $\mathcal B$ 取决于 $M$ 的全部反射表。

## 3. 专用于异常传播的版本

令 $z_B=[1-g_B(M)/\tau]_+$。由[跨块式 (25)](../research-quantum/C0007-BLOCKS.md)，若在某无界偶数列上 $D_\Lambda(M)>1/2+\epsilon_0$，其中 $\epsilon_0>0$ 固定，则

$$
\sum_B z_B\ge (37/115-o(1))uJ .
$$

丢掉 (2) 的例外格至多损失 $o(uJ)$。取 $w_B=z_B$，两个方向各有 $\gg_\delta T$ 个邻居，使

$$
\sum_{B:g_B(m)\ge\tau+\delta} z_B\gg_\delta uJ .                \tag{3}
$$

即在这些邻居上，原来亏损的固定正比例已经被填平。若中心无中段分拆，所有 $z_B=1$，可直接用 (2)。

更一般地，从一个方向无放回均匀抽 $K$ 个目标，则每个好格一次都未恢复的概率至多 $(1-\kappa_\delta)^K$。所以存在同一份 $K$ 个邻居，使未命中的格比例至多

$$
o(1)+(1-\kappa_\delta)^K.
$$

当 $K\to\infty$ 时由 Markov 不等式，以趋于 1 的概率命中除 $o(uJ)$ 外的所有格。每格允许使用不同的邻居。以上没有把一个 $K$ 元集合的覆盖改成一个偶数的同时覆盖。

## 4. 邻居重新分块时能保留什么

另要求 $T(\log M)^2=o(H)$。至少能选一个方向，使全部这些邻居都满足 $\lfloor\sqrt m\rfloor=H$。因为同一块长覆盖整数段 $[H^2,(H+1)^2-1]$，从 $M$ 到某一端的距离至少 $H$。若两端都足够远，则两侧都行。

在块长不变的一侧，$A_m-A=O(T+1)$，完整块数至多相差常数。去掉最后有可能消失的块。保留原编号 $(j,a)$，邻居自己的格与原格只差 $O(T+1)$ 个位置，每项权至多 $O((\log M)^2)$。连同分母变化，归一化读数之差一致为 $o(1)$。故 (2)、(3) 在这个方向可改用邻居自己的格，门槛降为 $\tau+\delta/2$。超过门槛也自动保证新余类可用。

若块长变一，编号 $j$ 的左端可移动约 $j$ 个位置，靠右时与块长同阶，不能沿用这个换格步骤。即使在块长不变的一侧，其他格也可能新出现亏损。**(3) 没有推出 $D_\Lambda(m)\le1/2$，更没有向中心倒推一对素数。**
