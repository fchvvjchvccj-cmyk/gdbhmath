# 真实中心三角和在对数幂长度内的统一局部近似

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-t)　·　[04　中心三角和的局部分布与极值](../INDEX.md#t04)

2026-12-16 · [数学资产库](../MATH-ASSETS.md) · [邻点增量](TRIANGLE-NEIGHBORS.md) · [有限段锯齿估计](SAWTOOTH-BLOCKS.md) · [长段正负大值](TRIANGLE-LONG-RUNS.md) · [典型区间的极差](TRIANGLE-TYPICAL-EXTREMES.md)

**结论速读。** 在一个很长的样本段中任选一个整数 $n$，也可以先指定它所在的一个余数类。沿 $n$ 两侧走至多 $(\log X)^A$ 步，中心三角和相对于起点的全部变化，除以 $n$ 后，可同时用一个周期函数相对于起点的变化来近似。误差取整段最大值后，其类内平均仍趋于零。$A$ 可以是任意固定正常数。本文为纸面推导，依赖[共同目标公式](COMMON-GOLDBACH-TARGETS.md)，未作 Lean 核验。

**后续推导（2026-12-16）。** [增量过程篇第 2、4 节](GOLDBACH-INCREMENT-PROCESS.md)在全体起点平均时，把单步变化和无权真实分拆数都近似到任意固定对数负幂。若要用一份独立随机余数同时模拟整个窗口，另见[短段耦合](PRIME-HIT-COUPLING.md)与[长段上的恢复障碍](PRIME-RESIDUE-RECOVERY.md)。本文的周期函数直接用真实起点取值，故窗长限制不同。

## 1. 两种平均的区别

写 $z(a)=\Lambda(a)-1$、$T(n)=\sum_{a,b\ge1,\ a+b\le n}z(a)z(b)$，保留高次素数幂。取[傅里叶模型](PRIME-FOURIER-MODEL.md)的充分小常数 $\lambda>0$，令

$$
D=\lfloor e^{\lambda\sqrt{\log X}}\rfloor,\quad R=D^{1/1000},\quad
L=\log X,\quad L_2=\log L,\quad K=\lfloor L^A\rfloor .
$$

固定 $A>0$、$0<\theta\le1/2$、$0<a\le\lambda/4000$，令 $y=aL^\theta$，$Q=\prod_{p\le y}p$。若有[傅里叶模型第 2 节](PRIME-FOURIER-MODEL.md)中的例外特征，记其本原模数为 $s$、最大素因子为 $\ell$，令 $W=\prod_{p\le y,\ p\ne\ell}p$。若无则 $W=Q$。由素数定理，$W\le Q\le R$。使用[锯齿篇](SAWTOOTH-BLOCKS.md)的 $b_q$ 和 $g_q$，记

$$
\mathcal D_q(n)=\max_{|j|\le K}
\left|\frac{T(n+j)-T(n)}{n}-
          \big(b_q(n+j)-b_q(n)\big)\right|.
$$

设 $J\subseteq(X/2,X]$ 为任意实区间，长 $H\ge X/R$，平均只取整数。则

$$
\boxed{\begin{aligned}
&\max_{r\bmod W}\mathbb E_{J,r,W}\mathcal D_W(n)=o(1),\\
&\|\mathcal D_Q(n)\|_{L^{p_0}(J)}\ll_{p_0,A,\theta,a} y^{-1/4}
\qquad(1\le p_0<\infty\text{ 固定}).
\end{aligned}}
\tag{1}
$$

第一行对每个模 $W$ 的类取平均，包括非单位类。第二行在 $J$ 全体整数上取平均，可以直接保留全部小素数。两行都允许先对 $|j|\le K$ 取最大值，因而可以在看到 $n$ 后再挑位移。这里使用 Siegel 定理，起算点非有效。没有使用黎曼猜想或对关联猜想。

## 2. 先处理没有特征的局部乘积

令 $\mathfrak S(m)=\prod_p(1+(p\mathbf1_{p\mid m}-1)/(p-1)^2)$，奇数时为零。取充分大的固定 $B>A p_0+2$ 且 $B>1$，令 $Z=L^B$、$Q'=P(Z)=\prod_{p\le Z}p$。对 $m=n+j$、$|j|\le K$，记

$$
V_Z(m)=\sum_{\substack{p\mid m\\p>Z}}p^{-1}.
$$

由 $V_Z(m)\le \log(2X)/(Z\log Z)=o(1)$，大于 $Z$ 的因子取对数给出

$$
|\mathfrak S(m)-g_{Q'}(m)|
\ll_B L_2\big(V_Z(m)+1/Z\big).
\tag{2}
$$

这里 $g_{Q'}\le Q'/\varphi(Q')\ll_B L_2$，也有 $\mathfrak S(m)\ll L_2$。对固定 $j$ 和 $p>Z$，因 $p\nmid W$，在 $n\equiv r\bmod W$ 中再要求 $p\mid n+j$ 的比例为 $1/p+O(W/H)$。于是

$$
\mathbb E_{J,r,W}V_Z(n+j)\ll Z^{-1}+(W/H)\log(2X).
$$

按全部位移求和得到 $\sum_{|j|\le K}|\mathfrak S(n+j)-g_{Q'}(n+j)|$ 的一阶矩上界。该和逐点为 $O_B(KL_2)$，故 $p_0$ 阶矩至多

$$
O_{B,p_0}\left((KL_2)^{p_0}(Z^{-1}+(W/H)\log(2X))\right).
$$

需要时把 $B$ 再增大到 $A p_0+p_0+3$，使其 $p_0$ 次方根为 $o(y^{-1/4})$。撤掉余数限制也有同样估计。

现在可由[有限段锯齿估计第 4 节](SAWTOOTH-BLOCKS.md)将 $g_{Q'}$ 的有符号区间和换成 $g_Q$ 的区间和，最大误差的 $p_0$ 范数为 $O(y^{-1/4})$。这一步允许 $Q'$ 远大于 $X$。

## 3. 保留例外项时的两个估计

若无例外特征，本节误差均为零。若有，记 $\beta>1-c_2/\log D$ 为相应实零点。由 [Siegel 定理，Strömbergsson 讲义定理 16.2](https://www2.math.uu.se/~ast10761/analtalt08/www_notes.pdf#page=232)，对每个固定 $M>0$，沿出现该特征的尺度有

$$
s/L^M\longrightarrow\infty,\qquad \ell/L_2\longrightarrow\infty.
\tag{3}
$$

第一式由 $s^{-\varepsilon}\ll_\varepsilon 1-\beta\ll L^{-1/2}$ 取足够小的固定 $\varepsilon$ 得到。第二式用 $s\mid8\prod_{p\le\ell}p$ 和 $\log s\ll\ell$。本原模数的结构见[例外因子篇第 3 节](EXCEPTIONAL-CLASS-FACTOR.md)。

令 $P=\prod_{p\mid s,\ p>2}p\ge s/8$，对 $d\mid P$ 设

$$
F_d(m)=\prod_{p\mid d}\left(\frac1{p-2}+
 \left(1-\frac1{p-2}\right)\mathbf1_{p\mid m}\right).
$$

由[邻点篇式 (4) 及第 5 节](TRIANGLE-NEIGHBORS.md)，全长分拆的修正因子 $B_m$ 满足 $|B_m-1|\le 3F_P(m)$。对奇数约定 $B_m=1$。把 $F_d$ 按约数展开，非负系数总和是 1，在一段长为 $h$ 的连续整数上有

$$
\sum_m F_d(m)\le1+h\prod_{p\mid d}
   \left(\frac1{p-2}+\frac{1-1/(p-2)}p\right)
\ll 1+h d^{-3/4}.
\tag{4}
$$

乘积界来自每个因子为 $O(1/p)$。在完整周期上，均值直接是该乘积。

**给定 $r\bmod W$。** 只给定起点的这一余数。沿模 $[W,P]$ 的完整周期，先固定除 $\ell$ 外的分量。由于 $\ell\nmid W$，每个 $n+j$ 的 $\ell$ 分量平均贡献 $O(1/\ell)$。剩下的分量虽然可能被固定，按全部 $j$ 求和后仍受 (4) 控制。换到 $J$ 上，不完整周期在该类内最多有 $P$ 个位置。因此

$$
\begin{aligned}
\mathbb E_{J,r,W}\sum_{|j|\le K}F_P(n+j)
&\ll \ell^{-1}\big(1+K(P/\ell)^{-3/4}\big)+KPW/H\\
&\ll \ell^{-1}+K P^{-3/4}+KPW/H .
\end{aligned}
$$

由 (3) 及 $P\le D$，右端乘 $L_2$ 后为 $o(1)$。这控制了 $\mathfrak S(m)(B_m-1)$ 累积误差的一阶矩。若 $W\ne Q$，由[余数鞅篇式 (3)](RESIDUE-TAILS.md)还得 $\|b_Q-b_W\|_\infty\ll L_2/\ell=o(1)$。这里比较的是两个端点，不乘窗长。

**在全体整数中。** 单个 $F_P(n+j)$ 平均为 $O(P^{-3/4}+P/H)$。由于每项至多 1，有

$$
\mathbb E_J\left(\sum_{|j|\le K}\mathfrak S(n+j)|B_{n+j}-1|\right)^{p_0}
\ll_{p_0}(KL_2)^{p_0}\left(P^{-3/4}+P/H\right).
$$

由 (3)，此上界比任意固定负次幂的 $L$ 都小。故此处可保留 $Q$ 并得到每个固定阶矩的结论。对指定类，第一种估计中出现的 $1/\ell$ 不允许直接做同样推断。

## 4. 从增量还原路径

由[邻点篇式 (4)](TRIANGLE-NEIGHBORS.md)，在 $(X/2,X]$ 内除 $O(XD^{-1/3})$ 个整数外，

$$
\Delta T(m)=m\big(\mathfrak S(m)B_m-1\big)+O(XR^{-125}).
$$

无例外特征时仍取 $B_m=1$。若某个 $|j|\le K$ 使 $n+j$ 落在例外集或越出该范围，先把这个起点单列。在每个模 $W$ 的类内，这些起点所占比例至多

$$
O\left((KXD^{-1/3}+K) W/H\right).
$$

因逐点 $|\Delta T(m)|\ll X\log^2 X$，所以即使使用 $\mathcal D_q(n)\ll KL^2$，这些起点对任意固定阶矩的贡献仍小于 $L$ 的任意固定负次幂。对其余起点求和并除以 $n$，在主项中用 $n$ 替换 $m$ 最多花费 $O(K^2 L_2/X)$，公式余项最多花费 $O(KR^{-125})$。由第 2、3 节，剩余主项可换为 $g_q(m)-1$ 的有符号区间和，恰好是 $b_q(n+j)-b_q(n)$。正向从 $n+1$ 加到 $n+j$，负向从 $n+j+1$ 加到 $n$ 再取负，故 (1) 得证。

**可以复用的范围。** 式 (1) 能控制最大值、最小值、极差和局部均值在替换前后的误差。它也能控制依赖整段观测才选出的位移。$T(n)$ 的绝对大小在作差时消失，要谈原值的正负还需外加一个定位信息，见[长段正负大值](TRIANGLE-LONG-RUNS.md)。若只关心平移后的均方差或窗口内的分布，分别见[平移均方](TRIANGLE-SHIFT-VARIANCE.md)和[局部分布](TRIANGLE-LOCAL-LAW.md)。
