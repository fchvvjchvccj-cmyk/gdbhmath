# 从平均到最坏宽度之间的无解量

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-c)　·　[曲线等和、局部幂和与多线性映射](../contents/2027-01-01.md#area-2)

2027-01-01 · [奇数项端点式](CURVE-ODD.md) · [固定修正的格子公式](CURVE-ODD-LATTICE.md) · [方向宽度积分](CURVE-ODD-TAIL.md)

## 1　整段修正尺度的渐近式

沿用[基本设定](CURVE-ODD.md)中的 $s=2l+1$、$L=X^{1/4}$ 与充分变量数条件。固定无理 $\theta>17/8$、$A>0$，令

$$
Y=c\sqrt X+CL+A L\rho(L),\qquad
 \rho(L)=L^{-\beta}(\log L)^\zeta,\qquad \epsilon=L^{-1/3},\quad d=4(\theta-2).
$$

假设存在 $\mu\ge2$ 满足 $|\lambda-p/q|\gg q^{-\mu}$，且

$$
\epsilon=o(\rho),\qquad
 \rho=o(L^{-1/4}),\qquad
 L^{-d}=o(\rho^2),\qquad
 L^{1-3/(2\mu)}\rho=o(1).                                             \tag{1}
$$

例如对几乎所有指数，可取 $1/4<\beta<\min(1/3,2(\theta-2))$，$\zeta$ 任意固定。对二次无理指数，最后一条由第二条自动满足，还可取 $\beta=1/4,\zeta<0$。式 (1) 蕴含 $\mu<9/4$。

**定理。** 令 $L_Z=(Z/s)^{1/(4\theta)},\ \sigma=(2-\beta)/4$。记 $E_\rho$ 为无解实目标长度或无解整数目标数，两种情形均有

$$
\boxed{
 E_\rho(Z,A)\sim
 \frac{\theta}{\theta-\sigma}\frac{I_l}{\pi^2 c C R_l A}
 \frac{Z}{L_Z^2\rho(L_Z)},\qquad
 R_l=l b m D_0^3 .
 }                                                                     \tag{2}
$$

$I_l$ 是[方向宽度积分式 (2)](CURVE-ODD-TAIL.md)。特别地，$\zeta=0,\ \beta=3/10$ 时修正为 $A X^{7/40}$，无解量的幂次为 $1-17/(40\theta)$，这要求 $d>3/5$ 和适当的逼近条件。与[固定修正的公式](CURVE-ODD-LATTICE.md)比较，形式上是把那里 $A$ 换成 $A\rho/\epsilon$ 后取大参数尾部。下面不交换两个极限，直接从有理分数计数证明。证明同样涵盖 $\theta>5/2$ 的情形。

## 2　只需检查一小段分母

取 $P\le L_M=(M/s)^{1/4}\le 2P$，写 $R_0=\rho(P)$。以

$$
v=t/\rho,\qquad x=\xi/\rho,\qquad h=\rho+t_++(-\xi)_+
$$

作坐标。对无解序列，由基本设定 (1) 有 $t\ge-O(\epsilon)$，由[频率篇第 2 节](CURVE-ODD-FREQUENCY.md)的小分支证明有 $\xi_+=o(\epsilon)$。该小分支证明用到的只是 $\mu<5/2$。因 $A>0$，$A\rho+ct/2-C\xi/2$ 与 $h$ 同阶且为正。此处 $h/\epsilon\to\infty$，$h^2\gg L^{-d}$。由频率篇式 (4) 的同一离散选择（以现在的 $h$ 代入），无解必须有

$$
q\ll h^{-2},\qquad
 |\lambda+\chi/L-p/q|\ll 1/(qLh),\qquad \gcd(p,q)=1 .                 \tag{3}
$$

此处 $q\gg P^{1/\mu}$ 的理由仍是该篇式 (5)。因 $L-L_M=O(L^{-4})$，(3) 对冻结的 $L_M$ 亦成立，常数稍放大即可。

以下归一化计算用每个 $M$ 段在 $t$ 中的平均长度。式 (2) 对应的目标尺度为 $1/(P R_0)$，换成整个 $R$ 区间的比例还要除以 $P$。先取充分大常数 $B$ 及小常数 $\eta>0$。
* 若 $h\ge B R_0$，按[频率篇式 (6)](CURVE-ODD-FREQUENCY.md)作二进求和，贡献为
$O(P^{-3/(2\mu)}+1/(BP R_0))$。
* 若 $q\le\eta R_0^{-2}$，同一式对分母截断，贡献为

$$
\ll P^{-3/(2\mu)}
      +\frac1P\sum_{H\ {\rm 二进}}\min(1/H,H\eta/R_0^2)
 \ll P^{-3/(2\mu)}+\frac{\sqrt\eta}{P R_0}.
$$

第一项均由 (1) 忽略。于是只需在 $v,x$ 有界且

$$
r=q\rho(L_M)^2,\qquad
 w=\frac{\chi-L_M(p/q-\lambda)}{\rho(L_M)}
                                                                        \tag{4}
$$

落在 $0<r_1\le r\le r_2,\ |w|\le w_2$ 的紧区域中计算，最终扩大这些区域。此时 $p/q>\lambda$。一个 $M$ 对任意这样的固定区域至多有一个既约分数，因为两者若共存，间距至少为常数倍的 $R_0^4$，至多为常数倍的 $R_0/P$，但 $P R_0^3\to\infty$。这就避免了重复计数。

## 3　单个分数带内的两个相位

在第 2 节的紧区域中，$L_M$ 换为真实 $L$ 只使 $r,w$ 改变 $o(1)$。对 $v>0,\ x<0$，取[端点篇第 4 节](CURVE-ODD.md)的 $\delta=\rho$，记

$$
P_1=A+cv/2,\qquad z=P_1-Cx/2,\qquad H_1=D_0 z .
$$

记 $J(w,v,x)$ 为以下表达式在给定域上的极差

$$
-b a_0 y^2+(\lambda v-w)y-2bu,\qquad
 y=2l(P_1-h'),\quad 0\le h'\le H_1,\quad 0\le u\le m(h')^2 .
$$

这是连续区间的长度，不计重。第一个分支要求 $q(V_q-P_q)/2$ 加 $r/2$ 倍的该区间命中整数，另一分支要求 $q(-V_q-P_q)/2$ 减去同一倍的区间后命中整数。必要条件取闭段，严格内部则充分。事实上 $q/(L\rho)=O(1/(L\rho^3))=o(1)$，$q|\Lambda-p/q|=O(1/(L\rho))=o(\rho^2)$，恰好满足端点篇式 (6)，而 $\rho/\epsilon\to\infty$。同时 $qL^{-d}=o(1)$，故真实误差在这个坐标中消失。

当 $v<0$ 时 $t/\epsilon\to-\infty$，和 $M$ 最终可用。$x>0$ 时小分支可用。因此只需 $v>0,x<0$。在 $M$ 固定的单个 $x$ 小窗内，$K$ 固定，$v$ 变化 $O(1/L)$。以 $x$ 为自变量，有

$$
P_q'=(1/(\alpha lc)+o(1))L^2\rho,\qquad
 V_q'=(2bc+o(1))\rho .
$$

前一式来自 $G$，后一式来自 $2bcW$，这里 $dL/dx=O(\rho L^{-5})$。任一非零固定整频组合都有趋于无穷的主导斜率，因为 $q\rho\to\infty$，最高项消去时第二项保留。误差相对主项一致趋零。故给定 $v,x$ 时两相位对圆周面积渐近均匀，证明与[格子篇第 4 节](CURVE-ODD-LATTICE.md)相同，整数取样由 $qL^{-d}\to0$ 保证。单周期两端的残窗所占比例趋零。

因而单个 $M$ 下，要把 $v,x$ 面积元乘

$$
\theta X_M^{\theta-1}\frac{\rho(L_M)^2}{L_M}\,
 \left(1-rJ(w,v,x)/2\right)_+^2,\qquad X_M=M/s,                        \tag{5}
$$

再积分。精确地，对固定有界盒，除掉前面的尺度因子后误差为 $o(1)$，一致于 (4) 的紧子集。否则可取 $r,w$ 的收敛反例子列，逐个开闭边界由零测及有界盒逼近排除。$v=0,x=0$ 两条边也只占零测。紧区域外的余量用第 2 节控制。

## 4　分数带的密度

对 $u=L_M/P\in[1,2]$，以下写出把 (4) 作为额外变量的计数公式。对 $f$ 连续，支撑在 $r>0$、$w$ 有界的紧区域，

$$
\boxed{
 \frac{P R_0^3}{4sP^4}\sum_M \sum_{\substack{p,q,\ q>0\\(p,q)=1}}
 f(u,r,w)
 \ \longrightarrow\
 \frac1{\zeta_{\rm R}(2)}
   \int u^{3}u^{3\beta-1} r f(u,r,w)\,du\,dr\,dw .
 }                                                                     \tag{6}
$$

$\zeta_{\rm R}(2)=\pi^2/6$ 表示黎曼 zeta 值，避免与对数幂重名。

**既约条件。** 先看格点

$$
(\xi_1,\xi_2)=(R_0^2 q,\ P R_0^2(p-q\lambda)).
$$

在第一象限固定紧集上，本原格点按密度 $1/(P R_0^4\zeta_{\rm R}(2))$ 分布。证明如下。令 $T_0=1/(\sqrt P R_0^2)$。乘 $T_0$ 后的格子余体积 1，最短长度 $\ell\gg P^{1/\mu-1/2}$。这是因为 $q\ne0$ 时两个坐标的绝对值分别为 $|q|/\sqrt P$ 和至少常数倍 $\sqrt P |q|^{1-\mu}$，分界在 $|q|\asymp P^{1/\mu}$。$q=0$ 时更大。于是

$$
T_0\to\infty,\qquad
 \log(2T_0/\ell)=o(T_0\ell).                                           \tag{7}
$$

当 $\beta>1/4$，由 $1/\mu\ge 2(1-\beta)/3$，$2\beta+1/\mu-1>0$。当 $\beta=1/4$，(1) 强制 $\mu=2,\ \zeta<0$，此时 $\ell$ 有正常数下界。

对一个固定矩形放大 $t$ 倍，用平行最短向量的格线计点，误差为 $O(t/\ell+1)$。因为格线间距 $1/\ell$，每条线取整误差至多 2，截线长度作为高度函数总变差 $O(t)$。将截线长度和与积分比较并除以格距 $\ell$ 即得。用 Möbius 反演到 $O(T_0/\ell)$，不含原点的矩形中本原点总数为

$$
T_0^2 \frac{\mathrm{area}}{\zeta_{\rm R}(2)}
   +O\big((T_0/\ell)\log(2T_0/\ell)\big).
$$

由 (7) 及矩形逼近得论断。

**单个带的宽度。** 对固定的 $(\xi_1,\xi_2)$，令 $u_*=\chi\xi_1/\xi_2$。由

$$
w=\frac{\chi-u\xi_2/\xi_1}{\rho(Pu)}
$$

知有效范围内 $u=u_*+O(R_0)$，且

$$
|du/dw|=(1+o(1))u_*\rho(Pu_*)/\chi .
$$

$M$ 的取样步长在 $u$ 上为 $O(P^{-4})=o(R_0)$，故可按 $dM=4sP^4u^3 du$ 积分。单个分数的误差为 $o(P^4R_0)$，在给定紧集上一致。忽略靠近 $1,2$ 的任意小邻域后再恢复，两端的分数由刚证的矩形估计控制。代入 $\rho(Pu)/R_0\to u^{-\beta}$，再用

$$
\xi_2=\chi\xi_1/u_*,\qquad
 |d\xi_2|=\chi\xi_1 u_*^{-2}\,du_*\quad(\xi_1\text{ 固定}),\qquad
 \xi_1=r u_*^{2\beta}
$$

合并雅可比，得到 (6)。有效的 $\xi_1,\xi_2$ 均在第一象限的固定紧子集，故不需要在原点作反演。

## 5　积分和常数

将 (5) 代入 (6)，再去掉截断。第 2 节控制实际计数的尾部，下面算出的正积分收敛也保证极限中的尾部可忽略。相对 $M$ 段的自然权重 $\theta X_M^{\theta-1}$，所得公因子为

$$
\frac{\rho(L_M)^2}{L_M}\frac1{L_M\rho(L_M)^3}
 =\frac1{L_M^2\rho(L_M)} .
$$

另外的系数为

$$
\frac{1}{\zeta_{\rm R}(2)}\int_{v>0,x<0}\int_{\mathbb R}
 \int_0^\infty r(1-rJ/2)_+^2\,dr\,dw\,dx\,dv .
$$

最内层为 $1/(3J^2)$。置 $A_0=4l^2+2l$，并用[端点篇式 (8)](CURVE-ODD.md)的同一展开，设

$$
s_0=\frac{2A_0P_1-2l(\lambda v-w)/b}{2mH_1}.
$$

由[方向宽度篇式 (2)](CURVE-ODD-TAIL.md)，

$$
J=2bm H_1^2 w_{a_l}(s_0),\qquad dw=(bmH_1/l)\,ds_0 .
$$

因此前两层积分含 $1/\zeta_{\rm R}(2)$ 的结果为

$$
\frac{I_l}{2\pi^2 l b m H_1^3}
 =\frac{I_l}{2\pi^2 R_l z^3}.
$$

这恰好给出格子概率的尾部常数，推导中没有使用格子的分布极限。最后用 $z=A+cv/2-Cx/2$，其余两层积出 $I_l/(\pi^2 c C R_l A)$。

将各 $M$ 的权重按固定比例区间求和，再作二进段累加。$1/(L^2\rho(L))=X^{-\sigma}(\log L)^{-\zeta}$，对任意固定比例段可把对数因子换成端点值，远端用几何级数加任意小幂控制。故总量出现 $\theta/(\theta-\sigma)$，得 (2)。

**限制。** $A=0$ 或 $A<0$ 时，$z$ 在有效区域可任意接近零，最后一个积分发散，不能使用此式。$\rho$ 达到 $L^{-1/4}$ 时 $T_0$ 有界，(7) 可能失效，分数带可能只剩有限个。$\rho$ 与 $L^{-1/3}$ 同阶时不同带能重叠，不能把 (5) 直接相加。这两处分别需要检查逼近分母与格子投影。
