# 任意域上非平凡自消去外幂空间的全部取等情形

整理　**Le Cao**　·　[首页](../../README.md) · [总索引](../README.md) · [A50　分拆、区分与匹配极值](../five-research/A.md)

[多行匹配与两种构造](PARTITION-CUT-EXTERIOR-MATCHING.md) · [从一次方程传回秩](PARTITION-CUT-TANGENT.md) · [核与像](PARTITION-CUT-ANNIHILATOR.md) · [研究记录](../worklog/2026-12-28-partition-cuts.md)

这篇去掉[原先的二次秩检验](PARTITION-CUT-EXTERIOR-MATCHING.md)。主要问题是等号。全篇用代数恒等式及向量空间维数，允许特征为二。证明使用集合版 Hilton–Milner 的分类。这里的外幂结论是纸面证明。

## 1　结论

设 $K$ 为任意域，$\dim_K V=n$，$k\ge2,\ n>2k$。设

$$
L\le\bigwedge^k V,\quad L\wedge L=0,\quad
   Z_1(L)=\{v\in V:v\wedge L=0\}=0 .
$$

第一条件要求每对元素相乘为零，包括同一个元素取两次。第二条件排除有共同一次因子的子空间。则

$$
\dim L\le H(n,k)=
             \binom{n-1}{k-1}-\binom{n-k-1}{k-1}+1 .               \tag{1}
$$

**等号恰为以下两型。**

1. $k\ge3$。取 $V=K e\oplus D$，在 $D$ 中取 $k$ 维子空间 $U$，令 $u$ 为其非零顶外积。写 $B=\{b\in\bigwedge^{k-1}D:b\wedge u=0\}$。取

$$
L=e\wedge B+K(u+e\wedge z),\qquad z\in\bigwedge^{k-1}D,
                  \qquad (1+(-1)^k)u\wedge z=0 .                   \tag{2}
$$

   $k$ 偶且特征不为二时可取 $z=0$。其余情形可取任意 $z$，只需保留模 $B$ 的陪集。
2. $k=2,3$。在四维 $P\le V$ 中选三维 $R\le\bigwedge^2P$，满足 $R\wedge R=0$ 且 $Z_1(R)=0$。取

$$
L=R\quad (k=2),\qquad L=R\wedge V\quad (k=3).      \tag{3}
$$

   特征不为二时这等同于 $R$ 是某个三维空间的全部二次向量。特征二时例如可以取 $R=\langle e_{12}+e_{34},e_{13},e_{14}\rangle$。

不同的参数不要求给出不同同构类。若 $n=2k$，由非退化的顶外积配对，(1) 仍为精确值。取等的是所有满足 $Z_1=0$ 且等于自身正交补的空间。此时不能用上面的列表限制全部取等例。

