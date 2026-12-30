# 五次方根筛与奇偶性 · 基础模型与历版推导

整理　**Le Cao**　·　[首页](../../README.md) · [总索引](../README.md) · [第四版目录](README.md)

[本卷目录](D.md) · [分册目录](README.md)

下文按版本先后保留各阶段的模型、证明与适用条件，历史进度以当时为准。第四版的增补见本卷目录。

<a id="ch4"></a>

## 四　五次方根筛的奇偶性障碍

**状态。** [C0019](../conjectures/C0019.md) 要求一个正的统一余量适用于每个充分大的偶数。现有结果给出了逐数恒等式、若干有条件的充分判据、例外集估计和有限区间验证。逐偶数结论仍未证明。以下把越过某条检查线与反驳渐近命题区分开。

### 4.1　冻结命题与四层分解

对正偶数 $N$ 取 $I_N=(N/3,2N/3)\cap\mathbb Z$。记 $P^-(m)$ 为 $m>1$ 的最小素因子，$\Omega(m)$ 按重数计素因子。定义

$$
\begin{aligned}
 C(N)&=\{p\in I_N:p\text{ 是素数},\ q=N-p>1,\ P^-(q)^5>N\},\\
 S&=|C(N)|,\quad J=\sum_{p\in C(N)}(-1)^{\Omega(N-p)},\\
 C_j&=\#\{p\in C(N):\Omega(N-p)=j\},\quad
 O=C_1+C_3,\quad E=C_2+C_4 .
 \end{aligned}
$$


各行按 $p$ 计一次，中央点也只计一次。若 $\Omega(q)\ge5$，则 $q>N$，矛盾。故 $S=O+E,\ J=E-O$。要证

$$
\exists\,\eta\in(0,2/5)\ \exists\,N_0\
 \forall N\in2\mathbb Z_{>0},\quad N\ge N_0\ \Longrightarrow\
 O\ge(3/10+\eta/2)S .
$$


这与 $J\le(2/5-\eta)S$ 等价。写成乘积不等式可覆盖 $S=0$。即使得到该式，也须另证 $O>C_3$ 才能推出 $C_1>0$。固定线 $J\le0.39968S$ 对应 $\eta=0.00032$，等价于 $E\le2187S/3125$。

### 4.2　原始整数行上的精确判据

**因子对计数。** 将 $q=\prod_{i=1}^{\Omega(q)}p_i$ 按位置列出。令 $h_q(t)=\mathbf1_{t^2<q}+\frac12\mathbf1_{t^2=q}$，$r(q)=\sum_i h_q(p_i)$，$Z(q)=\sum_{i<j}h_q(p_ip_j)$，$K(q)=\binom{r(q)}2$。令 $W$ 为三因子行中最大素因子大于 $\sqrt q$ 的行数。此时

$$
\sum_{p\in C(N)}(r+Z-K)(N-p)=E+2W.
$$


证明只需列出五种可能。一因子行为 $(r,Z,K)=(0,0,0)$，二因子行为 $(1,0,0)$，三因子行依最大素因子是否小于平方根分别为 $(3,0,3)$ 或 $(2,1,1)$，四因子行为 $(4,3,6)$。三因子的最大素因子不可能等于另两枚的积。重复位置仍参与配对，四因子的互补两对合计一票。于是左端不超过 $0.6995S$ 足以推出 $J\le0.399S$，反向一般须保留 $2W$。详见 [D25 第 8 节](../research-quantum/C0019-CONTRAST.md)。

**保留率。** 在包含真素数行的预筛表内记正负行数 $A_+,A_-$，最终正负行数 $E,O$。设 $A_++A_->0$，$0<d\le1$。若

$$
A_+-A_-\le-d(A_++A_-),\qquad EA_-\le k\,OA_+,\qquad k\ge0,
$$


则 $(1+d)E\le k(1-d)O$，从而

