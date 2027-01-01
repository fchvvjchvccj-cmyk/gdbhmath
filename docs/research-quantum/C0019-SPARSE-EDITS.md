# C0019　用与筛后人数同阶的改动制造孤立偏差

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[C0019 专题](../contents/research-quantum.md#file-c0019)　·　[哥德巴赫问题与筛法奇偶性](../contents/2027-01-01.md#area-1)

2027-01-01 · [延拓引理](C0019-EXTEND.md)

**条件性纸面定理，假设 H 即 Dirichlet GRH。** 本文改进延拓篇的改动人数，并允许附加任意加法相位。本文不把合数变成素数，改变的只是左端零一指示。在这个模型中，哪怕逐个检查其余所有偶数，仍可在指定偶数上造成两种完全相反的结果。

Lean 的 thinFill 和 mixSlack验证从绝对值估计吸收同侧项、补值存在性和混合余量。解析截断和最后取整只在本文证明。

## 1　结论和检验对象

$N$ 为充分大偶数，$L=\log N,\ l=\log L,\ w=\exp\sqrt L$，$I=(N/3,2N/3)$，$q=N-t$。沿用

$$
W=\{t\in I:P^-(t)>N^{1/11}\},\quad
 V=\{t\in W:P^-(q)>w\},\quad
 T=\{t\in W:P^-(q)>N^{1/5}\}.
$$

$P$ 表示全体真素数指示，$U=\mathfrak S(N)N/(3L^2)$。按[延拓篇 §1](C0019-EXTEND.md)预选一个 $M\le N^{.001}$，用长 $[N^{.996},2N^{.996}]$ 的区间和模 $M$ 的类分格，格集记为 $\mathcal C$。固定 $C\ge1$。取测试

$$
f(t)=\mathbf1_K(t)\chi(t)t^{i\tau}\mathrm e(\alpha t),\qquad
 \log m,\ \log(2+|\tau|)\le L^C,\quad \chi\bmod m,
$$

其中 $K$ 是任意区间，$\alpha\in\mathbb R,\ \mathrm e(x)=\exp(2\pi i x)$。

**对任意指定名单** $B_0:T\to\{0,1\}$，有一张零一表 $B$ 满足

1. $B|_T=B_0$，在 $V$ 外 $B=P$，每格总人数与真表完全相等。
2. $\#\{t:B(t)\ne P(t)\}\ll U$。并且

$$
\sum_{E\in\mathcal C}\sup_f
 \left|\sum_{t\in E}(B(t)-P(t))f(t)\right|\ll_C U/\sqrt L.       \tag{1}
$$

3. 对每个 $N'\ne N$，按原定义以 $N'$ 自己的窗口和第五根筛计算 $S_{N'},J_{N'}$，两项的改变量绝对值之和均匀为 $o(U_{N'})$，同样适用于各层。这对所有其余目标同时成立。

取实际 $S=S_N(P)$，由[已知预筛两列下界](C0019-AUDIT.md)和原筛上界，可在正行任选 $S$ 个、负行不选，或互换。两表保留实际整数配对、同一预筛、同一第五根和同一 $S$，在指定 $N$ 处分别 $J=S,-S$。一个违反 $7/3$，另一个通过。两表相差至少 $2S\gg U$ 位，故对任意名单的改动人数阶不能再降低。不能把 (1) 当成 [POLES](C0019-POLES.md) 的逐特征平方根精度。

## 2　为何要直接逼近绝对值

设 $T_0\subset V_0$ 有限，$U_0\ge0$，在 $T_0$ 上 $U_0\ge1$。测试族 $\mathcal F$ 取实值且绝对值不超过 1。假定至多 $2k$ 个测试之积 $g$（包括空积）都满足

$$
\left|\sum_{V_0}(U_0-\kappa)g\right|\le E_0,\qquad
             0<\kappa<1/2 .                                       \tag{2}
$$

令 $h$ 为测试族的一范数单位球线性组合。存在次数不超过 $2k$ 的实多项式 $P_k$，满足

$$
|x|\le P_k(x)\le |x|+O(1/k)\quad(-1\le x\le1),\qquad
 \sum_j |[x^j]P_k|\le C_0^k .
$$

事实上 $|\cos\theta|$ 的偶次 Fourier 系数为 $O(1/j^2)$，分段两次分部积分即得。截到 $2k$ 后把绝对尾和加到常数项，按 $T_n(\cos\theta)=\cos(n\theta)$ 代换。Chebyshev 递推给 $T_n$ 的系数一范数至多 $3^n$。这一步必须单侧逼近，以免在 $U_0$ 极大的点放大误差。

记 $a=\sum_{T_0}|h|,\ b=\sum_{V_0\setminus T_0}|h|$。由 (2) 得

$$
a\le \sum_{V_0}U_0 P_k(h)
 \le\kappa(a+b)+O(\kappa|V_0|/k+C_0^k E_0).
$$

故 $a\le 2\kappa b+D$，其中 $D=O(\kappa|V_0|/k+C_0^k E_0)$。用有限分离引理 fill并以紧性放开测试族，任意指定 $T_0$ 上绝对值不超过 1 的改动，都有外部补值，逐点绝对值至多 $2\kappa$，每项测试误差至多 $D$。二阶矩版本若也把外部补值压到 $O(\kappa)$，会把读数代价放大到与 $|T_0|$ 同阶。

## 3　同时带三种相位的格内公式

格 $E$ 的区间为 $I_E$、长度为 $H_E$、余类为 $b$。只需处理 $(b(N-b),M)=1$ 的格，其余格 $T$ 为空，直接用真表。$D_E=H_E/(\varphi(M)L)$。本节允许把 $C$ 增大任意固定量。设 $a$ 平方自由，$(a,MN)=1$，$a\le N^{.003}$，素因子至多 $N^{.001}$。对 $X=W$ 或 $P$（这里 $P$ 也表示素数集合），有

$$
\sum_{t\in X\cap E,\ a\mid q} f(t)=
 c(a)\int_{I_E\cap K} f_X(x)x^{i\tau}\mathrm e(\beta x)\,dx
             +O_C(N^{.989}).                                      \tag{3}
$$

这里 $f_X$ 是[延拓篇 §3.2](C0019-EXTEND.md)里的实密度。取同一有理逼近 $\alpha=A/Q+\beta,\ (A,Q)=1,\ Q\le N^{.976},\ N|\beta|\le 2N^{.024}/Q$。$c(a)$ 是

$$
\mathbf1_{t\equiv b\bmod M}\mathbf1_{t\equiv N\bmod a}
                 \chi(t)\mathrm e(At/Q)
$$

在模 $[M,a,m,Q]$ 单位群上的均值，方括号为最小公倍数。因而 $|c(a)|\le1/\varphi(Ma)$。若 $(u,MaNmQ)=1$，则 $c(au)=c(a)/\varphi(u)$。这用到的是完整局部平均，不要求扭转为主。

### 3.1　非主项的长度

$Q,m$ 中不超过 $N^{1/11}$ 的素因子在 $W$ 上不用额外处理。删去非单位总成本 $O_C(N^{10/11}L^{O_C(1)})$，因为不同大素因子个数至多为对数的固定次幂。在该单位群上，两个类指示的 Fourier 系数一范数合计乘积为 1，加法相位系数一范数至多 $\sqrt Q$，由有限 Parseval 即得。故只需估计乘积特征非主时的区间和。

H 给非主特征 $\xi$ 和 $\log(2+|v|),\log{\rm mod}(\xi)\le L^{C+2}$ 时

$$
\sup_{x\le N}\left|\sum_{p\le x}\xi(p)p^{iv}\right|
           \ll_C \sqrt{x}\,L^{O_C(1)}.                              \tag{4}
$$

可用 $-L'/L(s-iv,\xi)$ 的半整数 Perron，移至 $1/2+1/L$，高度 $N^5$。该线及横边由局部零点数与到零点的距离给 $L^{O_C(1)}$，非本原因子的对数导数也只付对数幂。扣除素数幂和分部求和只除去 $\log p$，不对高频相位求导。主特征时加上 $\int_2^x y^{iv}/\log y\,dy$ 主项，留数同样按平移极点处理。若用这一 Perron 证明主项，须将高度改为 $N^5(2+|v|)$ 以包围该极点，竖边对数损耗仍可接受。

对 $W$，先以至多十枚有序素数乘积除以排列阶乘，重因子错误 $O(N^{10/11})$ **只在作字符展开前计一次**。非主时对有序和在 $s=1/2+1/L+it$ 上用

$$
\left(\sum_{N^{1/11}<p\le N}\xi(p)p^{i\tau-s}\right)^j .
$$

每个括号由 (4) 和分部求和至多 $L^{O_C(1)}$。对乘积截点直接在该线用截断 Perron，有限多项式允许任意正实部。高度 $N^{20}$，系数按每个整数至多 $10!$，支撑至 $N^{10}$，半整数端点与平凡求和给 $o(1)$ 的截断误差。故非主有序和为 $O_C(\sqrt N L^{O_C(1)})$。实相位 $\mathrm e(\beta x)$ 再付 $1+N|\beta|$。总计

$$
\sqrt{QN}(1+N^{.024}/Q)L^{O_C(1)}\ll_C N^{.989}.
$$

不能在 Fourier 展开后的每个特征上重复扣去那份重因子误差。

### 3.2　主项不用付 $\sqrt Q$

展开后的主项系数只有 $c(a)$。撤掉单位限定对有序和的代价仍为 $O_C(N^{10/11}L^{O_C(1)})$。按[延拓篇](C0019-EXTEND.md)固定前 $j-1$ 枚，末素数使用 (4) 的主项版本。每个有序前缀积 $d'$ 的误差至多 $\sqrt{N/d'}L^{O_C(1)}$。加总后为 $O_C(N^{21/22}L^{O_C(1)})$，再乘 $1+N|\beta|$，因 $21/22+.024<.989$ 得 (3)。主项上保留完整的 $\mathrm e(\beta x)$。若 $b_E=f_P(x_0)/f_W(x_0)$，$x_0$ 是格左端，则存在固定 $c_*>0$ 使

$$
c_*\le b_E\le1-c_*,\qquad
 |f_P(x)-b_E f_W(x)|\ll N^{-.004}/L\quad(x\in I_E).
$$

## 4　薄支撑上的筛权

设 $\mathcal P_0=\{p\le w:p\nmid MN\}$。在所处理的格里，$p\mid MN$ 且 $p\le w$ 时已知 $p\nmid q$。记 $\Pi_0=\prod_{p\in\mathcal P_0}(1-1/(p-1))$。在入选格子中有

$$
|V_E|\asymp D_E\Pi_0,\quad V_E=V\cap E,\qquad
 \sum_E|V_E|\ll U\sqrt L.                                          \tag{5}
$$

下文所有格和只遍历 $(b(N-b),M)=1$ 的格。另有

$$
\left|\sum_{V_E}(P(t)-b_E)f(t)\right|\ll_C |V_E|\exp(-c\sqrt L).    \tag{6}
$$

取 $\mathcal P_1=\{w<p\le Z_0=N^{.001}:p\nmid MN\}$。完全沿用[延拓篇 §4](C0019-EXTEND.md)的平方权 $U_0$，把筛素数改为 $\mathcal P_1$。即 $g_p=1/(p-1),\ Y_p=(\mathbf1_{p\mid q}-g_p)/(1-g_p)$，

$$
G=\sum_s\prod_{p\mid s}\frac1{p-2},\quad
 U_0=G^{-2}\left(\sum_s\mu(s)\prod_{p\mid s}Y_p\right)^2
      =\sum_{u\le Z_0^2}\lambda_u\mathbf1_{u\mid q}.
$$

$s\le Z_0$ 平方自由且素因子在 $\mathcal P_1$，包括 $1$。$U_0\ge0$ 且在 $T$ 上为 1。由该篇同一个期望对数截断和系数展开，

$$
G\asymp \sqrt L,\quad \kappa=1/G=\sum_u\lambda_u/\varphi(u),\quad
 |\lambda_u|\le4\cdot3^{\omega(u)},\quad
 \sum_u|\lambda_u|/\varphi(u)\ll L^3.
$$

因为 $\log w=\sqrt L$ 且 $p>w,\ p\mid MN$ 的倒数和至多 $O(L/w)$。需要的带号估计为

$$
\left|\sum_{V_E}(U_0-\kappa)f\right|\ll_C |V_E|\exp(-c\sqrt L).     \tag{7}
$$

### 4.1　共同截断与局部误差

证明 (5)–(7)。对 $\mathcal P_0$ 的排除指示作 Bonferroni 截断，留 $\omega(a)<R_0=\lfloor .001\sqrt L\rfloor$，余项绝对值至多 $\sum_{\omega(a)=R_0}\mathbf1_{a\mid q}$，两处 $a$ 都是由 $\mathcal P_0$ 生成的平方自由数。$a\le N^{.001}$，故 $au\le N^{.003}$。余项用**无扭转**的 (3) 及 $|\lambda_u|$ 逐项估。其主项的合计上界是

$$
\ll D_E(1+L^3)
   \frac{(\sum_{p\in\mathcal P_0}1/(p-1))^{R_0}}{R_0!}
 \ll D_E\exp(-c_1\sqrt L\log L).
$$

所有截断项和余项的普通误差共 $\ll N^{.989+.003+o(1)}$，远小于 $D_E\exp(-\sqrt L)$，因 $D_E\gg N^{.995}/L$。同样的阶乘尾界可把主项延至完整的小素数乘积。

不用 $U_0$、取测试 1 时，$c(a)=1/\varphi(Ma)$，故得 (5) 第一式。$\Pi_0\gg 1/\sqrt L$。可用余类数为 $\varphi(M)\prod_{p\mid M,\,p\nmid N}(1-1/(p-1))$，与 $\Pi_0$ 相乘后除 $\varphi(M)$，至多 $\prod_{p\le w,\,p\nmid N}(1-1/(p-1))\ll\mathfrak S(N)/\sqrt L$。这给 (5) 第二式。若在 (3) 对 $P$ 减 $b_E$ 倍 $W$，用 §3.2 的密度差和 $\sum_a1/\varphi(a)\ll L$ 得 (6)。

对 (7) 用同一截断。给定 $a$，若 $(u,mQ)=1$ 则 (3) 中 $c(au)=c(a)/\varphi(u)$。否则差的绝对值至多 $2/\varphi(Mau)$。对后者先指定一枚 $p\mid(mQ,u)$，它大于 $w$。对所有可能的 $p$ 求和，

$$
\sum_{(u,mQ)>1}\frac{|\lambda_u|}{\varphi(u)}
  \ll L^3\sum_{p\mid mQ,\ p>w}\frac1{p-1}
  \ll_C L^{O_C(1)}e^{-\sqrt L}.
$$

于是所有主项都可按 $\kappa$ 合并，误差仍满足 (7)。此处未丢弃模数与筛权共用素数的特征。

### 4.2　从测试到单位球

将所有测试取实部与虚部。至多 $2k$ 个相乘，$k=\lfloor c_2\sqrt L\rfloor$，按复共轭展开后系数一范数至多 1。实频率、特征模数增长到 §3 允许的范围，加法相位再模 1，区间取交。选 $c_2$ 足够小，令 (7) 乘 $C_0^k$ 后仍为 $O_C(|V_E|e^{-c_3\sqrt L})$。故 §2 在 $T_E=T\cap E$ 上给

$$
D\ll_C |V_E|/L,\qquad \text{补值上界 }2\kappa.              \tag{8}
$$

常数测试还给 $|T_E|\le(\kappa+O_C(e^{-c\sqrt L}))|V_E|$。高阶乘积只在实函数逼近时使用，未把实数连续参数下的无穷族当作有限样本。

## 5　与原表的距离和整数化

在每个 $V_E$ 上先用 $P_\theta=(1-\theta)P+\theta b_E$，$\theta=3\kappa/c_*<1$。据 (6)，这些测试的误差极小。令 $x=B_0-P_\theta$ 于 $T_E$，外部由 (8) 延拓得到 $y$。因 $P_\theta$ 到 0 和 1 的距离都至少为 $3\kappa$，加 $y$ 仍在 $[0,1]$。逐个测试与真表的差 $\ll_C |V_E|/L$。该分数表与真表的一范数距离至多

$$
|T_E|+(\theta+2\kappa)|V_E|\ll\kappa |V_E|.
$$

与直接以 $b_E$ 作基准相比，这个小比例混合保留了绝大多数原值。

按所得分数独立取整，固定的零一值不会变。$\tau,\alpha$ 取步长 $N^{-4}$ 网格，单格误差 $O(N^{-2})$。网格、特征、区间和格数的总对数 $\ll_C L^C+L$。用 Hoeffding 可同时做到每格各项抽样误差 $O_C(\sqrt N L^{C+1})$，包括翻转次数与期望之差。再将格人数精确调回原值。由 (6)、$c_*>0$ 和 $|T_E|=o(|V_E|)$，指定名单外有足够余量。需要再翻转 $O_C(|V_E|/L+\sqrt N L^{C+1})$ 位，不影响 (1) 的阶。格数 $O(N^{.005})$，用 (5) 加总便得前两条。

## 6　其他目标的影响

若两个中央窗相交，则 $N/2<N'<2N$。设 $N'\ne N$。被改且在 $N'$ 过筛的行满足

$$
P^-(t)>N^{1/11},\qquad P^-(N-t)>w,\qquad P^-(N'-t)>(N')^{1/5}.
$$

只看 $p\le w$ 时，三个剩余类通常不同，可先取 $w$ 以下三类、$w<p\le N^{.01}$ 两类 $0,N'$ 做上筛。去掉 $p\le 3$。对 $p\mid NN'(N-N')$ 一律忽略该筛条件，损失至多
$\prod_{p\mid NN'(N-N'),\,p>3}(1-3/p)^{-1}\ll(1+l)^3$，由 Mertens 和 $|NN'(N-N')|\ll N^3$。故相关行数

$$
\ll \frac{N(1+l)^3}{L^2\sqrt L}=o(U_{N'}).
$$

例如用与[零点篇 §3](C0019-ZERO-TRIPLES.md)相同的平方上筛，截到 $N^{.1}$ 的分母，局部占用至多 3，期望对数至多 $(.03+o(1))L$，可保留固定比例。模数余项 $O(N^{.2+o(1)})$。对每层改动都至多是该数量，证毕。若 $N'=N$，第三类与第二类处处相同，这一步失效。因而孤立性来自精确相加。

**同一张全局表。** 可取相邻之比大于 8 的任意充分大偶数序列，逐个指定名单，合并各次改动。每个非指定目标的中央窗至多遇到一次改动，结论 3 仍成立。指定点若要有长串正常邻居，可沿用[选点证明](C0019-ISOLATE.md)，选定有固定负余量的邻域再改动。这里没有假设其他每一个真目标本来都通过 $7/3$，结论 3 比较的是改变量。也没有承诺跨不同尺度的同一小模数格总量，所选格在各指定窗内逐一精确保留。

**局限。** 此定理允许询问所有带相位的单列测试，但按 (1) 的精度逐个比较。在未归一化的高维读数上作大系数组合、直接测试真素数的非线性恒等式、同时使用两侧相依的筛后信息，仍可能区分这些表。特别是[三重和的算术解释](C0019-ZERO-TRIPLES.md)要求真实的素数幂系数，改表不再享有这个解释。
