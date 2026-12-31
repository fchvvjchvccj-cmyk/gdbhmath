# 一个偶数的全部许可余数类同时有多少个接近等分的素数对

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-p)　·　[19　共同目标与许可类](../INDEX.md#t19)

2026-12-16 · [数学资产库](../MATH-ASSETS.md) · [逐类平均的原结论](PRIMORIAL-PAIRS.md) · [共同目标公式](COMMON-GOLDBACH-TARGETS.md) · [例外实零点](EXCEPTIONAL-CLASS-FACTOR.md)

**量词的变化。** [原结论第 1 节](PRIMORIAL-PAIRS.md)先固定加数类，再找许多好目标。这里重新选择模数，在每个足够长的目标区间、每个偶余数类中，几乎所有目标都同时适用于全部许可加数类和全部足够长的加数区间。原证明用平均和上界。本篇另用[傅里叶模型](PRIME-FOURIER-MODEL.md)和共同例外集。以下为纸面推导，未作 Lean 核验。

## 1. 结论与选模

固定 $0<\eta<1/2$。设 $X$ 充分大，$D=\lfloor e^{\lambda\sqrt{\log X}}\rfloor$、$R=D^{1/1000}$，$\lambda>0$ 取[傅里叶模型](PRIME-FOURIER-MODEL.md)中的小常数。写 $L_2=\log\log X$，$\gamma$ 为欧拉常数。若有例外特征，令 $\ell$ 为本原模数 $s$ 的最大素因子。若无，下文涉及 $\ell$ 的排除和限制全部略去。令

$$
y=\tfrac12\log R,\qquad W=\prod_{\substack{p\le y\\p\ne\ell}}p .
$$

由[例外因子篇式 (6)](EXCEPTIONAL-CLASS-FACTOR.md)，有例外时 $\ell\gg L_2$。由素数定理和 [Mertens 乘积公式，Granville 第 2.13 节](https://dms.umontreal.ca/~andrew/Courses/Chapter2.pdf#page=16)，

$$
2\mid W,\qquad \log W\sim y,\qquad W\le R,\qquad
\frac W{\varphi(W)}
=e^\gamma\log y\left(1+O(1/L_2)\right)
=\frac{e^\gamma}2 L_2+O(1).
\tag{1}
$$

删掉的素因子如果本来在乘积里，给比值带来的相对变化为 $1/\ell$。这里选出的 $W$ 可能依赖例外特征。无需判断该特征在某个具体尺度是否存在，便可得出这种 $W$ 的存在性。

**定理。** 有一份坏目标集 $\mathcal B_X$，同时满足以下两条。

1. 任给区间 $J\subseteq(X/2,X]$，长度 $H\ge X/R$，任给偶余数 $r\bmod W$，都有

$$
\#\{n\in J:n\equiv r\pmod W,\ n\in\mathcal B_X\}
   \ll\frac{H}{W L_2}.
   \tag{2}
$$

   这个类在 $J$ 中共有 $H/W+O(1)$ 个目标。
2. 对 $X/2<n\le X$ 中每个不在 $\mathcal B_X$ 内的偶数，任取 $a\bmod W$ 满足 $(a(n-a),W)=1$，再取任意 $I\subseteq[\eta n,(1-\eta)n]$，长度 $h\ge X/R$。记

$$
N(n;q,a,I)=\#\{(p,p')\in\mathbb P^2:p+p'=n,\ p\equiv a\pmod q,\ p\in I\}.
$$

   则一致地有

$$
\boxed{\quad
   N(n;W,a,I)=\left(\frac{e^\gamma}2+O_\eta(1/L_2)\right)
                  \frac{hL_2}{\varphi(W)\log^2 X}.\quad}
   \tag{3}
$$

公式计有序对，两个加数相等时只计一次。$r$ 限制目标，$a$ 限制第一个素数。即使 $r\ne0$，所有许可的 $a$ 仍有相同的主项。

## 2. 构造同一份坏目标集

把[共同目标公式](COMMON-GOLDBACH-TARGETS.md)的 $\mathcal E_0$、有例外特征时的 $\ell$ 的倍数，以及满足下式的偶数合并为 $\mathcal B_X$，只考虑 $(X/2,X]$ 中的偶数。

$$
V(n)=\sum_{\substack{p\mid n\\p>y}}\frac1p>\frac1{L_2}.
$$

逐项核对 (2)。第一部分即使全部落在所问的 $J,r$ 中，占比也只有 $O(R^2D^{-1/3})$。第二部分因 $(W,\ell)=1$，占比至多 $1/\ell+O(W/H)=O(1/L_2)$。对于第三部分，每个 $p>y$ 均与 $W$ 互素，故

$$
\frac{W}{H}\sum_{\substack{n\in J\\n\equiv r\pmod W}} V(n)
\le \sum_{y<p\le X}\frac1{p^2}
  +O\left(\frac{W}{H}\sum_{p\le X}\frac1p\right)
\ll \frac1y+\frac{W\log X}{H}\ll \frac1y.
$$

由非负性，第三部分占比 $O(L_2/y)=o(1/L_2)$。对每个 $J,r$ 都估计同一个集合的交，无须对所有区间另取并集。

## 3. 未固定的素数贡献多大

对留下的 $n$，$\ell\nmid Wn$，故[例外因子篇式 (6)](EXCEPTIONAL-CLASS-FACTOR.md)给出 $B=1+O(1/L_2)$。奇素数 $p\nmid W$ 在 $\mathfrak S^{(W)}(n)$ 中的因子，若 $p\mid n$ 则为 $1+1/(p-1)$，否则为 $1-1/(p-1)^2$。由此

$$
\big|\log\mathfrak S^{(W)}(n)\big|
\ll V(n)+\sum_{p>y}p^{-2}+O(1/L_2^2)\ll1/L_2 .
$$

最后一个误差允许 $\ell\le y$ 且被删去。把这两项和 (1) 代入[共同目标公式 (2)](COMMON-GOLDBACH-TARGETS.md)。未计修正前，加权主项至少为常数乘 $h/W\ge X/R^2$，加性误差 $XR^{-125}$ 可吸收。除以每对的权 $\log^2 X(1+O_\eta(1/\log X))$，即证 (3)。

## 4. 三种直接用法

**接近等分。** 取目标余数 $r=0$。每个留下的 $n$ 都允许全部 $\varphi(W)$ 个互素类。令 $I=[n/2-n/R,n/2+n/R]$，则 $h=2n/R\ge X/R$。每个类都有 (3) 给出的分拆，且 $|p-p'|\le 2n/R$。加总得到

$$
\#\{(p,p')\in\mathbb P^2:p+p'=n,\ |p-p'|\le 2n/R\}
=\left(e^\gamma+O_\eta(1/L_2)\right)\frac{nL_2}{R\log^2 X}.
$$

若改成无序对，除以 2 后至多再加 $1/2$。

**合并到小模数。** 对每个 $q\mid W$ 和许可类 $a\bmod q$，许可提升 $b\bmod W$ 的数目与 $a$ 无关，等于

$$
\nu_q(n)=\prod_{\substack{p\mid W\\p\nmid q}}
(p-2+\mathbf1_{p\mid n}).
$$

因 $W$ 平方自由，逐素数计数即可。把 (3) 乘以 $\nu_q(n)$ 得到 $N(n;q,a,I)$ 的公式，相对误差保持原量级。所有真实素数对的两端都大于 $W$，不会遗漏不在许可提升中的素数对。

**任意小模数及其类的子集。** 对同一批 $n$，即使 $q\nmid W$，只要 $q\le R$ 且 $\ell\nmid q$，仍可由[共同目标公式](COMMON-GOLDBACH-TARGETS.md)直接得到

$$
N(n;q,a,I)=\big(1+O_\eta(1/L_2)\big)
\frac{h}{\log^2 X}\frac q{\varphi(q)^2}\mathfrak S^{(q)}(n).
\tag{4}
$$

此时须保留 $\mathfrak S^{(q)}(n)$。对同一个 $q,I$，任意非空许可类子集获得的分拆比例等于它占许可类总数的比例乘 $1+O_\eta(1/L_2)$，由各项主项相等且误差一致可知。若还要包括 $\ell\mid q$ 的情形，可用[例外因子篇式 (2)](EXCEPTIONAL-CLASS-FACTOR.md)在其指定的共同例外集外取得正下界。

**适用边界。** 目标和加数区间的长度下限均为 $X/R$，仍然大于任意固定的 $X^{1-\delta}$（$\delta>0$）所对应的尺度。不能据此指定某一个偶数，也不能从 (2) 推出所有短于该尺度的区间内都有好目标。[三角和邻点篇](TRIANGLE-NEIGHBORS.md)进一步考察 $r=0$ 的好目标左右各约 $\sqrt{\log X}$ 步的累计变化。
