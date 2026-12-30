# 第三轮 · 能通过反射低模数检验的单位权奇偶反例

整理　**Le Cao**　·　[首页](../../README.md) · [总索引](../README.md) · [素数分拆、量子方法与筛法](../contents/research-quantum.md)

2026-12-16 · [目录](README.md) · [系数矩阵](PHASE-MATRIX.md) · [短目标区间](PHASE-SIGNED.md)

**B 类纸面障碍。** 本文只在 $J=(.30M,.40M]$ 上替换反射端点，在 $I=[.60M,.70M)$ 仍使用真素数、真素因子和原相位。给出的集合一般含合数。结论是规定的一组解析输入不蕴含所需单侧估计，不是二元哥德巴赫的反例，也不是对原集合 $R$ 的子集下界。

## 1. 结论和量词

$M$ 为充分大偶数，$L=\log M$，$R_*=\exp(L^{1/10})$，$\lambda(q)=(-1)^{\Omega(q)}$，$f(n)=(\log n)\mathbf1_{\mathbb P}(n)$。固定 $0<\delta<1/2,\ A>0$，$Q=M^{1/2-\delta}$。存在一个依赖于 $M,\delta,A$ 的普通整数集合 $\mathcal P^*\subset J$。记 $f^*(n)=(\log n)\mathbf1_{\mathcal P^*}(n)$。它同时满足以下四点。

1. 每个入选整数无 $<R_*$ 的素因子，且其反射 $q=M-n$ 的计重素因子数为偶数。
2. 与真实素数作比较，对全部互素类和全部子区间有

