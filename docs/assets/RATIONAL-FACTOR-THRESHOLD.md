# 有理权的临界截断，幂次之外还能少查多少

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-r)　·　[22　因子取整与临界精度](../INDEX.md#t22)

2026-12-16 · [数学资产库](../MATH-ASSETS.md) · [有理权恒等式](RATIONAL-FACTOR-WEIGHT.md) · [真实端点度数](REFLECTED-PRIME-DEGREES.md)

**用途。** 对每个偶数给出有理权的误差上界，对几乎所有偶数再给出主项常数，以检验这种上界能否继续降阶。考察的是直接对指定有理权取整的截断，并非一般算法的最小模数。本文为纸面推导，未作 Lean 核验。

## 1. 对指定偶数的误差上界

取 $X\le M\le2X$ 为偶数，$L=\log X$，$z=M^{1/3}$，$H=M^{2/3}$，$\sqrt M\le D\le H$。用全部满足 $q\in[M/2,M)$、最小素因子至少 $z$、$M-q$ 为素数的行。令 $\rho_M=\mathfrak S(M)$。对[有理权篇式 (1)](RATIONAL-FACTOR-WEIGHT.md)中的任意固定正整数 $k$，有

$$
\boxed{\displaystyle 0\le E_k(M,D)\ll_k
\frac{\rho_M M}{L^3}\left(\frac{M}{D^2}\right)^k .}
\tag{1}
$$

把较大因子 $b>D$ 分成 $(T,2T]$，其中 $T=2^jD<H$。固定较小素因子 $u\in[z,M/T]$。在变量 $b$ 上要求 $b,M-ub$ 为素数。对每个素数 $\ell\le S=\lfloor X^{1/20}\rfloor$ 禁止 $0,M/u\bmod\ell$。$u>S$ 保证可逆。小反射端例外至多 $S$ 个。由[有限上界筛式 (1)、(2)](SIEVE-OVERLAP.md)，两组参数均取 $\lfloor S^{1/2}\rfloor$，选择数为

$$
O\left(\frac{T}{L^2}\prod_{\ell\mid M}(1-1/\ell)^{-1}+S^6+S\right)
\ll \rho_M T/L^2 .
$$

这里 $\rho_M\asymp M/\varphi(M)$，且 $T\ge\sqrt M$。可能的 $u$ 至多 $O(M/(TL))$ 个。故每段至多 $O(\rho_M M/L^3)$ 行，逐行误差至多 $(M/T^2)^k$。按公比 $2^{-2k}$ 求和即得。这个证明也给出 $b>BD$ 的尾部至多为 (1) 右侧乘 $O_k(B^{-2k})$，对所有 $B\ge1$ 成立。

## 2. 距两端都有余量时的常数

固定 $0<c<1/6$，$\delta,R>0$。除去 $O_{k,c,\delta,R}(XL^{-R})$ 个偶数，其余同时对

$$
M^{1/2+c}\le D\le H/L^\delta,\qquad \tau=\frac{\log D}{\log M}
$$

有

$$
\boxed{\displaystyle
E_k(M,D)=\left(
\frac{1-2^{-(k+1)}}{2k(k+1)\tau(1-\tau)}+o(1)\right)
\frac{\rho_M M}{L^3}\left(\frac{M}{D^2}\right)^k .}
\tag{2}
$$

**证明。** 先固定常数 $B>1$，只数 $D<b\le BD$。置 $s=b/D$、$x=uD/M$，则区域为

$$
1<s\le B,\qquad 1/2\le xs<1 .
$$

固定 $B$ 后，对充分大的 $M$ 有 $u\ge M/(2BD)>z$，$b<H$，且 $u<b$。每个无序乘积只出现一次。令 $r=M/D^2$，则

$$
\frac{u^k}{u^k+b^k}
=r^k\frac{(x/s)^k}{1+r^k(x/s)^k}.
$$

因 $r\le M^{-2c}$，最后的分式一致为 $(x/s)^k+o(1)$。

在 $[1,B]\times[1/(2B),1]$ 上按边长 $\asymp_B L^{-6}$ 切成矩形。只保留完全落在 $1/2\le xs\le1-L^{-6}$ 内的矩形。遗失的边界区域至多包含 $O_B(M/L^6+M/D)$ 对整数。确实，固定 $u$ 后，靠两条乘积边界的 $b$ 各落在长度 $O_B(D/L^6)$ 的区间。给每一对乘以至多 $r^k$ 的权，误差相对 (2) 的尺度趋于零。

对每个保留矩形用[平均度数篇式 (2)](REFLECTED-PRIME-DEGREES.md)，先对较小因子的对数权求和，得到三个素数对数权的总量为 $\rho_M$ 乘实际矩形面积再乘 $1+o(1)$。这里可以统一取底数下限指数 $1/4$、区间宽度指数 10、精度指数 10。对固定的 $B$，当 $X$ 足够大，这些参数覆盖所有格子。三个对数分别为 $(1-\tau)L+O_B(1)$、$\tau L+O_B(1)$、$L+O(\log L)$。无权计数因此为

$$
(1+o(1))\frac{\rho_M M}{\tau(1-\tau)L^3}
\times\text{该格在 }(s,x)\text{ 平面上的面积}.
$$

误差一致且各格主项非负。对连续权 $(x/s)^k$ 作上下和，所得积分为

$$
\int_1^B \int_{1/(2s)}^{1/s} (x/s)^k\,dx\,ds
=\frac{1-2^{-(k+1)}}{k+1}\frac{1-B^{-2k}}{2k}.
$$

由第 1 节尾界先取 $B$ 足够大再令 $X$ 充分大即可。平均度数篇的例外集已经对上述固定指数的所有矩形统一，选择 $B$ 不会引入新的例外集。这证明 (2)。

## 3. 直接取整的对数幂边界

给定 $k\ge3$，置 $\theta_k=(1+1/k)/2$，取

$$
D=\lambda M^{\theta_k} L^{-\beta},\qquad \lambda>0\text{ 固定}.
$$

$k=3$ 时先取 $\beta>0$，$k\ge4$ 时允许任意固定实数 $\beta$，这样 (2) 的区间条件最终成立。典型主项为

$$
E_k=\left(\frac{1-2^{-(k+1)}}{2k(k+1)\theta_k(1-\theta_k)}+o(1)\right)
\frac{\rho_M}{\lambda^{2k}}L^{2k\beta-3}.
\tag{3}
$$

- 若 $\beta<3/(2k)$，由 (1) 和[乘积上界](SIEVE-OVERLAP.md) $\rho_M\ll\log L$，**所有充分大的偶数**都有 $E_k=o(1)$。所以 $G(M)=\lfloor Z_k\rfloor$。$k=3,\beta=0$ 且 $D\le H$ 时也由 (1) 得到同一结论。
- 若 $\beta>3/(2k)$，由 (3) 和 $\rho_M\gg1$，好目标上 $E_k\to\infty$，直接下取整会过计。
- 恰在临界线上，$k=3$、$D=\lambda M^{2/3}/\sqrt L$ 时，$E_3=(45/256+o(1))\rho_M/\lambda^6$。是否小于 1 还要看局部因子以及与 1 的距离，不能由幂次单独决定。

从 (1) 还能给出不依赖好目标的临界修正。若
$D=M^{\theta_k}L^{-3/(2k)}(\log L)^{1/(2k)}f(X)$，其中 $f(X)\to\infty$ 且 $D\le H$，则 $E_k\ll_k f(X)^{-2k}$。这里用到了反射端为真素数时的二维上界筛。

**信息成本。** 以上证明控制的是有理权统计量与答案之间的差。统计量本身仍含按 $q$ 与 $v$ 联合加权的真实算术数据。界 (1) 对一个指定目标有效，主项 (2) 不能用于任意指定的假设反例。
