# 有限选择、整数配额与极小配平 · 基础模型与历版推导

整理　**Le Cao**　·　[首页](../../README.md) · [总索引](../README.md) · [第四版目录](README.md)

[本卷目录](B.md) · [分册目录](README.md)

下文按版本先后保留各阶段的模型、证明与适用条件，历史进度以当时为准。第四版的增补见本卷目录。

<a id="ch2"></a>

## 二　有限表的选择、计数与分层容量

本章的选择按行带标号计数。不同选择即使给出同一和值，也只贡献一个不同的和值。相应的三种目标分别是解集非空、解集大小和投影像大小。[B01](../assets/RAINBOW-THEOREMS.md) 保留全部 23 节定理索引与证明提要，[B02–B32](../assets/RAINBOW-SELECTION.md) 给出分问题证明。

### 2.1　有序配对和代数计数

**定理 2.1。** 设 $G$ 为有限简单图，第 $i$ 行度数为 $d_i$。每行要在同一全序集上选一个二元子集，仅相邻行要求不交。每行有子表 $(a,b)$，$a<b$，按 $a$ 严格递增排列。若 $b$ 严格递减，称为 N 型，要求至少 $d_i+1$ 项。若 $b$ 严格递增，称为 P 型，要求至少 $2d_i+1$ 项。每个双连通块分别满足以下之一即可选满。桥按一块处理，孤点只需非空。

1. 块的阶至多为五。
2. 块为任意长度的简单环。
3. 块内全为 N 型，或块内全部 N 型子表的区间合起来按包含构成链。

若候选写成 $\{x,g_i(x)\}$，$g_i$ 在该行严格单调且无不动点，有 $2d_i+1$ 个不同起点时，递增行自动给出 P 型。递减行按 $x<g_i(x)$ 和 $x>g_i(x)$ 分开，至少一侧给出足够长的 N 型。仍需上述块条件。对 $K_n$、$1\le n\le5$，统一门槛恰为 $2n-1$。各行均取 $x\mapsto x+1$ 且起点仅有 $1,\ldots,2n-2$ 即见必要性。五行分类使用了有限归约和独立重放，见 [B04–B06](../assets/RAINBOW-COORDINATES.md)。

**定理 2.2。** 对允许平行边但不含自环的有限图，度数计重。端点取自全序交换整环，每行有 $m_i$ 个不同的较小端点 $x$。和值行 $i\in S$ 的另一端是 $b_i-x$，间距行 $i\in T$ 的另一端是 $x+b_i$。当每个因子均为正时，合法选择数至少为

$$
\prod_{i\in S}(m_i-d_i)\prod_{i\in T}(m_i-2d_i).
$$


这里无需限制块的阶。在完全图上，纯和值、纯间距的最小统一行长分别为 $n,2n-1$。前者用同一组 $n-1$ 个嵌套对说明必要性。后者用连续起点说明必要性。

**计数原理。** 设 $Q=\sum_{\alpha\le D}c_\alpha X^\alpha\ne0$，$D\in\mathbb Z_{\ge0}^n$，$w_i>0$，定义 $Q^*=\sum_{\alpha\le D}c_\alpha w^{D-\alpha}X^{D-\alpha}$。若 $F$ 和 $QQ^*$ 次数至多 $|D|$ 且最高 $|D|$ 次部分相差非零倍数，则在各边长 $q_i>D_i$ 的有限格点盒上，$F$ 的非零点至少有 $\prod_i(q_i-D_i)$ 个。理由是互补指数使中心系数成为加权平方和。对各坐标次数小于 $q_i-D_i$ 的多项式再作一次互补，把问题化为非零点上的单射求值。对每条冲突边乘四个端点差，将和值行双向展开后除去方向重数，即得定理 2.2。[B03](../assets/RAINBOW-ALGEBRA.md) 给出证明。[B07–B11](../assets/RAINBOW-PATHS.md) 分别处理路径、退化中心系数、二阶矩、投影与重数。

### 2.2　受限和集、局部禁配与共享表

**定理 2.3。** $p$ 为奇素数，$A,B\subseteq\mathbb F_p$，$|A|,|B|\ge\ell$，$0\le\ell\le p$，$R\subseteq\mathbb F_p$，$d=|R|<p$。则

