# 只给前若干个切比雪夫矩，负部积分最多能准到哪里

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-s)　·　[12　稀疏均值与负谱估计](../INDEX.md#t12)

2026-12-16 · [数学资产库](../MATH-ASSETS.md) · [负部的单侧多项式](NEGATIVE-SPECTRAL-MOMENTS.md) · [覆盖矩的有限对偶](../research-quantum/OBSERVATIONS.md)

无额外限制时，$|x|$ 的一致多项式逼近有经典的 Bernstein 阶数，参见 [Varga–Carpenter](https://www.math.kent.edu/~varga/pub/paper_150.pdf#page=1)。本篇限定零附近的**非零**谱质量，并直接构造两份有限谱。它们共享已知矩和零原子，仍有相应大小的负部差。全部推导在有限测度模型中进行。

## 1. 误差阶

固定 $\alpha\ge0$、$C>0$。考虑 $[-1,1]$ 上的有限支撑概率测度 $\nu$，满足

$$
\nu(0<|x|\le a)\le C a^\alpha\qquad(0<a\le1).
$$

给出第 0 至 $n$ 阶切比雪夫矩，每个实读数的绝对误差不超过 $\epsilon$，$0\le\epsilon\le1$。允许任意函数处理报告。估计 $\int(-x)_+\,d\nu$ 的最小最坏绝对误差为

$$
\boxed{\displaystyle \asymp_{\alpha,C} n^{-1-\alpha}+\epsilon .}\tag{1}
$$

即使再精确提供 $\nu(\{0\})$，结论不变。上界用[单侧逼近式 (1)、(4)](NEGATIVE-SPECTRAL-MOMENTS.md)，把该篇的尺度换成 $\lfloor(n-1)/s\rfloor+1$，$s$ 取固定且 $2s>\alpha+2$。有界小次数可调整常数。以下给出下界。

## 2. 令所有低次矩相同

取固定正整数 $a,h,B$，满足 $2a+1\ge\alpha$，$h\ge a+2$，$B>h+a+2$。本节的 $a$ 是整数参数。取 $n\ge2$，在 $M=8(B+h+a+1)n$ 个等距点 $t=2\pi j/M$ 上均匀平均，记作 $\mathbb E_M$。令

$$
K_n(t)=\left(\frac{\sin(nt)}{n\sin t}\right)^{2h},\qquad
 G_n(t)=n(n\sin t)^{2a}K_n(t)\cos(2Bn t).
$$

分母为零用连续值，故 $\sin t=0$ 时 $G_n(t)=0$。把质量 $G_n(t)/M$ 送到 $x=\sin t$，得到有限有符号测度 $\xi$。$K_n$ 只含偶频率 $|k|\le2h(n-1)$，傅里叶系数非负且和为 1，这是有限几何和的偶次幂。$G_n$ 的频率绝对值在

$$
[2Bn-2h(n-1)-2a,\ 2Bn+2h(n-1)+2a]
$$

内。乘上任何 $\deg P\le n$ 的 $P(\sin t)$，仍没有零频率或非零的 $M$ 倍频率。因此 $\int P\,d\xi=0$，包括总质量和一阶矩。这里从一开始就在有限网格上精确消去，未用数值积分近似。

## 3. 确认负部差没有同时消失

设 $u(t)=|\sin t|^{2a+1}$，写 $c_j=\int_{-\pi}^{\pi}u(t)e^{-2ijt}\,dt/(2\pi)$。有 $c_0>0$，$c_{-j}=c_j$。将 $\sin t\,u'=(2a+1)\cos t\,u$ 取第 $2j-1$ 个傅里叶系数给

$$
\frac{c_j}{c_{j-1}}=\frac{2j-2-(2a+1)}{2j+(2a+1)},\qquad j\ge1 .
$$

故 $j\ge a+1$ 时系数同号且 $|c_j|\asymp_a j^{-2a-2}$。最后的量级可将比值的对数写成 $-(2a+2)/j+O_a(j^{-2})$ 求和。级数绝对收敛。

展开 $K_n(t)\cos(2Bn t)$ 后，各项为 $e^{2ikt}$，系数非负且总和为 1，$|k|\in[Bn-h(n-1),Bn+h(n-1)]$。在有限网格上

$$
\mathbb E_M u(t)e^{2ikt}=\sum_{l\in\mathbb Z} c_{lM/2-k}.
$$

所有出现的下标绝对值均大于 $a$，所以同号。每项至少保留 $l=0$ 的量级 $n^{-2a-2}$。乘回 $n^{2a+1}$，并用一阶矩为零，得到

$$
\boxed{\displaystyle
 \left|\int(-x)_+\,d\xi\right|
 =\tfrac12\left|\mathbb E_M\big[|\sin t|G_n(t)\big]\right|\gg_{a,h,B} n^{-1}.}\tag{2}
$$

## 4. 两份合法概率谱及噪声

网格上 $|G_n(t)|\ll_{a,h} n(1+n|\sin t|)^{2a-2h}$。每个 $0<u\le1$ 内满足 $0<|\sin t|\le u$ 的点至多 $O(Mu)$ 个，因为网格含零点且 $\arcsin u\le\pi u/2$。对 $u\le1/n$ 使用更小的 $n(nu)^{2a}$，得该段总绝对质量 $O((nu)^{2a+1})$。对 $u>1/n$ 分成 $2^j/n<|\sin t|\le2^{j+1}/n$ 求和，因 $2a-2h\le-4$，总绝对质量为 $O(1)$。于是

$$
n^{-\alpha}|\xi|(0<|x|\le u)\ll_{\alpha,a,h,B}u^\alpha .
$$

记正负部为 $\xi^+,\xi^-$，二者总质量相同，均为 $b$，且在 0 均无质量。取充分小的固定 $c>0$，令

$$
\nu_\pm= c n^{-\alpha}\xi^\pm+(1-c n^{-\alpha} b)\delta_0 .
$$

两者都满足第 1 节的限制，零原子一致，前 $n$ 阶全部矩一致。由 (2) 得负部差 $\gg_{\alpha,C} n^{-1-\alpha}$。对同一报告，任何估计器至少一侧误差不小于差值的一半。

对于噪声，令 $v=\min(1,C)\epsilon$，两份谱取 $(1-v)\delta_0+v\delta_{\pm1}$。所有切比雪夫矩之差至多 $2\epsilon$，逐项取中点就有共同报告，负部差为 $v$。把两类下界取大即得 (1)。无噪声构造中只用了 $O_\alpha(n)$ 个网格点，允许非等权。

**适用范围。** $n=1$ 的下界也可直接沿用 $n=2$ 的共同报告。这里排除的是仅从有限矩及给定质量条件推出更小的统一误差。构造的原子没有被证明可写成真实莫比乌斯组的 $T_s/B_s$，也没有匹配预先固定的每个地址权。它不排除利用算术约束、直接访问各列或更强的相干查询另取更好的界。
