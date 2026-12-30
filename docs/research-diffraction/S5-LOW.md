# 方向五 · 共用截断规则的行质量与 C0005

整理　**Le Cao**　·　[首页](../../README.md) · [总索引](../README.md) · [衍射、频谱与临界距离](../contents/research-diffraction.md)

2026-12-17 · 第八轮 · [索引](README.md) · [共同对照](../research-quantum/SPECTRAL-SIGN-ROUND.md) · [草案](../conjectures/C0005.md) · [闭路](S5-LOOPS.md)

**结论。** 对共用的窄测试函数、硬截断及保留全部解析项的实现，在局部 Weil 型正定的尺度上，任意固定 $0<\alpha<1$、$T=M^\alpha$，都有

$$
\boxed{\quad E(\Lambda_T)\ll_{A,\alpha} M/(\log M)^A,\qquad
 |\mathcal E_T(M)-E(\Lambda)|\le E(\Lambda_T).\quad} \tag{1}
$$

$A>0$ 可任意固定。因而在沿所讨论序列均有正定性的前提下，这个实现的数值恢复目标与该序列上的 [C0001](../conjectures/C0001.md) 等价。该结论同时覆盖下列归一化闭路。有符号压缩可以保留方向，(1) 不能推出预测正确率接近 $1/2$。C0005 仍是草案，其他恢复规则需另证。

一阶估计与[方向一](../research-quantum/PHASE-1-LOWPASS.md)、[方向二](../research-quantum/CROSS-PAIR-2-SPECTRAL.md)同期重合。方向一另控制逐行更换扩张的差，方向二另证二阶行矩。以下第 4、5 节分别讨论闭路的点态增益与混合频率集中，后者允许非可分离的耦合。

## 1. 正定范围、归一化和完整恢复

令 $M$ 为大偶数，$a=L=\log M$。以下假定 Suzuki 的 $Q_W^a>0$，即以某个正数乘 $L^2(-a,a)$ 的平方范数为下界。这个数可随 $a$ 变化。$H=D_{a,\theta}$ 是在型空间中取的微分算子自伴扩张，区别于定义型的算子 $A_a$。记

$$
d\nu_\theta=\sum_{\lambda\in\Gamma_{a,\theta}}m_\lambda\delta_\lambda,\quad
 m_\lambda=J_a(\lambda,\lambda)^{-1},\qquad
 \widehat u(t)=\int u(x)e^{itx}\,dx .
$$

