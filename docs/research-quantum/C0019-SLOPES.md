# C0019　每个偶数的原行在邻近有理斜率上的真素数分布

整理　**Le Cao**　·　[首页](../../README.md) · [总索引](../README.md) · [D109　五次方根筛与奇偶性](../five-research/D.md)

2026-12-30 · [档案](../conjectures/C0019.md) · [索引](../conjectures/README.md) · 复算 · 有限引理 · [记录](../worklog/2026-12-26-rough-parity.md)

取过筛行 $q$，原来的待查数是 $N-q$。现在看 $bN-aq$。把它除以 $b$，实数位置可离 $N-q$ 很近。还可指定 $a\equiv b\bmod d$，使 $bN-aq\equiv b(N-q)\bmod d$。这样的整数检验有很多个，能对**同一个** $q$ 合起来计数。下文将[反射真素数比较](C0019-VAUGHAN.md)接到这件事上，处理的是每个偶数内部的行，没有取邻近偶数的平均。

## 1　结论

使用[项目零点输入](C0019-LEAN.md)和[二阶矩 §2 的预印本矩阵输入](C0019-OPERATOR.md)。令 $N$ 为充分大的偶数，$L=\log N$，取

$$
\mathcal R_N=\{N/3<q<2N/3:(q,N)=1,\ P^-(q)>N^{1/5}\},\quad
  \mathfrak S(N)=
    \prod_{p\mid N}\frac p{p-1}
    \prod_{p\nmid N}\left(1-\frac{1}{(p-1)^2}\right).
    \tag{1}
$$

原题有 $N-q$ 为素数的行若 $(q,N)>1$，则 $N-q\mid N$，只能是 $q=N/2$。可单列这一行。

给定任意固定 $A,B,H\ge1$。可取固定整数 $K\ge2,\ s_1,\ldots,s_K,\nu$，使以下结论成立。取任一素数 $L^\nu\le b\le2L^\nu$。定义

$$
\begin{aligned}
  \mathcal A_b&=\{a=p_1\cdots p_K:
       L^{s_i}<p_i\le L^{2s_i},\ p_i\in\mathbb P,\ (a,bN)=1\},\\
  \mathcal A(J;c,d)&=\{a\in\mathcal A_b\cap J:a\equiv c\bmod d\},
            \qquad M(J;c,d)=\#\mathcal A(J;c,d).
 \end{aligned}
 \tag{2}
$$

允许 $J\subset[7b/8,9b/8]$ 为任意长度至少 $b L^{-B}$ 的区间，$1\le d\le L^H,\ (c,d)=1$。则

$$
M(J;c,d)\asymp \frac{|J|}{\varphi(d)\log L}.
        \tag{3}
$$

**对每个固定的 $N,b$**，在 $\mathcal R_N$ 内去掉 $O(N L^{-A})$ 行后，对剩余的每个 $q$ 和所有上述 $J,c,d$ 同时有

$$
\boxed{\displaystyle
 \frac{1}{M(J;c,d)}
      \sum_{a\in\mathcal A(J;c,d)}\vartheta(bN-aq)
      =\mathfrak S(N)\,
         \mathbf1_{(bN-cq,d)=1}
         \prod_{\substack{p\mid d\\p\nmid N}}\frac{p-1}{p-2}
            +O(L^{-A}),}
          \tag{4}
$$

其中 $\vartheta(t)=\log t$ 对素数 $t$ 成立，在其余整数取 0。可把各行的 $J,c,d$ 选成依赖原来 $N-q$ 是否素数以及 $q$ 的全部分解信息的函数。所去掉的行允许依赖 $b$。$N$ 偶保证乘积内没有零分母。

当 $c=b$ 且 $N-q$ 为素数，指示因子必为 1。取 $J=[b,b+b L^{-B}]$，则每行中

$$
\left|\frac{bN-aq}{b}-(N-q)\right|\le q L^{-B}.
      \tag{5}
$$

