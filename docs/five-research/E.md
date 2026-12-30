# E　数位筛与平方比较

整理　**Le Cao**　·　[首页](../../README.md) · [总索引](../README.md) · [专题导读](README.md)

[分册目录](README.md) · [编号说明](changes.md) · [基础模型和历版推导](E-models.md)

## 平方质量和事件概率

设 $X\in\{0,1\}^n$ 的坐标独立同分布，取 $1$ 的概率为 $p$。给定整数层的集合 $E$ 和次数上限 $d$，考察

$$
\sup_{\deg P\le d,\ \mathbb E[P(X)^2]>0}
\frac{\mathbb E[\mathbf1_{\{|X|\in E\}}P(X)^2]}{\mathbb E[P(X)^2]}.
$$

$d=0$ 时等于事件概率。允许更高次数后，事件概率本身不足以控制最坏多项式。若改用不同偏置或相关坐标，需重新核对分布转移的前提。

[返回分册目录](README.md)
