# C0005 方向三　把两种符号都放在带大素因子的约数上

整理　**Le Cao**　·　[首页](../../README.md) · [总索引](../README.md) · [数学笔记](README.md) · [57　反射行的独占位置与恢复成本](../INDEX.md#t57)

2026-12-18 · [数学资产库](../MATH-ASSETS.md) · [C0005](../conjectures/C0005.md) · [原行供给](C0005-03-ROWS.md) · [排除共用位置](C0005-03-PRIVATE.md) · [整数填表](C0005-03-BOX.md)

**为什么要重选约数。** 原供给对全部平方自由约数计数，保留行时会遇到一个位置被多行命中的损失。这里每个约数都规定一个大于平方根的素因子 $p$。只用 $p,3p$ 已能给正比例行同时供应两种符号。再允许 $hp,3hp$，就能增加可独立调整的行幅。先算供给，下一篇再删掉会发生冲突的位置。以下为纸面推导，待独立复核。

## 1. 参数及结论

在[共用候选模型](../research-quantum/SPECTRAL-SIGN-ROUND.md)中取充分大的 $M=4^k$，令

$$
L=\log M,\quad X=M^{1/3},\quad R=M^{2/3},\quad Y=\exp(L/\log L).
$$

取 $\mathcal I=[.70R,.75R]$，$\mathcal D=[1.05X,1.10X]$，实长度分别为 $U,V$。行集 $\mathcal R_0$ 为 $\mathcal I$ 中满足 $r\equiv3\bmod 6$ 的整数，$N=|\mathcal R_0|=U/6+O(1)$。对 $r\in\mathcal R_0,d\in\mathcal D$，有 $.175M\le y=M-rd\le .265M$。称 $y$ 可用，若其所有素因子均大于 $M^{1/4}$ 且它不是高次素数幂。这些位置均能参加候选选择。

固定 $w\ge1000$。取 $h\le Y$ 为平方自由数，素因子均大于 $w$，允许 $h=1$。任取预设的 $0\le f(h)\le1$，设

$$
Z=\sum_h f(h)/h\ge1,\qquad
W(n)=\prod_{\ell\mid n,\ \ell>3}\frac{\ell-1}{\ell-2},\qquad
P=\frac{3V}{L}.
$$

$\ell$ 遍历素数。只看

$$
d=ahp\in\mathcal D,\qquad a\in\{1,3\},\quad p\text{ 为素数},\qquad
c_d=\frac{a f(h)}{W(h)} .
$$

$p\ge1.05X/(3Y)>\sqrt{1.10X}$，故一个 $d$ 至多一种表示。两个 $a$ 给出相反的 $\mu(d)$，并且

$$
\#\{p:ahp\in\mathcal D\}=(1+o(1))P/(ah)
$$

对 $h$ 一致，由素数定理及 $\log Y=o(L)$ 得到。乘上 $a$ 的用途正是抵消两个素数段的不同长度。

记 $S_r^\pm$ 为行内满足 $\mu(d)=\pm1$ 且 $y$ 可用的 $c_d$ 之和。存在绝对常数 $\gamma,\kappa>0$，至少 $\gamma R$ 个行号同时满足

$$
\boxed{\min(S_r^+,S_r^-)\ge \kappa X Z/L^2.}                 \tag{1}
$$

还可要求这些行的 $W(r)$ 及 $r/\varphi(r)$ 都不超过一个绝对常数。所有常数可独立于 $w,f$ 选定。这里按权计数，尚未把同一位置分给多行使用。

## 2. 先合计两种符号的下界

对一个 $d$，$y$ 落在 $M-d\mathcal I$ 中的一类 $M-3d\bmod 6d$，反过来也给唯一一行。该类为单位类，因为 $d$ 奇且 $M$ 是 2 的幂。只计真素数和 $y=uv$ 为两个素数之积、$M^{.251}<u\le M^{.495}$ 的部分。充分大时 $v>u$，故不重复。记

$$
\lambda=\int_{.251}^{.495}\frac{dt}{t(1-t)}
=\log\frac{495\cdot749}{505\cdot251}>1.06 .
$$

对 $d$ 求和后，真素数项和半素数项合计给出

$$
\sum_{r\in\mathcal R_0}(S_r^++S_r^-)
\ \ge\ (1+\lambda+o(1))\frac{U}{L}
           \sum_d c_d\,\frac d{\varphi(6d)}.                  \tag{2}
$$

素数项使用 [Vaughan 讲义的最大端点型 Bombieri–Vinogradov 定理](https://personal.science.psu.edu/rcv4/Bombieri.pdf#page=3) 与分部求和，模数 $6d$ 互异且 $\ll M^{1/3}$，$c_d\le3$。半素数项沿用[原行供给第 1.1、2 节](C0005-03-ROWS.md)的两素数乘法大筛。这里目标类可随 $d$ 改变，仍然互素。具体把 $u,v$ 切成比例 $1+L^{-B}$ 的小段，仅取乘积完全落入目标区间的矩形，每个矩形在所有这些模数上的绝对余项之和可省任意对数幂。边界在每一类中至多 $O(M/(dL^B)+1)$ 个整数，各至多一种分解。主特征去掉与 $6d$ 不互素的乘积，每个模数在除以 $\varphi(6d)$ 前只损失 $O(M^{1-.251}L)$ 个。由素数定理分部求和，剩下的连续密度为

$$
\int_{M^{.251}}^{M^{.495}}\frac{du}{u\log u\log(y/u)}
=(\lambda+o(1))/L .
$$

先取 $B$ 充分大，矩形数只为对数幂，全部余项为 $o(UX/L^2)$。

因 $\varphi(6ahp)=2a\varphi(h)(p-1)$，有

$$
\frac d{\varphi(6d)}=\frac12\frac h{\varphi(h)}\frac p{p-1},\qquad
\frac{h/\varphi(h)}{W(h)}
=\prod_{\ell\mid h}\left(1-\frac1{(\ell-1)^2}\right)\ge .998 .
$$

最后用 $\sum_{n>w}(n-1)^{-2}<.002$。所以 (2) 不低于

$$
\left(2(1+\lambda)\cdot .998+o(1)\right)\frac{3NPZ}{L}.
\tag{3}
$$

这里的 3 来自 $U/2\sim3N$，不能再把奇行或 3 的倍数重复减半。

## 3. 再给每行任选一种符号的上界

对任何选择 $\sigma(r)\in\{+,-\}$，包括看过全表后较多的一种，证明

$$
\sum_{r\in\mathcal R_0}S_r^{\sigma(r)}
\le (1/.248+o(1))\,\frac{3NPZ}{L}.                         \tag{4}
$$

分别固定一种符号和选择它的行集 $\mathcal A$。按 $h$ 固定唯一给该符号的 $a=a(h)$。取 $z=M^{.248}$，上界筛的平方权支撑在 $l\le z$、$(l,6)=1$ 的平方自由数。对展开后的 $m=[l,l']\le M^{.496}$，各素因子都 $\le z<p$。用第 4 节的乘法大筛，有

$$
\sum_{r\in\mathcal A}\sum_{d:\,\mu(d)\ {\rm 为该符号}}
 c_d\mathbf1_{rd\equiv M\bmod m}
=\frac1{\varphi(m)}
 \sum_{r\in\mathcal A}\mathbf1_{(r,m)=1}
 \sum_{h:(h,m)=1}\frac{a f(h)}{W(h)}
                 \#\{p:ahp\in\mathcal D\}+e_m .
$$

对任意固定 $A,j$，$\sum_m\tau(m)^j|e_m|\ll_{A,j} ML^{-A}$。误差在整列 $d$ 上一次估计，不能将每个 $h$ 的绝对余项再加 $Y$ 次。

对 $\ell>3$ 写 $g(\ell)=1/(\ell-1)$，$g_1(\ell)=1/(\ell-2)$，在与 6 互素的平方自由数上乘法延拓。取 $\lambda_1=1$ 的 Selberg 权，使

$$
Q_1=\sum_{l,l'}\lambda_l\lambda_{l'}g([l,l'])=1/G(z),\qquad
G(z)=\sum_{l\le z}g_1(l)
\sim\frac{\log z}{3}\,\mathfrak C,\quad
\mathfrak C=\prod_{\ell>3}\left(1+\frac1{\ell(\ell-2)}\right).
$$

求和沿用上述支撑。平方权的对角化见[有限筛第 1 节](SIEVE-OVERLAP.md)，取 $\sum_{l:m\mid l}g(l)\lambda_l=\mu(m)g_1(m)/G(z)$ 即可。反演给 $|\lambda_l|\le g_1(l)/g(l)=W(l)\le\tau(l)$，故 $e_m$ 及最小公倍数的重数均可吸收。渐近式由 $g_1$ 对 $1/n$ 的狄利克雷卷积拆分得到，余因子在 $\ell>3$ 的局部和为 $(1-1/\ell)(1+1/(\ell-2))$，非常数系数绝对和 $O(\ell^{-2})$，在 2、3 处给 $1/3$。

把 $Q_1$ 中的 $g(m)$ 改成 $g(m)\mathbf1_{(m,rh)=1}$ 得 $Q_{rh}$。将各 $\ell\le z,\ell>3$ 的命中视作独立、概率 $g(\ell)$ 的辅助指示变量，则 $Q_1$ 是一个平方的期望，$Q_{rh}$ 是强制 $\ell\mid rh$ 的变量全部为零的条件期望。故

$$
0\le Q_{rh}\le Q_1 W(r)W(h).
$$

可用 $y$ 上的筛平方恒为 1，其他处非负。把上式代回，两种符号的 $a$ 虽可不同，素数个数的 $1/a$ 均与 $c_d$ 中的 $a$ 相消。由

$$
\frac1N\sum_{r\in\mathcal R_0}W(r)\to \mathfrak C
$$

即得 (4)。这个均值把 $W(r)$ 展开为 $\sum_{l\mid r}g_1(l)$ 即可，主项由 $\sum_l g_1(l)/l$ 给出，取整误差 $O(G(.75R))$。不要求两个行子集各自均匀。

## 4. 大筛余项为何能覆盖全部 $h$

[原行供给第 2 节](C0005-03-ROWS.md)中大导子部分只用系数有界。为便于检查，把本次改动逐项写出。两列为任意行子集指标和 $d$ 上上述一种符号的 $c_d$，长度尺度 $R,X$，系数分别不超过 1 和 3。对每个模数把主特征精确分出，其余按导子 $q>1$ 和 $m=ql$ 分组。固定 $l$，将额外互素条件吸收进两列。对 $F<q\le2F$，由[乘法大筛，Drappeau 引理 3.3](https://arxiv.org/pdf/1504.05549#page=8)与柯西不等式，非主特征贡献的绝对值和至多

$$
\ll\frac{L^2}{lF}\sqrt{(R+F^2)R(X+F^2)X}
\ll\frac{L^2}{l}\left(\frac M F+\sqrt M(\sqrt R+\sqrt X+F)\right).
$$

$F\ge L^B$ 后可省任意指定的对数幂，$B$ 按精度取大，因 $F\le M^{.496}$。对小导子非主本原特征 $\chi$，第二列的和可拆为

$$
\sum_h\frac{a f(h)}{W(h)}\chi(ah)\mathbf1_{(ah,l)=1}
       \sum_{p:\ ahp\in\mathcal D,\ (p,l)=1}\chi(p).
$$

每个素数段的两端都为 $M^{1/3-o(1)}$ 量级。用 [Siegel–Walfisz 估计](https://personal.science.psu.edu/rcv4/Bombieri.pdf#page=2)和分部求和，删去整除 $l$ 的素数再付 $O(L)$，得到任意固定 $A$ 下总界 $O_A(XZ L^{-A}+YL)$。$Z\le1+\log Y$，可吸收小导子个数、特征数及 $\sum 1/l$。最后逐模用平凡界 $O(ML^2/m)$，因为先固定 $d$ 再数行时 $m<R$，主特征也满足此界。用柯西不等式和 $\sum_{m\le M}\tau(m)^{2j}/m\ll_j L^{O_j(1)}$ 补上约数权。

## 5. 把合计下界转为正比例行

式 (3) 的系数严格大于 $1/.248$，减去 (4) 得 $\sum_r\min(S_r^+,S_r^-)\gg RXZ/L^2$。另对固定的 $r,h,a$，令 $T=V/(ah)$，用[有限筛式 (1)、(2)](SIEVE-OVERLAP.md)同时筛 $p$ 与 $M-rahp$，筛限 $\lfloor T^{1/8}\rfloor$。模 2 禁一类，奇素数整除 $rah$ 时禁一类，否则禁两类。$p$ 和可用 $y$ 都超过筛限。两段调和和各取到筛限的平方根，得

$$
\#\{p:ahp\in\mathcal D,\ M-rahp\ {\rm 可用}\}
\ll \frac X{ahL^2}\frac r{\varphi(r)}\frac h{\varphi(h)}.
$$

乘 $c_d$ 后，对于固定 $r,h$ 的总贡献至多

$$
\ll \frac{X}{L^2}\frac r{\varphi(r)}\frac{f(h)}h .           \tag{5}
$$

由 $\sum_{r\le R}((r/\varphi(r))^2+W(r)^2)\ll R$，可先删去两因子中任一个超过充分大绝对常数的行，损失至多一半合计下界。此二次矩只需将每个局部因子的平方写成 $1+O(1/\ell)$ 再按倍数计数。余下各行由 (5) 统一有界，故至少固定正比例的行达到 (1)。
