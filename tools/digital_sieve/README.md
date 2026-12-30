# 数位筛工具

整理　**Le Cao**　·　[首页](../../README.md) · [总索引](../../docs/README.md) · [专题综述与选题](../../docs/contents/overview.md)

[主定理与证明](../../docs/assets/DIGITAL-SIEVE.md) · [局部条件](../../docs/assets/DIGITAL-FAMILY.md) · [次数估计](../../docs/assets/DIGITAL-TRANSFER.md) · [基础复算](../../docs/worklog/2026-12-27-digital-sieve.md) · [分布和指数权复算](../../docs/worklog/2026-12-27-digit-weights.md)

给定一组正奇数一次式，这套工具找出哪些位数没有局部障碍，并给出一组经过有理运算复核的参数。对充分大的允许位数，用这些参数可同时检验**所有**指定次数的非负实多线性多项式。若只需指定任意数位或作按位决定树检验，另有更高的可用深度。

例如 $N=2^n$，在 $0\le x<N$ 内任意固定 $\lfloor n/40\rfloor$ 位。对充分大的 $n$，至少有常数倍 $2^{n-\lfloor n/40\rfloor}/(\log N)^2$ 个剩余点，使 $2x+1$ 与 $2N-2x-1$ 都大于 1，乘积无平方因子，总素因子数至多 5，所有素因子均大于 $N^{1/73}$。把两个式子换成 $2x+3,2x+5$ 也成立。

已有其他来源的平方比较时，可以直接用[独立偏置判据](../../docs/assets/DIGITAL-PRODUCT.md)和[交互模型判据](../../docs/assets/DIGITAL-GIBBS.md)。只需估计一个权的最低逼近次数时，可直接看[连续区间](../../docs/assets/DIGITAL-RELATIVE.md)或[整数格](../../docs/assets/DIGITAL-LATTICE-CERT.md)。连续高次问题可直接用[大次数判定](../../docs/assets/DIGITAL-CAYLEY.md)。完整命令见第 4 节。

## 1　从给定的式子开始

Windows 可直接用下面的设置，将临时文件、缓存与结果都留在仓库的  下。示例为每次运行分配独立目录，已有运行的复查方式见[环境与检查点](../../docs/worklog/2026-12-27-digital-sieve.md)。

- `--form a,c` 代表 $ax+c$，`--form a,b,c` 代表 $ax+b2^n+c$。以负号起始时写成 `--form=-2,2,-1`。按需重复此参数。
- 第一个例子对所有位数都没有局部障碍。第二个例子只允许奇数位。第三个例子总有一项被 3 整除。算法逐个检查不超过一次式条数的奇素数和斜率的奇素因子，按共同周期的最大公约数合并状态。
- 默认检验非负实多项式。`--tree` 专指子立方体指示的非负组合，包括任意固定位、按位提问并给各叶非负权的决定树。命令中的深度等于能提问的最大位数。对多项式的平方作检验，原多项式的次数应减半。
- `--min-degree`、`--min-alpha`、`--max-factors` 都可省略。默认先取最少的总素因子数，再选更大的次数比例，最后比较筛限。筛选的对象是已复算的方案。若表中没有给定维数，程序先试构造小次数权。`--local-only` 跳过全部筛权选择。

| 输出 | 如何判读 |
| --- | --- |
| `status=asymptotic` | 对所有充分大的允许位数，有一份满足参数的证书 |
| `status=locally_obstructed` | 周期条件无解，所有足够大的位数都被固定的小素数阻止 |
| `status=no_matching_certificate` | 存在允许位数，本次试过的筛权没有满足所有指标 |
| `status=local_only` | 有允许位数，只做了局部判定 |
| `geometry_from_bits` | 正性、奇性和行列式条件的充分起点。筛法起效位数仍未知 |
| `restrictions` | 每个素数对应的允许位数余类，需要全部满足 |
| `valid_classes`、`period`、`density` | 一个周期内的可行余类数、周期及可行位数密度 |
| `residue_witness` | 一个允许的位数余类，数值 0 代表整周期倍数 |
| `R`、`degree_fraction`、`cutoff_exponent` | 计重数的总素因子上限 $R$、次数比例 $\delta$ 和最小素因子下限 $N^\alpha$ 的指数 $\alpha$ |

