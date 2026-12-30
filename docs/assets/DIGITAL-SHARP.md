# 线性次数下实际平方平均的精确余量

整理　**Le Cao**　·　[首页](../../README.md) · [总索引](../README.md) · [E31　数位筛与平方比较](../five-research/E.md)

[任意次数的统一判据](DIGITAL-ALL-DEGREES.md) · [独立偏置](DIGITAL-PRODUCT.md) · [有限截断](DIGITAL-PROJECTION.md) · [旋转矩阵尾部](DIGITAL-EDGE.md) · [达到界的取样规则](DIGITAL-COMPENSATION.md) · [固定次数的另一种尺度](DIGITAL-WINDOW.md)

## 1　结论

令 $\mu$ 为 $n$ 位均匀概率。$0\le g\le B$ 可任意依赖所有位。已知对所有 $\deg Q\le D$ 有

$$
(a_0-o(1))\mathbb E_\mu Q^2\le\mathbb E_\mu gQ^2
 \le(A+o(1))\mathbb E_\mu Q^2, \qquad 0<a_0\le A<\infty . \tag{1}
$$

设 $B\to\infty$，至多是 $n$ 的固定次幂。每个位置取 $+1$ 的概率可独立指定在 $[1/2-\delta,1/2+\delta]$。用 $\nu$ 表示所得乘积概率。下文 $0<\delta<1/2$，$a>0$ 固定，$d=\lfloor an\rfloor$，$p=1/2-\sqrt{1/4-\delta^2}$，$r=1/2+\delta$。要求

$$
a<1-p,\qquad \beta=\Psi(p,a)<1/2,\qquad
 \Psi(u,t)=\big(\sqrt{u(1-t)}+\sqrt{(1-u)t}\big)^2 .
$$

亦即 $\arcsin\sqrt p+\arcsin\sqrt a<\pi/4$。记

$$
\begin{aligned}
 v&=\Psi(1/2,\beta)=\Psi(r,a), &
 q&=\partial_2\Psi(1/2,\beta)=\sqrt{v(1-v)/(\beta(1-\beta))},\\
 (u_0,t_0)&=(1/2,\beta), &(u_1,t_1)&=(r,a),\\
 \omega_i&=\sqrt{u_i(1-u_i)/(t_i(1-t_i))},&
 \sigma_i^3&=\omega_i v(1-v),\\
 x_i&=(3/4)^{2/3}\sigma_i,& b_i&=3/(4x_i),\\
 \lambda_*&=(x_1-x_0)/q,& \rho&=b_1/b_0=x_0/x_1.
 \end{aligned}
$$

这里 $\omega_1-\omega_0=q\sqrt{p(1-p)/(a(1-a))}>0$，由角度相加或链式法则即得，故 $\lambda_*>0$，$0<\rho<1$。写

$$
L=\log B,\quad U=L-\log L,\quad h=(n/U)^{1/3},\quad w=hU,\qquad
 \xi_n=(D-n\beta-\lambda_*w)/h .
$$

只在 $L$ 足够大后使用这些量。

**定理。** 当 $\xi_n\to\xi\in\mathbb R$，对所有 $\deg P\le d$ 且 $\mathbb E_\nu P^2=1$ 的评分，一致有

$$
\boxed{a_0-o(1)\le\mathbb E_\nu gP^2
 \le A+\mathcal M(A,\xi)+o(1),\qquad
 \mathcal M(A,\xi)=(12\pi)^{\rho-1} A^\rho e^{-2b_1q\xi}.} \tag{2}
$$

上界可以达到，甚至允许要求 (1) 中两端都趋近 $A$。当 $A=1$，允许限制为 $g=2^n1_E/|E|\le B$，且 $\mathbb E_\nu g\to1$。达到界的证明在[配套推导](DIGITAL-COMPENSATION.md)。下界由常数密度达到。

所以仅凭 (1) 和密度上界，要保留两端常数至 $o(1)$，**充要条件为 $\xi_n\to+\infty$**，也就是

$$
\frac{D-n\beta}{n^{1/3}L^{-1/3}}
 -\lambda_*L+\tfrac23\lambda_*\log L\to+\infty. \tag{3}
$$

