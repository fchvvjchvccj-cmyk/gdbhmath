# 零点坐标误差如何传到一个加法系数

整理　**Le Cao**　·　[首页](../../README.md) · [总索引](../README.md) · [衍射、频谱与临界距离](../contents/research-diffraction.md)

[索引](README.md) · [固定高度的伪素数模型](../assets/RH-BLOCK-FIBERS.md) · [同零点改权](../assets/SAME-ZEROS.md)

2026-12-16。这里估计光滑截断的 $\Lambda$，保留重数。B 类误差传递不假设 RH。把所有实部代成 $1/2$ 的预算才属 D 类，除非相关有限区间内已经另行核准。目标是用同一批零点估计整张加法网格时，不把每个坐标的最坏误差逐项相加。

## 1. 光滑局部化与高度

固定实非负 $w\in C_c^\infty((a,b))$，$0<a<1/2<b<1$。$N$ 充分大，令

$$
F_w(\alpha)=\sum_n\Lambda(n)w(n/N)e(n\alpha),\qquad
 M_v(s)=\int_0^\infty w(u)e(vu)u^{s-1}du,\quad v=N\alpha.
$$

取 $\alpha$ 的居中代表元。Mellin 反演给

$$
F_w(\alpha)=NM_v(1)-\sum_\rho N^\rho M_v(\rho)
 -\sum_{j\ge1}N^{-2j}M_v(-2j). \tag{1}
$$

