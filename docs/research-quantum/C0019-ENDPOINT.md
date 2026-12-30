# C0019　逐偶数的一项合数和，去掉小余因子

整理　**Le Cao**　·　[首页](../../README.md) · [总索引](../README.md) · [D67　五次方根筛与奇偶性](../five-research/D.md)

2026-12-29 · [档案](../conjectures/C0019.md) · [索引](../conjectures/README.md) · 复核程序 · 有限引理 · [记录](../worklog/2026-12-26-rough-parity.md)

**结果。** 只看加起来为目标偶数的两合数，给其中一边的一个约数加莫比乌斯符号。未剪去小余因子时，(3) 无需零点输入。在下述双线性和零点输入下，即使去掉余因子小于 $\exp((\log N)^{.49})$ 的全部行，另在邻近区间平滑过渡，仍保留同一个逐偶数判据。大偶数越线迫使带号和大于 $.80512798$。**没有给出这个和在剩余范围的逐点上界。**

与[固定小因子区间](C0019-BAND.md)有两处区别。这里按一个大约数的余因子截断，每个剩余的整数行权重十分简单。控制剪去部分的估计不留例外。代价是上端模数仍可达 $N^{1-o(1)}$，不能代替[固定幂次以内的多层读数](C0019-REFLECTION.md)。

## 1　如何算这一项

取偶数 $N$，$L=\log N$，$I=(N/3,2N/3)$，$U=\mathfrak S(N) N/(3L^2)$，$D=\sqrt N e^{-\sqrt L}$。在 $I$ 中，$P$ 为素数指示，$Y_j$ 表示最小素因子 $>N^{1/5}$ 且有 $j$ 枚素因子，计重数。$Y_1=P$。写

$$
t=.39968,\qquad \kappa=\frac{1-t}{1+t}=\frac{938}{2187},\qquad
 \mathcal D=P+Y_3-\kappa(Y_2+Y_4),\qquad
 A(n)=\mathbf1_{2\nmid n}-\mathcal D(n).
$$

$A$ 只取非负值。奇合数中，$Y_2,Y_4$ 的权为 $1+\kappa$，$Y_3$ 为零，其余权为 1。所有素数及偶数权为零。注意这里的 $A$ 与[反射篇](C0019-REFLECTION.md)的辅助列不同。

取固定偶函数 $\psi\in C^4(\mathbb R)$，在 $|v|\le1$ 为 1，在 $|v|\ge2$ 为 0，在中间取 $630\int_{|v|-1}^1 x^4(1-x)^4\,dx$。若 $h>0$，取 $\chi_h(r)=1-\psi((\log r)/h)$，另定 $\chi_0(r)=1$。定义

$$
T_h(N)=\frac1{UL}\sum_{\substack{m>D,\ r\ge 2\\ mr\in I}}\mu(m)\log r\,
                          \chi_h(r) A(N-mr).
 \tag{1}
$$

$m,r$ 均为正整数。因 $N$ 偶，实际非零行上 $m,r$ 均为奇数，且 $mr,N-mr$ 均为合数。$h>0$ 时 $r>e^h$，因此 $m<(2N/3)e^{-h}$。同一数按不同的 $m$ 计多项，不能先将行的符号取绝对值。

取[单列质量](C0019-COMPOSITE.md) $b_j=b_j(5)$，

$$
d=1+b_3-\kappa(b_2+b_4),\qquad
 .8051279828499<d<.8051279828501.
 \tag{2}
$$

有逐偶数公式

$$
T_0(N)=d+\frac{J-tS}{(1+t)U}+O(1/L).
 \tag{3}
$$

在 §3 的解析输入下，固定 $0<\tau<1/2$ 和 $0<c<1/2-\tau$，有

$$
\sup_{1\le h\le L^\tau}|T_h(N)-T_0(N)|\ll_{\tau,c} L^{-c}.
 \tag{4}
$$

特别是若一个充分大的偶数满足 $3125J>1249S$，则 $T_0>.80512798$。加上 (4) 的前提，对同一个偶数在整段 $1\le h\le L^\tau$ 上也有 $T_h>.80512798$。例如可取 $\tau=.49$、$c=.009$。无法把这样的慢衰减误差直接应用到十亿或千亿的有限范围。

反过来，若存在趋于无穷的偶数列和容许的 $h$，使 $T_h\ge d+\delta$，其中 $\delta>0$ 固定，则沿该列最终越线。这里只涉及指定的 $t$。C0019 冻结题面允许选择其他正余量，单个越线也不能否定题面。

## 2　未截顶的逐点恒等式

对任意列 $B$ 令

$$
\mathcal M(B)=\frac1{UL}\sum_{m>D,\ mr\in I}\mu(m)\log r\,B(N-mr).
$$

