# 在互不相交的随机块内重复取样

整理　**Le Cao**　·　[首页](../../README.md) · [总索引](../README.md) · [A60　分拆、区分与匹配极值](../five-research/A.md)

[非平凡匹配的交替区间](PARTITION-CUT-MATCHING-TRANSITION.md) · [给定样本命中数的扣减](PARTITION-CUT-SHIFTED-MATCHING.md) · [逐参数计数](PARTITION-CUT-MATCHING-SAMPLES.md) · [研究记录](../worklog/2026-12-28-partition-cuts.md)

设随机挑出若干个两两不交的 $k$ 元集，同时落入某个族的概率很小。若只在一个随机匹配中数命中，得到的密度界可能刚好不足以区分两个候选。以下方法先划出若干个互不相交的大块，各块内多次独立选择，任一块有成功就保留一行。只要没有某个点支配大量命中，就能把期望命中数提高一个指定的常数倍。不同块间**不需要**独立。

进一步改进见[用乘积给出实际匹配数](PARTITION-CUT-MATCHING-MOMENTS.md)，其中不再需要选块内重复次数，且有达到稀疏首项的例子。[取度数最大的点](PARTITION-CUT-DEGREE-COVER.md)还给出不使用熵的定量替代式。

## 1　一个有限不等式

令 $\mathcal R\subseteq\binom{[N]}k$，密度 $\mu$，$f=\mathbf1_{\mathcal R}$。内积和范数均用所在层的均匀概率。写 $\sigma=N/k,\ p=1/\sigma$。记 $P_1$ 为正交投影到由所有单点指标张成的空间，再去掉常数部分。令 $V_1=\|P_1 f\|_2^2$。取整数 $h,J\ge1$，$hk\le N$，$b=\lfloor\sigma/h\rfloor$。对 $1\le l\le b$，令 $P_l$ 为均匀有序的 $l$ 个不交 $k$ 元集全在 $\mathcal R$ 中的概率。则

$$
b\left[J\mu-\binom J2\left(\mu^2+\frac{V_1}{h}+\frac{\mu}{h^2}\right)\right]
       \le l-1+b\binom b l J^l P_l .                                 \tag{1}
$$

若 $\mu>0$，可以把方括号换成下列非负数，二者也可取大。

$$
\frac{J\mu^2}
                          {\mu+(J-1)(\mu^2+V_1/h+\mu/h^2)} .         \tag{2}
$$

**证明。** 随机均匀选 $b$ 个大小为 $hk$ 的两两不交有序块，各块内独立有放回地选 $J$ 个 $k$ 元集。设 $Z$ 是至少命中一次的块数。若 $Z\ge l$，可以指定 $l$ 个块以及各块的一次抽样，使这些抽样全部命中。每组指定的结果在有序不交元组上均匀，故 $\Pr(Z\ge l)\le\binom b l J^l P_l$，从而 (1) 右边为 $\mathbb E Z$ 的上界。

对一个块 $T$，设 $X=\mathbb E(f(A)\mid A\subseteq T)$ 为其内部密度。则

$$
\mathbb E X=\mu,\qquad
            \mathbb E X^2\le\mu^2+V_1/h+\mu/h^2 .                    \tag{3}
$$

已知 (3) 后，一块成功的条件概率至少 $JX-\binom J2X^2$，这给出 (1)。若 $W$ 为该块的成功次数，另可用 $\mathbb E W=J\mu$，$\mathbb E W^2=J\mu+J(J-1)\mathbb E X^2$ 和 Cauchy–Schwarz 不等式得 (2)。

证明 (3) 时，令 $D$ 表示把 $k$ 元层上的函数送到 $hk$ 元层上的内部平均。对固定 $j$ 元集 $I$，含 $I$ 的指示函数被送到同类指示函数乘 $(k)_j/(hk)_j$，下标表示下降阶乘。伴随算子是取含给定 $k$ 元集的均匀大块。若大块的指标要求包含 $I$，对 $I$ 内尚未选中的点作容斥，模掉次数小于 $j$ 的函数后，系数是 $(N-hk)_j/(N-k)_j$。具体说，给定 $A$，可在其补集中均匀选 $N-hk$ 个点作块的补集。要求补集避开 $I$，容斥中最高次项来自 $I$ 全部落在补集的那项，它的最高次符号再被“全在 $A$ 外”的展开抵消。

按包含指示函数的次数过滤，$D^*D$ 对称，各正交层的系数为

