# C0019　消去两份素数名单，检查完整整数表的四阶迹

整理　**Le Cao**　·　[首页](../../README.md) · [总索引](../README.md) · [D98　五次方根筛与奇偶性](../five-research/D.md)

2026-12-29 · [档案](../conjectures/C0019.md) · [索引](../conjectures/README.md) · 复算 · 有限引理 · [记录](../worklog/2026-12-26-rough-parity.md)

[混合矩阵](C0019-ARRAYS.md)显示只看形状不够。这里改查一个非负量。两条乘数轴都用全部整数，不挑素数，不给每个乘数另外配权。若某个充分大偶数越线，这个量就得超过明确的下限。另一方面，充分长的每个窗口中，此量的平均值能省任意对数幂。由此可在几乎所有目标上同时控制所有事后挑选的矩形。

这个量仍使用 $N-ab$ 的素性。只消去了挑选 $a,b$ 的工作，没有把素数信息全部消去。平均结果不提供逐个目标的上界。

## 1　定义和三个下限

设 $X\le N\le 2X$，$\mathcal L=\log X,\ L=\log N,\ z=\exp(\mathcal L^{1/10})$，$I_N=(N/3,2N/3)$。置

$$
C_z(x)=\prod_{p<z}\frac{p}{p-1}\mathbf1_{p\nmid x},\qquad
 e(x)=\mathbf1_{X/4\le x\le 2X}\left(\mathbf1_{x\text{ 素}}\log x-C_z(x)\right).
 \tag{1}
$$

乘积取素数，区间外直接补零。对二的非负整数次幂 $A$，取整张实矩阵

$$
M_N(a,b)=\mathbf1_{ab\in I_N} e(N-ab),\qquad
 A\le a<2A,\quad 1\le b\le 2X/A .
$$

每个可能非零的位置都在列范围中。定义

$$
Q_A(N)=\sum_{a,a'}\left(\sum_b M_N(a,b)M_N(a',b)\right)^2,\qquad
 Q_\alpha(N)=\sum_{N^{1/5}/2<A\le X^\alpha\exp(-\sqrt{\mathcal L})} Q_A(N).
 \tag{2}
$$

为区别两个下标，下文 $A$ 总为整数，$\alpha$ 总为 $0$ 与 $1$ 之间的实数。第一式是 $\operatorname{tr}((M_N M_N^\mathsf T)^2)$，展开后为整张表上所有四格交叉的带号乘积之和，包含重行和重列。

沿用[原表](C0019-SEMIPRIME.md)，$S$ 是 $q\in I_N$ 满足 $P^-(q)>N^{1/5}$ 且 $N-q$ 为素数的行数，$J$ 是同一批行的 $(-1)^{\Omega(q)}$ 之和，按重数。**对每个充分大的偶数**，若 $3125J>1249S$，则三项同时成立，

$$
Q_\alpha(N)>d_\alpha\,\frac{N^2}{L^3}.
 \tag{3}
$$

| $\alpha$ | 素数超额下端 $c_\alpha$ | $d_\alpha$ |
| ---: | ---: | ---: |
| $.491$ | $.00164$ | $3\cdot10^{-14}$ |
| $.495$ | $.04965$ | $3\cdot10^{-8}$ |
| $.500$ | $.10965$ | $7\cdot10^{-7}$ |

另一方面，对 $[X,2X]$ 内任意长 $H\ge X^\alpha$ 的连续整数窗口 $\mathcal J$，对任意固定 $D>0$，

$$
\sum_{N\in\mathcal J} Q_\alpha(N)\ll_D H X^2/\mathcal L^D .
 \tag{4}
$$

(4) 中包括所有整数目标。三档允许选不同的窗口。Markov 给超过 (3) 下限的整数在各自窗口内仅占任意负对数幂比例。这不改进[原表定向短窗](C0019-FINER.md)的越线数范围，(4) 控制了带任意两端权的更大一族测试，且平均这一步只用局部 Fourier 估计及加法大筛。

## 2　逐目标下限

令 $U=\mathfrak S(N) N/(3L^2)$。用[二因子篇 (2)](C0019-SEMIPRIME.md)的逐点路线及其所列分布输入。若越线，$q$ 恰含两枚素因子的行数 $C_2>1.49595194\,U$。令 $P_0=X^\alpha\exp(-\sqrt{\mathcal L})$。先放掉较小素因子大于 $P_0$ 的部分。这批的单列质量趋于

$$
b_\alpha=\int_\alpha^{1/2}\frac{dt}{t(1-t)}
                  =\log((1-\alpha)/\alpha).
 \tag{5}
$$

由[网格篇 §3](C0019-FIBERS.md)的乘积上筛，这部分的实测数至多 $(4b_\alpha+o(1))U$。具体可以先以 $\alpha-\epsilon$ 作固定下端，分盒后用上筛，再令 $\epsilon$ 趋零。$\alpha=.5$ 时也如此，平方行可按 $O(\sqrt N)$ 计。

