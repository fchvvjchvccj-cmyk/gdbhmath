# 从两侧粗糙条件到真素数表的奇偶判别

整理　**Le Cao**　·　[首页](../../README.md) · [总索引](../README.md) · [D10　五次方根筛与奇偶性](../five-research/D.md)

2026-12-27 · [题目与进展](../conjectures/C0019.md) · [符号及参照](C0019-PARITY.md) · [联合分界](C0019-RAW.md) · [有限核验](../worklog/2026-12-26-rough-parity.md)

本篇处理两个问题。先把原题化为两侧都只设小素因子限制的一项符号估计。再研究只保留第一项没有小素因子、总行数和筛前整除计数，会丢失多少关于符号的信息。前一项的逐偶数估计仍待证明。后一项的替换表允许混入半素数，不能充当原题反例。

## 1　逐偶数判据

令 $I=(N/3,2N/3)\cap\mathbb Z$，用第一项 $p$ 标行，$q=N-p$。对 $B\subset I$ 取

$$
\mathcal R=\{q\in I:q>1,\ P^-(q)>N^{1/5}\},\quad
 S_B=\sum_{p\in B}\mathbf1_\mathcal R(q),\quad
 J_B=\sum_{p\in B}\mathbf1_\mathcal R(q)\lambda(q).
$$

$P^-$ 是最小素因子，$\lambda(q)=(-1)^{\Omega(q)}$ 按重数计。令 $P_0$ 为 $I$ 中全部素数，$S=S_{P_0},J=J_{P_0}$，$U=\mathfrak S(N)N/(3\log^2 N)$，奇异级数沿用[主文](C0019-PARITY.md)。置

$$
\mathcal A_\sigma=\{p\in I:p>1,\ P^-(p)>N^\sigma\},\quad
 E_\sigma=\mathcal A_\sigma\setminus P_0,\quad
 \rho_\sigma=\log((1-\sigma)/\sigma),\qquad 1/3\le\sigma<1/2 .
$$

充分大时 $\mathcal A_\sigma$ 正好是 $P_0$ 加上两个素因子均大于 $N^\sigma$ 的半素数，包括平方。

**充分条件。** 若对每个充分大偶数，下面至少一项成立，就有原题的 $J\le(2/5-1/1000)S$。允许按 $N$ 选不同的项。

$$
\begin{aligned}
 .399 S_{\mathcal A_{7/16}}-J_{\mathcal A_{7/16}}&\ge1.407U,
 \quad\text{或}\\
 J_{\mathcal A_{23/50}}&\le S_{\mathcal A_{23/50}}/400 .
 \end{aligned}\tag{1}
$$

理由是对所有充分大偶数，§2 将无条件给出

$$
S\ge1.6218U,\quad S_{E_{7/16}}\le1.0055U,\quad S_{E_{23/50}}\le.6414U.\tag{2}
$$

再用 $J\le J_{\mathcal A_\sigma}+S_{E_\sigma}$ 和 $S_{\mathcal A_\sigma}=S+S_{E_\sigma}$。第一项有 $1.399\cdot1.0055=1.4066945<1.407$，第二项有
$(.399-.0025)1.6218-1.0025\cdot.6414=.0000402>0$。只知道删行数时，恰在删去的补数全部取负号时，符号和的增量达到这个数。行集分解与有限推论已用 Lean 验证，`original_from_rough` 显式保留 (1)、(2) 两组假设。

按 §3 的平均结论，(1) 第一项左边除以 $U$ 的主项为 $1.4077444856686304\ldots$，第二项左边与筛后总数的比趋于负数。这里从平均走到每个充分大偶数仍是实质缺口。

## 2　只用一维线性筛控制总行数

本节 $L=\log N$。对所有充分大偶数有

$$
\frac S U\ge4\log(3/2)-o(1),\qquad
 \frac{S_{E_\sigma}}U\le4\rho_\sigma+o(1).
 \tag{3}
$$

误差对固定 $\sigma$ 一致。三个常数分别是 $1.62186043\ldots,1.00525771\ldots,.64137060\ldots$，从而有 (2)。

