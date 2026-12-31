# 例外实零点怎样影响指定余数类里的素数分拆

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-e)　·　[19　共同目标与许可类](../INDEX.md#t19)

2026-12-16 · [数学资产库](../MATH-ASSETS.md) · [共同目标公式](COMMON-GOLDBACH-TARGETS.md) · [素数连乘模数](PRIMORIAL-SIMULTANEOUS.md) · [不重复用素数的选取](DISJOINT-PRIME-PAIRS.md)

**要解决的问题。** 加权主项为正，还要证明它足以压过加性误差。下文给出两种估计。小本原模数用实特征部分和，大本原模数用一个未被同余条件固定的素因子。两种估计都保留给定的完整模数。本文为纸面推导，未作 Lean 核验。

## 1. 可直接调用的结论

沿用[共同目标公式](COMMON-GOLDBACH-TARGETS.md)的 $D=\lfloor e^{\lambda\sqrt{\log X}}\rfloor$、$R=D^{1/1000}$，固定 $0<\eta<1/2$。令 $N(n;q,a,I)$ 计有序真实素数对 $p+p'=n$，其中 $p\in I$ 且 $p\equiv a\pmod q$。称 $(a(n-a),q)=1$ 的类为许可类。

对任意固定 $2<b<123$，存在一份偶数集 $\mathcal E_b(X)$，满足

$$
\#\mathcal E_b(X)\ll X R^{2-b}.
\tag{1}
$$

在 $X/2<n\le X$ 的每个偶数 $n\notin\mathcal E_b(X)$ 上，同时对全部 $q\le R$、全部许可类和全部长度 $h\ge X/R$ 的区间 $I\subseteq[\eta n,(1-\eta)n]$，有

$$
\boxed{\quad N(n;q,a,I)
\gg_{\eta,b}\frac{h q\,\mathfrak S^{(q)}(n)}{\varphi(q)^2 R^b\log^3 X}
\gg_{\eta,b}\frac{X}{R^{b+2}\log^3 X}.\quad}
\tag{2}
$$

这里 $\mathfrak S^{(q)}(n)=\prod_{p\nmid q}(1+(p\mathbf1_{p\mid n}-1)/(p-1)^2)\gg1$。例如 $b=8$ 时，一份 $O(XR^{-6})$ 的例外集即可换得每种选择下 $\gg_\eta XR^{-10}/\log^3 X$ 个分拆。增大 $b$ 可以缩小例外集，同时使保证的分拆数减少。

## 2. 用一个周期上的频率估计实零点到 1 的距离

只在[傅里叶模型](PRIME-FOURIER-MODEL.md)中出现例外实特征 $\chi$ 时考虑本节。其本原模数 $3\le s\le D$，$L(\beta,\chi)=0$，$1-c_2/\log D<\beta<1$。先证明

$$
\sup_v\left|\sum_{1\le d\le v}\chi(d)\right|\le U,\qquad
U\ll\sqrt s\log(2s),\qquad U\ge1.
\tag{3}
$$

对模 $s$ 的归一化傅里叶系数 $s^{-1}\sum_{u\bmod s}\chi(u)e(ju/s)$，若 $j$ 与 $s$ 不互素，加性特征经过模 $s/(s,j)$ 分解。由本原性，投影核上有使 $\chi$ 非平凡的单位，乘这个单位可知系数为零。其余 $\varphi(s)$ 个系数由单位换元知模相等。Parseval 给出模平方和为 $\varphi(s)/s$，故单个模为 $s^{-1/2}$。去掉整周期，在余下区间用几何级数绝对值界 $s/(2\min(j,s-j))$ 求和便得 (3)。这和[模型篇第 3 节](PRIME-FOURIER-MODEL.md)用单位群比较同分母的频率是同一个步骤。

置 $a(m)=\sum_{d\mid m}\chi(d)$。由各素数幂上的等比和，$a(m)\ge0$ 且 $a(j^2)\ge1$。对 $t>0$ 由绝对收敛有

$$
\sum_{m\ge1}a(m)e^{-mt}=\sum_{d\ge1}\frac{\chi(d)}{e^{dt}-1}
=\frac{L(1,\chi)}t+O(U).
$$

最后一步有明确误差。函数 $k(u)=1/u-1/(e^u-1)$ 从 $1/2$ 单调降到零，因为 $k'(u)=-1/u^2+1/(4\sinh^2(u/2))<0$。由 (3) 和分部求和，$\left|\sum_d\chi(d)k(dt)\right|\le U/2$，两项分开时按自然顺序取极限。取 $m_0=\lceil8U\rceil$、$t=m_0^{-2}$，只保留前 $m_0$ 个正平方就有 $L(1,\chi)/t\ge m_0/e-U/2$。于是

$$
L(1,\chi)\gg U^{-1}\gg\frac1{\sqrt s\log(2s)}.
$$

在 $\beta\le\sigma\le1$ 上有 $|L'(\sigma,\chi)|\ll\log^2(2s)$。确实，导数级数前 $s$ 项用 $s^{1-\sigma}\le e^{c_2}$。尾部对 $\log u/u^\sigma$ 分部求和，用部分和的平凡界 $s$ 得 $O(s^{1-\sigma}\log(2s))$。该函数从 $u\ge4$ 起单调递减，有限个小项无碍。同一估计也给出尾部一致收敛。由中值定理，

$$
1-\beta\gg\frac1{\sqrt s\,\log^3(2s)}.
\tag{4}
$$

记 $B$ 为[共同目标公式 (1)](COMMON-GOLDBACH-TARGETS.md)中的修正因子，即沿许可提升类和区间对两个因子的乘积取平均。对 $u=t$ 或 $n-t$，$t\in I$，有 $u\ge\eta X/2$。由 $\log^2(2s)\ll\log X$ 和 (4)，

$$
1-\chi(r)u^{\beta-1}\ \ge\ 1-u^{\beta-1}
\gg_\eta \min\{1,(1-\beta)\log X\}
\gg_\eta\frac1{\sqrt{s}\log(2s)}.
$$

故 $B\gg_\eta 1/(s\log^2(2s))$。特别地 $s\le R^b$ 时，$B\gg_\eta R^{-b}/\log X$。本节未用 Siegel 定理，也没有给出全部数值常数或起算点。

## 3. 一个未被固定的局部分量足以削弱修正

实原始特征的模数 $s$ 的奇数部分平方自由，且 $v_2(s)\le3$。对奇素数 $p$，从模 $p^j$ 的单位群约化到模 $p$ 的核为奇数阶，映到 $\{1,-1\}$ 只能平凡。对 2 的幂，每个模 8 等于 1 的单位都是平方。由模 8 起逐次提升，若已模 $2^k$ 解出奇平方根 $x$，在 $x$ 和 $x+2^{k-1}$ 中选一个便可匹配下一位。实特征在平方上平凡，结论随之成立。

取奇素数 $p\mid s$ 且 $p\nmid qn$。在模 $M=[s,q]$ 的许可提升中，模 $p$ 的分量可以独立遍历 $u\ne0,n$。局部特征 $\chi_p$ 为非主二次特征。两个一次项的和分别为 $-\chi_p(n)$，而乘积项满足

$$
\sum_{u\bmod p}\chi_p(u)\chi_p(n-u)=-\chi_p(-1).
$$

事实上 $u=n$ 的贡献为零，其余项换成 $v=u/(n-u)$ 后为 $\chi_p(v)$，恰少 $v=-1$。将 $B$ 中的乘积展开，三个非常数项的平均在此分量各至多 $1/(p-2)$，积分中的实幂至多为 1。由中国剩余定理，还可以在所有这样的分量同时平均，得到

$$
\boxed{\quad |B-1|\le 3\prod_{\substack{p\mid s,\ p>2\\p\nmid qn}}\frac1{p-2}.\quad}
\tag{5}
$$

特别地，只要存在一个这样的 $p\ge7$，就有 $B\ge2/5$。若 $p\mid n$，第二个一次项与第一个的乘积可能在全体单位上恒定，这解释了 (5) 中排除 $p\mid n$ 的必要性。

## 4. 一份例外集覆盖所有模数

先删去[共同目标公式 (2)](COMMON-GOLDBACH-TARGETS.md)的 $\mathcal E_0$，其大小为 $O(XD^{-1/3})$。无例外特征时 $B=1$。有特征且 $s\le R^b$ 时已经有第 2 节的下界。只在 $s>R^b$ 时再删去满足下式的偶数

$$
s\mid 120qn\quad\text{对某个整数 }1\le q\le R .
$$

对固定 $q$，这样的 $n$ 是 $s/(s,120q)$ 的倍数，不超过 $X(s,120q)/s$ 个。求和得 $O(XR^2/s)\ll XR^{2-b}$。因 $120=8\cdot3\cdot5$ 和第 3 节的模数结构，剩下的每个 $n$ 对每个 $q$ 都有一个 $p\ge7$ 可用 (5)。至此已证 (1)。

三种情况下 $B\gg_\eta R^{-b}/\log X$。又 $q/\varphi(q)^2\ge1/q$，故加权主项至少为常数乘 $XR^{-b-2}/\log X$。相对它，加性误差 $XD^{-1/8}=XR^{-125}$ 可忽略，正好用到 $b<123$。每个真实素数对的权至多 $\log^2 X$，得到 (2)。

**另一种取舍。** 若接受不能由此给出有效起算点的 [Siegel 定理，Strömbergsson 讲义定理 16.2](https://www2.math.uu.se/~ast10761/analtalt08/www_notes.pdf#page=232)，则任给固定 $0<\varepsilon<123$，取该定理的指数为 $\varepsilon/2000$，得 $1-\beta\gg_\varepsilon s^{-\varepsilon/2000}\ge R^{-\varepsilon/2}$。因此 $B\gg_{\eta,\varepsilon}R^{-\varepsilon}$，只删去原有 $\mathcal E_0$ 即有 $N\gg_{\eta,\varepsilon} XR^{-2-\varepsilon}/\log^2 X$。这条改进未用于 (1)、(2)。

## 5. 什么时候可以略去修正

有例外特征时写 $\ell=P^+(s)$ 为其本原模数的最大素因子。由 (4) 与 $1-\beta<c_2/\log D$ 可知 $\sqrt s\log^3(2s)\gg\sqrt{\log X}$，故最终 $s\ge(\log X)^{3/4}$。否则左侧至多为 $O((\log X)^{3/8}(\log\log X)^3)$。又 $s\mid8\prod_{p\le\ell}p$，由[余数类篇第 4 节所用的素数定理](RESIDUE-SAWTOOTH.md)有 $\log s\ll\ell$。于是

$$
\ell\gg\log\log X,\qquad
\ell\nmid qn\quad\Longrightarrow\quad B=1+O(1/\log\log X).
\tag{6}
$$

这给出了可直接用在[共同目标的渐近计数](PRIMORIAL-SIMULTANEOUS.md)里的误差。即使 $s$ 不大到能在第 4 节中舍掉其倍数，也可以在构造模数时预留这一个素因子。若要同时检查一段相邻目标，部分邻点可能被 $\ell$ 整除。[三角和邻点篇第 5 节](TRIANGLE-NEIGHBORS.md)用 (5) 中的整个乘积处理这种情况。
