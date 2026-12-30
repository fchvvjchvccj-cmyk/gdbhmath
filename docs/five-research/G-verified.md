# 样本压缩与局部见证 · 已验收命题

整理　**Le Cao**　·　[首页](../../README.md) · [总索引](../README.md) · [第四版目录](README.md)

[验收目录](verified.md) · [本卷目录](G.md)

以下采用研究台公开的中文题面，保留原有量词、上下界及例外情形。可点击题名查看正式声明。

## 1　[首漏单点检查表的对数平方上下界](https://www.goldbach.tech/problems/ai-foundations/?lang=zh&lemma=L-ai-foundations-first-miss-unary-capacity)

首漏单点检查表的对数平方界。在非空 N 点空间上给定有序有限非空集合序列（可重复）。取固定表头 R 和每点一格 F(x)，使每个输入子集 B 的输出 R∪⋃\_{x∈B}F(x) 命中首个与 B 不交的集合（若有）。若原 VC 维≤d 且 N+1≤2ᵃ，证明可取表头大小≤2(ad+1)+1，每格≤a(4(ad+1)+1+a)。反之每个正整数 h 在 N=2^(128h) 点上有至多 h·2^(180h) 项的反例，各项大小介于 16h 与 16h·2ʰ，任意两项交至多一点，原、对偶维均≤2，表头及每格都≤h² 时必失败。

相关推导见 [G13](../assets/FIRST-MISSED-UNARY.md)。

## 2　[原 VC 维与对偶 VC 维为一时的单点检查差异](https://www.goldbach.tech/problems/ai-foundations/?lang=zh&lemma=L-ai-foundations-first-miss-dimension-one)

原与对偶 VC 维一的单点检查表分界。对有限空间上的非空集合有限序列（可重复），预先给出表头 R 和各点的输出格 F(x)。每个子集 B 对应的 R∪⋃\_{x∈B}F(x) 须命中首个与 B 不交的集合（若存在）。证明原 VC 维≤1 时每格和表头各至多一点就够。反之对每个自然数 q，构造两两嵌套或不交的序列，原维≤2、对偶维≤1，所有每格和表头至多 q 点的表都失败。对偶族由各点所在的下标集组成。

相关推导见 [G14](../assets/FIRST-MISSED-DIMENSION-ONE.md)。

## 3　[双点检查表的近线性总输出界](https://www.goldbach.tech/problems/ai-foundations/?lang=zh&lemma=L-ai-foundations-first-miss-sparse-output)

双点检查表的近线性总输出界。非空有限空间上有任意有限有序非空集合族（可重复），原、对偶 VC 维至多 d,e。给正整数 r，令 s=16r+1，k=(s+2)(e+1)，c=2^(s+18)(s+1)(d+1)+1。证明存在至多 c 点的表头 R 及每对点的固定输出集 L(x,y)。对每个子集 B，将 R 和所有 x,y∈B（可相同）的 L(x,y) 求并。并集须命中所有前项均被 B 命中的每一项。对每个满足 k|B|≤zʳ 的自然数 z，并集大小≤c+4s²·16rc·max(k|B|−1,0)z。

相关推导见 [G15](../assets/FIRST-MISSED-GROWTH.md)。

## 4　[双点检查与首个一致候选的外部错点](https://www.goldbach.tech/problems/ai-foundations/?lang=zh&lemma=L-ai-foundations-two-point-external-error-checks)

双点外部检查与首个一致候选的错点。非空有限空间上的非空集合有限序列可重复，原、对偶 VC 维至多 d,e。设 c=2²²(d+1)+1。证明可固定至多 c 点的表头与每有序点对至多 64·[8(e+1)]²c 点的格子。每个子集 B 激活 B² 所有格，与表头求并后命中每个前项都被 B 命中的集合。再允许空间或错集为空，只限原维≤d，证明存在保含映射 P，每个 P(B) 中的点已在某个至多两点的 A⊆B 的 P(A) 中，|P(B)|≤2³⁵(d+1)·2^(2d+2)·(1+|B|²)。若与 B 不交的首个错集也与 P(B) 不交，则该错集为空。

相关推导见 [G12](../assets/FIRST-MISSED-SET.md)。

## 5　[候选池中两种固定子集长度的精确选解](https://www.goldbach.tech/problems/sample-compression/?lang=zh&lemma=L-sample-compression-two-length-proper-pool-selection)

短样本候选池的双长度精确选择。记录域和非空解域 H 均可无限，符合关系任意。取正整数 r,b 和自然数 k≤2ᵇ。每个自然数 j 给定至多 C(r+kj,r) 个原解的池，j\>0 时覆盖全部至多 j 条记录的可实现样本，即每份样本都有某一池中解同时拟合全部记录。证明对每个 64rb≤u≤512rb 的整数 u，可固定一张只读无序记录集的表 L，返回 H 中的解，在每份可实现输入上符合输入。每份超过 4u 条的可实现样本 S 都有恰为 u 或 4u 条的子集 U 使 L(U) 拟合 S。

