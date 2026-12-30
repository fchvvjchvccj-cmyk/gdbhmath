# 分组价格的算术含义与几乎所有偶数的估计

整理　**Le Cao**　·　[首页](../../README.md) · [总索引](../README.md) · [几何恢复、观测与容量](../contents/research-geometry.md)

第六轮 · [分组对偶](GROUP-FLOW.md) · [非对角核](GROUP-ENERGY.md) · [临界猜想](OPEN.md)

这里 $M$ 为偶数，$D=\lfloor M^{1/3}\rfloor$，$R=\lfloor(M-1)/(D+1)\rfloor$，$S$ 可随 $M$ 变化，$W=\prod_{p\in S}p$。$\mathfrak S(M)=2C_2\prod_{p\mid M,\ p>2}(p-1)/(p-2)$，$C_2=\prod_{p>2}(1-(p-1)^{-2})$。本篇单独说明哪些量已经可估，哪些量仍包含未证的加法关联。

## 1. 一族可用的精确价格

若 $(h,W)=1$，则 $h\mid r_S$ 当且仅当 $h\mid r$。故以下均为分组可用的边际

$$
U_h=\sum_{s:\ h\mid s}T_s=\sum_{h\mid r}F_r .
$$

任一价格均有唯一展开 $u_s=\sum_{h\mid s}\lambda_h$，其中 $\lambda_h=\sum_{a\mid h}\mu(h/a)u_a$。$h$ 只取 $J=\{h\le R:(h,W)=1\}$，盒约束为 $0\le\sum_{h\mid s}\lambda_h\le1$，蕴含 $|\lambda_h|\le2^{\omega(h)}$。该变换不会凭空减小自由度。

令

