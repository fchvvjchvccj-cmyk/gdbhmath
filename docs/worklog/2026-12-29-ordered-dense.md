# 任意人数的有序配对、首批下界与斜线放车复核

整理　**Le Cao**　·　[首页](../../README.md) · [总索引](../README.md) · [推导、计算与复核记录](README.md)

*阶段记录。结论以当时的输入、参数和核验范围为限。*

[证明和适用范围](../assets/RAINBOW-ORDERED-DENSE.md) · [定理汇编](../assets/RAINBOW-THEOREMS.md) · [总览](../assets/RAINBOW-SELECTION.md) · [本轮前一部分](2026-12-28-rainbow-extensions.md)

## 一 研究范围

这次解决完全图上两种有序表任意混合、所需比较高度至多 $2n+2$ 的情形。人数 $n$ 任意。行长分别为 $n,2n-1$。此前[五行定理](../assets/RAINBOW-ORDERED-BLOCKS.md)对比较高度没有限制，但只覆盖小块。两者可按割点相接。[一组 60 人的完整输入](#三-两组可复核的实际选法)里，连先排 15 人也无法维持余表门槛。这里并未解除所有比较高度限制。只做本地研究，没有发布题目、提交证明、推送仓库或提出新的待证猜想。

复用[本轮核对的研究台资料](2026-12-28-rainbow-extensions.md)及其固定公开源。已有的 [OrderedMatching](https://github.com/CGandGameEngineLearner/goldbach-proofs/blob/fad407b16b4bf75ab64e305a2370bed8cbe5ed9d/lean/Conjectures/ArxivProblems/OrderedMatching.lean)在两色完全图中找一种颜色的无嵌套匹配。本轮每个标签有自己的表，要同时满足全部标签。本地另一份[研究综述](../five-research/README.md)中的同名部分记录原有的五行、同型与仿射方向。检索限于可读文本和所列版本，不作全球优先权判断。

进一步用  在本机流式筛查放车、指定位移、混合配对与首批人数等词，未解包未执行归档源码。固定版研究台公开源 193,645 份数学文本中命中 2 份，分别是 `Part049Disc.lean` 的 `displacement vector` 和进度审计中的 Linnik 指定位移。关键词、命中路径与摘要见探索目录 `local-extensions.json`、`official-extensions.json`。本轮未找到等价的完整判据。

## 二 环境、复算和检查点

沿用上一部分预检的本机和已构建的 。以下指令从仓库根执行，重算时换用新编号。

统一核验入口也支持加 `-LeanOnly` 或 `-PythonOnly`。`finished.txt`、`sources.sha256`、`passed.sha256` 及各项日志齐全。早期检查分别为探索目录下的 `dense.log`、`blocks.log` 和 ，最后的完整运行覆盖它们。另用 `-RunId 20261229-regress-fibers -IntegerFibersOnly` 复查上一部分的七个模块和两组计数证书。

放车的 Lean 证明中 `RookPath.place_iff` 是对所有非负位移的存在性等价。`-j1 -DautoImplicit=false -DrelaxedAutoImplicit=false --tstack=131072 -DmaxHeartbeats=1800000 -DwarningAsError=true` 编译通过，`leanchecker -v` 内核重放通过。7 项公开声明公理依赖均在 `propext`、`Classical.choice`、`Quot.sound` 内。一般混合配对、首批公式、方案数和带禁格推论是纸面证明。

| 基准 | 核对数 |
| --- | ---: |
| 三人两张 N、一张 P，八个号码上表内有序，N 表不分先后且允许相同 | 79,576 |
| 五种固定缺号类型的数量分拆，$3\le n\le15$ | 8,567 |
| 单一例外缺号及相应数量分拆 / 镜像 | 9,555 / 195 |
| 定向输入 / 固定种子 502623 随机表 | 19 / 2,000 |
| 两族例子逐行逐项拒绝的单步 | 13,226 |
| 一至八阶棋盘的位移多重集 / 种子 79003 的带权菜单 | 4,707 / 150 |
| 独立计算首批人数 / 其中另做朴素穷举 | 45 / 5 |

首批检查取 $7\le n\le48$ 以及 $60,100,201$，逐例直接验上界选法，另按扫描序保留所有可达到的批次大小。每层状态键数至多 278，最大边跨度为 5。在 $n=7,\ldots,11$ 上又用不带路径和前段归约的所有选项组合复核。同一运行中，`ordered-blocks-checks.log` 还重放了已有的五、六行简单图样本和 681 行割点拼接。

## 三 两组可复核的实际选法

两组均从主求解器读入，独立调用 `--verify` 检查原表内归属和所有原端点。输入、答案和复核日志均为 JSON，可直接重用。

| 生成参数 | 输入 | 答案 | 回读 |
| --- | --- | --- | --- |
| `--demo 60` | `dense-input.log` | `dense-solution.log` | `dense-verify.log` |
| `--demo 60 --stuck` | `stuck-input.log` | `stuck-solution.log` | `stuck-verify.log` |

第一组用 5,430 个不同号码，必要比较的最长链只有 120 点。第二组用 122 个号码，30 张 A、29 张 H 和一张 C。两组的 120 个实选号码均互异。两份回读均为 `{"verified":true}`。首批下界的计算和求解器的实际选法分开，求解器允许一次选完。
