# 删去少数坐标后，随机差集能否落在指定族中

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-p)　·　[A39　分拆、区分与匹配极值](../five-research/A.md#a39)

[按题型选工具](PARTITION-CUT-GUIDE.md) · [初等链界](PARTITION-CUT-DIFFERENCES.md) · [净覆盖主项](PARTITION-CUT-CHORE-PANEL.md)

## 1　一个对整类分布同时有效的界

给有限集 $U$ 上的非空集合族 $\mathcal A$，写 $n=|U|$，$\rho=2^{-n}|\mathcal A|$，$L=\ln(1/\rho)$。用 $\mathcal D=\bigcup_{A\in\mathcal A}2^A$ 表示它的下闭包。可以直接令 $\mathcal A=\mathcal D$ 来增大密度。下面给出一个从**大集合的数目**到**随机小集合能否被其中一个包含**的转换。

**定理 1。** 给定整数 $r\ge1$，可选一个 $H\subseteq U$，满足

$$
|H|\le 8(r-1)2^{r-1}L .                                      \tag{1}
$$

同一个 $H$ 对下述所有 $w\ge1$ 及分布有效。设 $W\subseteq U\setminus H$ 为随机集合，$|W|\le w$，并且

$$
\Pr(S\subseteq W)\le q^{|S|}\qquad(S\subseteq U\setminus H).
$$

不要求各坐标独立。令

$$
t=1+\left\lceil\log_{4/3}(2^r w/\rho)\right\rceil,\qquad R=8t .
$$

则

$$
\boxed{\ \Pr(W\notin\mathcal D)\le (Rq)^r.\ }                \tag{2}
$$

若 $A$ 在 $\mathcal A$ 中均匀抽取，且对所有 $|S|<r$ 都有 $\Pr(S\subseteq A)\ge 2^{-|S|-1}$，可直接取 $H=\varnothing$。一般情形下，$H$ 只需碰到所有不满足此条件的小集合，结论不变。

这里 $r$ 是可选的误差次数。以 $|\mathcal A|\ge2^n/n^c$ 为例，给定任意常数 $b>0$，删去 $O_{b,c}(\log n)$ 个坐标后，对所有 $q\le n^{-1/3}$ 的小集合分布，未被任何 $A$ 包含的概率都至多 $n^{-b}$，只需取固定整数 $r>3b$ 和 $w=n$。删点以前，即使只遗漏一个坐标，也可能有概率 $q$ 无法包含。

## 2　已知的分散引理和这里需要的常数

称有限随机集 $A$ 的律 $\pi$ 是 $R$-分散的，如果 $\Pr(S\subseteq A)\le R^{-|S|}$ 对所有 $S$ 成立。随机点集含有其支撑族某个成员的门槛已有深入研究。参见 [Frankston、Kahn、Narayanan、Park](https://arxiv.org/abs/1910.13433)，[Mossel、Niles-Weed、Sun、Zadik 的证明](https://arxiv.org/pdf/2209.11347#page=2)，以及 [Lovett 讲义引理 2.13](https://www.ias.edu/sites/default/files/Shachar%20Lovett%20Lecture%20Notes%201.pdf#page=10)中的高成功率版本。**这一门槛的阶属于已有结果。** 为使 (2) 可直接算，下列证明给出一组明确常数。它沿用似然比的二阶矩思想，在每轮噪声给定后逐个选择最短剩余集，用几何平均数控制停止时间。

**引理。** 若 $\pi$ 是 $R$-分散的，支撑族 $\mathcal B$ 中每个集合大小至多 $w$，$w\ge1$，且 $R\ge8t$，$t$ 为正整数，则均匀子集 $Z$ 满足

$$
\Pr(\forall B\in\mathcal B,\ B\not\subseteq Z)\le w(3/4)^t.               \tag{3}
$$

**一轮。** 设支撑族暂时不含空集。按 $\pi$ 取 $A$，独立地以概率 $p=1/(2t)$ 保留每个点得到 $V$，令 $Y=A\cup V$。相对于直接抽取 $V$ 的律，$Y$ 的似然比是

$$
D(Y)=\sum_{B\subseteq Y}\pi(B)p^{-|B|}.
$$

这里及下文含 $\pi(B)$ 的和可只取支撑族成员。因 $Y$ 的律给出权重 $D$，有 $\mathbb E[1/D(Y)]\le1$。

令 $E$ 表示所有满足 $B\subseteq Y$ 的支撑族成员都满足 $|B\setminus V|>|A|/2$。固定 $A$，记 $a=|A|\ge1$。在 $E$ 上只能用 $|B\cap A|>a/2$ 的项。对每个固定 $B$，条件于 $A$，包含于 $Y$ 的概率是 $p^{|B\setminus A|}$。故

$$
\begin{aligned}
 \mathbb E[\mathbf1_E D(Y)\mid A]
 &\le\sum_{|B\cap A|>a/2}\pi(B)p^{-|B\cap A|}\\
 &\le\sum_{j>a/2}\binom aj(pR)^{-j}\le 1/4 .
 \end{aligned}
$$

第二步用分散性并枚举 $A$ 的 $j$ 元子集。最后一步用 $pR\ge4$ 和严格多数的子集至多有 $2^{a-1}$ 个。奇数 $a$ 时 $2^{a-1}4^{-(a+1)/2}=1/4$，偶数时上界更小。由柯西不等式，$\Pr(E)\le\sqrt{\mathbb E[\mathbf1_E D(Y)]\mathbb E[1/D(Y)]}\le1/2$。

**迭代。** 给定 $V$，对每个 $A$ 选一个 $B\subseteq A\cup V$，使 $|B\setminus V|$ 最小，平局固定选择。把 $A$ 映为 $B\setminus V$，新律是此映射下的像。新集合总是 $A$ 的子集，所以**对每个给定的 $V$**，新律仍 $R$-分散。新支撑族里的每个集合都是旧支撑族某个成员去掉 $V$ 后的余集。若出现空集，就已有原支撑族成员落在迄今所有噪声集的并内。

令势函数为 $\Phi(\pi)=\exp(\mathbb E_\pi\ln |A|)$，一旦支撑含空集就置为零并停止。固定 $V$，以 $f(V)$ 记至少缩小一半的概率，概率只对旧律取。新势至多为 $2^{-f(V)}\Phi(\pi)$，停止时也成立。由凸性，$2^{-x}\le1-x/2$ 对 $0\le x\le1$ 成立。上段给出 $\mathbb E f(V)\ge1/2$，故每轮对新噪声平均，势至多乘 $3/4$。进行 $t$ 轮，最初的势至多是 $w$，没停止时至少是 1。各轮独立，噪声并为坐标独立、每点入选概率 $1-(1-p)^t\le1/2$ 的点集。可再补点至均匀子集。于是得到 (3)。

## 3　从分散引理得到坐标删除定理

**先把罕见的小集合挡住。** 在 $\mathcal A$ 中均匀取 $A$。当 $1\le |S|<r$ 且 $\Pr(S\subseteq A)<2^{-|S|-1}$ 时，称 $S$ 罕见。取一组包含极大的两两不交罕见集合，令 $H$ 为它们的并。任何没有被碰到的罕见集合都可再加进来，故 $H$ 达到所需目的。

对一个被选的 $S$，令 $u=2^{-|S|}$，$v=\Pr(S\subseteq A)$。对比均匀子集，限制到 $S$ 时的熵损失按自然对数算至少为

$$
v\ln(v/u)+(1-v)\ln((1-v)/(1-u))\ge u/8.
$$

第一步是将图样按全 1 与否分成两类，或直接用对数和不等式。第二步是函数在 $v=u$ 的值与一阶导数均为零，在 $0<v\le u$ 的二阶导数至少为 $1/u$，而 $u-v\ge u/2$。端点按连续性。各 $S$ 不交，熵的次可加性说明损失之和至多 $L$。故被选的集合至多 $8\cdot 2^{r-1}L$ 个，证得 (1)。$r=1$ 时不用删点。

**再看坏事件中的条件分布。** 若 (2) 失效，写 $e=\Pr(W\notin\mathcal D)>(Rq)^r$，则 $0<Rq<1$。挑选 $S\subseteq U\setminus H$ 使

$$
R^{|S|}\Pr(W\notin\mathcal D,\ S\subseteq W)
$$

最大。与空集比较，最大值至少为 $e$。由抽样假设，上式不超过 $(Rq)^{|S|}$，所以 $|S|<r$。条件于 $W\notin\mathcal D$ 且 $S\subseteq W$，则 $W\setminus S$ 的律 $R$-分散。事实上，将 $S$ 与 $S\cup T$ 比较就对每个与 $S$ 不交的 $T$ 给出所需的条件上界。与 $S$ 相交的非空 $T$ 不可能被余集包含。

令 $Z$ 为 $U$ 上的均匀子集。如果 $Z\in\mathcal A$ 且 $S\subseteq Z$，则 $Z$ 不能包含上述条件律的任何一个支撑集，否则就有某个坏的 $W\subseteq Z$。因 $S$ 不罕见，此事件概率至少为 $\rho\,2^{-r}$，$S=\varnothing$ 时也成立。可是 (3) 给出的遗漏概率至多为 $w(3/4)^t<\rho\,2^{-r}$，矛盾。

选择条件概率最大的集合与提取分散子族的常用方法相近。这里先固定少量坐标，把所有可能令包含概率过低的小集合都挡住，然后对任意一次查询产生的坏事件作提取。坐标不需要随查询改变。

## 4　禁止差集的近最优界

取定 $1\le w\le n$。设 $\mathcal F\subseteq2^U$ 中可比不同集合的差集在大小不超过 $w$ 时均不属于 $\mathcal D$。记 $c_m=2^{-m}\binom m{\lfloor m/2\rfloor}$。按定理 1 取 $H$ 和 $R$，令 $m=n-|H|$。在 $U\setminus H$ 上任选一段秩 $a,\ldots,b$，满足

$$
m/4\le a\le b\le 3m/4,\qquad \ell=b-a\le w,\qquad
                   \delta=(4R\ell/m)^r<1,\qquad m\ge1 .
$$

在 $H$ 的每个固定截面，记第 $k$ 层的入选比例为 $p_k$。则

$$
\boxed{\quad\sum_{k=a}^b p_k\le\frac1{1-\delta}.\quad}             \tag{4}
$$

在 $m$ 个点上取均匀排列的前缀链 $C_k$，令 $W=C_b\setminus C_a$。给定 $C_k=X$，两侧分别不放回地均匀取 $k-a$ 与 $b-k$ 个点，条件独立。因两侧大小至少为 $m/4$，给定 $S$，包含它的概率至多为 $(4\ell/m)^{|S|}$。这正好可以套用定理 1，且适用于所有 $X,k$。当 $W\in\mathcal D$ 时该段至多命中一次，因为链上任一差集都包含在 $W$ 内。于是 $(1-\delta)\sum p_k\le1$。

对称取 $a=\lceil m/2-h\rceil,b=\lfloor m/2+h\rfloor$。当上面条件成立时，逐截面计数并用普通二项尾界，

$$
\frac{|\mathcal F|}{2^n}\le
         \frac{c_m}{1-\delta}+2e^{-2h^2/m}.                               \tag{5}
$$

也可以照[初等版 §4](PARTITION-CUT-DIFFERENCES.md)按层权处理不同的区间。若原假设只限链高 $u$，则 (4) 与 (5) 的第一项乘 $u$。

**推论。** 固定 $0<\eta<1/2$。当 $L\le n^{1/2-\eta}$ 且 $w\ge 4\sqrt{n\ln n}$ 时，

$$
\boxed{\qquad
 c_n\ \le\ \max_{\mathcal F}\frac{|\mathcal F|}{2^n}\ \le\
       c_n\big(1+O_\eta((L+1)/n)\big).\qquad}                              \tag{6}
$$

取 $r>2/\eta$ 固定，$h=2\sqrt{m\ln m}$。有 $m=n-O_\eta(L)$，$R=O_\eta(\ln n+L)$，所以 $\delta=O_\eta((n^{-\eta}\sqrt{\ln n})^r)=o(1/n)$。尾项为 $2m^{-8}$。又 $c_{2j}=c_{2j-1}$，$c_{2j+1}=c_{2j}(1-1/(2j+2))$，给出 (6)。若 $L=O(\log n)$，只要 $r=3$ 即可令 $\delta=o(1/n)$。

下界取中央层。误差中 $L/n$ 的阶一般也不能改进。取 $\mathcal D$ 为固定 $n-j$ 个点的全部子集，$L=j\ln2$。在这些点上取中央层，其余 $j$ 点随意，就有密度 $c_{n-j}$。当 $j$ 为偶数、$2\le j=o(n)$ 时，$c_{n-j}/c_n=1+(1+o(1))j/(2n)$。对这个例子，当 $w=n$ 时每个截面都是反链，故 $c_{n-j}$ 还是精确最大值。

## 5　怎样接入原问题

* [净覆盖的指定块投影](PARTITION-CUT-CHORE-PANEL.md)给出 $n=d+O(\log d)$ 和 $L=O(\log d)$。取 $r=3$，(6) 将无解列数的相对误差降至 $O(\log d/d)$。所用的第三列可随差集改变。
* 更一般地，如果一批见证能覆盖的图样形成 $\mathcal D$，两条可比记录的差异被任一见证包含时就不可能共存，则 (4) 可直接用于记录的截面。若要处理多次自适应查询，每次在给定历史之后仍满足定理 1 的抽样上界即可。每轮条件遗漏率仍有 (2) 的保证，累计至少一次遗漏可用各轮上界求和，不需要轮间独立。
* (6) 给出结构不受限的一致误差。若只掌握 $L=o(\sqrt n)$ 和 $w/\sqrt n\to\infty$，用[初等版](PARTITION-CUT-DIFFERENCES.md)得到 $1+o(1)$，它不依赖分散引理。

## 6　实现和复核

标准库实现中的 `coordinates(n, masks, r)` 为实际给定的 $\mathcal A$ 构造删点清单，`verify` 独立检查证书的各组互不相交、重数正确、没有遗漏未被挡住的罕见组。`constants` 用整数比较求 $R$，`upper` 对有理数 $q$ 返回 (2) 与 1 的较小者，`interval` 使用两侧各自的实际抽样率。`extract` 对有限权重提取条件分散子族，`step` 执行一轮最短余集选择。后两项只用于能展开输入的有限实验。命令行 `spread.py` 可取位集数组 `[0,1,2,4]` 为 JSON 输入。测试程序另用整数求和核对噪声的条件分布和几何递推。
