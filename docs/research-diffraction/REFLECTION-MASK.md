# 第六轮 · 反射乘积逐项相同、低余因子安静而全矩达到上界

整理　**Le Cao**　·　[首页](../../README.md) · [总索引](../README.md) · [衍射、频谱与临界距离](../contents/research-diffraction.md)

2026-12-16 · [索引](README.md) · [预筛和基准例](REFLECTION-SIEVE.md)

B、F 类。第 1 个反例用 $\lambda(M-n)$ 乘遍全列。对照[量子相位方向同期的替代表](../research-quantum/PHASE-MOBIUS-PROXY.md)后，这里采用该方向提出的两批素数反向扰动思路，改用预筛范围内两组**是否至少命中一次**的指标。条件均值取自平方自由权，扰动无需随命中次数增长。所得大矩量级、覆盖范围和检验条件如下。

## 1. 同一对表

令 $M=4^k$，$z=\exp(L/(\log L)^3)$，其余沿用[预筛篇](REFLECTION-SIEVE.md)。对每个充分大的 $M$，存在一对非负表 $b_0,b_2$，也存在一对 $b_i(n)=X_n^{(i)}\log n$ 的 0–1 实现，满足以下条件。

1. 支撑均避开 $p\le z$ 的倍数。两表对每个固定 $\beta<1/2$ 通过[预筛篇式 (3)](REFLECTION-SIEVE.md) 的全单位类、全区间分布检验，误差有任意固定对数节省。
2. 对每个位置 $n$，两表的 $b_i(n)\Lambda(M-n)$ 完全相同，$b_i(n)b_i(M-n)$ 也逐项完全相同。
3. 表 0 的 $C_{r,b_0}\ll_A Y_r L^{-A}$ 对所有 $r$ 成立。表 2 在所有不含两批素因子的 $r$ 上也满足这一界，尤其包含全部 $r\le z^{1/4}$。可任取 $d$ 子区间，界中仍用 $Y_r$。两表的有符号总量 $\sum_r\log r\, C_{r,b_i}$ 均为 $O_A(ML^{-A})$。
4. 尽管如此，表 2 有

$$
\boxed{\quad V_{b_2}\asymp M^2L,\qquad E_{b_2}\asymp N_{S,b_2}\asymp ML^2.\quad} \tag{1}
$$

因此即使额外固定两种反射乘积和低余因子精度，模型仍容许可达的最大量级。此处两表的反射乘积彼此相同，未要求它们等于真 $\Lambda$ 自卷积的逐项值。$C_r$ 的低段只要求两表都小，未声称两表逐项完全相等。

## 2. 选择两批底数

设 $A=(z^{1/4},z^{1/2}]$、$B=(z^{1/2},z]$，两者均只取素数。令 $I_U(y)$ 是 $y$ 至少被 $U$ 中一个素数整除的指标，$U=A,B$。令

$$
\theta_p=\frac{1/p-1/p^2}{1-1/p-1/p^2},\qquad
 \pi_U=1-\prod_{p\in U}(1-\theta_p),\qquad
 g(y)=\pi_B I_A(y)-\pi_A I_B(y).
$$

这里 $\theta_p$ 是在 $p\nmid r$ 时，给定 $p^2\nmid d$ 且 $p\nmid M-rd$ 后仍有 $p\mid d$ 的局部比例。因 $\theta_p=1/p+O(1/p^2)$，Mertens 素数倒数和给 $\pi_A,\pi_B=1/2+o(1)$。$|g|\le1$。取

$$
b_0(n)=B_z\mathbf1_{(n,P_z)=1},\qquad
 b_2(n)=b_0(n)\{1+\lambda(y)g(y)\mathbf1_{\Lambda(y)=0}\},\quad y=M-n .
$$

