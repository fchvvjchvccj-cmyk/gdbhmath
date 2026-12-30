# 稀疏换行、双因子平移和带符号检验

整理　**Le Cao**　·　[首页](../../README.md) · [总索引](../README.md) · [D12　五次方根筛与奇偶性](../five-research/D.md)

2026-12-27 · [C0019 档案](../conjectures/C0019.md) · [两侧粗糙条件](C0019-AMBIENT.md) · [区间转移](C0019-TRANSFER.md) · [有限核验](../worklog/2026-12-26-rough-parity.md)

原题把第一项限定为全部真素数。本篇检验若干筛法输入能否代替这一点。构造从完整真表开始，只把一部分素数换成两个大素数的积。它保持两种总数，允许在筛前逐模数自由选择区间，并给出对额外带符号检验的误差界。结论针对这种信息的辨别能力，不能据此在真素数全集上判定原不等式失效。

## 1　结论

用[前篇](C0019-AMBIENT.md)的记号。$N\in[X,2X)$ 为偶数，$L=\log X$，$I=(N/3,2N/3)\cap\mathbb Z$，$p\in I$，$q=N-p$，$P_0$ 为 $I$ 中所有素数。把集合与它的指示函数等同。以 $P^-(q)>N^{1/5}$ 表示过筛，$S_B$ 和 $J_B$ 分别计表 $B$ 的过筛行数和过筛后的 $\lambda(q)=(-1)^{\Omega(q)}$ 之和。写 $S=S_{P_0}$，$J=J_{P_0}$，$U=\mathfrak S(N)N/(3\log^2 N)$。令

$$
D_\alpha^{\rm pre}(B,P_0)=\sum_{d\le N^\alpha}\max_{K\subset I}
  \left|\sum_{p\in K,\ d\mid q}(B(p)-P_0(p))\right|.
$$

$K$ 是区间。这个读数不先对 $q$ 过筛。

**定理。** 固定 $0\le\alpha<.702$ 及任意 $b,A>0$。除 $O_{\alpha,b,A}(X/L^A)$ 个偶数外，存在零一表 $B$ 同时满足

$$
\begin{aligned}
 &B\subset\{p\in I:P^-(p)>N^{.4}\},\qquad |B|=|P_0|,\qquad S_B=S,\\
 &D_\alpha^{\rm pre}(B,P_0)\le X/L^b,\qquad
 .40076127<J_B/S_B<.40076129,\qquad |B\triangle P_0|\asymp U .
 \end{aligned}\tag{1}
$$

同一批目标上 $J/S=-.00174935\ldots+o(1)$。对这个 $B$ 的所有改动位置，$p,q$ 的每个素因子都大于 $N^{c_0}$，$c_0>0$ 为固定常数。任意固定 $\gamma<1$，对每个 $1\le m\le N^\gamma$ 和每个剩余类 $a\bmod m$ 都有

$$
\sum_{p\equiv a\bmod m}|B(p)-P_0(p)|\log p
 \ll_{\alpha,\gamma}\frac{\mathfrak S(N)N}{L}\frac m{\varphi(m)^2}.
 \tag{2}
$$

这里的表在 $I$ 外取相同值。因此在左边另限区间或再乘任意绝对值不超过 1 的权都可用同一界。对 $f=\mu,\lambda$，不加任何筛限时还可同时保证

$$
\sum_{p\in I}(B(p)-P_0(p))f(q)\log p\gg_\alpha U L .
 \tag{3}
$$

这与 (2) 在 $m=1$ 的量级一致。

**只用真素数的另一版本。** 可以把全部 $P_0$ 分尽为两组 $B_\pm$，两组的总人数及过筛人数各相差至多 1，$D_\alpha^{\rm pre}(2B_\pm,P_0)\le X/L^b$，并有

$$
J_{B_+}/S_{B_+}>.99198,\qquad J_{B_-}/S_{B_-}<-.99548 .
 \tag{4}
$$

(2) 的总变差界只针对替换表。平分后的两组都没有单独使用全体素数。

下文给出纸面证明。Lean 模块核对 §3 的逐行界，有理区间程序核对 §5、§6 的数值。所有参数先固定再让 $X\to\infty$，未要求常数对 $\alpha\uparrow .702$ 一致。

## 2　把刘维尔方向限制在稀疏行上

