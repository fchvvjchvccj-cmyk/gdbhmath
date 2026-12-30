# 英文稿审稿报告

整理　**Le Cao**　·　[首页](../../README.md) · [总索引](../README.md) · [论文说明与文献核查](../contents/papers.md)

已按[第三轮审稿意见](#第三轮审稿意见)完成[英文稿小修](../worklog/2026-12-14-runner-prime-grid.md#英文稿第三轮小修)。下文保留各轮审读时的页码、文献编号和建议。第二轮的 14 条引用与现稿的 15 条文献如何对应，见[英文稿引文修订](../worklog/2026-12-14-runner-prime-grid.md#英文稿引文修订)。

**Le Cao · A noncovering theorem for twelve arithmetic progressions modulo 443**

2026 年 12 月 15 日 · 投稿前内部审读 · **建议大修后复审（major revision）**

> **版本说明（2026 年 12 月 16 日）**　下文保留对提交 原版本 的原始审读意见。旧日志只列出 31 个第二层输入。修订时逐片记录发现，跨度 41 还有 6 个集合、196 个分支。修订稿共计 37 个集合、1,053 个分支，已逐一复核。参见[英文版大修与全量复算](../worklog/2026-12-14-runner-prime-grid.md#英文版大修与全量复算)。

本文中的页码与脚本行号按上述提交的 15 页英文 PDF、AMS LaTeX 源稿和英文复算包标注。原版摘要值与抽查记录见[项目工作记录](../worklog/2026-12-14-runner-prime-grid.md#英文稿审读与复算抽查)。现行文件为修订稿 PDF、AMS LaTeX 源稿和英文复算包。

## 给编辑的意见

本文证明模 $443$ 下十二条长为 $43$ 的等差数列不能覆盖全部剩余类，要求公差非零、在正负号意义下两两不同，且任何一个均不等于另一公差的正负二倍。各数列可以独立平移。论文的实质进展是同时处理所有满足限制的方向组。最有价值的两步是用稳定性和交数迫使一行有至少 $33$ 个私有点，以及用同向候选的公共部分一次排除一组起点。后者尤其值得面向一般覆盖问题的读者讲清楚。

在所审阅的数学推导中，我没有发现足以否定定理 1 的错误。两个推论的量词和常数成立。计算部分存在一个实测可重复的交付故障，另有几项核验声明超出读者能从附件直接复现的范围。主证明依赖四项有限搜索，因此应在这些问题处理完毕后再决定是否接收。此次审读没有独立穷尽所有搜索节点。

### 1. 第 14 页附录 B.1 的完整复算入口会中止

**严重程度最高。** 按附件说明在空目录中解压。脚本没有切换目录。第 21 行审计程序又从 $\mathtt{run/}$ 下读取。即使编译和检验 A 全部成功，检验 B 也会在首次保存分片时中止。

我执行了原脚本第 1–12 行，随后单独运行 B 的最小跨度以及 C、D 的第一个代表。以下行号来自提交给读者的 ZIP 内源文件。

| 位置 | 原参数 | 实测结果 | 建议替换为 |
| --- | --- | --- | --- |
| B，第 16 行 | `slide` | `runner_slide_support.c` 第 244 行，打开文件失败，退出码 134 | `run/slide` |
| C，第 18–19 行 | `triple` | 正序在 `runner_disjoint_prefix.c` 第 107 行打开文件失败，退出码 134。逆序使用同一位置 | `run/triple` |
| D，第 20 行 | `grouped` | `runner_grouped_cover.c` 第 235 行打开文件失败，退出码 134 | `run/grouped` |

我只在测试命令中更换上述目录参数。B 的 $b=32$ 唯一位置集合在第 17 次权重检查被排除。C 的第 0 号代表两种顺序均有 $14\,248$ 个顶点，没有七团。D 的同一代表有 $8\,290$ 个首行候选，根层未决数为零。四份结果文件与已有复跑记录逐字节相同。上述故障发生在输出路径，现有证据不支持由此推断搜索算错。

**复审标准。** 修正脚本并更新校验和，保持独立 ZIP、PDF 内嵌附件和网页下载版本一致。保留一次全新目录中从入口到最终审计的完整运行记录，至少给出编译器版本、并发度、各阶段耗时和退出状态。现有的记录审计不能单独验收这条运行路径。

### 2. 第 13–14 页的核验声明需要与实际记录逐项对应

**检验 B 的分片前缀。** 第 14 页说审计核对每个分片的前缀。`runner_slide_support.c` 第 245–246 行实际写入跨度、顺序、编号、叶子数、通过初筛数、进入计权数、排除数和迭代统计。`runner_slide_audit.py` 第 93–115 行按字典序推算该编号应有的前缀，并核对预期叶子数。记录中没有实际执行的前缀，无法直接比较二者。

这个区别有实质意义。取 $b=39$，要选 $7$ 个位置，分片前缀长度为 $2$。前缀 $(1,4)$ 与 $(2,3)$ 分别对应编号 2 和 32，两者的叶子数都是 $\binom{34}{5}=278\,256$。仅凭编号和相同叶子数，无法发现这两个前缀的工作被对调。未发现它们实际发生了对调。建议把原句收窄为“按分片编号重建预期前缀，并比较叶子数及排除统计”，或在每片写出实际前缀并逐项比较。

**检验 B 的第二层。** 第 13 页称独立复核了 $2+29$ 个位置集合。原研发日志确实保留这些输入。但 ZIP 没有附这 31 个输入。`runner_slide_support.c` 第 138–144 行只在第二层仍未排除时输出掩码。第二层成功的集合不会留下逐项清单。快速检查只复演第 8 页例子的 29 个分支。建议附上这 31 个集合及各自候选数，或者在第一层转入第二层时记录它们，按跨度、掩码排序后提供复核命令。

**表 3 的计数单位。** 第 8 页表题含“包括第二层”，但第三列按进入第一层计权的集合 $S$ 计数。一个 $S$ 引出数十个第二层分支，第三列仍只加一。建议把第三列改为“进入计权的 $S$ 数”，最后一列写明“两层结束后仍未排除的 $S$ 数”，另列第二层的集合数和分支数。表内数字本身与记录相符。

**附加交叉检查。** 第 14 页报告了按模 $256$ 划分的 $240\,128$ 片搜索，并提及配套 Lean 工程。附件提供了审计相关记录的部分代码，但未附这项搜索的生成程序、相应记录或所列 Lean 模块。请给出可供审稿人取得的版本和入口，或标为历史辅助核对并明确哪些材料未随稿提供。正文已经说明整题尚未通过 Lean 内核核验，这句话应保留。完成整题形式化并非本次复审的必要条件。

### 3. 第 11–12 页应补全检验 D 从数学上界到代码剪枝的对应关系

引理 12 的集合论论证成立。若实际选择 $X\in G$，则 $C\subseteq X$。从 $H$ 中只删 $C$，同时将需求减去整个 $g$，得到的是原可行解必然满足的较弱问题。这里不需要 $|C|=g$。

建议在引理 13 后补上以下三点，方便读者审查 `runner_grouped_cover.c` 中影响完整性的提前返回。它们是实现正确性的说明，审读中未发现相应的误剪实例。

1. **根节点与子节点的参数。** 在根层应用引理 12 时取 $(q,H,n)=(10,U,357)$。固定首组后，传给子问题的是 $(9,U\setminus C,357-g)$。第 11 页把第一次应用和子调用挤在一句中，读者容易把两个 $q$ 混淆。
2. **提前结束方向扫描。** 设 $B=n-g-(q-1)c>0$，已扫描的前 $q-1$ 个不同方向的最大超额之和为 $s$，未扫描候选的超额至多 $h\ge0$。若 $s+(q-1)h<B$，则式（20）必不成立。若当前已满 $q-1$ 个方向且最小入选超额至少为 $h$，最终和就是 $s$。程序在 $s\ge B$ 时已跳出扫描，因此执行后一提前排除时还有 $s<B$。这说明了第 88–89、105–107 行为何安全。
3. **降低截断值后沿用扫描位置。** 对已传下来的候选，当前增益不超过父层增益。把 $c$ 降为 $c-1$ 后，新增显式候选的当前增益至多为旧 $c$。旧显式序列按父层次序稳定排序，仍是新序列的前缀。旧上界已给这些新增候选预留贡献。第 135–169 行因而可以从上次未决位置继续。须区分“低增益而暂时省略的行”和“因已固定的首行顺序或方向冲突而不再有资格的行”。只有前者需要继承增益上界 $f$。

## 二、逐段数学复核

| 英文 PDF 位置 | 复核结论 |
| --- | --- |
| 第 1–2 页，定理 1、推论 2 | 窗口方向是公差的逆元。取逆交换两个禁止倍增的条件，折回方向时起点变为 $-t-42$。在周长为 $443$ 的圆上，距离不达标的开弧长为 $43$，最多包含 $43$ 个连续整数点。反向取 $\theta_i=-(t_i+21)/443$，恰好得到指定的 $43$ 点。离散相位下向上取整得到 $22/443$。 |
| 第 2 页，推论 3 | 对八个非零整数倍速度使用并集界，剩余测度至少 $5/21$。对每个剩余的 $u$，推论 2 给出至少一个合格格点，且 $43/886>1/21$。按 $j$ 分拆的半开时间区间互不相交，缩放因子为 $1/443$，故得到 $5/9303$。结论针对选定的参照跑者及满足假设的速度族。 |
| 第 3–4 页，式（5）至（7）、引理 4 | 代入 $y=ax-u$ 得到新起点 $v-du$。在中心坐标下，反射与交换都是对合且可交换。失稳的一步平移只丢掉一个点，而相交的另一行覆盖该点，故保留全覆盖。 |
| 第 4–5 页，引理 5、表 1–2 | 四行平均得分为 $6W/\binom n2$，三个目标都迫使最大四行得分至少为 $6$。式（9）来自替换一行。式（11）把与选定 $X$ 关联的边转入各候选得分，余下 $q-1$ 行才使用 $R_{q-1}$。非正 $g$ 加一条边至多贡献 $2$，故可安全省略。表 2 是固定基对后的计数，保留并列最大键，不应称作互不等价四元组数。 |
| 第 6 页，引理 6 | 若每行至多 $32$ 个私有点，则 $N\le384$，从而 $\sum e_x=N-370\le14$。每项至多 $10$，凸性给出 $2P\le146+110+20=276$。由引理 5 得 $P\ge 3\cdot66-59=139$，确有矛盾。 |
| 第 6–8 页，命题 7 | 关键假设是固定方向下的**所有**覆盖均两两相交。每个替代窗口保留原有全部私有点，所以每次替换仍是覆盖，且由引理 4 仍须稳定。这足以推出式（14）至（16）。第二层要求与固定行相交也依赖同一假设。式（17）允许不同方向的最大值无法同时实现，上界方向正确。 |
| 第 8–9 页，命题 8 | 十一个倍数给出小分母表示。对 $12\le a+b\le50$，中段长度界足以覆盖所有剩余类。$a+b=11$ 时要同时排除两个代表，只有 $(4,7)$ 留下六个缺口。表 4 的数值按倒数配对给出 $3752$。反射固定点迫使两行共含中心，交换固定点需要 $d^2=\pm1$，均被排除，故每轨恰有四个参数对。 |
| 第 10 页，引理 9、推论 10 | 将 $357$ 个外点逐个指派给覆盖它的行。若每行至多覆盖 $36$ 个外点，至少七行收到全部 $36$ 个外点。这七个外部集合必两两不交，正好构成检验 C 所排除的七团。仅在基对内部相交不影响此论证。 |
| 第 10–12 页，引理 11–13 | 极大外部集合的首个外点给出可保留的起点。若两个不同外部起点彼此落在对方窗口内，则两个前向距离之和至多 $84$，与 $443$ 矛盾。按相同方向与增益分组后，一组中至多选一行。对子问题降低要求并扩大可用点集是安全的。实现对应关系见第一部分第 3 项。 |
| 第 12 页，第 7 节 | 重新核验了表 6 的方向相容性和 $397$ 点并集。结论 $397\le M\le442$ 与证据相符。现有论证没有断言任一端点最优。 |
| 第 13 页，附录 A | 对选定窗口固定的一步计算成立。收敛性无须假设，只有重新取各方向最大值后严格违反式（17）才能以权重排除。$11\cdot43\cdot4\,530\,000+100\,000=2\,142\,790\,000<2^{31}-1$。代码在计算差值后才加步长常量。 |

### 另一种方式检验 C 与 D 的衔接

选取第 9 页的示例 $(3,127)$，再取命题 8 的例外比值对应的 $(109,219)$。后者满足 $4\cdot109\equiv-7\pmod{443}$。这两个样例分别检验普通情形和跨越模数边界的情形。

对每个外点 $x$ 和方向 $a$，把 $x$ 加入起点为 $ax-j$ 的全部窗口，其中 $0\le j\le42$。在检验 C 中，按外点和方向分别建立“哪些顶点含这个点”和“哪些顶点用了这个方向”的索引。对一个顶点，删除与它共点或方向冲突的顶点后得到邻居，再按编号递减递归查找七团。在检验 D 的入口，按方向对增益至少 $37$ 的外部集合去重，直接比较集合包含关系，计算极大集合数。这里没有使用原程序的前驱删除规则。

| 代表编号 | $(d,t)$ | 增益为 36 的顶点 | 无向边 | 七团 | 增益至少 37 的极大候选 |
| --- | --- | ---: | ---: | --- | ---: |
| 0 | $(3,127)$ | 14,248 | 3,904,450 | 无 | 8,290 |
| 686 | $(109,219)$ | 13,292 | 3,426,056 | 无 | 9,540 |

两例的顶点数、七团结论和首行候选数与原记录吻合。边数来自此次独立计算，原记录没有列出逐图边数。这一抽查覆盖 $938$ 个代表中的两个。原版 D 的深层递归另重跑了第 0 号代表，未对第 686 号代表重跑深层递归。

### 本轮核验到哪一步

- 校验英文 ZIP 的全部清单项，按原参数编译四份 C 程序，运行快速检查。独立重建表 4、$707$ 个稳定基对代表、式（18）的总数、示例的 $29$ 个分支和表 6。示例最小严格余量为 $104$。
- 使用英文包的记录审计入口读取原始 A–D 记录。表 2、3、5 的统计、两种顺序的图顶点数、首行数和根层未决数通过核对。审计输出与先前日志逐字节相同。A 使用汇总记录，B 使用分片统计，C、D 另行重建顶点数或首行数。未重新生成所有权重、图边和递归节点。
- 对照本地 Lean 源码，`stable_private`、`first_group`、`displayed` 和表 6 对应的两个示例定理确有相应声明。`from_endpoints` 仍接收 `SlideBound`、`ThirdBound`、`NoExtension` 三个前提。本次没有重新编译 Lean，也没有把这些前提当作完成的证明。

## 四、创新性、引用与英文表述

1. **第 1–2 页应更直接地比较结论强度。** [原题](https://www.movan.tech/goldbach/problems/lonely-runner/api/task?lemma=L-lonely-runner-distinct-undoubled-strip-cover-at-prime-grid)以存在覆盖表述，定理 1 给出否定答案。[文献 2](https://github.com/CGandGameEngineLearner/goldbach-proofs/blob/a8a8db0d87de2f782c08e732ac3fbfd6c42e85d8/lean/Conjectures/LonelyRunner/FivePrefixBoundForDistinctUndoubledStrips.lean#L86-L97)给出固定方向的前缀证书。[文献 3](https://github.com/CGandGameEngineLearner/goldbach-proofs/blob/d759d8ae7f86fb3ed0bd8c0c97ad4aad35924fc8/lean/Conjectures/LonelyRunner/Grid443ThreeSurvivorsAndStrictGoodTime.lean#L230-L248)在受限方向族上保证至少三个剩余点，其证明调用[文献 4 的十三块证书](https://github.com/CGandGameEngineLearner/goldbach-proofs/blob/200c43419f2dc3e6f3d5c2fd6bea333721905965/lean/Conjectures/LonelyRunner/Grid443ThirteenBlockCertificate.lean#L1730-L1742)。本文扩大了方向范围，统一保证至少一个剩余点。请把结论与辅助证书分别归引。
2. **第 2 页推论 3 的来源可以写得更精确。** 在[文献 7 的一般测度界](https://github.com/CGandGameEngineLearner/goldbach-proofs/blob/51373b2a8c7e13a0b953b1ec0b60f2797d63fc36/lean/Conjectures/LonelyRunner/StrictTimeFromModularStripSurplus.lean#L638-L658)中取 $h=1$、$r=1/21$ 和单位 $u=1$，以定理 1 保证前提。由于 $886/21<43$，修正项为零，得到 $(1-16/21)/443=5/9303$。建议明确这是已有转移结论的特例，并保留当前简短的自足证明。

4. **第 1 页摘要。** “a cover stable under shifts by one” 可能被理解为任意单次平移仍保有全覆盖。实际要求是每一对行在其中一行的起点移动一步后仍然相交。建议在摘要明确限定“逐对相交”，并在正文首次使用窗口一词时说明其与行的关系。
5. **第 5、8、12 页的表格应明确计数对象。** 表 2 以规范化基对为单位并保留并列键。表 3 以位置集合为单位。表 5 的首行和后续行分别统计首行候选和递归调用。特别是第 $q=5$ 层允许向上返回未决，只有根层必须全部排除。建议把这些限定直接写进表注。
6. **面向期刊的贡献定位。** 当前结果局限于一组固定参数。建议在引言用一段话说明选择 $443$ 的数学背景，并指出同向分组论证对一般有限集合也有效。求出 $M$ 的精确值、推广到其他素数都值得研究，但没有必要把这些新问题列为定理 1 成立的前提。投稿时还应按目标期刊的要求如实说明 AI 在研究、核验、起草和翻译中实际承担的工作。

## 复审建议

优先修复完整复算路径，并使第二层清单、分片审计和附加搜索的可复核范围与正文一致。随后补充检验 D 的实现说明与贡献定位。若新版本能在空目录完成全部检查，且关键统计与现有记录一致，这一轮最主要的异议即可解除。

## 修订稿引文复审

2026 年 12 月 16 日。审读对象为提交 原版本 的 Le Cao 英文稿。以下保留当时的审稿建议。

**结论**　14 条文献都有正文落点。定理 1 的证明在文中推导所用的不等式，并依赖 A–D 四项计算。读者即使跳过参考文献也能顺着证明往下读。引文承担的工作包括交代原题、界定已有结果、归属方法和说明推论的来源。此次需要优先修改的是引言对平移版本的定位、第 7 页对计权先例的比较，以及第 11 页对式（20）来源的解释。未发现引用问题推翻定理 1 的证据。

### 三处会影响读者判断的问题

**第 2、12 页，区分两种猜想。** 文献 [5]、[6] 足以说明任意初相的定义。第 12 页的 “The general lonely runner conjecture remains open” 紧接任意初相的讨论，读者容易误认这句话也涵盖平移版。Blanco、Criado 和 Santos 的[定理 1.8](https://arxiv.org/pdf/2603.24784v4#page=4)已经给出平移版反例。取十二个速度 $1,2,\ldots,12$ 时，其结果涉及连续时间门槛 $1/13$。该向量含有 $1,2$，不符合本文式（2）。本文推论 2 在指定的 443 个观测点上保证 $43/886$，推论 3 另有八个相对速度的整除条件。这两个推论都保留了速度限制。建议在第 2 页引入反例，末句明确写 *the classical, unshifted lonely runner conjecture*。

建议在第 2 页交代背景时加入下列文字，并在第一句后引上述定理 1.8。

> Blanco, Criado and Santos give counterexamples to the shifted conjecture, including one with velocities $1,2,\ldots,12$. This vector violates (2) because it contains both $1$ and $2$. Corollary 2 gives a bound of $43/886$ on a fixed grid under the congruence restrictions in (2).

**第 7 页，区分方法先例与定理的特例。** 文献 [10] 的两个向量都含 $1,2$。[11] 在第 544–564 行给出五族结论。第一、四、五族直接固定 $1,2$。第二族须从 $\{2,\ldots,9\}$ 选八项，第三族须从 $\{2,\ldots,10\}$ 选九项。若无重复，必选到 $2$，而首项为 $1$。若有重复，也违反式（2）。因此 [10]、[11] 没有一个向量属于定理 1 的方向域。它们的价值是展示点权证书，不能据此声称定理 1 包含这些结果。现稿的链接只指到结论，容易使读者找不到权重。应指向 [10] 的[证书说明与固定向量](https://github.com/CGandGameEngineLearner/goldbach-proofs/blob/9dd45a5b124e23f06e0981e2440cece81389d7ab/lean/Conjectures/LonelyRunner/TwelveStripsModuloFourHundredFortyThree.lean#L11-L25)、[11] 的[权重与上界](https://github.com/CGandGameEngineLearner/goldbach-proofs/blob/bc3c00f93ccd24ed4ec711a9be9a815e84e19197/lean/Conjectures/LonelyRunner/SimultaneousWeightedStripFamilies.lean#L37-L82)及[总权重不等式](https://github.com/CGandGameEngineLearner/goldbach-proofs/blob/bc3c00f93ccd24ed4ec711a9be9a815e84e19197/lean/Conjectures/LonelyRunner/SimultaneousWeightedStripFamilies.lean#L201-L212)。

建议在式（17）后采用以下表述，编号按现稿保留。

> The certificates in [10, 11] use point weights for direction families that fail (2). In [12], taking $h=1$ gives a test for noncoverage by comparing the total weight with a sum of bounds for prescribed positions in the family. In (17) the directions of the remaining rows are unknown. We therefore take the maximum weight in each direction and sum the $k$ largest maxima. The bound remains valid even if the maximizing rows cannot occur together.

**第 11 页，让 [14] 的作用可见。** [14] 处理九个集合注入十三个标签的情形。设 $U$ 是已覆盖部分且 $|U|\le129$，每个新集合大小为 $43$，标签 $j$ 的交叠下界为 $w_j$。用 $(z)_+=\max(z,0)$ 表示正部。把原文自然数减法写成正部后，取 $0\le h\le43$，其上界可改写为

$$
\left|U\cup\bigcup_{i=1}^9 A_i\right|
\le |U|+9(43-h)+\sum_{j=1}^{13}(h-w_j)_+.
$$

用这个写法可以看出式（20）中的基准项与超额项如何对应。令 $c=43-h$，则第 $j$ 类的新增贡献至多为 $c+(h-w_j)_+$。标签互异保证每个超额最多计一次。式（20）在首组的公共部分 $C$ 被删去以后，对余下方向重新取上界，只加最大的 $q-1$ 项。引理 12 保证整组共用这个上界。建议把第 11 页一句笼统的比较换成这层关系。另可在第 2 页指出 [3] 的证明[第 184–187 行](https://github.com/CGandGameEngineLearner/goldbach-proofs/blob/d759d8ae7f86fb3ed0bd8c0c97ad4aad35924fc8/lean/Conjectures/LonelyRunner/Grid443ThreeSurvivorsAndStrictGoodTime.lean#L184-L187)已用 [14] 得到并集至多 440，并在[第 258 行](https://github.com/CGandGameEngineLearner/goldbach-proofs/blob/d759d8ae7f86fb3ed0bd8c0c97ad4aad35924fc8/lean/Conjectures/LonelyRunner/Grid443ThreeSurvivorsAndStrictGoodTime.lean#L254-L260)调用 [4]。

可将第 11 页的比较改成以下三句。

> The nine additional sets in [14] have distinct labels, so each label contributes its excess over a common baseline at most once. In (20) the labels are directions. Removing the intersection $C$ of a group of possible first rows gives a single bound for the entire group, using only the $q-1$ largest excesses.

### 逐条核对与读者入口

| 编号 | 英文页 | 用处与处理意见 | 核对位置 |
| --- | --- | --- | --- |
| [1] | 1 | 原题询问覆盖是否存在。定理 1 给出否定答案。题面接口会同时显示动态状态，宜用题目标识及冻结命题定位。 | [题面 JSON 的 statement 字段](https://www.movan.tech/goldbach/problems/lonely-runner/api/task?lemma=L-lonely-runner-distinct-undoubled-strip-cover-at-prime-grid) |
| [2] | 2、11 | 保留。方向按 $(11,13,17,7,16,15,9,5,4,12,3,1)$ 排列时，前缀长度至多五。说明这组具体方向可消除 “a fixed list” 的歧义。 | [第 86–97 行](https://github.com/CGandGameEngineLearner/goldbach-proofs/blob/a8a8db0d87de2f782c08e732ac3fbfd6c42e85d8/lean/Conjectures/LonelyRunner/FivePrefixBoundForDistinctUndoubledStrips.lean#L86-L97) · [源码](https://raw.githubusercontent.com/CGandGameEngineLearner/goldbach-proofs/a8a8db0d87de2f782c08e732ac3fbfd6c42e85d8/lean/Conjectures/LonelyRunner/FivePrefixBoundForDistinctUndoubledStrips.lean) |
| [3] | 2 | 保留。固定三个方向并限制其余九个，保证至少三个剩余点。本文扩大方向范围，统一保证一个点。两条结论在保证的点数上有区别。 | [第 230–248 行](https://github.com/CGandGameEngineLearner/goldbach-proofs/blob/d759d8ae7f86fb3ed0bd8c0c97ad4aad35924fc8/lean/Conjectures/LonelyRunner/Grid443ThreeSurvivorsAndStrictGoodTime.lean#L230-L248) · [源码](https://raw.githubusercontent.com/CGandGameEngineLearner/goldbach-proofs/d759d8ae7f86fb3ed0bd8c0c97ad4aad35924fc8/lean/Conjectures/LonelyRunner/Grid443ThreeSurvivorsAndStrictGoodTime.lean) |
| [4] | 2 | 保留并紧接 [3]。十三块证书提供交数下界，单独引用它不足以证明三点结论。 | [第 1730–1742 行](https://github.com/CGandGameEngineLearner/goldbach-proofs/blob/200c43419f2dc3e6f3d5c2fd6bea333721905965/lean/Conjectures/LonelyRunner/Grid443ThirteenBlockCertificate.lean#L1730-L1742) · [源码](https://raw.githubusercontent.com/CGandGameEngineLearner/goldbach-proofs/200c43419f2dc3e6f3d5c2fd6bea333721905965/lean/Conjectures/LonelyRunner/Grid443ThirteenBlockCertificate.lean) |
| [5] | 2 | 背景综述。可与 [6] 合并成一句，另引反例论文更新进展。 | [第 10.3 节](https://arxiv.org/pdf/2409.20160v3#page=30) |
| [6] | 2 | 保留对初始位置的原始表述，细化到猜想 4.3。此处不使用其算法推导定理 1。 | [第 4 节，预印本第 11 页](https://arxiv.org/pdf/2009.12080#page=11) · [期刊](https://doi.org/10.1007/s00493-020-4633-8) |
| [7] | 2 | 重要。已有测度界中的第二个充分条件由定理 1 给出。取 $h=1$、$u=1$、$r=1/21$ 后修正项为零，得到 $5/9303$。保留归引和直接证明。 | [第 638–658 行](https://github.com/CGandGameEngineLearner/goldbach-proofs/blob/51373b2a8c7e13a0b953b1ec0b60f2797d63fc36/lean/Conjectures/LonelyRunner/StrictTimeFromModularStripSurplus.lean#L638-L658) · [源码](https://raw.githubusercontent.com/CGandGameEngineLearner/goldbach-proofs/51373b2a8c7e13a0b953b1ec0b60f2797d63fc36/lean/Conjectures/LonelyRunner/StrictTimeFromModularStripSurplus.lean) |
| [8] | 3 | 先前给出三个指定方向下的相位反射。本文另用交换操作分类无序行对。 | [第 6–19 行](https://github.com/CGandGameEngineLearner/goldbach-proofs/blob/4eb08e819d0be5df302e9d020cbc58b4abb3a4e1/lean/Conjectures/LonelyRunner/Grid443WindowCountAndPhaseReflection.lean#L6-L19) · [源码](https://raw.githubusercontent.com/CGandGameEngineLearner/goldbach-proofs/4eb08e819d0be5df302e9d020cbc58b4abb3a4e1/lean/Conjectures/LonelyRunner/Grid443WindowCountAndPhaseReflection.lean) |
| [9] | 6 | 保留按重数计算私有点的方法。[9] 的对象是折叠时间类。本稿中 31 的初步界可直接数出，提升到 33 依赖引理 5。 | [引理 4.1 及其证明](https://arxiv.org/pdf/2609.02604v2#page=10) |
| [10] | 7 | 两个固定向量的点权证书。说明与式（2）的冲突，将落点前移三行。 | [第 11–25 行](https://github.com/CGandGameEngineLearner/goldbach-proofs/blob/9dd45a5b124e23f06e0981e2440cece81389d7ab/lean/Conjectures/LonelyRunner/TwelveStripsModuloFourHundredFortyThree.lean#L11-L25) · [源码](https://raw.githubusercontent.com/CGandGameEngineLearner/goldbach-proofs/9dd45a5b124e23f06e0981e2440cece81389d7ab/lean/Conjectures/LonelyRunner/TwelveStripsModuloFourHundredFortyThree.lean) |
| [11] | 7 | 同时处理若干方向族。分别定位计权机制与[方向族的量词](https://github.com/CGandGameEngineLearner/goldbach-proofs/blob/bc3c00f93ccd24ed4ec711a9be9a815e84e19197/lean/Conjectures/LonelyRunner/SimultaneousWeightedStripFamilies.lean#L544-L564)。 | [第 37–82 行](https://github.com/CGandGameEngineLearner/goldbach-proofs/blob/bc3c00f93ccd24ed4ec711a9be9a815e84e19197/lean/Conjectures/LonelyRunner/SimultaneousWeightedStripFamilies.lean#L37-L82) · [源码](https://raw.githubusercontent.com/CGandGameEngineLearner/goldbach-proofs/bc3c00f93ccd24ed4ec711a9be9a815e84e19197/lean/Conjectures/LonelyRunner/SimultaneousWeightedStripFamilies.lean) |
| [12] | 7 | 将相位分区后，比较点权总和、各位置的上界与未覆盖点的容许权重。取 $h=1$ 后可与式（17）直接比较。 | [第 3–20 行](https://github.com/CGandGameEngineLearner/goldbach-proofs/blob/26c66a752d0815473250c879022ad53a2dac85b4/lean/Conjectures/LonelyRunner/WeightedPhaseCellsForMultipleSurvivors.lean#L3-L20) · [源码](https://raw.githubusercontent.com/CGandGameEngineLearner/goldbach-proofs/26c66a752d0815473250c879022ad53a2dac85b4/lean/Conjectures/LonelyRunner/WeightedPhaseCellsForMultipleSurvivors.lean) |
| [13] | 9 | Sylvester 二生成元缺口公式的现代出处。本文已给出短证明，保留一条简短的历史归引即可。 | [预印本定理 1.1](https://arxiv.org/pdf/1809.09360#page=2) · [期刊](https://doi.org/10.1007/s00233-018-9989-3) |
| [14] | 11 | 标签互异与超额求和的先例。建议补上与式（20）的对应，并在 [3] 处交代它的使用。 | [第 5–13 行](https://github.com/CGandGameEngineLearner/goldbach-proofs/blob/6b871f82cb750bd1fc64a8f815ee15d70c084754/lean/Conjectures/LonelyRunner/NineBlocksOverlapCoverBound.lean#L5-L13) · [源码](https://raw.githubusercontent.com/CGandGameEngineLearner/goldbach-proofs/6b871f82cb750bd1fc64a8f815ee15d70c084754/lean/Conjectures/LonelyRunner/NineBlocksOverlapCoverBound.lean) |

### 链接与书目检查

从实际 PDF 读取每个正文引文的目标页和纵坐标，再与文末编号的文字坐标逐一对齐。16 个落点依次为 1、1、2、3、4、5、6、7、8、9、10、11、12、13、2、14，与网页一致，没有空引文或错号。16 处引文都跳到第 15 页。文末可点击区域仅包含题号、文件名、arXiv 标识或 DOI，编号和题名没有外部链接。黑色排版也未提示可点击的位置。PDF 阅读器若只显示整页，多个跳转可能看起来完全一样。

本轮匿名请求中，题面、两篇 arXiv 摘要、两个 DOI 和 [2] 的 GitHub 页面返回成功。另八个 GitHub 网页请求超时。超时不能判作永久失效。上表为每份 Lean 引用提供带行号的页面和原始文件两个入口。

自行概括的英文标题宜标成描述，避免被当作期刊论文的正式题名。打印版也应能依照条目找到对应版本。

## 第三轮审稿意见

**2026 年 12 月 16 日，建议小修后复核。** 审读对象为提交 原版本 的 Le Cao 英文稿及复算包。本节使用该版 15 页 PDF 的页码与文献编号。小修后的英文稿及[逐项修订记录](../worklog/2026-12-14-runner-prime-grid.md#英文稿第三轮小修)另列。

### 给编辑的判断

定理 1 同时处理式（2）允许的全部十二元方向组及任意独立平移。论文最有价值的部分，是把逐对稳定性转化为至少 33 个私有点，再以同方向候选的公共交集控制整组后续选择。推论 2 与定理 1 等价，推论 3 还需要八个相对速度的整除条件。建议按有限循环群上的计算机辅助非覆盖定理评价本文。

首轮指出的复算入口和第二层清单问题已有修复记录。本轮核对了修订包、原始记录并另做定向复算，未发现推翻定理 1 或两个推论的错误。仍建议作者补明三个细节，便于读者在脱离原程序和原排版时检验结果。以下不把数值抽查当作对四项搜索的独立穷尽证明。

### 建议在投稿前处理

**1. 第 11–12 页，表 5 的计数还依赖分组约定。** 式（20）对任意符合条件的组都成立。正文给出跨度上限，但没有唯一指定分组。以第 9 页使用的基对 $I,A(3,127)$ 为例，首批候选的方向为 4，增益为 43，偏移从 225 起连续出现。取 225 到 230 或只取 225 到 229 都符合“跨度至多 5”。在同一批 8,290 个可能首行上，从左到右按跨度 5 尽量取满得到 2,563 个初始组，按跨度 4 尽量取满则有 2,789 个。这里只比较二分前的组数。这会影响表 5 的逐项复现，未发现它造成漏搜。

建议在引理 13 的证明中注明实际算法。从首个尚未处理的位置起取符合条件的最长连续前缀，遇到第一个不符合条件的候选即停止。根层跨度上限为 5，后续层的偏移必须位于首偏移到首偏移加 11 的闭区间。二分时左半段长度向下取整，先处理左半段。表 5 的组数按实际进入 `roll` 或 `whole` 的次数统计，包含二分产生的子组及降低截断值后的重试。对应根层操作与计数位置。

**2. 第 3、8–9 页，补出首行作为点集时的仿射对称性。** 式（5）已给出参数的反射和交换。要让读者直接从点集理解摘要中的“938 个仿射轨道”，可在式（5）后证明保持 $I$ 的仿射变换只有两个。若 $f(x)=ux+v$ 且 $f(I)=I$，则

$$
|I\cap(I+u)|=|f(I)\cap f(I+1)|=|I\cap(I+1)|=42.
$$

对 $0\le s\le442$，该交数是 $\max(0,43-\min(s,443-s))$，其中 $s=[u]_{443}$。于是 $u=\pm1$，相应的 $v$ 为 0 或 42。先指定哪一行归一化，再允许交换，恰好得到文中的四种操作。这样便说明了从参数分类到实际无序点集对分类的依据。

**3. 第 14 页，明确随稿提交的复算包版本。** 成稿 PDF 内有一份 ZIP，内容和单独提供的压缩包相同。按 AMS 源稿编出的 16 页校样没有内嵌附件。附录 B.1 仅给出压缩包文件名。若编辑部仅转交重排稿，审稿人将缺少复核四项计算的输入。建议在投稿时单列补充材料，在附录注明文件名和 SHA-256，并说明原排版的 PDF 可从附件面板取出该包。待有稳定存档地址再补链接。已核对的摘要为 `0bfe8b90557fc28853f654470dfac8448c13085987dcbba0b83b1f18e609605c`。

### 引文和数学陈述

- 第 2 页对平移版的限定准确。[文献 8 的定理 1.8](https://arxiv.org/pdf/2603.24784v4#page=4)涵盖十二个速度 $1,\ldots,12$，其中 $1,2$ 违反式（2）。推论 2 的开弧长度为 43，端点不计入时最多含 43 个整数点。取 $\theta_i=-(t_i+21)/443$ 就能恢复指定窗口。第 12 页关于经典猜想的措辞已消除上轮歧义。
- 可在推论 3 前更完整地比较[文献 3 的受限方向族](https://github.com/CGandGameEngineLearner/goldbach-proofs/blob/d759d8ae7f86fb3ed0bd8c0c97ad4aad35924fc8/lean/Conjectures/LonelyRunner/Grid443ThreeSurvivorsAndStrictGoodTime.lean#L230-L248)和[文献 9 的测度界](https://raw.githubusercontent.com/CGandGameEngineLearner/goldbach-proofs/51373b2a8c7e13a0b953b1ec0b60f2797d63fc36/lean/Conjectures/LonelyRunner/StrictTimeFromModularStripSurplus.lean)。沿用推论 3 的速度条件，若任意平移至少留下 $h$ 点，每个 $u\in E$ 至少属于 $h$ 个 $E_j$，于是 $\sum_j\mu(E_j)\ge h\mu(E)$，得到 $5h/9303$。文献 3 在特殊方向族给出 $h=3$ 和 $15/9303$。本文在更广的方向域保证 $h=1$ 和 $5/9303$。这一句能让读者同时看出适用范围和常数的差异。
- 第 6 页的关键矛盾成立。若每行至多有 32 个私有点，则超出重数二的总量至多为 14。集中到 10 与 4 得 $P\le138$，而检验 A 给出 $P\ge139$。第 7 页已解释文献 12、13 的方向族为何与式（2）不相容。第 11 页也已给出文献 5 的九集合上界与式（20）的对应。目前的引文足以支持这些比较。

### 独立抽查及范围

**检验 A，第 4–5 页。** 从点集直接检查五次相交条件，重建 707 个基对，另枚举表 2 的最后两行。得分 12 的四元组为零，得分 11 的唯一记录由 $(1,0),(127,140),(64,346),(126,253)$ 给出。对 $n=7,8,12$，式（10）左侧依次为 25、32、57。只有八行目标需要式（11）。20 个候选中有 8 个得到 25，12 个得到 26，均小于 29。这组小例子可供读者检查程序对式（9）至（11）的理解。其余分数层沿用完整运行记录。

**检验 B，第 8、13 页。** 由留存的 37 个位置集合重新生成候选，逐点构造窗口并按方向、偏移重做整数计权。三个跨度的 58、196、799 个分支全部被排除，最小严格余量分别为 104、11、1。最紧的一例为

$$
b=42,\qquad S=\{1,2,3,4,21,22,38,39,40,41\}.
$$

共有 767 个候选，所选外点为 352。固定 $A(109,228)$ 后余下 706 个候选。按独立复核的排序，在第 29 次检查时，式（17）左侧为 2,038,292，右侧为 2,038,291。这里全用整数，差 1 已足以排除该分支。此次没有重新搜索第一层的 833,975,341 个集合。

**检验 C、D，第 10–12 页。** 选择论文举例的第 0 号代表和原记录中 $q=8$ 层检验组数最多的第 474 号代表。独立按外点的归属构图，用点和方向冲突的补集生成邻接关系。对两个图都搜索了七团，并重新计数候选首行。

| $(d,t)$ | 顶点 | 无向边 | 七团 | 可能首行 | 抽查式（20）的组次 |
| --- | ---: | ---: | --- | ---: | ---: |
| $(3,127)$ | 14,248 | 3,904,450 | 无 | 8,290 | 45,233 |
| $(7,347)$ | 13,760 | 3,659,881 | 无 | 10,398 | 88,333 |

在这两个代表上，给原 D 程序的副本增加检查后复跑。对 $q=5$ 的全部组和 $6\le q\le9$ 各层序号为 257 的倍数的组，从原窗口重建公共部分，扫描全部显式后缀并逐方向重取最大值。133,566 次直接比较均与提前停止算法相符，其中 124,700 次不满足式（20）。还核对了 585,591 次降低截断值后重建的列表，原前缀均保持不变。两份最终记录与原记录逐字节一致。该项复跑共用原递归框架，只独立重算所抽上界。其余 936 个代表未复跑。

**复审标准。** 请在下一稿给出分组及计数约定，补上首行对称性的短证明，并核实单独交付的补充材料与附录中的摘要一致。以上建议不要求改变定理或重新选择搜索参数。操作记录见[第三轮英文稿审查](../worklog/2026-12-14-runner-prime-grid.md#第三轮英文稿审查)。
