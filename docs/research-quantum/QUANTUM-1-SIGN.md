# 方向一 · 从谱读数到一比特的精度预算

整理　**Le Cao**　·　[首页](../../README.md) · [总索引](../README.md) · [素数分拆、量子方法与筛法](../contents/research-quantum.md)

2026-12-17 · [谱输入与反演](PHASE-1-WEIL.md) · [低精度障碍](PHASE-1-LOWPASS.md) · [本机检查](PHASE-1-VERIFY.md)

本篇给定局部正定性。第一节是确定性稳定界，第二节是理想受控演化及可制备探针条件下的抽样上界。实验走[确定性的矩外包](PHASE-1-ENCLOSURE.md)，没有在量子设备上运行。

## 1. 谱清单有误时

取 $y=M-rd$，只计 $y\ge2$，记

$$
W_r=\frac{\log r}{M}\sum_{d\in I_r,\, y\ge2}|\mu(d)|\sqrt y,\qquad
 q_r(t)=\frac{\log r}{M}\sum_{d\in I_r,\, y\ge2}\mu(d)\sqrt y\, f_y(t).
$$

则 $F_r(\Lambda_T)=F_r(P)-\int_{[-T,T]}q_r\,d\nu_\theta$。$|q_r|\le W_r$，$\operatorname{Lip}(q_r)\le K W_r$，$K=a+1/4$。若 $W_r=0$，真行和预测行均为零，直接给 $+1$。

把真清单与近似清单在窗内能匹配的项配对。真权和 $B$、对应位置误差 $\le h$、权重绝对误差总和 $\le e_b$，未匹配项两边权重的绝对和 $\le u$。截断归属不明的点要把整个可能质量付入 $u$，除非另有联合证书。若解析项、行合并和函数计算另有总误差 $\eta_r$，逐项先改位置后改权重即得

$$
|\widetilde F_r-F_r(\Lambda_T)|\le H_r^{\rm err}
   =\eta_r+ W_r(e_b+KBh+u). \tag{1}
$$

核对角值 $J$ 本身若相对误差 $\le e<1$，则反演的权重误差 $\le b e/(1-e)$。若有 $N$ 个谱点且每点绝对权误差不超过 $\eta$，可取 $e_b=N\eta$。存储网格步长 $h,\eta$ 并带端点保证时，每坐标对可用
$O(1+\log_2(1+T/h)+\log_2(1+\log(2+T)/\eta))$ 位，由[单位带质量](PHASE-1-LOWPASS.md)控制单权。完整性、近截止处的比较、离散化和求根误差另付。RH 下 $\pi$ 正谱点数至多同高度的不同正纵坐标数，交错给其他相位全窗至多多一个，故 $N=O((1+T)\log(2+T))$。仅有单位带质量不限制极小权的点数。

令 $\mathcal U=\{r:|\widetilde F_r|\le H_r^{\rm err}\}$，可删去已证恰为零的行。其余行的符号确定。真行作为评分权，任何两种相容读出的差满足

$$
|\Delta S|\le2\sum_{r\in\mathcal U}|F_r|,\qquad
 |\Delta p|\le\sum_{r\in\mathcal U}|F_r|/E\quad(E>0).
$$

若未见真值，要用 $\log r\,L\sum_{d\in I_r,y\ge2}|\mu(d)|$ 等上盖。相对于已定部分的 $S$ 中心，区间半径是未定质量的一倍。另有相对真符号的错判质量 $\le\mathcal E_T+\sum H_r^{\rm err}$，因为错号时 $|F_r|\le|F_r-\widetilde F_r|$。前一个界控制数值实施，后一个界还需算术精度。

对于 $M=1024$ 的 $\sqrt M$ 窗，证书给出 $\min_{W_r>0}|F_r(\Lambda_T)|/W_r>0.0287$。因此若另加的 (1) 误差在每个有效行均 $<0.0287W_r$，符号仍不变。$4096$ 的同一保证只在这里取 $0.000094$。这些数依赖逐例余量。

## 2. QPE 实际测到什么

给定 $D_{a,\theta}$ 在 **Weil 内积** 下的可控酉演化。令 $B_0=4(T+1)$，取 $g$ 为两个 $[-1/(2B_0),1/(2B_0)]$ 上均匀概率密度的卷积。$\widehat g(t)=\operatorname{sinc}^2(t/(2B_0))$。支撑宽度保证 $g*\widetilde g$ 避开所有素数幂平移，故

