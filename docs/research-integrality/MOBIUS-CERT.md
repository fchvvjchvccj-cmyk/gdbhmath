# 尾和负贡献、同积四项与单侧正性证书

整理　**Le Cao**　·　[首页](../../README.md) · [总索引](../README.md) · [整数可实现性与离散障碍](../contents/research-integrality.md)

第五轮 · [研究入口](README.md) · [有限结果](MOBIUS-DATA.md) · [复核与误差](ROUND5-VERIFY.md) · Lean

## 1. 精确分解与三个可检验目标

本轮使用自然对数。$M\ge4$ 为偶数，$L=\log M$，$D=\lfloor M^{1/3}\rfloor$，$R=\lfloor(M-1)/(D+1)\rfloor$。$\mu$ 为莫比乌斯函数，$\Lambda(p^a)=\log p$ 对所有 $a\ge1$，其余点为零。令

$$
C_r=\sum_{D<d\le (M-1)/r}\mu(d)\Lambda(M-rd),\quad
 F_r=(\log r) C_r,\quad B=\sum_{r=2}^R F_r,\quad E=\sum_{r=2}^R |F_r|.
$$

$r=1$ 的系数严格为零。低段为

$$
A=\sum_{d=1}^D\mu(d)\sum_{2\le r\le(M-1)/d}\log r\,\Lambda(M-rd).
$$

因 $\log n=\sum_{u\mid n}\Lambda(u)$，展开 $\sum_{d\mid n}\mu(d)\log(n/d)$，每个 $\Lambda(u)$ 的系数为 $\sum_{d\mid n/u}\mu(d)=[n=u]$。先合并再按 $n=rd$ 分拆得

$$
G_\Lambda=\sum_{1\le n<M}\Lambda(n)\Lambda(M-n)=A+B. \tag{1}
$$

这里计有序对。无序对数和第四轮候选表的最小配对数均不能直接代入。

令 $r_S=r/\prod_{p\in S}p^{v_p(r)}$，$T_s=\sum_{r_S=s}F_r$，允许 $s=1$。记 $E_S=\sum_s|T_s|$，$N_S=\sum_s[-T_s]_+$。则

$$
\boxed{E_S=B+2N_S,\qquad
 [-B]_+\le N_S\le N_\varnothing=(E-B)/2\le E.} \tag{2}
$$

每个组内正、负质量为 $P_s,Q_s$，合并净省负质量 $\min(P_s,Q_s)$。继续加一个素数相当于沿 $s,ps,p^2s,\ldots$ 合并旧组，所以 $N_S$ 单调不增。**只要 $B<-M$，任意分组都失败**，甚至把所有余因子合成一组也一样。反之，把出现的所有素因子全剥去可达左端。因此这还是不存在任何合格分组的充要判据。固定四素数的要求更强。

第三个目标按所给四个归一量检验，没有预设某一个衰减阶为真。令

$$
V=\sum_{r=2}^R r C_r^2,\quad K_R=\sum_{r=2}^R \frac{(\log r)^2}r,\quad
 E^2\le V K_R,\qquad K_R\le(\log R)^3\quad(R\ge2). \tag{3}
$$

第一式不等号对 $\sqrt r|C_r|$ 和 $(\log r)/\sqrt r$ 用 Cauchy–Schwarz。第二式由 $\sum_{2\le r\le R}1/r\le\log R$ 得出。空尾取零。故 $V=o(M^2/L^3)$ 足以推出 $E=o(M)$，后者又足以推出固定集合的弱猜想。若只知 $V=O(M^2/L^3)$，常数仍有影响。$V=O(M^{5/3})$ 或 $O(M^2/L^4)$ 都足够。反方向没有由此得到。

对角项

$$
V_{\rm diag}=\sum_r r\sum_{D<d<M/r}\mu(d)^2\Lambda(M-rd)^2
 \le MR L^2\le M^{5/3}L^2 .
$$

