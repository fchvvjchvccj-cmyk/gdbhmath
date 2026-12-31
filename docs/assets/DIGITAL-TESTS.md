# 在原始数位上直接检验多项式阈值

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-d)　·　[E07　数位筛与平方比较](../five-research/E.md#e07)

[数位筛](DIGITAL-SIEVE.md) · [随机翻转版本](OPENAI-FOUR-LINES.md) · [任意事件的邻域界](OPENAI-VARIATION.md) · 有限代数步骤的 Lean 核验

**用法。** 先任取满足[数位筛式 (1)](DIGITAL-SIEVE.md)的一组一次式及参数。再取任意实系数的二次多项式 $p$，在合格点上直接统计 $p(x)\ge0$。若全立方体上有至少 $10\%$ 的点通过，则合格点中也有固定的正比例通过。多项式可以随位数变化，有多少个点恰好为零都不用预先检查。还可把多次这样的比较按任意逻辑组合。

这里给出两条证明。第一条只用平方平均比较和密度上界，可让次数随 $n$ 增长。第二条利用非负多项式的完整比较，在已有独立性结果的类别上给出更小的误差。结论都是**两侧常数倍加上可控误差**，没有把两个分布当作相等。

## 1　从平方比较到未经翻转的判断

在 $n$ 维符号立方体上用均匀平均 $\mathbb E$。二进制数位可经仿射变换写成符号，实多线性次数不变。假设 $0\le g\le C_0 n^\kappa$，且对所有次数不超过 $\gamma n$ 的实多项式 $P$ 有

$$
c\,\mathbb E P^2\le\mathbb E gP^2\le C\,\mathbb E P^2 . \tag{1}
$$

其中 $0\le c\le C$，$0<\gamma\le1$，$\kappa\ge0$ 都固定。可取 $g=1_{\mathcal G_R(z)}/V(z)$ 或 $1_{\mathcal S(z)}/V(z)$，$\gamma=\delta/2,\ \kappa=k$。这也允许只掌握上界时取 $c=0$。

令 $f$ 是 $m\ge1$ 个判断 $1_{\{p_j\ge0\}}$ 的任意布尔组合，每个实多项式的次数均不超过 $d$，常值判断可以直接代入。写 $\alpha=\mathbb E f$。若

$$
1\le d\le\frac{\log n}{4\log\log n},\qquad
b_d(n)=d\left(\frac{\log n}{n}\right)^{1/(4d+2)},
$$

则对所有这些检验**同时**有

$$
c\alpha-O(mb_d(n))\le\mathbb E gf\le C\alpha+O(mb_d(n)). \tag{2}
$$

常数只依赖 (1) 及密度上界中的固定参数。$b_d(n)$ 在给定次数内一致趋零，在最大次数处为 $O(1/\log\log n)$。例如固定三次判断，可任意组合 $o((n/\log n)^{1/14})$ 个，仍有加性 $o(1)$。若需正比例下界，须有 $c>0$ 且误差相对 $\alpha$ 足够小。

[本地关于两个翻转终点的笔记第 2 节](OPENAI-FOUR-LINES.md)借助 [OpenAI 第 127 组的噪声估计](https://github.com/openai/math/blob/0364b3e06d1c3b91010358658966a9ae79491f15/preprints/Average-Sensitivity-of-Polynomial-Threshold-Functions-September-25-2026/build/sections/06-consequences.tex#L16-L67)，对更大次数 $d=o(\sqrt{n/\log n})$ 的单个阈值给出随机掩码结论。下面返回原始输入，采用两个独立终点同时落入小区间的论证。证明 (2) 不需要该噪声估计。

### 1.1　平滑后的平方可以直接使用

取 $\eta=B\log n/n$，$B>(\kappa+10)/\gamma$ 固定。$Y$ 由 $X$ 以概率 $\eta$ 独立翻转各位得到，$Z$ 是从同一 $X$ 出发的条件独立副本。写 $Th(X)=\mathbb E[h(Y)\mid X]$。以下论证也适用于固定至多 $\lfloor\gamma n/2\rfloor$ 位的任一子立方体，翻转只在自由位进行。因为叶子指示 $J$ 的次数至多是固定位数，给 $JP$ 用 (1) 再除以 $\mathbb E J$，子立方体仍有相同的 $c,C$，可用次数至少为 $D=\lfloor\gamma n/2\rfloor$。

对 $0\le h\le1$，令 $P$ 为 $Th$ 截至 $D$ 次的 Walsh 展开。第 $j$ 层的乘子为 $(1-2\eta)^j$，故

$$
\|Th-P\|_2\le (1-2\eta)^{D+1},\qquad
\|Th-P\|_{L^2(g)}\le \sqrt{C_0 n^\kappa}\,(1-2\eta)^{D+1}.
$$

两个量都为 $O(n^{-5})$。由 Cauchy 不等式及 (1) 作用于常数 1，平方平均的替换误差同阶。于是

$$
c\mathbb E (Th)^2-O(n^{-5})
\le \mathbb E g(Th)^2\le C\mathbb E(Th)^2+O(n^{-5}).
\tag{3}
$$

特别地，从 $X$ 出发的两个终点同时属于小集 $A$ 的加权概率至多为 $C\Pr(A)+O(n^{-5})$，因为 $\Pr(Y,Z\in A\mid X)=(T1_A)^2\le T1_A$。若只用一次翻转后密度的二范数，这一步会损失一个平方根。

### 1.2　先找出影响量过大的坐标

对一个实多项式 $q=\sum a_S\chi_S$ 记
$M=\mathbb E q^2,\ I_i=\sum_{S\ni i}a_S^2,\ I=\sum I_i\le dM$。
若 $M=0$ 或所有 $I_i\le\tau M$ 就停止，否则询问一个 $I_i>\tau M$ 的坐标并对两个子树重复。这里 $\tau$ 是本证明的参数。

在每次分支后，两个等概率子树的 $M$ 平均等于原 $M$，$I$ 的平均恰好减少 $I_i$。这是将同一对系数 $a_S,a_{S\cup\{i\}}$ 换成其和或差得到的。已停止的节点保持不动。未停止叶子所带的二阶矩总量随层数非增，各层这个总量之和至多 $dM/\tau$。故经过 $L=\lceil2d/\tau\rceil$ 层，至少一半的初始二阶矩已落在停止叶子上。

由 $\mathbb E q^4\le9^d M^2$ 及 Cauchy 不等式，这些叶子在均匀分布下的总概率至少为 $1/(4\cdot9^d)$。在每个未停止的叶子重新应用同一论证，按每 $L$ 层一组取几何尾和，得到均匀输入下的平均询问数

$$
\mathbb E H\le 4\cdot 9^d L\ll d9^d/\tau . \tag{4}
$$

实际在深度 $\lfloor\gamma n/2\rfloor$ 强制截断，尚未停止的叶子算坏叶。由 (4) 它们的均匀总质量为 $O_\gamma(d9^d/(n\tau))$。每个叶子上 $\mathbb E[g\mid J=1]\le C$，故在权 $g$ 下，坏叶总质量和平均询问数也分别至多为相应上界的 $C$ 倍。这里对所有叶子的求和按各自概率加权，没有乘上叶子数。

### 1.3　停止叶上的小区间估计

忽略常值判断。在停止叶上将 $q$ 除以 $\sqrt M$ 后，$\mathbb E q^2=1,\ \max I_i\le\tau$。对 $0<t<1/4$ 有

$$
\Pr(|q|\le2t)\ll d\,t^{1/d}+d\,9^d\tau/t^4 . \tag{5}
$$

证明时取一个光滑函数，在 $[-2t,2t]$ 上等于 1，在 $[-4t,4t]$ 之外为零，值介于 0 和 1 之间，四阶导数 $O(t^{-4})$。逐个将符号变量换成独立标准高斯。写 $q=A_i+x_i B_i$，关于 $x_i B_i$ 展开到三阶，因前 3 个矩相同，期望差至多 $O(t^{-4}\mathbb E B_i^4)$。中间混合分布下仍有 $\mathbb E B_i^2=I_i$。

对符号或高斯变量都可展开四次幂，由 $\mathbb E x_i^4\le3$ 和 Cauchy 得
$\|A+x_i B\|_4^2\le\|A\|_4^2+3\|B\|_4^2$，其中 $A,B$ 与 $x_i$ 独立。归纳得 $\mathbb E B_i^4\le9^{d-1}I_i^2$，同样给出前节的四阶矩界。累加使用 $\sum I_i^2\le d\tau$。全高斯端仍有二范数 1，调用 [Carbery–Wright 小区间估计，见 Kane 的引理 2](https://cseweb.ucsd.edu/~dakane/DiffuseDecomposition.pdf#page=6) 得第一项。多项式在立方体上要先作多线性化，再做上述替换。

### 1.4　怎样控制未翻转的端点

在上述停止叶的自由位上，令 $f_q=1_{\{q\ge0\}}$。若 $f_q(X)\ne f_q(Y)$，则下列三件事至少发生一件。

- $|q(X)-q(Y)|\ge t$。
- $|q(Y)-q(Z)|\ge t$。
- $|q(Y)|,|q(Z)|\le 2t$。

确实，若第一件不发生，则 $|q(Y)|\le t$，再排除第二件即可。这一步包含 $q(X)=0$。对固定的两个翻转掩码，前两项的差仍是次数至多 $d$ 的多项式。先用 (1) 上界再平均掩码，按 Walsh 层展开，在均匀分布下有

$$
\mathbb E(q(X)-q(Y))^2\le4d\eta,\qquad
\mathbb E(q(Y)-q(Z))^2\le8d\eta .
$$

因为第 $j$ 层的乘子依次为 $(1-2\eta)^j,(1-2\eta)^{2j}$。第三件事直接用 (3)、(5)。由此得到叶子内的加权变化概率上界

$$
O\left(d\eta/t^2+d\,t^{1/d}+d\,9^d\tau/t^4+n^{-5}\right). \tag{6}
$$

回到整棵树，把原来要翻转的坐标中，沿 $X$ 的路径询问过的坐标全部锁住。这个新终点正是 (6) 的叶内翻转。它与原始翻转的终点不同的条件概率至多是 $\eta H(X)$，由 (4) 加权后只需多付 $O(d9^d\eta/\tau)$。这个量也吸收了坏叶。每个阈值都可分别这样估计，最后得到的是对同一种**不锁位**翻转的界，故多个阈值的树无需相互兼容。

取

$$
\theta=(9^{2d}\eta)^{1/(4d+2)},\quad t=\theta^d,\quad
\tau=9^{-d}\theta^{4d+1}.
$$

在所给次数范围内 $\theta\to0$ 一致成立，且 $\theta\ll(\log n/n)^{1/(4d+2)}$。此时 $t^{1/d}=9^d\tau/t^4=9^d\eta/\tau=\theta$，且 $\eta/t^2\le\theta$。综合各叶子，对每个阈值有
$\mathbb E g(X)|f_q(X)-f_q(Y)|\ll b_d(n)$。同一证明对 $g=1$ 成立。

若布尔组合改变，至少一个输入改变。故对 $f$ 的界乘以 $m$ 即可。利用 $|f-(Tf)^2|\le2|f-Tf|$，在 $g$ 和均匀分布下均可将接受率换为平滑后的平方平均，误差 $O(m b_d(n))$。最后用 (3) 得 (2)。整个结论已对翻转取完期望，只有原始 $f(X)$ 留在 (2) 中。

## 2　有现成独立性定理时可直接借用

若还知道对所有次数不超过 $r$、在立方体上非负的实多项式 $P$ 都有
$c\mathbb E P\le\mathbb E gP\le C\mathbb E P$，
则以下步骤可直接调用。主文可取 $r=\lfloor\delta n\rfloor$。

假设任意 $r$ 重独立的均匀符号分布对一个布尔函数 $f$ 的接受率都在 $\alpha\pm\varepsilon$ 内。最大化这种分布下的接受率，是有限线性规划，变量为每个点的非负概率，约束为常数矩等于 1、次数 $1,\ldots,r$ 的 Walsh 矩全部为零。对偶恰是最小化次数至多 $r$、逐点满足 $P_+\ge f$ 的多项式的均值。原问题可行且有界，故强对偶给出 $\mathbb E P_+\le\alpha+\varepsilon$。对 $-f$ 同理得到 $P_-\le f$ 且 $\mathbb E P_-\ge\alpha-\varepsilon$。

$P_-$ 可能为负。分别使用 $P_+$ 和 $P_+-P_-$ 这两个非负检验，即得

$$
c\alpha-2C\varepsilon\le\mathbb E gf\le C(\alpha+\varepsilon). \tag{7}
$$

代入下列结果，隐常数可依赖 $\delta$ 和电路的固定深度及规模次数。

| 检验 | 可用的 $\varepsilon$ | 依据 |
| --- | --- | --- |
| 任意仿射半空间 | $O(\log n/\sqrt n)$ | [Diakonikolas 等，定理 1.2](https://arxiv.org/pdf/0902.3757#page=2) |
| 任意实二次阈值 | $O(n^{-1/10})$ | [Diakonikolas、Kane 与 Nelson，定理 I.1](https://cseweb.ucsd.edu/~dakane/deg2ptf.pdf#page=1)，所需独立度为 $\widetilde O(\varepsilon^{-9})$ |
| 固定深度、多项式规模的无界扇入与、或、非电路 | $\exp(-n^{a})$，某个固定 $a>0$ | [Braverman，主定理及推论 2](https://www.cs.toronto.edu/~mbraverm/FoolAC0v7.pdf#page=1)，令其参数 $s=n^b$，取 $b$ 足够小再取 $0<a<b$ |

表中线性、二次估计用于单个判断。若对组合没有相应的独立性定理，可以回到 (2)。将数位筛与 (7) 接起来时，从未要求筛出的点本身构成 $r$ 重独立分布。
