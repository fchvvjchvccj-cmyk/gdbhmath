# 奇数项的全覆盖阈值与两种有理逼近

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-c)　·　[曲线等和、局部幂和与多线性映射](../contents/2027-01-01.md#area-2)

2027-01-01 · [基本设定及式 (1)–(8)](CURVE-ODD.md) · [例外量](CURVE-ODD-FREQUENCY.md) · [二阶临界值](CURVE-CRITICAL.md)

## 1　定理

沿用[基本设定](CURVE-ODD.md)的符号及变量数条件。固定无理 $\theta>17/8$，$s=2l+1$。研究

$$
Y=c\sqrt X+(C+A\rho(L))L,\qquad
 L=X^{1/4},\qquad \rho(L)=L^{-\beta}(\log L)^\zeta,
 \qquad 0<\beta\le1/4,\quad \zeta\in\mathbb R .
$$

只在 $L$ 大时用此式。此时 $\rho/\epsilon\to\infty$ 且 $L^{-d}=o(\rho^2)$。记

$$
u_q=\lceil q\lambda\rceil/q-\lambda,\qquad
 v_q=\lambda-\lfloor q\lambda\rfloor/q,\qquad
 \Omega_+=\limsup_{q\to\infty}\frac{1}{q\rho(1/u_q)^2},\qquad
 \Omega_-=\limsup_{q\to\infty}\frac{1}{q\rho(1/v_q)} .
$$

这两个量可以为 $0$ 或 $+\infty$。第二个式子中 $\rho$ 只有一次方。用基本设定的常数

$$
\chi=2b a_0 Z_0,\qquad D_0=\frac{4l-1}{3l},\qquad
 K_{\rm osc}=b\,\frac{(6l^2)^2}{4(4l^2+2l)}D_0^2
$$

定义

$$
\boxed{\quad A_*=\max\left\{
 \sqrt{\frac{2\chi^{2\beta}\Omega_+}{K_{\rm osc}}},
 \quad \frac{\beta^\beta(1-\beta)^{1-\beta}\chi^{\beta-1}}{lD_0}
       \,\Omega_-
 \right\}.\quad}                                                       \tag{1}
$$

**全覆盖定理。** 若 $A>A_*$，则每个充分大的实目标 $R$ 都有解。若 $A<A_*$，则有无穷多个无解的正整数 $R$。这里不判定有限常数恰取等号的情形。

例如对二次无理数，取 $\beta=1/4,\zeta=0$，$\Omega_-=0$，$\Omega_+$ 是从上方逼近的 $\liminf q^2 u_q$ 的负二分之一次幂，严格正且有限。第三项的尺度为 $X^{3/16}$。对几乎所有指数，$X^{3/16}$ 乘任意正常数仍不够，需按第 5 节检查对数幂。原题见 [Bhargava 第 2–3 页](https://arxiv.org/pdf/2608.18350#page=3)。式 (1) 用到移动斜率和两支端点的共同空隙，下面给出推导。

## 2　小平方和分支

先设 $\Omega_+,\Omega_-<\infty$。对 $L,T\to\infty$ 有初等比较

$$
\frac{\rho(T)}{\rho(L)}\ll_{\eta}
     \max((L/T)^{\beta+\eta},(L/T)^{\beta-\eta})                         \tag{2}
$$

对任意固定 $0<\eta<\beta$ 成立。可对 $\log\rho$ 关于 $\log L$ 求导后积分。若 $L/T\to z\in(0,\infty)$，则此比趋于 $z^\beta$。

任取 $N/(L\rho)\to\infty$，前 $N$ 个 $\lambda$ 的整数倍在圆周上的最大空隙为 $o(\rho)$。事实上由抽屉原理可取既约 $p/q$，$q\le N$，$|q\lambda-p|\le1/N$，故 $q\to\infty$。写 $F=1/(q\rho)$、$z=L|\lambda-p/q|$，有 $z=o(F)$。若从下逼近，利用 $\Omega_-$ 和 (2) 得

$$
F\ll\max(z^{\beta+\eta},z^{\beta-\eta}),
$$

若从上逼近，利用 $\Omega_+$ 得 $F\ll\rho\max(z^{2\beta+2\eta},z^{2\beta-2\eta})$。取 $2\beta+2\eta<1$，两种情况都迫使 $F\to0$。前 $q$ 项距步长 $1/q$ 的格点至多 $1/N$，结论即得，对任意平移的连续 $N$ 项也成立。

若[基本设定 (1)](CURVE-ODD.md)的序列上 $\xi\ge c_1\rho$，其中 $c_1>0$，取 $W=\xi$。选择 $N=L\rho f(L)$，其中 $f\to\infty$ 足够慢使 $f|t|+f^2\rho\to0$。在 $X$ 附近选合奇偶的 $n_0$，使 $G+\lambda(n_0-X)$ 距 $2\mathbb Z$ 为 $o(\rho)$，$z=(n_0-X)/L=O(f\rho)$。于是 $U+V=2c\xi-a_0z^2\sim 2c\xi$，可取 $U-V=o(\rho)$ 精确调掉剩余相位。两组平方和都趋于零但平方根远大于 $\epsilon$。由[基本设定第 3.1 节](CURVE-ODD.md)最终有解。因此无解序列只需考虑 $\xi_+=o(\rho)$。

## 3　充分性

若 $A>A_*$ 仍有无解序列，取

$$
\delta=\rho+t_++(-\xi)_+,\quad P=(A\rho+ct/2)/\delta,\quad
 v=t/\delta,\quad x=\xi/\delta .
$$

按基本设定及第 2 节，取极限后 $v\ge0,\ x\le0$。设 $\rho/\delta\to r_0\in[0,1]$，则 $r_0+v-x=1$，

$$
P-Cx/2=A r_0+cv/2-Cx/2>0 .
$$

取 $W=1+\xi$，用[基本设定 (4)–(8)](CURVE-ODD.md)。对 $\Lambda=\lambda+\chi/L$ 用抽屉原理，取 $N=\lfloor L^{5/8}\rfloor$，得既约 $p/q$，$q\le N,\ q|\Lambda-p/q|\le1/N$。此时 $1/N=o(\rho^2)$ 且 $N=o(L\rho)$，故满足该篇 (6)。$q\to\infty$，$p$ 是离 $q\lambda$ 最近的整数，因为 $q\chi/L+1/N\to0$。再取子列，令 $z=L|\lambda-p/q|$ 有扩展实数极限。

**从上逼近。** $H_q=\chi-z$。若 $H_q/\delta$ 有有限极限，则 $z\to\chi$，由 (2)

$$
\limsup\frac2{q\delta^2}\le 2\chi^{2\beta}\Omega_+ r_0^2
       <K_{\rm osc}(P-Cx/2)^2 .
$$

$r_0=0$ 时最后一项仍为正。由最小振幅公式及严格覆盖可解。若 $|H_q|/\delta\to\infty$，则

$$
\frac{1}{q\delta |H_q|}
 \ll \frac{\rho^2}{\delta}\,
       \frac{\max(z^{2\beta+2\eta},z^{2\beta-2\eta})}{|\chi-z|}\longrightarrow 0 .
$$

这是因为在 $z\to\chi$ 时 $|\chi-z|/\delta\to\infty$，两端用 $0<2\beta-2\eta<2\beta+2\eta<1$。由基本设定式 (7) 可解。

**从下逼近。** $H_q=\chi+z$。由 (2) 对 $z\to0,\infty$ 的控制及其余紧区间上的极限，

$$
\limsup\frac2{q\delta |H_q|}
 \le 2 r_0\Omega_- \max_{z>0}\frac{z^\beta}{\chi+z}
 < 2lD_0(P-Cx/2) .
$$

其中最大值在 $z=\beta\chi/(1-\beta)$ 取得，正是 (1) 的第二条。仍由基本设定式 (7) 可解。矛盾证明充分性。

## 4　构造同时漏掉两支的整数目标

设 $A<A_*$。若 $A<0$，选很小的 $v>0,\ x<0$ 使 $A+cv/2-Cx/2<0$。以下用 $t/\rho\to v,\ \xi/\rho\to x$。凸性排除和 $M$，$W=\xi$ 为负且远离 $O(1/L)$，$W=1+\xi$ 则在[基本设定 (4)](CURVE-ODD.md)中 $H_1<0$。第 4.3 节给出整数取点。下设 $A\ge0$。若 $A=0<A_*$ 可先把 $A$ 略增到严格介于两者之间，再用单调性。因此只需考虑 $0<A<A_*$。

取 $\delta=\rho$，仍取 $v>0,x<0$，这次足够靠近零，使 $P=A+cv/2$，$P-Cx/2$ 只比 $A$ 略大。仍只需排除 $W=1+\xi$ 的正、负两支。式 (5) 中先把 $y,u$ 按闭域连续变化，把 $2pn/q$ 放宽为 $(2/q)\mathbb Z$，得到的两段分别是某个实区间和它的相反数，再同时平移 $-P_q$。这个放宽即使 $p,q$ 不互素也有效。为制造缺口，先安排两段的中点模 $2/q$ 重合，最后再调 $P_q$。若每段长度都是 $o(1/q)$，则连对齐都不需要。

### 4.1　从上方逼近产生的漏点

若 $A$ 小于 (1) 的第一项，取实现 $\Omega_+$ 的子列，$p=\lceil q\lambda\rceil$。先按基本设定式 (8) 选使振幅最小的 $w$。取实数 $L_0$ 使

$$
\chi-L_0 u_q=w\rho(L_0).
$$

两侧在 $L_0\sim\chi/u_q$ 处有交点，由连续性或在此值两侧作相对 $O(\rho)$ 的改动即可。于是

$$
\frac{2}{q\rho(L_0)^2}\longrightarrow 2\chi^{2\beta}\Omega_+
                >K_{\rm osc}(P-Cx/2)^2 .
$$

故两段各比周期短固定比例。若右侧对应的 $\Omega_+$ 为无穷，则两段相对周期趋零。有限正数时 $q\rho^2$ 有正有限极限，故 $q\rho\to\infty$。改变 $x$ 一个 $O(1/(q\rho))=o(1)$ 的量，可以使两段中点相合至 $o(1/q)$。理由是 $V_q$ 中 $2bcW=2bc(1+\rho x)$ 的改变量走过一个周期，而括号的中点乘 $\rho^2$ 只改变 $o(1/q)$，这是闭区间端点的连续性。于是模 $2/q$ 至少留下长度为常数倍 $1/q$ 的共同空隙。

### 4.2　从下方逼近产生的漏点

若 $A$ 小于 (1) 的第二项，取实现 $\Omega_-$ 的子列，$p=\lfloor q\lambda\rfloor$，$z_*=\beta\chi/(1-\beta)$，$L_0=z_*/v_q$。这时 $H_q\to\chi+z_*$，两段各自长度除以 $\rho$ 趋于 $2lD_0(P-Cx/2)(\chi+z_*)$，小于周期除以 $\rho$ 的极限 $2 z_*^\beta\Omega_-$。仍可假定后者正且有限，否则直接有共同空隙。

此时通过改变 $L_0 v_q$ 一个 $O(1/q)$ 的量对齐两段。确实，$V_q$ 的 $-H_q Z_0$ 有非零斜率 $-Z_0$，走过一个周期所需的量为 $O(1/q)$。$t=\rho v,\xi=\rho x$ 的指定位移仅为 $O(\rho/q)$，区间中点的其他改动是 $o(1/q)$。变化后 $L_0 v_q\to z_*$ 不变。

### 4.3　整数取点与误差

对选定的 $L_0$ 取 $M$ 为最接近 $s L_0^4$ 的整数。$L_M=(M/s)^{1/4}=L_0+O(L_0^{-3})$。在 $t=O(\rho)$ 的段内，$L-L_M=O(\rho L^{-4})$。上述两种构造中 $L_0|\lambda-p/q|=O(1)$，故 $H_q$ 的变化为 $O(L^{-4})$，远小于 $\rho^2$。实际 $\rho$ 的相对变化也为 $O(L^{-4})$。

在 $t=\rho(L_M)v$ 附近，$dT/dt=-(lc+o(1))L$、$dG/dt=-(1/\alpha+o(1))L^3$，见[二阶定理第 6 节](CURVE-CRITICAL.md)。故可将 $t$ 改动 $O(1/L)$，使 $T$ 的有符号小数部分达到预定 $\rho(L_M)x$，包括第 4.1 节的微调。继续改变 $t$ 一个 $O(L^{-3})$ 的量时，$K$ 不动，$P_q$ 能走遍长度 2 的区间，而 $T$ 只变 $O(L^{-2})$，$V_q$ 只变 $o(\rho^2)$。区间形状中 $v,x$ 都只改变 $o(1)$，故在相应尺度上原先的严格空隙保持。于是可使 $P_q$ 落在共同空隙中部。

最后把 $R$ 取到最近整数。$P_q$ 的改变为 $O(X^{2-\theta})=o(\rho^2)$，$T$ 的改变更小。两种构造的 $1/q$ 分别至少为常数倍的 $\rho^2,\rho$。基本设定 (3) 的允许误差也是 $o(\rho^2)$，因此不可能有解。形式上若有解子列，按 (4) 取极限，真实区间与所用连续闭段至多相差 $o(\rho^2)$ 或 $o(\rho)$，分别与共同空隙矛盾。$A<0$ 时只用第一相位取点即可。

## 5　几乎处处的对数分界

取 $\beta=1/4$。对每个固定奇数 $s$，对几乎所有 $\theta>17/8$ 且满足项数条件者，有

$$
\Omega_-=0,\qquad
  \Omega_+=
  \begin{cases}
    0 & \zeta>1/4,\\
    +\infty & \zeta\le1/4 .
  \end{cases}                                                         \tag{3}
$$

由 (1) 知 $\zeta>1/4$ 时任意正系数保证最终全覆盖。$\zeta\le1/4$ 时任意固定系数都有无穷多无解整数。$\log L$ 换为 $\log X$ 只改变常数。这里的“几乎所有”没有给任何指定指数断言其连分数一定出现相应大项。

**证明。** $\theta\mapsto\lambda=(\theta-2)/(l(\theta-1))$ 光滑且导数非零，只需对几乎所有 $\lambda\in(0,1)$ 证明。对任意固定 $u>1$，按分母求总长度，得到几乎处处最终

$$
\min(u_q,v_q)\ge 1/(q^2(\log q)^u).
$$

这给出 $\Omega_-=0$ 和 $\zeta>1/4$ 时的结论。再证明在 $\zeta=1/4$ 时上方子列无界。

把 $\lambda$ 写成普通连分数 $[0;a_1,a_2,\ldots]$。固定前 $n$ 位，在相应区间上用尾数 $t=[0;a_{n+1},\ldots]\in(0,1)$ 作变量。由

$$
\lambda=\frac{p_n+p_{n-1}t}{q_n+q_{n-1}t},\qquad
 p_n q_{n-1}-p_{n-1}q_n=(-1)^{n-1},
$$

条件密度正比于 $(q_n+q_{n-1}t)^{-2}$，最大最小比至多 4。两式由连分数一步递推即得。因此给定任何过去，下一位至少为 $j$ 的条件概率介于 $1/(4j)$ 与 $4/j$。对每个整数 $D>0$，在奇数 $n$ 上，事件 $a_{n+1}\ge D n$ 无穷次发生，因为从任一位置开始接连失败的概率被乘积 $\prod_{n\ {\rm 奇}}(1-1/(4Dn))=0$ 控制。无需假设各位独立。

又由条件尾界，$\mathbb E((1+a_{n+1})^{1/2}\mid a_1,\ldots,a_n)$ 一致有界。利用 $q_n\le\prod_{i\le n}(1+a_i)$，反复条件期望得 $\mathbb E q_n^{1/2}\le C_1^n$，由 Markov 不等式求和，几乎处处 $\log q_n=O(n)$。奇数 $n$ 的收敛分数在上方且 $q_n^2 u_{q_n}\le1/a_{n+1}$。对上面的子列

$$
\frac{1}{q_n\rho(1/u_{q_n})^2}
   =\frac{1}{q_n\sqrt{u_{q_n}}\sqrt{\log(1/u_{q_n})}}
   \gg \sqrt D .
$$

最后用了可求和的下界给出的 $\log(1/u_{q_n})\le 3\log q_n$。令 $D$ 遍历正整数即可，在小于临界的对数幂时更强。对可数个有理 $u>1$ 同时取满测集可使结论对所有 $\zeta$ 成立。

## 6　一个可精确核对的族

取整数 $N>l$，

$$
\lambda=\frac{\sqrt{N^2+4}-N}{2},\qquad
 \theta=1+\frac1{1-l\lambda}.
$$

挑选使 $\theta>17/8$ 且符合项数条件的参数。整数 $p^2+Npq-q^2$ 非零，故逼近 $\lambda$ 时 $q^2|p/q-\lambda|$ 的下极限至少为 $1/\sqrt{N^2+4}$。连分数所有正位都是 $N$，由递推 $p^2+Npq-q^2$ 在相邻收敛分数上交替等于 $\pm1$，两侧均取到该极限。因此在 $\beta=1/4,\zeta=0$，

$$
\Omega_+=(N^2+4)^{1/4},\qquad \Omega_-=0.
$$

更一般的实二次无理数也由其最小多项式给出 $q^2|p/q-\lambda|$ 的正下界，上方收敛分数给出有限上界。

以 $l=21,N=150$ 为例，$s=43$，$\theta\simeq2.1627822855270593$，位于 $17/8$ 与 $13/6$ 之间。式 (1) 得 $A_*\simeq0.277908582403306$，修正项为 $A X^{3/16}$。与此同时，[频率定理](CURVE-ODD-FREQUENCY.md)给出 $X^{1/6}$ 修正下的例外量主项。两种陈述可以在同一个确定的无理指数上比较。数值的有理包围与恒等式复核另有程序核验。