正性或奇性假设不成立、两式恒成比例时，程序说明哪条假设未满足。此时本定理没有判定这些式子的实际解集。斜率的奇素因子用试除获得，局部计算适合斜率较小或容易分解的输入。很大的局部周期和多个共同周期因子仍可能需要较多内存。

## 2　选取、生成或复核参数

已知式子条数时，可以只查维数。每行参数是一个整体，次数、筛限和总限额要配套使用。

完整输出含原始参数，复核时忽略输入中的主项、预期次数等派生字段。`transfer.py --input` 只重算筛权。对树检验重算时仍须加 `--tree`。`beta_check.py` 比对逐因子权的质量和完整能量，按剩余高度另做一次积分。`--brief` 省略原始系数的结果只供阅读。

**自行搜索。** 第一条用标准库作整数消元。`tune.py` 需要 NumPy、SciPy 来提出候选。`condition.py` 用高精度三角分解和 NumPy 求方向。输出前均用原始有理积分复算。建议器可能因浮点精度或所选基不合适找不到方向。

`--degree` 在上面三种求解器中指构造系数时的加权次数。`--denominator M` 指检验次数或深度为 $\lfloor n/M\rfloor$。`--alpha` 指筛限指数。`--h h` 切换到原变化间隔估计，次数比例为 $2^{-h}$。同一份原始参数可以分别用 `degree.py` 和 `transfer.py` 检验。前者保留旧估计，后者使用固定分母极限和逐位递推。

## 3　给实际的有限点集做证书

若 $E$ 是非空的 $n$ 位点集，`gram.py` 给出对**所有**次数不超过 $d$ 的实多项式 $P$ 同时成立的

$$
\text{lower}\cdot\mathbb E P^2\le\mathbb E_E P^2
 \le \text{upper}\cdot\mathbb E P^2 .
$$

这里的 `--degree` 是 $P$ 本身的次数。与上一节的渐近定理分开使用。生成需要 NumPy，复核只用标准库。

这里 `--form` 只接受具体的 $ax+c$。`few` 要求各值大于 1，乘积无平方因子，所有素因子大于 `cutoff`，总数至多 `factors`。`rough` 只排除不大于 `cutoff` 的素因子。`prime` 要求各值均为素数，不加额外筛限。也可用 `--points` 代替全部 `--form`，读取空白分隔的十进制整数，范围为 $[0,2^n)$，重复点只计一次。

- 用整数 Walsh 变换重建 $G_{S,T}=\sum_{x\in E}\chi_{S\triangle T}(x)$。对两端分别将目标矩阵减去一个整数三角矩阵乘其转置的有理倍数，逐行检查剩余矩阵严格对角占优。见 Lean 中的整数证书。若返回下界 0，只用了平方非负。
- 程序支持 1 至 26 位，矩阵阶数 $\sum_{i=0}^d\binom ni$ 至多 1200。`few` 和 `prime` 的端点最大值至多 $10^8$，`cutoff` 至多 $10^7$。运行时间由 $n2^n$ 和矩阵阶数的三次方决定。`--out` 拒绝覆盖已有证书，`--check` 会从命令指定的原始点集重新构造矩阵。

## 4　读位、改变分布和指数权

这几步可独立使用，也可沿同一份证书往下算。完整 JSON 可以传给下一步或 `--verify`，`--brief` 只供阅读。`--verify` 从输入参数计算各项条件，比较整份输出。比例以原始位数 $n$ 为分母。

### 4.1　给不同的叶指定不同上限

