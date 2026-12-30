# 第六轮 · 对角渐近式与同一位置的分组负贡献

整理　**Le Cao**　·　[首页](../../README.md) · [总索引](../README.md) · [衍射、频谱与临界距离](../contents/research-diffraction.md)

2026-12-16 · [索引](README.md) · [平均定理](REFLECTION-AVERAGE.md) · [不同位置](REFLECTION-OFF.md)

B 类纸面证明。$M$ 为充分大偶数，$D=\lfloor M^{1/3}\rfloor$，$L=\log M$。本篇所有配对都按有序项计。第 1 节对一般 $M$ 成立，第 3–5 节的分组常数先对 $M=4^k$ 计算。证明只使用单列 $\Lambda$ 的平均分布，不预设素数对猜想。

## 1. 二阶矩的对角项

按 $d_1=d_2$ 定义

$$
V_{\rm diag}=\sum_{r\ge2}r\sum_{D<d<M/r}\mu(d)^2\Lambda(M-rd)^2.
$$

逐个 $r$ 至多 $M/r$ 行，$r<M^{2/3}$，直接得 $V_{\rm diag}\le M^{5/3}L^2$。还可求出低一阶对数的主项。对每个固定 $A>0$，

$$
\boxed{\quad V_{\rm diag}
 =\frac{M^2}{2D}\frac{\varphi(M)}M\left(L-\frac32\right)
 +O_A\left(\frac{M^2}{D L^A}\right).\quad} \tag{1}
$$

为后续说明细节。写

$$
B_M(q)=\sum_{\substack{n<M\\ n\equiv M\bmod q}}(M-n)\Lambda(n)^2,\quad
 J_M=\int_1^M(M-t)\log t\,dt
     =\tfrac12 M^2(L-3/2)+O(M).
$$

对任意固定 $K,B>0$，

$$
\sum_{q\le D L^K}\left|B_M(q)-\mathbf1_{(q,M)=1}\frac{J_M}{\varphi(q)}\right|
 \ll_{K,B} M^2 L^{-B}. \tag{2}
$$