这些素数彼此不同，都在 $[bN/8,7bN/8]$，个数由 (4) 给出，换成无权计数只须除以 $\log(bN)$ 并承受 $1+O(1/L)$ 的相对误差。**没有取 $a=b$。** 这里 $a$ 是合数，$b$ 是素数。纵然取到 $a=b$，得到的也是 $b(N-q)$，绝不能在该点把真素数指标当成原来的指标。

## 2　段数和小模数

取 $F=10(A+B+H+10)$。对[反射真素数比较 (1)](C0019-VAUGHAN.md)取精度 $10F$、$\delta=1/8$，得到 $B_0,K,C_0$。令

$$
T=L^{30F},\quad w=L^{B_*},\quad B_*>B_0+30F+2,\quad
  s_1>1000(F+B_*+C_0),\quad s_{i+1}=16s_i,\quad
  \nu=\tfrac32\sum_i s_i ,
         \tag{6}
$$

$s_1$ 为偶整数。$b$ 的范围由 Bertrand 定理可取。目标换成 $bN$ 后，$\log(bN)=L+O(\log L)$。以 $s_i\log L$ 为各段下端的对数，满足[二阶矩 (1)](C0019-OPERATOR.md)的全部约束。$w$ 在允许范围内且小于最小段的下端，$b>w$。每个 $q\in\mathcal R_N$ 与 $bN$ 互素。

这里和以下各处，区间端点取舍不影响估计。对长度至少 $b L^{-B}/2$ 的 $J$、任意 $m\le T L^H$ 和单位类 $u\bmod m$，有

$$
\#\{a\in\mathcal A_b\cap J:a\equiv u\bmod m\}
      =\frac{\mathcal L(J)}{\varphi(m)}(1+O(L^{-100F})),\quad
 \mathcal L(J)=\sum_{P}\int_{J/P}\frac{dt}{\log t}
              \asymp |J|/\log L ,
           \tag{7}
$$

其中 $P$ 取前 $K-1$ 段的积且 $(P,bN)=1$。确实，$b/P$ 在 $[L^{1.4s_K}, L^{1.6s_K}]$ 中，因 $\sum_{i<K}s_i<s_K/15$。所以 $J/P$ 完全落在最后一段。对 $t$ 在该区间，算术级数中的素数计数误差为 $O(t^{3/4}\log^2(2mt))$，由[主弧 (10)](C0019-ARCS.md)及特征正交得。主特征同样精度来自对 $\zeta(s)$ 先消去 $s=1$ 的极点，在 Perron 移线时加回该处主项。具体可对 $(s-1)\zeta(s)/(s+1)$ 应用同一圆盘论证，部分求和给多项式增长，中心的对数有界。去掉最后一段中整除 $bN$ 的素数再付 $O(L)$。上述误差相对于 $|J|/(P\varphi(m)\log L)$ 为 $O(L^{-100F})$，由 (6) 保证。最后 $\sum_P1/P\asymp_K1$，因为每段调和和趋于 $\log2$，删整除 $bN$ 的素数代价 $O(L/L^{s_1})$。这证明 (7) 和 (3)。

## 3　模型在固定行上的均方偏差

写 $P_w=\prod_{p\le w}p,\ W_w=P_w/\varphi(P_w)$，$D=(P_w,Nd)$。令 $\alpha$ 为 (2) 指定的 $M=M(J;c,d)$ 个乘数在模 $P_w$ 上的概率分布。$\beta$ 是模 $P_w$ 的单位中满足 $u\equiv c\bmod (P_w,d)$ 的均匀概率分布。写

$$
G_\alpha(q)=\mathbb E_{a\sim\alpha}
            W_w\mathbf1_{(bN-aq,P_w)=1},\qquad
   G_\beta(q)=\mathbb E_{u\sim\beta}
            W_w\mathbf1_{(bN-uq,P_w)=1}.
            \tag{8}
$$

