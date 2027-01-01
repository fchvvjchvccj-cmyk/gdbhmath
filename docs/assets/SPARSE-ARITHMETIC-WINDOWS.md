# 多个平移欧拉积的集中函数及任意固定阶展开

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-s)　·　[双边大筛与稀疏算术](../contents/2027-01-01.md#area-5)

2027-01-01 · [总定理](SPARSE-ARITHMETIC-PROFILES.md) · [峰值证书及算例](SPARSE-ARITHMETIC-EXAMPLES.md) · [真实样本](SPARSE-ARITHMETIC-TRANSFER.md)

## 1　一个可以单独检验的问题

在 [Zkik，V3，第 38–39 页定理 64 和注 65，第 41 页问题 (vi)](https://zenodo.org/records/25835324/files/Zkik%20-%20main%20term%20window%20variance%20article%202%20v3%20EN.pdf#page=38) 中，固定 $H$ 个连续位置，取共享独立素数余数 $\omega_p$，

$$
W_j=C_2\prod_{p>2,\ \omega_p+j=0\bmod p}\frac{p-1}{p-2},
 \quad S_H=\sum_{j=1}^H W_j-H,\qquad
 C_2=\prod_{p>2}(1-(p-1)^{-2}).
$$

记 $Q_H(\varepsilon)=\sup_z\Pr(S_H\in[z,z+\varepsilon])$，$L=\log(1/\varepsilon)$。该文已得 $Q_H(\varepsilon)\asymp_H L^{-H}$，并问乘上 $L^H$ 后是否有极限。本地[下端点笔记](TRIANGLE-LOWER-EDGE.md)已给出最左端的常数。下面给出**所有中心的比较和极限**。此处用区间全长 $\varepsilon$，不把半宽当全长计算修正项。

令 $P=\max(2,H)$，对 $2<p\le P$ 的小素数余数向量 $b$ 等权取遍，概率记作 $\pi_b$，令 $a_{bj}$ 为对应位置 $W_j$ 的截断值。每个 $p>P$ 只能命中一个位置或全部跳过。对两两不交的有限素数集 $A_1,\ldots,A_H\subset(P,\infty)$，令

$$
X_j(b,A)=a_{bj}\prod_{p\in A_j}(p-1)/(p-2),\quad
 v(b,A)=\sum_j X_j(b,A)-H,\quad
 w(A)=\prod_{p\in\cup A_j}(p-H)^{-1}.
$$

空集也算。设

$$
K_H=e^{-H\gamma}\prod_{p\le P}(1-1/p)^{-H}
       \prod_{p>P}\frac{1-H/p}{(1-1/p)^H},\qquad
 B(v)=\sum_{b,A:\ v(b,A)=v}\pi_b w(A).
$$

则本篇的纸面结论为

$$
\boxed{\ \lim_{\varepsilon\downarrow0} L^H Q_H(\varepsilon)
                                 = K_H\max_v B(v)\ }.                \tag{W1}
$$

右端为正且有限，最大值可取到。$\gamma$ 为欧拉常数。每个中心的同值项先相加。$H=2$ 时 $K_2=4 e^{-2\gamma} C_2$，而 $\max B=2$，唯一取在 $3C_2-2$，见[第 3 个算例](SPARSE-ARITHMETIC-EXAMPLES.md)。有限个任意互异位移也适用，取 $P$ 足够大以分离各类。[长窗口篇](SPARSE-ARITHMETIC-GROWTH.md)给出该极限的 $H$ 次方根为 $\asymp\log H$，并证明允许 $H$ 随精度增长的一致等价式。

## 2　适用于一类正向变化的短证明

作如下推广。对 $p>P$，各素数独立，单个素数以 $q_i(p)=\rho_i/p+O(p^{-1-\delta})$ 选第 $i$ 类，$i=1,\ldots,m$，其余概率跳过。$\delta,\rho_i>0$，$q(p)=\sum q_i(p)<1$。可把有限例外并入前面的分支。给定分支，从正数 $a_i$ 出发，命中后该坐标乘有理函数

$$
R_i(1/p)>1,\qquad R_i(t)=1+c_i t^{\alpha_i}+O(t^{\alpha_i+1}),
                   \quad c_i>0,\quad \alpha_i\in\mathbb N_{>0}.
$$

输出 $Y=F(X_1,\ldots,X_m)$，$F$ 为多项式，除常数项外系数非负，每个变量都出现。分支可有不同的 $a_i,F$。要求所有分支的有限截断值经**同一**实仿射变换后为固定数域中的代数数，且对所用素数的积 $D$，其清分母及共轭的大小至多 $(2D)^{O(1)}$。这是这里的分离条件，可直接改成不同有限截断值间距离至少 $(2D_1D_2)^{-O(1)}$。当 $R_i$ 及 $F,a_i$ 在固定数域中时自动满足，(W1) 则先消去 $C_2$ 和平移量。为简明各分支共用 $q_i,R_i$。[首迹篇第 5 节](SPARSE-ARITHMETIC-TRACES.md)证明，可以把逐点主项放宽为幂次上界和带任意对数次精度的累计和。

用 $v(b,A)=F(X(b,A))$，$w(A)=\prod_{(p,i)\in A}q_i(p)/(1-q(p))$，$s=\sum\rho_i$，$K=\lim_{x\to\infty}(\log x)^s\prod_{P<p\le x}(1-q(p))$。仍以 $B(v)$ 表示同值合并的质量。则

$$
\lim L^s Q_Y(\varepsilon)
                       = K\prod_i\alpha_i^{\rho_i}\max_v B(v).         \tag{W2}
$$

**先控制所有远处固定位置。** 每次删去最大的命中素数 $p$。已知其余配置和被删类别，补入它时输出严格随 $p$ 递减，只要 $p$ 足够大。因为偏导在 $X_i\ge a_i$ 上有统一正下界，而 $R_i(1/p)$ 最终严格递减。故在 $(M,2M]$ 中可能补回的 $p$ 每类至多一个，权重 $O(1/M)$。其余配置权重之和 $\prod_{P<p\le2M}(1-q(p))^{-1}\ll(1+\log M)^s$。按二进区间求和，截到 $M$ 对每个 $B(v)$ 的误差一致为 $O((1+\log M)^s/M)$。有限清单逼近给出正最大值及有限个并列最大中心。这一估计在 (W1) 中还给出收敛的有理枚举办法。

**再排除中段。** 以下任给 $N$，取 $M=L^B$，$B$ 足够大，$z=e^{cL}$，$0<c<1/(1+\max_i\alpha_i)$。小区间中且有某一命中在 $(M,z]$ 的概率一致为 $O(1/M)$。把这一次命中改为跳过，固定其余所有命中，逐个尝试补回。对同一类，输出在相邻整数参数 $p$ 的间距至少为常数乘 $z^{-1-\alpha_i}$，由有理函数的导数和偏导下界即得。故每类至多一个位置可用，换回的概率倍率是 $q_i(p)/(1-q(p))=O(1/M)$。对背景积分即得。多重计数仅使上界变大。

**每个区间只需比较一个截断值。** 与[一般证明的 (16)](SPARSE-ARITHMETIC-PROOF.md)相同，除去 $O_N(L^{-N})$ 后，$p\le M$ 已命中素数积至多 $e^{\sqrt L}$，$p>z$ 的变化量至多 $e^{-c' L}$，某个 $c'>0$。故在剩余事件中，同一个区间只能来自一个截断值。该值可以有多种配置。给定小位置配置 $A$ 且中段为空的概率是 $\pi_b w(A)\prod_{P<p\le z}(1-q(p))$。

**确定最后一段的主项。** 记

$$
D_i=c_i X_i(b,A)\,\partial_i F(X(b,A))>0 .
$$

对任一固定配置，$Y-v$ 的各项非负。首阶变化为
$\sum_{(p,i),\,p>z} D_i p^{-\alpha_i}$。尾部足够小时，舍去的量相对为 $O(z^{-1}+\sum p^{-\alpha_i})$，和只取实际命中。因此 $Y-v\le\varepsilon$ 的主项来自没有任何 $D_i p^{-\alpha_i}>\varepsilon$ 的命中。排除这些单项后，其余和的条件期望是 $O(\varepsilon/L)$，由逐类素数分部求和即得。把阈值改成任意固定倍数，同样成立。乘上到 $z$ 的跳过概率，得到

$$
(1+o(1))K L^{-s}\prod_i\alpha_i^{\rho_i}.
$$

若区间左端在 $v$ 左侧，可把截断值为 $v$ 的那一份向右对齐到 $[v,v+\varepsilon]$。若在右侧，第一处命中的尺度有连续极限，任何距 $v$ 至少 $\eta\varepsilon$ 的等长区间的一致贡献为 $o(L^{-s})$。具体地，给定尾部起于 $z$，最小的 $\alpha_i\log p/L$ 的生存函数在 $u>0$ 处趋于 $\prod_i\min(1,c\alpha_i/u)^{\rho_i}$。首项下界和分部求和给出的尾期望上界表明 $-L^{-1}\log(Y-v)$ 也有该极限，见下段的细节。远处固定位置的权重尾界允许先限到有限张配置。于是得到 (W2)。

为核对最后的极限，最小尺度 $\le u-\eta$ 时，单项下界已使 $Y-v>e^{-Lu}$。若最小尺度 $>u+\eta$，将每类截到 $\max(z,e^{(u+\eta)L/\alpha_i})$ 之后，所有剩余 $p^{-\alpha_i}$ 之和期望为 $O(e^{-L(u+\eta)})$。Markov 不等式与局部多项式上界使 $Y-v>e^{-Lu}$ 的概率趋零。令 $\eta\downarrow0$ 即得。对距离至少 $\eta\varepsilon$ 的区间，取对数后在尺度轴上的长度为 $O_\eta(1/L)$，故其条件概率一致趋零。

## 3　从最优区间到同一侧的尾和

以下在第 2 节的模型中，给出精确到任意固定次 $L^{-1}$ 的展开。记

$$
\mathcal V=\{v:B(v)=\max B\},\qquad \delta_i=\log D_i .
$$

在 $\mathcal V$ 的全部配置中，$X_i,D_i$ 均有统一的正上、下界。因为每个 $X_i$ 有正下界，而 $F$ 中含它的某一单项式及其他坐标的下界给出上界。分支只有有限个。

取误差目标 $O_N(L^{-s-N-1})$，把第 2 节的 $B$ 及丢弃概率的次数相应增大。只算 $p\le M$ 的配置，要求 $(M,z]$ 为空。与给定区间相遇的保留部分只对应一个 $v$。第 2 节中大于任一固定截断点的配置有一致的小权重尾界。对余下的有限清单用主项，再利用最大值和次大值之间的严格间隙，可知取得上确界至 $o(L^{-s})$ 的区间只须在 $\mathcal V$ 上比较。

固定其中一个 $v$，设区间为 $[v+d,v+d+\varepsilon]$。$d\le0$ 时该中心的贡献由 $[v,v+\varepsilon]$ 控制。$d\ge\varepsilon$ 时第 2 节已得 $o(L^{-s})$。若 $\varepsilon^2\le d<\varepsilon$，该贡献至多为 $[v,v+2\varepsilon]$ 的贡献减去 $[v,v+\varepsilon^2/2]$ 的贡献。后者的首项是前者的 $2^{-s}$ 倍。计算时可先取 $c$ 更小，两个事件都沿用同一中段划分。因此正偏移只剩 $0<d<\varepsilon^2$，上界可用 $[v,v+\varepsilon+\varepsilon^2]$。以下计算对这两种末端给出相同的任意固定阶展开。

给定一张配置，设

$$
S=\sum_{(p,i),\ p>z} D_i p^{-\alpha_i}.
$$

在 $S\le 2\varepsilon$ 上，一致有 $Y-v=S(1+O(e^{-c_1 L}))$，$c_1>0$。在其余情形，用 $R_i-1\ge(1-O(1/z))c_i p^{-\alpha_i}$ 和所有交叉项非负即得 $Y-v>\varepsilon+\varepsilon^2$。所以只需计算
$S\le\varepsilon(1+O(e^{-c_1 L}))$。下面先按阈值 $\varepsilon$ 计算，阈值稍变时把 $L$ 改成 $L+O(e^{-c_1 L})$，同一计算仍适用，$z$ 可保持不动。

## 4　任意固定阶的系数

令 $t=1/L$，在 $[0,1]^k$ 上定义

$$
\Delta_k(x)=\sum_{S'\subseteq [k]}(-1)^{k-|S'|}
                    {\bf1}_{\sum_{h\in S'}x_h\le1}.
$$

$\Delta_1=0$。对每张配置定义形式幂级数

$$
\begin{aligned}
 A(t;\delta)&=\prod_i(1+\delta_i t)^{-\rho_i}
 \left(1+\sum_{k\ge2}\frac{t^k}{k!}
 \int_{[0,1]^k}\Delta_k(x)
       \prod_{h=1}^k
       \left[\sum_i\rho_i\sum_{r\ge0}t^r(\log x_h-\delta_i)^r\right]
       \frac{dx_1\cdots dx_k}{x_1\cdots x_k}\right),\\
 A_v(t)&=\sum_{b,A:\ v(b,A)=v}\pi_b w(A)\,A(t;\delta(b,A)).
\end{aligned}                                                        \tag{W3}
$$

积分按系数理解，不假设幂级数收敛。记 $[\,\cdot\,]_{\le N}$ 为保留零次至 $N$ 次的多项式。对每个固定整数 $N\ge0$，

$$
Q_Y(\varepsilon)= K L^{-s}\prod_i\alpha_i^{\rho_i}
         \left(\max_{v\in\mathcal V}[A_v]_{\le N}(1/L)
                           +O_N(L^{-N-1})\right).                    \tag{W4}
$$

有限个并列主峰可依次比较系数。若所有系数都相同，本式不区分更小量级的差异。令 $M_j=\sum_i\rho_i\delta_i^j$，则

$$
[A]_{\le2}(t)=1-M_1t+
          \left(\frac{M_1^2+M_2}{2}-\frac{\pi^2 s^2}{12}\right)t^2 . \tag{W5}
$$

**先排除超过窗口的单项。** 设 $T_i=(D_i/\varepsilon)^{1/\alpha_i}>z$。在 $p>z$ 处禁止类别 $i$ 当且仅当 $p<T_i$。把该事件概率乘到 $z$ 为止的跳过概率。用素数定理的经典带余项形式及分部求和，$\sum_{p\le x}1/p=\log\log x+B_1+O_A((\log x)^{-A})$，任意固定 $A>0$。对 $p>z$ 的二次项总和是 $O(1/z)$，$O(p^{-1-\delta})$ 的和也是指数小。于是乘积为

$$
K\prod_i\alpha_i^{\rho_i}(L+\delta_i)^{-\rho_i}
                                (1+O_A(L^{-A})).                     \tag{W6}
$$

若恰遇等号，改一处素数的代价也是指数小。到这里还没使用剩余单项和不超过窗口的条件。

**把剩余和换成连续强度。** 条件于未发生禁用事件，容许的各类概率为 $q_i(p)/(1-\sum_{\rm 禁用}q_j(p))$。在 $p>z$ 处，把容许类分别换为独立泊松次数，均值 $\rho_i/p$。逐点耦合的总失配概率为 $O(\sum_{p>z}(p^{-2}+p^{-1-\delta}))$。其依据是泊松次数至少二或多类同时出现的概率为 $O(p^{-2})$，单个概率的误差有同一上界再加 $O(p^{-1-\delta})$。

新跳幅 $x=D_i p^{-\alpha_i}/\varepsilon$ 属于 $(0,1]$。在 $[a,1]$，$a=L^{-B'}$，$B'$ 固定且可足够大，上述素数调和和估计说明离散强度与

$$
d\nu_L(x)=\sum_i\frac{\rho_i}{L+\delta_i-\log x}
                                            \frac{dx}{x}              \tag{W7}
$$

在任意子区间上的质量差为 $O_A(L^{-A})$，由 $p=(D_i/(\varepsilon x))^{1/\alpha_i}$ 换元即得。两种模型中 $x<a$ 的总跳幅期望都是 $O(a/L)$，离散情形用 $\sum_{p>T}p^{-1-\alpha}\ll_\alpha T^{-\alpha}/\log T$。以 $O(\sqrt a/L)$ 的例外概率为代价，可把这段的总跳幅限制到 $\sqrt a$ 以下。

在 $[a,1]$ 上，两种总强度均为 $O_{B'}(\log L/L)$，故超过 $N+1$ 次的概率是 $O_N(L^{-N-1})$。对每个 $k\le N+1$，在 $\sum x_h\le u$ 的积分中逐个替换强度。固定其余变量，最后一个变量的允许范围总是一个区间，因此区间误差足够，离散和连续强度无须在总变差中接近。替换泊松指数因子的误差也满足同样的界。当 $|u-1|\le2\sqrt a$，连续模型变化量为 $O_N(\sqrt a/L)$ 加上已经截掉的高次项。因为和接近 1 时至少有一个坐标 $\ge1/(2k)$，其密度是 $O_k(1/L)$。取 $B'>2N+4$，以上误差都够小。

**展开并取消零点附近的发散。** 在 $[a,1]$ 上把泊松概率

$$
e^{-\nu_L([a,1])}\sum_{j\ge0}\frac1{j!}
       \int {\bf1}_{x_1+\cdots+x_j\le1}\prod_{h=1}^j d\nu_L(x_h)
$$

按总次数展开到 $N+1$，误差 $O_N((\log L/L)^{N+2})$。同次项合并即为 $\Delta_k/k!$ 的积分。对 $k\ge2$，即使乘任意固定次的对数，$\Delta_k$ 对 $\prod dx_h/x_h$ 也绝对可积。事实上，最小坐标 $w<1/2$ 时，把是否选它的项配对。若差不为零，其余某个子集的和必在 $(1-w,1]$。其中一个坐标至少 $1/(2k)$，且在固定其他坐标后落在长至多 $w$ 的区间中。因此 $w<a$ 的积分是 $O_k(a(1+|\log a|)^{O(1)})$，其中幂可依赖对数的次数。

把 (W7) 中分母倒数作有限几何展开。余项绝对值由下一次 $t$ 的幂乘相应的 $(1+|\log x|)$ 幂的固定倍数控制，因为 $1+(\delta_i-\log x)t$ 有正下界。上述可积性允许补回 $(0,a)$ 并舍去 $N$ 次以上的项，误差 $O_N(L^{-N-1})$。乘 (W6) 得 (W3)。所有界对顶峰配置一致，系数有界，故可用第 2 节尾界补回大于 $M$ 的固定位置。若还需补回小位置乘积过大的配置，可用 (16) 的第一项，或把对应概率除以到 $z$ 的跳过概率。两者均比所需负幂小。第 3 节的上下夹逼即得 (W4)。

## 5　如何实际求系数

$\Delta_2=-{\bf1}_{x_1+x_2>1}$ 在 $(0,1]^2$ 上成立，故二重积分为 $\int_0^1 \log(1-x)\,dx/x=-\pi^2/6$。这给出 (W5)。更高阶也可以用有限的形式运算。令 $z_h>0$，有

$$
\int_{[0,1]^k}\Delta_k(x)\prod_h x_h^{z_h-1}dx_h
   =\frac1{\prod_h z_h}
        \sum_{S'\subseteq[k]}(-1)^{k-|S'|}
              \frac{\prod_{h\in S'}\Gamma(1+z_h)}
                   {\Gamma(1+\sum_{h\in S'}z_h)} .                    \tag{W8}
$$

逐项用单纯形积分即可。右边分子在任一变量为零时消失，商在原点解析。按所需次数取偏导即得含对数的积分，第 4 节的支配估计保证与正侧极限一致。

这些展开是**独立模型**中的结论。真实整数和素数在 $L=o(\log X)$ 的一般情形只调用[转移定理](SPARSE-ARITHMETIC-TRANSFER.md)的首项。把 (W5) 的二次项搬到任意该范围都需要更强的误差控制。单变量的欧拉函数集中已有 [Toulmonde 的展开](https://projecteuclid.org/journals/functiones-et-approximatio-commentarii-mathematici/volume-35/issue-none/Sur-le-comportement-local-de-la-r%C3%A8partitionde-lindicatrice-dEuler/10.7169/facm/1229442631.pdf)。这里的应用包括多类互斥命中、不同次数、非线性正多项式和同值中心的合并。
