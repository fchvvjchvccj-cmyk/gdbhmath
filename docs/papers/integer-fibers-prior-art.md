# 整数线性约束下的负相关充要判据 · 先行成果与英文文字比对

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[论文与文献](../contents/papers.md)　·　[论文、证明与文献对照](../contents/2027-01-01.md#area-7)

2026-12-31 · 14 页初稿的文献对照。编号沿用该阶段的稿本，可能与[四端点修订稿](../../output/pdf/integer-fibers-advances-en.pdf)不同。

## 与已有研究的关系

在本次可核对的外部材料中，**未找到与定理 1.1 全部量词相同的判据，也未找到直接给出定理 2.4 或定理 4.1 一般形式的外部定理**。最需要处理的是项目自己的先前公开记录。研究台上两道题的命题范围足以推出英文稿主判据的核心等价关系及双截面耦合。正文目前列有六条参考文献，未提及这两道题。

更早的推导可参阅[整数纤维研究笔记](../assets/RAINBOW-INTEGER-FIBERS.md)。

## 二、与外部成果逐项对照

| 现稿 | 最接近的已有材料 | 重合与差异 |
| --- | --- | --- |
| 定理 1.1、推论 1.2 | [Graver 的整数规划工作](https://doi.org/10.1007/BF01681344)、[Joag-Dev 与 Proschan 的负相伴工作](https://doi.org/10.1214/aos/1176346079)、[固定总和情形的推导](https://aviadr1.github.io/game-theory-lean/guides/research/IntervalUrns/EFRON_MULTIVARIATE_NA/) | 原始方向与负相伴均有既定来源。单一总和约束下，原始方向是单位转移，负相伴已有专门理论。现稿固定任意整数矩阵和盒，只检验该截面的可行原始方向，允许两个多维线性映射共享坐标，并要求对全部容许权重和递增函数成立。 |
| 引理 2.3、定理 2.4 | [Csikvári–Imolay 第 5 节](https://arxiv.org/pdf/1905.06678#page=8)、[Leake–Mohammadi Yekta v2 第 3.1 节](https://arxiv.org/pdf/2609.39917v2#page=11) | 后者明确追溯了前者的图定向计数归纳。其定理 3.1 对幺模系统给出右端变化下的系数逐项中点对数凹。点对分组、子盒归纳和处理对角项有明显继承。现稿跟踪两个反对称函数的平移和，得到 $2N-4$ 及二点终项，再把不同起点的差分求和后相乘。计数结论本身没有给出这套对所有函数同时有效的表示。 |
| 命题 3.2、推论 3.3 | 上述计数归纳与固定总和特例 | 本次未找到以最小二点盒系数 $\rho(x,y)$ 给出同一下界的外部结果。严格性依赖符号、单调性及相应权重条件。独立性充要条件针对两组线性像，不能扩写成任意非线性函数的等号刻画。 |
| 定理 4.1、推论 4.2 | [Pemantle–Peres 定义 2.1、命题 2.2](https://arxiv.org/pdf/1108.0687#page=6) | 二元条件律之间的单步覆盖耦合已有先例。推论 4.2 在选中坐标为二元且固定值增加一单位时，也给出其余选中坐标至多减少一单位的耦合。定理 4.1 允许不同右端，限制整个差向量中可包含的整数核向量，不要求定理 1.1 的符号假设。两者假设不同。 |
| 定理 4.3、推论 5.3 | [IntervalUrns 列联表说明第 1、2 节](https://aviadr1.github.io/game-theory-lean/guides/research/IntervalUrns/CONTINGENCY_TABLES/)、[公开草稿第 28 页推论 8.5](https://aviadr1.github.io/game-theory-lean/guides/research/IntervalUrns/paper.pdf#page=28) | 已有 Fisher–Yates 同行同列两格的四点式、加权二元表的条件负相伴。草稿还给出 Fisher–Yates 同行同列负相伴，证明第一步允许被观察行额外加权。现稿在任意整数截面给出两坐标四点式的方向充要条件，在列联表中可对所有格子同时独立选取区间支撑对数凹权重，包括其他行。 |
| 第 5 节的占用数特例 | [Kahn–Neiman](https://arxiv.org/pdf/1001.0610)、[Chan 定理 1.2、1.3](https://arxiv.org/pdf/2509.06273#page=3)、[Siyuan Li 定理 1](https://hexagonmath.org/pdf/2612.05125v1) | 球入箱、箱内计数及区间条件下的负相伴已有专门结果。这些定理没有给出任意整数核上两个线性观测的方向判据。Li 的四页文稿与现稿文献 [6] 同名，内容和来源不同，应分别识别。文献 [6] 的署名状态见[项目说明](https://aviadr1.github.io/game-theory-lean/guides/research/IntervalUrns/)。 |

### 可在论文中准确说明的公开问题对应

[IntervalUrns 的另一份问题清单](https://aviadr1.github.io/game-theory-lean/guides/research/IntervalUrns/COUP_CONJECTURES/)第 1 节及 C3 条目列出以下问题。该页的 `Ordered` 对非负权等价于对数凹且正支撑为区间，参见[草稿引理 2.4](https://aviadr1.github.io/game-theory-lean/guides/research/IntervalUrns/paper.pdf#page=9)及第 32 页。以下对照只涉及有可行表且总权为正的情形。

- **A** 的有效格权是 $q_{ij}(k)=w_{ij}(k)/k!$。若 $w_{ij}$ 满足上述条件，则 $1/k!$ 的相邻比为 $1/(k+1)$，相乘保持对数凹和区间支撑。固定边际提供有限上界，故推论 5.3 直接给出同行两格的四点式和同行负相伴。
- **A′** 取格权为各自区间的指示函数，恰为带盒约束的均匀整数表。
- **C3** 已直接假设有效格权 $q_{ij}$ 满足上述条件，仍可用推论 5.3。反过来，对任意容许的 $q_{ij}$ 取 $w_{ij}(k)=k!q_{ij}(k)$ 即得对应模型。
- 固定部分格值相当于再乘单点区间指示函数。只要条件事件有正概率，剩余同行格仍负相伴。四点式中若两个阈值相等，两边相等。

这份问题清单有助于定位应用价值。网页的开放标记只能说明页面所列状态，不能证明此前无人解决。以上对应没有涉及该页的动态换牌问题或整张表的负相伴。
