# 倍频对角和一列生成步长为何能校正全体相位

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-p)　·　[52　衍射、双谱与反射算子](../INDEX.md#t52)

[同专题](../MATH-ASSET-ATLAS.md#group-10)　·　[数学资产库](../MATH-ASSETS.md)

在 $\mathbb Z/N$ 上给单位复数 $z_k$，$s$ 生成全群。令 $d=\max_k|\arg(z_{2k}\bar z_k^2)|$，$b=\max_k|\arg(z_{k+s}\bar z_k\bar z_s)|$，取主辐角。若 $b+3d<\pi/2$，存在群特征标与每个 $z_k$ 的角距至多 $d$。

置 $\delta_k=\arg(z_{2k}\bar z_k^2)$，$\tau_k=\sum_{j\ge0}2^{-j-1}\delta_{2^jk}$。绝对收敛且 $|\tau_k|\le d$，有 $2\tau_k-\tau_{2k}=\delta_k$，故 $y_k=z_ke^{i\tau_k}$ 满足 $y_{2k}=y_k^2$ 及 $y_0=1$。

令 $w_k=y_{k+s}/(y_ky_s)$。由倍频等式 $w_{2k}w_{2k+s}=w_k^2$，而各辐角绝对值小于 $\pi/2$，两边取角不绕回。最大角点的两个后继都仍为最大点。走 $j$ 步到达 $2^jk+as$，$0\le a<2^j$，最终覆盖全群。于是角恒等于零，因 $w_0=1$。这就给出沿生成元的乘法律。

证明只用向前迭代，合数阶与偶数阶也适用。若步长不生成全群，最后的覆盖步骤无效。此处推广按纸面论证理解。

**推导线索**　[PHASE-SYNCHRONIZATION](../research-diffraction/PHASE-SYNCHRONIZATION.md) §1、ResearchDiffraction.lean 的 `phase_synchronization`。
