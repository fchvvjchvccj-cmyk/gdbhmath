# 坐标数值也有多项式界的确定性表

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-p)　·　[多指标递推、保秩与有限检验](../contents/2027-01-01.md#area-3)

[总览](PAIR-METHODS.md) · [整数方向组](PAIR-HITTING.md) · [随机小盒](PAIR-BOX-SAMPLING.md)

## 1　保证和代价

**定理 35。** [定理 34](PAIR-HITTING.md)的同一函数类有确定性检验表，样点数为 $O(d R^C)$，每个坐标不超过 $(2dR)^C$，生成时间为 $(2dR)^{O(1)}$。$C$ 是绝对常数。

目标是同时保证关于 $d$ 的线性样本量和关于 $d,R$ 的多项式索引数值。本证明的常数极大，尤其是固定的小图穷举，不能用来预估实际耗时。低次的样本量上界仍用定理 34，实用规模还可直接检验格条件或选[随机小盒](PAIR-BOX-SAMPLING.md)。

**输入。** 递归前后各作一次稀疏向量扩张，借鉴 [Spielman 线性时间编码的递归设计](https://www.cs.yale.edu/homes/spielman/PAPERS/linearTimeIT.pdf#page=1)。关于定度单侧近无损扩张可对照 [Golowich 定理 2](https://arxiv.org/pdf/2306.07551#page=2)。下面直接给出每个输入长度的构造，需要所有素域共用同一整数矩阵。唯一用到的扩张图谱界取自 [Hoory、Linial、Wigderson 综述构造 8.1 和定理 8.2](https://webusers.imj-prg.fr/~julien.marche/Ref_GL_GT/LinialHooryWigderson_expander_survey.pdf#page=65)。

## 2　所有域可用的稀疏向量扩张

记 $\operatorname{wt}$ 为非零坐标数，$\gamma=2^{-24}$。在 $(\mathbb Z/m)^2$ 上取度 8 的图。四个置换为 $(x+2y+b,y)$、$(x,y+2x+b)$，其中 $b=0,1$，再加各自逆置换。把一半步数换成停留，即加 8 个自环选择，得到 16 种等概率步。归一化算子的常量正交补上的谱位于 $[0,\lambda]$，其中 $\lambda=(1+5\sqrt2/8)/2<1$。任取固定 $a$ 足够大，使 $\lambda^a\le\gamma/4$，并使 $D=16^a$ 被 64 整除。

**固定的局部表。** 存在一个 $D/64$ 行、$D$ 列的非负整数矩阵，使任意域、任一至多有 $\gamma D$ 个非零坐标的输入，输出重量至少是输入的 128 倍。每列独立向 $D/64$ 个位置有放回投 256 次，矩阵项为投中次数。若每个大小 $w\le\gamma D$ 的非空列集投到超过 $192w$ 个位置，则其中超过 $128w$ 个只投中一次，故在任何域中均不会抵消。坏事件的概率至多

$$
\sum_{1\le w\le\gamma D}\binom Dw\binom{D/64}{192w}
             \left(\frac{192w}{D/64}\right)^{256w}.
$$

写 $x=w/D$，每项至多 $(e^{193}12288^{64}x^{63})^w$，括号内用 $e<4,12288<2^{14}$ 估计小于 $1/4$。总和小于 1。取按固定顺序穷举的首个合格表，整个检查只涉及邻居数，与域无关。

**任意长度。** 设 $r\ge1$，取 $m=\lceil\sqrt{r/D}\rceil$，$M=Dm^2$。把上述图的 $a$ 步有标号游走视为左右各有 $m^2$ 个顶点的二部多重边，共 $M$ 条，每端度 $D$。将 $r$ 个输入补零到 $M$ 个，按固定顺序放在边上。对两侧每个顶点的 $D$ 个入值用局部表，输出拼成 $T_r x$，长度 $M/32$。

设输入重量 $w\le\gamma^2 r/4$。称接触超过 $\gamma D$ 条非零边的顶点为重顶点，两侧各至多 $w/(\gamma D)$ 个。重重边总数由谱界至多

$$
\frac{w^2}{\gamma^2 M}+\frac{\lambda^a w}{\gamma}\le w/2.
$$

确实，把两侧重集的指示各减去均值后，内积余项由 $D\lambda^a$ 乘两集合大小乘积的平方根控制。至少一半的非零边接触轻顶点，按轻顶点的非零入值数求和，得到

$$
\operatorname{wt}(T_r x)\ge64w.                            \tag{1}
$$

若 $m=1$，常量正交补为零，同一估计成立。

## 3　一次递归把任意非零输入送到正密度

定义非负整数矩阵 $C_r$。$r<D$ 时取恒等。$r\ge D$ 时取

$$
r'=M/32,\qquad y=C_{r'}T_rx,\qquad
                   C_rx=(x,\ y,\ T_{\operatorname{len}(y)}y).
$$

这里 $r/32\le r'\le r/8$。按长度归纳有 $r\le\operatorname{len}(C_rx)\le2r$。因为 $y$ 长度至多 $r/4$，且对长度 $u$ 的最后一层，输出长至多 $\max(D/32,u/8)$。每个 $T$ 的最大行和受绝对常数 $256D$ 控制，递归深度 $O(\log(2r))$，故所有系数非负且至多 $(2r)^{O(1)}$。

取 $\delta=\min(1/D,\gamma^2/128)$。在任意域中，非零输入总满足 $\operatorname{wt}(C_rx)\ge\delta r$。基例显然。若 $x$ 自身重量不够，(1) 保证 $T_rx\ne0$，故 $\operatorname{wt}(y)\ge\delta r'\ge\delta r/32$。若 $y$ 的重量也不到 $\delta r$，相对于 $y$ 的长度也够稀疏，因为 $\delta r\le(\gamma^2/4)\operatorname{len}(y)$，最后一层将重量放大至少 64 倍，足够。

## 4　由正密度到方向组

把 $C_d$ 的行补零到紧邻的上方平方数 $V$，有 $V\le8d$。在 $V$ 个位置取第 2 节的惰性游走。对任意素数 $p$、任一非零 $x\in\mathbb F_p^d$，为零的行组成的集合 $Z$ 占比不超过 $1-\delta/8$。令 $P_Z$ 为保留 $Z$ 的对角投影，$A$ 为一步转移算子。对支撑于 $Z$ 的单位向量，其常量分量的模方至多 $|Z|/V$，故

$$
\|P_Z A P_Z\|\le 1-(1-\lambda)\delta/8=\theta<1.
$$

这里使用惰性保证半正定。均匀起点的连续 $\ell$ 个位置都在 $Z$ 的概率是 $V^{-1}{\bf1}_Z^\mathsf{T}(P_Z A P_Z)^{\ell-1}{\bf1}_Z$，至多 $\theta^{\ell-1}$。选 $\ell=O(\log(2R))$ 使此数小于 $1/(4R)$。

枚举全部 $V16^{\ell-1}$ 条有标号游走。每条的 $\ell$ 行构成一个方向组。各素数、各非零输入上的坏组比例均小于 $1/(4R)$，这里不需要对素数取并集。均匀重复整个列表直到组数 $N$ 至少为 $4L+1$，其中 $L$ 取[定理 33](PAIR-LOG-CURVE.md)的 $d,R$ 参数。取最小正重复次数，所以 $N=O(dR^{O(1)})$。按新下标赋予定理 33 的起点。再用[定理 34 的式 (2)](PAIR-HITTING.md)即可。每组 $|H(\ell,R)|\le R^2\zeta(2)^\ell$ 是 $R$ 的多项式，索引数值至多 $O(N+B)+(R-1)(2d)^{O(1)}$。这给出全部结论。
