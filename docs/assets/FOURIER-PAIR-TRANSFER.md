# 一份傅里叶误差同时控制所有区间和同模余数类的配对

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-f)　·　[19　共同目标与许可类](../INDEX.md#t19)

2026-12-16 · [数学资产库](../MATH-ASSETS.md) · [反射窗](REFLECTED-WINDOWS.md) · [素数的傅里叶近似](PRIME-FOURIER-MODEL.md) · [共同目标公式](COMMON-GOLDBACH-TARGETS.md)

**用途。** 对每个目标 $n$，先看数据再挑一个区间和一个模 $q$ 的余数类，检查其中 $x+(n-x)=n$ 的配对数。若替换前后两列的傅里叶和接近，一条均方估计可以同时处理所有这些选择。对区间只付出一个对数，对固定模数下的全部单个余数类不再付出 $q$ 倍。模数改变时，第 3 节另行计算代价。

本篇从项目的[反射内积](REFLECTED-WINDOWS.md)和[矩形放大中原序列与平移的比较](RECTANGLE-AMPLIFICATION.md)出发。这里控制有序配对的差，使用有限傅里叶展开和 Parseval 等式。以下为纸面推导，未作 Lean 核验。

## 1. 任意一族有共同系数上界的权重

对有限支撑的复数列，记 $e(t)=e^{2\pi i t}$、$\widehat f(\alpha)=\sum_x f(x)e(\alpha x)$，频率在 $\mathbb R/\mathbb Z$ 上。令 $f,g$ 支撑于整数 $[1,X]$，置

$$
\Delta=\|\widehat{f-g}\|_\infty,\qquad B=\|f\|_2+\|g\|_2.
$$

权重 $w$ 只作用在第一个加数上。设对所有允许的 $w$，在 $[1,X]$ 上有

$$
w(x)=\sum_{\lambda\in\mathcal L}c_\lambda(w)e(\lambda x),\qquad
|c_\lambda(w)|\le b_\lambda,\qquad \sum_{\lambda\in\mathcal L}b_\lambda=A.
$$

这里 $\mathcal L$ 是一张共同的有限表，频率可重复。记

$$
R_w(f;n)=\sum_x w(x)f(x)f(n-x).
$$

则

$$
\boxed{\left(\sum_n\sup_w|R_w(f;n)-R_w(g;n)|^2\right)^{1/2}
\le A B\Delta.}
\tag{1}
$$

**证明。** 对单个频率 $\lambda$，记 $f_\lambda(x)=e(\lambda x)f(x)$。有

$$
f_\lambda*f-g_\lambda*g=(f-g)_\lambda*f+g_\lambda*(f-g).
$$

调制只平移傅里叶和。由 Parseval 等式，右侧两项的二范数分别至多 $\Delta\|f\|_2$ 和 $\|g\|_2\Delta$。对每个 $n$ 先以 $b_\lambda$ 控制各项系数再取上确界，最后在 $\ell^2_n$ 中使用三角不等式即证。全程没有把同和配对的平方误作相关性的模平方。

**量词。** 只知道每个 $w$ 各自的系数绝对值之和不超过 $A$，并不直接给出 (1)。这里要在取过所有 $w$ 的上确界后仍有一份可求和的逐项上界。

## 2. 区间和同余条件的共同表

对固定整数 $q\ge1$，允许 $w(x)=\mathbf1_{x\in I}\mathbf1_{x\equiv a\pmod q}$，其中 $I\subseteq[1,X]$ 为任意实区间，$a$ 任意。把 $I$ 内整数视作模 $X$ 的一段。设

$$
\kappa_j(I)=X^{-1}\sum_{t\in I\cap\mathbb Z}e(-jt/X),\qquad 0\le j<X.
$$

由几何级数，$|\kappa_0|\le1$，对 $j\ne0$ 有 $|\kappa_j|\le 1/(2\min(j,X-j))$。再写

$$
\mathbf1_{x\equiv a\pmod q}=\frac1q\sum_{h=0}^{q-1}e(h(x-a)/q).
$$

相乘后，频率 $j/X+h/q$ 的表项有共同上界 $b_j/q$，其中 $b_j$ 取上面的区间系数界。故 (1) 可取 $A\ll\log(2X)$，得到

$$
\boxed{\sum_n\sup_{I,a}|R_{I,a,q}(f;n)-R_{I,a,q}(g;n)|^2
\ll \log^2(2X)\,B^2\Delta^2.}
\tag{2}
$$

当第二个加数也被要求落在某个区间 $J$ 和某个余数类 $b\bmod q$ 时，只需先验 $n\equiv a+b\pmod q$，再把 $I$ 换成 $I\cap(n-J)$。因此允许两端都随目标变化。两个模数不同时，若同余相容则合并到最小公倍数，要检查新模数是否仍在允许范围内。

## 3. 一次删去坏目标

允许模型 $g_q$ 随 $q$ 变化，令 $B_q,\Delta_q$ 按第 1 节定义。给定正阈值 $\tau_q$，存在一个整数集 $\mathcal E$，满足

$$
\#\mathcal E\ll\log^2(2X)\sum_{q\le Q}\frac{B_q^2\Delta_q^2}{\tau_q^2},
\tag{3}
$$

使每个 $n\notin\mathcal E$ 对每一个 $q\le Q$ 以及每一组 $I,a$ 同时有 $|R_{I,a,q}(f;n)-R_{I,a,q}(g_q;n)|\le\tau_q$。对 (2) 使用平方和计数，再按模数取并集即可。$\mathcal E$ 可选成所有违反者的集合，无需预先枚举具体的区间。

**本项目的参数。** 后续令 $D=\lfloor\exp(\lambda\sqrt{\log X})\rfloor$、$R=D^{1/1000}$，其中 $\lambda>0$ 为充分小的常数。若对所有 $q\le R$ 有

$$
B_q^2\ll X\log^C(2X),\qquad \Delta_q\ll XD^{-1/3},
$$

取 $\tau_q=XD^{-1/8}$。则

$$
\#\mathcal E\ll X\log^{C+2}(2X)\,D^{1/1000-2/3+1/4}
\ll XD^{-1/3}.
$$

只按 $q$ 求和一次。这里及以下 $D,R$ 是随 $X$ 增长的参数，不能把所得例外数误读成 $O(1)$。

## 4. 可迁移的变体

- 若第一端允许至多 $k$ 个不交区间的并，(2) 的右侧至多再乘 $k^2$。在同一份已选好的好目标上，单次误差则至多累积为 $k\tau_q$。
- 若 $x$ 端还乘一个有界变差权 $h(x)$，可用分部求和把它写成区间和的组合，误差至多乘 $\|h\|_\infty+\sum_{x<X}|h(x+1)-h(x)|$。这允许权随目标而变。
- 若两端的输入分别是 $f_1,f_2$，模型分别是 $g_1,g_2$，则 (1) 中的 $B\Delta$ 可替换为 $\|f_2\|_2\|\widehat{f_1-g_1}\|_\infty+\|g_1\|_2\|\widehat{f_2-g_2}\|_\infty$。证明中的两项逐一替换即可。