- `--leaf` 的三项为最多读位比例、叶上非负多项式次数比例、固定位的连续区段数比例。第三项省略表示位置任意，0 表示区段数有预先给定的 $o(n)$ 上界。可混用不同的叶。
- `--square-leaf` 的第二项是平方前次数的**两倍**。例中第一类叶直接给 $n/188$ 次平方比较，第二类先读至多 $n/72$ 位，剩余位置给 $n/464$ 次平方比较。`--index` 从 0 起，先列所有普通叶，再列平方叶。`--read` 和 `--degree` 指定的单独一类放在最后。
- 上例第 4 条命令将第 2 类叶上的其余位分两组。固定一组后另一组内各位独立，取 1 概率在 $[0.46,0.54]$，保留 $n/50000$ 次平方比较。随后令 $|X|\le1$ 为任意一次统计量，乘 $\exp(n(T_1(X)-T_2(X)/4)/25000)$。可额外给 $\lfloor n/250000\rfloor$ 次平方评分。最后一条命令从最初的筛权参数开始重算。

### 4.2　独立偏置、交互和条件块

`--limit` 直接假定任意已知的平方比较，免去筛法输入。此时 `sieve=null`，还需调用者给出原比较和密度上界的依据。`--input` 则复核原筛权和叶参数。`tilt.py --degree` 及平方比较分支的 `potential.py --score` 都是**平方前**的次数比例。

| 分布假设 | 如何给参数 |
| --- | --- |
| 独立位 | `--product` 是每位概率偏离 $1/2$ 的上界。`--mean-cost` 直接给平均费用上限，每位费用为 $1/2-\sqrt{p(1-p)}$。`gibbs.py` 会报告抽象保证的严格边界 |
| 对数密度 $H$ 为低次多项式 | `--field` 是每一位的条件对数概率比绝对值的一半的上界，`--interaction-degree` 是 $H$ 的次数。还可给 `--interaction-sum` 二阶行和与 `--mean-square` 条件场均方上界 |
| 显式的 $H$ | `--model` 接收各个符号单项式的有理系数与位置列表，位置从 0 起。程序合并同类项后算出结构参数，单张表不能自动证明整族的统一性 |
| 分组条件独立 | `--colors` 给组数。每组给定全部组外位后，组内各位独立时用 `--deviation`。分块独立时用 `--profile` 读 JSON 数组。例如 `[{"share":"1/100","laws":[[1,0,0,1],[0,1,1,0]]}]` 允许至多 $n/100$ 个位置组成条件相同或相反的两位块，未列位置须条件均匀且独立 |
| 森林或一般奇偶权 | `--forest` 是独立边上子位与父位相同的概率偏差，分量根独立公平。一般关系用 `--parity` 给因子参数绝对值的一半、`--width` 给最大长度，可给 `--excess` 冗余数比例。这一分支只作概率检验 |

### 4.3　自己估计指数权的次数

- `--term` 依次给统计量次数 $q$、倍率 $\sigma$ 和从零次起的切比雪夫系数 $a_j$，权为 $\exp(n\sigma V(X))$，其中 $V=\sum a_jT_j$、$|X|\le1$。`threshold_lower`、`threshold_upper` 夹住 $\max_{[-1,1]}\sum j a_jT_j$。`contacts` 是所有全局峰值的不同角度接触阶，`transition_power` 是固定形状下的临界尺度指数。
- `potential.py --finite` 输入已含实际倍率的系数，以有理界夹住达到目标相对误差所需的最低次数。即使次数达数十亿也不用展开系数。`relative.py` 针对可展开的规模直接找多项式及最优误差的双侧证书。`--length L` 在 $[0,L]$ 上逼近 $e^x$，`--potential` 在 $[-1,1]$ 上逼近 $e^V$。`--degree` 指定次数，`--target` 反求最低次数。生成使用 mpmath，核验只需标准库。若候选未能分离临界点，可增加 `--guard`。搜索失败不代表该次数不可能。
- 多个 `--term` 或以下 `--grid-term` 可混用。接 `--input` 时，每一项都会检查与评分合用后是否仍有严格余量。传入平方比较时会自动对平方根分配次数。

### 4.4　整数值统计量

