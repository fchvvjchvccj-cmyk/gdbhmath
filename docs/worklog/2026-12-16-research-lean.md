# 五个研究对话的逐轮 Lean 核验

整理　**Le Cao**　·　[首页](../../README.md) · [总索引](../README.md) · [推导、计算与复核记录](README.md)

*阶段记录。结论以当时的输入、参数和核验范围为限。*

2026-12-16 · 核验入口 · 计算环境指南

## 跟进办法

五个来源独立推进，逐页读取到上次的已完成轮次，先补较早的轮次，再处理新结果。检查每轮最终报告、文档和已发布的更正。仅同步名单的消息跳过，附有新数学内容的回复单独检查。下表的最后一列只表示已读位置。一个方向有若干定理入库，不代表该方向的整轮研究已全部核验。

| --- | --- | --- |
| 量子相位 `` | ``、``、第三轮 ``、第四轮 ``、第五轮 ``、第六轮 ``、第七轮 `` | `` |
| 联合筛法 `` | ``、``、换权补充 ``、第三轮 ``、第四轮 ``、第五轮 ``、第六轮 ``、第七轮 `` | `` |
| 信息下限 `` | ``、``、带噪补充 ``、第三轮 ``、第四轮 ``、第五轮 ``、第六轮 ``、第七轮 `` | `` |
| 信息几何 `` | ``、第二轮 ``、第三轮 ``、第四轮 ``、第五轮 ``、第六轮 `` | `` |
| 晶体衍射 `` | 首轮 ``、第二轮 ``、第三轮 ``、第四轮 ``、第五轮 ``、第六轮 `` | `` |

## 第一批已证内容

命名空间为 `GoldbachResearch`。研究笔记的段号按本次核验时的版本。定理的量词和取整以 Lean 文件为准。

- ResearchRows 以 `Nat.primeFactorsList` 和 `RoughRow` 表示带重数的实际素因子，证明长度在 1 至 4 间、长度 1 等价于素数，以及四因子的上限。
- ResearchPhase 对应[相位首轮 §3](../research-quantum/PHASES.md)和[移动阈值 §1](../research-quantum/PHASE-MOVING.md)。`recover_prime_count` 从一个本原三次单位根的复读数恢复有限集素数个数。`moving_difference` 正好选出两个因子均小的半素数，`smallPair_iff` 允许平方。
- ResearchSieve 对应[固定联合权](../research-quantum/CROSS-PAIRS.md)和[局部权 §1–2](../research-quantum/CROSS-PAIR-LOCAL.md)。可见因子先去重，每个无序异底低乘积计一次。`sieve_row` 和 `sieve_lower` 证明 $1-r+n+xy$ 及其有限和给出下界。允许每行不同的整数切点。这里直接按行计数，未形式化全部模数查询的费用。
- ResearchIntervals 从 $M^6\le z^{25}$、$z\ge4$ 及区间条件推出两组假设。$A$ 取左端上整，$B$ 取右端下整，下端最后一个小整数为 $\lfloor\sqrt{A-1}\rfloor$，上端为 $\lfloor\sqrt B\rfloor$。$Y$ 是允许的最大低乘积，满足 $Y^2B<A^2$。若右端为整数，原半开区间排除该端点。`pair_of_positive_sieve` 还要求反射端为素数且筛权和严格为正。没有证明这个正性前提。
- ResearchObservations 对应[同列删减](../assets/CROSS-CUBE-SIEVE.md)和[三段反例](../assets/POSITION-FINITE-CERTIFICATES.md)。`attainable_gap_iff` 对同一有限支撑上的任意交换加法群值观测成立，假设所有素数列相同，允许共同报告随删减而变。位置模型 `Position66` 直接验证完整支撑和三段读数，同读数必同时判零，但最大素数计数差为 1。两份见证是 $\{35,47,59\}$ 和 $\{37,49,55\}$。
- ResearchNoise 固定 [6834 的八行报告](../research-geometry/BENCHMARKS.md)，以 $\{3713,4861\}$ 和 $\{4841,6241\}$ 配上相同六行。核验反射素性、预筛、基础及联合读数、素数数目 1 对 0。最初试图覆盖全部 $d\le854$ 被否决，$103$ 整除 4841，超出基础范围且为单素数。`equal_report` 只断言原报告所需模数相等。`query_gap` 对任意半开整数区间及模数证明读数相差至多 1，`shared_answers` 给出误差半径至少 $1/2$ 时的公共回答函数。因此即使能看见全部回答也无法统一判零。表中使用内核归约，无原生执行公理。
- ResearchGeometry 对应[截断 §1](../research-geometry/CLIPPING.md)和[分离 §1](../research-geometry/SEPARATION.md)。`clipping_bounds` 在 $D<q$ 时证明负权行数、两档截断计数界与三档精确恢复。`capacity_certificate` 给出单位容量和投影误差下的对偶下界。
- ResearchDiffraction 对应[相位同步 §1](../research-diffraction/PHASE-SYNCHRONIZATION.md)。`phase_synchronization` 以奇素数循环群上的非零复函数、倍频及单列递推的实角误差为输入。当 $b+3d<\pi/2$ 时，用有限维线性方程校正，所得特征为 $\xi^{k.\mathrm{val}}$，$\xi^p=1$，每点校正角至多 $d$。未从原始带噪傅里叶振幅推导输入误差。
- ResearchAudit 导入全批并逐项执行 `#print axioms`。43 条公开定理的依赖均在 `propext`、`Classical.choice`、`Quot.sound` 内，无占位证明和自添公理。

