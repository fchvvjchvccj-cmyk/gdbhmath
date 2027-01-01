# 一条读数对两行递推输入，为什么能强制任意多枚素数

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-p)　·　[多指标递推、保秩与有限检验](../contents/2027-01-01.md#area-3)

[总览](PAIR-METHODS.md) · [变坐标图表](PAIR-CHAINS.md) · [最小偶步长](PAIR-PRIME-WINDOWS.md)

## 1　整类的精确判据

让 $v$ 取整数族 $\{A(n)\}$ 中任一项，暂不要求递推。对每个 $v$ 取全部输入列

$$
V(v,t,x)=\binom{1-tvx}{x},\qquad t,x\in\mathbb Z .
$$

这是[定理 29](PAIR-CHAINS.md)中对偶首行为 $(1,tv)$，第二行为 $(0,1)$ 的图表，列始终本原。要求模 $M\ge1$ 的**整类** $(a',b')\equiv(a,b)$ 逐列都读出非零。指标、$t,x$ 和同余提升彼此独立。

**定理 30。** 对单个 $v$，整类内存在零读数，当且仅当

$$
\gcd(b,av,M)\mid a .                        \tag{1}
$$

令 $S(a,b;M)$ 为满足 $v_p(a)<\min(e,v_p(b))$ 的素数 $p^e\Vert M$ 中的 $p$，约定 $v_p(0)=+\infty$。整类安全恰当每个 $A(n)$ 都被 $S(a,b;M)$ 中某个素数整除，称这样的素数表覆盖该族。零由每个素数覆盖。给定 $M$，存在安全整类当且仅当 $M$ 的素因子覆盖该族，可选 $(1,0)$。所以所需的最少不同素数和最小模数分别为覆盖表的最小基数和最小乘积。

**证明。** 模输出为 $a+(b-avt)x$。在每个素数幂处，若 $v_p(b)\le v_p(av)$ 取 $t=0$，否则取 1。合并后 $b-avt$ 在剩余环中生成理想 $(b,av)$，故存在同余零点恰当 (1)。将 $t,x$ 提升为整数，若输出 $z$ 是 $M$ 的倍数，将行改成 $(a,b)-z(1,tv)$ 就精确消失。反过来取模即可。逐素数展开 (1) 得其余断言。

在模 $M$ 的行中均匀选择，各素数入选 $S$ 的事件独立。对 $p^e\Vert M$，入选概率为 $\sum_{j=0}^{e-1}(p-1)p^{-2j-2}=(1-p^{-2e})/(p+1)$。

## 2　只用两个正整数底数强制最少素数个数

任给 $k\ge1$ 和 $k$ 枚互异素数 $p_0,\ldots,p_{k-1}$，$k\mid p_i-1$。存在显式 $B>1,C>0$ 使

$$
A(n)=B^{n+1}+C,\qquad n\ge0
$$

的最少覆盖素数恰为 $k$，唯一达到该基数的表是给定表，最小模数为 $P=\prod_i p_i$。由狄利克雷定理，对每个 $k$ 都可选这样的表。输入两行、输出一行，三个整数指标 $n,t,x$，两个指数底数 $B,1$，这些数量都保持不变。

取 $B$ 使 $B\bmod p_i$ 为恰 $k$ 次的本原单位根。记 $\operatorname{strip}(z,P)$ 为从正整数 $z$ 中反复除去与 $P$ 的最大公因数直到互素的结果。令

$$
H=\prod_{1\le j<k}(B^j-1)\cdot\operatorname{strip}(B^k-1,P)
       \cdot\prod_{\substack{q<\max p_i\ \mathrm{prime}\\q\nmid BP}}q .
$$

$H,B,P$ 两两互素。取正整数 $C$ 满足

$$
C\equiv0\pmod H,\qquad C\equiv1\pmod B,\qquad
 C\equiv-B^{i+1}\pmod{p_i}.
$$

每个 $p_i$ 恰覆盖 $n\equiv i\bmod k$。任何素数 $q$ 命中两项，间距为 $j$，则 $q\nmid BC$ 且 $q\mid B^j-1$。因此任意连续 $k$ 项两两互素。只用 $k$ 枚素数覆盖时，每个长度 $k$ 的窗口恰好用上每枚素数一次。滑动一格，每一枚都必须命中一对间距为 $k$ 的项。由 $H$ 的第二个因子，这些素数只能来自指定表。表外小于最大指定素数的素数不能命中任何项，故多用素数也不能得到更小乘积。

这里沿用[同余覆盖的传统](https://people.math.sc.edu/filaseta/papers/SierpinskiEtCoPapNew.pdf#page=2)。为取得最优性，需要排除所有表外素数的短间距命中。研究台[非 Romanov 算例](https://github.com/CGandGameEngineLearner/goldbach-proofs/blob/018e0156ece9a514b1b4546cf7e56cabe200332c/lean/Conjectures/Goldbach/Erdos1950CoveringSystemNonRomanovAp.lean#L5-L47)已有按指标周期选择素数的具体证明。

例 $k=2$ 得 $14^{n+1}+169$，偶数指标由 3 保护，奇数指标由 5 保护。Lean 中 `safe15` 和 `below15` 直接证明模 15 的整类 $(1,0)$ 对任意 $t,x$ 和任意非负指标安全，每个更小正模数的每一个候选行在头两项中至少一项失败。`drop_iff` 验证 (1) 的理想成员形式。一般引理另证明相邻窗口、达到下界时的间距、单位判定和零点提升。任意 $k$ 的构造与最优性未端到端形式化。

## 3　精确实现任意有限素数集合族

给定 $k\ge1$ 个有限素数集 $E_j$，允许空集。要求覆盖表与每个 $E_j$ 相交。令 $P$ 为出现过的素数各乘一次，$D=6P$。取整数递推的首一特征多项式和初值

$$
f(X)=\prod_{i=1}^k(X-iD)-1,\qquad
             A(j)=\prod_{p\in E_j}p\quad(0\le j<k).
$$

$f\bmod D=X^k-1$，故 $A(n+k)\equiv A(n)\pmod D$。各初值在 $1,\ldots,D-1$，项项非零。初值迫使覆盖表与每个 $E_j$ 相交，反过来周期性保证充分。因此所有可行模数都已刻画。

$f$ 在 $iD-2,iD+2$ 异号，因乘积在两端绝对值均大于 1 且只有一个因子变号。区间互不相交且全在正半轴，故所有根都是互异正实代数数。需要项项为正时取 $A^2$，合并相等根积后仍是单纯指数和。这一构造的阶数随集合数增长。例如 $\{2,13\},\{3,13\}$，一枚素数 13 就够，最小模数却为 6。

## 4　一份固定读数失败的精确密度

令 $\mathcal T$ 为各非零 $|A(n)|$ 的正倍数的并，$\delta$ 为它的对数密度。[Davenport 与 Erdős 的倍数集定理 1(a)](https://www.renyi.hu/~p_erdos/1936-04.pdf#page=3)保证密度存在。**不带同余扰动**时，

$$
\#\{(a,b)\in[-Y,Y]^2\cap\mathbb Z^2:\exists n,t,x,\ (a,b)V=0\}
              = (4\delta+o(1))Y(\log Y)^2 .                            \tag{2}
$$

先去掉首项零的 $O(Y)$ 行，把其余行写成 $\pm g(a,b)$，$g\ge1$，$a>0$ 且 $\gcd(a,b)=1$。降秩等价于 $b-atv$ 整除 $a$。因二者互素，这等价于

$$
b=\pm1+az,\qquad z\in\{0\}\cup\mathcal T\cup(-\mathcal T).
$$

这种写法自动本原。两个符号的交叠只可能在 $a\mid2$。记 $T(u)=|\mathcal T\cap[1,u]|$。对每个 $g$，取 $X=\lfloor Y/g\rfloor$，改动上下界 1、忽略 $z=0$ 和扣除重复总共只带来 $O(X)$ 项误差。合并整体符号、常数符号和 $z$ 的正负后，主和为

$$
8\sum_{ga\le Y} T(Y/(ga)) =
  8\sum_{q\in\mathcal T,\ q\le Y}
       \left(\frac{Y}{q}\log\frac{Y}{q}+O(Y/q)\right).
$$

这里计数 $ga\le y$ 用 $\sum_{g\le y}\lfloor y/g\rfloor=y\log y+O(y)$。再用
$\sum_{q\in\mathcal T,\ q\le Y}q^{-1}\log(Y/q)=\int_1^Y(\sum_{q\in\mathcal T,\ q\le u}1/q)\,du/u$
得到 (2)。

**一族显式常数。** 取正偶数 $B$，$A(n)=B^{n+1}+1$。没有任何安全整类。给定有限素数表，让 $n+1$ 为所有表中 $p\nmid B$ 的 $p-1$ 的正公倍数，则 $A(n)$ 在这些素数处余 2，在其余处余 1，避开了全表。但原行 $(1,0)$ 安全，因为每项至少为 3。

将 $n+1$ 的奇因子去掉，$\mathcal T$ 恰为 $F_j=B^{2^j}+1$ 的倍数并。这些 $F_j$ 是两两互素的奇数，在先前任一因子处后项余 2。由容斥

$$
\delta=1-\prod_{j\ge0}(1-1/F_j)
                    =1-\prod_{j\ge0}(1+B^{-2^j})^{-1}=1/B .
$$

事实上 $T(u)=u/B+O_B(\log(2u))$。只留 $F_j\le u$，取整误差至多为容斥子集数 $O_B(\log(2u))$，乘积尾部的误差为 $O_B(1)$。代回主和，利用 $\sum_{a\le X}\log(2X/a)=O(X)$，失败数为

$$
(4/B)Y(\log Y)^2+O_B(Y\log Y).
$$

所以合格读数密度为 1，而**每个**整类都含失败读数。这个三指标族不满足[定理 25](PAIR-CONGRUENCE.md)的一般有限纤维假设。

## 5　复算

`initial` 给首段，`recurrence` 从最早的一项开始，点积得下一项。行 `readout` 缺省为 $[1,0]$。`factors` 是模数的素数幂表。生成器跟踪有效素数乘积上的递推状态。复验逐素数检查首段、循环和完整状态的回归，再在整模数处检验 (1)。失败直接交付指标、$t,x$ 和同类内的实际零读数。状态数可随阶数指数增长，`--max-states` 耗尽时不能判断。边表最优性复验对素数子集做穷举，适合小例。

第一例第 3 项（从 0 起）$v=17$，$t=-7,x=1$，同类内的 $(-119,14280)$ 将 $(120,1)^\mathsf T$ 读成零。`--count 3` 给 $B=653,C=385580511011911311360$，唯一最小基数的素数表为 $7,13,19$，最小模数为 1729。