`lattice.py` 中 `--n` 为格点右端，左端是 0。`--ratio r` 逼近 $r^{-k}$，`--node r,m` 用一次或多次来指定 $\sum r_j^k P_j(k)$ 一致逼近 1，每项 $\deg P_j<m_j$。`--scale-only` 只求半径估计和临界量。其余命令采用整格有理交错。`potential.py --grid-term q,κ,r` 则给原始 $n$ 位上的整数值统计量 $K$ 指定次数 $q$、格长上限 $\lfloor\kappa n\rfloor$ 及权 $r^{-2K}$。

### 4.5　有限样本重新加权

运行完第 3 节的 `mirror.json` 示例后，可在同一表上继续。

`--product` 和 `--product-degree` 必须同时给，分别是独立位偏差与保留的平方前整数次数。`--relative` 输入的是实际权的**平方根**的逼近证书，可重复。配套的 `--stat-degree` 逐项给统计量的次数，全部省略时均取 1。第一例覆盖 $W=e^{2X}$，其中 $X$ 在 $[0,2/5]$ 内。第二例在偏置分布上另乘 $(11/10)^{2K}$，其中 $K$ 是 $0,\ldots,8$ 内的一次整数统计量。`score_degree` 给可继续打分的次数。下界为零时没有按条件概率归一的双侧界。两种有限上界只针对这张表，未给出渐近筛法的起点。

### 4.6　共用的临界曲线与大次数判定

单独用这组工具只需第 1 节中的目录设置和 。生成候选需要 NumPy，`curve.py` 和 `large_degree.py` 的 `--verify` 只依赖标准库。交错点也可用标准库重放，多于两千个点建议保留 NumPy 以启用分块整数运算。

- `curve.py` 核对[极限曲线](../../docs/assets/DIGITAL-CURVE.md)。`--margin b` 计算 $\mathcal C(b)$ 的有理上下界，`--target e` 反求严格夹住 $b_e$ 的区间。格点和连续区间使用[相同的第二项系数](../../docs/assets/DIGITAL-SCALING.md)。1% 时 $2.4314928930527<b_e<2.4314928930547$。在 $[-1,1]$ 上逼近 $e^{tx}$ 的最低次数是 $t+b_e(t/2)^{1/3}+o(t^{1/3})$，不能用前两项直接取整。
- `large_degree.py` 直接核对[给定有限输入](../../docs/assets/DIGITAL-CAYLEY.md)。`--length` 和 `--potential` 与第 4.3 节相同。`minimum_degree_lower` 与 `minimum_degree_upper` 相等时已证明最低次数。上例分别为 1,000,001,930 和 3,000,000,205。`--guess` 可给原始试探次数，`--order` 调整辅助有理函数中解析部分的次数，`--digits` 调整试探幅度的精度。计算器不展开高次多项式，倍率较小或主峰在内部时可用 `relative.py`，只需粗界也可用 `potential.py --finite`。
- `alternation.py` 从中等规模的次数证书选取有理点。默认读 `rejected`，也能选 `--side passed`。`--simple` 跳过有理相位修正。核验只读新的权和点组，`dual_lower` 是全段相对误差的下界，`dual_upper` 只约束这组点的对偶商。约去频率公因数或反射后，输出的次数和系数均对应约化后的问题。
在该目录下导入模块即可。`coeff` 为有理切比雪夫系数，`points` 为严格递减的整数序列，各项绝对值至多为正整数公分母 `grid`，公分母至多 $2^{48}$。例如 `alternation.certificate([0, 10], 8, [8, 4, 0, -4, -8])` 在 5 个点上给出 3 次逼近下界。点对总工作量为平方级。

### 4.7　最坏截断损失、临界余量及实际点集

下面的截断、曲线和极限系数计算只用标准库，输入参数均可写有理数。

