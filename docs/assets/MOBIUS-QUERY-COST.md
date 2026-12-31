# 从原始莫比乌斯行估计负质量，稀疏性省下半个对数幂

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-m)　·　[12　稀疏均值与负谱估计](../INDEX.md#t12)

2026-12-16 · [数学资产库](../MATH-ASSETS.md) · [原量子谱篇](../research-quantum/QUANTUM-MOBIUS.md) · 两道题面 · 纸面推导，待独立复核

## 1. 算什么，按什么计费

取偶数 $M$，$L=\log M$，$D=\lfloor M^{1/3}\rfloor$，$R=\lfloor(M-1)/(D+1)\rfloor$。取标签素数集 $S$，令

$$
Q=\prod_{p\in S}p,\quad C_S=\prod_{p\in S}(1-1/p)^{-1},\quad
 \kappa_S=\frac{\varphi(M)}M\prod_{p\in S,\ p\nmid M}(1-2/p).
$$

沿用[逐格质量](MOBIUS-CELL-MASS.md)和[倍长窗](DYADIC-SIGN-WINDOWS.md)中的 $k_s(n),T_s,W(S),E_S,N_S,\mathcal D_2$。每次相干读取 $\mu(d)$ 或 $\Lambda(y)$ 计一次，受控、逆读取也计。允许可逆算术。**不提供** $T_s$、其符号、非零位置清单或按绝对质量的条件抽样。

固定 $A>0$，$Q\le L^A$。任选 $E_S,N_S,\mathcal D_2$ 之一，要求加性误差 $\delta M$，$0<\delta\le1$，失败概率 $\beta\in(0,1/3]$。充分大 $M$ 上，令

$$
b_*=\frac{L^{5/2}}{\delta}\sqrt{C_S\kappa_S}.
$$

两种访问模型分别有以下调用上界

$$
\boxed{\quad
 O_A\!\left(b_*\log^2(2b_*)\log(1/\beta)\right)\ \text{相干读取},
 \qquad
 O_A\!\left(b_*^2\log^2(2b_*)\log(1/\beta)\right)\ \text{经典抽样}.
 \quad} \tag{1}
$$

按第 4 节使用先验上界时为最坏调用预算，量子版还可以自适应估计稀疏度，届时区分期望与最坏预算。

固定标签、固定 $\delta,\beta$ 时对全部充分大偶数，量子上界为 $O(L^{5/2}\log^2 L)$。[原谱篇式 (4)](../research-quantum/QUANTUM-MOBIUS.md)对 $N_S$ 给 $O(L^3\log^2 L\log\log L)$。这里改用按符号拆开的条件均值，节省来自真实算术表的平均绝对贡献与归一化总量之比。这只是两个查询上界的比较。没有证明真实输入的最优门数或量子优势。

## 2. 在原地址上把同一格的抵消先做完

置 $H=1+\lfloor\log_2 R\rfloor$，$i(s)=\lfloor\log_2 s\rfloor$。在 $0\le i<H$ 中均匀选层，再均匀选 $2^i\le s<2^{i+1}$。$s>R$ 或 $(s,Q)>1$ 时标签值置零。给定其余 $s$ 后按[原谱篇第 2 节](../research-quantum/QUANTUM-MOBIUS.md)抽取 $a$，各 $p\in S$ 指数独立且概率为 $(1-1/p)p^{-j}$。$a$ 为允许的光滑数时概率恰为 $1/(C_S a)$。指数超过 $\lfloor\log_p R\rfloor$ 合并为失败支，乘积过大也置零。取 $r=sa$。若 $2\le r\le R$，令 $m_r=\lfloor(M-1)/r\rfloor-D$，均匀抽 $D<d\le D+m_r$。其余情况输出零。

对 $n=rd$，定义

$$
A_s(n)=\sum_{\substack{r'd'=n,\ d'>D\\ r'_S=s}}|\mu(d')|\log r',\qquad
 c_s(n)=
 \begin{cases} k_s(n)/A_s(n)& A_s(n)>0,\\0& A_s(n)=0.\end{cases}
$$

在给定原地址上返回

$$
Z_s=\frac{\Lambda(M-n)}L\frac{\log r}L
         \frac{m_r a\,2^{i(s)}}M\,|\mu(d)|\,c_s(n). \tag{2}
$$

因 $m_r\le M/(sa)$、$|c_s(n)|\le1$，有 $|Z_s|\le1$。关键是同一格所有有效地址现在具有相同符号。求条件平均时 $a,m_r$ 抵消，逐格求和用 $A_s(n)c_s(n)=k_s(n)$ 和 $A_s(n)|c_s(n)|=|k_s(n)|$，得到

$$
\mathbb E(Z_s\mid s)=\frac{2^{i(s)}}{C_S ML^2}T_s,\qquad
 \mathbb E(|Z_s|\mid s)=\frac{2^{i(s)}}{C_S ML^2}W_s . \tag{3}
$$

于是 $\mathcal B=HC_S ML^2$ 满足

$$
E_S=\mathcal B\,\mathbb E_s|\mathbb E(Z_s\mid s)|,\qquad
 N_S=\mathcal B\,\mathbb E_s(-\mathbb E(Z_s\mid s))_+,\qquad
 \mathbb E|Z_s|=W(S)/\mathcal B . \tag{4}
$$

最后一个期望覆盖两层。若把 $|\mu(d)|c_s(n)$ 换回 $\mu(d)$，前两式不变，最后一式分子变为 $W(\varnothing)$。

**如何取得 $c_s(n)$。** 写 $n=sbv$，$v$ 为 $n$ 的全部 $S$ 部分。只读一次 $\mu(b)$，枚举 $e\mid\operatorname{rad}v$ 且 $be>D$。因 $(b,e)=1$，分子用 $\mu(b)\mu(e)\log(sv/e)$，分母用 $|\mu(b)|\log(sv/e)$。若 $\mu(b)=0$ 或全部有效 $sv/e=1$ 或无有效项，分母精确为零，否则至少 $\log2$。因此无需判定极小的非零分子符号，计算有符号比值的加性近似即可。枚举至多 $2^{|S|}\le Q$ 项，付算术门而无须逐项读 $\mu$。$|\mu(d)|$ 可由 $b$ 与 $d$ 的 $S$ 部分直接得到，亦可另读一次。

## 3. 同一预算覆盖倍长窗

外层改为在 $H+1$ 个二进层中均匀选层，再在层内均匀取 $j$。$j\ge2R$ 置零。给定 $j$，在 $1\le s\le j$ 均匀取 $s$。只有 $j<2s$ 且 $s$ 在合法支撑中才运行 (2)。写 $\alpha_j=\log_2(1+1/j)$，返回

$$
Z'_j=[s\le j<2s]\,\frac{j\alpha_j}{3}\,2^{i(j)-i(s)} Z_s.
$$

因 $j\alpha_j\le1/\log 2$ 且有效层号差至多 1，仍有 $|Z'_j|\le1$。注意这里的 $s$ 也在**内层**重抽。由 (3) 得

$$
\mathbb E(Z'_j\mid j)=\frac{2^{i(j)}}{3C_S ML^2}\,
 \alpha_j\sum_{s\le j<2s}T_s .
$$

令 $\mathcal B'=3(H+1)C_S ML^2$。对绝对值先按 (3) 求均值，再用 $\sum_{j=s}^{2s-1}\alpha_j=1$，有

$$
\mathcal D_2=\mathcal B'\,\mathbb E_j(-\mathbb E(Z'_j\mid j))_+,\qquad
 \mathbb E|Z'_j|=W(S)/\mathcal B'. \tag{5}
$$

因此无需逐个生成全部窗口，也没有把 $\sum(-T_s)_+$ 误作窗口内合并后的结果。

## 4. 稀疏度和精度

下文 $B$ 表示 (4) 或 (5) 的归一化总量，$\eta=\delta M/B$。由[逐格主项](MOBIUS-CELL-MASS.md)有

$$
B\asymp C_S ML^3,\qquad
 \nu_0=\mathbb E|Z|=W(S)/B\asymp \kappa_S/(C_S L),\qquad
 \sqrt{\nu_0}/\eta\asymp b_* .
$$

取 $\nu=\min(1,\kappa_S ML^2/B)$，对充分大的 $M$ 有 $\nu\ge\nu_0$。$\lambda=\varphi(M)/M$ 未知时用 $\prod_{p\le L,\ p\mid M}(1-1/p)$ 代替，这个上界可用试除生成，漏掉的因子数至多 $L/\log L$，比值 $1+O(1/\log L)$。常数精度向上舍入也可。套用[多层均值式 (1)](NESTED-SIGN-MEANS.md)得 (1)。这是渐近预算，没有给出何时起可在单份证书上使用首项。

**不依赖渐近起点的量子方案。** $\eta\ge1$ 直接报零。令 $p=\nu_0$，将 $|Z|$ 编成成功概率。用[九次振幅中位数](RARE-AMPLITUDES.md)取偶时钟 $q\asymp C/\sqrt\eta$，得 $\widehat p$。由均方界，

$$
\Pr(|\widehat p-p|>(p+\eta)/2)\ll p\eta/(C^2(p+\eta)^2).
$$

取足够大常数，在概率至少 $11/12$ 下，$\nu=\min(1,2\widehat p+\eta)$ 夹在 $p$ 和 $3p+2\eta$ 之间。使用独立的后续多层估计，条件失败率取 $1/12$，整个过程重复取中位数。无论 $M$ 多大，每轮最坏按 $\nu=1$ 封顶。每轮期望成本则为

$$
O\!\left(\frac{\sqrt{p+\eta}}{\eta}\log^2(2/\eta)\right),
$$

因为 $\mathbb E|\widehat p-p|\ll\sqrt{p\eta}$，再用 Jensen 不等式。该过程不输出确定性证书。精度有限时可预留固定比例的误差和失败概率。

## 5. 成本与范围

* 取 $S=\varnothing$ 得强猜想的绝对和估计。四标签在 $M=4^k$ 时 $C_S=77/32$，$\kappa_S=9/154$。二者的乘积为 $9/64$。这些是上界中的规模参数，不是测得的运行加速比。
* 若题目允许改分组，取 $z=\log L$，$S=\{p\le z:p\nmid M\}$。由 Chebyshev 界 $Q\le L^{O(1)}$。此时 $C_S\kappa_S=\lambda\prod_{p\in S}(1-1/(p-1))\ll1/\log z$，因为每个 $p\le z$ 的因子至多 $1-1/p$。这给另一组目标的预算，不能代替指定四标签。
* [截点篇](DYADIC-REFLECTION-CUTOFF.md)说明固定四标签时，跨尺度亏损允许把下截点提到平方根附近，代价为任意指定的对数精度。它可用于渐近约化。要对某个实际 $M$ 控制误差，仍用原截点或另证带数值常数的截点误差。
* 受控幂按实际次数收费。有限精度酉电路若至多调用 $T$ 个近似模块，每个算子误差控制到 $O(\beta/T)$ 的足够小倍数，逐项替换保证总失败率增量可控。代数标签统一加性误差 $\ll\eta$ 时，由负部和绝对值的 Lipschitz 性另付同阶误差。截到 $[-1,1]$ 后做标志旋转，平方根端点要预留平方精度。均匀制备、几何制备、乘除、对数、旋转和逆运算都要付费。
* 预先制表、相干地址存储或实时生成 $\mu,\Lambda$ 的门成本没有计作免费算术加速。若只有经典样本或没有同标签重抽接口，量子界的前提不成立。一次近似读数无法判定恰好等于门槛的情形。两条逐偶数渐近猜想均未由此证明。