$$
\#\{x+y:x\in A,\ y\in B,\ x-y\notin R\}
 \ge\max\{0,\min(p,2\ell-1-2\lceil d/2\rceil)\}.
$$


各组参数均存在取等例。取两表均为 $0,\ldots,\ell-1$，禁去绝对值小于 $\lceil d/2\rceil$ 的整数差所对应的余类，再补足 $d$ 项。下界证明及多表推广见 [B12](../assets/RAINBOW-TOTALS.md)。这里不要求禁集对称，合数模数的结论须使用另行给出的条件。

**一般二元禁配。** 行长 $q_i$，两行有至多 $e_{ij}=e_{ji}$ 个禁配组合，$e_{ii}=0$。若存在 $p_{ij}\ge0$，$p_{ii}=0$，使 $b_i=q_i-\sum_jp_{ij}\ge0$ 且 $e_{ij}\le p_{ij}(b_j+p_{ji})$，则解数至少为 $\lceil\prod_i b_i\rceil$。按新增行首次冲突的对象计数，对行数归纳即可。若禁的是超边相对位移模式或共享资源超额，需要使用 [B01 第 8、9、22、23 节](../assets/RAINBOW-THEOREMS.md) 及 [B13–B15](../assets/RAINBOW-TRANSFER.md) 的相应假设。

**共享变量。** 若 $r$ 个约束块共有 $d$ 行、各块私有变量彼此独立，第 $i$ 块在任取边长为 $a_{ij}+1$ 的子盒内均有可延伸元组，则可同时延伸元组的最小数等于下列着色的最小空白数。每格至多一色，颜色 $i$ 不得填满任何该尺寸子盒。确实，每个不可延伸元组可涂以拒绝它的任一块的颜色。反向让各块只拒绝自身颜色的格子。若私有变量之间另有约束，反向构造未必适用。矩形极值、增轴递推和拼接见 [B19–B22](../assets/RAINBOW-GLUING.md)。

### 2.3　删除后选择的三个量词

令 $W_i=[a_i,a_i+q)\cap\mathbb Z$，$0\le i<n$，$a_{i+1}-a_i\ge s$，$n,q,s\ge1$。各行至多删去 $d$ 项，$0\le d\le q$。每行需选 $1\le k\le\min(s,q)$ 个位置，所有选取互异。均取整数，写 $q=ms+r$，$0\le r<s$。

**定理 2.4。** 下列三项是不同信息条件下的充要条件。

1. **先看全部删表，再选。** 对所有布局、所有删法均可完成，当且仅当

$$
\forall\,0\le t<n\quad\exists\,0\le j\le t,\quad (t+1)k+(j+1)d\le q+\min(jq,ts,tr+jm(s-r)).
$$


2. **对手见历史后删本行，我方见本行后不可撤销地选。** 对固定布局令 $H_0=\varnothing$，$D_i=|H_i\cap[a_i,\infty)|$，递推

$$
H_{i+1}=H_i\cup\big([a_i+d+D_i,a_i+d+D_i+k)\cap\mathbb Z\big).
$$


   存在对所有删法保胜的策略当且仅当每一步 $d+D_i+k\le q$。统一保证只需试 $a_i=is$。
3. **每一个合法历史均可延伸。** 对所有布局和删法，当且仅当

$$
q-d\ge\sum_{j=0}^{n-1}\min(k,(q-js)_+)=\min(nk,mk+\min(k,r)).
$$


例如 $(n,q,s,k)=(16,100,10,3)$ 时最小保留量依次为 $24,29,30$。第一项来自区间删后并集的极小值和 Hall 条件。第二项中取最小剩余空位可通过交换证明最优。第三项要允许所有旧行都取最右位置。带孔形状、固定前缀及有限影响距离见 [B16–B18](../assets/RAINBOW-WINDOWS.md)。

### 2.4　层状限额和最小值证书

设 $I$ 为有限叶集，$\mathcal A$ 为非空子集构成的族。叶 $i$ 的档位 $x_i\in\{0,\ldots,\ell_i\}$ 独立可选。用量 $j_i$ 的方案数为 $p_{i,x_i}(j_i)$。集合 $A$ 只读取其总用量，其他相互作用均排除。令

$$
F(x)=\sum_{j\in\mathbb Z_{\ge0}^I}
 \prod_{i\in I}p_{i,x_i}(j_i)\prod_{A\in\mathcal A}w_A\left(\sum_{i\in A}j_i\right).