$$
G_h=\sum_{j<M/h}\Lambda(j)\Lambda(M-hj),\qquad
 A_h=\sum_{d\le D}\mu(d)\sum_{hdr'<M}\log(hr')\Lambda(M-hdr').
$$

先不截断 $d$，固定 $j=dr'$ 时 $\sum_{d\mid j}\mu(d)\log(hj/d)=\Lambda(j)+[\ j=1\ ]\log h$，所以

$$
\boxed{U_h=G_h+\log h\,\Lambda(M-h)-A_h.} \tag{1}
$$

尤其 $G_1=A_1+V\ge A_1-N_S$。任何一组 $U_h<0$ 都贡献下界 $N_S\ge-U_h$，更一般地，若非负 $\lambda_h$ 满足 $\sum_{h\mid s}\lambda_h\le1$，则 $N_S\ge-\sum_h\lambda_h U_h$。例如所有不同的 $h>\sqrt R$ 若两两最小公倍数大于 $R$ 可以同时定价 1。一般必须检查交叠。

对不同的 $S$，第 (1) 式解释了哪些挑战仍然存在。只要没有剥去 $h$ 的任何素因子，同一斜率 $h$ 的测试价格一直可用。任何 $S$ 都不能消除常数价格 $h=1$ 的亏量。若 $N_S\le(2C_2-\delta)M$ 且 $\delta>0$ 固定，则由下节 $A_1$ 估计有 $G_1\ge(\delta+o(1))M$。高次素数幂的位置至多 $O(\sqrt M L)$，在任一端出现的总权 $O(\sqrt M L^3)$。从而得到充分大偶数的真素数分拆，且无序数至少 $(\delta/2+o(1))M/L^2$。$2C_2>1$ 也可直接看出，$\prod_{n\ge2}(1-1/n^2)=1/2$，只保留 $n=p-1,\ p>2$ 严格增大。因此 $N_S\le M$ 足够强。这一蕴含不作为证明 $N_S$ 的前提。

## 2. 可逐点控制的短模数部分

任给 $A>0$，存在 $B=B(A)$。令 $H=\lfloor M^{1/6}/L^B\rfloor$。则

$$
\sum_{h\le H}2^{\omega(h)}
 \left| A_h-M\kappa_h(M)\right|\ll_A M/L^A,\quad
 \kappa_h(M)=
 \begin{cases}
 \displaystyle\frac{\mathfrak S(M)}h\prod_{p\mid h}\frac{p-1}{p-2},&(h,M)=1,\\
 0,&(h,M)>1 .
 \end{cases} \tag{2}
$$

所以对全部支持于 $h\le H$ 的合法展开，同时有

$$
-\sum_h\lambda_h U_h
   =\sum_h \lambda_h(M\kappa_h-G_h)+O_A(M/L^A).
$$

误差不乘价格族的大小。若 $\lambda_h\ge0$，舍弃 $G_h$ 即得可独立估计的一侧上界。它适合处理总预算较低的价格族，对 $\lambda_1=1$ 仍不够。$h>H$ 的价格也未被这个替代吸收。

**证明 (2)。** 若 $(hd,M)>1$，非零项的 $M-hdr'$ 必为 $p^a$，$p\mid M$。这样的素数幂至多 $O(L^2)$，每个 $M-p^a$ 的有序三因子分解数和所乘权重合计 $M^{o(1)}$。故这些项总费用 $M^{o(1)}$。下同。

对 $(hd,M)=1$，按模 $q=hd$ 的剩余类 $M$ 作分部求和。对 $x\le M-hd$ 的权为 $\log((M-x)/d)$，绝对值与总变差均 $\le L$。把 $\Lambda$ 换成密度 $1/\varphi(q)$，所用的总误差至多

$$
O\left(L\sum_{q\le HD}\tau(q)^2 E^*(M,q)\right),\qquad
 E^*(M,q)=\max_{y\le M,(a,q)=1}|\psi(y;q,a)-y/\varphi(q)|.
$$

用 [Bombieri–Vinogradov 定理式 (6)](https://mathworld.wolfram.com/Bombieri-VinogradovTheorem.html) 取充分大对数节省。带权版由 Cauchy、平凡界 $E^*\ll ML^2/q$ 和 $\sum_{q\le M}\tau(q)^4/q\ll L^{16}$ 推出。最后一式由欧拉积一次项 $16/p$ 或与 $\zeta(1+s)^{16}$ 卷积得出。补齐积分的最后 $hd$ 长度每项至多 $O(hd(1+L)/\varphi(hd))$，合计 $M^{1/2+o(1)}$。因而所需主项为

$$
M\sum_{\substack{d\le D\\(d,M)=1}}\frac{\mu(d)}{\varphi(hd)}(\log(M/d)-1) .
$$

对 $(h,M)=1$ 写

$$
\sum_{(d,M)=1}\frac{\mu(d)\varphi(h)}{\varphi(hd)}d^{-z}
 =\zeta(1+z)^{-1}P_h(z).
$$

$P_h$ 在 $p\mid M$ 处的因子为 $(1-p^{-1-z})^{-1}$，在 $p\mid h$ 处为 1，其他为 $(1-p^{-z}/(p-1))/(1-p^{-1-z})$。故 $P_h(0)/\varphi(h)=\kappa_h(M)$。设 $P_h(z)=\sum b_n n^{-z}$。逐素数取绝对值给 $\sum|b_n|\ll L^{O(1)}$，$\sum|b_n|n^{1/4}\ll M^{o(1)}$。确实，$p\nmid hM$ 时余项的带权局部绝对和为 $O(p^{-7/4})$，$p\mid M$ 时只多 $\prod_{p\mid M}(1-p^{-3/4})^{-1}=M^{o(1)}$。不带幂次时可用 $\prod_{p\mid M}(1-p^{-1})^{-1}\ll L^{O(1)}$，例如将素因子按大小排列用第 $i$ 个至少 $i+1$ 即够。

由 [Davenport 估计式 (1.3)](https://numdam.org/item/10.5802/aif.2401.pdf#page=4) 取零频并分部求和，$\sum_{l\le x}\mu(l)/l=O_J(\log^{-J}x)$，$-\sum_{l\le x}\mu(l)\log l/l=1+O_J(\log^{-J}x)$。两个极限来自 $\zeta(1+z)^{-1}=z+O(z^2)$ 在正实侧取极限及导数。卷积展开后在 $n\le\sqrt D$ 用这两个估计，余下用带 $1/4$ 次幂的尾界与平凡对数平方界。每个 $h$ 的主项误差为 $O_J(M L^{-J}/\varphi(h))$，$J$ 任意。再用 $\sum_{h\le H}2^{\omega(h)}/\varphi(h)\ll L^{O(1)}$ 即得 (2)。

## 3. 固定素数集的最坏同余类

若 $p\mid M$，所有 $p\mid r$ 的原始行都只能来自反射素数幂 $p^a$。于是

$$
H_p=\sum_{p\mid r}|F_r|\le L^2\sum_{p^a<M}\tau(M-p^a)\le M^{o(1)} .
$$

[合并上界](GROUP-FLOW.md)表明从任意菜单增加这些标签至多得到 $M^{o(1)}$ 的收益，哪怕将 $M$ 的所有素因子都加入。若 $W\mid M$，

$$
0\le N_\varnothing(M)-N_S(M)\le M^{o(1)}. \tag{3}
$$

一般地，$0\le N_{S\setminus\{p:p\mid M\}}-N_S\le M^{o(1)}$。对每个固定有限菜单，总有无限多偶数使其组内抵消在 $M$ 尺度上消失。故不能靠固定比例的合并收益推导一般偶数结论。$M=4^k$ 的奇素标签没有这个退化。删掉所有非互素反射项还使 $p\mid M$ 这些标签收益严格为零。

## 4. 无条件平均结论，同时容许所有菜单

任给 $A>0$，对 $X\to\infty,\ \ell=\log X$ 有

$$
\boxed{\sum_{X<M\le2X}N_\varnothing(M)^2\ll_A X^3/\ell^A.} \tag{4}
$$

因此除 $O_{A,B}(X/\ell^A)$ 个整数外，同时对所有 $S$ 有 $N_S\le M/\ell^B$，任给固定 $A,B>0$。这里先计算未分组再用单调性，所以即使 $S$ 在看过算术表后才选也成立。结论限几乎所有目标，无法排除 $4^k$ 全落在例外内。

**证明。** 取 $r\le 2X^{2/3}$，在不活动的 $r$ 处补零。对固定整数截止 $D'\asymp X^{1/3}$，用

$$
B_r(\alpha)=\sum_{D'<d\le 2X/r}\mu(d)e(rd\alpha),\qquad
 P(\alpha)=\sum_{j\le2X}\Lambda(j)e(j\alpha).
$$

若上限较小则为空。对两个端点分别用上述 Davenport 估计得到 $\|B_r\|_\infty\ll_J(X/r)\ell^{-J}$，对任意固定 $J$ 一致。$\|P\|_2^2\le 2X\log^2(2X)$。由 Parseval，$B_rP$ 在 $X<M\le2X$ 的 Fourier 系数平方和至多 $O_J(X^3/(r^2\ell^{2J-2}))$，此系数就是固定 $D'$ 对应的 $C_r$。

在所有可能的立方根处取步长 $\lfloor X^{1/3}\ell^{-K}\rfloor$ 的网格，使用左近似。网格点数 $O(\ell^K)$，逐点最大值的平方不超过各点平方和。舍入每个 $C_r$ 只改动 $O(X^{1/3}\ell^{1-K})=O((X/r)\ell^{1-K})$。先取 $K$ 再取 $J$ 足够大，遂有

$$
\sum_{X<M\le2X}|C_r(M)|^2\ll_A X^3/(r^2\ell^A)
$$

对实际移动截止成立。最后 $N_\varnothing^2\le(\sum_{r\le2X^{2/3}}1/r)\sum_r r(\log r)^2|C_r|^2$，预留四个对数幂即证。该证法也控制全部分组同时使用从 $1/r$ 推下的质量所得二次界，因为组内 Cauchy 给出 $\sum_s T_s^2/(\sum_{r_S=s}1/r)\le\sum_r rF_r^2$。

这段平均证明甚至控制未分组的绝对值。逐偶数才真正需要利用第 1 节的受限价格或[同位置消项与非对角核](GROUP-ENERGY.md)。

## 5. 增长菜单可以逼近哪条不可消除的下界

所有菜单满足 $N_S\ge(-V)_+$。只允许奇素数时，把 $p\le R$ 的全部奇素数加入，所有奇行落到 $s=1$，偶行的总绝对质量由第 3 节至多 $M^{o(1)}$。因此在没有标签成本限制时，这个下界逐个偶数可达至 $M^{o(1)}$。若允许 2，取全部 $p\le R$ 则精确达到。

还可删去最高的一段素数。设 $M^{-1/12}\le\eta\le1/4$，预设 $S_\eta=\{p>2:p\le(1-\eta)R\}$。则逐点一致有

$$
0\le N_{S_\eta}-(-V)_+\ll\eta^2 M+M^{1/2+o(1)}. \tag{5}
$$

的确，除偶行外，未入主组的 $r$ 一定自身是素数 $p\in((1-\eta)R,R]$。再归并这些组的改善量按[合并界](GROUP-FLOW.md)至多 $\sum |F_p|$。全部高次反射素数幂先按每位置的除数个数付 $M^{1/2+o(1)}$。$p\mid M$ 的另由第 3 节支付。其余真反射素数 $q=M-pd$ 满足

$$
0<q\le M-p(D+1)\le 2\eta M,\qquad q\equiv M\bmod p
$$

对充分大 $M$ 成立，取整误差 $O(D)$ 可吸收。由 [Brun–Titchmarsh 不等式的区间及等差数列形式](https://web.math.princeton.edu/~gyujino/Selbergsieve.pdf#page=2)，候选 $p$ 至多 $O(\eta R/L)$ 个，每个 $p$ 对应至多 $O(\eta M/(pL))$ 个 $q$，因为 $\eta M/p\gg M^{1/4}$。每项至多 $L^2$，故总费用 $O(\eta^2M)$。式 (5) 得证。

例如 $\eta=1/L$ 时，结合 (1)(2) 得

$$
N_{S_\eta}=(M\mathfrak S(M)-G_1)_++O(M/L^2).
$$

这是增长菜单的极限能力，仍有 $G_1$ 这一共同方向。它不能用于固定四标签。

**同期对照。** 第 4 节双倍区间的 Davenport 与 Parseval 证明与[衍射方向](../research-diffraction/REFLECTION-AVERAGE.md)重合，后者还研究更短的平均窗口。本文 $V$ 表示有符号总和，该方向 $V$ 表示另一二次量，比较时须先换记号。同一乘积的精细主项另见[对角分组](../research-diffraction/REFLECTION-GROUPS.md)，本文只需其幂级上界。
