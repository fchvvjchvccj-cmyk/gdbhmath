# 去掉完整点后，最高一层链接的缺失给出统一有效界

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-p)　·　[A58　分拆、区分与匹配极值](../five-research/A.md#a58)

[三元层](PARTITION-CUT-TRIPLES.md) · [所有底集的归约](PARTITION-CUT-TWO-LAYERS.md) · [任意域等号](PARTITION-CUT-MATCHING-TRANSITION.md) · 整数判据 · 验证

## 1　四个数控制全范围

设 $k,s\ge3,\ n\ge sk$。求没有 $s$ 条不交边且没有 $s-1$ 点覆盖的 $k$ 元集族的最大大小 $F$。记

$$
a=k-1,\quad t=s-1,\quad q=sk-1,\quad m=n-q,
$$

$$
\begin{aligned}
 Q&=\binom qk,\qquad S=\binom nk-\binom{n-t}k,\qquad
 M=\binom{n-t-k}a=\binom{m+at-1}a,\qquad H=S-M+1,\\
 D_0&=t\binom ma,\qquad D_*=2\binom{m+a(t-2)}a,\qquad
 E=S-\min\{D_0,D_*\}.
 \end{aligned}
$$

**定理。** 令 $T=\max\{Q,H\}$，则

$$
T\le F\le\max\{T,E\}.                            \tag{1}
$$

若 $E<T$，精确值为 $T$，取等者只有达到最大值的整块与加星型，含并列。对应的任意域外幂问题有相同的上下界、精确值及[完整分类](PARTITION-CUT-MATCHING-TRANSITION.md)。此处任意 $s$ 个向量乘积为零，且不存在使全族投影为零的 $t$ 维商核。下文所有“分类”都包括这两个版本。

这个条件可直接作用于给定的 $(n,k,s)$。也可以固定 $(k,s)$，只检查一个 $n$ 就控制所有维数。特别地

$$
\boxed{\quad s\ge 1+(3k-1)^{\,k-1}\quad}          \tag{2}
$$

时，全部 $n\ge sk$ 都有精确结果及分类。做少量整数计算能把 (2) 降到第 6 节的表。这里处理的是 [Frankl 和 Kupavskii 猜想 2](https://arxiv.org/pdf/1607.06126#page=4)中的一个显式范围，允许匹配数小于 $t$。证明只需普通匹配问题的**内部弦不等式**和下影递推，无须任何在 $k,s$ 同时变大时使用的稳定性常数。

## 2　余族少掉的一项

按[统一压缩](PARTITION-CUT-TWO-LAYERS.md)，先在完全左移的最大族上工作。称一个点完整，若所有包含它的行都在族中。令 $h$ 为完整点数，这些点构成初段。必有 $h\le s-2$，否则取一条避开前 $t$ 点的行，再给这些点各配一条不交行即可。删去 $h$ 个完整点和一切含它们的行，得到 $N=n-h$ 点上的余族 $\mathcal R$，令 $r=s-h$。

余族没有 $r$ 匹配，也没有 $r-1$ 点覆盖。否则前者可以用完整点扩成 $s$ 匹配，后者加回完整点就成了 $t$ 点覆盖。余族没有完整点，且不能再增行而保持无 $r$ 匹配。任何这样的增补在加回完整点后都无 $s$ 匹配，原来的无小覆盖性质仍在。若 $r=2$，由非平凡相交族的 Hilton–Milner 定理和等号，原族至多 $H$，取等恰为加星型。这里 $N\ge3k-1>2k$。

设 $r\ge3$，记 $b=rk-1,\ u=N-b=m+ah$。前 $b$ 点上，令 $Y_i$ 为配上 $b+1,\ldots,b+i$ 就在余族中的所有 $k-i$ 元集，$0\le i\le\min(k,u)$。令

$$
S_j(b,r)=\binom bj-\binom{b-r+1}j.
$$

存在同一个 $0\le\lambda\le1$，使

$$
\begin{aligned}
 |Y_0|&\le (1-\lambda)\binom bk+\lambda S_k(b,r),\\
 |Y_i|&\le \lambda S_{k-i}(b,r) \quad(1\le i\le\min(k-1,u)).
 \end{aligned}                                                       \tag{3}
$$

这里逐步使用研究台 [P1020 的中间定理](PARTITION-CUT-TRIPLES.md)，在该文件记号中令匹配数参数为 $r$、行长为 $k$。每个 $Y_1$ 中的行在前 $b$ 点上任意补全都在 $Y_0$ 中，且与其不交的 $Y_0$ 行没有 $r-1$ 匹配。因而 [`ls_iff_pairs`](https://github.com/CGandGameEngineLearner/goldbach-proofs/blob/86efa1c3606dc86a8b8dbd7b0a41b50cf8cb8d43/lean/Conjectures/Erdos/P1020/Layer1.lean#L187-L205) 和 [`Step.chord`](https://github.com/CGandGameEngineLearner/goldbach-proofs/blob/86efa1c3606dc86a8b8dbd7b0a41b50cf8cb8d43/lean/Conjectures/Erdos/P1020/Layer7.lean#L296-L303) 给出

$$
|Y_0|\,S_{k-1}(b,r)+|Y_1|\binom{b-r+1}k
                 \le \binom bk S_{k-1}(b,r).
$$

若 $|Y_0|\le S_k(b,r)$，取 $\lambda=1$，第一步和以后每一步都用 [`link_chord`](https://github.com/CGandGameEngineLearner/goldbach-proofs/blob/86efa1c3606dc86a8b8dbd7b0a41b50cf8cb8d43/lean/Conjectures/Erdos/P1020/Layer1.lean#L521-L551)。否则取 $\lambda=(\binom bk-|Y_0|)/\binom{b-r+1}k$，第一步为上式，以后仍用 `link_chord`。它的补全假设就是把最后一个外点替换为未用的内点。此处 $b-r+1=r(k-1)\ge k$，各层都在定理范围内。

关键在于 $Y_{k-1}$ 若有定义则为空。否则左移得到点 1 配上 $[b+1]$ 内最大的 $k-1$ 点，于是在这 $rk$ 点中点 1 已完整。由[截断逆像](PARTITION-CUT-MATCHING-CORE.md)可补齐点 1 的全部行，违背余族的极大性或无完整点。$Y_k$ 也必为空。对含 $i$ 个外点的每一行，把外点换成最初的 $i$ 个外点便落到 $Y_i$。把 (3) 按 $\binom ui$ 求和，使用范德蒙德恒等式，并扣掉最后的 $S_1(b,r)=r-1$ 项，得到

$$
|\mathcal R|\le(1-\lambda)\binom bk
           +\lambda\left(\binom Nk-\binom{N-r+1}k-(r-1)\binom ua\right).
                                                                        \tag{4}
$$

若 $u<a$，扣项按零计算。这个推导对所有 $k,r\ge3$ 同时成立。

## 3　不枚举完整点的个数

把删去的行加回，(4) 两端点变成

$$
A_h=\binom nk-\binom{n-h}k+\binom{(s-h)k-1}k,\qquad
 S-D_h,\qquad D_h=(t-h)\binom{m+ah}a .
$$

这里 $0\le h\le s-3$。第二项中 $D_h$ 的最小值在端点，即 $\min(D_0,D_*)$。若 $m<a$ 直接取首项为零。否则 $(t-h)$ 和 $m+ah-i$（$0\le i<a$）均为正仿射函数，乘积的对数为凹函数。这个端点化允许一次处理任意多个完整点。

对 $A_h$ 多看一步到 $h=s-2$。相邻差为

$$
A_{h+1}-A_h=\binom{n-h-1}a-\sum_{i=1}^k\binom{(s-h)k-1-i}a .
$$

除以第一项，所得量严格增加。因为每个比值中分子上标比分母小，下一步分子上标减 $k$，分母上标只减 1。写成 $a$ 个正因子之积即见。因此这个序列只有端点可能最大，内部严格小于较大端点。左端 $A_0=Q$。右端 $A_{s-2}<H$，因为令 $d=n-s+2\ge3k-1$，就有

$$
\binom{d-1}a-\binom{d-k-1}a+1>\binom{2k-1}k .
$$

左边随 $d$ 增大，在 $d=3k-1$ 处只需 $\binom{3k-2}a>2\binom{2k-1}a$，其中前两个因子之比的乘积已至少为 $(7/5)(3/2)>2$。

这证明 (1)。若 $E<T$，(4) 中取等须 $h=0,\lambda=0$，即只剩整块。先前的 $r=2$ 分支只给加星型。两个模型的可行性及撤销压缩见[完整逆像和整块的恢复](PARTITION-CUT-MATCHING-TRANSITION.md)。此处 $s=3,n=3k$ 时整块严格较大，其余涉及加星型的情形商维数至少 $3k$。使用恢复论证无须引用该文的渐近极值结论。

## 4　一道整数比较控制所有维数

固定 $(k,s)$，令 $m_0$ 是首个满足 $E\ge Q$ 的正整数 $m$。它总存在。事实上 $S=\sum_{i=1}^t\binom{q+m-i}a$。从每个加项减 $\binom ma$，或者从其中两个减 $\binom{m+a(t-2)}a$，各差都严格递增且趋于无穷，因为 $q-t=as>a(t-2)$ 且 $a\ge2$。故两个和的最大值 $E$ 也如此。可以倍增后用二分找到 $m_0$。

在 $m_0$ 只要

$$
D_0\ge M,\qquad D_*\ge M,                   \tag{5}
$$

则对所有 $n\ge sk$ 都成立 $E<T$。更小的 $m$ 已有 $E<Q$，较大的 $m$ 直接用两个比值 $D_0/M,\ D_*/M$ 都递增。分子上标更小，约成相同长度的下降乘积逐项比较即可。由于 (5) 可得到 $E\le S-M=H-1$，连等号类型也确定下来。

## 5　一个无须运行程序的门槛

先证 $m\le t/3$ 时 $S<Q$。逐项比较得

$$
\frac{Q}{\binom nk}\ge(1+1/(3k))^{-k},\qquad
 \frac{S}{\binom nk}\le1-(1-1/k)^k\le19/27 .
$$

前式用 $q-k+1=kt$，后式用 $n-k+1\ge kt$ 及 $(1-1/k)^k$ 递增。又有

$$
(1+1/(3k))^k
 \le1+1/3+(1/18)/(1-1/9)<27/19
$$

（展开二项式后从二次项起，每一后项至多为前项的 $1/9$）。所以 $m_0>t/3$。

在 $t\ge(3k-1)^a=(3a+2)^a$ 时，有 $t\ge(3a+2)^2>3(3a+1)(a-1)$。对 $m>t/3$，

$$
\frac{M}{\binom ma}\le\left(1+\frac{at-1}{m-a+1}\right)^a
 <(3a+2)^a\le t .
$$

同时

$$
\frac{M}{\binom{m+a(t-2)}a}
 \le\left(1+\frac{2a-1}{m+a(t-3)+1}\right)^a
 \le(1+2/(t-3))^a\le\frac1{1-2a/(t-3)}<2,
$$

其中用到 $t>4a+3$。这就验证了 (5)，得 (2)。

## 6　逐行长的短证书

对固定 $k$，取可验证的有理分界 $m=\alpha t$，从 $t_0$ 起 $\alpha t\ge a-1$。把二项式按下降乘积视为多项式。只需在此分界上证明

$$
Q+D_0-S>0,\quad Q+D_*-S>0,\quad
                D_0-M\ge0,\quad D_*-M\ge0 .                         \tag{6}
$$

因为 $S-D_i$ 对实数 $m\ge a-1$ 仍递增。第 4 节用到的二项式之差可直接求导，$\binom xa$ 在 $x\ge a-1$ 的一阶导数递增，这从用 $x-(a-1)$ 展开得到。更小的整数用离散单调性。两个比值也在分界往右递增。这使得对全部整数 $m$ 都有 $E<T$。

将 $\alpha=u/d$ 代入 (6)，四项各乘 $k!d^k$ 得到次数至多 $k$ 的整数系数多项式 $P(t)$。对每一项，只要核验在 $t_0$ 的第 $0$ 至 $k$ 阶前向差分全非负，对前两项零阶要求严格正即可。因为对整数 $v\ge0$ 有

$$
P(t_0+v)=\sum_{j=0}^k\binom vj\Delta^jP(t_0).
$$

最后按第 4 节从 $s=t_0$ 逐个向下验证，直到一次未通过。没有假定判据对 $s$ 单调。

| 行长 $k$ | 全部 $s$ 从此有分类 | 使用直线的首个 $s$ | 此前逐个检查的 $s$ 个数 |
|---:|---:|---:|---:|
|3|21|29|8|
|4|381|389|8|
|5|7,876|7,887|11|
|6|208,833|208,848|15|
|7|6,778,129|6,778,145|16|
|8|260,260,312|260,260,334|22|
|9|11,538,512,954|11,538,512,975|21|
|10|580,043,786,121|580,043,786,144|23|
|11|32,601,141,408,205|32,601,141,408,235|30|
|12|2,025,766,790,178,300|2,025,766,790,178,327|27|

例如 $k=4$ 时直线斜率为 $1558536091/3254779904$。这些是充分条件。表前未通过的 $s$ 仍可在部分维数用 (1)，也可改用[有限证书](PARTITION-CUT-MATCHING-CORE.md)或其他定理。$k=3$ 另有[全参数分类](PARTITION-CUT-TRIPLES.md)，恰好补足表前的 18 个 $s$。

`one` 中 `classified` 为假，只表示该项比较不足。`tail` 会给出斜率、全部差分和离散层。`verify` 直接按证书复核，无须重新搜索。表格及纸面论证的外部依赖是上文所列的固定源码与经典结论。本机没有把第 1 至 5 节的整个组合推导连同 P1020 重新提交给 Lean。
