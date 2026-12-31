# 非对易混合态在所有谱截点上的平方和与总余量

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-m)　·　[58　目标提示与量子判号](../INDEX.md#t58)

2026-12-18 · [数学资产库](../MATH-ASSETS.md) · [固定截点的连续权重](MIXED-STATE-CUTOFF.md) · [目标反馈的应用](QUANTUM-SIGN-FEEDBACK.md)

**用途。** 用同一个参照态，在一次证明里按许多截点同时估计。若每个截点只用 $O(e^{k/2})$ 的单独上界，逆权平方和会按截点数增长。这里从谱块的正交性得到整列可求和，正半定余项的总迹也只付一次相对熵。下面是有限维纸面引理，待复核。

## 1. 引理

给定密度矩阵 $\rho,\sigma$，$\operatorname{supp}\rho\subseteq\operatorname{supp}\sigma$。在 $\sigma$ 的支撑内工作，$\operatorname{Re}Z=(Z+Z^\dagger)/2$，$\|\cdot\|_2$ 在本篇为 Hilbert–Schmidt 范数。可以同时构造矩阵 $U_k$ 和正半定矩阵 $R_k$，$k=0,1,2,\ldots$，使

$$
\begin{aligned}
\rho&=\operatorname{Re}(U_k\sqrt\sigma)+R_k
                                      &&\text{对每个 }k,\\
\left(\sum_{k\ge0} e^{-k}\|U_k\|_2^2\right)^{1/2}
 &\le C_*=\frac{2\sqrt e}{1-e^{-1/2}},\\
\sum_{k\ge0}\operatorname{tr}R_k
 &\le D(\rho\Vert\sigma)+1+1/e .
\end{aligned}                                                     \tag{1}
$$

相对熵取自然对数。无维数或最小正特征值因子。对任意一簇 $\rho_i$ 共用 $\sigma$，每个 $i$ 因此给出一个固定向量 $(e^{-k/2} U_{i,k})_{k\ge0}$，范数至多 $C_*$。

## 2. 构造正半定余项

记 $P_j,Q_l$ 分别为 $\rho,\sigma$ 落在 $(e^{-j-1},e^{-j}]$ 与 $(e^{-l-1},e^{-l}]$ 的谱投影，$j,l\ge0$。零谱不参加，$\sum_l Q_l=I$。取

$$
D_{jl}=P_j\sqrt\rho\,Q_l,\quad
A_k=\sum_{l-j\le k}D_{jl},\quad B_k=\sqrt\rho-A_k,\quad
R_k=B_k^\dagger B_k,\quad U_k=(2\sqrt\rho-A_k^\dagger)A_k\sigma^{-1/2}.
$$

展开平方即得 (1) 第一个等式。所有 $D_{jl}$ 在矩阵二范数内积下正交。求和次序不可改成假设两套谱同时对角化。

取两套正谱本征对 $(\lambda_u,u),(s_v,v)$，记 $p_{uv}=\lambda_u|\langle u,v\rangle|^2$。若对应谱块差为 $l-j>0$，这对的质量只在 $0\le k<l-j$ 时进入 $\operatorname{tr}R_k$。因为 $l-j\le 1+\log(\lambda_u/s_v)$，有

$$
\sum_{k\ge0}\operatorname{tr}R_k
=\sum_{u,v}p_{uv}(l(v)-j(u))_+
\le1+\sum_{u,v}p_{uv}\log^+(\lambda_u/s_v).
$$

不取正部时，右端的和为 $D(\rho\Vert\sigma)$。丢掉的负项总量至多 $1/e$，由 $x\log(1/x)\le1/e$ 及 $\sum_{u,v}s_v|\langle u,v\rangle|^2\le1$。这证明最后一行。若按多个截点分别用 $D/k$，会多出调和和，直接计出现次数避开了这项损失。

## 3. 对角线求和，保留两侧谱的次序

固定 $k$ 时，左乘因子有一个逐块等式

$$
(2\sqrt\rho-A_k^\dagger)P_j
=(2I-Q_{\le j+k})\sqrt\rho P_j,\qquad Q_{\le m}=\sum_{0\le l\le m}Q_l .
$$

故其算子范数至多 $2e^{-j/2}$。另一方面，$\|Q_l\sigma^{-1/2}\|_{\rm op}\le e^{(l+1)/2}$。令

$$
d_s^2=\sum_{l-j=s}\|D_{jl}\|_2^2,\quad s\in\mathbb Z,
\qquad\sum_s d_s^2=\operatorname{tr}\rho=1 .
$$

对固定差 $s$，各项在右侧支撑于不同的 $Q_l$，左乘同一个矩阵后仍然二范数正交。因此

$$
\left\|(2\sqrt\rho-A_k^\dagger)
   \sum_{l-j=s}D_{jl}\sigma^{-1/2}\right\|_2
\le 2e^{(s+1)/2}d_s .
$$

先对 $s\le k$ 用三角不等式，得到

$$
e^{-k/2}\|U_k\|_2\le 2\sqrt e\sum_{a\ge0}e^{-a/2}d_{k-a}.
$$

再对 $k\ge0$ 取序列二范数。每个平移后截断的 $d$ 的二范数至多 1，求几何级数即得 (1) 第二行。这里保留了 $d_s$，若提前将其换为 1 就只能得到单截点界。

## 4. 如何与固定截点的引理互用

- 若只使用一个 $k$，并关心 $\rho=\sigma$ 邻近的精度，[连续权重引理](MIXED-STATE-CUTOFF.md)的余项没有加法常数。
- 若每个样本可能使用不同的截点数，则 (1) 允许将所有截点放在同一个向量内。对任意实系数 $a_i$、数列 $v_k$ 和非负整数 $n$，有

$$
\left|\sum_{k<n}v_k\right|\,\left\|\sum_i a_i\rho_i\right\|_1
\le
\left(\sum_{k<n}e^k|v_k|^2\right)^{1/2}
\left(\sum_{k\ge0}e^{-k}\left\|\sum_i a_iU_{i,k}\right\|_2^2\right)^{1/2}
+\max_{k<n}|v_k|\sum_i |a_i|\big(D(\rho_i\Vert\sigma)+1+1/e\big).
\tag{2}
$$

$n=0$ 时取空最大值为零。由 (1) 对每个 $k$ 用 $\|Z\sqrt\sigma\|_1\le\|Z\|_2$，再用三角和柯西不等式即可。$n$ 可以看完一整行系数后再选，向量表无须改变。