判 $\Lambda(y)=0$ 在扰动支撑上只须剔除 $y=p^a,\ p\in A\cup B$，至多 $O(zL)$ 个位置。无需知道目标配对。凡 $b_2(n)\ne b_0(n)$，$y$ 必是某个筛素数的倍数且不是素数幂，故 $b_0(y)=b_2(y)=\Lambda(y)=0$。这证明逐项保持。对两表在相同位置用同一均匀随机数作[预筛篇第 5 节](REFLECTION-SIEVE.md)的截断与取样，位置间独立。两列相同的地方实现也相同，故两个逐项条件保留。

## 3. 同时容斥和全单位类检验

对 $b_2-b_0$ 用线性性分别处理 $I_A,I_B$。$I_U=1-\mathbf1_{(y,\prod_{p\in U}p)=1}$。后一项和 $n$ 的预筛合为一张禁类表，每个 $p\le z$ 禁止 $n\equiv0\bmod p$，$p\in U$ 再禁止 $n\equiv M\bmod p$。它们是不同的类。按底数截断到少于 $K=\lceil(\log L)^2\rceil$ 个，模数 $e\le z^K=M^{o(1)}$，每个 $e$ 至多 $2^{\omega(e)}$ 个类。与模 $q$ 的一类相交，若非空即得模 $[q,e]$ 的一类，转到 $y$ 后仍是一类。

对截尾的恰 $K$ 个底数，先用区间长度除以 $[q,e]$ 再加 1。由

$$
\sum_{q\le M^\beta}\frac1{[q,e]}\ll L\tau(e)/e
$$

（按 $(q,e)$ 求和），所有 $q$ 的总尾在乘 $B_z$ 前至多

$$
O\left(ML\frac{(4\sum_{p\le z}1/p)^K}{K!}+M^{\beta+o(1)}\right).
$$

保留项对 $m=[q,e]\le M^{\beta+o(1)}$ 用[预筛篇式 (1)](REFLECTION-SIEVE.md)的全类 $\lambda$ 界，重数 $\le\tau(m)^3$，因为 $q,e$ 都整除 $m$。剔除幂的总代价 $\ll M^\beta zL B_z$。这证明 (3) 型单位类检验。对数权随机取样引入的误差仍有幂次节省。

## 4. 把扰动投影到所有 $r$

偶数 $r$ 无贡献。对奇 $r$，以 $F_r$ 表示[预筛篇式 (4)](REFLECTION-SIEVE.md)中的平方自由因子，置

$$
H(r)=\pi_B(1-\pi_A) I_A(r)-\pi_A(1-\pi_B) I_B(r).
$$

则对任意整数区间 $J\subset[1,Y_r]$，

$$
\sum_{d\in J}\mu(d)b_2(M-rd)
 =\lambda(r)|J| F_r H(r)+O_A(Y_r L^{-A}). \tag{2}
$$

这里 $|J|$ 指整数点数，误差下标 $A$ 指任意对数精度指数。基准项由预筛篇式 (2) 处理。扰动中 $\mu(d)\lambda(rd)=\lambda(r)\mu^2(d)$。若 $I_U(r)=1$，则 $I_U(rd)=1$ 恒成立。否则加入 $p\in U$ 的禁类 $d\not\equiv0\bmod p$ 即得未命中数。它与原来 $M-rd\not\equiv0\bmod p$ 的禁类不同，密度相对于原平方自由预筛乘 $1-\theta_p$。对联合限制重复上一节的同时容斥，每个可行类按平方自由展开的误差 $O(\sqrt{Y_r})$，总误差 $O(M^{o(1)}\sqrt{Y_r})$。恰 $K$ 个底数的尾由 $Y_r(2\sum1/p)^K/K!+M^{o(1)}$ 控制。剔除幂仍可粗付 $O(zL B_z)$。故条件命中率为 $\pi_U+(1-\pi_U)I_U(r)$ 至任意对数精度。两常量相消正得 $H(r)$。取样误差同前。

## 5. 组内同号系数的剩余量

