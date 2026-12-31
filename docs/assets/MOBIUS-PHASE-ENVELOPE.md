# 真实莫比乌斯反射表的相位上界，从零频一直到高频

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-m)　·　[07　逐偶数反射和的真实窗口](../INDEX.md#t07)

2026-12-17 · [数学资产库](../MATH-ASSETS.md) · [局部乘性权筛](REFLECTED-FACTOR-SIEVE.md) · [原小模数主项](../research-quantum/CROSS-PAIR-DIVISOR-MAIN.md) · [窗口平方积分](DYADIC-TRUE-ENERGY.md)

## 1. 归一化与结论

取充分大的偶数 $M$，$L=\log M$，$I\subset[1,M)$，$H=|I|\ge M/(2L^B)$，$B\ge0$ 固定，$S_I=\mathfrak S(M)H$。固定有限素数集 $S$，$s(r)$ 为从 $r$ 剥去 $S$ 中全部素数幂后的因子，允许 $s(r)=1$。定义

$$
\mathcal B_S(w,z;D)=\frac L{S_I}
  \sum_{\substack{rd\in I\\d>D}}\mu(d)\Lambda(M-rd)
                  r^{w/L}s(r)^{z/L},\qquad
 Z_S(z)=\partial_w\mathcal B_S(0,z;D).
$$

这里 $r,d$ 都取正整数。$Z_S$ 含原始权 $\log r$，包括 $r=1$ 对它没有影响。$\mathcal B_S$ 本身没有这项权，必须保留 $r=1$。

令 $\nu=4/\pi$。对每个固定 $0<\eta<1/2$，存在 $b_0=b_0(B,\eta,S)$，使
$M^\eta\le D\le\sqrt M/L^{b_0}$ 时，对所有实 $t$ 一致有

$$
\boxed{\displaystyle
 \sup_{|w|\le1}|\mathcal B_S(w,it;D)|+|Z_S(it)|
 \ll_{B,\eta,S}
 P_L(t):=(1+\min(|t|,L))^\nu(1+|t|/L)^{1/8}.} \tag{1}
$$

特别包括 $D=\lfloor M^{1/3}\rfloor$ 和 $S=\varnothing$ 或 $\{3,5,7,11\}$。指数 $1/8$ 可改为任意固定正数，同时改动隐常数和 $b_0$。以下证明 $1/8$ 的版本。

记 $\rho=\log(M/D)/L$。对全部复数 $z$ 还有

$$
\boxed{\displaystyle
 \sup_{|w|\le1}|\mathcal B_S(w,z;D)|+|Z_S(z)|
 \ll (1+|z|)^\nu \exp(\rho\max(0,\Re z)).} \tag{2}
$$

这是使用真实 $\mu,\Lambda$ 的逐偶数界。仅用总绝对质量通常会在紧集上多付 $L^2$ 量级。下文为纸面推导，待独立复核。

## 2. 先补全所有约数

记 $u_p=\log p/L$，$z_p=w+it\,\mathbf1_{p\notin S}$。固定 $n=rd$ 后，补全的约数和为

$$
\sum_{rd=n}\mu(d)r^{w/L}s(r)^{it/L}
 =\prod_{p^a\parallel n}
       \big(e^{az_pu_p}-e^{(a-1)z_pu_p}\big).
$$

提走每个局部因子的 $e^{a u_p}$，其余模至多为

$$
w_p=\min\big(2,2|\sin(tu_p/2)|+u_p\big).
$$

确实，对 $p\notin S$ 把 $e^{wu_p+itu_p}-1$ 在 $e^{itu_p}$ 处分开，用 $|e^{wu_p}-1|\le u_p e^{u_p}$。对 $p\in S$ 只需后一项。提走的因子之积为 $n^{1/L}\le e$。由[乘性权筛式 (1)、(3)](REFLECTED-FACTOR-SIEVE.md)，对所有 $t$，

$$
\frac L{S_I}\sum_{n\in I}\Lambda(M-n)
 \left|\sum_{rd=n}\mu(d)r^{w/L}s(r)^{it/L}\right|\ll P_L(t). \tag{3}
$$

这一步在每个 $n$ 的内部完成相消，对不同 $n$ 没有使用相消。以下须扣除 $d\le D$，它不再有上述乘积形式。

## 3. 带一个额外因子的莫比乌斯和

对 $(a,M)=1$ 定义

$$
U_a(x)=\sum_{\substack{d\le x\\(d,M)=1}}
     \mu(d)\frac{\varphi(a)}{\varphi(ad)},\qquad
 U_*(x)=\sum_{m\le x}\mu(m)/m .
$$

用 $U_a(x)=\sum_{j\le x} h_a(j)U_*(x/j)$ 定义卷积因子。对 $p^{-v}=y$，$h_a$ 的局部生成函数是

$$
\sum_{k\ge0}h_a(p^k)y^k=
 \begin{cases}
 (1-y/p)^{-1},&p\mid M,\\
 1,&p\mid a,\\
 (1-y/(p-1))/(1-y/p),&p\nmid aM .
 \end{cases}
$$

在第三种情形非常数项的绝对系数和为 $1/(p-1)^2$。因 $M$ 偶，有

$$
\sum_j |h_a(j)|\ll\mathfrak S(M),\qquad
 \sum_j |h_a(j)|\log j\ll\mathfrak S(M)(1+\log L),\qquad
 \sum_j |h_a(j)| j^{1/\sqrt L}\ll L^{O(1)} . \tag{4}
$$

前两式把 $p\mid M$ 的几何级数单列，利用 $\sum_{p\mid M}(\log p)/(p-1)\ll1+\log L$，在 $L^2$ 分段即得。第三式同[小模数篇第 2 节](../research-quantum/CROSS-PAIR-DIVISOR-MAIN.md)，$p\mid a$ 只会去掉第三类局部因子。对 $a=1$ 还有 $\sum_j h_1(j)=\mathfrak S(M)$。

沿用该篇的素数定理输入 $U_*(x)\ll_A(1+\log x)^{-A}$，卷积给出

$$
\begin{aligned}
 U_a(D)&\ll_{A,\eta} L^{-A},\\
 \int_0^\infty |U_a(e^v)|\,dv&\ll\mathfrak S(M),\\
 \int_0^\infty v |U_a(e^v)|\,dv&\ll\mathfrak S(M)(1+\log L).
 \end{aligned} \tag{5}
$$

第一式在 $j=\sqrt D$ 分段用 (4)，后二式逐项平移积分。

还需要在 $|\tau|$ 大时节省。对 $|w|\le1$、$\tau=t/L$，写 $\xi=w/L+i\tau$。则

$$
\left|\sum_{\substack{d\le D\\(d,M)=1}}
  \frac{\mu(d)\varphi(a)}{\varphi(ad)}\,d^{-\xi}\right|
 \ll\mathfrak S(M)
 \begin{cases}
 (1+|t|)/L,& |t|\le L,\\
 (1+|\tau|)^{1/8},& |t|>L.
 \end{cases} \tag{6}
$$

第一行把 $d^{-\xi}$ 部分求和，用 (5) 及 $|d^{-\xi}|\le e$。第二行先展开 $h_a$。对每个 $Y\le D$，在 $\sum_{m\le Y}\mu(m)m^{-1-\xi}$ 中，$\log m\le V=(1+|\tau|)^{1/8}$ 的部分用调和和界 $O(V)$。余下部分用 $U_*$ 部分求和，费用 $\ll_A(1+|\tau|)V^{1-A}$，取 $A\ge10$ 即够。然后用 (4) 第一式。只在高频段使用这种截断，低频仍须保留 $1/L$。

## 4. 剥去固定素数后的低段

记 $a\mid S^\infty$ 表示 $a$ 的素因子全在 $S$ 中。定义支撑在这些 $a$ 上的乘性系数 $c_t(1)=1$、$c_t(p^j)=1-p^{it/L}$，其中 $p\in S,j\ge1$。逐个素数望远镜相加得到

$$
s(r)^{it/L}=\sum_{a\mid r} c_t(a)(r/a)^{it/L},
 \qquad |c_t(a)|\le 2^{|S|}.
$$

在 $d\le D$ 的归一化和中先截 $a\le L^C$。大的 $a$ 用 $\Lambda\le L$、$\sum_{d\le D}1/d\ll L$ 以及
$\sum_{a>L^C,\ a\mid S^\infty}1/a\ll_S L^{-C/2}$，
费用 $\ll_{B,S} L^{B+3-C/2}$。取 $C>2(B+6)$。

先处理 $|t|\le L^{25}$。固定 $a,d$ 后，$n=rd$ 必为 $ad$ 的倍数，真实模数是 $ad$，不用另加互素条件。权函数为

$$
c_t(a)\,(n/d)^{w/L}(n/(ad))^{it/L}.
$$

在整个 $I$ 上，上确界与总变差之和为 $O_S(1+|t|)$。若 $(ad,M)>1$，反射端只能是整除 $M$ 的素数的幂，全部非单位项费用 $M^{o(1)}$，此处尚未乘 $L/S_I$。单位项用 [Bombieri–Vinogradov 最大式](https://personal.science.psu.edu/rcv4/Bombieri.pdf#page=3)及部分求和。给定 $a$ 后模数随 $d$ 单射，最多多付 $L^C$。先取精度 $M/L^{B+C+32}$，再取 $b_0$ 使 $L^C D$ 落在该水平内。则归一化误差为 $O(L^{-2})$。

余下的连续主项为

$$
\frac L{S_I}\int_I x^\xi
 \sum_{\substack{a\le L^C,\ a\mid S^\infty\\(a,M)=1}}
 \frac{c_t(a)a^{-it/L}}{\varphi(a)}
 \sum_{\substack{d\le D\\(d,M)=1}}
 \frac{\mu(d)\varphi(a)}{\varphi(ad)}d^{-\xi}\,dx . \tag{7}
$$

用 $\sum_{a\mid S^\infty}1/\varphi(a)<\infty$ 和 (6)，得到 $|t|\le L$ 时 $O(1+|t|)$，更高时 $O(L(1+|t|/L)^{1/8})$。两者都在 (1) 内。对于 $|t|>L^{25}$，原截断和直接用
$\sum_{n\in I}\tau(n)\le2\sum_{d\le\sqrt M}(H/d+1)\ll HL$
与 $\Lambda\le L$，归一化后至多 $O(L^3)$，已小于 $O(P_L(t))$。合并 (3)、(7)，对 $w$ 用单位圆柯西公式，得到 (1)。

## 5. 复平面延拓与分组误差

固定 $M,I,D,w$ 时，$\mathcal B_S(w,z;D)$ 是指数和，所有指数在 $[0,\rho]$。在右半平面用
$\mathcal B_S(w,z;D)e^{-\rho z}/(1+z)^\nu$，左半平面用
$\mathcal B_S(w,z;D)/(1-z)^\nu$，取实部为正的底数上的解析幂。由 (1) 两者在虚轴一致有界，半圆弧上对固定输入随半径趋于无穷而趋零。最大模原理再对 $w$ 用柯西公式即得 (2)。先让半径趋无穷，边界常数与输入无关。

**比较两种组号。** 对 $|t|\le L$，上述证明还给出

$$
|Z_S(it)-Z_\varnothing(it)|\ll_{B,\eta,S}
   (|t|/L)(1+|t|)^\nu+L^{-2}. \tag{8}
$$

在 (7) 中 $a=1$ 完全相同，$a>1$ 都带有 $O_S(|t|/L)$ 的系数。在完整乘积中逐个更换 $p\in S$ 的因子。对 $p^a\parallel n$，提出 $e^{a u_p}$ 后，更换的差至多 $O(|t|u_p(1+a u_p))$。这是先改 $e^{z_pu_p}-1$，再改前面的 $e^{(a-1)z_pu_p}$，后一步乘 $|e^{wu_p}-1|\ll u_p$。因 $au_p\le1$，差为 $O_S(|t|/L)$。对其余因子照用 (3)，把这一素数的局部权改为 1 即可。这里常数也允许依赖 $B,\eta$。紧频段中 (8) 趋零，高频下不能据此删除标签。

**适用边界。** (1) 没有断言 $Z_S(it)=o(1)$。只对原始对数标签、或剥去固定素数幂的对数标签使用了欧拉乘积。任意重排组号、任意改写反射列，通常不保留它。
