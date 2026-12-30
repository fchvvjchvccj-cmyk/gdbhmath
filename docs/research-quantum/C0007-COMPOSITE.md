# C0007　从素数矩阵手稿中能用到什么

整理　**Le Cao**　·　[首页](../../README.md) · [总索引](../README.md) · [素数分拆、量子方法与筛法](../contents/research-quantum.md)

2026-12-17 · [猜想档案](../conjectures/C0007.md) · [猜想索引](../conjectures/README.md) · [已有的三因子归约](C0007-LITERATURE.md)

**有用。** 最值得保留的是第 18 篇在素数位置精确消去权重的做法。结合第 11、12、15 篇的有限公式和项目已有的反射估计，可以把 C0007 每个可用格子的配对权重写成显式主项加上**两端均为合数**的带符号反射和。主项系数大于 3，原来的封顶系数是 $23/12$。只有向下偏离超过两者之差的部分会影响封顶损失。合数反射和的逐偶数估计仍未解决。

## 1. 取材与审查范围

下表列出经代数复核、对本题有具体用途的部分。第 2 至 5 节是本项目的纸面推导，未在 Lean 中验证。

| 保留位置 | 核对结果与用途 |
| --- | --- |
| 第 11 篇 §2.1 式 (2)、§2.2 式 (4)，第 12 篇 §1.2 | 既约频率在完整周期上正交。对短格要先展开约数并支付取整误差。下文还去掉与步长 70 不互素的分母。 |

| 第 18 篇 §8 式 (28)–(29) | 保留符号的原目标与平方和充分条件要分开。展开平方可以定位未处理的四个位置。 |
| 第 4、6 篇的保同余平移，第 18 篇 §9 的对照思路 | 检查某种观测会不会漏掉真实位置的配对关系。第 5 节给出适配本题的确定性例子。 |

第 17 篇式 (3) 和第 18 篇式 (1) 统计 $q-p=h$，主要移位长为对数级。C0007 固定 $p+q=M$，每格先求和再取负部。改写成差时 $h=M-2p$ 随 $p$ 变化。即使把第 18 篇的短移位目标完全解决，也缺少从该平均量恢复各格配对的论证。第 18 篇自己把式 (28) 列为待证。包中 `CompositeTransfer.lean` 的 `center`、`mixed_main`、`fiber_mean` 只处理有限代数。

按 18 篇的研究对象筛选后，未采用矩阵秩的有限数据、零点统计的数值界、依赖整条色散论证的结论或包内实验作为证明输入。没有运行包内脚本、重新编译 Lean 或对全部手稿作逐行认证。

## 2. 在真素数处精确相消

沿用 [C0007 式 (5)–(7)](../conjectures/C0007.md)。$M$ 是充分大的偶数，$L=\log M$，$I_M=[M/4,3M/4]\cap\mathbb Z$，$N=|I_M|$。从左端按 $H=\lfloor\sqrt M\rfloor$ 分块，末块保留，再按模 35 分格。只考虑非空可用格 $B$，即余类 $a$ 满足 $(a(M-a),35)=1$。记

$$
\vartheta(n)=\mathbf1_{n\ \mathrm{prime}}\log n,\qquad
 G_B=\sum_{n\in B}\vartheta(n)\vartheta(M-n),\qquad B^\circ=\{n\in B:2\nmid n\}.
$$

$B^\circ$ 是模 70 的单个等差段，$|B^\circ|=|B|/2+O(1)$。反射后仍是模 70 的互素类。偶位置不含中段真素数。

固定 $0<\beta<1/6$，取 $U=\lfloor M^{\beta/2}\rfloor$，$V=\lfloor M^\beta\rfloor$。定义

$$
c_q(n)=\sum_{b\bmod q,\ (b,q)=1}e^{2\pi i bn/q},\qquad
 W_q(n)=\frac{\mu(q)c_q(n)}{\varphi(q)},\qquad c_1(n)=1.
$$

令 $\mathcal Q_0,\mathcal Q_1$ 分别取 $[1,U]$、$(U,V]$ 内与 70 互素的整数，写

$$
B_i(n)=\sum_{q\in\mathcal Q_i}W_q(n),\qquad
 A_i=\sum_{q\in\mathcal Q_i}\frac{\mu^2(q)}{\varphi(q)},\qquad
 c=\frac{70}{\varphi(70)}=\frac{70}{24}.
$$

这里 $B_i(n)$ 是函数，用下标与格子 $B$ 区分。选取

