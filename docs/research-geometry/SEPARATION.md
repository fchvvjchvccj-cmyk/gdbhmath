# 零面的分离、互补约数匹配与不增加读数的改进

整理　**Le Cao**　·　[首页](../../README.md) · [总索引](../README.md) · [几何恢复、观测与容量](../contents/research-geometry.md)

[索引](README.md) · [记号及行矩阵](KERNEL.md) · [旧跨组权第 7 节](../research-quantum/CROSS-PAIRS.md) · [原半约数和](../assets/HALF-DIVISORS.md)

## 1. 最小计数与分离

固定允许的整数行域 $\mathcal D$。域的生成需按唯一分解保留重数，也可剔除已证 $M-q$ 为合数的行。单位子集取 $w_q\in\{0,1\}$，松弛取 $0\le w_q\le1$。记 $g_q=\mathbf1_{q\in\mathbb P}$，约束为 $y-Aw\in\eta E$，$E$ 为原点对称凸紧集。对可行输入，最小化 $g^\top w$。$A_-$ 只保留合数列，松弛零像为 $K_0=A_-[0,1]^{n_-}$。若 $E$ 是范数单位球，则

$$
\operatorname{dist}_E(y,K_0)=
 \max_{h_E(\lambda)\le1}\left(\lambda^\top y-\sum_{q\ {\rm composite}}(\lambda^\top a_q)_+\right).
$$

$h_E(\lambda)=\sup_{e\in E}\lambda^\top e$。证明是对 $K_0+tE$ 作严格分离，再让 $t$ 趋近距离，反向由支撑函数不等式。故距离大于 $\eta$ 当且仅当存在严格分离。已知精确坐标时直接取截面或保留该坐标零误差，不随意加入噪声。

对任意 $\lambda$ 都有

$$
g^\top w\ \ge\ \lambda^\top y-\eta h_E(\lambda)-
 \sum_q(\lambda^\top a_q-g_q)_+ . \tag{1}
$$

将 $Aw=y-e$ 代入逐项用单位容量即可。盒误差的罚金是加权绝对值和，椭球 $E=L B_2$ 的罚金是 $\|L^\top\lambda\|_2$，允许奇异。盒误差下有限线性规划强对偶给出松弛的精确最优值。无容量时需逐列 $\lambda^\top a_q\le g_q$。若用概率权，零像是合数列的凸包。秩为 $r$ 的仿射空间里，Carathéodory 定理把凸包见证限到 $r+1$ 列，Helly 定理把有限凸约束的矛盾限到 $r+1$ 个集合。前者不保留单位容量。

整数模型可用有限子集和或布尔多项式约束 $w_q^2=w_q$，加上低阶矩矩阵半正定。真实整数见证在每一级都可行。穷尽所有多线性点指示函数的平方和相应约束乘积后，每个点的质量非负且集中在合法点上。低阶可行未必能取整。线性证书可分离整数像的凸包，单个整数孔洞未必可线性分离。相关文献见[资料](SOURCES.md)。

## 2. 三项修正和基本比较

以下以 $A$ 表示所选子集，$F(d)=\sum_A\mathbf1_{d\mid q}$。记 $r,n,x,y$ 如[矩篇](MOMENTS.md)。原下界为

$$
\ell(q)=1-r+n+xy,\qquad
 \mathcal L=S-\sum_{z\le p\le D}F(p)+\sum_{z\le a<b,\ ab<Y}F(ab)+T_\times,
$$

其中因子字母为素数，$T_\times=T_{13}+T_{23}$。按[原三项修正](../assets/CROSS-CUBE-SIEVE.md)重列单行定义

$$
\begin{aligned}
 h(q)&=\sum_{d\mid q,\,d^2\le q}\mu(d),\\
 x_\lambda(q)&=\#\{a<b:ab\mid q,\ a\le\lambda<b\le\sqrt q\},\\
 b(q)&=h(q)+x_K(q)-\ell(q),\\
 c(q)&=x_{q^{1/3}}(q)-x_K(q),\\
 j(q)&=\sum_{a,b\in\mathbb P}\mathbf1_{a^2b\mid q}\mathbf1_{\max(a^4,a^2b^2)<q}.
 \end{aligned}
