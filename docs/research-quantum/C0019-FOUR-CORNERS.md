# C0019　固定偶数的四角真素数计数

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[C0019 专题](../contents/research-quantum.md#file-c0019)　·　[哥德巴赫问题与筛法奇偶性](../contents/2027-01-01.md#area-1)

2027-01-01 · [八顶点比较](C0019-PRIME-CUBE.md)

**逐目标归约，纸面证明。** 只对原来的偶数作计算，不改变目标。四个乘数全用普通整数，不要求素性、粗数条件或互素性。四个角都检验真素数。下面证明主项是无条件下界，给出上界缺口的明确大小。尚未证明这个上界。

## 1　一个充分条件

令 $N$ 为充分大偶数，$L=\log N$，$I=(N/3,2N/3)$，$\mathfrak S=\mathfrak S(N)$ 为通常偶数奇异级数，$U=\mathfrak S N/(3L^2)$，$P(t)$ 为真素数指示。$S,J,G$ 分别为[C0019 综述](../five-research/筛法的奇偶性障碍与哥德巴赫问题.md)第五根筛后人数、刘维尔和、中央真素数有序对数。

取 $\eta=L^{-6}$，从 $N^{1/8}$ 到 $N^{.4999}$ 按公比 $1+\eta$ 分区，每到 $N^{1/5}$ 重新开始。最后不足一格的并入前一格。对各段 $(x,y]$ 定义

$$
A=(x,y]\cap\mathbb N,\qquad B=(N/(3y),2N/(3x))\cap\mathbb N,\qquad
  F(a,b)=P(N-ab)\log(N-ab).
$$

对 $a,c\in A$，$b,d\in B$ 彼此独立均匀，置

$$
Q(F)=\mathbb E_{a,c,b,d} F(a,b)F(c,b)F(a,d)F(c,d),\qquad
    Q_0(N)=\prod_{p\nmid N}
       \left(1+\frac4{(p-1)^2}+\frac1{(p-1)^3}+\frac1{(p-1)^4}\right).
$$

写 $\overline Q$ 为各盒 $Q$ 按 $|A||B|$ 加权的平均。去掉 $a=c$ 或 $b=d$ 的项（不改分母）只改变 $O(L^4(1/|A|+1/|B|))$，统一省固定幂。

**无条件下界。** 对每个固定 $D>0$，每盒均有 $Q(F)\ge Q_0(N)-O_D(L^{-D})$。

**逐点充分条件。** 若同一个充分大偶数通过

$$
\boxed{\ \overline Q\le Q_0(N)+\frac1{256}
                         \left(\frac{\mathfrak S}{L}\right)^4\ },    \tag{1}
$$

则在该偶数上

$$
J< S/3,\qquad G>.4 U.                               \tag{2}
$$

因此也通过[第十一根预筛的 $7/3$ 检查](C0019-AUDIT.md)。只要求对发生失守的目标排除四角超额。如果 (1) 对所有充分大的偶数成立，便同时解决 C0019 和充分大偶数的二元哥德巴赫问题。**(1) 的上界仍未证明。**

主要增量在 (1) 的形式。只需一种不带号的四素数上界，主项没有待定的局部概率，分解 $ab$ 的两轴都没有素数权。与[完整素数网格](C0019-FIBERS.md)及[任意格型](C0019-ARRAYS.md)不同，这里比较全整数矩形的总数和一个明确的 Euler 乘积。要得到这样的精度仍面临四角之间的乘法关系。

## 2　一个精确余项公式

矩阵均用实数，行列取概率测度，乘法表示按中间指标取平均，转置即伴随，$\|\cdot\|_2$ 表示核的平方平均开方。$Q(F)=\|FF^*\|_2^2$。设 $K=F-H$，$Z=H+K/3$，定义

$$
\mathcal D=Q(F)-Q(H)-4\mathbb E K(a,b)H(c,b)H(a,d)H(c,d).
$$

则

$$
\boxed{\mathcal D=\tfrac13 Q(K)+
       \|ZK^*+KZ^*\|_2^2+2\|Z^*K\|_2^2.}                           \tag{3}
$$

证明可沿 $p(t)=Q(H+tK)$ 展开。对任意四次多项式，
$p(1)-p(0)-p'(0)=\tfrac13[t^4]p+\tfrac12 p''(1/3)$。第二项中的两个平方由两行内积展开并换序即得。常数 $1/3$ 在 $H=-K/3$ 时取等。两次 Cauchy 给任意实权

$$
\left|\mathbb E K(a,b)u(a)v(b)\right|
       \le Q(K)^{1/4}(\mathbb E u^2\,\mathbb E v^2)^{1/2}.           \tag{4}
$$

本地 Lean验证了未归一化的标量展开、内积换序、(3) 推出的 $Q(K)\le3\mathcal D$ 以及 (4)。完整的矩阵等式 (3) 按上文纸面合并，归一化只除轴长。特别地，为了控制真素数因子选择后的偏差，可以先求四个角的完整模型，再只在一个角放入真素数作比较。下节不计算含两个或三个真素数的中间项。

## 3　一个角的真实分布

以下估计对 $x\ge N^\epsilon,\ y\le N^{1/2-\epsilon}$ 的同类盒均成立，$\epsilon>0$ 固定，轴长可比所在尺度短固定对数幂，且 $N-ab\asymp N$。令 $k_N=N/\varphi(N)$。若 $N-ab$ 是素数，则 $(ab,N)=1$，因为它大于 $a,b$。令

$$
H(a,b)= k_N\mathbf1_{(ab,N)=1}
       \sum_{\substack{q\le L^J\\(q,N)=1}}
           \frac{\mu(q)}{\varphi(q)}c_q(N-ab),                       \tag{5}
$$

其中 $c_q$ 是 Ramanujan 和。下文 $J$ 在 $L^J$ 中专指截断指数，区别于刘维尔和。$p\mid N$ 的因子完全提取，这避免在乘积尾项里对 $\prod_{p\mid N}(1+O(p^{-1/2}))$ 作错误的对数幂估计。

设 $m\le L^{3J}$ 为平方自由，$(m,N)=1$，$V(a,b)$ 为模 $m$ 的任意函数，模至多 1。写 $\rho_p(t)=p\mathbf1_{p\nmid t}/(p-1)$、$\rho_m=\prod_{p\mid m}\rho_p$。对每个 $D>0$，

$$
\mathbb E_{a,b} F(a,b)V(a,b)
  = k_N^{-1}\prod_{p\nmid mN}\left(1+\frac1{p(p-1)}\right)
       \mathbb E_{a,b\bmod m}V(a,b)\rho_m(N-ab)
        +O_{J,D}(L^{-D}).                                          \tag{6}
$$

**证明。** 固定 $(a,N)=1$，按 $b\bmod m$ 分列，每一列对应 $N-ab$ 在模 $am$ 的一个进展，计长约 $a|B|$ 的区间。非单位类无素数。由 [Bombieri–Vinogradov 定理](https://terrytao.wordpress.com/2015/01/10/254a-notes-3-the-large-sieve-and-the-bombieri-vinogradov-theorem/) 的端点最大值版，$am\le N^{1/2-\epsilon} L^{3J}$，不同 $a$ 模数不同，乘 $m$ 和盒长归一化仍能保留任意对数幂。若使用只有固定端点的版本，先以 $N/L^C$ 为间距取网格，取 $C$ 大于 $D$ 加所有固定对数损失。每个进展的端点误差平凡地至多 $O(L(N/(am L^C)+1))$，网格点个数由先提高分布定理的精度支付。用素数幂加权版本时，每个模数舍去 $O(\sqrt N L^2)$ 也足够。故主项化为

$$
\mathbb E_{a\in A}\mathbf1_{(a,N)=1}
    \prod_{\substack{p\mid a\\p\nmid m}}(1-1/p)^{-1}
      \mathbb E_{b\bmod m}V(a,b)\rho_m(N-ab).
$$

此处允许 $p\mid (a,m)$，因这时 $p\nmid N-ab$ 自动满足，不能重复计算 $p/(p-1)$。

展开乘积为 $\sum_{d\mid a,(d,m)=1}\mu^2(d)/\varphi(d)$。与 $(a,N)=1$ 合用只留 $(d,mN)=1$。再容斥 $e\mid(a,N)$。按 $a\bmod m$ 作计数，余项 $\ll m\tau(N) L^{O_J(1)}/|A|$，因为 $d\le y$ 的系数绝对和 $O(\log(2y))$。主项 $d$ 和补至无穷损失 $O(y^{-1+o(1)})$，$e$ 和给 $k_N^{-1}$。这证明 (6)。没有假设某个单独模数的剩余类素数定理。

还有简单计数式，对任一模 $m$ 的有界函数 $V$，

$$
\mathbb E_{a\in A}\mathbf1_{(a,N)=1}V(a)
       = k_N^{-1}\mathbb E_{a\bmod m}V(a)
            +O(m\tau(N)\|V\|_\infty/|A|).                           \tag{7}
$$

另一轴同理。

## 4　四角局部乘积及一次变分

在 $p\nmid N$ 处，给每条边 $ij$ 权 $\rho_p(N-ij)=1+v_{ij}$，其中 $v_{ij}=-c_p(N-ij)/(p-1)$。对两行两列分别作独立局部均值。任一非空边集 $E$ 的展开系数

$$
\left|\mathbb E\prod_{ij\in E}v_{ij}\right|\ll p^{-2}
$$

一致成立。一边时均值为 $1/(p(p-1))$。至少两边时，用 $|v|\ll 1/p+\mathbf1_{ij=N\bmod p}$，两个不同的等式即使共用一个顶点，联合概率仍至多 $1/p^2$，其余因子至多 1。故把绝对展开项乘全部参与素数之积的平方根后仍可求和。任一边的平方自由分母超过 $L^J$ 的总损失为 $O(L^{-J/2})$。

将 (5) 四次展开，公共周期至多 $L^{4J}$。对所有顶点使用 (7)，$k_N^4$ 与四个单位密度精确相消。其余各处按中国剩余定理求平均。每处固定两行 $a,c\bmod p$，列的可行数为 $p$（两行全零）、$p-1$（恰一零或相等非零）、$p-2$（非零相异），两列独立。故

$$
\mathbb E\prod_{ij}\rho_p(N-ij)
   =\frac{p^2+3(p-1)^3+(p-1)(p-2)^3}{(p-1)^4}
   =1+\frac4{(p-1)^2}+\frac1{(p-1)^3}+\frac1{(p-1)^4}.
$$

在 $p\mid N$ 处四个顶点须全非零，归一后恰为 1。于是 $Q(H)=Q_0+O(L^{-J/2}+N^{-\epsilon+o(1)})$。

**换一个角。** 在 $\mathbb E F(a,b)H(c,b)H(a,d)H(c,d)$ 中固定三个模型分母，令其最小公倍数为 $m$。$(ab,N)=1$ 由真素数保证，故只对 $c,d$ 使用 (7)。剩下两轴按 (6) 展开，因子 $k_N^3$ 同样完全相消。在 $p\mid m$ 处得到真角的 $\rho_p$ 和其余角已选展开项。在 $p\nmid mN$ 处，(6) 的 $1+1/(p(p-1))$ 恰是只展开真角时的局部均值。于是得到四角乘积的同一个绝对收敛展开，只有三条边截断分母。各分母组合的误差由先固定 $J$ 后提高 (6) 的精度支付。

综上，对任意精度 $D$，先取 $J>2D$，再取足够大的进展定理误差指数，有

$$
Q(H)=Q_0+O_D(L^{-D}),\qquad
 \mathbb E F(a,b)H(c,b)H(a,d)H(c,d)=Q_0+O_D(L^{-D}).
$$

由 (3) 得

$$
Q(F)\ge Q_0+\tfrac13 Q(F-H)-O_D(L^{-D}).                    \tag{8}
$$

实际使用只需 $D=10$。这也证明了 §1 的无条件下界。

## 5　如何在模型上读取真正的素因子

对每个盒选 $u(a)=P(a)$。列权 $v(b)$ 可取 $\mathbf1_{P^-(b)>x}$，也可再限 $\Omega(b)$ 为奇数。记 $V_i=|A_i||B_i|$，$T_i=\sum_{a,b}u(a)v(b)$。对每个 $D$ 取 $J$ 足够大，则

$$
\sum_{a,b}u(a)v(b)H(a,b)=\mathfrak S\,T_i+O_D(V_iL^{-D}).   \tag{9}
$$

确实，先去掉 $1_{(ab,N)=1}$ 的限制，变化至多 $V_i N^{-1/8+o(1)}$。因为 $a$ 及每个 $b$ 因子都大于 $N^{1/8}$，整除 $N$ 的这类因子只有有界多个，按倍数计数，轴长至少 $N^{1/8-o(1)}$。两个轴各自在模 $q\le L^J$ 的单位类中等分到绝对误差为轴长乘任意负对数幂。$a$ 轴用 Siegel–Walfisz。$b$ 轴按有序素因子元组除以阶乘，固定其余轴乘积，最后一枚素数用同一定理，因子数有界、倒数和至多固定对数幂。平方因子代价为 $O((\sup B_i)/x)$。此种等分不要求某个很窄的层本身有正主项。

单位 $a,b$ 的乘积均匀分布，所以 $p\nmid N$ 处有
$\mathbb E_{\rm units} \rho_p(N-ab)=1-1/(p-1)^2$。绝对展开的尾部同样可用分母平方根支付。乘上 $k_N$ 正是 $\mathfrak S$。由 (4)、(8)、(9)，

$$
\sum_{a,b}u(a)v(b) F(a,b)\le
     \mathfrak S T_i+O_D(V_i L^{-D})
      + V_i^{1/2} T_i^{1/2} Q(F_i-H_i)^{1/4}.                     \tag{10}
$$

若取下界则末项取负。$F$ 的行列仍是所有整数，只有在这一步才选择要读的子集。

## 6　把误差合并后检验两个目标

写 $R_s=\mathbf1_{P^->N^{1/s}}$，$E=Y_2+Y_4$ 为第五根筛的偶层。对任意补数权 $Z$ 记 $[Z]=\sum_{q\in I}P(N-q)Z(q)$。取两种非负合数权

$$
Z_1=R_8-R_5+\tfrac32 E,\qquad Z_2=R_8-P.
$$

有 $[Z_1]=[R_8]-S+\tfrac34(S+J)$，$[Z_2]=[R_8]-G$。由[经典线性下筛](C0019-FIBERS.md)以水平 $\sqrt N/\log^C N$ 筛 $N-p$，参数趋于 4，得

$$
[R_8]\ge(4\log3-o(1))U>4.394 U.                 \tag{11}
$$

以下上界均允许按重数分层。

**按最小素因子选盒。** 对 $Z_1$，若 $a\le N^{1/5}$，取 $v=\mathbf1_{P^->x}$ 和系数 $w_i=1$。较大 $a$ 时列再限奇数层，$w_i=3/2$。对 $Z_2$，所有盒均取前一种列和 $w_i=1$。每个最小素因子 $a\in(x,y]$ 的入选行，若 $a\le N^{.4999}$，就由该盒覆盖。允许在较小下限 $x$ 处筛 $b$，故包括等因子行。

用 $\mathcal B(u)=\sum b_j(u)$ 记分层系数。[单列分层积分](C0019-COMPOSITE.md)和下段的误差给出

$$
\sum_i w_i T_i \le (c+o(1))\frac{N}{3L},\qquad
 c=\begin{cases}
 \mathcal B(8)-\mathcal B(5)+\tfrac32(b_2(5)+b_4(5))<3.815,&Z_1,\\
 \mathcal B(8)-1<3.5,&Z_2.
 \end{cases}                                                       \tag{12}
$$

积分只需 $\mathcal B(8)<4.5,\ \mathcal B(5)>2.8,\ b_2(5)+b_4(5)<1.41$，由有理上下矩形和检验。

乘积窗超出的部分位于两条总长 $O(\eta N)$ 的边带，每整数表示数至多为它的大素因子数，故损失 $o(N/L)$。若列中有更小或相等的素因子 $r$，则 $x<r\le a$，即 $a,r$ 在同一窄段。这样的行至多
$\ll N\sum_a a^{-1}\sum_{x<r\le a} r^{-1}\ll N(\eta+N^{-1/8})L=o(N/L)$，内外均可放宽到整数。因而多计同样可忽略。

**近平方根尾段。** 剩下的 $a>N^{.4999}$ 只能是两因子行，且 $a\le\sqrt N$。固定这个素数 $a$，在 $b\in I/a$ 的素数上筛 $N-ab$，取水平 $N^{.22}$、筛限 $N^{.11}$。此处进展模数是筛模数本身，因为 $a$ 固定且处处可逆。由 Bombieri–Vinogradov 对端点 $\asymp N/a$ 的一致界，参数 2 的[线性上筛](https://terrytao.wordpress.com/2015/01/29/254a-supplement-5-the-linear-sieve-and-chens-theorem-optional/)给每个 $a$ 的上界

$$
(2/.22+o(1))\frac{\mathfrak S N}{3a L\log(N/a)} .
$$

这里已算入筛积 $\mathfrak S e^{-\gamma}/(.11L)$，筛函数 $F(2)=e^\gamma$，$a$ 大于筛限，若 $a\mid N$ 该段实际为零。按素数定理合并后除以 $U$，算上最大权 $3/2$ 仍至多

$$
\tfrac32(2/.22)\int_{.4999}^{.5}\frac{du}{u(1-u)}+o(1)<.006 .    \tag{13}
$$

**合并。** $V=\sum_i V_i=(.3749+o(1))NL/3$，由 $\sum (y-x)/x=(.4999-1/8+o(1))L$ 直接算出。$w_i\le w$，$Z_1,Z_2$ 分别取 $w=1.5,1$。由 (8) 及 (1)，

$$
\sum_i V_i Q(F_i-H_i)
      \le (3/256+o(1))\,V (\mathfrak S/L)^4 .
$$

用 $V_i$ 加权的 Cauchy 两次，

$$
\sum_i w_i\sqrt{V_i T_i}\, Q(F_i-H_i)^{1/4}
   \le\left(\sum_i w_i T_i\right)^{1/2}
          \left(w V^{1/2}\left(\sum_i V_i Q(F_i-H_i)\right)^{1/2}\right)^{1/2}.
$$

在 (10) 中合并所有盒，再除以 $L+O(1)$ 去掉真素数的对数权。由 (12)–(13) 得

$$
[Z_i]/U \le c+\sqrt{.3749\, w c}\,(3/256)^{1/4}+.006+o(1).
$$

右侧两种情形分别小于 $4.31$ 和 $3.89$。结合 (11) 即得 (2)。所有比较均只涉及当前 $N$，没有在多个偶数中选择。
