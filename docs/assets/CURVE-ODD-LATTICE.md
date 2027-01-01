# 收缩的余数窗口，两个平移共享一个格子

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-c)　·　[曲线等和、局部幂和与多线性映射](../contents/2027-01-01.md#area-2)

2027-01-01 · [奇数项的端点式](CURVE-ODD.md) · [几何漏点与分母计数](CURVE-ODD-FREQUENCY.md) · [大参数尾部](CURVE-ODD-TAIL.md)

## 1　例外量中的另一项

沿用[频率定理](CURVE-ODD-FREQUENCY.md)的符号、充分变量数条件和逼近条件 $|\lambda-p/q|\gg q^{-\mu}$，$2\le\mu<9/4$。本篇取

$$
\boxed{\,13/6<\theta<5/2,\quad\theta\text{ 无理},\qquad
 Y=c\sqrt X+C X^{1/4}+A X^{1/6}\,}.
$$

$s=2l+1$，$A$ 固定。设 $\mathcal X$ 是平面上余体积为 1 的格子空间，$\mu_0$ 是其归一化 Haar 测度。令

$$
a_l=\frac{2l+1}{l-1},\quad
 \mathcal D_l=\{(u,v):0\le u\le1,\ -(a_l+1)u^2\le v\le -a_lu^2\},
 \qquad R_l=l b m D_0^3,\quad D_0=\frac{4l-1}{3l}.
$$

对 $\mathcal L\in\mathcal X$，记 $\pi_{\mathcal L}$ 为到 $\mathbb R^2/\mathcal L$ 的投影，绝对值为环面上归一化面积。定义

$$
P_l(z)=
 \begin{cases}
 1 & z\le0,\\
 \displaystyle\int_{\mathcal X}
   \left(1-\left|\pi_{\mathcal L}\big(\sqrt{R_l z^3}\,\mathcal D_l\big)\right|\right)^2
                  \,d\mu_0(\mathcal L)& z>0.
 \end{cases}                                                          \tag{1}
$$

**定理。** 对实目标的测度及整数目标的计数均有

$$
E(Z,A)=\left(\frac{\theta}{\theta-5/12}\mathcal G(A)+o(1)\right)
       Z(Z/s)^{-5/(12\theta)},                                         \tag{2}
$$

$$
\boxed{\quad
 \mathcal G(A)=\frac4{cC}\int_0^1\int_{A-A_f u^{2/3}}^\infty
 (z-A+A_f u^{2/3})P_l(z)\,dz\,du,\qquad A_f=\frac c{2D_s^{2/3}} .
 \quad}                                                               \tag{3}
$$

$\mathcal G(A)$ 对每个有限实数 $A$ 都严格为正。$z\le0$ 的部分恰好是[前篇](CURVE-ODD-FREQUENCY.md)的 $\mathcal F(A)$，余下的部分严格为正。两支相位共用一个格子，所以要对一次投影的漏点面积**先平方再平均**。把一次平均的结果平方会改变常数。

**对 $\theta>5/2$ 的下界。** 此时 (2) 的右边仍是下界。只需用平移格均未命中闭区域来排除和 $J$，并用[基本设定式 (2)](CURVE-ODD.md)中对和 $M$ 的必要条件。以下等分布证明只要求 $d>2/3$。因此即使 $A\ge A_f$，也得到严格正的下界常数，结合[频率定理](CURVE-ODD-FREQUENCY.md)即给出每个固定 $A$ 的同阶结论。[后续证明](CURVE-ODD-MARKS.md)补上了命中后的整数约束，并给出严格更大的渐近常数。

本篇的格子极限只需要单参数的测度分类。[Hubbard–Miller 命题 11](https://arxiv.org/pdf/0712.1300#page=20)给出所用结论。把间隙问题写成随机平移格点是否落入区域有先例，例如 [Elkies–McMullen 关于平方根间距的工作](https://legacy-www.math.harvard.edu/~ctm/papers/home/text/papers/sqrts/sqrts.pdf#page=24)。这里需要额外证明窄斜率区间里的格子分布、两个平移与相邻坐标和的联合分布，以及严格命中后整数幂和的可实现性。

## 2　可单独使用的移动斜率引理

设 $|\lambda-p/q|\gg q^{-\mu}$，$\mu\ge2$，$1-1/\mu<\gamma<1$。取 $P\to\infty$，$t$ 在固定紧区间上有连续密度，$n(t)>0$ 连续，

$$
N=P^\gamma n(t),\qquad \Lambda=\lambda+\psi(t)/P,\qquad
 \mathcal L_P(t)=
 \left\{\left(\frac jN,N(j\Lambda+k)\right): j,k\in\mathbb Z\right\},
                                                                        \tag{4}
$$

其中 $\psi$ 连续可微，导数与零保持距离。则 $(t,\mathcal L_P(t))$ 弱收敛到 $t$ 的原分布与 $\mu_0$ 的乘积。用网格作黎曼和也成立，若最大网格宽度为 $o(P^{1-2\gamma})$，权重按原密度给出。

**证明。** 写

$$
g(N,\Lambda)=
 \begin{pmatrix}1/N&0\\0&N\end{pmatrix}
 \begin{pmatrix}1&0\\\Lambda&1\end{pmatrix},\qquad
 u_h=\begin{pmatrix}1&0\\h&1\end{pmatrix}.
$$

先取任一固定的正长度子区间。极限测度在左乘所有 $u_h$ 下不变。确实，
$u_h g(N,\Lambda)=g(N,\Lambda+h/N^2)$。令 $s=\psi(t)$，密度仍连续，在细分的固定小段上将 $n(t)$ 冻结成常数 $n_0$。冻结只改变左侧的近恒等对角因子，对连续紧支撑检验函数及其固定平移的误差一致可小。此时平移就是将 $s$ 改 $hP^{1-2\gamma}/n_0^2=o(1)$，边界与权重误差均消失。最后把分割取得任意细。这也给出网格断言，因为一个格距对应的左乘矩阵趋于恒等矩阵。

下面同时排除质量逃逸和竖直周期轨道。固定 $B_0>0$ 和 $0<\eta<1$。若有非零格点位于 $[-\eta,\eta]\times[-B_0,B_0]$，则把对应的一对整数约到互素，得到

$$
1\le q\ll \eta P^\gamma,\qquad
 |\Lambda-p/q|\ll B_0/(q P^\gamma).
$$

$j=0$ 的非零格点在 $P$ 大时自动在外面。由逼近下界，$q\gg_{B_0} P^{1/\mu}$，因为
$q^{-\mu}\ll 1/P+1/(q P^\gamma)$ 且 $\gamma/(\mu-1)>1/\mu$。因此 $p/q$ 距 $\lambda$ 至多 $O(1/P)$。在 $Q\le q<2Q$ 至多有 $O(1+Q^2/P)$ 个这样的既约分数。每个分数对 $t$ 的占比为 $O_{B_0}(P^{1-\gamma}/Q)$。对二进区间求和，占比为

$$
\ll_{B_0} P^{1-\gamma-1/\mu}+\eta .                                   \tag{5}
$$

对网格只需先对连续分布证明，利用紧支撑检验函数的比较即可。

取 $B_0=1$，由 Mahler 紧性或以下直接描述得到紧性控制。若最短非零向量长度有正下界，取它为第一基向量，第二基向量沿第一向量的分量可缩到半个第一向量以内，垂直分量由行列式给出。最短长度又由面积 1 给出一致上界，故有有界基。这样测度极限没有逃逸。对固定任意 $B_0$，把 (5) 用于开矩形再令 $\eta\downarrow0$，任一极限赋给有竖直非零向量的格子的质量为零。恰好这类格子在 $u_h$ 下是周期的。若含竖直本原基向量，沿它把另一向量移动一整格即可。反向若某个非零 $h$ 保持格子，取非竖直向量与变换后的差即可。由上述命题 11，极限为 Haar 概率。列向量、下三角的约定和文献中的右作用可通过取逆及坐标旋转互换。子区间任意，故得联合收敛。证毕。

## 3　两份平移是怎样出现的

取 $L=X^{1/4}$，$\epsilon=L^{-1/3}$，$N=L^{2/3}=\epsilon L=\epsilon^{-2}$，$\Lambda=\lambda+\chi/L$，$\mathcal L=g(N,\Lambda)\mathbb Z^2$。在固定紧集内考察

$$
v=t/\epsilon,\qquad x=\xi/\epsilon<0,\qquad
 P=A+cv/2,\qquad H_1=D_0(P-Cx/2),\qquad W=1+\epsilon x .
$$

$x>0$ 时小分支已能使用，见[频率定理第 2 节](CURVE-ODD-FREQUENCY.md)。$x<0$ 时只剩 $W$。令

$$
V_0=b(2cW+a_0 Z_0^2)+\lambda t Z_0,\qquad
 j_0=J-K,\qquad K=T-W .
$$

对 $H_1>0$，定义区域

$$
\mathcal K=\{(y,p): y=2l(P-h),\
 p=-b a_0 y^2+\lambda v y-2bu,\quad
 0\le h\le H_1,\ 0\le u\le m h^2\}.
$$

$H_1<0$ 时取空集。两份平移向量分别为

$$
d_\sigma=\frac12\left(
 \frac{\sigma(j_0-X)-Z_0 L}{N},
 \ N\{\sigma(G+\Lambda(j_0-X))-V_0\}
 \right),\qquad\sigma=\pm1 .                                         \tag{6}
$$

大括号在这里只分组。移动 $j_0$ 一个偶数只使 $d_\sigma$ 改变一个格向量。

**命中判据。** 在参数及两份平移格均有极限的子列上，和 $J$ 可用要求至少一份极限平移格 $\mathcal L+d_\sigma$ 与 $\mathcal K/2$ 相交。若有交点在严格内部，和 $J$ 最终可用。这里所说的平移格收敛指基矩阵和模该基的平移坐标分别收敛。

事实上，$n_0=j_0+2j$。由[基本设定 (3)–(5)](CURVE-ODD.md)取 $\delta=\epsilon$，将实斜率 $\Lambda$ 提出，第一坐标 $y=(\sigma(n_0-X)-Z_0L)/N$，第二坐标须等于

$$
N\{\sigma(G+\Lambda(n_0-X)+2k)-V_0\}+o(1),\qquad k\in\mathbb Z .
$$

因为 $d=4(\theta-2)>2/3$，真实容差及展开误差乘 $N$ 均趋零。把这对数除以 2，恰好得到 (6) 加上格点，两个整数可独立取值。必要性的极限点由有界性给出。反向取严格内点时，真实平移格在附近有点，由第二坐标直接反解 $u$，故相位等式精确成立，且基本设定第 3.1 节的 $g\gg\epsilon$。

这里可将该节中精确相位那一条的 $K_0$ 换成任意固定正数。证明只用到 $\theta<5/2$。仍把 $N_0 L^{2/3}$ 当作局部尺度，$N_0$ 按严格余量取小。局部二次截断在取整及消去最近偶数后为 $O(1/L)$。给两个第二矩反向加减相同偶数，总改动 $O(L)$ 就能把它降至 $O(1/B)$。这是 $o((N_0L^{2/3})^2)$ 的改动，故两群都能用纯整数二次局部极限实现。局部三次及以后对归一化原差的贡献为 $O(1/B)$。此时 $1/B=L^{-2}=o(L^{-d})$，足够。因而在 $13/6<\theta<5/2$，不需要第六阶局部极限的额外项数假设。

## 4　两份平移和新出现的整数和联合均匀

以 $L_M=(M/s)^{1/4}$ 在 $P'\le L_M\le 2P'$ 的一段上取样。$M$ 取遍相应整数，对每个 $M$ 的 $v,x$ 取固定矩形，另记

$$
u'=\operatorname{dist}(Q'-M,2\mathbb Z),\quad
 Q'=2XM-sX^2+(sX-M)X/\alpha .
$$

与[频率定理式 (7)](CURVE-ODD-FREQUENCY.md)相同，在每个 $M$ 上将长度或个数除以 $\theta (M/s)^{\theta-1-5/12}$。对 $M$ 平均时，以下是联合极限测度，允许权重连续依赖 $L_M/P'$。

$$
dv\,dx\,du'\;\;d\mu_0(\mathcal L)\;
 d_{\mathcal L}d_+\;d_{\mathcal L}d_- .                               \tag{7}
$$

这里 $d_{\mathcal L}$ 表示在 $\mathbb R^2/\mathcal L$ 上取平移的均匀概率。$0\le u'\le1$。权重按相应的 $M$ 计数平均。

**格子。** 用第 2 节，参数 $t'=L_M/P'$，$\gamma=2/3$，$n(t')=(t')^{2/3}$，$\psi(t')=\chi/t'$，网格宽度 $O((P')^{-4})$，归一化密度正比于 $(t')^3$。由 $\mu<9/4$，$\gamma>1-1/\mu$。得到在 $L_M$ 处冻结的格子 $\mathcal L_M$ 按 $\mu_0$ 分布。

**平移。** 先沿 $\mathcal L_M$ 收敛到不含非零竖直向量的格子的子列证明。取收敛的基矩阵 $B_M\to B_*$，行列式均为 1。写 $N_M=L_M^{2/3},\ \Lambda_M=\lambda+\chi/L_M$。用 $g(N_M,\Lambda_M)g(N,\Lambda)^{-1}$ 把实际格子运回 $\mathcal L_M$。该矩阵趋于恒等，因为 $L-L_M=O(L^{-4})$。平移本身可能很大，须保留准确变换。运回后两份向量恰为

$$
\frac12\left(
 \frac{\sigma(j_0-X)-Z_0 L}{N_M},\
 N_M\left[\sigma\{G+\Lambda_M(j_0-X)\}
          -V_0+(\Lambda-\Lambda_M)Z_0 L\right]\right).                 \tag{8}
$$

每次 $T$ 经过一个 $x$ 小窗时 $K$ 固定，故 $j_0$ 固定，可以取合乎奇偶且最近于 $M/s$ 的代表。

在单个小窗中以 $x$ 为自变量，$v$ 只变化 $O(1/L)$。记 $e_2=(0,1)^t$。对两个平移取整数频率 $k_\pm\in\mathbb Z^2$，在基 $B_M$ 下使用字符，在 $(Q'-M)/2$ 上取频率 $j\in\mathbb Z$。若 $k\ne0$，则 $k^t B_*^{-1}e_2\ne0$，否则有竖直格向量。用

$$
T_x'= \epsilon(1+o(1)),\qquad
 G_x',\ (Q'-M)_x'=(1+o(1))\frac{L^2\epsilon}{\alpha l c},\qquad
 (V_0)_x'=(2bc+o(1))\epsilon
$$

判断组合的最高变化率。各式由 $dt/dx=-(1+o(1))\epsilon/(lcL)$、$X'_x=O(\epsilon/L^2)$ 得到，沿小窗误差一致。

* $k_+\ne k_-$ 时，(8) 中 $G$ 给出常数非零倍的 $N_M L^2\epsilon$。
* $k_+=k_-$ 且 $j\ne0$ 时，$G$ 已消掉，$Q'$ 给出常数非零倍的 $L^2\epsilon$。
* $k_+=k_-\ne0$ 且 $j=0$ 时，$V_0$ 给出常数非零倍的 $N_M\epsilon$。

这些一阶导数在相应常数倍下的相对误差都是 $o(1)$，三者均趋于无穷。换成组合相位积分，整周期抵消，故每个非零频率的平均趋零。改数整数 $R$ 时，最高变化率乘 $x$ 的采样步长为 $O(N_M L^{-d})=o(1)$。雅可比在窗内相对变化趋零，故黎曼和有相同结论。对 $T$ 的全部完整小窗求和，两个残窗的相对影响为 $O(1/(L\epsilon))$。最后将 $(Q'-M)/2$ 模 1 折成 $u'$。这就得到固定格子极限下的独立均匀平移和均匀的 $u'$。

**合并。** 格子按紧集上的局部连续基分片。以上证明对任一收敛到非竖直极限的序列都成立。为说明足以平均，可先取 Haar 测度任意接近 1 的紧集，其上无竖直向量。对给定连续有界检验和误差，紧集每点都有一个邻域，使充分大 $M$ 落入时上述条件平均与极限平均相差在误差内，否则可作收敛反例序列。由有限子覆盖和格子弱收敛，剩余部分质量任意小。故 (7) 成立。

## 5　极限区域、尾界与正性

固定 $v,x$，投影区域边界是有限段抛物线及直线。几乎所有平移格都不会碰到边界，故 (7) 可用于命中与漏点事件。按第 3 节，两支同形，在各自均匀平移下的单支漏点概率为 $1-|\pi_{\mathcal L}(\mathcal K/2)|$。两支条件独立。令

$$
z=A+cv/2-Cx/2,\qquad h=H_1 u,\qquad H_1=D_0 z .
$$

在 $z>0$ 时，略去平移、减去线性项，$\mathcal K/2$ 的横向长度为 $lH_1$，竖向上下端系数之差为 $bm H_1^2$。因此它是 $\mathcal D_l$ 的仿射像，行列式的绝对值为 $l b m H_1^3=R_l z^3$。除去均匀伸缩，其余线性部分保持 Haar 格子分布，反射也保持该分布。这就得到 (1)。

对每个有限的 $z>0$，(1) 的积分严格为正。在一个方向上取向量很短的格子，其平行格线之间间距足够大，开集内的这些格子都有正漏点比例。反过来，$z$ 大时 $\sqrt{R_l z^3}\mathcal D_l$ 包含半径为常数倍 $z^{3/2}$ 的圆盘。由第 2 节的短基描述，若某次平移漏掉它，则最短非零向量长度 $\ll z^{-3/2}$，这样的格子所占比例 $O(z^{-3})$，见[尾部计算](CURVE-ODD-TAIL.md)中的基本域公式。所以 (3) 收敛。又由平移格的边界零测可得 $P_l$ 连续（零处用面积上界）。若将 (1) 中平方移到积分外，会漏掉非零方差。比如 $z$ 充分大时，近正方形的格子全覆盖，最短向量足够小的格子仍有正漏点比例。

按[基本设定 (2)](CURVE-ODD.md)，和 $M$ 不可用的条件在极限中为 $v>-(u'/D_s)^{2/3}$，边界零测。故在有界盒上要积的量为

$$
\int_0^1 \iint_{\substack{x<0\\v>-(u'/D_s)^{2/3}}}
       P_l(A+cv/2-Cx/2)\,dx\,dv\,du'
$$

在相应盒上的截断。对盒外，无解序列由[频率篇](CURVE-ODD-FREQUENCY.md)第 2 节可限制到 $t\ge-O(\epsilon),\ \xi_+=o(\epsilon)$。当该篇的 $h\ge R\epsilon$，$R$ 足够大时，沿用该篇 (6)，但二进求和下限换成 $R (P')^{-1/3}$，每段在 $t$ 中的平均长度至多

$$
O((P')^{-3/(2\mu)})+O((P')^{-2/3}/R).
$$

第一项是 $o((P')^{-2/3})$，第二项在 (7) 的尺度上为 $O(1/R)$。这允许先取分布极限再扩大盒。最后换元 $-Cx/2,\ c(v+(u'/D_s)^{2/3})/2$，得到 (3)。按 $M$ 加权求和，每段的权重正是[频率篇式 (7)](CURVE-ODD-FREQUENCY.md)的 $\theta(M/s)^{\theta-1-5/12}$。对固定比例子段可用 (7)，远离上端的尾部由该篇同阶界控制。故有 (2)。
