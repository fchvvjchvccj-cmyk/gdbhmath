# 一个完全乘法相位能分出多少信息

整理　**Le Cao**　·　[首页](../../README.md) · [总索引](../README.md) · [素数分拆、量子方法与筛法](../contents/research-quantum.md)

2026-12-16 · [本轮索引](README.md) · [筛权](FILTERS.md) · [真端点引理](PRIME-ENDPOINTS.md)

**结论等级 B，解析正下界属 D。** 先独立检查[重数篇](../assets/ROUGH-PARITY.md)的尺度，再做两档编码。一个三次单位根的实投影就能精确滤掉全部合数。它的实部估计仍含完整的分拆问题。可单独证明的解析估计见第 4 节，对应另一档相位中不可避免的误差。

## 1. 量词和基线

以下 $N$ 为充分大的偶数，$L=\log N$，$W=N/\varphi(N)$，$U=WN/L^2$。用补数标记行

$$
\mathcal R=\{q\in[N/2,N)\cap\mathbb N:N-q\in\mathbb P,\ P^-(q)\ge z=N^\alpha\}.
$$

$P^-$ 为最小素因子。写 $S=|\mathcal R|$，$C_j=\#\{q\in\mathcal R:\Omega(q)=j\}$，$G=C_1$。相等两端只计一次。$1/5\le\alpha\le1/4$ 时即便取左端也有 $z^5\ge N>q$，故 $\Omega\le4$。在右端 $C_4=0$。

对 $\alpha=1/4-\varepsilon$，$0<\varepsilon<1/20$，存在绝对常数 $c,C>0$ 使

$$
S\le CU,\qquad C_4\le CU(\varepsilon+1/L)^3,\qquad
 S\ge c\varepsilon U\quad(N\ge N_0(\varepsilon)).
 \tag{1}
$$

前两式的起点可一致。下筛起点允许依赖先固定的 $\varepsilon$。

**复核。** 对素因子均 $\ge z$、$d\le N^{1-\alpha}$ 的 $d$，写 $q=dr$。取 $J=\lfloor N^{1/40}\rfloor$，单列 $N-dr\le J$ 的至多 $J$ 行。在每个素数 $s\le J$ 上禁用 $r=0,Nd^{-1}\pmod s$，只在 $s\mid N$ 时合并，模 2 必合并。[有限上界筛](../assets/SIEVE-OVERLAP.md)给出

$$
F(d):=\#\{q\in\mathcal R:d\mid q\}\ll U/d+J^6+J\ll U/d.
 \tag{2}
$$

