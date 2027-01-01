# 精确截断读数保留多少信息

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-s)　·　[双边大筛与稀疏算术](../contents/2027-01-01.md#area-5)

2027-01-01 · [模型](SPARSE-ARITHMETIC-PROFILES.md) · [普通点](SPARSE-ARITHMETIC-TYPICAL.md) · [由此计算接近一阶的碰撞矩](SPARSE-ARITHMETIC-MOMENTS.md) · [有限精度下的信息维数](SPARSE-ARITHMETIC-ENTROPY.md)

## 1　结论

在[总篇 (1)–(3)](SPARSE-ARITHMETIC-PROFILES.md)的单个分支中，另要求 $q(n)\ll 1/n$。只计[普通点篇](SPARSE-ARITHMETIC-TYPICAL.md)中有效的类别，$R=\sum_i\rho_i>0$。删去无效类别时将其概率并到跳过。把乘积截到 $n\le e^H$，读数记 $Y_H$，它是离散随机变量，记其分布为 $\nu_H$。定义

$$
Z_H=\sum_{\log n\le H,\ {\rm 命中}}\log n,\qquad
 J_H=-\log\nu_H(\{Y_H\}).
$$

$J_H$ 只记录读数，所有同值配置的概率已合并。下列纸面结论允许读数之间有代数关系，允许不同配置产生同一个读数。

$$
\boxed{\quad (J_H-Z_H)/H\longrightarrow0\ \text{依概率且在每个有限 }L^p,
    \quad J_H/H\ \Longrightarrow\ D_R .\quad}                          \tag{I1}
$$

这里 $D_R$ 是 $(0,1]$ 上强度 $R\,du/u$ 的泊松点之和，即广义 Dickman 随机变量。因而精确读数的 Shannon 熵为 $R H+o(H)$。同样，整张有效标记表给出的信息量除以 $H$ 也和 $Z_H/H$ 相差趋零。只知道精确读数时，损失的条件熵是 $o(H)$。

此处读数按其**精确实数值**分组。没有假设以 $e^{-H}$ 的精度就可以区分所有读数。一个例子是
$\sum_j a_j\prod_{p\in A_j}(p-1)/(p-2)$，同一素数至多进入一项，$a_j$ 为正有理数。常数相等时交换两个位置已能给出相同结果，还可能有其他重合。(I1) 说明重合对精确熵的首项没有影响。

## 2　命中位置的总对数

由[概率证明第 4.2 节](SPARSE-ARITHMETIC-PROOF.md)的点过程收敛，将尺度取为 $\log n/H$，限在 $[\eta,1]$ 后得到强度 $R\,du/u$ 的极限。更小位置的 $Z_H/H$ 期望为 $O(\eta)$，由 $\sum_{\log n\le t}q(n)\log n\ll t$。故 $Z_H/H\Longrightarrow D_R$。对任意固定实数 $\lambda>0$，

$$
\log\mathbb E e^{\lambda Z_H/H}
           \le\sum_{\log n\le H}q(n)(n^{\lambda/H}-1)\ll_\lambda1.    \tag{I2}
$$

这里用 $n^{\lambda/H}-1\le(e^\lambda-1)\log n/H$。

后面需要的归一化可以直接算出。对 $0<x\le1$，$D_R\le x$ 要求 $(x,1]$ 为空，剩余点除以 $x$ 又具有原过程的分布。故

$$
\Pr(D_R\le x)=d_R x^R,\qquad
                  d_R=\frac{e^{-\gamma R}}{\Gamma(1+R)}.              \tag{I3}
$$

为求 $d_R$，泊松过程的拉普拉斯变换给出
$\mathbb E e^{-sD_R}=\exp(R\int_0^s(e^{-u}-1)\,du/u)\sim e^{-\gamma R}s^{-R}$。
积分常数由分部积分及 $\Gamma'(1)=-\gamma$ 得出。与 $(0,1]$ 上密度 $R d_R x^{R-1}$ 的拉普拉斯主项比较即得。该律在整个正轴无原子，因为任一 $(\eta,1]$ 非空时，条件于点数后已有连续变量，而全空的概率趋零。点过程及 Dickman 律本身有标准先例，参见 [The Dickman function in probability](https://warwick.ac.uk/fac/sci/maths/people/staff/hardy/dickman_function.pdf)。

## 3　读数的信息量至多为位置总对数加低阶量

对一张表 $A$，写 $Z(A)=\sum_A\log n$，$P_H(A)$ 为它的概率。每个整数只带有界多个位置。令 $\lambda_H=1+1/\sqrt H$，有

$$
\sum_A e^{-\lambda_H Z(A)}
                       \le\prod_{n\ge2}(1+m n^{-\lambda_H})^{O(1)}
                       \le e^{O(\sqrt H)} .                           \tag{I4}
$$

$Z(A)\le CH$ 时，出现 $-\log P_H(A)>Z(A)+\epsilon H$ 的总概率至多 $e^{-\epsilon H+O_C(\sqrt H)}$。因为每张表的概率受 $e^{-Z(A)-\epsilon H}$ 控制。$J_H\le-\log P_H(A)$。先固定 $C$ 再增大，用 (I2)，得到所需上界。

反过来 $P_H(A)\le e^{-Z(A)+o_C(H)}$ 对 $Z(A)\le CH$ 一致成立，因每个命中概率 $\le C_1/n$，且这样的表至多 $O_C(H/\log H)$ 次命中。后一点可将 $n\le\sqrt H$ 与其余分开。故整张表的信息量已经满足 (I1) 的依概率结论。要把下界交给读数，必须控制合并后的质量。

## 4　一个大位置的改变在分母中留下什么

固定一个 $\mathbb Q$ 基表示数域中的元素。若有最终的实仿射变换，先撤销它，不改变同值关系。在 $Z(A)\le CH$ 时，任一子表的状态和读数的全部有理坐标的分子分母至多 $\exp(O_C(H))$，证明见[高度界](SPARSE-ARITHMETIC-PROOF.md)。这里 $\exp(O_C(H))$ 的常数也可依赖固定模型。

固定 $0<\eta<1$。对表中每一个 $n\ge e^{\eta H}$ 的命中，删去它后的状态记作 $x'$。以趋于一的概率，对所有这类删除，再插入原类别 $i$ 所得的向量值有理函数

$$
u\longmapsto (\ell_j M_i(1/u)x')_j             \tag{I5}
$$

都不恒定。确实，截断状态几乎必然收敛，删除任一这样的大位置改变它的范数为 $O_\omega(e^{-\eta H})$。有效类别有某个最低次系数行 $f_i$ 在极限状态上几乎必然非零，见[普通点篇第 2 节](SPARSE-ARITHMETIC-TYPICAL.md)。故最终同时非零。

将 (I5) 每个分量再按数域基展开。选一个随 $u$ 变化的有理坐标。它可写成

$$
U(u)/(d_0 D(u)),\qquad U,D\in\mathbb Z[u].
$$

$d_0$ 为正整数，$U$ 的系数及 $d_0$ 都是 $\exp(O_C(H))$ 以内。$D$ 来自模型给定的有限表。具体地，$M_i(1/u)$ 的数域系数可用乘法的有理矩阵表示，逆元按伴随矩阵和行列式表示，取一次公分母即可。函数在无穷远有界，故 $\deg U\le\deg D$。以原始整系数的多项式公因子约去后，分母仍有非恒定因子，仍来自有限表，分子系数仍有同一大小界。下文 $U,D$ 指约去后的形式。

取 $D$ 的任意一个固定规范化的不可约因子 $P$。则 $0\ne L_0=\operatorname{Res}(P,U)\in\mathbb Z$，$|L_0|\le e^{O_C(H)}$。整数 $n$ 处的

$$
g=\gcd(|P(n)|,|U(n)|)\ \mid\ |L_0|,\qquad
    |P(n)|/g\ \mid\ \text{该坐标化简后的分母}.                         \tag{I6}
$$

第一句用结式的整系数 Bézout 恒等式，第二句逐素数比较指数。固定分母的有限多个整数根对当前大位置无影响。可按固定次序选取坐标与因子，只依赖删除后的背景和类别。

**几乎总能把 $g$ 限到 $e^{\delta H}$。** 这里 $\delta>0$ 任意固定。对有限表中的每个不可约 $P$，模 $l$ 的根数 $\ll_P C_P^{\omega(l)}$。对大多数素数这是简单根提升。为包括坏素数，取 $A P+B P'=d\ne0$ 为整系数多项式恒等式，右边为固定整数。若 $s=v_p(d)>0$，模 $p^e$ 的根在 $e>2s+1$ 时导数的赋值至多 $s$。同一模 $p^{s+1}$ 类中两个不同的根，由 Taylor 展开知它们模 $p^{e-s}$ 相同。因此总数至多 $p^{2s+1}$，小的 $e$ 也满足。再用中国剩余定理即得。

$|L_0|\le e^{O_C(H)}$ 的因子数及所有这些模数的根数都为 $e^{o_C(H)}$，用通常的 $\tau(l)\ll_\epsilon l^\epsilon$ 和 $2^{\omega(l)}\le\tau(l)$ 即可。对某个 $l\mid |L_0|,\ l>e^{\delta H}$ 的单个根类，

$$
\sum_{\substack{e^{\eta H}\le n\le e^H\\n\equiv n_0\bmod l}}
                     \frac1n\ll e^{-\eta H}+H/l .
$$

对所有这些 $l$ 和根类求和仍指数小。对原表执行[删除换元 (17)](SPARSE-ARITHMETIC-PROOF.md)，重插赔率 $\ll1/n$，删除后的总对数不增。因此在 $Z(A)\le CH$ 且 (I5) 非恒定的表中，任何大命中违反 $g\le e^{\delta H}$ 的总概率趋于零。不需要不同命中之间的分母互素。

## 5　按读数分组，完成下界

固定 $\epsilon>0$。对 $Z(A)\le CH$ 的表，另要求

1. $n<e^{\eta H}$ 的总对数至多 $\zeta H$。
2. 每个大命中满足第 4 节的不恒定条件和 $g\le e^{\delta H}$。

第一项失败的概率为 $O(\eta/\zeta)$，第二项失败的概率为 $o(1)$。对满足条件且读数为同一个 $v$ 的表，按 (I4) 小位置部分共有至多 $e^{\zeta H+O(\sqrt H)}$ 种。大位置的每一个 $n$ 满足 (I6)。化简后的分母是 $v$ 的有限个有理坐标分母之一，因子数至多 $e^{o_C(H)}$。$g$ 有至多 $e^{\delta H}$ 种选择。给定 $|P(n)|$，整数 $n$ 至多 $2\deg P$ 种。位置及类别的有界重数可以吸收进常数。大命中次数至多 $C/\eta$，故同一 $v$ 之下满足全部限制的表数至多

$$
\exp\left((\zeta+C\delta/\eta)H+o_{C,\eta}(H)\right).
$$

若 $J_H<Z(A)-\epsilon H$，则由第 3 节 $P_H(A)\le\nu_H(\{v\})\exp(-\epsilon H+o_C(H))$。先取 $\zeta<\epsilon/4$，再取任意小的 $\eta>0$，最后取 $C\delta/\eta<\epsilon/4$。分组求和得到指数小的上界。让 $\eta\downarrow0$、$C\to\infty$，下界得证。

最后，记 $J_H^{\rm all}=-\log P_H(A)$。按 (I4)，一致于 $u\ge1$，

$$
\Pr(J_H^{\rm all}>uH)\le
          \Pr(Z_H>uH/2)+\exp(-uH/2+O((1+u)\sqrt H)).
$$

对第二项只需数 $Z\le uH/2$ 的表再乘 $e^{-uH}$。由 (I2) 得 $J_H^{\rm all}/H$ 和 $J_H/H$ 的任意固定次矩一致可积。故 (I1) 的有限阶矩结论成立。因 $\mathbb E D_R=R$，两个熵的主项相同。条件熵等于这两者的差，因为读数由表确定。

第 4 节是本篇将位置统计转为输出统计的关键。只计各位置的信息量，或只证明所有大素数同时命中的概率很低，都无法直接控制同一输出下的累积概率。[接近一阶的碰撞矩](SPARSE-ARITHMETIC-MOMENTS.md)会用到这种按值合并后的结论。
