# 同时配平余数格和查询二次矩的整数子集

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-r)　·　[11　小模数识别与查询下界](../INDEX.md#t11)

2026-12-16 · [数学资产库](../MATH-ASSETS.md) · [分数配权](PRIME-REMAINDER-DESIGNS.md) · [无权算术输入](PRIME-REMAINDER-BOXES.md) · [多行判别](REMAINDER-COIN-BOUND.md)

**结论。** 七类真实候选可各选出 $K$ 个不同整数。所有 $d\le W$ 的余数格偏差同时为 $O(\sqrt{W\log(2W)})$ 行，并可控制查询振幅的整个二次矩。在这些子集内均匀独立抽行，若 $H^{2t}\le W$，每行允许 $t$ 次模数不超过 $H$ 的相干查询，则等先验区分任两类达到 $2/3$ 至少需要 $\Omega(K^2/W^3)$ 行。纸面推导，算术部分沿用前篇的好目标条件。

## 1. 有限版本与算术接口

令 $P=\operatorname{lcm}(1,\ldots,W)$，$N$ 为偶数，$\mathcal U_N(d)=\{a\bmod d:(a(N-a),d)=1\}$，$s_d=|\mathcal U_N(d)|$。在 $\mathcal U_N(P)$ 上取均匀参照 $U$。给出有限个整数 $q_i$，各自模 $P$ 属于允许类。假设有实数 $x_i\in[0,1]$，总和为整数 $K\ge1$，且

$$
\sum_{i:q_i\equiv a\bmod d}x_i=K/s_d,\qquad
a\in\mathcal U_N(d),\quad d\le W .
\tag{1}
$$

取 $D\le\sqrt W$ 为正整数。令 $V$ 为所有模 $d\le D$ 的实函数的张成空间，取 $L^2(U)$ 下的正交归一基 $\Phi$，列长 $r\le\sum_{d\le D}d\le D^2$。有两个恒等式

$$
\sum_i x_i A_i=K I_r,\qquad \|\Phi(a)\|_2^2=r,\qquad A_i=\Phi(q_i)\Phi(q_i)^\top .
\tag{2}
$$

第一式因基函数乘积展开为模数至多 $D^2$ 的函数之和。第二式来自对称性。按中国剩余定理分解到各素数幂。最低位可任意置换允许数字，其余位逐位置换，保持每一级同余关系并能把任意允许点送到任意另一点。因此这些置换保持 $U$ 和 $V$，在基上正交作用。基值平方和处处相等，取平均得 $r$。特别地 $\|A_i\|_{\rm F}=r$。

## 2. 保住总数的联合取整

只用一个外部差异定理。按 [Dadush 等对 Banaszczyk 定理的表述](https://arxiv.org/abs/1612.04304)，欧氏范数不超过 $1/5$ 的一列向量可选正负号，使其和落入指定的标准高斯测度至少为 $1/2$ 的对称凸体。

令 $c_i$ 收集第 $i$ 行对全部允许余数格的指示值，维数至多 $W^2$，$\|c_i\|_2=\sqrt W$。对任意一批互不相交的行对 $(i,j)$，取直和向量

$$
\left(\frac{A_i-A_j}{20r},\ \frac{c_i-c_j}{20\sqrt W}\right).
$$

第一块用全体实矩阵的 Frobenius 内积，第二块用通常内积。每个向量的范数至多 $\sqrt2/10$。取凸体

$$
\|Z\|_{\rm op}\le C\sqrt r,\qquad \|v\|_\infty\le C\sqrt{\log(2W)} .
$$

绝对常数 $C$ 充分大时，两块各有至少 $3/4$ 的高斯测度。第二块直接对坐标求并。第一块在两份单位球面各取 $1/4$ 网，按不交小球体积每网至多 $9^r$ 点。网点对的 $u^\top Z v$ 都是标准正态，算子范数至多为这些绝对值最大值的两倍。对至多 $9^{2r}$ 对求并即可。因此同一组符号可把两块未缩放的和分别控制在 $O(r^{3/2})$ 和 $O(\sqrt{W\log(2W)})$。

先假设 $x_i$ 均为以 $2^k$ 为分母的数。分子为奇数的行数为偶数，任意配对。对每一对，一个分子加 1，另一个减 1，用上述符号决定方向。总和保持，数值留在 $[0,1]$，分母可减半。这一步给两块带来的误差各乘 $2^{-k}$。依次做至分母为 1，几何级数之和小于 1。

一般 $x_i$ 先在网格上向下取整，再从有小数余量的行中选足所缺的格数各加一个单位，保持总数且逐坐标误差至多 $2^{-k}$。对固定输入令 $k\to\infty$，在有限个可能的输出中取常值子列。故有 $K$ 行集合 $\mathcal B$ 同时满足

$$
\boxed{\begin{aligned}
\max_{d\le W,\ a\in\mathcal U_N(d)}
\left|\#\{i\in\mathcal B:q_i\equiv a\bmod d\}-K/s_d\right|
&\ll\sqrt{W\log(2W)},\\
\left\|K^{-1}\sum_{i\in\mathcal B} A_i-I_r\right\|_{\rm op}
&\ll r^{3/2}/K.
\end{aligned}}
\tag{3}
$$

这里按行号选择。原输入无重复整数时，输出也无重复。没有声称可高效找出符号。

## 3. 放回七类真实整数

固定 $B,R>0$，$L=\log X$，$W=\lfloor L^B\rfloor$。沿用[七类因子盒](PRIME-REMAINDER-BOXES.md)及[正权式 (1)](PRIME-REMAINDER-DESIGNS.md)。除去 $O(XL^{-R})$ 个目标后，对每个 $.9X<N\le X$ 的好偶数，各类行数 $n_j\gg X/L^5$，每类的正权 $h_j$ 可取在 $[1/2,3/2]$ 内。取 $K=\lfloor\min_j n_j/2\rfloor$，置 $x_i=Kh_j(q_i)/n_j$，就满足 (1)。七类分别取整，参照和基相同。

选 $D=\lfloor\sqrt W\rfloor$。对于任意 $H^t\le D$，查询振幅空间包含在 $V$ 内。限制到子空间只缩小式 (3) 的二次型误差。[偏硬币界式 (2)](REMAINDER-COIN-BOUND.md)于是给出

$$
p_{\rm succ}\le\tfrac12+O(\sqrt b\,r^{3/2}/K),\qquad
p_{\rm succ}\ge2/3\ \Longrightarrow\
 b\gg K^2/r^3\gg X^2/L^{10+3B}.
\tag{4}
$$

同一批子集覆盖上述所有 $H,t$。例如 $H=\lfloor L^2\rfloor$、$t=1$、$B=4$，行数下界是 $\Omega(X^2/L^{22})$。若只关心一张固定菜单，可在第 1 节直接用那张菜单的至多 $t$ 个模数的联合余数空间，传递性和乘积上界仍适用，取实际维数 $r$。

若先公布宽度至少 $XL^{-C_1}$ 的区间编号，用[分格配权第 5 节](PRIME-REMAINDER-DESIGNS.md)在每格每类取共同数量 $K_0\gg X/L^{5+4C_1}$。给定整串格号，各行独立且每行均有相同上界，故 (4) 可将 $K$ 换成 $K_0$，最后对与类别无关的格号串取平均。

**量词。** 这是存在一批特别选出的等量子集，观察时有放回独立抽样，故所需行数可以超过集合大小。没有给出完整自然样本同样强的界，也没有处理无放回访问或精确汇总。好目标输入已包含各类非空，不能用来推出每个偶数都有分拆。