$$

最后一式允许 $a=b$。记各总和为 $H_{\rm half}, X_*,X_q,B,C,J$，其中 $X_*,X_q$ 对应两种切点。逐行

$$
P=\mathcal L+B+C+J,\quad B,C,J\ge0.
$$

**复核。** $z^3>D$，半约数只剩常数、单素数和异底对。半素数、纯幂的 $h$ 为零。三因子最大者超过 $\sqrt q$ 时，余下两因子均小于 $q^{1/3}$ 且 $h=0$。全部可见于 $\sqrt q$ 时 $h=1-r$，移动切点恰好补 $r-1$，固定切点只可能少补，恰在全部因子 $\le K$ 时有差。四因子均小于 $q^{1/3}$，两切点贡献零。四底数互补给三对，$a^2b^2$ 必计 $ab=\sqrt q$，两类均 $h=0$。$a^3b$ 在 $b>a$ 时扣 1，$a^2bc$ 在 $bc>a^2$ 时扣 1，恰由拿掉 $a^2$ 后较小的剩余底数给 $j=1$。$b(q)$ 的非负性和精确结构见下一节。

令 $\mathcal L_0=\mathcal L-T_\times$。有

$$
H_{\rm half}-\mathcal L_0=E_0=W+N_\partial,\qquad
 \mathcal L-H_{\rm half}=T_\times-E_0,
$$

其中 $W$ 是[案例篇](BENCHMARKS.md)的平方根上侧素数命中，$N_\partial$ 数 $Y\le ab\le\sqrt q$ 的异底数对。故若 $H_{\rm half}$ 也已给，可取各证书的最大值。直接把 $T_\times$ 或旧半素数容量超额全加在 $H_{\rm half}+X_*$ 上会重复支付已补足的平衡三因子行。旧[容量修正](../research-quantum/FILTERS.md)只有在每行新增权不超过剩余损失，或对溢出另付 (1) 的容量代价时才可相加。

## 3. 新的边界匹配证书

取顶点

$$
\mathcal B=\{d=ab:z\le a<b,\ Y\le d\le D\},\qquad
 \mathcal C=\{p\in\mathbb P:Y\le p\le D\},\quad
 \mathcal S=\{a^2:a\in\mathbb P,\ a\ge z,\ Y\le a^2\le D\}.
$$

边只允许 $\mathcal B$ 到 $\mathcal C\cup\mathcal S$ 或两个**不同** $\mathcal B$ 点之间。端点 $d,e$ 的积须为许可合数行。可用所有 $M/2\le de<M$ 的相应边作外包，也可删除被反射端点条件排除的边。对每条边容量取 1，点容量取 $f_t=F(t)$。令 $\mu_f$ 为满足容量的最大边数，$F(\mathcal B)=\sum_{d\in\mathcal B}F(d)$。则

$$
\boxed{\quad P\ge\mathcal L+B\ \ge\
 \mathcal L+F(\mathcal B)-\mu_f.\quad} \tag{2}
$$

**证明。** 先只取积属于所选子集的全部边。每个顶点 $d$ 在一行内只有一个互补数 $q/d$，故满足点容量。同一四因子行可产生几条边，端点互不相交。放宽为任意匹配只会抬高可用的边数。检验每行 $b(q)$ 至少为 $\mathcal B$ 命中次数减该行边数。

* 半素数没有 $\mathcal B$ 命中，$b$ 是两异底数均可见的指示量。三因子若有 $\mathcal B$ 命中 $d$，则两个底数都 $<K$，第三个 $e\ge Y$。若 $e\le D$，命中由一条边抵消，$b=0$。若 $e>D$，$b=1$，没有边。其余三因子 $b=0$，包括 $a^2e$ 且 $\sqrt q<e\le D$ 时 $W$ 与失去的一条跨组边相消。
* 四因子无 $\mathcal C$ 顶点，$b=N_\partial(q)$。每个 $\mathcal B$ 命中若 $d\le\sqrt q$，直接计 1。若 $d>\sqrt q$，互补数 $e$ 在 $[Y,\sqrt q)$，属于 $\mathcal B$ 或 $\mathcal S$，与 $d$ 配成边，一次抵消一个大端。$q=d^2$ 时只出现一次异底数值对，属于小端，不设环。证明完毕。