$$


各表取非负整数，截到可达范围后补零。每个非零序列的正支撑为整数区间，且 $v_s^2\ge v_{s-1}v_{s+1}$。同叶低档 $p$ 和高档 $q$ 对所有 $u<v$ 满足 $p(u)q(v)\ge p(v)q(u)$。

**定理 2.5。** 对所有上述数据、所有 $x,y$ 都有

$$
F(x\wedge y)F(x\vee y)\le F(x)F(y)
$$


当且仅当 $\mathcal A$ 层状，即任意两集合不交或互相包含。充分性沿包含树卷积、截断并传递似然比序。必要性取交叉两集合，在左差、交、右差各放一叶，两个上限均为 $1$。中叶表 $(u,v)$，两端表 $a,b$，则

$$
C(a,b)=u(a_0+a_1)(b_0+b_1)+va_0b_0,\quad
 C(a,a)C(b,b)-C(a,b)C(b,a)=uv(a_0b_1-a_1b_0)^2 .
$$


取 $u=1,v=9,a=(2,1),b=(1,5)$，同档为 $45$，异档为 $36$。这个例子否定交叉族上的普遍保证。见 [B30](../assets/RAINBOW-LAMINAR.md)。

**最小值证书。** 若所有 $F(x)$ 均为正整数且满足上述不等式，令 $L=\sum_i\ell_i$。对 $\log F$ 作有控制的整数舍入并减去 $3(\sum_i x_i)^2$，可构造整数次模函数 $G$，其唯一全局最小点为 $F$ 在逐坐标序下最大的全局最小点。令 $C_i^\pi(j)$ 表示沿一条从零到顶、每步升一档的路径 $\pi$，坐标 $i$ 前 $j$ 次上升的 $G$ 增量之和。存在至多 $L+1$ 条路径及正整数权 $a_\pi$，置 $D=\sum_\pi a_\pi$，使

$$
D\min G=DG(0)+\sum_i\min_{0\le j\le\ell_i}\sum_\pi a_\pi C_i^\pi(j).
$$


任一加权路径族给出下界，有限极小极大定理和线性规划基解给出等号及条数界。$F$ 可为零时不能直接取对数。[B01 第 18 节](../assets/RAINBOW-THEOREMS.md) 给出精度和取整细节。[B23–B29](../assets/RAINBOW-SHARED-CAPACITY.md) 处理同型同步、异型菜单和容量切换。[B31–B32](../assets/RAINBOW-FOUR-ORDERS.md) 在额外构造参数下给出四种顺序的证明，包括十万区、五十万个二档单位的实例。一般层状族只享有上述 $L+1$ 保证。

<a id="extra-b"></a>

## 乙　整数表、配对、容错与缺口

**整数等式约束下的负相关。** 给定整数矩阵 $A$、整数向量 $b$ 和有限整数盒 $B$，设 $P=B\cap\{x:Ax=b\}\ne\varnothing$。若非零整数核向量 $g$ 不能写成两个非零、逐坐标与 $g$ 同向且不相互抵消的整数核向量之和，称之为原始调整。若存在 $x,x+g\in P$，称 $g$ 可用。对整数矩阵 $U,V$，[B33](../assets/RAINBOW-INTEGER-FIBERS.md) 给出下列等价性。

- 每个可用的原始调整都满足 $(U_ig)(V_jg)\le0$，对所有行 $i,j$ 成立。
- 对一切正支撑为整数区间的非负对数凹坐标权重 $w_l$，只要 $Z=\sum_{x\in P}\prod_lw_l(x_l)>0$，按 $\Pr(X=x)=Z^{-1}\prod_lw_l(x_l)$ 抽样就有 $\operatorname{Cov}(f(UX),h(VX))\le0$，其中 $f,h$ 可为任意逐坐标非降实函数。

因此可先改动各坐标的区间限制再检验。必要性针对全体这些权重。单一固定分布的协方差符号不蕴含上述逐调整条件。

**号码不能重复的配对。** 每项是一对互异号码，解要求所有项的端点两两不同。以下三个结论的输入分别规定了次序、同表匹配结构与表间重叠。