对互素类用 [Bombieri–Vinogradov 定理，Tao 讲义定理 17](https://terrytao.wordpress.com/2015/01/10/254a-notes-3-the-large-sieve-and-the-bombieri-vinogradov-theorem/)。列明固定端点版如何使用。取步长 $M/L^J$，$J>B+6$，在所有正网点 $x$ 都有 $DL^K\le x^{1/2}/\log^C x$，任意固定 $C$ 均可。互素平均的分子与 $x$ 相差 $O_H(x/\log^H x+L^2)$，由素数定理和删去模数底数的幂得到。用 $\sum_{q\le M}1/\varphi(q)\ll L$，先取所需指数大于 $B+J+6$，对网点求和后仍足够。相邻端点之间逐模数粗付 $O(L(M/(qL^J)+1)+M/(\varphi(q)L^J))$，也覆盖第一个短段。这样得到对任意实端点的界。权 $(M-t)\log t$ 的总变差和上确界 $O(ML)$，故可部分求和。$\Lambda(n)\log n$ 与 $\Lambda(n)^2$ 之差只在真幂，逐模数粗付 $O(M^{3/2}L^2)$ 仍有幂次节省。对非互素类，只有 $n=p^j,\ p\mid M$，逐模数 $O(ML^3)$ 足够。

添入 $r=1$ 多 $O(ML^2)$，换序得到 $\sum_{d>D}\mu(d)^2 B_M(d)/d$。$d>DL^K$ 时按 $\sum_{r<M/d} rL^2\ll M^2 L^2/d^2$ 取尾，$K$ 可任意增大。用 (2)，再补上主项尾，只需

$$
\sum_{d>D}\frac{\mu(d)^2\mathbf1_{(d,M)=1}}{d\varphi(d)}
 =\frac{\varphi(M)}{MD}+O_\eta(D^{-3/2+\eta} M^\eta)
 \tag{3}
$$

其中 $\eta>0$ 可任意小。令 $f(d)=\mu^2(d)\mathbf1_{(d,M)=1} d/\varphi(d)=1*h(d)$，此处 $*$ 是 Dirichlet 卷积。$p\nmid M$ 时 $h(p)=1/(p-1),\ h(p^2)=-p/(p-1)$，$p\mid M$ 时局部多项式为 $1-z$。故 $\sum |h(d)|d^{-1/2-\eta}\ll_\eta M^\eta$，$\sum h(d)/d=\varphi(M)/M$。前者在 $p\mid M$ 处可逐个大素数用 $1+p^{-1/2-\eta}\le p^\eta$。由取整和部分求和即得 (3) 与 (1)。将 $D$ 换成 $D/j$、$j$ 为固定正整数，或在有限个素数改变 $f$ 的有界局部因子，证明不变，主系数按新局部平均更换。

## 2. 两个充分条件与取负部分

令 $S=\{3,5,7,11\}$，$P_S=1155$，$\mathcal A$ 为只含这些素因子的正整数，含 1。按 $r=sa$ 唯一分解，$(s,P_S)=1,\ a\in\mathcal A$，即 $s=r_S$。记

$$
T_s=\sum_{a\in\mathcal A,\ sa\ge2}\log(sa) C_{sa},\qquad
 W=\sum_{(s,P_S)=1}sT_s^2,\quad W_-=\sum_s s[-T_s]_+^2.
$$

$R=\lfloor(M-1)/(D+1)\rfloor$，$\delta_S=\prod_{p\in S}(1-1/p)$。由容斥

$$
\left(\sum_s[-T_s]_+\right)^2\le W_-\sum_{s\le R,(s,P_S)=1}\frac1s
 =W_-\left(\tfrac23\delta_S L+O(1)\right).
 \tag{4}
$$

因此 $W_-\le(3/(2\delta_S)-\epsilon) M^2/L$ 足以推出所求 $\sum_s[-T_s]_+\le M$。也可取

$$
A_s=\sum_{2\le sa\le R,\ a\in\mathcal A}\frac{\log^2(sa)}{sa},\qquad
 V_{\rm proj}^-=\sum_{A_s>0}\frac{[-T_s]_+^2}{A_s}.
$$

则 $V_{\rm proj}^-\le\sum_{A_s>0}T_s^2/A_s\le V$，所求总负部平方至多 $(\sum_s A_s)V_{\rm proj}^-$。故 $V_{\rm proj}^-\le(81/8-\epsilon)M^2/L^3$ 也足够。只是对负方向的固定常数要求。组内相反号可完全隐去，不能反推 $V$ 小。

另有只用组间符号的精确公式

$$
2\sum_s[-T_s]_+=\sum_s|T_s|-\sum_s T_s,\quad
 E-\sum_s|T_s|=2\sum_s\min\left\{\sum_a[\log(sa)C_{sa}]_+,\ \sum_a[-\log(sa)C_{sa}]_+\right\}.
$$

这些是判据，不是已经证明的点态常数。由于 $\sum_{a\in\mathcal A}1/a=\delta_S^{-1}$，组内 Cauchy 给 $W\le\delta_S^{-1}L^2 V$，故[平均定理](REFLECTION-AVERAGE.md)适用于上述量。

## 3. 严格负贡献定理

把 $W$ 中的两个位置写成 $n=M-sad,\ n'=M-sb d'$。令 $W_{\rm same}$ 表示 $ad=bd'$ 的全部项，$W_0$ 表示其中 $a=b$ 的自乘项。因此 $W_{\rm same}-W_0$ 是同位置、不同 $r$ 的交叉和。置

$$
B_*=\frac{M^2}{2D} L\left(\frac{2L}3\right)^2,\qquad
 K_S=\sum_{\substack{u,v\mid P_S\\(u,v)=1}}
 \mu(u)\mu(v)\min(u,v)\prod_{p\mid uv}\frac1{p^2-1}.
$$

则沿 $M=4^k$，

$$
\boxed{\quad W_0=(\tfrac12\delta_S+o(1))B_*,
 \qquad W_{\rm same}=(\tfrac12\delta_S K_S+o(1))B_*,
 \qquad 0<K_S<1 .\quad} \tag{5}
$$

因而该交叉和为 $-(\tfrac12\delta_S(1-K_S)+o(1))B_*$，有严格负主项。它来自相同的 $\Lambda(n)^2$，未利用两个不同位置的素数相关。该节算的是 $W$ 的一部分，而 $V$ 的原始定义没有不同 $r$ 的交叉项。

## 4. 逐乘积证明

唯一写成 $a=\ell/u,\ b=\ell/v$，其中 $\ell=[a,b]\in\mathcal A,\ (u,v)=1$。同位置恰要求 $d=ut,\ d'=vt$。非零项上 $u,v$ 各平方自由，故 $uv\mid P_S$，且 $(t,uv)=1$。严格下限变成

$$
t>D/\min(u,v),\qquad s\ell t<M,\qquad
 \mu(d)\mu(d')=\mu(u)\mu(v)\mu^2(t).
$$

$s=1,a=1$ 或 $s=1,b=1$ 的项由对数为零自动剔除，不定义 $C_1$ 也可。于是 $W_{\rm same}$ 对每个 $\ell,u,v$ 的贡献是

$$
\mu(u)\mu(v)\!
 \sum_{\substack{t>D/\min(u,v)\\(t,uv)=1}}\mu^2(t)
 \sum_{\substack{s<M/(\ell t)\\ (s,P_S)=1}}
 s\log(s\ell/u)\log(s\ell/v)\,\Lambda(M-s\ell t)^2 .
 \tag{6}
$$

先将 $\ell$ 限至 $L^K$，$t$ 限至 $DL^K$。用 $\sum_{s<Y}s\le Y^2$、两对数和 $\Lambda^2$ 合计 $\ll L^4$，$\sum_{\ell>L^K}\ell^{-2}\ll L^{-K}$ 得总尾 $O_S(M^2 L^{4-K}/D)$。再去掉 $s<M^{2/3}/L^J$ 的部分。用 $\sum_{\ell\in\mathcal A}1/\ell\ll_S1$ 和 $t<M/(s\ell)$，代价 $\ll_S M^{5/3} L^{4-J}$。取固定 $K,J\ge6$。剩余两对数均为 $(2/3)L+O_{J,K,S}(\log L)$。换成常数后可补回刚删的短 $s$，因为同一粗界仍有效。换权的相对误差 $O(\log L/L)$ 按每个 $u,v$ 的非负无对数和估计，下步给其主量上界，故不会因有符号相消而扩大。

令 $m=\ell t$。无对数内和精确为

$$
\frac1m\sum_{e\mid P_S}\mu(e)B_M(em).
$$

套用 (2)，因 $m\ge D/P_S$，同一模数的重数至多 $O_S((1+\log L)^4)$，总误差可任取对数节省。$M=4^k$ 时只保留奇 $t$，主项为

$$
\frac{J_M}{(\ell t)^2}\frac{\ell t}{\varphi(\ell t)}
 \prod_{\substack{p\in S\\p\mid\ell t}}(1-1/p)
 \prod_{\substack{p\in S\\p\nmid\ell t}}\left(1-\frac1{p-1}\right).
$$

现在对 $t$ 作 (3) 型平均，权含 $\mu^2(t)\mathbf1_{(t,2uv)=1}$。2 的因子为 $1/2$，$S$ 外的奇素数因子为 1，$p\in S$ 有三种局部平均。

|条件|局部平均|
|---|---:|
|$p\nmid\ell$|$(1-1/p)(p-2)/(p-1)+(1/p-1/p^2)=1-1/p-1/p^2$|
|$p\mid\ell,\ p\nmid uv$|$1-1/p^2$|
|$p\mid uv$|$1-1/p$|

求和下限使每项多出 $\min(u,v)/D$。对 $\ell$ 补回无穷几何级数，$p\nmid uv$ 时合计局部系数
$1-1/p-1/p^2+(1-1/p^2)/(p^2-1)=1-1/p$。
$p\mid uv$ 时只有正幂，得到 $(1-1/p)/(p^2-1)$。于是得到 (5) 的常数。限制 $a=b$ 只留 $u=v=1$。

## 5. 不用浮点判定常数符号

记 $b_p=1/(p^2-1)$。由 $\min(u,v)=\sqrt{uv}\exp(-|\log(u/v)|/2)$ 及 Cauchy 分布的 Fourier 变换，

$$
K_S=\frac1{2\pi}\int_{\mathbb R}
 \prod_{p\in S}\left(1-2\sqrt p\,b_p\cos(\xi\log p)\right)
 \frac{d\xi}{1/4+\xi^2}>0 .
$$

每个因子严格正。上界按 $uv$ 的底数个数看。一次贡献 $-2\sum b_p$，二次贡献为 $2\sum_{p<q}(1+p)b_p b_q$。对四个指定素数逐项有 $(1+p)\sum_{q>p}b_q<1/3$，最大者至多 $4(1/24+1/48+1/120)<1/3$。三次项全负，四次项至多 $16\sqrt{1155}/(8\cdot24\cdot48\cdot120)<1/1000$。故 $K_S<1$。

**还剩的量。** 若 $ad\ne bd'$，(6) 中不再出现 $\Lambda^2$，不能移用此证明。甚至把全部同位置贡献删掉，所省也只是 $M^{5/3}L^3=o(M^2/L)$。要在 (4) 的尺度获得逐点结果，必须另控不同位置的贡献，或证明负方向的投影更小。

## 6. 一般偶数会使哪些分组素数失效

令 $S_M=\{p\in S:p\nmid M\}$。沿全部大偶数，式 (5) 的两个主项可改为

$$
W_0=(1+o(1))\frac{\varphi(M)}M\delta_{S_M} B_*,
 \qquad W_{\rm same}=(1+o(1))\frac{\varphi(M)}M\delta_{S_M}K_{S_M} B_* .
$$

空积以及 $K_\emptyset$ 均取 1。事实上 (2) 杀掉 $(e\ell t,M)>1$ 的主项。对 $p\mid M$ 强制 $\ell,t$ 均不含 $p$，$p\in S$ 时也只能取 $p\nmid e$，所以 $p$ 总共只贡献 $1-1/p$。其余底数同第 4 节。式 (3) 的误差有幂次余量，粗截尾允许加大 $J,K$，$\varphi(M)/M\gg1/L$ 足以保证相对误差趋零。对任一非空子集，第 5 节的正性和严格小于 1 仍成立，四次项只在全体时出现。因此只有 $S_M$ 非空才保证这一级出现固定比例负交叉项。

## 7. 从负部条件到真配对

用 $\Lambda=\mu*\log$ 的乘法恒等式，按 $d\le D$ 和 $d>D$ 分开，得

$$
(\Lambda*_{\rm add}\Lambda)(M)= A_D(\Lambda)+\sum_s T_s,
 \qquad
 A_D(\Lambda)=M\mathfrak S(M)+O_A(ML^{-A}).
$$

第一式中 $A_D$ 定义见[两批标记篇第 5 节](REFLECTION-MASK.md)。第二式的低模数推导见[相位方向边界篇第 1 节](../research-quantum/PHASE-MOBIUS-EDGE.md)。要点是用 BV 控制权 $\log((M-n)/d)$，并在 $\sum_{(d,M)=1}\mu(d)d^{-z}/\varphi(d)$ 提出 $1/\zeta(1+z)$。零阶值为 0，一阶导数为 $\mathfrak S(M)$，余因子的绝对矩控制截尾。

对偶数 $\mathfrak S(M)\ge 2\prod_{p>2}(1-1/(p-1)^2)>1$。最后严格间隙无需小数常数，因将乘积放宽至所有整数 $j\ge2$ 的 $1-1/j^2$ 得 $1/2$，至少 $j=3$ 被额外加入。真幂端点贡献 $O(M^{1/2}L^2)$。故 $N_S=\sum[-T_s]_+\le M$ 已足以推出固定比例的真配对对数权下界。该推论是 D 类，所需的逐偶数 $N_S$ 界未证。按总和也有 $N_S\ge[-\sum_s T_s]_+$，单纯换分组无法突破这一限制。
