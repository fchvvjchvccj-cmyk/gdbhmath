# 两张重复匹配表和额外一行的门槛复核

整理　**Le Cao**　·　[首页](../../README.md) · [总索引](../README.md) · [推导、计算与复核记录](README.md)

*阶段记录。结论以当时的输入、参数和核验范围为限。*

[主证明](../assets/RAINBOW-TWO-MATCHINGS.md) · [上一部分](2026-12-29-ordered-dense.md) · 独立求解器 · 独立枚举

## 一 资产和边界

- 本地已有[两套无圈匹配的插值](../assets/MATCHING-INTERPOLATION.md)及[定量门槛原笔记](../RESEARCH-THRESHOLD.md)。本次用它处理剩余配额，再把可逐点保留的号码从路径中找出。新增部分包括任意禁点的最坏界、所有坏集合的端点并集、不同重合度下最后一行的精确门槛，以及有长环时的最小损失计算。最密两种情形用到[号码数只多两个的混合配对定理](../assets/RAINBOW-ORDERED-DENSE.md)。
- 继续复用[固定版研究台公开源](https://github.com/CGandGameEngineLearner/goldbach-proofs/tree/fad407b16b4bf75ab64e305a2370bed8cbe5ed9d)。在本机用  逐文件搜两张匹配表、交替路、配额和禁点等词。HEAD 为 原版本，包含未跟踪文件共 5,356 份本地文本，75 份命中。研究台 193,645 份文本中 45 份命中。三份索引在同一探索目录，文件名为 `local-colors.json`、`official-colors.json` 和 `colors-neighbors.jsonl`。
- 例如研究台的 [Kőnig 证明组件](https://github.com/CGandGameEngineLearner/goldbach-proofs/blob/fad407b16b4bf75ab64e305a2370bed8cbe5ed9d/lean/Conjectures/ListEdgeColouring/BkwBipartiteLocalDegreeList/GalvinMultigraph/Local/Konig.lean)用两份匹配同时覆盖指定的两侧顶点。[反幻方标号中的舍入](https://github.com/CGandGameEngineLearner/goldbach-proofs/blob/fad407b16b4bf75ab64e305a2370bed8cbe5ed9d/lean/Conjectures/AntimagicGraphs/BiregularBipartiteStronglyAntimagic/Rounding.lean)出现两份匹配的不动点合并。这些目标与按两色人数、重合度计算全部候选的最坏门槛有区别。本次也按两份 SHA-256 核对了上轮指定位移检索的全部命中，分别是 Kummer 位移和 Linnik 指定位移。上述关键词检索没有找到完整的同一结论，不能覆盖其他用语或未公开资料，不作世界首创声明。
- 本轮只在本地做已证明命题的研究和验证。未发题、未向研究台提交证明，也未推送仓库。没有新增待证猜想。涉及的公开数学资料只作阅读和查重。

## 二 重放

单项小例、长环和边界复算见 `parts.log`、`check.log`。

在仓库根运行以下命令，重算另给新编号。

复核脚本写入  和 。检查点为 `finished.txt`、`sources.sha256`、`passed.sha256` 及全部输入、解和回读。旧有五行枚举回归、24 个混合分支以及 `RookPath` 的编译、重放与公理核对都通过。新定理是纸面证明，程序完成下列有限检查，不把棋盘的 Lean 检查移用到新结论。

| `two-matching-checks.log` 的项目 | 通过数 |
| --- | ---: |
| 每色 1 至 5 边的路径和环分量多重集 | 270 |
| 以上结构的全部人数对，核对最少损失和带标号方案数 | 8,055 |
| 无长环、两人数正且有余量的模型 / 检验禁点集合 | 914 / 346,322 |
| 不等长、可有环、带禁点的随机例，种子 553110 | 1,500 |
| 任意删除的尖锐界，含余量零 | 7,826 |
| 多点请求的上下界 / 高重合时的失败构造 | 1,716 / 198 |
| 刻意损坏的答案被拒绝 | 5 |

`--demo` 有四种可复用输入。文件名前缀为 `two-matching-` 加下表参数，后缀为 `-input.log`、`-solution.log`、`-verify.log`。每份用 `two_matchings.py 输入文件 --count` 求解，再用 `two_matchings.py 输入文件 --verify 解文件` 重读，四份均通过。

| 参数 | 数据 | 结果 |
| --- | --- | --- |
| `last` | 每色 60 对，请求数 30 和 29，重合 96 点 | 最后一项可解，带标号总数 $29\cdot58!$ |
| `wide` | 每色 22 对，请求数 9 和 7，额外表 30 个七元组 | 最后一项可解，总数 $7\cdot15!=9{,}153{,}720{,}576{,}000$ |
| `blocked` | 每色 13 对，请求数 3 和 9，额外表 24 对 | 不可解，计数零 |
| `cycle` | 一个交替四环，各要求一次 | 不可解，计数零 |

两组正例用独立公式再核了一次。按主证明第 3 节把两表按共同小端配成 $n$ 组，让第 1 组和最内 $r-1$ 组的大端不同。所有不含额外最后一个号码的窗口都毁掉 $h+1$ 组。最后一项毁掉 $h$ 组，并只占第 1 组红边的大端。必须指派一个蓝组成员选第 1 组，剩余人员任意双射到剩余各组，所以正好 $b(m-1)!$ 种，与两个输出的十进制整数相同。

大例取 $n=50{,}000$、$a=21{,}000$、$b=28{,}999$、$r=10{,}000$。上述构造给出 90,000 项，只有最后一项能用。程序先扫描可预留点，只调用一次完整选择，并核对 50,000 人的实际端点。原有序配对入口另在 15 人、额外表仅 25 对的输入上回读原表通过。