**可去掉平方顶点，代价从 $J$ 支付。** 记删去 $\mathcal S$ 后的最大边数为 $\mu_f^0$。则 $P\ge\mathcal L+B+J\ge\mathcal L+F(\mathcal B)-\mu_f^0$。唯一需要补付的是 $a^2bc$ 中大端 $bc>a^2$ 的异底对，$a$ 允许等于 $b$ 或 $c$。此时 $a^4<q$，拿掉 $a^2$ 后 $b,c$ 不同，恰有 $j=1$。每行至多发生一次，因为两种不同平方因子同时存在只能为两底数各平方，互补仍是平方。两种图都不需读入新子集统计。精确反射图的构造另耗合数行判定，使用外包图仍然合法。

## 4. 与旧最优切点严格比较

设旧权增益为

$$
R_*=\tfrac12\max_{t\in\mathcal B\ \text{或空}}
 \left(\sum_{d\in\mathcal B,\,d\le t}F(d)-
       \sum_{c\in\mathcal C,\,c\ge M/(2t)}F(c)\right),
$$

空选择取零。即[旧式 (8)](../research-quantum/CROSS-PAIRS.md)中的 $\mathcal L_{\rm opt}=\mathcal L+R_*$。任取 $0\le f_d',g_c'\le1$ 满足

$$
f_d'+f_e'\le1\quad(de\text{ 为双合数顶点边}),\qquad
 f_d'\le g_c'\quad(dc\text{ 为跨类边}).
$$

则任一匹配上，双合数边两端共至多付 1，跨类边的正项由 $g_c'$ 抵消。未匹配的 $\mathcal B$ 容量各付至多 1。因此

$$
F(\mathcal B)-\mu_f^0\ \ge\ \sum_d f_d' F(d)-\sum_c g_c'F(c).
$$

取 $f_d'=\frac12\mathbf1_{d\le t},\ g_c'=\frac12\mathbf1_{c\ge M/(2t)}$ 恰给 $R_*$。取 $t<D/\sqrt2$ 时可把两个 $1/2$ 同时升到 1，因为两个被选正点不可能相邻。这就是直接可用的双倍增益区间。

**严格例。** 一般域选择两行 $abc$，$a,b$ 在 $\sqrt{.60}M^{1/4}$ 附近的不同窄段，$ab/D\in(.59,.61)$，$c/D\in(1.10,1.12)$。再放一行指数在 $(.30,.32,.38)$ 附近、乘积约 $.70M$ 的三异底数，和一个素数。可由素数定理选到。此时

$$
P=1,\quad H_{\rm half}=-1,\quad\mathcal L=-1,\quad
 \mathcal L_{\rm opt}=0,\quad \sum w_*=0,\quad
 \mathcal L+F(\mathcal B)-\mu_f^0=1 .
$$

这里 $w_*$ 为旧式 (6)，前两行各扣 $1/2$，第三行零。没有 $\mathcal C$ 命中且正容量 $\mathcal B$ 点无边。新证书把旧三种下界全部不能判正的输入分离。对任何数据，相对半约数和的差恰为 $T_\times-E_0+F(\mathcal B)-\mu_f^0$，没有全域严格支配 $H_{\rm half}$ 的断言。

## 5. 窄带单位容量给出额外的逐点不等式

取固定 $0<\epsilon<1/10$，$\mathcal I=\{d\in\mathcal B:Y\le d\le(1+\epsilon)Y\}$。令 $K_d$ 是该点在无平方图中可用边数的任意上界，允许上取整。对完整 $R$ 或真实支撑子集都有

$$
\boxed{\quad P\ge\mathcal L+F(\mathcal B)-\mu_f^0
 \ \ge\ \mathcal L_{\rm opt}+\tfrac12
 \sum_{d\in\mathcal I}(F(d)-K_d)_+ .\quad} \tag{3}
$$

