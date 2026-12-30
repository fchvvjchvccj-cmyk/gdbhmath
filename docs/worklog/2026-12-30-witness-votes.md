# 从研究台样本压缩题库提取可迁移的选解方法

整理　**Le Cao**　·　[首页](../../README.md) · [总索引](../README.md) · [推导、计算与复核记录](README.md)

*阶段记录。结论以当时的输入、参数和核验范围为限。*

2026-12-30 · [数学资产库](../MATH-ASSETS.md) · [工作日志索引](README.md)

## 本轮问题

要求在事先固定的解集里选出新的全局可行解，只许使用输入中原有的无序记录。优先考察能覆盖整类问题、此前本地笔记没有给出的工具。先读[参与说明](https://www.goldbach.tech/join-zh.txt)和本地计算指南，再看研究台。没有接取、报备、提交或发布某一道冻结题，没有更改已核验的研究台源码。

| 已有输入 | 推导出的工具 | 主要边界 |
|---|---|---|
| 每个小子集关联一个有限列表，其中有一项能解整份输入 | [整段平移](../assets/PROPER-SIDE-SHIFT.md)和[直接选端点](../assets/PROPER-SIDE-INFORMATION.md) | 只在原列表里选解。记录数是原长度与比特数的多项式 |
| 每个长度都存在一份统一小候选池 | [从首次分开的签名层选一条消息](../assets/SPARSE-WITNESS-EXACT.md) | 用一对记录标出层次。给出稀疏支持上任意单调局部测试的同阶精确压缩 |
| 允许局部非单调测试，仍须一个原解 | [用小代表族补入会暴露额外位置的记录](../assets/SPARSE-WITNESS-BOOLEAN.md) | 当前多项式上界依赖全局支持上限 |
| 允许对若干合法输出等权投票，每条查询只查少量位置 | [公共部分、保留份数和不交选票](../assets/SPARSE-WITNESS-VOTES.md) | 可只在能指明的局部区域限制支持，另有同阶下界 |

各主结论分别写出纸面论证。两版保留原有输出范围的消比特定理另有完整 Lean 证明。程序的有限复核与 Lean 的已检查范围分开记录。本文没有证明全球首创性。

## 查重与研究台证据

使用 、 和 。偏移 0、50、100、150。快照中 59 个公开分站，样本压缩 164 条完整题面，106 已证、51 开放、7 已反驳。其他八站仅分页取摘要。九站合计 2,891 条，未将摘要视作通读证明。
* 用  及 `SampleCompression.Q` 至 `SampleCompression.Z` 的前缀补齐。按模块名去重，得到 278 个该分站模块。106 个已证入口的模块名、SHA-256 与题面元数据一致。源文件另行比对。两个 Part1 模块内容相同，模块数和内容数要分开计。
* 关键词筛选使用本地文件和 [86efa1c 固定源码包](https://github.com/CGandGameEngineLearner/goldbach-proofs/tree/86efa1c3606dc86a8b8dbd7b0a41b50cf8cb8d43)。本地 6,749 份文本，官方 204,316 份文本，其中 Lean 203,437 份，167,164 份与当时可导入清单哈希一致。命中压缩或投票词组的分别为 10 和 304 份。程序按文件匹配，不检测数学等价，未命中不足以断言没有先例。
* 本地对照包括[关联价格](../assets/INCIDENCE-PRICES.md)、[分拆流](../assets/PARTITION-CUT-FLOW.md)、[有界规模的解码取整](2026-12-28-sample-compression-l3a.md)和 [稳定选择的讨论](../five-research/README.md)。平台对照包括 `PointedSubsetColoring`、`SparseUnionVotes`、`TwoLevelSparseVotes`、`HsSingleListSeed`、`HsExponentialVoteSupport`、`WeakPoolEquivalence`、`ProperStarNeighborhood`。后者已使用集合对不等式，不把这个经典工具计作新发现。稀疏列投票题限制某标签由少量行或少量组给出，本次允许每个标签由任意多行给出。相反，本次稀疏支持上界也不由那些题的条件自动推出。
* HS8 的冻结题面没有给出每个查询的清单歧义上限。局部形式中有界歧义的推论需要额外假设，不能登记为完整解答。一般的线性样本压缩也没有由此解决。

### 相关公开文献

* [Chernikov，类内压缩定理](https://arxiv.org/abs/2611.40502)给出一般 VC 类的指数上界，第 3.4 节保留一个候选编号。[Hanneke 与 Shaeiri](https://arxiv.org/abs/2612.44200)给出即使允许固定附加比特仍成立的指数下界。
* [Mergen](https://www.gokhanmergen.com/agentic-information-theory/papers/sample-compression-side-bits.html)和[长度敏感压缩](https://arxiv.org/abs/2612.25653)已讨论无额外比特的二元重构。与本轮第一个工具比较时需要检查短消息分支是否仍返回原列表里的成员。
* [稳定样本压缩与有限 Littlestone 维](https://arxiv.org/abs/2612.25536)涉及允许输出一般预测器的情形。本文没有把在线错误界转普通压缩的步骤当成原创定理。

### 有限检查

局部测试模型、指令分配、固定学习表和检查程序使用标准库。`CheckVotes03.log` 的 15 项检查通过。包括全部 8,192 组小代表族参数、4,096 组四行作用域、全部二位布尔函数、1,300 组份数参数、四组满立方体与前 400 个长度的球覆盖下界。固定的一张小表在 11,264 份目标与样本组合中有 9,321 份缩短。另一张表同时处理两份有耦合约束的 442 行样本，分别用 130 个锚点，8 张票最坏错 2 张，全部符合锚点。测试中的模式数与常数为实际有限实例取值，不能代替一般存在性证明。

第一次运行在下界例子误展开大型真值表，核对本次测试进程后取消，改为直接计算集合交并增加大表保护。第二次耦合例子的类型数小于所要求的 256，扩大例子至足够多的类型后复跑。两个早期日志都不作通过依据。

### 上一轮本地证明续算

前一轮 P1020 已有 106 个可复用的有效断点。继续至全部 122 个上游模块和 8 个本地模块完成。入口的前缀重放两次异常，改为用原检查器的单模块函数，逐一确认完成标记并复验 130 组散列。详见[分拆研究记录](2026-12-28-partition-cuts.md)及 `StationResume2.log`、`StationResume3.log`、`StationResume4.log`、`FinalStationStamps.log`。这一组结果不参与本轮压缩上界的逻辑推导。

### 保留原列表的无序选解

[直接选端点](../assets/PROPER-SIDE-INFORMATION.md)与[允许见证移动的改进界](../assets/PROPER-SIDE-SHIFT.md)都已完整形式化。第二个构造在记录数上少一个 $k+1$ 因子。对于全局约束，只用零一函数记录各个候选是否符合所询问的记录。这个函数可以检查任意原解条件。本地证明没有假设待处理的样本已经附带译码器能读出的键或编号。

采用前述目录变量运行以下命令。

* 第二次筛选另用了 `proper`、`side information`、`unordered`、`无序子集`、`类内解码` 等两组词。排除本轮工具、证明和专题笔记。共读本地 6,823 份、冻结包 204,316 份和散列一致的增量源码 30 份。与第一轮数量之差会受同时进行的其他工作影响。两组词同时出现的本地文件 4 份，包含本次索引本身。冻结包 186 份，其中样本压缩 19 份。`proper` 会误中 `property`。去掉这种情况，主要须辨别 `JointToSingle`、`PentagonSeparation` 的第二、三部分和 `ProperStarNeighborhood`，所见类内保证分别带有子种子、误差阻挡、局部星形等条件。没有把这些条件当作一般的消比特定理。增量中两组同时出现的为零。最后缺项仍为前述数值证书。记录见 `Survey02.log`、`NearbyStation01.log` 和 `ProperSurvey3.log`。重算请把 `survey02` 换成全新的运行子目录。
* 有限模型、平移测试数据、检查程序的 12 项检查均通过，见 `ProperModel2.log`。7,455 组直接估计、660 组平移估计、12,256 组整段删去、7,040 组整块保护、10,368 次逐列投影。另有空键两行双列表 256 种全覆盖。对 8 个相交的请求族同时固定一张表，3,375 张不同子表、22 种指令。16 份样本都从 19 行缩到 10 行，命中唯一正确候选。略去短消息的避让规则会在 42 行样本中选到一个仅在所留 24 行上正确的候选。四段交叉见证的 16 种平移逐一恢复，目标键占 8 种相对位置。这里的程序只展开指定有限实例，没有尝试枚举最坏参数下的庞大指令表。
* 核验器在  独立输出。仅以本地 `a354971/deps/.lake` 中的 Mathlib 4.36.0 和包依赖为外部编译路径。以 `-j1 -DautoImplicit=false -DrelaxedAutoImplicit=false --tstack=131072 -DmaxHeartbeats=1600000` 编译，新增模块还开启 `-DwarningAsError=true`。每份编译后调用单模块内核检查器。没有用本地开发目录的旧 `.olean` 代替独立编译。
* `VerifyCore01.log` 完成首批 20 个模块，`VerifyShift01.log` 核对改进后的 24 个 ProperList 模块，包括原 13 个。`VerifyBothAudit1.log` 联合复查 31 组源码、依赖、编译产物断点，检查 11 个消比特结论和 3 个稀疏投票结论，只出现 `propext`、`Classical.choice`、`Quot.sound`。完整散列及逐模块日志在 `check/verified.*.json` 和同目录下。此次为本机验证，未提交平台。
* 原列表定理入口是 `remove_side_information_short` 与 `remove_side_information`，二者仅用 Mathlib。SparseWitness 模块另有 6 个，连同一个研究台外部证明。后者为 [Bollobás 集合对不等式](https://github.com/CGandGameEngineLearner/goldbach-proofs/blob/86efa1c3606dc86a8b8dbd7b0a41b50cf8cb8d43/lean/Conjectures/Goldbach/Bollobas1965TwoFamiliesInequality.lean)，源码和 `Bollobas.json` 同为 `e191c5c8b3cd2945bb9b6e099ef8bcbddfbca542a57263fd7fb76574f960f07a`，由 Station 转为任意位置域上的有限代表族及逐点选票估计。位置只需对实际用到的有限并集编号。可用 `--part proper` 单独核验不依赖外部证明的主定理。稀疏投票的完整消息分配、单调与一般布尔结论的 Lean 范围以各节说明为准。

### 允许每个激活位置携带一个内部状态

[非单调查询的状态表示](../assets/SPARSE-WITNESS-STATES.md)给出了充要条件、冲突分配的图着色表达和图上异或查询的逐点最小状态数。状态只用于重编码原解，实际消息不带状态。用下列命令复核。

* 状态搜索、对照测试见 `CheckStates2.log`。6 项通过。全部 256 个三位真值表用无剪枝状态枚举对照。2,040 组三点图与非空解集检验了异或的逐点最小值给出的最小最大宽度。另算了 36 点有向圈与 48 点完全图，均得到宽度 4。第一轮有向圈例子的测试条件错误地允许查询的第二个点替第一个点作证，负对照检出了这个问题。改为只认第一个点，重新通过。
* `VerifyState01.log` 核对 States、Watch 及已有依赖，新增两个模块完成编译和重放，检查四个关键结论的公理。最小宽度的着色表达与调用定理 C 的后续压缩上界仍为纸面证明。

### 短样本候选池、无限原解族和禁位证书

[独立定理与整数估计](../assets/SIGNATURE-POOL.md)只要求 $b\ge1$ 且 $k\le2^b$。通过两条保留记录和整组签名首次分开的层数取回候选。不同层可分别分配，所以不必限制全局解数或查询域大小。用下列命令复核。

* `VerifySignature1.log` 核对 8 个模块和 7 个公理输出，含 候选池主定理及复用的 `ProperList.Colour`。`VerifyCerts1.log` 核对 19 个模块和 6 个公理输出，含前述依赖、研究台集合对原证明和禁位证书入口。两份报告有重合。当前完成的是[单调局部测试](../assets/SPARSE-WITNESS-EXACT.md)第 2、4 节的加强形式。
* 有限解码器在实际字母表上用固定种子生成有限表，再对所有所需请求逐一验收。这与一般证明的权重取法不同。穷举只为给定小实例服务。`CheckPools2.log` 的 8 项检查 通过。四层分别检查 468、7,189、10,290、735 项请求。对 15 条记录的全部 32,768 个子样本用同一张表，121 份超过测试阈值 12 的都缩短。重复行的 40 条例子缩到 7 条，交叉点为 15，读出的层数为 14，若不固定标记对，同长度子集能读出 12、13 或 14。另一份表核对 25,350 项请求，13 份各有唯一正确解的 12 条样本分别缩到 6 条。另检验了 4,096 个小可行性交集系统、384 组整数容量、错误指令表和候选池的拒绝、禁位证书与同阶下界的可实现性。

### 文献复查中的重合

进一步读了 Jianghong Zhou、Hao Rong、Chen Lin 的[定义 5、引理 7 及第 4 节证明](https://arxiv.org/pdf/2612.25653#page=13)。该文已用一对点锁定最后分开的层数，按层和签名集分配随机表，故这两步明确剔出原创候选。其输出允许任意预测函数，最终还可以覆盖收到的标签。这里另行证明候选池增长、禁位条件、保留合法输出和所有整数常数。这个对照不能推出无人提出过等价结果。消比特部分仍须区别能否返回给定原列表的成员。

### 允许删去见证后还剩多少种输出

[按块删除](../assets/ORDERED-TRACE.md)给出一个独立命题。每个问题只依赖一块，至多有 $r$ 个外块位置会让当前读数受损，块长 $w\ge r$。每道题的见证可以跨很多块，见证的损坏可以完全相关。得到至少 $w^{m(1-r/w)}$ 种输出。用在[任意局部布尔测试](../assets/SPARSE-WITNESS-BLOCKS.md)，把无附加比特且必须返回真解的长度降到 $2^{27}r^2\lceil\log_2(8k)\rceil$，记录与原解均可无限。

* `VerifyTrace1.log` 的 6 个模块独立编译、内核重放、六个公理输出通过，覆盖一般提问模型和按块删一行的 `deletion_count`。完整布尔压缩的分支选择、模式计数、表的合并仍为纸面证明。
* 信息量模型、条件代表族与子表和对照程序见 `CheckTrace1.log`，6 项通过。576 种两块的检查顺序和见证，48 组较大依赖共 9,384 份删除方案。固定同一可删见证的例子中有 256 种删法、193 个输出、最大同输出组 64。真实异或例子普通模式都相同，增加代表族槽次后 64 份删除方案全分开。另有停止时避让两种特殊长度、未按次序引用见证与错误恒定表的检查。
* 公开搜索另查 `ordered hypergraphs`、`hereditary properties`、`entropy deletion`、`proper sample compression` 等词。未把熟知的条件熵链式法则、并集界和外块独立性当成新结论。检索没有排除其他表述的先例。

### 没有区域编号，原解顺序已经固定

[临时记录与首个符合者投票](../assets/FIRST-CHOICE-VOTES.md)证明一个更一般的预算关系。若一批临时记录能让许多票同时可读，或者这些票本身已达标，或者有一条记录能排除许多仍有资格的记号。于是可把临时记录数和常驻记录数相加计费，按两者的乘积估计能排除的记号数。套用到每行可读回答的较小一侧至多 $k$ 个的情形，得 $80(\lfloor\sqrt{k}\rfloor+1)+1$ 条锚点。它也适用于每个解在整份样本覆盖的区域只有至多一个激活的任意局部布尔测试，区域之外可以任意。不能由此直接处理两份未知清单。

* 第一张表的模型及检查共 4 项通过，见 `CheckFirst1.log`。32,768 组顺序与子集和 4,672 组局部投影。另有 13 个候选各只错一行，三条记录能支撑四票，少于三条时最多三个可读回答，不能满足逐行要求。
* 实际出票及检查共 6 项通过，见 `CheckBatch2.log`。4,096 种顺序，858 种固定一条记录，567 份布尔样本中 54 份固定一条。30 个错误候选五个一组的例子临时用了 30 条，实际保留 6 条，逐行最高错误率 $1/40$。最初四个一组的测试期望有误。各批票数递减，首批占比大于四分之一，会先选中单独的一行。改用五个一组后，按行号取第一条超限行才稳定选中整组共有的那条。
* `VerifyAnchor1.log` 覆盖 AnchorSet 全部 7 个模块，已独立编译、逐个内核重放和检查 8 个关键结论的公理。另搜过固定首选、样本压缩与弱投票、顺序和集合覆盖等词；没有据此推断全球首创。

### 固定分组条件下按线性长度去掉比特

[用首错定位各组](../assets/GUARDED-LISTS.md)给出组长不等的一般形式和只按行号余数筛选的版本。事先给定从收到的记录本身识别可用键位置的规则。在保留初始组的整组子样本上，这条规则须与原来的可用位置一致。每次找一个能答对已取样本却不能答对全体的候选，用它在原样本上的首错引入一组。哪怕键的位置随删法移动，只要键由此前的可用位置组成，就可以沿加入次序重认标记位置。另把行号指令数从有重复的有序列改为无序子集的计数。组长固定、初始组数 $O(k+1)$ 时无比特消息长度为 $O(k+b+1)$。这里的 $k$ 是原键大小上限。没有声称每个一般列表都满足分组条件。

* `VerifyGate01.log` 涉及 38 个模块，复核原有依赖，新增 Guarded 目录 13 个模块均在独立目录编译和内核重放。核对 10 个关键结论的公理，包括 linear 与 by_position。
* 有限程序及测试共 7 项通过。`CheckGuarded2.log` 复查 720 组整数、18,509 种整组选择、2,048 次投影与 432 份首错次序和删法组合。八份样本各有 2,400 行，共用一张 7,392 个小表、68 种指令的分配，每份都能用 33 行恢复。此版比第一轮多设一个未读错误，以验证首个符合 33 行的列表成员确实会在全样本上失败。九行反例检验了任意错误不能替代首错。
* 外部另检索了 `remove side bits`、`proper sample compression`、`first error` 和中英文相关词。与前文所列二元消比特文献仍需区分能否限制输出为给定列表中的原解。未见足以保证全球优先权的证据。

### 有序集合族的外部检查

由 [Chernikov v2 引理 3.2](https://arxiv.org/pdf/2611.40502v2#page=6) 的前缀和首个分歧构造出发。该证明用两个输入确定层，另八个输入确定地址。[v1](https://arxiv.org/pdf/2611.40502v1#page=6) 中允许返回候选解或检查点，输出要求不同。另核对 [Hexagon 版本](https://hexagonmath.org/pdf/2612.00060v2#page=6)、原始研究台样本压缩分站、仓库内 `Chernikov`、`首个漏集`、`first missed` 等词。外部补搜 `ordered hypergraphs`、`VC dimension`、`transversal`、`monotone closure`、`proper sample compression`、`Berge girth` 与中文对应词。检索没有排除不同表述、未公开成果或后续修订。

1. [首个未命中集合](../assets/FIRST-MISSED-SET.md)给出最小统一输入元数二。任意有序族，只要命中前面全部项，外部表就命中当前项。单点反例允许表头，任意两集交至多一点。有限域、可重复，应用到首个可行解时也处理了空错集。
2. [单点最坏容量](../assets/FIRST-MISSED-UNARY.md)由单尺度的对数下界提高到对数平方，并用按预算翻倍的转移与乘法权重得到匹配上界。集合去重后有 $M<2^u$ 种，$N\le 2^a$，表头至多 $2u+1$，每格至多 $a(4u+1+a)$。$N=2^{128h}$ 时即使原、对偶 VC 维都至多二，也会有每格 $h^2$ 仍然失败的实例。
3. [原维和对偶维为一的差别](../assets/FIRST-MISSED-DIMENSION-ONE.md)。原维至多一有每格容量一的单点解。对偶维至多一时，嵌套族已足以迫使单点容量无界。用父块分份数不同的逐层细分和一次分离计数证明。
4. [控制总输出](../assets/FIRST-MISSED-GROWTH.md)。仍然两点触发，对每个预选正整数 $r$，同一张表对所有批次同时有 $O_{r,d,e}(1+|B|^{1+1/r})$ 个不同检查点。短圈构造为独立纸证。第二种直接计数证明已通过 Lean，使用网格上独立的地址、整数尾界和按分歧合并的计数。

* PairWitness 的 first_pair、sharp、first_error、unary_vc、log_squared、dimension_one、dual_one_hard与 subquadratic 都有完整 Lean 证明。`VerifyPairs1.log` 至 `VerifyPairs6.log` 逐步增加入口，并在抽样引理提取为通用接口后重新核验受影响的模块。末次包含 38 个本组模块和 2 个公共依赖，独立目录中编译、内核重放或复核已有指纹，检查 53 个关键结论的公理。用于不同判等实例的等式通过证明无关性显式传递，解决旧版直接归约超时。高围长的纸证和镜像论文均不作为公理。
* 可执行模型和独立复核。`CheckMissed2.log` 共 6 项通过。21,060 次直接查首漏与表判据一致，二倍预算模拟 13,826 例，三点原维至多一的 644 例及八分量例子。两路三层的 4,096 个输入子集，触发 13,943 次整层恢复。按底集大小和项数依次最小化，容量一的单点表首次失败于四点五项，直接穷举 1,024 张满表。模型穷举小底集上的实际横截集，二倍预算从一开始并补取首漏点，目的是模拟机制；正式常数界见 Lean 定理。

### 再查研究台，区分三种恢复目标

2026-12-30 11:05:38 至 11:05:40 UTC 再次用相同的四页分站命令抓取，另存 `pair-scan/sc0.json` 至 `sc3.json`。原有 164 项状态未变，新增 18 项，合计 182 项，122 已证、53 开放、7 已反驳。用 `imports SampleCompression.` 的首批 200 项，加 `SampleCompression.M` 到 `SampleCompression.Z` 各至多 200 项，去重后与清单标记的 363 个模块一致。原来的 278 个模块哈希没变。`IncScan03.log` 两个辅助文件网络超时，`IncRetry04.log` 补齐。全站现在 362 个模块有匹配源码，共 361 种不同内容。仍缺旧数值证书的匹配版，未将它用作依据。

* [TaggedPayloadCubic](https://github.com/CGandGameEngineLearner/goldbach-proofs/blob/main/lean/Conjectures/SampleCompression/TaggedPayloadCubic.lean) 固定待恢复的旧键和一比特，允许的最坏长度是三次阶。其 `ramsey`、`build_families`、`cubic_count` 和 `packing` 用长度的齐次化及分层计数。它限制原样复原。[GapCodeUnion](https://github.com/CGandGameEngineLearner/goldbach-proofs/blob/main/lean/Conjectures/SampleCompression/GapCodeUnion.lean) 是间隙码上界。长度至多 $k$ 可以给第一类，第二类用长消息。
* [ExactMenuVotes](https://github.com/CGandGameEngineLearner/goldbach-proofs/blob/main/lean/Conjectures/SampleCompression/ExactMenuVotes.lean) 与 [LinearVotingUnion](https://github.com/CGandGameEngineLearner/goldbach-proofs/blob/main/lean/Conjectures/SampleCompression/LinearVotingUnion.lean) 的投票允许逐点错误。已有 `Trace` 和 `view_comp` 用相对位置登记各条短指令和投影，`many_views` 利用一条高变化指令。低变化由 [GVGridActivation](https://github.com/CGandGameEngineLearner/goldbach-proofs/blob/main/lean/Conjectures/SampleCompression/LinearVotingUnion/GVGridActivation.lean) 等模块负责。[CleanRegionDecoding](https://github.com/CGandGameEngineLearner/goldbach-proofs/blob/main/lean/Conjectures/SampleCompression/CleanRegionDecoding.lean) 在有足够分离变化的正确区域恢复原候选。相对位置、子表着色与单指令的分离变化都不计作本次新增机制。
* [PaddingStableUnion](https://github.com/CGandGameEngineLearner/goldbach-proofs/blob/main/lean/Conjectures/SampleCompression/PaddingStableUnion.lean) 的一侧补点稳定性与本地 [Guarded](../assets/GUARDED-LISTS.md) 的可识别分组条件不同。开放的 `L-sample-compression-long-exact-keys` 与 `L-sample-compression-linear-exact-union` 允许改选一个拟合全样本的原解，域规模不受限。本地 [整段平移](../assets/PROPER-SIDE-SHIFT.md) 代入并类菜单能给精确解，仍超出统一线性长度。给补点版本应用时，可把至少 $k+1$ 行直接列入短消息构造的必留集，并相应增加长度，量级不变。这里未声称解出开放题。
* [ExactCoverBarrier](https://github.com/CGandGameEngineLearner/goldbach-proofs/blob/main/lean/Conjectures/SampleCompression/ExactCoverBarrier.lean) 针对 VC 维与精确菜单大小。首漏检查表以固定候选的错误集为输入，目标是返回检查点。限制每个点来自少数输入与限制能恢复哪个精确解有不同的量词。85 个新增文件中检索 `Chernikov`、`first missed`、`unhit`、`Park Pham`、`first uncovered`、`prefix hit`、`hitting set`、`monotone closure`，未直接命中。

## 首漏检查表的实际总输出

[一级与二级的最坏放大倍数](../assets/FIRST-MISSED-RATIO.md)允许看完整个序列之后再固定表。原 VC 维有固定上限至少为二时，单点触发最坏为 $\Theta(\log^2(2+N))$，二点乃至任何更大的固定触发点数最坏为 $\Theta(\log(2+N))$。这里 $N$ 是底集大小，计的是所有触发后**不同**输出点的数目除以 $1+|B|$。二点上界对所有输入共用一张表。下界对任意满足数值条件的触发点数共用一个反例，甚至原、对偶维均不超过二，任两项的交至多一点。证明沿用了 [Park 与 Pham 的最小片段计数](https://arxiv.org/pdf/2203.17207#page=5)，另用小范围展开、Hall 分配、容量饱和与顺序逃逸。未将旧计数本身列为新工具。

* WitnessRate 新增 21 个模块。同一核验入口 verify.py 的  扩至上下界，`VerifyRate02.log` 覆盖 47 个模块和 26 个公理条目。一般下界见 rate_lower，VC 上界见 rate_vc，同一有限族的两个整数不等式见 sharp_two。
* [只按实际输入计费](../assets/FIRST-MISSED-LOCAL.md)另给出四点上界的纸面证明，对输入长度 $b$ 给出 $O(1+b\log(2+b))$。对应的指定长度下界使用 exact_length 的补点不等式。暂不把二点的底集对数界当作二点的输入对数界。

## 从固定触发点数到可变触发点数

* 将 Fragments.lean 中的代表点步骤推广到任意覆盖，再以 Price、Debris、Rounds、Shorten、Threshold、LogWidth 实现触发点数增长时的对数轮次下界。本机  见 `VerifyRate03.log`，覆盖 53 个模块，公理检查 14+12+11 项。取 $r<2^j$、$4q\le h$、$1+r(4h)^r\le 2^{4h}$，得到 $q|B|\le16(j+1)N$ 和 $8|P(B)|>N$。沿用 [Park 与 Pham](https://arxiv.org/pdf/2203.17207#page=5) 的最小片段论证，已有 [Cslib 的阈值形式化](https://www.cslib.io/cslib-frontier/CslibFrontier/Foundations/Combinatorics/Threshold/ParkPham.html)。本地从有限着色重做，未导入上述库。
* [局部计数](../assets/LOCAL-CARDINALITY.md)给出对全部指定初段同时点亮时的准确阶，任意嵌套的线性规模要求清单可以直接装入。另见[变化触发点数](../assets/FIRST-MISSED-WIDTH.md)，一条路线让每条登记独立核对多条先前约束，另一条将计数表用于横截集。下界改用有费用下限的覆盖与变化着色数，才能在接近对数的触发点数范围内工作。已写完这三部分纸证。初段全亮的下界不直接移用到首漏问题。
