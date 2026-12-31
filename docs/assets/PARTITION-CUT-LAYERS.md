# 什么时候完整秩层同时对所有规则渐近最优

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-p)　·　[A33　分拆、区分与匹配极值](../five-research/A.md#a33)

[模型和尺度](PARTITION-CUT-PRODUCT.md) · [分层链工具](PARTITION-CUT-GUARDS.md) · [使用说明](PARTITION-CUT-GUIDE.md)

## 1　判别量只需排序

独立坐标的入选概率为 $p_i\in[0,1]$，$K$ 为总秩，$\mu=\mathbb E K$，$\sigma^2=\operatorname{Var} K>0$，$q_j=\Pr(K=j)$。每个入选集合 $Y$ 可自行标记至多 $z$ 个点 $T_Y\subseteq Y$。在 $[T_Y,Y]$ 内，要求入选链的秩集都属于给定的整数集族 $\mathcal I$。规则平移不变、对取子集封闭，且允许单点。记最优概率为 $A$，只取若干完整秩层的基准为

$$
R=\max_{S\in\mathcal I}\sum_{i\in S}q_i .
$$

这里基准始终指选择本身为一个允许模式的所有层，不给不合规的秩集增加标记。定义

$$
\boxed{\displaystyle \rho=\frac1{\sigma^2}
       \max_{\substack{0\le t_i\le p_i\\\sum t_i\le z\sigma}}
                    \sum_i (1-p_i)t_i.}                                \tag{1}
$$

从最小的 $p_i$ 开始依次装入预算 $z\sigma$，最多一项只装一部分。装入的方差占比就是 $\rho\in[0,1]$。与[断点上界](PARTITION-CUT-PRODUCT.md)的 $\Xi$ 相比，这里预算多了一个标准差因子。

**定理。** 对任何 $\sigma\to\infty$ 的实例序列，下列四个条件等价。

1. $\rho\to0$。
2. 所有上述规则一致地满足 $A/R\to1$，即 $\sup_{\mathcal I}(A/R-1)\to0$。
3. 只要求每个指定区间中没有两个可比的入选集合时，$A/\max_j q_j\to1$。
4. 对每个固定 $\epsilon>0$，满足 $z(1-p_i)\ge\epsilon\sigma$ 的坐标合计只占总方差的 $o(1)$。

第 3 条也可以换成任何一个给定的限高序列 $1\le h\le M\sigma$，其中 $M$ 固定。这里的限高指指定区间内每条链至多有 $h$ 个事件。此时基准 $R$ 是最重的 $h$ 个连续层的概率和。更具体地，$\sigma$ 充分大时有

$$
\begin{aligned}
      0\le A/R-1&\le C\rho &&(\rho\le1/2,\ \text{所有规则}),\\
          A/R-1&\ge c_M\rho^2-C_M/\sigma^2
                            &&(1\le h\le M\sigma,\ \text{限高规则}).
 \end{aligned}                                                          \tag{2}
$$

$C$ 是绝对常数，$c_M>0,C_M$ 只与 $M$ 有关。这里没有把 (2) 的两种收敛速度视为相同。

条件 1 与 4 等价可直接看出。把 4 中的坐标集记为 $E_\epsilon$。若 $\sum_{i\in E_\epsilon}p_i>z\sigma$，则 $\rho\ge\epsilon$。否则 $\rho\ge\sigma_{E_\epsilon}^2/\sigma^2$。相反，其余坐标无论如何分配份额，至多向 (1) 贡献 $\epsilon$。$z=0$ 时两条恒成立。以下证明 (2)，它也给出余下的两方向。

## 2　几个概率估计

以下常数都一致于坐标的个数与各自的概率，包括确定坐标。对任一伯努利和的概率列 $u$，若标准差 $s\ge1$，延拓到全体整数，记 $\Delta u_j=u_{j+1}-u_j$，则

$$
\|\Delta^a u\|_\infty\le C_a s^{-a-1}\quad(a=0,1,2),
        \qquad \|\Delta u\|_1=2\|u\|_\infty .                           \tag{3}
$$

第二式由单峰性。第一式直接取生成多项式在单位圆上的系数。每个因子的模平方是 $1-4p(1-p)\sin^2(t/2)$，故乘积模至多为 $e^{-2s^2t^2/\pi^2}$，$|t|\le\pi$。每做一次差分多乘一个模至多为 $|t|$ 的因子。积分并令 $v=st$ 即可。

固定 $B$，$\sigma$ 充分大时，

$$
|j-\mu|\le B\sigma\Longrightarrow
                     q_j\ge c_B/\sigma.                              \tag{4}
$$

为自足起见，给各坐标换概率 $p_i(t)=p_i e^t/(1-p_i+p_i e^t)$。新均值的导数是新方差，在 $[e^{-|t|}\sigma^2,e^{|t|}\sigma^2]$ 内。因此存在 $|t|\le 3B/\sigma\le1$ 使新均值恰为 $j$。记新秩分布为 $u$。对数凹性与均值为整数给出 $\log u_j\ge\sum u_i\log u_i$。令 $v_i=e^{-|i-j|/\sigma}$，对支撑上 $v_i/u_i$ 用 Jensen 不等式，有

$$
-\sum u_i\log u_i
     \le\log\sum_i v_i+\sum_i u_i|i-j|/\sigma
     \le\log(1+2\sigma)+\sqrt e .
$$

故 $u_j\ge c/\sigma$。再用 $q_j=u_j\,\mathbb E[e^{tK}]e^{-tj}\ge u_j e^{t(\mu-j)}$，就有 (4)。

记 $b(l)$ 为长度 $l$ 的连续整数区间内可选的最大秩数，取 $l=\lceil\sigma\rceil$。把最优模式平移到 $|j-\mu|\le2\sigma$ 附近，至多 $4\sigma+l$ 个平移覆盖该区间的每个点 $b(l)$ 次，区间有至少 $3/4$ 的质量。因此 $R\ge b(l)/(8\sigma)$。如果另一个伯努利和的标准差至少为 $c\sigma$，那么它的最优模式质量也至多为 $C_c R$。事实上把整数分成长度 $l$ 的块，每块至多有 $b(l)$ 个点，所有块的最大概率之和至多为 $1/l+\|\Delta u\|_1$。此处及下文可以平移模式，若超出实际支撑则截去多余部分。

## 3　冻结一段坐标，仍能比较原来的完整层

取 (1) 依次装入时全部装满的前缀 $U$，其余记为 $V$，总秩写作 $K_U+K_V$。在 $\rho\le1/2$ 时

$$
\sigma_V^2\ge\sigma^2/2,\qquad
 z\max_{i\in V}(1-p_i)\le \rho\sigma .
$$

第二式因为预算用完且所有已装入部分的单位收益都至少为这个最大值。先固定 $U$ 上的实际抽样，限制到其余坐标。标记与 $V$ 取交即可，秩只差一个平移。由[非均匀抽样的式 (6)](PARTITION-CUT-PRODUCT.md)，在每个这样的子立方体内

$$
A_{\rm sub}\le (1+C\rho)R_V ,
$$

其中 $R_V$ 为 $K_V$ 的最优完整层质量。

需要把 $R_V$ 和 $R$ 比到相对误差 $O(\rho)$。取 $K_V$ 的最优模式 $S$，记 $F(t)=\Pr(K_V\in S+t)$。把 $V$ 的独立坐标分成三组，每组方差至少为 $\sigma^2/8$，逐个累加到门槛两次再将余下坐标单列即可，因为单项方差至多 $1/4$。记三组秩分布为 $u,v,w$。卷积的两个差分可各作用在一组上，故由 (3) 及 §2 末的比较

$$
\|\Delta^2F\|_\infty
       \le\|\Delta u\|_1\|\Delta v\|_1\sup_t\Pr_w(S+t)
       \le CR/\sigma^2 .
$$

由于 $F(0)=R_V$ 为最大值，$F(0)-F(\pm1)$ 都不超过此界。向两边求和得到 $F(t)\ge R_V-CRt^2/\sigma^2$，$t$ 为任意整数。取离 $\mathbb E K_U$ 最近的整数 $d$。因 $K_U$ 取整值，$(d-\mathbb E K_U)^2\le\operatorname{Var} K_U$。试取模式 $S+d$，可得

$$
R\ge \mathbb E F(d-K_U)\ge R_V-2CR\,\sigma_U^2/\sigma^2 .
$$

合并两步给出 (2) 的上界。固定坐标的方式允许标记依赖所有坐标。

## 4　用两段秩根据输入切换，证明逆向

对限高 $h$，由单峰性可取含众数 $m$ 的最重连续段 $[a,b]$，$b-a+1=h$。切比雪夫不等式给出距均值至多 $2\sigma$ 的一个点，其概率至少为 $3/(20\sigma)$。从这个点到众数之间的每个点概率都不低于它，故 $|m-\mu|\le9\sigma$。整个区间及其向右平移至多 $\sigma$ 的副本都在 (4) 的适用范围，只需取 $B=M+11$。

仍用 §3 的 $U$，此处允许 $\rho>1/2$ 并允许装满全部坐标。记 $u=\mathbb E K_U$。最多漏掉一个坐标的部分份额，所以

$$
\rho\sigma^2-1/4\le\sigma_U^2\le u\le z\sigma .
$$

以下先假定 $\rho\sigma$ 大于某个仅依赖 $M$ 的常数。这个常数在证明中可以增加。若该假定失效，增大 (2) 的 $C_M$ 就由 $A\ge R$ 得到结论。

### 4.1　在相邻层之间，足够多的删点落在典型的 $U$ 上

记 $P_k$ 为秩为 $k$ 的条件分布。取 $|k-\mu|\le B\sigma$，独立抽 $X\sim P_k$ 和 $V'\sim P_{k-1}$，再从 $X\setminus V'$ 中均匀删一点，得到 $X^-\sim P_{k-1}$，见[下降链](PARTITION-CUT-PRODUCT.md)。对于任一 $0<p_i<1$，给定 $i\in X,\ i\notin V'$ 后，其余两组独立样本都服从去掉 $i$ 后的第 $k-1$ 层。该条件本身有至少 $c_M p_i(1-p_i)$ 的概率，因为去掉 $i$ 后的 $q^{(-i)}_{k-1}$ 由 (4) 仍至少为 $c_M/\sigma$，而 $q_k,q_{k-1}\le C/\sigma$。删一两个坐标只改变有界的均值和方差，这里可将 (4) 的窗口常数略增。

在此条件下，存在只依赖 $M$ 的常数 $D_0\ge1$，使得以至少 $1/2$ 的概率同时有

$$
|K_U(X)-u|\le D_0\sigma,\qquad |X\setminus V'|\le D_0\sigma^2 . \tag{5}
$$

下面给出两项矩估计。

* 其余坐标中任一 $j$ 的占用与空缺概率分别至多为 $C_M p_j$、$C_M(1-p_j)$。只需在条件概率中用 (3) 控制分子里的秩质量，用 (4) 控制分母。两份样本独立，故差集期望至多 $1+C_M\sigma^2$。
* 把 $i$ 以外的坐标分成两组，各有至少 $\sigma^2/3$ 的方差。条件于两组总秩 $k-1$ 后，任一组的每个取值概率相对于未条件化的乘积概率放大至多 $C_M$ 倍。因为另一组的最大秩概率至多 $C/\sigma$，分母至少 $c_M/\sigma$。将此比较用在各组中属于 $U$ 的坐标和偏离原均值的平方，再加坐标 $i$ 的有界变化，得条件二阶矩 $\mathbb E[(K_U(X)-u)^2]\le C_M\sigma^2$。

马尔可夫不等式和并集界给出 (5)。当 $i\in U\cap(X\setminus V')$ 且 (5) 成立时，删到它的概率至少 $1/(D_0\sigma^2)$。对 $i\in U$ 求和，有

$$
\Pr\big(K_U(X^-)=K_U(X)-1,\ |K_U(X)-u|\le D_0\sigma\big)
       \ge c_M\sigma_U^2/\sigma^2\ge c'_M\rho .                       \tag{6}
$$

### 4.2　用少数保留点切换

取 $\ell=\lfloor u/(8D_0\sigma)\rfloor$。上面对 $\rho\sigma$ 的假定可使 $u\ge16D_0\sigma$，所以 $1\le\ell\le z$。令 $N=\binom{\lfloor u\rfloor}\ell$，将 $U$ 内每个 $\ell$ 元组独立涂色，涂色概率为 $1/N$。若 $X$ 含至少一个涂色组，令 $J(X)=1$，否则令 $J(X)=0$。每个输入的 $J$ 都能由至多 $z$ 个点在其下方固定。值为 1 时保留任一涂色组，值为 0 时取空标记。

对固定输入，概率 $g(t)=\Pr(J(X)=1\mid K_U(X)=t)$ 只需对涂色取平均，有

$$
g(t)=1-(1-1/N)^{\binom t\ell}.
$$

当 $|t-u|\le D_0\sigma$ 时，$g(t)-g(t-1)\ge c_M/\sigma$。事实上 $\binom t\ell/N$ 有绝对常数的上下界。相邻二项式之比为 $t/(t-\ell)$，沿这段区间每步对数至多 $4\ell/u$，步数至多 $D_0\sigma+2$。再用 $\binom t\ell-\binom{t-1}\ell=(\ell/t)\binom t\ell$ 及 $\ell/t\asymp 1/(D_0\sigma)$。函数 $x\mapsto1-(1-1/N)^{Nx}$ 在上述有界正区间上导数有一致正下界，$N\ge2$。区间外 $g$ 也非减。

记 $g_k=\mathbb E_{P_k}g(K_U(X))$。将 (6) 代入下降链上的差分，得到

$$
g_k-g_{k-1}\ge c_M\rho/\sigma                  \tag{7}
$$

在所需的中央区间全部成立。

### 4.3　完整层的损失是二次的，切换的收益有一次项

选整数 $1\le d\le\sigma$。当 $J=0$ 时收取 $K\in[a,b]$，当 $J=1$ 时收取 $K\in[a+d,b+d]$。保留上述标记后，值 $J$ 不变，故每个受限区间都满足限高。相对完整层的期望增量为

$$
\sum_{j=0}^{d-1}\big(q_{b+1+j}g_{b+1+j}-q_{a+j}g_{a+j}\big).
$$

第一部分用 $q_{b+1+j}(g_{b+1+j}-g_{a+j})$，由 (4)、(7) 每项至少 $c_M\rho h/\sigma^2$。余下部分的绝对值至多 $|q_{b+1+j}-q_{a+j}|$。令 $f(j)=q_{b+1+j}-q_{a+j}$，最优性给出 $f(-1)\ge0\ge f(0)$，由 (3) 有 $|\Delta f(j)|\le Ch/\sigma^3$。所以总增量至少为

$$
c_M \rho hd/\sigma^2-C hd^2/\sigma^3 .
$$

选 $d=\lfloor\delta_M \rho\sigma\rfloor$，其中 $\delta_M$ 是充分小的正常数，必要时增加 $\rho\sigma$ 的下限。由于 $R\le Ch/\sigma$，相对增量至少为 $c'_M\rho^2$。固定一次不差于期望的涂色便给出所需确定族。这证明了 (2) 和 §1 的全部等价关系。

## 5　应用和边界

* **加点至少增长 1 的实函数。** 允许每个输入的预测中心由至多 $z$ 个保留点在下方固定。若误差半宽为 $a$，取 $h=\lfloor2a\rfloor+1\le M\sigma$。此时常数中心与 $G(X)=|X|$ 所得基准就是 $R$。上界用限高，下界把 §4 两段的中点当作预测值，仍取 $G(X)=|X|$。所以最优命中概率与 $R$ 之比趋于 1 也恰好等价于 $\rho\to0$。
* **同一偏置。** $\rho=\min(1,z(1-p)/\sigma)$。在 $p$ 固定于 $(0,1)$ 时，临界量级是 $\sqrt n$。这回答的是完整层能否保住一阶常数。若问题只问密度趋不趋于零，限高固定时由[尺度公式](PARTITION-CUT-PRODUCT.md)可知临界量级是 $n$。
* **仅靠单次断点界会漏掉的例子。** 取整数 $r\to\infty$，令 $z=r$。有 $4r$ 个坐标概率 $1/2$，另有 $r^4$ 个坐标概率 $1-r^{-2}$。此时 $\sigma^2=r^2+r-1$，$\Xi=r/2$，直接用 $\Xi/\sigma$ 不能给出相对误差消失。预算增至 $z\sigma$ 时，前一组贡献 $r$，后一组至多贡献 $\sigma/r$，所以 $\rho=O(1/r)$。
* **为什么限制 $h/\sigma$。** 若 $h/\sigma\to\infty$，切比雪夫不等式已经给出 $R\to1$，不必对标记施加任何条件。这不影响对所有规则一致的判别，因为其中包括限高一。

[乘积测度的普通 LYM 链](https://arxiv.org/pdf/2509.01160#page=2) 是已有工具。这里进一步研究每个事件自选标记后的完整层相对损失。上述证明只用有限分布与有限集合，不需要假设坐标概率一致远离端点。

## 6　每个坐标费用不同，甚至同时受几种预算限制

把“至多保留 $z$ 个点”改成 $\sum_{i\in T_Y}c_i\le1$，其中 $c_i\ge0$ 可以任意。此时只要把 (1) 和 $\Xi$ 中的约束换成

$$
\sum_i c_i t_i\le \sigma,\qquad
              \sum_i c_i t_i\le 1
$$

分别得到 $\rho_c$ 和 $\Xi_c$，§1 中条件 1、2、3 仍等价，(2) 仍成立。相应的第 4 条可以写成

$$
\max_{U:\,\sum_{i\in U}p_i c_i\le\sigma}\frac{\sigma_U^2}{\sigma^2}
                          \longrightarrow0 .                          \tag{8}
$$

**换句话说，完整层是否同时有效，只须看平均保留费用不超过一个标准差的那些坐标集，能否携带不可忽略的一部分总方差。**

证明时按 $(1-p_i)/c_i$ 从高到低装入，免费者优先，确定坐标可忽略。只有一个坐标可能只装入一部分，它的方差至多 $1/4$。这证明了 (8) 的等价性。[断点证明](PARTITION-CUT-PRODUCT.md) 中的 $T(X)$ 换成预算内的最大 $(1-p_i)$ 和，最后一行背包估计换成

$$
T(X)\le a+\sum_{i\in X}(1-p_i-a c_i)_+,\qquad
 \Xi_c=\min_{a\ge0}\bigg(a+\sum_i p_i(1-p_i-a c_i)_+\bigg).
$$

故断点结论仍成立。取已完全装入的 $U$，当 $\rho_c\le1/2$ 时预算必然用完，未装入部分任一点满足 $1-p_i\le\rho_c\sigma c_i$。再按 §3 冻结 $U$ 即得上界。

逆向需要改动 §4.2 的抽样。取完全装入的 $U$，删去 $c_i>1/2$ 的坐标。这一步损失的方差不超过 $2\sigma$，因为相应的 $\sum p_i\le 2\sum c_i p_i$。在 $\rho_c\sigma$ 充分大时仍有 $\sigma_U^2\ge\rho_c\sigma^2/2$。对 §4.1 的每个条件 $i\in X\setminus V'$，在 (5) 中多要求

$$
\sum_{j\in U\cap X} c_j\le D_0\sigma .
$$

条件期望至多 $1/2+C_M\sum_{j\in U}p_j c_j\le1/2+C_M\sigma$，所以增大 $D_0$ 后三项仍以至少 $1/2$ 的条件概率同时成立。

沿用 $\ell$ 与 $N$，这次只对总价至多 1 的 $\ell$ 元组着色。对一个给定 $X$，记合格组数为 $a(X)$，命中概率变为 $1-(1-1/N)^{a(X)}$。它仍然单调。满足三个条件且实际删到 $i\in U$ 时，记 $t=|U\cap X|$。包含 $i$ 的组中，均匀选其余 $\ell-1$ 点，平均额外费用至多

$$
\frac{\ell-1}{t-1}D_0\sigma\le 1/4.
$$

因 $c_i\le1/2$，至少一半的组付得起。所以 $a(X)-a(X^-)\ge\binom{t-1}{\ell-1}/2$，而 $a(X)\le\binom t\ell\le C N$。原来对命中概率差的 $c_M/\sigma$ 下界仍成立。$g_k$ 改为在第 $k$ 层平均这个新概率，(7) 及其后的计算不变。这也涵盖坐标价格趋于无穷或零的情形。

### 同时受 $r$ 项限制

第 $j$ 项的价格为 $c_{ij}\ge0$，要求每一项都满足 $\sum_{i\in T_Y}c_{ij}\le1$。记

$$
\rho_*=\frac1{\sigma^2}
        \max\left\{\sum_i(1-p_i)t_i:0\le t_i\le p_i,\
                       \sum_i c_{ij}t_i\le\sigma\ (1\le j\le r)\right\}.
$$

始终有

$$
\begin{aligned}
   A/R-1 &\le C\rho_* &&(\rho_*\le 1/4,\ \text{所有规则}),\\
   A/R-1 &\ge c_M(\rho_*/r)^2-C_M/\sigma^2
                                 &&(1\le h\le M\sigma,\ \text{限高}).
 \end{aligned}
$$

上界用有限线性规划对偶。存在 $\lambda_j\ge0$，记 $d_i=\sum_j\lambda_j c_{ij}$，使

$$
\rho_*\sigma^2=\sigma\sum_j\lambda_j+
                                    \sum_i p_i(1-p_i-d_i)_+.
$$

固定所有 $1-p_i>2d_i$ 的坐标，损失方差至多 $2\rho_*\sigma^2$。其余坐标上每个合法标记的 $\sum(1-p_i)$ 都至多 $2\sum\lambda_j\le2\rho_*\sigma$，故直接用[式 (9) 的断点平均](PARTITION-CUT-PRODUCT.md)及 §3 即可。下界把单一价格取成 $\sum_j c_{ij}$，一个单预算合规组满足原来全部限制。将最优份额除以 $r$ 后又满足合并预算，所以单预算的 $\rho_c\ge\rho_*/r$。

因此预算项数有固定上限时，可以对每一项同时要求 (8) 中的费用界，依旧得到必要充分条件。理由是在分数规划的一个极点上，至多 $r$ 个坐标没有到达自己的上下限，删去它们至多损失 $r/4$ 的方差。若项数无界，上面的两条定量不等式仍有效，不能把其中的 $r$ 直接省掉。