## 第二批已证内容

晶体衍射首轮最终报告已和原稿 原版本 核对。单点精确恢复与对角加一列的带噪恢复使用不同的假设。联合筛法在 原版本 新增的换权式也已对照原文。三个方向的复用清单及已在首批核验的 6834 带噪结论不重复计数。

- ResearchDiagonal 对应[单点定理 §2](../research-diffraction/DIAGONAL-BISPECTRUM.md)。在奇素数阶循环群上固定任意非零频率和任一本原根。对非常值有理向量，`Diagonal.recover_rational` 证明未归一化的一个复对角双谱值相等，当且仅当两向量相差循环平移和加法常量。`Diagonal.recover_subset` 排除了非空真子集的常量歧义。证明通过两次自同构得到四次幂关系，再用有限阶与圆分域单位根群阶排除额外根，最后由有限傅里叶反演回到原向量。结论只涉及精确读数，未给出抗噪保证、解码耗时或绝对平移位置。
- ResearchChannels 补齐[移动阈值 §2](../research-quantum/PHASE-MOVING.md)。在首批的逐行条件和 $t^2<q<(u+1)^2$、$t\le u$ 下，`fourthLoss_iff` 把指数 4 的损失分成两类。半素数的两个因子都大于 $t$，或三因子的最大因子在 $(t,u]$。`two_channels` 与 `decode_channels` 证明一般单位复相位的差公式以及取 $i$ 后用实部、虚部反解两个干扰计数的等式。平方半素数可以同时命中两项。
- ResearchReflection 对应[联合筛法 §6](../research-quantum/CROSS-PAIR-BILINEAR.md)和[参考波式 (5)](../research-diffraction/ARITHMETIC-BISPECTRUM.md)。`Reflection.fold_pairs` 将对数素数反射和折到右半区间并扣除一次中点。`Reflection.abel_bound` 用闭前缀和右开前缀夹住连续积分，`weight_mono` 核验对数乘积权单调。令 $M=2(n+2)$，$w_i=\log(n+2+i)\log(n+2-i)$。若两种前缀的误差均不超过 $\varepsilon$，参考波分解的误差不超过 $\eta$，则 `Reflection.transfer` 给出

$$
\left|\langle E,E\rangle_M+2\sum_{i=0}^n w_i D_i+4\rho+w_0\mathbf1_{\mathbb P}(n+2)\right|
\le \eta+2w_0\varepsilon .
$$

这里 $E=f-G$，$f$ 为对数素数权，$D_i$ 为有符号原子质量。两条解析估计是输入。结论核验了换权的符号、端点和误差传递，尚未在 Lean 中证明所需的素数分布估计。

## 第三批已证内容

本批对应量子相位、联合筛法及信息下限的第三轮，信息几何及晶体衍射的第二轮。已核对各轮最终报告、同步中的更正及反例。只用五个来源中已经完成的材料。下列各项中，有限集合、必要条件和额外假设按定理分别列出。

