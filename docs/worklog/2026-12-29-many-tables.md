# 2026-12-29　多张候选表的精确配额、计数和禁组

整理　**Le Cao**　·　[首页](../../README.md) · [总索引](../README.md) · [推导、计算与复核记录](README.md)

*阶段记录。结论以当时的输入、参数和核验范围为限。*

[配额定理](../assets/RAINBOW-MANY-TABLES.md) · [无爪计数](../assets/RAINBOW-CLAW-COUNT.md) · [子表双计数](../assets/RAINBOW-MANY-PATTERNS.md) · [素数例子和命令](../assets/RAINBOW-MANY-EXAMPLES.md)

## 1 范围和比对

本轮在本地研究已证明的通用命题。没有在研究台选定待提交的任务，没有报备、发题、提交证明或推送。查重包括以下三路。

1.  复用 scan.py 的文件类型与压缩包逐成员读取。5500 份文本中有 47 份命中。见 `local-many.json`，含匹配词和文件摘要。重点对照了[两色交换](../assets/RAINBOW-EXCHANGE.md)、[两表抗删除](../assets/RAINBOW-QUOTA-RESILIENCE.md)、[代数配对](../assets/RAINBOW-ALGEBRA.md)及[分割与切点](../assets/PARTITION-CUTS.md)。
2. 研究台公开证明取[固定版本](https://github.com/CGandGameEngineLearner/goldbach-proofs/tree/fad407b16b4bf75ab64e305a2370bed8cbe5ed9d)，输入 。193645 份文本中 107 份命中。多色匹配、立方体和标号、交替与无爪、流和分配四组分别命中 14、46、48、0 份，有重叠。见 `official-many.json` 和 `many-neighbors.jsonl`。[Erdős 617](https://github.com/CGandGameEngineLearner/goldbach-proofs/blob/fad407b16b4bf75ab64e305a2370bed8cbe5ed9d/lean/Conjectures/Erdos/P617/Part006.lean#L32)涉及立方体标号，[Tverberg 的载体](https://github.com/CGandGameEngineLearner/goldbach-proofs/blob/fad407b16b4bf75ab64e305a2370bed8cbe5ed9d/lean/Conjectures/SierksmaTverberg/BlagojevicCompositePartLowerBounds/EquivCarrier.lean#L4)涉及另一种载体构造。
`lookup.py` 与 `lookup/many-*.json` 留存 26 个检索词和 57 个不同题号，单词最大返回 30。检索词含彩虹匹配、匹配配额、无爪图、共用表、独立横截、立方体链、交替圈、Rainbow、Sperner、Haxell 等。对照 `L-goldbach-hpz81a-slack`、`L-goldbach-mixed-sum-gap-packing` 以及 `L-goldbach-gn43-rainbow-separated-calipers`、`L-goldbach-explorep-h-square-root-rainbow` 等素数间距题。本文的有限镜像表只使用这些问题的选对动机，没有解决一般偶数的候选供给或其他附加约束。

扫描命令为  与 。上述三路未找到同一套无爪计数、填链和任意正配额结论。检索按词和固定快照进行，可能漏掉异名材料、未公开证明和后续更新。文献中的相同特例和更强特例列在[主文第 7 节](../assets/RAINBOW-MANY-TABLES.md#7-与已有结果的关系)。不以关键词扫描证明首创。

## 2 本地版本和检查点

依据本地运行说明设置进程目录。依赖 ，Lean 单线程。开发探针在  和 。各次复算在  和  中分别保留构建及日志。

统一脚本增加 `-ManyOnly`，公理扫描按嵌套命名空间寻址。以下为实际运行记录。重跑请换新编号。

前两次分别为主定理 18 个模块的 226 个声明和加入数值案例后的程序检查。最后一次完整检查于 `2026-12-28T23:05:04.0435167Z` 结束，以该目录中的 `sources.sha256`、`passed.sha256`、`Audit.lean`、`axioms.log` 及 `finished.txt` 为准。22 个模块全部编译并通过 `leanchecker` 内核重放。257 个受检声明中 5 个不依赖公理，余下仅用 `propext`、`Classical.choice`、`Quot.sound` 的子集。

| 文件前缀 `lean/Many` | 内容 |
|---|---|
| `Chains`、`Cells`、`Guide`、`Fill`、`Carrier`、`Labels` | 模二链的边界、消去、填充和标签读取 |
| `Conflict`、`Board`、`Balance`、`Totals`、`Probes` | 固定项加强的无爪计数 |
| `Switch`、`Directions`、`Quota`、`Copies`、`Tables`、`Pairs`、`Sharp` | 共用方向、配额、带标号的副本、一般表与端点表、不能统一减一的反例 |
| `Counting`、`Patterns`、`Alteration`、`Stages` | 子表计数、二次删项及任意阶段的整数不等式 |

## 3 程序与有限检查

选择与构造的复核由 check_many_tables.py 执行。可加 `--part` 和下列名称单独运行。

* `graphs` 枚举 32768 个六点有标号简单图，15272 个无爪。两色每色至少两个顶点，交换颜色去重后 381800 种。符合条件的 164625 个需求分拆全部有解，100730 个需要使用并集下界。另核验了 7813 份程序证书。
* `probes` 用同一图集和自然编号全序，排除 $|Y|\le |D|$ 的直接情形，枚举 32623 组测试集、45466 个状态。最大固定集非空 6401 次，等号 7568 次。
* `cubes` 共 293 组，填充 177407 个立方体，逐顶点核对 1605348 次。最大链含 54652 项。另由 `checks` 拒绝 41 份损坏输入或证书，并穷举 $k=2,3,4,5$ 的临界失败例。
* `checks` 的 1500 个随机图包含非无爪和行内冲突。穷举有解 1329 个，`moves=50` 下自动选择得到 1316 份实解，其他 184 个未判定，其中 13 个实际有解。单独证书模式认证 669 个。每份肯定结果均与穷举比对。
* `examples` 复查四种和值、四种镜像间距及六张表的 5000 对分配。六行需求分别为 815、832、849、857、812、835。大表实解由单项调整给出，存在性另核，未在大表展开全部立方体。

子表计数、逐层缩表由 check_many_patterns.py 核对。

* `small` 的 420 次直接枚举覆盖 3839 份解、3543 张子表及 1001 个保留禁组。168 次得到正下界，其中 46 次用到额外删项。`damage` 拒绝 8 份损坏证书。
* `ladders` 的 480 个小例有 633 步，符合枚举预算的共 14939 个禁组族逐一核对。`stages` 的两次 316 步路径都另用逐行动态规划求最大比例，拒绝 3 份被改动的证书。
* `mirror` 和 `stages` 的输入、子表、配额证人及核对结果见 `patterns-many-*.log`。另运行  从原始 `spread` 输入反查列号、逐个试除、检查跨行禁令并重读导出的一千组镜像。 的 SHA-256 为 `53bcc66824651d7b79bfa9937c5cbebfa425cf86288daa33e40d9a975fd869b7`。与一条禁组最多重合 11 对。

Lean 给出一般定理，具体程序、条件期望选法、排序优化和素数数据另以纸面证明及独立有限计算核对。没有把随机测试外推成必要条件或一般复杂度结论。
