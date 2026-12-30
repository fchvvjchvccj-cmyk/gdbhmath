# 分拆、区分与匹配极值 · 基础模型与历版推导

整理　**Le Cao**　·　[首页](../../README.md) · [总索引](../README.md) · [第四版目录](README.md)

[本卷目录](A.md) · [分册目录](README.md)

下文按版本先后保留各阶段的模型、证明与适用条件，历史进度以当时为准。第四版的增补见本卷目录。

<a id="ch1"></a>

## 一　集合分拆、区分规则与多重集合染色

### 1.1　跨列覆盖与不交选择

设 $U$ 有限，列 $i\in[N]$ 给出有限包族 $\mathcal A_i\subseteq 2^U$。清单 $\mathcal P$ 的得分为

$$
g(\mathcal P)=\left|\bigcup_{A\in\mathcal P}A\right|-|\mathcal P|.
$$


**定理 1.1（跨列覆盖）。** 设 $d\in\mathbb Z_{\ge0}$。若每列各有一份得分至少 $d$ 的清单，则当 $N>927\cdot2^d$ 时，存在 $I\subseteq[N]$ 和每个 $i\in I$ 的一个 $A_i\in\mathcal A_i$，使 $|\bigcup_{i\in I}A_i|\ge d+|I|$。列内、列间都允许交叠。见 [A06](../assets/PARTITION-CUT-UNIFORM.md) 和 Lean 入口。

**推论（单调负担分配）。** 令 $|U|=n+d$，$v_i:2^U\to\mathbb R$ 对包含关系单调不增。定义

$$
\mu_i=\max_{U=B_1\sqcup\cdots\sqcup B_n}\min_{j\in[n]}v_i(B_j).
$$


当 $n>927\cdot2^d$ 时存在分割 $U=\bigsqcup_i X_i$，使每个 $v_i(X_i)\ge\mu_i$。事实上，先取各人自己的最优分割，拆大份补空份。删去单点份后每列恰省 $d$ 个名额。由定理选 $s$ 人覆盖至少 $s+d$ 件，把重复任务只保留一次，剩余至多 $n-s$ 件逐件分给其余人。每人所得都是自己某份的子集，故满足要求。完整推论

**极值范围。** 记 $T(d)$ 为上述覆盖模型中无解的最大列数。列内可先把每点只交给一个包，再删掉空包和单点包，净收益不降。故下列比较也适用于列内有交叠的输入。令 $B(d)=\binom{d+1}{\lfloor d/2\rfloor}$。由 [A05](../assets/RAINBOW-COVER-GAIN.md)、[A09](../assets/PARTITION-CUT-STABILITY.md)、[A10](../assets/PARTITION-CUT-BOUNDARY.md) 的纸面论证和指定整数检查，

$$
T(1)=0,\qquad B(d)\le T(d)<16\cdot2^d\quad(d\ge2),\qquad
 T(d)\le 2^d\left(1-\frac1{704\sqrt{2d}}\right)\quad(d\ge960).
$$


下界取 $d+2$ 点，枚举含固定点的所有 $\lfloor(d+2)/2\rfloor$ 元集，每个集合与其补集给出一列。不同列的四个交都非空。选一个包太小，跨列选两个必漏点，选三个以上费用过高。因而 $T(d)^{1/d}\to2$，精确前因子仍有间隙。

**计数机制。** 将净收益修剪至 $d$ 后，按一次切分的左右并集 $L_i,R_i$ 和左侧包数 $l_i$ 记 $v_i=|L_i|-l_i$。第 $i$ 列左侧和第 $j$ 列右侧拼接得分恰为

$$
d+v_i-v_j-|L_i\cap R_j|.
$$


这里还须为各包找不同供应列。可替换包只需避开维持当前得分所需的点。对不能替换的包，排列计数和二元图样控制切分总数。具体地，若非空支撑 $S_i$ 上的二元图样两两在共同支撑内至少相异两处，$|S_i|\le z$，令 $p_S=\sum_{i:S_i=S}2^{1-|S|}$，则 $\sum_Sp_S\le1$ 且 $1-\max_Sp_S\le44\sqrt z(1-\sum_Sp_S)$。见 [A08–A10](../assets/PARTITION-CUT-ORTHOGONAL.md)。

