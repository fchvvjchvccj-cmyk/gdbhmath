# 二元哥德巴赫例外集，哪些输入能用于哪种传播

整理　**Le Cao**　·　[首页](../../README.md) · [总索引](../README.md) · [数学笔记](README.md) · [27　平方位移与新分拆](../INDEX.md#t27)

2026-12-16 · [数学资产库](../MATH-ASSETS.md) · [平方位移能量](SQUARE-SHIFT-ENERGY.md) · [单步增量与合数偏差](SQUARE-SHIFT-STABILITY.md) · [平方位移筛](SQUARE-SHIFT-SIEVE.md)

**核对范围。** 阅读下列原文的相关陈述和证明段落，并比对公开形式化源码和验收说明。这里只把经典定理和已发表的短区间平均定理作为标准外部输入。近期预印本的强指数分别列作条件，未重建其完整证明环境，未独立核验全部证书。没有认领、报备或提交研究台任务。以下 $r$ 计有序对，$E(X)$ 记闭区间 $[X,2X]$ 中的零表示偶数集合，$L=\log X$。

## 1. 第一批来源与量词

| 来源 | 实际使用范围 | 证明与限制 |
| --- | --- | --- |
| [Genheng Zhao v2，定理 1.1–1.2](https://arxiv.org/pdf/2511.05631v2#page=2) | 累计零表示个数 $O(X^{7/10})$，常数非有效 | 沿用 Pintz 归约，限制单模数的近 1 零点，用特征簇内指数权和的平方和，指数参数 $10/3$。这是预印本中无附加猜想的陈述。本文不把它用于少表示集，也未重算第 4 节全部数值不等式 |
| [Bhowmik–Grimmelt v2，§4](https://arxiv.org/pdf/2607.27282v2#page=16) | 命题 4.1、引理 4.2 与定理 4.3 的证明给出对数幂节省。可转到固定小正比例的少表示点 | 主弧用 Siegel–Walfisz，次弧用 Vinogradov–Vaughan 点态界和 Parseval。按二倍区间用 $m\asymp X$ 再做 Chebyshev，避免用 $X$ 代替所有小 $m$ |
| [Matomäki–Radziwiłł–Tao v3，定理 1.3(iv)](https://arxiv.org/pdf/1707.01315v3#page=8) | 固定 $A>0,0<\varepsilon<1/2$，$X^{8/33+\varepsilon}\le H\le X^{1-\varepsilon}$。在**指定**的 $[X,X+H]$ 内，除 $O_{A,\varepsilon}(H/L^A)$ 个整数，$\sum_{a+b=m}\Lambda(a)\Lambda(b)=m\mathfrak S(m)+O_{A,\varepsilon}(X/L^A)$ | 圆法、振荡积分和 Dirichlet 多项式均值。此处用第四项，第一项估计的是素数差。不能取 $H=L^2$，也不能要求窗口左端好 |

**从加权到无权。** 对偶数 $\mathfrak S(m)\gg1$，见[稳定性篇式 (4)](SQUARE-SHIFT-STABILITY.md)。至 $2X$ 的高次素数幂至多 $O(\sqrt X\log X)$ 个。固定 $m$ 时每个端点至多确定一个补数，两端总权 $O(\sqrt X\log^3 X)=o(X)$。其余每对权至多 $\log^2(2X)$。因而在上述合适窗口内，除给定数量的坏点外有 $r(m)\gg X/L^2$。隐含的正比例可固定，误差指数要先取足够大。Bhowmik–Grimmelt 的式 (4.8) 另用于[平方位移筛](SQUARE-SHIFT-SIEVE.md)。

## 2. Droll 的三个结论和实际核验层次

[Andrew D. Droll，Hexagon 2611.01394v1，2026-11-29，第 2–3 页](https://hexagonmath.org/pdf/2611.01394v1#page=2)将三条结果写成无前提定理。下列 D1、D2、D3 是本轮引用时的简写。

| 原定理 | 原陈述的关键量词 | 不能多取的结论 |
| --- | --- | --- |
| 1.1（D1） | 每个实数 $\theta>29/225$，存在常数 $C_\theta>0$，累计数对整数 $X\ge1$、二倍区间个数对整数 $X\ge3$ 分别 $\le C_\theta X^\theta$ | 没给端点常数或可计算的最终阈值 |
| 1.2（D2） | 每个整数 $k\ge1$、每个 $\varepsilon>0$，存在 $X_0$，所有整数 $X\ge X_0$、所有 $A\subseteq E(X)$ 有 $E_k(A)\ge \vert A\vert ^{2k}X^{-29/225-\varepsilon}$，同阈值可与任意 $\kappa\ge0$ 的上界 $\kappa \vert A\vert ^k$ 联用 | 有序、有重复项、普通整数和。$k=1$ 退回基数。没有对 $k=k(X)$ 的一致性，不给 D3 的少表示集同一结论 |
| 1.3（D3） | 对每个 $\theta>83/641$、每个整数 $X\ge3$，$[X,2X]$ 内 $r(m)<m/(768000\log^2 m)$ 的偶数只有 $O_\theta(X^\theta)$ 个 | 严格小于，允许 $p=q$。不是所有目标的点态正下界 |

**纸面推导路径。** [§5](https://hexagonmath.org/pdf/2611.01394v1#page=19)用 $|\widehat{\mathbf1_A}|^{2k}$ 加权，正交性把有效规模变成 $|A|^{2k}/E_k(A)$，再做谱集中和 Schur 行估计。[§8.4 与 §9](https://hexagonmath.org/pdf/2611.01394v1#page=36)用DS6 双筛的有限证书和分界处的修正，在下四分区间对真实缺口得到有符号负差 (8.12)。固定 $a\in(29/225,\min(29/225+\varepsilon,1/6))$ 后用命题 8.6 的共同参数和命题 5.1，再覆盖二倍区间及左端单点，得到定理 9.2。定理 8.7 和引理 9.1 给 D1。定理 9.3 另用 DS4 筛权、$c_4=1/12000$、高次素数幂误差和 $c_4/64$ 的阈值。把失败者的零贡献改成少量贡献会改变有符号差的预算。不能仅凭 D2 的结论作此替换。

**Lean 入口。** 此次读取 [goldbach-frontier 固定提交](https://github.com/2batsloverandomartifactromps-dotcom/goldbach-frontier/tree/b9a1090c996159da138958e0939535a836e49d63)。在[展开声明](https://github.com/2batsloverandomartifactromps-dotcom/goldbach-frontier/blob/b9a1090c996159da138958e0939535a836e49d63/lean/Goldbach/CanonicalStatements.lean)比对了下列四个名称的区间、量词、计数和指数。它们有参数 `DirichletLZerosOnLine`。

- `goldbach_exceptional_classical_29_225`、`goldbach_exceptional_double_sieve6`
- `goldbach_energy_twenty_nine_225ths`、`goldbach_few_pairs_eighty_three_641sts`

[DS6 证书入口](https://github.com/2batsloverandomartifactromps-dotcom/goldbach-frontier/blob/b9a1090c996159da138958e0939535a836e49d63/lean/Goldbach/DoubleSieve6Compact225.lean)传入 `DS6.Finite.compact225_certificate`。[无参数层](https://github.com/2batsloverandomartifactromps-dotcom/goldbach-frontier/blob/b9a1090c996159da138958e0939535a836e49d63/lean/Goldbach/Unconditional/DoubleSieve.lean)与[展开入口](https://github.com/2batsloverandomartifactromps-dotcom/goldbach-frontier/blob/b9a1090c996159da138958e0939535a836e49d63/lean/Goldbach/Unconditional/Canonical.lean)直接用 `LFunction_eq_zero_re` 补参数。其[类型](https://github.com/2batsloverandomartifactromps-dotcom/goldbach-frontier/blob/b9a1090c996159da138958e0939535a836e49d63/lean/vendor/grh-compact/src/Statements.lean)要求每个正模数、每个 Dirichlet 特征的 $L$ 函数在 $0<\Re s<1$ 内的零点均有实部 $1/2$。[Main](https://github.com/2batsloverandomartifactromps-dotcom/goldbach-frontier/blob/b9a1090c996159da138958e0939535a836e49d63/lean/vendor/grh-compact/src/Main.lean)用 `New.zeros_on_line New.grh` 给出它。原文还依赖素数等差数列形式化及大量精确有理算术。

**证据分层。**

1. [作者核验记录](https://github.com/2batsloverandomartifactromps-dotcom/goldbach-frontier/blob/b9a1090c996159da138958e0939535a836e49d63/VERIFY.md)报告 Lean 4.33.1、Mathlib 原版本，11 月 29 日默认 6675 个模块重建成功，117 个声明和另组 58 个展开声明的公理检查只列出 `propext`、`Classical.choice`、`Quot.sound`。不含旧里程碑的 178 个重模块。开发树有分段回放及证书闭包重放记录，清理后发布树的独立空环境重放仅完成一部分，不能把默认编译成功说成整棵发布树已再次回放。
2. 零点依赖采用 [grh-lean 紧凑版](https://github.com/lsernau/grh-lean/tree/72fead102f663d5c7a407964a13dc0cf9d977207)的兼容移植，仓库说明有补丁。[Rubinstein 对原始 Alpöge 版本的独立检查](https://mrubinst.github.io/grh-lean-verification/)报告原版五条声明的 Lean 重放及另一内核检查。这并不核实移植后接入双筛的完整依赖链。
3. 本轮独立确认了公开源码中的类型、导入和调用路径。没有在本项目重放这些大型闭包。本文凡用 D1–D3 仍显式列为条件。原文定理 1.4 的 $19/150$ 另用调制 Kloosterman 和假设，末尾的 $0.128418$、$0.12366$ 仅列为证书方向，均未代入。

## 3. 后续和邻近工作

- [Yafu Wang，Hexagon 2612.00686v1，定理 1.1–1.2](https://hexagonmath.org/pdf/2612.00686v1#page=4)。令 $L_X=1+\log(2X)$。定理 1.2 声称存在固定 $b,c,C>0$，充分大 $X$ 时，对 $1\le k\le c\log X\log\log L_X/(\log L_X)^2$ 内所有整数和 $r(n)\le b n/\log^2 n$ 的偶数所成二倍区间集合的任意非空子集 $A$，有 $E_k(A)\ge |A|^{2k}X^{-29/225}L_X^{-C-11k}$，下四分区间为 $C+10k$。这是本文增长阶和少表示能量的**单独条件输入**。定理 1.1 进一步声称指数 $3087/25000=0.12348$，有额外谱估计与七阶段证书，本轮不用它加强主结论。
- 核对 [Wang 的端点源码](https://github.com/wangyafu/goldbach-endpoint-29-225/blob/main/b1/GoldbachB1/B1_Endpoint29_225.lean)、[定义与上游版本](https://github.com/wangyafu/goldbach-endpoint-29-225)及[验收记录](https://github.com/wangyafu/goldbach-endpoint-29-225/blob/main/docs/FORMALIZATION_STATUS.md)。`endpoint_29_225` 使用 `upstream_dirichletGRHInput.zerosOnLine`，上游固定在 原版本，不同于本轮查阅的 Droll 主分支版本。仓库报告 12 月 5 日定向与默认构建通过、公理为上述三项。更强指数对应的 T12 入口仍接受物理和谱条件。两者都没有由本轮独立重建。
- [Althöfer–Chen–Perelli–Pintz 定理 1](https://arxiv.org/pdf/2611.09386#page=2)对固定正首项整系数二次多项式 $2\phi(j)$ 给出按下标长度 $Y$ 计的 $O_{\phi,\varepsilon}(Y^{1/2+\varepsilon})$。其 §2 用了零点和四次矩输入。这里 $\phi(j)=j^2+N/2$ 随尺度变动，不能忽略常数依赖。[Perelli–Pintz 的纯平方研究](https://arxiv.org/pdf/2610.29470)也不能逐个套到平移族。
- [Zhou 等，2026-12-13](https://hexagonmath.org/pdf/2612.01454v1#page=1)在 Dirichlet GRH 下提出 $19/8+\varepsilon$ 的加权误差均方界，推出 $3/8+\varepsilon$ 的零表示指数，估计的对象与遗传能量不同。[Chirre–Hagen](https://arxiv.org/pdf/2512.23534#page=1)在 RH 下证明长度 $123\log^2 x$ 的区间内有一个 Goldbach 数，方向是找到好点，不能用来从坏点找另一个坏点。这里不作最优纪录判断。

## 4. 只要求一个短后继时的增量预算

**题设归约成立。** 假定每个充分大偶数 $n$，只要 $r(n)\le n/\log^4 n$，就有 $1\le j\le\lfloor\log^2 n\rfloor$ 使 $r(n+2j)\le r(n)+n^{3/4}$。从零表示 $N$ 出发，令 $L=\log N$，在 $[N,N+H]$ 追踪严格增加的后继。每步至多 $4L^2$。只要 $H=o(N)$，走 $\lfloor H/(4L^2)\rfloor$ 步的总增量至多 $O(H N^{3/4}/L^2)$。取 $H=\lceil N^{1/4}/L^4\rceil$，总量 $O(N/L^6)$，由归纳每一步仍可走。所得不同点数 $\gg H/L^2$，MRT 取 $A=4$、$0<\varepsilon<1/4-8/33$ 后至多 $O(H/L^4)$ 个能如此少表示，矛盾。

**放宽。** 同样的量词下，任意固定 $\gamma<25/33$，可将 $n^{3/4}$ 换成 $n^\gamma$，步长下标上限可换成 $\lfloor\log^B n\rfloor$，$B\ge0$ 固定。取 $8/33<\rho<\min(1,1-\gamma)$，窗口 $H=\lceil N^\rho\rceil$，MRT 取 $\varepsilon<\min(\rho-8/33,1-\rho)$、$A>B+2$。累积 $\ll H N^\gamma=o(N/L^4)$。不知 $\varepsilon$ 依赖时，不能触到 $25/33$ 再只减一个对数。

**若采用 D3。** 对每个固定 $\max(\gamma,\xi)<1-83/641=558/641$，$0\le\xi,\gamma$，可同时允许增量 $n^\gamma$ 和 $j\le n^\xi$。在 $83/641<\theta<\rho<1-\max(\gamma,\xi)$ 中取常数，走 $\lceil N^\rho\rceil$ 步。总距离 $O(N^{\rho+\xi})=o(N)$，总损失 $O(N^{\rho+\gamma})=o(N/L^4)$。各点最终满足 D3 的严格阈值，却比 $O_\theta(N^\theta)$ 多。特别地，两个指数可同取 $0.87$。这些命题只给充分大范围。若对每个少表示点均有后继，不能反称它们与最终无零表示等价，因为去掉所有零点仍可能留下少表示点。

**突然升高的必要性。** 在每个上述适用的预算中，若从一个真反例出发，必能在所用窗口内找到某个已达的少表示 $n$，其所有许可后继均超过 $r(n)+n^\gamma$。否则可完成这条链。$n$ 未必是起始反例。[四分支法](SQUARE-SHIFT-STABILITY.md)增加对尺度的要求后把步数减为 $O(\log N)$，允许 $n/\log^5 n$ 的损失。

## 5. 八项工具的原始机制与迁移边界

| 工具 | 用到的机制 | 在本题的边界或改造 |
| --- | --- | --- |
| OffsetMoment | 均值零、非零下标差可逆，对全体乘数含零求和消去交叉项 | 不能从步长平均指定一步。能量篇改在每次分裂处计算真实剩余类分布 |
| OffsetRectangle | 所有乘数逐格同值、零点为零、正质量、参考点非零，推出矩形面积不超过域大小 | $j\mapsto cj$ 的单射可以迁移，真素数权没有乘法复制假设 |
| CubicEnergy | 相关行和上界给平方和，再用限定下降速度控制一处峰 | 行和及下降速度都是输入。稳定性篇证明合数偏差的稀疏性，另列未证下降界 |
| SeedMoment | 剩余环中逐条线和为零，单位差足够 | 对非单位步长按实际加法阶平均，不能假设全环均匀 |
| SeedFill | 小整数已生成、幂关系与长度条件给各行信号，单位乘法保证起点不同 | 四分支用奇数平方模 4 恒为 1 逐层铺开，仍须提供每一步的算术信号 |
| Lucas Torus §1.1 | 范数一群各坐标、积和商投影都要大。加法卷积展平后利用乘法不变性和特征轨道 | 原件为纸面论证。这里只用模 $R$ 上角色遍历实际阶数的事实，无须假定素数的乘法不变性 |
| UniformPair | 若小模数都碰撞，非零差乘积含过大的最小公倍数 | 对 $s$ 位界、$m$ 个点给上限 $2sm^2+6$，不能强迫折叠集合在 $N-2$ 内分离。此处改用逐位唯一分离 |
| QuotientCover | $d\lfloor T/d\rfloor$ 落在 $(T/2,T]$ | 能安排一个因子的倍数。平方下标窗的端点比为 $\sqrt2$，不能直接用此覆盖；要检查下标区间长度或共同乘积 |

另见[矩形放大](RECTANGLE-AMPLIFICATION.md)、[折叠模数](FOLDED-MODULI.md)、[反射窗](REFLECTED-WINDOWS.md)、[对关联的分离峰](PAIR-CORRELATION-PEAKS.md)。对指定和，$\widehat g(\alpha)^2 e(-n\alpha)$ 的相位不能用 $|\widehat g|^2$ 替换。平移整个集合保留傅里叶模和所有阶能量，却平移了缺口。对真实目标的配对判断始终用全体素数。

## 6. 加强孤立缺口反模型

[原构造](ISOLATED-EXCEPTIONS.md)从每个中心的无序分拆中删去较大端，取中心增长超过前者的平方。它无条件保留相对密度 1，且每个非中心 $m\asymp X$ 的损失为 $O(X(\log\log X)^6/\log^3 X)$。因此它直接反驳把第 4 节的对数步长命题推广到这类子集的做法。

**条件加强。** 若用 D3，选 $83/641<\theta<0.13$。在 $[5X/4,3X/2]$ 选四的倍数 $N$，要求 $N$、全部 $N+2j^2$（$1\le j\le\sqrt{X}$）及 $|h|\le(2X)^{0.87}$ 的各偶位移 $N+h$ 都有 $\gg X/\log^2 X$ 个原分拆。全部目标都在 $[X,4X]$，覆盖两段即可。固定一次位移排除至多 $O(X^\theta)$ 个中心，合计 $O(X^{0.87+\theta})=o(X)$。原构造的四倍附近四点也可另付 $O(X^\theta)$ 保留。同一固定子集删点后，除中心外这些点仍有正常量级的表示。特别地 $J_N$ 的平方位移一个缺口都没有。

若再用 Wang 定理 1.2 的少表示能量，删点后子集的零表示集合在每个大二倍区间都包含于真素数少表示集与至多一个中心的并集。对其任意子集 $A$，$|A|\ge2$ 时去掉中心至少留一半，故下界只损失 $2^{2k}$，单点直接成立。固定 $k$ 时甚至保留 D2 的指数形式。**高阶能量与密度 1 合用也不足以保证传播。** 该构造破坏的事实是大于 1 的未入集整数必有合数见证。它不反驳全体真素数上的命题。

## 7. 推荐的下一项

先研究[合数偏差第 7、8 节](SQUARE-SHIFT-STABILITY.md)中式 (16) 的半素数类型。该式区分了真实素数项、乘积结构、局部因子和允许的净损失。若能在少数大偏差点上控制一次指定尺度的下降，再尝试其他尺度及恰含三个素因子的类型。单靠均值、孤立缺口的删除代价或多个局部候选，均未给出该结论。

## 8. 有限交叉检查与复现

项目计算按计算环境指南执行。前两版试跑在同一父目录的 `square-shift-20261215-01a27a3e` 和 `square-shift-20261215-01a27a3e-v2`，未覆盖。

每项在计算环境分别写标准输出到 `results/PART.txt`、标准错误到 `logs/PART.err`，输出与源清单哈希写入 `checkpoints/PART.ok`，完成后原子改名。首项单独跑完，在新会话中核对首项记录后续跑余下四项。全部结束后，在该目录执行 `sha256sum -c SHA256SUMS` 及 `sha256sum -c checkpoints/*.ok` 可核验保留文件。Git 检出若转换了换行符，字节哈希会不同，以计算环境运行副本为准。

五项均完成。检查涵盖有限轮筛局部比值、上下筛的符号、平方自由行的对数扣除、三元组恒等式、六阶能量的有限树、四分支余数和[稳定性篇第 6、7 节](SQUARE-SHIFT-STABILITY.md)固定因子数证明中的有理余量。它们不测试真实反例，不认证无穷范围或外部 Lean 证明。
