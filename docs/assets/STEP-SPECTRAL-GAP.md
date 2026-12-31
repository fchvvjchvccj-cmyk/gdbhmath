# 稀疏双谱列的均方误差能锁定多少 Fourier 质量

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-s)　·　[52　衍射、双谱与反射算子](../INDEX.md#t52)

[同专题](../MATH-ASSET-ATLAS.md#group-10)　·　[数学资产库](../MATH-ASSETS.md)

有限循环群阶至少二，$|z_k|=1$。非空步长表 $D$ 可有重复，所有平均归一化。设

$$
E=\mathbb E_{s\in D,k}|z_{k+s}-z_kz_s|^2,\quad
\gamma=\min_{\chi\ne1}\mathbb E_{s\in D}(1-\Re\chi(s)).
$$

当 $\gamma>0$ 时至少有一个 Fourier 系数满足 $|\widehat z(\chi)|^2\ge1-E/\gamma$。

**证明。** 记 $\pi_\chi=|\widehat z(\chi)|^2$，Parseval 给出总和为一。对固定 $s$，误差为 $\sum_\chi\pi_\chi|\chi(s)-z_s|^2$。把 $z_s$ 换成加权均值只会减小，降到两份独立样本距离平方期望的一半。平均后不同特征标每对贡献至少 $\gamma$，故 $E\ge\gamma(1-\sum\pi_\chi^2)\ge\gamma(1-\max\pi_\chi)$。

**边界。** 步长生成全群时且仅此时 $\gamma>0$。单个生成步长也可能使 $\gamma$ 很小。该结论先锁定频率，未自动锁定整体常相位，例如把特征标乘一个常相位仍有同样的 Fourier 质量。

**推导线索**　[SPARSE-BISPECTRUM](../research-diffraction/SPARSE-BISPECTRUM.md) §1。
