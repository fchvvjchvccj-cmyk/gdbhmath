# 不用环境维数，用一张向量表和相对熵控制带符号混合态

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-m)　·　[09　短窗口的平均抵消](../INDEX.md#t09)

2026-12-17 · [数学资产库](../MATH-ASSETS.md) · [带先验的符号判别](QUANTUM-SIGN-LOSS.md) · [反射行上的应用](REFLECTION-INFORMATION.md)

**动机。** 若算术只给向量和的二范数很小，把密度矩阵直接看作向量，转到迹范数一般要付维数平方根。下面用两套谱之间的连续权重重新编码，得到一张可提前固定的向量表和一个正半定余项。余项只付相对熵，允许非对易混合态。纸面推导，待复核，未作优先权判断。

## 1. 有限维引理

给定有限个密度矩阵 $\rho_i$ 和支撑包含全部 $\rho_i$ 支撑的参照态 $\sigma$。在 $\sigma$ 的支撑内工作。令 $p_i$ 是任意概率，$a_i$ 为实数且 $|a_i|\le p_i$。记 $\|\cdot\|_1$ 为迹范数，$\|\cdot\|_{\rm HS}$ 为 Hilbert–Schmidt 范数，$D(\rho\Vert\sigma)=\operatorname{tr}\rho(\log\rho-\log\sigma)$ 用自然对数。

对实参数 $b>1$，令

$$
\beta_b=\frac{\log b-1+1/b}{(1-1/b)^2}\ge\log b-1 .
$$

可预先构造一张矩阵表 $U_i$，只依赖 $\rho_i,\sigma,b$，与 $a_i,p_i$ 无关。它满足

$$
\boxed{\begin{aligned}
\|U_i\|_{\rm HS}&\le\sqrt b+1/\sqrt b,\\
\left\|\sum_i a_i\rho_i\right\|_1
&\le \left\|\sum_i a_iU_i\right\|_{\rm HS}
+\frac{\sum_i p_iD(\rho_i\Vert\sigma)}{\beta_b}.
\end{aligned}}
\tag{1}
$$

当 $b=e^{k+1}$ 时，向量长度为 $O(e^{k/2})$，最后一项至多是平均相对熵除以 $k$。该项无需加常数，也没有损失一个平方根。若 $\rho_i=\sigma$，这一行的余项恰为零。

## 2. 两套谱间用连续权重

固定一行，略去行号。令 $\rho u=\lambda_u u$、$\sigma v=s_v v$，取两套完整正交规范基，允许 $\lambda_u=0$，而 $s_v>0$。定义矩阵 $A$，行基用 $u$，列基用 $v$，

$$
\langle u,Av\rangle
=\sqrt{\lambda_u}\,\frac{(b+1)s_v}{\lambda_u+bs_v}\langle u,v\rangle,\qquad
B=\sqrt\rho-A .
$$

等价地，$\rho A+bA\sigma=(b+1)\sqrt\rho\,\sigma$，所以重特征值时选基不影响结果。关键的算子范数界是

$$
\|A\sigma^{-1/2}\|_{\rm op}\le \frac{b+1}{2\sqrt b}.
$$

为看清非对易次序，写出

$$
A\sigma^{-1/2}=\frac{b+1}{\sqrt b}
\int_0^\infty \sqrt\rho\,e^{-t\rho}\sqrt{b\sigma}\,e^{-tb\sigma}\,dt.
$$

逐项积分即可核对，零谱对应项恒为零。对任意单位向量 $x,y$，把左半因子作用于 $x$，右半因子作用于 $y$，对内积的积分用柯西不等式。两边各自的平方范数积分都至多为 $1/2$，因为对 $\lambda>0$ 有 $\int_0^\infty\lambda e^{-2t\lambda}\,dt=1/2$。由此得到所需上界。

令 $U=(2\sqrt\rho-A^\dagger)A\sigma^{-1/2}$。上式权重 $(b+1)s_v/(\lambda_u+bs_v)$ 落在 $[0,2]$，因此在同一对基下逐项比较得

$$
\|2\sqrt\rho-A^\dagger\|_{\rm HS}
=\|2\sqrt\rho-A\|_{\rm HS}\le2\|\sqrt\rho\|_{\rm HS}=2.
$$

这证明 (1) 第一行。记 $\operatorname{Re}Z=(Z+Z^\dagger)/2$。直接展开给出

$$
\rho=\operatorname{Re}(U\sqrt\sigma)+B^\dagger B .
\tag{2}
$$

由 $a_i$ 实，第一项在求和后可用 $\|\operatorname{Re}(Z\sqrt\sigma)\|_1\le\|Z\|_{\rm HS}\|\sqrt\sigma\|_{\rm HS}=\|Z\|_{\rm HS}$。余项正半定，只需控制 $\sum_i p_i\|B_i\|_{\rm HS}^2$。

## 3. 相对熵对余项的逐对控制

在两套基的配对上置 $q_{uv}=s_v|\langle u,v\rangle|^2$，$x_{uv}=\lambda_u/s_v$，以下省略下标。因 $\sum q=\sum qx=1$，

$$
D(\rho\Vert\sigma)=\sum_{u,v} q(x\log x-x+1),\qquad
\|B\|_{\rm HS}^2=\sum_{u,v} qx\left(\frac{x-1}{x+b}\right)^2 .
$$

$0\log 0$ 取零。对 $x>0$，

$$
\log x-1+1/x
=(x-1)^2\int_0^1\frac{t\,dt}{(1-t+tx)^2}.
$$

这是将 $(s-1)/s^2$ 从 1 积分到 $x$ 后换元。又有

$$
\frac{x+b}{1-t+tx}\ge \frac{b}{1-t+tb},
$$

交叉相乘之差为 $x(1-t)+b^2t$。所以

$$
x\log x-x+1\ge
x\left(\frac{x-1}{x+b}\right)^2
b^2\int_0^1\frac{t\,dt}{(1-t+tb)^2}
=\beta_b x\left(\frac{x-1}{x+b}\right)^2 .
$$

$x=0$ 直接成立。逐项相加得 $\|B\|_{\rm HS}^2\le D(\rho\Vert\sigma)/\beta_b$，结合 (2) 即得 (1)。标量比较使用精确的 $x\log x-x+1$，无需把 $x<1$ 时的负对数部分整块丢掉。

## 4. 参照可在真实先验揭晓前固定

给已知行先验 $\nu_i>0$，取 $\sigma=\sum\nu_i\rho_i$。对后来给定的 $p_i$，记 $\bar\rho=\sum p_i\rho_i$、$S(\rho)=-\operatorname{tr}\rho\log\rho$，令

$$
\chi_p=S(\bar\rho)-\sum_i p_iS(\rho_i).
$$

线性展开给出

$$
\sum_i p_iD(\rho_i\Vert\sigma)
=\chi_p+D(\bar\rho\Vert\sigma)\le\chi_p+\log D_0
\quad\text{若 }p_i\le D_0\nu_i.
\tag{3}
$$

最后一步来自 $\bar\rho\preceq D_0\sigma$ 和对数函数的算子单调性。可对两边加 $tI$，在逆矩阵上反转次序，用 $\log x=\int_0^\infty((1+s)^{-1}-(x+s)^{-1})\,ds$ 后令 $t\downarrow0$。另一种上界是由[量子相对熵的数据处理不等式，Watrous 定理 5.35](https://cs.uwaterloo.ca/~watrous/TQI/TQI.5.pdf#page=31)取 $D(\bar\rho\Vert\sigma)\le D(p\Vert\nu)$。

$\chi_p$ 是行号与所交出寄存器间的 Holevo 信息。若所有行再附上同一独立高熵态，它不变。即使开销允许很大的辅助空间，式 (1) 的尾项仍只看相对于先验的行号信息量。能否把第一项的向量和做小由具体问题决定，单有低信息量并不保证任意符号都难以判别。
