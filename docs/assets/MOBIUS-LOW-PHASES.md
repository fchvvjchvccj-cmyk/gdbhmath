# 如果大偶数没有分拆，哪些非零相位必须出现大值

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-m)　·　[08　固定频带与相位外推](../INDEX.md#t08)

2026-12-16 · [数学资产库](../MATH-ASSETS.md) · [莫比乌斯截断主项](../research-quantum/CROSS-PAIR-DIVISOR-MAIN.md) · [倍长窗相位矩阵](DYADIC-PHASE-MATRIX.md) · [靠近平方根的截点](DYADIC-REFLECTION-CUTOFF.md)

**用途。** 第零个相位和已直接含有真实分拆的主误差。这里把它从输入中删掉，从 $O(\log\log M)$ 个非零相位作稳定外推。得到一个反例必须满足的、系数方向明确的大值条件。这些频率随尺度趋近零。证明没有从振荡中获得额外抵消，不能据此认为绕过了奇偶障碍。以下为纸面推导，所用项目内小模数主项和截点引理也沿用其原有证明状态。

## 1. 一组没有常数项的权

先取任意实列 $T_s$，$1\le s\le R$，$R\ge2$。置 $E_S=\sum|T_s|$，$V=\sum T_s$。固定 $0<a<1/2$，取整数 $P=\lceil(\log_2 R+1)/a\rceil$，$x_s=\log_2 s/P\in[0,a]$，$e(x)=\exp(2\pi i x)$，$Z_k=\sum_s T_s e(k x_s)$。令

$$
r=\tfrac12-a,\qquad c=(1+a)/2,\qquad
\rho=\cos^2(\pi a/2)<1,\qquad C_a=r^{-1}-1=\frac{1+2a}{1-2a}.
$$

对正整数 $m$ 和 $1\le k\le m$ 定义非负权

$$
w_{m,k}=2\left(\frac{\sin(\pi r k)}{\pi r k}\right)^2
\frac{\binom{2m}{m+k}}{\binom{2m}{m}} .
$$

有

$$
\boxed{\displaystyle
\left|V+\sum_{k=1}^m w_{m,k}\Re\big(e(-kc)Z_k\big)\right|
\le E_S r^{-1}(2m+1)\rho^m,\qquad
\sum_{k=1}^m w_{m,k}\le C_a.}
\tag{1}
$$

因而各复读数同时有模长至多 $\epsilon$ 的误差时，额外损失至多 $C_a\epsilon$。系数没有随 $m$ 指数增长。

**证明。** 在单位圆上用距离 $\|x\|=\operatorname{dist}(x,\mathbb Z)$。函数

$$
f(x)=1-r^{-1}(1-\|x-c\|/r)_+
$$

积分为零。被减去的三角形是两个归一化宽 $r$ 方窗卷积后平移 $c$ 的结果。非零频率的系数为 $-e(-kc)\operatorname{sinc}^2(rk)$，这里 $\operatorname{sinc}(y)=\sin(\pi y)/(\pi y)$。级数绝对收敛，代入 $x=c$ 得全体非零频率的系数绝对值和为 $C_a$。三角形的支撑为 $[3a/2,1-a/2]$，到 $[0,a]$ 的圆周距离至少为 $a/2$。

用积分为 1 的非负多项式
$K_m(y)=4^m\cos^{2m}(\pi y)/\binom{2m}m$
卷积。二项式展开给出 $|k|\le m$ 时的傅里叶系数 $\binom{2m}{m+k}/\binom{2m}m$，其余为零。若 $\|y\|\ge a/2$，有 $K_m(y)\le(2m+1)\rho^m$。因而在 $[0,a]$ 上 $0\le 1-f*K_m\le r^{-1}(2m+1)\rho^m$。在各 $x_s$ 代入并乘以 $T_s$ 相加，合并正负频率即得 (1)。

## 2. 逐偶数用于真实反射列

取[相位矩阵第 1 节](DYADIC-PHASE-MATRIX.md)的 $M,L,R,T_s$，仍保留组号 1 和素数幂。$L=\log M$。对任意固定 $A>0$，令
$m=\lceil (A+4)\log L/(-\log\rho)\rceil$。
由 $E_S\ll ML^2$，(1) 的误差 $\ll_{a,A} M/L^A$。这些读数只在组号上加相位，

$$
Z_k=\sum_{2\le v\le R} s(v)^{\,2\pi i k/(P\log 2)}
(\log v)\sum_{\substack{d^3>M\\vd<M}}\mu(d)\Lambda(M-vd).
$$

写 $G_w(M)=\sum_{p+p'=M}\log p\log p'$，只取有序真素数。由[小模数主项式 (1)、(3)](../research-quantum/CROSS-PAIR-DIVISOR-MAIN.md)，
$G_w(M)=\mathfrak S(M)M+V+O_A(M/L^A)$，这里去高次幂损失 $O(\sqrt M L^2)$ 已吸收。于是

$$
\boxed{\displaystyle
G_w(M)=\mathfrak S(M)M-
\sum_{k=1}^m w_{m,k}\Re\big(e(-kc)Z_k\big)
+O_{a,A}(M/L^A).}
\tag{2}
$$

若 $G_w(M)=0$，由权非负和式 (1) 的上界，必有

$$
\boxed{\displaystyle
\max_{1\le k\le m}\Re\big(e(-kc)Z_k\big)
\ge \left(\frac{1-2a}{1+2a}-o(1)\right)\mathfrak S(M)M .}
\tag{3}
$$

例如 $a=1/10$ 时系数为 $2/3$。对每个固定 $0<\eta<2/3$，若能独立证明全部充分大偶数的这些实投影都不超过 $(2/3-\eta)\mathfrak S(M)M$，就能推出 $G_w(M)\gg_\eta\mathfrak S(M)M$。更弱的充分条件是只控制 (2) 中的加权和，保留固定正余量。两者均未证明。

**可以同时移动截点。** 固定同一 $P$ 和相位，用[截点替换式 (2)](DYADIC-REFLECTION-CUTOFF.md)对 $s$ 作部分求和。相位 $e(k\log_2 s/P)$ 的总变差 $\le 2\pi |k|\log_2 R/P\ll |k|$。预留额外两个对数幂后，可在 (2)、(3) 的所有 $Z_k$ 中把 $d^3>M$ 换成 $d>\sqrt M/L^B$，其中 $B$ 是依赖 $A,a$ 的充分大固定数。两次截断共用原来的组号相位，不能同时按缩短后的范围另改频率再直接比较。

**也可省掉矩阵的零频输入。** [相位矩阵式 (2)](DYADIC-PHASE-MATRIX.md)可使用本篇更长的同一圆周 $P$。用 (1) 的线性组合代替 $Z_0=V$，只有对角元变化，变化矩阵的迹范数恰为零频估计误差，因为 $\sum b_j^2=1$。这给出只读非零频率的矩阵版本。其他频率仍须照读。

## 3. 外推代价在一般实列上的下界

固定 $a$。假设只给 $Z_1,\ldots,Z_m$，且 $1\le m\le R^{1/8}$。在 $\sum |T_s|\le E$ 的实列上，恢复 $V$ 的最小最坏绝对误差介于

$$
E(a/(8e))^{2m}
\quad\text{和}\quad E r^{-1}(2m+1)\rho^m
\tag{4}
$$

之间，底数中的 $e$ 为自然常数。即使只用与 2310 互素的 $s$，对充分大的 $R$ 仍成立。上界是 (1)。

**下界。** 以 $1$ 表示全部可用点上的常数向量，$W$ 为给定字符实部、虚部的实线性张成空间。任意恢复法的最坏误差至少为 $E\,\operatorname{dist}_\infty(1,W)$。确实，有限维范数对偶给出一范数为 1、消掉 $W$ 的实向量，作用在常数上等于这段距离。它乘以 $\pm E$ 给同一份全零观测。反过来，最佳线性逼近直接达到这个误差。

任取 $w\in W$，将 $1-w(x)$ 乘 $z^m$，$z=e(x)$，得到次数至多 $2m$ 的多项式 $Q(z)$，其中 $z^m$ 的系数为 1。在 $[a/2,3a/4]$ 等距选 $2m+1$ 个点，向最近可用的 $x_s$ 舍入。因为 $2^{Px}\ge\sqrt R$，整数 $s$ 可按固定周期 2310 找到，舍入误差 $O(1/(P\sqrt R))$。故相邻点至少相隔 $a/(16m)$。对应单位圆上的点 $z_j$ 满足 $|z_i-z_j|\ge a|i-j|/(4m)$，用到了 $|e(x)-1|\ge4\|x\|$。

若各点 $|Q(z_j)|\le\epsilon$，用 Lagrange 插值取 $z^m$ 系数。每个分子多项式系数绝对值至多 $2^{2m}$，于是

$$
1\le\epsilon(8m/a)^{2m}
\sum_{j=0}^{2m}\frac1{j!(2m-j)!}
=\epsilon(16m/a)^{2m}/(2m)!
\le\epsilon(8e/a)^{2m}.
$$

这给出 (4)。在 $E=ML^2$ 及本篇的 $R$ 下，用上述从 1 开始的等距频率达到 $M/L^A$ 的误差需要且只需 $\Theta_{a,A}(\log L)$ 个正频率。这个下界没有排除任选一个极小频率直接逼近零频，也未给真实反射列证明必要次数。

## 4. 哪一步还需要算术

(2) 使用的频率大小在 $\asymp_a 1/L$ 至 $O_{a,A}(\log L/L)$ 之间，作用在 $\log s$ 上。它们不等于零，却没有与零保持固定间隔。故不能套用只对远离零的扭转成立的估计。若只对大多数 $M$ 控制 (3)，仍可能恰好漏掉所有假设反例。若要做[异常传播](EXCEPTION-PROPAGATION.md)，还需证明一个频率大值能对附近多个目标产生足够强、方向正确的共同约束。