这两个条件等价是由 $w=n^{1/3}L^{-1/3}(L-\tfrac23\log L+o(1))$ 及 $h\sim n^{1/3}L^{-1/3}$。若 $\xi_n\to-\infty$，可使原比较两端趋向 1 而目标上界发散。这里的最优性针对所有取样规则，无法据此判定某一个具体筛余集失效。

例如 $a=1/50,\ \delta=3/10$ 时 $\beta=1/5,\ v=9/10$。只看[投影](DIGITAL-EDGE.md)需要的 $w$ 前系数约 $0.577757$，利用 (1) 后实际临界系数约 $0.168574$。在 $\xi=0,\ A=1$，最坏增量约 $0.417192$。这是极限值。小表的严格有限误差可用[直接计算](DIGITAL-CENTERED.md)。

## 2　把原条件用在同一层内的所有方向

由翻位和端点概率的凸组合，只需处理 $\nu$ 各位概率全为 $r$。混合时先将 (2) 两端乘回 $\mathbb E_\nu P^2$，以便对概率线性。沿用[旋转记号](DIGITAL-PROJECTION.md)，令

$$
W=U_p^{\otimes n},\qquad V=U_{1/2}^{\otimes n},\qquad VW=U_r^{\otimes n}.
$$

把评分在 $\nu$ 下归一正交基的系数写成单位向量 $f$，支撑在次数不超过 $d$ 的层。$Wf$ 对应均匀 Walsh 系数，$y=VWf$ 是按点值乘概率平方根的物理向量，$\|\sqrt g y\|^2=\mathbb E_\nu gP^2$。在中间的系数空间写 $\Pi$ 为按次数的投影，令

$$
l=V\Pi_{\le D}Wf,\qquad e=y-l .
$$

由[旋转尾部 (2)](DIGITAL-EDGE.md)，$\|e\|\le C e^{-cU}$，因为 $D-n\beta\sim\lambda_*w$。本文的 $C,c>0$ 可随固定参数变化。仅由该估计乘上 $\sqrt B$ 还不足以控制 $\sqrt g e$。

**旋转的分解。** 在所有子集的标准正交基上，$E$ 在每个可能的位置增添一个元素再求和，$F=E^*$。在层 $k$ 上 $[F,E]=(n-2k)I$。在每层 $\ell\le n/2$ 的 $\ker F$ 内选一套标准正交基，从每个基向量 $z$ 生成链 $z,Ez,\ldots,E^{n-2\ell}z$ 后分别归一。的确，

$$
F E^i z=i(n-2\ell-i+1)E^{i-1}z .
$$

用内积递推可见非零长度恰如此，来自不同起点的链相互正交。在每一层，前一层的 $E$ 像与本层 $\ker F$ 互补。超过中间层时 $F$ 单射，由交换式可知，所以链完整。旋转是 $\exp(\theta(E-F))$，其中 $\sin^2\theta$ 是单坐标参数。每条链上的升降系数为 $\sqrt{(i+1)(N-i)}$ 及其转置，$N=n-2\ell$，和 $N$ 位的全对称链完全相同。故每个旋转块都有[矩阵 (3)](DIGITAL-EDGE.md)的形式，使用相对下标 $k-\ell,j-\ell$ 和长度 $N$。

取样乘子 $g$ 在每个物理层 $k$ 上给出一个矩阵 $G_k$，$0\le G_k\le BI$。它可以混合所有链。限制到任意一组链时取主子矩阵，仍满足原上界，即对这组内每个 Walsh 次数至多 $D$ 的物理向量 $u$ 有

$$
\sum_k\langle u(k),G_k u(k)\rangle\le(A+o(1))\|u\|^2 . \tag{4}
$$

以下用 $\|\cdot\|_{g,I}$ 表示左侧只在层区间 $I$ 求和再开方，省略 $I$ 表示取全部层。不同链组的加权范数只用三角不等式合并。

**边缘位置。** 旋转参数为 $u$、输入次数上限为 $J$ 的链，在右侧的边缘为

$$
E(u,J,\ell)=\ell+N\Psi(u,(J-\ell)/N).
$$

