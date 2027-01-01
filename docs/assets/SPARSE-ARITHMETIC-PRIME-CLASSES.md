# 只用素数模数也能恢复任意预算极值与常数项

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-s)　·　[双边大筛与稀疏算术](../contents/2027-01-01.md#area-5)

2027-01-01 · [整数版本](SPARSE-ARITHMETIC-OPTIMAL-CLASSES.md) · [一般系数对照](SPARSE-ARITHMETIC-SIEVED-MODULI.md) · [标记恢复](SPARSE-ARITHMETIC-CLASS-INVERSE.md)

这里的模数 $m$ 是素数。组成余项的求和变量 $p$ 也是素数，两者作用不同。取 $M<m\le2M$ 内的素数均值 $\mathbb E_{\mathbb P,M}$。沿用[式 (O1)](SPARSE-ARITHMETIC-OPTIMAL-CLASSES.md)的非负有界权重、余项、密度 $d$，及该篇的

$$
\ell=\log M,\quad\lambda\to\infty,\quad \lambda\le\log\ell,\quad
 X_0=M\ell e^{-\lambda},\quad \max(m,X_0)\le x\le2X_0,\quad
 P=M\ell/\lambda .
$$

## 1　每个素数收同一笔费用

取 $B=\lambda^{2/3}$，$Z=BP$，对 $x<p\le Z$ 排序

$$
s(p)=\ell b(p)/p-\lambda d/(m-1).
$$

记 $S_{m,k}$ 为前 $k$ 个正分之和，$A^*_{m,k}$ 为这些素数的模 $m$ 余数集合。仍写 $D_{m,k}(x)=\max_{|A|\le k}|r_{m,A}(x)|$。有

$$
\boxed{\quad
 \mathbb E_{\mathbb P,M}\sup_{x,k}
    \left(|\ell D_{m,k}(x)-S_{m,k}|+
           |\ell r_{m,A^*_{m,k}}(x)+S_{m,k}|\right)
                  \ll \lambda^{-1/3}.\quad}                        \tag{D7}
$$

$k$ 遍历所有非负整数。$d=0$ 时 $b$ 的正尾总质量由模 1 的 (O1) 小于任意固定对数负幂，(D7) 直接成立。以下取 $d>0$。

**连续极值。** 只要 $b(p)$ 在 $p\le z$ 上有经验弱极限 $\mu$，就有

$$
\begin{aligned}
 \mathbb E_{\mathbb P,M}\sup_{x,k}
   |\ell D_{m,k}(x)-\mathcal H(k\lambda/M,P/x,M/(m-1))|&=o(1),\\
 \mathcal H(K,T,v)
   &=\inf_{\eta\ge0}\left(K\eta+
       \int_{1/T}^{\infty}\int[y/t-vd-\eta]_+\,d\mu(y)\,dt\right).
 \end{aligned}                                                     \tag{D8}
$$

不需在任何固定非平凡余数类中假设弱收敛。特别在 $x=m$，预算无限制，得到

$$
\boxed{\quad \log m\,\max_A|r_{m,A}(m)|=
  d(\log\log m-\log\log\log m-1)
        +\int y\log y\,d\mu(y)-d\log d+o_{L^1(\mathbb P,M)}(1).\quad} \tag{D9}
$$

$0\log0=0$。固定域有限类函数时这两式中的误差分别为平均一致或平均绝对的 $O(\lambda^{-1/3})$、$O((\log\log M)^{-1/3})$。与[整数模数下的 (L8)–(L9)](SPARSE-ARITHMETIC-CLASS-LAW.md)相比，模数本身造成的随机项消失。例 $X^2+1$ 的不同根数权重，第三项的熵差恒为 $\log2$，没有 $4\mid m$ 的另一支。

## 2　除去零频率以后，强度几乎平坦

将 $\rho_{m,a}$ 在非单位类定义为零。记
$\widehat\rho_m(j)=\sum_{a\bmod m}\rho_{m,a}e(aj/m)$。均匀于 $R\ge2$，[式 (J12)](SPARSE-ARITHMETIC-RESIDUES.md)给出

$$
\sum_{r\le R}\ \sum_{j\bmod r}^{*}|\widehat\rho_r(j)|^2
                            \ll\log(2R).
$$

这是在模 $\operatorname{lcm}(1,\dots,\lfloor R\rfloor)$ 上用 Parseval 和固定类密度相容性得到的。对素数 $m$，所有非零频率已是本原分母，故

$$
\mathbb E_{\mathbb P,M} \sum_{j=1}^{m-1}|\widehat\rho_m(j)|^2
                       \ll\ell^2/M.                                \tag{D10}
$$

零频率为 $d$，所以由 Parseval、柯西不等式以及将 $d/m$ 改成单位类的 $d/(m-1)$，

$$
\mathbb E_{\mathbb P,M}
           \sum_{a\bmod m}^{*}|\rho_{m,a}-d/(m-1)|
                             \ll\ell/\sqrt M .
$$

这个误差即使乘 $\lambda$，仍远小于 (D7) 的尺度。

## 3　所用大筛必须区分支撑

需要的均方界是对 $2M\le t\le M\ell^2$ 及任意固定 $A>0$，

$$
\mathbb E_{\mathbb P,M}\,m\sum_a |r_{m,a}(t)|^2
                 \ll_A \ell^{-A}+M/(t\ell).                       \tag{D11}
$$

从全体整数的 (O7) 直接限制模数会多花 $\ell$，而对一般系数用[精确量级 (D1)](SPARSE-ARITHMETIC-SIEVED-MODULI.md)仍有一个缓慢发散的因子。所幸这里用的是支撑在大素数上的序列。

取 $Y=M\ell^{A+6}$。在 $Y$ 对整数模数均方界 (O7) 取足够大的指数，按模数数量放大至多 $O(\ell)$，即可把该处的右侧控制到 $O(\ell^{-A-2})$。把 $(t,Y]$ 分成 $(s,2s]$ 型段，末段可短。在一段上用

$$
c_n={\bf1}_{n\ {\rm 为本段素数}}\,b(n)/n,\qquad
           F(\alpha)=\sum_{n\le 2s}c_n e(n\alpha).
$$

应用 [Iwaniec 定理 2，式 (1.4)–(1.6)](https://ems.press/content/serial-article-files/39116#page=2)。取该文的 $Q=2M$、$N=\lfloor 2s\rfloor$、$D'=Q/\sqrt N$，以及该文的 $P$ 为小于 $M^{1/4}$ 的全部素数之积。此处 $N\le Q^2(\log Q)^{-8}$，$D'>M^{1/4}$，$\log D'\asymp\ell$，且 $c_n$ 的支撑与此乘积互素。由 Mertens 乘积，式 (1.6) 中的附加量为 $O((\log\ell)^{5/2}/\sqrt\ell)=o(1)$。于是

$$
\sum_{\substack{M<m\le2M\\m\ {\rm 素}}}
            \sum_{j=1}^{m-1}|F(j/m)|^2
           \ll\frac{M^2}{\ell}\sum_n |c_n|^2
           \ll\frac{M^2}{s\ell^2}.
$$

除以模数个数，得到 $O(M/(s\ell))$。这是现成的解析输入。

一段的余项增量在零频率用模 1 的 (O1)，可小于 $\ell$ 的任意固定负幂。因 $s\ge2M$，没有剔除 $p=m$ 的额外项。非零频率中减去的密度项由 (D10) 估计，本段的 $\log\log$ 增量仅 $O(1/\ell)$。Parseval 将全部频率的平方和还原为 $m$ 乘各类增量的平方和。对段取平方根再用三角不等式，$\sqrt{M/(s\ell)}$ 按几何级数相加，余下的 $O_A(1+\log\ell)$ 段误差由预留的对数次幂吸收。连同 $Y$ 的尾部即得 (D11)。

## 4　排序、预算和常数项

把[选取篇 (O5)](SPARSE-ARITHMETIC-OPTIMAL-CLASSES.md)中的密度先换为 $d/(m-1)$，由 (D10) 后的界，其代价已可忽略。$\epsilon=B^{-1/2}$，$\nu_a=r_{m,a}(Z)$，由 $[u-v]_+\le u^2/(4v)$ 得

$$
\mathbb E_{\mathbb P,M}
  \sum_{a}^{*}\big[\ell|\nu_a|-\epsilon\lambda d/(2(m-1))\big]_+
   \ll \frac{\ell^2}{\epsilon\lambda}
          \left(\ell^{-4}+\frac{M}{Z\ell}\right)
   \ll \frac1{\epsilon B}.
$$

所有可能超过半价的候选素数都小于 $C'P$，故 (O9) 的右侧为 $O(1)$。同类配对的误差逐个素数模数用[式 (P13)](SPARSE-ARITHMETIC-CLASS-MATCHING.md)，因为 $m/\varphi(m)$ 有界，在每个 $M<q\le U$ 的前缀同类对数至多 $O(U^2/(M\ell^2))$。按较大素数的二进段累加，得到 (O4) 同样的 $O(B/\lambda)$。此后 (O3)、(O5) 和原第 4 节的正负两方向比较逐字适用，$v_m=M/(m-1)$ 有上界，三项误差为

$$
O\big(B/\lambda+1/(\epsilon B)+\epsilon
                     +\log(2\lambda)/\lambda\big)=O(\lambda^{-1/3}).
$$

这证明 (D7)。

对 (D8)，实际收费和积分收费已经都是 $v_m d$，只需[连续化证明 (L3) 后的固定模数步骤](SPARSE-ARITHMETIC-CLASS-LAW.md)，模数直接取 1。因正分截点至多 $C'P$，积分截断在固定位置后没有误差。$b$ 为固定域有限类函数时，按各类型的调和和及计数在任意截点处求值，额外误差 $O((\log\ell)^2/\ell)$，同 (L5) 后的计算。取 $\lambda=\log\ell$、$x=m$、不限制预算，在 (D8) 取 $\eta=0$，按 (L7) 积分，$\log((m-1)/m)=o(1)$，即得 (D9)。

若还要从素数模数上的极值反过来恢复 $\mu$，可用[逆向篇第 6 节](SPARSE-ARITHMETIC-CLASS-INVERSE.md)。那里的有限预算只需 (P12)，这里的全部预算才使用了 (D11)。
