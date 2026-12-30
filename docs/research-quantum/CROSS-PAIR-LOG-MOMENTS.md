# 有对数系数的四阶禁类与高模数偏差

整理　**Le Cao**　·　[首页](../../README.md) · [总索引](../README.md) · [素数分拆、量子方法与筛法](../contents/research-quantum.md)

2026-12-16 · 第四轮 · [入口](CROSS-PAIRS.md) · [供给定义](CROSS-PAIR-ROUGH.md) · [常数系数四阶权](CROSS-PAIR-FORBIDDEN.md) · [量子方向小素因子消元](PHASE-FOUR.md)

本篇是逐偶数纸面推导。沿用 $n=M-q$、$b\in\{b_W,b_E,b_H\}$、$T_b=\rho X_b/L$。只取 $n\ge2$。目标 $S_1(b)$ 数 $n\ge M^{.24}$ 的真素数，在窄盒两种权下分别给 $N_\square,H_\square$。下文在中间步骤改变筛限，末端的目标不变。

## 1. 命中足够多的底数后，剩余因子自动可见

取固定偶数 $r\ge4$，$w=M^{1/(2r)}$。令 $J(n)$ 是 $[w,\sqrt M]$ 中整除 $n$ 的不同素数集合，$k=|J(n)|$，$s=\sum_{p\in J(n)}\log_M p$。使用

$$
P_r(n)=\sum_{i=1}^{r-1}(-1)^{i+1}\binom{k}{i}
             -\sum_{\substack{B\subseteq J(n)\\ |B|=r}}\log_M\!\prod_{p\in B}p .
$$

因为每个可见素数在最后一和中出现 $\binom{k-1}{r-1}$ 次，二项式交错部分和给出

$$
P_r(n)=
 \begin{cases}
 0,&k=0,\\
 1+(1-s)\binom{k-1}{r-1},&k\ge1 .
 \end{cases} \tag{1}
$$

在 $P^-(n)\ge w$ 上，合数必有 $k\ge1$，总有 $s\le1$，故 $P_r$ 上盖所有合数。重复底数也成立。只有 $k\ge r$ 时才可能多扣。此时已有 $r$ 个因子的积至少为 $\sqrt M$，不能再有因子 $>\sqrt M$。若又平方自由，则 $s=\log_M n$。这一步使用的是同一个整数的乘积限制。

写 $Q_{b,r}=\sum b(M-n)\mathbf1_{P^-(n)\ge w}$，在此和内再乘 $P_r(n)$ 得 $C_{b,r}$。用线性上筛知 $Q_{b,r}\ll_r T_b$，$k\le2r-1$。重底行至多 $O(M/w)$，小素数至多 $O(\sqrt M)$，若 $n<M/L^{10}$ 再付 $O(M/L^{10})$。余下的 $1-\log_M n\ll\log L/L$，故

$$
0\le S_1(b)-Q_{b,r}+C_{b,r}
     \ll_r T_b\log L/L . \tag{2}
$$

在两个窄盒可将右侧改成 $O_r(T_b/L)$。此处有限个整除阶能使过扣小于主项，与[常数四阶权](CROSS-PAIR-FORBIDDEN.md)的过扣不同。没有把预筛成本算入阶数。

## 2. 合并后的实际模数

仍用[禁类篇第 2、3 节](CROSS-PAIR-FORBIDDEN.md)的无反射模板 $b^\circ$、$A_b(m)$ 及 $Q_0=\sqrt M/L^K$。若 $m=uv$ 平方自由，$u$ 的素因子都 $<w$，$v$ 的素因子都在 $[w,\sqrt M]$，令 $i=\omega_0(v)$，取

$$
a_r(m)=\mu(u)
 \begin{cases}
 (-1)^{i+1},&1\le i<r,\\
 -\log_M v,&i=r,\\
 0,&\text{其余}.
 \end{cases}
$$

其他模数置零。按实际模数只付一次，$|a_r(m)|\le1$ 对 $m\le M$ 成立。于是

$$
C_{b,r}=\sum_m a_r(m)A_b(m),\qquad
 D_{b,r}=\sum_{m>Q_0}a_r(m)(A_b(m)-A_{b^\circ}(m)). \tag{3}
$$

上限在原加权区为 $M/2$，窄盒为 $.40M$。这里的 $D_{b,r}$ 与常数权的 $\mathcal D_b^>$ 不同。最末阶本身只有 $m\ge\sqrt M$，不能从低段误差表中免费读出。对窄盒的固定 $d=ab'$，若两侧都化成同余，周期为 $[d,m]$，可达 $M^{3/2}$ 量级的上界。低段之差为 $o(T_b)$，因为[禁类篇](CROSS-PAIR-FORBIDDEN.md)所用的是总绝对误差。

