# G　样本压缩与局部见证

整理　**Le Cao**　·　[首页](../../README.md) · [总索引](../README.md) · [专题导读](README.md)

[分册目录](README.md) · [编号说明](changes.md) · [本批验收 10 题](G-verified.md)

## 单点表和双点表的容量差别

在有限集 $X$ 上给定有序的非空子集序列 $(A_i)_{i=1}^m$。事先固定保含映射 $P:2^X\to2^X$。对每个 $B\subseteq X$，若 $j=\min\{i:A_i\cap B=\varnothing\}$ 存在，要求 $P(B)\cap A_j\ne\varnothing$。再要求

$$
P(B)=\bigcup_{\substack{T\subseteq B\\ |T|\le r}}P(T),\qquad
\rho(P)=\max_{B\subseteq X}\frac{|P(B)|}{1+|B|}.
$$

固定原 VC 维上限 $d\ge2$，在 $|X|\le N$ 的这类序列上对 $\inf_P\rho(P)$ 取最坏值。相应的量级分别为单点触发时的 $\Theta_d(\log^2(2+N))$ 与任意固定 $r\ge2$ 时的 $\Theta_{d,r}(\log(2+N))$。原维一与对偶维一的差异见 G14。按实际输入长度计费时，改用 G16 的量词。

[验收题面](G-verified.md)区分单点容量、双点检查、投票和原解选择。核验的双点近线性界不等同于对数阶的完整论证。

[返回分册目录](README.md)