- `projection.py` 计算改变分布后乘密度平方根、再截回低次时的最坏平方范数损失。`--n` 是位数，`--score d` 为新评分次数，`--cutoff D` 为原比较次数，均按平方前计算。`--product` 给每位概率离 $1/2$ 的上限，或改用 `--cost` 直接给[转角正弦平方](../../docs/assets/DIGITAL-PROJECTION.md)，后者适用于一般乘积空间。`--max-tail` 替代 `--cutoff`，输出最低可用截断次数的区间。上例两端都为 100000000003310285139815。`--bits` 表示绝对误差位数，默认 80。分辨率不足时可调高。`--brief` 只显示摘要，不能用来重放。
- `edge.py` 输入 [Airy 半轴核](../../docs/assets/DIGITAL-EDGE.md)的平移，输出算子范数平方的严格外包。`--size` 为 2 至 512 的偶数，默认 144。该曲线计算[截断的临界误差](../../docs/assets/DIGITAL-EDGE.md)。与第 4.6 节的均匀相对逼近有不同的归一化和目标函数。
- `sharp.py` 计算[实际取样权的最坏临界增量](../../docs/assets/DIGITAL-SHARP.md)，`--degree` 是线性评分次数比例，`--upper` 是原比较上界，默认一。`--shift` 输入这里定义的标准化位置 $\xi$，与 `edge.py` 的位置尺度不同。`--gain` 反求使极限增量等于给定值的位置。`critical_coefficient` 是实际临界系数，`projection_coefficient` 是只用截断损失的充分系数。结果给出公式的有理外包，不包含有限位数的误差界。评分次数固定时另用[二项临界公式](../../docs/assets/DIGITAL-WINDOW.md)。

有实际点集时，`gram.py` 的 `--product` 默认用新的有限投影界，另加 `--centered j` 用原表的全部 Walsh 系数，单独估计最高到第 $j$ 阶的偏置项。该选项需要 NumPy，限制为 1 至 26 位，评分空间至多 1200 维。较大阶的工作量随二项系数增长，建议先用 1 或 2。也可设 0，仅计算绝对值超集和、零阶矩阵及质量修正。与上一节的 `--relative` 串联时，先保证 `--product-degree` 覆盖后续逼近和评分的总次数。

`normalized_lower` 和 `normalized_upper` 已除去偏置后的样本质量。`lower` 和 `upper` 为除之前的界。

### 4.8　评分次数可变化，或原矩阵太大

[任意次数下的实际比较](../../docs/assets/DIGITAL-ALL-DEGREES.md)允许从常数次到线性次的任意序列，要求概率偏差固定在 $(0,1/2)$ 且与次数比例之和同 $1/2$ 保持固定间隔。`uniform.py` 的 `--product` 输入每一位的概率偏差上限，`--upper` 输入原平方比较上界，`--gain` 为希望增加的量，两者默认一。`--cap` 是取样密度上限，定理要求趋于无穷且至多多项式增长。若只估算截断位置，改用 `--cost` 输入转角正弦平方，目标损失为 `gain/cap`。`center` 是基准，`width` 是移动一个单位的尺度，`estimate` 是按目标移动后的位置。三者都只夹住[解析公式](../../docs/assets/DIGITAL-UNIFORM.md)的值，不包含渐近余项。

有限压缩计算器核对 `projection.py` 的同一个有限截断损失，适用于矩阵很大、切口在临界位置附近或其右侧的情形。上例只用 37 个圆周节点，已证明最低截断次数是 **200000000000000760196336**。最后一行把精度提高到 54 位单独核对通过点。`--cost`、`--product` 在这个有限计算器中只是同一个旋转参数的两种输入方式。

- `--relative-bits` 指相对误差位数，给定 `--cutoff` 时默认 24 位，反求 `--max-tail` 时自动选取。`--guess` 允许指定反求初值，复核只使用相邻点的严格界。
- 默认先试向量和迹，界太宽时尝试整数正定判别。`--pencil` 直接使用后者，复查每个端点只需要一个整数位置及公共参数。`--verify` 必须使用未经 `--brief` 省略的完整记录。
- 当前只支持 $0<d\le D<n-1$、$0<p<1-d/n$，还有[节点、截断长度和精度检查](../../docs/assets/DIGITAL-COMPRESSED.md)。遇到报错可用原三对角递推核对规模较小的一端。运行环境和更多参数见[本地复算](../../docs/worklog/2026-12-27-digit-weights.md)。

### 4.9　分层平方比较与多段汉明区间