这直接来自相对下标。原比较和目标分别取 $E_{0,\ell}=E(1/2,D,\ell)$ 与 $E_{1,\ell}=E(r,d,\ell)$。由
$1-2\Psi(u,t)+(2t-1)\partial_2\Psi(u,t)=-\sqrt{u(1-u)/(t(1-t))}$
可知，在 $\ell\le Cw$ 上一致有

$$
E_{0,\ell}=nv+q(D-n\beta)-\omega_0\ell+O(1+w^2/n),\quad
 E_{1,\ell}=nv-\omega_1\ell+O(1+w^2/n). \tag{5}
$$

翻转物理层 $k\mapsto n-k$，旋转参数变为 $1-u$，列另乘符号。因 $\Psi(1-r,a)<v$，翻转后目标右边缘在原比较右边缘内侧，间隔为正比例的 $n$。

## 3　局部使用平方比较

给定公共区间 $I$，长度 $m$。对组中每条链 $\alpha$ 假设能取仅含次数至多 $D$ 的标量物理向量 $\psi_\alpha$，满足

$$
\|\psi_\alpha\|\le C,\qquad
 \sup_I|1/\psi_\alpha|\le K\sqrt m,\qquad
 \|\Delta(1/\psi_\alpha)\|_{2,I}\le K . \tag{6}
$$

其中 $\Delta$ 是相邻差，区间内只用两端均在区间的差。则任意组向量 $u$ 有

$$
\|u\|_{g,I}\le C' K\big(\|u\|_{2,I}+m\|\Delta u\|_{2,I}\big). \tag{7}
$$

常数与链的数目无关。令 $z_\alpha(k)=u_\alpha(k)/\psi_\alpha(k)$。沿 $I$ 从首点 $k_0$ 开始，将 $z$ 写成首值与变化量乘后缀指示函数之和。对任意常向量 $b$，将 $\psi_\alpha b_\alpha$ 同时放回各自的链，再用 (4)，加权范数至多 $C'\|b\|$，按层截到任意后缀仍如此。故左端至多

$$
C'\left(\|z(k_0)\|+\sum_{k,k+1\in I}\|\Delta z(k)\|\right).
$$

对单链用
$\sup_I|u_\alpha|^2\le 2m^{-1}\|u_\alpha\|_{2,I}^2+2m\|\Delta u_\alpha\|_{2,I}^2$，
这是从最小绝对值点累加一阶差。首值和分母变化的部分用此式后对链求和，后者还对 $k$ 用一次 Cauchy，得到 (7)。分子变化的部分直接由 $K\sqrt m\sum_k\|\Delta u(k)\|$ 得到同一界。

## 4　内侧的统一估计

记 $W$ 的费用为 $p$。对 $\ell\ge Mw$ 的链，$\|e\|$ 在该块上的算子界平方至多
$R(n-2\ell,p,d-\ell,D-\ell)$，$\ell>d$ 无输入。此界随 $\ell$ 不增，因为插入两位反对称单位向量 $(e_{01}-e_{10})/\sqrt2$，每边层数都恰增一，且旋转保持该向量。对 $\ell=\lceil Mw\rceil$，由 (5) 的同一展开，$W$ 的边缘从 $n\beta$ 左移了 $\sqrt{p(1-p)/(a(1-a))}Mw+o(w)$。据[右尾等价式](DIGITAL-EDGE.md)，只需取足够大的固定 $M$，被舍去的整块就有 $\sqrt B\|e_{\rm out}\|\le C e^{-cU}$。同理可将 $e$ 中次数超过 $D+C_1w$ 的部分舍去。这里及以下可将实数切口向下取整。

在 $\ell<Mw$ 内按 $jh\le\ell<(j+1)h$ 分组，$0\le j\le MU$。令

$$
E_j=nv+q(D-n\beta)-\omega_0 jh .
$$

在这组内 $E_{0,\ell}=E_j+O(h)$。取小的固定数 $\epsilon>0$，考虑公共内区间

$$
n-E_j+\epsilon w\le k\le E_j-\epsilon w .
$$

对每组中 Walsh 次数在 $(D,D+C_1 w]$ 内的物理向量 $u$，证明

$$
\|u\|_{g,{\rm 内}}\le C\|u\| . \tag{8}
$$

