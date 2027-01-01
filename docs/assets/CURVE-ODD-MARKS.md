# 指数大于 $5/2$ 的实幂和，带圆周读数的平移格

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-c)　·　[曲线等和、局部幂和与多线性映射](../contents/2027-01-01.md#area-2)

2027-01-01 · [总览](CURVE-TOOLS.md) · [奇数项设定](CURVE-ODD.md) · [格点的整数实现](CURVE-ODD-ROUNDING.md) · [联合分布](CURVE-AFFINE-MARKS.md)

## 1　满足逼近条件的无理指数的分段公式

沿用[频率篇](CURVE-ODD-FREQUENCY.md)的项数、逼近条件和符号。即 $\theta>2$ 无理、$s=2l+1$，$|\lambda-p/q|\gg q^{-\mu}$ 对某个 $2\le\mu<9/4$ 成立，$\lambda=(\theta-2)/(l(\theta-1))$。充分项数见[基本设定第 1 节](CURVE-ODD.md)。求

$$
|\sum n_i^\theta-R|<\tau,\qquad X-Y<n_i\le X+Y,\qquad X=(R/s)^{1/\theta},
$$

其中 $\tau>0$ 固定，$n_i$ 为正整数，

$$
c=((\theta-1)l)^{-1/2},\qquad C=\sqrt{c/(l(4l-1))},\qquad
 Y=c\sqrt X+C X^{1/4}+A X^{1/6}.
$$

记 $E(Z,A)$ 为 $(0,Z]$ 内无解实目标的长度或无解正整数的个数，$A$ 为任意固定实数。则

$$
\boxed{\quad E(Z,A)=
 \left(\frac{\theta}{\theta-5/12}\,\mathcal H_\theta(A)+o(1)\right)
             Z(Z/s)^{-5/(12\theta)}.\quad}                             \tag{1}
$$

| 指数 | $\mathcal H_\theta$ | 需要计算的概率 |
| --- | --- | --- |
| $2<\theta<13/6$ | [频率篇的 $\mathcal F$](CURVE-ODD-FREQUENCY.md) | 连续约束本身是否还可行。 |
| $13/6<\theta<5/2$ | [平移格篇的 $\mathcal G$](CURVE-ODD-LATTICE.md) | 同一个平面格的两份平移是否都没有点落在抛物线之间。 |
| $\theta>5/2$ | 本篇的 $\mathcal J$，定义见 (3) | 同一格子上的点还要使圆周读数落在一个区间。 |

在本篇第三行，对每个有限实数 $A$，用同一组参数计算另外两行的函数，有

$$
\mathcal J(A)>\mathcal G(A)>\mathcal F(A),\qquad
 \mathcal J(A)\sim\frac{I_l}{\pi^2 c C R_l A}\quad(A\to+\infty).        \tag{2}
$$

常数 $I_l,R_l$ 见[方向宽度公式](CURVE-ODD-TAIL.md)。第一行的系数可能为零，后二行恒正。$\theta=13/6,5/2$ 不在本文假设内。这里没有主张有理指数也能用本表。

## 2　定义 $\mathcal J$

写 $D_s=\frac{\theta-2}{3}\frac{s-2}{\sqrt{s(s-1)}}((\theta-1)/2)^{-3/2}$。
固定 $v,x$，令

$$
z_*=A+cv/2-Cx/2,\qquad H=\frac{4l-1}{3l}z_* .
$$

取[取整篇 (2)、(3)、(11)](CURVE-ODD-ROUNDING.md)定义的 $h,u,\Delta,\mathcal I,\mathcal D$，仅用其极限坐标。考虑三维实区域

$$
\mathcal B=\left\{(y/2,p/2,w):
    0\le h\le H,\quad 0\le u\le m h^2,\quad
    -\Delta w-\mathcal D(y,p)\in\mathcal I(y,p)
              \right\}.
$$

$H<0$ 时取空集。先取平面余体积 1 的 Haar 格子 $\mathcal L$，再取其均匀随机字符 $b_{\rm 读}:\mathcal L\to\mathbb T$，按[共同线性读数](CURVE-AFFINE-MARKS.md)第 1 节构造 $\widetilde{\mathcal L}$。这是包含 $(0,0,1)$ 为本原向量的三维格子，余体积为 1。写 $\pi$ 为模此格子的投影，体积用归一化测度。定义

$$
\begin{aligned}
 \mathcal P(A,v,x)&=\mathbb E_{\mathcal L,b_{\rm 读}}
                       (1-|\pi\mathcal B|)^2,\\
 \mathcal J(A)&=\int_0^1\int_{v>-(u_0/D_s)^{2/3}}\int_{x<0}
                       \mathcal P(A,v,x)\,dx\,dv\,du_0 .
 \end{aligned}                                                        \tag{3}
$$

平方仍然在平均之内。这里的 $u_0$ 已折成到 $2\mathbb Z$ 的距离，和小组方差 $u$ 无关。

区域定义只用有限个实多项式约束及端点。固定 $y,p$ 后求 $\mathcal I$，$Y$ 组固定落在上界的个数，其余坐标至多两个不同内值，由一二矩解出。$Z$ 组也至多两个不同内值，只需一阶和与两根之和 $-2l d'$。相等重数和全相等的情形见[偶数项的极值计算](CURVE-THIRD-ARITHMETIC.md)第 5 节。可对每个给定格点单独做这两次有限枚举。

## 3　从局部判据到计数

限制在 $v,x$ 的紧矩形。$x>0$ 时已可用小分支，$x<0$ 时只需考虑取整篇的大分支和相邻整数和 $M$。前者的必要性、严格充分性分别由[取整篇第 3、4 节](CURVE-ODD-ROUNDING.md)证明。$\mathcal B$ 的投影在平面上与[平移格篇第 3 节](CURVE-ODD-LATTICE.md)的 $\mathcal K/2$ 相同。平面边界是零测集，内部每根竖线只有两个端点。严格与非严格条件之差零测。这些集合可测，例如可将 (3) 中的实表直接连同 $y,p$ 一起取紧集，再投影。严格条件用可数个带正余量的紧集覆盖。取模后仍是零测差集。

给定格子和字符，两个平移独立均匀。于是由[四种速度的联合分布](CURVE-AFFINE-MARKS.md)和取整判据，两者同时无解的概率为 (3) 的被积量。这里不能把大目标的两支和每个点的读数看作各自独立。判据的极限使用也可直接按序列验证。局部选格基后，有界域中只能出现有限个整数下标。可解序列必有一列候选收敛到闭条件，严格可解点可沿同一组下标实现。严格条件对参数开，因为在两组严格表上相关矩的雅可比满秩。边界零测，故可在弱极限下用这对开闭条件夹住可解事件。

另一整数和 $M$ 的限制照[基本设定 (2)](CURVE-ODD.md)独立给出 $v>-(u_0/D_s)^{2/3}$。盒外部分使用[频率篇式 (6)](CURVE-ODD-FREQUENCY.md)的分母估计。在 $|v|+|x|>R'$ 时，归一化贡献的上极限是 $O(1/R')$，因为该证明在大余量下已用相应阶的局部极限保证整数实现。对 $M$ 求和时，每项按 $\theta(M/s)^{\theta-1-5/12}$ 加权，这和[平移格篇第 5 节](CURVE-ODD-LATTICE.md)完全相同，遂得 (1)。

