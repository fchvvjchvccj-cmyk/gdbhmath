# 多重并集的精确极值与稳定性

整理　**Le Cao**　·　[首页](../../README.md) · [总索引](../README.md) · [A41　分拆、区分与匹配极值](../five-research/A.md)

[已通过 Lean 检查的极值与系数 2 稳定性](PARTITION-CUT-UNION-STABILITY.md) · [任意大小与权重的推广](PARTITION-CUT-WEIGHTED-UNION.md) · [扩大到系数 16](PARTITION-CUT-UNION-16.md) · [数学资产](../MATH-ASSETS.md) · [工具选择](PARTITION-CUT-GUIDE.md) · [独立复核记录](../worklog/2026-12-28-partition-cuts.md)

## 1　结论和已有工作的分界

设 $n>q\ge k\ge1$，$s\ge2$ 都是整数。$\mathcal F\subseteq\binom{[n]}k$ 满足 $U(s,q)$，指任取 $s$ 个成员，允许重复，并集大小至多 $q$。写

$$
w=n-q,\quad A=\frac{sk}{q},\quad
 J=\left\lfloor\frac{q-k}{s-1}\right\rfloor,\quad
 p_j=q-sj,\quad W_j=w+sj,\qquad 0\le j\le J .
$$

设 $\mathcal M_j(P)=\{X\in\binom{[n]}k: |X\setminus P|\le j\}$，其中 $|P|=p_j$。省略 $P$ 时取 $[p_j]$。以下二项式下标越界时取零。

**定理 1（纸面证明）。** 若 $sk\ge64q$，则

$$
\boxed{\displaystyle
 \max_{\mathcal F:\,U(s,q)}|\mathcal F|
 = M := \max_{0\le j\le J}\ \sum_{b=0}^j
           \binom{p_j}{k-b}\binom{W_j}{b}.}                         \tag{1}
$$

恰好取等的族为所有达到最大值的 $\mathcal M_j(P)$，包括全部坐标置换。无需约束 $n/(sk)$，也无需把 $s,k,n-q$ 的任何一个固定。每个候选的上界来自 $p_j+sj=q$，且 $p_j\ge k-j>0$。

**定理 2（压缩后的稳定性）。** 在同一范围内，若 $\mathcal F$ 已左压缩，则存在 $j$ 使

$$
|\mathcal F\mathbin{\triangle}\mathcal M_j|\le 3(M-|\mathcal F|).
                                                                    \tag{2}
$$

当 $|\mathcal F|\ge M/2$ 时，可选 $j$ 使 $\mathcal F$ 在 $\mathcal M_j$ 外的成员不到 $10^{-5}M$。如果在外确有成员，则 $\mathcal M_j$ 内的缺席数超过在外数的两倍。这里的近似结论只对压缩后的族断言，取等分类则对原族成立。

