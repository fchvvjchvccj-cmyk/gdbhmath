# 正则网络最优失败率的首项，增长的改写次数与平方根尺度

整理　**Le Cao**　·　[首页](../../README.md) · [总索引](../README.md) · [C69　测量设计与统一恢复](../five-research/C.md)

在有割点且 $r\to\infty$、$r=o(\sqrt N)$ 时，[分块非零首项](BLOCK-LIMIT.md)进一步解析本篇 $C_0=0$ 后的尺度，并允许有界度数缺额和小量弱边。

[有限图判据](GRAPH-ENVELOPE.md) · [大预算与全预算量级](REGULAR-TAILS.md) · [协方差及代数判据](FLOW-GRAM.md) · [两点分离的显式严格改进](TWO-CUT.md) · [核验记录](../worklog/2026-12-29-flow-limit.md)

## 1　模型与首项公式

固定连通简单图，$k\ge3$ 个顶点。每边 $e=ij$ 选一个方向，重复测 $x_i-x_j$ 共 $m_e$ 次，要求

$$
\sum_{e\ni i}m_e=N,\qquad w_e^{(N)}=m_e/N\to w_e>0 .
$$

点值和 $k>3$ 时各边两端之和另有主测量，每组至少 $(1+\epsilon_0)N$ 次，$\epsilon_0>0$ 固定。允许 $N$ 经任意满足约束的整数序列趋于无穷。

真值与输出均在坐标和为零的实超平面中。每个读数含绝对值不超过 $\varepsilon$ 的误差，并由相互独立的正、负、零标签允许任意非负、非正、零的进一步偏差。正负各有固定概率 $0<p<1/2$。最后全表允许至多 $r$ 次任意改写。恢复器确定且只见最终读数。成功要求固定标签后，对一切真值、半径 $\varepsilon\ge0$ 和上述干扰同时保证最大坐标误差至多 $L\varepsilon$，其中

$$
2(k-2)/(k-1)\le L<2(k-1)/k .
$$

所有这类算法的最小失败概率记为 $F^*$。每个点侧将关联读数合并后取一个整数秩、要求各秩对应下集无冲突、按[有限判据](GRAPH-ENVELOPE.md)做端点与零和校正的最优失败率记为 $F_{\rm pool}$。

沿奇偶性固定的子序列，记

$$
\begin{gathered}
 n=\lfloor N/2\rfloor,\quad \theta=N/2-n,\quad c=k\theta,\quad
 h=n-r,\quad H=k-1+c,\quad a=p/(1-p),\\
 B_N=\Pr\{\operatorname{Bin}(N,p)=h\},\quad
 P=\min_{\sum_i t_i\le H,\ t_i\in\mathbb Z}\sum_i a^{t_i}.
 \end{gathered}
$$

$c$ 为整数，$P$ 在尽量均分 $H$ 时取得。这里允许 $r$ 随 $N$ 变化。

### 1.1　只含固定图的极限问题

在点 $i$ 的关联边上取坐标，记 $V_i=\{y:\sum_{e\ni i}y_e=0\}$，令 $\mu_i$ 是 $V_i$ 上的中心正态分布，其协方差为

$$
Q_i=\operatorname{diag}(w_i)-w_i w_i^{\mathsf T},
                   \qquad w_i=(w_e)_{e\ni i}.
$$

在 $V=\prod_i V_i$ 中定义守恒流空间

$$
\mathcal L=\{z\in V:z_{ie}+z_{je}=0\quad(e=ij)\}.
$$

给 $\rho\ge0$，令

$$
\mathcal K_\rho
   =\{y\in V:\exists z\in\mathcal L,\quad y_{ie}\le z_{ie}+\rho w_e
                                            \quad\text{对全部点边关联成立}\}.   \tag{1}
$$

由于局部坐标和为零，各点松弛量 $z_{ie}+\rho w_e-y_{ie}$ 非负且总和恰为 $\rho$。所以 $\mathcal K_0=\mathcal L$，$\mathcal K_\rho$ 为线性空间加一个紧凸集，闭且随 $\rho$ 扩大。

定义

$$
\boxed{\displaystyle
 C_\rho=\inf_{f_1,\ldots,f_k}\sum_i\int a^{f_i(y)}\,d\mu_i(y),\qquad
         \sum_i f_i(y_i)\le H\quad\text{对每个 }y\in\mathcal K_\rho .}    \tag{2}
$$

