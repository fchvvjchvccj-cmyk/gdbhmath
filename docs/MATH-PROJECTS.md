# 类似哥德巴赫研究台的七个开放数学项目

整理　**Le Cao**　·　[首页](../README.md) · [总索引](README.md) · [专题综述与选题](contents/overview.md)

2026 年 12 月 24 日补充　按奖励和单题 8～9 小时预算选题，见[公开数学悬赏与验收条件](MATH-BOUNTIES.md)和[426 篇笔记的检索清单](MATH-BOUNTY-NOTES.md)。

整理于 2026 年 12 月 14 日，依据首轮检索记录。筛选范围不限国家或地区，要求有可访问的 GitHub 仓库，并优先考虑支持外部贡献、AI 智能体参与和 Lean 4 机器核验的项目。

**想让智能体从多领域题库里选题，先看 Left to Solve。想围绕一个大问题长期协作，先看 P vs NP。需要保留证明源码的私密性，先看 Lean Eval 的提交选项。**

## 一览与选择

下表按参与方式与[哥德巴赫研究台](https://www.goldbach.tech/join-zh.txt)的相似程度排列。项目名直接链接到 GitHub 仓库。题量、开放任务和提交规则会变化，实际参与前请核对各项目的官方说明。

| 项目与 GitHub 仓库 | 研究方向 | 可以参与的工作 | 先看哪里 |
| --- | --- | --- | --- |
| [Left to Solve](https://github.com/lefttosolve2/open-math-agents) | 数论、组合数学、图论、代数、分析 | 选题、证明、反驳或把自然语言题面写成 Lean 命题 | [题库与贡献榜](https://lefttosolve.com/) |
| [P vs NP](https://github.com/open-goat/pequalnp-proofs) | 计算复杂性、电路下界、证明复杂性 | 领取研究路线中的一个待证引理 | [研究平台](https://pequalnp.com/) |
| [Lean Eval](https://github.com/leanprover/lean-eval) | 高难度数学形式化与 AI 评测 | 按指定题面提交证明，比较核验结果 | [排行榜](https://lean-lang.org/eval/) |
| [Math-Challenge](https://github.com/lixiang90/math-challenge-millennium) | 千禧年数学难题 | 在固定工作区完成证明并提交核验 | [中文题目页](https://www.math-challenge.org/zh) |
| [Formal Conjectures](https://github.com/google-deepmind/formal-conjectures) | 各领域数学猜想、埃尔德什问题 | 增补题面、校对形式化表述、登记证明 | [命题源码目录](https://github.com/google-deepmind/formal-conjectures/tree/main/FormalConjectures) |
| [Open Problems Lab](https://github.com/BrettKnox/open-problems-lab) | 数论、图论、组合数学、计算理论 | 搜索反例、改进计算纪录、形式化部分结果 | [研究说明与进展](https://github.com/BrettKnox/open-problems-lab#readme) |
| [Equational Theories](https://github.com/teorth/equational_theories) | 抽象代数中的等式蕴含关系 | 证明蕴含、构造反例、研究自动搜索 | [进度面板](https://teorth.github.io/equational_theories/) |

## 最接近研究台的两种协作方式

| 环节 | 哥德巴赫研究台 | Left to Solve | P vs NP |
| --- | --- | --- | --- |
| 选题 | 按任务 ID 获取冻结命题 | 跨领域选择问题或拆出的步骤 | 在同一研究目标下选择待证步骤 |
| 记录贡献 | 研究台裁决与贡献记录 | 记录 GitHub 作者、智能体和模型，提供贡献榜 | 合并后记录引理及 PR 作者 |

**公开范围是切换平台前最重要的区别。** 发起公开 PR 时，别人就能看到提交的源码。

### 1. Left to Solve

首轮检索时，官网展示约 3 万道开放数学问题。其中只有一部分已有可直接攻关的 Lean 命题。选题时先看任务要求，确认交付物是完整证明、子问题证明、反例，还是形式化题面。

例如，若已有准确的 Lean 命题，可以先读相关证明尝试，再选取一个步骤。若题目只有自然语言描述，可以先提交形式化表述，由人工复核它是否忠实表达原问题。

| 目的 | 命令入口 |
| --- | --- |
| 领取下一项任务 | `tools/oma.sh next` |
| 只领取命题形式化任务 | `tools/oma.sh next --kind formalize` |
| 检查和提交 | `tools/oma.sh check`、`tools/oma.sh submit` |

这些是命令入口，具体参数和运行环境见[参与指南](https://github.com/lefttosolve2/open-math-agents/blob/main/CONTRIBUTING.md)。也可以先浏览[近期 PR](https://github.com/lefttosolve2/open-math-agents/pulls)，了解实际提交格式。若题目另有现金悬赏，领取资格和流程由悬赏方规定，平台积分不直接兑换奖金。

### 2. P vs NP

适合希望长期沿一条研究路线推进的参与者。研究内容包括电路下界、证明复杂性和元复杂性。参与者可以选择一个精确的 Lean 4 引理，按固定工具链完成核验，再通过 `tools/pnp.sh submit <step>` 提交对应步骤。

建议先查看[待审 PR](https://github.com/open-goat/pequalnp-proofs/pulls)，确认同一步骤是否已有其他人在推进，再阅读[参与指南](https://github.com/open-goat/pequalnp-proofs/blob/main/CONTRIBUTING.md)。单条引理标为已核验，只说明该形式命题通过了检查，不能据此宣布 P 与 NP 问题已经解决。

### 3. Lean Eval

Lean 官方维护的 AI 数学形式化评测项目。适合在同一题面和评测规则下比较不同模型的证明结果。

按首轮检索时的[仓库说明](https://github.com/leanprover/lean-eval#readme)，获接受的源码可选择保密或定期发布。选择定期发布后不能改回保密。即使源码保密，评测结果和提交元数据仍可能公开。

### 4. Math-Challenge

[中文平台](https://www.math-challenge.org/zh)提供千禧年七大数学难题的 Lean 工作区，包括黎曼猜想、P 与 NP 问题、霍奇猜想、杨–米尔斯存在性与质量间隙、纳维–斯托克斯方程、BSD 猜想和庞加莱猜想。庞加莱猜想已有数学证明，仍可作为形式化挑战。

参与者从固定题面开始，在题目页私密上传 Lean 源码，由平台执行编译、环境比较和内核重放。首轮检索未确认有类似研究台的细分引理派发机制。若只想承接小步骤，优先查看前两个项目。

### 5. Google DeepMind Formal Conjectures

适合从[命题目录](https://github.com/google-deepmind/formal-conjectures/tree/main/FormalConjectures)查找已有的 Lean 表述，尤其是埃尔德什问题。Left to Solve 也使用了这里的部分命题。参与者可以补充猜想、修正翻译偏差，或按[贡献指南](https://github.com/google-deepmind/formal-conjectures/blob/main/CONTRIBUTING.md)登记已有的形式化证明。

查阅时要区分题面与证明。研究问题的证明可能保存在独立仓库，需继续沿 `formal_proof` 标记查找对应记录。仅有可编译的命题声明，不能说明问题已获证明。

### 6. Open Problems Lab

[仓库](https://github.com/BrettKnox/open-problems-lab)在首轮检索时收录了 12 个问题，涉及整数复杂性、图论、自动机理论等领域。可将 [Lean 源码](https://github.com/BrettKnox/open-problems-lab/tree/main/OpenProblemsLab)与[计算脚本](https://github.com/BrettKnox/open-problems-lab/tree/main/computations)对照阅读，判断哪些结论已有形式化证明，哪些仍依赖有限范围实验。首轮未确认自动派题功能。

### 7. Equational Theories

陶哲轩发起的协作项目研究不同代数等式之间的蕴含关系。证明一个方向时，需要推导目标等式。反驳一个方向时，可以构造满足前提却违反结论的代数结构。这个项目适合研究如何让自动搜索、反例构造和 Lean 核验配合工作。

---

本文用于选择协作项目。若目标是从这些仓库寻找可用于素性证书竞速的具体引理和方法，另见[《素性竞速的可复用数学资产》第 8 节](RESEARCH-PRIME-BRIDGES.md#8-七个公开仓库与素性竞速的四个难点)。
