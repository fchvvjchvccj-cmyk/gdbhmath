# 第三轮 · 在无配对的整表上测量半素数常数

整理　**Le Cao**　·　[首页](../../README.md) · [总索引](../README.md) · [衍射、频谱与临界距离](../contents/research-diffraction.md)

[索引](README.md) · [联合筛法的原模型](../research-quantum/CROSS-PAIR-PARITY.md) · [多尺度估计](MULTISCALE.md) · [常数计算](FACTOR-BUDGET.md) · [完整性检验](COMPLETENESS.md)

2026-12-16。B 类纸面推导。下标 $p$ 在本篇遍历整数。$M$ 为充分大偶数，$S=\mathfrak S(M),\ L=\log M,\ l=\log L$。模型按目标 $M$ 分别构造，允许选合数。反射端 $n=M-p$ 的质因数分解始终用真实整数。这里检验一组估计能否强制下界，不构造哥德巴赫反例。

## 1. 共同选择两端

取 $y=\exp(l^2),\ P_y=\prod_{\ell\le y}\ell,\ W_y=P_y/\varphi(P_y)$，积取素数。对 $M/y<p<M-M/y,\ p\ne M/2$，规定边际概率

$$
\pi_p=\frac{W_y}{\log p}\mathbf1_{(p,P_y)=1}
        (1+\lambda(M-p)),\qquad \lambda(j)=(-1)^{\Omega(j)} .
$$

每个非平凡反射对独立抽一次，在两个位置中分别以 $\pi_p,\pi_{M-p}$ 选其中之一，以剩余概率全空。因两概率之和 $\ll l^2/L<1$，边际不变。$p\le M/y$ 恢复真素数，对应的另一端及中点全空。记实际的 0–1 表为 $A$，$f^\star(p)=\mathbf1_A(p)\log p$。逐对抽取保证

$$
(f^\star*f^\star)(M)=0.
$$

[原模型第 3 节](../research-quantum/CROSS-PAIR-PARITY.md)的上半段在去掉末段后仍为真素数。本篇两侧内段都用规定边际，故能在整个区间估计各因子层的贡献。

### 保留的同余检验

令 $D(d,a;I)$ 按原模型定义，以 $f^\star$ 为权，区间 $I\subset [1,M)$ 可跨中点。对固定 $A_0>0,\ 0<\xi<1/2$，可同时满足

$$
\sum_{d\le M^{1/2-\xi}}\max_{(a,d)=1}\sup_I|D(d,a;I)|
 +\sum_{d\le M^{1-\xi}}\sup_I|D(d,M;I)|
 \ll_{A_0,\xi} M/L^{A_0}. \tag{1}
$$

