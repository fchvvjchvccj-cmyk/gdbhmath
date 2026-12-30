# 余因子分组的行空间、精确负质量和最优证书

整理　**Le Cao**　·　[首页](../../README.md) · [总索引](../README.md) · [几何恢复、观测与容量](../contents/research-geometry.md)

第六轮 · [算术降维](GROUP-SIEVE.md) · [二次判据](GROUP-ENERGY.md) · [菜单](GROUP-DESIGN.md) · [误差](GROUP-NOISE.md) · [前轮对照](GROUP-BRIDGE.md)

## 1. 输入与线性算子

$M$ 为偶数，$L=\log M$，$D=\lfloor M^{1/3}\rfloor$，$R=\lfloor(M-1)/(D+1)\rfloor$。取自然对数。$\Lambda(1)=0$，$\Lambda(p^a)=\log p$，其他为零。保留满足 $rd<M$ 的最后一项，包括 $M-rd=1$ 的零贡献。令

$$
C_r=\sum_{d>D,\ rd<M}\mu(d)\Lambda(M-rd),\quad
 F_r=\log r\ C_r,\qquad 1\le r\le R.
$$

有限素数集 $S$ 的积记 $W$，$\mathcal A_S$ 为素因子全在 $S$ 中的正整数，含 1。若 $S$ 随 $M$ 增长，可先去掉大于 $R$ 的标签。令 $r_S$ 是剥去 $S$ 中各素数全部幂的剩余部分。非空组恰由

$$
J=\{s\le R:(s,W)=1\},\qquad
 I_s=\{sa:a\in\mathcal A_S,\ a\le R/s\},\qquad n_s=|I_s|
$$

给出。$A=A_S$ 的第 $s$ 行为 $I_s$ 的指示，$T=AF$。记 $m=|J|$，$V=\sum_sT_s=\sum_r F_r$，$N_S=\sum_s(-T_s)_+$。

这里先研究任意实输入上的算子，再代入算术数据。$A$ 的秩不表示实际 $\Lambda$ 表自由可变的维数。特别 $F_1=0$，若只保留 $r\ge2$，应把 $n_1$ 减 1，空行删去。若进一步要求输入来自原始候选表，还要复合[逐行算术矩阵](GROUP-BRIDGE.md)。

## 2. 几何与可逆部分

* 核由所有组内和为零的向量组成。对每组取 $e_r-e_s,\ r\in I_s\setminus\{s\}$，得到一组基。行空间是各组内部恒定的向量空间，也就是所有边 $r,pr\le R,\ p\in S$ 两端等值的函数。
* $AA^\top=\operatorname{diag}(n_s)$。独立秩为 $m=\sum_{b\mid W}\mu(b)\lfloor R/b\rfloor$。正奇异值逐个为 $\sqrt{n_s}$，右奇异向量是归一化组指示。限制在核的正交补，二范数条件数为 $\sqrt{n_1/\min_s n_s}$。若核非零，一般输入没有唯一逆。标准最小范数逆为 $A^\top(AA^\top)^{-1}$，每组平均分回。
* 固定 $S$ 时 $m=R\varphi(W)/W+O(2^{|S|})$。若 $S$ 非空且 $R$ 足够大，$s\equiv1\bmod W$ 在 $(R/2,R]$ 内有解，故最小正奇异值为 1。写 $k=|S|$，则

$$
n_1=\frac{(\log R)^k}{k!\prod_{p\in S}\log p}+O_S((1+\log R)^{k-1}).
$$

把非负指数格点外接边长 1 的半开立方体，其并介于截距 $\log R$ 与 $\log R+\log W$ 的两单纯形之间即可。$S=\varnothing$ 时 $A$ 为单位矩阵。对 $S=\{3,5,7,11\}$，秩比例趋于 $32/77$，条件数为 $\Theta_S((\log R)^2)$。若把各行除以 $\sqrt{n_s}$，正奇异值全为 1，计算原负质量时必须乘回该尺度。
* 给定正质量 $b_r$，$B=\operatorname{diag}(b_r)$，$b'_s=\sum_{r\in I_s}b_r$。在输入平方范数 $\sum F_r^2/b_r$ 下，保留组和的正交投影为 $BA^\top(ABA^\top)^{-1}A$，即 $\widehat F_r=b_r T_{r_S}/b'_{r_S}$。测得 $T$ 后，它也给最小范数提升。对白化的输入与输出，$(ABA^\top)^{-1/2}AB^{1/2}$ 行正交。若关心 $C_r$，矩阵 $A\operatorname{diag}(\log r)$ 的正奇异值改为 $\sqrt{\sum_{r\in I_s}\log^2r}$，删去零值。

