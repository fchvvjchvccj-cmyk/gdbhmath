# 从 OpenAI 数学库到数位筛、奇偶筛、恢复与配对

整理　**Le Cao**　·　[首页](../../README.md) · [总索引](../README.md) · [F01　跨专题方法](../five-research/F.md)

2026-12-27 · 可复用程序 · [核验记录](../worklog/2026-12-27-openai-four-lines.md) · [项目数学资产](../MATH-ASSET-ATLAS.md)

对照 [openai/math 的固定提交](https://github.com/openai/math/tree/0364b3e06d1c3b91010358658966a9ae79491f15) 和[目录](https://github.com/openai/math/blob/0364b3e06d1c3b91010358658966a9ae79491f15/overview.tex)。按目录检索 382 组的题目、摘要和论文路径，对候选再读原始 TeX 或形式化范围。以下各节分别说明用到原文哪个结论。新推导是纸面证明，脚本只做有限核验。未重编 OpenAI 的 Lean 库，不作全球首创判断。

| 本地问题 | 可借用的资产 | 这里新增的用途 |
| --- | --- | --- |
| [C0020](../conjectures/C0020.md) 的单个偶数偏差 | [021 的停止规则](https://github.com/openai/math/blob/0364b3e06d1c3b91010358658966a9ae79491f15/preprints/A-quadratic-bound-for-Jacobsthals-function-September-25-2026/build/sections/introduction.tex#L183-L255) | 给每个首次停止的位置保留正、负两笔账，精确找出原估计丢失的项 |
| [数位筛](DIGITAL-SIEVE.md)只检验低次非负多项式 | [127 的噪声敏感度](https://github.com/openai/math/blob/0364b3e06d1c3b91010358658966a9ae79491f15/preprints/Average-Sensitivity-of-Polynomial-Threshold-Functions-September-25-2026/build/sections/06-consequences.tex#L16-L67) | 对低次多项式的符号使用同一随机翻转。对具有余量的阈值去掉翻转 |
| [线性恢复](OPTIMAL-LINEAR-RECOVERY.md)与[标签判定](OPTIMAL-QUANTILES.md) | [380 的有理线性规划](https://github.com/openai/math/blob/0364b3e06d1c3b91010358658966a9ae79491f15/lean/docs/380.md)和 [119 的信息收缩](https://github.com/openai/math/blob/0364b3e06d1c3b91010358658966a9ae79491f15/lean/docs/119.md) | 把冲突证书压到两侧合计 $m+2$ 个顶点。另给标签刷新后的成功率界 |
| [不同目标的素数配对](DISJOINT-PRIME-PAIRS.md) | [113 的完美匹配计数与熵](https://github.com/openai/math/blob/0364b3e06d1c3b91010358658966a9ae79491f15/lean/docs/113.md) | 用顶点势验证配额由端点自动确定，允许候选很少，给出非二部图整族的计数下界 |

### 1.1　逐行精确展开

[第 021 组](https://github.com/openai/math/blob/0364b3e06d1c3b91010358658966a9ae79491f15/lean/docs/021.md)研究每个素数排除一个余类的区间覆盖。[原稿的幸存者定理](https://github.com/openai/math/blob/0364b3e06d1c3b91010358658966a9ae79491f15/preprints/A-quadratic-bound-for-Jacobsthals-function-September-25-2026/build/sections/introduction.tex#L130-L157)在长度 $\lfloor z^2/\log^2 z\rfloor$ 上保留 $\gg z^2\log\log z/\log^4z$ 个幸存者。这里先限制 $p$ 是素数，又要筛 $N-p$，不能套该定理。借用的是沿降序素数树按停止位置分账的做法。本地[筛前推导 §2](../research-quantum/C0019-BEFORE.md)已经识别首次失败的符号，以下进一步保留其重数及在两侧估计中的实际贡献。

沿用 [C0020 的定义](../conjectures/C0020.md)。固定充分大偶数 $N$，$p$ 遍历中央区间的素数，$q=N-p$，$D=\sqrt N\exp(-\sqrt{\log N})$，$W(q)=\sum_{d\mid q}\xi_d$，$V(q)=\sum_{d\mid q}b_d$。记

$$
H(q)=\mathbf1_{P^-(q)^3\ge D}.
$$

对奇数 $j\ge3$，令 $m_j(q)$ 计数递减的不同奇素因子 $r_1>\cdots>r_j=P^-(q)$，每个 $r_i\le N^{1/5}$，满足

$$
r_1\cdots r_{i-1}r_i^3<D\quad(i<j,\ i\text{ 奇}),\qquad
r_1\cdots r_{j-1}r_j^3\ge D .
$$

有精确恒等式

$$
W(q)=H(q)+M(q),\qquad M(q)=\sum_{j\ge3,\ j\ {\rm odd}}m_j(q). \tag{1}
$$

把完整容斥中被删的子集按首个失败前缀归类。该前缀有奇数项，贡献负号。尚有更小的可选素因子时，所有续接项之和为零。没有时贡献恰为 $-1$。因此从完整容斥变为截断容斥，每个以最小素因子结尾的首次失败前缀恰加一。完整容斥与长度一的贡献合起来正是 $H$，因为 $D^{1/3}<N^{1/5}$。本式对含平方的 $q$ 也成立。

### 1.2　同一个 $T$ 的两个精确表达式

以下大写计数都在同一张真素数表上求和。写 $A=\sum\mu(q)^2V(q)$、$B=\sum W(q)$，$G$ 计 $q$ 是素数的行。定义

$$
\begin{aligned}
P&=\sum_{\mu(q)=1}H(q),&
O&=\sum_{\mu(q)=-1,\ q\ \text{合数}}H(q),\\
M_\pm&=\sum_{\mu(q)=\pm1}M(q),&
Z&=\sum_{\mu(q)=0}W(q),\\
\Delta&=14\sum_{\mu(q)=-1}(\mathbf1_{q\ \mathrm{prime}}-V(q)).
\end{aligned}
$$

则有

$$
\begin{aligned}
10T &=7A-3B-14G+6P+6M_++3Z+\Delta,\\
10T &=7A+3B-20G-6O-6M_--3Z+\Delta. \tag{2}
\end{aligned}
$$

证明只需把 $\sum\mu W$ 分别写成 $-B+2(P+M_+)+Z$ 和 $B-2(G+O+M_-)-Z$，以及 $7\sum\mu V=7A-14G+\Delta$。两式的误差是同一项。$Z$ 是全表的带权平方因子量，不能用粗数中含平方的行数替代。

对照[降低辅助筛限的上下界](../research-quantum/C0019-BALANCE.md)，原来只保留 $P^-(q)>N^{1/6}$ 的贡献。在单个目标上，若没有中央素数对，第一式仍须满足

$$
T\ge (0.2-o(1))U+0.6(P+M_+)+0.3Z .
$$

这里 $U=\mathfrak S(N)N/(3\log^2 N)$。用了[筛前推导 §3–4](../research-quantum/C0019-BEFORE.md)的 $A=(2+o(1))U,\ B\le(4+o(1))U,\ \Delta=o(U)$，最后一项由负号行截断误差和 $\log q/\log N=1+O(1/\log N)$ 得到。反向控制 $T$ 时要保留 $M_-$。两种用法都允许用任何可识别的非负子计数代替相应的 $M_\pm$。计算 $M_\pm$ 仍需补数因子信息，式 (2) 不会从无符号边际计数中恢复它。

### 1.3　正、负两笔账在主尺度上都能出现

下面给出两个非零贡献的量级，不假定它们逐个偶数都达到该量级。对 $\mu\ne0$ 的行用 $x_i=\log r_i/\log q$ 表示素因子份额。取 $I=[.1001,.1666]$，只选下表的三种情形。

| 素因子总数 | 落入 $I$ 的数目 | 其余份额 | 对 $(M_+,M_-)$ 的逐行贡献 |
| --- | --- | --- | --- |
| 4 | 3 | 全部 $>1/6$ | $(1,0)$ |
| 5 | 3 | 全部 $>1/6$ | $(0,1)$ |
| 5 | 4 | 全部 $>1/6$ | $(0,3)$ |

充分大时 $q^{.1666}<D^{1/3}<q^{1/6}$，起效范围可能极大。落在 $I$ 的 $h$ 个素因子才可占首位。任取其中三个，第三个位置均失败，因为 $5\cdot.1001>.5$。以最小者结尾共有 $\binom{h-1}2$ 种。长于三的前缀不再出现。特别是最后一行按三次计，不可只数一次。

在[项目零点输入与移动表估计](../research-quantum/C0019-RARE.md)下，对每个固定 $\theta>1/3$，$[X,2X)$ 中除 $O_\theta(X^\theta)$ 个偶数外有

$$
M_+>.036U,\qquad M_->.0508U. \tag{3}
$$

**转移细节。** 这些条件均是 $q$ 自身的固定分片，移动的只有中央窗口。先取每种情形的 $0,1$ 权 $u(q)$，在所引 §2 的进出函数中去掉五次方根条件。每个 $q$ 至多进出各一次，原分组和卷积界不变。模型主项按该文 §3–4 计算。这里最多五个因子，支撑下界改取 $c=.1001$。重复因子和非单位类损失由 $X^{4/5}$ 改为 $O(X^{1-c}\log^{O(1)}X)$。边界小盒按[区间转移 §1](../research-quantum/C0019-TRANSFER.md)对五个有序变量处理，盒数是固定对数幂，边界损失为 $O(X\log^{O(1)-H_0}X+X^{1-c}\log^{O(1)}X)$，可先取 $H_0$ 足够大。内部盒取一个素数和其余因子的积作两列，第二列重数至多 $4!$，两列长度尺度都 $\gg X^c$。该文所用乘性大筛的两项逆平方根均有固定幂节省，且 $Q/\sqrt X\le X^{-1/6}$。小导子用首列的 Siegel–Walfisz 估计。于是同样可用固定因子层的单纯形主项。只取有限多个权，合并例外不改变指数。这里没有把原来的四层声明直接当成五层声明。

**积分和数值。** 令 $\ell=\log(.1666/.1001)$，$x_i$ 独立且在 $I$ 上按 $dx/(\ell x)$ 分布，$s_h=1-\sum_{i\le h}x_i$。积分中的期望只是书写乘积测度的方式。将其余一项或两项积分，三行对 $U$ 的系数依次为

$$
\frac{\ell^3}{6}\mathbb E\frac1{s_3},\qquad
\frac{\ell^3}{6}\mathbb E\frac{\log(6s_3-1)}{s_3},\qquad
\frac{3\ell^4}{24}\mathbb E\frac1{s_4}.
$$

第二项用 $\int_{1/6}^{s/2}dy/[y(s-y)]=\log(6s-1)/s$，已处理两项的交换。其余各项中的阶乘处理落入 $I$ 的因子排序。

有 $.509<\ell<.51$ 和 $.13<\mathbb E x_i=.0665/\ell<.131$。在 $[.5,.7]$ 上 $\log(6s-1)\ge s(1.38+1.3(s-.5))$，两边之差为凹函数，检查端点即可。对倒数用 Jensen 不等式。第一项严格超过 $.509^3/(6\cdot.61)>.036$，后两项之和严格超过 $.509^3\cdot1.5191/6+.509^4/(8\cdot.48)>.0508$。于是得到 (3)。

**核对量级。** 另取三因子行，所有份额 $>1/6$，则 $H=1$。同一转移给其相对主项 $\int_{1/6}^{1/3}\log((1-2x)/x)\,dx/[x(1-x)]>.6836$。脚本按递减函数的两万段右端和核验。取 $G=(1+o(1))U$，式 (2) 第二行给出 $T/U\le .6(1-.6836-.0508)+o(1)=.15936+o(1)$。同仓[直接估计](../research-quantum/C0019-BALANCE.md)在相同零点前提下已经给出更强的几乎处处界。此处的用途是定位可逐行复核的损失。**式 (3) 不能用于剩下的孤立目标。**

[第 007 组原定理](https://github.com/openai/math/blob/0364b3e06d1c3b91010358658966a9ae79491f15/preprints/Ordinary-two-point-correlations-of-multiplicative-functions-September-24-2026/build/introduction.tex#L20-L31)只处理固定正斜率，常数依赖系数。把 $n+h$ 换成 $N-n$ 既反向又改变截距，且 C0020 还保留素数限制和随 $N$ 变化的权。该定理没有给出所需的逐偶数估计。

对最新的仿射和也有一个快速检验。设 $a,b>0$，$g=(a,b)$，固定一组解 $au_0+bv_0=N$。其余解写成 $u=u_0+(b/g)t,\ v=v_0-(a/g)t$。再取任意非退化等差子列 $t=c+kt'$，两斜率之积始终为 $-abk^2/g^2<0$。故分同余类、翻转区间都不能使第 007 组的正斜率假设成立。即便消掉这一障碍，还要核对权、长度和常数的一致性。

## 2　从低次多项式的平方到阈值判断

本节使用[数位筛式 (1)](DIGITAL-SIEVE.md)和[第 127 组的噪声推论](https://github.com/openai/math/blob/0364b3e06d1c3b91010358658966a9ae79491f15/preprints/Average-Sensitivity-of-Polynomial-Threshold-Functions-September-25-2026/build/sections/06-consequences.tex#L16-L67)。[原文的 Lean 范围](https://github.com/openai/math/blob/0364b3e06d1c3b91010358658966a9ae79491f15/lean/docs/127.md)列出的是平均敏感度主定理。以下两次使用同一组掩码的推论由本项目推导。

### 2.1　一个可换筛余集的定理

在 $n$ 位均匀立方体上，令 $g\ge0$。固定 $c,C,\gamma>0,k\ge0$。设 $g\le C n^k$，且对每个实次数不超过 $D=\lfloor\gamma n\rfloor$ 的 $P$，

$$
c\,\mathbb E P^2\le\mathbb E gP^2\le C\,\mathbb E P^2 . \tag{4}
$$

对本地一次式筛取 $g=1_{\mathcal G_R(z)}/V(z)$，$\gamma$ 取原允许次数比例的一半即可。因 $V(z)\gg_k(\log N)^{-k}$，上面的增长条件成立。全节用 $\mathbb E$ 表示均匀平均，$g$ 不必归一化成概率。

令 $f=1_{\{p(x)\ge0\}}$，其中 $p$ 是实次数 $\le d$ 的多项式，$\alpha=\mathbb E f$。取 $\eta=A\log n/n$，其中 $A>(k+2)/(4\gamma)$ 固定。一次抽取各位独立以概率 $\eta$ 翻转的掩码 $a$，**全表共用这个掩码**。若 $d=o(\sqrt{n/\log n})$，则以趋于一的概率，

$$
c\alpha-o(1)\ \le\ F(a):=\mathbb E_x g(x) f(x\oplus a)\ \le\ C\alpha+o(1) . \tag{5}
$$

同时可取掩码重量 $\le\lceil2A\log n\rceil$。概率是对指定的 $f$ 而言，各界一致于其系数。这里没有断言一次抽样对全部 $f$ 都成功，也没有断言 $a=0$ 成功。$\alpha$ 下降时先看加性误差。

**证明。** 写 $\rho=1-2\eta$，$T_\rho$ 为独立翻转算子，$\tau=\Pr_{x,a}(f(x)\ne f(x\oplus a))$。第 127 组给出 $\tau\le8\sqrt2\,d\sqrt\eta$。以下论证对只满足 $\tau=o(1)$ 的布尔函数同样成立。

取 $h=T_\rho f$，以 $P$ 表示 $h$ 的 Walsh 次数 $\le D$ 的投影。因每个 $j$ 次分量乘 $\rho^j$，有

$$
\|h-P\|_{L^2(g)}\le\sqrt C n^{k/2}\rho^{D+1}=o(1),\qquad
 \alpha-\tau-\rho^{2D+2}\le\mathbb E P^2\le\alpha .
$$

第二式用 $2\mathbb E f(f-h)=\tau$ 和 $\mathbb E h^2=\alpha-\tau+\mathbb E(f-h)^2$ 得到。用 (4) 可夹住 $\mathbb E gh^2$。另有

$$
\|T_\rho g\|_2\le C+o(1).
$$

事实上对 $\|Q\|_2=1$ 的低次 $Q$，$|\mathbb E gQ|\le(\mathbb E g)^{1/2}(\mathbb E gQ^2)^{1/2}\le C$。高次部分范数至多 $\rho^{D+1}\|g\|_2\le C n^{k/2}\rho^{D+1}$。

**两个掩码的共同终点。** 令 $b$ 为 $a$ 的独立副本。比较 $f(x\oplus a)$ 和 $f(x\oplus b)$ 时，同时经过 $f(x\oplus a\oplus b)$。两段代价相同。第一段先以 $a$ 平滑 $g$，再独立用 $b$ 翻转。设 $r(y)=\Pr_b(f(y)\ne f(y\oplus b))$，则

$$
\begin{aligned}
2\mathbb E gh(1-h)
 &=\mathbb E_{x,a,b}g(x)|f(x\oplus a)-f(x\oplus b)|\\
 &\le 2\mathbb E_y (T_\rho g)(y)r(y)
 \le 2(C+o(1))\sqrt{\tau}.
\end{aligned} \tag{6}
$$

最后用了 $0\le r\le1$。这个次序避免直接乘上 $n^k$。于是 $\mathbb E_a F(a)=\mathbb E gh=\mathbb E gh^2+o(1)$，而 $\mathbb E_a|F(a)-\mathbb E_b F(b)|$ 也由 (6) 的左端控制。用 Markov 不等式及掩码重量的方差界即得 (5)。

### 2.2　什么时候能返回未经翻转的原题

设 $t=\lceil2A\log n\rceil$。若有上述次数范围内的阈值 $f_-$，对所有 $|a|\le t$ 都满足 $f_-(x\oplus a)\le f(x)$，则 (5) 给出 $\mathbb E gf\ge c\mathbb E f_- -o(1)$。同理可用外包阈值 $f_+$ 得到上界。只需存在一个满足重量界的好掩码，结论中已没有随机量。

**例子。** 记汉明重量为 $|x|$。接受 $|x|\ge b$ 时，内外阈值分别用 $b+t,b-t$。均匀二项分布的最大点质量为 $O(n^{-1/2})$，故损失为 $O(t/\sqrt n)$。特别地，按本地两式参数，充分大时至少 $(c/2-o(1))NV(z)$ 个合格输入有至少一半数位为 1，同一下界也适用于至少一半数位为 0。这里 $c$ 是式 (4) 的下界常数。可把 $|x|$ 换成到任意指定字串的汉明距离。

对 $p(x)=\sum_S a_S\chi_S(x)$，按降序取 $b_i=\sum_{S\ni i}|a_S|$ 中最大的 $t$ 个之和并乘 2，记为 $R_t$。最多翻转 $t$ 位改变 $p$ 的绝对量至多 $R_t$。因此 $p\ge R_t$ 与 $p\ge -R_t$ 给出内外阈值。若 $\Pr(|p|\le R_t)=o(1)$，(5) 的两侧也适用于原始 $f$。这一步明确使用了余量条件。

### 3.1　反例两侧合计只需 $m+2$ 个顶点

[第 380 组](https://github.com/openai/math/blob/0364b3e06d1c3b91010358658966a9ae79491f15/lean/docs/380.md)给有理线性规划的强多项式算术复杂度结论。对现有区间插值器，若有 $s$ 个显式给出的凸片、$k$ 个标量目标，逐对调用至多 $ks^2$ 次规划。各规划都可改写为有理线性规划。该复杂度说明不会减少必须枚举的隐式凸片数，也没有改变现有单纯形实现的最坏运行时间。

**不依赖新 LP 算法的压缩。** 在 [凸片判据](OPTIMAL-LINEAR-RECOVERY.md)中取一个标量目标，左片使用顶点 $(y_i,l_i)$，右片使用 $(z_j,h_j)$，观测是 $m$ 维。给定两组凸组合 $\alpha,\beta$，保留

$$
d=\sum\alpha_i y_i-\sum\beta_jz_j ,
\qquad
v=\sum\alpha_i l_i-\sum\beta_j h_j\quad\text{只许增大或不变}.
$$

当噪声半径 $\varepsilon$、斜率上限 $L$、误差 $\delta$ 固定时，违反 $v\le 2\delta+L(\|d\|-2\varepsilon)_+$ 的见证可压到两边合计至多 $m+2$ 个非零权重。最优见证也能如此压缩，因为代价只通过 $d$ 和 $v$ 进入。两端的共同位置可能移动，适用于全局冲突证书，不能用来强制保留一次给定的观测值。

将正权顶点分别写成列 $(1,0,y_i)$ 与 $(0,1,-z_j)$。若线性相关，取非零核向量，换号使目标增量非负。两块的系数和分别为零，故该向量有负坐标。沿它前进至首个权重为零。归一化和 $d$ 不变，$v$ 不减，正权数至少减一。反复操作即可，实际还可将 $m+2$ 换成这些列的秩。这是对基本可行解支撑界的直接使用。

**界可达。** 左侧取 $0,e_1,\ldots,e_m$，目标均为 1。右侧仅有其重心，目标 0。若要求同观测，则左侧唯一组合为全部等权，必须用满 $m+2$ 个顶点。程序的 `compress` 以有理数直接压缩一组见证。它没有修改其他对话正在使用的求解器。

### 3.2　若标签会被共同刷新

[最优分位数工具](OPTIMAL-QUANTILES.md)用正标签集 $S$ 和非负标签集 $T$ 表示一次输入，$S\subseteq T$。在两端同时独立逐位进行如下操作。以概率 $2\epsilon$ 将该位在两端都改为同一个新公平比特，否则两端均保留。$\epsilon\in[0,1/2]$。区间包含关系仍成立。这是一个额外随机模型，与固定改写预算分开使用。

用独立公平比特 $U$ 选择 $S$ 或 $T$ 作 $X$，刷新后记为 $Y$。要求 **$X$ 的无条件分布为均匀立方体**。定义 $\psi(t)=1-h_2((1+t)/2)$，单位为比特，$I=I(U;X)$。由[第 119 组二元信道定理](https://github.com/openai/math/blob/0364b3e06d1c3b91010358658966a9ae79491f15/preprints/Sharp-binary-information-contraction-on-the-discrete-cube-September-24-2026/build/main.tex#L71-L106)，

$$
I(U;Y)\le \psi\big((1-2\epsilon)\psi^{-1}(I)\big).
$$

故预测所选端点的最小平均对数损失至少为 $1-\psi((1-2\epsilon)\psi^{-1}(I))$。刷新后的最优单组成功率也满足

$$
\Delta_\epsilon\le (1-2\epsilon)\psi^{-1}(I).
$$

确实，递增判定的两端接受率之差至多为两条件分布的全变差，即 $\mathbb E|\mathbb E[2U-1\mid Y]|$。将 $\psi$ 作用后用凸性和公平先验即得。这个成功率界未宣称优于所有二阶矩界。若原判定为 $d$ 次阈值，任一端改变判断才可能丢失原成功，故由第 127 组还得 $\Delta_\epsilon\ge\Delta_0-16\sqrt2\,d\sqrt\epsilon$，前提是该判定原先达到最优。选定一位在 $S$ 恒为 0，在 $T$ 恒为 1，其他位共用独立公平比特，单坐标判定恰好得到 $1-2\epsilon$。偏置的独立标签一般不满足均匀混合条件。

### 4.1　把一类带颜色的匹配精确转成普通匹配

一次选择占用两个不同端点，用颜色记录和值、间距或其他指定类别。要求所有端点恰用一次，每色恰有 $b_c$ 条。可以预先删禁边。若有未使用的端点，可加入恰当个数的有标号虚点，只连原顶点，用专色标记这些虚边。每个原解有同样多的虚点排列。这个扩充可能使下列检验失败。

给每个顶点赋一个有理向量 $a_v$，每条颜色为 $c$ 的边 $uv$ 要求

$$
a_u+a_v=e_c . \tag{7}
$$

若有解，任一完美匹配的配额向量都等于 $\sum_v a_v$。因此在该向量等于指定配额时，普通完美匹配的存在性和计数可原样使用。若不等，指定方案无解。若方程不相容，不能据此判无解。该检验只处理端点冲突。其他独立的禁配条件仍要另外检查。

**求法。** 每个连通分量选一个根，沿树写 $a_v=\pm z+c_v$，其中 $z$ 为该根的未知向量。非树边要么检验常量，要么唯一确定 $2z$。矛盾即失败。自由分量任选 $z=0$。程序 `forced_totals` 返回全部顶点势，直接逐边复核。每个颜色坐标只需线性次图操作。此条件可与另外一条对话按候选数保证存在性的办法并用。两者各有能处理的输入。

**真实素数例。** 只允许端点集合 $\{5,7,11,67,71,73,97,101,103,163\}$。五个和值每个有三对候选，指定各用一次。其中一个解为

| 和值 | 78 | 108 | 168 | 170 | 174 |
| --- | --- | --- | --- | --- | --- |
| 素数对 | $5+73$ | $7+101$ | $71+97$ | $67+103$ | $11+163$ |

程序直接由十个素数生成所有允许边，逐边检查 (7)，穷举得到 6 个完美匹配，每个都满足配额。也可从 $0,4,6,66,96$ 的两元素子集得到顶点值 $1+x_i+x_j$，相邻子集不相交，颜色为漏掉的元素。每个坐标取 $1/2-\mathbf1_{i\in A}$ 即为一组势。

**多一条边就可能失效。** 换成 $\{5,7,11,13,17,19,67,71,73,79\}$，目标 $24,78,84,86,90$。这次共有 16 条边，(7) 不相容。普通匹配 $(5,19),(7,79),(11,73),(13,71),(17,67)$ 的和值为 $24,86,84,84,84$。此时不能把普通完美匹配的数量当作满足配额的数量。

### 4.2　用第 113 组给出有配额限制的指数计数

[第 113 组的第一篇](https://github.com/openai/math/blob/0364b3e06d1c3b91010358658966a9ae79491f15/lean/docs/113.md)给简单图完美匹配的随机相对误差计数算法，可在 (7) 通过且总配额吻合的简单图上原样使用。对虚点补齐的图，除以虚点数的阶乘。此处没有实现该随机算法。下面直接用[第二篇的熵下界](https://github.com/openai/math/blob/0364b3e06d1c3b91010358658966a9ae79491f15/preprints/Entropy-and-Face-Dimension-of-the-Perfect-Matching-Polytope-September-23-2026/build/sections/01-introduction.tex#L13-L43)，无需随机计算。

取 $2s+1$ 个元素，顶点为全部 $s$ 元子集。两个子集不交时连边，颜色是唯一漏掉的元素。这是 Kneser 图 $KG(2s+1,s)$。可取端点值 $\sum_{i\in A}3^i$，规定和值 $\sum_{i\ne c}3^i$。无进位保证这正是上述边集。这里只要求整数端点。取 $2m=\binom{2s+1}s$ 为偶数。式 (7) 由 $a_A(c)=1/2-\mathbf1_{c\in A}$ 满足，每个完美匹配的每色配额固定为

$$
m-\binom{2s}{s-1}=\frac{1}{2(s+1)}\binom{2s}s .
$$

该图 $d=s+1$ 正则，置换底集使其顶点传递。只差一个元素的两顶点有共同邻点，故图连通。说明每条边取 $x_e=1/d$ 满足[完美匹配多面体条件](https://github.com/openai/math/blob/0364b3e06d1c3b91010358658966a9ae79491f15/preprints/Entropy-and-Face-Dimension-of-the-Perfect-Matching-Polytope-September-23-2026/build/sections/02-polytope.tex#L45-L65)即可使用熵界。

为此，取所有非平凡最小边割的较小侧中基数最小者 $A$。它的两个不同自同构像若相交，由
$|\partial B|+|\partial C|\ge|\partial(B\setminus C)|+|\partial(C\setminus B)|$
会得到基数更小的最小割一侧，矛盾。故这些像构成分块，保持 $A$ 的自同构对其中的点传递。设块内度为 $j$，则 $|A|\ge j+1$，且 $d-j\ge1$。于是边割大小 $|A|(d-j)\ge(j+1)(d-j)\ge d$。每个奇割的边权和因此至少为一，每点邻边权和为一。

均匀边际下，原文的 $F=m\log d$ 和 $B=m(d-1)\log(d/(d-1))$。最大熵不超过解数的对数，故

$$
\log \#\{\text{满足配额的匹配}\}
 \ge m\log d-(2m-2)(d-1)\log\frac d{d-1}.
$$

取 $s=6$ 得 1716 个整数端点、13 种和值、每种恰用 66 对。右边大于 84，故有超过 $10^{36}$ 种分配。这个界来自图结构与熵不等式，程序只用有理数核验最后的数值。大例没有断言端点全为素数。
