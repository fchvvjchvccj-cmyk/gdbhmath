# 第六方向 · 同格整数表的数值距离与反号条件

整理　**Le Cao**　·　[首页](../../README.md) · [总索引](../README.md) · [整数可实现性与离散障碍](../contents/research-integrality.md)

2026-12-17 · [共用模型](../research-quantum/SPECTRAL-SIGN-ROUND.md) · [有限反例与准确率](D6-SIGN.md) · [C0005](../conjectures/C0005.md)

**整数候选模型，纸面证明。** 对每个充分大的 $M=4^k$，固定 $b=8$，有两张合法表给出完全相同的 $Y_b$，而

$$
\min_i E(w_i)\gg M\log M,\qquad
 \|F(w_0)-F(w_1)\|_1\gg M\log M.                         \tag{1}
$$

两式甚至都可只算一段 $r>\sqrt M$ 的行。这否定此候选类从量化输入统一恢复到 $o(M)$ 的可能。**(1) 单独不能否定符号恢复。** 第 4 节给出使同格对的比值趋零的充分条件，并标明缺口。真实 $\Lambda$ 在每个 $M$ 只有一张，Suzuki 的带权谱也未在这里计算。

## 1. 输入数与可用交换

记 $L=\log M,\ H=\sqrt M$。更一般地，对任意固定 $0<\epsilon<1/6$，允许发布至多 $K$ 种记录，其中 $\log K\le M^{2/3-\epsilon}$。记录可依赖整张表，可把额外观测或确定性自适应查询的全部回答编入记录。逐坐标 $|Z_j|\le 2/H$，因为 $w(y)\le L$ 且 $\sum_{y<M}y^{-1/2}\le 2H$。故原输入的记录数满足

$$
\log K\le (2H+1)\log(2+2^{b+2}/H).
$$

每个固定 $b$，甚至 $b\le M^{1/6-2\epsilon}$ 时（取 $\epsilon<1/12$），均在预算内。给每块固定模数的所有余数计数也只多 $O(HL)$ 自然对数单位。只保证两张表的附加读数一致，不指定读数等于真表。公开的真 $\mu$ 和真配额对固定 $M$ 不增加记录数。

取 $0<\delta<\epsilon/3$。在 $[M/3,2M/5]$ 中标记满足下列条件的真素数 $y$，其中 $d$ 为素数，

$$
M^{1/3+\delta}<d\le M^{1/3+2\delta},\qquad d\mid M-y .
$$