- [B34](../assets/RAINBOW-ORDERED-DENSE.md) 给 $n$ 人各指定一张子表，逐对写 $x<y$，按 $x$ 严格递增排列。每张表或者至少 $n$ 项且 $y$ 严格递减，或者至少 $2n-1$ 项且 $y$ 严格递增。若所用子表端点并集大小至多 $2n+2$，则可各选一项。
- [B41](../assets/RAINBOW-MANY-TABLES.md) 至 [B43](../assets/RAINBOW-MANY-EXAMPLES.md) 给 $k$ 类正需求 $a_i$，总数 $m=\sum_i a_i$。每类一张匹配表，表间重叠任意。将表长升序重排为 $n_1\le\cdots\le n_k$。若 $n_j\ge m+j-1$ 对每个 $j$ 成立，则能同时满足全部需求。这里保证从现成的表中选出解，不给出素数候选本身的下界。
- [B36](../assets/RAINBOW-TWO-MATCHINGS.md) 中红、蓝两张嵌套匹配表各长 $n$，需求 $a,b\ge1$ 且 $a+b=n-1$，两表共有 $c$ 个不同号码。最后一人使用两端同向严格递增的表。保证全员选满的最小统一表长在 $c<n$ 时为 $1$，在 $n\le c\le2n-3$ 时为 $c$，在 $2n-2\le c\le2n$ 时为 $2n-1$。若改成交换群上的两种指定和值 $u\ne v$，交替行走两步等于平移 $v-u$。圈分量会使可达配额出现缺口，见 [B37](../assets/RAINBOW-TWO-SUMS.md) 与 [B44](../assets/RAINBOW-QUOTA-RESILIENCE.md)。

**换入一次与全部换完。** 有 $k$ 项旧任务和 $k+s$ 项新任务，同侧相容。给定新项集 $J$，一次等量换入恰为 $J$ 的充要条件是 $|J|\le k$ 且 $|N(J)|\le |J|$，这里 $N(J)$ 是与之冲突的旧项集。必要性来自必须移走所有邻项，充分性由补删至所需数量得到。逐批不可逆换完的最小批量上限另见 [B35](../assets/RAINBOW-EXCHANGE.md)。当 $k\ge2,s\ge1$，且每个新项最多冲突两项旧任务，或旧项满足 $\sum_x(\deg x-2)_+\le2s$ 时，最坏的批量上限为

$$
F(k,s)=\max\bigl(\{2\}\cup\{t\in\mathbb Z_{\ge3}:M_s(t)\le k+s\}\bigr).
$$


$M_s(t)$ 是简单图中边数减顶点数为 $s$、围长至少 $t$ 时的最小边数。[B38](../assets/RAINBOW-GIRTH.md)、[B39](../assets/RAINBOW-GIRTH-CERTIFICATES.md) 给出 $1\le s\le9$ 的整数公式及证书。[B40](../assets/RAINBOW-CLAW-COUNT.md) 另计同时被阻挡的候选，需核对其冲突图条件。

**先禁用，后分配。** 设 $\mathcal D$ 为可禁用资源的有限集，$\mathcal M$ 为允许的分组方案集，$Q(M,D)$ 表示在名单 $D$ 下按方案 $M$ 能实现的需求向量集。令 $\mathcal Q$ 为可接受的向量集，$\kappa$ 为非负禁用费。应计算

$$
\tau=\min\left\{\sum_{u\in D}\kappa_u:D\subseteq\mathcal D,\,
  \forall M\in\mathcal M,\ Q(M,D)\cap\mathcal Q=\varnothing\right\},
\qquad\min\varnothing=+\infty.
$$


预算 $b$ 可保证成功当且仅当 $b<\tau$。必须用同一份名单使全部分组失效。若另要求在获知名单前把需求定死，则应先固定单点集 $\mathcal Q$ 再优化。[B54](../assets/RAINBOW-RELAY.md) 至 [B59](../assets/RAINBOW-RELAY-EXAMPLES.md) 分析多分组短缺，[B60](../assets/RAINBOW-BANDSUM.md) 至 [B66](../assets/RAINBOW-BANDSUM-EXAMPLES.md) 分析余类端点、分量合并和允许配额集。[B67](../assets/RAINBOW-FACETS.md) 至 [B72](../assets/RAINBOW-FACETS-EXAMPLES.md) 在 $N=1\,201\,200$、间距 $6,12,18,24$ 的指定镜像素数图和该篇规定的独立扩张上给出全配额判据。原图单位费用下，需求 $(1028,740,1235,760)$ 和 $(1029,740,1234,760)$ 的 $\tau$ 依次为 $296,297$。取满两个颜色时的奇偶限制不能从实数松弛中省去。

