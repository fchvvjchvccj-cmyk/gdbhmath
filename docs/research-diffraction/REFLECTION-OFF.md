# 第六轮 · 不同反射位置和完整局部因子的相消

整理　**Le Cao**　·　[首页](../../README.md) · [总索引](../README.md) · [衍射、频谱与临界距离](../contents/research-diffraction.md)

2026-12-16 · [索引](README.md) · [平均定理](REFLECTION-AVERAGE.md) · [同位置](REFLECTION-GROUPS.md) · [实筛与奇偶检验](REFLECTION-SIEVE.md)

B 类推导。$M$ 为任意充分大偶数，$D=\lfloor M^{1/3}\rfloor,\ L=\log M,\ R=\lfloor(M-1)/(D+1)\rfloor,\ Y_r=\lfloor(M-1)/r\rfloor$。以下算式不增加 $d=D$ 或 $rd=M$。第 2 节处理实际的 $\Lambda$，第 3 节对两线性式的局部因子求和。二者之间的误差尚未得到所需单侧界。

## 1. 差、公共底数与位置

按有序对展开 $V=V_{\rm diag}+V_{\rm off}$，有

$$
V_{\rm off}=2\sum_{2\le r\le R}r
 \sum_{1\le h<Y_r-D}\ \sum_{D<d\le Y_r-h}
 \mu(d)\mu(d+h)\Lambda(M-rd)\Lambda(M-rd-rh). \tag{1}
$$

两位置之差是 $rh$，保留差仍须知道起点 $M-rd$。若 $g=(d,d+h)$，写 $d=ga,\ d+h=gb$，则 $(a,b)=1,\ h=g(b-a)$ 且

$$
\mu(d)\mu(d+h)=\mu^2(g)\mathbf1_{(g,ab)=1}\mu(a)\mu(b).
$$

共同底数仅作平方自由门限，不留下奇偶符号。两位置同余于 $M\bmod rg$，同一素数 $p$ 若整除两位置则 $p\mid rh$。当 $(r,M)=1$ 且两位置为不同素数时，这种共同禁类直接排除。对 $M=4^k$，除可单列的 2 的幂外，$r,d,d+h$ 必为奇数，因而 $h$ 为偶数。