$$
Z=Q_a(g,g)=A(g*\widetilde g)=\int w(t)d\nu_\theta(t),
 \quad w(t)=\operatorname{sinc}^4(t/(2B_0)),\qquad
 0<Z\ll B_0\log(2+B_0).
$$

最后用单位带质量及 $w(t)\le\min(1,(2B_0/|t|)^4)$ 求和。$Z$ 可由解析积分求出，在硬件中制备 $g/\sqrt Z$ 的成本仍须给出。

由正交展开，理想相位估计读到 $\lambda$ 的概率为 $b_\lambda w(\lambda)/Z$。对于每一行的目标谱积分，若可准确读数，使用

$$
X_r(t)=\mathbf1_{|t|\le T}\frac{q_r(t)}{W_r w(t)},\qquad
 \int_{[-T,T]}q_r d\nu_\theta=W_r Z\,\mathbb E X_r.
$$

在 $|t|\le T+1$ 有 $w>1/2$、$|w'|\le 2/B_0$，故 $|X_r|\le2$，去掉跳跃后的内段 Lipschitz 常数 $\le 2K+8/B_0$。独立重制探针并测量 $n\ge 8\epsilon^{-2}\log(2R/\beta)$ 次，由 Hoeffding 和并集界，以概率至少 $1-\beta$ 全部有效行的经验均值同时误差 $\le\epsilon$。同一批频率可以复用。仍要经典计算每次所有需要的 $q_r$，朴素合计每频率 $O(M\log M)$ 个格，另计有限位运算。抽样造成的行误差为 $W_r Z\epsilon$。例如目标为 $\delta W_r$，不能把 $\epsilon$ 直接置成 $\delta$。

### 周期别名、截止点和测量误差

取 $P_0\ge 4(T+1)$，QPE 用 $U=\exp(2\pi i D_{a,\theta}/P_0)$，输出折回 $[-P_0/2,P_0/2)$。设对每个本征态，圆周读数误差大于 $0<h\le1$ 的概率不超过 $\beta_0$。初态、演化和读出偏差使单次经典分布另有总变差 $\le e_{\rm tv}$，$\widetilde Z$ 的绝对误差 $\le e_Z$。定义

$$
A_h=\nu_\theta\{t:||t|-T|\le h\},\quad
 R_{\rm alias}=\int_{|t|>P_0/2} w(t)d\nu_\theta(t)
 \ll B_0^4\log(2+P_0)/P_0^3.
$$

宽度 $h$ 的周期接缝远离保留窗。混合态按本征值分解后，分别对好事件、跨截止点、别名、失败事件和分布差估计，所有行的附加误差除以 $W_r$ 至多

$$
Z\big(\epsilon+(2K+8/B_0)h+4\beta_0+4e_{\rm tv}\big)
       +4 A_h+4R_{\rm alias}+2e_Z . \tag{2}
$$

浮点算术另付。假设各次重制独立，系统误差可同向。若每次有制备迹距离 $\zeta$ 和一串门的算子范数误差 $\zeta_j$，可用 $\zeta+\sum_j\zeta_j$ 上界相应总变差。硬截止无谱隙时，即使 $h\to0$，$A_h$ 也可能含端点原子。不能用平滑滤波的稳定性代替该项。

单次 QPE 以受控 $U^{\pm1}$ 为单位计 $O((P_0/h)\log(1/\beta_0))$，可用标准相位估计加圆周置信放大，参见[相位估计查询界](https://arxiv.org/abs/2305.04908)。若单独计演化时间，则每次 $O(h^{-1}\log(1/\beta_0))$。总计还乘探针次数。要改用[相干振幅估计](https://arxiv.org/abs/quant-ph/0005055)，需可逆制备、受控函数旋转及其反算，单行期望精度 $\epsilon$ 的标准版本可用 $O(1/\epsilon)$ 次整套调用达到常数成功率，不能直接继承同一批经典样本的全行保证。QSP 或 QSVT 也要给定可实现的编码和缩放，直接对单个归一行值作多项式判符号的限制见[低频篇 §4](PHASE-1-LOWPASS.md)。

**结论。** 自伴性给实相位，Weil 内积给谱权重，近截止处的权重和别名决定测量精度。缺少无循环的算子模拟、有效态制备和稳定余量之前，这些是条件成本。没有从一比特输出推得量子加速。
