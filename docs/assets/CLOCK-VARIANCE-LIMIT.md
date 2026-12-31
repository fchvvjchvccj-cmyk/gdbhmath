# 正交时钟的一次无偏读数，最坏相对方差的首项为 π²/q²

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-c)　·　[05　量子振幅估计的最优常数](../INDEX.md#t05)

2026-12-16 · [数学资产库](../MATH-ASSETS.md) · [加权路径](CLOCK-PATH-OPTIMUM.md) · [正弦时钟](SINE-CLOCK.md) · 纸面推导，待独立复核

## 1. 哪些测量纳入比较

固定 $q\ge2$，时钟相位向量为

$$
v(\phi)=\sum_{j=1}^q c_j e^{i(j-1)\phi}|j\rangle,\qquad
 \sum_j|c_j|^2=1,\qquad p=(1-\cos\phi)/2.
$$

各位置向量正交，可把每个位置携带的固定辅助向量并入 $|j\rangle$。先考虑输入为 $v(\phi),v(-\phi)$ 两种纯态的等权混合，$0\le\phi\le\pi$。在时钟上任取一个固定测量，报告实数 $\widehat p$，要求所有 $p$ 无偏。记

$$
R_q=\inf_{c,\,\text{测量}}\ \sup_{0<p<1}
       \frac{\operatorname{Var}(\widehat p)}{p(1-p)} .
$$

分母是一次伯努利抽样的方差。也可以要求分别对两个相位符号无偏并取两者中较大的方差，以下上下界仍成立。允许测量带经典随机化，读数限于 $[0,1]$ 时结论也成立。

沿用[加权路径篇](CLOCK-PATH-OPTIMUM.md)的 $\eta_n$，即在长度 $n$ 的概率列上最小化

$$
\eta(b)=1-2H(b),\qquad H(b)=\sum_{j=1}^{n-1}\frac{b_j b_{j+1}}{b_j+b_{j+1}}
$$

所得的值，分子分母同为零时记该项为零。则

$$
\boxed{\displaystyle
 \frac{\eta_q}{1-\eta_q}\le R_q\le\eta_{q-1}
 \le\frac{q-1}{q+1}\tan^2\frac{\pi}{q+1},
 \qquad R_q=\frac{\pi^2}{q^2}+O(q^{-3}).} \tag{1}
$$

上界来自优化 $q-1$ 条边的路径及[正弦时钟式 (1)](SINE-CLOCK.md)。下界对任意测量成立，使用的是 $q$ 个位置上的概率，故两个下标相差 1。

## 2. 一次傅里叶系数强迫的二阶矩

置 $Y=1-2\widehat p$。令 $B,C$ 分别为测量的第一、第二矩算子，即关于效果算子积分 $Y,Y^2$。有限二阶矩时 $C\ge B^2$，对测量 $E(dy)$ 展开

$$
C-B^2=\int (yI-B)\,E(dy)\,(yI-B)\ \ge0.
$$

有零振幅时只需在有效坐标中压缩测量。若最坏比值有限，取均匀相位平均的二阶矩也有限，平均输入在每个有效坐标上严格为正，足以保证该压缩的二阶矩存在。

无偏给出 $\mathbb E Y=\cos\phi$。比较对称混合的一次余弦系数，

$$
\frac12=\sum_{j=1}^{q-1}\Re(\overline c_j c_{j+1} B_{j,j+1}).
$$

写 $x_j=|c_j|^2$，对 $\phi\in[0,\pi]$ 取均匀平均记为上横线。相位符号混合消去正弦项，平均消去所有非零余弦频率。故

$$
\overline{\mathbb E Y^2}=\sum_j x_j C_{jj}
 \ge\sum_j x_j(B^2)_{jj}
 \ge\sum_{j=1}^{q-1}(x_j+x_{j+1})|B_{j,j+1}|^2
 \ge\frac1{4H(x)}
 \ge\frac1{2(1-\eta_q)}.
$$

倒数第二步是带权柯西不等式。若 $H(x)=0$，无偏的一次系数根本不可能成立。另一方面，若一个方案的最坏比值为 $R$，则

$$
\mathbb E Y^2=\cos^2\phi+4\operatorname{Var}(\widehat p)
 \le \cos^2\phi+R\sin^2\phi.
$$

平均得 $(1+R)/2\ge1/(2(1-\eta_q))$。若对每个符号分别无偏，先等权混合后没有均值间方差，故同样得到下界。

## 3. 相邻比值的递推给出首项

下面证明 $\eta_n=\pi^2/n^2+O(n^{-3})$。设 $\eta=\eta_n$，由[加权路径篇式 (3)](CLOCK-PATH-OPTIMUM.md)有严格递减序列 $1=t_0>\cdots>t_n=-1$，相邻两项 $a=t_{i-1}, b=t_i$ 满足

$$
\ell=a-b=\eta+(a^2+b^2)/2.
$$

这里 $\eta>0$ 由路径两端补零可知，试取均匀概率列得 $\eta\le1/n$。对 $n\ge2$，$\ell\le3/2$。令 $G(u)=\eta+u^2$，有

$$
\frac1\ell\int_b^a G(u)\,du=\ell-\ell^2/6,\qquad
 \max_{[b,a]}|G(u)-\ell|\le 2\sqrt{2\ell}\,\ell .
$$

第二式用 $\max(|a|,|b|)\le\sqrt{2\ell}$ 及 $\ell=(G(a)+G(b))/2$。

还需要 $G(u)\ge\ell/96$。写 $a=u+d,b=u-e$，其中 $d,e\ge0,d+e=\ell$，则

$$
\ell=G(u)+u(d-e)+(d^2+e^2)/2
 \le G(u)+|u|\ell+\ell^2/2 .
$$

若 $|u|\le1/8$，由 $\ell\le3/2$ 得 $G(u)\ge\ell/8$。若 $|u|>1/8$，则 $G(u)>1/64\ge\ell/96$。

最后用恒等式

$$
\frac1{G(u)}
 =\frac1\ell-\frac{G(u)-\ell}{\ell^2}
      +\frac{(G(u)-\ell)^2}{\ell^2G(u)} .
$$

在 $[b,a]$ 积分，三项的贡献依次为 $1,\ell/6,O(\ell)$，末项非负且估计常数与区间无关。对全部区间求和，$\sum\ell=2$，故

$$
n+O(1)=\int_{-1}^1\frac{du}{\eta+u^2}
       =\frac2{\sqrt\eta}\arctan(1/\sqrt\eta)
       =\frac\pi{\sqrt\eta}+O(1).
$$

于是 $\eta_n=\pi^2/(n+O(1))^2$，代回上下界即得 (1)。

**范围。** 结果适用于连续幂次 $0,\ldots,q-1$ 对应正交位置的一次时钟读数。它允许任意读出基和一般测量。没有证明每个有限 $q$ 的一般测量都以路径为最优，也没有给任意自适应量子查询算法的下界。若更换损失函数、允许偏差或直接访问含有额外参数信息的系统寄存器，则需重做第 2 节。