## 4　第三维严格增加无解概率，远处仍由同一个宽度常数控制

记 $P_l$ 为[平面漏点概率](CURVE-ODD-LATTICE.md)式 (1)，在非正参数取 1。令

$$
z_1=\frac{l-1}{4l-1}(2\Delta/3)^{1/3}.
$$

则

$$
P_l(z_*)\le\mathcal P(A,v,x)\le P_l(z_*-z_1).                         \tag{4}
$$

左边只丢掉竖直限制。对右边，在 $Z$ 表中取 $(k/2,k/2,-k,0,\ldots,0)$ 及其负表，平方和相同，三次和相差 $3k^3/2$。因此只要 $H-h\ge(4l-1)z_1/(3l)$，区间 $\mathcal I$ 已覆盖整个周期。将平面区域截到这个 $h$，作相同的平移和去线性项，所得面积缩放由 $z_*-z_1$ 给出。两支使用同一个变换，Haar 分布保持，故有右侧。

$z_*>0$ 时左边严格小于中间。详细地，在平面端点 $h=H,\ u=mH^2$，$Z$ 表全零，$Y$ 表只有一个排列类，故 $\mathcal I$ 宽度为零。由可行表的紧性，在足够小的邻域中宽度至多 $\Delta/2$。这个点也是平面区域的暴露点。确实以 $h$ 作横坐标，下边界是严格凹二次函数，在端点 $H$ 加适当的线性项可令它的函数值严格低于另一端点。用平行于对应支撑线的一族直线，取线距大于整个区域的法向宽度，线上点距取其倒数。取第一份平移使仅一条线切进这个邻域，线段短于点距且恰有一个点在严格内部。第二份平移可使全部平行线在区域外。这些条件对格子及平移的小扰动仍成立，故有正概率。第一份的单点读数仍均匀，所以两份同时无解的概率严格增加。

对 (4) 积分，得到

$$
\mathcal G(A)<\mathcal J(A)\le\mathcal G(A-z_1).
$$

严格性因为可取正测度的 $v,x$ 使 $z_*>0$。这也证明绝对收敛。由[方向宽度式 (3)](CURVE-ODD-TAIL.md)即得 (2)。因此在固定 $A$ 时少一层算术条件会改变常数，而在 $A\to+\infty$ 的主项中这项影响消失。令 $A$ 与目标一起变化仍须另用[分母带证明](CURVE-ODD-BANDS.md)。
