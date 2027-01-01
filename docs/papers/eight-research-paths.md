# 八项研究的加强步骤与适用边界

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[论文与文献](../contents/papers.md)　·　[论文、证明与文献对照](../contents/2027-01-01.md#area-7)

[数学资产库](../MATH-ASSETS.md) · 2026-12-31

以下推导使用相关笔记的定理和假设，尚需独立复核。编号沿用各专题原有次序。

<a id="p1"></a>

## 1　非平凡匹配的两层归约与全部取等

**现有证据。** [三元](../assets/PARTITION-CUT-TRIPLES.md)和[四元](../assets/PARTITION-CUT-QUADRUPLES.md)笔记对 $k=3,4$、$s\ge3$、$n\ge sk$ 给出完整公式。条件是匹配数小于 $s$ 且覆盖数大于 $s-1$。与 [Frankl–Kupavskii 猜想 2，式 (10)](https://arxiv.org/pdf/1607.06126#page=4) 对照时，原论文的匹配数参数应写成 $s-1$。例如 $k=3,s=5,n=17$ 时，三种候选分别有 364、372、350 条边，中间候选不可丢掉。[四元普通匹配](https://arxiv.org/pdf/2605.26060#page=1)也有两层归约，稿中应明确逐项扣除前人成果。

**论证。** 先用上述例子交代为何多出一个候选，随后给出两层传播、完整点归纳、完整点对造成的缺口、等号恢复。把 [P1020 中间弦不等式](https://github.com/CGandGameEngineLearner/goldbach-proofs/blob/86efa1c3606dc86a8b8dbd7b0a41b50cf8cb8d43/lean/Conjectures/Erdos/P1020/Layer7.lean#L296-L303) 写成有独立假设的数学引理，交代来源与参数对应。为每一种搜索终止规则给出引理，附上证书清单、版本锁和独立检查器。等号证明要从左移终点回到原族，特别检查三元的两类尾族及并列点。

**影响最大的复核。** [一般参数稿](../assets/PARTITION-CUT-MATCHING-TRANSITION.md)声称存在与 $k,s$ 无关的绝对门槛，过门槛只余整块和加星模型。这里要让复核人分别检查 $k$ 固定、$s$ 固定、两者均无界三种子列，逐项匹配[大底集匹配预印本](https://arxiv.org/pdf/2612.23446#page=15)和[固定行长稳定性输入](https://arxiv.org/pdf/2610.16203#page=42)。最危险的一步是从相对误差趋零，走到恰好差一条边也能判定的分类。外幂结论另查小特征、降域、非坐标取等的恢复。复核顺利就以统一定理领衔，三、四元全参数作为精确补充。

**资源分配。** 五元集已有 [$s=3,4,5$](../assets/PARTITION-CUT-SHORT-LAYERS.md) 和 [$s\ge7876$](../assets/PARTITION-CUT-MISSING-STAR.md) 两端的全底集依据。中间先做能批量排除参数的缺口估计，计算只补余下的交替层。不能把这两端间的所有参数都称为完全未知。

具体可先对每个 $s$ 确定加星型 $H$ 首次严格超过整块 $Q$ 的底集大小 $n_+$。对 $n_+-1,n_+$ 先精确比较所有中间候选。若这两层都证得两候选上界与等号分类，就用[两层传播定理](../assets/PARTITION-CUT-TWO-LAYERS.md)结束该组参数。若有中间候选超过上界，要分出它占优的整个区间。五元的实质困难是除了完整点对，还要同时估计可任意补全的三元集和它在旧行中强迫的缺口。可从[指定点集上的三元计数](../assets/PARTITION-CUT-FULL-TRIPLES.md)入手，先核对耐删条件，再接入原分层上界。

<a id="p2"></a>

## 2　稠密素数子集的最坏分拆损失

[Alsetri–Shao 定理 1.1](https://arxiv.org/pdf/2405.18576#page=2)说明，即便相对密度任意接近 1，素数子集的两两和仍可能漏掉正比例偶数。[本地极值稿](../assets/DENSE-PRIME-LOSSES.md)定义 $M_\tau(\delta)$ 为保留相对下密度至少 $1-\delta$ 的素数后，损失至少 $\tau$ 比例有序分拆的偶数上密度的上确界。对固定 $0<\tau\le1$，原稿给出 $\delta\log\log(1/M_\tau)\to\tau c_*$，其中

$$
C_2=\prod_{p>2}\left(1-\frac1{(p-1)^2}\right),\qquad c_*=e^{-\gamma}C_2.
$$

### 补充推导　将误差推进到一次对数的相对误差

沿用[指数平滑转移](../assets/ABEL-PRIME-TRANSFER.md)及极值稿第 2 至 4 节的输入，可以推出

$$
\boxed{\log\log(1/M_\tau(\delta))=\tau c_*/\delta+o(1)}
 \quad\Longleftrightarrow\quad
 \log(1/M_\tau(\delta))=(1+o(1))\exp(\tau c_*/\delta).
$$

相对误差在 $\log(1/M_\tau)$ 上，仍不能写成 $M_\tau\sim\exp(-\exp(\tau c_*/\delta))$。

**按抽样次序分摊碰撞。** 用[高阶矩稿第 1 节](../assets/RESIDUE-HIGH-MOMENTS.md)的记号。$W$ 是不超过 $z$ 的素数之积，$\nu$ 是模 $W$ 偶余数上的概率分布，最大点质量至多 $1/(dW)$。$B(a)$ 表示对目标按 $\nu$ 平均、按各自许可比例归一化的单位余数权。令

$$
R=\log(1/d),\qquad k=\lceil(\log R)^2\rceil,\qquad v=R\log R,\qquad
 F_p=\frac{p-1}{p-2},\qquad P(x)=\prod_{2<p\le x} F_p .
$$

取 $R$ 充分大、$z\ge R$。独立抽 $n_1,\ldots,n_k$。在奇素数 $p$ 处，非零项数为 $m_p$，不同非零类数为 $u_p$。局部平均满足

$$
\left(1-\frac{u_p}{p-1}\right)F_p^{m_p}\le F_p^{m_p-u_p}.
$$

每个非零余数第一次出现免费，重复出现才记一次。给定前 $i-1$ 次抽样，定义

$$
T_i(n)=\prod_{\substack{2<p\le z\\ n\bmod p\text{ 属于先前出现的非零类}}} F_p .
$$

各素数的右端乘起来正好是 $\prod_{i=2}^k T_i(n_i)$，无须用所有两两碰撞的个数代替。

**条件期望。** 对全体模 $W$ 余数均匀取 $n$，由中国剩余定理，

$$
\mathbb E_{\rm unif}T_i^v
 =\prod_{2<p\le z}\left(1+\frac{a_p}{p}(F_p^v-1)\right),\qquad
 0\le a_p\le k,
$$

其中 $a_p$ 是先前出现的不同非零类数。以下误差对前面所有抽样值以及 $z\ge R$ 一致。

1. $p\le R$ 时，$\log F_p\ge1/(p-1)$，故 $F_p^{-v}\le1/R\le1/p$。局部因子至多 $F_p^v(k+1)/p$。这一段的对数和至多 $v\log P(R)-R+o(R)$，因为 $\sum_{2<p\le R}\log p=R+o(R)$ 且 $\pi(R)\log(k+1)=o(R)$。
2. $R<p\le 2R$ 时，由 $\log F_p\le1/(p-2)$ 得 $F_p^v=O(R)$，对数和为 $O(\pi(2R)\log(1+k))=o(R)$。
3. $p>2R$ 时，$F_p^v-1\ll vR^{0.51}/p$。对数和至多 $O(kvR^{0.51}\sum_{m>2R}m^{-2})=o(R)$。

用最大点质量限制及幂平均，

$$
\mathbb E_\nu T_i\le
 (d^{-1}\mathbb E_{\rm unif}T_i^v)^{1/v}
 \le P(R)\exp(o(1/\log R)).
$$

这里 $\log d^{-1}=R$ 与小素数段的 $-R$ 抵消。依次对最后一次、倒数第二次等抽样取条件期望，得

$$
\mathbb E_{a\in(\mathbb Z/W\mathbb Z)^\times} B(a)^k
 \le \left[P(R)\exp(o(1/\log R))\right]^{k-1}.
$$

**返回真实素数。** 对每个固定 $\delta$ 取 $\beta\ge M_\tau(\delta)/2$ 的删法。按原稿取区间左端比例 $a=1-\delta^2$、$\eta=(1-a)\beta/4$、$d=\eta/2$。先取 $X\to\infty$，再取 $z\to\infty$，最后才让 $\delta\downarrow0$。原稿的 Hölder 步骤现在给出

$$
(a\tau/2)^{k/(k-1)}\le\delta P(R)\exp(o(1/\log R)).
$$

由 [Dusart 定理 6.12](https://arxiv.org/pdf/1002.0442#page=11) 及双生素数常数乘积的尾界，
$P(R)=(\log R+O(1/\log R))/(2c_*)$。用原稿已给的首项可知 $\log R\sim\tau c_*/\delta$，且 $\log R-\log\log(1/M_\tau)=o(1)$。因 $1/k=O(\delta^2)$，左端为 $\tau/2+O_\tau(\delta^2)$。移项即得 $\log\log(1/M_\tau)\ge\tau c_*/\delta-o(1)$。

反向令 $\log y=\tau c_*/\delta+\sqrt\delta$。$\tau<1$ 时按原构造取 $\tau'=\tau+\delta^3$，只删选中配对的一端，$\tau=1$ 时另删唯一不动点。令 $Q=\prod_{p\le y}p$。所需相对密度至多

$$
\frac{\tau+O(\delta^3)}{2P(y)}+O(1/\varphi(Q))\le\delta
$$

对充分小的 $\delta$ 成立，因为分母内的 $\sqrt\delta$ 大过 $O(1/\log y)$ 和把 $\delta^3$ 换到分母所需的 $O(\delta^2)$。整除 $Q$ 的有限个素数一同删去。原稿给出 $M_\tau\ge 2/Q$，故 $\log\log(1/M_\tau)\le\log y+o(1)$，两边合拢。

**再上一层。** 复核时优先查小素数条件期望的 $-R$、固定 $\delta$ 时各个极限的次序、$\tau=1$ 的严格清空。随后研究接近最坏值时的删点结构。[已有逆向估计](../assets/GOLDBACH-LOSS-INVERSE.md)只给许多固定大小小组各自的共同余数。下一步应量化哪些素数上余数必须集中，允许多少组结构同时存在，并检查混合构造。当前没有全体目标共用单个模数的结论。

<a id="p4"></a>

## 4　移动系数指数方程的数量与位置

[移动系数稿](../assets/PAIR-MOVING.md)对所有方向见证的并集只计一次。在特征满足共同核条件、各方程无真消失子和等原假设下，允许固定复系数、逐点换任意次数的代数见证。所得指标集有界个高度球即能覆盖，半径 $O(1+H)$，点数 $O((1+H)^r)$ 且幂次可达。常数依赖原稿列明的尺寸和频率格参数。[固定方程的经典结果](https://doi.org/10.1023/A:1001719425893)和 [ESS 定理 2.1](https://arxiv.org/pdf/math/0409604#page=9)在证明中的位置要分别标明。

### 补充推导　代数输入下去掉定位定理的见证次数限制

设频率和全部多项式系数都在固定数域 $K$。依[有效性稿第 2 节](../assets/PAIR-SKOLEM-BOUNDS.md)对有界次数见证的定位结论，以下降域论证将指标界

$$
\|n\|_\infty\le C_{\rm input}(1+H)
$$

推广到任意次数的代数见证，$C_{\rm input}$ 可依赖实际输入。

固定一个可行指标，见证为 $[z]\in\mathbb P^{\ell-1}(\overline{\mathbb Q})$。等式都是 $K$ 上的齐次线性方程。全部真子和非零条件写成 $M$ 个 $L_j(z)\ne0$。在包含见证坐标的有限伽罗瓦扩张 $E/K$ 中，令 $W$ 是 $z$ 的所有 $K$ 共轭的 $E$ 线性张成空间，$e=\dim W$。任取 $e$ 个独立共轭行排成矩阵 $A$。每行射影高度至多 $H$，故其全体极大子式组成的向量 $\Delta$ 满足

$$
h([\Delta])\le eH+\log(e!).
$$

在每个有限处用逐行最大值的乘积，在无穷处再乘 $e!$ 即可。任选可逆的 $e$ 列 $J$，令 $B=A_J^{-1}A$。行空间在伽罗瓦作用下不变，且 $B_J=I_e$，这个规范形唯一，故 $B$ 的元素在 $K$ 中。按克拉默法则，各元素都是同一分母下的子式比，所以 $h([1:B])\le h([\Delta])$。

每个 $L_j$ 在 $W$ 上都不恒为零，因为 $z\in W$。在 $\{1,\ldots,M+1\}^e$ 中，每个坏超平面至多盖住 $(M+1)^{e-1}$ 个格点。可取整数行 $b$，使 $z'=bB$ 非零并避开所有坏超平面。原等式在整个 $W$ 上成立。于是

$$
z'\in K^\ell,\qquad h([z'])\le eH+\log(e!)+\log(e(M+1)).
$$

用新预算及次数上界 $[K:\mathbb Q]$ 代入原定位结论。新见证只用来控制指标位置，不能用扩大后的预算直接判定旧预算下的可行性。

**适用边界。** 列出[有效极小零和估计的准确陈述](https://github.com/CGandGameEngineLearner/goldbach-proofs/blob/63c63149bfad346cd69126c51c33325c0de354f6/lean/Conjectures/Erdos/SkolemUniformRadical.lean)，与[近年的消去界](https://arxiv.org/pdf/2612.33319#page=2)逐项比假设。区分任意复系数的一致计数和固定代数输入的有效定位。应用建议选[一次有理专化保住无穷多个矩阵的所有子式](../assets/PAIR-SPECIALIZE.md)，突出有限个原族代表的作用。交代哪些常数可计算、哪些只证存在、哪些已有可运行的实现。

<a id="p5"></a>

## 5　最优恢复的精确复杂度与几何通用性

把[恢复模型](../assets/RANK-RECOVERY-GUIDE.md)的实际量词放在第一页，说明何时同一组输出要同时服务多条目标，为何取所有维数至多 $d$ 的实赋范空间。然后给出分界。

- [固定参数](../assets/RANK-BOOLEAN.md)中，输出秩 $p\le1$、检验维数 $d=1$ 或目标数 $t\le p+d$ 时可用线性规划。固定 $p,d\ge2$ 后，从 $t=p+d+1$ 起，下界比较已 NP 完全。特别是 $p=d=2,t=5$ 就够。
- [可变参数](../assets/RANK-REAL.md)中，分别固定 $d=2$ 或 $p=2$ 并让另一参数增长，两类受限输入都实现 $\exists\mathbb R$ 完全性。精确等号的复杂度须单列。
- 在[原表的几何通用性](../assets/RANK-REAL.md)之后放[具体的半正定表示障碍](../assets/MOMENT-SURFACE.md)。前者是暴露面经仿射映射的通用性，后者对一张具体表的目标邻域给出不可表示结论。对照 [Shitov 的非负分解通用性](https://arxiv.org/abs/1606.09068)和 [Scheiderer 的凸几何结果](https://arxiv.org/abs/1612.07048)。

### 补充推导　五行两输出的定量下界

给定 $u$ 个布尔变量。加入 $b_{ij}$ 表示 $x_i\land x_j$，每对用三个子句

$$
(\neg b_{ij}\vee x_i),\qquad(\neg b_{ij}\vee x_j),\qquad
 (b_{ij}\vee\neg x_i\vee\neg x_j).
$$

对角线用 $x_i$。由[五行构造第 1 至 3 节](../assets/RANK-BOOLEAN.md)，用 $O(u^2)$ 个变量和子句产生五行、双输出、二维检验的原表，读数维数至多 $O(u^4)$，方向数也至多 $O(u^4)$。相应暴露面线性投影为相关多面体

$$
\operatorname{COR}(u)=\operatorname{conv}\{xx^\top:x\in\{0,1\}^u\}.
$$

任何给这个面作精确半正定提升的方案，都可直接投影给 $\operatorname{COR}(u)$。由 [Lee–Raghavendra–Steurer 定理 1.1](https://arxiv.org/pdf/1411.6317#page=5)，提升矩阵阶数至少为 $2^{\Omega(u^{2/13})}$。同一界适用于能精确表示整个恢复凸包的方案。首先把下界陈述在具体取等面及其投影上，避免在整个凸包可能根本没有有限提升时失去信息。

**继续研究。** 分开讨论等号、严格比较和带误差保证的近似计算。现有归约会产生很小的间隙，不能从精确困难性直接推出常数近似困难。先量化舍入和误差的代价，找有可用近似保证的参数区间。[矩形代数次数](../assets/RANK-SECTIONS.md)有独立的几何读者和证明体系，宜单独审阅。

<a id="p6"></a>

## 6　多重并集极值的新增参数范围与稳定性

任取允许重复的 $s$ 个成员，并集大小至多 $q$。用 [Frankl–Kupavskii 的多重并集猜想 2](https://arxiv.org/pdf/1901.09278#page=3)定义原问题，它与第 1 项出自两篇不同论文。对照 [Kupavskii–Shubin 定理 1.1](https://arxiv.org/pdf/2612.36093#page=2)时，代入交问题的集合大小 $n-k$、交阈值 $n-q$ 和重数 $s$，可把该文的均匀范围写成 $2k\ge q+3-s$。

[本地范围](../assets/PARTITION-CUT-UNION-16.md)为 $sk\ge16q$。例如 $s=64,k=50,q=200,n=800$ 时 $sk=16q$，而 $2k=100<139$。补集模型中，交族的独立抽样率在 $s>32$ 时还可覆盖 $1/2<p\le1-16/s$。这些数值展示两种定理覆盖区域的差异，不能证明没有其他文献覆盖。

**优先研究。** [压缩族的系数 2](../assets/PARTITION-CUT-UNION-STABILITY.md)已经由[同时比较稿式 (31)](../assets/PARTITION-CUT-JOINT-MARGIN.md)对单种权重收紧为 $33/17$。对原族，在[小缺口判据式 (6)](../assets/PARTITION-CUT-NEAR-BLOCK.md)下已能退回同一候选，误差系数为 1。值得投入的是超过该门槛后怎样稳定地撤销压缩。记录每次逆移时两个候选核心的距离及不得不缺失的成员质量，优先分析两个候选接近并列时的误差累积。要交代比较对象是否必须是最优候选。

若要继续扩大参数范围，先列 $sk<16q$ 且 $2k<q+3-s$ 的情形，再剔除[大底集估计式 (7)](../assets/PARTITION-CUT-NEAR-BLOCK.md)满足 $D_J>E_J$ 的参数及其他已有结果。集中处理余下的中等底集和候选切换区，保留加权、取等、未压缩原族三个层次的区分。

<a id="p7"></a>

## 7　单调负担分配的门槛与算法

[Feige 的问题 24](https://arxiv.org/pdf/2610.06125#page=22)问一般单调负担下最多能保证多少件任务有 MMS 分配。其定理 1 给出 $n+\Theta(\log n)$。[跨列净覆盖稿](../assets/PARTITION-CUT-CHORE-PANEL.md)给出

$$
\mu(n)=n+\log_2 n+\tfrac12\log_2\log_2 n+O(1).
$$

写 $B(d)=\binom{d+1}{\lfloor d/2\rfloor}$，$D(n)=\min\{d\ge2:B(d)\ge n\}$。[有限门槛稿](../assets/PARTITION-CUT-CHORE-CORE.md)在 $D(n)\ge126$ 时把答案压到 $n+D(n)-2,n+D(n)-1$ 两个相邻值。现有材料不能宣称已确定所有 $n$ 的精确答案。组合部分优先排查 $n$ 刚超过 $B(D(n)-1)$ 时，近极值的列怎样偏离两大块构造。

### 补充推导　给定分割后可以构造解

令 $d=m-n\ge1$，先处理已显式给出的包清单，每一列可选至多一个包，目标为并集大小减包数至少 $d$。记清单编码长度为 $L$。可以在 $2^{O(d)}\operatorname{poly}(L)$ 时间内判定并返回一组选择。

1. 取按包含关系极小的可行选择。每包至少有两个私有点，否则删包不会减少净节省。包数若超过 $d$，任选 $d$ 包便覆盖至少 $2d$ 点，矛盾。
2. 枚举包数 $1\le l\le d$，令 $r=d+l\le2d$。点数不足时跳过。用 [Schmidt–Siegel 和 Naor–Schulman–Srinivasan 的完美哈希族构造，见定理 2.2](https://people.csail.mit.edu/virgi/6.s078/lecture17.pdf#page=6)，枚举把任务映到 $r$ 色的函数，保证任一 $r$ 点集至少一次被染成互异颜色。构造时间和族大小均为 $2^{O(r)}\operatorname{poly}(L)$。
3. 对一个着色，按列更新状态 $(a,U)$，分别表示已取包数和覆盖颜色集合。每次可跳过该列或从上一列的状态取本列一个包。保留 $a\le l$，状态数至多 $(l+1)2^r$，记录前驱。若能达到 $(l,[r])$，必已覆盖至少 $r$ 个不同任务。反向，从可行选择的并集中取 $r$ 点，某个着色将它们分开，算法一定找到。
4. 每人提供一份达到本人 MMS 基准的 $n$ 分割时，将选中包内的每件任务给一位覆盖它的已选者，剩余至多 $n-l$ 件各给一个未选者。单调性保证两类人都达标。任意单件都包含于该人某一份中。

在门槛附近 $d=O(\log n)$，因而时间是输入长度的多项式。算法解决给定包清单的选取，未解决从任意单调成本查询接口计算 MMS 或获得个人最优分割的复杂度。稿中还要检查相关参数化覆盖算法的先例。

<a id="p9"></a>

## 9　从三角和的局部振荡到允许间距变化的同时高点

[三角和极值稿](../assets/TRIANGLE-TYPICAL-EXTREMES.md)给出典型起点、所有指定范围窗长内的相对正负极值、极差和 Dickman 形状。先写清楚相对起点的增量与原函数绝对正负的区别。[绝对长段](../assets/TRIANGLE-LONG-RUNS.md)调用不同输入。文献对照要区分[平均哥德巴赫误差的大值](https://www.numdam.org/item/10.5802/jtnb.940.pdf#page=4)、固定窗分布和这里的增长窗口极值。

### 补充推导　同一个典型窗口能同时处理所有短跨度位置集

记 $F(m)$ 为有序素数分拆数除以 $\int_2^{m-2}dt/(\log t\log(m-t))$。令 $n$ 按[增量过程稿第 2、4 节](../assets/GOLDBACH-INCREMENT-PROCESS.md)从合格的长区间 $J\subseteq(X/2,X]$ 均匀抽取，$h=h(X)\to\infty$，$h\le(\log X)^A$，$A$ 固定。沿用该文 $y=a\sqrt{\log X}$、$Q=\prod_{p\le y}p$ 和起点近似。这里的结论对每个这样的窗长序列成立。

令 $z=\tfrac12\log h$、$W=\prod_{p\le z}p$、$f_p=(p-1)/(p-2)$，置

$$
g^{[z]}(m)=2C_2\,\mathbf1_{2\mid m}
              \prod_{\substack{2<p\le z\\p\mid m}}f_p .
$$

对任意含 0 的偶数位置集 $I\subseteq[0,h/2]$ 及任意正数 $c_i$，定义

$$
\mathcal M(n,h;I,c)=\max_{0\le j\le h-\max I}\min_{i\in I} F(n+j+i)/c_i,\qquad
 \mathcal P_z(I,c)=\max_{b\bmod W}\min_{i\in I}g^{[z]}(b+i)/c_i .
$$

则在原近似成立的前提下，

$$
\boxed{\displaystyle
 \sup_{I,c}\left|\frac{\mathcal M(n,h;I,c)}{\mathcal P_z(I,c)}-1\right|
       \ \longrightarrow\ 0\quad\text{依概率}.}
$$

位置数可以随窗长增长。这是从真实分拆到一个有限极值问题的统一归约，一般位置集仍要计算或估计右端。

**证明。** 在模 $Q$ 均匀起点下，固定一个位移 $j$，记

$$
S_j=\sum_{\substack{z<p\le y\\p\mid n+j}}\log f_p,\qquad v=z\log z.
$$

中国剩余定理给出

$$
\log\mathbb E e^{v S_j}
 =\sum_{z<p\le y}\log(1+(f_p^v-1)/p)=o(z).
$$

对 $z<p\le2z$，$f_p^v=O(z)$，每项有界，素数个数 $O(z/\log z)$。对 $p>2z$，余和为 $O(v z^{0.51}\sum_{m>2z}m^{-2})=o(z)$。故

$$
\Pr\{\max_{0\le j\le h}S_j>3/\log z\}
 \le(h+1)\exp(-3z+o(z))=o(1).
$$

这是对整段一次性估计。换回真实起点只付 $O(Q/|J|)=o(1)$。原稿中 $F$ 到 $g_Q$ 的整窗误差依概率为 $o(1)$，且 $g_Q$ 与 $g^{[y]}$ 仅差一个 $1+O(1/y)$ 的乘法因子。偶数处 $g^{[z]}\ge2C_2$，故在全部偶位置上有一致相对误差 $o(1)$。奇数处 $F$ 一致为 $o(1)$。

因 $W=h^{1/2+o(1)}$，每个允许的位移区间都覆盖模 $W$ 的全部余数。取偶数起点时所有候选值的相对误差界都保留到取最小和最大之后。奇数起点给出的最小值至多为 $o(1)/\max_i c_i$，而 $\mathcal P_z\ge2C_2/\max_i c_i$。由此对所有 $I,c$ 同时成立，无需对位置集的数目作并集估计。

### 两点等权时的显式修正

对 $I=\{0,k\}$、$2\le k\le h/2$ 为偶数，取两个权都为 1。写

$$
\Delta_z(k)=
 \min_{\varepsilon_p\in\{-1,1\}}
 \left|\sum_{\substack{2<p\le z\\p\nmid k}}\varepsilon_p\log f_p\right|,
 \qquad
 \mathfrak S(k)=2C_2\prod_{\substack{p>2\\p\mid k}}f_p .
$$

若求和为空取零。每个整除 $k$ 的小素数都可同时命中两点。其余小素数可以任意指派给其中一点，漏掉它不会提高最优值。所有指派可由中国剩余定理同时实现。两个正数的最小值等于几何平均乘以其对数差绝对值的负一半的指数，故

$$
\mathcal P_z(\{0,k\},1)=
 \sqrt{\left(2C_2\prod_{2<p\le z}f_p\right)
       \left(2C_2\prod_{2<p\le z,\,p\mid k}f_p\right)}
             \exp(-\Delta_z(k)/2).
$$

大于 $z$ 且整除 $k$ 的素数至多 $\log h/\log z$ 个，省略的对数贡献为 $O(1/\log z)$。由 [Mertens 乘积估计](https://arxiv.org/pdf/1002.0442#page=11)得到同时对上述全部偶间距成立的公式

$$
\mathcal M(n,h;\{0,k\},1)
 =(1+o_{\mathbb P}(1))\sqrt{e^\gamma\mathfrak S(k)\log\log h}
       \exp(-\Delta_z(k)/2).
$$

固定 $k$ 时，未分配的对数权趋零且总和发散，逐次把下一项交给累计量较小的一端，就使两端之差趋零，恢复[原来的固定间距公式](../assets/COINCIDENT-GOLDBACH-PEAKS.md)。若改取 $k=W/3$，对充分大的 $h$ 它是允许的偶间距。只有素数 3 不能同时命中，$\Delta_z(k)=\log 2$，修正因子为 $1/\sqrt2$。这就给出固定间距公式不能直接一致外推的明确例子。

**适用边界。** 此处允许移动的是分拆数同时大值的间距。关于三角和本身的绝对符号或更长的窗长，不能直接继承这条推导。主稿应把真实算术到周期模型的误差证明完整写出，并逐项说明和已有固定窗工作重合的范围。

<a id="p10"></a>

## 10　周期狄利克雷级数的系数域与实零点

[本地零点稿](../assets/PAIR-ZEROS.md)对有理周期表给出同奇偶正整数零点的因子数锐界、共同核维数、任意指定和最小周期。与[已有预印本的 $N-1$ 界及 Mellin 方法](https://hexagonmath.org/pdf/2611.00615v1#page=9)比较时，突出任意指定和全部解空间。另有[支撑限制](../assets/PAIR-SUPPORT.md)可作应用。以下补充讨论单个级数的实零点。

### 补充推导　单个实系数级数的零点计重

给定周期 $N$，$f$ 为非零实周期表，奇偶性为 $\delta\in\{0,1\}$。设

$$
m_0=\lfloor N/2\rfloor+1,\qquad m_1=\lfloor(N-1)/2\rfloor .
$$

这些是偶表和奇表的维数。对偶表取 $s>1$，奇表可取 $s>0$。在相应区间内，单个 $L_s(f)=\sum_{n\ge1}f(n)n^{-s}$ 的实零点按重数至多 $m_\delta-1$ 个。任意指定总重数不超过该界的实零点及其重数都能恰好实现，允许表的周期为 $N$ 的因子。奇表只在 $m_1>0$ 时讨论。

**第一步，控制核的变号。** 写 $A=N/2$，

$$
H(t)=e^{At}\sum_{j=1}^N f(j)e^{-jt},\qquad
 \Gamma(s)L_s(f)=\int_0^\infty t^{s-1}\frac{H(t)}{2\sinh(At)}\,dt .
$$

在 $s>1$ 由绝对收敛和几何级数得到。奇表部分和有界，右侧的核在零点附近有界，两侧都延拓到 $\Re s>0$，与该半平面内自然顺序的级数一致。

奇表的 $H$ 是 $\sinh(\lambda t)$ 的线性组合，$\lambda=A-j>0$，每个 $1\le j<A$ 对应一项。偶表的 $H$ 由 $e^{-At}$ 和 $\cosh(\lambda t)$ 组成，后一组取 $1\le j\le A$，包含可能的常数项。任取其中 $b$ 个不同基函数，非零线性组合在 $t>0$ 至多有 $b-1$ 个不同零点。

为证最后一句，先看纯双曲正弦或纯双曲余弦。对递增的正 $t$ 和递增的参数 $\lambda$，幂级数截断后按 Cauchy–Binet 展开评价行列式。每一项是两个广义范德蒙德行列式乘以正数，均非负，取最前 $b$ 个幂时严格正。余弦在 $\lambda=0$ 时由首列展开即可。这里正节点上递增幂的行列式为正，可由交替多项式公式分解为普通范德蒙德和非负系数的 Schur 多项式。令截断阶数趋于无穷即可。

若包含指数列，先乘以 $e^{At}$ 再求导，指数列变成零，其余列除去共同的 $e^{At}$ 后为

$$
A\cosh(\lambda t)+\lambda\sinh(\lambda t)
 =A+\sum_{j\ge1}\lambda^{2j}
   \left(\frac{At^{2j}}{(2j)!}+\frac{t^{2j-1}}{(2j-1)!}\right).
$$

按 $j$ 递增，各括号的幂次区间互不重叠、严格递增。用多线性展开后同一行列式证明仍成立。Rolle 定理把导数的上界传回原组合。若只有指数列则直接成立。

**第二步，变号控制重数。** 设 $K(t)=H(t)/(2\sinh(At))$ 有 $a$ 个变号点。若 $a=0$，积分不为零。若 $t_0$ 是一个变号点，将 Mellin 变换乘 $t_0^{-s}$ 后求导，相当于把核乘以 $\log(t/t_0)$，恰好少一个变号点。区间内部的任意有限次求导都由端点可积性保证。由归纳及计重的 Rolle 定理，原变换至多有 $a$ 个实零点，计入重数。$\Gamma(s)$ 没有贡献零点。该论证对任意 $b$ 个基函数组成的子系都适用。

指定总重数 $r<m_\delta$，任取 $r+1$ 个基函数，对所需的值和导数列 $r$ 条实齐次方程。有非零解，计重上界保证不多一个零点或一重。由任意 $r$ 列构成的方阵也必可逆，故全部解空间维数是 $m_\delta-r$。

### 分圆域的另一端点

只指定不同的同奇偶正整数阶，令 $K^+=\mathbb Q(\zeta_N+\zeta_N^{-1})$。余切求值公式说明，在每个指定阶，将所有基函数的值除以同一个非零常数后，都落在 $K^+$。具体地，对 $j$ 与 $N-j$ 配对后使用 $\pi\cot(\pi x)$ 的 $s-1$ 阶导数，除以 $(\pi i)^s$ 后值在 $\mathbb Q(\zeta_N)$。偶阶取实部所在的固定域，奇阶再统一除以 $\zeta_N-\zeta_N^{-1}$。偶表的零余数列来自 $N^{-s}\zeta(s)$，也满足结论。$N\le2$ 时没有非零奇表。

因此对 $K^+$ 系数表，任意 $r<m_\delta$ 个这样的阶都能用 $r+1$ 列精确实现，锐界是 $m_\delta-1$。还可要求最小周期为 $N$。先在这 $r+1$ 列中包含余数 1 所在的轨道，得到 $f(1)\ne0$ 的解。取它在解空间中的一个有界小邻域，使 $|f(1)|$ 有正下界，于是所有充分大的阶都一致非零。其余有限多个不希望消失的匹配阶靠连续性保持非零。任一真因子周期 $D$ 的解空间维数为 $\max(0,m_\delta(D)-r)$，严格小于 $m_\delta(N)-r$。有限个这样的真子空间不能覆盖该邻域，而解空间有 $K^+$ 基，故可在其中取到所需的 $K^+$ 点。

**能直接展示差异的例子。** $N=5$ 时有理奇表没有奇数阶零点。取奇表 $f(1)=1,f(2)=-(2+\sqrt5)$，其余由奇性给定。因 $\cot(\pi/5)/\cot(2\pi/5)=2+\sqrt5$，一阶恰好消失。此时 $m_1=2$，故单个级数在整个正实轴上没有别的零点。

**复核重点。** 先独立核对上述全正性与端点处理，再把有理表的导子分解和实分圆域的插值结果作对照。后续最值得研究的是中间系数域怎样影响共同核维数。不要把任意实零点插值写成有理表结论，也不要扩张为反奇偶阶无理性。与 [Okada 独立性及其数域推广](https://arxiv.org/pdf/2212.00366#page=6)比较时需要精确说明域的交。

此处的推导未逐项复验全部依赖，第 4 项只核对论证和上游定理陈述。
