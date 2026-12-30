# 方向一 · 硬截止的总量、扩张依赖和低精度障碍

整理　**Le Cao**　·　[首页](../../README.md) · [总索引](../README.md) · [素数分拆、量子方法与筛法](../contents/research-quantum.md)

2026-12-17 · [反演和记号](PHASE-1-WEIL.md) · [C0005](../conjectures/C0005.md) · [有限实验](PHASE-1-VERIFY.md)

取 $a=L=\log M$，$1\le T\le M$，$J=1+T$。逐个 $M$ 假设局部正定，$\nu_\theta$ 为局部正谱测度。以下常数与 $\theta$ 无关。写 $E(w)=\sum_r|F_r(w)|$，$E=E(\Lambda)$。得到

$$
\begin{aligned}
 E(\Lambda_T)&\ll_A ML^{-A}+\sqrt{MJ}\,L^{5/2}\log(2+T),\\
 \sum_r\sup_{\theta,\theta'} |F_r(\Lambda_T^\theta)-F_r(\Lambda_T^{\theta'})|
 &\ll \sqrt M\,L^2\log(2+T),\\
 |\mathcal E_T-E|&\le E(\Lambda_T).
\end{aligned}\tag{1}
$$

第一行对每个固定 $\theta$（允许随 $M$ 选取）成立，第二行甚至允许逐行另选扩张。与[联合筛法方向同期的第一矩估计](CROSS-PAIR-2-SPECTRAL.md)有重合，彼处另给带 $r$ 权的二阶矩。本篇第二行只为同一个局部二次型的不同扩张成立，下文用它分离共同偏差，另给固定精度的符号障碍。

## 1. 质量只按频带计费

取非负光滑 $\psi$，积分一，支撑于 $(-1/8,1/8)$。$|t-u|\le1$ 时 $|\widehat\psi(t-u)|\ge\cos(1/8)$。由正性和 Parseval，

$$
\nu_\theta([u-1,u+1])\ll Q_a(e^{-iux}\psi,e^{-iux}\psi)\ll\log(2+|u|). \tag{2}
$$

右式用 (1) 的 Weil 核。卷积支撑 $[-1/4,1/4]$ 内没有素数幂原子，非奇异项一致有界。奇异项在 $0<x<1$ 的分子由 $O(\min(1,(1+|u|)x))$ 控制，除以 $x$ 积分即可。故这里无需特征值间距、个数或移动序号的谱收敛速度。对任何满足 (2) 的给定实频正测度，下一节不等式无条件成立，总变差满足 (2) 的复测度亦可。

## 2. 次线性硬截断留下的行质量

置 $B(x)=\int_{[-T,T]}\widehat\phi(t/M)e^{itx}d\nu_\theta(t)$。任一长度至多 3 的区间 $I$ 有

$$
\int_I |B^{(j)}(x)|^2dx\ll J^{2j+1}\log^2(2+T)\qquad(j=0,1).
$$

证明时用固定非负光滑上盖平移到 $I$，其傅里叶变换的模为 $O((1+|t-u|)^{-3})$。平方展开，两个变量按单位格分解，各格质量用 (2)，格差的核绝对可和。求导每侧最多付 $J$。

对 $Y\le y<2Y$，$\log y$ 间距至少 $1/(2Y)$。各取长度 $1/(4Y)$ 的不交邻域，由区间平均及 $|(|B|^2)'|\le2|B B'|$，

$$
\sum_{Y\le y<2Y}|B(\log y)|^2
 \ll Y\|B\|_2^2+\|B\|_2\|B'\|_2
 \ll(Y+J)J\log^2(2+T)
$$

其中范数限于共同的长度 3 区间。乘 $2Y/M^2$ 后按二进段求和，$\sum_Y Y(Y+J)\ll M^2$，所以

$$
\|\Lambda_T-P\|_{\ell^2(1\le y<M)}\ll\sqrt J\log(2+T). \tag{3}
$$

同一个 $y=M-rd$ 最多有 $\tau(M-y)$ 种分解。对误差取三角不等式，再用 $\tau(n)^2\le d_4(n)$（逐素数幂比较）及 $\sum_{n<M}d_4(n)\ll ML^3$ 得

$$
E(\Lambda_T-P)\le L\bigg(\sum_{n<M}\tau(n)^2\bigg)^{1/2}\|\Lambda_T-P\|_2
 \ll\sqrt{MJ}L^{5/2}\log(2+T).
$$

此处舍弃 $\mu$ 的符号只用于**谱修正的上界**。

