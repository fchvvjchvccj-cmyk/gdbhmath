# 第三轮 · 半素数分段、四因子负项与六因子以上的净贡献

整理　**Le Cao**　·　[首页](../../README.md) · [总索引](../README.md) · [衍射、频谱与临界距离](../contents/research-diffraction.md)

[索引](README.md) · [多尺度尾界](MULTISCALE.md) · [奇偶模型](PARITY-TEST.md) · [逐类符号](MIXED-PHASE.md)

2026-12-16。B 类纸面推导。$S=\mathfrak S(M)$，$L=\log M$，$p=M-n$，$f(p)=\mathbf1_{\mathbb P}(p)\log p$。以下主项统一除以 $MS$，$M$ 趋于无穷时取全部偶数。归一化的总素数配对权记作 $R=(f*f)(M)/(MS)$。没有把经验密度当成筛上界。

## 1. 分三段估价

令 $A(U)$ 表示题给半素数和除以 $MS$，其中另要求 $\log a/L\in U$，$a<b$。则

$$
\boxed{\quad\limsup A([u,v])\le 4\log\frac{1-u}{1-v},
 \qquad 0\le u\le v\le1/2.\quad} \tag{1}
$$

对任意固定 $r,t>0,\ r+t<1/2$，各段的上界如下。共享端点可以任给一段。

|段|归一化上界，另加 $o(1)$|
|---|---|
|$a\le M^r$|$4\log(1/(1-r))$|
|$M^r<a<M^{1/2-t}$|$4\log(2(1-r)/(1+2t))$|
|$M^{1/2-t}\le a<\sqrt M$|$4\log(1+2t)$|

还有对移动区间有效的界。若 $\sqrt M/e^H\le a\le\sqrt M$，$0\le H\le L/4$，则

$$
A\ll (H+1)/L. \tag{2}
$$

固定 $a$ 对 $b,M-ab$ 作两线性式筛，$b\le M/a$，取筛界 $(M/a)^{1/10}$。若 $(a,M)=1$，候选数 $\ll MS/(aL^2)$，若 $a\mid M$，只能有 $M-ab=a$，也被这个界吸收。以两项对数权计，再用 $\sum_{x/e^H\le a\le x}\log a/a\ll1+H$ 即得。同法给 $a\le M^\rho$ 时 $A\ll \rho$，当 $M^\rho<2$ 和为空。

(1) 全球合计为 $4\log2$，仍大于 1。取 $r=t=1/100$ 时，两侧合计至多 $4\log(34/33)+o(1)$，中心还须压到 $1-4\log(34/33)$ 以下且留出固定余量，才能单靠这一分段证明题给半素数目标。

## 2. 对固定因子形状的上界

对平方自由的 $n=p_1\cdots p_k$，$x_i=\log p_i/L$，$k\ge2$，以各排列对称的方式记

$$
v_k(x)=\sum_{J\subseteq\{1,\ldots,k\}}(-1)^{|J|}
 \left(\frac12\sum_i x_i-\sum_{j\in J}x_j\right)_+.
$$

这给 $V(n)=(\varphi(n)/n)Lv_k(x)$。令 $\mathcal D_k$ 为 $x_i>0,\ \sum x_i=1$ 的单纯形，使用测度

$$
d\mu_k=\frac{dx_1\cdots dx_{k-1}}{k!\,x_1\cdots x_k},\qquad
 B_k^\pm=\int_{\mathcal D_k}(\pm v_k)_+\,d\mu_k,\quad I_k=B_k^+-B_k^-.
$$

在 $MS$ 尺度上，记平方自由 $k$ 因子行的 $\sum f(p)(\pm V(n))_+$ 为 $C_k^\pm$（已经除以 $MS$），$C_k=C_k^+-C_k^-$。则

$$
\limsup C_k^\pm\le 4 B_k^\pm . \tag{3}
$$

