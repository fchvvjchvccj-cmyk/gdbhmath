# 第四轮 · 用有限高度的实际零点恢复奇特征向量

整理　**Le Cao**　·　[首页](../../README.md) · [总索引](../README.md) · [衍射、频谱与临界距离](../contents/research-diffraction.md)

2026-12-16 · [索引](README.md) · [符号与普通截断](ZERO-HEIGHT.md) · [混合读数](ZERO-REFLECTION.md)

B 类纸面推导。承接高度篇的 $M,L,W,P_\chi,D_w,G_w,G^p_w,\|\cdot\|_-$。以下给出用有限高度数据逼近向量的定理。零点清单的求取和算术均方的上界是另外两件事。此处不假定任意高度的 GRH，也不假定目标有表示。

## 1. 定理

$T\ge4$，$\rho$ 遍历诱导本原奇特征的非平凡零点，定义

$$
K_T(z)=\exp(-e^{-T/2}\cos z),\qquad
 Z^\#_{\chi,T}(w)=\sum_{|\Im\rho|\le T} M^{\rho-1/2}W(\rho)K_T(\rho-1/2).
$$

对固定实权 $w\in C_c^\infty(0,1)$，不必对称，对每个固定 $A>0$ 有

$$
\boxed{\ \|P(w)+Z^\#_T(w)\|_-\ll_{w,A}
  \sqrt L\,T^{-A}+M^{-1/2}L^2+\sqrt M\,L\exp(-c e^{T/2})\ } .
 \tag{1}
$$

$c>0$ 为绝对常数。$T=L^\epsilon$ 时右侧是任意固定 $O_{w,\epsilon,B}(L^{-B})$。若 $w$ 对称，

$$
\boxed{\ \mathbb E^-|Z^\#_{\chi,T}(w)|^2
   = c_w L+\ell_w-G^p_w+O_{w,\epsilon,B}(L^{-B}).\ }
 \tag{2}
$$

**只核验低处**。若全部上述本原奇特征在 $|\gamma|\le T$ 的非平凡零点都满足 $\beta=1/2$，仍取 $T=L^\epsilon$，则 (1) 的任意对数幂结论和 (2) 都可改用未滤波的 $Z_{\chi,T}$。不要求更高处的零点上临界线，也不要求 $\zeta$ 的 RH。若不知道低处实部，纵坐标统计与 (2) 的替换需要另证。

## 2. 改权与移线

取 $-1/2\le\sigma\le3/2$，$s=\sigma+it$。有

$$
\Re\cos(s-1/2)=\cos(\sigma-1/2)\cosh t\ge(\cos1)\cosh t.
$$

所以 $|K_T|\le1$，$|t|\le T/4$ 时 $|1-K_T|\ll e^{-T/4}$，$|t|\ge T$ 时 $|K_T|\le\exp(-c e^{T/2})$。令

$$
v(u)=\frac1{2\pi i}\int_{(3/2)}W(s)K_T(s-1/2)u^{-s}\,ds .
$$

$W$ 在此闭带上竖向任意幂衰减。求 $v-w$ 时对 $u\le1$ 移至 0 线，对 $u>1$ 用 $3/2$ 线。在 $T/4$ 分割得

$$
|v(u)-w(u)|\ll_{w,A} T^{-A}(1+u)^{-3/2},\qquad
 |v(u)|\ll_w(1+u)^{-3/2}. \tag{3}
$$

$v$ 一般失去紧支撑，不能对它直接使用仅有对角与反射两项的有限正交式。

对本原 $\chi^*$ 在 $3/2$ 线上计算

