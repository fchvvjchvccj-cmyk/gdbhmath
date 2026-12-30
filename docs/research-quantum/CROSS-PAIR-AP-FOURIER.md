# 第五轮 · 反射端两种颜色在素模数等差数列上的傅里叶差

整理　**Le Cao**　·　[首页](../../README.md) · [总索引](../README.md) · [素数分拆、量子方法与筛法](../contents/research-quantum.md)

2026-12-16 · [入口](CROSS-PAIRS.md) · [矩阵转移](CROSS-PAIR-MARGIN-MIXING.md) · [整数配平](CROSS-PAIR-THREE-MARGINS.md)

以下为无条件纸面推导，待独立核查。这里的素模数是窄盒中较短的一个单底数。频率可随模数、剩余类、区间任意选择。仅靠把等差数列上的扭转拆成普通加性扭转，会损失模数大小。第 3–4 节处理二型和中接近分母为该素数倍数的频率。

## 1. 结论

$\ell=\log X,\ e(t)=\exp(2\pi i t)$。固定 $.26<\gamma<1/3$，$y\asymp X^\gamma$，记 $C_y(n)$ 为平方自由、最小素因子至少 $y$ 的**合数**指示。对 $n\in[.29X,.81X]$ 写

$$
r_y(n)=R_c(\log y/\log n),\qquad
 f_y(n)=\min(1,r_y(n))\mathbf1_{\mathbb P}(n)
       -\min(1,1/r_y(n))C_y(n),
$$

区间外置零。$R_c=c_2+c_3$ 见[临界库存](CROSS-PAIR-DEFICIT.md)。两权有界且变差有界，$r_y$ 远离零。对任意 $N,B>0$ 和 $P\asymp X^t,\ .24\le t\le.26$，在 $[P,2P]$ 的素数中除 $O_{N,B,\gamma}(P/\ell^B)$ 个外，有

$$
\boxed{\quad
 \max_{1\le r<p}\ \sup_{J,\theta}
 \left|\sum_{n\equiv r\bmod p,\ n\in J} f_y(n)
           e\big(\theta(n-r)/p\big)\right|
 \ll_{N,B,\gamma} \frac{X}{p\ell^N} .\quad} \tag{1}
$$

$J$ 为任意区间，$\theta$ 实。可同时处理任意预定的固定对数幂个 $y$，提高 $B$ 即可。下面每次需要更高固定对数精度，均先指定目标精度，再选辅助指数。$Y=X/p$。

## 2. 频率接近小分母时必须把两色合并

任取固定 $D_0$。若

$$
1\le j\le\ell^{D_0},\qquad |\theta-s/j|\le \ell^{D_0}/Y ,
$$

按 $(n-r)/p\bmod j$ 拆分，用分部求和。只需在 $n\bmod pj$ 上对每个单位类和区间得到任意固定对数精度的密度

$$
\frac{dt}{\varphi(pj)\log t},\qquad
 \frac{r_y(t)\,dt}{\varphi(pj)\log t}.
$$

