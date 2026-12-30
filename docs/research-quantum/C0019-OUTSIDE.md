# C0019　只隐藏一段素因子，公开其余全部因子后的奇偶偏差

整理　**Le Cao**　·　[首页](../../README.md) · [总索引](../README.md) · [D115　五次方根筛与奇偶性](../five-research/D.md)

2026-12-30 · [档案](../conjectures/C0019.md) · [索引](../conjectures/README.md) · 复算 · 有限引理 · [记录](../worklog/2026-12-26-rough-parity.md)

固定一个充分大的偶数 $N$。从中减去中央区间里的每枚素数，所得为 $q$。在 $q$ 的素因子中，**只隐藏落在 $(y,z]$ 中的那些，其余因子连同重数全部公开**。按公开结果完全相同分组，每组分别判断哪个符号占优。下文给出逐个 $N$ 的条件性上界与同幂次下界。只要 $\log z/\log y$ 趋于无穷，最优判断在整张表中答对的比例也趋于一半。允许先筛掉带小素因子的行。

这个结果说明了[全表抵消](C0019-QUOTIENT.md)在什么细分下仍然存在。它也暴露出原题的困难。没有隐藏因子的行在这种分组下全是单独一组，全部都可以判断对。**原第五根筛留下的行正好都没有这种隐藏因子。**

## 1　条件、上界与下界