[Bulavka、Gandini、Woodroofe 定理 1.5](https://arxiv.org/pdf/2406.17857#page=2)已经证明了维数界，论文记号说明在表述时假设特征不为二。该文的第 5 节在公共一次因子出现时寻找二维覆盖。本篇使用相近的过渡，但只按单个坐标分次，最终保留一条通向非平凡坐标等号例的退化过程。再从该过程恢复原空间的二次倍数，证明分类。低次几何部分同时使用[多行匹配第 2、3 节](PARTITION-CUT-EXTERIOR-MATCHING.md)中自足的代数引理。

## 2　只需找出二次倍数

定义

$$
C_2(L)=\{a\in\bigwedge^2V:
                 a\wedge\bigwedge^{k-2}V\subseteq L\}.
$$

它是一个矩阵的核，与扩域相容。对自消去的 $L$ 有

$$
C_2(L)\wedge L=0,\qquad C_2(L)^2=0 .          \tag{4}
$$

若其中一个外积非零，可以在第一式再乘 $k-2$ 个点，或在第二式再乘两组各 $k-2$ 个点，保持非零，因 $n\ge2k$。这与 $L^2=0$ 矛盾。

$k=2$ 时直接用二次分类引理即可。$k\ge3$ 时我们将证明

$$
\dim L=H(n,k)\quad\Longrightarrow\quad
                  \dim C_2(L)\ge k .                                \tag{5}
$$

有了 (5)，若 $C_2(L)\subseteq e\wedge V$，模去 $e$ 后，$L$ 的投影非零且被至少 $k$ 个独立向量消去。因此投影恰为这 $k$ 个向量的顶外积直线。投影核包含于 $e\wedge B$，由等号必须取满。最后一行的平方为零给出 (2)。若 $C_2(L)$ 没有一次公共因子，[二次分类引理](PARTITION-CUT-EXTERIOR-MATCHING.md#二次向量的分类引理)迫使 $k=3$，且 $R=C_2(L)$ 如 (3)。此时 $R\wedge V\subseteq L$，而 $R\wedge P=\bigwedge^3P$，故 $\dim(R\wedge V)=4+3(n-4)=H(n,3)$，取满即得 (3)。两型反向验证和维数计算见[构造原文](PARTITION-CUT-EXTERIOR-MATCHING.md)。所以余下只需证明 (1)、(5)。

## 3　始终保留非平凡的终点

按[单坐标分次](PARTITION-CUT-TANGENT.md)操作。每步把一个基向量乘 $t$，其他基向量不动，在行空间上取 $t=0$ 的极限。极限仍自消去。先依一组固定基逐坐标操作，若始终没有一次公共因子，最终得到非平凡的坐标族。

假设某一步首次出现了公共因子。把该步前的空间仍记为 $L$，被乘 $t$ 的基向量为 $e$，补空间为 $D$。极限含有原 $L$ 在 $D$ 上的投影。该投影非零，否则 $e$ 已是公共因子。若某非零向量消去极限，则它必在 $D$ 中，因为它与非零投影相乘的含 $e$ 部分必须为零。记它为 $f$。于是

$$
e\wedge f\wedge L=0 .
$$

放弃刚才产生平凡族的那一步。令 $P=K e+K f$，取新分解 $V=P\oplus W$。在当前空间中加入

$$
A=\bigwedge^2P\wedge\bigwedge^{k-2}W .
$$

加入不破坏自消去，也不可能产生新的公共一次因子。每行所有单项都至少用一个 $P$ 中的坐标。任何消去 $A$ 的一次向量必在 $P$ 中，因非零的外部向量可再补 $k-2$ 个点。

下面只对 $W$ 的一组基逐坐标操作。完整的 $A$ 和至少使用一个 $P$ 坐标的条件保持。目标是在非平凡空间内找到某个 $0\ne h\in P$ 及 $0\ne b\in\bigwedge^{k-1}W$，使 $h\wedge b$ 在当前空间内。

* 若一直保持非平凡，完成后已经按全部 $W$ 坐标分成直和。$A$ 以外的每个部分形如 $P_I\wedge e_I$，$|I|=k-1,\ P_I\le P$。至少有一个非零部分，否则只有 $A$，这与非平凡矛盾。
* 若某一步首次产生公共因子 $h$，必有 $h\in P$。记该步的外部坐标为 $d$。回到这一步之前，同样由投影得到 $h\wedge d\wedge L=0$。加入 $h\wedge d\wedge\bigwedge^{k-2}V$，仍保留全部要求，并得到所需 $h\wedge b$。

补 $h$ 为 $P$ 的一组基 $h,g$，现在只把 $h$ 乘 $t$。极限有全部 $A$，还同时有非零的 $h\wedge B_1$ 和 $g\wedge B_2$ 两部分，$B_i\le\bigwedge^{k-1}W$。前者由刚得到的行保证，后者由 $h$ 原先不是公共因子保证。因行内含 $h,g$ 的部分可以用 $A$ 消掉，三部分为直和。再逐个处理 $W$ 的所有坐标，保持两部分都非零。这样得到的坐标族仍非平凡，因为消去 $A$ 的一次向量在 $P$ 中，消去两部分又要求它同时平行于 $h$ 和 $g$。

最后的坐标单项给出一个两两相交且没有公共点的 $k$ 元集族，大小至少是起始维数。由[集合版定理 1.2 及其取等分类](https://arxiv.org/pdf/1509.05464#page=2)得到 (1)。**起始维数取等时，所有加入空间的步骤均未增加维数，因而可以直接略去。** 这就得到一条从原空间到下列标准坐标空间的纯换基退化。

* 若 $k\ge4$，终点为 (2) 的 $z=0$，其中 $e$ 与 $U$ 都是坐标选取。
* 若 $k=3$，终点还可能是任意三元组至少命中某固定三点中的两个所给出的坐标空间。两种终点都有四个坐标，使到这四个坐标的全部三次单项的投影满秩。第一种取 $e$ 和 $U$，第二种取固定三点再加任意一点。

## 4　$k\ge4$ 时，哪些一次变化有可能发生

在第 3 节的坐标终点写

$$
V=K e\oplus D,\qquad D=U\oplus W,\quad
   \dim U=k,\quad m=\dim W=n-k-1\ge k,\quad a=k-1 .
$$

下文也以 $U,D,W$ 表示相应的坐标集。$u=e_U$。$B$ 由 $D$ 中命中 $U$ 的所有 $a$ 元单项张成，补空间是 $C=\bigwedge^a W$。取 $O\le\bigwedge^k D$ 为除 $u$ 外所有坐标单项的张成。终点 $H=K u+e\wedge B$，余坐标为 $O+e\wedge C$。

令 $\epsilon^2=0$。图表中任一一次变化可写为

$$
\begin{aligned}
 u &\longmapsto u+\epsilon(h+e\wedge z),\\
 e\wedge b &\longmapsto e\wedge b+\epsilon(f(b)+e\wedge g(b)),\qquad b\in B ,
\end{aligned}
$$

其中 $h,f(b)\in O,\ z,g(b)\in C$，$f,g$ 线性。要求所有两行外积的一次项为零。

### 4.1　先消去 $h,g$

把第一行与第二行相乘。其不含 $e$ 的部分给出 $u\wedge f(b)=0$，所以 $f(b)$ 只使用命中 $U$ 的单项。其余部分给出

$$
h\wedge b+u\wedge g(b)=0.                 \tag{6}
$$

若 $h$ 有一个非零单项 $T$ 满足 $|U\setminus T|\ge2$，取 $D\setminus T$ 中的 $a$ 元集 $J$，要求含其中一点且不含另一点。这是可能的，因为 $\#(D\setminus T)=m\ge a+1$。以 $b=e_J$ 代入，$T\cup J$ 在左边只能由该 $T$ 贡献，右边带 $u$ 的项缺少相同支撑，矛盾。因此 $h$ 只可能由把 $U$ 中一个坐标换成 $W$ 中一个坐标产生。每个这样的系数都能由相应的初等换基实现。减去这些一次变化，便有 $h=0$，再由 (6) 与 $u\wedge -$ 在 $C$ 上单射得到 $g=0$。

第一行与自己相乘给出 $(1+(-1)^k)u\wedge z=0$。所以 $z$ 不是自由的情形恰为 $k$ 偶且特征不为二，此时 $z=0$。自由时 $z$ 的每个选择都有 (2) 的精确构造。

### 4.2　$f$ 中不能删去原有坐标

对 $B$ 的坐标行 $b=e_J$，设 $f(b)$ 的 $T$ 项非零，$|T|=k,\ T\ne U$。任取 $D\setminus T$ 中命中 $U$ 的 $a$ 元集 $I$。把 $e\wedge e_J$ 与 $e\wedge e_I$ 两行相乘，读输出 $\{e\}\cup T\cup I$ 的一次项。若要抵消 $T$ 的贡献，必须

$$
J\setminus T\subseteq I,\qquad
             T'=(T\cup I)\setminus J
             \ \text{是}\ f(e_I)\ \text{的非零项}.                 \tag{7}
$$

这也涵盖两行相同的情形，只要一个一次项非零，就必须有配对的另一项。

若 $J\setminus T\ne\varnothing$，这些 $I$ 的交非空。因 $|D\setminus T|=m\ge a+1$，若 $U\setminus T$ 有两个点便可避开任意一个指定点，若只有一个点则交恰为该点。因此

$$
U\setminus T=J\setminus T=\{w\},\qquad
               T=(U\setminus\{w\})\cup\{d\},\quad d\in W .
$$

选 $I$ 由 $w$ 和 $W\setminus\{d\}$ 中 $k-2$ 点组成。由 (7)，$T'$ 命中 $U$ 的点数至多为 2，因为 $J$ 含 $w$ 且至少还含 $U$ 中的 $k-3$ 点。而 $w\in I\setminus T'$。把刚证明的必要条件用于 $I,T'$ 就要求 $T'$ 含 $U$ 中 $k-1$ 点，与 $k\ge4$ 矛盾。这证明 $J\subseteq T$。

### 4.3　只剩下每个新增坐标的一个系数

固定 $d\in D$，顶点取全部满足

$$
J\subseteq D\setminus\{d\},\quad |J|=a,\quad
     J\cap U\ne\varnothing,\qquad J\cup\{d\}\ne U
$$

的集合。不交的两顶点连边。对顶点 $J$，把 $f(e_J)$ 的相应项按 $e_d\wedge e_J$ 定向。由[两行的符号公式](PARTITION-CUT-TANGENT.md)，每条边两端的系数相同。也可将 $e\mapsto e+\epsilon e_d$ 的两个已知相消项代回直接核对。

该图连通。记 $D'=D\setminus\{d\},\ U'=U\setminus\{d\}$，则 $|D'|\ge2a+1,\ |U'|\ge3$。顶点恰为命中且没有包含全部 $U'$ 的 $a$ 元集。若两顶点只差一个点且它们的并未包含 $U'$，则有共同邻点。只需在并之外取 $a$ 点并保留一个剩余的 $U'$ 点。所得集合也不包含全部 $U'$，因为它避开了原顶点。现在用换一个点的操作，先逐个把多余的 $U'$ 点换到外部，直到只余一个。可以这样做，因为 $D'\setminus U'$ 至少有 $a$ 点。保持这一个点，把其他点换到同一批固定的 $a-1$ 个外部点，最后把保留点换到指定的 $U'$ 点。每次的并都漏掉 $U'$ 中至少一点，故每次能用两条不交边实现。

因此整个 $f$ 由一次换基 $e\mapsto e+\epsilon v$ 得到，$v\in D$。若某个项落入原有主列，只需在图表中消掉。这完成了一次方程的求解。

### 4.4　传回原空间

取参数族为 (2) 的允许 $z$，再同时对所有行施加单位矩阵附近的任意换基。回到所选图表时只需逆转常数项为单位阵的主块。上面证明这些参数实现了全部一次解。对该族恒有 $\dim C_2\ge k$，因为 $e\wedge U$ 的所有 $k$ 次增广均在其中。此为[传回定理](PARTITION-CUT-TANGENT.md)中的秩条件，因此 (5) 在原域成立。

这一节还给出一次解空间的精确维数

$$
k m + (n-1)+
           \begin{cases}
             0 & k\text{ 偶且 }\operatorname{char}K\ne2,\\
             \binom m{k-1} & \text{其余情形}.
           \end{cases}                                              \tag{8}
$$

第一项由 $h$ 读出，第二项由每个 $d$ 的非空顶点组读出，第三项由 $z$ 读出，三者独立。

## 5　$k=3$ 时，只用四维投影和相邻的商空间

这部分不使用一次方程张满的判据。三次情形在特征二下尤其需要注意，不能从坐标终点就假设全部二次向量都可分解。

由第 3 节，某个退化的终点存在满秩四维投影。相应 $4$ 阶子式在退化参数为零时非零，在有理函数域也非零。换回原空间后可在一个无限扩域上选

$$
V=P\oplus D,\quad \dim P=4,\quad m=\dim D=n-4\ge3,\quad
              L\twoheadrightarrow\bigwedge^3P .
$$

下文先在该扩域中证明，最后用 $C_2$ 的秩下降到原域。按因子来自 $D$ 的个数分次，给每个 $h\in\bigwedge^3P$ 线性地选提升

$$
x_h=h+\alpha_1(h)+\alpha_2(h)+\alpha_3(h),
       \qquad \alpha_i(h)\in\bigwedge^{3-i}P\wedge\bigwedge^iD .
$$

记投影核为 $Y$，则 $\dim Y=H(n,3)-4=3m$。

### 5.1　核的第一层必为一个完整的张量积

$L$ 中没有非零向量只含 $D$ 次数至少二的项。若有，把它与每个 $x_h$ 相乘。先读 $D$ 次数二，因为 $\bigwedge^3P$ 与 $P$ 非退化配对，二次部分为零。再读三次部分也必为零。所以 $Y$ 在 $\bigwedge^2P\otimes D$ 上的投影是单射，记其像为 $Y_1$。

任取 $D$ 的有序基 $d_1,\ldots,d_m$，按顺序看每个系数。令 $R_i\le\bigwedge^2P$ 为在前 $i-1$ 个系数均为零的条件下，第 $i$ 个系数的所有可能值。消元给出 $\sum_i\dim R_i=3m$。当 $i<j$，在对应两行乘积中读 $D$ 部分为 $d_i\wedge d_j$ 的系数，有 $R_i\wedge R_j=0$。因为另一种取法在第二行须用 $d_i$，它已是零。$\bigwedge^2P$ 是六维非退化配对空间，故每对维数之和至多 6。相加恰取等，又因 $m\ge3$，所有 $R_i$ 恰为三维且两两互为正交补。因此它们都是同一个 $R=R^\perp$。

每个 $d_i$ 上不附加前面为零条件的系数空间也恰为 $R$。它包含 $R_i$，而把该坐标放到第一位，再用刚才的维数论证，知其维数只有三。于是

$$
Y_1=R\otimes D .                      \tag{9}
$$

### 5.2　把第一层的公共因子提升成真正的二次向量

对 $A\in R,\ z\in D$，有唯一的行

$$
y_{A,z}=A\wedge z+u_z+v_z\in Y,\qquad
            u_z\in P\wedge\bigwedge^2D,\quad v_z\in\bigwedge^3D .
$$

这里暂固定 $A$。由 $x_h\wedge y_{A,z}=0$ 的 $D$ 次数二的部分，

$$
h\wedge u_z=-\alpha_1(h)\wedge A\wedge z .
$$

用 $\bigwedge^3P$ 与 $P$ 的非退化配对，在 $P\wedge D$ 中取唯一的 $\delta_A$ 使得对所有 $h$ 有 $h\wedge\delta_A=-\alpha_1(h)\wedge A$。故 $u_z=\delta_A\wedge z$。读 $D$ 次数三的部分得

$$
h\wedge v_z=-(\alpha_1(h)\wedge\delta_A+
                                             \alpha_2(h)\wedge A)\wedge z .
$$

固定任一非零 $h$，在 $\bigwedge^3P$ 因子上用取 $h$ 值为 1 的线性泛函，得一个与 $z$ 无关的 $\eta_A\in\bigwedge^2D$，使 $v_z=\eta_A\wedge z$。所以

$$
T_A=A+\delta_A+\eta_A,\qquad
                 y_{A,z}=T_A\wedge z\quad(z\in D).                  \tag{10}
$$

令 $C_D=\{T\in\bigwedge^2V:T\wedge D\subseteq L\}$。刚才已经给出三维的 $T_A$。另一方面，对每个 $T\in C_D$，由 (9) 知其 $\bigwedge^2P$ 分量在 $R$ 内。若此分量为零，所有 $T\wedge z$ 只有 $D$ 次数至少二的项，因而为零。$m\ge3$ 迫使 $T=0$，因为一个二次单项不可能含 $D$ 的全部基坐标。故 $C_D$ 恰为这三维，投影同构到 $R$。

### 5.3　只差一个方向时不会丢掉提升，包含七维端点

任取 $p\in P$ 非零，写 $D=W\oplus K z$，改用

$$
D_t=W+K(z+t p).
$$

除有限多个 $t$ 外，投影到 $V/D_t$ 的三次幂仍满秩。确实，对固定的四个提升，代入 $z\mapsto-t p,\ W\mapsto0$ 后的行列式在 $t=0$ 非零。由前两小节，$\dim C_{D_t}=3$。

对 $T'\in C_{D_t}$，仍按原 $D$ 的分次投影。因 $T'\wedge W\subseteq L$，投影到 $\bigwedge^2P$ 的分量仍在 $R$ 中。如果此分量为零，则 $T'\wedge W=0$。当 $\dim W\ge3$，这迫使 $T'=0$。当 $\dim W=2$，它迫使 $T'$ 为 $W$ 的顶外积 $\omega$ 的倍数。但 $\omega\wedge(z+t p)$ 非零，且只有 $D$ 次数至少二的项，不可能属于 $L$。所以在两种情形下，$C_{D_t}$ 到原来的 $R$ 均为同构。

固定 $A\in R$，取 $T'\in C_{D_t}$ 与 $T_A$ 具有同一投影。它们的差乘 $W$ 均为零，因为所得向量在 $L$ 中且 $D$ 次数至少二。当 $m\ge4$，直接有 $T'=T_A$。取 $t\ne0$，由 $T_A\wedge z$ 和 $T'\wedge(z+t p)$ 在 $L$ 中，得到 $T_A\wedge p\in L$。

当 $m=3$，有 $T'=T_A+c_t\omega$。在 $\bigwedge^3V/L$ 中用方括号记余类。对每个可用的 $t\ne0$，

$$
t[T_A\wedge p]=-c_t\bigl([\omega\wedge z]+t[\omega\wedge p]\bigr).
$$

右边括号里的两项系数向量线性无关。它们的 $D$ 次数为 3 和 2，非零线性组合不在 $L$ 中。取两个不同的非零可用值，右边所处的两条直线交为零，故仍有 $T_A\wedge p\in L$。

综上 $C_D\wedge V\subseteq L$，从而 $\dim C_2(L)\ge3$。这是原域上矩阵的秩条件，在扩域中成立便在原域成立。结合第 2 节即证完整分类。$\square$

## 6　适用边界

* 第 3 节的逐坐标操作与加入二维覆盖的倍数，和[既有慢移位证明](https://arxiv.org/pdf/2406.17857#page=13)有共同之处。该工作已经解决外幂两行的数值上界。这里用到的集合等号分类也已有证明。本文具体要检验的是从坐标终点回推 $C_2$，以及两种外幂模型穷尽等号。
* 第 4 节只在 $k\ge4$ 使用。第 5 节恰需 $m\ge3$，没有把 $n=6,k=3$ 放进该论证。四维投影加上给定维数和自消去，已足以推进第 5 节，无须另外假定全族来自可分解外积。
* 在多行匹配中，只要每一步可提取一个一次共同消去向量，就能转到少一个维数的商空间。数学上用本篇替换旧的两行门槛，便得到[多行取等分类](PARTITION-CUT-EXTERIOR-MATCHING.md)在任意域上的改进范围。没有从两行证明直接推出所有多行参数。
