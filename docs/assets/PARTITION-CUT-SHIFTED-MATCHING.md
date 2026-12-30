# 非平凡匹配的显式线性范围与外幂等号

整理　**Le Cao**　·　[首页](../../README.md) · [总索引](../README.md) · [A55　分拆、区分与匹配极值](../five-research/A.md)

[保留无小覆盖的转移](PARTITION-CUT-COVER-TRANSFER.md) · [商空间的完整逆像](PARTITION-CUT-FULL-LIFT.md) · [两行取等](PARTITION-CUT-PAIR-CLASSIFICATION.md) · [原先的秩论证](PARTITION-CUT-EXTERIOR-MATCHING.md) · [逐组参数提前检验](PARTITION-CUT-MATCHING-SAMPLES.md) · [研究记录](../worklog/2026-12-28-partition-cuts.md)

## 1　结果和依赖

设 $s\ge3,\ t=s-1,\ k\ge3$。一个 $k$ 元集族中没有 $s$ 条互不相交的边，且不能用 $t$ 个点命中所有边。或者，在任意域的 $n$ 维空间 $V$ 上，取 $L\le\bigwedge^k V$，满足 $L^s=0$ 并且没有 $t$ 维子空间覆盖 $L$。这里 $L^s$ 表示任意 $s$ 个元素的乘积的张成。覆盖指模去该子空间后所有行都投到零。

**定理。** 若

$$
n\ge\left(\frac{16}{9}t+12\right)k,           \tag{1}
$$

则集合族的最大大小、外幂空间的最大维数都为

$$
F(n,k,s)=\binom nk-\binom{n-t}k-\binom{n-t-k}{k-1}+1 .        \tag{2}
$$

在外幂的所有取等例中，完整方向

$$
U=\{v\in V:v\wedge\bigwedge^{k-1}V\subseteq L\}
$$

恰有 $s-2$ 维。$L$ 是 $V/U$ 上[两行分类第 1 节](PARTITION-CUT-PAIR-CLASSIFICATION.md)所列任一模型的完整逆像。集合侧恰为加上 $s-2$ 个全星后的 Hilton–Milner 族，$k=3$ 时也可以加在“至少取固定三点中的两点”这一族上。此处加全星指先取所有碰到这 $s-2$ 点的集合，再在剩余点上取指定的族。第 7 节处理 $k=2$ 的所有 $n\ge2s$ 及小维数端点。

