# 奇特征二阶矩的截断、真表误差与判存半径

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-z)　·　[38　零配对模型与频谱检验](../INDEX.md#t38)

第五轮 · [总表](ZERO-PAIR-INFORMATION.md) · [候选计数](ZERO-PAIR-ENTROPY.md) · [典型值](ZERO-PAIR-TYPICAL.md)

以下为纸面推导。原始投影及无限高度显式公式见 Li–Liu [§1.3](https://hexagonmath.org/pdf/2612.01076v1#page=5)、[§8，尤其式 (8.1)–(8.10)](https://hexagonmath.org/pdf/2612.01076v1#page=54)。本篇独立给出候选版投影，另对缺失欧拉因子使用一次较小模数的正交性，并核算素数幂、有限高度、舍入与候选容差。文中的 $\eta$ 指与候选表比较的半径，原文式 (8.8) 用同一字母比较的中心不同。

## 1. 一张表上的有限恒等式

设 $M>4$ 偶，$L=\log M$。$w\ge0$ 为固定非零光滑函数，支撑在 $[1/3,2/3]$，$w(1-u)=w(u)$。写 $w_n=w(n/M)$，$a_n=X_n w_n\log n$，$1\le n<M$。所有特征在非单位上延为零。用 $\mathbb E_-$ 表示模 $M$ 的全部 $\varphi(M)/2$ 个奇特征的平均，含非本原特征。定义

$$
D_X=\frac1M\sum_{(n,M)=1}a_n^2,\quad
 Q_X=\mathbb E_-\left|\frac1{\sqrt M}\sum_n a_n\chi(n)\right|^2,\quad
 G_w(X)=\frac1M\sum_{(n,M)=1}a_n a_{M-n}.
$$

从全体特征和中扣除乘 $\chi(-1)$ 的和，单位 $n,m$ 上得

$$
\mathbb E_-\chi(n)\overline{\chi(m)}
 =\mathbf1_{n\equiv m\bmod M}-\mathbf1_{n\equiv-m\bmod M}.
$$

在所用范围两条件分别等价于 $n=m$ 和 $n+m=M$。展开平方立即得到

$$
\boxed{D_X-Q_X=G_w(X),\qquad 0\le Q_X\le D_X.} \tag{1}
$$

同式适用于任意实振幅，第二个不等式用到反射积非负。$G_X=\sum_{1\le n\le M/2}X_nX_{M-n}$ 是全表无序计数。$G_X=0$ 蕴含 $Q_X=D_X$。逆向只得到单位且权正的窗口内无配对。中心 $M/2$、非单位、权的零集和窗口外都需另查。若 $w\equiv0$，整个接口没有判别力。

## 2. 真素数表和零点矩的距离

以星号表示真素数表。以 $\Lambda$ 为下标时将 $X_n\log n$ 换为 von Mangoldt 函数。以下零点比较假定 $\mathrm{GRH}(M)$，即导子整除 $M$ 的所有本原 Dirichlet $L$ 函数满足 GRH。令

$$
F(t)=\int_0^\infty w(u)u^{-1/2+it}\,du,\quad
 Z_{\chi,T}=\sum_{\substack{\rho=1/2+i\gamma\text{ 属于 }L(s,\chi^*)\\|\gamma|\le T}}
 e^{i\gamma L}F(\gamma),\qquad C_{w,T}=\mathbb E_- |Z_{\chi,T}|^2 .
$$

$\chi^*$ 是诱导 $\chi$ 的本原特征，重数计入。两个高度坐标分别截到 $[-T,T]$，保留同一个 $L$ 函数内的全部有序零点对，含对角。复特征的正负高度分别读取，不对单个函数假设上下对称。高度差本身不决定 $F(\gamma)\overline{F(\gamma')}$。

**缺失欧拉因子的二阶矩。** 令 $P_\chi=M^{-1/2}\sum\Lambda(n)w_n\chi(n)$。原文命题 8.1 的显式公式给

$$
-Z_{\chi,\infty}=P_\chi+\tau+\sum_{p\mid M} E_{\chi,p},\qquad
 \tau=M^{-3/2}\int w(u)\frac{u^{-2}}{1-(Mu)^{-2}}\,du.
$$

写 $d=p^{v_p(M)}$，$s=M/d$。$E_{\chi,p}$ 仅在模 $d$ 的分量为主特征时存在。此时 $\chi$ 由模 $s$ 的奇特征 $\psi$ 提升，

$$
E_{\chi,p}=\frac{\log p}{\sqrt M}\sum_{k\ge1} w_{p^k}\psi(p^k).
$$

因支撑端点权为零，每个 $p$ 至多一个非零 $k$。模 $s$ 的特征在 $p^k$ 处等于诱导它的本原特征值。$s=1,2$ 时这样的奇特征不存在。若 $s>2$，对该子族求和，按全部奇特征数归一，得

$$
\mathbb E_- P_\chi\overline{E_{\chi,p}}=
 \frac{(\log p) w_{p^k}}{M\varphi(d)}
 \sum_{(n,M)=1}\Lambda(n) w_n
 (\mathbf1_{n\equiv p^k\bmod s}-\mathbf1_{n\equiv-p^k\bmod s}).
$$

无相应 $k$ 时取零。每类在全段至多 $d$ 个整数，$d/\varphi(d)\le2$。由 $\sum_{p\mid M}\log p\le L$，交叉项合计 $O_w(L^2/M)$。修正和的模长至多 $O_w(L/\sqrt M)$，平方同阶受控。$\tau$ 的交叉项由 $Q_\Lambda\le D_\Lambda\ll_w L$ 控制，最后一个界只需 Chebyshev 上界。故

$$
\boxed{|C_{w,\infty}-Q_\Lambda|\ll_w L^2/M.} \tag{2}
$$

这是对原文式 (8.4) 在全部奇特征平均下的收紧。只取任意小子族时不能沿用这个正交性估计。

**真素数与真素数幂。** 记 $J_w$ 为窗内非零权处的真素数幂 $p^k,\ k\ge2$ 的个数，$H=\|w\|_\infty^2 L^2J_w/M$。有 $0\le D_\Lambda-D_*\le H$ 和 $0\le G_w(\Lambda)-G_w(*)\le2H$。由 (1)，$|Q_\Lambda-Q_*|\le2H$。平方按 $\pi(\sqrt M)$ 计，三次以上至多 $O(M^{1/3}L)$ 个，故 $2H\ll_w L/\sqrt M$。这些估计没有假定任何素数配对存在。

**高度尾与认证。** 对任意固定 $b>0$，$F,F'$ 由分部积分任意幂衰减。[Bennett、Martin、O'Bryant、Rechnitzer 的零点计数](https://arxiv.org/abs/2005.02989)在相邻高度相减给 $j\le|\gamma|<j+1$ 内 $O(\log(M(j+3)))$ 个零点，小高度用固定高度上界。故 $T\ge2$ 时

$$
|Z_{\chi,\infty}-Z_{\chi,T}|\le R_b
 =K_{w,b}\frac{L+\log(T+3)}{(1+T)^b}.
$$

若清单含重数、截断归属正确，每个高度的绝对误差 $\le\xi\le1$，则由 $(e^{itL}F(t))'$ 的衰减逐段求和，单个振幅的附加误差 $\ll_w L^2\xi$。重数漏记与跨越端点须另列误差。令 $E=R_b+K_w L^2\xi+e_{\rm amp}$，其中 $e_{\rm amp}$ 覆盖其余单振幅数值误差。读到的均方值为 $\widehat C$，另有标量误差 $e_{\rm out}$。三角不等式和平方差给出真表通过的充分半径

$$
\boxed{|Q_*-\widehat C|\le e_T
 =2H+K'_wL^2/M+2\sqrt{C_{w,\infty}}E+E^2+e_{\rm out}.} \tag{3}
$$

右端未知范数可换成 $\sqrt{D_\Lambda}+|\tau|+\|w\|_\infty L/\sqrt M\ll_w\sqrt L$。需要有限数值证书时，式 (2) 的界可直接取 $8\|w\|_\infty^2L^2/M+2|\tau|\sqrt{D_\Lambda}+(|\tau|+\|w\|_\infty L/\sqrt M)^2$，来自上面每类至多 $d$ 项的估计。$K_{w,b}$ 仍须用所选权的导数范数和零点计数常数落实。精确截断取 $\widehat C=C_{w,T}$，所有舍入项为零。对任意固定 $a,B>0$，$T=L^a$ 且选足够大的固定 $b$，精确截断的 (3) 为 $o(L^{-B})$。这是充分高度，未给必要高度或零点生成算法。

## 3. 对角线的一致误差

按[第四轮模型](ZERO-FACTOR-FIBERS.md)，$h=\lfloor M^\theta\rfloor$，$0<\theta<1/2$，$y=\exp(L^\beta)$，$0<\beta<1$。块长在 $[h/2,3h]$，各块总量和真表相同，窗内禁用 $p\le y$ 的零类。此处不需要乘积单射。先去掉互素限制，所得对角线记为 $\widetilde D_X$。因 $X_n^2=X_n$，函数 $w(n/M)^2\log^2 n$ 延零后 Lipschitz 常数 $O_w(L^2/M)$。每块抵消一个常数，所有块合计只有 $O(M/L)$ 个 1，故

$$
|\widetilde D_X-\widetilde D_*|\ll_w hL/M .
$$

真表在窗内非单位只有可能是 $M/2$。候选非单位必须被某个 $p\mid M,\ p>y$ 命中。这类素数个数 $\le L/\log y$，其倍数总量 $\le ML/(y\log y)$。于是存在与 $X$ 无关的界

$$
\boxed{-\delta_-\le D_X-D_*\le\delta_+,\quad
 \delta_-\ll_w hL/M+L^{3-\beta}/y,\quad
 \delta_+\ll_w hL/M.} \tag{4}
$$

这蕴含所问的 $O_w(hL^2/M+L^3/y)$。若固定窗内全部非单位成员位为真值，两向均只需 $\delta_{\rm blk}=O_w(hL/M)$。不依赖任何哥德巴赫下界。实际用块报告可把每块内权换为上下极值，得到不需要定位真素数的区间。

## 4. 零侧的整体保留和排除

加入检验 $|Q_X-\widehat C|\le\eta$。令 $d=D_*-\widehat C$，$\delta=\max(\delta_-,\delta_+)$，$Z_0$ 是原报告零侧数。则

* $\eta<\operatorname{dist}(0,[d-\delta_-,d+\delta_+])$ 时 $N_0=0$。
* $\eta\ge\max(|d-\delta_-|,|d+\delta_+|)$ 时 $N_0=Z_0$。
* 总有 $Z_0\mathbf1_{|d|+\delta\le\eta}\le N_0\le Z_0\mathbf1_{|d|\le\eta+\delta}$。夹层内各零模型可能有不同 $D_X$，不能断言共同跳变。

因为 (1) 把零侧的 $Q_X$ 化为 $D_X$。精确首个通过半径是 $\min_{G_X=0}|D_X-\widehat C|$，仅在 $Z_0>0$ 时定义。由 (3)，$|d-G_w(*)|\le e_T$。于是 $G_w(*)>\eta+e_T+\delta_-$ 足以排除零侧，$\eta\ge G_w(*)+e_T+\delta$ 足以保留全部零侧。更可操作的证书是从块报告导出下界 $\underline D$，验证 $\underline D>\widehat C+\eta$ 且已证明真表通过，则每个通过者都有 $G_w(X)>0$。若只知 $N_0=0$ 而没有真表通过的证明，则无此推论。

令 $c_w=\int w^2$，$\ell_w=\int w(u)^2\log u\,du$。在 $\mathrm{GRH}(M)$ 下，原文式 (8.5) 配合上面的幂次扣款给 $D_*=c_wL+\ell_w+O_w(L^3/\sqrt M)$。原文 Hypothesis PC 是 $C_{w,\infty}=c_wL+\ell_w-c_w\mathfrak S(M)+o(1)$。因此在 $e_T=o(1)$ 时零侧半径集中在 $c_w\mathfrak S(M)+o(1)$，这一步另需 PC。仅证 $\widehat C\le\underline D-\epsilon$ 且 $\epsilon>e_T$ 已足以判真表有表示，要求比加性渐近弱。本文没有给出每个大偶数的这条单侧谱估计。
