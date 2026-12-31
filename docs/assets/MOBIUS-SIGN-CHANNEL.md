# 反射和的负质量等于多猜对的符号质量

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-m)　·　[13　符号判别与倍长窗编码](../INDEX.md#t13)

2026-12-16 · [数学资产库](../MATH-ASSETS.md) · [逐格质量](MOBIUS-CELL-MASS.md) · [倍长窗](DYADIC-SIGN-WINDOWS.md) · [副本与二阶矩](SIGN-COPIES.md)

## 1. 哪个符号，哪份先验

给任意有限实数表 $a_{sn}$，总绝对质量 $W=\sum_{s,n}|a_{sn}|>0$。按 $|a_{sn}|/W$ 抽取一格，目标位 $B=\operatorname{sign}a_{sn}\in\{+1,-1\}$。只交出经过已知随机通道 $K(j\mid s)$ 的标签 $J$，各列非负且和为 1，随机化给定 $s$ 后与 $n$ 无关。定义

$$
T_s=\sum_n a_{sn},\quad W_s=\sum_n|a_{sn}|,\quad
 Y_j=\sum_s K(j\mid s)T_s,\quad w_j=\sum_s K(j\mid s)W_s,\quad
 V=\sum_s T_s .
$$

$w_j=0$ 的标签删去。令 $P_j=w_j/W$，$b_j=Y_j/w_j=\mathbb E[B\mid J=j]$，$b=V/W$，$D_K=\sum_j(-Y_j)_+$。以下等式指已知分布下的最优判别，生成最优规则可能需要整张表。

令 $p_K$ 为只读 $J$ 时的最优猜对率，$p_+=(1+b)/2$ 为总猜正的猜对率。则

$$
\boxed{\displaystyle
 2p_K-1=\mathbb E|b_J|=\frac{\sum_j|Y_j|}{W},\qquad
 p_K-p_+=D_K/W.} \tag{1}
$$

在 $j$ 上选较大质量的符号，只有 $Y_j<0$ 时能比总猜正多得 $-Y_j/W$。若基准改成最优常数猜测，增益为 $(D_K-(-V)_+)/W$。二者在 $V<0$ 时有区别。$W=0$ 时各质量均为零，无需设先验。

算术表取 $a_{sn}=k_s(n)\Lambda(M-n)$，$k_s(n)$ 为[逐格篇第 1 节](MOBIUS-CELL-MASS.md)的同组同乘积系数。下列三个目标可逐个读回。

| 题目或读数 | 表和通道 | 读数的含义 |
| --- | --- | --- |
| 强猜想 | $S=\varnothing$，交出 $s=r$ | $E_\varnothing=W(\varnothing)(2p_K-1)$ |
| [四标签逐组负质量](../research-quantum/PHASE-MOBIUS-CUBES.md) | $S=\{3,5,7,11\}$，交出 $s$ | $N_S=W(S)(p_K-p_+)$ |
| [跨尺度亏损](DYADIC-SIGN-WINDOWS.md) | 同一四标签表，交出 $j$，概率为 $\log_2(1+1/j)[s\le j<2s]$ | $\mathcal D_2=W(S)(p_K-p_+)$ |

因此强猜想等价于 $2p_K-1=o(1/(\lambda L^2))$，其中 $\lambda=\varphi(M)/M,L=\log M$。对 $M=4^k$ 的四标签表，$\mathcal D_2\le(1-\delta)\mathfrak S(M)M$ 的**准确**增益阈值为 $(1-\delta)\mathfrak S(M)M/W(S)$，它渐近于 $77(1-\delta)\mathfrak S(M)/L^2$。主项由[逐格质量式 (1)](MOBIUS-CELL-MASS.md)给出。若先从未合并项抽样再隐藏标签，分母变成 $W(\varnothing)$，相同净质量对应不同优势。

## 2. 额外给一份不完全的符号信息

把 $J$ 编成正交态 $|j\rangle$。只由 $J$ 制备任何数目的量子态，猜对率仍不超过 $p_K$，因为给定 $J$ 后输出不再依赖 $B$。正交编码可实现 (1)。

现在额外允许真实符号控制一个寄存器。给定 $j,\pm$，制备已知纯态 $|\xi_{j,\pm}\rangle$，同一隐藏符号给 $m$ 份张量副本。写 $c_j=|\langle\xi_{j,+},\xi_{j,-}\rangle|$，$m\ge1$。最优猜对率满足

$$
\boxed{\displaystyle
 2p_{K,m}-1=\sum_jP_j\sqrt{1-(1-b_j^2)c_j^{2m}}.} \tag{2}
$$

确实按 $j$ 分块后，两态先验分别为 $(1\pm b_j)/2$。加权态差在其张成的至多二维空间内迹为 $b_j$，行列式为 $-(1-b_j^2)(1-c_j^{2m})/4$，共线时补零。两特征值异号或为零，迹范数即根号内的量开方。用 [Holevo–Helstrom 定理 3.4](https://cs.uwaterloo.ca/~watrous/TQI/TQI.3.pdf#page=5) 即得。此处每份副本指向同一符号，[独立重抽格子](SIGN-COPIES.md)是另一种实验。

若 $c_j=c$ 固定，设 $d=\sqrt{1-c^{2m}}$，$u=2p_K-1$。函数 $x\mapsto\sqrt{d^2+(1-d^2)x^2}$ 在 $[0,1]$ 凸，以均值和弦线分别夹逼给出

$$
\sqrt{d^2+(1-d^2)u^2}\le 2p_{K,m}-1\le d+(1-d)u. \tag{3}
$$

给定 $u$，下端由 $|b_j|\equiv u$ 达到，上端由 $|b_j|\in\{0,1\}$ 且均值 $u$ 达到。两种都可按需要混合正负标签以匹配任意 $|b|\le u$，所说可达指一般实表。于是把额外寄存器的成功率误当 (1)，可高估亏损至多 $Wd/2$，完全平衡的单组达到此值。要在 $4^k$ 四标签表的规模上统一把这种高估压到 $o(M)$，$d=o(L^{-2})$ 足够，在同总质量的任意表上也必要。

## 3. 读数如何改变结论

* 若保留能区分两种符号的原始地址，最优成功率可以是 1。迹掉该地址、把副本交给测量者、用酉操作反算地址，三种实验应分别说明。
* (1) 只给信息刻画。按 $|a_{sn}|$ 抽样、知道 $Y_j$ 的符号以及给定真实 $M$ 的计算成本都未包含在 $p_K$ 中。[查询篇](MOBIUS-QUERY-COST.md)从原始 $\mu,\Lambda$ 读数出发，避开预先提供 $Y_j$。
* ResearchGroupMass.lean 的有限质量恒等式与确定分组对应。本篇的随机通道、先验、纯态副本及渐近换算均为纸面推导，未作形式化核验。