**另外两类约束。**

- [变价和线性秩 A07](../assets/PARTITION-CUT-PRICES.md) 中，每包正整数费用 $c(A)$，每列有达标方案且该方案满足 $\sum(c(A)-1)\le s$。以并集大小或子空间和的维数计收益。令 $D=d+s$，$d\ge1$，$0\le e\le\lfloor D/12\rfloor$ 为整数，$L=\lfloor D/(e+1)\rfloor+1$。若 $N>(1322+L(L+1))2^D$，跨列解可兼得净收益至少 $d$、总费用至多 $D+e$。一般拟阵的限制见该篇反例。
- [不交选择 A02–A04](../assets/PARTITION-CUTS.md) 中，要求恰取 $k$ 个互不相交的块，或 $k$ 个子空间构成直和。每列有 $k\ge2$ 个非空不交块且 $\sum(|A|-1)\le d$ 时，固定 $k$ 的最大无解列数为 $\Theta_k(2^d/\sqrt{d+1})$。若共用 $d+k$ 点、各块至少两点、$k=r+2$ 且 $1\le r\le d-2$，无解时含至少 $r$ 个可补回点对的列至多 $(r+1)\binom{d-r}{\lfloor(d-r)/2\rfloor}$。可补回指该点对作为块在至少 $k$ 列出现，$d\ge4$ 时该界可取等。取消供应条件，若 $d\ge66$，每列有至少 $\min(\lfloor r/2\rfloor+1,\lceil r/3\rceil+2)$ 个二元块，则 $N>B(d)$ 足够。$r\ge240$ 时只需 $\lceil r/3\rceil$ 个。

### 1.2　混淆图的精确线性规划

**带缺席位置的正交计数。** 在每个位置 $v$ 选实单位向量 $h_v$，给对象 $i$ 选向量 $u_{iv}$，使 $p_{iv}=\langle u_{iv},h_v\rangle=\|u_{iv}\|^2$。对象 $i$ 的容错族为 $\mathcal A_i\subseteq2^V$。若任意 $i\ne j$ 和 $E\in\mathcal A_i,F\in\mathcal A_j$ 均存在 $v\notin E\cup F$ 使 $\langle u_{iv},u_{jv}\rangle=0$，则

$$
\sum_i\sum_{E\in\mathcal A_i}\prod_{v\notin E}p_{iv}\prod_{v\in E}(1-p_{iv})\le1.
$$


每个 $(i,E)$ 对应一个张量，位置在 $E$ 内取 $h_v-u_{iv}$，其余取 $u_{iv}$。这些张量两两正交，它们与 $\bigotimes_v h_v$ 的内积等于各自的范数平方，故由正交投影得到所述界。缺席时可取 $u_{iv}=h_v$。证明及相同次序下的删位估计见 [A08](../assets/PARTITION-CUT-ORTHOGONAL.md)。

每个位置 $v\in V$ 有有限非空字母表和简单混淆图 $G_v$。对词 $x,y$，令 $D(x,y)$ 为字母不同且不相邻的位置集。给定向上封闭族 $\mathcal F\subseteq2^V$ 且 $\varnothing\notin\mathcal F$。组合混淆图 $H$ 的不同词相邻当且仅当 $D(x,y)\notin\mathcal F$。删去永远无法区分的位置，令 $q_v=\vartheta(G_v)>1$，$Q(B)=\prod_{v\in B}q_v$。

**定理 1.2。** 令 $p_\varnothing=1$，非空失败集的 $p_B=0$，其余变量为实数。则

$$
\vartheta(H)=\max\left\{\sum_Bp_B:
  m_A=\sum_B p_B\prod_{v\in A\cap B}\frac{-1}{q_v-1}\ge0
       \quad(A\subseteq V)\right\}.
$$


记 $R=\max_{B\notin\mathcal F}Q(B)$。恒有 $\vartheta(H)\le Q(V)/R$。若存在 $h\in V$ 使 $\sum_{v\ne h}1/q_v\le1$，则等号成立。$V=\varnothing$ 时值为 $1$。若只要求至少两处区分且 $\max q_v\ge2$，等号也成立。普通 Lovász 数允许 $p_B$ 取负，逐项非负的版本另需局部图参数条件。