- ResearchHighPhase 对应[高阈值式 (1)](../research-quantum/PHASE-MATRIX.md)与[判存 §1](../assets/ZERO-PHASE-TESTS.md)。沿用带重数的筛后行，要求两个切点有效且 $t^2<q<(u+1)^2$、$q<(u+1)z^2$。后一条排除三因子行在高阈值仍有大底数的可能。证明 $-(\Re+\Im)Z(t)/2+(\Re-\Im)Z(u)/2=G-D_4$，$D_4$ 计全部四因子行。两个独立圆盘的最坏误差恰为 $(e+f)/\sqrt 2$，给出取等扰动。另对两段各自的低阈值，证明合并信号及段长能解出 $P_1+2P_2$ 并判存。未从这个值恢复无权总数。
- ResearchSupply 对应[供给式 (1)](../research-quantum/CROSS-PAIR-SUPPLY.md)。对排好序的三因子表，在 $z\le a\le C$、$abc<M\le z(C+1)(H+1)$ 和 $C\le H\le Z\le D$ 下证明逐行付款减跨边等于 $-N_--N_++R_{\rm sq}$，含重底。给定原筛权等式和带余项的反射分解后，对任意有限带标签族得到 $\Xi=G-\mathscr E-N_--N_++R_{\rm sq}+\mathrm{err}$。两条分解作为输入假设，素数供应与余项估计仍待证明。另对[两类交换 §3](../research-quantum/CROSS-PAIR-MODULUS.md)，证明配平方程的全部非负整数解为 $(3k,4k,6k)$，未证明真实端点一定能组装这些交换。同步更正把上界方案的预设区间数从每模数 12 个收紧到 2 个，尚未在 Lean 核算。
- ResearchAdaptive 同时处理[逐模数预算](../assets/ZERO-PREFIX-BUDGET.md)与[几何下界 §2](../research-geometry/PREFIX-LOWER.md)。`charge` 证明两侧整段倍数数相等时，有差异的前缀必须横穿该段且负侧有可收费的一行。`prefix_budget` 用不重用行得到单次损失至多为窗口容量乘最大组增益。`surviving` 沿全负侧记录对任意确定性查询树归纳，剩余组可任取子集同时翻转，问答完整记录相同。剩余总增益至少为原增益减去该路径的累计费用。真实交换组、素数差权重及短段容量的解析规模仍需外部证明。
- ResearchOdd 对应[788250 的整数分离](../research-geometry/ODD.md)。由零读数和最小素因子缩小范围，内核试除筛出并双向核验全部九条合法合数行。六列度数、其余小模数零读数和六行总数已迫使每个单位子集恰含一个素数，给出可达实例。实权可在两组三角形的每条边赋 $1/2$，允许重复时可选两次 786769，均在这些整除列上得到零侧。此处只使用基础列，未另行编码 788250 的六个联合量。对于[1764900 的五行报告](../research-integrality/COUNTEREXAMPLES.md)，`center_count` 从中心及两块度方程推得非负整数模型恰含一个素数，未核验该报告支撑的完备性。
- ResearchSeven 核验同一偶数的[另一份七行交换](../research-integrality/COUNTEREXAMPLES.md)。实际位置无重行，反射端为素数，两侧素数数为 1 和 0。对每个 $d\le1328$ 比对命中行的平方与立方四个后缀标志，核对可见标签、阈值、联合对数和二阶矩 15。对任意整数 $199\le t<4441$，两边以 $i$ 为相位的绝对和分别是 $6-i$ 与 $7$。因此区间内两次读数之差在两边均为零，绝对读数却可以区分。
- ResearchDiagonal 和 ResearchFifth 从上批反演公式证明素数阶有理向量的能量等式。模 5 两个等重直方图若能共享半径 $e$ 的双频强度读数，必须满足 $5|\Delta\sum n_i^2|\le8e$。直接从上述两组七行位置得到平方和 21 和 17，故半径 2 也能分开。本次没有核验另两组大样本的平方和。
- ResearchGrid 对应[低精度选频 §1–2](../research-diffraction/LOW-FREQUENCY.md)。用实际余数和频率 $2/5$ 的复指数证明指定正例与列出的 16 个零侧的最小强度差恰为 $8\sqrt5$，在 4841、5141 组合处取等号。闭误差半径达到 $4\sqrt5$ 时两侧可共享读数。换用另一正例后，模 5 的余数多重集与一份零侧相同，所有模 5 频率都不能区分这对。这里核验的是指定位置的频谱，没有由原报告穷尽所有候选。

## 第四批已证内容

本批核对量子相位、联合筛法和信息下限的第四轮，信息几何和晶体衍射的第三轮，另核对同轮的临界库存、矩消元、共享行价格与跨目标变差补充。以下把七行报告和五行报告分开。单比特恒等式由两个方向独立提出，在 Lean 中共用一份证明。

### 有限报告、整数约束与精度

