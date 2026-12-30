# 真素数的参考波、带符号反射和双谱估计

整理　**Le Cao**　·　[首页](../../README.md) · [总索引](../README.md) · [衍射、频谱与临界距离](../contents/research-diffraction.md)

[索引](README.md) · [文献定位](SOURCES.md) · [只恢复目标](SQUARED-PHASE.md)

2026-12-16。第 1 至 5 节是用经典 A 类定理得到的 B 类纸面推导。第 6 节列出尚缺的单侧估计。取 $N$ 为偶数，$L=\log N$，$n=1,\ldots,N-1$，区间外补零。优先用 $f(n)=\mathbf1_{\mathbb P}(n)\log n$，因此 $(f*f)(N)>0$ 就是目标。全文 $*$ 为加法卷积。令

$$
R_q(n)=\frac{\mu(q)}{\varphi(q)}c_q(n),\quad
 c_q(n)=\sum_{a\bmod q}^{*}e(an/q),\qquad
 G_\lambda=\sum_{q\le Q}\lambda_q R_q,\quad |\lambda_q|\le1 .
$$

星号表示既约类，$c_1=1$。所有参考波都作相同截断。记 $G_Q$ 为所有系数取 1 时的和，即 [Vaughan 的近似函数，见 Fiorilli 第 2 页](https://arxiv.org/pdf/1508.07309#page=2)。置 $E_Q=f-G_Q$，$\langle u,v\rangle_N=\sum_{n=1}^{N-1}u(n)v(N-n)$。无复共轭。实权时这就是两个加法傅里叶和乘积在 $N$ 的投影。它可由参考干涉读出，也可从同余类独立估计。下文平移 $R_q$ 时，先平移周期函数，再按固定区间截断。

## 1. 逐个偶数的混合项定理

**定理 1。** 任给 $A>0$，存在 $B=B(A)>0$。对全部充分大的 $N$ 和 $1\le Q\le\sqrt N/L^B$，同时对任意两表 $|\lambda_q|,|\kappa_q|\le1$ 有

$$
\begin{aligned}
 \langle f,G_\lambda\rangle_N
 &=N\sum_{q\le Q}\lambda_q s_q(N)+O_A(N/L^A),\\
 \langle G_\kappa,G_\lambda\rangle_N
 &=N\sum_{q\le Q}\kappa_q\lambda_q s_q(N)+O(Q^2 L^4),\\
 s_q(N)&=\frac{\mu(q)^2 c_q(N)}{\varphi(q)^2}.
\end{aligned} \tag{1}
$$

把反射改成普通同位置乘积时，两式把 $c_q(N)$ 改为 $c_q(0)=\varphi(q)$。例如 $Q=\lfloor N^{2/5}\rfloor$ 时对每个固定 $A$ 都成立。常数无需知道该偶数的分拆数。第一式用经典 [Bombieri–Vinogradov 定理，Tao 讲义定理 17](https://terrytao.wordpress.com/2015/01/10/254a-notes-3-the-large-sieve-and-the-bombieri-vinogradov-theorem/)，阈值未有效化。

**证明第一式。** 把 $c_q(n)$ 改写为 $\sum_{d\mid q,\ d\mid n}d\mu(q/d)$。这是在既约类上作 Möbius 反演。因此 $G_\lambda(n)=\sum_{d\le Q,d\mid n} a_d$，且

$$
a_d=\frac{\mu(d)d}{\varphi(d)}
 \sum_{\substack{j\le Q/d\\(j,d)=1}}\frac{\mu^2(j)\lambda_{dj}}{\varphi(j)},\qquad
 |a_d|\ll L^2 .
$$

用 $\sum_{j\le Q}\mu^2(j)/\varphi(j)\le\prod_{p\le Q}(1-1/p)^{-1}\ll\log(2Q)$ 及同一乘积界即可。对 $(d,N)=1$，把 $\sum_{n\equiv N\bmod d} f(n)$ 换为 $N/\varphi(d)$。合计绝对误差由上述定理取保存 $A+3$ 个对数得到，乘 $O(L^2)$ 仍够。讲义若以互素类的实际平均为中心，换为 $N/\varphi(d)$ 只需素数定理的任意对数节省、剔除 $p\mid d$ 的幂及 $\sum_{d\le Q}1/\varphi(d)\ll\log(2Q)$。最后一界由 $d/\varphi(d)=\sum_{j\mid d}\mu^2(j)/\varphi(j)$ 求和。

从 $\Lambda$ 去掉高次幂，按每模数 $O(\sqrt N L^2)$ 粗计即可，只需增大 $B$。端点 $N$ 至多另付每模数 $L$。非互素类中若 $n$ 为素数则 $n\mid d$，每模数至多 $O(L)$，主项取零。最后按 $q$ 重组，每个平方自由 $q$ 的主项系数为

$$
\frac{\mu(q)}{\varphi(q)}
 \sum_{\substack{d\mid q\\(d,N)=1}}\frac{d\,\mu(q/d)}{\varphi(d)}
 =\frac{\mu(q)^2c_q(N)}{\varphi(q)^2}.
$$

逐素数看，$p\mid N$ 给 $1/(p-1)$，$p\nmid N$ 给 $-1/(p-1)^2$。

**证明第二式。** 展开两端的约数系数。$d\mid n,e\mid N-n$ 在 $(d,e)\mid N$ 时给 $N/[d,e]+O(1)$ 个解，否则无解。总取整误差 $O(Q^2L^4)$。主密度可逐对原分母 $q,r$ 在完整周期 $[q,r]$ 上求均值。两既约频率须相同，故 $q=r$，留下 $c_q(N)$。两个方向都无截断大公倍数的费用，只用它定义单对密度。同位置版本改为相反频率，或把反射中心形式上换为 0 并用 $R_q(-n)=R_q(n)$，所求和区间仍是 $1,\ldots,N-1$。

## 2. 可独立证明的大段相位抵消

三条后果值得区分。

**任意选符号的正交误差。** 在 (1) 范围选 $B$ 使取整误差也被吸收。对每个目标分别选系数符号，得

$$
\boxed{\sum_{q\le Q}|\langle E_Q,R_q\rangle_N|\ll_A N/L^A.} \tag{2}
$$

同位置版本同样成立。这里先证明了同一绝对误差预算下的任意系数界，绝非对 $Q$ 个单项分别用大 $O$ 再漏乘 $Q$。参考序列只依赖小模数，没有隐藏第二个素性条件。

**分母带。** 对 $Y\ge1$ 及任意 $\epsilon>0$，

$$
\sum_{q>Y}|s_q(N)|\le
 Y^{-1/2}\prod_{p\mid N}(1+\sqrt p/(p-1))
 \prod_{p\nmid N}(1+\sqrt p/(p-1)^2)
 \ll_\epsilon Y^{-1/2} N^\epsilon . \tag{3}
$$

第二积一致收敛，第一积在大素数处逐项 $\le p^\epsilon$，有限个小素数付常数。于是当 $Y=N^\sigma,\ Q=N^\theta,\ 0<\sigma<\theta<1/2$ 固定时，对**任意**实系数 $|\lambda|\le1$、支撑在 $Y<q\le Q$，

$$
|\langle f,G_\lambda\rangle_N|+|\langle G_\lambda,G_\lambda\rangle_N|
 \ll_{A,\sigma,\theta}N/L^A . \tag{4}
$$

而对带内全部取 $\pm1$ 的权，同位置能量为

$$
\|G_\lambda\|_2^2=N\big((\theta-\sigma)L+O(1)\big)+O(Q^2L^4).
$$

这里 $\sum_{q\le x}\mu^2(q)/\varphi(q)=\log x+O(1)$ 可直接验证。其 Dirichlet 级数除以 $\zeta(s+1)$ 后局部因子为 $1+(p^{-s}-p^{-2s})/(p(p-1))$，在 $\Re s>-1/2$ 绝对收敛且 $s=0$ 值为 1。将系数与 $1/n$ 作狄利克雷卷积并用调和和即得。故该带的反射和很小，虽有 $N\log N$ 级能量。这个结论保留相位且逐目标有效。

**正主项。** 绝对收敛积给

$$
\mathfrak S(N)=\sum_{q\ge1}s_q(N)
 =2C_2\prod_{p\mid N,\ p>2}\frac{p-1}{p-2}\ge2C_2>0,
 \qquad C_2=\prod_{p>2}(1-(p-1)^{-2}).
$$

固定 $0<\theta<1/2$，$Q=N^\theta$ 向下取整。展开 $f=G_Q+E_Q$，由 (1)–(3) 及无反射版本得到

$$
\boxed{\ (f*f)(N)=N\mathfrak S(N)+\langle E_Q,E_Q\rangle_N+O_{A,\theta}(N/L^A),\quad
 \|E_Q\|_2^2=(1-\theta)N L+O_\theta(N).\ } \tag{5}
$$

第二式用素数定理分部求和 $\sum f^2=N\log N+O(N)$。例如选择 $\theta=2/5$，已剥离约四成原能量，其余能量仍大主项约一个对数（当奇异级数有界时）。改动固定正幂截断只能改变反射余项 $O_A(N/L^A)$，尽管同位置能量改变主阶。下面允许同时调节全部系数。

### 2.1 两侧参考波都开放时的最佳逼近

**定理 2。** $J_N g(n)=g(N-n)$，$V_Q$ 为全部 $R_q,J_NR_q$（$q\le Q$）的实线性张成，$(\ ,\ )$ 为不反射的普通内积。对每个 $A>0$，将定理 1 的 $B(A)$ 取得充分大，则同时对每个 $H\in V_Q$，

$$
\boxed{|(E_Q,H)|\ll_A \sqrt N\,L^{-A}\|H\|_2.} \tag{8}
$$

这次**不限制系数大小**，允许看到 $f$ 后最优选择。$J_NV_Q=V_Q$，故反射混合项也满足 (8)。特别地，对每个固定 $0<\theta<1/2$，$Q=\lfloor N^\theta\rfloor$，

$$
\inf_{H\in V_Q}\|f-H\|_2^2
 =\|f-G_Q\|_2^2+O_{A,\theta}(N/L^A)
 =(1-\theta)N\log N+O_\theta(N). \tag{9}
$$

进而对 $Q=\lfloor\sqrt N/L^B\rfloor$、足够大的固定 $B$，最优残余能量为 $(1/2+o(1))N\log N$。这是对双侧 Ramanujan 参考空间的限制。若给每个分子独立权，空间会扩大。

**证明第一步，短区间和周期内积的比较。** 记 $(\ ,\ )_0$ 为完整共同周期的平均内积。只保留平方自由 $q$，令 $u_q=\sqrt{\varphi(q)}R_q$。各 $q$ 的既约频率不相交。对同一个 $q$，$u_q,J_Nu_q$ 的周期 Gram 矩阵对角为 1，非对角为

$$
\rho_q=c_q(N)/\varphi(q)=\prod_{p\mid q,\ p\nmid N}(-1/(p-1)).
$$

若 $q\mid N$，两者相同，只留其一。否则因 $N$ 偶，$|\rho_q|\le1/2$。故任何 $H$ 在这组删重向量下的系数二范数至多 $\sqrt2\,\|H\|_0$。这一步避免了相同参考波以巨大反号系数抵消的歧义。

所有分母 $\le Q$ 的既约频率两两圆距离至少 $Q^{-2}$。以这些频率为列，在 $1\le n<N$ 上求未归一 Gram 矩阵，减去 $NI$ 后每行绝对值和为 $O(Q^2\log(2Q))$。对角差 1，其余项用几何和 $\ll1/\|\alpha-\beta\|_{\mathbb R/\mathbb Z}$，按顺、逆两向排序求调和和。矩阵为 Hermitian，故对这张完整频率表张成的任意实列有

$$
|(U,V)-N(U,V)_0|\ll Q^2\log(2Q)\|U\|_0\|V\|_0 .
$$

尤其 $\|H\|_2\asymp\sqrt N\|H\|_0$。这里只逐对算平均，不需形成所有分母的实际公倍数长表。

**第二步，从绝对误差和升到加权平方和。** 分别对 $v_q=R_q$ 和 $v_q=J_NR_q$ 记

$$
e_q=(f,v_q)-N(G_Q,v_q)_0 .
$$

周期项依次为 $N/\varphi(q), Ns_q(N)$。按第一式 (1) 选择符号，$\sum |e_q|\ll_D N/L^D$，其中 $D$ 可以任取，代价是增大 $B$。另由 $c_q$ 的约数式、每个类至多 $N/d+1$ 个位置以及 $f\le L$，有 $|e_q|\ll NL\tau(q)/\varphi(q)$，$\tau$ 为约数个数。因此

$$
\sum_{q\le Q}^{\rm sf}\varphi(q)|e_q|^2
 \le\left(\sum|e_q|\right)^{1/2}
 \left(\sum_{q\le Q}^{\rm sf}\varphi(q)^2|e_q|^3\right)^{1/2}
 \ll_D N^2 L^{(11-D)/2}.
$$

上标 sf 限平方自由。这里 $\sum^{\rm sf}_{q\le Q}\tau(q)^3/\varphi(q)\le\prod_{p\le Q}(1+8/(p-1))\ll L^8$。取 $D\ge 4A+11$，结合第一步的系数界与 Cauchy，得到

$$
|(f,H)-N(G_Q,H)_0|\ll_A NL^{-A}\|H\|_0.
$$

将其中的周期项换成 $(G_Q,H)$ 再付 $O(Q^2L^{3/2}\|H\|_0)$，因为 $\|G_Q\|_0^2=\sum_{q\le Q}\mu^2(q)/\varphi(q)\ll L$。增大 $B$ 后得到 (8)。最后取 $H$ 为 $E_Q$ 在 $V_Q$ 上的正交投影，最优改进量恰为投影范数平方。结合 (5) 即得 (9)，平方根除对数幂的结论用 $\log Q=L/2-B\log L+o(1)$。

**解释。** 在此空间内，无论是否使用原点以及目标 $N$ 两种锚，靠总能量和 Cauchy 把剩余反射误差压到 $o(N)$ 都走不通。这个障碍不排除利用相位符号。相反，(4) 已经展示了同等能量规模可以有很小的有符号投影。

### 2.2 每个分母可以自行选多个平移

**推论。** 固定 $C>0$，$1\le r\le C\sqrt{\log\log N}$。允许对每个 $q\le Q$ 自选至多 $r$ 个整数 $h$，取所有 $R_q(n-h)$ 的实线性组合。记这些可能的信号的并为 $\mathcal H_r$，不同候选允许不同的平移表。对所有 $H\in\mathcal H_r$ 同时有 (8)，将 $B$ 取为依赖 $A,C$ 的充分大常数。对该并取下确界，(9) 也成立。不要求每张表都含原点，只需允许选原点。这比固定两锚更能检验“按分母调相位”的策略。

**误差仍可先取最大值。** 对每个平方自由 $q$ 以 $R_q(n-h)$ 定义上节的 $e_q(h)$。周期主项是 $Ns_q(h)$。把每个模数 $d$ 的最大剩余类误差记为

$$
D_d=\max_{a\bmod d}\left|
 \sum_{n\equiv a\bmod d}f(n)-\mathbf1_{(a,d)=1}N/\varphi(d)\right|.
$$

定理 1 的证明已给出 $\sum_{d\le Q}D_d\ll_D N/L^{D+2}$。先用三角不等式再换序，

$$
\sum_{q\le Q}^{\rm sf}\max_h|e_q(h)|
 \le\sum_{q\le Q}^{\rm sf}\frac1{\varphi(q)}\sum_{d\mid q} dD_d
 \ll L^2\sum_{d\le Q}D_d .
$$

故加权平方和结论对每个 $q$ 先取最大值仍成立，允许乘 $r$ 个位置。

**还要控制系数放大。** 固定平方自由 $q$，将单位向量 $\sqrt{\varphi(q)}R_q(n-h)$ 按 CRT 分为 $q=q_0q_1$ 两个因子的张量积。$q_0$ 收集 $p\le2r$，其余归 $q_1$。按 $h\bmod q_1$ 分组。不同组在大素数因子上的单位向量内积绝对值 $\le1/(2r)$，因为至少一处给 $-1/(p-1)$。令 $v_i$ 为各组在小素数因子上合成的向量，$b_i$ 为该组的大素数单位向量。展开平方并用 $2ab\le a^2+b^2$，

$$
\left\|\sum_i v_i\otimes b_i\right\|_0^2\ge \tfrac12\sum_i\|v_i\|_0^2 .
$$

空因子视为一维常向量。每组从原小因子向量中选极大线性无关子组，设有 $j\le r$ 个。其 Gram 项为整数除以 $\varphi(q_0)$，故行列式至少 $\varphi(q_0)^{-j}$，最大特征值至多 $j$。最小特征值至少 $\varphi(q_0)^{-j}j^{1-j}\ge\exp(-O(r^2))$，用 $\log q_0\le\sum_{p\le2r}\log p\ll r$。于是总能选到归一化列的表示，系数二范数不超过 $\exp(O(r^2))\|H\|_0$，不同 $q$ 周期正交。这一损失至多为 $L^{O_C(1)}$，在上节提高 $D$ 即可。

最后对任意 $H$ 展开 $\|f-H\|_2^2=\|E_Q\|_2^2+\|G_Q-H\|_2^2+2(E_Q,G_Q-H)$。差列每个分母至多 $r+1$ 个平移，用刚证的界配方，且 $G_Q$ 自身可取，遂得下确界。不能直接说非线性并集有正交投影。若 $Q=N^{2/5}$，本推论允许全程用任意固定对数精度的误差而不涉及未证分布猜想。

### 2.3 若每个分子也独立加权

**D 类，假设 Dirichlet GRH。** 设 $W_Q$ 是全部约化分数 $a/q,\ q\le Q$ 的实正余弦张成，含常量。对固定 $\theta<1/2$、$Q=\lfloor N^\theta\rfloor$，(8)、(9) 在这个更大空间也成立。这里取 $\theta>0$，分母无需平方自由。

设 $F=\widehat f$。GRH 给每个模 $q$ 的 Dirichlet 特征

$$
\sum_{n<N}f(n)\chi(n)-N\mathbf1_{\chi=\chi_0}
 \ll \sqrt N\,\log^2(qN).
$$

参见 [Tao 讲义 2 的扭曲显式公式及习题 48 前的等价式](https://terrytao.wordpress.com/2014/12/09/254a-notes-2-complex-analytic-multiplicative-number-theory/)，去掉高次幂和非本原的有限 Euler 因子在此误差内。用特征正交性，互素类中各类素数对数总和减 $N/\varphi(q)$ 的**平方和**至多 $O(NL^4)$。非互素类总质量 $\le\sum_{p\mid q}\log p\le L$。在全部余数类上作加法 Parseval 后只保留既约分子，得到

$$
\mathcal V(Q):=\sum_{q\le Q}\sum_{a\bmod q}^*
 |F(a/q)-N\mu(q)/\varphi(q)|^2\ll NQ^2L^4. \tag{10}
$$

在既约频率上 $G_Q$ 的周期系数正是 $\mu(q)/\varphi(q)$。因此对任意 $H\in W_Q$ 用系数 Cauchy，得

$$
|(f,H)-N(G_Q,H)_0|\le\sqrt{\mathcal V(Q)}\|H\|_0 .
$$

第 2.1 节的 Gram 比较仍成立。由于 $\theta<1/2$ 固定，两项误差均比 $N\|H\|_0$ 节省固定幂次，故有结论。只用每个余数类的 GRH 单项上界再求平方和会多出 $q$ 因子，必须先在特征侧平方平均。

**无条件的等价问题。** 对此固定 $\theta$，(8) 在 $W_Q$ 对每个 $A$ 成立等价于 $\mathcal V(Q)\ll_A N^2/L^A$ 对每个 $A$ 成立。反向取周期 Fourier 系数与 (10) 的误差向量匹配即可，向量具有共轭对称性，故实列足够。这个条件只有单个素数和，当前没有在该范围证明。它仍是对参考空间的诊断，即便使用 GRH 也不提供 (7)。

**扩大空间的必要代价。** 对任意非主 Dirichlet 特征 $\chi\bmod q$，$q\le Q$，实、虚部均属于 $W_Q$，因为模 $q$ 加法展开的每个频率约分后分母不超过 $q$。而 $(G_Q,\chi)_0=0$。事实上，按频率分母先删掉 $r\nmid q$ 的 $R_r$，其余 $R_r$ 在模 $q$ 可逆类上都为常数，非可逆类上 $\chi=0$。若 (8) 在 $W_Q$ 无条件成立，利用第 2.1 节的周期比较和 $\|\chi\|_0\le1$ 就有

$$
\max_{q\le N^\theta}\ \max_{\chi\bmod q,\ \chi\ne\chi_0}
 \left|\sum_{n<N} f(n)\chi(n)\right|\ll_{A,\theta} N/L^A .
$$

这要求每个这样的乘法扭曲都小。第 2.2 节对任意少量平移的估计只用了模数平均定理，不能据此自动放开全部分子。

## 3. 观测、精度及不用相位归一化的实例

若用 $\widehat f=F,\widehat G=V$，已知参考波 $V$，测 $|F+\overline V|^2, |F+i\overline V|^2$ 并减去 $|F|^2+|V|^2$，再除以 2，即 $\Re(FV),\Im(FV)$。乘 $e(-N\alpha)$ 再积分得到 (1) 的混合项。参考波可由 $q\le Q$ 的 Ramanujan 和生成，只需加法反演。若真去测网格，$P>2N$ 的 $P$ 点即可，单个乘积的绝对误差一致为 $\eta$ 时投影误差至多 $\eta$。信号幅度 $\ll NL$，$\sum |G|\ll NL^3$ 由约数展开得出，故多项式动态范围和 $O(\log N)$ 位足以把投影误差压到常数级，未计算实现这些测量的物理代价。

实际证明 (1) 更省。取 $Q$ 个模数，每个只查余数 $N\bmod d$ 的一个带权素数计数。同位置版查零类。若直接展开各分母频率则至多 $\sum_{q\le Q}\varphi(q)\le Q(Q+1)/2$ 项，最大分母 $Q$。只求 $O(N/L^A)$ 精度，每个带权计数有误差 $O(N/(QL^{A+2}))$ 即可，按满量程 $O(N)$ 量化每项约 $\log_2 Q+(A+2)\log_2 L+O(1)$ 位。若只用一个聚合读数，要另计其形成费用。BV 是解析误差界，不等于计算所有计数的次线性算法。

第 2.2 节若实际指定每个 $q$ 的平移表，按约数式至多查 $r\sum_{q\le Q}\tau(q)\ll r Q\log(2Q)$ 个余数计数。重复使用相同读数时，每一项的绝对误差都按实际系数相加。具体地，若 $H=\sum_{q,i}b_{q,i}R_q(n-h_{q,i})$，每项误差 $\le\eta$，则混合项误差至多 $\eta\sum_{q,i}|b_{q,i}|\sum_{d\mid q}d/\varphi(q)$。任意放大系数时没有统一的固定位数。要从数据中搜索最优平移，可能须查遍所有余数类，不能将上述单表成本作为搜索成本。

## 4. 哪些双谱能估计

取 $F$ 如上。若 $\alpha_j=a_j/q_j+\xi_j$，$j=1,2,3$，$\alpha_3=\alpha_1+\alpha_2\bmod1$，分数既约，$q_j\le L^D$，$|\xi_j|\le L^D/N$，写

$$
V_j=\frac{\mu(q_j)}{\varphi(q_j)}\int_1^{N-1}e(\xi_j t)\,dt .
$$

由 [Tao 讲义命题 24](https://terrytao.wordpress.com/2015/03/30/254a-notes-8-the-hardy-littlewood-circle-method-and-vinogradovs-theorem/) 选更高的对数节省并去掉素数幂，$F(\alpha_j)=V_j+O_{A,D}(N/L^A)$。于是

$$
B(\alpha_1,\alpha_2)=V_1V_2\overline{V_3}+O_{A,D}(N^3/L^A).
$$

仅前两处有上述表示时，第三处分母至多 $L^{2D}$，偏移至多 $2L^D/N$，扩大固定指数即可。若各 $|V_j|\ge N/L^K$ 则归一化双谱的弦距误差 $O_{A,D,K}(L^{K-A})$，逐因子归一化可证。$\mu(q)=0$ 或积分接近零时不作此推论。在完全有理点且都平方自由时，主相位是三个 Möbius 符号的乘积。主弧网格上只有对数幂个邻近点时，测量这批相位不能直接覆盖第 5 节的残差。

令 $\mathfrak m$ 为删去所有 $q\le L^D,|\alpha-a/q|\le L^D/N$ 后的集合。任给 $A$ 取 $D$ 充分大，由同一讲义命题 18（Vaughan 分解和双线性和）有 $\sup_{\mathfrak m}|F|\ll_A N/L^A$。若 $\alpha,\beta,\alpha+\beta$ 至少一处落在 $\mathfrak m$，则该区域的

$$
\iint |B(\alpha,\beta)|^2\,d\alpha d\beta
 \le 3\sup_{\mathfrak m}|F|^2\left(\int |F|^2\right)^2
 \ll_A N^4/L^{2A-2}. \tag{6}
$$

另外两坐标可作保测度换元。对角线要另算，二维平均不限制零测集。直接用上确界得 $\int_{\mathfrak m}|D(\alpha)|^2d\alpha\ll_A N^5 L^{1-4A}$。两式对**未归一化**双谱成立，不能除以可能极小的三个模长来应用稀疏同步定理。

## 5. 把平均结论与逐点结论分开

这里顺带给出[同衍射构造所需的素数供应](HOMOMETRIC.md)，只用上面的分析工具。$X$ 大，暂将 $f,G_Q$ 同时截在 $[1,2X]$，在 $X\le n\le2X$ 评估卷积，每个目标实际只用 $[1,n-1]$。取 $Q=\lfloor(\log X)^D\rfloor$。

**引理。** 给定 $H$，可选 $D$ 使 $\|\widehat E_Q\|_\infty\ll_H X/\log^H X$。证明时对 $f$ 用第 4 节，先选覆盖大值的主弧指数再增大 $D$。$G_Q$ 的每个既约频率中心是 $-a/q$，不同中心分离至少 $Q^{-2}$。在主弧上其对应项恰给命题 24 的主项，几何和换积分付 $O(1+Q)$，其余合计 $O(Q^4)$ 即够。在主弧外，距最近中心大于 $Q/(2X)$ 时该项至多 $O(X/Q)$，其余距至少 $1/(2Q^2)$。主弧可直接取 $q\le Q$ 且半宽 $Q/(2X)$，两处的常数可由先选稍小的覆盖指数吸收。故得引理。此处理是[项目傅里叶模型](../assets/PRIME-FOURIER-MODEL.md)的对数幂特例，不需要显式追踪例外特征。

对偶数 $n$，即便 $Q$ 只是对数幂，$\sum_{q\le Q}s_q(n)$ 也一致大于某个正常数。把平方自由 $q=uv$ 按 $u\mid\operatorname{rad}(n),(v,n)=1$ 拆开。外层权 $1/\varphi(u)$ 为正且含 $u=1$。内层含 $v=1$，所有 $v>1$ 项的绝对和不超过

$$
\prod_{p>2}(1+(p-1)^{-2})-1\le \exp(\pi^2/24)-1<1 .
$$

所以由 (1) 得到一致正主项，未将 (3) 在对数幂截断处误用。再由 Parseval，

$$
\sum_n |(E_Q*E_Q)(n)|^2\le
 \|\widehat E_Q\|_\infty^2\|E_Q\|_2^2\ll_H X^3(\log X)^{1-2H}.
$$

这里 $\|E_Q\|_2^2\ll X\log X$ 由同位置版或直接对 $G_Q$ 展开。任选固定 $J$，令 $2H>J+1$，便知除 $O_J(X/\log^J X)$ 个偶数外，$r_{\mathbb P}(n)\gg X/\log^2X$。这是经典几乎处处结论的项目内重推。未将不同截断的 $E$ 当作同一列来平均。

**双端截断版。** 同样有 $X\le n\le3X/2$ 时两素数都小于 $X$ 的有序表示 $\gg X/\log^2 X$，例外数仍为 $O_J(X/\log^J X)$。具体地，将两序列统一截到 $[1,X)$，投影所用的 $a$ 满足 $1\le a<X,\ 1\le n-a<X$，为长度 $\ell=2X-n+O(1)\ge X/2-O(1)$ 的区间。混合项展开中每模数的主项变成 $\ell/\varphi(d)$，这里模数仅为对数幂，按 Siegel–Walfisz 作区间差，所有端点统一有任意对数节省。小于 $X^{1/2}$ 的端点可直接平凡估计。双参考波项的 CRT 主密度同样乘 $\ell$。于是正主项仍 $\gg X$。上确界和 Parseval 在统一截断的两列上照用，最后每个表示的权至多 $(\log X)^2$，得到所需供应。

## 6. 还缺哪一项

记 $U(\alpha)=e(-N\alpha/2)\widehat E_Q(\alpha)$。则

$$
\langle E_Q,E_Q\rangle_N=\int(\Re U)^2-\int(\Im U)^2
 =\|E_Q\|_2^2-2\int(\Im U)^2.
$$

固定 $\theta=2/5$，若能对**每个**充分大偶数证明

$$
2\int(\Im U)^2\le \|E_Q\|_2^2+(2C_2-\eta)N
 \quad(0<\eta<2C_2),
 \tag{7}
$$

则 (5) 给出正比例下界。**D 类。** (7) 是强目标的改写，尚无独立来源。单独的 B 类进展是 (1)–(4)，特别是任意有界分母掩码下的逐点消去。$q$ 的任意系数不能改成依赖未知第二端素性的函数。

与[联合筛法的逐点公式](../research-quantum/CROSS-PAIR-BILINEAR.md)对照，两边都能独立控制含小约数的一端。该文的 $\mathcal D_1$ 是另一个未控制方向，且采用无序、无对数权口径，不能直接与本篇相减。Vaughan 或 Heath-Brown 恒等式把两侧都拆为多变量时，Type II 对 Type II 的反射约束仍在；模数分布的 Type III 估计也要先验证剩余类、权与长度。只有一个自由变量的 $n,N-n$ 两个线性部分成比例，通常的有限复杂度线性形式定理不适用。

**一个不依赖任何素数猜想的警告。** 在奇素数群上，对每对 $x,N-x$ 独立赋反号随机符号，中点置零，得 $v$。恒有 $\mathbb E_x v(x)v(N-x)=-(1-1/P)$。但对任意固定 $k\ge2$，$\mathbb E_{\rm 随机}\|v\|_{U^k}^{2^k}=O_k(1/P)$。按标准归一化立方体平均展开，除非某两个不同顶点相等或互为反射，每个非零因子在独立符号中只出现一次。每个例外是一个非平凡线性方程，占 $1/P$。故存在任意固定有限阶均匀性都很好的序列，反射却几乎完全负相关。甚至 $(1+v)/2$ 去掉中点就给 0–1 无配对例。这个 F 类结论仅否定由一般高阶均匀性直接推出指定反射抵消。
