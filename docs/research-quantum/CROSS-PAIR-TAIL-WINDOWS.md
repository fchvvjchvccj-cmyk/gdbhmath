# 第七轮 · 真实素数表的强猜想在每个长目标窗内几乎处处成立

整理　**Le Cao**　·　[首页](../../README.md) · [总索引](../README.md) · [素数分拆、量子方法与筛法](../contents/research-quantum.md)

2026-12-16 · [原式](CROSS-PAIR-DIVISOR-MAIN.md) · [临界常数](CROSS-PAIR-TAIL-LIMIT.md) · [总表](CROSS-PAIRS.md)

以下为无条件纸面推导。$7/9$ 窗口及逐列最大值与[量子相位](PHASE-MOBIUS-WINDOW.md)、[衍射](../research-diffraction/REFLECTION-AVERAGE.md)同期结果重合。这里直接用格的边界估计移动截点，并与逐点带符号尾部联用。$X$ 充分大，$\ell=\log X$，$M$ 在 $[X,2X]$ 的一个任意指定连续窗 $\mathcal H$ 内变动，长度 $H$。此处 $H$ 不是上一轮的平方根。定义加强量

$$
E^*_\rho(M)=\sum_{2\le r\le 2X^\rho}\log r\,
  \sup_I\left|\sum_{\substack{d>D(M),\ rd<M\\rd\in I}}\mu(d)\Lambda(M-rd)\right|.
$$

每个 $r,M$ 可分别选择实区间 $I$，$D(M)=\lfloor M^{1/3}\rfloor$。全量取 $\rho=2/3$ 即已覆盖一切非空列。

## 1. 结果与例外量词

固定 $0<\rho\le2/3,\ \epsilon>0$，若 $H\ge X^{(1+2\rho)/3+\epsilon}$，则对任意 $A>0$

$$
\boxed{\quad
 \left(\frac1H\sum_{M\in\mathcal H} E^*_\rho(M)^2\right)^{1/2}
   \ll_{\rho,\epsilon,A}X/\ell^A .\quad} \tag{1}
$$

特别是任意 $J,B>0$，每个 $H\ge X^{7/9+\epsilon}$ 的窗内，除 $O_{\epsilon,J,B}(H/\ell^B)$ 个偶数外，同时有 $E^*_{2/3}\le M/L^J$、$E\le M/L^J$ 和 $N_S\le M/L^J$。后两项由三角不等式得，不需要 $S$ 固定。异常集可以包含全部四的幂。

只需要判存时，使用[带符号尾部](CROSS-PAIR-DIVISOR-MAIN.md)并取 $\rho=1/2+\epsilon'$，足够小的固定 $\epsilon'>0$，则 $H\ge X^{2/3+\epsilon}$ 就可在同样例外量词下控制剩余小 $r$ 的绝对值，给出带任意对数精度的 $G_\Lambda$ 主项。这里仅作为新分解的应用，未主张改进经典 Goldbach 异常集。这个短窗推论只用带符号尾部，不能给全段 $E$ 相同的窗长。

## 2. 局部傅里叶输入

使用 Matomäki、Radziwiłł、Shao、Tao、Teräväinen [已发表论文](https://link.springer.com/article/10.1007/s00222-026-01408-6) 的[定理 1.1(i) 或推论 1.2(i)](https://arxiv.org/pdf/2411.05770#page=4)。固定 $\eta>0$，若 $Z^{1/3+\eta}\le h\le Z^{1-\eta}$，则除了测度 $O_{\eta,B}(Z/\log^B Z)$ 的 $x\in[Z,2Z]$ 外，

$$
\sup_{\beta\in\mathbb R}
 \left|\sum_{x<d\le x+h}\mu(d)e(\beta d)\right|
 \ll_{\eta,B}h/\log^B Z.
$$

$e(t)=\exp(2\pi i t)$。取整数 $h$ 时左边在 $[j,j+1)$ 恒定，故每个二倍段上的整数起点例外数也满足同界，另付 $O(1)$ 个端点。不得把“几乎所有起点”直接用于一个指定的等距划分。

## 3. 固定 $r$ 后再选择分段偏移

可先设 $H\le X^{1-\eta_0}$，其中 $\eta_0$ 为远小于 $\epsilon$ 的固定正数。更长的窗分成长度相近的短窗，允许预先把 $\epsilon$ 减小一半。固定 $r$，写 $N=X/r,\ h=\lfloor H/r\rfloor$。在 $d\le 2N$ 的范围删去 $d\le N/\ell^C$，对每个 $M$ 最多付 $O(N\ell^{1-C})$。选 $C$ 足够大。对所有其余起点尺度 $N/(2\ell^C)\le Z\le 3N$，有

$$
h/N^{1/3}\gg HX^{-1/3}r^{-2/3}\gg X^\epsilon,\qquad
 h/N\le X^{-\eta_0}.
$$

于是第 2 节的适用条件有固定幂余量。把整数起点的最大傅里叶和记为 $W(x)$。好起点用定理，坏起点用 $h$，分二倍段可得

$$
\sum_{N/(2\ell^C)\le x\le 3N,\ x\in\mathbb Z} W(x)
     \ll_B Nh/\ell^B .
$$

对 $x\bmod h$ 平均，存在同一个偏移，使所有以该偏移切分的整格 $J_x=(x,x+h]$ 有 $\sum_x W(x)\ll_B N/\ell^B$。每个 $r$ 允许不同偏移，但同一个 $r$ 的偏移供所有 $M$ 使用。与 $d\in(N/\ell^C,2N]$ 接触的整格均包含在已处理的起点范围，因 $h=o(N/\ell^C)$。

## 4. 平方均值与移动端点

对每个整格令 $a_x(rd)=\mu(d)$ 于 $d\in J_x$，其余零。定义 $b_x(m)$ 为 $\Lambda(m)$ 限制在 $m\ge1$ 且属于区间 $\mathcal H-rJ_x$ 的整数上，支撑长 $\le2H+O(1)$。则

$$
\|a_x*b_x\|_{\ell^2(\mathbb Z)}
 \le \|\widehat a_x\|_\infty\|b_x\|_2
 \ll W(x)\sqrt H\,\ell .
$$

这里傅里叶变换在加法圆周上，$\widehat a_x$ 的频率为 $r\alpha$，不损失 $r^{1/2}$。对每个 $M$，所有限制 $rd\in I,\ d>D(M),\ rd<M$ 与截后范围的交仍为一个区间，至多切开两个格。整格贡献对任意选择都由 $\sum_x |(a_x*b_x)(M)|$ 上界，边格最多付 $2h\log(2X)$。因此连同最初删段，每列的归一化平方均值根为

$$
\ll_B N\ell^{1-B}+h\ell+N\ell^{1-C}.
$$

最后在 $r$ 上用 Minkowski，$\sum_{r\le 2X^\rho}(\log r)/r\ll \ell^2$，$H/X$ 有固定幂节省。选 $B,C>A+5$ 得 (1)。这一证明允许把 $\Lambda(m)$ 换成任意一张固定的 $O(\ell)$ 有界序列，但不允许每个 $M$ 自选整张表。窗内的结论由真实算术序列的平移一致性得到。
