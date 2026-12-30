# 第五轮 · 高模数偏差的合数谱投影

整理　**Le Cao**　·　[首页](../../README.md) · [总索引](../README.md) · [素数分拆、量子方法与筛法](../contents/research-quantum.md)

2026-12-16 · [索引](README.md) · [高模数及筛常数](PHASE-MOBIUS.md) · [奇特征投影与显式公式](PHASE-ZERO-PROJECTION.md) · [查询成本](QUANTUM-SPECTRAL.md)

本篇给出两条不同的谱转换。第一条用反射素数求原参考波，第二条把 $\mathcal D^*$ 转到反射**粗糙合数**。第二条可以不读任何目标素数对。它要付同模奇特征、余因子和以及零点的联合估计成本。本文为纸面推导，未证明新混合矩满足所需单侧上界。

## 1. 记号及两个归一化

沿用[截断篇](PHASE-MOBIUS.md)的 $M,L,I,n,w_0=M^{1/8},Q_0,b_1,b_4,b,b^\circ,\Delta,C,L_0$。$C(n)$ 为粗糙合数位，和零点二阶矩 $C_{w,T}$ 分开。用[奇特征篇](PHASE-ZERO-PROJECTION.md)的 $\mathcal F_\chi,\mathbb E_-,P_\chi,F_a,Z_\chi^\natural$。下文

$$
U_\chi(c)=L\mathcal F_\chi(c),\qquad
 \tau_b=L^2T_b/M=(.10(1+3\kappa_4)+o(1))\rho(M).
$$

$U_\chi$ 在 $q$ 端的输入均不带反射端素性。$\|U(c)\|_{2,-}\ll\sqrt L$ 对 $b,b_1,b_4,b^\circ$ 及其固定线性组合成立，由右半段正交及 $\sum |c|^2\ll M/L$ 得到。后式对模板也成立，因为 $\|b^\circ\|_\infty\ll(\log L)^2/L$。

给定精度指数 $A>1$，取 $\delta=L^{-A-5}$，用奇特征篇的右平台 $h$ 和去对数的 $a_R,a_L$，令 $Z_R,Z_L$ 为相应零点和。以下误差限精确特征平均和准确的截止内零点。**无条件版本**保留 $\Re\rho$，取 $T=\delta^{-1}L^3$。**奇族 GRH 版本**只用 $\gamma$，取 $T=C_A\delta^{-1}(\log L)^2$，常数足够大。不假定 PC。$\zeta$ 的 RH 单独不能替代奇族 GRH。

## 2. 原参考波的直接投影

由左右无对角正交，

$$
\boxed{\quad
 \frac{L^2}{M}\mathcal H_1
  =\Re\mathbb E_- U_\chi(b)\overline{Z_L}
  =\Re\mathbb E_-(-Z_R+3U_\chi(b_4))\overline{Z_L}
  \quad\text{均至误差 }O_A(L^{-A}).\quad}\tag{1}
$$

第一式在 $n=M-q$ 端用 $\Lambda(n)L/\log n$，奇特征投影先给负号，显式公式再给负号。对真素数 $n\in(.30M,.40M]$，若 $(M,n)>1$ 则 $q$ 被 $n$ 整除，$q/n\in[1.5,7/3)$ 只能为 2，违背 $q$ 粗糙。高次幂、平台过渡和第四轮近似的误差合计
$O(L^2/\sqrt M+L^2\delta+L^2/M+\rho M^{-.06})$。第二式将 $U(b_1)$ 换成 $-Z_R$。在反射积中，平台过渡行仍只付长度乘 $L^2/M$。非本原欧拉项及零点尾部按奇特征篇式 (2)–(6) 支付。三因子在 (1) 中完全没有出现。

## 3. 只用反射合数的余因子和

令 $\psi(t)$ 为从 $t=1$ 到 $1+\delta$ 平滑递增的阶跃，区间外取 0 或 1，按奇特征篇式 (4) 构造。取

$$
\mathcal K=\{k:w_0\le k\le .40M/w_0,\ P^-(k)\ge w_0,\ (k,M)=1\},
 \quad X_k=M/k,\qquad
 a_k(u)=a_L(u)\psi(X_ku/w_0).
$$

此处 $k$ 为**余因子**，不代表第四轮的小因子重数。$\psi$ 若在支撑中有变化，$X_k/w_0$ 在固定有界区间，所以各 $a_k$ 满足一致的导数界 (4)。定义

$$
V_\chi=\sum_{k\in\mathcal K}\frac{\chi(k)}{\sqrt k}P_\chi(X_k,a_k),
 \qquad
 Z_{C,\chi}=\sum_{k\in\mathcal K}\frac{\chi(k)}{\sqrt k}
                           Z_\chi^\natural(X_k,a_k;T).\tag{2}
