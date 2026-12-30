# 第七轮 · 单侧截断、小模数主项及两种带符号尾部

整理　**Le Cao**　·　[首页](../../README.md) · [总索引](../README.md) · [素数分拆、量子方法与筛法](../contents/research-quantum.md)

2026-12-16 · [总表](CROSS-PAIRS.md) · [分组与截断](CROSS-PAIR-SIGNED-GROUPS.md) · [文献审查](CROSS-PAIR-TWIST-AUDIT.md)

以下为逐个充分大偶数的无条件纸面推导。记 $L=\log M,\ D=\lfloor M^{1/3}\rfloor,\ R=M/D$。写 $n=rd$ 为被分解端，$m=M-n$ 为另一端。所有和限正整数，$\Lambda(1)=0$，$\Lambda$ 保留全部素数幂。

## 1. 精确公式及边界

$$
C_r=\sum_{\substack{d>D\\rd<M}}\mu(d)\Lambda(M-rd),\quad F_r=(\log r) C_r,\quad
 E=\sum_{r\ge2}|F_r|,\qquad B=\sum_{r\ge2}F_r .
$$

也定义 $C_1$，但 $F_1=0$。$r$ 的实际最大值是 $\lfloor(M-1)/(D+1)\rfloor$。用 $\log=1*\Lambda$ 和 $\mu*1=\mathbf1_{\{1\}}$ 得

$$
G_\Lambda=\sum_{1\le n<M}\Lambda(n)\Lambda(M-n)=A+B,\qquad
 A=\sum_{d\le D}\mu(d)\sum_{1\le r\le (M-1)/d}\log r\,\Lambda(M-rd). \tag{1}
$$

无整数端点取整误差。若 $(d,M)>1$ 或 $(r,M)>1$ 且 $\Lambda(m)\ne0$，某素数同时整除 $M$ 和 $m$，故 $m=p^j,p\mid M$。每个 $m$ 只有 $\tau(M-m)$ 个有序分解，故就算逐项取绝对值，总费用 $\ll L^2\sum_{p\mid M}L\tau_{\max}(M)=M^{o(1)}$，这里 $\tau_{\max}(M)=\max_{k\le M}\tau(k)$。这一估计也允许加任意固定次对数权。若需从真实 $\Lambda(m)$ 改用素数位乘 $\log m$，所有 $j\ge2$ 总费用至多 $M^{1/2+o(1)}$。在 $G_\Lambda$ 两端去幂只需 $O(\sqrt M L^2)$，由 $\sum_{p^j<M,j\ge2}\log p\ll\sqrt M$ 得。一般替代权不自动享有这些性质。

## 2. 两个标准输入及奇异级数

