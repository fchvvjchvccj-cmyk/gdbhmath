# E　数位筛与平方比较

整理　**Le Cao**　·　[首页](../../README.md) · [总索引](../README.md) · [第四版目录](README.md)

[分册目录](README.md) · [新增和修订](changes.md) · [基础模型和历版推导](E-models.md)

## 平方质量和事件概率

设 $X\in\{0,1\}^n$ 的坐标独立同分布，取 $1$ 的概率为 $p$。给定整数层的集合 $E$ 和次数上限 $d$，考察

$$
\sup_{\deg P\le d,\ \mathbb E[P(X)^2]>0}
\frac{\mathbb E[\mathbf1_{\{|X|\in E\}}P(X)^2]}{\mathbb E[P(X)^2]}.
$$

$d=0$ 时等于事件概率。允许更高次数后，事件概率本身不足以控制最坏多项式。分层比较见 [E35](../assets/DIGITAL-LAYERS.md)，稳定性与代价见 [E36](../assets/DIGITAL-LAYER-PRICE.md)，多段区间及层内去均值的版本见 [E37](../assets/DIGITAL-LAYER-BANDS.md)。若改用不同偏置或相关坐标，需重新核对分布转移的前提。

## 分篇索引

本卷共 37 篇。点击篇名查看完整证明、假设或算例。

### 沿用编号

| 编号 | 研究文稿 | 版本 |
| --- | --- | --- |
| E01 | [用数位低次多项式检验一整族筛余集](../assets/DIGITAL-SIEVE.md) | 沿用 |
| E02 | [从一次式直接判定哪些位数可用](../assets/DIGITAL-FAMILY.md) | 沿用 |
| E03 | [由各个最高点计算整个区间上的相对误差](../assets/DIGITAL-LOCAL.md) | 沿用 |
| E04 | [固定分母先取极限，再沿数位逐段求和](../assets/DIGITAL-TRANSFER.md) | 沿用 |
| E05 | [数位低次检验的有理频率估计](../assets/DIGITAL-FREQUENCIES.md) | 沿用 |
| E06 | [用相邻变化之间的距离提高可检验的数位比例](../assets/DIGITAL-GAPS.md) | 沿用 |
| E07 | [在原始数位上直接检验多项式阈值](../assets/DIGITAL-TESTS.md) | 沿用 |
| E08 | [每条一次式只留一个大素因子](../assets/DIGITAL-CAP.md) | 沿用 |
| E09 | [一维筛权能达到哪个整数限额](../assets/DIGITAL-THRESHOLDS.md) | 沿用 |
| E10 | [大维数一维筛权的第三项](../assets/DIGITAL-AIRY.md) | 沿用 |
| E11 | [逐素因子选择系数，降低线性项](../assets/DIGITAL-FACTORS.md) | 沿用 |
| E12 | [用素因子对数的幂和构造筛权](../assets/DIGITAL-POWERS.md) | 沿用 |
| E13 | [用有限计数矩阵求逐素因子筛的门槛](../assets/DIGITAL-SPECTRUM.md) | 沿用 |
| E14 | [逐素因子门槛的平方根系数](../assets/DIGITAL-CONSTANT.md) | 沿用 |
| E15 | [自适应读位之后，如何按余位打分](../assets/DIGITAL-MIXED.md) | 沿用 |
| E16 | [从低次平方比较转到相关分布](../assets/DIGITAL-TILT.md) | 沿用 |
| E17 | [独立偏置下低次平方比较的精确分界](../assets/DIGITAL-PRODUCT.md) | 沿用 |
| E18 | [任意相互作用图上的低次平方比较](../assets/DIGITAL-GIBBS.md) | 沿用 |
| E19 | [指数权需要多少次多项式](../assets/DIGITAL-RELATIVE.md) | 沿用 |
| E20 | [指数权的临界尺度与全局最高点](../assets/DIGITAL-CONTACT.md) | 沿用 |
| E21 | [整数格上多个指数的共同临界曲线](../assets/DIGITAL-LATTICE.md) | 沿用 |
| E22 | [整数格的有限证书和大规模次数估计](../assets/DIGITAL-LATTICE-CERT.md) | 沿用 |
| E23 | [用有理函数夹住临界曲线和逆函数](../assets/DIGITAL-CURVE.md) | 沿用 |
| E24 | [大次数指数权的直接判定](../assets/DIGITAL-CAYLEY.md) | 沿用 |
| E25 | [指数逼近的共同尺度与两端等价式](../assets/DIGITAL-SCALING.md) | 沿用 |
| E26 | [线性次数的截断误差、整数修正和指数尾部](../assets/DIGITAL-EDGE.md) | 沿用 |
| E27 | [独立位偏置的精确有限损失，只用一个三对角矩阵](../assets/DIGITAL-PROJECTION.md) | 沿用 |
| E28 | [利用实际点集，同时控制整个偏置盒中的平方平均](../assets/DIGITAL-CENTERED.md) | 沿用 |
| E29 | [将线性次数的有限投影压缩到小矩阵](../assets/DIGITAL-COMPRESSED.md) | 沿用 |
| E30 | [固定评分次数下，偏置转移需要预留多少次](../assets/DIGITAL-WINDOW.md) | 沿用 |
| E31 | [线性次数下实际平方平均的精确余量](../assets/DIGITAL-SHARP.md) | 沿用 |
| E32 | [从常数到线性次数共用的一条尾部公式](../assets/DIGITAL-UNIFORM.md) | 沿用 |
| E33 | [任意评分次数下的统一取样判据](../assets/DIGITAL-ALL-DEGREES.md) | 沿用 |
| E34 | [让原平方比较几乎无误差，同时达到偏置后的最坏增量](../assets/DIGITAL-COMPENSATION.md) | 沿用 |
| E35 | [布尔立方体上的分层平方比较](../assets/DIGITAL-LAYERS.md) | 沿用 |
| E36 | [任意有限节点上，平方比较降次的最优代价](../assets/DIGITAL-LAYER-PRICE.md) | 沿用 |
| E37 | [多段汉明层上的最坏平方质量](../assets/DIGITAL-LAYER-BANDS.md) | 沿用 |

[返回分册目录](README.md)