$$
\lambda(n)=\frac{(\log n)/c-A_0}{A_1},\qquad
 P(n)=c\,\mathbf1_{(n,70)=1}\big(B_0(n)+\lambda(n)B_1(n)\big),\qquad
 R(n)=P(n)-\vartheta(n).
 \tag{19}
$$

对 $p\in I_M$ 为素数，有 $p>V$ 且 $c_q(p)=\mu(q)$，故 $P(p)=\log p$。所以 **$R$ 等于 $P$ 限制在与 70 互素的合数上**，可含半素数和素数幂。没有套用第 18 篇的三因子支撑条件。

系数有界。由 $d/\varphi(d)=\sum_{j\mid d}\mu^2(j)/\varphi(j)$，除以 $d$ 求和并用 $\prod_p(1+1/(p(p-1)))<\infty$，得 $\sum_{d\le V}1/\varphi(d)\ll L$。反过来，在 $(x,2x]$ 中与 70 互素的数有 $24x/70+O(1)$ 个。其中被某个素数平方整除的至多 $x\sum_{k\ge1}(2k+1)^{-2}+O(\sqrt x)$ 个，因为只须考虑不超过 $\sqrt{2x}$ 的奇素数。又有

$\sum_{k\ge1}(2k+1)^{-2}\le\sum_{k\ge1}1/(4k(k+1))=1/4<24/70$。
在 $(U,V]$ 中取互不相交的完整倍长段。每段有 $\gg x$ 个合格的平方自由数，各贡献至少 $1/(2x)$，段数为 $\gg_\beta L$，故 $A_1\gg_\beta L$。因此 $\lambda(n)=O_\beta(1)$，它在任一块及其反射段上的振幅均为 $O_\beta(H/(ML))$。

## 3. 对每个目标偶数，先在格内计算混合项

令

$$
s_q(M)=\frac{\mu^2(q)c_q(M)}{\varphi(q)^2},\qquad
 S_{35}(M)=\frac{c^2}{2}\sum_{(q,70)=1}s_q(M),\qquad
 T_B=\sum_{n\in B}R(n)R(M-n).
$$

对任意固定 $D>0$，算术端有以下纸面归约

$$
\boxed{G_B=S_{35}(M)|B|+T_B+e_B,\qquad
 \sum_{B\ \mathrm{可用}}|e_B|\ll_{\beta,D} M L^{-D}.}
 \tag{20}
$$

误差在取绝对值后才跨格相加，因而允许事后选择任意格子并。推导不需要 RH。以下把[项目全区间参考波公式](../research-diffraction/ARITHMETIC-BISPECTRUM.md)的证明改到短格，并允许两个方向分别冻结系数。

### 3.1 约数展开及分母尾部

在每个完整块及其反射段上分别将 $\lambda$ 冻结于段首。忽略常数 $c$ 和已经满足的互素条件后，任一侧函数形如 $W=\sum_q t_q W_q$，其中 $q\in\mathcal Q_0$ 时 $t_q=1$，$q\in\mathcal Q_1$ 时 $t_q=O_\beta(1)$，其余为零。系数可逐块、逐方向选取。由 $c_q(n)=\sum_{d\mid(q,n)}d\mu(q/d)$，

$$
W(n)=\sum_{d\le V,\ d\mid n}a_d,\qquad
 a_d=\frac{\mu(d)d}{\varphi(d)}
 \sum_{\substack{j\le V/d\\(j,d)=1}}\frac{\mu^2(j)t_{dj}}{\varphi(j)},
 \qquad |a_d|\ll_\beta L^2 .
 \tag{21}
$$

仅 $(d,70)=1$ 有贡献。末界由第 2 节的调和和以及 $d/\varphi(d)\ll L$ 得到。因约数个数为 $M^{o(1)}$，冻结前后的函数均为 $M^{o(1)}$。这个约数界可由任意固定 $\epsilon>0$ 下对大素数用 $k+1\le p^{\epsilon k}$、对有限个小素数另乘常数得到。冻结对各乘积的总影响为 $O(HM^{o(1)})$，末块全部实际项也至多这个量。

任意 $\epsilon>0$ 下，

$$
\sum_{q>U}|s_q(M)|
 \le U^{-1/2}
 \prod_{p\mid M}(1+\sqrt p/(p-1))
 \prod_{p\nmid M}(1+\sqrt p/(p-1)^2)
 \ll_\epsilon U^{-1/2}M^\epsilon .
 \tag{22}
$$

第二积绝对收敛，第一积在充分大的素数处逐项不超过 $p^\epsilon$。所以主项中的高段即使乘有界系数，取 $\epsilon<\beta/4$ 后仍可吸收入 (20)。同理全级数为 $M^{o(1)}$，末块主项也可略去。

