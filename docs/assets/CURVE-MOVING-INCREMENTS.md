# 多段累积增量在移动尺度上的联合小盒概率

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-c)　·　[曲线等和、局部幂和与多线性映射](../contents/2027-01-01.md#area-2)

2027-01-01 · [单点密度](SAWTOOTH-DENSITY.md) · [平移均方](TRIANGLE-SHIFT-VARIANCE.md) · [零维满概率集](INCREMENT-DIMENSION.md) · [有限和的信息维数](CURVE-PRIME-ENTROPY.md)

[哥德巴赫模型](GOLDBACH-INCREMENT-PROCESS.md)中，$B_j-B_{j-1}=G_j-1$。每个固定长度的增量和都集中在 Hausdorff 维数零的集合上。这里让长度与分辨率一起变，并把估计转给真实分拆数。以下是纸面论证。

## 1　命题

固定 $d\ge1$、$\rho>0$。取整数

$$
0=h_0<h_1<\cdots<h_d=H,\qquad h_a-h_{a-1}\ge\rho H,
 \qquad V_a=B_{h_a}-B_{h_{a-1}}=\sum_{h_{a-1}<j\le h_a}(G_j-1).
$$

可以固定 $r_2$。置 $W=\log(2H)$，$D=10(d+1)$。任给 $N>0$，存在 $c_N>0$（常数也可依赖 $d,\rho$），使

$$
\boxed{\ \left|\mathbb E e^{i t\cdot V}\right|\ll_N T^{-N},
 \qquad W^D\le T=\|t\|_\infty\le \exp(c_N H).\ }\tag{1}
$$

所以有 $c>0$，对 $0\le L\le cH$，

$$
\boxed{\ \sup_z\Pr(\|V-z\|_\infty\le e^{-L})
     \ll e^{-dL}W^{dD}.\ }\tag{2}
$$

同样可以只看 $a\cdot V$，$\|a\|_\infty=1$，在 (2) 右端改用 $e^{-L}W^D$。当 $H,L\to\infty$ 且 $\log\log(3H)=o(L)$ 时，对**任意**这两个量的相对增长速度，

$$
\boxed{\quad \operatorname{Ent}(\lfloor e^L V\rfloor)=dL+o(L),\qquad
 \operatorname{Ent}(\lfloor e^L a\cdot V\rfloor)=L+o(L).\quad}\tag{3}
$$

取整逐分量，熵用自然对数，方向 $a$ 可变。(3) 包括 $L>cH$ 的部分，那里只给熵估计。第 6 节给出真实算术样本的结论。

**下端限制有实质作用。** 取 $H=\prod_{p\le y}p$。由[平移均方式 (2)](TRIANGLE-SHIFT-VARIANCE.md)，$d=1$ 时 $\mathbb E V_1^2\ll\sum_{p>y}p^{-2}\ll1/(y\log y)$。故 $L=\frac14\log y$ 时量化变量的绝对一阶矩有界，熵为 $O(1)$。此时 $L$ 与 $\log\log H$ 同阶。也不能在 (2) 中固定 $H$ 再任意减小格宽，否则与零维满概率集矛盾。

## 2　统一截断

下证 (1)。下文频率 $T$ 充分大。取 $Y=T^C$，$C>2N+8$，$Q=P(Y)=\prod_{p\le Y}p$。沿用[单点密度第 1、2 节](SAWTOOTH-DENSITY.md)

$$
b_Q(r)=\sum_{q\mid Q}\lambda_{Q,q}\xi_q(r),\quad
 \xi_q(r)=(q-1)/2-[r]_q,\quad
 b_Q(r)-b_Q(r-1)=g_Q(r)-1.
$$

$\lambda_{Q,q}$ 是各 $p\mid Q$ 以 $(p-1)^{-2}$ 独立选入随机约数时得到 $q$ 的概率。对所有位移，$\mathbb E|B_j-b_Q(r+j)|\ll\log Y/\sqrt Y$，固定奇偶性最多损失因子 2。因此特征函数误差 $o(T^{-N})$，与 $H$ 无关。记 $\alpha_a=t_a/T$。把

$$
\sum_{a=1}^d\alpha_a(b_Q(r+h_a)-b_Q(r+h_{a-1}))
 =\sum_{a=0}^d u_a b_Q(r+h_a)
 =\sum_{j=1}^H \beta_j (g_Q(r+j)-1)
$$

作两种读法。第一种 $u_0=-\alpha_1,\ u_d=\alpha_d,\ u_a=\alpha_a-\alpha_{a+1}$，故 $\max|u_a|\ge1/d$。第二种在第 $a$ 段 $\beta_j=\alpha_a$，至少有一整段绝对值为 1。

## 3　$H\ge T\log^2 T$ 时用端点的低次谐波

取 $U=T\log^2 T$。在 $[U,2U]$ 中有 $\gg U/\log U$ 个素数满足

$$
\left\|(h_a-h_b)/p\right\|_{\mathbb R/\mathbb Z}\ge\delta/W
       \quad(a\ne b), \tag{4}
$$

$\delta=\delta(d,\rho)>0$。事实上坏素数整除某个 $h_a-h_b-v$，$|v|\le2\delta U/W$。这些整数均非零，每个至多有 $O(W/\log U)$ 个该段素因子。因 $W\le T^{1/D}$，对各对求和后取足够小的 $\delta$，即由素数定理得到断言。

选 $J=\lceil T^{1/3}\rceil$ 个好素数构成 $\mathcal P$，固定模 $M=Q/\prod_{p\in\mathcal P}p$ 的余数。记 $e(x)=\exp(2\pi i x)$。把随机约数在 $\mathcal P$ 内的交集记为 $S$，概率为 $\nu_S$，相应加权项记为 $f_S$。对任意 $1\le k\le d+1$，交集恰为 $\{p\}$ 的一项满足

$$
\mathbb E_{r_p} f_{\{p\}}(r+h_a)e(-k r_p/p)
 =\nu_{\{p\}} e(k h_a/p)
  \left(\frac{p}{2\pi i k}+O_{C,d}(\log^9 T)\right).\tag{5}
$$

为核实一致性，[单点密度式 (4)](SAWTOOTH-DENSITY.md)括号内的和在此为

$$
\sum_{q\mid M}\lambda_{M,q}
      \frac{q e(-k[r+h_a]_q/p)}{1-e(-kq/p)}.
$$

$q\le p/(8k)$ 时分式为 $p/(2\pi i k)+O_d(q)$。因 $\sum q\lambda_{M,q}\ll\log Y$，把主项的概率补足到 1 也只产生 $O_d(\log Y)$。在 $p/(8k)<q\le V_*=\exp((\log T)^3)$，用 $\lambda_{M,q}\le\varphi(q)^{-2}$ 和 $q/\varphi(q)\ll\log\log(3q)$（由 Mertens 乘积，先取最小素因子），得上界

$$
\ll_d \log^2 T \sum_{\substack{p/(8k)<q\le V_*\\p\nmid q}}
 \frac{p}{q\min_{v\in\mathbb Z}|kq-vp|}.
$$

最后的和按模 $p$ 周期分块，乘 $k$ 置换非零类，首块也有 $q\gg_d p$，故为 $O_d(\log V_*\log p)$。$q>V_*$ 用分母倒数 $O(p)$，再由 $\sum q^{1+1/\log Y}\lambda_{M,q}\ll\log Y$ 得到 $O(p\log Y\,e^{-(\log T)^2/C})$。这一矩界由 Euler 乘积与 $\sum_{p\le Y}(\log p)/p\ll\log Y$ 得到。

令 $z_a=e(h_a/p)$。由 (4)，任两根相距 $\gg1/W$。对 $z_a$ 作 Lagrange 插值，基多项式的各系数均 $\ll_d W^d$。将其作用于权 $u_a z_a$，得到

$$
\max_{1\le k\le d+1}\left|\sum_a u_a z_a^k\right|\gg W^{-d}.
$$

因此 (5) 给出单素数实项 $F_p=\sum_a u_a f_{\{p\}}(r+h_a)$ 的条件方差 $\gg p^{-2}W^{-2d}$，因为 $\nu_{\{p\}}\asymp p^{-2}$，且 $p W^{-d}\gg T^{9/10}$。又 $T\|F_p\|_\infty\ll T\log T/U=o(1)$。对独立副本取余弦差可知即使删去有界个素数，条件特征函数模的乘积仍

$$
\le\exp(-c J T^2 U^{-2}W^{-2d})\ll_A T^{-A}
$$

对任意固定 $A$ 成立。

含多个素数的项按[单点密度式 (2)](SAWTOOTH-DENSITY.md)满足

$$
\sum_{|S|\ge k}\|\sum_a u_a f_S(r+h_a)\|_\infty
 \ll_{C,d}(\log T)(2J/U)^k/k!.
$$

乘 $T$ 后，取 $k$ 足够大可舍去所有 $|S|>k$。$2\le|S|\le k$ 的总相位为 $O(T^{-1/3})$，把它的指数作固定高阶 Taylor 展开，余项 $o(T^{-N})$。每个单项只占用有界个素数，其余仍给刚才的乘积界。所有单项按绝对值上界求和为 $O(1)$。于是得到 (1)。

## 4　$H<T\log^2 T$ 时保留独占一个位置的随机选择

先规定一批 $p>4H$ 的素数 $\mathcal P$，都不超过 $Y$，固定余下模 $M$ 的余数。写 $\mathcal E=\{1\le j\le H:2\mid r+j\}$，$m=|\mathcal E|$。此时

$$
g_Q(r+j)=K_j \prod_{\substack{p\in\mathcal P\\p\mid r+j}}\left(1+\frac1{p-2}\right),
 \qquad K_j=g_M(r+j)\prod_{p\in\mathcal P}(1-(p-1)^{-2}).
$$

在 $\mathcal E$ 上 $K_j\ge2C_2>0$，其余为 0。在 $|\beta_j|=1$ 的整段中，有 $\gg_\rho H$ 个 $j\in\mathcal E$ 满足 $K_j\le C_0$，可用固定的 $C_0$。因为 $\sum_{j=1}^H g_M(r+j)=H+b_M(r+H)-b_M(r)\le H+O_C(\log T)$，由 $\log T\le c_N H$ 缩小 $c_N$ 即可。称这些 $j$ 为合格位置。

每个 $p$ 独立以 $2m/p$ 的概率启用。启用后在 $\mathcal E$ 均匀选一个位置，再抛公平硬币决定是否命中。此操作精确给出所有有效位置的命中律。若某启用素数独占合格位置 $j$，即没有别的启用素数选中它，该硬币在条件特征函数模上贡献因子

$$
\left|\cos\frac{TK_j}{2(p-2)}\right| .\tag{6}
$$

先揭示所有启用及位置，再揭示其余硬币，独占位置上的因子可以直接相乘。

**计数细节。** 设 $n=\sum_{p\in\mathcal P}2m/p$。规定一批合格的 $(p,j)$ 对。若启用且选中合格对的期望至少 $\kappa n$，并且 $n\le c_\kappa m$（$c_\kappa$ 充分小），则除去 $O_\kappa(e^{-c'_\kappa n})$ 的概率，至少 $\kappa n/4$ 份合格对独占位置。事实上各素数的启用与配对独立，Chernoff 界给总启用数至多 $2n$、合格对数至少 $\kappa n/2$。为控制重复，只给定启用集合，若其大小不超过 $2n$，依次揭示位置时碰到旧位置的条件概率至多 $2n/m$。由二项尾界或枚举至少 $\lceil\kappa n/8\rceil$ 次重复的时刻，例外概率指数小。每次重复至多损失两个独占位置。这三项例外用并集估计，无须再给定合格对的数量。

**当 $H>T^{1/2}$。** 令 $U=C_1\max(T,H)$，$C_1$ 足够大。选取 $[U,2U]$ 中

$$
J=\left\lceil A_N \frac{U^3}{H T^2}\log T \right\rceil
$$

个素数。因为 $U/T\ll\log^2 T$ 且 $H>T^{1/2}$，素数定理保证可选。此时 $n\asymp A_N(U/T)^2\log T=o(m)$。所有合格位置都可用于配对。由 $C_1$ 的选择，(6) 至多为 $\exp(-c(T/U)^2)$，乘积和例外概率都可用足够大的 $A_N$ 压至 $O(T^{-N})$。

**当 $H\le T^{1/2}$。** 取小的固定 $\omega\in(0,1/16)$，在 $[T^{3/4},T^{3/4+\omega}]$ 取所有完整倍长块的素数。于是 $n\asymp\omega H$。对每个合格位置，只接受

$$
\left\|\frac{TK_j}{2\pi(p-2)}\right\|_{\mathbb R/\mathbb Z}\ge\epsilon_0
$$

的配对，其中 $\epsilon_0>0$ 为充分小的固定常数。在每个完整块 $[P,2P)$ 内，不接受的实数 $p$ 落入 $O(T/P)$ 个长度 $O(\epsilon_0 P^2/T)$ 的区间，由单调性和导数下界得到。把每个区间扩大到这个量级，由 [Brun–Titchmarsh 上界，模数 1](https://archimede.pages.math.cnrs.fr/tme-emt-wiki/_downloads/7c45357d156132d1bf94ff51ee6d5c75/tme-emt-wiki.pdf#page=67) 得到至多 $O(\epsilon_0 P/\log P)$ 个素数，因为 $P^2/T\ge T^{1/2}$。故每块有固定比例的素数可接受，先对每个位置再对位置求和，得到统一的 $\kappa>0$。取 $\omega$ 足够小满足计数所需条件。每个独占合格对给出至多 $\cos(\pi\epsilon_0)<1$ 的因子，计入例外后共 $O(e^{-c H})$。再缩小 $c_N$，即得 (1)。

## 5　盒概率及精度超过窗长的情形

用各坐标 $\operatorname{sinc}^2$ 的乘积放大盒指标，将概率控制在 $O_d(e^{-dL})$ 乘上 $\|t\|_\infty\le C'e^L$ 内的特征函数绝对积分。取 $N=d+2$ 并缩小 $c$ 使 (1) 可用，低频段积分用体积 $O(W^{dD})$，得 (2)。投影只需沿一条直线积分。以最大原子控制熵下界，结合 $\sup_H\mathbb E\|V\|_\infty<\infty$（各 $B_j$ 同分布）给的上界 $dL+O(1)$，得 (3) 在 $L\le cH$ 的部分。

现设 $L>cH$。此时 $\log H=o(L)$。在每段各固定 $m_0$ 个有效位置，$m_0$ 任意大且先固定。在[有限和第 3 节](CURVE-PRIME-ENTROPY.md)的 $t\in[\eta,1]$ 素数块中，只记录这些位置的命中标签。因 $p\ge e^{\eta L}>H$，每个素数在整窗至多命中一处，上述 $dm_0$ 个位置的标签有完全相同的 Poisson 极限。

另揭示这些块内对**未选位置**的命中情况，以及块外的一切。未选位置占去的素数在每个块内至多一半，例外概率趋零，因为一个块内占去比例的期望 $\le H/e^{\eta L}$，块数 $O(L)$。给定这些信息，各块内其余素数仍独立，每个选中位置的命中概率改为 $1/(p-m+m_0d)$，这里 $m=|\mathcal E|$。再给定标签后，在只有一个选中命中的块里单个素数的概率仍 $\ll\log P/P$，由块内剩余素数的数目得到。选中位置的外部对数跳幅期望为 $O_{d,m_0}(1)$，可和有限和篇一样截断。

条件于上述信息，且各块最多一个选中命中时，各段的未定量相互独立。每段可原样用有限和第 3 节的均值估计。判断频率段好坏只用原来选中位置的标签，不需要假设进一步条件化后仍有 Poisson 极限。对上述条件平均时，舍去事件的概率单独控制即可。因此熵除以 $L$ 的下极限至少为

$$
d\left(1-\exp(-\tfrac12 m_0\log m_0+O(m_0))\right).
$$

单个投影时只保留绝对系数为 1 的一段，其余全揭示。让 $m_0\to\infty$，与前半部分合并，得到 (3)。

## 6　转到算术样本

令 $X\to\infty$，$\ell=\log X$。从[增量过程第 2 节](GOLDBACH-INCREMENT-PROCESS.md)的区间 $\mathcal J\subseteq(X/2,X]$（长度至少 $X/R$）均匀抽整数 $n$。在 $V_a$ 的定义中，把 $G_j$ 换成以下任何一列，仍逐项减 1 并按段求和，所得向量记为 $V^{(X)}$。

$$
\mathfrak S(n+j),\qquad
 1+\frac{\Delta T(n+j)}n,\qquad
 \frac{\mathcal R(n+j)}{\mathcal I(n+j)} .
$$

第三列用有序真实素数分拆数和完整的对数积分。固定 $A,B>0$。以下两种范围分别可用。

1. $H\le c_{B,d}\ell/\log\ell$，$0\le L\le B\log\ell$。
2. $H\le\ell^A$，$1\le e^L\le c_{A,d}\ell/(\log\ell)^2$。

两种范围内，若 $H,L\to\infty$ 且 $\log\log(3H)=o(L)$，则 (3) 成立。对 $L\le cH$ 还有 (2)，包括所有归一化的一维投影。各常数必要时取小。算术结论沿用本库真素数近似的前提及非有效性。对于第二列，端点之差的分母始终用同一个 $n$。

**范围 1。** 在[命中表耦合式 (4)](PRIME-HIT-COUPLING.md)中把逐项精度及失败概率都取为 $O(\ell^{-B'})$，$B'>(d+1)B+5$，相应取小窗长常数。由[增量过程第 2、4 节](GOLDBACH-INCREMENT-PROCESS.md)的任意对数负幂近似，同一结论对以上各列适用。三列与 $V$ 的段差都能做到 $O(H\ell^{-B'})$，故 (2) 只要把盒宽加倍并加上失败概率。算术向量的绝对值逐点至多 $\ell^{O(1)}$，模型向量有一致二阶矩。量化后在成功事件上，每个坐标相差有界，在失败事件上量化差的绝对一阶矩乘失败概率仍有界（用柯西不等式）。因此量化差的熵为 $O(1)$，两向量的量化熵之差同样是 $O(1)$。投影完全相同。

**范围 2。** 只对需要的频率比较特征函数，避开对整张命中表的要求。取 $Y=\ell^{C_1}$、$Q=P(Y)$，$C_1$ 足够大。由[局部近似第 2 节](TRIANGLE-LOCAL-MODEL.md)及增量过程的同一估计，算术向量可在一阶均值下用 $b_Q(n+h_a)-b_Q(n+h_{a-1})$ 替换，误差 $O(\ell^{-d-5})$。模型一侧由第 2 节也可作同样的替换。两边二阶矩一致有界，算术侧可用下述比较对截断和的二次多项式应用，再取足够大的 $C_1$ 使前述近似在二阶均值下也成立。

令 $F(n)$ 是若干个 $b_Q(n+h_a)$ 的系数有界线性组合，$\sigma=1/\log Y$。对任意实 $\xi$ 有

$$
\big|\mathbb E_n e^{i\xi F(n)}-\mathbb E_r e^{i\xi F(r)}\big|
 \ll |\mathcal J|^{-\sigma}\exp(C_2'|\xi|\log Y).\tag{7}
$$

确实将指数按次数展开，次数 $j$ 处每个约数元组 $q_1,\ldots,q_j$ 的项有周期至多 $\prod q_i$，其两种平均之差至多为上确界的常数倍乘 $\min(1,\prod q_i/|\mathcal J|)$。用 $\sigma$ 次幂控制此因子，$|\xi_q|\le q$，再用第 3 节的 $\sum\lambda_{Q,q}q^{1+\sigma}\ll\log Y$ 即得 (7)。这也给二次多项式的误差 $O(|\mathcal J|^{-\sigma}\log^2 Y)$。

在 $\|t\|_\infty\le C'e^L$ 内，选小 $c_{A,d}$ 可使 (7) 小于任意对数负幂。加上截断误差，特征函数相差 $O(\ell^{-d-4})$。代入第 5 节的正核积分便得 (2)。若在第二范围 $L>cH$，则 $H=O(\log\ell)$，已经落在第一范围。故两部分合起来给出所述熵结论。这里的比较只用于累积量，未给长达 $\ell^A$ 的逐项耦合。

**精度边界。** 任意固定 $b>0$ 取格宽 $(\log X)^{-b}$，第一范围可直接用。第二范围对 $b<1$ 可直接用。即使只知第二范围的精度，在 $b=1$ 时也可用相邻尺度间熵的差至多 $O_d(\log\log\ell)$ 得出同一熵渐近式。对 $b>1$ 的长段没有据此得出同样结果。