原矩只比同一个 $r$ 下的两列。跨 $r,r'$ 的关系 $rd=r'd'$ 只在分组时进入。按最小公倍数归一后，这部分的严格负主项见[分组篇式 (5)](REFLECTION-GROUPS.md)。当 $rd\ne r'd'$ 时，按 $d,d'$ 固定而让共同余部 $s$ 变化，两条斜率要换成 $(r/s)d,(r'/s)d'$，不能沿用相等位置的平方项。

## 2. 真权上的逐点估计

用 $|\mu|$ 替代 (1) 内的 $\mu$ 得 $V_{\rm off}^{\rm abs}$。有

$$
-V_{\rm diag}\le V_{\rm off}\le V_{\rm off}^{\rm abs}\ll M^2 L .
 \tag{2}
$$

事实上，先从全矩、对角或非对角中删去涉及 $n=p^a,\ a\ge2$ 或 $p\mid M$ 的项。每个这样的 $n$ 只涉及 $r\mid M-n$，每个 $r$ 对应一个 $d$。另一列粗界为 $ML/r$，所以代价至多

$$
2ML^2\sum_{n\ {\rm 被删}}\tau(M-n)\ll_\eta M^{3/2+\eta}
$$

对任意 $\eta>0$ 成立。余下必有 $(rd,M)=1$。平方后用 $\sum_{r\le R}r/\varphi(r)^2\ll L$，后者将 $(r/\varphi(r))^2$ 作非负约数展开即得。下界由 $V\ge0$。本证明也给 $V\ll M^2L$。

以下两种区域有更强的绝对界，$G\ge2,\ 0<\lambda<1$，

$$
V_{\rm off}^{\rm abs}(g\ge G)\ll M^2 L^3/G,\qquad
 V_{\rm off}^{\rm abs}(|d_1-d_2|\le\lambda Y_r)\ll\lambda M^2L^3 .
 \tag{3}
$$

逐 $r$ 分别数 $\sum_{g\ge G}\lfloor Y_r/g\rfloor^2$ 和 $2Y_r\lfloor\lambda Y_r\rfloor$ 对，再用 $\Lambda\le L$。例如 $G=L^8,\ \lambda=L^{-8}$ 时这两部分已经小于初始目标。对任意短窗和双倍段，[平均定理](REFLECTION-AVERAGE.md)的适用范围内也直接有 $\sum_{M\in J}|V_{\rm off}(M)|\ll_A |J|X^2/\log^A X$，因为 $|V_{\rm off}|\le V+V_{\rm diag}$。此处先对同一 $M$ 的不同位置作有符号求和。

## 3. 局部因子整体的有符号估计

将 $d_1,d_2$ 固定，让 $r$ 作整数变量。令 $\nu_p$ 为 $(M-rd_1)(M-rd_2)\equiv0\bmod p$ 的根数。定义

$$
\mathcal S_M(d_1,d_2)=\prod_p\frac{1-\nu_p/p}{(1-1/p)^2},\qquad d_1\ne d_2.
$$

若 $(M,d_1d_2)>1$，某个因子为零。否则 $p\mid M$ 时 $\nu_p=1$。$p\nmid M$ 时，两斜率均为单位且不同余则 $\nu_p=2$，均为单位且相同余，或恰一条为单位，则 $\nu_p=1$，均非单位则 $\nu_p=0$。从而

$$
\mathcal S_M=\mathbf1_{(M,d_1d_2)=1}\mathfrak S(M)
 \prod_{p\nmid M}\left(1+\frac{2-\nu_p}{p-2}\right),\quad
 \mathfrak S(M)=\prod_{p\mid M}\frac{p}{p-1}
 \prod_{p\nmid M}\left(1-\frac{1}{(p-1)^2}\right).
$$

后一乘积中的例外修正只支撑在 $p\mid d_1d_2(d_1-d_2)$ 上。这里单列 $\mathfrak S(M)$ 中的无穷乘积不属于例外修正。

**定理。** 对每个 $r$ 可各自选两个整数区间 $I_r,J_r\subset(D,Y_r]$。对任意固定 $A>0$，

$$
\boxed{\quad\sum_{r=2}^R r
 \left|\sum_{\substack{d_1\in I_r,\ d_2\in J_r\\d_1\ne d_2}}
   \mu(d_1)\mu(d_2)\mathcal S_M(d_1,d_2)\right|
 \ll_A M^2 L^{-A}.\quad} \tag{4}
$$

这是完整局部因子的相消，包含共同素因子和差的全部素因子。证明不需要线性式素数猜想。

**证明。** 固定 $r$，记 $Y=Y_r\gg M^{1/3}$。将修正积按平方自由 $q$ 展开，系数为 $\prod_{p\mid q}(2-\nu_p)/(p-2)$，$(q,M)=1$。取 $Q=L^B$。对 $q>Q$ 用 $1\le(q/Q)^{1/2}$，余项逐对至多

$$
Q^{-1/2}W(d_1)W(d_2)W(|d_1-d_2|),\qquad
 W(n)=\prod_{p\mid n}(1+6/\sqrt p).
$$

有 $\sum_{n\le Y}W(n)^3\ll Y$，展开后用 $\prod_p(1+((1+6/\sqrt p)^3-1)/p)<\infty$。每个非零差至多出现 $2Y$ 次，Hölder 给总尾 $O(Y^2 Q^{-1/2})$。

对小 $q$，给定 $d_1,d_2\bmod q$，系数成为常量，绝对值至多 2。对任意单类和区间 $I\subset[1,Y]$，

$$
\sum_{\substack{d\in I,\ d\equiv a\bmod q\\(d,M)=1}}\mu(d)
 \ll_C YL^{-C} \tag{5}
$$

对任意 $C>0$ 一致。事实上
$\mu(d)\mathbf1_{(d,M)=1}=\sum_{t\mid d,\ t\mid M^\infty}\mu(d/t)$，其中 $t\mid M^\infty$ 表示所有底数整除 $M$。$t\le\sqrt Y$ 时对 $d/t$ 用加法正交与[平均篇所引 Davenport 界](REFLECTION-AVERAGE.md)，区间短前缀可在 $\sqrt{Y/t}$ 以下用平凡界。总损失 $\sum_{t\mid M^\infty}1/t=M/\varphi(M)\ll L$。其余 $t$ 的倒数和至多
$Y^{-1/4}\prod_{p\mid M}(1-p^{-1/2})^{-1}\ll_\eta Y^{-1/4}M^\eta$。
这证明 (5)。分 $q^2$ 对余类相乘，扣去对角至多再付 $2Y$ 每模数。故小模部分 $\ll_C Q^3Y^2 L^{-2C}+QY$。用 $\mathfrak S(M)\ll L$，先取 $B$ 再取 $C$ 足够大，并用 $\sum rY_r^2\ll M^2 L$，即得 (4)。

## 4. 还需控制哪个有符号误差

令 $Z=\lfloor(M-1)/\max(d_1,d_2)\rfloor$。设

$$
\Delta_M(d_1,d_2)=\sum_{r=2}^Z r
 \left[\Lambda(M-rd_1)\Lambda(M-rd_2)-\mathcal S_M(d_1,d_2)\right].
$$

取 (4) 的完整区间并交换次序，得到

$$
V_{\rm off}=\sum_{\substack{D<d_1,d_2\le Y_2\\ d_1\ne d_2}}
 \mu(d_1)\mu(d_2)\Delta_M(d_1,d_2)+O_A(M^2 L^{-A}),
$$

两个指标分别属于 $(D,Y_2]$。短到只有一个 $r$ 的项仍在式内。单个 $\Delta_M$ 未必适合用渐近式近似。需要的是这批误差在 Möbius 符号下的上界。式 (4) 只控制被减掉的完整局部部分。把 $\Delta_M$ 的有符号和直接假设为小，会把当前任务重新写一遍。
