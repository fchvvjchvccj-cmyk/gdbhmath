# 用不相邻的两条边控制高密度段

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-p)　·　[A18　分拆、区分与匹配极值](../five-research/A.md#a18)

[问题与已有上界](PARTITION-CUT-STAR.md) · [单图误差](PARTITION-CUT-MOMENTS.md) · 可复算的有限恒等式

## 1　结果

沿用 [Chen 等人的多重集合染色问题](https://arxiv.org/pdf/2611.15376#page=21)。$k\ge4$ 固定，每边从 $r$ 色中选 $s$ 色，要求一组 $k$ 点的所有边共有至少 $t$ 色。写

$$
b=r-s>0,\quad M=\binom k2,\quad
 \frac1{j+1}\le\frac br\le\frac1j,\quad j\ge k-1,\quad
 h=t-1-r\Phi(s/r),\qquad w=t-1-r+Mb.
$$

$\Phi$ 是等分完全多部图的边密度和 $k$ 团密度的折线。本文 $O(\cdot)$ 和 $\ll$ 的常数仅依赖 $k$。

**定理。** 存在 $\epsilon_k>0$。对 $h\le\epsilon_k$ 有以下上界。

1. 若 $w<0$，则 $R=k$。若 $w=0$，则

$$
R=\max\left\{k,1+\max\left\{n:\binom n2 b\le r\right\}\right\}.
$$

2. 若 $w\ge1$，则

$$
\boxed{R(K_k;r,s,t)\ll b+\sqrt{rj}\asymp b+\frac r{\sqrt b}.} \tag{1}
$$

   这时还必有 $j\ll\sqrt r$。因此当 $s/r\to1$ 且 $r\to\infty$，有 $R=o(r)$。例如 $b\asymp r^{2/3}$ 时得到 $O_k(r^{2/3})$，$b\asymp\sqrt r$ 时得到 $O_k(r^{3/4})$。这里给的是上界，没有宣称匹配下界。

第一项直接来自缺色并集。若 $N\ge k$ 且 $w=0$，任何两条不同边都可放进同一个 $k$ 点集，所以缺色集合两两不交。反过来只要 $\binom N2 b\le r$，就可以给各边分配不交的缺色集合。少于 $k$ 个点时没有目标团。

第二项的证明有两个可以分开使用的步骤。先用**一个顶点的三点统计**限制四点同时缺色的波动。再用**按两端较大度数归一化的共同邻域**，证明四个点三种配对的计数不可能通过强烈的负相关相互抵消。最后按所有无序边建矩阵。

## 2　记号和从低阶继承的估计

只考虑第二项。$j$ 有界时已由[统一线性上界](PARTITION-CUT-STAR.md)得出 (1)。下设 $j$ 充分大。若 $N<\max(2k,2j)$，因 $j\le r$，(1) 成立。以下设 $N\ge\max(2k,2j)$，有一份无解着色。

记

$$
W=b/j,\qquad B=b/N+\max(h,0),\qquad D^2=WB.
$$

由 $1\le w\le C_k W+\max(h,0)$ 可取 $\epsilon_k\le1/2$ 使 $1\ll W$、$w\ll W$、$B\ll W$。特别地 $j^2\ll r$。

**此处去掉缺色矩阵的对角线。** 第 $i$ 色在 $xy$ 缺少且 $x\ne y$ 时令 $A_i(x,y)=1$，其余为零。用独立均匀点的期望记

$$
d_i(x)=\mathbb E_y A_i(x,y),\quad \alpha_i=\mathbb E_x d_i(x),\quad
 a_i=\alpha_i+1/N,\quad V_i=\mathbb E(d_i-\alpha_i)^2.
$$

所以 $a_i$ 为[单图估计](PARTITION-CUT-MOMENTS.md)使用的含对角密度，方差不变。记

$$
P_i^0=\mathbb E_{x,y,z} A_i(x,z)A_i(y,z)(1-A_i(x,y)).
$$

与含对角版本比较，新增的恰为 $x=y$ 的贡献 $\alpha_i/N$。由[一个点周围的估计 (3) 至 (5)](PARTITION-CUT-STAR.md)，

$$
\sum_i\left(V_i+P_i^0+|(a_i-1/j)(a_i-1/(j+1))|\right)\ll B,\qquad
 \sum_i a_i^2\ll W. \tag{2}
$$

那里为得到线性上界先设了 $N>r$。推导局部估计时仅用 $s/N\le b$、$N\ge2k$、$N\ge j$ 和 $B\ll W$，这里都成立。

以下用 $O_2(D)$ 表示在所说的均匀样本上均方根为 $O(D)$。对任意系数和次数只依赖 $k$ 的多项式 $f$，有

$$
\sum_i f(a_i) A_i(x,y)=\text{常数}+O_2(D)\quad (x\ne y). \tag{3}
$$

这就是[两点插值证明](PARTITION-CUT-STAR.md)中把 $q_3$ 换成 $f$。$f$ 也可随 $N$ 改变，只要次数和系数一致有界。

记 $I_{\ell,i}$ 为互异 $\ell$ 点全用第 $i$ 色的指示量，$q_\ell(a)=\prod_{v=\ell}^{k-1}(1-va)$。对互异三点和四点有

$$
\sum_i q_\ell(a_i)I_{\ell,i}=\text{常数}+O_2(D)\quad (\ell=3,4).
 \tag{4}
$$

[逐点延拓 (6)、(7)](PARTITION-CUT-STAR.md)的求和同样可以停在 $\ell=4$。当 $k=4$ 时无需延拓，直接用共色上限减实际数的非负差。另设 $L=\{i:a_i\le2/j\}$。在 $L$ 外由 (2) 有 $\sum_{i\notin L} a_i^2\ll B$。在互异点上，任何两个不同边的缺色交集至多 $w$。有关至少两个不同边同时缺色的计数，删去 $L$ 外的颜色，其平均代价为 $O(B)$，因为每色相邻两边同时缺的无条件概率是 $\alpha_i^2+V_i$，不相邻两边的则是 $\alpha_i^2$。故有界权重下的删除误差为 $O_2(D)$。

令 $c_i=q_3(a_i){\bf1}_{i\in L}$、$p_i=q_4(a_i){\bf1}_{i\in L}$。对 $i\in L$，二者均在 $[1/2,1]$ 之内。由[三点交集估计 (10)](PARTITION-CUT-STAR.md)，

$$
G_c(x,y,z)=\sum_i c_i A_i(x,y)A_i(x,z)=\text{常数}+O_2(D)
 \quad (x,y,z\text{ 互异}). \tag{5}
$$

## 3　三点的误差怎样传给四点

先给一条有用的推论。若 $f_i$ 在 $L$ 外为零，在 $L$ 内为 $a_i$ 的一致有界次数和系数的多项式，且 $|f_i|\ll a_i$，则

$$
\operatorname{Var}_{x,y}\left(\sum_i f_i A_i(x,y)\right)\ll D^2. \tag{6}
$$

这里两个点允许相同。先对全体颜色用 (3)，再去掉 $L$ 外的颜色。在 $x\ne y$ 时有
$\sum_i a_i A_i(x,y)\le w+2b/N^2+b/N\ll W$，可由对一条独立随机边求缺色交集得到，最后一项是补回对角。删去项的绝对值均值为 $O(\sum_{i\notin L} a_i^2)$，故平方均值为 $O(WB)$。再计入 $x=y$，最多多 $O(W^2/N)$，也被 $D^2$ 控制。

定义 $d_{il}(x)=\mathbb E_y A_i(x,y)A_l(x,y)$ 和 $\xi_{il}=d_{il}-\alpha_i\alpha_l$。对任意实权重 $v_i$ 定义 $G_v$ 如 (5)。所有点独立有放回。展开平方恰有

$$
\mathbb E G_v^2=\sum_{i,l}v_iv_l\mathbb E d_{il}^2
 =\left(\sum_i v_i\alpha_i^2\right)^2
 +2\operatorname{Var}\left(\sum_i v_i\alpha_i A_i(x,y)\right)
 +\sum_{i,l}v_iv_l\mathbb E \xi_{il}^2. \tag{7}
$$

因为 $\mathbb E d_{il}-\alpha_i\alpha_l$ 是 $A_i,A_l$ 在同一条随机边上的协方差。

取 $v=c$。允许重复点后，(5) 给出 $\operatorname{Var}G_c\ll D^2+b^2/N$，重复时 $|G_c|\le b$。又 $\mathbb E G_c=\sum c_i(\alpha_i^2+V_i)$，它和 $\sum c_i\alpha_i^2$ 都为 $O(W)$，差为 $O(B)$。由 (7) 及 $c_i\ge1/2$ 得

$$
\boxed{\sum_{i,l\in L}\mathbb E\xi_{il}^2\ll D^2+b^2/N.} \tag{8}
$$

**更换权重。** 用 $v_i=p_i-c_i=3a_i p_i$。它在 $L$ 内至多为 $6/j$。于是 (7) 的方差项由 (6) 控制，最后一项由 (8) 乘 $O(1/j^2)$ 控制。因 $v_i\ge0$，$\mathbb E G_v\ge\sum v_i\alpha_i^2$，故 $\operatorname{Var}G_v\ll D^2$。回到互异三点并与 (5) 相加得到 $G_p=\text{常数}+O_2(D)$。再把 $A_i(x,y)A_i(x,z)$ 换成三条边都缺第 $i$ 色的指示量，差由 $P_i^0$ 控制，绝对值上界 $w$，均值 $O(B)$，同样得到

$$
\sum_i p_i A_i(x,y)A_i(x,z)A_i(y,z)=\text{常数}+O_2(D). \tag{9}
$$

**四个点同时缺色。** 在有放回的四点上，取

$$
U=\sum_i p_i A_i(x,y)A_i(x,z)A_i(x,t).
$$

则 $\mathbb E U^2=\sum_{i,l}p_i p_l\mathbb E d_{il}^3$，且由凸性 $\mathbb E U\ge\sum_i p_i\alpha_i^3$。以 $u=\alpha_i\alpha_l$ 代入
$d^3=u^3+3u^2(d-u)+(d+2u)(d-u)^2$，得

$$
\operatorname{Var} U\le
 3\operatorname{Var}\left(\sum_i p_i\alpha_i^2 A_i(x,y)\right)
 +\sum_{i,l\in L}p_ip_l\mathbb E\big[(d_{il}+2\alpha_i\alpha_l)\xi_{il}^2\big]. \tag{10}
$$

首项由 (6) 控制。第二项中 $d_{il}\le4/j$ 的部分由 (8) 乘 $O(1/j)$ 控制，为 $O(D^2)$。其余部分有 $d_i>4/j\ge2\alpha_i$，且相应被积函数至多为常数倍的 $d_{il}^2$。对固定 $x,i$，

$$
\sum_l d_{il}(x)^2
 =\mathbb E_{y,z} A_i(x,y)A_i(x,z)\sum_l A_l(x,y)A_l(x,z)
 \le w d_i(x)^2 + b\,d_i(x)/N .
$$

末项计入 $y=z$。在 $d_i>4/j$ 时，右边为 $O(W d_i^2)$，而 $d_i^2\le4(d_i-\alpha_i)^2$。故总贡献至多 $O(W\sum V_i)=O(D^2)$。这证明 $\operatorname{Var} U\ll D^2$。

限制到互异四点，要求四点全部六边都缺该色。若原来的三条星形边均缺色，但另有某边不缺色，必出现一个开放两步路径。差额仍在 $[0,w]$，均值 $O(B)$。所以四点全部缺色的 $p_i$ 加权总数也是常数加 $O_2(D)$。此处由 (8) 到 (10) 的三次展开把重复顶点引起的 $b^2/N$ 降到了 $b^2/(jN)$。

## 4　三种配对之和

对四个点定义

$$
Z(x,y;z,t)=\sum_i p_i A_i(x,y)A_i(z,t),\qquad
 Z'=Z(x,z;y,t),\qquad Z''=Z(x,t;y,z).
$$

先只考虑互异的四点。对一种颜色，若四点中的缺色关系没有开放两步路径，则补入对角后就是等价关系。这时

$$
I_{4,i}=1-\sum_e A_i(e)+2\sum_{\triangle}T_i
       +\sum_{\text{配对 }\{e,f\}} A_i(e)A_i(f)-6Q_i ,
$$

其中 $T_i,Q_i$ 分别表示相应三点、四点所有边都缺这一色。可按等价类大小 $1111,211,22,31,4$ 逐项验证。等式不适用的颜色数均值为 $O(\sum P_i^0)$，最大为 $O(w)$，单色误差有绝对常数上界。

对全体颜色以 $q_4(a_i)$ 加权求和。左边用 (4)，一次项用 (3)。其余每项至少有两条边同时缺色，可以先删除 $L$ 外的颜色，再用 (9) 和 (10) 的结论。因此

$$
\boxed{\operatorname{Var}_{\rm 互异}(Z+Z'+Z'')\ll D^2.} \tag{11}
$$

要得到单项的方差上界，尚须控制不同配对间的协方差。

## 5　用归一化的邻域向量控制负相关

**构造半正定矩阵。** 固定 $i\in L$，称
$\delta/2\le d_i(x)\le4/j$ 的点合格，其中 $\delta=1/(j+1)$。记合格集为 $H_i$。按 (2) 有

$$
\sum_{i\in L}\mathbb E_x{\bf1}_{x\notin H_i}
 \left(j^{-2}+d_i(x)^2\right)\ll B. \tag{12}
$$

对于度过高者用 $\alpha_i\le 2/j$ 下的方差。对于过低者，用
$\mathbb E(\delta-d_i)_+^2\le V_i+(\delta-\alpha_i)_+^2$，
而 $(\delta-\alpha_i)_+^2\le 2(\delta-a_i)_+^2+2/N^2$。第一项按 (2) 求和，第二项用 $r/N^2\ll b/N$。

对 $x,y\in H_i$ 定义

$$
S_i(x,y)=\frac{\mathbb E_z A_i(x,z)A_i(y,z){\bf1}_{z\in H_i}}
 {\max(d_i(x),d_i(y))},\qquad
 \tilde d_i(x)=\mathbb E_y S_i(x,y),\qquad \tilde\alpha_i=\mathbb E_x\tilde d_i(x).
$$

若任一端不合格就取 $S_i=0$。显然 $0\le S_i\le1$。它是半正定的，且可直接用有理数复算。具体地，令 $D_x=N d_i(x)$，取 $\lambda_\ell=1/\ell-1/(\ell+1)$（$1\le\ell<N$），$\lambda_N=1/N$。向量

$$
v_{i,x}(z,\ell)={\bf1}_{x,z\in H_i}{\bf1}_{D_x\le\ell}\sqrt{\lambda_\ell}\,A_i(x,z)
$$

的普通内积恰为 $S_i(x,y)$，因 $\sum_{\ell\ge d}\lambda_\ell=1/d$。对合格 $x$，$\tilde d_i(x)\le(2/\delta)\mathbb E_z A_i(x,z){\bf1}_{z\in H_i}d_i(z)\ll1/j$。相应的误差满足

$$
\sum_{i\in L}\mathbb E|S_i-A_i|\ll jB,\qquad
 \sum_{i\in L}\operatorname{Var}\tilde d_i\ll B. \tag{13}
$$

证明第一条时，非合格端点的损失至多为 $2\mathbb E{\bf1}_{x\notin H_i}d_i(x)$，用 (12)。对两个合格点，暂时允许中间点 $z$ 取遍全部顶点。$A_i(x,y)=0$ 时，新增项均值至多 $2P_i^0/\delta$。$A_i(x,y)=1$ 时，损失至多为两个邻域对称差的相对大小乘 $2/\delta$。在邻接点对上对称差的无条件均值为 $2P_i^0$。最后禁掉不合格的中间点，新增损失至多为 $(2/\delta)\mathbb E{\bf1}_{z\notin H_i} d_i(z)^2$。用 (12) 和 (2) 得第一条。对于第二条，$d_i(x)\le4/j$ 时，$(\tilde d_i-d_i)^2\ll j^{-1}|\tilde d_i-d_i|$。度过高的点仍用 (12)。再用 $\sum V_i\ll B$ 得证。

**比较两种配对。** 以下先让四个点独立，记

$$
Y=\sum_{i\in L}p_i S_i(x,y)S_i(z,t),\qquad
 u=\sum_{i\in L}p_i\alpha_i^2,\qquad \tilde u=\sum_{i\in L}p_i\tilde\alpha_i^2.
$$

由 (13)、$\alpha_i,\tilde\alpha_i\ll 1/j$ 得

$$
u,\tilde u\ll W,\qquad |u-\tilde u|\le\mathbb E |Z-Y|\ll B.
$$

此处中间一步将两个独立点对的乘积分开相减，两项分别付 $\alpha_i$ 和 $\tilde\alpha_i$ 倍的平均改动。当 $xz$ 与 $yt$ 是两条不同的非环边时，$Z'\le w$。有环时 $Z'=0$。若它们是同一条无序边，$Z'\le b$，事件概率至多 $2/N^2$，此时只用 $|Z-Y|\le r$。因此

$$
\mathbb E ZZ'\ge\mathbb E YZ'-O\left(D^2+\frac{rb}{N^2}\right). \tag{14}
$$

**利用平方和。** 对固定 $i,l\in L$，有

$$
\mathbb E S_i(x,y)S_i(z,t) A_l(x,z)A_l(y,t)
 \ \ge\
 \left(\frac{\mathbb E_{x,z}\tilde d_i(x) A_l(x,z)\tilde d_i(z)}
 {\tilde\alpha_i}\right)^2. \tag{15}
$$

若 $\tilde\alpha_i=0$，右侧视为零。证明时，把左侧写成矩阵
$\mathbb E_{x,z} A_l(x,z) v_{i,x}\otimes v_{i,z}$
的平方范数。与 $\bar v_i\otimes\bar v_i$ 用 Cauchy，其中 $\bar v_i=\mathbb E_x v_{i,x}$，$\|\bar v_i\|^2=\tilde\alpha_i$，即得 (15)。

置 $\tilde e_i=\tilde d_i-\tilde\alpha_i$，$e_l=d_l-\alpha_l$，内积采用均匀平均。右侧平方内为

$$
\tilde\alpha_i\alpha_l+2\langle\tilde e_i,e_l\rangle+
 \langle\tilde e_i,A_l\tilde e_i\rangle/\tilde\alpha_i ,
$$

这里矩阵乘法按平均归一化。在第一项处用平方的切线下界，再按 $p_ip_l$ 求和。常数项为 $\tilde u u$。第一个交叉项总和的绝对值至多为

$$
4\left\|\sum_i p_i\tilde\alpha_i\tilde e_i\right\|_2
  \left\|\sum_l p_l\alpha_l e_l\right\|_2\ll WB
$$

（Cauchy 与 (13)、(2)）。第二个交叉项总和为 $2\sum_i p_i\langle\tilde e_i,C\tilde e_i\rangle$，
其中 $C=\sum_l p_l\alpha_l A_l$。每个元素都是 $O(W)$，因为对固定非环边和独立随机边取缺色交集，均值至多 $w+2b/N^2$。因此此项绝对值亦为 $O(WB)$。零行对应的 $\tilde e_i$ 也为零。结合 (14) 得

$$
\mathbb E ZZ'\ge u^2-O\left(D^2+\frac{rb}{N^2}\right). \tag{16}
$$

**排除重复点。** 若四个位置只有三个不同点，$Z,Z'$ 都至多 $w$。至多两个不同点时，二者都至多 $b$。故删去所有重复项的总代价至多 $O(W^2/N+b^2/N^2)$。设 $z_0=\mathbb E_{\rm 互异}Z$，有 $u=\mathbb E Z\ge\pi_4 z_0$ 且 $z_0\le w$。于是

$$
\operatorname{Cov}_{\rm 互异}(Z,Z')\ge-O\left(D^2+\frac{rb}{N^2}\right).
$$

由置换对称性，三对协方差相同，三种配对的方差也相同。结合 (11)，得到

$$
\boxed{\operatorname{Var}_{\rm 互异} Z\ll D^2+rb/N^2.} \tag{17}
$$

## 6　按边建矩阵

取 $\binom N2=m$ 条无序边为指标。令 $T(e,f)=\sum_i p_i A_i(e)A_i(f)-z_0$，其中 $z_0$ 为上节互异四点均值。由于每条边缺 $b$ 色，可将减去的常数放在每行的 $b$ 个非零坐标上，故秩至多为 $r$。

对角元素的平均至少为常数倍的 $b$。具体地，$p_i\ge1/2$ 对 $i\in L$ 成立，$z_0\le w\ll b/j$，且 $L$ 外的平均缺色数至多

$$
\frac N{N-1}\sum_{i\notin L}\alpha_i\ll j\sum_{i\notin L}a_i^2\ll jB.
$$

可设 $N\ge Cj$，否则 (1) 已成立。先取 $C$ 足够大，再缩小 $\epsilon_k$，用 $1\ll b/j$ 即可令 $jB$ 前的常数乘上 $jB$ 小于 $b/4$。因此 $\operatorname{tr}T\gg mb$。

对角项占比 $1/m$，绝对值 $O(b)$。相邻而不同的边对占比 $O(1/N)$，绝对值 $O(W)$。余下的平方均值由 (17) 控制。应用迹与平方和不等式，得

$$
\frac{b^2}{r}\ll \frac{b^2}{N^2}+\frac{W^2}{N}+D^2+\frac{rb}{N^2}.
$$

用 $bj\asymp r$ 和 $D^2=(b/j)(b/N+\max(h,0))$ 整理，

$$
1\ll \frac bN+\frac{rj}{N^2}+\max(h,0).
$$

再缩小一次 $\epsilon_k$，即得 $N\ll b+\sqrt{rj}$。转换到 Ramsey 数不影响阶。这一证明对所有固定 $k\ge4$ 采用同一个四点估计。没有用 $k=3$ 的三角形假设替代 $k$ 点约束。

## 7　哪些步骤已核查

通用结论是纸面证明。第 2 节引用的团密度输入见 [Reiher 原文](https://annals.math.princeton.edu/2016/184-3/p01)。第 6 节的抽象矩阵不等式已有 Lean 证明。配对引理的 `crossing_bound` 是 (15) 的未归一化版，另有平方和分解、二次和三次展开、四点缺色计数、切线估计和配对方差的标量步骤。式 (7)、(10)、(15) 和四点配对计数可脱离渐近主张分别核对，见复算程序。高密度段的下界仍与此上界存在空隙。
