# 第五轮 · 单模奇特征、有限高度零点与内段的无对角投影

整理　**Le Cao**　·　[首页](../../README.md) · [总索引](../README.md) · [素数分拆、量子方法与筛法](../contents/research-quantum.md)

2026-12-16 · [索引](README.md) · [高模数的合数投影](PHASE-MIXED-ZEROS.md) · [精度与查询](QUANTUM-SPECTRAL.md) · [反例](PHASE-SPECTRAL-TESTS.md)

**主要结论。** 左右不交的权使奇特征的混合矩直接读出反射和，对角项恒为零。对固定光滑权，原问题的 $1/L$ 间隙足以推出 $\gg_w M/L^3$ 个有序配对。对指定内段，式 (10) 以一个混合矩给出 $L^2G_I/M$，精度可达任意固定负对数幂。这些是转换或充分条件。没有证明每个偶数的谱间隙，没有预设 PC。

## 1. 文献的条件与符号

原文为 Jiamin Li、Jianya Liu，[A conditional proof of the Goldbach conjecture，Hexagon 2612.01076v1](https://hexagonmath.org/pdf/2612.01076v1)。本文 $M$ 对应原文 $N$，$w$ 对应 $\phi$，$\varphi$ 专指欧拉函数，$L=\log M$。

* [第 1.3 节](https://hexagonmath.org/pdf/2612.01076v1#page=5)只在模数为目标的奇特征族上平均，同一内和的两个零点属于**同一个**诱导本原函数。按重数、两个高度方向都取。对固定非零非负对称光滑权，PC 要求 $C_w=c_w L+\ell_w-c_w\rho(M)+o(1)$。在其 GRH 条件下这和加性误差 $o(1)$ 的加权分拆渐近等价。间距的无权直方图、仅有 $\zeta$ 的零点或不同模数的平均都不提供该式。
* [第 7 节，尤其式 (7.14)、(7.17)](https://hexagonmath.org/pdf/2612.01076v1#page=49)中模型核的加权积分是 $-c_w\rho$，故残差为 $\mathcal P-\mathcal D+c_w\rho=c_w\rho-\mathcal G$。在原文 GRH 及参数范围，残差等于一个向量上的 Hardy 二次型。控制这一个方向的上端就足够，范数控制会同时约束其他方向。该文 Hypothesis S 是额外的谱零点假设。以下不调用 S，也不把算子范数界移给随 $M$ 变化的权。
* [第 8 节及命题 8.1](https://hexagonmath.org/pdf/2612.01076v1#page=54)先对本原函数作显式公式，再减去非本原欧拉因子。下文重推这一环节，并把位置权、截止高度和零点横坐标保持为变量。[第 3 节的有限正交式](https://hexagonmath.org/pdf/2612.01076v1#page=17)无需零点猜想。

## 2. 不同输入的有限投影

令 $M\ge4$ 为偶数，$\mathbb E_-$ 表示在全部奇特征上的均值，$\|\cdot\|_{2,-}$ 为相应均方根。$(\mathbb Z/M)^\times$ 中 $-1$ 的阶为 2，故恰有 $\varphi(M)/2$ 个奇特征，全为非主特征。非单位点的特征值定义为 0。对 $1\le n<M$ 上任意向量 $f,g$ 定义

$$
\mathcal F_\chi(f)=M^{-1/2}\sum_{n=1}^{M-1} f(n)\chi(n).
$$

由 $2[\chi(-1)=-1]=1-\chi(-1)$ 和全特征正交，

$$
\mathbb E_- \mathcal F_\chi(f)\overline{\mathcal F_\chi(g)}
  =\frac1M\sum_{(m,M)=1} f(m)\big(\overline{g(m)}-\overline{g(M-m)}\big).\tag{1}
$$

右端只对 $1\le m<M$ 求和。同侧支撑在一个开半段内时范数平方就是 $M^{-1}\sum^\times|f|^2$。左右支撑互不交时，混合矩恰为反射和的负值。算子是单位点上 $1-\mathcal R$，$\mathcal R f(m)=f(M-m)$，其一半是正交投影。对称部分在核中。

取 $f(m)=\Lambda(m)w(m/M)$，$w$ 实且对称，支撑紧含于 $(0,1)$。写

$$
\mathcal D_w=\frac1M\sum^\times \Lambda(m)^2 w(m/M)^2,\qquad
 \mathcal G_w=\frac1M\sum^\times\Lambda(m)\Lambda(M-m)w(m/M)^2 .
$$

于是 $\mathcal P_w=\mathbb E_-|\mathcal F_\chi(f)|^2=\mathcal D_w-\mathcal G_w$，$0\le\mathcal P_w\le\mathcal D_w$。每个分拆的两个方向均计一次。$\mathcal D_w$ 与高模数偏差 $\mathcal D^*$ 定义不同。

## 3. 零点和的完整余项

设 $a$ 为实光滑函数，支撑在固定 $[\alpha,\beta]\subset(0,1)$，$X\alpha>1$。记

$$
F_a(s)=\int a(u)u^{s-1/2}\,du=\widetilde{\Phi_a}(s),\qquad
 P_\chi(X,a)=X^{-1/2}\sum_m \Lambda(m)\chi(m)a(m/X).
$$

$\chi^*$ 为导子 $d_\chi\mid M$ 的诱导本原特征。记 $\gamma=\Im\rho_\chi$，$s_\rho=\rho_\chi-1/2$，对 $L(s,\chi^*)$ 的非平凡零点取

$$
Z_\chi^\natural(X,a;T)=\sum_{|\gamma|\le T} X^{s_\rho}F_a(s_\rho).
$$

上标 $\natural$ 表示保留真实横坐标。若只有纵坐标，置 $s_\rho=i\gamma$ 的和记 $Z_\chi(X,a;T)$，$X=M,a=w$ 时正是问题中的 $Z_{\chi,T}$。全族奇本原诱导函数在相应高度满足临界线条件时二者相同。$\zeta$ 的 RH 不能给出这个替换。

直接对 $-L'/L(1/2+s,\chi^*)$ 作 Mellin 反演，直线从 $\Re s>1/2$ 左移。无主特征极点，非平凡零点留数为负的重数。奇本原特征在 $-1,-3,\ldots$ 的平凡零点给几何级数。再删 $p\mid M,\ p\nmid d_\chi$ 的幂，得到

$$
\begin{aligned}
 P_\chi(X,a)&=-Z_\chi^\natural(X,a;\infty)-E_\chi(X,a),\\
 E_\chi(X,a)&=X^{-3/2}\int\frac{a(u)u^{-2}}{1-(Xu)^{-2}}\,du\\
 &\quad+X^{-1/2}\sum_{\substack{p\mid M\\p\nmid d_\chi}}\log p
                \sum_{j\ge1}\chi^*(p)^j a(p^j/X).
 \end{aligned}\tag{2}
$$

此处用标准光滑显式公式，可对照[原文命题 8.1](https://hexagonmath.org/pdf/2612.01076v1#page=54)。保留横坐标时移线无需 GRH。先移至避开平凡零点的固定左线，取远离零点的水平边趋于无穷，竖带内 Mellin 急降抵消对数导数的多项式增长。随后由函数方程和 $X\alpha>1$ 使左边积分随移线趋零，平凡零点和绝对收敛。每个 $p$ 至多有 $1+\lfloor\log_2(\beta/\alpha)\rfloor$ 个幂落入支撑，故 $|E_\chi|\ll_{\alpha,\beta}\|a\|_\infty (X^{-3/2}+L/\sqrt X)$ 对 $X\alpha\ge2$ 成立。原文 $[1/3,2/3]$ 两端为零，至多一次。本轮双翼的比可超过 2，不能照抄一次的上界。

**截断。** [Bennett、Martin、O'Bryant、Rechnitzer 的零点计数](https://arxiv.org/pdf/2005.02989#page=1)给出每个 $j\le|\gamma|<j+1$ 内按重数 $O(L+\log(j+2))$ 项，$j=0$ 也包括实零点。令 $B_r$ 为 $e^{x/2}a(e^x)e^{\sigma x}$ 的 $r$ 阶导数的 $L^1$ 范数对 $|\sigma|\le1/2$ 的上确界。对 $r>1,T\ge2$ 分部积分后逐段相加有

$$
|\mathrm{tail}|\ll_r B_r\,(L+\log(2T)) T^{1-r}
 \begin{cases}1,&\text{尾部临界线条件下},\\
 \sqrt X,&\text{保留真实横坐标时的无条件界}.
 \end{cases} \tag{3}
$$

$T$ 端点取闭，复特征的负高度零点不从正高度直接复制。以下均用实际 $T$，不需要在无零高度上截断。

**可选的快衰减权。** 在固定紧区间内，选平台函数的过渡宽度 $\delta$，用 $E(t)=e^{-1/t}[t>0]$，将 $E(t)E(1-t)$ 积分并归一化成从 0 到 1 的阶跃，再平移缩放并相乘。其导数满足 $\|a^{(r)}\|_\infty\le C(C/\delta)^r(r!)^2$。证明是在 $t>0$ 用半径 $t/2$ 的柯西圆，得 $r!(2/t)^r e^{-c/t}$，对 $t$ 取最大值。乘积用 Leibniz 公式，代入 $e^x$ 可用 $(u\partial_u)^r=\sum_j S(r,j)u^j\partial_u^j$，其中第二类 Stirling 数满足 $S(r,j)j!\le j^r$，再用 $r^r\le e^r r!$。乘有界解析因子 $L/(L+\log u)$ 及固定次 $\log u$ 仍同类。因此

$$
|F_a(\sigma+it)|+|F'_a(\sigma+it)|+|F''_a(\sigma+it)|
     \ll \exp(-c\sqrt{\delta |t|}),\quad |\sigma|\le1/2 .\tag{4}
$$

取 $r=\lfloor c'\sqrt{\delta|t|}\rfloor$ 即证。于是 (3) 的第一行可用
$O((L+\log(2T/\delta))\delta^{-1} e^{-c'\sqrt{\delta T}})$，第二行再乘 $\sqrt X$。对 $\delta=L^{-B}$、所需精度 $L^{-A}$，

$$
T=C_{A,B}\delta^{-1}(\log L)^2\quad\text{在奇族 GRH 下足够},\qquad
 T=\delta^{-1}L^3\quad\text{保留横坐标时无条件足够}.\tag{5}
$$

后一选择尾误差比任意 $M^{-A}$ 小，对多项式个附加和仍足够。任意固定 $C_c^\infty$ 权不自动满足 (4)，但 (3) 仍给出 GRH 下 $T=L^\epsilon$ 或无条件 $T=M^\epsilon$ 的任意固定对数精度。这里常数依赖权和精度，未给有效起点。

## 4. 只要求 $1/L$ 时需要的条件

记 $c_w=\int w^2$，$\ell_w=\int w^2\log u$。对固定 $w$，普通素数定理和分部求和无条件给

$$
\mathcal D_w=c_wL+\ell_w+O_{w,A}(L^{-A}).
$$

若采用 $\zeta$ 的 RH，利用 $\vartheta(x)=x+O(\sqrt x\log^2 x)$ 得 $O_w(M^{-1/2}L^3)$。求和中高次素数幂有 $O(\sqrt M)$ 个，每行最多 $O_w(L^2/M)$，删除 $p\mid M$ 的幂另损 $O_w(L^2/M)$。不需 Dirichlet GRH 来估对角项。

设实际输入复和 $\widehat Z$ 与 $Z^\natural(M,w;\infty)$ 的族均方根距离至多 $d$，包括截断、数值、横坐标和漏零成本。置 $e=d+\sup_\chi|E_\chi(M,w)|$。三角不等式及 (1) 得

$$
\left|\mathbb E_-|\widehat Z|^2-\mathcal P_w\right|
 \le2e\sqrt{\mathcal D_w}+e^2.\tag{6}
$$

再记 $G_w^{pp}=M^{-1}\sum^\times_{p+p'=M}\log p\log p'\,w(p/M)^2$，$p,p'$ 均是真素数。则无条件有

$$
\left|c_wL+\ell_w-\mathbb E_-|\widehat Z|^2-G_w^{pp}\right|
 \le 2e\sqrt{\mathcal D_w}+e^2+O_w(L^2/\sqrt M)+O_{w,A}(L^{-A}).\tag{7}
$$

右端最后一项在 RH 下换为上述幂次。若另有总矩读数误差及常数积分误差，均按绝对误差加入。$d=o(L^{-3/2})$ 及附加读数误差 $o(1/L)$ 足够。故对充分大偶数

$$
c_w L+\ell_w-\mathbb E_-|\widehat Z|^2\ge 1/L
 \ \Longrightarrow\
 G_w^{pp}\ge(1-o(1))/L .\tag{8}
$$

有序素数配对数至少 $(1-o(1))M/(\|w\|_\infty^2 L^3)$。这里排除了非单位的中心配对，作下界无害。对用户给定的 $C_{w,T}$，在奇族 GRH 和足够截断下可直接使用 (8)。若不用 PC，(7) 对每个偶数只给带误差的非负性，未给 $1/L$ 的正余量。

**有限高度偏离临界线的预算。** 函数方程连同共轭使同一函数的 $\beta+i\gamma$ 与 $1-\beta+i\gamma$ 配对，保留的是同一纵坐标。令 $b_\rho=|\beta-1/2|$。在 (4) 的固定权上，对 $M^sF_w(s)$ 沿实部泰勒展开，成对一次项消失。用纯纵坐标代替真实相位所需的额外 $d$ 至多

$$
C_w' L^2\left\|\sum_{|\gamma|\le T}
 b_\rho^2 M^{b_\rho} e^{-c\sqrt{|\gamma|}}\right\|_{2,-}.\tag{9}
$$

例如在 $T=L^3$ 以内若 $b_\rho\le L^{-9/4-\epsilon}$，上式为 $O(L^{-3/2-2\epsilon})$，更高处按 (5) 无条件处理。允许少数例外时可直接检查 (9) 的均方版本。此为**另加的零点位置条件**。对每一个固定模数只约束有限高度，但若在所有充分大偶数上都施加这种趋零横宽条件，沿任一固定奇本原导子的倍数会迫使其 GRH。没有以此声称全局严格弱于 GRH。

## 5. 覆盖整个内段，无须假定论文扩大了支撑

一种选择是固定 $0\le a\le1$ 非零，支撑紧含于 $(.60,2/3)$，令 $w(u)=a(u)+a(1-u)$。完全符合原文。反射两翼权相等，(8) 推出 $G_I\ge(1-o(1))M/(2L^3)$。一般的论文权可能只在中央有质量，不能从那一权的间隙推出内段存在性。原文的支撑也不会看到 $[2/3,.70)$。

要覆盖整个 $I$，给定 $A>1$，取 $\delta=L^{-A-3}$。令 $h$ 为 (4) 的右平台，支撑 $[.60,.70]$，离两端至少 $\delta$ 处为 1，$0\le h\le1$。定义

$$
a_R(u)=\frac{L h(u)}{L+\log u},\qquad
 a_L(u)=\frac{L h(1-u)}{L+\log u}.
$$

它们没有分别满足原文的对称性，(1)、(2) 允许分别使用。令 $Z_R,Z_L$ 为对应的 $Z^\natural_\chi(M,\cdot\,;T)$，取 (5) 中足够的高度，GRH 时可直接取纯纵坐标。则

$$
\boxed{\quad -\Re\mathbb E_- Z_R\overline{Z_L}=\frac{L^2}{M}G_I+O_A(L^{-A}).\quad}\tag{10}
$$

证明。在素数幂 $p^j$ 上 $\Lambda(p^j)L/\log(p^j)=L/j$。按 (1) 左右没有同一位置，只有反射，故按 $q$ 大端数一遍，无须除 2。左右任一为高次幂的总损失 $O(L^2/\sqrt M)$。两端都是真素数时公共因子只能使 $q=M/2$，已不在支撑。边缘及闭开端点损失 $\le(2\delta+O(1/M))L^2$。两路的 $\|P\|_{2,-}\ll\sqrt L$ 来自同侧正交及素数定理，故每路 $O(L^{-A-1})$ 的均方根误差足够。用 (2) 至 (5) 即证。

这是**同一特征内两种权的零点对**。在 GRH 下每对系数含 $M^{i(\gamma-\gamma')}$。另一个实现是

$$
-\Re\mathbb E_- Z_R\overline{Z_L}
 =\tfrac14\big(\mathbb E_-|Z_R-Z_L|^2-\mathbb E_-|Z_R+Z_L|^2\big).
$$

若只给两翼各自的强度，不给相对相位或两种叠加强度，(10) 未知。消掉了大小约 $L$ 的对角项，但两路的单次取值和精度成本仍须支付。

**反映回原参考波。** 联立[第四轮带权式](PHASE-LOWER.md)得

$$
\frac{L^2}{M}\mathcal H_1
 =-\Re\mathbb E_- Z_R\overline{Z_L}+\frac{3L^2}{M}D_4+O_A(L^{-A}).
$$

这里 $\rho(M)\ll L$ 足以吸收幂次误差。若以 $1/L$ 为目标，不能丢掉 $D_4$ 的正贡献后再反向推断间隙。直接证明 (10) 左端 $\ge 1/L$ 可给 $G_I\gg M/L^3$，却不自动达到固定比例的 $\mathcal H_1>V/700$。若要求后者，一个独立的充分条件是 (10) 左端大于 $(1/700+\epsilon_0)\rho/10$，$\epsilon_0>0$ 固定。[混合篇](PHASE-MIXED-ZEROS.md)给不先拆去四因子的版本。

## 6. 对关联要求还能削弱到什么程度

**只看一个向量。** 对固定 $w$，PC 的加性 $o(1)$ 远超过 (8) 所需的单侧信息。反向用 (7)，在所列精度下任何 $1/L$ 级正余量都已经给出了加权分拆下界。仅用这一等价式代换未知量不构成证明。在第 7 节的 Hardy 条件适用时，若能对固定 $w$ 证 $\langle T_M v_M,v_M\rangle\le c_w\rho-2/L$，也已足够。这仍是同一个方向上的缺口。

**剔除少数特征。** 在奇族 GRH 下，固定光滑权由 (3) 按单位高度求和得单个 $|Z_\chi|\ll_w L$。任意比例 $\theta$ 的特征对未归一重标的均值最多贡献 $O_w(\theta L^2)$。故允许删去 $o(L^{-3})$ 比例并沿用原分母。若希望只留导子 $>M/L^{3+\epsilon}$，简单逐导子计数只给 $\sum_{d\mid M,\ d\le B}\varphi(d)\le B\tau(M)$，不能保证这个具体对数截点。可安全取 $B=M^{1-\epsilon}$，因为 $\tau(M)=M^{o(1)}$。这个结论不允许删去所有非本原特征，例如 $M=2p$、$p$ 奇素数时全族均从模 $p$ 诱导。

**实际的局部间隙。** 对任意固定非零非负对称光滑权，取 $X^{1/3+\epsilon}\le H\le X^{1-\epsilon}$。每个 $(X,X+H]$ 内除 $O_{w,\epsilon,B}(H/\log^B X)$ 个偶数外，无条件有

$$
G_w^{pp}=c_w\rho(M)+o(1).
$$

证明取 $w^2$ 乘大端 $\Lambda(q)$，小端用[第三轮有符号篇第 3 节](PHASE-SIGNED.md)的分块论证。大端权除以 $\log X$ 后有界。冻结 $w(q/M)^2$ 到 $w(q/X)^2$ 逐行损失 $O_w(H/X)$，两因子对数至多 $\log^2(2X)$。两个端点支撑在固定内部区间，可按有限个二倍段覆盖。小素数模型用大端的 Bombieri–Vinogradov 及分部求和，得 $\rho\sum\Lambda(q)w(q/M)^2=c_w M\rho+O_{w,A}(M/L^A)$。高次幂与非单位位置按 (7) 处理。最后取足够的对数精度并作 Markov 估计即可。仅使用[几乎所有短区间的加法频率上界，定理 1.1(ii)](https://arxiv.org/pdf/2411.05770#page=4)，无 PC 输入。

在同一批好目标上，(7) 给出真实横坐标的有限高度版本大于 $1/L$。对其中满足奇族 GRH 的目标，纯纵坐标的 $c_wL+\ell_w-C_{w,T}(M)$ 也大于 $1/L$，前提是 $T$ 及数值误差按 (3) 至 (8) 选择。不能把每窗的例外删除，也不声称不假定 GRH 时好目标中有多少满足 GRH。