**证明要点。** [A11](../assets/PARTITION-CUT-RULES.md) 给出半正定规划到该线性规划的双向构造。置 $f(S)=\sum_{B\subseteq S}p_B$，直接展开有

$$
\sum_{C\subseteq A}m_C\prod_{v\in C}(q_v-1)=Q(A)f(V\setminus A).
$$


取 $A$ 为最大乘积失败集的补集，右端的 $f$ 为 $1$。保留空项即得上界。反向令 $f(S)=\max(R,Q(S))/R$，子集反演后由倒数和条件保证全部 $m_C\ge0$，详见 [A12](../assets/PARTITION-CUT-SINGLETON.md)。六个五边形位置要求至少三处区分时，$\vartheta=125-50\sqrt5$，$\vartheta^-=8\sqrt5-5$，而独立数为 $8$。三者的差异说明要另证整数构造。

### 1.3　无三角形图与集合染色

**定理 1.3。** 无三角形简单图上给非负点权 $w_x$，$W=\sum_xw_x>0$，$D_x=\sum_{y\sim x}w_y$。存在二分，使同侧无向边的权重和至多 $W^{-1}\sum_x w_x(W-2D_x)^2$，每条边权为两端权重之积。五边形的等大扩张给出等号。若每部 $b$ 点，则需破坏 $b^5$ 个逐部取一点的五圈，每条边只在 $b^3$ 个选择中出现，删去一整对相邻部之间的 $b^2$ 条边足够。[A14](../assets/PARTITION-CUT-BIPARTITE.md) 给出实权证明和有理权形式化范围。

给完全图每边赋 $r$ 色中的恰好 $s$ 色。记强迫某 $k$ 点的所有边共有至少 $t$ 色所需的最小点数为 $R(K_k;r,s,t)$。固定 $k\ge3$，$1\le t\le s\le r$。对奇数 $d\ge3$，

$$
R(K_3;2d,d,1)\le 2\left\lfloor(27d+26)/23\right\rfloor+1.
$$


$d\ge9$ 为奇数时还可取 $2\lfloor6d/5\rfloor+1$。$d=3,5,7,9$ 的精确值依次是 $9,13,17,21$。证明按三点单独取整，再对无三角形支撑图取割，见 [A13–A14](../assets/PARTITION-CUT-TRIANGLE.md)。

令 $\Phi$ 为依次连接 $(1-1/j,(j)_k/j^k)$ 的折线，$(j)_k$ 为下降阶乘。置 $p=s/r$，$h=t-1-r\Phi(p)$，$D=(-h)_+$。若 $p$ 在 $((k-2)/(k-1),1)$ 的固定紧子区间，存在 $\epsilon>0$，使 $h\le\epsilon$ 且 $r$ 充分大时

$$
\min\!\left(\sqrt{r/\log r},r/(D+1)\right)
 \ll R(K_k;r,s,t)\ll r/(D+1).
$$


$h>0$ 且 $h^2/r$ 充分大时有下界 $\exp(c h^2/r)$。$k=3$ 且 $p$ 位于相邻两个素数幂 $q,q+1$ 对应开线段的固定紧子区间时，上式下界第一项可提高到 $r/\log r$。见 [A15](../assets/PARTITION-CUT-CRITICAL.md)、[A19–A21](../assets/PARTITION-CUT-SHIFTS.md)。

允许 $p\to1$ 时，[A16–A18](../assets/PARTITION-CUT-MOMENTS.md) 的结论另行适用。设 $p\ge(k-2)/(k-1)$，$b=r-s>0$，$h\le\epsilon_k$，则 $R\le r+O_k(b+r h_+)$，特别地 $h\le0$ 时 $R\le r+O_k(b)$。当 $k\ge4$，令 $w=t-1-r+\binom k2b$。若 $w<0$ 则 $R=k$，若 $w=0$ 则 $R=\max\{k,1+\max\{n:\binom n2b\le r\}\}$，若 $w\ge1$ 则 $R\ll_k b+r/\sqrt b$。等号情形来自任意两边同属一个 $k$ 点集，因而其缺色集合必须不交。