$$
J\le\frac{k(1-d)-(1+d)}{k(1-d)+(1+d)}S.
$$


取 $k=7/3$ 即得 $(2-5d)/(5-2d)<2/5$。预筛负号占优有逐数的筛法依据，但第二个假设本身要求控制真素数的选择偏差。[D29](../research-quantum/C0019-SIGN.md)、[D31](../research-quantum/C0019-AUDIT.md) 说明了反向换算及其限制。

### 4.3　莫比乌斯相关和与合数对的归约

令 $\mu$ 为莫比乌斯函数，$L=\log N$，$D=\sqrt N e^{-\sqrt L}$，$R=\sqrt N e^{\sqrt L}$，定义有序中央行的尺度

$$
U=\frac{2N}{3L^2}
 \prod_{\ell>2,\ \ell\ \mathrm{prime}}\left(1-\frac1{(\ell-1)^2}\right)
 \prod_{\substack{\ell>2,\ \ell\ \mathrm{prime}\\\ell\mid N}}\frac{\ell-1}{\ell-2}.
$$


**平方根以下的充分条件。** 令 $A_d=\sum_{p\in I_N,\ p\ \mathrm{prime},\ d\mid N-p}\mu(N-p)$，这里不预筛补数。以 [D02](../conjectures/C0020.md) 的完整系数定义 $T=\sum_{d<D}(3\xi_d+7b_d)A_d/10$。中央素数对数为 $G$。由 [D19–D22](../research-quantum/C0019-BEFORE.md) 的筛法转移，

$$
4S-10J\ge14G-3(S+J)\ge(2-o(1))U-10T.
$$


因此若全部充分大偶数均满足 $T\le(0.2-\epsilon)U$，其中 $\epsilon>0$ 固定，则结合 $S\ll U$ 得到 C0019。这里 $\epsilon$ 必须独立于 $N$。[C0020](../conjectures/C0020.md) 的逐数界仍开放。

**平方根以上的等价条件。** 令

$$
\mathcal B_N=\sum_{\substack{au+q=N,\ a\ge1,\ u>R\\q\in I_N,\ P^-(q)^5>N}}
 \mu(u)\mu(q)(1-\tfrac25\mu(q))\frac{\log(u/R)}{\log(au)} .
$$


令 $c_1=1$，$j=2,3,4$ 时在 $x_i>1/5,\ \sum_i x_i=1$ 上积分 $dx_1\cdots dx_{j-1}/(j!\prod_i x_i)$ 得 $c_j$。置 $M_0=\sum_jc_j,\ M_1=\sum_j(-1)^jc_j$。由 [D22 第 9 节](../research-quantum/C0019-BALANCE.md) 的纸面推导，

$$
J-\tfrac25 S=-c_*U-\mathcal B_N+o(U),\qquad
 c_*=\tfrac25M_0-M_1\in(1.12781986218467,1.12781986218468).
$$


结合该篇的 $S$ 上下界，C0019 等价于 $\liminf_{N\to\infty,\ 2\mid N}\mathcal B_N/U>-c_*$。严格大于号对应统一正余量。这里未证所需相关和下界。

**合数对。** [D23](../research-quantum/C0019-COMPOSITE.md) 以首次停止的素因子前缀计权，给出非负合数对等价式。[D03](../conjectures/C0021.md) 的 $T_9$ 则只数两端都为合数、均通过九次方根筛的有序中央对，并且只从右端排除通过五次方根筛的三因子数。在 [D24](../research-quantum/C0019-MARKS.md) 指定的带标记筛及列界下，逐数 $T_9\ge14.41U$ 足以取 $\eta=0.0001$，若 $T_9\ge14.73U$ 则可取 $\eta=0.1888$。这些数是所需输入的门槛，尚无此处的逐数证明。两端整除合计相近却改变行权的模型只揭示给定统计的局限。

### 4.4　例外集的大小及其内部结构