$$

每个特征只需同一诱导函数的一份零点表。更明确地，令 $s_\rho=\rho_\chi-1/2$，则

$$
Z_{C,\chi}=\sum_{|\gamma|\le T} M^{s_\rho}
    \sum_{k\in\mathcal K}
         \frac{\chi(k)}{k^{1/2+s_\rho}}F_{a_k}(s_\rho).
$$

这保留了余因子相位 $k^{-i\gamma}$。不能用无标签的零点二阶矩替换内和。

**定理。** 按第 1 节取 $T$ 时，

$$
\boxed{\quad
 \frac{L^2}{M}(\mathcal D^*+\Delta L_0)
  =\Re\mathbb E_- U_\chi(b-b^\circ)\overline{Z_{C,\chi}}+O_A(L^{-A}).
 \quad}\tag{3}
$$

其中 $\Delta L_0$ 指对截断算术函数 $L_0(n)$ 求差，正号由 $\mathcal D^*=\Delta C-\Delta L_0$ 决定。若一开始按精度选 $K$ 足够大，$\Delta L_0$ 可吸收。已固定 $K$ 时保留该项。还有下式

$$
\frac{L^2}{M}(\mathcal D^*+\Delta L_0)
  = \Re\mathbb E_-(-Z_R+3U_\chi(b_4)-U_\chi(b^\circ))
                    \overline{Z_{C,\chi}}+O_A(L^{-A}).\tag{4}
$$

因此在已能支付低段误差时，把 (3) 的混合矩上控到 $.90133\,\tau_b$ 足以达到 $\mathcal H_1>V/700$。这两条上控目前均为待证条件。

**证明的算术部分。** 对单位 $n\in(.30M,.40M]$，

$$
V_\chi=\mathcal F_\chi(Lv),\qquad
 v(n)=\frac{h(1-n/M)}{\log n}
        \sum_{\substack{kp^j=n\\ k\in\mathcal K}}\log p\,\psi(p^j/w_0).
$$

在其他位置设 $v=0$。由 $\sum_{d\mid n}\Lambda(d)=\log n$ 得 $0\le v\le1$。素数行不可能有此分解，因 $k\ge w_0$。对平台内部的平方自由粗糙合数，若各底数都 $\ge(1+\delta)w_0$，每个底数恰给一次，$v=1$。严格核对所有可能误差如下。

* 两个过渡边缘及端点共 $O(\delta M+1)$ 行。含 $[w_0,(1+\delta)w_0]$ 内底数的整数至多 $O(M(\delta+1/w_0))$。
* 粗糙重底共 $O(M/w_0)$ 行。非粗糙整数若仍有贡献，只能是某个 $p^j\ge w_0$、$j\ge2$ 假扮合法因子。对 $p\ge\sqrt{w_0}$ 从平方开始求几何级数，较小 $p$ 从第一项 $\ge w_0$ 开始。总行数 $\ll M/\sqrt{w_0}$。
* 真粗糙合数被非单位限制剔除时有 $p\mid M,\ p\ge w_0$ 整除 $n$，至多 $O(M/w_0)$ 行。

因此 $v$ 与 $C$ 的总绝对差 $\ll M(\delta+w_0^{-1/2})$。乘任意有界右列后按 $L^2/M$ 归一仍为 $O_A(L^{-A})$。由 (1) 所用的有限正交得

$$
\frac{L^2}{M}\Delta C=-\Re\mathbb E_- U_\chi(b-b^\circ)\overline{V_\chi}
                      +O_A(L^{-A}).
$$

换掉 $U_\chi(b_1)$ 时，可先在此有限式中用 $Lv(n)$ 的界支付平台及素数幂误差，避免用两个未知的近似误差相乘。$\|V\|_{2,-}\ll\sqrt L$，因为无预筛的粗糙合数数目 $\ll M/L$ 且上述差更小。第 4、5 节证明 $\|V+Z_C\|_{2,-}\ll_A L^{-A-1}$，完成 (3)、(4)。

## 4. 非本原特征的合并纠正

不能把每个 $X_k$ 上 $O(L/\sqrt{X_k})$ 的误差直接逐个绝对求和。由[显式公式 (2)](PHASE-ZERO-PROJECTION.md)分两部分。

**平凡零点。** 每个 $k$ 系数为 $O(k/M^{3/2})$，与特征无关。$k<M/2$，故在奇特征上正交，均方根 $\ll w_0^{-3/2}$。

