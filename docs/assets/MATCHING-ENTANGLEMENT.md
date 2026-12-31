# 同一张匹配上的多份输入，允许纠缠能让替代态靠近多少

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-m)　·　[10　共享支撑下的量子判别](../INDEX.md#t10)

2026-12-16 · [数学资产库](../MATH-ASSETS.md) · [共同支撑](PRIME-STATE-MATCHINGS.md) · [可分态的极限](MATCHING-PRODUCT-LIMIT.md) · 纸面推导，待独立复核

## 1. 四种输入承诺

在 $P$ 个坐标中有 $r$ 条互不相交的普通边，$l$ 个自环，$h=P-2r-l$ 个孤立点。$h$ 在本文表示点数。设 $s=h+r>0$。原态向量为 $a=u^{\otimes m}$，其中 $u$ 为全表均匀单位向量。替代者先选一个非空独立集 $I$，全部 $m$ 个位置共用这个允许集。各行都允许对选择作经典混合。记 $D$ 为 $aa^*$ 到相应凸包的最小迹距离。

| 记号 | 给定 $I$ 后允许的输入 |
| --- | --- |
| $D_{\rm joint}$ | 任意支撑于 $I^m$ 的联合态，包括纠缠态 |
| $D_{\rm sep}$ | 每个因子支撑于 $I$ 的乘积态及其混合，因子可不同 |
| $D_{\rm iid}$ | $\rho^{\otimes m}$，$\rho$ 是支撑于 $I$ 的同一个密度矩阵 |
| $D_{\rm del}$ | $I$ 上等幅、同相的条件纯态的 $m$ 次张量幂 |

由集合包含和[统一测量公式](SUPPORT-STATE-TESTS.md)，

$$
D_{\rm joint}\le D_{\rm sep}\le D_{\rm iid}\le D_{\rm del},
 \qquad p_{\rm succ}=(1+D)/2.
$$

检验方均可对全部输入做联合测量。这里限制的是替代者的制备。由[对称纯态统一判别](SYMMETRIC-PRODUCT-TESTS.md)，中间两个距离对每个 $m$ 都相等。下文证明 $m\ge2$ 且 $rh>0$ 时两端的不等号都严格。

## 2. 联合态最优方向有一个可直接检查的二阶子式

沿用[匹配篇式 (5)](PRIME-STATE-MATCHINGS.md)。对全表独立均匀抽出的元组 $Z$，若触及自环或某条边两端，令 $Q(Z)=0$，其余令 $Q(Z)=2^{-d(Z)}$，其中 $d$ 为触及的不同普通边数。假设 $r+l>0$。令

$$
\mathbb E\frac1{t+Q(Z)}=1,\qquad v_Z=\frac{P^{-m/2}}{t+Q(Z)} .
 \tag{1}
$$

则 $t=D_{\rm joint}>0$。[支撑篇第 2 节](SUPPORT-STATE-TESTS.md)给出的检验为投影到 $v/\|v\|$。记 $v_I=P_{I^m}v$。所有极大 $I$ 都有同一 $\|v_I\|$，且在给定的 $I^m$ 上达到最大接受概率 $\|v_I\|^2/\|v\|^2$ 必须取 $v_I$ 的归一化纯态。其余允许集可先扩成极大集。

写 $F_j=(t+2^{-j})^{-1}$。把 $v_I$ 的第一份与其余各份分开看成矩阵，省去公因子 $P^{-m/2}$。固定第 3 至第 $m$ 份后，检查前两份的子矩阵。

* $rh>0$ 时任选一个孤立点和一个选中的端点，其余位置填孤立点，得到 $\left(\begin{smallmatrix}F_0&F_1\\F_1&F_1\end{smallmatrix}\right)$。
* $h=0,r\ge2$ 时选两条不同边的保留端。$m=2$ 时对角为 $F_1$、非对角为 $F_2$。$m>2$ 时其余位置填第一个端点，得到 $\left(\begin{smallmatrix}F_1&F_2\\F_2&F_2\end{smallmatrix}\right)$。

各子式均非零。于是任何乘积态都达不到上述接受概率，取混合亦然。由紧性，同一检验给出

$$
\boxed{D_{\rm joint}< D_{\rm sep}\qquad(m\ge2,\ r\ge1,\ s\ge2).} \tag{2}
$$

若 $r=0$，只有一个极大允许集，原态投影仍是等幅乘积。若 $s=1$，每个允许集只有一个点。这两种情形四个距离相等。

## 3. 只改一个振幅就严格优于等幅删点

设 $rh>0$。每条边等概率独立选一端。给每个孤立点振幅 1，每个所选端点振幅 $c>0$，除以 $\sqrt{h+rc^2}$ 得 $u_{I,c}$。只取这些 $u_{I,c}^{\otimes m}$ 及混合。由[共同内积公式](EQUAL-MASS-DELETIONS.md)，均匀选方向使每个内积行和相同，对应的精确距离为

$$
\begin{aligned}
 A_m(c)&=\left(\frac{(h+rc)^2}{P(h+rc^2)}\right)^m,\quad
 B_m(c)=\mathbb E\left(1-\frac{c^2J}{h+rc^2}\right)^m,
       \qquad J\sim{\rm Bin}(r,1/2),\\
 t_m(c)&=t(A_m(c),B_m(c)),\qquad
 t(A,B)=\frac{1-B+\sqrt{(1+B)^2-4A}}2 .
 \end{aligned} \tag{3}
$$

这里 $J$ 统计两个方向不同的边数。可用作 $D_{\rm iid}$ 的上界。对 $(1-t_m)(t_m+B_m)=A_m$ 求导，

$$
(2t_m+B_m-1)t_m'=(1-t_m)B_m'-A_m'.
$$

在 $c=1$，$A_m'=0$，$B_m'<0$，左侧的导数系数严格为正。因此 $c$ 略大于 1 时距离更小。由[多删定理](MATCHING-EXTRA-DELETIONS.md)，$m\ge2$ 时 $D_{\rm del}=t_m(1)$，故 $D_{\rm iid}<D_{\rm del}$。一份时 $D_{\rm del}=t_1(1)$ 需要另查条件。

## 4. 稀疏极限中纠缠的作用不会消失

考虑一列匹配，令

$$
r\to\infty,\quad f=2r/P\to0,\quad mf\to\lambda\in(0,\infty),
 \qquad ml/P\to0 . \tag{4}
$$

全表抽样碰到自环的概率为 $o(1)$，两次碰到同一条普通边的概率至多 $\binom m2 r(2/P)^2=O(1/r)$。普通端点出现总数为 $\operatorname{Bin}(m,f)$，趋于 $\operatorname{Pois}(\lambda)$。故

$$
\boxed{D_{\rm joint}\to T_J(\lambda),\qquad
 \mathbb E_{N\sim{\rm Pois}(\lambda)}\frac1{T_J+2^{-N}}=1.} \tag{5}
$$

对固定正分母参数可用有界连续函数的期望收敛，极限左端在参数 0 为 $e^\lambda>1$、在 1 小于 1，严格递减。取根两边的固定正参数夹逼即可，无需在零处分母一致可积。

还可证明 $\liminf(D_{\rm sep}-D_{\rm joint})>0$。将 $m$ 个位置分为长度相差至多 1 的两半，按此切分将 $v_I$ 排成矩阵。两边各取两个单位向量，分别在该半边恰有 0 次、1 次选中端点出现的元组上均匀。相应事件在 $I$ 上均匀抽样的概率记为 $\pi_i^L,\pi_i^R$。每半的期望次数趋于 $\lambda/4$，故这四个概率均趋于相应的正泊松概率。

压缩矩阵在 $i,j\in\{0,1\}$ 的元素为

$$
(s/P)^{m/2}\sqrt{\pi_i^L\pi_j^R}\,(F_{i+j}+o(1)).
$$

只有 $i=j=1$ 时需考虑两半选到同一条边，条件概率 $1/r$。首因子趋于 $e^{-\lambda/4}$。去掉非零行列因子，极限行列式为

$$
\frac1{(T_J+1)(T_J+1/4)}-\frac1{(T_J+1/2)^2}\ne0
$$

因为 $T_J>0$。于是原矩阵的第二奇异值有正下界。乘积态对 $v_I$ 的平方重叠至多是第一奇异值的平方，离 $\|v_I\|^2$ 至少差第二奇异值的平方。再用 $\|v\|\le1/t=O_\lambda(1)$，第 2 节的同一投影就给出距离的正差。下界可依赖固定的 $\lambda$，没有在 $\lambda\downarrow0$ 时要求一致。

[下一篇](MATCHING-PRODUCT-LIMIT.md)用乘积态上的最优重叠确定中间两类的共同极限。