上界采用[余商分组 §2–3](C0019-QUOTIENT.md)的两项输入，即 [OpenAI 第 003 组的狄利克雷无零区陈述](https://github.com/openai/math/blob/0364b3e06d1c3b91010358658966a9ae79491f15/lean/OAI/NumberTheory/DirichletL/Nonvanishing.lean#L18-L26)和 [Hughes 预印本引理 26、27 在压缩范数证明中的界](https://arxiv.org/pdf/2612.15815#page=26)。实际调用前篇 (6) 的带号余类和与 (8) 的乘数带真素数比较。下界和总人数只用经典分布与筛法。

令 $I=(N/3,2N/3),\,L=\log N,\,\ell=\log L$。固定 $0<\rho<1/2,\ C\ge1$，有足够大的常数 $C_0$，以下一致允许

$$
1\le x\le y,\qquad L^{C_0}\le y\le z\le\exp(L^\rho),
 \qquad s=\frac{\log z}{\log y}\ge1 .
 \tag{1}
$$

记 $P^-(1)=\infty,\ P^+(1)=1$，$\lambda(q)=(-1)^{\Omega(q)}$。定义

$$
\begin{aligned}
 \mathcal Q_x&=\{q\in I:N-q\in\mathbb P,\ P^-(q)>x\},
 &S_x&=\#\mathcal Q_x,\qquad
 \beta_x=\prod_{\substack{p\le x\\p\nmid N}}\left(1-\frac1{p-1}\right),\\
 u(q)&=\prod_{\substack{p^j\parallel q\\y<p\le z}}p^j,
 &b(q)&=q/u(q).
 \end{aligned}\tag{2}
$$

$N$ 偶保证 $\beta_x>0$。$p^j\parallel q$ 表示恰好整除到这一次幂。逐个公开值 $b$ 可另选一个小模数 $m$，不同余类再各取任意区间 $J\subset I$。记

$$
\begin{aligned}
 D_0&=\sum_{b\ge1}
      \left|\sum_{\substack{q\in\mathcal Q_x\\ b(q)=b}}\lambda(q)\right|,\\
 D_*&=\sum_{b\ge1}\ \max_{1\le m\le L^C}
    \sum_{a\bmod m}\ \sup_{J\subset I}
      \left|\sum_{\substack{q\in\mathcal Q_x\cap J\\ b(q)=b,\ q\equiv a\bmod m}}
                     \lambda(q)\right| .
 \end{aligned}\tag{3}
$$

则存在固定常数 $C_1$，对每个充分大的偶数有

$$
\boxed{\displaystyle
  S_x\sim\frac{N\beta_x}{3L},\qquad
  \frac{1+o(1)}{s}\, S_x\ \le D_0\le D_*
       \ll_{C,\rho} S_x\,\frac{(1+\log s)^{C_1}}{s}.}
 \tag{4}
$$

左端不等式只指存在一致趋零的相对误差。特别地，给定任意 $\epsilon>0$，$D_*/S_x\ll_{\epsilon,C,\rho}s^{-1+\epsilon}$。即使 $s$ 增长非常慢，也不加任何依赖 $\ell$ 的乘数。

每一组都选组内人数多的符号作为答案，合计正确率为 $(1+D_0/S_x)/2$。固定 $\eta>0$，奇偶人数之差达到本组人数 $\eta$ 倍的所有组，其合计人数至多 $D_0/\eta$。这里按人数计，不能推出组数上只有很少的偏斜组。给每个 $b$ 另选模数再分组，用 $D_*$ 也有相同上界。

**先筛再判。** 例取 $x=y=\exp(L^{.49}),\ z=\exp(L^{.495})$，则即使把全部大于 $z$ 的素因子给出，正确率至多 $1/2+O_\epsilon(L^{-.005+\epsilon})$。更一般地，对所有固定的 $0<a<1/2$ 及 $x=\exp(L^a)$，

$$
\frac1{S_x}\left|\sum_{q\in\mathcal Q_x}\lambda(q)\right|
         \ll_{\epsilon,a} L^{a-1/2+\epsilon}.
 \tag{5}
$$

选 $y=x$，$\rho$ 充分接近 $1/2$ 即得。对于 $x\le L^{C_0}$ 可直接取 $y=L^{C_0}$。这些筛限的对数都比原题的 $L/5$ 小一个随 $N$ 增大的倍数。

## 2　不可消去的那部分误差

用 [Bombieri–Vinogradov 的最大余类版本](https://personal.science.psu.edu/rcv4/Bombieri.pdf#page=3) 和[筛法基本引理 17、推论 19](https://terrytao.wordpress.com/2015/01/21/254a-notes-4-some-sieve-theory/)。对中央素数 $p'=N-q$，在 $q$ 一侧避开 $p\le x$，或同时避开这些素数与 $y<p\le z$。不必筛 $p\mid N$，否则只能发生 $p=p'$，对足够大 $N$ 有 $p'>z$。每个需筛的素数局部密度为 $1/(p-1)$。用乘积水平 $N^{1/3}$，筛参数至少 $L^{1-\rho}/3$，余类总误差省任意固定对数幂。密度乘积至少为常数乘 $1/\log z$。所以 (4) 的人数公式成立，且

$$
\frac{\#\{q\in\mathcal Q_x:u(q)=1\}}{S_x}
  =(1+o(1))\prod_{\substack{y<p\le z\\p\nmid N}}
                  \left(1-\frac1{p-1}\right)=\frac{1+o(1)}{s}.
 \tag{6}
$$

最后用了 Mertens 乘积和 $\sum_{p\mid N,\ p>y}1/p\ll L/y$。如果 $u=1$ 则 $b=q>N/3$，同一个 $b$ 乘任何 $u'\ge2$ 都会出窗。于是这些组各给 $D_0$ 一票，证明 (4) 的下界。这个原因与符号的方向无关。

## 3　真素数与小素数筛的分组比较

按[前篇 §3](C0019-QUOTIENT.md)取精度 $A>4C+40$，给出固定段数 $K$ 及 $w=L^B$，再取 $C_0>B+100(C+10)$ 并满足前篇所有阈值。令

$$
W_v=\prod_{p\le v}(1-1/p)^{-1},\qquad
 \vartheta(t)=(\log t)\mathbf1_{t\in\mathbb P},\qquad
 \Lambda_w(t)=W_w\mathbf1_{P^-(t)>w}.
 \tag{7}
$$

定义 $\mathcal D(F)$ 为 (3) 中 $D_*$ 的同类表达式，将 $q\in\mathcal Q_x$ 换成 $P^-(q)>x$，将 $\lambda(q)$ 换成 $\lambda(q)F(N-q)$。这是次可加的，逐区间分部求和给 $D_*\ll\mathcal D(\vartheta)/L$。先证

$$
\mathcal D(\vartheta-\Lambda_w)
            \ll N\beta_x\,\frac{(1+\log s)^{4K}}s .
 \tag{8}
$$

对 $(q,N)>1$，真素数至多涉及 $q=N/2$，模型只涉及大于 $w$ 且整除 $N$ 的共同素因子。合计 $O(L+NW_w L/w)$。由于 $\beta_x/s\gg 1/\log z$，可直接吸收。余下只考虑 $(q,N)=1$。

在隐藏区间中用素数段 $(y^{2^j},y^{2^{j+1}}]$，$j\ge0,\ 2^{j+1}\le s$。共 $O(1+\log s)$ 段。照[前篇 §4](C0019-QUOTIENT.md)取同一指标余类中最早占用的 $K$ 段。若成，抽出各段一枚素数相乘得 $a'$，$q=a'V$。$b(q)=b(V)$，初筛条件仍由 $V$ 决定。按前篇 (10) 分摊，带平方的误差由前篇 (11) 及 $\sum_{p>y}p^{-2}\ll 1/y$ 计为 $O(NL/y)$。

固定所选各段后，每个 $V$ 用到的 $m$ 已由 $b(V)$ 确定。对一个余类 $a$，$a'V\equiv a\bmod m$ 或无解，或把 $a'$ 限在模 $r=m/(V,m)$ 的一个单位类，因为 $a'$ 的所有素因子都大于 $m$。对这个单位类作特征展开。为避免因 $V$ 变动而误用公共权，先将绝对值用所有 $r\le L^C$ 及其全部特征的绝对和控制，另付每个 $V$ 至多 $L^C$ 个余类。逐个固定 $r,\chi$ 后用[余商分组 (8)](C0019-QUOTIENT.md)，公共权为 $\xi(p)=-\chi(p)$。所需区间可依赖 $V$。开销至多 $O(L^{3C})$，方案数 $O_K((1+\log s)^K)$，故成功部分省下超过 10 个对数幂。

若未成功，占用段数不超过 $4(K-1)$。将这些段免检，剩余各段内的所有素数都不得整除 $q$，仍要求 $P^-(q)>x$。每段免检付常数倍，$z$ 处未形成完整一段的缺口也只付常数倍。对 $q$ 作上筛，同时使 $N-q$ 避开至 $N^{.02}$ 或 $w$ 的素数，再乘 $L$ 或 $W_w$。对 $p\nmid N$，当两边都筛时局部比例满足

$$
1-\frac2p=(1-1/p)(1-1/(p-1)).
 \tag{9}
$$

对 $p\mid N$ 两根重合。当模型的左端筛限低于右端，在只筛 $q$ 的那些 $p>w$ 处，换成两端筛过并消去左端比例的局部值，实际与参照的比至多 $1+O(p^{-2})$ 或为 $1-1/p$。因此两种总量每个方案均 $\ll N\beta_x/s$。所用上筛及余项见[前篇 §5](C0019-QUOTIENT.md)。同一组只取一个模数，每行只在一个余类中计费。加总免检选择得 (8)。

## 4　固定公开值后在模型中证明抵消

剩下要控制 $\mathcal D(\Lambda_w)$。记 $\mathcal B$ 为所有没有 $(y,z]$ 中的素因子、且 $P^-(b)>x$ 的正整数。每行唯一写成 $q=bu$，$b\in\mathcal B$，$u$ 只含隐藏段内的素因子。

**两个上筛。** 对 $M\ge N^{1/2}$ 及 $(v,\prod_{p\le w}p)=1$，有

$$
\begin{aligned}
 \sum_{\substack{b\le M\\b\in\mathcal B}}\Lambda_w(N-bv)
       &\ll M\beta_x/s,\\
 \sum_{\substack{b\le M\\b\in\mathcal B}}G(b)&\ll M\beta_x/s,\\
 G(b)&=\mathbf1_{\text{没有 }p\le w\text{ 同时整除 }N,b}
   \prod_{\substack{p\le w\\p\mid bN}}\frac p{p-1}
   \prod_{\substack{p\le w\\p\nmid bN}}\left(1-\frac1{(p-1)^2}\right).
 \end{aligned}\tag{10}
$$

第一式的模型在所有整数上按互素指示延拓。对 $b$ 筛 $\mathcal B$ 的限制及 $N-bv$ 对 $p\le w$ 的非零条件，即 §3 同一局部计算。第二式中先提出 $\prod_{p\le w,p\mid N}p/(p-1)$，余下由 $b/\varphi(b)$ 控制，仍保留 $b$ 避开 $p\le w,p\mid N$ 的条件。按[余商分组 (17)](C0019-QUOTIENT.md)展开 $b/\varphi(b)$，小除数部分上筛后刚好消去提出的因子。余下的乘积中 $p\le x,p\nmid N$ 的 $1-1/p$ 与 $1-1/(p-1)$ 的累计比有绝对上界，因为 $p>2$。隐藏段贡献 $\ll1/s$。大于 $M^{1/5}$ 的除数按前篇尾界至多多付 $O(M^{9/10}\ell)$。得到 (10)。

**截去极大的 $u$。** 取 $T=400(1+\log s)$，$U=z^T=N^{o(1)}$。由 Rankin，

$$
\sum_{\substack{u>U\\ p\mid u\Rightarrow y<p\le z}}\frac1u
   \le e^{-T}\prod_{y<p\le z}(1-p^{-1+1/\log z})^{-1}
   \ll e^{-T}s^3 .
 \tag{11}
$$

乘积界来自 $p^{1/\log z}\le e$ 和 Mertens 公式。用 (10) 第一式，$U<u\le N^{1/2}$ 的费用至多 $O(N\beta_x/s)$。$u>N^{1/2}$ 用 $W_w\ll\ell$、$b\le N/u$ 及将 (11) 的指数改成 $-L/(2\log z)$，可省任意对数幂。取绝对值的费用中每行只计一次。

**解除上端限制。** 对 $u\le U$ 有逐整数恒等式

$$
\lambda(u)\mathbf1_{P^-(u)>y,\ P^+(u)\le z}
     =\sum_{ev=u}\mu^2(e)\mathbf1_{P^-(e)>z}
                        \lambda(v)\mathbf1_{P^-(v)>y}.
 \tag{12}
$$

大于 $z$ 的素数如出现 $j\ge1$ 次，局部和为 $(-1)^j+(-1)^{j-1}=0$。其余素数的局部和直接给出左侧。用 (12) 时右侧允许含有窗口之外素数的虚设 $u$，必须保留原来指定给 $b$ 的模数、余类和区间，不能由虚设 $bu$ 重新计算公开值。

固定 $b,e$，令 $H=N/(be)$。若 $H\le y^T$，则 $v\le y^T$。对每个 $e,v$，用 (10) 第一式，参数为 $ev$，$M=N/(ev)\ge N/U$。放宽到全部候选 $b$。即使不同 $b$ 选不同模数，固定的 $b,e,v$ 只落在一个余类。由

$$
\sum_{\substack{j\le t^T\\P^-(j)>t}}\frac1j
          \le\prod_{t<p\le t^T}(1-1/p)^{-1}\ll T
          \qquad(t=y,z)
 \tag{13}
$$

小 $H$ 的总费用 $\ll N\beta_x T^2/s$。

**较大的 $H$。** 现设 $H>y^T$。对 $v$ 要求 $P^-(v)>y$ 和 $P^-(N-bev)>w$。若 $G(b)=0$，模型恒零。否则每个 $p\le w$ 有一个或两个禁类，(9) 给出局部允许比例之积乘 $W_w$ 恰为 $G(b)/W_y$。这里 $e$ 没有小于等于 $w$ 的素因子。对 $w<p\le y$ 只禁 0。

对每个 $b$ 固定所选模数 $m$，每个余类 $a$ 取自己的 $J_a$。在 $v\le H$ 上用水平 $H^{.01}$ 的二维上下筛。将模型换成上权，误差以不带符号的上下权差控制。因 $bev\bmod m$ 互斥，可在整个 $[1,H]$ 上只收一次差。对上权的每个筛模数 $d$ 至多有 $2^{\omega(d)}$ 个余类，合并 $bev\equiv a\bmod m$ 后每个给出至多一个模数不超过 $dm$ 的余类。由 $H>y^T$ 及 (1)，$dm\le H^{.02}$。在区间 $bev\in J_a,\ v\le U/e$ 内用[余商分组 (6)](C0019-QUOTIENT.md)的 $\lambda$ 余类和，得固定 $b,e$ 的全部余类绝对和

$$
\ll H\frac{G(b)}{W_y}\exp(-T/100)
                 + W_w L^C H^{.97}.
 \tag{14}
$$

第二项包括筛余项，因为 $\sum_{d\le H^{.01}}2^{\omega(d)}\ll H^{.01}\log(2H)$。$H>y^T$ 及 $C_0$ 的选取使其在全部 $b,e$ 上加总后为 $O(NL^{-10})$，用 $\sum_{b,e\le N}1/(be)\ll L^2$ 即可。

尚有 $b>N/(3U)$。由 (10) 第二式按二进段加总，

$$
\sum_{\substack{N/(3U)<b\le N\\b\in\mathcal B}}\frac{G(b)}b
          \ll (\beta_x/s)\log U \ll \beta_x T\log y .
 \tag{15}
$$

再用 (13) 及 $W_y\asymp\log y$，(14) 第一项的总量 $\ll N\beta_x T^2 e^{-T/100}$。结合小 $H$ 和截尾两项，得 $\mathcal D(\Lambda_w)\ll N\beta_x T^2/s$。与 (8) 相加再除以 $L$，证明 (4)，可取 $C_1=4K+2$。

## 5　有限检查

脚本对真素数逐组统计，取模数 1 至 5，在每个余类里用前缀和极差求区间绝对值的最大值。长度不超过 12 的组另用穷举。对模型用 $w=5$，去掉常数 $W_w$ 后比较逐整数卷积和直接分解，包括没有真素数命中的外部乘积。下表最后一列是 (12) 中确实出现项后归零的 $(b,u)$ 个数。

| $N$ | $(x,y,z)$ | $S_x$ | 无隐藏因子 | $D_0$ | 仅用公开值答对 | 卷积归零 |
|---|---|---:|---:|---:|---:|---:|
| 2048 | $(1,5,31)$ | 95 | 53 | 91 | 93 | 488 |
| 13440 | $(5,13,97)$ | 506 | 286 | 492 | 499 | 1178 |
| 131072 | $(1,5,31)$ | 3931 | 2161 | 3839 | 3885 | 58937 |
| 131072 | $(5,5,31)$ | 1464 | 796 | 1436 | 1450 | 18651 |
| 131072 | $(5,13,97)$ | 1464 | 871 | 1460 | 1462 | 13582 |

这些小段不满足渐近参数，答对率很高，不能用它们推测大段极限。Lean重放了独占组、最优计数、局部比例与有限子集消去等 15 条引理。没有在 Lean 中证明整条解析估计。即使 (4) 全部成立，对于 $x=N^{1/5}$，(1) 所允许的 $z$ 最终仍小于 $x$。对这样的行 $b=q$，所以按公开值取绝对和会得到全部人数。要排除 C0019 的例外，仍需直接控制这批行正负相减的结果。
