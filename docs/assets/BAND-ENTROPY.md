# 按权重给素数分组，估计一行能透露多少余数信息

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-b)　·　[16　带噪预测与覆盖数](../INDEX.md#t16)

2026-12-16 · [数学资产库](../MATH-ASSETS.md) · [最优误差总览](PREDICTION-RISK.md) · [预测下界](NOISY-PREDICTION-LOWER.md)

**要点。** 可以选取一种满足逐项误差限制的舍入，使得观察者即使额外知道其他素数和每组的命中数，也难从短窗里学完一整段素数的余数。舍入后保留组间的条件独立性，便于把预测所缺的信息换算为数值误差。以下在独立余数模型内作纸面推导。

## 1. 选择一段素数

沿用[最优误差总览](PREDICTION-RISK.md)的有效位置 $j_0+2i$、$u=\log k$、$\ell=\log u$。先固定常数 $C\ge1$，设

$$
0\le b\le\delta_0 u,\qquad \delta_0\le1/(8C),\qquad
m=\ell+b,\qquad \tau=e^{-b}/(10^4k),\qquad
Z=Ckm/u,\qquad \mathcal P=\{p:Z\le p\le2Z\}.
$$

于是 $Z\le k/4$ 对充分大 $k$ 成立。下文绝对常数与 $C$ 无关，起算点允许依赖 $C$。给定奇偶后，奇素数对应的命中类 $U_p=-(r_p+j_0)/2\bmod p$ 相互独立均匀。让观察者知道奇偶和 $\mathcal P$ 外的全部余数，记此信息为 $\mathcal O$。写

$$
B_i=2C_2\exp\left(\sum_{\substack{p>2,\ p\notin\mathcal P\\i\equiv U_p\bmod p}}w_p\right),\qquad
G_{j_0+2i}=B_i\exp\left(\sum_{\substack{p\in\mathcal P\\i\equiv U_p\bmod p}}w_p\right).
$$

$B_i\ge2C_2>1$，任意固定次矩一致有界，见[增量过程篇第 1 节](GOLDBACH-INCREMENT-PROCESS.md)。

按整数 $c=\lfloor w_p/\tau\rfloor$ 将 $\mathcal P$ 分组，记非空组数为 $d$，组为 $\mathcal P_c$。用素数定理及 $|w'(x)|=1/((x-1)(x-2))$ 得到

$$
\lambda=\sum_{p\in\mathcal P}1/p\asymp1/u,\qquad
d\le 1+O(1/(\tau Z))\le e^{C_d m},\qquad
\lambda_c=\sum_{p\in\mathcal P_c}1/p\le Z^{-1}+4\tau Z\le e^{-c_0 m}
\tag{1}
$$

其中可取 $c_0=1/8$，$C_d$ 为绝对常数。事实上每组最多 $1+4\tau Z^2$ 个整数，且 $\tau Z=C e^{-b}m/(10^4u)$。当 $b\le\ell$ 时，$\log(u/m)\ge\ell-\log(2\ell)$。当 $b>\ell$ 时，$b\ge m/2$ 且 $m<u$。两段均可吸收固定的 $C$。又 $\log Z\sim u$，所以 $1/Z$ 足够小。

## 2. 一种保留组间独立性的舍入

令 $N_{ic}$ 为第 $i$ 行第 $c$ 组的命中数，$A_{ic}=\mathbf1_{N_{ic}>0}$，$N_i=\sum_c N_{ic}$。对有效行给出离散消息 $M_i$，包含全部 $N_{ic}$ 及整数 $Q_{ic}$，计算方法为

$$
D_i=(1+N_i)(1+B_i)e^{2N_i},\qquad
Q_{ic}=\left\lfloor
\frac{D_i}{\tau}\sum_{\substack{p\in\mathcal P_c\\i\equiv U_p\bmod p}}(w_p-c\tau)
\right\rfloor .
$$

这里 $D_i$ 是已知各组计数和 $\mathcal O$ 后可求出的实数，不用编码。用该消息构造交给普通预测者的数值

$$
x_{j_0+2i}=B_i\exp\left(\sum_c(c\tau N_{ic}+\tau Q_{ic}/D_i)\right).
$$

其余位置仍取零。每个非空组至多向下舍去 $\tau/D_i$ 的对数权重，故

$$
0\le G_{j_0+2i}-x_{j_0+2i}
\le B_i e^{2N_i}\,N_i\tau/D_i\le\tau .
\tag{2}
$$

**条件独立性。** 固定 $\mathcal O$ 和过去若干行的全部消息。先固定各组命中数，就固定了所有 $D_i$。此后，每个 $Q_{ic}$ 的约束只限制该组素数的余数。因而所有相容的余数组合是各组允许集合的直积。原分布也是直积，故给定这些信息后各组依旧独立。联合舍入一整行的总权重一般没有这项性质。

## 3. 计量每行消息

记 $H$ 为以自然对数计的离散熵，$h(t)=-t\log t-(1-t)\log(1-t)$，约定 $0\log0=0$。对可能非离散的条件信息用条件分布的熵再取平均。下文使用熵的链式法则和增加条件不会增大平均条件熵，可由联合概率分解和熵的凹性得到，参见 [Duchi 的统计与信息论讲义](https://web.stanford.edu/class/stats311/lecture-notes.pdf#page=18)。

令 $A_i=(A_{ic})_c$。有绝对常数 $C_0,C_2'$ 使

$$
\boxed{\qquad
H(M_i\mid\mathcal O)\le C_0 m/u,\qquad
H(M_i\mid A_i,\mathcal O)\le C_2'/u .
\qquad}
\tag{3}
$$

**有无命中。** 记 $a_c=\Pr(A_{ic}=1)$，则 $\sum_c a_c\le\lambda$。由 $h(t)\le t\log(e/t)$ 及凹性，

$$
H(A_i\mid\mathcal O)\le\sum_c h(a_c)
\le \lambda\log(e d/\lambda)\ll m/u.
$$

**其余部分。** 已知 $A_i$ 后，依固定顺序对每个非空组以 $N_{ic}-1$ 个 1 和一个 0 编出计数，共 $N_i$ 位。由此知道 $D_i$。再对每个非空组用 $\lceil\log_2(1+D_i N_{ic})\rceil$ 位记录 $Q_{ic}$，因为 $0\le Q_{ic}<D_i N_{ic}$。空组的计数和舍入项都为零。总位数至多

$$
C' N_i(1+N_i+\log(1+B_i)).
$$

给定 $A_i,\mathcal O$ 后这是可逐段读完的前缀码。若长度为 $l_a$，对应二进区间互不相交，故 $\sum_a2^{-l_a}\le1$。对消息概率 $p_a$ 用对数凹性得 $\sum_a p_a\log(2^{-l_a}/p_a)\le0$，即熵至多是平均位数乘 $\log2$。$N_i$ 是独立指示量之和，$\mathbb E N_i=\lambda$、$\mathbb E N_i^2\le\lambda+\lambda^2$，并与 $B_i$ 独立。取平均即得第二个界，再由链式法则得第一个界。

单行熵上界不足以说明某个指定的未来位置难以预测。[下界篇](NOISY-PREDICTION-LOWER.md)用较长窗口反向读出余数，再利用平稳性得到下一行的条件熵下界。
