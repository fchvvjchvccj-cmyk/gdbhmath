# 取度数最大的若干点后，还剩多少条边

整理　**Le Cao**　·　[首页](../../README.md) · [总索引](../README.md) · [A59　分拆、区分与匹配极值](../five-research/A.md)

[随机数组的乘积下界](PARTITION-CUT-MATCHING-MOMENTS.md) · [非平凡匹配](PARTITION-CUT-MATCHING-TRANSITION.md) · [研究记录](../worklog/2026-12-28-partition-cuts.md)

## 1　同一个排序算法适用于所有匹配数和行长

给 $[N]$ 的每个 $k$ 元集 $A$ 一个权 $0\le f(A)\le1$，普通集合族即取指标。设 $k\ge2,\ l=m+1\ge2,\ lk\le N$。均匀抽有序、不交的 $l$ 个 $k$ 元集，令

$$
P=\left(\mathbb E\prod_{i=1}^{l} f(A_i)\right)^{1/l},\qquad
 p=k/N,\qquad a=mp .
$$

把点按 $\delta_i=\mathbb E[f(A)\mid i\in A]$ 从大到小排序，并列可任意处理。取前 $m$ 个点，漏掉的权重占**整个均匀层**的比例为

$$
R=\mathbb E \left[f(A)\mathbf1_{\{A\cap[m]=\varnothing\}}\right].
$$

**定理一，显式误差。** 对所有这些参数有

$$
\boxed{R\le 8P+32a^2.}                       \tag{1}
$$

**定理二，首项。** 有绝对常数使下式对所有参数成立

$$
\boxed{R\le P+O\left((aP)^{2/3}+a^2\right).}                \tag{2}
$$

特别地在 $a\to0,\ P/a^2\to\infty$ 时，$R\le(1+o(1))P$。对全常数权重 $R/P=\binom{N-m}k/\binom Nk\ge1-a$，故首项系数不能减小。当 $P=0$，平方量级也不能改为更小阶。要求每行至少取固定 $2m+1$ 点中的两点，$l$ 条不交行需要更多指定点，但即使删去其中 $m$ 点，还可恰取余下指定点中的两点。其比例

$$
\binom{m+1}2\binom{N-2m-1}{k-2}/\binom Nk
   =(1+O(a))\binom{m+1}2\,\frac{k(k-1)}{N(N-1)}
   =\Theta(a^2)
$$

在 $a\to0$ 时成立。只需在已取两点后用并集界估计碰到其余指定点的概率。

对普通集合族，若漏掉比例为 $R$，则不交匹配的比例至少为 $[(R-32a^2)/8]_+^l$。这是全参数的超饱和下界。若没有 $l$ 匹配，按度排序的同一组点可同时用于不同预算下的估计。例如取 $t\le m$ 个点，至多再漏掉 $p\sum_{i=t+1}^m\delta_i$。排序所需的一次计数与后面的证明完全分开。