$G_\beta$ 可逐素数求出。若 $q\in\mathcal R_N$，$p\le w$ 时 $p\nmid q$。在 $p\mid d$ 时 $u$ 的余数固定，在 $p\nmid d$ 时 $u$ 均匀遍历非零余数。对 $p\nmid Nd$ 恰排除一类，对 $p\mid N,\ p\nmid d$ 不排除任何类。故

$$
G_\beta(q)
     =W_w\mathbf1_{(bN-cq,d)=1}
          \prod_{\substack{p\le w\\p\nmid Nd}}\left(1-\frac1{p-1}\right)
     = \mathfrak S(N)\mathbf1_{(bN-cq,d)=1}
          \prod_{\substack{p\mid d\\p\nmid N}}\frac{p-1}{p-2}
                  +O(L^{-10F}).
          \tag{9}
$$

补齐奇异级数用尾积 $1+O(L/w)$ 及 $W_w\ll\log L$。均方比较时先让 $q$ 遍历所有整数，保留 (8) 的 $G_\beta$，此时不使用 (9)。

**完整周期上的恒等式。** 令 $c_r(x)=\sum_{v\in U_r}e(vx/r)$ 为 Ramanujan 和，$U_r=(\mathbb Z/r\mathbb Z)^\times$。则有

$$
\begin{aligned}
 \mathbb E_{q\bmod P_w}|G_\alpha(q)-G_\beta(q)|^2
    &=\frac{D}{\varphi(D)}
        \sum_{r\mid P_w/D}\frac{1}{\varphi(r)^2}
          \left(\frac{1}{M^2}
               \sum_{a,a'\in\mathcal A(J;c,d)}c_r(a-a')
                       -\frac1{\varphi(r)}\right).
 \end{aligned}
 \tag{10}
$$

每个括号非负。为证明它，将 $q$ 的模 $p$ 平均归一为 1。在素数 $p\le w$ 对固定 $u$ 的局部函数为
$\frac{p}{p-1}\mathbf1_{q\not\equiv bN u^{-1}\bmod p}$。
其常数频率系数为 1，非零频率 $v$ 的系数为
$-e(-vbNu^{-1}/p)/(p-1)$。在 $p\mid D$ 时，排除的余数不随乘数变化，故平方和只给出 $p/(p-1)$。余下坐标按非零频率的素数支撑积 $r$ 分组。重排列单位频率去掉可逆常数 $-bN$ 和 CRT 系数。$\beta$ 在这些坐标均匀，因此括号正是

$$
\sum_{v\in U_r}
            \left|\frac1M\sum_a e(va^{-1}/r)
                        -\frac{\mu(r)}{\varphi(r)}\right|^2 .
           \tag{11}
$$

展开时 $\sum_v e(va^{-1}/r)=\mu(r)$，且
$c_r(a^{-1}-a'^{-1})=c_r(a-a')$，因为两种差相差一个单位乘数。Parseval 给出 (10)。$r=1$ 处括号为零。

**小 $r$。** 当 $r\le T$，$(r,d)=1$，对 $rd,d$ 用 (7)。在每个单位类上，给定 $c\bmod d$ 后模 $r$ 的概率为
$\varphi(r)^{-1}(1+O(L^{-100F}))$。因此 (11) 为 $O(\varphi(r)L^{-200F})$，总贡献 $\ll L^{-100F}$。

**大 $r$。** 先去掉负项。对角 $a=a'$ 总贡献至多 $W_w/M$，因为 $\sum_{r\mid m}1/\varphi(r)=m/\varphi(m)$ 对平方自由 $m$ 成立。对 $a\ne a'$，令 $m=|a-a'|$。由平方自由性 $|c_r(m)|\le(r,m)$，从而

$$
\begin{aligned}
     \sum_{\substack{r\mid P_w/D\\r>T}}\frac{|c_r(m)|}{\varphi(r)^2}
       &\le T^{-1/2}\prod_{p\le w}
          \left(1+\frac{\sqrt p\,(p,m)}{(p-1)^2}\right)\\
       &\ll_\epsilon T^{-1/2}m^\epsilon.
 \end{aligned}
 \tag{12}
