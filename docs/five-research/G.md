# G　样本压缩与局部见证

整理　**Le Cao**　·　[首页](../../README.md) · [总索引](../README.md) · [专题导读](README.md)

[分册目录](README.md) · [编号说明](changes.md)

## 触发点数与输出规模

在有限集 $X$ 上给定有序的非空子集序列 $(A_i)_{i=1}^m$。事先固定保含映射 $P:2^X\to2^X$。对每个 $B\subseteq X$，若 $j=\min\{i:A_i\cap B=\varnothing\}$ 存在，要求 $P(B)\cap A_j\ne\varnothing$。再要求

$$
P(B)=\bigcup_{\substack{T\subseteq B\\ |T|\le r}}P(T),\qquad
\rho(P)=\max_{B\subseteq X}\frac{|P(B)|}{1+|B|}.
$$

这里 $r$ 限制产生一个输出点最多需要多少个输入点，$\rho(P)$ 衡量全部不同输出点相对于输入规模的放大倍数。比较两张表时，应说明底集大小、集合族和允许的触发点数是否固定。

[返回分册目录](README.md)