$$
\sum_{d\le Q}\max_{(v,d)=1}\sup_{J'\subseteq J}
 \left|\sum_{\substack{n\in J'\\n\equiv v\bmod d}}(f^*(n)-f(n))\right|
 \ll_{\delta,A}M/L^A .\tag{1}
$$

3. 对 [Ramanujan 参考波](../research-diffraction/ARITHMETIC-BISPECTRUM.md) $R_d(n)=\mu(d)c_d(n)/\varphi(d)$，有

$$
\sum_{d\le Q}\sup_{J'\subseteq J}
 \left|\sum_{n\in J'}(f^*(n)-f(n))R_d(M-n)\right|
 \ll_{\delta,A} M/L^A .\tag{2}
$$

因此即使查看候选后再选任意复系数 $|\alpha_d|\le1$，这些**反射**混合项也不能以任意预定的固定对数精度排除它。
4. 在 $R_I^*=\{q\in I:P^-(q)\ge z,\ M-q\in\mathcal P^*\}$ 上，

$$
G^*=N_O^*=N_E^*=D_3^*=0,\qquad
 D_T^*=(2\kappa_4+O(1/L))V(I),\qquad S^*=-D_T^*. \tag{3}
$$

其中 $T=\sqrt M/2$，$O,E$ 是[供给篇](PHASE-SUPPLY.md)的两个盒子。因而 (1)、(2) 和单列密度、非负性、单位权与小素因子预筛等条件合在一起，仍不能推出任何 $D_T\ge c_0V,\ S\ge-\eta V,\ \eta<c_0$ 的联合结论。尤其不能只用这些条件证明原盒的逐点正比例供给。两个符号的末项已经互相矛盾，不需要估计 $\kappa_4$ 才能看出这一点。

## 2. Liouville 函数的全剩余类平均

先证辅助估计。$X\asymp M$，给任意固定 $\delta_0>0,N>0$，

$$
\sum_{d\le M^{1/2-\delta_0}}\max_{v\bmod d}
 \sup_{V\subset I}\left|\sum_{\substack{q\in V\\q\equiv v\bmod d}}\lambda(q)\right|
   \ll_{\delta_0,N}M/L^N . \tag{4}
$$

这里最大值包含非互素类。$V$ 和 $J'$ 始终只指连续区间。

**互素类。** 用 [Granville–Shao，定理 1.1(b)](https://arxiv.org/pdf/1706.05710#page=2)。$\lambda$ 为模长 1 的完全乘法函数，属于原文的 $\mathcal C$ 类。其素数限制是负的素数指示，满足经典 Bombieri–Vinogradov。Siegel–Walfisz 条件可以直接用加法指数和验证。由 [Davenport 估计，亦见 Green–Tao 的定理](https://annals.math.princeton.edu/2012/175-2/p03) 及

$$
\lambda(n)=\sum_{r^2\mid n}\mu(n/r^2),
$$

对 $r\le L^{N+5}$ 应用 Möbius 指数和的任意对数节省，大 $r$ 用平方倒数尾和，得 $\sup_\alpha|\sum_{n\le X}\lambda(n)e(\alpha n)|\ll_N X/(\log X)^N$。加法正交给每个类同样的单类界。原文定理于是给互素类相对其平均的总绝对误差。去掉平均时用

$$
\sum_{(n,d)=1,\ n\le X}\lambda(n)=
 \sum_{k\mid d}\mu(k)\lambda(k)\sum_{m\le X/k}\lambda(m) .
$$

$X/k$ 仍是固定幂，$\sum_{d\le X}\tau(d)/\varphi(d)\ll(\log(2X))^3$，精度可任意提高。

为容许每个模数自由选择端点，在固定定比段上先取 $\log^{P}X$ 个等长小段。端点落入网格的取整误差每模数 $\ll X/(d\log^P X)+1$。对所有网格点求和后，先前估计多付 $O(\log^P X)$，预先提高精度即可。此论证用于 $X$ 在 $[M^{1/2},M]$ 的尺度时对数等价。

**非互素类。** 写 $g=(v,d)$，$q=gm$。因完全乘法，原和模长等于模 $d/g$ 的互素类和，尺度为 $M/g$。将各 $g$ 的上界相加。$d/g\le M^{1/2-\delta_0}/g\le(M/g)^{1/2-\delta_0}$，故每份可用前段结果，$\sum_g 1/g$ 只耗一个对数。这一步使反射后出现的 $M-v$ 可以与模数不互素。

## 3. 一个不需要未知分拆数的偏置

令 $P_*=\prod_{p<R_*}p$，$W_*=\prod_{p<R_*}(1-1/p)^{-1}\ll L^{1/10}$。定义

$$
F_*(n)=W_*\mathbf1_{(n,P_*)=1}(1+\lambda(M-n)),\qquad n\in J .
$$

显然 $0\le F_*\le2W_*$。我们先对 $F_*$ 证明 (1)，再把实权改成单位集合。

**无符号部分。** 在 $n\equiv v\bmod d,\ (v,d)=1$ 上只筛 $p\nmid d$ 的素数。取 $k=\lceil C_N\log L\rceil$，按第 $k,k+1$ 层作 Bonferroni 夹逼。所有模数乘子 $e\le R_*^{k+1}=M^{o(1)}$。主项为

$$
\frac{|J'|}{d}\prod_{p\mid d,\ p<R_*}(1-1/p)^{-1}
   =\frac{|J'|}{\varphi(d)}(1+O(L/R_*)).
$$

总取整误差 $\ll Q M^{o(1)}$。每个模数的截断主项误差由
$\sum_{j\ge k}(\sum_{p<R_*}1/p)^j/j!$ 控制，$C_N$ 足够大时可省任意预定的对数幂。对 $f$ 本身用 [Bombieri–Vinogradov 最大端点形式](https://terrytao.wordpress.com/2015/01/10/254a-notes-3-the-large-sieve-and-the-bombieri-vinogradov-theorem/)，剔除高次素数幂的粗误差 $O(Q\sqrt M L^2)$ 也足够。

**有符号部分。** 对 $\lambda(M-n)$ 不能直接作同向夹逼。先以一侧截断替换筛指示，绝对差至多为相邻两侧的差，前段对非负单层的估计已足够。对保留的每个 $e$，$(e,d)=1$，中国剩余定理给 $q=M-n$ 在模 $de$ 的一个剩余类。令 $E(m)$ 为 (4) 的单模数最大值，则总重数至多 $\tau(m)$，

$$
\sum_{m\le M^{1/2-\delta/2}}\tau(m) E(m)
 \le \left(\sum_m E(m)\right)^{1/2}
     \left(\sum_m\tau(m)^2 E(m)\right)^{1/2}
 \ll_N M/L^N .
$$

最后用 (4) 的更高精度、$E(m)\ll M/m$ 和 $\sum_{m\le M}\tau(m)^2/m\ll L^4$。再支付 $W_*$ 即得 (1) 的实权版本。这里的固定指数余量 $\delta$ 用于容纳 $R_*^{k+1}$。没有证明可同时达到 $\sqrt M/L^B$ 的上限。

## 4. 变成 0–1 集合，检查两盒和参考波

按概率 $F_*(n)/\log n$ 独立选入 $n\in J$。该概率最终小于 1。每个区间及剩余类中，带 $\log n$ 的和偏离均值至多

$$
C L\sqrt{(M/d+1)L}
$$

以高概率同时成立。由有界独立变量的 Hoeffding 不等式，每次超限概率 $\le 2\exp(-2C^2L)$，而模数、类和整数端点的总组合只有 $M^{O(1)}$ 个。取足够大的绝对 $C$ 即可。求和后费用 $\ll L^{3/2}(\sqrt{MQ}+Q)$，有固定幂节省。对四因子数、双大半素数数等有限个整行掩码也可同时要求 $O(\sqrt{ML})$ 的无权偏差。概率法只用于证明存在，不主张知道一个有效抽样器。

凡 $q$ 为素数或者三因子，$1+\lambda(q)=0$，故这些行严格消失。对四因子和双大半素数，该因子等于 2。[短区间篇第 3 节第二步](PHASE-SIGNED.md)的模型比较逐点成立，取 $R_*$ 代替其中的 $R$。对四因子，$\sum_{q\in I,\Omega=4,\ P^-\ge z}1=(\kappa_4+O(1/L))h/L$，$h=|I|$。双大半素数的无反射计数为 $O(h/L^2)$，分格后同样可用模型比较。$1/\log n=1/L+O(1/L^2)$。因此四因子选中数量为 $(2\kappa_4+O(1/L))V(I)$，另两个小量可吸收，证明 (3)。

最后，(1) 若用于 $n\equiv M\bmod d$，还需补上 $(M,d)>1$。若公素因子 $<R_*$，真、假两列在该类全为零。否则总成本至多

$$
O\left(L\sum_{\ell\mid M,\ \ell\ge R_*,\ \ell\in\mathbb P}
       \sum_{\substack{d\le Q\\\ell\mid d}}(M/d+1)\right)
 \ll ML^3/R_*+QL^2 .
$$

展开 $c_d(M-n)=\sum_{k\mid d,\ k\mid M-n} k\mu(d/k)$，合并到每个 $k$ 后，绝对系数和 $\le\sum_{d\le Q,k\mid d}k/\varphi(d)\ll L^2$。把 (1) 原先精度提高三个对数幂，得到 (2)。

## 5. 反例真正排除了什么

这个反例允许 $M$ 改变时更换反射集合，且只控制 (1)、(2) 和列明的预筛。它没有保证所有非互素类的同位置统计，也不满足真素数的全部卷积恒等式。不适用于已给强度谱、带锚点的复双谱、同一组所有目标的真实素数列，或直接检查每个反射端点的素性。它解释了为何单列平均分布与反射方向的低模数参考波可以极准，两个三因子盒的真端点供给仍然需要独立证明。

## 6. 加强反例，保留合数供给和负项主常数

[联合筛法的独立奇偶模型](CROSS-PAIR-PARITY.md)也用偶数个素因子的替代表，并把指定类 $M\bmod d$ 的模拟推进到 $M^{1-\delta}$。这里进一步检验另一种输入。假设除 (1)、(2) 外，还能保证两个三因子盒都已获得正比例供给，甚至相位负项有正确的主常数。这是否够推出原始相位的单侧界？

**命题。** 对每个固定 $A,\delta$ 如第 1 节，在同一范围的全部 (1)、(2) 检验下，存在另一份单位集合 $\mathcal P^\dagger\subset J$，无 $<R_*$ 的素因子，且

$$
\boxed{\quad
 G^\dagger=0,\quad D_T^\dagger=\kappa V(I)+O(V(I)/L),\quad
 N_O^\dagger\ge\tfrac9{10}k_OV(I),\quad
 N_E^\dagger\ge\tfrac23 k_E V(I)/L .
 \quad} \tag{5}
$$

其中 $\kappa=\kappa_3+\kappa_4$。本节放弃第 1 节的纯偶要求，否则两盒为空。于是 $S^\dagger=-(\kappa+O(1/L))V(I)$，并且比任何常数 $\eta<c_0\le\kappa$ 所允许的下端更低。证明只用实际素因子区间和非负概率，保留的合数并非任意设定的形式变量。

### 6.1 二次权为什么能改变两盒

令 $\mathcal A_0=[z,\sqrt2 M^{1/4}]\cap\mathbb P$，

$$
k(q)=\#\{\ell\in\mathcal A_0:\ell\mid q\},\qquad
 h_\tau(k)=1-\tau k(4-k),\qquad 0\le\tau\le1/2 .
$$

对所有 $q\in I$（包括未预筛整数）均有 $0\le k\le4$，所以 $|h_\tau|\le1$。将第 3 节实权改成

$$
F_\tau(n)=W_*\mathbf1_{(n,P_*)=1}
                  [1+\lambda(M-n)h_\tau(k(M-n))]. \tag{6}
$$

它在 $[0,2W_*]$ 内。$q$ 为素数时 $k=0$，因此仍严格清零。$D_3$ 行中，$c>T$，$ab<2\sqrt M$，至少一个较小底数在 $\mathcal A_0$，由 $c>T$ 又有 $k\le2$，允许 $a=b$。乘数是 $\tau k(4-k)$，在 $3\tau$ 与 $4\tau$ 之间。原盒固定 $k=2$，边界盒至少 $k=1$。四因子行乘数在 $2-4\tau$ 与 2 之间，双大半素数固定为 2。

### 6.2 要重新证明的平均估计

需要 (4) 对 $\lambda(q)h_\tau(k(q))$ 一致成立。只说单列 $\lambda$ 抵消并不够。关键是多项式次数不超过 2，而任意两个所选素因子的乘积至多 $2\sqrt M$。

同第 2 节写 $g=(v,d)$，$q=gm$，$Y_0=M/g$，$d'=d/g$，剩余类变为互素类，且

$$
k(gm)=k(g)+\#\{\ell\in\mathcal A_0:\ell\nmid g,\ \ell\mid m\}.
$$

将 $h_\tau$ 用二项式系数展开，除常数项外，只需估计 $j=1,2$ 时

$$
b_j(m)=\sum_{\substack{uw=m\\u=\ell_1\cdots\ell_j\\
       \ell_1<\cdots<\ell_j,\ \ell_i\in\mathcal A_0,\ \ell_i\nmid g}}
            (-1)^j\lambda(w).
$$

每个 $m$ 的重数有绝对界。若 $d\le M^{1/2-\delta_0}$，$m\asymp Y_0$，则 $u\ge M^{.24}$，$w\gg M^{\delta_0}$，$D'=M^{1/2-\delta_0}/g\le\sqrt{Y_0}M^{-\delta_0}$。**这正是不能随意加三次项的地方。** 允许第三个因子以后，$w$ 在某些非互素类上可能没有固定幂长度。

将 $u,w$ 分成相对步长 $L^{-P}$ 的矩形，系数分别记作 $\alpha_u,\lambda(w)$，尺度 $U_1 W_1\asymp Y_0$。对任意区间截断，越过两条乘积边的整数各落在长 $O(Y_0 L^{-P})$ 的段内，逐模数平凡界总损失 $O(Y_0 L^{1-P}+D')$，位置可依赖模数。对每个内格用特征正交，连主特征一并保留。令 $d'=fk$，特征由模 $f$ 的本原特征 $\chi$ 导出。需上界的和为

$$
\sum_{fk\le D'}\frac1{\varphi(fk)}
 \sum_{\chi\bmod f}^{*}
 \left|\sum_{(u,k)=1}\alpha_u\chi(u)\right|
 \left|\sum_{(w,k)=1}\lambda(w)\chi(w)\right|. \tag{7}
$$

本式 $k$ 是模数因子，区别于 $k(q)$。若 $f\le L^{B_1}$，包括 $f=1$，对 $(w,k)=1$ 作容斥。对每个 $e\mid k,\ e\le\sqrt{W_1}$，完全乘法后对 $w/e$ 用第 2 节的加法指数和界，将 $\chi$ 作有限傅里叶展开至多另损 $f$。大 $e$ 直接计数。因此第二因子至多

$$
\ll_C \tau(k)(W_1 L^{-C}+\sqrt{W_1})
$$

任意固定 $C$ 均可，常数依赖 $B_1,\delta_0$。对 $f,k$ 求和仅损固定对数幂。若 $F<f\le2F,\ f>L^{B_1}$，按[大筛篇第 2 节](PHASE-SIEVE.md)固定 $k$，用两次乘法大筛，该块除去 $1/\varphi(k)$ 后至多

$$
\ll Y_0/F+Y_0/\sqrt{U_1}+Y_0/\sqrt{W_1}+F\sqrt{Y_0}.
$$

末项 $\ll Y_0 M^{-\delta_0}$。先取 $P$，再取 $B_1,C$ 支付格数与求和损失，得每个 $g$ 的界 $\ll_N (M/g)L^{-N}$，精度任定。最后对 $g$ 求和即证 (4) 的加强版。整个步骤没有要求三因子盒含真实反射素数。

第 3、4 节的容斥、取整与参考波证明现在原样适用，又因多项式系数一致有界，可在选取 $\tau$ 后再随机取整。

### 6.3 选择参数，保持负项的主常数

先按无偏概率 $W_*\mathbf1_{(n,P_*)=1}/\log n$ 定义 $d_j$ 为 $D_j$ 的期望，$j=2,3,4$。依前面的模型计算，

$$
d_2\ll V(I)/L,\quad d_3=(\kappa_3+O(1/L))V(I),\quad
 d_4=(\kappa_4+O(1/L))V(I).
$$

类似地两个盒的无偏期望为 $(1+O(1/L))V_O,(1+O(1/L))V_E$。现在用 (6) 除以 $\log n$ 作概率，总负项期望 $d(\tau)$ 关于 $\tau$ 仿射，

$$
2d_2+3\tau d_3+(2-4\tau)d_4
 \le d(\tau)\le 2d_2+4\tau d_3+2d_4 .
$$

有 $\kappa_4<\kappa_3/20$。确实四因子由[第二轮常数界](PHASE-SIEVE.md)有 $\kappa_4\le25/(4\cdot54432)$，三因子由 $st(1-s-t)\le1/27$ 和三角形面积得 $\kappa_3\ge27(.02)^2/4$。所以 $\tau=.23$ 时严格低于 $d_2+d_3+d_4$，$\tau=.35$ 时严格高于该数，对所有充分大 $M$ 成立。选择中间满足精确相等的 $\tau_M$，只涉及无偏模型，完全不需真实 $G$。

原盒此时被乘以 $4\tau_M>.92$，边界盒被乘以至少 $3\tau_M>.69$。在第 4 节的单位权取整中同时保留两盒与负项的计数，$O(\sqrt{ML})$ 的损失均小于固定余量。这就证明了 (5)。

**含义。** 该障碍甚至允许把 $D_T$ 的主项当已知输入。它没有复制真素数列的一切条件，特别没有要求同位置上所有合数倍数均消失。额外的正性来源必须能区分这个模型，或使用不在 (1)、(2)、(5) 中的真实算术信息。