$$

$p\nmid m$ 部分的积有界，$p\mid m$ 的额外因子为 $1+O(p^{-1/2})$，除有限个素数外至多 $p^\epsilon$。因 $m\le 2L^\nu$ 且 $\nu$ 固定，可取 $\epsilon=1/(\nu+1)$。用 $D/\varphi(D)\le W_w$ 和 (3)、(6) 得

$$
\mathbb E_{q\bmod P_w}|G_\alpha(q)-G_\beta(q)|^2
              \ll L^{-12F}.
           \tag{13}
$$

这里通过乘数差估计所有大模数，没有假定一段只有对数幂长度的素数在远大于它的模数上均匀。

## 4　从周期到实际区间

$P_w$ 可比 $N$ 大很多。为将 (13) 用于 $q\in I=(N/3,2N/3)$，对两个固定单位 $u,v$ 分析两枚局部指示的积。在每个 $p\le w$ 至多排除两个余数。对所有素数的排除事件用相邻的奇偶两层容斥，层数为 $\lfloor\log L\rfloor$ 及下一层。完整周期的尾误差由

$$
\frac{(\sum_{p\le w}2/p)^j}{j!}
                \ll_G L^{-G}\qquad (j=\lfloor\log L\rfloor)
            \tag{14}
$$

控制，$G$ 可为任意固定常数。因为 $\sum_{p\le w}1/p=O(\log\log L)$。具体到整数区间，每个交集按中国剩余定理展开后每个余类的整点误差至多 1，模数与余类总开销至多 $(2w+1)^{j+2}=N^{o(1)}$。乘 $W_w^2$ 后精度仍足够。以 $\alpha,\beta$ 各自的独立两次抽样与交叉抽样展开平方，得到

$$
\sum_{q\in I\cap\mathbb Z}|G_\alpha(q)-G_\beta(q)|^2
                   \ll N L^{-12F}.
             \tag{15}
$$

这一步对两乘数相同及它们在个别素数上相同的情形都有效。

## 5　各区间同时成立

对 $c,d$ 的条件用模 $d$ 特征正交表示，每个特征都可作为逐素数乘积权，系数绝对值之和为 1。对 $q\in\mathcal R_N$ 取 $h=q$，$I_h=qJ$，则 $I_h\subset[bN/8,7bN/8]$。由[真素数比较 (1)](C0019-VAUGHAN.md)得

$$
\sum_{q\in\mathcal R_N}\sup_J
    \left|\sum_{a\in\mathcal A(J;c,d)}
                 (\vartheta(bN-aq)-\Lambda_w(bN-aq))\right|
                   \ll bN L^{-10F}.
            \tag{16}
$$

按 (3) 归一，再用 Markov 和对 $c,d$ 的并集界，超过 $L^{-A}$ 的行数至多 $O(NL^{-10F+B+3H+A+1})$。余下只需将 (15) 对各区间同时使用。

在 $[7b/8,9b/8]$ 内取步长至多 $b L^{-F}$ 的等距网格，点数 $O(L^F)$，含两端。先取所有网格端点、长度至少 $b L^{-B}/2$ 的区间。由 (15) 及并集界，对某组 $J,c,d$ 偏离超过 $L^{-A}$ 的行数至多 $O(NL^{-12F+2A+2F+2H})$。将任意 $J$ 调到网格时，变动不超过 $O(1+bL^{-F})$ 个整数，因 (3) 及 $W_w\ll\log L$，$G_\alpha$ 的变动至多
$O(L^{-F+B+H}(\log L)^2)=O(L^{-A})$，$G_\beta$ 不变。两处坏行数都为 $O(NL^{-A})$，用 (9) 即得 (4)。

## 6　若原行越线，能强制什么

