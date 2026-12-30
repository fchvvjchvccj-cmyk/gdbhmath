# 两种复读数、最优恢复与共同误差

整理　**Le Cao**　·　[首页](../../README.md) · [总索引](../README.md) · [几何恢复、观测与容量](../contents/research-geometry.md)

[索引](README.md) · [原两档模型](../research-quantum/PHASES.md) · [原联合相位](../research-quantum/CROSS-PAIR-METHODS.md) · [整数噪声阈值](HIGHER.md)

## 1. 统一式的独立核对

设 $u=e^{i\theta},0<\theta<\pi,\ r_\theta=|1-u|^2=2(1-\cos\theta)$。本篇 $P$ 可取子集素数数或完整集合的 $G$。令 $T$ 在 $[\sqrt{M/z},\sqrt{M/2})$。两档相位指数

$$
m_T=\Omega(q)+\sum_{\ell>T}\nu_\ell(q)
$$

计重数。素数给 2，二因子至少有一个因子大于 $T$，三因子最多一个大于 $T$，四因子均 $< M/z^3\le T$。故合数只给 3 或 4。$D_T$ 数指数 4。旋转后的和为

$$
Z_\theta=\sum u^{m_T-3}=u^{-1}P+(S-P-D_T)+uD_T.
$$

于是

$$
Y_1=S-Z_\theta=(1-\bar u)P+(1-u)D_T
 =r_\theta P+(1-u)(D_T-P).
$$

此处用了 $(1-\bar u)+(1-u)=r_\theta$。$Z_\theta$ 的虚部为 $\sin\theta(D_T-P)$，符号在取 $S-Z_\theta$ 时翻转。

联合模型 $x,y$ 数不同可见底数。$xy>0$ 只能取 $(1,1),(1,2),(2,1)$，因为 $zK>D$、$KD<M/2$，四因子不跨 $K$。设对应总数 $m_{11},m_{12},m_{21}$，$m=m_{12}+m_{21}$。则 $T_\times=m_{11}+2m$，

$$
\begin{aligned}
 C(u,u)&=\sum_q(1-u^x)(1-u^y)
 =(1-u)^2[m_{11}+(1+u)m],\\
 Y_2&=-\bar u C(u,u)=r_\theta T_\times+(1-u)(-r_\theta m).
 \end{aligned}
$$

恒等式 $-\bar u(1-u)^2=r_\theta$ 保持误差圆盘半径。第二个干扰系数随角度变，多个角度共用的是 $m$。

两者均为 $Y=r_\theta\tau+(1-u)\nu$，$\nu$ 实。因 $e^{-i\theta/2}(1-u)=-2i\sin(\theta/2)$，

$$
\boxed{\Re(e^{-i\theta/2}Y)=d_\theta\tau,\qquad
 d_\theta=4\sin^2(\theta/2)\cos(\theta/2).} \tag{1}
$$

目标轴和干扰直线的锐夹角为 $\pi/2-\theta/2$。有效增益等于目标列长度乘此角的正弦。$d_\theta^2=2(1-\cos\theta)^2(1+\cos\theta)$。两个原公式完全相同，已知精确 $S$ 且误差计在 $Z$、$C$ 各自整体上时成立。

## 2. 一般有界误差定理

把复数按实部、虚部堆叠为实列。给定

$$
y=a\tau+Bv+e,\qquad e\in E,
$$

$E$ 为已知紧凸中心对称集，实参数任意。若 $a\in\operatorname{im}B$ 则不可识别。否则任意估计器的全局最小最坏绝对误差为

$$
\boxed{\mathcal R=\min_{\lambda^\top a=1,\ B^\top\lambda=0}h_E(\lambda)
 =\max\{t\ge0:\exists v,\ ta+Bv\in E\}.} \tag{2}
$$

证明为将 $E$ 正交投影到 $(\operatorname{im}B)^\perp$，记为 $E'$，目标列投影为 $a'$。若 $a'$ 在 $E'$ 的张成空间外，可用无误差坐标精确读取。否则沿 $a'$ 的最远交点有相对支撑超平面，原点在相对内部，可归一到 $\lambda^\top a'=1$，零集情形直接处理。这给等号及线性上界。下界取参数 $(t,v)$ 和 $(-t,-v)$，误差反向，报告均为零。带有限先验时，若两端可平移进内部仍取等，否则只保留上界。

