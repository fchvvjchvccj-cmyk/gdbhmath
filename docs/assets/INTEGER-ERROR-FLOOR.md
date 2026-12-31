# 恢复连续区间里的整数，允许犯错与要求精确的代价

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-i)　·　[11　小模数识别与查询下界](../INDEX.md#t11)

2026-12-16 · [数学资产库](../MATH-ASSETS.md) · [整数恢复的有界错误首项](REMAINDER-IDENTIFICATION.md) · [振幅的字符展开](COHERENT-REMAINDERS.md)

前篇只要成功概率达到 $2/3$。这里要求在已知的 $X$ 个连续整数上恢复同一隐藏整数，并考察错误率趋零的速度。**当 $H=\lfloor(\log X)^B\rfloor$、$B>1$ 时，零错误量子查询的首项与经典相同。** 下面的证明对自适应相干算法有效，只计最坏查询次数。这里零错误要求总能给出正确答案，不允许另报“不知道”。纸面推导，待复核。

## 1. 频率空隙给出平均错误下界

允许模数 $d\le H$，至多查询 $t$ 次。置 $D=H^t$，令 $\epsilon$ 为均匀整数先验下的平均错误率。存在绝对常数 $c,c'>0$，对充分大的 $X$，有

$$
\boxed{\sqrt X\le D\le cX/\log X\quad\Longrightarrow\quad
\epsilon\ge c'\frac{X}{D^2\log X}.}
\tag{1}
$$

只要所有振幅频率的最简分母不超过 $D$，以下证明都成立。若 $D<\sqrt X$ 可将该上限放宽到 $\lceil\sqrt X\rceil$，也可用前篇的维数界。区间起点平移吸收到系数中，令 $0\le q<X$。由[字符展开式 (1)](COHERENT-REMAINDERS.md)有

$$
\psi_q=\sum_{\alpha\in F}e(q\alpha)v_\alpha,\qquad
e(x)=\exp(2\pi i x),\quad |F|\le D^2,\quad
\sum_\alpha\|v_\alpha\|^2=1 .
$$

频率按模 1 合并。最后一个等式将逐点范数 1 在整个公周期上平均。可以把测量改成读一个正交标签寄存器，具体是把态映到各测量算子平方根作用后的直和。这是等距映射，保留所有上述性质。

### 留出一批无法接近的格点

设 $A$ 是充分大的绝对常数，$B_0=\lfloor X/(A D\log X)\rfloor$。先取 $A$，再取 $c$ 使 $B_0\ge2$。对每个最简分数 $a/b\bmod 1$，$1\le b\le B_0$，保留它右侧的圆弧

$$
\left[\frac ab+\frac1{3bD},\,\frac ab+\frac2{3bD}\right].
$$

任一不同的分母至多 $D$ 的分数到 $a/b$ 的圆周距离至少 $1/(bD)$，故整弧到 $F$ 的距离至少 $1/(3bD)$。各弧彼此不交，因为下一起点分数与本起点分数相隔至少 $1/(bB_0)$，且 $B_0\le D$。每弧含 $\gg X/(bD)$ 个格点 $\theta=k/X$。合计所得格点集 $\mathcal H$ 满足

$$
|\mathcal H|\gg \frac X D\sum_{b\le B_0}\frac{\varphi(b)}b
\gg\frac{X B_0}D\gg\frac{X^2}{D^2\log X}.
\tag{2}
$$

中间的下界可直接数互素对。在 $[1,B_0]^2$ 内，非互素对至多 $B_0^2\sum_{n\ge2}n^{-2}$，这个级数小于 1。由对称性取上三角，再除以 $B_0$ 即得。

### 在整数区间内加窗

构造 $0\le w_q\le3$，支撑在 $0\le q<X$，$\sum w_q=X$。令 $l=\lceil10\log X\rceil$，将一个长度 $\lfloor X/2\rfloor$ 和 $l$ 个长度 $h=\lfloor X/(3l)\rfloor$ 的离散均匀概率列卷积后乘 $X$，各列都从 0 开始。支撑长度和最大值满足要求。在 $\|\beta\|_{\mathbb R/\mathbb Z}\ge A\log X/(3X)$ 处，每个短列的傅里叶模至多 $1/(2h\|\beta\|_{\mathbb R/\mathbb Z})\le1/2$。故

$$
\left|\sum_q w_q e(q\beta)\right|\le X2^{-l}\le X^{-5}.
$$

对向量列定义 $W_\theta(z)=X^{-1/2}\sum_q w_q e(-q\theta)z_q$。由频率距离及 $\sum_\alpha\|v_\alpha\|\le D$，每个 $\theta\in\mathcal H$ 都满足 $\|W_\theta(\psi)\|\le X^{-11/2}D$。

### 猜对的分量不能在这些方向消失

令 $\xi_q$ 为 $\psi_q$ 投到标签 $q$ 上的分量，$\eta_q=\psi_q-\xi_q$，故 $\sum_q\|\eta_q\|^2=X\epsilon$。不同 $\xi_q$ 两两正交，因而对所有 $\theta$，

$$
\|W_\theta(\xi)\|^2=X^{-1}\sum_q w_q^2\|\xi_q\|^2
\ge 1-9\epsilon .
$$

这里 $\sum w_q^2\ge X$。若 $\epsilon\le1/18$，由三角不等式，每个空隙格点都有 $\|W_\theta(\eta)\|\ge1/2$。Parseval 给出

$$
\tfrac14|\mathcal H|\le\sum_{k=0}^{X-1}\|W_{k/X}(\eta)\|^2
=\sum_q w_q^2\|\eta_q\|^2\le9X\epsilon.
$$

结合 (2) 得 (1)。较大错误率自动满足调小常数后的结论。这里用了连续区间的全部输入，不能跳过中间缺少的整数。

## 2. 两个推论

- **精确恢复。** 必须 $H^t\gg X/\log X$。在 $H=\lfloor L^B\rfloor$、$L=\log X$、$B>1$ 时，得到 $t\ge (1-o(1))L/(B\log L)$。用[前篇第 2 节](REMAINDER-IDENTIFICATION.md)的不同大素数和中国剩余定理，经典查询就达到同一首项。有界错误的量子首项为 $L/((2B-1)\log L)$。两个要求在这个模型中确实不同。
- **固定次数的高精度。** 固定 $t\ge1$，$H=\lfloor X^\alpha\rfloor$，$1/2<t\alpha<1$。设最小最坏错误为 $\epsilon_*$。由 (1) 与[前篇式 (3)、(4)](REMAINDER-IDENTIFICATION.md)的素数子集叠加和平方根测量，

$$
\frac{X^{1-2t\alpha}}{\log X}\ll\epsilon_*
  \ll_{t,\alpha} X^{1-2t\alpha}(\log X)^t.
$$

  故 $\epsilon_*=X^{1-2t\alpha+o(1)}$。对数因子尚未配齐。平均错误的最优指数也相同。

## 3. 并行查询还有更直接的精确障碍

若全部查询同时发出，中间无依赖回答的混合，则在共同特征基中，态内积是某个频率概率测度 $\nu$ 的傅里叶系数。精确恢复要求前 $X-1$ 个非零系数全为零。于是所有次数至多 $X-1$ 的三角多项式在 $\nu$ 下积分与均匀积分相同。

若 $D<X$，频率支撑避开 $(0,1/D)$。在其中取一个中心为 $c_0$、长度 $\ell$ 严格介于 $1/X$ 和 $1/D$ 的弧。令 $y=x-c_0$，取

$$
P(y)=\sum_{j=1}^{X-1}\sin(j\pi/X)e((j-1)y),\qquad
Q(x)=(\cos(2\pi y)-\cos(\pi\ell))|P(y)|^2.
$$

$Q$ 次数至多 $X-1$，在支撑上非正。但均匀积分为 $(\cos(\pi/X)-\cos(\pi\ell))\int|P|^2>0$，因相邻正弦系数的半和等于中间系数乘 $\cos(\pi/X)$，两端补零。这就矛盾。因此并行精确恢复要求 $H^t\ge X$，特别地一次查询必须允许 $H\ge X$。一般交错查询的不同频率系数向量未必正交，所以第 1 节另作证明。

**适用范围。** 以上结论只论完整整数识别。不能直接用于素性判别、稀疏候选集或寻找一对哥德巴赫分拆。