$A,B$ 与 $S=\{3,5,7,11\}$ 不交，所以 $H(sa)=H(s)$ 对所有 $S$ 光滑 $a$。取 $M^{1/10}<s<M^{1/5}$，$(s,2P_S)=1$，选 $I_A(s)=1,\ I_B(s)=0,\ \lambda(s)=-1$。这些 $s$ 的倒数和 $\gg L$。为证明这一点，对其中的每个倍长段 $s\asymp T$，先不取符号，用第 3 节同阶容斥在固定模 $2P_S$ 的单位类中计数。密度为

$$
\frac{\varphi(2P_S)}{2P_S}
 \left(1-\prod_{p\in A}(1-1/p)\right)\prod_{p\in B}(1-1/p)
 =\frac{\delta_S}{8}+o(1).
$$

用 $\lambda$ 加权时，保留的模数至多 $2P_S z^K\le T^{1/10}$，故由全类平均界总量 $o(T)$，截尾同前。于是负号者占一半加 $o(1)$。对选中的 $s$，$H(s)=1/4+o(1)$，把[预筛篇式 (6)](REFLECTION-SIEVE.md)的右侧乘上 $H(s)$，仍有 $-T_{s,b_2}\gg M\log(s)/s$。相加得 $N_S\gg ML^2$。由 $N_S\le E$ 及 Cauchy 得 $V\gg M^2L$，(2) 给两个相应上界。

最后，表 0 全部 $C_r$ 都小。对任意列 $b$ 用 $\Lambda=\mu*\log$ 的乘法卷积式，

$$
\sum_{n<M} b(n)\Lambda(M-n)=
 A_D(b)+\sum_r\log r\, C_{r,b},\quad
 A_D(b)=\sum_{d\le D}\mu(d)\sum_{\substack{1\le n<M\\d\mid M-n}}
 b(n)\log((M-n)/d).
$$

两表左边逐项相等，$A_D$ 的差由单位类检验和部分求和 $\ll_A ML^{-A}$，非单位模数在这里是偶数，$n$ 偶数时两表都零。故表 2 的有符号总量也小，尽管负部可达 (1)。这也说明已知有符号总量本身不能控制负部。

## 6. 主系数和任意固定的分组

**2026-12-17 校正。** 本节按[预筛篇第 4 节](REFLECTION-SIEVE.md)修正了 $p\mid r$ 时的局部权。式 (3) 的表达形式保留，代入的是下列修正后的 $J_{j,U},D_S$。大素数的误差改用区间均值控制。

对上述同一表 2，任取有限个固定奇素数组成的 $S$，空集也允许。对 $p>2$ 写

$$
a_p=1-\frac1{p(p-1)},\quad b_p=1+\frac1p,\quad
 \kappa_p=b_p/a_p,\quad D_S=\prod_{p\in S}(1-\kappa_p/(p+1)).
$$

对 $U=S$ 或 $\emptyset$，$j=1,2$，定义

$$
J_{j,U}=\frac12\prod_{p\in U}(1-1/p)a_p^j
 \prod_{\substack{p>2\\p\notin U}}\left((1-1/p)a_p^j+b_p^j/p\right).
$$

所有乘积收敛且为正。沿 $M=4^k$，实权表与取样实现均满足

$$
\boxed{\quad
 \frac{V_{b_2}}{M^2L}\longrightarrow\frac{J_{2,\emptyset}}{48},\quad
 \frac{E_{b_2}}{ML^2}\longrightarrow\frac{J_{1,\emptyset}}{36},\quad
 \frac{N_{S,b_2}}{ML^2}\longrightarrow\frac{D_S J_{1,S}}{72}.
 \quad} \tag{3}
$$

因 $(1-1/p)a_p+b_p/p=1$、$b_p-a_p=1/(p-1)$，有

$$
J_{1,\emptyset}=\tfrac12,\qquad
J_{2,\emptyset}=\tfrac12\prod_{p>2}\left(1+\frac1{p^2(p-1)}\right),\qquad
D_S J_{1,S}=\tfrac12\prod_{p\in S}(1-2/p).
$$