* $E=\eta B_2$ 给 $\eta/\|\Pi_{B^\perp}a\|_2$。单个复数若有两个实线性无关的干扰方向就无法消掉。一般地要 $\operatorname{rank}[B,a]=\operatorname{rank}B+1$。
* $E=\{\Sigma^{1/2}z:\|z\|_2\le\eta\}$ 且 $\Sigma>0$，先用 $\Sigma^{-1/2}$ 同时变换两种列。奇异情况直接用 (2)。统计模型中中心噪声协方差为 $\Sigma$ 时，最小方差线性无偏估计也最小化 $\lambda^\top\Sigma\lambda$。概率置信度还需相应分布或尾界。
* 独立给界的多个圆盘取 $\sum_j\eta_j|\lambda_j|$，$\lambda_j$ 表示二维系数。右端等价于在干扰空间中最小化 $\max_j |a_j+B_jv|/\eta_j$ 再取倒数，是有限 Chebyshev 逼近。球形总预算改为平方和。误差逐项有界与随机独立含义不同。
* 逼近模型外还有成本。若角度的圆盘半径为 $\eta(\theta)>0$，单角优化 $\eta/d_\theta$，内部驻点满足 $(\log\eta)'=\cot(\theta/2)-\tfrac12\tan(\theta/2)$，还须比较端点和所有驻点。若同方差独立重复，单位时间代价 $c(\theta)$，总时间固定，连续分配近似下单角优化 $\sigma(\theta)\sqrt{c(\theta)}/d_\theta$。例如 $\eta\propto\sin(\theta/2)$ 时最佳为 $\pi/2$。

## 3. 多角真的有用吗

令 $t=\cos(\theta/2)$，$4t(1-t^2)$ 在 $t=1/\sqrt3$ 唯一最大。$\cos\theta_*=-1/3$，$d_*=8/(3\sqrt3)$，最小单角误差 $3\sqrt3\,\eta/8$。相对三次根的 $2\eta/3$，减少比例 $1-9\sqrt3/16$，约 $2.57\%$。与原有最优角相比减少为零。

对每角同半径、可任意联合选误差的模型，以下向量给出了两个不同的同时下界。把目标增量归一为 1。

1. 两档取 $\Delta D_T=-1/3$，$\Delta(S-P-D_T)=-2/3$。对 $x=\cos\theta$，$|\Delta Z_\theta|^2=64/27-(4/3)(x+1/3)^2$。这是原相位篇的对偶方向。若另变切点，要求有三类对所有切点都稳定的行，不能默认完整真实数据可任意扰动。
2. **联合观测取 $\Delta m=1/2,\ \Delta m_{11}=0$。** 此时 $|\Delta Y_2|=r_\theta |1+u|/2=d_\theta$。任意单角反演必须支付 $\eta/d_\theta$，而这一个扰动同时在每角取到相应的最小信号。只增加 $m_{12}$ 即可做到，若还固定 $S$，从 $xy=0$ 的余类扣相同质量。需要有足够的内点余量。

把方向乘 $\eta/d_*$ 后在可行中心两边加减，所有角度都可同时报中心，计数差为 $2\eta/d_*$。所以即使自适应地获得全部**对角**角度，实权模型也不能再改善。第二项更强，任给各角半径 $\eta_j>0$，联合模型精确半径就是 $\min_j\eta_j/d_j$。对加权总球 $\sum |\epsilon_j/\eta_j|^2\le1$，第二项精确半径为 $(\sum d_j^2/\eta_j^2)^{-1/2}$，由投影读数的逆方差型加权和同一扰动匹配。这里没有额外精确 $F$ 或异角 $C(u,v)$。

## 4. 共享算术误差的准确代价

两个目标不同。令 $L_0=\mathcal L-T_\times$，另有独立可证 $l\le R=B+C+J\le h$。取 $R_0=(h+l)/2,\ r_0=(h-l)/2$。以 (1) 的逆投影记作 $p_\theta$，已知 $S,L_0$ 时

$$
A_1=p_\theta(\widehat Y_1),\qquad
 A_2=L_0+p_\theta(\widehat Y_2)+R_0.
$$

