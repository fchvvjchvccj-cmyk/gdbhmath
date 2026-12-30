# 第三轮 · 短目标区间里的有符号相位与 Möbius 双线性余项

整理　**Le Cao**　·　[首页](../../README.md) · [总索引](../README.md) · [素数分拆、量子方法与筛法](../contents/research-quantum.md)

2026-12-16 · [索引](README.md) · [第二轮归约](PHASE-ANALYSIS.md) · [供给盒](PHASE-SUPPLY.md) · [逐点色散估计](PHASE-DISPERSION.md)

**本篇区分两个区间。** 补数 $q$ 的区间是 $I_M=[.60M,.70M)$，目标偶数所在区间是 $\mathcal J=(X,X+H]$。以下为纸面推导。所有结论使用单列素数或乘法函数的已知估计，没有以哥德巴赫分拆下界为输入。第 1 节的逐点部分只消去部分项。第 2 节给每段的有符号平均。第 3 节给每段内仅余少量例外的一对常数，不能指定某一个偶数。

## 1. 保留 Möbius 符号，先把确定能消去的部分拿掉

取 $L=\log M,\ z=M^{.24},\ T=\sqrt M/2$。沿用[第二轮解析篇](PHASE-ANALYSIS.md)的有符号行权

$$
F(q)=\mathbf1_{\mathbb P}(q)
 -\tfrac12\#\{abc=q:\min(a,b,c)\ge z,\ c>T\}
 -\tfrac1{24}\#\{abcd=q:\min(a,b,c,d)\ge z\},
$$

底数为有标号素数。记 $\mathcal T_M(b)=\sum_{q\in I_M} b(q)\Lambda(M-q)-\rho(M)\sum_{q\in I_M} b(q)$。以下 $\Lambda$ 为 von Mangoldt 函数。$F$ 与相位行权的差来自双大半素数和重复底数。

给定任意固定 $N>0$，把第二轮第 3 节的短模数精度取为 $H_1>N+12$，格子和筛模型指数分别取 $P>H_1+10,\ B>2P+10$。在小格 $J$ 用 $a_b=b-\beta_{b,J}\Lambda_y$，其中 $y=L^B$，$\Lambda_y(n)=\prod_{p\le y}(1-1/p)^{-1}\mathbf1_{(n,\prod_{p\le y}p)=1}$，$\beta_{b,J}=|J|^{-1}\sum_J b$。格长 $\asymp ML^{-P}$。令

$$
\mathcal B_b(U_0,V_0)=
 \sum_{\substack{u>U_0,\ t>V_0,\ w\ge1\\M-utw\in I_M}}
       \mu(u)\Lambda(t)a_b(M-utw).
$$

$U_0,V_0$ 在本节表示截断参数，非主项尺度。$U_0=V_0=M^{1/5}$、$b=F$ 恰给题目的 $\mathcal B_I$。对固定正指数且 $U_0V_0\le M^{1/2-\delta}$，$\delta>0$ 固定，逐点有

$$
\mathcal B_b(U_0,V_0)=\mathcal T_M(b)+O_{N,\delta}(ML^{-N}) .\tag{1}
$$

