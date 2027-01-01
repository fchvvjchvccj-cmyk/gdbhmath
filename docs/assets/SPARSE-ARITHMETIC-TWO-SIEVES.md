# 分母和系数同时避开任意多组余数时的大筛常数

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-s)　·　[双边大筛与稀疏算术](../contents/2027-01-01.md#area-5)

2027-01-01 · [上界证明](SPARSE-ARITHMETIC-SIEVE-UPPER.md) · [下界证明](SPARSE-ARITHMETIC-SIEVE-LOWER.md) · [此前的单禁类](SPARSE-ARITHMETIC-ROUGH-SIEVE.md)

**结论。** 对两列整数各给一张局部禁用表。一列作分母，另一列承载任意复系数。最优大筛常数在常数倍意义下只看两张表上每个素数处的禁类数。两张表的作用由 $Y=\log(3N/M)$ 分开。超过 $Y$ 的分母禁类决定总频率数中的一个因子，超过 $Y$ 的系数禁类决定额外损失能消去多少。位置可以任意变化，两个禁集之间不需要相容。

本篇及两篇证明为本地纸面推导。精确量级指上下界常数可控，不给出渐近首项常数。

## 1　命题与用法

取 $M$ 足够大，$M\le N\le M^2$，$N$ 为整数，$I$ 是任意 $N$ 个连续整数。记

$$
D=N/M,\qquad R=M^2/N,\qquad Y=\log(3D),\qquad L=1+\log Y .
$$

固定正整数 $r,k$，设 $K=r+k+3$。给出以下一组可直接使用的截点，指数留有余量。

$$
\sigma=\frac1{1000K^2},\qquad
          \gamma=\frac{\sigma}{100},\qquad Z=R^\gamma .
$$

在每个 $p\le Z$ 选 $\Omega_p,\Xi_p\subset\mathbb F_p$，大小分别为 $\lambda_p\le r,\ \nu_p\le k$，均严格小于 $p$，可为空。其余素数处两表置空。设

$$
\begin{aligned}
 \mathcal M_0&=\{M<m\le2M:m\bmod p\notin\Omega_p\ \text{对所有 }p\},\\
 S_0&=\{n\in I:n\bmod p\notin\Xi_p\ \text{对所有 }p\},\\
 V&=\prod_p(1-\lambda_p/p),& U&=\prod_p(1-\nu_p/p),\\
 A&=\prod_{p\le Y}(1-\lambda_p/p)^{-1},&
 \theta&=\prod_{p>Y}(1-\nu_p/p).
 \end{aligned}                                                     \tag{D23}
$$

对 $\mathcal M\subseteq\mathcal M_0$ 和 $S\subseteq S_0$，记 $\mathscr L(\mathcal M,S)$ 是使下式对所有复系数成立的最小数，

$$
\sum_{m\in\mathcal M}\ \sum_{j\bmod m}^{*}
      \left|\sum_{n\in S}c_n e(jn/m)\right|^2
       \le \mathscr L(\mathcal M,S)\sum_{n\in S}|c_n|^2,
         \qquad e(x)=\exp(2\pi i x).
$$

星号只取既约分数。把系数限制到零一值，记相应常数为 $\mathscr L_{01}$。两列均取全体允许位置时

$$
\boxed{\quad
   \mathscr L_{01}(\mathcal M_0,S_0)
       \asymp_{r,k}\mathscr L(\mathcal M_0,S_0)
       \asymp_{r,k} M^2 V(1+A\theta).
 \quad}                                                            \tag{D24}
$$

也可以把右侧写为

$$
M^2\left(\prod_p(1-\lambda_p/p)
       +\prod_{p>Y}(1-\lambda_p/p)(1-\nu_p/p)\right).
$$

取 $Z\le Y$ 时第二项就是 $M^2$。这覆盖接近平方端点时筛选范围相应缩小的情形。

**任意删点。** 上界对任意子集成立。下界允许把 $S_0$ 换成任意非空 $S\subseteq S_0$，此时有

$$
\mathscr L_{01}(\mathcal M_0,S)\gg_{r,k}
       M^2 V\left(1+A\theta\frac{|S|}{N U}\right).                  \tag{D25}
$$

若每个 $\lambda_p+\nu_p>0$ 的素数处都有 $0\in\Omega_p$，对任意 $|\mathcal M|\ge\eta M V$ 仍有 (D25)，常数另依赖固定的 $\eta>0$。只需在 $p\le Y$ 检查这个包含关系。在这个包含条件下，由第 2 节，两列各自保留固定正比例后仍得到 (D24)。删除方式可以互相依赖。下界篇给出更一般的互素计数条件。

例如分母和系数都由若干个平移的线性式筛出。可让第一组含 $m$ 自身，其他平移任意，第二组的平移与第一组无关。平移也可以随 $M,N$ 改变。只须用每处不同禁类的实际个数，不能把模 $p$ 下重合的禁类重复计算。

## 2　两篇证明共用的短区间筛

设 $X$ 充分大，在 $p\le z\le X^\sigma$ 每处任意禁 $a_p\le K$ 个余数，$a_p<p$。在任意实区间内取整数，区间长 $X$，则允许个数为

$$
\asymp_K X\prod_{p\le z}(1-a_p/p).               \tag{D26}
$$

更具体地，有上筛 $U^+$ 和下筛 $U^-$，其中上筛逐点非负。两者在均匀周期平均下均值介于全避开概率的 $0.9$ 倍和 $2$ 倍之间，且展开后各项只用模数 $d\le z^{200K^2+6}$。本节的 $U^\pm$ 是函数，勿与 (D23) 的系数密度 $U$ 混淆。

将素数按 $z^{2^{-i-1}}<p\le z^{2^{-i}}$ 分块，$i=0,1,\ldots$，忽略空块。若 $z<2$ 直接取两个筛均为 1。记 $X_i$ 为本块命中次数，$k_i=100K^2+2i$。用

$$
B_i=\sum_{j=0}^{k_i}(-1)^j\binom{X_i}j,\quad
 C_i=\binom{X_i}{k_i+1},\quad
 U^+=\prod_i B_i,\qquad U^-=U^+-\sum_i C_i\prod_{j\ne i}B_j .
$$

设 $I_i={\bf1}_{X_i=0}$。由 Bonferroni 有 $0\le B_i-I_i\le C_i$。逐项替换得 $U^-\le\prod I_i\le U^+$。

在均匀周期下，各块独立。设本块命中概率之和为 $\mu_i$，全部避开的概率为 $V_i$。由 $\sum_{p\le y}(\log p)/p\le2\log y$ 得 $\mu_i\le4K$。该初等估计可从 $\lfloor y\rfloor!$ 中 $p$ 的指数至少为 $\lfloor y/p\rfloor\ge y/(2p)$ 得到。又 $p/(p-a_p)\le K+1$，故 $V_i\ge\exp(-8K^2)$。于是

$$
\sum_i\frac{\mathbb E C_i}{V_i}
 \le e^{8K^2}\sum_{i\ge0}
       \left(\frac{4eK}{100K^2+2i+1}\right)^{100K^2+2i+1}<1/10.
$$

由各块独立及 $V_i\le\mathbb E B_i\le V_i+\mathbb E C_i$，得到上述均值界。

展开后每个平方自由 $d$ 在任一筛中至多出现一次，因修正项恰有一块多取了一个素数。每项为若干类的并，符号为正或负，余数个数至多 $d$。而

$$
\log d\le \log z\sum_{i\ge0}(100K^2+2i+1)2^{-i}
                  =(200K^2+6)\log z .
$$

换成实际区间，各项计数总误差 $\ll (z^{200K^2+6})^2\ll X^{0.412}$。主项密度 $\gg_K(1+\log X)^{-K}$，由 Mertens 乘积及充分大的素数处的二次余项可加总即得。此即 (D26)。只求上界时可将常数放大到覆盖 $X\ge2$。若另限于模 $b$ 的一个类，可对 $m=m_0+bj$ 的 $j$ 应用本节，长度须换成 $X/b$，并先检查 $p\mid b$ 处的相容性。

## 3　公式如何产生

1. [上界第 1–2 节](SPARSE-ARITHMETIC-SIEVE-UPPER.md)把拥挤的频率送到有理数附近。先保留小素数处的分子，再分拆系数筛所影响的 Fourier 空间。下降到常数的那些局部方向对应一个独立随机平方自由整数。
2. [上界第 3 节](SPARSE-ARITHMETIC-SIEVE-UPPER.md)在这个整数中标出一枚素因子，并且计入它的对数。频率的分子决定这枚素数又要避开哪些余数。把这些条件用回去，才能同时处理两张表中任意固定的禁类数。
3. [下界第 2–4 节](SPARSE-ARITHMETIC-SIEVE-LOWER.md)在允许的空间位置上去掉禁止频率张成的子空间。每处只需计算投影的对角元。最后用同一个随机向量同时产生各位置的零一系数，保留对应的二次型下界。

只在 (D23) 中的分母、系数筛上用了独立乘积来计算常数。上述极值不等式作用于实际整数集合，不要求把整段的算术数据视为独立随机样本。

## 4　三组可直接代入的结论

固定 $0<\delta<1$，$M\le N\le M^{2-\delta}$，于是 $\log Z\asymp_{\delta,r,k}\log M$。比较常数允许依赖 $\delta,r,k$ 和保留比例。

**素数分母。** 对所有 $p\le Z$ 取 $\Omega_p=\{0\}$。分母只保留 $(M,2M]$ 内的素数或其中任意固定正比例。由素数定理与 Mertens 乘积，分母数 $\gg MV$。系数处对 $k<p\le z$ 各禁 $k$ 个任意余数，$2\le z\le Z$，小素数处任意合法，$p>z$ 处不限。系数可用位置也可任意保留固定正比例。由 (D24) 得

$$
\mathscr L_{01}\asymp\mathscr L\asymp
 \frac{M^2}{\log M}
 \left[1+L\min\left\{1,\left(\frac{L}{\log(2z)}\right)^k\right\}\right].
                                                                    \tag{D45}
$$

理由是 $V\asymp1/\log M$，$A\asymp L$。而 $\log(1-k/p)=k\log(1-1/p)+O_k(1/p^2)$ 对 $p>2k$ 成立，给出随 $z$ 变化的乘积。

例如对 $n(n+2)$ 避开所有 $p\le z$，$p=2$ 禁一类，其他各禁两类。因此把大筛常数压到 $O(M^2/\log M)$ 的充要门槛为 $\log(2z)\gg L^{3/2}$。对一般 $k$ 则为 $L^{1+1/k}$。若 $z>Z$，先在 $Z$ 截断即可由单调性得到同一基准上界，非空时用 (D38) 即匹配。此时未从筛法推出非空。

**单位类方差与乘法角色。** 在 (D45) 的范围内，[方差恒等式 (D22)](SPARSE-ARITHMETIC-ROUGH-SIEVE.md) 也有同一量级。事实上 $|S|\gg N/(\log M)^k\ge2(D+1)$ 对充分大 $M$ 成立。去掉非单位类的误差算子范数至多为
$O(M(D+1+|\mathcal M|)+N/\log M)=O(M^2/\log M)$，
由 (D22) 后的行和证明即可。若括号因子足够大可相减。其余情形由平均选出一个对至少一半分母为单位的位置即可达到基准量级。这段论证不对 $z>Z$ 时任意稀少的位置作断言。

**两列都筛多个平移。** 分母处对 $r<p\le Z$ 各禁 $r$ 类并含 0，小素数也禁 0 且不禁满。系数表仍如 (D45)。现在 $V\asymp(\log M)^{-r}$，$A\asymp L^r$，从而

$$
\mathscr L_{01}\asymp\mathscr L\asymp
 \frac{M^2}{(\log M)^r}
 \left[1+L^r\min\left\{1,\left(\frac{L}{\log(2z)}\right)^k\right\}\right].
                                                                    \tag{D46}
$$

相应门槛为 $\log(2z)\gg L^{1+r/k}$。若平移在某处重合，应回到 (D23) 用真实禁类数。这是针对筛剩集合的断言，未假设多个线性式同时取素数具有正下密度。

当 $N$ 更靠近平方端点，(D24) 仍适用于其规定的 $Z$。将分母限制为素数仍有该上界，但 $\log Z$ 与 $\log M$ 可能不再可比，不能沿用 (D45) 的密度论证。

## 5　与已有工作的关系

[单边分母筛](SPARSE-ARITHMETIC-SIEVED-MODULI.md)与[单禁类筛](SPARSE-ARITHMETIC-ROUGH-SIEVE.md)是本地起点。素数模数上的基本困难和系数筛效益已有文献，见 [Iwaniec 关于素数模数大筛的讨论](https://ems.press/content/serial-article-files/39116#page=2)。本轮可单独复查的推进是 (D34) 里对选出的素因子再使用分母禁类，以及 (D42) 在任意两组删列、删行下的逐点误差。二者合用才得到不要求 $r,k$ 之间有大小关系的 (D24)。未据此判定文献优先权。
