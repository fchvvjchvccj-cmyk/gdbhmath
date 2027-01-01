# 全覆盖尺度上的例外数不一定有单一主项系数

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-c)　·　[曲线等和、局部幂和与多线性映射](../contents/2027-01-01.md#area-2)

2027-01-01 · [全覆盖阈值](CURVE-ODD-EXTREMES.md) · [较窄区间的例外量](CURVE-ODD-BANDS.md)

## 1　分母决定一段段互不相交的例外区间

沿用[奇数项设定](CURVE-ODD.md)。本篇固定无理 $\theta>17/8$、$s=2l+1$，假设 $\lambda=(\theta-2)/(l(\theta-1))$ 满足 $|\lambda-p/q|\gg q^{-2}$，取

$$
\rho=L^{-1/4},\qquad Y=c\sqrt X+CL+A X^{3/16},\qquad A>0 .
$$

记 $L_Z=(Z/s)^{1/(4\theta)},\ d_*=4\theta-7/4$，$E(Z,A)$ 为实目标的无解长度或整数目标的无解个数。本篇的结论是，对任何 $0<A<A_*$，有

$$
\boxed{\quad 0\le
 \liminf_{Z\to\infty}\frac{E(Z,A)}{Z L_Z^{-7/4}}
 \ <\ \limsup_{Z\to\infty}\frac{E(Z,A)}{Z L_Z^{-7/4}}<\infty .\quad}    \tag{1}
$$

$A_*$ 取[全覆盖公式 (1)](CURVE-ODD-EXTREMES.md)中的 $\beta=1/4,\zeta=0$。由假设，$\Omega_-=0$，$0<\Omega_+<\infty$。在第 3 节的一族参数下，能精确给出这整段极限值。

对上方的既约分数 $p/q>\lambda$，令

$$
L_q=\frac{\chi}{p/q-\lambda},\qquad
 r_q=\frac q{\sqrt{L_q}},\qquad
 w_q(L)=\frac{\chi-L(p/q-\lambda)}{\rho(L)}.
$$

下标 $q$ 还隐含分子 $p$。当 $L_q$ 大且 $r_q$ 有界时，分子必为 $\lceil q\lambda\rceil$。沿用[较窄区间第 3 节](CURVE-ODD-BANDS.md)的 $J(w,v,x)$，定义

$$
\mathcal H(r,w)=\int_{v>0,\ x<0}(1-rJ(w,v,x)/2)_+^2\,dx\,dv,\qquad
 \mathcal C(r)=\int_{\mathbb R}\mathcal H(r,w)\,dw .                      \tag{2}
$$

**定位。** 对所有充分大的无解目标，必有

$$
|t|+|\xi|\ll\rho,\qquad L_M=L_q(1+O(\rho(L_q))),\quad
 0<r_{\min}\le r_q\le r_{\max},\qquad |w_q(L_M)|\ll1                   \tag{3}
$$

且分数唯一。事实上[较窄区间式 (3)](CURVE-ODD-BANDS.md)的证明只需 $\rho/\epsilon\to\infty,\ L^{-d}=o(\rho^2)$ 及小分支的旋转估计。由 $q\gg\sqrt L$ 与 $q\ll h^{-2},\ h\ge\rho$，得到 $q\asymp\sqrt L,\ h\asymp\rho$，所以 (3) 成立。对任意固定 $r_{\max}$，在 $P\le L_q\le2P$ 内，这些分数都距 $\lambda$ 为 $O(1/P)$，两两间距至少为常数倍的 $1/P$。故只有有界多个中心，且在 $L$ 轴上相隔至少常数倍的 $P$。这说明长度为 $O(P^{3/4})$ 的区间不相交。端点附近可把固定比例段稍微扩大再用同一估计。

## 2　一个完整区间和一个不完整区间

对 $r$ 处在正紧集内，$\mathcal H$ 连续，且在 $w$ 上支撑于统一的紧区间。事实上[最小振幅公式](CURVE-ODD.md)给出
$J\ge K_{\rm osc}(A+cv/2-Cx/2)^2$，故积分中 $v,x$ 有界，而 $|w|\to\infty$ 使线性项的振幅趋于无穷。并且

$$
\mathcal C(r)>0\quad\Longleftrightarrow\quad r K_{\rm osc} A^2<2.      \tag{4}
$$

因为若严格小于，在 $v>0,\ x<0$ 充分接近零时仍可选取 $w$ 使 $J$ 小于 $2/r$。

在 (3) 的一个区间，若 $w_q(L_Z)\to w_*$ 且 $L_Z/L_q\to1$，则该区间从左端起到 $Z$ 的贡献为

$$
\frac{4s\theta}{\chi} L_q^{d_*}
    \left(\int_{w_*}^\infty\mathcal H(r_q,w)\,dw+o(1)\right).            \tag{5}
$$

$w_*=-\infty$ 给出完整区间，$w_*=+\infty$ 给出零。区间取 $|w|\le B$，其中 $B$ 足够大，既包括 (3) 又包括积分支撑。为证明 (5)，按[较窄区间式 (5)](CURVE-ODD-BANDS.md)，每个 $M$ 的权重为 $\theta L_M^{4\theta-5}\rho(L_M)^2$。该式的紧集证明适用于此处，因为 $q\asymp \sqrt L$，$q\rho\to\infty,\ qL^{-d}\to0$，两支余数等分布且格点舍入误差可用平方和吸收。把 $w$ 取为变量，$dM=4s L_M^3\,dL_M$，$|dL_M/dw|\sim L_q\rho(L_q)/\chi$。所以可按 $w$ 作黎曼和，权重合为 $4s\theta L_q^{4\theta-1}\rho(L_q)^3/\chi$，得到 (5)。$v,x$ 的坐标轴在积分中零测，单个不完整 $M$ 段可忽略。对每个固定 $r$ 紧集，误差一致，取收敛子列即可。

每个二进段的总量因而为 $O(P^{d_*})$。若 $A<A_*$，有无穷多个上方逼近满足 $r_q K_{\rm osc} A^2$ 与 2 保持固定的正间距且小于 2，这正是 $A_*^2=2\sqrt\chi\,\Omega_+/K_{\rm osc}$。由 (4)、(5) 得正规化的上极限为正。再从这样的中心向右走一个固定比例，避开下一中心，分子不变而分母至少乘一个固定的大于 1 的数。这给出两个不同的极限值，证明 (1)。这里可沿相应完整区间的右端取正规化值的收敛子列，其极限严格为正，因而即使早期区间也有贡献，结论仍然成立。

## 3　所有连分数位相同的显式族

取[全覆盖篇第 6 节](CURVE-ODD-EXTREMES.md)的族

$$
\lambda=[0;N,N,\ldots],\qquad D=\sqrt{N^2+4},\quad
 \Phi=(N+D)/2,\quad r_*=(\chi D)^{-1/2},\quad
 A_*=\sqrt{2/(r_* K_{\rm osc})}.
$$

取满足 $2^{-1/4}A_*<A<A_*$ 的系数。则

$$
\boxed{\begin{aligned}
 \liminf_{Z\to\infty}\frac{E(Z,A)}{Z L_Z^{-7/4}}
   &=\frac{4\theta\,\mathcal C(r_*)}{\chi(\Phi^{4d_*}-1)},\\
 \limsup_{Z\to\infty}\frac{E(Z,A)}{Z L_Z^{-7/4}}
   &=\frac{4\theta\,\mathcal C(r_*)}{\chi(1-\Phi^{-4d_*})}.
 \end{aligned}}                                                       \tag{6}
$$

两端之间的所有值都是子列极限。$Z$ 限于正整数时同样成立。

**为何只剩一个模长。** 在 (3) 的上方逼近处

$$
n=p^2+Npq-q^2=q^2(p/q-\lambda)(p/q+\Phi)\in\mathbb Z_{>0},
 \qquad r_q=\sqrt{n/(\chi D)}+o(1).
$$

$n$ 有界。$n\ge2$ 时 $r_q K_{\rm osc} A^2$ 在极限中严格超过 2。端点篇式 (8) 及两支的严格实现就排除了这些分数。详细地说，若仍有无解序列，按 (3) 可取 $v,x,w$ 收敛，$v\ge0,x\le0$，两支振幅均严格大于周期，矛盾。

$n=1$ 的正整数解恰为递推 $(p,q)\mapsto(q,p+Nq)$ 从 $(0,1)$ 出发走奇数步得到的收敛分数。递推翻转 $n$ 的符号。反向看，$|n|=1,\ p>0$ 时 $Np\le q<(N+1)p$（此处 $N>l\ge21$），否则范数的绝对值超过 1。逆步 $(q-Np,p)$ 保持非负并降低分母，终点为 $(0,1)$。由特征根 $\Phi,-1/\Phi$，上方相邻两次的分母比趋于 $\Phi^2$，中心 $L_q$ 的比趋于 $\Phi^4$。同时 $r_q\to r_*$。因此在第 $j$ 个中心附近，按 $s L_q^{d_*}$ 归一化后，以往所有区间的贡献趋于

$$
\frac{4\theta}{\chi}\mathcal C(r_*)\sum_{k\ge1}\Phi^{-4k d_*} .
$$

先截断到有限多项，其余用几何级数控制。加上当前带的 (5)，即给 (6) 的两个端点。带内正规化分母只变相对 $o(1)$，带外分子恒定。相邻两带之间分母连续变化，取整的相对误差也趋零，得到全部中间值。

## 4　常数只要算两个一维原函数

令 $a=a_l$，$H=r_* b m D_0^2$，$w_a(s_0)$ 用[方向宽度式 (2)](CURVE-ODD-TAIL.md)的函数。由[分母带第 5 节](CURVE-ODD-BANDS.md)的变量代换，

$$
\mathcal C(r_*)=\frac{4bmD_0}{lc C}
 \int_{\mathbb R}\int_A^\infty z(z-A)(1-H w_a(s_0)z^2)_+^2\,dz\,ds_0 .  \tag{7}
$$

有贡献当且仅当 $w_a(s_0)<W=1/(HA^2)$。写 $U=(H w_a(s_0))^{-1/2}$，内层积分为

$$
\frac{8U^3}{105}-\frac{AU^2}{6}+\frac{A^3}{6}
       -\frac{A^5}{10 U^2}+\frac{A^7}{42 U^4}.
$$

因 $a>2$ 且 $(a+1)^2/(4a)<W<\sqrt2(a+1)^2/(4a)<a$，只需宽度函数中间两段。第一段取 $t=(2a-s_0)/(2\sqrt a)$，反向积分，第二段取 $t=s_0/(2\sqrt a)$。两段都要乘 $2\sqrt a$。

| 宽度 $w$ | $t$ 的区间 | $w^{-3/2},w^{-1},1,w,w^2$ 的原函数 |
| --- | --- | --- |
| $1+t^2$ | $[(a-1)/(2\sqrt a),\sqrt{W-1}]$ | $t/\sqrt{1+t^2},\ \arctan t,\ t,\ t+t^3/3,\ t+2t^3/3+t^5/5$ |
| $t^2$ | $[(a+1)/(2\sqrt a),\sqrt W]$ | $-1/(2t^2),\ -1/t,\ t,\ t^3/3,\ t^5/5$ |

有理区间程序按这张表计算。特别是 $s=43,\ N=150,\ A=1/4$ 满足 (6) 的条件。此时 $A X^{3/16}$ 的计数有不同的上下极限，而 $X^{1/6}$ 尺度仍有[单一主项](CURVE-ODD-FREQUENCY.md)。

在这个例子，$ZL_Z^{-7/4}$ 归一化后，两个极限由区间计算程序给出如下包围。

$$
\begin{aligned}
  5.864898006761956441\cdot10^{-62}
      &\le\liminf\le 5.864898006761956442\cdot10^{-62},\\
  0.06898274390792827062
      &\le\limsup\le 0.06898274390792827063 .
 \end{aligned}
$$

两者的比约为 $8.502\cdot10^{-61}$。它只取决于式 (6) 的 $\Phi^{-4d_*}$。很长一段内看不到新例外与总量仍在按幂次增长可以同时发生。
