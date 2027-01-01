# 筛过的分母使大筛常数增加多少

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-s)　·　[双边大筛与稀疏算术](../contents/2027-01-01.md#area-5)

2027-01-01 · [余数表的大筛输入](SPARSE-ARITHMETIC-RESIDUES.md) · [素数支撑系数与全部预算](SPARSE-ARITHMETIC-PRIME-CLASSES.md)

## 1　结论

令 $M$ 足够大，$M\le N\le M^{2-\delta}$，其中 $N$ 为整数，$0<\delta<1$ 固定，写 $D=N/M$。对 $\mathcal M\subset(M,2M]$ 中的整数，记 $\mathscr L(\mathcal M,N)$ 为所有复系数都满足下式时的最小常数，

$$
\sum_{m\in\mathcal M}\sum_{a\bmod m}^{*}
         \left|\sum_{n=1}^N c_n e(an/m)\right|^2
                     \le\mathscr L(\mathcal M,N)\sum_{n=1}^N |c_n|^2,
                 \qquad e(x)=\exp(2\pi i x).
$$

星号限于单位类。最简单的结论如下，取 $\mathcal M$ 为该段的全部素数，

$$
\boxed{\quad \mathscr L(\mathcal M,N)\asymp_\delta
       \frac{M^2}{\log M}\big(1+\log\log(3N/M)\big).\quad}           \tag{D1}
$$

下界可以只用取值 $0,1$ 的系数。取 $N\asymp M^{1+\eta}$、$0<\eta<1$ 固定，需要 $\log\log M$ 因子；取 $N\asymp M(\log M)^A$、$A>0$ 固定，只需要 $\log\log\log M$ 量级；取 $N\asymp M$，无需发散因子。

更一般地，固定正整数 $k$，令 $z=M^{\delta/(200(k+1))}$。每个素数 $p\le z$ 给出 $\nu_p\le k$ 个禁止余数 $\Omega_p$，允许空集，$\nu_p<p$。非空时假定包含 0，且 $\Omega_2=\{0\}$。$\mathcal M$ 可为避开全部这些余数的**任意**子集。写

$$
V(y)=\prod_{p\le\min(y,z)}(1-\nu_p/p),\quad
 V_b=\prod_{\substack{p\mid b\\p\le z}}(1-\nu_p/p),\quad
              R(D)=1/V(\log(3D)).
$$

则

$$
\boxed{\quad
       M|\mathcal M| R(D)
         \ \ll_{\delta,k}\ \mathscr L(\mathcal M,N)
         \ \ll_{\delta,k}\ M^2 V(z)R(D).\quad}                      \tag{D2}
$$

因此一旦 $|\mathcal M|\gg M V(z)$，上下界就确定了量级。若只问上界，禁止集不必包含零，也不必限奇数分母。对素数取 $\Omega_p=\{0\}$，由素数定理和 Mertens 乘积即得 (D1)。还可从该段素数中任取占固定正比例的子集，量级不变。

这也给出完全初等的一批其他精确例子。只在 $p\le Y\le c\log M$ 放入非空禁集，其余素数全放空集，取所有允许的分母。$c$ 足够小时总周期至多 $M^{1/2}$，取完整周期就有 $|\mathcal M|\asymp M V(z)$。若 $p>k$ 时在这段内每处恰禁 $k$ 个余数且包含 0，则

$$
\mathscr L(\mathcal M,N)\asymp_{\delta,k}
      M^2\left(\frac{\log(2+\min(Y,\log(3D)))}{\log(2+Y)}\right)^k .
$$

有限个小素数的禁集仍按假设选取。该例不依赖多个线性式同时取素数的下界。

## 2　下界只需要一个有足够多分母的同余类

取 $b_0$ 为所有 $p\le c\log(3D)$ 且 $\nu_p>0$ 的素数之积，并使 2 也在其中。$c$ 为小的绝对常数。由 $\sum_{p\le y}\log p\ll y$，可使 $b_0\le 8D$。乘入 2 的幂得到

$$
16D\le b<32D,\qquad 1/V_b\asymp_k R(D).
$$

第二式由两截点间的素数倒数和有界。$b<M$ 对大 $M$ 成立。所有分母在模 $b$ 的单位类中，只能占据 $bV_b$ 个类。选出其中一个类 $t$，包含至少 $|\mathcal M|/(bV_b)$ 个分母。取 $1\le u<b$ 满足 $ut\equiv-1\bmod b$。对每个这样的 $m$ 令 $a=(um+1)/b$。则 $1\le a<m$，$ab-um=1$，从而 $(a,m)=1$ 且

$$
\frac am=\frac ub+\frac1{bm}.                  \tag{D3}
$$

取 $c_n={\bf1}_{\|un/b\|_{\mathbb R/\mathbb Z}\le1/6}$。完整周期内至少固定比例为 1，且 $N/b\gg M$。对入选的 $n$，$n/(bm)\le1/16$。所以 $e(an/m)$ 的实部至少为 $\cos(2\pi(1/6+1/16))>0$。每个相应分数贡献 $\gg N^2$，而系数平方和至多为 $N$。得到

$$
\mathscr L(\mathcal M,N)\gg
                N|\mathcal M|/(bV_b)\gg_k M|\mathcal M|R(D).
$$

整个下界没有使用素数在模 $b$ 下等分布，$b$ 接近 $M^{1-\delta}$ 也可用。它与只在素数处非零的系数有很大差别。

## 3　算术级数中可取的分母个数

对任何模 $b$ 的类和任一长 $X$ 的实区间，设 $Y=X/b\gg M^{\delta/2}$。则其中的允许分母数至多

$$
O_{\delta,k}(Y V(z)/V_b).                       \tag{D4}
$$

类本身若在某个 $p\mid b$ 处违规就没有分母。对其余 $p$，写 $m=m_0+bj$，则 $j$ 仍避开 $\nu_p$ 个余数。这里给出上界筛的简证，以免需要任何稀疏集合的分布假设。

取 $Q=\lfloor\sqrt Y\rfloor$。仿照[素数对估计 (P13)](SPARSE-ARITHMETIC-CLASS-MATCHING.md)，对 $p\le z$、$p\nmid b$，将模 $p$ 的允许集的指示函数除以 $1-\nu_p/p$ 再减 1，记为 $F_p$。平均为零，均方为 $g_p=\nu_p/(p-\nu_p)$，在允许的 $j$ 上恒为 $g_p$。对这些素数组成的平方自由 $r\le Q$ 取乘积，Fourier 系数平方和为 $g(r)=\prod_{p\mid r}g_p$，只含既约分母 $r$。设实际有 $J$ 个允许的 $j$。在它们上面求和，再用柯西不等式和普通加法大筛，得

$$
J^2\sum_{r\le Q} g(r)\ll YJ.
$$

包括 $r=1$。全部 $r$ 的质量为 $V_b/V(z)$。按该质量归一化选择 $r$ 时，
$\mathbb E\log r\le k\sum_{p\le z}(\log p)/p\le k\log z+O_k(1)$，
小于 $(\log Q)/2$。故至少一半质量在 $r\le Q$。这就证明 (D4)。

## 4　任意小弧中有多少分数

对每个实数 $\alpha$，选既约 $u/b$，$1\le b\le B=\lfloor\sqrt N\rfloor$，$\beta=\alpha-u/b$ 满足 $|\beta|\le1/(bB)$。这是 Dirichlet 逼近。对 $m\in\mathcal M$ 以及与 $m$ 互素、满足 $|a/m-\alpha|\le1/N$ 的整数 $a$，写

$$
t=ba-um,\qquad 0<|t|\le J:=2b/D+2bM|\beta|.
$$

因 $b<M$，$t\ne0$。在每个给定的 $t$ 上，$um\equiv-t\bmod b$，且 $|t-bm\beta|\le 2b/D$，所以 $m$ 在单个余数类及长至多

$$
X=\min(M,4/(D|\beta|))
$$

的区间内。$\beta=0$ 取 $X=M$。有

$$
X/b\gg\sqrt{M/D}\ge M^{\delta/2},\qquad
                 J X/b\ll M/D.                                     \tag{D5}
$$

第一式用 $M/b\ge M/\sqrt N$ 与 $|\beta|\le1/(bB)$。第二式逐项用最小值的两边。每个 $t,m$ 至多确定一个 $a$，可用 (D4)。

* 若 $b\le D^2$，则 $1/V_b\ll_k R(D)$。事实上 $\log(3D)$ 以上整除 $b$ 的素数个数至多 $\log b/\log\log(3D)$，其倒数和有界。小 $D$ 直接调整常数。共有至多 $2J$ 个非零 $t$。
* 若 $b>D^2$，则 $J\ge 2\sqrt b$。此时必须在 $t$ 上再筛一次。对 $p\mid b$ 且 $p\le z$，$t$ 避开 $-u\Omega_p$。逐素数展开容斥，可能的 $t$ 至多

$$
2J V_b+O\left(\prod_{p\mid b,\ p\le z}(1+\nu_p)\right)
                                 \ll_k J V_b .
$$

  因 $(k+1)^{\omega(b)}\ll_k b^{1/4}$，$1/V_b\ll_k b^{1/8}$，这两条只须对充分大的素数逐因子比较。此处 $V_b$ 正好抵消 (D4) 的分母。

因此每条半径 $1/N$ 的弧内，至多有

$$
O_{\delta,k}\big(M V(z)R(D)/D\big)             \tag{D6}
$$

个分数。可将单位圆分成 $N$ 个等长半开区间，从每格每次取一个点，按格号分成至多三组，使同组相邻点间距至少 $1/N$，首尾按圆周处理。每组用普通加法大筛得 $O(N)\sum|c_n|^2$，再乘 (D6)，得到 (D2)。这也证明 (D6) 在 $|\mathcal M|\asymp MV(z)$ 时达到正确量级，因 (D3) 给出了同量级的一簇。

## 5　与已有结果的边界

[Baier 对稀疏模数大筛的研究](https://arxiv.org/pdf/math/0508417#page=3)给出了局部计数方法和 Wolke 估计的背景。[Iwaniec，2022 年，第 2338 页定理 1 与 2](https://ems.press/content/serial-article-files/39116#page=2)列出了 Wolke 的一般系数界，并对避开小素因子的支撑给出了更好的上界。该页还讨论了一般系数能否统一去掉 $\log\log Q$。取 $N\asymp M^{1+\eta}$，(D3) 的一簇分数就说明在这个范围不能去掉。另一方面，支撑在大素数上时可以用 Iwaniec 的定理 2，见[素数模数的余数表](SPARSE-ARITHMETIC-PRIME-CLASSES.md)。这里保留了长度 $N/M$ 以及各个禁集的影响。有限范围的检索不足以断言此下界或全部推导没有先例。
