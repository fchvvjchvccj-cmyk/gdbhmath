# 把整除条件截到平方根，损失集中在哪些补数

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-h)　·　[26　一般整除模型的碰撞](../INDEX.md#t26)

2026-12-15 · [数学资产库](../MATH-ASSETS.md) · [奇偶与重数](ROUGH-PARITY.md) · [单因子容量](FACTOR-COVER-COST.md) · [旧见证匹配](FACTOR-MATCHING.md)

**问题。** [重数篇式 (2)](ROUGH-PARITY.md) 可以精确计数，但两项同时整除时，模数可能大到整个补数。能否只保留平方根以下的项，并且知道估计偏向哪个方向？下面用项目中[筛重合篇](SIEVE-OVERLAP.md)的平方自由约数和逐行容斥，得到一个单侧判据。它是纸面推导，未作 Lean 核验。

## 1. 精确的单侧公式

设 $M$ 是充分大的偶数，$1/5<\alpha\le1/4$，$z=M^\alpha$。对所有 $p\le M/2$ 的素数，只保留 $q=M-p$ 不含小于 $z$ 的素因子的行，记其集合为 $\mathcal R$。写 $G(M)$ 为无序素数分拆数。

对正整数 $q$，令 $\mu$ 为 Möbius 函数，写

$$
h(q)=\sum_{\substack{d\mid q\\ d\le\sqrt q}}\mu(d),\qquad
H=\sum_{p\in\mathcal R} h(M-p).
$$

令 $B_3$ 为 $q=abc$、$a<b<c$ 为三个不同素数且 $c<ab$ 的行数。这恰好是三个不同素因子都小于 $\sqrt q$ 的情形。则有

$$
\boxed{\displaystyle H=G(M)-2B_3-R,\qquad
0\le R\ll M^{1-\alpha}.}
\tag{1}
$$

这里 $R$ 是明确可数的重因子行数，见第 2 节。特别地，**$H>0$ 足以推出该偶数有素数分拆**。反向推断需要小心，$H$ 可以被 $B_3$ 拉低，即便存在素数分拆。

## 2. 分类证明与端点

由于 $q<M<z^5$，$q$ 至多有四个带重数的素因子。三个素因子的乘积大于 $\sqrt q$。于是

$$
h(q)=1-\#\{a\mid q:a\text{ 为素数},\ a\le\sqrt q\}
+\#\{a<b:a,b\text{ 为素数},\ ab\mid q,\ ab\le\sqrt q\}.
\tag{2}
$$

此处按不同素数计数，含平方因子的约数在 $\mu$ 中权为零。式 (2) 与[重数篇](ROUGH-PARITY.md)用素数幂分别计数的约定不同。

**平方自由的行。**

- $q$ 为素数时，只有 $d=1$，得到 1。
- $q$ 为两个或四个不同素数之积时，$d$ 与 $q/d$ 的 Möbius 值相同，且 $q$ 不是平方数。每对恰有一个不超过平方根，故半边和是 $\sum_{d\mid q}\mu(d)=0$ 的一半。
- $q=abc$，$a<b<c$ 时，$c>ab$ 给出小约数 $1,a,b,ab$，和为 0。$c<ab$ 给出 $1,a,b,c$，和为 $-2$。等号不可能。

**含重因子的行。** 下表中不同字母均为不同素数。直接用 (2) 得

| $q$ | $h(q)$ | 核对方法 |
| --- | --- | --- |
| $a^2,a^3,a^4$ | 0 | 只有 $1,a$ 有贡献，$a^2$ 情形要算上端点 |
| $a^2 b$ | $-\mathbf 1_{b<a^2}$ | $ab>\sqrt q$，只需检查 $b$ |
| $a^3 b$ | $-\mathbf 1_{b>a}$ | 两个素数均小于 $\sqrt q$，$ab\le\sqrt q$ 当且仅当 $b\le a$ |
| $a^2 b^2$ | 0 | $ab=\sqrt q$，端点贡献 $+1$ |
| $a^2 b c$ | $-\mathbf 1_{bc>a^2}$ | $ab,ac$ 恰有一个小于 $\sqrt q$，另查 $bc$ |

四因子行的每个素数都至多为 $M^{1-3\alpha}<\sqrt{M/2}$，这说明表中相应的单素数项都在截断内。令 $R$ 为表中取值 $-1$ 的总行数。每个含重因子的补数有某个素数 $a\ge z$ 满足 $a^2\mid q$，一行对应一个不同的 $q$。故 $R\le\sum_{a\ge z}M/a^2\ll M^{1-\alpha}$，得到 (1)。

**有限检查。** $q=105=3\cdot5\cdot7$ 的半边和为 $1-1-1-1=-2$，$q=165=3\cdot5\cdot11$ 同样为 $-2$，而 $q=255=3\cdot5\cdot17$ 给出 $1-1-1+1=0$。$q=225=3^2\cdot5^2$ 在端点 15 必须计入 $+1$。这些数只用于检查约数公式。

**适用边界。** 若允许五个大小相近的不同素因子，所有单素数和两素数乘积都可能低于平方根，而三个素数的乘积都超过平方根。此时 $h=1-5+10=6$，合数会贡献正数。例如五个素数均在 $[K,2K]$、$K>32$ 即可。故 (1) 的单侧性依赖筛选阈值对因子个数的限制。

## 3. 改为所有行共用的截断点

令 $L=\log M$，$W(M)=\prod_{\ell\mid M,\ \ell\ {\rm prime}}(1-1/\ell)^{-1}$，$U_M=W(M)M/L^2$。固定 $\beta>0$，令 $Y=\sqrt M/L^\beta$，对正整数 $d$ 记

$$
F(d)=\#\{p\in\mathcal R:d\mid M-p\},\qquad
H_Y=\sum_{d\le Y}\mu(d)F(d).
$$

则有

$$
\boxed{\displaystyle H_Y=G(M)-2B_3+
O_\beta\left(U_M\frac{\log\log M}{\log M}\right).}
\tag{3}
$$

**证明。** 对充分大的 $M$，$Y<\sqrt{M/2}\le\sqrt q$。因此只需检查 $(Y,\sqrt M]$ 中的平方自由约数。非零贡献至多来自素数或两个不同素数的乘积，且各素因子都至少为 $z$。

对这样的 $d$，[覆盖篇第 2 节](FACTOR-COVER-COST.md)的证明原样给出 $F(d)\ll U_M/d$。具体地，以 $t=(M-p)/d$ 为变量，对 $s\le\lfloor M^{1/16}\rfloor$ 的素数禁用 $0,Md^{-1}\bmod s$，因为 $d$ 的每个素因子都大于筛限，故 $d$ 可逆。误差 $O(M^{3/8})$ 能被吸收，因为 $M/d\ge\sqrt M$。

对单素数项，[Mertens 公式](https://personal.science.psu.edu/rcv4/571s25/Class571-01.pdf#page=109)给出 $\sum_{Y<a\le\sqrt M}1/a\ll_\beta(\log L)/L$，这里及以下 $a,b$ 只取素数。对两素数项，放宽顺序限制，得

$$
\sum_{\substack{a,b\ge z\\Y<ab\le\sqrt M}}\frac1{ab}
\le\sum_{z\le a\le\sqrt M/z}\frac1a
\sum_{Y/a<b\le\sqrt M/a}\frac1b
\ll_\beta\frac{\log L}{L}.
$$

内层下限至少为 $z/L^\beta$，上下限之比为 $L^\beta$，所以 Mertens 误差一致为 $O(1/L)$，主项为 $O_\beta((\log L)/L)$。外层倒数和有界。于是 $|H_Y-H|\ll_\beta U_M(\log L)/L$。结合 (1)，吸收 $R$ 得 (3)。

**只需要下界时还可省一步。** 去掉大于 $Y$ 的双素数项只会减小和。由 (1)–(2) 逐行就有

$$
G(M)\ \ge\ H_Y-\sum_{\substack{Y<a\le\sqrt M\\a\ {\rm prime}}}F(a).
\tag{4}
$$

所以只需估计大素数的尾部就能获得下界。若 $H_Y\ge cU_M$ 对充分大的偶数一致成立，$c>0$ 固定，则 $G(M)\ge cU_M/2$ 最终成立。这一前提尚无证明。

## 4. 与反例传播、平均分布的关系

如果 $M$ 真是反例，(1) 要求 $H=-2B_3-R$。由 (3)，若某条传播路线还能证明 $H_Y=o(U_M)$，它也必须解释为什么 $B_3=o(U_M)$。反过来，若能同时证明 $H_Y\ge-o(U_M)$ 和 $B_3\gg U_M$，也足以得到大量分拆。这两项需在同一个偶数上控制。

这里 $d\le Y$ 只约束显式约数。$F(d)$ 还要求 $M-p$ 不带小于 $z$ 的素因子。展开这个条件会出现 $de$ 一类更大的模数，其中 $e$ 来自小素数的乘积。即使对 $d$ 本身已有素数在等差数列中的平均分布估计，也不能直接删掉该条件。式 (3) 分离了截断损失，仍未解决这一筛法困难。

## 5. 补充一个联合总数后

2026-12-16 · 在 $\alpha=0.24$ 时，另给同一行中 $[z,M^{1/3}]$ 与 $(M^{1/3},\sqrt M]$ 两组不同素因子个数的乘积总和 $T_\times$。所有跨组对都是真约数，显式模数在 $(\sqrt M,M/z]$ 内。用[跨组筛权式 (2)、(8)](../research-quantum/CROSS-PAIRS.md)可从整批 $F(d),d\le\sqrt M$ 和 $T_\times$ 给出单侧下界，剩余多扣为 $O(U_M/\log M)$。不能直接把 $T_\times$ 加到式 (1) 的 $H$ 上，必须处理两个平方根之间的差别。

详见[联合项的双线性表达与目标平均](../research-quantum/CROSS-PAIR-ANALYSIS.md)和[同数据子集的计数差](../research-quantum/CROSS-PAIR-DATA.md)。前者还没有给指定偶数的正下界，后者没有构造完整补数集合的反例。均为纸面推导。
