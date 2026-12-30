# A　分拆、区分与匹配极值

整理　**Le Cao**　·　[首页](../../README.md) · [总索引](../README.md) · [专题导读](README.md)

[分册目录](README.md) · [编号说明](changes.md) · [基础模型和历版推导](A-models.md)

## 数一个指定点集能碰到多少行

考虑 $n$ 点上的集合族，每行的大小在 $1$ 与 $k$ 之间，匹配数为 $t\ge1$。对任意点 $x$，删去 $x$ 及所有含 $x$ 的行后，匹配数仍等于 $t$。令 $\mathcal Y$ 表示其中全部 $j$ 元行。

在 $n\ge k(t+1)-1$、$j\ge3$ 下，若 $j=3$ 时 $k\ge5$，或 $j\ge4$ 时 $k\ge1+j(j-1)$，则对任意 $0\le h\le t+1$ 和 $h$ 元点集 $S$ 有

$$
\begin{aligned}
\#\{Y\in\mathcal Y:Y\cap S\ne\varnothing\}
&\le F(h),\\
F(h)&=\sum_{i=1}^h\left[
\binom{n-i}{j-1}-
\binom{n-k(t+1)+(k-1)i}{j-1}\right].
\end{aligned}
$$

同一构造可使各个 $h$ 的最优界同时达到，且 $|\mathcal Y|\le F(t)$。这里计算的是不同的行，一行即使碰到 $S$ 中的多个点也只计一次。给出的参数范围是充分范围。

[返回分册目录](README.md)
