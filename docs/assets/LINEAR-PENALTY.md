# 强制使用一个线性公式，欧氏恢复最坏会损失多少

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-l)　·　[C105　测量设计与统一恢复](../five-research/C.md#c105)

[单条关系](ONE-RELATION.md) · [不同半径的共同解释](WEIGHTED-BALLS.md)

一条关系下，一套线性校正就能达到所有算法中的最优值。允许多条关系以后，答案改变。**目标为二维时，固定线性规则比最优规则多付的误差长度，最坏比值的上确界是 $2\sqrt3/\pi=1.10265779\ldots$。目标为 $d$ 维、测量数不受限时，最坏比值渐近为 $\sqrt{d/\pi}$。** 如果只和两份解释的下界相比，主项会大 $\sqrt2$ 倍。

全文使用实数、同时逐项有界的测量误差、未知的共同误差尺度和欧氏目标。上面是长度之比。平方误差的比值应再平方。

## 1　定义以及三类量词

测量 $y=A\theta+e\in\mathbb R^n$，目标 $T\theta$，$\theta$ 取遍整个实向量空间。各项满足 $|e_i|\le\sigma_i\varepsilon$，$\sigma_i>0$ 已知，$\varepsilon\ge0$ 未知。将读数及测量矩阵每行同除以 $\sigma_i$，下文一律取单位尺度。假设 $\ker A\subseteq\ker T$，且 $d=\operatorname{rank}T>0$。在目标像空间选正交坐标，写成 $\mathbb R^d$。令

$$
E=\operatorname{im}A\subseteq\mathbb R^n,\qquad
 S:E\longrightarrow\mathbb R^d,\quad S(A\theta)=T\theta .
$$

原问题转化为从 $x+e$ 恢复 $Sx$，$x\in E$。已知的仿射平移可先扣除。对不满足核包含的系统，零误差读数就可能对应不同目标，本文不比较其比值。

- $L_*$ 是任意决定规则对所有 $x,e,\varepsilon$ 保证 $\|\widehat z-Sx\|_2\le L_*\varepsilon$ 的最小倍数。
- $L_{\rm lin}$ 另要求同一个线性公式 $\widehat z=By$。零误差迫使 $B|_E=S$，故它恰是 $\min_{B|_E=S}\|B\|_{\infty\to2}$。允许仿射常数项也不会改变结果。
- $L_h$ 限定每次至多比较 $h$ 份解释。同一次比较可任意取 $x_i\in E,r_i\ge0$，满足 $\|x_i-x_j\|_\infty\le r_i+r_j$。这是它们可产生同一读数的充要条件，因为逐坐标的闭区间两两相交即全体相交。要求有一个 $z$ 同时满足 $\|z-Sx_i\|_2\le L_h r_i$。不同的比较可以分别选 $z$。记 $P=L_2=\|S\|_{\infty\to2}$。

由[共同球定理](WEIGHTED-BALLS.md)，令 $c_h=\sqrt{2(h-1)/h}$，有

$$
P\le L_h\le c_h P,\quad L_{d+1}=L_*,\quad
 L_k\le (c_k/c_h)L_h\quad(2\le h\le k\le d+1).                           \tag{1}
$$

超过 $d+1$ 时一律截到 $d+1$。这里没有额外的标签错误、任意坐标改写或对真值施加的非线性限制。

## 2　主定理

在所有上述有限实系统中取上确界，固定目标秩 $d$，允许 $n$ 任意大，定义

$$
C_{d,h}=\sup\frac{L_{\rm lin}}{L_h},\qquad
 \lambda_d=\frac{d\,\Gamma(d/2)}{\sqrt\pi\,\Gamma((d+1)/2)},\qquad
 b_h=\sqrt{\frac{h}{h-1}} .
$$

**定理 1。** $2\le h\le d+1$ 时，

$$
\begin{aligned}
  C_{d,2}&=\lambda_d,\\
  C_{d,3}&=\frac{\sqrt3}{2}\lambda_d\qquad(d\ge2),\\
  \frac{\lambda_d}{c_h}
      &\le C_{d,h}\le
       b_h\sqrt{d/\pi}+2\sqrt{\pi(1+\log\tbinom h2)} .                     \tag{2}
 \end{aligned}
$$

用更少解释得到的上界仍有效，所以右端可再对 $2\le j\le h$ 取小，并使用前两行。由 $\lambda_d=\sqrt{2d/\pi}(1+O(d^{-1}))$，有一致渐近式

$$
C_{d,h}=\sqrt{\frac{hd}{\pi(h-1)}}+O(\sqrt{1+\log h}).
$$

因此 $C_{d,d+1}=\sqrt{d/\pi}+O(\sqrt{\log d})$。即使只允许真值是某个实线性子空间中的向量、每个坐标读一次且误差尺度全一、目标为整个真值，(2) 的下界、前两行的等号及渐近主项仍然成立。

**文献位置。** 把线性恢复与算子延拓联系起来有既有理论，见 [Creutzig 与 Wojtaszczyk，2004](https://doi.org/10.1016/j.jco.2004.05.003)。第一行的常数为经典的实欧氏绝对投影常数，见 [Pietsch 第 6.1.1 节所述 Grünbaum 与 Rutovitz 公式](https://susanka.org/HSforQM/%5BPietsch%5D_History_of_Banach_Spaces_and_Linear_Operators.pdf#page=312)。两两相交球的放大问题可参见 [Grünbaum 关于 Minkowski 空间的覆盖和交性质](https://msp.org/pjm/1959/9-2/pjm-v9-n2-p12-p.pdf)。下面对本模型直接证明各项，尤其区分以 $P$、$L_3$ 及 $L_*$ 为分母的结论。没有据此认定文献首创性。

## 3　一份线性规则的对偶证书

**引理 1。** 存在 $U:\mathbb R^d\to E$、有限概率权重 $p_\nu$、符号向量 $s_\nu\in\{-1,1\}^n$ 和欧氏单位向量 $v_\nu\in\mathbb R^d$，使

$$
U=\sum_\nu p_\nu s_\nu v_\nu^\top,\qquad
 Z=SU,\qquad \operatorname{tr} Z=L_{\rm lin}.                            \tag{3}
$$

反过来任一这样的分解，只要像落在 $E$，就给出 $\operatorname{tr}(SU)\le L_{\rm lin}$。也允许 $s_\nu$ 在整个单位盒内。

**证明。** 用矩阵配对 $\langle B,U\rangle=\operatorname{tr}(BU)$。范数 $\|B\|_{\infty\to2}$ 是紧集 $\{sv^\top\}$ 的支撑函数，故对偶单位球是这些矩阵的凸包。线性延拓问题是一个给定延拓到子空间 $\{B:B|_E=0\}$ 的距离。在商空间为此元素取支撑泛函，得到对偶单位球中的 $U$，消去该子空间即要求每列属于 $E$。由有限维凸包定理得有限分解。反向把任一延拓代入取迹即可。最优延拓在有限维闭仿射集合上取到。

记

$$
q(w)=\sum_\nu p_\nu|\langle v_\nu,w\rangle|,\qquad
 M=\sum_\nu p_\nu v_\nu v_\nu^\top,\qquad \operatorname{tr}M=1 .
$$

则

$$
\|Uw\|_\infty\le q(w)\le\sqrt{w^\top Mw},\qquad
 \|Zw\|_2\le Pq(w).                                                        \tag{4}
$$

若 $w$ 在单位球面均匀，$\mathbb E q(w)=\kappa_d=\lambda_d/d$。这是对第一坐标绝对值积分的结果，$d=1$ 时直接为一。于是
$\operatorname{tr} Z=d\,\mathbb E\langle Zw,w\rangle\le\lambda_d P$。

## 4　为什么三份解释可以给出精确改进

在 $\mathbb R^d$ 取三个单位向量 $w_1,w_2,w_3$，和为零、两两距离 $\sqrt3$，整体作均匀随机正交变换。令 $x_i=Uw_i$。三条边长 $a_{ij}=\|x_i-x_j\|_\infty$ 满足三角不等式。总可选

$$
r_i=(a_{ij}+a_{ik}-a_{jk})/2\ge0,\qquad r_i+r_j=a_{ij}.
$$

由 $L_3$ 的定义，存在一个共同输出 $z$。直接求内积并利用 $\sum w_i=0$，

$$
\sum_i\langle Zw_i,w_i\rangle
 =\sum_i\langle Zw_i-z,w_i\rangle
 \le L_3\sum r_i=\frac{L_3}{2}\sum_{i<j} a_{ij}.
$$

两边取期望。左边是 $3\operatorname{tr}Z/d$，右边由 (4) 至多 $3\sqrt3\,\kappa_d L_3/2$，得到 (2) 第二行上界。此证明需要允许同一读数的三份解释有不同半径。四点的一般距离表不能总写成 $r_i+r_j$。

## 5　所有解释数的共同下界

取单位球面上足够稠密的有限方向集 $a_i$ 为设计矩阵的行，目标是 $\theta\in\mathbb R^d$。可以做到对所有单位向量 $\theta$ 都有 $\max_i|\langle a_i,\theta\rangle|\ge1-\eta$，所以 $P\le1/(1-\eta)$。任一线性规则 $BA=I_d$，记 $B$ 的列为 $b_i$。对均匀球面向量 $w$，

$$
\|B\|_{\infty\to2}
  =\max_{\|w\|=1}\sum_i|\langle w,b_i\rangle|
  \ge\kappa_d\sum_i\|b_i\|\ge\kappa_d\sum_i\langle a_i,b_i\rangle=\lambda_d .
$$

配合 (1)，令 $\eta\downarrow0$ 即得全部下界。把方向集按所有坐标置换和独立变号补全，可使 $A^\top A=(n/d)I$。映射 $\theta\mapsto A\theta$ 将全部欧氏距离乘同一因子，故可改为恢复整个 $x=A\theta$。输出若原在子空间外，先正交投影即可。因而限制为全坐标恢复仍得到相同下界。

## 6　高维上界及主项常数

**引理 2。** 对任一 $d$ 阶矩阵 $R$，取 $h$ 个独立标准高斯向量 $g_i\in\mathbb R^d$，有

$$
\sqrt{1-1/h}\,\|ZR\|_F
 \le \frac{L_h}{2}
       \left(\mathbb E\max_{i<j}\|UR(g_i-g_j)\|_\infty^2\right)^{1/2}.     \tag{5}
$$

这里 $\|\cdot\|_F$ 为矩阵各项平方和的平方根。

**证明。** 给 $x_i=URg_i$ 取相同的半径，为它们最大两两距离的一半。可同时解释某个读数。共同输出到各目标的平均平方误差至少是这些目标关于样本均值的平均平方距离。后者取期望为 $(1-1/h)\|ZR\|_F^2$，得证。

**分离大特征值。** 取 $C=4\pi/b_h^2$，令 $Q$ 为 $M$ 的特征值大于 $C/d$ 的子空间上的正交投影，记 $\alpha=\operatorname{tr}(QM)$，$R=I-Q$。由 (4) 在特征向量上求和再用柯西不等式，

$$
|\operatorname{tr}(ZQ)|\le L_h\sqrt{\operatorname{rank}(Q)\,\alpha}
                         \le L_h\,\alpha\sqrt{d/C}.                       \tag{6}
$$

剩余子空间上，每个 $q(R(g_i-g_j))$ 的均值为

$$
\frac{2}{\sqrt\pi}\sum p_\nu\|Rv_\nu\|
 \le 2\sqrt{(1-\alpha)/\pi}.
$$

由 (4) 它作为 $(g_i,g_j)$ 的函数具有至多 $\sqrt{2C/d}$ 的 Lipschitz 常数。用[标准高斯的 Lipschitz 集中不等式，定理 5.1](https://stat.cmu.edu/~arinaldo/Teaching/36755/F17/Scribed_Lectures/F17_0918.pdf#page=1)的单侧形式，令 $m=\binom h2$，超出上述均值上限 $t$ 的最大值尾概率至多 $\min(1,m\exp(-dt^2/(4C)))$。对 $t^2$ 积分，超出部分的二阶矩至多 $4C(1+\log m)/d$。这里不要求各对独立。

由 (5) 和 $|\operatorname{tr}(ZR)|\le\sqrt d\|ZR\|_F$，加上 (6)，有

$$
\frac{L_{\rm lin}}{L_h}
 \le \sqrt d\left(\frac{\alpha}{\sqrt C}
                 + b_h\sqrt{\frac{1-\alpha}{\pi}}\right)
             + b_h\sqrt{C(1+\log m)} .
$$

因 $\sqrt{1-\alpha}\le1-\alpha/2$，选定的 $C$ 使 $\alpha$ 的一次项恰相消，得到 (2)。

### 测量条数给出的额外限制

若总测量数固定为 $n$，还有

$$
\frac{L_{\rm lin}}{L_h}
 \le \min_{2\le j\le h}\sqrt{\frac{j}{j-1}\left(1+\log(nj(j-1))\right)} .  \tag{7}
$$

在 (5) 中用 $j$ 替代 $h$，令 $R=M^{\dagger/2}$，即在正特征空间上取逆平方根，核上取零。由 (4)，$U$ 在该核上为零，$UR$ 每行欧氏范数至多一。又

$$
\operatorname{tr}Z=\operatorname{tr}(ZR M^{1/2})\le\|ZR\|_F .
$$

对 $n\binom j2$ 个方差至多二的标量高斯变量取绝对值最大值，尾概率至多 $nj(j-1)e^{-t^2/4}$。与一取小再积分即得 (7)。这里的 $\log$ 一律为自然对数。

若 $n=d$，则 $E=\mathbb R^n$ 且三种代价都等于 $P$。若 $n=d+1$，$E$ 的余维至多一，由[一条关系的线性最优性](ONE-RELATION.md)得 $L_{\rm lin}=L_*$，由 (1) 得 $L_{\rm lin}/L_h\le c_{d+1}/c_h$。这个结论并不保证只用两份解释就能判定最优。

## 7　四次测量的一族精确分离

在平面测量

$$
\theta_1,\quad\theta_2,\quad
                    c(\theta_1+\theta_2),\quad c(\theta_1-\theta_2),
                    \qquad c>0,
$$

目标是 $\theta$，各项误差尺度一。若 $c\le1/2$，只用前两项就有 $P^2=L_*^2=L_{\rm lin}^2=2$。若 $c\ge1$，只用后两项就有三者平方均为 $1/c^2$。以下设 $1/2<c<1$。令

$$
u=1/c-1,\qquad x=\frac{u(1-u)}{1+u^2}.
$$

**定理 2。** 此时有严格分离

$$
\begin{aligned}
 P^2&=1+u^2,\\
 L_*^2&=P^2\left(1+\frac{2x}{1-x+\sqrt{x(x+2)}}\right),\\
 L_{\rm lin}^2&=P^2(1+x)^2=\frac1{2c^2-2c+1}.
 \end{aligned}                                                           \tag{8}
$$

$L_{\rm lin}/L_*$ 在 $c=1/\sqrt2$ 最大。因为该设计 $A^\top A=(1+2c^2)I$，把目标换成满足两条关系的四个真值，所有平方值同时乘 $1+2c^2$，比值不变。

**两份解释与线性解。** 截面 $\|A\theta\|_\infty\le1$ 有八个顶点，正是 $(1,u)$ 的带符号置换。由独立变号和交换坐标的对称性，对任意线性规则取群平均，最大误差不增。平均后的规则为

$$
\big(\alpha y_1+\beta(y_3+y_4),\ \alpha y_2+\beta(y_3-y_4)\big),
       \qquad \alpha+2c\beta=1.
$$

最大平方误差为 $2\alpha^2+4\beta^2+4|\alpha\beta|$。取 $D=2c^2-2c+1$，在 $\alpha=(1-c)/D,\ \beta=(2c-1)/(2D)$ 处最小，得 (8) 第三行。

**三个相容真值。** 由[平面三角形极射线判定](JOINT-RAYS.md)，超出两份解释的代价只需检查三条有向边分别除以两端半径和后都在截面顶点上的三角形。为说明此处的应用，固定第一真值为零，另两真值和三个半径共有七个变量。非零极射线至少要有六个独立紧约束。半径为零时两份解释足够。否则每对至多贡献两个独立紧约束，必须三对都取到顶点。

八个顶点按圆周顺序排列，正系数闭合的非退化三角形最大角间隔小于半周。相邻下标间隔为正，和为八，每个至多三，所以一定是 $(2,3,3)$ 的排列。间隔二的两个向量垂直。将最长边归一，并将目标距离除以 $P$，两直角边长为

$$
a=\frac{1-u^2}{1+u^2},\qquad b=\frac{2u}{1+u^2}
$$

或互换。这可由顶点 $(1,u),(-u,1)$ 与闭合的第三向量作点积直接得到。三个真值可写成 $(0,0),(a,0),(0,b)$，半径分别为 $x,a-x,b-x$，其中 $x=(a+b-1)/2$。

若三个相对误差的共同平方为 $q$，三个圆取等给出的中心是

$$
(xq+a(1-q)/2,\ xq+b(1-q)/2).
$$

将到原点的平方距离设为 $qx^2$，得到

$$
(1/4-x)q^2+(x^2+x-1/2)q+1/4=0 .
$$

较小根为 (8) 第二行的括号。写 $q=1+w$，则 $0<w<2x$。故两坐标都正。中心坐标分别除以 $a,b$ 再相加，得 $(1+w)(1+2x)/(2(1+x))-w<1$。所以中心在三角形内部，重心判据保证这正是所需最优值。由 $0<w<2x$ 可得 $P<L_*<L_{\rm lin}$。

最后 $x\le(\sqrt2-1)/2$，等号当且仅当 $c=1/\sqrt2$。令 $1+x=\cosh t$，则比值平方为 $\cosh^2t(2e^{-t}-e^{-2t})$。当 $t>0$ 时其对数导数为 $2\tanh t-2(1-e^{-t})/(2-e^{-t})>0$，故最大位置如上。

## 8　计算示例

统一入口中 `four_directions` 返回平方值和最佳固定线性公式的两个系数。输入整数或有理数字符串，输出按有理数和精确二次根式表示。

```json
{"model":"four_directions","diagonal":"2/3"}
```

此例 $P^2=5/4,\ L_*^2=13/4-\sqrt{11}/2,\ L_{\rm lin}^2=9/5$。

```json
{"model":"linear_penalty","dimension":10000,"measurements":1000000}
```

`linear_penalty` 显示长度比而非其平方。`dimension` 是目标秩，`explanations` 默认 $d+1$，`measurements` 可省略。顶层 `lower` 和 `upper` 指测量数不受限的上确界，此例约为 $[56.4232,66.7431]$。另给的 `fixed_measurements.upper` 只适用于指定测量条数，此例约 $4.63266$。两者的系统范围不同。

程序用高精度十进制计算解析式，未作向外舍入。`exact_formula` 指是否已给上确界的精确公式。为选解释数，(2) 的连续上界关于 $j$ 的导数符号由 $4\pi^2(2j-1)^2(j-1)-dj(1+\log\binom j2)$ 决定。正项与负项绝对值之比在 $j\ge2$ 严格递增，可由对数求导验证。(7) 对应导数符号由 $2j-2-\log(nj(j-1))$ 决定，也单调。因此两者均只需二分后比较临界点相邻整数。一般 $d\ge3$ 时本文未给全部解释的有限维最佳常数。

若改为只固定总测量数 $n$ 或只固定独立冗余关系数 $r$，见[固定冗余的代价](REDUNDANCY-PRICE.md)。它给出两个主项常数均为一的对数平方根渐近式、可向上舍入的有限界和带符号排列构造。

多条关系下可直接构造一个连续分段线性最优规则，见[残差方向表](RESIDUAL-FAN.md)。它还给出同一张方向表上各个解释数的精确下界。
