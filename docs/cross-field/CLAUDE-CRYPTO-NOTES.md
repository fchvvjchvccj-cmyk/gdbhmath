# Claude 的 222 份研究笔记能给二元哥德巴赫带来什么

整理　**Le Cao**　·　[首页](../../README.md) · [总索引](../README.md) · [跨学科方法](../contents/cross-field.md)

2026-12-24 · [跨学科调研](../RESEARCH-CROSS-FIELD.md) · [猜想索引](../conjectures/README.md) · 有限核验程序

**读第 213 和 201 篇就能抓住主要用途。** 第 213 篇的加法基定理可用于 [C0006 的候选表](../research-integrality/C0006-D11.md)。把分块信息压成三张全局余类表，再把人数对 9 取余，至少有 $2^{289}$ 种不同的分块记录与真表给出相同读数。第 201 篇给出检验统计约束是否足够的思路，适合对照 [C0007 的零配对替代表](../research-quantum/C0007-R22-REVIEW.md)。本次没有找到能直接保证每个充分大偶数有素数分拆的估计。

## 1　怎样筛选

查阅 [Anthropic 仓库说明](https://github.com/anthropics/crypto-notes)、[编号目录](https://github.com/anthropics/crypto-notes/tree/a9d52cd52f439085d5bcb306a8c318cd258878e9/notes)和[第 17 篇的分类索引](https://github.com/anthropics/crypto-notes/blob/main/notes/000017-index-of-encryption-and-complexity-notes/INDEX.md)。按快照 原版本 核对目录，000000 是说明，000001–000222 共 222 个编号，包括索引。官方将材料定位为研究草稿。

对 222 份 README 做题名和关键词初筛，关注 Goldbach、Möbius、Mangoldt、Vinogradov、筛法、素数对、加法组合与 Gowers 范数等。对下列候选核对结论对象和量词，重点读了第 213 篇第 4、5 节以及第 201、210、211、213 篇的 Lean 命题。本次没有逐页审完所有附件，也未在本地编译外部 Lean 工程。下文把引文、项目已有结果和本次推导分开。

## 2　第 213 篇能检验哪类同余信息

[第 213 篇的定义](https://github.com/anthropics/crypto-notes/blob/main/notes/000213-additive-basis-conjecture-proof/lean/AdditiveBases/Definitions.lean#L12-L21)允许从带重复的向量池任选子集。[定理 1.1](https://github.com/anthropics/crypto-notes/blob/main/notes/000213-additive-basis-conjecture-proof/lean/AdditiveBases/Statements.lean#L16-L18)说，若 $q$ 是素数幂，取 $(\mathbb Z/q\mathbb Z)^d$ 的任意 $2(q-1)$ 组基并在一起，每个向量都能写成其中一个子集的和。$q=9$ 时用的是模 9 的环。子集大小没有固定为二，向量也不要求取自素数。这正好适合独立决定哪些块发生变化。

### 2.1　从已存数据得到 473 个选择

固定 $M=262144$。取[第十一轮 D 组第 2 节](../research-integrality/C0006-D11.md)的真素数表和整数表 L 的位置变更，只沿用位置资格与逐块人数。左半边按 $\lfloor y/512\rfloor$ 分块，右半边按 $256+\lfloor(M-y)/512\rfloor$ 分块。每块独立决定保留真表，或执行 L 在这一块的全部增删。

程序逐项核实，删去的 7,531 个位置为可变素数，新增的 7,531 个位置为符合门槛且非素数幂的合数。每个位置只在一块中出现。每块总人数以及模 $3,5,7,11$ 各余类的**整数人数**在两种选择下都相同。全表有 475 块发生改动。

接着看模 $15,21,35$ 的人数。以模 35 为例，写成按模 5 和模 7 分类的联合表。所有增删位置都避开这两个素数的倍数，所以只用 $4\times6$ 个单位类。变化量的行和与列和都为零，左上角 $3\times5$ 项决定最后一行和一列。另外两张表同理。

| 位置按什么分类 | 单位类表 | 独立记录的格数 |
| --- | --- | --- |
| 模 15 | $2\times4$ | 3 |
| 模 21 | $2\times6$ | 5 |
| 模 35 | $4\times6$ | 15 |

每块得到一个整数变化向量 $v_b\in\mathbb Z^{23}$。块 28、36 的向量为零，固定不动。其余 473 块各至少改变一项联合人数。因而不同的选择必有不同的逐块联合人数。把这些人数按全表求和，再把**人数**对 $q$ 取余，所见的变化只有

$$
F_q(x)=\sum_{b=1}^{473}x_b v_b \pmod q,\qquad x_b\in\{0,1\}.
$$

这里将 473 个可变块重新编号。举例说，先统计全表有多少个入选位置满足 $y\equiv 1\pmod{35}$，再对这个人数取模 9，人数差 9 就看不出来了。只对变化量使用单位类坐标，固定的小素数仍计入原始人数。

### 2.2　每种读数都能实现，每种又有多少张表

**应用外部定理。** 按块号逐次选出互不重叠的基。模 3 满秩的方阵行列式与 9 互素，故也是模 9 的基。下表两次各自取基，各自应用第 213 篇定理 1.1，没有要求同一选择同时给出两套余数。

| 人数模数 $q$ | 核验到的互不重叠的基 | 用掉的块 | 可实现的全局变化向量 | 每个向量对应的表数下界 |
| --- | --- | --- | --- | --- |
| 9 | 16 组，模 3 满秩 | 368 | $9^{23}$ | $2^{289}$ |
| 11 | 20 组，模 11 满秩 | 460 | $11^{23}$ | $2^{243}$ |

每组有 23 个向量，组数达到 $2(q-1)$，子集和已经覆盖全空间。前述行列关系唯一补全每张联合表的其余变化。这里的覆盖结论用到了外部定理。证明见[分层引理](https://github.com/anthropics/crypto-notes/blob/main/notes/000213-additive-basis-conjecture-proof/tex/levels.tex)及[群代数论证](https://github.com/anthropics/crypto-notes/blob/main/notes/000213-additive-basis-conjecture-proof/tex/groups.tex)。

**本次推导的计数下界。** 这一段只要目标有一个解就成立。特别地，真表对应 $x=0$，对它的下界可独立于第 213 篇的覆盖定理核对。设 $q=p^a$，$G=(\mathbb Z/q\mathbb Z)^{23}$。在群代数 $\mathbb F_p[G]$ 中用 $X^g$ 表示基元，考虑

$$
P(x)=\prod_b\left(1+x_b(X^{v_b}-1)\right).
$$

在布尔输入上它等于 $X^{F_q(x)}$，所以 $X^t$ 的系数就是读数为 $t$ 的指示函数。令 $z_i=X^{e_i}-1$。特征为 $p$ 给出 $z_i^q=0$。每个 $X^{v_b}-1$ 都能写成 $z_i$ 的无常数项多项式，故取超过 $23(q-1)$ 个这类因子的乘积必为零。于是每个系数都是次数至多 $D=23(q-1)$ 的多线性多项式。

一个在 $m$ 维布尔立方体上非零、次数至多 $D$ 的多线性多项式至少在 $2^{m-D}$ 个点非零。取一个最高次非零单项式，记次数为 $r$。任意固定其余 $m-r$ 个变量都不会改变该项系数。每次固定后至少有一个非零值，否则按布尔立方体上的逐次差分，该项系数也会为零。代入 $m=473$ 就得表中两项下界。

**适用范围。** 这说明合并块后取余会丢失大量位置信息。原报告中有用的约束是逐块精确模 35 人数。这里没有保留它，也没要求混合表与真表有相同的 $Y_{16}$、相位或分拆数。表的数量本身不能推出有一张表双首频越界，更不能推出任何真素数反例。

## 3　第 201 篇最值得借鉴的步骤

[第 201 篇](https://github.com/anthropics/crypto-notes/tree/main/notes/000201-delsarte-lp-limit)在二元码中先分析满足 Delsarte 线性规划的距离分布，再利用真实码字之间的关系排除一批分布。最有用的是[两个分开的命题](https://github.com/anthropics/crypto-notes/blob/main/notes/000201-delsarte-lp-limit/lean/DelsarteLimit/Statements.lean#L76-L94)。靠近最优值的分布在某区间必有余类偏差，而满足相应大小和分布条件的真实码不能有这种偏差。

对应 [C0007 第二十二轮复核 第 1、2 节](../research-quantum/C0007-R22-REVIEW.md)，先看假设配对为零时，所有满足指定约束的替代表在哪个统计量上都被迫偏离。再用独立的算术估计限制真表的同一个统计量。项目已有实例是给补数标记指数在 $(0.15,0.425]$ 的不同素因子，取完整加权合计。现有排除只覆盖密度一目标上的一类有指定锁位的表。

**判断下一项统计量是否有用的标准**是能否对同一个预先指定的偶数，保留两项半素数偏差与低段偏差之间的符号关系。按项目原记号，一条尚缺的充分条件为

$$
\limsup_{\substack{M\to\infty\\2\mid M}}
 (e_{.15}^{\#}+e_{.425}^{\#}-\Delta_1)<1.21838.
$$

因此优先检查对同一个 $M$，两项半素数偏差同时偏大时，低段偏差能否同时偏小。只要估计容许孤立例外，或只排除一类给定的假表，就没有达到这个标准。编码论文使用的汉明距离与内积关系在这里没有现成对应。本节未取得新的逐偶数界。

### 第 210 篇与固定目标的反射

[第 210 篇定理 1.1(a)](https://github.com/anthropics/crypto-notes/blob/main/notes/000210-gowers-u4-polynomial-inverse/lean/GowersFour/Statements.lean#L12-L23)从奇素数域向量空间上有界函数的 $U^4$ 范数偏大推出三次相位相关。对固定 $M$，$n$ 和 $M-n$ 只有一个自由变量。

[项目已有的反号构造](../research-diffraction/ARITHMETIC-BISPECTRUM.md)可直接放到固定奇素数 $p$ 的空间 $G=\mathbb F_p^n$。对每对 $x,M-x$ 独立抛一次硬币，随机指定哪一个取 $+1$、哪一个取 $-1$，中点置零，得到 $v$。恒有

$$
\mathbb E_x v(x)v(M-x)=-1+|G|^{-1},
 \qquad \mathbb E_{\rm 随机}\|v\|_{U^4}^{16}\le 240/|G|.
$$

第二式是因为 16 个顶点中，若没有两点相等或互为反射，符号乘积的期望为零。每一对的两种碰撞各占 $1/|G|$，共有 $2\binom{16}{2}$ 种。故可让 $U^4$ 趋零，同时正号集完全没有和为 $M$ 的两点。这限制的是一般均匀性估计的推论，例子没有模拟素数的全部算术条件。

### 第 211 篇与补数矩阵

[第 211 篇](https://github.com/anthropics/crypto-notes/blob/main/notes/000211-partition-rank-vs-analytic-rank/lean/PartitionRank/Statements.lean#L60-L73)的双线性情形中，分划秩与解析秩都等于矩阵秩。[项目的补数矩阵](../research-quantum/C0007-ATG.md)是对角阵 $\operatorname{diag}(M-p)$，模大素数 $\ell$ 降秩已经等价于相应配对的出现。

对同一指标复制成的 $k$ 线性形式也可直接算。记模 $\ell$ 后有 $r$ 个非零对角系数。固定前 $k-1$ 个自变量后，最后一个变量的线性形式恒为零，恰需每个有效坐标在前 $k-1$ 个输入中至少有一个零。各坐标独立，故偏差为 $[1-(1-1/\ell)^{k-1}]^r$。取以 $\ell$ 为底的负对数就得到解析秩。它仍由 $r$ 完全决定，单独换秩没有给出哪一个大素数会使矩阵降秩。

### 其他易混淆的结果

| 手稿 | 和本项目核对后的结论 |
| --- | --- |
| [016　特征和部分](https://github.com/anthropics/crypto-notes/tree/main/notes/000016-fast-hash-to-group-p384-p521) | 有限域曲线与多项式的特征和可作形式化参考。[C0006 中的逆元和](../research-quantum/C0006-A10.md)还涉及可为合数的模数和区间截断。文中的 Möbius 映射与算术函数 $\mu$ 不同。 |
| [182　GRH 与有限域多项式](https://github.com/anthropics/crypto-notes/tree/main/notes/000182-polynomial-factoring-under-grh) | 研究有限域多项式的计算复杂度，不能提供莫比乌斯扭转的素数分布估计。 |
| [187　3SUM](https://github.com/anthropics/crypto-notes/tree/main/notes/000187-3sum-worst-to-average) | 从随机输入算法推到最坏输入算法。算法可以正确回答无解，故不能把几乎所有偶数有分拆升级为每个偶数有分拆。 |
| [197　双源提取](https://github.com/anthropics/crypto-notes/tree/main/notes/000197-two-source-extractors-negligible-error) | 两个源须独立。指定 $M$ 后，知道 $n$ 就确定了 $M-n$。 |
| [207　模 3 相关](https://github.com/anthropics/crypto-notes/tree/main/notes/000207-mod-three-correlation-bound)与[208　傅里叶增长](https://github.com/anthropics/crypto-notes/tree/main/notes/000208-polynomial-fourier-growth) | 针对布尔输入上的低次多项式。不能自动把整数进位、素性与 $\mu(M-p)$ 放进其次数和分布范围。 |
| [218　超立方体覆盖](https://github.com/anthropics/crypto-notes/tree/main/notes/000218-cube-essential-cover-size) | 研究实超平面对所有布尔顶点的不可删覆盖。[C0009](../conjectures/C0009.md) 与 [C0010](../conjectures/C0010.md) 需对同一个 $N$ 同时控制整列 $N-i$ 的光滑性、素数缺席和素数幂共用。这里不能自由指定每一行。 |

解析方向的检验题是 [C0011](../conjectures/C0011.md) 的逐偶数 $o_w(N/\log N)$ 反射和，以及 [C0012](../conjectures/C0012.md) 中对 $\Lambda(n)\mu(N-n)$ 超过平方根水平、含平方模数和前缀最大值的误差估计。后者可接上 [Huang–Li 推论 1](https://arxiv.org/pdf/2005.03811#page=4) 的充分大偶数结论。仅有前者仍有其他项要估计。本次初筛未找到符合任一要求的定理。

## 5　有限核验的复现范围

输入 `C0006-D11-moves.json` 的 SHA-256 为 `b5ae489a5595ce03473e03cdb2c436b925e8ac84bba7863601d2e767e7fb465a`。程序使用断言，不能启用优化选项。

`bases.json` 含全部基的块号。程序按行消元核验秩。另用试除检查位置，直接按 15、21、35 计数重建矩阵，用整数消元复查 36 个行列式，模 9 所用的 16 个都与 9 互素，模 11 所用的 20 个都与 11 互素，另存于同目录 `determinants.txt`。以上仅核对输入、分块、变化向量和基。覆盖和计数采用第 2 节的数学论证，没有枚举 $2^{473}$ 张表。没有改动原实验数据或发起研究台提交。
