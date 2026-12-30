# 倍频校正和一列相邻频率

整理　**Le Cao**　·　[首页](../../README.md) · [总索引](../README.md) · [衍射、频谱与临界距离](../contents/research-diffraction.md)

[索引](README.md) · [代数唯一性](DIAGONAL-BISPECTRUM.md) · [均方版](SPARSE-BISPECTRUM.md)

以下是 B 类纸面证明。$P$ 为奇素数，$z:G\to S^1$，$\chi_t(k)=e(tk/P)$。写 $\|v\|_{\angle}=|\operatorname{Arg}v|\in[0,\pi]$，$H_z(k,l)=z_kz_l\overline{z_{k+l}}$。若 $z$ 是两份相位之比，则 $H_z$ 是两份归一化双谱之比。若 $z$ 是相位比的平方，则相应读数也取平方。这里不预设 $z$ 的 Galois 对称性。

## 1. 对角加任意非零一列

**定理 1。** 置

$$
d=\max_k\|H_z(k,k)\|_\angle,\qquad
 b=\max_k\|H_z(k,s)\|_\angle,\quad s\ne0 .
$$

如果 $b+3d<\pi/2$，就存在 $t$ 使

$$
\boxed{\max_k\|z_k\overline{\chi_t(k)}\|_\angle\le d.} \tag{1}
$$

即使相邻列的误差大于对角误差，最终误差上界只付对角这一项。这个结论用到至多 $2P$ 项。它处理一致误差，不能用均方小直接替代前提。

**形式化范围（C）。** 并行研究在 ResearchDiffraction.lean 的 `GoldbachResearch.Diffraction.phase_synchronization` 中证明了此处的角误差结论，见[计算环境记录](../worklog/2026-12-16-research-lean.md)。取 $\delta_k=\operatorname{Arg}(\overline{H_z(k,k)})$ 和 $\beta_k=\operatorname{Arg}(\overline{H_z(k,s)})$ 即与其输入约定相符。Lean 用有限维线性方程代替下文的收敛级数，以 $\xi^P=1$ 表述特征。原始测量到角误差的换算、其他乘数和均方推广仍属纸面推导。

**第一步，校正整条倍频轨道。** 取 $\delta_k=\operatorname{Arg}(z_{2k}\bar z_k^2)$，定义

$$
\tau_k=\sum_{j\ge0}2^{-j-1}\delta_{2^jk},\quad
 y_k=z_ke^{i\tau_k}.
$$

绝对收敛，$|\tau_k|\le d$，且 $2\tau_k-\tau_{2k}=\delta_k$。因此 $y_{2k}=y_k^2$，特别地 $y_0=1$。长 $h$ 的轨道只需截到 $h-1$ 再除以 $1-2^{-h}$。没有向前放大噪声。

**第二步，排除错误分支。** 写 $w_k=y_{k+s}/(y_ky_s)$，$\theta_k=\operatorname{Arg}w_k$。由三处校正得 $|\theta_k|\le b+3d<\pi/2$。倍频关系给

$$
w_{2k}w_{2k+s}=w_k^2 .
$$

两边可比的角 $\theta_{2k}+\theta_{2k+s}$ 和 $2\theta_k$ 都在 $(-\pi,\pi)$，故相等。最大值点的两个后继 $2k,2k+s$ 仍是最大值点。走 $j$ 步可到达 $2^jk+as$，$0\le a<2^j$。当 $2^j\ge P$ 时覆盖全群。于是 $\theta$ 为常数，因 $w_0=1$ 只能为零。故 $y_{k+s}=y_ky_s$，$y=\chi_t$。这就证明了 (1)。

**数据如何使用。** 两个候选各与同一报告的角误差至多 $\eta_d,\eta_s$，可取 $d=2\eta_d,b=2\eta_s$。等误差时 $\eta<\pi/16$ 足以进入上述分支。可任取一个相容候选作比较，未声称能在线性时间内解出相容候选。若还给出 $z_s$ 的绝对角，误差加 $d$ 严格小于 $\pi/P$ 就能在 $P$ 个等距根中定位 $ts$。知道一个相位到固定常数精度通常不能完成这个定位。

**原始读数的代价。** 一个非零复数模长至少 $L$、测量半径 $\xi<L$ 时，角误差至多 $\arcsin(\xi/L)$，由原点到误差圆的切线可见。原始双谱须用三模长乘积作 $L$。若各模长至少 $\lambda$，则用 $\lambda^3$，角误差目标 $\eta$ 要求每个坐标的误差至多 $\lambda^3\sin(\eta)/\sqrt2$。归一化后的常数角精度没有提供 $\lambda$。对角原始模长还满足

$$
\log|D(k)|=2\log|F(k)|+\log|F(2k)|.
$$

两份对数模长之差向量为 $v$ 时，$\|(2I+T_2)v\|_p\ge\|v\|_p$，$T_2v(k)=v(2k)$ 为置换，$1\le p\le\infty$。只有相对误差已受控才宜在此取对数。

## 2. 另一个版本，加入多个乘数

把 $2$ 换为 $a\ge2$，$P\nmid a$。测量

$$
H_{a,k}=z_k^a\bar z_{ak}=\prod_{j=1}^{a-1} H_z(jk,k).
$$

若误差角上界为 $d_a$，取 $\delta_k=\operatorname{Arg}(z_{ak}\bar z_k^a)$，修正量改成 $\sum_{j\ge0}a^{-j-1}\delta_{a^jk}$。上界 $d_a/(a-1)$。此时 $\prod_{i=0}^{a-1}w_{ak+is}=w_k^a$，所以

$$
b+3d_a/(a-1)<\pi/a
 \quad\Longrightarrow\quad
 \min_t\max_k\|z_k\bar\chi_t(k)\|_\angle\le d_a/(a-1).
$$

证明只需把二进制覆盖改为 $a$ 进制。每个 $a$ 用至多 $(a-1)P$ 份普通双谱。多组均通过时可取最小误差证书。若每个因子同向偏移 $\eta$，则 $d_a$ 可能高达 $(a-1)\eta$，没有独立降噪收益。原始高阶乘积还可能更弱。

## 3. 为什么两组读数仍需要一个均方版本

令 $P$ 取趋于无穷的奇素数。取 $z_k=1$，只改一个非零坐标为 $-1$。对角与一列的均方残差均为 $O(1/P)$，但到任何特征的最大距离不趋零。对非平凡特征可取另一个像接近 $-1$ 的坐标，对平凡特征在改动点距离为 2。将同一点及其负点一起改动可保 Hermitian 对称。因此 (1) 的最坏点结论确实需要控制坏点。这里没有否定均方到均方的估计。

[稀疏均方定理](SPARSE-BISPECTRUM.md)允许擦除并能按实际模长安排读数。其代价是要对小谱隙或稀疏设计的常数负责。
