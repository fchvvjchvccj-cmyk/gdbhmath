# 余弦的均方误差下界，允许有偏读数和非正交的频率系数

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-p)　·　[05　量子振幅估计的最优常数](../INDEX.md#t05)

2026-12-16 · [数学资产库](../MATH-ASSETS.md) · [正交时钟的有限界](CLOCK-VARIANCE-LIMIT.md) · [制备黑箱应用](BIDIRECTIONAL-AMPLITUDE.md) · 纸面推导，待独立复核

## 1. 一个只涉及输出概率的条件

令 $\phi$ 取遍整圆，$z=e^{i\phi}$。估计 $\cos\phi$，报告实数 $Y$。假设任一输出事件 $E$ 的概率都可写成

$$
\Pr_\phi(Y\in E)=\sum_j |p_{E,j}(z)|^2,\qquad
 p_{E,j}(z)=\sum_{k=0}^{q-1}a_{jk}z^k . \tag{1}
$$

只需有限平方和。系数向量可以不正交。与 $Y$ 无关的整体幂次平移不改变平方模。允许任意有偏估计。则

$$
\boxed{\displaystyle
 \sup_{\sin\phi\ne0}
 \frac{\mathbb E_\phi(Y-\cos\phi)^2}{\sin^2\phi}
 \ \ge\ \frac{\pi^2}{q^2}-O(q^{-3}).} \tag{2}
$$

[正弦时钟](SINE-CLOCK.md)在这个模型内给出 $\pi^2/q^2+O(q^{-3})$ 的上界。取 $Y=1-2\widehat p$、$p=(1-\cos\phi)/2$，(2) 的比值正好是概率均方误差除以 $p(1-p)$。若输出概率是 $\phi$ 的偶函数，覆盖 $[0,\pi]$ 已等价于覆盖整圆。

相位查询的多项式表示见 [van Dam 等](https://arxiv.org/abs/quant-ph/0609160)。这里的损失含 $\cos\phi$，同一读数通常对应两个相位。证明的要点是同时处理这两个根，并在根接近时保留首项常数。

## 2. 从单个相位根到两个根

以下积分用整圆归一化测度 $d\phi/(2\pi)$。若 Laurent 多项式 $g$ 的幂次落在连续 $N$ 个整数内，$|\zeta|=1$，则

$$
\int |z-\zeta|^2 |g|^2
 \ge \kappa_N\int |g|^2,\qquad
 \kappa_N=4\sin^2\frac{\pi}{2(N+1)}. \tag{3}
$$

平移幂次并旋转圆周可令首指数为零，$\zeta=1$。由正交性，左端为系数列两端补零后的相邻差平方和。矩阵对角为 2，相邻为 $-1$，正弦向量 $\sin(jk\pi/(N+1))$ 对应本征值 $2-2\cos(k\pi/(N+1))$，从而得到 (3)。

固定输出 $y\in(-1,1)$，记 $\theta=\arccos y$，$s=\sin\theta>0$，$u=\sin\phi$，$d=|\cos\phi-y|$。则

$$
d^2=\tfrac14|z-e^{i\theta}|^2|z-e^{-i\theta}|^2 .
$$

直接选一个根用 (3)，在另一个根附近会损失常数。为此取 $L=\lceil1/s^2\rceil$ 和两个实三角多项式

$$
g_\pm(\phi)=\frac{s\pm u}{2s}
       \left(1-\frac{u^2-s^2}{4Ls^2}\right)^L,\qquad
 A_\pm(\phi)=\frac14|z-e^{\mp i\theta}|^2 .
$$

令 $v=(u^2-s^2)/(2s^2)$，则

$$
|g_+|^2+|g_-|^2=(1+v)(1-v/(2L))^{2L}\le(1+v)e^{-v}\le1 .
$$

这里 $v\ge-1/2$ 且 $v/(2L)<1$。对任一长度 $q$ 的多项式 $p$，分别将 (3) 用于 $g_\pm(z-e^{\mp i\theta})p$，取剩下的根作 $\zeta$。因 $g_\pm$ 的幂次绝对值至多 $2L+1$，得到

$$
\int d^2|p|^2\ \ge\ \kappa_{q+4L+3}
     \int (|g_+|^2A_++|g_-|^2A_-)|p|^2 . \tag{4}
$$

## 3. 靠近端点时如何抵消增加的次数

存在绝对常数 $C$ 使 (4) 右端乘在 $|p|^2$ 上的系数逐点满足

$$
\kappa_{q+4L+3}(|g_+|^2A_++|g_-|^2A_-)
 \ge \frac{\pi^2}{q^2}\left(u^2-Cd-\frac Cq\right). \tag{5}
$$

证明如下。总有 $|u^2-s^2|\le2d$。若 $d\ge s^2/8$，则 $u^2\le10d$，由非负性即得。若 $d<s^2/8$，由反射对称只需考虑 $0\le\phi\le\pi$。此时 $|u-s|\le2d/s$。令 $r=d/s^2<1/8$，有

$$
|g_+|^2\ge(1-r)^2(1-r/(2L))^{2L}\ge1-3r .
$$

又 $A_+=\sin^2((\phi+\theta)/2)$，从而

$$
|A_+-u^2|
 =|\sin((3\phi+\theta)/2)\sin((\theta-\phi)/2)|
 \le 3d/2 .
$$

最后一步用了 $\sin\phi\le2\sin((\phi+\theta)/2)$ 和余弦差的积式。因此 $|g_+|^2A_+\ge u^2-O(d)$，这里用到 $u^2\le5s^2/4$。

剩下的是把 $\kappa_{q+4L+3}$ 换成 $\pi^2/q^2$。由 (3) 的正弦表达式，

$$
0\le1-\frac{q^2}{\pi^2}\kappa_{q+4L+3}
 \le C_0\min(1,(L+1)/q).
$$

在当前区域，$u^2(L+1)=O(1)$。因此系数比的损失乘以 $u^2$ 至多 $O(1/q)$，得 (5)。若 $y=\pm1$，直接有 $u^2\le2d$，无需构造 $g_\pm$。综上，对每个 $y\in[-1,1]$，

$$
\int d^2|p|^2\ \ge\
 \frac{\pi^2}{q^2}\int \left(\sin^2\phi-Cd-C/q\right)|p|^2 . \tag{6}
$$

## 4. 合并全部读数

将读数截到 $[-1,1]$ 只会减小均方误差。先对有限个读数的每个概率使用 (1)、(6)，再将全部平方项与读数相加。对一般读数先分成有限个区间，取区间代表，逐步缩小网格。截断后一次与二次损失有界且一致连续，故积分不等式传到极限。写 $V=\int\mathbb E_\phi(Y-\cos\phi)^2$，由柯西不等式，

$$
V\ge\frac{\pi^2}{q^2}\left(\tfrac12-C\sqrt V-C/q\right).
$$

若 $V\ge\pi^2/(2q^2)$ 已够，否则代入 $\sqrt V=O(1/q)$ 得 $V\ge\pi^2/(2q^2)-O(q^{-3})$。因 $\int\sin^2\phi=1/2$，最坏比值至少为 $2V$，得到 (2)。这个过程没有把无偏性当作前提。

**适用检查。** 若最终向量为 $\sum_{k=0}^{q-1} z^k v_k$，对事件效果算子先取平方根作用于每个 $v_k$，再在它们的张成空间取正交基，就得到 (1)。一个查询只含常数项与 $z$ 项、其余操作与相位无关时，归纳给出 $Q$ 次后 $q=Q+1$。若同一次查询同时含 $z$ 和 $z^{-1}$，频率宽度需重算。[双向振幅估计](BIDIRECTIONAL-AMPLITUDE.md)中用奇偶分解处理这个问题。若只在一个角度子区间保证性能且无对称性，本篇的整圆平均不能直接给 (2)。
