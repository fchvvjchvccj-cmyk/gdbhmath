# 素数标记如何决定整条极值曲线

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-s)　·　[双边大筛与稀疏算术](../contents/2027-01-01.md#area-5)

2027-01-01 · [短段选取定理 (O2)](SPARSE-ARITHMETIC-OPTIMAL-CLASSES.md) · [从极值曲线反求标记](SPARSE-ARITHMETIC-CLASS-INVERSE.md)

沿用 (O1)–(O2) 的全部记号。第一节另加素数权重有极限分布的条件。第 5 节举例说明仅有 (O1) 时哪一步会失效。以下极限都对整数模数平均，允许事后选择所有预算 $k$ 和起点 $x$。

## 1　连续公式

对每个固定的正整数 $r$，假设在 $p\le z$ 的素数中
$(p\bmod r,b(p))$ 的经验分布弱收敛。略去 $p\mid r$ 不影响结论。记极限为 $(u\bmod r,y)$ 的分布。第一坐标在单位类上均匀，$0\le y\le C$。所有期望只用有限个模数，可以取其最小公倍数，故不需要额外的独立性假设。令

$$
c_r(a)=\varphi(r)\rho_{r,a}=\mathbb E(y\mid u\bmod r=a).
$$

第二个等号可由固定类中带权素数个数的极限经分部求和、再比较 (O1) 的首项得到。特别地 $\mathbb E y=d$。

写 $v_m=M/\varphi(m)$，$T=P/x$，$K=k\lambda/M$。定义

$$
\mathcal H_m(K,T)=\inf_{\eta\ge0}
 \left(K\eta+\int_{1/T}^\infty
       \mathbb E[\,y/t-v_m c_m(u)-\eta\,]_+\,dt\right).               \tag{L1}
$$

这里 $\mathbb E[\,\cdot\,]_+$ 一律表示**先取正部，再取期望**。若 $c_m=0$，则该类上 $y=0$ 几乎处处。全式只需一维最小化。

**定理。** 在上述弱收敛条件下，

$$
\boxed{\quad
 \mathbb E_M\sup_{k,x}\left|\ell D_{m,k}(x)
                   -\mathcal H_m(k\lambda/M,P/x)\right|=o(1).\quad}  \tag{L2}
$$

若 $b(p)$ 为固定域的非负有限类函数，右侧可取 $O(\lambda^{-1/3})$。第 3 节给出有限求值公式。此处 $m$ 随 $M$ 变化，条件中并没有对增长模数假定弱收敛的一致速度。

## 2　连续化证明

**先截尾。** 先固定充分大的 $B$，令 $M$ 趋于无穷。可用[选取定理第 5 节](SPARSE-ARITHMETIC-OPTIMAL-CLASSES.md)的两步极限。有限表的前 $k$ 个正分之和等于

$$
\inf_{\eta\ge0}
    \left(K\eta+\frac{\lambda}{M}
    \sum_{x<p\le BP}[\,b(p)P/p-v_m c_m(p)-\eta\,]_+\right).         \tag{L3}
$$

取阈值在第 $k$ 和第 $k+1$ 个分数之间即可，包括分数并列、$k=0$ 和名额有余。连续式截到 $t=B$ 的误差一致为 $O(1/B)$。事实上 $v_m\ge1/2$，在 $c=c_m(u)>0$ 的行中，$t>B$ 只需积到 $C/(v_m c)$。按 $u\bmod m$ 取条件期望后，尾部至多 $c\log_+(2C/(Bc))\le 2C/(e B)$。这里 $\log_+ z=\max(0,\log z)$。

**将条件均值投影到固定模数。** 再固定 $R\ge2$，令 $r=\gcd(m,\operatorname{lcm}(1,\ldots,\lfloor R\rfloor))$，只取有限种值。用 $c_r$ 替代 $c_m$。连续式中因正部为 1-Lipschitz，截断后平均代价至多

$$
B\mathbb E_M v_m\,\mathbb E_u|c_m-c_r|
             \ll B\sqrt{\log(2R)/R}.                                 \tag{L4}
$$

右侧由 (O8)、柯西不等式及 $v_m$ 的二阶矩得到。$\mathbb E_u$ 按单位类的均匀分布求平均。将 $\mathbb E_M$ 作用于其后的整个乘积。

有限表中需控制的代价为

$$
\frac{\lambda}{M}\mathbb E_M
       \left(v_m\sum_{2M<p\le BP}|c_m(p)-c_r(p)|\right)
$$

加上可能的 $M<p\le 2M$ 部分。后者即使只用 $2C$ 也为 $O(\lambda/\ell)$。中间引入 (O8) 的 $m_0$，令其截断参数为 $R_0=(1+\log\ell)^6$，于是 $r\mid m_0$（充分大时）。

1. 从 $c_m$ 到 $c_{m_0}$，每个单位类只计第一颗素数时，代价由 (O8) 至多 $O(\lambda\sqrt{\log(2R_0)/R_0})=o(1)$。因 $v_m/M=1/\varphi(m)$，此处可直接对所有行求绝对值之和。
2. 余下素数个数记为 $J_m$。由 (O4)，$\mathbb E_M J_m\ll B^2M/\lambda^2$，也有 $J_m\ll BM/\lambda$。故 $\lambda\mathbb E_M(v_m J_m)/M\ll B^{3/2}/\sqrt\lambda=o(1)$。这一步不要求各类里的素数个数近似相同。
3. 从 $c_{m_0}$ 到 $c_r$，若 $m_0>\ell$，用 $O(Bv_m)$ 和 (O8) 的例外概率、二阶矩即可。否则对普通素数用小模数的 Siegel–Walfisz 估计，逐个单位类的计数上界为 $O(BM/(\lambda\varphi(m_0)))$。这一上界也可从普通权重的 (O1) 在 $[\sqrt{BP},BP]$ 上分二进段得到。因 $c_{m_0}$ 是 $c_m$ 的条件均值，$\mathbb E_u|c_{m_0}-c_r|\le\mathbb E_u|c_m-c_r|$。故第三步至多为 (L4) 同阶加 $o(1)$。

**固定模数、任意阈值。** 限制 $v_m\le D$，$D$ 为充分大的固定数。其余部分可对两式都扣去 $v_m c_r$ 替换为零的同式，差至多 $O(Bv_m)$，故只须对 $0\le v_m\le D$ 证明一致收敛，最后令 $D$ 增大。设

$$
W=P/(1+\eta),\qquad s=p/W,\qquad q=(v_m c_r+\eta)/(1+\eta).
$$

(L3) 的求和项成为 $\ell/W$ 乘以 $[b(p)/s-q]_+$ 之和，连续积分成为对 $s$ 的对应积分，范围 $x/W<s\le BP/W$。若 $\eta\ge1$ 则 $q\ge1/2$，否则 $BP/W\le2B$。所以只需 $s\le A=2(B+C+1)$，非空时 $W\ge x/A$，$\log W=\ell+O_B(\log\ell)$。

在 $0<s<\delta$ 上将正部写成 $b(p)/s-\min(b(p)/s,q)$。第二项连同相应积分均为 $O_{D,C}(\delta)$，用素数个数上界。第一项由模 1 的 (O1) 一致给出
$\ell\sum_{x<p\le\delta W} b(p)/p=d[\log(\delta W/x)]_++o(1)$，取 $0<\delta<1$ 固定。其积分完全相同。在 $\delta\le s\le A$ 上，固定模数的弱收敛及素数定理给出 $\ell/W$ 乘经验测度收敛到 $ds$ 乘标记分布。具体地先对任意固定的 $s$ 子区间在两端相减，再用有限网格逼近连续函数。$q$ 的取值有界、正部对 $q$ 一致 Lipschitz，端点可在同一网格中夹逼，因为 $ds$ 无原子。故误差对两个端点和所有 $\eta$ 一致。先放小 $\delta$，再令 $D,R$ 及最后的 $B$ 趋于无穷。两式求下确界的误差至多为相应一致误差，证明了 (L2)。

## 3　有限个类型的显式分配

设 $E/\mathbb Q$ 为固定伽罗瓦域，以 $i$ 枚举共轭类，比例为 $\delta_i$，权重为 $f_i\ge0$。令 $J_m=E\cap\mathbb Q(\zeta_m)$。写 $c_{m,i}$ 为所有在 $J_m$ 上与 $i$ 限制相同的类中 $f$ 的加权平均，权为 $\delta$。由[式 (F1)](SPARSE-ARITHMETIC-FROBENIUS.md)，对于类型 $i$ 的好素数和相容单位类，$c_m$ 都等于这个数。条件分布由固定复合域的 Chebotarev 定理给出，故 (L1) 变为

$$
\boxed{
 \mathcal H_m(K,T)=
 \max_{\substack{u_i\ge0\\\sum_i u_i\le K}}
 \sum_i\left(\delta_i f_i\log(1+T u_i/\delta_i)
                      -v_m c_{m,i}u_i\right).
 }                                                                    \tag{L5}
$$

若 $f_i=0$，取 $u_i=0$。其余行取

$$
u_i=\delta_i\left[f_i/(v_m c_{m,i}+\eta)-1/T\right]_+.
$$

$\eta=0$ 时若已可行就停止，否则把 $\eta$ 增至总和恰为 $K$。$K=0$ 时任一足够大的 $\eta$ 可用。事实上，固定乘子后对每一行求导得此解，代回扣掉 $\eta u_i$ 的式子即是 (L1) 相应行的积分。互补条件 $\eta(K-\sum u_i)=0$ 给出等号。

这时可以略去第 2 节的两次投影和弱收敛近似，直接得到所称速度。每行积分和素数和的正部截点都是 $W_i=P f_i/(v_m c_{m,i}+\eta)\ll P$。若 $W_i>x$，该行的 (L3) 等于

$$
\ell f_i\sum_{\substack{x<p\le W_i\\p\in i}}p^{-1}
    -\frac{\ell f_i}{W_i}\#\{x<p\le W_i:p\in i\}.
$$

对固定类型的调和和用 (O1)。个数估计用同式分部求和，主项为 $\delta_i\int_x^{W_i}dt/\log t$，误差为 $O_N(W_i\ell^{-N})$。把 $\ell/\log t$ 换成 1，总误差为 $O((\log\ell)^2/\ell)$。这给出 (L1) 对应的积分，统一于所有截点。对每个 $f_i>0$ 都有 $c_{m,i}\ge\delta_i f_i$，从而 $B=\lambda^{2/3}$ 时截尾没有损失。结合 (O2) 得到所列速度。

普通素数 $f=1$ 是方便的检验。令 $u=\min(K,[1/v_m-1/T]_+)$，则
$\mathcal H_m=\log(1+Tu)-v_m u$。表中的名额按 $\lambda/M$ 计量，所以即便尚有未用名额，超过这个停止点也不增加极值的连续近似。

## 4　无预算限制的第三项及其分布

取 $0\log0=0$，记

$$
I_m=\mathbb E(y\log y)
         -\frac1{\varphi(m)}\sum_{a\bmod m}^{*} c_m(a)\log c_m(a)
      \ge0.                                                          \tag{L6}
$$

不等式由凸性得出。$d>0$ 时，若将概率测度分别按 $y/d$ 和 $c_m/d$ 加权，$I_m/d$ 正好是前者相对于后者的相对熵。零密度行中两测度均为零。

当 $K\ge 1/v_m$，可在 (L1) 取 $\eta=0$，因为正部非零部分在 $(t,u,y)$ 空间的测度至多 $\mathbb E(y/(v_m c_m))\le1/v_m$，$0/0$ 算零。逐行积分后有

$$
\mathcal H_m(K,T)=d(\log(T/v_m)-1)+I_m+O(d v_m/T).                 \tag{L7}
$$

具体地，$yT>v_m c_m$ 时积分为 $y\log(yT/(v_m c_m))-y+v_m c_m/T$。其余行积分为零，略去最后一项后的表达式与零相差至多 $v_m c_m/T$，因为 $0\le s(1-\log s)\le1$ 对 $0\le s\le1$ 成立。再用 $\mathbb E(y\log c_m)=\mathbb E(c_m\log c_m)$。

取 $\lambda=\log\ell$，$x=m$，不限制预算。由 (L2)、(L7) 和 $v_m$ 的有界均值，

$$
\boxed{\quad
 \log m\,\max_A |r_{m,A}(m)|
   =d\left(\log\log m-\log\log\log m-1
                            +\log\frac{\varphi(m)}m\right)+I_m
        +o_{L^1(M)}(1).\quad}                                       \tag{L8}
$$

这里 $o_{L^1(M)}(1)$ 指绝对值在 $M<m\le2M$ 上的均值趋零。将 $\ell$ 换成 $\log m$ 只改变 $O((1+\log\ell)/\ell)$ 的平均误差，由 (L2) 与 (L7) 即可。固定域情形 (L8) 的余项仍为 $O_{L^1(M)}((\log\log M)^{-1/3})$。

* $b(p)$ 为 $X^2+1$ 的不同根数时，$d=1$，$4\mid m$ 时 $I_m=0$，否则 $I_m=\log2$。这里单个模数能否识别权重发生了变化。
* $b(p)$ 为 $X^3-2$ 的不同根数时，$d=1$，$I_m=(\log3)/2$ 对所有模数相同。模 3 的两个单位类内平均根数都是 1。若只计三根类型且每次权重为 3，则 $d=1/2$，$3\mid m$ 时 $I_m=(\log3)/2$，否则 $I_m=(\log6)/2$。

还能给出扣去前两项后的极限分布。取独立的整数值变量 $V_p$ 满足 $\Pr(V_p\ge j)=p^{-j}$（$j\ge0$）。令

$$
r_R=\prod_{p\le R}p^{\min(V_p,\lfloor\log R/\log p\rfloor)} .
$$

则 (L8) 左侧减去 $d(\log\log m-\log\log\log m)$，依分布及一阶绝对矩收敛至

$$
-d+d\sum_p {\bf1}_{V_p>0}\log(1-1/p)+\lim_{R\to\infty}I_{r_R}. \tag{L9}
$$

最后的极限单调下降且非负，因为细化条件使条件均值的凸函数的期望不减。素数级数绝对可积。对固定 $R$，有限素数的整除分布由中国剩余定理给出，$p>R$ 的级数尾在两侧均被 $O(\sum_{p>R}p^{-2})$ 控制。以 $\gcd(m,\operatorname{lcm}(1,\ldots,\lfloor R\rfloor))$ 代 $m$ 的熵差误差由 (O8) 和 $s\log s$ 在 $[0,C]$ 上的一致连续性知平均趋零。这证明了 (L9)，同时保留两项之间的依赖。有限域情形的 $I_m$ 只用 $m$ 与最大阿贝尔子域导子的最大公因数，因而 (L9) 的最后一项只需有限次计算。

## 5　小模数估计不能保证第三项稳定

构造一个确定性的 $b(p)\in\{0,1,2\}$，每个单位类的 $\rho_{m,a}=1/\varphi(m)$ 且满足 (O1)。即使减去 $\log(\varphi(m)/m)$ 的影响，(L8) 中对应的剩余项也将沿两列区间分别趋于 0 和 $\log2$。

令 $X_1=2$，$X_{j+1}=X_j^3$。略去素数 2 的取值差异。在奇数编号的 $(X_j,X_{j+1}]$ 上取 $b=1$。偶数编号的区间分成完整的二进段 $(N,2N]$。在每段开始将全部 $l\le\sqrt N$ 的每个模 $l$ 余数类的计数器清零。依次处理本段素数 $p$，将属于 $p$ 的各计数器同时加同一个符号 $\sigma_p\in\{-1,1\}$，取令新平方和较小的符号，并列取 $+1$。令 $b(p)=1+\sigma_p$。

每步平方和增量至多 $\lfloor\sqrt N\rfloor$，因为两个符号的平均增量恰为它。故任何前缀中每个计数器绝对值至多 $N^{3/4}$。固定 $A>0$，$x$ 足够大时，所有从 $x$ 起遇到的段都有 $(\log x)^A\le\sqrt N$。第一段从中途开始只需减两个前缀。分部求和并累加二进段，任意 $l\le(\log x)^A$ 及其任一类中

$$
\left|\sum_{\substack{p>x\\p\equiv a\bmod l}}
                   \frac{b(p)-1}p\right|\ll x^{-1/4}.
$$

故常数项可吸收收敛的级数，(O1) 由普通素数的估计推出。

取 $M=X_j^2$。对任意固定 $B$，从 $M$ 至 $BP$ 的所有素数都落在同一大段。在偶数编号段内，任何固定类和任何所需子区间上两个符号的计数之差至多 $O((BP)^{3/4})$，由上述前缀界作几何求和可知。因而第 2 节只使用局部标记分布的证明仍适用，$c_m\equiv1$，奇数编号段用 $y=1$，偶数编号段用 $y=0,2$ 各半。也可直接用第 3 节的截点计算。于是

$$
\mathbb E_{X_j^2}\left|
       \log m\,\max_A |r_{m,A}(m)|
       -\left(\log\log m-\log\log\log m-1+\log(\varphi(m)/m)\right)
       -{\bf1}_{2\mid j}\log2\right|\longrightarrow0.                \tag{L10}
$$

在固定模数上把素数和的所有对数次误差都控制住，依然不能消除这种震荡。下篇说明如何从预算随 $m$ 变化时的极值反过来检测标记分布的收敛性。