<a id="extra-a"></a>

## 甲　从跨列选择到带标记的链

**两种极值问题。** 设 $d\in\mathbb Z_{\ge0}$，$B(d)=\binom{d+1}{\lfloor d/2\rfloor}$，每一列内各包两两不交。对任一有限包族 $\mathcal H$ 记 $g(\mathcal H)=|\bigcup\mathcal H|-|\mathcal H|$。跨列选择指每列至多取一个包。

1. [净覆盖 A22](../assets/PARTITION-CUT-CHORE-PAIRS.md) 要求每列单独有净节省至少 $d$ 的方案，且每列至多两个包大小超过 $2$。对所有 $d\ge2$，若 $T_2(d)$ 是没有跨列选择达到 $g\ge d$ 时的最大列数，则 $B(d)\le T_2(d)\le C B(d)$，其中 $C$ 为绝对常数。所选各包允许交叠。二元包可有任意多个，三元包计入两个大包的限额。
2. [局部底集 A23](../assets/PARTITION-CUT-LOCAL.md)、[两层切分 A24](../assets/PARTITION-CUT-SLICES.md)、[命中计数 A27](../assets/PARTITION-CUT-HITS.md) 要求每列 $k\ge2$ 个非空包，大小之和至多 $k+d$，目标是从 $k$ 个不同列各取一包且所取包两两不交。若 $N$ 列无解，则

$$
N\le\begin{cases}
\max\{k-1,\min(30B(d),B(d+5))\},&\text{存在公共的 }(k+d)\text{ 元底集},\\
\max\{k-1,\min(49B(d),B(d+6))\},&\text{仅逐列限长}.
\end{cases}
$$


若每包大小至少为 $2$，两行分别在 $k\ge4002$ 和 $k\ge5002$ 时可写成 $N\le B(d)$。公共底集上，若另有 $116\le k\le d$ 且每列至少 $k-2$ 个包的大小属于 $\{2,3\}$，[偏导与点覆盖 A26](../assets/PARTITION-CUT-JACOBIAN.md) 也给出 $N\le B(d)$。第二种模型逐列限长时，目标中没有对跨列结果的总点数加限。

**允许大包数随参数增长。** [A35](../assets/PARTITION-CUT-CHORE-BLOCKS.md) 是在 A22 之后写成、仍在复核的纸面推导。设 $d\ge2$，$h\ge0$ 均为整数，将第一个问题中的大包数上限换为 $2+h$，各大包的大小不作统一限制。稿中所得界为

$$
B(d)\le T_{2+h}(d)\le C\,2^d\min\{1,(h+1)/\sqrt d\},
$$


其中 $C$ 不依赖 $h,d$。固定 $h$ 时有 $T_{2+h}(d)\asymp_h 2^d/\sqrt d$。若 $h=o(\sqrt d)$，上界为 $o(2^d)$。若 $h\ge\sqrt d$，该式只给出 $O(2^d)$。在每人至少有一份达标分割满足大包数限制的单调负担模型中，固定 $h$ 时对应的临界任务数为 $n+\log_2n+\tfrac12\log_2\log_2n+O_h(1)$。这项推导需要合并交替路后同时保持覆盖与取包预算，使用时须连同 [A35 的完整论证](../assets/PARTITION-CUT-CHORE-BLOCKS.md) 检查。

**可独立使用的匹配估计。** 在任意 $m$ 点有限简单图中，各点独立以概率 $1/2$ 入 $S$。记 $\nu(S)$ 为诱导子图的匹配数，$u(S)=|S|-2\nu(S)$。若事件族 $\mathcal A$ 满足 $S,T\in\mathcal A,\ S\subsetneq T\Rightarrow\nu(S)<\nu(T)$，则由 [A25](../assets/PARTITION-CUT-FLOW.md)

$$
\mathbb E[\mathbf1_{\mathcal A}u(S)]\le
\sqrt{m/8+\mathbb E[u(S)]/4}\le\sqrt m/2.
$$


特别地，若 $u(S)\ge\delta m>0$ 在事件上成立，概率至多 $1/(2\delta\sqrt m)$。该条件允许匹配数不同的两个入选集合可比。