用[Vaughan 讲义中的最大形式 Bombieri–Vinogradov 定理](https://personal.science.psu.edu/rcv4/Bombieri.pdf)。对任意 $A_0>0$ 存在 $b=b(A_0)$ 使

$$
\sum_{q\le\sqrt M/L^b}\Delta(q)\ll_{A_0} M L^{-A_0},\qquad
 \Delta(q)=\max_{(a,q)=1}\sup_{0\le y\le M}
 \left|\sum_{\substack{m\le y\\m\equiv a\bmod q}}\Lambda(m)-y/\varphi(q)\right|.
$$

左极限同样受控。把 $m$ 改成 $M-t$ 后，对任意区间及有界变差函数 $w$，部分求和费用为 $O((\sup|w|+\operatorname{Var}w)\Delta(q))$，主项用 $dt/\varphi(q)$。区间端点允许依赖模数和目标。

另用 [Goldston–Yıldırım 引理 2.1 取 $j=1,k=M$](https://math.colgate.edu/~integers/d5/d5.pdf#page=16)，见 [Huang–Li 引理 1](https://arxiv.org/pdf/2005.03811#page=5)。固定 $0<\eta<1$，对 $M^\eta\le X\le M$ 一致有

$$
\begin{aligned}
 U_M(X)&=\sum_{\substack{d\le X\\(d,M)=1}}\mu(d)/\varphi(d)\ll_{\eta,A_0} L^{-A_0},\\
 V_M(X)&=\sum_{\substack{d\le X\\(d,M)=1}}\mu(d)\log(X/d)/\varphi(d)
       =\mathfrak S(M)+O_{\eta,A_0}(L^{-A_0}),\\
 \mathfrak S(M)&=2C_2\prod_{\substack{p\mid M\\p>2}}\frac{p-1}{p-2},\qquad
 C_2=\prod_{p>2}(1-(p-1)^{-2}).
 \end{aligned}\tag{2}
$$

**独立核对一致性。** 约去 $1/\zeta(1+s)$ 后的乘积为

$$
H_M(s)=\prod_{p\mid M}(1-p^{-1-s})^{-1}
 \prod_{p\nmid M}\frac{1-p^{-s}/(p-1)}{1-p^{-1-s}}
 =\sum h_M(a)a^{-s}.
$$

有 $H_M(0)=\mathfrak S(M)$。令 $\xi=1/\sqrt L$。第二个乘积的局部非常数项绝对和在 $\Re s=-\xi$ 为 $O(p^{-2+\xi})$。第一个乘积中 $p\le L^2$ 时 $p^\xi\le2$（充分大），用素数倒数和，$p>L^2$ 时用 $\omega(M)\ll L$，得 $\sum |h_M(a)|a^\xi\ll L^{O(1)}$。狄利克雷卷积的另一因子为 $\mu(k)/k$，经典素数定理的 Möbius 形式及分部求和给

$$
\sum_{k\le Y}\mu(k)/k\ll_A\log^{-A}(2Y),\qquad
 \sum_{k\le Y}\mu(k)\log(Y/k)/k=1+O_A(\log^{-A}(2Y)).
$$

常数来自 $1/\zeta(1+s)$ 在零点 $s=0$ 的导数 1。分 $a\le\sqrt X$ 和余下项，余下用 $X^{-\xi/2}$ 支付，即得 (2)，没有将 $M/\varphi(M)$ 当有界常数。

## 3. 小模数主项和局部版本

任给 $J>0$，有

$$
\boxed{\quad A=\mathfrak S(M)M+O_J(M/L^J).\quad} \tag{3}
$$

更一般地将 $rd$ 限在任一实区间 $I\subset[1,M)$，主项为 $\mathfrak S(M)|I|$，同一**绝对**误差。这里 $|I|$ 是实长。对 $d\le D$，可在 $I$ 上直接用 $w(t)=\log(t/d)$，总变差及上确界皆 $O(L)$。即使 $t<d$，该等差列在 $(0,d)$ 没有正整数项。用第 1 节去非单位项后，BV 给

$$
A(I)=\int_I\big[V_M(D)+\log(t/D)U_M(D)\big]\,dt+O_J(M/L^J).
$$

由 (2) 证毕。全段长度 $M-1$ 换成 $M$ 的差可吸收。也可只从 $d$ 积分到 $M$，单项积分为 $M\log(M/d)-M+d$，附加的 $\sum_{d\le D} d/\varphi(d)\ll D\log M$ 同样可吸收。$\log r$ 改为 1 时整个小模数和为 $O_J(M/L^J)$。

因此 $B=o(M)$ 等价于 $G_\Lambda=\mathfrak S(M)M+o(M)$。对一般偶数，后者强于只要求误差 $o(\mathfrak S(M)M)$ 的写法。$M=4^k$ 时两种写法一致。$E=o(M)$ 足够，但等价性没有证明。

**有限偏移的核查办法。** 对照整数方向[有限表](../research-integrality/MOBIUS-DATA.md)中 $2310\mid M$ 的样本。令

$$
A_0=\sum_{d\le D,\ (d,M)=1}\frac{\mu(d)}{\varphi(d)}
 [M\log(M/d)-M+d].
$$

严格有 $-B/M=(A_0/M-\mathfrak S)+(A-A_0)/M+(\mathfrak S-G_\Lambda/M)$，三项分别记录截断、短模数实际偏差和完整配对偏差。设 $p_0$ 为最小不整除 $M$ 的素数，$D<p_0^2$ 时第一项中的 $A_0/M$ 恰为

$$
L-1+1/M-\sum_{p_0\le p\le D,\ p\nmid M}
 \frac{L-1-\log p+p/M}{p-1}.
$$

例如 $9699690$ 的 $p_0=23$，满足该范围。$D<p_0^3$ 时再加所有合格异底二素数积的正项即可。这给出只读短模数即可比较的基准，未将有限偏移全部归因于它。同期的[相位方向边界篇](PHASE-MOBIUS-EDGE.md)也得到 (3) 和不完整项的有界变差估计。

## 4. 原余因子与剥去固定素数后的尾部

固定任意有限素数集 $S$，$P=\prod_{p\in S}p$。唯一写 $r=us$，$u\mid P^\infty,\ (s,P)=1$。设 $T_s=\sum_{r_S=s}F_r$，包括 $s=1$。记 $F_r(I),T_s(I)$ 为再限 $rd\in I$ 的和。对每个 $J>0$ 存在 $B_0(J,S)$，使对所有 $Y\ge\sqrt M L^{B_0}$ 一致有

$$
\boxed{\quad
 \left|\sum_{r\ge Y}F_r(I)\right|+
 \sum_{u\mid P^\infty}\left|
   \sum_{\substack{s\ge Y\\(s,P)=1}} F_{us}(I)\right|
 \ll_{J,S}M/L^J .
 \quad} \tag{4}
$$

因而 $\left|\sum_{s\ge Y}T_s(I)\right|$ 也满足此界，包含 $Y=M^{3/5}$。内和可各选 $Y_u$ 和 $I_u$，只需同一 $Y_u$ 下限。把 $S$ 取空即第一项。

**证明。** 固定 $u$，对 $(s,P)=1$ 用 $\sum_{e\mid(s,P)}\mu(e)$。固定 $u,e$ 后内层 $t=uds$ 要求 $ued\mid t$，$t\in I,\ t\ge udY$，权为 $\log(t/d)$。最大实际模数

$$
q=ued\le e M/Y\le P\sqrt M/L^{B_0}.
$$

$u$ 至多 $O_S((1+L)^{|S|})$ 种，固定 $u,e$ 时 $d\mapsto q$ 单射。非单位项按第 1 节处理，容斥至多多付 $2^{|S|}$。BV 精度多取 $|S|+3$ 个对数幂即够。若 $(ue,M)>1$，没有互素主项。否则剩下

$$
\int_I\sum_{\substack{D<d\le t/(uY)\\(d,M)=1}}
          \frac{\mu(d)}{\varphi(ued)}\log(t/d)\,dt .
$$

在 $\varphi(ue)$ 与 $\varphi(d)$ 中重复的底数给

$$
\frac1{\varphi(ued)}=\frac{1}{\varphi(ue)\varphi(d)}
       \prod_{p\mid(ue,d)}(1-1/p).
$$

改动 (2) 的有限个 Euler 因子即可，也可按 $d$ 与 $P$ 的公因数分开后套用 (2)，参数 $M$ 改为 $MP$ 并移除不互素公因数。具体地写 $d=ad'$，$a\mid P$，$(d',MP)=1$，两非空截点均 $\ge D/a$。因下端已为 $D$，常数主项在两截点相消，剩余为 $O_{S,J'}(L^{-J'}/\varphi(ue))$，任意 $J'$。积分求和即得 (4)。这是对 $u$ 可取绝对值的估计，对 $s$ 仍有符号。

**可容许的测试权。** 分部求和给每个 $u$ 在上述尾部乘任意总变差和上确界至多 $L^C$ 的 $s$ 权，仍有任意对数精度。特别是将尾部分为至多 $L^C$ 个预设或自选连续段，各段总和取绝对值后相加也成立。负部若在这一区域贡献 $\gg M$，则它的符号排列无法由对数幂个连续段见证。下界 $Y$ 的对数幂数在此结论中允许依赖 $C,J$。不能对所有 $s$ 分别选择符号。

## 5. 可直接用于判存的形式

令 $N_S=\sum_s[-T_s]_+$，$P_S=\sum_s[T_s]_+$。恒有

$$
G_\Lambda=A+P_S-N_S,\qquad \sum_s|T_s|=2N_S+B\le E .
$$

故每个充分大偶数上若 $N_S\le(2C_2-\delta)M$，则 $G_\Lambda\ge(\delta+o(1))M$，去幂后仍正。$N_S\le M$ 亦足够。取满足 (4) 的 $Y$ 时，单独对 $s<Y$ 的负部有同样的充分条件，尾部只需原带符号总和。进一步可只对任意一个尾部总和已证为 $o(M)$ 的截法用此准则。它没有推出原来全段的负部上界。