- ResearchOneBit 依据[信息下限的单比特证明](../assets/ZERO-ONE-BIT.md)和[信息几何的查询方案](../research-geometry/SEVEN.md)。对 $M=1764900$、$882450\le q<M$，要求反射端为素数，除九个指定标签外的 $2\le d\le1328$ 均不整除 $q$。两标签或一个 $113^2$ 命中已迫使余因子也是标签。对九标签的全部有重三元组，以 7、11、13 的必要试除条件剔除不可能的反射端。直接证明每一行有 $[q\text{ 素}]+v=1+t_{23}+[12769\mid q]$，且平方命中等价于 $q=906599$ 或 $932137$。由七行总量、九个标签各命中一次和 $T_{23}=2$ 推出 $P=F(12769)\le1$，无须其他五个联合量。两单点、重复使用模数 113 的三次自适应或四次预设前缀均给出恢复上界。
- ResearchOneBitNoise 核验另一对真实异号见证，在两侧各自两两互素的条件下处理 $d\ne1$。对 $d=1$，把任意截断归到有限位置并的最后一行，得到前缀差为 0 或 1。任意半开区间的读数相差至多 1。闭误差 $e\ge1/2$ 时可以共享整份回答函数，$e<1/2$ 时一次平方查询可判存。该充要条件不假设查询次数上限。
- ResearchSevenShift 核验[全报告模 5 反例](../research-diffraction/SEVEN-SPECTRUM.md)。上条噪声见证和此处的频谱见证都比对了四种后缀、联合量和二阶矩。频谱见证两侧素数数为 1 与 0，余数平移 3，所有模 5 强度和闭合复双谱同时相等。这与第三批用两个频率分开另一对指定输入相容。
- ResearchCenter 补上第三批五行结论的算术分类。最小素因子限于七个中心图标签，余因子上界为 1651。用必要试除条件证明每一条可能的合数行只能是三角形内边、连向中心的边或中心单点。将两个三角形各总度 3、中心度 2、总行数 5 代入上批 `center_count`，允许同一位置用不同索引重复，也恰含一个素数。这里无需穷尽每种类型的位置总数。
- ResearchShape 对应[信息下限的矩补充 §5](../assets/ZERO-SQUARE-MOMENT.md)。对按文中类型表分类的任意整数行族，行数、$V,C_{\rm div},\sum v^2,\rho,N_{211}$ 相同即可推出 $\Delta P$ 为偶数、$\Delta\sum c^2=-3\Delta P$ 与 $\Delta\sum v^3=-9\Delta P$。两种矩的闭误差半径分别小于 3、9 时能精确计数，并证明了任意两输入能共享读数的充要不等式。八种统计类型由输入给出，尚未从全部粗糙整数的约数定义推导分类。

### 一般恒等式与条件估计

- ResearchFour 对应[小因子投影](../research-quantum/PHASE-FOUR.md)与[正相位](../research-quantum/PHASE-LOWER.md)。在 `RoughRow`、$h^3<q<(h+1)z^3$ 下证明带重数的小因子数只取 0、1、2、4，末档恰为四因子行。两个实谐波可恢复 $D_4$，也可用一个实相位配合重数和。与上一批高阈值组合相加精确恢复素数数。另证 $0\le Q-A_{\rm ord}\le7D_4/2$。仅在 $N/2\ge23V/144$、$N_2\le25V/234$、$D_4\le V/2193$ 且 $V>0$ 的明确假设下，得到 $Q,A_{\rm ord}>V/20$ 及差值小于 $V/626$。尚未证明这些计数的解析界。
- ResearchLogSieve 对应[偶数阶联合筛](../research-quantum/CROSS-PAIR-LOG-MOMENTS.md)和[重底精确消元](../research-quantum/PHASE-REFLECTION.md)。双计数最后一阶各底数的出现次数，证明一般正偶数阶的二项式交错公式与总价不超过 1 时的上盖。设 $1<n$、$D<n<(D+1)^2$，各素因子至少为 $m\ge1$，$n<(D+1)m^r$。若可见底数至少有 $r$ 个，则其余素因子不可能超过 $D$。用实际素因子分解的计重对数除以 $\log n$ 得完整总价 1，从而逐行证明 $1-P_r^*=[n\text{ 素}]$。没有将带权位置读数视作免费的普通整批计数。
- ResearchPrefix 对应[带整批单前缀 §1–3](../research-geometry/EXACT-PREFIX.md)。对排序的二、三因子表证明相应修正，四因子按不同互补底数只删一次。证明四因子两底数权的计数式等于三因子模数的修正，包括最大值并列、两对重底、三重及四重。小档严格用 $p<r$，等于切点者归入中档。非零两、三因子模数小于 $r^3$，整批减一个严格左前缀可恢复后缀。此处 $r$ 是整数阈值，尚未把全部约数查询与按行公式连接成原实阈值预算下的端到端定理。
- ResearchShared 对应[共享行容量 §2](../research-geometry/SHARED-CAPACITY.md)。对任意有限矩阵证明带等式乘子的容量上界和零容量传播。给定 $2bb_q+bc_q$ 不超过本行命中的双因子端点数，半价即可扣净全部 $bb$ 费用，余下至多按 $bc_q u_q/2$ 计。实际支撑上的端点数和区域供应仍需分别验证。
- ResearchCompleteness 对应[绝对位置完整性](../research-diffraction/COMPLETENESS.md)与同步的跨目标不等式。证明半频余弦、2 的锚点和奇素数严格整除惩罚给出素数权 1、合数权至多 $-1$。单位盒表的亏损控制逐位置绝对误差和，零亏损恰对应完整表。再证明窗口中逐位置最大偏差之和的两倍不超过两端亏损加相邻总变差。对素数阶循环群上的零一表，上批能量公式给出由复振幅差平方和精确恢复变化量的等式。

