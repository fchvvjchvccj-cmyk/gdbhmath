# 第七轮 · 相同反射总量和低模数精度下的两种负贡献

整理　**Le Cao**　·　[首页](../../README.md) · [总索引](../README.md) · [素数分拆、量子方法与筛法](../contents/research-quantum.md)

2026-12-16 · [索引](README.md) · [高段分组](PHASE-MOBIUS-CUBES.md) · [共同表的窗口定理](PHASE-MOBIUS-WINDOW.md)

## 1. 障碍定理

对每个充分大的 $M=4^k$，存在两张非负实权表 $w_0,w_1$，也存在一对对数加权的零一候选表，具有下列性质。这里只替换 $\Lambda$ 所在的反射列，$\mu$ 保持真值。表可以依赖 $M$。记 $y\in[1,M)$，$L=\log M$，$z=\exp(\sqrt L)$。

1. 每张表在 $y\le M^{1/4}$ 及全部高次素数幂上与 $\Lambda$ 一致，其余被选行无素因子 $\le z$。零一版的其余权为 $0$ 或 $\log y$。真幂 $p^e,e\ge2$ 单独保留权 $\log p$。
2. 对每个固定 $A>0$ 和 $\theta<3/8$，两表都通过如下分布检验

$$
\sum_{q\le M^\theta}\max_{(a,q)=1}\max_{x<M}
 \left|\sum_{\substack{y\le x\\y\equiv a\bmod q}}w_i(y)
                   -\frac{x}{\varphi(q)}\right|\ll_{A,\theta} M/L^A .\tag{1}
$$

$D=\lfloor M^{1/3}\rfloor$ 在允许范围内。这里和下文的常数取充分大的 $M$ 即可，实权构造与最终挑选的零一表不随 $A,\theta$ 变化。
3. 两表的 $\sum_y w_i(y)\Lambda(M-y)$ 完全相同，$\sum_y w_i(y)w_i(M-y)$ 也完全相同。甚至每一项相同。低段 $A_D(w_i)=2C_2 M+O_A(M/L^A)$，两表的高段有符号总和均为 $O_A(M/L^A)$。
4. 有绝对常数 $\kappa>0$ 使

$$
\boxed{\qquad E(M;w_0)\ll_A M/L^A,\qquad
               N_S(M;w_1)\ge\kappa M L .\qquad}\tag{2}
$$

这里 $S=\{3,5,7,11\}$。下界在**整个分组完成之后**成立。它也适用于相同分组规则下的正质量，误差为任意对数负幂。第 5 节的加强版还能让第二张表对全部不含 $(M^{1/6},M^{1/4}]$ 内素数的余因子同时通过强界。

这不是两份真实素数子集。结论说明 (1)、保留全部真实高次幂、强制反射总量相同，甚至知道准确的有符号高段总量至任意对数精度，都不足以控制逐组负部。没有反驳真 $\Lambda$ 上的两个逐点猜想。零一版若要求先固定整张表再变动 $M$，本构造不提供反例。

## 2. 所用分布工具及细节

**莫比乌斯分布引理。** 对固定 $A,J,\delta>0$，有

$$
\sum_{m\le X^{1/2-\delta}}\tau(m)^J
 \max_{a\bmod m}\max_{Y\le X}
 \left|\sum_{\substack{b\le Y\\b\equiv a\bmod m}}\mu(b)\right|
 \ll_{A,J,\delta} X/\log^A X .\tag{3}
$$

