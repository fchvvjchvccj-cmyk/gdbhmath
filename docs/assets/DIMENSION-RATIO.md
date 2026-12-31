# 从指定测试维数到指定目标维数

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-d)　·　[C129　测量设计与统一恢复](../five-research/C.md#c129)

[最坏题的有限规模与取等](COMPACT-RANK.md) · [固定范数与多维差上界](VOLUME-RANK.md) · [多输出的无界维数比较](OUTPUT-RANK.md) · [单输出公式](BALL-TESTS.md)

只把测试维数从 $D-1$ 提到 $D$，能排除多大的误差？若只要一个输出向量，最坏多出的部分恰为 $1/(D-1)$（$D\ge3$）。但允许输出数随 $D$ 线性增长时，最坏多出的部分是 $1/\sqrt D$ 量级。这两个量级之间的差异可以在一类全观测线性问题上达到。另有 16 维的完整方向表，能用整数矩运算逐项核对。

## 1　量词和主要结论

采用[输出秩模型](OUTPUT-RANK.md)的全部量词。各空间有限维、实、任意范数，允许任意非线性恢复规则。固定 $1\le d\le D$、输出秩上限 $p\ge1$。记 $L_{\le d}$ 为所有至多 $d$ 维空间中的最坏最优倍数，定义

$$
K_p(d,D)=\sup_{\mathcal P:\,0<L_{\le d}<\infty}
                           L_{\le D}(\mathcal P)/L_{\le d}(\mathcal P).
$$

上下两项使用同一道题，允许各空间的规则不同。以下是几个可直接使用的结论。

**有限上界。** 对所有 $p,d,D$，

$$
K_p(d,D)\le
              \frac{D+\sqrt{pD(D+p-1)}}{D+p}.                              \tag{1}
$$

$d=1$ 时，若有 $D+p$ 个向量组成的 $D$ 维实等角紧框架，则等号成立。例如 $K_3(1,3)=(1+\sqrt5)/2$。$d=D$ 时直接取一。

**只差一维。** 对任意 $D\ge2$ 和任意 $p$，

$$
K_p(D-1,D)\le 1+\frac{1}{\sqrt D-1}.                      \tag{2}
$$

反向，对所有 $D\ge512,\ p\ge4095D$ 和 $1\le d<D$，

$$
K_p(d,D)\ge1+\frac1{16\sqrt3}\sqrt{\frac{D-d}{d}} .         \tag{3}
$$

因此 $K_p(D-1,D)-1$ 在这个输出范围内精确到常数因子。输出数条件只是充分条件，未作必要性断言。(3) 给存在性证明，未声称每张随机表都能取到该下界。

**具体数字。** 第 6 节给出

$$
K_{128}(15,16)\ge1+\sqrt{64/6075}
                 >1.10264>\frac{16}{15}=K_1(15,16).
$$

这个不等式用一张确定的方向表，不依赖 (3) 的随机证明。

## 2　改写为有延拓条件的投影问题

若 $E\subset X$ 是实赋范空间，记 $\lambda(E,X)$ 为所有从 $X$ 到 $E$ 且在 $E$ 上恒等的线性映射的最小范数。称这一对空间满足条件 $(\mathcal E_d)$，若对每个至多 $d$ 维实赋范空间 $G$ 和每个收缩映射 $T:E\to G$，存在线性收缩 $\widehat T:X\to G$ 在 $E$ 上等于 $T$。这里 $T$ 也要求线性。

**定理一。** 有精确等式

$$
K_p(d,D)=\sup\{\lambda(E,X)\mid
    1\le\dim E\le D,\ \dim X-\dim E\le p,\ (\mathcal E_d)\}.              \tag{4}
$$

$d=1$ 时，附加条件由哈恩–巴拿赫定理自动满足。此处 $X$ 允许任意实范数。下文的构造还说明原问题的上确界不需要隐藏变量、不同尺度或模型切换。

**从恢复到空间对。** 按[局部冲突步骤](OUTPUT-RANK.md)固定一个读数、有限批解释和行，把每条允许误差稍增后归一化。设目标空间为 $E$，要求

$$
\|z_i-C_i u\|_E\le L\quad (1\le i\le m).              \tag{5}
$$

把低维保证归一到一。对任意收缩 $T:E\to G$、$\dim G\le d$，把原始参数逐个映到 $G$ 后，先验和相同读数仍成立，故 $Tz_i$ 版本的 (5) 在 $L=1$ 下同时可行。删去冗余输出方向，令 $C$ 的 $r$ 列独立。定义 $X=E\oplus\mathbb R^r$，单位球取

$$
\operatorname{conv}\left((B_E,0)\ \cup\
                   \{\pm(z_i,C_i)\mid 1\le i\le m\}\right).
$$

它有非空内部。对每个上述 $T$，设 $v$ 是相应低维可行输出，则 $(z,c)\mapsto Tz-cv$ 在此球上有范数至多一。特别对所有标量泛函如此，故 $X$ 的单位球与 $E$ 的截面恰为 $B_E$，且 $(\mathcal E_d)$ 成立。每个投影恰为 $(z,c)\mapsto z-cu$。所以 $\lambda(E,X)$ 为一与 (5) 最小倍数中的较大者。行秩为零时逐行即可。最后由有限维紧性消去稍增的误差和有限行限制，得到 (4) 的一侧。

**从空间对到恢复。** 选定坐标 $X=E\oplus\mathbb R^r$。从 $B_X$ 取有限点 $(z_i,C_i)$，使其对称凸包包含 $(1-\delta)B_X$。读入线性算子 $T:E\to G$ 在一组基上的像，目标为 $\|T z_i-C_i u\|_G\le L\varepsilon$。先验用 $B_E$ 的有限内逼近顶点 $a$ 给 $\|Ta\|_G\le\varepsilon$，同样要求其对称凸包包含 $(1-\delta)B_E$。这强制 $\|T\|\le\varepsilon/(1-\delta)$。由 $(\mathcal E_d)$，$L_{\le d}\le1/(1-\delta)$。在 $E$ 中读入恒等映射，$\varepsilon=1$ 可行，任意输出定义投影，在有限点上的最大值至少 $(1-\delta)\lambda(E,X)$。令 $\delta\downarrow0$。若想排除零分母，可附加一个独立的单位倍数标量目标行，或直接由 (1) 的乘法形式排除零分母。

这一步也可保持系数全有理。内逼近点在坐标中取有理点并留出略小的径向余量。对称凸包的包含关系由有限网和支撑函数保证。逐行清分母即得整数题。

## 3　两个有限上界的证明

**证明 (1)。** 对归一化的 (5)，设最小残差 $L>1$。由最大范数直积对偶，取概率权 $w_i$ 和单位泛函 $\phi_i$，使

$$
\sum_i w_i C_{ia}\phi_i=0\quad(\forall a),\qquad
                        L=\sum_i w_i\phi_i(z_i).
$$

略去零权的行。令 $B=\operatorname{diag}(\sqrt{w_i})$，$Z_{ij}=\phi_j(z_i)$。则 $ZB^2 C=0$ 且 $\operatorname{rank}Z\le D$。每个标量投影都有单位可行解，所以存在矩阵 $U$ 使 $S=Z-CU$ 的各项绝对值至多一。置 $A=BSB$。由权重求和

$$
\|A\|_F^2\le1,\qquad \operatorname{tr}A\le1 .
$$

在 $\operatorname{im}(BC)$ 与它的欧氏正交补的分块中，$BZB$ 的第一列块为零，$BCUB$ 的第二行块为零。故 $A$ 的右下块秩至多 $D$，迹恰为 $L$。左上块秩至多 $p$，迹不超过 $1-L$。对秩至多 $k$ 的任意方阵有 $|\operatorname{tr}T|\le\sqrt{k}\|T\|_F$，由投到其列空间后作柯西不等式即可。于是

$$
\frac{L^2}{D}+\frac{(L-1)^2}{p}\le1,
$$

解出 (1)。这个推导不限制行数、方阵是否对称或目标空间的范数。

(1) 的数值与经典最大范数坐标空间的相对投影估计相同，参看 [Deręgowska 与 Lewandowska 定理 1.2](https://arxiv.org/pdf/2206.09454#page=2)。这里直接证明了恢复模型所需的双秩估计，不把一般的 $X$ 预设为相同维数的最大范数空间。

**证明 (2)。** 只需考虑实际为 $D$ 维的 $E$。给 $E^*$ 选择欧氏坐标，使其单位球包含在欧氏单位球中，并有单位接触点 $v_j$ 和概率权 $\pi_j$ 满足

$$
\sum_j\pi_j v_jv_j^\top=I/D .
$$

一个直接证明是在对偶单位球中各点的外积凸包里最大化正定矩阵 $H$ 的行列式。沿每个 $v v^\top-H$ 求对数行列式方向导数，得 $v^\top H^{-1}v\le D$。对 $H$ 的凸表示求平均，正权项全取等。换坐标后即得所需表示。

令 $P_j=I-v_jv_j^\top$。它的秩为 $D-1$。对前一证明中的消去泛函 $\phi_i$，用 $P_j\phi_i$ 代替，所有消去等式保持。它们只张成至多 $D-1$ 维的空间。商去其公共核，再用低维保证，得

$$
\sum_i w_i(P_j\phi_i)(z_i)
                         \le\sum_i w_i\|P_j\phi_i\|_{E^*}.
$$

对 $j$ 取平均，左边为 $(1-1/D)L$。右边至多 $1+1/\sqrt D$，因为 $\|v_j\|_{E^*}=1$，且每个 $\phi_i$ 的欧氏长度至多一，$\sum_j\pi_j|\langle v_j,\phi_i\rangle|\le1/\sqrt D$。相除得到 (2)。

## 4　用秩受限矩阵精确计算一类题的代价

取张成 $\mathbb R^D$ 的欧氏单位向量 $u_i$，正权 $w_i$ 和为一，$1\le i\le m$。记 $V$ 为行向量表，$W=\operatorname{diag}(w_i)$，$C$ 的列为 $\ker(V^\top W)$ 的一组基。用

$$
B_X=\operatorname{conv}\{\pm u_i\},\qquad E=X^*,\qquad
                    \|x\|_E=\max_i|\langle u_i,x\rangle|.
$$

本节的 $X$ 专指这个方向凸包空间。构造以下有 $m-D$ 个输出向量的全观测题。

读入 $T:E\to G$ 在坐标基上的值。先验为 $\|T\|\le\varepsilon$，只需把 $B_E$ 的顶点逐个代入。输出 $y$ 应同时使 $\|T u_i-C_i y\|\le L\varepsilon$。

**定理二。** 这道题 $L_{\le D}=L_*=1$。对每个 $d\le D$，有

$$
L_{\le d}=
   \sup_{\substack{S\ne0\\ \operatorname{rank}S\le d}}
     \frac{\sum_i w_i\langle u_i,S u_i\rangle}
          {\sum_i w_i\|S u_i\|_X}.                                         \tag{10}
$$

$S$ 是 $D$ 阶实方阵，不要求对称。

因为 $\|u_i\|_E=1$，给零输出就有单位上界。在 $G=E$ 取恒等读数，泛函 $w_i u_i$ 消去所有输出项，目标配对总和为一，故单位下界也成立。

一般 $G$ 中，误差对偶用一组泛函 $f_i\in G^*$，满足 $\sum_i C_{ia} f_i=0$。由 $C$ 的选法，必能写成 $f_i=w_i R u_i$，其中 $R\colon\mathbb R^D\to G^*$ 线性。实际误差等于配对总和除以 $\sum_i\|f_i\|$ 的上确界。取 $\|T\|\le1$，令 $S=T^* R$。分子成为 (10) 的分子，分母至少为 (10) 的分母。零矩阵不给正贡献。反向，对任意这样的 $S$，令 $G$ 为 $X$ 中子空间 $\operatorname{im}S$ 的对偶，取 $T$ 为泛函的限制映射，$R=S$ 取值于该子空间。此时分母也相等，得到 (10)。

**标量情况和 (1) 的锐例。** 若 $\sum_i w_i u_i u_i^\top=I/D$，则 (10) 的分子为 $\operatorname{tr}(S)/D$。秩一时写 $Sx=\langle b,x\rangle a$，先对 $\|a\|_X=1$ 最大化，即得

$$
L_{\le1}=\frac1D\sup_{b\ne0}
       \frac{\max_i|\langle b,u_i\rangle|}{\sum_j w_j|\langle b,u_j\rangle|}.
$$

若不同方向的内积绝对值只可能是 $0,\mu$，$\mu>0$，则

$$
1/L_{\le1}=D\min_i\left(w_i+\frac{1/D-w_i}{\mu}\right).              \tag{11}
$$

确实，把 $j$ 的方向按 $\operatorname{sign}\langle u_i,u_j\rangle$ 加权求和，零内积取零，由二阶矩可知所得向量恰为括号内的系数乘 $u_i$。三角不等式给上界，$b=u_i$ 取等。

等权等角紧框架满足 $\mu^2=(m-D)/(D(m-1))$，对每个方向投影计算二阶矩即可。令 $m=D+p$，则 (11) 刚好是 (1) 的右侧。三维例子用[六个方向的矩阵](OUTPUT-RANK.md)中 $2P$ 作格拉姆矩阵即可。

## 5　一个可核对的四阶矩下界

仍假定二阶矩为 $I/D$，用 $\mu$ 记不同方向内积绝对值的最大值。设对每个对称零迹矩阵 $B$ 有

$$
\sum_i w_i\langle u_i,Bu_i\rangle^2\le \rho\|B\|_F^2 .               \tag{12}
$$

置 $a=(1/D-\rho)_+,\ b=D^{-2}+\rho(1-1/D)$。则

$$
\boxed{\frac{L_{\le D}}{L_{\le d}}\ge
       1+\sqrt{\frac{1-\mu}{1+\mu}\frac{a^3}{b}\frac{D(D-d)}{d}} .}          \tag{13}
$$

这需要内积上界和两个矩的信息，完全不必枚举 $B_E$ 的顶点。

证明如下。$\Pi_i=I-u_i u_i^\top$ 表示欧氏正交投影。对每个 $x$ 有

$$
\|x\|_X\ge\langle u_i,x\rangle+
             \sqrt{\frac{1-\mu}{1+\mu}}\,\|\Pi_i x\|_2 .                    \tag{14}
$$

只需在每个 $\pm u_j$ 上验证，再用凸性。若 $j\ne i$，写 $t=\langle u_i,\pm u_j\rangle$，由 $|t|\le\mu$ 有 $1-t\ge\sqrt{(1-\mu)/(1+\mu)}\sqrt{1-t^2}$。本方向显然成立。

取 (10) 的任一 $S$，写 $t=\operatorname{tr}S/D>0,\ B=S-tI$。对 $Y_i=\|\Pi_i B u_i\|_2$，用方向概率 $w_i$ 取平均。二阶矩和 (12) 给

$$
\mathbb E Y_i^2\ge a\|B\|_F^2,\qquad
         \mathbb E Y_i^4\le\mathbb E\|B u_i\|_2^4\le b\|B\|_F^4 .
$$

第一处对 $B$ 的对称部分用 (12)。第二处对 $B^\top B-\|B\|_F^2 I/D$ 用 (12)，这个矩阵的平方范数至多 $(1-1/D)\|B\|_F^4$。由赫尔德不等式，

$$
\mathbb E Y_i\ge
             \frac{(\mathbb E Y_i^2)^{3/2}}{(\mathbb E Y_i^4)^{1/2}}
             \ge \frac{a^{3/2}}{\sqrt b}\|B\|_F .
$$

全零时直接按零估计。又 $\|B\|_F^2=\|S\|_F^2-Dt^2\ge D(D-d)t^2/d$。把 (14) 用于 $S u_i$ 并取平均，就是 (13)。

**矩的整数验证。** 令 $G_{ij}=\langle u_i,u_j\rangle^2-1/D$。这是矩阵 $u_i u_i^\top-I/D$ 的格拉姆矩阵。条件 (12) 等价于 $\rho W^{-1}-G$ 半正定。也可以只用

$$
\operatorname{tr}(WG)=1-1/D,\qquad
  \operatorname{tr}((WG)^2)=\sum_{ij}w_i w_j G_{ij}^2.
$$

$W^{1/2}GW^{1/2}$ 的秩至多 $\min(m-1,D(D+1)/2-1)$。若所有向量坐标的绝对值都相等，还至多为 $D(D-1)/2$。记这样的上界为 $s$。当第一式的平方等于第二式乘 $s$，柯西不等式取等，全部非零特征值相等，故可取 $\rho=(1-1/D)/s$。

## 6　十六维的具体例子

用坐标基和八组符号正交基。坐标和组内编号均为四位二进制数。用从低到高的位序，把四个坐标的六个二元组按字典序排列。取整数掩码

$$
0,\ 12,\ 22,\ 27,\ 39,\ 41,\ 53,\ 58.
$$

对每个掩码 $a$ 和 $0\le j<16$，第 $x$ 个坐标取

$$
\tfrac14(-1)^{\langle j,x\rangle+\sum_{s<t}a_{st}x_sx_t}.
$$

这里指数按模二计算，$a_{st}$ 是掩码相应的一位。144 个方向等权。每组内为正交基，组间各内积的绝对值为 $1/4$。可对掩码逐一作有限加法核对，程序也逐对检查。于是 $\mu=1/4$，矩阵 $G$ 在组间为零，每组对角块为 $I-J/16$，因此 $\rho=1/144$。代入 (13)，取 $d=15$，根号内为 $64/6075$。另由 (11)，只做标量测试时这道题的最坏比值恰为 $11/3$。方向表全为有理数，先验顶点、耦合基均可取有理数，故可清分母成整数题。

## 7　大维数下只用线性多个方向

本节证明 (3)。令 $m=4096D$，各方向独立均匀取自 $\{\pm1/\sqrt D\}^D$，用等权。以下 $\mathbb E_m$ 表示一张固定表上的平均。证明存在一张表，同时满足

$$
\begin{aligned}
 &\mu\le1/2,\qquad \left\|\mathbb E_m u_i u_i^\top\right\|_{2\to2}\le4/D,\\
 &\mathbb E_m\|B u_i\|_2-
       \mathbb E_m|\langle u_i,Bu_i\rangle|
          \ge\frac{\|B\|_F}{4\sqrt D}\qquad(\operatorname{tr}B=0).          \tag{15}
 \end{aligned}
$$

**由 (15) 得下界。** 取 $B=S-(\operatorname{tr}S) I/D$，则
$\|\Pi_i S u_i\|_2\ge\|B u_i\|_2-|\langle u_i,Bu_i\rangle|$。
由秩约束，$\|B\|_F\ge\sqrt{1-d/D}\|S\|_F$。对 (10) 的正分子，

$$
\mathbb E_m\langle u_i,S u_i\rangle
       \le\frac4D\sqrt d\,\|S\|_F .
$$

这里用了奇异值和至多为 $\sqrt d\,\|S\|_F$。因此由 (14) 及 (15)，分母至少是分子的 $1+\sqrt{(D-d)/d}/(16\sqrt3)$ 倍。第 4 节需方向张满空间，下面的线性泛函统一下界也会保证这一点。$m-D=4095D$，证明 (3)。

**两类平均量的统一偏差。** 对独立同分布的欧氏向量 $Z_i$，$\|Z_i\|_2\le1$，有

$$
\mathbb E\sup_{\|x\|_2\le1}
 \left|\mathbb E_m|\langle x,Z_i\rangle|-\mathbb E|\langle x,Z\rangle|\right|
                       \le4/\sqrt m .                                     \tag{16}
$$

为完整起见，取独立副本，用詹森不等式把理论均值换成副本的样本均值。两份样本逐对交换，再用三角不等式，上界为 $2/m$ 乘
$\mathbb E\sup_x|\sum_i\epsilon_i|\langle x,Z_i\rangle||$，$\epsilon_i$ 是独立等概率正负号。把最外层绝对值按两种符号分开再付因子二。对无最外绝对值的上确界，可以逐个去掉内层绝对值。固定其余符号，写其余项为 $F(x)$，当前项为 $g(x)$。两种符号的上确界之和为
$\sup_{x,y}(F(x)+F(y)+|g(x)|-|g(y)|)$，不超过把末两项换成 $|g(x)-g(y)|$ 的结果。由交换 $x,y$，这正是直接使用 $g$ 的两种上确界之和。最后 $\mathbb E\|\sum_i\epsilon_i Z_i\|_2\le\sqrt m$，得到 (16)。

对 $Z=u$ 和 $Z=uu^\top$ 分别用 (16)，矩阵用弗罗贝尼乌斯内积。两次一致偏差之和的期望至多 $8/\sqrt m=1/(8\sqrt D)$。由马尔可夫不等式，以至少一半概率，两偏差 $\delta_1,\delta_2$ 满足 $\delta_1+\delta_2\le1/(4\sqrt D)$。

对欧氏单位向量 $x$，独立符号二阶、四阶矩给
$\mathbb E\langle x,u\rangle^2=1/D$ 和
$\mathbb E\langle x,u\rangle^4\le3/D^2$，所以 $\mathbb E|\langle x,u\rangle|\ge1/\sqrt{3D}$。这使每个经验绝对一阶矩都至少为 $1/\sqrt{3D}-\delta_1>0$。写 $B$ 的奇异值分解，用加权平方平均至少是加权算术平均，得

$$
\mathbb E_m\|Bu_i\|_2\ge(1/\sqrt{3D}-\delta_1)\|B\|_F .
$$

对零迹 $B$，对角贡献恒为零，非对角符号乘积的二阶矩给 $\mathbb E|\langle u,Bu\rangle|\le\sqrt2\|B\|_F/D$。相减后系数至少为
$(1/\sqrt3-1/4-\sqrt{2/D})/\sqrt D\ge1/(4\sqrt D)$，因为 $D\ge512$。

**另外两个事件。** 不同两行的内积是 $D$ 个独立等概率正负号的平均。用 $\cosh t\le e^{t^2/2}$ 作指数矩并合并所有行对，$\mu>1/2$ 的概率至多 $m^2 e^{-D/8}$。

对固定单位 $x$，$Z=\sqrt D\langle x,u\rangle$ 满足 $\mathbb E e^{tZ}\le e^{t^2/2}$。引入独立标准高斯 $g$，得 $\mathbb E e^{Z^2/4}=\mathbb E e^{gZ/\sqrt2}\le\mathbb E e^{g^2/4}=\sqrt2$。于是 $\mathbb E_m Z_i^2>2$ 的概率至多 $(\sqrt2 e^{-1/2})^m$。取单位球面四分之一网，由体积比较至多 $9^D$ 个点。若所有网点的二次型至多 $2/D$，在最大特征方向与最近网点之间比较，差至多为算子范数的一半，故算子范数至多 $4/D$。

$D\ge512$ 时，$m^2 e^{-D/8}+9^D(\sqrt2 e^{-1/2})^m<1/2$。结合前面的偏差事件，三项要求同时出现的概率为正，(15) 成立。方向统一乘 $\sqrt D$ 后为整数，按下一节换坐标并清分母即可。此处完全不需要从有限试验归纳一般维数。

## 8　程序入口

用 `solve.py` 输入

```json
{"model":"frame_gap","family":"nine_bases","source":15}
```

`gap` 表示 (13) 的下界，等于 `offset` 加 `square` 的非负平方根。`lower,upper` 是**该表达式**的有理外包，不直接声称是问题最优值的两侧。`comparison` 中另列 (1)、(2) 及单输出比值。`verify_frame_gap` 用 `instance,answer` 重算各矩，不执行恢复规划。

也可输入 `vectors`、可选正数 `weights` 和 `source` 自定方向表。程序要求行向量 $v_i$ 有同一平方长度 $R>0$，权重和一，二阶矩为 $RI/D$。它对应 $u_i=v_i/\sqrt R$。用 $\max_i|\langle v_i,x\rangle|$ 定义新坐标的 $E$，目标向量变为 $v_i/R$，避免引入无理数。`moment` 可给 (12) 的候选上界，程序用有理半正定消元重验。未给时先尝试等特征值条件，否则用绝对行和。若矩界粗到 $\rho\ge1/D$，(13) 仍正确但只给一。`scalar_ratio` 只在 (11) 适用时出现。

`frame_gap_instance` 给 `instance`，返回紧凑的先验域法向量、目标、耦合矩阵以及恒等读数见证。另设 `expand=true` 可将小题完整展开为 `universal_lift` 整数题。`frame_gap_read` 给 `instance,observed` 和可选 `normals`，输入坐标基的实际像和实际多面体范数，求满足全部先验所需的尺度及最优输出。恒等读数配原范数用第 4 节的取等式。其余读数另求尺度和最小误差两个规划。`limit` 默认三百万，限制主要数据表和候选枚举数。

```json
{"model":"dimension_ratio","outputs":3,"source":1,"target":3}
```

这个入口仅给不依赖具体题目的比较式。此例 `finite_upper` 为 $(1+\sqrt5)/2$，锐性来自六方向框架。规模很大时仍只计算几个数，不构造所有可能的任务。
