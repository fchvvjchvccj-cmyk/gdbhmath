# 精度与整段模拟长度的关系

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-c)　·　[16　带噪预测与覆盖数](../INDEX.md#t16)

2026-12-16 · [数学资产库](../MATH-ASSETS.md) · [命中表比较](PRIME-HIT-COUPLING.md) · [覆盖数给出的限制](WINDOW-COVERING-NUMBERS.md) · [单点预测](PREDICTION-RISK.md)

**结论。** 若逐项误差要求是 $k^{-1-\delta}$，$\delta>0$ 固定，能让随机余数模型同时逼近 $2k$ 个真实值的长度量级为 $\log X/\log\log X$。若精度放宽至 $1/(10^4 k)$，可以把可行长度延至常数乘 $\log X/\log\log\log X$。后一种精度还没有确定最佳长度。以下均为纸面推导，真实素数列依赖[增量过程篇](GOLDBACH-INCREMENT-PROCESS.md)的非有效估计。

## 1. 两个方向的界

整数样本取[预测总览第 3 节](PREDICTION-RISK.md)的 $X,J,H,n$，$L=\log X$。令 $V$ 为 $\mathfrak S(n+j)$、$1+\Delta T(n+j)/n$、$\mathcal R(n+j)/\mathcal I(n+j)$ 中任一列，$G$ 为共享随机余数的模型。设

$$
k\to\infty,\qquad u=\log k,\quad \ell=\log u,\quad
\tau=e^{-b}/(10^4 k),\quad b\ge0,\quad \beta=\min(b,u).
$$

**可行。** 给定固定 $B>0$，若 $\tau\ge L^{-B}$ 且

$$
k\le c_B\frac{L}{\ell+\beta},
\tag{1}
$$

其中 $c_B>0$ 充分小，则存在保持两边分布的联合抽样，使起点奇偶相同且逐项误差至多 $\tau/8$。至少有一项要求失败的概率满足

$$
\Pr\left(r_2\ne n\bmod 2\ \text{或}\
\max_{1\le j\le2k+2}|V_j-G_j|>\tau/8\right)\ll_B k^{-3/2}.
\tag{2}
$$

**受限。** 真实起点至多给出 $X$ 条数列。由[覆盖数篇式 (2)](WINDOW-COVERING-NUMBERS.md)，对充分大绝对常数 $C$，若

$$
k\ge C\frac{L u}{(\ell+\beta)^2},
\tag{3}
$$

则任何联合抽样都有 $\Pr(\max_{j\le2k}|V_j-G_j|\le\tau)=o(1)$。这一方向无需 $\tau\ge L^{-B}$。这里只用模型的覆盖下界。覆盖数篇第 4 节关于算术样本的推论才用本篇 (2)。

**如何读尺度。** 表中 $k$ 为有效位置数，总长度为 $2k$。在表中各分界附近，$u\sim\log L$、$\ell\sim\log\log L$。表内第一列误差取对应精度时，第二列表示充分小的常数倍以内可以模拟，第三列表示充分大的常数倍以上不能模拟。

| 允许的逐项误差 | 可行长度 | 受限长度 |
|---|---|---|
| $1/(10^4 k)$ | $L/\log\log L$ | $L\log L/(\log\log L)^2$ |
| $e^{-\sqrt{\log k}}/(10^4 k)$ | $L/\sqrt{\log L}$ | $L$ |
| $k^{-1-\delta}$，固定 $\delta>0$ | $L/\log L$ | $L/\log L$ |

最后一行取 $b=\delta u-\log(10^4)$，常数可依赖 $\delta$。给定足够大的 $B$ 即满足精度要求。这里确定的是长度的量级，未给出临界常数。

## 2. 只比较对当前精度有用的命中表

先处理 $0\le b\le u$。令

$$
h=2k+2,\qquad Z=k e^b u^4,\qquad
\mu=\sum_{p\le Z}\min(1,h/p).
$$

则 $Z\le k^3$ 对充分大 $k$ 成立。由素数计数上界 $\pi(t)\ll t/\log t$，将 $(h,Z]$ 分成倍长区间，每段素数倒数和至多 $O(1/u)$，段数 $O(1+b+\ell)$。故

$$
\mu\le\pi(h)+h\sum_{h<p\le Z}\frac1p
\ll\frac{k(\ell+b)}{u}.
$$

取 $s=\lfloor L/(64u)\rfloor$。[命中表篇式 (3)](PRIME-HIT-COUPLING.md)对任意有限 $Z$ 和正整数截断阶数适用，给出两边 $p\le Z$ 的命中表总变差距离

$$
\ll 3^s\mu^s/s!+(6Zh)^s/H\ll 2^{-s}+X^{-1/2}.
$$

由 (1) 取 $c_B$ 足够小可以使 $3e\mu/s\le1/2$，第二项使用 $\log(6Zh)\le5u$、$\log H=L-O(\sqrt L)$。因 $k\le L$，所得距离为 $O(k^{-4})$。按概率重合部分配对命中表，再各自按条件分布补齐样本。表一致时包括模 2 余数一致，两边的截断乘积也一致。

## 3. 控制所有行的大素数尾项

每个截断乘积至多 $C_*u$，因 $\prod_{2<p\le Z}(1+1/(p-2))\ll\log Z\le3u$。取充分大的绝对常数 $C'$，置 $a=\tau/(C'u)$。只需使每行被删的对数尾项至多 $2a$，就能让两边各自恢复乘积的误差至多 $\tau/32$。

