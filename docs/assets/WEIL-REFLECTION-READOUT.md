# 从位置误差到反射行和与分格配对，哪些错误真的要付费

整理　**Le Cao**　·　[首页](../../README.md) · [总索引](../README.md) · [数学笔记](README.md) · [55　筛后插值与短频带谱恢复](../INDEX.md#t55)

2026-12-18 · [数学资产库](../MATH-ASSETS.md) · [C0005](../conjectures/C0005.md) · [C0007](../conjectures/C0007.md) · [单段谱恢复](WEIL-SINGLE-BAND.md)

令 $M$ 为充分大的偶数，$L=\log M$。沿用[筛后插值核](SIEVED-LOG-KERNEL.md)的 $W,K,z,\mathcal A_z$。在 $\mathcal A_z$ 外已知 $\Lambda=0$，将所有估计在这里置零。再将其余位置的实数读数截到 $[0,\log n]$ 得 $w(n)$，令 $w(1)=0$。这一步不会增加逐点误差。

## 1. 只需判定离散值时

若 $n\ge2$，则 $\Lambda(n)$ 属于已知有限集合

$$
\{0\}\cup\{(\log n)/j:1\le j\le\lfloor\log n/\log2\rfloor\}.
$$

这个集合不要求事先知道 $n$ 是否为幂。不同候选间隔至少 $(\log 2)^2/L$，因为相邻分母之积至多 $(\log n/\log2)^2$，最小正值又至少为 $\log2$。因此逐点误差严格小于 $(\log 2)^2/(2L)$ 时，取最近候选就能恢复所有真实权重。若只问素性，误差严格小于 $\log n/4$ 即可用 $w(n)>3\log n/4$ 判定。

[单频带式 (1)](WEIL-SINGLE-BAND.md)在两种谱输入各自的前提下都满足以上精度。对普通零点，只需频带内的复坐标与重数，或在该带实部已知时给纵坐标与重数。取正带 $[B,3B]$，充分大时它包含在 C0007 原有的正频率范围内。

## 2. 不取整时，筛去的补数还能节省一因子

定义 $\tau$ 为约数个数，$d_j$ 为有序 $j$ 因子分解数。对 $q=1,3$，有逐偶数界

$$
\boxed{\displaystyle
 \sum_{\substack{2\le y<M\\ y\in\mathcal A_z}}
          \tau(M-y)^q \ll \frac{M L^{\,2^q-1}}{\log W}.}        \tag{1}
$$

**证明。** 置 $j=2^q$，逐素数幂有 $\tau^q\le d_j$。对 $q=3$，把三个独立的指数分配 $(i,a-i)$ 看成一个 $2\times2\times2$ 非负整数表的三个一维边际。对 $a$ 个单位分别指定三种二元标签，能实现任意这样的三个边际。不同边际组不能共用一张表，故 $(a+1)^3\le\binom{a+7}7$。

先计 $P^-(y)>z$。在 $M-y$ 的有序分解中，选一个最大因子作自由变量 $m$，其余积为 $d\le M^{1-1/j}$，最多多计 $j$ 次。对 $y=M-dm$，每个 $p\le D=\lfloor\sqrt z\rfloor$ 且 $p\nmid d$ 禁去一个剩余类。忽略 $p\mid d$ 只会放宽条件。由[有限上界筛式 (1)、(2)](SIEVE-OVERLAP.md)，可用的 $m$ 个数至多

$$
\ll \frac{M}{\varphi(d)\log W}+D^6 .
$$

乘上 $d_{j-1}(d)$ 求和。欧拉乘积给
$\sum_{d\le M}d_{j-1}(d)/\varphi(d)\ll_j L^{j-1}$，
因为各局部因子为 $1+(j-1)/p+O_j(1/p^2)$。取整误差至多
$O_j(M^{1-1/j}L^{j-2}D^6)$，
由固定前 $j-2$ 个因子再按调和和求和即可。这里 $D^6\le W^{1/4}\le M^{1/12}$，$j\le8$，故误差有固定幂次节省。最后 $p\le z$ 的幂次位置共 $O(zL)$ 个，逐项用 $\tau^3\ll_\epsilon M^\epsilon$ 可吸收。最后这一初等界可将大素数上的 $(a+1)^3$ 直接放入 $p^{a\epsilon}$，有限个小素数分别取有限的最大比值。证毕。

## 3. C0005 的逐行绝对误差

除去 $b$ 个可能任意出错的位置，其余都有 $|w(y)-\Lambda(y)|\le\epsilon$。取 [C0005](../conjectures/C0005.md) 的原行范围，保留 $\mu(d)$，定义

$$
\mathcal E(w)=\sum_{r\ge2}\log r
   \left|\sum_{d^3>M,\ rd<M}\mu(d)(w(M-rd)-\Lambda(M-rd))\right|.
$$

则

$$
\boxed{\displaystyle
 \frac{\mathcal E(w)}M\ll
 \frac{L^2\epsilon}{\log W}+
 \frac{L^{13/3}}{(\log W)^{1/3}}
        \left(\frac bM\right)^{2/3}.}                           \tag{2}
$$

每个 $y$ 至多在 $\tau(M-y)$ 处出现，逐项系数至多 $L$。好位置用 (1) 的 $q=1$，坏位置用 $|w-\Lambda|\le L$ 和
$\sum_{\rm bad}\tau(M-y)\le b^{2/3}(\sum_{y\in\mathcal A_z,y<M}\tau(M-y)^3)^{1/3}$。
这一步没有使用行内相消，适用于观察数据后选出的坏位置。

举例说，$W=M^\theta$、$0<\theta\le1/3$ 固定时，$\epsilon=o(1/L)$ 且 $b=o(M/L^6)$ 足够使 $\mathcal E(w)=o(M)$。对[单频带式 (1)](WEIL-SINGLE-BAND.md)直接取 $b=0$，不取整也有任意固定次对数节省。该规则的最高频率为 $O(M/\log W)$，比每个固定 $M^\alpha$、$\alpha<1$ 都大。故尚未得到 C0005 的幂次要求，也没有估计真实行和的绝对总量。

## 4. C0007 的配对误差与局部封顶

取[原中段及分格](../conjectures/C0007.md)，记 $I=I_M$，$N=|I|$，$m=M-n$。对每个原格 $B$，令 $G_B$ 为真实有序素数对权重和，$c_B=(23/12)|B|$，$C=\sum_B\min(G_B,c_B)$。

假定有每个位置的误差区间，包含真实权重。若区间跨过素性判定阈值，就把该位置标为未决。对每个有序对，只要一端已证为非素数，就排除它。两端都确定为素数的对计入 $G_B^-$。在此基础上，把未被排除的未决对也加入，得到 $G_B^+$。均按真素数时的 $\log n\log m$ 计费。置 $C^\pm=\sum_B\min(G_B^\pm,c_B)$，$b_B$ 为格内未被排除的未决有序对数。则

$$
C^-\le C\le C^+,\qquad
 C^+-C^-\le\sum_B\min\{L^2 b_B,(c_B-G_B^-)_+\}.                 \tag{3}
$$

由逐格截断的单调性和 1-Lipschitz 性立即得到。若只有 $b$ 个未决位置，则 $\sum_B b_B\le2b$，含中心自反位置。即使未决位置更多，已经封顶的格也不再付费。故 $b=o(M/L^2)$ 足以使归一化区间宽度为 $o(1)$。若只知道共有 $b$ 个误判而不知道位置，直接用读数判定所得 $\widetilde C$ 仍满足 $|\widetilde C-C|\le2L^2b$，但不能据此标出具体的已证格。

对不取整的负部，写 $D(w)$ 为将原式中的 $X_M$ 改成 $w-1$ 的结果。按第 3 节的好坏位置及 $\sum_{n\in I}|\Lambda(n)-1|\ll N$，有

$$
|D(w)-D_\Lambda|\ll\epsilon+\epsilon^2+L^2 b/N.                 \tag{4}
$$

两端都好时展开乘积差，至少一端坏时每个有序对至多付 $O(L^2)$。由原档案式 (4)、(5) 的前提，可据此近似原 $D_\gamma$。只在带内保证零点实部已知时仍能恢复算术表。把原全频段的 $D_\gamma$ 与算术表比较时须另用原档案的假设。

**界限。** 这些式子控制读数造成的误差。要证明 C0007，还须证明 $C/N\ge(22+u(M))/35-1/2-o(1)$，现有恢复结果没有提供这一侧的估计。全部推导待独立复核。