取 $A\ge6$、$d=1$。$C_j$ 为原题第 $j$ 层真素数行数，$U=\mathfrak S(N)N/(3L^2)$。用同一组 $a$，记

$$
D_j=\frac{1}{M(J;0,1)}
           \sum_{a\in\mathcal A(J;0,1)}
           \#\{q\in\mathcal R_N:\Omega(q)=j,\ bN-aq\in\mathbb P\}.
           \tag{17}
$$

由[四层行质量](C0019-COMPOSITE.md)、(4) 与 $\log(bN-aq)=L+O(\log L)$，有

$$
D_j=(b_j(5)+o(1))U,\qquad j=1,2,3,4.
             \tag{18}
$$

去掉 $(q,N)>1$ 的粗数行至多 $O(N^{4/5}L)$，忽略的 $O(NL^{-A})$ 行在无权平均中每行至多计 1。此处的平均**包含原来未命中素数的行**。如果只取原命中的行，(4) 也有效，平均命中数为
$(1+O(\log L/L))\mathfrak S(N)C_j/L+O(NL^{-A}+1)$，这是同一批行上的交叉计数。

结合[二因子必要条件 (2)](C0019-SEMIPRIME.md)，额外采用那里列明的分布定理，若 $3125J(N)>1249S(N)$，则对所有允许的乘数区间，均有

$$
C_2>1.07910\,D_2,\qquad
         C_1+C_3<.73415\,(D_1+D_3).
             \tag{19}
$$

这里 $J(N)$ 是原题的带号行数，和乘数区间 $J$ 不同。进一步，每个满足 (4) 的二因子原行都可以有很多其他斜率的素数搭档。**(19) 没有排除两项同时发生。** 即使有理斜率和有限同余都很接近，函数 $\mathbf1_{\mathbb P}$ 不具备将 (4) 传给原行所需的连续性。

## 7　小样例

脚本取 $b=1447$，两段分别是 $[11,29],[31,167]$ 内的素数，限 $7b/8\le a\le9b/8,\ (a,bN)=1$，取 $w=7$。在 $1\le d\le7$ 的全部单位类上，将模 210 的逐点平均与 (10) 的乘数差公式按有理数比较。表中能量是各组 (10) 的和。另对原区间内 $(q,N)=1,\ P^-(q)>\max(7,N^{1/5})$ 的行检查实际素数及同余传递。末列是同时命中 $N-q$ 与 $bN-aq$ 的有序 $(q,a)$ 数。

| $N$ | 乘数数 | 局部组数 | 能量为零的组数 | 总能量 | 过筛行 | 原命中 | 原二因子命中 | 变斜率命中 | 同时命中 |
|---|---|---|---|---|---|---|---|---|---|
| 352 | 18 | 18 | 0 | $962670341/351267840$ | 23 | 3 | 1 | 59 | 11 |
| 446 | 22 | 18 | 0 | $70604405/31223808$ | 34 | 6 | 4 | 86 | 13 |
| 2184 | 17 | 18 | 4 | $569188429/256354560$ | 154 | 77 | 22 | 698 | 370 |
| 4096 | 22 | 18 | 0 | $70604405/31223808$ | 312 | 55 | 25 | 698 | 136 |
| 16384 | 22 | 18 | 0 | $70604405/31223808$ | 1248 | 193 | 85 | 2493 | 418 |
| 30030 | 13 | 18 | 18 | 0 | 1920 | 1032 | 451 | 8283 | 4417 |
| 65536 | 22 | 18 | 0 | $70604405/31223808$ | 4992 | 664 | 316 | 9210 | 1404 |

此表另加了 $P^-(q)>7$，因此小例的原命中数只针对本表的子集。$30030$ 含有全部模型素数，其模型对所有允许乘数相同。有限检查没有使用渐近段长，也没有将其中任一目标作为 (4) 的起始范围。Lean验证相位差、居中平方和、尾项、归一化与去例外等 17 个有限引理。预印本的算子界、零点输入以及全篇的渐近传递仍需按纸面证明另审。
