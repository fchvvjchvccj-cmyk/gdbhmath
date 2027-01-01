# 每个素数都能需要任意深的额外同余信息

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-s)　·　[双边大筛与稀疏算术](../contents/2027-01-01.md#area-5)

2027-01-01 · [角色判据](SPARSE-ARITHMETIC-ROOT-CHARACTERS.md) · [单类整数倍率](SPARSE-ARITHMETIC-ROOT-CONES.md)

## 1　结果

给定任意素数 $p$ 和 $s\ge2$，记

$$
n=p^{s-1},\qquad \lambda=\begin{cases}1&p>2,\\2&p=2.\end{cases}
$$

存在互异的奇素数 $\ell,q$，都不同于 $p$，以及伽罗瓦扩张 $E/\mathbb Q$，其群 $G$ 有阶为 $p^s$ 的中心元 $z$，满足

$$
|G|=p n^3,\qquad \exp G=p^s,\qquad
          F=p^{\lambda+1}\ell q .
$$

$F$ 为最大阿贝尔子域的导子。对 $t\ge1$，要求在几乎所有素数 $r$ 上，根据 $r\bmod m$ 选多项式，其不同根数为 $t{\bf1}_{\mathrm{Frob}_r=z}$。全部可行对恰为

$$
\boxed{\quad
     p^{\lambda+s}\mid m,\qquad
      \begin{cases}
       n^3\mid t,&\gcd(m,\ell q)=1,\\
       n^2\mid t,&\gcd(m,\ell q)>1 .
      \end{cases}\quad}                                             \tag{R23}
$$

这有三个后果。

1. 只问是否有根或允许任意正整数倍时，最小模数是 $p^{\lambda+s}$。相对于 $F$ 在 $p$ 处还要多 $s-1$ 层，达到[式 (R22)](SPARSE-ARITHMETIC-ROOT-CHARACTERS.md)的上界。这里比较的是局部指数。
2. 若要求最小正根数 $t=n^2$，极小模数恰为 $p^{\lambda+s}\ell$ 和 $p^{\lambda+s}q$，两者互不整除，最大公因数也不可行。
3. 每个可行对的最小最大次数都是 $t$。若要同时作非零根计数或多个平移位置的标记，仍可用[原整数判据第 2 节](SPARSE-ARITHMETIC-ROOTS.md)的错根构造。

## 2　先造只在两处奇素数分歧的群

选 $\ell\equiv1\bmod n$，$\ell\ne p$ 为奇素数，令 $K$ 为 $\mathbb Q(\zeta_\ell)$ 的次数 $n$ 子域。以下用射线类群给出一次构造，目的在于控制分歧以及两个惯性群在阿贝尔商中的像。关于[射线类群与 Artin 映射](https://math.mit.edu/classes/18.785/2019fa/LectureNotes22.pdf)及[整体类域论的存在定理和惯性群描述](https://math.ucla.edu/~sharifi/notes/algnum-ch07.html)，使用其通常的有限模数版本。

将 $K$ 的理想类群写成循环群直积，取各直因子的理想代表 $\mathfrak a_i$，阶为 $d_i$，选 $\alpha_i$ 使 $\mathfrak a_i^{d_i}=(\alpha_i)$。另取整个单位群的有限生成集，包含挠元。令 $K'$ 为在 $K$ 上加入 $\zeta_n$、这些单位及所有 $\alpha_i$ 的 $n$ 次根后取关于 $\mathbb Q$ 的正规闭包。由 [Chebotarev 定理](https://arxiv.org/abs/1803.02823)，可取奇素数 $q$ 在 $K'$ 中完全分裂，避开 $p,\ell$ 和所有用到的理想、元素的有限支集。于是 $q\equiv1\bmod n$。取 $K$ 中 $\mathfrak q\mid q$。模 $\mathfrak q$ 的单位和所有 $\alpha_i$ 都是 $n$ 次幂，这里“单位”指 $K$ 的整体单位。

选满射 $\xi:(\mathcal O_K/\mathfrak q)^\times\to C_n$。它在这些单位和 $\alpha_i$ 上取 1。对与 $\mathfrak q$ 互素的分式理想定义

$$
(x)\prod_i\mathfrak a_i^{e_i}\ \longmapsto\
                      \xi(x\bmod\mathfrak q).
$$

此处 $x$ 是 $\mathfrak q$ 处的局部单位。表达式的任意两个选择，各 $e_i$ 之差是 $d_i$ 的倍数，故 $x$ 的变化只涉及单位和 $\alpha_i$ 的整数幂，定义无歧义。它在模 $\mathfrak q$ 同余于 1 的主理想上平凡，在全部允许主理想上的像为 $C_n$。对应的循环扩张 $L/K$ 次数为 $n$，只在 $\mathfrak q$ 处分歧，且在那里全分歧。最后一条也可由射线类群到理想类群的核在此商上满射得到。

令 $L^*$ 为 $L$ 在 $\mathbb Q$ 上的正规闭包。$K/\mathbb Q$ 循环移动 $\mathfrak q$ 的 $n$ 个共轭，得到 $n$ 个循环扩张，每一个都在一处其他扩张不分歧的素理想全分歧。因此每个扩张与其余扩张的复合域的交平凡，相对于 $K$ 线性无交。故

$$
\operatorname{Gal}(L^*/K)=C_n^n.
$$

$\ell$ 在 $K/\mathbb Q$ 全分歧，在 $L^*/K$ 不分歧，故 $L^*/\mathbb Q$ 中 $\ell$ 处的惯性群同构映到 $\operatorname{Gal}(K/\mathbb Q)$。取其生成元 $x$，阶为 $n$。取 $q$ 处一个惯性群的生成元 $y$，它生成上述底群的一个循环坐标。用 $x^j y x^{-j}$ 给其余坐标选生成元，$x$ 的作用遂为循环移位。得到分解

$$
\operatorname{Gal}(L^*/\mathbb Q)=
          (\mathbb Z/n)[T]/(T^n-1)\rtimes\langle x\rangle,
$$

环只取加法群，$x$ 的共轭作用为乘 $T$，$y$ 对应 1。

再令 $(T-1)^2=0$ 取商，记对应的域为 $E_0$。因 $(1+u)^n=1$ 在 $(\mathbb Z/n)[u]/(u^2)$ 中成立，所得底群恰好为 $C_n^2$。写 $h$ 对应 $u=T-1$，则

$$
G_0=\operatorname{Gal}(E_0/\mathbb Q)
   =\langle x,y,h:x^n=y^n=h^n=1,\ h\ {\rm 居中},\ xyx^{-1}=hy\rangle .
$$

$|G_0|=n^3$，交换子群为 $\langle h\rangle$。$G_0^{\rm ab}=C_n^2$ 由 $\ell,q$ 两个惯性群的像分别生成。只可能在这两处有限素数分歧，且都为驯分歧，故最大阿贝尔子域是 $\mathbb Q(\zeta_\ell)$ 与 $\mathbb Q(\zeta_q)$ 中各自次数 $n$ 的子域的复合域。具体地，它包含于 $\mathbb Q(\zeta_{\ell q})$，两个局部循环因子各有商阶 $n$，总次数为 $n^2$。这一步也说明 $E_0$ 在 $p$ 处不分歧，包括 $p=2$。

## 3　用一个分圆域把交换子变成中心元的 $p$ 次幂

令 $T_p$ 为 $\mathbb Q(\zeta_{p^{\lambda+s}})$ 中只保留主单位循环因子的子域。即奇 $p$ 时取阶为 $p-1$ 的补因子的不动域，$p=2$ 时取复共轭的不动域。它的群由 $\tau$ 生成，阶为 $p^s$，且在 $p$ 处全分歧，故与 $E_0$ 无交。令

$$
E=(E_0T_p)^{\langle(h,\tau^{-p})\rangle}.
$$

所取子群居中，阶为 $n$，故 $E/\mathbb Q$ 伽罗瓦。在商群 $G$ 中记 $z$ 为 $(1,\tau)$ 的像。它的阶仍为 $p^s$，因为所除子群与第二因子的交平凡。此时

$$
xyx^{-1}=z^p y,\quad z\in Z(G),\quad
      [G,G]=\langle z^p\rangle,\qquad
      G^{\rm ab}=C_n\times C_n\times C_p.
$$

每个元素唯一表示成 $x^i y^j z^k$，$i,j$ 模 $n$，$k$ 模 $pn$。对 $p$ 奇，$n\mid\binom n2$，对 $p=2$ 也有 $n\mid\binom{2n}2$。用交换关系得 $\exp G=p^s$，两种情形均包括。$G^{\rm ab}$ 的第三个因子来自 $T_p$ 的次数 $p$ 子域，导子为 $p^{\lambda+1}$。它与前两因子的导子两两互素，故 $F=p^{\lambda+1}\ell q$。

## 4　必要条件

若 $p^{\lambda+s}\nmid m$，取单位类 $a$，在模数的 $p$ 部分取主单位生成元 $1+p^\lambda$ 的像，在其他部分取 1。事先把 $\tau$ 选为此生成元在 $T_p$ 上的像。于是 $a$ 与 $z$ 在公共商上的作用相同，且 $\operatorname{ord}(a)<p^s$，因为深度少了一层以上。$(z,a)$ 有固定点时，$(z,a)^{1+\operatorname{ord}(a)}$ 也有同一固定点。后者第二分量未变，第一分量却是另一中心元。与单类要求矛盾。

现在 $p^{\lambda+s}\mid m$。记 $B$ 为 [R11 之前的公共商](SPARSE-ARITHMETIC-ROOT-CONES.md)。若 $\gcd(m,\ell q)=1$，则 $B=C_p$，$\ker(G\to B)$ 的大小为 $n^3$。每个与 $z$ 相容的截面上，有贡献的传递轨道的固定点数为 $n^3[\Gamma:C]$，故 $n^3\mid t$。

对所有 $m$ 还有 $n^2\mid t$。事实上在 $G/\langle z\rangle\simeq(\mathbb Z/n)^2$ 上，两个元素交换当且仅当其行列式模 $n$ 为零。任意阿贝尔子群的像 $A$ 都在自身的正交补内。因行列式配对非退化，$|A||A^\perp|=n^2$，故 $|A|\le n$。这里无需将 $\mathbb Z/n$ 当作域，行列式复合 $u\mapsto e^{2\pi i u/n}$ 给出群到其对偶的同构，消去 $A$ 的角色数正是 $n^2/|A|$。因此任何阿贝尔子群在 $G^{\rm ab}$ 中的像大小至多为 $pn$，且为 $p$ 幂。代入[式 (R18)](SPARSE-ARITHMETIC-ROOT-CONES.md)即得 $|G|/(pn)=n^2\mid t$。

## 5　构造及最小次数

先取 $m_0=p^{\lambda+s}$。每个与 $z$ 相容的 $a$ 在主单位商 $C_{p^s}$ 上给出指数 $j$，$j\equiv1\bmod p$。固定这一截面，选择 $u$ 满足 $uj\equiv1\bmod p^s$。用同态 $\Gamma_{m_0}\to G$ 将主单位生成元送到 $z^u$，补因子送到 1。它在公共商 $C_p$ 上正是自然限制，且把 $a$ 送到 $z$。按 (R12) 取 $L=1,C=\Gamma_{m_0}$，轨道大小为 $n^3$，在所需行上全部固定，其余行上固定点为零。

若再把 $\ell$ 并入模数，公共商增加 $C_n$ 因子。在单位群的 $\ell$ 分量上把自然的 $C_n$ 商送到 $\langle x\rangle$，同态在 $p$ 分量上照旧。因为 $x$ 与 $z$ 交换，这给出一张同态。与 $z$ 相容要求此 $\ell$ 分量的商为单位元，所以仍将 $a$ 送到 $z$。现在轨道大小为 $n^2$。并入 $q$ 时用 $\langle y\rangle$ 做同样的事。如果两个都整除 $m$，只需使用其中一个的构造，在更细的类上沿用同一多项式，无需让 $x,y$ 同时交换。

这些轨道都由相应复合域中图子群的不动域给出多项式。其余不相容的截面取常数 1。任意正整数倍通过错开根集后相乘得到。因为根数为 $t$ 的素数确实存在，所需最高次数至少是 $t$，当前构造达到它。(R23) 证毕。

此处给出的是一族数域的存在性构造。用到的射线类域和正则花环积是已有工具，可对照[有限幂零群的最小分歧问题](https://www.cambridge.org/core/services/aop-cambridge-core/content/view/141781DB0334A033F0AC48F68B22FF43/S0010437X10004719a.pdf/div-class-title-on-the-minimal-ramification-problem-for-span-class-italic-span-groups-div.pdf)。这里需要额外控制惯性生成元、商上的导子、可行倍率及全部极小模数，没有声称已算出一般 $p,s$ 的本原元系数。

## 6　一组可以直接使用的多项式

取 $p=s=2$，$\ell=5$，$q=29$。可直接取

$$
\alpha=\sqrt{7+2\sqrt5},\qquad \beta=\sqrt{7-2\sqrt5},
       \qquad E_0=\mathbb Q(\alpha,\beta).
$$

$\alpha\beta=\sqrt{29}$。在 $\mathbb Q(\sqrt5)$ 上两个被开方数都不是平方，因范数为 29，乘积 29 也不是平方。故相对次数为 4，两个独立变号及交换 $\alpha,\beta$ 给出八阶二面体群。$h$ 同时变号，最大阿贝尔子域为 $\mathbb Q(\sqrt5,\sqrt{29})$。它与 $\mathbb Q(\zeta_{16})^+$ 无交，因后者唯一的二次子域为 $\mathbb Q(\sqrt2)$。这里仅需最大阿贝尔子域的信息和两域无交，无须断定整个 $E_0$ 在 2 处的分歧。用第 3 节的商得到 $G$，它的最大阿贝尔子域导子为 $8\cdot5\cdot29$。取 $\tau$ 为 $5\bmod16$ 的像。

要检测 $z$，素数 $r$ 必须满足 $r\bmod16\in\{5,11,3,13\}$。前两类取 $c=1$，后两类取 $c=2$。其他类取常数 1。再按下表使用指定多项式，附加条件不满足时也取常数 1。

| 模数 | 附加条件 | 多项式 | 在目标类上根数 |
|---:|---|---|---:|
| 16 | 无 | $((X^2-35c)^2-284c^2)^2-720c^2(X^2-35c)^2$ | 8 |
| 80 | $r$ 在模 5 为非零平方 | $X^4-28cX^2+80c^2$ | 4 |
| 464 | $r$ 在模 29 为非零平方 | $X^4-14cX^2+29c^2$ | 4 |

**核对。** 当 $c=1$，必须在 $E_0$ 上为恒等。当 $c=2$，必须在 $E_0$ 上为 $h$，且 $\sqrt2$ 在此处变号。三个多项式先看 $c=1$。第一行的根为 $\pm\alpha\pm2\beta$ 及 $\pm2\alpha\pm\beta$，是正则轨道，任一根的稳定子平凡。第二行是 $\pm\alpha\pm\beta$，模 5 的筛选排除了交换两个根式的元素，独立变号中只有恒等能固定某个根。第三行是 $\pm\alpha,\pm\beta$，模 29 的筛选要求两个符号相乘为正，只有恒等能固定某个根。两个平方筛选都用了 $\ell,q\equiv1\bmod4$ 的二次互反。取 $c=2$ 后所有根乘以 $\sqrt2$，恰好把条件改成在 $E_0$ 上为 $h$。

程序的 `family_polynomial(r,m)` 直接返回降幂系数。`family_check(5000)` 略去 $2,3,5,29,59,71$，对其余 663 个素数遍历每个余数，独立按 $7\pm2\sqrt5$ 在有限域中是否同时为平方或同时为非平方作比较。三张表在全部行上相符，共 42 个素数落入目标类。这个有限检验不替代第 2–5 节的一般证明。
