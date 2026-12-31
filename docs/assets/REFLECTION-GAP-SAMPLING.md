# 缺失整段低频时，怎样选非等距采样点并控制噪声常数

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-r)　·　[08　固定频带与相位外推](../INDEX.md#t08)

2026-12-17 · [数学资产库](../MATH-ASSETS.md) · [原固定网格缺口](MISSING-LOW-BAND.md) · [相位包络](MOBIUS-PHASE-ENVELOPE.md) · [跨尺度对数积分](REFLECTION-LOG-INTEGRAL.md)

这里允许从缺口外**任选实频率**，先求连续支撑模型的最佳噪声放大常数，再给真实反射表一张有限采样表。经典背景是 Duffin–Schaeffer 对实轴有界整函数的估计，见[定理 10 的转述](https://msp.org/pjm/1953/3-4/pjm-v3-n4-p11-s.pdf#page=11)。下文用留数直接给权重，未作优先权判断。

## 1. 无限采样的精确常数

给定 $a,K>0$。令 $F$ 是支撑在 $[-a,a]$ 的偶实有限符号测度的傅里叶变换，指数记 $e^{itx}$。它是偶整函数，受 $C_F e^{a|\Im z|}$ 控制。只给 $t\ge K$ 的读数。令

$$
x_n=n\pi/a,\quad t_n=\sqrt{K^2+x_n^2},\qquad
 c_n(a,K)=\frac{(2-\mathbf1_{n=0})\,aK\sinh(aK)}
                  {(aK)^2+\pi^2 n^2},\qquad n=0,1,\ldots .
$$

则

$$
\boxed{\displaystyle F(0)=\sum_{n\ge0}(-1)^n c_n(a,K) F(t_n),\qquad
 \sum_{n\ge0}c_n(a,K)=\cosh(aK).} \tag{1}
$$

因而每个读数可有相关的绝对误差 $\epsilon$，恢复误差至多 $\epsilon\cosh(aK)$。在上述连续支撑类、无总质量限制时，即使给出全部 $t\ge K$ 的带误差读数，也不能统一改小这个数。

**权重证明。** 写 $G(w)=F(\sqrt{w^2+K^2})$。偶性保证没有分支问题，且
$|\Im\sqrt{w^2+K^2}|\le|\Im w|$，这是把 $|w^2+K^2|\le|w|^2+K^2$ 代入虚部平方公式。因此 $|G(w)|\le C_F e^{a|\Im w|}$。积分

$$
\frac{G(w)}{(w^2+K^2)\sin(aw)}
$$

取正方形边界 $\max(|\Re w|,|\Im w|)=(N+1/2)\pi/a$。边上 $|\sin(aw)|\gg e^{a|\Im w|}$，积分随 $N\to\infty$ 趋零。实极点 $x_n$ 的留数为 $(-1)^n G(x_n)/(a(x_n^2+K^2))$，两个虚极点的留数和为 $-G(iK)/(K\sinh(aK))$。合并正负指标即得第一式。对 $G(w)=\cos(aw)$ 直接作相同积分即可得第二式。权重正且可和，使用同一个噪声上界无须独立性。

**达到下界的信号。** 令

$$
F_*(t)=\cos\!\left(a\sqrt{t^2-K^2}\right).
$$

它在 $t\ge K$ 的模不超过 1，而 $F_*(0)=\cosh(aK)$。还要核实它来自所要求的测度。把 $a$ 看成变元 $s$，则 $U_s(t)=\cos(s\sqrt{t^2-K^2})$ 满足

$$
U_s(t)=\cos(st)+K^2\int_0^s
              \frac{\sin((s-v)t)}{t}\,U_v(t)\,dv .
$$

这是常系数二阶方程的初值公式。第一项来自 $\pm s$ 两点等权，核为 $[-(s-v),s-v]$ 上密度 $1/2$ 的变换。逐次代入，每项都是支撑在 $[-s,s]$ 的非负偶测度的变换，质量依次为 $(Ks)^{2j}/(2j)!$，可由积分递推。它们在有限测度范数下收敛，给出 $F_*$。两个输入 $\pm\epsilon F_*$ 都能报告全零，迫使最坏误差至少为所述值。这个下界没有要求测度在有限个整数对数点上取值。

## 2. 保持接近最佳的噪声常数，截成有限表

假设另有与输入规模无关的上界

$$
|F(z)|\le C(1+|z|)^\nu e^{a|\Im z|},\qquad \nu=4/\pi .
$$

取 $0<\Delta\le1$，$h=a+\Delta$，偶数 $m\ge4$，写

$$
D_m(w)=\left(\frac{\sin(\Delta w/m)}{\Delta w/m}\right)^m,\qquad
 y_n=n\pi/h,\qquad u_n=\sqrt{K^2+y_n^2}.
$$

在第 1 节的积分里改用 $\sin(hw)$，把分子换成 $G(w)D_m(w)$。在边界上新增因子至多 $O_{m,\Delta}((1+|w|)^{-m}e^{\Delta|\Im w|})$，可吸收原多项式增长。由于 $D_m(iK)\ge1$，得

$$
F(0)=\sum_{n\ge0}b_n F(u_n),\qquad
 b_n=(-1)^n c_n(h,K)\frac{D_m(y_n)}{D_m(iK)},\qquad
 \sum |b_n|\le\cosh(hK).
$$

固定 $A>1$，只用 $y_n\le Y=A m/\Delta$，则

$$
\boxed{\displaystyle
 \left|F(0)-\sum_{y_n\le Y}b_n \widehat F(u_n)\right|
 \le \cosh(hK)
 \left[\epsilon+C(1+K+Y)^\nu A^{-m}\right].} \tag{2}
$$

因为 $y>Y$ 时 $|D_m(y)|\le A^{-m}(Y/y)^m$，剩下的 $(1+K+y)^\nu (Y/y)^m$ 在这段递减。这里 $\widehat F$ 表示实际读数。

* $K$ 固定，先选 $\Delta$ 很小，噪声系数可任意接近 $\cosh(aK)$，再选 $m$ 压低截断误差。
* $a$ 在正紧区间内，$\Delta$ 固定，$K\ge1$。取 $A=2$，$m$ 为足够大的偶数，$m=O_{a,\Delta,C}(K+\log(2/\gamma))$ 即可把无噪声截断误差压到 $0<\gamma<1$，采样数也是这个阶。
* 若希望 $K$ 增长时与最优噪声系数只差固定倍数，可令 $\Delta=1/(1+K)$。同样阶数的 $m$ 足够，采样数增到 $O_{a,C}((1+K)(K+\log(2/\gamma)))$，噪声系数至多 $e\cosh(aK)$。

## 3. 用在实际反射表上要先选好截点

用[对数积分篇第 1 节](REFLECTION-LOG-INTEGRAL.md)的 $F$，归一化后有
$F(0)=G_w(I)/S_I-1+o(1)$。它的支撑半宽可取 $a=\log(M/D)/(2L)$，且由[相位篇式 (2)](MOBIUS-PHASE-ENVELOPE.md)满足第 2 节所需的统一复数上界。于是 (2) 给出从任意指定缺口外的实频率恢复局部分拆数的误差，最后应乘回 $S_I$ 并计入小模数主项误差。

若 $G_w(I)\le (1-\delta)S_I$，令截断误差不超过 $\delta/4$，对充分大 $M$，至少一个所用频率有

$$
|F(u_n)|\ge\frac{\delta}{2\cosh((a+\Delta)K)} .
$$

若直接读取 $D=\sqrt M/L^b$ 的表，$a=1/4+b\log L/(2L)$。若只能读取原 $D=\lfloor M^{1/3}\rfloor$ 的表，则 $a=1/3+o(1)$。当 $K$ 很大时，不能先忽略两个表的逐频误差，再用指数大的插值权将它放大。最低实际角频率为 $K/L$，故与零保持固定距离需要 $K\asymp L$，上面的噪声预算相应变成 $M$ 的负幂级。

这里的节点允许非等距。与[固定格点的缺带代价](MISSING-LOW-BAND.md)相比，(1) 的最优常数仅属连续支撑的测度类，(2) 给真实表的是可行上界。没有从一般测度的极端例子推出真素数表也必须支付相同成本。
