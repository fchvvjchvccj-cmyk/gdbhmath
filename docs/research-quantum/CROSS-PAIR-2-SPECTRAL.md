# 第八轮方向二 · 截断谱行和有多大

整理　**Le Cao**　·　[首页](../../README.md) · [总索引](../README.md) · [素数分拆、量子方法与筛法](../contents/research-quantum.md)

2026-12-17 · [联合筛法总表](CROSS-PAIRS.md) · [共用规则](SPECTRAL-SIGN-ROUND.md) · [符号与双线性余项](CROSS-PAIR-2-SIGNS.md) · [有限谱核验](CROSS-PAIR-2-LOCAL.md)

## 1. 结论和输入

对偶数 $M$ 记 $L=\log M,\ D=\lfloor M^{1/3}\rfloor,\ R=\lfloor(M-1)/(D+1)\rfloor$。以下恒取 $2\le r\le R$，$I_r=\{d>D:rd<M\}$。写

$$
C_r(w)=\sum_{d\in I_r}\mu(d)w(M-rd),\quad F_r(w)=\log r\, C_r(w),\quad
 E(w)=\sum_r|F_r(w)|,\quad V(w)=\sum_r r |C_r(w)|^2.
$$

真表是完整 $\Lambda$，记 $F_r=F_r(\Lambda), E=E(\Lambda)$。

**逐目标定理。** 取共用测试函数、保留解析项和原归一化，$T=M^\alpha,\ 0<\alpha<1$ 固定。给定任意实频带权表，只要求各单位频带的权重绝对值和 $\ll L^b$，$b$ 固定。逐个充分大的 $M$，对任意固定 $A>0$ 有

$$
E_T:=E(\Lambda_T)\ll_{A,\alpha,b}ML^{-A},\qquad
 V(\Lambda_T)\ll_{A,\alpha,b}M^2L^{-A}. \tag{1}
$$