若权重只依赖二进制串中 1 的个数，参见[分层检验与符号分类](../../docs/assets/DIGITAL-LAYERS.md)和[通用降次定理](../../docs/assets/DIGITAL-LAYER-PRICE.md)。以下工具均可用  直接运行。`--degree` 是原多项式的次数上限。

| 手头的数据 | 使用入口 | 如何读结果 |
| --- | --- | --- |
| 一组确定的带符号层总质量 | `layers.py check` | `valid` 表示平方和是否总非正，失败给出反例 |
| 每层的评分，权重与上界都未定 | `layers.py classify` | `unsafe_degrees` 是只查对称项可能漏判的闭区间 |
| 只知正负层，求从对称项到一对坐标差的代价 | `layers.py step` | `optimum` 是平方乘数的精确值，`all_spread` 为真时也适用于全部离差 |
| 只判断全部离差有无有限补偿 | `layers.py finite` | 线性计数，若无有限值会给出最早失效的项和反例节点 |
| 要控制所有层内离差 | `layer_exchange.py` | 给出最优通用乘数的有理上下界或判明没有有限值 |
| 同偏置独立位上的若干区间 | `layer_bands.py` | 夹住最坏平方占比，或给出满足目标的最小整数半径 |

- `--signed` 的每项为 `层号:该层总质量`。输入若是点权，先乘该层点数 $\binom nk$。省略的层为零。`--spread` 只查减去每层均值后的离差。
- 反例中 `pairs=j` 和 `coefficients=[c₀,c₁,…]` 表示 $\prod_{i=1}^j(x_{2i-1}-x_{2i})\sum_a c_a |x|^a$。首例给出两对坐标差及严格正的原平方和 $1/6$。`classify` 反例中的 `layer_weights` 是乘以评分差之前的非负层总质量。
- `finite` 只读取标出的层。上例中删两对坐标后，负层全部失效，第 5 层仍在，因此没有有限补偿。参见完整 Lean 判据。
- `--factor` 只乘目标检验的负项。`layer_exchange.py` 的 `--bits` 是相对误差位数，`enough=null` 表示当前区间仍无法判定。`witness.factor` 记录被反例严格推翻的数值。最后一例只查一对坐标差得到 12，控制全部离差要用 336。
- 对一般一元整数节点，在 `tools/digital_sieve` 下可调用 `layer_exchange.transfer(degree, order, costs, gains)`。两个字典各给节点和非负乘子，节点不能重叠。原检验次数为 `degree`，目标次数为 `degree-order`。

[多段区间程序](../../docs/assets/DIGITAL-LAYER-BANDS.md)的 `--interval` 取闭区间并集。`--probability` 是每位为一的概率，默认一半。`--spread` 可只看层内离差。`--bits` 在这里指占比的绝对误差位数。反求时用 `--target` 和整数 `--center`，后者默认取 `n//2`，事件为偏离中心至少 `radius`。`--verify` 读取完整记录，`--brief` 只用于显示结论。

最后一行独立核验均匀偶数位的双尾结论，并输出前一半径的反例，系数按 $k-n/2$ 的升幂给出。适用范围、$10^{60}$ 位的另一个例子和测试见[复算记录](../../docs/worklog/2026-12-28-digital-layers.md)。

## 5　方法与证书索引