记 $\mathcal E_\tau(X)=\{N\in2\mathbb Z_{>0}:N\le X,\ J>\tau S\}$。下表的幂界均指对每个固定的 $\theta$，存在可依赖 $\theta$ 及所列前提的常数 $K_\theta$，使 $\#\mathcal E_\tau(X)\le K_\theta X^\theta$。有些原命题还控制等号及反侧偏差。

| 检查线 $\tau$ | 允许的 $\theta$ | 输入和证明范围 |
| --- | --- | --- |
| $0.36$ | $\theta>1/3$ | [D05](../research-quantum/C0019-LEAN.md) 的项目零点输入及中央素数对分块界。保留显式前提版本与调用外部编译库的版本。 |
| $0.181$ | $\theta>1/5$ | [D08](../research-quantum/C0019-TENSOR.md) 的两端各三列、项目零点条件与所引能量转移，另有下界 $J>-0.198S$。 |
| $0.399$ | $\theta>0.170$ | [D09](../research-quantum/C0019-CHAMBERS.md) 的辅助筛、项目零点条件与解析转移。 |
| $0.392$ | $\theta>0.165$ | [D09](../research-quantum/C0019-CHAMBERS.md) 再使用 Wang 定理 1.3(b)。 |
| $0.39968$ | $\theta>0.164$ | [D26](../research-quantum/C0019-COUPLING.md) 使用项目零点条件、Droll 能量转移及 Wang 定理 1.3(b)，解析步骤为纸面推导。 |

[D06–D07](../research-quantum/C0019-TRANSFER.md) 分列任意固定对数幂节省和四层渐近。[D24](../research-quantum/C0019-MARKS.md)、[F04](../assets/OPENAI-DUAL.md) 保留更低检查线所需的其他指数。比较末两行时，指数降低伴随允许的 $J/S$ 上界升高。任何一个固定正指数的例外上界都允许无穷多个稀疏例外。

在 [D32](../research-quantum/C0019-BRIDGE.md) 指定的狄利克雷零点条件、Droll 的整侧、标记、分解和矩估计以及 Wang 定理 1.3(b) 下，充分大的 $X$ 及 $[X,2X]$ 内长至多 $X^{0.793}$ 的每个区间，越过 $0.39968$ 线的偶数至多 $X^{0.1616}$ 个。可从中选出至多 $\sqrt3 X^{0.0808}$ 个，使其余每个均为所选三个互异元素的 $u+v-w$。这不排除只有一个例外。平移保留相同补数的结果见 [D33](../research-quantum/C0019-ISOLATE.md)。

**单个例外必须有的偏差。** 下列结论对满足 $J>0.39968S$ 的充分大偶数使用。参照主项是对应单列质量的乘积乘 $U$，质量按上述单纯形积分或相应限制区域计算。

- [D34](../research-quantum/C0019-DEFECT.md) 中，$C_1$ 或 $C_3$ 低于自身参照值的 $60.72\%$，或 $C_2$ 高于 $139.28\%$，至少一项成立。若 $C_1\ge0.999U$，则三因子层低于 $49.7\%$ 且二因子层高于 $163.7\%$。
- [D35–D37](../research-quantum/C0019-JOINTLOSS.md) 把容许改权的统计模型和每行计一次的整数表分开。经典三组版的第一组为 $E$。对未通过五次根筛的补数，略去按重数排列的第一枚最小素因子，数其余位置中满足 $d^{35}>N^4,\ d^5\le N,\ P^-(q)^{31}d^8>N^4$ 的素因子 $d$。第二、三组分别为恰命中一次和至少两次。第一组超额、第二组短缺、第三组短缺这三个相对偏差中至少一个大于 $18.078\%$。另用带标记输入并换用该篇相应参数可得 $24.923\%$。
- [D38](../research-quantum/C0019-COMPENSATE.md) 对两端均为合数的行，按该篇第 1 节两个半窗、各列正阈值及交叠去重规则，从有限候选族中选出四个两两不交的集合 $X_0,X_1,Y_0,Y_1$。置 $n_{ij}=\#\{m\in X_i:N-m\in Y_j\}$。至少有一张表满足