这是关于给定输入的无条件不等式。对 Suzuki 的局部谱，只要该 $M$ 满足 $Q_W^{\log M}>0$，单位带条件就对所有扩张参数同时成立。没有证明沿所有 $M$ 的局部正性。以下谱身份使用 [Suzuki 预印本式 (1.2)–(1.4)、定理 1.1](https://arxiv.org/pdf/2611.33001#page=3)，无需移动序号的谱收敛。对无界一列 $a$ 均有局部正性将覆盖所有紧支撑测试，由 Weil 判据即蕴含 RH。不能把这一步当作无条件事实。与方向一同期的 PHASE-1-LOWPASS.md 第一矩推导重合，该篇还控制不同扩张的差，这里另给二阶矩与真行错配估计。

特别地，对这种具体的恢复规则，

$$
\boxed{\left|\mathcal E_T-E\right|\le E_T,\qquad
 \sup_{|\sigma_r|\le1}|S(\sigma,\Lambda)-S(\sigma,\Lambda-\Lambda_T)|\le E_T.} \tag{2}
$$

若沿全部偶数有上述输入，则 [C0005](../conjectures/C0005.md) 的这个实例与 [C0001](../conjectures/C0001.md) 等价。原草案还允许讨论别的恢复规则。即使只要求在 $E\ge\varepsilon M$ 的子列上改善全零输出一个固定比例，要求 $\mathcal E_T\le(1-\eta_\varepsilon)E$，也会撞上 (1)(2)，因为此时 $\eta_\varepsilon E\le E_T$。该子列若无限，$\mathcal E_T/E$ 必趋于 1。

$\sigma_r=\operatorname{sign}_+ F_r(\Lambda_T)$ 时 $S(\sigma,\Lambda_T)=E_T$。小幅度预测仍可有任意符号。式 (1) 没有证明 $S(\sigma,\Lambda)=o(M)$。数值恢复和符号预测应据此分开。

## 2. 单位频带的质量

用 $\widehat f(t)=\int f(x)e^{itx}\,dx$。取非负光滑实函数 $f$，支撑于 $(-1/10,1/10)$，积分 1，$v=f*\widetilde f,\ \widetilde f(x)=f(-x)$。以 $u=e^{-itx}v$ 代入局部公式，右侧是
$\sum_\lambda \rho_\lambda|\widehat f(\lambda-t)|^2$，$\rho_\lambda=1/J_a(\lambda,\lambda)>0$，$a=L$。$|\lambda-t|\le1$ 时模方至少 $\cos^2(1/10)$。左侧不含素数幂，因支撑短于 $\log2$。式 (1.2) 中唯一要估计的奇性在零点，在 $0<x\le1$，分子
$u(x)+u(-x)-2e^{-x/2}u(0)$ 为 $O(\min(1,(1+|t|)x))$，核为 $O(1/x)$。余下项有界。由正性，

$$
\sum_{|\lambda-t|\le1}\rho_\lambda\ll\log(2+|t|). \tag{3}
$$

这不要求特征值分离，也不由此估计每个单位频带的坐标个数。

## 3. 解析项

对 $2\le y<M$，$u_y(x)=\phi(M(x-\log y))$ 支撑于 $(0,L)$，所遇的唯一素数幂候选为 $y$，因为相邻对数间隔大于 $1/M$。换元得
$\widehat u_y(\lambda)=y^{i\lambda}\widehat\phi(\lambda/M)/M$。全谱时 $W(u_y)=A(u_y)-\Lambda(y)/\sqrt y$。解析项中 $e^{-x/2}$ 与核的第一项相消，故

$$
P(y)=\sqrt y A(u_y)=\frac1M\int\phi(v)
 \left(y e^{v/(2M)}-
 \frac{y^{-2}e^{-5v/(2M)}}{1-y^{-2}e^{-2v/M}}\right)\,dv
 =b_M\,\frac yM+O(1/(My^2)),\quad
 b_M=\int\phi(v)e^{v/(2M)}\,dv. \tag{4}
$$

规定 $P(1)=0$，相同余项也能覆盖该点。$b_M\asymp1$。经典素数定理的 Möbius 形式给 $\sum_{d\le x}\mu(d)\ll_N x/\log^N x$。从 $D$ 起对 $1-rd/M$ 分部求和，逐行有

$$
|C_r(P)|\ll_N (M/r)L^{-N}+1/M.
$$

因此 $P$ 对 (1) 两式均有任意对数节省。这里用到了行内的真实 $\mu$。

## 4. 截断谱的离散平方和

允许 $1\le T\le M$，置 $J=1+T$，$K$ 为截断后各整数单位带中权重总变差的上界。令

$$
f_T(x)=\sum_{|\lambda|\le T}\rho_\lambda\widehat\phi(\lambda/M)e^{i\lambda x},\quad
 \Delta(y)=\frac{\sqrt y}{M}\operatorname{Re}f_T(\log y),\quad
 \Lambda_T=P-\Delta,\quad\Delta(1)=0 .
$$

任意长度至多 3 的实区间 $I$ 上，

$$
\int_I (|f_T|^2+J^{-2}|f_T'|^2)\,dx\ll J K^2 .
$$

取一个覆盖该区间的非负光滑上界，由平移使其傅里叶衰减常数一致。展开平方后，第 $j,k$ 两带的绝对贡献 $\ll K^2(1+|j-k|)^{-2}$。求导再除以 $J$ 也符合这个界。

对 $Y\le y<2Y$，在各 $\log y$ 周围放不交半径 $h=1/(10(Y+J))$ 的小区间。由微积分基本定理及柯西，中心值模方至多常数乘以 $h^{-1}\int |f_T|^2+h\int|f_T'|^2$，两积分均在各自小区间上。因此本段采样和 $\ll(Y+J)JK^2$。乘 $2Y/M^2$ 后按二进段求和，

$$
\sum_{y<M}|\Delta(y)|^2\ll (1+J/M)J K^2 .
$$

换回反射变量，令 $\tau$ 为约数函数，用 $\sum_{n\le M}\tau(n)^2\ll ML^3$，得到

$$
\boxed{E(\Delta)\le L\sum_{y<M}\tau(M-y)|\Delta(y)|
       \ll K\sqrt{MJ}\,L^{5/2}.} \tag{5}
$$

对 $V$ 逐行用 $r|I_r|\le M$，得
$V(\Delta)\le M\sum_y\tau(M-y)|\Delta(y)|^2\ll M^{1+o(1)}JK^2$。
由 (4)(5) 即得 (1)。仅就 $E_T=o(M)$ 而言，(3) 甚至容许 $T=o(M/L^7)$。若两份正谱有相同算术项，取差后用 $2K$ 即得统一稳定性。这一稳定性按数值计，不能免费通过取符号。

## 5. 与二阶矩、有限精度的关系

$V(\Lambda)\ll M^2L$（见[远距离篇](CROSS-PAIR-2-FAR.md)），故由三角不等式

$$
|V(\Lambda-\Lambda_T)-V(\Lambda)|\ll_A M^2/L^A .
$$

在规定的谱假设下，减去这一低频表也不会改变 C0003 的完整二阶矩门槛。这里没有把两份删过近项的矩直接相减。

若给定谱表内有 $n_T$ 个实频和相应权重，按每项两实数、每实数 $b'$ 位读入，要付 $2n_T b'$ 位，另计边界归属、$\mu$ 表、计算精度及生成谱的成本。局部型的完整构造可读到 $M^2$ 以内的素数幂。令截断清单固定，权重误差的绝对和为 $u$，频率最大误差为 $v$，真权重绝对和为 $B$。由 $\|\widehat\phi\|_\infty+\|\widehat\phi'\|_\infty\ll1$ 逐项相减，

$$
|\delta F_r|\ll\frac{\sqrt M\log r}{r}(u+(L+1)Bv).
$$

截止归属不明的点须把整个可能质量加到 $u$。可对读数区间跨零的集合 $U$ 单独支付 $2\sum_{r\in U}|F_r|$ 的最坏分差，见[符号篇](CROSS-PAIR-2-SIGNS.md)。符号的确定过程不许查真值。以上全为纸面推导，未作 Lean 验证。