对负正交锥要注意符号。$N_S$ 是 $-T$ 到负正交锥的 $\ell_1$ 距离，等于 $T$ 到正正交锥的距离。$T$ 本身到负正交锥的距离为 $N_S+V$。在原空间

$$
N_S=\min_{Az\ge0}\|F-z\|_1,\qquad
 \min_{Az\ge0}\|F-z\|_{B^{-1}}^2=\sum_s\frac{(-T_s)_+^2}{b'_s}.
$$

每个负组至少需补回其亏量，把亏量任意同号分配可达一范数界。按 $b_r$ 比例补回可达平方界。

## 3. 对偶、极点和严格收缩

逐组独立最大化给出

$$
\boxed{
 N_S=\max_{0\le u_s\le1}(-u^\top T)
 =\max_{0\le u_s\le1}-\sum_{r\le R}u_{r_S}\log r\, C_r
 =\frac{\|T\|_1-V}{2}.} \tag{1}
$$

最坏价在 $T_s<0$ 处为 1，在 $T_s>0$ 处为 0，其余任意。活跃极点有 $2^{\#\{s:T_s=0\}}$ 个。若只许非零价格不超过 $k$ 个，准确值为最大的 $k$ 个亏量之和。达到 $N_S-\epsilon$ 的最小支持数由亏量递减前缀首次达到该值决定。稀疏价天然给下界，单独找到高分价格不能证明上界。

设 $S\subseteq U$。$A_U$ 由 $A_S$ 的整行不交合并得到。对每个新组 $j$，记所含旧总量的正、负绝对质量分别为 $P_j,Q_j$。则

$$
\boxed{N_S-N_U=\sum_j\min(P_j,Q_j)\ge0.} \tag{2}
$$

严格性恰当至少一个新组含两个异号的旧组和。零收益只要求每个新组内部的旧总量同弱号。若 $p\notin S$，每个新组包含至多一个旧下标不被 $p$ 整除，于是

$$
0\le N_S-N_{S\cup\{p\}}\le
 \sum_{s\in J:p\mid s}|T_s|\le\sum_{p\mid r}|F_r|=:H_p . \tag{3}
$$

一般新增一批素数，可把最后一项改为这些倍数的并集上 $|F_r|$ 的和。该式给[全素数分枝定界](GROUP-DESIGN.md)的安全上界。没有要求边际收益随已有菜单递减，真实反例表明两种方向都可能。

## 4. 上界的原始证书和低维近似

每个 $r$ 在组内连到 $r/p$，其中 $p$ 是整除 $r$ 的最小菜单素数，无此素数则为根。记有向关联矩阵为 $\partial$。所得森林的列空间恰为 $\ker A$。于是

$$
\boxed{N_S=\min_z \sum_r[-F_r-(\partial z)_r]_+.} \tag{4}
$$

任一流的结果保留组和，故由 (2) 至少为 $N_S$。从叶到根转移整笔有符号余额即可使每组只留根，取等。给出任何显式流使剩余亏量小于阈值，就得到有效上证书。流不要求正值，可等价改写成两向非负弧。最优值还等于从所有负行需求中扣去能用组内正行支付的最大量。

令 $V_0\subset\mathbb R^J$ 为预设低维价格空间，$\mathcal B=[0,1]^J$。限制对偶的损失恰为

$$
N_S-\max_{u\in V_0\cap\mathcal B}(-u^\top T)
 =\min_{u\in V_0\cap\mathcal B}\sum_s |T_s|\cdot|u_s-\mathbf1_{T_s<0}|.
$$

低秩只有在真实符号能被近似时才有小误差。[能量篇](GROUP-ENERGY.md)给无需猜最坏符号的上界。

**无结构输入的查询下界。** 若只允许精确线性读取任意 $F$，判定 $N_S<\tau$（$\tau>0$）或精确计算 $N_S$，确定性最坏情形需要且只需 $m$ 个标量。沿全零记录，若不足 $m$ 次，查询共同核中有 $Av\ne0$。选一个符号放大后 $N_S$ 超阈值，仍逐次给出相同记录。零侧可行性 $N_S=0$ 亦同理。免费给 $V$ 时需 $m-1$ 个额外标量。若 $F_1=0$ 则采用第 1 节的有效秩。此下界不覆盖任意非线性读数、已完全给定的 $M$ 或由 $\Lambda$ 强制的离散表。
