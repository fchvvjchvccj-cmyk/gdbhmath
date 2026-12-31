# 每个模数只留一个整除总数，素数个数能还原到多准

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-d)　·　[22　因子取整与临界精度](../INDEX.md#t22)

2026-12-15 · [数学资产库](../MATH-ASSETS.md) · [最大素因子递推](ORDERED-DIVISORS.md) · [置换构造](CYCLE-COLLISIONS.md) · [半素数链](SEMIPRIME-CHAINS.md)

**结论。** 对一般的筛后整数集合，下面给出同一数量级的上、下界。对哥德巴赫补数，能证明更小的误差上界，两个下界构造都没有保证另一端为真素数。这里把这两个输入范围分开。本文是纸面推导，未作 Lean 核验。

## 1. 两种输入和一个共同的估计量

设 $k\ge2$ 固定，$1/(k+1)\le\alpha<1/k$ 固定，取充分大的 $M$。记

$$
L=\log M,\qquad z=M^\alpha,\qquad \gamma=1-1/k,\qquad
\mathcal Q=\{q\in\mathbb N:M/2\le q<M,\ \forall\ell\in\mathbb P,\ \ell\mid q\Rightarrow \ell\ge z\}.
$$

于是 $\Omega(q)\le k$。考虑以下两种集合 $\mathcal A$ 及其计数尺度 $B$。

| 输入条件 | $B$ |
| --- | --- |
| $\mathcal A\subseteq\mathcal Q$ 任意 | $M/L$ |
| $M$ 偶，$\mathcal A\subseteq\mathcal Q$，每个 $M-q$ 都是素数 | $U_M=W(M)M/L^2$，其中 $W(M)=\prod_{\ell\mid M,\ \ell\ {\rm prime}}(1-1/\ell)^{-1}$ |

以 $P(\mathcal A)$ 记其中的素数个数。给定的全部数据是

$$
F_{\mathcal A}(d)=\#\{q\in\mathcal A:d\mid q\},\qquad 1\le d\le D=M^{\gamma-\delta}.
$$

不同 $d$ 各给一个总数，不知道相应的 $q$ 落在哪一段。令 $0\le\delta\le\delta_0$，其中

$$
\delta_0=\min\left(\frac1{4k(k-1)},\frac{1/k-\alpha}{4}\right).
$$

由[递推篇式 (5)](ORDERED-DIVISORS.md)取 $X=M$，使用同一组整数权

$$
T_D=\sum_{\substack{d\le D\\ \Omega(d)\le k-1}}w_M(S(d))F_{\mathcal A}(d)
$$

可得对这两种输入都成立的估计

$$
\boxed{\displaystyle
\left|P(\mathcal A)-T_D\right|\ll_{k,\alpha}
B\left(\delta^{k-1}+\frac1L\right).}
\tag{1}
$$

权的绝对值有只依赖 $k$ 的上界，$\delta$ 可以随 $M$ 变化。取全体符合第二行条件的补数，$P(\mathcal A)=G(M)$。因而在 $D=M^{2/3}$、$\alpha=1/4$ 时，若能统一证明 $T_D\ge cU_M$，其中 $c>0$ 固定，就有 $G(M)\ge cU_M/2$ 对充分大的偶数成立。这个正下界尚待证明。

## 2. 一个模数最多占多少行

只需考虑 $d\le M^\gamma$ 且所有素因子都至少为 $z$ 的模数。两种情形都有

$$
F_{\mathcal A}(d)\ll_k B/d .
\tag{2}
$$

写 $q=dt$，取 $J=\lfloor M^{1/(12k)}\rfloor$。第一种情形对每个素数 $s\le J$ 禁用 $t\equiv0\bmod s$。用[筛重合篇式 (1)–(2)](SIEVE-OVERLAP.md)的一维情形，调和和参数取 $J$，得 $O_k(M/(dL)+J^6)$。

第二种情形再禁用 $t\equiv Md^{-1}\bmod s$，仅在 $s\mid M$ 时两类相同，特别是 $s=2$。不超过 $J$ 的素数端点 $M-q$ 单列至多 $J$ 行。与[因子覆盖篇第 2 节](FACTOR-COVER-COST.md)相同，取两个调和和参数均为 $\lfloor\sqrt J\rfloor$，上界为 $O_k(U_M/d+J^6+J)$。因为 $M/d\ge M^{1/k}$，两处的附加项都能吸收。该证明也适用于 $d=1$。

## 3. 去掉区间时，误差只出现在少数模数上

先取 $D_*=M^\gamma$。把逐行的 $w_q(S(d))$ 换为 $w_M(S(d))$。若权重有变，由[递推篇式 (7)](ORDERED-DIVISORS.md)，必有某组指数满足

$$
M/2\le p_1^{e_1}\cdots p_j^{e_j}\le M,\qquad
d=p_1\cdots p_j,\quad j\le k-1,\quad e_i\in\{0,1,2\},\quad \max e_i=2 .
\tag{3}
$$

固定一个指数为 2 的位置和其余素因子，该位置的素数只能在一个端点比至多为 $\sqrt2$ 的区间里，且至少为 $z$。由 [Mertens 公式，定理 19](https://personal.science.psu.edu/rcv4/571s25/Class571-01.pdf#page=108)，这个位置的倒数和为 $O_\alpha(1/L)$，其余每个位置在 $[z,M]$ 的倒数和为 $O_\alpha(1)$。允许重复有序枚举只会增加上界。因此满足 (3) 的全部模数的倒数和为 $O_{k,\alpha}(1/L)$。由 (2) 和权重有界，代换总误差为 $O_{k,\alpha}(B/L)$。

**有限表也能给出证书。** 对每个 $d\le D_*$，分别取 $w_X(S(d))$ 在 $[M/2,M)$ 上的最小值 $l_d$ 和最大值 $u_d$。只处理 $\Omega(d)\le k-1$，其余两个权均置零。则

$$
\sum_{d\le D_*}l_d F_{\mathcal A}(d)\le P(\mathcal A)\le
\sum_{d\le D_*}u_d F_{\mathcal A}(d).
\tag{4}
$$

两端都是可直接核对的整数。由 (3)，区间宽度为 $O_{k,\alpha}(B/L)$。若只为判定存在，左端至少为 1 即可，无须把渐近估计的常数显式化。这一步沿用项目的逐行覆盖证书，保留每个整除事件自己的系数上下限。

## 4. 降低模数上限时，漏掉的因子必须同时接近同一尺度

若 $j=\Omega(d)\le k-2$ 且 $w_M(S(d))\ne0$，就有 $d\le M^{(k-2)/(k-1)}<D$，这里 $d=1$ 也满足。只需看长度为 $k-1$、$D<d\le D_*$ 的项。由 $d\max S(d)\le M$，每个素因子都小于 $M^{1/k+\delta}$。再用 $d>D$ 和其余 $k-2$ 项的上界，得到

$$
M^{1/k-(k-1)\delta}<p_i<M^{1/k+\delta}\qquad(1\le i\le k-1).
$$

每个位置的素数倒数和为 $O_k(\delta+1/L)$。用 (2) 后，删去这些项的误差至多为 $O_{k,\alpha}(B(\delta+1/L)^{k-1})$。结合第 3 节即得 (1)。

## 5. 四次方根筛选时，只用正负整数的下界

专取 $\alpha=1/4$、$k=3$。以下 $F=F_{\mathcal A}$，求和的 $\ell,a,b$ 都是素数。用整批总数定义

$$
\boxed{\displaystyle
\mathcal L_M=F(1)-\sum_{z\le\ell<\sqrt M}F(\ell)
+\sum_{\substack{z\le a\le b\\ ab^2<M/2}}
(1+\mathbf1_{a<b})F(ab).}
\tag{5}
$$

最大模数不超过 $(M/2)^{2/3}$，这里取 $M$ 充分大。记 $E_2$ 为 $q=ab\in\mathcal A$ 且 $a<b<\sqrt M$ 的行数。写 $\omega(q)$ 为不同素因子个数。则有**无隐含常数**的修正式

$$
\boxed{\displaystyle
P(\mathcal A)=\mathcal L_M+E_2+
\sum_{\substack{abc\in\mathcal A,\ a\le b\le c\ {\rm primes}\\ab^2\ge M/2}}
(\omega(abc)-1).}
\tag{6}
$$

**证明。** 素数行贡献 1。两因子行至少有一个素因子小于 $\sqrt M$，没有合格的双因子项。只有不同的两个素因子都在求和范围时贡献 $-1$，其余贡献 0。

对三因子行 $q=abc$、$a\le b\le c$，有 $ab\ge\sqrt M$，所以 $c=q/(ab)<\sqrt M$，全部不同素因子均被扣除。双因子项若出现，必是删去严格最大的素因子后余下的那一对，因为 $ab^2<M/2\le q$ 强制余因子大于 $b$。因此当 $ab^2<M/2$ 时 $c>b$，加回的 $1+\mathbf1_{a<b}$ 正好是 $\omega(q)-1$。当 $ab^2\ge M/2$ 时没有加回项，得到 (6)。特别地，$a=b=c$ 临界行的修正为 0。

**两项损失的位置。** $E_2$ 的两因子都在 $(\sqrt M/2,\sqrt M)$。第二项的行满足 $M/2\le ab^2\le q<M$，从而 $b\le c<2b$。两种修正项分别可由 (2) 对 $\ell\in(\sqrt M/2,\sqrt M)$ 和 $ab$ 满足 $M/2\le ab^2<M$ 求和控制，后者固定 $a$ 再求 $b$ 的倒数和。故

$$
0\le P(\mathcal A)-\mathcal L_M\ll B/L .
$$

对真实偶数，$\mathcal L_M\ge1$ 即足以证明存在分拆。若想从旧反例推出新反例，则新目标必须满足 $\mathcal L_M$ **恰好等于两种修正项之和的相反数**。只证明 $\mathcal L_M\le0$ 仍不够。这是一个可以实际检验传播论证方向的条件。

## 6. 对任意筛后子集，误差量级可以确定

定义在给定整除总数下，素数个数仍可能相差多少，

$$
\Delta(D)=
\max_{\substack{\mathcal A,\mathcal B\subseteq\mathcal Q\\
F_{\mathcal A}(d)=F_{\mathcal B}(d)\ (1\le d\le D)}}
\left|P(\mathcal A)-P(\mathcal B)\right|.
$$

则在第 1 节的参数范围内，

$$
\boxed{\displaystyle
\Delta(D)\asymp_{k,\alpha}
\frac{M}{L}\left(\delta^{k-1}+\frac1L\right).}
\tag{7}
$$

上界由 (1) 对同一个 $T_D$ 用两次。若 $\delta L$ 超过一个只依赖 $k,\alpha$ 的常数，[置换构造](CYCLE-COLLISIONS.md)给出 $\gg_{k,\alpha}\delta^{k-1}M/L$ 的下界。[半素数链](SEMIPRIME-CHAINS.md)则对整个范围给出 $\gg_{k,\alpha} M/L^2$。当 $\delta L$ 有界时第一项已被第二项控制。两种构造取较大者即可，不需要它们用到的数互不重复。

对任何仅依赖这些总数的实数估计，最坏绝对误差至少为 $\Delta(D)/2$，因为同一份输入必须返回同一个数。若不限制计算成本，在每一批可行输入上取最大值和最小值的中点即达到该误差。式 (1) 给出了达到同阶误差的显式线性估计。

| 允许的最大因子个数 | 模数上限 $D$ | 一般子集上 $\Delta(D)$ 的量级 | 另一端为素数时已得的误差上界 |
| --- | --- | --- | --- |
| 3 | $M^{2/3-\delta}$ | $(M/L)(\delta^2+1/L)$ | $O(U_M(\delta^2+1/L))$ |
| 4 | $M^{3/4-\delta}$ | $(M/L)(\delta^3+1/L)$ | $O(U_M(\delta^3+1/L))$ |

每行均沿用相应的 $\alpha,\delta$ 范围。固定降低一点指数，就能在一般子集里损失正比例的信息。取 $\delta=0$ 时仍有 $M/L^2$ 量级的差异。用 $O_k(1)$ 个指定区间取代每个总数，则[递推篇](ORDERED-DIVISORS.md)在该端点给出精确答案。

**对反例传播的含义。** 传递相同的小模数总数，并不能在一般子集之间传递“没有素数”。真正的补数来自同一个反射条件 $M-q\in\mathbb P$。要把一般子集的下界也用于真素数，必须额外实现这一条件。反过来，即使真实分拆的估计误差为 $O(U_M/L)$，仍然不足以仅凭误差的量级区分 0 和 1。
