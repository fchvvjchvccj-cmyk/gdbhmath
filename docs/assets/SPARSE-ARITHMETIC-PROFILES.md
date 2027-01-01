# 稀疏算术读数的集中概率、碰撞与频率分布

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-s)　·　[双边大筛与稀疏算术](../contents/2027-01-01.md#area-5)

2027-01-01 · [数学资产库](../MATH-ASSETS.md) · [概率证明](SPARSE-ARITHMETIC-PROOF.md) · [真实整数和素数](SPARSE-ARITHMETIC-TRANSFER.md) · [应用与程序](SPARSE-ARITHMETIC-EXAMPLES.md)

**问题。** 同一个素数可能同时改变几个读数。把这些读数相乘、相减或联立以后，怎样求一个很小的盒子最多能装下多少概率？哪些中心能达到这个量级？

**方法。** 对每一类素数，先问再允许几次任意位置的命中，输出仍然恒定。把会让输出首次变化的最小次数列出来，就得到一个加权覆盖问题。最优覆盖的成本决定 $\log(1/\varepsilon)$ 的幂次，允许出现的命中总数决定 $\log\log(1/\varepsilon)$ 的幂次。最后保留有影响的低次项，用有限条线性不等式求常数。同一方法还给出哪些中心能达到这个量级。

输入可以是固定维数、固定次数、含消去的读数。子列缩短与覆盖判据、公共核维数上界、剪枝由 Lean 核验。概率、算术和具体应用是纸面证明，待独立复核。已有的单变量集中、矩阵判零、插值和筛法工具均有先例，文末列明新意应当核对的范围。

| 手上的问题 | 可直接使用的结论 |
|---|---|
| 已有一个多项式、若干欧拉积或交换矩阵 | 本篇 (4)–(11) 给出两层指数、常数与移动中心，见[证明](SPARSE-ARITHMETIC-PROOF.md)及[六个算例和程序](SPARSE-ARITHMETIC-EXAMPLES.md) |
| 整数、长短区间或素数上的多项式整除 | [按首次超限作算术转移](SPARSE-ARITHMETIC-TRANSFER.md)，覆盖 $L=o(\log X)$ · [哪些固定素数需要搜索](SPARSE-ARITHMETIC-FIXED.md) |
| 对每种根型分别取素因子，或由权重反推整系数多项式 | [强度、同余与平移](SPARSE-ARITHMETIC-FROBENIUS.md) · [可行模数、最低次数和共同截断](SPARSE-ARITHMETIC-ROOTS.md) |
| 素数筛选或权重随精度改变 | [没有密度时的有限乘积、换成极限常数的条件](SPARSE-ARITHMETIC-CUTOFF.md) · [余数集合的最坏误差和排序](SPARSE-ARITHMETIC-RESIDUES.md) |
| 自守首迹给出的实数权重 | [从平滑平均得到条件 (1)](SPARSE-ARITHMETIC-TRACES.md) · [用整数的数字精确实现](SPARSE-ARITHMETIC-CODING.md) |
| 固定多个平移位置的正欧拉积 | [集中极限及任意固定阶展开](SPARSE-ARITHMETIC-WINDOWS.md)，[增长窗口的上下界和算术版](SPARSE-ARITHMETIC-GROWTH.md) |
| 素因子初等对称式或对称正核 | [零点的整条对数多项式](SPARSE-ARITHMETIC-SYMMETRIC.md)及[真实整数的幂次窗口和临界分界](SPARSE-ARITHMETIC-SCALES.md) |
| 典型点、精确读数和碰撞 | [双向级数判据](SPARSE-ARITHMETIC-TYPICAL.md)、[精确截断信息量](SPARSE-ARITHMETIC-INFORMATION.md)、[阶数趋近一的碰撞矩](SPARSE-ARITHMETIC-MOMENTS.md) |
| 同一批素数的联合局部维数、精度有限时的平均信息 | [解析函数与交换矩阵的秩公式](SPARSE-ARITHMETIC-RANK.md) · [共同微扰下的精确信息维数](SPARSE-ARITHMETIC-ENTROPY.md) |

## 一　先看三个可以算到底的结果

写 $L=\log(1/\varepsilon)\to\infty$。以下先在独立素数余数模型中读，整数版本的范围见[转移定理](SPARSE-ARITHMETIC-TRANSFER.md)。中心可以随 $\varepsilon$ 改变。

| 输入 | 半径 $\varepsilon$ 的最大区间概率 | 决定答案的条件 |
|---|---|---|
| $E_r=\sum_{p_1<\cdots<p_r,\ p_i\mid n}1/(p_1\cdots p_r)$，$r\ge2$ | $\displaystyle\sim e^{-\gamma}\frac{(\log L)^{r-1}}{(r-1)!\,L}$ | 任意 $r-1$ 次命中后仍为零，再来一次就会改变 |
| $H_a=\sum_{p\mid n}p^{-a}+E_2$，整数 $a\ge2$ | $\displaystyle\sim e^{-\gamma}\frac{2+\log(a-1)}{L}$ | 第一、二次命中的对数位置同时受限，单看第一次会给错常数 |
| 相邻两个有效位置的哥德巴赫奇异级数之和，记双生素数常数为 $C_2$ | $\displaystyle\sim 8e^{-2\gamma} C_2/L^2$ | 唯一主峰中心为 $6C_2$，下端点 $4C_2$ 附近只有一半的主项 |

这里的“主峰中心”指固定中心达到最优渐近常数。第三行还迫使任何渐近最优区间的中心离 $6C_2$ 至多 $(1+o(1))\varepsilon$。这不声称每个给定宽度的最优区间唯一。

更一般地，对任意超图，在每个顶点放一个 $E_{r_i}$，每条边取顶点读数之积，最后正权求和。第一指数来自**最小权顶点覆盖**，第二指数在所有最小权覆盖上把 $\sum(r_i-1)$ 最大化。系数也可算出。允许某些 $r_i=1$ 时，零点公式仍成立，要断言最大区间也在零点还需额外检查。[应用篇](SPARSE-ARITHMETIC-EXAMPLES.md)给出条件、证明与反例边界。

## 二　可以输入哪些随机模型

设 $K\subset\mathbb R$ 是固定数域。每个位置 $n\ge2$ 独立取标记 $0,1,\ldots,m$ 之一，标记 $i>0$ 的概率为 $q_i(n)$，$0$ 表示跳过。记 $q_I=\sum_{i\in I}q_i$，$q=q_{[m]}$。假设

$$
q(n)<1,\quad q(n)\ll n^{-\sigma}\quad(\sigma>0),\qquad
 \sum_{n\le x}q_i(n)=\rho_i\log\log x+\beta_i+o(1),\quad \rho_i>0.
 \tag{1}
$$

允许某些位置从不触发。也允许同一整数上有有界个相互独立的位置，此时将位置写成 $(n,h)$，大小仍取 $n$，求和和乘积遍历位置。每个位置内只能选一个标记。总有命中的有限个位置可先按取值分支。

[首迹篇 (A1)–(A8)](SPARSE-ARITHMETIC-TRACES.md)在固定输入下核对加权素数平均如何给出 (1)，包括平滑核的质量和两个端点。[根型篇 (F1)](SPARSE-ARITHMETIC-FROBENIUS.md)则直接给出真实余数的强度，二者对实际样本的要求不同。

状态是 $K^d$ 中的列向量 $x$，首坐标为 1，首坐标泛函记为 $e$。标记 $i$ 使当前状态左乘 $M_i(1/n)$，其中

$$
B_i(t)=1_d+\sum_{r=1}^D t^r B_{ir},\qquad
 e B_i(t)=d_i(t)e,\qquad M_i(t)=B_i(t)/d_i(t).
 \tag{2}
$$

$1_d$ 为单位阵。所有 $B_{ir}$ 是两两交换的 $K$ 上矩阵。在 $q_i(n)>0$ 的位置，要求 $d_i(1/n)\ne0$ 且 $B_i(1/n)$ 可逆。只要求这些实际参数处可逆。读出

$$
Y_j=\ell_j X,\qquad
 X=\prod_{\text{命中 }(n,i)} M_i(1/n)x,\qquad 1\le j\le b
 \tag{3}
$$

的联合分布 $\mu$，其中 $\ell_j$ 为 $K$ 上的行向量。每行允许再作固定的非零实数缩放和平移，只要相应换算中心。无限乘积几乎处处收敛，因为 $\sum q(n)/n<\infty$ 且每次改变为 $O(1/n)$。

**如何建模。** 多个加性读数的有理函数增量、多个乘性读数的有理函数因子可以同时使用。要求增量在 $t=0$ 为零，因子在那里为一，且实际因子非零。把常数与所需总次数以内的单项式一起放进状态，代入增量及因子，清分母即得 (2)。加法和乘法可放在不同坐标上，同一个标记可以改动多个坐标。同坐标的更新需检查交换性。再如 $\prod(1+t z)$ 的前 $r+1$ 个系数直接给出 $E_0,\ldots,E_r$，只需一个幂零矩阵。未要求不同位置给出的有理数互相乘法独立。

## 三　两层优化

固定正数 $b_j$，所求盒子记为

$$
\mathcal B_L(z)=\{y: |y_j-z_j|\le e^{-b_j L}\ \text{对所有 }j\}.
$$

每边的半宽可另乘任意固定正常数，以下主项不变。下列三个选择给一份恒等式的候选数据。

1. 选需限制的标记集 $I$，其余 $J=[m]\setminus I$ 不限次数。
2. 在 $I$ 中指定有限个实际命中 $A$。同一位置不得重复使用，每次要求 $q_i(n)>0$。记 $x_A=\prod_A M_i(1/n)x$。
3. 每个 $i\in I$ 另准许 $k_i\ge0$ 次**参数任意**的命中。各次用不同的形式变量。设 $W$ 由从 $x_A$ 出发、每类 $i\in I$ 至多使用 $k_i$ 个 $B_{ir}$、每类 $j\in J$ 任意多个 $B_{jr}$ 所得向量张成，包括空乘积。

给定 $v$，检验

$$
(\ell_j-v_j e) W=0\quad(1\le j\le b).                 \tag{4}
$$

有解时必为 $v_j=\ell_j x_A$。将形式变量逐个展开可知，(4) 正好表示在全部准许变化下输出恒为 $v$。下文称通过者为证书。每类最多检查 $d-1$ 次即可检验不限次，整个字长也可同时限到 $d-1$，见[证明第 1 节](SPARSE-ARITHMETIC-PROOF.md)。**这没有把固定位置 $A$ 的搜索截成有限范围。** [固定位置篇](SPARSE-ARITHMETIC-FIXED.md)给出可计算支持上不存在统一停机算法的证明，也给出素数倒数和在最高次系数满足条件时的有限判据。

每张证书记两个数

$$
s_I=\sum_{i\in I}\rho_i,\qquad k=\sum_{i\in I} k_i .
$$

- 求最大盒子时，在全部证书中先使 $s_I$ 最小，记为 $s$，再使 $k$ 最大，记为 $\kappa$。总有全限制且 $A=\varnothing,k=0$ 的证书。
- 求指定代数中心 $v$ 时，只比较中心为 $v$ 的证书，得到 $s_v,\kappa_v$。若此中心没有证书，则该点概率为 $O_{v,N}(L^{-N})$，对每个固定 $N$ 都成立。
- 最优证书的每个 $k_i<d-1$。若 $k_i\ge d-1$，缩短引理允许将该类放开。此时 $W$ 在该类实际更新和逆更新下都不变，故可删去该类固定位置而不改变中心，得到费用更低的证书。$I=\varnothing$ 时 $k=0$，结论包含确定性分布。

两种比较各自取最优证书，以下公式相同。允许有限个模型以固定正概率混合。先跨分支比较两数，再把并列分支的贡献乘分支概率后相加。固定中心结论需每一分支换算后的目标都是代数数。

### 固定表给定后，带消去的模型也能用覆盖算法

给定一张允许的固定表 $A$，先把各类固定位置全部代入。记 $\mathcal K=\bigcap_j\ker(\ell_j-v_j e)$。取正次系数矩阵组成的字，若其作用于 $x_A$ 后不在 $\mathcal K$，但删去任意非空一批字母后都在 $\mathcal K$，就记录这个字各类的次数 $\nu_i$。只需检查**长度至多 $\dim\mathcal K$** 的字。事实上，任一这样长为 $l>0$ 的极小字，去掉最左字母后，所余 $l-1$ 个字母的所有子列作用都落入 $\mathcal K$，且至少张成 $l$ 维，见形式证明。再去掉被其他记录逐分量支配的次数表。

限额通过 (4) 当且仅当对每条记录都能找到 $k_i<\nu_i$，不限次的类取 $k_i=\infty$。违反恒等式的字总能通过删除缩成一条记录，反向直接代入。若某类最终不限次，将其全部固定位置从 $A$ 移除。因为系数交换，自由生成空间在该类实际矩阵下不变，其逆也保持该空间，故移除前后的检验、中心完全相同。每个最优的有限限额一定取某条正次数减一。于是与[算例 1](SPARSE-ARITHMETIC-EXAMPLES.md)使用同一个覆盖算法。

有两个直接的加速办法。由于交换性，同一组次数只需一种字母次序。同一类别的不同次幂给出的全部列可同时取张成。若某组的所有列已落入真子字给出的张成，此后给它们再作用任意相同的矩阵，仍在相应短字的张成里，故不可能再产生极小记录。此处只用线性性，允许相反符号。`Model.obstructions` 返回次数表，`Model.optimize` 只求最优数对、限额数及一例，`Model.best` 才展开所有并列最优证书。详见有理数程序。

## 四　不等式与常数

对一张最优证书，令

$$
K_I=\lim_{x\to\infty}(\log x)^{s_I}\prod_{n\le x}(1-q_I(n)),\qquad
 w_I(A)=\prod_{(n,i)\in A}\frac{q_i(n)}{1-q_I(n)} .
 \tag{5}
$$

按 $n$ 的二进区间求和，(1) 给出 $\sum q(n)^2<\infty$。再对乘积取对数，极限存在且严格为正。分母只排除 $I$ 里的标记，因为其他标记尚未指定。

对各 $i\in I$ 取独立的泊松点过程，区间 $(c,\infty)$ 上的强度为 $\rho_i\,du/u$。$c>0$ 取充分小。按从小到大记各类的点为 $U_{i,1},U_{i,2},\ldots$。逐行作以下检验。

* 取长度 $1$ 至 $d-1$ 的字，字母是 $(i,r)$，其中 $i\in I,\ 1\le r\le D$。若

$$
(\ell_j-v_j e)\Big(\prod B_{ir}\Big)W\ne0,           \tag{6}
$$

则按类别把该字中的次数从大到小排成 $r_{i,1}\ge r_{i,2}\ge\cdots$，写下

$$
\sum_{i,h}r_{i,h} U_{i,h}\ \ge\ b_j .              \tag{7}
$$

* 记 $V=c^{-s_I}\Pr(\text{全部 (7) 成立})$。若 $I$ 为空则 $V=1$。只需每类最前 $d-1$ 个点。它们的联合密度在 $c<u_1<\cdots<u_{d-1}$ 上为

$$
(c/u_{d-1})^{\rho_i}\prod_{h=1}^{d-1}\rho_i/u_h .
$$

每个 $i$ 都有某一行的单字母约束，否则能把 $k_i$ 再加一。因此 $0<c<\min_j b_j/D$ 时 $V$ 恒定且介于零与无穷之间。把 $c$ 降低，只是要求所有类别在新加的区间无点，正好抵消归一化。所有矩阵恒定的情形可取 $D=1$ 并补零。

最后在相同中心相加

$$
C(v)=\sum_{(I,k_i,A)\ {\rm 最优},\ {\rm 中心为}\ v}
       K_I\,w_I(A)\,V\,\prod_{i\in I}\frac{\rho_i^{k_i}}{k_i!}.
 \tag{8}
$$

未出现的中心赋零。不同有限命中可能给出同一有理值，必须合并。固定中心优化时把相应常数记为 $C_v^{\rm loc}$，与全局比较所得 $C(v)$ 分开。

## 五　定理与使用边界

设 $g(L)=L^{-s}(\log L)^\kappa$。则

$$
\boxed{\displaystyle
   \sup_z\mu(\mathcal B_L(z))\sim g(L)\max_v C(v).}                    \tag{9}
$$

最大值存在、严格为正，超过任何固定正门槛的中心仅有有限个。对每个固定实中心 $v$，$\mu(\mathcal B_L(v))/g(L)\to C(v)$。若 $v$ 是有证书的代数中心，则还有精确的局部公式

$$
\mu(\mathcal B_L(v))\sim C_v^{\rm loc} L^{-s_v}(\log L)^{\kappa_v}.
 \tag{10}
$$

全局尺度下，任给 $\eta>0$，把半宽都乘 $1-\eta$ 或 $1+\eta$ 得到 $\mathcal B_L^-,\mathcal B_L^+$，其中 $0<\eta<1$。一致于所有移动中心 $z$，

$$
\sup_{v\in\mathcal B_L^-(z)} C(v)-o(1)
 \le \mu(\mathcal B_L(z))/g(L)
 \le \sup_{v\in\mathcal B_L^+(z)} C(v)+o(1).
 \tag{11}
$$

保留伸缩是为了处理盒子边缘恰好切过主峰的情况。

**碰撞与傅里叶变换。** 对每个实数 $q>1$，

$$
\int\mu(\mathcal B_L(y))^{q-1}\,d\mu(y)
       \sim g(L)^q\sum_v C(v)^q .                                    \tag{12}
$$

独立从 $[-1,1]^b$ 均匀抽取 $U$，取 $\widehat\mu(t)=\int e^{it\cdot y}d\mu(y)$。令 $\chi$ 为中心生成的离散加法群的对偶群上的 Haar 随机元。则

$$
g(L)^{-1}\widehat\mu\big((e^{b_jL}U_j)_j\big)
            \ \Longrightarrow\ \sum_v C(v)\chi(v).                   \tag{13}
$$

右边按有限集逼近在每个有限 $L^p$，$p\ge1$，收敛。左边的全部正实阶绝对矩也收敛。中心有加法关系时相位并不独立。这是频率平均结论，不推出逐频率衰减。详见[概率证明第 6 节](SPARSE-ARITHMETIC-PROOF.md)。

**对既有结果的定位。** 本地的[零维联合分布](INCREMENT-DIMENSION.md)、[窗口下端点](TRIANGLE-LOWER-EDGE.md)、[命中表](PRIME-HIT-COUPLING.md)、固定部分坐标的反集中（本地文件 `PARTITION-CUT-PRODUCT-ORDER.md`）与[同时专化](PAIR-SPECIALIZE.md)提供了问题和可迁移的步骤。Toulmonde 已给出欧拉函数的峰值定位，[Sehrawat 第 7、12 章](https://arxiv.org/pdf/2603.11196#page=185)有稀疏素数计数、算术中心、碰撞及频率平均的相关定理。本文值得进一步查重的是 **(4) 中的任意参数个数、(7) 中的多次命中及其共同给出的 (8)–(13)**，以及[按首次超限转移](SPARSE-ARITHMETIC-TRANSFER.md)。这份对照没有确立优先权。
