# 不限制奇偶性的周期调和级数与连续双伽马函数基

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-p)　·　[H21　图与序列重构、周期级数](../five-research/H.md#h21)

[总览](PAIR-METHODS.md) · [连续余切基](PAIR-PERIODIC.md) · [两个奇素数的同余条件](PAIR-ALIGNED.md) · [全奇数版本](PAIR-ODD.md) · [倍数与除数权](PAIR-DILATIONS.md) · [多种权的共同秩](PAIR-GCD.md)

## 1. 结论

记 $\psi=\Gamma'/\Gamma$，$\gamma$ 为欧拉常数。用 $n\ge3,\ w=\varphi(n)/2$，定义

$$
J_n=\{1,\ldots,w\}\cup\{n-w,\ldots,n-1\},\qquad q=\max\{p:p\mid n,\ p\text{ 为素数}\}.
$$

**定理 H。** 下列任一条件成立时，

- $n$ 至多有两个不同素因子。
- $n=2^a p^b q$，$a,b\ge1$，$p<q$ 为奇素数，$q\equiv\pm1\bmod p$。
- $n=p^a r^b q$，$a,b\ge1$，三个奇素数满足[定理 F](PAIR-ODD.md)的同余条件及式 (1)。
- 结合第 7 节的有限秩证书，$3\le n\le5040$，或 $n=2^a p^b q^c$，$a,b,c\ge1$，其中奇素数对满足 $p=3<q\le10000$，或 $5\le p<q$ 且 $2pq\le1000$ 或 $5\le p<q\le43$。

- $n=p^a r^b q^c$，$a,b,c\ge1$，奇素数组满足[定理 L](PAIR-WORDS.md)列出的 27 组条件。该文的核验也包括本定理所需的零号条件。

以下 $\varphi(n)+\omega(n)-1$ 个数构成全部 $\psi(a/n)+\gamma$、$1\le a\le n$ 所张空间的一组有理基。$\omega(n)$ 是不同素因子的个数。

$$
\boxed{\ \{\psi(a/n)+\gamma:a\in J_n\}
      \ \cup\ \{\log p:p\mid n,\ p\text{ 为素数},\ p<q\}\ }. \tag{H}
$$

这组数的任意非平凡有理线性组合都是**超越数**。由此得到一个容易应用的级数结论。若 $f$ 为非零有理周期序列，周期为 $n$，一个周期内的和为零，支撑包含于 $\{0\}\cup J_n$，则

$$
\sum_{m\ge1}\frac{f(m)}m
$$

收敛且是超越数。允许正负下标取完全不同的权重，也允许有零号项。即使再加上任意有理系数的上述 $\log p$，仍为超越数。这里的奇、偶两部分都可能非零。

例如模 35 取 $1,\ldots,12$ 及其相反数，并加 $\log 5$，共 25 个基元。系数若只支撑在 $0,\pm5,\pm7,\pm10$ 上，一个周期和为零且不全为零，级数一定是超越数。这些下标没有一个是单位。

下文给出纸面证明。会用到两个已有结果。其一是 [Murty 与 Pathak 所述 Okada 判据，定理 1.1 及第 5 页的维数](https://www.cmi.ac.in/~siddhi/Okada_space_RM_SP_Final.pdf#page=3)。其二是[代数数对数的 Baker 定理，见定理 2.1](https://www.cmi.ac.in/~siddhi/Vanishing_criterion_for_even_periodic_functions.pdf#page=4)。使用这些结果以后，仍需解决两个选列问题。第一是能否同时选择所有正负连续下标，第二是零号和这些下标之间仅可能的一条关系中，最大素数对应的对数是否一定出现。

## 2. 把零号问题分离出来

设 $\mathcal M$ 是由 $n$ 的素因子生成的乘法幺半群。对单位 $t\bmod n$ 定义

$$
A(a,t)=\sum_{\substack{m\in\mathcal M\\mt\equiv a\bmod n}}\frac1m ,
 \qquad
 E_p(a)=
 \begin{cases}
 v_p(a),&p^{v_p(n)}\nmid a,\\
 v_p(n)+1/(p-1),&p^{v_p(n)}\mid a.
 \end{cases}
$$

零号使用第二种情形。写 $A(a)$ 为按 $t$ 排列的行向量。Okada 判据说，对有理周期 $f$，$L(1,f)$ 存在且为零，当且仅当

$$
\sum_a f(a) A(a)=0,\qquad
 \sum_a f(a) E_p(a)=0\quad(p\mid n,\ p\text{ 为素数}). \tag{2}
$$

这些行都是有理的。$A$ 的各行元素和为常数 $1$。例如可按 $n$ 的各个素数幂分别计数，或用下述分布式和单位处唯一性。$A$ 在单位处为单位矩阵，$A(0,t)=1/\varphi(n)$。对 $p\mid n$，

$$
\sum_{j=0}^{p-1}A(a+jn/p,t)=p A(pa,t).
$$

右侧的 $m$ 全部被 $p$ 整除，约去这个因子恰得左侧。加减反射后得到两个符号的齐次分布式。

设以下两个条件成立。

1. **正负连续下标。** $A(a)$、$a\in J_n$ 是一组基。等价地，任意满足素数分布式的有理解，在 $J_n$ 为零就全零。证明等价时用[单位处唯一性](PAIR-PERIODIC.md)，先按单位取值写成 $A$ 的各列的线性组合。也可把解按反射分成加号和减号两部分，分别应用初段消元。
2. **零号约束。** 将 $A(0)=\sum_{a\in J_n} t_a A(a)$ 唯一展开。要求
   $E_q(0)\ne\sum_{a\in J_n}t_a E_q(a)$。等价地，没有齐次分布式的解能在 $\{0\}\cup J_n$ 上与 $E_q$ 一致。

于是 (2) 中若 $f$ 支撑于 $\{0\}\cup J_n$，仅向量条件和 $E_q$ 的一个条件就已迫使 $f=0$。进一步，对每个 $p\mid n$，用周期序列 $g_p(a)=1-p\mathbf1_{p\mid a}$ 表示 $L(1,g_p)=\log p$，这可由调和和式相减得到。沿 $\mathcal M$ 提取因子 $p$，可见 $\sum_a g_p(a)A(a)=0$。而

$$
\sum_a g_p(a)E_b(a)=-n\,\mathbf1_{p=b}.
$$

当 $p\ne b$，用中国剩余定理即可。当 $p=b$，$E_p$ 只在 $p$ 的倍数上非零，一个周期之和是 $n/(p-1)$，可按赋值分层相加。故增添 $p<q$ 的所有这些对数仍然独立。

每个 $\psi(a/n)+\gamma$ 等于 $-n L(1,\mathbf1_a-\mathbf1_0)$，见 [Murty 与 Pathak 式 (2)](https://www.cmi.ac.in/~siddhi/Okada_space_RM_SP_Final.pdf#page=2)。零均值空间的维数是 $n-1$，由已有 Okada 判据其核维数是 $n-\varphi(n)-\omega(n)$。这给出 (H) 的大小及张成性。最后用离散傅里叶展开，每个零均值的 $L(1,f)$ 都是代数数对数的代数线性组合。在所用对数中选一组有理基，Baker 定理保证非零组合必为超越数。这里没有用到欧拉常数本身的超越性。

## 3. 第一条件与幂次

[定理 A](PAIR-PERIODIC.md)的消元证明只使用乘子大于一、反射符号为 $\pm1$，并未要求乘子与符号之间有联系。在 $s=1$ 分别使用两个符号即可。定理 E 的证明在模二后不再需要符号。定理 F 的证明也适用于两个符号，因为在 $s=1$ 时 $\alpha=\eta r=1\bmod p$，第 4 节式 (9) 的末项用正负两种反射时分别得到 $0$ 或 $2C_l$。所以定理 H 所列的情形都满足第一条件。

对第二条件，若 $n=hR$ 且 $n,R$ 具有相同素因子，$R\ge3$，则 $\varphi(n)=h\varphi(R)$。任何齐次解限制到 $h$ 的倍数后仍满足模 $R$ 的齐次等式。而

$$
E_{q,n}(ha)=v_q(h)+E_{q,R}(a).
$$

常数函数在乘子为 $p$ 时满足全部齐次分布式。因此若模 $n$ 存在与指定取值一致的解，限制后减去常数就给出模 $R$ 的同类解。故只需排除小底层上的解。

若 $\varphi(R)/2<q$，则 $E_{q,R}$ 在 $J_R$ 全零，在零号非零，直接由第一条件排除。这已经处理了奇素数幂、$2^a$（用 $R=4$）、$2^a q^b$、$2^a3^b q$。下面分别处理余下的三种底层。

## 4. 两个奇素因子的底层

设 $n=pq$，$p<q$ 为奇素数。与其尝试延拓 $E_q$，这里直接证明支撑于 $\{0\}\cup J_n$ 的关系若通过 (2) 中向量及 $E_q$ 两项，就必为零。若存在非零关系，由第一条件可归一化为 $f(0)=-1$。它关于反射对称，因为反射后还是同一条归一化向量关系。第二个条件给出

$$
\sum_{v=1}^{p-1} f(qv)=1. \tag{3}
$$

取 $\phi=(p-1)(q-1)$，对 $u\ne0\bmod q$、$v\ne0\bmod p$ 分别定义

$$
X_u=\phi\sum_{k\ge1}p^{-k} f(p^k u),\qquad
 Y_v=1-\phi\sum_{k\ge1}q^{-k} f(q^k v).
$$

均按正负成对合并。对单位 $a$，将 $\mathcal M$ 分成 1、纯 $p$ 幂、纯 $q$ 幂和同时含两种因子的数，最后一组贡献 $-1/\phi$。于是向量条件与两个递推式给出

$$
\begin{aligned}
 \phi f(a)&=Y_{a\bmod p}-X_{a\bmod q},\\
 \phi f(pu)&=p X_u-X_{pu},\\
 \phi f(qv)&=q-1-qY_v+Y_{qv}.
 \end{aligned} \tag{4}
$$

现只读取 $w<a<pq-w$ 的零值，每对相反数只取一行。未知数与方程数都为 $(p+q-2)/2$。这组线性方程的系数矩阵可逆。事实上，对其齐次解用 (4) 定义 $f$，把第三式中 $q-1$ 改为零，并令 $f(0)=0$。后两式沿有限置换迭代便还原 $X_u$ 和 $Y_v$ 的定义，其中 $Y_v$ 的常数改为零。第一式因此给出向量关系。按第一条件，$f=0$，从而 $X=Y=0$。

在读取的各行中，第三式只出现一次，对应 $v=(p-1)/2$，因为 $w/q$ 严格介于 $(p-3)/2$ 与 $(p-1)/2$ 之间。删去这一行，余下齐次系统的核恰一维。每行都是两个坐标的正比例关系。因此若 $(X,Y)$ 在这个核内，逐坐标取绝对值后仍在核内。一维性迫使所有非零坐标同号。

由 (3) 和置换求和，有 $\sum_{v=1}^{p-1}Y_v=0$。同号性迫使全部 $Y_v=0$，代回删去的一行却得到 $q-1=0$。矛盾。这一步只要求一个对数方向的条件，因而允许将另一个方向的 $\log p$ 留在基中。

## 5. 两种三因子底层

### 含二且 $q\equiv\pm1\bmod p$

设 $n=2pq$。若存在与 $E_q$ 一致的齐次解，先取其偶部，再乘 $(q-1)/q$，得到解 $F$，在已指定的 $\{0\}\cup J_n$ 上取值正好是 $\mathbf1_{q\mid a}$。同[定理 E](PAIR-ALIGNED.md)，只保留 $q$ 非倍数，得 $X$。此处 $X$ 不可能全零，否则在 $a=0$ 处的 $q$ 方向分布式给出 $1=q$。

用有理常数 $c$ 将 $X$ 缩放为互素整数序列。对 $0\le a<l$，因为 $F(qa)=F(q(\pm a))=1$，有

$$
\sum_{j=0}^{q-1} c X(a+2pj)=c(q-1). \tag{5}
$$

左边为整数，故右侧也能模二。定理 E 中消去中段只用前窗、二和 $p$ 的等式，仍然成立。两端不含 $p$ 的倍数，所以 (5) 的零号行左侧为零模二。所有这些行的右侧相同，于是又得到定理 E 所需的两端零和。与互素性矛盾。

### 三个奇素数

设 $n=prq$，取[定理 F](PAIR-ODD.md)的记号，作同样的偶化与缩放。前文 (5) 变为 $0\le a\le H$ 及其相反数上的等式，步长为 $pr$，右侧仍恒为 $c(q-1)$。定理 F 的式 (3)、(4) 和尾项公式 (8) 不用这些行，故可以先做。取模 $p$，$X(z)$ 在模 $z^{pr}-1$ 下的零号项为 $\delta(P_{-lr}-P_{lr})$。这两个位置都在 $B$ 的支撑之外，且都不是 $p$ 的倍数，因此 (8) 的尾项也到不了它们。故零号行右侧为零。其余各行随之为零，定理 F 后续的恢复步骤给出矛盾。这证明了定理 H 的前三类。

## 6. 任意有理周期都可以精确处理

记 $D_i=\psi(i/n)+\gamma$，$1\le i\le n$，$D_0=D_n=0$，下标循环。Gauss 乘法公式给出

$$
\sum_{j=0}^{p-1}D_{a+jn/p}=pD_{pa}-p\log p,\qquad 0\le a<n/p. \tag{6}
$$

其中零号行可用 $a=n/p$ 得到。把 $D_1,\ldots,D_{n-1}$ 和各素因子对应的对数看作形式变量。令所有对数为零，解满足第 2 节的齐次分布式，不要求反射。单位处唯一性给出维数至多 $\varphi(n)$，再加 $D_0=0$ 少一维，因为允许零号变化时常数一是解。因此 (6) 的总解空间维数至多 $\varphi(n)+\omega(n)-1$。第 2 节已知实际数值所张空间恰有此维数，其对偶单射进方程解空间，所以 (6) 生成全部有理关系。

程序只在 (6) 上做有理消元。指定候选基时，若得到只涉及所选列的非零关系，`Dependent.relation` 会给出明确证据。默认按 (H) 选列。对未证明连续基的模数，始终可以改用全部单位下标及同一组对数。此时第一条件由单位矩阵给出，第二条件由单位处 $E_q=0$ 而 $E_q(0)>0$ 给出。`decide` 自动使用这个后备方案，也单独处理 $n=1,2$。这是有限判定，所用稠密有理坐标表在大周期下可能很大。

```python
from tools.digamma_basis import basis, decide

b = basis(35)
x = b.differences([(1, 5, 35), (2, 7, 10)])
assert any(x)
assert not any(decide([1, 1, -2, -1, 1, 0])[1])  # 示例见下文
```

`labels` 中正数 $i$ 对应 $D_i$，负数 $-p$ 对应 $\log p$。`differences` 中 $(w,i,j)$ 表示

$$
\sum_{m=0}^\infty w\left(\frac1{nm+i}-\frac1{nm+j}\right),\qquad 1\le i,j\le n.
$$

`series` 和 `decide` 的输入按 $0,1,\ldots,n-1$ 排列，要求一个周期和为零。例中的消失关系来自 $f(x)=u(x)-2\mathbf1_{2\mid x}u(x/2)$，其中 $u$ 以 $(-1,1,0)$ 为周期。这个操作在[正负一系数的构造](PAIR-SIGNS.md)中还能反过来使用。

## 7. 有限秩证书怎样覆盖无穷多个幂次

对 $3\le n\le5040$，在 (6) 中把 (H) 的各列删去。反射后，奇部就是一阶余切问题，偶部多保留 $\log q$ 这一列。特征 $1000003$ 下每个矩阵均满列秩，合计 5038 个模数，4981663 个主元。单模数检验只用整数。

覆盖所有幂次时，零号约束由第 3 节的限制继承。对于 $6q$ 它直接成立，因为 $q-1<q$。对于另外 83 对奇素数，$2pq$ 在上述检验区间内。还要核对第一条件中的正、负两种反射，乘数都固定为素数本身。

- [三进制归约](PAIR-TOWERS.md)的模二部分无需修改。模三部分共有 31 条轨道，27 条提前归零。剩下四条的长度 $j$ 和回到相反数标记 $\delta$ 为 $(2,1),(11,0),(10,1),(10,1)$，均满足 $j+\delta$ 为奇数。因此原来检验 $\epsilon=\pm1$ 时，闭合标量 $\epsilon^{j+\delta}$ 已遍历两个符号。这也排除了固定 $s=1$ 时额外的正反射。
- [三个方向的归约](PAIR-AXES.md)中，模二部分和短方向的空位或零乘积证据不受符号影响。28 层备用转移中，闭合时另需排除 $\lambda=(-1)^\delta B^{-j}$。只有六层的七条轨道需要实际补验，最大整模数为 $1999898$。补验全部通过。80 个整模数中未落在上述区间的 $7544,8410,8432,9610,14104$ 另做一次偶部列秩检验，也全通过。

补验程序核对原证书和复核记录的来源，处理这些额外情形。故 1227 加 83 对奇素数每一对都覆盖全部正幂次。这完成了定理 H。以上秩证书是可复算的整数线性代数结论。

独立对照从 (2) 的定义出发，对每个素数的乘法轨道分别求有限前段与几何尾。把程序的每一行换到这些向量上，核对 $D_i$ 对应 $-n(A(i)-A(0),E(i)-E(0))$，对数对应 $E$ 部分负 $n$ 倍的单个坐标。$3\le n\le120$ 的默认基和单位基共核对 14934 行。在 $3\le n\le12$ 还穷举选列和省去的素因子，核对 586 组基的 7514 行以及 416 份非平凡关系。

## 8. 研究台的一个应用

研究台官库的 [PeriodicHarmonicConstant](https://github.com/CGandGameEngineLearner/goldbach-proofs/blob/1b881c75768ac3d294ec63e5df651510c890416c/lean/Conjectures/EmberEdisonNumberTheory/LixiangDirichletLFunctions/AnalyticNumberTheory/DirichletLFunctions/PeriodicHarmonicConstant.lean) 对 $U(r)=\|\Phi(r)\|^2$ 引入

$$
c(U)=-\frac1n\sum_{r=1}^n U(r)\psi(r/n)
$$

并估计加权调和和减去主项与该常数后的误差。**反向结论**是，若 $U,V$ 为有理能量表、均值相同，且在 $\{0\}\cup J_n$ 之外相同，定理 H 保证 $c(U)=c(V)$ 已迫使两表处处相等。即使只知道常数差落在 $p<q,\ p\mid n$ 的对数的有理张成空间中，也有同一结论。证明只需用 $c(U)-c(V)=L(1,U-V)$。没有支撑限制时，仍可用 `decide` 直接比较同均值的两张表。这不能恢复 $\Phi$ 的相位。

## 9. 形式化边界

DigammaBlocks 直接复用已核对摘要的研究台 [DigammaSeries](https://github.com/CGandGameEngineLearner/goldbach-proofs/blob/1b881c75768ac3d294ec63e5df651510c890416c/lean/Conjectures/EmberEdisonNumberTheory/OaiOstmannInverseGoldbach/PrimeNumberTheoremAnd/DigammaSeries.lean)。它证明各等差数列减去共同调和项后的和，以及零均值周期按通常正整数顺序取部分和的极限，允许零号项。DigammaDistribution 先分割有限和，再用 $H_{pN}-H_N\to\log p$ 证明任意正整数乘数的分布公式。DigammaPositive 证明第 4 节使用的换行引理，允许任意非负比例关系和任意线性行，替换时只需坐标集覆盖所删行的支撑。

Okada 判据、Baker 定理及定理 H 的完整组合论证未整体形式化。[Murty 与 Pathak 定理 4.7](https://www.cmi.ac.in/~siddhi/Okada_space_RM_SP_Final.pdf#page=14)在对 $\gamma$ 的附加假设下给出未平移双伽马值的单位下标与对数基。这里处理平移后的值和零均值差，连续下标允许包含非单位，不需要该附加假设。[FLINT 的特殊函数标准形](https://flintlib.org/doc/algorithms/exact/tower-special-functions.html)也使用已知的分布关系与行化简。一般消元、特殊函数标准化和 Okada 判零本身均属已有工具。