$$
\frac{(k)_j(N-hk)_j}{(hk)_j(N-k)_j}\le h^{-j}.
$$

只取实际出现的层。当 $h=1$ 时 (3) 显然，可避开零分母。否则 $N\ge2k$。一次部分按 $1/h$ 算，二次以上只按 $1/h^2$ 算，就得到 (3)。

## 2　从点度直接检验

令 $\delta_i=\Pr(A\in\mathcal R\mid i\in A)$，$\delta=\max_i\delta_i$。当 $0<\mu\le\delta$ 且 $k<N$，令 $z_i=\delta_i/\mu,\ \phi(z)=z\log z-z+1$，$\phi(0)=1$。有

$$
V_1=\frac{N-1}{N(1-p)}\mu^2\sum_i p(z_i-1)^2,\qquad
                 \sum_i p\phi(z_i)\le\log(1/\mu).                   \tag{4}
$$

第一式用各单点指标的协方差矩阵在和为零的系数空间上为 $p(1-p)N/(N-1)$ 倍恒等，以及 $\operatorname{Cov}(f,\mathbf1_{i\in A})=p\mu(z_i-1)$。第二式用 $\sum z_i=N$ 和基本对称平均不等式

$$
\mathbb E_A\prod_{i\in A}z_i\le1.
$$

限制到 $A\in\mathcal R$ 后期望至多为 $1/\mu$，取对数和 Jensen 不等式即可。度为零的点在这一条件下不会抽到，故无须取 $\log0$。

以 $\delta_0>0$ 固定，若 $\delta\le\delta_0,\ \mu\to0,\ p\to0$，则

$$
V_1\le(\delta_0+o(1))\mu .                  \tag{5}
$$

因为 $\phi(z)/(z-1)^2=\int_0^1(1-y)/(1+y(z-1))\,dy$ 单调不增，在 $z=1$ 取连续值。把 $z$ 换成 $\delta_0/\mu$ 即从 (4) 推出 (5)。点度与一次投影的关系以及用熵控制它已有先例，参见 [Iarovikova 等的引理 56、69](https://arxiv.org/pdf/2612.23446#page=74)。该文还用两个不交集合在给定并集上的条件方差。本篇在任意 $h$ 倍块上多次抽样，保留一行，使用 (1) 或 (2) 将稀有匹配事件直接变成可调倍数的密度界。

## 3　使密度界严格缩小

取任意一列参数，$\sigma\to\infty,\ \mu\to0$，$\delta\le1/128$。若 $l-1=o(\sigma)$，且有固定 $c>0$ 使 $P_l\le e^{-c\sigma}$，则

$$
4\sigma\mu\le l-1+o(1) .                    \tag{6}
$$

取 $h=128,\ J=2048$。最终 $V_1\le\mu/64,\ \mu\le1/4096$，所以 (1) 里

$$
\mu^2+V_1/h+\mu/h^2\le (1/4096+3/16384)\mu .
$$

方括号至少为 $1024\mu$，且 $b\ge\sigma/256$。右边的额外项趋零，因为 $\log\binom b l+l\log J=o(\sigma)$。$\mu=0$ 时直接成立。

同理，给定任意固定 $A>1$，可以先取 $J=\lceil4Ah\rceil$，再把 $h$ 选为足够大的常数，令 $\delta_0$ 足够小，就能把 4 换成 $A$。例如取 $h\ge64A,\ \delta_0\le1/(64A)$，再让 $\mu$ 足够小。此处所有块和抽样次数都可在见到 $\sigma$ 之前确定。只有一个大度点时不能这样任意提高倍数。例如全星有 $\mu=1/\sigma$，同时 $P_2=0$。

## 4　为什么这一步有用

设底集中已有 $q$ 个点，每个点都能和很大一族 $(k-1)$ 元集配成合法行。去掉它们后，若出现 $l=s-q$ 条不交行，且还可在余下点中同时给这 $q$ 个点补齐，就会出现 $s$ 匹配。补齐失败是个小概率事件时，可把它的概率上界直接放入 (1)。当剩余族的相对点度都小，(6) 能排除剩余族仍有约 $(l-1)/\sigma$ 的密度。这样可以在只知一个大致的覆盖位置时，把尚未确定的中心数压到至多一个。[交替区间的证明](PARTITION-CUT-MATCHING-TRANSITION.md)中给出具体参数及最后一步。