两种相关判据的量词如下。

1. [B45](../assets/RAINBOW-RISK.md) 至 [B47](../assets/RAINBOW-RISK-EXAMPLES.md) 讨论先设计抽样分布、再指定禁组。若各行内部相容，令 $b_i(S)$ 为第 $i$ 行中与 $S$ 内其他行所有候选都相容的项数除以需求 $a_i>0$。按行序剔除与任一前行原始候选冲突的项时，最佳最小保留比例为 $\min_{\varnothing\ne S}\max_{i\in S}b_i(S)$。此最优性限定在上述删法内。
2. [B48](../assets/RAINBOW-POOLS.md) 至 [B53](../assets/RAINBOW-POOL-EXAMPLES.md) 中，池 $j$ 可服务行集 $I_j$，容量 $c_j$，行启用费 $p_i$，各参数为非负整数。令 $C(S)=\sum_{j:I_j\cap S\ne\varnothing}c_j$。在两行共用某池时连接它们。若每个非空连通行集 $S$ 满足 $C(S)\ge\sum_{i\in S}(a_i+p_i)-\max_{i\in S}p_i$，则有非负整数分配 $x_{ij}$，在 $i\notin I_j$ 时为零，行和为 $a_i$。每池实际行集 $A_j=\{i:x_{ij}>0\}$ 满足 $\sum_i x_{ij}+\sum_{i\in A_j}p_i-\max_{i\in A_j}p_i\le c_j$，空集最大值取零。这是一般充分条件，森林结构的精确算法另见 [B49](../assets/RAINBOW-POOL-TREE.md)。

**整数缺口的精确通用门槛。** 每张有限表独立选一项 $(y_1,\dots,y_r,t)$，为总和至多 $h\ge1$ 的非负整数向量，另带任意模 $d\ge1$ 标签。固定前 $r$ 个分量的总数和标签总余类。记可达的最后一项总数集为 $S\ne\varnothing$。每个自由位置只给最后一项加 $0$ 或 $1$。对 $r\in\{0,1,2\}$，[B73](../assets/RAINBOW-ATOMS.md) 至 [B77](../assets/RAINBOW-ATOMS-SOLVE.md) 给出

$$
\min\{z\ge0:\ \text{对所有上述实例},\ S+\{0,\ldots,z\}
=[\min S,\max S+z]\cap\mathbb Z\}=dh^{r+1}-1.
$$


这里 $z$ 取整数。对单个实例，所需数目等于最大相邻差减一，单点集取零。若 $r=1$ 且每表 $y_1$ 跨度至多 $k\le h$，通用值改为 $dW(h,k)-1$，其中 $W(h,0)=h$，$W(h,1)=2h-1$，$2\le k\le h$ 时 $W(h,k)=(2k-1)h-k(k-1)$。证明把两端方案之差拆成极小平衡块。$r=2$ 的上界使用 [B76](../assets/RAINBOW-ATOMS-PLANE.md) 列明的外部两方程行列式定理，最坏例子和程序构造应分别核验。

**两方程问题中已写入 Lean 的面积估计。** 这一中间命题另见 QuotaAreaBound 的 `isolated_area`。设 $H$ 是有限交换群，$U$ 为有限位置集，$p_i=(y_i,h_i)\in\mathbb Z\times H$，$f_i\in\mathbb Z^2$。$S,T\subseteq U$ 非空，满足 $\sum_{i\in S}p_i=\sum_{i\in T}p_i=0$，且都不含非空真零和子集。再假定

$$
\left\{\sum_{i\in I}p_i:I\subseteq S\right\}
\cap\left\{\sum_{j\in J}p_j:J\subseteq T\right\}=\{0\},
\qquad \exists i\in S\cup T,\ y_i\ne0.
$$


令 $v_i=(y_i,f_i)^{\mathsf T}$，$\Delta=\max_{i,j,k\in U}|\det(v_i,v_j,v_k)|$。则

$$
\left|\det\left(\sum_{i\in S}f_i,\sum_{j\in T}f_j\right)\right|
\le |H|\Delta .
$$