采用[筛前延拓 §3](C0019-RAW.md)的卷积记号，构造一个对大份额几乎不作衰减的权。取有理数

$$
0<e\ll b_0<.702-\alpha,\qquad e<1/100,\qquad
 \varepsilon=\min(10^{-10},e^2).
$$

以后 $e$ 表示份额下界。正半轴上令 $k_\infty(t)=\mathbf1_{t>e}/t$，定义密度 $\phi_\infty$ 使

$$
\delta_0-\phi_\infty=\exp_*(-k_\infty),\qquad R(t)=1-\int_0^t\phi_\infty(u)\,du .
$$

卷积级数在有界区间局部有限。给密度乘以自变量等价于对卷积取导子，因此

$$
t\phi_\infty(t)=\mathbf1_{t>e} R(t-e),\qquad
 tR(t)=\int_{t-e}^t R(u)\,du\quad(t\ge e).
$$

第一式由 $t k_\infty(t)=\mathbf1_{t>e}$ 得到，第二式在 $e$ 处两边相等且导数相同。$R$ 在 $[0,e]$ 等于 1，第二式排除了第一个零点，第一式随后给出单调递减。于是 $R(je)\le1/j!$，$\phi_\infty\ge0$ 且其积分为 1。

截成 $\phi(t)=\mathbf1_{t\le b_0}\phi_\infty(t)$，令

$$
W(t)=t\sum_{n\ge1}\frac{\phi^{*n}(t)}n,\qquad
 \exp_*(-W(t)/t)=\delta_0-\phi .
 \tag{5}
$$

未截断时同一公式给出 $\mathbf1_{t>e}$。故 $0\le W\le1$，且在 $e<t\le1$，

$$
1-W(t)\le\frac{1}{e b_0\lfloor b_0/e-1\rfloor!}\le\varepsilon .
$$

确实，截去的密度上确界至多 $1/(b_0\lfloor b_0/e-1\rfloor!)$，两种 $n$ 次卷积之差逐因子拆成 $n$ 项，其余因子的积分至多为 1。除以 $n$ 后至多有 $1/e$ 项。最后一个不等式通过先定 $b_0$、再减小 $e$ 达到。所用密度均在有限区间上分片 Lipschitz，断点有理。这可沿每段长度 $e$ 递推 $R$，再作截断及有限卷积得到。

对平方自由 $q$，取素因子份额 $x_i=\log r_i/\log q$，记

$$
E(q)=\lambda(q)\prod_i W(x_i).
$$

非平方自由行置 $E=0$。所有可能改动的行都将支撑于 $E\ne0$，因而 $\Omega(q)<1/e$。在参照测度 $d\sigma_j=dx_1\cdots dx_{j-1}/(j!\prod x_i)$ 上固定任意多个有序标记，剩余份额的带号密度连同空项恰为 (5) 的右端。特别地，剩余份额超过 $b_0$ 时投影为零。这也说明对于[前篇 §3 的两个端点](C0019-AMBIENT.md)，若只要求筛前等人数，用 $b_0<1-\alpha$，把下文 §5 的 $1-t_N h$ 换成 $\pm1$，就能对每个 $\alpha<1$ 只改动 $O(U)$ 行，达到任意指定的端点精度。

## 3　双因子平移与逐行界

置 $a=.2,\ \Delta=.049,\ b'=a+\Delta=.249,\ s_*=2a+4\Delta/5=.4392$，分三个开区间

