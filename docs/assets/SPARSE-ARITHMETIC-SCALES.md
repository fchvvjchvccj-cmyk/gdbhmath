# 在真实整数上追踪最大区间，直到零点原子接管

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-s)　·　[双边大筛与稀疏算术](../contents/2027-01-01.md#area-5)

2027-01-01 · [数学资产库](../MATH-ASSETS.md) · [独立模型](SPARSE-ARITHMETIC-PROFILES.md) · [对称式的次项](SPARSE-ARITHMETIC-SYMMETRIC.md)

## 1　结论

本篇直接在 $X<n\le 2X$ 的整数均匀分布上工作。取固定 $r\ge2$ 和实数 $a>0$。对称的正函数 $K(t_1,\ldots,t_r)$ 在 $[2,\infty)^r$ 上连续可微，记 $P=t_1\cdots t_r$。要求存在常数 $c,C>0$ 使得

$$
c\le P^a K\le C,\qquad -P^a t_i\partial_i K\ge c ,
 \qquad
 P^a K\to1,\quad -P^a t_i\partial_i K\to a\quad(\min t_j\to\infty).      \tag{S1}
$$

末两个极限对各变量相对大小没有要求。若共同的首系数是其他正数，先把函数除以它。例如 $K=P^{-a}$，或
$K=P^{-a}(1+1/(t_1+\cdots+t_r))$。后一例允许不同素数之间存在直接的相互作用。定义

$$
F(n)=\sum_{p_1<\cdots<p_r,\ p_i\mid n}K(p_1,\ldots,p_r),\qquad
 Q_X(w)=\sup_z\Pr(F(n)\in[z,z+w]).
$$

$w$ 是区间的**全长**。用自然对数，记

$$
B=\log X,\quad U=\log B,\quad k=r-1,\quad
 b_X=\frac{U^k}{k!\,B},\qquad a_X=\frac{U^{k-1}}{(k-1)!\,B}.
$$

记 $\omega_B$ 为 Buchstab 函数，在 $1\le u\le2$ 时 $u\omega_B(u)=1$，$u>2$ 时 $(u\omega_B(u))'=\omega_B(u-1)$。下标用于与素因子个数 $\omega(n)$ 区分。以下是纸面定理。

**固定幂窗口。** 若 $\log(1/w)/(a\log X)\to\lambda\in(0,1)$，则

$$
Q_X(w)\sim \Pr(F(n)\le w)\sim b_X\,\frac{\omega_B(1/\lambda)}{\lambda}.
                                                                      \tag{S2}
$$

特别地，$1/2\le\lambda<1$ 时右边就是 $b_X$。

**临界和更窄窗口。** 令

$$
\Psi_a(\tau)=2-\max\{1,(2^{-a}+\tau)^{-1/a}\}.
$$

任给固定 $C_0>0$，一致于 $0<\tau\le C_0$，

$$
\boxed{\quad Q_X(\tau X^{-a})\sim\max\{a_X,\ b_X\Psi_a(\tau)\} .\quad} \tag{S3}
$$

若 $\tau\to\infty$ 且 $\log\tau=o(\log X)$，则仍有 $Q_X(\tau X^{-a})\sim b_X$。若 $\tau U\le (1-\eta)ka/2^{a+1}$，$\eta>0$ 固定，充分大 $X$ 时严格有

$$
Q_X(\tau X^{-a})=\Pr(\omega(n)<r)=\Pr(F(n)=0).           \tag{S4}
$$

这是精确等号。因此 $w=X^{-a\lambda}$，$\lambda>1$ 时，连 $\log\log X$ 的幂次都少了一次。

**可直接检查的例子。** $K=1/(p_1p_2)$ 时 $F=E_2$。在 $w=1/(3X)$，零点向右的区间只含素数幂，质量约 $1/\log X$，但最大区间的首项是 $(4/5)U/B$，可取 $[1/(2X),5/(6X)]$。在 $w=\tau/X$ 且 $\tau\downarrow0$ 时，两个竞争项是 $1/B$ 和 $4\tau U/B$。二者在 $\tau$ 约为 $1/(4U)$ 时交换大小。只求零点或只做独立近似都会错过其中一段。

## 2　计数准备

以下写概率时以 $X$ 为分母，取整只产生 $1+O(1/X)$ 倍的误差。固定 $j$，有

$$
\sum_{d\le 2X,\ \omega(d)=j}\frac1d\sim\frac{U^j}{j!}.              \tag{S5}
$$

上界由 $\sum_{p\le 2X}1/(p-1)=U+O(1)$ 的 $j$ 次方除以 $j!$ 得出。下界取 $j$ 个不同素数都小于 $X^{1/(2j)}$，区别重复素数只用到 $\sum p^{-2}<\infty$。$j=0$ 时只取 1。若 $j\ge1$，下列任一限制使上界变为 $O_{j,\delta,D}(U^{j-1})$。

* 含某个不超过固定 $D$ 的素数，或含某个平方因子 $p^2$。后者抽出这一整份素数幂，倒数和 $\sum_p 1/(p(p-1))$ 有界。
* $d>X^\delta$，$\delta>0$ 固定。先去掉上面的平方情形，其余至少有一个 $p>X^{\delta/j}$，其素数倒数和有界。

一个记号很有用。对 $d$ 满足 $d\le X^{1/U}$、平方自由、$\omega(d)=j$ 且所有素因子 $>U$，称为本节的主集合。它的倒数和仍为 $(1+o(1))U^j/j!$，可直接在下界取 $U<p<X^{1/(jU)}$。其余部分的倒数和为 $o(U^j)$。$j=0$ 时主集合取 $\{1\}$。

还会用到两个经典估计。

1. 素数定理带余项给出，在 $P_0\ge X^\delta/2$、$P_0\le X$ 时，$[P_0,2P_0]$ 内任意子区间 $J$ 的素数个数为

$$
\int_J\frac{dt}{\log t}+O_{\delta,N}(P_0 B^{-N})     \tag{S6}
$$

对每个固定 $N$ 一致成立。这里没有使用相对短区间素数定理。
2. [粗数估计，引理 5](https://math.colgate.edu/~integers/h17/h17.pdf#page=8)给出，当 $z=X^\beta$，$\beta>0$ 固定，$u=\log T/\log z$ 落在 $(1,\infty)$ 的固定紧集内，

$$
\#\{T<m\le2T:P^-(m)>z\}
            =\frac{T}{\log z}\big(\omega_B(u)+o(1)\big) .            \tag{S7}
$$

$P^-(m)$ 表示最小素因子。这也由通常的 Buchstab 公式在两个端点相减得到。

固定 $h\ge1$，顺便有

$$
\Pr(\omega(n)=h)\sim\frac{U^{h-1}}{(h-1)!\,B}.         \tag{S8}
$$

以下给出所需的区间版证明。取固定 $0<\delta<1/(2h)$。含 $p>X^\delta$ 且 $p^2\mid n$ 的概率为 $O(X^{-\delta})$。若全部素因子 $\le X^\delta$ 且 $\omega(n)=h$，则 $\operatorname{rad}(n)\le X^{1/2}$，其中 $\operatorname{rad}(n)=\prod_{p\mid n}p$。这类数占比为 $O(X^{-1/4})$，因为 $n$ 被 $d^2$ 整除，其中 $d=\prod p^{\lfloor v_p(n)/2\rfloor}\ge(n/\operatorname{rad}(n))^{1/2}\ge X^{1/4}$。对所有 $d\ge X^{1/4}$ 求和即可。

剩下的数取最大素因子 $p$，写 $n=dp$，$\omega(d)=h-1$，$p>X^\delta$。主集合中的 $d$，用 (S6) 得 $(1+o(1))X/(dB)$ 个 $p$，且最大素因子条件自动成立。余下的 $d$ 按 (S6) 至多贡献 $O_\delta(X/(dB))$ 个，套用 (S5) 得 (S8)。这也证明 (S4) 右边是 $(1+o(1))a_X$。

## 3　先求小于阈值的概率

设 $\log(1/w)/(aB)\to\lambda\in(0,1)$。取足够小的固定 $\delta>0$，使 $r\delta<\lambda$ 且 $\lambda+3r\delta<1$。若 $n$ 含至少 $r$ 个不超过 $X^\delta$ 的不同素因子，则 $F(n)\ge cX^{-ar\delta}>w$。把 $n$ 写成 $dm$，$d$ 是 $n$ 中来自 $p\le X^\delta$ 的全部素数幂之积。于是在所求事件中 $\omega(d)\le k$。

若 $d>X^{2k\delta}$，则 $d/\operatorname{rad}(d)>X^{k\delta}$。用第 2 节的大平方因子估计，概率是 $O(X^{-k\delta/2})$。其余 $d$ 中，除去 $j=k$ 的主集合，由 (S5)、(S7) 且 $P^-(m)>X^\delta$，合计为 $o_\delta(b_X)$。这里及下文主集合的全部素因子最终都小于 $X^\delta$。

对主集合中的 $d$，若 $m$ 有素因子 $\le X^{\lambda-\delta}$，则把它与 $d$ 的 $k$ 个素因子合起来，一项就超过 $w$。反过来，若 $P^-(m)>X^{\lambda+\delta}$，则每一项都至多 $C X^{-a(\lambda+\delta)}$，项数 $O(B^r)$，故 $F(n)\le w$。对这两个界用 (S7)，$T=X/d=X^{1-o(1)}$。除以 $b_X$ 后的下、上极限分别夹在

$$
\frac{\omega_B(1/(\lambda+\delta))}{\lambda+\delta},
       \qquad
       \frac{\omega_B(1/(\lambda-\delta))}{\lambda-\delta}
$$

之间。令 $\delta\downarrow0$，得 (S2) 的第二个等价式。

## 4　把任意移动区间压到几类可数的事件

以下是证明最大值所需的一步。设 $I$ 是任意长 $w$ 的区间，取 $y=B^A$，其中 $A$ 是可任意增大的固定数。含 $p>y$ 且 $p^2\mid n$ 的概率 $O(1/y)$，先删去。

**固定余因子。** 对剩下的某个 $p>y$，写 $n=mp$，$\gcd(m,p)=1$。固定 $m$，将包含 $p$ 的项中的 $p$ 换成正实变量 $t$，其余项保持不动。所得函数记作 $G_m(t)$。若 $m$ 至少有 $r-1$ 个不同素因子，从中任选 $r-1$ 个，乘积为 $D$，则由 (S1)

$$
-tG'_m(t)\ \ge\ c (t D)^{-a}.                     \tag{S9}
$$

若所有候选 $p\in(X/m,2X/m]$ 之间有 $-tG'_m(t)\ge H$，每个 $m$ 至多有 $1+O((X/m)w/H)$ 个整数候选。故存在这类 $p$ 且 $F\in I$ 的概率至多

$$
O(1/y+B w/H).                              \tag{S10}
$$

用到 $m\le2X/y$。即使 $D$ 随候选而变，任选一个候选的 $D$，在这整个二倍区间上使用 (S9)，只会损失固定倍数。无须假设各项在 $n$ 上单调。

**最小的 $r$ 个素因子中有一个超过 $y$。** 按升序记这 $r$ 个素因子为 $p_1,\ldots,p_r$。取 $p=p_r$，$D=p_1\cdots p_{r-1}$。

* 对 (S2)，只需处理左端点 $z>w B^{r+4}$。因为 $F(n)\le C'B^r(pD)^{-a}$，可取 $H\gg w B^4$，(S10) 为 $o(b_X)$。
* 对 (S3)，若 $\omega(n)\ge r+1$，则 $pD\le (2X)^{r/(r+1)}$。可取 $H\gg X^{-ar/(r+1)}$。只要 $w\le C_0 X^{-a}$，(S10) 就能小于任何预定的 $B^{-N}$，先取 $A>N$ 即可。$\omega(n)=r$ 的情况留到第 5 节。

**最小的 $r$ 个素因子都不超过 $y$。** 对 (S2) 取 $\beta=\lambda/2$，对 (S3) 取 $\beta=2/3$。若还有 $y<p\le X^\beta$，从小素数中取 $r-1$ 个，(S9) 可取 $H\gg (X^\beta y^{r-1})^{-a}$。由 (S10) 同样得到任意预定的负幂。

剩下的数必有一段空档 $(y,X^\beta]$。令 $d$ 为 $n$ 的 $\le y$ 素数部分。对每个固定 $\epsilon>0$，$d>X^\epsilon$ 的概率小于任意 $B^{-N}$。确实，以 $1/\log y$ 作指数加权，概率至多

$$
2 e^{-\epsilon B/\log y}
          \prod_{p\le y}(1-p^{-1+1/\log y})^{-1}
                    \ll e^{-\epsilon B/\log y}(\log y)^{O(1)} .
$$

取 $\epsilon<(1-\beta)/2$。其余情形中 $F(d)$ 必在 $I$ 向两侧各放宽 $O(B^r X^{-a\beta})$ 的区间 $I'$ 内，因为凡含大素数的项均受此界控制。我们有一致估计

$$
\sum_{\substack{P^+(d)\le y,\ \omega(d)\ge r\\F(d)\in I'}}
                            \frac1d=O(1).                             \tag{S11}
$$

这里 $P^+(d)$ 表示最大素因子。把每个固定素因子集的全部幂次求和，权重是 $\prod_{p\mid d}1/(p-1)$。删掉最大的素因子 $p$，对其余固定素因子，(S9) 说明两种相邻整数候选的读数间距至少 $c y^{-ar-1}$，远大于 $|I'|$。故至多有一个可能的 $p$。按 $M<p\le2M$ 分类，该段的总权重
$\ll M^{-1}\prod_{q\le2M}(1-1/q)^{-1}\ll (1+\log M)/M$，按二进区间求和即得。此处没有用到有限读数是代数数。

对 (S2)，将 (S7) 用于剩余粗数部分，结合 (S11)，得 $O(1/B)=o(b_X)$。与本节前面的界合并，任何左端点 $z>w B^{r+4}$ 的区间贡献都是 $o(b_X)$。其余区间由 $F\le(1+B^{r+4})w$ 控制，仍可用第 3 节。因此 (S2) 全部成立。

对 (S3)，$\beta>1/2$，故剩余部分恰为一个素数 $p>X^\beta$。因 $tD\le2X$ 可取 $H\gg X^{-a}$，对应 $p$ 的区间长度至多 $O(\tau X/d)$。由 (S6) 和 (S11) 得一致上界 $O(\tau/B+B^{-N})$。于是

$$
\sup_{|I|=\tau X^{-a}}\Pr(F(n)\in I,\ \omega(n)>r)
                         \ll_{N,C_0}\tau/B+B^{-N}.                   \tag{S12}
$$

这个估计保留了 $\tau$，否则在 $r=2$ 时不能与零点区分。

## 5　只有 $r$ 个不同素因子的分布

如 (S8) 的证明，以可忽略的幂次误差取出最大的素因子 $p>X^\delta$，其中 $0<\delta<1/(2r)$，写 $n=dp$，$\omega(d)=k$。先看主集合外的 $d$。由 (S9)，$D=\operatorname{rad}(d)$，$tD\le2X$，故 $H\gg X^{-a}$。用 (S6) 和主集合外的倒数和，可知任一长 $\tau X^{-a}$ 的区间从这些 $d$ 得到的概率至多

$$
o(\tau b_X)+O_N(B^{-N}).                       \tag{S13}
$$

对主集合中的 $d$，记 $s=n/X$，素因子按序写成 $p_1,\ldots,p_k$。在 $1\le s\le2$ 上

$$
f_d(s)=X^a K(p_1,\ldots,p_k,Xs/d)
                           \ \longrightarrow\ s^{-a}
$$

一致地连同一阶导数收敛。这直接来自 (S1) 和 $\operatorname{rad}(d)=d$。按 (S6)，要求 $X^a F(n)$ 落在长 $\tau$ 的区间 $J$ 中，对应的素数个数为

$$
(1+o(1))\frac{X}{d B}\,|\{s\in[1,2]: f_d(s)\in J\}|
                               +O_N(X/(d B^N)).                       \tag{S14}
$$

所有误差都一致。若 $\tau\to\tau_0>0$，各逆像的长度和极限函数的逆像长度相差 $o(1)$，一致于 $J$。极限密度在 $[2^{-a},1]$ 上为 $x^{-1-1/a}/a$，递减。取 $J=[2^{-a},2^{-a}+\tau]$ 即得最大值 $\Psi_a(\tau)$ 的主项。

若 $\tau\to0$，由导数一致收敛，任何逆像长度至多 $(2^{a+1}/a+o(1))\tau$。下界取任意固定 $1<s_0<2$，$J=[s_0^{-a},s_0^{-a}+\tau]$。所有主集合中的逆像长度均为 $(s_0^{a+1}/a+o(1))\tau$，再令 $s_0\uparrow2$。这一步避免了在 $\tau$ 极小时把函数的一致误差直接除以 $\tau$。因为 $\Psi_a(\tau)\sim (2^{a+1}/a)\tau$，(S13)–(S14) 和 (S5) 给出

$$
\sup_{|I|=\tau X^{-a}}\Pr(F(n)\in I,\ \omega(n)=r)
             = b_X\Psi_a(\tau)+o(\tau b_X+a_X).                       \tag{S15}
$$

上述两种收敛情形覆盖每个有界正序列的子列极限，故误差是一致的。

由 (S12)，$\omega(n)>r$ 的贡献是 $o(\tau b_X+a_X)$。$\omega(n)<r$ 时读数恒为零，质量由 (S8) 给出。其余读数至少 $c(2X)^{-a}$，因此当 $\tau\to0$，同一个区间不能同时得到这两类贡献。若 $\tau$ 有正下界，零点的质量本就低一阶。即得 (S3)。在 (S4) 给出的范围，避开零点的每个区间质量严格小于零点质量，含零点的区间又无法碰到正读数。最后，$\tau\to\infty$ 且 $\log\tau=o(\log X)$ 时，用充分大的固定 $\tau$ 作下界，(S2) 在 $1/2<\lambda<1$ 给出同首项的上界。

## 6　用这一证明处理别的读数

核心是把一个候选素因子从整数里取出，固定余因子后将目标区间换成这一个变量的长度。第 4 节只依赖三项性质，即最小 $r$ 个素数决定数量级至多差对数幂，替换一个素数时有 (S9) 的导数下界，以及删去所有大素数后读数变化很小。第 5 节才用到只有 $r$ 个不同素因子时的形状。举例说，对 $F$ 再加非负倍数的

$$
\sum_{q_1<\cdots<q_h,\ q_i\mid n} (q_1\cdots q_h)^{-a},
                   \qquad h>r
$$

的任意固定有限和，(S2)–(S4) 仍逐字成立。第 3、4 节估计项数时将 $B^r$ 换成 $B^{\max h}$，并相应提高 $r+4$ 这个截断幂即可。(S9) 保持，恰有 $r$ 个素因子时新增项为零。

本篇适用于整段 $(X,2X]$，没有把 (S6) 和 (S7) 推到任意短的原抽样区间。对很宽的亚幂窗口，能写成有限维交换系统的读数可另用[转移定理](SPARSE-ARITHMETIC-TRANSFER.md)。
