# 截断接近全部真约数时，未计全的合数行有多少

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-t)　·　[23　真实端点的最大歧义](../INDEX.md#t23)

2026-12-16 · [数学资产库](../MATH-ASSETS.md) · [区间计数](DIVISOR-TAIL-OBSERVATIONS.md) · [平均度数](REFLECTED-PRIME-DEGREES.md) · [交替迹常数](TAIL-PAIRING-LIMIT.md)

**目标。** [端点过渡篇](DIVISOR-ENDPOINT.md)得到未计全行数的上界量级。本篇对几乎所有目标求其主项，并保留每个较小因子上的计数误差绝对值之和。后者用于同时拼接许多条不共用合数行的路径。以下为纸面推导，未作 Lean 核验。

## 1. 计数范围与主项

固定 $A\ge a>0$、$R>0$，$X$ 为大整数，$L=\log X$。在 $[X,2X]$ 中除去 $O_{A,a,R}(XL^{-R})$ 个偶数 $Y$。以下同时允许

$$
X\le Y\le M\le2X,\quad
L^{-A}\le\eta\le L^{-a},\quad
0\le M-Y\le\eta X/L^3,
$$

其中 $Y$ 来自剩余集合，$M$ 为偶数。取

$$
z=M^{1/3},\quad H=M^{2/3},\quad D=(1-\eta)H,\qquad
J=[z,M/D),\quad x_v=\frac{v-z}{{\rm len}(J)}.
$$

对 $v\in J\cap\mathbb P$，令 $m_Y(v)$ 为满足 $b>D$、$Y-vb$ 为素数的素数 $b$ 的个数。则 $b<H$，且 $vb>M/2$。这些边恰为[区间计数篇式 (1)](DIVISOR-TAIL-OBSERVATIONS.md)的单次命中合数，每个合数只计一次。下文对 $v$ 求和均只取 $J$ 内的素数。写 $\rho_Y=\mathfrak S(Y)$，定义

$$
C_Y=\frac{3\rho_Y\eta H}{2L^2},\qquad n_J=\#(J\cap\mathbb P).
$$

则

$$
\boxed{\displaystyle
\sum_v|m_Y(v)-C_Y(1-x_v)|=o(C_Y n_J),\qquad
m_Y:=\sum_v m_Y(v)=(9/4+o(1))\frac{\rho_Y\eta^2 M}{L^3}.}
\tag{1}
$$

全部 $o(1)$ 在上述范围内一致。更准确地，在取线性近似之前，平均度数对应的函数为 $3\rho_Y(Y/v-D)_+/(2L^2)$。若 $\eta$ 固定不趋于零，不能直接沿用 $9/4$ 的二次近似。

## 2. 用矩形处理双曲边界

较大因子区间为 $(D,H)$。把 $J$ 及 $(D,H)$ 各等分为 $Q=\lceil L^6\rceil$ 段，共同端点只归入其中一段。矩形内若所有乘积满足

$$
vb\le Y-\eta X/Q ,
$$

就保留这个矩形。若 $vb>Y$ 处处成立则舍去。其余边界矩形内的乘积距 $Y$ 至多为 $O(\eta X/Q)$，因为一格内的乘积变化是这个量级。对每个整数 $v\in J$，其中可能的整数 $b$ 至多 $O(1+\eta H/Q)$ 个。故丢弃的边界贡献至多

$$
O\big((1+\eta z)(1+\eta H/Q)\big)
=o(\eta^2 M/L^3).
\tag{2}
$$

同样的长度估计可控制连续截断 $Y/v-D$ 与保留段总长度的差。没有在 $Y-vb$ 很小时把对数权当常数。

对每个保留矩形 $I_0\times J_0$，$v,b$ 都大于 $X^{1/4}$，乘积大于 $Y/2$。两边相对长度和上端余量均有固定对数负幂下界。使用[平均度数篇式 (2)](REFLECTED-PRIME-DEGREES.md)，比如取宽度指数 $A+10$、精度指数 10。对这个矩形中的每个 $v$，记符合条件的素数 $b$ 数为 $d_{J_0}(v)$。则

$$
\sum_{v\in I_0\cap\mathbb P}
\left|d_{J_0}(v)-\frac{3\rho_Y\,{\rm len}(J_0)}{2L^2}\right|
\ll \frac{\log L}{L}\,
\frac{\rho_Y\,{\rm len}(J_0)}{L^2}\#(I_0\cap\mathbb P).
\tag{3}
$$

原因是 $\log b=(2/3)L+O(1)$，$\log(Y-vb)=L+O_A(\log L)$，非负加权度数夹在无权度数乘以这两个对数乘积的上下界间。$v$ 的归一化对数权与均匀权之比为 $1+O(1/L)$。各段素数对数权总量与段长之差可由[素数定理的误差项](https://tigerweb.towson.edu/akumchev/distributionofprimesnotes.pdf#page=10)吸收。平均度数的例外集已经对所有允许的区间统一，所以这里不需要对 $M$ 或 $\eta$ 另取并集。

将 (3) 先对同一个 $I_0$ 的所有保留 $J_0$ 求和，再对 $I_0$ 求和。段长之和至多 $\eta H$，因此误差不会额外乘上 $Q^2$。加回 (2)，得

$$
\sum_v\left|m_Y(v)-\frac{3\rho_Y}{2L^2}(Y/v-D)_+\right|
\ll\frac{\log L}{L}C_Yn_J+o(C_Yn_J).
\tag{4}
$$

## 3. 常数从哪里来

写 $v=z(1+\eta x_v/(1-\eta))$，则

$$
M/v-D=\frac{\eta H(1-x_v)}{1+\eta x_v/(1-\eta)},\qquad
0\le(M-Y)/v\ll\eta H/L^3 .
$$

由 $\eta=o(1)$，式 (4) 给出 (1) 的第一项。由同一素数定理及部分求和，

$$
n_J=(3+o(1))\eta z/L,\qquad
\sum_v(1-x_v)=(1/2+o(1))n_J.
$$

故总量为 $(1/2+o(1))C_Y n_J$。$3/2$、3 和 $1/2$ 三项相乘给出 $9/4$。等价地，$Y=M$ 时连续面积为 $M(-\log(1-\eta)-\eta)$，其二次项为 $M\eta^2/2$。

## 4. 删掉同时属于另一目标的行

取任意不同的偶数 $Y'\in[X,2X]$。从 $m_Y(v)$ 中删去 $Y'-vb$ 也为素数的行，记剩余数为 $m_Y^*(v)$。则 (1) 在两处都可将 $m_Y$ 换为 $m_Y^*$，**无需 $Y'$ 也在好集合中**。

固定 $v$，对整数 $b\in(D,H)$ 施行[三条件上界筛](SIEVE-OVERLAP.md)。取 $S=\lfloor X^{1/20}\rfloor$，每个素数 $\ell\le S$ 均小于 $v$。要避开 $0,Y/v,Y'/v\bmod\ell$。两个反射端恰等于小素数的例外至多 $2S$ 个。若一处禁类占满则只剩这些例外。否则用该篇式 (1)、(2)，三个参数均取 $\lfloor S^{1/3}\rfloor$。碰撞只在 $\ell\mid YY'(Y-Y')$ 时发生，故每个 $v$ 的公共行数至多

$$
O\left(\frac{\eta H(\log L)^2}{L^3}+S^6+2S\right).
$$

乘积因子的估计见同篇反射重合的证明。对至多 $O(\eta z/L)$ 个 $v$ 相加，得 $o(\eta^2 M/L^3)$。这是非负的删除量，也直接控制度数向量的总绝对变化。若再删去反射端为 3 的行，至多另损失两行，不影响结论。
