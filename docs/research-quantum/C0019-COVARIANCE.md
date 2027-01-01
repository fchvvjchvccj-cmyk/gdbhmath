# C0019　固定偶数的偏差等于大模数上的平均协方差

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[C0019 专题](../contents/research-quantum.md#file-c0019)　·　[哥德巴赫问题与筛法奇偶性](../contents/2027-01-01.md#area-1)

2027-01-01 第二轮 · [同分母求和](C0019-DENOMINATORS.md)

**以 Dirichlet GRH 为输入的纸面定理。** 以下 H 沿用[项目记号](C0019-LEAN.md)。前篇从同一目标的加法频率中剥掉局部主项。现在直接使用两列**真实整数在剩余类中的计数**，在许多大模数上平均一次。这能把导子接近 $N$ 的问题换到模数略大于平方根的尺度。还可强制每个模数都带一个预先指定的因子。没有证明协方差的逐目标单侧上界。

## 1　结论

用 $I=(N/3,2N/3), L=\log N$。$P$ 是 $I$ 中真素数指示，$B$ 是 $I$ 中 $P^-(n)>N^{1/5}$ 的两素因子数指示，允许平方。令

$$
s=N-n,\qquad g(t)=\mathbf1_I(t)/\log t,\qquad
 G=\int_I g(t)\,dt,\qquad M_B=\sum_n B(n)g(N-n).
$$

约定区间外 $g=0$。对 $1\le d<N/3$，记

$$
P_d(v)=\sum_{t\equiv v\bmod d}P(t),\qquad B_d(v)=\sum_{n\equiv v\bmod d}B(n).
$$

所有 $P$ 自动与 $d$ 互素。用以下未除以单位类个数的协方差和

$$
\begin{aligned}
 Z_d(N)
 &=\sum_{v\bmod d}^{*}
      \left(P_d(v)-\frac{|P|}{\varphi(d)}\right)B_d(N-v)\\
 &=\sum_n B(n)
       \left(P_d(N-n)-\frac{\mathbf1_{(N-n,d)=1}}{\varphi(d)}|P|\right).
 \end{aligned}                                                       \tag{1}
$$

第一行可以把 $B_d(N-v)$ 再减去它在这些单位 $v$ 上的均值。不能擅自要求 $N-v$ 是单位。

取固定非负二阶 Gevrey 函数 $w$，支撑在 $(1,2)$ 内，$\int w=1$。例如将标准光滑鼓包平移伸缩后归一化。固定 $0<\delta<1/2$。对任意 $A>0$ 存在 $C=C(A,\delta,w)$，使在 H 下，对每个充分大的偶数，任取正整数 $a$ 和实数 $R$ 满足

$$
\sqrt N L^C\le R,\qquad Q=aR\le N^{1-\delta},
$$

均有

$$
\boxed{\displaystyle
        \frac1R\sum_{d\ge1}w(d/R)Z_{ad}(N)
        = C_2-M_B\mathfrak S(N)+O_{A,\delta,w}(N L^{-A}).}              \tag{2}
$$

这里 $C_2=\sum_n P(N-n)B(n)$。$a$ 可以与 $N$ 有公因子。$a=1$ 已把此前每个辅助模数内最多一对的情形换成了每个剩余类可有接近平方根个候选整数的情形。式 (2) 的平均量既没有直接加入 $C_2$，也没有剔除配对中的真实等式。

在[前轮分层筛界](C0019-SEMIPRIME.md)下，若 $1/11$ 预筛的 $7/3$ 检验失守，则对所有允许的 $a,R$，

$$
\frac1R\sum_{d\ge1} w(d/R) Z_{ad}(N)>.10780\, U .     \tag{3}
$$

这里 $M_B=(\log4+o(1))N/(3L^2)$，$U=\mathfrak S(N)N/(3L^2)$。证明其中任意一个平均值不超过此界即可。证明 (2) 不使用保留率假设。

## 2　同余中的对角和非零余商

统一允许常数 $L^{O(1)}$，在选择 $C$ 前记录各处所需的固定对数幂。令 $s=N-n$。对 $\sum_t P(t)\mathbf1_{ad\mid t-s}$，$t=s$ 在每个 $d$ 中出现一次。其加权平均为 $C_2+O(N/R)$。其余以 $|t-s|=akd$ 换元，令 $W(u)=w(|u|)$，得到

$$
\frac1R\sum_{1\le k\le N/Q}\ \sum_{n,t:\ t\equiv s\bmod ak}
               B(n)P(t) W\left(\frac{t-s}{kQ}\right).              \tag{4}
$$

$W(0)=0$，不会重新引入对角。换元的有限版本见 Lean 的 swap。

**小模数替换。** (4) 中把内和换为

$$
\sum_n B(n)\frac{\mathbf1_{(s,ak)=1}}{\varphi(ak)}
                 \int g(t)W\left(\frac{t-s}{kQ}\right)\,dt          \tag{5}
$$

后，逐 $k$ 取误差绝对值、加总、除以 $R$，至多

$$
L^{O(1)}\left(\frac{N^2}{QR}+\frac{N^{3/2}}R\right).             \tag{6}
$$

这一步不能只对每个 $n$ 使用一次 GRH 的进展误差。下面证明 (6)。

### 2.1　有加法相位时的二范数

记 $h=ak\le N/R$，$T=1+N|\beta|$。对任一类 $v\bmod h$，令

$$
\begin{aligned}
 X_v(\beta)&=\sum_{t\equiv v\bmod h}P(t)\mathrm e(\beta t)
      -\frac{\mathbf1_{(v,h)=1}}{\varphi(h)}
                      \int g(t)\mathrm e(\beta t)\,dt,\\
 Y_v(\beta)&=\sum_{n\equiv v\bmod h}B(n)\mathrm e(\beta n),\\
 Y^{(b)}(\beta)&=\sum_{(n,h)=b}B(n)\mathrm e(\beta n),\qquad b\mid h .
 \end{aligned}
$$

在 $T\le N^2$ 内，由 H 有

$$
\begin{aligned}
   &\sum_v|X_v|^2\ll NT L^{O(1)},\\
   &\sum_{v\bmod h}\left|Y_v-\frac{Y^{((v,h))}}{\varphi(h/(v,h))}\right|^2
                                               \ll NT L^{O(1)},\\
   &\left|\sum_{v\equiv c\bmod b}X_v\right|\ll
                       \sqrt{NT}L^{O(1)}\qquad(b\mid h).
 \end{aligned}                                                       \tag{7}
$$

第三行可以直接在模 $b$ 使用第一行，因为模 $h$ 的单位群在模 $b$ 的单位群上均匀，且非单位类不接收任何单位。

为说明 (7) 的对数精度，在素数轴的任意子区间 $J\subset[M,2M]$、$N^{1/5}/3\le M\le N$ 上，对模数不超过 $N$ 的特征有

$$
\sum_{p\in J}\chi(p)p^{i\tau}
   -\mathbf1_{\chi=1}\int_J x^{i\tau}\frac{dx}{\log x}
        \ll \sqrt M L^{O(1)} \qquad (|\tau|\le N^{10}).             \tag{8}
$$

沿用[相位校准中的移线](C0019-CALIBRATE.md) §3，但新竖线取 $1/2+1/L$。先用 $\Lambda$ 和离端点不超过 2 的光滑化。由 H 和单位高度零点计数，$-L'/L(s-i\tau,\chi)$ 在该线上至多 $O(L\log(N(2+|\Im s|+|\tau|)))$，主特征的极点取留数。诱导特征缺少的 Euler 因子在此线只付对数幂。测试的 Mellin 变换按零、一、二次分部积分取最小值，竖线绝对积分为 $\sqrt M L^{O(1)}$，端点、素数幂、对数权由直接计数及部分求和处理。

对固定光滑截函数 $\eta$，在 $[1/3,2/3]$ 上取 1，支撑于 $(1/4,1)$，将 $\eta(x)\mathrm e(N\beta x)$ 按 $x^{i\tau}$ 作 Mellin 展开。变换一范数 $\ll\sqrt T$，因为 $|\tau|\le c T$ 上用 Plancherel 和 Cauchy，外部取绝对常数 $c$ 足够大后对非驻相积分反复分部，得任意次 $|\tau|^{-1}$ 节省。$|\tau|>N^4$ 的尾部任意次幂小。对 (8) 使用此展开，再对单位群用 Parseval 得第一行。

对第二行，$b=1$ 的非主特征和写成有序两素数乘积除以 2，加上平方修正，后者至多 $O(\sqrt N)$。两轴二倍分段，尺度 $M,V$ 满足 $MV\asymp N$，轴上保留第五根条件。以半整数端点的截断 Perron 对乘积限制在 $I$ 的条件分离，实部 $1/L$，高度 $N^5$。每对至多损失 $O(N/N^5)$，因为乘积距截点至少 $1/2$，变换一范数 $O(L)$。对两轴的同一非主特征分别用 (8)，实幂权由部分求和处理。再作上段的 Mellin 展开，得 $\ll\sqrt{NT}L^{O(1)}$。

$b>1$ 时，$b\le h<N/3<n$，所以有效的 $b$ 只能是一枚超过第五根的素数。写 $n=bv'$，$v'$ 为素数，$(v',h/b)=1$。单位群现在用模 $h/b$，仍只估计非主特征，单轴用 (8) 即可。可能的 $b$ 只有有界多个。各层分别 Parseval，得第二行。这个处理包括平方和非单位情形。

### 2.2　双重误差和单边主项

在 (4) 与 (5) 的差中，对 $W$ 作 Fourier 反演，$\beta=\xi/(kQ)$，相位另乘 $\mathrm e(-\beta N)$。由二阶 Gevrey 截断，$|\widehat W(\xi)|\ll \exp(-c\sqrt{|\xi|})$，故只需 $|\xi|\le L^4$。先取 $Y$ 的去均值部分，与 $X_{N-v}$ 配对，用 (7) 前两式，积分的误差至多 $N(1+N/(kQ)) L^{O(1)}$。

$Y$ 的主项不宜按各剩余类取绝对值。对 $b\mid h$，由容斥及 (7) 末行，

$$
\left|\sum_{(v,h)=b} X_{N-v}\right|
      \le \sum_{u\mid h/b}
              \left|\sum_{z\equiv N\bmod bu} X_z\right|
      \ll \tau(h)\sqrt{NT} L^{O(1)} .
$$

而 $Y^{(b)}$ 只在 $b$ 的倍数上取样，作为 $\beta$ 的函数周期为 $1/b$。积分区间短于一周期，因为 $kQ/b\ge R$。故

$$
\int_{|\xi|\le L^4}|Y^{(b)}(\xi/(kQ))|^2\,d\xi
          \le\frac{kQ}b\sum_{b\mid n}B(n)^2\ll\frac{kQN}{b^2}.
$$

用 Cauchy 并乘 $1/\varphi(h/b)\ll bL/h$，该项至多 $N^{3/2} L^{O(1)}\tau(h)/h$。再用 $\tau(ak)\le\tau(a)\tau(k)$、$\tau(a)\le a$，对 $k\le N/Q$ 求和即得 (6)。

## 3　换元后主项的两个尺度

对正整数 $s$ 定义

$$
A_s(v)=\frac{v\mathbf1_{(s,v)=1}}{\varphi(v)},\qquad
      \kappa_s(\ell)=\frac{\mu(\ell)c_\ell(s)}{\varphi(\ell)},\qquad
      b_\ell=\frac{\ell}{(\ell,a)}.
$$

逐素数相乘得

$$
A_s(ak)=\sum_{\ell\mid ak}\kappa_s(\ell)
                =\sum_{b_\ell\mid k}\kappa_s(\ell).
$$

在 $p\mid s$ 处 $\kappa_s(p)=-1$，否则为 $1/(p-1)$。并记 $c_w=\int_1^2 w(u)\,du/u$。对 $s\le N$ 及 $2\le X\le 2N$ 有

$$
\sum_{\ell\le X}|\kappa_s(\ell)|\ll L^2\tau(s),\qquad
 \sum_{\ell>X}\frac{|\kappa_s(\ell)|}{\ell}\ll\frac{L^2\tau(s)}X.       \tag{9}
$$

第一式从 $c_\ell$ 的约数展开得到，第二式对二倍段相加，对超过 $2N$ 的段用该段端点的对数。

对固定 $n$，在 (5) 中改元 $t=s\pm kQu$，并记入 $1/R$。其主项成为

$$
\sum_{\ell\ge1}\kappa_s(\ell)
   \sum_{i\ge1}\int_1^2 w(u)
      \{g(s+i b_\ell Q u)+g(s-i b_\ell Q u)\}\,du.                  \tag{10}
$$

注意 $kQ/R=ak$。对 $H_0>0$ 令

$$
\mathcal R_{H_0}(s)=
     \sum_{i\ge1}\int_1^2 w(u)\{g(s+iH_0u)+g(s-iH_0u)\}\,du
         -\frac{c_w}{H_0}G.                                         \tag{11}
$$

(10) 的积分主项为

$$
\frac{c_wG}{Q}\sum_{\ell\ge1}
                                    \frac{\kappa_s(\ell)}{b_\ell}.
$$

这项远大于所求精度，必须和 (1) 中的大模数均值对消。

确实，先把 (1) 中 $|P|$ 换成 $G$。由 H，代价 $\ll N^{3/2} L^{O(1)}/Q$，已对 $n$ 求和。固定 $s$，大模数均值中乘 $G$ 的系数为

$$
\frac1Q\sum_{\ell\ge1}\kappa_s(\ell)
           \sum_{b_\ell\mid d}\frac{w(d/R)}{d}.
$$

当 $b_\ell\le2R$ 时，内和为 $c_w/b_\ell+O_w(1/R)$，由函数 $w(u)/u$ 的有界变差得到。这里 $\ell\le2aR$。当 $b_\ell>2R$ 时内和为零。估计遗漏的连续项时按 $v=(\ell,a)$ 分组，不能一概只用 $\ell>2R$ 后损失一个 $a$。具体为

$$
\sum_{b_\ell>2R}\frac{|\kappa_s(\ell)|}{b_\ell}
 \le\sum_{v\mid a}v\sum_{\ell>2Rv}\frac{|\kappa_s(\ell)|}{\ell}
 \ll\frac{\tau(a)L^2\tau(s)}R .
$$

故减去均值后的总误差 $\ll N^2\tau(a)L^{O(1)}/(QR)\ll N^2 L^{O(1)}/R^2$。至此，(4) 扣除 (1) 的均值后只剩

$$
\sum_{\ell\ge1}\sum_{n\in I} B(n)
                    \kappa_{N-n}(\ell)\mathcal R_{b_\ell Q}(N-n)   \tag{12}
$$

及已控制的误差。特别地，不能只因 (11) 是求和与积分的差就扔掉它。

## 4　零点处漏掉的一行

这里的零点指余商为零，与 $L$ 函数零点无关。证明两个实分析估计，$\mathrm{Var}$ 为全实轴总变差。

$$
\begin{aligned}
 \|\mathcal R_{H_0}\|_\infty+\mathrm{Var}(\mathcal R_{H_0})&\ll 1/L,\\
 \sum_{s\in I\cap\mathbb Z}|\mathcal R_{H_0}(s)+g(s)|&\ll (1+H_0)/L.
 \end{aligned}                                                       \tag{13}
$$

常数与 $H_0$ 无关。对 $v\ge0$，置

$$
\Theta(v)=\sum_{i\ge1}\int_1^2 w(u)\mathbf1_{iu\le v}\,du-c_w v .
$$

则 $\Theta(0)=0$，且 $\Theta'(v)=\sum_{i\ge1}w(v/i)/i-c_w$。在 $v\ge1$ 对 $x\mapsto w(1/x)/x$（正半轴以外补零）用 Poisson 求和，得 $\Theta'(v)\ll_T v^{-T}$，任意固定 $T$。在 $0\le v\le1$ 导数有界。又

$$
\Theta(v)= -\int w(u)\{v/u\}\,du\ \longrightarrow\ -1/2 .
$$

花括号为小数部分。极限由 $y=1/u$ 后对周期函数逐周期积分得到。因此

$$
\Theta(v)+1/2\ll_T(1+v)^{-T}
$$

且 $\Theta$ 有界变差。定义 $\mathcal D(x)=\mathrm{sgn}(x)\Theta(|x|)$。这是 (11) 中双侧取样测度减去常密度测度的一份原函数。分部积分给

$$
\mathcal R_{H_0}(s)=-\int\mathcal D((x-s)/H_0)\,dg(x).              \tag{14}
$$

可先把 $g$ 改成右连续版本，(11) 不受端点单值影响。总变差的乘积界给 (13) 第一行。将 $\mathcal D$ 换成 $-\mathrm{sgn}/2$ 时右端为 $-g(s)$，因为 $s$ 在开区间内。差受 $O_T((1+|x-s|/H_0)^{-T})$ 控制，按整数 $s$ 求和得第二行。**每一侧补半行，合计减去完整一行。**

## 5　为什么端点给出的是完整奇异级数

取 $D_0=\sqrt N/L^{C_0}$，$C_0$ 由[同分母篇 §4 的进展估计](C0019-DENOMINATORS.md)选定，最后再取 $C$，使 $N/R<D_0$。若 $\ell>D_0$，则 $b_\ell Q\ge \ell R>N$，(11) 中所有实际采样消失。由 (9) 知 (12) 在这些 $\ell$ 上的总成本

$$
\ll N^2 L^{O(1)}/(R D_0),
$$

可以使之为 $O_A(NL^{-A})$。不能在 $\ell=N/Q$ 就截断积分尾项。

对于 $\ell\le D_0$，使用前篇 (8) 的加强形式

$$
\sum_{h\le D_0}\ \max_{J'\subset I}
  \left|\sum_{\substack{n\in J'\\ n\equiv N\bmod h}}B(n)
       -\frac{\mathbf1_{(N,h)=1}}{\varphi(h)}\sum_{n\in J'}B(n)\right|
            \ll_{A'} NL^{-A'},                                      \tag{15}
$$

其中 $J'$ 遍历子区间。为核对上确界，将 $I$ 分成 $O(L^{B_2})$ 段，先对公共前缀端点应用前篇 (8) 的证明，不带 $1/\log(N-n)$。各模数独立舍入端点损失 $\ll N/(hL^{B_2})+1$ 及均值项 $\ll N/(\varphi(h)L^{B_2})$。先取 $B_2$ 充分大，再在公共端点要求更高对数精度即可。

展开 $\kappa_{N-n}(\ell)$，对每个 $h\mid\ell$ 用 (15) 及 (13) 第一行做部分求和，$h$ 对所有倍数的绝对系数和 $\ll L^2$。如前篇式 (7)–(8) 后的局部恒等式，(12) 成为

$$
\sum_{\ell\le D_0}\frac{\mu^2(\ell)c_\ell(N)}{\varphi(\ell)^2}
         \sum_n B(n)\mathcal R_{b_\ell Q}(N-n)+O_A(NL^{-A}).         \tag{16}
$$

$\ell>N^{\delta/2}$ 的系数绝对和省固定幂，由前篇 §6 的带 $1/4$ 次幂欧拉乘积估计即可。其余 $\ell$ 有 $b_\ell Q\le N^{1-\delta/2}$。由 (13) 第二行，内和为 $-M_B+O(N^{1-\delta/2})$。恢复欧拉乘积得

$$
(12)=-M_B\mathfrak S(N)+O_A(N L^{-A}).
$$

加回真实等式一行 $C_2$ 即得 (2)。$C_0$ 只依赖要支付的固定对数幂，(6) 及尾部在 $C$ 最后取大时都能达到所需精度。

## 6　解释与限制

* 若只看每个大模数上素数和两素因子数的**边际**分布，漏掉的是 (1) 的内积。模数上做平均后，该内积仍准确记住单个目标的偏差。它可以取任意允许的公共因子 $a$，但不同 $a$ 并不提供独立样本。
* 把 (4) 的每个非零余商都单独用平均估计替换，仍会剩下 $C_2$。另一方面，把非零余商的显式主项全部当成积分会漏掉 $-M_B\mathfrak S(N)$，使得正常的素数配对也看起来带有偏差。
* 有限换元、区间端点的分析、主项消去与进展分布是不同步骤。本文没有证明 (3) 左侧的小上界，也没有把 H 当作对两列高导子相位的联合分布定理。

## 7　两列和比值三处同时保留高导子

本节在 (2) 的基础上进一步缩小需要研究的谱范围。以 $m=ad$ 写单个模数。对模 $m$ 特征在非单位补零，以 $f_\chi$ 表示本原导子。定义

$$
A_\chi=\sum_t P(t)\chi(t),\quad B_\psi=\sum_n B(n)\psi(n),\qquad
 K_m(\chi,\psi;x)=\frac1{\varphi(m)}
        \sum_{v\bmod m}\overline{\chi(v)}\psi(x-v).
$$

固定 $A>0$，$D$ 为足够大的固定常数，置

$$
Y=L^D\tau(a),\qquad Z=L^{3D}\tau(a)^4 .
$$

只加以下特征对

$$
\chi,\psi\ne 1,\qquad
 f_\chi>m/Y,\qquad f_\psi>m/Y,\qquad
 f_{\psi/\chi}>\frac{m}{(N,m)Z}.                                   \tag{17}
$$

记

$$
\mathcal H_m(N)=
  \Re\frac1{\varphi(m)}\sum_{\text{满足 (17) 的特征对}}
       A_\chi\,\overline{B_\psi}\,K_m(\chi,\psi;N).
$$

则 H 下，在 (2) 的范围内取 $C$ 足够大，有

$$
\frac1R\sum_{R<d<2R}|Z_{ad}(N)-\mathcal H_{ad}(N)|\ll_A NL^{-A}.    \tag{18}
$$

注意 (18) 在模数之间取绝对值，仍须先在**每个模数内部**作带号相加。

### 7.1　非单位部分和两个输入导子

记 $X(v)=P_m(v)-|P|\mathbf1_{(v,m)=1}/\varphi(m)$。由 H，§2.1 在 $\beta=0$ 给 $\|X\|_2\ll\sqrt N L^{O(1)}$，在任一约数模上的任一类的和也有此界。§2.1 此处只用 $m<N/3$ 及 $m\le N$，可以用于大模数。按 $b=(n,m)$ 拆分 $B$。各组的主特征贡献与 §2.2 同理，用 $|Y^{(b)}(0)|\le N/b$，得 $O(N^{3/2}L^{O(1)}\tau(m)/m)$。对 $m=ad$ 求平均得到 $O(N^{3/2}L^{O(1)}/R)$。若 $b>1$，非主部分二范数用剩余单素数轴可得 $\ll\sqrt{N/b}L^{O(1)}$，每个模数只有有界多种可能的 $b>N^{1/5}$，与 $X$ 配对总共 $\ll N^{9/10}L^{O(1)}$。

余下两列都在单位群且都已正交去主。单位群反射先在非单位补零再反射并限制回单位，范数不超过 1。两次正交如[前轮 §2](C0019-JACOBI.md)，恰得未施加导子条件的双和。每个非主系数 $|A_\chi|,|B_\psi|$ 均至多 $\sqrt N L^{O(1)}$。一侧导子不超过 $m/Y$ 的坐标数至多
$\sum_{f\mid m,\ f\le m/Y}\varphi(f)\le m\tau(m)/Y$。
因此去掉两侧这些坐标的总成本

$$
\ll N L^{O(1)}\sqrt{\tau(m)/Y}.
$$

用 $\tau(ad)\le\tau(a)\tau(d)$ 及平均约数界即可。

### 7.2　比值特征的导子需要另一种估计

这里给出一个不依赖 H 的有限算子界。若 $h\mid m$，在矩阵 $K_m(\chi,\psi;N)$ 中只留 $f_{\psi/\chi}\mid h$ 的位置，所得矩阵恰是

$$
\frac1{|U_h|}\sum_{u\in U_h} K_m(\chi,\psi;uN),
 \qquad U_h=\{u\in(\mathbb Z/m)^\times:u\equiv1\bmod h\}.            \tag{19}
$$

因为将 $v$ 换成 $uv$，矩阵元多出 $(\psi/\chi)(u)$。子群上的平均恰识别能否降到模 $h$。这一步适用于任意 $N$，不假定它是单位。

在全体加法类上，(19) 是多次反射的平均。加法频率 $k$ 被送到 $-k$，乘子模为

$$
\left|\frac{\varphi(h)}{\varphi(m)}
               \sum_{u\in U_h}\mathrm e(k u N/m)\right|
       \le \frac{\varphi(h)}{\varphi(m)}\tau(m)(kN,m).               \tag{20}
$$

用 $\mathbf1_{(u,m)=1}=\sum_{s\mid(u,m)}\mu(s)$ 展开。$s$ 与 $h$ 互素时 $u\equiv1\bmod h,\ u\equiv0\bmod s$ 是模 $hs$ 的一个类，否则无解。这个类的和不为零须 $m/(hs)\mid kN$，此时模为 $m/(hs)\le(kN,m)$。这是保留 $(N,m)$ 的原因。

若输入只用 $f_\psi>m/Y$，则延零后的加法 Fourier 支撑只含 $(k,m)<Y$ 的 $k$。确实，单位 $u\equiv1\bmod m/(k,m)$ 保持加法相位不变，所以任一非零系数要求 $\psi$ 通过该较小模数。由 (20) 及 Parseval，(19) 从这个输入子空间出发的算子范数至多

$$
\frac{h}{m}\,L^{O(1)}\tau(m)Y(N,m).
$$

输出再限制到单位类或再作正交投影均不增大此界。由 Möbius 反演，只留比值导子**恰等于** $e$ 可写成对 $h\mid e$ 的 (19) 以 $\mu(e/h)$ 加权。再对 $e\mid m,\ e\le m/((N,m)Z)$ 求和，得到范数上界

$$
L^{O(1)}\tau(m)^3Y/Z.
$$

两侧系数的归一化二范数均为 $O(\sqrt N L^{O(1)})$。对 $d$ 用 $\sum_{d\le 2R}\tau(d)^3\ll R L^7$（逐素数比较 $\tau^3\le\tau_8$），便得 (18)。这套界没有逐个估计剩余 Jacobi 项的绝对值。

### 7.3　最接近平方根的直接推论

取 $a=1,\ R=\sqrt N L^C$，令 $\ell=\log L$。在 (18) 中还可完全略去 $(N,d)>\exp(C_1\ell^2)$ 的模数，$C_1$ 足够大。取 $\sigma=1/\ell$，展开最大公因数的幂得

$$
\frac1R\sum_{R<d<2R}(N,d)^\sigma
 \le 2\prod_{p\mid N}\left(1+\sum_{i\ge1}
                  \frac{p^{i\sigma}-p^{(i-1)\sigma}}{p^i}\right)\ll1.
$$

末步把 $p\mid N$ 依 $p\le L^2$ 分组，同[低零点篇 §4](C0019-ZERO-TRIPLES.md)。故该尾部比例 $\ll L^{-C_1}$。这里可以先用 (18) 回到未按比值截断的双和，再用收缩和两列二范数得到 $O(N L^{O(1)})$，非单位及主项的**总**误差已处理。由此，(2) 可写成

$$
\frac1R\sum_{\substack{R<d<2R\\(d,N)\le\exp(C_1\ell^2)}}
        w(d/R)\mathcal H_d(N)
       = C_2-M_B\mathfrak S(N)+O_A(NL^{-A}).                         \tag{21}
$$

三个导子都在 $[\,\sqrt N\exp(-O_A(\ell^2)),\,2\sqrt N L^C\,]$。比值一侧不能在未限定最大公因数前宣称这个统一下界。

式 (21) 将信号定位在平方根附近的三种导子上，允许 $d$ 合成，且不依赖不同模数的统计独立性。它没有说明剩余三种高导子之间的相关一定小。

**交叉核对。** 本地程序分开检查非零差换元、端点取样、合数模单位群投影。有限 Lean 引理证明中心化、单位缩放与子群选择，并给出加法支撑的必要条件。[另一份 δ 展开](C0019-DELTA.md)改变了大分母权，只在既约分子取样。它的无条件版本保留额外的低分母异常项，不能替代本文 (2) 中的 H。