说明外部输入和范围。使用[原文式 (2)](../research-quantum/CROSS-PAIR-PARITY.md)的 Liouville 平均引理。该处从 [Granville–Shao 定理 1.1(b)](https://doi.org/10.1017/fms.2018.14) 得互素类版本，利用完全乘法除以公因数，再分网格取区间上确界。原证明对期望只使用 $q=M-p$ 属于 $[1,M]$ 的一个子区间。预筛按至多 $\lceil\log L\rceil$ 个小素数展开，每个乘积 $r\le y^{1+\lceil\log L\rceil}=M^{o(1)}$。通常的类转成模 $dr$ 的一个类。指定类先写 $q=dn$，再提取 $\lambda(d)$，只剩模 $r$、长度上界 $M/d$。与 $M$ 有公共大素因子的指定模数按 $\sum_{\ell\mid M,\ell>y}1/\ell\ll L/y$ 计费。截掉两端再恢复小素数，逐模数误差 $\ll (M/(yd)+1)L$，故期望的证明在全段有效。

对独立的无序对应用有界变量指数矩界。一个余类至多涉及 $M/d+1$ 对，每对至多贡献 $L$。同时对所有类和区间取偏差 $O(L\sqrt{(M/d+1)L})$，失败概率为 $o(1)$，总误差 $\ll M^{1-\xi/2} L^{3/2}$。可对 $d\le M$ 一次规定这个事件，选表本身无须知道 $\xi,A_0$。同样，对于至多多项式个确定的逐行权 $|w(p)|\le M^{o(1)}$，偏离期望超过 $M^{3/4}$ 的概率至多 $2\exp(-M^{1/2-o(1)})$，可在同一事件加入以下全部有限检验。

## 2. 截断和残差

由 (1) 对任意固定 $\xi>0,\ Q\le M^{1-\xi}$ 及 $|a_q|\le1$，

$$
\langle f^\star,G_a\rangle_M=
 M\sum_{q\le Q}a_q\frac{\mu^2(q)c_q(M)}{\varphi(q)^2}+O_{A_0,\xi}(M/L^{A_0}).
$$

这里只用[首轮约数展开](ARITHMETIC-BISPECTRUM.md)中系数 $\ll L^2$，指定类包含非互素类。对 $Q_0\le Q\le M^\kappa,\ 1/2<\kappa<20/39$，由[参考波 Gram 公式](REFLECTED-GRAM.md)可得

$$
\boxed{\ \langle f^\star-G_Q,f^\star-G_Q\rangle_M
 =-MS+O_{A_0,\kappa}(M/L^{A_0}).\ } \tag{2}
$$

$Q_0=\lfloor\sqrt M/L^B\rfloor$，固定 $B$。这次两项的幂次或任意对数余量均来自模型的加强版指定类分布。

还要验证**取绝对值后**的估计。对 $p$ 用 $f^\star(p)$ 加权，第二轮临界带界仍成立。用[原模型第 5 节](../research-quantum/CROSS-PAIR-PARITY.md)的全整数版本及 $\mathbb E f^\star(p)\ll l^2$ 处理随机行，恢复部分是真表子集。对所有整数区间同时集中。相同的全整数 $m_R$ 一阶矩逐步用于[混合相位篇第 1 节](MIXED-PHASE.md)，也给

$$
\sum_{p<M} f^\star(p)|G_{\sqrt M}(n)-V(n)|\ll_c M/L^c,\qquad n=M-p. \tag{3}
$$

其中异常集 $n<M/L^{40}$ 或 $n/\operatorname{rad}n>L^{80}$ 仍用 $\tau^2$ 平均值控制，$l^2$ 可吸收。更一般地，对每个内部幂次的 $R$，把 $G_R$ 换成 $\varphi(n)T_R(n)/n$ 也一样。

### 多尺度估计仍成立

[多尺度篇式 (1)–(3)](MULTISCALE.md)对这张表继续成立。给出补足细节，以免把 $O(l^2)$ 当成绝对常数。在其式 (5) 中，将反射端的素数对数权换成期望的上界 $2W_y\mathbf1_{(M-Bm,P_y)=1}$，只讨论随机部分。$W\ge\log y$ 时，筛 $m$ 到 $e^{W'}$，筛 $M-Bm$ 到 $y$，$W'=\min(W,\gamma L/20)$。$M$ 充分大时 $W'\ge\log y$。两条调和截断分别取 $\lfloor e^{W'/2}\rfloor$ 和 $\min(\lfloor e^{W'/2}\rfloor,\lfloor y\rfloor)$。若 $r\mid(B,M)$ 且 $r\le y$，整个门为零。否则第二条禁类只在 $r\mid MB$ 或 $r>y$ 缺失。直接用[有限筛第 2 节](../assets/SIEVE-OVERLAP.md)得到计数 $\ll_\gamma MS J(B)/(B W\log y)$，乘 $2W_y\ll\log y$ 后不超过原式 (5) 的量级。若 $W<\log y$，只筛 $m$ 到 $e^W$，因 $W_y\ll\log y\ll L/W$，也足够。故多尺度篇第 2–4 节逐项适用。适用于 $\tau$ 和 $\tau_4$ 的主项和例外项均不变。

把这些期望不等式转给实际表时，只需对 $G$ 的整数截断差、$V$ 的最小素因子与因子数截断、(3) 等逐行非负函数集中。总数是 $M$ 的固定幂，取值由 $L^{O(1)}\tau(n)^{O(1)}$ 控制。一般有界变差权再作分部求和。因而无需对所有逐行相位作概率并集。主项和全部这些绝对矩依然允许 (2) 达到负主量。

## 3. 恰有两个素因子的严格反例

$A^\star([u,v])$ 按[半素数篇](FACTOR-BUDGET.md)改用 $f^\star$，$0\le u\le v\le1/2$。有

$$
\boxed{\quad A^\star([u,v])=2\log\frac{1-u}{1-v}+o(1).\quad} \tag{4}
$$

特别是 $A^\star([0,1/2])\to2\log2>1$。证明仅用边际和一端的经典素数分布。

先固定 $0<u<v\le1/2$。$n=ab$ 时 $\lambda(n)=1$，期望在内段等于 $2 W_y\mathbf1_{(M-ab,P_y)=1}$。反射 $p\le M/y$ 或 $p\ge M-M/y$ 的总影响为 $O(ML^2/y)$，可把同一公式延至整段。对 $a$ 固定，$b$ 在 $(a,M/a)$，初始 $a,b>y$。每个 $\ell\le y$ 满足 $\ell\mid M$ 时无禁类，$\ell\nmid M$ 时剔除 $b\equiv M\bar a\bmod\ell$ 的一个互素类。预筛截断到 $j=\lceil\log L\rceil$ 阶。余项绝对值按 $j+1$ 个素数乘积 $d$ 的整除事件求和，$\sum 1/\varphi(d)\le(\sum_{\ell\le y}1/(\ell-1))^{j+1}/(j+1)!\ll_A L^{-A}$。$d\le M^{o(1)}$，区间上限 $X=M/a\ge\sqrt M$。对所有这些 $d$ 同时用[最大端点 Bombieri–Vinogradov](https://terrytao.wordpress.com/2015/01/10/254a-notes-3-the-large-sieve-and-the-bombieri-vinogradov-theorem/)，总余项对每个 $a$ 为 $O_A((M/a)L^{-A})$。乘 $\log a$ 对 $a$ 求和只损固定对数幂。主密度因子为

$$
W_y\prod_{\ell\le y,\ell\nmid M}\left(1-\frac1{\ell-1}\right)
 =S(1+O(L/y)).
$$

去掉 $\varphi(ab)/(ab)$ 的误差为 $O(M^{-u})$ 的相对量。由素数定理和分部求和，

$$
\frac1M\sum_{M^u\le a\le M^v}\log a\,(\pi(M/a)-\pi(a))
 \longrightarrow\int_u^v\frac{dx}{1-x}.
$$

求和取素数，$\sum_{a\le\sqrt M}\log a\,\pi(a)\ll M/L$。端点开闭至多每个 $a$ 差 1。$u=0$ 由第 2 节的小因子尾界令下端趋零，或先删 $a\le e^{\sqrt L}$ 再用平凡期望界 $O(l^2)$ 和 $\pi(M/a)\ll M/(aL)$。实际表按第 1 节集中，所有 $a$ 区间只需多项式次检验。得 (4)。

## 4. 在同一张表上核对高阶净项

记 $C_k^{\star,\pm}$ 为平方自由行的归一化正负贡献。对每个固定偶数 $k\ge2$，

$$
C_k^{\star,\pm}\longrightarrow 2B_k^\pm.
$$

先取全部底数 $>M^\rho$，按大小排序，固定前 $k-1$ 个，其积为 $d$。最后一个素数上限 $M/d\ge M^{1/k}$。与上节相同，$\lambda=1$，筛去 $M-dp_k$ 的小因子得到同一主密度。权 $(\pm v_k)_+$ 作为最后一个对数坐标的函数有 $O_k(1)$ 变差，故可分部求和。$\varphi(n)/n$ 换成 1 只损 $O_k(M^{-\rho})$ 的相对量。所有 $1/d$ 之和至多 $O_{k,\rho}(1)$。按[半素数篇第 2.3 节](FACTOR-BUDGET.md)的变量替换得到相应积分，再用多尺度尾界放回小底数。对 $k$ 和正负两部分的集中只需 $O(L)$ 个事件。取任意有限个 $k$ 的正负项之和，再用 (3) 所引用的因子数尾界取上极限，可知 $\sum_{k>K,\ 2\mid k}(B_k^++B_k^-)\ll_c e^{-cK/8}$。

令 $D_4=(\pi^2/3)\log2-(3/2)\zeta(3)$。由上节及[积分公式](FACTOR-BUDGET.md)，这张表对 $V$ 的预算为

|部分|归一化极限|
|---|---:|
|素数补数|0|
|两个不同底数|$2\log2$|
|四个不同底数|$-2D_4$|
|六个及以上偶数个不同底数|$1-2\log2+2D_4$|
|合计|1|

表中只列平方自由部分。含平方者先去小底数，余下个数 $\ll M^{1-\rho}$，以 $\tau^2$ 均值估计可忽略。真实素数补数在内段逐行被 $\lambda=-1$ 排除，恢复的小段可忽略。各项有独立计算，合计也可由 (3) 与混合主项交叉核对。

## 5. 这个反例的边界

整表同时满足反射超平方根指定类、共同窗绝对矩、多尺度连续性、参考波反射主项和真实补数的逐类符号。它使半素数项超过 1，残差达到整个负主量。任何只把这些检验作为输入、适用于任意 0–1 标签表的论证，都无法给出题求两条不等式。该结论没有否定真素数情形。

原模型[同位置式 (4)](../research-quantum/CROSS-PAIR-PARITY.md)的反证仍有效。在 $[M/4,M/2)$ 保持相同边际，同时把 $p\equiv0\bmod r$ 的事件加入集中。与真表相比，$M^{.12}<r\le M^{.24}$ 素数的同位置波总和相差 $(\log2+o(1))M/4$。若局部化到特定因子形状，真表上该读数可能只是未知供给乘一个常数。不能把局部化后的量当作已知主量。
