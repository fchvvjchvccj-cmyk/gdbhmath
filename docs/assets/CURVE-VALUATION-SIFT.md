# 二进幂和中指定赋值的计数，有限整除证明

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-c)　·　[曲线等和、局部幂和与多线性映射](../contents/2027-01-01.md#area-2)

2027-01-01 · [方法总览](CURVE-TOOLS.md) · [一般素数的论证](CURVE-VALUATION.md) · [上界](CURVE-VALUATION-UPPER.md)

## 1　一个可直接代入的定理

设 $k=2^a$，$e$ 为奇数，置

$$
A_{a,e}=(\mathbb Z/2^{a+2}\mathbb Z)[X]/(X^e-2),\qquad
 S=\begin{cases}4k&2e<k,\\2k&2e\ge k.\end{cases}
$$

如果自然数 $r,w,L,b$ 满足

$$
\begin{gathered}
 a\ge7,\qquad 1\le r\le a/2,\quad 0\le w\le a,\quad L\ge1,\quad s=\lfloor k/e\rfloor<2^b,\\
 L+2^w\le w(r+1)+1,\qquad L+\tbinom{r+1}{2}\le a+1,\qquad
 L+s+b+r\max(0,b-1)\le a+1 ,
\end{gathered}                                                         \tag{1}
$$

那么

$$
\boxed{\ (S-1)+(1+X)^k+(2^L-1)X^k
   \text{ 在 }A_{a,e}\text{ 中恰需 }S+2^L-1\text{ 个 }k\text{ 次幂。}\ }   \tag{2}
$$

根可为任意整系数多项式的像，允许重复，表示的是和。见 `CurvePower.budget_of`、`Budget.necessary` 与 `Budget.exact`。判据可加强为第 3 节的逐坐标条件。有限商中的结果给出完备局部环中的同一下界，而显示的表示在完备环中也成立。推回数域时还须使用[一般论证第 4 节](CURVE-VALUATION.md)的大范数目标。

例如 $a=25,e=2^{24}-1$ 可取 $(r,w,L,b)=(5,3,11,2)$，最短为 $134219775$ 项。$a=44,e=2^{41}+1$ 可取 $(7,4,17,3)$，最短为 $70368744308735$ 项。后一例 $s=7$，不在三坐标公式的区间内。两例均按整数不等式核验，无需建出整张商环表。

**无界性。** 在 $k/4<e<k/2$，给定任意 $L\ge1$，取 $r=L+7,w=b=2$，所有 $a\ge\binom{r+1}2+L$ 均可。这已给出无界超出量。更好的显式族是

$$
m\ge3,\quad r=2^m-1,\quad w=m+1,\quad L=(m-1)2^m+1,\quad a\ge\tbinom{r+1}2+L-1 .
$$

这时该区间上附加的精度条件自动成立。见增长定理的 `arbitrary`、`growing_interval` 和允许更一般 $e$ 的 `growing`。

**阶数。** 纸面上，取 $r=\lfloor\sqrt{2a}-3\log_2(2a)\rfloor$，$w=1+\lfloor\log_2(r+1)\rfloor$，$L=w(r+1)+1-2^w$，令 $b$ 为使 $s<2^b$ 的最小非负整数。固定 $\eta>0$，当 $e\ge(1+\eta)k/a$ 且 $a$ 充分大时，$s\le a/(1+\eta)$，$b=O(\log a)$，故最后一条有线性余量。其余两条由代入得到，且

$$
L=\sqrt{2a}\log_2\sqrt{2a}+O(\sqrt a).
$$

这与一般素数论证在 $p=2$ 的主项相同。它没有用到形式对数或有理插值。在较小参数下，三坐标证明及[更精细的插值](CURVE-VALUATION.md)有时能给出更多位。

## 2　一条独立的整数递推

设 $T f(j)=f(j+1)$，对任意整数序列定义

$$
D_r f=\left.\left(\prod_{i=1}^r(T-2^i)f\right)\right|_{j=0},\quad B_r=r(r+1)/2,\qquad
 d_{rj}=B_r-B_{r-j}\quad(0\le j\le r).
$$

递推模块只依赖 Mathlib。它有三个用途。

* 若 $f(0)=z$ 且其余项为零，则 $D_rf=(-1)^r 2^{B_r}z$。
* 若第 $j$ 项只知道模 $2^{L+d_{rj}}$，则 $D_r f$ 确定到模 $2^{B_r+L}$。递推一步时用 $d_{r+1,j+1}=r+1+d_{rj}$ 和 $d_{r+1,j}=d_{rj}+j$。这使最前面几项可容纳较大的进位损失。
* 对 $l\ge1$，令 $f_l(j)=\binom{2^j}l$。则

$$
D_r f_l=0\quad(l\le r),\qquad
 2^{B_r}\mid 2^{l-1}D_r f_l .                                        \tag{3}
$$

第三条先对 $x^i$ 在 $x=2^j$ 的取值证明。$i\ge1$ 时结果是 $\prod_{\nu=1}^r(2^i-2^\nu)$，$i\le r$ 时有零因子，$i>r$ 时恰有 $B_r$ 个因子 2。对下降阶乘 $x(x-1)\cdots(x-l+1)$ 逐次乘一次式，得到消去及整除关系。最后用 $v_2(l!)\le l-1$。因此 (3) 可直接用于以二项式为基的其他整数序列。

设 $P\in\mathbb Z[X]$，$F=P^k$。先令 $P(0)$ 为奇数，$G=F-1$、$s'=2^{a-w}$。下标表示系数。由逐次平方，当 $0<i<2^{a-v}$ 时有 $2^{v+1}\mid F_i$。常数项由奇数的 $2^a$ 次幂模 $2^{a+2}$ 为 1 处理。因此

$$
v_2(G_i)\ge w+1-\lfloor i/s'\rfloor,\qquad
 v_2((G^l)_i)\ge (w+1)l-\lfloor i/s'\rfloor .
$$

第一式令 $t=\lfloor i/s'\rfloor\le w$，用 $i<(t+1)s'\le 2^ts'$ 即得，$t>w$ 时自动成立。第二式用卷积和向下取整的不等式 $\lfloor x\rfloor+\lfloor y\rfloor\le\lfloor x+y\rfloor$。负的下界按零处理。

取 $i=k$，则 $\lfloor k/s'\rfloor=2^w$。由 (1)，$l\ge r+1$ 时 $(G^l)_k$ 被 $2^{L+l-1}$ 整除。将

$$
[X^k] F^{2^j}=\sum_{l=0}^{2^r}(G^l)_k\binom{2^j}l\qquad(0\le j\le r)
$$

代入 (3)，常数项为零，$1\le l\le r$ 消失，剩余项都能给出 $B_r+L$ 位。见卷积估计的 `band_pow` 和 `sift_unit`。

## 3　从商环实际读数

设 $N_j=2^{a-j}=s_j e+i_j$，$0\le i_j<e$，$m_j=L+d_{rj}$。更一般地，保留 $a\ge7, 1\le r\le a, w\le a, L\ge1$ 与 $L+2^w\le w(r+1)+1$，把其他精度限制替换成对 $0\le j\le r$ 的下列要求

$$
a<N_j,\qquad \exists b_j\in\mathbb N,\quad
 s_j<2^{b_j},\qquad m_j+s_j+b_j\le a+1.                               \tag{4}
$$

条件 (1) 足以推出 (4)。确实，由 $a-j\ge a/2$ 有 $N_j>a$。$j\ge b$ 时 $s_j=0$ 可取 $b_j=0$。其余 $j$ 用 $d_{rj}\le rj$，取 $b_j=b$。

写 $c_i$ 为按 $X^e=2$ 进位后的第 $i$ 个基系数。则

$$
c_{i_j}(F)=\sum_{t=0}^{a+1}2^t F_{i_j+te}
       \equiv 2^{s_j}F_{N_j}\pmod{2^{s_j+m_j}}.                         \tag{5}
$$

首个等号在模 $2^{a+2}$ 下理解。若 $t\ne s_j$ 且 $t\le a$，令 $v=\min(a-j,\max(t,b_j))$。由 $a<N_j$、$s_j\le a$、$t<2^t$，有 $\max(t,s_j)<2^v$。若 $2^v$ 还整除 $i_j+te$，由于 $e$ 为奇数必有 $2^v\mid t-s_j$，矛盾。故该项赋值至少 $t+a-v+1\ge m_j+s_j$。更大的 $t$ 自动消失。式 (5) 在读取模块中对任何代表多项式证明，不要求次数先降到 $e$ 以下。

对 $F=P^k$，逐次平方还给出 $[X^k]F^{2^j}\equiv F_{N_j}\bmod 2^{a+1}$。若 $P(0)$ 为偶数，取 $k$ 次幂前删去常数项不影响模 $2^{a+1}$ 的结果，只剩下标 $N_0$ 处的 $P_1\bmod 2$，其余 $N_j$ 处是零。定义 $H(P)$ 为常数项为偶且一次项为奇的指示函数。结合第 2 节及 $m_r=L+B_r\le a+1$，得到

$$
D_r(j\mapsto F_{N_j})\equiv(-1)^r 2^{B_r}H(P)\pmod {2^{B_r+L}}.         \tag{6}
$$

同一剩余类的两份表示由 (5) 给出逐坐标同余，再用 `sift_variable` 和 (6) 消去 $2^{B_r}$。计数模块的 `EqualResidue.hits` 因而强制两份表示中 $H=1$ 的项数同余模 $2^L$。实际计算时也可把 (5) 的左边除以 $2^{s_j}$ 后直接代入递推。

## 4　把两类项数相加

标量坐标读取单位个数模 $S$，用先前的标量证明，$2e\ge k$ 时只需保留 $a+1$ 位。又因 $m_1=L+r\ge2$，由 (5) 可提取 $F_{k/2}$ 模 4。逐次平方给 $F_{k/2}\equiv 2P_0P_1\bmod 4$。目标 (2) 的这一项模 4 为 2，故至少要有一个单位，继而至少 $S$ 个。由 (6) 还需要至少 $2^L-1$ 个 $H=1$ 的项。二者互斥，显示的表示取到下界。目标模块同时给出两种项数的必要条件和最短长度。

本篇的有限不等式、无界性与显式参数族由 Lean 检查。渐近记号下的优化、向局部与整体的推论、奇素数的对应公式仍按纸面证明使用。以上确定了特定元素的精确长度，没有断言整个环的最坏长度由这些元素达到。