每个 $f_i:V_i\to\mathbb Z$ 为有界 Borel 函数，各自只看本点。约束要求逐点成立。在 $\rho=0$ 时，若仅对乘积分布几乎处处要求，就会丢掉整个守恒流空间的约束。取常函数可知 $0\le C_\rho\le P$。

**定理一。** 若 $r\to\infty$ 且 $2r/\sqrt N\to\rho<\infty$，则

$$
\boxed{\displaystyle F^*=\frac{2B_N}{1-a}(C_\rho+o(1)),\qquad
            F_{\rm pool}=\frac{2B_N}{1-a}(P+o(1)).}                    \tag{3}
$$

$C_\rho$ 连续非减且趋于 $P$。当 $\rho>0$ 或图无割点时，$C_\rho>0$。当 $\rho=0$ 且有割点时，$C_0=0$，此时 (3) 只给出 $o(B_N)$，更小的量级见[分块公式](REGULAR-TAILS.md)。

**推论。** 只假设 $r\to\infty$ 和 $(N/2-r-Np)/\sqrt N\to\infty$，就有

$$
\frac{F^*}{F_{\rm pool}}
                                -\frac{C_{2r/\sqrt N}}P\longrightarrow0. \tag{4}
$$

事实上，沿任意子序列可进一步选取 $2r/\sqrt N$ 有有限或无穷极限。前者用 (3) 与连续性，后者用[大改写预算的整数首项](REGULAR-TAILS.md)。此式不要求 $r/\sqrt N$ 本身有极限。

式 (2) 仍是在函数间取下确界。下文及[行列式判据](FLOW-GRAM.md)给出可直接求值的情形和有理数可核验的界。

## 2　极限问题的性质

