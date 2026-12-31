# 两个同名标记，四列计数恢复整棵树

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-p)　·　[H04　图与序列重构、周期级数](../five-research/H.md#h04)

[总览](../five-research/H.md) · [度数和冲突的处理](PAIR-PEEL.md) · [无标记装饰反演](PAIR-DECORATION.md) · 算法 · 独立枚举 · [核验](../five-research/H.md)

## 1. 输入和结论

$T$ 是有限树，$n$ 个点，每点带正整数权 $w_v$。在任意两个不同顶点做相同的标记。对顶点子集 $A$，记 $w(A)=\sum_{v\in A}w_v$，$\partial A$ 为恰有一端属于 $A$ 的边集，$k(A)$ 为诱导森林的分量数。该子集贡献

$$
x^{w(A)}2^{|\partial A|}.
$$

每一列把指定条件下所有子集的贡献相加，按 $x$ 次数保留整数系数。

| 列 | $k(A)$ | 被选中的标记数 |
| --- | ---: | ---: |
| $C_0$ | 1 | 0 |
| $C_1$ | 1 | 1，无从区分哪一个 |
| $H$ | 1 | 2 |
| $D$ | 2 | 2，两个标记可以同处一个分量 |

**定理。** 仅由 $n,C_0,C_1,H,D$ 可以唯一恢复树、全部点权和无序的标记对，唯一性按保权保标记的图同构理解。单位权时 $n=\deg H$。标记不要求位于树叶、中心、最长路上，也没有关于直径、分枝数或重复枝条的限制。一般点权下算法的多项式长度依赖总权，超大二进制权值可能导致很长的系数表。

读数来自树本身。若标记是人为添加的，还需说明怎样从题目给定的观测中读出这些列。第 5 节给出了无需顶点标签的应用。

## 2. 收缩后可以准确剔除哪些项

对任意带根树 $U$ 定义 $R_U$ 为所有含根连通子集之和。按子女分解，

$$
R_U=x^{w_{\rm root}}\prod_{V\ \text{为子树}}(2+R_V).
$$

每棵非空 $V$ 的 $R_V$ 首一，模 2 只剩最高项 $x^{w(V)}$，常数项为零。因此 $2+R_V$ 满足素数 2 处的艾森斯坦判据。在 $\mathbb Z[x]$ 上分解 $R_U$，$x$ 的次数给出根权，其余每个首一因子减二后递归还原一个子树，保留重数。根编码的唯一性见 `PairRootCode.code_same`。

有根二元连通集多项式和不可约性已有 [Burghart 的工作](https://arxiv.org/abs/2302.08394)。[Shuhao Yan 的研究台代码](https://github.com/CGandGameEngineLearner/goldbach-proofs/blob/1b881c75768ac3d294ec63e5df651510c890416c/lean/Conjectures/ChromaticTrees/SubdivisionProductAndLeafDescent/Cards/Factors.lean)还处理了素数分子、有理边界权的一元分解。下文使用它的单位权特例及正整数点权推广。新的问题在于没有任何一个已定向的根读数。

在证明中任取标记路径的一个方向，把路径边删掉。路径上 $m$ 个点依次成为 $m$ 棵挂树的根，设其编码为 $u_1,\ldots,u_m$。同时含两标且连通的集合必选满路径，因此

$$
H=\prod_i u_i
   =x^{W}\prod_{\text{所有直接旁枝 }V}(2+R_V).
$$

这里 $W$ 是路径点权总和。这正是把整条路径收缩为权 $W$ 的单根后得到的根编码。它确定了全部旁枝，尚不要求知道每一枝原来挂在哪个点。由 $n$ 减去全部旁枝的点数得到 $m$。

在收缩树上直接计算两个量。

- $O$ 取避开收缩点的连通集。它恰好包括原树中完全避开路径的连通集。
- $E$ 取包含收缩点且恰有两个分量的集合。它恰好包括原树中两标属于同一分量的两分量集。

这两种对应都保持总权和跨界边数。第二种对应需要路径全选，正是两标同分量强制的条件。故 $O,E$ 完全由 $H$ 决定。

## 3. 从混在一起的前后两端恢复方向

下面的乘积恒等式适用于任意交换环中的有限非空序列。$P,S$ 分别是所有非空前缀、非空后缀的乘积之和，均含全段 $H$。$I$ 是所有非空连续段的乘积之和。$G$ 遍历中间至少空一项的非空前后缀对，对两段乘积再求和。则

$$
PS=G+H(m-1+I). \tag{1}
$$

展开左边。中间有空档时得到 $G$，两端恰好接上时有 $m-1$ 个切口，每个贡献 $H$。其余情况的重叠部恰好逐一遍历所有非空连续段，重叠部的每一项多乘一次。见 `PairPath.overlap`。

令 $A=2(P-H), B=2(S-H)$。它们是分别只选首标或尾标的连通列。与路径相交但避开两端的连通集有两条路径边跨界。两标分离的两分量集与路径相交于有空档的两段，也有两条路径边跨界。于是

$$
C_1=A+B,\qquad C_0=O+4(I-P-S+H),\qquad D=E+4G.
$$

代入 (1) 恰得

$$
\boxed{A+B=C_1,\qquad AB=D-E+H\bigl(4(m-1)+C_0-O\bigr).} \tag{2}
$$

右边各项都已知。整环中，若 $A+B=A'+B'$ 且 $AB=A'B'$，则 $(A-A')(A-B')=0$。只能把两条多项式整条交换。逐个次数或逐个数值点独立选方向会破坏这个论证。

程序取判别式 $(A+B)^2-4AB$ 的首项为正的整系数平方根，零时取零。逐次整除并完整回代即可。证明唯一性时不需要开方。

## 4. 不枚举路径的排列

从任一方向得到 $P=A/2+H$ 后，写

$$
P=u_1(1+P_{\rm tail}),\qquad H=u_1 H_{\rm tail}.
$$

$H_{\rm tail}$ 的每个首一素因子常数项只能为 0 或 2，$1+P_{\rm tail}$ 的常数项是 1，二者互素。因此

$$
u_1=\operatorname{monic\,gcd}(P,H).
$$

更新 $P\leftarrow P/u_1-1,\ H\leftarrow H/u_1$，重复，直到 $(P,H)=(0,1)$。逐块解根编码，按照路径次序连接根。另一个方向恰好给出相反次序。所有旁枝都允许重复。程序把结果重新编码，验证输入各列。

更一般地，式 (1) 和同和同积的分离只需在整环中工作。只要允许的非零块满足“全段乘积和前缀和共同确定第一块”，就能逐块递推。这个条件和结论独立于树，见 `PairPath.separable` 与 `recover`。整数多项式上，首一、常数项为零、与每个常数项为 1 的多项式互素是一组充分条件。

`PairRootCode.reconstruct` 证明了挂树列上的反演。`PairRootCode.recover_walk` 从两种根色的拼接递推重新导出读数，含 $O,E$ 两项。算法的前向动态规划在原图上任取根，记录根色、已选分量数、命中标记数，不先找标记路径。合并一条边时，若两端都选则总分量数减一，颜色不同时权乘二。分量数超过二即可截断，后续合并不会使已记录一侧的分量数减少。

## 5. 给无标记题使用

[Aliste-Prieto、Martin、Wagner 和 Zamora](https://arxiv.org/abs/2402.10333)及研究台已验证的[子森林计数引擎](https://www.goldbach.tech/problems/chromatic-trees/?lemma=L-chromatic-trees-csf-subforest-invariants-engine)说明普通树色对称函数决定广义度表。把它写为选点数 $j$、内部边数 $e$、跨界边数 $b$ 的联合计数。研究台 `genDeg` 的后两项顺序是 $b,e$。单点行恢复度数多重集。树的诱导子图是森林，因此 $j-e$ 给出分量数，$2e+b$ 给出度数和。

**推论。** 若有若干完整度数类合起来恰有两个点，且从 $(j,2e+b)$ 能确定命中它们几个，则广义度表已经确定整棵无标记树，因而普通色对称函数也确定它。可在已知度数多重集上做一次子集和动态规划检验该条件。同表的另一棵树自动有相同的度数多重集，无需再要求它预先属于这个类。

例如除两点外度数均为 $1\bmod m$，两点度数均为 $1+r\bmod m$，且 $0,r,2r$ 两两不同模 $m$。读 $(2e+b-j)\bmod m$ 即可。特别地，允许任意多个度数为 $1,4,7,10,\ldots$ 的点和恰两个二度点。

**允许偏差的判据。** 更一般地，设有两个不同的点组成 $M$，各点满足

$$
\deg v=1+Bq_v+d\,\mathbf 1_{v\in M}+\epsilon_v,\quad
 q_v,\epsilon_v\in\mathbb N,\quad
 E=\sum_v\epsilon_v<d,\qquad 2d+E<B.
$$

读数为 $\lfloor((2e+b-j)\bmod B)/d\rfloor$。因为任意子集上的偏差在 $[0,E]$ 中，取模不会卷回，整除后偏差消去。见 `PairGraph.band`。

**两个大度数就够。** 若 $n$ 点树有两个不同顶点，其度数均严格大于 $(n+1)/3$，则同广义度表的任意树都与它同构，普通色对称函数相同也足够。两点不必同度或相邻。取 $d$ 为这两点最小度数减一，令 $q_v=0$，剩下的偏差非负。握手定理给出 $E=n-2-2d$。假设正好给出 $E<d$，所以取 $B=3d$ 即可。见 `PairGraph.two_large`。这个阈值是本论证的充分界，未声称它是重构的必要条件。[Wang、Yu、Zhang](https://arxiv.org/abs/2308.03980) 已处理恰有两个分枝点的情形。这里允许其余分枝点任意多，代价是要求这两个点足够大。

**不等度数的改进。** 设 $D_1\ge D_2$ 为两点度数，$a=D_1-1,d=D_2-1$。若 $D_1+2D_2>n+1$，其余点的度数减一之和小于 $d$，所以对 $2e+b-j$ 用 $d,a+d$ 两个截点就能判断命中数。见 `PairGraph.two_unequal`。如允许先剔除能直接计数的项，[后续推导](PAIR-PEEL.md)把最高两点的充分条件进一步放宽到 $D_1+2D_2\ge n$，还可用非叶点数继续放宽。

**与单根判据的具体差距。** 取 $k\ge2$ 个点排成链，给每点补叶使其度数为 4，再在两个不同链点各细分一条叶边一次，共 $3k+4$ 点。度数 $1,2,4$ 各有 $2k+2,2,k$ 个。若按[研究台单根度数和判据](https://www.goldbach.tech/problems/chromatic-trees/?lemma=L-chromatic-trees-degree-sum-root-reconstruction)，只看大小 2 的集合就有下表的两个歧义和。

| 候选根的度数 | 两个度数和 | 对应的相邻度数类型 |
| ---: | --- | --- |
| 1 | 3、5 | $1+2,1+4$ |
| 2 | 3、6 | $2+1,2+4$ |
| 4 | 5、6 | $4+1,4+2$ |

每种类型都确有边，故有连通见证。因为各度数至少重复两次，同时可找到含指定根及不含它的同度数和二点集，后二者不要求连通。故该判据对任何单根都不能启动。双点判据只看模 3，直接覆盖全族。这里比较的是该条充分判据，无意排除其他可能的证明。

**六分枝的六种主干都能出现。** 任选六点树 $K$，指定其中两个叶点。在每条主干边上加入 $s\ge1$ 个二度点。置 $R=16+5s$，向指定的两点补叶至度数 $R+2$，给其余四个原点补叶至度数 5。握手定理给出

$$
n=3R+4,\qquad 3(R+2)=n+2,\qquad
 \operatorname{diam}(T)=(s+1)\operatorname{diam}(K)+2.
$$

六个分枝点之间都有细分，直径无上界。每个 $s$ 都满足大度数条件，并且只多出一个整数单位。六种 $K$ 与 $s=1,2$ 的 12 张树全部通过无标签反演，其中 3 张直径为 8，12 张都能在大小 2 的行排除上述单根判据。测试从广义度表开始，幂和基到广义度表的程序另以小树逐格复核。这里覆盖六分枝和直径八问题的子族。

**带权核。** 若题目已经给出树核上同时记录 $j,w(A),e,b$ 的表，命中数能由这四项确定时，同一反演适用。例如核上恰两点权 $q'$，其余均为 $q\ne q'$，则命中数为 $(w(A)-qj)/(q'-q)$。对每个非叶点都邻接叶子的树，取核权为一加它旁边的叶数。可用 [Davis 等的联合核表提取步骤](https://itsdavis.com/solved-conjectures/docs/research-results/stanley-tree-subdivisions/proper-diameter-six/)取得该表。这一步另有文献依赖。[无标记两层法](PAIR-DECORATION.md)给出了不必调用联合核表的另一组情形。

## 6. 形式化在什么地方接上普通图

1. `PairGraphModel` 用研究台 [`StanleyM3.Cuts.Model`](https://github.com/CGandGameEngineLearner/goldbach-proofs/blob/1b881c75768ac3d294ec63e5df651510c890416c/lean/Conjectures/ChromaticTrees/ThreeMaxSplitEdgesReconstruction/M04.lean) 的拼接递推计数。`PairGraphPath` 在拼接的两种情况下给出挂树列。`PairGraphStats` 把公式搬回 `SimpleGraph` 的子集和。外变量次数取 $j+n-1-e$，将分量数整体平移 $n-1$，避免局部运算出现负次数。
2. `PairGraph.from_four` 从同阶普通树的四列相同推出存在图同构，且首标送到对方某一标记。`from_stats` 允许命中数由 $j,b,e$ 的任意公共函数给出。正整数点权与两个端点同时对应的结论在挂树列模型中证明，普通图接口只声明上述一端的对应。
3. `PairGraph.degree_table`、`from_csf`、`two_twos` 用研究台的 [`ForestSignature.recover`](https://github.com/CGandGameEngineLearner/goldbach-proofs/blob/1b881c75768ac3d294ec63e5df651510c890416c/lean/Conjectures/ChromaticTrees/CsfSubforestInvariantsEngine.lean) 与 [`DSRR.incidence`](https://github.com/CGandGameEngineLearner/goldbach-proofs/blob/1b881c75768ac3d294ec63e5df651510c890416c/lean/Conjectures/ChromaticTrees/DegreeSumRootReconstruction.lean)。从单点行建立保度双射，任一子集在该双射下保持大小和度数和，所以命中函数自动传到对比树。`from_csf` 使用上游 `UniformPendant.same`，两树的阶数也无需预设相同。

## 7. 边界因子不能随意丢掉

写 $L$ 为单点，$N(U_1,\ldots,U_s)$ 为接在新根下的子树。以下两棵七点有根树不同构，

$$
U=N(L,N(L,N(N(L)))),\qquad V=N(N(L),N(N(L,L))).
$$

若将每条跨界边的权改为 1，二者根编码均为 $x+2x^2+3x^3+4x^4+4x^5+3x^6+x^7$。取三点路径，标记首尾，把 $U,V$ 分别接到首点、中点，再交换这两个挂件。两次的路径块编码相同，收缩树也相同，故边界权 1 下的四列全部相同。两棵十七点树在忘掉标记后仍不同构，程序另用图同构检验确认。边界权 2 能将它们区分。这个反例只针对权 1 的四列，未声称每一列都不可省。