这也适用于另乘非负有界对称形状函数，在单纯形上除有限个分段光滑的零测边界外连续，并在这些连续点有从邻域趋近的相同极限。$v_2=\min(x_1,x_2)$，故 (3) 对最小坐标区间的版本正是 (1)。固定 $k$ 下按最小坐标成对作差给 $|v_k|\le2^{k-1}\min x_i$，所以这些积分有限。

### 2.1 证明中使用的平均分布

先限 $p_i\ge M^\rho$，$\rho>0$ 固定。只保留 $n\ge M/L^{10}$，弃去的行在原和中至多 $O_k(M/L^8)$。按比值 $1+L^{-3}$ 的几何小区间把各素数分盒，盒数至多 $O_k(L^{4k})$。对相交的盒放宽到整盒，允许 $n$ 略超 $M$，按有序元组计。为说明所需分布输入，设一盒素数元组数为 $X$，$X_d$ 数 $n\equiv M\bmod d$ 的元组。对 $D=M^{1/2-\xi}$、固定 $0<\xi<1/4$，有

$$
\sum_{\substack{d\le D\\(d,M)=1}}
 |X_d-X/\varphi(d)|\ll_{A,k,\rho,\xi} M/L^A \tag{4}
$$

对每盒一致。这里没有要求单个素数对这些模数逐个均匀。

