# 预先指定哪些邻近偶数没有分拆，同时保留各固定特征的零点

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-p)　·　[14　指定缺口与约数恒等式的稳定性](../INDEX.md#t14)

2026-12-16 · [数学资产库](../MATH-ASSETS.md) · [单个孤立缺口](ISOLATED-JUMP-MODEL.md) · [分组证明](REFLECTED-PRIME-BLOCKS.md) · [平衡代价](PRIME-BALANCE-PRICE.md) · [约数恒等式的偏差](DIVISOR-DEFECT.md)

**改进与取舍。** 一列目标可以预先给出任意有限的相对位置，多个目标可以共用素数。这次仍保留全部固定特征在开右半平面内的零点及重数。三角和变化的证明给出 $o(m\log^2 m)$，未得到单个孤立缺口篇的 $O(m)$。下述构造只改变素数权，缺口出现在删点后的素数子集里。全文为纸面推导，待独立复核。

## 1. 可以指定什么

预先给定任意一列非空有限集 $\mathcal H_j\subset 2\mathbb Z_{\ge0}$，令 $K_j=|\mathcal H_j|$，$H_j=\max\mathcal H_j$。写 $L_x=\log(2x)$，$\ell_x=1+\log\log(3x)$，$F(n)=n/\varphi(n)$。存在一列递增偶数 $N_j$ 和两套权 $u$，分别使用整数补偿与分摊补偿。每套权分别满足以下全部性质。记 $A=\{p\in\mathbb P:u(p)>0\}$，$\mathcal B=\bigcup_j(N_j+\mathcal H_j)$，$R(m),R_A(m)$ 为原素数与该子集的有序分拆数，$G_u(m)=\sum_{p+q=m}u(p)u(q)$ 只计素数，$G$ 为原对数权版本。

1. $A$ 在素数中有相对密度 1。每个 $m\in\mathcal B$ 原有 $R(m)\asymp mF(m)/L_m^2$，现有 $R_A(m)=G_u(m)=0$。
2. 对所有 $m\to\infty$、$m\notin\mathcal B$，一致地有

$$
R(m)-R_A(m)=o(m/L_m^2),\qquad G_u(m)-G(m)=o(m F(m)).
   \tag{1}
$$

3. 对每个固定 $B>0$，从充分晚的一代起，整个 $|h|\le L_{N_j}^{B}$ 的偶位移区间内，恰在 $h\in\mathcal H_j$ 处无分拆，其余各点都有 $\asymp N_j F(N_j+h)/L_{N_j}^2$ 个有序分拆。这个区间包含所指定的整套位置。
4. 两套权分别来自有非负乘性系数的狄利克雷级数的负对数导数。每个固定特征的扭转与相应 $L$ 函数在 $\Re s>0$ 内零点、极点和重数相同。模 1 时留数也相同。两者都满足 $0\le u\le2\Lambda$。
5. 对每个固定模数 $q$ 及模 $q$ 周期函数 $|f|\le1$，有

$$
\left|\sum_{n\le x}(u(n)-\Lambda(n))f(n)\right|\ll_q L_x\ell_x^2.
   \tag{2}
$$

   因此对 $T_v(m)=\sum_{a,b\ge1,\ a+b\le m}v(a)v(b)$，有 $T_{u-1}(m)-T_{\Lambda-1}(m)=O(mL_m\ell_m^2)$。

例如各代依次指定 $\{0,4\}$、$\{0,2,8\}$ 或 $\{0,2,\ldots,2j\}$。还可枚举所有非空有限偶位移集并令每个集合反复出现。这里的 $N_j$ 由构造选择，增长可能极快。式 (1) 没有排除指定窗口外原本分拆很少的其他偶数也失去分拆。

## 2. 每一代选点

固定 $j$，取 $q_j$ 为大于 $H_j$ 的 $j!$ 的倍数，另取任意偶数 $b_j\ge 2j+4$（要同时达到[两种最优平方代价](PRIME-BALANCE-PRICE.md)，取 $b_j\ge 2j(K_j+1)+4$）。记 $C_j\ge1+K_j+q_j+b_j+H_j$ 为包括[分组篇式 (3)](REFLECTED-PRIME-BLOCKS.md)常数的固定数。随后选整数 $Y=Y_j$，写 $L=\log(2Y)$，$U=U_j=\sqrt L$。要求

$$
U_j>4Y_{j-1}^2,\qquad
\sum_{i\le j}C_i\le\ell_{U_j},\qquad
L\ge 2^{8j}
\tag{3}
$$

以及后文所需的其余下限。首代省略第一条。取 $N=N_j\in[5Y/4,3Y/2]$ 偶数。除[分组篇第 1 节](REFLECTED-PRIME-BLOCKS.md)的要求，另取

$$
\sum_{h\in\mathcal H_j}F(N+h)\le C K_j,\qquad
R(N+t)\gg Y F(N+t)/L^2\quad (2\mid t,\ |t|\le L_{2Y}^{\,j}).
\tag{4}
$$

第一条由[间距篇式 (3)](GOLDBACH-SPACING.md)对每个平移的一阶平均与 Markov 不等式，只排除至多一半候选，$C$ 是绝对常数。第二条用该篇第 3 节的几乎处处下界，取固定绝对下界常数和例外指数 $j+3$，再对平移取并集，只排除 $o_j(Y)$ 个起点。这里先固定本代参数才增大 $Y$，可同时保证 $H_j\le L$ 和 $L_{2Y}^j\le Y/8$。相应上界由有限筛得到。

采用分组篇第 2 至 4 节，得到奇素数上的改动 $\delta_j\in[-1,1]$。两种补偿各用自己的 $\delta_j$，整数版本取满足该篇式 (4) 的选择。各代支撑在互不相交的 $[U_j,2Y_j]$。记 $\delta=\sum_j\delta_j$，$w(p)=(\log p)^2/p$，$E_j$ 为该篇标记段的全部受影响端点。则

$$
\sum_{p\in E_j} w(p)\le L^{-1/2},\qquad
\sum_p|\delta_j(p)|w(p)\ll K_j .
\tag{5}
$$

后一式因为其余改动都在 $[Y/2,2Y]$，补偿总量至多等于命中数，且由 (4) 及有限筛全部命中数为 $O(K_jY/L^2)$。整数版本中非零改动的个数也受该数及标记例外控制。分摊版本允许增加更多素数的权，只有负改动会减少支撑。

## 3. 未指定的目标受到多少影响

令 $m$ 足够大。$Y_i\le\sqrt m$ 的各代只影响 $[1,2\sqrt m]$ 中的素数。其余各代由 (3) 至多有一代能在 $[1,m]$ 现身。只需处理这一代，以下简写为 $Y,L,K$。若它出现，则 $m\ge U$ 且 $m<Y^2$。当 $m$ 趋向无穷，所遇到的这类代号也趋向无穷。

标记例外在 $[1,m]$ 中至多有 $O(L^{-1/2}m/L_m^2)$ 个，因为 $w$ 在充分大处递减。其余改动只在 $m\ge Y/2$ 才可见，此时 $L_m\asymp L$。负改动数至多 $O(KY/L^2)$，由 (3) 得 $K=o(L)$，可知删去的素数总数为 $o(m/L_m)$，证明相对密度。

若 $m\notin\mathcal B$，每个非例外的被删端点 $p$ 若破坏一份分拆，则对某个 $h\in\mathcal H_j$，$p,m-p,N+h-p$ 都是素数。三个偏移互异，故[有限筛式 (3)](SIEVE-OVERLAP.md)给出至多 $O(Km\ell_m^3/L_m^3)=o(m/L_m^2)$ 个。每点至多挡住两行。这证明 (1) 第一式，乘以 $O(L_m^2)$ 也控制了相应的加权损失。

对正补偿，标记点及早先各代仍用上述点数界。其余正补偿按[分组篇式 (4)](REFLECTED-PRIME-BLOCKS.md)在能与另一素数配对的点上总量为 $O(R(m)/(b_j-2)+L)$。因为 $R(m)\ll mF(m)/L_m^2$，乘回对数权并用 $b_j\to\infty$，得到 (1) 第二式。这里用 $|u(p)u(r)-\log p\log r|\le(2|\delta(p)|+|\delta(r)|)L_m^2$，素数 2 的改动单列即可。选点条件 (4) 现在给出第 1 节的窗口结论。

## 4. 把符号变为同零点的乘性函数

对任意固定模数 $q$ 及 $|f|\le1$ 的周期函数，分组篇式 (3) 与本篇 (3) 给出
$\left|\sum_{p\le x}\delta(p)f(p)\right|\ll_q\ell_x$。因为从 $j\ge q$ 开始 $q\mid q_j$，更早的有限代只影响常数。由 (5) 及 $\log U_j=\tfrac12\log L$，

$$
\sum_p|\delta(p)|/p
\ll\sum_j\left(K_j/L_{Y_j}^2+L_{Y_j}^{-1/2}/\log^2 U_j\right).
$$

各代可以再推迟，使上式任意小。与[有理欧拉因子篇第 1 至 3 节](TWISTED-PRIME-WEIGHTS.md)相同，取

$$
B_0=\prod_{p>2}(1-1/p)^{-\delta(p)},\quad c=2(B_0^{-1}-1),\quad
Z(s)=\frac{1+c2^{-s}}{1-2^{-s}}
\prod_{p>2}(1-p^{-s})^{-1-\delta(p)}\qquad(\Re s>1).
$$

有 $|c|\le1/2$。整数版本保留有理欧拉因子。分摊版本使用二项级数，奇素数处第 $k$ 次系数为 $\prod_{i=1}^k(1+\delta(p)/i)$，故依旧非负，未要求有理性。奇素数处 $u(p^k)=(1+\delta(p))\log p$，在 2 处 $u(2^k)=(1+(-1)^{k-1}c^k)\log2$。其余 $n$ 取零。

对每个固定狄利克雷特征 $\chi$，商的延拓为

$$
\frac{Z(s,\chi)}{L(s,\chi)}
=(1+c\chi(2)2^{-s})\exp\left(\sum_{k\ge1}\frac1k
\sum_{p>2}\delta(p)\chi(p)^k p^{-ks}\right).
$$

在 $\Re s\ge\eta>0$ 的紧集上，$k\eta\ge2$ 的尾部绝对一致收敛。其他有限多个 $k$ 用周期前缀界及分部求和。故商在 $\Re s>0$ 全纯非零。模 1 在 $s=1$ 的值为 1，其他主特征的留数一般会变，见[约数偏差篇](DIVISOR-DEFECT.md)。没有得到相同函数方程或全平面延拓。

最后，把周期前缀界用于 $p\mapsto f(p^k)$，分部求和加入 $\log p$，对 $k\le\log_2 x$ 求和得 (2)。写 $z=\Lambda-1$、$e=u-\Lambda$，三角和差为 $T_{2z+e,e}$，按第二项的前缀求和，用 $\sum_{n\le m}|2z(n)+e(n)|\ll m$ 即得所列上界。这没有证明原权的三角和上界或任一真实偶数都可分拆。
