# 同时清空多个偶数的全部素数分拆，最少要删多少素数

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-g)　·　[01　稠密素数集的分拆损失](../INDEX.md#t01)

2026-12-16 · [数学资产库](../MATH-ASSETS.md) · [有限筛](SIEVE-OVERLAP.md) · [单目标的分拆间距](GOLDBACH-SPACING.md) · [接近最省时的同余结构](GOLDBACH-LOSS-INVERSE.md) · [给定相对位置的构造](PRESCRIBED-GAPS.md)

**问题。** 删除一个素数会同时影响许多目标。固定目标个数 $K$，允许事后从分拆充足的偶数中选出最容易一起清空的 $K$ 个。下面给出整个 $K$ 范围内相差常数倍的上下界。论证涉及真实素数，未使用黎曼猜想。以下为纸面推导，待独立复核，未判断文献优先权。

## 1. 结论与量词

令 $X$ 为充分大整数，$L=\log(2X)$，$F(n)=n/\varphi(n)$，$\ell(t)=1+\log\log(3t)$（$t\ge1$）。对每个偶数 $N\in[X,2X]$ 写

$$
S_N=\{p\in\mathbb P:N-p\in\mathbb P\},\qquad
\mathcal G=\{N:|S_N|\ge c_0 XF(N)/L^2\}.
$$

这里 $S_N$ 计有序分拆的第一个端点，若有中点也计一次。取足够小的固定 $c_0>0$，使 $|\mathcal G|\ge X/3$。这由[间距篇第 3 节](GOLDBACH-SPACING.md)引用的 [Matomäki–Radziwiłł–Tao 定理 1.3(iv)](https://arxiv.org/pdf/1707.01315v3#page=8) 得到。只在需要大量合格目标时使用这个输入。

对 $1\le K\le|\mathcal G|$，在所有 $\mathcal A\subseteq\mathcal G$、$|\mathcal A|=K$ 及所有使每个 $N\in\mathcal A$ 都不属于 $(\mathbb P\setminus D)+(\mathbb P\setminus D)$ 的素数集合 $D$ 中，取 $|D|$ 的最小值 $\mathcal C(X,K)$。记

$$
\lambda_K=\ell(X/K),\qquad
B_K=\frac{K}{1+K\lambda_K/L}\asymp\min(K,L/\lambda_K).
$$

则一致地有

$$
\boxed{\displaystyle
\mathcal C(X,K)\asymp_{c_0}\frac{X}{L^2}B_K .}
\tag{1}
$$

下界对每一批指定的合格目标成立，甚至允许只破坏各自固定正比例的分拆。上界要选目标。若要求清空的恰好只有这一批，本文的上界不作这种保证。

## 2. 三个素数条件的公共因子

由[有限筛式 (3)](SIEVE-OVERLAP.md)，对 $N\ne M$ 有

$$
|S_N|\ll XF(N)/L^2,\qquad
|S_N\cap S_M|\ll \frac X{L^3}
 \frac{F(N)F(M)F(|N-M|)}{F((N,M))}.
\tag{2}
$$

事实上，第二次取偏移 $0,N,M$。一个素数处这三项占三个、两个、一个余数时，局部乘积的指数分别为 $0,1,2$。只要发生一次碰撞就有一个差被整除。三项全等时，三个差都被整除，必须减去一次。这就是最大公因数分母的来历。若所有余数均被禁用，有限筛中单列的常数个例外也满足此上界。允许绝对值一次式只会扩大计数。

**对任意挑出的 $K$ 个整数求和。** 对任意 $N\in[X,2X]$ 及任意 $K$ 个不同的 $M\in[X,2X]$（略去 $M=N$），有

$$
\boxed{\displaystyle
\sum_{M\ne N}\frac{F(M)F(|M-N|)}{F((N,M))}
=\sum_{M\ne N} F(M|M-N|)\ll K\lambda_K.}
\tag{3}
$$

取 $y=\max(2,\log(2X/K))$，$F_{>y}$ 表示只保留大于 $y$ 的素因子。小素数部分至多 $\prod_{p\le y}(1-1/p)^{-1}\ll\log(2y)\asymp\lambda_K$，见[有限筛的乘积界](SIEVE-OVERLAP.md)。令 $b=y$。对 $p>y$ 有 $a_p=(1-1/p)^{-2b}-1\ll b/p$，因为 $b/p\le1$。展开为平方自由约数和，得

$$
\sum_{n\le2X}F_{>y}(n)^{2b}
\le 2X\prod_{p>y}(1+a_p/p)
\ll X\exp\left(Cb\sum_{n>y}n^{-2}\right)\ll X .
$$

对 $F_{>y}(M)F_{>y}(|M-N|)$ 取 $b$ 次方，先在全区间用柯西不等式，注意同一距离最多出现两次。再对挑出的 $K$ 项用 Hölder，和至多为 $K(CX/K)^{1/b}\ll K$。这一步允许 $K$ 与 $X$ 同阶，把每项直接放大成 $\ell(X)$ 会丢掉这一范围的精度。

## 3. 下界、独占端点和改权

若 $D$ 破坏每个目标至少 $\eta>0$ 比例的有序分拆，则 $|D\cap S_N|\ge\eta|S_N|/2$。令 $b(p)=\sum_{N\in\mathcal A}\mathbf1_{p\in S_N}/F(N)$。由 (2)、(3)，

$$
\sum_{p\in D}b(p)\gg_{\eta,c_0} KX/L^2,\qquad
\sum_p b(p)^2\ll\frac{KX}{L^2}\left(1+\frac{K\lambda_K}{L}\right).
$$

柯西不等式给出 (1) 的下界。若 $K\lambda_K=o(L)$，对每个目标，(2)、(3) 还给出

$$
\#\left(S_N\cap\bigcup_{M\in\mathcal A\setminus\{N\}} S_M\right)
\ll |S_N|\, K\lambda_K/L .
$$

去掉碰到公共端点的分拆后，每个目标仍保留 $1-o(1)$ 比例的分拆。它们之间再无端点冲突。此时对**任意指定**的这批目标，最少删点数为 $(1+o(1))\sum_{N\in\mathcal A}|S_N|/2$。上界逐目标删大端点，至多另有 $K$ 个中点。

**实权版。** 给定 $0\le u(p)\le2\log p$，令 $e(p)=u(p)-\log p$，记 $G_u(N)=\sum_{p+q=N}u(p)u(q)$，$G=G_{\log}$。对任意一批 $K$ 个不同的偶数，甚至无需合格下界，

$$
\boxed{\displaystyle
\sum_{N\in\mathcal A}\frac{|G_u(N)-G(N)|^2}{F(N)}
\ll X(1+K\lambda_K/L)\sum_{p\le2X}|e(p)|^2 .}
\tag{4}
$$

展开两因子之差，绝对值至多 $3L\sum_{p\in S_N}|e(p)|$。取行向量 $v_N=L\mathbf1_{S_N}/\sqrt{F(N)}$。内积矩阵 $A_{NM}=\langle v_N,v_M\rangle$ 非负对称，令 $d_N=\sqrt{F(N)}$。由 (2)、(3) 有 $\sum_M A_{NM}d_M\ll X(1+K\lambda_K/L)d_N$。代入 $2|a_Na_M|\le |a_N|^2d_M/d_N+|a_M|^2d_N/d_M$ 并对偶，即得 (4)。

对合格目标，去掉含小于 $\sqrt X$ 端点的至多 $2\sqrt X$ 行后，有 $G(N)\gg_{c_0}XF(N)$。若对 $K$ 个合格目标同时造成至少固定正比例的变化，则必有 $\sum_{p\le2X}|e(p)|^2\gg XB_K$。由 (1) 上界的删点例子可达此阶。

## 4. 用一组小素数统一限制可用端点

先取 $F(N)\le C_0$ 的合格目标。由[间距篇式 (3)](GOLDBACH-SPACING.md)的一阶情形，$C_0$ 足够大时至少有 $X/4$ 个。对其中任意 $K\le X/4$ 个逐个删大端点，合计 $O(KX/L^2)$ 个。

另一种选法利用 $R=X/K$。若 $R$ 不超过一个充分大的固定常数，删去全部不超过 $2X$ 的素数，代价为 $O(X/L)$，已足够。以下设 $R$ 较大，取 $y=c\log R$，$W=\prod_{p\le y}p$，$c$ 为足够小的正绝对常数。由 $\sum_{p\le y}\log p\ll y$ 有 $2\le W\le\sqrt R$，且

$$
W/\varphi(W)\asymp\log(2y)\asymp\ell(R).
$$

乘积下界只需在倒数展开中保留 $n\le y$，上界同第 2 节。对每个模 $W$ 的偶剩余类 $a$ 定义可用端点集合

$$
P_a=\{p\le2X:p\in\mathbb P,\ (a-p,W)=1\}.
$$

每个 $p$ 最多参与 $\varphi(W)$ 个类，故 $\sum_{a\ \text{偶}}|P_a|\le\pi(2X)\varphi(W)$。除至多 $W/32$ 个类外，均有 $|P_a|\ll X/(L\ell(R))$，取足够大的隐含常数即可。被排除的类合计至多包含 $(W/32)(X/W+1)<X/8$ 个目标。于是余下某个类至少包含 $X/(8W)\ge K$ 个上述合格目标，最后一步取 $R$ 充分大。

对这一类中的目标 $N$，若 $p+q=N$，则要么 $q\mid W$，要么 $p\in P_a$。所以删掉 $P_a$ 和 $W$ 的素因子即可，合计 $O(X/(L\ell(R)))$ 个。结合逐个删点的界得到 (1)。这里没有使用大模数下的素数等分布。

**两个尺度。** 当 $K\le X^{1-\varepsilon}$ 时，$\lambda_K\asymp_\varepsilon\ell(X)$，转折发生在 $K$ 约为 $L/\ell(X)$ 时。若 $K$ 已与 $X$ 同阶，就要删去正比例的素数。另一方向见[反推共同余数](GOLDBACH-LOSS-INVERSE.md)，对相对位置事先给定的少量目标则见[平衡代价](PRIME-BALANCE-PRICE.md)。
