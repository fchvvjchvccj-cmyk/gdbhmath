# 平方自由数上的周期权以及三种级数同时为零

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-p)　·　[递推、格点计数与周期级数](../contents/new-notes.md#group-2)

[总览](PAIR-METHODS.md) · [有限表判据](PAIR-TILES.md) · [仅取有限种互素条件](PAIR-EXCLUSIONS.md) · [减小周期的构造](PAIR-AMPLITUDES.md)

## 1. 从研究台证明出发

研究台 [`TZPS.sqfHarmonic_approx`](https://github.com/CGandGameEngineLearner/goldbach-proofs/blob/1b881c75768ac3d294ec63e5df651510c890416c/lean/Conjectures/Goldbach/R32TaoZieglerPartialSumsets/HarmonicSquarefree.lean) 对每个 $W\ge1$ 给出

$$
S_W(X)=\sum_{\substack{n\le X\\(n,W)=1}}\frac{\mu^2(n)}{\varphi(n)}
 =\frac{\varphi(W)}W\log X+O_W(1).
$$

这里 $\mu$ 是 Möbius 函数。以下先把研究台的核接到任意周期权上，再反过来构造**对每个奇数 $W$ 同时成立**的消失关系。无周期权时的显式常数项和平方根级误差早有文献，[Helfgott 第 6 章命题 6.1](https://webusers.imj-prg.fr/~harald.helfgott/anglais/PartII.pdf#page=5)引述 Ramaré 与 Akhilesh 的结果，那里还有更细的数值常数。下文不把无权估计或卷积方法列作原创。

**定理 R。** 记 $J(W)=\prod_{p\mid W}(1+p^{-1/2})$，所有乘积中的 $p$ 都表示素数。若 $g$ 是 $N$ 周期复序列、$M=\|g\|_\infty$，则对每个 $X\ge1$ 有

$$
S_{g,W}(X)=\sum_{\substack{n\le X\\(n,W)=1}}\frac{\mu^2(n)g(n)}{\varphi(n)}
 =A\log X+C+O\left(\frac{NMJ(W)}{\sqrt X}\right), \tag{1}
$$

其中隐含常数绝对。主项系数可由有限表精确计算，常数项有绝对收敛公式。若 $g=1$，

$$
S_W(X)=\frac{\varphi(W)}W\left(
 \log X+\gamma+\sum_{p\mid W}\frac{\log p}{p-1}
       +\sum_{p\nmid W}\frac{\log p}{p(p-1)}
 \right)+O\left(\frac{J(W)}{\sqrt X}\right). \tag{2}
$$

### 核的一次绝对矩

取研究台的 `TZPS.hConv`，记为 $h_W$。它是积性函数，$h_W(1)=1$。若 $p\nmid W$，有 $h_W(p)=1/(p(p-1))$，$h_W(p^2)=-h_W(p)$。其余正素数幂全为零。关键界是

$$
\sum_{n\le X} n|h_W(n)|\ \le\ C_0\sqrt X \tag{3}
$$

对所有 $W$ 一致。直接在素数处估计 $\sum \sqrt n\,|h_W(n)|$ 会在 $p^2$ 项累加约 $1/p$，得不到这个端点。

写非零项 $n=ae^2$，$a,e$ 互素且各自平方自由。此时

$$
n|h_W(n)|=\frac1{\varphi(a)}\frac{e}{\varphi(e)}
   =\frac1{\varphi(a)}\sum_{t\mid e}\frac1{\varphi(t)} .
$$

固定 $a,t$ 后，剩下的 $e/t$ 至多有 $\sqrt X/(t\sqrt a)$ 种。放宽互素限制，保留 $a,t$ 平方自由，故 $C_0$ 可取

$$
\prod_p\left(1+\frac1{(p-1)\sqrt p}\right)
         \left(1+\frac1{(p-1)p}\right)<\infty.
$$

`KernelSquare.moment`直接读入该研究台定义，在 Lean 中证明 (3)，取稍松的 $C_0=\exp(4\sum_{n\ge1}n^{-3/2})$。`split` 展开平方部分，`count` 数剩余平方，`point` 和 `finite_bound` 在有限素数集上扩大求和，`product_bound` 统一控制乘积。这里不假定官库的无权近似式就能给出周期权误差。

### 主项与常数

令 $k_W=h_W*(\mathbf1_{d\mid W}\mu(d)/d)$，星号表示 Dirichlet 卷积。由[研究台 `sum_divisors_hConv`](https://github.com/CGandGameEngineLearner/goldbach-proofs/blob/1b881c75768ac3d294ec63e5df651510c890416c/lean/Conjectures/Goldbach/R32TaoZieglerPartialSumsets/HarmonicSquarefree.lean)或直接按素数幂核对，

$$
\mathbf1_{(n,W)=1}\frac{\mu^2(n)}{\varphi(n)}
 =\sum_{b\mid n}\frac{k_W(b)}{n/b}.
$$

在 $p\mid W$ 处，新核只有 $k_W(p)=-1/p$。由 (3) 先固定 $d\mid W$，得到 $\sum_{b\le X} b|k_W(b)|\le C_0\sqrt X\sum_{d\mid W}\mu^2(d)/\sqrt d=C_0J(W)\sqrt X$。再按 $(2^jX,2^{j+1}X]$ 分段，

$$
\sum_{b>X}|k_W(b)|\big(1+\log(b/X)\big)\ll J(W)X^{-1/2}. \tag{4}
$$

用[研究台的周期调和常数](PAIR-DIGAMMA.md)记

$$
m_b=N^{-1}\sum_{r=1}^Ng(br),\qquad
 c_b=-N^{-1}\sum_{r=1}^Ng(br)\psi(r/N).
$$

对每个 $Y\ge1$，$\sum_{a\le Y} g(ba)/a=m_b\log Y+c_b+O(NM/Y)$，且 $|c_b|\ll NM$。减去均值后分部求和即得余项，常数可按余类用双伽马级数算出。把 $Y=X/b$ 代入有限卷积，(3) 的新核版本控制有限误差，(4) 控制补齐无穷和的尾项。故 (1) 中

$$
A=\sum_{b\ge1}k_W(b)m_b,\qquad
 C=\sum_{b\ge1}k_W(b)(c_b-m_b\log b). \tag{5}
$$

$A$ 只需遍历 $b\mid\mathrm{rad}(N)^2$，再乘 $\prod_{p\mid W,\ p\nmid N}(1-1/p)$。这是因为与 $N$ 互素的乘数不改变 $m_b$，而其余外部素数处 $k_W$ 的局部和为一。取 $g=1$，$\sum_b k_W(b)=\varphi(W)/W$，$\sum_b k_W(b)\log b$ 由逐个素数的对数矩给出，得 (2)。其中括号内两个素数和等于 $\sum_p\log p/(p(p-1))+\sum_{p\mid W}\log p/p$，与文献的写法一致。

## 2. 每个 96 的倍数上同时等分

先看两种权。**每个正的 $96\mid N$ 都有至少 $N/2688$ 个独立变号组。** 对应最小周期是 $N$，普通调和和为零。对所有奇数 $q,W>0$，每个选择 $F$ 均有

$$
S_{F(q\cdot),W}(X)\ll N\|F\|_\infty J(W)/\sqrt X. \tag{6}
$$

因此取正号和负号的平方自由数，在任一奇数互素条件下都各自达到 $S_W(X)/2+O(NJ(W)/\sqrt X)$，包括常数项的一半。可允许任意非零复权代替分组符号，保留 (6) 和最小周期。普通和还对 $(q,6)=1$ 的抽取成立。

取[定理 M](PAIR-CUBES.md)在 $N/2$ 上生成的 $f$，定义

$$
F(x)=f(x)\quad(x\text{ 奇}),\qquad
 F(2x)=(-1)^x f(x). \tag{7}
$$

奇数上的 $f$ 在每个固定的奇部余类上，沿二的幂次坐标平均为零。确实那里取的是 $K+U-V$ 的最高位，$U$ 对称且非零。每组可由两种选择作差单独验证。于是仅保留奇数位置的 $f_o$ 有收敛的调和和。有限和恒等式

$$
H_X(F)=H_X(f_o)-H_{\lfloor X/2\rfloor}(f_o)+\tfrac12 H_{\lfloor X/2\rfloor}(f)
$$

给出普通零和。对 $(q,6)=1$，前两项仍抵消，最后一项用[定理 O 的应用](PAIR-DILATIONS.md)。$N$ 为周期。若 $N/p$ 也是周期，因 $4\mid N/p$，取偶数位置后 $f$ 有周期 $N/(2p)$，矛盾。

对每个奇平方自由数 $u$ 有 $\varphi(2u)=\varphi(u)$，两个符号相反。在互素条件 $W$ 为奇数时，(6) 的左边恰为

$$
\sum_{\substack{X/2<u\le X,\ u\ {\rm odd}\\(u,W)=1}}
 \frac{\mu^2(u) f(qu)}{\varphi(u)} . \tag{8}
$$

这就是 (1) 中用 $g(n)=f_o(qn)$ 取两个端点之差。用该 $g$ 时主项 $A$ 为零。偶乘数处 $m_b=0$，奇乘数处同样为零，因为固定奇部后，乘 $bq$ 仍置换二进单位。故得 (6)，小 $X$ 调整常数即可。这里没有假设 $q$ 与奇部互素。

## 3. 加上第三种权后的精确条件

**定理 S。** 令 $Q>1$ 为奇平方自由数。以下两条等价。

1. $Q$ 是 Zumkeller 数，即它的正因子可以等分成两组。
2. 有周期全符号 $F$，对每个 $(q,2Q)=1$ 和所有奇数 $W\ge1$ 同时有

$$
\sum_{n\ge1}\frac{F(qn)}n=
 \sum_{n\ge1}\frac{\mu^2(n)F(qn)}n=
 \sum_{\substack{n\ge1\\(n,W)=1}}\frac{\mu^2(n)F(qn)}{\varphi(n)}=0. \tag{9}
$$

[后续定理](PAIR-AMPLITUDES.md)将正向的周期加强为奇部恰为 $Q$。[有限互素条件](PAIR-EXCLUSIONS.md)还能在第三式中消掉对 $q$ 的全称要求。

**必要性。** 沿用[定理 P、Q](PAIR-TILES.md)，$E$ 为 $2Q$ 的因子集。第二式对应 $E$ 的指示行，外部是通常的平方自由筛。对第三式先取所有 $W\mid Q$，局部权为

$$
w_W(e)=\mathbf1_{e\mid 2Q}\mathbf1_{(e,W)=1}\, e/\varphi(e).
$$

外部核为 $h_{2Q}$，用 $1/n$ 作基础权时就是再乘 $\sum_{b\mid n} b h_{2Q}(b)$。其绝对和除去首项小于一。确实

$$
\sum_{p\ge3}\frac{2}{p(p-1)}
 \ \le\ \sum_{j\ge1}\frac{2}{2j(2j+1)}
 =2(1-\log2)<\log2
$$

（$\log2>2/3$ 由严格凸性积分即得）。局部绝对和乘积小于 2。故定理 Q 的逆向适用。对这些局部行使用同一个 $q$ 剥去周期中的外部素因子，由 Okada 的单位 1 列得到同一组 $\delta_e=\pm1$。具体有

$$
\sum_{e\mid 2Q}\frac{\delta_e}{e}=0,\qquad
 \sum_{\substack{d\mid Q\\(d,W)=1}}
 \frac{\delta_d+\delta_{2d}}{\varphi(d)}=0\quad(W\mid Q).
$$

令 $W=Q/c$，右边是对所有 $d\mid c$ 的和。逐个除数反演即得 $\delta_{2d}=-\delta_d$。左边遂化为 $\sum_{d\mid Q}\delta_d/d=0$，乘 $Q$ 即得等分。这里甚至没有用第一式。

**充分性。** 把等分写成 $\sum_{d\mid Q}\delta_d/d=0$，再配 $\delta_{2d}=-\delta_d$。上述所有局部行都为零，故定理 P 给出普通和与各局部和，定理 Q 恢复外部。若奇数 $W$ 还有 $Q$ 外的素因子，只要对这些素数把外部核的局部因子换成 $h(p)=-1/p$、更高幂为零。改变有限多个因子后依旧绝对可和，只需正向转移。由定理 R，第三式的余项有 (6) 的界。第二式由定理 O 有 $O(N/\sqrt X)$ 的界。

## 4. 为什么至少需要六种素因子

若要求 (9) 的 $q$ 是实际周期 $N$ 的所有单位，则 $N$ 必为偶数（普通和收敛），取 $Q=\mathrm{rad}(N)/2$。纯二次幂已由[定理 I](PAIR-SIGNS.md)排除。若 $Q$ 至多有四个素因子，则

$$
\frac{\sum_{d\mid Q}d}{Q}=\prod_{p\mid Q}(1+1/p)
 \le\frac{4\cdot6\cdot8\cdot12}{3\cdot5\cdot7\cdot11}<2 .
$$

最大因子一项就已超过其余各项之和。故至少要五个奇素因子，最小可能的奇平方自由数是 $15015=3\cdot5\cdot7\cdot11\cdot13$。它确实可行。正因子的一组是

$$
1,3,5,7,11,13,15,21,33,35,39,55,77,105,143,165,385,15015 .
$$

该组和补集各为 16128。由定理 P 可以取 $B=8,\ t=1$，得

$$
N=64Q^2=14428814400,\qquad D_*=17281 .
$$

所有独立组都在平方自由位置可见，故仅看这些位置就已有 $2^{17281}$ 个不同的限制。此例取大周期是为了给出很多独立组。另有[只用 480480 个位置的构造](PAIR-AMPLITUDES.md)。六种素因子的下界已达到，尚未由本节得到最小的周期长度。

```python
from tools.harmonic_totient import Balanced, assemble, joint, pairs

c = Balanced(96*7)
assert c.n == 672
tail = list(pairs(c, 500, w=15, q=21))
assert all(250 < j <= 500 for j, _, _ in tail)
z = joint(15015)
t = assemble(15015, z)
assert (t.n, t.dimension, t.visible()) == (14428814400, 17281, 17281)
```

## 5. 证书边界

复算程序核对 5905 处卷积，130 个 96 的倍数共 817440 个位置、2314 个独立组和 16968 条奇部固定的平均。用有理数核对 (8) 的 900 个端点样本。直接检验了从 3 到 15015 的全部 6087 个奇平方自由数，首例的 32 个互素条件同时通过。

大周期采用压缩证书。用模 $16Q=240240$ 的全部 46080 个单位核对 2949120 个局部位置和 1474560 个补位，另外检查原表和各组。对 $p=2,3,5,7,11,13$，依次在 $x=8,60,20,84,748,52$ 处有 $F(x+N/p)=-F(x)$，两端都在第零组。未遍历 14428814400 项。定理 R 的核估计部分已经 Lean 内核重放，其余结论的依据是上述证明和独立整数复核。
