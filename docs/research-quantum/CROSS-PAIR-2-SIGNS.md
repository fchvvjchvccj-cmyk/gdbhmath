# 第八轮方向二 · 真实有符号和，低复杂度、跳变与双线性余项

整理　**Le Cao**　·　[首页](../../README.md) · [总索引](../README.md) · [素数分拆、量子方法与筛法](../contents/research-quantum.md)

2026-12-17 · [总表](CROSS-PAIRS.md) · [谱篇](CROSS-PAIR-2-SPECTRAL.md) · [远距离篇](CROSS-PAIR-2-FAR.md) · [本地计算](CROSS-PAIR-2-LOCAL.md)

用谱篇记号，$w=\Lambda$ 含全部素数幂。符号按共用规则先定，真值只用于估计与评分。这里的逐目标界对任意依赖于算术数据的系数也成立。未得沿全部大偶数的 $S=o(M)$。

## 1. 必须先过常数这一关

[小模数主项篇](CROSS-PAIR-DIVISOR-MAIN.md)用最大型 Bombieri–Vinogradov 和奇异级数引理给出，对任意固定 $A$，

$$
S(+, \Lambda)=G_\Lambda(M)-\mathfrak S(M) M+O_A(M/L^A),\quad
 G_\Lambda=\sum_{1\le n<M}\Lambda(n)\Lambda(M-n).
$$

全负取反。故包含全正的类若统一取得 $o(M)$，就已给出逐偶数的绝对精度 Goldbach 渐近。在一般偶数上不能把 $o(\mathfrak S M)$ 和 $o(M)$ 混用。只求某一条谱方向不会自动给出常数情形。

同篇换序给更有用的正面部分。对任意 $A,C$，存在 $B=B(A,C)$，当 $Y=\sqrt M L^B$，

$$
\sup_{|a|\le1,\ {\rm Var}_{r\ge Y}a\le L^C}
 \left|\sum_{r\ge Y} a_r F_r\right|\ll_{A,C}M/L^A. \tag{1}
$$

因为每个尾部 $r\ge Y'\ge Y$ 的实际模数为 $d<M/Y'\le\sqrt M/L^B$，先用该篇逐截点界，再作 Abel 求和。故任意多对数个跳点的符号和、系数绝对和与频率均至多固定对数幂的有限相位组合，在这段都满足目标。读数可依赖真表，变差限制不能删。

[长窗口篇](CROSS-PAIR-TAIL-WINDOWS.md)另给无符号总量的例外集估计。在 $[X,2X]$ 内任意长度 $H\ge X^{7/9+\epsilon}$ 的窗口，除 $O_{A,B,\epsilon}(H/\log^B X)$ 个偶数外，**同一批**目标对所有 $|a_r|\le1$ 有 $|\sum a_r F_r|\le X/\log^A X$。这没有排除指定的 $4^k$ 例外。

## 2. 任意预定跳点的代价及相位逼近

写 $\mathcal M(U)=\sum_{r\in U}|F_r|$。由[远距离篇式 (2)](CROSS-PAIR-2-FAR.md)，

$$
\mathcal M(U)\ll M\sum_{r\in U}\frac{\log r}{\varphi(r)}
 \ll M L\log(2L)\sum_{r\in U}\frac1r. \tag{2}
$$

也可用同篇式 (1) 中 $U$ 的远项平方和。若在一批行上改变预测符号，最坏分差至多 $2\mathcal M(U)$。这是按真行质量计算的损失，允许两个预测器互相依赖。特别地 $E\ll ML^2$，用 $\sum_{r\le X}1/\varphi(r)\ll\log(2X)$。

**阶梯逼近定理。** 设 $\tau_r\in\{-1,1\}$ 的实际相邻跳点数为 $J\le L^C$。任给 $A$，只用跳点就能构造

$$
P_\tau(r)=\sum_{|n|\le L^{O_{A,C}(1)}} b_n e^{i\pi n\log r/L},\qquad
 \sum |b_n|\ll_{A,C}1+\sqrt J\log(2L),\qquad
 \sum_r|\tau_r-P_\tau(r)|\,|F_r|\ll_{A,C}M/L^A. \tag{3}
$$