证明用第 4 节的旧最优权。在任一匹配中，点 $d$ 至少有 $(F(d)-K_d)_+$ 份未匹配容量，每份旧权至多已用 $1/2$，余下至少 $1/2$。与原半素数容量的区别是这里扣除的是**相容的互补数**，对 $T_\times$ 已经补足的行不会再支付。

一个独立的 $K_d$ 只需上界

$$
\#\{M/(2d)\le e\le D:P^-(e)\ge z,\ M-de\in\mathbb P\}.
$$

$e$ 允许为合数。这个计数不涉及两个素数相加。取 $J_0=\lfloor M^{1/40}\rfloor$，在 $e$ 上对每个素数 $p\le J_0$ 禁 $0,Md^{-1}\pmod p$ 两类，重合时只禁一类。$d$ 可逆，$M-de\ge(1-\epsilon)M/2>J_0$。按[有限筛](../assets/SIEVE-OVERLAP.md)式 (1) 取区间整数数除以其筛分母再加 $J_0^6$，即可取作有限上界。写 $\mathfrak B=(M/\varphi(M))M/L^2$，有绝对常数使

$$
K_d\ll\epsilon\,\mathfrak B/d+1+M^{6/40}. \tag{4}
$$

因为区间长度 $\le\epsilon M/(2d)$，两禁类筛分母 $\gg L^2/(M/\varphi(M))$。只掌握渐近常数时不能用于具体小数值判定。

## 6. 完整真实候选上的增益量级

**使用项目平均度数引理的推论。** 取足够小且固定的 $\epsilon$，对每个固定 $A>0$，除 $[X,2X]$ 内 $O_A(X/\log^A X)$ 个偶数，完整 $R$ 上 (3) 右端超出 $\mathcal L_{\rm opt}$ 的量为 $\asymp_\epsilon\mathfrak B/L$，这里用上节的有限筛上界。没有把原有两种筛权的主项当作独立正性估计。

取 $a$ 在 $M^{.243}$ 与 $M^{.246}$ 之间，用公比 $g=1+\epsilon/20$ 的整格 $[A_i,gA_i)$。每格给 $b$ 配区间 $[(1+\epsilon/4)Y/A_i,(1+\epsilon/2)Y/A_i)$。则 $d=ab\in\mathcal I,\ a<b$，不同标签无重计。第三个素数 $r$ 在 $[1.30D,1.35D]$。全部 $dr$ 在 $(.60M,.80M)$。

对每个标签盒用[平均度数式 (2)](../assets/REFLECTED-PRIME-DEGREES.md)，平均侧为 $a,b$，另一侧为 $r$。除相对对数权质量 $O_\epsilon(L^{-4})$ 的标签外，$\sum_{r}\log r\,w(M-dr)\ge\mathfrak S(M)Z_r/2$，其中 $w(p)=(\log p)\mathbf1_{\mathbb P}(p)$。故 $F_R(d)\ge c\mathfrak B/d$。这里 $c>0$ 可取与固定 $\epsilon$ 无关，因为 $r$ 的相对宽度固定，$d/D$ 在绝对常数间，$Z_r\gg D$。充分大的起点可依赖 $\epsilon$。这些行的余素数都 $>D$。

每个标签盒内概率与 $1/d$ 归一化后可比，由素数定理其倒数和 $\asymp_\epsilon L^{-2}$。共有 $\asymp_\epsilon L$ 个格，好标签倒数和 $\gg_\epsilon L^{-1}$。先让 (4) 中第一项系数小于 $c/4$，再取大 $M$ 吸收余项，代入 (3)。反向上界由[矩篇](MOMENTS.md)第 2 节的总损失或直接对 $F_R(d)$ 求和得到。此推论只用合数端的平均度数，不用其中关于 $G$ 的下界。指定例外目标仍然没有得到所需的供给保证。

**误差。** 对有限同时置信区间或确定性盒，可用所有正系数的下端、负系数的上端并取最优。若对匹配图直接作证，点容量上取、收益下取。对数据选权须用同时成立的误差区域。相关误差可对固定线性证书用 (1)，再在同一误差集内优化。
