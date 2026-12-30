# 第七轮 · 真实非对角核的近邻上界与远距离反例

整理　**Le Cao**　·　[首页](../../README.md) · [总索引](../README.md) · [素数分拆、量子方法与筛法](../contents/research-quantum.md)

2026-12-16 · [分组公式](PHASE-MOBIUS-CUBES.md) · [两段扰动](PHASE-MOBIUS-PROXY.md) · [信息几何方向的平方判据](../research-geometry/GROUP-ENERGY.md)

## 1. 先按位置合并

固定 $S=\{3,5,7,11\}$，$R=\lfloor(M-1)/(D+1)\rfloor$。令 $k_s(n)$ 为 [式 (2)](PHASE-MOBIUS-CUBES.md) 中 $n=sbv$ 的 $K_s(b,v)$，无该项时取零。$s\mid n$ 且 $|k_s(n)|\le 16L$，这里已把同一乘积的不同分解全部干涉完毕。对 $a_s\ge0$ 束缚在 $a_s\le s$，置

$$
\mathcal Q_a(w)=\sum_{s\le R}a_s T_s(w)^2,\qquad
 K_a(n,n')=\sum_s a_s k_s(n)k_s(n').
$$

乘积 $w(M-n)w(M-n')$ 与此核对所有位置的和正好是 $\mathcal Q_a$。对实权 $|w|\ll L$，对角代价 $\ll ML^4\sum_{s\le R}a_s/s$。下文非对角均为有序对。记距离在 $(0,H]$ 的贡献按**每个 $s$ 每个位置对先取绝对值**为 $\mathcal B_a(H;w)$，更远的贡献保留符号记 $\mathcal O_a(>H;w)$。

## 2. 无条件逐目标近邻上界

对任意充分大偶数，真表有

$$
\begin{array}{ll}
 \mathcal B_s(H;\Lambda)\ll_\epsilon MH L^3,
          & M^{2/3+\epsilon}\le H\le M,\\
 \mathcal B_{\lfloor\sqrt s\rfloor}(H;\Lambda)\ll MH L^2,
          & M^{3/5}\le H\le M .
 \end{array}\tag{1}
$$

下标 $s$ 表示整套价格为 $a_s=s$。证明如下。若 $y=M-n$ 为高次素数幂或为整除 $M$ 的素数，该端至多有 $M^{1/2+o(1)}$ 个位置。每个 $n$ 只对应 $M^{o(1)}$ 个 $s$，每个 $s$ 至多 $2\lfloor H/s\rfloor$ 个不同位置 $n'$。故两端所有这类项总共 $\ll M^{1/2+o(1)}H$。余下均为素数，必有 $(s,M)=1$。

在第一行，对全部 $s\le R$，按 [Brun–Titchmarsh 短区间界](https://dms.umontreal.ca/~andrew/PDF/Book.To1.4.pdf#page=44) 对 $y$ 取整段，对 $y'$ 取 $y\pm H$ 内的区间，$\log(H/s)\gg_\epsilon L$。两处对数权和分别 $\ll M/\varphi(s),H/\varphi(s)$，故只需

$$
ML^2 H \sum_{s\le R}\frac{s}{\varphi(s)^2}\ll MH L^3.
$$

最后由 Euler 乘积每个素数的因子 $1+1/p+O(1/p^2)$。区间越界时直接扩大到同长度的正整数区间。第二行对 $s\le M^{1/2}$ 同理，$\sum_{s\ge1}\sqrt s/\varphi(s)^2<\infty$。更大的 $s$ 用 $M/s$ 与 $2H/s$ 计位置，至多 $O(MHL^4\sum_{s>M^{1/2}}s^{-3/2})$，也已足够。因排除了同一位置，$H<s$ 时不收额外的 1。

由此得到两个缩小后的逐目标充分条件。任取固定 $\delta,\epsilon>0$，以下任一项成立即有 $N_S<M$：

$$
\begin{aligned}
 \mathcal O_s(>M/L^{4+\delta};\Lambda)&\le(231/64-\epsilon)M^2/L,\\
 \mathcal O_{\lfloor\sqrt s\rfloor}(>M^{2/3}/L^{2+\delta};\Lambda)
       &\le(77/64-\epsilon)M^{5/3}.
 \end{aligned}\tag{2}
$$

确实第一行对角 $O(M^{5/3}L^4)$，第二行对角 $O(M^{4/3}L^4)$。近邻分别为 $o(M^2/L)$ 和 $o(M^{5/3})$。余下用 $N_S^2\le\sum_{s\le R,(s,Q)=1}a_s^{-1}\mathcal Q_a$。两种倒数和的主项分别为 $(64/231)L$ 与 $(64/77)M^{1/3}$，由 $\varphi(1155)/1155=32/77$ 直接积分得出。式 (2) 的右端取自几何方向的判据，这里只改必须估计的位置范围。两个远距假设仍未证明。

## 3. 大偏差可以全部留在远距离

令 $\lambda_M=\varphi(M)/M$。对[替代表篇第 7 节](PHASE-MOBIUS-PROXY.md)的 $w_2$，取价格 $a_s=s$，甚至只保留其中 (9) 使用的 $s=pu$，形成子核 $K^{\rm sub}$。为免与第 5 节的正负系数混淆，$\lambda_M$ 只表示密度。存在固定 $\xi>0$ 使

$$
\boxed{\quad
 \mathcal O^{\rm sub}_s(>\xi M\lambda_M^2;w_2)
             \gg M^2 L^3\lambda_M^2 .
 \quad}\tag{3}
$$

同一估计也适用于全核的实权版本。特别在 $4^k$ 上，位置距离可要求超过目标的固定正比例。证明不假定每对都为正，只保证有序带符号和。

由替代表篇的 (9) 和末节，小余因子扩展后的子集已经给
$\sum_{\rm sub}|T_s|\gg ML^2\lambda_M$。用 $\sum_{s\le R}1/s\ll L$ 反推 $\mathcal Q_s^{\rm sub}\gg M^2 L^3\lambda_M^2$，全核也成立。两者对角均可忽略。对实权，任意长度 $H=\xi M\lambda_M^2$ 的区间上，用预筛展开给

$$
\sum_{\substack{n\in I\\s\mid n}} W(M-n)\ll H/\varphi(s)
 \qquad (s\le R).
$$

这里 $H/s\ge M^{1/3-o(1)}$，预筛展开只花 $M^{o(1)}$ 的取整误差，主项常数与固定 $\xi$ 无关。若小素因子使整列为零，该上界自动成立。$W_2\le2W$。补幂及小端真值涉及 $O(\sqrt M L)$ 个位置，可按第 2 节异常端的估计处理。故近邻绝对代价 $\ll \xi M^2L^3\lambda_M^2$。取 $\xi$ 足够小就得到 (3)。

零一版对于该子核也成立。这里 $s=pu\le M^{1/5+1/12}=M^{17/60}<M^{3/8}$，第 4 节构造的前缀舍入误差 $O(L^{3/2}\sqrt{M/s+1})=o(H/s)$ 一致，故区间上界保留。若全核也要零一化，可在选表时一并对全部 $s\le R$ 的指定类和前缀施加上述浓度事件，事件数仍为多项式量，$M/s\gg M^{1/3}$ 时相对误差仍趋零，因而存在满足全核版本的同一对表。

这说明消除同一整数上的所有重计、估完对角甚至略去一条宏观近邻带，仍不足以从所列低模数检验推出 (2)。第 2 节的真表上界与第 3 节的替代表下界各有自己的量词。