无读数误差时分别等于 $P$ 和 $P+R_0-R$。令投影后的两项读数误差为 $(e_1,e_2)\in E$，允许共享，区间余项与 $E$ 取笛卡尔积。只使用这两份实数且 $P$ 无界时，

$$
\boxed{\min_{a\in\mathbb R} h_E(a,1-a)+|1-a|r_0} \tag{3}
$$

是精确最坏半径，取 $aA_1+(1-a)A_2$ 实现。这是 (2) 用目标列 $(1,1)$、误差集 $E+\{0\}\times[-r_0,r_0]$ 的情形。若联合误差另有限制，用实际联合集的支撑函数。若 $\widehat S,\widehat L_0$ 也有误差，先将其经系数加入 $E$。不能漏掉 $S$ 在两份表达式中可能重复出现的偏差。

* 两个任意盒误差，最优半径为 $\min(\eta_1,\eta_2+r_0)$。相同加性公共偏差沿 $(1,1)$，无论怎样组合都保留。
* 投影后为 $(\xi,-\xi)+(n_1,n_2)$，$|\xi|\le b,|n_j|\le e$，预算可独立取满。最优半径为 $e+\min(b,r_0/2)$，平均消去公共项。故 $r_0<2b$ 时严格改善。若另有 $R$ 的精确值且 $e=0$，恢复误差为零，但估计 $R$ 的成本不能略去。
* **从原始复数出发的可检验模型。** 设 $\widehat Z=Z+\xi+n_1,\ \widehat C=C+\xi+n_2$，$|\xi|\le b, |n_j|\le e$。共同误差在这两个原始坐标同号，逆投影后却分别乘 $-e^{-i\theta/2}/d_\theta$ 与 $-e^{-3i\theta/2}/d_\theta$ 再取实部。式 (3) 化为

$$
\min_a \frac{b\sqrt{1-2a(1-a)(1-\cos\theta)}
           +e(|a|+|1-a|)}{d_\theta}+|1-a|r_0.
$$

当 $r_0=0$，平均最优。$\theta_*$ 下公共部分变为原来的 $1/\sqrt3$，减少约 $42.26\%$。$r_0>0$ 时平均比两者中较优者严格好的充分条件是 $r_0/2<(1-1/\sqrt3)b/d_*$。若 $e=r_0=0$，联合最优半径为 $b/[4\sin^2(\theta/2)]$，开区间下确界在趋向 $\pi$ 时取得极限，$\pi$ 本身单角退化。另一种精确抵消用不同角 $\theta_1,\theta_2$ 满足 $3\theta_2-\theta_1=2\pi$，权重 $a=d_1/(d_1+d_2)$，则两条公共复系数相反且等长。应再付 $2e/(d_1+d_2)+(1-a)r_0$。

**可用性检验。** 真实误差若来自同一批行的权偏差 $\xi_q$，共有的原始复误差假设不自动成立。逐行代入会发现精确投影第一份的变化是 $\sum g_q\xi_q$，第二份若连所有修正也一起扰动则相同。仅扰动素数行就说明同向目标误差无法抵消。若只算第二份的下界，差别集中在修正项。必须从独立估计推出误差系数或差分界。目前没有证明真实解析误差满足上述有利结构。

**同一反射权下可以证明的部分。** 对照[量子方向第二轮式 (8)](../research-quantum/PHASE-INTERFERENCE.md)，取 $\Delta(v)=\sum_{\mathcal Q}(\mathbf1_{\mathbb P}(M-q)-\rho/L)v(q)$，$\rho=\mathfrak S(M)$。再对等分 $k\le L^a$ 段的两个投影作差并减去低模数项，所得恰为 $\Delta(P_{\rm row}-\ell_{\rm loc})$，这里 $P_{\rm row}$ 是素数指示函数。由[局部矩的单侧式](LOCAL-MOMENTS.md)，若再扣去同一反射权下的逐行 $\binom{s_j}2-\binom{s_j}3$，则误差恰为 $\Delta(\mathbf1_{s_j=4})$。其绝对值逐点 $\ll_a U/(kL)^3$，因为真实端点上界和一般域上界乘 $\rho/L$ 均为此阶，$U=(M/\varphi(M))M/L^2$。这是付出新增统计后的差分界，仍含另一个投影和新矩的误差，未单独估出 $\Delta(P_{\rm row})$。
