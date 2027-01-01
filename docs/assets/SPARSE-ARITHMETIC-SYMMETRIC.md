# 任意阶初等对称式在零点的整条对数多项式

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-s)　·　[双边大筛与稀疏算术](../contents/2027-01-01.md#area-5)

2027-01-01 · [集中定理](SPARSE-ARITHMETIC-PROFILES.md) · [真实整数的临界窗口](SPARSE-ARITHMETIC-SCALES.md) · [算例](SPARSE-ARITHMETIC-EXAMPLES.md)

各素数 $p$ 独立地以 $1/p$ 命中。令 $r\ge2$ 固定，$k=r-1$，$L=\log(1/\varepsilon)$，

$$
E_r=\sum_{p_1<\cdots<p_r,\ \text{均命中}}\frac1{p_1\cdots p_r},\qquad
 w_p=\frac1{p-1},\qquad T_L=\log L+B_*.
$$

这里 $B_*=\lim_{x\to\infty}(\sum_{p\le x}w_p-\log\log x)=B_1+\sum_p1/(p(p-1))$，$B_1$ 是素数 Mertens 常数。另记 $W_h=\sum_p w_p^h$，$h\ge2$。以下给出固定零点的纸面结论

$$
\boxed{\quad
 \Pr(E_r\le\varepsilon)=\frac{e^{-\gamma}}L
      \left(P_k(T_L)+O_k(L^{-1/2}(1+\log L)^k)\right).\quad}           \tag{E1}
$$

多项式全部系数由下式给出。置 $F_0=1$，$I_0=1$，对 $j>0$，

$$
\begin{aligned}
 F_j(u)&=\frac1{\max(u_1,\ldots,u_j,1-\sum_{i=1}^j u_i)},\qquad u_i\ge0,\\
 R f&=\int_0^\infty\left(f(u)-{\bf1}_{u\le1} f(0)\right)\frac{du}{u},
       \qquad I_j=R^{\otimes j}F_j,\\
 P_k(T)&=[z^k]\exp\left(T z+\sum_{h=2}^k\frac{(-1)^{h-1}W_h z^h}{h}\right)
                 \sum_{j=0}^k\frac{I_j z^j}{j!}.
 \end{aligned}                                                       \tag{E2}
$$

$[z^k]$ 作用于整个乘积。前两阶为

$$
\begin{aligned}
 P_1(T)&=T+2,\\
 P_2(T)&=\tfrac12\left(T^2+4T+6-4\log2-\pi^2/6-W_2\right).
 \end{aligned}                                                       \tag{E3}
$$

$W_2$ 是去掉重复素数的修正。对 $r=2$ 另有更小误差

$$
\Pr(E_2\le\varepsilon)=\frac{e^{-\gamma}}L
                    \left(\log L+B_*+2+O((1+\log L)/L)\right).       \tag{E4}
$$

## 1　先保留最小的 $k$ 个命中素数

命中素数几乎必然无限多。记最小的 $k$ 个为 $p_1<\cdots<p_k$，令

$$
P=p_1\cdots p_k,\qquad Z=\max(p_k,e^L/P)\ge e^{L/r}.
$$

小于等于阈值必须保证下一个命中 $>Z$。若 $Z=e^L/P>p_k$ 且下一个恰好等于 $Z$，单项已经等于 $\varepsilon$，其余项正，仍然失败。这份前缀及到 $Z$ 为止不再命中的概率是

$$
\prod_{p\le Z}(1-1/p)\prod_{i=1}^k w_{p_i}.
$$

条件于此事件，$E_r$ 仍可能因尾和而越过阈值。将含 $h$ 个尾素数的项合并，$1\le h\le r$，其期望至多

$$
\binom{k}{h-1}\frac{Z^{h-1}}{P}\frac1{h!}
                     \left(\sum_{p>Z}p^{-2}\right)^h
          \ll_r\frac1{PZ(\log Z)^h}\ll_r\frac{\varepsilon}{L^h}.
$$

因为从前 $k$ 个里面省略了 $h-1$ 个素数，它们都不超过 $Z$。Markov 不等式给出条件失败概率 $O_r(1/L)$。

由素数定理和 Mertens 乘积，统一有 $\prod_{p\le Z}(1-1/p)=(e^{-\gamma}/\log Z)(1+O(1/L))$。把有序 $k$ 元组改成无序限制下的全排列，得到

$$
\Pr(E_r\le\varepsilon)
   =\frac{e^{-\gamma}}{L k!}(1+O_r(1/L))
      \sum_{p_1,\ldots,p_k\ {\rm 互异}}
           F_k\left(\frac{\log p_1}L,\ldots,\frac{\log p_k}L\right)
                                     \prod_i w_{p_i}.                \tag{E5}
$$

求和包括 $p_i>e^L$。若在 $e^L$ 处截断，会漏掉常数项的一部分。

## 2　把素数求和变成一个线性算子

先允许所有素数重复。令 $\nu_L=\sum_p w_p\delta_{\log p/L}$。每个 $F_j$ 有界且一致 Lipschitz，因为分母至少 $1/(j+1)$。固定其余变量时，每一截面先增、可有平台、再减，总变差有统一上界。置 $a=L^{-1/2}$，$b=L^{1/2}$。

* 有某个变量 $>b$ 时按最大变量的二进区间求和。$F_j\le1/\max u_i$，$\nu_L([0,x])\ll 1+\log L+\log x$ 对 $x\ge1$ 成立。故此段误差为 $O_j(b^{-1}(1+\log L)^j)$。
* 其余变量中把 $u<a$ 的位置移到零。Lipschitz 性使误差 $O_j(a(1+\log L)^j)$。这段总质量为 $T_L+\log a+O_N(L^{-N})$，由带余项的素数调和和公式及 $\sum_{p>x}1/(p(p-1))\ll1/x$。
* 在 $[a,b]$，$\nu_L$ 和 $du/u$ 在任意子区间上的质量差为 $O_N(L^{-N})$，因为最小素数尺度已达 $e^{\sqrt L}$。逐个变量用有界变差和分部求和替换即可。其余每个变量至多贡献 $O(1+\log L)$ 的总质量。

所以一次求和可以按

$$
T_L\delta_0+\int_a^b(\delta_u-{\bf1}_{u\le1}\delta_0)
                                              \frac{du}{u}           \tag{E6}
$$

展开。这里仅声称在上述积分中的误差界。对于第二项的 $j$ 次张量积，补到 $0$ 和 $\infty$ 是合法的。若有小于 1 的坐标，将最小的那个记作 $v$，对应差分至多 $O_j(v)$，其余差分至多多出 $2^{j-1}$ 倍。若另有一个坐标大于 1，$F_j$ 与所有小于 1 的坐标无关，差分直接消失。因此只需在 $(0,1]^j$ 用 $\int_0^a(1+|\log v|)^{j-1}dv$ 控制漏项，及在 $(1,\infty)^j$ 用 $1/\max u_i$ 控制无穷远。$I_j$ 绝对收敛，补回的误差满足 (E1) 所需界。因 $F_k$ 中把若干变量置零就得到较低阶的 $F_j$，允许重复的 $k$ 重求和成为

$$
\sum_{j=0}^k\binom{k}{j} T_L^{k-j} I_j
                  +O_k(L^{-1/2}(1+\log L)^k).                       \tag{E7}
$$

## 3　清除重复素数

在指标集 $[k]$ 的集合分拆上用容斥。每个大小 $h$ 的块要求内部的素数相同，给因子 $(-1)^{h-1}(h-1)!$。可直接核对这一公式。把每个块排成一圈，就得到全部置换及其符号。对实际相同的指标类求和时，大小至少二的类内置换符号和为零。

对 $h\ge2$ 的块，素数权重变成 $w_p^h$。将该块的坐标置零，用 $W_h$ 代替整块求和，误差仍在 (E1) 的界内。先把任一坐标超过 $b$ 的部分按上节去掉，因 $w_p^h\le w_p$，同样上界足够。其余部分用 $\sum_p w_p^h\log p<\infty$ 及 Lipschitz 性，每块产生 $O_k(L^{-1}(1+\log L)^k)$。补回 $W_h$ 的尾部是指数小。剩下的单元素块套用 (E7)。

现在按各块大小和个数计数。大小 $h\ge2$ 的块除以 $h!$ 后权重是 $(-1)^{h-1} W_h/h$。单元素块的指数生成函数由 (E7) 给出，等于 $e^{T_L z}\sum_j I_j z^j/j!$ 至所需次数。乘起来并取系数即 (E2)。同时看到 (E5) 中求和为 $O_k((1+\log L)^k)$，所以其相对误差也在 (E1) 的界内。

## 4　手算低次系数

$I_1$ 在 $(0,1/2)$、$(1/2,1)$、$(1,\infty)$ 上的三段积分分别为 $\log2,1-\log2,1$，总计 2。为计算 $I_2$，利用

$$
F_j(u)=\int_0^\infty
      {\bf1}_{\max u_i\le t,\ \sum u_i\ge1-t}\frac{dt}{t^2}.
$$

$t\ge1$ 的部分给 $\int_1^\infty(\log t)^j dt/t^2=j!$。在 $t<1$ 时，作 $x_i=u_i/t$，$\lambda=1/t-1$。每个 $R$ 变成 $[0,1]$ 上的差分积分再加 $(\log t)\delta_0$。对 $j=2$，两个差分同时出现时，先积 $\lambda\ge0$ 给 $(x_1+x_2)-x_1-x_2=0$。交换积分是合法的，因为四个指标函数的差的绝对值对 $\lambda$ 的积分至多 $2\min(x_1,x_2)$。两个零点同时出现贡献零。因此

$$
I_2=2+2\int_0^1\frac{dx}{x}\int_0^x -\log(1+\lambda)\,d\lambda
      =2+2\int_0^1\log\lambda\log(1+\lambda)\,d\lambda
      =6-4\log2-\frac{\pi^2}{6}.
$$

末步展开 $\log(1+\lambda)$ 后用
$1/(n(n+1)^2)=1/n-1/(n+1)-1/(n+1)^2$ 求和。代回得 (E3)。

对 (E4)，将 (E5) 在 $p=e^{L/2}$ 处分开。大素数部分用 $\sum_{p>e^{L/2}} Lw_p/\log p=2+O(1/L)$。小素数部分是

$$
\sum_{p\le e^{L/2}} w_p
     +\sum_{p\le e^{L/2}}w_p\frac{\log p}{L-\log p}
  =T_L-\log2+\int_0^{1/2}\frac{du}{1-u}+O(1/L)
  =T_L+O(1/L).
$$

第二项用 $\sum_{p\le x}w_p\log p=\log x+O(1)$ 分部求和即可。最后乘 (E5) 中的因子。

**数值解释。** $B_*$ 约为 $1.03465$，$\varepsilon=10^{-4}$ 时，单取首项为约 $13.54\%$，(E4) 的括号保留常数后为约 $32.03\%$。在一亿个真实整数 $(10^8,2\cdot10^8]$ 上实测为 $29.949651\%$。这是用来展示修正项大小的对照。(E1)–(E4) 针对独立模型的零点，既未给该有限样本显式误差上界，也未证明任意移动区间的全部次项。真实整数的另一个尺度见[临界窗口](SPARSE-ARITHMETIC-SCALES.md)。
