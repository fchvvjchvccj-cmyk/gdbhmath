# 普通点的局部概率，哪些尺度会异常大

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-s)　·　[双边大筛与稀疏算术](../contents/2027-01-01.md#area-5)

2027-01-01 · [交换矩阵模型](SPARSE-ARITHMETIC-PROFILES.md) · [有限截断的信息量](SPARSE-ARITHMETIC-INFORMATION.md) · [窗口和](SPARSE-ARITHMETIC-WINDOWS.md)

[Zkik，V3，第 41 页问题 (vi)](https://zenodo.org/records/25835324/files/Zkik%20-%20main%20term%20window%20variance%20article%202%20v3%20EN.pdf#page=41)问典型点附近的局部行为。[Sehrawat，定理 3.3 和 3.21](https://arxiv.org/pdf/2603.11196#page=40)已经给出一类稀疏和的 Hausdorff 覆盖上界，以及若干基本算术比值的局部维数振荡。下面给出一个双向级数判据，可用于多位置的和、带符号的多项式以及联合输出。最后还证明在一维上接近最大局部维数的尺度以正频率出现。[联合维数篇](SPARSE-ARITHMETIC-RANK.md)将上极限推进到多行不同精度，给出可计算的秩和整段中间值的频率。

## 1　结论和例子

采用[总篇 (1)–(3)](SPARSE-ARITHMETIC-PROFILES.md)的单个分支，令 $W$ 是从初始列出发用所有系数矩阵任意次生成的空间。记 $d_{ir}$ 为 $d_i(t)$ 的 $t^r$ 系数。对类别 $i$，令

$$
\alpha_i=\min\{r\ge1:\ \ell_j(B_{ir}-d_{ir}1_d)W\ne0
                                          \text{ 对某个 }j\}.
$$

若没有这样的 $r$，这一类对任一读数均无影响，可直接删除。以下只计保留的类别，令 $R=\sum_i\rho_i>0$。$R$ 是普通点处的总强度，可能大于[最大区间定理](SPARSE-ARITHMETIC-PROFILES.md)的 $s$。用最大坐标范数取闭球，记

$$
I_t(y)=-\log\mu(B(y,e^{-t})),\qquad t_j=e^j,\quad j\ge1 .
$$

**异常大概率的判据。** 对预先给定的任意正数列 $h_j$，对 $\mu$ 几乎处处的 $y$，

$$
\boxed{\quad I_{t_j}(y)\le h_j\ \text{无穷多次}
       \quad\Longleftrightarrow\quad
                \sum_j\min\{1,(h_j/t_j)^R\}=\infty .\quad}             \tag{T1}
$$

每列有各自的零测例外。对任意常数倍的 $h_j$ 可同时成立，由可数逼近即得。因而比值 $I_{t_j}/h_j$ 的下极限在发散时为零，收敛时为正无穷。特别地，

$$
\limsup_{t\to\infty}
       \frac{\log(t/I_t(y))}{\log\log t}=\frac1R,\qquad
        \liminf_{t\to\infty}\frac{I_t(y)}t=0
                            \quad\text{几乎处处}.                    \tag{T2}
$$

**窗口和。** 在 [W1](SPARSE-ARITHMETIC-WINDOWS.md) 的 $S_H$ 中 $R=H$。各小素数分支都有同一 $R$，第 4 节说明如何合并。取 $h_j=e^j/(j^{1/H}(\log j)^\beta)$，$j\ge2$。那么一个随机中心在半径 $\exp(-e^j)$ 内的概率至少 $\exp(-h_j)$ 的尺度无穷多，当且仅当 $\beta\le1/H$。典型点的质量比任意固定的 $t^{-A}$ 衰减得快。全局最大值却是常数乘 $t^{-H}$。

**Hausdorff 量规。** 小半径写为 $r=e^{-t}$，用

$$
g_\beta(r)=\exp(-t/(\log t)^\beta),\qquad\beta>0 .
$$

当 $\beta\le 1/R$，存在满测集使 $\mathcal H^{g_\beta}=0$。当 $\beta>1/R$，任一正 $\mu$ 测度的 Borel 集都满足 $\mathcal H^{g_\beta}=\infty$。在临界幂下再除以 $(\log\log t)^\xi$ 时，同一分界落在 $\xi=1/R$。这里的除法作用在负指数的绝对值上。

**另一端。** 若输出为标量，且 $q(n)\ll1/n$，则

$$
\limsup_{t\to\infty} I_t(y)/t=1
                                \quad\text{几乎处处}.                 \tag{T3}
$$

任给 $\eta>0$，可以取某个 $A>1$ 使 $I_{A^j}(y)/A^j\ge1-\eta$ 的下自然密度为正，几乎处处成立。实际上第 5 节会在固定的几何序列上选取一个等差子列。

## 2　收敛方向，取出一个实际命中

每个有效类别固定一个见证行 $f_i=\ell_{j(i)}(B_{i\alpha_i}-d_{i\alpha_i}1_d)$。因为 $f_iW\ne0$，[概率证明第 4.1 节](SPARSE-ARITHMETIC-PROOF.md)中取出每类 $d$ 个变量的零集论证说明 $f_i X\ne0$ 几乎必然。以下可先限在

$$
\mathcal G_M=\{\|X\|\le M,\quad \min_i|f_i X|\ge1/M\},
$$

最后对整数 $M$ 取并集。在 $W$ 上，归一化后的该行满足

$$
\ell_{j(i)}M_i(u)x'
      =\ell_{j(i)}x'+u^{\alpha_i} f_i x'
                                    +O(u^{\alpha_i+1}\|x'\|).        \tag{T4}
$$

更低次系数对所有 $W$ 上的列消失。有理函数在零处解析，余项可微且求导后少一次幂。

若级数收敛，可将 $h_j$ 增到至少 $j^2$，仍然收敛，且 $h_j=o(t_j)$。取 $C\sigma>3$，$0<c<1/(1+\max_i\alpha_i)$。考虑某次命中满足

$$
C h_j<\log n\le c t_j.                       \tag{T5}
$$

对任意边长 $e^{-t_j}$ 的格盒，样本属于 $\mathcal G_M$，有这样的命中且落入该盒的概率一致为 $O_M(e^{-\sigma C h_j})$。在原配置中把这一次改为跳过。背景 $x'$ 和 $X$ 之差是 $O_M(1/n)$，故 $\|x'\|\le2M$，$|f_i x'|\ge1/(2M)$。对给定背景，(T4) 表明在整个候选段内该坐标严格单调，两个相邻整数候选的间距至少为常数乘 $\exp(-(\alpha_i+1)c t_j)$。于是每类至多一个整数，有界多个位置。用[概率换元 (17)](SPARSE-ARITHMETIC-PROOF.md)对背景积分，得到所述界。此处未要求所有背景都满足同一个导数下界。

若 $I_{t_j}(Y)\le h_j$，样本一定在某个质量至少 $3^{-b}e^{-h_j}$ 的格盒或其邻格中，$b$ 为输出维数。这样的格盒仅 $O_b(e^{h_j})$ 个。故在 (T5) 有命中且属于 $\mathcal G_M$ 的部分可求和。完全没有命中的概率由 (1) 和 $\sum q^2<\infty$ 得 $\ll(h_j/t_j)^R$，也可求和。第一 Borel–Cantelli 引理证明收敛方向。

## 3　发散方向，处理相互重叠的空档

可将 $h_j$ 截成至多 $t_j$，并只看 $h_j\ge j^2$ 的下标，仍有 $\sum p_j=\infty$，$p_j=(h_j/t_j)^R$。固定 $D>4/\sigma+2$，令

$$
Z_j=\sum_{\log n\le Dt_j,\ {\rm 命中}}\log n.
$$

对任意固定 $0<\delta<1$，

$$
\Pr(Z_j\le\delta h_j)\asymp_\delta p_j .       \tag{T6}
$$

上界因为 $(\delta h_j,Dt_j]$ 中不能有命中的对数位置。下界先排空 $(c_0\delta h_j,Dt_j]$，其概率为 $\asymp_\delta p_j$，$c_0>0$ 为充分小的固定数。较小位置独立，且
$\sum_{\log n\le u}q(n)\log n\ll u$，由 (1) 按 $\log n$ 的二进区间求和即得。Markov 不等式给出至少 $1/2$ 的条件概率。

记 $E_j=\{Z_j\le\delta h_j\}$。若 $i<j$ 且 $\delta h_j\ge Dt_i$，只用后段无命中的必要条件，得 $\Pr(E_i\cap E_j)\ll p_i p_j$。否则在 $(Dt_i,Dt_j]$ 内也不能有命中，得 $\Pr(E_i\cap E_j)\ll p_i e^{-R(j-i)}$。所以在任意下标段上，计数 $N=\sum{\bf1}_{E_j}$ 满足

$$
\mathbb E N^2\ll(\mathbb E N)^2+\mathbb E N .
$$

柯西不等式给出从任意起点往后至少一次成功的概率有统一正下界。让起点趋于无穷，得无穷多次成功的概率为正。事件 $\liminf Z_j/h_j\le\delta$ 不受有限坐标改变影响，因 $h_j\ge j^2$。Kolmogorov 零一律和任意小的 $\delta$ 给出下极限为零，几乎必然成立。这里并未假设不同尺度的空档独立。

若 $Z_j\le h_j/4$，所用前缀至多有 $O(e^{h_j/2})$ 种。因为用 $\prod n^{-2}$ 对全部有限标记表加权，总和至多 $\prod_{n\ge2}(1+m/n^2)^{O(1)}<\infty$。不要求位置本身是素数。前缀之后的尾和 $\sum_{\log n>Dt_j,\ {\rm 命中}}1/n$ 的期望为 $O(e^{-D\sigma t_j})$。由 Markov 不等式和 Borel–Cantelli 引理，几乎必然对充分大的 $j$，完整读数离前缀读数至多 $e^{-t_j}/3$，这里用到前缀乘积范数几乎必然有界。

以这些前缀的读数为中心、半径为 $e^{-t_j}/3$ 的球，如果某个球质量小于 $e^{-h_j}$，将它丢弃。丢弃球的总质量 $\ll e^{-h_j/2}$ 可求和。几乎必然有无穷多个尺度样本落在一个保留球中。以样本为心、半径 $e^{-t_j}$ 的球覆盖整个小球，所以 $I_{t_j}\le h_j$。至此证明 (T1)。

## 4　连续尺度、量规和混合

对于 $t\in[e^j,e^{j+1}]$，$I_t$ 单调，且 $t/(\log t)^\beta$ 在这一段中只差固定倍数。取 $h_j=t_j/j^\beta$，由 (T1) 即得 (T2)。临界幂再加 $\log j$ 的判据同理。注意 $\log(t/I_t)$ 的分母取 $\log\log t$。这里 $t$ 本身已经是半径倒数的对数。

在收敛侧，$\mu(B(y,r))/g_\beta(r)\to0$ 几乎处处。任给正测集和 $\epsilon>0$，可取其中至少一半质量的子集，使充分小的统一半径以下 $\mu(B(y,r))\le\epsilon g_\beta(r)$。每个覆盖集取一个在子集中的点，半径取该覆盖集的直径，由此得 Hausdorff 测度下界，令 $\epsilon\downarrow0$。发散侧，在满测集上这个比值上极限为无穷。任给 $M>0$，每点有任意小的球满足 $\mu(B)\ge M g_\beta(r)$。选两两不交的球，使五倍球覆盖这些点。因 $g_\beta(10r)\ll g_\beta(r)$，总覆盖代价 $O(1/M)$。令 $M\to\infty$。两个论证同样适用临界幂的对数修正。

若 $\mu=\sum_b\pi_b\mu_b$ 是有限或可数正概率混合，$\mu_b\ll\mu$。由欧氏空间中测度的微分定理，$\mu_b(B(y,r))/\mu(B(y,r))$ 在 $\mu_b$ 几乎处处收敛到有限正值。因此两种信息量在这些点上只差 $O_y(1)$。由 (T1) 的零或无穷下极限形式，同一 $R$ 的混合仍有全套断言。不同 $R$ 时逐分支使用。在任意正概率条件下看原读数的条件分布，亦可用同一论证。对有界重数的整数位置和实系数矩阵，第 2、3 节只用到自由空间判零和 (T4)，无需代数数高度界。

## 5　大局部维数以正频率出现

设为标量，取任一有效类别 $i$，记 $\alpha=\alpha_i$。令 $0<\eta<1$。可取有限多个常数 $0<u_l<v_l$，$1\le l\le h$，满足

$$
(\alpha+1)v_l<\alpha u_{l+1},\quad
    (\alpha+1)v_h<1,\quad
                         \sum_l u_l>1-\eta/2 .
$$

只在 $l<h$ 时用第一式。先从 $1/(\alpha+1)$ 向前按公比 $\alpha/(\alpha+1)$ 取足够多项，极限和为 1，再稍微缩小并拉开各项，最后加上足够小的正区间长度。

在 $\log n\in[u_l t,v_l t]$ 的每个区间内，要求恰有一个命中，且都是类别 $i$。记事件为 $E(t)$。由 (1) 概率趋于

$$
\prod_{l=1}^h \big((u_l/v_l)^R \rho_i\log(v_l/u_l)\big)>0 .
$$

这里每个因子含该区间的对数。取 $t=A^j$，$A>v_h/u_1$，这些事件独立，强大数律给出正频率。对任一预先选定的几何序列也可每隔固定步数取一次。

条件于事件和区间外的背景，各区间内的整数参数独立，最大单点概率 $O(e^{-u_l t})$，这里用 $q(n)\ll1/n$ 和有界重数。若背景列 $x'$ 满足 $\|x'\|\le2M$、$|f_i x'|\ge1/(2M)$，则任意两组不同的整数参数给出的读数相隔远大于 $e^{-t}$。看第一处不同的参数 $l$，之前的更新趋于单位阵。由 (T4) 该处差别至少是常数乘 $e^{-(\alpha+1)v_l t}$，之后的全部改动对标量的影响至多为 $O_M(e^{-\alpha u_{l+1}t})$，最后一处则没有后项。故给定这些条件，一个长 $4e^{-t}$ 的区间内的质量至多 $O_M(e^{-(1-\eta/2)t})$。

若 $I_t(Y)<(1-\eta)t$，样本只能落在 $O(e^{(1-\eta)t})$ 个格或其邻格中。与上述事件和好背景相交的概率在几何序列上可求和。实际样本中，只要 $E(t)$ 成立，删去这有限个命中后的背景随 $t\to\infty$ 趋近 $X$，所以几乎必然对某个 $M$ 最终满足好背景条件。这证明所说的正频率结论。一般上界只需将每个有界区间按 $e^{-j}$ 分格，其中质量小于 $e^{-(1+\eta)j}$ 的格的总质量可求和。再用 $I_t$ 在相邻整数 $t$ 之间的单调性并令 $\eta\downarrow0$，得到 (T3)。
