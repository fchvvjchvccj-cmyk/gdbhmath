# C0019　同一个偶数逐个换小素数，两次非负核估计

整理　**Le Cao**　·　[首页](../../README.md) · [总索引](../README.md) · [D68　五次方根筛与奇偶性](../five-research/D.md)

2026-12-29 · [档案](../conjectures/C0019.md) · [索引](../conjectures/README.md) · 整数核验 · 有限引理 · [复算记录](../worklog/2026-12-26-rough-parity.md)

固定要研究的偶数 $N$。原来拿素数 $p$ 去减，现在拿 $\ell p$ 去减，$\ell$ 也取素数。逐个 $\ell$ 单独统计，偏高和偏低**都算失败**。在下述解析输入下，只需让 $\ell$ 约为对数的一个固定次幂，除了至多对数幂个目标以外，每个目标对几乎所有这些 $\ell$ 都恢复四层正常比例。适用于原来越线的点，前提是它没落在这批另计的例外里。

本篇没有控制 $\ell=1$，也没有给原越线集合新的对数幂计数界。对照[原越线计数](C0019-DIRECTED.md)、[固定正幂的小素数区间](C0019-BAND.md)。下文既容许将每个小素数独立记号，又不需对每个小素数分别估计后再加结果。

## 1　逐个替换和数量界

令 $X\le N\le2X$，$N$ 偶，$L=\log X$，$I=(N/3,2N/3)$，$U=\mathfrak S(N)N/(3\log^2 N)$。$Y_j(q)$ 表示 $q$ 的最小素因子大于 $N^{1/5}$ 且恰有 $j$ 个素因子，计重数。对 $\ell=1$ 或素数 $\ell$ 定义

$$
C_{j,\ell}=\sum_{\substack{p\ {\rm prime}\\N-\ell p\in I}} Y_j(N-\ell p),\qquad
 B_{j,\ell}=\ell\frac{\log(N/\ell)}{\log N}\frac{C_{j,\ell}}U,\qquad
 S_\ell=\sum_{j=1}^4 B_{j,\ell},\quad J_\ell=\sum_{j=1}^4(-1)^jB_{j,\ell}.
 \tag{1}
$$

所以 $S_1=S/U,\ J_1=J/U$。$b_j=b_j(5)$ 见[单列质量](C0019-COMPOSITE.md)。固定 $1\le s\le4,\ \epsilon>0$，称 $(N,\ell)$ 失败，若 $\max_{j\le s}|B_{j,\ell}-b_j|\ge\epsilon$。不剔除 $\ell\mid N$ 这一显然的坏情形。

**计数结论。** 假定 §3 的扭曲素数和输入。取整数 $L^6\le Y\le X^{.19}$，任意目标集合 $\mathcal E\subset[X,2X]\cap2\mathbb Z$。有

$$
\#\{(N,\ell)\text{ 失败}:N\in\mathcal E,\ Y<\ell\le2Y,\ \ell\ {\rm prime}\}
 \ll_\epsilon Y^2 L^2+
       \sqrt{\frac{Y}{\log Y}}L^{2s+1}\#\mathcal E .
 \tag{2}
$$

这里的数目按有序对计算。取 $\mathcal E$ 为失败素数个数大于第二项系数的充分大常数倍的那些目标，吸收该项，得到