## 第五批已证内容

量子相位、联合筛法、信息下限各补入第五至第七轮，信息几何、晶体衍射各补入第四至第六轮。另回补信息下限第三轮整数见证。每轮下文仅列已有 Lean 证明的部分。其余解析论证仍以研究稿为准。

### 整数反例和读数精度

- ResearchPrime 为较大素数提供二进制模幂与 Lucas 素性检查器。编译时搜索底数和因子表。内核逐项验证分解乘积、已证素因子、模幂和覆盖性，再应用 Mathlib 的 `lucas_primality`。搜索过程本身无证明权限。只在本批列出的有限输入上使用。
- ResearchTables 核验[量子相位六行例](../research-quantum/PHASE-SPECTRAL-TESTS.md)和[信息几何八行例](../research-geometry/EIGHT.md)。两例均核验支撑、反射素性、粗糙性、无重复、六项联合读数和素数数目 1 对 0。由完整带重数分解的子积覆盖全部约数，因此未列模数两侧均为零。$10^{10}$ 的六行例对每个 $d\le100000$ 保持整批与立方后缀，$\sum v^2$ 实为 5 对 6。$1000000000020$ 的八行例对每个 $d\le10^6$ 还保持两种平方后缀，并核验共同矩 $(8,16,40,112,6,12)$ 与两个直方图。
- ResearchEight 对非负五档直方图证明同前三阶矩与总量下的差向量为 $\delta P(1,-4,6,-4,1)$，每侧总量至少 $8|\delta P|$。证明符号相位恢复、一般相位差、三相位强度分离及指定纤维的 $I=64P^2$。目标差至少一时，符号、偶档数与最终强度的闭误差半径分别小于 8、4、32 即可区分，八行例在等号处可共报。单行模长至多一时任意八行振幅差至多 16，强度差至多 64。一般输入落在五档且第零档等于素数数仍需对应的算术条件。
- ResearchNineteen 回补[十九行例](../assets/ZERO-MOMENT-ARMS.md)并核对[几何更正表](../research-geometry/NINE.md)。按原构造在 Lean 编译时为 $M=2760000022$ 重新选行，无需取回计算环境整数表。核验末段内 38 行互异、反射素性、粗糙性、素数 1 对 0、全部 $d\le52535$ 整批读数、六项、复混合矩、半约数和、固定跨组与重因子项。两个截断下 $R_1=7,R_2=8$，$\Delta(Z_2,Z_3,Z_4)=(3,3,1)$。逐行跨组与双可见半素数差为 1 和 3。$\Delta(V,C,\sum v^2,\sum c^2,\sum v^3)=(-3,-3,-3,3,15)$，不能额外宣称四后缀或这些矩全部相等。
- ResearchCube 对应信息下限交叉复核 `` 的[三组边际立方体](../research-integrality/THREE-MARGINS.md)。在 $M=9999999999999870$ 验证六个底数、八行范围、两侧互异、四个反射素数和四个异底半素数分解及 $M^{0.29}$ 门槛。每个轴向二元标签恰好配到一正一负。另对[整数流条件](../research-quantum/CROSS-PAIR-THREE-MARGINS.md)证明，第一类标签逐行相同、另两类分别按给定置换配平时，三种标签的任意整数读数和相同。这是反射替代模型，合数侧不属于真反射素数域。
- ResearchNine 对应[九点衍射](../research-diffraction/ZERO-DIFFRACTION.md)。核验所有有序差的重数、非平移非镜像以及整个单位圆上的等强度。任意本原三次单位根给出对角双谱 $27,-27$，两侧闭误差圆盘相交当且仅当半径至少 27。绝对振幅的相应半径为 $3/2$，实参考强度差为 $-6r$。位置矩精确给出二次系数 $-468(a_0a_2-a_1^2)$。未把抽象九点谱认作真实零点表。

