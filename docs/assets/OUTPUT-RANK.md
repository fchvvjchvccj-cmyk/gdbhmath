# 多个耦合输出，低维检验能保证到什么程度

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-o)　·　[C123　测量设计与统一恢复](../five-research/C.md#c123)

[两档维数的比较](DIMENSION-RATIO.md) · [单输出的有限维锐界](BALL-TESTS.md) · [固定空间之间的迁移](SPACE-TRANSFER.md)

假设一项恢复任务在每个至多 $d$ 维的实赋范空间中都能把误差控制到一。允许最终空间的维数任意大，统一保证最多会变成多少？关键参数是需要同时确定的输出向量数，或者更精确地说，输出系数矩阵的秩。

| 有效输出数上限 $p$ | 只测标量时的最坏比值 | 对所有有限 $d$ 取极限后的最坏比值 |
| --- | --- | --- |
| 1 | $2$ | $2$ |
| 2 | $7/3$ | $7/3$ |
| 3 | $(3+\sqrt5)/2$ | $(3+\sqrt5)/2$ |
| 4 | $1+\Lambda_4$ | $1+\Omega_4$，严格大于 $2.8500840104$，至多 $1.4+0.6\sqrt6$ |
| 至少 5 | $1+\Lambda_p$ | $3$ |

前三行对**每个有限的测试维数**都等于表中同一个值。其余行的极限先固定 $p$，对每个 $d$ 重新取所有任务和目标维数的上确界，再令 $d$ 趋于无穷。对一项固定有限任务并无限提高测试维数，不能这样解读这张表。$\Lambda_p$ 是经典最大投影常数，$\Omega_p$ 由第 3 节的两个有界矩阵给出。四个输出的两列均未在此算出数值闭式。

**有限例子。** 只需两个输出。对任意 $d\ge1$ 和整数 $N\ge6d+1$，有一道全观测整数题，所有至多 $d$ 维空间的最坏最优倍数为一，而在 $3N-2$ 维就精确达到

$$
\frac73-\frac4{3N}.                           \tag{1}
$$

它也是这道题对所有维数的最优倍数。$d=1,N=9$ 时得到 $59/27$。$d=10,N=61$ 时得到 $141/61$。下文给出具体题目、一个达到高维保证的线性规则，以及任何非线性算法都必须付出的下界。

## 1　量词和局部冲突

沿用[空间迁移模型](SPACE-TRANSFER.md)。给有限组实矩阵。空间 $E$ 上，规则只收到 $D_g x$，应对所有模型 $g$、所有 $x\in E^{n_g}$ 及未知尺度 $\varepsilon\ge0$ 满足

$$
\|(A_gx)_j\|\le c_{gj}\varepsilon\ (\forall j)
 \ \Longrightarrow\
 \|(B_gx-C_g f(D_gx))_i\|\le L t_{gi}\varepsilon\ (\forall i),
 \qquad c_{gj}\ge0,\quad t_{gi}>0 .
$$

各规则可不同，允许任意非线性。把所有 $C_g$ 沿行叠起来，秩至多 $p$。删去冗余输出方向不改变值。写 $L_E$ 为该空间上的最优倍数，$L_{\le d}=\sup_{\dim E\le d}L_E$，$L_*=\sup_{\dim E<\infty}L_E$，定义

$$
K_p(d)=\sup_{\mathcal P:\ 0<L_{\le d}<\infty}
                             L_*(\mathcal P)/L_{\le d}(\mathcal P).
$$

所有空间都取有限维实赋范空间。$K_p(d)$ 随 $d$ 不增。下述上界是直接乘法不等式，也覆盖 $L_{\le d}=0$。

固定一个读数和有限批相容解释的有限批目标行。令要求的倍数略高于 $L_{\le d}$，把每行的容许误差再增加同一个正数，然后分别除以各自的容许误差。要找一个 $u$ 同时满足

$$
\|z_i-C_i u\|\le 1,\qquad 1\le i\le h,                 \tag{2}
$$

$C_i$ 为归一化后的行。把这些行的实际秩记为 $r\le p$，可用 $r$ 个输出。

**局部检验。** 对任一行集 $J$，若 $|J|-\operatorname{rank}(C_J)\le d$，则 (2) 在 $J$ 上可解。否则，单位球直积平移后与输出线性像严格分离。存在泛函 $\phi_i$ 满足

$$
\sum_{i\in J} C_{ia}\phi_i=0\quad(\forall a),\qquad
       \sum_{i\in J}\phi_i(z_i)>\sum_{i\in J}\|\phi_i\| .
$$

其线性包维数至多 $|J|-\operatorname{rank}(C_J)$。商去泛函核的交，仍保留所有先验、相同读数与严格分离，低维保证矛盾。若没有输出方向，逐行用一个泛函即可。

以下各上界若对每一有限批都成立，先把增加的正数降到零，再用有限交性质。取一组独立行，它们已把有关输出在公共核的商空间中限制在有界闭集内。有限维紧性保证所有解释都能同时满足。各读数分别选解即可。

## 2　标量检验的精确代价

对 $F\subset\ell_\infty^h$ 定义 $\lambda(F)=\min\{\|P\|_{\infty\to\infty}\mid P^2=P,\ \operatorname{im}P=F\}$。写 $\Lambda_p$ 为所有 $h$、所有维数至多 $p$ 的 $F$ 的上确界。直和额外的最大范数坐标可以补足维数。这与经典最大绝对投影常数相同，见 [Basso 的投影常数论文](https://arxiv.org/pdf/1901.07866#page=2) 及 [Deręgowska 与 Lewandowska 的定理 2.2–2.4](https://arxiv.org/pdf/2206.09454#page=7)。

**定理一。** 对每个 $p\ge1$，

$$
\boxed{K_p(1)=1+\Lambda_p.}                         \tag{3}
$$

只取单模型全观测整数题也得到同一上确界。

令 $F=\operatorname{im}C$。对任意单位泛函 $\phi$，标量版本在全部行上有解，所以标量向量 $(\phi(z_i))$ 到 $F$ 的最大范数距离至多一。取输出使 $Cu=Pz$，其中矩阵作用在行上。残差是 $(I-P)z$。逐个泛函计算，得到更精细的上界

$$
\|I-P\|_{\infty\to\infty}\le1+\|P\| .
$$

取最优投影即得 (3) 的上界。

**反向构造。** 给 $C$ 的每一行重复 $N$ 次，得到 $\widetilde C$。记
$Y=\ker\widetilde C^\top\subset\ell_1^{hN}$。读入 $hN$ 个向量 $x_i$，目标是让 $x_i-(\widetilde C u)_i$ 同时小。先验要求

$$
\Big\|\sum_i a_i x_i\Big\|\le\varepsilon
                   \quad(a\in Y,\ \|a\|_1\le1).
$$

取该多面体的顶点即可。标量上这是到 $\operatorname{im}\widetilde C$ 的最大范数距离，最优倍数恰为一，取 $N>2$ 保证 $Y\ne0$。

在 $Y$ 中，任取到 $Y$ 的线性投影 $Q$，读入 $Qe_i$ 即满足尺度一的先验。任意输出都给一个到 $Y$ 的投影 $Q-U\widetilde C^\top$，这里 $U$ 以各输出为列。最大误差就是它的一范数算子范数。转置后得到 $I-L$，其中 $L$ 投影到 $\operatorname{im}\widetilde C$。在每组内部按所有排列平均，不增 $\|I-L\|$。平均后的 $L$ 必先取组均值，再对 $F$ 作某个投影 $P$，最后组内复制。第 $i$ 组的行绝对值和为

$$
\|P_{i,\cdot}\|_1+|1-P_{ii}/N|-|P_{ii}|/N
              \ \ge\ 1+(1-2/N)\|P_{i,\cdot}\|_1 .
$$

于是最坏比值至少为 $1+(1-2/N)\lambda(F)$。令 $N$ 增大。可用有理满列秩矩阵逼近 $C$，投影常数不会在极限向下丢失。确实，若有一列更小且一致有界的投影，取收敛子列即得原空间的更小投影。有理多面体顶点有理，逐行清分母得到整数题。

[Basso 的推论 1.3](https://arxiv.org/pdf/1901.07866#page=4)已研究固定余维的最大范数空间投影常数。上述恢复问题中的对偶见证是有限维一范数空间里的核，具体结论和重复行证明如上。下面转向比标量检验更强的假设。

## 3　不断提高测试维数时的精确极限

下面的矩阵范数 $|A|_{\max}$ 指**最大单个元素绝对值**，不取行和。对任意正整数 $m$，取 $m$ 阶矩阵 $M,W$，及非负对角矩阵 $D=\operatorname{diag}(w_i)$，$\sum_i w_i=1$。定义

$$
\Omega_p=\sup \operatorname{tr}(DM),\quad
 \operatorname{rank} M\le p,\quad WDM=0,\qquad
                 |W|_{\max}\le1,\quad|W-M|_{\max}\le1 .                   \tag{4}
$$

即允许所有有限阶数。矩阵的零权下标可以连同行列一起删掉。等价地写 $M=CA$，其中 $C$ 满列秩、列数至多 $p$，要求 $WDC=0$。取 $C$ 为 $M$ 的列空间基即可。每个对角项至多为二。取任意投影 $P$ 到 $C$ 的列空间，有

$$
\operatorname{tr}(DM)=\operatorname{tr}(DP(M-W))\le\|P\|_{\infty\to\infty},
$$

因为 $PM=M,\ WDP=0$。所以 $1\le\Omega_p\le\min(2,\Lambda_p)$，下界取单行 $M=1,W=0$。

**定理二。** 对任意 $0<\eta<1$，

$$
\begin{aligned}
  1+\Omega_p&\le K_p(d)\le1+\Lambda_p \quad(d\ge1),\\
  K_p(d)&\le1+\Omega_p/(1-\eta) \quad\big(d\ge(1+2/\eta)^p\big),\\
  \boxed{\lim_{d\to\infty} K_p(d)}&=\boxed{1+\Omega_p}.
 \end{aligned}                                                             \tag{5}
$$

低维保证的反例仍可取全观测整数题。第一行的左侧由第 4 节证明。这里先证第二行。

**少数行代表其他行。** 回到 (2)，取 $\operatorname{conv}\{\pm C_i\}$ 为行空间的单位球。若秩为零，逐行即可，以下设 $r\ge1$。在实际行中选极大的一批两两距离大于 $\eta$ 的行，记下标为 $I$。由半径 $\eta/2$ 的不交小球体积比较，$|I|\le(1+2/\eta)^r$。其对称凸包包含 $(1-\eta)$ 倍单位球。事实上每个单位对偶方向都在原来某个带符号行上取一，相邻代表使它至少取到 $1-\eta$。因此

$$
C_i=\sum_{k\in I}\alpha_{ik}C_k,\qquad
                  \sum_{k\in I}|\alpha_{ik}|\le \frac1{1-\eta}.
$$

$I$ 张满全部方向，故 $I$ 与每个 $I\cup\{j\}$ 的行数减秩至多 $|I|\le d$。由局部检验，存在 $u^0$ 满足 $I$，对每个 $j$ 存在 $u^j$ 满足 $I\cup\{j\}$。

**把全局障碍变成 (4)。** 令 $L$ 为全部行的最小最大残差。若 $L>0$，由有限维范数对偶，存在单位泛函 $\phi_j$ 和概率权 $w_j$，使

$$
\sum_j w_j C_{ja}\phi_j=0\quad(\forall a),\qquad
   \sum_j w_j\phi_j(z_j)=L .
$$

把最大范数直积商去输出线性像，取这个商中目标向量的单位支撑泛函即可。零权处可任选单位泛函。写 $\bar z_i=\sum_{k\in I}\alpha_{ik} z_k$，定义

$$
W_{ij}=(1-\eta)\phi_j(\bar z_i-C_i u^0),\qquad
 M_{ij}=(1-\eta)\phi_j(C_i(u^j-u^0)).
$$

按列看 $M$ 的列均在 $C$ 的列空间中。按行看，消去泛函的等式给 $WDC=0$。两次代表行上的可行性给 $|W|_{\max}, |W-M|_{\max}\le1$。于是

$$
(1-\eta)L
   \le (1-\eta)+\sum_j w_j M_{jj}
   \le (1-\eta)+\Omega_p ,
$$

其中 $u^0$ 的总贡献为零。上界得证。如果归一化行本来就能由 $d+r-1$ 个代表按绝对系数和至多一精确表示，可以直接取 $\eta=0$，得到 $1+\Omega_p$。

**给定精度时，矩阵阶数有先验上限。** 令 $\Omega_{p,H}$ 把 (4) 限于至多 $H$ 阶。则

$$
(1-\eta)\Omega_p\le\Omega_{p,H}\le\Omega_p,\qquad
                H=1+p\lfloor(1+2/\eta)^p\rfloor .                          \tag{6}
$$

对 (4) 的一份表，照前法从 $C$ 选 $I$ 及 $\alpha$。把 $W$ 的第 $i$ 行换为 $(1-\eta)\sum_{k\in I}\alpha_{ik}W_{k,\cdot}$，把 $M$ 同乘 $1-\eta$。两项绝对值上界仍成立。重选概率权 $v_j$，要求

$$
\sum_j v_j W_{I,j} C_j=0
$$

并最大化 $\sum_j v_j M_{jj}$，这里用替换之前的 $W,M$，$W_{I,j} C_j$ 为列乘行。原权可行。取基本最优解，支撑至多 $1+r|I|$。在替换后的表中只保留这些下标的行列，仍有消去条件，目标至少为原来的 $1-\eta$ 倍。这给 (6)。每个有限阶问题均是紧集上的多项式最优化，秩可用子式表示。(6) 提供理论逼近程序，阶数上界很大。本文没有用一般消元程序算出四维精确值。

## 4　从两个小矩阵生成整类困难题

取 (4) 中一张表，$w_i>0,\ M=CA,\ WDC=0$，$C$ 有 $r$ 个独立列。固定任意 $d\ge1$，令 $b=rd+1,\ N>b$。将每行重复 $N$ 次，下标为 $(i,t)$，其中 $1\le i\le m,\ 1\le t\le N$。令 $a_i=1+M_{ii}-W_{ii}\in[0,2]$。

对读入的全部 $mN$ 个向量 $x_{js}$，设目标行系数表为

$$
Z_{it,js}=W_{ij}+a_i\mathbf1_{i=j}(\mathbf1_{t=s}-1/N).
$$

希望找出 $r$ 个向量组成的输出 $u$，使每行 $(Zx)_{it}-C_i u$ 同时小。对每个 $b$ 元编号集 $K\subset[ N ]$，定义一个可能的线性输出

$$
u_K(x)=\sum_{j,s} A_{\cdot j}\,g_K(s)x_{js},\qquad
 g_K(s)=\begin{cases}1&s\in K,\\ -b/(N-b)&s\notin K.\end{cases}
$$

先验恰由以下行组成

$$
\|(Zx)_{it}-C_i u_K(x)\|\le\varepsilon
              \quad(\forall K,\ i,\ t\in K).                              \tag{7}
$$

它们全是给定读数的线性组合，无须知道最后将选哪一个输出。

**低维上界。** 在至多 $d$ 维空间，未知输出总共至多 $rd$ 个实坐标。任取至多 $rd+1$ 个目标行，把它们出现的重复编号补足成一个 $K$。同一个 $u_K(x)$ 满足这些行。赫利定理保证有一个输出满足全部目标，故 $L_{\le d}\le1$。此处各组共用一张编号表。

**高维下界。** 用最大坐标范数取子空间

$$
E=\Big\{v\in\mathbb R^{mN}\ \Big|\
                \sum_{j,s}w_j C_{ja}v_{js}=0\quad(\forall a)\Big\},
              \qquad\dim E=mN-r .                                         \tag{8}
$$

取从整个坐标空间到 $E$ 的任意代数投影，读入各坐标单位向量在此投影下的像。$Z$ 各行都在 $E$ 中，且 $u_K$ 的各系数行也在 $E$ 中，因为 $\sum_sg_K(s)=0$。实际目标和局部输出恰好是各自的系数行。若 $t\in K$，沿坐标 $(j,s)$ 检查 (7)，则

- $s\in K$ 时，由 $|W-M|_{\max}\le1$，除对角坐标外绝对值至多 $1+2/N$。对角坐标为 $1-a_i/N$。
- $s\notin K$ 时，由 $|W|_{\max}\le1,\ |M|_{\max}\le2$，绝对值至多 $1+2/N+2b/(N-b)$。

因而可取 $\varepsilon=1+2/N+2b/(N-b)$。另一方面，无论怎样选 $u\in E^r$，各行对角坐标用 $w_i/N$ 加权求和时，$C_i u$ 的贡献由 (8) 完全抵消。最坏误差至少为

$$
1+\operatorname{tr}(DM)-\frac{\sum_i w_i a_i}{N}.
$$

固定 $d$，令 $N$ 任意增大，得到 (5) 的下界。对实系数，可先对 $C,A,w$ 作有理逼近，保持满秩和正权。对逼近的 $D'C'$ 取有理正交投影 $Q$ 到其列空间，以接近 $W$ 的有理矩阵右乘 $I-Q$，仍逼近 $W$ 且精确消去 $D'C'$。若两项最大元素绝对值略超一，将新 $W,M$ 同乘一个接近一的有理缩小系数。最后逐行清分母，故整数题同样逼近所需上确界。

## 5　具体常数和有限维取等

经典结果给出

$$
\Lambda_1=1,\quad\Lambda_2=4/3,\quad\Lambda_3=(1+\sqrt5)/2,\qquad
 \Lambda_4\le(2+3\sqrt6)/5 .
$$

前两项可参照 [Chalmers 与 Lewicki 的实平面证明](https://www.impan.pl/shop/publication/transaction/download/product/89813#page=1)。三维数值和四维上界用 [Deręgowska 与 Lewandowska 定理 2.3、2.4](https://arxiv.org/pdf/2206.09454#page=7)。这些文献处理投影常数。以下把具体矩阵代入 (4)–(8)，说明相应的**低维测试**代价。

**两维、三维和五维的矩阵。** 用下面的实对称矩阵 $S$，对角均为一，非对角均为正负一，$J$ 为全一矩阵。

- $r=2$，$m=3$。取 $S=2I-J,\ P=I-J/3$。
- $r=3$，$m=6$。用五个模五的剩余类与一个额外编号。额外编号与其余各点之间取正一，五个剩余类之间差为 $\pm1$ 取正一，其余取负一。写 $H=S-I$，有 $H^2=5I$。取 $P=(I+H/\sqrt5)/2$。
- $r=5$，$m=10$。用五个元素的十个二元子集作为编号。不交取负一，相交取正一。$H=S-I$ 满足 $H^2=9I$，取 $P=(I+H/3)/2$。

两个平方恒等式直接对行作内积即可。三例 $P$ 均是秩 $r$ 的正交投影。取 $D=I/m$，

$$
M=PS,\qquad W=M-S .
$$

$P$ 与 $S$ 交换，$WM=0$，$|W|_{\max}\le1$，$|W-M|_{\max}=1$。各自 $M$ 的对角常数，也即 $P$ 的行绝对值和，为

$$
\lambda=\frac43,\qquad \frac{1+\sqrt5}{2},\qquad 2 .
$$

结合 (4) 上界，得到 $\Omega_2=4/3,\ \Omega_3=(1+\sqrt5)/2$。$\Omega_p$ 随 $p$ 不减且至多二，故所有 $p\ge5$ 均为二。$p=1$ 显然为一。表首、次、第三行的两个端点一致，由单调性得到所有有限 $d$ 的答案。五输出构造也给所有 $p\ge5$ 的下界三，但未断言这些 $p$ 在任一有限 $d$ 都恰为三。

**有限维的进一步修正。** 以下令 $r=2$ 或 $3$。用 $P$ 的列空间基作 $C$，把第 4 节的目标行和输出系数改为

$$
\begin{gathered}
    Z_{it,js}=B_{ij}+2\mathbf1_{(i,t)=(j,s)},\qquad
    B=W-\frac2N P,\qquad M'=M-\frac2N P,\\
                          CA'=M'.
 \end{gathered}
$$

用 $A'$ 构造局部输出和先验 (7)。$Z$ 行仍在 (8) 中，因为 $(B+2I/N)C=0$。若 $t\in K$ 且 $s\in K$，误差的坐标是 $-S_{ij}+2\mathbf1_{(i,t)=(j,s)}$，绝对值为一。若 $s\notin K$，误差坐标为 $(M'/(1-b/N)-S)_{ij}$。$M'$ 是 $P$ 的正倍数，逐项与 $S$ 同号，最大元素绝对值在对角上为 $\lambda-2r/(mN)$。故只要

$$
(2-\lambda)N\ge 2b-2r/m ,                                \tag{9}
$$

高维见证的实际先验尺度就是一。对角下界为 $1+\lambda-2r/(mN)$。

另一方面，按重复编号求均值、应用 $P$、再复制的投影在第 2 节给出 $I-L$ 的范数正是 $1+\lambda-2r/(mN)$。因此

$$
L_{\le1}=L_{\le d}=1,\qquad
           L_*=L_E=1+\lambda-2r/(mN).
$$

这是取到最优值的显式线性规则，且不受允许任意非线性输出的影响。$r=2$ 时 (9) 就是 $N\ge6d+1$，得到 (1)。三输出的精确式使用实数 $\sqrt5$。程序给它的有理逼近，并分别报告可核对的上下界。

## 6　四个输出的有理下界

四输出的界由一张 11 行有理表给出。已有关于四维、11 个方向及数值约 $1.85008$ 的讨论见 [Deręgowska 与 Lewandowska 的第 13 页](https://arxiv.org/pdf/2608.08695#page=13)。该数值涉及经典投影常数。本节独立给出满足 (4) 的有理证书，不使用该数值的最优性假设。

在程序中，`FOUR_COLUMNS` 的整数除以 $10^{12}$ 得 $C$，`FOUR_SIGNS` 表示符号矩阵 $S$，`seed(4)` 中的整数权重除以其总和。令

$$
P=C(C^\top DC)^{-1} C^\top D,\qquad
 M_0=PS,\qquad W_0=-(I-P)S(I-P)^\top .
$$

$P^\top DC=DC$，故 $W_0 DC=0$。这里左右两个投影须区分转置。最后令

$$
b_0=\max(1,|W_0|_{\max},|M_0-W_0|_{\max}),\qquad
                  (M,W)=(M_0,W_0)/b_0 .
$$

逐项有理运算得

$$
1.8500840104<\operatorname{tr}(DM)<1.8500840105 .
$$

于是 $1+\Omega_4>2.8500840104$。右侧小数只界定这张表的数值。由经典投影常数估计仍只得到 $1+\Omega_4\le1+ \Lambda_4\le1.4+0.6\sqrt6$。

## 7　由一张小表核对任意多次重复

程序使用一份通用的有限证书。给 $C,D,B,A'$ 并令 $M'=CA'$，检查 $(B+2I/N)DC=0$。如第 5 节用 $Z=B\otimes J_N+2I_{mN}$，用 $A'$ 构造 (7)。令

$$
\ell=\max\left(|B-M'|_{\max},\,|B-M'+2I|_{\max},
                   \,\left|B+\frac b{N-b}M'\right|_{\max}\right),
 \qquad H_0=2+\operatorname{tr}(DB).
$$

逐项考虑是否选中和是否对角即得高维见证尺度至多 $\ell$，误差至少 $H_0$。程序将 (7) 的先验宽度保持为一，故原题 $L_{\le d}\le1,\ L_*\ge H_0/\ell$。`tested_upper,full_lower` 分别为一和 $H_0/\ell$，`ratio_lower` 为其比。`witness_scale` 给见证的先验尺度上界 $\ell$，`witness_loss_lower` 给未归一化误差下界 $H_0$。`ratio_upper` 用投影 $P$ 在 (3) 的精细上界，`exact` 要求上、下比值严格相等。`asymptotic_lower` 另用 (4) 的小表给出对任意有限测试维数的最坏比值下界，不声称这一个有限实例已经达到极限。

```json
{"model":"output_rank","outputs":2,"dimension":1,"repeats":9}
```

`outputs` 是秩上限，超过五时沿用秩五下界，`dimension` 是测试维数，`repeats` 是 $N$。所有子入口用 `instance,answer` 接收原输入和结果。

- `verify_output_rank` 只作有理矩阵验证。`output_rank_instance` 展开成 `universal_lift` 能读的全观测整数题。读数依次按组、重复编号排列。另给 `picked` 时只输出指定 $b$ 个重复编号的局部先验，会标 `partial=true`，不可当成完整题目。
- `output_rank_witness` 给实际读数和 (8) 的内在坐标范数。`output_rank_read` 另给 `observed,normals`，计算原始 (7) 的尺度、最小误差和最佳输出，并给出投影规则的输出、实测误差。实际空间的维数可以高于测试维数。示例的见证在 25 维，实际尺度一，最小误差和投影规则误差同为 $59/27$。
- 不必穷举 (7) 的全部 $K$ 就能计算实际尺度。固定一行 $(i,t)$ 和一个带符号的单位范数方向 $\phi$，先算 $s_v=\sum_j M'_{ij}\phi(x_{jv})$。最坏的 $K$ 一定可以取 $t$ 加上其余 $b-1$ 个最小分数。每个 $i,\phi$ 排序一次就够。显式题目本身仍有 $mb\binom Nb$ 条先验。展开、实际误差规划和见证输出默认以三百万个主要表项为上限，`limit` 可调。