为看清上界来源，对 $A=S,T$ 写 $\mathcal P_A=\{(i,j)\in A^2:y_i\ge0>y_j\}$，$b_A=\sum_{i\in A}(y_i)_+$。令 $m_{ij}=y_if_j-y_jf_i$，$d_{ij}=y_i-y_j$。零和性给出 $\sum_{(i,j)\in\mathcal P_A}m_{ij}=b_A\sum_{i\in A}f_i$。当 $b_Sb_T>0$ 时，沿两对指标分别展开行列式，得到 $|\det(m_{ij},m_{kl})|\le\Delta\min(d_{ij},d_{kl})$。前缀计数引理 给出

$$
\sum_{(i,j)\in\mathcal P_S}\sum_{(k,l)\in\mathcal P_T}
\min(d_{ij},d_{kl})\le |H|b_S b_T .
$$


应用三角不等式并除以 $b_Sb_T$ 即得结论。若 $b_S=0<b_T$，则 $S$ 上的 $y_i$ 全为零，改用 $|S|\,|\mathcal P_T|\le |H|b_T$ 和 $|\det(f_i,m_{kl})|\le\Delta$。交换两组覆盖另一种情形。这里的前缀计数分别对应 `coupled_count`、`flat_count`，其共同输入见环绕区间与平移检测。这一步保留了“公共子和只有零”的假设，单独使用尚不足以证明 B76 的全部结论。

**满秩时的公因数修正。** 设 $w_i\in\mathbb Z^2$，$g_i\in\mathbb Z$，位置集 $U$ 有限，允许重复列。假定 $\operatorname{rank}_{\mathbb Q}(w_i)_{i\in U}=2$。取 $T\subseteq U$ 为非空极小零和位置集，即 $\sum_{i\in T} w_i=0$ 且无非空真子集具有该性质。写

$$
D_2=\gcd_{i,j\in U}|\det(w_i,w_j)|,\qquad
D_3=\max_{i,j,k\in U}|\det(v_i,v_j,v_k)|,\qquad
v_i=(w_i,g_i)^{\mathsf T}.
$$


有 $D_2>0$ 且 $D_2\left|\sum_{i\in T} g_i\right|\le D_3$。满秩条件施加给整个 $U$，不要求 $T$ 满秩。按 [B76](../assets/RAINBOW-ATOMS-PLANE.md) 所引 Puniru 的两方程工作论文，整数收益版本的本地形式化见公因数换坐标、秩不足时的补列与行列式定理。这是对原稿外部输入的补充。

例如 $w_1=(2,0),w_2=(0,3),w_3=(-2,-3)$，收益依次为 $4,5,6$。$D_2=6$，$D_3=90$，三列组成一个极小块，收益为 $15$，达到上界。若各改动至多用一次，则保持两项合计不变的收益集恰为 $\{0,15\}$，故需且只需 $14$ 个自由位置。对共享容量为 $h$ 的一般表，各列改动 $v$ 满足 $\sum_j(v_j)_+\le h$ 及 $\sum_j(-v_j)_+\le h$。从线性函数的六项检查导出三次方上界。两次增添等式的源码写出了循环标签时 $dh^3\le z+1$ 的充要条件。源码范围与逐文件核验进度分开记录。

<a id="third-b"></a>

## 乙　从固定总数到不可拆方案的计数

**两档配额。** 在 [B78–B82](../assets/RAINBOW-ATOMS-DETERMINANT.md) 的独立表模型中，各表选一项 $(a,b,c,\lambda)$。前三项是和不超过正整数 $h$ 的非负整数，$\lambda$ 属于模 $d$ 的循环群。固定前两项和标签的总和，要求至少存在一个方案。若表内任意两项的第一坐标差属于 $\{0,\pm k\}$，$1\le k\le h$，令 $q=h-k$。每个自由位置可独立把第三总数增加零或一。使第三总数可达集合必为无缺口整数区间的最少通用位置数为

$$
d(h^2+hq+q^2-T)-1,
$$


其中 $q=0$ 时 $T=0$，否则 $T$ 是 [B82 式 (1)](../assets/RAINBOW-ATOMS-PAIR.md) 在 $p,r\ge1$、$p+r\le h+q$、$\gcd(p,r)=1$ 上的最小值。独立性需在合并相互依赖的表以后检查。换成任意有限交换群时，该篇只保证用 Davenport 常数代入所得的上界。