具体地，平方权展开的二次主项为 $\sum Y_r^2/g(r)$，$g(s)=\nu_s/(s-\nu_s)$，$\nu_s$ 为禁类数。取 $Y_r=\mu(r)g(r)/\sum_{d'\le J}^{\rm sf}g(d')$，平方自由反演给 $\lambda_1=1,\ |\lambda_d|\le d$。每对取整损失至多 $J^2$，总损失至多 $J^6$。分母至少为 $H_{\lfloor\sqrt J\rfloor}^2/W$，因为两份调和和中第二份避开 $s\mid N$ 的素因子仅损失至多因子 $W$，按乘积的根基分组后局部和 $(1-1/s)^{-\nu_s}-1\le g(s)$。这里 $H_m=\sum_{j\le m}1/j$。最后吸收误差用 $N/d\ge N^{1/5}$。取 $d=1$ 得上界。四因子行选三个因子相乘作 $d$，先保留 $d\le N^{1-\alpha}$，用 (2) 后再放宽。三个因子各在 $[N^\alpha,N^{1-3\alpha}]$，由 [Mertens 公式，定理 19](https://personal.science.psu.edu/rcv4/571s25/Class571-01.pdf#page=109)各自倒数和 $\le\log((1-3\alpha)/\alpha)+O(1/L)\ll\varepsilon+1/L$。重复和顺序只抬高上界。

下界取 $N/4<p\le N/2$，以 $q=N-p$ 为筛列，主质量 $V=\operatorname{Li}(N/2)-\operatorname{Li}(N/4)$。素数处局部密度为 $0$（整除 $N$）或 $1/(s-1)$（其余）。对 $d\le N^\vartheta$、$\vartheta=1/2-\varepsilon$，非互素模数因 $p>d$ 无贡献。其余模数由 [Bombieri–Vinogradov 定理 3](https://tigerweb.towson.edu/akumchev/distributionofprimesnotes.pdf#page=11)给任意固定对数幂节省的总绝对误差。密度乘积由 $1-1/(s-1)=(1-1/s)(1-1/(s-1)^2)$ 对 $s>2$ 比较，短段逆乘积至多 $(1+O(1/\log w))\log y/\log w$（$w\le s<y$），到 $z$ 的乘积一致 $\asymp W/L$。大于等于 $z$ 且整除 $N$ 的素数至多五个。[一维线性筛引理 2.5、式 (2.5)](https://www.cambridge.org/core/services/aop-cambridge-core/content/view/986429394BA969687D48224E177E2F1C/S0305004125000258a.pdf/weighted_sieves_with_switching.pdf#page=5)的参数 $s_0=2+\varepsilon/\alpha$，下筛函数 $2e^\gamma\log(s_0-1)/s_0\gg\varepsilon$，$\gamma$ 为欧拉常数。对固定 $\varepsilon$ 吸收余项。这也解释了为什么不能在这一步代入 $\varepsilon=0$。

## 2. 常相位的可辨性和等价强度

记 $A(u)=\sum_{\mathcal R}u^{\Omega(q)}$。四行使 $A(u)=\sum_{j=1}^4 C_j u^j$。三次单位根 $\omega=e^{2\pi i/3}$ 在 $j=1,4$ 处混叠，四次及更高阶的**整套**变换可逐项反演。对 $m\ge4$，

$$
C_j=m^{-1}\sum_{r=0}^{m-1}e^{-2\pi i rj/m}A(e^{2\pi i r/m}).
$$

只知 $S$ 和 Liouville 和 $A(-1)$，仅决定 $C_1+C_3$ 与 $C_2+C_4$。例如单个素数与单个三因子数就相撞。若再用[重数篇](../assets/ROUGH-PARITY.md)的全范围单项计数 $D$，才有 $2S+(S-A(-1))/2-D=3G-2C_4$。

直接展开可核对

$$
S+\Re A(i)+\Im A(i)=2(G+C_4),\qquad
 S+2\Re(\bar\omega A(\omega))=3(G+C_4).
$$

两条判据读到同一个数。设存在统一 $\delta>0$ 及一列固定的 $\varepsilon_j\downarrow0$，对每个 $j$ 及所有 $N\ge N_j$ 的偶数有 $\Re A(i)+\Im A(i)\ge-(1-\delta)S$。由 (1)，把 $N_0(\varepsilon)$ 增大至 $L\ge1/\varepsilon$ 后存在绝对 $K$ 使 $C_4/S\le K\varepsilon^2$。先固定 $j$ 使 $K\varepsilon_j^2\le\delta/4$，再取 $N\ge\max(N_j,N_0(\varepsilon_j))$，得到

$$
G\ge\delta S/4\ge c\delta\varepsilon_j U/4.
$$

反过来，若对所有充分大偶数 $G\ge c_* U$，由 $S\le CU$ 可取统一 $\delta=\min(1,2c_*/C)$。所以题述统一余量与 $\liminf_{2\mid N,\ N\to\infty}G/U>0$ 等价。若余量依赖 $\varepsilon$，只需某一个固定值满足 $\delta(\varepsilon)>2K\varepsilon^2$，单知每个余量为正不够。未证明这一余量。

## 3. 两档相位精确压缩到三种行值

取任意实数

$$
\sqrt{N/z}\ \le T<\sqrt{N/2},\qquad
 m_T(q)=\Omega(q)+\sum_{\ell>T}\nu_\ell(q),\qquad
 f_{\theta,T}(q)=\exp(i\theta m_T(q)).
 \tag{3}
$$

和只遍历素数，$\nu_\ell$ 计重数。给小素数相位 $e^{i\theta}$，给大素数其平方。固定 $N,T$ 后函数在全部正整数上完全乘法。$T$ 与未知行数无关。

| $\Omega(q)$ | 大于 $T$ 的因子数 | $m_T$ | 理由 |
| --- | --- | --- | --- |
| 1 | 1 | 2 | $q\ge N/2$ |
| 2 | 1 或 2 | 3 或 4 | 两个小因子的乘积 $\le T^2<N/2$ |
| 3 | 0 或 1 | 3 或 4 | 两个大因子和一个余因子给出 $>T^2z\ge N$ |
| 4 | 0 | 4 | 每个因子 $<N/z^3\le\sqrt{N/z}$ |

因此，连同所有素数幂，逐行有

$$
\boxed{\quad \mathbf1_{\mathbb P}(q)
 =\frac{1+2\Re\big(\omega f_{2\pi/3,T}(q)\big)}{3}
 =\frac{(m_T(q)-3)(m_T(q)-4)}2 .\quad}
 \tag{4}
$$

这比常三次相位少了 $C_4$ 误差，且不像完整四点变换那样要恢复四个行数。它需要新的**乘积相位**。多项式中若展开 $m_T^2$，联合模数仍可达 $q$。上端若放宽到 $\sqrt N$，两个小素数组成的半素数可被误判，故严格上端有实际作用。

**只测一个复数时的最优角。** 记 $D_T=\#\{m_T=4\}$，$Z_\theta=e^{-3i\theta}\sum_{\mathcal R} f_{\theta,T}(q)$。则

$$
Z_\theta=S-(1-\cos\theta)(G+D_T)+i\sin\theta(D_T-G).
$$

已知精确的 $S$，在允许三个行数任取非负实数的模型中，$0<\theta<\pi$ 时唯一的线性恢复式为

$$
G=\frac{S-\Re Z_\theta}{2(1-\cos\theta)}
   -\frac{\Im Z_\theta}{2\sin\theta}.
 \tag{5}
$$

若复测量有半径 $\eta$ 的圆盘误差，最坏线性误差恰为 $\eta/[2(1-\cos\theta)^2(1+\cos\theta)]^{1/2}$，取误差与系数向量平行即达到。最大化 $(1-x)^2(1+x)$ 得 $x=-1/3$，最小放大系数 $3\sqrt3/8$，三次根给 $2/3$。允许非线性估计时，在内部行数和足够小的误差下，取沿该方向相隔 $2\eta$ 的两组可行读数，中点也给相同下界。整数先验或各角的估计误差不同会改变此结论。

**更强的对偶结论，给出全部角度和全部合法切点也不能改善该常数。** 设已知 $S>0$，允许给许可整数任意非负实权。每个 $(\theta,T)$ 的读数误差分别满足模长 $\le\eta$，不要求误差独立或随机。对 $0<\eta\le S/4$，恢复素数总权的最小最坏绝对误差恰为 $3\sqrt3\,\eta/8$。

上界已经由 (5) 的一个角度给出。下界只需选三行，使它们在**每个**合法切点上始终分别属于 $m_T=2,3,4$。可取一个区间内的素数、三个 $(0.85,0.90)N^{1/3}$ 内素数的乘积、两个 $(0.82,0.86)\sqrt N$ 内素数的乘积。三因子的最大底数小于 $\sqrt{N/z}$，半素数的两个底数均大于 $\sqrt{N/2}$。这些行在一般域存在。对几乎所有偶数也可加上真端点要求，由[真端点引理式 (2)、(3)](PRIME-ENDPOINTS.md)对上述固定宽度的盒子及素数区间应用即可，重复底数无害。

以三行各 $S/3$ 为中心，分别加减

$$
t(1,-2/3,-1/3),\qquad t=3\sqrt3\,\eta/8 .
$$

两份输入均非负，总权相同。每份输入与中心的 $Z_\theta$ 偏差模平方除以 $t^2$，写 $x=\cos\theta$，正好为

$$
\frac49(1-x)^2+\frac{16}9(1-x^2)
 =\frac{64}{27}-\frac43(x+1/3)^2\le\frac{64}{27}.
$$

因此全部角度和切点同时报告中心值可与两份输入相容，而它们的素数总权相差 $2t$。这排除了非线性或自适应后处理的改进。若各角的误差有可利用的联合限制、另给别的算术统计或限定为完整单位权候选，结论不能直接套用。

## 4. 一条能独立估计的尾项，以及相位间的精确转移

取 $T=\sqrt N/2$，充分大时满足 (3)。$D_T$ 是两个因子都大的半素数、有一个大因子的三因子数、全部四因子数的和。第一类有较小因子在 $(T,\sqrt N]$，由 (2) 及 Mertens 公式至多 $O(U/L)$。第二类余下两因子 $a,b\ge z$ 满足 $ab<N/T=2\sqrt N$，各至多 $2\sqrt N/z$。用 (2) 对 $d=ab$ 求和，重复底数同样计入，得

$$
D_T\ll U\big((\varepsilon+1/L)^2+1/L\big).
 \tag{6}
$$

这个证明没有使用任何分拆下界。二次幂一般不能提高。对每个固定 $0<\varepsilon<1/20$，在 $N\in[X,2X]$ 中除 $O_{\varepsilon,R}(X/\log^R X)$ 个偶数外，$D_T\gg\varepsilon^2 U$。取 $a,b$ 分属两个不交指数段 $[1/4-3\varepsilon/4,1/4-5\varepsilon/8]$ 和 $[1/4-\varepsilon/2,1/4-3\varepsilon/8]$，即 $\log_N a,\log_N b$ 落在相应段。各用比值 $1.005$ 的格子，分别有 $\gg\varepsilon L$ 个整格。对起点 $A,B$ 选 $c\in[0.7N/(AB),0.705N/(AB)]$，则 $c>T$，整个乘积盒在 $(0.6N,0.8N)$。[真端点引理第 2 节](PRIME-ENDPOINTS.md)每盒给 $\gg U/L^2$ 行。三段分开且前两格唯一，不重计。

由 (5) 得

$$
-\Im Z_{\pi/2}=G-D_T,\qquad
 (S-\Re Z_\pi)/2=G+D_T .
$$

前者为无附加项的单侧下界，后者的正号不能单独判定存在。此处 $f_{\pi,T}$ 只对小素因子计奇偶。两角共用同一 $D_T$，相加误差完全抵消。对所有允许的 $T,T'$，还有

$$
Z_\theta(T)-Z_\theta(T')=(e^{i\theta}-1)(D_T-D_{T'}).
$$

所以只研究阈值差分，会把 $G$ 同时消掉。对 (6) 先固定 $\varepsilon$ 后取极限时相对误差为 $O(\varepsilon)$，比第 2 节 $C_4/S$ 的阶差。此处的收益在单侧性和可定位的因子区域。

**连续相位版本。** 取 $T_1<T_2$ 均在 (3) 中，令连续 $b(t)$ 在 $t\le\log_N T_1$ 上为 1，在 $t\ge\log_N T_2$ 上为 2，中间任取连续插值。素数处用 $e^{i\theta b(\log_N\ell)}$，再完全乘法延拓。与硬切点 $T_1$ 的总和之差至多 $2\sum_{T_1<\ell\le T_2}F(\ell)\ll U(\log(T_2/T_1)+1)/L$，由 (2) 与 Mertens 得。特别是固定比值过渡只损失 $O(U/L)$。这不是对硬切点总和的消去估计。

## 5. 欧拉积有效到哪里

令 $u=e^{i\theta}$，$\chi$ 为 Dirichlet 特征，$\Re s>1$。用欧拉积的绝对收敛对数定幂。常相位有

$$
\sum_n\frac{\chi(n)u^{\Omega(n)}}{n^s}
 =L(s,\chi)^u
 \exp\!\left(\sum_\ell\sum_{j\ge2}
 \frac{(u^j-u)\chi(\ell)^j}{j\ell^{js}}\right).
$$

指数余项在 $\Re s>1/2$ 绝对局部一致收敛，因 $|u^j-u|\le2$。取恒等特征即为 $\zeta$ 版本。两档函数带筛时，则为

$$
L(s,\chi)^{u^2} H_{u^2}(s,\chi)
 \prod_{\ell<z}(1-u^2\chi(\ell)\ell^{-s})
 \prod_{z\le\ell\le T}
 \frac{1-u^2\chi(\ell)\ell^{-s}}{1-u\chi(\ell)\ell^{-s}},
$$

其中 $H$ 为上式指数余项。任意连续权在有限过渡段再次改有限个局部因子即可。这些有限积的规模随 $N$ 变，$\Re s>1/2$ 中也不能跨零点任意延拓非整数幂。若相位不在大素数处稳定，一次项 $\sum_\ell(f(\ell)-v)\chi(\ell)\ell^{-s}$ 还需独立控制，不能照抄同一个 $H_v$。

反射约束要求把系数与 $\mathbf1_{\mathbb P}(N-q)$ 相乘。上述一变量分解没有给出这种相关的节省。尤其 [Hughes 预印本定理 3](https://arxiv.org/pdf/2612.15815#page=2)陈述固定 $a\ge1,\nu\ne0$ 的 $ap+\nu$，误差 $O_{\eta,a,\nu}(x(\log x)^{-1/2+\eta})$。这里斜率为负，截距随 $N$ 变，即使形式推广，取 $N$ 沿二次幂时，所需对数加权主尺度 $U L\asymp N/L$ 仍小于这个误差。其定理 7 在稀疏度参数为 0 的形式下也只给 $x(\log x)^{-1+\eta}$。本文不调用这份预印本的证明。

**更强的一致性为何有危险。** 任给 $[N/2,N)$ 上的复误差列 $b(q)$。在所有单位模完全乘法函数中

$$
\sup_f\left|\sum_q b(q)f(q)\right|\ \ge\sum_{q\ {\rm prime}}|b(q)|.
$$

先固定所有小于 $N/2$ 的素数相位。合数项已完全确定，剩下的素数相位逐一与该合数和同向即可。即使限制为三次根，也能投影到至少右边一半。取 $b(q)=\mathbf1_{P^-(q)\ge z}((\log(N-q))\mathbf1_{\mathbb P}(N-q)-1)$。由 (2) 与素数定理，区间内 $\asymp N/L$ 个素数中至多 $O(U)=o(N/L)$ 个命中反射，故上确界 $\gg N/L$。对任意素数相位一致的 $o(N/L)$ 比较在这个基准下已被排除。这不排除固定两档编码。

## 6. 可继续的窄问题

[真端点篇](PRIME-ENDPOINTS.md)给出了几乎处处的分配。固定 $0<\varepsilon<1/20$ 和 $T=\sqrt N/2$。一个待证的逐点目标是

$$
\liminf_{\substack{N\to\infty\\2\mid N}}\frac{D_T}{\varepsilon^2 U}>0 .
$$

等价地，存在 $c_\varepsilon>0$，使每个充分大的偶数都满足 $D_T\ge c_\varepsilon\varepsilon^2 U$。只用第 4 节的三因子盒证明此界就足够。仅否定全序列上的 $D_T=o(\varepsilon^2 U)$ 只保证上极限为正，仍可能有比值趋零的偶数子列。

这个目标单独不推出 $G>0$。若还能独立证明对所有充分大的偶数有 $-\Im Z_{\pi/2}\ge-o_\varepsilon(U)$，由第 4 节的恒等式就有

$$
G=D_T-\Im Z_{\pi/2}\ge \tfrac12 c_\varepsilon\varepsilon^2 U
$$

对充分大的偶数成立。这里先固定 $\varepsilon$，再令误差不超过 $\tfrac12 c_\varepsilon\varepsilon^2 U$。两条逐点估计均未在本文证明，尤其相位估计直接涉及 $G-D_T$。