在单条链上，Walsh 次数算子 $J=V\,\operatorname{diag}(j')\,V^*$ 的对角为 $n/2$，相邻元为 $-b_k^*$，其中

$$
b_k^*=\tfrac12\sqrt{(k+1-\ell)(n-\ell-k)},\qquad
 V_k=n/2-b_k^*-b_{k-1}^* .
$$

这是把一位次数矩阵旋转后相加，链的最低层数为 $\ell$。$J-V_k$ 表示减去对角势后所得的加权差分算子。在内区间及其 $o(w)$ 邻域，$b_k^*\asymp n$，$|\Delta b_k^*|+|\Delta V_k|=O(1)$。由
$V_k=n/2-\sqrt{(k-\ell)(n-\ell-k)}+O(1)$，
根号主项对应的 $D=V_k$ 两个根正好在 $E_{0,\ell}$ 及其反射处。因此

$$
D-V_k\asymp R_k=w+\operatorname{dist}(k,\partial{\rm 内}) .
$$

例如平方后即得两根距离的乘积除以与 $n$ 同阶的量，较远一根距离与 $n$ 同阶。

从左到右取小段 $I$，首点为 $k_0$，记 $R=R_{k_0}$，$m=\lceil\sqrt{n/R}\rceil$，每段取 $m$ 个整数，最后一段可向右越出少量。左右各扩 $2m$ 得 $I^+$。每段及任意固定倍扩张上 $R$ 可比，因为 $m/R=O(1/U)$。相交的扩张段长度可比，故 $I^+$ 覆盖重数有统一界。

对 $\lambda=D$ 或 $\lambda=V_{k_0}$，任一单链向量 $u$ 都有

$$
m^2\|\Delta u\|_{2,I}^2\le C\|u\|_{2,I^+}^2+
 \frac C R\|u\|_{2,I^+}\|(J-\lambda)u\|_{2,I^+}. \tag{9}
$$

取 $0\le\chi\le1$，在 $I$ 等于一，在离 $I$ 达 $m$ 处等于零，$|\Delta\chi|\le C/m$。展开平方得到

$$
\sum b_k^*|\Delta(\chi u)_k|^2=
 \Re\langle(J-\operatorname{diag} V_k)u,\chi^2u\rangle+
 \sum b_k^*|\Delta\chi_k|^2\Re(u_k\overline{u_{k+1}}).
$$

用 $|\lambda-V_k|\le C R$ 及 $n/m^2\asymp R$ 即得 (9)。

**构造 (6) 的向量。** 取固定光滑截断函数 $\chi_0$，在 $[-1,1]$ 为一，在 $[-2,2]$ 外为零。选足够大的固定 $H$，令

$$
u_k=m^{-1/2}\chi_0((k-k_0)/(Hm)).
$$

$\|u\|\le C\sqrt H$。用二阶差 $O(m^{-1/2}(Hm)^{-2})$ 和 $b^*$ 的一阶差，得

$$
\|(J-V_{k_0})u\|\le C\sqrt H\left(n/(Hm)^2+1/(Hm)+Hm\right)
 \le C'R H^{-3/2}.
$$

最后一步先固定 $H$，再令 $n$ 足够大，使 $H^3m/R\le1$。取 $u_>$ 为 $J>D$ 部分。因 $D-V_{k_0}\asymp R$，
$\|u_>\|+R^{-1}\|(J-V_{k_0})u_>\|\le C H^{-3/2}$。用 (9) 及第 3 节的单链上确界估计，得

$$
m\|\Delta u_>\|_{2,I}+\sqrt m\sup_I |u_>|\le C H^{-3/2}.
$$

故 $\psi=u-u_>$ 在 $I$ 上至少 $1/(2\sqrt m)$，且 $\|\Delta(1/\psi)\|_{2,I}\le4m\|\Delta u_>\|_{2,I}$，符合 (6)，可取固定 $K$。

将 (7) 平方求和，用 (9) 先对链、再对小段求和，Cauchy 和有界覆盖重数给出上界

$$
C\left(\|u\|^2+w^{-1}\|u\|\|(J-D)u\|\right).
$$

由于 $\|(J-D)u\|\le C_1 w\|u\|$，(8) 得证。特别是内侧误差在所有组加总后仍为 $O((1+U)e^{-cU})$。这里将区间指示函数作用在每组输出上即可，不需要各组的内区间相同。

## 5　外侧只剩宽度为 $h$ 的窗口

以下记

$$
G_i(x)=\tfrac23(x/\sigma_i)^{3/2}\quad(x>0),\qquad
 k_*=nv+x_1 w,\quad I_T=\{k:|k-k_*|\le Th\}.
$$

$G_i(x_i)=1/2,\ G_i'(x_i)=b_i$。与第 2 节的物理矩阵 $G_k$ 区分，$G_i(x)$ 是两个标量函数。本节证明

$$
\lim_{T\to\infty}\limsup_{n\to\infty}\ \sup_{\|f\|=1}
 \|e-1_{I_T}y\|_g=0,\qquad
 \lim_{n\to\infty}\sup_{\|f\|=1}\|1_{I_T}l\|_g=0\quad(T\text{ 固定}). \tag{10}
$$

**外侧小段所需的估计。** 若链的输入截止在 $J$，长度 $m\asymp h$ 的小段首点为 $k=E(u_i,J,\ell)+xw$，$x$ 在正半轴的固定紧区间内，$J=nt_i+O(w)$，$\ell=O(w)$，则输入末列的物理系数在小段上严格正，大小与

$$
(h\sqrt U)^{-1} e^{-UG_i(x)} \tag{11}
$$

可比。将末列向前移动 $O(h)$ 列也成立。任意链输入 $f'$ 支撑于截止以下，输出 $u'$ 在小段上满足

$$
\|u'\|_{2,I}+h\|\Delta u'\|_{2,I}
 \le C U^{-1/2}e^{-UG_i(x)}\|f'\|. \tag{12}
$$

给出细节。用[鞍点积分第 4 节](DIGITAL-EDGE.md)，$N=n-2\ell$，$N I_{\rm saddle}=U G_i(x)+o(1)$，$J_{\rm saddle}\asymp h^{-1}$，$NJ_{\rm saddle}\asymp h^2 U$。此处 $U=O(\log n)$，故换参数的误差 $O(Uw/n)$ 和指数余项 $O(n(w/n)^{5/2})$ 都趋零。相隔 $O(h)$ 个位置，指数只变 $O(1)$，积分的高斯主项正，得 (11)。距末列 $s\ge0$ 的位置再由该文 (9) 多出衰减 $e^{-cs/h}$。在截止附近的固定比例邻域内，积分的绝对值亦有此界，因为鞍点二阶导数至少 $c/h$。

对输出相邻差，在同一圆上多乘

$$
e^{-i\theta}\sqrt{\frac{k-\ell+1}{n-\ell-k}}/r_s-1 ,
$$

$r_s$ 为该列在 $k$ 的外侧鞍点半径。其模至多 $C(|\theta|+\sqrt{(w+s)/n}+1/n)$，由半径的平方根展开得到。高斯绝对积分中 $|\theta|$ 只付 $O((NJ_{\rm saddle})^{-1/2})$，所以差的界再乘 $C(1+s/h)/h$ 即可。离开固定比例邻域后整列有关项及相邻差为 $O(e^{-cn})$。将各列的界平方求和，再对小段求和，给出 (12)。上面两式的常数对固定紧区间和固定倍的 $h,w$ 一致。

**公共测试向量。** 取固定 $\epsilon'>0$ 小于 $\lambda_*/2$，将在 $l$ 中次数超过 $D-\epsilon'w$ 的部分记为 $l_{\rm near}$。由 $W$ 的尾界及 (4)，$\|l_{\rm near}\|_g\le C e^{-cU}$，其余记为 $l_{\rm far}$。在右侧取从 $E_j-\epsilon w$ 至 $E_j+x_0 w$ 的区间，切成长度 $\asymp h$ 的小段。首点写为 $k=E_j+xw$。选很小的常数 $\eta>0$。对每条链，若右边缘离首点向左至少 $\eta w$，就用次数 $D$。否则降低次数，使首点在新边缘右侧 $\eta w+O(1)$ 处，这是因为边缘对次数导数趋于 $q>0$。用该次数及其之前共 $\lfloor h\rfloor$ 列等权相加并归一，得到 $\psi_\alpha$。由 (11) 和相邻差界，(6) 可取

$$
K=C\sqrt U\exp\{U G_0(\max(x,\eta))\}.
$$

层组内的 $O(h)$ 差异均只付固定因子。左侧翻转后也可如此做，先把旋转的列符号调正。

结合 (7)、(12)，前后两个 $\sqrt U$ 正好相消。对 $l_{\rm far}$，距边缘的相对位置至少 $x+q\epsilon'+O(1/U)$。只要 $\epsilon,\eta$ 足够小，在全部小段
$G_0(x+q\epsilon')-G_0(\max(x,\eta))\ge c>0$。
故两侧的 $l_{\rm far}$ 均给出指数小的加权误差。在 $E_j+x_0w$ 更外处，对 $l_{\rm far}$ 直接用 $\sqrt B$ 乘[右尾等价式](DIGITAL-EDGE.md)的平方根，因为相对位置至少 $x_0+q\epsilon'+o(1)$，同样指数小。每侧至多 $O(1+U)$ 段，组数也只有 $O(1+U)$。翻转后的目标 $y$ 则和本侧相距正比例的 $n$，用 $\sqrt B$ 和固定比例大偏差已足够。

**右侧目标。** 由 (5)，在第 $j$ 组，首点距目标边缘的相对位置为

$$
x+x_1-x_0+\big(q\xi_n+(\omega_1-\omega_0)j+O(1)\big)/U .
$$

当 $\eta\le x\le x_0$ 时，

$$
G_1(x+x_1-x_0)-G_0(x)\ge c(x_0-x).
$$

事实上两者同为 $(1/2)$ 乘相应比值的 $3/2$ 次幂，且
$(x+x_1-x_0)/x_1-x/x_0=(x_0-x)(1/x_0-1/x_1)$。
在 $-\epsilon-O(1/U)\le x\le\eta$，把第二项换成 $G_0(\eta)$ 后仍留固定正余量，只需先以 $x_1-x_0$ 选取足够小的 $\epsilon,\eta$。$G_1'$ 在所用范围有正下界。因此从外往内编号 $i=0,1,\ldots$，(7) 和 (12) 给出的每段加权范数至多

$$
C_\xi e^{-c(i+j)}\|f_{\text{第 }j\text{ 组}}\| .
$$

各小段到 $k_*$ 的距离至多 $C_\xi(1+i+j)h$。去掉 $I_T$ 后对 $i,j$ 求和便趋零。

在 $E_j+x_0w$ 以外，从 $k=E_j+x_0w+th$ 开始的右尾，$t\ge0$ 固定或 $t=O(U)$，用 $\sqrt B$ 加[尾部 (2)](DIGITAL-EDGE.md)即得目标加权范数 $\le C_\xi e^{-c(j+t)}\|f_{\text{第 }j\text{ 组}}\|$。这里 $B e^{-U}/U=L/U\to1$，$(\omega_1-\omega_0)j$ 带来额外衰减。更远处包含在上述尾部，亦受控制。若 $E_j+x_0w<k_*-Th$，则 $j\ge cT-C_\xi$，否则去掉 $I_T$ 后可直接从 $k_*+Th$ 开始。故这些部分也趋零。

最后，对整个 $I_T$ 内的 $l_{\rm far}$，用全部链的旋转范数，原边缘已向内移动 $q\epsilon'w+o(w)$，乘 $\sqrt B$ 后仍指数小。$l_{\rm near}$ 已处理。由此 $1_{I_T}l$ 可略，先前舍去的大 $\ell$ 组在 $I_T$ 上也可由 $y=e+l$ 处理。连同内区间的 (8)，得到 (10)。

## 6　在窄窗口上使用同一个向量

令 $C_*=1/(12\pi)$，$c_i=\sqrt{2b_i C_*}$。写 $s_\ell=\ell/h$，$t_k=(k-k_*)/h$。先固定 $T,S$，考虑 $k\in I_T$ 及 $\ell\le Sh$。把第 $i$ 个旋转在每条链上的列从截止往回编号 $m=0,1,\ldots$，$i=0$ 截止为 $D$，$i=1$ 为 $d$。记

$$
q_i=\partial_2\Psi(u_i,t_i),\qquad
 \gamma_i=b_i q_i,\qquad
 v_i(m)=\frac{e^{-\gamma_i m/h}}{(\sum_{j'=0}^{J_i-\ell} e^{-2\gamma_i j'/h})^{1/2}},
 \qquad (J_0,J_1)=(D,d).
$$

在式中 $q_0=q$，$v_i$ 按每条链归一。定义 $\zeta_0=q\xi,\ \zeta_1=0$。每个旋转块乘 $\sqrt B$ 后，在 $I_T$ 上等于

$$
\frac{c_i}{\sqrt h}e^{-b_i(t_k-\zeta_i+\omega_i s_\ell)} v_i(m)
 \quad+\quad\text{算子范数为 }o(1)\text{ 的矩阵}. \tag{13}
$$

误差对上述链一致。

确实，在 $m/h$ 有界时，(5) 和[鞍点的局部秩一式](DIGITAL-EDGE.md)给出相对 $1+o(1)$ 的分离。指数项为

$$
U/2+b_i(t_k-\zeta_i+\omega_i s_\ell+q_i m/h)+o(1).
$$

其余前因子的相对变动也趋零。用 (11) 后的几何尾估计，将 $m/h$ 及 $t_k$ 的右端任意放大，遗漏的 Hilbert–Schmidt 范数可任意小。从 $k_*$ 开始至无穷的平方范数，按[尾部 (2)](DIGITAL-EDGE.md)乘 $B$ 后趋于
$C_* e^{-2b_i(-\zeta_i+\omega_i s_\ell)}$，理解为与该表达式相差 $o(1)$。这确定了正的前因子 $c_i$，给出 (13)。在不同链间是正交直和，故不会因链数增加而损失精度。对任意固定 $T$，$\ell>Sh$ 的整块在 $I_T$ 上乘 $\sqrt B$ 后的范数至多 $C_{T,\xi}e^{-cS}+o(1)$，可用第 4 节的反对称嵌入，只估算第一条被舍去的链的右尾。

令 $\alpha$ 为每条保留链中目标输入与 $v_1$ 内积组成的向量，$\|\alpha\|\le1$。在第 $\ell$ 层开始的链上令

$$
\alpha'_\ell=e^{-(b_1\omega_1-b_0\omega_0)s_\ell}\alpha_\ell .
$$

因 $b_i\omega_i$ 与 $\sigma_i^2$ 成正比，$\|\alpha'\|\le1$。逐链用 $v_0$ 乘 $\alpha'_\ell$ 作为原比较的测试输入。写 $z$ 为在各链将 $\alpha_\ell$ 乘 $e^{-b_1\omega_1s_\ell}$ 所得向量。由 (13)，两边都出现**同一个** $z$。于是

$$
0\le m_k=\langle z,(G_k/B)z\rangle\le1,\qquad
 \frac1h\sum_{k\in I_T}c_0^2 e^{-2b_0(t_k-q\xi)}m_k\le A+o(1). \tag{14}
$$

此外，在先令 $n\to\infty$、再令 $S\to\infty$ 的意义下，目标窗口的加权平方范数与

$$
\frac1h\sum_{k\in I_T} c_1^2 e^{-2b_1t_k}m_k \tag{15}
$$

之差趋零。这里 $G_k/B$ 的范数至多一，可在使用 (13) 后再恢复任意的非对角元。

令 $F_0(t)=c_0^2 e^{-2b_0(t-q\xi)},\ F_1(t)=c_1^2 e^{-2b_1t}$。商 $F_1/F_0$ 严格递增。取 $K$ 使

$$
\int_K^\infty F_0(t)\,dt=C_* e^{-2b_0(K-q\xi)}=A .
$$

对 $\lambda=F_1(K)/F_0(K)$，由 (14)，(15) 至多为

$$
\lambda A+\int_{\mathbb R}(F_1-\lambda F_0)_+\,dt+o(1)
 =\int_K^\infty F_1(t)\,dt+o(1)=\mathcal M(A,\xi)+o(1).
$$

这是直接先对有限窗口取 Riemann 和，再扩大非负部分的积分范围。令 $T\to\infty$，(10) 给出 $\|e\|_g^2$ 的同一上界。又 $\|l\|^2=1-o(1)$，$\|l\|_g$ 有界，故由 (10) 分窗口内外用 Cauchy 得

$$
\|y\|_g^2=\|l\|_g^2+\|e\|_g^2+o(1).
$$

对第一项用 (1) 即得 (2)。

## 7　边界的两种必要性

先给出不需补偿构造的结论。取
$g=1+(B-1)1_{\{k\ge k_*+Kh\}}$。
按 (13) 和尾部估计，原比较的最大增量趋于 $C_*e^{-2b_0(K-q\xi)}$，目标趋于 $C_*e^{-2b_1K}$。因为 $b_1<b_0$，固定 $\xi$ 后把 $K$ 取大，就已能让后者严格大于前者。普通目标质量 $\mathbb E_\nu g\to1$，由 $v>r$ 及二项大偏差可知。这证明了在允许任意固定比较常数的全类中，有界 $\xi$ 仍可能失效。

若 $\xi_n\to-\infty$，将原次数先增至 $\xi'_n=\max(\xi_n+1,-U^{1/3})$ 对应的最近整数。取 $K=q\xi'_n/2$。代入[尾部 (2)](DIGITAL-EDGE.md)，指数线性化的误差为 $O((1+|\xi'_n|)^2/U)+o(1)=o(1)$。因此原增量趋零、目标增量发散，反例也适用于更低次数。等权化可用[独立位第 5 节](DIGITAL-PRODUCT.md)，先将密度上限乘 $1-L^{-1/2}$，再按实际均值归一。

若 $\xi_n\to+\infty$，用任意固定的大 $\xi$ 所对应的较小次数，再令 $\xi\to+\infty$，(2) 给出 (3) 的充分性。若 $\xi_n$ 不趋于正无穷，对上方有界的子列使用更大的固定 $\xi$ 对应的构造即可。子列外可用全表。对指定的相同比较常数，以及要达到式 (2) 中整个增量的情形，用[下一篇的补偿](DIGITAL-COMPENSATION.md)。以上为纸面证明。文中使用的渐近式与有限检验各有独立的范围，见[复算记录](../worklog/2026-12-27-digit-weights.md)。

## 8　计算系数

`sharp.py` 输入有理的 $a,\delta,A$，并给出 $\xi$ 或希望的极限增量 $g_*>0$。先验证 $0<a<1/2-\delta$，与第 1 节的角度条件等价。设置 $s=\sqrt{1/4-\delta^2}$、$t=\sqrt{a(1-a)}$，程序用

$$
\beta=\tfrac12+(2a-1)s+2\delta t,\quad
 u=\sqrt{\beta(1-\beta)},\quad v=\tfrac12+u,\quad q=(\tfrac12-\beta)/u .
$$

于是 $x_0^3=9v(1-v)/(32u)$，$x_1^3=9sv(1-v)/(16t)$。对照组的投影系数三次方为 $9\delta\beta(1-\beta)/(16t)$。由
$\log\mathcal M=(\rho-1)\log(12\pi)+\rho\log A-2b_1q\xi$
进行正算或反算。每个四则运算后向外取到二进制 184 位小数，二三次根用整数幂比较。对数先乘二的整数幂约到 $[1,2)$，用反双曲正切的 68 项及几何余项，指数和圆周率沿用[截断算法](DIGITAL-PROJECTION.md)中的外包。输出向外取到十进制 20 位小数，只保证包住公式值。若中间分母区间含零就报错。极小的正数可能只得到包含零的闭区间。

例如第 1 节参数下，$\mathcal M(1,0)$ 落在 $[0.41719231909600089390,0.41719231909600089391]$。令 $\mathcal M(1,\xi)=0.01$，则 $\xi$ 落在 $[1.74087394789314938804,1.74087394789314938805]$。此为按 $h$ 缩放后的位置，不能将 $n\beta+\lambda_*w+\xi h$ 直接取整当作最低可用次数。要使极限增量**严格小于**给定值，位置取比该反解更大的常数。

有限 Lean 引理核对链系数、局部能量、边缘位置、预算不等式和相位的代数步骤。积分近似、算子极限和统一误差是纸面证明。程序测试另含独立的浮点相位检验。
