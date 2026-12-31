# 固定一个偶数，连续多份分拆的间距向量有多少种

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-g)　·　[15　分拆间距与转移路径](../INDEX.md#t15)

2026-12-16 · [数学资产库](../MATH-ASSETS.md) · [相邻间距与适用目标](GOLDBACH-SPACING.md) · [有限筛](SIEVE-OVERLAP.md) · [缺口模型中的对应增量](ISOLATED-JUMP-MODEL.md)

**观察方式。** 固定目标 $N$，将它的真实无序素数分拆按小端点排序，在同一张表内均匀抽取起始行。不随机选取素数，不假设相邻间距独立。以下是纸面推导，待独立复核。

## 1. 结果

采用[间距篇](GOLDBACH-SPACING.md)的记号。令 $L=\log(2N)$，$F(n)=n/\varphi(n)$，$D=L^2/F(N)$，$p_1<\cdots<p_r<N/2$ 是所有小端点，排除可能的素数中点。对任意固定 $c_0>0$，以下推论适用于满足 $r\ge c_0N/D$ 的目标。

由间距篇第 3 节，存在绝对常数 $c_\star>0$，使得对任意固定 $A>0$，在 $[X,2X]$ 中除 $O_A(X/\log^A X)$ 个偶数外都有 $r\ge c_\star N/D$。因此选取 $0<c_0\le c_\star$ 时，上述前提对几乎所有偶数成立。

固定整数 $k\ge2$，记 $d=k-1$。在任意一批起始行 $\mathcal I\subseteq[1,r-d]$ 中均匀抽样，要求 $|\mathcal I|\ge\eta r$，$\eta>0$ 固定。可以先观察分拆表再挑这些行。记

$$
\mathbf h_i=(p_{i+1}-p_i,\ldots,p_{i+d}-p_i),\qquad
P(\mathbf h)=\frac{\#\{i\in\mathcal I:\mathbf h_i=\mathbf h\}}{|\mathcal I|}.
$$

这里使用相对首行的累计位移，逐项作差就与连续 $d$ 个间距一一对应。对每个固定的实数 $s>1$，

$$
\boxed{\displaystyle
\sum_{\mathbf h}P(\mathbf h)^s\asymp_{k,s,\eta,c_0}D^{-d(s-1)} .}
\tag{1}
$$

下文常数也允许依赖这些固定参数。特别地，两次独立抽行得到同一组间距的概率为 $\asymp D^{-d}$。自然对数下的 Shannon 熵为

$$
-\sum_{P>0} P(\mathbf h)\log P(\mathbf h)=d\log D+O(1).
\tag{2}
$$

**实际出现次数。** 存在 $\gg D^d$ 个不同的向量，所有逐步间距都在 $[cD,CD]$ 内，每个向量都在这批起始行中出现 $\asymp N/D^k$ 次。每次都给出同一目标的 $k$ 对真素数，并且是排序后连续的 $k$ 行。甚至可以要求起始行两两相隔至少 $k$，只需一开始把 $\mathcal I$ 取为每隔 $k$ 行选一次。

## 2. 同一目标的局部乘积怎样保留下来

写 $h_0=0<h_1<\cdots<h_d\le N/2$。固定向量出现时，必须同时有 $p+h_i$ 与 $N-p-h_i$ 为素数，$0\le i\le d$。先丢掉连续性，取[有限筛式 (3)](SIEVE-OVERLAP.md)中的 $2k$ 个互异偏移 $-h_i,N-h_i$。每个素数处用相等的无序对数控制损失。每行内部的差为 $N$，共 $k$ 个。两行之间的四个差给出

$$
B(\mathbf h)=\prod_{0\le i<j\le d}
F(h_j-h_i)^2 F(N-(h_j-h_i))F(N+(h_j-h_i)).
$$

因此出现次数至多 $C_k N L^{-2k}F(N)^k B(\mathbf h)$。除以 $|\mathcal I|\gg N/D$ 后，得到

$$
P(\mathbf h)\ll D^{-d}B(\mathbf h).
\tag{3}
$$

这一步将共同的 $F(N)$ 提前并入尺度 $D$。若将它逐个换成最坏的 $\log\log N$，(1) 将丢失对指定目标的一致常数。

## 3. 在一批位移内估计任意固定阶矩

对 $D\le H\le N/2$ 和固定实数 $q>1$，有

$$
\sum_{0<h_1<\cdots<h_d\le H} B(\mathbf h)^q\ll_{k,q} H^d .
\tag{4}
$$

把平方因子算两次，共 $b=4\binom k2$ 个因子。对每个因子分别取 $bq$ 次幂后求和，再用 Hölder。固定差 $h_j-h_i=t$ 时，向量至多 $O(H^{d-1})$ 种，即使 $i=0$ 也成立。由[间距篇式 (3)](GOLDBACH-SPACING.md)取整数幂 $\lceil bq\rceil$，

$$
\sum_{t\le H}\left(F(t)^{bq}+F(N-t)^{bq}+F(N+t)^{bq}\right)
\ll H+(1+\log\log(3N))^{\lceil bq\rceil}\ll H .
$$

最后一步用 $D\gg L^2/(1+\log\log(3N))$，而 $k,q$ 均固定。这就证明了 (4)。

由 (3)、(4) 得对跨度 $h_d\le H$ 的全部向量，

$$
\sum_{h_d\le H}P(\mathbf h)^q\ll D^{-dq}H^d .
\tag{5}
$$

## 4. 长间距不能直接删掉

由每个单步间距在总跨度里至多计算 $d$ 次，

$$
\sum_{\mathbf h}h_dP(\mathbf h)\le dN/(2|\mathcal I|)\ll D .
\tag{6}
$$

所以 $h_d>RD$ 的概率为 $O(1/R)$。这个一阶尾界本身还不足以得到 (1)。在 $RD<h_d\le2RD$ 的每层，$R=1,2,4,\ldots$，取固定 $q>s+d(s-1)$，在一阶和 $q$ 阶之间用 Hölder，得

$$
\begin{aligned}
\sum_{\text{该层}} P^s
&\le\left(\sum_{\text{该层}}P\right)^{(q-s)/(q-1)}
     \left(\sum_{\text{该层}}P^q\right)^{(s-1)/(q-1)}\\
&\ll D^{-d(s-1)} R^{(d(s-1)-(q-s))/(q-1)} .
\end{aligned}
$$

求和时 (5) 取 $H=\min(2RD,N/2)$，空层跳过。$R$ 的指数严格为负，故各层之和满足 (1) 上界。短跨度 $h_d\le D$ 直接用 (5) 取 $q=s$。若 $D$ 非整数，各阈值按实际整数下标计数。

由 (6)，固定足够大的 $C$，至少一半概率落在 $h_d\le CD$ 的 $O(D^d)$ 个向量内。对这一部分用凸性即得 (1) 下界。不能把大跨度尾部的概率 $O(1/C)$ 直接当成 $O(D^{-d(s-1)})$。

## 5. 熵与高重数向量

由 Jensen 和 (1) 的二阶情形，熵至少为 $-\log\sum P^2=d\log D+O(1)$。上界可在逐步间距 $g_1,\ldots,g_d$ 上与几何概率

$$
Q(\mathbf g)=(1-e^{-1/D})^d\exp\left(-\sum_i(g_i-1)/D\right),\qquad g_i\ge1
$$

比较。由 $\sum P\log(Q/P)\le0$，熵至多为 $-\sum P\log Q$，利用 (6) 即得 (2)。

由[相邻间距篇式 (5)](GOLDBACH-SPACING.md)，取合适的 $c,C$，则至少 $3/4$ 的样本满足每个逐步间距都在 $[cD,CD]$。这里每个坏间距最多排除 $d$ 个起始行，先用 $\eta$ 缩小允许比例。这样的向量至多 $C' D^d$ 个。删去 $P<aD^{-d}$ 的向量至多损失 $a C'$ 质量。由 (1) 取 $s=2$，删去 $P>bD^{-d}$ 的向量至多损失 $O(1/b)$ 质量。取 $a$ 足够小、$b$ 足够大，仍有固定正质量，因而至少 $\gg D^d$ 个向量各有 $\asymp D^{-d}$ 的概率。乘回 $|\mathcal I|\asymp N/D$ 即证出现次数。

**对猜测偏移表的限制。** 对任何事后选取的向量表 $\mathcal B$，由 (1) 有
$\Pr(\mathbf h\in\mathcal B)\ll_s(|\mathcal B|/D^d)^{1-1/s}$。列出 $o(D^d)$ 种形状不能覆盖固定正比例的起始行。反向也不能断言某个指定向量必定出现。模小素数的禁类仍可完全排除某些向量。这里没有证明间距相互独立、服从某个极限分布，或得到随 $k$ 增长的一致常数。
