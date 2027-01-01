# 两种步长的精确直径与进位

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-c)　·　[曲线等和、局部幂和与多线性映射](../contents/2027-01-01.md#area-2)

2027-01-01 · [工具总览](CURVE-TOOLS.md) · [局部华林数及数表](CURVE-WARING-EXACT.md)

## 1　一般加法群的精确公式

给定交换加法群 $G$、子群 $V,N$、两个集合 $0\in A\subset V,\ 0\in B\subset N$、一个元素 $u$。允许的步长为

$$
u+a\quad(a\in A),\qquad b\quad(b\in B).
$$

称为第一类、第二类。只许相加，可以重复。记 $\delta(X;S)$ 为用 $S$ 中元素表示 $X$ 所有元素时最短长度的最大值，允许空和。若写 $\delta(X/T;S)$，就在给定商群里用 $S$ 的像。设下列直径有限，且 $u$ 在 $G/(V+N)$ 中的阶为 $m$。令

$$
d=\delta((V+N)/N;A),\qquad L=\delta((V+N)/V;B),\qquad
 D\ge\delta(V;A),\quad Y\ge\delta(N;B).
$$

通常 $d,L$ 需要算准，$D,Y$ 只需粗估。

**定理 1。** 若

$$
\begin{gathered}
 D\le m,\qquad (d=D\ \text{或}\ D+Y\le m+d+L),\\
 L\le m\ \text{或}\ mu\in V,
 \end{gathered}                                                         \tag{1}
$$

则

$$
\boxed{\quad\delta(\langle u\rangle+V+N;(u+A)\cup B)=m-1+d+L.\quad}        \tag{2}
$$

上界还可以要求第一类至少用 $d$ 项。若同一元素属于两类，计数按它在表示中所用的标签。定理允许 $d=0$ 或 $L=0$，也可整个应用在另一个商群里。

**上界。** 每个目标唯一决定第一类项数模 $m$ 的余数 $s\in[0,m-1]$。若 $s<d$ 取 $i=s+m$，否则取 $i=s$。总有 $d\le i\le m-1+d$，减去 $iu$ 后写成 $v+w$，$v\in V,w\in N$。

* $i\ge D$ 时，先取 $L$ 个第二类项在模 $V$ 下表示 $w$。剩下属于 $V$，用恰好 $i$ 个 $A$ 填满即可，多出来的位置用 0。
* $i<D$ 时只能有 $d\le i=s<D$。先用 $i$ 个 $A$ 在模 $N$ 下表示 $v$，剩下属于 $N$，用至多 $Y$ 项。此时 $d<D$，故 $i+Y\le D-1+Y\le m-1+d+L$。

**下界。** 写 $mu=p+q$，$p\in V,q\in N$。在两个商群中分别选取最短长度为 $d,L$ 的元素，取代表 $v\in V,w\in N$。令

$$
t=m-1+d,\qquad z=tu+(v-p)+w .
$$

任何表示用第一类 $i$ 项、第二类 $j$ 项，必有 $i\equiv t\bmod m$。若 $i<t$，只能有 $d>0$ 且 $i=d-1$，但 $z-iu=v+q+w$ 在模 $N$ 下至少要 $d$ 项。若 $i=t$，则在模 $V$ 下至少要 $L$ 个第二类项。若 $i\ge t+m$，当 $L\le m$ 时长度已足够，当 $mu\in V$ 时模 $V$ 的要求不变。故 $i+j\ge t+L$。

这个目标中的 $-p$ 用来抵消从第一类少取一整圈所造成的进位。如果直接把两份最远点相加，少取一圈时剩余目标在第一个商群里可能变近。下界中最后一个条件也有必要考虑。例如取 $G=\mathbb Z/10,\ V=0,\ N=2G,\ A=\{0\},\ B=\{0,2\},\ u=3$。此时 $m=2,d=D=0,L=4$，用 $0,2,3$ 的实际直径为 4，式 (2) 却给出 5。事实上三步内得不到 1，四步可用 $3+3+3+2$ 得到 1，其余余类在三步内均达到。

Lean 文件中 `CurveDiameter.Walk` 定义恰用给定步数的路径，`Hit` 同时记录两种项数，`Covers` 和 `Far` 分别是上界与下界证据。`exact_max` 的下界量化所有表示，上界给每个目标构造允许的项数及表示。形式化版本把 $Y$ 写成“至多”，不需要 $0\in B$，但 `Covers` 对第二类使用恰好 $L$ 项。今后可直接在商群上使用。

## 2　何时连 $Y$ 都不必搜索

**定理 2。** 若有加法自同态 $f:G\to G$ 满足

$$
f(u+A)\subset B,\quad f(B)\subset B,\quad
 N\subset f(\mathbb N u+V+N),\quad r f(u)=0,\quad r>0,
$$

则可取

$$
Y=D+r-1+L .                                                           \tag{3}
$$

具体地，写第二类群中的目标为 $f(tu+v+w)$。取 $D\le i<D+r$ 满足 $i\equiv t\bmod r$。如上界的第一种情况，用 $i$ 个第一类和 $L$ 个第二类表示 $iu+v+w$，再把每一步送入 $f$ 即可。已在 `CurveDiameter.scaled` 核验。特别地，(1) 中间的数值条件可用

$$
2D+r\le m+d+1
$$

代替。这里不需要 $r$ 是最小周期。

## 3　把一大群步长存成少数加法陪集

设要计算 $G/T$ 对下列步长的正向直径，其中所有群都取有限，且步长的像生成 $G/T$

$$
S=\bigcup_{j=1}^h (b_j+L_j),\qquad L_j\le G .
$$

相同的步长可以保留不同的标签。两个办法可以组合，也可以给出不同方向的证据。

### 3.1　预留若干标签

令 $I=T+\sum L_j$，在 $G/I$ 只用各 $b_j$ 计算最短长度表 $a(x)$。选一族标签集 $\mathcal F$，每个 $F\in\mathcal F$ 都满足 $T+\sum_{j\in F}L_j=I$。那么

$$
\max_x a(x)\le\delta(G/T;S)
 \le\max_x\min_{F\in\mathcal F}\bigg(|F|+a\Big(x-\sum_{j\in F}b_j\Big)\bigg).   \tag{4}
$$

下界直接投影。上界预留每个标签一项，把剩余的最短路先用各中心实现，再动预留位置吸收 $I$ 中的任意余差。$\mathcal F$ 中只有一个集合也可以。若两界相等，从下界的最远点取任意提升都是最难目标。

### 3.2　仅要求命中某一类一次

选非空标签集合 $F$，取

$$
T\subseteq K\subseteq\bigcap_{j\in F}(T+L_j),\qquad
 R=T+\sum_{j\notin F}(\langle b_j\rangle+L_j).
$$

记 $a_K$ 为在 $G/K$ 用全部实际步长的最短长度表，$S_F$ 是带所选标签的步长。则

$$
\max_x a_K(x)\le\delta(G/T;S)\le
 \max_x\Big(1+\min_{b\in S_F}a_K(x-b)\Big).                              \tag{5}
$$

一旦路径用了一个标记项，改变该项就可以调整整个 $K/T$，得到上界。若 $K\not\subset R$，**右边必取等**。每个投影纤维总有一个点在 $R$ 外，任何到它的路径都必须带一个标记项。实际上只需对右端达到最大的一个纤维找出如此的点即可。若两界本来就相等，完全不需要检验 $R$。

(4) 和 (5) 可用于其他离散和集。容易出错的是把“没有扩大加法生成群”的某一步删掉，这会破坏最短长度。本例的程序保留了全部非零赋值层。只有用于上界的预留集合、或只关心生成群时才能选子集。
