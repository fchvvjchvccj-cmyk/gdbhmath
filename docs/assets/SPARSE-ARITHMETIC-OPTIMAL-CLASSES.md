# 最坏余数集合的选取规则和常数项

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-s)　·　[双边大筛与稀疏算术](../contents/2027-01-01.md#area-5)

2027-01-01 · [余数集合的两阶界](SPARSE-ARITHMETIC-RESIDUES.md) · [极值的连续公式与反例](SPARSE-ARITHMETIC-CLASS-LAW.md)

研究一个可以自适应选择的算术问题。给出模数 $m$ 和起点 $x\ge m$，允许看过全部素数再挑至多 $k$ 个单位类。哪些类的 Mertens 余项之和绝对值最大？本篇给出一张只看短段素数的表。对平均模数，这张表在所有预算下的误差都是 $o(1/\log M)$。因此可以分辨[两阶界 (J3)](SPARSE-ARITHMETIC-RESIDUES.md)余下的有界项。下篇会看到该项含有一个由素数权重决定的条件熵差。

## 1　只需要小模数上的加权 Mertens 估计

固定素数权重 $0\le b(p)\le C$，假定对任何固定的 $A,N>0$，一致于 $m\le(\log z)^A$ 的单位类 $a$ 有

$$
r_{m,a}(z):=\sum_{\substack{p\le z\\p\equiv a\bmod m}}\frac{b(p)}p
        -\rho_{m,a}\log\log z-\beta_{m,a}
       \ll_{A,N}(\log z)^{-N}.                                      \tag{O1}
$$

用 $r_{m,A}$ 和 $\rho_{m,A}$ 表示在集合 $A$ 上相加，$d$ 为模 1 的密度。由固定模数取极限，$\sum_a\rho_{m,a}=d$，$0\le\rho_{m,a}\le C/\varphi(m)$，降模时密度相加。非单位类按零计。固定伽罗瓦域上的非负有界 Frobenius 类函数（允许改动有限个素数）由[式 (F5)](SPARSE-ARITHMETIC-FROBENIUS.md)满足条件。还可以用[第 10 节的无限取值例子](SPARSE-ARITHMETIC-RESIDUES.md)。

令 $\mathbb E_M$ 为在 $M<m\le2M$ 的整数上均匀平均。以下 $\lambda=\lambda(M)$ 是区间预先给定的参数，

$$
\ell=\log M,\quad \lambda\longrightarrow\infty,\quad
 \lambda\le\log\ell,\quad X_0=M\ell e^{-\lambda},\quad
 X_0\le x\le2X_0,\quad x\ge m,\quad P=\frac{M\ell}{\lambda}.
$$

上确界中 $x$ 遍历这个范围，$k$ 遍历所有非负整数。$\operatorname{Top}_k$ 表示取至多 $k$ 个最大的正数之和。取 $B=\lambda^{3/4}$，$Z=BP$，对每个 $x<p\le Z$ 算

$$
s_m(p)=\frac{\ell b(p)}p-\lambda\rho_{m,p\bmod m},\qquad
 A^*_{m,k}(x)=\{\ p\bmod m:\ p\text{ 入选前 }k\text{ 个正分}\ \}.
$$

并列任取，同一类出现多次时只保留一个类，不必补足。记 $S_{m,k}(x)=\operatorname{Top}_k(s_m(p):x<p\le Z)$，
$D_{m,k}(x)=\max_{|A|\le k}|r_{m,A}(x)|$。

**定理。** 同一张表同时给出极值和一个达到相同精度的见证，

$$
\boxed{\quad
 \mathbb E_M\sup_{k,x}\left(
     |\ell D_{m,k}(x)-S_{m,k}(x)|
        +|\ell r_{m,A^*_{m,k}(x)}(x)+S_{m,k}(x)|
                          \right)
       \ll \frac{\log(2\lambda)}{\lambda^{1/4}} .\quad}               \tag{O2}
$$

对于固定域的有限类函数可取 $B=\lambda^{2/3}$ 并把右侧改成 $O(\lambda^{-1/3})$。此时所有正分来自 $p\le C_1P$，$C_1$ 仅依赖于固定数据。相应常数允许依赖 (O1)，并不有效。这里控制绝对差。若 $k$ 很小，极值可能比所列误差还小。

## 2　并类时丢掉多少信息

先看一条有限不等式。每个物件有质量 $w_i\ge0$，所属类为 $g_i$，每个类收费 $v_a\ge0$。记

$$
L=\operatorname{Top}_k(w_i-v_{g_i}:i),\qquad
 U=\operatorname{Top}_k\left(\sum_{g_i=a} w_i-v_a:a\right).
$$

若 $A_L$ 是实现 $L$ 的物件所属类的集合，则

$$
L\le\sum_{a\in A_L}\left(\sum_{g_i=a}w_i-v_a\right)
       \le U\le L+\sum_{\substack{i<j\\g_i=g_j}}\min(w_i,w_j).       \tag{O3}
$$

第一次合并只会多收质量、少付费。反向在每个非空入选类只取质量最大的一个，余下每个物件与该最大者配对即可。若把末项换成重复收费总额，$k=1$、同一类有两个质量 1 的物件、收费为零就会失败。

应用时 $w_p=\ell b(p)/p$。对 $M<p<q\le Z$ 且 $m\mid q-p$，每对至多贡献 $C\ell/q$。以下两界稍后都会用到，

$$
\begin{aligned}
 \mathbb E_M\#\{M<p<q\le N:m\mid q-p\}
       &\ll N^2/(M\ell^2),\qquad M\le N\le Z,\\
 \mathbb E_M\sum_{\substack{M<p<q\le Z\\m\mid q-p}}\ell/q
       &\ll B/\lambda .                                             \tag{O4}
 \end{aligned}
$$

第一式固定 $p$ 及 $1\le j\le N/M$，令 $q=p+jm$。素数 $q$ 处于 $(p+jM,p+2jM]$ 且模 $j$ 同余于 $p$，$j\le\ell$，$p>j$。对普通素数在两端使用 (O1)，主项乘 $p+2jM$ 后为 $O(jM/(\varphi(j)\ell))$，误差为 $O(N\ell^{-5})$，被同一上界吸收。这也可由 Brun–Titchmarsh 定理得到。再用 $\pi(N)\ll N/\ell$ 和 $\sum_{j\le u}j/\varphi(j)\ll u$ 即得。第二式按 $q$ 的二进段相加。此法对所有起点和预算只付一次误差。

下文反复用 $v_m=M/\varphi(m)$ 的各固定阶正矩有界。对 $a>0$ 展开 $\prod_{p\mid m}(1+((1-1/p)^{-a}-1))$，每个平方自由因子的整除概率为 $O(1/s)$，所得 Euler 乘积由 $\sum_p O_a(p^{-2})$ 控制。

## 3　尾部只能在扣掉一小部分费用以后估计

写 $h=\log(\log Z/\log x)$，$\nu_a=r_{m,a}(Z)$。由定义，

$$
-\ell r_{m,a}(x)=\sum_{\substack{x<p\le Z\\p\equiv a\bmod m}}w_p
                      -\ell h\rho_{m,a}-\ell\nu_a,
 \qquad \ell h=\lambda+O(\log(2\lambda)).                            \tag{O5}
$$

最后一步用 $\log(Z/x)=\lambda-\log\lambda+\log B+O(1)$ 和
$\log x,\log Z=\ell+O(\log\ell)$。特别地 $\ell h\ge\lambda/2$。设 $0<\epsilon\le1/4$。目标是让

$$
E_m=\sum_a [\,\ell|\nu_a|-\epsilon\lambda\rho_{m,a}/2\,]_+
$$

的均值趋零。我们将证明，一般权重取 $\epsilon=B^{-1/3}$，固定有限类函数取 $\epsilon=B^{-1/2}$ 时，

$$
\mathbb E_M E_m\ll\epsilon.                                         \tag{O6}
$$

结论也适用于先固定足够大的 $B$ 再令 $\lambda$ 增长，只需 $B\le\lambda^{3/4}$。

[余数篇 (J5)](SPARSE-ARITHMETIC-RESIDUES.md) 对 $t\ge2M$ 给出

$$
\mathbb E_M\,m\sum_a|r_{m,a}(t)|^2\ll_N
              (\log t)^{-N}+M/(t\log t).                             \tag{O7}
$$

固定有限类函数时，$\rho_{m,a}=0$ 的行在 $Z$ 以后没有正权重，故 $\nu_a=0$。其余行 $m\rho_{m,a}$ 有统一正下界，由 $[u-v]_+\le u^2/(4v)$ 和 (O7) 得 $\mathbb E_M E_m\ll1/(\epsilon B)$。

一般权重允许强度任意小。令 $R=(1+\log\ell)^6$，$m_0=\gcd(m,\operatorname{lcm}(1,\ldots,\lfloor R\rfloor))$。将 $\rho$ 在单位类中照 $a\bmod m_0$ 分组取平均，
$\rho^*_{m,a}=\varphi(m_0)\rho_{m_0,a\bmod m_0}/\varphi(m)$。仍有

$$
\mathbb E_M\,m\sum_a|\rho_{m,a}-\rho^*_{m,a}|^2\ll\log(2R)/R,\qquad
 \Pr_M(m_0>\ell)\ll\log(2R)/\log\ell.                               \tag{O8}
$$

第一式对任意 $R\ge2$ 成立。理由和[式 (J12)–(J13)](SPARSE-ARITHMETIC-RESIDUES.md)相同。所有整除 $m$、不超过 $R$ 的 Fourier 分母仍整除 $m_0$，且 $m_0$ 整除 $m$ 的 $R$ 光滑部分。由柯西不等式，在 $E_m$ 的扣费中以 $\rho^*$ 替换 $\rho$ 的平均代价为 $O(\epsilon\lambda\sqrt{\log(2R)/R})$。

设 $Y=BM\ell$。由 (O7)，$\mathbb E_M\ell\sum_a|r_{m,a}(Y)|\ll B^{-1/2}$。将 $(Z,Y]$ 划成以 $2^jZ$ 为左端的连续二进段，末段可短。记 $u_j(a)$ 为段内实际的 $b(p)/p$ 之和减去原密度主项。用 (O7) 在两端相减得

$$
\mathbb E_M\,m\sum_a\ell^2|u_j(a)|^2
             \ll\lambda\,2^{-j}/B.
$$

分给第 $j$ 段的扣费为 $\epsilon\lambda\rho^*_{m,a}\gamma_j/2$，
$\gamma_j=c_0 2^{-j/4}$，$c_0$ 使 $\sum_{j\ge0}\gamma_j=1$。在每段用三角不等式后分类估计。

* 在 $m\rho^*_{m,a}\ge \epsilon 2^{-j/4}$ 的行，以平方界估计 $\ell|u_j(a)|$ 超出扣费的正部，合计期望为 $O(2^{-j/2}/(B\epsilon^2))$。
* 其余行的总密度至多 $\epsilon 2^{-j/4}$。它们是完整的模 $m_0$ 的单位类纤维，且所有素数都大于 $m$。当 $m_0\le\ell$，对每个粗类用 (O1) 的两端，$\ell$ 乘以实际质量与原主项之和至多 $O(\epsilon 2^{-j/4}+\ell^{-2})$，这里取 $N=4$。
* $m_0>\ell$ 时用全体素数给出每段 $O(1)$ 的界。段数 $O(\log(2\lambda))$，乘 (O8) 的概率为 $O(\log^2(2\lambda)/\lambda)$，用到 $\lambda\le\log\ell$。

这些界之和为 $O(\epsilon)$，证明了 (O6)。只对尾部直接用柯西不等式会得到 $O(\sqrt{\lambda/B})$，不能和 (O4) 同时趋零。

## 4　统一控制收费变化、见证和另一符号

记 $t_\pm=\ell h\pm\epsilon\lambda/2$。对任意 $A$，(O5) 右侧在 $A$ 上的和，介于按 $t_+\rho$ 收费的并类分数减 $E_m$ 和按 $t_-\rho$ 收费的并类分数加 $E_m$ 之间。$t_\pm$ 都在 $[\lambda/2,2\lambda]$ 内（参数充分大）。

改变单素数的收费系数时，只须计满足 $w_p\ge\lambda\rho_{m,p}/2$ 的素数。它们满足

$$
\lambda\sum_p\rho_{m,p}
           \ll v_m+1+\log B .                                       \tag{O9}
$$

这里 $\rho_{m,p}$ 表示对应单位类的强度。$p\le P$ 用素数个数 $O(M/\lambda)$。$P<p\le BP$ 用 $2w_p$ 控制 $\lambda\rho_{m,p}$，再用全体素数的调和和。有限类函数情形，正权重且正分的候选满足 $p\le C_1 P$，故可去掉 $\log B$。零密度、零分行不产生代价。

令 $N_{m,k}=\ell\max_{|A|\le k}(-r_{m,A}(x))$。上界先按 $t_-$ 收费对 (O3) 取上界，再用 (O9) 改到系数 $\lambda$。下界直接对 $A^*$ 按 $t_+$ 收费，每个入选类只收费一次。于是

$$
S_{m,k}(x)-\Delta_m
      \le -\ell r_{m,A^*}(x)\le N_{m,k}
      \le S_{m,k}(x)+\Delta_m ,
$$

其中 $\Delta_m$ 可取为 $E_m$ 加 (O4) 第二行平均号内部的量乘 $C$，再加
$O((\epsilon+\log(2\lambda)/\lambda)(v_m+1+\log B))$。该量可独立于 $k,x$。其均值已满足 (O2) 的右侧。固定域时最后一项按前段改进。

最后确认正余项不会给出更大的绝对值，记 $U_{m,k}=\ell\max_{|A|\le k} r_{m,A}(x)$。由于 $x\ge m$，所有单位类的总余项正是模 1 的余项。两者在 $x$ 以后有相同的增量，且都趋零。故 $U_{m,k}\le N_{m,\infty}+O(\ell^{-2})$。若 $d=0$，所有 $\rho$ 为零，各类余项都非正，此步已完。以下 $d>0$。

1. 若 $k\ge C_2BM/\lambda$，其中 $C_2$ 为足够大的常数，则所有短段素数均可选，$S_{m,k}=S_{m,\infty}$。用无预算的上界即可。
2. 若 $k\le C_3 M/\lambda^2$，由 (O5) 及 $w_p\ge0$ 得 $U_{m,k}\ll C_3 v_m/\lambda+E_m$。
3. 其余预算下，取 $C_3$ 足够大使 $(x,P/\lambda]$ 中全部素数个数不超过 $C_3 M/\lambda^2$。将这些单个分数相加，即使包含负分也给出 $S_{m,k}$ 的下界。模 1 的 (O1) 给出

$$
S_{m,k}\ge d(\lambda-2\log\lambda)-O(1+v_m/\lambda).
$$

   另一方面 $U_{m,k}\ll B v_m+E_m$。因 $B\le\lambda^{3/4}$，超出 $S_{m,k}$ 的部分至多 $E_m+[C_4 B v_m-d\lambda/2]_+$，后者的第二项均值为 $O(\lambda^{-1})$。例如用 $v_m$ 的八阶矩和 $[u-a]_+\le u^8/a^7$。

上述分段的界都不依赖段内的 $k,x$。这就证明了 (O2)。

## 5　可直接传递的两项性质

* 对每个给定的 $m$，表中正分递减排列后的前缀和是关于 $k$ 的离散凹函数。由 (O2)，$\ell D_{m,k}$ 整条曲线在平均一致范数下距这条凹曲线趋零。原极值的绝对值和双向选取并没有直接保证凹性。
* 若想先固定 $B$ 再令 $M$ 趋于无穷，以上证明给出 (O2) 左侧的上极限 $\ll (1+\log B)B^{-1/3}$，有限类函数时 $\ll B^{-1/2}$。以下[连续公式](SPARSE-ARITHMETIC-CLASS-LAW.md)在弱收敛没有速度时使用此点。

以上平均均对区间中的整数模数。仅取素数模数、强制单个模数或在看到模数后再任取不同的 $\lambda$，均没有从本篇的平均号自动得到结论。
