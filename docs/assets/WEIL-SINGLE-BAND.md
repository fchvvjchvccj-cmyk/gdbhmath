# 从一段可平移的谱同时恢复全部冯·曼戈尔特权

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-w)　·　[55　筛后插值与短频带谱恢复](../INDEX.md#t55)

2026-12-18 · [数学资产库](../MATH-ASSETS.md) · [稀疏插值核](SIEVED-LOG-KERNEL.md) · [截断误差与分格配对](WEIL-REFLECTION-READOUT.md) · [精度与缺测](WEIL-BAND-ROBUSTNESS.md) · [分段矩压缩](WEIL-BAND-MOMENTS.md)

## 1. 同一份清单，全部位置

取充分大的 $M$，$L=\log M$，$L\log L\le W\le M^{1/3}$，$K=\lceil W/\log W\rceil$，$z=W^{1/12}$。设固定 $A>0$ 和 $D\ge1$。有常数 $C_{A,D}$，令

$$
B=C_{A,D}\frac{MK}{W}\asymp_{A,D}\frac{M}{\log W}.
$$

**纸面命题。** 在第 2 节的任一谱输入下，任取实中心 $|\omega|\le M^D$。只用同一频段 $[\omega-B,\omega+B]$ 内的谱、至 $z$ 的小素数和已知解析项，有显式线性读数加已知偏移 $R_n$，同时满足

$$
\boxed{\displaystyle \max_{2\le n\le M}|R_n-\Lambda(n)|\le e^{-AK}.}       \tag{1}
$$

若 $|\omega|\ge B$，可连解析项一起省掉，仍有 (1)，只须在开始时放大固定常数。此时读数是齐次线性的。取 $\omega=2B$ 即只用正频 $[B,3B]$。用零中心时可从 $[-B,B]$ 读取，解析项应保留。以下两档均可选用。

| $W$ | 半带宽 $B$ 的量级 | 充分的谱坐标精度，以小数点后二进制位计 |
| --- | --- | --- |
| $L\log L$ | $M/\log L$ | $O_{A,D}(L)$ 位 |
| $M^\theta$，固定 $0<\theta\le1/3$ | $M/L$ | $O_{A,D,\theta}(M^\theta/L)$ 位 |

精度列假定记录完整，带权谱还须计权的总误差，见[误差篇](WEIL-BAND-ROBUSTNESS.md)。第二档给更短的带宽，但可要求远多于对数的精度。这里没有对谱的生成成本作假设，也没有得出 $B=M^\alpha$、固定 $\alpha<1$ 的结论。

## 2. 两种可用的输入

采用 $\widehat u(t)=\int u(x)e^{itx}\,dx$。对支撑紧含于 $(0,2\log M)$ 的光滑测试，写

$$
a_0(x)=e^{x/2}-\frac{e^{-x/2}}{e^{2x}-1},\qquad
 A_0(u)=\int u(x)a_0(x)\,dx .
$$

所需的显式公式为

$$
A_0(u)-\sum_{m\ge2}\frac{\Lambda(m)}{\sqrt m}\,u(\log m)
       =\sum_{\lambda} b_\lambda\widehat u(\lambda).                  \tag{2}
$$

解析项由 [Suzuki 式 (1.2)](https://arxiv.org/pdf/2611.33001#page=1) 在正半轴合并两项得到。

1. **普通 ζ 零点。** 令 $\xi(1/2+i\lambda)=0$，$b_\lambda$ 为重数。由[全局 Weil 公式 (1.3)](https://arxiv.org/pdf/2611.33001#page=2) 得 (2)，将文中的负号换成正号使用了 $\xi(s)=\xi(1-s)$。对 $\rho=\beta+it$，$\lambda=t+i(1/2-\beta)$，按实部 $t$ 截带。若只给带内纵坐标，则需要该带内各根都在线的保证。给完整复坐标时，证明只用 $|\Im\lambda|\le1/2$，带外无须在线。
2. **局部自伴扩张。** 沿用[项目局部 Weil 空间](../research-quantum/PHASE-1-WEIL.md)，令 $a=\log M$ 并假设对应闭二次型有严格正下界。固定任一扩张，$\lambda$ 取其实谱，$b_\lambda=1/J_a(\lambda,\lambda)$。式 (2) 用 [Suzuki 定理 1.1](https://arxiv.org/pdf/2611.33001#page=3) 及其[证明末段的卷积延拓](https://arxiv.org/pdf/2611.33001#page=7)。具体地，先在 $(-a,a)$ 支撑的两函数上用谱基展开其内积。将 $u$ 分成小块，每块可用支撑于 $(-a,a)$ 的两函数卷积逼近，第一因子由该块平移，第二因子为反向平移的单位逼近。极限在测试函数拓扑下成立，谱侧由下述单位带界控制。因而可用到 $(-2a,2a)$。若直接取 $a=\log(2M)$ 并假设此区间的正定性，本文构造只需定理陈述中的支撑。

两种情形都满足

$$
\sum_{t\le\Re\lambda\le t+1} b_\lambda\ll\log(2+|t|).                 \tag{3}
$$

第一种由 [Hasanalizade、Shen 与 Wong 的零点计数界](https://arxiv.org/abs/2107.06506) 在相隔常数的端点相减。第二种用[局部正谱单位带界](../research-quantum/PHASE-1-LOWPASS.md)式 (2)，它对扩张参数一致，控制的是权重和。普通零点的两侧都按重数进入完整公式，使用平移后的复测试时不能擅自把正频段读数乘 2。

## 3. 先隔离整数，再平移频带

取 $h=W/M$，也可对每个 $n$ 选任意满足

$$
W/M\le h\le1/10,\qquad nh\le2W
$$

的尺度。用[插值核式 (1)–(2)](SIEVED-LOG-KERNEL.md)构造 $f_n$，并令

$$
u_n(x)=e^{-i\omega(x-\log n)}f_n((x-\log n)/h),\qquad
 \widehat u_n(t)=h n^{it}\widehat f_n(h(t-\omega)).                   \tag{4}
$$

整个支撑位于 $(0,\log(2M))$。算术侧恰好只剩 $\Lambda(n)/\sqrt n$，包括 $n$ 本身为合数的情形。调制因子在中心等于 1，其他候选节点上的插值仍为零。

置 $\mathcal I=\{\lambda:|\Re\lambda-\omega|\le B\}$。所用读数为

$$
R_n=\sqrt n\operatorname{Re}\left[
 A_0(u_n)-h\sum_{\lambda\in\mathcal I}
        b_\lambda n^{i\lambda}\widehat f_n(h(\lambda-\omega))\right].     \tag{5}
$$

统一截带也允许改成每点半宽 $B_n=C_{A,D}K/h\le B$。先在全谱上用 (2)，随后才截断。不同的 $n$ 使用同一份输入，不需要分别生成零点。

## 4. 带外的尾和及解析项

用 $|n^{i\lambda}|\le\sqrt n$，$|\Im(h(\lambda-\omega))|\le1$，并把带外按 $j B_n<|\Re\lambda-\omega|\le(j+1)B_n$ 切开，$j\ge1$。由插值核的 $K$ 次分部积分及 (3)，带外总误差至多

$$
\begin{aligned}
 &\ll M h e^{CK}
       \sum_{j\ge1}(B_n+1)
       \log(2+|\omega|+(j+1)B_n)
       \left(\frac{CK}{hjB_n}\right)^K\\
 &\ll_D C_{A,D}(1+\log C_{A,D}) M K (1+L)e^{CK}
       \left(\frac{C}{C_{A,D}}\right)^K .
 \end{aligned}                                                       \tag{6}
$$

第二行用 $\sum_{j\ge1}j^{-K}(1+\log(j+1))=O(1)$，并把带宽常数的影响保留在式内。由于 $K\gg L$，(6) 可压到 $e^{-AK}/2$。单位壳的估计只取绝对值，未用零点间距或对关联猜想。

若 $|\omega|\ge B_n$，在 $A_0(u_n)$ 中变元换成 $v=(x-\log n)/h$。函数 $a_0(\log n+hv)$ 在 $|v|\le2$ 全纯且为 $O(\sqrt n)$，因为 $\Re(\log n+hv)\ge\log2-1/5$。由插值核第 3 节末的乘积界，

$$
\sqrt n |A_0(u_n)|
 \ll Mh\, e^{CK}\left(\frac{CK}{h|\omega|}\right)^K\le e^{-AK}/2
$$

亦可由同一个扩大后的常数保证。这样得到单个正频段上的纯谱和。若在边界 $|\Re\lambda-\omega|=B_n$ 只取部分权重，(6) 允许把等号并入第一壳。

## 5. 信息的费用

在 $\omega=2B$ 的普通零点版本中，由零点计数，正频段含 $\asymp B L$ 条记录，按重数计。第二档仍有 $\asymp M$ 条。局部带权谱的式 (3) 只给质量，不能按此推断记录个数。直接构造局部 Weil 型还会使用范围达到 $e^{2a}$ 的素数幂，包含目标位置。这条路径只说明给定谱之后能怎样读出，未证明生成这些数据优于筛法。

本篇的读数依赖 $n$ 和已知预筛集合。[原硬截止](../research-quantum/PHASE-1-LOWPASS.md)使用固定形状的小窗及不同的频带宽度。两种规则的输出与误差不可互换。上述推导待独立复核，未作文献优先权判断。