**在指定区间中禁链。** 对每个 $Y\in\mathcal F\subseteq2^{[n]}$，存在 $T_Y\subseteq Y$，$|T_Y|\le z$。要求在 $[T_Y,Y]$ 中每条成员链的秩集均属于 $\mathcal I$。这里 $\mathcal I$ 是由有限整数集组成的族，对子集和整数平移封闭，含所有单点。标记可依赖 $Y$。置 $b(l)=\max\{|J|:J\subseteq\{0,\ldots,l-1\},J\in\mathcal I\}$。以独立坐标概率 $p_i\in[0,1]$ 抽样，记 $A_{\mathcal I}$ 为所有合规族的最大概率。写 $\mu_U=\sum_{i\in U}p_i$，$\sigma_U^2=\sum_{i\in U}p_i(1-p_i)$，$\sigma=\sigma_{[n]}$。则 [A28](../assets/PARTITION-CUT-GUARDS.md)、[A30](../assets/PARTITION-CUT-PRODUCT.md)、[A34](../assets/PARTITION-CUT-WINDOWS.md) 给出

$$
D=\min_{U\subseteq[n]}\left(\sigma_{U^c}+\frac{\mu_U}{z}\right),\qquad
L=1+\lfloor D\rfloor,\qquad A_{\mathcal I}\asymp b(L)/L.
$$


$z=0$ 时约定 $D=\sigma$。设 $q_j$ 为总秩等于 $j$ 的概率，$R_{\mathcal I}=\max_{J\in\mathcal I}\sum_{j\in J}q_j$。沿任意 $\sigma\to\infty$ 的实例序列，[A33](../assets/PARTITION-CUT-LAYERS.md) 进一步给出充要条件

$$
\sup_{\mathcal I}\left(A_{\mathcal I}/R_{\mathcal I}-1\right)\longrightarrow0
\quad\Longleftrightarrow\quad
\forall\epsilon>0,\quad
\sum_{i:\ z(1-p_i)\ge\epsilon\sigma}p_i(1-p_i)=o(\sigma^2).
$$


必要性只测局部反链即可。有限样本的上下误差见该篇式 (2)。上式涉及相对误差，强于同量级结论。

**一般偏序。** 在独立有限偏序的乘积中，每个正概率支撑上的严格链至多走 $B\ge1$ 步。入选点自选一组要保持值不变的坐标，总价至多 $1$，价格 $c_i\ge0$。仅在其下方且这些坐标不变的区域限制成员链长至多 $h\ge1$。对第 $i$ 个因子的左右副本，连接所有 $x<y$，用 $L_i,H_i$ 表示覆盖所有边的左右点集。定义

$$
W(t)=\sum_i\min_{L_i,H_i}\bigl(\mu_i(L_i)+\min(1,tc_i)\mu_i(H_i)\bigr).
$$


令 $D$ 为 $D^2=W(D)$ 的唯一正根，无正根取 $0$。此处 $\mu_i$ 是因子测度。[A31](../assets/PARTITION-CUT-PRODUCT-ORDER.md) 给出最大质量的绝对常数界

$$
c\min\{1,h/(1+BD)\}\le A_h\le C\min\{1,h/(1+D)\}.
$$


高度无统一上界时须保留下界中的 $B$。[A29](../assets/PARTITION-CUT-CHAIN-PRICES.md) 可在非乘积的有限偏序上以非负链价核验上界。[A32](../assets/PARTITION-CUT-LIFT.md) 将较低点不再保留标记造成的损失逐边计入，并单列所用普通限高估计的假设。

<a id="third-a"></a>

## 甲　从跨列覆盖到匹配极值

**不限制每列的包数。** 对有限集合族 $\mathcal H$，令 $g(\mathcal H)=|\bigcup\mathcal H|-|\mathcal H|$。给定若干列，每列有一个子族的 $g$ 值至少为 $d$。允许同列的包重叠。记不能通过每列至多选一包使总净节省达到 $d$ 的最大列数为 $T(d)$。令 $B(d)=\binom{d+1}{\lfloor d/2\rfloor}$。在 [A36–A40](../assets/PARTITION-CUT-CHORE-CORE.md) 的模型下，[A37](../assets/PARTITION-CUT-CHORE-PANEL.md) 给出纸面界

