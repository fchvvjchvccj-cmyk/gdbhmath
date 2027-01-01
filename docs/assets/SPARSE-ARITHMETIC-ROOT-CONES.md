# 不建复合域的整张固定点表，怎样检验 Frobenius 权重

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-s)　·　[双边大筛与稀疏算术](../contents/2027-01-01.md#area-5)

2027-01-01 · [原整数判据](SPARSE-ARITHMETIC-ROOTS.md) · [角色与最小模数](SPARSE-ARITHMETIC-ROOT-CHARACTERS.md) · [达到界的数域族](SPARSE-ARITHMETIC-ROOT-FAMILY.md)

给定有限伽罗瓦扩张 $E/\mathbb Q$、$G=\operatorname{Gal}(E/\mathbb Q)$ 及非负整数值类函数 $w$。希望先看素数 $p$ 的同余类 $a=p\bmod m$，再用固定整系数多项式 $F_a$ 的模 $p$ 不同根数读取 $w(\mathrm{Frob}_p)$，允许删掉有限多个素数。按[原判据 (R4)–(R5)](SPARSE-ARITHMETIC-ROOTS.md)，允许任意辅助分裂域和次数等价于在下述复合域群的每个指定截面上使用真正的有限群集合。

记

$$
\Gamma=(\mathbb Z/m)^\times,\quad
 B=\operatorname{Gal}(E\cap\mathbb Q(\zeta_m)/\mathbb Q),\quad
 f:G\twoheadrightarrow B,\qquad h:\Gamma\twoheadrightarrow B,
$$

两张映射均为限制映射。写 $N=\ker f$，$H=G\times_B\Gamma$。本篇把 (R4) 的大群置换特征表改成 $G$ 内部的陪集和一个有限阿贝尔群提升问题。若接受把 $w$ 同乘一个正整数，则连后者都只需一个元素阶。第 4 节还给出与分裂域导子和模数都无关的统一倍数。

## 1　精确整数列的结构

固定 $a\in\Gamma$，$b=h(a)$，只在 $f(g)=b$ 上读数。取

$$
L\le N,\qquad s\in N_G(L),\qquad f(s)=b .
$$

$N_G(L)$ 表示正规化子。定义非负整数列

$$
v_{s,L}(g)=\frac{\#\{x\in G:x^{-1}gx\in sL\}}{|L|}.
                                                                         \tag{R11}
$$

分子中的集合在右乘 $L$ 时不变。该列只用 $G$ 里的共轭类交数，等于
$|C_G(g)|\,|[g]\cap sL|/|L|$。把 $f$ 诱导到 $N_G(L)/L$ 上记成 $\bar f$。

**精确列判据。** 取 $C\le\Gamma$ 且 $a\in C$。若存在群同态

$$
\sigma:C\longrightarrow N_G(L)/L,\qquad
      \bar f\sigma=h|_C,\qquad \sigma(a)=sL,                           \tag{R12}
$$

则可用如下固定点列，右边同时给出多项式次数，

$$
\boxed{\qquad
       \frac{[\Gamma:C]}{|B|}v_{s,L},\qquad
                    [\Gamma:C]\,[N:L].\qquad}                         \tag{R13}
$$

对该 $a$，所有可行读数恰为这些列的非负整数和。以标出的次数为代价最小化就得到最低次数。公式中的除法不会给出分数固定点。

**证明。** 对有贡献的传递 $H$ 集合 $H/J$，取 $L=J\cap(N\times1)$ 并认作 $N$ 的子群，$C=\operatorname{pr}_\Gamma J$。$J$ 中第二分量为 $c$ 的各元素，第一分量组成 $N_G(L)$ 中一个陪集 $\sigma(c)$。这是因为 $L$ 正规于 $J$，同一第二分量的两个提升相差 $L$。乘法给出 (R12)。有贡献须 $a\in C$，因为共轭不改变第二分量。反之，对 (R12) 令

$$
J=\{(x,c):c\in C,\ xL=\sigma(c)\}\subseteq H .
$$

这确是子群，$|J|=|C||L|$。计算 $(g,a)$ 的固定陪集，每个可用 $x\in G$ 有 $|\ker h|$ 种第二分量提升。除以 $|J|$ 即得 (R13)，次数为 $[H:J]$。原判据已保证任意域上的多项式降到这里不会增加次数。

**只保留少量指数。** (R12) 的像是阿贝尔群。固定一个包含 $sL$ 的阿贝尔子群 $W\le N_G(L)/L$，要求像在 $W$ 内。分别在各个素数的 Sylow 分量上最小化 $[\Gamma_p:C_p]$。只要各处可行，各最小值的积就可达到，且整除该 $W$ 上所有可行指数。因为有限阿贝尔群的同态与子群都按不同素数独立分解，同一素数处指数是该素数的幂。其余列是该列的整数倍，次数也按同一倍数增长，可以删去。遍历不同 $W$ 时必须保留不相互整除的最小值。这个构造允许先枚举 $G$ 的子群及正规化子，再单独处理阿贝尔输入。

## 2　允许整体倍乘时，每个 $b$ 只查一种阶

令

$$
n_b=\gcd\{\operatorname{ord}(a):h(a)=b\}.
$$

存在一个提升恰好有此阶。分解 $\Gamma,B$ 为各素数的直积，每个分量选择阶最小的提升，再合起来即得。定义

$$
\mathcal K(b,n)=
     \operatorname{cone}_{\mathbb Q_{\ge0}}\bigl\{v_{s,L}:
      L\le N,\ s\in N_G(L),\ f(s)=b,\ s^n\in L\bigr\}.
$$

**倍乘判据。** 对某个正整数 $d$，$dw$ 在模 $m$ 可行，当且仅当

$$
\boxed{\qquad
       w|_{f^{-1}(b)}\in\mathcal K(b,n_b)\qquad(b\in B).
                    \qquad}                                         \tag{R14}
$$

仅保留 $n_b$ 与 $\exp G$ 的最大公因数不改变判据。$\exp G$ 是元素阶的最小公倍数。

确实，固定 $a$ 后，(R12) 要求 $(sL)^{\operatorname{ord}(a)}=1$。反过来只要这个条件成立，就能取 $C=\langle a\rangle$，指定 $\sigma(a)=sL$，因为 $h(a)=f(s)$。在有理锥中 (R13) 的正倍数对可行性无影响。对所有提升取交时，$n_b$ 对应的约束最强，且能取到。每个截面用各自的有理解，清掉有限多张表中的分母即可。最后 $(sL)^n=1$ 只依赖 $\gcd(n,\exp G)$。

这个判据同时检测所有 $a$，即使 $\varphi(m)$ 很大也不必逐个建立固定点表。它还区分了两种障碍。若 (R14) 不通过，乘任意正整数都无济于事。若它通过，原权重的精确实现仍须检查 (R12)–(R13) 的整数约束。第 4 节给出统一的清分母界。

## 3　怎样从提升中保留所需的阶，同时控制倍率

记 $\Gamma_p$ 为 $p$ 主分量，$\Gamma_p[p^j]$ 为被 $p^j$ 杀掉的部分，$b_p$ 为 $b$ 的 $p$ 主分量。对 $j\ge1$，

$$
\begin{aligned}
 p^j\mid n_b
 &\ \Longleftrightarrow\
       b_p\notin h(\Gamma_p[p^{j-1}])\\
 &\ \Longleftrightarrow\
   \exists\ \chi_p\in\widehat B\ \text{的阶为 }p\text{ 幂},\
      \chi_p(b)\ne1,\quad
      \chi_p\circ h=\psi_p^{\,p^{j-1}}\ \text{于 }\widehat\Gamma .
 \end{aligned}                                                       \tag{R15}
$$

第一行来自逐素数的最小提升。第二行先在 $B_p/h(\Gamma_p[p^{j-1}])$ 上用角色分离非单位元，再用如下有限阿贝尔群事实。一个角色在被 $p^{j-1}$ 杀掉的子群上平凡，当且仅当它是另一个角色的 $p^{j-1}$ 次幂。将群分成循环群，在每个循环群的角色指数上解一个线性同余就得证明。可以取 $\psi_p$ 也只有 $p$ 幂阶。关于如何由导子直接求出这些条件，见[角色篇](SPARSE-ARITHMETIC-ROOT-CHARACTERS.md)。

固定 (R14) 中的一列，写 $d=\operatorname{ord}(sL)$，因此 $d\mid n_b$。对每个 $p^j\Vert d$ 取 (R15) 的一个角色根。用下列像代替整个单位群，

$$
\Gamma'=\operatorname{im}\left(c\mapsto
             (h(c),(\psi_p(c))_{p\mid d})\right).
$$

写 $h':\Gamma'\to B$ 为第一投影，$t=|\ker h'|$，$a'$ 为 $a$ 的像。由 (R15)，

$$
t\mid d/\operatorname{rad}(d),\qquad
       d\mid\operatorname{ord}(a').
$$

因为每个核分量都被 $p^{j-1}$ 杀掉，而 $\psi_p(a)^{p^{j-1}}\ne1$。$d=1$ 时约定 $\operatorname{rad}(1)=1$。

在 $G\times_B\Gamma'$ 中用 $C'=\langle a'\rangle$ 和 $\sigma(a')=sL$，再沿 $H$ 到此群的满射拉回。按 (R13)，得到的列为
$t\,v_{s,L}/\operatorname{ord}(a')$。故在所有与 $b$ 相容的截面上，

$$
\boxed{\qquad v_{s,L}/\operatorname{rad}(d)
                \ \text{本身就能精确实现}.\qquad}                   \tag{R16}
$$

做 $\operatorname{ord}(a')/(t\operatorname{rad}(d))$ 份副本即可，次数为 $[G:L]/\operatorname{rad}(d)$。可以为每个 $a$ 分别选子群，因为 (R1) 允许每个单位类使用一份多项式。$\Gamma'$ 的大小至多 $|B|\,d/\operatorname{rad}(d)$。即便 $m$ 另有许多素因子，在此构造里也无须为它们支付次数。

## 4　存在只依赖于群的统一倍数

令 $k_G$ 为 $G$ 的共轭类数，$D_G$ 为所有正整数

$$
1\le j\le \left\lceil
                    (\sqrt{k_G}\,|G|)^{k_G}\right\rceil
$$

的最小公倍数。若 $w$ 为非负整数值类函数，则

$$
\boxed{\quad
  \exists d\ge1:\ dw\ \text{在模 }m\text{ 可行}
       \quad\Longleftrightarrow\quad
                  D_G w\ \text{在模 }m\text{ 可行}.\quad}            \tag{R17}
$$

更小的可用数是所有相关投影列的非零方阵子式绝对值的最小公倍数。

事实上，在每个 $b$ 的 (R14) 中取非零系数列数最少的有理解。若这些列线性相关，可沿有理相关关系调整非负系数，直至消掉一个非零系数，矛盾。故能选同样多的行得到可逆整数方阵。每个元素绝对值至多 $|G|$，行数至多 $k_G$。由 Hadamard 界，其行列式绝对值整除 $D_G$。Cramer 法则把 $D_G w$ 表成这些列的非负整数和。(R16) 说明每列都能实现，因而无需再乘任何含有 $\varphi(m)$ 的因子。零目标直接取空解。反向显然。

在实际计算中不应生成这个很大的最小公倍数。可先对当前 $w$ 求 (R14) 的有理解，仅取实际出现的分母的最小公倍数。(R16) 还允许一开始就把每列除以 $\operatorname{rad}(d)$ 再求解，有时会明显减小倍率。求最小倍率则要回到 (R12)–(R13)。

## 5　只标记一个共轭类时的完整整数问题

若目标为 $t{\bf1}_{[g]}$ 且 $t>0$，能用的非零列必须满足 $sL\subseteq[g]$。否则该列还会在别的共轭类上给出正值，非负叠加无法消除。此时 (R11) 的值在 $[g]$ 上恒为 $|C_G(g)|$。因此对每个 $a$，所有可行的 $t$ 正好是

$$
[\Gamma:C]\frac{|C_G(g)|}{|B|}
$$

这些正整数生成的加法半群，$L,s,C$ 遍历满足 (R12) 且 $sL\subseteq[g]$ 的选择。只在 $h(a)=f(g)$ 的截面上求这些半群的交。空生成集只产生 0。若 $g$ 居中，必有 $L=1$，每个有贡献的传递集合都被 $(g,a)$ 逐点固定。因此该情形的多项式最低次数就是 $t$，前提是 $t$ 可行。

还可给出不含模数的整除障碍。记 $G^{\rm ab}$ 为最大阿贝尔商，$\overline W$ 为阿贝尔子群 $W\le G$ 在这个商中的像。对中心元 $g$，每个非零列的指数满足

$$
|N|[\Gamma:C]=\frac{|G|}{|h(C)|}[\ker h:\ker h\cap C],
   \qquad h(C)=f(\sigma(C)).
$$

故

$$
\gcd_{\substack{W\le G\ {\rm 阿贝尔}\\g\in W}}
                        \frac{|G|}{|\overline W|}\ \mid\ t .         \tag{R18}
$$

因为 $|\overline W|$ 是 $|f(W)|$ 的倍数。此条件可直接排除某些小倍率，而不必计算所有新模数。若 $G$ 幂零，各 Sylow 子群之间两两交换，中心元的 (R12) 可以在每个素数处独立极小化，故每个截面的可行指数都有一个整除其余者的最小值。再对 $a$ 取最小公倍数就是 $t$ 的最小可行值，若一处无解则没有正的 $t$。

例如[原根数篇第 5 节](SPARSE-ARITHMETIC-ROOTS.md)的 16 阶群由 $u,v,z$ 生成，$z$ 居中，$[u,v]=z^2$。模中心的两个坐标在 $\mathbb F_2^2$ 中，交换要求行列式为零。故阿贝尔子群在 $G^{\rm ab}$ 上的像至多为 4，且 4 能取到。(R18) 强制 $4\mid t$，而 (R1) 在模 16 对 $t=4$ 已有构造。互逆障碍对每个 $t>0$ 均有效。所以全部正解恰为 $16\mid m$ 且 $4\mid t$，补上了 $t=2,3$ 等倍率的排除。

## 6　程序与证书

程序使用原群表示。`fiber_plans` 输入 $G$、阿贝尔商的标签函数、各标签的 $n_b$ 及目标权重。它在每个截面用 (R16) 的整数列并保留直接来自 $G$ 作用的列，后者不扩大有理锥，但在有些例子中能省去清分母倍率。只需取 $L$ 的子群共轭类代表，因为同时共轭 $(s,L)$ 不改变 (R11)。返回的列中 `order=0` 表示直接取原群陪集作用，其他情形给出 $s,L,d$ 和 (R16) 的实现次数。

`certify_cone` 使用有理数单纯形法第一阶段。初始基为人工变量的单位矩阵，最大化负的人工变量总和，进出基并列按最小下标选。若最优值为零，返回非负有理列系数。否则返回行向量 $y$，满足每个候选列 $v$ 都有 $yv\ge0$ 而 $yw<0$。两种结果只需有理数乘加就能复核。`common_factor` 只返回当前证书的充分倍率或 `None`，不声称给出了最小倍率。整数最优解仍可用 (R13) 或原整数程序复核。

`root_modulus` 对角色的局部阶给出 (R19) 的整数，`support_minima` 实施 (R20)。`orders[q]` 表示局部角色的阶为 $p^{\mathrm{orders}[q]}$，平凡分量省略。$q=p=2$ 时主单位阶与符号 `negative` 分开。调用者提供全部非平凡素数幂阶角色及每个角色不取 1 的群元素集。程序检查该集的共轭不变性、核的封闭性和指数。具体数域、标签、角色表的完整性和最小提升阶的来源仍需核对。

相应程序比较完整复合群上的原固定点列与压缩列，核对可行时返回的倍率确实可由原群的整数求解器实现，还对随机有理锥的原始和分离证书、局部导子及[三张多项式表](SPARSE-ARITHMETIC-ROOT-FAMILY.md)作独立检查。