**来历。** [Frankl 与 Kupavskii 的 Conjecture 2](https://arxiv.org/pdf/1901.09278#page=3) 给出了 (1) 的一般候选。其记号为 $r=k-J,\ p=p_J$，把其指标 $i$ 换成 $J-j$ 即得 (1)。本文证明其中 $A\ge64$ 的部分，未解决全部参数。特别在 $q=sk-1$ 附近这里的假设失效。即便 $k/q$ 很小，只要 $s$ 相应增大，仍可使用。

取补集，令 $K=n-k,\ t=n-q$，得到 $s$ 重 $t$ 交的 $K$ 一致族。此时 [Ma 的定理 1.2、1.3、1.4](https://arxiv.org/pdf/2612.29659#page=2) 分别有附加范围，其中定理 1.2 在并集记号下要求 $n\le sk$ 和 $2k\ge q-s+3$。例如 $s\ge256,\ q=4k,\ n=sk$ 且 $k$ 相对 $s$ 充分大，(1) 适用，$K=(1-1/s)n$，超过这三个定理各自给出的范围。另见 [Kupavskii、Shubin 的定理 1.1(ii)](https://arxiv.org/pdf/2612.36093#page=2)，其一致族条件也要求 $2k\ge q-s+3$。本文不把已有候选、左压缩或随机游走观点计作新贡献。下面的证明以一个边界的局部偏差控制所有其他边界，随后按例外成员的局部拥挤程度调整它参与的次数。对文献范围的比较不构成全球优先权确认。

## 2　把所有选择变成一个整数最小值

在某行 $X$ 中，若 $a<b,\ b\in X,\ a\notin X$，就尝试把 $b$ 换成 $a$。仅在新行还不属于族时执行。同一对坐标在所有行同时执行，保持基数和 $U(s,q)$。事实上若压缩后有一组行的并变大了，必有新添的 $a$ 且仍保留 $b$，对应的原行均不含 $a$。其中保留 $b$ 的原行既然没变，它换成 $a$ 的版本也在原族。用这个版本替换该原行，靠一个确实移动过的原行保住 $b$，便在原族得到同样大的并。每次非空压缩都减少全部坐标之和，故可达到左压缩族。其中任一行按递增顺序逐项减小后得到的同大小集合都在族中。

记

$$
E_X(r)=|X\setminus[r]|,\qquad h_X(r)=r+s E_X(r)-q,\qquad 0\le r\le n.
$$

下文的前缀、位置、长度和次数均取整数。左压缩族满足 $U(s,q)$ 当且仅当，对每组允许重复的 $X_1,\ldots,X_s$ 有

$$
\min_r\left(r+\sum_{a=1}^s E_{X_a}(r)\right)\le q
 \quad\Longleftrightarrow\quad
 \min_r \sum_{a=1}^s h_{X_a}(r)\le0.                               \tag{3}
$$

**证明。** 只看这些行及其逐项减小版本。每个行元素 $x$ 设一个独立位置，右侧数字 $1,\ldots,x$ 均可分给它。可覆盖的不同数字数目至多是左边第一个最小值。反过来，二部图的最小点覆盖恰为该值。取右侧 $[r]$ 以及所有 $x>r$ 的位置是点覆盖。任一覆盖若右侧包含的最长初段为 $[r]$，就必须选择所有 $x>r$ 的位置。由二部图匹配定理取一个等大的匹配。逐行把已配到的数字保留，再补最小的未用数字至满 $k$ 个。设原行第 $a$ 个数字为 $x_a$。保留数字中大于 $x_a$ 的至多 $k-a$ 个，且 $x_a\ge a$，故补齐后至少有 $a$ 个数字不超过 $x_a$。新行在族中，覆盖了全部匹配数字。这也证明了 (3) 的必要性。充分性直接由并集上界得到。$\square$

**另一证明，已用 Lean 检查。** 在所有逐行减小的可能结果中先最大化并集，再最大化所有行的坐标之和。记最优各行为 $Y_i$，令 $r+1$ 为第一个未覆盖的点。任一大于 $r+1$ 的点都至多被一行覆盖，否则可把一份移到空位来增大并集。如果某行 $E_{Y_i}(r)<E_{X_i}(r)$，可把 $Y_i$ 在 $[r]$ 内最大的点移到 $r+1$，仍逐项不超过 $X_i$。此举至多丢一个原点，又补入一个新点，并集不减而坐标和变大，矛盾。故最优并集恰有 $r+\sum_i E_{X_i}(r)$ 个点。形式版 max_min 和 limited_iff 坐标从零计数，用任意有限指标类型，允许各行长度不同。

令 $\mathcal V_j=\{X:E_X(p_j)=j\}$，大小为 $V_j=\binom{p_j}{k-j}\binom{W_j}j$。对 $X$ 重复 $s$ 次用 (3)，存在 $r$ 使 $r+s E_X(r)\le q$。置 $b=E_X(r)$，则 $k-b\le r\le p_b$，故 $b\le J$ 且 $X\in\mathcal M_b$。在所有包含 $X$ 的候选中取下标最小者 $j$，必有 $E_X(p_j)=j$，否则可改用 $j-1$。因此

$$
\mathcal F\subseteq\bigcup_{j=0}^J\mathcal V_j .  \tag{4}
$$

这些层允许重叠，下面始终只对上界作并合估计。

## 3　只保留外部稀疏的层

在 $\mathcal V_j$ 上均匀取一行，内部与外部是两个独立的无放回样本。记

$$
\lambda_j=(k-j)/p_j,\qquad \delta_j=j/W_j .
$$

$\lambda_j$ 随 $j$ 非减，$\lambda_j\ge A/s$，所有 $\delta_j\le1/s$。称 $j$ 为常用下标当且仅当 $w\ge sj e^{5A/8}$。常用下标构成包含零的初段，且 $s\delta_j\le e^{-5A/8}$。

非常用的 $j$ 满足

$$
V_j\le e^{-Aj/4} V_0.                         \tag{5}
$$

事实上，$\binom{p_j}{k-j}/\binom qk$ 是均匀 $k$ 元子集包含指定 $j$ 点、避开另 $(s-1)j$ 点的概率。先要求包含，再要求避开，上界为

$$
(k/q)^j\exp\left(-\frac{k-j}{q-j}(s-1)j\right).
$$

因 $(s-1)j\le q-k$，有 $(s-1)(k-j)/(q-j)\ge A-1$。再乘 $\binom{W_j}j\le(eW_j/j)^j\le(2es e^{5A/8})^j$，每单位 $j$ 的对数上界为 $2+\log(2A)-3A/8\le-A/4$，最后一步用 $A\ge64$。此处保留了指定点必须入选的因子，因而不需 $A$ 随 $\log s$ 增大。对数均为自然对数。

## 4　同时控制任意多层

在 $\mathcal V_j$ 上给每行赋值

$$
R_j(X)=\max_{0\le r\le n}
       \left(\frac78|r-p_j|-h_X(r)\right)\ge0 .
$$

对常用下标和 $D>0$ 有

$$
\Pr_{\mathcal V_j}[R_j\ge D]\le3 e^{-AD/(2s)} .   \tag{6}
$$

为证明它，记 $Z(u)$ 是内部最后 $u$ 个位置中的命中数，$B(u)$ 是外部最前 $u$ 个位置中的命中数。两侧待取最大值分别为 $15u/8-sZ(u)$ 和 $sB(u)-u/8$。对内部任意长度 $v$，有

$$
\mathbf E\,16^{-Z(v)}
             \le(1-15\lambda_j/16)^v
             \le e^{-15\lambda_j v/16}.                              \tag{7}
$$

一种初等证明是在这 $v$ 个位置中独立地以概率 $15/16$ 作标记。左边是标记全未命中的概率。给定标记位置后，若标了 $a$ 个，全未命中的概率至多 $(1-\lambda_j)^a$。

内部若在 $Z(u)=z$ 时达标，则 $v=\lceil8(D+sz)/15\rceil\le u$ 且 $Z(v)\le z$。对 (7) 使用马尔可夫不等式，再对 $z\ge0$ 求和，得上界

$$
\frac{e^{-AD/(2s)}}{1-16e^{-A/2}} .
$$

外部若在 $B(u)=z$ 时达标，则 $z\ge\max(1,D/s)$ 且 $u\le 8sz$。最前 $\min(W_j,8sz)$ 个位置至少命中 $z$ 个的概率至多 $(8es\delta_j)^z\le e^{-Az/2}$。几何求和再与内部相加给出 (6)。整个估计是按命中次数求和，常数没有随位置总数放大。

现设 $|\mathcal F|\ge M/2$。由 (4)、(5) 可从 $X\in\mathcal F\cap\mathcal V_j$、$j$ 常用的所有配对中，选取一个使 $R_j(X)$ 最小的配对，固定这个 $j$。对另一常用层的 $Y\in\mathcal F\cap\mathcal V_l$，在 (3) 中放 $\lfloor s/2\rfloor$ 份 $X$，其余为 $Y$。两者的偏差均不超过 $R_l(Y)$。由三角不等式，

$$
R_l(Y)\ge\frac78\frac{\lfloor s/2\rfloor}{s}|p_l-p_j|
           \ge\frac37s|l-j| .
$$

这里 $s\ge64$。非常用层必有 $l>j$，可用 (5)。故统一有

$$
|\mathcal F\cap\mathcal V_l|\le 3M e^{-3A|l-j|/14}\qquad(l\ne j).
                                                                    \tag{8}
$$

两侧求和得 $\sum_{l\ne j}|\mathcal F\cap\mathcal V_l|\le6M/(e^{3A/14}-1)<10^{-5}M$。于是 $V_j\ge0.49M$。这里没有乘以候选总数。

## 5　由一个例外成员迫使标准层出现缺口

记 $\mathcal O=\mathcal F\setminus\mathcal M_j$。若 $\mathcal O=\varnothing$ 则所需结论已得。否则简记 $p=p_j,\ W=W_j,\ \lambda=\lambda_j,\ \delta=\delta_j$，对 $Y\in\mathcal O$ 记

$$
d_Y(u)=j-E_Y(p+u),\qquad 0\le u\le W .
$$

$d_Y(0)\le-1$ 且每步最多增加一。

取 $T=\lfloor s/4\rfloor$。在 $1\le m\le T$ 中，寻找使下式对某个 $Y\in\mathcal O$ 成立的最大 $m$，

$$
2m d_Y(u)\le u\qquad(1\le u\le W).              \tag{9}
$$

如找到，固定相应的 $Y$，置 $H=0$。如找不到，置 $m=1$，取

$$
H=\min_{Y\in\mathcal O}\ \max\{u:1\le u\le W,\ 2d_Y(u)>u\}
$$

及达到此值的 $Y$。此时 $0<H<2j$，因为 $d_Y(u)\le j$。两种情形下 (9) 对一切 $u>H$ 成立。置 $z=\min(1,m\lambda)$。

**缺口下界。**

$$
|\mathcal M_j\setminus\mathcal F|>\tfrac14 M z e^{-4\delta H}.       \tag{10}
$$

在 $\mathcal V_j$ 中取 $X$，仍以 $Z,B$ 记它的内后缀、外前缀命中数。施加以下两组独立要求，

$$
\begin{aligned}
 &m+(s-m)Z(u)>u &&(1\le u\le p),\\
 &B(H)=0,\quad B(u)\le u/(4s) &&(1\le u\le W).
 \end{aligned}                                                       \tag{11}
$$

每个满足者都不在 $\mathcal F$。否则用 $s-m$ 份 $X$ 和 $m$ 份 $Y$ 代入 (3)。当 $r=p-u\le p$，第一个最小式内的量减去 $q$ 至少为 $m+(s-m)Z(u)-u>0$。当 $r=p+u>p$，差恰为

$$
u-(s-m)B(u)-m d_Y(u).
$$

若 $u\le H$，则 $m=1$ 且 $d_Y(u)\le u-1$，差至少为一。若 $u>H$，由 (9) 和 (11) 得差至少 $u/4>0$。这与 (3) 矛盾。

第一组要求的概率至少 $3z/5$。若 $m>p$ 则自动成立。否则先要求最后 $m$ 个位置命中一次以上，概率至少 $1-e^{-\lambda m}\ge(1-e^{-1})z$。若仍失败，则存在 $a\ge1$ 使 $v=m+(s-m)a\le p$ 且 $Z(v)\le a$。给定 $Z(v)\le a$，最后 $m$ 个位置至少命中一次的条件概率至多 $ma/v\le m/(s-m)\le z$，由位置对称性或期望即得。用 (7) 的同一标记证明，把 $16$ 换成 $2$，故需扣掉的总概率至多

$$
z\sum_{a\ge1}2^a e^{-\lambda(s-m)a/2}
              \le z\sum_{a\ge1}(2e^{-3A/8})^a .
$$

这个数小于 $0.01z$。这里保留 $z$ 因子使估计也适用于 $\lambda$ 很小的情况。

第二组要求的概率至少 $(9/10)e^{-4\delta H}$。当 $H>0$ 时 $H<2j\le W/2$。前 $H$ 个位置均未命中的概率

$$
\prod_{i=0}^{H-1}\left(1-\frac{j}{W-i}\right)
                    \ge e^{-4\delta H}
$$

用到了 $\log(1-x)\ge-2x$ 对 $0\le x\le1/2$ 成立，空积也适用。条件样本在其余位置的密度至多 $2\delta$。若后续有违反，则对某个 $a\ge1$，外部最前 $\min(4sa,W)$ 个位置至少命中 $a$ 次。其并合上界为 $\sum_{a\ge1}(8es\delta)^a<1/10$，因为 $j$ 常用。乘上两组概率和 $V_j\ge0.49M$ 就得 (10)。

## 6　用同样的参数限制例外总数

**收入上界。**

$$
|\mathcal O|<\tfrac18 M z e^{-4\delta H}.    \tag{12}
$$

若 $m=T$，则 $z=1,H=0$，由 (8) 立即得到。以下 $m<T$。任一 $Y\in\mathcal O$ 对 $m+1$ 都不能满足 (9)。因而存在 $d=d_Y(u)\ge1$，使 $u<2(m+1)d\le4md$，并且外部窗口 $(p,p+u]$ 内至少有 $d+1$ 个命中。这最后的 $+1$ 来自 $Y$ 在标准候选之外。

固定 $l\ne j$，在 $\mathcal V_l$ 上取均匀样本。所有位于 $p$ 右侧的点，在样本所属区段的密度都不超过 $\lambda$。若 $l<j$，用 $\lambda_l\le\lambda$ 和 $\delta_l\le1/s$。若 $l>j$，这些点全在 $p_l$ 的右侧。任意指定的 $a$ 个这样的点同时命中的概率至多 $\lambda^a$，因为两个区段各自无放回且相互独立。于是

$$
|\mathcal O\cap\mathcal V_l|\le (24z)^2 V_l .          \tag{13}
$$

确实，当 $4em\lambda\le1/2$ 时，对各 $d\ge1$ 的并合上界为 $\sum_{d\ge1}(4em\lambda)^{d+1}\le2(4em\lambda)^2$。否则右边的概率界已经超过一。

还需在 $H$ 大时保留指数因子。写 $b=|l-j|$。

* 若 $b\ge H/4$，对 (8)、(13) 取几何平均，用 $V_l\le M$ 及 $4\delta H\le H/16\le b/4$ 即可。
* 若 $b<H/4$，则 $H>0,m=1,z=\lambda$。由 $H$ 的选法，每个例外都有 $u\ge H$、$d=d_Y(u)>u/2$。若 $\lambda\le1/12$，用长度至多 $2d$ 的窗口，概率至多

$$
\sum_{d>H/2}(2e\lambda)^{d+1}
                    \le 144\lambda^2\,2^{-H/2}.
$$

  若 $\lambda>1/12$，同一窗口中至少有 $\lceil d/2\rceil$ 个命中属于 $p_l$ 右侧。当 $l>j$ 时全在右侧。当 $l<j$ 时，$E_Y(p+u)=j-d<l$ 迫使 $p+u>p_l$，于是右侧窗口命中数为 $d-(j-l)>d/2$。右侧密度至多 $1/s$，概率上界为

$$
\sum_{d>H/2}(4e/s)^{d/2}
        \le 2\cdot 2^{-H/2}\le 288\lambda^2\,2^{-H/2}.
$$

  用这两个估计中相应的一个乘 $V_l$，再与 (8) 取几何平均。因 $2^{-H/4}\le e^{-4\delta H}$，得到所需因子。

综上每层均满足

$$
|\mathcal O\cap\mathcal V_l|
    \le 24\sqrt3\, Mz e^{-4\delta H}
                    \exp\left(-\left(\frac{3A}{28}-\frac14\right)b\right).
$$

由 (4)，$\mathcal O$ 只需用 $l\ne j$ 的层覆盖。每个 $b\ge1$ 至多有两层。总系数

$$
\frac{48\sqrt3}{\exp(3A/28-1/4)-1}<\frac18
                 \qquad(A\ge64)
$$

给出 (12)。

记 $L=|\mathcal M_j\setminus\mathcal F|,\ G=|\mathcal O|$。由 (10)、(12)，若 $G>0$ 则 $L>2G$，故 $|\mathcal F|<|\mathcal M_j|\le M$，并有 $L+G\le3(L-G)\le3(M-|\mathcal F|)$。当 $G=0$ 这两项上界也直接成立，第一项可取等。若最初 $|\mathcal F|<M/2$，取任一最大候选，直接用 $|\mathcal F|+M\le3(M-|\mathcal F|)$。这就证明了定理 2 和压缩后的定理 1。

## 7　撤销压缩时的取等分类

$k=1$ 时 $s>q$，至多能有 $q$ 个单点，分类成立。设 $k\ge2$。只需考虑一次压缩 $a\leftarrow b$ 的像为 $\mathcal M_j(P)$ 的情形。若 $a,b$ 同属 $P$ 或同在其外，每一对仅交换 $a,b$ 的行都同时入选或同时落选，原族不变。若 $b\in P,\ a\notin P$，存在只取 $b$ 侧的行对，与已压缩矛盾。余下 $a\in P,\ b\notin P$。写 $C=P\setminus\{a\},\ D=[n]\setminus(P\cup\{b\})$。原族中有选择自由的恰为

$$
I\cup B\cup\{a\}\quad\text{或}\quad I\cup B\cup\{b\},
   \qquad I\in\binom C{k-j-1},\quad B\in\binom D j.
$$

每对恰选一侧。这里 $p_j\ge k-j$ 且 $|D|=W_j-1\ge sj$ 保证行对存在。

如两个行对的 $B$ 不交而选侧相反，可另外找 $s-2$ 个行对，使所有 $B$ 两两不交，新增的 $I$ 覆盖 $C$。事实上 $k-j\ge2$（$j\le (q-k)/(s-1)<k/2$），且

$$
(s-2)(k-j-1)\ \ge\ (s-2)(k-j)/2\ \ge\ p_j-1
$$

由 $\lambda_j\ge64/s$ 即得。可重复选用内部部分。这样实际选中的 $s$ 行并集包含 $C,\{a,b\}$ 和 $sj$ 个外点，共 $q+1$ 点，矛盾。任意两个行对的外部部分都有共同的不交 $j$ 元集，因 $|D|\ge3j$。故所有行对选侧一致，原族为同一候选或其换位。逐次撤销即得定理 1。$\square$