相关推导见 [G05](../assets/SIGNATURE-POOL.md)。

## 6　[固定首选规则的平方根规模锚点与投票](https://www.goldbach.tech/problems/sample-compression/?lang=zh&lemma=L-sample-compression-first-choice-square-root-anchors)

固定首选规则的平方根锚点。对有限样本 S、全序解族和任意错误关系，令 F 为固定读表 L 在 S 的全部子集上的不同输出。每个 U⊆S 上 L(U) 必须是 F 中第一个在 U 上无错的解。给正整数 k，若对每条记录，F 中答错的解至多 k 个或答对的解至多 k 个，方向可逐条不同，证明可选 K⊆S，|K|≤80(⌊√k⌋+1)+1，及正数张可重复的选票 Uᵢ⊆K，使每条记录上至多四分之一的 L(Uᵢ) 答错。

相关推导见 [G01](../assets/FIRST-CHOICE-VOTES.md)。

## 7　[稀疏解的单调状态表示与边异或查询最优性](https://www.goldbach.tech/problems/ai-foundations/?lang=zh&lemma=L-ai-foundations-sparse-monotone-state-cost)

稀疏解的单调状态表示及异或最优性。给有限个有限集组成的族 A，每个 h∈A 在每个 y∈h 上附一个状态 c(y,h)。查询 x 只读范围 Sₓ 内的位置与所附状态，目标为布尔值 fₓ(h)。证明可对每个查询用标记对集合的单调函数精确表示，当且仅当每对真解 h 与假解 g 若 h∩Sₓ⊆g∩Sₓ，必有 y∈h∩Sₓ 在两解的状态不同。若查询为无向图每条边的端点异或，范围为两端点，证明取状态 h∩N(y) 可行，并且同时最小化每个位置在包含它的解中实际用到的状态数。

相关推导见 [G09](../assets/SPARSE-WITNESS-STATES.md)。

## 8　[分块删除后可区分输出数的下界](https://www.goldbach.tech/problems/sample-compression/?lang=zh&lemma=L-sample-compression-ordered-deletion-output-bound)

分块删除后可区分的输出数。m 个有序块各有 w≥1 行，每块独立指定一行删除，输出为删除方案的任意函数。读数为已删或删后的块内序号。固定覆盖全部位置的检查次序，每步预选至多 r≤w 个先前已检查的位置。若任意两方案输出相同、该步的预选行都在两方案中幸存且对应读数相同，则当前读数相同。证明不同输出数 N 满足 Nʷ≥(wᵐ)^(w−r)。允许预选行被多次引用。

相关推导见 [G02](../assets/ORDERED-TRACE.md)。

## 9　[无序菜单消除编号并保留拟合解](https://www.goldbach.tech/problems/sample-compression/?lang=zh&lemma=L-sample-compression-unordered-proper-menu-erasure)

无序菜单消编号并保留原解。记录域 X、解域 H 可无限，符合关系任意。给非空编号集 J，|J|≤2ᵇ，表 D(A,j)∈H。有限样本 S 的菜单由 A⊆S、|A|≤k、j∈J 的所有表项组成。证明可预选只读无序子集的解码器 L。对每份菜单中有解拟合全样本的 S，存在 U⊆S，大小至多 20600(k+1)[b+(k+1)(1+⌊log₂(k+1)⌋)]，使 L(U) 属于 U 的菜单并拟合 S。还要求对任意可实现输入 L 拟合输入，且只要输入的菜单有拟合解就从菜单中选。

相关推导见 [G04](../assets/PROPER-SIDE-SHIFT.md)、[G03](../assets/PROPER-SIDE-INFORMATION.md)。

## 10　[可识别分组下线性代价消除编号](https://www.goldbach.tech/problems/sample-compression/?lang=zh&lemma=L-sample-compression-guarded-menu-linear-erasure)

可识别分组下线性消编号。记录有固定全序，符合关系任意。有限样本 S 的菜单含所有 D(A,j)，其中 A⊆S、|A|≤k，编号集非空且大小≤2ᵇ。固定筛选函数 G 和 1≤p≤2ˢ。设 S 可按序分成非空连续组，每组至多 p 行并指定可用行。至多 a 组为初始组，其可用行中有一个键配某编号拟合 S。其他组有至少两行且首尾不可用。对每个包含全部初始组的整组并 V，G(V) 恰为入选组的可用行之并。证明存在同一解码器 L，对每份这样的 S 可只送无序 U⊆S，|U|≤402p[(s+1)(k+a+1)+b]，使 L(U) 属于 U 的菜单且拟合 S。L 对所有可实现输入都要拟合输入，菜单有拟合解时须从中选。

相关推导见 [G06](../assets/GUARDED-LISTS.md)、[G04](../assets/PROPER-SIDE-SHIFT.md)。
