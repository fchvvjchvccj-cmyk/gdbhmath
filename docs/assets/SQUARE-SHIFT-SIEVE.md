# 平方位移会解开多少个原来的合数补数

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-s)　·　[27　平方位移与新分拆](../INDEX.md#t27)

2026-12-15 · [数学资产库](../MATH-ASSETS.md) · [能量与分支](SQUARE-SHIFT-ENERGY.md) · [文献与局部增量](GOLDBACH-ENERGY-INPUTS.md) · [合数因子覆盖](FACTOR-COVER-COST.md)

**结论。** 对每个充分大的偶数 $N$，可以在同一批旧补数上研究新分拆。若 $N$ 没有分拆，几乎所有局部许可的平方位移都会把大量旧合数补数变成素数，即使只看旧补数为两个或三个大素数之积的行。本篇给出基于经典无条件定理的纸面证明，不用 Droll、Wang 或零点猜想。未作 Lean 核验，不作优先权主张。[合数偏差第 7 节](SQUARE-SHIFT-STABILITY.md)也得到二、三因子的结论，但用的筛限更高，不能认为筛出的是同一批行。

## 1. 定理与限制

记 $L=\log N$，$I=(N/4,N/2]$，$J_N=\{j\ge1:N/2\le 2j^2\le N\}$，$h=2j^2$，$m=N+h$。计有序素数对，允许相等。在每一行取第一项 $p\in I$，旧补数为 $x=N-p$，新补数为 $x+h=m-p$。

**定理。** 存在绝对常数 $c>0$。对每个固定 $A>0$ 和每个充分大的偶数 $N$，除去 $O_A(\sqrt N/L^A)$ 个 $j\in J_N$，同时有以下结论。

1. 至少 $cN/L^2$ 个素数 $p\in I$ 使 $m-p$ 为素数。
2. 若 $3\mid Nhm$，至少 $cN/L^3$ 个这样的 $p$ 还满足旧补数 $x$ 平方自由，所有素因子均 $\ge N^{1/7}$，且 $1\le\Omega(x)\le3$。这里 $\Omega$ 计重数。
3. 若再有 $r(N)\le N/L^4$，第 2 项可取至少 $(c/2)N/L^3$ 行使 $x$ 恰有两个或三个不同素因子，且 $(x,h)=1$。当 $r(N)=0$，第 2 项的全部行均满足此结论。

$3\mid Nhm$ 精确排除 $0,N,m$ 遍历模 3 的三类。若遍历，三个数 $p,N-p,m-p$ 至少一个被 3 整除，第 2 项根本无解。若不遍历，则每个素数模下都有可用类，模 2 用偶性，模 $\ell\ge5$ 至多禁三类。特别地，$3\mid j$ 总是许可。第 1 项没有这个限制。第 3 项只需扣去至多 $r(N)$ 行，再用 $x+h>x>1$ 为素数。所有结论对 $N$ 一致，例外下标可以依赖 $N$。

**不能推出的事。** $N^{0.07}=o(\sqrt N/L^A)$ 对每个固定 $A$ 都成立。上面的余集完全装得下这种规模的异常。结论否定了大比例的零表示传播，也给出了必须更换行或更换因子的真实分拆；它没有判定任一预先指定的 $j$。本文只用 $p\in I$ 做下界，不能用这个区间内无解判定 $r(m)=0$。

## 2. 低能量抽样允许替换一个素数权

写 $e(t)=\exp(2\pi i t)$，$\widehat f(\alpha)=\sum_n f(n)e(n\alpha)$，积分在 $\mathbb R/\mathbb Z$ 上取概率测度。令 $g(n)=(\log n)\mathbf1_{\mathbb P}(n)$，仅在 $1\le n\le 2N$ 使用，支撑外为零。对 $Q=\lfloor L^B\rfloor$ 定义

$$
g_Q(n)=\mathbf1_{[1,2N]}(n)\sum_{q\le Q}\frac{\mu(q)c_q(n)}{\varphi(q)},
\qquad c_q(n)=\sum_{a\bmod q,\ (a,q)=1}e(an/q).
$$

**替换引理。** 设 $f$ 支撑于 $I$，$\sum |f(p)|^2\ll NL^5$。给定 $U>0$，取仅依赖 $U$ 的充分大固定 $B$，则

$$
\sum_{j\in J_N}|(f*(g-g_Q))(N+2j^2)|\ll_U N^{3/2}L^{-U}. \tag{1}
$$

星号是整数加法卷积。$f$ 可带符号，必须对整批 $j$ 相同。

**证明。** 给定固定 $V>0$，增大 $B$ 可使

$$
\|\widehat g-\widehat {g_Q}\|_\infty\ll_V NL^{-V},
\qquad \|\widehat g-\widehat {g_Q}\|_2^2\ll NL^2. \tag{2}
$$

为核对第一式，取 $M=2N$，$V_M(\beta)=\sum_{1\le t\le M}e(t\beta)$。按既约分数 $a/q$ 展开右模型的傅里叶变换，得到 $\mu(q)V_M(\alpha-a/q)/\varphi(q)$ 之和。各中心间隔至少 $Q^{-2}$，除最近一项，其余合计 $O(Q^4)$。在 $\|\alpha-a/q\|\le 2Q/(qM)$、$q\le Q$ 时，[Siegel–Walfisz 及分部求和](https://arxiv.org/pdf/2607.27282v2#page=13)给出同一主项和任意固定对数幂节省。具体可先对长度 $t\le M$ 的各可逆类求和，$t<\sqrt M$ 用平凡界，其余用模数 $\le(\log t)^{B+1}$ 的定理，再付出 $O(Q)$ 个类及 $O(1+M|\beta|)$ 的分部求和因子。高次素数幂和整除模数的素数贡献均可吸收。

在其余弧，模型的最近项至多 $O(M q/(Q\varphi(q)))\ll M/\sqrt Q$。由 Dirichlet 逼近取分母 $\le\lfloor M/Q\rfloor$，于是既约分母必大于 $Q$。[Vinogradov–Vaughan 界，命题 4.1](https://arxiv.org/pdf/2607.27282v2#page=16)给出 $O((M/\sqrt Q+M^{4/5})\log^4 M)$。第二式用 Parseval，模型平方和的对角至多 $M\sum_{q\le Q}1/\varphi(q)\ll M\log(2Q)$，非对角至多 $O(Q^6)$，固定 $B$ 时可吸收。这里及下文可用 $n/\varphi(n)=\sum_{d\mid n}\mu^2(d)/\varphi(d)$ 和 $\sum_d1/(d\varphi(d))<\infty$。

取 $|u_j|\le1$ 使各项乘 $u_j$ 后成为其绝对值，置 $T(\alpha)=\sum_{j\in J_N}u_j e(-(N+2j^2)\alpha)$。则

$$
\|T\|_4^4\le\sum_{s\le N}r_2(s)^2\ll N L^3,
$$

其中 $r_2$ 计整数平方和，$r_2(s)\le4\tau(s)$ 对 $s>0$ 成立。[能量篇](SQUARE-SHIFT-ENERGY.md)给出因子分解证明。又 $\tau^2\le d_4$ 逐素数幂成立，枚举前三个因子得到 $\sum_{s\le N}d_4(s)\le N(1+L)^3$。写 $G=\widehat g-\widehat{g_Q}$，反演和 Hölder 给出

$$
\int|\widehat f\,G T|
\le\|\widehat f\|_2\|G\|_\infty^{1/2}\|G\|_2^{1/2}\|T\|_4
\ll N^{3/2}L^{15/4-V/2}.
$$

这就证明了 (1)。这里取范数前已经把每个实际目标的符号选好。若只给一个目标，$\|T\|_4=1$，上述右端仍有 $N^{5/4}$ 的幂次，不能控制一次分拆。

## 3. 同一份筛权的模型主项

令 $D=N^{49/100}$。对平方自由的 $d\le D$ 取任意实权 $|a_d|\le1$，对其余 $d$ 取零。写

$$
f(p)=\mathbf1_I(p)g(p)\sum_{d\mid N-p}a_d .
$$

由第 2 节的除数平方和估计确有 $\|f\|_2^2\ll NL^5$。定义

$$
\mathfrak S(m)=\prod_{\ell\ {\rm prime}}\left(1+\frac{c_\ell(m)}{(\ell-1)^2}\right),
\quad
\nu_\ell(m)=|\{0,m\}\bmod\ell|,\qquad
b_h(\ell)=\begin{cases}
0 & \ell\mid Nh,\\
1/(\ell-\nu_\ell(m)) & \ell\nmid Nh .
\end{cases}
$$

在平方自由数上乘法延拓 $b_h$，含 $b_h(1)=1$。因 $m$ 偶，$\mathfrak S(m)\gg1$。对任意固定 $U>0$，充分大的固定 $B$ 给出

$$
\sum_{j\in J_N}\left|(f*g_Q)(m)-
\frac N4\,\mathfrak S(m)\sum_{d\le D}a_db_h(d)\right|
\ll_U N^{3/2}L^{-U}. \tag{3}
$$

**先用素数分布。** $p\in I$ 时 $1\le m-p\le 2N$。展开 $d,q$，因 $p>D,Q$，只需 $(d,N)=1$。对 $d\mid N-p$，在模 $[d,q]=\operatorname{lcm}(d,q)$ 的可逆类中分组，对 $p$ 的对数权用 [Bombieri–Vinogradov 定理，Ford 定理 3.4](https://ford126.web.illinois.edu/sieve2023.pdf#page=35)和分部求和。每项至多有 $q$ 个类，$|c_q|/\varphi(q)\le1$，给定 $q$ 与 $[d,q]$ 有至多 $\tau(q)$ 个可能的 $d$。模数 $\le DQ<N^{0.495}$，总损失 $\le Q^3$ 倍的模数误差和，可先固定 $B$ 再取足够大的误差指数。每个 $m$ 的误差为 $O_U(NL^{-U})$。

主项为 $N/4$ 乘

$$
\sum_{(d,N)=1}\frac{a_d}{\varphi(d)}
\sum_{q\le Q}\mu^2(q)\prod_{\ell\mid q}u_\ell(d),
\quad
u_\ell(d)=
\begin{cases}
-c_\ell(h)/(\ell-1)&\ell\mid d,\\
c_\ell(m)/(\ell-1)^2&\ell\nmid d.
\end{cases} \tag{4}
$$

确实，第一种情形 $p\equiv N$，第二种情形对所有非零类求平均，用 $\sum_{a\ne0\bmod\ell} c_\ell(m-a)=-c_\ell(m)$。中国剩余定理给出各素数的乘积。

**延长 $q$ 和时必须平均。** 对每个固定 $d,m,h>0$ 欧拉积绝对收敛。把 $q$ 延至无穷，若 $\ell\mid d$ 且 $\ell\mid h$，该项消失。若 $\ell\mid d$ 且 $\ell\nmid h$，把 $1/\varphi(d)$ 的局部因子并入，再除以 $\mathfrak S(m)$ 的局部因子，恰得 $1/(\ell-\nu_\ell(m))$。这给出 (3) 中的主项。

以下给出一致的尾和处理。对 $q>Q$ 付出 $Q^{-1/4}q^{1/4}$，取绝对值，放宽 $d$ 到素因子不超过 $D$ 的全部平方自由数。局部上界为

$$
1+\frac1{\ell-1}+\ell^{1/4}
\frac{|c_\ell(m)|+|c_\ell(h)|}{(\ell-1)^2}
\quad(\ell\le D),
$$

对 $\ell>D$ 去掉第二项和分子中的 $|c_\ell(h)|$。用 $c_\ell(v)=\ell\mathbf1_{\ell\mid v}-1$ 和 Mertens 乘积界，故 (4) 的总尾至多

$$
\ll Q^{-1/4} L \prod_{\ell\mid mh}(1+C\ell^{-3/4}). \tag{5}
$$

最后的乘积在 $J_N$ 上有有界平均。将其展开为平方自由 $d\mid mh$ 的和。对 $d\le\sqrt N$，多项式 $2j^2(N+2j^2)$ 在每个奇素数模下至多有三根，模 2 也满足这个上限，故命中者至多 $3^{\omega(d)}(|J_N|/d+1)$。总贡献 $\ll\sqrt N\sum_d(3C)^{\omega(d)}d^{-7/4}\ll\sqrt N$。对 $d>\sqrt N$，逐个 $j$ 以 $N^{-3/8}(1+C)^{\omega(mh)}=N^{-3/8+o(1)}$ 控制。这里 $\omega$ 计不同素因子，$0<mh\le2N^2$，界一致。增大 $B$ 即得 (3)。若取 $h=0$，这一步不成立，因而不能把它套回反例中心。

## 4. 把旧补数压到三个素因子以内

令 $z=N^{1/7},\ y=N^{1/3}$，$P(z)=\prod_{\ell<z}\ell$，素数用 $\ell$ 表示。对 $3\mid Nhm$，有 $0\le b_h(\ell)<1$。除 2、3 外，$b_h(\ell)\le1/(\ell-2)$。故一致地有

$$
V_h(z)=\prod_{\ell<z}(1-b_h(\ell))\gg 1/L,
\quad
\prod_{w\le\ell<v}(1-b_h(\ell))^{-1}
\le \frac{\log v}{\log w}\left(1+\frac{C}{\log w}\right)\quad(2\le w<v).
$$

第二式由 Mertens 乘积公式和与 $(1-1/\ell)^{-1}$ 的比为至多 $1+O(1/\ell^2)$ 得到，小素数用增大常数处理。对 $b_h(\ell)=0$ 的素数，主项可直接略过。模 3 若有 $b_h(3)>0$，则 $3\mid m$，故此值为 $1/2$。

用 [Kumchev 讲义 §5.7.2，式 (5.108)–(5.113)](https://tigerweb.towson.edu/akumchev/distributionofprimesnotes.pdf#page=107) 的 Rosser–Iwaniec 线性筛权 $\lambda^\pm_E(d)$，级别 $E$，约数限于 $P(z)$。上、下权的约数和分别夹住互素指示函数，系数绝对值至多 1。关键是它们由级别和约数本身确定，**不依赖** $b_h$。在同一个 $x=N-p$ 上取

$$
W(x)=
\sum_{d\mid(x,P(z))}\lambda^-_D(d)
-
\sum_{\substack{z\le\ell<y\\\ell\mid x}}
\left(1-\frac{\log\ell}{\log y}\right)
\sum_{d\mid(x,P(z))}\lambda^+_{D/\ell}(d). \tag{6}
$$

这是 $\sum_{d\mid x}a_d$ 的形式。第二项的乘积下标有唯一一个 $\ge z$ 的素因子，故不重叠，仍有 $|a_d|\le1$，且支撑在 $d\le D$ 的平方自由数上。若 $x$ 有小于 $z$ 的素因子，则 $W(x)\le0$。否则 $W(x)\le1$。若此时 $x$ 平方自由且 $\Omega(x)\ge4$，则

$$
\sum_{z\le\ell<y,\ \ell\mid x}(1-\log\ell/\log y)
\ge\Omega(x)-\log x/\log y\ge1,
$$

所以 $W(x)\le0$。平方不自由但可能为正的行至多 $\sum_{z\le\ell\le\sqrt N}(N/\ell^2+1)\ll N/z+\sqrt N$。

**主项下界。** 写 $s=\log D/\log z=3.43$，$t_\ell=\log\ell/L$。对 (6) 的第一项用下筛，对负项用上筛，得

$$
\frac{\sum_d a_db_h(d)}{V_h(z)}
\ge f_{\rm lin}(s)-
\sum_{z\le\ell<y}(1-3t_\ell)b_h(\ell)F_{\rm lin}(s-7t_\ell)+o(1).
$$

误差一致，因为所有筛参数在固定紧区间内且该素数段的 $b_h$ 总和有界。这里 $2<s<4$，$1<s-7/3\le s-7t_\ell\le s-1<3$，故 $f_{\rm lin}(s)=2e^\gamma\log(s-1)/s$，$F_{\rm lin}(v)=2e^\gamma/v$。由于 $3s>7$，有 $(1-3t)/(s-7t)\le1/s$。又

$$
\sum_{z\le\ell<y} b_h(\ell)
\le\sum_{z\le\ell<y}\frac1{\ell-2}
=\log(7/3)+o(1).
$$

因此上面右侧至少为

$$
\frac{2e^\gamma}{s}\log\!\left(\frac{729}{700}\right)+o(1)>0
$$

（$s-1=243/100$）。这给出 $\sum_d a_db_h(d)\gg 1/L$ 的一致下界。负项的上筛不能换成下筛。

**收尾。** 在 (1)、(3) 取 $U>A+3$，合并后只有 $O_A(\sqrt N/L^A)$ 个下标的单点误差可超过 $N/L^2$。对其他许可下标，$(f*g)(m)\gg N/L$。删去可能为正的平方因子行至多损失 $O((N/z+\sqrt N)\log^2(2N))=o(N/L)$。每条剩余正贡献至多 $\log^2(2N)$，故第 2 项得证。改取 $a_1=1$、其余皆零，(3) 主项为 $(N/4)\mathfrak S(m)$，不受模 3 的三类限制，得到第 1 项。把两份例外并起来仍有要求的界。证毕。

## 5. 哪些步骤能检验新的传播主张

- 固定旧行、保留同一个因子的规则要求 $\ell\mid h$。对奇素数，这等价于 $\ell\mid j$。若要求同时保留一组奇素因子，令其无重复乘积为 $D_0$，许可下标至多 $|J_N|/D_0+1$ 个。第 1 节第 3 项中即使任取旧因子也不能保留。
- 要让一个**新**素数 $\ell$ 禁掉这一行，需 $j^2\equiv(p-N)/2\bmod\ell$。根数为 $1+\left(\frac{(p-N)/2}{\ell}\right)$，含右侧为零的情况。每行有自己的同余条件。取 $p$ 也可变时，除上面的模 3 冲突外，任何有限批小素数均可由中国剩余定理同时避开。避开者的整数代表可能超过窗口，且两个端点都未验素。仅有局部许可不能证明分拆。
- 把 $r(N)=0$ 换成某个素数子集无分拆时，不能把 $x$ 判成合数，也不能在 (2) 中直接替换 $g$。本证明使用全体素数的等差数列分布、指数和与完整分拆的扣除。即使这三点都成立，稀疏的坏列仍可逃过 (1)。
- 固定任意 $B_0$，可在 $3\mid j$ 且 $v_2(j)=v\le B_0\log_2\log N$ 的每一层同时使用结论，因为各层有 $\gg\sqrt N/L^{B_0}$ 个下标。不能由此推到 $v$ 为正比例 $\log N$ 的层，更不能从一层好列很多推出该层一定有坏列。
- 若试图把第 2 项改为 $\Omega(x)=1$，每个正行已是 $N$ 的分拆。这会直接要求中心有大量表示。第 4 节筛权特意保留半素数和三素数乘积。两种合数尚未被排除。

[能量篇](SQUARE-SHIFT-ENERGY.md)考察另一端的问题，即少数确实坏的列如何组成高阶和碰撞很少的集合。
