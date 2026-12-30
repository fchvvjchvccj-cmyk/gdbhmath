# 《模 443 下十二条等差数列的非覆盖定理》公开成果查重报告

整理　**Le Cao**　·　[首页](../../README.md) · [总索引](../README.md) · [论文说明与文献核查](../contents/papers.md)

**论文作者**　Le Cao　　**核对日期**　2026 年 12 月 15 日（北京时间）

**核对版本**　原版本 的论文、源稿、八份随文程序及附录点名的四个 Lean 模块。另以[研究手记](../worklog/2026-12-14-runner-prime-grid.md)成稿前的版本核对来源。

## 结论与引用建议

**问题已经公开。检索到两项直接覆盖部分情形的 Lean 定理，未定位到覆盖全部合法方向和全部起点的同一结论，也未定位到可以直接推出它的更强公开定理。** 这一判断限于本次能查到的材料。公开先例中有一项在其适用范围内保证至少三个漏点，强于本文保证的一个漏点。

最需要补足的是**已有数学成果的归属**。现稿列出两篇背景文献和研究台题号，读者仍难以看出哪些子问题已有解答、哪些工具已有先例。建议保留原有三条参考文献，并按下表补引。

| 稿件位置 | 应当交代的已有工作 | 本文可以具体主张的内容 |
|---|---|---|
| 第 1 节，定理 1 前 | [研究台原题](https://www.movan.tech/goldbach/problems/lonely-runner/api/task?lemma=L-lonely-runner-distinct-undoubled-strip-cover-at-prime-grid)、[固定十二方向](https://github.com/CGandGameEngineLearner/goldbach-proofs/blob/a8a8db0d87de2f782c08e732ac3fbfd6c42e85d8/lean/Conjectures/LonelyRunner/FivePrefixBoundForDistinctUndoubledStrips.lean#L86-L97)、[三条固定方向与十九个候选方向](https://github.com/CGandGameEngineLearner/goldbach-proofs/blob/d759d8ae7f86fb3ed0bd8c0c97ad4aad35924fc8/lean/Conjectures/LonelyRunner/Grid443ThreeSurvivorsAndStrictGoodTime.lean#L230-L248) | 把非覆盖结论推广到全部合法方向，起点仍可逐行任选 |
| 第 1 节，推论 2 | [模条带余点与严格好时长](https://github.com/CGandGameEngineLearner/goldbach-proofs/blob/51373b2a8c7e13a0b953b1ec0b60f2797d63fc36/lean/Conjectures/LonelyRunner/StrictTimeFromModularStripSurplus.lean#L638-L658)已在有余点保证时使用相同的临界尺度 | 给出十二行非覆盖与指定网格上任意实相位避让之间的双向证明 |
| 第 2 节，式（5） | 题面已有换号规则，[窗口与相位反射](https://github.com/CGandGameEngineLearner/goldbach-proofs/blob/4eb08e819d0be5df302e9d020cbc58b4abb3a4e1/lean/Conjectures/LonelyRunner/Grid443WindowCountAndPhaseReflection.lean#L6-L19)已有同一反射公式 | 将交换、反射和换号用于无序不交行对的归类 |
| 第 3 节，引理 5 | [Allikvere，引理 4.1](https://arxiv.org/pdf/2609.02604v2#page=10)给出按重数提取私有点的一般计数思路 | 结合稳定性和四行交数，门槛由一般计数的 31 提高到 33 |
| 第 4 节，式（17）与权重附录 | [相位分格计权](https://github.com/CGandGameEngineLearner/goldbach-proofs/blob/26c66a752d0815473250c879022ad53a2dac85b4/lean/Conjectures/LonelyRunner/WeightedPhaseCellsForMultipleSurvivors.lean#L3-L20)、[固定方向的整数证书](https://github.com/CGandGameEngineLearner/goldbach-proofs/blob/9dd45a5b124e23f06e0981e2440cece81389d7ab/lean/Conjectures/LonelyRunner/TwelveStripsModuloFourHundredFortyThree.lean#L14-L22) | 由私有点两端确定平移限制，按可选方向取最大权重，再取前若干项之和 |
| 第 6 节，式（19）至（20） | [前缀余量估计](https://github.com/CGandGameEngineLearner/goldbach-proofs/blob/a8a8db0d87de2f782c08e732ac3fbfd6c42e85d8/lean/Conjectures/LonelyRunner/FivePrefixBoundForDistinctUndoubledStrips.lean#L86-L97)、[九行与十三个标签的计数](https://github.com/CGandGameEngineLearner/goldbach-proofs/blob/6b871f82cb750bd1fc64a8f815ee15d70c084754/lean/Conjectures/LonelyRunner/NineBlocksOverlapCoverBound.lean#L5-L13) | 将同方向、同增益的起点合并，删去公共部分并对候选后缀作递归排除 |

### 可直接用于引言的表述

> 本文研究哥德巴赫研究台提出的模 443 条带覆盖问题。研究台已有两类相关的形式化结果。其一对一组固定的十二方向利用前缀估计排除了覆盖。其二固定方向 1、133、165，并限制其余九个方向的取值，证明任意起点下至少有三个点未被覆盖。本文去掉这两类结果对方向表的额外限制，保留方向互异及无正负倍增关系的条件，证明任意十二个合法方向及任意起点下至少有一点未被覆盖。证明使用四项有限整数检验。

此段宜在前两项结果处分别引用下节的固定版本。现有证据支持陈述定理的适用范围，尚不足以声称全球首次、完整 Lean 核验或最大覆盖数恰为 397。

## 一、哪些结果实际解决了同一道题

记 $[z]_{443}$ 为最小非负剩余，$f(z)=\min([z]_{443},[-z]_{443})$。取 $D=\{1,\ldots,221\}$。以方向 $a\in D$ 和起点 $t\in\mathbb Z/443\mathbb Z$ 记一行 $A(a,t)=\{x:[ax-t]_{443}<43\}$。对任意有序对 $i\ne j$，合法性要求 $a_i\ne a_j$ 且 $f(2a_i)\ne a_j$。判定整题重合，须同时核对模数、行长、方向条件、相位和量词。

[冻结题面](https://www.movan.tech/goldbach/problems/lonely-runner/api/task?lemma=L-lonely-runner-distinct-undoubled-strip-cover-at-prime-grid)问是否**存在**十二个互异方向、相应的十二个起点，满足任意两方向无正负倍增关系且并集为全体。定理 1 断言其否定。题面已说明共同缩放、折回换号时的 $t\mapsto-t-42$，并提到一组互异方向的排除试算。用方向的逆记公差、重排行或按推论 2 改写为避让距离，都保持这里的命题。

[研究台目录快照](https://www.movan.tech/goldbach/problems/lonely-runner/api/catalogue-status?view=compact)含 86 题，83 题标为已证。两次查询本题均见 `proved=false`、`resolved=false`、`latest=null`、`refutation=null`、`pending_verifications=0`。这些字段仅反映公开核验状态。平台可能尚未收到已经写出的解答。

### 两项直接相交的定理

| 公开成果及核验提交时间 | 方向与量词 | 与定理 1 的关系 |
|---|---|---|
| [FivePrefixBoundForDistinctUndoubledStrips](https://github.com/CGandGameEngineLearner/goldbach-proofs/blob/a8a8db0d87de2f782c08e732ac3fbfd6c42e85d8/lean/Conjectures/LonelyRunner/FivePrefixBoundForDistinctUndoubledStrips.lean#L86-L97)，贡献者，12 月 13 日 16:10 | 按序固定为 $(11,13,17,7,16,15,9,5,4,12,3,1)$。任意起点下存在长度至多 5 的前缀，使前缀并集大小与余行各自最多能新增的点数上界之和小于 443 | 固定方向确实合法。把各余行的实际新增量用对应上界代替，即得非覆盖。定理 1 在这个方向组上只给出非覆盖，不提供该前缀证书 |
| [Grid443ThreeSurvivorsAndStrictGoodTime](https://github.com/CGandGameEngineLearner/goldbach-proofs/blob/d759d8ae7f86fb3ed0bd8c0c97ad4aad35924fc8/lean/Conjectures/LonelyRunner/Grid443ThreeSurvivorsAndStrictGoodTime.lean#L230-L248)，贡献者，12 月 14 日 10:15 | 固定 $1,133,165$，从下列十九个方向选出九个，要求互异且无正负倍增。任意起点至少漏三点，另有连续时间推论 | 在该族内给出至多 440 点的更强上界。定理 1 对全部合法方向给出至多 442 点，不能替代这项局部加强 |

第二项的候选集为

$$
T=\{20,21,40,42,43,68,69,91,116,121,135,154,161,173,182,196,200,202,205\}.
$$

其核心[十三块证书](https://github.com/CGandGameEngineLearner/goldbach-proofs/blob/200c43419f2dc3e6f3d5c2fd6bea333721905965/lean/Conjectures/LonelyRunner/Grid443ThirteenBlockCertificate.lean#L1730-L1742)对三条固定行与余行的交数给出分组下界。公开证明利用同组两个方向不能同时入选的事实。单独看到数字 443、43、12 或“任意相位”，仍须查看方向是否固定、是否来自受限候选集。

### 先例的适用范围有多大

按方向集合比较，允许重排、逐项换号和整体乘同一个非零数。由于起点任意，这些操作保持本题的非覆盖性质。这里仅统计**方向集合的等价类**，与文稿中 938 类带起点的不交行对是两种计数。

**全部方向组。** 非零剩余类按正负号取商，得到 221 阶乘法群。$f(2^{13})=218$、$f(2^{17})=56$，又 $221=13\cdot17$，故 2 在商群中的阶为 221。沿倍增顺序排列方向，合法组正是环上十二个互不相邻的点。标记一个已选点，从它出发依次记录相邻已选点之间的空位数，得到十二个和为 209 的正整数。标记点有 221 种选法，每个集合可标记 12 次，故方向集合数为 $221\binom{208}{11}/12$。若某个缩放保持一个集合，该集合是此缩放生成的子群的若干陪集之并。子群阶同时整除 12 和 221，故只能是 1。每个等价类恰含 221 个集合，因而类数为

$$
\frac1{12}\binom{208}{11}=\frac1{209}\binom{209}{12}
=50\,296\,723\,239\,282\,780.
$$

**第二项先例。** 三个固定方向均不与候选集冲突。候选集中的禁配图有五条孤立边 $(20,40),(21,42),(91,182),(161,121),(200,43)$，一条三点路径 $154$—$135$—$173$ 和六个孤立点。因此合法选择数为

$$
[z^9]\, (1+2z)^5(1+3z+z^2)(1+z)^6=11\,650.
$$

这些选择在上述对称下两两不等价。令 $B=T\cup\{1,133,165\}$。若缩放 $u\in D$ 把其中一组送到另一组，则 $u,f(133u),f(165u)$ 均在 $B$ 中。在 $B$ 内逐一代入，只剩 $1,165,196$。后两者使 $B\cap\{f(ub):b\in B\}$ 分别等于 $\{1,91,133,165,202,205\}$ 和 $\{1,69,116,133,165,196\}$，都容不下十二个方向。第一项先例的方向表中没有形如 $a,f(133a)$ 的一对，另占一类。两项合计 **11,651 类**。

另用整数枚举遍历 $\binom{19}{9}=92\,378$ 个选择，过滤禁配后，依次用每个已选方向的逆缩放全组，折回、排序并取字典序最小者，重得相同类数。全部方向组的总数也用路径独立集递推交叉核对。这里衡量的是两条已定位定理的直接适用范围，不能据此计算论文的原创百分比。

**可以直接核对的例子。** 论文表 5 的方向集 $W=\{105,216,83,22,50,116,72,94,133,61,205,39\}$ 满足 $W\cap f(16W)=W\cap f(133W)=\varnothing$，其中 $f$ 对集合逐元作用。第一项先例含 $1,16$，第二项含 $1,133$，故表 5 在任意上述对称下均不属于这两个子族。该例只证明最大覆盖数至少为 397。

### 已有方法与本题的具体改进

1. **稳定性与私有点。** [第五轮手记](../worklog/2026-12-14-runner-prime-grid.md)明确记录借用了 [Allikvere 的私有时间计数](https://arxiv.org/pdf/2609.02604v2#page=10)。若 443 点全被覆盖，恰好覆盖一次的点数 $N$ 满足 $516\ge N+2(443-N)$，故某行至少有 $\lceil370/12\rceil=31$ 个私有点。该计数本身给不出 33。稿件第 3 节使用稳定四行的交数预算推出 $P\ge139$，而每行至多 32 个私有点会推出 $P\le138$，这一步应重点说明。
2. **计权与滑窗。** 贡献者 的[两组固定方向证明](https://github.com/CGandGameEngineLearner/goldbach-proofs/blob/9dd45a5b124e23f06e0981e2440cece81389d7ab/lean/Conjectures/LonelyRunner/TwelveStripsModuloFourHundredFortyThree.lean#L14-L22)和 贡献者 的[一般加权判据](https://github.com/CGandGameEngineLearner/goldbach-proofs/blob/26c66a752d0815473250c879022ad53a2dac85b4/lean/Conjectures/LonelyRunner/WeightedPhaseCellsForMultipleSurvivors.lean#L3-L20)、[多组方向证书](https://github.com/CGandGameEngineLearner/goldbach-proofs/blob/bc3c00f93ccd24ed4ec711a9be9a815e84e19197/lean/Conjectures/LonelyRunner/SimultaneousWeightedStripFamilies.lean#L544-L564)表明，按点给非负权、用窗口权重上界排除全盖已有直接先例。前两组固定方向都含 1、2。多组证书中的每个方向表要么有重复，要么含 1、2，因而都不满足本题全部条件。一般判据需要给出满足不等式的权重。稿件检验 B 还要从 33 个私有点导出窗口限制，处理 833,975,341 个代表，并证明固定方向下可归约到有不交行对的覆盖。
3. **反射与归一化。** 贡献者 的[反射定理](https://github.com/CGandGameEngineLearner/goldbach-proofs/blob/4eb08e819d0be5df302e9d020cbc58b4abb3a4e1/lean/Conjectures/LonelyRunner/Grid443WindowCountAndPhaseReflection.lean#L6-L19)对三条固定方向所成的并集使用 $x\mapsto42-x$，任意附加方向相位变为 $42(d-1)-t$，与式（5）的反射相同。文稿另取两行交换后的标准形。旧文献中对时间和速度同时折回的做法通常还利用共同起点，不能直接省略本题的相位变换。
4. **不交对之后的补全。** 前缀估计与按互斥标签合并余量已有上述先例。检验 C 的具体问题是 357 个外点由十行补全。若每行至多命中 36 个外点，把每点分给一条覆盖它的行，则至少七行各分到 36 点，外点集必须两两不交。稿件用七团排除把首项门槛提高到 37，再用检验 D 的同向起点公共部分和后缀上界排除 8,691,026 个首项。未在核对到的公开材料中找到这条完整归约及相应计算。
5. **相位推论。** 贡献者 的[转移定理](https://github.com/CGandGameEngineLearner/goldbach-proofs/blob/51373b2a8c7e13a0b953b1ec0b60f2797d63fc36/lean/Conjectures/LonelyRunner/StrictTimeFromModularStripSurplus.lean#L638-L658)对一般十二方向要求先有余点下界，或取已知的两套固定方向。其连续时间估计含 $\max(0,886r-43)$。本文推论 2 把模 443 上的漏点与 $j/443$ 上的距离界 $43/886$ 等价地联系起来，网格相位下取整到 $22/443$。不能把临界尺度另计为一项独立的首创结果。

[第四轮手记](../worklog/2026-12-14-runner-prime-grid.md)还提到 [OpenAI 数学项目](https://github.com/openai/math/blob/main/CONTENTS.md)的循环相关数和首次命中分配思路。第六轮查阅了格点计数及列表译码界。建议区分研究过程中的参考与成稿实际依赖的定理。尤其应保留私有点计数的明确来源。

### 容易误判的其他命中

| 材料 | 核对结果 |
|---|---|
| [公开讨论 #10405](https://github.com/CGandGameEngineLearner/goldbach-proofs/discussions/10405) | 涉及高重数点和命中计数，讨论的是另一道素数整倍子族问题。文中出现 443 不能证明题目相同 |
| [Tao 的博客及评论](https://terrytao.wordpress.com/2017/01/10/some-remarks-on-the-lonely-runner-conjecture/)、[群星题库](https://www.qunxingmath.org/p/QX-P-001630/)、[十一至十三人结果](https://arxiv.org/abs/2604.23906)、[十四和十五人结果](https://arxiv.org/abs/2609.02604v2) | 有覆盖重数、模素数筛选等相近思想。共同起点的保证不能直接用于任意十二个相位。十四人论文早期版本中的 443 出现在待检素数表中 |
| [ElVec1o 的有理网格扫描](https://github.com/ElVec1o/lonely-runner-covering/blob/343babb68238a795b131c7ae0b2f9daab1cd0a81/code/obstructions/shift_grid.py) | 对给定速度、相位扫描有理时刻。脚本默认分母上限 400，不含约分后分母为 443 的时刻，也不遍历本题所有方向及相位 |
| [Blanco、Criado、Santos 的平移反例](https://arxiv.org/abs/2603.24784)及[公开输出](https://github.com/criado/shifted_lonely_runner_conjecture_counterexample/blob/fd0dbc5f2c7450ae8d7b784e855019507d5a8efd/output/consecutive.out#L31-L33) | 十二个连续速度的记录给出 $6/91$，速度表含 1、2，讨论连续时间极值。它不反驳本文，也不能推出本文 |
| [Poliakova 的替换方法](https://arxiv.org/abs/2609.23952)、[Hexagon 的相容替换](https://hexagonmath.org/2611.01188v1)、[开放反例目录](https://itsdavis.com/solved-conjectures/results/shifted-lonely-runner-counterexamples/)、[Munim 的证书库](https://github.com/munimtechnologies/shifted-lonely-runner) | 重点是构造某些速度及相位下的连续时间覆盖。跑者数、半径或允许的时间集与本题不同。连续时间存在好时刻也不自动保证该时刻在指定网格上 |
| [Zenodo 的弱界形式化](https://zenodo.org/records/21975059)、[三维覆盖半径程序](https://github.com/endorh/slrc-zonotopes)、[平移孤独跑者的几何背景](https://doi.org/10.1007/s00493-020-4633-8) | 可用来核对背景、一般下界和算法。未发现这些结果提供此处所需的十二个独立相位、指定离散时刻与统一方向范围 |

### 时间线与优先权

核对时按公开核验提交的提交者时间和本地已有提交时间排序，均换算至北京时间。记录时间不能证明某人何时首次想到一种方法。

| 2026 年 | 可核对的记录 |
|---|---|
| 12 月 12 日 22:59 至 13 日 00:46 | 两组固定方向、一般计权、加权子族、严格时间转移相继进入公开证明库 |
| 12 月 13 日 16:10 | [固定方向的五行前缀证明](https://github.com/CGandGameEngineLearner/goldbach-proofs/commit/a8a8db0d87de2f782c08e732ac3fbfd6c42e85d8) |
| 12 月 14 日 00:34、04:49、06:21 | 本项目 原版本、原版本、原版本 分别记录 397 点构造、不交归约与分片程序、四行交数预算 |
| 12 月 14 日 08:48 至 10:15 | 公开库出现九行分组与反射，随后出现十三块证书和[三余点定理](https://github.com/CGandGameEngineLearner/goldbach-proofs/commit/d759d8ae7f86fb3ed0bd8c0c97ad4aad35924fc8) |
| 12 月 14 日 14:04、15 日 19:13 | 本项目 原版本 记录同方向分组，原版本 形成中文稿 |

部分相近成果进入公开库时，本项目已有早期归约记录。另一些先例在项目开始前就已公开。引用建议依据内容上的关联。现有记录不足以判定参与者之间存在复制行为，也不能把本地代码提交日期视作公开发表日期。

### 中文文字

从源稿摘要起至参考文献前，剔除数学环境、行内公式、表格、命令名和逐字代码块。对网页去掉标记和脚本，将字符按 Unicode NFKC 规范化。以连续汉字为单位，保留标点、数字、公式和拉丁字母形成的边界。另做一次删去所有非汉字、允许跨边界的检查。

- 正文提取出 6,662 个汉字，形成 1,066 段，含 1,821 种不同的连续八字片段。外部材料中有 24 个条目含至少一段连续八个常用汉字，中文有效样本有限。
- 外部最长相同片段为 **7 个汉字**。命中[中文百科条目](https://www.edgepedia.org/zh/lonely-runner-conjecture)中的“计算机辅助证明”和[同库题面](https://www.movan.tech/goldbach/problems/lonely-runner/api/task?lemma=L-lonely-runner-five-prefix-bound-for-distinct-undoubled-strips)中的“的最小非负剩余”。放宽边界后最长仍为 7。讨论 #10405 中还出现“少数高重数点”，上下文为另一问题的矩估计。
- 项目内单列成稿前手记，Git 对象为 原版本。保留边界时最长相同片段为 8 字“把每个外点指派给”。手记与论文共有大量数学推导及数据，此处只衡量照录的连续汉字。

中文片段长度不能衡量翻译、改写、数学等价性或思想来源。外文材料主要按命题和方法核对。样本里的短句匹配也不能外推为商业查重系统的重复率。

### 数值与构造

公开语料中有 19 个条目同时出现独立数字 443 与 43，集中在同题库题面及 Lean 文件，另有讨论 #10405 和 Allikvere 早期论文。对已取得的文本兼容常见千位分隔符，查找 833,975,341、751,447,919、19,047,458、8,691,026，未发现这四个数的相同记录。对表 5 按原次序取方向和起点各前六项，也未发现相同数列。顺序检索会漏掉重排，因而对两项最近的先例另做了第一节的等价类检验。

即使斜线形式的 $43/886$ 没有字面命中，公开转移定理仍可写出同一个临界值。类似地，研究台另一[固定方向题](https://www.movan.tech/goldbach/problems/lonely-runner/api/task?lemma=L-lonely-runner-twelve-strips-modulo-four-hundred-forty-three)的说明记载了 407 点和 399 点构造。这两张方向表均含禁配对 1、2，不能据此提高本文 397 点的合法下界。

### 代码及形式化

核对了 HTML 内嵌源稿和八份程序的 Git 对象，均与指定版本一致。外部取 60 个 Python、3 个 C、1 个 C++、1 个 C++ 头文件、3 个 Rust 及 15 个 Lean 文件，共 83 个。没有附件与其中任何文件字节相同。

其他语言近似去注释，再分出标识符、整数、运算符及标点。比较连续相同词法单元，不跨文件。八份程序共 18,062 个单元，外部源码共 263,676 个。这种处理会人为放大头文件、格式串和循环的相似程度。

| 比较对象 | 最长匹配或核对结果 | 内容判读 |
|---|---|---|
| 八份随文程序与 83 份公开源码，保留标识符 | 19 个单元，未发现连续 20 个相同单元 | 本项目的 C 入口与 [Munim 的入口](https://github.com/munimtechnologies/lonely-runner-16/blob/1750be488baf0ef038858d95946cea9dc602fd67/lrc.c#L866)相邻的括号、`main` 签名和参数检查 |

| 论文点名的四个 Lean 模块与 15 份公开 Lean 文件，保留标识符 | `RunnerPrimeGrid` 最长 15、`RunnerThree` 11、`RunnerHeavy` 10、`RunnerGroup` 9 | 最长处是固定前缀题中也出现的模 443 行判据，其余包括类型转换、量词和战术语法 |

未在这些片段中发现对核心搜索过程大段照录的证据。比较不涵盖仓库内所有生成的 Lean 分片，也不具备识别跨语言重写或全部算法移植的能力。

## 四、检索范围与复核

| 渠道 | 实际检查的材料与局限 |
|---|---|
| 研究台与代码协作 | [题库目录](https://www.movan.tech/goldbach/problems/lonely-runner/api/catalogue-status?view=compact)的 86 个任务名，含本题在内的 17 份题面与提示，[公开 Lean 目录](https://github.com/CGandGameEngineLearner/goldbach-proofs/tree/main/lean/Conjectures/LonelyRunner)中 15 个相关入口，相关核验提交及 [Discussions](https://github.com/CGandGameEngineLearner/goldbach-proofs/discussions?discussions_q=lonely-runner)。在该仓库以完整题号查提交，以 `lonely-runner` 和 `prime-grid` 组合查 Issues 与 PR，均未返回匹配。检索不覆盖未公开分支 |
| 程序、附件、输出、复现资料 | 固定版本的 [Munim](https://github.com/munimtechnologies/lonely-runner-16/tree/1750be488baf0ef038858d95946cea9dc602fd67)、[Criado](https://github.com/criado/shifted_lonely_runner_conjecture_counterexample/tree/fd0dbc5f2c7450ae8d7b784e855019507d5a8efd)、[ElVec1o](https://github.com/ElVec1o/lonely-runner-covering/tree/343babb68238a795b131c7ae0b2f9daab1cd0a81)、[endorh](https://github.com/endorh/slrc-zonotopes/tree/5888b1bcd79092886e29738d8049932477acad16)。第一库读取归档内源码及说明，后三库根据文件树选取相关程序、输出和说明 |
| 数学问答、社区与博客 | [MathOverflow](https://mathoverflow.net/search?q=lonely+runner) 11 个问题、44 个回答、60 条问题评论，[Math Stack Exchange](https://math.stackexchange.com/search?q=lonely+runner) 13 个问题、11 个回答、39 条问题评论，[Hacker News](https://hn.algolia.com/?query=lonely%20runner) 59 条搜索记录。另查 Tao 博客、研究台讨论、中文百科和题库。未把检索结果中仅因词语巧合命中的帖子算作相关研究 |
| 开放存档和论文索引 | [DataCite](https://api.datacite.org/dois?query=titles.title:%22lonely%20runner%22) 的 257 条题名记录中有 254 条带描述，包含 Zenodo 软件、证书及多版本存档。[OpenAlex](https://api.openalex.org/works?filter=title.search:lonely%20runner) 多组查询按记录号合并后有 274 个题名，[Crossref](https://api.crossref.org/works?query.title=shifted+lonely+runner&rows=80) 取 80 条题名。相关条目再查正文、定理或实现。索引记录在平台之间有重复，不能相加当成全文篇数 |
| 其他公开网页 | 以中英文检索 GitLab、Gitee、OEIS、知乎、哔哩哔哩、CSDN、Reddit、公开社交帖、预印本和 AI 数学项目页面。部分站点只见搜索摘要，部分被访问限制或超时阻断。没有把这些站点当成已完整核查的语料库 |

检索包括完整公开题号、Lean 定理名、`lonely runner`、`shifted lonely runner`、`modular strip`、`cyclic group`、`covering by arithmetic progressions`、`孤独跑者`、`模 443`、`平移`、`条带覆盖`、`禁止倍增` 等组合。也检查了共同起点、连续时间、有限网格、等差数列覆盖和定向平移等不同表述。未把未公开的稿件、私有源码或整句送交外部检索及查重平台。内部中间计数和样例在取得的公开材料中离线查找。

**复核记录。** 研究台目录版本为 原版本。源稿 SHA-256 为 `c7ee15dd9b7d2b89ff367866a03e80cd47617846c63fdf0def35146268bc02a1`。在该目录用  可按现有样本重放比对，依赖相邻目录内的原稿与四个 Lean 文件。复跑核对了输入 Git 对象、两项先例的方向集合计数及结果摘要。查重数据和完整日志保留在计算环境。

**结论边界。本次没有重跑论文的全量穷举，也没有取得整题 Lean 核验或平台裁决。查重结果不能作为证明正确性、全球优先权或学术不端的鉴定。
