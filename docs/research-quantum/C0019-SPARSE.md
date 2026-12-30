# C0019　预先指定平方、立方或其他多项式步长后还剩多少例外

整理　**Le Cao**　·　[首页](../../README.md) · [总索引](../README.md) · [D40　五次方根筛与奇偶性](../five-research/D.md)

2026-12-29 · [档案](../conjectures/C0019.md) · [索引](../conjectures/README.md) · [原短窗](C0019-ISOLATE.md) · [六张邻表](C0019-PATTERNS.md) · 复算 · Lean · [工作记录](../worklog/2026-12-26-rough-parity.md)

**问题。** 长度 $H$ 的窗口里即使只有 $O_A(H/\log^A N)$ 个异常，这个上界仍装得下窗内**全部**平方位置。需要一条能直接用在稀疏名单上的界。下面把[平方位移筛 §2](../assets/SQUARE-SHIFT-SIEVE.md)、[能量 §1–2](../assets/SQUARE-SHIFT-ENERGY.md)、[短窗文献输入](../assets/GOLDBACH-ENERGY-INPUTS.md)和[前一轮的条件筛权](C0019-PATTERNS.md)合在一起。解析部分是纸面推导，未作独立同行审查。

## 1　结论及量词

沿用 $Q_M,S_M,J_M,U_M$ 的[原定义](C0019-ISOLATE.md)。$M$ 为偶数，$Q_M$ 按补数编号，$S_M=\#Q_M$，$J_M=\sum_{q\in Q_M}(-1)^{\Omega(q)}$。$U_M=\mathfrak S(M)M/(3\log^2 M)$。固定

$$
8/33<\beta<1,\qquad L=\log N,\qquad H=\lfloor N^\beta\rfloor .
$$

对**每个**充分大偶数 $N$，包括假想的例外中心，有以下结论。

* 任意固定 $C>0$。在 $[N-CH,N+CH]$ 里，$J_M\ge-.0017S_M$ 的偶数至多 $O_A(H/L^A)$ 个，$A>0$ 任意固定。原[短窗 §4.1–4.2](C0019-ISOLATE.md)为 $\beta>1/3$。例如现在可取 $\beta=1/4$。这与[§4.3](C0019-ISOLATE.md)在 $\beta>2/15$ 只保证正比例过关的结论不同。
* 任意固定整数 $d\ge1$。设 $Y\asymp H^{1/d}$，$P(j)$ 为 $d$ 次整系数多项式，$1\le j\le Y$ 时 $|P(j)|\le CH$。在所有 $N+P(j)$ 为偶数的下标中，满足 $J_{N+P(j)}\ge-.0017S_{N+P(j)}$ 的至多 $O_A(Y/L^A)$ 个。常数允许依赖 $d,C,\beta$ 和比较常数，对系数一致。可同步指定固定有限个这样的多项式。比如 $N\pm2j^2,\ N\pm 4j^2$，或另取 $Y$ 用 $N\pm2j^3$。
* 对任意固定 $d\ge1$ 和有限份非零整数 $b$，可固定一个小素数乘积 $W$。取 $h_j=2(Wj)^d$，$1\le j\le Y=\lfloor(H/2)^{1/d}/W\rfloor$。若 $J_N>.39968S_N$，可使至少 $90\%$ 的下标同时满足

$$
\begin{aligned}
   &J_{N+b h_j}<-.0017S_{N+b h_j},\\
   &D_{j,b}=Q_N\cap Q_{N+b h_j},\qquad \#D_{j,b}\asymp U_N/L,\\
   &\sum_{q\in D_{j,b}}(-1)^{\Omega(q)}>.39967\#D_{j,b}.
   \end{aligned}\tag{1}
$$

  此处对每个 $b$ 分开取交集，步长下标相同。比例可换成任意固定小于 1 的正数，$W$ 随要求而变。没有声称多个 $D_{j,b}$ 的交集也满足 (1)，也没有在稀疏步长上使用[六格联合结论](C0019-PATTERNS.md)。那里控制的联合条件更多。

这里不使用项目零点假设。以 $\beta=1/4,d=2$ 为例，前两项分别给出 $O_A(N^{1/4}/L^A)$ 与 $O_A(N^{1/8}/L^A)$，第二项特指平方名单。二者都容许给定的单点失败。$8/33$ 是下文输入的使用范围，没有最优性主张。