### 3.2 一侧为素数时

使用 Koukoulopoulos [《Primes in short arithmetic progressions》定理 1.2](https://arxiv.org/pdf/1405.6592#page=3)。$E(y,H;m)$ 表示 $(y,y+H]$ 中模 $m$ 互素余类的素数对数和与 $H/\varphi(m)$ 的最大绝对差。对 $Q=70V$、$x\asymp M$，$\log H/\log x=1/2+o(1)$。取 $\varepsilon=\min(1/12,1/6-\beta)>0$，原文分段指数至多 $1/6$，且 $Q^2\le H/x^{1/6+\varepsilon}$ 对充分大的 $M$ 成立。用三个倍长区间覆盖 $[M/8,M]$，可得任意固定 $K\ge1$ 下

$$
\int_{M/8}^{M}\sum_{m\le Q}E(y,H;m)\,dy\ll_{\beta,K}HM/L^K.
$$

与[分段归约式 (11)](C0007-ATG.md)相同，设完整块写成 $(s,s+H]$，$\Delta=H/L^{D+7}$。用 $y\in[s,s+\Delta]$ 代替 $s$，单个余类的端点代价至多 $O((\Delta/m+1)L)$。这些小段互不相交，反射后的完整块另作同样处理。取 $K=2D+12$，计入 (21) 的系数上界和固定个数的余类，将任一方向在所有完整格上的绝对误差之和记为 $\mathcal E$，则

$$
\mathcal E\ll_{\beta,D} L^2\left(\frac{HM}{\Delta L^K}
 +\frac M H(\Delta L^2+VL)\right)
 \ll_{\beta,D} M/L^D .
$$

具体地，在 $\sum_{n\in B^\circ}\vartheta(n)P(M-n)$ 中，$d\mid M-n$ 与格子条件合成模 $70d$ 的一个余类。若 $(d,M)>1$，则素数 $n$ 必为 $d$ 的因子，与 $n>V$ 矛盾。否则该类互素，主项为 $H/(24\varphi(d))$。按原分母 $q$ 合并时，对平方自由 $q$ 有

$$
\frac{\mu(q)}{\varphi(q)}
 \sum_{\substack{d\mid q\\(d,M)=1}}\frac{d\mu(q/d)}{\varphi(d)}
 =s_q(M).
$$

逐素数核对，$p\mid M$ 给 $1/(p-1)$，$p\nmid M$ 给 $-1/(p-1)^2$。所以主项为 $c(H/24)\sum_q t_qs_q(M)$。用 (22) 及 $cH/24=c^2H/70$，换成 $S_{35}(M)|B|$，每格另有 $O(M^{o(1)})$ 的取整代价。另一侧换元 $m=M-n$ 后同证。反射段无需恰好落在原分块内。

### 3.3 两侧都是辅助函数时

展开两侧的 (21)。在 $B^\circ$ 中，$d\mid n$ 与 $e\mid M-n$ 相容当且仅当 $(d,e)\mid M$。相容时有 $|B^\circ|/\mathrm{lcm}(d,e)+O(1)$ 个位置。每格取整误差 $O_\beta(V^2L^4)$，全部合计 $O_\beta(\sqrt M V^2L^4)$，在本范围足够小。

主密度逐对分母在完整周期上计算。步长 70 与分母互素，展开 $W_q(n)W_r(M-n)$ 后，两频率相同才有贡献，故 $q=r$，平均为 $s_q(M)$。若两端冻结系数为 $t_q,t'_q$，得到主项 $c^2|B^\circ|\sum_q t_qt'_q s_q(M)$。用 (22) 和 $|B^\circ|=|B|/2+O(1)$ 再次得到 $S_{35}(M)|B|$。最后

$$
G_B=T_B+\sum_{n\in B}\left(
 \vartheta(n)P(M-n)+P(n)\vartheta(M-n)-P(n)P(M-n)\right).
$$

三个主项按 $1+1-1$ 合并，即得 (20)。这是对每个 $M$ 的格子误差总界，没有对目标偶数平均。

## 4. 真正需要压住的负部

$M$ 为偶数，因子 2、5、7 已在步长 70 中处理。由 (22) 的绝对收敛，

$$
S_{35}(M)=\frac{c^2}{2}
 \prod_{\substack{p\nmid70\\p\mid M}}\left(1+\frac1{p-1}\right)
 \prod_{\substack{p\nmid70\\p\nmid M}}\left(1-\frac1{(p-1)^2}\right)
 \ \ge\ \frac{c^2}{2}\cdot\frac34\cdot\frac{17}{18}
 =\frac{20825}{6912}>3 .
$$

这里 $p=3$ 至少贡献 $3/4$，其余 $p\ge11$ 的总扣减至多
$\sum_{j\ge5}1/(4j^2)\le\frac14\sum_{j\ge5}(1/(j-1/2)-1/(j+1/2))=1/18$。

写 $[z]_+=\max(z,0)$，$u=(3+\mathbf1_{5\mid M})(5+\mathbf1_{7\mid M})$，$\tau=23/12$。用原档案式 (5) 和取正部的 1-Lipschitz 性，

$$
\boxed{D_\Lambda(M)=\frac{11(48-2u)}{840}+
 \frac1N\sum_{B\ \mathrm{可用}}
 [-T_B-(S_{35}(M)-\tau)|B|]_++o(1).}
 \tag{23}
$$

$S_{35}(M)>3$ 只约束主项，不能当作 $G_B/|B|$ 的下界。若 $T_B\ge-13|B|/12$，该格在 (23) 的正部为零。对其余格也只计算越过实际门槛的部分。第一项至多为 $33/140$。在原档案的 RH 前提下，可由其式 (4) 转回 $D_\gamma$。

**怎样使用第 18 篇的平方和方法。** 对 $a>0$ 有 $[x-a]_+\le[x]_+^2/(4a)$，正部非零时等价于 $(x-2a)^2\ge0$。从而

$$
D_\Lambda(M)\le\frac{33}{140}+\frac3{13}V_-(M)+o(1),\qquad
 V_-(M)=\frac1N\sum_{B\ \mathrm{可用}}\frac{[-T_B]_+^2}{|B|}.
 \tag{24}
$$

作为充分条件，$\limsup V_-\le481/420$ 即可给出原题的 $1/2$。这只说明所需精度，**没有证明这一上界**。若用全平方 $T_B^2$，还会计入大的正相关。

在 $T_B<0$ 的格子上展开平方，四个位置为 $n,M-n,n+h,M-n-h$，其中 $35\mid h$。对任意固定 $0<\delta<1/2$，$|h|\le M^{1/2-\delta}$ 的总贡献取绝对值后仍为 $O(M^{-\delta+o(1)})$。因为每格有至多 $|B|(2M^{1/2-\delta}+1)$ 对，四个因子均为 $M^{o(1)}$，格数为 $O(\sqrt M)$，再除以 $|B|$ 和 $N$ 即得。末块很短也成立。这解释了原包平均素数间距尺度的估计在这里能触及多少。难点在更长的移位和固定和值的联合约束。

## 5. 全部间距相同，固定和配对完全不同

以下是确定性替代表，不涉及真实素数的分布。取整数 $r\ge1$，周期 $J=70(2r+1)$，$H=2^rJ$，$M=H^2$。此时中段左右端点、每个完整块的起点都是 $J$ 的倍数，末块只有右端点。在 $I_M$ 内取

$$
f_0(n)=\frac J{24}\,\mathbf1_{(n,70)=1}
 \mathbf1_{\{70r<n\bmod J<70(r+1)\}},
 \qquad f_1(n)=f_0(n-70),
$$

两表在区间外都补零。非零点右移 70 后仍在同一周期、同一块、同一模 35 余类中。于是各格非零点数和权重保持，甚至对每个整数 $h$ 都有

$$
\sum_{n\in B} f_0(n)f_0(n+h)=\sum_{n\in B}f_1(n)f_1(n+h).
$$

证明只需将非零的首个位置平移 70，第二个位置也同步平移。全表傅里叶变换仅多出一个单位模相位。

反射 $n\mapsto M-n$ 把中间的开区间 $(70r,70(r+1))$ 按模 $J$ 映回自身，把右移后的区段映到左侧，避开右移后的全部支撑。因此 $f_0$ 的非零点全部配对，$f_1$ 的非零点全部失配。每个完整块内的互素格每周期恰有一个非零点，均值为 $b=35/24$，反射端均值相同。将原式 (2) 中的 $X_M$ 换为 $f_i-1$，记结果为 $D[f_i]$。互素格的中心化乘积均值分别为

$$
bJ/24-2b+1>0,\qquad 1-2b=-23/12.
$$

非互素格和末端点的乘积都是 1，因此 $D[f_0]=0$，$D[f_1]=46/35+o(1)$。这说明即使已知逐格的单边人数和全部差值相关，仍须使用额外的算术信息或相位才能控制指定和值。例子没有推翻任何真素数命题或零点定理。
