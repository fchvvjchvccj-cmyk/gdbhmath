# 由阿贝尔角色直接列出最小同余模数

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-s)　·　[双边大筛与稀疏算术](../contents/2027-01-01.md#area-5)

2027-01-01 · [整数列与倍乘判据](SPARSE-ARITHMETIC-ROOT-CONES.md) · [原始根数问题](SPARSE-ARITHMETIC-ROOTS.md) · [任意深度的例子](SPARSE-ARITHMETIC-ROOT-FAMILY.md)

为使三类问题分明，本篇分别处理正根数出现在哪些共轭类、整个根数表允许同乘正整数、根数表本身要求精确。前两类可以不逐个建立复合域群。第三类仍须保留整数障碍。

## 1　从一个阶条件得到素数幂的具体要求

写 $F$ 为 $E^{[G,G]}$ 的导子，$B_\infty=G^{\rm ab}$。用 [Kronecker–Weber 定理](https://kskedlaya.org/cft/sec_kronweb.html) 将 $\widehat B_\infty$ 视为一组 Dirichlet 角色，导子都整除 $F$。对任意 $m$，公共商 $B$ 的角色就是其中导子整除 $m$ 的那些，见[原根数篇第 3 节](SPARSE-ARITHMETIC-ROOTS.md)。$g\in G$ 在商中的像写成 $b$。

给定素数 $p$、$j\ge1$ 和一个 $p$ 幂阶的非平凡角色 $\chi\in\widehat B_\infty$。记 $D(\chi,p,j)$ 为下表给出的最小模数，若不可行就记为 $\infty$。要求是 $\chi$ 在该模数上能够写成另一个角色的 $p^{j-1}$ 次幂。把 $\chi$ 写成各素数 $q$ 处的局部角色 $\chi_q$ 的积。局部角色平凡时不增加因子。

| 非平凡分量 | 可行条件 | 最小模数的局部因子 |
|---|---|---|
| $q\ne p$，$\operatorname{ord}(\chi_q)=p^d$ | $d+j-1\le v_p(q-1)$ | $q$ |
| $q=p>2$，局部导子 $p^b$ | 总可行 | $p^{b+j-1}$ |
| $q=p=2$，局部导子 $2^b$ | $j=1$，或 $j>1$ 且 $\chi_2(-1)=1$ | $2^{b+j-1}$ |

表中最后一行若 $b=2$ 则只能 $j=1$。各行由单位群分解得到。异素数处提高 $q$ 的幂次不增加 $p$ 主分量。奇素数本处分量在阶为 $p^{e-1}$ 的主单位群上有阶 $p^{b-1}$。在 2 处为符号因子和阶 $2^{e-2}$ 的主单位群的直积，非平凡符号不能是平方。主单位的生成元及降模相容性也见[原根数篇第 6 节](SPARSE-ARITHMETIC-ROOTS.md)。这些计算说明满足要求的模数恰是 $D(\chi,p,j)$ 的倍数，新加入别的素数不会消除某一处的障碍。

于是[式 (R15)](SPARSE-ARITHMETIC-ROOT-CONES.md)给出完全显式的判据

$$
\boxed{\quad
  p^j\mid n_{f(g)}
     \quad\Longleftrightarrow\quad
     \exists\ \chi\text{ 为 }p\text{ 幂阶},\
         \chi(g)\ne1,\quad D(\chi,p,j)\mid m .
       \quad}                                                       \tag{R19}
$$

右边的角色只来自同一张固定的 $\widehat B_\infty$ 表，$\infty$ 不整除任何正整数。$n_{f(g)}$ 是单位群中所有与 $g$ 相容的元素的最小阶，见 (R14)。这里 $p$ 是检验阶用的素数，不是被观测的素数。

## 2　只问正根数的支集

给定共轭不变子集 $S\subseteq G$，只要求 $F_a$ 模素数有根当且仅当 Frobenius 在 $S$ 中，不规定正根数究竟是多少。对每个 $g\in S$ 写 $e=\operatorname{ord}(g)$，遍历 $1\le k\le e$ 使 $g^k\notin S$。这种坏幂必有 $k\ne1$。对每一对 $(g,k)$ 提出一个要求，

$$
\boxed{\quad
   \bigvee_{\substack{p\mid e\\v_p(k-1)<v_p(e)}}
           \left(p^{\,1+v_p(k-1)}\mid n_{f(g)}\right).
       \quad}                                                       \tag{R20}
$$

$\bigvee$ 表示候选中满足一项即可。所有坏幂的要求合起来是支集可行的充要条件。

**证明。** 对固定 $a$，若 $(g,a)$ 在某个 $H$ 集合上有固定点，则 $(g,a)^r$ 也有该固定点。要让幂仍在相同截面且第一分量为 $g^k$，需要
$r\equiv1\bmod\operatorname{ord}(a)$，$r\equiv k\bmod e$。这有解当且仅当 $\gcd(e,\operatorname{ord}(a))\mid k-1$。所有提升中最小的阶 $n_{f(g)}$ 能取到且整除各阶，故同时禁止这样的幂正好是 (R20)。

反过来，对每个截面中应当为正的共轭类取一个代表 $g$，用 $H/\langle(g,a)\rangle$。在这个截面内，该集合能给正值的元素只能与某个 $(g,a)^r$ 共轭，故全都在所需支集内。它在给定元素上有固定点。把各集合不交并，空支集用空集，即得支集要求。由 (R5) 后的构造可还原成多项式。

**算法。** 每个 (R20) 用 (R19) 换成若干整数 $D$ 之一整除 $m$。从集合 $\{1\}$ 开始，每处理一个条件，就把当前集合的每个数与该条件的每个备选数取最小公倍数，去重并删掉已是另一数倍数的项。若某步没有备选，则无解。最后留下的恰好是全部按整除关系极小的模数。无需遍历任一上界的所有整数，更不应只找一个数值最小者就停止。

## 3　只标一个共轭类，或给不同类做互斥标记

取 $S=[g]$，$e=\operatorname{ord}(g)$。支集可行等价于某个正整数倍的单类指标可行。事实上上节给出一个正的单类列，再按不同截面取公倍数即可。还可直接用[式 (R16)](SPARSE-ARITHMETIC-ROOT-CONES.md)，取 $n=\gcd(e,n_{f(g)})$，$L=\langle g^n\rangle$，$s=g$。因 $\operatorname{ord}(f(g))\mid n$，有 $L\le N$。$gL$ 中的元素都与 $g$ 共轭。所以 $|C_G(g)|/\operatorname{rad}(n)$ 份权重足够。

同一条件可以压成一个整数。令

$$
V_g=\{u\in(\mathbb Z/e)^\times:g^u\in[g]\}.
$$

这是正规化子对循环群 $\langle g\rangle$ 的共轭作用的像。令 $c_g$ 为
$\operatorname{rad}(e)$ 及所有在 $V_g$ 上平凡的模 $e$ 角色的导子的最小公倍数，$e=1$ 时取 1。则条件为

$$
c_g\mid n_{f(g)} .                            \tag{R21}
$$

确实，模 $e$ 中 $1\bmod n$ 的全部元素都是单位，当且仅当 $\operatorname{rad}(e)\mid n$，否则可由中国剩余定理造出非单位。此后它们恰是单位群降到模 $n$ 的核。该核包含于 $V_g$ 当且仅当在 $V_g$ 上平凡的所有角色都经模 $n$ 分解，因有限阿贝尔群的角色分离不同的陪集。故得 (R21)。

中心元有 $c_g=e$，因为没有别的幂能与它共轭。若某个非单位元 $g\in[G,G]$，则 $n_{f(g)}=1$ 对所有模数成立，故绝不可能单独标出 $[g]$。多个单类要求各自重复 (R21)，将全部要求合并求极小模数。在多项式之间错开根集就能给出互斥标记。这与只要求它们的并集能被检测是两个问题，后者用 (R20)。

## 4　整张表在允许倍乘时的模数

令 $\lambda_p=1$ 对奇素数，$\lambda_2=2$。置

$$
M_{\rm rat}=F\prod_{\substack{p\mid F\\v_p(F)>\lambda_p}}
                  p^{\max(v_p(\exp G)-1,0)}.
$$

记 $m$ 倍乘可行，表示存在正整数 $d$ 使 $dw$ 在 $m$ 上能按精确根数实现。则

$$
\boxed{\quad m\text{ 倍乘可行}
    \quad\Longleftrightarrow\quad
          \gcd(m,M_{\rm rat})\text{ 倍乘可行}.\quad}                 \tag{R22}
$$

同样的截断适用于任意给定支集。

证明只要看两项输入。第一项是公共商 $B$ 和到它的映射 $f$，它们只依赖 $\gcd(m,F)$。第二项是各个 $\gcd(n_b,\exp G)$。对 $p^j\mid\exp G$，(R19) 表中所有有限候选数都整除 $M_{\rm rat}$，故截断不改变 (R14) 或 (R20)。与原来的[精确整数上界 (R9)](SPARSE-ARITHMETIC-ROOTS.md)相比，此处没有其他素数 $q-1$ 的指数，也只加一次 $v_p(\exp G)-1$。这是较宽松的倍乘问题的结论。对于原表本身应回到 (R12)–(R13) 或 (R4)。

**不逐个枚举 $M_{\rm rat}$ 的约数。** 对每个 $d\mid F$，暂时规定 $\gcd(m,F)=d$，于是 $B,f$ 固定。对每个 $b$，枚举 $e\mid\exp G$，保留使 (R14) 的锥条件对 $\mathcal K(b,e)$ 成立的极小 $e$。只须对其中一个 $e$ 满足 $e\mid n_b$，因为锥随整除关系扩大。用 (R19) 将它们换成有限个整除要求。逻辑“且”用最小公倍数合并，逻辑“或”用并集合并。起点为 $d$，过程中删掉与 $F$ 的最大公因数已经超过 $d$ 的项。最后将所有 $d$ 下的结果取并集再删除倍数。由于真解的任意倍数都可沿用该解的多项式，最后的整除极小元就是完整答案。更直接地，在给定的每个真解 $m$ 下选取它实际满足的每个整除要求，过程中必有一个保留项整除 $m$。

**适用边界。** 这里使用的角色反演、阿贝尔群结构、陪集固定点和有理锥是已有工具。可与[有限群的固定点表](https://docs.gap-system.org/doc/ref/chap70_mj.html)对照。本篇的压缩利用了在同一个 $p\bmod m$ 截面上取值这一条件。对每个给定截面只在有理锥中替换阶数，不会把某个非负有理数解直接当作整数解。下面的[数域族](SPARSE-ARITHMETIC-ROOT-FAMILY.md)达到 (R22) 的附加素数幂上界，且把不同整数倍率的最小模数完全分开。
