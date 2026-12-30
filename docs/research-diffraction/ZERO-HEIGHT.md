# 第四轮 · 奇特征的带权差谱与截断高度

整理　**Le Cao**　·　[首页](../../README.md) · [总索引](../README.md) · [衍射、频谱与临界距离](../contents/research-diffraction.md)

[索引](README.md) · [有限高度显式公式](ZERO-FILTER.md) · [同衍射与双谱](ZERO-DIFFRACTION.md) · [反射与中段](ZERO-REFLECTION.md)

2026-12-16。第 1 节核对文献，后续是纸面推导。所给截断式对固定内支撑光滑权成立。只给纵坐标时必须说明是否假设临界线。把实际实部计入的另一种截断见有限高度篇。

## 1. 先固定归一化

据 Jiamin Li 与 Jianya Liu 的预印本 [A conditional proof of the Goldbach conjecture，v1，式 (1.9)–(1.12) 和定理 1.2](https://hexagonmath.org/pdf/2612.01076v1#page=5)，取偶数 $M\ge4$，$L=\log M$，$S=\mathfrak S(M)$。以下 $w$ 为实、非负、关于 $1/2$ 对称的非零光滑函数，支撑在 $[1/3,2/3]$。将此区间换成 $(0,1)$ 内固定紧区间时，下文常数可依赖该区间。仅有实轴上的紧支撑而允许穿过 0 时，不能直接套用关于 $\Re s\le0$ 的论证。

$$
W(s)=\int_0^\infty w(u)u^{s-1}du,\quad
 A(t)=W(1/2+it)=\widetilde\Phi(it),\quad \Phi(u)=\sqrt u\,w(u),
 \quad c_w=\int w^2,\quad \ell_w=\int w(u)^2\log u\,du .
$$

定义 $\mathbb E^-=(2/\varphi(M))\sum_{\chi\bmod M,\ \chi(-1)=-1}$，$\|V\|_-^2=\mathbb E^-|V_\chi|^2$。$\chi^*$ 是唯一的本原诱导特征，导子 $d_\chi\mid M$。一律列出 $L(s,\chi^*)$ 的非平凡零点 $\rho=\beta+i\gamma$，按重数计。

$$
Z_\chi=\sum_\rho e^{i\gamma L}A(\gamma),\quad
 Z_{\chi,T}=\sum_{|\gamma|\le T}e^{i\gamma L}A(\gamma),\qquad
 C_w=\|Z\|_-^2,\quad C_{w,T}=\|Z_T\|_-^2 .
 \tag{1}
$$

在 GRH 下这是原文定义。若不假设 GRH，本文把 (1) 定义为抛去实部后的纵坐标统计。逐项平方保留同一 $\chi^*$ 内的全部有序对，含重合项、两种符号、零纵坐标，外层平均没有不同特征间的交叉项。

记

$$
P_\chi(w)=M^{-1/2}\sum_n\Lambda(n)\chi(n)w(n/M),\quad
 D_w=M^{-1}\sum_{(n,M)=1}\Lambda(n)^2w(n/M)^2 ,
$$

$$
G_w=M^{-1}\sum_{n+m=M,\ (n,M)=1}\Lambda(n)\Lambda(m)w(n/M)w(m/M).
$$

对单位 $m,n$，$\mathbb E^-\chi(n)\overline{\chi(m)}=\mathbf1_{n\equiv m}-\mathbf1_{n\equiv-m}$，同余模 $M$。由支撑，

$$
\|P(w)\|_-^2=D_w-G_w,\qquad 0\le D_w-G_w\le D_w\ll_w L .
 \tag{2}
$$

[原文第 8 节，式 (8.1)–(8.8)](https://hexagonmath.org/pdf/2612.01076v1#page=54) 的修正如下。假设原文的 GRH$(M)$，则

$$
P_\chi=-Z_\chi-\tau_w-M^{-1/2}
 \sum_{\substack{p\mid M\\p\nmid d_\chi}}\log p
 \sum_{j\ge1}\chi^*(p)^j w(p^j/M),\quad
 \tau_w=M^{-3/2}\int\frac{w(u)u^{-2}}{1-(Mu)^{-2}}du.
$$

奇特征平凡零点从 $-1$ 开始，给出 $\tau_w$。每个 $p$ 至多有一个幂在权的非零区，因而以 $b=\tau_w+\|w\|_\infty L/\sqrt M$ 计，

$$
|C_w-(D_w-G_w)|\le2b\sqrt{D_w}+b^2,\quad
 D_w=c_w L+\ell_w+O_w(M^{-1/2}L^3).
 \tag{3}
$$

令 $G^p_w$ 只取有序真素数对，去掉互素限制。删去至少一端为高次素数幂的项损失 $O_w(M^{-1/2}L^2)$，非互素素数对只可能是中点。故原文 PC 要求的 $C_w=c_w L+\ell_w-c_w S+o(1)$ 在该假设下与 $G^p_w=c_w S+o(1)$ 双向等价。原文单点判据还须让谱误差、对角误差、修正和高次幂预算之和严格小于 $c_w S$。只把谱截短没有给出 PC。

## 2. 对导子一致的尾界

置 $g(x)=e^{x/2}w(e^x)$，
$K_j=\sum_{r=0}^j(\|g^{(r)}\|_1+\|(xg)^{(r)}\|_1)$。在 $x=\log u$ 上分部积分给

$$
|A(t)|+|A'(t)|\ll_j K_j(1+|t|)^{-j}.
$$

由 [Bennett、Martin、O'Bryant、Rechnitzer 的双边零点计数](https://arxiv.org/abs/2005.02989)，对本原非主特征、$T\ge1$，

$$
N_d(T)=\frac T\pi\log\frac{dT}{2\pi e}+O(\log(d(T+2))) .
$$

这里 $N_d$ 省略特征下标。用两端稍放宽的差分，$m\le|\gamma|<m+1$ 含 $O(\log(d(m+2)))$ 个零点，$m=0,1$ 直接用 $N_d(3)$。这样也覆盖端点重数。由单位壳求和，对整数 $j\ge2$，

$$
B_\chi=\sum_\rho |A(\gamma)|\ll K_2 L,\qquad
 r_\chi=\sum_{|\gamma|>T}|A(\gamma)|
 \ll_j K_j T^{1-j}\log(M(T+2)).
 \tag{4}
$$

例如将尾段按 $2^kT$ 切开，剩下的 $(1+k)2^{(1-j)k}$ 可和。全和与截断和都至多 $B_\chi$，故平方差至多 $2B_\chi r_\chi$。等价地展开为 $2\Re Z_{\chi,T}\overline{(Z_\chi-Z_{\chi,T})}+|Z_\chi-Z_{\chi,T}|^2$，不能只计尾项平方。于是

$$
\boxed{|C_w-C_{w,T}|\ll_{w,A} L\log(M(T+2))\,T^{-A},\qquad A>0,\ T\ge1.}
 \tag{5}
$$

取 $j\ge1+A$ 即可。若有 (3)，以 $r=\sup r_\chi$ 还可用 $2\|Z\|_-r+r^2\ll_w \sqrt L\,r+r^2$。令 $T=L^\epsilon$，给定精度 $L^{-B}$，选 $j>1+(B+2)/\epsilon$。$\epsilon$ 必须固定。若已获得 (1) 的纵坐标，这一步本身无需 GRH。

单就式 (5)，也允许 $w\in C_c^\infty(\mathbb R)$ 在 0 处非零，Mellin 积分只用正半轴。此时 $x\to-\infty$ 的每个固定阶 $g^{(r)}(x)$ 都是 $O_{r,w}(e^{x/2})$，所以 $K_j$ 有限且边界项仍为零。式 (2) 的有限正交和下一篇的负实部移线继续使用内支撑条件。

变权必须保留 (5) 之前的因子 $K_2K_j$。例如 $w_M(u)=R^{1/2}v(R(u-1/2))$、$R\ge1$、$v$ 为固定内支撑光滑凸起时，$K_j\ll_{j,v} R^{j-1/2}$。在低频另有 $|A|\ll R^{-1/2}$，$C_{w_M,T}\ll_v T^2\log^2(M(T+2))/R$。不能把固定权的误差常数当成对所有窄窗一致。若对每一固定 $j$ 有 $K_j\ll_j L^b R^j$，$b$ 固定且 $R\le L^{\epsilon-\nu}$、$\nu>0$，则加大 $j$ 仍足够。

## 3. 特征、诱导和总量

恰有 $\varphi(M)/2$ 个奇特征，因为 $-1$ 为非平凡二阶元。每个导子整除 $M$ 的本原奇特征只诱导出一个模 $M$ 特征。原始欧拉因子被删除时出现的边界零点不加入 (1)。跨不同模数会重复使用同一份零点，但各自的 $L$、权和平均分母要重算。$\chi$ 与 $\bar\chi$ 互配，纵坐标互为相反数，实权下 $Z_{\bar\chi,T}=\overline{Z_{\chi,T}}$。单独一个复特征不能把正半轴直接加倍。中心按实际重数计一次。黎曼 $\zeta$ 的导子 1 对应偶特征，未进入这里的奇族。

对 $p^a\mid M$，全特征中 $p^a\mid M/d_\chi$ 的比例为 $\varphi(M/p^a)/\varphi(M)\le2p^{-a}$。限奇至多再乘 2，故

$$
\mathbb E^-\log(M/d_\chi)\le4\sum_{p\mid M}\frac{\log p}{p-1}\ll\log L .
$$

按 $p\le L$ 和 $p>L$ 切开，前段用 Chebyshev，后段用 $\sum_{p\mid M}\log p\le L$。从而总零点记录数为

$$
\frac{\varphi(M)}2\left[\frac{T}{\pi}
 \left(L+\log\frac{T}{2\pi e}+O(\log L)\right)+O(\log(M(T+2)))\right].
 \tag{6}
$$

$T=L^\epsilon$ 时等价于 $\varphi(M)TL/(2\pi)$。按记录累加复数再取平方只需线性次数的项求值，直接展开有序对需 $O(\varphi(M)T^2\log^2(M(T+2)))$ 项。均未包含生成、隔离、核实重数和认证无遗漏的开销。

还有比平均导子更强的删减。对 $0<\theta<1$，先取全特征、用中国剩余定理分解，再限奇，

$$
\mathbb E^-(M/d_\chi)^\theta
 \le 2\prod_{p\mid M}(1+C_\theta p^{\theta-1})
 \le 2\exp(O_\theta(L^\theta)).
$$

第一步按局部损失指数 $a$ 用 $2p^{-a}$ 求和。第二步对 $p\le L$ 用整数和，对 $p>L$ 用素因子个数 $\le L/\log L$。因此任意固定 $0<\alpha<1$，取 $0<\theta<\alpha$，则

$$
\Pr^-(d_\chi<M e^{-L^\alpha})\ll \exp(-\tfrac12\theta L^\alpha).
 \tag{7}
$$

用 (4) 即知这部分对纵坐标强度的贡献小于任意固定对数负幂。不能只留导子恰为 $M$ 的本原特征。

## 4. 纵坐标测量与抽样

设截断清单和重数准确，各纵坐标误差 $\le h\le1$。用导数界沿每条短线段求和，$\sup_\chi|\delta Z_{\chi,T}|\ll_w h L^2$。因子 $L$ 来自 $e^{itL}$ 的导数，另一因子来自零点数。相应强度误差至多

$$
O_w(h L^3+h^2 L^4),\quad
 \text{若 }\|Z_T\|_-\ll_w\sqrt L\text{ 则为 }O_w(h L^{5/2}+h^2 L^4).
$$

$T=L^\epsilon$ 时 $h\ll L^{-B-3}$ 足以达到 $O(L^{-B})$，每个纵坐标需 $O_{B,\epsilon}(\log\log M)$ 位，另计特征标识和重数。数值求和若逐项绝对误差至多 $e_0$，还须给每个 $Z$ 加 $O(e_0T\log(M(T+2)))$ 的预算。阈值处可先认证至 $T+1$，对 $T\pm h$ 内的归属不确定项按 (4) 从 $T-1$ 起全收误差。低处漏点不能这样处理。

若仅要求对给定 $M$ 以概率 $1-\delta$ 达到加性 $\eta$，独立均匀抽取奇特征，记 $X=|Z_{\chi,T}|^2$。总有 $X\ll_w L^2$。若 $\mathbb E^-X\ll_w L$，则 $\operatorname{Var}X\ll_w L^3$。每组 $O_w(L^3/\eta^2)$ 次有放回抽样使组平均失败概率至多 $1/4$，取 $O(\log(2/\delta))$ 个独立组的中位数即可。无均方输入时换成 $L^4$。概率只针对抽样，不能外推为全体偶数的确定性上界。保留实际实部的读数可能有更大的单项，不能直接移用这个成本。
