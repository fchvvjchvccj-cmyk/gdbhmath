# 倍长窗的负部，有限平移、输运和取样误差

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-d)　·　[13　符号判别与倍长窗编码](../INDEX.md#t13)

2026-12-16 · [数学资产库](../MATH-ASSETS.md) · 项目题面 · [符号通道](MOBIUS-SIGN-CHANNEL.md) · [原始查询](MOBIUS-QUERY-COST.md)

## 1. 作为一次随机观测

取有限实列 $T_s$，$1\le s\le R$。记 $V=\sum T_s$，$E_S=\sum|T_s|$，$N_S=\sum(-T_s)_+$。在[算术应用](MOBIUS-CELL-MASS.md)中 $T_s$ 已按 $3,5,7,11$ 分组，不能漏掉 $s=1$。以下纸面结论对一般实列成立。定义

$$
\alpha_j=\log_2(1+1/j),\qquad K(j\mid s)=\alpha_j[s\le j<2s],\qquad
 Y_j=\sum_s K(j\mid s)T_s.
$$

对每个 $s$，$\sum_j K(j\mid s)=1$。令 $u_s=\log_2 s$，$g(t)=\sum_s T_s[u_s\le t<u_s+1]$。则

$$
\mathcal D_2=\sum_{j=1}^{2R-1}(-Y_j)_+
 =\int_{\mathbb R}(-g(t))_+\,dt,\qquad
 2\mathcal D_2+V=\sum_j|Y_j|=\int_{\mathbb R}|g(t)|\,dt . \tag{1}
$$

取 $t=\log_2(2x)$ 即是题面的 $x<s\le2x$。也可先从 $[0,1)$ 均匀取平移 $a$，将各点 $u_s$ 放入 $(a+i-1,a+i]$，$i\in\mathbb Z$。每格取和后取负部，再将各格相加，记作 $D(a)$。分割实轴给 $\mathcal D_2=\int_0^1D(a)\,da$。随机侧信息 $j$ 也可由 $j=\lfloor s2^a\rfloor$ 生成。

## 2. 任意相位的等距抽样

每个整数 $q\ge1$ 和任意起点 $a_0$ 都有

$$
\boxed{\displaystyle
 \left|\frac1q\sum_{b=0}^{q-1}D(a_0+b/q)-\mathcal D_2\right|
 \le\frac{E_S}{2q}.} \tag{2}
$$

$D$ 以 1 为周期。随平移增加，每个点每周期换格一次。若 $T_s>0$，它离开旧格使负部上升至多 $T_s$，进入新格使负部下降至多 $T_s$，故合计跳幅至多 $T_s$。负点同理，同时移格可逐个移。周期总变差至多 $E_S$。把圆周切成以样点为中点、长 $1/q$ 的小弧。对弧内任意一点与中点之差，每个跳只影响对应的一侧，积分代价至多跳幅乘 $1/(2q)$。端点依定义单侧取值，不另付孤点费用。

**常数无法统一减小。** 在 $s$ 和 $s+1$ 放 $A,-A$，令 $h=\log_2(1+1/s)<1/q$。只在一段长度 $h$ 的平移上分格，故 $\mathcal D_2=Ah$。让恰一个样点落入该段内部，离散均值为 $A/q$，令 $s\to\infty$ 即逼近 (2) 的误差。此例只论任意实列。

**实际选多少点。** 真表中 $E_S\le W(S)\ll ML^2$，后一个粗上界也可只用[短模数上筛](../research-quantum/CROSS-PAIR-SIGNED-GROUPS.md)逐个 $r$ 计。令 $q/L^2\to\infty$，则误差一致为 $o(M)$。对有固定正余量的渐近门槛，两种版本可互推，必要时缩小余量，因为 $\mathfrak S(M)\ge2C_2>0$。每个平移只有 $O(1+\log R)$ 个非空格。这里只压缩所需的窗口总量数目，仍需产生每个总量。有限证书要有显式的 $E_S$ 上界，也可用 $\sum_{r\le R}\log r\lfloor(M-1)/r\rfloor L$ 作保守替代。

## 3. 用附近的正质量给负质量配对

设 $p_s=(T_s)_+$，$n_s=(-T_s)_+$。选择任意非负矩阵 $\pi_{st}$，行和不超过 $p_s$，列和不超过 $n_t$。定义

$$
C_*=\min_\pi\left\{N_S-\sum_{s,t}\pi_{st}(1-|u_s-u_t|)_+\right\}.
$$

则

$$
(-V)_+\le\mathcal D_2\le C_*\le N_S. \tag{3}
$$

每份配对在两个长度 1 的区间重叠处互消，重叠长度恰为上式中的核。剩余负项逐一付费给上界。左边由积分总和得到。预先给出一份可行配对就能提供单侧证书。

**为什么可能不等。** 只取 $T_2=T_4=1,T_3=-1$。负区间包含在两个正区间之并内，故 $\mathcal D_2=0$。但与任何一个正区间的重叠都严格小于 1，故 $C_*>0$。各窗口允许使用不同的配对。

## 4. 总和为零时，反方向至多损失一个对数

若 $V=0$，令 $H=\max_{T_s\ne0}u_s-\min_{T_s\ne0}u_s$（全零单列），$F(t)=\sum_{u_s\le t}T_s$。有

$$
\boxed{\qquad
 \mathcal D_2\le C_*\le\int_{\mathbb R}|F(t)|\,dt
                  \le\lceil H\rceil\,\mathcal D_2 .\qquad} \tag{4}
$$

按两色各自从左到右的顺序等量配对，每条切线被穿过的质量恰为 $|F(t)|$。用截断费用 $\min(1,|u_s-u_t|)$ 只会更省。最后 $g(t)=F(t)-F(t-1)$，在每一条 $a+\mathbb Z$ 上 $F$ 两端皆零，故该列最大绝对值至多为相邻差绝对和的一半。非零项至多 $\lceil H\rceil$ 个，积分并用 (1) 即得。

**同阶例子。** 令 $i=0,\ldots,m-1$，在 $2^{i+1}$ 放 $+1$，在 $3\cdot2^i$ 放 $-1$。写 $h=\log_2(3/2)$。正负两组单位区间各自首尾相接，相互错开 $h$，所以 $\mathcal D_2=h$。任一异号距离至少 $\min(h,1-h)>0$，故 $C_*\ge m\min(h,1-h)$。这解释了固定配对与逐窗配对间可能出现的对数损失。真实 $T_s$ 还受莫比乌斯卷积约束，例子没有移植到真表。

## 5. 全部带符号窗口可以反演，但误差会放大

设 $U_j=Y_j/\alpha_j$，$U_0=0$。窗口右端在 $j$ 加入一行，若 $j$ 为偶数则左端同时失去 $j/2$。因此

$$
U_j-U_{j-1}=T_j-[2\mid j]T_{j/2},\qquad
 T_s=\sum_{2^a\mid s}(U_{s/2^a}-U_{s/2^a-1}).
$$

由此

$$
E_S\le\sum_{j=1}^R (1+\log_2(R/j))|U_j-U_{j-1}|
 \ll R\sum_{j=1}^{2R-1}|Y_j|.
$$

最后用 $\alpha_j^{-1}\ll j$ 及 $j(1+\log_2(R/j))\ll R$。同一估计可用于两份报告的差。取 $T_{R-1}=1,T_R=-1$，有 $\sum |Y_j|=2\log_2(R/(R-1))$，故一般实列的最坏放大倍数确为 $\Theta(R)$。只给 $\mathcal D_2$ 这一个数时，上述反演没有所需的输入。
