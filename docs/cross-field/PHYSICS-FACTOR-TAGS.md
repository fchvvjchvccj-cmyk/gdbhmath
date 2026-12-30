# 固定因子标签后，二、三、四因子层如何相消

整理　**Le Cao**　·　[首页](../../README.md) · [总索引](../README.md) · [跨学科方法](../contents/cross-field.md)

2026-12-17 · [五个物理方向](PHYSICS-PARITY.md) · [C0006](../conjectures/C0006.md) · [第十一轮符号](../research-quantum/JOINT-ROUND.md)

第 1 节为有限恒等式。第 2 节的参照积分直接可算，转成真表上界使用项目已有的四倍密度界。第 3 至 5 节是以项目所引筛法及倒数和引理为输入的纸面归约，未独立验证全部前置证明。最后的带符号和仍未估出所需的上界。

## 1. 从分裂与合并到一个约数和

写 $L=\log M,\ S=(M-1)\mathfrak S(M)$，取第十一轮的 $\mathcal K=Z_2-11Z_3/7+Z_4$。只在平方自由 $q$ 上定义有限读数。以下 $\mathbf1$ 为常数函数，$*$ 为狄利克雷卷积，并排的 $\log$ 为逐点乘法。定义

$$
\Lambda_2=\mu*(\log^2)=\Lambda\log+\Lambda*\Lambda,\quad
 H=\Lambda\log-\Lambda*\Lambda=-(\mu\log^2)*\mathbf1,\quad
 B_R=\tfrac{11}2\Lambda-\tfrac{3}{R}\Lambda_2 .
$$

例如用 $D f(n)=f(n)\log n$，则 $D(f*g)=(Df)*g+f*(Dg)$。由 $\mu*\mathbf1=\delta_1$ 得 $D\mu=-\mu*\Lambda$，再求一次导数得 $D^2\mu=-\mu*H$。同理对 $\log=\mathbf1*\Lambda$ 求导得 $\Lambda_2$ 的等式。

对固定区间 $I\subset[0,1]$，置 $R=\log q$，

$$
k_I(q)=\frac{1}{R^3}
 \sum_{\substack{zy=q\\ \log z/R\in I}}B_R(z)H(y),\qquad
 \mathcal K_I(M)=\frac L S\!
 \sum_{\substack{2\le q<M,\ q\ {\rm squarefree}\\ M-q\ {\rm prime}}}
 \log(M-q)\,k_I(q). \tag{1}
$$

标签 $z$ 可以是任一单因子或任一无序因子对的乘积，不要求含最小素因子。记 $x=\log z/R,\ F(x)=11/2-3x,\ u_i=\log p_i/R,\ v=\prod_i u_i$。下表列出每个标签的系数，已除去共同的 $v$。

| 不同素因子数 | $z$ 为单因子 | $z$ 为一对 | 全部标签相加 |
| --- | ---: | ---: | ---: |
| 2 | $(1-x)F(x)$ | 0 | $11/2-6v$ |
| 3 | $-2F(x)$ | $-6(1-x)$ | $-27-6=-33$ |
| 4 | 0 | $12$ | $72$ |

确实，素数 $p$ 上 $H(p)=\log^2 p$，互异素数 $p,r$ 上 $H(pr)=-2\log p\log r$，而 $\Lambda_2(pr)=2\log p\log r$。三层单因子有 $\sum x=1$，三层因子对有 $\sum(1-x)=1$。一层和五层以上的系数为零。因此对每个 $M$ 精确有

$$
\mathcal K_{[0,1]}=\mathcal K .
$$

同一恒等式适用于仅替换反射端成员权的有限候选表。若更改了乘积端的素因子定义，须重新检查。

## 2. 每一个标签区间都有零参照主项

在有标号单纯形上按 $d\mathcal P_j=du_1\cdots du_{j-1}/(j!\,v)$ 积分。共同的 $v$ 恰消掉分母中的乘积。下表是标签坐标 $x$ 的边际密度，负项列出其绝对值。

| 标签 | 正贡献 | 负贡献 |
| --- | --- | --- |
| 单因子 | 二层 $2(1-x)F(x)/2!$ | 三层 $3\cdot2F(x)(1-x)/3!$ |
| 因子对 | 四层 $6\cdot12x(1-x)/4!$ | 三层 $3\cdot6(1-x)x/3!$ |