**极远尾部。** 取 $Y=k^{12}$。每行 $p>Y$ 的对数尾项期望为 $O(1/Y+L/H)$，模型去掉 $L/H$，见[命中表篇第 3 节](PRIME-HIT-COUPLING.md)。因 $1/a\ll k^2 u$，由 Markov 不等式，对全部 $h$ 行取并集后超过 $a$ 的概率为 $O(k^{-8})$。

**中间尾部。** 固定一行，令 $x_p=w_p\mathbf1_{p\mid r+j}$ 或 $w_p\mathbf1_{p\mid n+j}$，$Z<p\le Y$。取 $t=\lceil u/\ell\rceil$。由于 $aZ\asymp u^3$、$x_p\le2/Z$，若 $\sum x_p>a$，则

$$
\sum_{\substack{p_1,\ldots,p_t\\\text{两两不同}}}x_{p_1}\cdots x_{p_t}
\ge(a/2)^t.
$$

事实上逐个排除已选素数，每一步剩下权重至少 $a-2t/Z\ge a/2$，这里对有序元组求和。对互异素数，联合命中概率为 $\prod p_i^{-1}$，整数样本再有 $O(1/H)$ 取整误差。由非负性，上式左边的期望至多

$$
\left(\sum_{Z<p\le Y}w_p/p\right)^t+
\frac{O(1)}H\left(\sum_{Z<p\le Y}w_p\right)^t
\ll (C''/Z)^t+H^{-1}(C''\log Y)^t .
$$

因此单行失败概率

$$
\ll \left(\frac{2C''}{aZ}\right)^t+
\frac1H\left(\frac{2C''\log Y}{a}\right)^t
\le k^{-3+o(1)}+X^{-1+o(1)} .
$$

第二项用了 $t\log((\log Y)/a)=O(u^2/\ell)=o(L)$。对全部行取并集得 $O(k^{-3/2})$。这一估计保留了每次抽取不同素数的条件，避免了同一大素数在高次幂展开中被重复计算。

两边恢复奇异级数后，使用[增量过程篇第 2、4 节](GOLDBACH-INCREMENT-PROCESS.md)，以 $O_B(k^{-4})$ 的额外失败概率将其替换为所需整数列，误差可取 $\tau/32$。合并得 (2)。

## 4. 更高精度与预测下界

若 $b>u$，则 $\beta=u$。由 (1) 可得 $k\le 2c_BL/\log L$ 对充分大的 $X$ 成立。分别考虑 $k\le\sqrt L$ 和 $u\ge(\log L)/2$ 即可。缩小 $c_B$ 后，直接用[命中表篇式 (4)](PRIME-HIT-COUPLING.md)及其配对构造，精度取 $L^{-B-4}$，便得 (2)。

由于 (2) 同时配好奇偶和未来两项，且 $k^{-3/2}=o(1/u)$，可以将[预测总览第 3 节](PREDICTION-RISK.md)的整数下界延伸至整个 (1) 的范围。具体做法是给模型留出 $\tau/2$ 的扰动，成功样本上留 $\tau/8$ 给耦合。模型下界中的误差阈值是常数乘 $1/z_*$。对转移还需要耦合误差为 $o(1/z_*)$。这里

$$
\tau z_*=\frac{e^{-b}(\ell+\beta)}{10^4 u}
\le\frac{\ell+1}{10^4 u}=o(1).
$$

故阈值损失可忽略。这个应用只用到了模型的预测下界，(1)、(2) 的证明与该下界独立。