**与已有工作的关系。** 取所有 $m$ 点集上的最小漏边数得到通常的 $m$-多样性。对固定匹配数和固定行长，已有论文研究其精确最大值，见 [On the maximum diversity of hypergraphs with fixed matching number](https://doi.org/10.1016/j.dam.2024.12.012)。这里求的是一次具体排序的保证，允许匹配数与行长同时增长、存在匹配并带有权重。式 (1) 没有给出无匹配时的最佳数值常数。以下独立推导不依赖最近的普通匹配猜想证明或其稳定性结果。

## 2　把一次投影的误差缩到平方尺度

令 $\mu=\mathbb E f$，$\Delta=\max_i\delta_i$。若 $p\le1/4$，有

$$
L:=p\sum_i(\delta_i-\mu)^2\le \mu(\Delta+\sqrt{2\mu}).
                                                                         \tag{3}
$$

这个估计避免了在 $\Delta$ 和 $\mu$ 同时很小时比较两者的对数。

写 $w_i=\delta_i-\mu,\ H_j=\sum_i w_i^j$，则 $H_1=0$。设

$$
Y(A)=\sum_{i\in A}w_i,\qquad
 Z(A)=\sum_{i\ne j,\ i,j\in A} w_i w_j,\qquad p_j=(k)_j/(N)_j .
$$

括号表示下降阶乘。$\mathbb E(fY)=p\sum_i\delta_iw_i=L$。$Y^2-Z$ 的期望在权 $f$ 下至多为 $\Delta L$。把 $Z^2$ 按四个下标用了几个不同的点拆开，得

$$
\mathbb E Z^2=
      (2p_2-4p_3+3p_4)H_2^2+(-2p_2+8p_3-6p_4)H_4
          \le 2p^2 H_2^2=2L^2.
$$

具体地，恰用两点时是 $2(H_2^2-H_4)$，恰用三点时是 $4(2H_4-H_2^2)$，恰用四点时是 $3H_2^2-6H_4$。最后一个式子还可用 $(\sum_{i\ne j}w_i w_j)^2=H_2^2$ 相减得到。这里 $p_4\le p_3\le p_2/4$。由两次 Cauchy–Schwarz，

$$
L^2\le\mu\,\mathbb E(fY^2)
          \le\mu(\Delta L+\sqrt{2\mu}\,L),
$$

用到了 $\mathbb E f^2\le\mu$。这证明 (3)，也包括 $L=0$。因而[一次投影的能量](PARTITION-CUT-MATCHING-MOMENTS.md)至多为 $(N-1)L/(N-k)$，实际是等号。

## 3　有序地给若干指定点各配一条边

对非负数 $x_1,\ldots,x_q$，令 $\tau_m(x)$ 是删去最大的 $m$ 个数之后的和。若 $h\le m+1,\ q\ge m+1$，基本对称和满足

$$
h!e_h(x)\ge\tau_m(x)^h .                         \tag{4}
$$

因为有序地选不同下标时，每一步至少还有 $\tau_m(x)$ 的总权可供使用。这个证明也处理 $h=0$，两边此时均为一。

取 $q=2m$，暂设 $a\le1/30$。在前 $q$ 点以外，给每个 $i\le q$ 的 $(k-1)$ 元链接赋予权 $f(\{i\}\cup B)$。其均值 $\theta_i\ge\delta_i-2a$，这是因为抽到 $i$ 后再抽到其余指定点的概率至多 $(q-1)(k-1)/(N-1)$。均匀取 $q$ 个互不相交的 $d=\lfloor (N-q)/q\rfloor$ 点块，让 $X_i$ 为第 $i$ 个块中的第 $i$ 个链接的均值。由[均匀限制的二阶矩](PARTITION-CUT-RANDOM-BLOCKS.md)，

$$
\mathbb E X_i=\theta_i,\qquad
 \operatorname{Var}X_i\le (k-1)\theta_i/d\le2a\theta_i .
$$

最后用 $d\ge N/q-2$ 和 $2q\le N/k$，故 $d\ge k-1$ 也成立。

若 $\theta_i>0$，由 $[\theta_i/2-X_i]_+\le(X_i-\theta_i)^2/(2\theta_i)$，得该损失的期望至多为 $a$。均值为零时损失也是零。任意保留 $m$ 个位置，其 $\delta_i$ 之和至少为最后 $m$ 个的和，即使保留方式依赖抽样也成立。因此

$$
\mathbb E\tau_m(X)\ge
                      \frac12\sum_{m<i\le2m}\delta_i -3ma .          \tag{5}
$$

其中 $\delta_i$ 换成 $\theta_i$ 共损失至多 $ma$，再对所有 $2m$ 个位置支付截断损失 $2ma$。

均匀有序不交行的总数为 $\prod_{j=0}^{l-1}\binom{N-jk}k$。若规定每一行恰用一个预先指定的中心，且这些中心互异，剩余部分有 $\prod_{j=0}^{l-1}\binom{N-q-j(k-1)}{k-1}$ 种。两数相比，每一项的比值至少为 $p(1-2a)$。给定前面的行，下一行要抽到指定点，且再避开 $q-j-1$ 个别的中心。条件下抽中别的中心的概率至多 $(q-j-1)(k-1)/(N-jk-1)\le qk/N$，因为 $qk\le N$。

对互异中心的所有赋值求和。在已知分块后各自抽一条链接行，去掉分块条件是均匀有序不交抽样。由 (4) 和 Jensen 不等式，

$$
P^l\ge[p(1-2a)]^l\,\mathbb E[l!e_l(X)]
                    \ge[p(1-2a)\mathbb E\tau_m(X)]^l .
$$

结合 (5)，得到

$$
a\delta_{2m}\le p\sum_{m<i\le2m}\delta_i
                         \le\frac{15}7 P+6a^2 .                      \tag{6}
$$

## 4　显式常数

仍设 $a\le1/30$。在原底集上把碰到前 $2m$ 个点的边权全改为零，记新均值为 $u$。新最大相对度至多为 $\delta_{2m}$，新匹配概率的 $l$ 次根至多为 $P$。在[方差界 (4)](PARTITION-CUT-MATCHING-MOMENTS.md)中用 $b=4m,\ d=\lfloor N/b\rfloor$，得

$$
u^2\le P^2+\frac13
             \left[\lambda_1\frac{N-1}{N-k}\,u(\delta_{2m}+\sqrt{2u})
                         + \lambda_2 u\right].
$$

此处直接用了 (3)。因 $d\ge k/(4a)-1$，

$$
\frac{\lambda_1}3\frac{N-1}{N-k}
        \le \frac{4a}{3(1-2a)(1-a)}\le\frac32 a,\qquad
 \lambda_2\le\frac{k(k-1)}{d(d-1)}\le16a^2 .
$$

第二项因 $(1-4a/k)(1-8a/k)\ge1-1/k$。用 $u^2\le P^2+u z$ 蕴含 $u\le P+z$（$z\ge0$），再用
$(3a/2)\sqrt{2u}\le u/4+(9/2)a^2$，可得

$$
u\le \frac43 P+2a\delta_{2m}+\frac{118}9 a^2 .
$$

现在 $R\le u+p\sum_{m<i\le2m}\delta_i$。由 (6)，

$$
R\le(4/3+45/7)P+(118/9+18)a^2\le8P+32a^2.
$$

若 $a\ge1/30$，均匀抽取 $b=\lfloor N/k\rfloor$ 条不交行，直接用行权作 $X_i$。由 (4) 得 $P\ge \mathbb E\tau_m(X)/b\ge\mu-m/b$。$1/30\le a\le1/2$ 时 $m/b\le a/(1-a)\le32a^2$，因为 $a(1-a)\ge29/900>1/32$。$a>1/2$ 时只用 $R\le1$。这就证明了 (1)。

## 5　把两部分匹配放到同一次抽样中

下面证明定理二。这一节所有隐含常数均为绝对常数。若 $R\le8a^2$，结论已成立。$a$ 大于等于某个固定正常数时，可直接用 $R\le1$。故只需考虑 $R>8a^2$、$a$ 足够小。取

$$
q=\lceil(aR)^{1/3}/p\rceil,\qquad x=q p .
$$

则 $q\ge2m,\ (aR)^{1/3}\le x\le 2(aR)^{1/3}$，可设 $x\le1/8$。下文会用 $a\le x/2,\ aR\le x^3$。对于没有中心的行，抽样的归一化须保留到 $O(ax)$ 的精度，因为 $R$ 可能大于 $x$。

把前 $q$ 点叫作中心，记它们以外的底集为 $D$，令 $\theta_i$ 为第 $i$ 个中心的链接在 $D$ 上的均值。以 $r$ 表示避开全部中心的原始权重密度。以 $u$ 表示在 $D$ 的 $k$ 元层上的条件均值。记 $\beta=\binom{N-q}k/\binom Nk$，故 $r=\beta u$，$1-x\le\beta\le1$。写 $J=\{m+1,\ldots,q\}$，$W=p\sum_{i\in J}\delta_i$。一条边碰到的中心数为 $Z$，$\mathbb E Z(Z-1)=q(q-1)k(k-1)/(N(N-1))\le x^2$，故

$$
R-r\le W\le R-r+x^2,\qquad
   \delta_q\le\frac{R+x^2}{p(q-m)},\qquad p\sum_{i\in J}\theta_i\le\frac{R}{1-x}.  \tag{7}
$$

第二项用点度排序，第三项只数恰有一个中心且它属于 $J$ 的行。

在 $D$ 上均匀取 $2q$ 个不交的 $d=\lfloor(N-q)/(2q)\rfloor$ 点块。前 $q$ 块分别记录第 $i$ 个中心链接的内部平均 $X_i$，后 $q$ 块记录无中心行的内部均值 $Y_j$。由 $d\ge N/(4q)$，块内平均算子的一次、二次特征系数至多分别为 $4x,16x^2$。写

$$
\bar Y=\frac1q\sum_j Y_j,\quad B_Y=\frac1q\sum_j(Y_j-\bar Y)^2,\quad
      Z_Y=\sqrt{\left[\bar Y^2-\frac m{q-m}B_Y\right]_+}.
$$

对 $0\le h\le l$，由[互异位置的确定性估计 (2)](PARTITION-CUT-MATCHING-MOMENTS.md)，

$$
e_{l-h}(Y)/\binom q{l-h}\ge Z_Y^{l-h} .
$$

因为把所取位置数由 $l$ 减小时，方差前的系数只会下降。在取零个或一个位置时同样成立。

**统一计数。** 指定 $h$ 个位置各含互异的一个中心，其他 $l-h$ 个位置完全避开中心。计算这种模式的概率时先抽无中心行。已抽 $j$ 条无中心行后，下一条避免全部中心的概率为

$$
\prod_{t=0}^{k-1}\left(1-\frac q{N-jk-t}\right)
        \ge\beta-\sum_{t=0}^{k-1}\frac{q j k}{(N-jk-t)(N-t)}
        \ge\beta-4ax ,
$$

因为 $j\le m,\ (m+1)k\le2aN$。之后每次恰抽到指定的一个中心的概率至少为 $p(1-2x)$，因为余下可抽的点数至少为 $(1-a)N$，抽到该点后再碰到其他中心的概率至多 $2x$。对每个模式，剩余部分是在 $D$ 上互不相交的均匀行，恰与分块后在相应块内选行所得的分布一致。

不同模式互斥。对哪些位置含中心作选择，再对互异中心的赋值求和。由 (4) 和上面的 $Z_Y$ 估计，

$$
\begin{aligned}
 P^l &\ge \mathbb E\sum_{h=0}^l \binom lh [p(1-2x)]^h(\beta-4ax)^{l-h}
                h!e_h(X)\frac{e_{l-h}(Y)}{\binom q{l-h}}\\
 &\ge\mathbb E\big[p(1-2x)\tau_m(X)+(\beta-4ax)Z_Y\big]^l .
 \end{aligned}                                                        \tag{8}
$$

因此两个期望可以直接相加，无须在稀有事件上对某一项作条件估计。

### 5.1　删去最多的若干链接，平均损失仍然小

设 $H=[m]$，$\eta=a/x$。写 $D_i=X_i-\theta_i$，$\mathbb E D_i=0,\ \mathbb E D_i^2\le4x\theta_i$。若删掉最大的 $m$ 个 $X_i$，令 $U\subseteq J$ 为其中从 $J$ 删掉的下标，$V\subseteq H$ 为从 $H$ 保留下来的下标。它们等大，且 $\sum_{i\in V}\delta_i\ge\sum_{i\in U}\delta_i$。逐项有 $\theta_i\ge\delta_i-x$。于是

$$
\tau_m(X)\ge (1-\eta)\sum_{i\in J}\delta_i-qx
           +\sum_{i\in J}D_i-\sqrt{m\sum_{i\in J}D_i^2}
           -\sum_{i\in H}[(1-\eta)\theta_i-X_i]_+ .
$$

这里 $J\setminus U$ 的随机误差是 $\sum_{J}D_i-\sum_U D_i$，而 $H$ 的截断损失只需对最多 $m$ 个下标支付。最后每项的期望至多为 $\mathbb E D_i^2/(4\eta\theta_i)\le x/\eta$，均值为零时按零计。乘以 $p$ 并用 (7)，

$$
p\,\mathbb E\tau_m(X)\ge W-O\left(\eta(R+x^2)+x^2+
                                  \sqrt{axR}+ax/\eta\right)
                           \ge R-r-O(x^2).                            \tag{9}
$$

$\eta=a/x$ 与 $a R\le x^3$ 保证这些误差都是 $O(x^2)$。

### 5.2　无中心行只需控制两个矩

令 $v=\operatorname{Var}Y_1$。在 $D$ 上取一个点，已知它在行内时，剩余行避开中心的概率至少为 $1-x$。故无中心族在 $D$ 上的最大相对度至多 $\delta_q/(1-x)=O(R/x+x)$，且 $u\le R/(1-x)$。用 (3) 及块内平均的两个特征系数，

$$
v=O\big(xu(R/x+x+\sqrt u)+x^2u\big)
           =O\big(u(R+x^2)\big).
$$

两个不同 $Y_j$ 的协方差等于 $D$ 上的不交平均算子对中心化行权的二次型，因为在两块内各自抽行后两条行均匀不交。其正特征值至多 $(k/(N-q-k))^2=O(p^2)$。所以

$$
\operatorname{Var}\bar Y\le v/q+O(p^2u),\qquad
              \mathbb E B_Y\le v .
$$

当 $u>0$ 时逐点有

$$
\bar Y-Z_Y\le\frac2u\left[(\bar Y-u)^2+\frac m{q-m}B_Y\right] .
$$

若 $\bar Y<u/2$，第一项已够。否则把平方差除以 $\bar Y+Z_Y$ 即可。取均值，并注意 $m/(q-m)\le2a/x,\ 1/q\le a/x$，得到

$$
\mathbb E Z_Y\ge u-O\left(\frac a x(R+x^2)+p^2\right)
                         \ge u-O(x^2).                               \tag{10}
$$

$u=0$ 时直接成立。

最后对 (8) 用 Jensen 不等式，代入 (9)、(10)。$p\tau_m(X)\le x$，所以链接系数中的 $2x$ 只损失 $O(x^2)$。无中心行的系数给出 $\beta u=r$，其余损失为 $O(ax)$。结果为

$$
P\ge R-O(x^2)=R-O((aR)^{2/3}).
$$

若 $P\ge R/2$，把右端误差中的 $R$ 换为 $2P$ 即可。若 $P<R/2$，上式强制 $R=O(a^2)$。这完成 (2) 的证明。
