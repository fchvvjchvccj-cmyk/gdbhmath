# 一份谱怎样压成分段矩，供所有整数位置共用

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-w)　·　[55　筛后插值与短频带谱恢复](../INDEX.md#t55)

2026-12-18 · [数学资产库](../MATH-ASSETS.md) · [单段谱恢复](WEIL-SINGLE-BAND.md) · [坐标与权重误差](WEIL-BAND-ROBUSTNESS.md) · [带限观测下界](SIEVED-BAND-RESOLUTION.md)

## 1. 要存多少个数

取[单频带篇](WEIL-SINGLE-BAND.md)的 $L,W,K$、输入和精度参数 $A>0$。用一个正频带 $[B,3B]$，$B=C_A MK/W$，中心 $\omega=2B$。先以更高的固定指数精度选择常数。对准确带权谱，可一次形成一份依赖 $M,W$、与待查整数 $n$ 无关的表格。表中只需

$$
\boxed{\displaystyle O_A(M/\log W)\ \text{个复数，每个用}\ O_A(K)\ \text{位二进制数表示。}}   \tag{1}
$$

连同至 $W^{1/12}$ 的小素数和插值规则，可从此表分别读出全部 $\Lambda(n)$，$2\le n\le M$，误差至多 $e^{-AK}$。这里位数指表中实部、虚部含整数部分的存储。规定分段及下标的参数由双方共同给定，可把带的端点取为整数并向外留足余量。

对普通零点按重数输入，原记录数为 $\asymp BL$。式 (1) 在摘要的标量个数上节省一因子 $L$。取得摘要仍须访问相应的谱，且即使 $K\asymp L$，这里给出的总位数上界也大于直接存一张素数位表所需的 $M$ 位。

## 2. 为什么按整数大小分层

将整数范围切成 $Y\le n<2Y$，$Y=2^j\le M$，$j\ge1$，末段截至 $M$。在这一层共用

$$
h_Y=\min(1/10,W/Y),\qquad B_Y=C_A K/h_Y\le B .
$$

有 $n h_Y\le2W$。由单频带篇式 (6) 只须保留中心 $\omega$ 两侧半宽 $B_Y$。在这个范围按实部切成长度至多 $K$ 的小段，每条记录只归属该层的一段。设这一小段的实中心为 $c$。对每个谱点 $|\Im\lambda|\le1/2$，所以 $|\lambda-c|\le K$。

该层预存的数是

$$
S_{Y,c,r}=\sum_{\lambda\ \text{在本段}} b_\lambda
               Y^{i\lambda}\left(\frac{\lambda-c}{K}\right)^r,
 \qquad 0\le r<R,\qquad R=\lceil C'_A K\rceil .                  \tag{2}
$$

各层反复用同一批谱点，$Y^{i\lambda}$ 必须随层更换。每层所需的复数个数为 $O_A(B_Y+K)$，故总数至多

$$
O_A\left(\sum_Y (K+KY/W)\right)
     =O_A(K L+KM/W)=O_A(M/\log W).
$$

若每层都沿用 $h=W/M$，这一求和会多付对数因子。

## 3. 读出规则与余项

写 $h=h_Y$，$v\in[-1,1]$，$x=\log(n/Y)+hv$。则 $|x|\le\log2+1/10<1$。在单频带篇式 (4) 的积分内，有

$$
\begin{aligned}
 n^{i\lambda}e^{ihv(\lambda-\omega)}
 &=Y^{i\lambda}e^{icx-i\omega hv}e^{i(\lambda-c)x},\\
 e^{i(\lambda-c)x}
 &=\sum_{r<R}\frac{(iKx)^r}{r!}
       \left(\frac{\lambda-c}{K}\right)^r
       +O\left(e^K(eK/R)^R\right).
 \end{aligned}
$$

代入后，实际读数为

$$
-\sqrt n\,h\,\Re\sum_c\sum_{r<R} S_{Y,c,r}
       \int_{-1}^1 f_n(v)e^{icx-i\omega hv}
                    \frac{(iKx)^r}{r!}\,dv .                    \tag{3}
$$

没有使用解析主项，因为 $\omega\ge B_Y$。由 $|Y^{i\lambda}|\le\sqrt Y$、本层总质量 $O_A(B_Y L)$ 及 $\|f_n\|_1\le e^{CK}$，截掉泰勒尾部造成的误差至多

$$
O_A(M K L e^{(C+1)K}(eK/R)^R).
$$

取 $C'_A$ 足够大，使这部分至多 $e^{-AK}/4$。先移去 $\log Y$ 使余下的 $x$ 有固定上界，这一步决定每段的矩数。

## 4. 舍入和实施边界

每个矩的模由 (2) 和单位带质量界控制在 $O_A(\sqrt M(K+1)L)$。每个存储复数若有绝对误差 $\delta$，(3) 的总变化至多

$$
\ll_A \sqrt M\,h(1+B_Y/K)\,\|f_n\|_1\,e^K\,\delta
 \ll_A \sqrt M\,e^{O(K)}\delta .
$$

取 $\delta=e^{-C''_A K}$，保留足够大的固定常数即可使这部分至多 $e^{-AK}/4$。因 $L\ll K$，连同整数部分只需 $O_A(K)$ 位。原谱尾和与求值误差各留 $e^{-AK}/4$，得到 (1)。若希望完全不依赖实数带端点的存储，可将 $C_A,C'_A$ 取充分大的整数，半宽取上整，中心取最大上整半宽的两倍，按左闭右开划分。端点项已由带外预算覆盖。

这里证明的是用精确谱构造摘要再舍入的可行性。若先将输入点舍入，紧邻分段界的点可能换段。应先对舍入后的清单形成整份分段矩，再把恢复结果与该清单的未压缩和比较。内部换段只改变展开中心，截带外缘的记录另按[误差篇](WEIL-BAND-ROBUSTNESS.md)处理。尚未给出生成带权谱、计算振荡积分或寻找最佳有限常数的快速算法。纸面推导待独立复核。