**同一互素点同时控制三项。** 令 $p,r$ 为正整数，整数步长只能取 $1,\ldots,p$ 和 $-1,\ldots,-r$。非空列总和为零，且没有和为零的非空真子列，子列不要求连续。令 $m,n$ 为正、负项数，$P$ 为正项和。定义

$$
\mathcal C=\{(w,v)\in\mathbb Z^2:1\le w\le r,\ 1\le v\le p,\ \gcd(w,v)=1\}.
$$


[B83–B87](../assets/RAINBOW-COPRIME.md) 给出同一 $(w,v)\in\mathcal C$ 满足 $m\le w,\ n\le v,\ P\le wv$。反向取 $w$ 个 $+v$ 和 $v$ 个 $-w$，由互素性只能全选或全不选才能配平。因此对定义在三个正整数上、分别单调不减的实函数 $f$，有

$$
\max_{\text{极小零和列}} f(m,n,P)=\max_{(w,v)\in\mathcal C}f(w,v,wv).
$$


以 $p=66,r=936$ 为例，最长为 $999$ 项，有两种整数多重集。最大总量为 $61\,446$，其唯一最优多重集有 $997$ 项。要求恰好达到给定三坐标时，支配关系本身不足以判定可行性。

**固定总量的逆问题。** 设两列正整数的项数为 $m,n$，各自总和均为 $P=mn+E$，要求只能同时取空或同时取满才能等和。计数区分左右，不计排列。若 $E<0$ 则无解。$0<E<\min(m,n)$ 的完整分类见 [B91](../assets/RAINBOW-LAYERS.md)。当 $m\ge2,E>0,n>(3E+3)(m+E)$ 时，[B92](../assets/RAINBOW-LONG.md) 给出的两类同余及最大若干项比较证书至少有一类成立，当且仅当两列不可约。该长度界只保证充分大。

- 指定步长上限且 $E>0$ 时，[B93](../assets/RAINBOW-COUNT.md) 的计数、按编号构造和反查可在 $2^{O(E)}$ 乘输入位长多项式的时间内完成。$E=0$ 使用独立分拆公式。
- 不设步长上限，固定 $m\ge1,E\ge0$，[B94](../assets/RAINBOW-SERIES.md) 给出关于 $n$ 的最终准多项式、有效起点和最小准周期。例如 $m=5,E=5,n\ge181$ 时，按 $n\bmod 30$ 使用四次多项式，首项均为 $n^4/720$，最小准周期为 $30$。这描述方案数，不是整数序列本身周期重复。

**增加群标签。** 要求整数和与有限交换群中的标签和同时为零，再按这个联合条件判定极小性。循环群的计价与全部取等见 [B88](../assets/RAINBOW-MASS-TAGS.md)。[B95–B97](../assets/RAINBOW-MASS-GROUPS.md) 区分可贴标签的整数多重集与不同贴法，并说明何时允许零步。对任意有限交换群 $H$，[B98](../assets/RAINBOW-TAIL-QUOTIENT.md) 在大总量区间把负项分类转到 $(\mathbb Z\oplus H)/\mathbb Zg$，其中 $g$ 是所有正项共同的步长与标签。必须先满足该篇的严格门槛。

[B99](../assets/RAINBOW-TAIL-TWO.md) 专取 $H=(\mathbb Z/2\mathbb Z)^2$、无零步且标签有序。在 $p=66,r=936$ 时，最大总量为 $123\,816$，取等的正项数为 $1\,876$，负项数为 $133$，去标签后有 9 个整数多重集，保留标签有 $8\cdot24+792=984$ 个。该公式与 [B95](../assets/RAINBOW-MASS-GROUPS.md) 的早期上下界分别阅读。固定 $p=66$ 时 $r\ge719$ 足以使用新公式。

**核验边界。** [三坐标与长列核验记录](../worklog/2026-12-29-atom-structure.md)最后一批包含 138 个 Lean 模块、893 条公开声明、165 条 Python 核验命令，批次包含此前的基础模块。计数器与最小准周期算法用推导及程序对照核验。另见[多标签核验记录](../worklog/2026-12-30-atom-groups.md)，不能把上一批的编译范围延伸到后来的任意商群结论。

[返回本版目录](README.md) · [乙组完整推导](B.md) · [乙组索引](B.md)
