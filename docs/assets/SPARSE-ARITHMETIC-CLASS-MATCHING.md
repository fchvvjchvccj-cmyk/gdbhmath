# 把余数类的余项与单个素数配对

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-s)　·　[双边大筛与稀疏算术](../contents/2027-01-01.md#area-5)

2027-01-01 · [大筛输入](SPARSE-ARITHMETIC-RESIDUES.md) · [任意预算的短段选取](SPARSE-ARITHMETIC-OPTIMAL-CLASSES.md) · [反求标记分布](SPARSE-ARITHMETIC-CLASS-INVERSE.md)

这一篇允许有正有负的向量权重。目标是同时近似整张余项表、它的二次型和一大类非线性统计量。所需输入只涉及小模数上的一次平均。无需假设权重的二次矩有极限，也无需素数元组猜想。

## 1　配对和光滑函数两个界

固定 $\mathbf b(p)\in\mathbb R^n$，$\|\mathbf b(p)\|\le C$，每个坐标都满足[式 (O1)](SPARSE-ARITHMETIC-OPTIMAL-CLASSES.md)中的估计，允许有符号的密度。范数取 Euclidean 范数。记 $\ell=\log M$，$e_M=(1+\log\ell)^2/\ell$，$\mathbb E_M$ 仍为 $M<m\le2M$ 整数平均。令

$$
L_m=\frac{\log m}{m},\qquad
 U_a(x)=-m\mathbf r_{m,a}(x)\quad(a\bmod m\text{ 单位类}),\qquad
 W_p=m\mathbf b(p)/p\quad(p>x).
$$

$a$ 和 $p$ 都按重数列出。两张表允许补可数多个零。对于 $x\ge m$，存在下述显式配对 $\sigma=\sigma(m,x)$，使得

$$
\boxed{\quad
  \mathbb E_M\sup_{x\ge m}L_m\sum_j
        \|U_j(x)-W_{\sigma(j)}\|^2\ll e_M .\quad}                   \tag{P1}
$$

配对规则是在 $x<p\le M\ell^8$ 中，每个非空类挑范数最大的一个与该类配对。其余全部与零配对。下标 $j$ 包括补入的零。

令 $\mathcal F$ 为所有 $h:\mathbb R^n\to\mathbb R$ 满足 $h(0)=0,\ \nabla h(0)=0$ 且梯度为 1-Lipschitz 的可微函数。还有较直接的统计量估计

$$
\boxed{\quad
 \mathbb E_M\sup_{\substack{x\ge m\\h\in\mathcal F}}
 \left| L_m\sum_a h(U_a(x))-L_m\sum_{p>x}h(W_p)\right|
          \ll e_M .\quad}                                           \tag{P2}
$$

从 (P1) 直接用柯西不等式一般只给 $O(\sqrt{e_M})$。(P2) 利用同一类里不同素数质量的乘积。因为 $|h(w)|\le\|w\|^2/2$，素数侧绝对收敛，且 $L_m\sum_{p>m}\|W_p\|^2\ll1$，由素数个数上界作二进求和即可。

例子取 $h(w)=w_iw_j$，容许将梯度界乘 2。于是

$$
\mathbb E_M\sup_{x\ge m}
 \left|m\log m\sum_a r_{m,a}^{(i)}(x)r_{m,a}^{(j)}(x)
        -m\log m\sum_{p>x}\frac{b_i(p)b_j(p)}{p^2}\right|\ll e_M.      \tag{P3}
$$

右边的素数主项甚至可随 $\log x$ 震荡。公式对任意给定的有界权重适用，只要求各坐标的一次估计 (O1)。这里和以下各处的隐常数允许依赖 $n,C$ 和给定的 (O1) 常数。

## 2　将大筛尾界改成全截点的一致界

用 $Y=M\ell^8$。由[余数篇 (J5)](SPARSE-ARITHMETIC-RESIDUES.md)，

$$
\mathbb E_M\,m\sum_a\|\mathbf r_{m,a}(t)\|^2
    \ll_N (\log t)^{-N}+M/(t\log t),\qquad t\ge 2M .                 \tag{P4}
$$

有符号情形可在每个坐标加上 $C$ 后再减去普通权重 $C$，用 (O1) 的线性和三角不等式。同样有 $\|\boldsymbol\rho_{m,a}\|\le C/\varphi(m)$，由任意单位方向的固定类估计取极限得到。

下面需要

$$
\mathbb E_M\sup_{t\ge Y} m\log m\sum_a\|\mathbf r_{m,a}(t)\|^2
            \ll\ell^{-5}.                                          \tag{P5}
$$

每个 $N_j=2^jY$ 到 $2N_j$ 的区间等分成 $\lceil(\log N_j)^3\rceil$ 段。在全部端点对 $\mathbf b$ 以及普通权重 1 都用 (P4)，取 $N=12$。端点处的最大平方范数不超过平方范数之和，其平均乘上 $\log m$ 后至多

$$
O\left(\ell\sum_{j\ge0}
     ((\log N_j)^{-9}+M(\log N_j)^2/N_j)\right)=O(\ell^{-5}).
$$

对网格小段 $(s,t]$ 内的任意位置，每个坐标的实际增量绝对值由该段的普通素数质量乘 $C$ 控制。普通质量至多为两个端点普通余项绝对值之和加 $O((\log s)^{-4}/\varphi(m))$。原权重主项的增量也满足后一个界。这个确定项取上述平方范数、最大值及均值后至多 $O(\ell^{-7})$，因为 $m/\varphi(m)$ 的平均有界。这就证明了 (P5)。对于 $x\ge Y$，素数一侧的平方和乘 $L_m$ 也只有 $O(\ell^{-8})$。

## 3　不同素数同类时付出的误差

先证一个乘积界，

$$
\mathbb E_M L_m
   \sum_{\substack{M<p<q\le Y\\m\mid q-p}}
       \|W_p\|\|W_q\|\ll e_M .                                     \tag{P6}
$$

在这里把 $W_p=m\mathbf b(p)/p$ 也用于 $M<p\le m$ 作上界。令 $p\in(S,2S]$、$q\in(T,2T]$，其中 $M\le S\le T\le Y$。与[式 (O4)](SPARSE-ARITHMETIC-OPTIMAL-CLASSES.md)一样，固定 $p$ 及 $j=(q-p)/m\le2T/M$。$j\le2\ell^8$。对普通素数在 $(p+jM,p+2jM]$ 的模 $j$ 单类用 (O1)，此时可取 $A=10,N=12$，得到 $O(jM/(\varphi(j)\ell))$ 个可能的 $q$。求和再除以模数个数，相容对的期望为 $O(ST/(M\ell^2))$。每对最多贡献 $O(M\ell/(ST))$。二进段对数为 $O((1+\log\ell)^2)$，故得 (P6)。

固定 $m,x<Y$，写

$$
V_a=\sum_{\substack{x<p\le Y\\p\equiv a\bmod m}}W_p,\qquad
 B_a=m\boldsymbol\rho_{m,a}\log\frac{\log Y}{\log x},\qquad
 R_a=m\mathbf r_{m,a}(Y).
$$

于是 $U_a=V_a-B_a-R_a$。在每一类中去掉最大的向量 $W_*$ 后，其余范数记为 $z_i$，最大者范数记为 $z_*$。则

$$
\|V_a-W_*\|^2+\sum_i z_i^2
     \le 2z_*\sum_i z_i+2\sum_{i<j}z_i z_j .
$$

这就以两倍的 (P6) 控制 $V$ 与素数的配对误差。空类按零处理。再用

$$
\max_a\|B_a\|\ll \frac{m}{\varphi(m)}
                   \frac{1+\log\ell}{\ell},\qquad
 \sum_a\|V_a\|\ll m\,\frac{1+\log\ell}{\ell}.                         \tag{P7}
$$

第二式用全体素数的调和和。因此
$\mathbb E_M\sup_{m\le x<Y} L_m\sum_a(\|B_a\|^2+\|V_a\|\|B_a\|)\ll e_M$。
加上 (P5) 和 $p>Y$ 的平方尾部，(P1) 得证。

最后对任意 $h\in\mathcal F$，沿线段积分梯度给出

$$
\begin{aligned}
 |h(u+v)-h(u)-h(v)|&\le\|u\|\|v\|,\\
 |h(u-v)-h(u)|&\le\|u\|\|v\|+\|v\|^2/2 .
 \end{aligned}
$$

第一式逐个并入向量，总代价由 (P6) 控制。第二式处理 $B_a$ 用 (P7)，处理 $R_a$ 用 (P5) 和柯西不等式。所需的 $L_m\sum_a\|V_a\|^2$ 对截点取上确界后平均有界，展开即为对角项加至多两倍的 (P6)。以上界均与 $h$ 无关，故得 (P2)。

## 4　阈值、预算与向量投影

对 $\|\theta\|\le1$ 和 $\tau>0$，令 $h_{\theta,\tau}(v)=[\langle\theta,v\rangle-\tau]_+$。它在阈值处有折角。仍有

$$
\mathbb E_M\sup_{\substack{x\ge m,\ \|\theta\|\le1\\\tau\ge\tau_0}}
 \left|L_m\sum_a h_{\theta,\tau}(U_a(x))
        -L_m\sum_{p>x} h_{\theta,\tau}(W_p)\right|
         \ll e_M/\tau_0,\qquad \tau_0>0 .                           \tag{P8}
$$

确切地，实数 $s,t$ 满足

$$
|[s+t-\tau]_+-[s-\tau]_+-[t-\tau]_+|\le |st|/\tau .
$$

若 $s,t\ge0$ 且都不超过 $\tau$，用 $(\tau-s)(\tau-t)\ge0$。若有一个至少为 $\tau$，合并带来的增加至多是另一个量。异号时，只有正数超过 $\tau$ 才会有损失，损失至多为负数的绝对值。两数均非正时差为零。另有 $h_{\theta,\tau}(v)\le\|v\|^2/(4\tau)$。将 $-B_a$ 和 $-R_a$ 也当成待合并的单项，重复第 3 节证明即可。

对任意 $g:\mathbb R^n\to\mathbb R$，$g(0)=0$ 且 Lipschitz 常数不超过 1，由 (P1) 同时有

$$
\mathbb E_M\sup_{\substack{x\ge m,\ g\\ k L_m\le K}}
 L_m\left|\operatorname{Top}_k(g(U_a(x)):a)
          -\operatorname{Top}_k(g(W_p):p>x)\right|
          \ll\sqrt{K e_M}.                                         \tag{P9}
$$

只须将一侧入选的至多 $k$ 行映射到另一侧，按配对误差用柯西不等式，再交换两侧。$K$ 可随 $M$ 改变，只有 $K e_M\to0$ 时保证右侧趋零。用 $g(v)=\pm v$ 分别处理标量的两个方向。对非负 $b$，素数侧的负方向恒为零，故 (P9) 在 $k\asymp m/\log m$ 时直接给出绝对极值。任意大预算的常数阶精度另用[选取定理](SPARSE-ARITHMETIC-OPTIMAL-CLASSES.md)。

## 5　如果有标记极限

若素数上 $\mathbf b(p)$ 的经验分布弱收敛到 $\mu$，则 (P2) 中的统计量在 $x=tm$、$t\ge1$ 时满足

$$
\mathbb E_M\sup_{\substack{t\ge1\\h\in\mathcal F}}
 \left| L_m\sum_a h(U_a(tm))-
        \int_t^\infty\int h(y/s)\,d\mu(y)\,ds\right|\to0 .           \tag{P10}
$$

对素数侧先在 $s=p/m>A$ 用 $O(1/A)$ 的平方尾界。在 $1\le s\le A$，标记和 $s$ 都在紧集上，$\mathcal F$ 的限制一致有界且等度连续。对 $s$ 分割、用有限函数网逼近，再对每个子段用素数定理和标记弱收敛即得，端点同样用分割夹逼。

例如 (P3) 的主项在 $x=tm$ 时可以替换为 $\mathbb E_\mu(y_i y_j)/t+o(1)$。对 (P8) 中的固定 $\tau>0$，$x=m$ 时相应的极限是

$$
\int_{\{z>\tau\}}\left(z\log(z/\tau)-z+\tau\right)d\mu(y),
       \qquad z=\langle\theta,y\rangle.                             \tag{P11}
$$

这里只用 $s\le C/\tau$。下面的[逆向定理](SPARSE-ARITHMETIC-CLASS-INVERSE.md)从模数平均的观测恢复 $\mu$，同时说明没有 $\mu$ 时仍能恢复哪些有限区间统计量。

## 6　素数模数与稀疏的模数表

前面的配对、光滑统计量和阈值公式还有一种加强，不能据此直接改变[任意预算定理 (O2)](SPARSE-ARITHMETIC-OPTIMAL-CLASSES.md)的取样方式。

任取固定 $D>0$，令 $\mathcal M\subseteq(M,2M]$ 为任何至少含 $M/\ell^D$ 个整数的表。允许按数据事后选表。$Y$ 改为 $M\ell^J$，$J$ 为依赖 $D$ 的固定充分大数。在 $\mathcal M$ 上均匀平均，则 (P1)–(P3)、(P8) 中的 $e_M$ 可以换成

$$
e_M\left(1+\mathbb E_{\mathcal M}
                                  \frac{m}{\varphi(m)}\right).       \tag{P12}
$$

(P9) 相应替换根号内的量。原式若有 $\tau_0$ 等因子照旧保留。由 $m/\varphi(m)\ll\log\log(3m)$，(P12) 仍趋零。特别地，只取素数模数时由素数定理可取 $D=2$，各误差仍为原量级。

**证明。** (P5) 的网格端点代价在稀疏表上至多放大 $O(\ell^D)$ 倍。取 $J\ge D+9$，(P4) 中取 $N\ge D+12$，网格端点部分仍为 $O_D(\ell^{-5})$。段内的确定性增量用 $m/\varphi(m)\ll\log\log(3m)$ 即足够。(P7) 中涉及的两项估计只需 $m/\varphi(m)$ 的一次平均。唯一还须处理的是 (P6) 中的素数对。

对每个 $m$ 分别估计。固定 $S,T$ 如第 3 节，令 $h=jm$，$1\le j\le2T/m$。素数 $S<p\le2S$ 且 $p+h$ 为素数的个数至多

$$
O\left(\frac{S}{\ell^2}\frac h{\varphi(h)}\right).      \tag{P13}
$$

将 $h/\varphi(h)$ 控制为 $(m/\varphi(m))(j/\varphi(j))$，再对 $j$ 求和，得到同类对数至多 $O((m/\varphi(m))ST/(M\ell^2))$，正是所需的逐模数版本。第一节至第五节的证明于是照用。

以下附 (P13) 的初等大筛证明，说明对 $h$ 的一致性。奇 $h$ 无解。偶 $h$ 时，记 $\mathcal S$ 为上述素数 $p$ 的集合，$Q=\lfloor\sqrt S\rfloor$。对每个素数 $l\le Q$，$\mathcal S$ 避开模 $l$ 的 $0,-h$，共 $\nu_l$ 个不同余数，$\nu_l=1$ 若 $l\mid h$，否则为 2。令

$$
F_l(a)=\frac l{l-\nu_l}{\bf1}_{a\notin\{0,-h\}\bmod l}-1,
 \qquad g_l=\nu_l/(l-\nu_l).
$$

此函数在模 $l$ 上平均为零，均方为 $g_l$，在 $\mathcal S$ 上为常数 $g_l$。对平方自由 $q\le Q$ 将 $l\mid q$ 的 $F_l$ 相乘，按中国剩余定理，Fourier 展开只含本原分母 $q$，归一化系数平方和为 $g(q)=\prod_{l\mid q}g_l$。在 $\mathcal S$ 上求和，柯西不等式给出

$$
|\mathcal S|^2g(q)\le
          \sum_{a\bmod q}^{*}\left|\sum_{p\in\mathcal S} e(ap/q)\right|^2.
$$

包含 $q=1$ 的常数项。由[加法大筛及其证明](SPARSE-ARITHMETIC-RESIDUES.md)，对 $q$ 求和后右侧至多 $O(S|\mathcal S|)$。

为下界左侧，只用 $l\le Q^{1/10}$。按权 $g(q)$ 在这些素数生成的全部平方自由乘积上归一化，即以概率 $\nu_l/l$ 独立选入 $l$。由 $\sum_{l\le z}(\log l)/l\sim\log z$，$\mathbb E\log q\le(1/5+o(1))\log Q$。因此 $q\le Q$ 至少保留一半总权重。总权重为

$$
\prod_{l\le Q^{1/10}}(1-\nu_l/l)^{-1}
 \ge \prod_{l\le Q^{1/10}}(1-1/l)^{-2}
                     \prod_{l\mid h}(1-1/l)
 \gg \ell^2\varphi(h)/h .
$$

这里 $l$ 仅遍历素数，最后用 Mertens 乘积。约去 $|\mathcal S|$ 即得 (P13)，空集时显然。该上界属于经典上界筛，参见[Selberg 筛讲义](https://web.math.princeton.edu/~gyujino/Selbergsieve.pdf)。本节用它消去近段配对对模数平均的依赖。

同理，对任意 $D>0$，除去 $O_D(M/\ell^D)$ 个模数后，(P1)、(P2)、(P8) 内部的各个上确界都有逐点界 $O_D(e_M(1+m/\varphi(m)))$（(P8) 另乘 $1/\tau_0$）。取更大的 $J,N$ 使网格端点的平均为 $O_D(\ell^{-D-6})$，用 Markov 不等式即可。其余各步已是逐模数控制。(P1) 使用这里相应的 $Y$，统计量本身不涉及 $Y$。