因此对角项无条件为 $o(M^2/L^a)$，任意固定 $a$ 均可。$V_{\rm off}=V-V_{\rm diag}$ 的负侧自动有同阶界。要走 (3) 的充分条件，只缺**正侧** $[V_{\rm off}]_+=o(M^2/L^3)$。另一方面 $-B>M$ 时强制 $V>M^2/K_R$，所以这些算例同时是测试二阶矩常数的压力样本。

## 2. 四项消去，含重复因子

取不同素数 $p,q$，$h>D,\ (h,pq)=1,\ pqth<M$。在乘积 $n=pqth$ 下，按 $(r,d)$ 排列

$$
(t,pqh),\quad(pt,qh),\quad(qt,ph),\quad(pqt,h).
$$

公共权 $\Lambda(M-n)$ 前的系数和为

$$
\mu(h)\{\log t-\log(pt)-\log(qt)+\log(pqt)\}=0. \tag{4}
$$

严格性来自 $t(pqt)=(pt)(qt)$，不使用近似对数。$t$ 可含任意次 $p,q$，$h$ 非平方自由时全为零。$t=1$ 可补入零角，但另列其数量。若 $p,q\in S$，四角必同组，完整抵消发生在组内取绝对值之前。

若 $h\le D<pqh$，令 $p<q$，表中系数暂除去公共权并提出 $\mu(h)$，仅在 $(h,pq)=1$ 时使用。

| 保留条件 | 角数 | 系数 |
|---|---:|---:|
| $qh\le D<pqh$ | 1 | $\log t$ |
| $ph\le D<qh$ | 2 | $-\log p$ |
| $h\le D<ph$ | 3 | $-\log(pqt)$ |

若从错误的底面开始，例如 $h>D$ 但 $p\mid h,\ q\nmid h$，且 $h$ 平方自由，则只有除数 $qh,h$ 的莫比乌斯系数非零，合计 $\mu(h)\log q$ 乘公共权。仅 $q\mid h$ 同理为 $\mu(h)\log p$，两者都整除则只剩 $\mu(h)\log(pqt)$。这些是辨认重复覆盖的方法，不能当成额外独立项加回去。

**无重叠的完整写法。** 每个 $n$ 唯一写成 $n=uv$，$v$ 收尽 $S$ 内的素因子幂，$(u,\prod_{p\in S}p)=1$。设 $P=\prod_{p\mid v}p$。所有非零除数写成 $d=he$，$h\mid u$ 平方自由且 $e\mid P$。固定 $(n,h)$ 后，组号是 $s=u/h$。总贡献恰为

$$
\Lambda(M-n)\mu(h)\sum_{\substack{e\mid P\\he>D}}\mu(e)\log(sv/e). \tag{5}
$$

按唯一分解，每个原始非零项恰属一类。若 $h>D$，$P=1$ 时为原项，$P=p$ 时括号为 $\log p$，至少两个素因子时为零。若 $h\le D$ 直接用截断和。一个角可同时在多个完整二元面内，程序统计其覆盖次数，实际扣款只按 (5) 做一次。这与[相位方向同期推导](../research-quantum/PHASE-MOBIUS-CUBES.md)相容。逐类取绝对值、先按 $r$ 取绝对值、先按 $s$ 取绝对值是三个不同统计量。

## 3. 分组失效的有限上界

设 $P_M=\{p\in S:p\mid M\}$，$S'=S\setminus P_M$。新组由旧组合成，至多一个旧组号不含 $P_M$ 中任何因子。以它为主项，其余旧组的总绝对值控制可省的负质量。若 $p\mid(r,M)$ 且权非零，必有 $M-rd=p^a$。所以有可直接按真幂列表和整数因子估计的上界

