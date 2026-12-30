# 用数位低次多项式检验一整族筛余集

整理　**Le Cao**　·　[首页](../../README.md) · [总索引](../README.md) · [E01　数位筛与平方比较](../five-research/E.md)

[选参数和运行工具](../../tools/digital_sieve/README.md) · [判定位数](DIGITAL-FAMILY.md) · [加强次数](DIGITAL-TRANSFER.md) · [逐因子门槛](DIGITAL-SPECTRUM.md) · [实多项式阈值](DIGITAL-TESTS.md) · [Lean 和复算记录](../worklog/2026-12-27-digital-sieve.md)

**可以解决什么。** 从 $0,\ldots,2^n-1$ 选出使若干一次式同时只有少量素因子的点。即便在选点前任意固定一部分数位，或按任意实低次多项式的平方给点打权，合格点仍保留应有量级的质量。筛出的同一批点对所有这些检验同时有效。

**进一步改变取样分布。** [混合读位](DIGITAL-MIXED.md)让各个叶指定不同的读位数、区段数与评分次数。得到一份平方比较后，可以继续用[条件分块](DIGITAL-TILT.md)、[独立偏置的精确分界](DIGITAL-PRODUCT.md)或[任意相互作用图](DIGITAL-GIBBS.md)。例如令 $N=2^n$，对满足第 1 节条件的两条一次式，取总限额 5、筛限 $N^{1/67}$，各位独立且概率在 $[0.45,0.55]$ 时还可检验 $\lfloor n/2000\rfloor$ 次多项式的平方。指数权的次数可由[连续区间](DIGITAL-RELATIVE.md)或[整数格](DIGITAL-LATTICE.md)估算。见[复算和限制](../worklog/2026-12-27-digit-weights.md)。

**偏置盒需要预留多少次数。** 用[三对角递推](DIGITAL-PROJECTION.md)或[圆周压缩](DIGITAL-COMPRESSED.md)核对有限截断误差，已有点集还可直接用[同阶矩阵](DIGITAL-CENTERED.md)。密度上限趋于无穷且至多多项式增长时，[统一尾部公式](DIGITAL-UNIFORM.md)和[实际取样判据](DIGITAL-ALL-DEGREES.md)允许评分次数在[固定次数](DIGITAL-WINDOW.md)与[线性次数](DIGITAL-SHARP.md)之间任意变化。线性次数下，[补偿构造](DIGITAL-COMPENSATION.md)表明即使原表几乎没有误差，也可以达到该增量。

例如取 $N=2^n$，把 $x$ 的任意 $\lfloor n/40\rfloor$ 位预先固定。对充分大的 $n$，余下的 $x$ 中至少有

$$
c\frac{2^{n-\lfloor n/40\rfloor}}{(\log N)^2}
$$

个使 $(2x+3)(2x+5)$ **无平方因子、总素因子数至多 5、每个素因子都大于 $N^{1/73}$**。把两式换成 $2x+1$ 与 $2N-2x-1$ 仍成立。第二个例子同时包含正斜率和负斜率。交换指定的位置和值，无需重新计算筛权。

这里的 $1/40$ 用了[固定位和自适应决定树的专门估计](DIGITAL-TRANSFER.md)，没有给出有效起始位数。若只固定 $\lfloor n/48\rfloor$ 位，还能将素因子下限提高到 $N^{1/48}$。对带 $2^n$ 的一次式，[局部判定程序](DIGITAL-FAMILY.md)可以自动识别允许的位数。较小输入可用整数证书单独核验。以下一般结果为纸面证明。已由 Lean 重放的有限引理与尚未形式化的部分在[核验记录](../worklog/2026-12-27-digital-sieve.md)中分列。

## 1　一般定理

固定 $k\ge1,C>0$。令 $L_i(x)=a_ix+b_i$ 为 $k$ 个整系数非常数一次式，允许系数随 $N$ 变化。假定

