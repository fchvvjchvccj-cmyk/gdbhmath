# 把反射倍长窗的负部压到有限相位矩阵

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-d)　·　[08　固定频带与相位外推](../INDEX.md#t08)

2026-12-16 · [数学资产库](../MATH-ASSETS.md) · 冻结题面 · [原有负谱算法](../research-quantum/QUANTUM-MOBIUS.md) · [从窗口标签到量子态](QUANTUM-SIGN-LOSS.md) · [固定线性读数的下界](DYADIC-LINEAR-LIMIT.md)

**可取走的结论。** 对项目收录的跨尺度抵消问题，固定正余量版本等价于一个维数 $O_\delta(\log^3 M)$ 的厄米矩阵负谱总量上界。矩阵由对数频率上的线性和生成。若想让替换损失为 $o(M)$，可取维数 $\lceil(\log M)^3\log\log M\rceil$。每个复数读数的允许绝对误差可以放到 $o(M/\sqrt{\log M})$。这里是纸面归约，矩阵上界仍未证明，没有预设低频和可免费取得。

## 1. 先保留题面中取负部的顺序

对偶数 $M$，$L=\log M$，$R=\lfloor(M-1)/(\lfloor M^{1/3}\rfloor+1)\rfloor$。剥去 $r$ 中 $3,5,7,11$ 的全部幂次，记余下部分为 $s(r)$。取

$$
F_r=\log r\sum_{\substack{d^3>M\\rd<M}}\mu(d)\Lambda(M-rd),\qquad
T_s=\sum_{\substack{2\le r\le R\\s(r)=s}}F_r,\qquad
E_S=\sum_{s\le R}|T_s|,\quad V=\sum_{s\le R}T_s .
$$

保留 $s=1$ 和 $\Lambda$ 的全部高次幂。以下有限式允许任何实列 $T_s$。置 $u_s=\log_2 s$，取整数 $P=\lceil\log_2 R\rceil+2$。在周长 $P$ 的圆上定义

$$
g(t)=\sum_s T_s\mathbf1_{[u_s,u_s+1)}(t),\qquad
\mathcal D_2=\int_0^P(-g(t))_+\,dt .
$$

没有跨越圆周端点的原始区间。令 $t=\log_2(2x)$ 就是题面中 $x<s\le2x$ 的窗，积分已除以 $\log 2$。在 $[\log_2 j,\log_2(j+1))$ 上积分恰产生题面的权 $\log_2(1+1/j)$。$V=\int g$。

## 2. 相位寄存器给出上下界

令 $n\ge1$，$e(x)=\exp(2\pi i x)$。取

$$
b_j=\sqrt{\frac{2}{n+1}}\sin\frac{(j+1)\pi}{n+1},\quad
|\psi_t\rangle=\sum_{j=0}^{n-1}b_j e(jt/P)|j\rangle,\quad
A=\int_0^P g(t)|\psi_t\rangle\langle\psi_t|\,dt .
$$

$\sum b_j^2=1$。每个组号送入的正算子是 $\int_{u_s}^{u_s+1}|\psi_t\rangle\langle\psi_t|dt$，迹为 1。$A$ 本身可有负特征值，迹为 $V$。令 $\mathcal N(A)=\operatorname{tr}(-A)_+$。有完全显式的有限界

$$
\boxed{\displaystyle
\mathcal N(A)\ \le\ \mathcal D_2\
\le\ \mathcal N(A)+\frac{\pi P}{4(n+1)} E_S .}
\tag{1}
$$

**第一边。** 由谱分解，$\mathcal N(A)=\max_{0\le B\le I}-\operatorname{tr}(BA)$。每个 $t$ 上 $\langle\psi_t|B|\psi_t\rangle\in[0,1]$，所以积分不超过 $\int(-g)_+$。这也说明为什么此处先随机化窗口内的位置，再编码相位。把整个窗口制成一个纯态会改变相干项。

**第二边。** 用向量 $|z_y\rangle=\sum_{j=0}^{n-1}e(jy/P)|j\rangle$，有 $\int_0^P |z_y\rangle\langle z_y|dy/P=I$。这给出一个正算子值测量，其输出的带符号密度为圆周卷积 $g*K$，其中

$$
K(x)=P^{-1}\left|\sum_{j=0}^{n-1}b_j e(jx/P)\right|^2,\quad
\int_0^P K=1.
$$

把输出密度为负的那些 $y$ 的测量算子加起来，得到上面极大式的一个可行 $B$。故 $\int(-(g*K))_+\le\mathcal N(A)$。又 $g*K$ 与 $g$ 积分相同，两负部积分之差至多 $\|g-g*K\|_1/2$。若 $|x|_P$ 是到 $P\mathbb Z$ 的距离，单位区间平移的对称差长度至多 $2|x|_P$。因此这项误差至多 $E_S\int |x|_P K(x)\,dx$。

**常数。** 把 $b_{-1},b_n$ 补成 0，正弦递推给出

$$
\int_0^P \cos(2\pi x/P) K(x)\,dx
=\sum_{j=0}^{n-2}b_j b_{j+1}
=\cos\frac{\pi}{n+1}.
$$

因 $1-\cos(2\pi x/P)\ge8|x|_P^2/P^2$，再由 $1-\cos v\le v^2/2$ 和柯西不等式，平均距离至多 $\pi P/(4(n+1))$，证毕。

## 3. 输入只需要少数线性相位，带误差也可用

记 $\operatorname{sinc}(x)=\sin(\pi x)/(\pi x)$，原点取 1。定义

$$
Z_k=\sum_s T_s e(k u_s/P)
=\sum_{r=2}^R e(k\log_2 s(r)/P)\log r
  \sum_{\substack{d^3>M\\rd<M}}\mu(d)\Lambda(M-rd).
$$

逐个区间积分，得

$$
\boxed{\displaystyle
A_{ij}=b_i b_j e((i-j)/(2P))
\operatorname{sinc}((i-j)/P) Z_{i-j}.}
\tag{2}
$$

只读 $0\le k<n$，用共轭补负频率。非零的 $P$ 倍数频率可以整个跳过。这些频率是组号对数上的字符，和黎曼零点纵坐标是两套数据。矩阵虽有 $n^2$ 个格子，独立输入量随 $n$ 线性增长。

若各复数输入误差模长至多 $\epsilon$，保证所得 $\widetilde A$ 仍厄米，则

$$
\boxed{\displaystyle
|\mathcal N(\widetilde A)-\mathcal N(A)|\le\sqrt{2P}\,\epsilon .}
\tag{3}
$$

确实，由极大式，误差不超过迹范数，再用 $\|H\|_1\le\sqrt n\|H\|_{\rm HS}$。固定差 $k$ 时，$\sum_{i-j=k} b_i^2 b_j^2\le 2/(n+1)$。单位区间指示函数在周长 $P$ 上的 Parseval 等式给出 $\sum_{k\in\mathbb Z}\operatorname{sinc}^2(k/P)=P$。代入 (2) 即得 (3)。不需要最小非零特征值下界。若特征值计算另有认证误差，需另外相加。

## 4. 对每个偶数可支付的损失

由[同一项目的整批上筛](../research-quantum/CROSS-PAIR-SIGNED-GROUPS.md)有 $E_S\le\sum_r |F_r|\ll ML^2$。为明确使用范围，反射为素数且 $(M,r)=1$ 时用 [Brun–Titchmarsh 界，Maynard 第 2 页](https://arxiv.org/pdf/1201.1777#page=2)，因 $r\le M^{2/3}$，该行反射素数对数权之和 $\ll M/\varphi(r)$。再用 $\sum_{r\le R}1/\varphi(r)\ll\log(2R)$，由 $r/\varphi(r)=\sum_{d\mid r}\mu^2(d)/\varphi(d)$ 展开即可。非互素的反射素数只能整除 $M$。所有高次幂合计 $O(\sqrt M L)$ 个可能位置，每个位置至多 $2\sqrt M$ 个约数的粗界还不够，可用 $\tau(n)\ll n^{1/4}$，总计 $O(M^{3/4} L^3)$。该约数界由充分大素数处 $a+1\le p^{a/4}$、其余有限个素数付常数得到。

因此 (1) 的误差为 $O(ML^3/n)$。记题面奇异级数为 $\mathfrak S(M)\ge 2C_2>0$。下列两句等价，正余量可缩小。

1. 存在 $\delta>0$，每个充分大的偶数都有 $\mathcal D_2\le(1-\delta)\mathfrak S(M)M$。
2. 存在 $\delta'>0,C>0$，对 $n=\lceil C L^3\rceil$，每个充分大的偶数都有 $\mathcal N(A)+\pi P E_S/(4(n+1))\le(1-\delta')\mathfrak S(M)M$。

由第一句先在粗界中选足够大的 $C$，使加项至多 $\delta\mathfrak S(M)M/2$，再用 (1) 左边。反向用 (1) 右边即可。也可固定 $n=\lceil L^3\log L\rceil$，此时直接用 $\mathcal N(A)$ 代替原量，(3) 允许每项误差为 $o(M/\sqrt L)$。只写“存在某个 $C$，使负谱有间隙”且不扣误差，并不保证反向。

**一个只用二次量的充分检验。** 由 $\mathcal N(A)=(\|A\|_1-V)/2$，可把 (1) 右侧中的 $\mathcal N(A)$ 换为 $(\sqrt{n\operatorname{tr}A^2}-V)/2$，其中

$$
\operatorname{tr}A^2=
\sum_{|k|<n}\operatorname{sinc}^2(k/P)|Z_k|^2
\sum_{i-j=k} b_i^2 b_j^2 .
$$

若没有 $V$ 的独立控制，可用 $\sqrt{n\operatorname{tr}A^2}$ 单独替代负谱。该检验只给充分条件。原表的 $Z_k$ 仍是逐偶数的莫比乌斯反射和。将算子压小，没有给出这些和的消去估计。

## 5. 与同轮其他结果怎样合用

将 $[\log_2 j,\log_2(j+1))$ 上的 $|\psi_t\rangle\langle\psi_t|$ 取区间平均，正好给出[量子符号篇第 4 节](QUANTUM-SIGN-LOSS.md)中的 $\rho_j$。所以固定同一个 $P,n$，将原截点提高至[截点替换篇式 (1)](DYADIC-REFLECTION-CUTOFF.md)中的 $\sqrt M/L^B$ 后，两矩阵的迹范数距离 $\ll_A M/L^A$，其中 $B$ 随预定精度 $A$ 选取。也可直接把两份 $g$ 相减后积分，因各秩一投影的迹范数为 1，矩阵差只花费两窗函数之差的一范数。

[等距平移](DYADIC-SIGN-WINDOWS.md)同样给出 $O_\delta(L^3)$ 个窗口总量的方案。本篇改用全局相位和，并给出了这些相位受扰动时的 (3)。[非零相位篇](MOBIUS-LOW-PHASES.md)还能在扩大周长常数后省掉零频读数。使用二次充分检验时须留意，零频 $V$ 已含分拆主误差，若独立得到 $V>-(1-\delta)\mathfrak S(M)M$，仅由小模数主项就已足以推出分拆。
