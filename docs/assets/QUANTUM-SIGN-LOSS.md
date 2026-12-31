# 把窗口编号编码为量子态，什么信息会损失

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-q)　·　[13　符号判别与倍长窗编码](../INDEX.md#t13)

2026-12-16 · [数学资产库](../MATH-ASSETS.md) · [符号判别](MOBIUS-SIGN-CHANNEL.md) · [独立副本](SIGN-COPIES.md) · [反射截点](DYADIC-REFLECTION-CUTOFF.md)

这里允许各标签的密度矩阵互不对易。只用有限维线性代数。平方损失部分沿用 [Personick 的贝叶斯估计方法](https://eprints.whiterose.ac.uk/id/eprint/157766/1/Review%20version%203.pdf#page=25)，归一化路径上的对称对数导数参见 [Braunstein–Caves 定理](https://mit-qis3.gitlab.io/scribe/lect7.pdf#page=7)。下面给出本项目所需的推导，包括两个不同的取等条件。

## 1. 负谱精确读出判别收益

按[符号篇](MOBIUS-SIGN-CHANNEL.md)抽符号 $B\in\{-1,1\}$ 和标签 $J$。给定 $J=j$，只传一份已知密度矩阵 $\rho_j$，制备过程不再读取 $B$。设 $P_j>0$，$b_j=\mathbb E[B\mid J=j]$，记

$$
\rho=\sum_jP_j\rho_j,\qquad
 \Delta=\sum_jP_j b_j\rho_j,\qquad
 I_2=\sum_j P_j b_j^2,\quad u=\sum_jP_j|b_j|.
$$

两种符号的带先验态分别为 $(\rho\pm\Delta)/2$，故 $-\rho\preceq\Delta\preceq\rho$。在 $\rho$ 的支撑内工作。由 [Holevo–Helstrom 定理](https://cs.uwaterloo.ca/~watrous/TQI/TQI.3.pdf#page=5)，只看寄存器的最优猜对率 $p$ 满足

$$
2p-1=\|\Delta\|_1,\qquad
 W(p-p_+)=\operatorname{tr}\big((-W\Delta)_+\big)\le D_K. \tag{1}
$$

其中 $p_+=(1+\operatorname{tr}\Delta)/2$，$W$ 为抽样前的绝对质量，$D_K=W(u-\operatorname{tr}\Delta)/2$。

**何时判别不失真。** 等号成立当且仅当所有 $b_j>0$ 的支撑之和与所有 $b_j<0$ 的支撑之和正交。确实，写 $\Delta=P-N$ 为按正负标签拆出的两份正算子之差。若 $0\le E\le I$ 表示猜负的效应，则净收益为 $\operatorname{tr}(EN)-\operatorname{tr}(EP)$。要达到 $\operatorname{tr}N$，必须在负侧支撑上恒为 1，正侧恒为 0，反之取投影即可。偏差为零的标签可以任意编码。

## 2. 能恢复多少条件二阶矩

令 $H$ 为下式在支撑内的唯一厄米解，$\lambda_a$ 为 $\rho$ 的特征值，在其特征基中有

$$
\rho H+H\rho=2\Delta,\qquad
 H_{ab}=\frac{2\Delta_{ab}}{\lambda_a+\lambda_b},\qquad
 J_2=\operatorname{tr}(\rho H^2)
    =\operatorname{tr}(\Delta H)
    =\sum_{a,b}\frac{2|\Delta_{ab}|^2}{\lambda_a+\lambda_b}.
$$

对 $H$ 的任一单位特征向量取期望，由 $-\rho\preceq\Delta\preceq\rho$ 得特征值属于 $[-1,1]$。有

$$
\boxed{\displaystyle
 J_2=\max_{\{E_y\}}\mathbb E\left[\mathbb E(B\mid y)^2\right],\qquad
 I_2-J_2=\sum_j P_j\operatorname{tr}\big(\rho_j(H-b_j I)^2\big).} \tag{2}
$$

第一式对所有有限正算子值测量取最大。写 $p_y=\operatorname{tr}(E_y\rho)$，$d_y=\operatorname{tr}(E_y\Delta)$。去掉 $p_y=0$ 的项，后验均值为 $d_y/p_y$。由
$d_y=\Re\operatorname{tr}(E_y H\rho)$ 和矩阵 Cauchy 不等式，

$$
d_y^2\le p_y\operatorname{tr}(E_y H\rho H).
$$

求和给上界，测 $H$ 的谱投影时后验均值就是对应特征值，逐项取等。第二式直接展开。注意 $\operatorname{tr}\Delta$ 可以不为零，所以这里没有把 $\rho+t\Delta$ 当作迹为 1 的状态路径。

**二阶矩无损的条件更强。** (2) 的损失为零，当且仅当任意 $b_i\ne b_j$ 的两态支撑正交。必要性来自 $\rho_j$ 的支撑必须落在 $H$ 的 $b_j$ 特征空间，充分性来自可直接测出 $b_j$。例如三标签等概率，偏差 $1,1/2,-1$，编码分别为 $|0\rangle,(|0\rangle+|1\rangle)/\sqrt2,|2\rangle$。前两态不正交，测是否在 $|2\rangle$ 上已经保住 (1) 的全部收益，(2) 却有严格损失。

还可取 $H$ 与 $\operatorname{sign}\Delta$ 在二次变分式中分别检验，得到

$$
J_2=\max_{A=A^*}\{2\operatorname{tr}(\Delta A)-\operatorname{tr}(\rho A^2)\},
 \qquad J_2\le\|\Delta\|_1\le\sqrt{J_2}. \tag{3}
$$

第一式的差为 $\operatorname{tr}(\rho(A-H)^2)$。左不等式用 $\|H\|\le1$，右不等式取 $A=t\operatorname{sign}\Delta$ 优化 $t$。最优猜符号和最优估后验均值可以采用不同的测量。

## 3. 非对易态的独立副本也有匹配阶

现在检验交出的符号位与寄存器的联合分布。两份已知态为

$$
\omega=\tfrac12\operatorname{diag}(\rho+\Delta,\rho-\Delta),\qquad
 \sigma=\tfrac12\operatorname{diag}(\rho,\rho).
$$

第二份用独立公平位替换符号，保留同一寄存器边际。若 $J_2>0$，等先验成功率至少 $2/3$ 所需独立副本数为 $\Theta(1/J_2)$，下界允许任意联合测量。若 $J_2=0$ 两态相同。

**上界。** 每份读取符号位、在寄存器上测 $H$。由 (2)，得到的经典实验二阶矩就是 $J_2$。由[副本篇式 (2)](SIGN-COPIES.md)的亲和系数乘法即得上界。

**下界。** 令 $D=\omega-\sigma$，$\tau_t=\sigma+tD$，$0\le t<1$。在共同的环境空间 $\operatorname{supp}\sigma$ 上 $\tau_t\ge(1-t)\sigma>0$。令 $K_t$ 满足 $\tau_t K_t+K_t\tau_t=2D$，写 $J(t)=\operatorname{tr}(\tau_t K_t^2)$。在 $t=0$ 有 $K_0=\operatorname{diag}(H,-H)$，$J(0)=J_2$。由 (3) 的变分式

$$
J(t)\le\max_{A=A^*}\{2\operatorname{tr}(DA)-(1-t)\operatorname{tr}(\sigma A^2)\}
       =J_2/(1-t).
$$

在 $m$ 份张量积上，对称对数导数为把 $K_t$ 分别放在各个位置再相加。因 $\operatorname{tr}(\tau_tK_t)=\operatorname{tr}D=0$，平方期望的交叉项为零，总量是 $mJ(t)$。用 (3) 的迹范数上界，或直接矩阵 Cauchy，得

$$
\frac12\|\omega^{\otimes m}-\sigma^{\otimes m}\|_1
 \le\frac12\int_0^1\sqrt{mJ(t)}\,dt
 \le\sqrt{mJ_2}.
$$

可先积到 $1-\epsilon$ 再用连续性取极限。成功率 $2/3$ 要求左端至少 $1/3$，故 $m\ge1/(9J_2)$。这是一份联合态重抽多次的实验，测量可以依赖已知两态。

## 4. 倍长窗的截点可在编码之前移动

对[截点篇](DYADIC-REFLECTION-CUTOFF.md)的两份表，固定同一套 $\rho_j$。在归一化之前使用

$$
A(D)=\sum_j \alpha_j U_j(D)\rho_j=W_D(S)\Delta_D .
$$

由 $\|\rho_j\|_1=1$ 和该篇式 (1)，任意固定 $a>0$ 取相应 $B$，从原截点到 $Z=\sqrt M/\log^B M$ 有

$$
|\operatorname{tr}\big((-A(D_0))_+\big)-\operatorname{tr}\big((-A(Z))_+\big)|
 \le\|A(D_0)-A(Z)\|_1\ll_{a,S}M/\log^a M.
$$

首步对两个负部沿用同一效应再取上确界。这个误差与寄存器维数无关，允许针对 $M$ 选编码。若给每个 $t\in[\log_2j,\log_2(j+1))$ 指定一份状态，取该段均匀平均作 $\rho_j$ 也成立。不能随两张表分别更换编码，也不能直接给归一化后的 $\Delta_D$ 套同一个误差，两个 $W_D$ 的主项之比趋于 $9/16$。

本篇未假设能免费制备最优态或实现依赖整表的测量。高维矩阵判据仍需真实的算术输入。全部新增推论待独立复核，未作 Lean 验证。
