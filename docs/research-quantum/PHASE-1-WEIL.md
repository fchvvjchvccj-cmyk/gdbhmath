# 方向一 · 局部 Weil 谱恢复了什么

整理　**Le Cao**　·　[首页](../../README.md) · [总索引](../README.md) · [素数分拆、量子方法与筛法](../contents/research-quantum.md)

2026-12-17 · 第八轮 · [共用规则](SPECTRAL-SIGN-ROUND.md) · [C0005](../conjectures/C0005.md) · [截断定理](PHASE-1-LOWPASS.md) · [有限谱外包](PHASE-1-ENCLOSURE.md) · [核验结果](PHASE-1-VERIFY.md) · [量子读出](QUANTUM-1-SIGN.md)

**结论。** 给定局部正定性，完整带权谱逐点恢复全部素数幂。共用的次线性幂截止却使截断行和的绝对总量只剩 $O_A(M/\log^A M)$，故在这条规则下数值恢复目标与 C0001 等价。精确符号还有额外信息。统一有限证书给出 $M=1024$ 的一次严格优势，也给出 $M=200$ 的失效。两处局部谱结论仅需各自的局部正定性。本文没有证明该前提或 RH。

## 1. 哪个算子，哪个空间

以下用 [Suzuki 的局部公式 (1.2)–(1.4)](https://arxiv.org/pdf/2611.33001#page=1)。取 $a=\log M$，$\widehat f(t)=\int f(x)e^{itx}dx$，$\widetilde g(x)=\overline{g(-x)}$。写

$$
\begin{aligned}
 A(u)&=\int_{\mathbb R}u(x)(e^{x/2}+e^{-x/2})\,dx-(\log(4\pi)+\gamma_E)u(0)\\
 &\quad-\int_0^\infty\{u(x)+u(-x)-2e^{-x/2}u(0)\}\frac{e^{x/2}}{e^x-e^{-x}}\,dx,\\
 W(u)&=A(u)-\sum_{n\ge2}\frac{\Lambda(n)}{\sqrt n}\{u(\log n)+u(-\log n)\},\\
 Q_a(f,g)&=W(f*\widetilde g),\qquad f,g\in C_c^\infty(-a,a).
\end{aligned} \tag{1}
$$

$A(u)$ 是标量。另令 $A_a$ 是 $Q_a$ 在普通 $L^2(-a,a)$ 中闭包对应的自伴算子。本轮的局部假设为 $\inf\sigma(A_a)>0$。按[该文 §2](https://arxiv.org/pdf/2611.33001#page=5)，在此假设下用 $Q_a$ 作内积，完成化得到的空间可识别为支撑在 $[-a,a]$、傅里叶平方带 $\log(2+|t|)$ 可积的空间。RH 蕴涵每个 $a$ 的正定性。反过来，若对无界一列 $a$ 都有正定性，由零延拓覆盖全部紧支撑测试，Weil 判据给出 RH。不能将这个无界量词当成已知。

在新内积下对 $i\,d/dx$ 取自伴扩张 $D_{a,\theta}$。对实 $t$ 置
$u_{t,a}=A_a^{-1}e^{-itx}$，则 $Q_a(f,u_{t,a})=\widehat f(t)$，$J_a(t,t)=\|u_{t,a}\|_{Q_a}^2>0$。复参数用 $J_a(w,z)=\widehat{u_{\bar w,a}}(z)$。扩张谱 $\Gamma_{a,\theta}$ 是下式的实零点集合

$$
(z-i)J_a(-i,z)+e^{i\theta}(z+i)J_a(i,z)=0 .
$$

定理所需的信息有两项，分别是位置 $\lambda$ 和正权 $b_\lambda=1/J_a(\lambda,\lambda)$。由 [Suzuki 命题 2.2](https://arxiv.org/pdf/2611.33001#page=6) 的标准正交基 $u_{\lambda,a}/\sqrt{J_a(\lambda,\lambda)}$，对 $\nu_\theta=\sum b_\lambda\delta_\lambda$ 有

$$
Q_a(f,g)=\int \widehat f\,\overline{\widehat g}\ d\nu_\theta,\qquad
 W(u)=\int\widehat u\,d\nu_\theta\quad(u\in C_c^\infty(-2a,2a)). \tag{2}
$$

第二式的扩大支撑用[定理 1.1 证明末段](https://arxiv.org/pdf/2611.33001#page=7)。把 $u$ 分成短支撑块，各自平移至 $(-a,a)$，再用在 $(-a,a)$ 内相应平移的单位逼近作卷积，使卷积趋回原块。第一式给出每个卷积的结论。测试函数拓扑下由 (1) 和[单位带界](PHASE-1-LOWPASS.md)连续取极限。恢复单个 $y$ 只需定理陈述的较小支撑。

这解释了与希尔伯特–波利亚设想的距离。[Suzuki 的谱收敛定理 1.1](https://arxiv.org/pdf/2610.32704#page=1) 与[局部公式命题 2.3](https://arxiv.org/pdf/2611.33001#page=7)在 RH 下给 $\theta=\pi$ 的第 $n$ 个正谱点递降至第 $n$ 个**不同**正纵坐标，倒核权趋于相应重数。这里 $n$ 固定。不存在由此直接替换整个移动频带的步骤。[Connes、Consani、Moscovici 的 Zeta Spectral Triples](https://arxiv.org/pdf/2511.22755#page=1) 另从伸缩生成元及秩一扰动构造自伴算子，依赖至尺度参数平方的素数，报告低谱逼近实验。其自伴性本身不给 (2) 中的权和求积恒等式。三篇预印本均未在此用作 RH 的证明。

## 2. 逐原子反演和固定一比特输出

取 $M\ge4$ 偶，$2\le y<M$ 整数。按共用文档取
$\phi(v)=\exp(1-(1-16v^2)^{-1})$ 在 $|v|<1/4$，外面为零，$u_y(x)=\phi(M(x-\log y))$。相邻对数的间隔至少 $\log(M/(M-1))>1/M$（在 $1$ 至 $M$ 内），故支撑紧含于 $(0,a)$，正向原子只取 $y$，负向和 $u_y(0)$ 都为零。于是

$$
W(u_y)=A(u_y)-\Lambda(y)/\sqrt y,\qquad
 \widehat u_y(t)=M^{-1}e^{it\log y}\widehat\phi(t/M).
$$

直接约去 $e^{-x/2}$ 和积分核首项。置 $H(s)=\int\phi(v)\cosh(sv)dv$，利用偶性和绝对收敛几何级数，得到

$$
\begin{aligned}
 P(y)&=\sqrt y A(u_y)\\
 &=\frac1M\int \phi(v)\left[y e^{v/(2M)}
       -\frac{e^{-v/(2M)}}{y^2e^{2v/M}-1}\right]dv\\
 &=\frac1M\left[y H(1/(2M))-\sum_{k\ge1} y^{-2k} H((2k+1/2)/M)\right].
\end{aligned}\tag{3}
$$

首项随 $y$ 增大，被减项随 $y$ 减小。对 $M\ge4,y\ge2$ 方括号严格正。补 $P(1)=0$ 后单调且有界。

记 $f_y(t)=\widehat\phi(t/M)\cos(t\log y)$，则

$$
\boxed{\ \Lambda_T(y)=P(y)-\frac{\sqrt y}{M}\int_{[-T,T]}f_y(t)d\nu_\theta(t)\ },\qquad
 \Lambda_T(1)=0. \tag{4}
$$

取实部合法，即使单个扩张的谱不对称也不用配对。取 $T=\infty$，(2) 给出 $\Lambda_\infty(y)=\Lambda(y)$，包含每个高次素数幂且无额外 $2\pi$。删去积分给解析对照 $P$。硬截止保留等号。

固定 $D=\lfloor M^{1/3}\rfloor$、$R=\lfloor(M-1)/(D+1)\rfloor$、$I_r=\{D<d\le (M-1)/r\}$ 的整数点。对 $2\le r\le R$，

$$
F_r(w)=\log r\sum_{d\in I_r}\mu(d)w(M-rd),\quad
 \sigma_r=\operatorname{sign}_+F_r(\Lambda_T),\quad \operatorname{sign}_+(0)=1 .
$$

主方案 $(\theta,T)=(\pi,\sqrt M)$，另列 $0$ 和 $M^{1/3},M^{3/5}$。输出只含符号。若数值包围未判定，先输出 $+1$，另列不确定行最坏质量。真实 $F_r=F_r(\Lambda)$ 在预测后才用于评分。令 $E=\sum |F_r|,\ S=\sum\sigma_r F_r$，$p=(1+S/E)/2$，$E=0$ 时不定义 $p$。数值误差另计 $\mathcal E_T=\sum|F_r-F_r(\Lambda_T)|$。

## 3. 输入审计

* 直接装配 $Q_a$ 时，卷积支撑到 $2a$，两边平移所需的 $p^k\le e^{2a}=M^2$。恰在边界的卷积为零。全表包含所有待恢复原子。反过来 (2) 和平移逼近表明，若任意精度的二次型可查询，取极化即可恢复每个 $n<M^2$ 的原子，测试宽度随 $n$ 另选。完整构造没有压缩证明所需的算术信息。
* 只给截断位置与权重时，(4) 是确定的有损读出。用普通 $L^2$ 平移或只读特征相位都缺少新内积的标定。用低处 $\zeta$ 零点外包局部谱时也要支付这些零点的生成与排序认证，见[外包证明](PHASE-1-ENCLOSURE.md)。
* 还使用 $D<d\le\lfloor(M-1)/2\rfloor$ 的真实 $\mu(d)$，可用筛生成。若实现直接生成完整 $\mu(1),\ldots,\mu(X)$，已有 $\Lambda(n)=\sum_{d\mid n}\mu(d)\log(n/d)$ 对 $n\le X$。有限程序另外生成全真表以评分，预测函数不取该表。精确一比特输出不限制隐含输入量，亦不意味着得到了反射相关性的估计。