给出从[乘法大筛和 Siegel–Walfisz](https://terrytao.wordpress.com/2015/01/10/254a-notes-3-the-large-sieve-and-the-bombieri-vinogradov-theorem/)推出 (4) 的细节。用特征正交。主特征剔除整除 $d$ 的大素因子，至多 $O_{k,\rho}(M^{1-\rho})$ 个元组，因为每个乘积的表示数至多 $k!$，$d$ 中的大素因子至多 $1/\rho$ 个。除以 $\varphi(d)$ 求和足够。

非主特征写成原始导子 $r>1$ 与 $d=mr$，系数含 $(n,m)=1$ 的限制。$r\le L^B$ 时，只对第一个素数应用 Siegel–Walfisz，去掉 $m$ 的素因子再损失 $O_\rho(1)$。另外变量平凡计数。选取任意高的节省足以吸收 $\sum_{r\le L^B}\varphi(r)/\varphi(r)$ 和 $\sum_{m\le D}1/\varphi(m)$。

对 $r\asymp U>L^B/2$，固定 $m$，将第一变量与其余变量乘积分别记为长度上界 $X_1,X_2$ 的两列，系数吸收与 $m$ 互素的条件，逐项不超过 $k!$。有 $M/L^{10}\le X_1X_2\ll_k M$，各自至少 $M^\rho$。由 $\varphi(mr)\ge\varphi(m)\varphi(r)$，Cauchy 和对原始特征的乘法大筛，扣除 $1/\varphi(m)$ 后该块至多

$$
\ll_k \frac{\sqrt{X_1 X_2 (X_1+U^2)(X_2+U^2)}}{U}
 \ll_k M(U^{-1}+M^{-\rho/2}+M^{-\xi}).
$$

末项直接用 $U\sqrt{X_1X_2}\ll M^{1-\xi}$。对 $m$、倍长块求和，取 $B$ 足够大即得 (4)。若换成 $\tau(d)^j$ 倍权，固定 $j$ 时先用 Cauchy，另一因子由 $X_d\ll_k M/d$、$\sum_{d\le M}\tau(d)^{2j}/\varphi(d)\ll_j L^{O_j(1)}$ 控制，同样成立。

### 2.2 给反射素性留出一个筛条件

取 $Z=\lfloor\sqrt D\rfloor$，只用 $d\le Z$ 与 $M$ 互素的平方自由模数。$M-n$ 为大于 $Z$ 的素数时，$\sum_{d\mid M-n}\lambda_d=1$，其中 $\lambda_1=1$，其余取 Selberg 上界筛系数。至多 $O_k(Z)$ 个小反射素数另计。负反射位置只在平方权上界内多计。按[有限 Selberg 平方权的对角化](../assets/SIEVE-OVERLAP.md)把局部密度换成 $1/(r-1)$，有

$$
X_{\rm prime}\le X/G(Z)+O_{A,k,\rho,\xi}(M/L^A),\qquad
 G(Z)=\sum_{\substack{d\le Z\\(d,M)=1}}\mu^2(d)\prod_{r\mid d}\frac1{r-2}.
$$

事实上对角化后
$|\lambda_d|\le\prod_{r\mid d}(r-1)/(r-2)\ll L^2$，
展开平方按最小公倍数合并付 $\tau(d)^2$，所以 (4) 足够。$r$ 只指素数，2 已被 $M$ 排除。

这里 $G(Z)=(1+o(1))\log Z/S$ 一致成立。将系数与调和列分离，修正欧拉因子为

$$
(1-X/r)(1+X/(r-2))\quad(r\nmid M),\qquad 1-X/r\quad(r\mid M).
$$

在 $X=1$ 的总积正是 $1/S$。修正系数 $h(d)$ 满足 $\sum |h(d)|d^{1/\log L}\ll(\log L)^{O(1)}$，前一类一次系数 $O(r^{-2})$、二次也如此，后一类把 $r\le L$ 和 $r>L$ 分开。于是调和和换为 $\log Z$ 的加性误差至多 $(\log L)^{O(1)}$，相对误差趋零。

### 2.3 从小盒到常数

用盒内权重上界和 $\log(M-n)\le L$。整盒主量按素数定理换成 $\prod_i dt_i/\log t_i$，每个短区间的相对误差一致趋零。令 $s=\prod_i t_i$，前 $k-1$ 个变量改成 $x_i$，得到

$$
\prod_i \frac{dt_i}{\log t_i}
 =\frac{ds}{L}\frac{dx_1\cdots dx_{k-1}}{x_1\cdots x_k},
 \qquad x_k=\log s/L-\sum_{i<k}x_i .
$$

两端多出的带相对长度 $O_k(L^{-3})$，$s$ 在保留范围时 $\log s/L=1+o(1)$。固定 $\rho$ 下坐标远离 0，分段权由上下和夹逼。除去 $k!$ 个排列，代入 $L/\log Z\to 1/(1/4-\xi/2)$，再让 $\xi\downarrow0$。允许重复底数只增大上界。最后以 (2) 的小因子方法或[多尺度式 (2)](MULTISCALE.md)令 $\rho\downarrow0$，得 (3)。

## 3. 符号常数可精确求和

对偶数 $k\ge2$，

$$
\boxed{\ I_k=\frac{(-1)^{k/2+1}}{\pi k!}
 \int_0^\infty\frac{(2\arctan(t/2))^k}{t^2}\,dt .\ } \tag{5}
$$

这给出了高阶项的有符号几何常数。真实素数的 $C_k$ 还带另一端素性，不能直接换为 $I_k$。

证明如下。对 $k\ge2$，线性部分消失，由 $|y|=(2/\pi)\int_0^\infty(1-\cos ty)dt/t^2$ 得

$$
v_k(x)=-\frac1\pi\int_0^\infty
 \Re\prod_{j=1}^k(2i\sin(tx_j/2))\,\frac{dt}{t^2}.
$$

在正正交象限乘 $\prod e^{-x_j}dx_j/x_j$ 积分。按 $s=\sum x_j$ 径向分解，$v_k$ 一次齐次，径向因子为 $\int_0^\infty e^{-s}ds=1$。交换积分合法，因为一维绝对积分 $\int e^{-x}2|\sin(tx/2)|dx/x$ 在小 $t$ 为 $O(t)$、在大 $t$ 为 $O(\log(2+t))$，固定 $k$ 可积。有符号内积由对参数求导为 $2\arctan(t/2)$，所以得到 (5)。奇数 $k\ge3$ 为零。

特别地，记 $D_4=-I_4$，有

$$
I_2=\log2,\qquad D_4=\frac{\pi^2}3\log2-\frac32\zeta(3),\qquad
 \sum_{k\ge6,\ k\ {\rm even}}I_k=\frac12-\log2+D_4. \tag{6}
$$

令 $t=2\tan u$ 后，$dt/t^2=du/(2\sin^2 u)$。四次积分用 $\int_0^{\pi/2}u^4\csc^2u\,du=-12\int_0^{\pi/2}u^2\log\sin u\,du$，再用 $\log(2\sin u)=-\sum_{m\ge1}\cos(2mu)/m$ 的 Abel 极限及 $\int u^2\cos(2mu)\,du$ 在两端之差 $\pi(-1)^m/(4m^2)$。总和可绝对交换，因为 $2\arctan(t/2)\le\min(t,\pi)$。在积分内求和为 $1-\cos(2\arctan(t/2))=2t^2/(4+t^2)$，积分给 $1/2$。这一步只给有符号常数的和。

## 4. 真实表的常数预算

由第二轮换权和[本轮尾界](MULTISCALE.md)，以 $C_{\ge6}=\sum_{k\ge6,\ k\ {\rm even}}C_k$ 记带符号总贡献，有

$$
1=R/2 + A([0,1/2])-C_4^-+C_{\ge6}+o(1).
$$

高阶部分保留两个符号。取固定偶数 $K\ge6$，有**独立**上下预算

$$
-4\sum_{\substack{6\le k\le K\\2\mid k}}B_k^-
 -O_c(e^{-cK/8})-o_K(1)
 \ \le C_{\ge6}\le\
 4\sum_{\substack{6\le k\le K\\2\mid k}}B_k^+
 +O_c(e^{-cK/8})+o_K(1).
$$

其中保留已知的负贡献时可在上界再扣 $\sum_{6\le k\le K,\ 2\mid k} C_k^-$。$0\le C_4^-\le4D_4+o(1)$。这些计算没有把 $C_4^-$ 的上界当作可以保证的扣款。$B_k^\pm$ 的绝对可和性还可由[整表模型第 3、4 节](PARITY-TEST.md)推出，因为该模型固定 $k$ 的正负质量分别趋于 $2B_k^\pm$，并有相同的一致尾界。

[相位带第 2 节](../research-quantum/PHASE-BAND.md)在 $P^-(n)\ge M^{.24}$ 的支撑把四因子用标签显露出来。在整个这个四异底支撑，最大底数 $\le M^{.28}$，且 $n\ge M^{.96}$。由[互补约数符号公式](MIXED-PHASE.md)，

$$
-V(n)=\frac{2\varphi(n)}n\min(\log p_1,\tfrac12\log n-\log p_4)
 \ge (.40-o(1))L.
$$

若再限制在相位篇的 $[.60M,.70M)$，系数可换成 $.44-o(1)$。因 $p=M-n\asymp M$，这批四因子（数为 $D_4(I)$，与积分常数 $D_4$ 分开）至少贡献 $(.44-o(1))L^2D_4(I)/(MS)$ 的扣款。带标签差 $\mathcal H_1-S_{\rm high}$ 按该文可近似读出 $4D_4(I)$，但尚无逐点独立正供给。若只限整个 $P^-\ge M^{.24}$ 而不用内段，仍须保留外层 $\log p$。

取 $r=t=1/100$，若能独立估计

$$
A([r,1/2-t])-C_4^-+C_{\ge6}
 \le 1-4\log(34/33)-\eta,
$$

则 $R\ge2\eta-o(1)$。这只是 D 类充分条件。迄今没有证明此式，也没有证明单独 $A([0,1/2])<1-\eta$。下一篇给出明确障碍，说明为何仅增加反射同余均匀性不足以越过 1。