记 $R(u)=u\omega_{\rm B}(u)$。在无反射模板上按最小因子分组，或直接在 $j$ 素数乘积积分上套 (1)，得

$$
C_{b^\circ,r}=(R(2r)-1+o_r(1))T_b.
$$

确实，$j\ge2$ 的指数和为 1，若 $k\ge r$ 就没有被漏掉的指数，故 $P_r=1$ 几乎处处。筛过的合数积分恰为 $\sum_{j\ge2}c_j(1/(2r))$。连续密度换回模板的证明同[禁类篇式 (3)](CROSS-PAIR-FORBIDDEN.md)，将盒子的最小坐标下限改成 $M^{1/(2r)}$，仍为固定正幂。带对数权时在固定个坐标上分部求和即可。以上和 (2) 给出

$$
\boxed{\quad S_1(b)+D_{b,r}=Q_{b,r}-(R(2r)-1)T_b+o_r(T_b).\quad} \tag{4}
$$

对[局部平均篇](CROSS-PAIR-LOCALIZATION.md)的好目标，取该篇 $\gamma=1/(2r)$ 即得 $D_{b,r}=o_r(T_b)$，例外为 $O_{r,B}(X/\log^B X)$。以下的界无例外。

## 3. 四阶时可以容许多大的单侧偏差

在 $r=4$ 有 $Q_{b,4}\ge(4\log 3-o(1))T_b$。下面给出只用初等不等式的 $R(8)\le 8(.563)$，故

$$
\boxed{\quad S_1(b)+D_{b,4}\ge
    (1+4\log3-8(.563)-o(1))T_b > .890\,T_b .\quad} \tag{5}
$$

常数间隙用 $\log3>1.0985$，以 $\operatorname{arctanh}(1/2)$ 级数取到第六个非零项即可。此处 $D_{b,4}$ 有符号。(5) 不主张左边任一项单独为正。

**对 $R(8)$ 的核算。** 在 $[2,3]$ 上 $\omega_{\rm B}\le.57$，见[禁类篇](CROSS-PAIR-FORBIDDEN.md)。从 $2$ 到 $2.25$，$(1+\log(u-1))/u$ 递增至小于 $.545$。$R(3)=1+\log2<1.694$。对 $3\le u\le4$，积分 $R'(u)=\omega_{\rm B}(u-1)$，先用 $.545$ 再用 $.57$，得到 $R(u)\le.565u$，两个线性段分别核对端点。又

$$
R(4)=1+\log2+\int_1^2\frac{1+\log v}{1+v}\,dv .
$$

在 $[1,3/2]$、$[3/2,2]$ 分别用 $\log v$ 在 $5/4,7/4$ 的切线。两段积分至多

$$
.4+(\log(5/4)-4/5)\log(5/4)<.2714,\qquad
 2/7+(\log(7/4)-4/7)\log(6/5)<.2837 .
$$

用 $\log2<.6932$ 得 $R(4)<2.2483$，故 $4\le u\le5$ 有 $R(u)\le2.2483+.565(u-4)\le.563u$。以后逐段保持此界。小数可用 $\log x=2\sum_{j\ge0}t^{2j+1}/(2j+1),\ t=(x-1)/(x+1)$，取前八项，余项至多 $2t^{17}/(17(1-t^2))$。

**窄盒的两个充分条件。** 对每个充分大偶数，有

$$
\begin{array}{ll}
 D_{H,4}\le .42T_H&\Longrightarrow H_\square>.470 T_H>A_\square/2
                    \Longrightarrow N_\square>A_\square/6,\\
 D_{E,4}\le .38T_E&\Longrightarrow N_\square>.510 T_E>A_\square/2 .
 \end{array} \tag{6}
$$

第一条使用 $T_H\sim(1+\lambda)A_\square,\ 4\lambda<1/3$。若使用估计值，单侧总误差连同低段与渐近余项，在两个给定阈值处分别要小于 $(.890-.5/(1+\lambda)-.42)T_H$、$(.890-.5-.38)T_E$ 并保留正余量。统一取 $o(V_M/L)$ 足够。原加权区也可用 $D_{W,4}\le.88T_W$ 取得 $.01T_W$ 的真实反射素数供给。均未证明这些输入。

## 4. 阶数增大时，为什么接近 1 仍然不是证明

任取固定偶数 $r\ge4$，有逐点双侧关系

$$
\boxed{\qquad
 \left|\frac{S_1(b)+D_{b,r}}{T_b}-1\right|
 \le \frac{r+2}{(r-1)!}+o_r(1).
 \qquad} \tag{7}