$\rho=\beta+i\gamma$ 遍历非平凡零点。参照 [Tao 讲义命题 7、定理 21 及习题 22](https://terrytao.wordpress.com/2014/12/09/254a-notes-2-complex-analytic-multiplicative-number-theory/)。这里需对变化的 $v$ 重新控制余项。

从 $\Re s=2$ 上 $-(\zeta'/\zeta)(s)N^s M_v(s)$ 的竖线积分出发，对固定 $v$ 移至 $-2J-1$。极点 1 给正项，非平凡零点及平凡零点各按重数给负项，$s=0$ 无极点。对固定带，Mellin 核按虚部任意次衰减。由标准单位高度零点数 $O(\log(2+|t|))$ 及局部对数导数展开，可在每个足够高的单位区间内选距各纵坐标 $\gg1/\log(2+|t|)$ 的水平边，故水平积分消失。左边用函数方程得对数导数 $\ll\log(2+J+|t|)$，在 $\log u$ 上分部积分两次，核界为 $O_{w,v}((1+J)^2a^{-2J-1}(1+|t|)^{-2})$。因 $aN>1$，令 $J$ 趋于无穷得到 (1)。平凡零点和一致 $O_w(N^{-2})$。

取 $T\ge 4\pi b|v|+2$。对 $|\gamma|>T$，$\log u$ 变量的相位为 $\gamma\log u+2\pi vu$，一阶导数绝对值 $\ge|\gamma|/2$，高阶导数 $\ll_w|\gamma|$。反复分部积分得 $|M_v(\beta+i\gamma)|\ll_{w,A}|\gamma|^{-A}$，对 $0\le\beta\le1$ 一致。故对固定 $A>1$（可取整数）

$$
\sum_{|\gamma|>T}|N^\rho M_v(\rho)|
 \ll_{w,A} N T^{1-A}\log(2T). \tag{2}
$$

若对尾部假设 RH，$N$ 换为 $\sqrt N$。全网格取 $T\ge2\pi b N+2$ 足够。只掌握 $T=o(N)$ 时，此法直接保证的是 $|\alpha|\le(T-2)/(4\pi bN)$ 附近。这里给出充分高度，未证明必要性。对其他弧只因 $|\alpha-a/q|$ 小而改用该偏移会丢掉 $e(an/q)$，通常须再引入 Dirichlet $L$ 函数的零点或等差数列中的素数估计。

## 2. 多个加法频率共享同一份坐标误差

**定理。** 列表成员与重数已认证，没有跨截断漏项，逐个近似 $\widetilde\rho=\rho+d_\rho$，$|d_\rho|\le1/\log N$。取 $P>2N$，居中整数频率 $k$，任取子表 $\mathcal K$。只看 $|\gamma|\le T$ 项的坐标改动所产生的加法和误差 $\Delta_k$，则

$$
\boxed{\frac1P\sum_{k\in\mathcal K}|\Delta_k|^2
 \ll_w (\log N)^2\log(2T)
 \sum_{|\gamma|\le T}N^{2\beta-1}|d_\rho|^2.} \tag{3}
$$

这是确定性不等式。左边按 $P$ 归一化，不能改成按 $|\mathcal K|$ 归一化却保持原常数。

**证明。** 单项写成 $\int w(x/N)e(kx/P)x^{\rho-1}dx$。沿线段积分，坐标误差总和为

$$
\int_0^1\int_0^P e(kx/P)
 w(x/N)\log x\sum_\rho d_\rho x^{\rho+\theta d_\rho-1}\,dx\,d\theta .
$$

对 $\theta$ 用 Jensen，对 $k$ 用 $[0,P]$ 上正交指数的 Bessel 不等式。只须估计内层函数的 $L^2(dx)$ 范数。展开后令 $x=Ne^u$。第 $\rho,\rho'$ 对的积分绝对值至多

$$
C_w (\log N)^2
 \frac{(N^{\beta-1/2}|d_\rho|)(N^{\beta'-1/2}|d_{\rho'}|)}
 {1+|\gamma-\gamma'|^2}.
$$

因为 $N^{|\Re d|}\le e$，固定支撑上除振荡外的因子及两阶导数可统一控制，频差扰动至多 $2/\log N$。在 $u$ 中分部积分两次即可。核每行和由单位区间零点计数至多 $O(\log(2T))$，对两权用 $2ab\le a^2+b^2$ 得 (3)。有重零点也适用。

单独一个频率若只用三角不等式，坐标误差上界是 $O_w(\log N\sum_\rho N^\beta |d_\rho|)$。式 (3) 利用的是同一个区间上整张网格的正交性，无需猜测零点两两独立。

## 3. 指定目标和精度

取全网格、$T\asymp N$ 且满足 (2) 的全网格条件。把 (2)、(3) 及略去平凡零点的误差按二范数相加，所得均方根上界记为 $E$。对任何一个指定目标，

$$
\left|\mathbb E_k(\widetilde F_w(k/P)^2-F_w(k/P)^2)e(-kN/P)\right|
 \le 2\|w(\cdot/N)\Lambda\|_2 E+E^2
 \ll_w \sqrt{N\log N}\,E+E^2 . \tag{4}
$$

这里先控制的是频率误差，投影后对每个目标都成立。$E=o(\sqrt{N/\log N})$ 足以把指定系数的误差压到 $o(N)$。若全表每个坐标误差至多 $\eta$，记 $\beta\le\sigma$，由 $O(T\log(2T))$ 个零点，(3) 给 $E_{\rm 坐标}\ll_w \eta N^\sigma\log^2 N$。因此以下两种充分预算成立。

| 输入 | 统一坐标误差 | 小数位的一个充分选择 |
|---|---|---|
| 不假设 RH，取 $\sigma=1$ | $\eta=N^{-1/2}(\log N)^{-3}$ | $\lceil\frac12\log_2N+3\log_2\log N\rceil+2$ |
| 已认证列表均在临界线，或条件使用 RH | $\eta=(\log N)^{-3}$ | $\lceil3\log_2\log N\rceil+2$ |

取 $A=4$ 即可忽略 (2) 的全网格尾项。整数部分另需 $O(\log N)$ 位，零点表条目量级仍为 $N\log N$。朴素逐频逐零点求核要 $O(PN\log N)$ 次核计算，积分和舍入误差须另加到 $E$ 中。这不构成低于位置表成本的算法。若要求每个加权位置都误差 $o(1)$，离散反演加 Cauchy 的一个充分条件是 $E=o(1)$，比 (4) 的目标预算强。没有证明信息论意义的最小精度。光滑权在支撑边缘很小，不能从加权误差自动反推全部素性。

若能独立给出近似投影 $\ge cN$，则剔除两端至少一端是高次素数幂的 $O_w(\sqrt N\log^3 N)$ 贡献，得到真实素数分拆。这里没有给出该正下界。有限高度的列表、仅有 RH、RH 的前缀误差界、完整带重数零点和已归一化的完整 $\zeta$ 是五种不同输入。对真实 $\zeta$，全零点配合已知极点与平凡零点，可通过 (1) 在单个整数附近取光滑测试读回 $\Lambda$。这一步需要整张真实零点表和显式公式的结构。

**对关联能给什么。** 式 (3) 的核只需粗计数，更细的局部成簇上界可改进其中的核行和。投影本身展开却含 $N^{i(\gamma+\gamma')}$ 及各自的 Mellin 核；双谱还出现 $N^{i(\gamma_1+\gamma_2-\gamma_3)}$。只统计纵坐标差的平移不变量无法直接读取这些因子。一般点列与其整体平移给出同样的各阶差统计，然而这些带绝对相位的函数会变。这个检验不在真零点族中构造平移反例，也没有断言掌握某个特定高阶定理必然无效。参照[项目对关联幅度篇](../assets/PAIR-CORRELATION-PEAKS.md)，控制正能量和控制有符号反射是不同任务。
