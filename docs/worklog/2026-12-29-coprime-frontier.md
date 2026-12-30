# 2026-12-29 · 极小零和列的互素矩形与非对称计价

整理　**Le Cao**　·　[首页](../../README.md) · [总索引](../README.md) · [推导、计算与复核记录](README.md)

*阶段记录。结论以当时的输入、参数和核验范围为限。*

[定理和算例](../assets/RAINBOW-COPRIME.md) · [完整证明](../assets/RAINBOW-COPRIME-PROOF.md) · [计价与程序](../assets/RAINBOW-COPRIME-USE.md) · [上轮交换计数](2026-12-29-quota-pair.md)

## 1 范围和比对

接续 原版本 的部分和交换不等式。此次把两侧的项数同时放入一个互素点之下，给出全部坐标单调目标的判据和非对称线性计价的精确插值门槛。还证明即便只用正权，任意固定规模的候选表也不足以覆盖所有参数。只做本地研究，没有发题、领取任务或上传证明。

* [Sissokho](https://arxiv.org/abs/1401.0715) 给出 $P\ge mn$，[Girard 与 Plagne](https://arxiv.org/abs/2601.07950) 给出最大总长度。完整证明重建乘积界并保留两类项数，未在 Lean 中假设这两篇文章的结论。
* 复用[前次检索](2026-12-29-quota-atoms.md)保存的研究台官方数学源码快照 原版本。以 scan.py 逐成员读入 193,645 个文件。本地用  读取已跟踪和未忽略的新文件，在 原版本 工作区共 6,088 个，含本轮已写入的文件。脚本 `control.py` 按文件名和正文小写固定串筛选，76 个词分为极小列、相近概念、标签与格三个方向。官方命中 214 个文件，分组 127、22、65。本地命中 63 个，分组 36、8、24，组间可重叠。主要近邻有本地的配额极小块、乘积界、两档配对和交换计数，以及官方的有限群零和、Skolem 型消去和互素格点估计。检索式、范围和命中片段保存在  下的 `control-keys.txt`、`local-controls.json`、`official-controls.json`、`controls-neighbors.jsonl`。备份读取路径沿用 。
* 另对研究台在线任务用 `goldbach-cli 2.16.0` 的 `v3 tasks --desk goldbach --status all --limit 50 --json -q` 查询。重查记录见 `extra-*.json`、`sup-*.json`。极小零和命中 5 个，零和列及极小零和列各 1 个，不可约对 2 个，Davenport 分两页共 82 个。互素矩形、互质矩形、不可约整数对、非对称计价、Sissokho、primitive partition 和 Girard Plagne 各 0 个。不可约整数对首次请求失败，单独重查成功。近邻包括 `L-goldbach-primitive-gain-divisor`、`L-goldbach-two-totals-cyclic-gap`、`L-goldbach-hpz83a-trade` 和 Olson 有限交换群题。未在这些比对中发现相同的互素矩形定理。固定词检索无法排除异名、未公开材料和其他来源的同类结果，不作全球首创判断。

## 2 本地运行

沿用  的依赖和 verify.ps1 的校验选项。开发编译路径 ，正式编译路径 。

两条命令均退出 0，最后一个检查点  写于 2026-12-29 09:29:00 UTC。65 个模块通过编译和 `leanchecker` 内核重放，检查了 498 条公开声明的公理依赖。新增 15 个模块、147 条声明，仅出现 `propext`、`Classical.choice` 和 `Quot.sound` 的子集。87 个命令行核验通过，脚本末尾重查源文件摘要未变。

## 3 形式化范围

| 证明内容 | 模块 |
| --- | --- |
| 环上部分和、互斥的交换行、交换次数和多数项 | QuotaCircle、QuotaBoard、QuotaSwaps、QuotaMajorSwap |
| 合并还原、饱和情形、两列多数值 | QuotaAbsorb、QuotaHeavy、QuotaSkew、QuotaSkewPair |
| 筛去公因数、区间计数误差、奇数间隔 | QuotaSift、QuotaSiftError、QuotaOddPrimes、QuotaOddGap |
| 互素矩形、单调判据、非对称计价充要条件 | QuotaCoprimeBox、QuotaFrontier、QuotaCoprimeTariff |

主要入口为 `QuotaPair.Irreducible.swap_bound`、`QuotaPair.Irreducible.rectangle`、`QuotaPair.monotone_test` 和 `QuotaPair.sharp_bill`。前沿扫描的复杂度、任意多唯一最优点的构造和程序本身只作数学推导与有限核对。此前两档公式中用到的精细算术估计仍按原记录区分。

## 4 扩大核对

1. 核验程序逐点检查 $0\le p,r\le125$ 的 15,876 个矩形，共 62,015,625 个互素性判断。另以固定种子对 6,000 组线性计价遍历全部互素点，其中 1,538 组对称问题也与旧公式一致。
2. 在 $[-11,11]$ 枚举非零极小块 10,735 个，对全部 121 组正的上下限比较实际前沿，直接用各块总量核对 2,904 个计价结果。小模数下另枚举带标签极小块 165 个，核对 264 项峰值。
3. 对 900 个少一位置的反例分别穷举取数并调用有界整数方程求解，均未达到目标。拒绝 19 份错误输入和损坏结果。命令行在 $(6,10)$、$(66,936)$ 和 $(0,8)$ 上均通过转置复查，反例送入 `quota_gaps choose --exact` 均得到 `impossible`。
4. 用 quota_parabola.py 检查 $s=1,\ldots,7$ 的构造。最后一例有 532 个被排除的偏移、8 个分别可被正权唯一选中的点。两侧上限分别为 5,583 和 48,930 个二进制位。

| 文件，相对于  | SHA-256 |
| --- | --- |
| `20261229-coprime-frontier/official-controls.json` | `ADF2F3E36DFBA0573300636A673C5350C6DF5BAAFACFE0C11A3095943B8038F2` |
| `20261229-coprime-frontier/full.log` | `7BEDA10C5317F878533BFCB552242B5D649A5A9D39E679DBE83E1FEA1A73623E` |
| `20261229-coprime-frontier-full/passed.sha256` | `4DBFD86F43FCFDCCF323369DA0D85797C0AB47981D7F4D9E28D87B1BB7EDC29D` |
| `20261229-coprime-frontier-full/axioms.log` | `E6097CFEDA4A93D8D90FF627698F55B83BC077890875C93C4D39C5A17D641956` |
| `20261229-coprime-frontier-full/frontier-checks.log` | `207905E40E677FF66A344CDDFE43E2C3C1033349808A143E62E74E9A99483BD7` |