**筛函数。** 取 $z=\lfloor N^{1/5}\rfloor+1$，筛掉 $\ell<z$ 时 $\ell\mid N-p$ 的行。取固定 $2<s<5/2$，$D=z^s$。对奇素数 $\ell\nmid N$，局部密度 $g(\ell)=1/(\ell-1)$。在 $\ell\mid N$ 时，候选行的 $p$ 与该小素数互素，无须筛除。为直接适用[一维线性筛定理 2](https://terrytao.wordpress.com/2015/01/29/254a-supplement-5-the-linear-sieve-and-chens-theorem-optional/)，可以对每个奇素数 $\ell\mid N,\ell<z$ 再引入独立的伯努利事件，概率为 $1/(\ell-1)$。将每行按有限乘积概率拆成带非负权的行，在相应事件发生时删行，$g(2)=0$。对大于等于 $z$ 的素数，若需列出筛事件，同样独立扩充至 $D$。这样密度函数在所有奇素数上统一。平方自由模数的原误差和至多放大 $\prod_{\ell\le D,\ell>2}(1+1/(\ell-1))$ 倍。最后除去虚拟事件的存活概率也只损失对数幂。

恢复后的密度积由梅滕斯公式给出

$$
V_N(z)=\prod_{\ell<z,\ \ell\nmid N}\left(1-\frac1{\ell-1}\right)
       =(5e^{-\gamma_E}+o(1))\frac{\mathfrak S(N)}{L}.
$$

这里 $2\mid N$，缺少的大素因子修正乘积为 $1+o(1)$，因为 $N$ 中大于等于 $z$ 的不同素因子只有有界个。对素数行的主质量取 $\int_I dt/\log t\sim N/(3L)$。对 $(d,N)=1$ 的分布误差，直接用 [Bombieri–Vinogradov 定理及分部求和](https://terrytao.wordpress.com/2015/01/10/254a-notes-3-the-large-sieve-and-the-bombieri-vinogradov-theorem/)，因为 $D<N^{1/2-\delta_s}$，$\delta_s>0$。所用的上下筛函数为

$$
f(s)=2e^{\gamma_E}\log(s-1)/s,\qquad F(s)=2e^{\gamma_E}/s .
$$

令固定的筛误差系数趋零，再让 $s\uparrow5/2$，得到 (3) 第一式。

**半素数行的分布。** 这里给出上筛用的论证，以免对卷积的分布水平另作假设。先按有序素数对 $(r,t)$ 计数，最终乘 $1/2$，平方单列的损失 $O(\sqrt N)$。用比 $1+\delta$ 的乘法区间分割两个因子，从 $N^\sigma$ 开始，取所有与 $rt\in I$ 相交的矩形作外覆盖。固定充分小的 $\delta>0$，有 $O_\delta(L)$ 个矩形，每个满足

$$
r\asymp R,\quad t\asymp T,\quad RT\asymp N,\quad
 R,T\gg N^\sigma,\qquad rt<N .
$$

覆盖产生的筛后总数只会增加。二重素数定理把这些矩形的总质量除以 2 后化为 $(\rho_\sigma+O_\sigma(\delta)+o(1))N/(3L)$。具体地，在积分中换元 $y=rt,u=\log r/\log y$，被积元是 $dy\,du/(\log y\,u(1-u))$，$u$ 的端点是 $\sigma,1-\sigma$ 加 $O_\sigma(1/L)$，外覆盖把 $y$ 区间至多加宽 $O(\delta N)$。

对每个矩形，以主质量除以 $\varphi(d)$ 为参照，在 $d\le D,(d,N)=1$ 上把绝对偏差相加。主特征删去与 $d$ 不互素的素数时，每个因子区间只少 $O_\sigma(1)$ 项。总误差 $\ll (R+T)L^{O(1)}$。其余特征按本原导子 $k\mid d$ 分类，记两个区间的本原素数特征和为 $A(\chi),B(\chi)$。从诱导特征换为本原特征，每个和也只差 $O_\sigma(1)$。利用

$$
\sum_{\substack{d\le D\\k\mid d}}\frac1{\varphi(d)}
       \ll \frac{L^{O(1)}}{k},
$$

只需按 $1/k$ 加权估计 $\lvert AB\rvert+\lvert A\rvert+\lvert B\rvert+1$。当 $1<k\le L^B$，用 Siegel–Walfisz 定理取得任意次对数节省，$B$ 在此表示固定的大常数。对 $K<k\le2K$ 的其余导子，利用[乘性大筛及柯西不等式](https://terrytao.wordpress.com/2015/01/10/254a-notes-3-the-large-sieve-and-the-bombieri-vinogradov-theorem/)，两个和的二阶矩至多为 $O((R+K^2)R)$ 与 $O((T+K^2)T)$。乘积项的费用至多

$$
\ll L^{O(1)}\sqrt N\left(\frac{\sqrt N}{K}+\sqrt R+\sqrt T+K\right),
$$

其余三项合计 $\ll L^{O(1)}(R+T+K\sqrt R+K\sqrt T+K)$。因 $K\le D$，先定所需精度再增大 $B$，对所有矩形和导子段求和仍可节省任意固定次对数。应用上筛，依次令固定误差、$\delta$ 趋零、$s\uparrow5/2$，得到 (3) 第二式。

## 3　筛前与真表相近的零一表

以下 $X\le N<2X,L=\log X$。定义筛前误差

$$
D^{\rm pre}_\alpha(B,P_0)=
 \sum_{d\le N^\alpha}\ \max_{K\subset I}
 \left|\sum_{\substack{p\in K\\d\mid N-p}}(\mathbf1_B(p)-\mathbf1_{P_0}(p))\right|.
$$

区间 $K$ 可以随 $d$ 变化。反射 $q=N-p$ 即回到[联合分界的记法](C0019-RAW.md)，下文也将此记号用于权。记 $\kappa_j$ 为[主文](C0019-PARITY.md)中 $j$ 个素因子的参照质量，$\kappa_1=1$，

$$
m=\sum_{j=1}^4\kappa_j,\qquad j_0=\sum_{j=1}^4(-1)^j\kappa_j,\qquad
 R_\pm(\sigma)=\frac{j_0\pm\rho_\sigma m}{m\pm\rho_\sigma j_0}.
$$

**等人数替换的极限。** 固定 $1/3\le\sigma<1/2$，限定

$$
B\subset\mathcal A_\sigma,\qquad |B|=|P_0|,\qquad
 D^{\rm pre}_\alpha(B,P_0)\le X/L^b .\tag{4}
$$

* 给定 $\varepsilon>0$，存在 $\alpha_0<1$。对任意固定 $\alpha_0\le\alpha<1$、$b\ge200$、$A>0$，除 $O(X/L^A)$ 个偶数外，**所有**满足 (4) 的表均有 $S_B\gg U$，且

$$
R_-(\sigma)-\varepsilon\le J_B/S_B\le R_+(\sigma)+\varepsilon .
$$

* 对任意固定 $0\le\alpha<1$、$b,A,\varepsilon>0$，除 $O(X/L^A)$ 个偶数外，**分别存在**满足 (4) 的表，符号比距相应端点小于 $\varepsilon$。两个表均可选在同一目标上。

常数可依赖所有固定参数。这是先取精度、再让允许的筛前指数充分接近 1 的结论。它没有给出每个固定 $\alpha<1$ 的精确上确界。由此在这一意义下，稳定排除 $2/5$ 所需的第一项筛限恰为

$$
\sigma>\sigma_*=\frac{1}{1+\exp(\rho_*)},\qquad
 \rho_*=\frac{.4m-j_0}{m-.4j_0}.
 \tag{5}
$$

有理区间计算给出
$.4009595841220480<\sigma_*<.4009595841220481$。
当 $\sigma=.4,.401$ 时，$R_+$ 分别为 $.4040023100\ldots,.3998315011\ldots$。在 $\sigma=\sigma_*$ 符号比能任意逼近 $2/5$，不足以保证固定正余量。

### 3.1　半素数与素数的筛前偏差

固定 $1/3\le\psi<1/2$。用以自身为尺度的半素数集合

$$
H_\psi=\{p=rt\in I:r,t\text{ 素},\ \min(r,t)>p^\psi\},\qquad
 \widetilde{\mathcal A}_\psi=P_0\sqcup H_\psi .
$$

若 $\psi>\sigma$，大 $N$ 时
$\widetilde{\mathcal A}_\psi\subset\mathcal A_\sigma\subset\widetilde{\mathcal A}_\sigma$。取
$f(p)=\mathbf1_{H_\psi}(p)-\rho_\psi\mathbf1_{P_0}(p)$。固定 $K\subset[X/3,4X/3]$ 后，只用 $K$ 限制 $p$，暂不加移动区间 $I$。有

$$
F(\xi)=\sum_{p\in K} f(p)e(p\xi),\qquad
 \sup_\xi|F(\xi)|\ll_C X/L^C \qquad(C>0).
 \tag{6}
$$

实际在 $K$ 上用相同素性和 $p^\psi$ 规则定义 $f$。这是[区间转移 §1](C0019-TRANSFER.md)中 $d=1$、无标记时的式 (2)–(4)。大弧主项的系数为
$\frac12\int_\psi^{1-\psi}du/(u(1-u))-\rho_\psi=0$。小弧分别估计两个和。平方行数 $O(\sqrt X)$ 在误差内。

用 $F$ 与固定、有界、支撑在 $[X/3,4X/3]$ 的 $q$ 权作卷积。由帕塞瓦尔等式，卷积在所有 $N$ 上的平方和至多 $O_C(X^3/L^{2C})$。区间和筛限按[区间转移 §3](C0019-TRANSFER.md)用对数幂网格处理。因此对任给固定的层或因子份额多面体，$H_\psi$ 的过筛质量等于 $\rho_\psi$ 倍真素数表相应质量，误差对几乎所有目标有任意次对数节省。再用该文式 (1)，得到

$$
C_j(\widetilde{\mathcal A}_\psi)=((1+\rho_\psi)\kappa_j+o(1))U,\quad
 (S,J)_{\widetilde{\mathcal A}_\psi}
     =((1+\rho_\psi)(m,j_0)+o(1))U .
 \tag{7}
$$

$C_j$ 只计过筛后 $\Omega(q)=j$ 的行。上式及以下各渐近式可排除 $O_A(X/L^A)$ 个偶数，$A>0$ 任意固定。用两侧夹逼并令 $\psi\downarrow\sigma$，$\mathcal A_\sigma$ 也有相同的层渐近，系数改用 $\rho_\sigma$。此处先逐层夹逼正计数，再作带符号组合。

还需要在所有筛前模数上同时比较两张表。令 $D=(2X)^\alpha,\alpha<1$，写 $R_d(a)=\sum_{p\in K,\ p\equiv a\bmod d}f(p)$，有

$$
\sum_{a\bmod d}|R_d(a)|^2=d^{-1}\sum_{h<d}|F(h/d)|^2,
$$

其中 $0\le h<d$。按 $N$ 平均时，每类出现 $O(X/d)$ 次，连续两次柯西不等式给出

$$
\sum_{X\le N<2X}\sum_{d\le D}|R_d(N)|
 \ll X\sqrt L\left(\sum_{d\le D}\frac1d
                     \sum_{h<d}|F(h/d)|^2\right)^{1/2}.
$$

括号内按约分后的分母 $k$ 合并，至多
$O(L)\sum_{k\le D}k^{-1}\sum_{(a,k)=1}^* |F(a/k)|^2$，
星号指一组既约剩余类，含 $k=1$。对 $k\le L^B$ 用 (6)。其余按二进段取[加性大筛](https://terrytao.wordpress.com/2015/01/10/254a-notes-3-the-large-sieve-and-the-bombieri-vinogradov-theorem/)，用 $\sum|f|^2\ll X$，贡献 $\ll L^{O(1)}X(X/L^B+D)$。先增大 $B$ 再增大 (6) 的 $C$，即得任意对数精度。

每个模数独立取区间时，先对 $O(L^{2H})$ 个端点网格区间求和作上界，补端点的总费用至多 $O(\sum_{d\le D}(X/(dL^H)+1))$。先选 $H$ 再选上述精度。由马尔可夫不等式，除 $O_A(X/L^A)$ 个偶数外，对任意固定 $M>0$，

$$
D^{\rm pre}_\alpha(H_\psi,\rho_\psi P_0)\ll_{A,M}X/L^M .
 \tag{8}
$$

对 $P_0(p)\lambda(q)$ 和 $H_\psi(p)\lambda(q)$ 与零表的比较，同样的界由[筛前估计 §2](C0019-RAW.md)直接给出。该证明只用对侧序列固定有界，在 $q=dt$ 一侧用 $\lambda(dt)=\lambda(d)\lambda(t)$ 和 Davenport 型一致指数和界。对其中任何一项误差，再乘固定 $\tau(d)^j$ 求和也成立。由单个模数的平凡界 $O(X/d)$，柯西不等式只引入 $\sum_{d\le D}\tau(d)^{2j}/d\ll L^{2^{2j}}$，可预先增加 $M$ 吸收。

### 3.2　上界与下界

对 (4) 的任意 $B$ 取余表 $C=\widetilde{\mathcal A}_\sigma\setminus B$。其筛前读数接近

$$
\rho_\sigma T(d,K),\qquad
 T(d,K)=\frac{\mathbf1_{(d,N)=1}}{\varphi(d)}\int_K\frac{dp}{\log p}.
$$

这是 (8)、(4) 和[真表相对主项的估计](C0019-SPLIT.md) §7.4 的三角不等式。误差乘 $\tau(d)^3$ 后再求和仍为 $o(U)$。其中 (4) 这一项至多
$O((X L^{64}\cdot X/L^b)^{1/2})$，$b\ge200$ 足够。估计对所有 $B$ 同时成立。

取 $\alpha>3/4$，在 $C$ 的第 $j$ 层留下最大的素因子 $t$，其余 $j-1$ 个的积为 $d\le N^{1-1/j}$。$j=1$ 时取 $d=1$。对 $q=dt$ 取 $q\in I,t\ge P^+(d)$ 对应的区间，$d=1$ 时只取 $I$。用[单列四因子层 §7.1–7.3](C0019-SPLIT.md)的平方权，$Z_d=(N^\alpha/d)^{1/2}$。展开时模数 $e=d[r,s]\le N^\alpha$，次数至多 $\tau(e)^3$。该证明只用 $d$ 至多含三个大素因子、$\log Z_d\gg_\alpha L$，因此逐层都有

$$
C_j(C)\le \rho_\sigma U
 \int_{\Delta_j}\frac{2x}{x-1+\alpha}\,d\sigma_j+o(U),
 \qquad x=\max_i x_i.
 \tag{9}
$$

$\Delta_j$ 为 $x_i>1/5,\sum x_i=1$ 的单纯形，$d\sigma_j=dx_1\cdots dx_{j-1}/(j!\prod_i x_i)$，$j=1$ 时为 $x=1$ 的单位原子。特别地，$x\ge1/4$，随 $\alpha\uparrow1$，积分一致趋于 $2\kappa_j$。

简写 $\rho=\rho_\sigma$。由 (7)、(9) 得 $S_B/U\ge(1-\rho)m-o_{\alpha\uparrow1}(1)-o(1)$，且 $\rho\le\log2<1$。用 $C_{\rm odd}=C_1+C_3$、$C_{\rm even}=C_2+C_4$，有恒等式

$$
J_B-cS_B=J_{\widetilde{\mathcal A}_\sigma}-cS_{\widetilde{\mathcal A}_\sigma}
           +(1+c)C_{\rm odd}(C)-(1-c)C_{\rm even}(C).
$$

取 $c=R_+$，舍去最后一项。除以 $U$ 后右边在上述极限中的上界为
$(1+\rho)(j_0-cm)+(1+c)\rho(m-j_0)=0$。
取 $c=R_-$，舍去倒数第二项，得到下界
$(1+\rho)(j_0-cm)-(1-c)\rho(m+j_0)=0$。
由 $S_B\gg U$ 得到所述的统一两侧界。这里并未使用等人数条件，上界对不强制总行数的表也成立。

### 3.3　达到两个端点

选定 $\psi>\sigma$，再使其充分接近 $\sigma$。下式 $\rho=\rho_\psi$。在 $\widetilde{\mathcal A}_\psi$ 中独立选行，选中概率为

$$
\begin{cases}
  1-\rho/2+\rho\lambda(q)b(q)/2,&p\in P_0,\\
  (1+\lambda(q)b(q))/2,&p\in H_\psi,
 \end{cases}
 \qquad |b(q)|\le1.
 \tag{10}
$$

注意 $b(q)$ 在这里是权函数，与 (4) 中固定精度参数 $b$ 分开。期望表减去 $P_0$ 为

$$
\tfrac12(H_\psi-\rho P_0)+\tfrac12 b(q)\lambda(q)(H_\psi+\rho P_0).
$$

取 $b(q)\equiv\pm1$。由 (8) 及其带 $\lambda$ 版本，筛前总误差达到任意对数精度。筛后由 (7) 得

$$
\mathbb E S_B/U=m\pm\rho j_0+o(1),\qquad
 \mathbb E J_B/U=j_0\pm\rho m+o(1).
$$

对所有模数和整数区间同时用 Hoeffding 不等式，共只有多项式个事件。可使随机偏差之和 $\ll L(\sqrt{XD}+D)$，两项筛后总和偏离期望各 $\ll\sqrt X L$。$d=1$ 给出总人数与 $|P_0|$ 的差 $\ll X/L^M$。按需要删行或从未选行中补足，调整集合 $V$ 的总费用至多

$$
\sum_{p\in V}\tau(N-p)\ll (|V|XL^3)^{1/2}.
$$

选择 $M>2b+10$ 并充分大，(4) 仍成立，筛后改变 $o(U)$。最后令 $\psi\downarrow\sigma$，得到端点的任意逼近。

## 4　再保持筛后总数完全相同

[双因子平移](C0019-TWIST.md)在本节的基础上将筛前指数从 $<.538$ 提到 $<.702$，只需改动 $\asymp U$ 行，并增加了带符号检验的误差界。下文保留只用普通刘维尔权和整数标记的较短证明。

(4) 本身只限制筛前人数。下面对 $\sigma=.4$ 给出一个筛后也精确等量的构造。取固定 $0\le\alpha<.538$，例如 $43/80$。对每个固定 $A,b>0$，在 $[X,2X)$ 除 $O(X/L^A)$ 个偶数外，存在满足 (4) 的零一表使

$$
S_B=S,\qquad J_B/S_B>.40059 .\tag{11}
$$

此处保留每个模数独立选区间。只有两项总数要求完全相等。

取 $\psi=.4001$，$\rho=\log(5999/4001)$。在 (10) 中置

$$
x=231/500,\qquad
 n(q)=\#\{r<t:r,t\text{ 素},\ r>N^{1/5},\ rt\mid q,\ rt\le N^x\},
 \qquad b(q)=1-t_N n(q).
$$

所有 $q<N$ 中大于 $N^{1/5}$ 的不同素因子至多四个，故 $n(q)\le6$。不过筛的行也参与选行，必须为它们保留这六次的空间。于是只要 $0\le t_N\le1/3$ 就有 $|b(q)|\le1$。在 (8) 带 $\lambda$ 的版本中插入 $n(q)$，把模数 $d$ 换为 $e=[d,rt]\le N^{\alpha+x}$，同一个 $e$ 的重数不超过 $\tau(e)^2$。因为 $\alpha+x<1$，仍有任意次对数节省，且可在得出这一界后逐个选取 $t_N$。

筛后第一、二层没有标记。第三、四层中 $n(q)$ 的参照积分分别为

$$
T=\int_{2/5}^x \frac{\log(5u-1)}{u(1-u)}\,du,\qquad
 F=\int_{2/5}^x \frac{\log(5u-1)\log(4-5u)}{u(1-u)}\,du .
$$

确实，对被标记的两个坐标取和 $u$，对其中一个积分给 $2\log(5u-1)/u$。未标记部分在第三层给 $1/(1-u)$，在第四层给 $2\log(4-5u)/(1-u)$。再乘 $\binom j2/j!$ 即得。重复因子损失 $O(X^{4/5})$，以 $N$ 为尺度换成以 $q$ 为尺度只移动 $O(1/L)$ 的界面，按 §3.1 的正计数夹逼处理。

定义 $A_0,A_1$ 为 $(H_\psi+\rho P_0)\mathbf1_{\mathcal R}(q)\lambda(q)$ 分别与 $1,n(q)$ 相乘后的和，$A_2=S_{H_\psi}-\rho S$。按 (10)，

$$
2(\mathbb E S_B-S)=A_2+A_0-t_N A_1,\quad
 A_0/U=2\rho j_0+o(1),\quad A_1/U=2\rho(F-T)+o(1),\quad A_2/U=o(1).
$$

用实际行数取 $t_N=(A_2+A_0)/A_1$，就有 $\mathbb E S_B=S$。这是精确配平所必需的步骤，若只用极限常数，修正 $o(U)$ 行可能会超过筛前允许的对数幂误差。有理数验证给出

$$
t_N\longrightarrow t_*=\frac{-j_0}{T-F}=.3330539571589027\ldots<1/3,\qquad
 \frac{\mathbb E J_B}{S}
 \longrightarrow\frac{j_0+\rho(m-t_*(T+F))}{m}
 =.4005940325958814\ldots .
$$

在 §3.3 的随机选行后，先只在过筛行内调到 $S$，再只在未过筛行内调到总数 $|P_0|$。两次目标都在各自允许的整数范围内，因为 $P_0$ 本身包含在母表中。前一步所改行数 $O(\sqrt X L)$，后一步 $O(X/L^M)$，取足够大的固定 $M$。这就证明了 (11)。

**只用真素数时的平分版本。** 不加入任何半素数。在全部 $P_0$ 上以 $(1+\lambda(q)b(q))/2$ 的概率送到第一组，其余送到第二组。此时取

$$
t_N=\frac{J}{\sum_{p\in P_0,\ q\in\mathcal R}\lambda(q)n(q)}\longrightarrow t_* .
$$

同样可使两组总人数之差及过筛人数之差各至多为 1，且 $D^{\rm pre}_\alpha(2B_\pm,P_0)\le X/L^b$。两组符号比分别趋于

$$
\frac{j_0\pm(m-t_*(T+F))}{m}.
$$

这给[联合分界 §6](C0019-RAW.md)中只要求筛前比较的情形一个定量例子。两组并在一起仍是原来的完整真素数表。

## 5　整段读数完全相同的有限例子

令 $\sigma=2/5$。下表从真素数全集出发，删去若干素数，换入等量的 $E_{2/5}$。对 $1\le d\le D$ 的每个整段读数 $\#\{p\in B:d\mid N-p\}$ 都保持不变。末列给出 $d=D+1$ 时的第一次差异。

| $N$ | 换入数 | 筛前数 | 筛后数 | $J$ 变为 $J_B$ | $D$ | 下一列 |
| ---: | ---: | ---: | ---: | --- | ---: | --- |
| 8102 | 30 | 319 | 115 | 17 → 49 | 104 | 6 → 7 |
| 5126 | 18 | 214 | 75 | 17 → 31 | 82 | 5 → 4 |
| 12092 | 32 | 456 | 167 | 31 → 69 | 122 | 5 → 7 |

例如 $N=8102$ 的四层从 $(37,65,12,1)$ 变成 $(24,81,9,1)$，有 $17/115<2/5<49/115$。在 Lean 试除证明及整表见证中，`crossing` 核对了原表恰为所有中央素数、两表互异行无重复、第一项最小素因子条件、每个整段读数、两种总数和实际刘维尔和。三例的具体换入换出清单与逐层复算见检查程序。有限例子没有要求子区间上逐项相等。§3–4 证明的是子区间误差很小的渐近结论。两者都不改变 $P_0$ 的唯一性。