把 $\tau$ 在 $\log r$ 轴上延为阶梯，在 $\log(r+1/2)$ 跳变，两侧常数延至 $0,L$，镜像反射后作周期 $2L$ 延拓。用半径 $h=L^{-A-C-4}$ 的光滑非负单位核作卷积。只在跳点的 $h$ 邻域内有误差。若一个邻域遇整数采样，必有 $r+1/2\gg 1/h$，且邻域中整数倒数和 $\ll h$。故由 (2) 平滑代价 $\ll M L\log(2L)Jh$。这个半整数放置也处理了最小几行。

缩放至单位圆，阶梯的系数 $c_n$ 满足 $|c_n|\ll J/|n|$。将阶梯平移 $1/(3N)$，差的平方积分 $\ll J/N$，而 $N\le|n|<2N$ 上乘子模有正常数下界。由 Parseval 及柯西，每个二进频带的系数绝对和 $\ll\sqrt J$。平滑乘子模至多 1，高频端又 $\ll_j (L/(h|n|))^j$。截在 $\lceil(L/h)^2\rceil$，选足够大的固定 $j$，剩余一致误差 $\ll L^{-A-3}$，由 $E\ll ML^2$ 得 (3)。

**可得的逐点大小。** 记 $Z(t)=\sum F_r e^{it\log r/L}$。项目同期[乘性相位上界](../assets/MOBIUS-PHASE-ENVELOPE.md)式 (1) 取空素数集、全区间，在其纸面引理下有

$$
|Z(t)|\ll_\eta \mathfrak S M(1+\min(|t|,L))^{4/\pi}(1+|t|/L)^\eta .
$$

这里用到的是 $n=rd$ 全部素因子的联合观测。补全的乘性核为
$\sum_{d\mid n}\mu(d)(n/d)^z=n^z\prod_{p\mid n}(1-p^{-z})$，再求导并扣小 $d$。全区间、无分组的情形满足该篇条件，固定的 $\eta>0$ 可任取。结合 (3)，对任意固定 $\epsilon>0$，

$$
|S(\tau,\Lambda)|\ll_{C,\epsilon}\mathfrak S M(1+\sqrt J)L^{4/\pi+\epsilon}. \tag{4}
$$

这一推论沿用上述项目论文的乘性筛，仍待独立核验。与 $ML^2$ 取小，在 $J\le L^{4-8/\pi-\delta}$ 时有对数幂节省。对有界归一化频率 $t$ 直接用 $O(\mathfrak S M)$。由该篇复参数式 (2) 和 Cauchy 导数界，固定紧集内 $|Z(t)-Z(0)|\ll\mathfrak S M |t|$。因此一个确有 $o(M)$ 的全程相位族是 $\sum b_jZ(t_j)$，其中 $\sum b_j=0$、$|t_j|\le 1$、$\mathfrak S\sum |b_j t_j|=o(1)$。这类组合只利用近重合的相位，不能逼近任意单位符号。

## 3. 大筛在这里能排除哪些频率

不使用 (4)。对 $2\le Y\le R$，实际频率 $t$ 取任意长度 $B\ge L$ 的区间 $\mathcal I$，每个 $M$ 有

$$
\frac1B\int_{\mathcal I}\left|\sum_{r\ge Y}F_r r^{it}\right|^2dt
 \ll M^2\left(\frac{\log^2(2Y)}Y+\frac{L^3}{B}\right). \tag{5}
$$

用平移伸缩后的光滑非负函数覆盖频段，除以 $B$ 后的核为 $O((1+B|\log(r/s)|)^{-4})$。不相近的 $s/r\notin[1/2,2]$ 总计 $\ll E^2/B^4$。对 $r\asymp X,\ s/r\in[1/2,2]$，每行核绝对和 $\ll1+X/B$。用 $2|F_rF_s|\le |F_r|^2+|F_s|^2$，以及 (2) 给出的 $\sum_{r\asymp X}|F_r|^2\ll M^2\log^2(2X)/X$。从 $Y$ 起二进求和给 (5)。