非单位类无贡献。两者在 $f_y$ 中恰好相消。第一式由[素数的 Bombieri–Vinogradov 定理](https://personal.science.psu.edu/rcv4/Bombieri.pdf)和 Markov，不同 $pj$ 至多付对数幂重数。可用端点最大值。

第二式只需二、三素数乘积。先按有标号元组除以阶乘，放回重底的全局代价 $O(X/y)$ 是 $o(Y/\ell^A)$，任何固定 $A$ 都可。把变量切为相对宽 $\ell^{-E}$ 的区间，固定 $E$ 足够大。乘积端点误带按整数个数在模 $p$ 下支付 $O(Y/\ell^E+1)$，重数有界。每盒把坐标分成两非空组 $m,n$，尺度 $U,V$ 满足 $UV\asymp X,\ U,V\gg X^\gamma$。先逐坐标固定模 $j$ 的单位剩余类。模 $p$ 的主特征项按 [Siegel–Walfisz](https://tigerweb.towson.edu/akumchev/distributionofprimesnotes.pdf#page=10) 积分，因各素因子大于 $p$，均为单位，单位群乘积均匀。乘积雅可比给 $r_y(t)/\log t$。其余项由[乘法大筛](https://terrytao.wordpress.com/2015/01/10/254a-notes-3-the-large-sieve-and-the-bombieri-vinogradov-theorem/)及 Cauchy，对素数 $p\asymp P$ 求和并对单位类取最大值，至多

$$
\ll P^{-1}\sqrt{(U+P^2)(V+P^2)UV}\,\ell^{O(1)}
 \ll (X/P+X/\sqrt U+X/\sqrt V+P\sqrt X)\ell^{O(1)}.
$$

非主特征在素模数上都是本原的。所有盒子和模 $j$ 条件只损固定对数幂，所以坏素数可满足 (1) 的预算。

## 3. 远离小分母的两型和

先固定需要的任意对数节省。对合数仍用前述乘积盒，每个系数有界。对素数先用 $\Lambda$ 再分部求和，幂次损失 $O(\sqrt X\ell)$。令 $U_0=V_0=X^{.30}$，按卷积恒等式

$$
\Lambda=\mu_{\le U_0}*\log+\Lambda_{\le V_0}
   -\mu_{\le U_0}*1*\Lambda_{\le V_0}
   +(\mu_{>U_0}*1)*\Lambda_{>V_0}
$$

分解。中间单项支撑为空。前、第三项是一型，$m\le X^{.60}$，系数至多 $\ell$。末项是二型，两边均 $\gg X^{.30}$，一边系数至多 $\tau(m)$，另一边至多 $O(\ell)$。可对两个变量同时作相对宽 $\ell^{-E}$ 的分格。误带固定有除数权的一侧求和，另一侧每个剩余类有 $O(\ell^{-E}V/p+1)$ 项，$\sum_{m\asymp U}\tau(m)\ll U\ell$，故误带为 $O(Y\ell^{2-E})$ 加幂次小量。无需对不规则形状的二型和使用相位正交。

**一型。** 固定单位 $m$，另一变量被限在模 $p$ 的一个剩余类，公差为 $p$，相位步长为 $\theta m$。对 $m\asymp U$ 要估

$$
\sum_{m\asymp U}\min(Y/U,1/\|\theta m\|),
$$

省略固定的对数因子及绝对常数，$\|\cdot\|$ 是到最近整数的距离。取 Dirichlet 逼近 $s/j$，$j\le Y/\ell^D$、$|\theta-s/j|\le\ell^D/(jY)$，既约。若 $j<\ell^D$，归第 2 节。否则分成长度至多 $j/2$ 的块，块内间距至少 $1/(2j)$。若 $2U<j/2$ 可与零点一同用间距，得到 $O(j\log(2j))$。其余得到 $O(Y/j+(U+j)\log(2j))$。$U\le X^{.60}$，故取 $D$ 足够大即可。

**二型。** 记矩形为 $m\asymp U,n\asymp V$，$m$ 端放可能的除数权。先用 Cauchy 去 $m$ 端权，再展开 $n,n'$。必有 $n'-n=ph$，$m$ 在一个模 $p$ 的类。相位对 $m$ 的步长是 $p\theta h$。由于 $\sum|\alpha_m|^2\ll U\ell^3$，二型和的平方至多

$$
\ll UV\ell^{O(1)}
    \sum_{|h|\ll V/p}\min(U/p,1/\|p\theta h\|).
$$

对 $p\theta$ 用分母上限 $UV/(p^2\ell^D)$ 的 Dirichlet 逼近。若分母 $j\ge\ell^D$，同一间距界给内和

$$
\ll UV/(p^2j)+U/p+(V/p+j)\ell.
$$

因为 $U/p,V/p$ 都有固定幂余量，$D$ 可取到使每个盒子都获得所需节省。剩下的频率满足

$$
\theta=s/(pj)+O(\ell^D/Y),\qquad j\le\ell^D.
$$

若 $p\mid s$，归第 2 节。否则出现下一节的平方模数。参数次序是先选初次格宽 $E$，再选 $D$ 抵消初次格数，取 $D_0$ 足够覆盖这些小分母。下一节的再分格只对已进入平方模数分支的项进行。

## 4. 不同素模数的共振不能集中在同一长列

这一步对任意固定的二型系数成立。对余相位 $O(\ell^D/Y)$ 再细分两边至相对宽 $\ell^{-E'}$，$E'$ 足够大，常值替换的损失 $\ll Y\ell^{D+O(1)-E'}$。依据是先固定可能有除数权的变量，对另一变量按等差数列计数。初次分格与再细分均在固定 $X,y$ 后预先选公共网格，与 $p,r,\theta$ 无关。任意区间只决定保留哪些整盒，碰边误带已另付。模 $j$ 的类也只从全部 $j\le\ell^D$ 及其剩余类的公共清单选取。故可先固定一份长列再比较不同素模数，最后对公共清单取并。现在只剩

$$
e\big(s(mn-r)/(p^2j)\big).
$$

固定两个坐标的模 $j$ 剩余类，CRT 后除常数外为 $e(kmn/p^2)$，$k\not\equiv0\bmod p$。将**较长**坐标记为 $m$，尺度 $U\gg\sqrt X$，另一坐标尺度 $V$。若短侧有除数权，先去掉 $|\beta_n|>\ell^{C}$ 的部分，只损 $O(Y\ell^{O(1)-C})$，因为这时长侧有界至多 $O(\ell)$，短侧二次矩 $\ll V\ell^3$。余下短侧总用上界 $\ell^C$。

对 $m\equiv u\ne0\bmod p$ 取 $1\le u<p$。$n\equiv r\bar u\bmod p$，故长侧相位除去与 $m$ 无关的常数为

$$
E_{p,l}(m)=e\left(\frac{l\,\bar u}{p}\frac{m-u}{p}\right),\qquad
 l\equiv kr\not\equiv0\bmod p .
$$

非单位上置零。对短侧取绝对值，二型和至多

$$
\ll \ell^C(V/p)\sum_{u=1}^{p-1}
       \left|\sum_{m\equiv u\bmod p}\alpha_m E_{p,l}(m)\right| .
$$

长列 $\alpha_m$ 已含区间与模 $j$ 选择，独立于 $p,r,l$，支撑在同一段 $[U,2U]$，$\sum|\alpha_m|^2\ll U\ell^3$。绝对值和可写成与一列 $g_p(m)=w_p(u)E_{p,l}(m)$ 的配对，$|w_p(u)|=1$。下面证明对不同素数 $p,p'\asymp P$ 和完全任意的相位选择，

$$
\left|\sum_{U\le m\le2U}g_p(m)\overline{g_{p'}(m)}\right|
       \ll U X^{-c} \quad(c>0). \tag{2}
$$

令 $H=\lfloor X^{.01}\rfloor$。对区间上绝对值不超过 1 的列，平均 $H$ 个平移 $p,2p,\ldots,Hp$ 再用 Cauchy，归一化和的平方至多常数乘

$$
H^{-1}+H p/U+
 \max_{1\le h<H}\frac1U
 \left|\sum_m F(m+hp)\overline{F(m)}\right| ,
$$

可延零并取公共交区间。再对相关和作同样的 $p'$ 平移。第一次差分使 $w_p$ 消失，第二次使 $w_{p'}$ 消失。因为
$E_{p,l}(m+hp)\overline{E_{p,l}(m)}=e(lh\bar m/p)$
在单位上成立，二次差分在模 $p$ 上的部分为

$$
e\!\left(\frac{lh}{p}\left(\overline{m+h'p'}-\bar m\right)\right)
$$

并在两极点置零。模 $p'$ 上为互换两组参数后的共轭。$0<h,h'<H$，两极点互异，系数不为零。加任一线性频率后仍有简单极点，不能为 $g^p-g+$常数。因此[有理函数加性 Weil 界，Cochrane–Pinner 第 1 节](https://www.math.ksu.edu/~cochrane/research/stepmix.pdf#page=2)给每个完整 Fourier 和 $O(\sqrt p)$ 和 $O(\sqrt{p'})$。CRT 加区间 Fourier 反演使二次差分和

$$
\ll U/\sqrt{pp'}+\sqrt{pp'}\log(pp').
$$

$U\gg\sqrt X$ 且 $P\ll X^{.26}$，两次平移误差也有固定幂节省，证得 (2)。

若有 $R$ 个不同素数各自某个 $l$ 使绝对值和超过 $U/\ell^A$，逐个选择 $w_p$ 使配对为正，对列和用 Cauchy 及 (2)，

$$
R^2 U^2/\ell^{2A}\ll U\ell^3\, U(R+R^2 X^{-c}).
$$

故 $R\ll\ell^{2A+3}$。按需先确定短侧截断，再选 $A$，对所有细格、模 $j$ 的类和变量角色求并仍只有对数幂个例外。此处不对 $l,r$ 求并，因 (2) 对每个素数的一次最坏选择已一致。与第 2、3 节合并，得到 (1)。这一步没有要求固定一个随模数不变的频率，也没有调用对素数对的猜想。
