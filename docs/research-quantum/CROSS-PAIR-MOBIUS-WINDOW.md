# 第六轮 · 将不完整 Möbius 和的短窗扩大到平方根对数量级

整理　**Le Cao**　·　[首页](../../README.md) · [总索引](../README.md) · [素数分拆、量子方法与筛法](../contents/research-quantum.md)

2026-12-16 · [原四段记号](CROSS-PAIR-STRIPS.md) · [奇特征](CROSS-PAIR-BLOCK-ODD.md) · [总表](CROSS-PAIRS.md)

本篇只处理第五轮原权 $b_E,b_H$ 和原反射窗 $(.30M,.40M]$，不改变第六轮临界模型的 $B_j$。取 $M=4^k$，$L=\log M$，$w=M^{1/8},\ D=\sqrt M,\ Q_0=D/L^K$。下面为逐点无条件纸面推导。

## 1. 先配小素因子，再取绝对值

$t=t(n)$ 是 $n$ 的全部小于 $w$ 的素因子幂之积，$v$ 为原可见异底积，$|c(v)|\le1$。记 $B(n)=b(M-n)-b^\circ(M-n)$，$T_b\asymp M/L^3$。按原式

$$
J(R;\mathcal T)=\sum_{t(n)\in\mathcal T}B(n)
     \sum_{v\mid n}c(v) U_{t(n)}(R/v),\qquad U_t(x)=\sum_{u\mid t,\ u\le x}\mu(u).
$$

对 $R\in\{Q_0,D,M^{2/3},M^{3/4}\}$，一致于 $2\le V\le Y=\exp(o(L))$，

$$
\boxed{\quad
 \frac{|J(R;\ 1<t\le Y,\ P^-(t)\ge V)|}{T_b}
  \ll \frac{(1+\log Y)^2}{L\log V}+O(M^{-.01}).\quad} \tag{1}
$$

特别地，$V=2$ 时可去掉所有 $\log t\le o(\sqrt L)$ 的行。原[四段篇式 (5)](CROSS-PAIR-STRIPS.md)只处理 $\log t\le L^\delta,\delta<1/3$。若 $V=\exp(L^\beta)$，可去掉 $\log t\le L^\delta,\ \delta<(1+\beta)/2$ 的该部分。这里是代数截断的费用，不是对单个模数误差逐个估计。

令 $p=P^-(t)$。每对平方自由约数 $u,pu$ 的 Möbius 值相反，故精确有

$$
U_t(R/v)=
 \sum_{\substack{u\mid\operatorname{rad}(t)/p}}
  \mu(u)\,\mathbf1_{R/(pu)<v\le R/u}.
$$

即使 $p^2\mid t$，配对仍只用一次 $p$。每个窗对数长度为 $\log p$，无需用此前的 $\log t$。在这些窗内 $v\ge Q_0/Y\gg w$ 且 $n/(tv)\ge .30M^{1/4}/Y\gg w$，两者均无小于 $w$ 的素因子。因 $M$ 为二的幂，$b$ 和 $b^\circ$ 均只在奇 $n$ 上有质量，互素条件自动满足。

## 2. 模板也保留自身的小筛限

真实列使用[四段篇式 (3)](CROSS-PAIR-STRIPS.md)，每个 $t,u$ 的窗费用

$$
\ll \frac{M}{t L^4}(t/\varphi(t))^3(1+\log p)+O(M^{.97}).
$$

原证明只需 $t=M^{o(1)}$。确切地，$ts\le\sqrt{Mt}$，$s$ 为两个粗糙因子中较小者，余项仍为 $M^{.003+o(1)}\sum_{M^{1/8}\le s\le\sqrt{M/t}}((ts)^{1/2}+M(ts)^{-3/2})\ll M^{.97}$，实际双曲线模数还乘至多 $M^{.002}$ 的平方筛模数。

模板取 $y=\exp((\log L)^2)$，仅在 $P^-(q)>y$ 上有质量，单行上界 $\ll\log y/L^2$。固定较小粗糙因子 $s$，将另一因子记为 $h$。其范围包含在长度 $\ll N=M/(ts)$ 的段内，$N\ge M^{1/2-o(1)}$。同时筛

$$
h\not\equiv0\bmod \ell\quad(\ell\le M^{.01}),\qquad
 tsh\not\equiv M\bmod\ell\quad(\ell\le y).
$$

模 2 两个禁类合并，奇 $\ell\mid t$ 时第二禁类空，$s$ 没有这么小的素因子。剩余奇素数在 $\ell\le y$ 有两个禁类，其余一个。用支撑至 $M^{.05}$ 的 Selberg 平方权，取整误差 $\ll M^{.10}L^2$。主项分母至少为全乘积的固定比例，因为以全乘积归一化后 $\mathbb E\log d\le .01L+\log y+O(1)$，用 Markov 即可。故允许的 $h$ 数

$$
\ll \frac{N}{L\log y}(t/\varphi(t))^2 .
$$

此处去掉禁类的费用可由 $\prod_{\ell\mid t,\ell>2}(\ell-1)/(\ell-2)\ll(t/\varphi(t))^2$ 支付。乘模板权时 $\log y$ 抵消。$s$ 在对数长度至多 $\log p+\log(4/3)$ 的范围，按粗糙数倒数和 $\ll(1+\log p)/L$ 收尾。模板于是满足与真实列相同的上界。没有把有符号模板直接替换为某个未经筛选的主项。

## 3. 求和和精度

对所有窗求和。余项累积 $\ll M^{.97}Y^{1+o(1)}$。主项除以 $T_b$ 后至多常数乘

$$
\frac1L\sum_{\substack{1<t\le Y\\P^-(t)\ge V}}
 \frac{2^{\omega(t)}(t/\varphi(t))^3}{t}(1+\log P^-(t)).
$$

固定最小底数 $p$，其正幂总费用 $O(1/p)$，其他底数放宽到 $(p,Y]$ 任意次幂，欧拉积

$$
\prod_{p<r\le Y,\ r\text{ 素}}(1+2/r+O(r^{-2}))
       \ll(\log Y/\log p)^2.
$$

再由 $\sum_{p\ge V}1/(p\log p)\ll1/\log V$ 证 (1)。

同一模板上筛还将原来的 $|Z_1|\ll T_b(\log L)^3/L$ 改为

$$
\boxed{|Z_1|\ll_K T_b\log L/L.}
$$

在 $t=1$ 下直接取 $v\in(Q_0,D]$，每个位置的有序分拆上界由同样的 $s,h$ 计数给出。任一定比截点带只需 $O(T_b/L)$。这里仍未控制 $J(Q_0)$ 中全部 $\log t$ 达到 $\sqrt L$ 或更高的行，尤其最小素因子很小但其余小底数之积很大时。原来的两条逐偶数常数目标尚未解决。