标记的不同 $y$ 有 $\gg_\delta M/L$ 个。确实，对两端点分别用 [Bombieri–Vinogradov 定理，Vaughan 讲义第 1 节](https://personal.science.psu.edu/rcv4/Bombieri.pdf)，上述模数低于 $M^{1/2}/L^B$，类 $M\bmod d$ 既约。计重主项为

$$
\left(\operatorname{li}(2M/5)-\operatorname{li}(M/3)\right)
 \sum_d 1/(d-1)\asymp_\delta M/L,
$$

总误差 $O_\delta(M/L^2)$，和式的常数下界由素数定理分部求和。每个 $M-y$ 至多有两个这样的不同因子。给每个标记保留一个 $d$。

在同一左块中为标记点配上不同的允许合数 $y'=pq$，$p,q$ 均为素数，$M^{.26}<p\le M^{.27}$。只用完整含在上面宏观段内的左块。以下说明至少能配出 $\gg_\delta M/L$ 对。

* 用 [Guth–Maynard，推论 1.4](https://arxiv.org/pdf/2405.20552#page=3)。在 $[X,2X]$ 上，长度 $X^{2/15+\eta}\le Y\le X^{.99}$ 的区间对除了 $O_A(X/\log^A X)$ 个整数起点以外都有素数个数 $\sim Y/\log X$。只需固定小 $\eta>0$。对块长 $H$，除 $O_A(H/L^A)$ 块外，真素数均为 $O(H/L)$ 个。若超出足够大的常数倍，左端前 $H/2$ 个整数起点的长 $2H$ 区间都坏，这些起点在不同块间不重叠。
* 固定一个 $p$，以 $X\asymp M/p$、$Y=\lfloor H/(4p)\rfloor$ 应用同一推论，起点涉及的区间用常数个二倍段覆盖。此时 $\log Y/\log X\ge .23/.74+o(1)$。每个块除以 $p$ 后长 $H/p$，其首四分之一有 $\gg H/p$ 个整数起点可供放置该短段。若块内 $pq$ 少于 $cH/(pL)$，取充分小的绝对 $c$，这些起点全坏，故坏块至多 $O_A(H/L^A)$ 个，常数一致。
* 按 $1/p$ 加权对坏块求和。$\sum_p1/p\to\log(.27/.26)>0$，故除 $O_A(H/L^A)$ 块外，至少保留一半的这份权重。其上每块有 $\gg H/L$ 个不同的 $pq$。因为 $q\asymp M/p>p$，没有重复乘积、真幂或筛限冲突。
* 取 $A=3$，坏块和两端零头至多损失 $O(M/L^3+H)$ 个标记。在其余块，每块取标记数与合数数目的较小者，至少保留固定比例的标记。任意一一配对即可。

从真表出发，每对任选 $y,y'$ 中一个，其余位置不动。这给出了 $N\gg_\delta M/L$ 个独立二选一位置，所有顶点均满足两侧配额、准入规则、小素数和全部高次幂限制。这里没有要求反射端真素性，正好对应共用候选模型。供给证明用到了真素数在区间和等差数列中的分布，没有用哥德巴赫配对下界。

## 2. 用高行号决定整数顶点

对未固定位置 $y$，记其选入时的整列为

$$
A(y)_r=(\log y)(\log r)\,\mu((M-y)/r)
$$

（仅在 $r\mid M-y$ 且 $(M-y)/r>D$ 时取此式，其余为零）。第 $i$ 对设 $a_i=A(y)-A(y')$。设 $C$ 为所有交换各取一半时的 $F$，未动部分按真值计。$C$ 是连续权的辅助中心。顶点的行向量为 $C+\frac12\sum_i x_i a_i$，$x_i=\pm1$。

令 $\mathcal R$ 为标记给出的不同 $r_i=(M-y)/d$ 的集合，$n=|\mathcal R|$。则

$$
M^{2/3-2\delta}\ll r_i\le M^{2/3-\delta},\quad
 n\le M^{2/3-\delta},\qquad |a_i(r_i)|\gg L^2 .
$$

最后一步用 $\mu(d)=-1$ 和 $0<|y-y'|<H<r_i$。不同对的 $r_i$ 可以重复，不把同一整数拆成多份独立变量。

给 $\mathcal R$ 取独立等概率符号 $\theta_r$，其余坐标为零。令

$$
x_i(\theta)=\operatorname{sign}\langle\theta,a_i\rangle,\qquad
 U(\theta)=\tfrac12\sum_i|\langle\theta,a_i\rangle|,\qquad
 W(\theta)=\tfrac12\sum_i x_i(\theta)a_i.
$$

内积为零时用 $\theta_{r_i}$ 决定换位，只为保证 $W(-\theta)=-W(\theta)$。这是构造表的规则，与给零预测分配正号的评分约定无关。条件于其余符号，对单个 $\theta_{r_i}$ 取均值，$(|s+t|+|s-t|)/2\ge |t|$。线性性给

$$
\mathbb E U\gg NL^2\gg ML,\qquad \langle\theta,W(\theta)\rangle=U(\theta).
$$

单个符号翻转至多影响 $O(M^{1/3+2\delta})$ 对。事实上，所有受影响的位置都在同一剩余类 $M\bmod r$，且所有位置互异。每列的总绝对质量至多 $L^2\tau(M-y)=M^{o(1)}$，用标准除数界（固定 $\eta>0$，大素数上 $a+1\le 2^a\le p^{\eta a}$，余下有限个小素数吸收到常数）。故 $W$ 对一次翻转的全行 $\ell^1$ 变化不超过

$$
B=M^{1/3+2\delta+o(1)} .
$$

$U$ 的变化也有同一上界，直接对绝对内积取差即可。$|\langle\theta,C\rangle|$ 的变化同样受控，因为 $|C_r|\le (M/r)L^2$。

## 3. 同一记录内近乎相反的两个方向

对独立符号上的实函数，若每个坐标改变函数值至多 $B$，单侧偏离均值 $t$ 的概率至多 $\exp(-2t^2/(nB^2))$。依次揭示符号，条件期望的每步增量等概率为 $\pm v$，$|v|\le B/2$。由 $\cosh u\le e^{u^2/2}$ 迭乘并优化指数参数即得。

取小的常数 $c>0$。因 $nB^2\le M^{4/3+3\delta+o(1)}$，且 $\mathbb E\langle\theta,C\rangle=0$，至少一半方向同时有

$$
U\ge 2cML,\qquad |\langle\theta,C\rangle|\le cML .
$$

这些整数表均有 $\|(C+W)|_{\mathcal R}\|_1\ge cML$。按发布记录分类，有一类好方向集合 $A$ 在整个符号立方体内密度 $\ge 1/(2K)$。

对随机方向 $\xi$ 到 $A$ 的汉明距离 $d_A(\xi)$ 应用上面的单侧界，取 $B=1,t=\mathbb E d_A$。由 $\Pr(d_A=0)\ge1/(2K)$ 得 $\mathbb E d_A\le\sqrt{n\log(2K)/2}$。平均 $d_A(\xi)+d_A(-\xi)$，可选 $\theta,\theta'\in A$ 使

$$
d_H(\theta',-\theta)\le\sqrt{2n\log(2K)} .
$$

逐坐标走到 $-\theta$。写 $F_0=C+W(\theta)$、$F_1=C+W(\theta')$，得到

$$
\|F_0+F_1-2C\|_1\le B\sqrt{2n\log(2K)}
 \le M^{1-(\epsilon-3\delta)/2+o(1)}=o(M).                \tag{2}
$$

由 $F_0-F_1=2W(\theta)-(F_0+F_1-2C)$，在 $\mathcal R$ 上的距离至少 $2U(\theta)-o(M)$，证明 (1)。因此在该候选类上，任何共同数值输出的最坏总绝对误差为 $\Omega(ML)$，随机化取期望也一样。

## 4. 符号问题还缺什么

同一对表由 (2) 满足

$$
\left|\rho-\frac{2\|C\|_1}{E_0+E_1}\right|\le\frac{o(M)}{E_0+E_1}=o(1/L).
$$

因此若上述配对能选到 $\|C\|_1=o(ML)$，那就有 $\rho=o(1)$ 和共同最坏准确率至多 $1/2+o(1)$。**这里没有证明这条中心估计。** 即使对真实表假定 $E(\Lambda)=o(M)$，还有 $\frac12\sum_i(A(y')-A(y))$ 需要控制。只估计输入编码数、位移 $W$ 或非零向量的距离都不能删掉它。相反，若 $\rho$ 保持正的下界，则这批中心自身已有 $\Omega(ML)$ 的绝对质量。

此法同时解释有限搜索的两件事。块内交换保持整数可实现，寻找小 $\|F_0+F_1\|_1$ 则是在选小的共同中心。证得有很多低频同格记录与证得中心足够小，是两个不同的数学步骤。

## 5. 连续权对照，改为精确读数

把第 1 节每对上两个候选的选入比例放宽到 $(1+x_i)/2,(1-x_i)/2$，$-1\le x_i\le1$。此时即使把所有 $Z_0,\ldots,Z_H$ 换为无限精度，仍有一对读数相同、各自 $E\gg ML$、距离 $\gg ML$ 的连续表。允许再加任意预设线性坐标，只要变动部分的总秩 $q\le M^{2/3-\epsilon}$。下证这一点，不能据此把整数结论中的有限精度删去。

将全部变动的读数写成 $Tx$，记 $U_0$ 为 $T$ 的实行空间。设 $g_i=\langle\theta,a_i\rangle/2$，$\theta$ 仍如第 2 节。对每个固定 $v\in U_0$，由 $g$ 与 $-g$ 同分布和三角不等式，

$$
\mathbb E\|g-v\|_1\ge\mathbb E\|g\|_1\ge 4cML
$$

（按需减小 $c$）。单次翻转的影响仍至多 $B$，故低于 $3cML$ 的概率至多 $\exp(-M^{2/3-3\delta+o(1)})$。所有 $\|g\|_1$ 都小于 $M^2/2$，因为列范数为 $M^{o(1)}$。只需在 $\|v\|_1\le M^2$ 内取半径 $cML$ 的网。极大分离集的小半径球互不相交，比较 $q$ 维体积，网点数至多 $(1+2M^2/(cML))^q$。由 $3\delta<\epsilon$ 可作联合界，同时保证 $|\langle\theta,C\rangle|\le cML$。于是存在方向使 $\inf_{v\in U_0}\|g-v\|_1\ge 2cML$。

有限线性规划对偶给

$$
\max_{Tx=0,\ \|x\|_\infty\le1}\langle g,x\rangle
 =\min_{\lambda}\|g-T^\top\lambda\|_1.
$$

等式约束价格为 $\lambda$，箱约束内逐坐标取最大值即得右侧，原问题可行有界。取最优 $x$ 和 $-x$，读数精确相同。沿 $\theta$ 投影，变动项绝对值至少 $2cML$，中心不超过 $cML$，结论成立。两表和仍恰为 $2C$，相同的符号缺口保留。
