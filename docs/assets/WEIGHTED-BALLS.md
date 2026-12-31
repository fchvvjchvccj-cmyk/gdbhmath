# 未知误差半径的欧氏联合恢复

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-w)　·　[C98　测量设计与统一恢复](../five-research/C.md#c98)

[任意范数的固定半径锐界](BALL-TESTS.md) · [相对差值的锐界](SHORT-CYCLES.md) · [欧氏成功率与实际解码](JOINT-RAYS.md) · [相容输出的逐坐标版本](PROPER-RECOVERY.md)

给定同一个读数，它可能由几种不同的真值产生，各自允许的误差还可能相差很远。如果只检查每两份解释，二维欧氏联合误差的必要放大倍数最多还要乘 $2/\sqrt3$。检查到三份时，二维问题就完全解决了。以下结果同时适用于不同半径、半径为零的解释和无限多个可能真值。文末给出相同的一组有理线性测量，使每一级的界都取到。

## 1　结论和适用范围

一个解释给出目标点 $y_i$ 及尺度 $r_i\ge0$，都允许随解释变化。输出必须属于同一个有限维仿射欧氏空间，所有 $y_i$ 都在其中。给定非空族 $I$，定义

$$
R(I)=\inf\{L\ge0:\ \exists c,\ \forall i\in I,\ \|c-y_i\|_2\le Lr_i\},
 \qquad R_k(I)=\sup_{0<|J|\le k,\ J\subseteq I}R(J).
$$

不可行时取 $+\infty$。有限上界必能取到，由任一球的紧性和闭性可知。若允许的输出是包含所有 $y_i$ 的闭凸集，将中心作正交投影不会增大误差。

**定理 1**　任意 $2\le k\le h$ 都有

$$
R_h\ \le\ C_{h,k} R_k,\qquad
 C_{h,k}=\sqrt{\frac{(h-1)k}{h(k-1)}}.                       \tag{1}
$$

若目标仿射维数至多 $d\ge1$，则 $R=R_{d+1}$。当 $d=0$ 时 $R=0$。实 Hilbert 空间中即使没有维数界也有 $R\le\sqrt{k/(k-1)}R_k$，而且各常数最优。

等半径的对应常数见 [Henk 的广义 Jung 定理，定理 1](https://page.math.tu-berlin.de/~henk/preprints/henk%26a%20generalization%20of%20jung%27s%20theorem.pdf#page=2)。正半径可变、$k=2$ 的情形见 [Weighted persistent homology，定理 3.2](https://msp.org/involve/2019/12-5/involve-v12-n5-p07-s.pdf#page=6)。下面给出统一的删点证明，并跟踪不等式中的损失。这里不作首创性判断。

**用于成功率。** 设有一族带概率的标签。固定想保证成功的子族，每个实际读数各自引出它在此子族内的全部解释，空族不加条件。成功要求存在一个只依赖读数的共同输出，对子族内每张标签的所有解释同时达标。令 $S(L)$ 为可保证的最大概率质量，$S_k(L)$ 为对每个读数只查至多 $k$ 份解释时的相应值。有限标签时最大值存在。若目标仿射维数至多 $d$，$2\le k\le d+1$，则

$$
S_k(L/C_{d+1,k})\ \le\ S(L)\ \le\ S_k(L).                    \tag{2}
$$

这是横坐标上误差倍数的保证。成功概率本身可以跳变，不能以同一常数保证概率之比。该结论只用到读数所允许的目标点和误差半径，无须标签独立、均匀、线性测量或特定改写规则。它不覆盖非凸输出约束、一般损失或另加连续性要求的估计器。

## 2　一个支撑同时给出上下界

先看有限个解释。如果有零半径，中心被钉在对应目标点上。不同零半径中心使 $R_2=+\infty$，否则 $R=R_2$。以下设半径均正且 $R>0$。

设 $c$ 为一个最优中心。它在活跃点 $\|y_i-c\|=Rr_i$ 的凸包中。否则朝该凸包的最近点微移，所有活跃距离严格下降，其余约束尚有余量。删去仿射相关性，得到仿射独立的至多 $d+1$ 个活跃点及正权 $\lambda_i$，满足 $\sum\lambda_i=1$ 和 $c=\sum\lambda_i y_i$。对任意概率权重 $\alpha$ 及任意 $z$，有

$$
\sum_i\alpha_i\|y_i-z\|^2
 =\sum_{i<j}\alpha_i\alpha_j\|y_i-y_j\|^2+
       \left\|z-\sum_i\alpha_i y_i\right\|^2.
$$

代入可行中心得下界，再用 $\lambda$ 取等，故

$$
R^2=\max_{\alpha\ge0,\ \sum\alpha=1}
   \frac{\sum_{i<j}\alpha_i\alpha_j\|y_i-y_j\|^2}{\sum_i\alpha_i r_i^2}.       \tag{3}
$$

等式还给出中心唯一性。只保留支撑仍需原倍数。$R=0$ 时各点重合，一点即可。有限维无限族用任一固定闭球的紧性与有限交性质，得到 $R=R_{d+1}$。Hilbert 空间中每个有限子族先限制到其仿射包，再对 (1) 取 $h\to\infty$，在固定闭球内用弱紧性和闭凸集的弱闭性。

## 3　删去一份解释

只需证 $h\ge3$ 时 $R_{h-1}^2\ge(1-1/(h-1)^2)R_h^2$，然后连乘。逐个处理大小至多 $h$ 的有限子族即可。如果支撑少于 $h$，结论已成立。设恰好有 $h$ 个正权活跃点，记

$$
S=\sum_i\lambda_i r_i^2,\quad b_i=\frac{\lambda_i r_i^2}{S},
 \quad s_i=\frac{\lambda_i+b_i}{2},\quad t_i=\frac{\lambda_i-b_i}{2}.
$$

删去 $i$ 再把其余 $\lambda$ 归一化，用 (3) 可得

$$
\frac{R_{h-1}^2}{R_h^2}\ge
 1-\frac{\lambda_i b_i}{(1-\lambda_i)(1-b_i)}
 =1-\frac{s_i^2-t_i^2}{(1-s_i)^2-t_i^2}.                    \tag{4}
$$

具体地，把 $c$ 移到原点，剩余权的重心变成 $-\lambda_i y_i/(1-\lambda_i)$，从剩余二阶矩中扣除其模长平方即得。选 $s_i$ 最小的一项，便有 $s_i\le1/h<1/2$。此时所减的分数随 $t_i^2$ 递减，至多为 $s_i^2/(1-s_i)^2\le1/(h-1)^2$。证毕。

这给出了具体压缩操作。先找活跃支撑，删去 $s_i$ 最小者，对余下的解释重新求中心及支撑，直到至多 $k$ 份。返回的这 $k$ 份或更少的解释已经能证明原倍数的至少 $1/C_{h,k}$。压缩过程中中心可变。

## 4　接近上限时，半径和形状都受限制

**定理 2**　设有限族 $0<R_h<\infty$，$h\ge3$。若 $R_h>R_{h-1}$，取任一达到 $R_h$ 的 $h$ 元子族。其全部点构成正权支撑。定义

$$
\ell=\sqrt{1-R_{h-1}^2/R_h^2},\quad
 \delta=1-\frac{h\ell}{1+\ell},\quad
 x_i=\frac{y_i-c}{R_h\sqrt S}.
$$

则 $0<\ell\le1/(h-1)$，$0\le\delta<1$，且

$$
\frac{1-\delta}{h}\le s_i\le\frac{1-\delta}{h}+\delta,\qquad
 \sum_i t_i^2\le2\delta,\qquad
 \|x_i\|^2=\frac{r_i^2}{S}=\frac{b_i}{\lambda_i}.              \tag{5}
$$

特别地，$\max_i\{|\lambda_i-1/h|,|b_i-1/h|\}\le\delta+\sqrt{2\delta}$。只要 $h(\delta+\sqrt{2\delta})<1$，所有 $r_i^2/S$ 均在

$$
\left[\frac{1-h(\delta+\sqrt{2\delta})}{1+h(\delta+\sqrt{2\delta})},
       \frac{1+h(\delta+\sqrt{2\delta})}{1-h(\delta+\sqrt{2\delta})}\right]
$$

内。固定 $h$，当 $\delta\to0$ 时还有

$$
\max_{i\ne j}\left|\langle x_i,x_j\rangle+\frac1{h-1}\right|
 =O_h(\sqrt\delta).                                          \tag{6}
$$

以下给出不用隐常数的逐对检验式。

**证明。** 由 (4)，对每个 $i$，

$$
0\le D_i:=\lambda_i b_i-\ell^2(1-\lambda_i)(1-b_i)
 =(1-\ell^2)\left[
    \left(s_i-\frac{\ell}{1+\ell}\right)
    \left(s_i+\frac{\ell}{1-\ell}\right)-t_i^2\right].
$$

因此 $s_i\ge\ell/(1+\ell)$，超过这一下界的总量是 $\delta$。另一个因子至多 $1+1/(h-2)\le2$，从而 $\sum t_i^2\le2\delta$ 且 $D_i\le2\delta$。

删去 $i$，取余下各球在归一化坐标中的任一共同中心 $c_i$，容许半径为 $\sqrt{1-\ell^2}\|x_j\|$。令

$$
z_i=(1-\lambda_i)c_i+\lambda_i x_i,\quad
 w_{ij}=(1-\ell^2)\|x_j\|^2-\|x_j-c_i\|^2\ge0\quad(j\ne i).
$$

由 $\sum\lambda_i x_i=0$，直接展开得到

$$
\|z_i\|^2+(1-\lambda_i)\sum_{j\ne i}\lambda_j w_{ij}=D_i .
$$

所以 $\|z_i\|\le\sqrt{D_i}$，$0\le w_{ij}\le D_i/((1-\lambda_i)\lambda_j)$，且

$$
\frac{(\sqrt{\lambda_i b_i}-\sqrt{D_i})_+}{1-\lambda_i}
 \le\|c_i\|\le
 \frac{\sqrt{\lambda_i b_i}+\sqrt{D_i}}{1-\lambda_i}.
$$

结合

$$
\left|2\lambda_i\langle x_i,x_j\rangle+
 (1-\lambda_i)(\ell^2\|x_j\|^2+\|c_i\|^2+w_{ij})\right|
 \le2\sqrt{D_i}\|x_j\|,                                    \tag{7}
$$

即得只用权重、半径和 $\ell$ 的显式区间。由 $\ell=(1-\delta)/(h-1+\delta)$ 与 (5)，区间两端距 $-1/(h-1)$ 至多 $O_h(\sqrt\delta)$。

**从任意一级推回。** 对 $2\le k<h$，设
$\eta=1-R_h^2/(C_{h,k}^2R_k^2)$。若 $\eta<1/(h-1)^2$，对 $R_{h-1}$ 应用 (1)，便有

$$
\ell^2\ge \frac{1/(h-1)^2-\eta}{1-\eta},
 \qquad \delta=O_h(\eta)\quad(\eta\to0).
$$

因此 (1) 正值取等时，任何达到 $R_h$ 的 $h$ 元组必为等半径正单纯形。反过来，只要族中含有等半径正单纯形的 $h$ 个点，且它们的任一 $k$ 点所需倍数已经达到全族的 $R_k$，则 (1) 取等。无限族若上确界未取到，不主张存在取等子族。

**半径的平方根阶无法统一缩小。** 取单位正单纯形方向 $u_i$，即 $\langle u_i,u_j\rangle=-1/(h-1)$（$i\ne j$）。令 $r_1=1+v$，其余半径为一，$y_i=r_i u_i$，$0<v<1$。用 $\lambda_i\propto1/r_i$ 证明 $R_h=1$。任取 $k$ 点，用其单位方向的平均 $\bar u$ 作中心，各点都满足

$$
\frac{\|y_i-\bar u\|^2}{r_i^2}
 =1-\|\bar u\|^2+(1/r_i-1)^2\|\bar u\|^2,\qquad
 \|\bar u\|^2=\frac{h-k}{k(h-1)}.
$$

于是 $\eta=O_h(v^2)$，半径之比却恰为 $1+v$。同样取 $k=h-1$ 可见 $\delta=O_h(v^2)$。结合 (5)，在半径上给出了两边匹配的误差阶。

## 5　一个有理线性系统同时达到所有常数

取 $h=d+1$，参数是 $\sum_{i=1}^h\theta_i=0$ 的向量，目标为 $\theta$ 的全部坐标，误差用此子空间的欧氏距离。对 $\{1,\ldots,h-1\}$ 的每个非空子集 $U$ 测量 $A_U\theta=\sum_{i\in U}\theta_i$，每次误差不超过未知 $\varepsilon\ge0$。无标签偏移、无额外改写，只有一种零标签。消去最后一项后，所有测量行和目标行均为整数。

对任何零和向量 $x$，正、负部分的总量相同，取正部所在集合或其补集得到

$$
\max_U |A_Ux|=\|x\|_1/2\ge\|x\|_2/\sqrt2 .
$$

两份共同读数的解释差 $x$ 满足左端不超过 $\varepsilon_1+\varepsilon_2$，故所有读数的 $R_2$ 都至多 $\sqrt2$。另一方面，在读数 $1-2|U|/h$ 上，

$$
y_j=2(e_j-\mathbf 1/h),\qquad \varepsilon_j=1,\quad 1\le j\le h,
$$

同时可行。任取其中 $k$ 个，重心上界和等权方差下界给出 $2\sqrt{(k-1)/k}$。由 (1) 这也就是在所有读数上取最坏时的 $R_k$，每个 $2\le k\le h$ 同时成立。因而取 $R_k\le L<R_h$ 时，(2) 右边可为一而中间为零。令 $h\to\infty$ 也证明无维数界的常数不能再小。

## 6　有理数据的精确求解

对一个仿射独立候选支撑 $y_0,\ldots,y_s$，设 $V$ 的列为 $y_j-y_0$，$G=V^\top V$，$g=R^2$。若 $c=y_0+Vb$ 满足支撑中各项取等，则

$$
2Gb=\operatorname{diag}G+g(r_0^2-r_j^2)_{j=1}^s,
 \qquad b^\top G b=g r_0^2 .
$$

消去 $b$ 至多得到二次方程。保留 $g\ge0$、$b>0$、$\sum b<1$ 的根。中心给上界，$(1-\sum b,b)$ 由 (3) 给下界。所有有理输入的平方倍数和中心均只需二次根式。选取不同支撑时，先判符号再平方，避免对相近根式作浮点比较。

统一入口的 `weighted_balls` 默认从一点开始，反复在旧支撑和一个违约点上重求。最优中心唯一，每次平方倍数严格上升，只有有限个可能支撑。`levels=true` 则枚举所有大小不超过仿射维数加一的支撑，按大小累计最大值。高维时枚举代价可能很高。

```json
{"model":"weighted_balls","centers":[[0,0],[4,0],[2,4]],"radii":[3,3,4],"levels":true}
```

两点下界的平方是 $4/9$，实际最优平方为 $(372-32\sqrt{116})/49$，中心是 $(2,(-36+4\sqrt{116})/7)$。结果的 `gain2` 始终表示平方，根式字段表示 `offset + factor * sqrt(radicand)`。`support` 从零编号。各级中心只照顾所列支撑，顶层中心覆盖全族。零半径强制中心时由强制点和最远相对距离直接作证，两个不同强制点返回 `unbounded=true`。

`metric` 可给每一坐标正的平方距离权 $m_j$，改用 $\sum_j m_j(x_j-y_j)^2$。证明只须换成相应内积。对比例一致的一组坐标，这允许[单条线性关系的精确压缩](ONE-RELATION.md)。重求支撑时必含刚才违反旧中心的那个下标，否则该支撑的最优值不会超过旧值。因此可以优先尝试只移除少量旧点，首个同时证明下界并覆盖整个小族的支撑即为答案。

在实线性测量、逐项有界误差下，[固定线性规则的代价](LINEAR-PENALTY.md)将各级解释下界与最好的固定线性延拓比较。三份解释一级可以求出精确的最坏比值。
