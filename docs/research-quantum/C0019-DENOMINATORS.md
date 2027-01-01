# C0019　逐目标算出同分母各项相消后还剩多少

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[C0019 专题](../contents/research-quantum.md#file-c0019)　·　[哥德巴赫问题与筛法奇偶性](../contents/2027-01-01.md#area-1)

2027-01-01 第二轮 · [Jacobi 矩阵](C0019-JACOBI.md)

[前轮 §8–9](C0019-JACOBI.md)在真表上发现，分组后的实部正负两边都很大。本文把产生这些下界的一整批频率取出，**算出在指定目标处相减后的净值**。两步须分开。先把同一分母的所有既约分子相加，随后对分母的误差取绝对值。不能先对分子取绝对值。

以下是纸面证明。用 H 表示[项目中的 Dirichlet GRH 输入](C0019-LEAN.md)。近平方根范围依赖 H。固定对数幂的版本无条件。全程保留真素数、第五根筛限和每个偶数。本文没有证明剩余频率也有小的带号和。

## 1　定理及所取频率

记 $N$ 为大偶数，$L=\log N$，$I=(N/3,2N/3)$，$P$ 为 $I$ 中素数的指示，$B$ 为 $I$ 中最小素因子超过 $N^{1/5}$ 且恰好有 $j$ 个素因子的指示，$1\le j\le4$，计重数。写

$$
\widehat X(\alpha)=\sum_n X(n)\mathrm e(\alpha n),\qquad
 V(\beta)=\sum_{t\in I\cap\mathbb Z}\frac{\mathrm e(\beta t)}{\log t},\qquad
 M_B=\sum_{n\in I}\frac{B(n)}{\log(N-n)}.
$$

取任意整数 $N/3<m\le 2N$。$w$ 为固定实偶光滑函数，值在 $[0,1]$，在 $[-1/2,1/2]$ 为 1，在 $[-1,1]$ 外为零。令 $K=L^b$。对每个正整数 $d$ 定义

$$
T_d(m)=\frac1m\sum_{a\bmod d}^{*}\sum_{k\in\mathbb Z}
 w\left(\frac{k-ma/d}{K}\right)
 \widehat P(k/m)\widehat B(k/m)\mathrm e(-Nk/m).                     \tag{1}
$$

星号表示既约，$d=1$ 取 $a=0$。求和不依赖分子代表元。写 $c_d(t)=\sum_{a\bmod d}^*\mathrm e(at/d)$。

**同分母求和定理。** 在 H 下，对任意固定 $A>0$，可先取充分大的固定 $b$，再取充分大的固定 $C$，置 $D_*=\sqrt N/L^C$。一致于上述 $m$，

$$
\boxed{\displaystyle
 \sum_{d\le D_*}\left|T_d(m)
      -M_B\frac{\mu^2(d)c_d(N)}{\varphi(d)^2}\right|
       \ll_A N L^{-A}.}                                               \tag{2}
$$

无条件时可改取任意预先给定的 $D_*=L^J$，$J>0$，仍可任取 $A$。$w$ 取定后，常数可依赖它。不同既约分数的支撑不相交，因为 $2K D_*^2<m$。故 (2) 允许事后保留任意分母集合及逐分母任意模至多 1 的权。

这是**实际抽样乘积**的定理，不要求 $B$ 改用连续近似。$M_B$ 仍用真实的粗数计数。由[单列质量](C0019-COMPOSITE.md)，$M_B=(b_j(5)+o(1))N/(3L^2)$。若要保留任意对数精度，应保留 $M_B$ 本身。

## 2　先只替换素数一列

在 (1) 中记 $\beta=k/m-a/d$。把 $\widehat P(k/m)$ 换成 $\mu(d)V(\beta)/\varphi(d)$，得到 $T_d^0(m)$。证明

$$
\sum_{d\le D_*}|T_d-T_d^0|\ll_A NL^{-A}.              \tag{3}
$$

H 下对 $d\le\sqrt N$ 所有模 $d$ 特征有

$$
\sum_{\substack{p\in I\\p\le y}}\chi(p)
  -\mathbf1_{\chi=1}\sum_{\substack{t\in I\cap\mathbb Z\\t\le y}}\frac1{\log t}
       \ll \sqrt N L^2 .
$$

这是[本项目所用进展估计的特征形式](C0019-CALIBRATE.md)，也可由截到高度 $N$ 的显式公式、单位高度零点数和部分求和直接得到。主特征用黎曼猜想，素数幂的删除在同一误差内。$p>N/3>d$，没有非单位素数。记

$$
R_{d,a}(\beta)=\widehat P(a/d+\beta)-\frac{\mu(d)}{\varphi(d)}V(\beta).
$$

对不带 $\beta$ 的任一公共前缀应用单位群特征正交。各特征的 Gauss 和模至多 $\sqrt d$（本原导子为 $f$ 时非零者模 $\sqrt f$）。所以前缀误差按 $a$ 取二范数至多 $\sqrt{dN} L^2$ 乘常数。再对 $\mathrm e(\beta t)$ 作部分求和，在积分内先取前缀误差的绝对值，再用二范数三角不等式，得

$$
\sum_{a\bmod d}^{*}\sup_{|\beta|\le K/m}|R_{d,a}(\beta)|^2
                  \ll dN L^4 (1+K)^2.                               \tag{4}
$$

这里允许各 $a$ 的偏移不同，绝不能只写同一 $\beta$ 上的正交。

每个分子有 $O(K)$ 个采样点。用 $1/m$ 归一化，(4) 的总平方误差 $\ll K^3 D_*^2 L^4$。另一方面，所有采样点模 $m$ 不重复，$I$ 在模 $m$ 下无重合，故 Parseval 给出 $\widehat B$ 的归一化平方和至多 $\sum B(n)^2\ll N/L$。Cauchy 即得 (3)，只需 $C>A+3b/2+3$。对数幂版用 Siegel–Walfisz 代替 H 的前缀界，因只需支付固定对数幂即可。

## 3　离格采样产生的项

不能把 $ma/d$ 当整数，也不能对每个分子分别估计截断误差后再付 $\varphi(d)$。记 $\widetilde w(y)=\int_{\mathbb R}w(v)\mathrm e(-vy)\,dv$，令

$$
H_s(n)=\frac K m\sum_{t\in I\cap\mathbb Z}
       \frac{\widetilde w(K((t+n-N)/m-s))}{\log t}.
$$

Poisson 求和给出精确式

$$
T_d^0=\frac{\mu(d)}{\varphi(d)}
     \sum_{n\in I} B(n)\sum_{s\in\mathbb Z}
                  c_d(N-n+sm) H_s(n).                               \tag{5}
$$

确实，对 $x=t+n-N$，采样格为 $\mathbb Z-ma/d$，频率 $s$ 附带相位 $\mathrm e(-sma/d)$，还需乘 $\mathrm e(a(n-N)/d)$。先对 $a$ 求和，得到 (5)。这也是在 $m$ 不整除分母时仍能保留相消的原因。

记 $\delta(n)$ 为 $n$ 到 $I$ 两端点的较小距离。对任意固定 $T>1$，一致有

$$
\begin{aligned}
 |H_0(n)-1/\log(N-n)|&\ll_T K^{-1}+(1+K\delta(n)/m)^{-T},\\
 |H_{\pm1}(n)|&\ll_T(1+K\delta(n)/m)^{-T},\\
 |H_s(n)|&\ll_T (K|s|)^{-T}\quad (|s|\ge2).
 \end{aligned}                                                       \tag{6}
$$

为证首行，把 $1/\log t$ 冻结在 $N-n$，导数界和核的绝对一阶矩给 $O(1/K)$。补回全体整数时常数核之和恰为 1，因 $w(0)=1$ 且 $m/K>1$。补入的尾部用快速衰减。其余两行由 $|t+n-N|<N/3<m$ 及离端点的距离得到。这个估计包括 $m-N/3$ 极小的情况。

对非零整数 $v$，由 $c_d(v)=\sum_{h\mid(d,v)}h\mu(d/h)$ 以及 $\varphi(he)\ge\varphi(h)\varphi(e)$ 得

$$
\sum_{d\le D_*}\frac{|c_d(v)|}{\varphi(d)}
        \ll L^2\tau(|v|).
$$

$v=0$ 时上界为 $D_*$。在 $s=0,\pm1$ 中，对非零的 $N-n+sm$ 用 $\sum_{v\le 4N}\tau(v)^2\ll NL^3$ 及 Cauchy，(6) 的总成本 $\ll NL^4/\sqrt K+O(D_*)$。对 $|s|\ge2$ 用同一二阶矩，求和上限改成 $4N|s|$，取 $T$ 大即可。于是取 $b>2A+12$ 就有

$$
\sum_{d\le D_*}\left|T_d^0-
   \frac{\mu(d)}{\varphi(d)}
       \sum_{n\in I}\frac{B(n)c_d(N-n)}{\log(N-n)}\right|
         \ll_A NL^{-A}.                                              \tag{7}
$$

## 4　还原真补数的进展计数

令 $Y(n)=B(n)/\log(N-n)$。使用以下固定目标版本

$$
\sum_{h\le D_*}\left|
   \sum_{n\equiv N\bmod h}Y(n)
      -\frac{\mathbf1_{(N,h)=1}}{\varphi(h)}M_B\right|
       \ll_{A'} NL^{-A'} .                                           \tag{8}
$$

$A'$ 任意固定，$C$ 取决于它。只为此式不需 H。按[分层分布证明](C0019-BALANCE.md) §2、§7.1，给出将其中的 $\exp(-\sqrt L)$ 换成足够大的固定负对数幂时的细节。

* 若 $(N,h)>1$，贡献行须与 $N$ 共用一枚大于 $N^{1/5}$ 的素数，行数 $O(N^{4/5})$，每行仅计 $\tau(N-n)=N^{o(1)}$ 次。若单位进展的主项先限制 $(n,h)=1$，撤销此限制的总代价 $\ll N L^{O(1)}\sum_{p>N^{1/5}}p^{-2}$，由 $p\mid h$ 和 $p\mid n$ 各给一份 $1/p$。
* $j=1$ 用[经典 Bombieri–Vinogradov](https://personal.science.psu.edu/rcv4/Bombieri.pdf#page=3)。$j\ge2$ 时以 $1+L^{-H_0}$ 比率为每个素因子分盒。先取有序元组再除以 $j!$，重因子至多影响 $O(N^{4/5})$ 个位置。擦过中央窗或一个公共前缀端点的盒，乘积落在长 $O(NL^{-H_0}+1)$ 的有界个区间里，用 $\tau(N-n)$ 的二阶矩和 Cauchy 处理。$H_0$ 先固定得充分大。
* 每个完整盒把首素数和其余乘积分别放在尺度 $M,V$ 上，$MV\asymp N$，两尺度都 $\gg N^{1/5}$。按特征正交，将 $h=ef$ 按本原导子 $f$ 分组，固定 $e$ 把 $(n,e)=1$ 放进两条轴。$1<f\le L^{B_0}$ 用第一轴 Siegel–Walfisz，剔除 $e$ 的有界枚大素数只多付 $O(V)$。$f\asymp R>L^{B_0}/2$ 用[乘法大筛](https://arxiv.org/pdf/1111.6190#page=5)和 Cauchy 后，每盒每段在求和 $e$ 之前至多

$$
\ll\frac{L^2}{R\varphi(e)}
 \sqrt{(M+R^2)(V+R^2)MV}
 \ll \frac{N L^2}{\varphi(e)}
 \left(\frac1R+\frac1{\sqrt M}+\frac1{\sqrt V}+\frac R{\sqrt N}\right).
$$

两列重数有界。$e$ 的求和、段数和盒数只付固定对数幂。因 $R/\sqrt N\ll L^{-C}$，依次选 $H_0,B_0,C$ 和小导子的精度即得任意 $A'$。最后用公共前缀的估计对 $1/\log(N-n)$ 部分求和。这里的上界对每个共同前缀一致，故可先对模数加总再积分。

把 (8) 代入 (7) 展开的 Ramanujan 和。每个 $h$ 的误差所乘绝对系数之和 $\le\sum_{e\le D_*/h}h/\varphi(he)\ll L^2$。主项中只需看平方自由 $d$，此时

$$
\sum_{\substack{h\mid d\\(h,N)=1}}\frac{h\mu(d/h)}{\varphi(h)}
         =\frac{\mu(d)c_d(N)}{\varphi(d)} .
$$

在素数 $\ell\mid N$ 处因子为 $-1$，否则为 $1/(\ell-1)$。结合 (3)、(7) 得 (2)。

## 5　去掉 H，分母达到固定正幂

**无条件加强。** 任取固定 $0<\epsilon<2/5$、$A>0$ 和 $J>0$。取 $D_*=N^{2/5-\epsilon}$。可以给出一些整数 $f\le D_*$ 构成的集合 $\mathcal B$，使

$$
\#\mathcal B\le L^{O_{A,J,\epsilon}(1)},\qquad
       \sum_{f\in\mathcal B}1/f\le L^{-J}.                           \tag{9}
$$

将 (2) 只在不被任何 $f\in\mathcal B$ 整除的 $d$ 上求和，则 (2) 仍成立。可用任意更大的预定 $J$，也可要求所有 $f>L^J$。本节不控制删去的分母的实际带号贡献，最后的余项包括它们。没有删去任何一个目标 $N$。

### 5.1　用导子而非完整模数计数

给定任意固定 $B_0>0$。对本原非主特征 $\xi$ 记

$$
E_\xi=\max_{N/3\le y\le 2N/3}
              \left|\sum_{N/3<p\le y,\ p\ {\rm prime}}\xi(p)\right|.
$$

我们证明可取 (9) 中的坏导子，使

$$
\sum_{\substack{1<f\le D_*\\f\notin\mathcal B}}
              \sum_{\xi\bmod f}^{*} E_\xi^2
                       \ll_{B_0} N^2 L^{-B_0}.                      \tag{10}
$$

所有常数也可依赖 $\epsilon,J$。这里只用 [Montgomery 零密度定理的两段式，见引理 3.2](https://arxiv.org/pdf/2306.13626#page=14)。记 $Z(\sigma,D_*,T)$ 为本原非主特征的所有 $\beta\ge\sigma,\ |\gamma|\le T$ 的非平凡零点总数，计重数。当 $1/2\le\sigma\le 1,\ 3\le T\le 4N$ 时

$$
Z\ll L^{14}(D_*^2 T)^{(5/2)(1-\sigma)} .                   \tag{11}
$$

因为 $3/(2-\sigma)$ 在 $\sigma\le4/5$ 时至多 $5/2$，$2/\sigma$ 在其余区间也至多 $5/2$。

对前缀用截断显式公式。为避免接近零的分母，直接处理区间两端的差。具体可把两个端点都移到半整数，右线 $1+1/L$ 上对 $-L'/L$ 用 Perron，截到在 $[N,2N]$ 内避零的高度，误差 $\ll L^2$。每个特征可分别选高度，上下边分别选取，取高距相邻零点纵坐标 $\gg1/L$ 的位置即可，由单位高度 $O(L)$ 个零点保证。左移至 $-1/2$，函数方程及局部对数导数界给水平边和左边 $O(L^3)$。在 $s=0$，区间差核 $(y^s-x^s)/s$ 正则，平凡零点项有界。对 $\rho=\beta+i\gamma$，区间差核的模 $\ll N^\beta/(1+|\gamma|)$，在 $|\gamma|\le1$ 用积分表示。删去高次素数幂、部分求和，按高度 $T\le 4N$ 二倍分段（首段含 0），再按 $\beta$ 以 $1/L$ 分段。每个方块每个特征至多 $O(TL)$ 枚零点。由 Cauchy，(10) 左侧至多

$$
L^{O(1)}\left(D_*^2 N+
     \max_{\sigma,T}\frac{N^{2\sigma}}{T}\,
           Z_{\rm kept}(\sigma,D_*,T)\right),                       \tag{12}
$$

其中 $\sigma$ 是分段下端点，$T$ 是高度段上端点，$Z_{\rm kept}$ 只数未删导子。$N^{2/L}$ 的损失有界。可在 $3/5,4/5$ 额外切段。若先单列导子 $\le L^{B_1}$，则 (12) 的零点项只数更大的导子，单列部分直接用 Siegel–Walfisz 做到任意对数精度。

* $\sigma\le3/5$，用总计数 $O(D_*^2 T L)$，得 $O(N^{2-2\epsilon}L)$。
* $\sigma\ge3/5$，用 (11)，(12) 括号内的该项至多

$$
L^{14} N^{2-5\epsilon(1-\sigma)}
                 T^{(5/2)(1-\sigma)-1}.                              \tag{13}
$$

$T$ 的指数非正。若 $\sigma\le1-C_1\log L/L$，把 $C_1$ 取大即可。其余区间 $T$ 的指数最终至多 $-1/2$，故 $T\ge L^{C_2}$ 时再把 $C_2$ 取大即可。
* 剩下的零点都在 $\beta\ge 1-C_1\log L/L,\ |\gamma|\le L^{C_2}$。按 (11) 总数 $\le L^{C_3}$，其中 $C_3$ 在 $B_1$ 之前固定。取 $B_1>C_3+J+2$，把这一带的导子 $f>L^{B_1}$ 列入 $\mathcal B$。其余小导子在上一段已直接处理。

这就证明 (9)–(10)。没有使用可能失效的统一实零点下界。小导子部分沿用 Siegel–Walfisz 的非有效性。

### 5.2　回到离格采样

对每个可用 $d$，非主特征由 $f\mid d$ 上的本原特征诱导。前缀中所有素数大于 $d$，特征值不变。把 (4) 的证明保留本原 Gauss 和的模，用部分求和和三角不等式，得到

$$
\sum_{a\bmod d}^*\sup_{|\beta|\le K/m}|R_{d,a}(\beta)|^2
 \ll (1+K)^2\left(
 \frac{E_1^2}{\varphi(d)}
 +\sum_{\substack{f\mid d\\ f>1}}
              \frac f{\varphi(d)}\sum_{\xi\bmod f}^*E_\xi^2\right).
$$

$E_1$ 表示主特征减去 $V$ 后的最大前缀误差，由素数定理为 $O_{A_1}(NL^{-A_1})$，此处 $A_1$ 可任取正常数。$d$ 求和时每个 $f$ 至多付 $O(L^2)$，而 $f\in\mathcal B$ 不出现。取 (10) 中的 $B_0$ 足够大，§2 的 Cauchy 再给 (3)。§3–4 没有依赖 H。这就证明无条件版。

## 6　带回每一个 Jacobi 矩阵

以下取 [Jacobi 篇 §1](C0019-JACOBI.md) 的
$z=\sqrt{\log L}, W=\prod_{p\le z}p=L^{o(1)}$，$m=Wr$，其中 $r$ 是 (1) 所列任意一枚辅助素数。这里只讨论 $j=2$，但同分母定理已适用于整个四层。令 $D=D_*/W$。H 版保留所有 $e\le D$。无条件版要求 $e$ 不被任一 $f/(f,W)$ 整除，$f\in\mathcal B$。令 $\mathcal I$ 为保留的 $e$，总有 $1\in\mathcal I$。

对 $b\bmod r$，按前篇定义

$$
D_r(b)=\#\{(t,n):P(t)B(n)=1,\ r\nmid tn,\ t+n\equiv N\bmod W,\
                                          t+n\equiv b\bmod r\}.
$$

令 $F(0)=0$，对 $b\ne0$ 仍取前篇式 (11) 的
$F(b)=\sum_{\omega\ne1}E_{r,2,\omega}\,\omega(b/N)$。
全体加法系数以 $\widehat f(k)=r^{-1}\sum_b f(b)\mathrm e(kb/r)$ 归一化。定义

$$
\Omega(k)=
    \sum_{e\in\mathcal I}\ \sum_{a\bmod e}^*
        \sum_{u\in\mathbb Z}
        w\left(\frac{r(Wk/r-a/e-u)}K\right),
 \qquad
 F_{\rm low}(b)=\sum_{k\bmod r}
           \Omega(k)\widehat F(k)\mathrm e(-kb/r).                  \tag{14}
$$

$0\le\Omega\le1$，$\Omega(0)=1$，$\Omega$ 实且偶。非零支撑大小 $O(K D^2)$。这是一个光滑权，既没有要求它是幂等投影，也没有把乘法特征本身换成加法特征。

**逐目标净贡献。** 在各自范围内，无条件版和 H 版都给出

$$
\boxed{\begin{aligned}
   F_{\rm low}(N)&=(\log4)(U-U_W)+o(U),\\
   (F-F_{\rm low})(N)&= C_2-(\log4)U+o(U).
 \end{aligned}}                                                     \tag{15}
$$

$U=\mathfrak S(N)N/(3L^2)$，$U_W$ 只用 $p\mid W$ 的局部因子。等式一致于所有合格 $r$。第一行不能在所有目标上把 $U_W$ 轻易换成 $U$。

**证明。** 先把 $D_r$ 中的 $r\nmid tn$ 条件去掉得到 $D'_r$。对于 $k\bmod r$，把模 $W$ 的条件作正交展开，有

$$
\widehat D'_r(k)\mathrm e(-kN/r)
   = \frac1m\!\sum_{\substack{h\bmod m\\ h\equiv Wk\bmod r}}
            \widehat P(h/m)\widehat B(h/m)\mathrm e(-Nh/m).
$$

在右边有 $Wh/m\equiv Wk/r\bmod 1$。把 $a/e$ 的全部 $W$ 个原像 $(a/e+i)/W$ 约分，得到的正是所有满足 $d/(d,W)=e$ 的既约分数，每个恰一次。$K/r$ 的宽度变成 $K/m$，故 (14) 用于 $D'_r$ 在 $N$ 处的值**恰等于**

$$
\sum_{d:\,d/(d,W)\in\mathcal I}T_d(m).                    \tag{16}
$$

这些 $d\le D_*$，且都避开 §5 的坏导子。用 (2)。为把主项补到完整奇异级数，令 $g(d)=\mu^2(d)|c_d(N)|/\varphi(d)^2$。在素数 $p$ 处，$g(p)$ 分别为 $1/(p-1)$ 或 $1/(p-1)^2$，视 $p\mid N$ 与否。于是 $\sum g(d)\ll L^{O(1)}$，$\sum g(d)d^{1/4}\le \exp(O(L^{1/4}))$，后一式只需将 $p\mid N$ 按 $p\le L$ 和 $p>L$ 分开。$d>D$ 部分省固定幂。在无条件版额外漏掉的 $d$ 必有 $f/(f,W)\mid d$。若该数非平方自由，$g(d)=0$，否则所有这种 $d$ 的 $g$ 质量 $\ll L^{O(1)}W/f$。在 (9) 取 $J$ 足够大。这说明 (16) 为 $M_B\mathfrak S(N)+O_A(NL^{-A})$，精度可预先指定。用 $b_2(5)=\log4$ 即得 $(\log4)U+o(U)$。

由前篇式 (3)、(11)，在 $b\ne0$ 有 $D'_r(b)=D_0+F(b)+O(N/(L\sqrt r)+W)$。每个 $b$ 中去除 $r$ 倍数的损失至多 $O(W)$，因为每个轴在模 $m$ 下均无重合。$b=0$ 时用 $O(N/L)$。Parseval 给误差的加法系数二范数 $O(N/(L\sqrt r))$。再乘 $\Omega$ 并求和的成本至多

$$
O\left(\sqrt K D\,N/(L\sqrt r)\right)=o(U).
$$

$D_0=(\log4+o(1))U_W$，而常数项原样通过。结合前篇式 (2) 得 (15)。

## 7　上一轮发现的巨大正负项在这里如何相消

把 $F_{\rm low}$ 在非零类上按 $\omega(b/N)$ 展开，记非主系数实部为 $x_\omega$。则

$$
\boxed{\displaystyle
     \sum_{\omega\ne1}x_\omega=(\log4)(U-U_W)+o(U),
 \quad \sum_{\omega\ne1}\max(\pm x_\omega,0)
              \gg\sqrt r\, U_W/\log L.}                              \tag{17}
$$

这两行结论同时成立，包括 §5–6 的无条件版本。

**证明。** $F$ 的加法平均为零，故 $F_{\rm low}$ 的也为零。$D'_r$ 的加法系数一范数由 (16) 前面的完整恒等式、Cauchy 和模 $m$ 的 Parseval 至多 $\sqrt{|P||B|}\ll N/L$。§6 末尾的误差由二范数转一范数也只有 $O(N/L)$。故
$\sum_k|\widehat F(k)|\ll N/L$，对 $F_{\rm low}$ 同样成立。于是非零类上的主乘法系数为 $-F_{\rm low}(0)/(r-1)=O(N/(rL))$。结合 (15) 得第一式。

取[前篇 §8](C0019-JACOBI.md)的 $z<p\le2z$，$\nu\equiv-1/(pW)\bmod r$。此时 $W\nu/r$ 距某个既约 $a/p$ 为 $1/(pr)$，故 $\Omega(\nu)=1$，且
$|\widehat{F_{\rm low}}(\nu)|\gg U_W/p^2$。要转到系数实部，需控制倒数方向。对 $b\ne0$ 展开 $F_{\rm low}(b)$，由前篇 §8.2 的倒数曲线碰撞界，

$$
\left|\frac1r\sum_{b\ne0} F_{\rm low}(b)
              \mathrm e\left(\frac{\nu N^2 b^{-1}}r\right)\right|
       \ll r^{-1/4}\sum_k|\widehat{F_{\rm low}}(k)|
       \ll r^{-1/4}N/L=o(U_W/p^2).
$$

去 $b=0$ 只损失 $O(N/(rL))$。故与 $b\mapsto N^2/b$ 对称化、再去非零类均值后，该探测频率仍有 $\gg U_W/p^2$ 的模。每个非主特征在这个频率的归一化加法系数模为 $1/\sqrt r$。于是 $\sum |x_\omega|\gg\sqrt r\,U_W/p^2$。由第一式带号和相对可忽略，正负两侧分别得证。

**还包括哪些频率。** 在无条件版取例如 $\epsilon=1/10$。[前篇 §9](C0019-JACOBI.md)用的 $p\asymp N^{.01}$ 及 $1\le j\le p/30$ 给 $\nu\equiv-j/(pW)\bmod r$。排除 $e=p$ 时必有 $f/(f,W)=p$，只影响至多对数幂枚 $p$。所以当时产生幂次多个探测频率的构造，除去这些素数，全部落在 $\Omega=1$ 的范围。本文没有声称剩余频率的绝对和就小。

**离原题的距离。** 若 $1/11$ 预筛的 $7/3$ 失守，由[先前的分层筛界](C0019-SEMIPRIME.md)和[门槛换算](C0019-AUDIT.md)，每个合格 $r$ 都必须满足

$$
(F-F_{\rm low})(N)>.10780\,U .
$$

(17) 排除了用上述大正部本身解释例外。未控制的是剔除这些局部频率后的**带号**余项。

**复核路径。** 同分母程序核对局部因子、离格样本和全部原像。Lean 有限引理另核对分母约分、提升和两个指数不等式。若把离格样本改为弧宽随分母变化的连续积分，须改用[δ 展开 §4](C0019-DELTA.md)的积分估计。
