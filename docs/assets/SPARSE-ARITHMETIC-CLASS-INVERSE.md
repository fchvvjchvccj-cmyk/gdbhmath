# 从余项反求素数上的标记分布

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-s)　·　[双边大筛与稀疏算术](../contents/2027-01-01.md#area-5)

2027-01-01 · [向量配对估计](SPARSE-ARITHMETIC-CLASS-MATCHING.md) · [连续公式与反例](SPARSE-ARITHMETIC-CLASS-LAW.md)

这里考察可逆性。对角线 $x=m$ 上的余项就够了。有两种输入方式。第一种只看限选 $k$ 个单位类时的绝对极值，适用于非负标量。第二种看余项向量，可以有负号，还能在没有极限时恢复有限素数段内的混合矩。

## 1　只凭预算与绝对极值

假定 $0\le b(p)\le C$ 满足[小模数估计 (O1)](SPARSE-ARITHMETIC-OPTIMAL-CLASSES.md)。取

$$
L_m=\log m/m,\qquad
 D_{m,k}(m)=\max_{|A|\le k}|r_{m,A}(m)|,\qquad
 B_m(\kappa)=\log m\,D_{m,\lfloor\kappa/L_m\rfloor}(m).
$$

$\kappa\ge0$ 表示预算乘以 $\log m/m$ 后的大小。$M<m\le2M$ 仍取整数均值。以下三条等价。

1. 素数 $p\le z$ 上 $b(p)$ 的经验分布有弱极限 $\mu$。
2. 对所有正有理数 $\kappa$，$\mathbb E_M B_m(\kappa)$ 有有限极限。
3. 对所有正有理数 $\tau$，$\mathbb E_M G_m(\tau)$ 有有限极限，其中

$$
G_m(\tau)=\max_{k\ge0}
               \{\log m\,D_{m,k}(m)-\tau k L_m\}.                   \tag{I1}
$$

条件成立时，$B_m$ 在 $\kappa$ 的每个有界区间上、$G_m$ 在 $\tau$ 的每个远离零的紧区间上，均按平均一致绝对误差趋于极限 $B,G$。极限彼此确定，并有

$$
\begin{aligned}
 G(\tau)&=\sup_{\kappa\ge0}\{B(\kappa)-\tau\kappa\}
        =\int_{y>\tau}(y\log(y/\tau)-y+\tau)\,d\mu(y),\\
 B(\kappa)&=\inf_{\tau>0}\{G(\tau)+\tau\kappa\},\\
 -\tau G'(\tau)&=\int(y-\tau)_+\,d\mu(y),\qquad
      (\tau G'(\tau))'_+=\mu((\tau,\infty)).
 \end{aligned}                                                      \tag{I2}
$$

最后的下标 $+$ 表示右导数。零点的原子由总概率为 1 恢复。只要知道各固定预算的平均极值，不用知道哪些类入选，也能恢复标记分布。

## 2　把问题降到按素数直接排列的确定性函数

对实数 $z>2$ 写 $L_z=\log z/z$，定义

$$
\begin{aligned}
 b_z(\kappa)&=L_z\operatorname{Top}_{\lfloor\kappa/L_z\rfloor}
                     (z b(p)/p:p>z),\\
 g_z(\tau)&=L_z\sum_{p>z}[z b(p)/p-\tau]_+ .
 \end{aligned}
$$

由[配对篇 (P8)–(P9)](SPARSE-ARITHMETIC-CLASS-MATCHING.md)有

$$
\begin{aligned}
  \mathbb E_M\sup_{0\le\kappa\le K}|B_m(\kappa)-b_m(\kappa)|
                 &\ll\sqrt{K e_M},\\
  \mathbb E_M\sup_{\tau\ge\tau_0}|G_m(\tau)-g_m(\tau)|
                 &\ll e_M/\tau_0,\qquad
          e_M=(1+\log\log M)^2/\log M.                              \tag{I3}
 \end{aligned}
$$

因为允许少选且有空集，(I1) 等于分别取 $U_a=-mr_{m,a}(m)$ 与 $-U_a$ 两张表的 $L_m\sum_a[\pm U_a-\tau]_+$ 再取较大值。非负的素数表在负方向给零。这解释了绝对极值为何保留足够的信息。

固定 $K<\infty,\tau_0>0$。函数 $b_z$ 在 $[0,K]$ 上有界，关于预算的模连续性为 $C(|\Delta\kappa|+L_z)$。$g_z$ 在 $[\tau_0,\infty)$ 仅用 $p\le Cz/\tau_0$，在那里一致有界且一致 Lipschitz。两者在 $z$ 上还有下列缓变性。若 $z\le z'\le(1+\delta)z$，$0<\delta\le1$，则

$$
|b_z(\kappa)-b_{z'}(\kappa)|+
   |g_z(\tau)-g_{z'}(\tau)|\ll_{K,\tau_0}\delta+o(1) .                \tag{I4}
$$

由普通素数定理，跨过的 $(z,z']$ 只贡献 $O(\delta)+o(1)$。其余项的尺度和阈值只变化 $O(\delta)$ 的相对量。$b$ 的允许个数变化为 $O(K\delta/L_z+1)$，每项最多 $O(L_z)$，$g$ 的项数至多 $O_{\tau_0}(1/L_z)$，$\tau>C$ 时两表的阈值和均为零。

由此，对于任一固定参数，若 $b_m$ 或 $g_m$ 的二进段均值有极限，则相应的 $b_z$ 或 $g_z$ 本身有同一极限。事实上，先把 $(2,z]$ 分成若干二进段，用有界性控制短尾，得普通前缀均值的极限。相减可得每个固定 $\delta>0$ 的 $(z,(1+\delta)z]$ 均值极限。用 (I4) 再令 $\delta$ 降至零即可。参数的有限网格还给出紧区间一致性。这一步把模数平均变成能在不同尺度相减的确定性极限。

## 3　三条等价及逆变换

**1 推 3。** 对每个 $\tau>0$，$g_z$ 在普通素数定理及标记弱收敛下收敛到[式 (P11)](SPARSE-ARITHMETIC-CLASS-MATCHING.md)，即 (I2) 的积分。用 (I3) 即得。

**2 推 3。** 由第 2 节，$b_z$ 在有界预算上趋于连续极限 $B$。有
$g_z(\tau)=\sup_{\kappa\ge0}(b_z(\kappa)-\tau\kappa)$，只须用不超过 $Cz/\tau$ 的素数，故取上确界的 $\kappa$ 可限于仅依赖 $C,\tau$ 的有界区间。取极限再用 (I3) 即得。

**3 推 2。** 同理 $g_z$ 在远离零的紧区间上一致收敛。令 $\kappa_z=L_z\lfloor\kappa/L_z\rfloor$。按顺序选取的阈值恒等式为

$$
b_z(\kappa)=\inf_{0<\tau\le C+1}\{g_z(\tau)+\tau\kappa_z\}.
$$

若非零项不够，取 $\tau\downarrow0$ 即可。将 $\tau$ 限于 $[\epsilon,C+1]$ 最多损失 $\epsilon\kappa$，因 $g_z$ 非增。先取 $z\to\infty$，再令 $\epsilon\downarrow0$ 得 $B$ 和 (I2) 的第二行。结合 (I3) 得到 2。

**3 推 1。** 这一步无需先假设标记的弱极限存在。对 $c>1$ 有精确消去远端的公式

$$
g_z(\tau)-\frac{\log z}{\log(cz)}g_{cz}(c\tau)
   =\log z\sum_{z<p\le cz}\frac{[b(p)-\tau p/z]_+}{p}.               \tag{I5}
$$

固定 $1<c\le2$。两边除以 $c-1$，右边距
$\frac{\log z}{(c-1)z}\sum_{z<p\le cz}[b(p)-\tau]_+$
至多 $O_{C,\tau}(c-1)+o(1)$，由 $1<p/z\le c$ 和素数定理。左边极限为 $(G(\tau)-G(c\tau))/(c-1)$。$G$ 是有限凸函数，故此极限再令 $c\downarrow1$ 得 $-\tau G'_+(\tau)$。

为从短段转到全部素数，对固定 $c$ 依次用端点 $Z,Z/c,Z/c^2,\ldots$，先加有限段，其余素数比例按素数定理可任意小。故 $p\le Z$ 上 $[b(p)-\tau]_+$ 的平均值在 $Z\to\infty$ 后距上述差商的上极限至多 $O_{C,\tau}(c-1)$。让 $c\downarrow1$。所有 $\tau>0$ 的这种平均都收敛。$[0,C]$ 上概率测度列有弱收敛子列，任一子列极限的这些积分相同，取右导数得全部正尾概率，故极限唯一。于是 1 成立。回到 (I2) 的积分表达式，直接微分得到普通导数 $G'$，包括 $\mu$ 在 $\tau$ 有原子的情形。

若要检查[连续公式 (L2)](SPARSE-ARITHMETIC-CLASS-LAW.md)所需的全部联合分布，只须对每个固定 $r$ 的每个单位类 $a$ 用权重 $b(p){\bf1}_{p\equiv a\bmod r}$ 重复此判据。该权重满足 (O1)，因为同余合并后模数至多增大固定倍数。正值部分恢复后，由该类的素数密度 $1/\varphi(r)$ 补出零值概率。只对未筛选的 $b$ 做一次检验只能恢复边缘分布。

## 4　不用对观测数据求导的恢复公式

回到[配对篇](SPARSE-ARITHMETIC-CLASS-MATCHING.md)的有符号向量情形。定义

$$
A_m(h)=L_m\sum_a h(-m\mathbf r_{m,a}(m)),\qquad
 \mathcal R h(y)=\langle y,\nabla h(y)\rangle .
$$

假设 $h(0)=0,\ \nabla h(0)=0$，$h$ 与 $\mathcal R h$ 的梯度全局 Lipschitz，$h$ 二阶连续可微。取 $w\in C^2([1,2])$，$w(1)=w(2)=0$。则无论标记是否有极限分布，都有

$$
\boxed{\begin{aligned}
 \frac{\log M}{M}\sum_{M<p\le2M}w(p/M)h(\mathbf b(p))
   =\frac1M\sum_{M<m\le2M}\frac{\log M}{\log m}
     \left(w(m/M)A_m(\mathcal R h)
            +\frac mM w'(m/M)A_m(h)\right)
       +O_h\left(\|w\|_{C^1} e_M+
                         \frac{\|w\|_{C^2}}M\right).
 \end{aligned}}                                                      \tag{I6}
$$

除端点约定外，两边都只用同一个二进段。$w'$ 与 $\nabla h$ 都是对事先选定的测试函数求导。取 $h(y)=y_i y_j$ 时 $\mathcal R h=2h$，因此一次交叉矩观测就能估计该段的素数交叉矩。

**证明。** 对实数 $z$ 设 $H_h(z)=\sum_{p>z} h(z\mathbf b(p)/p)$。项的绝对值为 $O_h((z/p)^2)$。在素数之间可逐项求导，$H'_h(z)=H_{\mathcal Rh}(z)/z$。在素数处跳跃 $-h(\mathbf b(p))$。分段积分 $w(z/M)H_h(z)$ 的导数，得到精确恒等式

$$
\sum_{M<p\le2M}w(p/M)h(\mathbf b(p))
      =\int_M^{2M}\left(w(z/M) H_{\mathcal R h}(z)/z
                        +w'(z/M)H_h(z)/M\right)\,dz .
$$

被积函数在任意长度 1 的子段内振幅 $O_h(\|w\|_{C^2}/M)$。事实上 $H_h,H_{\mathcal Rh}\ll M/\log M$，两者在素数间导数为 $O_h(1/\log M)$，跨过一个素数时各改变 $O_h(1)$。为得到 (I6) 所列的更精确离散误差，分开计光滑部分和跳跃。光滑部分每单位段振幅 $O_h(\|w\|_{C^2}/(M\log M))$，非零跳跃至多 $O(M/\log M)$ 次，边缘不完整段的贡献为 $O_h(\|w\|_{C^1}/\log M)$。用整数右端点和替换积分，乘 $\log M/M$ 后代价 $O_h(\|w\|_{C^2}/M)$。最后用 (P2) 对 $L_m H_h(m)$ 和 $L_m H_{\mathcal Rh}(m)$ 分别替换，即得 (I6)。

若要无权的完整二进段，令 $w$ 在 $[1+\delta,2-\delta]$ 为 1，在两端以固定光滑函数过渡到 0，$0\le w\le1$ 且 $\|w\|_{C^j}\ll \delta^{-j}$，$j=1,2$。取 $\delta=\sqrt{e_M}$。由普通素数的 (O1) 在两端的估计，删去端部的代价为 $O_h(\delta)$。所以 (I6) 左边可以把 $w$ 去掉而右边保留上述 $w$，误差 $O_h(\sqrt{e_M})$。

## 5　联合分布和可辨识的范围

对有符号有界向量权重，以下两条等价。

* 素数上的 $\mathbf b$ 有联合弱极限 $\mu$。
* 每个光滑紧支撑的 $h$，在 $h(0)=0,\ \nabla h(0)=0$ 时，$\mathbb E_M A_m(h)$ 都有极限 $a(h)$。

此时

$$
\int h\,d\mu=a(\mathcal R h)-a(h),\qquad
      a(h)=\int_1^\infty\int h(y/s)\,d\mu(y)\,ds.                    \tag{I7}
$$

正向由 (P10)。反向先用 (P2) 给出 $|A_m(h)|$ 的二进段均值有界，和第 2 节一样从二进段均值收敛推出前缀均值收敛，因而对任意固定连续权函数可用分块逼近。代入 (I6)，用 $\int_1^2 t w'(t)\,dt=-\int_1^2 w(t)\,dt$，得到素数侧的加权极限为 $(a(\mathcal R h)-a(h))\int_1^2 w(t)\,dt$。先固定 $w$ 再令端部宽度降到零，得到整个二进段的极限。再按二进段求和给出素数前缀极限。所有此类 $h$ 均能检测远离原点的分布，原点质量由总概率恢复。由紧性和唯一性得证。

还可将第二条中的测试族换成可数族。取在半径 $C+1$ 的球内为 1 的固定光滑紧支撑函数，乘以次数至少 2 的每个单项式。$\mathcal R h$ 的期望若未另行假定，可在 (P2) 中将它换成单项式次数乘 $h$，因为素数侧 $\|W_p\|\le C$ 时两者完全相同。一次矩由 (O1) 分部求和给出，常数矩为 1。紧集上的多项式逼近于是足以确定联合分布。这里不能随意对余项表使用无截断的高次幂，(P4) 单独只给二次控制。

上述恢复使用所有单位类的余项，或第 1 节中所有固定预算的极值。只知道无限制时的一个常数项不足以反推分布。例如取权重在若干等密度类型上分别按下表分配，两种分布的均值均为 1，且 $\mathbb E(y\log y)$ 都为 $\log2$。

| 分布 | $\Pr(0)$ | $\Pr(1)$ | $\Pr(2)$ | $\Pr(4)$ |
|---|---:|---:|---:|---:|
| 甲 | $1/2$ | 0 | $1/2$ | 0 |
| 乙 | $3/8$ | $1/2$ | 0 | $1/8$ |

可用模 17 的 16 个单位类按比例指派作为实际素数权重。对 $17\nmid m$，两者 $c_m\equiv1$。对 $17\mid m$，两者的 $I_m$ 都为零。故两种输入的[式 (L8)](SPARSE-ARITHMETIC-CLASS-LAW.md)对每个模数给出同一近似，但 $2<\tau<4$ 时 (I2) 的 $G$ 对甲为零、对乙为正。由此可见预算信息确实增添了可区分的内容。

## 6　只观测素数模数，和相关文献的界线

第 1 节的三个条件仍然等价，如果第 2、3 条中的平均只取 $M<m\le2M$ 内的素数 $m$。第 5 节联合分布的判据也一样。证明用[配对篇 (P12)](SPARSE-ARITHMETIC-CLASS-MATCHING.md)得到同样的 (I3)。若素数模数的二进均值收敛，按素数个数加权合并二进段得素数前缀均值收敛。对每个固定 $\delta>0$，普通素数定理保证 $(z,(1+\delta)z]$ 内的素数比例，故 (I4) 仍将它转成实数 $z$ 上的极限。对第 5 节，在 $A_m(h)$ 中先换成 $L_m H_h(m)$。它也有 (I4) 型缓变性，由第 4 节的导数界和跨过的素数个数即得。于是它在全部整数上有同一极限，可回到 (I7)。第 4 节的有限区间公式 (I6) 仍按整数求和，这里改变的是极限判据。

与现有工具的关系如下。

* [Harper 关于一般序列的方差渐近](https://arxiv.org/abs/2412.19644)及 [Lewko 与 Lewko 的变差形式](https://arxiv.org/abs/1111.6190)都处理算术级数中分布的二次量。本组公式关注从 $x=m$ 开始的无穷倒数尾项，给出向量配对、非线性检验和反向恢复。大筛、对角项主导及上界筛本身均是已有工具。
* [大模数下素数个数的矩](https://arxiv.org/abs/2402.07941)研究每类内素数个数随剩余类变化的分布，使用一致素数元组假设。这里只分辨足够靠前的加权项，未推出临界长度上完整的素数个数分布。
* 从 $\mathbb E(y-\tau)_+$ 的右导数读取概率尾是[保险数学中常用的变换](https://coin.wne.uw.edu.pl/~jgajda/SemZima2026/Insurance/html/lecture_5/unit_5.html)。此处要证明的是它能从绝对极值和模数平均恢复，特别是 (I3)、(I5) 以及没有分布极限时的 (I6)。

这是对照范围，不能由有限检索推断绝对的首创性。

## 7　计算与有限证明

有理数工具中的 `group_bounds` 返回 (O3) 的选取见证、并类后实得及成对损失界。`absolute_curve` 与 `penalized` 分别计算整张带符号预算表和费用变换。`interval_excess` 计算 (I5) 中去掉共同对数因子的有限和。`allocation` 以可行分配给 (L5) 的下界，同时以乘子和未用名额给上界。`mark_transform` 包围 (I2) 的 $G$ 并返回精确超额和严格尾概率。对数使用有理区间。测试包含穷举、费率端点和不可行输入。Lean 证明核验并类两侧、成对损失、配对平方误差和阈值合并不等式。
