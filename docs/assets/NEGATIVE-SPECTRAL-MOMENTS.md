# 用有限个谱矩估计负部，精确跳过零特征值

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-n)　·　[12　稀疏均值与负谱估计](../INDEX.md#t12)

2026-12-16 · [数学资产库](../MATH-ASSETS.md) · [莫比乌斯分组负谱](../research-quantum/QUANTUM-MOBIUS.md) · [匹配下界](SPECTRAL-MOMENT-LIMITS.md)

[第七轮的切比雪夫截断](../research-quantum/QUANTUM-MOBIUS.md)给出负部的一致误差。若许多组恰好消零，或零附近的非零谱很少，可把误差集中到这些少量非零位置。下文给两种用法，一种只需已给出的矩和确知消零的质量，另一种使用近零非零质量的上界。均为纸面推导。

## 1. 一侧逼近和测量误差

令 $\nu$ 是 $[-1,1]$ 上的概率测度，$T_j(\cos t)=\cos(jt)$，已给 $m_j=\int T_j\,d\nu$。目标为 $A=\int f\,d\nu$，其中 $f(x)=(-x)_+$。取整数 $s,n\ge2$。存在次数至多 $d=s(n-1)+1$ 的显式多项式 $p$，满足 $p(0)=0$ 及

$$
\boxed{\displaystyle
 0\le f(x)-p(x)\le
 |x|\min\{1,C_s(n|x|)^{1-2s}\},\qquad
 \sum_{j=0}^d |[T_j]p|\le\tfrac12+\tfrac2\pi .}\tag{1}
$$

零点按连续值理解。$[T_j]$ 表示相应基系数。每个读数绝对误差不超过 $\epsilon$ 时，用这些系数还原积分的误差至多 $(1/2+2/\pi)\epsilon$，允许误差完全相关。

**构造。** 在圆周归一化测度 $dt/(2\pi)$ 上令

$$
K(t)=Z^{-1}\left(\frac{\sin(nt/2)}{n\sin(t/2)}\right)^{2s},
 \qquad \int K=1,\quad
 S(\theta)=\big(K*\operatorname{sgn}(\sin(\cdot))\big)(\theta).
$$

这里用[杰克逊核的幂次构造](https://www.cambridge.org/core/services/aop-cambridge-core/content/view/31A55934A5A0875A1B3C52AA735430A6/9781108428750c1_1-35.pdf/approximation_of_univariate_functions.pdf#page=11)。先平滑符号，再乘回 $x=\sin\theta$。定义 $p(x)=x(S(\theta)-1)/2$。因为 $|S|\le1$，这是下界，允许在正半轴取负值。符号改变需要圆周位移至少 $\arcsin|x|\ge|x|$。因此误差至多 $|x|$ 乘 $K$ 在 $|t|\ge |x|$ 上的质量，取 $|t|\le\pi$。在 $|t|\le1/n$，未归一化的核至少为 $(2/\pi)^{2s}$，在其余处至多为 $(\pi/(n|t|))^{2s}$。积分可取 $C_s=\pi^{2s}(\pi/2)^{2s}/(2s-1)$。

令 $a_j=\int K(t)\cos(jt)\,dt/(2\pi)$，其中积分区间为 $[-\pi,\pi]$。由有限几何和，平方核的系数为非负对称三角列，故 $a_0=1$，$a_j$ 在 $j\ge0$ 非负不增，超过 $s(n-1)$ 为零。这里用了对称非负单峰列的卷积仍单峰，将每列写成若干中心整数区间指示的非负组合，对两个区间数交长即可。

设 $b_j=a_j/j$（正奇数 $j$）。直接积分方波的正弦系数，在乘 $x$ 后将 $\cos(2k\theta)=(-1)^k T_{2k}(x)$ 代入，得到有限式

$$
p(x)=-x/2+\frac1\pi\left(b_1+
       \sum_{k\ge1}(-1)^k(b_{2k+1}-b_{2k-1})T_{2k}(x)\right).
$$

这证明定义与 $\theta$ 的选择无关，也给出次数和系数界，后一界来自望远镜求和。

## 2. 只用同一份矩表验算上界

设已独立确认 $\nu(\{0\})\ge z_0$，没有信息时取 0。对 $0<a\le1$ 取 $m=\lfloor1/a\rfloor$，令

$$
H_m(x)=\left(\frac{\sin(m\theta)}{m\sin\theta}\right)^2
 =\frac1{m^2}\left(m+2\sum_{k=1}^{m-1}(m-k)(-1)^k T_{2k}(x)\right).
$$

$H_m(0)=1$，非负且切比雪夫系数绝对值和为 1。若 $|x|\le a$，取 $|\theta|=\arcsin|x|$，则 $m|\theta|\le\pi/2$，故 $H_m\ge4/\pi^2$。因此

$$
\nu(0<|x|\le a)\le U(a):=
 \min\left\{1,\frac{\pi^2}{4}\left(\int H_m\,d\nu-z_0\right)\right\}. \tag{2}
$$

有读数误差时，用估计积分加 $\epsilon$ 代入右边。若出现负上界，说明给定的误差保证与 $z_0$ 或矩表不兼容。

置 $J=\lceil\log_2 n\rceil$，$a_j'=\min(1,2^j/n)$，$E_0=1/n$，$E_j=a_j'\min(1,C_s 2^{(1-2s)(j-1)})$（$j\ge1$）。先取 $(0,1/n]$，再取相邻半径之间的各层，式 (1) 对每层都给出误差上界 $E_j$。于是

$$
\boxed{\displaystyle \int p\,d\nu\le A\le \int p\,d\nu+
                         \sum_{j=0}^J E_j U(a_j').} \tag{3}
$$

各层使用包含它的整段质量上界，允许多算。$H_m$ 最高只到 $2n-2$ 次，已在 $d$ 以内。若 $\int p$ 也由有误差读数得到，两端分别向外扩张式 (1) 给的读数误差。$\sum E_j=O_s(1/n)$，因此上界的额外读数误差也受控。已知零质量可来自被补入的空地址或独立证明的整组抵消。只知道某条单项消去，不能把整组计入 $z_0$。

## 3. 非零小谱的幂次界

若某些固定 $\alpha\ge0,C>0$ 满足

$$
\nu(0<|x|\le a)\le C a^\alpha\qquad(0<a\le1),
$$

在上面逐层证明中直接用 $C(a_j')^\alpha$ 替换 $U(a_j')$。选 $2s>\alpha+2$，几何级数收敛，得到

$$
\boxed{\displaystyle
  0\le A-\int p\,d\nu\ll_{\alpha,s,C} n^{-1-\alpha}.}\tag{4}
$$

允许在 0 有任意大的原子，式 (4) 不要求知道它的大小。$\alpha=0$ 给通常的一次倒数界。[下界篇](SPECTRAL-MOMENT-LIMITS.md)证明即使允许非线性处理全部已给矩，也无法在这类测度上统一改善阶数。

## 4. 对本项目负谱的含义

按[原构造第 2 节](../research-quantum/QUANTUM-MOBIUS.md)，此处改用 $T_s^{\rm grp}$ 表示余因子组的有符号和，避免与多项式下标混同。写

$$
x_s=T_s^{\rm grp}/B_s,\quad B=\sum_sB_s,\quad
 \nu=\sum_s(B_s/B)\,\delta_{x_s},\qquad N_S=B A .
$$

给定实际矩表后，可把 (3) 的右端乘 $B$ 与目标 $M$ 直接比较。若已另外证明 (4) 的假设且 $C$ 与 $M$ 无关，为把截断误差控制到 $\delta M$，最高次数取 $O((B/(\delta M))^{1/(1+\alpha)})$ 即可，单个矩精度取充分小的常数倍 $\delta M/B$。固定分组素集时 $B\asymp M\log^3 M$。

**未证输入。** 没有证明真实余因子组满足任何固定 $\alpha>0$ 的上述界。若大量非零值随 $M$ 一起向零集中，常数可能发散。这里控制给定矩的截断与噪声，不等同于生成矩表所需的相干调用次数，更不能由逼近精度推出 $N_S\le M$。