$$
A_1=(a,b'),\qquad A_0=(a-\Delta,a),\qquad A_2=(b',b'+\Delta).
$$

写 $w_i=(1-\varepsilon)x_i/W(x_i)$ 当 $x_i$ 属于这些区间，其他位置取 0。故 $0\le w_i\le x_i$。对 $x_i=u\in A_0$，取伙伴集 $C_i$，包括所有 $x_j\in A_2$ 的位置，以及满足下式的位置

$$
v=x_j\in A_1,\quad 2a<s=u+v<s_*,\quad a-(s-2a)/4<u<a .
$$

用 $i\in A_\ell$ 简记 $x_i\in A_\ell$。定义

$$
h=\sum_{i<j,\ i,j\in A_1}
     \left(1+\tfrac14\mathbf1_{x_i+x_j<s_*}\right)w_iw_j
     +\frac12\sum_{i\in A_0}\left[x_i(1-x_i)-w_i\sum_{j\in C_i} w_j\right].
 \tag{6}
$$

负对在不过筛的行上。其单因子补偿保证每个中括号都非负。

**对全部行有 $0\le h\le5/12$。** 写 $k=\#A_1,l=\#A_0$，两组的份额和为 $M_1,M_0$。有 $k\le4,l\le6$，若 $k=4$ 则 $l\le1$。第一项中每对至多为 $.1373(x_i+x_j)$，由 $4xy\le(x+y)^2$ 以及 $\max(5s_*/4,2b')<4\cdot.1373$ 即得。求和上界为 $.1373(k-1)M_1$。第二项至多为 $(1/2-t)M_0+lt^2/2$，对任意实数 $t$ 都成立。若 $k\le3$，取 $t=1/6$，两项和至多 $(M_1+M_0)/3+1/12$。若 $k=4$，取 $t=.088$，上界为 $.412+.088^2/2<5/12$。故

$$
|1-th|\le1\qquad(0\le t\le24/5).
$$

Lean 的 `mark_bounds` 和 `tilt`允许任意不含自身的伙伴子集。证明没有限制整行因子总数。

**$Eh$ 的标记投影。** 固定有序标记，剩余份额 $r>b_0+.298$。展开 (6) 后，若一项没有自由位置或只有一个自由位置参与，未参与的自由份额总计仍大于 $b_0$，由 (5) 消失。若一对都自由，两个 $w$ 精确消去 $W(x)W(y)/(xy)$，剩下共同的 $(1-\varepsilon)^2$。把正项用有序对计并乘 $1/2$，负项已经按 $A_0$ 在前定向，系数是 $-1/2$。选择这两个自由位置后，剩余 $j$ 个自由位置给出的系数一律为 $1/j!$。

固定这对的和 $s$。正方形 $A_1^2$ 在 $(x,y)\mapsto(x-\Delta,y+\Delta)$ 下恰好移到 $A_0\times A_2$，守住 $s$ 和切片长度。额外的正权在 $2a<s<s_*$ 上给出 $(s-2a)/4$ 的长度。此时新增的负区间 $a-(s-2a)/4<u<a$ 自动有 $u\in A_0,\ s-u\in A_1$，长度完全相等。因此每个切片的贡献均为零。即使没有剩余自由位置、$s=r$ 被指定，也是相同的抵消。边界 $s=s_*$ 两个附加项都取零。选用 $.298=b'+\Delta$ 正是为了容纳全部单个自由位置，同时允许两个自由位置的和超过这一数。

## 4　筛前误差

设 $\psi=.4001,\ \rho=\log(5999/4001)$，$H=\{p=rt\in I:r,t\text{ 素},\ \min(r,t)>p^\psi\}$。充分大时 $P_0\sqcup H\subset\mathcal A_{.4}$。本节中 $q$ 上的权取在 $q=N-p$。对任给固定 $M,A>0$，除 $O(X/L^A)$ 个偶数外，

$$
D_\alpha^{\rm pre}(PE,0)+D_\alpha^{\rm pre}(PEh,0)
 +D_\alpha^{\rm pre}((H-\rho P_0)|E|,0)\ll X/L^M,\qquad P=P_0,H.
 \tag{7}
$$

前两项直接用[筛前延拓 §3.4](C0019-RAW.md)。所有分片的面有理，因子个数有固定上界，且 $d\le N^\alpha$ 固定的份额和至多是 $\alpha+O(1/L)$。§2–3 给出的相消留有固定余量。对侧只需固定有界的序列，允许 $P_0$ 或 $H$。定义 $E,h$ 时以 $q$ 自己为尺度，尚未引入过筛条件。

对第三项写 $f=H-\rho P_0$。先在固定大区间内定义 $f$，再以 $I$ 截取。需要下面这个[前篇式 (8)](C0019-AMBIENT.md)的平移版本，对任意固定 $D_0,C>0$，一致于 $1\le u\le L^{D_0}$、$v\bmod u$，

$$
\sum_{X\le N<2X}\sum_{d\le (2X)^\alpha}
 \max_K\left|\sum_{p\in K,\ p\equiv N+dv\bmod du} f(p)\right|
 \ll_{C,D_0} X^2 L^{-C} .
$$

其证明在每个 $d$ 上先按剩余类用柯西。不论平移量如何，每类出现 $O(X/(du))$ 次。再把模数 $du$ 的非负二次矩和放大到所有模数 $\le (2X)^\alpha L^{D_0}$。该上界仍小于 $X^{\alpha'}$，其中 $\alpha<\alpha'<1$。其余加性大筛与端点网格估计不变。

按[区间转移 §2](C0019-TRANSFER.md)作卷积，把该文 $A$ 换成 $f$ 的区间指数和，$B_d$ 取 $|E|$ 在 $q=dt$ 上的区间指数和。按 $d\theta$ 分弧。次弧用该文式 (4) 和 $\|f\|_2\ll\sqrt X$，在 $N,d$ 上求绝对值和有任意次对数节省。主弧用该文式 (6)，分母 $u\le L^{D_0}$，按 $p\equiv N+dv\bmod du$ 拆分。对固定 $d$，$|B_d|\ll X/d$，积分长度 $O(L^{D_0}d/X)$。分部求和去掉慢相位再损失 $O(1+L^{D_0})$ 倍，故上式可支付全部弧、各剩余类的费用。两侧区间先固定再按对数幂网格求最大，补端点在每个 $d$ 上只会增加 $O(X/(dL^{H_0})+1)$，其中 $H_0$ 可任意预定。最后用马尔可夫不等式。这就证明了 (7)。

以下使用的总质量渐近也适用于不加过筛限制的 $|E|$、$|E|h$。对 $P_0$，直接在[区间转移式 (1)](C0019-TRANSFER.md)中用固定下界 $e$ 及固定层数上界 $\lfloor1/e\rfloor$。对 $H$，由前篇式 (6) 与帕塞瓦尔，主项只须再乘 $\rho$。对筛后式子，$N^{1/5}$ 的实际界面换为份额 $1/5$ 只需夹逼厚度 $O(1/L)$ 的边带。全部固定权都可在同一批目标上使用。

## 5　精确配平

在 $P_0\sqcup H$ 上独立选行，期望表取为

$$
P_0+\tfrac12 |E|(H-\rho P_0)+\tfrac12 E(1-t_N h)(H+\rho P_0).
 \tag{8}
$$

于是 $H$ 行的选择概率在 $[0,|E|]$，$P_0$ 行在 $[1-\rho|E|,1]$，只需 $t_N\in[0,24/5]$。(7) 对每个这样的参数都有效。

把过筛行上的参照积分记为 $\langle\cdot\rangle$，四层共用的测度是 §2 的 $d\sigma_j$，再限每个 $x_i>1/5$。令

$$
m_*=\langle1\rangle,\quad j_*=\langle\lambda\rangle,\quad
 m_E=\langle|E|\rangle,\quad j_E=\langle E\rangle .
$$

令 $T_E,F_E$ 分别为第三、四层的 $\langle |E| h\rangle$。第一、二层没有贡献，因为两正标记的和小于 $.498$。在整个过筛域内 $A_0$ 为空。记

$$
w(s)=(\min(s-a,b')-\max(s-b',a))
          (1+\tfrac14\mathbf1_{s<s_*}),\qquad 2a\le s\le 2b' .
$$

不计 $W$ 与 $1-\varepsilon$ 的衰减时，两层的相应积分为

$$
T=\tfrac12\int_{2a}^{2b'} \frac{w(s)}{1-s}\,ds,\qquad
 F=\tfrac12\int_{2a}^{2b'} \frac{w(s)\log(4-5s)}{1-s}\,ds .
$$

标记的两个位置抵消了分母中的相应份额。其余部分一个位置给 $1/(1-s)$，两个位置的积分除以 $2!$ 给 $\log(4-5s)/(1-s)$。因此 $T_E/T,F_E/F$ 均在 $[(1-10^{-10})^4,1]$。$m_E,j_E$ 也可对各层的正质量用同样区间再取符号。

用实际过筛行之和定义

$$
A_0'=\sum_{\mathcal R} E(H+\rho P_0),\quad
 A_1'=\sum_{\mathcal R} Eh(H+\rho P_0),\quad
 A_2'=\sum_{\mathcal R}|E|(H-\rho P_0),\qquad
 t_N=\frac{A_0'+A_2'}{A_1'} .
$$

由 §4，三项除以 $U$ 后分别为 $2\rho j_E+o(1),2\rho(F_E-T_E)+o(1),o(1)$。故 $t_N=t_E+o(1)$，其中 $t_E=-j_E/(T_E-F_E)$。这样选取使 $\mathbb E S_B=S$ 精确成立，后续舍入只要修正随机偏差。又有

$$
\frac{\mathbb E J_B}S=\frac{j_*+\rho Z}{m_*}+o(1),\qquad
 Z=m_E-t_E(T_E+F_E).
$$

有理区间核验给出

$$
\begin{aligned}
 .00102542974165&<T-F<.00102542974166,\qquad
 4.789138<t_E<4.789140<24/5,\\
 .40076127&<(j_*+\rho Z)/m_*<.40076129,\\
 (j_*+Z)/m_*&>.99198,\qquad (j_*-Z)/m_*<-.99548 .
 \end{aligned}
$$

算法按 $s_*,a+b'$ 分段，利用 $(s-2a)/(1-s)=(1-2a)/(1-s)-1$ 以及 $(2b'-s)/(1-s)=1-(1-2b')/(1-s)$ 化为倒数与对数的乘积积分。各项用有理系数幂级数及尾界，数值判定没有使用浮点采样。

**舍入。** 同时控制每个模数的每个区间、过筛行数和符号和，以及 (3) 两个带权总数。Hoeffding 不等式和并集界给出前者偏差和 $O(L(\sqrt{XN^\alpha}+N^\alpha))$，其余偏差至多 $O(\sqrt X L^2)$。$d=1$ 给出总人数偏差 $O(X/L^M)$。分别在过筛和不过筛的区域内撤销多出的换入或换出，使两个区域内的人数都等于 $P_0$ 的对应人数。这一步总能做到，因为每个区域内人数之差就是换入数减去换出数。每行最多 $2^{1/e}$ 个约数，故只需预先取 $M>b+4$ 就能保持 (1) 的误差。未对稀疏支撑外的行作任何改动。

**平分。** 在 $P_0$ 上用 $(1+E(1-t_Nh))/2$ 的概率送往第一组，其余全入第二组。这时用过筛的 $\sum P_0 E/\sum P_0 Eh$ 取 $t_N$，极限仍为 $t_E$。按过筛及总人数分别取下整的一半，再在相应区域改派。两种总人数与期望相差至多 $O(X/L^M)$。在稀疏支撑之外也可能改派，费用用[前篇 §3.3](C0019-AMBIENT.md)的 $\tau^2$ 界，预取 $M>2b+10$。这给出 (4)。

## 6　稀疏性和带符号检验的尺度

**上界。** 换行只能发生在 $P^-(p),P^-(q)>N^{c_0}$ 处，可取 $c_0=e/2$。固定 $p\equiv a\bmod m$，写 $p=a+mt$。令 $D=N^{(1-\gamma)/6}$，取 $y=N^\delta$，$0<\delta<\min(c_0,(1-\gamma)/40)$。对每个素数 $\ell\le y,\ell\nmid m$，删去使 $p q\equiv0\bmod \ell$ 的 $\nu(\ell)$ 个类。若 $\ell\mid N$ 则 $\nu(\ell)=1$，否则为 2。因为 $2\mid N$，$g(\ell)=\nu(\ell)/\ell<1$。

在这些素数生成的平方自由整数 $d\le D$ 上用[平方权 §7.2](C0019-SPLIT.md)，取 $g$ 的乘法延拓和 $h_0(\ell)=g(\ell)/(1-g(\ell))$。其反演证明只用乘法性及集合对取约数封闭，得主项至多 $O(N/(mG))$，$G=\sum_{d\le D}h_0(d)$ 在上述集合求和，且系数绝对值至多 1。每个 $[d,d']$ 有至多 $\tau(d)\tau(d')$ 个禁类，取整误差合计 $O(D^2 L^2)$。按全部欧拉积权归一化后，$\log d$ 的均值至多
$\sum_{\ell\le y}2\log\ell/\ell=2\log y+O(1)<\tfrac12\log D$。故 $G$ 至少是完整乘积的一半。梅滕斯公式及逐素数比较给出

$$
G^{-1}\ll\prod_{\ell\le y,\ \ell\nmid m}(1-g(\ell))
 \ll \frac{\mathfrak S(N)}{L^2}\left(\frac m{\varphi(m)}\right)^2 .
$$

比较时可以先取全部 $(1-1/\ell)^2$，对 $\ell\mid m$ 将对应因子删去，对 $\ell\mid N,\ell\nmid m$ 再乘 $(1-1/\ell)^{-1}$，其他比值至多为 1。$N/\varphi(N)\ll\mathfrak S(N)$。余项因 $N/m\ge N^{1-\gamma}$ 可吸收。乘以 $\log p\ll L$ 即得 (2)，取 $m=1$ 有 $|B\triangle P_0|\ll U$。反过来 $|J_B-J|\gg U$，所以换行数量级已不能减小。若对 $d\mid q$ 求和，即使放到全部 $d\le N$，任意区间和绝对值至多 1 的附加权所造成的带 $\log p$ 误差总和也至多 $O_e(UL)$，因为每行的约数数目有固定上界。

**无筛限的下界。** 对 $f=\mu$ 或 $\lambda$，(8) 的改动支撑在平方自由 $q$ 上，故 $f(q)E(q)=|E(q)|$。在 §4 的固定分片转移中给 $H-\rho P_0$ 项乘 $|E|f$，其总质量是 $o(U)$。写 $P(t)$ 为 $t>0$ 处 $\exp_*(W(t)/t)$ 的密度，$P_\infty$ 为把 $W$ 换成 $\mathbf1_{t>e}$ 后的密度。由

$$
tP_\infty(t)=1+\int_0^{t-e}P_\infty(v)\,dv\quad(t>e)
$$

从 $(e,2e]$ 开始逐段归纳可得 $1/(2e)\le P_\infty(t)\le1/e$。在 $t=1$ 时乘积至多有 $1/e$ 个因子，各因子衰减不超过 $\varepsilon\le e^2$。所以 $P(1)\ge(1-e)P_\infty(1)\ge.49/e$。

记 $\langle\cdot\rangle_0$ 为不过筛的全层参照积分。估计 $\langle|E|h\rangle_0$ 时舍去 (6) 中的负对。指定一个 $A_0$ 位置后，其余位置的密度至多 $1/e$，该位置的 $x_i$ 抵消测度的分母。正对同理，且一个位置或一对位置均不可能用尽总份额。于是

$$
\langle|E|(1-t_E h)\rangle_0
 \ge \frac1e\left(.49-\frac{24}5(\Delta/2+5\Delta^2/8)\right)>.36/e .
$$

由 §4–5，(3) 的左边除以 $UL$ 等于 $\rho\langle|E|(1-t_E h)\rangle_0+o(1)$。这里 $\log p=L+O(1)$，误差由总变差上界吸收，随机偏差和最终撤销的费用也都是 $o(UL)$。这证明了 (3)。

**与已有带号估计比较。** [Wren Aquila 的预印本定理 A](https://hexagonmath.org/pdf/2612.00985v2#page=1)在文中列明的零点假设及双线性输入下，处理 $d\mid q$、$p\equiv a_d\bmod r_d$，$d\le N^\theta,\ \theta<1,\ r_d\le L^C$，以及逐模数指定端点的 $\mu,\lambda$ 和。兼容时记 $m_d=[d,r_d]$，不兼容时该交集为空。本文没有用该定理来证明 (1)–(4)。

对每个兼容的 $d$，取 $\theta<\gamma<1$，由 (2)，上述替换对未中心化的带号和造成的改变量至多

$$
\ll \frac{N(1+\log\log N)^2}{L\varphi(m_d)}.
$$

用全区间均值除以 $\varphi(m_d)$，或用模 $r_d$ 的单类均值再乘 $\varphi(r_d)/\varphi(m_d)$ 作中心化，同样成立，分别把 (2) 用于 $1,r_d$ 即可。对任意模数子集求和，改变量均可被 $N L^{-c}\sum_{\rm compatible}1/\varphi(m_d)$ 吸收，任取固定 $c<1$。尤其这适用于该文 $c<1/2$ 的误差尺度。此处 $c<1$ 说的是两表之差，未把文献对真表的估计加强到这个范围。

因此，单独保留该类估计的误差大小，再叠加 (1) 的无符号筛前读数、两种准确人数及第一项的粗糙条件，仍容许越过 $2/5$。若进一步掌握真素性、逐目标的更精确符号关系或筛后读数，适用的信息已经改变。特别地，(3) 表明在 $d=1$ 将误差降至 $o(UL)$ 会识别本构造。
