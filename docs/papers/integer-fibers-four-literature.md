# 四端点终稿的文献核查与原创性边界

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[论文与文献](../contents/papers.md)　·　[论文、证明与文献对照](../contents/2027-01-01.md#area-7)

2026-12-31 · 35 页稿的文献对照

## 1. 本次新增的直接相关来源

Lluis Eriksson, *Positive circuit obstructions and rigidity for lattice-fiber log-concavity*，[AIRR 记录](https://airr.science/papers/ARR-2026-0BQ1X4SGFJ8AJ8N1/) · [v2 全文](https://airr.science/papers/ARR-2026-0BQ1X4SGFJ8AJ8N1/ARR-2026-0BQ1X4SGFJ8AJ8N1-v2.pdf) · [DOI](https://doi.org/10.5281/zenodo.24658534) · [DataCite 元数据](https://api.datacite.org/dois/10.5281/zenodo.24658534)。AIRR 编号 ARR-2026-0BQ1X4SGFJ8AJ8N1。作者拼写按原稿 Lluis。2026-10-27 05:00:41 UTC 的 [v1](https://airr.science/papers/ARR-2026-0BQ1X4SGFJ8AJ8N1/versions/v1/) 题名为 *Rigidity and strongly polynomial equality tests for unimodular fiber counts*。06:46:15 UTC 的 v2 增加矩阵分类。网页与 DOI 元数据的题名、作者、日期、版本一致。网页明确列为未同行评议的工作论文，未查到另行正式刊发的记录。存档 DOI 和网站模型评估均不能证明经同行评议。

已获取并阅读 v2 全部 10 页。正文在相关工作及推论 5.4 后明引为文献 [3]。引用给出版本、日期、工作论文身份、原文和 DOI。以下为独立数学核对，不采信网站评分作为证据。

### 逐条检查五项结果

| 出处 | 假设与证明复核 | 判断 |
| --- | --- | --- |
| 定理 2.1，第 2–3 页 | 满行秩整数矩阵，每个有限整数盒及每个三纤维非空的整数中点三元组。非零极大子式同模时用一组列基左乘逆矩阵，克拉默法则给整数变换后矩阵及单位极大子式，列格保证变换的右端为整数。可用 LMY。反向用非单位本原极小支撑回路 $c$，取 $c_i=a\ge2$，盒 $[0,\vert c\vert ]$。令 $p=c^+$，三层点为 $p-ke_i+tc$。别的支撑坐标迫使 $t\le0$，第 $i$ 坐标迫使 $t\ge-1+k/a$。$k=0,1,2$ 恰给 2、1、1 个点，差为单一负单项式。 | 计算成立。允许固定坐标，且三层均非空。禁止将全体盒上的标量等价读成一个给定三元组的等价。 |
| 定理 3.2，第 4–5 页 | 完整系数一的格多面体枚举式在复 Laurent 环中无重复非单位因子。若 $G^2$ 整除，用 $G$ 的 Newton 多面体的一条边，在其法锥的相对内部避开其余因子的高维面和非平行边的法锥。所得乘积的边多项式去单项式后为 $1+t+\cdots+t^m$。本原方向将各边因子写成同一变量的 Laurent 多项式，非平凡平方与简单根矛盾。 | 方向空间消去线性公共法向，维数一可用零泛函。点给单位。论证依赖完整支撑、系数一和特征零。 |
| 定理 3.3，第 5 页 | $k$ 个完整枚举式之积等于一个完整枚举式的 $k$ 次幂时，右侧每个素因子恰出现 $k$ 次。每个左因子最多贡献一次，所以每个都必须贡献一次。剩余单位为常数乘整数单项式，系数一消去常数，平移向量和为零。 | 乘法刚性成立，也覆盖右边为单项式的情形。没有由此得到两个不同目标的任意乘积恒等。 |
| 定理 4.1，第 6 页 | 共同整数盒、满行秩幺模等式、三个非空纤维。LMY 的逐系数非负使某个正外场处等号推出 Laurent 恒等。极点补上活动坐标约束后剩下一个行列式为 $\pm1$ 的列基，故实纤维为整数点凸包。定理 3.3 给对向平移。 | 成立。对等模矩阵须在列格上归一化。普通有理边界的原实多面体不能直接作相同推断。 |
| 定理 5.1，第 6–7 页 | 三个实纤维各坐标的最小、最大值共 $6n$ 次线性优化。有效界仍精确描述原纤维。由正端与中点的下界之差唯一确定 $h$，验方程及其余界。列基归一化后约束条目为 $0,\pm1$，可用强多项式线性优化。 | 在文中整输入承诺下成立。算术操作上界与二进制位时间有区别。此法判定无权中点等号。 |

另核对定理 2.4。若允许环境格任意整数右端且不要求中点非空，等模还须共同模数为奇数。偶数时取模二奇异基给出 $(1,0,1)$ 计数。奇数时 $2B^{-1}b_0$ 与 $\det(B)B^{-1}b_0$ 均为整数，裴蜀组合即得整性。此处的奇偶性源于列格指数，本文 5.5 来自块和能否固定。二者不能互换。未发现上述五项主张在其明列假设下有无效步骤。

### 与本文逐项对照

- **5.1**　Eriksson 2.1 是对矩阵分类。对其承诺范围，给定源对的实中点属于目标截面，归一化后的截面整性给出本文所需整数见证。因此两者在这部分的无权中点比较重合。反过来，固定四个右端的盒检验不自动给出三层都正的回路反例或全部矩阵的分类。
- **5.3**　双方都利用非负系数从正变量处等号返回多项式等式。Eriksson 固定系数一，外场只产生指数型倾斜。本文的一次等号要求原盒全支撑严格对数凹，才能强迫每个对称子盒上的计数差都为零，继而推出一切坐标因子的恒等。多个目标时还要排除共享指数。对等比权、特别是单位权，不能照搬这一步。
- **5.4**　Eriksson 的平移保持无权枚举式至相差 Laurent 单位。本文固定交换保持每坐标的两个取值和任意共同因子的乘积。两者对应的代数环分别是点指数 Laurent 环和独立坐标值标记的实多项式环。比如 $D=(1)$，盒 $[0,2]$，三层互为平移，单位权等号，严格权则严格。本稿第 22 页新增核对。目标全为同一中点时，固定交换的逆像必须固定每个对角点对，所以在正向条件和非空源下，不同源右端排除严格权等号。此推论无需并图连通。
- **5.5 与 5.6**　当一行有两个不同正系数时，该行不是等模矩阵。Eriksson 说明它在某些盒、某些三层会失败，未判别一个给定盒与内移步长。四点定理的输入、输出与其 $6n$ 次线性优化均不同。两项数字不能作为运行时间比较。

## 2. 统一检验集的专项检索

检索包含 two-size integer knapsack、bounded two-variable linear Diophantine equations、parametric integer programming、Presburger arithmetic、integer interval elimination、arithmetic progression convolution、universal coefficientwise inequalities、minimal witness sets、uniform test sets、Graver basis test sets，并以 fixed fibers、rigidity、midpoint、log-concave product weights 交叉查询。通过数学等价关系筛选，未以题名不含 four-point 作为排除依据。

- [二元丢番图方程教材](https://sites.millersville.edu/bikenaga/number-theory/linear-diophantine-equations/linear-diophantine-equations.html)中的最大公因子条件、通解和加界消元是通用工具。固定系数时整数仿射约束亦可作 Presburger 消元。把系数本身作为变量时会有变量相乘，不能直接声称同一个线性公式涵盖这些输入。
- [Weismantel, Test sets of integer programs](https://doi.org/10.1007/BF01193834) 的[综述摘要](https://ideas.repec.org/a/spr/mathme/v47y1998i1p1-37.html)讨论从可行非最优点改善目标的增广方向。本文选取的是固定源数据所实现的若干块和差，以同一子集对所有内移步长保持全称命题的真假。这里没有优化目标。
- 给每个参数赋予它能否定的步长集合，可把统一性写成所选集合的并与全体集合的并相等。每列有自己的独占元素即不可删是初等覆盖论证。本文可辨识的内容在于从带权逐系数问题精确降至这些矩形、两侧各只需一点、中部由整数区间差控制，以及实际盒能同时实现四个独占失败。中部的取整消元与外侧单调性本身都很短。
- [Gaetz–Gao 命题 4](https://arxiv.org/pdf/1912.04933v2#page=4) 的卷积方法已经能推出 1、2 系数的偶步和奇间距情形。两个互补步长都奇时仍需盒障碍判别，任意两种系数的四点最优性也未由该闭性直接给出。

未查到在上述全部量词下直接给出四点定理和最坏情形下界的先行定理。这是当前检索结果，不能排除其他术语下的等价推论。文稿未作全球首创主张。

## 3. 原书目的复核

编号按本次 18 条参考文献。交叉核对原始材料、期刊页、预印本或 DOI 元数据。旧稿的[逐项核查](integer-fibers-final-literature.md)及[分解方法对照](integer-fibers-parity-literature.md)仍保留，旧编号不直接引用。

| 新编号 | 来源及归属 |
| --- | --- |
| 1、13 | [Chan v1](https://arxiv.org/abs/2509.06273) 定理 1.4、1.5 覆盖非空及给定计数。[Kahn–Neiman](https://doi.org/10.1002/rsa.20395) 的问题号按[原预印本](https://arxiv.org/abs/1001.0610)。 |
| 2、14 | [Csikvári–Imolay](https://doi.org/10.37236/8767) 第 5 节与 [Leake–Mohammadi Yekta v2](https://arxiv.org/abs/2609.39917v2) 第 3.1 节已有按点对计数的归纳。本文分别维护反对称函数乘积、两个边缘及逐指数计数，不主张归纳思想起源于此。 |
| 3、4 | Eriksson 及 Gaetz–Gao 见上。[Gaetz–Gao 期刊版](https://doi.org/10.1016/j.ejc.2021.103397) 与文中使用的 v2 编号分开。 |
| 5、6、11、16 | [Coup 题表](https://aviadr1.github.io/game-theory-lean/guides/research/IntervalUrns/COUP_CONJECTURES/)、[列联表题表](https://aviadr1.github.io/game-theory-lean/guides/research/IntervalUrns/CONTINGENCY_TABLES/)、[IntervalUrns 12 月 8 日稿](https://aviadr1.github.io/game-theory-lean/guides/research/IntervalUrns/paper.pdf) 和 [Siyuan Li 预印本](https://hexagonmath.org/pdf/2612.05125v1) 分别涉及表格、占用、报告与区间。两份同题稿件分列。项目 PDF 此次重新下载超时，正文依据本地已核读的 `IUdraft.full` 指定版本。 |
| 7、8 | [Garrabrant 2021](https://arxiv.org/pdf/2109.11513#page=18) 命题 28–31、引理 3 已有特征多项式分解。[正式合著版](https://doi.org/10.1515/jci-2025-0027) 第 6 节含结构独立和开集完备性。本文聚焦单个混合矩与具体可行方向。 |
| 9、12、15 | [Graver](https://doi.org/10.1007/BF01681344) 的原始方向、[Joag-Dev–Proschan](https://doi.org/10.1214/aos/1176346079) 的负相伴和 [Lehmann](https://doi.org/10.1214/aoms/1177699260) 的象限相依是既有概念。异起点的严格性需要额外论证。 |
| 10 | [Hiphex 合并记录](https://github.com/lefttosolve2/open-math-agents/pull/349432) 及 [Left to Solve](https://lefttosolve.com/p/kahn-neiman-normalized-matching-interval-urns) 仍区分证明通过与题面核验。作者不主张普通区间 NMP 的优先权。 |
| 17、18 | [Murota](https://doi.org/10.1080/10556788.2019.1692345) 的支撑交换与带权求和界需区分。[Pemantle–Peres](https://doi.org/10.1017/S0963548313000345) 的随机覆盖涉及钉扎位。均未用来替代本文的系数或全层结论。 |

九个 Crossref 请求中八个成功，编号 2 的元数据请求限流，直接打开期刊文章核对。登记时间和正式卷年不混用。没有把未发表工作标为已发表。