留下 $a$ 为 $N^{1/5}<a\le P_0$ 中的素数，$b$ 为任意使 $ab\in I_N$ 的素数，记此区域为 $\mathcal R$。大尺度上必有 $b>a$。固定 $a$，$b$ 在 $(N/(3a),2N/(3a))$ 中，由素数定理及分部求和，

$$
\#\mathcal R=(\log4-b_\alpha+o(1))N/(3L).
$$

同一张表的模型满足

$$
\sum_{(a,b)\in\mathcal R} C_z(N-ab)
    =(\log4-b_\alpha+o(1))\,U L.
 \tag{6}
$$

说明为何筛模型可逐个目标使用。截小素数容斥到 $\lfloor(\log\mathcal L)^2\rfloor$ 层。尾的绝对和按全部 $ab$ 对应的整数估计，每个乘积只出现一次。含至少 $k$ 个小素数的项可按 $\binom{\omega_{<z}}k$ 计价，先算倍数，得 $O(X(\sum_{p<z}1/p)^k/k!)$，再乘归一化因子仍有任意对数节省。所用模数至多 $z^k=X^{o(1)}$。对每个 $a$，按 [Bombieri–Vinogradov 定理 17，素数版见练习 24](https://terrytao.wordpress.com/2015/01/10/254a-notes-3-the-large-sieve-and-the-bombieri-vinogradov-theorem/) 在 $b$ 上求和，误差为任意预定负对数幂乘 $N/a$。$a,b>z$，若 $(d,N)>1$，$ab\equiv N\bmod d$ 不可行，否则只有一个单位类。主项按 $1/\varphi(d)$ 补尾，同样有阶乘节省。乘 $\prod_{p<z}p/(p-1)$ 后局部乘积为 $(1+o(1))\mathfrak S(N)$，即 (6)。

因 $\log(N-ab)\ge L-\log3$，(5)–(6) 给

$$
\sum_{\mathcal R}e(N-ab)>
 (1.49595194-\log4-3b_\alpha-o(1))UL
 >c_\alpha U L .
 \tag{7}
$$

外部输入的用法和上筛的方向在这里与 (4) 无关。

**消去两端选择。** 对任意实向量 $u,v$，两次 Cauchy 给

$$
|u^\mathsf T M_N v|^4\le \|u\|_2^4\|v\|_2^4 Q_A(N).
 \tag{8}
$$

先对 $v$ 用一次，再将平方范数展开，对 $(a,a')$ 的系数 $u_a u_{a'}$ 用一次。此式对任意矩阵成立。取 $u$ 指示所选素数 $a$，$v$ 指示 $N/(6A)<b<2N/(3A)$ 中素数。由素数定理，两者人数乘积至多 $(5+o(1))N/L^2$。确实 $a$ 轴长度至多 $A$ 且 $\log A\ge L/5-O(1)$，$b$ 轴长度 $N/(2A)$ 且对数至少 $L/2-O(1)$。因此乘积小于 $2.3^2 N/L^2$。

非空二倍段数至多 $.44L$，$\mathfrak S(N)\ge1$，后者可由将孪生素数乘积下放到所有 $m\ge2$ 的 $\prod(1-1/m^2)=1/2$ 看出。由 (7)–(8) 和四次幂平均不等式，

$$
\left(\frac{c_\alpha N}{3L}\right)^4
 \le (.44L)^3\,(2.3)^4 (N/L^2)^2 Q_\alpha(N).
 \tag{9}
$$

有理数比较 $c_\alpha^4>.44^3\cdot6.9^4 d_\alpha$ 即得 (3)。

## 3　对任意单列的四阶迹估计

以下单列不再必须是 (1)。$O_\infty$ 表示可得任意预定的负对数幂。取 $X^\epsilon\le T\le X^{1-\epsilon}$，$T$ 为窗口中的整数个数。假设实列 $e$ 支撑在 $[X/4,2X]$，$|e|\le\mathcal L^C$，将整数轴切成相邻长度 $T$ 的块 $J$，且

$$
\sum_J\Phi_J\ll_\infty X,\quad
 \Phi_J=\sup_{B\subseteq J\,\text{区间}}\sup_{\lambda\in\mathbb R}
       \left|\sum_{x\in B} e(x)\exp(2\pi i\lambda x)\right|.
 \tag{10}
$$

令 $M_N,Q_A$ 如 (2)，只要 $A\ge X^\epsilon$，$A\le T$ 且 $A/T\ll_\infty1$，就有

$$
\sum_{N\in\mathcal J} Q_A(N)\ll_\infty T X^2 .
 \tag{11}
$$

这里和下文常数可以依赖 $\epsilon,C$ 和 (10) 的常数。这给一个能用到其他单列的中间步骤。它借鉴 [C0007 第二十一轮逐底估计](C0007-R21-LOCAL.md)及[第十七轮的列差](C0007-R17-SIGNS.md)，改为先对每个 $N$ 把两端选择都消去。因此 (8) 内的**两份向量均可依赖 $N$ 和整张表**，不用对所有选择枚举求并。

### 3.1　换元与截点

展开 (2)。$a=a'$ 的项合计 $\ll T X^2\mathcal L^{4C}/A$，$b=b'$ 的项合计 $\ll T X A\mathcal L^{4C}$。其余令 $a'=a+d>a,\ b'=b+k,\ k\ne0$，反向由对称性计。置

$$
x=N-ab,\quad y=N-a'b,\quad
 f_h(x)=e(x)e(x-h).
$$

四项之积恰为 $f_{ak}(x) f_{a'k}(y)$，且

$$
x-y=db,\qquad a y=(a+d)x-dN,\qquad N=y+(a+d)b .
 \tag{12}
$$

固定 $a,d,k,y$，$x$ 落在 $x\equiv y\bmod d$ 的一个区间。因为 $b=(x-y)/d$，所有条件包括 $N\in\mathcal J$、$b,b+k$ 的范围、四格的中央限制，代入后都是一维线性不等式的交。反之每个这样的 $x$ 唯一恢复 $b,N$。

把 $x$ 再限于一个 $T$ 块 $J$。由 (12)，可出现的 $y$ 均在长至多 $3T+O(1)$ 的一个区间中，因 $d\le a$。每个模 $d$ 剩余类出现 $O(T/d)$ 个 $y$。令

$$
R_h(J,d)=\sum_{v\bmod d}\max_{B\subseteq J\,\text{区间}}
      \left|\sum_{x\in B,\ x\equiv v\bmod d} f_h(x)\right|^2 .
 \tag{13}
$$

固定 $a,d,k,J$，对 $y$ 求和，取 $|f_{a'k}|\le\mathcal L^{2C}$，再对 $v$ 用 Cauchy，得上界
$\ll\mathcal L^{2C} T\sqrt{R_{ak}(J,d)/d}$。共有 $O(X)$ 个 $(a,k)$，$O(X/T)$ 个块。对 $a,k,J,d$ 再用 Cauchy，$1/d$ 求和为对数。要得 (11) 只需

$$
\sum_{a\sim A,\ 0<|k|\le 2X/A}\sum_J\sum_{1\le d\le A}
                       R_{ak}(J,d)\ll_\infty T X^2 .
 \tag{14}
$$

这里 $a\sim A$ 为 $A\le a<2A$，允许将 $d$ 补到 $A$，因为 (13) 非负。

### 3.2　先保留每类自己的最大区间

在每个 $J$ 右侧补零至最近的二次幂长度，取二进子块族 $\mathcal D(J)$，涉及 $\Phi_J$ 时只按原 $J$ 内的交计。每个 $B$ 用 $O(\mathcal L)$ 个子块表示，Cauchy 后放到全部子块，故不同剩余类可分别取最大值。记 $\widehat f(\lambda)=\sum_x f(x)\exp(2\pi i\lambda x)$。按单位根正交并将分数约至最简分母，

$$
\begin{aligned}
 \sum_{d\le A}R_h(J,d)
 &\ll\mathcal L\sum_{B\in\mathcal D(J)}
        \sum_{d\le A}\frac1d\sum_{v\bmod d}
           |\widehat{f_h\mathbf1_B}(v/d)|^2\\
 &\ll\mathcal L^2\sum_{B\in\mathcal D(J)}
        \sum_{q\le A}\frac1q\sum_{v\bmod q}^{*}
           |\widehat{f_h\mathbf1_B}(v/q)|^2 .
 \end{aligned}\tag{15}
$$

第一个 $1/d$ 来自剩余类平方和，第二行用 $\sum_{q\mid d,\ d\le A}1/d\ll\mathcal L/q$。若先把不同 $v$ 的最优区间强制一致，第一行就没有依据。

取 $Q_0=\mathcal L^P$，$P$ 待选。对 $Q<q\le2Q,\ Q\ge Q_0$ 用[加法大筛命题 6](https://terrytao.wordpress.com/2015/01/10/254a-notes-3-the-large-sieve-and-the-bombieri-vinogradov-theorem/)于每个 $B$，带 $1/q$ 后至多

$$
\ll (T/Q+Q)\sum_{x\in B}|f_h(x)|^2 .
$$

各层子块互不相交，故 (15) 的大分母部分至多
$\mathcal L^{O_C(1)}(T/Q_0+A)T$。对 $a,k,J$ 加总，再除以 $TX^2$，为
$\ll\mathcal L^{O_C(1)}(1/Q_0+A/T)$。这说明 (11) 中为何要求 $T$ 超过较短的乘数轴。

### 3.3　低分母使用移位全体

固定 $B$ 与一个频率 $\lambda$。把 $h$ 在全体整数上放开，以卷积 Plancherel 得

$$
\sum_{h\in\mathbb Z}|\widehat{f_h\mathbf1_B}(\lambda)|^2
       \le \Phi_J^2\sum_x|e(x)|^2 .
 \tag{16}
$$

确实关于 $h$ 的和是 $e(x)\mathbf1_B(x)\exp(2\pi i\lambda x)$ 与反射 $e$ 的卷积。取前者变换的上确界即可。对 $h=ak$，非零 $h$ 的重复次数不超过 $d_2(|h|)$，$|h|\le4X$。Cauchy、$\sum_{h\le4X}d_2(h)^2\ll X\mathcal L^3$、(16) 及单项上界 $|B|\mathcal L^{2C}$ 给

$$
\sum_{a,k\ne0}|\widehat{f_{ak}\mathbf1_B}(\lambda)|^2
 \ll X\mathcal L^{O_C(1)} |B|\Phi_J .
 \tag{17}
$$

此处仍按 (14) 的 $a,k$ 范围。每个 $J$ 上 $\sum_{B\in\mathcal D(J)}|B|\ll T\mathcal L$。对 (15) 中 $q\le Q_0$ 的部分应用 (17)，得总费用 $\ll T X \mathcal L^{O_C(1)} Q_0 \sum_J\Phi_J$。先定目标精度，再选 $P$，最后把 (10) 的精度取高，得到 (14)。本证明对移位 $ak$ 的全部分解求了均方，没有要求每个固定移位的素数相关有渐近式。

## 4　应用与尚缺的估计

对 (1) 的 $e$，长度 $T\ge X^{1/3+\epsilon}$ 且 $T\le X^{1-\epsilon}$ 时 (10) 是[乘积短窗 (6)](C0019-FLATNESS.md)的单枚素数版。这里从 $P-C_z/\log x$ 乘回 $\log x$，用分部求和吸收一个对数。原始局部输入为 [MRSTT 定理 1.1(ii)](https://arxiv.org/pdf/2411.05770v2#page=4)。从几乎所有实起点转为固定分块，可在每个块之前取长 $T$ 的起点段，应用长 $2T$ 的覆盖窗。没有好起点的块按坏起点测度除 $T$ 计，边界格直接平凡估计。

证明 (4) 只须取 $T\asymp X^\alpha$。求和时补到全部 $X^{1/5}/2<A\le X^\alpha\exp(-\sqrt{\mathcal L})$，满足 $A/T\ll_\infty1$。至多 $O(\mathcal L)$ 个二倍段，(11) 仍有任意对数节省。长窗口按这些段长覆盖。这也说明 (2) 特意去掉顶端一小段的作用。其单列质量在 (5) 中为 $o(1)$。

**两端可事后选。** 一般地，满足 (10) 时，取 (11) 允许且一致满足其上下界的二倍段。除 $O_D(T/\mathcal L^D)$ 个目标外，同时对所有这些 $A$、所有 $|u_a|,|v_b|\le1$ 有

$$
\left|\sum_{a,b}u_a v_b M_N(a,b)\right|\le X/\mathcal L^D .
 \tag{18}
$$

由 (8) 和 Markov 即得，复向量可分实虚部。$u,v$ 可以看过 $N$、所有乘数以及所有素性以后再选。也可以在乘数轴上另截任意区间、指定其素因子个数或取任意子集。只要求两端权作乘积，不能任意逐格取符号。单个整数窗口内的例外集由迹控制，不随选法改变。对 (10) 也可以使用[乘积短窗](C0019-FLATNESS.md)中有一个小因子的支路，此时不必固定 $1/3$ 的长度下限。

**距离逐偶数还差什么。** 若能把 (4) 改成对每个偶数都成立的 $Q_\alpha(N)=o(N^2/L^3)$，则任一档都能排除大越线点。(12) 中的 $y$ 若只对一个目标取值，$N$ 的窗口长度变成 1，大分母估计中的 $A/T$ 就失去控制。不能把平均结论直接用于孤点。没有证明超过门槛就一定越线，(3) 只给必要性。

程序对有理阈值作外包。小表把 $\log p$ 换成固定整数、模型换成模 30 的计数，先按行再按列平方，另按 (12) 由 $y$ 独立反求四个中央截点，逐项核对对角和其余项。检验的是适用于任意实列的恒等式。另检查 4515、4704 个分母分组。Lean重放 23 条有限引理，包括任意有限实矩阵的 (8)、四次幂平均、换元、宽度、成本和三个阈值。没有形式化 (10)、大筛、素数分布和渐近部分。
