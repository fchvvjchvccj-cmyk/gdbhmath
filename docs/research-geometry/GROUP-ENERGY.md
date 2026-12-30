# 给联合筛法的受限权不等式

整理　**Le Cao**　·　[首页](../../README.md) · [总索引](../README.md) · [几何恢复、观测与容量](../contents/research-geometry.md)

第六轮 · [精确对偶](GROUP-FLOW.md) · [短模数与几乎所有偶数](GROUP-SIEVE.md) · [有限检验](ROUND6-VERIFY.md)

## 1. 把任意最坏权归入一个核

沿用 $R=\lfloor(M-1)/(D+1)\rfloor,\ D=\lfloor M^{1/3}\rfloor$。$s$ 遍历 $J$，$a$ 遍历 $S$ 光滑数。先按原位置 $n=rd$ 合并同一组的系数

$$
k_s(n)=\sum_{sa\mid n,\ n/(sa)>D}\mu(n/(sa))\log(sa),\quad
 T_s=\sum_{n<M}k_s(n)\Lambda(M-n).
$$

若 $s\nmid n$ 则为零。否则写 $n=sam$，$(m,W)=1$，$a$ 为 $n/s$ 的全部 $S$ 光滑部分。精确地

$$
k_s(n)=\mu(m)\sum_{\substack{b\mid(a,W)\\ bm>D}}\mu(b)\log(sa/b). \tag{1}
$$