单因子三层的余下两个坐标有长度 $1-x$。因子对自身的拆分长度是 $x$，四层再乘剩余拆分长度 $1-x$。故正负两边**各为** $(11/2)(1-x)\,dx$。这甚至允许分别给两类标签任意有界可测乘子而保持参照积分为零。真表极限以下只使用固定区间。

按 [A 组第 2 节](../research-quantum/C0006-A10.md)的真表支配 $0\le d\nu_j\le4\,d\mathcal P_j$，对 $0\le l<u\le1$，

$$
\limsup_{M\ {\rm even}}|\mathcal K_{(l,u]}(M)|
 \le 11\big[(1-l)^2-(1-u)^2\big]. \tag{2}
$$

这里对正负部分各自取上界，再取两者较大者。固定区间边界为零测集，开闭不影响渐近式。特别地，$x>1/2$ 最多贡献 $11/4$，$x\le1/2$ 的粗界为 $33/4$。若纯偶层密度为 2、奇层为 0，两段分别给 $11/8$ 和 $33/8$。因此大的缺口仍在小标签区。

## 3. 转成真实反射和并去掉短莫比乌斯因子

写 $B=B_L$。沿用 [B 组第 1、2 节](../research-quantum/C0006-B10.md)的乘性权筛、真表极限与端点控制，得到

$$
\mathcal K_I=-\frac L S
 \sum_{\substack{zer<M\\\log z/L\in I}}
 \frac{B(z)\mu(e)\log^2 e}{L^3}\Lambda(M-zer)+o(1). \tag{3}
$$

这里和以下 $z,e,r$ 均为正整数。先把 (1) 扩到完整的 $B*H$，最后才展开 $H$。具体核对如下。

* $H(p^j)=\log^2 p$，$H(p^i r^j)=-2\log p\log r$（$p,r$ 为互异素数，$i,j\ge1$），三种以上底数为零。$\Lambda_2(p^j)=(2j-1)\log^2 p$，双底数时为 $2\log p\log r$。按底数分配给 $z,y$，若一底数 $p^j$ 同时出现于两边，至多 $j$ 种拆法，额外的 $\log p/L$ 可用 $j\log p/L\le1$ 吸收。因此 $(|B|*|H|)(q)/L^3\ll\prod_{p\mid q}(\log p/L)$，且至多四种底数。这是合并 $H$ 后的估计。
* 乘积端有 $p<M^\eta$ 时，取项目平方根权，费用 $O(\sqrt\eta)+o(1)$。剩下有重底的 $q$ 至多 $O(M^{1-\eta})$ 个。反射端高次素数幂至多 $O(\sqrt M L)$ 个。先固定 $\eta>0$，最后令其趋零。
* $q<M/L^4$ 用整数计数。其余 $\log q/L=1+O(\log L/L)$，固定层系数的相对尺度改变只带来 $O(v\log L/L)$ 的绝对误差。标签切点移动时，先放入固定宽度的边带，再由第 2 节正、负参照积分各自有界让边带宽度趋零。于是可将 $R$ 换成 $L$，并用 $\Lambda$ 计反射端。按 $H=-(\mu\log^2)*\mathbf1$ 展开即为 (3)。