$$
M^{-1/2}\sum_n\Lambda(n)\chi^*(n)v(n/M)=
 \frac1{2\pi i}\int_{(3/2)}-\frac{L'}{L}(s,\chi^*)M^{s-1/2}W(s)K_T(s-1/2)\,ds .
$$

移到 $-1/2$ 线。由[本原特征函数方程](https://dlmf.nist.gov/25.15)，最左积分的对数导数 $\ll\log(d_\chi(2+|t|))$，对偶边在绝对收敛的 $3/2$ 线，奇特征的 Gamma 因子在所用左边界无极点。余积分 $O_w(L/M)$。只有非平凡零点的负留数，平凡零点从 $-1$ 开始，奇特征无主特征极点。

具体的横线选择如下。对两种符号分别在高度 $[j,j+1]$ 内避开相距 $\le c_0/\log(d_\chi(j+2))$ 的零点纵坐标，取 $c_0$ 足够小，由[单位壳计数](ZERO-HEIGHT.md)可行。对完备函数的 Hadamard 对数导数与 $2+it$ 处作差，距离 $>1$ 的纵坐标项按 $O((t-\gamma)^{-2})$ 求和，近项逐项 $O(\log(d_\chi(j+2)))$。合计 $O(\log^2(d_\chi(j+2)))$，Gamma 项用 Stirling，横边趋零。这是[经典显式公式的移线方法](https://terrytao.wordpress.com/2014/12/09/254a-notes-2-complex-analytic-multiplicative-number-theory/)。无需在恰好高度 $T$ 的直线上估计对数导数。

对 $|\gamma|>T$ 的留数，用 $|M^{\rho-1/2}|\le\sqrt M$、$\sum_\rho |W(\rho)|\ll_w L$ 和滤波器界，得 (1) 最后一项。去掉 $p\mid M,\ p\nmid d_\chi$ 的 Euler 因子时按 (3) 求和。每个 $p$ 的 $p^k\le M$ 部分乘 $\log p$ 后至多 $O_w(L)$，更高幂按几何级数至多 $O_w(\log p)$，合计 $O_w(M^{-1/2}L^2)$。此步不能用紧支撑下的单幂结论。

## 3. 改权误差必须在特征侧合并

对每个单位类 $a$ 记

$$
U_a=\sum_{n\equiv a\bmod M}\Lambda(n)(1+n/M)^{-3/2}.
$$

逐个 $n=a+jM$ 用 $\Lambda(n)\le\log n$ 得 $\max U_a\ll L$。所有类总和 $\ll M$，由 Chebyshev 估计在倍长段求和。全特征正交和 (3) 现在给

$$
\|P(v)-P(w)\|_-^2
 \le \frac{2}{M}\sum_a\left|\sum_{n\equiv a\bmod M}\Lambda(n)(v-w)(n/M)\right|^2
 \ll_{w,A}\frac{T^{-2A}}M \sum_a U_a^2\ll_{w,A} L T^{-2A}.
$$

此处先去掉非本原因子，保证各个特征对应同一份行权。若逐特征取绝对值，首项会损失约 $\sqrt M$。这就证明了 (1)。

一般实权也有 $\|P(w)\|_-\ll_w\sqrt L$。平方误差用 $2\|P\|_- \|P+Z^\#\|_-+\|P+Z^\#\|_-^2$。对称权下，经典素数定理带任意对数幂余项和分部求和给 $D_w=c_w L+\ell_w+O_{w,B}(L^{-B})$，高次幂与非单位项如[高度篇第 1 节](ZERO-HEIGHT.md)处理。得 (2)。若低处都在临界线上，$Z^\#_T-Z_T$ 在 $|\gamma|\le T/4$ 部分至多 $O_w(L e^{-T/4})$，余部由单位壳计数与 $W$ 衰减给 $O_{w,A}(LT^{-A})$。这给出低处核验推论。

## 4. 更低高度，用可计算的对角修正

对固定对称 $w$ 和任意整数 $J\ge3$，存在一族实对称光滑权 $w_n$，支撑在同一内紧区间，使得取

$$
T=C\log L,\quad n=\lfloor aT/16\rfloor,\qquad C=C(w,J,B)\text{ 充分大},
$$

有

$$
\boxed{\ G^p_w=c_{w_n}L+\ell_{w_n}-\mathbb E^-|Z^\#_{\chi,T}(w_n)|^2
        +O_{w,J,B}(S n^{-J}+L^{-B}).\ } \tag{4}
$$

$S\ll\log L$，故允许任意固定 $(\log L)^{-b}$ 精度。低处全在线时仍可去掉滤波器。若另有原文 GRH，则估计原始 $C_w$ 时要把
$(c_w-c_{w_n})L+\ell_w-\ell_{w_n}$ **加回**测得的平方均值。这一项可能远大于常数。未得到固定原权在该高度直接硬切的同精度结论。

证明。固定 $a>0$ 小到将原支撑向两边各扩 $Ja$ 仍在 $(0,1)$ 内。令 $B_n$ 为 $n$ 份 $[-a/n,a/n]$ 均匀概率密度的加法卷积，$R_n f=B_n*f$。取

$$
w_n=\big[I-(I-R_n)^J\big]w
 =\sum_{j=1}^J(-1)^{j+1}\binom Jj R_n^j w .
$$

$w_n$ 允许变号，反射乘积仍为平方。对称核方差 $a^2/(3n)$，Taylor 公式与导数交换给
$\|w_n-w\|_\infty\le (a^2/(6n))^J\|w^{(2J)}\|_\infty$。每个固定阶的导数一致有界。对第 $n$ 阶导数，给前 $n$ 个盒核各分一个分布导数，单核导数总变差 $n/a$，得
$\|w_n^{(n)}\|_1\le (2^J-1)(n/a)^n\|w\|_1$。对 $n\ge2$，在上述闭带内将 Mellin 积分按 $u$ 分部积分 $n$ 次，分母为 $s(s+1)\cdots(s+n-1)$，分子权 $u^{\sigma+n-1}\le1$，于是

$$
|W_n(\sigma+it)|\ll_{J,w}
   \left(\frac{n}{a|t|}\right)^n
 \le 4^{-n}\left(\frac{T}{4|t|}\right)^n\qquad(|t|\ge T/4).
$$

重做 (3) 时误差成为 $O_{w,J}(\exp(-c_{w,J}T))$，临界线上消掉滤波器的尾部也为 $O_{w,J}(L\exp(-c_{w,J}T))$。选 $C>2$ 并足够大，(1) 的双指数尾也小于任意固定对数幂，得 (2) 对 $w_n$ 的版本。对角 PNT 只用固定阶范数。最后由[两条一次式上界筛](../assets/SIEVE-OVERLAP.md)对 $m,M-m$ 有 $(f*f)(M)\ll MS$，故 $|G^p_w-G^p_{w_n}|\ll_{w,J} S n^{-J}$。这一步在对角已分离后进行，证明 (4)。

## 5. 实部精度、对称性与代价

$T=L^\epsilon$ 或第 4 节的 $C\log L$ 下，若清单无遗漏，每个复零点误差至多 $h\le1/L$，沿小线段用 $M^{\Re s-1/2}\ll\sqrt M$、$K_T$ 和一阶导数在带内有界、$W,W'$ 一致快速衰减，得每个向量分量误差 $\ll_w h\sqrt M\,L^2$。因此 $h\ll M^{-1/2}L^{-B-5/2}$ 足以把均方误差限制为 $O(L^{-B})$，按此保守界每个坐标约需 $\frac12\log_2 M+O_{B,\epsilon}(\log\log M)$ 位。阈值不确定项在 $T\pm1$ 可按双指数尾处理。未经验证的漏项、重数错误和误判实部均须另计。

同一个本原函数的零点有 $\rho\leftrightarrow1-\bar\rho$ 对称性。设 $b=|\beta-1/2|$。将这样的一对同时投到 $1/2+i\gamma$ 时一次项相消，二阶 Taylor 给出每对误差

$$
\ll_{w,j} b^2 L^2 M^b(1+|\gamma|)^{-j}.
$$

这里用的是滤波器前两阶导数的一致界。可以按实际偏移逐对收费，不能假定 $M^b$ 自动微小。跨特征共轭与同特征关于临界线的对称是两种操作。

第 4 节高度下记录量仍约为 $\varphi(M)TL/(2\pi)$。与[首轮的加法频率问题](ZERO-PHASE.md)相容，低高度在这里配合了整个模 $M$ 的特征族。式 (1)–(4) 均未给出平方均值比对角小固定常数的估计。