若 $0<\rho'<\rho$，把 $\rho'$ 的可行函数改成 $y\mapsto f_i(\rho'y/\rho)$ 即得到 $\rho$ 的可行函数。把正态变量乘上 $\lambda=\rho'/\rho<1$ 后，密度相对于原密度至多 $\lambda^{-\dim V_i}$。因此

$$
C_{\rho'}\le C_\rho\le
           (\rho/\rho')^{\max_i\dim V_i} C_{\rho'} .
$$

还需要一个对零点也适用的紧化步骤。给定有界可行函数，令上界为 $U\ge1$，下界至少为 $-T$，增大 $T$ 使 $-T+(k-1)U\le H$。在每个取值的原像中，选一个紧子集使各点全部未选部分的 $\mu_i$ 质量任意小。只在选出的紧集上保留原值，其余一律取 $-T$。费用增加可以任意小。含有一个默认值的组合必可行。其余组合中，函数值和大于 $H$ 的紧集直积只有有限个，均与 $\mathcal K_\rho$ 不相交，故有严格正距离。用 (1) 的松弛量表示，$\mathcal K_{\rho+\delta}$ 在 $\mathcal K_\rho$ 的 $O(\delta)$ 邻域内。因此紧化后的函数对所有足够小的正 $\delta$ 仍可行。这证明右连续性。还可将各紧子集替换成互不相交的有限个小闭盒之并，保持可行，令每个盒的边界都为零测。以下用这种版本。

对固定紧盒的直积，当 $\rho$ 足够大时取 $z=0$ 即知它包含于 $\mathcal K_\rho$。在其中用各边际条件分布独立取样，逐点有 $\sum a^{f_i}\ge P$。故 $C_\rho$ 至少为 $P$ 乘各盒质量的最小值。让盒子扩大，得到无穷处极限。对每个 $\rho>0$，取足够小的盒子同样给出严格正下界。

若 $i$ 是割点，则与一个删点分量相接的全部边在 $i$ 处的流量和必为零，因而 $\mathcal L$ 在此处的投影是 $\mu_i$ 零测的真子空间。各处通常付高门槛 $U$，只在该投影把门槛降到 $H-(k-1)U$。令 $U\to\infty$ 得 $C_0=0$。若无割点，$\mathcal L$ 在每个 $V_i$ 上投影满射。确实可以先指定 $i$ 处总和为零的流量，再在删点后的连通图用树补齐其余散度。取 $\mathcal L$ 内一个小球的均匀分布，每个投影的密度有界且支撑有界，因而均由同一有限常数乘 $\mu_i$ 控制。对这个联合分布积分，得到 $C_0$ 的严格正下界。

## 3　从临界行到局部正态分布

在任一侧，记 $X_{ie}$ 为造成该侧误差的异常标签数。例如下侧在边 $i\to j$ 上，$X_{ie}$ 数负标签，$X_{je}$ 数正标签。各点的总数 $X_i=\sum_e X_{ie}$ 都服从 $\operatorname{Bin}(N,p)$。定义

$$
d_i=X_i-h,\qquad
          Y_{ie}=\frac2{\sqrt N}\big(X_{ie}-w_e^{(N)} X_i\big).
$$

对固定整数 $d$，

$$
\Pr\{X_i=h+d\}/B_N\to a^d,\qquad
             \operatorname{Law}(Y_i\mid X_i=h+d)\ \Longrightarrow\ \mu_i. \tag{5}
$$

第一式由相邻比给出，且固定下端以上的正尾可用公比小于一的几何级数一致控制。

第二式还需一个局部版本。省略最后一个坐标，令 $l_i=\deg(i)-1$，$Q'_i$ 是对应主子阵，$\det Q'_i=\prod_{e\ni i}w_e$。设 $x$ 是一行整数，$\sum x_e=h+d$，且对有界的 $y\in V_i$ 有

$$
x_e=w_e^{(N)}(h+d)+\tfrac{\sqrt N}2y_e+O(1).
$$

则条件质量为

$$
\frac{\prod_{e\ni i}\binom{m_e}{x_e}}{\binom N{h+d}}
  =\left(\frac2{\sqrt N}\right)^{l_i}
      \frac{\exp(-\frac12\sum_e y_e^2/w_e)}
           {(2\pi)^{l_i/2}\sqrt{\prod_e w_e}}\,(1+o(1)).              \tag{6}
$$

在任意固定紧集上一致。对二项系数用 Stirling 展开，令 $t=(h+d)/N\to1/2$，各一阶项因总和固定抵消。各二阶项为 $-(x_e-m_e t)^2/(2m_e t(1-t))$，三阶余项为 $O(N^{-1/2})$。前因子由各 $m_e$ 与总数相除得到。删去末坐标后的逆阵二次型正是 $\sum_e y_e^2/w_e$。条件于总数的各坐标方差为 $(h+d)(N-h-d)w_e^{(N)}(1-w_e^{(N)})/(N-1)$，可据此截去大盒外的质量，得到 (5)。

还有两项误差。固定 $T$ 时，不同点侧的总异常数都达到 $h-T$ 的概率为 $o(B_N)$。每条边占比严格小于一，按[共用计数指数矩](REGULAR-TAILS.md)取半指数即可，重叠比主项指数小。主中位数失去保护概率也为 $o(B_N)$，因为主组至少多固定正比例且 $r=O(\sqrt N)$。

## 4　上界，怎样由函数得到一条实际规则

取 (2) 的任意近优解，按第 2 节紧化，令 $-T+(k-1)U\le H$。对两侧的每个点，接纳恰好满足

$$
d_i<f_i(Y_i)                              \tag{7}
$$

的局部标签行。由这些行各自生成局部下集，即允许的份额向量 $b_i$ 满足对某一接纳行 $x_i$ 有 $\sum_e(b_{ie}-x_{ie})_+\le r$。即使接纳行本身没有向下封闭性，这些份额仍是下集。只需证明充分大时这些下集不可能发生单侧冲突，即无法同时有 $b_{ie}+b_{je}=m_e$。

若反之，沿一列冲突对每点选择一行。由总量限制

$$
\sum_i d_i\ge c,\qquad
       k+c\le \sum_i f_i(Y_i).
$$

因此不能有默认值，所有 $Y_i$ 都在相应的固定紧集上。各 $d_i\le U-1$ 且总和有下界，故也有共同的常数下界。写 $u_{ie}=(b_{ie}-x_{ie})_+$。全体正部和至多 $kr$，有符号总和为 $kr+c-\sum d_i=kr-O(1)$。所以全体负部和为 $O(1)$，每点的正部之和都是 $r-O(1)$。

令 $z_{ie}^{(N)}=2(b_{ie}-m_e/2)/\sqrt N$。沿子序列令紧集位置和 $2u_{ie}/\sqrt N$ 收敛，固定各点所属盒及门槛。每条边两端的 $z^{(N)}$ 互为相反数，各点和趋零。又有

$$
z_{ie}^{(N)}=Y_{ie}+\frac{2u_{ie}}{\sqrt N}
                              -\frac{2r}{\sqrt N}w_e^{(N)}+o(1).
$$

故极限在 $\mathcal L$ 中，极限 $Y$ 属于 $\mathcal K_\rho$。由于盒是闭的，门槛之和仍至少为 $k+c$，矛盾。

于是可按[有限下集算法](GRAPH-ENVELOPE.md)解码。联合界、(5) 及零测的盒边界给出

$$
\limsup_N\frac{(1-a)F^*}{2B_N}
       \le (1-a)\sum_i\sum_{d=-T}^{\infty}a^d\mu_i\{f_i\le d\}
       =\sum_i\int a^{f_i}\,d\mu_i .
$$

让紧化和近优损失趋零即得上界。

## 5　下界，所有恢复器都必须支付同一费用

取任何无冲突表族，固定一侧。点 $i$ 的某个局部异常行若没有在该族出现，则它的整条事件都被排除。不同点出现的行可来自不同表。以下下界对表族一致，最后应用[任意恢复器的共同读数判据](GRAPH-ENVELOPE.md)。

若 $\rho=0$，取 $\rho'=0$，否则先取 $0\le\rho'<\rho$。固定正整数 $U$，取 $T$ 足够大使 $-T+(k-1)(U+1)\le H$。在各 $V_i$ 选一个固定大紧盒。给定 $y_i$ 和 $-T\le d\le U$，前 $l_i$ 个坐标取

$$
x_{ie}(y_i,d)=\lfloor w_e^{(N)} h+\sqrt N\,y_{ie}/2\rfloor ,
$$

最后一项补到总数 $h+d$。充分大时这些都在合法范围内。令 $f_i(y_i)$ 为该点出现过的这些 $d$ 的最大值加一。若完全没有出现，或在紧盒外，则令 $f_i=-T$。所得函数有界且可测。

**拼接。** 若对某个 $y\in\mathcal K_{\rho'}$ 有 $\sum f_i\ge k+c$，取对应的 $d_i=f_i-1$，则这些行全部出现且 $\sum d_i\ge c$。选整数 $\delta_i\le d_i$，每项不低于 $-T$，总和为 $c$。取 (1) 的流 $z$。先给每个边端指定实份额 $m_e/2+\sqrt N z_{ie}/2$。这些份额互补，点和为 $N/2$。每条边一端取整，另一端补足。再沿一棵生成树从叶到根修正，使各点的总和成为 $n+\delta_i$。由于总量一致且每点误差有界，每项只动 $O_{k,T,U}(1)$。$y,z$ 有界且边长与 $N$ 同阶，所以最终整数份额在合法范围内。

记修正后的份额为 $b_{ie}$，则

$$
b_{ie}-x_{ie}(y_i,d_i)
 \ \ge\ r w_e^{(N)}-\tfrac{\sqrt N}2\rho' w_e-O(1).
$$

当 $\rho>0$ 时，由 $\rho'<\rho$ 知右端趋于正无穷。当 $\rho=0$ 时，由 $r\to\infty$ 仍然如此。因此所有差均非负，各点合计恰为 $r+\delta_i-d_i\le r$，得到冲突。这证明 $f$ 对 $\mathcal K_{\rho'}$ 可行。

**计费。** 对盒内 $f_i(y_i)\le d\le U$ 的位置，行一定缺失。每个整数行在前 $l_i$ 个变量中的原像是边长 $2/\sqrt N$ 的小格与盒的交集。(6) 允许用该小格在盒内的正态质量作为对应条件概率下界，乘以一致的 $1-o(1)$。不要求这些随 $N$ 改变的函数具有共同的连续性。把 $d$ 从 $-T$ 加到 $U$，一侧各点所删概率之和乘 $(1-a)/B_N$ 后至少为

$$
C_{\rho'}-k a^{U+1}
                   -a^{-T}\sum_i\mu_i(\text{盒外})-o(1).
$$

对两侧同时计费，所有计入的事件都在 $X_i\ge h-T$ 内，故二阶容斥的损失为 $o(B_N)$。先取 $N\to\infty$，再扩大盒、令 $U\to\infty$，最后在需要时取 $\rho'\uparrow\rho$。这给出 (3) 的第一个等式。

**合并秩。** 取均分 $H$ 的整数 $t_i$，两侧实际秩均为 $n+t_i$，总容量为 $kN/2-1$，故总量已排除冲突。由 (5) 得相应上界。下界先将任一低于 $n-D$ 的秩单独按尾概率计，取充分大的固定 $D$ 即足够。否则每个真子集的割重为 $\Omega(N)$，均能覆盖其内部需求，所以每侧秩减一之和不得超过 $kN/2-1$。对各个总数尾概率在众数以上用离散凸性均分，再扣除交集，见[有限合并秩下界](TWO-CUT.md)。这证明第二个等式。

## 6　相容时只需固定次数的改写

称局部正态边际相容，若存在一个联合分布支撑于 $\mathcal L$，各点边际分别为 $\mu_i$。任取 (2) 的可行族，按此分布积分，便有 $\sum_i\int a^{f_i}\,d\mu_i\ge P$。因此相容时 $C_\rho=P$ 对一切 $\rho\ge0$ 成立。

**定理二。** 设局部正态边际相容。记 $\Delta$ 为简单图最大度，定义

$$
j=\lfloor H/k\rfloor,\qquad
       U=j+\left\lceil\frac a{1-a}\right\rceil,\qquad
       r_0=kU+\Delta-1 .
$$

对任何 $r\ge r_0$ 且 $(N/2-r-Np)/\sqrt N\to\infty$ 的序列，都有 $F^*/F_{\rm pool}\to1$。这是一个充分门槛，可以比实际分界大。公式只用图的点数、最大度、总量奇偶和异常概率。相容性的等价半正定条件及一批直接适用的图见[守恒流矩阵判据](FLOW-GRAM.md)。

**证明。** $r\to\infty$ 已由 (4) 处理。其余由抽子序列只需处理固定 $r\ge r_0$。这时第 5 节的拼接步骤要改用生成树。固定一棵生成树。在点 $i$ 到树邻点的边上预留 $U$ 乘删去该边后对侧的顶点数，记为 $b_{ie}$，其他边取零。每点预留总数为 $(k-1)U$。对非空真子集 $S$，

$$
\sum_{i\in S,\ e\in\partial S,\ e\ni i} b_{ie}
                                         \ge (k-|S|)U .               \tag{8}
$$

对每个外点，从 $S$ 中任一点沿树走向该外点，第一次离开 $S$ 的边就已为它预留了 $U$。

取相容的联合分布中的流 $z$。令 $q_{ie}=m_e/2+\sqrt N z_{ie}/2$。充分大的固定紧盒内，构造局部行时先在每个坐标用 $\lfloor q_{ie}\rfloor-b_{ie}$。此时每点总数至少为 $n-\deg(i)+1-(k-1)U\ge h+U$。把最后一项减小到总数 $h+d$，其中 $-T\le d\le U$，$T$ 仍满足第 5 节的条件。由于 $r$ 固定，这仍是 (6) 的格点，前 $l_i$ 个坐标按同样大小的格子划分。

若 $\sum f_i\ge k+c$，则所有选中的 $d_i=f_i-1$ 都能出现。每条边两端还缺的份额 $g_e=m_e-x_{ie}-x_{je}$ 非负。由 $q$ 在各点的和是 $N/2$ 及 (8)，

$$
\begin{aligned}
 \sum_{e\in E(S)}g_e
   &= |S|r-\sum_{i\in S}(d_i-\theta)
                 -\sum_{i\in S,\ e\in\partial S,\ e\ni i}(q_{ie}-x_{ie})\\
   &\le |S|r+(k-|S|)(U-\theta)-(k-|S|)U
    \le |S|r .
 \end{aligned}
$$

用到了 $\sum d_i\ge c$ 及 $d_i\le U$。全体顶点的情形由总量直接给出。按[整数流判据](GRAPH-ENVELOPE.md)，可把全部 $g_e$ 分给两端而每点用量至多 $r$，仍矛盾。

最后不能让 $U$ 趋于无穷，因为 $r$ 已经固定。把每点能出现的行向下封闭，仍然不会增加允许份额集合。对固定的 $z_i$，增加 $d$ 只增加最后一个坐标。因此若 $f_i\le U$，可对全部 $d=f_i,\ldots,M$ 计入必删行，其中 $M>U$ 为任意固定数。若 $f_i=U+1$ 暂不计费。直线

$$
L(t)=a^j[1-(1-a)(t-j)]
$$

在全部整数处不超过 $a^t$，并满足 $L(U+1)\le0$。故每点的计费因子至少为 $L(f_i)-a^{M+1}$。沿相容流逐点有 $\sum_i L(f_i)\ge P$，因为斜率为负、$\sum f_i\le H$，且均分 $H$ 时在直线上取等。盒外仍可用默认值 $-T$，扣去有界损失。按第 5 节的格点计费，再让盒扩大和 $M\to\infty$，得到匹配下界。证毕。

例如 $p=1/10$、$N$ 偶数时 $r_0=k+\Delta-1$。在单环中[更精确的特别分界](EDITED-RING.md)可低至 $\lceil(k-2)/9\rceil$。一般定理没有把这个特别值当作所有图的必要门槛。
