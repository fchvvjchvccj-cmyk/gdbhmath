# 素性证书与双栈计时的公开先例和代码来源

整理　**Le Cao**　·　[首页](../README.md) · [总索引](README.md) · [专题综述与选题](contents/overview.md)

2026-12-15 · 用于 ITP 选题和作者核对 · [项目拆题记录](worklog/2026-12-12-faster-uniform-bit-race.md) · [研究台原题](https://www.goldbach.tech/problems/prime-certificates/api/task?lemma=L-prime-certificates-faster-uniform-bit-race)

## 一、哪些主张经得起查重

本轮围绕拟投 ITP 的素性证书工作，按定理、算法和源码三层比对。结论按能查到的证据给出。没有把文件数量、通过编译的次数或检索命中数换算成原创比例。

| 拟写入论文的主张 | 查重结果 | 建议 |
| --- | --- | --- |
| 首次用 Lean 证明素性判定属于 P | 有更早的 Lean 合并记录，HOL4 也有先例 | 删去首次，明确比较两种机器语义 |
| 首创一次求出所有 $g^{m/q}$ 的分治 | RSA 累加器有同构算法、博客和可运行代码 | 引用 RootFactor，单列在加法链上证明的显式步数 |
| 首次找到两项 CM 费用共同的最低路径 | 研究台另一位提交者已给出含唯一性的证明 | 作为已有引理，另外说明费用上下界、取等族和调用位置 |
| 给出同一对固定双栈程序、首次停机时钟和全输入正确性 | 基础程序和若干分项可追溯。完整组合有模型差异 | 明写一位证书的含义，分开原始程序、编译、计时和总装 |
| 同时消去期望制证与最坏核验的任意固定加性误差 | 本轮未定位到独立、同模型、同量词的完整外部定理。协作仓库已有相同源码 | **最值得优先复核的联合成果**。提交前逐项确认贡献，暂不声称个人首创 |
| 已赢得双栈竞速，或已证明最小通用测试集 | 前者缺达标机器的严格时间界，后者仍是待证问题 | 均不列作完成结果 |

这里的“同模型”要求读带方向、结束标记、指令和收费规则一致。“同量词”还要求程序在输入前固定，正确性覆盖所有长度，计时分别覆盖每个足够长的素数和每个同位长输入及其预算内的每一份证书。一个模型上的多项式上界无法给出另一个模型上的逐步常数。

## 二、先分清代码来源

核对了主项目的历史提交、研究台公开提交、协作库和汇编版。协作库指本机 ，汇编版指  的 原版本。两者均按内部材料使用。目录名和搜索引擎旧快照中的 Public 字样不能证明公开时间。查重时 GitHub 仓库接口返回汇编版为 private。

### 同一份文件在不同版本中的位置

用  比较提交中的 Git 对象。下表每行同名文件在协作库 原版本 与汇编版 相关记录中的 blob 均相同。下列路径省略 `BitRace/`，除第一行及最后一行外还省略 `Replay/`。表中为对象号前缀，按文件顺序排列。

| 文件 | 相同的 blob | 协作历史 |
| --- | --- | --- |
| `ABCD.lean` | 原版本 | 原版本，总装 |
| `BufferSavings.lean` | 原版本 | 原版本，失败路径延迟写出 |
| `Flat.lean`、`Pumping.lean`、`Shortcut.lean`、`StackSaving.lean` | 原版本、原版本、原版本、原版本 | 原版本，制证端 |
| `Live.lean`、`VerifierSaving.lean` | 原版本、原版本 | 原版本，核验端 |
| `SharpCM.lean` | 原版本 | 原版本，费用界 |
| `Budget.lean` | 原版本 | 原版本，联合接口 |

以上 **10 个抽查文件**有共同来源。它们是同一协作链上的成果，不能按两套独立证明计数。Git 记录能说明哪个版本中已有代码，无法单独认定构思者、现实身份、学术署名或不当使用。提取独立论文时应保留来源，核实构思、实现、整合和复验各自的贡献及公开许可。

另有两条应分开记录的来源。

- 协作库 原版本 导入 A、B、D1–D3 和旧判定机，原版本 对接机器定义。两笔署名均为 。比对 `FasterUniformBitRace/Uniform` 子树，导入版与汇编版同为 原版本。`FirstHalt.lean`、`OneBitPair.lean`、`Reduction.lean` 与对接版逐字相同。导入记录只证明来源链的一段。
- 协作提交 原版本 加入三类核验时限和重放归约。`BitRace/EF/VerifierSplit.lean` 和汇编版同为 原版本。此提交采用本地占位作者名，需要结合工作记录确认署名。`ReadCost.lean` 在 原版本 和汇编版的对象号不同，不算入上表。

这个示例核实联合接口的源码，无法验证其传递依赖。

### 研究台已经公开的自身成果

| 可复核公开版本 | 和本地版本的关系 |
| --- | --- |
| [统一多项式程序对，12 月 12 日](https://github.com/CGandGameEngineLearner/goldbach-proofs/commit/2b9d6cbc9a997d041c08d15319cf00d916f06488) | 与主库 原版本 的入口 原版本 和 23 个辅助文件的子树 原版本 相同。汇编版同名入口未变，辅助目录换成了本地 原版本 的 26 文件版 原版本。原公开版本的核验记录不能自动覆盖优化版 |
| [Lucas 共享幂，12 月 12 日](https://github.com/CGandGameEngineLearner/goldbach-proofs/commit/6350cdb66ab5564ea282f7a1b9737e0ddf17cac0) | 主库 原版本、研究台公开文件、汇编版 `UpperLucasSharedPowers.lean` 均为 原版本。详见[原始工作记录](worklog/2026-12-12-lucas-shared-powers.md) |

两笔公开记录均署名 ，可用于说明已有工作和复用范围。研究台公开文件、同源镜像、改写导入路径和后续论文的贡献应分别交代。Git 作者日期、平台收录日期和首次可公开获取的时间也应分列。

### 其他提交者已完成的相邻命题

直接核对了[研究台公开目录](https://github.com/CGandGameEngineLearner/goldbach-proofs/tree/main/lean/Conjectures/PrimeCertificates)。下面按重合程度排列，同题或同一证明思路不直接推断复制关系。

| 公开证据 | 与本项目的交集和差异 |
| --- | --- |
| [zhilizeng6648 的最低路径](https://github.com/CGandGameEngineLearner/goldbach-proofs/commit/27f9e720412f6d7de7fec2966ada3b46516f6d6f) | 一条贪心路径对 $k=0,1$ 两项都严格优于其他合法路径。覆盖 `CMPath.lean` 中相应的共同最小值结论，且给唯一性。项目还处理一般参数、递推界、严格比较及接入两项时限 |
| [zhilizeng6648 的未读后缀](https://github.com/CGandGameEngineLearner/goldbach-proofs/commit/7fe506da4544555b81795a9830f6f21838274cd0) | 向整数追加自身得到合数，推出接受时间至少为 $b+2$。`accepted_read_cost` 还借助接受证书必须在预算内，把证书延长到超预算串，合得 $b+\lvert c\rvert+3$。后者多用一个条件 |
| [随机查询下界](https://github.com/CGandGameEngineLearner/goldbach-proofs/commit/07a4f56807ff10fc824b1ae2e06b6bb49f568565)和[素数子立方分类](https://github.com/CGandGameEngineLearner/goldbach-proofs/commit/416359236a9e7a5482e2bc51e67fb1bd57809e89) | 位查询、随机种子和不可区分性相关。查询次数没有计入双栈移动、输出和重试，无法直接移用为完整时钟 |
| [Pratt 表长度](https://github.com/CGandGameEngineLearner/goldbach-proofs/commit/585160c7eb6c7d8eb86de53350baffec904dc225)和[Pocklington 共用底数尾界](https://github.com/CGandGameEngineLearner/goldbach-proofs/commit/2a852a04ab1f73bce0b3385918b1e6773b790835) | 前者给二次存储界，后者控制抽样失败。证书长度、抽样次数、逐指令生成和核验费用应分开比较 |

### AKS、素性证书与重放

最直接的外部先例是 [Cslib Frontier PR 1902](https://github.com/cslib-community/cslib-frontier/pull/1902)。GitHub 记录显示它于 2026-10-31 合并。[合并版本第 47 行](https://github.com/cslib-community/cslib-frontier/blob/4bc2a0c862ca62e0fdacb23cb85c291c88fd70e0/Complexity/Computability/Complexity/Problems/Primes.lean#L45-L55)声明 `primes_mem_P`。[库文档](https://www.cslib.io/cslib-frontier/CslibFrontier/Computability/Complexity/Problems/Primes.html)明确从字长随输入增长的 Word RAM 上的 AKS 推至多带图灵机的二进制 P。更早的 [HOL4 形式化](https://trustworthy.systems/publications/abstracts/Norrish_Chan_21.abstract)也处理了正确性和多项式费用。

也排除了两个容易误判的命中。[一个名为 aks_primes_in_p 的声明](https://github.com/primaryhosting/brockian-mathematics/blob/627df338a59c675e653359c9990c0ac32c54ea53/aristotle/best_proofs/CS_aks_primes_in_p.lean#L86-L88)只陈述素性与多项式恒等式的等价，未量化运行费用。[另一个 AKS 项目所查版本](https://github.com/Eejil/CAP-AKS_primality_test_project/blob/f3b69fa053e8e715141eeb9a4df839498504c962/CAPAKSPrimalityTestProject/AKS_proof.lean#L116-L155)的证明仍有 `sorry`。两者都未计作完整的复杂度证明。

本项目可以对照展示的是低位先读、两个二元工作栈、独立的生成与核验程序、首次停机计时，以及恶意证书也须停机。D3 基线在素数上发出一位 `[false]`，核验端自行判定素性。这一位只标记格式。该例证明模型中存在满足正确性条件的程序对，尚未展示靠证书节省判定费用。

还应区分三类已经成熟的工作。

- **具体或递归证书。** [Isabelle 的 Pratt 证书](https://devel.isa-afp.org/entries/Pratt_Certificate.html)、[Reservoir 的 PrimeCert](https://reservoir.lean-lang.org/贡献者/PrimeCert)、[Lean 的 hex-primality](https://github.com/leanprover/hex-primality/blob/main/README.md)和 [Hexagon 的具体强伪素数与 Pratt 核验记录](https://hexagonmath.org/2612.00480v3)均提供直接比较材料。要逐项看它们核验的是特定数、通用证书格式，还是包括生成端在内的机器。
- **重放非确定选择。** [Cslib 的 NP 等价证明](https://www.cslib.io/cslib-frontier/CslibFrontier/Computability/Complexity/Classes/NP/Nondeterministic.html)已有把选择编码成证书、再重放接受路径的构造。项目可比较的细节有可变长前缀码、失败叶成本、未读尾串怎样拒绝，以及逐条路径的精确计时。
- **重试成本。** 独立重启下，单次平均成本除以成功概率是标准更新方程，可对照[带重置成本的推导](https://skckenneth.github.io/writing/when-starting-over-finds-the-target-faster/)。`Deferred.one_bit_gain` 的证明负担在于合法地延迟输出，让成功时钟和输出不变、每次失败少写一位。成功率为 $s>0$ 时，收益 $(1-s)/s$ 随后由重试恒等式给出。

### Lucas 共享幂跨领域重合

[Alin Tomescu 的 RSA 累加器技术笔记](https://alinush.github.io/rsa-accumulators)在预计算全部成员见证一节解释了 RootFactor。[2022 年的 Rust 源码](https://github.com/dignifiedquire/rust-accumulators/blob/2270193e589a51c2020d690305999f517efe3336/src/math.rs#L83-L117)有直接可读的 `root_factor` 实现。两边对象的对应关系如下。

1. 令 $Q$ 是互异素因子集，$r=m/\prod_{q\in Q}q$，从 $g^r$ 开始。
2. 把集合拆成 $A,B$。左边的底数取当前底数的 $\prod_{q\in B}q$ 次幂，右边用 $\prod_{q\in A}q$。每次都乘入另一半的因子。
3. 到单点 $q$ 时，恰好只缺这一项，叶子就是 $g^{m/q}$。这解释了两个领域里看似不同的术语为什么给出同一递归。

项目[公开定理](https://github.com/CGandGameEngineLearner/goldbach-proofs/blob/6350cdb66ab5564ea282f7a1b9737e0ddf17cac0/lean/Conjectures/PrimeCertificates/UpperLucasSharedPowers.lean)在 $m>0$、$\prod Q\mid m$ 时构造从 1 出发、同时包含 $m$ 和全部 $m/q$ 的一条加法链，新增项数至多 $4\,\mathrm{size}(m)(\mathrm{size}(\#Q)+1)$。这里可精确比较链的定义、额外目标 $m$ 和常数。尚未排除已有文献或代码给出相同乃至更优常数。这个上界也不含逐位乘法和栈搬运费用。

## 四、固定开销消除还剩什么可写

`BitRace/Budget.lean` 的 `StackSaving.frozen_iff_constant` 将[原竞速目标](https://www.goldbach.tech/problems/prime-certificates/?lang=en)等价地改写为以下存在命题。存在一对满足全部正确性要求的固定程序、起点 $b_0$ 和固定自然数 $C$。对每个 $b\ge b_0$ 同时满足

$$
\begin{aligned}
  G(p) &\le U(b)+C &&\text{对每个 } b \text{ 位素数 } p,\\
  v(n,w)&\le V(b)+C &&\text{对每个 } b \text{ 位整数 } n \text{ 及每个预算内的 } w.
\end{aligned}
$$

$U,V$ 是题设两类最低费用。$G$ 计入全部失败重试，$v$ 计到首次停机，含拒绝。由弱界回到严格界时，允许换一对编译后的固定程序并提高起点。栈数、栈字母表及计费方式保持原样。不能让 $C$ 随位长增长，仍需构造满足弱界的机器。

| 组成部分 | 可查的早期思路 | 本项目具体要证明的差异 |
| --- | --- | --- |
| 成功路径一定用栈 | [Schützenberger 定理，综述定理 3.2](https://adamczewski.perso.math.cnrs.fr/Chapter25.pdf#page=8)排除素数的无限自动子集。[公开问答](https://math.stackexchange.com/questions/1193110/prove-that-the-language-binp-mid-p-textis-prime-is-not-regular-pri)讨论了相关的重复块方法 | 在低位先读、随机带恰好耗尽的语义中，用前缀码完备性覆盖可接受路径。对 $N$ 个状态给出 $\max(3,N+1)$ 的位长起点 |
| 省掉首个栈操作 | [Gforth 手册](https://www.complang.tuwien.ac.at/forth/gforth/Docs-html/Stack-caching.html)已有多状态栈缓存 | 首次弹空的结果已知，首次压入的位可暂存在有限控制中。证明输出、选择串和正确性保留，成功叶至少省一步，失败叶不变慢 |
| 把逐路径节省转成期望 | 前述重启公式 | 设成功质量为 $s$，加权总成本至少减少 $s$，再除以 $s$ 得每次成功至少节省一步。此处和延迟一位写出是两种构造 |
| 核验机也能消去固定误差 | 有限状态重复、未读后缀扩展 | 拒绝路径可提前停止。固定整数后，未用栈前缀只需控制状态、剩余整数位置和证书结束标志，至多 $2N(b+1)$ 种。对够长前缀构造仍在预算内的证书，迫使运行越过假设时限，进而排除不用栈的最慢路径 |
| 同时得到两条严格界 | [Isabelle 多带机加速](https://isa-afp.org/browser_info/current/AFP/Multitape_Alphabet_Enlargement/Wrap_Speedup.html)允许扩大字母表。[固定字母表和带数的反例](https://cjtcs.cs.uchicago.edu/articles/2012/7/contents.html)针对一般乘性线性加速 | 这里处理特定证书问题、固定字母表、有限控制可扩张、固定加性误差。需要在同一对程序上依次完成两端改写 |

**论文要给出的代价。** `StackSaving.save_bounded` 给出的制证构造省 $d\ge1$ 步时使用 $10^d N$ 个状态，起点可取 $\max(3,10^{d-1}N+1)$。消去 $C$ 并得到严格界可取 $d=C+1$。这是制证端该构造的成本，不代表任何实现都需要这么多状态，也不能据此宣称实测提速。

**判断。** 公开材料能解释上述多个构件。本轮最值得继续验证的部分，是在同一机器语义下结合随机叶的完备性、两类路径的不同省步论证和联合等价。没有据此判定世界首次。文稿应同时展示反向归约用到的全部条件、一个能实例化的例子，以及由哪些协作者完成了各项证明。

### 核验测试集

`BitRace/EF/VerifierSplit.lean` 的 `verifyAt_iff_all` 和 `verifyAt_iff_short` 已把 $b\ge65$ 时的预算内核验时限，分别化为所有串和所有长度不超过 $V(b)-2$ 的串。每个短长度都要保留，因为提前读到结束标记能改变分支。

若继续研究对所有正确机器都有效的最少非自适应测试数，已有的位反转配对可追溯到 [Hammersley 点集的二进矩形性质](https://magazine.mcs.cmu.edu/math/2020-issue/discrepancy-and-holes/)和 [2018 年的 Gist 示例](https://gist.github.com/BattleAngelAlita/ecdfd44f2937b17df2c6cea741833a87)。[有序覆盖阵](https://arxiv.org/abs/2208.01410)也是对应检索词。能覆盖给定长度的两带前缀，仍需另证提前读空、最后停机一步、短串和所有正确机器下的最小性。本轮将此前讨论的精确计数保留为猜想。

### 光滑余因子与连续模平方

[第 5.2–5.3 节原始笔记](worklog/2026-12-14-lucas-blend.md)明确借用了 [Caruso 等的 $p$ 进分段和二分求和](https://arxiv.org/abs/2106.09315)。还有 [FLINT 算法手册](https://flintlib.org/doc/algorithms/p-adic/exp-log.html)可对照。值得分别评估的内容是二次代数中的转移、精度选择和双栈排程。

原文是纸面排程加算术回归。令 $R$ 为模数除尽所有不超过 $b$ 的素因子后的余数，$r=\lceil\log_2 R\rceil$。对 $d=O(b)$，原文给出 $O(b^2\log(b+1)+dr^2)$。当 $d=\Theta(b)$ 且 $r=o(b)$ 时可推出次三次上界。大素数输入上 $r=b$，同一估计仍是三次。不要将这条估计列成全输入的次三次 Lean 定理。

### 光滑移位素数与快速位运算

[12 月 15 日的解析附录](worklog/2026-12-15-screen-shift.md)针对固定 $\beta>(3/8)e^{-5/16}$ 给出 $P^+(p-1)\le Y^\beta$ 的区间正比例下界，并附加多个小因子的条件。它使用 [Pascadi 的分布结果](https://arxiv.org/abs/2505.00653)，另列 [Lichtman 的门槛](https://arxiv.org/abs/2211.09641)作比较。

另有直接影响优先权的公开手稿。OpenAI 标注日期为 2026-09-24 的[第 011 族引言及具体公式](https://github.com/openai/math/blob/0a7d702ba75db81ba09de7600adeefcd637588c1/preprints/The-Poisson-Dirichlet-Law-for-Prime-Predecessors-September-24-2026/build/sections/01-introduction.tex#L78-L112)声称对每个固定 $u\ge1$ 都有 $\#\{p\le x:P^+(p-1)\le x^{1/u}\}\sim\pi(x)\rho(u)$。若采用该结果，取 $u=1/\beta$（$0<\beta\le1$），在 $Y$ 和 $Y/2$ 两端按同一阈值 $Y^\beta$ 作差，主项为 $\rho(1/\beta)Y/(2\log Y)$。下端的尺度常数可用略微增减的固定指数和 Dickman 函数的连续性处理。**单独的正比例结论已经有更强的公开主张。** 本轮未独立核验该手稿的证明。附加小因子条件也应与它的联合分布结论逐项比较，尚不能据此主张独创。

可以另行考察项目避开完整极限定律的推导和对算法的作用。[统一制证报告](worklog/2026-12-15-screen-order.md)中的约 $3.13718$ 是另一种快速位运算模型下的纸面指数，仍需独立复核。它不提供本题两台固定双栈机的严格时钟。

## 六、复查范围和限制

查重采用公开术语和已公开任务名检索，内部文件只在本机对照，未上传到第三方查重服务。可按下表交叉复查。

| 渠道 | 查询或对照方式 | 判读 |
| --- | --- | --- |
| GitHub 代码、提交、PR、Issues、Discussions 和研究台 | `UpperUniformPolynomialPair`、`UpperLucasSharedPowers`、`FasterUniformBitRace`、`primes_mem_P`、`linear_speedup`，再查公开仓库目录和提交 | 代码索引连已公开的统一程序对也曾返回零条。已直接读取相应文件，不用零命中判定首发 |
| 形式化生态与问答 | Mathlib、Cslib、Isabelle AFP、HOL4、Reservoir、[Lean Zulip 的算法费用讨论](https://leanprover-community.github.io/archive/stream/217875-Is-there-code-for-X%3F/topic/Reasoning.20about.20Algorithms.html)、[Proof Assistants 问答](https://proofassistants.stackexchange.com/questions/1976/can-proof-assistants-reason-about-complexity-of-programs/2016) | 对照声明的前提、机器、输入编码、计费单位及结论。题名或仓库描述不够 |
| 实现、博客、手册、Gist 和跨领域术语 | `all membership witnesses`、`root_factor`、`stack caching`、`fixed alphabet speedup`、`Hammersley`、`ordered covering arrays`、中文“素性证书 双栈 核验” | 跨领域最强的算法重合来自累加器。中文索引和讨论区的覆盖都有限 |
| AI 数学公开记录、资料归档及专利 | OpenAI 数学源稿、[社区跟踪记录](https://mathcommunity.github.io/oai-math-revised/papers/The-Poisson-Dirichlet-Law-for-Prime-Predecessors-September-24-2026/)、Hexagon、[Zenodo 原根形式化](https://zenodo.org/records/23653561)、[专利中生成素数的实例](https://patents.google.com/patent/US12284278B2/en) | 区分原始声明、自动索引、特殊数族和任意给定输入的制证任务。专利仅作技术比对 |
| 传统材料 | 期刊、会议、预印本、综述及其源码 | 部分检索接口受限，使用公开网页、源文件和作者页面交叉核对。未取得全文的材料不用于排除同定理 |

检索中 grep.app 返回 HTTP 429，专用文献检索接口返回 HTTP 403。改用 GitHub 接口、公开网页及原始文件交叉核对。本轮未覆盖其他课题的全库查重、所有历史分叉、非公开聊天、未公开稿件及未索引内容。没有执行全库相似度统计、重编整个 Lean 工程或重新核验各版本的公理依赖。截图所列文件数和整库验证状态没有作为本报告的判据。

**投稿准备顺序。** 先由协作双方核对上表分工和公开范围。再固定一份能独立复验的最小版本，单独检查 `frozen_iff_constant`、`save_bounded`、`verifyAt_iff_short` 和 `fixedPairABCD` 的声明、假设及公理依赖。最后用同一份版本展示一个完整例子，明确已消除的固定开销和仍缺少的严格竞速界。
