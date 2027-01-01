# C0019　谱隙究竟消去哪几项

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[C0019 专题](../contents/research-quantum.md#file-c0019)　·　[哥德巴赫问题与筛法奇偶性](../contents/2027-01-01.md#area-1)

2027-01-01 · [零点三重和](C0019-ZERO-TRIPLES.md)

## 1　证据分级与不同的输入

用 S 表示所有 $\Gamma_0(R)$ 权零、平凡中心特征的正双曲拉普拉斯谱不落在 $(0,1/4)$。用 R 表示所用新形式在有限处的 tempered 界，归一化为 $|\lambda_F(n)|\le\tau(n)$，旧形式须先拆开。H 是 [Dirichlet GRH](C0019-LEAN.md)。S 针对无穷处，R 针对有限处，H 管一维零点的实部。

* [OpenAI 的仓库版本](https://github.com/openai/math/tree/a2bbc6fd79ca59f967fa6599169d1e688ca75185/preprints/The-arithmetic-tensor-curve-December-30-2026)含多篇手稿。本次按 Git blob 读取 TeX。[VII 的主张](https://github.com/openai/math/blob/a2bbc6fd79ca59f967fa6599169d1e688ca75185/preprints/The-arithmetic-tensor-curve-December-30-2026/VII/paper.tex#L175-L223)包括数域上酉尖点表示的完成标准 $L$ 函数零点以及所有位置的 tempered 性。以下分析使用其中明确列出的条件，未独立验证整个构造。
* 研究台另有形式化线索。对照 2027-01-01 的 CLI 已通过模块摘要，按字节核对[调制 Kloosterman 入口](https://github.com/CGandGameEngineLearner/goldbach-proofs/blob/008709a7af958f97353db1ca3a473d9a997dc3ae/lean/Conjectures/Goldbach/FrontierKloostermanModulatedSevenOver32.lean#L777-L850)、[Watt 入口](https://github.com/CGandGameEngineLearner/goldbach-proofs/blob/008709a7af958f97353db1ca3a473d9a997dc3ae/lean/Conjectures/Goldbach/Watt1995MultiplicativeExceptionalMaassLargeSieve.lean)和后者的 18 个 Pillar 模块。两个入口明写 $7/32$。前者固定一个 $m$，后者需要平滑乘积卷积等输入，均不能直接实例化成 Wang 所用任意两列的零损耗命题。
* [Pillar/Selberg.lean 第 213–235 行](https://github.com/CGandGameEngineLearner/goldbach-proofs/blob/008709a7af958f97353db1ca3a473d9a997dc3ae/lean/Conjectures/Goldbach/Watt1995MultiplicativeExceptionalMaassLargeSieve/Pillar/Selberg.lean#L213-L235) 实际声明了更强的 WattSum.Cusps.Apex.selberg，类型为 SurfaceGap 0。在 [PositiveGap](https://github.com/CGandGameEngineLearner/goldbach-proofs/blob/008709a7af958f97353db1ca3a473d9a997dc3ae/lean/Conjectures/Goldbach/Watt1995MultiplicativeExceptionalMaassLargeSieve/Pillar/PositiveGap.lean) 的定义中用的是商曲面上给定算子的正本征值下界。入口将 $1/4$ 放宽成 $975/4096$，再代 $\theta=7/64$。上游把小本征值提升为 Maass 形式，秩二参数对应给出 $z\mapsto e^{rz-\overline{rz}}+e^{-rz+\overline{rz}}$ 只依赖 $\exp z$。比较 $0,2\pi i$ 推出 $2r\in\mathbb Z$，排除 $0<r<1/2$。困难集中在 FiniteCoverTheory.Forms.parameters 等上游及算子识别。源码核对与平台状态不代替本地重放这条长链。target_ksgap 的参数还要求严格正，若仅需任意小幂，可先用任意固定 $\theta>0$，用允许的 $\epsilon$ 吸收，不能把正性证明直接填成零。
* 本地跑通的是另两条弧估计到绝对和所需的入口和局部依赖。其作用域见 §6。本文对 Wang、Lichtman 的改算是条件性纸面推导。

## 2　逐行回到 HYBRID 式 (11)

[Wang 定理 3.2 的证明，第 16–17 页](https://hexagonmath.org/pdf/2612.00686v1#page=16)用 $C=H\sqrt R,\ D\asymp\sqrt{MJ}/C$。先在两个长度坐标作 Fourier 分离，耗六阶导数，Kuznetsov 的两个尖点是 $\infty,0$。普通实参数、Eisenstein 和全纯部分用两个大筛分别给 $\mathcal D_R(a;1)$ 和 $(1+J/R)^{1/2}\|b\|_2$，再按谱高求和。$D$ 小造成的对数可吸收。常数本征函数没有非零频率。

虚参数 $i\theta_j$ 的小参数 Bessel 核才出现 $1+D^{-2\theta_j}$。一侧带 $U^{2\theta_j}$，另一侧带 $U_2^{2\theta_j}$，$U_2=\max(1,R/J)$。Cauchy 后留下

$$
1+\frac{D^{-2\theta_j}}{(UU_2)^{\theta_j}}
 \ll (1+H^2/(MU))^{7/64}.
$$

在 S 下整个虚参数段为空。$1/4$ 本身留在普通部分，核在零参数处按对数估计。此推论无需 R。

在 [HYBRID §5](C0019-HYBRID.md#sec-9) 的记法中，固定两枚 $n'_i$ 后，非零行列式分组系数二范数 $\ll F_0\sqrt{(n'_1,n'_2)}X^{O(r_0)+o(1)}$，$R\asymp F_0^2$，另一侧 $\|a\|_2\ll\eta^{-2}X^{-a/2},\ \|a\|_1\ll\eta^{-2}$。$U=X^{1-s}/M$。因此 [Wang 式 (4.2)](https://hexagonmath.org/pdf/2612.00686v1#page=20) 在除以 $H^2F_0^2$ 前的主体为

$$
H F_0^4 X^{s\theta}\eta^{-2}
       \left(X^{-a/2}+X^{(1-s)/4}/F_0\right).
$$

两个加数共享同一谱损失。用 S、仍沿用原来的 $U$ 上界，**两项**都去掉 $s\theta$。原参数 $y=.278774,\ a=.15987,\ s=.2046336$ 的算术如下。

|项|原指数|只删虚谱损失|
|---|---:|---:|
|$2y-1/2-a/2+s\theta$|$-.0000052$|$-.022387$|
|$y-1/4-s/4+s\theta$|$-.0000026$|$-.0223844$|

普通部分实际用 $U=1$，上式的 $X^{(1-s)/4}$ 可改成 $M^{1/4}$。原短窗 $M\ll X^{.2}$，对应第二项至多 $X^{y-.45}$，忽略同样的小幂。第一项要求 $a>4y-1=.115096$。双零、频差为零、行列式为零三项原指数 $-a,2y-1/2-a,-1/2$ 均没有被 S 改变。以上只重算了该步骤，不能从 $.115096$ 宣告整个例外指数已经达到这个数。

## 3　一个不依赖谱猜想的反例

把 HYBRID 式 (2) 中的大谱集合改成单个目标 $A=\{N\}$，则取 $\eta=1$ 后覆盖全部小弧。即使把短轴限制在**某个素数子集**上，仍不能一致节省任何固定幂。

取 $Y=X^{.2}$、$D_1=D_2=X^{.4}$，三个区间取各自尺度的 $[1,1.1]$ 倍，总乘积自然落在原允许窗内。对每个短轴素数 $n$ 取独立等概率符号 $\epsilon_n$，令

$$
F_\epsilon(\alpha)=\sum_n\epsilon_n\sum_{v,w}\mathrm e(nvw\alpha).
$$

全圆上 $\mathbb E\int |F_\epsilon|^2\gg X/\log X$，只保留 $v=v',w=w'$，其余留存的相等积对也非负。各点 $\mathbb E|F_\epsilon|^2\ll X^2/Y$。按本地定义大弧总长 $\ll X^{-1+3\rho}$，$3\rho<.05$，故大弧期望为 $o(X/\log X)$。于是有一组符号在小弧上平方积分 $\gg X/\log X$。分正负两个素数子集，$|F_+-F_-|^2\le2|F_+|^2+2|F_-|^2$，至少一个零一表也满足下界。任意固定 $\Delta>0$ 的 $X^{1-\Delta}$ 上界均矛盾。

这条反例针对允许选择系数、再对小弧平方取绝对值的版本。它不排斥直接控制含目标相位的带号积分，也没有给出取全部素数时的反例。即使进一步攻克了非退化的谱损失，这条障碍仍在。

## 4　其余谱输入按来源分开

本次对 C0019 系列以谱参数、名字、折点和引用交叉检索，再核查涉及的公式。下表只描述改变输入后原步骤如何变动。外围证书和积分若未重算，仍以原版本为准。

|使用处|真正使用的量|能去掉和仍然保留的量|
|---|---|---|
|[STRIDE (5)–(9)](C0019-STRIDE.md)|旧形式拆分后用新形式 $\vert \lambda(h)\vert$，另外用例外谱变换|S 去 $X^{s\theta}$，R 才去 $d^\theta$。保留 $(R,d)^{1/2}$、大筛长度、约数和、零行列式。只用 S 不准抹掉公差损耗。|
|[MOMENTS (3)、(8)、(11)](C0019-MOMENTS.md)|$V^\xi\vert \lambda(h)\vert$ 的最大值与 $2j$ 阶矩插值|S 去 $V$ 的幂，R 去 $d$ 的幂。两者一起可去 $\theta(1-\nu)/j$。原检查器参数 $\lambda=a_0-10^{-6}$，两行四顶点最大值从 $-.00006991666\ldots,-.00005325$ 到 $-.0297178333\ldots,-.0393845$。矩展开产生的长度项与退化项仍在。|
|[FINER §3.2](C0019-FINER.md)、[DIRECTED (3)](C0019-DIRECTED.md)、MOMENTS 的定向列|[Wang 命题 5.2](https://hexagonmath.org/pdf/2612.00686v1#page=23) 中 $\Theta=7/32$|若按无例外谱重跑相应分布估计，两个含 $\Theta$ 的约束同为 $2u+5x<2$。仍有 $2u+x<1,\ 4u+5x<3$。同时保留小分母和模式界。不能把定向列输入与两光滑轴的定理 3.2 混为一条。|
|[C0007-R20 三组分配](C0007-R20-INTEGER.md)、[SEMIPRIME (3)–(4)](C0019-SEMIPRIME.md)、[PACKETS](C0019-PACKETS.md)、[RESERVE](C0019-RESERVE.md)、[TRAILS](C0019-TRAILS.md)|[Lichtman 命题 5.2](https://arxiv.org/pdf/2309.08522#page=20) 的指数 $\Theta=2\sup \vert \Im t_j\vert$|见下文三条余量。去掉例外谱仅放宽后两条，第一条和第一轴长度仍在。三组放置、Rosser 支撑、严格小量还要分别验证。|
|[SIGN](C0019-SIGN.md)、[BALANCE](C0019-BALANCE.md)、[MARKS](C0019-MARKS.md)、[COUPLING](C0019-COUPLING.md)|上式代入单标记后对若干子集取最大值，[Wang–Zhu–Song 引理 3.12](https://arxiv.org/pdf/2612.04863v1#page=15)另有低秩模数与过渡盒条件|不能只改 $57/64$ 而保留其他由 $\Theta$ 推出的分支。$153/256$ 等旧上限仍可作为保守输入。重新增大上限要重做整套子集、切盒、底筛检查。|

### 4.1　三组分配的极限

在 SEMIPRIME 的参数约定中，饱和第一轴 $A=\nu-o(1)$，总模数指数 $D$，第二组 $B$，第三组 $D-A-B$。Lichtman 的三条余量分别为

$$
1-2D+B,\quad 2-\Theta-2D-3B,\quad
 2-2(1+\Theta)D-(3-4\Theta)B .
$$

第二条来自大剩余类，第三条来自相对长度，均须保留。$\Theta=7/32$、$B=x$ 得到三项上限 $(1+x)/2,57/64-3x/2,(32-34x)/39$。S 使后两条同为 $D<1-3B/2$。故在此分配下

$$
D<\min\{(1+B)/2,1-3B/2\}\le5/8.
$$

取上确界时需 $B=1/4$。这只是该组条件的极限。固定 $B=x\le1/5$，上确界始终由第一条决定。$x=1/5$ 时余筛参数 $(D-x)/x$ **严格小于 2**，即使取极限也只有 2。线性下筛在这里仍给零。若另行挪动 $B$ 必须证明存在这种分解。

特别容易混淆的是 $5/8>.6078924$。后一个数字来自 [SHARP](C0019-SHARP.md) 的**筛后**逐模数绝对误差，前者在此是**筛前**的带权模数估计。换用更低的前者或更精确的常数也不改变对象的差别。[RAW](C0019-RAW.md)和本文 §3 分别给出了这两类替换的限制。

## 5　手稿证明中的可迁移步骤

### 5.1　同时测量与极点

[卷 I 的张量秩例子](https://github.com/openai/math/blob/a2bbc6fd79ca59f967fa6599169d1e688ca75185/preprints/The-arithmetic-tensor-curve-December-30-2026/I/paper.tex#L1029-L1060)显示把模数下的坐标逐个取小代表可能增加有理秩。原误差只在一个坐标出现时，作张量幂也不能自动提升最坏精度。[VII.A 的数位与实部测量](https://github.com/openai/math/blob/a2bbc6fd79ca59f967fa6599169d1e688ca75185/preprints/The-arithmetic-tensor-curve-December-30-2026/VII.A/paper.tex#L4184-L4240)把一个观测分成模 $p$ 的数位、实数小数部分和两个尺度。[VII.B 的中心交点](https://github.com/openai/math/blob/a2bbc6fd79ca59f967fa6599169d1e688ca75185/preprints/The-arithmetic-tensor-curve-December-30-2026/VII.B/paper.tex#L2102-L2158)则要保留同一张图上的两支箭头，各自的像秩不足以决定差的秩。[VII 的过墙定理](https://github.com/openai/math/blob/a2bbc6fd79ca59f967fa6599169d1e688ca75185/preprints/The-arithmetic-tensor-curve-December-30-2026/VII/paper.tex#L14052-L14095)明确要求同一输入截面、两侧都可用的样本和补样本。[主测量方程](https://github.com/openai/math/blob/a2bbc6fd79ca59f967fa6599169d1e688ca75185/preprints/The-arithmetic-tensor-curve-December-30-2026/VII/paper.tex#L855-L905)由许多一次素点的首迹和同一球面位置的整个特征多项式组成。有了前者再补一条高阶联合读数，才有后续辨认的入口。C0019 对应的警告是不能把两个不同选择下的高相关量当成同一张表上的联合约束。

[首迹以外的部分](https://github.com/openai/math/blob/a2bbc6fd79ca59f967fa6599169d1e688ca75185/preprints/The-arithmetic-tensor-curve-December-30-2026/VII/paper.tex#L1828-L2026)用自配对的对数。已知一次项后，剩余系数是平方差，本身未必非负，乘回已知侧的高次 Euler 指数使之非负，然后才用 Landau。[残余矩到有限除子](https://github.com/openai/math/blob/a2bbc6fd79ca59f967fa6599169d1e688ca75185/preprints/The-arithmetic-tensor-curve-December-30-2026/VII/paper.tex#L2084-L2208)在 $1/2+\delta$ 上付 $O(1/\delta)$，拿同一三角多项式同时测试任意有限组留数，推到平方可和，利用留数为整数得到有限支撑。少掉整数性，平方可和并不排除任意多项。对 C0019，$J/U$ 不是整数，$U$ 下的一份异常权只有 $1/U$，不能照抄这一步。可迁移的是先补公开的非负量，再控联合二阶矩的顺序，见[预筛延拓](C0019-EXTEND.md)与[主特征极点修正](C0019-POLES.md)。

[卷 IV 的全迹公式](https://github.com/openai/math/blob/a2bbc6fd79ca59f967fa6599169d1e688ca75185/preprints/The-arithmetic-tensor-curve-December-30-2026/IV/paper.tex#L2522-L2569)把导子项放在时间零点。仅凭远离零的公式不能恢复它。[VII 正时间恒等式和局部扭转](https://github.com/openai/math/blob/a2bbc6fd79ca59f967fa6599169d1e688ca75185/preprints/The-arithmetic-tensor-curve-December-30-2026/VII/paper.tex#L2209-L2466)用原子与连续部分互斥分出有限位置，再用局部单位上的平凡性及特征取值稠密拆开有相同剩余特征的素点。高分歧扭转另测导子。由无穷处实移位半整数化和 $|b|\le1/4$ 得 $b=0$。[由块到 tempered](https://github.com/openai/math/blob/a2bbc6fd79ca59f967fa6599169d1e688ca75185/preprints/The-arithmetic-tensor-curve-December-30-2026/VII/paper.tex#L2912-L3181)的自配对极点 $2a$ 恰在 $a=1/4$ 时可能被中央零点遮蔽，故指定低秩对偶超尖分量作全局测试，把极点移至 $a-(m-1)/2$，避开半整数直线。[合同曲面的推论](https://github.com/openai/math/blob/a2bbc6fd79ca59f967fa6599169d1e688ca75185/preprints/The-arithmetic-tensor-curve-December-30-2026/VII/paper.tex#L3182-L3250)经主同余覆盖、中心分量投影扣掉行列式特征，再用连续谱的酉诱导与尖点谱的无穷处 tempered 性得到 $1/4+r^2$。HYBRID 只取最后这一结论。本文的[三重和](C0019-ZERO-TRIPLES.md)另用正时间分离，靠薄带把全同面上的伽马项压小。

### 5.2　非线性 Poisson 与转移

[XIX 的有限处构造](https://github.com/openai/math/blob/a2bbc6fd79ca59f967fa6599169d1e688ca75185/preprints/The-arithmetic-tensor-curve-December-30-2026/XIX/paper.tex#L1615-L1655)区分作用于整个诱导族的中心多项式与能看见单值算子的 Euler 多项式。二者给容许分子加可除性约束。[局部乘子](https://github.com/openai/math/blob/a2bbc6fd79ca59f967fa6599169d1e688ca75185/preprints/The-arithmetic-tensor-curve-December-30-2026/XIX/paper.tex#L1982-L2030)靠互补多项式之商中的行列式单位消去单值算子依赖。[分层求和与多项式纤维](https://github.com/openai/math/blob/a2bbc6fd79ca59f967fa6599169d1e688ca75185/preprints/The-arithmetic-tensor-curve-December-30-2026/XIX/paper.tex#L24436-L24708)先合并边界轨道，再在紧加法商上取 Fourier 系数；逐个纤维也可在固定分母格上取小支撑截函数。[转移的像](https://github.com/openai/math/blob/a2bbc6fd79ca59f967fa6599169d1e688ca75185/preprints/The-arithmetic-tensor-curve-December-30-2026/XIX/paper.tex#L29379-L29446)仍需共同有限水平、无穷处增长和局部函数方程等兼容条件。

$p+rs=N$ 的确是多项式纤维。单靠纤维的等式没有节省。离散整数坐标下宽小于 1 的截函数换到单位尺度，$m$ 阶导数一般要付 $N^m$。更直接地，任何精确选择相邻两个整数中一个的光滑函数，归一化后由中值定理至少有一处一阶导数达到 $N$。手稿中对固定测试的输出半范数由输入高阶半范数控制，未给这列随 $N$ 改变、还要编码真素数的测试的一致小量。[零点三重和](C0019-ZERO-TRIPLES.md)选择另一种分工，用模 $N$ 的正交处理精确等式，实数截函数只需要宽 $(\log\log N)^{-3}$。

### 5.3　把首迹方法放到本题长度上

[XX 的首迹 Gram 估计](https://github.com/openai/math/blob/a2bbc6fd79ca59f967fa6599169d1e688ca75185/preprints/The-arithmetic-tensor-curve-December-30-2026/XX/paper.tex#L5092-L5176)把张量积的不变量用 Schur 引理识别成唯一频率，取短光滑素数窗，将对数导数移到 $3/4$，两次分部积分付 $\delta^{-2}$，扣高次素数幂，最后得到 $O_n(QY^{-1/50})$ 和 $Y\ge4L_{\rm level}$。[随后恢复每行](https://github.com/openai/math/blob/a2bbc6fd79ca59f967fa6599169d1e688ca75185/preprints/The-arithmetic-tensor-curve-December-30-2026/XX/paper.tex#L6769-L6825)先选 $Y$ 使每项误差小于 $1/(4M)$，再用有理权近似，$M$ 至少是行数。[本地稀疏首迹资产](../assets/SPARSE-ARITHMETIC-TRACES.md)用于固定表示的加权 Mertens 和。它不承诺 $M\asymp\varphi(N)$、$Y\le N$ 时有同样的 Gram 下界。

**以下给出单模数上的秩限制。** 固定 $0<\alpha<1,\ \epsilon>0$。行是模 $N$ 的全体奇特征，列允许任意个

$$
v_{a,b}(\chi)=\chi(a)\overline{\chi(b)},\quad
       ab\le N(\log N)^{1-\epsilon},\quad P^-(ab)>N^\alpha .
$$

允许空积，允许单个素数上的高次幂与共轭。矩阵秩为 $o(\varphi(N))$。事实上整数 $m=ab>1$ 只有有界多枚素因子。固定除末素数以外的有序乘积 $d$，末素数由素数计数上界至多给 $O_\alpha(N/(d(\log N)^\epsilon))$ 个选择。其余素数的调和和有界，每个 $m$ 的有序分解数也有界。于是总列数去重后为 $O_\alpha(N/(\log N)^\epsilon)$，而 $\varphi(N)\gg N/\log\log N$。任意列加权的行 Gram 矩阵都有核，距单位矩阵的算子范数至少为 1。

更精确地说，单位群对 $\pm1$ 取商后，每个出现的 $a/b$ 类只给一个方向，不同类因 (4) 的奇正交而互相垂直。对未出现的单位类 $z$，两种权 $1\pm\Re\chi(z)$ 在全族上均非负、均值 1，且给出所有上述列完全相同的加权平均。若 $z^2\equiv-1\bmod N$ 使实部恒零，换成虚部。总可选实部或虚部让均方至少 $1/2$，于是它本身的两种加权平均相差至少 1。

**这类遗漏确实遇到真实三轴。** 在 H 下取 $p\in I$ 为素数，$q=rs\in I$ 为第五根粗的两素因子数，只看两者均与 $N$ 互素，先不限制 $p+q$。两集合大小均 $\asymp N/\log N$，后者只取 $N^{.25}<r<N^{.3}$ 再数 $s$ 得下界。令 $Z$ 为任意 $o(\varphi(N))$ 个单位剩余类。均匀独立取两数，$p/q\in Z$ 的概率为 $o(1)$。证明是非主特征在 $p$ 上的和为 $O(\sqrt N L^{O(1)})$，由 H 的普通素数定理。对整数 $q$ 的指示与 $Z$ 的指示用 Parseval，故这部分的配对数至多

$$
\frac{|P||Q||Z|}{\varphi(N)}
       +O\left(\sqrt N L^{O(1)}\sqrt{|Q||Z|}\right)=o(|P||Q|).
$$

所以可取这样的 $z=p/(rs)$。权可以随要分辨的比值而改变。**结论只关于从有限列重建整个谱族**，没有声称改变奇特征均匀测度是算术允许的操作。特别地，真解之比 $-1$ 在空积给的方向上，该事实并不排除直接计算这个方向的总系数。

## 6　大弧和行列式小弧通过以后

记偶数 $H$，用 Lean 定义 Boxes 的原参数和区间。$M,R\ge H^{.01}$，$M_2R_2<H\le YMR$。$m$ 与 $H$ 互素且最小素因子超过 $\exp((\log H)^{3/4})$，$n$ 的权 $\beta(n)$ 任意且模至多 $\log^{C_\beta}H$。$a\in[Y,4Y]$ 由 $k\ge1$ 个分隔好的小素数段各取一枚相乘，避开 $H$ 的素因子。令

$$
B_q=\sum_{a,m,n:\ H-mn=aq}\eta(a/Y)\mu(m)\beta(n).
$$

行列式小弧将 $\sum_{q\le H}|B_q|^2$ 与原大弧积分之差压到 $O(MRY/\log^{2A}H)$。大弧定理在同一 $A_0,k$ 下压住积分本身。取两个有效起点的最大值，Cauchy 并用 $\lfloor H/Y\rfloor Y\le H$ 得

$$
\sum_{1\le q\le H/Y}|B_q|\ll H/\log^A H .
$$

这是对每个够大 $H$、每个允许的素数段组和盒子成立的。$A_0,k$ 依赖固定输入，不能随意指定。特别允许事后在余商 $q$ 上加任何模不超过 1 的权，包括符号和粗数条件。不能把任意权移到 $a$ 上，也不能取 $k=0$。

另一方面 $Y\le\exp(2(\log H)^{1/2-\epsilon/8})$，最终 $(4Y)^5\le H$。所以 $P^-(aq)\le a\le4Y$，而 $aq$ 为合数或一枚小素数，另一边 $mn$ 为合数。把 $aq$ 放在补数边会被筛掉，换到真素数边也没有中央窗真素数。这解释了为什么新核验完成的估计能控制带标记的删去部分，却没有直接估计原题余下的行。

## 7　再读 2027 年 1 月 1 日北京时间合入的版本

### 7.1　先校对版本和证明状态

[合并记录 #12](https://github.com/openai/math/pull/12)对应 UTC 2026-12-31 22:34:17，即北京时间 2027-01-01 06:34:17。北京时间 22:05 再取主分支仍为 `a2bbc6fd79ca59f967fa6599169d1e688ca75185`，与本页首轮取到的版本相同。[更新记录](https://github.com/openai/math/blob/a2bbc6fd79ca59f967fa6599169d1e688ca75185/history.md#december-31-2026)列出 388、389、390、391 四个系列，分别是无外力三维 Navier–Stokes 爆破、算术张量曲线、真空引力坍缩、牛顿多体逃逸及半经典极限。和上一合并版 `0364b3e0` 比较，预印本顶层另多两个落款 12 月 9 日的欧氏着色目录，不能将目录落款当成本次合并日期。

[算术张量曲线](https://github.com/openai/math/tree/a2bbc6fd79ca59f967fa6599169d1e688ca75185/preprints/The-arithmetic-tensor-curve-December-30-2026)共 39 份正文。此次按仓库对象核对全部 39 份 TeX 的完整性，逐篇检索与当前偏差有关的证明段落，再精读相关部分。没有逐行验证全部证明。特别补足首轮对正式 Lean 入口说明不足之处。

[形式化目录](https://github.com/openai/math/blob/a2bbc6fd79ca59f967fa6599169d1e688ca75185/lean/formalization.yaml)的 sources 列有该系列 I–VIII、XI–XIII 共 11 个分卷，末尾 [review 状态为 unchecked](https://github.com/openai/math/blob/a2bbc6fd79ca59f967fa6599169d1e688ca75185/lean/formalization.yaml#L2811-L2812)。这是目录的审查元数据。其中没有列出每一分卷的完整核验结论。第 VII 篇有以下两个实质性入口。

| 源码及位置 | 实际形式及边界 |
|---|---|
| [GeneralizedRamanujan.lean](https://github.com/openai/math/blob/a2bbc6fd79ca59f967fa6599169d1e688ca75185/lean/OAI/NumberTheory/Langlands/Challenges/GeneralizedRamanujan.lean#L168-L252) | 对每个数域构造完备化与各秩图册。结论包括图册的 Sound 条件、酉尖点的局部分量存在、所有位置的 AlmostL2、有限球面处 Satake 参数模一。AlmostL2 明写中心酉性和行列式壳上稠密向量的矩阵系数 $L^{2+\epsilon}$ 可积性。没有在此入口直接声明某个给定同余曲面拉普拉斯算子的谱隙。 |
| [GrandRiemannHypothesis.lean](https://github.com/openai/math/blob/a2bbc6fd79ca59f967fa6599169d1e688ca75185/lean/OAI/NumberTheory/Langlands/Challenges/GrandRiemannHypothesis.lean#L14-L62) | 标准和两表示的 Rankin–Selberg 根系都覆盖。外层结论是删去有限集后的 IncompleteRH，包含绝对收敛区的乘积、局部阶数、正半平面上零点实部和极点阶数。没有在此入口给出带导子常数的显式公式或多个不同加法频率间的相关。 |
| [共同的 HilbertSpaceFormulation](https://github.com/openai/math/blob/a2bbc6fd79ca59f967fa6599169d1e688ca75185/lean/OAI/NumberTheory/Langlands/Carta/HilbertSpaceFormulation.lean#L26-L44) | 两个入口都调用 Carta.exists_autRH。内部以同一套图册和字典合并局部 tempered 输入、Rankin 乘积和谱塔的零点信息。不要将两次独立存在量词直接认成同一对象。 |
| [AutRH.Proof 的删因子步骤](https://github.com/openai/math/blob/a2bbc6fd79ca59f967fa6599169d1e688ca75185/lean/OAI/NumberTheory/Langlands/Carta/AutRH/Proof.lean#L32-L67) | 在 $\Re s>0$ 先用 tempered 性识别完成函数和删因子函数的阶数，再传递零点和极点。这一步说明入口中删去有限处的理由，不是另一个零点猜测。 |

[Ramanujan 的比较器配置](https://github.com/openai/math/blob/a2bbc6fd79ca59f967fa6599169d1e688ca75185/lean/ComparatorChallenges/GeneralizedRamanujan.json)和[零点的配置](https://github.com/openai/math/blob/a2bbc6fd79ca59f967fa6599169d1e688ca75185/lean/ComparatorChallenges/GrandRiemannHypothesis.json)均指定声明、三条允许的标准公理和 Nanoda。此次核对源码与配置，未在本地运行这两条外部证明链。第 VII 篇推至 Selberg $1/4$ 仍需[主同余覆盖、消去剩余谱及 Casimir 识别](https://github.com/openai/math/blob/a2bbc6fd79ca59f967fa6599169d1e688ca75185/preprints/The-arithmetic-tensor-curve-December-30-2026/VII/paper.tex#L3182-L3250)。因此 §2 的两个谱因子改算维持原有条件标记。

### 7.2　多看几卷后，哪些工具能用

1. [X 的变时间素数平均](https://github.com/openai/math/blob/a2bbc6fd79ca59f967fa6599169d1e688ca75185/preprints/The-arithmetic-tensor-curve-December-30-2026/X/paper.tex#L1599-L1648)只将紧群方向换成 Haar 平均，保留真实的时间坐标。固定 $\tau$ 时 $q_v^{i\tau}$ 的均值可随上端旋转。证明用非平凡首迹的 $o(x/\log x)$ 加部分求和，误差估计带 $|\tau|$。它不能直接处理[变宽弧](C0019-DELTA.md)中的增长高度或由目标决定的大批扭转。这里比单纯读“等分布”更有用的是确定了必须保留的坐标。
2. [III 的两次限制](https://github.com/openai/math/blob/a2bbc6fd79ca59f967fa6599169d1e688ca75185/preprints/The-arithmetic-tensor-curve-December-30-2026/III/paper.tex#L10814-L10866)用同一张量在两个映射下的不同核检测隐藏部分。[VI 的选定素点](https://github.com/openai/math/blob/a2bbc6fd79ca59f967fa6599169d1e688ca75185/preprints/The-arithmetic-tensor-curve-December-30-2026/VI/paper.tex#L52035-L52092)强调选子集时低层读数的稳定性和高层比较要在同一组数据上完成。二者都要求比较之前先证明相应的相容性。不能据此把在原表观测到的偏差直接复制到邻表。
3. [XVI.C 的双线性判据](https://github.com/openai/math/blob/a2bbc6fd79ca59f967fa6599169d1e688ca75185/preprints/The-arithmetic-tensor-curve-December-30-2026/XVI.C/paper.tex#L10643-L10665)是本次最有用的发现。取它在有理数域上的特例，配合项目已有的逐层连续校正，得到[固定原行的同向平移定理](C0019-DIAGONAL-SHIFTS.md)。它以该判据和 H 为外部输入，未在上述目录中找到该判据的独立 Lean 入口。
4. [XXII 的局部伽马商](https://github.com/openai/math/blob/a2bbc6fd79ca59f967fa6599169d1e688ca75185/preprints/The-arithmetic-tensor-curve-December-30-2026/XXII/paper.tex#L145313-L145350)对深分歧角色用单位子群的精确正交。直接在整数上推导后，得到[高斯和单相位、相位数和矩阵稳定秩](C0019-GAUSS-TWIST.md)。该有限论证无须接受整篇外部转移定理。
5. [XXII 的实 Kloosterman 比较](https://github.com/openai/math/blob/a2bbc6fd79ca59f967fa6599169d1e688ca75185/preprints/The-arithmetic-tensor-curve-December-30-2026/XXII/paper.tex#L131631-L131673)处理的是实点轨道积分和函数空间的匹配。XXVI 搜到的 [unshifted convolutions](https://github.com/openai/math/blob/a2bbc6fd79ca59f967fa6599169d1e688ca75185/preprints/The-arithmetic-tensor-curve-December-30-2026/XXVI/paper.tex#L161794-L161825)处理格点改动的上同调。均未从这些段落得到按整数模数求和的 Kloosterman 新界。

**判断。** 本次最值得追踪的是 XVI.C 反复使用同一方向时的频率约束。原目标恰好使两个线性形式平行，故还要找额外的算术输入，才能从平移平均推进到特定零步。

**独立对照。** [八顶点素数计数](C0019-PRIME-CUBE.md)用 Leng 定理 5 和单个素数顶点的算术进展估计替换第 XVI.C 篇的输入。对每个预选原行集合，在 $N/(\log N)^D$ 长的平移区间得到无条件的四层分布。新手稿在这个问题上的额外作用是条件性地把长度缩短到 $N^{1-\delta}$，并允许更多线性形式。零步缺口没有改变。北京时间 22:17:19 再查主分支，仍是本节所列提交。
