# 中心三角和在一个大跳跃左右各怎样变化

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-t)　·　[03　中心三角和的短区间振荡](../INDEX.md#t03)

2026-12-16 · [数学资产库](../MATH-ASSETS.md) · [总变差](TRIANGLE-VARIATION.md) · [余数类振荡](TRIANGLE-OSCILLATION.md) · [共同目标](PRIMORIAL-SIMULTANEOUS.md) · [例外因子](EXCEPTIONAL-CLASS-FACTOR.md)

**出发点。** [总变差篇第 2 节](TRIANGLE-VARIATION.md)给出某些偶数处的单步大跳跃。用新的分拆公式可以同时估计它左右两段的有符号变化。下文将大跳跃安排在许多小素数的公倍数上。离开该点 $j$ 步后，几乎所有小素数只看 $j$ 的整除性。这个事实使两个方向的累计变化有相同的主项。以下为纸面推导，未作 Lean 核验，未判断文献优先权。

## 1. 结论

设 $z(a)=\Lambda(a)-1$，$T(N)=\sum_{a,b\ge1,\ a+b\le N}z(a)z(b)$，$\Delta T(m)=T(m)-T(m-1)$。取[素数连乘模数篇](PRIMORIAL-SIMULTANEOUS.md)的参数

$$
D=\lfloor e^{\lambda\sqrt{\log X}}\rfloor,\qquad R=D^{1/1000},\quad
y=\tfrac12\log R,\quad W=\prod_{\substack{p\le y\\p\ne\ell}}p,\quad
K=\lfloor y\rfloor,\quad L_2=\log\log X.
$$

有例外特征时 $\ell$ 为其本原模数的最大素因子，无例外时不删素数。固定一个充分大的整数 $X$。在任意长 $H\ge X/R$ 的区间 $J\subseteq(X/2,X]$ 内，除去 $O(H/(W L_2))$ 个以外，所有 $W$ 的倍数 $n$ 同时满足

$$
\boxed{\Delta T(n)=\frac{e^\gamma}2 n L_2+O(n)}
\tag{1}
$$

以及对每个整数 $1\le k\le K$，

$$
\boxed{\begin{aligned}
T(n+k)-T(n)&=-\tfrac n2\log k+O\big(n\log^{2/3}(2k)\big),\\
T(n-1)-T(n-1-k)&=-\tfrac n2\log k+O\big(n\log^{2/3}(2k)\big).
\end{aligned}}
\tag{2}
$$

可取同一批中心 $n$ 同时满足[全部许可加数类的分拆渐近式](PRIMORIAL-SIMULTANEOUS.md)。具体地，

$$
T(n+k)-T(n-1-k)
=n\left(\frac{e^\gamma}2L_2-\log k\right)+O\big(n\log^{2/3}(2k)\big).
\tag{3}
$$

**连续同号大值。** 任取 $0<c<(e^\gamma-1)/4$。对于每个这样的 $n$，以下两条至少成立一条。

- 对所有 $m=n,\ldots,n+K$，有 $T(m)\ge c\,m\log\log m$。
- 对所有 $m=n-1-K,\ldots,n-1$，有 $T(m)\le-c\,m\log\log m$。

事实上，$T(n)$ 与 $-T(n-1)$ 至少有一个达到 $\Delta T(n)/2$，而 $\log K=L_2/2+O(1)$。由 (2) 知该侧最多损失 $nL_2/4+o(nL_2)$。删去离 $J$ 边界不足 $K+1$ 的中心只需舍弃 $O(1)$ 个倍数。又 $W>2K+2$，各中心对应的段互不相交。因此每个这样的 $J$ 中有 $\gg H/W$ 段连续同号大值，段长 $\asymp\sqrt{\log X}$，其中至少一半的段符号相同。无法由此预定是哪种符号。

## 2. 从区间分拆恢复全长增量

对 $m\ne0$ 记 $\mathfrak S(m)=\prod_p(1+(p\mathbf1_{p\mid m}-1)/(p-1)^2)$。奇数时取值为零。对偶数 $m\in(X/2,X]$，设 $B_m$ 为[共同目标公式 (1)](COMMON-GOLDBACH-TARGETS.md)中 $q=1$、$I=[1,m-1]$ 的平均。无例外特征时 $B_m=1$。奇数也约定 $B_m=1$。

在该篇的同一份例外集 $\mathcal E_0$ 以外，有

$$
\Delta T(m)=m\big(\mathfrak S(m)B_m-1\big)+O(XR^{-125}).
\tag{4}
$$

这里需要核对区间延长。该篇式 (3) 的傅里叶误差对所有区间同时成立。对 $I=[1,m-1]$，两端实幂仍在 $[0,1]$，各自变差仍至多 1，故该篇第 3 节的周期计算保持不变。保留 $\Lambda$ 的全部幂项便直接得到 $\sum_{a=1}^{m-1}\Lambda(a)\Lambda(m-a)$ 的主项，长度为 $m-2$。改成 $m$ 只花费 $O(\log\log X)$，因为 $B_m\le4$ 且 $\mathfrak S(m)\ll m/\varphi(m)\ll\log\log X$，见[筛重合篇](SIEVE-OVERLAP.md)。这里不需要端点处的正下界或素数对的去权。由

$$
\Delta T(m)=\sum_{a=1}^{m-1}\Lambda(a)\Lambda(m-a)-2\psi(m-1)+m-1
$$

及[傅里叶模型式 (3)](PRIME-FOURIER-MODEL.md)在模 1 的情形即可。奇数时至少一端为 2 的幂，卷积为 $O(\log^2 X)$，也得 (4)。

## 3. 选中心，再控制附近所有大素因子

从[素数连乘模数篇第 2 节](PRIMORIAL-SIMULTANEOUS.md)选出的好中心出发，取目标类 $0\bmod W$。对这些中心，$\ell\nmid n$（有例外特征时），且

$$
\mathfrak S(n)=\frac W{\varphi(W)}\mathfrak S^{(W)}(n)
=\frac{e^\gamma}2L_2+O(1).
$$

[例外因子篇式 (5)](EXCEPTIONAL-CLASS-FACTOR.md)只用实幂至多 1，故对全长区间仍给 $B_n=1+O(1/L_2)$。代入 (4) 即 (1)。

删去有邻点 $n+j$ 落在 $(X/2,X]$ 外或 $\mathcal E_0$ 内的中心，其中 $1\le |j|\le K$。这最多花费 $O(K+KXD^{-1/3})=o(H/(W L_2))$ 个。再记

$$
V(m)=\sum_{\substack{p>y\\p\mid m}}\frac1p .
$$

可以再删去 $O(H/(W L_2))$ 个中心，使剩余者满足

$$
\sum_{1\le |j|\le K}V(n+j)\le1.
\tag{5}
$$

事实上，先在 $J$ 中全部 $W$ 的倍数上平均。固定位移 $1\le |j|\le K$ 和素数 $p>y$，条件 $p\mid n+j$ 在 $W$ 的倍数中选出模 $pW$ 的一个类。于是左侧均值至多为常数乘

$$
K\left(\sum_{p>y}p^{-2}+\frac WH\sum_{p\le 2X}p^{-1}\right)
\ll \frac K{y\log y}+\frac{KW\log X}H\ll\frac1{L_2}.
$$

第一项由素数定理的上界 $\pi(t)\ll t/\log t$ 分倍区间求和。非负性给出所需例外数。所有额外删除条件都可以对整个尺度统一定义。

## 4. 把邻点的局部因子换成位移的局部因子

固定方向 $\sigma\in\{-1,1\}$，置 $m_j=n+\sigma j$，$1\le j\le k\le K$。记 $C_2=\prod_{p>2}(1-1/(p-1)^2)$。对偶数 $m$，

$$
\mathfrak S(m)=2C_2\prod_{\substack{p>2\\p\mid m}}\left(1+\frac1{p-2}\right).
$$

因 $W\mid n$，在 $p\le y$ 且 $p\ne\ell$ 的所有分量，$p\mid m_j$ 等价于 $p\mid j$。先暂不计 $p>y$ 的整除增益，保留常数 $2C_2$。被略去的乘积是 $1+O(V(m_j))$，这里用到 (5)。保留部分至多为常数乘 $j/\varphi(j)\ll \log\log(3k)$，因为至多有 $\ell$ 一个额外分量。因此这一替换的总误差为 $O(\log\log(3k))$，同时有 $\mathfrak S(m_j)\ll\log\log(3k)$。

若 $\ell\le y$ 确实被删去，还须比较 $\ell\mid m_j$ 和 $\ell\mid j$。对偶数 $j$ 把其余整除增益展开为

$$
\sum_{\substack{d\mid j\\(d,2\ell)=1}} w(d),\qquad
w(d)=\mu^2(d)\prod_{p\mid d}\frac1{p-2}\quad(d\text{ 为奇数}).
$$

在 $2d\mid j$ 的集合里，两种模 $\ell$ 条件各取一个类，计数差至多 1。因此求和后再取绝对值，误差至多

$$
\frac{2C_2}{\ell-2}\sum_{\substack{d\le k\\(d,2\ell)=1}}w(d)
\ll\frac{\log(2k)}{\ell}\ll1.
$$

这里 $\prod_{2<p\le k}(1+1/(p-2))\ll\log(2k)$，由 [Mertens 乘积公式](https://dms.umontreal.ca/~andrew/Courses/Chapter2.pdf#page=16)及绝对收敛的修正乘积可得。最后用 $\ell\gg L_2$。若 $\ell>y$，它已经归入 (5)。奇数 $j$ 两边均为零。综上，

$$
\sum_{j=1}^k\mathfrak S(m_j)=\sum_{j=1}^k\mathfrak S(j)+O(\log\log(3k)).
\tag{6}
$$

## 5. 邻点可能被例外素数整除

不能对每个 $m_j$ 都假设 $\ell\nmid m_j$。这里使用[例外因子篇式 (5)](EXCEPTIONAL-CLASS-FACTOR.md)的完整乘积。若有特征，写 $P=\prod_{p\mid s,\ p>2}p$、$a_p=1/(p-2)$，则

$$
|B_{m_j}-1|\le3F(m_j),\qquad
F(m)=\prod_{p\mid P}\big(a_p+(1-a_p)\mathbf1_{p\mid m}\big).
$$

把 $F$ 展开成 $\sum_{d\mid P}v_d\mathbf1_{d\mid m}$，其中 $v_d\ge0$ 且 $\sum v_d=1$。在任意连续 $k$ 个整数上各项的取整误差合计至多 1，从而

$$
\sum_{j=1}^k F(m_j)
\le 1+k\prod_{p\mid P}\left(a_p+\frac{1-a_p}{p}\right)
\ll 1+kP^{-3/4}.
$$

最后一步因单因子为 $O(1/p)$，充分大的 $p$ 上至多 $p^{-3/4}$，其余素数贡献绝对常数。由[例外因子篇式 (4)](EXCEPTIONAL-CLASS-FACTOR.md)与零点选择条件，$\sqrt s\log^3(2s)\gg\sqrt{\log X}$，故最终 $s\ge(\log X)^{3/4}$，而 $P\ge s/8$。因 $k\le K\ll\sqrt{\log X}$，上式为 $O(1)$。由第 4 节的逐点上界，可把 (6) 左侧换到 $\sum_{j\le k}\mathfrak S(m_j)B_{m_j}$，误差仍为 $O(\log\log(3k))$。无例外特征时这一步直接成立。

## 6. 取有符号的和

将 (4) 沿任一方向求和。用 $n$ 替换 $m_j$ 所花费的 $O(K^2\log\log(3K))$ 和累计误差 $O(KXR^{-125})$ 均为 $o(n)$。由 (6) 及第 5 节，

$$
\sum_{j=1}^k \Delta T(n+\sigma j)
=n\sum_{j=1}^k(\mathfrak S(j)-1)+O\big(n\log\log(3k)\big).
\tag{7}
$$

最后使用 [Friedlander–Goldston 的奇异级数平均公式，见 Goldston–Suriajaya 式 (1.2)、(1.7)](https://arxiv.org/pdf/2007.14616#page=2)，

$$
\sum_{j=1}^k\mathfrak S(j)=k-\tfrac12\log k+O\big(\log^{2/3}(2k)\big).
$$

$\sigma=1$ 时 (7) 左侧为 $T(n+k)-T(n)$，$\sigma=-1$ 时为 $T(n-1)-T(n-1-k)$。这证明 (2)。所用外部公式只估计确定性的局部乘积之和，未假设孪生素数猜想、零点对关联或黎曼猜想。

**边界。** (1) 至 (3) 给出同一批中心附近的差值。给整段 $T$ 同时加一个常数不会改变这些差值，因此还不能给出 $T(n)$ 的绝对位置，不能推出所有终点的 $O(n\log^2 n)$ 上界。

**后续推导（2026-12-16）。** [局部近似篇](TRIANGLE-LOCAL-MODEL.md)用类内最大误差的一阶矩控制整条路径。超过小素数截断点后，[Dickman 形状公式](DICKMAN-SAWTOOTH.md)给出对本篇第 6 节主项的修正。[长段篇](TRIANGLE-LONG-RUNS.md)由此将连续同号长度扩到任意固定的对数幂，常数随幂次改变。新论证调用 Siegel 定理，起算点非有效。