[Frankl 与 Kupavskii 的定理 3](https://arxiv.org/pdf/1607.06126#page=4)已在 $n\ge(t+\max\{25,2t+2\})k$ 或 $n\ge(2+o(1))tk$ 给出集合上界，论文的匹配数参数对应这里的 $t$。所用的压缩、外部族、影子与不交样本的基本思路来自该文第 2 节。这里保留样本中实际观察到的命中数，结合二阶矩，给出**随密度而变**的扣减。再用研究台已核验的 [P1020 集合匹配定理](https://github.com/CGandGameEngineLearner/goldbach-proofs/blob/86efa1c3606dc86a8b8dbd7b0a41b50cf8cb8d43/lean/Conjectures/Erdos/P1020.lean)限制低一次的密度，另用六条不交边的有限估计，获得 (1) 的主系数。P1020 的入口和核验记录见[来源复查](../worklog/2026-12-28-partition-cuts.md)。本篇新推导为纸面证明。没有把研究台已有定理的形式化状态算作本篇的形式化状态。

## 2　只需两种压缩终点

对集合族用通常的 $(i,j)$ 左移，$i<j$。将含 $j$ 不含 $i$ 的行中 $j$ 改为 $i$，如果新行已在族中则保留原行。这也是外幂的换基退化。令 $e_j\mapsto e_i+\lambda e_j$，其余不动。若新旧行原来都在，二者张成空间不变。若只有原行，就在 $\lambda=0$ 得到新行。其余单项只可能改变尺度。因此外积为零和没有 $s$ 匹配都保持，大小不变。每次有效移动降低所有点号之和。

若能一路移动到完全左移且没有 $t$ 点覆盖的族，称为情形 I。若某步将首次得到 $t$ 点覆盖，则停在这一步**之前**。把之后的覆盖加上 $j$，就覆盖之前的族。它恰有 $t+1$ 个点，可重编号为 $[t+1]$。每个 $i\in[t+1]$ 都有恰好含它一个覆盖点的边，否则能少用一点。先只在外部移动到不能再动，则每个这样的单点族都包含外部最前的 $k-1$ 点。再只在 $[t+1]$ 内移动。各单点族的这一条公共外部行始终保留，外部的左移性质也保留，因为这些单点族只做并和交。称为情形 II。

记最终族为 $\mathcal F$，令

$$
e=t+1,\quad \Omega=[n]\setminus[t],\quad W=\Omega\setminus\{e\},\quad
 N=n-t,\quad m=N-1,\quad a=k-1,\quad R=\lfloor m/a\rfloor,\quad u=R-t .
$$

记 $\mathcal G$ 为避开 $[t]$ 的所有边，$g=|\mathcal G|,\ x=\nu(\mathcal G)$。则 $1\le x\le t$。记

$$
\begin{aligned}
 A_i&=\{Y\in\textstyle\binom{\Omega}a:\{i\}\cup Y\in\mathcal F\},
              &&1\le i\le t,\\
 B&=\{Y\in\textstyle\binom W a:\{e\}\cup Y\in\mathcal G\},&
 A_i'&=A_i\cap\textstyle\binom W a .
 \end{aligned}
$$

两种情形下 $B$ 都非空，$A_1\supseteq\cdots\supseteq A_t$，并且

$$
A_1'\supseteq\cdots\supseteq A_t'\supseteq B .
$$

后面 $t+1$ 个族没有不交的横截选取，否则得到 $s$ 匹配。尤其 $\nu(B)\le t$。情形 II 的 $\mathcal G$ 全部含 $e$。情形 I 的 $\mathcal G$ 完全左移，若有公共点也必含公共点 $e$。

令

$$
S=\binom ma,\quad \rho=|B|/S,\quad M=\binom{N-k}a,\quad
 C=\sum_{i=1}^t\left(\binom Na-|A_i|\right),\quad
 D=\binom nk-\binom Nk-|\mathcal F|.
$$

$D$ 为全部碰到 $[t]$ 的集合数减去实际大小，故 $D\ge C-g$，等号要求碰到至少两个 $[t]$ 点的行全部在族中。目标是 $D\ge M-1$。

**关于外部行的两个估计。** 有公共点时 $g=|B|$。一般有 $g\le(x+1)|B|$。后一个估计只需证情形 I。令 $\mathcal G_0$ 为避开 $e$ 的部分，删一点所得下影在 $B$ 内。下面直接证明 Frankl 的影子界在此所需的版本。

把 $W$ 顺序编号。对每个 $X\in\mathcal G_0$ 画整数序列 $h(i)=(x+1)|X\cap[i]|-i$，从 $i=0$ 开始。其最大值 $H$ 为正，否则第 $j$ 个点至少为 $(x+1)j$，可以向左换成 $x+1$ 份两两不交的集合，第 $b$ 份第 $j$ 个点取 $(x+1)(j-1)+b$。删去首次达到 $H$ 的那个点 $i$。所得序列 $h'$ 的最大值 $H'$ 满足 $H-x\le H'\le H-1$，因为 $h'(i-1)=H-x$ 且从 $i$ 起最多为 $H-x-1$。给定结果，$H$ 只有 $x$ 种可能，对每种可能取最后一次 $h'\ge H-x$ 的位置加一即恢复 $i$。所以 $|\mathcal G_0|\le x|B|$。

## 3　保留样本命中数的嵌套族不等式

给定嵌套的 $h$ 个 $a$ 元族 $E_1\supseteq\cdots\supseteq E_h$，没有不交的横截选取。对任意 $R'\ge h$ 个两两不交的 $a$ 元集，记其中属于各族的个数为 $b_i$，$b=b_h$。则必有某个 $i$ 使 $b_i\le h-i$，否则从最后一族往前贪心选取即可。写 $p=h-i$，故 $b\le p\le h-1$，前 $h-1$ 个族缺的总数至少为

$$
\sum_{j<h}(R'-b_j)\ge p(R'-p)
 \ge \min\{b(R'-b),(h-1)(R'-h+1)\}.                                \tag{3}
$$

最后用凹性。两端都至少是 $(R'-h+1)b$。在足够大的底集上随机均匀取这种不交样本，边缘分布均匀，得到

$$
\sum_{j<h}\left(\binom{m'}a-|E_j|\right)
                     \ge (R'-h+1)|E_h|,\qquad m'\ge R'a .            \tag{4}
$$

在 $W$ 的 $t+1$ 个族上取 $R'=R$，由 (1) 有

$$
R\ge16t/9+11,\quad R\ge15,\qquad u=R-t .
$$

令 $\beta=64/63$。式 (3) 右侧至少为 $Rb-\beta b^2$。若 $R\ge2t$ 直接用 $p\le t$ 的单调性。若 $16t/9\le R<2t$，有

$$
\max_{y\in\mathbf R}(Ry-\beta y^2)=R^2/(4\beta)\le t(R-t)
$$

且 $Rb-\beta b^2\le b(R-b)$。

现在对均匀样本取期望。$\mathbb E b=R\rho$。给定一个 $a$ 元集，再均匀取与之不交的另一个，所得平均算子在均值为零空间的最大特征值至多 $1/(R-1)^2$。简证如下。用“含指定 $j$ 元集”的指示函数逐层张成函数空间，层层嵌套，到 $j=a$ 张满。平均算子把该函数变成 $\binom aj/\binom{m-a}j$ 乘以“避开该 $j$ 元集”的指示函数，容斥后在这一层模掉上一层等于 $(-1)^j\binom aj/\binom{m-a}j$ 倍。算子对称，故非平凡的正特征值从 $j=2$ 起，至多 $(a/(m-a))^2$。将该估计作用于 $\mathbf1_B-\rho$ 得到

$$
\frac{\mathbb E b^2}{\mathbb E b}
 \le 1+(R-1)\rho+\frac{1-\rho}{R-1}.
$$

样本只计算了 $C$ 中避开 $e$ 的缺行。于是

$$
\boxed{\quad C\ge S\rho\,\alpha(\rho),\qquad
   \alpha(z)=R(1-\beta z)-11/10 .\quad}                             \tag{5}
$$

这里用 $\beta(1+1/(R-1))\le11/10$。这一式只依赖嵌套和没有横截选取，适用于不同来源的族。若只使用 (4)，前面的因子是 $R-t$，在 $R<2t$ 时不足以支付一般外部行的费用。

## 4　研究台匹配定理用在低一次

由于 $\nu(B)\le t$，用 [P1020](https://github.com/CGandGameEngineLearner/goldbach-proofs/blob/86efa1c3606dc86a8b8dbd7b0a41b50cf8cb8d43/lean/Conjectures/Erdos/P1020.lean) 于次数 $a\ge3$，次数二用第 7 节的图论计算，得到

$$
\rho\le\max\left\{1-\frac{\binom{m-t}a}{\binom ma},
                       \frac{\binom{(t+1)a-1}a}{\binom ma}\right\}
             \le p_0:=\frac{441}{1024}.                              \tag{6}
$$

这里 $m\ge(t+1)a$。第二项至多 $((t+1)/R)^a\le(9/16)^2$。对第一项，写 $b_0=(16a+7)/9$。由 (1) 得 $m-a+1\ge t b_0$，因此

$$
\frac{\binom{m-t}a}{\binom ma}\ge(1-1/b_0)^a\ge e^{-9/16}
                                      >\frac{583}{1024}.
$$

中间一步用 $1/x$ 凸性，把 $[b_0-1,b_0]$ 上的积分上估为两端点平均。代入 $b_0$ 得 $a(1/(b_0-1)+1/b_0)/2\le9/16$。最后一步用指数的五次交错截和下界。选这两个分数是为了

$$
1-\beta p_0=9/16 .
$$

因此 $\alpha(p_0)\ge t+99/16-11/10>t+5$。若已有别处给出的低次密度上界 $\rho\le p_0$，直接用它即可，本节对 P1020 的调用可省去。

## 5　少数边强制的缺行

对 $X\in\mathcal G$，记 $\mathcal W_X=\binom{\Omega\setminus X}a$，大小为 $M$。选取 $\mathcal G$ 中若干个 $l$ 匹配，允许不同的匹配相互重叠。记匹配清单长度为 $w$，把每个匹配中各 $\mathcal W_X$ 取交，再对清单取并，记结果为 $\mathcal T$。若

$$
u-\left\lceil(l-1)/a\right\rceil\ge lw ,
$$

则

$$
C\ge l|\mathcal T|.                    \tag{7}
$$

这是 [Frankl 与 Kupavskii 命题 7](https://arxiv.org/pdf/1607.06126#page=7) 的清单写法。直接证明如下。对每个匹配，限制到避开其全部 $lk$ 个点的底集上，前 $h=t-l+1$ 个 $A_i$ 没有不交的横截选取。可用 (4)，因为

$$
\left\lfloor\frac{N-lk}{a}\right\rfloor-(t-l)
                           \ge u-\left\lceil(l-1)/a\right\rceil .
$$

令 $y=|A_h\cap\mathcal T|$，至少一项交集内有 $y/w$ 条 $A_h$ 行，故前 $h-1$ 个族的缺行数至少为 $ly$。最后 $l$ 个族在 $\mathcal T$ 上至少缺 $l(|\mathcal T|-y)$ 条。相加得 (7)。若不等式假设严格且 $C=l|\mathcal T|$，则 $y=0$。特别地，$l=1$ 时，等号迫使前 $t-1$ 个族全满，$A_t$ 恰为 $\mathcal T$ 的补集。清单都取非空。

下面用一个均匀随机 $a$ 元集 $Y\subseteq\Omega$。写 $P=M/\binom Na$，则 $\Pr(Y\in\mathcal W_X)=P$。对 $j$ 个不交的外部行，$Y$ 同时碰到它们的概率最多 $(1-P)^j$。事实上，给定 $Y$ 在第一行内的点数，命中第一行的指标随此数不减，命中其余全部行的条件概率随此数不增，后一事实可由嵌套抽样看出。两者协方差非正，逐个去掉第一行即得。不要求命中事件独立。

**若 $x\ge2$，则 $C\ge\gamma M$，可用下表。** 这里 $u\ge13$，$x\ge10$ 时 $u\ge19$。

| $x$ | $\gamma$ | 最多使用几条不交的外部行 |
|---:|---:|---:|
| 2 | $4/3$ | 2 |
| 3 | $3/2$ | 3 |
| 4 到 9 | $15/8$ | 4 |
| 至少 10 | $5/2$ | 6 |

证明第一行时设两个 $\mathcal W_X$ 的交有 $I$ 条，用 (7) 得 $C\ge\max(2M-I,2I)$。对于其余各行，把选定的不交边分成 $l$ 组，组大小 $d_j$，每组挑一条，所有组合列成清单。则 $w=\prod d_j$，且

$$
C/\binom Na\ge l\left(1-\sum_{j=1}^l(1-P)^{d_j}\right).       \tag{8}
$$

因为 $\mathcal T$ 的补要求有一组中的每一条都被命中。各段按下表选取组大小。上一表的下界只需 (8) 右端至少 $\gamma P$。

| 使用边数 | $P$ 的区间 | 各组大小 |
|---:|---:|---:|
| 3 | $[0,5/8]$ | 3 |
| 3 | $[5/8,1]$ | 2，1 |
| 4 | $[0,1/2]$ | 4 |
| 4 | $[1/2,1]$ | 2，2 |
| 6 | $[0,7/20]$ | 6 |
| 6 | $[7/20,3/4]$ | 3，3 |
| 6 | $[3/4,1]$ | 2，2，1 |

每行的右侧减 $\gamma P$ 都是凹函数，代两个端点即得。各行所需的 $lw+\lceil(l-1)/a\rceil$ 至多依次为 $3,5,4,9,6,19,13$。

## 6　结清费用及等号

我们已知 $C\ge\gamma M$ 以及 $g\le b|B|$ 时，以下两项足以推出 $D\ge M$。

$$
(\alpha(p_0)-b)p_0\ge1,\qquad
       \alpha((\gamma-1)/b)\ge b\gamma/(\gamma-1).                   \tag{9}
$$

这里 $\gamma>1,\ b>0$。证明时令 $\rho_*=(\gamma-1)M/(bS)$。若 $\rho\le\rho_*$，直接由 $D\ge C-g\ge\gamma M-bS\rho$ 得证。否则对凹函数 $z(\alpha(z)-b)$ 使用区间 $[\rho_*,p_0]$ 的端点。左端由 $\rho_*\le(\gamma-1)/b$ 及第二项至少为 $M/S$，右端由第一项也至少为 $M/S$。故 (5) 给出 $D\ge M$。

对于 $x\ge2$，用 $b=x+1$ 和第 5 节的表。第一项因 $\alpha(p_0)>t+5$ 成立。逐项核对第二项如下。

* $x=2$ 时 $R\ge15$，$\alpha(1/9)\ge15(1-\beta/9)-11/10>12$。$x=3$ 时 $R\ge17$，$\alpha(1/8)\ge17(1-\beta/8)-11/10>12$。
* $4\le x\le9$ 时，以 $R_0=16x/9+11$ 代 $R$ 给出下界。$R_0/(x+1)\le4$，所以 $\alpha(7/(8(x+1)))\ge R_0-4\beta\cdot7/8-11/10\ge15(x+1)/7$，最后只须验 $x=9$。
* $x\ge10$ 时 $R_0/(x+1)\le3$，同理 $\alpha(3/(2(x+1)))\ge R_0-3\beta\cdot3/2-11/10\ge5(x+1)/3$。

因此 $x\ge2$ 不可能达到 (2)。余下 $x=1$。按 $\Omega$ 自身顺序编号，最前 $k+1$ 点所成的每个 $k$ 元集只漏一个点。取其中 $j$ 个不同集合，它们对应的 $\mathcal W_X$ 的并大小恰为

$$
\binom{N-k-1}a+j\binom{N-k-1}{a-1}
             = M\left(1+\frac{(j-1)a}{N-k}\right)
             \ge M(1+(j-1)/R).                                      \tag{10}
$$

这里 $N-k=m-a<Ra$。每次只用 $j\le4$，可用 (7) 的 $l=1$。

* 若 $\mathcal G$ 没有公共点，则是情形 I，含一条避开第一点的边，由左移包含这 $k+1$ 个集合。取 $j=4,\ \gamma=1+3/R,\ b=2$，(9) 给出 $D\ge M$，因 $\alpha(3/(2R))=R-3\beta/2-11/10\ge2(R+3)/3$。
* 若有公共点，$b=1$，$\mathcal G$ 在 $\Omega$ 内左移。情形 II 中所有边都过 $e$ 且 $B$ 在 $W$ 内左移，故同样如此。如果至少有一条边不含最前 $k-1$ 点的全部，则包含 (10) 中漏第 $k-1,k,k+1$ 点的三条边。取 $\gamma=1+2/R$，有 $\alpha(2/R)=R-2\beta-11/10\ge(R+2)/2$，仍得 $D\ge M$。
* 现在 $\mathcal G$ 是固定 $k-1$ 点再加一个不同点，$g\le N-k+1$。若 $g\ge2$ 且 $k\ge4$，用 (10) 中 $j=2$。多出的 $\binom{N-k-1}{a-1}\ge N-k+1\ge g$，因为 $a-1\ge2$ 且 (1) 下 $N$ 足够大，故 $D\ge M$。$k=3,g=2$ 也有多出的 $N-4\ge2$。
* $k=3,g\ge3$ 时，取包含同一对点的三条不同边。一个二元集若避开这对点，一定也避开其中一条边。由 (7) 有 $C\ge\binom{N-2}2=M+N-3$。故 $D\ge M-1$，等号要求 $g=N-2$，且 (7) 取等。
* 若 $g=1$，用唯一一条边得 $C\ge M$，故 $D\ge M-1$，等号也要求 (7) 取等。

最后两种等号中，碰到 $[t]$ 至少两点的行全部在。又 $u>3$，由 (7) 的等号说明，前 $t-1$ 个单点族全满，最后一个恰为相应并集的补。$g=1$ 时尾族是一个固定 $k$ 元集和经过指定点且碰到该集合的所有行。$k=3,g=N-2$ 时尾族是碰到指定三点至少两点的所有行。两者都是非平凡的两两相交族。由此完成压缩终点的分类。

## 7　回到原空间与两个端点

**回到压缩前。** 取任一外幂解，用[无小覆盖转移](PARTITION-CUT-COVER-TRANSFER.md)得到维数不减的集合族。第 2 到 6 节给出所需上界。两类构造的尾族在 $n-s+2>2k$ 个点上，两两相交且无公共点。加上 $s-2$ 个全星即达到 (2)，没有 $t$ 点覆盖。取等时转移中的维数从未增大，于是原空间有一条纯换基退化到第 6 节的终点。

其尾族按包含关系极大，否则还能增加一行且不引入公共点。也没有完整方向，因为一个全星与尾族中的全部行相交将迫使星心为公共点。在[完整逆像定理 C](PARTITION-CUT-FULL-LIFT.md)中取完整方向数 $s-2$，尾族参数 $r=2$，商空间维数 $n-s+2\ge3k$。故原空间恰有 $s-2$ 维完整方向，商空间满足两行条件且无一次公共因子。根据维数即为[两行分类定理](PARTITION-CUT-PAIR-CLASSIFICATION.md)中的等号。反向验证见[完整逆像的计算](PARTITION-CUT-EXTERIOR-MATCHING.md)。若原输入本身是坐标族，完整方向由所有完整点张成，商空间仍为坐标族，直接用[集合版 Hilton–Milner 分类](https://arxiv.org/pdf/1509.05464#page=2)给出集合等号。

**整块终点。** 记 $Q=\binom{sk-1}k$。对所有 $n\ge sk$，整块 $\binom{[sk-1]}k$ 都可行。若 $s\ge3$ 且有一条退化到该完整坐标块，则在 $K(t)$ 上投影到这块为满射。用[满投影定理 A](PARTITION-CUT-EXTERIOR-RIGIDITY.md)的 $q=sk-1,\ j=0$，此时只要求整行外积为零。因此 $L=\bigwedge^k W'$，其中 $W'$ 唯一且维数 $sk-1$。确实，任意向量经全部 $k-1$ 次坐标内乘所得一次向量的张成，是行空间的最小支撑。沿它选基后，若某项还含有外部坐标，把该项的其余坐标全部收缩就矛盾。其维数与扩域相容，故原域中最小支撑也恰有 $sk-1$ 维，维数取满即得所述结论。

当 $n=sk$ 时，任意划分成 $s$ 个 $k$ 元集的分拆中至多选中 $s-1$ 个，取均值得最大值 $Q$。若取等，每个分拆恰有一个未选。两个未选的集合不能不交，否则可补成一整个分拆。未选族两两相交，大小 $\binom{n-1}{k-1}$，故由集合版两行定理必是全星，因 $n>2k$。于是得到整块终点，所有取等空间均如上。

**普通匹配定理中的等号也能用。** 令 $S_0=\binom nk-\binom{n-t}k$。若 $Q\ge S_0$，则上界恰为 $Q$，所有取等者都是整块。即便两数并列，另一个普通候选有 $t$ 点覆盖，转移保持无此覆盖。若 $Q<S_0$，则无小覆盖的两个问题的上界均可压到 $S_0-1$。

这是[研究台 P1020 的入口文件](https://github.com/CGandGameEngineLearner/goldbach-proofs/blob/86efa1c3606dc86a8b8dbd7b0a41b50cf8cb8d43/lean/Conjectures/Erdos/P1020.lean#L69-L85)内部已经具备的结论。按该文件的记号，在 `Erdos1020` 中取 `h = Averages.step Averages.models Averages.excluded`。[Avg3 第 530 行起](https://github.com/CGandGameEngineLearner/goldbach-proofs/blob/86efa1c3606dc86a8b8dbd7b0a41b50cf8cb8d43/lean/Conjectures/Erdos/P1020/Avg3.lean#L530-L535)给出 `h : FixedLayer.Step`，已发布的数值结论使用 `h.statement`。改取 [Layer7 中的 `h.equality`](https://github.com/CGandGameEngineLearner/goldbach-proofs/blob/86efa1c3606dc86a8b8dbd7b0a41b50cf8cb8d43/lean/Conjectures/Erdos/P1020/Layer7.lean#L338-L341)，其结论 [`Rigidity.Model`](https://github.com/CGandGameEngineLearner/goldbach-proofs/blob/86efa1c3606dc86a8b8dbd7b0a41b50cf8cb8d43/lean/Conjectures/Erdos/P1020/Layer1.lean#L904-L908) 是整块或全星族。源码参数 $k,r$ 分别为这里的 $s,k$。这里依赖固定版本的源码和研究台记录，本地重编译和内核重放进度另见[验证记录](../worklog/2026-12-28-partition-cuts.md#非平凡匹配的交替层及数值判据)。

**$k=2$ 时所有维数。** 对 $s\ge3,\ n\ge2s$，精确值是

$$
\max\left\{\binom{2s-1}2,\ F(n,2,s)\right\}.             \tag{11}
$$

若 $2n<5s+1$，所有等号为整块终点给出的空间。若 $2n>5s+1$，所有等号为 $s-2$ 个完整方向加两行二次模型的完整逆像。等于时两类都取。两行二次模型在特征二中也允许不可分解向量。$s=2$ 直接用两行结论。

证明先对图使用 [Tutte–Berge 公式](https://www.cs.mcgill.ca/~ytamit/files/proof-tutte-berge.pdf#page=1)。有一个大小为 $h$ 的点集，去掉后各分量大小 $c_i$ 满足

$$
h+\sum_i\lfloor c_i/2\rfloor=\nu\le t.
$$

若 $h=t$，余图无边，违反无小覆盖。因此 $0\le h\le t-1$。各分量至多有 $\binom{2b_i+1}2$ 条边，$b_i=\lfloor c_i/2\rfloor$。合并两个正的 $b_i$ 会严格增加这个上界，故总数至多为

$$
\binom n2-\binom{n-h}2+\binom{2(t-h)+1}2 .
$$

这是 $h$ 的严格凸二次式，最大值只在 $0,t-1$。取等时去掉部分全满，余下仅有一个非平凡分量，是大小 $2(t-h)+1$ 的完全图。两个端点的差即 $(s-2)(2n-5s-1)/2$，取后者减前者。两种模型都无 $t$ 点覆盖。若去掉无小覆盖要求，同一证明可取 $h=t$，两端即第 4 节所需的图版普通匹配界。

再转回外幂。整块终点已处理。若后一端点也能取等，则 $d=n-s+2\ge(3s+5)/2\ge6$，所以[完整逆像判据](PARTITION-CUT-FULL-LIFT.md)适用，得全部分类。关于交替矩阵的秩限制另见 [de Seguins Pazzis](https://arxiv.org/abs/1603.08560)。这里直接假设任意 $s$ 个二次向量外积为零，以便同时覆盖小特征的情况。