$$
B(d)\le T(d)\le B(d)\left(1+O\left(\frac{\log d}{d}\right)\right)\quad(d\ge2).
$$


这把第二版 [A35](../assets/PARTITION-CUT-CHORE-BLOCKS.md) 留下的包数限制从主项结论中移除。对任意单调非减任务成本，若 $\mu(n)$ 是对每种成本都能给 $n$ 人保证各自最小最坏份额的最大任务数，则 $\mu(n)=n+\log_2n+\tfrac12\log_2\log_2n+O(1)$。该式没有给出每个固定 $n$ 的唯一整数值。原稿 §9 标出的 Lean 结果只覆盖相应量级上界。

**多重并集的极值与稳定性。** 设 $n>q\ge k\ge1$，$s\ge16$，$sk\ge16q$。在 $[n]$ 的所有 $k$ 元子集中选族 $\mathcal F$，任取 $s$ 个成员允许重复，并集至多 $q$ 点。对整数 $0\le j\le q/s$ 令 $p_j=q-sj$、$\mathcal M_j=\{X\in\binom{[n]}k:|X\setminus[p_j]|\le j\}$。则

$$
M=\max|\mathcal F|=\max_j\sum_{b=0}^j\binom{p_j}{k-b}\binom{n-p_j}{b}.
$$


若 $\mathcal F$ 已左压缩，[A45](../assets/PARTITION-CUT-UNION-STABILITY.md) 给出某个 $j$ 使 $|\mathcal F\mathbin\triangle\mathcal M_j|\le 2(M-|\mathcal F|)$。该 $j$ 可以不是使候选大小最大的指标。任意基数和权重时须另查 [A43](../assets/PARTITION-CUT-WEIGHTED-UNION.md) 与 [A45](../assets/PARTITION-CUT-UNION-STABILITY.md) 的内部坐标落空条件。[A46–A53](../assets/PARTITION-CUT-NEAR-BLOCK.md) 分别处理接近取等、外幂退化、覆盖和恢复。

**三元集的非平凡匹配问题。** 以 $\nu$ 记两两不交成员的最大个数，以 $\tau$ 记命中全部成员所需的最少点数。若 $s\ge3$，$n\ge3s$，$\mathcal F\subseteq\binom{[n]}3$，$\nu(\mathcal F)<s\le\tau(\mathcal F)$，[A64](../assets/PARTITION-CUT-TRIPLES.md) 的全参数证明稿给出

$$
\begin{aligned}
 \max |\mathcal F|&=\max\{Q,A_2,H\},\\
 Q&=\binom{3s-1}3,\\
 A_2&=\binom{2s-1}3+(n-2s+1)\binom{2s-1}2,\\
 H&=\binom n3-\binom{n-s+1}3-\binom{n-s-2}2+1.
 \end{aligned}
$$


