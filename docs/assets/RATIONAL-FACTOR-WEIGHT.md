# 一个光滑有理权，何时向下取整就能数出素数行

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-r)　·　[22　因子取整与临界精度](../INDEX.md#t22)

2026-12-16 · [数学资产库](../MATH-ASSETS.md) · [区间计数](DIVISOR-TAIL-OBSERVATIONS.md) · [临界截断](RATIONAL-FACTOR-THRESHOLD.md) · [可分离的对数矩](FACTOR-LOG-MOMENTS.md)

**用途。** [按约数选区间](ORDERED-DIVISORS.md)已给出硬截断的逐行计数。这里让两个因子的权精确互补，保留一个符号确定、可量化的余项。在 $D$ 为 $M^{2/3}$ 的固定正比例时，只用三次有理权就能使这个余项一致趋于零。下面为纸面推导，未作 Lean 核验。

## 1. 对每个输入成立的恒等式

令 $z=M^{1/3}$，$H=M^{2/3}$，$\sqrt M\le D\le H$。取任意 $\mathcal A\subseteq[M/2,M)\cap\mathbb N$，每行最小素因子至少为 $z$。本篇允许保留平方，记其中素数平方数目为 $s_2$，素数行数为 $P$。取固定正整数 $k$，定义

$$
w_k(q,v)=\frac{q^k}{q^k+v^{2k}},\qquad
Z_k(\mathcal A)=|\mathcal A|-\frac{s_2}2-
\sum_{\substack{v\le D\\v\in\mathbb P}}
\sum_{\substack{q\in\mathcal A\\v\mid q}} w_k(q,v).
$$

有

$$
\boxed{\displaystyle
Z_k(\mathcal A)=P+E_k(\mathcal A),\qquad
E_k=\sum_{\substack{q=ub\in\mathcal A\\ u,b\in\mathbb P,\ u<b,\ b>D}}
\frac{u^k}{u^k+b^k}\ge0 .}
\tag{1}
$$

**逐行检查。** 素数大于 $D$，贡献 1。平方 $v^2$ 在唯一可见底数处给出 $1/2$，再扣掉 $s_2/2$ 后为零。两个不同素数的乘积 $ub$ 满足 $u<\sqrt M\le D$，且

$$
w_k(ub,u)=\frac{b^k}{u^k+b^k},\qquad
w_k(ub,b)=\frac{u^k}{u^k+b^k}.
$$

若两端可见，两项恰好互补。若 $b>D$，未扣掉的恰好是 (1) 中的正项。记这类合数数目为 $m$。因 $u/b=q/b^2<M/D^2$，

$$
0\le E_k\le m\left(\frac{M}{D^2}\right)^k .
\tag{2}
$$

若右边小于 1 就有 $P=\lfloor Z_k\rfloor$。若右边至多 $\epsilon<1/2$ 且能读到误差严格小于 $1/2-\epsilon$ 的近似值，取最近整数即可。若已知 $E_k\le\epsilon$，则 $Z_k>\epsilon$ 也足以证明含素数。

## 2. 为什么在上端用三次足够

取 $D\ge cH$，其中 $0<c\le1$ 固定。标记行有 $z\le u<M/D\le z/c$ 和 $D<b<H$。由[素数定理](https://tigerweb.towson.edu/akumchev/distributionofprimesnotes.pdf#page=9)分别数两个因子，有 $m\ll_c M/\log^2 M$。所以

$$
\boxed{\displaystyle
0\le Z_3-P\ll_c(\log M)^{-2},\qquad P=\lfloor Z_3\rfloor
\quad(M\text{ 充分大}).}
\tag{3}
$$

对每个输入都成立，无需 $M-q$ 为素数，无需去掉例外集。若只要简单的有限误差保证，可直接用 $m\le|\mathcal A|$ 和 (2)，或用 $u,b$ 候选区间里素数个数的乘积。

**三次在这个权族中的必要性。** 对[边界度数篇](TAIL-DEGREE-PROFILE.md)的真实好目标，$D=(1-\eta)H$，$L^{-A}\le\eta\le L^{-a}$，$L=\log X$，$0<a\le A$ 固定。所有标记的 $u/b=(1+O(\eta))M^{-1/3}$ 一致成立。因此对每个固定 $k$，

$$
E_k=(9/4+o(1))\rho_M\eta^2 M^{1-k/3}/L^3 .
\tag{4}
$$

故 $k=1,2$ 时即使保留真实素数端点，误差仍趋于无穷。$k=3$ 时一致趋零。这里的必要性只针对这个有理权族直接下取整，不排除其他权或其他观测。恰好 $D=H$ 时没有标记，所有正整数 $k$ 都精确。

## 3. 一个不用渐近符号的起点

对 $M\ge1728$，只要 $D\ge H/2$，任意上述集合都满足

$$
\boxed{\displaystyle
0\le Z_3-P\le
\frac9{16}+\frac{31}{10z}+\frac{15}{z^2}+\frac{64}{z^3}
\le\frac{1039}{1080}<1.}
\tag{5}
$$

**证明。** $z\ge12$，所有因子均为奇数。把 (1) 的每项放宽成 $(u/b)^3$，再把 $u,b$ 放宽为所有相应范围的奇整数。固定 $H/2<b<H$，令 $U=M/b$。除最大的一个 $u$ 外，每项都不超过它右侧长 2 区间上函数的平均值，这些区间的内部互不重叠，得到

$$
\sum_{\substack{z\le u\le U\\u\ {\rm odd}}}u^3
\le U^3+\tfrac12\int_z^U x^3\,dx
=U^3+(U^4-z^4)/8 .
$$

除以 $b^3$ 并写 $s=b/H$，右侧变为

$$
f(s)=z^{-3}s^{-6}+\tfrac18 z^{-2}(s^{-7}-s^{-3}).
$$

它在 $[1/2,1]$ 上非负递减。各 $s$ 的间距至少 $2/H$，保留最小的一项，对其余各项用左侧长 $2/H$ 的区间积分。于是

$$
E_3\le f(1/2)+\tfrac H2\int_{1/2}^1 f(s)\,ds
=\frac{64}{z^3}+\frac{15}{z^2}+\frac{31}{10z}+\frac9{16}.
$$

代入 $z=12$ 得 (5)。证明没有使用素数分布或目标平均。若 $Z_3$ 只能近似读出，令上述误差上界为 $e$。对近似值先减 $e/2$ 再取最近整数，只要读数绝对误差严格小于 $(1-e)/2$ 就能恢复 $P$。因此在这个范围内，统一取误差小于 $1/64$ 已经足够。

**起点以外的手算例。** $M=180,D=14$，取 $119,121,143,161,169,173$ 六行，另一端依次为 $61,59,37,19,11,7$，都是素数。平方 $121,169$ 按半权修正，$143=11\cdot13$ 两端互补，$173$ 为素数。仅 $119=7\cdot17$ 和 $161=7\cdot23$ 有余项。因此

$$
Z_3=1+\frac{343}{5256}+\frac{343}{12510},\qquad \lfloor Z_3\rfloor=1 .
$$

结论只针对所列六行。

## 4. 把旧目标的零表示直接用作比较基准

按[共同窗口](SIGNED-DIVISOR-TRANSFER.md)取新旧两批，保留所有行，平方各自修正。设

$$
Z=Z_k(\mathcal A_M)-Z_k(\mathcal A_N),\qquad
0\le E_k(\mathcal A_Y)\le\epsilon_Y .
$$

那么

$$
Z-\epsilon_M\le G(M)-G(N)+R_N\le Z+\epsilon_N ,
\tag{6}
$$

其中 $R_N$ 表示旧窗口漏去的分拆数。故即使不假设反例，$G(M)-G(N)\le\lfloor Z+\epsilon_N\rfloor$。若 $G(N)=0$，则 $R_N=0$，得到

$$
\boxed{\displaystyle Z<1-\epsilon_N\quad\Longrightarrow\quad G(M)=0.}
\tag{7}
$$

例如 $M\ge1728$、$H/2\le D\le H$、$k=3$ 时，两侧在同一个 $M$ 窗口内，故 (5) 同时适用。此时 $Z<41/1080$ 就能推出 $G(M)\le G(N)$。若 $Z<-1039/1080$，则 $G(N)\ge1$。这两条都是对两个指定偶数的充分条件，不需要先假设 $G(N)=0$。

**方向值得注意。** 上界只需控制旧侧余项，新侧余项自动朝有利方向。若 $\epsilon_M+\epsilon_N<1$，在旧目标无分拆的假设下，(7) 的条件也是必要的，因为新目标也无分拆时 $Z\le\epsilon_M$。若再有 $Z+\epsilon_N<0$，便直接排除了旧目标零表示。将 (7) 用于[传播命题 A](EXCEPTION-PROPAGATION.md)仍须给出对每个假设反例都成立的短位移估计。

## 5. 算术内容还剩在哪里

$Z_k$ 需要知道行的位置 $q$ 和整除条件 $v\mid q$ 的**联合加权和**。只给每点一个 $F(v)$ 通常不能计算它，因此 (3) 与[逐个因子查询下界](TAIL-QUERY-RANGE.md)相容。也不能把输出只有一个实数理解为只需读取一行数据。

代入真实集合后，内和的非平凡部分可按 $q=vb$ 重写，$b$ 必是素数，$Y-vb$ 也要为素数。光滑权去掉了 $v^2=q$ 处的跳跃，却仍要控制这些真实的乘积与素数条件。若为估计 $Z$ 已逐项判定了所有这些行，就已掌握合数表。此时向下取整是精确归约，不代表已经解决了逐个偶数的解析估计。