$$
n_{01}n_{10}>1.041\,n_{00}n_{11}+0.012\,U^2.
$$


  改用存在性参数的经典 Rosser 筛，可得因子 $1.107$ 及某个正的 $U^2$ 余量。另用带标记上筛可取 $1.169$。三套集合可以不同。该篇第 6 节另有固定两类合数的三个同时偏差。

最后一个条件的逻辑可由矩阵 $\left(\begin{smallmatrix}ac-\xi&af+\xi\\bc+\xi&bf-\xi\end{smallmatrix}\right)$ 看出。非负范围内改变 $\xi$ 不改任何边际，交叉乘积减对角乘积却等于 $(a+b)(c+f)\xi$。还需要控制真实整数配对的联合分布。

### 4.5　有限区间的确切含义

据 [D28](../research-quantum/C0019-EXCEPTIONS.md)、[D30](../research-quantum/C0019-100B.md) 封存的独立复核，在 $2\le N\le53\,535\,679\,438$ 的 $26\,767\,839\,719$ 个正偶数中，违反 $J\le0.39968 S$ 的恰为

$$
\{16,38,44,62,86,148,224,242,352\}.
$$


按上列顺序，它们的素数和表示可取 $3+13,7+31,3+41,3+59,3+83,11+137,13+211,3+239,173+179$。其中 $352$ 的筛后 $J/S=4/10$。在 $354\le N\le53\,535\,679\,438$ 的已核范围，最大比值为 $5/13$，只在 $446$ 取到。十亿以上的连续部分使用严格上界证书。主程序写至 $55\,020\,463\,054$ 的尾段与单独检查的 $10^{11}$ 不扩大独立连续复核范围。

<a id="extra-d"></a>

## 丁　五次方根筛的可辨识性、逐数判据和例外