$r=1$ 没有贡献。若 $B$ 是奇数指示，交换求和，固定奇数 $r\le N/D$。在 $D<m\le N/r$ 的任意子区间上，奇数 $m$ 的莫比乌斯和为 $O_A((N/r)L^{-A})$。由莫比乌斯的素数定理和剥去 2 的几何级数即得。因 $\sum_{r\le N/D}(\log r)/r=O(L^2)$，有 $\mathcal M(\mathbf1_{2\nmid n})\ll_A L^{-A}$，指数可重新选取。

对 $B=\mathcal D$ 先补全所有 $m$。由 $\sum_{m\mid q}\mu(m)\log(q/m)=\Lambda(q)$，

$$
\frac1{UL}\sum_{q\in I}\Lambda(q)\mathcal D(N-q)
        =[P,\mathcal D]+O(1/L)
        =-\frac{J-tS}{(1+t)U}+O(1/L).
 \tag{5}
$$

方括号是[反射篇](C0019-REFLECTION.md)的配对除以 $U$。真素数的 $\log q/L=1+O(1/L)$，绝对贡献由 $S/U\le4+o(1)$ 控制。高次幂的个数为 $O(N^{1/2}\log N)$。

**小模数一段。** 当 $m\le D$ 时对 $\mathcal D(N-q)$ 用[乘积盒的分布](C0019-BALANCE.md)和[单素数的最大前缀定理](https://personal.science.psu.edu/rcv4/Bombieri.pdf#page=3)。对所有截在 $I$ 内的前缀，可沿用同一乘法网格分盒。在任意切点处，穿界盒只覆盖 $O(NL^{-B})$ 长度的乘积区间。对每个模数直接按该区间的倍数计数，层权及给定整数的表示数有常数界，所有模数合计 $O(N L^{1-B}+D)$，$B$ 可任意大。主项的对应边界同样可按倒欧拉函数求和。其余完整盒先取全部固定网格的绝对误差和。这给出所需的统一前缀版本。

权 $\log(q/m)$ 的上界和变差共为 $O(L)$，因此用分部求和替换后，小模数段为

$$
\frac1{UL}\sum_{q\in I}\mathcal D(N-q)
   \sum_{\substack{m\le D\\(m,N)=1}}\frac{\mu(m)}{\varphi(m)}
                     \log(q/m)+O_A(L^{-A}).
$$

由[反射高阶矩 §2](../assets/GENERALIZED-REFLECTION-MOMENTS.md)和[相位包络 (4)–(5)](../assets/MOBIUS-PHASE-ENVELOPE.md)，内和为 $\mathfrak S(N)+O_A(L^{-A})$，一致于 $q\in I$。具体地，把 $\log(q/m)$ 拆成 $\log(q/D)+\log(D/m)$，第一部分乘 $U_1(D)$，第二部分为 $\int_0^{\log D}U_1(e^v)dv$。尾积分将卷积变量在 $\sqrt D$ 处分开，小的一段用莫比乌斯素数定理，大的一段用上述 (4) 的 $1/\sqrt L$ 次矩。

最后 $\sum_{q\in I}\mathcal D(q)=(d+O(1/L))N/(3L)$。这里的 $1/L$ 误差由固定的各层素数定理积分给出。逐因子用素数定理换成积分，有固定正幂下界，其他因子按倒数求和有界。令份额以 $\log N$ 为分母，总和是 $1+O(1/L)$，切片密度在总和 1 的邻域为有界且利普希茨，可由卷积一项有界变差、另一项有界直接看出。重复因子只损失固定幂。因此小模数段为 $d+O(1/L)$。从 (5) 扣除，实际读取 $-\mathcal M(\mathcal D)+\mathcal M(\mathbf1_{2\nmid n})$，得到 (3)。

## 3　截顶所用的输入与中间目标

本节以下使用项目狄利克雷零点条件 H，以及官方仓库本机检出 相关记录中的 [KcTargetThm26BilinearV2](https://github.com/CGandGameEngineLearner/goldbach-proofs/blob/c6a5a42cd0b842eec733443a0beacaa839792dba/lean/Conjectures/Goldbach/KcTargetThm26BilinearV2.lean)，下称 KC。只用文件中写出的双线性命题，没有在本轮重放其依赖链。使用固定分离的素数带抽取因子的思路参照 [Wren Aquila，§2.5–3](https://hexagonmath.org/pdf/2612.00985v2#page=14)。下面直接对新权作论证。直接按小余因子逐项加绝对误差，会付出 $\sum_{r\le e^{2h}}(\log r)/\varphi(r)\ll h^2$ 的代价，不能直接得到 (4)。

令 $f(v)=v\psi(v)$。使用

$$
B_h(q)=h\sum_{r\mid q}\mu(q/r) f((\log r)/h),\qquad
       1\le h\le L^\tau .
 \tag{6}
$$

也可取任一固定 $C^4$ 函数 $f$ 支撑于 $[-2,2]$，下文常数可依赖它。要证明的估计为

$$
\left|\sum_{n\in I}Y_j(n) B_h(N-n)\right|
       \ll_{\tau,c,f}\mathfrak S(N)N L^{-1-c},\qquad j=1,2,3,4.
 \tag{7}
$$

此处 $Y_1=P$。对奇数指示也有 (7)，且可取任意精度，因为 $r\le e^{2h}=N^{o(1)}$，固定奇数 $r$ 后在奇整数上用莫比乌斯素数定理。所有 $mr\in I$ 且 $r\le e^{2h}$ 均自动有 $m>D$。故在 $f(v)=v\psi(v)$ 时，(7) 直接给 (4)。要让 $h$ 在整段变化，只需以下各步的代价用 $L^\tau$ 作上界，不对 $h$ 作并集估计。

## 4　带宽与取绝对值的代价

先固定

$$
\tau<\alpha<\beta<\theta_2<1/2,\qquad
 c<c_1<\beta-\alpha,\qquad c<b<1/2,\qquad Z=\exp(\sqrt L).
$$

这里 $b$ 用于切出靠近平方根的窄带。以 $\lambda_i=2^i L^\alpha$，$i=0,\ldots,J_0-1$，取所有满足 $2\lambda_i\le L^\beta$ 的带

$$
\mathcal P_i=\{\ell\ {\rm prime}:e^{\lambda_i}<\ell\le e^{2\lambda_i},\ \ell\nmid N\}.
$$

这些带与 $[1,e^{2h}]$ 不交，均低于 $Z$。由素数倒数和估计，每带倒数和为 $\log2+o(1)$，全部倒数和为 $(\beta-\alpha)\log L+O(1)$。在 $N$ 上挖去的质量为 $O(Le^{-L^\alpha})$。

把带内有素因子整除 $q$ 称为命中。给定固定整数 $k$，若能从命中带中选出 $k$ 条、相邻下标之差至少 3，称这种命中情形可用。其余情形至多命中 $3(k-1)$ 条，因为每次选最左一条至多删掉三条。不可用情形只须考虑 $O_k((1+\log L)^{3k})$ 个空带组合，每个组合对应一个素数并集 $\mathcal U$，满足

$$
\sum_{\ell\in\mathcal U}1/\ell\ge c_1\log L,\qquad
                   \ell\nmid q\quad(\ell\in\mathcal U).
 \tag{8}
$$

$k$ 先固定再令 $N$ 趋大。所有可用与不可用情形合计不超过 $2^{J_0}\le L$。

### 4.1　保留每个整数内部的抵消

记 $q_0=q/\operatorname{rad}(q)$，则

$$
B_h(q)=h\,\mu(\operatorname{rad}q)
       \sum_{a\mid\operatorname{rad}q}\mu(a)
            f\left(\frac{\log(q_0a)}h\right).
 \tag{9}
$$

这是由 $\mu(q/r)\ne0$ 时 $r=q_0a$ 逐项所得。$a$ 的素因子都可限于 $e^{2h}$ 以下或等于该界。对 $f$ 作傅里叶反演，将 $\log q_0/h$ 只留在相位上。若还限制 (8)，则上界为

$$
|B_h(q)|\mathbf1_{(\forall\ell\in\mathcal U)\ \ell\nmid q}
  \le \frac h{2\pi}\int_\mathbb R |\widehat f(t)|
             \prod_{\ell\mid q} w_\ell(t)\,dt ,
 \qquad
 w_\ell(t)=
 \begin{cases}
 \min(2,|t|\log\ell/h)& \ell\le e^{2h},\\
 0&\ell\in\mathcal U,\\
 1&\text{其余素数}.
 \end{cases}
 \tag{10}
$$

因局部因子是 $1-e^{it\log\ell/h}$，取模前已抵消。允许 $\mathcal U=\varnothing$ 作无条件上界。此处不用 $\mu(q)$ 代替 $\mu(\operatorname{rad}q)$，否则会丢掉含平方的行。

由 Mertens 估计，分段点取 $\exp(h/(1+|t|))$，

$$
\sum_{\ell\le e^{2h}}\frac{w_\ell(t)}{\ell}
 \le 2\log(1+|t|)+O(1).
$$

当分段点不足 2 时直接用 $2\sum_{\ell\le e^{2h}}1/\ell$。故

$$
\prod_{\substack{\ell\le Z\\\ell\nmid N}}
   \left(1+\frac{w_\ell(t)-1}{\ell-1}\right)
 \ll \frac{\mathfrak S(N)}h(1+|t|)^2
      \exp\left(-\sum_{\ell\in\mathcal U}\frac1\ell\right).
 \tag{11}
$$

这里漏掉的 $\ell\mid N$ 所造成的上界由 $\prod_{\ell\mid N}(1-1/\ell)^{-1}\ll\mathfrak S(N)$ 支付。$1/h$ 恰好消去 (10) 的 $h$，而 $\int|\widehat f(t)|(1+|t|)^2\,dt<\infty$。

### 4.2　三个真实计数上界

**素数列。** 对 $\Lambda(n)$，直接用[反射乘性权上界 (1)](../assets/REFLECTED-FACTOR-SIEVE.md)，其指数里的和保留 $\ell\nmid N$。按 (10) 后面的估计分别求小素数、空带及其余素数的倒数和，有

$$
\sum_{n\in I}\Lambda(n)|B_h(N-n)|
    \mathbf1_{(\forall\ell\in\mathcal U)\ \ell\nmid N-n}
    \ll \mathfrak S(N)N
          \exp\left(-\sum_{\ell\in\mathcal U}1/\ell\right).
 \tag{12}
$$

同一上界适用于 $I$ 的任意子区间，直接用非负性即可。

**固定其余因子，留下素数 $p$。** 设 $n=ap\in I$，$p>N^{1/5}$，$a$ 是至多三枚同样大素数之积，$(a,N)=1$。记 $M=N/a$。有

$$
\sum_{N/3<ap<2N/3,\ p\ {\rm prime},\ p>N^{1/5}}
 |B_h(N-ap)|\mathbf1_{(\forall\ell\in\mathcal U)\ \ell\nmid N-ap}
 \ll \frac{\mathfrak S(N)M}{L}
      \exp\left(-\sum_{\ell\in\mathcal U}1/\ell\right).
 \tag{13}
$$

将 (10) 的乘积按局部系数 $w_\ell-1$ 展开，系数绝对值至多 1。$\ell\mid N$ 在这里没有根，其他 $\ell$ 各要求一个既约剩余类。截在 $C\log L$ 个素因子以内后，模数至多 $Z^{C\log L}=M^{o(1)}$，对 $p$ 用最大前缀的 Bombieri–Vinogradov，得到 (11) 乘 $O(M/L)$ 和任意对数精度的误差。具体截断见下段。

**已筛整数的替代列。** 令 $\Phi_Z(m)=\mathbf1_{P^-(m)>Z}$，$V_Z=\prod_{\ell\le Z}(1-1/\ell)$。现令 $a$ 为一枚 $>N^{1/5}$ 且不整除 $N$ 的素数，$M=N/a\ge N^{1/5}$。将 (13) 中的 $p$ 换成整数 $m$，加权 $\Phi_Z(m)/V_Z$ 并去掉 $m>N^{1/5}$，右端换为

$$
\ll \mathfrak S(N)M\exp\left(-\sum_{\ell\in\mathcal U}1/\ell\right).
 \tag{14}
$$

对每个 $\ell\le Z$ 先禁 $m=0\bmod\ell$，若 $\ell\nmid N$ 再在另一根 $m=N/a\bmod\ell$ 赋权。两根不同，局部均值为 $1-1/\ell$ 乘 (11) 的局部因子。用整数同余计数，所有取整误差合计 $M^{o(1)}$。当 $\ell\mid N$ 时只有第一根。

**截断核查。** 对 (13)、(14)，把两个乘积分别展开至 $H_0=\lceil C\log L\rceil$ 个因子，截断前后绝对值都至多相应整数的约数个数。出现误差要求某一整数 $\omega>H_0$，$\omega$ 计不同素因子。在长度 $M$ 的变量上，只需统计 **$\le Z$ 的素因子**。为免依赖短区间约数矩，下面直接证明所需的截断误差界。

设 $w$ 只计 $\le Z$ 的不同素因子，$Q(m)$ 取 $m$ 或 $N-am$。在 $M/3<m<2M/3$ 上，每个小素数都只有一个根。若 $w(Q)=l$，取其中最小的 $\lfloor l/20\rfloor$ 个，乘积至多 $N^{1/20}$，至少有一份这样的子积。为补偿 $C_0^l$，给所有不超过 $N^{1/20}$ 的平方自由子积 $d$ 赋权 $(\max(2,C_0)^{20})^{\omega(d)}$，再乘固定常数。每个 $d$ 的整数计数为 $O(M/d)$。对应欧拉积为对数幂，故小素因子数的任意固定指数矩都至多 $M L^{O(1)}$。用 $\mathbf1_{w>H_0}\le 2^{w-H_0}$，必要时用柯西不等式处理另一个整数，便可使误差小于 $M L^{-A}$，$A$ 任意大。主项乘积的截尾也由同样的 $2^{-H_0}$ 和欧拉积控制。这里 $C$ 在给定 $A$ 后固定。此证明仅需要小素因子数的矩。

由 (13) 及 $\sum_{p>N^{1/5},p\le N}1/p\ll1$，对 $Y_2,Y_3,Y_4$ 得到 (12) 右端再除以 $L$ 的界。若有大素数同时整除 $N$，直接在原始行中用 $O(N^{4/5})$ 的总数和 $|B_h|\le L\|f\|_\infty \tau_{\rm div}(q)$ 即可。由此 (8) 的不可用情形对 (7) 足够小。$b$ 的另一个用途是，当 $j=2$ 且较小素因子超过 $D_b=\sqrt N e^{-L^{1-b}}$ 时，对该因子求倒数和只需 $O(L^{-b})$。故这条靠近平方根的窄带用 (13) 取 $\mathcal U=\varnothing$ 即可。这一项已经有 $b>c$。

### 5.1　任意剩余类的莫比乌斯估计

记 $T$ 足够大，$\mathcal L=\log T$。对 $Q\le\sqrt T e^{-\sqrt{\mathcal L}}$ 及任意 $A_0>0$，有

$$
\sum_{d\le Q}\max_{a\bmod d}\max_{v\le T}
        \left|\sum_{\substack{n\le v\\n\equiv a\bmod d}}\mu(n)\right|
      \ll_{A_0} T\mathcal L^{-A_0}.
 \tag{15}
$$

这里包括不既约类。既约类的最大式用 [Lü、Wang、Wu v1 式 (3.1)](https://arxiv.org/pdf/2610.20242v1#page=10) 所引的经典定理。设 $g=(a,d),\ d=ge$。若 $g$ 有平方因子则为零。否则写 $n=gu$，有

$$
\mu(gu)=\mu(g)\mu(u)\mathbf1_{(u,g)=1}
       =\mu(g)\sum_{\substack{s\mid u\\s\mid g^\infty}}\mu(u/s).
$$

上式后一等式逐素数检查。$u$ 落在模 $e$ 的既约类中，故只计 $(s,e)=1$，可逆掉 $s$。将最大值放大为对 $g$ 求和。

当 $s\le g e^{\sqrt{\mathcal L}}$ 时，新长度 $T'=T/(gs)$ 有 $\log T'\ge\sqrt{\mathcal L}$，且 $Q/g\le\sqrt{T'} e^{-\sqrt{\mathcal L}/2}$。对 $e$ 用既约类最大式，误差指数先取 $2A_0+10$，再用 $\sum_{g\le Q}g^{-1}\sum_{s\mid g^\infty}s^{-1}\ll\mathcal L^2$。当 $s>g e^{\sqrt{\mathcal L}}$，对 $e$ 求和的平凡界为 $O((T/(gs))\mathcal L+Q/g)$。用
$\sum_{s\mid g^\infty}s^{-1/2}\ll_\epsilon g^\epsilon$，因为除去有限个小素数，各因子 $(1-p^{-1/2})^{-1}\le p^\epsilon$。尾段第一项合计 $\ll T\mathcal L e^{-\sqrt{\mathcal L}/2}$，第二项用 $s\le T/g$ 合计 $\ll Q\sqrt T$。这就得到 (15)。

### 5.2　带空带限制的 I 型和

下列估计供素数列及合数替代列共用。令 $d\le D_b$ 且 $\Phi_Z(d)=1$，包括 $d=1$。给每个 $d$ 取支撑于 $dm\in I$ 的区间权 $w_d(m)$，上确界加总变差至多固定的 $L^{C_0}$，可吸收只依赖 $d$ 的系数。令 $\mathcal V$ 是任意一批标记带的素数并集，可空。则对任意 $A_0$，

$$
\sum_{d\le D_b}\Phi_Z(d)
 \left|\sum_{m} w_d(m)\Phi_Z(m)B_h(N-dm)
                 \mathbf1_{(\forall\ell\in\mathcal V)\ \ell\nmid N-dm}\right|
       \ll_{A_0} N L^{-A_0}.
 \tag{16}
$$

该式不需要双线性输入。

将 $\Phi_Z(m)$ 和空带限制各自按容斥截到 $C\log L$ 个因子，分别记约数为 $s$ 和 $a$。在 (6) 固定 $r\le e^{2h}$ 后，$a$ 与 $r$ 互素。写 $N-dm=ra n$。因 $\mu(an)=\mu(a)\mu(n)$ 除非 $(a,n)>1$，可以用后者，单独估计出现平方的行。例外行必有某个带素数的平方整除 $N-dm$。这样的整数总数 $\ll N e^{-L^\alpha}$。所有重数和绝对系数只需固定次的 $\tau_{\rm div}(dm)$、$\tau_{\rm div}(N-dm)$ 及对数幂，故由柯西不等式和普通约数矩得到任意对数精度。截断的容斥误差同样先按 $dm$ 合并，再用 $\mathbf1_{\omega>C\log L}\le 2^{\omega-C\log L}$ 和普通约数矩控制。这一步积分或求和的范围是整个中央整数区间。

固定 $r,a$ 后，由 $s\mid m$ 得 $ra n\equiv N\bmod ds$。令 $g=(ra,ds)$，非空必须 $g\mid N$，带中素数均不整除 $N$，所以 $g\mid r$。允许固定 $g$ 后放大求和范围。这时 $n$ 属于模 $ds/g$ 的单个剩余类，未要求既约。给定 $g$ 后，该模数恢复 $ds$，由于 $P^-(d)>Z$ 且 $s$ 的所有素因子至多 $Z$，它唯一恢复 $d,s$。于是对 $d,s$ 求和后可以直接用 (15)，权 $w_d$ 经分部求和只损失 $O(L^{C_0})$。

确实，$T=N/(ra)$，$s,a\le\exp(O(\sqrt L\log L))$，$r\le\exp(2L^\tau)$。由 $1-b>1/2$，

$$
ds/g\le \sqrt N\exp(-L^{1-b}+O(\sqrt L\log L))
                \le\sqrt T e^{-\sqrt{\log T}} .
$$

最后 $\sum_{a}1/a\le\prod_{\ell\in\mathcal V}(1+1/\ell)\ll L$，$\sum_{r\le e^{2h}}\tau_{\rm div}(r)/r\ll (1+h)^2$。计入 $g$ 的选择、$h\|f\|_\infty$ 及变差的代价仍为固定对数幂，(15) 的精度可以任意提高，证明 (16)。固定一个精确的命中与空带情形时，将命中写成 1 减空带，对 (16) 只多用至多 $2^{J_0}$ 次。

## 6　双线性项如何提取命中因子

本节只在可用情形上使用 KC。下面的参数顺序是为防止将未知的 $k$ 依赖算进需要预先选择的精度。

### 6.1　矩形和系数条件

取 $\zeta=1/2,\ \iota=(1-2\theta_2)/4,\ \varrho=1/2$。有 $\theta_2<\zeta<1$ 和 $\theta_2+\iota<\varrho<1-\theta_2$，故 KC 中 $z=Z$。在中央区域 $N/3<mn<2N/3$ 取两变量均不小于 $N^{1/5}$ 的部分，在端点附近允许固定倍数。分成乘法矩形，使其尺度 $M_1,M_2$ 均至少 $N^{1/6}$，乘积位于 $[N/40,N]$，每个矩形内所有 $mn\le(1-1/40)N$。用相对宽度 $L^{-B}$ 的网格可实现，$B$ 是所需精度决定的固定大数。穿过乘积端点的盒在 $O(NL^{-B}+1)$ 长度的整数带内。用两次柯西不等式和固定次约数矩，乘积与补数上的任意这里所用固定次约数权只造成 $O(N L^{C-B/2})$ 的损失，其中 $C$ 与 $k$ 无关。取足够大的 $B$。其余矩形共 $O(L^{2B+2})$ 个，网格端点可取整纳入 KC 的半开区间。

设两个系数 $\gamma(m),\xi(n)$ 分别支撑在这两个区间，点值至多固定对数幂，$(mn,N)=1$，$P^-(m)>Z$。对第一列还要求对任意给定正数 $A_0,A_1$、$q\le L^{A_0}$、模 $q$ 的任意特征 $\chi$、$|t|\le L^{A_1}$ 和任意子区间 $K\subset(M_1,2M_1]$，有

$$
\left|\sum_{m\in K}\gamma(m)\chi(m)m^{it}\right|
        \ll_{A_0,A_1,A_2} M_1 L^{-A_2}
                       \quad\text{对每个固定 }A_2.
 \tag{17}
$$

另一个 KC 条件涉及模 $N\kappa'$、$\kappa'\le L^{A_0}$ 的非主特征，作用在首个带的素数上。在 H 下用显式公式的素数定理误差 $O(\sqrt Y\log^2(N\kappa'Y))$，分部求和去掉对数并加上上述频率。因物理尺度 $Y\ge e^{L^\alpha}/2$，足够支付任意固定对数精度。这里的 $\kappa'$ 与 (2) 的 $\kappa$ 无关。

### 6.2　每个合格整数只分摊一票

固定一份精确命中情形。从中按贪心法选 $k$ 个相隔至少三条下标的命中带。其参数 $\lambda_i$ 依次至少八倍，满足 KC 的七倍条件，最小值超过任意固定倍的 $\log L$，最大值不超过 $L^{\theta_2}$。用 $\mathcal A$ 记从各选中带各取一枚素数的乘积集合。若 $q=N-mn$，先排除有标记带素数平方整除 $q$ 的情形。每个这样的平方代价如 §5.2。令 $\nu_i(y)$ 计第 $i$ 个选中带内整除 $y$ 的不同素数，$J(y)$ 指示未选中的所有带恰有指定的命中情形。定义

$$
c(y)=(-1)^k B_h(y)\,J(y)\prod_{i=1}^k(1+\nu_i(y))^{-1}.
$$

则此情形的带权值恰为

$$
B_h(q)\mathbf1_{\rm 指定情形}(q)
                =\sum_{\substack{a\in\mathcal A\\a\mid q}} c(q/a).
 \tag{18}
$$

因为每枚抽走的带素数都超过 $e^{2h}$，不会出现在 (6) 的 $r$ 中，抽走一枚只改一次莫比乌斯符号。未选各带的命中状态不变，每个合法选择的分母恰好为选择总个数。恢复平方行时等式两端的总误差仍可由约数矩与稀少行数控制。右端至多有 $\tau_{\rm div}(q)$ 个选择，不用 $\tau_{\rm div}(q)^k$。

KC 要求自由列逐点不超过 1。将 $\tau_{\rm div}(y)>L^P$ 的项删去，$P$ 为足够大的固定常数。对每个被删的 $y\mid q$ 有 $\tau_{\rm div}(q)>L^P$，按 $q$ 合并，取普通高一阶约数矩即可付任意预定损失。其余系数除以 $(1+\|f\|_\infty)L^{P+1}$。KC 还带归一化 $\prod_i(\sum_{\ell\in\mathcal P_i}1/\ell)$，该量为 $O_k(1)$，乘回即可。

于是可用情形上 $\sum\gamma(m)\xi(n) B_h(N-mn)$ 的总和可小于 $N$ 的任意给定负对数幂倍数。先定该目标及网格 $B$、截点 $P$ 和两边的系数幂次，再按这些固定损失及至多 $L$ 个情形选择 KC 精度，最后固定足够大的 $k$。增加 $k$ 不增加要预付的对数幂。§4 的不可用情形计数至多新增固定的 $(1+\log L)^{3k}$，可由 $c_1>c$ 吸收。

### 7.1　素数

先以 $\Lambda(n)$ 作源列，目标精度为 $O(\mathfrak S(N) N L^{-c})$，对 $I$ 的每个子区间一致。由 (12) 只需在可用情形上处理。可以先乘 $\Phi_Z(n)$，只去掉少量素数幂。令 $U_0=V_0=N^{1/5}$。星号表示狄利克雷卷积，在 $n\in I$ 有

$$
\Lambda=\mu_{\le U_0}*\log
       -\mu_{\le U_0}*\Lambda_{\le V_0}*1
       +\mu_{>U_0}*(1*\Lambda_{>V_0}).
 \tag{19}
$$

这是 $\Lambda=\mu*\log$ 和 $\log=1*\Lambda$ 的直接展开，$\Lambda_{\le V_0}(n)=0$。前两项取短侧 $d\le N^{2/5}$，系数及变差至多固定对数幂，因 $\sum_{a\mid d}\Lambda(a)=\log d$。$\Phi_Z$ 可按两侧分别施加，所以 (16) 适用。逐个情形在 (16) 中展开后总次数至多 $L^2$。

第三项两侧都超过 $N^{1/5}$，取 $\gamma(m)=\mu(m)\Phi_Z(m)$，另一列为 $\Phi_Z(n)(1*\Lambda_{>V_0})(n)$，其模至多 $L$。两列均另限于与 $N$ 互素。这只遗漏与 $N$ 有公用素数 $>Z$ 的乘积，整数个数 $\ll NL/Z$，用普通约数矩可忽略。对 (17)，先用

$$
\mu(m)\Phi_Z(m)=\sum_{\substack{s\mid m\\P^+(s)\le Z}}\mu(m/s)
$$

并允许 $s=1$。当 $s\le\sqrt{M_1}$，使用小模数的莫比乌斯 Siegel–Walfisz 估计和分部求和，$\sum 1/s\ll\log Z$。对非本原特征亦可用 (15) 在模 $q$ 的至多 $q$ 个剩余类上分别估计。$s>\sqrt{M_1}$ 时直接估算，因

$$
\sum_{\substack{s>\sqrt{M_1}\\P^+(s)\le Z}}\frac1s
 \le M_1^{-1/(2\log Z)}
    \prod_{\ell\le Z}(1-\ell^{-1+1/\log Z})^{-1}
 \ll L^{O(1)}e^{-c_2\sqrt L},
$$

其中 $c_2>0$ 固定。与 $N$ 互素限制只去掉 $\ll M_1L/Z$ 项。这证明 (17)，于是 §6 完成 $\Lambda$ 列。去掉素数幂并按 $1/\log n$ 分部求和，得到 (7) 的第一层。

### 7.2　纯合数源列

对 $j=2,3,4$ 使用有序素数组再除以 $j!$。含重复的整数共 $O(N^{4/5})$，按 $N^{o(1)}$ 付 (6) 的权即可。将每枚素因子按是否 $\le D_b$ 分两类。无一枚在此界内时，三、四因子不可能，二因子已在 §4.2 处理。对余下的每种固定位置安排，选第一个小于等于 $D_b$ 的位置作 $d$，其余 $j-1$ 个位置乘积为 $m$。每个位置的允许范围都是固定于给定 $N$ 的区间 $I_i\subset(N^{1/5},N]$。令 $a(m)$ 计组成 $m$ 的有序素数组，可先允许重复。定义 $\rho$ 使

$$
\int_K\rho(x)\,dx=
 \int_{\substack{x_i\in I_i\ (1\le i\le j-1)\\ \prod x_i\in K}}
                  \prod_{i=1}^{j-1}\frac{dx_i}{\log x_i}.
 \tag{20}
$$

这里的位置仅指留在 $m$ 内的那些。固定前 $j-2$ 个位置，令其乘积为 $v$，最后一维的密度为 $\mathbf1_{x/v\in I_{j-1}}/(v\log(x/v))$。故 $\|\rho\|_\infty+\operatorname{Var}(\rho)\ll1/L$，因为其余每个积分 $\int dx_i/(x_i\log x_i)$ 有界。约定指标外密度为零。

在可用情形上，§6 允许把 $a(m)$ 替换为 $\rho(m)\Phi_Z(m)/V_Z$。具体地，取

$$
\gamma(m)=\big(a(m)-\rho(m)\Phi_Z(m)/V_Z\big)\mathbf1_{(m,N)=1},
 \quad \xi(d)=\mathbf1_{d\text{ 是所选位置的素数},\ (d,N)=1}.
 \tag{21}
$$

两列的上确界为固定对数幂，非零 $m$ 均有 $P^-(m)>Z$。互素限制如 §7.1 处理。对 (17) 分两部分检查。

* 在 $a(m)$ 中，逐枚素数使用小模数素数定理。非主特征时，固定其他位置后最后一枚给任意对数节省。主特征时，连续项由 (20) 给出。每次替换后固定其余变量，所留区间的上限至多 $2M_1/v$，只要有贡献则该尺度至少为 $N^{1/5}$。其余因子的倒数和或积分均有界。频率的固定对数代价由分部求和吸收。
* 在替代列中，把 $\Phi_Z$ 展开至 $C\log L$ 个因子，误差如 §4.2，整数尺度至少 $N^{1/6}$。若 $q\le L^{A_0}$，可先只在 $(m,q)=1$ 上求和，展开时仅筛 $\ell\nmid q$。非主特征每个整周期和为零，主特征的均值为 $\varphi(q)/q$。后一均值乘 $\prod_{\ell\le Z,\,\ell\nmid q}(1-1/\ell)$ 恰为 $V_Z$。所有取整及周期误差至多 $qZ^{O(\log L)}=N^{o(1)}$。再用 $\rho$ 的变差及分部求和加上频率。主特征给出与前项相同的 $\int_K\rho(x)x^{it}dx$，故 (17) 成立。

使用小矩形只是为了在差列上调用 KC，完成后恢复到原来的整个乘积区间。对真实列的不可用情形用 (13)，替代列用 (14) 及 $\|\rho\|_\infty\ll1/L$，两次都只在已恢复的原区间作绝对估计，按 $d$ 的倒数和付常数。最后替代列在整个区间上的带号和由 (16) 直接处理，取 $\mathcal V=\varnothing$，$w_d$ 含 $\rho/V_Z$ 及所选素数指标。由此得到其余各层的 (7)。证明完毕。

## 8　核验及仍然缺少的部分

程序的 44、56 两档分别给出 (2) 的有理包围。另作以下不依赖浮点相消的检查。

* 对 $1\le q\le30000$ 共 313925 个约数核对 (9)。把每个 $\log p$ 作为独立标签检查完整莫比乌斯求和，素数幂只保留底素数的一份。
* 在 $224,352,8400,8402,8398,29998$ 上逐行查 $2\sum_{q\ {\rm prime}}2187\mathcal D(N-q)=1249S-3125J$，求和仍限于 $I$。每个偶数取 $D=2,13,71,199$，分别先按 $q$ 及先按 $m$ 枚举，比较补全、扣小模数、只留两合数后每个对数标签的整数系数。另按 $r\le9$ 检查余因子的拆分。这里用有限截点测试分组，不应用 (3) 的渐近误差。
* 89938 次检查 (19) 的三项合成，171600 次检查 (15) 的剩余类约分，11485 个有解行项检查 (16) 的变换。在七条离散带上每条给两枚素数，用两带和三带提取核对 45056 次选取的总票数。取离散权只在 $r=2,3,4$ 分别给 $11,-7,19$，并在第一个含 5 的带只命中 5。对 $q=2\cdot5^2$，(6) 的离散对应物为零。若在 (18) 不扣除带素数平方，取一带时右边却为 $11/2$。这给出修正项的回归样例。

Lean核对合数判定、互补列的拆分、不同素因子交替差分与乘积、分摊票数、局部均值、参数及门槛的有限比较。涉及素数分布、抽取标记的解析输入和渐近误差的推导仍在纸面。未将 (4) 的前提写成已经由本轮核实的外部结论。

**剩余问题。** 即便采用 (4)，中间仍有

$$
\sqrt N e^{-\sqrt{\log N}}<m<
                 (2N/3)\exp(-(\log N)^{.49}).
$$

该区间在对数份额上界趋于 1。取 $h$ 为固定倍的 $\log N$ 时，§4 的标记带已不再位于余因子之上，(18) 的逐项符号关系失去依据。也不能把 (3) 的 $O(1/L)$ 看成足以直接证明 $T_0<d$。这两处界限决定了本篇未能排除孤立的越线点。
