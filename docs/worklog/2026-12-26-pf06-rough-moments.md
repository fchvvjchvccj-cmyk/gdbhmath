# PF06 的尾列平方核与粗合数平移的均方估计

整理　**Le Cao**　·　[首页](../../README.md) · [总索引](../README.md) · [推导、计算与复核记录](README.md)

*阶段记录。结论以当时的输入、参数和核验范围为限。*

2026-12-26 · [C0014](../conjectures/C0014.md) · [C0016](../conjectures/C0016.md) · [上次检索](2026-12-26-pf06-rough-methods.md) · 五条有限引理 · 复算脚本

两题仍未解决。以下区分已在有限核验的有限引理、引用的外部定理、由其推导的估计和未证明的条件。此次只向两个原会话交接，没有替换研究台报备、向平台提交证明或发布猜想。

### 从现有前缀出发

沿用[原题](https://www.goldbach.tech/problems/triangle-log-saving/?lemma=L-triangle-log-saving-pf06)。写 $L=\log X,F=\log L$，$n$ 为 $(X,2X]$ 内素数的个数，$m=\lfloor n/L\rfloor$，$k_\pm=\lfloor\log_2(nL^{1\pm\delta})\rfloor$，其中 $0<\delta<1$ 固定。读取从素数 2 开始的原始列，先取 `Broad.seeds` 的

$$
r=\lfloor\log_2(bn/(L F^2))\rfloor,\quad H=n/2^r\asymp LF^2,\qquad
t_\pm=k_\pm-r=(2\pm\delta)\log_2 L+2\log_2 F+O(1).
$$

按前 $r$ 列分组，称为父型。其重数 $s_v$ 满足 $\sum s_v^2\le BnH$，中点 $z=\lfloor3X/2\rfloor$ 的配对容量至少 $n/128$。上端取所有同父型的有序非对角对，记集合为 $P$，有 $|P|\ll nH$。

下端只保留 $s_v\le 256 B H$ 的父型。被删行数至多 $n/256$，故保留的容量至少 $n/256$，可参照 Pf06LightRows。设保留的各型左右行数为 $a_v,b_v$。取跨界有序对集合 $E$，第一行在左，第二行在右。每个这样的对再加同父型内任意第三行，三行要求互异，形成集合 $T$。于是

$$
|E|=\sum a_vb_v\ge(\sum\min(a_v,b_v))^2/2^r\gg nH,\qquad
|T|=\sum a_vb_v(s_v-2)\ll nH^2.
$$

上端从未删行。下端的最终容量可以用保留的行给出下界。

### 平方核

参考[正交表的 Rao 界与距离分布](https://wires.onlinelibrary.wiley.com/doi/full/10.1002/wics.70029)和[有限独立下全 1 事件的研究](https://onlinelibrary.wiley.com/doi/10.1002/rsa.20329)。这里直接用原始素数表，不假设它构成正交表。对二行取逐列异或，对三行 $(a,b,c)$ 取两个差位 $(a\oplus b,a\oplus c)$ 作一个字母。字母群分别为 $\mathbb F_2$ 和 $\mathbb F_2^2$，大小 $q=2,4$。以下的 $w$ 为 $t$ 个尾列中有差异的列数。

令 $\mathcal B$ 为一组字符掩码，$M=|\mathcal B|>0$。取

$$
K(x)=M^{-2}\left(\sum_{u\in\mathcal B}(-1)^{u\cdot x}\right)^2.
$$

有 $K(0)=1$，处处非负，整个字母空间上均值 $1/M$。对任意样本集 $S$，把第 $i$ 个样本的差异字记作 $x_i$，

$$
\#\{i:x_i=0\}\le\sum_{i\in S}K(x_i)=
\frac{|S|}M+\frac1{M^2}\sum_{u\in\mathcal B}
\sum_{v\in\mathcal B\setminus\{u\}}\sum_{i\in S}(-1)^{(u+v)\cdot x_i}.
$$

Lean 的 `count_pass`、`sum_kernel`、`split_kernel` 验证了无分母的计数、正交均值与非对角拆分。最后的三重和只要求带符号的总上界，负项可抵消正项。对三行，若掩码在一列上的两个差位系数为 $c_1,c_2$，则原三行的系数为 $(c_1+c_2,c_1,c_2)$，运算在 $\mathbb F_2$ 中进行。

取支撑不超过 $h$ 的球，则

$$
M=\sum_{j=0}^h\binom tj(q-1)^j,\qquad
M^2K(x)=\left(\sum_{j=0}^h[z^j]\,(1+(q-1)z)^{t-w}(1-z)^w\right)^2.
$$

这是逐列相乘的结果。在非零差异列，所有非平凡字符值之和为 $-1$。乘积中的掩码 $u+v$ 至多涉及 $2h$ 列。可对照本地 Krawtchouk 递推。

### 两个上界和一个下界

记 $\mathcal R(S)=M\sum_{i\in S}K(x_i)/|S|$，空集直接跳过。以下三项一起足够。**目前未证明真实素数在所有充分大的尺度满足它们。**

1. **上端二行。** 对 $P$ 取 $q=2,t=t_+$，$h=\lfloor(1/2-\sqrt\delta/8)t\rfloor$。要求 $\mathcal R(P)\ll1$。仅用至多 $(1-\sqrt\delta/4)t$ 个尾列的相关。二元熵记作 $H_2$。由 $\log(1+u)\le u$ 得 $1-H_2(1/2-x)\le4x^2/\log 2$，于是

$$
M\ge 2^{tH_2(1/2-\sqrt\delta/8)-O(\log t)},\qquad
   |P|/M\ll n L^{-1-\delta+(2+\delta)\delta/(16\log 2)+o(1)}=o(m).
$$

   `twice_peak_le_off` 同时处理所有切点。
2. **下端三行。** 对 $T$ 取 $q=4,t=t_-$。先放开前 $f=\lfloor3t/8\rfloor$ 个尾列的全部字符，再在剩下 $u=t-f$ 列取半径 $h=\lfloor u/4\rfloor$ 的球。要求 $\mathcal R(T)\ll1$。前 $f$ 列不相同的三行，核值为零。其余三行直接用后 $u$ 列的归一化球核。此时

$$
f+2h\le 11t/16,\quad M=4^f\sum_{j\le h}\binom uj 3^j,\quad
   \log_2M/t\to 2-\tfrac5{16}\log_2 3=1.504699\ldots>3/2 .
$$

   记最终仍同型的三行数为 $J$。则 $J\ll nH^2/M=o(n/L^{1-2\delta})$，因为 $2-(2-\delta)(3/2)=-1+3\delta/2<-1+2\delta$。若更希望放宽核比上界，可取 $f=\lfloor2t/5\rfloor$，支撑至多 $0.7t$，极限指数为 $2-0.3\log_2 3=1.5245\ldots$。最初不分段的方案取 $h=\lfloor3t/8\rfloor$，支撑至多 $3t/4$。
3. **下端跨界对。** 令 $Z$ 为 $E$ 中最终仍同型的对数。要求某个 $c>0$ 使 $Z\ge c|E|/2^{t_-}$。由此 $Z\gg n/L^{1-\delta}$，用 `edges_sq_le` 得中点容量至少 $Z^2/(Z+J)\gg m$。这里仍要控制完整尾列。只看所有真子集也未必能估计零字下界。偶校验和奇校验的均匀分布在每个真子集上的边缘完全一样，后者却不含零字。这是对一般差异分布的限制，未声称素数实现这种分布。

最后一项可等价写作 $\sum_{u\ne0}\sum_{i\in E}(-1)^{u\cdot x_i}\ge -(1-c)|E|$。与逐列递推相比，这条路线保留一个完整的跨界二行和，另两项不要求逐层估计。父型相同的限制在每个样本中始终存在。

### 实际素数表复算

样本固定 $\delta=1/2$，选便于完整枚举的 $r=\lfloor\log_2(n/L)\rfloor$，不删行。它与上面的理论起点不同，未给存在常数 $b$ 赋值。对四个尺度，程序用模幂读取原始素数列。对上端所有有序非对角父对、下端所有跨界父对与互异第三行逐个计算。独立按最终行型计数，核对核上界和柯西容量下界。表中小数只作显示。

| $X$ | $r,k_-,k_+$ | 二行核比 | 分段三行核比 | $2^{t_-}Z/\lvert E\rvert$ | 单球容量下界 | 分段容量下界 | 中点实际容量 |
| ---: | --- | ---: | ---: | ---: | ---: | ---: | ---: |
| 65536 | 9,14,17 | 0.814804 | 0.915664 | 0.903692 | 18.446 | 57.728 | 398 |
| 131072 | 9,15,18 | 0.893257 | 0.933706 | 0.896499 | 78.081 | 103.209 | 686 |
| 262144 | 10,16,19 | 0.913721 | 0.957028 | 0.914069 | 150.752 | 197.693 | 1251 |
| 524288 | 11,17,20 | 0.908917 | 0.956114 | 0.932332 | 294.803 | 386.191 | 2354 |

表中两个容量下界都使用了实际的 $Z$。分段在这四例提高了该下界，未证明对所有样本都占优。另核对二元和四元的全部 $1\le t\le26,0\le h\le t$ 共 754 组核均值与零点，直接枚举两套小字符空间，并核对 $t\le10$ 的奇偶校验障碍。

### 从外部均方定理接入总量判据

沿用[原题](https://www.goldbach.tech/?lang=zh&lemma=L-goldbach-rough-shift-search)和 [C0016](../conjectures/C0016.md) 的记号。$G(N)$ 为有序真素数对数，$S(N)$ 为带 2 的奇异级数，$Y=S(N)N/\log^2 N$。本地 `HighLocal.small_of_gold` 和 `Prepared.small` 已给出充分大偶数上的充分条件 $G(N)\ge0.97093Y$，且能保持配额最小和正差互异。

Zhou、Zou、Yang、Miao、Yang 在 [Hexagon 预印本第 1.1 定理](https://hexagonmath.org/pdf/2612.01454v1#page=1)中给出狄利克雷广义黎曼假设下的全体整数均方估计。其 [Goldbach19.lean 第 341–358 行](https://github.com/czynb666/goldbach-19-8/blob/af617a84fae60f3c40e6e54e99ffe2a9232678f4/lean/Goldbach19.lean#L341-L358) 有 `CombinedAudit.paper_bounds_of_grh` 的第一部分和更直接的 `CombinedAudit.deviations_of_grh`。见[完全展开的类型](https://github.com/czynb666/goldbach-19-8/blob/af617a84fae60f3c40e6e54e99ffe2a9232678f4/lean/checks/ExplicitEndpoint.lean#L219-L235)。令

$$
R(N)=\sum_{a=1}^{N-1}\Lambda(a)\Lambda(N-a),\quad A(N)=NS(N).
$$

对每个 $\varepsilon>0$，

$$
\sum_{X<N\le2X}|R(N)-A(N)|^2\ll_\varepsilon X^{19/8+\varepsilon}.
$$

外部定理的 $S$ 写为 Ramanujan 级数的实部。在偶数上按各素数展开，$p=2$ 的因子为 2，奇素数不整除 $N$ 时为 $1-1/(p-1)^2$，整除时为 $1+1/(p-1)$。这与本地定义相同，且 $S(N)\ge 2\prod_{p>2}(1-1/(p-1)^2)>1$。最后严格性由全体整数 $j\ge2$ 上 $\prod(1-j^{-2})=1/2$ 和只保留 $j=p-1$ 得到。两套 Lean 定义的转换尚未本地形式化。

一项含有高次素数幂的卷积对，至少一端属于至多 $O(\sqrt N\log N)$ 个可能值，故

$$
R(N)\le G(N)\log^2 N+O(\sqrt N\log^3 N).
$$

参见 RoughShiftMangoldt。充分大时误差至多 $0.009A(N)$。若原题在该偶数上失败，必有 $G(N)<0.97093Y$，故 $A(N)-R(N)\ge0.02007 A(N)> X/50$。因此直接取 `deviations_of_grh` 的高度 $X/50$。或使用本轮 Lean 的 `deviation` 和 `count_exceptions`，其 $G$ 参数须代入 $G(N)\log^2 N$。把每个二进区间的上界作几何求和，得到

$$
\#\{N\le X: N\text{ 偶且原题失败}\}\ll_\varepsilon X^{3/8+\varepsilon}.
$$

**这是引用外部均方估计的纸面推论。** 只引用无表示例外数时无法得到 $0.97093Y$。原题要求所有充分大的偶数，例外数估计仍允许无穷多个例外。外部源码没有作为本项目的受信依赖导入，本地原有的 `high_almost_all` 仍为费用常数 $7.214$、例外数 $O(\sqrt X(\log X+2)^3)$。

### 保留局部素数对下界的推导

以下是把论文第 2、6、7 节用于固定频率的推导，未在外部定理的结论中给出，尚未用 Lean 验证。目标是把上面的例外数估计也用于费用常数 7.214。全区间总量不足以单独推出这一点。

为免与 $Y$ 混淆，记论文的平滑尺度为 $H=4X$，$Q=\lfloor\sqrt H\rfloor$，$e(x)=\exp(2\pi i x)$。取与论文相同的截断函数 $\psi$，在 $[0,1/2]$ 为 1，在 $[1,\infty)$ 为零。记

$$
P(\theta)=\sum_{a\ge1}\Lambda(a)\psi(a/H)e(a\theta),\qquad
V(\theta)=\sum_{a\ge1}\psi(a/H)e(a\theta).
$$

在 $\theta=c/q+\beta$ 的原 Farey 格中定义

$$
M_t(\theta)=\frac{\mu(q)}{\varphi(q)}V(\beta+t/H),\quad
D_t(\theta)=P(\theta+t/H)-M_t(\theta),\quad t\in\mathbb Z\text{ 固定}.
$$

1. 由[命题 6.2](https://hexagonmath.org/pdf/2612.01454v1#page=26)知 $\int|D_0|^4\ll_\varepsilon H^{19/8+\varepsilon}$。若平移后仍在同一格，$D_t(\theta)=D_0(\theta+t/H)$。跨格时，原格中心到平移点的圆距离至少 $1/(2qQ)$，新格中心到原点 $\theta$ 的距离也满足相应下界。由 $|V(\gamma)|\ll H/(1+H\|\gamma\|)$ 及 $1+H\|\gamma\|\le(1+|t|)(1+H\|\gamma+t/H\|)$，两个模型在平移点均为 $O_t(H^{1/2+o(1)})$。所以 $\int|D_t|^4\ll_{t,\varepsilon}H^{19/8+\varepsilon}$，柯西给出同阶的 $\int|D_0D_t|^2$。
2. 对混合项 $M_0D_t$，按 $W\le1+H|\beta|<2W$ 分层。[引理 2.1](https://hexagonmath.org/pdf/2612.01454v1#page=5)中取半径 $(2W+|t|)/H$，把所有分子合计的局部二阶矩控制在 $O_t(qW\log^2 H)$。乘以 $H^{2+o(1)}/(qW)^2$，对 $q,W$ 求和得 $H^{2+o(1)}$。$M_tD_0$ 同理，只多固定因子。
3. 如[第 7.2 节](https://hexagonmath.org/pdf/2612.01454v1#page=27)，将每个模型乘积延拓到整圆。格外令 $\lambda=qQ\|\theta-c/q\|\ge1/2$，因平移只损失固定因子，乘积绝对值为 $O_t(Q^{2+o(1)}/\lambda^2)$。在 $R\le q<2R,\ W\le\lambda<2W$ 上中心间距至少 $1/(4R^2)$，数目 $O(1+WR/Q)$，故格外总误差逐点为 $O_t(Q^{2+o(1)})$。延拓模型乘积的第 $N$ 个系数为截断奇异级数乘 $\sum_{a=1}^{N-1}e(ta/H)$，由于 $N\le H/2$，两端截断函数均为 1。此和绝对值至多 $N$，故论文的奇异级数截尾估计保持有效。
4. 对 $P(\theta)P(\theta+t/H)$ 用 Bessel，得到

$$
\sum_{X<N\le2X}\left|\sum_{a=1}^{N-1}\big(\Lambda(a)\Lambda(N-a)-S(N)\big)e(ta/H)\right|^2
    \ll_{t,\varepsilon} X^{19/8+\varepsilon}.
$$

   这条式子用到论文证明中的四阶矩和局部二阶矩，不能由未扭转的最终结论直接推出。
5. 令 $\gamma=10^{-12}$。在 $a/H$ 坐标取固定间距 $\gamma/4$ 的网格。任意 $[a,b)\subseteq[0,N]$ 内缩到网格后再剔除 $[0,N^{50/309}]$，损失至多 $2\gamma X+o(X)$。对每个可能的网格区间，以两端连续下降到零的梯形函数从内逼近，再用三角多项式一致逼近并减去一致误差，得到逐点下界，圆周积分损失小于 $\gamma/8$。这些区间和频率只有有限多个，与 $X$ 无关。在 $1\le a<N$ 上的离散主项损失至多 $\gamma H/8+o(H)$。逐个下界多项式使用上式，舍弃加权偏差超过 $\gamma X$ 的偶数，再去高次素数幂，除以 $\log^2 N$，总损失小于 $12\gamma N$ 个长度单位。过短或反向区间直接用零。这样可接 `DensePairs` 与 `Prepared.dense`。常数可极大，此法只给渐近界。

## 检索与复核

分别在  和  运行  与 。与原会话各自的 `prepare.json` 对照，两份命题文本逐字一致。

- PF06 的 `gap.statement` 的 SHA-256 为 `f8c659d4842d6918733f17bd1f87c8233bf962474dd9526cd858d64df718d01d`。
- 粗合数平移为 `43d2e847df5b2719ed821d8d7fd52a910b574994e36dd5f3f576a8fb7e0c3279`。
- 用  等命令检索 37 组关键词。原始文件站点部分超时，改从 GitHub 内容接口获取，五个研究台模块的 SHA-256 均与 CLI 清单一致，见 `contents.log`。本次查询没有找到直接导出 `CombinedAudit` 的同名模块。
- [Hgt2WalshSliceMass](https://github.com/CGandGameEngineLearner/goldbach-proofs/blob/main/lean/Conjectures/Erdos/Hgt2WalshSliceMass.lean#L86) 给出二元固定层的 Walsh 平方和与按距离求和的恒等式。取全集大小为层的环境大小，可省去抽子集一步。四元联合支撑须另作展开。`Ogp14SecondUnion14.Chebotarev` 研究特定仿射群商，未给本题增长的素数前缀相关界。
- [FrontierGoldbachExceptional150Conditional](https://github.com/CGandGameEngineLearner/goldbach-proofs/blob/main/lean/Conjectures/EmberEdisonNumberTheory/FrontierGoldbachExceptional150Conditional.lean#L19) 有额外的 Kloosterman 估计前提，经典形式只控制无表示的整数。[SynthLichtman2023TwfGoldbachUpperBound33907](https://github.com/CGandGameEngineLearner/goldbach-proofs/blob/main/lean/Conjectures/Goldbach/SynthLichtman2023TwfGoldbachUpperBound33907.lean) 给有序素数对的上界，方向与本轮所需相反。[单点反射障碍](https://github.com/CGandGameEngineLearner/goldbach-proofs/blob/main/lean/Conjectures/Goldbach/AlpogeWangSingletonReflectionPseudorandomObstruction.lean#L1230) 展示一般权可以保留多种近似读数、同时消去指定反射，说明从这些读数到逐偶数结论还缺算术结构。
- 外部库 [goldbach-19-8](https://github.com/czynb666/goldbach-19-8/tree/af617a84fae60f3c40e6e54e99ffe2a9232678f4) 固定到 原版本。核对了 `Goldbach19.lean`、`checks/ExplicitEndpoint.lean`、`Goldbach19/DampedArc.lean` 和 `lean-toolchain`，见 `sources.log`、`contents.log`。版本为 Lean 4.36.0。它的零点前提只量化本原特征，包含模数为 1 的本原特征。可参考本地 RoughShiftGRH 的零点输入。未在本机重编整个外部库，也未把其发布方的验证结果记作本机验证。

本机用 Lean 4.36.0、Mathlib 原版本 单线程复核新模块。严格编译、内核重放和五条定理公理检查均通过，公理仅见 `propext`、`Classical.choice`、`Quot.sound`。初次编译发现有限和的中间项需显式指定，修正后重跑。日志为 `lean.log`、`replay.log`、`axioms.log`、`sample.log`，另保留 `Audit.lean`。