根据 [Suzuki 式 (1.2)、定理 1.1 和命题 2.2](https://arxiv.org/pdf/2611.33001#page=3)，对 $u\in C_c^\infty(-a,a)$ 有 $W(u)=\int\widehat u\,d\nu_\theta$，绝对收敛。在 $a=\log M$ 构造整个型时，卷积差的范围到 $2a$，须计入 $p^j\le M^2$ 的算术数据。以下先当带权清单已给定。RH 足以使正定性对所有 $a$ 成立，本篇没有证明它。

用共用的 $\phi(v)=\exp(1-1/(1-16v^2))$（$|v|<1/4$，其余置零），$u_y(x)=\phi(M(x-\log y))$，$2\le y<M$。相邻正整数对数间距至少 $1/M$，最后一项到 $a$ 也至少 $1/M$。支撑在 $(0,a)$，仅命中 $y$ 一点，故

$$
\widehat u_y(t)=y^{it}\widehat\phi(t/M)/M,\qquad
 \Lambda(y)=A_y-\frac{\sqrt y}M\operatorname{Re}\int
                 \widehat\phi(t/M)y^{it}\,d\nu_\theta(t).
 \tag{2}
$$

其中 $A_y=\sqrt y A(u_y)$。代入 (1.2) 的两个解析积分，利用
$e^{x/2}/(e^x-e^{-x})=\sum_{j\ge0}e^{-(2j+1/2)x}$ 抵消 $j=0$ 项。写 $\Phi(z)=\int\phi(v)e^{zv}\,dv$，

$$
A_y=\frac1M\left[y\Phi(1/(2M))-\sum_{j\ge1}y^{-2j}\Phi((2j+1/2)/M)\right]. \tag{3}
$$

全篇规定 $y=1$ 时所有恢复列均为零。没有把局部清单逐个替换成 ζ 零点。[固定序号收敛定理](https://arxiv.org/pdf/2610.32704#page=1)不足以作这样的替换。

## 2. 局部谱质量界

对所有 $\theta$，$a\ge1$ 在正定范围内，

$$
\nu_\theta([t-1,t+1])\ll\log(2+|t|). \tag{4}
$$

选实偶非负 $h\in C_c^\infty(-1/8,1/8)$，归一化使 $\widehat h$ 在 $[-1,1]$ 上至少为 1。令 $g=h*\widetilde h$，$\widetilde h(x)=\overline{h(-x)}$。用 $e^{-itx}g(x)$ 作 (2) 以前的局部检验，谱侧非负且覆盖待估区间。支撑不碰 $\pm\log n$（$n\ge2$）。解析端与 $t=0$ 时之差，光滑积分有界，奇异积分只需估计

$$
\int_0^{1/4}|1-\cos(tx)|\,dx/x\ll \log(2+|t|).
$$

这给出 (4)。控制的是正权重的和，无需任何最小谱隙或统一的正定常数。

## 3. 采样与 Möbius 行范数

对任意有限有符号或复测度 $\sigma$，支撑在 $[-T,T]$，写

$$
D_\sigma(x)=\int e^{itx}\,d\sigma(t),\qquad
 B^2=\sum_{k\in\mathbb Z}|\sigma|([k,k+1))^2 .
$$

其中 $|\sigma|$ 为总变差测度。对 $1\le T\le M$，

$$
\sum_{2\le y<M}\frac{y}{M^2}|D_\sigma(\log y)|^2\ll B^2 . \tag{5}
$$

证明先在任意长 2 的实区间对 $|D_\sigma|^2$ 积分。用固定非负光滑上盖的平移，展开后核的模 $\ll(1+|s-t|)^{-2}$。按整数段求和，并用 $2uv\le u^2+v^2$，得到 $O(B^2)$。同理 $D_\sigma'$ 的局部平方积分为 $O(T^2B^2)$。在 $Y\le y<2Y$，$\log y$ 的间隔至少 $1/(2Y)$。对每个点在其右取长 $1/(4Y)$ 的不交段，将点值平方用段内均值加 $2\int|D_\sigma D_\sigma'|$ 控制。故不带权的平方和 $\ll(Y+T)B^2$。按倍长段乘 $2Y/M^2$ 求和得 (5)。

令 $F_r(w)=\log r\sum_{d^3>M,\ rd<M}\mu(d)w(M-rd)$，$E(w)=\sum_{r\ge2}|F_r(w)|$。任意列满足

$$
E(w)\le L\sum_{y<M}\tau(M-y)|w(y)|
 \ll \sqrt M L^{5/2}\|w\|_2, \tag{6}
$$

因为 $\tau^2\le d_4$ 且 $\sum_{n\le M}d_4(n)\le M(1+L)^3$。真正需要把 (6) 与 Möbius 抵消分开的是 $A_y$。由 (3)，这列有绝对有界的上确界和总变差（正的线性项与负的递减幂分别单调）。对每个 $r$，沿 $d$ 部分求和，[Davenport 界的零频特例](https://aif.centre-mersenne.org/item/10.5802/aif.2401.pdf)给每个有效端点 $x\ge\lfloor M^{1/3}\rfloor$ 的 $\sum_{d\le x}\mu(d)\ll_H x L^{-H}$。位置 1 单独置零也只多一个有界跳点。于是

$$
E(A)\ll_H ML^{2-H}.
$$

取 $\sigma=\mathbf1_{[-T,T]}\widehat\phi(t/M)\nu_\theta$，有 $B\ll \sqrt{1+T}\log(2+T)$。结合 (5)(6) 及三角不等式，得到更精确的

$$
E(\Lambda_T)\ll_H ML^{-H}
 +\sqrt{M(1+T)}L^{5/2}\log(2+T). \tag{7}
$$

例如 $T=o(M/L^7)$ 已足以给 $o(M)$。由半范数的反三角不等式得 (1)。这里没有假定高频尾小，也没有估计 $E(\Lambda)$ 本身。

## 4. 二至四阶及一般的有界增益后处理

令 $D_y=\operatorname{Re}D_\sigma(\log y)$，$N=\max(1,\int d\sigma)$。对 $T\le M$，$\widehat\phi(t/M)$ 为正，因 $\cos(tv/M)>0$ 在支撑上成立，所以 $|D_y|\le N$。定义

$$
w_q(y)=A_y-\frac{\sqrt y}{M}\frac{D_y^q}{N^{q-1}},
 \qquad q=1,2,3,4 . \tag{8}
$$

第一阶为共用实现，后三阶来自[投影闭路](S5-LOOPS.md)的加权总和。所有阶同时满足 (7)，甚至允许逐个 $y$ 将 $D_y$ 换成任意满足 $|f_y|\le K|D_y|$ 的实值。此时第二项多因子 $K$。任意固定对数幂的 $K$ 不改变固定 $\alpha<1$ 时的结论。由此得出必要代价。若在 $E(\Lambda)\ge\varepsilon M$ 的尺度上将相对全零输出的误差至少降低 $\delta M$，$\delta>0$ 固定，则

$$
K\gg_\delta \frac{\sqrt{M/(1+T)}}{L^{5/2}\log(2+T)} .
$$

未声称这么大增益就足够。直接读取包含外部算术数据的矩阵元不一定服从此限制。

**符号与数值的差异。** 令 $\sigma_r=\operatorname{sign}_+F_r(w_q)$，零取正。若 $p$ 为按 $|F_r(\Lambda)|$ 加权的正确率，则

$$
(1-p)E(\Lambda)\le\sum_r |F_r(\Lambda)-F_r(w_q)|,\qquad
 S=(2p-1)E(\Lambda).
$$

例如把任意非零列乘很小的正数可保持所有符号。故 (7) 并不估计 $p$ 或 $S$。C0005 的共同实现若成立，可以通过 (1) 推出 C0001。反过来 C0001 也会使这一实现与恒零恢复同时达标。用预测优势推进强猜想还需独立估计真列上的 $S$。这与[早期参考波的相位问题](ARITHMETIC-BISPECTRUM.md)一样，近似列在若干范数上的小量不能直接转化为未知残差的符号。

## 5. 不要求分离变量的混合闭路

取同一截断清单，$b_i=m_i\widehat\phi(\lambda_i/M)\ge0$。各条边配一个复数 $a^{(j)}_{ik}$，其模不超过 1，令 $(B_j)_{ik}=\sqrt{b_i b_k}\,a^{(j)}_{ik}$，取 $\epsilon_j\in\{-1,1\}$，$q\ge2$。在指定谱规范下构造矩阵，换基时整体共轭。若边系数来自独立观测，最多还须 $2qn^2$ 个实坐标。公开的差核 $a^{(j)}_{ik}=f_j(\lambda_i-\lambda_k)$ 或公开参考相位无需新增坐标。考察

$$
D(x)= N^{1-q}\operatorname{Tr}\left(\prod_{j=1}^q e^{i\epsilon_j H_T x}B_j\right),
 \qquad w(y)=A_y-\frac{\sqrt y}M\Re D(\log y).
$$

即使 $D_\sigma(\log y)=0$，这个混合迹也未必为零。令 $\rho$ 为下列复原子测度，$i_{q+1}=i_1$，

$$
\rho=N^{1-q}\sum_{i_1,\ldots,i_q}
  \left(\prod_{j=1}^q b_{i_j}a^{(j)}_{i_j i_{j+1}}\right)
  \delta_{\sum_j\epsilon_j\lambda_{i_j}} .
$$

则 $D=D_\rho$。固定其余 $q-1$ 个编号时，每个单位区间只允许最后的 $\lambda$ 落在一个单位带中。由 (4)，$|\rho|([k,k+1))\ll\log(2+T)$，总变差 $\le N\ll (1+T)\log(2+T)$。故只要 $qT\le M$，(5)–(7) 原样成立，常数甚至不依赖 $q$。这一步使用最后一条谱线上的质量预算，允许其余边有任意相关性。

再一般地，若任意外部测量给出支撑在 $[-M,M]$ 的混合频谱 $\rho$，按上述固定规则恢复，且比全零输出减少至少 $\delta M$ 的行误差，则由 (5)(6) 必有

$$
\sum_k |\rho|([k,k+1))^2\gg_\delta M/L^5.
$$

若还限制总变差 $\ll(1+T)\log(2+T)$，至少一个单位带的变差须
$\gg_\delta M/((1+T)L^5\log(2+T))$。这排除了上述分散的归一化混合迹带来这一量级的数值改进。若对角重复频率被大幅增权、令系数依赖 $y$、用不同定标或改动 $A_y$，须重新检查。频带集中本身也不保证正确符号。
