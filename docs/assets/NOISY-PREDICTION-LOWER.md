# 用长窗恢复证明短窗的下一项仍然难预测

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-n)　·　[16　带噪预测与覆盖数](../INDEX.md#t16)

2026-12-16 · [数学资产库](../MATH-ASSETS.md) · [分组与舍入](BAND-ENTROPY.md) · [最优误差总览](PREDICTION-RISK.md) · [基础预测界](INCREMENT-PREDICTION.md)

**命题。** 在独立余数模型中，观测前 $2k$ 个数，测量误差逐项至多 $\tau=e^{-b}/(10^4 k)$。记 $u=\log k$，$\ell=\log u$，$z_*=k(\ell+\min(b,u))/u$。存在一种允许的观测方式，使任意预测者在下一个有效位置 $j_*$ 都有

$$
\Pr\big(|\widehat g-G_{j_*}|\ge c/z_*\big)\gg 1/u.
\tag{1}
$$

这是纸面推导。只需证明 $0\le b\le\delta_0 u$，其中 $\delta_0>0$ 可以任取一个足够小的绝对常数。更高精度下 $z_*\asymp k$，[基础预测篇第 4 节](INCREMENT-PREDICTION.md)中 $4k<p\le8k$ 的两种可能值已经给出 (1)，即使没有任何舍入也成立。

## 1. 看得足够久就能恢复整段余数

沿用[分组篇](BAND-ENTROPY.md)的 $m=\ell+b$、$Z=Ckm/u$、素数集合 $\mathcal P$、组 $\mathcal P_c$、命中类 $U_p$、外部信息 $\mathcal O$、消息 $M_i$ 和命中标志 $A_i$。先取 $C>4C_0+1$，其中 $C_0$ 为该篇式 (3) 中的绝对常数，再取 $\delta_0=1/(8C)$。暂时设想能读到 $h=\lceil C_1 k\rceil$ 个有效位置的 $A_i$，$C_1$ 是另一个充分大的固定常数。

对每个 $p\in\mathcal P_c$，逐一检查模 $p$ 的类。若一类中的所有位置都有 $A_{ic}=1$ 就保留它。真类 $U_p$ 必被保留。固定一个候选类，取该类最初

$$
t=\lfloor h/(2Z)\rfloor
$$

行，因 $p\le2Z$，所需行数足够。若该类为假，$p$ 在其中没有任何命中。别的 $q\in\mathcal P_c$ 至多命中所选一行，因为行差为 $pa$，$0<|a|<t<Z\le q$。所以该类为假且被保留的概率至多为

$$
\left(\sum_{q\in\mathcal P_c,\ q\ne p}\frac1q\right)^t
\le e^{-c_0mt}\le k^{-6}.
$$

这里对各行指定不同命中素数并求和，最后用 $t\ge C_1u/(4Cm)$，取 $c_0 C_1/(4C)\ge6$。全部候选类总数 $\le k^2$，故所有素数都唯一读出的失败概率 $\epsilon\le k^{-4}$。

记 $U=(U_p)_{p\in\mathcal P}$。它在 $\prod_{p\in\mathcal P}p$ 个状态上均匀，独立于 $\mathcal O$，由素数定理 $H(U)=\sum_{p\in\mathcal P}\log p\sim Z$。给定 $A_{[0,h)}$ 后，再给一个标志说明解码是否失败，只有失败时才需要至多 $H(U)$ 的额外信息。因此

$$
H(M_{[0,h)}\mid\mathcal O)
\ge H(A_{[0,h)}\mid\mathcal O)
\ge (1-\epsilon)H(U)-\log 2\ge Z/2 .
\tag{2}
$$

这里 $A_{[0,h)}$ 是 $U$ 的函数，方括号区间表示有效行的索引。$h$ 行仅用于分析，实际预测者只观察 $k$ 行。

## 2. 下一行还差多少信息

令 $\mathcal I=(\mathcal O,M_0,\ldots,M_{k-1})$。全体 $U_p$ 同时平移保持分布，带外余数的平移还是可逆变换，生成相同的条件信息。于是对任意 $i\ge k$，

$$
H(A_i\mid\mathcal O,M_{[0,i)})
\le H(A_i\mid\mathcal O,M_{[i-k,i)})
= H(A_k\mid\mathcal I).
$$

对 $M$ 先按时间使用熵的链式法则，再将每条消息拆为 $A_i$ 和其余信息。由[分组篇式 (3)](BAND-ENTROPY.md)及 (2)，

$$
\frac Z2\le k C_0\frac m u+
(h-k)\left(H(A_k\mid\mathcal I)+\frac{C_2'}u\right).
$$

由 $C>4C_0$ 和 $m\to\infty$，得 $H(A_k\mid\mathcal I)\gg m/u$。这里用到了长窗的可恢复性。只从短窗能传出的总信息少，不能直接断定它的最后一步一定难。

写 $p_c=\Pr(A_{kc}=1\mid\mathcal I)$，令 $v=\sum_c\mathbb E[p_c(1-p_c)]$。对 $t\in[0,1]$，设 $a=t(1-t)$，则 $\min(t,1-t)\le2a$，从而 $h(t)\le2a\log(e/a)$，这里 $h(t)$ 表示二元熵。由凹性和组数上界，

$$
\frac m u\ll H(A_k\mid\mathcal I)
\le\sum_c\mathbb E h(p_c)\le2v\log(ed/v),\qquad \log d\ll m.
$$

故

$$
v\gg 1/u .
\tag{3}
$$

确实，若 $v\le\alpha/u$，则右边至多 $2\alpha(1+\log d+\ell+\log(1/\alpha))/u$。取固定 $\alpha>0$ 足够小就与左边矛盾。

## 3. 从分组差异到数值差异

给定 $\mathcal I$，独立抽取两份相容的余数，记两次下一行的命中标志为 $A_{kc},A'_{kc}$，相应真实值为 $Y,Y'$。两次在某组有无命中不同，记作事件 $E_c$。则 $\sum_c\Pr(E_c)=2v$。

还须排除其他组的贡献相互抵消。对不同组 $c,d$，给定 $\mathcal I$ 后组间独立，见[分组篇第 2 节](BAND-ENTROPY.md)。因而

$$
\mathbb E[p_cp_d]=\Pr(A_{kc}=A_{kd}=1)
=\Pr(A_{kc}=1)\Pr(A_{kd}=1).
$$

最后一步用原始分组独立。在两份样本中任一份的 $c$ 组有命中且任一份的 $d$ 组有命中，概率至多 $4\mathbb E[p_cp_d]$。对 $c\ne d$ 求和至多 $4\lambda^2=O(u^{-2})$。从每个 $E_c$ 去掉其他组也有命中的事件后，余下事件两两不交。故以至少 $2v-O(u^{-2})\gg1/u$ 的概率，只有一份有命中，另一份整段 $\mathcal P$ 都没有命中。

在该事件上，外部乘积 $B_k$ 相同且大于 1，命中至少乘上 $1+1/(2Z)$，故 $|Y-Y'|\ge1/(2Z)$。让两次样本使用同一预测值，随机算法也共用独立随机种子。由三角不等式，

$$
2\Pr(|\widehat g-Y|\ge1/(4Z))
\ge\Pr(|Y-Y'|\ge1/(2Z))\gg1/u.
$$

$\mathcal I$ 能生成[分组篇式 (2)](BAND-ENTROPY.md)中的允许观测，给了更多信息仍难预测，故普通观察者也受此限制。由 $Z=Cz_*$ 得到 (1)。对整数样本要另行留出耦合误差，适用范围见[总览第 3 节](PREDICTION-RISK.md)。
