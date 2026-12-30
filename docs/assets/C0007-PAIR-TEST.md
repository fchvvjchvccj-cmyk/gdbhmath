# 公开反射格子后，能否分清真素数对和预筛样本

整理　**Le Cao**　·　[首页](../../README.md) · [总索引](../README.md) · [数学笔记](README.md) · [59　可变分格与素数对判别](../INDEX.md#t59)

2026-12-18 · [数学资产库](../MATH-ASSETS.md) · [C0007](../conjectures/C0007.md) · [分格估计](C0007-ADAPTIVE-GRIDS.md) · [量子反馈界](QUANTUM-SIGN-FEEDBACK.md)

**问题。** 每次都给左边一个真素数，右边分别按真素数权或小素数预筛权抽样。知道完整位置，判对概率趋于 1。若双方只免费共享下文的区间和格子，再用一次经典提示与一次量子消息交流，那么 $O(\log\log X)$ 的条件互信息只能做到 $1/2+o(1)$。这给出了一个同时使用项目中分格估计和混合态引理的例子。纸面推论，待独立复核。

## 1. 公平试验与可见信息

沿用[分格估计](C0007-ADAPTIVE-GRIDS.md)的 $\mathcal J,T,\eta,X,L,I_M,\vartheta,f$，记

$$
A_{Mn}=\vartheta(n)\vartheta(M-n),\quad
D_{Mn}=\vartheta(n)f(M-n),\quad
A_M=\sum_{n\in I_M} A_{Mn},\quad
D_M=\sum_{n\in I_M} D_{Mn}.
$$

称 $A_M,D_M\ge cX$ 且 $1/2\le A_M/D_M\le 2$ 的偶数为好目标，$c>0$ 取充分小的绝对常数。由分格估计第 3 节及式 (1)，对于每个固定 $K>0$，其余偶数至多 $O_{K,\eta}(T/L^K)$ 个。以下只抽好目标，避免条件抽样没有定义。

固定 $J_0>0$。在任意不少于 $T/L^{J_0}$ 个好目标所成的集合 $\mathcal E\subseteq\mathcal J$ 中均匀抽 $M$。再独立等概率抽符号 $S=\pm1$。在 $I_M$ 中抽位置 $n$，

$$
\Pr(n\mid M,S=+1)=A_{Mn}/A_M,\qquad
\Pr(n\mid M,S=-1)=D_{Mn}/D_M .
$$

两种分布允许重叠。先选公平符号再分别归一化，防止从某个目标的先验总权直接猜中。

双方免费知道以下四项，合称 $G$。

1. $M$ 所在的目标子区间 $W$。预先把 $\mathcal J$ 划为长度约 $\sqrt X$ 的相邻区间，短尾并入前段。若总长小于 $\sqrt X$ 就只用一段。每个 $W$ 的长度至少 $X^{1/3+\eta}$，至多 $2\sqrt X+1$，这里及下文取整不影响结论。
2. $n$ 所在的固定整数网格段 $V$，段长 $\lceil X^{1/3+\eta/2}\rceil$，从 1 开始。
3. $n\bmod 35$。
4. 原题的移动块号 $j=\lfloor(n-\lceil M/4\rceil)/\lfloor\sqrt M\rfloor\rfloor$。

解码者还知道 $M$，依照 $M,G$ 生成有限经典提示 $Y$。编码者知道 $n,G,Y$，交出仅由这三项决定的有限维混合态 $Q$。解码者据 $M,G,Y,Q$ 猜 $S$。给定 $M,G$，提示与 $n,S$ 条件独立。给定 $n,G,Y$，消息与 $M,S$ 条件独立。可用独立公共随机性，计入提示。信息量用自然对数。

## 2. 三种判别能力

令 $B=2p_{\rm succ}-1$，按最优测量取值。

- **给定内部信息量。** 对任何固定 $C>0$，若

$$
I(M;Y\mid n,G)+I(n;Q\mid M,Y,G)\le C\log L,                 \tag{1}
$$

  则 $B=o(1)$。要保持固定正偏差，左侧与 $\log L$ 的比值必趋于无穷。
- **给定字母数和维数。** 若可用提示数及消息空间维数均不超过 $L^C$，则对每个固定 $A>0$ 有 $B\ll_{A,C,J_0,\eta}L^{-A}$。独立公共硬币可先固定再平均。
- **给定完整位置。** 若解码者可读 $n$，检查 $M-n$ 是否为素数即有 $p_{\rm succ}\ge1-O(L^{-9/10})$。只需在已知的 $V$ 内发送位置，至多用 $\lceil\log_2|V|\rceil$ 个经典位。

这些结论都对上述 $\mathcal E$ 和协议一致成立。信息量与消息空间维数是不同限制。

## 3. 分组之后仍有向量抵消

在 $G=g$ 的条件分布下，定义

$$
a_{Mng}=\mathbb E[S\mathbf1_{\{\text{位置}=n\}}\mid M,G=g],\qquad
\Gamma_g^2=\sup_{\|u_n\|\le1}\mathbb E_{M\mid g}
          \left\|\sum_n a_{Mng}u_n\right\|^2,\quad
\bar\Gamma^2=\mathbb E_G\Gamma_G^2 .
$$

要证对每个 $A>0$ 都有 $\bar\Gamma\ll_{A,J_0,\eta} L^{-A}$。因 $\sum_n|a_{Mng}|\le1$，可用一次范数控制平方。允许各组选择独立向量，乘回联合概率，条件分母正好消去。于是

$$
\bar\Gamma^2\le
\frac1{2|\mathcal E|}\sup_{\|u_{ng}\|\le1}
\sum_{M\in\mathcal E}\sum_g
\left\|\sum_{\substack{n\in I_M\\G(M,n)=g}}
u_{ng}\left(\frac{A_{Mn}}{A_M}-\frac{D_{Mn}}{D_M}\right)\right\|.       \tag{2}
$$

把两个分母统一为 $A_M$，每个 $M$ 在外系数前至多付 $|A_M-D_M|/A_M$，因为各组互不重叠。按分格估计式 (1) 取 $v_n=\vartheta(n)$，这项在 $\mathcal E$ 上的平均比任意固定对数负幂小。

**移动块号的处理。** 固定 $W,V$。当 $M\in W,n\in V\cap I_M$ 时，分子 $n-\lceil M/4\rceil$ 变化 $O(\sqrt X)$，分母 $\lfloor\sqrt M\rfloor$ 变化 $O(1)$ 且 $\asymp\sqrt X$，所以可出现的 $j$ 只有绝对常数个。按大小排列这些块号，依次编号为 $s$。对每个 $W,s$，一次性对所有 $n$ 取

$$
v_n^{W,s}=\vartheta(n)u_{n,(W,V(n),n\bmod35,j_s(W,V(n)))} .
$$

缺失的编号取零。这样选出的向量不再随 $W$ 内的具体目标变动。对每个 $M$，用 $V$ 与移动块的公共细分，再取模 35，总区间数为 $O(X^{2/3-\eta/2}+\sqrt X)$。把每个编号需要的格子扩至全部格子，只会增大范数之和。

对每个 $W,s$ 应用[分格估计式 (1)](C0007-ADAPTIVE-GRIDS.md)，可把 $\mathcal E\cap W$ 扩大到 $W$ 的全部偶数后估计未归一化的分子。任取 $D>0$，总和至多为

$$
O_{D,\eta}\left(\sum_W |W| XL^{-D}\right)=O_{D,\eta}(TXL^{-D}).
$$

再用 $A_M\ge cX$ 和 $T/|\mathcal E|\le L^{J_0}$，取 $D>2A+J_0$ 得证。公开 $W$ 本身允许每个子区间重新选择向量，故不能只在整段 $\mathcal J$ 上使用一套固定编码。

## 4. 把抵消变成可验证的判别界

先控制免费分组以外的先验关联。对每个好目标有 $\max_n\Pr(n\mid M)\ll L^2/X$。因此 $H(n\mid M)\ge\log X-O(\log L)$，而 $H(n\mid W)\le\log(2X)$。令 $G_0=(W,V,n\bmod 35)$，后两项都由 $n$ 决定，所以

$$
I(M;n\mid G_0)\le I(M;n\mid W)=O(\log L).
$$

再加块号最多增加 $H(j\mid G_0)=O(1)$。将[反馈界第 6 节](QUANTUM-SIGN-FEEDBACK.md)用于目标 $M$ 和地址 $n$，得

$$
2B\log(1/\bar\Gamma)
 \le I(M;Y\mid n,G)+I(n;Q\mid M,Y,G)+O(\log L).
$$

$\bar\Gamma=0$ 时 $B=0$。否则上一节给出 $\log(1/\bar\Gamma)/\log L\to\infty$，推出第一条。

若提示至多 $m$ 种、状态维数至多 $d$，对固定提示 $y$ 和组 $g$，把密度矩阵 $\rho_{nyg}$ 当作 Hilbert–Schmidt 单位球向量。先去掉每个非负迹范数项前至多为 1 的提示条件概率，再用 $\|Z\|_1\le\sqrt d\|Z\|_2$ 及均方界，得到 $B\le m\sqrt d\,\bar\Gamma$，即第二条。

最后，正样本右端恒为素数。负样本的右端在素数上满足 $f(M-n)\ll L^{1/10}\ll L^{-9/10}\vartheta(M-n)$。负样本误判概率至多 $O(L^{-9/10}A_M/D_M)$，即第三条。

**边界。** 已公开的格子本身也可能含符号信息，证明在实际条件分布下将它计入。试验依赖好目标上的两种抽样，无法用于断言每个偶数都有分拆。也没有限制能直接同时读取 $M,n$ 的算法。
