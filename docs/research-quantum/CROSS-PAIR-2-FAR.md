# 第八轮方向二 · 只在所需行上保留远项

整理　**Le Cao**　·　[首页](../../README.md) · [总索引](../README.md) · [素数分拆、量子方法与筛法](../contents/research-quantum.md)

2026-12-17 · [总表](CROSS-PAIRS.md) · [C0003 原题](../conjectures/C0003.md) · [符号与跳变](CROSS-PAIR-2-SIGNS.md)

以下为无条件纸面推导，沿每个大偶数，允许行集合、系数依赖同一真表。用[谱篇](CROSS-PAIR-2-SPECTRAL.md)的 $D,R,I_r,L,C_r$。设 $w_{rd}=\mu(d)\Lambda(M-rd)$。用 $r$ 指标的集合 $U\subset[2,R]$ 和 $1\le K\le M^{1/12}$，定义

$$
V_U=\sum_{r\in U}r C_r(\Lambda)^2,\quad
 W_U(K)=\sum_{r\in U}r\!\!\!\sum_{\substack{d,e\in I_r\\
 (d,e)<K,\ |rd-re|>M/K}}\!\! w_{rd}w_{re}.
$$

内层按有序对计。特别地，$U$ 为全体、$K=L^8$ 时就是 C0003 的 $W$。

## 1. 逐行删项的一致估计

记 $A_U=\sum_{r\in U}r/\varphi(r)^2,\ H_U=\sum_{r\in U}(\log r)^2/r$。有

$$
\boxed{|V_U-W_U(K)|\ll M^2 A_U/K,\qquad
 \sum_{r\in U}|F_r|\le
 \sqrt{H_U\big([W_U(K)]_++O(M^2 A_U/K)\big)}.} \tag{1}
$$

第二式中 $O$ 代表可取正的上界。$A_U\ll L,\ H_U\ll L^3$。因此原切点下丢弃部分的总费用 $\ll M^2/L^7$。可把两个 $L^8$ 改为同一 $K$，只要 $K/L^4\to\infty$ 且在上述范围，所得远项正部条件和原条件等价。仅就近邻带而言，量子相位方向的[第七轮研究](PHASE-MOBIUS-OFF.md)已有同尺度结果。

**证明。** 记 $B(r;J)=\sum_{n\in J,\ n\equiv M\bmod r}\Lambda(n)$，$J\subset[1,M)$。只要 $J$ 可被长度 $Y$ 的一个实区间覆盖，$M^{11/12}\le Y\le 2M,\ Y/r\ge M^{1/5}$，就有

$$
B(r;J)\ll Y/\varphi(r). \tag{2}
$$

