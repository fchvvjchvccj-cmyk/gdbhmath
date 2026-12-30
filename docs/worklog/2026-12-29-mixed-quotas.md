# 2026-12-29 · 多套分组、同时短缺和不等额镜像素数

整理　**Le Cao**　·　[首页](../../README.md) · [总索引](../README.md) · [推导、计算与复核记录](README.md)

*阶段记录。结论以当时的输入、参数和核验范围为限。*

[路径判据](../assets/RAINBOW-RELAY.md) · [全色面](../assets/RAINBOW-RELAY-FACES.md) · [破坏价](../assets/RAINBOW-RELAY-COVER.md) · [范围](../assets/RAINBOW-RELAY-RANGE.md) · [四间距](../assets/RAINBOW-RELAY-MIRROR.md) · [用法](../assets/RAINBOW-RELAY-EXAMPLES.md)

## 1 研究对象和查重

接续[共享池与等额四间距](2026-12-29-shared-pools.md)，只作本地研究。研究台用于公开题面核对。下列路径除特别标明外在 。研究中确立的结论按已证明的条件命题和可复核的有限验证记录，没有提出新猜想。

* `control.py` 沿用 scan.py 的数学文本范围、归档逐成员读取和上一轮固定官方快照。按分组与短缺、单纯形标号、边覆盖与容量匹配三类词用  分批初筛，再在候选文件内逐词定位。归档文件在 。
含同时在写的未忽略数学文件，5710 份中命中 51 份，各类 28、3、25 份，类别可能重叠。近邻包括[两套分组](../assets/RAINBOW-POOL-MENUS.md)、检索时工作区中的固定次数净节省与分割选择笔记与[容量计费](../assets/TRANSFER-WEIGHTS.md)。前者的单侧交叠界在本轮细化成混合点覆盖，并对两套单行短缺求出等号。净节省问题以不同列选包计量覆盖收益，这里的费用目标和豁免条件另有定义。
* `official-controls.json` 对应[官方固定快照](https://github.com/CGandGameEngineLearner/goldbach-proofs/tree/fad407b16b4bf75ab64e305a2370bed8cbe5ed9d)，193645 份中命中 265 份，三类分别为 255、5、5 份。第一类内 252 份涉及数字 1201200 及千分位写法。余下三份涉及不同的同时失效问题。另见 [Kuhn 剖分和标号](https://github.com/CGandGameEngineLearner/goldbach-proofs/blob/fad407b16b4bf75ab64e305a2370bed8cbe5ed9d/lean/Conjectures/Goldbach/GuthKatz2015ErdosDistinctDistancesPlane/Grid.lean) 和 [Erdős 617 的立方体标号](https://github.com/CGandGameEngineLearner/goldbach-proofs/blob/fad407b16b4bf75ab64e305a2370bed8cbe5ed9d/lean/Conjectures/Erdos/P617/Part006.lean)。初筛输出按小写化正文计算摘要，只作检索用。
* `query.py` 用  只读检索 32 个词，含镜像素数、配额容错、多套分组、容量匹配、最小边覆盖、同时失效、Sperner 等。`lookup/` 保存全部分页。返回 21 个不同题号，无须翻第二页。逐项检查公开题面，近邻有 `L-goldbach-hpz83s-basins` 的补位区域、`L-goldbach-hpz79a-dual` 的加权最大公共槽、`L-goldbach-hpg18v-cut` 的行列保数避交和 `L-goldbach-gn26-surplus-core` 的双边指派。
* 已知背景有 [Sperner 奇偶计数](https://discretemath.imp.fu-berlin.de/DMII-2019-20/Sperner.pdf#page=9)、[二部匹配及其对偶](https://math.mit.edu/~goemans/18453S17/matching-notes.pdf)和[边覆盖到最大权匹配的节省变换](https://par.nsf.gov/servlets/purl/10359266#page=16)。本文给出适配短缺行组、豁免上限、路径或全色面及不等额实例的推导。在本次核对范围内未发现相同的完整结果。关键词、固定版本及公开可见性均有限制，不能证明所有人都没有做过。

## 2 复算方式

Mathlib 沿用 。下面保留实际编号。再次运行时改用新编号。

构建位于 ，运行结果在 。复核入口 的 `sources.sha256` 记录 211 份输入，结束时再检查未发生改变。`passed.sha256` 记录 59 份模块的通过状态，每模块都有编译和 `leanchecker` 重放日志。`Audit.lean`、`axioms.log` 核对 569 项公开声明，其中 `QuotaRelay` 命名空间 136 项、17 份新模块。只允许 `propext`、`Classical.choice` 与 `Quot.sound`。单线程参数为 `-j1 -DautoImplicit=false -DrelaxedAutoImplicit=false --tstack=131072 -DmaxHeartbeats=1800000 -DwarningAsError=true`。

## 3 结果与可恢复位置

没有运行待续的搜索进程。本轮完整结果可由 Git 中的 check_relay.py 和 check_relay_mirror.py 等按上述命令重建。

| 检查 | 本次结果 |
| --- | --- |
| 多套价格、独立按全部禁用集合和实际分配枚举 | 种子 88129，1000 例一致，其中 781 例最低价为正，155 例需要额外覆盖下界，共 1289 项 |
| 带组名额的覆盖、独立子集枚举 | 种子 82717，6000 例一致，3473 例可行，2182 例展开额外分支 |
| 容量匹配与整数势 | 种子 17113，5000 次核对原始可行、势可行和两边价格相等 |
| 路径和实际名单 | 种子 29871，1500 个输入共 2768 次预算判断，1208 个保证、915 份破坏、645 次未判定。944 个双分组实例的上下界全部包住真值，617 个合拢，指定单行的最少禁用数全部精确 |
| 全色面 | 三角形五种全色标号、20 个三顶点子族、78 个二项禁号，八种完全图及两个不交三角形的整数间隙 |
| 输入和证据反例 | 拒绝 15 个无效输入、超限请求或被修改的证明，另核对空表 |
| 四行曲线 | 117 条路径共 452 套分组，670 个交叠点覆盖，11 次实际临界名单构造，两个区域外反例 |

`relay-curve.log` 保存 117 条完整路径的供给和覆盖数，文件 SHA256 为 `90abac32871c4bee64b1fb4ecb9769cf63587c8a94e5b14db6b4adfd24ee142a`。`relay-full-tables.log` 与 `relay-full-example.log` 可还原 $(1250,980,980,980)$ 的分组和路径证据。`relay-primes-1250.log` 和 `relay-primes-1250-destroy.log` 给出 61 项禁用后的实际 4190 组与 62 项破坏名单。`mirror-4190.md` 是本次阅读副本，已从 Markdown 读回并用 `check_answer` 核对 16760 个不同素数，再禁 31567 会使最大权重不足。文件 SHA256 为 `8139d9568d5b8d11dc2fc0f6a930cb8317b504cc6650045617354a8abf6f1e83`。

在临时研究目录另用  复算区域计数。高配额区域固定总数 $t$，对首尾两项上界做二项容斥。在极差区域固定第一行，枚举其他行与第一行的差在 $[-47,47]$ 内，再检查四个偏移的极差。对 $d=0,100,200,300$ 的全部 16 个区域计数均与主程序相符。`export4190.py` 负责把已核验的 JSON 转为上述表格并回读。早期临时 `test47.py`、`test47b.py` 的优化器曾对线程选项给出转交提示。正式生成器和核对器不依赖浮点优化、外部求解器或这些探针。

**验证界限。** 一般分组推理、连通化、单行等号、奇偶计数、加权排除、豁免节省及四行范围代入已在 Lean 内证明。有限素数筛选和实际候选重数、具体分组、整数程序及部分推广的取等推导分别依靠程序核对或纸面证明。各节末尾列有相应边界。
