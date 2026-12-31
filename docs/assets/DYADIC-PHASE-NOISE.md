# 倍长窗相位有误差时，平方根损失能否消去

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-d)　·　[08　固定频带与相位外推](../INDEX.md#t08)

2026-12-16 · [数学资产库](../MATH-ASSETS.md) · [负谱矩阵上界](DYADIC-PHASE-MATRIX.md) · [线性读数下界](DYADIC-LINEAR-LIMIT.md) · [单窗抽样](DYADIC-POINT-QUERIES.md)

**答案。** 在项目的零和实列类上，若每一个相位和都可能有绝对误差 $\epsilon$，则负谱法中 $\sqrt{\log M}$ 的误差放大量级是必要的。甚至同时给出一整段连续频率的带误差读数，也有相同的噪声下界。这里只讨论一致的最坏误差，未假设噪声独立。纸面推导，待复核。

## 1. 有限读数的最优误差

令 $L=\log M$，$R=\lfloor(M-1)/(\lfloor M^{1/3}\rfloor+1)\rfloor$，$u_s=\log_2s$，$P=\lceil\log_2R\rceil+2$。实列 $T$ 支撑在 $1\le s\le R$、$(s,2310)=1$，满足 $|T_s|\le M\log(2s)/s$ 和 $\sum T_s=0$。定义

$$
F(\xi)=\sum_s T_s e(\xi u_s),\qquad e(x)=\exp(2\pi i x),\qquad
D(T)=\int_{\mathbb R}\left(-\sum_s T_s\mathbf1_{[u_s,u_s+1)}(t)\right)_+dt .
$$

给出 $m$ 个复数 $Y_k$，满足 $|Y_k-F(k/P)|\le\epsilon$，$1\le k\le m$。对所有允许列和允许误差，恢复 $D$ 的最小最坏绝对误差满足

$$
\boxed{\displaystyle
E_m(\epsilon)\asymp
\min\left\{ML^2,\ \frac{ML^3}{L+m}+\sqrt L\,\epsilon\right\},
\qquad 1\le m\le R^{1/4}/2.}
\tag{1}
$$

由 $\sum|T_s|\ll ML^2$，可随时输出零。用[相位矩阵式 (1) 至 (3)](DYADIC-PHASE-MATRIX.md)，维数 $m+1$，补入已知的零频 0 和负频共轭，误差为 $O(ML^3/(m+1)+\sqrt L\,\epsilon)$。分 $m\le L$ 与 $m>L$ 得到上界。取无噪声，$m$ 个复读数只有 $2m$ 个实线性读数，由[线性读数下界](DYADIC-LINEAR-LIMIT.md)已得第一项 $ML^3/(L+m)$。该下界的零记录构造给出两份读数完全相同的输入，因此固定这张频率表后，随机后处理也不能绕过它。

## 2. 一列在整段频率都很小的离散输入

下面构造同一个实列，使

$$
D(T)\gg ML^2,\qquad
\sup_{|\xi|\le R^{1/4}}|F(\xi)|\ll ML^{3/2}.
\tag{2}
$$

先在对数轴上做一个连续原型。取 $a\ge\tfrac12\log_2 R$，$J=2^k\asymp L$，使 $a+2J\le\log_2 R$ 且两端可各留一个单位的余量。置

$$
v(x)=\mathbf1_{[0,1/8)}(x)-\mathbf1_{[1/4,3/8)}(x),\qquad
d\nu(u)=cML\sum_{j=0}^{J-1}\sigma_j v(u-a-2j)\,du .
$$

$c>0$ 为小常数，$\sigma_j=\pm1$。单块总质量为零。与 $\mathbf1_{[0,1)}$ 卷积时，入口和出口相隔 1，形状相同、符号相反。入口在中间一段长 $1/8$ 的区间达到绝对高度 $cML/8$。各块卷积支撑互不相交，故无论如何选符号，连续版本的亏损均为 $\asymp cMLJ$。

选符号用下述 Rudin–Shapiro 递推，证明一并给出。置 $A_0=B_0=1$，

$$
A_{i+1}=A_i+z^{2^i}B_i,\qquad B_{i+1}=A_i-z^{2^i}B_i .
$$

两半系数不重叠，$A_k$ 的 $J$ 个系数都是符号。单位圆上 $|A_i|^2+|B_i|^2$ 每步加倍，故 $|A_k|\le\sqrt{2J}$。用其系数作 $\sigma_j$，则

$$
\left|\int e(\xi u)d\nu(u)\right|
=cML\left|\int v(x)e(\xi x)\,dx\right|\,|A_k(e(2\xi))|
\ll cML\sqrt J
$$

对全部实频率成立。

现在将每一点 $u$ 的质量送到最近的允许组号位置 $u_s$，平局任取。原型支撑离端点有余量，每 2310 个整数中都有允许组号，故移动不超过 $O(R^{-1/2})$，每个被用到的 $u_s$ 吸收的原区间长度为 $O(1/s)$。于是所得离散列总质量仍为零，$|T_s|\ll cML/s$。由于这些位置上 $\log(2s)\gg L$，可固定充分小的 $c$ 满足全部逐项界。

移动距离 $h$ 使单位区间指示函数的一范数变化至多 $2|h|$，使字符变化至多 $2\pi|\xi h|$。总变差 $\|\nu\|_{\rm TV}\ll cML^2$，故亏损变化为 $O(cML^2R^{-1/2})$，频率误差为 $O(cML^2|\xi|R^{-1/2})$。这就给出 (2)，没有把连续模型的极值直接当成离散极值。

## 3. 噪声半径与可读精度

取 (2) 的列乘 $\lambda=\min(1,\epsilon/(C ML^{3/2}))$，$C$ 取到足够大。这份输入与全零输入都允许给出全零读数，甚至在 $|\xi|\le R^{1/4}$ 内任意选频、反复追问也可以。两份亏损相差至少常数乘

$$
\min(ML^2,\sqrt L\,\epsilon).
$$

半径小于差值一半时，任何固定记录下的输出分布不可能在两份输入上都以 $2/3$ 概率成功。与第 1 节的无噪声下界取大，即得到 (1)，因为两项之和至多为最大项的两倍。

因此在上述范围内，想保证误差为 $o(M)$，必须且只需

$$
m/L^3\longrightarrow\infty,\qquad \epsilon=o(M/\sqrt L).
$$

这里固定 $P$ 和前 $m$ 个频率。连续带内任意选频继承噪声下界，但读数条数的结论要另看允许什么观测。真实莫比乌斯表能使用矩阵上界，尚无理由认为上述自由改号的输入能出现在真表中。
