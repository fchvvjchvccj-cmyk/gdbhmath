# C0019　同一长乘数上的两次真素数检验

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[C0019 专题](../contents/research-quantum.md#file-c0019)　·　[哥德巴赫问题与筛法奇偶性](../contents/2027-01-01.md#area-1)

2027-01-01 · [四角归约](C0019-FOUR-CORNERS.md)

**逐目标的另一条充分条件，纸面推导。** 四角篇取消了两轴的素数限制，要求四阶平均中精度达到对数的负四次方。这里保留短轴素数，长轴只作较浅的筛。两个真素数角的上界只需固定相对精度。已证一阶量、二阶量的下界和同阶上界。所需的精确上界仍未证。

## 1　命题

沿用[四角篇 §1](C0019-FOUR-CORNERS.md)逐个偶数 $N$ 的盒 $A_i=(x_i,y_i]$，$B_i=(N/(3y_i),2N/(3x_i))$，均取整数，$N^{1/8}\le x_i<y_i\le N^{.4999}$。$P$ 是真素数指示，$L=\log N$，$\mathfrak S=\mathfrak S(N)$。写

$$
u_i=\frac{\log y_i}L,\quad \nu_i=\frac{1/2-u_i}{16},\quad
 z_i=N^{\nu_i},\quad D_i=z_i^{14},\quad
 A_i'=A_i\cap\mathbb P,\quad B_i'=\{b\in B_i:P^-(b)>z_i\}.
$$

令 $w_i=|A_i'||B_i'|$，$W=\sum_i w_i$，对 $b\in B_i'$ 取

$$
r_i(b)=\frac1{\mathfrak S|A_i'|}\sum_{a\in A_i'} F(a,b),
      \qquad F(a,b)=P(N-ab)\log(N-ab).
$$

记 $\mathbb E$ 为先以 $w_i/W$ 选盒、再均匀选 $b\in B_i'$。固定同一个 $N$，对充分大的 $N$ 有

$$
|\mathbb E r-1| < 10^{-8},\qquad
   (1-10^{-8})^2\le\mathbb E r^2<33.                                \tag{1}
$$

只要该 $N$ 满足

$$
\boxed{\displaystyle\mathbb E r^2\le 1+\frac1{5000}},      \tag{2}
$$

就有 $J<S/3,\ G>.4U$，从而也通过 $7/3$ 保留率检验。只须计算

$$
\mathbb E r^2=\frac1{W\mathfrak S^2}
   \sum_i\frac1{|A_i'|}\sum_{a,c\in A_i'}\sum_{b\in B_i'}
                       F(a,b)F(c,b).                               \tag{3}
$$

其中 $a=c$ 对角统一为 $O(L^2/\min_i|A_i'|)$，远小于固定精度。全部乘数都取真值，$b$ 无需判定为素数，取值范围包括素数。式 (2) 对 $b$ 的平均和对 $i$ 的平均都不能擅自换成逐个要求。

## 2　常数和分布水平

使用 [Bombieri–Vinogradov 定理](https://terrytao.wordpress.com/2015/01/10/254a-notes-3-the-large-sieve-and-the-bombieri-vinogradov-theorem/)和[线性筛定理 2](https://terrytao.wordpress.com/2015/01/29/254a-supplement-5-the-linear-sieve-and-chens-theorem-optional/)。记上下函数为 $F_{\rm lin}, f_{\rm lin}$，$V(z)=\prod_{p\le z}(1-1/p)$。用到

$$
f_{\rm lin}(14)\le1\le F_{\rm lin}(14),\qquad
     F_{\rm lin}(14)-f_{\rm lin}(14)
       =2e^\gamma \rho(13)/14 <10^{-10}.                           \tag{4}
$$

由上下函数的微分递推，$s(F_{\rm lin}-f_{\rm lin})/(2e^\gamma)$ 等于 Dickman 函数 $\rho(s-1)$。初始段 $1\le s\le2$ 为 1，其后导数为 $-\rho(s-2)/(s-1)$。由 $u\rho(u)=\int_{u-1}^u\rho(t)dt$ 与单调性，$\rho(13)\le1/13!$。上下函数夹住 1 也可将线性筛用于每个素数独立排除一类的完整周期，此时余项为零。筛限端点遇到素数时取右极限。

对 $B_i$ 中普通整数，以 $D_i$ 作水平，筛除不超过 $z_i$ 的素数。$D_i$ 比 $|B_i|$ 小固定幂，进展余项和 $\ll D_i$。因此一致有

$$
|B_i'|=(1+\theta_i)|B_i| V(z_i),\quad |\theta_i|<10^{-9}.
$$

对 $a\in A_i'$ 且 $a\nmid N$，用 $N-ab$ 的素数列筛 $b$。因为 $a>z_i$，每个筛模数 $d$ 都与 $a$ 互素。若 $p\mid N$，$b$ 不可能被 $p$ 整除，故局部排除密度为零。其余筛素数的密度是 $1/(p-1)$。基本主量是 $|B_i| a/\varphi(a)$，筛积与 $V(z_i)$ 的比值为

$$
\prod_{p\mid N,\ p\le z_i}\frac p{p-1}
        \prod_{p\nmid N,\ p\le z_i}\left(1-\frac1{(p-1)^2}\right)
          =(1+o(1))\mathfrak S .
$$

因 $\nu_i\ge .0001/16$，截断完全一致。删除局部因子不破坏维数一的区间乘积上界。$a\mid N$ 的有界多个乘数对真计数没有贡献，主量损失也可忽略。

余项要在 $a,d$ 两重求和中支付。限制 $(d,N)=1$ 时，$d\mid b$ 对应唯一的单位进展 $N-ab\equiv N\bmod ad$。水平满足

$$
ad\le y_i D_i\le N^{1/2-(1/2-u_i)/8}\le N^{.4999875}.
$$

模数分解重数有界，因为 $a>N^{1/8}$ 只能是模数的有界多个素因子之一。对两个移动端点取最大后由分布定理，误差和为 $O_C(N L^{-C})$，$C$ 可任取。也可用[四角篇 §3](C0019-FOUR-CORNERS.md)的端点网格。每盒主量只比 $N$ 小固定对数幂。于是每盒 $r_i$ 均值在 $1\pm10^{-8}$ 内，得到 (1) 的前两项。

固定 $b\in B_i'$。若 $(b,N)>1$，$r_i=0$。否则反向筛，取 $a$ 的素数序列，筛 $N-ab$ 到 $x_i^{.245}$，水平 $x_i^{.49}$，参数 2。对 $p\mid bN$ 略过局部筛。对其他 $p$，素数 $a$ 排除一个单位类。此时分布定理用在 $a$ 上，模数只是筛模数，剩余类允许依赖 $b$。因 $b$ 的所有素因子大于 $N^{.0001/16}$，略过其因子的相对损失一致 $1+o(1)$。由 $F_{\rm lin}(2)=e^\gamma$，再乘 $L+O(1)$，

$$
0\le r_i(b)\le(1+o(1))\frac L{.245\log x_i}\le32.66 .
$$

故 $\mathbb E r^2\le32.66\mathbb E r<33$。这是同阶的粗上界，不能推出 (2)。

## 3　为何固定精度足够

按素数定理、Mertens 及上节的计数，以 $u=\log x/L$ 作份额变量有

$$
\frac{W}{N/(3L)}
       \le (.60+o(1))16\int_{.125}^{.4999}\frac{du}{u(1/2-u)}
       <190 .
$$

此处 $.60$ 已覆盖 $e^{-\gamma}$ 和上筛误差。积分精确为 $2\log(14997)$。具体地，$|A_i'|=(1+o(1))(y_i-x_i)/\log x_i$，$|B_i|\sim N/(3x_i)$，$\log z_i=\nu_i L$。于是总和是所示积分的 Riemann 和。为避免中点附近代价过大，$z_i$ 随盒下降。

在 (2) 下

$$
\mathbb E(r-1)^2< .000201 .                          \tag{5}
$$

取[四角篇 §6](C0019-FOUR-CORNERS.md)两种合数权及相应列名单 $Y_i\subseteq B_i$。每个 $b\in Y_i$ 都有 $P^-(b)>x_i>z_i$，故 $Y_i\subseteq B_i'$。以 $t_i\le t$ 记盒权，写 $T_i=|A_i'||Y_i|$。则

$$
\begin{aligned}
 \sum_i t_i\sum_{b\in Y_i}\sum_{a\in A_i'}F(a,b)
     &=\mathfrak S\sum_i t_i |A_i'|\sum_{b\in Y_i}r_i(b)\\
     &\le\mathfrak S\left(\sum_i t_iT_i+
       \sqrt{\sum_i t_i T_i}\sqrt{t W\,\mathbb E(r-1)^2}\right).
 \end{aligned}
$$

列名单允许事先或事后选择，所用的 Cauchy 只需要上面的包含。令 $c=3.815,t=1.5$ 或 $c=3.5,t=1$，代入前篇 (12)–(13)，除掉对数权，得

$$
[Z_j]/U\le c+\sqrt{190\,tc\cdot .000201}+.006+o(1).
$$

两者分别小于 $4.30$ 和 $3.88$。结合前篇 (11) 给出结论。更直接地，任何充分大的越线点都将迫使式 (3) 的两个真素数角出现超过 $1/5000$ 的相对超额。上式是在全部列上求平方之后给出的充分条件，并没有证明超额只能来自补数为二因子的列。

**缺口。** 已知均值很接近 1 并不禁止列内聚集。$a,c$ 不同且 $b$ 相同的两条进展 $N-ab,N-cb$ 在 $b$ 上平行。若仅有逐条 Brun 上界，平方平均仍可能超出 (2)。目前没有给出这两条进展的相消估计。

## 4　长轴全部取整数

还有一种不会出现筛函数误差的判据。将 $r_i(b)$ 原样延拓到 $b\in B_i$，写 $\mathbb E_0$ 为权 $|A_i'||B_i|$ 的盒平均和全列平均。令

$$
m_N(b)=\mathbf1_{(b,N)=1}
       \prod_{p\mid b,\ p\nmid N}\frac{p-1}{p-2},\qquad
 V_N=\frac{\varphi(N)}N
        \prod_{p\nmid N}\left(1+\frac{2p-3}{p(p-2)^2}\right).
$$

由于 $N$ 为偶数，分母不为零。**逐个 $N$ 无条件有**，对任意固定 $D>0$，

$$
\mathbb E_0 r^2 - V_N=\mathbb E_0(r-m_N)^2+O_D(L^{-D}).            \tag{6}
$$

这个公式也逐盒成立。因此有不带长轴筛的另一条充分条件

$$
\boxed{\mathbb E_0 r^2\le V_N+1/(32L)}.           \tag{7}
$$

它同样推出 $J<S/3$ 和 $G>.4U$。**没有证明 (7)**。此处的 $V_N$ 是全整数列的局部波动主项，不能用 1 替代。

**局部模型和交叉项。** 对 $j=1,2$ 写 $h_j$ 为仅支持在与 $N$ 互素的平方自由数上的乘性函数，素因子处
$h_j(p)=((p-1)/(p-2))^j-1$。有

$$
m_N(b)^j=\mathbf1_{(b,N)=1}\sum_{d\mid b}h_j(d),\qquad
 \sum_d h_j(d)/\sqrt d\ll1 .
$$

后一界由 Euler 乘积一致成立。在长轴平均时，$d\mid b$ 的比例 $\ll1/d$，故截到 $d\le L^C$ 的平均误差 $\ll L^{-C/2}$，乘 $r$ 后只多失一个对数幂，因为 $r\ll L$。对纯平方项，展开 $\mathbf1_{(b,N)=1}$ 后直接计数，截断段的总边界误差 $\ll L^{O(C)}\tau(N)/|B_i|$。于是 $\mathbb E_0 m_N^2=V_N+O_D(L^{-D})$，下同先取足够大的 $C$。

对 $r m_N$，非零行自动满足 $(b,N)=1$。对 $a\nmid N$，固定 $d\le L^C$ 后，$d\mid b$ 对应模 $ad$ 的单位进展，$(a,d)=1$。按四角篇 §3 的端点估计再对 $a\in A_i'$ 平均，得

$$
\mathbb E_{b\in B_i}r_i(b)\mathbf1_{d\mid b}
        =\frac1{\mathfrak S\varphi(d)}+O_{C,T}(L^{-T})
$$

对固定 $T$ 任意大。这里 $a/\varphi(a)=1+O(1/x_i)$，$a\mid N$ 的损失同样省固定幂。故

$$
\mathbb E_0 r m_N=
 \frac1{\mathfrak S}\prod_{p\nmid N}
       \left(1+\frac1{(p-1)(p-2)}\right)+O_D(L^{-D})
            =V_N+O_D(L^{-D}).
$$

补全无穷和用 $\sum h_1(d)\sqrt d/\varphi(d)\ll1$。末等式在 $p\nmid N$ 处用
$\frac{(p-1)^2}{p(p-2)}(1+\frac1{(p-1)(p-2)})=1+\frac{2p-3}{p(p-2)^2}$，
在 $p\mid N$ 处同为 $1-1/p$。展开平方即得 (6)。

**通过阈值。** 在 §3 的 $Y_i$ 上，$m_N(b)\le1+O(N^{-1/8})$，这是因为每个素因子大于 $x_i$ 且因子数有界。在全部列上由素数定理

$$
W_0=\sum_i|A_i'||B_i|
      =(\log(.4999/.125)+o(1))N/3 <1.39N/3 .
$$

将 §3 的 Cauchy 用于 $r-m_N$，用 (6)–(7) 得

$$
[Z_j]/U\le c+\sqrt{1.39\,tc/32}+.006+o(1).
$$

分别小于 $4.33,3.90$。注意 $W_0$ 比 $W$ 多一阶对数，正好由 (7) 的精度支付。这一版本中，长轴没有筛权、符号或素数指示。其非对角部分只有 $a,c,N-ab,N-cb$ 四处要求素性。后两项在固定 $a,c$ 后是两个斜率不同的一元线性式，联合检验依旧困难。

## 5　留下的单个非对角和

为固定下一步真正需要计算的量，令

$$
D_{ab}=\mathfrak S^{-1}F(a,b)-m_N(b).
$$

直接展开而不再取绝对值，得到

$$
\mathbb E_0(r-m_N)^2
     = \frac1{W_0}\sum_i\frac1{|A_i'|}
          \sum_{\substack{a,c\in A_i'\\a\ne c}}\sum_{b\in B_i}
                        D_{ab}D_{cb}
       +O\left(\frac{L^2}{\min_i |A_i'|}\right).
$$

对角本身非负，上界由 $F\le L$、$m_N\ll L$ 直接得到。只要**同一个 $N$** 的非对角和（含上式中的归一化）上界严格低于 $1/(32L)$ 且有固定比例余量，就足以通过检验。这里的困难是不同短素数共享同一个 $b$ 以及同一个截距 $N$。对每对 $a,c$ 取绝对值会丢掉符号。[长窗口证明 §2–5](C0019-LOCAL-VARIANCE.md)使用截距的平均。[同篇 §6](C0019-LOCAL-VARIANCE.md)给出了不允许直接由其他截距作连续延拓的模型原因。