1. 在 $0\le x<N$ 上各值为奇数且在 $[1,CN]$ 中。
2. 任意两式满足 $a_ib_j-a_jb_i\ne0$。
3. 对每个奇素数 $p$，使 $p\mid\prod_i L_i(x)$ 的余类数 $\nu_p<p$。

第三条排除了固定素因子。特别地每式本原，$\nu_p\le k$。用 $\Omega$ 表示计重数的总素因子数。定义

$$
V(z)=\prod_{2<p\le z}\left(1-\frac{\nu_p}p\right),\qquad
\mathcal S(z)=\{x:\ p\mid \textstyle\prod_i L_i(x)\Rightarrow p>z\},
$$

$$
\mathcal G_R(z)=\{x\in\mathcal S(z):\ \min_i L_i(x)\ge2,\,
\textstyle\prod_i L_i(x)\text{ 无平方因子},\,
\Omega(\textstyle\prod_i L_i(x))\le R\}.
$$

$\mathbb E$ 始终表示全体 $N$ 点平均。对下表任意一对 $(k,R)$ 存在 $\alpha,\delta>0$ 及 $c_1,c_2>0$，只依赖固定参数。取 $z=N^\alpha$。当 $n$ 充分大时，对每个在立方体上非负、实多线性次数 $\le\delta n$ 的 $F$ 有

$$
c_1 V(z)\mathbb E F
\le\mathbb E F1_{\mathcal G_R(z)}
\le\mathbb E F1_{\mathcal S(z)}
\le c_2 V(z)\mathbb E F. \tag{1}
$$

| 一次式条数 $k$ | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 总限额 $R$ | 2 | 5 | 8 | 12 | 16 | 20 | 24 | 28 | 32 | 36 |
| 一次式条数 $k$ | 11 | 12 | 13 | 14 | 15 | 16 | 17 | 18 | 19 | 20 |
| 总限额 $R$ | 41 | 45 | 50 | 55 | 59 | 64 | 69 | 74 | 79 | 84 |

**两式可取 $\alpha=1/67,\ \delta=1/100$，三式可取 $\alpha=1/301,\ \delta=1/512$。** 这些参数使用[固定分母估计](DIGITAL-TRANSFER.md)和有理系数。若要处理任意一组非负多项式而且更看重次数，两式可取 $\alpha=1/707,\delta=1/84$。主文开头的 $1/40$ 仅供树检验。另有[变化间隔估计](DIGITAL-GAPS.md)及其较短的构造。第 2 至 6 节先证便于移植的线性扣分版本。[等额扣分](DIGITAL-CAP.md)改动第 2 节的因子计数和第 3 节的主项，已能达到表中除 $10,12,15,16$ 之外的所有整数。余下四项由[素因子幂和](DIGITAL-POWERS.md)各再省一个，在极限模型中总高度相同的素因子配置也可获得不同的权。表中均为充分限额。最优性须按所选规则分别判断。

**任意固定维数均可取 $R=\lfloor k\log(2k)+2.8584\sqrt k\rfloor$。** 这里先固定 $k$ 再令 $n$ 增大。[逐因子权](DIGITAL-FACTORS.md)把只看总高度时的线性项降低了约 $0.19092 k$。[有限计数矩阵](DIGITAL-SPECTRUM.md)将该规则下的最佳门槛化为可逐步夹逼的量，并给出 $k\log(2k)+C_*\sqrt k+O(k^{3/7})$，其中 [$2.43\le C_*<2.8584$ 的检验](DIGITAL-CONSTANT.md)还给出有限维修正。例如 $k=100$ 时该积分构造给出 556，[高精度幂和构造](DIGITAL-POWERS.md)进一步给出 $R=555$，可取 $(\delta,\alpha)=(1/8900,1/967635)$ 或 $(1/32768,1/138173)$。$k=30$ 时可取 $R=135$。只看总高度的两套扣分条件在各自范围内有[最优整数证书](DIGITAL-THRESHOLDS.md)与[更精确的渐近式](DIGITAL-AIRY.md)。

**如何使用。**

