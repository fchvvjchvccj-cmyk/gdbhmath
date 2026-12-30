# 把多点公共颜色数转为一个顶点周围的秩界

整理　**Le Cao**　·　[首页](../../README.md) · [总索引](../README.md) · [A17　分拆、区分与匹配极值](../five-research/A.md)

[问题和原论文](PARTITION-CUT-CRITICAL.md) · [单图估计](PARTITION-CUT-MOMENTS.md) · [三角形定量版](PARTITION-CUT-STAR.md) · 复算程序

[四点加强版](PARTITION-CUT-FOUR.md)在 $k\ge4$ 且 $s/r\to1$ 时把线性上界进一步降到 $o(r)$。其余参数可直接使用本篇。

## 1　统一线性上界

问题来自 [Chen 等，定理 6.2 与第 7 节](https://arxiv.org/pdf/2611.15376#page=19)。完全图每条边使用 $r$ 色中的 $s$ 色，问多少点能强迫某 $k$ 个点的全部边共有至少 $t$ 色。以下 $k\ge3$ 固定，$1\le t\le s<r$。记

$$
M=\binom k2,\quad b=r-s,\quad p=s/r,\quad
 \gamma=\frac1j,\quad\delta=\frac1{j+1},\qquad \delta\le b/r\le\gamma,\quad j\ge k-1 .
$$

用折线 $\Phi$ 连接所有 $(1-1/j,(j)_k/j^k)$，记 $h=t-1-r\Phi(p)$、$h_+=\max(h,0)$。**允许 $j$ 和 $r$ 一起任意增长**。

**定理。** 有只依赖 $k$ 的常数 $\epsilon_k,C_k>0$，使得

$$
h\le\epsilon_k\quad\Longrightarrow\quad
 R(K_k;r,s,t)\le r+C_k\big(b+r h_+\big). \tag{1}
$$

特别地，$t=\lfloor r\Phi(p)\rfloor+1$ 时上界是 $r+O_k(r-s)$。用色比例趋近 1 时，线性项的系数至多 $1+o(1)$。当 $h<0$ 可以再与[原有负偏差上界](PARTITION-CUT-CRITICAL.md)取较小值。这里没有声称上界处处能取到。

**如何减少一个因子。** 直接将每种颜色的支撑图改成多部图，每色的秩会随部数增长。现在固定一个点 $x$，用一行长为 $r$ 的零一向量记录 $xy$ 缺少的颜色。行的加权内积只需要 $r$ 个坐标。只要证明不同两行的内积几乎是常数，与对角值有足够距离，就能用迹和平方和估计点数。难点在于原题约束的是全部 $k$ 个点的共同颜色，需要先把它缩到两点和三点。

下文 $O(\cdot)$、$\ll$ 的常数均只依赖 $k$。第 2 至 5 节给一般证明，第 6 节给 $k=3$ 时无需条件延拓的短证和计算式。

## 2　可以使用多少误差

设有 $N$ 点没有达到要求。$N\le r$ 时结论直接成立。只需处理 $N>r$ 且 $N\ge2k$。$j$ 有界时，[团密度到编辑数的估计](PARTITION-CUT-MOMENTS.md)已经给出 (1)，取有限多个允许误差的最小值即可。以下只须处理充分大的 $j$。

每色 $i$ 以 $A_i(x,y)$ 表示缺色指示，对角取 1。令 $d_i(x)=\mathbb E_y A_i(x,y)$，$a_i=\mathbb E_x d_i(x)$，$e_i(x)=d_i(x)-a_i$。无特别标注时，期望按独立有放回的均匀点计算。记 $V_i=\mathbb E e_i^2$，$P_i=\mathbb E A_i(x,z)A_i(y,z)(1-A_i(x,y))$。有

$$
\sum_i d_i(x)=\sum_i a_i=b+s/N\le 2b,\qquad \sum_i e_i(x)=0. \tag{2}
$$

设 $I_{v,i}$ 表示给定的前 $v$ 个点在第 $i$ 色成团的指示量。令 $\lambda$ 为 $\Phi$ 在所取线段的斜率，$\pi_v=(N)_v/N^v$，

$$
F=(t-1)\pi_k-r\Phi(p)+\lambda s/N.
$$

由[单图估计第 2、4、5 节](PARTITION-CUT-MOMENTS.md)，

$$
0\le F\ll b/N+h_+,\qquad
 \sum_i\big(V_i+P_i+|(a_i-\gamma)(a_i-\delta)|\big)\ll F. \tag{3}
$$

为说明绝对值，弦段内的负乘积用该文 (4) 控制，段外的正乘积用该文第 5 节的延长线估计。各色差额之和至多 $F$。还可保留更精确的等式

$$
F=\sum_i\Delta_i+\mathbb E\!\left[{\bf1}_{\rm 互异}
 \left(t-1-\sum_i I_{k,i}\right)\right]. \tag{4}
$$

$\Delta_i$ 为第 $i$ 色的团密度减弦线值。这里使用了 [Reiher 团密度定理](https://annals.math.princeton.edu/2016/184-3/p01)。本文其余部分只需 (2) 至 (4) 及逐组的共色上限。

设 $w=t-1-r+Mb$。任取 $k$ 个互异点，在它们的 $M$ 个缺色集合中，每个颜色第一次以后的出现次数之和至多 $w$。故任意两条不同边的缺色交集大小至多 $w$，只要它们能放入一个 $k$ 点集。这包括任意相邻两条边，$k\ge4$ 时也包括不相邻两条边。显然 $w\ge0$。

在端点，$\prod_{\ell=1}^{k-1}(1-\ell a)=1-Ma+O(a^2)$。沿线段内插，得

$$
0\le w\le C b/j+h_+.
$$

若 $w=0$，每个点发出的 $N-1$ 个缺色集合两两不交，$(N-1)b\le r$ 即可。若 $w\ge1$，先取 $\epsilon_k\le1/2$，则

$$
1\ll b/j,\quad w\ll b/j,\quad F\ll b/j,\quad
 \sum_i a_i^2\ll b/j. \tag{5}
$$

最后一条由 $a_i^2=(\gamma+\delta)a_i-\gamma\delta+(a_i-\gamma)(a_i-\delta)$ 及 (2)、(3) 得到。以后将 $L^2$ 误差的尺度记为

$$
D=\sqrt{(b/j)F}.
$$

所以 $F\ll D$。若 $F=0$，下列所有由它控制的误差都是零，证明中不需要除以 $D$。

## 3　少给几个点时仍能控制公共颜色数

记 $\|\cdot\|_{2,\ell}$ 为均匀有序**互异** $\ell$ 元组上的均方根。令

$$
q_\ell(a)=\prod_{v=\ell}^{k-1}(1-va),\qquad
 H_\ell=\mathbb E\left[\sum_i I_{k,i}\,\middle|\,x_1,\ldots,x_\ell\right],\qquad
 \theta_\ell=(N-\ell)_{k-\ell}/N^{k-\ell}.
$$

后面 $k-\ell$ 个点仍独立有放回。下面证明 $\ell=2,3$ 时

$$
\boxed{\left\|\sum_i q_\ell(a_i) I_{\ell,i}-(t-1)\theta_\ell\right\|_{2,\ell}
       \ll D.} \tag{6}
$$

固定互异的前 $\ell$ 点。若所有 $k$ 个点互异，共色数在 $r-Mb$ 与 $t-1$ 之间，故
$0\le(t-1)\theta_\ell-H_\ell\le w$。由 (4)，该差的均值至多为 $F/\pi_\ell$。乘以上界即得平方均值 $\ll D^2$。余下只需把 $H_\ell$ 中尚未选定的点逐个消去。

**一步延拓。** 对 $\ell\le v<k$ 和任意系数为只依赖 $k$ 的常数、次数有界的固定多项式 $f$，在有放回的前 $v$ 点上有

$$
\left\|\sum_i f(a_i)\left[
 \mathbb E_{x_{v+1}} I_{v+1,i}-(1-va_i)I_{v,i}\right]\right\|_2\ll_f D . \tag{7}
$$

对一种颜色，将不能选的 $v$ 个非邻域取并集。用一次容斥，方括号为

$$
-I_{v,i}\sum_{u=1}^v e_i(x_u)+R_i,\qquad
 0\le R_i\le I_{v,i}\sum_{u<u'}\mathbb E_z A_i(x_u,z) A_i(x_{u'},z).
$$

因为成团要求两点相邻，$\sum_i\mathbb E R_i\ll\sum P_i\ll F$。若前 $v$ 点有重复，则 $I_{v,i}=0$。否则上式中每对 $u,u'$ 的跨色总和至多 $w+2b/N$，其中 $z$ 等于端点时按 $b$ 计。由 (5) 得 $\sum R_i\ll b/j$。于是这部分的平方均值 $\ll (b/j)F$。

度偏差一项先去掉 $I_{v,i}$。由 (2) 消去常数项，Cauchy 给出

$$
\mathbb E_x\left(\sum_i f(a_i)e_i(x)\right)^2
 \le \sum_i |f(a_i)-f(0)|^2\sum_i V_i\ll (b/j)F. \tag{8}
$$

还须控制乘上 $1-I_{v,i}$ 的误差。前 $v$ 个点有重复时，$1-I_{v,i}=1$，直接使用 (8)。在互异的情形，$1-I_{v,i}$ 至多为前 $v$ 点各条边的 $A_i$ 之和。只需控制
$\sum_i A_i(x,y)|e_i(u)|$，其中 $u$ 可以是一个端点，也可以是另一位置。

- 若 $u=x$，对 $x\ne y$ 有

$$
\left(\sum_i A_i(x,y)|e_i(x)|\right)^2
  \le\left(\sum_i A_i(x,y)d_i(x)\right)
       \left(\sum_i A_i(x,y)e_i(x)^2/d_i(x)\right).
$$

  第一因子等于再抽一个 $z$ 后，两条以 $x$ 为端点的边的缺色交集均值，至多 $w+b/N$。第二因子无条件均值恰为 $\sum_i V_i$。$u=y$ 时相同。
- 若 $u$ 是另一位置，必有 $k\ge4$。上式把两处 $d_i(x)$ 换成 $a_i$，把 $e_i(x)$ 换成 $e_i(u)$。第一因子是与一条独立随机边的交集均值。独立边两点相同或正好重复原边时按 $b$ 计，因此至多 $w+3b/N$。第二因子的无条件均值仍为 $\sum_i V_i$。

分母都至少为 $1/N$。以上处理用非负性去掉第二因子的互异限制。合并有界个位置，得到 (7)。

依次用 $f=q_{v+1}$，注意 $q_{v+1}(a)(1-va)=q_v(a)$。将 (7) 中的差对前 $\ell$ 点取条件期望后相加，中间项消去。条件期望不增大平方均值，限制到互异前缀最多再乘 $1/\pi_\ell=O(1)$。这证明了 (6)。

## 4　同一组权重下的两点和三点

对不同点 $x,y$ 记 $B_f(x,y)=\sum_i f(a_i)A_i(x,y)$。由 (6) 的两点式，$B_{q_2}$ 与某常数相差的均方根为 $O(D)$。现在把 $q_3$ 按 $q_2$ 在 $\gamma,\delta$ 两点插值，

$$
q_3(a)=u q_2(a)+v+O\big(|(a-\gamma)(a-\delta)|\big),\quad |u|+|v|\ll1,\quad0\le a\le1.
$$

确实，$q_2'(0)=-\sum_{\ell=2}^{k-1}\ell\ne0$，所以对充分大的 $j$，两点差商之比 $u$ 一致有界。插值余项由 $q_3-u q_2$ 的二阶导数控制。由 (3) 余项跨色相加至多 $O(F)$，又有 $B_1=b$。故取 $c_i=q_3(a_i)$，

$$
B(x,y)=\sum_i c_i A_i(x,y),\qquad
 \|B-\bar B\|_{2,2}\ll D, \tag{9}
$$

其中横线表示相应的互异元组均值。用均值替换任一近似常数只会减小平方均值。

记 $G_x(y,z)=\sum_i c_i A_i(x,y)A_i(x,z)$。对单色三角形，若缺边数为 $0,1,3$，均有

$$
2 A_i(x,y)A_i(x,z)=I_{3,i}-1+A_i(x,y)+A_i(x,z)+A_i(y,z).
$$

仅在恰缺两条边时两侧差的绝对值为 1。这些例外颜色数的均值至多 $3\sum P_i/\pi_3\ll F$，逐组三个交集之和至多 $3w$。乘上有界权重后误差的均方根仍为 $O(D)$。代入 (9) 与 (6) 的三点式，得

$$
\|G_x(y,z)-\bar G\|_{2,3}\ll D . \tag{10}
$$

由于 $q_3(0)=1$，$|c_i-1|\ll a_i$。由 (5) 和排除对角后的平均，得到

$$
|\bar B-b|\ll\sum_i a_i^2\ll b/j,\qquad
 |\bar G|\ll w\ll b/j,\qquad L=\bar B-\bar G=b+O(b/j).
$$

这里第一项只需用 $\mathbb E_{x\ne y} A_i(x,y)\le a_i$。因此充分大的 $j$ 使 $L\ge b/2$。整个论证允许 $c_i$ 有负值。

## 5　压缩为 $r$ 个坐标

固定 $x$，以其余 $m=N-1$ 个点为指标，取矩阵

$$
T_x(y,z)=G_x(y,z)-\bar G
 =\sum_i A_i(x,y)\big(c_i A_i(x,z)-\bar G/b\big).
$$

此式使用 $\sum_i A_i(x,y)=b$，因此秩至多为 $r$。对角是 $B(x,y)-\bar G$。应用迹与平方和不等式，再对 $x$ 取平均，得到

$$
(mL)^2\le \mathbb E_x(\operatorname{tr}T_x)^2
 \le r\,\mathbb E_x\sum_{y,z\ne x}T_x(y,z)^2
 \le r\big[m(L^2+O(D^2))+m(m-1)O(D^2)\big].
$$

这里用到 (9) 和 (10)。于是

$$
N-1\le r\left(1+O\left(\frac{N F}{bj}\right)\right)
 \le r+O\left(\frac rj+N h_+\right),
$$

因为 $bj\asymp r$。把 $\epsilon_k$ 取到足够小，先得 $N=O(r)$，再代回得 $N\le r+O(b+r h_+)$。转换到 Ramsey 数多出的 1 被 $b\ge1$ 吸收。定理得证。

## 6　三角形的有限判别

$k=3$ 时可绕开第 3、4 节。保留 $b=r-s$，设

$$
c=\frac{t-1-r+3b}{2},\qquad
 \kappa=1+\frac2{j-1},\qquad
 \lambda=3-2\gamma-2\delta,\qquad
 F=(t-1)\pi_3-r\Phi(p)+\lambda s/N .
$$

如果 $c<0$，三个点已经强迫目标。若 $c=0$，$(N-1)b\le r$。总有 $c<b$，因为 $t\le s$。当 $p=1-1/j$，还可取 $\kappa=1$ 和 $\lambda=3-4/j$，其余定义不变。这个版本只用[单图文档](PARTITION-CUT-MOMENTS.md)的 (2) 和二次函数的切线余项，独立于团密度定理。

**任意 $N\ge3$ 的无解着色，在 $c\ge0$ 时都必须满足**

$$
\boxed{\begin{aligned}
 F&\ge0,\\
 (N-1)(b-c)^2
 &\le r\left[(b-c)^2+\frac{3\kappa c}{2}\frac{N^2 F}{N-1}\right], \tag{11}\\
 \text{若 }2c\text{ 为奇数，}\quad \pi_3&\le 3\kappa F .
 \end{aligned}}
$$

**证明。** 在互异三点 $x,y,z$ 上，记 $l$ 为三边同时缺的颜色数，$u_x$ 为恰好在 $xy,xz$ 上缺的颜色数，$u=u_x+u_y+u_z$。令 $g$ 为 $t-1$ 减去三边共有颜色数。则

$$
2l+u+g=2c,\qquad
 e_x:=\sum_i A_i(x,y)A_i(x,z)-c=l+u_x-c.
$$

因此 $g\ge0$，$|e_x|\le (u+g)/2\le c$，$e_x^2\le c(u+g)/2$。若 $2c$ 为奇数，则 $u+g\ge1$。用 (4) 和 $P_i\le\kappa\Delta_i$，

$$
\pi_3\mathbb E_{\rm 互异}(u+g)
 =3\sum_i P_i+F-\sum_i\Delta_i\le 3\kappa F.
$$

这是因为 $P_i$ 的三个位置自动互异。现在对每个 $x$ 的矩阵取 $c_i=1$，把第 5 节的 $\bar G$ 换成 $c$。对角恒为 $b-c$，非对角为 $e_x$。故

$$
(N-1)(b-c)^2\le r\big[(b-c)^2+(N-2)\mathbb E_{\rm 互异}e_x^2\big].
$$

用 $(N-2)/\pi_3=N^2/(N-1)$ 整理即得 (11)。

**切线版可直接算。** 若 $p=1-1/j$，对每个支撑图，三点密度减切线值为 $2V_i+P_i+2(a_i-1/j)^2$。因此这里的 $P_i\le\Delta_i$ 只涉及三点计数。一般线段的系数则来自[弦线差额](PARTITION-CUT-MOMENTS.md)。

## 7　完全初等的有限判别和折点

这节只需知道各边的缺色集合大小都为 $b$，任一三角形的缺色并集至少为 $3b-2c$，其中 $0\le c<b$。允许用实数 $c$。在第 6 节的记号下可以把 $c$ 换成更大的数。令 $m=N-1$，则

$$
\boxed{m\big((b-c)^2+3c(b^2-rc)\big)\le r(b-c)(b+2c).} \tag{12}
$$

若 $c\le b^2/r$，还有

$$
\boxed{m(r-b)\le(r-1)(r+2b).} \tag{13}
$$

特别地，当 $p=1-1/j$ 且 $h\le0$ 时

$$
R(K_3;r,s,t)\le 2+\left\lfloor (r-1)\frac{j+2}{j-1}\right\rfloor.
$$

这些界均已由 Lean 直接证明。其中 `Family.finite` 为 (12)，`Family.breakpoint` 给 (13) 的中心情形，`colors_bound` 的输入为每条边的实际颜色集合。没有使用外部的团密度或稳定性结论。

**证明。** 在每组三点上，用 $e_x$ 表示 $xy,xz$ 的缺色交集大小减去 $c$。任意两种交集的大小之和不超过 $2c$，因为三重交集对两者的贡献也已包含在并集的损失中。故

$$
-c\le e_x\le c,\quad e_x+e_y\le0,\qquad
 \sum_{\rm cyc} e_x^2\le-3c\sum_{\rm cyc}e_x.
$$

最后一步先用 $e_x^2\le c|e_x|$。三个偏差至多一个为正。若有正值，另外两个的绝对值都至少等于它，所以绝对值之和至多为总和相反数的三倍。

对所有互异三点轮换，有一个中心 $x$ 使矩阵 $T_x$ 的非对角项满足 $\sum(e_x^2+3ce_x)\le0$。加上对角的 $m$ 个 $b-c$ 后，

$$
\|T_x\|_F^2+3c\sum_{y,z} T_x(y,z)\le m(b-c)(b+2c).
$$

此处行列只取异于 $x$ 的点。$T_x=MM^{\mathsf T}-cJ$，其中 $M$ 是以 $x$ 为中心的缺色指示表，每行有 $b$ 个 1。用列和的平方和得到 $\sum T_x(y,z)\ge m^2(b^2/r-c)$。再用 $\operatorname{rank}(T_x)\le r$ 和迹平方界，得 (12)。

对 (13)，把中心改成 $b^2/r$ 后重做以上计算，这时元素之和非负。矩阵等于 $M$ 每行减去 $b/r$ 后的 Gram 矩阵，秩至多为 $r-1$。代入即可。Lean 中用线性相关性直接删去一个坐标。

**整数补充。** 若 $2c$ 为奇整数，三项偏差之和为半整数，至多 $-1/2$。令 $\eta=1/6$，其余情形令 $\eta=0$。只用列和下界与非对角均值至多 $-\eta$，可得

$$
m(b^2/r-c+\eta)\le b-c+\eta. \tag{14}
$$

式 (14) 的取整改进保留为纸面证明。

## 8　实际用法

按[复核环境](../worklog/2026-12-28-partition-cuts.md)设置目录后执行

依次输入 $r,s,t$。`elementary` 中的 `centered`、`rank`、`mean` 分别尝试 (13)、(12)、(14)。`certificates` 用 (11)，每条记录给出不可能存在无解着色的点数、弦线或切线、$F$ 以及后两项违例的最大余量。负 $F$ 或正余量均可单独排除该点数。任何较大的无解图都可限制到这批点，因此无需假设判别式单调。没有 `upper` 表示本方法未给出有限上界。

| $r,s,t$ | [只用分组误差](PARTITION-CUT-MOMENTS.md) | 本文能保证的上界 | 依据 |
|---|---:|---:|---|
| 150，90，21 | 14493 | 979 | (11)，使用团密度定理 |
| 1000，900，721 | 129484 | 1334 | (13)，完全初等 |
| 200，100，1 | 5099 | 798 | (13)。在这个参数，[专用的三角形界](PARTITION-CUT-TRIANGLE.md)更好 |

表内比较的是可直接计算的上界，未断言真实值等于表中数字。
