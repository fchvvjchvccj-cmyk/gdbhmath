# 窗口变长时的集中常数与有理数等值计数

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-s)　·　[双边大筛与稀疏算术](../contents/2027-01-01.md#area-5)

2027-01-01 · [固定窗口的极限](SPARSE-ARITHMETIC-WINDOWS.md) · [两位置的精确峰值](SPARSE-ARITHMETIC-EXAMPLES.md) · [总篇](SPARSE-ARITHMETIC-PROFILES.md)

## 1　结果

沿用[窗口篇 (W1)](SPARSE-ARITHMETIC-WINDOWS.md)的记号。$S_H$ 是 $H$ 个连续位置的归一化哥德巴赫奇异级数之和再减 $H$，$Q_H(\varepsilon)$ 是全长为 $\varepsilon$ 的最大区间概率，$L=\log(1/\varepsilon)$。定义实际的极限常数

$$
\mathcal C_H=\lim_{\varepsilon\downarrow0} L^H Q_H(\varepsilon).
$$

[Zkik，V3，注 65](https://zenodo.org/records/25835324/files/Zkik%20-%20main%20term%20window%20variance%20article%202%20v3%20EN.pdf#page=39)记录其方法给出的上下界常数可分别取到 $e^{O(H)}H!$ 和 $e^{-O(H)}$ 的尺度，并把更精确的依赖留作问题。下面给出纸面结论

$$
\boxed{\quad (c\log H)^H\le\mathcal C_H\le(C\log H)^H\quad(H\ge2).\quad}       \tag{G1}
$$

这里 $c,C$ 为绝对正常数。等价地，$\log\mathcal C_H=H\log\log H+O(H)$。这没有确定指数中 $O(H)$ 的精确次项。

还可以在同一个极限中增大 $H$。存在绝对常数 $C_0$，当 $L\to\infty$ 且

$$
L\ge C_0 H^2(\log L)^2
$$

时，一致有

$$
Q_H(e^{-L})=(1+o(1))\mathcal C_H L^{-H}.               \tag{G2}
$$

这是独立素数余数模型的结论。第 7 节在额外满足 (G14) 时，把它转到实际整数，包括长至少为 $X^\vartheta$ 的区间。

## 2　可以共用这一估计的函数族

固定有限个非恒定有理函数 $R(u)$，其系数为有理数，在充分大的 $u$ 处

$$
R(u)=1+c_R u^{-\alpha_R}+O(u^{-\alpha_R-1}),
                        \quad c_R>0,\quad\alpha_R\ge1 .
$$

这里参数直接取素数 $p$。固定常数 $A_0$。取 $H$ 充分大，每个位置 $i$ 从这张固定表中选 $R_i$，记 $\alpha_i=\alpha_{R_i}$。对 $p>H$，各素数独立，每个位置被选的概率都是 $1/p$，同一素数至多选一个位置。取有限个分支 $b$，概率为 $\pi_b$，$\max_b\pi_b\ge e^{-A_0 H}$。读数

$$
Y=b_0+\sum_{i=1}^H a_{bi}\prod_{p\in A_i}R_i(p)
$$

中，$b_0$ 可随分支变化，$a_{bi}\ne0$。所有系数为有理数，化简后分子绝对值和正分母均不超过 $e^{A_0H}$。允许负系数。若再作共同的实仿射变换，斜率的绝对值须有固定的正上、下界。记 $v(b,A)$ 为使用有限表 $A$ 的读数，

$$
\begin{aligned}
 B_H(v)&=\sum_{b,A:\ v(b,A)=v}\pi_b
                        \prod_{p\in\cup A_i}\frac1{p-H},\qquad B_H^*=\max_v B_H(v),\\
 K_H&=\lim_{x\to\infty}(\log x)^H\prod_{H<p\le x}(1-H/p).
 \end{aligned}
$$

则此族满足 (G1)、(G2)，常数只依赖有限表和上述固定界，并且

$$
\mathcal C_H=K_H B_H^*\prod_{i=1}^H\alpha_i.       \tag{G3}
$$

取 $R(u)=(u-1)/(u-2)$，把 $2<p\le H$ 的余数全放入分支。每个分支概率为 $\prod_{2<p\le H}1/p=e^{-O(H)}$。每个小位置的系数是这些素数的部分乘积比，分子分母至多 $\prod_{p\le H}p=e^{O(H)}$。共同的因子 $C_2$ 及平移 $-H$ 无碍。于是得到原窗口的结果，剩下有限多个小 $H$ 由 (W1) 并入常数即可。

## 3　为什么要比较两份有理和

先固定一个分支，略去 $\pi_b$。对目标值 $v$ 截到 $Z$ 的权重和记 $B_{\le Z}(v)$。下面证明

$$
\sup_v B_H(v)\le e^{O(H)} .                       \tag{G4}
$$

证明里的核心是等值的两份配置之间必须重复使用大素因子。只删去最大的一个素数会留下大量低于它的任意配置。以下先用这一简单操作去掉极远的尾部，再同时限制许多位置。

**基本乘积和尾部。** 对 $x\ge2H$，

$$
\prod_{H<p\le x}(1-H/p)^{-1}
                \le e^{O(H)}\left(\frac{\log x}{\log H}\right)^H .    \tag{G5}
$$

先用 $\prod_{j=1}^H(H+j)/j=\binom{2H}H\le4^H$ 处理到 $2H$。其后取对数，用素数调和和，二次及以上误差 $O(\sum_{p>2H} H^2/p^2)=O(H)$。同样的双向估计给出

$$
K_H=e^{O(H)}(\log H)^H ,                             \tag{G6}
$$

式中 $e^{O(H)}$ 同时表示在 $e^{-CH}$ 和 $e^{CH}$ 之间。对 $x$ 更大时，直接用 Mertens 余项给出

$$
\prod_{H<p\le x}(1-H/p)=K_H(\log x)^{-H}
                             \exp(O(H/\log x+H^2/x)).                \tag{G7}
$$

对每份有限表删掉最大的命中 $p\in(N,2N]$，$N>2H$。固定剩余表及被删位置时，输出严格随 $p$ 单调，因为 $R_i$ 最终严格递减且该项系数非零。故每个位置至多一种补法。由 (G5)，按二进段求和，若 $\log Z\ge 3H$，

$$
\sup_v\big(B_H(v)-B_{H,\le Z}(v)\big)
          \le \frac{H e^{O(H)}}Z
                          \left(\frac{\log Z}{\log H}\right)^H .       \tag{G8}
$$

这里 $B_{H,\le Z}$ 含分支概率，逐分支同样成立。相邻段上界之比至多 $2^{-1}\exp(H\log2/\log Z)$。有限清单逼近保证最大值存在。先取 $Z=e^{H^2}$，(G8) 右边指数小。

**为每次命中选择一个分母因子。** 每个 $R_i=P_i/Q_i$ 取互素的整系数多项式表示，从 $Q_i$ 中选一个非常数原始不可约因子 $D_i$。分母必有这种因子，因为 $R_i$ 非恒定且在无穷远有有限极限。记 $d=\max_i\deg D_i$，取

$$
y=H^{20d}.
$$

在两份给出**同一有理数**的表中，称一次命中 $(p,i)$ 为需检查的命中，若 $|D_i(p)|$ 有素因子 $q>y$。对每个这样的命中任选一个这样的 $q$。

由于 $\gcd(P_i,D_i)=1$ 在有理多项式环中成立，充分大 $H$ 时 $q$ 不整除 $P_i(p)$，由固定非零结式即得。若 $q$ 不整除任何固定系数的非零分子或分母，也不整除两张表中**另一次**命中的任何分子或分母，则等值等式移项后，只有一个加项的分母含 $q$，其分子不含 $q$。清分母后模 $q$ 即矛盾。于是每个需检查的命中都有一个固定系数或另一个命中为证。两张表中相同的命中也是不同的两次，允许互为见证。

## 4　没有大素因子的命中只耗费指数因子

对每个固定 $D=D_i$，

$$
\sum_{\substack{p>2H\\P^+(|D(p)|)\le y}}\frac1p\ll 1 ,         \tag{G9}
$$

其中 $P^+$ 表示最大素因子。到 $y^4$ 这段由素数调和和直接给出，因为 $\log(y^4)/\log H=80d$。下面给一段适用于更大素数的计算。

设 $M\ge y^4,\ M<p\le2M$。若 $|D(p)|$ 的全部素因子都 $\le y$，则

$$
\sum_{\substack{q\le y,\ q\ {\rm 素数},\ l\ge1\\
                        q^l\le\sqrt M,\ q^l\mid D(p)}}\log q
                              \gg_D\log M .                          \tag{G10}
$$

若没有一处指数因 $q^l\le\sqrt M$ 而被截短，左边为 $\log|D(p)|$。否则光被截短的一个素数已给出至少 $\tfrac12\log M-\log y\ge\tfrac14\log M$。

固定 $q^l$ 时，$D$ 的模 $q^l$ 根数一致有界，证明见[信息量篇第 4 节](SPARSE-ARITHMETIC-INFORMATION.md)。因 $p>q$，只需单位根类。[Brun–Titchmarsh 不等式，引理 11.1](https://math.dartmouth.edu/~carlp/aks041411.pdf#page=35)给出每类素数个数至多 $O(M/(\varphi(q^l)\log M))$。故把 (G10) 左边对整段素数求和，至多

$$
O_D\left(\frac M{\log M}
                   \sum_{q\le y}\sum_{l\ge1}\frac{\log q}{\varphi(q^l)}
              \right)\ll_D \frac{M\log y}{\log M}.
$$

这里 $q$ 只遍历素数，用 $\sum_{q\le y}\log q/q\ll\log y$。因此符合条件的素数有 $O_D(M\log y/(\log M)^2)$ 个。从 $y^4$ 开始按二进段求倒数和，得 (G9)。

在两份表中，$H<p\le2H$ 的所有选择总权重至多 $16^H$。在 $p>2H$ 处，每个位置的赔率 $\le2/p$。由 (G9)，只保留不需检查的命中时，两份表全部选择的总权重至多 $e^{O(H)}$。

## 5　对至少四分之一的命中同时施加限制

仍取 $Z=e^{H^2}$。在 $2H<p\le Z$，两张表所有单次选择的权重和

$$
M_0\ll H\log H.
$$

选 $k$ 次的总权重不超过 $M_0^k/k!$，忽略同一表内的互斥只会放大上界。因此总命中次数超过 $H^3$ 的两张表权重之和小于 $e^{-H^2}$，即便算入 $p\le 2H$ 的 $16^H$ 倍，充分大 $H$ 时也成立。以下限到 $H^3$ 次。

把每个需检查的命中指向第 3 节选出的一个见证。若有 $m$ 个需检查的命中，则能选出 $s\ge m/4$ 个，使这 $s$ 个的见证全部在所选集合以外。证明是将命中独立染红蓝两色，固定系数一律蓝色，取红色且指向蓝色的命中。每个至少以 $1/4$ 的概率入选，故存在所需选择。

先固定补集中的两份表。余下候选大素因子 $q$ 只能来自补集或固定系数。它们至多 $O(H^5)$ 个，因为每个 $|P_i(p)Q_i(p)|$ 的对数是 $O(H^2)$，命中至多 $H^3$ 次，全部固定系数非零分子分母的对数之和至多 $O(H^2)$。给定一个 $q>y$ 和位置 $i$，满足 $q\mid D_i(p)$ 的 $p$ 位于有界多个模 $q$ 的根类内，且

$$
p\gg q^{1/d}.
$$

后者因为 $0<|D_i(p)|\ll p^d$，同时也排除了 $p\le2H$。沿每个根类从首个可能整数开始求倒数和可得

$$
\sum_{\substack{H<p\le Z\\q\mid D_i(p)}}\frac1{p-H}
                       \ll q^{-1/d}+\frac{\log Z}{q}.
$$

乘以两份表的 $2H$ 种位置和 $O(H^5)$ 个候选 $q$，所选集合中每次命中的总可用权重至多

$$
\lambda\ll H^6(y^{-1/d}+H^2/y)\ll H^{-12}.             \tag{G11}
$$

该估计对每份补集一致。它同时允许多次命中使用同一个见证，不需要把命中两两配对。

现在把所有等值的两份表的权重相加。每对表至少有一种上述划分。补集中不需检查的部分共 $e^{O(H)}$，补集中仍需检查的 $j=m-s$ 个至多 $3s$ 个。其权重上界 $M_0^j/j!$。固定补集后，所选部分的权重至多 $\lambda^s/s!$。把选择相加即得

$$
\begin{aligned}
     \sum_v B_{\le Z}(v)^2
         &\le e^{-H^2}+e^{O(H)}
                       \sum_{s\ge0}\frac{\lambda^s}{s!}
                             \sum_{0\le j\le3s}\frac{M_0^j}{j!}\\
         &\le e^{-H^2}+e^{O(H)}
                           \exp\big(\lambda(1+M_0)^3\big)=e^{O(H)}.   \tag{G12}
 \end{aligned}
$$

两张表的身份已包含在单次选择中，所选子集由其成员确定，无须另乘排列数。未限定每个见证的具体选择，只在 (G11) 对候选素因子取并集。

由 (G12) 得单分支截断的最大权重至多 $e^{O(H)}$。用 (G8) 补回尾部，再对分支取加权平均，就有 (G4)。取概率最大的一个分支及空表又得 $B_H^*\ge e^{-O(H)}$。与 (G6) 及 $1\le\prod_i\alpha_i\le e^{O(H)}$ 合并，只要证明 (G3) 就得 (G1)。

## 6　把权重估计用于同时增长的窗口

本节证明 (G2)、(G3)。先取共同仿射变换为恒等，最后只需把 $L$ 改动 $O(1)$，在所述范围的相对影响为 $1+o(1)$。令

$$
\Delta=10H\log L,\quad y_0=e^\Delta,\qquad
   z_{i,\pm}=\exp((L\pm\Delta)/\alpha_i).
$$

$\Delta=o(L)$，$H\Delta/L=o(1)$。取第 1 节的 $C_0$ 充分大，所有隐常数只依赖固定的输入界。

**上界中可丢掉任何中段命中。** 对任一长 $e^{-L}$ 的目标区间，若有类别 $i$ 命中于 $y_0<p\le z_{i,-}$，将它改为跳过。给定其余一切，第 $i$ 项系数的模至少 $e^{-A_0 H}$，其他乘积因子均大于一。在 $N<p\le 2N$ 上变动这一个参数，导数绝对值至少为常数乘 $e^{-A_0H}N^{-1-\alpha_i}$。所以候选整数数目至多 $1+O(e^{-L+A_0H}N^{1+\alpha_i})$。乘重插赔率 $1/(p-H)\ll1/N$，再对二进段和 $i$ 求和，贡献

$$
\ll H(e^{-\Delta}+e^{-\Delta+A_0H})
                            =o(e^{-O(H)} L^{-H}).
$$

这里及下文若与 $e^{-O(H)}L^{-H}$ 比较，表示对任意固定的指数常数都足够小。删除换元可先限到有界个素数，再对未改变的尾部积分。没有用到各配置之间的独立性。

**跳过中段的因子。** 记 $E_\pm$ 为每一类 $i$ 在 $(y_0,z_{i,\pm}]$ 都不命中。先在 $p\le y_0$ 全部跳过，再指定相应前缀，得到

$$
\Pr(E_\pm,\ v_{\rm 前缀}=v)
     = (1+o(1))\,B_{H,\le y_0}(v) K_H L^{-H}\prod_i\alpha_i .         \tag{G13}
$$

确实，先统一跳过到 $y_0$，(G7) 给 $K_H\Delta^{-H}\exp(O(H/\Delta+H^2/y_0))$。后面每个 $p$ 跳过被禁的类别，取对数后所有二次项总和 $O(H^2/y_0)$，一次项为

$$
-\sum_i\log\frac{L\pm\Delta}{\alpha_i\Delta}
                                              +O(H/\Delta).
$$

合并并用 $H\Delta/L=o(1)$。在前缀中改跳过为指定命中，概率乘 $1/(p-H)$，就得到同值合并的权重。$o(1)$ 是不随 $v$ 变的相对误差。

**分离前缀。** 令 $Z_0=\sum_{H<p\le y_0,\ {\rm 命中}}\log p$。由于

$$
\log\mathbb E e^{Z_0/\Delta}
             \le \frac{(e-1)H}{\Delta}\sum_{p\le y_0}\frac{\log p}p
             \ll H,
$$

对充分小的固定 $\delta>0$，$Z_0>\delta L$ 的概率至多 $\exp(-\delta L/\Delta+O(H))$。先取 $\delta$，再增大 $C_0$，使其至多 $L^{-3H}$。其余前缀的有理分母至多 $\exp(O(H^2)+O(\delta L))$，因每个位置用到一个初始分母，每个大素数只用一次。令 $\alpha_*=\max_i\alpha_i$，可使不同前缀值相隔至少 $e^{-L/(4\alpha_*)}$。两个相同值则在 (G13) 中一起计算。

**截断之后。** 全部前缀乘积逐项至多 $(1+\log y_0)^{O(1)}$，由 $R_i(p)=1+O(1/p)$ 和 Mertens 估计得到。在 $E_\pm$ 下，$p>y_0$ 处每一项允许命中的条件概率至多 $2/p$。令

$$
V_\pm=\sum_{i,\ p>z_{i,\pm},\ {\rm 命中}\ i}
                                                p^{-\alpha_i}.
$$

条件期望 $\ll H e^{-L\mp\Delta}$，因为对所有整数求和已有这一上界。当 $V_\pm\le1$，完整输出和前缀之差至多

$$
e^{O(H)}(1+\Delta)^{O(1)} V_\pm .
$$

故 $E_-$ 上，除了 $O(e^{-L/3})$ 的总概率，输出离前缀不超过 $e^{-L/2}$。结合分离界，任一区间只可能接收一个正常前缀值。由 (G13) 及 $B_H^*\ge e^{-O(H)}$，所有例外相对可忽略，即得上界。

反过来，取达到 $B_H^*$ 的值 $v$。(G8) 在 $\log Z=\Delta$ 给出 $B_{H,\le y_0}(v)=(1+o(1))B_H^*$，因为 $H e^{O(H)}e^{-\Delta}(\Delta/\log H)^H=o(e^{-O(H)})$。在 $E_+$ 下，同样的条件期望估计表明，对任何这样的前缀，输出以 $1-o(1)$ 的条件概率落在 $[v-e^{-L}/2,v+e^{-L}/2]$，这是因为 $H e^{O(H)}(1+\Delta)^{O(1)}e^{-\Delta}=o(1)$。再用 (G13) 即得下界。

先固定 $H$ 让 $L$ 增大就得到 (G3)，上述统一估计同时给出 (G2)。对于原窗口，(G1) 的下界也可直接从[下端点](TRIANGLE-LOWER-EDGE.md)看出，只需取一个达到最小值的小素数分支和空表，再用 (G6)。上界中需要控制所有中心，关键是 (G9) 和 (G11)–(G12) 的组合。

## 7　转回实际整数，允许 $H$ 一起增长

本节给 (G2) 的一个算术版本。取 $n$ 在 $[X,2X]$ 中任一含至少 $X^\vartheta$ 个整数的区间里均匀分布，$0<\vartheta\le1$ 固定。令

$$
S_H(n)=C_2\sum_{j=1}^H\prod_{\substack{p>2\\p\mid n+j}}\frac{p-1}{p-2}-H.
$$

记其集中函数为 $Q_{X,H}$。若 $L\to\infty$ 且

$$
C_0 H^2(\log L)^2\le L,\qquad
                    H L\log L\le c_\vartheta\log X                    \tag{G14}
$$

其中 $C_0$ 充分大，$c_\vartheta$ 充分小，则一致有

$$
\boxed{\quad Q_{X,H}(e^{-L})
                      \sim\mathcal C_H L^{-H} .\quad}                 \tag{G15}
$$

例如 $L=(\log X)^{2/3}$，允许 $2\le H\le c'_\vartheta(\log X)^{1/3}/\log\log X$。本节沿用[命中表耦合](PRIME-HIT-COUPLING.md)的有限展开，专门把误差压低到比主峰还小。对于固定 $H$ 的更宽参数范围，另用[首次超限转移](SPARSE-ARITHMETIC-TRANSFER.md)。

**截断命中表。** 令 $z=e^{4L}$。$2<p\le H$ 的余数合并成模 $M=\prod_{2<p\le H}p$ 的分支，$M=e^{O(H)}$。在 $H<p\le z$，每个素数只有 $H$ 个互斥的命中类，各自是一个具体余数。记所有命中为有限集合 $S$，把素数和位置同时记在元素中。独立模型下总数的均值

$$
\lambda=\sum_{H<p\le z}H/p\le C_1 H\log L .
$$

给定一张互斥条件允许的子表 $D$，并指定模 $M$ 的余数，由中国剩余定理，两种模型下包含它及该余数的概率相差至多 $X^{-\vartheta}$。不符合互斥的表在两边概率都为零。

下面直接比较任意取值于 $[0,1]$ 的表函数 $f(b,S)$。对固定 $b$ 写

$$
c_b(D)=\sum_{D'\subseteq D}(-1)^{|D|-|D'|}f(b,D'),\qquad
     f(b,S)=\sum_{D\subseteq S} c_b(D).
$$

系数绝对值至多 $2^{|D|}$。截到 $|D|<m$，当 $|S|\ge m$ 时逐表误差至多 $2\cdot3^m\binom{|S|}m$。这是因为每个 $k<m$ 的子集都能扩成某个 $m$ 元子集，故 $\binom{|S|}k\le\binom{|S|}m\binom mk$。在独立模型中
$\mathbb E\binom{|S|}m\le\lambda^m/m!$，实际整数下至多多出 $(Hz)^m X^{-\vartheta}$，由同一个余数计数得到。两边的截断展开差异按分支、子表相加。故期望之差至多

$$
O\left((3e\lambda/m)^m+
                        M(6Hz)^m X^{-\vartheta}\right).              \tag{G16}
$$

取 $m=\lceil C_2' H\log L\rceil$，$C_2'$ 为足够大的固定常数。第一项至多 $L^{-4H}$。由 (G14) 减小 $c_\vartheta$，第二项至多 $X^{-\vartheta/2}$。这就给出整张有限表的总变差界。

**恢复尾部。** 任一位置的截断乘积至多 $O(\log z)$，直接把 $p\le z$ 的全部因子相乘即可。对全部尾部命中求 $\sum 1/(p-2)$，期望在独立模型至多 $O(H/z)$，在真实模型至多

$$
O(H/z+H X^{-\vartheta}\log\log(3X)).
$$

因为 $n+j\le3X$，每个余数的概率至多 $1/p+X^{-\vartheta}$。由 Markov 不等式，除去总概率
$O(H L e^{2L}(e^{-4L}+X^{-\vartheta}\log\log(3X)))$，两边完整读数离各自截断值均至多 $e^{-2L}$。该误差连同 (G16) 都是 $o(\mathcal C_H L^{-H})$，用 (G1) 及 (G14) 即得。

现在把目标区间两端分别增减 $2e^{-2L}$，以独立模型的两个集中函数上下夹住实际集中函数，只另付上述可加总误差。放缩后 $L$ 只改动 $O(e^{-L})$，能在 (G14) 中预留固定余量。由 (G2) 得 (G15)。

同一证明可将 $p>H$ 的 $H$ 个位置换成任意互斥的具体余数类，并使用第 2 节的有理函数。要求分支由模 $M=e^{O(H)}$ 的独立小素数余数给出，$\gcd(M,\prod_{H<p\le z}p)=1$，实际模型中的命中在 $z$ 以前由这些余数精确判定，在 $z$ 之后只能发生在相应指定余数中，并在 $p>X^{C_3}$ 时一概停止。这里 $C_3$ 固定，$X^{C_3}\ge z$。尾部误差中的 $O(L)$ 因子相应换成 $e^{O(H)}(1+L)^{O(1)}$，仍可忽略。这里处理的是小区间的相对概率，没有给出对整个分布函数的最优绝对误差。

## 8　同样的计数还控制所有固定阶碰撞常数

对每个固定 $q>1$，

$$
e^{-O_q(H)}\le \|B_H\|_{\ell^q}\le e^{O_q(H)} .            \tag{G17}
$$

下界由一个空表给出。先限在 $Z=e^{H^2}$ 和单分支。$q\ge2$ 时直接用 (G12)。对 $1<q<2$，将 $y=H^{20d}$ 改成 $H^{Ad}$，其中 $A$ 只依赖 $q$ 且充分大。第 4 节的 $O(1)$ 允许依赖 $A$。在截断表中，先去掉总命中次数 $>H^3/2$ 的部分，它的 $\ell^1$ 范数已指数小。按需检查的命中数 $m$ 分出权重列 $b_m$。由第 5 节

$$
\|b_m\|_1\le e^{O_A(H)}(1+M_0)^m .
$$

计算 $\|b_m\|_2^2$ 时两张表共有 $2m$ 个需检查的命中。因而 (G12) 只需从 $s\ge m/2$ 开始求和。由 (G11) 可使 $\lambda(1+M_0)^3\le H^{-B}$，其中 $B$ 是任意预先指定的常数。故

$$
\|b_m\|_2\le e^{O_A(H)} H^{-Bm/4}.
$$

用 $1/q=(1-\theta)+\theta/2$ 插值，选 $B$ 充分大使 $H^{-B\theta/4}(1+M_0)^{1-\theta}<1/2$。对 $m$ 求和即可。

补回 $Z$ 以上的表时，对于最大命中在 $(N,2N]$ 的部分，用 (G5) 的右边（$x=2N$）作 $\ell^1$ 上界，再乘 $O(H/N)$ 作 $\ell^\infty$ 上界。插值得到因子 $O((H/N)^{1-1/q})$。从 $N=Z$ 开始对二进段求和，远小于一。按分支概率平均即得 (G17)。

所以先取固定 $H$、$L\to\infty$ 时的[碰撞极限 (12)](SPARSE-ARITHMETIC-PROFILES.md)，再令 $H$ 增大，其主项常数的对数为 $qH\log\log H+O_q(H)$。这里没有对随 $H$ 变化的 $q$ 作一致性声明。

## 9　变化的素数权重与有交叠的小素数

这里给出 (G2) 在强度、选用的素数以及各位置的权重都能随 $H$ 改变时的版本。它覆盖[固定的首迹权重](SPARSE-ARITHMETIC-TRACES.md)和[按根型选素数的多项式窗口](SPARSE-ARITHMETIC-FROBENIUS.md)。从 $H\ge2$ 开始，固定 $D\ge1$，$P=A H$，常数 $A>2D$ 取得足够大。在 $p>P$ 处，位置 $i$ 的概率是 $q_i(p)$，同一素数至多命中一个位置，素数之间独立。对所有 $i\le H$，要求

$$
\begin{gathered}
    0\le q_i(p)\le D/p,\qquad 0\le\rho_i\le D,\qquad S=\sum_i\rho_i,\\
    \sum_{P<p\le x}q_i(p)
       =\rho_i\log\log x+\beta_{i,H}
                  +O(1/\log x+H/x)\qquad(x\ge P).                    \tag{G18}
 \end{gathered}
$$

隐常数独立于 $H,i$。允许在有限例外素数上把 $q_i$ 同时置零，将其作用放入分支。这里 $S$ 是总强度，不表示命中表。读数、系数和分支沿用第 2 节，惟有理系数的分子、分母高度上限可放宽到 $\exp(A_0 H\log(2H))$。保留 $\max\pi_b\ge e^{-A_0H}$，以及每个被乘的系数非零。

将 (G3) 中的 $K_H,B_H$ 按以下方式重算

$$
\begin{aligned}
 q(p)&=\sum_iq_i(p),\qquad K_H=\lim_{x\to\infty}(\log x)^S\prod_{P<p\le x}(1-q(p)),\\
 B_H(v)&=\sum_{b,A':\, v(b,A')=v}\pi_b
                  \prod_{(p,i)\in A'}\frac{q_i(p)}{1-q(p)},\\
 \mathcal D_H&=K_H\max_v B_H(v)\prod_i\alpha_i^{\rho_i}.
 \end{aligned}
$$

则 $L\ge C_0 H^2(\log L)^2$、$L\to\infty$ 时一致有

$$
\boxed{\quad Q_H(e^{-L})\sim\mathcal D_H L^{-S},
       \qquad \log\mathcal D_H=S\log\log H+O(H).\quad}                \tag{G19}
$$

$S$ 很小时，第二式的误差可能大过主项，第一式仍用上面定义的精确常数。没有隐含 $S$ 与 $H$ 成固定比例的要求。

**证明。** 在 $x=P$ 代回 (G18) 可见，$\beta_{i,H}=-\rho_i\log\log P+O(1)$。用 $\sum_{p>x}q(p)^2\ll H^2/x$，得到

$$
K_H=(\log H)^S e^{O(H)},\qquad
  \prod_{P<p\le x}(1-q(p))=K_H(\log x)^{-S}
                       \exp(O(H/\log x+H^2/x)).
$$

(G5)、(G8) 的对数比值幂改为 $S$，(G8) 取 $\log Z\ge3DH$。每次重插的赔率至多 $2D/p$。因此 (G9)–(G12) 的素数和、等值约束和计数不变，固定系数的总对数高度增至 $O(H^2\log(2H))$，仍小于所用的 $O(H^5)$ 界。得 $\max B_H=e^{O(H)}$，其中下界仍由最大概率分支和空表给出。

第 6 节改取 $\Delta=C_4 H\log L$，$C_4$ 充分大，依赖 $A_0,D$ 与有限函数表，再取 $C_0$ 充分大。列出相对精度所需的变化。

* 由 $\log(2H)\le 2\log L$，删除中段的总误差
  $\ll H\exp(-\Delta+A_0H\log(2H))$，比 $e^{-O(H)}L^{-S}$ 小。$H\Delta/L=o(1)$。
* (G13) 中各类别的一次项之和改为
  $-\sum_i\rho_i\log((L\pm\Delta)/(\alpha_i\Delta))+O(H/\Delta+H^2/e^\Delta)$。
  指定前缀时乘上新赔率。这样右边的 $L^{-H}\prod_i\alpha_i$ 改为 $L^{-S}\prod_i\alpha_i^{\rho_i}$。
* 前缀指数矩的对数仍为 $O(H)$。取 $C_0$ 充分大，异常质量可压到 $L^{-3(D+1)H}$。有理分母对数上界为 $O(H^2\log(2H))+O(\delta L)$，第一项为 $o(L)$，仍可分离。给定禁止中段的条件，尾部每一类的概率至多 $2D/p$，还原输出时的倍数至多 $\exp(O(H\log(2H)))(1+\Delta)^{O(1)}$，在选 $C_4$ 时一并吸收。(G8) 中 $\exp(-\Delta)(\Delta/\log H)^S$ 也足够小。

这样上、下界均给 (G19)。固定 $H$ 取极限，$\mathcal D_H$ 确为相应集中常数。

**真实整数。** 再要求每个 $q_i(p)=r_i(p)/p$，$r_i(p)$ 个具体余数实现该类，各类余数互斥。分支来自模 $M$ 的余数，$\log M=O(H\log(2H))$，其素因子均不再参与一般命中。假设超过 $z=e^{4L}$ 的实际命中仍受这些余数控制且 $p>X^{C_3}$ 时停止。在 (G14) 中减小 $c_\vartheta$ 即可把 (G19) 原样用于实际整数。将每个余数分别列入表，(G16) 中的 $Hz$ 换成 $DHz$，$\lambda\ll DH\log L$。取 $m$ 为 $H\log L$ 的足够大倍数可把首项压到 $L^{-4(D+1)H}$。分支模数增加的对数是 $O(H\log(2H))=o(\log X)$，恢复尾部的倍数增加至 $e^{O(H\log(2H))}(1+L)^{O(1)}$，由 (G14) 都能吸收。对一般实数 $p q_i(p)$，另见[数字判定](SPARSE-ARITHMETIC-CODING.md)。

**应用于首迹。** 取 $q_i(p)=|T_p(\pi)|^2/p$，所有位置共用一个固定的 $\pi$，采用[首迹篇 (A1) 及有界性](SPARSE-ARITHMETIC-TRACES.md)，$D\ge d^2$。取 $A$ 足以避开坏素数，故 $S=H$，(G19) 给出 (G1) 的同一尺度。有限张固定的有界权重表也可用。若让秩、层级或导子增长，须重新核对 (G18) 及截去的小素数范围。未加权的哥德巴赫窗口的 (G1)–(G15) 没有用到这些预印本。

**进一步放宽。** 如果没有 (G18) 中的累计公式，仍有[有限乘积 (C2)](SPARSE-ARITHMETIC-CUTOFF.md)，包括实际整数版。它延用本篇的有理数等值计数，只按精度截取各位置的素数。给定密度时，(C4) 还能判断这个乘积是否可以换成 (G19) 的形式。对按同余类筛素数的情形，见[余数类的最坏误差和选择](SPARSE-ARITHMETIC-RESIDUES.md)。