$$

故六阶、八阶的误差分别至多 $1/15$、$1/504$ 加消失项。为说明常数完全来自独立可估部分，下面由筛函数递推直接证明。

令 $f,F$ 为上述线性筛下、上函数，$\gamma_E$ 为欧拉常数。由初值及微分差分式，

$$
\frac{u(F+f)(u)}{2e^{\gamma_E}}=R(u),\qquad
 \frac{u(F-f)(u)}{2e^{\gamma_E}}=\psi(u-1) \qquad(u\ge1).
$$

其中 $\psi=1$ 于 $[0,1]$，$x\psi'(x)=-\psi(x-1)$ 于 $x>1$。两式先验算 $1\le u\le2$，往后由导数逐段延拓。恒等式 $x\psi(x)=\int_{x-1}^x\psi(t)dt$ 由微分和初值得到，故 $\psi$ 恒正递减，$\psi(r-1)\le1/(r-1)!$。用水平趋近平方根的上下筛即得

$$
|Q_{b,r}/T_b-2R(r)|\le2\psi(r-1)+o_r(1).
$$

再看 $\omega_{\rm B}$。在 $[1,2]$ 上振幅为 $1/2$。对整数 $j\ge2$ 及 $j\le u\le j+1$，

$$
u\omega_{\rm B}(u)=j\omega_{\rm B}(j)+\int_j^u\omega_{\rm B}(t-1)dt .
$$

故新段值域含于前段值域，且新段振幅至多为前段振幅的 $1/j$，因为 $|\omega'_{\rm B}(u)|\le\operatorname{osc}_{[j-1,j]}\omega_{\rm B}/j$。由此 $|2R(r)-R(2r)|\le r/(r-1)!$。结合 (4) 即得 (7)。未在此让 $r$ 随 $M$ 增长。

**障碍。** (7) 也限制了不同阶数间能独立使用的偏差。举例说，$D_{b,8}$ 在 $T_b/504+o(T_b)$ 内就是 $T_b-S_1(b)$。不能把 (5)、(7) 当作两份独立的正贡献。更直接地，在[禁类篇第 4 节](CROSS-PAIR-FORBIDDEN.md)允许改变 $q$ 端的单位表上，同样的证明有效，因其具有平方根以下的指定类分布、权有界，反射素性为零。此时 $D_{b^\flat,4}>(.890-o(1))T_b$，$D_{b^\flat,8}\ge(503/504-o(1))T_b$，以原模板比较。这张表不保持 $abc$ 支撑。若要将 (6) 用在真实目标，必须使用改变该支撑后不再成立的约束，或另行控制同位置的高模数项。

由[禁类篇式 (5)](CROSS-PAIR-FORBIDDEN.md)，此坏例中单取 $m>M\exp(-L^\epsilon)$ 的部分仍有同样下界，任意固定 $0<\epsilon<1$ 均可。每个这样的模数只有至多 $\exp(L^\epsilon)$ 个互补商。此结论限制了仅用指定类绝对误差与反射整数因子表的方法。

## 5. 用同一张误差表联合扣除两类窄盒行

令 $b_4=b_H-b_E$ 如[供给篇第 1 节](CROSS-PAIR-ROUGH.md)。它非负，有 $T_{b_4}\sim\lambda A_\square$，$S_1(b_4)=E_\square$。全部证明逐字适用此有界四元组权。两个盒用同一 $I,y,Q_0$ 后，模板对 $b$ 线性，故逐模数有 $D_{H,r}=D_{E,r}+D_{b_4,r}$。用 (7) 及 $0\le E_\square\le(4+o(1))T_{b_4}$，得无例外约束

$$
-3-1/504-o(1)\le (D_{H,8}-D_{E,8})/T_{b_4}\le1+1/504+o(1).
$$

右端只需非负性。左端用了反射四因子标记的独立上界筛。更一般地，给定 $0\le t\le1$，记 $B_r(t)=D_{H,r}-tD_{b_4,r}$，令 $c=.890$ 对应 $r=4$，$c=503/504$ 对应 $r=8$。有

$$
H_\square\ge c T_E+c(1-t)T_{b_4}-B_r(t)-o(A_\square),\qquad
 N_\square\ge c T_E-(4-c)(1-t)T_{b_4}-B_r(t)-o(A_\square).
$$

因为左端被直接估计的组合是 $N_\square+(1-t)E_\square$，故只有后一条需要付残余的混入费用。若给的是逐模数误差半径，应先在 $b_H-t b_4$ 上合并再乘 $a_r(m)$。分别给两张独立半径时不能假定有抵消。把 $t=0,1$ 或中间的下界取最大是合法的，所得增益不能叠加。