取 $E=\exp(L^{1/5})$。在 (3) **尚未换序的真反射权下**可去掉 $e\le E$。因为 $\sum_{z\mid k}|B(z)|\le(11/2)\log k+3\log^2 k/L\le(17/2)L$，单位类的损失由 [Bombieri–Vinogradov 定理](https://personal.science.psu.edu/rcv4/Bombieri.pdf#page=3) 控制为

$$
\ll\frac{1}{SL}\sum_{\substack{e\le E\\(e,M)=1}}
 \log^2 e\,\sum_{k\ge1,\ ek<M}\Lambda(M-ek)
 \ll\frac{\log^3(2E)}{L}+o(1)=o(1).
$$

用了 $\sum_{e\le X}1/\varphi(e)\ll\log(2X)$，可由 $e/\varphi(e)=\sum_{d\mid e}\mu^2(d)/\varphi(d)$ 展开。非单位类只能命中底数整除 $M$ 的素数幂，按每个位置的约数个数计即为 $M^{o(1)}$ 的未归一化费用。不能在把 $\Lambda(w)$ 展开成多个正项之后沿用这份短段预算。

## 4. 消去小模数和反射端短列

记 $P=M^{.4999}$，

$$
b_I(d)=\frac1{L^3}\!
 \sum_{\substack{ze=d,\ e>E\\ \log z/L\in I}}
 B(z)\mu(e)\log^2 e,\qquad |b_I(d)|\le17/2\quad(d<M).
$$

**小模数 $d\le P$。** 仍用最大端点的 BV，非单位类如上。主项只需估计
$\sum_{d\le P,(d,M)=1} b_I(d)/\varphi(d)$。固定 $z$，抽出 $1/\varphi(z)$，余下内和为

$$
\sum_{E<e\le P/z} f_z(e)\log^2 e,\quad
 f_z(e)=\frac{\mathbf1_{(e,M)=1}\mu(e)}{\varphi(e)}
 \prod_{p\mid(e,z)}(1-1/p).
$$

对所有 $z$ 一致为 $O_A(L^{-A})$，任意固定 $A>0$。为核对下限仅次幂指数的情形，沿用[小模数乘积证明](../research-quantum/CROSS-PAIR-DIVISOR-MAIN.md)写 $f_z=h_z*(\mu(n)/n)$。在 $\sum h_z(n)n^{-s}$ 中，$p\mid M$ 的因子是 $(1-p^{-1-s})^{-1}$，$p\mid z,\ p\nmid M$ 的因子恰为 1，其余为 $(1-p^{-s}/(p-1))/(1-p^{-1-s})$。取 $\xi=1/(10+10\log L)$，有 $\sum |h_z(n)|n^\xi\ll L^{O(1)}$。后一个乘积的非恒定项绝对和逐素数为 $O(p^{-2+\xi})$，整除 $M$ 的素数在 $L^2$ 处分开即可。卷积中 $h_z$ 的变量超过 $\sqrt E$ 时用 $E^{-\xi/2}$，否则另一个变量至少 $\sqrt E$，用 $\sum_{n\le X}\mu(n)/n\ll_A\log^{-A}(2X)$ 并分部求和。由于 $\log E=L^{1/5}$，可取得任意对数精度。再用 $\sum_{z\le M}|B(z)|/\varphi(z)\ll L^2$ 即得小模数总贡献 $o(1)$。

**大模数 $d>P$。** 令 $w=M-dr$，使用

$$
\Lambda(w)=\log w-\sum_{mn=w,\ m\ge2}\Lambda(n).
$$

注意 (3) 前面的负号。下面逐项给出将 [A 组第 5 节](../research-quantum/C0006-A10.md) 用到新系数时需要的改动。

1. 对 $\log w$ 项固定 $u=zr$，$e$ 在 $[E,M/u]$ 内的一个区间。用莫比乌斯和的任意对数节省及分部求和，$\log^2 e\log w$ 的上界与变差是对数幂。因 $M/u\ge E$，可先提高对数精度再对 $z,r$ 求和。
2. 设 $T=\exp(L^{1/10})$。若 $n\le T$，对 $X=M/u\ge E$ 有 $T\le X^{1/4}$。用[全剩余类引理 (3)、(4)](../research-quantum/CROSS-PAIR-2-TYPE-II.md)处理 $ue\equiv M\bmod n$，区间可随 $n$ 截在 $w\ge2n$。若 $u\le M^{.0001}$，同理可直接做到 $n\le P$，因为 $P\le X^{.49996}$。每个 $z,r$ 的损失为 $O_A(X L^{-A}\tau(u)^C)$，取足够大的 $A$ 后用 $\sum_{u<M}\tau(u)^{C+1}/u\ll L^{O_C(1)}$。这里 $C$ 只需由固定的约数权决定，先用无权全类界再用柯西补权也可。
3. $n>T$ 中的高次素数幂及整除 $M$ 的素数可去掉。命中的 $w$ 数至多 $O(M(T^{-1/2}+L/T))$，来自高次幂倒数尾和及 $\omega(M)\ll L$。每个 $w$ 的 $\sum_{n\mid w}\Lambda(n)=\log w$，另一端被常数乘 $\tau(M-w)$ 控制。用 $\sum_{k<M}\tau(k)^2\ll ML^3$ 和柯西，得到任意对数节省。此处不能只用最大约数个数的 $M^{o(1)}$ 界。
4. 对 $T<n\le P$ 的素数 $n\nmid M$，只余 $u=zr>M^{.0001},\ e>E$。可以补入 $m=1$，未归一化费用至多 $P M^{o(1)}$。将 $z,r,e$ 按比 $1+L^{-J}$ 切盒，在标签边界和 $E$ 处直接截断。跨 $zre=M$ 的盒按 $O(ML^{-J}+1)$ 个乘积及约数二阶矩付费，跨 $ze=P$ 的盒按 $O(PL^{-J}+1)$ 个 $d$ 各付 $O(M/P)$ 个 $r$，跨 $zr=M^{.0001}$ 的盒按同样方法对 $u$ 与 $e$ 求和。先选足够大的 $J$。完整盒中合并 $zr=u$，主特征对 $e$ 用莫比乌斯和，去掉 $n\mid e$ 的损失用 $\sum_{T<n\le P}\log n/n^2$ 控制。

   其余特征均本原。若 $u\asymp U,\ e\asymp V,\ n\asymp N$，对两列用乘法大筛和柯西，所得未归一化上界为

$$
\frac{L^C}{N}\sqrt{UV(U+N^2)(V+N^2)}
   \ll L^C\left(M/N+M/\sqrt U+M/\sqrt V+N\sqrt M\right).
$$

   两列平方和分别至多各自长度乘对数幂，$UV\ll M$。由 $N\gg T,\ N\le P,\ U\gg M^{.0001},\ V\gg E$，可支付全部盒数和对数因子。

## 5. 剩余双模数和及其范围

固定 $0<\delta<1/15$。按下述短列分解，可沿用 [A 组第 6 节](../research-quantum/C0006-A10.md) 的删区，得到

$$
\boxed{\displaystyle
 \mathcal K_I(M)=
 \frac L S\!\!
 \sum_{\substack{rd+mn=M,\ r\ge1,\ m\ge2\\
 d,n>P,\ n\ {\rm prime},\ n\nmid M\\ dn>M^{16/15-\delta}}}
 b_I(d)\log n+o(1).} \tag{4}
$$

这里 **$r=1$ 必须保留**，权中没有 $\log r$。符号为正，来自两次减号。$n$ 与 $d$ 自动互素。先前 $e\le E$ 的损失仅为 $o(1)$，未声称最终误差有任意对数节省。

**删区核对。** 在 $dn\le M^{16/15-\delta}$ 内，两列都不超过 $M^{16/15-.4999}$。以 $rd/M$ 作光滑截断，两端宽 $O(L^{-J})$ 的费用由 $\tau(rd)\log(M-rd)$ 与约数二阶矩控制。内部 $m,r$ 自动大于 1。对 $r$ 作 Poisson，恰为所引式 (11) 中 $W=1$。零频固定 $z,n$，对 $e>E$ 的区间用 $\mu(e)/e$ 的任意对数节省。去掉互素限制的补偿先合并为 $b_I(d)$ 再按 $n\mid d$ 算，$\sum_{n>P}(\log n)/n^2$ 足够。这一步允许 $z\ge n$。

写两列尺度 $X\ge Y$。非零频截到 $|h|\le M^\epsilon XY/M$，普通光滑因子用分部求和。短列若为 $n$，直接沿用所引式 (12) 中的 $\Lambda$ 列。短列若为 $d$，需要核对新卷积的结构。

* 将 $B$ 展开为 $\Lambda,\Lambda\log,\Lambda*\Lambda$ 的线性组合。短列是至多两个 $\Lambda$ 因子与一个 $\mu$ 因子的卷积，另有限制 $e>E$ 和 $\log z/L\in I$。对每个基本因子分别用第 6.2 节的三重 Heath-Brown 恒等式，截点取 $(2Y)^{1/3}$ 即可。对数幂可展开到各因子。所有含莫比乌斯权的基本短因子长至多 $(2Y)^{1/3}$。
* 取 $U_0=(Y^2/X)^{1/3}$。若有单因子长至少 $Y/U_0$，它只能是常数或对数幂。固定其余变量后，$e,z,d$ 的各个截点都只切出区间。按完整周期与余段的估计得到 $M^{O(\epsilon)}(Y+X^{3/2}U_0)$。
* 否则按原分组法得到双线性两列，较短者长 $V_0$ 满足 $U_0\ll V_0\ll\sqrt Y$。对 $e,z$ 的额外乘积限制分别用半整数端点、高度 $M^6$ 的截断 Perron 公式分离，和原来 $d$ 的变动区间一起只损对数幂。截断误差由整数到半整数的距离至少 $1/2$ 控制。积分内的幂相位可吸入两列，模数相关的端点只在外面。于是满足 [A 组式 (13)](../research-quantum/C0006-A10.md) 的系数条件，所用倒数和方法见 [Irving 引理 3.2](https://arxiv.org/pdf/1301.6372#page=6)。

两种情形合起来只需 $M^{O(\epsilon)}(X^{7/6}Y^{2/3}+X^{1/2}Y^{11/8})$。频数乘 $M/(XY)$ 至多 $O(M^\epsilon)$。以 $x=\log X/L,\ y=\log Y/L$ 记，指数满足

$$
7(x+y)/6-y/2\le .994495+O(1/L),\qquad
 (x+y)/2+7y/8\le1-15\delta/16+O(1/L).
$$

故先固定 $\delta$ 再取足够小的 $\epsilon$ 即可。以上只把原删区用于新的系数，未扩大 $16/15$。

## 6. 下一步可以核验的量

若取 $I=[0,1/2]$，式 (2) 把剩下的大标签上界限制在 $2.75$。按[联合不等式 (3)](PHYSICS-PARITY.md)，在独立的矩差上界 $\limsup C^{\rm mom}\le.05$ 下，式 (4) 右侧的上极限若至多 $1.854$，就有 $\liminf g>.01$。粗界是 $8.25$，所以仍须取得很大节省。另可直接在 $I=[0,1]$ 保留全部符号，避免先付大标签的最坏费用。

对照 [A 组第 8.3 节的第二列](../research-quantum/C0006-A10.md)，令 $P_*(s)=s^3-3s^2/2$。在式 (4) 的同一个求和域上，把 $b_{[0,1]}(d)$ 换成

$$
b_{[0,1]}(d)-\frac{55}{6}\mu(d)P_*(\log r/L)
$$

就得到 $\mathcal K+55C^{\rm mom}/6+o(1)$，因为 $P_*(0)=0$，新加项在 $r=1$ 自动为零。因而若直接证明该联合和的上极限小于 $5.12081-1/432-67/1200$，也足以给出同一个 $1\%$ 下界，无需分别估两个读数。这个改写提供了同一四元组上的系数，**没有给出它的单侧估计**。单纯移项或代入未知的 $g$ 均不能验证这个条件。

**全区间的另一条核对。** 记 $P_4(s)=3s^4-5s^3/2+s^2/2$。由 [B 组第 2 节](../research-quantum/C0006-B10.md) 的 $\mathcal T_M(P_4)=g+Z+o(1)$、$\mathcal T_M(s)=g+o(1)$ 与矩差式，消去 $Z_3$ 后得到

$$
\begin{aligned}
 \mathcal K &=\mathcal T_M\big(P_4-9P_*-\tfrac{11}2s\big)+o(1),\\
 \mathcal K+\tfrac{55}6 C^{\rm mom}
 &=\mathcal T_M\big(3s^4-\tfrac73s^3+\tfrac14s^2-\tfrac{11}2s\big)+o(1).
 \end{aligned}
$$

最后一个多项式在 1 的导数为 $12-7+1/2-11/2=0$，三层差分系数为 $36-14=22$，与 $-33+55$ 相符。这份完整约数和在余商为 1 时多项式取零。式 (4) 使用的是另一种分解，不能据此删去它的 $r=1$。两式只在合计并计入误差后作比较。标签分解另外允许保留 $I$ 的限制，比较同一标签对应的两种余商。