## 2　保留单列的局部傅里叶估计

设 $X=N/3,\ I=(X,2X]$，$R=\exp((\log X)^{1/10})$，$P_R=\prod_{\ell<R}\ell$，$\ell$ 专指素数。置

$$
\Lambda^\sharp(n)=\frac{P_R}{\varphi(P_R)}\mathbf1_{(n,P_R)=1},\quad
 g=(\Lambda-\Lambda^\sharp)\mathbf1_I,\quad
 \widehat f(\xi)=\sum_n f(n)e^{2\pi i n\xi}.
$$

对任意固定 $A>0$，

$$
\boxed{\displaystyle
 \sup_{\xi_0}\int_{\|\xi-\xi_0\|\le 1/H}|\widehat g(\xi)|^2\,d\xi
 \ll_A N L^{-A}.} \tag{2}
$$

$\|\cdot\|$ 为到最近整数的距离，圆周上用概率测度。关键是从[本地文献表](../assets/GOLDBACH-ENERGY-INPUTS.md)回到 Matomäki、Radziwiłł、Tao 的[命题 3.4 和 4.1，v3 第 35–37 页](https://arxiv.org/pdf/1707.01315v3#page=35)。只套该文两份素数权的哥德巴赫结论，不能把其中一侧任意改成带号行。

### 2.1　对素数权用原文两条小弧估计

令 $Q=(\log X)^B,\ \Delta=X^{-1}(\log X)^{B'}$。依次取足够大的 $B$、$B'$，允许依赖目标节省。以分母 $q\le Q$ 的既约分数为中心，半径 $\Delta$ 的弧为大弧，余下为小弧。令 $0<\epsilon<\beta-8/33$ 足够小。给定一段式 (2) 的弧，按 Dirichlet 逼近写中心为 $a/q+\gamma$，$q\le Q,\ |\gamma|\le1/(qQ)$，分数既约。

* 若 $|\gamma|\le X^{-1/6-\epsilon}$，该弧的小弧部分相对 $a/q$ 的距离介于 $\Delta$ 与 $2X^{-1/6-\epsilon}$。用命题 3.4(i) 式 (62)。
* 若 $|\gamma|>X^{-1/6-\epsilon}$，用命题 3.4(ii) 式 (63)，取 $\sigma=8/33$。所需半径 $1/H\ll X^{-8/33-\epsilon}$。

两次都取原文 $f=\Lambda\mathbf1_I$，得到小弧部分的积分 $\ll_A NL^{-A}$。这里按两条显示公式的适用区间分开。大弧 $\xi=a/q+\theta$ 上，命题 4.1 与求和、积分之差 $O(1+X|\theta|)$ 给出，任意固定 $D_0>0$，

$$
\widehat{\Lambda\mathbf1_I}(\xi)
   =\frac{\mu(q)}{\varphi(q)} V(\theta)+O_{D_0,B,B'}(N L^{-D_0}),
 \qquad V(\theta)=\sum_{n\in I} e^{2\pi i n\theta}.
$$

固定大弧参数后再选 $D_0$，大弧总长度 $O(Q^2\Delta)$ 足以吸收误差平方。该输入没有有效起点。

### 2.2　截短整除模型时要控制平方和

取 $\eta=1/100,\ D=\lfloor N^\eta\rfloor$。用 Ramanujan 和 $c_r(n)=\sum_{(a,r)=1\bmod r}e^{2\pi i an/r}$，逐素数相乘有

$$
\Lambda^\sharp(n)=\prod_{\ell<R}\left(1-\frac{c_\ell(n)}{\ell-1}\right)
  =\sum_{r\mid P_R}\frac{\mu(r)c_r(n)}{\varphi(r)}.
$$

令 $\kappa=1/\log R$。截去 $r>D$ 的尾项绝对值至多

$$
D^{-\kappa}\prod_{\ell<R}\left(1+\ell^\kappa
 \frac{|c_\ell(n)|}{\ell-1}\right).
$$

因 $\ell^\kappa\le e$ 且 $|c_\ell(n)|/(\ell-1)\le\mathbf1_{\ell\mid n}+1/(\ell-1)$，乘积的平方至多 $\prod_{\ell<R}(1+C_1/\ell)(1+C_1\mathbf1_{\ell\mid n})$。展开第二部分，在 $1\le n\le2X$ 按倍数最多 $2X/d$ 个求和，再用素数倒数和，得总和 $O(NL^{O(1)})$。而 $D^{-2\kappa}$ 比任何固定对数负幂都小。Parseval 给出尾项在整个频率圆上的平方积分 $\ll_A NL^{-A}$。

留下的傅里叶和是各既约分数 $a/r$ 处 $\mu(r)V(\xi-a/r)/\varphi(r)$ 的和，$r\le D,\ r\mid P_R$。分数间距至少 $D^{-2}$，$|V(\theta)|\ll\min(N,\|\theta\|^{-1})$。对任一式 (2) 的小窗口，只需单独保留离其中心最近的一个分数。其余项由间距及调和和一致为 $O(D^2 L)$，平方积分可忽略。若该分数的 $r>Q$，单项的全圆平方积分 $\ll N/\varphi(r)^2\ll N/Q$，因 $\varphi(r)\gg\sqrt r$。若 $r\le Q$，在其大弧外该单项平方积分为 $O(1/\Delta)$。大弧内它与 §2.1 的主项相同，若 $q$ 不平方自由，两边主项均为零。更精确地，可在找最近分数时先把全部 $r\le Q$ 的零系数分数也放入列表，因 $Q<R$ 而不改变和。$H^{-1}+\Delta=o(D^{-2})$，故所遇大弧只能属于这个最近分数。至此得到 (2)。

## 3　从小弧上的二次矩到稀疏目标

对任意有限目标列 $\mathcal M=(M_1,\ldots,M_Y)$，允许重复，均在 $[N-CH,N+CH]$ 内。定义 $E_k(\mathcal M)$ 为 $k$ 项和相等的有序两组下标数，按下标计重。对于支撑在 $I$ 上、绝对值至多 2 的任意**固定**行函数 $a$，所有固定整数 $k\ge1$ 和 $A>0$，有

$$
\boxed{\displaystyle
 \sum_{i=1}^Y |(a*g)(M_i)|
   \ll_{A,k,C} NL^{-A}\big(H E_k(\mathcal M)\big)^{1/(2k)} .} \tag{3}
$$

这一步把[平方位移筛的全圆论证](../assets/SQUARE-SHIFT-SIEVE.md)改为 (2) 的局部平方积分。

对每个输出选模至多 1 的复数 $u_i$ 吸收相位，置 $T(\xi)=\sum_i u_i e^{-2\pi i(M_i-N)\xi}$。由柯西和以 $|\widehat g|^2 d\xi$ 为测度的 Hölder，左端至多

$$
\|\widehat a\|_2\ \|\widehat g\|_2^{1-1/k}
    \left(\int|\widehat g|^2|T|^{2k}\right)^{1/(2k)} .
$$

$k=1$ 时省去中间因子。前两项用 $\|\widehat a\|_2\le2\sqrt N$、$\|\widehat g\|_2\ll\sqrt N L$。将圆周等分为 $H$ 段 $B$，令 $F=T^k$。对 $|F|^2$ 用平均值加全变差，得

$$
\sum_B\sup_B |F|^2\le H\|F\|_2^2+2\|F\|_2\|F'\|_2
    \ll_{k,C} H\|F\|_2^2\le O_{k,C}(H E_k(\mathcal M)).
$$

导数界由频率至多 $kCH$ 及 Parseval，末步展开同和项。逐段用 (2)，把其中对数幂先取得足够大，得到 (3)。

**真正适用于本题例外集的能量下界。** 令 $\mathcal B$ 是这段窗口内任意一些满足 $J_M\ge-.0017 S_M$ 的偶数，不重复。原[短窗 §4.2 式 (10)–(11)](C0019-ISOLATE.md)对四列的模型主项逐偶数成立，只需 $H\ll N^{1-\epsilon}$。取

$$
a(q)=\mathbf1_{N/3<q<2N/3,\ P^-(q)^5>N}\big((-1)^{\Omega(q)}+.0017\big).
$$

对每个 $M\in\mathcal B$，模型和为

$$
\big(j_0+.0017m_0+o(1)\big)\mathfrak S(M)N/(3L)
 \quad\text{其中}\quad j_0<-.0049109,\quad m_0<2.807273 .
$$

其系数小于 $-.00013$。模型的 $M-q\in I$ 限制只需付 $O((H+1)L)$。实际素数权和为 $L(J_M+.0017 S_M)+O(S_M+(H+N^{4/5})L+\sqrt N L^2)$，用 $S_M\ll U_M$。两次端点、移动的五次根和高次幂费用都为 $o(U_M L)$。所以 $(a*g)(M)\gg N/L$，常数对中心一致。将 $\mathcal B$ 自己作为 (3) 的目标列，得

$$
E_k(\mathcal B)\gg_{A,k,C} \frac{(\#\mathcal B)^{2k}}{H}\,L^A .\tag{4}
$$

$k=1$ 时即得 §1 第一项。这里没有调用针对零表示偶数的能量猜设。$k$ 固定且 $H$ 仍是幂长，单点的能量为 1，完全符合 (4)。

## 4　为什么可以指定任意固定次数

只需 $E_k(\mathcal M)\ll_d Y^{2k-d}(1+\log Y)^{O_d(1)}$ 对某个固定 $k$ 成立。把整列代进 (3)，利用 $H\asymp Y^d$，每个异常下标至少花费常数倍 $N/L$，就得到 §1 第二项。对只取偶数的子列，能量只会减小。

**平方的短证明。** 对 $P(j)=2j^2$，由[平方位移能量 §2](../assets/SQUARE-SHIFT-ENERGY.md)的差分法，非零差 $(i-j)(i+j)$ 的重数不超过 $\tau(|i^2-j^2|)$。零差重数为 $Y$。故

$$
E_2\ll Y^2+\sum_{n\le Y^2}\tau(n)^2\ll Y^2(1+\log Y)^3 .
$$

用总和代替逐项的 $N^{o(1)}$ 很重要，否则未必保住对数节省。

**一般次数。** 一次式取 $k=1$。对 $d\ge2$，设 $a_d\ne0$ 为最高次系数，$S(\xi)=\sum_{j\le Y}e^{2\pi i P(j)\xi}$，$\theta=d!a_d\xi$，$M=Y^{d-1}$，$B=2^{d-1}$。有限差分和几何级数给出

$$
(|S|/Y)^B\ll_d Y^{-1}
   + Y^{-d}\sum_{r\le M}\tau_{d-1}(r)\min(Y,\|r\theta\|^{-1}) . \tag{5}
$$

距离为零时取 $Y$。具体地，平方后按差 $h$ 分组，零差贡献至多 $Y$。做 $u$ 次后，非零差组的和为每个 $1\le h_i\le Y$ 的 $u$ 阶差分指数和绝对值之和，前面至多有常数倍 $Y^{2^u-u-1}$。再平方用柯西付 $Y^u$，内层重新按差分组。零差部分和原有误差总计 $O_d(Y^{2^{u+1}-1})$，新非零差系数为 $Y^{2^{u+1}-(u+1)-1}$ 量级。各内区间仍为整数区间或空集。取 $u=d-1$，线性相位系数为 $h_1\cdots h_{d-1}\theta$，按乘积分组得 (5)。

$\tau_u(r)$ 计有序 $u$ 因子分解，$\tau_u^2\le\tau_{u^2}$。给定同积的两个有序分解，对每个素因子的两套指数作行和、列和，按固定次序贪心填非负整数矩阵，矩阵能恢复原来的两套边际。合并各素因子即给出单射。因此
$\sum_{r\le M}\tau_u(r)^2\le M(1+\log M)^{u^2-1}$，逐个求和前 $u^2-1$ 项即可。

若 $|\theta-a/q|\le q^{-2}$，$(a,q)=1$，把 $r$ 划成长度 $\max(1,\lfloor q/2\rfloor)$ 的段。每段的 $r\theta$ 在圆上相隔至少 $1/(2q)$。最靠近零的点先付 $O(Y^2)$，其余按距离顺序求和，$\sum_{u\ge1}\min(Y,q/u)^2\ll qY$，于是

$$
\sum_{r\le M}\min(Y,\|r\theta\|^{-1})^2
 \ll (M/q+1)(Y^2+qY).
$$

在 (5) 上用柯西并代入这两个估计，可取 $K=C_d(1+\log Y)^{(d-1)^2}$，使

$$
V=(|S|/Y)^{2^d}\le K(1/Y+1/q+q/Y^d). \tag{6}
$$

若 $8K/Y\le v\le1$，在 $V>v$ 处取 Dirichlet 逼近，分母上限 $Q_0=\lfloor Y^d v/(4K)\rfloor$，$\|q\theta\|\le1/Q_0$。由 (6) 必有 $q\le 2K/v$。每个 $q$ 的条件在 $\xi$ 圆周上的测度至多 $2/Q_0$，因为 $qd!a_d$ 是非零整数。因此

$$
\Pr(V>v)\ll K^2/(Y^d v^2).
$$

在 $8K/Y$ 以下用 1，以上积分，得到
$\int V^{d+1}\ll_d(8K/Y)^{d+1}+K^2/Y^d$。取 $k=2^{d-1}(d+1)$，展开 $\int |S|^{2k}=E_k$ 就够了。未用带任意小幂损失替代对数界。

## 5　同一平方或高次幂步长上的共有行

现在证明 §1 第三项。与[六张邻表 §3](C0019-PATTERNS.md)一样，$w$ 先固定，$N$ 充分大，再令 $w$ 增大。取

$$
W=\prod_{\ell\le w}\ell,\quad Z=W/\varphi(W),\quad
 h_j=2(Wj)^d,\quad Y=\lfloor(H/2)^{1/d}/W\rfloor .
$$

固定 $b\ne0$。令 $m\in I$，$A(m)$ 为任意绝对值至多 1 的列，支撑在 $P^-(m(N-m))>N^\alpha$ 上，$\alpha>0$ 固定，列不能依 $j$ 改变。记 $U=U_N$。要证

$$
\frac1Y\sum_{j\le Y}\left|
 \frac LZ\sum_m A(m)\mathbf1_{\mathbb P}(m+b h_j)-\sum_m A(m)
 \right|=o_{w\to\infty}(1)U .\tag{7}
$$

若 $\alpha\ge1/2$，只需降为 $1/3$ 以扩大允许支撑。对 $a(q)=A(N-q)$ 用 (3)、§4，去掉开闭端点至多一行。此处 $H\asymp_{w,d}Y^d$，所以先对固定 $w$ 就可把 $\Lambda(m+b h_j)$ 换为 $\Lambda^\sharp(m+b h_j)$，平均误差 $\ll_{A_0,w} NL^{-A_0}$，$A_0$ 任意。去掉 $I$ 的截断多付 $O_b((H+1)L)$。去高次幂的代价至多 $O(\sqrt N L^2)$。最后按 §6 处理 $\log$ 权，先只研究整除模型。

### 5.1　平均 $j$ 后的局部乘积

在支撑上，$\ell\le w$ 的因子恒贡献 $Z$。对 $w<\ell<R$，令

$$
u_\ell(m,j)=\frac{\ell}{\ell-1}\mathbf1_{\ell\nmid m+b h_j},\qquad
 K(m,j)=\prod_{w<\ell<R}u_\ell(m,j).
$$

于是 $\Lambda^\sharp(m+b h_j)/Z=K(m,j)$。对 $r=1,2$ 与任意固定的 $m_1,\ldots,m_r$，允许相等，定义

$$
T_\ell(\mathbf m)=\mathbb E_{j\bmod\ell}\prod_{i=1}^r u_\ell(m_i,j),
 \qquad T(\mathbf m)=\prod_{w<\ell<R}T_\ell(\mathbf m).
$$

这里 $T$ 与前面用过的指数和无关。取 $w$ 大于 $2,d,|b|$。模 $\ell$ 每个多项式至多有 $d$ 个根，故 $T_\ell=1+O_d(1/\ell)$ 一致成立，且

$$
\mathbb E_{1\le j\le Y}\prod_{i=1}^r K(m_i,j)
   =T(\mathbf m)+O_{A_0,w}(L^{-A_0}) . \tag{8}
$$

证明时对各素数的根集并做容斥。取相邻奇偶两个截断层，层数为 $\lfloor\sqrt L\rfloor+O(1)$。模数为 $s$ 的平方自由项，剩余类数至多 $(2d)^{\omega(s)}$，实际均值与完全均值之差至多此数除以 $Y$。总计 $Y^{-1}\exp(O_d(\sqrt L\log R))=N^{-\beta/d+o(1)}$。完全乘积的第 $t$ 层绝对质量至多 $(\sum_{\ell<R}2d/\ell)^t/t!$，在截断层小于任何给定对数负幂。乘回 $\prod(\ell/(\ell-1))^r\ll L^{O(1)}$ 后仍然如此。这一步只说明对每组输入有一个主项，不能假定该主项逐组等于 1。

### 5.2　局部乘积在真实稀疏行上的二次矩

记 $\mathcal R$ 为 §5 的全部可用 $m$。需证明对 $r=1,2$ 有

$$
\sum_{\mathbf m\in\mathcal R^r}\big(T(\mathbf m)-1\big)^2
   \ll_{\alpha,d} U^r/w+o_{N\to\infty;w}(U^r). \tag{9}
$$

先把各 $m_i$ 限定在模 $W$ 可用的类，写 $m_i=W x_i+a_i$，各 $x_i$ 独立遍历长度 $\asymp N/W$ 的区间。给每个 $x_i$ 用[六张邻表式 (4)](C0019-PATTERNS.md)的双类权 $\rho_i$，筛到 $D_1=\lfloor N^{\delta}\rfloor$，$0<\delta<\min(\alpha,1/20)$。最终 $R<D_1$。

**完全平均。** 固定 $\ell\in(w,R)$，在独立均匀的 $m_i\bmod\ell$ 上，$\mathbb E T_\ell=1$，因为固定 $j$ 后每个 $u_\ell$ 的均值为 1。令 $B_\ell$ 为这 $r$ 个输入各自命中 $0,N$ 的标记向量。对 $e=1,2$，

$$
|T_\ell^e-1|\ll_d1/\ell,\quad
 \mathbb E(T_\ell^e-1)=O_d(\ell^{-2}),\quad
 \Pr(B_\ell\ne0)\le 2r/\ell.
$$

给标记向量的分布加权 $T_\ell^e$，其与原分布的绝对差之和为 $O_d(\ell^{-2})$。非零向量用第一、三界，零向量用总均值扣除其余。各素数处各自写成原分布加带号差，对任意选出的差集 $E$，剩余的 $\rho_i$ 条件平均之积至多 $4^{r\#E}$，见[条件平方和式 (5)](C0019-PATTERNS.md)。故

$$
\mathbb E_{\rm CRT}\Big(\prod_i\rho_i\Big)T^e=1+O_d(1/w)\quad(e=1,2).
$$

$e=0$ 时均值恰为 1。在完全平均中，$i$ 不同的自变量即使取了相同的整数值，仍按独立抽取计数，未去掉对角。

**有限区间。** 展开 $T^e=\prod(1+(T_\ell^e-1))$。固定 $e=1,2$，所有项上确界的总和至多 $L^{O_d(1)}$。只保留素数乘积 $\le D_1$ 的项，所删的上确界之和至多

$$
D_1^{-1/\log R}\prod_{\ell<R}(1+O_d(\ell^{1/\log R}/\ell))
 \ll_{A_0,w} L^{-A_0}.
$$

先在**未展开**的非负权积下支付这笔误差。该权积均值为 $1+o(1)$，因为输入彼此分离，单个均值由 (4) 的平方展开，周期至多 $D_1^2$、项数至多 $D_1^2$，故误差 $O(D_1^4 W/N)$。对保留部分再展开全部 $\rho_i$，至多 $D_1^{2r}$ 项，每项与一个已保留因子合并的周期至多 $D_1^{2r+1}$。逐变量从区间平均换为完全平均总费用

$$
\ll_{w,d} D_1^{4r+1}L^{O_d(1)}/N=o(1).
$$

全剩余系上的尾项同样先用权积非负和均值 1。合并 $e=0,1,2$ 得带权二次矩 $O_d(1/w)+o(1)$。

所有可用的 $\mathbf m$ 上权积至少为常数倍
$\big(L^2/(Z^2F_{>w}(N))\big)^r$，由[双类筛下界](C0019-PATTERNS.md)。每个变量可用余类的比例至多 $Z^{-2} F_{\le w}(N)$，其中 $F_{\le w}(N)$ 是 $N/\varphi(N)$ 中素数 $\le w$ 的部分，$F_{>w}$ 是其余部分。撤去权、加回余类，正好得到 (9)。不能把 $K$ 的单个素数处平均当成 $\mathcal R$ 上的精确均匀分布。

## 6　收回共享行

由有限筛上界 $\#\mathcal R\ll_\alpha U$ 和 (9)，柯西给出 $\sum_{\mathcal R^r}|T-1|\ll U^r/\sqrt w+o(U^r)$。展开下式的绝对值平方，用 (8) 将二点和两个单点项分别换成对应 $T$，得

$$
\mathbb E_{j\le Y}\left|\sum_m A(m)(K(m,j)-1)\right|^2
 \ll_{\alpha,d} U^2/\sqrt w+o_{N\to\infty;w}(U^2). \tag{10}
$$

例如一对 $m,m'$ 的核为 $T(m,m')-T(m)-T(m')+1$ 加 (8) 误差，按三项距 1 的绝对值估计即可。由此得 (7) 带对数素数权的版本。对 $|A|$ 重做，可知加权绝对计数均值 $O(U)$，实际对数换为 $L$ 的均值误差为 $O(U/L)$。这就证明 (7)。

取 $m=N-q$，$A(m)$ 依次为 $q\in Q_N$ 的指示与该指示乘上 $(-1)^{\Omega(q)}$。在移动边界上付 $O_b(H+N^{4/5})=o(U/L)$，见[六张邻表 §3](C0019-PATTERNS.md)。对固定有限份 $b$ 同时使用 (7) 及 Markov 不等式，把每个归一化误差压到 $10^{-6}U$，先要求失败比例之和小于 $.05$，再固定 $W$。由传递余量和 $1.6U\le S_N\le4.1U$，这些步长满足 (1) 的共有部分要求。现在用 §1 第二项，$P(j)=2b(Wj)^d$，整表负号要求失败的比例趋零。两者合并即证。

**范围。** 先选定 $W$ 的作用，是避免 $m+b h_j$ 在有限批小素数处系统性地离开原来的可用类。§1 第二项只问整张表，完全不需要这个限制。§1 第三项各交集仍只占邻表的 $o(1)$，因为 $U/U_{N+b h_j}\ll 1+\log\log N$。即使每条指定的稀疏名单上几乎全部整表都正常，(10) 也没有让中心本身过关。

## 7　分别有共有行，为什么不等于有同一行

直接按原筛算 $86$，取 $h=8=2\cdot2^2$。$Q_{78}\cap Q_{86}=\{49\}$，$Q_{86}\cap Q_{94}=\{33,57\}$。两侧各自的平均都是 $+1$，三者交集为空。三张完整表按 $78,86,94$ 排序分别为 $(S,J)=(6,-2),(7,3),(7,1)$。这说明 (1) 的同一步长不够推出同一批补数。例子不会否定[六格结论](C0019-PATTERNS.md)，那里对步长另作了选择。

脚本在模 $2310$ 的完整周期上核对 73,920 个约数项。对一至四次幂的四套参数，在模 $385$ 的完全剩余系上每套逐一核对 148,225 个有序输入对，包括对角。用根集乘积和直接枚举比较，再检验带号协方差与条件权二次矩。重复值保留原下标，核对了平方二阶和一般取法中的二次六阶、三次十六阶能量。

大档另在 $352,354,\ldots,1000$ 各取 $d=1,2,3,4$、$h=2j^d,\ 1\le j\le15,\ 4h\le N$。按 $(N,d,j)$ 计 9,718 个组合，包括不同来源的相同步长。其中两边各自有共有行的 5,199 个，三重交集仍为空的有 2,325 个。这些用于检查名单双侧的区别，没有据此估计渐近比例。

Lean直接使用 `candidates` 核对 86 的例子，另证同和计数、差分、模型主项余量、协方差和分母门槛等，共 11 条有限推论。没有形式化短段傅里叶定理、渐近分析或排除单点。