互素类的素数用[区间 Brun–Titchmarsh 不等式](https://arxiv.org/pdf/2312.16090#page=1)，非互素类至多有一个素数。对高次幂另作逐行估计。互素类的 $n=p^a,\ a\ge2$ 中，$p$ 也互素。对 $a$ 固定，模 $r$ 的 $a$ 次根至多 $2a^{\omega(r)}=M^{o(1)}$ 个（对奇素数幂用单位群循环性，二幂用两个循环因子）。故 $p\le M^{1/a}$ 给出 $O_a(M^{o(1)}(1+\sqrt M/r))$ 项。对 $a\ge 6$ 直接用 $O(M^{1/6}L^2)$ 的总权。非互素类的底数只可能是 $(r,M)$ 的素因子，总权 $O(L^2)$。因而在这里所需的 $Y\ge M^{11/12}$ 且 $Y/r\ge M^{1/5}$ 下，幂项确也满足 (2)。下文仅在这两个条件同时成立时使用 (2)。

固定 $r$，全行质量 $\ll M/\varphi(r)$。对每个 $d$，$|rd-re|\le M/K$ 给另一端质量 $\ll M/(K\varphi(r))$，含 $e=d$。乘上 $r$ 求和即所需近项界。

大公因数用并集上界，按 $g\mid d,e,\ g\ge K$ 求和。至 $g\le M^{1/9}$ 用 (2) 的模数 $rg\le M^{7/9}$ 和长度 $M$，行内费用至多

$$
M^2 r\sum_{g\ge K}\frac1{\varphi(rg)^2}
 \ll \frac{M^2 r}{K\varphi(r)^2}.
$$

这里 $\varphi(rg)\ge\varphi(r)\varphi(g)$。对 $g>M^{1/9}$ 只用逐格 $L$ 和 $M/(rg)$，费用 $\ll M^2 L^2/(r M^{1/9})\ll M^2/(r K)$。这就证出第一式。用柯西得第二式。所用平均界来自
$\sum_{n\le X}(n/\varphi(n))^2\ll X$，展开各底数上的因子 $1+O(1/p)$ 再按倍数计数即可，因而 $\sum_{g\ge K}1/\varphi(g)^2\ll1/K$。全行质量界另给 $V_U\ll M^2 A_U$。

**使用限制。** 不能用 $[W_{\rm all}]_+$ 逐项支配任意删过的和。不过 $V_U\le V_{\rm all}$，故有全局假设时可以先还原平方和，再限制行。若仅有跳变区域 $U$ 需要估计，(1) 只要求 $H_U[W_U(K)]_+=o(M^2)$，以及 $H_U A_U=o(K)$。这在选取 $U$ 后仍有效。

## 2. 给一条指定符号向量的精确门槛

对任意实系数 $|\sigma_r|\le1$，写 $S=\sum_r\sigma_r F_r$，并记

$$
\mathcal R_\sigma(K)=
 \sum_{r,s}\sigma_r\sigma_s\log r\log s
 \!\!\!\sum_{\substack{d\in I_r,e\in I_s\\(d,e)<K,\ |rd-se|>M/K}}\!\! w_{rd}w_{se}.
$$

则

$$
\boxed{|S^2-\mathcal R_\sigma(K)|\ll M^2 L^4/K.} \tag{3}
$$

近项先固定 $r,d$。另一端求和按 $s$ 用 (2)，绝对质量 $\ll(M/K)\sum_s\log s/\varphi(s)\ll ML^2/K$。外端总质量 $\ll ML^2$。对公因数 $g$，至 $M^{1/9}$ 时两端各付 $\ll ML^2/\varphi(g)$，其后各付 $\ll ML^3/g$。平方后相加即得 (3)。它也一并覆盖不同分解满足 $rd=se$ 的情形。

所以对 $K=L^8$，逐点 $S=o(M)$ 等价于 $[\mathcal R_\sigma(K)]_+=o(M^2)$。这给一条向量的远距离条件，**不提供独立抵消**。式 (3) 跨不同行，C0003 只取同一行。若在 (3) 取所有真行符号的上确界，就退回 C0001。采用带权空间坐标 $x_r=\sqrt r\,C_r,\ v_r=\sigma_r\log r/\sqrt r$，式 (3) 对应 $(v\cdot x)^2$，C0003 经 (1) 后控制 $\|x\|^2$。取固定的一条方向可以不支付全空间能量。

## 3. 不额外收取一个绝对值的条件归约

设已给行分块 $\mathcal P$，$H_B=\sum_{r\in B}\log^2 r/r$。若符号按块常数，则由柯西

$$
|S|^2\le H_{\rm all}\sum_{B\in\mathcal P}
     \frac{(\sum_{r\in B}F_r)^2}{H_B},\qquad
 \sum_{B\in\mathcal P}\frac{(\sum_{r\in B}F_r)^2}{H_B}\le V_{\rm all}.
$$

可以只控制块投影并另估跳变余量。单块时仍包含真 Goldbach 偏差，分块多到每行时退回完整 $V$。未证明任意一个含低行的固定分块已经达到 $o(M^2/L^3)$。上述估计均保留全部素数幂，未使用 C0001 或 C0003 作输入。
