# 按 Frobenius 类型读取真实多项式的素因子

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-s)　·　[双边大筛与稀疏算术](../contents/2027-01-01.md#area-5)

2027-01-01 · [转移定理](SPARSE-ARITHMETIC-TRANSFER.md) · [迹权与平滑平均](SPARSE-ARITHMETIC-TRACES.md) · [反向构造多项式](SPARSE-ARITHMETIC-ROOTS.md) · [增长窗口](SPARSE-ARITHMETIC-GROWTH.md)

## 1　固定分裂域，先算每个标记的实际强度

给定非恒定整系数多项式 $F$，只保留不同的不可约因子，令 $E$ 为分裂域，$G=\operatorname{Gal}(E/\mathbb Q)$。略去首项系数、判别式和分歧等有限个坏素数。若 $p$ 的算术 Frobenius 在共轭类 $C$，则 $F\bmod p$ 的不同根数正好是 $C$ 在复根集上的不动点数 $h_C$。这是[多项式根数的经典 Frobenius 描述](https://www.college-de-france.fr/media/jean-pierre-serre/UPL9140953003901187132_14___Lectures_on_N_X.pdf#page=36)。对实际素数样本，只数单位根。除掉常数项的有限个素因子后，仅当 $F$ 有因子 $X$ 时须减去一个恒定的零根。下面以 $h_C^\circ$ 表示实际使用的根数。整数时就是 $h_C$。

按 $C$ 分出标记，命中要求 $p\mid F(n)$。每个 $p$ 只有相应类型可以命中。整数和素数样本的参考概率分别是 $h_C^\circ/p$ 和 $h_C^\circ/(p-1)$，再乘类条件。若还限定 $p\equiv a\bmod m$，$(a,m)=1$，记

$$
J=E\cap\mathbb Q(\zeta_m),\qquad
    \sigma_a(\zeta_m)=\zeta_m^a.
$$

$J/\mathbb Q$ 阿贝尔，故整个 $C$ 在 $J$ 上的限制相同。强度为

$$
\boxed{\displaystyle
   \rho_{C,a}=h_C^\circ\,\frac{|C|}{|G|}
       \frac{[J:\mathbb Q]}{\varphi(m)}
             {\bf1}_{C|_J=\sigma_a|_J}.}                              \tag{F1}
$$

没有同余条件时用 $m=1$。限制不合时没有这样的好素数。强度为零的标记应删除，不能拿零强度去套总篇的正强度定理。

证明是复合域的伽罗瓦群由限制相容的有序对组成，阶为 $|G|\varphi(m)/[J:\mathbb Q]$。若相容，恰有 $|C|$ 对满足条件。固定 $E,m$ 时，由 [Arango-Piñeros、Keliher、Keyes 的定理 A](https://arxiv.org/pdf/2103.14747#page=3)对相应乘积取对数，$\sum p^{-2}<\infty$，已经得到 (1) 的常数加 $o(1)$。改成 $p-1$ 使累计和改变一个常数加 $O(1/x)$。还可用[有效 Chebotarev 定理](https://arxiv.org/abs/1803.02823)在固定复合域上分部求和，满足[首迹篇 (A10)](SPARSE-ARITHMETIC-TRACES.md)的所有固定对数精度。固定域的一般主项和下列固定多项式应用均无需算术张量曲线。

## 2　XVI.C 引理 26.1 具体增加哪一项估计

按[第 XVI.C 篇第 131–132 页](https://github.com/openai/math/blob/a2bbc6fd79ca59f967fa6599169d1e688ca75185/preprints/The-arithmetic-tensor-curve-December-30-2026/XVI.C/paper.pdf)的约定，固定数域 $K$ 及有限伽罗瓦扩张 $E/K$，$\Delta$ 为伽罗瓦群，$\psi$ 是在无穷正标量射线上平凡的酉 Hecke 角色，$F_\psi$ 为有限导子的范数，$B_\psi$ 为无穷处实频率与角指数绝对值的最大值。只取绝对剩余次数一、在扩张及角色中都不分歧的素理想。原文引理在 $x\le z\le2x$、$x\ge2$ 给出

$$
\sum_{\substack{x<N\mathfrak p\le z,\ \deg\mathfrak p=1\\
                   \mathrm{Frob}_{\mathfrak p}\in C}}
      \psi(\mathfrak p)\log N\mathfrak p
     =a(\psi,C)(z-x)+
        O_{E/K}\!\left(x^{11/12}\log^2(2xF_\psi(2+B_\psi))\right).     \tag{F2}
$$

当角色经互反映射来自 $\Delta^{\rm ab}$ 时，$a=|C|\psi(C)/|\Delta|$，否则为零。该引理的证明调用同系列关于 Hecke 零点的结果。这里将 (F2) 作为**条件输入**，没有独立验证上游结论。

令 $K=\mathbb Q$，展开 $p\equiv a\bmod m$ 的指标为
$\varphi(m)^{-1}\sum_{\chi\bmod m}\overline{\chi(a)}\chi(p)$。用 $\psi(p)=\chi(p)$ 的互反约定，有限导子至多 $m$，无穷参数有界。非本原角色须额外删去 $p\mid m$，代价至多 $O(\log(2m))$。主项中仅有来自 $\operatorname{Gal}(J/\mathbb Q)$ 的角色，由正交关系得到 (F1)，暂不乘根数。归一化平均的误差没有 $\varphi(m)$ 倍的损失。固定多项式的其他有限例外也可吸收。

在各段 $(x,2x]$ 上用 $1/(t\log t)$ 分部求和。端点项和导数积分均为
$O_{E,F}(x^{-1/12}\log^2(2xm)/\log x)$。从 $x$ 开始把这种误差在所有二进段相加，利用 $\sum_{j\ge0}2^{-j/12}(1+j)^2<\infty$，得到

$$
\sum_{p\le x}q_{C,a}(p)
   =\rho_{C,a}\log\log x+\beta_{C,a,m}
           +O_{E,F}\left(\frac{x^{-1/12}\log^2(2xm)}{\log x}\right).   \tag{F3}
$$

每个 $m$ 有自己的常数。固定 $m$ 时余项为 $O_{E,F,m}(x^{-1/12}\log x)$，$p-1$ 的改动仍可吸收。这个计算也解释了为何只在 (F2) 写明的固定域上保留导子依赖。没有把有限域扩张的判别式藏进据称绝对的常数。

## 3　一个多项式，两种不同的读数

取 $F=X^3-2$。它在 2 处 Eisenstein，判别式为 $-108$，故群是 $S_3$，唯一的二次子域为 $\mathbb Q(\sqrt{-3})$。$p>3$ 时根都非零。

| 类 | 大小 | 根数 | 强度 | 必要的 $p\bmod3$ |
|---|---:|---:|---:|---:|
| 换位 | 3 | 1 | $1/2$ | 2 |
| 恒等 | 1 | 3 | $1/2$ | 1 |
| 三循环 | 2 | 0 | 0 | 1 |

因此三根类再要求 $p\equiv1\bmod3$ 时强度仍为 $1/2$。这里 $[J:\mathbb Q]=2$。若误把两个筛选独立相乘会得到 $1/4$。

对每个真实样本 $n$，将 $p>3$、$p\mid n^3-2$ 的素数按一根和三根记为 $A,B$。令 $E_{A,r}$ 为 $A$ 中 $1/p$ 的第 $r$ 个初等对称式，$B$ 同理。设

$$
U=E_{A,2},\qquad V=E_{B,3},\qquad
       K_I=\lim_{x\to\infty}(\log x)^{\rho_I}
                    \prod_{3<p\le x}(1-q_I(p)).
$$

整数用 $p$，素数用 $p-1$ 作局部概率分母。记 $Q$ 为半径 $e^{-L}$ 的最大区间概率，$L\to\infty$，$L=o(\log X)$。由[算例 1](SPARSE-ARITHMETIC-EXAMPLES.md)和[算术转移](SPARSE-ARITHMETIC-TRANSFER.md)，在两种实际样本及各自独立模型中都有

$$
\begin{aligned}
     Q_{UV}(e^{-L})&\sim \frac{K_B}{8}\frac{(\log L)^2}{L^{1/2}},\\
     Q_{U+V}(e^{-L})&\sim\frac{K_{\{A,B\}}}{16}\frac{(\log L)^3}{L}.
 \end{aligned}                                                        \tag{F4}
$$

两个读数唯一的主峰中心都是零。乘积只需限制一类，两类同价，第二层选择可保留两次命中的 $B$，系数 $(1/2)^2/2!=1/8$。加和须同时限制两类，故再乘 $1/2$。只用三次多项式不可约所给的总强度 1 会丢失第一个式子的两个指数。真实样本没有增加任何额外数字判定。

## 4　允许多项式平移和窗口长度一起增长

固定首一、无重根的 $F\in\mathbb Z[X]$，要求它的两个不同复根之差都不是非零整数。固定次数为 $d$。例如 $X^3-2$ 满足。对 $1\le i\le H$，考察 $p\mid F(n+i)$，各位置可按固定共轭类或类的并集筛选，并可再指定模 $m_i$ 的单位类集合 $A_i$。将位置上的欧拉因子取自[增长窗口第 2 节](SPARSE-ARITHMETIC-GROWTH.md)的有限表，取充分大固定 $P_0$，只读 $p>P_0$，使各因子大于一且无极点。可取和，亦可用非零有理系数加权，固定输入的高度界同该节。

令 $\rho_i$ 按 (F1) 相加，$S=\sum_i\rho_i$。对任意模数，若 $|A_i|\le(\log(2H))^C$，或另接受 (F2) 且 $|A_i|\le H^C$，$C$ 固定，则有 (G19)，在 (G14) 下也适用于真实整数。为看清所需的一致性，取 $P=A H$，$A>2d$ 充分大。小集合用下节的 (F5)。对幂次大小的集合，(F2) 推出的 (F6) 在 $x\ge H^{C'}$ 上有一致的 $O(1/\log x)$ 误差，$C'$ 为足够大的固定常数。第 6 节说明为何允许从这一高度开始。

**处理同素数在不同位置同时命中。** 把 $p\le P$ 及 $p>P$ 中整除以下非零整数的素数全放进分支

$$
R_H=\prod_{r=1}^{H-1}
                 |\operatorname{Res}_X(F(X),F(X+r))|.
$$

非零性由根差条件给出。每个结式至多 $(2+r)^{O_F(1)}$，故 $\log R_H=O_F(H\log(2H))$。大于 $P$ 的例外素数至多 $O_F(H)$ 个，从一般标记中拿掉它们后，每个位置的累计和只改一个常数和 $O_F(H/x)$ 的尾部。这正好得到 (G18)。剩余每个素数至多命中一个位置，原因是两个平移若有共同根，必整除相应结式。

小素数全部指定余数需 $e^{O(H)}$ 的模数。对每个大的例外素数，指定一个全部位置均跳过的事件，其概率至少 $1-Hd/p>1/2$。由此可得概率至少 $e^{-O(H)}$ 的一个分支。其余分支按实际作用合并，亦可在比较样本时逐个余数展开。分支总模数和每一位置的有理系数高度最多为 $e^{O_F(H\log(2H))}$，后者由固定有限函数表和上述素数乘积得出。真实命中在 $p>X^{d+1}$ 时停止，因 (G14) 保证 $H=o(X)$。于是[增长窗口第 9 节](SPARSE-ARITHMETIC-GROWTH.md)的所有条件均已验证。

例如处处只用 $X^3-2$ 的三根类时，$S=H/2$。独立模型和允许的整数区间都有

$$
Q_H(e^{-L})\sim\mathcal D_H L^{-H/2},\qquad
     \log\mathcal D_H=(H/2)\log\log H+O(H).
$$

取这里的 $Q_H$ 为全长 $e^{-L}$ 的区间。没有覆盖随 $H$ 变化的分裂域。若存在固定的非零整数根差，某些平移可对无穷多个素数共享因子，不能把所有重叠收入有限分支。

## 5　模数任意大时，区别在于选多少个单位类

固定分裂域和共轭类条件。记 $A\subseteq(\mathbb Z/m\mathbb Z)^\times$，$k=|A|\ge1$，$q_A$ 为按该集合保留的概率，$\rho_A$ 由 (F1) 相加。以下估计对 $m$ 没有上限，常数项 $\beta_{A,m}$ 随输入变化，**误差为绝对误差**。根数和有限个共轭类均可在固定域常数内吸收。

**已有的无条件输入。** [Frei 与 Tinková，第 35 页命题 6.3](https://arxiv.org/pdf/2408.17441#page=35)对固定伽罗瓦域、任意模数、单个余数类给出相应 von Mangoldt 和的任意对数次误差。其隐常数非有效。去掉高次素数幂只需 $O(\sqrt x\log^2 x)$。对 $k$ 个类相加，由 $1/(t\log t)$ 分部求和得到，对每个固定 $B>0$，

$$
\sum_{p\le x}q_A(p)=\rho_A\log\log x+\beta_{A,m}
                           +O_{E,F,B}(k(\log x)^{-B}).               \tag{F5}
$$

例如可先将原命题误差取为 $O(x(\log x)^{-B-1})$，尾积分收敛并有余量。对 $k\le(\log(2H))^C$，取 $B>C+1$，在 $x\ge P$ 上已满足 (G18)。

**接受 (F2) 后。** 可得更强的

$$
\sum_{p\le x}q_A(p)=\rho_A\log\log x+\beta_{A,m}
                 +O_{E,F}\big(\sqrt{k}\,x^{-1/12}\log(2x)\big).       \tag{F6}
$$

以下对每段 $x\le z\le2x$ 分别估计。暂去掉根数，考虑 $\log p$ 加权和。

1. 当 $m\le x$，把 $\mathbf1_A$ 展开为 $\sum_\chi c_\chi\chi$，其中
   $c_\chi=\varphi(m)^{-1}\sum_{a\in A}\overline{\chi(a)}$。
   由 Parseval 和柯西不等式，$\sum_\chi|c_\chi|^2=k/\varphi(m)$，$\sum_\chi|c_\chi|\le\sqrt k$。对每个角色用 (F2)，包括本原化后重新删去 $p\mid m$ 的 $O(\log(2m))$，误差合计
   $O_E(\sqrt k\,x^{11/12}\log^2(2x))$。主项逐类按 (F1) 相加。
2. 当 $m>x$，每个余数至多出现一次，实际和至多 $O(\min(k,x)\log(2x))=O(\sqrt{kx}\log(2x))$。主项至多 $O_E(x k/\varphi(m))$。用 $k\le\varphi(m)$ 和 $\varphi(m)\gg\sqrt m$，得 $O_E(\sqrt k\, x^{3/4})$。末一初等界可由每个素数幂的 $\varphi(p^e)^2/p^e\ge1$ 直接相乘，唯一例外为 $2^1$，损失因子 $1/2$。故整段误差也被上一项包住。

按第 2 节分部求和并相加，得 (F6)。尤其 $k\ll H^{1/6}/\log^4(2H)$ 时，在 $x\ge P$ 上已有一致的 $O(1/\log x)$。界线 $m=x$ 随二进段移动，不用一次选定。模数只决定使用哪些素数，筛选 $n$ 的中国剩余定理不含这些 $m$。

## 6　为何还能用任意固定幂数量的单位类

把[增长窗口 (G18)](SPARSE-ARITHMETIC-GROWTH.md)的累计和误差只要求在 $x\ge P'=\max(P,H^{C'})$ 上成立，其他假设特别是逐点界 $q_i(p)\le D/p$ 不变，(G19) 的两式都成立。证明分三步。

* $P<p\le P'$ 段每个位置的总概率至多 $D\sum_{P<p\le P'}1/p=O_{D,C'}(1)$。又 $\log\log P'-\log\log H=O_{C',A}(1)$，故在 $P'$ 代回仍有 $\beta_{i,H}=-\rho_i\log\log H+O(1)$。跳过乘积的常数保留原来的双向界。在 $x<P'$ 时，(G5) 直接用这一段的 $e^{O(H)}$ 即可。
* 等值的两份表的计数只用了逐点界。尾部和 (G13) 要求小的相对误差时，使用的 $x$ 至少是 $e^\Delta$，其中 $\Delta=C_4 H\log L$。在所述范围它大于 $P'$。故每一步相对精度保持。
* 在 (F6) 中取 $k\le H^C$，$C'>6C+2$，则 $\sqrt{k} x^{-1/12}(\log(2x))^2=O_C(1)$ 对 $x\ge P'$ 一致成立。有限重叠素数造成的 $O(H/x)$ 项照旧。由此得到第 4 节的增强范围。

**还能从 (F5) 单独取出哪部分。** 对 $k\le H^C$、任意 $m$，即使不用 (F2)，(G19) 的**第一式**也有效，$\mathcal D_H$ 仍按原精确乘积和同值权重计算。事实上，(G5) 的粗略上界随时可取 $e^{O(H)}(\log x/\log H)^{DH}$，由逐项上界和 Mertens 定理给出。这已经足以得到 (G8) 的相应尾界以及 $\max B_H=e^{O(H)}$。在 $x\ge e^\Delta$，(F5) 取 $B>C+3$ 就有 (G13) 所需的精度。

为比较被删掉的加法误差，还需下界。任取固定 $0<\eta<1$，令 $x_0=\exp(H^\eta)$，对大 $H$ 在该点取 $B>(C+1)/\eta$，则 (F5) 的误差为 $O_\eta(1)$。从 $P$ 到 $x_0$ 的质量及 $\rho_i(\log\log x_0-\log\log P)$ 各至多 $D\eta\log H+O_D(1)$。代回常数和二次项，得到

$$
\log\mathcal D_H=S\log\log H+o(H\log H) .                      \tag{F7}
$$

这里先固定 $\eta$ 再让它趋零。特别是 $\mathcal D_H\ge \exp(-O(H\log(2H)))$，第 9 节的 $\Delta$、被丢弃的 $L^{-3(D+1)H}$ 及 (G16) 误差仍足够。这个推论保留了精确的相对等价式，但 (F7) 的误差大于 (G19) 第二式的 $O(H)$。强度极小时，上述任何累计误差都不保证单个素数区间内存在命中。

## 7　大量单位类与移动精度

[有限精度篇 (C2)、(C4)](SPARSE-ARITHMETIC-CUTOFF.md)给出另一种处理方式。对任意模数和任意数量的单位类，先用各自可见的素数计算有限乘积即可得到主峰的相对等价式。要进一步换成 (G19) 第一式，只须且必须检查所有位置在各自截止点的余项之和是否趋零。该篇第 3–7 节给出类别数上限如何影响这个条件的判据和反例。[余数类篇 (J2)、(J8)](SPARSE-ARITHMETIC-RESIDUES.md)估计任意选择单位类会造成多大的累计误差，并给出挑选最不利筛选的排序办法。这里的新增限制影响的是用极限常数替代有限乘积的精度。
