# 沿真素数列观察补数，配对与非配对会切换多少次

整理　**Le Cao**　·　[首页](../../README.md) · [总索引](../README.md) · [数学笔记](README.md) · [56　真素数配对标签与相位信道](../INDEX.md#t56)

2026-12-18 · [数学资产库](../MATH-ASSETS.md) · [C0007](../conjectures/C0007.md) · [短段例外界](../research-quantum/C0007-LITERATURE.md) · [交替标签的矩匹配](ALTERNATING-MOMENT-MATCHING.md) · [配对判别](GOLDBACH-PHASE-TEST.md)

## 1. 结论与量词

固定 $0<\eta<1/6$、$A>0$、$b>0$。记 $\mathcal L=\log X$，在 $[X,2X]$ 任取一个含 $T\ge X^{1/3+\eta}$ 个连续整数的区间 $\mathcal J$。取 $210\mid Q$、$Q\le\mathcal L^b$。在偶数 $M\in\mathcal J$ 的中段 $I_M$ 内，照 C0007 按长 $H=\lfloor\sqrt M\rfloor$ 的块和模 35 余类分格。只考虑两端都与 35 互素的完整格，称为可用格。

在每格 $B$ 内再按模 $Q$ 细分。每个细类只列出**真素数** $p$，按递增次序写出标签

$$
s_M(p)=
 \begin{cases}
 +1,& M-p\text{ 为素数},\\
 -1,& M-p\text{ 为合数}.
 \end{cases}
$$

把同一细类中相邻两项的 $+1\to -1$ 计为一次下降，按格合计为 $R_B$。两处下降不会共用同一点。

**纸面推论。** 沿用[短区间篇式 (17)](../research-quantum/C0007-LITERATURE.md)的算术输入。除去 $O_{A,\eta,b}(T/\mathcal L^A)$ 个目标偶数，每个其余目标除去 $O_{A,\eta,b}(X/(H\mathcal L^A))$ 个可用格后，均有

$$
\boxed{\displaystyle R_B\gg_{A,\eta,b} H/\mathcal L^2.}             \tag{1}
$$

例外目标可对上述全部 $Q$ 同时选择。例外格也可对所有 $Q$ 同时选择。每次下降 $(p,p')$ 满足 $p\equiv p'\pmod Q$，两端 $p,p'$ 和补数 $M-p,M-p'$ 全都与 $Q$ 互素。最后一点来自 $p,M-p$ 都是远大于 $Q$ 的素数。因此可强制合数补数也通过一批小素数检查。

式 (1) 还可要求只计入下降数至少 $c_{A,\eta,b}H/(Q\mathcal L^2)$ 的细类，常数适当减小。这些细类合计仍有 (1) 的量级。

## 2. 第一份输入只保证格内有足够多正标签

[原短段推导第 3 节](../research-quantum/C0007-LITERATURE.md)以 [Matomäki、Radziwiłł、Shao、Tao、Teräväinen 定理 1.1(ii)](https://arxiv.org/pdf/2411.05770#page=4) 为输入。这里使用项目推得的封顶和式 (17)，不把格内配对归给外部定理。令 $G_B$ 为真素数对双对数权之和，$c_B=(23/12)|B|$。对任意固定 $D>0$，在 $O_{D,\eta}(T/\mathcal L^D)$ 个例外目标外，

$$
\sum_{B\ {\rm 可用}}(c_B-G_B)_+\ll_{D,\eta}X/\mathcal L^D.        \tag{2}
$$

因为若连末块一起计入，可用余类上限之和是 $(23/12)u(M)N/35+O(1)$，减去原式的封顶和即得。去掉末块只会减小亏损。每个完整格大小为 $H/35+O(1)$，且每对的权重至多 $\log^2(2X)$。故除去 $O_{D,\eta}(X/(H\mathcal L^D))$ 个格，正标签数 $P_B$ 满足

$$
P_B\ge c_0 H/\mathcal L^2                                      \tag{3}
$$

其中 $c_0$ 可取充分小的绝对正常数。到此没有关于正标签是否聚集的信息。

## 3. 对补数一起为素数的长串做上筛

固定整数 $k\ge2$。把 $[X/4,3X/2]$ 中所有真素数按模 $Q$ 分列，先不看 $M$。在每一列中取所有连续的 $k$ 元组 $(p_1,\dots,p_k)$，总数至多 $O(X/\mathcal L)$，因为每个起点至多产生一组。目标 $M$ 的某格细类是这批列中的连续区段。因此每一个连续 $k$ 个正标签的起点都产生一组，且这些起点在同一目标下没有重复。

固定一组，暂且放宽 $M$ 的偶性和所属格，只要求所有 $|M-p_i|$ 同时为素数。由[有限筛式 (3)](SIEVE-OVERLAP.md)，区间 $\mathcal J$ 中这样的目标数至多

$$
\ll_{k,\eta}\frac{T}{\mathcal L^k}
        \prod_{\ell\mid\Delta}(1-1/\ell)^{-k}
 \ll_{k,\eta}\frac{T}{\mathcal L^k}(1+\log\mathcal L)^k,
 \qquad \Delta=\prod_{i<j}|p_i-p_j|.                           \tag{4}
$$

乘积只取素数。模某素数禁类全满时原筛给 $O(k)$，可吸收。否则只有整除 $\Delta$ 的素数造成局部损失。$\Delta\le(2X)^{k(k-1)/2}$，分 $\ell\le\mathcal L$ 和更大素数用该筛第 4 节的乘积界。这里不需要假设连续素数间距小，也不需知道元组随格边界怎样移动。

设 $U_B$ 是格内各细类连续 $k$ 个正标签的起点数之和，允许这些长串重叠。对固定 $Q$ 得到

$$
\sum_{\substack{M\in\mathcal J\\2\mid M}}\sum_{B\ {\rm 可用}}U_B
 \ll_{k,\eta}\frac{XT(1+\log\mathcal L)^k}{\mathcal L^{k+1}} .
$$

再对所有允许的 $Q$ 求和，至多多付 $\mathcal L^b$。选 $k>2A+b+4$，由马尔可夫不等式，除 $O_{A,\eta,b}(T/\mathcal L^A)$ 个偶数，余下每个目标有

$$
\sum_Q\sum_B U_B\le X/\mathcal L^{A+2}.
$$

因此至多 $O_{A,\eta,b}(X/(H\mathcal L^A))$ 个格会对某个 $Q$ 有 $U_B>c_0H/(2\mathcal L^2)$。合并 (2) 的例外，取 $D>A+2$ 即可。

## 4. 由长串计数转成下降数

长度为 $r$ 的一段连续正标签贡献 $(r-k+1)_+$ 个起点，且 $r\le(k-1)+(r-k+1)_+$。每一细类只有最后一段正标签可能没有跟随的负标签。一格的细类数为 $Q/35$，所以

$$
P_B\le(k-1)(R_B+Q/35)+U_B .
$$

代入 (3) 与 $U_B$ 的上界。因 $Q\le\mathcal L^b=o(H/\mathcal L^2)$，得到 (1)。再删去每个下降数不足 $cH/(Q\mathcal L^2)$ 的细类，合计损失至多 $cH/(35\mathcal L^2)$，取 $c$ 足够小即证最后一项。

**能读出什么。** 保留每个下降的两个端点，它们在同一细类内按 $+,-,+,-,\ldots$ 排列。故可直接套用[交替标签的矩匹配](ALTERNATING-MOMENT-MATCHING.md)。负标签的补数甚至能避开所有不超过 $c'\log\mathcal L$ 的素数，只需取 $Q$ 为这些素数的乘积与 210 的最小公倍数，素数定理保证 $c'$ 充分小时 $Q\le\mathcal L^b$。

**没有排除的情形。** $k$ 和 (1) 的常数依赖例外精度。估计允许一小批目标没有任何正标签，未得逐偶数的 C0007。所用式 (17) 是项目的纸面推导，本篇仍待独立复核。