### 奇特征、配对和误差

- ResearchCharMoment 对应[奇特征矩](../assets/ZERO-ODD-MOMENT.md)。直接从模 $M$ 全部复 Dirichlet 特征证明正交、反射和 Parseval 恒等式。$M>2$ 时奇偶各 $\varphi(M)/2$ 项。对任意单位实权，归一奇矩为 $D-G$，偶矩为 $D+G$，等比混合只剩 $D$。非负权时 $0\le Q_-\le D$。`prime_witness` 在非零权只落在真素数、$D\ge\underline D$、$Q_-\le C+e<\underline D$ 时给出自然数素数对。真表上该严格缺口没有得到逐点证明。
- ResearchSector 证明[联合筛法](../research-quantum/CROSS-PAIRS.md)的全奇复权双线性恒等式及[限制子族](../research-quantum/PHASE-ODD-SECTORS.md)的正交筛选。对不含 $-1$ 的子群 $K$ 与任意指定限制 $\eta$，子族大小满足 $2|K|\,|\mathcal X_\eta|=\varphi(M)$。若平移后没有额外相等或反射，Gram 矩阵保持对角。对六行例直接取模 $M/5$ 的降模核，实际验证两侧在每个限制子族的平均强度均为 6。没有断言个别特征等强。
- ResearchTypical 证明[零侧阈值](../assets/ZERO-PAIR-ENTROPY.md)的两个闭边界、两个通过率和大于一时的中心距离界及[典型中心转移](../assets/ZERO-PAIR-TYPICAL.md)。已知一个中心在每个固定正半径下通过率趋一时，另一中心具有同一性质当且仅当两中心差趋零。若 $N/Z\to1$，则两计数最终为正且 $\log_2(Z/N)\to0$。另在已给集合不交嵌入时证明确定消息种数至少 $2^k$。集中性、真实嵌入规模和 PC 未作为定理结论。
- ResearchEnergy 对应[截断高度](../research-diffraction/ZERO-HEIGHT.md)和[扭转与共漂移](../research-diffraction/ZERO-TWIST.md)补充 ``。给定均方根界 $b$ 与误差界 $e$，平方均值差至多 $2be+e^2$。模长平方的偏差至多 $\delta$ 时，纯乘子误差至多为原能量乘 $\delta$，纯相位因子完全抵消。若每个误判点误差至少 $1/4$ 且守恒要求至少 $2G$ 个误判，则平方预算至少 $G/8$。另从短边数 $\le at+b$ 和总边长 $\le W$ 推出余边数 $\le at+b+W/t$。向量界、守恒要求及图的稀疏性是输入。

### 反射块与余因子

- ResearchBlocks 同时对应[临界相位](../research-quantum/PHASE-CRITICAL.md)、[筛法替代容量](../research-quantum/CROSS-PAIR-POWER-BLOCKS.md)、[配额计数](../assets/ROOT-PAIR-COUNT.md)、[几何最优性](../research-geometry/BLOCK-OPTIMUM.md)和[衍射恢复](../research-diffraction/CRITICAL-SPECTRA.md)。对任意合法集 $A,B$ 及可行配额 $a,b$，交集数恰好取遍 $[(a+b-|A\cup B|)_+,\min(a,b,|A\cap B|)]$ 的整数。给出每块候选总数、双合法容量与原配对减空位两种写法、所有块同时取最小值、$3E_++E_-=4|A\cup B|$ 的集合恒等式。套入奇特征时集合须限单位位置，不能漏计首块的 2。另证改动距离下界，以及 0、1 不入表且唯一偶位置为 2 时，任意正奇差 $d$ 的命中等价于 $2+d$ 入表。
- ResearchMobius 对应[跨线公式](../research-quantum/PHASE-MOBIUS.md)。对小底数部分的全部约数求和证明 $J_\times=(R_0-1)L_0$ 和余下项 $C-R_0L_0$。平方自由且截点恰好分开每对互补约数时，补半和乘以 $\mu(n)$，故 $\mu(n)=1,n\ne1$ 时低半和为零。另核验四因子有理常数、给定 $T\ge V>0$ 与相应筛界后的两个充分阈值及双截点中值误差。
- ResearchCovariance 对应[末段位置偏差](../research-quantum/CROSS-PAIR-STRIPS.md)。在任意非退化闭区间上证明连续严格反向单调函数的积分协方差严格负，代入 $(0,1)$ 内的两种对数。核验 $\lambda_H>0$ 及余项严格小于各自主项时的相反符号。未估计真实余项。
- ResearchTail 证明[完整余因子立方体](../research-quantum/PHASE-MOBIUS-CUBES.md)的对数权等式。对 $r>0,(d,P)=1$，完整系数为 $\mu(d)([P=1]\log r+\Lambda(P))$。这也处理联合筛法第七轮的单底数幂与多底数抵消。截断值既非零又不同于完整值时必有 $d\le D<dP$。另对[衍射第六轮](../research-diffraction/README.md)证明 $E^2\le(\sum_r\log^2(r)/r)(\sum_r r C_r^2)$。
- ResearchGroupMass 对应[尾项信息](../assets/TAIL-SIGN-INFORMATION.md)与[分组几何](../research-geometry/GROUP-FLOW.md)。对任意有限实列和标签映射，证明负质量对偶及取等权、绝对质量上下界、负部收缩和精确收益 $2\sum_j\min(P_j,Q_j)$。平方和拆出有序非对角项。没有使用次模性或贪心最优假设。

