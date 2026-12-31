# 只检查原序列的有限多个互素条件，恢复全体单位抽取

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-p)　·　[递推、格点计数与周期级数](../contents/new-notes.md#group-2)

[总览](PAIR-METHODS.md) · [平方自由调和权](PAIR-TOTIENT.md) · [多阶同时消失](PAIR-JORDAN.md)

## 1. 有限互素条件

给定周期为 $N$ 的复序列 $f$。令 $M=\operatorname{lcm}(N,2)$，$G=(\mathbb Z/M\mathbb Z)^\times$，$Q$ 为所有整除 $N$ 的奇素数之积，允许 $Q=1$。用 $k\ge2$，$h\ge1$，采用 [Jordan 函数](https://mathworld.wolfram.com/JordanTotientFunction.html)

$$
J_h(n)=n^h\prod_{p\mid n}(1-p^{-h}),\qquad
 a(n)=\frac{n^h}{J_h(n)} .
$$

也可取普通权 $a=1$。记 $k$-free 为无素数 $k$ 次幂因子，置

$$
S_W(r,X)=\sum_{\substack{n\le X,\ n\ k\text{-free}\\(n,W)=1}}
 \frac{a(n)f(rn)}n,\qquad W\text{ 为正奇数}.
$$

例如 $k=2,h=1$ 就是[研究台平方自由调和核](PAIR-TOTIENT.md)的周期倍数。这里只考虑收敛到零。对每个 $r\in G\setminus\{1\}$ 选**一个** $p_r\ge5$，满足 $p_r\equiv r\bmod M,\ p_r\nmid W$，且 $p_r$ 为素数。存在性来自 [Dirichlet 算术级数定理](https://kskedlaya.org/ant/chap-primes-in-ap.html)。

**定理 T。** 以下两条等价。

- $S_W(r,X)\to0$ 对所有 $r\in G$ 成立。
- 仅用原序列，$S_W(1,X)\to0$，且 $S_{Wp_r}(1,X)\to0$ 对所挑的每个 $p_r$ 成立。

这一步不要求 $f$ 为有理值，不需要预先知道其他级数是否收敛。更一般地，可用任意积性权 $a(n)/n$。只需每个选中的 $p$ 都满足 $c_1\ne0$ 和 $2A_p+D_p<1$，其中

$$
c_i=a(p^i)/p^i,\qquad
 A_p=\sum_{i=1}^{k-1}|c_i|,\qquad
 D_p=\sum_{i=2}^{k-1}|c_i/c_1|.
$$

对本页两类权，$A_p\le p/(p-1)^2,\ D_p\le1/(p-1)$。因此 $p\ge5$ 就有 $2A_p+D_p\le7/8$。

### 证明

写 $F_r(X)=S_W(r,X)$，$B_{p,r}(X)=S_{Wp}(r,X)$。按 $p$ 的指数拆开有限和，

$$
F_r(X)=B_{p,r}(X)+\sum_{i=1}^{k-1}c_i B_{p,rp^i}(X/p^i). \tag{1}
$$

正向由 $A_p<1$ 直接得到。先取 $r$ 与 $Y\le X$ 上的最大模，有 $\max|B|\le\max|F|+A_p\max|B|$，故 $B$ 一致有界。再令 $X\to\infty$ 取上极限，此时对固定 $p,i$ 有 $\lfloor X/p^i\rfloor\to\infty$，故 $B$ 的最大模上极限不超过自身的 $A_p$ 倍。即得趋零。这也表明，第一条自动给出 $W$ 乘任意有限多个不整除 $2NW$ 的素数后的相同结论，只须各处 $A_p<1$。两类标准权中 $p=3$ 也满足这一点。

逆向令 $p=p_r$。在 (1) 中用下标 1 和上界 $pX$，移项得

$$
B_{p,r}(X)=
 \frac{F_1(pX)-B_{p,1}(pX)}{c_1}
 -\sum_{i=2}^{k-1}\frac{c_i}{c_1} B_{p,p^i}(X/p^{i-1}). \tag{2}
$$

首项已知趋零。取 $E(X)$ 为所有这些首项的绝对值与 $|F_1(X)|$ 之最大值。设 $A=\max_p A_p,\ T=\max_p(A_p+D_p)$。若下标集合为空则无事可证。由 (1)、(2) 对所有 $r$ 有 $|F_r(X)|\le E(X)+T B^*(X)$，其中 $B^*(X)$ 是所有 $p,r,Y\le X$ 的 $|B_{p,r}(Y)|$ 的最大值。再把 (1) 用于任意 $p,r$ 得

$$
B^*(X)\le\sup_Y E(Y)+(T+A)B^*(X).
$$

对于标准权 $T+A\le7/8$。对一般权若不同 $p$ 的最大值不同时达到，可以改用每个 $p$ 自己的界 $B_p^*(X)\le F^*(X)/(1-A_p)$，再代入 (2) 和 (1)，得

$$
F^*(X)\le\sup_Y E(Y)+\max_p\frac{A_p+D_p}{1-A_p} F^*(X).
$$

系数严格小于一，因此无论哪种情形，各序列均一致有界。对原来的 (1)、(2) 而非前缀最大值取上极限，由同一组不等式和 $E(X)\to0$ 即知所有上极限为零。$X$ 可以只取整数，各次除法均向下取整。证毕。

## 2. 从互素条件恢复有限行

现在要求 $S_W(1,X)\to0$ 对**每个**正奇数 $W$ 成立，采用标准的两类权。由定理 T，只需取 $W\mid Q$ 和前述 $Wp_r$，故至多 $2^{\omega(Q)}\varphi(M)$ 项互素测试。若只关心某一给定的 $W$，则直接用定理 T。下面将全部测试进一步化成有限行。

对 $D\mid Q$ 记 $E_D$ 为所有 $e\mid(2Q)^{k-1}$ 中，其不同奇素因子乘积恰为 $D$ 者。定义

$$
B_D(r)=\sum_{e\in E_D}\frac{a(e)}e f(er),\qquad
 H_D=\sum_{e\in E_D}\frac{a(e)\log e}e\sum_{r\in G}f(er) .
$$

**全部奇数互素条件等价于**

$$
B_D(r)=0\quad(D\mid Q,\ r\in G),\qquad H_D=0\quad(D\mid Q). \tag{3}
$$

有理权和有理序列时，后一式可将每个 $\log e$ 换成各个 $v_p(e)$ 逐项核验，因为不同素数的对数在有理数上独立。

**证明。** 先由定理 T 恢复全部单位方向。对 $W\mid Q$，通过 $W=Q/c$ 在 $c\mid Q$ 上作除数反演，就能只留下 $E_D$。将每个整数写成 $ex$，其中 $(x,2Q)=1$。对 $2Q$ 外的素数 $p$，去掉 $x$ 上的权和无幂限制所需的卷积核有局部多项式

$$
(1-z/p)\left(1+a(p)\sum_{i=1}^{k-1}(z/p)^i\right)
 =1+\frac{a(p)-1}{p}z-\frac{a(p)}{p^k}z^k. \tag{4}
$$

所有非恒定系数的模之和不超过 $2/(p(p-1))$。故去掉首项后的全局绝对和小于一，见[定理 S 的估计](PAIR-TOTIENT.md)。由[定理 Q](PAIR-TILES.md)双向转移，现在只须判断对所有 $r\in G$，

$$
\sum_{e\in E_D}\frac{a(e)}e
 \sum_{\substack{x\le X/e\\(x,M)=1}}\frac{f(erx)}x\ \longrightarrow\ 0 . \tag{5}
$$

把每个内和的上界换成 $X$，新增的尾段趋于 $\log e$ 乘相应序列的均值。由于 $r$ 是单位，所有新增量之和恰为 $H_D/M$。所以 (5) 等价于
$\sum_{x\le X,(x,M)=1} B_D(rx)/x\to H_D/M$ 对所有 $r$ 成立。收敛首先迫使 $\sum_{r\in G}B_D(r)=0$，再把全部 $r$ 的式子相加得 $H_D=0$。

若 $f$ 有理，直接对支撑在单位上的 $B_D$ 使用 [Okada 单位列](PAIR-DIGAMMA.md)，得到 $B_D=0$。若 $f$ 为复数值，将 $B_D$ 在有限群 $G$ 上按特征展开。平凡特征的系数已为零，其他每个特征的系数乘 $L(1,\chi)$ 后为零。由 [Dirichlet 非消失定理](https://kskedlaya.org/ant/chap-primes-in-ap.html)，这些系数全为零。反过来 (3) 直接推出 (5)，再恢复被消去的外部因子和互素条件即可。

## 3. 平方自由数和欧拉函数的完整分类

令 $k=2,h=1$。则 $E_d=\{d,2d\}$，$a(e)/e=1/\varphi(e)$，两项权相等。因此 (3) 正好是

$$
f(2dr)=-f(dr)\quad(r\in G),\qquad
 \sum_{r\in G} f(dr)=0\qquad(d\mid Q). \tag{6}
$$

在某个 $d$ 处，第二个等式来自 $\log(2d)-\log d=\log2\ne0$。这说明仅作二倍配对还不够，自然截断留下的半段也必须消失。对照[显式构造和误差](PAIR-TOTIENT.md)。

下面恰好计数原问题的有序全符号表，允许 $N$ 为非最小周期，不另要求普通和为零。令 $\Phi_j=\varphi(N/j)$，仅在 $j\mid N$ 时使用。

**偶数周期。** 每个 $d\mid Q$ 处，$dr$ 和 $2dr$ 分别遍历与 $N$ 的最大公因数恰为 $d$ 和 $2d$ 的类，各自等重复。第一类乘二满射到第二类。由 (6)，只需在第二类上等量选择正负，再反向决定第一类。所有其他位置任选。因此总数为

$$
2^{N-\sum_{d\mid Q}(\Phi_d+\Phi_{2d})}
 \prod_{d\mid Q}\binom{\Phi_{2d}}{\Phi_{2d}/2}. \tag{7}
$$

下标非整数时二项式取零。存在性恰好是 $N/(2Q)>2$，因为 $\varphi(m)$ 仅在 $m=1,2$ 为奇数。

**奇数周期。** 对每个 $d\mid Q$，令 $l_d$ 是 2 模 $N/d$ 的乘法阶，模 1 约定为 1。乘二在相应最大公因数类上分成长度 $l_d$ 的环。任一 $l_d$ 为奇数则无解。否则各环交替正负，均值条件自动满足，总数为

$$
2^{N-\sum_{d\mid Q}\Phi_d+\sum_{d\mid Q}\Phi_d/l_d}. \tag{8}
$$

例如奇周期 9 也能满足这一族条件。普通全符号调和级数在奇周期上无法收敛，不能把两项要求混为一项。

对 $k\ge3$，若仍取 $h=1$，单是 $D=1$ 的一行就不可能成立。因为在 $1,2,4,\dots,2^{k-1}$ 上的权为 $1,1,1/2,\dots,2^{2-k}$，清分母后只有末项为奇数。普通权 $a=1$ 在每个 $k\ge2$ 也有同样的障碍。换成其他阶的 Jordan 函数时出现恰好一个允许的阶，详见[联合判据](PAIR-JORDAN.md)。

计算接口和复核见判定器与小表对照。用于检查 (3) 的程序不计算特殊函数、浮点近似或未知的级数极限。

HarmonicFilters 的 `recover` 验证 $2u+v<1$ 时的抽象极限恢复。`exclusions` 给出 $u=5/16,\ v=1/4$ 的有限递推版本，对应上文标准权所用的界。这两条已经内核重放。实际权的分解、素数的选取和后续计数仍按本文证明。