互素类起点是经典莫比乌斯版 Bombieri–Vinogradov，参见 [Shao 第一页及其所引 Iwaniec–Kowalski 第 17 章](https://msp.org/ant/2017/11-4/ant-v11-n4-p06-p.pdf#page=1)。若使用减去均值的版本，要先把均值补回。由
$\mu(n)[(n,m)=1]=\sum_{h\mid n,\,h\mid m^\infty}\mu(n/h)$，
$h\le\sqrt X$ 用素数定理，$h>\sqrt X$ 用 $\prod_{p\mid m}(1-p^{-3/4})^{-1}=X^{o(1)}$ 付尾。故固定端点的均值项求和有任意对数节省。若使用按二倍段列出例外模数的版本，好模数用所列界，坏模数用 $X/m+1$，分段求和即可。最大前缀取间距 $X/\log^K X$ 的网格，网格误差由长度除以模数再加 1 控制，正网格点仍有幂次余量。权 $\tau^J$ 用 Cauchy、平凡界和 $\sum_{m\le X}\tau(m)^{2J}/m\ll_J\log^{O_J(1)}X$ 吸收。最后一式由局部 Euler 因子或整数阶除数矩给出。

为允许非互素类，写 $g=(a,m), m=gk,b=gt$。$g$ 非平方自由时全零。其余为 $\mu(g)\mu(t)[(t,g)=1]$，$t$ 在模 $k$ 的互素类。用上述 $h\mid g^\infty$ 展开，仅 $(h,k)=1$ 有贡献。最大值可上界为对 $g\mid m$ 的和。对 $h\le X^{\delta/2}$，$k\le X^{1/2-\delta}/g\le (X/(gh))^{1/2-\delta/2}$，且 $X/(gh)\ge X^{1/2}$。互素版给每个 $g,h$ 的上界 $X/(gh)$ 乘任意对数节省，$\sum \tau(g)^J/g\sum_{h\mid g^\infty}1/h$ 仅花对数幂。$h>X^{\delta/2}$ 时用 $X/(ghk)+1$。前一项对 $h$ 求和省 $X^{-\delta/8+o(1)}$，后一项按每个 $g$ 的 $h\le X/g$ 个数 $\le X^{1/4+o(1)}$ 计，乘总模数和除数权仍是幂次误差。这就证明 (3)，无需假设所有出现在反射端的类都互素。

**预筛展开。** 令

$$
V(z)=\prod_{\ell\le z,\ \ell\ {\rm prime}}(1-1/\ell),\quad
 W(y)=V(z)^{-1}[P^-(y)>z],\quad P^-(1)=\infty .
$$

$V(z)^{-1}\ll\sqrt L$。用相邻两阶 Bonferroni 展开筛条件，取阶数 $K=\lceil C_A\log L\rceil$ 和 $K+1$。每个平方自由模数 $u\le z^{K+1}=M^{o(1)}$，两截断差的密度至多
$(\sum_{\ell\le z}1/\ell)^K/K!\ll_A L^{-A}$
（按所需精度增大 $C_A$）。对约束 $y\equiv a\bmod q$ 的互素类，与 $u$ 不互素时无交，否则按长度除 $qu$ 再加 $O(1)$。故 (1) 对 $W$ 成立，主项为 $x/q$ 乘 $\prod_{\ell\le z,\ell\mid q}(1-1/\ell)^{-1}$，补足到 $x/\varphi(q)$ 的相对误差 $O(L/z)$。

下文将 $y=M-hb$。若 $(h,M)=1$，当 $(h,u)>1$ 时 $u\mid M-hb$ 无解，否则 $b$ 落入一个模 $u$ 的类。若 $(h,M)>1$ 且 $M=4^k$，$W(M-hb)=0$。附加模 $q$ 互素类后，$b$ 还须在模 $q/(q,h)$ 的一个类上。与固定模数的有限个类相交后，若有解即为一个模数

$$
m=\operatorname{lcm}(u,q/(q,h),c)
$$

的类，$c$ 固定。对 (1) 的扰动只用 $h=p$ 为奇素数。给定 $p,m$，$u\mid m$ 且 $q/(q,p)\mid m$，故重数至多 $2\tau(m)^2$。两截断之差以非负计数付费时，须处理 $u$ 与 $q$ 的重叠。由于 $(a,q)=1$，有交必 $(u,q)=1$，故可按区间长度除 $u q/(q,p)$ 再加 1 上界，固定模数的限制直接丢掉。又 $\sum_{q\le M^\theta}(q,p)/q\ll L$，常数与 $p$ 无关。上述尾界在乘有界符号时仍可用，因为绝对差由相邻两阶的非负差控制。无附加类时取 $q=c=1$ 即可。

## 3. 反射扰动与逐组下界

先对未修改的 $W$ 证明强界。固定 $2\le r<M/(D+1)$，置 $X=M/r\gg M^{1/3}$。用上一节的预筛展开、(3) 和最大端点，得

$$
\left|\sum_{d>D,\ rd<M}\mu(d)W(M-rd)\right|\ll_A X/L^A
$$

一致于 $r$。即使 $r$ 含任意多个素因子，$q=1$ 时每个 $u$ 至多贡献一个余类。乘 $\log r$ 再求和即得 $E(W)\ll_A M/L^A$。

令 $\mathcal P=\{p\text{ 素}:M^{1/6}<p\le M^{1/4}\}$，$\lambda=1/8$。写 $n=M-y$，构造

$$
W_1(y)=W(y)\left(1-\lambda [M/2<n\le3M/4][13\mid n][(n,Q)=1]
               \sum_{\substack{p\in\mathcal P\\p\mid n}}\mu(n/p)\right).\tag{4}
$$

充分大时 $p>13$。至多六个标记同时命中，故括号在 $[1/4,7/4]$。所有变动发生在 $y<M/2$，其对端 $n$ 是 13 的倍数且有另一个素因子 $p$，所以 $W(n)=W_1(n)=\Lambda(n)=0$。这解释了两种配对乘积逐项保持。

核验 (1)。固定 $p$ 后写 $n=pb$，$X=M/p\ge M^{3/4}$。对 $13\mid b,(b,Q)=1$ 按固定模数 $13Q$ 分余类。使用第 2 节的重数估计和 (3)，因 $\theta<3/8$，所有实际模数 $\le M^{\theta+o(1)}\le X^{1/2-\delta}$，某个固定 $\delta>0$ 适用。每个 $p$ 的总误差为 $O_{A,\theta}(X/L^A)$，包含截断余项 $O(M^{\theta+o(1)})$。$\sum_{p\in\mathcal P}1/p=O(1)$，所以可对 $p$ 直接相加。此处一开始就允许 $a$ 非固定且 $b$ 的类非互素。

考察 $s=p\in\mathcal P$。在变动行 $(n,Q)=1$，故同组只有 $r=p$ 能出现。$b=n/p>D$ 自动成立。对不同素数 $p,p'\mid n$，

$$
\mu(n/p)\mu(n/p')\ge0.
$$

若两者都非零，$p,p'$ 在 $n$ 中均仅出现一次，其余底数也不重复，故二者符号相同。若有重复，交叉项只可能为零。这正是同位置的相干性。保留对角即得

$$
T_p(W_1)-T_p(W)
 \le-\lambda\log p\!
 \sum_{\substack{X/2<b\le3X/4\\13\mid b,\ (b,Q)=1}}
       \mu^2(b)W(M-pb).\tag{5}
$$

右侧内和一致为 $(\Delta+o(1))X/4$，其中

$$
\Delta=\frac1{13}
 \prod_{\ell\mid Q}\frac{\ell-2}{\ell-1}
 \prod_{\ell\ {\rm prime},\ \ell\nmid 26Q}
              \left(1-\frac1{\ell(\ell-1)}\right)>0.
$$

核对如下。以 $\mu^2(b)=\sum_{a^2\mid b}\mu(a)$，先截到 $a\le L^3$，尾不超过 $O(\sqrt L\,X/L^3)$。对各 $a$ 固定 $a^2$ 和 $13Q$ 的条件，再筛 $M-pb$，要求 $p>z$。有冲突的类直接给零，其他素数禁一类。可在每个固定类的自由参数上用第 2 节两阶展开，代价 $M^{o(1)}$ 乘截断项数及余类数，合计仍是 $M^{o(1)}$。对 $2$，$b$ 必奇，归一因子抵消。对 13，$b$ 的指数必须恰一，归一密度 $(1/13-1/13^2)/(1-1/13)=1/13$。对 $\ell\mid Q$ 同时排除 $b=0$ 和 $pb=M\bmod\ell$ 两类。其余 $\ell\le z$ 已排除一个非零类，再排除 $\ell^2\mid b$，相对损失 $1/(\ell(\ell-1))$。补回 $a>L^3$ 的局部密度尾至多 $O(\sqrt L/L^3)$，$\ell>z$ 的平方条件对极限影响 $o(1)$，故乘积收敛且估计一致。

由 $\sum_{p\in\mathcal P}(\log p)/p=L/12+O(1)$ 及 $E(W)$ 的界，

$$
N_S(W_1)\ge-\sum_{p\in\mathcal P}T_p(W_1)
          \ge(\Delta/384-o(1))\,ML .\tag{6}
$$

若把 (4) 中的负号改为正号，同组成为正向偏差。固定 $13\mid n$ 确保没有花费真实配对，所有同位置交叉项均保号。这里没有把逐个 $b$ 的负部和误当成整个组的负部。

## 4. 补回素数幂和零一化

对 $W,W_1$ 同时将 $y\le M^{1/4}$ 和所有高次幂改成 $\Lambda(y)$ 的真值。至多 $O(\sqrt M L)$ 个位置，每列逐行大小 $O(L)$。对 (1) 总损失 $O(M^{\theta+1/2}L^2)$，对 $E$ 或 $N_S$ 的改变 $\ll_\epsilon M^{1/2+\epsilon}$，因为每个位置至多产生 $\tau(M-y)$ 种分解。共同修改后，若一端仍有不同，另一端是足够大的 13 倍数且有素因子 $p\ne13$，仍严格为零。

低段分部求和应用 (1)，非互素类也须核对。$M$ 为 2 的幂，$d$ 偶时 $y$ 必为偶数，表中只有 2 的幂，所以同[低段证明](PHASE-MOBIUS-EDGE.md)一样可忽略。于是两表 $A_D$ 均为 $2C_2M+O_A(M/L^A)$。$W$ 的 $E$ 界给第一张表的有符号高段为 $O_A(M/L^A)$，反射乘积相同再给另一张表同一结论。

若要求普通位置为零一选择，令同一位置的两表共享一个均匀随机数，各位置独立，以 $w_i(y)/\log y$ 的概率取 $\log y$。被强制保留的位置不变。因 $V(z)^{-1}=O(\sqrt L)$ 且 $\log y>L/4$，概率合法。共同位保持相同，原对端的零仍是零。用有界独立变量的指数不等式及多项式个事件的并界，可同时保证每个模 $q\le M^{3/8}$ 的每个前缀每类误差 $\ll L^{3/2}\sqrt{M/q+1}$，每个 $C_r$ 误差 $\ll L^{3/2}\sqrt{M/r}$。后一项用 $d\mapsto M-rd$ 单射。故 (1) 与负质量的附加误差分别为 $O(M^{11/16}L^{3/2})$ 和 $O(M^{5/6}L^{5/2})$，均有幂次余量。存在同一对表满足所有断言。

**模型限制。** 每个 $M$ 都需重新安排扰动。此例不保持逐块真配额、全族零点相容性、真实素数支撑或所有算术权的精确值。它检验的是在给定低模数精度下仅凭配对总量和预筛，能否迫使跨余因子正负平衡。参见[信息下限方向的相容性区分](../assets/ROOT-PAIR-INFORMATION.md)及[信息几何方向的固定支撑与可变支撑](../research-geometry/BLOCK-RADII.md)。

## 5. 两段相反扰动，保留全部未命中余因子

把 (4) 的 $\mu(n/p)$ 改为 $\sigma_p\mu(n/p)$。取

$$
\mathcal P_+=(M^{1/6},M^{1/5}]\cap\mathbb P,\quad
 \mathcal P_-=(M^{1/5},M^{1/4}]\cap\mathbb P,\quad
 \sigma_p=\begin{cases}1&p\in\mathcal P_+,\\
 -\sum_{\ell\in\mathcal P_+}1/\ell\ \big/\ \sum_{\ell\in\mathcal P_-}1/\ell&p\in\mathcal P_-.\end{cases}
$$

这使 $\sum_p\sigma_p/p=0$ **精确**成立。由素数倒数和，负端系数的模趋于 $\log(6/5)/\log(5/4)<1$。记改后列为 $W_2$。上述支撑、低模数与同一位置乘积证明只用 $|\sigma_p|\le1$，仍然成立。但 (5) 的交叉项不再逐项保号，须重新估计。

**统一计数。** 固定奇 $r\le M^{2/3}$，$(r,Q)=1$，取 $p\in\mathcal P$ 且 $p\nmid r$。令 $x=M/(rp)\ge M^{1/12}$，$a_r=\max(1/2,rD/M)$，$I_{r,p}=(a_rx,3x/4]$，颠倒时为空。对每个固定 $A$ 存在不依赖 $p$ 的数 $H_{r,M,A}\ll\sqrt L$，使

$$
\sum_{\substack{k\in I_{r,p}\\13\mid rk,\ (k,rQp)=1}}
 \mu^2(k) W(M-rpk)
 =\frac{M}{rp}\big(H_{r,M,A}+O_A(L^{-A})\big).\tag{7}
$$

不需要 $H_{r,M,A}$ 趋于某个极限。先去掉 $p\nmid k$，代价 $O(\sqrt L(x/p+1))$。截 $\mu^2$ 的平方约数到 $a\le L^{A+3}$，尾为 $O(\sqrt L\,x/L^{A+3})$。对 $(k,rQ)=1$ 按 $e\mid rQ$ 展开，对 $W$ 用第 2 节的截断。截断 $W$ 的误差可在尚未展开的精确零一条件上先付，以所有 $k$ 的相邻两阶差控制，随后在截断和中保留精确 $\mu^2$，或如下控制两种截断的交叉误差。对平方截断产生的绝对权 $\le\tau(k)$，Cauchy 及 $\sum_{k\le x}\tau(k)^2\ll x\log^3(2x)$ 足够，前提是相邻两阶差在此处有足够小的二阶矩。设 $j$ 为差的阶数，$Y_k$ 是 $M-rpk$ 的不同小素因子数，则差是 $\binom{Y_k}{j}$。其平方按两子集的并集大小 $t\in[j,2j]$ 展开，每个并集有至多 $3^t$ 种分配。故

$$
\sum_{k\le x}\binom{Y_k}{j}^2\le
 x\sum_{t=j}^{2j}\frac{(3\sum_{\ell\le z,\ \ell\ {\rm prime}}1/\ell)^t}{t!}
 +M^{o(1)} .
$$

$u$ 与 $rp$ 有公因子时无解，因为该公因子为奇素数且不整除 $M$。故取 $C_A$ 更大即可。

余下每项要 $k$ 为某个 $l=\operatorname{lcm}(a^2,e,13/(13,r))$ 的倍数，且 $u\mid M-rpk$。若 $(u,r)>1$ 则无解，若 $(u,l)$ 有奇素因子也无解。若 $2\mid u$，因 $M$ 偶、$rp$ 奇，要求 $k$ 为偶数，允许 $2\mid l$。所有相容性均与 $p$ 无关，因为 $p>z$。相容时个数为 $|I_{r,p}|/\operatorname{lcm}(l,u)+O(1)$，此处长度指实长正部。全部取整代价为 $M^{o(1)}$，包括 $\tau(rQ)$，相对于 $x$ 有幂次余量。主项除以 $x$ 即所求的 $H_{r,M,A}$，其大小由原非负和的平凡上界得到。

**消去未命中项。** 对 $p\nmid r$ 写 $n=rpk$。有

$$
\mu(n/r)\mu(n/p)=\mu(pk)\mu(rk)
 =-\mu(r)\mu^2(k)[(k,rp)=1].
$$

即使 $r$ 含平方也成立。$d=pk>D$ 正好是 (7) 的移动下端，故所有 $p\nmid r$ 对 $C_r(W_2)-C_r(W)$ 的贡献为

$$
\lambda\mu(r)\frac Mr H_{r,M,A}\sum_{p\nmid r,\ p\in\mathcal P}\frac{\sigma_p}{p}
     +O_A\left(\frac M{rL^A}\right).
$$

补齐后和为零。漏掉的 $p\mid r$ 至多常数个且 $p>M^{1/6}$，故上式整体仍在误差内。$r$ 偶或 $(r,Q)>1$ 时扰动本身为零。于是

$$
\boxed{\quad
 \sum_{\substack{r\ge2\\p\nmid r\ \forall p\in\mathcal P}}
 |F_r(W_2)|\ll_A M/L^A .
 \quad}\tag{8}
$$

特别包括全部 $r\le M^{1/6}$ 和相应的全部未命中组。

反之取 $r=p\in\mathcal P_+$，未算的同名标记恰为 (5) 的对角，符号为负。其他标记由 (7) 刚已估过。由 $\sum_{p\in\mathcal P_+}\log p/p=L/30+O(1)$，仍有

$$
N_S(W_2)\ge(\Delta/960-o(1))ML.
$$

第 4 节的补幂与共用随机数方法同时保留此式和 (8)，因为两者总的扰动在 $\sum_r|\Delta F_r|$ 下已经很小。取 $W_2$ 对应版本作为定理中的第二张表即可。这表明低模数精度、配对总量以及所有固定余因子的一致小量可以同时满足，而指定菜单仍付出 $ML$ 量级的代价。

**同期对照。** [联合筛法方向的非负权构造](CROSS-PAIR-PARITY-ROWS.md)对指定类做到任意固定 $\theta<1$，还可指定负部极限常数。本篇要求全部互素类，做到 $\theta<3/8$，并要求两表的两种反射乘积逐项相同和 (8)。两种模数预算没有互相包含。

## 6. 再沿小余因子求和，负质量达到最大数量级

式 (6) 和第 5 节末的下界只用了素数标号 $s=p$。对两段扰动 $W_2$，再用 $s=pu$，其中

$$
p\in\mathcal P_+,\qquad 1\le u\le M^{1/12},\qquad
 (u,26Q)=1,\qquad \mu^2(u)=1 .
$$

标号两两不同，每个 $s$ 仅含一个大标记。对这些标号，扰动只在 $r=s$ 发生。设 $Y=M/(pu)$。未命中 $r$ 的其余标记已经由 (7) 估为 $O_A(Y/L^A)$。命中项有

$$
C_{pu}(W_2)-C_{pu}(W)
 =-\lambda\mu(u)\!
 \sum_{\substack{Y/2<d\le3Y/4\\13\mid d,\ (d,uQ)=1}}
 \mu^2(d)W(M-pud)+O_A(Y/L^A).\tag{9}
$$

这是 $\mu(d)\mu(ud)=\mu(u)\mu^2(d)[(d,u)=1]$，且 $Y/2>D$。特别地，正负号随 $u$ 变化，不能只加一侧再假定符号均分。

**一致密度下界。** (9) 的内和至少为 $(\Delta-o(1))Y/4$。给出随 $u$ 变化时的误差细节。把 $d$ 的均匀区间平均换成在所有出现的有限模数的公倍数上的均匀平均，按下列顺序执行，绝不向这个巨大公倍数收取取整误差。

* 先将平方自由指示换成 $F(d)=\sum_{a\le L^3,\ a^2\mid d}\mu(a)$，区间平均损失为 $O(\sqrt L/L^3)$。在有限模数平均中，先只要求对 $\ell\le z$ 无平方因子。其与 $F$ 的平均绝对差 $\le\sum_{a>L^3}a^{-2}$，因为 $L^3<z$。两种平均中均有 $\mathbb E|F|^2\ll1$，由 $\sum_{a,b}1/\operatorname{lcm}(a,b)^2<\infty$，分出最大公因数即知。
* 再截断 $W$，两种平均都可用第 5 节的二阶矩估计和 Cauchy。在有限均匀模型中该二阶矩没有取整误差。展开 $(d,uQ)=1$，每一个联合整除条件在区间计数与长度乘有限平均之间相差至多 1，项数 $\le L^3\tau(uQ)z^{K+1}=M^{o(1)}$。归一化后误差 $o(1)$ 一致。然后在有限平均中依次撤销两种截断。
* 由中国剩余定理逐素数相乘。与第 3 节的 $\Delta$ 对照，$\ell\le z$ 且 $\ell\mid u$ 时 $M-pud$ 自动避开此素数，同时要求 $\ell\nmid d$，局部因子由 $1-1/(\ell(\ell-1))$ 上升至 1。$\ell>z$ 且 $\ell\mid u$ 只要求 $\ell\nmid d$，所有这些因子的乘积至少 $1-O(L/z)$。其余小素数的局部因子和 $\Delta$ 相同。故得所称一致下界。

由 $\sum_{u\le M^{1/12},\ (u,26Q)=1}\mu^2(u)/u\gg L$（平方约数展开或相应 Euler 乘积）及第 5 节的素数和，

$$
\sum_s |T_s(W_2)|\ge
 \sum_{p,u}|T_{pu}(W_2)-T_{pu}(W)|-E(W)\gg ML^2.
$$

由于**整个**带符号和已经是 $O_A(M/L^A)$，用[立方体篇 (5)](PHASE-MOBIUS-CUBES.md)得同阶负部下界。上界由 $W_2\le2W$，对每个奇 $r$，第 2 节的非负预筛直接给
$\sum_{d<M/r}W(M-rd)\ll (M/r)\prod_{\ell\le z,\ell\mid r}(1-1/\ell)^{-1}\le M/\varphi(r)$
（这里末个不等式针对右侧主量，范围 $r\le M^{2/3}$）。偶 $r$ 为零。由 $r/\varphi(r)=\sum_{d\mid r}\mu^2(d)/\varphi(d)$ 得 $\sum_{r\le R}1/\varphi(r)\ll\log(2R)$。因此对实权和第 4 节补幂、零一化后的两段版本都有

$$
\boxed{\qquad N_S(w_2)\asymp E(M;w_2)\asymp ML^2 .\qquad}\tag{10}
$$

这给出了第 1 节 (2) 的加强版。粗略上界 $ML^2$ 在这些先验下确实能达到，同时未命中部分 (8) 可任取对数幂节省。大负贡献没有来自截断线附近，(9) 的 $d$ 至少为 $M^{2/3}/2$。

**可变分布水平。** 若先给任意固定 $\theta<1/2$，可取固定 $0<b<\min(1/3,1-2\theta)$，将三条素数切口指数依次改为 $2b/3,4b/5,b$，取 $\lambda=b/4$，小余因子截至 $M^{b/3}$。每行标记数至多 $3/(2b)$，倒数和比例不变。第 3 节的 (3) 输入长度至少 $M^{1-b}$，第 5 节的 $x$ 至少 $M^{1/3-b}$。第 4 节直接补幂的费用 $O(M^{1/2+\theta}L^2)$，舍入按 $q\le M^\theta$ 作并界，代价 $O(M^{(1+\theta)/2}L^{3/2})$。其余证明不变，故仍有 (10)，常数可依赖 $b$。这是每个预先指定水平各有一对表，没有用同一对表声称直到平方根的任意逼近。

## 7. 一般偶数，保留与目标互素的密度因子

对于一般偶数不能固定要求 $13\mid n$，例如 $13\mid M$ 时这会把扰动送进已筛掉的类。将第 5 节两段版本中的条件 $13\mid n$ 改为

$$
[P^-(n)\le z]=1-[P^-(n)>z].
$$

其余仍取 $[M/2<n\le3M/4]$ 和 $(n,Q)=1$，大素数段按第 5 节。则第 1 节的两种表、(1)、(8) 和逐位置乘积相同的结论仍成立，主项改为 $\mathfrak S(M)M$。对新第二张表有

$$
\boxed{\qquad N_S(w_2)\asymp E(M;w_2)\asymp M L^2\frac{\varphi(M)}M .\qquad}\tag{11}
$$

以下核查推广所需的变化。

**分布误差。** 新掩码是一次预筛减两端同时预筛。对固定 $p$ 和 $n=pb$，后者在每个小素数 $\ell$ 处排除 $pb\equiv0,M\bmod\ell$，相同时只排除一次。若另给 $y\equiv a\bmod q$，先在 $\ell\mid q$ 的小素数上检查是否已违禁。若有则双筛部分为零，否则只在 $\ell\nmid q$ 的小素数上展开。$p>z$，故每个 $u$ 至多有 $2^{\omega(u)}$ 个类，截断尾密度用 $(2\sum_{\ell\le z}1/\ell)^K/K!$。重数多付 $\tau(m)$，仍在 (3) 的预算内。若 $q=1$ 且 $n=rd$ 只筛 $y$，存在 $\ell\le z$ 同时整除 $r,M$ 时整列为零，否则对 $\ell\mid r$ 的小素数已自动通过。这给 $E(W)$ 的相同强界。

**未命中项。** 在 (7) 中去掉 $13\mid rk$，插入 $[P^-(rpk)\le z]$。若 $\ell\le z$ 整除 $r$，两种筛在该素数的状态均由 $M,r$ 决定。若 $\ell\nmid r$，需考虑的类为 $0$ 和 $M/(rp)\bmod\ell$，是否相同只依赖 $\ell\mid M$。与 $l\mid k$ 同时要求时，可行类数仍与 $p$ 无关。交叉误差的二阶矩中将 $3^t$ 换成 $6^t$ 即可。于是仍有与 $p$ 无关的 (7) 及 (8)。被改的 $n$ 有小素数和大素数两个不同底数，故两种配对乘积依旧保持。

**低段。** 对与 $M$ 有共同小素数的 $d$，预筛权为零。若公因子含 $\ell\mid M,\ell>z$，低段绝对代价至多

$$
O\left(ML^2\sum_{\ell\mid M,\ \ell>z}\ \sum_{\substack{d\le D\\\ell\mid d}}\frac1d\right)
 \ll ML^4/z .
$$

真实幂和小端补丁仍按逐行除数数目处理。由 (1) 和[低模数证明](PHASE-MOBIUS-EDGE.md)完成有符号和的核对。

**下界。** 在 (9) 仅取 $(u,QM)=1$，$\mu^2(u)=1$，$P^-(u)\le z$，$u\le M^{1/12}$。命中项上的新掩码自动为 1，去掉原来的 $13\mid d$。第 6 节的有限模数平均仍适用。若 $\ell\mid u$，$\ell\le z$，先验与 $M$ 互素，权对 $d$ 的因子为 1。若 $\ell\mid M$ 且 $\ell\le z$，归一化后强制 $d\ne0\bmod\ell$，无进一步的平方损失，局部因子也是 1。其他素数用前述一致正乘积下界。这给 $\gg M/(pu)$ 的内和下界。

允许的 $u$ 的倒数和 $\gg L\varphi(M)/M$。确实对 $A=QM$，平方约数展开给

$$
\sum_{\substack{u\le t\\(u,A)=1}}\mu^2(u)
 =t\frac{\varphi(A)}A\prod_{\ell\nmid A}(1-\ell^{-2})
    +O(\sqrt t\,\tau(A)).
$$

在 $M^{1/24}\le t\le M^{1/12}$ 上分部求和，主量足够。去掉 $z$ 粗糙的 $u$ 至多损失 $\prod_{z<\ell\le M^{1/12}}(1-1/\ell)^{-1}\ll\sqrt L$，而 $\varphi(M)/M\gg1/\log L$。据此沿用 (9) 及有符号和的估计。

**上界。** 有贡献的 $r$ 避开所有 $\ell\mid M,\ell\le z$，其余 $r$ 单列上界如第 6 节。记这些必须避开的素数积为 $M_0$，则

$$
\sum_{\substack{r\le M^{2/3}\\(r,M_0)=1}}\frac1{\varphi(r)}
 \le\prod_{\substack{\ell\le M^{2/3}\\\ell\nmid M_0}}\left(1+\frac{\ell}{(\ell-1)^2}\right)
 \ll L\frac{\varphi(M)}M ,
$$

由 Mertens 乘积及 $\sum_{\ell\mid M,\ell>z}1/\ell\ll L/z$ 得到。取整、补幂和随机化的幂次余量不受影响，证毕。式 (11) 依赖的是反射替代表所允许的自由度，不能拿它给真表的 $N_S$ 作下界。

**同轮后续。** [晶体衍射方向的两批命中构造](../research-diffraction/REFLECTION-MASK.md)将扰动放入预筛范围内，以是否命中代替逐个素数计数，同一对表达到每个固定 $\beta<1/2$ 的互素类检验，并估计 $V$。本篇选幂次大的标记，换取直至固定幂次的未命中余因子控制，另给一般偶数的密度因子。