**删去的欧拉因子。** 固定 $p\mid M$，写 $p^e\parallel M,\ M'=M/p^e$，以及 $t=p^j\ge w_0$。只对 $p\nmid d_\chi$ 有贡献，这些特征就是从模 $M'$ 诱导的奇特征，$\chi^*(p)$ 等于该模数特征在 $p$ 的取值。无此奇特征时直接为零。除去系数 $\log p$ 后，固定 $p,j$ 的整份修正为

$$
\mathbf1_{p\nmid d_\chi}\chi^*(p)^j M^{-1/2}
    \sum_{k\in\mathcal K,\ k\asymp M/t}\chi(k)a_k(kt/M).
$$

把模 $M'$ 的奇特征平方和放大到全部特征，按剩余类作柯西，每类至多 $O(1+M/(tM'))$ 项。归一均方至多

$$
\ll\frac{\varphi(M')}{\varphi(M)}
       \left(1+\frac{M}{tM'}\right)\frac1t
 \ll \frac1{tp^e}+\frac1{t^2}.
$$

这一步保留了**导子出现的比例**。对 $j$ 从第一项 $t\ge w_0$ 按几何级数求和，再用 $\sum_{p\mid M}\log p\le L$，均方根总损失 $\ll L/\sqrt{w_0}$。无论是否假定 GRH，此项都是幂次小量。

## 5. 余因子很多时仍可截在对数高度

**保留横坐标。** 对单份显式公式按[奇特征篇式 (4)](PHASE-ZERO-PROJECTION.md)逐个估，$T=\delta^{-1}L^3$ 给 $\exp(-cL^{3/2})$，乘 $\sqrt M$、余因子数及任意固定对数幂仍足够。

**奇族 GRH 下的压缩。** 设

$$
B_\chi(t)=\sum_{k\in\mathcal K}\chi(k) k^{-1/2-it}F_{a_k}(it).
$$

这里 $t$ 必须允许依赖 $\chi$。粗糙 $k$ 的倒数和 $O(1)$，因为 $\Omega(k)\le7$ 且 $\sum_{w_0\le p\le M}1/p=O(1)$。奇特征正交及 (4) 的导数界给

$$
\mathbb E_-|B_\chi(t)|^2\ll e^{-2c\sqrt{\delta|t|}},\qquad
 \mathbb E_-|B_\chi'(t)|^2\ll L^2 e^{-2c\sqrt{\delta|t|}}.
$$

在任意单位段 $J$，对 $|B|^2$ 取积分平均再加导数绝对积分，柯西得到

$$
\left\|\sup_{t\in J}|B_\chi(t)|\right\|_{2,-}
 \ll \sqrt L\,e^{-c\sqrt{\delta\,\operatorname{dist}(J,0)}} .
$$

于是可以在每个特征自己的零点上取样。利用每单位高度的零点数上界及 Minkowski 不等式，截断损失的均方根

$$
\ll\sqrt L\,(L+\log(2T/\delta))\delta^{-1}
             e^{-c'\sqrt{\delta T}}.\tag{5}
$$

这给第 1 节的较短高度。若只把固定 $t$ 的特征正交直接代入 $t=\gamma_\chi$，缺少上确界这一步，推导不成立。这个节省是**高度**的节省，计算 $B_\chi$ 仍需生成余因子权。

## 6. 两个谱矩中哪一项没有消掉

将 (1)、(3) 相加，使用 (2) 的算术式见[截断篇](PHASE-MOBIUS.md)，得到

$$
\Re\mathbb E_- \left(U(b)\overline{Z_L}
 +(U(b)-U(b^\circ))\overline{Z_C}\right)
 =\frac{L^2}M\left(B(b)-\sum_q b^\circ(q) C(M-q)\right)+O_A(L^{-A}).
$$

在有限位置端，$Z_L+Z_C$ 对应粗糙数全部供给，$Z_C$ 对应其合数部分。两者的交叉内积在理想素数位与合数位上为零，实际正交误差由同一组过渡边和素数幂支付。该恒等式解释了为什么仅有组合的大下界不能推出其中任一项的大下界。$Z_C$ 不含目标配对，但它的**上界**仍需要在同位置分开合数与素数的供给。把它当成免费精确输入会绕过本轮的难题。

**与其他方向的关系。** [联合筛法的奇特征篇](CROSS-PAIR-ODD.md)同轮也使用两翼无对角正交与随特征变化的高度上确界，[实际模数分段篇](CROSS-PAIR-STRIPS.md)处理窄三因子盒上的跨线项。此处右列是素数加三倍四因子，左列把每个粗糙合数按素数幂的对数占比分给余因子。两端均发生变化，窄盒的分布估计不能直接当作 (3) 的混合矩界。