因此三个极限分别是 $\frac1{96}\prod_{p>2}(1+1/(p^2(p-1)))$、$1/72$ 和 $\frac1{144}\prod_{p\in S}(1-2/p)$。这给同一对表对每种固定分组的极限，未要求关于增长的 $S$ 一致。

证明如下。对任意固定 $0<\epsilon<1/3$，$M^\epsilon\le T\le R$，在 $T<r\le2T$ 上以整个区间长度为分母，

$$
\operatorname{Avg}\ \mathbf1_{(r,2\prod_{p\in U}p)=1}F_r^j|H(r)|^i
 =J_{j,U}\eta_i+o(1),\qquad \eta_1=1/8,\quad\eta_2=1/32 .
$$

对偶 $r$ 将积定义为零。先在 $F_r$ 只留 $p\le P$ 的因子。未命中的大素数因子尾与 1 相差 $O(\sum_{p>P}p^{-2})$。命中的因子要在平均中控制。具体将 $F_r^j=(\prod_{p>2}a_p^j)\prod_{p\mid r}(1+u_p)$ 展开，$u_p=\kappa_p^j-1=O_j(1/p)$ 非负。舍去含某个 $p>P$ 的平方自由约数 $d$，在 $r\le2T$ 上的总误差除以 $T$ 至多常数乘 $\prod_p(1+u_p/p)\sum_{p>P}u_p/p=o_{P\to\infty}(1)$。这里的积和均只取奇素数。该估计允许再乘有界的命中权，也给任意前缀相对整个段长的误差。固定小模数与两批标记最终互素，第 5 节的容斥使两批命中在极限中独立，命中率均为 $1/2$。恰一批命中时 $|H|=1/4+o(1)$，总比例 $1/2+o(1)$，其余 $|H|=o(1)$。小素数局部均值逐个相乘即得 $J_{j,U}$。同一证明对段内任意前缀有 $o(T)$ 的计数误差。按 $1/r$ 或 $\log r/r$ 部分求和，小于 $M^\epsilon$ 的范围粗付 $O(\epsilon L)$ 或 $O(\epsilon^2L^2)$，最后令 $\epsilon\downarrow0$。

式 (2) 中把 $Y_r-D$ 换成 $M/r$，在 $V$ 中总代价 $O(M^2)$，在 $E$ 或全部组和的一范数中为 $O(ML)$，因为 $R\asymp M/D$。应用上述平均，用 $\log R\sim 2L/3$，得前两个极限。对第三个，$H(sa)=H(s)$ 对充分大 $M$ 的任意 $S$ 光滑 $a$ 成立。把 $a\le R/s$ 延至无穷，在所有 $s$ 上的总误差至多

$$
O\left(M\sum_{a\in\mathcal A}\frac{(1+\log a)(L+\log a)}a\right)=O_S(ML),
$$

因为遗漏的 $s$ 在 $R/a<s\le R$，用[预筛篇第 4 节](REFLECTION-SIEVE.md)的 $\sum_{s\le T,\ s\ {\rm odd}}F_s^j\ll T$ 分段求和即可。前面两处把 $Y_r-D$ 换成 $M/r$ 的误差也用这个均值界。内部的 $\log a$ 项合计也为 $O_S(ML)$。故 $\sum_s|T_s|$ 的主项为
$MD_S\sum_{s\le R,(s,2P_S)=1}F_s|H(s)|\log(s)/s$，
其中 $P_S=\prod_{p\in S}p$，$D_S$ 来自各个素数的交替几何级数。由第 5 节有符号总和可忽略，负部为该主项的一半，得 (3)。

与[相位方向第 6 节](../research-quantum/PHASE-MOBIUS-PROXY.md)对照，双方均可得到 $ML^2$ 的负部。该方向可按预先给定的分布水平选幂次标记。本篇以较短的 $z^{1/4}$ 低段换取同一对表适用于所有固定 $\beta<1/2$，另算出三个主系数。两者都不能代入真素数表。