- 固定位、深度不超过 $\delta n$ 的任意自适应二叉问答树的接受集，都可作 $F$。对每个接受叶写出其路径指示再相加。再用[树检验](DIGITAL-TRANSFER.md)扩大可用深度，结合 $V(z)\gg_k(\log N)^{-k}$ 即得开头的例子。
- 取 $F=1$，再取 $F=P^2$，可知 $\mathcal G_R$ 上任意实次数 $\le\delta n/2$ 的 $P$ 的平方平均与全立方体相差至多常数倍，两个方向都成立。故这样的 $P$ 不能在 $\mathcal G_R$ 上恒为零，除非在整个立方体上恒为零。
- 允许少量局部根碰撞，甚至某些素数下所有根重合。规模应保留实际的 $V(z)$。简单把它在两个方向上都换成 $(\log N)^{-k}$ 会漏掉随系数变化的局部因子。
- 若要检验稠密的二元域低次方程，实次数可能很高。另用[频率估计第 6 节](DIGITAL-FREQUENCIES.md#binary)的分块容斥结论，得到 $\mathcal S$ 上的近独立性，筛限需另选。
- 若只看实多项式的符号，指示函数的实次数也可能很高。[阈值检验](DIGITAL-TESTS.md)允许在原始数位上直接判断 $p\ge0$，还能对多个判断作任意布尔组合。此时须另计加性误差，次数范围与 (1) 不同。

## 2　筛权和它的正支撑

选常数
$0<\tau<s<1,\ v>1+2s,\ \lambda\ge1,\ \lambda+kv<R+1$。
令 $y=N^{1/v},\ z=y^\tau$。将 $2<p\le k$ 的条件逐个精确保留，记它们的共同筛余指示为 $J$，周期均值 $J_0\gg_k1$。以下 $p$ 除另行说明外都指 $\max(2,k)<p\le y$。

对每个 $p$ 把原有禁类等概率补足到恰好 $k$ 个不同类，各素数独立。先固定任一补法。写 $B_p$ 为补足后的命中指示，

$$
f_p=k/p,\quad g_p=k/(p-k),\quad H_p=(f_p-B_p)/(1-f_p),\quad
u_p=\log p/\log y.
$$

对这些素数构成的无平方因子数 $d$，写 $H_d=\prod_{p\mid d}H_p,\ g(d)=\prod_{p\mid d}g_p,\ t_d=\log d/\log y$。包含 $d=1$。取实多项式 $P\ne0,\ P(0)=0$，写 $w(t)=P((1-t/s)_+)$。定义

$$
G=\sum_{d\le y^s}g(d),\qquad A(x)=\sum_{d\le y^s}w(t_d)H_d(x),
$$

$$
c_p=\begin{cases}\lambda&u_p\le\tau,\\1-u_p&u_p>\tau,\end{cases}
\qquad W=J\left(\lambda-\sum_p c_p B_p\right)A^2. \tag{2}
$$

若 $W(x)>0$，则 $J=1$，且到 $z$ 为止所有补过的禁类也都避开。更大的每个实际素因子按 $\log p/\log y$ 算高度，高度不足 1 的差额已计入扣分。人工命中只会增加扣分。故互异素因子数小于

$$
\lambda+\frac{\log\prod_i L_i(x)}{\log y}
\le\lambda+kv+O_{k,C}(1/\log N)<R+1 .
$$

此时命中的 $p\le y^s$ 不足 $\lambda/(1-s)$ 个。这些位置 $H_p=-1$，其余 $H_p=g_p$。按命中子集分组，$|A|\le\|P\|_\infty 2^{\lambda/(1-s)} G$，故**正部** $W_+\ll G^2$。负部不要求这个界。

平方因子和取值 1 稍后处理。先说明如何在不取正部的情况下证明 $\mathbb E FW\gg G\mathbb E F$。

## 3　周期主项等于一个差分能量

记 $\mathbb E_0$ 为所有所用素数的余类独立且均匀时的均值。中国剩余定理说明它就是整个周期平均。$H_p$ 在命中时为 $-1$，其余为 $g_p$，故 $\mathbb E_0H_p=0,\ \mathbb E_0H_p^2=g_p$。不同 $H_d$ 两两正交。若强制命中 $p$，把 $d$ 和 $pd$ 两项合并，得到

$$
\mathbb E_0 A^2=\sum_d g(d)w(t_d)^2,\qquad
\mathbb E_0 B_p A^2=f_p\sum_{p\nmid d}g(d)
   \big(w(t_d)-w(t_d+u_p)\big)^2 . \tag{3}
$$

Lean 有限恒等式把正交和命中条件作为输入。少数真正的素数条件已经被 $J$ 独立提出。以下写 $d\mu(t)=k t^{k-1}dt/s^k$，$0\le t\le s$，记
$m=\int w^2\,d\mu>0,\ D_w(u)=\int(w(t)-w(t+u))^2d\mu(t)$。则

$$
\frac{\mathbb E_0 W}{J_0 Gm}
=\lambda-\frac{k}{m}\int_0^1(1-u)D_w(u)\frac{du}{u}
-\frac{k}{m}\int_0^\tau(\lambda-1+u)D_w(u)\frac{du}{u}+o(1).
\tag{4}
$$

称右侧不含 $o(1)$ 的量为 $\mu_*$。要求 $\mu_*>0$。下面给出取极限的细节，以保证该条件不依赖系数或补法。

1. 对 $X\le y^s$，有 $\sum_{d\le X}g(d)=C_k(\log X)^k+O_k((1+\log X)^{k-1})$，其中 $C_k>0$。把 $g$ 延拓为在其余数上为零，写成 $(d\mapsto\tau_k(d)/d)*h$，$\tau_k$ 计有序 $k$ 重因子分解。$h$ 在大素数的局部生成多项式为 $(1+g_p X)(1-X/p)^k$。一次项 $O_k(p^{-2})$，其余非恒项绝对值之和也 $O_k(p^{-2})$。有限个省略素数的局部多项式是 $(1-X/p)^k$。故 $\sum |h(d)|(1+\log d)^k<\infty$，$\sum h(d)>0$。对 $\tau_k(d)/d$ 的部分和逐次用调和和与积分比较，主项为 $(\log X)^k/k!$，误差为上述阶。卷积即得断言，尤其 $G\asymp(\log y)^k$ 且 $g(d)/G$ 给出的 $t_d$ 分布收敛到 $\mu$。
2. 有 $\sum_{p\le X}\log p/p=\log X+O(1)$。例如从 $\log(\lfloor X\rfloor!)=\sum_{p^a\le X}\lfloor X/p^a\rfloor\log p$ 出发，去掉取整的代价 $O(X)$ 来自 Chebyshev 界。该界由 $\binom{2m}m\le4^m$ 控制 $(m,2m]$ 的素数对数和再按二进制分段得到，高次幂另计 $O(\sqrt X\log X)$。除以 $X$ 后 $a\ge2$ 的贡献有界。再分部求和得 $\sum_{p\le X}1/p=\log\log X+O(1)$。特别地，$\sum_p f_p u_p^2\to k/2$。
3. 去掉 (3) 中 $p\nmid d$ 对归一化惩罚的改变量至多常数乘 $\sum f_p g_p u_p^2=o(1)$，因为 $w$ 全局 Lipschitz，而 $p\mid d$ 的 $g$ 质量至多 $g_pG$。在 $u\ge\varepsilon$ 上，连续且一致等度连续的差分平方族可用有限网逼近，第 1 步给出对 $u$ 一致的积分替换。第 2 步给出 $f_p$ 加权和的极限 $k\,du/u$，在 $\tau$ 处可分段。$u<\varepsilon$ 的总贡献是 $O(\varepsilon^2)+o(1)$。令 $\varepsilon$ 趋零即得 (4)。

**简例。** 取 $P(z)=z$ 时，$m=2/((k+1)(k+2))$，第一项惩罚为
$k(H_{k+2}-2-\log s+2s/(k+3))$，这里 $H_j=\sum_{a=1}^j1/a$ 表示调和数，与局部因子按语境区分。第二项惩罚至多 $(\lambda-1+\tau)k\tau^2/(2s^2m)$。直接验证第一式时，先令 $b=s-t$，用

$$
\int_0^1(1-u)\min(b,u)^2\,du/u=b^2(-\log b-1/2+2b/3),
$$

再作 beta 积分。[一般多项式公式](DIGITAL-THRESHOLDS.md)连同小素数项全部可用有理运算和对数外包检查。

## 4　频率系数如何避免对数损失

展开 (2) 并合并相同的最简频率。每个非零频率 $a/q$ 都有奇平方自由分母，且 $q\le C_k y^{1+2s}$，因为每一项至多用了两个 $d\le y^s$、一个额外素数以及 $J$ 中有限个素数。我们证明

$$
|\widehat W(a/q)|\le C'G\,K_k^{\omega(q)}/q. \tag{5}
$$

常数与位数、一次式和补法无关。$J$ 的频率与其余模数互素，系数模至多 1，影响吸收到固定常数。以下先省去 $J$。

**平方项。** 对模 $p$ 的非零频率，$|\widehat H_p|\le g_p$，且 $H_p^2=g_p+(g_p-1)H_p$，故 $|\widehat{H_p^2}|\le|g_p-1|g_p$。展开 $A^2$，在每个 $p\mid q$ 处可以选左、右或两边同时含 $p$，三个界相加为
$C_p=(2+|1-g_p|)g_p\ll_k 1/p$。
在 $p\nmid q$ 处若只选一边则均值为零。因此两边移除 $q$ 的素因子后，剩下的是**同一个**整数，乘上 $g$ 求和至多 $G$。这给出 $G\|P\|_\infty^2\prod_{p\mid q}C_p$。

**扣分项。** 在 $B_p A^2$ 中先用 $B_p H_p=-B_p$ 将每边换成 (3) 里的差分。两边系数之积至多 $L_w^2 u_p^2$，$L_w$ 为 $w$ 的 Lipschitz 常数。$B_p$ 的任一系数模至多 $f_p$。若 $p\nmid q$，需额外乘 $f_p$。若 $p\mid q$，把原先的 $C_p$ 换成 $f_p\le C_p/2$。于是合起来至多

$$
G\prod_{p\mid q}C_p\left[
\lambda\|P\|_\infty^2+
\lambda L_w^2\left(\sum_p f_pu_p^2+
\tfrac12\sum_{p\mid q}u_p^2\right)\right].
\tag{6}
$$

第一和趋于 $k/2$，第二和不超过 $\log q/\log y\le1+2s$（省去 $J$ 后）。这正是先做差分的好处，若只按 $|B_p|$ 逐素数相加会多出 $\sum f_p$。由此得到 (5)。

取 $(1+2s)/v<\theta<1$，用[频率估计 (1)](DIGITAL-FREQUENCIES.md)和 $F\ge0$。先令 $D/n\le\delta$ 足够小，再令 $n$ 大，(5) 的非零频率总损失可压到正主项的一半以下。于是对每个补法有

$$
\mathbb E F W\gg G\mathbb E F. \tag{7}
$$

### 5.1　便于手算的线性权

取 $P(z)=z$ 以及

$$
s=5/12,\quad v=37/20,\quad\lambda=57/25,\quad\tau=1/50 .
$$

于是 $(1+2s)/v=110/111,\ \lambda+2v=6-1/50,\ \tau/v=2/185$。由第 3 节的粗上界

$$
\mu_*\ge\lambda-2(1/12+\log(12/5)+2s/5)
 -6(\lambda-1+\tau)\tau^2/s^2>0.011091.
$$

有理检查用对数级数和几何尾界。Lean 的 pair_slack独立用指数正项和证明 $>1/100$。

这里 $J=1$，$C_3=6$，其余 $C_p\le8/p$，因为 $p\ge5$ 时 $C_p=6/(p-2)-4/(p-2)^2$。对 $n$ 充分大，(6) 的方括号至多
$\lambda+\lambda s^{-2}(1.1+(1+2s)/2)<32$。故 (5) 可用 $32G\cdot 3\cdot8^{\omega(q)}/q$。由[频率估计 (2)](DIGITAL-FREQUENCIES.md)，取 $D=\lfloor n/4096\rfloor$ 时 (7) 左侧除以 $G\mathbb E F$ 的下界为

$$
\mu_*/6-32\cdot 7\cdot 2^{-156}-o(1)>0.
$$

若 $\mathbb E F=0$，(1) 自动成立。此处对 $D$ 的选择还须通过下一节的坏点删除。

### 5.2　次数提高四倍的五次权

取

$$
P(z)=12z-45z^2+100z^3-96z^4+34z^5,\qquad
(s,v,\lambda,\tau)=(2/5,37/20,459/200,1/40).
$$

则 $\lambda+2v=6-1/200,\ (1+2s)/v=36/37,\ \tau/v=1/74$。用[精确差分积分](DIGITAL-THRESHOLDS.md)得 $m\mu_*>19/10000$。取 $K=8$，对 $p=3$ 额外付 $3C_3/8=9/4$，其余无需额外因子。用系数绝对值之和及加权和估计 $\|P\|_\infty,L_w$，由 (6) 得 $|\widehat W(a/q)|\le 60000000 G\cdot 8^{\omega(q)}/q$。

取[频率估计 (7a)](DIGITAL-FREQUENCIES.md) 的 $h=10,H=14$。有 $25/1023<1/40<1/37$ 且 $12/1023<1/74$。非零频率损失除以 $G\mathbb E F$ 至多 $60000000\cdot7\cdot2^{-48}+o(1)<0.000002$，足以保留正主项并满足第 6 节的删除条件。

### 5.3　其他筛权怎样输出次数

先给出使用原频率估计 (7a) 时的充分条件。取 $K=4k$。若 $p\ge2k$ 则 $p C_p=k(1+g_p)(3-g_p)\le4k$，较小的例外用
$E_*=\prod_{\max(2,k)<p<2k}\max(1,p C_p/K)$
吸收。$J$ 的频率在 $p\le k$ 处满足 $1\le K/p$，其均值至少 $1/\prod_{2<p\le k}p$。因此可用

$$
M_*=\frac{m\mu_*}{\prod_{2<p\le k}p},\qquad
B_*=E_*\lambda\left[(\sum |a_i|)^2+
\left(\frac{\sum i|a_i|}{s}\right)^2
\left(\frac k2+\frac1{10}+\frac{1+2s}{2}\right)\right]
$$

作周期主项下界与系数常数上界，均以 $G$ 为单位，允许主项有 $o(1)$ 误差。这里 $a_i$ 指 $P$ 的系数。采用这组原估计时可从 $h=10$ 起逐步增大，直至

$$
\frac{2h+5}{2^h-1}<\min\left(\frac1{40},1-\frac{1+2s}{v}\right),\quad
\frac{h+2}{2^h-1}<\min(\alpha,1/2),\quad
14 B_*\,2^{H+2-2^{h-4}}<M_* .
$$

第一处严格余量允许吸收 $J$ 所带的固定分母。第二处限制删除代价。第三处使 (7a) 的常数项损失小于一半。由此可取 $\delta=2^{-h}$。输入合格的任一固定筛权，增大 $h$ 总能通过。

**两种次数计算器。** degree.py 采用[变化间隔估计第 6 节](DIGITAL-GAPS.md)的加强条件，从 $h=7$ 开始。它保留上面计算 $B_*,M_*$ 的方法，对允许跳跃的权作[窄带修正](DIGITAL-POWERS.md)。两式只需四个短整数就能得到 $\delta=1/128,\alpha=1/55$。用这套估计，三式若更看重筛限可取 $\delta=1/1024,\alpha=1/102$。这些不同档位都可用同一张表重算。本文开头和第 1 节的较强参数另由 transfer.py 复核。

## 6　从带符号平均回到实际合格点

**下界。** 在 $W>0$ 的点中，若 $p^2\mid L_i(x)$ 则 $z<p\le\sqrt{CN}$。斜率一致有界，对大 $N$ 这样的 $p$ 不整除斜率。逐素数至多 $N/p^2+1$ 个点，合计 $O_{k,C}(N/z+\sqrt N)$。若 $p$ 同时整除两式，则整除相应非零行列式。它的模为 $O_C(N)$，故 $p>z$ 的这种素数至多 $O_{k,C,\alpha}(1)$ 个，各排除至多 $N/z+1$ 个点。某式取值 1 至多再去掉 $k$ 个点。

写 $M_D=\sum_{d\le D}\binom nd$。由 Walsh 展开 $\max F\le M_D\mathbb E F$。基本版本选 $\delta$ 充分小使 $M_D\ll N^\beta$ 且 $\beta<\min(\alpha,1/2)$。第 5.1 节用 $14/4095<2/185$ 即可。对增强参数，改用[按分母分段删除](DIGITAL-GAPS.md)的估计，只需 $\beta<1/4$。两个版本都给出坏点的平均 $F$ 质量为 $o(G^{-1})\mathbb E F$，即使乘正部上界 $O(G^2)$ 也可并入 (7)。保留同时通过补足禁类至 $z$ 的合格点，指示记为 $I$。于是

$$
\mathbb E FI\gg G^{-1}\mathbb E F .
$$

**上界。** 记 $I'$ 为通过补足禁类至 $z$ 的全部点（含 $J=1$）。另取 $A_\tau$，用 $w_\tau(t)=(1-t/\tau)_+$ 替代 $w$。在 $I'=1$ 的点上 $A_\tau=\sum g(d)w_\tau(t_d)\asymp G$，由第 3 节的部分和即知。另一方面 $J A_\tau^2$ 的周期均值 $O(G)$，且满足第 4 节仅平方项的系数界，分母至多 $C_k y^{2\tau}$。故 $\mathbb E F J A_\tau^2\ll G\mathbb E F$，推出 $\mathbb E FI'\ll G^{-1}\mathbb E F$。

**撤去人工禁类。** 记 $V_* = J_0\prod_{\max(k,2)<p\le z}(1-k/p)$。由第 3 节的素数倒数和估计，$V_*\asymp(\log y)^{-k}\asymp G^{-1}$。每个已避开真实禁类的点，在素数 $p$ 处继续通过的概率是 $(p-k)/(p-\nu_p)$，于是

$$
\mathbb E_{\rm 补法} I=\frac{V_*}{V(z)}1_{\mathcal G_R(z)},\qquad
\mathbb E_{\rm 补法} I'=\frac{V_*}{V(z)}1_{\mathcal S(z)}.
$$

平均两个界即得 (1)。只对 $p\le z$ 要求补足后仍通过。若误把这一步做到 $y$，就不能由 (7) 推出相应的点态包含关系。

## 7　从一次平方比较得到所有偶次矩

以下结论只用 (1) 的**上界**和样本量。对 $E\subseteq\mathcal S(z)$，若 $|E|\ge cNV(z)$，记 $\mathbb E_E$ 为归一化样本平均。则存在固定 $C_0$，使任意不同集合 $S$ 对应的实系数 $a_S$、任意次数 $d\ge1$、任意整数 $r\ge1$ 满足

$$
\mathbb E_E\left|\sum_{|S|\le d} a_S\chi_S\right|^{2r}
\le C_0^{rd}\left(\sum_{|S|\le d}(2r-1)^{|S|}a_S^2\right)^r. \tag{8}
$$

当 $2rd\le\delta n$，取 $F=|\sum a_S\chi_S|^{2r}$ 直接用上界，所得比较常数与 $d,r$ 无关。另一种情况只用 $N/|E|\ll n^k\le C_0^{rd}$，然后在全立方体使用 Bonami 不等式。sample_bonami已将这两段与研究台的 [Bonami 引理](https://github.com/CGandGameEngineLearner/goldbach-proofs/blob/5bb0e9e1b73c8ffa69fe117bfccfe015f585d5f4/lean/Conjectures/EmberEdisonNumberTheory/OaiOstmannInverseGoldbach/Ostmann/BonamiMonomialFamily.lean)接通。特别地，实线性和的 $2r$ 阶矩至多 $(C r\sum_i a_i^2)^r$。对所有 $r$ 优化 Markov 不等式即得次高斯尾界。

若 $E$ 要求各式都是真素数，某个素数 $\le z$ 的例外点至多 $kz$ 个。对低次分支，$kz M_D/N=o(V(z))$，因为 $\alpha=\tau/v<1/3$ 且前面可取 $\beta<1/2$。故仍有相同上界。这样，真素数情形的 (8) 只剩**一个标量条件** $|E|\gg NV(z)$。没有这个条件时，也总有上述未归一化上界。

### 一个无须对每个偶数假设计数下界的例子

令 $2N\le M<4N$ 为偶数，$E_M=\{0\le x<N:\ 2x+1,\ M-2x-1\text{ 均为素数}\}$。则对任意固定 $A>0$，除 $O_A(N/(\log N)^A)$ 个这样的 $M$ 外，(8) 同时适用于所有次数、系数和矩阶。

这里单独调用 [Bazzanella 与 Languasco 第 1 节式 (2) 前后的经典几乎处处结果](https://iris.polito.it/retrieve//B-L.pdf#page=2)，取 $H=1$。该文在 $T<m,l\le 2T$ 中以 von Mangoldt 权计数，对 $5T/2<M\le7T/2$，主项是该窗内整数有序对数乘奇异级数 $\mathfrak S(M)$。分别取 $T=\lfloor3N/4\rfloor,N,\lfloor6N/5\rfloor$，三个区间覆盖所需范围，窗内的整数对数 $\gg N$。去掉高次素数幂至多损失 $O(\sqrt N\log^3 N)$，再除以 $O(\log^2 N)$ 去权。每对至少有一端小于 $2N$，按对称性至少保留一半。

奇素数 $p\mid M$ 时 $\nu_p=1$，否则为 2。由[同文第 1 页的奇异级数乘积](https://iris.polito.it/retrieve//B-L.pdf#page=1)可见
$V(z)\asymp\mathfrak S(M)/\log^2 N$，
因为 $p>z$ 且 $p\mid M$ 的因子只有有界个。故上述计数满足标量条件。对一个任意指定的例外偶数，本文没有提供这个真素数下界。两式近素数结论 (1) 对允许的每个 $M$ 都成立。

## 8　来源和判读

- 本地的[筛法交叠笔记](SIEVE-OVERLAP.md)、Walsh 展开及立方体矩估计提供了根碰撞、对角化和立方体范数的起点。研究台的 [Brun 分块均值](https://github.com/CGandGameEngineLearner/goldbach-proofs/blob/5bb0e9e1b73c8ffa69fe117bfccfe015f585d5f4/lean/Conjectures/EmberEdisonNumberTheory/OaiDickmanBrunUpperSieve/JointDickman/Arithmetic/BrunBlockMean.lean)与 Bonami 模块在本地直接导入。
- [Green 与 Tao 的 Selberg 筛限制估计](https://jtnb.centre-mersenne.org/item/10.5802/jtnb.538.pdf#page=7)使用有理频率的筛权展开。[Franze 的平方权下界筛](https://arxiv.org/pdf/1012.3809#page=3)和 [Lewulis 的近素数元组研究](https://arxiv.org/abs/2203.09432)给出相关背景。这里的最优性只针对明确定义的权与正主项条件，文献中无数位检验的近素数计数有更强结果，参见 [Maynard 的表 1](https://arxiv.org/pdf/1205.4610#page=2)。
- [Bourgain](https://arxiv.org/abs/1307.0398)处理单个真素数的指定二进制位，[Maynard](https://arxiv.org/abs/1604.01041)研究缺位素数。本文的直接对象是**同时检验所有实低次权的多式筛余集**。新的本地工作包括变化位上的整体插值、带符号筛权的同频合并、补足后消去局部损失，以及成对验证可达门槛和全形状障碍。这里没有作全球首创或最优纪录判断。
