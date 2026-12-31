# 在更短的目标窗口里，每行能否长期保持同一方向

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-s)　·　[09　短窗口的平均抵消](../INDEX.md#t09)

2026-12-17 · [数学资产库](../MATH-ASSETS.md) · [素数短区间的有符号转移](../research-quantum/PHASE-SIGNED.md) · [局部主项](../research-quantum/CROSS-PAIR-DIVISOR-MAIN.md) · [平方和的不同量词](SHORT-REFLECTION-BOXES.md)

**结论。** 把反射和先沿目标相加，再对每一行取绝对值，可以把目标窗长度降到 $X^{2/15+\epsilon}$。逐行允许选择自己的 $d$ 区间和自己的目标子段。因而在这种长度的窗口中，共用行方向的长期偏差会消去。该结论不控制先按每个目标改号的统计。纸面推导，待复核。

## 1. 量词

固定 $0<\eta<1/3$、$\epsilon>0$，$L=\log X$，$\mathcal J\subset[X,2X]$ 为 $H\ge X^{2/15+\epsilon}$ 个连续整数。$\Lambda$ 在非正整数取零。设 $D(M)=\lfloor M^{1/3}\rfloor$。对任意固定 $A>0$，

$$
\boxed{\displaystyle
\sum_{2\le r\le X^{1-\eta}}(\log r)\,
\sup_{\substack{\mathcal K\subset\mathcal J\\U\subset[1,2X/r]}}
\left|\sum_{\substack{M\in\mathcal K\\2\mid M}}
\ \sum_{\substack{d\in U\\d>D(M)}}\mu(d)\Lambda(M-rd)\right|
\ll_{\epsilon,\eta,A} HX L^{-A}.}
\tag{1}
$$

$\mathcal K,U$ 都取连续区间，每个 $r$ 可以各自选取。删掉 $d>D(M)$ 这一条件仍然成立。固定长度 $\mathcal K$ 内的 $\Lambda$ 是同一列的平移，不能逐目标任意改列。

## 2. 一个固定目标段，先冻结截点

先取 $\mathcal K=(Y,Y+h]\subset[X,2X]$，$X^{2/15+\epsilon'}\le h\le X^{1/2}$，其中 $0<\epsilon'<\min(\epsilon,1/10)$。整数端点足够。将 $d>D(M)$ 换成 $d>D(Y)$，每个目标可能改动的 $d$ 只有 $O(1+h X^{-2/3})$ 个，均为 $\asymp X^{1/3}$。每个此类 $d$ 只有 $O(X^{2/3})$ 个 $r$，故逐项取绝对值后的总改动 $\ll h X^{2/3}L^2$。固定截点可以并入 $U$。

记

$$
K(n)=\sum_{\substack{Y<M\le Y+h\\2\mid M}}\Lambda(M-n).
$$

对任意固定 $P>0$ 有

$$
\sum_{1\le n\le2X}\tau(n)
\left|K(n)-h\,\mathbf1_{n<Y,\ n\ {\rm odd}}\right|\ll_P h X L^{-P}.
\tag{2}
$$

为证明它，先在 $n$ 为偶数时只保留 2 的幂，其余项全为零，所以 $K(n)=O(L)$。在奇数 $n$ 上，所有奇素数幂都被保留。若 $n\ge Y+h$，和为零。对 $Y-X/L^F<n<Y+h$ 用平凡界 $O(hL)$，取 $F$ 足够大。其余位置的起点 $x=Y-n\ge X/L^F$，按二倍段 $Z\le x\le2Z$ 分组，有 $Z^{2/15+\epsilon'/2}\le h\le Z^{.99}$。

由 [Guth–Maynard 推论 1.4](https://arxiv.org/pdf/2405.20552#page=3)，除任意负对数幂比例的整数起点外，真素数个数为 $h/\log x+O_N(h L^{-N})$。将 $\log p$ 换回去的每项误差 $O(h/x)$，再补高次幂，对每个指数 $j\ge2$ 个数至多 $O(1+h/\sqrt x)$，合计权 $O((1+h/\sqrt x)L^2)$。因此好起点上的 $K(n)=h+O_N(h L^{-N})$，$N$ 可预先提高。对坏起点及先删的边界集，用 $\sum_{n\le2X}\tau(n)^2\ll XL^3$ 和柯西不等式，预留足够精度即得 (2)。主项是 $h$，因为奇数 $n$ 的反射端已覆盖全部奇素数。

由 (2)，即使让各 $r$ 独立选 $U$，用主项替换 $K(rd)$ 的总误差至多将 (2) 乘 $\log(2X)$，因为同一 $n$ 至多有 $\tau(n)$ 个分解。主项只剩下奇数 $r$ 上的

$$
h\log r\sum_{\substack{d\in U,\ rd<Y\\d\ {\rm odd}}}\mu(d).
$$

奇数限制写成 $(1-(-1)^d)/2$。由[Davenport 一致指数和在项目中的用法](../research-diffraction/REFLECTION-AVERAGE.md)，任意连续子段上的内和为 $O_N((X/r)L^{-N})$。确切地，对端点小于 $(X/r)^{1/2}$ 用平凡界，更大的端点用 $\log(X/r)\ge\eta L$。用 $\sum_{r\le X}(\log r)/r\ll L^2$ 即得对公共 $\mathcal K$ 的估计。

## 3. 允许各行自选目标子段

先将原窗分成长度不超过 $X^{1/2}$ 且不小于 $X^{2/15+\epsilon'}$ 的若干连续段，必要时把 $\epsilon'$ 再减半。每个段分别处理，最后三角不等式相加。对长度 $h_0$ 的段不断二分，令每个子段长度相差至多 1。任一 $\mathcal K$ 可表示为每层至多两个完整节点段及最后至多两个残段。遇到长度小于 $X^{2/15+\epsilon'}$ 时停止。

在每个完整层，对每个 $r$ 的所选节点放宽为该层所有节点的绝对值之和。用第 2 节估计每个公共节点，整层长度之和至多 $h_0$。共有 $O(L)$ 层，多预留一份对数即可。最后残段虽依赖 $r$，仍可直接估计，所有行合计

$$
\ll X^{2/15+\epsilon'}\sum_{r\le X^{1-\eta}}\frac{X}{r}L^2
\ll X^{1+2/15+\epsilon'}L^3 .
$$

为使这个误差相对每段有幂节省，若原窗长于 $X^{1/2}$，均分成长度 $\asymp X^{1/2}$ 的段。否则直接使用全窗，其长度至少为 $X^{2/15+\epsilon}$。两种情形都有所需余量，得到 (1)。

## 4. 对大值持续性与分拆的含义

- 给每行一列随目标变化的复数 $a_r(M)$，上确界与总变差之和至多 $L^C$。由 (1) 和分部求和，乘 $a_r(M)$ 后仍有任意固定对数节省。特别地，允许任意固定行方向，或每行拥有至多对数幂次的换号。若在整个目标窗的偶数上同一个这种投影始终有同号、至少 $cX$ 的实部，就与 (1) 矛盾。
- 对所有目标共用的区间 $I\subset[1,X)$，每行取 $U=\{d:rd\in I\}$。由于 $r<M/(D(M)+1)$，(1) 的范围已足够覆盖原表。用[局部小模数主项](../research-quantum/CROSS-PAIR-DIVISOR-MAIN.md)，有

$$
\sum_{\substack{M\in\mathcal J\\2\mid M}}
  (G_w(M;I)-\mathfrak S(M)|I|)\ll_A HX L^{-A}.
$$

  这里 $G_w(M;I)$ 是第一个素数落在 $I$ 中的有序真素数对的对数加权和。若 $|I|\ge X/(2L^B)$，则至少有正比例的偶数满足 $G_w(M;I)\ge\mathfrak S(M)|I|/2$。确实，[完整约数篇式 (2)](JORDAN-REFLECTION-BOUND.md)取 $z=0$ 给 $G_w(M;I)\ll_B\mathfrak S(M)|I|$，而 $\sum_{M\in\mathcal J,\,2\mid M}\mathfrak S(M)^2\ll H$。最后一式可将平方展开为常数乘 $\sum_{d\mid M}c(d)$，$c$ 支撑在奇平方自由数，$c(p)=((p-1)/(p-2))^2-1=O(1/p)$。按倍数计数，用 $\sum c(d)/d<\infty$、$\sum_{d\le2X}c(d)\le L^{O(1)}$ 即得。其余偶数若全低于半个主项，则合格部分必须承担 $\gg H|I|$，对其用柯西不等式给出 $\gg_B H$ 个目标。

在第二条中，每个固定 $I$ 可有不同的合格目标。若要对全部区间共用同一批好目标，并且允许逐个 $M$ 取绝对值，见[较长窗口的结论](DYADIC-SHORT-TARGETS.md)。
