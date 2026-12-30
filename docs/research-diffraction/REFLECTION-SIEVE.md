# 第六轮 · 逐点预筛消去与二阶矩的奇偶障碍

整理　**Le Cao**　·　[首页](../../README.md) · [总索引](../README.md) · [衍射、频谱与临界距离](../contents/research-diffraction.md)

2026-12-16 · [索引](README.md) · [局部乘积](REFLECTION-OFF.md) · [分组](REFLECTION-GROUPS.md)

B、F 类。以下把 $\Lambda$ 替换为同一列 $b(n)$，下标 $b$ 表示在 $C,E,V,T_s$ 中作此替换。$L=\log M,\ D=\lfloor M^{1/3}\rfloor,\ Y_r=\lfloor(M-1)/r\rfloor,\ 2\le r\le R=\lfloor(M-1)/(D+1)\rfloor$。在每个固定目标内全部 $r$ 共用一张表。第 3–5 节的反例按 $M$ 重选，不具备跨目标同表的性质。

## 1. 两条算术输入

写 $\lambda(n)=(-1)^{\Omega(n)}$。使用[联合筛法奇偶篇第 1 节式 (2)](../research-quantum/CROSS-PAIR-PARITY.md)的全类估计。对任意固定 $\beta<1/2,\ A>0,\ j\ge0$，

$$
\sum_{q\le Y^\beta}\tau(q)^j\max_{a\bmod q}\sup_{I\subset[1,Y]}
 \left|\sum_{n\in I,\ n\equiv a\bmod q}\lambda(n)\right|\ll_{\beta,A,j}Y(\log Y)^{-A}.
 \tag{1}
$$

