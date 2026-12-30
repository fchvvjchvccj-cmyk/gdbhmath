# 第六轮 · 二的幂模数上的局部奇特征矩

整理　**Le Cao**　·　[首页](../../README.md) · [总索引](../README.md) · [素数分拆、量子方法与筛法](../contents/research-quantum.md)

2026-12-16 · [离散模型](CROSS-PAIR-POWER-BLOCKS.md) · [第五轮混合矩](CROSS-PAIR-ODD.md) · [跨线改进](CROSS-PAIR-MOBIUS-WINDOW.md) · [总表](CROSS-PAIRS.md)

以下第 1–3 节无条件。参考 Li–Liu 预印本[第 3、8 节](https://hexagonmath.org/pdf/2612.01076v1#page=54)、衍射方向的[同份零点编号](../research-diffraction/ZERO-TWIST.md)及量子相位方向的[模 $2H$ 正交](PHASE-CRITICAL.md)。$M=4^k,\ H=2^k,\ L=\log M$。原三素数积的扭转与本篇两素数局部化是两个不同的问题。

## 1. 每块只需较低导子的奇特征

固定实光滑 $0\le f\le1$ 紧支撑于 $(0,1)$，设

$$
F(u)=f(Hu-j),\qquad G(v)=F(1-v),\qquad d=H/2-j\in\{1,\ldots,H/2\}.
$$

把 $F,G$ 在各自支撑外延零。以 $Q=2H$，写 $\mathbb E_Q^-$ 为全部模 $Q$ 奇特征的均匀平均，只有 $H/2$ 项。令

$$
P_\chi(F)=M^{-1/2}\sum_{n}\Lambda(n)\chi(n)F(n/M).
$$

若 $n,n'\in I_j$ 且为奇数，则 $|n-n'|<H$ 且 $2jH<n+n'<(2j+2)H$。故 $n\equiv\pm n'\bmod 2H$ 只可能正号相等。又 $2H\mid M$。因此

$$
W_j:=\frac1H\sum_{n\ {\rm odd}}\Lambda(n)\Lambda(M-n)f(n/H-j)^2
     =-H\,\mathbb E_Q^- P_\chi(F)\overline{P_\chi(G)} .\tag{1}
$$

直接取 $Q=M$ 也成立。$2$ 不能参加本题真配对。长度 $H$ 的任意段中，指数 $a\ge2$ 的幂有 $O(H^{1/a}+1)$ 个，按 $a\le \log_2 M$ 求和，幂次误差 $O(L^3/\sqrt H)$。用[逐块上筛](CROSS-PAIR-HYPERBOLA.md)的真配对上界换权，均匀得到

$$
W_j=\theta_j\frac{L^2}{H}
       \sum_{n\in I_j}P(n)P(M-n) f(n/H-j)^2+O_f(1/L).\tag{2}
$$

这里 $P$ 是素数位，$\theta_j=\log((j+1)H)/L$。在首块只用 $f$ 的固定内部支撑。真配对的预测是 $W_j\sim 2C_2\int_0^1 f(t)^2dt$，各块的归一化相同。

## 2. 函数方程配对有可算的位置项

用[第五轮第 3 节](CROSS-PAIR-ODD.md)的 $Z_\chi(M,F)$。每个本原诱导奇特征导子是 4 的倍数且只含素因子 2，故无缺失 Euler 项。平凡零点项为

$$
A(F)=M^{-3/2}\int F(u)u^{-2}(1-(Mu)^{-2})^{-1}du\ll_f H^{-2},
 \qquad A(G)\ll_f H^{-4}.
$$

因为首块也有 $u\gg_f 1/H$。$\mathbb E_Q^-P_\chi(F)$ 只见 $n\equiv\pm1\bmod Q$，所以模长 $\ll L/H$，$G$ 同理。令 $\mathcal Z_{j,\rm off}$ 为 $H\mathbb E_Q^- Z_\chi(M,F)\overline{Z_\chi(M,G)}$ 中**剔除**函数方程配对的部分。第二列在尚未取共轭之前，给 $s$ 配的是 $1-\bar s$，同重数逐份配，在临界线上即相同编号。保留实际实部，不要求 GRH。

记 $h(y)=\int F(u)G(yu)\,du$。其支撑在 $1<y\ll_f H$，与 1 的距离允许随 $H$ 缩小。Mellin 变换 $ \widetilde h(z)=\widetilde G(z)\widetilde F(1-z)$。同份配对时两个 $M$ 的幂正好相消。对共轭本原特征用显式公式，配对部分精确为

$$
-H\sum_{\substack{m\ge1\\m\equiv\pm1\bmod Q}}
       \epsilon_m\Lambda(m)h(m)
 -H\int_1^\infty \frac{h(y)}{y^2-1}\,dy,\qquad
 \epsilon_m=\begin{cases}1&m\equiv1,\\-1&m\equiv-1.\end{cases}
$$

若 $Q=M$，第一项为零。若 $Q=2H$，$m=1$ 无贡献，其他至多 $O_f(1)$ 个 $m\gg H$，有 $h(m)\ll_f1/(Hm)$，故第一项 $\ll_f L/H$。平凡零点和在 $y$ 靠近 1 时不能逐项忽略。改元 $v=yu$ 后

$$
\boxed{\quad W_j=D_j(f)-\Re\mathcal Z_{j,\rm off}+O_f(L/H),\qquad
  D_j(f)=H\iint F(u)G(v)\frac{u}{v^2-u^2}\,du\,dv .\quad}\tag{3}
$$

$D_j(f)$ 在本文是位置修正，不是高模数偏差。用 $Q=M$ 可将误差改为 $O_f(L/H^2)$。所有显式公式先固定 $M,j$，移线时不要求缩窗族具有统一的固定阶导数常数。

**首块与中点。** 代入 $u=(j+s)/H,\ v=1-(j+t)/H$ 得精确式

$$
D_j(f)=\int_0^1\!\!\int_0^1
 \frac{(j+s)f(s)f(t)/H}{(2d-s-t)(1+(s-t)/H)}\,ds\,dt .
$$

因此 $D_0(f)\ll_f H^{-2}$，一般 $D_j(f)\ll_f 1/d$。对距中点固定 $d$，

$$
D_{H/2-d}(f)\longrightarrow
 \tfrac12\int_0^1\!\!\int_0^1\frac{f(s)f(t)}{2d-s-t}\,ds\,dt .
$$

在最后一块先取极限再让 $f$ 单调趋于开区间指示，所得值为 $\log 2$。奇点可积。故首块和中心块使用同一个异编号矩常数会遗漏一整个常数项。该正项来自零点和的分解，未知的另一项仍可完全抵消它。

## 3. 高度与一个单侧充分条件

缩窗的变换没有第五轮固定形状权的同一衰减速度。对 $0\le\Re s\le1$，逐次在对数坐标作分部积分，任意固定 $a$ 均有

$$
|\widetilde F(s)|+|\widetilde G(s)|\ll_{a,f}(1+|\Im s|/H)^{-a}.
$$

支撑长 $1/H$ 且 $u\gg_f1/H$，每次对数微分至多付 $O_f(H)$。用每单位高度 $O(\log(Q(2+|t|)))$ 的零点计数，以及 $|M^{s-1/2}|\le H$，取 $T=H^{1+\epsilon}$，$a$ 充分大，则 (3) 的两列均可截到 $T$，代价 $O_{\epsilon,N,f}(H^{-N})$，$N$ 任取。这里未声称此高度最小。即使窗口左列的变换较宽松，右列仍在 $v\asymp1$ 附近收至 $1/H$。

对 $c>c_*$，若另有 $Q(J_0;c)\le(4\log(1/c)+o(1))H/L^2$，以及某个固定 $f$ 及 $\eta>0$ 使

$$
-\Re\mathcal Z_{0,\rm off}>2\log(1/c)+\eta ,
$$

则由 (2)、(3) 首块强制配对。更省单块库存输入的选择是[连续块篇第 5 节](CROSS-PAIR-BLOCK-MEAN.md)的合并窗。取 $K$ 为二的幂，$K=o(H)$，合并首 $K$ 块，令 $h_*=KH$，使用 $f(n/h_*)$，$Q=2h_*\mid M$。式 (1) 的归一化改为 $1/h_*$ 和 $M/h_*$，式 (3) 的实积分系数也改为 $M/h_*$。支撑比值 $\asymp_f M/h_*$，所以位置项 $\ll_f(h_*/M)^2$，$K$ 趋于无穷时无剩余类别名。幂次、平凡零点和换权误差仍为 $o(1)$。若 $\log h_*/L\to\theta$，只需

$$
-\Re\mathcal Z_{[0,K),\rm off}>4\theta\log(1/c)+\eta.
$$

$K\asymp H^\delta,\ \delta>2/15$ 时容量输入已无条件解决，RH 下 $K\asymp l^5$ 也可，$l=\log H$。这里的异编号符号条件均为额外未证假设。

## 4. 与上一轮的扭转混合矩对照

在第五轮原盒中，$d'=ab'\asymp H$，同份配对化成 $\sum_m\Lambda(m)\overline{\chi^*}(m)h(m/d')$，支撑 $m<2d'/3$。当 $M$ 为二的幂，奇特征的诱导值在非单位上同样为零。取 $Q=M$，单位项由 $m\ne d',\ m+d'<M$ 完全消失，平凡项乘 $\mathbb E_M^-\chi(d')=0$，故原盒同份配对严格为零。可沿用[衍射方向的滤波结果](../research-diffraction/ZERO-TWIST.md)把原固定光滑权的异编号矩截到 $L^\epsilon$ 并保留实部。本文没有证明原来 $.74B_E$ 的单侧条件，也不能据原三素数积窗口的估计推出两素数窗口估计。