三个值分别对应完整三元块、至少取指定 $2s-1$ 点中的两点、加入 $s-2$ 个完整点后的两种尾族。并列时保留全部取等类型。取 $s=5,n=17$ 得 $364,372,350$，排除中间模型会漏掉最大值。归纳的有限部分用 [A62](../assets/PARTITION-CUT-TWO-LAYERS.md) 的传递与 [A63](../assets/PARTITION-CUT-MATCHING-CORE.md) 的证书核对。在 $3\le s\le20$ 的交替区间，共重放 49 份证书、4,915 个节点。$s\ge21$ 的推导另用研究台 P1020 中间不等式，外幂分类还用 [A51](../assets/PARTITION-CUT-COVER-TRANSFER.md) 的覆盖转移及 [A52](../assets/PARTITION-CUT-FULL-LIFT.md) 的逆像恢复。整篇尚未作 Lean 内核重放。集合侧对应 [Frankl 与 Kupavskii 猜想 2](https://arxiv.org/pdf/1607.06126#page=4) 的三元情形，原论文把这里的 $s-1$ 记作匹配数。

**四元集的非平凡匹配问题。** 同样取 $\nu(\mathcal F)<s\le\tau(\mathcal F)$，现令 $\mathcal F\subseteq\binom{[n]}4$，$s\ge3$，$n\ge4s$，$t=s-1$。[A69](../assets/PARTITION-CUT-QUADRUPLES.md) 的证明稿在这一范围给出

$$
\max |\mathcal F|=\max\left\{
 \binom{4s-1}4,\quad
 \sum_{i=2}^4\binom{2s-1}i\binom{n-2s+1}{4-i},\quad
 \binom n4-\binom{n-t}4-\binom{n-t-4}3+1
 \right\}.
$$


计数分别来自完整四元块、至少取指定 $2s-1$ 点中的两点、加入 $s-2$ 个完整点后的 Hilton–Milner 族。文稿另给取等分类和外幂版本。以 $(n,s)=(18,4)$ 为例，第二项为 $1\,575$ 并唯一领先。这一范围同样对应[原论文猜想 2](https://arxiv.org/pdf/1607.06126#page=4)。

[A68](../assets/PARTITION-CUT-SHORT-LAYERS.md) 覆盖四元 $3\le s\le16$ 及五元 $3\le s\le5$ 的交替区间。四元的 $17\le s\le380$ 共有 728 个相邻层位置，初步不等式处理 688 个，其余 40 个使用以原点编号复核的证书。更大的 $s$ 使用 [A58](../assets/PARTITION-CUT-MISSING-STAR.md) 的显式尾段。有限核验只负责其中的有限步骤。五元的参数范围仍受 [A68](../assets/PARTITION-CUT-SHORT-LAYERS.md) 限制。

**删去任一点后仍有最大匹配。** 另设 $\mathcal F\subseteq\binom{[n]}k$，$\nu(\mathcal F)=t\ge1$，$n\ge k(t+1)$，并且对每个 $x\in[n]$ 都有 $\nu(\{F\in\mathcal F:x\notin F\})=t$。按 [A65](../assets/PARTITION-CUT-FULL-PAIRS.md) 定义的两个可行族，记至少取指定 $2t+1$ 点中两点者的大小为 $A_2$，记按块依次连接的模型大小为 $B$。当 $k=4$ 时，[A66](../assets/PARTITION-CUT-RESILIENT.md) 按最早中心计数，得到

$$
B-A_2=\frac t6\left(3n^2-(4t^2+18t+17)n+9t^3+36t^2+48t+27\right).
$$


取 $n=t^2,\ t\ge5$ 时右端为负，而 $n/(kt)=t/4$ 无界。故仅假设 $n>ckt$ 且 $c$ 为绝对常数，无法保证 $B$ 始终最大。这排除了 [Frankl 定理 4.2 后的线性范围建议](https://www.renyi.hu/~pfrankl/2016-5.pdf#page=16) 在四元情形的统一形式，原文关于充分大 $n$ 的结论仍成立。在 $t=10,n=100$ 的全部 $3,921,225$ 个四元集中，按两个定义分别计数为 $758,065$ 和 $730,410$，差 $27,655$。

单算交点只给必要条件。[A67](../assets/PARTITION-CUT-RESILIENT-SHARP.md) 的后续纸面证明给出充分条件，当 $k=4$ 且 $n>2+64000t$ 时，最大值为 $\max(A_2,B)$，全部取等者均由这两个模型给出。设 $N_4(t)$ 是从该处起对所有更大或相等的 $n$ 都由 $B$ 型唯一取等的最小整数，唯一性按同构计。结合两式有 $N_4(t)=\Theta(t^2)$，并在 $t\ge48001$ 时得到

$$
N_4(t)=1+\left\lfloor\frac{4t^2+18t+17+
 \sqrt{16t^4+36t^3+28t^2+36t-35}}6\right\rfloor .
$$


$48001$ 是本证明能保证的起点。线性范围内允许两模型竞争，与单一模型取得永久优势需要二次规模相容。这里的删点假设强于没有 $t$ 点覆盖。若要使用上一段的四元公式，须按 [A69](../assets/PARTITION-CUT-QUADRUPLES.md) 的条件单独选取候选族。

[返回本版目录](README.md) · [甲组完整推导](A.md) · [甲组索引](A.md)
