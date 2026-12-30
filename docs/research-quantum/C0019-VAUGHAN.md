# C0019　带小素数乘数的反射真素数比较

整理　**Le Cao**　·　[首页](../../README.md) · [总索引](../README.md) · [D108　五次方根筛与奇偶性](../five-research/D.md)

2026-12-29 · [档案](../conjectures/C0019.md) · [索引](../conjectures/README.md) · 复算 · 有限引理 · [记录](../worklog/2026-12-26-rough-parity.md)

[反射主弧 (3)](C0019-ARCS.md)处理了过筛 Möbius 轴。现在合并其余项，依照 [Hughes 预印本 §3 的分解](https://arxiv.org/pdf/2612.15815#page=19)逐项确认目标 $N$ 变大时所需的一致性。用 $(ah,N)=1$ 使全部余类约化。各余商 $h$ 可以有不同区间。

## 1　结论和边界

用 $\vartheta(n)=(\log n)\mathbf1_{\mathbb P}(n)$，$\Lambda$ 为 von Mangoldt 函数。令 $P_z=\prod_{p\le z}p$，$R_z(n)=\mathbf1_{(n,P_z)=1}$，$W_z=P_z/\varphi(P_z)$，$\Lambda_z=W_zR_z$。写 $L=\log N,\ Z=\exp(L^{.9})$。

给定 $A>0$ 及固定的 $0<\delta<1/2$。取[二阶矩 (1)](C0019-OPERATOR.md)中的 $K$ 段，$C_0$ 充分大。$a\in\mathcal A$ 与 $N$ 互素，每段取一个素数相乘，$\xi(a)$ 为各素因子权的积，每个权的模不超过 1。使用[项目零点输入](C0019-LEAN.md)及[二阶矩 §2 所列的有限矩阵范数输入](C0019-OPERATOR.md)。则可选取固定常数 $B_0,K,C_0$，使 $L^{B_0}\le w\le Z$ 时，对**每个充分大的整数 $N$** 一致有

$$
\boxed{\displaystyle
 \sum_{\substack{h\ge1\\(h,N)=1}}
   \sup_{I_h\subset[\delta N,(1-\delta)N]}
   \left|\sum_{\substack{a\in\mathcal A\\ah\in I_h}}\xi(a)
          \big(\vartheta(N-ah)-\Lambda_w(N-ah)\big)\right|
      \ll_{\delta,A,K} N L^{-A}.}
      \tag{1}
$$

上确界取所有子区间。也可把 $\vartheta$ 换成 $\Lambda$。这是对**每个目标中的一族乘数**作比较，(1) 没有给出指定单个 $a$ 的误差界。特别是原题用的乘数 $1$ 不在 $\mathcal A$ 内。

固定各 $I_h$，取任意 $|\gamma(h)|\le1$，令

$$
F(Q)=\sum_{\substack{ah=Q,\ a\in\mathcal A\\(h,N)=1,\ Q\in I_h}}
                       \xi(a)\gamma(h).
          \tag{2}
$$

对任意这类权证明 (1) 去绝对值而乘 $\gamma(h)$ 的形式即够，因为可逐行选区间与相位。用 $Q=ah,\ n=N-Q$，有

$$
(Q,N)=(n,N)=1,\quad |F(Q)|\le\tau(Q),\quad
 \sum_Q |F(Q)|\ll_K N,\quad
 \sum_{Q\equiv N\bmod y}|F(Q)|\ll_K N/y \quad(y\le N^{.41}).
          \tag{3}
$$

第一总量由 $\sum_{a\in\mathcal A}1/a\ll_K1$ 得。后一式中 $y$ 必须与 $N$ 互素，$a$ 必须与 $y$ 互素。每个 $a$ 给 $O(N/(ay)+1)$，而 $\#\mathcal A=N^{o(1)}$。这些界仍可施加共同的附加区间。

## 2　Vaughan 恒等与双线性项

置 $U=N^{1/5},\ E=N^{1/100}$。对这里的 $n>U$，

$$
\begin{aligned}
 \Lambda(n)R_Z(n)&=T_1(n)-T_2(n)+T_3(n),\\
 T_1(n)&=\sum_{dk=n,\ d\le U}\mu(d)R_Z(d) R_Z(k)\log k,\\
 T_2(n)&=\sum_{d\ell k=n,\ d,\ell\le U}\mu(d)\Lambda(\ell)
                              R_Z(d\ell)R_Z(k),\\
 T_3(n)&=\sum_{dr=n,\ d,r>U}\mu(d)R_Z(d)c_U(r)R_Z(r),\qquad
              c_U(r)=\sum_{\ell\mid r,\ \ell>U}\Lambda(\ell).
 \end{aligned}
 \tag{4}
$$

把 $\mu,\Lambda$ 都拆成 $\le U$ 和 $>U$，用 $\mu*1=\mathbf1_{n=1},\ \Lambda*1=\log$，余下 $\Lambda_{\le U}(n)=0$。$R_Z$ 完全乘法，故可加在各轴上。$\vartheta$、$\Lambda$ 和左侧的差异只涉及高次素数幂。它们在总和中以 $\tau(Q)\ll_\epsilon N^\epsilon$ 计，代价 $O_\epsilon(N^{1/2+\epsilon})$。

在 $T_3$ 中 $c_U(r)\le\log r$，$(dr,N)=1$ 已成立。对 $d,r$ 分成二进段，非空时各段下端都超过 $N^{1/6}$，两下端乘积与 $N$ 同量级。因此用[反射主弧 (3)](C0019-ARCS.md) 取 $D=A+5$，再加总 $O(L^2)$ 个段，得

$$
\sum_Q F(Q)T_3(N-Q)\ll N L^{-A}.
          \tag{5}
$$

**全部两个附加解析输入只在这一步使用。** 后面的余类部分无需这两个输入。

对 $T_1,T_2$ 中的 $R_Z(k)$ 和模型 $R_w(n)$，均以
$\sum_{e\mid k,\ e\mid P_z,\ e\le E}\mu(e)$
代替相应指示函数，模型取 $k=n$。若有误差，则 $n$ 含有超过 $E$ 的 $Z$ 光滑除数。由 Rankin 界

$$
\#\{n\le N:\exists d\mid n,\ d>E,\ P^+(d)\le Z\}
       \le N E^{-1/\log Z}
             \prod_{p\le Z}(1-p^{-1+1/\log Z})^{-1}
       \ll N L^{O(1)} e^{-L^{.1}/100}.
        \tag{6}
$$

每项代价为 $L^{O(1)}\tau(n)^{O(1)}\tau(N-n)$。对 $n$ 在异常集上、$\tau(n)$ 和 $\tau(N-n)$ 分别用 Hölder 及固定阶约数矩，上式足以吸收任意固定对数幂。

## 3　剩余的约化余类和

下面写出 [Hughes 引理 21、22](https://arxiv.org/pdf/2612.15815#page=19) 在本问题所需的版本。$|W(y)|\le L^c\tau_c(y)$，其中 $c\ge3$ 为固定整数，$\tau_c$ 为 $c$ 重约数函数。限 $y\le N^{.41},\ (y,N)=1$。若 $1\le R_0\le f^{1/10}$，有

$$
\begin{aligned}
   \sum_y W(y)\sum_{Q\equiv N\bmod y}F(Q)
      &=\sum_{r\le R_0}\ \sum_{\psi\bmod r}^{*}
           \overline{\psi(N)}
           \sum_Q F(Q)\psi(Q)\mathcal V_r(NQ)
           +O_K(N L^{c_2}R_0^{-1/3}),\\
   \mathcal V_r(g)&=\sum_{\substack{r\mid y,\ (y,g)=1}}
                         \frac{W(y)}{\varphi(y)} .
 \end{aligned}
 \tag{7}
$$

星号指本原特征，$c_2$ 仅依赖 $c$。允许 $F$ 中每个 $h$ 选不同的区间。特别地，(7) 同时适用于额外的共同截点。

按特征正交展开，每个 $\chi\bmod y$ 写为本原 $\psi\bmod r$ 诱导，$y=ry'$，
$\chi(Q)=\psi(Q)\mathbf1_{(Q,y')=1}$。小导子部分即为 (7) 的主项。$N$ 的大小没有进入 $\overline{\psi(N)}$ 的模。令 $S(\chi)=\sum_Q F(Q)\chi(Q)$。则对 $1\le R\le N^{.41}$，

$$
\sum_{y\le N^{.41}}\frac{1}{\varphi(y)}
       \sum_{\substack{\chi\bmod y\\R<\operatorname{cond}\chi\le 2R}}
                  |S(\chi)|
      \ll N L^3(R^{-1}+f^{-1/2}).
         \tag{8}
$$

固定 $y'$，分 $a\asymp Y$，对每个 $I_h$ 取半整数端点，在 $|t|\le N^4$ 对 $ah$ 使用 Perron。分离后仍为两条长度 $O(Y),O(N/Y)$ 的序列，模至多常数。这里区间端点的相位放在 $h$ 侧，积分核可统一按 $O(\min(L,1/|t|))$ 计，绝对积分 $O(L)$。截断误差每项 $O(N^{-3})$，即便加总全部模数亦可忽略。用 $\varphi(ry')\ge\varphi(r)\varphi(y')$、乘法大筛和 Cauchy，不计 $1/\varphi(y')$ 的开销为

$$
\ll R^{-1}\sqrt{(R^2+Y)Y(R^2+N/Y)(N/Y)}
       \ll R\sqrt N+\sqrt{NY}+N/\sqrt Y+N/R .
            \tag{9}
$$

$Y\gg f,\ Y=N^{o(1)}$，前两项可并入第三项。二进分段、Perron 和 $\sum_{y'}1/\varphi(y')$ 各付至多一个 $L$，得 (8)。

记 $\Delta_R(y)$ 为余类展开中该段导子的和，包含 $1/\varphi(y)$，不含 $W(y)$。有 $|\Delta_R(y)|\ll_K NR\tau(y)/\varphi(y)$。对 $R\le R_1=f^{1/10}$，利用固定阶约数矩及 (8)，得

$$
\sum_y \tau_c(y)|\Delta_R(y)|
        \le \left(\sum_y\tau_c(y)^3|\Delta_R(y)|\right)^{1/3}
             \left(\sum_y|\Delta_R(y)|\right)^{2/3}
        \ll_K (NR L^{O_c(1)})^{1/3}(N L^3/R)^{2/3}.
             \tag{10}
$$

对全部导子 $>R_1$ 合并，用 (3) 减去全部导子 $\le R_1$ 得逐 $y$ 界 $\ll_K N/y+NR_1\tau(y)/\varphi(y)$。对 (8) 求和得其绝对和 $\ll NL^4/R_1$。再照 (10) 用 Hölder，付上 $L^c$ 并加总，即得 (7)。如最后一个分段被截短，(8) 和逐项上界仍然成立。

## 4　粗糙除数的两项

对 $1\le g\le N^2$，置

$$
D(g)=\sum_{\substack{d\le U\\(d,g)=1}}\frac{\mu(d)R_Z(d)}{\varphi(d)},
 \qquad
    H_1(g)=-\sum_{\substack{d\le U\\(d,g)=1}}
                           \frac{\mu(d)R_Z(d)\log d}{\varphi(d)} .
          \tag{11}
$$

记 $\mathcal E$ 为一致地 $O_D(L^{-D})$ 对任意固定 $D>0$ 成立的误差，每处可不同。则

$$
D(g)=\mathcal E,\qquad H_1(g)=W_Z+\mathcal E.
                 \tag{12}
$$

对照 [Hughes 引理 23](https://arxiv.org/pdf/2612.15815#page=20)，逐素数展开给出 (11) 中第一项未截断的系数是 $\mu(n)/n$ 与乘法函数 $u$ 的卷积，其中

$$
u(p^j)=
       \begin{cases}
          p^{-j},&p\le Z\ \text{或}\ p\mid g,\\
          -p^{-j}/(p-1),&\text{其他},
       \end{cases}\qquad j\ge1.
                \tag{13}
$$

用 $\sigma=1/(2\log Z)$，有 $\sum_v |u(v)|v^\sigma\ll L^{O(1)}$。对 $p\mid g$ 且 $p>Z$，至多 $\log_2(N^2)$ 项，每个额外因子为 $1+O(Z^{-1+\sigma})$。从而 $v>\sqrt U$ 的尾部用 Rankin 省任意对数幂，带一枚 $\log v$ 时可减半指数。其余部分用经典素数定理的两式
$\sum_{n\le t}\mu(n)/n\ll e^{-c'\sqrt{\log t}}$ 和
$\sum_{n\le t}\mu(n)\log n/n=-1+O(e^{-c'\sqrt{\log t}})$。
于是 $H_1(g)=\sum_v u(v)+\mathcal E$。该和为

$$
W_Z\prod_{\substack{p>Z\\p\mid g}}\frac p{p-1}
               \prod_{\substack{p>Z\\p\nmid g}}\left(1-\frac1{(p-1)^2}\right)
          = W_Z(1+O(L/Z)).
            \tag{14}
$$

这证明了 (12)，其中可用 $W_Z\ll L$。

## 5　消去小导子主项

在 $T_1$ 写 $\log k=\log n-\log d$。对 $\log n$ 用共同截点的分部求和，至多多付 $O(L)$。截断后的 $T_1$ 两部分、$T_2$ 及 $\Lambda_w$ 都可用 (7)，各自的 $y$ 为 $de,de,d\ell e,e$。其中前两者 $e\mid P_Z$，第三者也满足 $e\mid P_Z$，最后者 $e\mid P_w$。均限 $e\le E$，故 $y\le U^2E=N^{.41}$。由 (3) 可直接去掉 $(y,N)>1$ 的项。合并同一 $y$ 后 $c=4$ 足够。

取 $R_0=L^{B_1}$，$B_1$ 稍后定，$w>R_0$。对 $z=Z,w$ 定义

$$
B_z(r,g)=\sum_{\substack{e\mid P_z,\ r\mid e\\(e,g)=1}}
                    \frac{\mu(e)}{\varphi(e)}
       =\mathbf1_{r\mid P_z,\ (r,g)=1}
           \frac{\mu(r)}{\varphi(r)}
             \prod_{\substack{p\le z\\p\nmid rg}}\left(1-\frac1{p-1}\right).
           \tag{15}
$$

把 $e\le E$ 加回只差 $\mathcal E$，因为 $1/\varphi(e)\ll L/e$ 对 $e\mid P_Z$ 成立，用 (6) 相同的 Rankin 界。由于 $r\le R_0<Z$，$r\mid y$ 当且仅当 $r\mid e$。因此 $g=NQ$ 时，(7) 的四个 $\mathcal V_r(g)$ 分别为

$$
\begin{array}{ll}
       T_1\text{ 的 }\log n\text{ 项} &D(g) B_Z(r,g)+\mathcal E,\\
       T_1\text{ 的 }-\log d\text{ 项} &H_1(g)B_Z(r,g)+\mathcal E,\\
       T_2 &
          D(g) B_Z(r,g)\displaystyle\sum_{\substack{\ell\le U\\(\ell,g)=1}}
                    \frac{\Lambda(\ell)R_Z(\ell)}{\varphi(\ell)}
                   +\mathcal E,\\
       \Lambda_w & W_w B_w(r,g)+\mathcal E .
 \end{array}
      \tag{16}
$$

在第三行，$\varphi(d\ell)$ 拆开时要计 $(d,\ell)>1$ 的校正。由 $\varphi(d\ell)\ge\varphi(d)\varphi(\ell)$，绝对差不超过分开后绝对值在共同素因子 $p>Z$ 上的和。用 $1/\varphi(t)\ll L/t$、$\Lambda(\ell)\le L$ 再分别对 $p\mid d,\ p\mid\ell$ 求调和和，代价 $\ll L^{O(1)}\sum_{p>Z}p^{-2}=\mathcal E$。

由 (12) 只须比较 $W_Z B_Z$ 和 $W_w B_w$。若 $2\nmid rg$，乘积中可能出现零因子。以下恒等没有除以任何可能为零的乘积，

$$
W_Z B_Z(r,g)
   =W_w B_w(r,g)
       \prod_{\substack{w<p\le Z\\p\nmid g}}\left(1-\frac1{(p-1)^2}\right)
       \prod_{\substack{w<p\le Z\\p\mid g}}\frac p{p-1}.
           \tag{17}
$$

因为 $r\le R_0<w$，两边的整除与平方自由限制相同。由 $g\le N^2$，额外因子之积为 $1+O(L/w)$，且 $|W_w B_w(r,g)|\ll L/\varphi(r)$。用 (3) 及每个 $r$ 的本原特征至多 $\varphi(r)$ 个，(16) 全部相减后的贡献

$$
\ll_K N\left(L^{c_2+1}R_0^{-1/3}+R_0 L^2/w\right)+N\mathcal E .
       \tag{18}
$$

可取 $B_1=3(A+c_2+4),\ B_0=2B_1$，并令 $C_0>10B_1$ 同时满足 (5) 所需阈值。将 (18) 与 (5)、(6) 合并即证 (1)。

## 6　检查和用途

脚本令 $\log p$ 的角色由整数 $p$ 代替，完全可加延拓。用 $U=29,E=30,Z=7,w=5$，每个 $a$ 取自 $\{11,13,17\}$ 与 $\{19,23,29\}$ 各一枚。对每个合格的 $(a,h)$ 检查未截断 (4)、截断后按模合并以及候选行的互素条件。按 $NQ$ 的小素因子支撑去重，用 $1\le r\le5$ 检查 (15)、(17) 及 (16) 中未丢弃共同因子校正的精确版本。

| $N$ | 行数 | 完整有符号和 | 截断有符号和 | 第三项非零行 | 局部组数 | 模型系数为零 | 校正非零 |
|---|---|---|---|---|---|---|---|
| 4096 | 30 | −14612 | −14564 | 3 | 145 | 76 | 69 |
| 10005 | 28 | −17437 | −17437 | 2 | 70 | 56 | 14 |
| 20020 | 21 | −6052 | −6052 | 3 | 45 | 30 | 15 |
| 65537 | 971 | −326014 | −330280 | 77 | 1125 | 766 | 439 |

Lean检查卷积的代数恒等式、局部校正、截断、分段损失和有符号测试等 16 个有限引理。程序及引理都没有验证整篇渐近估计。实际的用途是让 $N$ 换成一个略放大的目标，$h$ 取原题的过筛行，借助可逐行选区间的性质同时研究原行附近的素数。这个应用还需另外证明小素数乘数在模型中的分布。