## 仍需补证

1. 相位的极小极大角与干扰估计。筛权的三项非负修正、容量消元及解析估计。对每个充分大偶数的严格正性仍开放。
2. 信息下限中的整数核与交换组、分区平均、信息量及 6834 两次无噪查询的完整最优性。几何方向的匹配证书、矩消元与最坏直径定阶。有限反例不能代替一般渐近估计。
3. 衍射首轮的有限精度、奇差标记、平方相位均方界、同衍射构造和参考波估计尚待核验。6834 的五频存在性结论只针对指定正例与 16 个零模型，本批已核验该指定正例的单频间距和另一正例的模 5 碰撞。模 19 与 37 证书对全部阳性、零侧的穷举，以及平方根临界分母带估计、互补约数符号和参考波幂次节省仍待核验。
4. 第三轮相位常数配平和两盒供给、联合筛法逐点解析常数及替代模型、临界模数的上下界尚未证明。第三轮信息下限的 19 对 19 见证已在第五批补验，平方自由域噪声门槛和局部矩下界仍待核验。带整批方案的并列修正已核验，单前缀一般情形仍需补证。参考波替代表的自卷积消失不能代替与真实表的混合卷积估计。

5. 第四轮的解析正性、反射高模数有符号偏差、窄盒供应、双端配平与临界库存缺口尚未核验。增加 $ac$ 或 $bc$ 两种观测之一的补充与同时增加两种观测的情形要分开。模多项式查询下界和 31 行交换的一般供应仍待证明。
6. 几何第三轮的无整批方案、七行报告单次模数唯一性、两至四次小模数查询的最少性及共同偏置仍待核验。衍射第三轮的跨带估计、奇偶替代表、公共分母全范围证书与带标签频率的连续最优半径仍待证明。

7. 第五批尚缺逐点筛界与余项、双截点谱转换、三边际稀疏配平的近满供给、典型性和熵首项、奇特征最少读数与有限高度显式公式。反射端误差补充 $B_-$ 及 $M=210$ 的预算没有核验。九点模型尚缺 Mellin 积分余项和方差严格正性。
8. 反射块的零侧完整计数、二值标记距离定理、模四整数缺口、最短改动上界、多个筛限共用最优表、临界常数及二阶修正待证。尾项的真实次模性反例、符号不可见构造、窗口平均、远距障碍、粗糙数余项及零点成本待证。尚未得到逐点 $E=o(M)$、$N_S\le M$ 或哥德巴赫猜想。

## 第五批有限验证与恢复

- 本批起始本地基线 原版本，恢复时并行研究已推进至 原版本。证明沿用第四批 原版本 的模块。第五批提交可用  定位。
沿用第一批环境与 。在第四批模块列表最后的 `ResearchAudit` 前按序加入 `ResearchCharMoment ResearchNine ResearchPrime ResearchTables ResearchCube ResearchEight ResearchMobius ResearchTypical ResearchSector ResearchNineteen ResearchCovariance ResearchBlocks ResearchTail ResearchGroupMass ResearchEnergy`。
脚本 SHA-256 为 `18874d63b050afe4c7c957e8a3b5de4a2254c6fb464b55916949ba986d192473`，`INPUTS` 摘要为 `9ff189ddcd18686473956bba412aa2ce4103b4eee568c6ed3b34eebf93b1da95`。44 个文件逐项比对本地与计算环境 SHA-256 一致。全量编译无警告，新增 116 条公开定理，累计 257 条。逐项检查公理，11 条仅依赖 `propext`，6 条另依赖 `Quot.sound`，240 条使用 `propext`、`Classical.choice`、`Quot.sound`。
- 检查点  摘要为 `3cd79d9c941b003429ade0267236c584f86530de530fdf6a04171a88fae5f8bb`。原目录执行  完成复跑，摘要不变。`(cd src && sha256sum -c --quiet ../checkpoints/ALL)` 核对 132 项通过。更换输入时使用新的隔离目录。