因为 $n/(sa')=bm$ 非零贡献只容许平方自由的 $b\mid a$，且 $a'=a/b$。这里允许 $s$ 与 $m$ 有公因子。特别地

* $m>D$ 时，$a=1$ 给 $\mu(m)\log s$，$a=p^j,j\ge1$ 给 $\mu(m)\log p$，$a$ 含两个或更多菜单素因子则整行消失。由 $\sum_{b\mid a}\mu(b)$ 与 $\sum_{b\mid a}\mu(b)\log(a/b)=\Lambda(a)$ 即得。
* $m\le D/W$ 时没有贡献。余下的 $D/W<m\le D$ 必须保留截断，不能套用上一条。若 $a$ 含 $p$，可配对 $b,pb$，各对的系数除去 $\mu(m)\mu(b)$ 后为

$$
\log p\,[bm>D]-\log(sa/(pb))\,[D/p<bm\le D].
$$

其中 $b\mid(a,W)/p$。所以带 $\log s$ 的余项只出现在一个精确的乘法区间内。该式与[联合筛法的 Möbius 窗口配对](../research-quantum/CROSS-PAIR-MOBIUS-WINDOW.md)可对照，本文多保留了 $\log p$ 项。

对没有分组限制的任意 $u_r$，上述 $a'$ 之间会出现不同价格。先合并再估计可直接消掉多底项。这个抵消机制不需要 $u_s$ 随 $s$ 光滑。边界层及 $a=1$ 的粗糙部分仍有未控制的素数反射关联。

## 2. 一个无须读取符号或总配对数的充分条件

预设正价格 $w_s$。写

$$
B=\sum_s 1/w_s,\quad
 Q=\sum_s w_s T_s^2,\quad
 K(n,n')=\sum_s w_s k_s(n)k_s(n'),\qquad V=\sum_sT_s .
$$

对全部 $0\le u_s\le1$，由带权 Cauchy 分别作用于 $u$ 及 $u-1/2$，得到

$$
N_S\le \min\{\sqrt{BQ},(\sqrt{BQ}-V)/2\}. \tag{2}
$$

第一项可直接使用，不需要 $V$ 的任何真配对下界。第二项需要同一算术表的有符号总量。定义

$$
\mathcal O_w=\sum_{n\ne n'<M} K(n,n')\Lambda(M-n)\Lambda(M-n').
$$

这里两下标都从 1 开始，非对角按有序对计。对角是**同一原位置**，包括不同 $r,d$ 产生同一乘积的所有交叉项。对固定 $S$ 和 $0\le\alpha\le1,\ w_s\le s^\alpha$，

$$
0\le Q-\mathcal O_w\ll_S M R^\alpha L^5. \tag{3}
$$

若 $\alpha>0$ 可将 $L^5$ 换成 $O_\alpha(L^4)$。证明对每一 $s,n$，(1) 至多有 $2^{|S|}$ 项。展开前先用平方和界，$\Lambda,\log r\le L$，得到

$$
Q-\mathcal O_w
 \le 2^{|S|}L^4\sum_{s\le R}s^\alpha
         \sum_{a\in\mathcal A_S,\ a\le R/s}\frac{M}{sa}.
$$

内层的光滑倒数和被 $\prod_{p\in S}(1-1/p)^{-1}$ 控制。若 $S$ 增长，必须保留这两个因子，或改用除数个数上界 $M^{o(1)}$，仍足以使对角乘以下列 $B$ 为 $o(M^2)$。后一做法直接取每个 $(s,n)$ 至多 $\tau(n)$ 项，光滑倒数和至多 $1+\log R$。这里 $\tau(n)\ll_\epsilon n^\epsilon$ 可由各素幂 $j+1\le p^{\epsilon j}$ 对大素数成立、小素数单独吸收常数得到。

**推荐给筛法的两种检验。** 固定 $S=\{3,5,7,11\}$，密度 $\rho=\varphi(W)/W=32/77$。取常数 $\tau>0,\epsilon>0$，下表每行单独足以证明 $N_S<\tau M$ 对充分大的相应目标成立。

|价格|$B$ 的主项|只需证明的单侧不等式|
|---|---|---|
|$w_s=s$|$(2\rho/3)L$|$\mathcal O_w\le(231\tau^2/64-\epsilon)M^2/L$|
|$w_s=\lfloor\sqrt s\rfloor$|$2\rho M^{1/3}$|$\mathcal O_w\le(77\tau^2/64-\epsilon)M^{5/3}$|

用等差周期计数分部求和即得 $B$，第二行取整误差为 $O_S(\log R)$。由 (2)(3) 直接推出表内结论。取 $\tau=1$ 即响应协调猜想，取 $\tau=2C_2-\delta>0$ 给所需的固定余量。**这里只需要非对角的上界，尚未证明这两条逐偶数估计。** 分组约束进入核 $K$，只有 $s\mid(n,n')$ 才可能贡献。当两个位置互素时只留 $s=1$，此时 (1) 中连 $a=1$ 也为零。该核完全不读取反射两端均为素数的行。

## 3. 只用对数个二次量，避免预设单一衰减率

令 $J_i=J\cap[2^i,2^{i+1})$，$m_i=|J_i|$，$Q_i=\sum_{s\in J_i}T_s^2$，$V_i=\sum_{s\in J_i}T_s$，忽略空段。则

$$
\mathcal D=\sum_i\sqrt{m_iQ_i},\qquad
 N_S\le\mathcal D,\qquad
 N_S\le(\mathcal D-V)/2 . \tag{4}
$$

$\mathcal D$ 是在所有分段常数价格中优化 $\sqrt{BQ}$ 的精确下确界。Cauchy 给下界，$w_i=\sqrt{m_i/Q_i}$ 达到，$Q_i=0$ 时取极限。完全可以预设各段的二次读数，事后按读数合成。无需预选实际负组。把每个 $Q_i$ 写为非对角加对角，则舍去对角后只取非对角正部，对 $\mathcal D$ 的上估另付

$$
\sum_i \sqrt{m_i Q_{i,\mathrm{diag}}}
 \le\sqrt{|J|\sum_i Q_{i,\mathrm{diag}}}
 \le M^{5/6+o(1)}.
$$

这给出不固定 $S$ 时仍有用的充分条件。二次读数的生成成本必须另计。若从 $T$ 直接生成它们，本身没有减少生成 $T$ 的成本。

**有限样本。** 对 $S=\{3,5,7,11\}$，下列是含舍入余量后再向上取整的上界。$\mathcal D/M$ 单独就能证 $N_S<M$，不使用 $V$ 或真实配对。最后一列另给 $V$。见[复核](ROUND6-VERIFY.md)。

|$k$|组数|$\mathcal D/M$ 上界|$(\mathcal D-V)/(2M)$ 上界|
|---:|---:|---:|---:|
|7|263|0.750764|0.271036|
|8|665|0.861393|0.398006|
|9|1676|0.993624|0.322393|
|10|4272|0.839477|0.361271|
|11|10759|0.784140|0.382462|
|12|27130|0.769016|0.310603|

**已知两个矩时的最优上界。** 只约束各段非空实向量的 $V_i,Q_i$，不强加额外算术实现性。省略下标，长 $m$ 的一段有

$$
\boxed{
 \sup N=\max_{0\le h\le m,\ h\in\mathbb Z}
 \left[-hV/m+\sqrt{(h-h^2/m)(Q-V^2/m)}\right].} \tag{5}
$$

对每个大小 $h$ 的负侧价格集，先减去均值 $V/m$，对零和分量取负投影。投影方向长度平方是 $h-h^2/m$。给剩余半径 $\sqrt{Q-V^2/m}$ 沿此方向取等。常数价格时目标与方向无关。有限极点与上确界可换序，故本式准确。各段独立相加即为所有这些矩可支持的最好实权保证。只给 $Q_i$ 不给 $V_i$ 时，全部取同一负值达到 (4) 第一界。若 $T$ 还受其他读数限制，不能宣称这些最坏实向量算术可达。

## 4. 低模数价格与剩余能量联合

选任意已知整除边际 $U_h=\sum_{h\mid s}T_s$，含 $h=1$。令 $P_{hs}=[h\mid s]$，取 $h\in J$，取列 $s=h$ 得三角可逆子矩阵。令 $W_0=\operatorname{diag}(w_s),\ H=PW_0^{-1}P^\top$。加权最小范数提升为 $T_0=W_0^{-1}P^\top H^{-1}U$，剩余平方半径为 $Q-U^\top H^{-1}U$。准确有

$$
\sup_{\substack{PT=U\\ T^\top W_0T\le Q}}N_S
 =\max_{u\in\{0,1\}^J}\left\{-u^\top T_0+
 \sqrt{Q-U^\top H^{-1}U}
 \sqrt{u^\top(W_0^{-1}-W_0^{-1}P^\top H^{-1}PW_0^{-1})u}\right\}. \tag{6}
$$

按每个极点在加权球与核空间的交上求支撑函数即证。特别可直接用

$$
N_S\le N(T_0)+\tfrac12\sqrt{B(Q-U^\top H^{-1}U)} .
$$

因为余量为零和，价格可以先减 $1/2$。第 (6) 式的极点最大化可能昂贵，最后一式是显式替代。[算术篇](GROUP-SIEVE.md)给 $U_h$ 的独立含义和可用范围，$h=1$ 若没有独立估计则勿将其作为免费数据。