沿用 [4.1](#ch4) 的 $I_N,S,J,C_j$，置 $U=\mathfrak S(N)N/(3\log^2 N)$，其中 $\mathfrak S$ 按 [D01](../conjectures/C0019.md) 的二元哥德巴赫奇异级数归一化。定义

$$
Y_j(q)=\mathbf1_{\{P^-(q)>N^{1/5},\ \Omega(q)=j\}},\qquad
[F,G]=\frac1U\sum_{q\in I_N}F(q)G(N-q).
$$


记 $P=Y_1$，$Y=Y_2$，$T=Y_3$，$D=Y_4$，$E_0=Y+D$。对充分大的 $N$，$P$ 在中央窗就是素数指示，$C_j/U=[P,Y_j]$。本节称 $J>0.39968S$ 为越线，称 $J-0.39968S\ge-0.002U$ 为接近越线。第二个事件包含第一个。表内因子按重数，配对有序，正中央只算一次。

**一、整除数据确定不了子名单的符号。** [D42](../research-quantum/C0019-FIXED.md) 至 [D44](../research-quantum/C0019-EXACT.md) 区分替换、删除与真实全集。对中央素数集 $\mathcal P$ 的子集 $B$，记 $S_B,J_B$ 为限制到 $B$ 的原表人数和符号和，令 $r_d(B)=\#\{m\in B:d\mid N-m\}$。固定 $0\le\alpha<0.571$ 和任意 $A>0$。按 [D44](../research-quantum/C0019-EXACT.md) 的分布输入及误差约定，除去 $[X,2X]$ 内 $O_A(X/\log^A X)$ 个偶数后，可选两份子名单 $B_\pm$，各占 $\mathcal P$ 的 $1-o(1)$，使

$$
r_d(B_+)=r_d(B_-)\quad(1\le d\le N^\alpha),\qquad
S_{B_+}=S_{B_-}>0,\qquad
J_{B_+}/S_{B_+}>0.99,\quad J_{B_-}/S_{B_-}<-0.99.
$$


隐常数也可依赖固定的指数及精度。$d=1$ 保证总人数相同。等式针对整段，子区间只控制合计误差。若另要求 $B\subseteq\mathcal P$ 且 $|B|=|\mathcal P|$，则 $B=\mathcal P$，此例无法据以推翻真实全集的命题。

**二、从每个中心到稀疏步长。** [D39](../research-quantum/C0019-GAPS.md) 至 [D41](../research-quantum/C0019-PATTERNS.md) 中，固定 $8/33<\beta<1$，$H=\lfloor N^\beta\rfloor$，$C,A>0$。对每个充分大偶数 $N$，$[N-CH,N+CH]$ 内满足 $J_M\ge-0.0017S_M$ 的偶数至多 $O_A(H/\log^A N)$ 个。另固定 $d\ge1$，$Z\asymp H^{1/d}$。若 $Q$ 为 $d$ 次整系数多项式，$|Q(j)|\le CH$ 对 $1\le j\le Z$ 成立，则

$$
\#\{1\le j\le Z:M=N+Q(j)\in2\mathbb Z,\ J_M\ge-0.0017S_M\}
\ll_{A,d,C,\beta} Z/(\log N)^A .
$$


常数允许依赖 $Z$ 的比较常数，对多项式系数一致。第二式计下标，不能从第一式简单删去非多项式位置得到。六张邻表的共同交集用 [D41](../research-quantum/C0019-PATTERNS.md) 的较窄区间 $1/3<\beta<0.99$。

**三、逐个充分大偶数的必要条件。**

- 在 [D48](../research-quantum/C0019-SEMIPRIME.md) 说明的分布估计和纸面推导下，越线蕴含 $C_2>1.49595194U>1.079101\log(4)U$，同时 $C_1+C_3<1.032275U$。[D45](../research-quantum/C0019-FIBERS.md) 至 [D47](../research-quantum/C0019-FACES.md) 分别把偏差落实在许多不同乘数、笛卡尔积及各方向的非空线上。[D49](../research-quantum/C0019-ALIGN.md)、[D50](../research-quantum/C0019-VISIBILITY.md) 分析分拆的距离匹配和对数尺度上的出现次数。推回原命题仍需排除这些偏差。
- [D63](../research-quantum/C0019-DIVISION.md) 至 [D65](../research-quantum/C0019-REFLECTION.md) 对原表给出析取条件。例如越线时，或者同时有 $C_1/U<0.59886$、$C_2/U>1.9423$、$C_3/U<0.24320$、$C_4/U>0.020857$，或者预先指定的一项整除偏差超过该篇门槛。省掉第二支会把条件结论误作无条件的分层估计。
- [D67](../research-quantum/C0019-ENDPOINT.md) 至 [D73](../research-quantum/C0019-ISOMETRY.md) 分别处理小余因子截断、两次非负核、先筛后展开、跨组计票、互不复用、偶数层和因子数截断。其中 [D70](../research-quantum/C0019-VOTES.md) 的指定计票方案在越线时跨组票数超过同组总票数 $1.11U$ 以上。票数按两端权重乘积求和。该篇 $N=123988$ 的反查说明高票差不能反推越线。[D68](../research-quantum/C0019-KERNEL.md) 的改乘数结论另需扭曲素数和输入，并容许例外。

**四、只用两端均为合数的非负检验。** 若 $q=p_1\cdots p_j$ 平方自由且 $2\le j\le4$，置 $x_i=\log p_i/\log q$，令

$$
V(q)=\sum_{D'\subseteq[j]}(-1)^{|D'|}
   \left(1-2\sum_{i\in D'}x_i\right)_+^3.
$$


在其余整数上先置 $V=0$，再在整个中央窗置 $B=V(1-T)+(938/2187)E_0$。$V$ 不要求过五次根筛，$E_0$ 中含平方的项仍计权。[D74](../research-quantum/C0019-CUBIC.md) 的逐数不等式为

$$
[V,B]+\frac{J-0.39968S}{1.39968U}+\frac{C_3}{9U}<26.423.
$$


故 $[V,B]\ge26.423$ 足以推出 $3125J<1249S$。判据本身无需项目零点假设。尚缺逐个充分大偶数的配对下界。[D77](../research-quantum/C0019-MIXED.md) 改用另一组权重，在右端仅保留二、三因子，越线时合数配对低于相应参照量的 $99.95\%$，改用素数左端则高于其参照量的 $106.962\%$。

**五、有外部输入且有例外集的整数检验。** 采用 [D79](../research-quantum/C0019-MAJORITY.md) 列明的零点条件 $H$、Droll 的谱转移、素数乘积盒和素数和估计。记 $V_0=Y+T+D$，$W=U[V_0,V_0]$，$M=2U[Y,T]$。$W$ 计两端通过筛的全部合数配对，$M$ 计其中一端恰二因子、另一端恰三因子的两个方向。下表的每一行分别断言

$$
\exists X_0\ \forall X\ge X_0\ \exists\mathcal E_X\subseteq [X,2X]\cap2\mathbb Z,\quad
|\mathcal E_X|\le X^t,\qquad
\forall N\in([X,2X]\cap2\mathbb Z)\setminus\mathcal E_X,
$$


$$
2(M-\rho W)>L U+\lambda(J-0.39968S+0.002U).
$$


| $t$ | $\rho$ | $L$ | $\lambda$ |
| ---: | ---: | ---: | ---: |
| $0.15$ | $0.484$ | $0.002$ | $1.4904$ |
| $0.1535$ | $0.5005$ | $0.002$ | $1.5003$ |
| $0.16$ | $0.531$ | $0.005$ | $1.68438095$ |
| $1/6$ | $0.559$ | $0.0033$ | $1.70038095$ |

第二行在接近越线时给出 $M>0.5005W+0.001U$。反向用作排除检验时，$2M\le W$ 蕴含 $J<0.39968S-0.00333U-0.00066W$。乘积式也覆盖 $W=0$。各行的例外集合可以不同。[D75](../research-quantum/C0019-STRIPS.md)、[D78](../research-quantum/C0019-FLIP.md) 另用盒估计扩展，后者在剔除至多 $X^{1/10}$ 个偶数后，对接近越线者得到 $[P,Y]>1.8765$ 且 $[E_0,E_0]<0.991[P,Y]$。

**六、例外能有怎样的结构。** [D51](../research-quantum/C0019-DIRECTED.md) 至 [D54](../research-quantum/C0019-SPREAD.md) 分别研究定向分组、互不重用的等和关系、单组能量和多阶限制。[D55](../research-quantum/C0019-CORNERS.md) 至 [D62](../research-quantum/C0019-STABLE.md) 保留共同底表，依次研究交叉标记、傅里叶校正、平移数目、事后分组、秩、禁用、共同素因子及合并稳定性。在 [D57](../research-quantum/C0019-TUPLES.md) 的零点条件下，$1/2<\beta<1$ 且 $0<\kappa<\beta-1/2$ 时，每个充分大的越线偶数均可取 $\gg N^\beta$ 张正常底表，每张取 $\lfloor N^\kappa\rfloor$ 个标号作对照。事后分组的平方误差预算不能保证任意小格都有小相对误差。[D66](../research-quantum/C0019-BAND.md) 对每个指定的小正幂改变检测量，[D76](../research-quantum/C0019-STRIDE.md) 在其谱估计及定向输入下处理公差至多 $X^{0.20466}$、项数至多 $X^{0.79536}$ 的等差数列，满足 $J-0.39968S\ge-0.0011U$ 的目标至多 $X^{0.1599}$ 个。

上述量词均未给出 C0019 所需的统一逐数结论。即使对每个固定 $t>0$ 都有 $|\mathcal E_X|\le X^t$，也允许每个区间内仍有一个例外。

<a id="third-d"></a>

## 丁　五次方根筛的五种信息范围

取充分大的正偶数 $N$，令 $I=(N/3,2N/3)\cap\mathbb Z$，$y=N^{1/5}$，$L=\log N$。对 $q\in I$，真表在 $N-q$ 为素数的位置取一，其余取零。过筛要求 $P^-(q)>y$，$\Omega(q)$ 按重数计。令 $C_j$ 为过筛后恰有 $j$ 个素因子的真表行数。$S=\sum_{j=1}^4C_j$，$J=\sum_{j=1}^4(-1)^jC_j$。下文称 $3125J>1249S$ 为越线。档案 [D01](../conjectures/C0019.md) 的目标是存在固定正裕量，而这里的比较使用具体阈值 $1249/3125=0.39968$。

**一、原表中的稀少性。** [D80–D92](../research-quantum/C0019-COALESCE.md) 区分改配、局部矩和每个例外必须满足的计数条件。[D93–D96](../research-quantum/C0019-FLATNESS.md) 则控制短区间中的例外比例。采用 [D96](../research-quantum/C0019-FINER.md) 明列的预印本估计与有限比较，固定 $A>0$，对 $[X,2X]$ 中每个长 $H\ge X^{0.1599}$ 的窗口，除去 $O_A(H/(\log X)^A)$ 个偶数，纸面推导给出

$$
S>0,\qquad -0.463<J/S<0.399236<0.39968 .
$$


这条推导不用本项目的狄利克雷零点假设，仍依赖该篇的外部解析估计。先给定一个偶数再以它为窗首，不能据此断言该偶数满足不等式。[D97–D99](../research-quantum/C0019-ARRAYS.md) 进一步区分固定的素合矩阵、整表四阶迹和局部改权。

**二、整段读数与区间读数。** 任取 $\mathcal A\subseteq I$。先在 $\mathcal A$ 上读 $F(d)=\#\{q\in\mathcal A:d\mid q\}$，$1\le d\le N/3$，再按前述规则定义 $S,J$，不要求 $\mathcal A$ 中每行都是真素数位置。由 [D100](../research-quantum/C0019-POWERS.md) 的真约数线性式得到 $V_S,V_J$，对所有充分大的 $N$ 及所有这样的子集均有

$$
\begin{aligned}
 |S-V_S|&\le J-V_J\ll N^{4/5}/L^4,\\
 0&\le J-(S+V_J-V_S)\ll N^{7/10}/L^3 .
 \end{aligned}
$$


平方自由行可精确恢复。若全是实际素数位置，两个上界均可再乘 $N/(\varphi(N)L)$。完整真素数表的三种主要平方项各有不同窗口指数和归一化，见 [D101](../research-quantum/C0019-SQUARES.md)。

若允许每个除数单独选整数子区间 $K\subseteq I$，对任意实权 $z$ 定义 $C_j(z)$ 为第 $j$ 层的权和，$\Delta_D(z)=\sum_{d\le D}\max_K|\sum_{q\in K,\,d\mid q}z(q)|$。取 $N\ge12$ 为偶数，[D102](../research-quantum/C0019-RESOLUTION.md) 的 $R=2$ 情形给出

$$
\sum_{j=1}^4|C_j(z)|\le384\,\Delta_{N/3}(z).
$$


左侧是过筛后的量，右侧从筛前读出。这个有限不等式本身不保证右侧足够小。[D103](../research-quantum/C0019-CYCLES.md) 与 [D104](../research-quantum/C0019-NOISE.md) 证明，在所列参照表、等人数实差表及单点限制下，将各列最大绝对偏差相加再乘统一最优系数，仍有至少常数倍 $U(\log N)^{2/3}$ 的误差预算，$U=\mathfrak S(N)N/(3L^2)$，$\mathfrak S$ 取 [D104](../research-quantum/C0019-NOISE.md) 的奇异级数。保留符号或按除数类型分别估计仍须另行分析。

**三、同一目标的辅助检验。** [D105–D110](../research-quantum/C0019-LATTICE.md) 在同一个 $N$ 上比较 $N-q$ 和 $bN-aq$ 的素性。取 [D109](../research-quantum/C0019-SLOPES.md) 中的小素数乘积 $a$ 与素数 $b$，在 [D110](../research-quantum/C0019-MASKS.md) 的放大情形令 $D_j(a)$ 为相应第 $j$ 层中 $bN-aq$ 为素数的行数。采用项目零点输入、Hughes 的两项分块估计和二因子篇的分布输入。若原表越线，则在该篇参数次序下，对任意固定 $A>0$，$m$ 个允许乘数中除 $O(mL^{-A})$ 个以外，逐个同时有

$$
C_2>1.07910\,D_2(a),\qquad
 C_1+C_3<0.73415\bigl(D_1(a)+D_3(a)\bigr).
$$


逐乘数取号能排除许多偏差正负相消的解释。该族没有包含所需的原斜率。另一个取 $b=1$ 的共同素数结论用到含小素因子的乘积，原题的五次方根筛会删去这些行。13 个 Lean 引理核验的是取号、收缩和系数等有限步骤。

**四、替代名单能保留什么。** [D111](../research-quantum/C0019-TWINS.md) 在 $N=131\,072$ 时给出整数检验。真表有 $3\,931$ 行，$S=1\,226$，$J=-14$。允许换入合数，同时保持总行数、过筛行数、模 $420$ 每类的行数以及所有未过筛位置不动，能使 $J$ 分别取 $+1\,226$ 和 $-1\,226$。因此这些观测量不足以在这个扩大的模型中决定 $J$ 的符号。

对于充分大的 $N$，若 $2.2107158<S/U<3.4390815$，同篇替代表定理在其位置及同余分布限制下给出 $J_{B_+}/S>0.432$ 和 $J_{B_-}/S<-0.624$。每张表随 $N$ 构造，可改动的点满足该篇最小素因子条件。把人数范围用于所有大偶数需要二因子篇的输入。替代表允许合数，不能据此推出真素数表有越线点。

**五、加入相位的检验。** 对实多项式 $Q$，以 $T_d(f,Q;I)$ 记在模 $d$ 的约化余类与整数子区间上，$\sum f(t)e^{2\pi i Q(t)}$ 的绝对值最大值。用 [D112](../research-quantum/C0019-PHASES.md) 列出的圆群估计与 [D111](../research-quantum/C0019-TWINS.md) 的人数假设，对两个方向各可取一张替代表 $B$。令 $P$ 为真表。对任意固定 $A>0$、整数 $k\ge1$、$0<\rho<1/4$，这一构造满足

$$
\begin{aligned}
 \sum_{d\le N^{1/4-\rho}}\sup_{\deg Q\le k} T_d(B-P,Q;I)&\ll N L^{-A},\\
 \sup_{\deg Q\le k}\sum_{d\le N^{1/3-\rho}} T_d(B-P,Q;I)&\ll N L^{-A}.
 \end{aligned}
$$


第一式逐模数选相位，第二式全部模数共用相位。放宽模数上限时不能交换这两个量词。原稿的 14 个有限引理不覆盖外部估计及完整渐近论证。

**尚待解决。** 需要把估计落在真表、原斜率和每个充分大偶数上。即使控制 $J$，由 $2(C_1+C_3)=S-J$ 单独推出 $C_1>0$ 仍需分离三因子层。此前的条件推导与本版的有限核验都不构成强哥德巴赫猜想的证明。

[返回本版目录](README.md) · [丁组完整推导](D.md) · [丁组索引](D.md)