$P$ 有界单调。分部求和用[无条件 Mertens 上界](https://arxiv.org/abs/2208.06141)，对 $D\le x\le M/r$ 有 $|\sum_{d\le x}\mu(d)|\ll_B (M/r)L^{-B}$，故 $E(P)\ll_B ML^{2-B}$。这证明 (1) 第一行。仅在 RH 下，改用[莫比乌斯部分和平方根加任意小幂估计](https://arxiv.org/abs/0705.0723)，对 $r\le M^{2/3}$ 加总即

$$
E(P)\ll_\epsilon M^{5/6+\epsilon},\qquad
 E(\Lambda_{\sqrt M}-P)\ll M^{3/4}L^{7/2}. \tag{4}
$$

第二个界只需 (2)。

反三角不等式给 (1) 第三行。因此对每个固定 $0<\alpha<1$，$T=M^\alpha$ 时，

$$
\mathcal E_T=E+O_{A,\alpha}(ML^{-A})\quad(\forall A>0).
$$

甚至 $T=o(M/L^7)$ 即足以给 $o(M)$ 差。沿有定义的同一列偶数，按这套规则的 C0005 与 C0001 互推。若声称对无界全族 Suzuki 算子可用，还须交代正定性。草案允许的其他恢复规则未被排除。

单点恢复另有强失败结论。由 (3) 及 $\|P\|_2\ll\sqrt M$，若 $T=M^\alpha$、$\alpha<1$ 固定，则 $\|\Lambda_T\|_2\ll\sqrt M$。素数定理和分部求和给 $\sum_{y<M}\Lambda(y)^2\sim M\log M$（高次幂合计 $O(\sqrt M L^3)$ 足够），再用反三角不等式得

$$
\sum_{y<M}|\Lambda(y)-\Lambda_T(y)|^2\sim M\log M .
$$

这里衡量的是位置平方误差。行内有符号抵消仍能改变答案。

## 3. 各扩张参数真正共享的读数

取非负 Schwartz 函数 $\rho$，积分为一，逆傅里叶变换支撑于 $(-1/10,1/10)$，例如窄支撑光滑函数的傅里叶模平方再归一化。置 $h_T=\mathbf1_{[-T,T]}*\rho$。把 (4) 的硬窗替换为 $h_T$，保留全实轴积分，记结果为 $\Lambda_{T,\rho}$。$h_T(t)e^{it\log y}\widehat\phi(t/M)$ 的逆变换为光滑函数，支撑在

$$
[\log y-1/(4M)-1/10,\ \log y+1/(4M)+1/10]\subset(-2a,2a).
$$

[反演篇 (2)](PHASE-1-WEIL.md) 表明其积分**完全独立于扩张参数**。由 (1) 的 Weil 显式公式也能直接算这一项，需要访问平移范围内邻近的素数幂。它可能含 $y$ 本身，不能用作免费旁证。

硬窗与平滑窗之差逐点受 $C_N(1+||t|-T|)^{-N}$ 控制，含端点。用 (2) 在两端向外累加，

$$
\sup_\theta|\Lambda_T^\theta(y)-\Lambda_{T,\rho}(y)|
 \ll\frac{\sqrt y}M\log(2+T).
 \tag{5}
$$

取两份差，对所有行求和，用 $\sum_{r\le R}(M/r)\log r\ll ML^2$，即得 (1) 第二行。这个估计比使用两份谱各自的总量强，容许逐位置选择参数。若拟合多份扩张的系数之和为零，公共平滑读数和解析项同时消失。系数之和为一时，公共偏差完整保留，边缘误差至多按系数绝对和放大。取符号前必须再比较行余量。

## 4. 对低精度符号预测的一条限制

写 $H_r=(M/r)L^2$，则 $|F_r|\le H_r$。考虑固定分辨率 $\delta>0$ 的一类装置，仅在 $|F_r(\Lambda_T)|>\delta H_r$ 时才允许覆盖默认常数符号。默认可逐 $M$ 选择，但同一 $M$ 只用一个符号。所有能覆盖的行合计真质量至多

$$
\sum_{\rm 可覆盖}|F_r|\le \delta^{-1} E(\Lambda_T). \tag{6}
$$

因为每行都可用其预测幅度除 $\delta$ 作上盖。实际舍入到最邻近、步距 $2\delta$ 的归一化读数在零格同用一符号，满足此模型（格边按回零约定）。对抗误差半径 $\delta$ 也可以同时把小读数置零。

若 $E\ge\varepsilon M$，此类装置相对事后最佳常数的加权正确率增益至多 $E(\Lambda_T)/(\delta\varepsilon M)$。对固定 $\alpha<1$、任意固定 $B$，即使 $\delta=L^{-B}$，增益仍小于任意固定负对数幂量级。RH 下允许 $\delta=M^{-\beta}$，$0<\beta<\min(1/6,(1-\alpha)/2)$。特别在 $\alpha=1/2$，按 $H_r$ 归一的这种均匀量化若要保证固定增益，分数位数至少为 $(1/6-o(1))\log_2 M$。这个陈述限于假定存在的 $E\ge\varepsilon M$ 子族及该接口。若小读数置零后可以凭 $r$ 另猜，则同一证明只限制相对该预设猜法的增益。

更一般地，若以 $g_r(F_r(\Lambda_T)/H_r)$ 输出随机符号的条件均值，$g_r(0)=c$ 与行无关，且 Lipschitz 常数都至多 $K$，相对常数均值 $c$ 的期望正确率差至多 $K E(\Lambda_T)/(2E)$。于是对 $[-1,1]$ 上模不超过一、次数至多 $n$ 的实多项式，Markov 不等式给 $K=n^2$。还可用内部 Bernstein 界 $|g'_r(x)|\le n/\sqrt{1-x^2}$ 对 $|x|\le1/2$，在其余区域用平凡差 $2\le4|x|$，合得

$$
|p_{\rm 期望}-(1+c S_+/E)/2|\le 2(n+1)E(\Lambda_T)/E,\quad S_+=\sum F_r .
$$

这要求实际输入在 $[-1,1]$，超出时先裁剪。它也限制将归一行值直接送入有界多项式滤波的办法。未限制带有独立行特征的任意量子算法。

**仍缺的步骤。** 精确 $\operatorname{sign}_+$ 在零处不连续。上述上界不能推出它的 $p$ 低，也不能控制 $S(\sigma,\Lambda)$。例如即使 $\sigma_r F_r(\Lambda_T)=|F_r(\Lambda_T)|$，换成真 $F_r$ 仍须支付 $\mathcal E_T$。有限例见[核验记录](PHASE-1-VERIFY.md)。