$$
\begin{aligned}
 &\text{除至多 } O_\epsilon\!\left(Y^{3/2}\sqrt{\log Y}\,L^{1-2s}\right)
       \text{ 个目标外，每个目标}\\
 &\qquad \frac{\#\{\ell\in(Y,2Y]\text{ 失败}\}}{\pi(2Y)-\pi(Y)}
       \ll_\epsilon L^{2s+1}\sqrt{\frac{\log Y}Y}.
 \end{aligned}
 \tag{3}
$$

式 (3) 还可同时覆盖 $Y_0\le Y\le H\le X^{.19}$ 的所有实截点，取 $Y_0$ 为满足下限的整数。例外数用 $H$ 代 $Y$，失败率仍用实际 $Y$。把 $Y_0,2Y_0,\dots$ 的例外取并集，费用是几何级数。任一目标窗口由其中相邻两段覆盖，必要时最后一段的起点至多 $2X^{.19}$，证明中的 $.19$ 对固定倍长不变。

**两个读法。** 取 $Y=\lceil L^{4s+2}(\log L)^2\rceil$，$\epsilon=10^{-6}$。失败比例为 $O(1/\sqrt{\log L})$。下面都是充分大时的断言，常数和起点没有数值化。

| 检查到的层 $s$ | $Y$ 的主尺度 | 允许另计的目标数 | 对每个其余目标，比例趋于 1 的小素数满足 |
|---|---|---|---|
| 1 | $L^6(\log L)^2$ | $O(L^8(\log L)^{7/2})$ | $N=\ell p+q$，$p,q$ 均素数，$q\in I$，首层偏差 $<10^{-6}$ |
| 4 | $L^{18}(\log L)^2$ | $O(L^{20}(\log L)^{7/2})$ | 四层各自偏差 $<10^{-6}$，$J_\ell<-.00174 S_\ell$ |

后一行还给

$$
B_{1,\ell}+B_{3,\ell}-\frac{938}{2187}(B_{2,\ell}+B_{4,\ell})>.80512 .
 \tag{4}
$$

若原来 $J_1>.39968S_1$，同一式左边在 $\ell=1$ 为负。因此能把原来的异常跟着替换一起带过去的，至多是很小一部分小素数，或原目标本身落在 (3) 另计的集合。注意 $N=\ell p+q$ 并不给 $N=p'+q'$。

## 2　两次非负核，对每个乘数和目标分别选方向

设 $x\asymp X$，$MJ\asymp x$，$M,J$ 为正整数，$\mathcal S\subset(J,2J]\cap\mathbb Z$。令 $e(t)=\exp(2\pi it)$，$\widehat f(\alpha)=\sum_u f(u)e(u\alpha)$，积分用单位圆归一化测度。用

$$
K_D(\alpha)=\sum_{|r|<D}(1-|r|/D)e(r\alpha)
           =D^{-1}\left|\sum_{0\le j<D}e(j\alpha)\right|^2.
$$

设 $F$ 为任意平方可积函数。$V_n$ 可以随 $n\in\mathcal S$ 改变。对序列 $a_m$ 写

$$
T=\sum_{M<m\le2M}a_m\sum_{n\in\mathcal S}
       \int F(\alpha)V_n(\alpha)e(mn\alpha)\,d\alpha .
$$

将 $|V_n(\gamma)|^2$ 的 Fourier 系数记为 $\rho_n(h)$，先取三角多项式即可。则

$$
|T|^2\le 4\|a\|_2^2
 \sum_{|r|<4M}\left(\sum_{n\in\mathcal S}|\rho_n(rn)|\right)
                   \int |F(\alpha)|^2 K_{4J}(r\alpha)\,d\alpha .
 \tag{5}
$$

证明时先对 $m$ 作 Cauchy。不带 $a_m$ 的平方和补至 $|m|<4M$，乘 $2(1-|m|/(4M))$。展开得到非负核 $K_{4M}(n\alpha-n'\gamma)$。取绝对值后把其余四个因子配成

$$
2|F(\alpha)V_n(\alpha) F(\gamma)V_{n'}(\gamma)|
 \le |F(\alpha)|^2 |V_{n'}(\gamma)|^2+|F(\gamma)|^2 |V_n(\alpha)|^2.
$$

两项交换 $(n,\alpha),(n',\gamma)$ 后完全一样。保留第一项时，**只有 $n'$ 还带着目标选择**。只把 $n$ 补至 $|n|<4J$，给权 $2(1-|n|/(4J))$，此时仍由核的非负性控制。再展开第一个核。对 $\gamma$ 的积分给 $\rho_{n'}(rn')$，对 $n$ 的加权和给第二个非负核。去掉 $r$ 的三角权得到 (5)。不能在扩充 $n$ 前先把第一个核拆成各自取绝对值的指数项。

特别地，若 $V_n=\overline{\widehat v_n}$，$|v_n(u)|\le\mathbf1_{\mathcal E}(u)$，并令 $A=\sum_n\#\operatorname{supp}(v_n)$，则

$$
\sum_n\rho_n(0)\le A,\qquad
 \sum_{0<|r|<4M}\sum_n|\rho_n(rn)|
 \le D_{\mathcal S}|\mathcal E|^2,\quad
 D_{\mathcal S}=\max_{0<|h|\le8MJ}\#\{n\in\mathcal S:n\mid h\}.
 \tag{6}
$$

因为 $|\rho_n(h)|$ 至多是 $\mathcal E$ 内差为 $h$ 的有序对数，给定 $h,n$ 后 $r$ 唯一。若 $\mathcal S$ 全是素数，则 $D_{\mathcal S}\ll L/\log J$，由不同素数的乘积整除 $h$ 即得。若所有 $|v_n|\le\pi^{*k}$，其中 $\pi$ 是有限支撑概率，则同理右边两项上界为 $|\mathcal S|\|\pi^{*k}\|_2^2$ 和 $D_{\mathcal S}$。

另一个用法是使所有 $V_n$ 共用一个模长。对 $|b_n|\le1$ 和概率 $\pi$，取任意 $|\nu|\le\pi$，设 $T_0(\alpha)=\sum_{m,n}a_m b_n e(mn\alpha)$，$I_k=\int |F T_0||\widehat\nu|^k$。把 $FT_0$ 的反相位与 $b_n|\widehat\nu|^k$ 一并放进 $V_n$，便可将 (5) 用于 $I_k$。只用到 $|V_n|^2=|b_n|^2|\widehat\nu|^{2k}$，仍为三角多项式，所以 (6) 的概率版本仍成立。相位本身无需多项式展开。

## 3　扣掉模型后的步长窗

这一节的解析输入取项目狄利克雷零点条件 H 下的扭曲素数和估计，见 Andrew D. Droll [详细证明 v0.2.0](https://github.com/2batsloverandomartifactromps-dotcom/goldbach-frontier/blob/v0.2.0/papers/goldbach-exceptional-set-detailed-proofs.tex) 中 `prop:grh-twisted-smooth` 第 1 项（[CC BY 4.0](https://github.com/2batsloverandomartifactromps-dotcom/goldbach-frontier/blob/v0.2.0/papers/README.md)）。明确地，对 $d\le x$ 的任意特征、$|\tau|\le x^3$ 和 $2\le z\le 2x$，用

$$
\sum_{a\le z}\Lambda(a)\chi(a)a^{-i\tau}
   =\delta_\chi\frac{z^{1-i\tau}}{1-i\tau}+O(\sqrt z\,L^2).
 \tag{7}
$$

$\delta_\chi$ 为主特征指示。下面 §3.1 调整该文 `prop:prime-box-whole` 的证明，跟踪具体对数次数。§3.2 直接处理所有分数峰，故 (5) 中不必区分低弧和高弧。

取 $w$ 是支撑在 $[x/4,x]$ 的梯形函数，$[.3x,.8x]$ 上恒为 1，斜率绝对值至多 $1000/x$。$Z\asymp x^{1/5}$。取 $1\le j\le s$，将

$$
B(u)=(\log x)w(u)\mathbf1_{u=p_1\cdots p_j,\ \min p_i>Z}
$$

中素数按重数计，每个 $u$ 只算一次。可再给每个素因子相同的固定上限区间约束。先只论所写的下限。定义

$$
C(v)=\frac1{j!}\int_{\substack{t_i>Z\\\prod t_i\le v}}\prod_i\frac{dt_i}{\log t_i},
 \quad \rho(u)=(\log x)w(u)(C(u)-C(u-1)).
$$

把各 $\log t_i/\log x$ 的和固定，连续密度就是 $j$ 个区间倒数函数的卷积除以 $j!$。在和为 $1+O(1/L)$ 的范围，$j=1$ 直接求导，$j\ge2$ 用一项有界变差、另一项有界，其余项可积，得一致 Lipschitz 界。故 $\|\rho\|_\infty+\operatorname{Var}\rho\ll1$，$\rho(u)=(b_j+O(1/L)) w(u)$。用

$$
u_d(u)=\frac d{\varphi(d)}\mathbf1_{(d,u)=1},\qquad
 g_R(u)=\sum_{q\le R}\frac{\mu(q)c_q(u)}{\varphi(q)},\qquad
 R=\lfloor x^{1/5}\rfloor,\quad F=\widehat{B-\rho g_R},
$$

其中 $c_q$ 为 Ramanujan 和。我们要用

$$
\int|F|^2\ll XL,\qquad
 \int_{\|d\alpha\|\le v}|F(\alpha)|^2d\alpha
 \ll XL^{4s}\left(v+\frac d x+x^{-.195}\right)
 \quad(1\le d\le x,\ 0\le v\le1/2).
 \tag{8}
$$

$\|\,\cdot\,\|$ 在积分下标中表示到最近整数的距离。取 $J\ll X^{.19},\ d\ll X/J$，由 $K_{4J}(\beta)\ll\min(J,1/(J\|\beta\|^2))$，在 $1/J$ 内和外面逐个加倍的环带上用 (8)，得到

$$
\int|F|^2K_{4J}(d\alpha)\ll XL^{4s}.
 \tag{9}
$$

更一般地，$d\le x$ 时右端另乘 $1+Jd/x+J x^{-.195}$。$d>x$ 时直接用全圆估计也有这个带因子的上界。

### 3.1　先用 $u_d$ 作局部模型

记 $G_d=\widehat{B-\rho u_d}$。对 $H\ge1,\ dH\le x$，要证

$$
\sum_{u\in\mathbb Z}\left|\sum_{a=1}^{H}(B-\rho u_d)(u+ad)\right|^2
 \ll XL^{4s}(H+H^2 x^{-.195}).
 \tag{10}
$$

先把 $B$ 中素数按顺序计后除以 $j!$。乘积落在 $[x/9,4x]$ 的二进盒只有 $O(L^{j-1})$ 个，前 $j-1$ 个下端定下后，末个只有有界种尺度。以下写 $\Pi=\prod P_i\asymp x$，$P_i$ 为各盒的二进下端，$P_i\ge Z/2$。

在各盒内取带 $\chi$ 的素数计数测度的乘积，按乘法推到乘积轴，减去主特征情形下相应连续测度，两者均除以 $j!$，差为 $\sigma$。单因子的 Mellin 变换在 (7) 范围内为 $\delta_\chi M_i(\tau)+E_i(\tau)$，其中

$$
M_i\ll P_i/(L(1+|\tau|)),\qquad E_i\ll\sqrt{P_i} L.
$$

前者在对数轴分部积分。后者从 (7) 减去至多 $O(\sqrt{P_i} L)$ 的高次幂，再对 $1/\log u$ 分部求和。这里上界和变差均为 $O(1/L)$，比只按有界函数估计省一个对数。减去全主项后，全误差项至多 $\sqrt\Pi L^j$ 的常数倍，混合项至少含一个 $M_i$ 和一个 $E_i$，后者省 $\sqrt Z$，合计

$$
|\widehat\sigma(\tau)|\ll L^j\left(\sqrt x+
          \delta_\chi\frac{x}{\sqrt Z(1+|\tau|)}\right).
$$

此处变换在对数轴上。和长度 $b$ 的区间卷积，用 Plancherel 及区间变换平方的积分 $2\pi b$、点值上界 $b^2$。$|\tau|>x^3$ 用总变差 $O(x)$ 和区间变换平方 $O(\tau^{-2})$。于是

$$
\int_{\mathbb R}|\sigma((e^y,e^{y+b}])|^2dy
 \ll L^{2j}(xb+\delta_\chi x^2b^2/Z)+x^{-1}.
$$

对 $y_0\asymp x,\ u\in[y_0,2y_0]$ 及 $1\le h\le x$，在 $h/y_0\le v\le2h/y_0$ 平均。把 $(u,u+h]$ 写成 $(u,u(1+v)]$ 扣去 $(u+h,(u+h)(1+v')]$，其中 $v'=(uv-h)/(u+h)$，$dv'/dv\asymp1$。两部分对起点的积分都可换到对数轴，费用 $O(x)$，且两种对数宽度都是 $O(h/x)$。得到加法窗平方积分 $\ll L^{2j}(xh+\delta_\chi xh^2/Z)$。取整时离散项在同一单位区间不变，连续密度有界。对上述有贡献的盒用 Minkowski，平方后再乘 $L^{2j-2}$。插入 $(\log x)w$，用部分和分部求和及斜率界，保留

$$
\ll L^{4j}(xh+\delta_\chi xh^2/Z)
$$

的特征窗平方和。这里先用 $h\le x/16$，仅有起点在 $[x/8,3x]$ 的窗需要计入，长窗拆成有界多个短窗。

最后取 $h=dH$。把长度 $h$ 的整数窗按模 $d$ 剩余类分开，先对起点和剩余类全加，再除以 $d$，恰为左端的步长窗平方和，每个步长起点有 $d$ 种选择。单位类的特征 Parseval 给 $O(L^{4j}(xH+xH^2 d/(Z\varphi(d))))$。这里先在单位类中减全窗 $\rho$ 总和除以 $\varphi(d)$。与实际取 $H$ 个点的 $\rho u_d$ 之差至多 $O(d/\varphi(d))$，因每一完整块内的误差按该块的变差估计。合计平方费用除以 $d$ 后为 $O(xd/\varphi(d))$。非单位类仅来自 $d$ 的有界多个大于 $Z$ 的素因子，重复素因子行只来自大于 $Z$ 的素数平方。两类各至多 $O(x/Z)$ 行，点权 $O(L)$，对 $H$ 个平移的平方费用 $O(xH^2 L^2/Z)$。由 $d/\varphi(d)\ll L$ 得 (10)。这也容许还原每个 $u$ 只计一次。

令 $H=\max(1,\lfloor(8\max(v,d/x))^{-1}\rfloor)$。在目标窗上 $|\sum_{a=1}^H e(ad\alpha)|\ge H/2$。对 (10) 用 Parseval 再除以 $H^2$，即得 (8) 的第二项对 $G_d$ 成立。

### 3.2　把步长模型换回同一个 $g_R$

恒有 $u_d(u)=\sum_{q\mid d}\mu(q)c_q(u)/\varphi(q)$。对 $q\mid d,\ q>R$ 的尾部，在模 $d$ 的完整周期上正交。逐周期盖住 $w$ 的支撑并用 $\rho$ 有界，其全圆平方积分至多

$$
\ll X\sum_{q\mid d,\ q>R}\frac1{\varphi(q)}
 \ll X\tau(d)L/R\ll X x^{-.195}.
$$

剩下 $q\le R,\ q\nmid d$ 的峰为 $\mu(q)\widehat\rho(\alpha+a/q)/\varphi(q)$，每个 $a/q$ 既约。分部求和给 $|\widehat\rho(\beta)|\ll\min(X,\|\beta\|^{-1})$。不同中心至少相距 $R^{-2}$，逐点保留最近的一个，其余绝对和为 $O(R^2 L)$，平方费用 $O(R^4 L^2)=O(X x^{-.195})$。

最近峰的平方可按全部峰的平方之和估计。固定 $q\nmid d$，取 $|\beta|\le1/2$。满足 $\|d\beta-da/q\|\le v$ 的既约 $a$ 至多 $2q(v+d|\beta|)$ 个。确实，$da/q\bmod1$ 约分后分母 $q/(q,d)>1$，没有零点，每个位置至多 $(q,d)$ 个原像。于是目标窗内最近峰的平方积分至多

$$
\ll\sum_{q\le R}\frac q{\varphi(q)^2}
       \int_{-1/2}^{1/2}(v+d|\beta|)\min(X^2,|\beta|^{-2})\,d\beta
 \ll L^3(Xv+dL).
$$

这就给出第二个 (8)。第一个 (8) 中 $B$ 的非零点至多 $O(X/L)$ 个，固定前 $j-1$ 个素因子后对末个用素数上界，再对上述大素数取倒数和即可。$\rho g_R$ 用同一最近峰估计，不限窗时费用 $\ll X\sum_{q\le R}1/\varphi(q)+R^4 L^2\ll XL$。这里的 $\sum_{q\le R}1/\varphi(q)\ll\log(2R)$ 由 $q/\varphi(q)=\sum_{b\mid q}\mu^2(b)/\varphi(b)$ 得到。

## 4　从核估计到逐个小素数

将 $[X,2X]$ 内的 $N$ 和 $(Y,2Y]$ 内的 $\ell$ 分别划成相对宽度至多 $\delta$ 的固定小段，取 $x$ 为该目标段左端。先取 $\ell\nmid N$。对每对小段，条件 $p\in(N/(3\ell),2N/(3\ell))$ 用共同的内区间与共同的外区间夹住，两个长度均为 $N/(3\ell)+O(\delta X/Y+1)$，有整数端点时按严格开区间向两侧放宽一单位。筛限用该目标段两端的五次根夹住。只在真计数上作夹逼。此时 $w(N-\ell p)=1$，$p\asymp X/Y$。以内外两种 $Z$ 和区间 $K$ 分别形成

$$
\sum_{p\in K}(\log p) B(N-\ell p),
$$

其中及下文 $p$ 总是素数。$B$ 已含 $\log x$。由 $\log p/\log(N/\ell)=1+O(1/L)$，把 (1) 换到这一尺度的基准为 $\mathfrak S(N)N/(3\ell)$ 乘 $1+O(1/L)$。

模型项一致满足

$$
\sum_{p\in K}(\log p)\rho(N-\ell p)g_R(N-\ell p)
  = \frac{\mathfrak S(N)N}{3\ell}\big(b_j+O(\delta)+o(1)\big).
 \tag{11}
$$

具体地写 $g_R(u)=\sum_{d\mid u,\ d\le R}w_d$，

$$
w_d=\mu(d)\frac d{\varphi(d)}
       \sum_{\substack{v\le R/d\\(v,d)=1}}\frac{\mu^2(v)}{\varphi(v)}
       \ll L^2.
$$

当 $(d,\ell)=1$ 时素数在类 $\ell^{-1}N\bmod d$，非单位类无贡献，因为 $p>R$。单位类用 (7) 的 $\tau=0$ 情形、特征正交和分部求和，主项为 $1/\varphi(d)$ 乘 $\rho(N-\ell t)$ 在 $K$ 上的积分，离散化取单位阶梯函数即可。模数合计误差 $O(R\sqrt{X/Y}L^4)=o(X/Y)$。当 $\ell\mid d$ 时因 $\ell\nmid N$ 无实际项，补回相应单位类主系数的代价 $\ll\sum_{\ell\mid d,\ d\le R}|w_d|/\varphi(d)\ll L^4/\ell=o(1)$。完整系数为

$$
\sum_{d\le R,\ (d,N)=1}\frac{w_d}{\varphi(d)}
 =\sum_{q\le R}\frac{\mu^2(q)c_q(N)}{\varphi(q)^2}
 =\mathfrak S(N)+o(1).
$$

末项尾绝对值 $\ll R^{-1/2}\prod_{p\mid N}(1+\sqrt p/(p-1))=R^{-1/2}X^{o(1)}$。代入恒一段上 $\rho=b_j+O(1/L)$ 得 (11)。偶数的 $\mathfrak S(N)$ 有正常数下界。

令 $\delta$ 对 $\epsilon$ 足够小。每个失败对必在某一种固定选择上满足

$$
\left|\sum_{p\in K}(\log p)(B-\rho g_R)(N-\ell p)\right|
      \gg_\epsilon X/Y.
 \tag{12}
$$

$K$ 只需切成有界多个二进块的子区间。选一个有足够大偏差的块。所有选择总数 $O_\epsilon(1)$。现在只看分到同一选择的 $A$ 对。在 (5) 取 $J=Y$，$M\asymp X/Y$，$a_m$ 为该子区间的素数对数，$\|a\|_2^2\ll XL/Y$，$\mathcal S$ 为该段小素数。$v_\ell(N)$ 在入选对上取 (12) 去绝对值的符号，别处为零。故 $|T|\gg_\epsilon AX/Y$。代入 (5)、(6)、(8)、(9) 得

$$
(AX/Y)^2\ll_\epsilon\frac{XL}Y
       \left(Y XL A+XL^{4s}\frac{L}{\log Y}|\mathcal E|^2\right).
$$

解二次不等式后对有界多个选择相加。$\ell\mid N$ 时每个 $N$ 至多另有 $O(L/\log Y)$ 个小素数，吸收入 (2) 的第二项。这证明了 (2)。将[单列质量](C0019-COMPOSITE.md)的有理包围代入 (1)，用最坏两端计算得 (4)。

## 5　核验范围

程序用整数相关和代替两重积分，核查每一步扩充、三角权与滑动平方恒等式、乘数各有独立正负号时的差对计数，还核对模数峰的计数、Ramanujan 展开和 (4)。例如 $N=352$，对 $\ell=1,3,5,7,11$，原始未归一化的总数与带号数分别为 $(10,4),(9,-5),(3,-3),(3,-3),(2,2)$。小数例中有不满足渐近尺度的乘数，只用来检查定义和计重。

Lean检查交叉配对、非负核扩充、二次式和常数比较等有限步骤。连续变换、特征估计、渐近界与这些输入之间的衔接是纸面推导。这里没有借用别的题目的验证状态给本篇背书。