当 $Y\to\infty,\ B/L^3\to\infty$ 时，除相对测度趋零的一批频率外，尾和为 $o(M)$。这对每个偶数都成立，例外的是频率。谱选择可正好落入例外集，低行也仍在。若相位直接保留固定频率，则 (5) 不能单独给出点值界。

## 4. 谱符号的可逼近部分

写 $P,\Delta,b_M$ 如谱篇，$x=M/r$，定义

$$
q(r)=\frac{b_M}{x}\sum_{D<d<x}\mu(d)(1-d/x),\qquad
 \sigma_r=\operatorname{sign}_+ F_r(\Lambda_T).
$$

由谱篇 (4)(5)，

$$
\sum_r\left|F_r(\Lambda_T)-\frac{M\log r}r q(r)\right|
 \ll K\sqrt{M(1+T)}L^{5/2}+1, \tag{6}
$$

$K$ 为单位带质量上界。对预测分值的变化，按 (2) 控制每个错号行的真质量，再除以该行预测分值的下界。于是对任意 $\delta>0$，

$$
\sum_{\sigma_r\ne\operatorname{sign}_+q(r)} |F_r|
 \le \mathcal M(\{|q|\le\delta\})
 +O\!\left(\frac{\log(2L)}{\delta}
       (K\sqrt{M(1+T)}L^{5/2}+1)\right). \tag{7}
$$

特别是 $T=M^\alpha,\ \delta=M^{-\beta}$，$0<\beta<(1-\alpha)/2$ 时第二项为 $o(M)$。

还可给一个确定的复杂度与阈值关系。以 $t=\log r$ 为横轴，$q$ 在 $d=x$ 处连续，因为新进入的项取值零。每个长度 $h\le1$ 的区间内，导数的总变差 $\ll h+1/D$。确实，区间内无跳部分的二阶导数绝对值 $\ll1$，因为每个活动项为 $O(1/x)$ 及其两阶导数同阶。过 $x=d$ 的导数跳跃 $\ll 1/d$，累加得上述界。因此网格线性插值 $q_h$ 有

$$
\|q-q_h\|_\infty\ll h(h+1/D).
$$

取 $h=c\sqrt\delta$，$D^{-2}\le\delta\le1$，常数 $c$ 足够小，插值误差 $\le\delta/2$。$\operatorname{sign}_+q_h$ 至多 $O(1+L/\sqrt\delta)$ 个跳点，并满足把 (7) 左侧换成与此阶梯错配后的同一上界。**不能据此宣称多对数复杂度**。若 $\delta$ 为固定对数负幂，Möbius 素数定理反而给 $\max|q|\ll_N L^{-N}$ 对每个 $N$，于是小值带覆盖全部行。

真正可用的有限判据是直接拿先定的谱区间生成 $\sigma$ 和块常数近似 $\tau$，把所有错配和不确定行记入 $U$。若独立得到 $\sum_{U}\log r/\varphi(r)=o(1)$，或[远距离篇](CROSS-PAIR-2-FAR.md)式 (1) 右边为 $o(M)$，则 $S(\sigma)=S(\tau)+o(M)$。可在每块按已知价格 $\log r/\varphi(r)$ 加权多数决定常符号，以最小化 (2) 的错配上界。按预测分值累加决定常符号是另一种规则，见[计算篇](CROSS-PAIR-2-LOCAL.md)。目前对真实谱尚无逐偶数的错配保证。

## 5. 哪一个算术和必须继续估计

[双线性篇](CROSS-PAIR-2-TYPE-II.md)把任意 $|\sigma_r|\le1$ 的全部 I 型部分逐行消掉，保留一个显式的 II 型相关和，差有任意对数节省。若只想证明指定谱的 $S=o(M)$，只剩该有符号和的 $o(M)$ 估计，毋须先证 (7) 的小值带估计。若走阶梯路线，则要兼顾错配和低行的有符号余项。(3) 只是函数逼近，不能抵消 (1) 之外的常数障碍。

要通过符号间接推出 C0001，还需在 $E\ge\varepsilon M$ 时独立证明 $p\ge1/2+\eta_\varepsilon$，再用 $S=(2p-1)E$。谱和 $\mu,\Lambda$ 可来自同一份输入。所有正面估计都没有使用它们相互独立，也没有把 C0003 当作已证。
