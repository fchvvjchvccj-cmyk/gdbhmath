# 光滑函数取整的例外斜率集与 Hausdorff 维数增长

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-t)　·　[02　例外斜率的维数增长](../INDEX.md#t02)

[数学资产库](../MATH-ASSETS.md) · [临界指数的斜率判据](SLOPE-COST.md) · [达到增长下界的光滑严格凸函数](TILT-SPECTRUM.md) · [原始维数上界](EXCEPTIONAL-TILTS.md)

**摘要。** 固定一条光滑曲线，改变它的线性项。设 $0<\nu<\mu<1/2$。若模数不超过 $B^\nu$ 时已有一个斜率使联合分布在总变差下不能一致趋于均匀，把模数范围扩大到 $B^\mu$ 后，例外集的 Hausdorff 维数至少增加 $2(\mu-\nu)$。这个下界在要求每一行同时集中、再对可数多个平移取交后仍成立。证明的关键是对每一层都可能变化的集合做有理平移，并控制这些平移在各个尺度上的重叠。

## 1. 联合总变差与每一行同时集中

固定实函数 $f\in C^\infty[0,1]$。令 $B,q$ 为正整数，$q\le B$，$X$ 在 $\{0,\ldots,B-1\}$ 上均匀。写 $\mathbb T=\mathbb R/\mathbb Z$，$\mathbb Z_q=\mathbb Z/q\mathbb Z$。对 $\theta\in\mathbb T$ 选一个实数代表，仍记为 $\theta$，定义

$$
R=X\bmod q,\qquad Y=\lfloor B f(X/B)+\theta X\rfloor\bmod q,
\qquad P_{B,q,\theta}=\mathcal L(R,Y).
$$

给 $\theta$ 的实数代表加整数 $k$，只会在 $R=a$ 的行里把输出平移 $ka$。下列总变差和行集中条件都与代表的选择无关。对 $0<\nu<1/2$，令

$$
\begin{aligned}
J(B,q,\theta)
  &=\frac12\sum_{a,y\in\mathbb Z_q}
     \left|P_{B,q,\theta}(a,y)-q^{-2}\right|,\\
E_\nu
  &=\left\{\theta\in\mathbb T:
      \limsup_{B\to\infty}\ \max_{1\le q\le B^\nu}J(B,q,\theta)>0\right\},\\
D(\nu)&=\dim_{\mathrm H}E_\nu .
\end{aligned}
$$

**定理 1（增长律）。** 若 $0<\nu<\mu<1/2$ 且 $E_\nu\ne\varnothing$，则

$$
\boxed{D(\mu)\ge D(\nu)+2(\mu-\nu).} \tag{1}
$$

例如，若 $E_{1/5}$ 中只知道有一个参数，就已能推出 $D(1/3)\ge 4/15$。若知道 $D(1/5)=2/5$，则由统一上界 $D(\mu)\le2\mu$ 得 $D(1/3)=2/3$。

**更强的结论。** 记 $C_\mu$ 为满足以下条件的参数集。对每个这样的 $\theta$，存在常数 $b_\theta>0$ 和严格递增的整数列 $n_j$。取 $B_j=2^{n_j}$、$q_j=\lfloor B_j^\mu\rfloor$。在每行 $a\in\mathbb Z_{q_j}$ 可选输出集合 $S_{j,a}\subseteq\mathbb Z_{q_j}$，使得

$$
\max_a\frac{\#S_{j,a}}{q_j}\longrightarrow0,\qquad
\min_a\Pr_{B_j,q_j,\theta}(Y\in S_{j,a}\mid R=a)\ge b_\theta
\quad\text{对所有充分大的 }j.
$$

这里 $\Pr_{B,q,\theta}$ 表示上述读数的概率。各行共用同一子序列和正下界，格子集可以随行变化。联合事件 $\{(a,y):y\in S_{j,a}\}$ 的实际概率至少为 $b_\theta$，均匀乘积分布赋给它的概率趋于零。由总变差的事件刻画，$C_\mu\subseteq E_\mu$。

在定理 1 的假设下，任给一列 $\xi_i\in\mathbb T$，都有

$$
\boxed{\displaystyle
\dim_{\mathrm H}\bigcap_{i=1}^{\infty}(C_\mu+\xi_i)
\ \ge\ D(\nu)+2(\mu-\nu).} \tag{1a}
$$

也就是说，同一个 $\theta$ 可以让所有 $\theta-\xi_i$ 都满足行集中条件。不同的 $i$ 可以使用不同的子序列和正下界。该交集还含有稠密的 $G_\delta$ 集，尽管每个 $E_\mu+\xi_i$ 的 Lebesgue 测度都为零。取所有 $\xi_i=0$ 即得到 (1)。

**为什么要指定总变差。** 若改用最大单格绝对误差 $\max_{a,y}|P_{B,q,\theta}(a,y)-q^{-2}|$，取 $f=0$ 就会使 (1) 失效。对无理 $\theta$ 和固定 $q$，行 $X=qk+a$ 上的输出由 $\{k\theta+\theta a/q\}$ 落入哪一个等分格决定。由 [Weyl 均匀分布定理](https://math.mit.edu/~jerison/103/handouts/fseries3.pdf#page=9)，各行趋于均匀。对所有 $q\ge Q$，单格绝对误差至多 $1/Q+1/B$，因为单格概率至多为行概率。先令 $B\to\infty$ 再令 $Q\to\infty$ 即得一致收敛。对有理 $\theta=u/d$，固定 $q>d$，每行至多出现 $d$ 种输出，空格的误差为 $q^{-2}$。因此换用这种误差后，所有指数的例外集都是 $\mathbb Q/\mathbb Z$，非空而维数恒为零。

## 2. 把每一层集合沿有理网格平移

以下第 2 至 5 节独立于取整问题。在圆周 $\mathbb T$ 上取任意集合列 $A_n$，不要求可测。记 $\|x\|$ 为到最近整数的距离，弧长按全圆长 1 归一化。写 $B=2^n,\ \Delta=B^{-1}$，固定 $0<\beta<1/2$，令 $K=\lfloor B^\beta\rfloor$。定义开集

$$
U_n=\bigcup_{K\le l<2K}\ \bigcup_{j=0}^{l-1}
\{x:\operatorname{dist}(x,A_n+j/l)<2\Delta\}.
$$

空层对应 $U_n=\varnothing$。记 $\limsup_n A_n=\bigcap_{N\ge1}\bigcup_{n\ge N}A_n$，即无穷多次属于 $A_n$ 的点集。

**定理 2（逐层有理平移）。** 若 $\limsup_n A_n$ 非空，写 $d=\dim_{\rm H}(\limsup_n A_n)$，则对任意 $\xi_1,\xi_2,\ldots\in\mathbb T$，

$$
\boxed{\displaystyle
\dim_{\rm H}\bigcap_{i=1}^{\infty}\big((\limsup_n U_n)+\xi_i\big)
\ge\min(1,d+2\beta).} \tag{2}
$$

若 $d+2\beta>1$，这个交集有满 Lebesgue 测度。若 $d+2\beta=1$，交集可以是零测集。第 5.2 节证明这一区别，并给出 (2) 取等的例子。

取所有 $\xi_i=0$ 即得单个极限集的下界。每个点在这一档有约 $K^2$ 个不同的有理平移。证明要解决两件事。第一，不同点的平移可能重合或聚集。第二，原集合与有理网格必须在**同一层**配合。

后一要求使固定集合的和集论证难以直接使用。例如，依次列出第 1 级全部二进格、第 2 级全部二进格，依此类推，每格作为一个 $A_n$。此时 $\limsup_n A_n=\mathbb T$，但由于格长趋零，没有任何正维数的固定集合能整体包含在无穷多个 $A_n$ 中。下面只从每一层自身提取分布。

## 3. 先在足够多的层上造一个分散的概率分布

若 $d>0$，固定 $0<s<d$。存在无穷指标集 $\mathcal N$，对每个 $n\in\mathcal N$ 都能在 $A_n$ 上选出有限支撑的概率分布 $\lambda_n$，对任意弧 $I$ 满足

$$
\lambda_n(I)\le C n^2 |I|^s \qquad(\Delta\le |I|\le1). \tag{3}
$$

若 $d=0$，取 $s=0$，令 $\mathcal N=\{n:A_n\ne\varnothing\}$，在每个非空层选一个点赋予全部质量即可。极限集非空保证这样的层有无穷多个。

**有限树证明。** 设 $s>0$。用半开二进区间从第 0 级一直细分到第 $n$ 级。取覆盖 $A_n$ 所需的最小代价 $c_n$，其中每个节点 $I$ 的代价为 $|I|^s$。若充分大时总有 $c_n<n^{-2}$，合并 $n\ge N$ 的覆盖就能覆盖 $\limsup_n A_n$，总代价至多 $\sum_{n\ge N}n^{-2}$，最大格长至多 $N^{-2/s}$。这会给出 $\mathcal H^s(\limsup_n A_n)=0$，与 $s<d$ 矛盾。取 $\mathcal N=\{n:c_n\ge n^{-2}\}$。

固定 $n\in\mathcal N$。与 $A_n$ 相交的叶子容量取 $\Delta^s$，其余取零。若 $I$ 的两个子格为 $I_0,I_1$，递归地令

$$
c(I)=\min\{|I|^s,c(I_0)+c(I_1)\}.
$$

覆盖一个节点内的点时，可选整个节点，或分别覆盖两个子格，故根容量恰为 $c_n$。自根向下分配质量，每次都能使分给两个子格的总量等于父质量，且不超过各自容量。在每个有质量的叶子里选一个 $A_n$ 的点。除以 $c_n$ 后，每个格长 $r\ge\Delta$ 的二进格质量至多 $n^2r^s$。普通弧用至多两个长度不超过 $2|I|$ 的二进格覆盖，得 (3)。这是 [Frostman 引理的树方法](https://rutar.org/notes/subadditive_frostman.pdf#page=3)在有限深度上的应用。

## 4. 有理网格平均为什么能增加两倍指数

在 $n\in\mathcal N$ 上令

$$
\pi_K=\frac1K\sum_{l=K}^{2K-1}\frac1l\sum_{j=0}^{l-1}\delta_{j/l},
\qquad \sigma_n=\lambda_n*\pi_K .
$$

这是有限概率分布，所有支撑点都在 $U_n$ 的中心集合上。每个完整网格对弧长的误差至多 $2/K$，故任意弧都有

$$
\big|\sigma_n(I)-\operatorname{len}(I)\big|\le 2/K. \tag{4}
$$

这里 $\operatorname{len}(I)$ 表示弧长。

记 $\widehat{\lambda}(h)=\int e^{2\pi i h x}\,d\lambda(x)$。对 $0<|h|\le 4B$，完整网格只保留能被 $l$ 整除的频率，故

$$
|\widehat{\pi_K}(h)|=\frac{\#\{K\le l<2K:l\mid h\}}K
\le B^{-\beta+o(1)}. \tag{5}
$$

最后一步只用因子数为 $B^{o(1)}$。对任意 $\varepsilon>0$，充分大的素数 $p$ 有 $e+1\le2^e\le p^{\varepsilon e}$，有限个较小素数各付一个常数即可对任意 $e$ 成立。沿素因数分解相乘即得。用整除条件筛选频率再估计因子个数的做法可与 [Hambrook，第 8 至 9 节，特别是式 (8.2) 和引理 9.1](https://arxiv.org/pdf/1604.00411#page=18) 对照。

取长度 $r\in[\Delta,1/K]$ 的二进区间分割 $\mathcal I_r$。我们证明

$$
\sum_{I\in\mathcal I_r}\sigma_n(I)^2
\ll r+B^{-2\beta+o(1)} r^s. \tag{6}
$$

其中 $o(1)$ 对这些 $r$ 一致。令 $H=\lfloor1/(2r)\rfloor$，用非负的 Fejér 核

$$
F_H(x)=H^{-1}\left|\sum_{j=0}^{H-1}e^{2\pi i jx}\right|^2 .
$$

它的 Fourier 系数为 $(1-|h|/H)_+$。当 $K$ 充分大时，$H\asymp1/r$。对 $\|x\|\le r$ 有 $H\|x\|\le1/2$，由几何和公式得 $F_H(x)\gg1/r$。全局有 $F_H(x)\ll r^{-1}(1+\|x\|/r)^{-2}$。

同一格内两点距离至多 $r$。展开有限 Fourier 和，利用 $\widehat{\sigma_n}=\widehat{\lambda_n}\widehat{\pi_K}$、系数非负及 $H\le B/2$，得

$$
\begin{aligned}
\sum_{I\in\mathcal I_r}\sigma_n(I)^2
&\ll r\iint F_H(x-y)\,d\sigma_n(x)d\sigma_n(y)\\
&= r+r\sum_{0<|h|<H}(1-|h|/H)
     |\widehat{\lambda_n}(h)|^2|\widehat{\pi_K}(h)|^2\\
&\le r+rB^{-2\beta+o(1)}
    \iint F_H(x-y)\,d\lambda_n(x)d\lambda_n(y).
\end{aligned}
$$

固定 $x$，把 $y$ 按距 $x$ 至多 $r$ 和距离在 $[2^j r,2^{j+1}r)$ 的区域分开。由 (3)，内层积分至多
$C n^2 r^{s-1}\sum_{j\ge0}2^{j(s-2)}$。将 $n^2$ 吸收进 $B^{o(1)}$，得 (6)。有理网格将非零频率压低约 $K$ 倍，平方和便获得 $K^2$ 这一因子。

**平移后的一致性。** 对任意 $\xi\in\mathbb T$，令 $\sigma_{n,\xi}(I)=\sigma_n(I-\xi)$。式 (4) 对任意弧成立，平移又不改变 Fourier 系数的模，所以 (4)、(6) 对 $\sigma_{n,\xi}$ 仍成立，常数与 $\xi$ 无关。特别地，即使平移后的二进格与原分割不对齐，(6) 的核估计仍可直接使用。

## 5. 可数交的维数和测度

### 5.1 用一棵嵌套树处理可数多个平移

固定 $0<t'<t<\min(1,s+2\beta)$。将平移的下标按

$$
1,\quad 1,2,\quad 1,2,3,\quad 1,2,3,4,\quad\ldots
$$

排成序列 $i_1,i_2,\ldots$。构造的第 $m$ 步选一个新指标 $n_m\in\mathcal N$，使全部孩子都落在 $U_{n_m}+\xi_{i_m}$ 内。每个下标被处理无穷多次。

**删去过重的格子。** 在当前步骤写 $\xi=\xi_{i_m}$，暂取 $n\in\mathcal N$。对每个二进长度 $\Delta\le r\le1/K$，丢掉 $\sigma_{n,\xi}$ 质量大于 $r^t$ 的格子里的全部点。这样的格子质量 $p$ 满足 $p\le r^{-t}p^2$。由 (6)，丢弃的总质量至多

$$
C\sum_r\big(r^{1-t}+B^{-2\beta+o(1)}r^{s-t}\big)=o(1).
$$

第一项的和为 $O(K^{t-1})$。第二项若 $s<t$，最小尺度给出 $B^{t-s-2\beta+o(1)}$。若 $s\ge t$，至多 $n+1$ 个尺度共贡献 $B^{-2\beta+o(1)}$。剩余测度记为 $\sigma'$，不归一化。任一上述小格子的剩余质量至多 $r^t$。

**逐层分配质量。** 从质量 1 的单位区间开始。设上一步选了有限个长 $\ell$ 的闭二进区间，每个父区间 $P$ 的质量 $w_P\le\ell^{t'}$。记 $P^\circ_{\rm mid}$ 为中间一半的开区间。由 (4)，

$$
\sigma'(P^\circ_{\rm mid})\ge \ell/2-2/K-o(1)\ge\ell/4
$$

对所有父区间同时成立，只需在 $\mathcal N$ 中取充分大的 $n$。再要求 $\Delta<\ell/4$ 和 $1/K<\ell$。对每个长 $\Delta$ 的半开二进格 $J$，分给它的质量为

$$
w_P\,\frac{\sigma'(J\cap P^\circ_{\rm mid})}{\sigma'(P^\circ_{\rm mid})}.
$$

取分到正质量的格子闭包为孩子。闭包在父区间内部，且其每一点与格内选中的一个中心相距至多 $\Delta$，故整个闭包都在 $U_n+\xi$ 内。

**检查中间尺度。** 对 $P$ 内长 $r$ 的二进格，$\Delta\le r\le\ell$，其子孙分到的质量至多

$$
\begin{cases}
4w_P r^t/\ell,& r\le1/K,\\
12w_P r/\ell,& r>1/K.
\end{cases}
$$

第二行用到 (4) 给出的 $r+2/K\le3r$，故至多为 $12r^{t'}(r/\ell)^{1-t'}\le12r^{t'}$。第一行至多为 $4\ell^{t'-1}K^{-(t-t')}r^{t'}$。上一步的 $\ell$ 已固定，故可取 $n=n_m$ 大于此前全部指标，并同时满足前述条件与 $4\ell^{t'-1}K^{-(t-t')}\le1$。特别地，取 $r=\Delta$ 可知每个孩子的质量至多为 $\Delta^{t'}$，归纳中不会累积因子 12。

**取极限。** 按所分配的质量逐层随机选择孩子，嵌套区间的唯一交点给出概率分布 $\rho$。分配时按半开格归属，下一步只取中部，故相邻闭包的公共端点不会留下质量。每个二进长度都在相邻两步的长度之间，故 $\rho(I)\le12|I|^{t'}$ 对所有二进格成立，对普通弧也有 $\rho(I)\ll |I|^{t'}$。

每条路径的交点都在每个 $U_{n_m}+\xi_{i_m}$ 内。固定 $i$，取出 $i_m=i$ 的无穷多个步骤，便知该点属于 $(\limsup_n U_n)+\xi_i$。所以 (2) 左侧的交集承载 $\rho$。对它的任意弧覆盖 $\{I_j\}$ 有 $1\le\sum_j\rho(I_j)\ll\sum_j|I_j|^{t'}$，维数至少为 $t'$。让 $t',t$ 逼近 $\min(1,s+2\beta)$，若 $d>0$ 再令 $s\uparrow d$，即得 (2)。

### 5.2 何时能从满维数加强到满测度

**若 $d+2\beta>1$，交集满测度。** 选 $0<s<d$ 使 $s+2\beta>1$。由 (6) 在 $r=\Delta$ 处的估计，沿 $\mathcal N$ 有

$$
\sum_{J\in\mathcal I_\Delta}\sigma_n(J)^2
\ll \Delta+B^{-s-2\beta+o(1)}\ll\Delta.
$$

固定 $N$，令 $H=\mathbb T\setminus\bigcup_{n\ge N}U_n$。它是闭集。记 $H_k$ 为所有碰到 $H$ 的长 $2^{-k}$ 的二进格之并，则 $H_k\downarrow H$。固定 $k$，对 $n\ge\max(k,N)$，$H_k$ 内每个承载正质量的长 $\Delta$ 的格子都在 $U_n$ 内，因而在 $H_k\setminus H$ 内。这样的格子至多有 $|H_k\setminus H|/\Delta$ 个。由 Cauchy 不等式，

$$
\sigma_n(H_k)^2\le
\frac{|H_k\setminus H|}{\Delta}
\sum_{J\in\mathcal I_\Delta}\sigma_n(J)^2
\ll |H_k\setminus H|.
$$

因 $H_k$ 是固定的有限个格子之并，由 (4) 沿 $\mathcal N$ 令 $n\to\infty$ 得 $|H_k|^2\ll |H_k\setminus H|$，常数与 $k$ 无关。再令 $k\to\infty$ 得 $|H|=0$。这对每个尾部成立，所以 $\limsup_n U_n$ 满测度，可数个平移的交亦然。

**若 $0<d\le1-2\beta$，下界可取等。** 令所有 $A_n$ 都是同一个二进数字集合 $A$。规定前 $n$ 位允许自由选择的位数为

$$
m_n=\max_{0\le j\le n}\lfloor dj-2\log_2(j+1)\rfloor .
$$

这里 $m_0=0$，每步只增加 0 或 1，因为取整前的相邻增量小于 1。增量为 1 的那一位可选 0 或 1，其余位固定为 0。取整前的表达式最终递增且趋于无穷，故 $2^{m_n}\asymp 2^{nd}/(n+1)^2$。

集合 $A$ 由这些二进小数所表示的点组成。因 $d<1$，有无穷多位固定为 0，故不会出现以全 1 结尾的另一种展开。用 $2^{m_n}$ 个长 $2^{-n}$ 的格子即可覆盖 $A$。给自由位独立等概率赋值，每个允许的格子质量为 $2^{-m_n}\ll_s2^{-ns}$，对任意 $0<s<d$ 成立。由覆盖和质量估计，$\dim_{\mathrm H}A=d$。

每层平移数至多为 $\sum_{K\le l<2K}l\ll K^2$。把每个平移后的格子两边各扩张 $2\Delta$，覆盖 $U_n$ 的弧长的 $d+2\beta$ 次方和至多为

$$
C\,2^{m_n}K^2(5\Delta)^{d+2\beta}\ll(n+1)^{-2}.
$$

尾和趋于零，故 $\mathcal H^{d+2\beta}(\limsup_n U_n)=0$。与 (2) 合并，任意可数个平移的交集维数都恰为 $d+2\beta$。特别地，$d+2\beta=1$ 时交集满维而零测。若 $d=0$，取 $A_n=\{0\}$，对每个 $u>2\beta$ 求和 $\sum_n K^2(4\Delta)^u<\infty$，同样得到维数取等。

## 6. 从有理平移回到取整分布

### 6.1 用斜率代价识别例外

沿用[斜率判据](SLOPE-COST.md)的记号。令 $F$ 为所有二阶及以上导数都消失的点集，定义

$$
\begin{aligned}
F&=\{x\in[0,1]:f^{(j)}(x)=0\ \text{对所有 }j\ge2\},\\
H_B(t)&=\min_{d\in\mathbb Z,\ d\ge1}\big(d+B\|dt\|\big),\\
m_B(\theta,\alpha)&=
\big|\{x\in F:H_B(f'(x)+\theta)\le B^\alpha\}\big|.
\end{aligned}
$$

竖线表示 Lebesgue 测度。这里 $d$ 衡量有理近似的分母，$B\|dt\|$ 衡量累计漂移。证明需要[斜率判据第 2 至 4 节](SLOPE-COST.md)的两个方向。

* **必要条件。** 若 $\theta\in E_\nu$，则对每个 $\nu<\alpha<1/2$，有 $\limsup_n m_{2^n}(\theta,\alpha)>0$。这个方向用到[曲率非零部分的行平均估计](CURVED-ROWS.md)，也负责把任意整数 $B$ 的异常转到二次幂尺度。
* **充分条件。** 若 $0\le\gamma<\mu$，沿无穷多个 $B=2^n$ 有 $m_B(\theta,\gamma)\ge b>0$，取 $q=\lfloor B^\mu\rfloor$ 时每行都能用 $o(q)$ 个格子承载至少 $b-o(1)$ 的条件概率，误差对行一致。因此 $\theta\in C_\mu$，可取 $b_\theta=b/2$。

两个方向都留有严格的指数差。固定 $\nu<\alpha<\mu$，对 $b>0$ 设

$$
A_n(b)=\{\theta:m_{2^n}(\theta,\alpha)\ge b\}.
$$

由必要条件，对每个 $\theta\in E_\nu$ 都能取一个固定的 $k$，使 $1/k$ 严格小于相应的上极限。于是

$$
E_\nu\subseteq\bigcup_{k\ge1}\limsup_n A_n(1/k). \tag{7}
$$

### 6.2 同一判据也给出统一上界

对任意正整数 $l$、整数 $j$ 和实数 $v$，用使 $H_B(t)$ 取到最小值的 $d$，在左边试分母 $ld$，得到

$$
H_B(t+j/l+v)
\le ld+Bl\|dt\|+Bld|v|
\le l(1+B|v|)H_B(t). \tag{8}
$$

取 $B=2^n$，令 $V_n$ 是所有碰到 $A_n(b)$ 的长 $1/B$ 的半开二进格之并。由 (8) 取 $l=1$、$j=0$，每个 $\theta'\in V_n$ 都使测度至少为 $b$ 的 $x\in F$ 满足 $H_B(f'(x)+\theta')\le2B^\alpha$。

反过来固定 $x$，满足这一不等式的参数必须对某个 $1\le d\le2B^\alpha$ 有 $\|d(f'(x)+\theta')\|\le2B^{\alpha-1}$。圆周上的整数倍映射保持均匀测度，每个 $d$ 对应的参数测度至多为 $4B^{\alpha-1}$。交换积分得

$$
b|V_n|\le \int_F
  \big|\{\theta':H_B(f'(x)+\theta')\le2B^\alpha\}\big|\,dx
\le 8 B^{2\alpha-1}.
$$

故 $A_n(b)$ 至多需要 $8b^{-1}B^{2\alpha}$ 个长 $1/B$ 的格子。对 $u>2\alpha$，覆盖的 $u$ 次方和沿 $B=2^n$ 可求和，故 $\dim_{\mathrm H}\limsup_n A_n(b)\le2\alpha$。由 (7) 和 Hausdorff 维数的可数稳定性，令 $\alpha\downarrow\nu$，得到 [统一上界](EXCEPTIONAL-TILTS.md) $D(\nu)\le2\nu$。这个论证适用于每个 $0<\nu<1/2$。

### 6.3 用定理 2 证明定理 1

取 $0<\beta<\mu-\alpha$，再选 $\alpha+\beta<\gamma<\mu$。对固定的 $b=1/k$，将第 2 节的构造用于 $A_n(b)$，所得开集记为 $U_n(b)$。若 $\theta'\in U_n(b)$，则可写成

$$
\theta'=\theta+j/l+v\pmod1,\qquad
\theta\in A_n(b),\quad l<2B^\beta,\quad |v|<2/B.
$$

在原来那批测度至少为 $b$ 的点上，由 (8) 得

$$
H_B(f'(x)+\theta')\le 6B^{\alpha+\beta}\le B^\gamma
$$

对充分大的 $B$ 成立。因此 $m_B(\theta',\gamma)\ge b$。由充分条件，

$$
L_b:=\limsup_n U_n(b)\subseteq C_\mu. \tag{9}
$$

记 $A_b^*=\limsup_n A_n(b)$。由 (7) 和 $E_\nu\ne\varnothing$，至少一个 $A_{1/k}^*$ 非空，且

$$
D(\nu)\le\sup_{k:\,A_{1/k}^*\ne\varnothing}\dim_{\mathrm H} A_{1/k}^* .
$$

对每个非空的 $A_b^*$，由 (9) 和定理 2，

$$
\begin{aligned}
\dim_{\mathrm H}\bigcap_i(C_\mu+\xi_i)
&\ge \dim_{\mathrm H}\bigcap_i(L_b+\xi_i)\\
&\ge\min\{1,\dim_{\mathrm H} A_b^*+2\beta\}.
\end{aligned}
$$

先对这些 $k$ 取上确界，得到下界 $\min\{1,D(\nu)+2\beta\}$。这里无需某个固定 $k$ 取得上确界，$D(\nu)=0$ 时也只需一份非空极限集。由于 $D(\nu)+2\beta\le2\nu+2\beta<2\mu<1$，令 $\beta\uparrow\mu-\alpha$ 再令 $\alpha\downarrow\nu$，就得到 (1a) 和 (1)。

**稠密性与零测性。** 固定一份非空的 $A_b^*$。每个非空层 $U_n(b)$ 都包含一个间距 $1/K$ 的完整平移网格，且沿这些层 $K\to\infty$。故每个尾并 $\bigcup_{n\ge N}(U_n(b)+\xi_i)$ 都开且稠密。对所有 $(i,N)$ 取交，由 Baire 纲定理得到稠密的 $G_\delta$ 集 $\bigcap_i(L_b+\xi_i)$。另一方面 $D(\mu)\le2\mu<1$，故每个 $E_\mu+\xi_i$ 都是零测集。

## 7. 等号、跳跃与可数交的维数

**系数 2 最优。** 取 $f=0$。对每个 $\nu>0$，$\theta=0$ 时取固定的 $q=2$，输出恒为零，故在所讨论的范围内 $E_\nu$ 总非空。固定 $\mu$，在 (1a) 中令 $\nu\downarrow0$，再用 $C_\mu\subseteq E_\mu$ 和统一上界，得到

$$
\dim_{\mathrm H}\bigcap_i(C_\mu+\xi_i)=D(\mu)=2\mu .
$$

因此 (1) 与 (1a) 在这个例子中处处取等。即使要求 $f$ 光滑且严格凸，[分层斜率构造](TILT-SPECTRUM.md)也能在 $c\le\nu<1/2$ 上实现 $D(\nu)=2(\nu-c)+a$，其中 $0<c<1/2$、$0\le a\le c$。此时 $\nu<c$ 没有例外。取 $a=0$ 时 $E_c$ 非空而维数为零，说明这个边界情形不能省略。

**增长可以严格更快。** 由 (1)，一旦出现例外，差距 $2\nu-D(\nu)$ 就单调不增。[多组参数的构造](TILT-ENVELOPES.md)给出了一个光滑严格凸函数，在 $[1/5,1/4]$ 上满足 $D(\nu)=3\nu-1/2$，此后差距保持为 $1/4$。

**左连续点的精确公式。** 设有 $0<\nu_0<\mu$ 使 $E_{\nu_0}\ne\varnothing$。因为模数范围随指数增大而扩大，对 $\nu_0\le\nu<\mu$ 都有 $E_{\nu_0}\subseteq E_\nu\subseteq E_\mu$。令 $D(\mu-)=\sup_{0<\nu<\mu}D(\nu)$。在 (1a) 中令 $\nu\uparrow\mu$，再用交集包含于其中任一项，得

$$
D(\mu-)\le
\dim_{\mathrm H}\bigcap_i(C_\mu+\xi_i)
\le\dim_{\mathrm H}\bigcap_i(E_\mu+\xi_i)
\le D(\mu).
$$

因此在 $D$ 的每个左连续点，这两个交集的维数都恰为 $D(\mu)$。单调函数至多有可数多个跳跃点。上式本身不决定跳跃点处的交集维数。

**与首次例外指数的关系。** 令 $c_*=\inf(\{\nu\in(0,1/2):E_\nu\ne\varnothing\}\cup\{1/2\})$。[首次例外与维数](TILT-ONSET.md)将 (1) 的下界与两批有理邻域的交集上界结合，得到当 $E_\nu$ 非空且 $2\nu+c_*\le1$ 时，$2(\nu-c_*)\le D(\nu)\le2\nu-c_*$，两端均可达到。

## 8. 与已有结果的关系及另一种证明

### 8.1 固定集合时的经典和集估计

先看 $A_n=A$ 为非空紧集、所有 $\xi_i=0$ 的情形。令 $\tau=1/\beta-1>1$，

$$
W(\tau)=\{x\in\mathbb T:\|lx\|<l^{-\tau}
\ \text{对无穷多个正整数 }l\text{ 成立}\}.
$$

此时 $A+W(\tau)\subseteq\limsup_n U_n$。事实上，写 $K_n=\lfloor2^{n\beta}\rfloor$，对每个充分大的逼近分母 $l$，取满足 $K_n\le l$ 的最大 $n$。因 $K_{n+1}/K_n\to2^\beta<2$，有 $K_n\le l<2K_n$，且到相应分数的距离小于 $l^{-1/\beta}\le K_n^{-1/\beta}<2\cdot2^{-n}$。

由 [Beresnevich 与 Velani 综述中的 Jarník–Besicovitch–Kaufman 定理，定理 9](https://arxiv.org/pdf/2509.05687#page=16)，$W(\tau)$ 的 Hausdorff 维数与 Fourier 维数都等于 $2/(1+\tau)=2\beta$。在 [Fraser 的和集估计，推论 6.5](https://link.springer.com/article/10.1007/s00208-024-02843-7) 中取 $\lambda=0$，得到

$$
\dim_{\mathrm H}(A+W(\tau))\ge\min(1,\dim_{\mathrm H} A+2\beta).
$$

这里可先取 $[0,1)$ 内的 Borel 代表集，在实线上应用估计，再把和集按整数部分分段平移回圆周，维数不变。若两维数之和大于 1，该推论还给出正 Lebesgue 测度。

当 $A_n$ 逐层变化时，一个点落入 $A_n$ 的层与另一个点获得良好有理逼近的层可能错开。第 3 至 4 节在同一层上构造 $\lambda_n$ 与 $\pi_K$ 并估计卷积，第 5 节利用这些估计处理可数交。这是本文相对固定和集推导所需的额外步骤。上述文献对照不判定一般命题的发表优先权。

### 8.2 用 Persson 的能量判据另证式 (2)

[Persson 的引理 2.1 及第 2 节的大交集性质](https://arxiv.org/pdf/1911.10399#page=3)给出如下判据。设圆周上的开集 $V_j$ 各承载一个绝对连续的概率测度 $\eta_j$。若对每个固定的正长度弧 $I$ 有 $\eta_j(I)\to |I|$，且对某个 $0<u<1$ 有

$$
\sup_j I_u(\eta_j)<\infty,\qquad
I_u(\eta)=\iint\|x-y\|^{-u}\,d\eta(x)d\eta(y),
$$

则 $\limsup_j V_j$ 属于 Falconer 的大交集类 $\mathcal G^u(\mathbb T)$。这里仅用该类的两条性质，即每个成员维数至少为 $u$，可数个成员的交仍属该类。

固定 $0<u<t<\min(1,s+2\beta)$，沿第 3 节的无穷指标集 $\mathcal N$ 取层。原测度 $\sigma_n$ 有原子，其正阶能量无穷大。把每个长 $\Delta$ 的半开二进格 $J$ 上的质量均匀摊在该格，定义

$$
d\eta_n(x)=\sum_{J\in\mathcal I_\Delta}
    \frac{\sigma_n(J)}{\Delta}\,\mathbf 1_J(x)\,dx .
$$

每个有质量的格子的闭包都在 $U_n$ 内。质量移动距离至多 $\Delta$，用 (4) 分别估计弧 $I$ 向外、向内移动端点 $\Delta$ 后的质量，得 $\eta_n(I)=|I|+O(\Delta+1/K)$。

记 $S_n(r)=\sum_{I\in\mathcal I_r}\eta_n(I)^2$。对所有二进长度 $0<r\le1$，一致有 $S_n(r)\ll r^t$。

* $r>1/K$ 时，格子质量由 (4) 控制在 $3r$ 以内，故平方和至多为 $3r$。
* $\Delta\le r\le1/K$ 时，摊开前后格子质量不变。式 (6) 除以 $r^t$ 后，第二项至多为 $B^{-2\beta+\max(t-s,0)+o(1)}$，由 $t<s+2\beta$ 得界。
* $r<\Delta$ 时，每个最细格内密度恒定，故 $S_n(r)=(r/\Delta)S_n(\Delta)\ll r\Delta^{t-1}\le r^t$。

距离小于 $r$ 的点对只落在同格或相邻格里，首尾格也视为相邻。由 $2ab\le a^2+b^2$，这些点对的乘积测度至多为 $3S_n(r)$。对距离按二倍尺度求和得

$$
I_u(\eta_n)\ll_u\sum_{h\ge0}2^{hu}S_n(2^{-h})
\ll_u\sum_{h\ge0}2^{-h(t-u)}<\infty ,
$$

上界与 $n$ 无关。对每个 $i$，把开集和测度一起平移 $\xi_i$，弧长条件和能量界保持成立。由判据，$\limsup_{n\in\mathcal N}(U_n+\xi_i)$ 属于 $\mathcal G^u(\mathbb T)$。先对 $i$ 取可数交，再用子列极限集包含于全列极限集，得到 (2) 左侧至少为 $u$。按第 5.1 节取极限即得 (2)。这个证明还说明，对每个 $0<u<\min(1,d+2\beta)$，(2) 中的交集含有一个 $\mathcal G^u(\mathbb T)$ 成员。