这里 $b$ 可取 $F$、两个供给盒的指示、$D_T$ 行指示或 $s(q)=-\Im i^{m_T-3}$（后两者在预筛外为零）。确实，Vaughan 展开的短项用[第二轮式 (6) 与第 7 节](PHASE-ANALYSIS.md)处理，格模型加回用该篇式 (3)，保留 $\Lambda$ 不除对数。$b$ 含 $ab$ 截断时，对穿过截断的格子先按 $ab$ 限制少算或多算的整数，合计 $\ll ML^{-P'}+\sqrt M$ 个。对同一剩余类 $M\bmod d$ 求和，错分集 $\mathcal E$ 的成本至多 $O((\#\mathcal E\cdot ML^3)^{1/2}+\#\mathcal E\ L)$，来自 $\sum_{n\le M}\tau(n)^2\ll ML^3$。格精度 $P'$ 可预先加大。重底的 $O(M/z)$ 个整数也适用。

**一次确实越过平方根的消元。** 设 $U_0=V_0=M^{.20}$，$U_1=V_1=M^{.29}$。记 $\mathcal R$ 为与 $\mathcal B_b$ 同一被加数、但 $U_0<u\le U_1,\ V_0<t\le V_1$ 的长方形。用两次差分和 (1) 的三处合法截断得到

$$
\boxed{\quad
 \mathcal B_b(U_1,V_1)-\mathcal R
     =\mathcal B_b(U_0,V_0)+O_N(ML^{-N}).\quad} \tag{2}
$$

右边真正难估的部分可以写成两个 $ut$ 最大超过平方根的区域之差。$\mathcal R$ 中 $ut\le M^{.49}$ 的部分单独也是 $O_N(ML^{-N})$，因为固定 $d=ut$ 后系数绝对值至多 $\sum_{t\mid d}\Lambda(t)=\log d$，用短模数引理。不能据此逐点删去 $M^{.49}<ut\le M^{.58}$ 的部分。再若 $U_0<u\le U_1,\ t>V_0$，整条带的和是两个合法 $\mathcal B$ 的差，逐点有任意固定对数节省，尽管其中 $ut$ 可大到 $M$。这里必须保留符号和完整的另一坐标范围。

**单侧推论。** 由[色散篇](PHASE-DISPERSION.md)列明的外部命题和非负性，逐点有

$$
\frac{\mathcal B_F(M^{.2},M^{.2})}{L V(I_M)}
       \ge -1-(3-\xi)\kappa-o(1). \tag{3}
$$

因为 $F$ 的负部来自三、四因子，反射权至多 $L$，高次素数幂可忽略，且 $\sum F=(1-\kappa+O(1/L))|I_M|/L$。与上一轮相比，这里只严格改善了 $\xi\kappa$。要从它单独推出 $S(I_M)\ge-\eta V(I_M)$，足够取得带余量的 $-(1-\kappa+\eta)$，尚有 $(4-\xi)\kappa-\eta$ 的常数差距。

## 2. 每一个短目标区间的有符号估计

取 $X,H$ 为整数，$\ell=\log X$。对每个固定 $\epsilon>0$，在非空范围 $X^{2/15+\epsilon}\le H\le X^{1-\epsilon}$，任意预定 $N>0$，有

$$
\boxed{\quad
 \left|\sum_{M\in\mathcal J,\ 2\mid M}\mathcal T_M(b_M)\right|
       \ll_{\epsilon,N} HX/\ell^N .\quad} \tag{4}
$$

$b_M$ 可取第 1 节各行权。由 (1)，对相同精度配平的 $\mathcal B_I$ 也成立。绝对值在目标求和之外。

**冻结因子范围。** 先用左端 $X$ 定义行权和 $q$ 区间，称为 $b_X$。对全部 $M\in\mathcal J$，有变化的整数行包含在 $O(H+X^{.76})$ 个整数里。区间端点移动 $O(H)$。每一个底数或子乘积的切点 $R\asymp X^\nu$，$\nu\ge.24$，移动 $O(RH/X)$，穿越带内至多 $O(RH/X+1)$ 个可能约数，每个约数至多 $O(X/R)$ 个倍数。位置总数有界。所有权有界，且 $\rho(M)\ll\log X$ 足够，故冻结代价每个 $M$ 均小于任意固定对数误差。这也说明横跨 $M$ 的移动切点没有被当成固定移位输入。

**真反射端。** 使用 [Guth–Maynard，推论 1.4](https://arxiv.org/pdf/2405.20552#page=3) 的几乎所有起点短区间素数定理。先取 $H\le(X/4)^{.99}$。对 $x=X-q\asymp X$，除 $O_{\epsilon,R}(X/\ell^R)$ 个整数起点外，

$$
\sum_{x<n\le x+H}\Lambda(n)=H+O_{\epsilon,R}(H/\ell^R)
$$

对任意固定 $R$ 成立。具体地，在 $[X/4,X/2]$ 用该推论，把 $\log p$ 换成 $\log x$ 只付 $O(H^2\ell/X)$ 的粗界。原文上限为尺度的 $.99$ 次幂，超过时把 $H$ 分成 $\asymp X^{.9}$ 长的子段（此时可取略小的固定下限指数），按起点求和后相加，所需的是总绝对误差而非各段同一例外集。对高次幂，所有起点合计至多 $O(H\sqrt X\ell^2)$。因此严格需要的结论是

$$
\sum_{q\in I_X}\left|\sum_{X-q<n\le X+H-q}\Lambda(n)-H\right|
       \ll_{\epsilon,R}HX/\ell^R .
$$

它对任一有界的冻结权都够。$q$ 都是奇数，偶目标限制只留下奇 $n$，去掉 2 的幂可吸收。

**模型端。** 对奇数 $d$ 置 $c(d)=\mu^2(d)\prod_{p\mid d}(p-2)^{-1}$。展开 $\rho(M)=2C_2\sum_{d\mid M,\ d\ {\rm odd}}c(d)$，其中 $C_2=\prod_{p>2}(1-1/(p-1)^2)$。数 $2d$ 倍数得到

$$
\sum_{M\in\mathcal J,\ 2\mid M}\rho(M)=H+O(\ell^2+H X^{-1/2}).
$$

因为 $C_2\sum c(d)/d=1$，$\sum c(d)/\sqrt d<\infty$，截断误差用 $\sum_{d\le2X}c(d)\ll\ell^2$。这与反射端的 $H\sum b_X$ 相消，证明 (4)。当 $H$ 极大而需分小段时，上面总绝对误差的证明也可直接先对短段长使用三角不等式，无须给超出原文上限的长度断言同一逐点误差。

## 3. 绝对值移到目标和之内

**短区间定理。** 若 $X^{1/3+\epsilon}\le H\le X^{1-\epsilon}$，则

$$
\boxed{\quad
 \sum_{M\in\mathcal J,\ 2\mid M}
       |\mathcal T_M(b_M)|\ll_{\epsilon,N}HX/\ell^N .\quad} \tag{5}
$$

同样可以换成 $\mathcal B_I$。这是对每一个允许的目标区间的结论，例外数按照 $H$ 而非 $X$ 计。证明有两个独立步骤。

**第一步，任意有界冻结列的误差。** 取 $X_0=X/4$，$R=\exp((\log X_0)^{1/10})$，令

$$
\Lambda^\sharp(n)=\prod_{p<R}(1-1/p)^{-1}
                      \mathbf1_{(n,\prod_{p<R}p)=1},
 \qquad E=\Lambda-\Lambda^\sharp.
$$

用 [Matomäki、Radziwiłł、Shao、Tao、Teräväinen，定理 1.1(ii)](https://arxiv.org/pdf/2411.05770#page=4)，取一维圆群和函数 $e(t)=\exp(2\pi i t)$。长度 $2H$ 满足把 $\epsilon$ 减半后的条件。除总测度 $O_{\epsilon,R_0}(X/\ell^{R_0})$ 的起点 $x\in[X_0,2X_0]$ 外，

$$
\sup_{\alpha\in\mathbb R}
 \left|\sum_{x<n\le x+2H} E(n)e(\alpha n)\right|
       \ll_{\epsilon,R_0} H/\ell^{R_0}. \tag{6}
$$

只取完整段即可。固定整数段长后，完整段的和在每个半开单位起点区间不变，故坏整数起点数有同样上界。频率可逐段取最坏值。

把 $q$ 轴按一个模 $H$ 的偏移分成整数块 $B=[u,u+H)$，只看与 $I_X$ 相交的块。$M-q$ 对 $M\in\mathcal J,\ q\in B$ 全落在 $(X-u-H,X-u+H]$，起点在 $[X_0,2X_0]$。平均全部 $H$ 个偏移后，可选一个使坏块至多 $O(X/(H\ell^{R_0}))$ 个。不存在对预选稀疏起点无条件应用几乎处处估计的问题。

对任意 $|c_M|\le1$（奇数处置零），把 $b_X$ 在 $I_X$ 外置零。每个好块用有限傅里叶反演及 Parseval，

$$
\left|\sum_{M\in\mathcal J}c_M\sum_{q\in B}b_X(q)E(M-q)\right|
 \le \|\widehat{E\mathbf1_{(X-u-H,X-u+H]}}\|_\infty
     \|b_X\mathbf1_B\|_2\|c\|_2
 \ll H^2/\ell^{R_0}.
$$

坏块用 $O(H^2\ell)$。取 $c_M$ 为误差的共轭单位方向，$R_0>N+3$，总和即为 $O(HX/\ell^N)$。这里反射的另一端允许是任意有界的冻结列。没有把随 $M$ 任意改变的列放进这个步骤。

**第二步，恢复每个 $M$ 的奇异级数。** 对本篇各个 $b_X$，逐点有

$$
\sum_q b_X(q)\Lambda^\sharp(M-q)
   =\rho(M)\sum_q b_X(q)+O_N(X/\ell^N).
$$

用[第二轮解析篇第 2 节](PHASE-ANALYSIS.md)的两层 Bonferroni 夹逼，这里截在 $k=\lceil C_N\log\ell\rceil$ 和 $k+1$。模数至多 $R^{k+1}=X^{o(1)}$，局部密度和 $\sum_{p<R,\ p\nmid M}1/(p-1)\le(1/10)\log\ell+O(1)$，故取 $C_N$ 充分大后尾损任意对数幂。对 $\ell$ 次幂增长的模型幅度事先支付精度。$\rho$ 的截断相对损失 $O(\ell/R)$。$b_X$ 的支撑无 $<R$ 的素因子，故非互素类可直接省。余项在素数列用 Bombieri–Vinogradov，在有标号乘积列用[盒子分布](PHASE-SIEVE.md)及第 1 节边界处理。拆分正负部时只需有限个因子类型和指数门槛。由两步和冻结代价得 (5)。

## 4. 常数可以在哪里同时配平

对任意固定 $B_0>0$，取 (5) 的 $N$ 足够大，用 Markov 不等式及有限并集。在每个上述长度 $\ge X^{1/3+\epsilon}$ 的目标区间内，除 $O_{\epsilon,B_0}(H/\ell^{B_0})$ 个偶数外，**同一批目标**满足

$$
\begin{aligned}
 D_T(I_M)&=(\kappa+O(1/L))V(I_M),\\
 S(I_M)&=(1-\kappa+O(1/L))V(I_M),\\
 N_O&=(k_O+O(1/L))V(I_M),\\
 N_E&=(k_E+O(1/L))V(I_M)/L .
 \end{aligned} \tag{7}
$$

这里用 $M-q\in(.30M,.40M]$，其对数为 $L+O(1)$。对非负列先除以对数上下限，再对有符号列分型，或用 $|R_I|\ll V(I)$ 控制去权。高次幂 $O(\sqrt M L^2)$ 可略。主项用[负项积分](PHASE-SIEVE.md)和[两盒无反射计数](PHASE-SUPPLY.md)。$S$ 直接用相位行权及其无反射均值，证明未预设 $G_I$ 的下界。

因此可显式取 $c_0=\kappa/2,\ \eta=\kappa/4$。对这些目标，$D_T\ge c_0V,\ S\ge-\eta V$ 同时成立。这里的 $O$ 常数可依赖固定的区间和例外指数。$H$ 降到 $X^{2/15+\epsilon}$ 时，(4) 仍给主项的有符号平均，却不能把绝对值放进和中，更不能以两个单独平均断言同一指定目标上的配平。

**量词核对。** 这是每一段各自有小比例例外，不存在由此推出例外集合为空的步骤。若要逐点，两条不等式合并即给 $G_I\ge(c_0-\eta)V(I)$，要求每个充分大的偶数在指定内部区间都有正比例的素数分拆。
