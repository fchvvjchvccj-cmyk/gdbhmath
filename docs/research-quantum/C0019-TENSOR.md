# 两侧各用三列整除计数的奇偶界

整理　**Le Cao**　·　[首页](../../README.md) · [总索引](../README.md) · [D08　五次方根筛与奇偶性](../five-research/D.md)

2026-12-27 · [原题与档案](../conjectures/C0019.md) · [核验记录](../worklog/2026-12-26-rough-parity.md) · [单侧分界](C0019-SHARP.md) · [四因子校正](C0019-SPLIT.md)

## 1　结论

对每个偶数 $N$，$I=(N/3,2N/3)\cap\mathbb Z$，记 $p+q=N$。$S$ 是 $p\in I$ 为素数且 $q>1,P^-(q)^5>N$ 的有序行数，$J$ 是这些行的 $\lambda(q)=(-1)^{\Omega(q)}$ 之和。$C_1$ 是其中 $q$ 也为素数的行数。设 $U=\mathfrak S(N)N/(3\log^2 N)$，$\mathfrak S$ 采用[主文](C0019-PARITY.md)的归一化。

**真素数全集的纸面界。** 采用项目的狄利克雷零点输入和下列文献的解析引理，对每个固定 $\theta>1/5$，不超过 $X$ 的偶数除至多 $O_\theta(X^\theta)$ 个外，同时有

$$
\boxed{S>0,\quad -.198S<J<.181S,\qquad .8487U<C_1<1.1681U.}\tag{1}
$$

更强地，固定整数 $k\ge1$。以 $E_k(A)$ 记 $A^{2k}$ 中前 $k$ 项与后 $k$ 项之和相等的有序元组数。充分大的每个 $X$ 上，对 $[X,2X]$ 中违反 (1) 的偶数的**任意**子集 $A$，都有

$$
E_k(A)\ge |A|^{2k}X^{-\theta} .\tag{2}
$$

$k=1$ 即得例外数界，再按二倍区间求和即可覆盖前缀。若 $k=2$ 且 $A$ 的正差互异，则 $E_2(A)\le2|A|^2$，从而 $|A|\le\sqrt2 X^{\theta/2}$。

(1) 保留全部真素数、原开区间和严格五次方根筛限。这里**没有证明逐个充分大偶数**。§2 的有限恒等式、两侧比较、§3 的数值条件推出 (1)、一个单侧条件推出原题，均有 Lean 证明。§4–5 中由解析引理得到的卷积界、例外指数和能量结论仍在纸面。已有[三分之一指数的 Lean 证明](C0019-LEAN.md)独立保留。