$$
0\le N_{S'}-N_S
 \le \sum_{p\in P_M}\log p
 \sum_{\substack{a\ge1\\p^a<M}}
 \sum_{\substack{r\mid M-p^a\\p\mid r\\(M-p^a)/r>D}}\log r . \tag{6}
$$

只会有一个 $p$ 对同一非零项收费。每个 $p$ 的和至多 $L^2\max_{n<M}\tau(n)$。对任意 $\epsilon>0$，充分大的素数有 $a+1\le 2^a\le p^{\epsilon a}$，有限个小素数各提取常数即可证 $\tau(n)\ll_\epsilon n^\epsilon$。因此固定 $S$ 时式 (6) 右边为 $O_{S,\epsilon}(M^\epsilon)$。此结论也见同期相位方向第 3 节。若只保留反射端的真素数，式中仍须保留 $a=1$ 的例外。若 $p,q\mid M$，则 **任何** $pq\mid n$ 的二元面都满足 $\Lambda(M-n)=0$，因为 $M-n$ 含两个不同素因子。

另一个精确上界适合整数证书。对每个 $r$，令 $h_r$ 为 $M-rd$ 有非零权且 $\mu(d)\ne0$ 的项数。若 $g=(r,M)>1$，则 $g$ 有至少两个不同素因子时 $h_r=0$。若 $g$ 是 $p$ 的幂，$C_r=z_r\log p$，$z_r$ 是带符号整数。因而可把有关 $T_s$ 写成 $\log p\log q$ 的整数系数表。系数全部为零即严格抵消，不需要假设这些对数乘积线性无关。程序也使用这一方法证明极值并列。

## 4. 不读真分拆的整数证书

令 $P_{\rm pow}$ 为 (1) 中至少一端是指数 $\ge2$ 的素数幂的有序权重，重叠只计一次。非负性和对称性给出

$$
P_{\rm pow}\le P^+=2L\sum_{p^a<M,\ a\ge2}\log p .
$$

更紧的上界是把前面的 $L$ 移入和式，对 $y=M-p^a$ 逐项换成

$$
u_p(y)=
 \begin{cases}
 0&y=1,\\
 \log2 &p=2,\ y>1,\\
 \log y &p>2,\ y>1 .
 \end{cases}
$$

因 $M$ 为偶数，$p=2$ 时 $y$ 偶，若 $\Lambda(y)\ne0$ 就只能是 2 的幂。此处既不查询 $y$ 的素性也不查询任何分拆数。以单端低段下界 $A^-$ 与分组负质量上界 $N_S^+$ 作输入，

$$
\boxed{\;G_{\rm primes}\ge A^- -N_S^+-P^+.\;} \tag{7}
$$

右边严格为正才推出真分拆。低段仍包含实质性的算术信息，尤其 $d=1$ 必须计入。高段非零项的乘积 $rd$ 一定为合数，单独了解全部高段不足以替代低段假设。

**可独立复核的整数例。** 取 $M=1048576$，$D=101$，$R=10280$，$S=\{3,5,7,11\}$。独立核验器 只接收 $M$，每个对数使用 20 个二进制小数位。以 $2^{40}$ 为分母，下列三个端点满足

$$
2^{40} A\ge1391331920937110476,\quad
 2^{40}N_S\le203804359337179459,\quad
 2^{40}P_{\rm pow}\le34592186512817604.
$$

扣完还有 $1152935375087113413>0$。该核验器没有打开任何卷积检查点，也没有遍历两端同时为素数的位置。对 $M=9699690$ 它给出的同分母余量为 $61631643808356847916$，此时 $N_S>M$ 仍能证正，说明绝对门槛 $M$ 对该证书并非必要。

## 5. Lean 对照

RoundFive.lean 已核验整数正负部、逐组合并、绝对值恒等式、四角系数和单重底修正、任何分组的总和障碍、一个主项的收益上界、有限 Cauchy–Schwarz、带误差正性、去掉真幂后的存在性及上述三端点的整数减法。对有理的 $C_r,\log r$ 可先清分母，取 $J$ 为所有 $r$ 的公倍数，给每个 $(r|C_r|,\log r)$ 重复 $J/r$ 次。三个内积依次为 $JV,JK_R,JE$，所以整数版 Cauchy–Schwarz 足够，实数版还需连续逼近。四角引理以莫比乌斯符号翻转和对数拆分后的量为输入。没有把实对数解析性质、数论筛、程序执行或渐近猜想计作 Lean 已证明事实。