简述所需前提。[Granville–Shao 定理 1.1(b)](https://doi.org/10.1017/fms.2018.14)用于 $\lambda$，它的素数限制是负素数指标，卷积逆是 $\mu^2$。$\lambda$ 的 Siegel–Walfisz 由 $\lambda(n)=\sum_{t^2\mid n}\mu(n/t^2)$ 和 Davenport 得到。逆函数的条件也可直接由平方自由展开、逐类计数得到，对大模数直接用平凡计数。去互素均值用容斥与完全乘法，非单位类约去 $(a,q)$ 后仍用完全乘法。任意端点用间距 $Y/\log^B Y$ 的网格和残段计数，约数权由 Cauchy 及 $\sum_{q\le Y}\tau(q)^{2j}/q\ll_j(\log(2Y))^{O_j(1)}$ 补上。

另需 $\mu$ 版本，取 $\beta=1/20,\ j=0$ 已足够。由
$\mu(n)=\sum_{t^2\mid n}\mu(t)\lambda(n/t^2)$，
$t>Y^{1/8}$ 时对所有 $q$ 共付 $\ll Y^{1+1/20-1/8}$。其余 $t$，可解的类约成模 $q'=q/(q,t^2)$ 的一个类，固定 $t,q'$ 至多有 $\tau(t^2)$ 个原模数。令 $Z=Y/t^2\ge Y^{3/4}$，则 $q'\le Z^{1/10}$。使用 (1) 和 $\sum_t\tau(t^2)/t^2<\infty$ 即得。

## 2. 逐目标把长预筛从真列中剔除

置

$$
z=\exp\{L/(\log L)^3\},\qquad
 P_z=\prod_{p\le z}p,\quad B_z=P_z/\varphi(P_z),\qquad
 b_0(n)=B_z\mathbf1_{(n,P_z)=1},\quad 1\le n<M .
$$

由 Mertens 乘积 $B_z\ll\log z$。对任意充分大偶数及任意 $I\subset[1,Y_r]$，

$$
\boxed{\quad\sum_{d\in I}\mu(d)b_0(M-rd)\ll_A Y_r L^{-A}.\quad} \tag{2}
$$

若有 $p\le z$ 同时整除 $M,r$，和为零。否则忽略整除 $r$ 的筛素数，其他每个 $p$ 删去恰一个类。容斥只取少于 $k=\lceil(\log L)^2\rceil$ 个底数，逐点误差不超过同时命中的 $k$ 元组数。各积 $e\le z^k=M^{o(1)}$，每个积只涉及一个类。于是未乘 $B_z$ 的误差总计至多

$$
Y_r\frac{(\sum_{p\le z}1/p)^k}{k!}+z^k\ll_A Y_r L^{-A},
$$

因为 $\sum_{p\le z}1/p=O(\log L)$。保留部分用第 1 节的 $\mu$ 版本，$z^k\le Y_r^{1/20}$ 对充分大 $M$ 一致成立。提高 $A$ 吸收 $B_z$ 即证。

故 $E_{b_0}\ll_A ML^{-A},\ V_{b_0}\ll_A M^2 L^{-A}$。用加权二范数三角不等式，

$$
|\sqrt{V_\Lambda}-\sqrt{V_{\Lambda-b_0}}|\ll_A ML^{-A},
 \qquad |E_\Lambda-E_{\Lambda-b_0}|\ll_A ML^{-A}.
$$

两矩之差 $V_\Lambda-V_{\Lambda-b_0}$ 也有任意对数节省，只需再用平凡界。此处消去的是实际的预筛列和它与真列的交叉项。预筛一直延伸至 $z$，仍远低于能逐行保证素性的范围。

## 3. 两张通过相同分布检验的表

现在令 $M=4^k$，其中幂指数与上节容斥阶数无关。取

$$
b_1(n)=b_0(n)(1+\lambda(M-n)).
$$

两张非负表都满足，对任意固定 $\beta<1/2,\ A>0$，

$$
\sum_{q\le M^\beta}\max_{(a,q)=1}\sup_{J\subset[1,M)}
 \left|\sum_{n\in J,\ n\equiv a\bmod q} b_i(n)-\frac{|J|}{\varphi(q)}\right|
 \ll_{\beta,A} ML^{-A},\qquad i=0,1. \tag{3}
$$

在单位类只需 $(e,q)=1$ 的容斥积。两列截尾总误差至多
$O(B_z(ML(\sum_{p\le z}1/p)^k/k!+M^\beta z^k))$，这里 $k$ 暂指容斥阶数。对 $b_0$ 用整数计数，每项误差至多 1，主项补齐容斥后为

$$
\frac{|J|}{\varphi(q)}\prod_{\substack{p\mid q\\p>z}}(1-1/p).
$$

附乘积与 1 的差 $\ll L/z$。对 $b_1-b_0$ 作 $n\mapsto M-n$，每项为模 $qe$ 的一类，可能非单位。对 $qe\le M^{\beta+o(1)}$ 用 (1)，重数不超过 $\tau(qe)$，得 (3)。

## 4. 二阶矩及分组负部在两表间相差任意对数幂

**2026-12-17 校正。** 筛素数 $p\mid r$ 时仍要乘预筛归一化因子。下文修正了 $F_r$、$\kappa_p$ 与取上界的方式，式 (5) 的量级保留。[两批标记篇第 6 节](REFLECTION-MASK.md)同步更正主系数，[相位轮廓篇](../assets/PARITY-PHASE-PROFILE.md)按两种求和次序复核。

偶 $r$ 两列均为零。对奇 $r$，令

$$
F_r=\prod_{\substack{p>2\\p\nmid r}}\left(1-\frac1{p(p-1)}\right)
       \prod_{\substack{p>2\\p\mid r}}\left(1+\frac1p\right).
$$

有绝对常数 $0<c_0\le F_r\le r/\varphi(r)$。对所有奇 $r$ 一致地，

$$
C_{r,b_1}=\lambda(r)(Y_r-D)F_r+O_A(Y_r L^{-A}). \tag{4}
$$

因为 $\mu(d)\lambda(rd)=\lambda(r)\mu^2(d)$，由 (2) 只需估计平方自由计数。沿用第 2 节截尾。对每个 $e$ 的一类 $d\equiv a\bmod e$，展开 $\mu^2(d)=\sum_{t^2\mid d}\mu(t)$，用中国剩余定理计数。每个 $t\le\sqrt{Y_r}$ 付 $O(1)$，补无穷主项尾用 $\sum_{t>\sqrt{Y_r}}Y_r/t^2\ll\sqrt{Y_r}$。共付 $O(B_z z^k\sqrt{Y_r})$。主项按自然密度补齐容斥，尾仍由 $k$ 元组上界控制。模 2 只留奇数，归一化后因子为 1。奇 $p\le z$ 若不整除 $r$，删的是非零类，与 $p^2\mid d$ 互斥，归一化后因子为 $(1-1/p-1/p^2)/(1-1/p)$。若 $p\mid r$，则 $p\nmid M-rd$ 自动成立，平方自由密度是 $1-1/p^2$，仍须乘 $p/(p-1)$，得到 $1+1/p$。对 $p>z$，实际因子是 $1-1/p^2$。补齐 $F_r$ 的相对误差 $\ll\sum_{p>z}p^{-2}+\sum_{p>z,p\mid r}p^{-1}\ll(1+L)/z$，乘 $F_r\ll 1+\log L$ 也可吸收，即得 (4)。

对 $j=1,2$ 一致有 $\sum_{r\le T,\ r\ {\rm odd}}F_r^j\ll T$。将 $(r/\varphi(r))^j$ 展开为平方自由约数和，素数系数 $(1-1/p)^{-j}-1=O_j(1/p)$，按倍数计数即可。这给 (5) 前两式的上界，不能对每行套常数上界。

即使只看 $M^{1/10}<r<M^{1/5}$ 的奇数已有下列前两式的下界。对 $S=\{3,5,7,11\}$ 和[分组篇](REFLECTION-GROUPS.md)的 $s=r_S$，

$$
\boxed{\quad E_{b_1}\asymp ML^2,\qquad V_{b_1}\asymp M^2L,\qquad
 N_{S,b_1}:=\sum_s[-T_{s,b_1}]_+\asymp ML^2.\quad} \tag{5}
$$

前两式由 (4) 求和，第三式的上界由 $N_S\le E$。下界取 $M^{1/10}<s<M^{1/5},\ (s,2P_S)=1$。写 $\mathcal A$ 为 $S$ 上的光滑数，$\kappa_p=(1+1/p)/(1-1/(p(p-1)))$。则

$$
T_{s,b_1}=\lambda(s)\frac{M}{s}F_s
 \left(\log s\prod_{p\in S}\left(1-\frac{\kappa_p}{p+1}\right)+O_S(1)\right). \tag{6}
$$

确实 $F_{sa}/F_s=\prod_{p\mid a}\kappa_p$。将 $Y_{sa}-D$ 换为 $M/(sa)$，舍入与截点代价 $\ll_S F_s (D+1)L^5$。$\sum_{a\in\mathcal A}(1+\log a)/\sqrt a$ 收敛，因此将 $a\le R/s$ 延至无穷的误差在括号中为 $o(1)$，$\log a$ 项合计 $O_S(1)$。带 $\lambda(a)/a$ 的级数给上述正乘积。由 (1) 对固定模数及部分求和，所选区间内 $\lambda(s)=-1$ 的这些 $s$ 的倒数和 $\gg L$。这就证明 (5)。因此[不同位置篇式 (2)](REFLECTION-OFF.md)的上界量级 $M^2L$ 在这类替代中可达到。

## 5. 可实现为对数加权的 0–1 表

两列分别截去 $n\le\sqrt M$，其余按概率 $b_i(n)/\log n$ 独立选取。这一概率不超过 1，因为 $B_z\ll L/(\log L)^3$。预筛禁类逐行不变。对固定 $A$，存在两张实现表 $X^{(i)}$，用 $X_n^{(i)}\log n$ 代替 $b_i$ 后仍有 (2)–(5) 中相应估计。这里 (2) 只对表 0，(4) 只对表 1。

截去短首段对 (3) 的影响 $\ll L\sum_{q\le M^\beta}(\sqrt M/q+1)$，对逐 $r$ 的影响 $\ll L(\sqrt M/r+1)$。随机偏差对每个 $q,a,J$ 以 $O(L^2\sqrt{M/q+1})$ 控制，对每个 $r,I$ 的带符号和以 $O(L^2\sqrt{Y_r})$ 控制。由有界独立和的 Hoeffding 不等式，失败概率各自 $\ll\exp(-cL^2)$，全部事件数仅为 $M^{O(1)}$。前一误差对 $q$ 求和有幂次节省，后一误差一致为 $o_A(Y_r L^{-A})$，从而有同时实现。随机偏差本身不依赖所选对数节省指数。

**边界。** 这些实现允许含合数，(3) 只给单位余类分布，未要求与真素数逐块计数相同。两种表均无已知配对输入。表 1 用到反射整数的真实 Liouville 奇偶性。即使允许分组相消，单靠预筛支撑与 (3) 也无法推出 $N_S\le M$。这不反驳真 $\Lambda$ 的猜想，也不与固定一张表的平均定理冲突。
