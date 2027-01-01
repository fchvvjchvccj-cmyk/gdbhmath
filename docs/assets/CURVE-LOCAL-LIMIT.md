# 同时指定整数幂和与一个光滑读数的局部极限

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-c)　·　[曲线等和、局部幂和与多线性映射](../contents/2027-01-01.md#area-2)

2027-01-01 · [细尺度均值](CURVE-FINE-MOMENTS.md) · [实幂和在短区间的应用](CURVE-LOCALIZED.md)

短段上一条实数不等式有时会强迫前几个整数幂和完全确定。这时主项中既有实数密度，又有整数同余限制。本篇给出一个对全部移动目标一致的公式。它也适用于本来就同时给定整数幂和与一个光滑读数的问题。本文和下篇均为纸面证明。

## 1　条件与记号

令 $r\ge2$，$d=r-1$，$0<a\le1/r$，$H=X^a$，$\beta=1-a$，$J$ 是固定有正长度的紧区间。取整数 $h\in HJ$。设 $f=f_X$ 在包含 $0$ 和 $HJ$ 的区间满足[细尺度均值的导数条件](CURVE-FINE-MOMENTS.md)，即 $|f^{(j)}|\asymp_j X^{-j}$。只用有限阶。令

$$
b_j=X^j f^{(j)}(0)/j!,\quad
 G(h)=X^{\beta r}\left(f(h)-\sum_{j=0}^d b_j(h/X)^j\right)
      =b_r(h/H)^r+O(X^{-\beta}).
$$

求和区间可随 $X$ 改用端点在固定紧集、长度有固定正下界的区间 $J$，下述误差一致。$b_r$ 可随 $X$ 变化，始终与 0 有固定正距离。

给定精度 $T$，假设

$$
T>\beta r,\qquad
 \text{并且}\quad a>1/(r+1)\quad\text{或}\quad T<r . \tag{1}
$$

后一行的逻辑是两个备选条件至少成立一个。令 $L=X^{T-\beta r}$。取整数向量 $v=(v_1,\ldots,v_d)$ 和实数 $y$。记 $A(v,y)$ 为满足

$$
\sum_{i=1}^s h_i^j=v_j\quad(1\le j\le d),\qquad
 \left|\sum_{i=1}^s G(h_i)-y\right|<\tau/L \tag{2}
$$

的有序解数，$\tau>0$ 固定。注意误差是在减完前 $d$ 阶、重新放大后给出的。

**实数因子。** 记 $\rho_{r,J,b}$ 为 $J^s$ 上 Lebesgue 测度经

$$
(t_i)\longmapsto
 \left(\sum t_i,\ldots,\sum t_i^{r-1},b\sum t_i^r\right)
$$

推前的连续密度。它含完整的区间长度因子，未除以 $|J|^s$。存在性见第 3 节。

**整数因子。** 令 $P_d(h)=(h,\ldots,h^d)$。定义

$$
B(q,u)=\frac1q\sum_{h\bmod q} e(u\cdot P_d(h)/q),\qquad
 \mathfrak S_{d,s}(v)=\sum_{q\ge1}\ \sum_{u\bmod q}^{*}
 B(q,u)^s e(-u\cdot v/q).
 \tag{3}
$$

星号指 $\gcd(q,u_1,\ldots,u_d)=1$。$q=1$ 项为 1。

**定理 1。** 令 $p=2M(a,T)$ 为[细尺度递推](CURVE-FINE-MOMENTS.md)得到的充分偶次矩。若 $s>p$，则存在 $\eta>0$，一致于 $v,y$ 有

$$
\boxed{
 A(v,y)=\frac{H^{s-Q_d}}{L}
 \left[
 2\tau\,\mathfrak S_{d,s}(v)\,
 \rho_{r,J,b_r}\big(v_1/H,\ldots,v_d/H^d,y\big)
 +O(X^{-\eta})\right].}\tag{4}
$$

这里 $Q_j=j(j+1)/2$。把严格不等式改成非严格也成立。误差是括号内的绝对误差，主项若接近零，不能把它当成相对误差。

在 (1) 下 $p\ge2Q_r$。事实上 $T>\beta r\ge r-1$，整段展开的 $K\ge r$。若末步从整数 $l$ 出发，则 $l+1\ge1/a\ge r$ 且 $K\ge l+1$。所以 $s>r^2$、$s>2Q_d$ 自动成立。

## 2　为什么混合积分只需同一个矩阶

写 $\alpha\in\mathbb T^d$，$\xi\in\mathbb R$，

$$
F(\alpha,\xi)=H^{-1}\sum_{h\in HJ\cap\mathbb Z}
 e\big(\alpha\cdot P_d(h)+\xi G(h)\big).
$$

对任意 $\nu\ge0$，

$$
\int_{|\xi|\le LX^\nu}\int_{\mathbb T^d}|F(\alpha,\xi)|^p\,d\alpha\,d\xi
 \ll_\varepsilon H^{-Q_d}X^{\nu+\varepsilon}.\tag{5}
$$

确实，用正交性和[正核比较](CURVE-FINE-MOMENTS.md)，左边至多为常数倍 $LX^\nu$ 乘以两组 $p/2$ 个点的低阶幂和完全相等且 $G$ 和相差 $O(1/L)$ 的概率。这个事件必使 $f$ 和相差 $O(X^{-T})$，因此概率至多为 $O(X^{-D(a,T)+\varepsilon})$。条件 (1) 保证

$$
D(a,T)=aQ_d+T-\beta r .
$$

因为前 $d$ 段只在端点处可能相接，从 $\beta r$ 到 $T$ 没有空隙。这就得到 (5)。归一化用 $H$ 或实际点数只差有界倍数。这个降维步骤省去了一套带离散和连续两类频率的独立均值估计。

## 3　三个所需的尾界

### 3.1　实积分

令

$$
I(w,z)=\int_J e(w\cdot P_d(t)+zb_rt^r)\,dt .
$$

一致有 $|I(w,z)|\ll (1+|w|+|z|)^{-1/r}$。事实上多项式相位的前 $r$ 阶导数在每个点给出系数的可逆三角变换，逆矩阵在固定紧集上有界。因此在每点至少一个导数的绝对值大于常数倍 $|w|+|z|$。按各导数等于正负这个界的位置，以及二阶导数的零点分割，忽略恒等的分界，得到有界多段。各段用相应的 van der Corput 积分估计即可。因 $s>r^2$，$I^s$ 在 $\mathbb R^r$ 绝对可积，方箱外尾量有幂节省。傅里叶反演给出 $\rho$ 的存在与连续性，乘上小正幂的频率仍可积，故密度有一致的 Hölder 模。端点和 $b_r$ 在允许的紧范围内变动时也有幂次连续性，可切在一个大方箱内先直接比较再用尾界。

### 3.2　有理频率

说明这里用的标准定量 Weyl 事实。对固定 $d$，在 $[-CH,CH]$ 内某个整数子段上，若未归一化的多项式和
$\sum_h e(\alpha\cdot P_d(h))$ 的绝对值超过 $H^{1-\omega}$，则有

$$
q\ll H^{C_d\omega},\qquad
 \|q\alpha_j\|_{\mathbb T}\ll H^{C_d\omega-j}\quad(1\le j\le d).\tag{6}
$$

这是 [Green 与 Tao 命题 4.3](https://annals.math.princeton.edu/wp-content/uploads/annals-v175-n2-p02-p.pdf#page=24)在一维环面上的应用。用 $e(t)$ 的实部或虚部检验等分布。子段长度至少 $H^{1-\omega}$，先在子段平移后的二项式基底得到估计，再乘 $d!$ 清分母，移回原坐标。平移量 $O(H)$ 使高一阶的误差最多多乘一次 $O(H)$，可并入同一估计。$C_d$ 可增大。

由 (6)，存在 $\sigma_d>0$ 使每个约分向量满足 $|B(q,u)|\ll q^{-\sigma_d}$。取 $H=q^2$ 并求完整周期。若超过 $H^{-\omega}$，取 $\omega$ 充分小，则 (6) 给出分母严格小于 $q$，所有误差小于 $1/q$。因原系数分母为 $q$，这会强迫较小分母同时清掉它们，矛盾。

还需要

$$
\sum_{q\le Q}\ \sum_u^* |B(q,u)|^{2Q_d}\ll_\varepsilon Q^\varepsilon.\tag{7}
$$

可从 Vinogradov 均值直接导出。取整数 $P\asymp Q^{2d+6}$，在各个 $u/q$ 附近作 $|w_j|\le cP^{-j}$ 的不交盒，$c>0$ 固定且小。不同约分向量至少有一坐标相隔 $\ge Q^{-2}$。对 $1\le h\le P$ 的归一化多项式和按余数类作黎曼求和，得到

$$
B(q,u)\int_0^1 e\Big(\sum_{j=1}^d w_jP^j t^j\Big)dt+O(q/P).
$$

积分模至少为 $1/2$。于是盒内每点的和的 $2Q_d$ 次幂加上 $O((q/P)^{2Q_d})$ 可控制 $|B(q,u)|^{2Q_d}$。积分后乘 $O(P^{Q_d})$，由[临界 Vinogradov 均值](https://arxiv.org/pdf/1512.01565#page=1)得 (7)，总误差 $O(Q^{d+1}(Q/P)^{2Q_d})$ 可忽略。$d=1$ 也可直接用正交性。结合 $|B|\ll q^{-\sigma_d}$，对 $s>2Q_d$ 的 (3) 得到绝对收敛和一致幂次尾界。

### 3.3　混合频率主区域以外的点态节省

取小常数 $\lambda>0$。令 $\mathcal M$ 为 $q\le X^\lambda$ 的所有约分向量周围的盒

$$
|\alpha_j-u_j/q|\le X^\lambda H^{-j}\quad(1\le j\le d)
$$

的并，距离按环面计算。取 $3\lambda<a$ 保证盒间不交。由 (6)，在 $\alpha\notin\mathcal M$ 时，任一子段上未乘 $e(\xi G)$ 的和除以 $H$ 都是 $O(X^{-c\lambda})$，其中 $c>0$ 只依赖固定参数。$G$ 的总变差为 $O(1)$，这是泰勒余项导数界。因此取 $0<b< c\lambda/2$，在 $|\xi|\le X^b$ 时分部求和仍有幂节省。

还有 $X^b<|\xi|\le LX^{\nu_0}$。令 $u_*=\beta r+\log_X|\xi|$。可以预先选取小的固定 $\nu_0>0$，使紧区间 $[\beta r+b,T+\nu_0]$ 被下列开区间覆盖

$$
(\beta k,k),\quad k\ge r .
$$

如果 $T<r$ 只需 $k=r$。否则由 (1) 从 $k=r$ 起每两个相邻区间都严格重叠。紧性保证只用有限个 $k$，且每个 $u_*$ 均可选到距两端有固定余量的一个。相位的 $k$ 阶导数绝对值为 $\asymp X^{u_*-k}$，与 $\alpha$ 无关。因此它至多为 $X^{-\delta}$，乘 $H^k$ 后至少为 $X^\delta$，其中 $\delta>0$ 可固定。$k=2$ 用二阶导数检验 $O(H\sqrt{\lambda_2}+1/\sqrt{\lambda_2})$，$\lambda_2=X^{u_*-2}$。$k\ge3$ 由 [Heath-Brown 定理 1](https://arxiv.org/pdf/1601.04493#page=3)得同样形式的幂节省，具体说归一化后三项分别为

$$
\lambda_k^{1/(k(k-1))},\quad H^{-1/(k(k-1))},\quad
 (H^k\lambda_k)^{-2/(k^2(k-1))}
$$

乘 $O_\varepsilon(H^\varepsilon)$，$\lambda_k=X^{u_*-k}$。综上，在 $|\xi|\le LX^{\nu_0}$ 中除 $\mathcal M\times[-X^b,X^b]$ 外有 $|F|\ll X^{-\sigma}$，其中 $\sigma>0$，允许依赖 $\lambda,b$。参数的选择顺序很重要，下面把 $\nu$ 取得比 $\sigma$ 还小。

## 4　合并并保留主项

用支撑在 $[-X^{-\nu/2},X^{-\nu/2}]$ 的光滑非负单位质量核，卷积内缩和外扩同样长度的 $[-\tau,\tau]$。所得两个函数分别从下和上夹住指示函数，对任一个记为 $\phi$。用 $\phi(L(\sum G-y))$ 替代 (2) 中的不等式。除以 $H^s/L$ 后，正交与反演给出

$$
\int_{\mathbb T^d\times\mathbb R}
 \widehat\phi(\xi/L)\,F(\alpha,\xi)^s e(-\alpha\cdot v-\xi y)
 \,d\alpha\,d\xi .\tag{8}
$$

以下每个误差都要比 $H^{-Q_d}$ 再小一个固定次幂。

* 取 $0<\nu<\min(\nu_0,\sigma(s-p)/4)$。光滑核在 $|\xi|>LX^\nu$ 的积分尾可用任意高次衰减压到所需大小。
* 在余下部分去掉主区域以外的项。用第 3.3 节给 $s-p$ 个因子，(5) 给另 $p$ 个因子，误差为 $O(H^{-Q_d}X^{\nu+\varepsilon-\sigma(s-p)})$。
* 在主区域写 $\alpha_j=u_j/q+w_j/H^j$。按模 $q$ 分组做黎曼求和，加上 $G$ 的一致逼近，得到

$$
F(\alpha,\xi)=B(q,u)I(w,\xi)
 +O\left(q(1+\|w\|+|\xi|)/H+|\xi|X^{-\beta}\right).
$$

这里 $\|w\|_\infty\le X^\lambda$，$|\xi|\le X^b$。换元的雅可比为 $H^{-Q_d}$。有 $O(X^{(d+1)\lambda})$ 个盒，各盒换元后体积 $O(X^{d\lambda+b})$。在起初选择 $\lambda$ 时要求 $(2d+5)\lambda<\min(a,\beta)$，再取 $b<\min(\lambda,(T-\beta r)/2,c\lambda/2)$，故替换 $F^s$ 的总误差合格。此处只用 $\widehat\phi$ 有界。
* 替换完成后，利用第 3.1、3.2 节的绝对可积与绝对收敛，才能无体积损失地把 $\widehat\phi(\xi/L)$ 换成 $2\tau$，代价为 $O(X^{-\nu/2}+X^b/L)$ 乘 $H^{-Q_d}$。再把 $q,w,\xi$ 的截断延至全域，幂次尾界仍适用。所得数恰是 (3) 和密度的乘积，乘 $2\tau H^{-Q_d}$。

上下两个函数给出同一主项和幂节省，证毕。全程没有用到 $v$ 或 $y$ 的大小。若把部分变量换成负号，可在傅里叶表达式中把对应因子取共轭，实数映射和 (3) 中同样改变符号。上界和尾界不变。

## 5　两个常用推论

**纯整数版。** 若只固定前 $l$ 个整数幂和 $v$，$s>2Q_l$，则

$$
\#\{(h_i)\in(HJ\cap\mathbb Z)^s:\sum_iP_l(h_i)=v\}
 =H^{s-Q_l}\left[\mathfrak S_{l,s}(v)
 \rho_{l,J,1}\big((v_j/H^j)_{j\le l}\big)+O(H^{-\eta})\right]. \tag{9}
$$

这是标准圆法的使用。删去连续频率 $\xi$，用 Vinogradov 均值直接取代 (5)，(6) 给出盒外节省，第 3.1 节对 $l$ 维频率适用，第 4 节余下步骤不变。这也证明 (9) 对所有目标一致。$l=1$ 同样适用。

**从单条不等式恢复全部候选。** 在 (1) 中若仅指定 $|\sum f(h_i)-z|<\tau X^{-T}$，只需枚举 $O(1)$ 个 $v$ 并把 (4) 相加。第 $j$ 个整数需满足 $|v_j|\ll H^j$。固定较早整数后，所有后续项的绝对值之和至多 $O(X^{-\beta(j+1)})$，而该项步长 $\asymp X^{-j}$。因 $j<r$ 且 $a\le1/r$，有 $\beta(j+1)\ge j$，故可能整数只有有界多个。对每个完整候选取

$$
y=X^{\beta r}\Big(z-sb_0-\sum_{j=1}^d b_jX^{-j}v_j\Big).
$$

仅保留 $|y|=O(1)$ 的候选即可，常数取到覆盖 $G$ 的可能和。$a<1/r$ 时，充分大的 $X$ 下最多一个候选。不同 $v$ 的解不交。这个推论和带负号的版本一起说明，在这里的严格高矩范围内，[细尺度上界](CURVE-FINE-MOMENTS.md)中的 $X^\varepsilon$ 可以去掉。

### 输入本来就给定了低阶矩时，可以扩大取样范围

在 (2) 的前 $d=r-1$ 个等式是外加条件时，可把 $a\le1/r$ 放宽到 $a<1$。仍要求 (1) 和 $T>\beta r$，把 $p$ 换成 $2Q_K$，$K\ge\lceil T/\beta\rceil-1$。取 $s>2Q_K$，结论 (4) 成立。$a$ 可在上述开条件的任意固定紧子集上变化，只需对全体 $a$ 取同一个足够大的 $K$。若只是在 $a=1/r$ 处跨越，也无需另切区间。

只需另证 (5)。按第 2 节把积分上界还原成混合事件。对整段作 $K$ 阶泰勒展开，按[整数盒的逐阶计数](CURVE-FINE-MOMENTS.md)使用临界均值。前 $d$ 个整数差必须正好是 0，给出 $H^{-Q_d}$ 的因子，后面第 $j$ 项提供的指数为

$$
\big(\min(T,j,\beta(j+1))-\beta j\big)_+ .
$$

由 (1)，$j\ge r$ 的这些指数之和为 $T-\beta r$。未参与筛选的高阶项给出零增益。故事件概率至多为 $H^{-Q_d}L^{-1}X^\varepsilon$，足以证明 (5)。余下各步只用到 (1) 和这些严格不等式的固定余量。这项扩展适合在[临界宽度问题](CURVE-CRITICAL.md)中先人为选好几阶整数矩，再对最后一个读数求解。

## 6　哪些同余限制会留下来

令 $\Lambda_l$ 为所有 $P_l(n)$，$n\in\mathbb Z$ 生成的整数格。用带符号的第一类 Stirling 数 $c(j,i)$ 展开下降阶乘 $(x)_j=\sum_{i=1}^j c(j,i)x^i$，则

$$
v\in\Lambda_l
 \iff
 \sum_{i=1}^j c(j,i)v_i\equiv0\pmod{j!}\quad(1\le j\le l).
 \tag{10}
$$

必要性由 $(n)_j=j!\binom nj$。充分性来自整数单位下三角的基底变换，以及矩阵 $(\binom nj)_{1\le j,n\le l}$ 为对角全 1 的三角矩阵。格的指数 $D_l=\prod_{j=1}^l j!$。依次指定各坐标时，每个新坐标在模 $j!$ 下恰有一个允许的剩余类。

对每个固定 $l$，存在 $s_0(l)$，使得所有 $s\ge s_0(l)$、所有 $v\in\Lambda_l$ 均有 $\mathfrak S_{l,s}(v)\ge D_l/2$。格外没有解。证明只需注意 (3) 中 $|B(q,u)|=1$ 当且仅当相位对每个整数均为 1，因为 $h=0$ 项为 1。这些有理向量恰是 $\mathbb Z^l/\Lambda_l$ 的全部 $D_l$ 个字符。在格上它们各给出 1。其余各项的绝对值之和由第 3.2 节及控制收敛随 $s\to\infty$ 趋于 0。指数 $s$ 的下限只依赖 $l$，不随目标变化。格外的系数也可由平移上述字符求和直接看出为零。

* $l=1$ 时恒有 $\mathfrak S=1$。
* $l=2$ 时只需 $v_2\equiv v_1\pmod2$。在格上 $s\ge12$ 即有一致正下界。若 $q\ge3$ 且 $(u_2,q)>1$，平移 $h$ 一个 $q/(u_2,q)$ 可知约分向量的和为零。否则将平方模按差 $h-h'$ 求和，只有 $q\mid2(h-h')$ 有贡献，得 $|B|\le\sqrt{2/q}$。$q=1,2$ 的非零项在格上合计 2。其余绝对值之和至多 $64\sum_{q\ge3}q^{-4}\le128/81<2$。
* **精确门槛。** 在 $s>2Q_l$ 的范围内，[全部模数的矩表示定理](CURVE-LOCAL-MOMENTS.md)给出全格一致正性的充要条件
  $s\ge W(l)=\sum_{t\ge0}2^t(2^{\lfloor l/2^t\rfloor}-1)+{\bf1}_{l=3}$。这里只要求有某个正常数下界，未指定为 $D_l/2$。这一步需要对全部素数幂构造可继续提升的解，仅凭 $s>2Q_l$ 不够。若 $s<W(l)$，仍可直接使用带 $\mathfrak S$ 的计数公式。

**来源与范围。** 联立方程和不等式的思路可参见 [Poulias 博士论文第 3 章](https://research-information.bris.ac.uk/ws/portalfiles/portal/271328020/Final_Copy_2021_03_23_Poulias_K_PhD.pdf#page=68)。[Green–Tao 的定量 Weyl 结论](https://annals.math.princeton.edu/wp-content/uploads/annals-v175-n2-p02-p.pdf#page=24)、[高阶导数检验](https://arxiv.org/abs/1601.04493)、[Vinogradov 均值](https://arxiv.org/abs/1512.01565)及圆法是既有输入。本篇着重的是 (1) 怎样随短区间宽度选取精确幂和、(5) 如何直接从一维均值取得足够矩阶，以及 (4) 对任意实目标和格点目标的一致性。
