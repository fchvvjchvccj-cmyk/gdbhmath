# 在同一个严格凸函数中安排多段不同的例外维数增长

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-t)　·　[02　例外斜率的维数增长](../INDEX.md#t02)

[数学资产库](../MATH-ASSETS.md) · [单一起始指数的构造](TILT-SPECTRUM.md) · [所有光滑函数的增长下界](TILT-GROWTH.md)

[前篇](TILT-SPECTRUM.md)得到从某个起始指数 $c$ 开始、斜率恰为 2 的维数曲线。现在让不同层采用不同的分母大小和公共部分。同一个函数就可以出现多次跳跃，甚至在整个开区间内连续地快于 2 增长。

## 1. 用一个紧集给出整条曲线

给定非空紧集

$$
\mathcal P\subset\{(c,a):0<c<1/2,\ 0\le a\le c\},
\qquad c_*=\min_{(c,a)\in\mathcal P}c.
$$

沿用[前篇](TILT-SPECTRUM.md)的取整读数和联合例外集 $E_\nu(f)$。存在固定的光滑、严格递增、严格凸函数 $f$，使所有 $0<\nu<1/2$ 同时满足

$$
\boxed{\begin{aligned}
\nu<c_* &\ \Longrightarrow\ E_\nu(f)=\varnothing,\\
\nu\ge c_* &\ \Longrightarrow\ 0\in E_\nu(f),\qquad
\dim_{\rm H}E_\nu(f)=
\max_{\substack{(c,a)\in\mathcal P\\ c\le\nu}}
\big(2(\nu-c)+a\big).
\end{aligned}} \tag{1}
$$

最坏一行的例外集在 $0<\nu<6/17$ 也满足同一公式。右侧最大值包含 $c=\nu$ 的项，这在跳跃点很重要。

**例子。** 取

$$
\mathcal P=\{(c,3c-1/2):1/5\le c\le1/4\}.
$$

这段上 $0\le3c-1/2\le c$。于是 $\nu<1/5$ 时没有例外，之后

$$
D(\nu)=
\begin{cases}
3\nu-1/2,&1/5\le\nu\le1/4,\\
2\nu-1/4,&1/4\le\nu<1/2 .
\end{cases}
$$

在第一段，离统一上界的差距 $2\nu-D(\nu)=1/2-\nu$ 连续严格下降。若只取有限个参数对，就得到若干斜率 2 的线段以及向上的跳跃。

## 2. 让每个参数对都在足够精细的层上出现

沿用前篇的 $T_n=2^{n!},L_n=T_{n-1}^{-1}$，每层选择 $(c_n,a_n)\in\mathcal P$。要求对每个 $(c,a)\in\mathcal P$，存在无穷多个 $n$ 使

$$
|c_n-c|+|a_n-a|=O(n^{-1/3}). \tag{2}
$$

在 $2^j\le n<2^{j+1}$ 这一批层中，将参数平面划为边长 $2^{-j/3}$ 的方格，在每个碰到 $\mathcal P$ 的格子里取一个属于 $\mathcal P$ 的点。共有 $O(2^{2j/3})$ 个，从充分大的 $j$ 起，每点可分配一层。未用层任取参数点即可。这是同一份安排，对不可数多个目标参数同时有效。

把前篇缩减分母用的 $\epsilon_n$ 改为 $n^{-1/4}$。若 $b_n=c_n-a_n\ge n^{-1/4}$，仍用共同部分 $A_n=2^{\lfloor a_n(1-\epsilon_n)\log_2 T_n\rfloor}$ 和可变素数

$$
P_n/(\log P_n)^2\le p\le P_n,\qquad P_n=T_n^{b_n(1-\epsilon_n)} .
$$

因 $\log P_n\ge (1-\epsilon_n)n^{-1/4}\log T_n$，前篇的素数计数仍远大于所需的 $\lceil(\log T_n)^{10}\rceil$。若 $b_n<n^{-1/4}$，直接把共同部分的指数改成 $c_n$，只用 $p=1$ 这一组。因而一致有

$$
A_n=T_n^{a_n+o(1)},\qquad D=A_n p=T_n^{c_n+o(1)}
\le T_n^{(1-\epsilon_n)c_n},\qquad \tau(D)\ll\log T_n.
$$

这里总分母至少为 $T_n^{c_*/2}$，所以[稀疏样本引理](RATIONAL-SHIFTS.md)可使用同一个正指数。每层的子区间数、按次序分配斜率、间隙上的光滑积分均与[前篇第 3、4 节](TILT-SPECTRUM.md)相同。证明光滑性只需子区间数和增量范围，未要求不同层重复相同的指数。由此得到一个固定函数。

## 3. 上界由紧性保证，不会多出中间层的参数

给定 $\nu<\mu<1/2$，取 $\delta>0$ 使 $\mu(1+\delta)<1/2$，再取 $0<\beta<c_*$。[前篇第 2 节](TILT-SPECTRUM.md)的必要条件仍须在无穷多个 $M=2^j,\eta=M^{-1/\mu}$ 上成立。按 $1/T_n\le\eta<L_n$ 分档。

* 对 $T_n^{-\beta}\le\eta<L_n^{1+\delta}$，所有网格的 $D^{-1}$ 都是 $o(\eta)$，局部间距估计统一排除这一段。
* 对 $\eta\ge L_n^{1+\delta}$，用 $k=n-1,\ r=1/T_k$。对 $\eta<T_n^{-\beta}$，用 $k=n,\ r=\eta$。两种情形都有 $\log M\asymp\log T_k$，$M^2 r\le T_k^{-\gamma}$，其中 $\gamma>0$ 不依赖层号。

[前篇第 5 节](TILT-SPECTRUM.md)只对单层逆推，故改用该层的 $c_k,a_k$ 即得必要条件和覆盖数

$$
M T_k^{-c_k+o(1)}\ge1,\qquad
\#\text{区间}\ll M^2 T_k^{a_k-2c_k+o(1)},\qquad
\text{半径}=8r .
$$

置 $u=\mu(1+\delta)$。两种情形均有 $M\le r^{-u}$，$r\ge1/T_k$，故非空档必有 $c_k\le u+o(1)$，覆盖数至多

$$
r^{-(2u+a_k-2c_k+o(1))}.
$$

这里用到了 $a_k-2c_k<0$，且两种情形下 $\log(1/r)\asymp\log T_k$。

若 $\nu<c_*$，只需取 $u<c_*$ 即排除全部充分大的档。否则令

$$
G(u)=\max_{(c,a)\in\mathcal P,\ c\le u}\{2u+a-2c\}.
$$

非空档的上式指数至多 $G(u)+o(1)$。如有固定正差距，取紧集内收敛子列，其极限满足 $c\le u$，与最大值矛盾。对任意 $s>G(u)$，覆盖区间长度的 $s$ 次方之和在尾部趋零，因为 $r$ 随 $j$ 至少按指数速度减小。再令 $u\downarrow\nu$，同一紧性论证给 $G(u)\to G(\nu)$。这一步不要求 $G$ 从左连续，因而允许跳跃。

## 4. 下界要保护正好在临界位置的参数

固定 $(c,a)\in\mathcal P$，$c\le\nu$，只用 (2) 对应的无穷多层。若

$$
\left|\theta-\frac{u}{A_n m}\right|\le 1/T_n,\qquad
1\le m\le 2T_n^{\nu-c},
$$

沿每个区间的祖先链相乘，得到直线近似的分母上界

$$
2 T_n^{\nu-c+(1-\epsilon_n)c_n+O(1/n)}
\le T_n^{\nu-(c_*/2)n^{-1/4}}
$$

对充分大 $n$ 成立。因为 $|c_n-c|=O(n^{-1/3})$ 比预留的 $c_n n^{-1/4}$ 小。这个余量足以吸收全部区间数。于是 [前篇第 7 节](TILT-SPECTRUM.md)给出每行同时集中。即使 $c=\nu$，$m=1$ 仍可用，特别 $\theta=0$ 得到保证。

分数中心的计数规模为

$$
V_n=A_n\lfloor T_n^{\nu-c}\rfloor^2=T_n^{a+2(\nu-c)+o(1)}
$$

沿所选子列成立。若极限指数为正，按[前篇第 8 节](TILT-SPECTRUM.md)逐层保留长 $1/T_n$ 的闭区间即可。具体地，$a>0$ 时共同分母与上一个所选层的区间长度之积趋于无穷。$a=0,\nu>c$ 时，放大 $A_n$ 倍后的每个父区间长度至少为原长，直接数分母在 $[\lfloor T_n^{\nu-c}\rfloor,2\lfloor T_n^{\nu-c}\rfloor)$ 的既约分数即可，主项与父区间长度乘 $V_n$ 同阶。任意两中心间距至少 $1/(4V_n)$。上一个所选层的对数规模至多是当前层的 $1/n$，所以跳过未选层仍满足质量分配和中间尺度估计。由此得到下界 $a+2(\nu-c)$。指数为零时直接用 $\theta=0$。取达到最大值的参数对，证明 (1)。

## 5. 可以直接指定一段连续曲线

在闭区间 $[u,v]\subset(0,1/2)$ 上任取连续不增函数 $h$，满足 $x\le h(x)\le2x$。将

$$
\mathcal P=\{(x,2x-h(x)):u\le x\le v\}
$$

代入 (1)。在 $[u,v]$ 内得到 $D(\nu)=2\nu-h(\nu)$，因为 $x\le\nu$ 中最小的 $h(x)$ 就是 $h(\nu)$。在 $u$ 之前例外集为空，$v$ 之后差距保持为 $h(v)$。例如 $h$ 可以光滑、分段线性，也可以连续而在稠密点不可微，只要满足给定的取值和单调条件。

这里 $h(x)\ge x$ 是这套参数化的限制。[普遍增长律](TILT-GROWTH.md)只要求非空以后差距 $2\nu-D(\nu)$ 非负且不增。本文没有证明所有可能的维数曲线都能由 (1) 得到。
