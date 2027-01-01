# 一个格点命中以后，还要检验哪一个圆周区间

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-c)　·　[曲线等和、局部幂和与多线性映射](../contents/2027-01-01.md#area-2)

2027-01-01 · [结论和概率公式](CURVE-ODD-MARKS.md) · [联合分布](CURVE-AFFINE-MARKS.md)

## 1　输入与结论

沿用[奇数项的基本设定](CURVE-ODD.md)，$\theta>5/2$ 无理，$s=2l+1$ 满足其中的项数条件，$\rho=\epsilon=X^{-1/12}$，$N=\epsilon L=\epsilon^{-2}$，$B=L^2=N^3$，$X=B^2$。下文 $v=t/\epsilon$、$x=\xi/\epsilon<0$ 在有界范围内，研究坐标和 $J=M-1$、$W=T-K=1+\epsilon x$ 的分支。记

$$
D=2C,\quad Z_0=lD,\quad q=4l-1,\quad
 \Delta=12c/q,\quad \beta=3l^2D^2=l\Delta,\quad
 A_3=\frac{(2l+1)(l+1)}{2l^2}.
$$

本篇 $D$ 是固定常数。仍有 $a_0=1+1/(2l)$、$m=l(l-1)$、$\gamma=(\theta-2)/3$、$b=3\gamma c$、$\lambda=bc$、$\Lambda=\lambda+2ba_0 Z_0/L$、$\omega=sX-J=1-\epsilon^4 v$。

候选由符号 $\sigma=\pm1$、中间整数 $n\equiv J-K\bmod2$ 和原始平方和整数 $r\equiv J\bmod2$ 决定。在[平移格篇式 (6)](CURVE-ODD-LATTICE.md)的两份格子上，点为 $(y/2,p/2)$，其中

$$
z=Z_0+\epsilon y=\sigma(n-X)/L,\quad
 V_0=b(2cW+a_0 Z_0^2)+\lambda t Z_0,\quad
 p=\epsilon^{-2}\big[\sigma\{G+\Lambda(n-X)-(r-J)\}-V_0\big].           \tag{1}
$$

特别注意 $r-J$ 前的负号。只需保留有界 $y,p$，这是基本设定 (3)、(4) 的必要条件。在这些点上定义

$$
\begin{aligned}
 U_*&=A+cv/2,\qquad H=\frac{4l-1}{3l}(U_*-Cx/2),\\
 h&=U_*-\frac y{2l},\qquad
 u=\frac{-ba_0 y^2+\lambda v y-p}{2b},\qquad
 T_0=mD^2,\quad T_2=2cW-a_0 z^2,\\
 Q_1&=2cx-2a_0 Z_0 y,\quad Q_2=-a_0 y^2-u,\quad
 \mathcal T=T_2-\epsilon^2 u=T_0+\epsilon Q_1+\epsilon^2 Q_2,\\
 d'&=Q_1/(2mD),\qquad
 k=U_*+y/(2l)-d'=\frac{3l}{l-1}(H-h).
 \end{aligned}                                                        \tag{2}
$$

仍需 $0\le h\le H,\ 0\le u\le m h^2$。对这样的极限点，令

$$
\begin{aligned}
 \mathcal I(y,p)=\left\{\sum_{i=1}^{l-1}(Z_i^3+3l d' Z_i^2)
                      -\sum_{i=1}^l Y_i^3:\right.&\
 \sum_i Z_i=0,\quad Z_i\le k,\\[-2pt]
 &\left.\sum_i Y_i=0,\quad \sum_i Y_i^2=u,\quad Y_i\le h\right\}.
 \end{aligned}                                                          \tag{3}
$$

这是一个闭区间。$Z$ 域凸且紧，$Y$ 域在排序后连通，见[偶数项的球面论证](CURVE-THIRD-ARITHMETIC.md)。在严格的 $h,u$ 范围，区间有正长度，开区间中每个数均可用两组各自严格排序、严格小于上界的表取得。对 $Y$ 的三次函数，若严格点有驻点，乘子法将迫使其各坐标满足同一个首项非零的二次方程。对 $Z$ 同理。结合严格部分的连通和稠密就得到开区间断言。坐标碰到边界时仍使用闭区间。

**候选判据。** 下文给出一个显式的仿射读数 $F_\sigma$，两支有相同的线性部分，以及一个不随尺度变化的多项式 $\mathcal D$。取任意参数、候选点及读数有极限的序列。若有解，其候选必须满足闭条件，且

$$
0\in\lim F_\sigma(y/2,p/2)
       + \big(\mathcal D(y,p)+\mathcal I(y,p)\big)/\Delta
             \pmod 1 .                                                \tag{4}
$$

右边区间和多项式用极限参数。反过来若 $0<h<H,\ 0<u<m h^2$，并且以开区间代入 (4) 仍能命中，则这些候选最终全部可实现。以下各处的余项对紧范围内的参数一致。边界不作充分性断言。

## 2　保留原始一二矩，把孤立的一项单列

两组原始和及均值、总中心平方和为

$$
N_\pm=(J-n\pm K)/2,\quad X_\pm=N_\pm/l=X+e\pm H_0,\quad
 e=-\frac{\omega+n-X}{2l},\quad H_0=\frac K{2l}=cB\sqrt\omega-\frac W{2l},
 \qquad S_2=r-n^2-lX_+^2-lX_-^2.
$$

令 $P$ 是 $\sigma$ 组的中心平方和，$S_2-P$ 为另一组的。两组均用向外为正的偏移。前者称大组，后者称小组。恒等式 (1) 给出

$$
\begin{aligned}
 S_2/B&=T_2+\sigma\epsilon^3(\lambda-1/l)Z_0+O(\epsilon^4),\\
 \mathcal Q&=\sigma\{r-J-G-\lambda\omega(n-X)\}
           =-b(T_2-2\epsilon^2 u).
 \end{aligned}                                                        \tag{5}
$$

第一行只用把 $r$ 代回去，具体有

$$
S_2=B(2c\sqrt\omega W-a_0z^2)+\sigma L(\Lambda-\omega/l)z
        +(\lambda-\nu)\omega^2-(\omega^2+W^2)/(2l)-\sigma(V_0+\epsilon^2p).
$$

由[基本设定 (3)](CURVE-ODD.md)的相位精度，连同固定的 $r$，实际解满足

$$
P/B=\mathcal T+O(\epsilon^3),\qquad (S_2-P)/N^2=u+O(\epsilon).
$$

这里使用展开前的有符号实数差，$r$ 给出的整数不用再取模。亦可直接由下节展开保留到 $O(L)$ 得到。

大组的向外偏移上界为 $L(D+\epsilon(U_*+y/(2l)))+O(1)$，小组的为 $Nh+O(1)$。大组的平方和距极大值只有 $O(\epsilon B)$。把每点到上界的差记为非负亏量，平方和距最大值之差就是亏量两两乘积和的两倍。最大亏量为 $\gg L$，故其余总亏量为 $O(N)$。记孤立的一项向外偏移为 $a$，余下 $l-1$ 项减去它们自己的均值后，向外偏移写成 $NZ_i$，另一组的向外偏移写成 $NY_i$。于是

$$
a_* = -(l-1)\sqrt{P/m},\quad
 N^2\sum Z_i^2=P-la^2/(l-1),\quad
 a-a_*=O(\epsilon^{-1}),\quad
 \sum Z_i^2=2lD\epsilon(a-a_*)+o(1).                                 \tag{6}
$$

确实 $a<0$ 且 $|a|\asymp L$。小组、余下大组的上界取极限正是 (3) 中的 $h,k$。大组、小组所在的另一个盒端距其均值为 $\asymp B$，对有界 $Y,Z$ 不起限制。原始整数还要求

$$
P\in N_\sigma-lX_\sigma^2+2\mathbb Z,\qquad
 a\in-\sigma X_\sigma+\mathbb Z .                                     \tag{7}
$$

选定 $P,a$ 且满足 (7) 时，扣去单独的整数后，两群各自的原始二次和与对应一次和同奇偶。

## 3　展开到余差趋零，消掉变动的二次项

取

$$
\Phi=\frac{\sum n_i^\theta-R}{\theta\alpha X^{\theta-2}},
 \qquad \Xi=\frac{B\Phi}{\sigma\gamma}.
$$

由于 $\theta>5/2$，实际解有 $\Xi=o(1)$。定义

$$
\begin{aligned}
 f(a,P)&=a^3+(l-1)\mu^3+3\mu(P-la^2/(l-1)),\qquad \mu=-a/(l-1),\\
 f_0(mw^2)&=-m(l-2)w^3+\beta(l-1)w\qquad(w>0),\\
 I(Z,Y)&=\sum_i(Z_i^3+3l d' Z_i^2)-\sum_i Y_i^3 .
 \end{aligned}
$$

大组中心三次矩为 $f(a,P)+B\sum Z_i^3$。在 $a_*$ 处 $\partial_a f=3l^2P/m$，而
$f(a_*,P)/B-\beta a_*=L f_0(P/B)$。由 (6)，

$$
f(a,P)/B=\beta a+L f_0(P/B)+3l d'\sum_i Z_i^2+o(1).
$$

这里二次项的误差为 $O(L\epsilon^{-2}/B)=O(\epsilon)$。保留全局展开中三次和四次项，得到

$$
\begin{aligned}
 \Xi={}& B\mathcal Q/\gamma+3c(2P-S_2)+\beta a
     +3(H_0/B-c)(2P-S_2)\\
 &+ L\{A_3 z^3+f_0(P/B)\}+C_\sigma+I(Z,Y)+o(1),\\
 C_\sigma={}&\sigma\left[
  \frac{3c}l-\frac{3Z_0^2}{4l^2}
  -\frac{3}{2l}\big((\lambda-1/l)Z_0^2+T_0\big)
  +\frac{\theta-3}{4}\big(-4c^3+(3Z_0^2/l+6T_0)c^2\big)\right].
 \end{aligned}                                                        \tag{8}
$$

下面列出核对 (8) 的细节。令 $w=n-X$，$M_j^X=\sum(n_i-X)^j$。原始一二阶贡献为 $\sigma B(r-Q)/\gamma$，其中 $Q=2XJ-sX^2+\omega X/\alpha$。三四阶为 $\sigma M_3^X/B$ 和 $\sigma(\theta-3) M_4^X/(4B^3)$。五阶的两组首项相消，$M_5^X=O(B^4L)$，六阶及以后总贡献 $O(1/B)$。又

$$
\begin{aligned}
 M_3^X={}& w^3+2l(e^3+3eH_0^2)+3e S_2+3\sigma H_0(2P-S_2)
      +\sigma\{f(a,P)+B\sum Z_i^3-B\sum Y_i^3\},\\
 M_4^X={}& 2l H_0^4+(12l e^2+6 S_2)H_0^2+o(B^3).
 \end{aligned}
$$

$6l e H_0^2$ 和 $2l H_0^4$ 中的最高阶分别贡献
$-\sigma B\lambda\omega(\omega+w)/\gamma$ 和 $\sigma B\nu\omega^2/\gamma$，正好与一二阶合并成 $B\mathcal Q/\gamma$。余下正比于 $L$ 的三次项使用

$$
(1-1/(4l^2))z^3+3cWz/l-3zT_2/(2l)=A_3 z^3 .
$$

代入 (5) 就得到 $C_\sigma$。

设

$$
P_{3,\sigma}=\frac{\sigma}{2}(\lambda-1/l)Z_0-
            \frac{A_3 Z_0^3-m(l-2)D^3}{6c} .
$$

这里 $P_{3,\sigma}$ 表示 $P/B$ 的展开系数。由 (8) 除以 $L$、用 (5) 消最高阶，$\Xi=O(1)$ 必使

$$
P/B=\mathcal T+\epsilon^3 P_{3,\sigma}+o(\epsilon^3).                 \tag{9}
$$

特别地，$3(H_0/B-c)(2P-S_2)$ 可换为
$-3c\epsilon^{-2}v(T_2-2\epsilon^2u)/2-3T_0/(2l)+o(1)$。

令 $f_j=f_0^{(j)}(T_0)$，$1\le j\le3$。它们依次为

$$
f_1=3D,\qquad f_2=-\frac3{2lD},\qquad
 f_3=\frac{3(2l-1)}{4m^2D^3}.
$$

用 (9) 在 (8) 中展开，得到

$$
\Xi=3c(2P-S_2)+\beta a+C_\sigma'
   +\mathcal A_\epsilon(y,p)+\mathcal D(y,p)+I(Z,Y)+o(1),              \tag{10}
$$

其中 $C_\sigma'=C_\sigma+3D P_{3,\sigma}-3T_0/(2l)$，且

$$
\begin{aligned}
 \mathcal A_\epsilon={}&-3cT_0\epsilon^{-6}-3cQ_1\epsilon^{-5}
  +(\lambda v y-p)\epsilon^{-4}/\gamma+
       (A_3 Z_0^3+f_0(T_0))\epsilon^{-3}\\
 &+(3A_3 Z_0^2 y+3D Q_1-3cv T_0/2)\epsilon^{-2}\\
 &+(3A_3 Z_0 y^2+3D Q_2+f_2 Q_1^2/2-3cv Q_1/2)\epsilon^{-1},\\
 \mathcal D={}&A_3 y^3+f_2 Q_1 Q_2+f_3 Q_1^3/6+
              3cv(\lambda v y-p)/(2b).
 \end{aligned}                                                        \tag{11}
$$

最末的负幂系数看起来是二次式，但

$$
3A_3 Z_0-3Da_0/2+2f_2 a_0^2 Z_0^2=0.
$$

所以 $\mathcal A_\epsilon$ 对 $(y,p)$ **仿射**。$\mathcal D$ 是与 $\epsilon$ 无关的有限修正。

在 (7) 中令 $P$ 增加 2，或 $a$ 增加 1，(10) 前两项分别增加 $q\Delta$ 或 $l\Delta$，且 $(q,l)=1$。它们之和模 $\Delta$ 等于

$$
\mathcal R_\sigma=3c(2N_\sigma-r+n^2-\sigma K(J-n)/l)
                    -\beta\sigma N_\sigma/l .
$$

到这里即可定义用于 (4) 的读数

$$
\boxed{\quad
 F_\sigma(y/2,p/2)=
 (\mathcal R_\sigma+C_\sigma'+\mathcal A_\epsilon(y,p))/\Delta\bmod1.
 \quad}                                                              \tag{12}
$$

在一份格子上把 $n,r$ 分别改动 $2\sigma j,2\sigma i$，则点移动
$(j/N,N(\Lambda j-i))$，$\mathcal R_\sigma/\Delta$ 的变化模 1 为
$q(-j-i+Kj/l)/2$。可直接展开 $n^2$，两种符号只相差整数。故两份格子上的读数增量恰好共用一个字符。必要性也已由 (10) 证明。

## 4　严格命中后怎样把两个实数表换成整数

### 4.1　先使第一层误差趋零

按 (4) 选择严格 $Y,Z$。取 $a$ 为 (7) 中最接近

$$
-(l-1)L\sqrt{\mathcal T/m}+\frac{\sum Z_i^2}{2lD\epsilon}
$$

的值。把它再改动至多 $q$，用 $(q,l)=1$ 选好模 $q\Delta$ 的陪集。然后取 (7) 中的 $P$，使 (10) 等号右边除去 $o(1)$ 后趋于零。确实可取的离散值恰以 $\Delta$ 为步长，且 (4) 说到此格的距离趋零。

此时需排除循环使用 (9)。从刚写下的线性条件出发，由 (5)、(11) 前三项先解得 $P/B=\mathcal T+O(\epsilon^3)$。再取 $\epsilon^{-3}$ 项，利用 $a/L\to-(l-1)D$，恰好得到 (9)。于是 (6) 中 $a_*$ 与上式第一项只差 $O(1)$。实际所需两个方差除以 $N^2$ 后分别趋于 $\sum Z_i^2$ 和 $u$。(8)–(10) 均可正向使用。固定两群的一、二次和后，暂以 $N^j\sum Z_i^j,N^j\sum Y_i^j$ 作为各自向外的更高阶中心矩。也可先将两实表各乘一个趋于 1 的缩放量，以适配实际二阶和。只要归一化高阶矩保持原极限，(10) 给出 $\Xi=o(1)$。

### 4.2　$5/2<\theta<3$

将孤立点和 $n$ 保持为真实整数，对余下两群以自身均值展开至三次。两群的第三矩要求分别换回原始整数，其允许类均为一次和模 6，见[格条件 (10)](CURVE-LOCAL-LIMIT.md)。一群先选最近合格值，另一群的三次矩负责消掉残差。原 $\Phi=o(1/B)$，此处三次系数 $\asymp 1/X$，故只需改动 $o(B)=o(N^3)$，再取最近合格值。两项剩余误差分别为 $O(1/X)$ 和 $O(N^4/X^2)=o(1/X)$，对 $\theta<3$ 足够。两群的前三整数矩用[纯整数局部极限 (9)](CURVE-LOCAL-LIMIT.md)分别实现。在邻近整数处改写中心即可。实际归一化目标仍趋于严格表，在表外留小余量取固定区间，前三矩对坐标的导数满秩，实密度为正。格上正性由[二项式矩覆盖](CURVE-LOCAL-MOMENTS.md)保证。此时 $l-1>2Q_3$ 其中 $Q_3=6$，且 $l-1\ge W(3)=10$。

### 4.3　$\theta>3$，再处理一次模 6

此时 $1/X$ 的精度可能不够。保留上一层的抵消，仍可作

$$
(P,a)\longmapsto(P+2l j,a-q j),\qquad j\in\mathbb Z,\quad
 j=o(\epsilon^{-1}).                                                   \tag{13}
$$

这两项使 (10) 前两项的**和不变**，且不影响 $Y,Z$ 的极限。这一步给出第二个可旋转的相位。

令 $U_\pm=(X_\pm/X)^{\theta-2},\ V_\pm=\gamma(X_\pm/X)^{\theta-3}$，

$$
D_\sigma=\sigma\left(\frac{X(U_+-U_-)}{6V_{-\sigma}}-H_0\right),
 \qquad E_\sigma=\frac{V_+-V_-}{6V_{-\sigma}},
 \qquad H_*=(\theta-3)c^2 .
$$

则 $D_\sigma\to H_*$，$B E_\sigma\to(\theta-3)c/3$。对两群的**完整局部六次截断** $\Phi^{[6]}$，孤立项和 $n$ 仍精确保留。这里两群指余下大组 $l-1$ 项和全部小组 $l$ 项，分别以自身均值为中心。把三次及更高项暂取为上述实数目标。令 $M_3$ 为原始三次和，$Z$ 组的中心三次矩暂为 $B(\sum Z_i^3+o(1))$。有

$$
\frac{X\Phi^{[6]}}{6V_{-\sigma}}
  = C_{\rm fix}+\frac{M_3-J}{6}+D_\sigma(P-S_2/2)
       +E_\sigma\big(f(a,P)+B\sum Z_i^3\big)+o(1),                    \tag{14}
$$

$C_{\rm fix}$ 与 $P,a$ 的选择无关。

核对 (14) 可用[偶数项的消元式 (5)–(6)](CURVE-THIRD-ARITHMETIC.md)。记大组、小组围绕原均值的向外三次矩为 $P_{3,b},P_{3,s}$。直接展开有

$$
M_3=n^3+lX_+^3+lX_-^3+3(X+e)S_2+
       6\sigma H_0(P-S_2/2)+\sigma(P_{3,b}-P_{3,s}).
$$

在 $X_\pm$ 展开至四次消去 $P_{3,s}$，即得 (14)。大组四次中心矩除以 $X$ 趋于 $((l-1)^4+l-1)D^4$，小组的趋于零，故其极限并入 $C_{\rm fix}$。五次及更高项在这里为 $O(L^5/X^2)=o(1)$，两种中心的截断式之差也是 $o(1)$。以上只用有界正规化矩和矩的平移恒等式。若先对两群的三次矩取最近合格值，则 $M_3\equiv J\bmod 6$，近似仍然成立。

在 (13) 下每一个固定 $j$ 对 (14) 模 1 的改变量为

$$
\left(2lH_*-\frac{(\theta-3)c}3 q\beta\right)j+o(1)
             =-2lH_* j+o(1).
$$

用到 $f_a/B\to\beta$、$f_P=O(L)$。因为 $\theta$ 无理，$H_*=(\theta-3)/(l(\theta-1))$ 无理。可先按任意固定精度取有限个 $j$ 的倍数覆盖圆周，再按对角取法令精度趋零且 $j=o(\epsilon^{-1})$。这样就能让 (14) 距整数 $o(1)$，又由于第 4.1 节，其绝对值仍是 $o(B)$。

下面用实际六次截断来取整，避免将 (14) 的 $o(1)$ 当作最后余差。

1. 保持大群第三矩不动，给小群原始三次和加减 6 的倍数。这使 (14) 左侧精确改变对应整数，因为小群中心就是 $X_{-\sigma}$。可用 $o(B)$ 的改动使左侧本身为 $o(1)$。四至六次仍暂用两群围绕各自均值的正规化目标，不先取整。
2. 给两群原始三次和反向加减同一个 6 的倍数。一次步长的绝对值为

$$
\left|\frac{V(X_\sigma+\sigma\mu)-V(X_{-\sigma})}{V_{-\sigma}}\right|
       \asymp1/B,\qquad V(z)=\gamma(z/X)^{\theta-3}.
$$

所以只要 $o(B)$ 的改动，(14) 左侧即为 $O(1/B)$，也就是 $\Phi^{[6]}=O(1/(XB))$。两群前三矩的正规化极限都未改变。这一步用到 $\theta\ne3$。
3. 在第四、五阶，依次对两个中心矩取符合低阶格条件的最近值，步长为 $j!$。先给一个矩作同向调整，再给两边作等量反向调整。这两种步长对 $\Phi^{[6]}$ 分别为 $\asymp X^{2-j}$ 和 $\asymp X^{2-j}/B$，因为两中心差的绝对值 $\sim 2cB$ 且 $\theta$ 非整数。每次改动 $O(B)=o(N^j)$，得到 $O(X^{2-j}/B)$ 的余差。没有预先指定未处理的高阶矩所处的格类。
4. 若 $\theta>5$，对第六项取连续目标，消掉余下的 $O(X^{-3}/B)$。与可动尺度 $N^6/X^4$ 之比趋零。最后把第六项换成从六阶开始的完整泰勒余项，用[混合局部极限](CURVE-LOCAL-LIMIT.md)，两群分别取 $a_{\rm 长度}=1/6,\ r_{\rm 阶数}=6,\ T_{\rm 精度}=\theta$。中心若不是整数，移到最近的整数。前五个矩作精确平移，重新计算第六余项的目标。换中心只使正规化连续目标改变 $o(1)$。严格表在前六矩上满秩，固定开余量保证盒约束。$l-1>2M(1/6,T_{\rm 精度})\ge42$，且 $W(5)=41$，故有正主项。每群的真实误差可取 $<\tau/3$。

若 $3<\theta<5$，则在第 2 步之后按[基本设定第 3.1 节末表](CURVE-ODD.md)提前停止。第 2 步得到的 $\Phi^{[6]}=O(1/(XB))$ 保留了四至六阶的暂定目标。纯整数截止时把高阶目标连同真实余项一起估计即可。混合截止时把余下目标与相应阶首项合并，正规化目标的极限不变。两组固定的严格表保证正实密度。

这就完成了严格条件的充分性，包括整数三次矩所施加的限制。式 (4) 的剩余任务是求 (12) 在不同候选之间的联合分布，见[共享读数的四种速度](CURVE-AFFINE-MARKS.md)。