**依据。** §4–5 使用 Andrew D. Droll 的 Goldbach Frontier v0.2.0 [详细证明](https://github.com/2batsloverandomartifactromps-dotcom/goldbach-frontier/blob/v0.2.0/papers/goldbach-exceptional-set-detailed-proofs.tex)中带标记粗数分解、完整素数乘积盒与一般加法能量传递，按[论文许可 CC BY 4.0](https://github.com/2batsloverandomartifactromps-dotcom/goldbach-frontier/blob/v0.2.0/papers/README.md)列明来源。参照同仓 [C0016 的推广](../conjectures/C0016-marked.md)。本文另选六种行、两端同时最优的整数核、两组尺度及剩余条件。以下按原文 TeX 标签定位解析引理，未将原文关于无素数表示的例外数定理直接用于本题。

## 2　六类行与反射恒等式

在 $I$ 内让 $p,q$ 都超过 1 且最小素因子的五次幂都大于 $N$。这张母表在 $p\leftrightarrow q$ 下不变，中央点只出现一次。对任一侧整数 $n$ 按重数列出素因子，份额 $x_i=\log p_i/\log n>1/5$，$\sum x_i=1$。只记下列三列

$$
X_1=\#\{i:x_i<.4\},\qquad X_2=\#\{i:.4\le x_i\le.6\},\qquad
 X_3=\#\{i<j:x_i+x_j\le.6\}.
$$

因为三因子行中至多一个份额达到 $.4$，四因子行中每个份额小于 $.4$ 且每对之和小于 $.6$，下表穷尽全部可能。记号同时指相应行的指示函数。

| 类 | 条件 | $X_1$ | $X_2$ | $X_3$ | $\lambda$ | 参照质量 |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| $P$ | 素数 | 0 | 0 | 0 | $-1$ | $1$ |
| $A$ | 二因子，最小份额小于 $.4$ | 1 | 0 | 0 | $1$ | $s$ |
| $B$ | 其余二因子 | 0 | 2 | 0 | $1$ | $u$ |
| $V$ | 三因子，最大份额小于 $.4$ | 3 | 0 | 0 | $-1$ | $v$ |
| $W$ | 其余三因子 | 2 | 1 | 1 | $-1$ | $w$ |
| $F$ | 四因子 | 4 | 0 | 6 | $1$ | $f$ |

取以下整除计数的线性组合

$$
\begin{aligned}
 D&=1-X_1-X_2/2+3X_3/2=P-2V+6F,\\
 L&=-1+2X_1+X_2-5X_3=\lambda+6V-24F,\\
 T&=X_1-2X_3=A+3V-8F,\qquad C=X_3=W+6F .
 \end{aligned}
$$

用 $ab$ 表示母表上的 $\sum_{p+q=N}a(p)b(q)$，故 $ab=ba$。$1$ 表示常数列。于是 $S=P1=(D+2V-6F)1$，$J=P\lambda$，$C_1=PP$。将 $P,\lambda$ 展开，令

$$
B_0=DL+V(2L-6D)+F(24D-6L),\qquad
 B_1=DD+4VD-12FD .
$$

就有

$$
J=B_0-12VV+84VF-144FF,\qquad
 C_1=B_1+4VV-24VF+36FF .
$$

以下四个核的**每项都至少有一侧只用常数和三列整除计数**。右列列出非负的精确差值。

| 核的和 | 与真值的差 |
| --- | --- |
| $J^+=B_0+18TF+5CV$ | $J^+-J=12VV+18AF+5VW$ |
| $J^-=B_0-4TV-24CF$ | $J-J^-=4AV+52VF+24WF$ |
| $G^-=B_1-\tfrac92TF-\tfrac74CV$ | $C_1-G^-=4VV+\tfrac92AF+\tfrac74VW$ |
| $G^+=B_1+\tfrac43TV+6CF$ | $G^+-C_1=\tfrac43AV+\tfrac{40}3VF+6WF$ |

例如 $18TF+5CV$ 展开为 $18AF+54VF-144FF+5VW+30VF$，其中 $84VF-144FF$ 恰好还原。对 $V,F$ 单独取整层绝对值会损失这种抵消。所有式子包含平方行。标记先按位置计算，同素因子出现两次仍是两个位置。

六类的整数恒等式核对全部 36 种有序组合。按位置的穷尽性把三列接到真实的素因子列表。整数求和证明反射为双射，用原题的素性和算术函数求和。最终推论中的 `total` 作用在 `mass, ceiling, floor, primeFloor, primeCeiling` 时依次给出 $2S,2J^+,2J^-,12G^-,12G^+$。

特别地，对每个充分大偶数，只需母表上的一项

$$
\boxed{J^+-.399(D+2V-6F)1\le0} \tag{3}
$$

便有原题且 $\eta=.001$。核可由三列数值计算，$V,F$ 由表中不同的三元组识别，计算时无须另查第一项素性或输入刘维尔函数。式 (3) 仍是一项两侧相关估计，和只读单边的整除计数有不同的前提。

## 3　主项、阈值与最优性

用向量 $\mu=(1,s,u,v,w,f)^{\mathsf T}$ 表示上表六个质量，$s=\log(8/3)$、$u=\log(3/2)$，$v=B(.4)$、$w=\kappa_3-v$、$f=\kappa_4$，见[四因子校正 §3](C0019-SPLIT.md)。令 $m=\sum_i\mu_i,\ j_0=\sum_i\lambda_i\mu_i$。在参照矩阵 $\mu\mu^{\mathsf T}$ 上，四个核依次给出

$$
\begin{aligned}
 j^+&=j_0+12v^2+18sf+5vw,&j^-&=j_0-4sv-52vf-24wf,\\
 g^-&=1-4v^2-\tfrac92sf-\tfrac74vw,&
 g^+&=1+\tfrac43sv+\tfrac{40}3vf+6wf .
 \end{aligned}
$$

有理区间程序分别从六类乘积直接求和，再与上式核对。得到

$$
\begin{gathered}
 j^-/m=-.19722135615430\ldots,\qquad j^+/m=.18070974556237\ldots,\\
 g^-=.84873741403441\ldots,\qquad g^+=1.16805490175073\ldots .
 \end{gathered}
$$

下表列出用于 (1) 的宽松阈值，所有核的和都除以 $U$。只要五项同时符合右列，(1) 就成立。

| 项 | 参照值，显示至小数点后八位 | Lean 使用的条件 |
| --- | ---: | ---: |
| $2S$ | $5.61454468$ | $\ge5.6144$ |
| $2J^+$ | $1.01460294$ | $\le1.0148$ |
| $2J^-$ | $-1.10730812$ | $\ge-1.1075$ |
| $12G^-$ | $10.18484897$ | $\ge10.1847$ |
| $12G^+$ | $14.01665882$ | $\le14.0168$ |

**有限信息下的最优性。** 设 $M$ 为表中常数列和三列标记构成的 $6\times4$ 矩阵。考虑任意非负对称的 $6\times6$ 实矩阵 $H$，只要求 $HM=\mu\mu^{\mathsf T}M$。这意味着用任意一类对着另一侧的一列标记或常数，得到的总和都准确。此时 $S=m$，上表给出的四个极值界全部可达。

具体令

$$
Z=\begin{pmatrix}2&-6\\-3&8\\0&3\\1&0\\0&-6\\0&1\end{pmatrix},
 \qquad H=\mu\mu^{\mathsf T}
       +Z\begin{pmatrix}x&y\\y&z\end{pmatrix}Z^{\mathsf T}.
$$

直接有 $Z^{\mathsf T}M=0$。取 $x=-v^2,\ y=vw/6,\ z=(3y-sf)/8$，则 $H_{VV}=H_{AF}=H_{VW}=0$，同时达到 $j^+,g^-$。取 $y=-vf,\ x=(sv+8y)/3,\ z=wf/6$，则 $H_{AV}=H_{VF}=H_{WF}=0$，同时达到 $j^-,g^+$。两矩阵其余项的下界分别大于 $.000216$ 和 $.000998$，由有理区间验证。这只说明给定四列的最优性，没有假设这些矩阵能由真实偶数实现。

## 4　把标记卷积放到原区间

以下说明为何可以使用 §1 所列[详细证明](https://github.com/2batsloverandomartifactromps-dotcom/goldbach-frontier/blob/v0.2.0/papers/goldbach-exceptional-set-detailed-proofs.tex)的解析引理。只要标记一侧，另一侧可以整块保留。取

$$
\tfrac15<a<\min(\theta,\tfrac13),\quad
 t=\tfrac15,\quad h=\tfrac35,\quad r=(a-t)/10,\quad
 \lambda_0=r/10,\quad \epsilon=r/1000 .
$$

$\lambda_0$ 是分解参数。取 $L_X=1+\log(2X),\ \ell=\log X$。原文 `eq:param-ledger` 和 `cor:marked-admissible` 需要的

$$
11\epsilon<\lambda_0,\quad 2\lambda_0<1/120,\quad
 4\lambda_0+\epsilon<r<a-\lambda_0,\quad
 h+2r\le(1+a)/2,\quad r+t<a-\lambda_0
$$

均有严格余量。特别地 $t$ 与 $h$ 是分开受限的。

### 4.1　固定两种尺度，直接使用原来的梯形窗

令 $Y$ 为大的 100 的倍数，先限制 $Y\le N\le1.01Y$。把使用标记的一侧叫 $n$，整侧叫 $m'=N-n$，可先利用反射交换。将 $n\in I$ 在 $.52Y$ 处分成两段。

| 标记侧 | 原论文尺度 $X$ | 整侧 $m'$ 的范围 | 使用的窗 |
| --- | --- | --- | --- |
| $n\ge.52Y$ | $Y$ | $[Y/3,.49Y]$ 内 | $w_L$，恒等于 1 的区间为 $[.251X,.499X]$ |
| $n<.52Y$ | $.9Y$ | $[.48Y,.674Y]$ 内 | $w_R$，恒等于 1 的区间为 $[.501X,.999X]$ |

这是原文 `eq:trapezoids` 中的两个窗。$N\in[X,2X]$，标记侧始终在 $[.3X,.8X]$。区间端点用步长小于 $.001Y$ 的固定有理网格作内外逼近，外扩仍在窗的恒一段内。由此只须对有限个形如 $K=(\lfloor\beta X\rfloor,\lfloor\gamma X\rfloor]$ 的标记侧区间作估计。非负权可直接夹逼。任意实系数在取近似以前先拆成各个非负列、非负行类的线性组合。这一步在实际卷积上进行，不要求后面的模型逐点非负。

### 4.2　标记侧与整侧的解析假设

令 $Z=\lceil X^t\rceil$，$\Phi_Z$ 表示没有小于 $Z$ 的素因子。先在平方自由行上用标记侧权

$$
W_X(n)=\ell\mathbf1_K(n)\Phi_Z(n) M_i(n),\qquad M_i\in\{1,X_1,X_2,X_3\}.
$$

对一般整数，标记暂按不同素数及其两两乘积计。令 $M_i$ 只由这些整除列定义。所标的约数 $d$ 至多包含两个素因子，$d\le n^{3/5}\le X^h$。给定 $d$，系数只看 $d$ 是否为素数或两个不同素数的积，以及 $d^5$ 与 $n^2,n^3$ 的比较。可用严格比较和否定表达等号约定。因 $n\le .8X$ 且因子都至少 $X^{1/5}$，标记总数有界。原文 `lem:typeI-intervals`、`lem:exact-decomposition`、`lem:mode-separation` 给出一项 I 型和 $O(L_X^2)$ 个 II 型矩形，分解无余项。I 型外层长度不超过 $X^{h+r}\le X^{(1+a)/2-r}$，内层为有界多个区间的和。II 型短侧 $J'$ 满足 $X^r/2<J'<X^{r+t}\le X^{a-\lambda_0}/4$，模式系数的一范数和两侧系数的最大模都不超过 $X^\epsilon$。

为恢复 $N^{1/5}$ 这个严格筛限，另用同样的单因子列标出 $Z\le p\le(2X)^{1/5}$。因 $N\le 2X$，任何因移动筛限多收的行都带有这一标记。判定是否在此范围只依赖 $X,d$，可直接施加于 $d$。它的参照质量为 $o(1)$，因为份额落在宽 $O(1/\ell)$ 的窄带内。§5 将同时估计这项卷积。含 $p^2\mid n,p\ge X^{1/5}$ 的行至多 $O(X^{4/5})$，对每个目标乘以有界权和 $\ell^2$ 后仍为 $o(X)$，因此最后可以回到按位置计数。

整侧取一个固定的非负素数乘积盒权 $V_X$，包含 $\ell$、相应的 $w_L$ 或 $w_R$ 和原文的互异条件，模型剖面为 $\rho_X$。用 `prop:prime-box-whole`，将其内部的辅助阈值取成 $t'=7/50\in(1/8,1/7)$。它不同于标记侧的 $t$。一次层用原文的 $[0,2)$ 盒。二至四次层按 $\log p_i/\ell$ 坐标取有限个固定盒，盒的下端都可要求超过 $.17$，使物理下截断 $(2X)^{t'}$ 最终自动满足。用有序盒计数后乘 $1/j!$，覆盖所有排列。六类的边界来自有限个超平面，除一次层外在单纯形上皆为零测集。$\log m'/\ell=1+O(1/\ell)$，$\log N/\ell=1+O(1/\ell)$，故可用固定细网格的内外盒夹住原来的类及严格筛限，两个盒质量之差任意小。标在另一侧的列非负且有界。整侧的平方因子薄集也可按上段处理。

### 4.3　一般加法能量传递

取 $Q=\lfloor X^{1/30}\rfloor$，

$$
g_Q(b)=\sum_{d\le Q}\frac{\mu_{\rm Mob}(d)c_d(b)}{\varphi(d)},\qquad
 F_X=\widehat{V_X-\rho_X g_Q},\qquad
 F_{X,d}=\widehat{V_X-\rho_X u_d},\quad
 u_d(b)=\frac{d}{\varphi(d)}\mathbf1_{(b,d)=1}.
$$

$c_d$ 为拉马努金和。变换以正号求和，不归一化，频率在 $\mathbb R/\mathbb Z$。固定整数 $k\ge1$，写 $M_k(A)=|A|^{2k}/E_k(A)$，只对非空集合使用。

现在用 `prop:general-energy-transfer` 第 (1) 项，它允许任意 $A\subset[X,2X]\cap\mathbb Z$，条件是 $M_k(A)\ge X^a$。此处没有直接套用仅以无表示偶数为指标的 `thm:branch-annihilation`。逐项核对如下。

1. 取 $\nu_0=1/60,\ K_0=2,\ B_\eta=5,\ \epsilon_{\rm env}=2\epsilon,\ \delta_{\rm low}=1/200,\ \kappa_0=1/8$。两侧二范数平方均 $\ll X L_X^2$。整侧 `prop:prime-box-whole` 给出全低弧平方积分 $\ll X^{1-1/200}$、高弧上的包络比较 (WF3) 以及步长窗估计 (WF4)。特别地，窗宽 $b$ 时可用 $\ll X L_X^{O(1)}(\max(b,d/X)+X^{-1/8})$，符合 (Wn)。有 $2\epsilon_{\rm env}<\min(\nu_0,a)$ 与 $\kappa_0>2\lambda_0$。
2. 标记侧的 II 型参数由 §4.2 得到。对 I 型，`lem:typeI-spectrum` 中的逐频界是 $\ll X^\epsilon L_X^2(X^{h+r}+X/B)$，$B=q(1+X|\beta|)$ 为原文有理逼近参数。对 $|\widehat A|\ge L_X^{-5}|A|$ 和 $B\ge X^{1/60}$ 的部分，应用 `prop:general-energy-transfer` 第 (1) 项括号内的 I 型估计，或由 `lem:ktuple-schur-triples` 第 (1) 项得平方积分至多

$$
X^{2\epsilon+o(1)}\left(\frac{X^{2(h+r)}}{M_k(A)}+
                   X^{1-1/60}+\frac X{M_k(A)}\right).
$$

   由于 $2(h+r)-a\le1-2r$，可取 $\delta_{\rm thin}=\frac12\min(2r,1/60,a)-2\epsilon>0$。这里重新核对了 (D$_k$)，不需要把不同目标集的谱作包含比较。

因此，对任何固定 $\xi>0$，充分大的 $X$，所有满足上述有效大小条件的目标集 $A$ 都有

$$
\left|\sum_{N\in A}(W_X*(V_X-\rho_Xg_Q))(N)\right|
 \le\int|\widehat W_X||F_X||\widehat A|
 <\xi X |A| .\tag{4}
$$

星号为加法卷积。各个 $W_X,V_X$ 在给定网格和尺度以后固定，不按单个 $N$ 改动。在正负偏差目标上分别使用 (4)。任何一个方向的偏差达到 $\xi X$ 时，这些目标的每个非空子集都满足 $M_k(A)<X^a$。

## 5　模型主项与例外集合并

整侧参照质量记作 $\nu$，标记侧记作 $\mu_i$，都用[主文的单纯形积分](C0019-PARITY.md)。对任意固定 $K$ 的子区间 $K'$ 和 $d\le Q$，在项目零点输入下有

$$
\begin{aligned}
 \sum_{n\in K'} W_X(n)&=\mu_i|K'|+o(X),\\
 \sum_{\substack{n\in K'\\ n\equiv b\bmod d}}W_X(n)
 &=\frac{\mathbf1_{(b,d)=1}}{\varphi(d)}\sum_{n\in K'}W_X(n)
     +O_\delta(X^{9/10+\delta}).
 \end{aligned}\tag{5}
$$

这里 $|K'|$ 计整数，任取小的固定 $\delta>0$。第二式对 $b,d,K'$ 一致。具体地，按有序大素因子元组计，平方行损失 $O(X^{4/5}L_X)$。固定其余素因子的乘积 $u\le X^{4/5}$，最后一个素数的各项条件切出有界多个区间。因 $d<Z$，所留素数落在指定单位类中，非单位类没有行。用零点输入下的素数特征和界（原文 `prop:grh-twisted-smooth` 第一项在高度零处，去高次幂再分部求和），误差 $\ll\sqrt{X/u}L_X^{O(1)}$。对 $u$ 求和得 (5) 第二式。第一式把各因子逐次换成 $dy/\log y$，同一误差估计适用于混合的和与积分，用二进盒分组后只多对数幂。再以总乘积和份额作变量代换即可。额外的窄带列取 $\mu_i=0$。具体替换也见 [C0016 标记估计第四节](../conjectures/C0016-marked.md)。

由 `prop:prime-box-whole` 第一项，$\rho_X$ 的变差及上确界有界，且在这里用到的窗口内 $\rho_X(m')=\nu+O(1/\ell)$。将 $g_Q$ 写成 $\sum_{d\le Q,\ d\mid m'} a_d$，其中

$$
a_d=d\sum_{d\mid r,\ r\le Q}\frac{\mu_{\rm Mob}(r)\mu_{\rm Mob}(r/d)}{\varphi(r)}.
$$

有 $|a_d|\ll L_X^2$。用 (5) 及分部求和，剩余类误差总和是 $O_\delta(Q X^{9/10+\delta}L_X^2)=o(X)$。在主项中先把相同的加权和提出，得到

$$
\begin{aligned}
 (W_X*(\rho_X g_Q))(N)
 &=\left(\sum_{\substack{d\le Q\\(d,N)=1}}\frac{a_d}{\varphi(d)}\right)
                  \left(\mu_i\nu|K|+o(X)\right)+o(X),\\
 \sum_{\substack{d\le Q\\(d,N)=1}}\frac{a_d}{\varphi(d)}
 &=\sum_{r\le Q}\frac{\mu_{\rm Mob}^2(r)c_r(N)}{\varphi(r)^2}
   =\mathfrak S(N)+o(1).
 \end{aligned}
$$

后一行的截尾见[分层估计 §3](C0019-RARE.md)。这是先合并模数再换掉 $\rho_X$，从而不把 $O(1/\ell)$ 的误差乘上绝对权总和。

将 (4) 的误差阈值预先取得足够小，使用 $\mathfrak S(N)$ 有正常数下界，在两段尺度上分别对固定内外区间、整侧内外盒与额外窄带列使用上述公式。移动端点至多改变固定小比例的长度，份额边界只改变任意小的积分。用正计数夹逼后，可对每个预先指定的 $\delta_1>0$ 得到

$$
\left|\frac{1}{U}
 \sum_{\substack{n+m'=N\\\text{两侧过筛且在 }I}} M_i(n)\mathbf1_{\text{类 }j}(m')
       -\mu_i\mu_j\right|<\delta_1
 \quad (i=0,1,2,3,\ j=P,A,B,V,W,F),\tag{6}
$$

其中 $M_0=1$。这里 $\ell/\log N=1+o(1)$，且 $|I|=N/3+O(1)$。每个核是 (6) 中 24 项的固定线性组合，故先取 $\delta_1$ 使误差小于 §3 的五个固定余量，(1) 即得。

最后核对 (2) 的量词。给定任意充分大的尺度 $R$，$[R,2R]$ 可用有界多个 $[Y,1.01Y]$ 覆盖，$Y$ 为 100 的倍数，步长可取不超过 $.005R$ 且与 $R$ 同阶。所有例外都落在有限个由 (4) 得到的单方向偏差集合里，集合数 $H$ 只依赖已固定的网格与精度。任何非空例外子集 $A$ 都有一个大小至少 $|A|/H$ 的部分 $A'$ 落在其中一个集合上。由于能量计非负项，

$$
E_k(A)\ge E_k(A')>|A'|^{2k}X^{-a}
           \gg_{k,H}|A|^{2k}R^{-a}\ge |A|^{2k}R^{-\theta}
$$

最后一步连同隐含常数在充分大 $R$ 时成立，因为 $a<\theta$。对单元素集合，$M_k=1$，(4) 的前提失效。要将结论用于每个充分大的偶数，仍需直接控制 (3) 或提供能排除单个例外的新信息。