## 第四批有限验证与恢复

- 本地基线 原版本，在第三批提交 原版本 的证明上新增十个模块和公理检查。未改动其他研究稿或研究台任务。
使用第一批的工具链和  参数，在第三批的 `ResearchAudit` 前加入 `ResearchOneBit ResearchOneBitNoise ResearchFour ResearchLogSieve ResearchCompleteness ResearchPrefix ResearchShape ResearchShared ResearchCenter ResearchSevenShift`。脚本摘要 `febc8237d4a7ba9b25dbe5006c23c7f162407c3655c28028ffdac73c4b6bf568`。
- 29 个源码文件与计算环境输入逐项核对 SHA-256，`INPUTS` 摘要为 `282d1c32483dc266628875273510140e4ae15d7e25255e728dcfbdd0b89e465e`。全部编译通过，无警告。`logs/ResearchAudit.log` 核验 141 条不同的公开定理，本次新增 50 条。依赖均为 `propext`、`Classical.choice`、`Quot.sound` 的子集，无占位证明或原生执行公理。
- 检查点  摘要为 `26070d0d2f4d18513d71d1adeccd0ff0538ffb6412f4fa390aebfd0767d39ed6`。原目录用  复跑完成，摘要一致，`(cd src && sha256sum -c --quiet ../checkpoints/ALL)` 核对 87 项通过。修改输入后另建目录重编。

## 第三批有限验证与恢复

- 本地基线 原版本 加七个新模块、`ResearchDiagonal` 和 `ResearchAudit` 的修改。提交可用  定位。此次未改动研究原稿或研究台任务。
计算环境复用第一批的工具链。在独立目录 ，会话 `gold-lean-af3-checked-v3` 内执行 。脚本摘要为 `205b0e95632d8e1e650666f6971fe3605d9a4fa12c3bc523b0cccc4e16cbc166`。命令与第一批相同，在第二批最后的 `ResearchAudit` 前依次加入 `ResearchHighPhase ResearchSupply ResearchAdaptive ResearchOdd ResearchFifth ResearchGrid ResearchSeven`。
`logs/ResearchAudit.log` 对应 91 条不同的公开定理，本批新增 35 条。只使用 `propext`、`Classical.choice`、`Quot.sound` 的子集，无占位证明和原生执行公理。
- 本地与计算环境 19 个源码文件的 SHA-256 逐项相同。`INPUTS` 摘要为 `41b67deefe57fe4109af12d907cd0c31a75a28e289027a0a4f72b7c96798b78d`。检查点为 ，摘要为 `805d91f23c055ad8e99458fe8a2e12b3916d84bdfb57feda6f66601e8f67f613`。用  复跑后摘要一致，`(cd src && sha256sum -c --quiet ../checkpoints/ALL)` 核对 57 项通过。后续若改动输入，另建新目录重编。

## 第二批有限验证与恢复

在 ResearchAudit 中新增 13 项公理检查。
12 个文件编译通过，无警告。全部 56 条定理只依赖标准公理，无占位证明。完整输出见 `logs/ResearchAudit.log`。
- 全部源码与本地逐项比较 SHA-256，`INPUTS` 摘要为 `dc886a618be6973c3d128deb568bfd7bbc8c76c313e1f8d9b7207c40cd3a8bd1`。已验证检查点为 ，摘要 `793245bd3c0d87001e87a36264ab17a3eb326b08975f5cf0cf061c65be49e746`。在原目录复跑脚本并核对 `logs/resume.log`，摘要保持一致。更改输入后须另建目录重编。

## 第一批有限验证与恢复

所有编译、有限核验和日志均在计算环境。

先在父目录核验小样例 7 × 11 和跨进程导入。
- 复用  下的 Lean 4.36.0 和 Mathlib 原版本。只把本批 `build` 和 `mathlib/lib` 放入 `LEAN_PATH`。
- 本地九个源码的 SHA-256 与计算环境逐项相同。最终检查点  摘要为 `9f1da23f5c129ae6bed50da7268d0265312ba601fdef4b95f2dd1cb183607c6f`。按模块校验源码、编译产物和日志，复跑后总摘要一致。
检查 `logs/run.log`、`logs/ResearchAudit.log` 和 `logs/resume.log`。用 `(cd src && sha256sum -c ../checkpoints/ALL)` 核对。修改源码或工具链时另建空目录，按下列顺序重编，避免沿用旧依赖的检查点。