| 要核对的环节 | 程序及输入 | 数学依据 |
| --- | --- | --- |
| 线性扣分的构造、连续形状的下界 | budget、shape、dual、barrier、参数 | [一维门槛](../../docs/assets/DIGITAL-THRESHOLDS.md) |
| 半直线常数 | airy | [三分之一次项](../../docs/assets/DIGITAL-AIRY.md) |
| 等额扣分的构造和下界 | cap、参数 | [每式一个大因子](../../docs/assets/DIGITAL-CAP.md) |
| 任意除数系数的必要界和充分界 | factor_bounds、spectrum | [逐因子配方](../../docs/assets/DIGITAL-FACTORS.md)、[有限计数矩阵](../../docs/assets/DIGITAL-SPECTRUM.md) |
| 平方根项的两侧 | constant_lower、interaction、交互系数、finite_interaction | [极限常数与有限维修正](../../docs/assets/DIGITAL-CONSTANT.md) |
| 逐因子权及两种积分 | powers、短表、beta_check、tune、condition | [对数幂和与窄带](../../docs/assets/DIGITAL-POWERS.md) |
| 两套次数检查 | degree、参数、transfer、加强参数 | [间隔法](../../docs/assets/DIGITAL-GAPS.md)、[固定分母法](../../docs/assets/DIGITAL-TRANSFER.md) |
| 允许位数、有限样本 | family、gram | [周期合并](../../docs/assets/DIGITAL-FAMILY.md)、[有限证书记录](../../docs/worklog/2026-12-27-digital-sieve.md) |
| 同表混合读位和低次评分 | intervals、mixed、测试 | [自由区间的三维递推](../../docs/assets/DIGITAL-MIXED.md) |
| 相关分布及必要界 | tilt、gibbs、分组测试、偏置测试 | [条件分块](../../docs/assets/DIGITAL-TILT.md)、[反向梯度](../../docs/assets/DIGITAL-GIBBS.md)、[独立位分界](../../docs/assets/DIGITAL-PRODUCT.md) |
| 整段相对误差 | potential、contact、relative、测试 | [临界次数](../../docs/assets/DIGITAL-RELATIVE.md)、[临界尺度](../../docs/assets/DIGITAL-CONTACT.md) |
| 整数格与多个底数 | lattice、测试 | [共同临界曲线](../../docs/assets/DIGITAL-LATTICE.md)、[精确证书与大规模界](../../docs/assets/DIGITAL-LATTICE-CERT.md) |
| 多个最高点与临界参数 | curve、测试 | [多峰极限](../../docs/assets/DIGITAL-LOCAL.md)、[共同尺度](../../docs/assets/DIGITAL-SCALING.md)、[有理包络](../../docs/assets/DIGITAL-CURVE.md) |
| 大次数与独立的交错下界 | large_degree、alternation、测试 | [共形求积](../../docs/assets/DIGITAL-CAYLEY.md)、有限 Lean 引理 |
| 有限截断误差与最低次数 | projection、独立消元 | [三对角递推](../../docs/assets/DIGITAL-PROJECTION.md)、[固定次数](../../docs/assets/DIGITAL-WINDOW.md)、有限引理 |
| 有符号层权、通用乘数 | layers、整数矩、交错证书、测试、降次测试 | [分层检验](../../docs/assets/DIGITAL-LAYERS.md)、[一般降次](../../docs/assets/DIGITAL-LAYER-PRICE.md)、分层 Lean、降次 Lean |
| 多段区间与最低双尾半径 | 边界递推、幂和复算、测试 | [区间与误差证明](../../docs/assets/DIGITAL-LAYER-BANDS.md) |
| 利用实际点集 | centered、整盒枚举 | [同阶矩阵](../../docs/assets/DIGITAL-CENTERED.md) |
| 线性次数的临界增量 | edge、sharp、积分、相位 | [截断损失](../../docs/assets/DIGITAL-EDGE.md)、[实际增量](../../docs/assets/DIGITAL-SHARP.md)、[补偿构造](../../docs/assets/DIGITAL-COMPENSATION.md)、有限引理 |
| 任意次数下的两种位置 | uniform、定点区间、测试 | [尾部](../../docs/assets/DIGITAL-UNIFORM.md)、[实际取样](../../docs/assets/DIGITAL-ALL-DEGREES.md) |
| 大矩阵压缩与正定性 | fast_projection、整数消元、测试 | [证明](../../docs/assets/DIGITAL-COMPRESSED.md)、有限引理 |
| 研究台来源和有限引理 | verify、固定摘要、一般测试、转移测试 | [重放范围](../../docs/worklog/2026-12-27-digital-sieve.md) |

数值表只保存原始参数及系数。`profiles.json` 中 `reuse` 是同维 `tuned.json` 的从零开始的行号，只借用基和系数。较大的 $k$ 若仅需存在性限额，可直接运行 ，无需展开逐因子高次多项式。该命令不输出全部数位参数。
