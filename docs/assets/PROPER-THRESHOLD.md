# 多约束恢复的临界改写比例与最优失败指数

整理　**Le Cao**　·　[首页](../../README.md) · [总索引](../README.md) · [C39　测量设计与统一恢复](../five-research/C.md)

临界点上下浮动约样本数平方根时，见[高斯窗口与三份解释的覆盖公式](PROPER-WINDOW.md)。[图上测量](DENSE-RECOVERY.md)可直接用最密子图求临界比例，[三角形及长圈](TRIANGLE-WINDOW.md)有进一步的概率公式。

[共同输出与计数压缩定理](PROPER-RECOVERY.md) · 临界比例程序 · [具体计算](PROPER-EXAMPLES.md) · [复算记录](../worklog/2026-12-28-proper-recovery.md)

沿用共同输出模型。测量矩阵 $A$、目标矩阵 $T$、允许放大倍数 $L$、组数 $K$ 和各组比例 $w_i>0$ 固定。令 $n_i=mw_i$ 为整数，$\sum_iw_i=1$，沿共同倍数让 $m\to\infty$。标签独立，每项正负各以固定概率 $p\in(0,1/2)$ 出现，记 $\gamma=1-2p$。全表可额外任意改写 $r=r_m$ 个位置。$F_m^*$ 表示要求输出 $T\widehat\theta$ 时的最优统一失败率。

## 1　临界比例的有限公式

在带符号目标行的极小正关系 $\sum_{a=1}^h\lambda_a b_a=0$ 中，令 $\sum_a\lambda_a=1$，$2\le h\le d+1$。取任意满足

$$
\sum_a\lambda_a b_a\theta_a>
                      L\sum_a\lambda_a\varepsilon_a,\qquad
                          \varepsilon_a\ge0                            \tag{1}
$$

的解释参数。记录每种测量中确实需要异常才能解释的有向差异

$$
E=\{(a,b,i): A_i(\theta_a-\theta_b)>
                           \varepsilon_a+\varepsilon_b\}.
$$

同一组内的箭头是严格区间次序，满足传递性且没有有向环。不同的关系和解释只产生有限多个集合，记这些集合连同各自的 $h$ 为 $\mathcal E_L$。

对每个 $E$ 计算线性规划

$$
\begin{aligned}
 C(E)&=\min_{x^\pm\ge0}\ \max_{1\le a\le h}
                 \sum_i(x^-_{ai}+x^+_{ai}),\\
       &\hspace{5mm}x^-_{ai}+x^+_{bi}\ge w_i\quad ((a,b,i)\in E).
 \end{aligned}                                                        \tag{2}
$$

负容量属于较高的解释，正容量属于较低的解释。同一组的同一份容量可以同时满足多条比较。令

$$
\boxed{\kappa_L=\min_{(h,E)\in\mathcal E_L}C(E),
              \qquad \rho_c=\gamma\kappa_L.}                          \tag{3}
$$

**定理一。** 若 $\kappa_L=0$，在只有有界噪声时就存在冲突，故每张标签表都失败。若 $\kappa_L>0$，则

$$
\begin{aligned}
 F_m^*\longrightarrow0
  &\quad\Longleftrightarrow\quad
       (\rho_c m-r_m)/\sqrt m\longrightarrow+\infty,\\
 (r_m-\rho_c m)/\sqrt m\longrightarrow+\infty
  &\quad\Longrightarrow\quad F_m^*\longrightarrow1 .
 \end{aligned}                                                         \tag{4}
$$

第一个结论的充分性由比例模式算法达到。并未给出临界点恰好相等时的极限常数。

**有限上界。** 若 $q\in[p,1/2)$ 且

$$
r_m<(1-2q)m\kappa_L,                                \tag{5}
$$

所有满足各组 $P_i,N_i\le qn_i$ 的表，可由同一规则相容恢复。否则由共同输出判据会有 (1) 和共同读数。对每条分离边，计数与放宽量必须满足

$$
N_{ai}+P_{bi}+u^-_{ai}+u^+_{bi}\ge n_i .
$$

故把放宽量除以 $(1-2q)m$ 就得到了 (2) 的一个解，代价严格小于 $\kappa_L$，矛盾。这些计数表是比例模式的前缀。由二项尾界，失败率至多 $2\sum_i\exp[-2n_i(q-p)^2]$。若 $g=\rho_c m-r_m>0$，取 $q=p+g/(4m\kappa_L)$ 即得充分性。

**有限下界。** 取达到 (3) 的解释和容量。若一张计数表的正负数在每组都至少为 $q n_i$，$0\le q<1/2$，并且

$$
r_m\ge (1-2q)m\kappa_L+2K,                        \tag{6}
$$

则该表自身就冲突。把同一表用于每份解释，取 $u^\pm_{ai}=\lceil (1-2q)m x^\pm_{ai}\rceil$，必要时截到剩余容量。每份解释的改写数不超预算，所有分离边都能覆盖。由[共同读数判据](PROPER-RECOVERY.md)得出冲突。组内固定的任意排列可同时用于这同一张表的全部解释，故每一种排列均失败。

若沿某子列 $\rho_c m-r_m\le B\sqrt m$，取 $q=p+c/\sqrt m$，其中 $2c\kappa_L>\max(0,B)$。大样本时 (6) 成立。每组两项计数的协方差矩阵除以 $n_i$ 后正定，其对角为 $p(1-p)$，非对角为 $-p^2$。多元中心极限定理保证各组同时超出上述两门槛的概率有固定正下界，故失败率不趋零。若 $(r_m-\rho_c m)/\sqrt m\to+\infty$，取 $q=p-\min(p/2,(r_m-\rho_c m)/(4m\kappa_L))$，(6) 成立且对应事件概率趋一。零容量等价于某个 $E$ 为空，此时无须任何异常就能制造共同读数。

