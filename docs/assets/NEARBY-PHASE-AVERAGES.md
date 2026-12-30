# 固定反射中心，两侧短窗的低相位有符号平均与强制跳幅

整理　**Le Cao**　·　[首页](../../README.md) · [总索引](../README.md) · [数学笔记](README.md) · [60　邻近偶数的反射误差与恢复](../INDEX.md#t60)

2026-12-18 · [数学资产库](../MATH-ASSETS.md) · [C0006](../conjectures/C0006.md) · [短段转移](SHORT-REFLECTION-TRANSFER.md) · [固定带](FIXED-PHASE-BAND.md)

**结论。** 对任一中心，两侧都能找到正比例的邻近偶数，使所选首频低于规定门槛并有固定余量。若中心首频越界，邻近首频必须出现固定幅度的下降。对整条固定频带还能给出均方跳幅下界。所有平均都在取绝对值之前完成。纸面推导，待独立复核。

## 1. 相位与平均的单位

沿用[短段转移第 1 节](SHORT-REFLECTION-TRANSFER.md)的 $M,L,T,\sigma$ 和两档条件。即无条件时 $M^{2/15+\epsilon}\le T\le\sqrt M$，以 RH 为前提时 $L^2=o(T)$ 且 $T\le\sqrt M$。记

$$
\mathcal N=\{M+\sigma h:2\mid h,\ 1\le h\le T\},\qquad
 S_m=(m-1)\mathfrak S(m),\qquad
 \langle f\rangle=\frac{\sum_{m\in\mathcal N}S_m f(m)}{\sum_{m\in\mathcal N}S_m}.
$$

这里 $\mathfrak S$ 是偶数奇异级数。对 $D_m=\lfloor m^{1/3}\rfloor$，$R_m=\lfloor(m-1)/(D_m+1)\rfloor$，定义

$$
Z_m(z)=\sum_{\substack{rd<m\\d>D_m}}\mu(d)\log r\,\Lambda(m-rd)
                       \exp(z\log r/\log m).
$$

取 $C_m(y)=\Re(e^{-\pi i y}Z_m(2\pi i y\log m/\log R_m))$。这与 C0006 的余弦和完全相同。对每个固定 $B>0$，有

$$
\boxed{\displaystyle
 \sup_{|z|\le B}\frac{\left|\sum_{m\in\mathcal N} Z_m(z)\right|}{MT}=o(1),
 \qquad
 \sup_{|y|\le B}\left|\left\langle C_m(y)/S_m\right\rangle\right|=o(1).} \tag{1}
$$

第一个上确界允许复参数，第二个取实频率。权 $S_m$ 不得随手去掉。特别地，(1) 不含逐目标改变频率或符号的上确界。

## 2. 单独算清平均主项

对这两侧任一窗口，

$$
\sum_{m\in\mathcal N}\mathfrak S(m)=T+O(L),\qquad
 \sum_{m\in\mathcal N}\mathfrak S(m)^2\ll T .                      \tag{2}
$$

将 $\mathfrak S(m)$ 写为 $2C_2\sum_{d\mid m}a_d$，其中 $C_2=\prod_{p>2}(1-1/(p-1)^2)$，$a_d$ 只支撑奇平方自由数，完全按不同素因子乘开，$a_p=1/(p-2)$。倍数个数为 $T/(2d)+O(1)$，$\sum_{d\le 2M}a_d\ll L$ 由 Mertens 乘积界，$\sum_d a_d/d=1/C_2$，越过 $2M$ 的尾由 $\sum a_d/\sqrt d<\infty$ 控制。平方时把 $a_p$ 换成 $2a_p+a_p^2$，取整代价 $O(L^2)$ 可吸收。故 $\sum S_m\sim MT$，并且 $S_m\gg M$。

记 $A_m(z)$ 为 $Z_m(z)$ 互补的 $d\le D_m$ 部分。由[小约数式 (1)](TWISTED-SMALL-DIVISORS.md)和 (2)，

$$
\sum_{m\in\mathcal N}A_m(z)=(1+z)e^z MT+o_B(MT).                    \tag{3}
$$

必须证明补全后的 $A_m+Z_m$ 也有同样的平均，不能逐目标假设它已接近主项。

## 3. 用长窗标定，再缩窗

取[短段转移第 2 节](SHORT-REFLECTION-TRANSFER.md)的 $U_z(n)$，$b_p=1$，分母用同一个 $L$。将完整和的 $1/\log m$ 冻结为 $1/L$，等同将 $z$ 改动 $O_B(T/(ML))$。由该节在稍大圆盘上的包络与柯西估计，每项核改动 $O_B(T/M)$。直接乘 $\Lambda\ll L$ 求和已足够。将 $n<m$ 改为 $n<M$ 并在非正反射端取零，每目标至多损失 $O_B(TL^2)$。多出的 $M\le n<M+T$ 上仍有 $U_z(n)\ll_B L$，因为同一乘积分解在 $n\le2M$ 时大素因子个数仍有固定上界。所以由转移式 (1)，

$$
\sum_{m\in\mathcal N}(A_m(z)+Z_m(z))
 =T\sum_{\substack{1\le n<M\\2\nmid n}}U_z(n)+o_B(MT).              \tag{4}
$$

右边的奇数和与窗口无关。

先取 $\sigma=1$、$T_0=2\lfloor M^{2/5}/2\rfloor$。在这个窗口可无条件使用[有符号逐行式 (1)](SHORT-SIGNED-ROWS.md)。每个 $r$ 的乘数 $\exp(z\log r/\log m)$ 上确界与总变差均为 $O_B(1)$，$r\le M^{1-\eta}$ 可取 $\eta=1/4$。分部求和得到 $\sum Z_m(z)=o_B(MT_0)$。用 (3)、(4) 消去 $T_0$，

$$
\sum_{\substack{1\le n<M\\2\nmid n}}U_z(n)=(1+z)e^z M+o_B(M).
$$

代回任意允许的窗口再扣 (3)，即得 (1) 第一式。第二式用 $\log m/\log R_m=3/2+O(M^{-1/3}/L)$，按[小约数篇式 (1)](TWISTED-SMALL-DIVISORS.md)在稍大圆盘上 $Z_m(z)/S_m\ll_B1$，柯西估计允许统一换成 $3/2$。长窗只标定线性均值，未将其例外集移到短窗。

## 4. 在每个中心两侧必然看见哪些变化

令 $f_m(y)=C_m(y)/S_m$，$R(m)=-\max(f_m(1/20),f_m(\sqrt2/20))$。$R(m)$ 就是选择规则产生的第一项。它不超过 $-f_m(1/20)$，故 $\langle R\rangle\le o(1)$。由紧带上一致有界，对每个固定 $a>0$，

$$
\boxed{\#\{m\in\mathcal N:R(m)\le a\}\gg_a T.}                    \tag{5}
$$

确实，若 $R\ge-C$，所列集合的加权比例至少为 $(a-o(1))/(a+C)$，再用 (2) 和柯西不等式换回个数。取 $a=1/2$，若 $R(M)>47/50$，两侧各有正比例目标使该读数下降超过 $11/25$。对任何事先固定的一项 $(-1)^k f_m(k\theta_b)$ 也有 (5)。不能取交集，也不能把首频的最小化移到后续倍频上。

在 $[-B,B]$ 预设任意概率测度 $\nu$，甚至可依赖中心 $M$。令范数为 $L^2(\nu)$，由 (1) 展开平方，

$$
\left\langle\|f_m-f_M\|^2\right\rangle
 =\|f_M\|^2+\left\langle\|f_m\|^2\right\rangle+o_B(1).             \tag{6}
$$

若 $\|f_M\|\ge c>0$，则两侧各有 $\gg_{B,c}T$ 个目标满足 $\|f_m-f_M\|\ge c/2$，理由同 (5)。例如可将[积分门槛第一行](PHASE-ENERGY-THRESHOLD.md)的固定区间取归一化长度测度，再把门槛除以区间长。对只保证零频偏低的情形，直接用 $y=0$ 即可。

另由 (1) 在零频及[零频主项](../research-quantum/CROSS-PAIR-DIVISOR-MAIN.md)，$\langle G_w(m)/S_m\rangle=1+o(1)$。故对任意固定 $\eta\in(0,1)$，正比例邻居满足 $G_w(m)\ge(1-\eta)S_m$。这里同样使用逐点有界和 (2)。若中心是无分拆反例，这些邻居必须发生量级为 $M$ 的加权跳跃。

**含义。** 要让异常沿邻居传播，必须能选到避开上述跳跃的一批目标，或说明改变频率后会产生另一类可累计的异常。上述推导容许一个孤立反例，也容许每个窗口都含例外。它没有证明 C0006 对任意指定偶数成立。
