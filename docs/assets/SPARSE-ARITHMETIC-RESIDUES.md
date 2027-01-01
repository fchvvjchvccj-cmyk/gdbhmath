# 最不利的余数类如何选择，误差有多大

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-s)　·　[双边大筛与稀疏算术](../contents/2027-01-01.md#area-5)

2027-01-01 · [共轭类与同余的强度](SPARSE-ARITHMETIC-FROBENIUS.md) · [有限精度的主峰](SPARSE-ARITHMETIC-CUTOFF.md) · [反求多项式](SPARSE-ARITHMETIC-ROOTS.md)

先固定伽罗瓦扩张 $E/\mathbb Q$ 和其群上的有界非负类函数 $f$。第 10 节将核心定理推广到满足小模数估计 (J11) 的任意有界非负素数权重，不再需要固定分裂域。在未分歧好素数上取 $b(p)=f(\mathrm{Frob}_p)$，删去的有限个素数处取零。可以是某类的指标、不同根数、带权根数或其非负组合。记 $d$ 为 $f$ 在全群上的平均。对模 $m$ 单位类的任意子集 $A$，记 $\rho_{m,A}$ 为[公式 (F1)](SPARSE-ARITHMETIC-FROBENIUS.md)给出的密度，根数在这里换成 $f$。写

$$
r_{m,A}(x)=
 \sum_{\substack{p\le x\\p\bmod m\in A}}\frac{b(p)}p
       -\rho_{m,A}\log\log x-\beta_{m,A},\qquad
 r_{m,A}(x)\longrightarrow0 .
$$

$\beta_{m,A}$ 由右侧的收敛条件确定。这一篇前四节的定理都无条件。固定域的素数输入为 [Frei 与 Tinková 命题 6.3](https://arxiv.org/pdf/2408.17441#page=35)推得的 (F5)，即单个单位类的一致任意对数次余项。相应隐常数非有效。

## 1　结果与量级

记 $\mathbb E_M$ 为在 $M<m\le2M$ 的整数上取均值。$M$ 充分大。$A$ 可以看过模数及全部素数后再选，包含空集。对 $x\ge M$，任意固定 $B>0$ 有

$$
\boxed{\quad
 \left(\mathbb E_M\max_A|r_{m,A}(x)|^2\right)^{1/2}
    \ll_{E,f,B}\frac1{(\log x)^B}+\sqrt{\frac M{x\log x}} .\quad}     \tag{J1}
$$

在 $M\le x<2M$ 也成立，证明见第 2 节末尾。第 3 节给出对所有 $x\ge m$ 同时成立的推论。

更精确地，取任意整数上限 $k\ge1$、实数 $0\le\lambda\le\log\log M$，令

$$
X_0=M\log M\,e^{-\lambda},\qquad
   D_{m,k}(x)=\max_{|A|\le k}|r_{m,A}(x)|,\qquad
   G(\lambda,k)=\left[\lambda-\log\max(1+\lambda,M/k)\right]_+ .
$$

则有以下一阶平均误差界，隐常数不依赖于 $\lambda,k$，

$$
\boxed{\quad
   \mathbb E_M\,\sup_{\substack{X_0\le x\le 2X_0\\x\ge m}}
       \left|D_{m,k}(x)-\frac d{\log M}G(\lambda,k)\right|
         \ll_{E,f}\frac1{\log M}.\quad}                               \tag{J2}
$$

例如取 $x=m$、不限制类数，得到

$$
\mathbb E_M\left|
   \log m\,\max_A|r_{m,A}(m)|
        -d\big(\log\log m-\log\log\log m\big)
                    \right|\ll_{E,f}1 .                              \tag{J3}
$$

若 $d>0$，这个 $O(1)$ 的平均误差小于发散的第二项。若只选至多 $M/(\log M)^a$ 个单位类，$0<a<1$ 固定，在 $x=m$ 处相应的括号变成 $(1-a)\log\log M$，仍只有 $O(1)$ 平均误差。类数上限约到 $M/\log\log M$ 时，再增加上限对 (J3) 所示的两阶已无影响。对所有模数分别成立的精确数值不由均值定理给出。

这里 $D$ 是按**任意子集**求和后的绝对值上界。式 (J2) 的下界只用负余项就能达到相同精度。这个问题有别于单个进程中的常数计算和对单个类误差取均方，相关工作有 [Languasco 与 Zaccagnini](https://arxiv.org/abs/0906.2132)、[Smith](https://arxiv.org/abs/1201.6007)。下文把经典大筛的均方估计和提前选取少数素数所在余数类的办法结合。没有把大筛本身视为新结论。

## 2　先对任意集合同时控制尾部

对 $N\ge 2M$、区间 $I=(N,2N]$，置 $a_p=b(p)/p$，其余整数 $a_n=0$，$h_I=\int_I dt/(t\log t)$。将 $\rho_{m,a}$ 在非单位类上延为 0。定义

$$
u_m(a)=\sum_{\substack{p\in I\\p\equiv a\bmod m}}a_p-\rho_{m,a}h_I,\qquad
 U_m(j)=\sum_{a\bmod m}u_m(a)e(ja/m),\qquad e(t)=e^{2\pi i t}.
$$

因 $p>m$，所有非单位类分量都为零。$j/m=b_0/l$ 约为最简分数时，$U_m(j)=U_l(b_0)$，含 $j=0,l=1$。实际和显然满足。密度的相容性由 (F1) 或按较粗余数类合并后取极限得到。因 $l\le2M$ 的倍数在区间里至多 $2M/l$ 个，Parseval 给出

$$
\mathbb E_M\, m\sum_a |u_m(a)|^2
   \ll\sum_{l\le2M}\frac1l
            \sum_{\substack{0\le b_0<l\\(b_0,l)=1}}|U_l(b_0)|^2 .     \tag{J4}
$$

**小分母。** 取 $R=(\log N)^C$，$C$ 按所需对数节省选择。$l\le R$ 时，对每个单位类用 (F5) 的两个端点，得 $|U_l(b_0)|\ll_{B'} l(\log N)^{-B'}$。这部分至多 $O_{B'}(R^3(\log N)^{-2B'})$，可任意缩小。

**大分母上的主项。** 令 $F$ 为 $E$ 的最大阿贝尔子域的导子。按 (F1)，$\varphi(l)\rho_{l,a}$ 在单位类上只依赖于 $a\bmod g$，$g=\gcd(F,l)$，有固定上界。这里用 $\mathbb Q(\zeta_F)\cap\mathbb Q(\zeta_l)=\mathbb Q(\zeta_g)$。因此对本原分数

$$
\left|\sum_{a\bmod l}\rho_{l,a}e(b_0a/l)\right|
                   \ll_E \|f\|_\infty/\varphi(l).
$$

具体地按 $a\bmod g$ 分组，用 $\sum_{s\mid(a,l)}\mu(s)$ 实施单位条件。在 $s\mid a$ 和一个模 $g$ 的类内求和，本原性使和为零，除非 $\operatorname{lcm}(s,g)=l$。后一情形每类至多一个 $a\bmod l$，且 $l/g\mid s$，这样的 $s$ 至多 $g$ 个。故 (J4) 中该主项平方贡献
$\ll h_I^2\sum_{l>R}1/(l\varphi(l))\ll h_I^2\log(2R)/R$，最后用 $l/\varphi(l)\ll\log(2l)$。

**大分母上的素数和。** 把 $l>R$ 按 $D<l\le2D$ 分段，互异最简分数在圆上的间距至少 $1/(4D^2)$。由[加法大筛](https://www.renyi.hu/~gharcos/large_sieve.pdf#page=1)，单段贡献至多

$$
\ll \frac{N+D^2}{D}\sum_{n\in I}|a_n|^2
     \ll \frac{1/D+D/N}{\log N}.
$$

为核对常数的一致性，令 $S(t)=\sum_{n\in I}a_n e(nt)$，在每个分数周围取长 $1/(4D^2)$ 的不交小弧。以每弧上 $|S|^2$ 的平均值加上绝对导数的积分控制弧心值。求和后上界为
$4D^2\|S\|_2^2+2\|S\|_2\|S'\|_2$。Parseval 给 $\|S'\|_2\le4\pi N\|S\|_2$。另 $\sum_{n\in I}|a_n|^2\ll1/(N\log N)$，由素数个数上界即得。

大分母两部分先用平方和的两倍控制。对 $D$ 求和后，$1/D$ 项至多 $O(1/R)$，$D/N$ 项至多 $O(M/N)$。选 $C$ 再选 $B'$，得到

$$
\left(\mathbb E_M\,m\sum_a|u_m(a)|^2\right)^{1/2}
        \ll_B (\log N)^{-B-2}+\sqrt{M/(N\log N)} .
$$

从 $N=x\ge 2M$ 起连续取二进段，用三角不等式在这个二次均值范数下求和。极限向量为 $(-r_{m,\{a\}}(x))_a$，因 (F5) 对每个有限的 $m$ 给出收敛。于是有后面还需要的较强形式

$$
\left(\mathbb E_M\,m\sum_{a\bmod m}|r_{m,\{a\}}(x)|^2\right)^{1/2}
        \ll_B (\log x)^{-B}+\sqrt{M/(x\log x)} ,
                         \qquad x\ge 2M .                              \tag{J5}
$$

其中非单位类分量约定为零。对任意 $A$ 用柯西不等式即得 (J1)。若 $M\le x<2M$，直接将 (J1) 由 $2M$ 退到 $x$，实际和和主项都至多 $O(1/\log M)$。此处没有使用这段上的 (J5)。

## 3　把均方界用于所有精度

任给固定 $A_0>0$，除去 $O_{A_0}(M/(\log M)^{A_0})$ 个模数后，同时对所有 $x\ge m$ 及所有单位类集合有

$$
|r_{m,A}(x)|\ll_{A_0}
                            \frac{\log\log(3x)}{\log(2x)} .           \tag{J6}
$$

事实上，取 $Z=M(\log M)^C$，在 $x_j=2^j Z$ 用 (J1) 和门槛 $1/\log x_j$。把例外比例相加，得到

$$
\ll_B\sum_{j\ge0}\left((\log x_j)^{2-2B}
                             +M\log x_j/x_j\right)
         \ll_B(\log M)^{3-2B}+(\log M)^{1-C}.
$$

取足够大的 $B,C$。两点之间用全体素数调和和及密度有界，变化量为 $O(1/\log x_j)$。从 $m$ 到 $Z$ 的整段质量和主项都仅为 $O_C(\log\log M/\log M)$。因此得到 (J6)。这个例外上界也足以在 $(M,2M]$ 的素数模数中任选一个满足 (J6) 的模数，只需取 $A_0>1$ 并用素数定理。

## 4　为何最不利的余数集合出现一个三重对数

写 $l=\log M$，$B_0=\max(1+\lambda,M/k)$，取

$$
Z_*=\frac{M l}{B_0},\qquad Z=\max(2X_0,Z_*).
$$

在本节的 $x$ 范围内有 $m\le x\le Z$，$Z\ge2M$。记

$$
\begin{aligned}
 h&=\log\log Z-\log\log x
       =\frac{G(\lambda,k)}l+O(1/l),\\
 \mu_a&=\sum_{\substack{x<p\le Z\\p\equiv a\bmod m}}\frac{b(p)}p,\qquad
 \nu_a=r_{m,\{a\}}(Z),\qquad
 V_m^2=m\sum_a|\nu_a|^2 .
 \end{aligned}
$$

第一行因 $\log(Z/x)=G(\lambda,k)+O(1)$，且 $\log x,\log Z=l+O(\log l)$。由 (J5)，$\mathbb E_M V_m^2\ll B_0/l^2$。注意 $V_m$ 与 $x$ 无关。模 1 的 (F5) 给 $\sum_a\mu_a=d h+O(1/l)$。逐类精确恒等式为

$$
-r_{m,\{a\}}(x)=\mu_a-\rho_{m,a}h-\nu_a .          \tag{J7}
$$

**上界。** 当 $B_0=M/k$，每个 $|A|\le k$ 均有 $|\sum_A\nu_a|\le\sqrt{k/m}\,V_m$，其均值 $O(1/l)$。其余两项均非负，和分别不超过 $dh+O(1/l)$ 与 $dh$。得到所需上界。当 $B_0=1+\lambda$ 且 $\lambda$ 有界时，用 $V_m$ 直接控制也足够。

余下 $B_0=1+\lambda$ 且 $\lambda$ 足够大。此时 $h\gg B_0/l$，因为 $\log(Z/x)\ge\lambda-\log(1+\lambda)-\log 2$。若 $\rho_{m,a}=0$，则好素数中没有这种正权重，$\mu_a=0$，$\nu_a=0$。否则 (F1) 表明 $\rho_{m,a}\gg_{E,f}1/m$，因为正权重只有有限种。由 $[u-v]_+\le u^2/(4v)$ 对 $v>0$ 成立，

$$
\sum_a[-r_{m,\{a\}}(x)]_+
     \le\sum_a\mu_a+
           \sum_{\rho_{m,a}>0}\frac{|\nu_a|^2}{4\rho_{m,a}h}
     \le d h+O(1/l)+O(V_m^2 l/B_0).
$$

最后一个误差的均值 $O(1/l)$。由于 $x\ge m$，在 $x$ 之后没有 $p\mid m$，所以所有单位类的总余项等于模 1 的余项，至多 $O(1/l)$。取补集即控制了另一符号。先用掉每类的主项 $\rho_{m,a}h$ 再估计剩余误差，是这里保留第二项的关键。若直接用 $V_m$，会损失 $\sqrt{1+\lambda}$ 倍。

**下界。** 取充分小的固定 $c>0$。若 $cZ_*\le 2X_0$，则 $G(\lambda,k)=O(1)$，零下界已足够。否则令 $A$ 为 $(x,cZ_*]$ 中素数所在的全部单位类。由素数个数上界，其大小至多 $C c M/B_0\le k$。于是

$$
\sum_{a\in A}\mu_a \ge d h-O_c(1/l),\qquad
   \left|\sum_{a\in A}\nu_a\right|\le O(B_0^{-1/2})V_m .
$$

第一步只少计 $(cZ_*,Z_*]$。第二项的均值 $O(1/l)$。由 (F1) 还有

$$
\rho_{m,A} h\ll\frac{M}{\varphi(m)}
                  \frac{1+\lambda}{B_0 l}
                 \ll\frac{m}{l\varphi(m)} .
$$

$m/\varphi(m)$ 在该段的均值有界，因为它等于 $\sum_{s\mid m}\mu(s)^2/\varphi(s)$，且 $\sum_{s\ge1}1/(s\varphi(s))<\infty$。代回 (J7) 即得下界。所有上下误差都由与 $x$ 无关、均值为 $O(1/l)$ 的量控制，这证明了含上确界的 (J2)。

最后取 $\lambda=\log\log M$，则 $X_0=M$。令 $k\ge2M$，有 $G=\log\log M-\log(1+\log\log M)$。把 $M$ 换成 $m$ 对 (J3) 的误差至多 $O(1)$，即得该式。这里的 $k$ 是约束，最优集合不必用满名额。

## 5　把任意集合的选择化成一次排序

回到[精度篇 (C1)–(C4)](SPARSE-ARITHMETIC-CUTOFF.md)的增长窗口。$t_i=L/\alpha_i$，$T_i=e^{t_i}$，$W=\log(Q(e^{-L})/(\mathcal D_H L^{-S}))$。每个位置有自己的固定类函数 $f_i$，选自有限表，记 $b_i(p)=f_i(\mathrm{Frob}_p)$。位置 $i$ 模 $m_i$ 的单个单位类 $a$ 的未截断强度记 $\rho_{i,a}$。删去 $p\le P$ 不改变 $T_i$ 处的余项，因为同时从常数中减去相同的和。重叠素数中大于 $T_i$ 者最多给出 $O(H/T_i)$，合计 $o(1)$。因此可用本篇的 $r$。

**无条件，给定任意模数。** 任选固定 $\epsilon>0$。取 $Z_i=\max(T_i,\exp((2Lk_i)^\epsilon))$。对每个单位类 $a$ 给分

$$
c_i(a;Z_i)=\sum_{\substack{T_i<p\le Z_i\\p\equiv a\bmod m_i}}
                         \frac{b_i(p)}p
                -\rho_{i,a}\log\frac{\log Z_i}{t_i}.
$$

由 (F5) 取 $B>3/\epsilon$，$|A_i|\le k_i$，则 $W=\sum_i\sum_{a\in A_i} c_i(a;Z_i)+o(1)$。这给出有限的排序办法，$Z_i$ 可能很大，非有效的隐常数没有给出有限精度保证。

**短到每个单位类只看一个整数。** 下列两种情形都可以用 $Z_i=\max(m_i,T_i)$。

1. 采用[精度篇第 4 节的 Hecke 广义黎曼假设](SPARSE-ARITHMETIC-CUTOFF.md)，对每个模数成立。先在 $Z_i(\log(2Z_i))^4$ 用 (C7)，因 $|A_i|\le m_i\le Z_i$，这段终点误差 $O(1/\log Z_i)$。再用全体素数调和和退回，误差 $O(\log\log(3Z_i)/\log(2Z_i))$。
2. 无条件，在每个预先指定的 $(M_i,2M_i]$ 中，除去比例趋零的模数组合后成立。甚至不要求各位置的选择相互独立，只要求每个模数在其区间内均匀，或在其中的素数上均匀。若 $M_i\le L^2$，在 $T_i$ 用 (F5) 即可。其余情形的严格联合范围见下段。

对第 2 项，不能只把 (J6) 的例外比例 $O((\log M_i)^{-A_0})$ 乘上任意多的 $H$。这里使用均值而非逐位置除去例外。取 $Y_i=\max(T_i,2M_i(\log(2M_i))^6)$。由 (J1)，在整数或素数模数上，对 $A$ 取上确界以后的余项绝对值均值至多

$$
\ll \sqrt{\log(2M_i)}
    \left((\log Y_i)^{-3}+\sqrt{M_i/(Y_i\log Y_i)}\right)
 \ll 1/t_i .
$$

第一因子来自限制在素数上的柯西不等式。最后一步在 $\log(2M_i)<t_i/2$ 时第二项有指数节省，其余情形 $\log(2M_i)\gg t_i$。若 $Y_i>Z_i$，仍有 $\log(2M_i)\gg t_i$，退回 $Z_i$ 用全体素数的估计只需 $O(\log(2t_i)/t_i)$。合计期望 $O(H\log L/L)=o(1)$，Markov 不等式给出所述联合结论。同一模数反复使用也成立。

用 $a$ 的代表 $1\le a\le m_i$，短公式为

$$
\boxed{
 \begin{aligned}
 c_i(a)&={\bf1}_{T_i<a\le m_i,\ a\ {\rm 素数}}\frac{b_i(a)}a
                -\rho_{i,a}\left[\log\frac{\log m_i}{t_i}\right]_+,\\
 W&=\sum_i\sum_{a\in A_i}c_i(a)+o(1).
 \end{aligned}}                                                       \tag{J8}
$$

$m_i=1$ 时令括号为零，第一项只在指标成立时计算。误差一致于所有集合。每个位置取至多 $k_i$ 个最大的正分给出上端，取至多 $k_i$ 个最小的负分给出下端。多个位置须共用同一组单位类时先逐类加分，再按共同上限选取。每个分数的绝对值 $o(1)$，因为首项 $\ll1/T_i$，且 $\rho_{i,a}\ll1/\varphi(m_i)$。甚至 $H$ 项合并后的单个分数也是 $o(1)$。按顺序逐个入选即可在 $o(1)$ 精度内逼近两端之间的任意值。

这给出了可指定模数的版本。以至多 $k$ 个类为约束，**极端值只需排序**，不必检查 $\sum_{j\le k}\binom{\varphi(m)}j$ 个集合。还可按 $a\bmod \gcd(m,F)$ 合并非素数的相同分数。若准许重复选择同一类的费用、不同的附加约束或改变命中规则，须另行分析，以上排序证明只用单位费用和个数上限。

## 6　不用广义黎曼假设，也能构造整个正负区间

沿用[精度篇第 7 节](SPARSE-ARITHMETIC-CUTOFF.md)的
$V=\sum_i d_i[\log(\log(2k_i)/t_i)]_+$，$d_i$ 为 $f_i$ 的全群平均。现有如下**无条件**结论。

* 给定任意模数区间 $(M_i,2M_i]$，第 5 节意义下除去比例趋零的模数组合后，所有筛选均有 $|W|\le V+o(1)$。
* 给定 $[-V,V]$ 内的任一目标（可随参数变化），能先选定这些模数区间，再对其中比例趋一的模数组合找出筛选，使 $W$ 和目标相差 $o(1)$。只用素数模数也可。
* 因此若要求对**所有模数和所有筛选**都保证 (G19) 第一式，$V=o(1)$ 的必要性无条件成立。对于没有稀疏性条件的个别指定模数，上述无条件充分性仍允许例外。去掉例外的一条途径是采用精度篇所列的 Hecke 假设。

**第一个断言。** 对 (J8) 的第一项先只计 $p\le k_i(1+\log(2k_i))^2$。用模 1 的 (F5)，贡献至多

$$
d_i\left[\log\frac{\log(2k_i)}{t_i}\right]_+
                                  +O(\log(2t_i)/t_i).
$$

若 $\log(2k_i)<t_i/2$，则该段为空。剩下至多 $k_i$ 个素数，贡献至多 $O(k_i/\max(T_i,k_i(1+\log(2k_i))^2))=O(1/t_i)$。

对主项部分，若 $m_i>T_i$，记 $w=\log m_i$、$v=\log(2k_i)$，则 $\sum_{A_i}\rho_{i,a}\le\min(d_i,C k_i/\varphi(m_i))$。当 $w\le v+2\log w$，$[\log(w/t_i)]_+\le[\log(v/t_i)]_++O(\log(2t_i)/t_i)$，这里用 $v\ge w/2$。当 $w>v+2\log w$，由 $m_i/\varphi(m_i)\ll w$，总密度至多 $O(1/w)$，乘 $\log(w/t_i)$ 后为 $O(1/t_i)$。于是 (J8) 的两项均介于 0 和相应的同一个上界之间，其差的绝对值也满足上界。对 $i$ 求和即得。

**构造。** 把 $2k_i$ 换成 $k_i$，合计只改 $O(H/L)$。对给定目标的绝对值，按位置选
$u_i\in[0,[\log(\log k_i/t_i)]_+]$，使 $\sum_i d_i u_i$ 与它相差 $o(1)$。约定 $k_i=1$ 时取零。$u_i=0$ 的位置不用任何类。其余位置令 $2M_i=\exp(t_i e^{u_i})\le k_i$，故所有 $m_i$ 都可以使用任意单位类集合。若 $m_i\le T_i$，该位置损失至多 $O(1/t_i)$，可以跳过。否则 $\log(\log m_i/t_i)=u_i+O(1/t_i)$。

选择正方向时，取 $T_i<p\le m_i$ 内与 $m_i$ 互素的全部素数为代表。按模 1 的 (F5)，不要求互素时第一项之和是 $d_i u_i+O(1/t_i)$。因模数被素数整除的概率至多 $O(1/p)$，要求互素所损失的期望至多 $O(\sum_{p>T_i}p^{-2})=O(1/T_i)$，取素数模数时只需删去它本身。入选类至多 $O(m_i/\log m_i)$，每个的强度 $O(1/\varphi(m_i))$。主项损失的期望为 $O((1+u_i)/\log M_i)=O(1/t_i)$，用到 $m_i/\varphi(m_i)$ 的均值有界及 $(1+u_i)e^{-u_i}\le1$。由 (J8) 得正方向。

选择负方向时改取其补集。所有单位类的分数合计为 $o(1)$，按上述未筛选和及删去 $p\mid m_i$ 的估计即得，合计误差仍为 $o(1)$。因此得到负方向。全程每个集合都在类数上限内。和 (C10) 一样，构造可用于满足 (G14) 的真实整数。

这个结论同时说明了两种误用的后果。忽略模数以前已经出现的素数，可能低估集中概率。忽略被排除的素数，也可能高估集中概率，甚至给出超过 1 的表达式。实际应用中无论有无额外假设，都可以直接使用[有限乘积 (C2)](SPARSE-ARITHMETIC-CUTOFF.md)。

## 7　有限计算

有理区间程序有两个独立入口。`visible_product` 输入各截点和按素数递增的非零概率行，精确计算 (C2) 的 $\Pi$。`class_scores` 输入模数、截点、各单位代表的强度及素数代表的权重，包围 (J8) 的分数。省略的素数权重为零。`extremes` 接受共用同一筛选的若干分数表，返回两端的包围区间和分别达到保守一侧的集合。若分数的区间重叠，不保证选出的集合是唯一最优者。

例子用 $X^3-2$ 及模数 101。单位类强度均为 $1/100$，因为 101 与导子 3 互素，且不分根型时总强度为 1。截点 7 只为核对分数，不能据此断言渐近公式已经精确。

```python
from fractions import Fraction as Q
from tools.sparse_profiles.peaks import odd_primes
from tools.sparse_profiles.residues import class_scores, extremes, visible_product

m = 101
rates = {a: Q(1, m-1) for a in range(1, m)}
weights = {p: sum(pow(x, 3, p) == 2 for x in range(p))
           for p in odd_primes(m-1) if p > 3}
low, high = extremes([class_scores(m, 7, rates, weights)], 6)
assert high.chosen == (31, 11, 43, 17, 23, 29)
assert high.upper-high.lower < Q(1, 10**28)
assert visible_product([5, 7], [(5, [Q(1, 5), Q(1, 5)]),
                                 (7, [Q(1, 7), Q(1, 7)])]) == Q(18, 35)
```

程序只接受整数和有理数。对数的包围先提出 2 的整次幂，将剩余输入 $u$ 放在 $[1,2)$，再取 $z=(u-1)/(u+1)$。用 $2\sum_{j\ge0}z^{2j+1}/(2j+1)$ 的部分和作下界，余项以首个遗漏项乘 $1/(1-z^2)$ 控制。两次对数之间取有向二进制舍入。对全部区间的下端点和上端点分别优化，各自给出真实极值的下界与上界。极小值取上端点的方案作见证，极大值取下端点的方案。这里包围的是有限公式的值，未给 (J8) 的 $o(1)$ 指定数值。

## 8　不同选择成本时的有限不等式

本节是 (J7) 中误差估计的一个可单独使用的推广。给定有限表，$\mu_a\ge0$，分数为 $\mu_a-w_a-z_a$。允许 $0\le x_a\le1$，总成本 $\sum x_a c_a\le k$。若 $t\ge0$，$p_a=w_a+t c_a\ge0$，$b_a\ge0$，$z_a^2\le4p_a b_a$，则

$$
\sum_a x_a(\mu_a-w_a-z_a)
                   \le \sum_a\mu_a+t k+\sum_a b_a.                    \tag{J9}
$$

若另选 $s\ge0$，$c_a,e_a\ge0$，$z_a^2\le 4s c_a e_a$，则对给定的可行方案有下界

$$
\sum_a x_a(\mu_a-w_a-z_a)
                  \ge \sum_a x_a(\mu_a-w_a)-s k-\sum_a e_a .
$$

逐点用 $|z_a|\le p_a+b_a$，再求和即得上界。把上界用于 $-z_a$、令 $\mu=w=0$，得第二式。第一式在 $t=0$、$w_a=\rho_{m,a}h$、$z_a=\nu_a$ 时直接给第 4 节的平方误差界。若 $p_a>0$，可取 $b_a=z_a^2/(4p_a)$。分母中的 4 不能普遍增大。当 $p_a=0,z_a=0$ 则取 $b_a=0$，允许忽略这些行。取 $c_a=1$，用 $t>0$ 时舍掉 $w_a\ge0$ 并优化 $tk+\sum z_a^2/(4t)$，也能恢复小集合的柯西界。

另给定实际分数 $s_a$。若可行的 $x$ 在 $s_a>t c_a$ 处取 1，在 $s_a<t c_a$ 处取 0，并满足 $t\sum x_a c_a=tk$，则它对任何可行的 $y$ 都有 $\sum x_a s_a\ge\sum y_a s_a$。只需先比较扣掉 $t c_a$ 的各项，再比较总成本。等费用时按第 5 节排序即能找到这样的阈值，允许并列。成本不同时这是证书，不保证可找到满足条件的整数组合。

Lean 文件分别核验逐点不等式、常数的最优性、预算上界、给定方案下界和排序最优性证书。形式化范围只到有限和。大筛、密度、最坏误差的平均渐近和应用仍是纸面证明。

## 9　有限素数段的独立检查

取 $b(p)=1$，$M<m\le2M$，$Y=M\lceil\log M\rceil\ge2M$。定义

$$
D^*_{m,k}(Y)=
      \max_{|A|\le k}\left|
       \sum_{m<p\le Y}\frac{\mathbf1_{p\bmod m\in A}-|A|/\varphi(m)}p
                    \right| .                                       \tag{J10}
$$

它只需有限个素数。按 (J1) 在 $Y$ 的估计及模 1 的 (F5)，
$\mathbb E_M|D_{m,k}(m)-D^*_{m,k}(Y)|\ll 1/\log M$，所以 (J2) 在 $x=m$ 时也可换成 (J10)。这个量便于复算。`harmonic_band(M,Y,k)` 逐个模数处理，`k=None` 表示不限制类数。

具体地将每个 $1/p$ 换成 $2^{-b}\lfloor 2^b/p\rfloor$，$b=80$ 为默认值。向上和向下的最大偏差都用有符号整数排序，保留未出现的单位类。无类数限制时两者相等，只需计算正部和。在任意一个 $A$ 中，各个 $1/p$ 的系数模至多 1。因此固定 $m$ 后取极大、再对 $m$ 求平均，误差至多为相应素数个数乘 $2^{-b}$ 的均值，加上每个模数除以 $\varphi(m)$ 后的一次向下取整误差 $2^{-b}$。小样本以有理数逐子集独立核验。这个区间证书只针对 (J10)。

## 10　推广到没有固定分裂域的素数权重

实际上 (J1)–(J3)、(J5)–(J6) 只需一项关于小模数的素数平均。固定 $0\le b(p)\le C$。假定存在 $\rho_{m,a},\beta_{m,a}$，对每个固定 $A,B>0$，一致于 $m\le(\log x)^A$ 的每个单位类，

$$
\sum_{\substack{p\le x\\p\equiv a\bmod m}}\frac{b(p)}p
      =\rho_{m,a}\log\log x+\beta_{m,a}
               +O_{A,B}((\log x)^{-B}).                               \tag{J11}
$$

记 $d=\rho_{1,1}$。和前文一样非单位类的强度取零。对固定模数取极限给出 $0\le\rho_{m,a}\le C/\varphi(m)$ 以及各次降模的相容性。此处**不要求** $m\rho_{m,a}$ 的非零值有统一正下界，也不要求某个零强度类里永远没有命中。以下证明只针对余项本身。把新权重实现为真实整数样本，仍需实际余数或[额外的数字规则](SPARSE-ARITHMETIC-CODING.md)。

### 10.1　大分母上的平方和

记 $\widehat\rho_l(b_0)=\sum_a\rho_{l,a}e(b_0a/l)$。对 $D<l\le 2D$，取 $P_D$ 为不超过 $2D$ 的全部正整数的最小公倍数。这只是一个证明工具。在模 $P_D$ 上用 Parseval，每个互异最简分数只出现一次。相容性给出

$$
\sum_{D<l\le 2D}\ \sum_{b_0\bmod l}^{*}|\widehat\rho_l(b_0)|^2
     \le P_D\sum_a \rho_{P_D,a}^2
     \le C d\,\frac{P_D}{\varphi(P_D)}
     \ll \log(2D).                                                    \tag{J12}
$$

星号表示分子和分母互素。最后一步只用 Mertens 乘积。这里不在巨大模数处使用小模数的一致性，先对每个固定的 $P_D$ 定义密度就够了。乘 $1/l$ 后在 $l>R$ 的二进段求和，得 $O(\log(2R)/R)$。这就替换了第 2 节中借助阿贝尔导子的估计。小分母上用 (J11)，故 (J1)、(J5)、(J6) 均保持。

### 10.2　用小素因子部分估计各类的强度

(J2) 的下界和 $B_0=M/k$ 的上界仍按第 4 节证明。困难是 $B_0=1+\lambda$ 且 $\lambda$ 足够大时的上界。此时 $Z=Z_*=M l/B_0$，$l=\log M$。写

$$
R=(1+\log l)^6,\qquad m_s=\prod_{p\le R}p^{v_p(m)},\qquad
    \rho^*_{m,a}=\rho_{m_s,a\bmod m_s}\frac{\varphi(m_s)}{\varphi(m)}
$$

只对单位类定义最后一式，非单位类取零。这正是把 $\rho_{m,a}$ 在各个模 $m_s$ 的单位类纤维中取平均。两条估计为

$$
\begin{aligned}
  \mathbb E_M\,m\sum_a|\rho_{m,a}-\rho^*_{m,a}|^2
       &\ll \log(2R)/R,\\
  \Pr_M(m_s>l)&\ll\log(2R)/\log l .                                   \tag{J13}
 \end{aligned}
$$

第一式中，平均是到“非单位类上为零，单位类上只依赖于模 $m_s$ 的代表”的空间的正交投影。将 $\rho_{m,a}$ 作模 $m$ 的 Fourier 反演，只保留最简分母不超过 $R$ 的项。这些分母都整除 $m_s$，故再将非单位类上的值改为零后已在该空间内。改零不会增加误差。由投影的最佳逼近性和 Parseval，左侧不超过

$$
\mathbb E_M\sum_{\substack{d'\mid m\\d'>R}}\,
                        \sum_{b_0\bmod d'}^{*}|\widehat\rho_{d'}(b_0)|^2.
$$

求平均并用 (J12) 即得。第二式只用
$\mathbb E_M\log m_s\ll\sum_{p\le R}\log p/(p-1)\ll\log(2R)$ 及 Markov 不等式。

### 10.3　按强度大小逐段扣掉主项

在 (J7) 的主项 $h\rho_{m,a}$ 中换成 $h\rho^*_{m,a}$，全部单位类上的绝对误差之和的均值由 (J13) 至多

$$
O\left(\frac{B_0}{l}\sqrt{\frac{\log(2R)}R}\right)=O(1/l).
$$

早期实际质量 $\mu_a$ 不动。把 $Z$ 之后的余项拆到 $Y=M l$，在 $Y$ 用 (J5) 得到 $\mathbb E_M\sum_a|r_{m,\{a\}}(Y)|\ll1/l$。对 $(Z,Y]$ 按 $N_j=2^j Z$ 分段，末段可短，只取 $N_j<Y$ 的 $j\ge0$。写 $u_j(a)$ 为该段内的实际质量减去该段的原强度主项。由 (J5) 在两端相减，或用第 2 节的单段估计，

$$
\mathbb E_M\,m\sum_a |u_j(a)|^2\ll B_0\,2^{-j}/l^2 .
$$

将早期扣款分份，取 $\tau_j=c_0 2^{-j/4}$，$c_0>0$ 固定使 $\sum_{j\ge0}\tau_j=1$。为了控制 $-r_{m,A}(x)$ 的上界，只需证明

$$
\sum_{N_j<Y}\mathbb E_M\sum_a
             [u_j(a)-\tau_j h\rho^*_{m,a}]_+\ll 1/l .                \tag{J14}
$$

这里 $h\gg B_0/l$，可统一换成这个下界，故仍可对 $x$ 取上确界。

* 若 $m\rho^*_{m,a}\ge 2^{-j/4}$，逐点用第 4 节的平方界。这部分的均值至多
  $O((l/B_0)2^{j/2}\cdot B_0 2^{-j}/l^2)=O(2^{-j/2}/l)$。
* 其余类只用实际质量作上界。当 $m_s\le l$，这些类正是若干完整的模 $m_s$ 的单位类纤维。它们的总强度按 (J13) 之前的定义至多 $2^{-j/4}$，也等于相应的模 $m_s$ 强度之和。因本段 $p>m$，没有非单位素数。可以对这些粗类用 (J11)，得到实际质量至多 $O(2^{-j/4}/l+l^{-3})$，取 $B=4$ 即可。
* 当 $m_s>l$，这一段只用全体素数的 $O(1/l)$。段数 $O(1+\log B_0)$，乘 (J13) 的例外比例后仍为 $O(1/l)$，因为 $B_0\le1+\log l$。

这样 (J14) 成立。由 $-r_{m,\{a\}}(x)=\mu_a-h\rho_{m,a}+\sum_j u_j(a)-r_{m,\{a\}}(Y)$ 得到第 4 节所需的同一上界。另一符号仍用补集。这就保留了三重对数次项，且常数不依赖最小的非零类强度。

### 10.4　超出有限类函数的一个例子

奇素数上取 $b(p)=2^{-v_2(p-1)}$。它有无穷多个取值，因为 $p\equiv1+2^j\bmod 2^{j+1}$ 有无穷多素数。写成

$$
b(p)=1-\sum_{j\ge1}2^{-j}\mathbf1_{p\equiv1\bmod 2^j}.
$$

与任意一个同余类求交后，每一项为空或仍为一个单位类。由 (F5) 对任意模数的单类界，误差乘 $2^{-j}$ 可加总。常数也一致有界，在固定 $x=3$ 处代回即可，故 (J11) 成立。这里
$d=1-\sum_{j\ge1}2^{-j}/\varphi(2^j)=1/3$。在模 $2^e$ 的单位类 1 上，$2^e\rho_{2^e,1}\to0$ 且每一项都为正。因而直接沿用第 4 节的非零强度下界会出错，(J12)–(J14) 允许使用同一个 (J3)，其主项和次项的系数都乘 $1/3$。这个例子也适用于将任意绝对可和的固定单类线性组合限制到非负、有界权重的情形，此时按新表重新计算 $d$。