**逐点预测的特例。** 若允许每个目标独立输出，只需比较同一目标的两个朝向。每个分离组只有一条边，两个端点均分代价最优，故 $\kappa_L=s_L/(2m)$，其中 $s_L$ 是按重数计算的[可见数](STABLE-VISIBILITY.md)。若两半径和为零，可将参数差放大，使所有非零测量响应超过一。强制相容时必须加入其余正关系，临界比例可能严格降低。

## 2　怎样算出这个数

设 $S$ 为暂时允许分离的边集。对其补集施加
$A_i(\theta_a-\theta_b)\le\varepsilon_a+\varepsilon_b$。用[共同输出判据的线性规划](PROPER-RECOVERY.md)测试 (1)。若可行，则某个实际分离集 $E\subseteq S$，故 $C(S)$ 给出上界。遍历全部 $S$ 得到与 (3) 相同的最小值。若求解器返回的是允许集的容量，最终一组参数真正分离的边可以更少，它们也由这份容量覆盖。

程序从 $S=\varnothing$ 开始。若当前线性规划给出不超过 $L$ 的上界，其中正系数对应的约束单独保留就能证明该上界。要使 (1) 成立，至少要删去这些正项中的一个。逐项分支，已访问集合去重。若当前 $C(S)$ 已不小于已知上界，其超集都可剪去。任一边本身的代价至少为 $w_i/2$，也可提前剪枝。整个过程用有理数。最坏分支数为指数级，适合测量种类固定、重复次数很大的问题。

输入 `repeats` 用正整数 $s_i$ 给出比例。程序以 $s_i$ 代替 $w_i$ 求解，返回的 `capacity` 是未归一化的值。除以 $\sum_i s_i$ 得 `normalized`，乘以 $\gamma$ 得 `critical_rate`。`witness` 列出目标关系、各真值、半径、分离边以及对应的非零覆盖量。`cover` 每一行依次给出解释编号、组号、正负号和数量，编号从零开始。`pointwise=true` 只比较同一目标的两个朝向。

## 3　固定组数下的精确失败指数

取 $r_m/m\to\rho\ge0$。对每份解释 $a$、每组 $i$ 引入概率向量 $q_{ai}=(q^+_{ai},q^-_{ai},q^0_{ai})$。令 $P=(p,p,\gamma)$，$D(q\Vert P)=\sum_j q_j\log(q_j/P_j)$，零分量的贡献按零计算。定义

$$
\begin{aligned}
 I_L(\rho)=\min_{(h,E)\in\mathcal E_L}\ \min_{q,x^\pm}
      &\max_a\sum_i w_iD(q_{ai}\Vert P),\\
 x^\pm_{ai}\ge0,\qquad
      &\sum_i (x^+_{ai}+x^-_{ai})\le\rho\quad(\forall a),\\
 w_i(q^-_{ai}+q^+_{bi})+x^-_{ai}+x^+_{bi}
      &\ge w_i\quad((a,b,i)\in E).
 \end{aligned}                                                       \tag{7}
$$

内层为凸优化。零代价恰好等价于 $\rho\ge\rho_c$，因为相对熵为零迫使各 $q_{ai}=P$。[相对熵规划和有限解码](PROPER-ENTROPY.md)给出了 (7) 的原对偶区间、整数计数约束与实际读数恢复，也允许不同组、不同符号有不同的概率。

**定理二。** 按[整表概率优先的恢复程序](PROPER-RECOVERY.md)记失败率为 $F_{\rm mass}$。则

$$
\lim_{m\to\infty}-\frac{\log F_m^*}{m}
       =\lim_{m\to\infty}-\frac{\log F_{\rm mass}}m
       =I_L(\rho).                                                   \tag{8}
$$

**证明。** 令 $J_m$ 为 (7) 的离散版本，$q$ 取实际计数比例，$mx^\pm$ 取整数，预算换成 $r_m/m$。完整计数表的质量为
$\exp[-m\sum_i w_i D(q_i\Vert P)+O_K(\log(m+1))]$，由三项式系数的阶乘界得到，端点也适用。由计数压缩定理，任何最优计数表族都必须在取得 $J_m$ 的冲突元组中至少舍弃一张表。反向保留所有代价严格小于 $J_m$ 的表就不会有冲突。表数至多 $(m+1)^{2K}$，故 $-\log F_m^*=mJ_m+O_K(\log(m+1))$。同一指数传给整表质量优先规则。

只需证明 $J_m\to I_L(\rho)$。下极限由有限种边集、紧性和连续性得到。为上极限，固定 (7) 的一个最优解。对每组 $i$，按 $A_i\theta_a$ 从小到大给解释编号 $l_a\in\{1,\ldots,h\}$，并列任意处理。先造一个没有改写且在全部边上严格可行的计数比例

$$
\widetilde q^-_{ai}=l_a/(h+1),\qquad
         \widetilde q^+_{ai}=1-l_a/(h+1),\qquad
         \widetilde q^0_{ai}=0.
$$

边 $(a,b,i)$ 必有 $l_a>l_b$。将原解与此解按一个任意小的固定正比例混合，容量也按原解权重缩小。每条边都有固定余量，$\rho>0$ 时改写预算也有余量。$\rho=0$ 时改写仍全为零。按各组长度把计数取整到和为 $n_i$ 的三元组，改写量向下取整。大样本时仍可行，代价按连续性收敛。最后令混合比例趋零即得上极限。证毕。
