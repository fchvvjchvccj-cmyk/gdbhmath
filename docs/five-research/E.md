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

## 分篇索引

本卷收录 37 篇，沿用原编号。

| 编号 | 研究文稿 |
| --- | --- |
| <a id="e01"></a>E01 | [用数位低次多项式检验一整族筛余集](../assets/DIGITAL-SIEVE.md) |
| <a id="e02"></a>E02 | [从一次式直接判定哪些位数可用](../assets/DIGITAL-FAMILY.md) |
| <a id="e03"></a>E03 | [由各个最高点计算整个区间上的相对误差](../assets/DIGITAL-LOCAL.md) |
| <a id="e04"></a>E04 | [固定分母先取极限，再沿数位逐段求和](../assets/DIGITAL-TRANSFER.md) |
| <a id="e05"></a>E05 | [数位低次检验的有理频率估计](../assets/DIGITAL-FREQUENCIES.md) |
| <a id="e06"></a>E06 | [用相邻变化之间的距离提高可检验的数位比例](../assets/DIGITAL-GAPS.md) |
| <a id="e07"></a>E07 | [在原始数位上直接检验多项式阈值](../assets/DIGITAL-TESTS.md) |
| <a id="e08"></a>E08 | [每条一次式只留一个大素因子](../assets/DIGITAL-CAP.md) |
| <a id="e09"></a>E09 | [一维筛权能达到哪个整数限额](../assets/DIGITAL-THRESHOLDS.md) |
| <a id="e10"></a>E10 | [大维数一维筛权的第三项](../assets/DIGITAL-AIRY.md) |
| <a id="e11"></a>E11 | [逐素因子选择系数，降低线性项](../assets/DIGITAL-FACTORS.md) |
| <a id="e12"></a>E12 | [用素因子对数的幂和构造筛权](../assets/DIGITAL-POWERS.md) |
| <a id="e13"></a>E13 | [用有限计数矩阵求逐素因子筛的门槛](../assets/DIGITAL-SPECTRUM.md) |
| <a id="e14"></a>E14 | [逐素因子门槛的平方根系数](../assets/DIGITAL-CONSTANT.md) |
| <a id="e15"></a>E15 | [自适应读位之后，如何按余位打分](../assets/DIGITAL-MIXED.md) |
| <a id="e16"></a>E16 | [从低次平方比较转到相关分布](../assets/DIGITAL-TILT.md) |
| <a id="e17"></a>E17 | [独立偏置下低次平方比较的精确分界](../assets/DIGITAL-PRODUCT.md) |
| <a id="e18"></a>E18 | [任意相互作用图上的低次平方比较](../assets/DIGITAL-GIBBS.md) |
| <a id="e19"></a>E19 | [指数权需要多少次多项式](../assets/DIGITAL-RELATIVE.md) |
| <a id="e20"></a>E20 | [指数权的临界尺度与全局最高点](../assets/DIGITAL-CONTACT.md) |
| <a id="e21"></a>E21 | [整数格上多个指数的共同临界曲线](../assets/DIGITAL-LATTICE.md) |
| <a id="e22"></a>E22 | [整数格的有限证书和大规模次数估计](../assets/DIGITAL-LATTICE-CERT.md) |
| <a id="e23"></a>E23 | [用有理函数夹住临界曲线和逆函数](../assets/DIGITAL-CURVE.md) |
| <a id="e24"></a>E24 | [大次数指数权的直接判定](../assets/DIGITAL-CAYLEY.md) |
| <a id="e25"></a>E25 | [指数逼近的共同尺度与两端等价式](../assets/DIGITAL-SCALING.md) |
| <a id="e26"></a>E26 | [线性次数的截断误差、整数修正和指数尾部](../assets/DIGITAL-EDGE.md) |
| <a id="e27"></a>E27 | [独立位偏置的精确有限损失，只用一个三对角矩阵](../assets/DIGITAL-PROJECTION.md) |
| <a id="e28"></a>E28 | [利用实际点集，同时控制整个偏置盒中的平方平均](../assets/DIGITAL-CENTERED.md) |
| <a id="e29"></a>E29 | [将线性次数的有限投影压缩到小矩阵](../assets/DIGITAL-COMPRESSED.md) |
| <a id="e30"></a>E30 | [固定评分次数下，偏置转移需要预留多少次](../assets/DIGITAL-WINDOW.md) |
| <a id="e31"></a>E31 | [线性次数下实际平方平均的精确余量](../assets/DIGITAL-SHARP.md) |
| <a id="e32"></a>E32 | [从常数到线性次数共用的一条尾部公式](../assets/DIGITAL-UNIFORM.md) |
| <a id="e33"></a>E33 | [任意评分次数下的统一取样判据](../assets/DIGITAL-ALL-DEGREES.md) |
| <a id="e34"></a>E34 | [让原平方比较几乎无误差，同时达到偏置后的最坏增量](../assets/DIGITAL-COMPENSATION.md) |
| <a id="e35"></a>E35 | [布尔立方体上的分层平方比较](../assets/DIGITAL-LAYERS.md) |
| <a id="e36"></a>E36 | [任意有限节点上，平方比较降次的最优代价](../assets/DIGITAL-LAYER-PRICE.md) |
| <a id="e37"></a>E37 | [多段汉明层上的最坏平方质量](../assets/DIGITAL-LAYER-BANDS.md) |

[返回分册目录](README.md)
