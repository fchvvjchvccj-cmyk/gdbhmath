# 整段低频缺失时，恢复反射总和要付指数精度

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-m)　·　[08　固定频带与相位外推](../INDEX.md#t08)

2026-12-16 · [数学资产库](../MATH-ASSETS.md) · [从第一个非零相位开始](MOBIUS-LOW-PHASES.md) · [非负权的常数](POSITIVE-PHASE-WEIGHTS.md) · [相邻频率的最优误差](ZERO-MODE-CHEBYSHEV.md)

**问题。** 从第 1 个非零相位开始可以稳定恢复零频。若希望扭转真正远离零，把起始编号改成 $K$，会怎样？下面给出相互匹配的指数级上、下界。输入为一般实列，不能据此断言真实反射列没有更好的算术工具。纸面推导，待独立复核。

## 1. 读数与结论

固定 $0<a<1/2$，$L=\log M$，$R=\lfloor(M-1)/(\lfloor M^{1/3}\rfloor+1)\rfloor$，$P=\lceil(\log_2 R+1)/a\rceil$，$x_s=\log_2 s/P\in[0,a]$。置 $e(x)=\exp(2\pi i x)$，$Z_k=\sum_{s\le R}T_s e(k x_s)$，$E=\sum |T_s|$，$V=Z_0$。给定整数 $K\ge1$。

- 对 $0<\eta<1/2$，只用 $K\le k\le m$，其中 $m=O_a(K+\log(1/\eta))$，即可线性恢复 $V$，每个复读数模误差至多 $\epsilon$ 时，

$$
|\widehat V-V|\le\eta E+\exp(C_a K)\epsilon .
  \tag{1}
$$

- 固定 $C_0>0$，$1\le K\le C_0L$。即使给出所有 $K\le k\le R^{1/8}$，在

$$
(s,2310)>1\Rightarrow T_s=0,\qquad
  |T_s|\le M\log(2s)/s
$$

  的实列上，任意恢复法的最坏误差仍至少为

$$
c_a\min\{ML^2,\exp(c_{a,C_0}K)\epsilon\}.
  \tag{2}
$$

  两侧的指数常数可以不同。这里不加零和条件，否则 $V$ 已知。

## 2. 构造带有频率缺口的逼近

取固定非负的光滑周期函数 $h$，支撑与 $[0,a]$ 距离为 $\delta>0$，并在另一段固定短弧 $J$ 上至少为 1。将 $J$ 长度取到小于 $1/2$。记 $\widehat h(k)=\int_0^1 h(x)e(-kx)\,dx$。在指标 $|j|,|k|<K$ 上取矩阵 $G_{jk}=\widehat h(j-k)$。先证

$$
\lambda_{\min}(G)\ge\exp(-C_a K).
\tag{3}
$$

给出 $p(x)=\sum_{|k|<K}v_k e(kx)$。令 $d=2K-2$，把 $J$ 等分成 $d+1$ 段，在每段中间一半取一点 $x_i$，使 $|p(x_i)|\le C_a\sqrt{d+1}\|p\|_{L^2(J)}$。这些点满足 $|e(x_i)-e(x_j)|\ge c_a|i-j|/(d+1)$。把 $p$ 乘 $e((K-1)x)$ 就得到次数至多 $d$ 的普通多项式。拉格朗日插值给出

$$
\|p\|_\infty
\le C_a\sqrt{d+1}\|p\|_{L^2(J)}
\left(\frac{2(d+1)}{c_a}\right)^d
\sum_{i=0}^{d}\frac1{i!(d-i)!}
\le e^{C'_a K}\|p\|_{L^2(J)}.
$$

最后用和为 $2^d/d!$。因 $v^*Gv=\int h|p|^2\ge\|p\|_{L^2(J)}^2$，而 $\|v\|_2\le\|p\|_\infty$，得到 (3)。

令 $v=G^{-1}e_0$，$e_0$ 为零号坐标向量。此时 $H=hp$ 的低频系数恰为 $\widehat H(j)=\mathbf1_{j=0}$，$|j|<K$。必要时取实部，等式仍成立。分部积分两次给 $\sum|\widehat h(k)|<\infty$，所以

$$
\sum_k|\widehat H(k)|\le\|\widehat h\|_1\sqrt{2K-1}\,\|v\|_2
\le \exp(C''_a K).
$$

用[归一化二项式核](MOBIUS-LOW-PHASES.md) $B_m(x)=4^m\cos^{2m}(\pi x)/\binom{2m}{m}$ 卷积。三角多项式 $1-H*B_m$ 只有 $K\le|k|\le m$ 的系数，绝对值和仍至多 $\exp(C''_a K)$。在 $[0,a]$ 上，

$$
|H*B_m|\le\exp(C''_a K)(2m+1)\cos^{2m}(\pi\delta).
$$

取 $m=\lceil C'''_a(K+\log(1/\eta))\rceil$ 即可压到 $\eta$。对每个 $x_s$ 代入并乘 $T_s$ 求和，负频率用正频率共轭补齐，得到 (1)。指数损失只随缺口 $K$ 增长，增加精确读数的条数不会另付一个 $\eta^{-1}$ 的放大因子。

## 3. 一个正列就能隐藏大部分总和

在 $x$ 轴取中心 $a/2$，加上一个宽 $a/12$ 的中心化均匀变量，再加 $K$ 个相互独立且与前者独立、宽 $a/(12K)$ 的中心化均匀变量。所得概率密度 $p_0$ 不超过 $12/a$，支撑在 $[5a/12,7a/12]$。令 $\operatorname{sinc}(y)=\sin(\pi y)/(\pi y)$，则对一切实数 $|k|\ge K$，

$$
\left|\int p_0(x)e(kx)\,dx\right|
\le |\operatorname{sinc}(ka/(12K))|^K\le q_a^K,\qquad
q_a=\sup_{|y|\ge a/12}|\operatorname{sinc}(y)|<1 .
$$

用固定宽度的第一项保证了密度上界。把每一点的概率送到最近的允许 $x_s$。原支撑满足 $2^{Px}\ge R^{5/12}$，且远离末端，故移动至多 $O_a(R^{-1/3})$，每个格子收到至多 $O_a(1/(Ps))$ 的质量。理由是每 2310 个整数中必有允许组号，$\log_2(s+2310)-\log_2 s\ll1/s$。将所得概率乘 $cML^2$，固定 $c>0$ 充分小。由于用到的 $s$ 有 $\log(2s)\gg L$ 和 $P\asymp_a L$，得到满足逐项包络的非负列，且

$$
V=E=cML^2,\qquad
|Z_k|/V\le q_a^K+O_a(R^{1/8-1/3})\le C_a e^{-c_{a,C_0} K}
\quad(K\le |k|\le R^{1/8}).
$$

最后一步用 $K\le C_0 L$。把全列按比例缩小到所有可见读数都不超过 $\epsilon$，它和零列都允许返回全零记录，两个总和之差的一半给出 (2)。这个下界也适用于随机后处理要求逐个输入成功率至少 $2/3$ 的情形。

## 4. 对“远离零”意味着什么

真实相位在 $\log s$ 上的角频率为 $2\pi k/(P\log 2)$。要求最低角频率与零保持固定正距离，最自然的尺度是 $K\asymp L$。在这个尺度，仅靠第 1 节的支撑和包络，要保证总和误差 $O(M)$，读数的绝对误差相对 $M$ 必须小到 $M^{-c}$ 级，某个更大的固定幂也足够。若 $K$ 固定，则可以保有常数级噪声放大。两种窗口对精度的要求相差很大。

这给出了把[反例方向判据](POSITIVE-PHASE-WEIGHTS.md)挪到较高频时需要补充的输入。读数完全精确时下界 (2) 消失。若能利用真实莫比乌斯列中相互关联的误差或额外消去，仍可能获得更好的界。
