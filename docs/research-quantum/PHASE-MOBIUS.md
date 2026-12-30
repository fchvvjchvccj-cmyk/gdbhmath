# 第五轮 · 跨过平方根截断的不完整 Möbius 和

整理　**Le Cao**　·　[首页](../../README.md) · [总索引](../README.md) · [素数分拆、量子方法与筛法](../contents/research-quantum.md)

2026-12-16 · [索引](README.md) · [第四轮精确权](PHASE-REFLECTION.md) · [混合零点投影](PHASE-MIXED-ZEROS.md) · [核验记录](PHASE-VERIFY-FIFTH.md)

本文的逐点部分无条件，均为纸面推导。$\mathcal D^*$ 与第四轮同号。改进的是容许的偏差和部分区间上的实际估计。尚未证明对所有充分大偶数有 $\mathcal D^*\le .888T_b$，也没有用分拆下界作为输入。

## 1. 复核原式，重新计算两个筛常数

取充分大偶数 $M$，$L=\log M,\ I=[.60M,.70M),\ n=M-q,\ z=M^{.24},\ w_0=M^{1/8},\ D=\sqrt M,\ Q_0=D/L^K$。$K$ 为足够大的固定常数。$\rho$ 为[第四轮逐点篇](PHASE-LOWER.md)的奇异级数，$V=.10\rho M/L^2$。不加反射要求，设

$$
b_1(q)=[q\in I][q\text{ 素}],\qquad
 b_4(q)=[q\in I][P^-(q)\ge z,\ \Omega(q)=4],\qquad b=b_1+3b_4.
$$

对 $a=b_1,b_4,b$ 用 $X_a=\sum a,\ T_a=\rho X_a/L$，$a^\circ=(X_a/|I|)[q\in I]\Lambda_y(q)$，其中 $y=\exp((\log L)^2)$，$\Lambda_y=\prod_{p\le y}(1-1/p)^{-1}[P^-(q)>y]$。记 $\Delta_a F=\sum_{q\in I}(a-a^\circ)(q)F(M-q)$，简写 $\Delta=\Delta_b$。设

$$
R_0(n)=[P^-(n)\ge w_0],\quad C(n)=R_0(n)[n\text{ 合}],\quad
 B(a)=\sum_q a(q)R_0(n),\quad S(a)=\sum_q a(q)[n\text{ 素}].
$$

此处 $w_0$ 是筛限，零点篇的 $w$ 是光滑权。$S(b)=G_I+3D_4$ 精确。$D_4$ 计真反射四因子，不是高模数偏差。

**复核四因子。** 反射前四元组按标号积分，主项常数为

$$
\kappa_4=\frac1{24}\int_{\substack{t_i\ge.24\\ t_4=1-t_1-t_2-t_3\ge.24}}
 \frac{dt_1dt_2dt_3}{t_1t_2t_3t_4},\qquad
 T_b=(1+3\kappa_4+o(1))V.
$$

对每个乘积盒将四个素数分成两个非空组，尺度 $A B\asymp M$。导子 $f\asymp F$ 的两次乘法大筛给 $O(M/F+M/\sqrt A+M/\sqrt B+F\sqrt M)$，小导子用 Siegel–Walfisz。因 $A,B\gg M^{.24}$，到 $Q_0$ 可按需支付任意固定对数幂的误差，只须先据精度选足 $K$。乘积切口用相对宽 $L^{-B_0}$ 的网格，边缘每模数 $\ll ML^{-B_0}/m+1$。重底元组连同模数重数 $\ll_\epsilon M^{.76+\epsilon}$。对于 $b_1$ 直接用 [Bombieri–Vinogradov](https://terrytao.wordpress.com/2015/01/10/254a-notes-3-the-large-sieve-and-the-bombieri-vinogradov-theorem/)。筛 $n$ 时 $p\nmid M$ 局部密度 $1/(p-1)$，Selberg 平方权分母 $\ge (\log\sqrt{Q_0})/\rho-O(1)$，故 $D_4\le(4\kappa_4+o(1))V$。分母的统一版本和加权大筛见[盒子篇第 2、3 节](PHASE-SIEVE.md)，其中误差相对 $\log\sqrt{Q_0}/\rho$ 趋零。

独立检查积分放缩。写 $t_i=.24+.04u_i$，$u$ 在和为 1 的四坐标单纯形上均匀分布，$x_i=4t_i-1$，$a_0=-\sum\log(1+x_i)$。$\sum x_i=0$，二阶界给 $0\le a_0\le.0192/(2\cdot.96^2)=1/96$。对数展开至三次，指数尾部用 $e^{a_0}\le1+191a_0/190$。边缘密度 $3(1-u)^2$ 给二、三次幂和均值 $12/3125,8/78125$。所以

$$
4\kappa_4\le\frac{1024}{2250000}\left[1+\frac{191}{190}
 \left(\left(\tfrac12+\frac{.12^2}{4\cdot.88}\right)\frac{12}{3125}
             -\frac8{3\cdot78125}\right)\right]
 =\frac{3140992816}{6888427734375}<\frac1{2193}.
$$

这给逐点严格界 $D_4<V/2193$。按[分母带展开](PHASE-LOWER.md)，在 $Y=M^{.46}$ 下 $2Y<z^2$，四因子每个不同底数的带内系数 $1+O(M^{-.06})$，重底损失另付 $O(M/z)$。所以 $\mathcal H_1=S(b)+O(VM^{-.06})$。两阈值已消去全部三因子。

**复核符号。** 令 $a_m(n)$ 为[第四轮式 (2)](PHASE-REFLECTION.md)的四阶权，$H(n)=\sum_{m\mid n,m>Q_0}a_m(n)$，$\mathcal D_a^*=\Delta_a H$，$\mathcal D^*=\mathcal D_b^*$。在 $R_0=1$ 上有至少四个可见底数时，它们的积已达 $D$，没有遗漏的大底数。把每个底数的重数乘对数，最后一阶共扣 $\binom{k'-1}3$，与前面多出的数相同。预筛容斥乘回给出 $\sum_{m\mid n}a_m(n)=C(n)$，包括重复底数。低段 $m\le Q_0$ 时，只有平方自由且含至少一个 $\ge w_0$ 底数的 $m$ 有非零系数，恰为 $-\mu(m)$。记

$$
L_0(n)=-\sum_{\substack{m\mid n,\ m\le Q_0\\P^+(m)\ge w_0}}\mu(m),\qquad
 H=C-L_0 .\tag{1}
$$

本篇 $L_0$ 仅表示这项截断。上面的分布估计与模板短容斥给 $|\Delta_a L_0|\ll_A M/L^A$，$K=K(A)$。具体地，互素类的模板密度为 $m^{-1}\prod_{p\mid m,p\le y}(1-1/p)^{-1}$，相对 $1/\varphi(m)$ 差 $O(L/y)$。截在相邻的 $O_A(\log L)$ 阶，实际小因子积 $M^{o(1)}$，阶乘尾部支付所需对数幂。公共素因子 $\le y$ 时支撑为空，其余非互素类按共同 $p\mid M,\ p>y$ 求和，损失 $\ll ML^{O(1)}/y+Q_0 L^{O(1)}$。于是

$$
S(a)+\mathcal D_a^*=B(a)-\sum_q a^\circ(q)C(n)-\Delta_a L_0 .\tag{2}
$$

末项符号为负。模板项等于 $(R(8)-1+o(1))T_a$，因为 $n$ 为 2 至 7 个 $\ge w_0$ 素因子之积，在各有标号盒上同样使用大筛与小素数容斥，重底损失 $O(M^{7/8}L^{O(1)})$。按最小因子分组得到 $R(u)=1$ 于 $[1,2]$，$R(u)=1+\int_1^{u-1}R(t)\,dt/t$ 于 $u>2$。这一步只估计模板。

**双侧常数。** [线性筛定理 14.8](https://www.suzuyu1729.com/notes/NagoyaSeminar2022/RosserIwaniec.pdf#page=98)在筛参数趋于 4 时给

$$
4\log 3-o(1)\le B(a)/T_a\le 4(R(4)-\log 3)+o(1).
$$

右端用 $4(1+\int_1^2 \log t\,dt/(1+t))$，由 $R$ 的递推恰是上式。用 $R(8)\le 8(.563)$ 先复得原下界 $.890$。进一步，在 $0\le t\le1$，用

$$
B_j(t)=\sum_{i=0}^{24}\frac{(1-t)^i}{(j+1)^{i+1}},
 \quad B_j(t)\le\frac1{j+t}\le B_j(t)+\frac{(1-t)^{25}}{j(j+1)^{25}}.
$$

从 $R_1(t)=1$ 起，对 $R_{j+1}(x)=R_j(1)+\int_0^x R_j(t)/(j+t)\,dt$ 在两端分别代入下、上多项式，$R_j(t)=R(j+t)$。上下界均非负，递推保序。六次有理多项式积分给 $2.24583296<R(4)<2.24583297$，$4.49167586<R(8)<4.49167587$。对 $\log3=2\operatorname{arctanh}(1/2)$ 取 24 项及几何尾界。精确通分见核验脚本。故

$$
\boxed{\quad .90277 < \frac{S(a)+\mathcal D_a^*}{T_a}<1.09721 .\quad} \tag{3}
$$

这两个常数已为 $o(1)$ 留出严格余量。以 $a=b$ 时可把 $S(b)$ 换为 $\mathcal H_1$。由非负性无条件得到 $\mathcal D^*<1.09721T_b$。仍未达到所需上界，但有较宽的充分条件

$$
\mathcal D^*\le .90134T_b\ \Longrightarrow\ \mathcal H_1>V/700,\qquad
 \mathcal D^*\le .90140T_b\ \Longrightarrow\ G_I>0 . \tag{4}
$$

第一条用 $.00143>1/700$，第二条用 $.00137>3/2193$。若重新选择系数为 0，直接用 $a=b_1$，$\mathcal D_{b_1}^*\le .90277T_{b_1}$ 已充分。该量是另一份偏差，不把此门槛移植给原 $\mathcal D^*$。

## 2. 跨线和与完整容斥的同一张表

按[联合筛法的反馈](CROSS-PAIR-LOG-MOMENTS.md)，拆 $m=uv$，$u$ 只含 $<w_0$ 的底数，$v$ 只含 $[w_0,D]$ 的底数。分别记 $J_>(n)$ 为 $v>Q_0$ 的贡献，$J_\times(n)$ 为 $v\le Q_0<uv$ 的贡献。**以下是逐行等式。**

$$
\begin{aligned}
 J_\times(n)
 &=\sum_{\substack{v\mid n,\ v\le Q_0,\ v>1\\P^-(v)\ge w_0}}
     (-\mu(v))\sum_{\substack{u\mid n,\ P^+(u)<w_0\\u>Q_0/v}}\mu(u)
    =(R_0(n)-1)L_0(n),\\
 J_>(n)&=C(n)-R_0(n)L_0(n),\\
 \Delta_a J_\times&=\Delta_a(R_0 L_0)+O_A(M/L^A).
 \end{aligned}\tag{5}
$$

约定 $P^+(1)=1$。第一式是把内和补全再减掉低段。若 $n$ 已粗糙，$u=1$ 不可能跨线。若有小底数，补全值为零。第二式由 (1) 作差。特别是第三式将原本全由非粗糙行提供的不完整和，换成只含粗糙行的有界权。换行发生在误差表求和后，不能对每行这样做。主项中 $R_0 L_0$ 的绝对值至多 $7+21+35$，素数行严格为零。

**互补约数进一步消元。** 在粗糙合数中，剔除重复底数以及有因子落在 $[Q_0,n/Q_0]$ 的行。记 $j=\Omega(n)$，$s_2$ 数积小于 $\sqrt n$ 的二元子集。下表均为 $n$ 端，与 $q$ 端的三因子无关。

| 行型 | $R_0L_0$ | $J_>$ |
| --- | ---: | ---: |
| 素数 | 0 | 0 |
| $j=2,4,6$ | 1 | 0 |
| $j=3$，最大底数 $>\sqrt n$ | 1 | 0 |
| $j=3$，最大底数 $<\sqrt n$ | 3 | $-2$ |
| $j=5$ | $15-2s_2$ | $2s_2-14$ |
| $j=7$ | 21 | $-20$ |

证明如下。远离截断线时 $L_0$ 取小于 $\sqrt n$ 的全部非平凡约数，权为 $-\mu$。偶数个底数时互补约数的 Möbius 值相同，连同 1 的下半和为零。三个底数时直接列举。五个底数时全部单底数可见，有 $10-s_2$ 个小三元积，故 $L_0=5-s_2+10-s_2$。七个底数时每个四元积至少 $D>\sqrt n$，故 $L_0=7-21+35$。五底数中两条大二元边不能不相交，否则积大于 $n$。两两相交的简单边族或共用一顶点，或包含于三角形，因此 $6\le s_2\le10$。特别地 $2s_2-14\in[-2,6]$，没有统一符号。

写表中第三列为 $h(n)$，非粗糙行、重底和边界带上置零，则对每个充分大偶数

$$
\boxed{\quad
 \mathcal D_a^*=\Delta_a J_\times+\Delta_a h+
            O_K(T_a(\log L)^3/L).\quad} \tag{6}
$$

这里只近似 $J_>$。对重底直接用 $O(M^{7/8} L^{O(1)})$。边界行写 $n=de$，$d\asymp D L^{O_K(1)}$，$d,e$ 均无小于 $w_0$ 的素因子。每个二倍段的粗糙 $d$ 倒数和 $\ll1/L$，共有 $O_K(\log L)$ 段。对固定 $d$，真实列要求 $e,M-de$ 同时避小素数，用[双禁类上筛](PHASE-MOVING.md)得 $\ll \rho M/(dL^2)$，筛素数只取到 $M^{.01}<w_0$，$d$ 全部可逆。模板列只要求 $e$ 粗糙，另乘 $\|a^\circ\|_\infty\ll(\log L)^2/L$，得 $\ll M(\log L)^2/(dL^2)$。求和即证。截断端点放入坏带，避免了平方根等号歧义。

**不能拆成两笔独立增益。** (5) 给 $\Delta_a J_\times$ 的粗糙表示，表中两列恰好逐行互补。若把它和 $\Delta_a h$ 各自的有利部分同时使用，就会丢掉其余同一批行上的不利符号。特别是 $v>Q_0$ 完全消掉偶数层，$v\le Q_0<uv$ 仍通过第三式携带它们。四阶最后一项单独合回后为 $-R_0[k'\ge4]\binom{k'-1}3$。这与表内合并前三阶后的系数不同。

## 3. 真正估计原偏差的短区间结果

令 $\mathcal J=(X,X+H]\cap 2\mathbb Z$，$\ell=\log X$，$H\le X^{1-\epsilon}$。对每个允许的窗口有

$$
\begin{array}{ll}
 H\ge X^{2/15+\epsilon}:&
 \displaystyle\left|\sum_{\mathcal J}\mathcal D^*\right|
       < .00120\sum_{\mathcal J} T_b ,\\[3pt]
 H\ge X^{1/3+\epsilon}:&
 \displaystyle|\mathcal D^*|<.00120\,T_b
 \quad\text{除 }O_{\epsilon,A}(H/\ell^A)\text{ 个目标外}.
 \end{array}\tag{7}
$$

取 $K$ 足以给 (1) 后的低段 $o(V)$ 即可，例外指数 $A$ 可任意固定。这次直接估的是**粗糙反射合数**上的偏差。没有先用 $G_I$ 或 $\mathcal H_1$ 的典型下界。

**第一步，分离四因子。** (3) 和 $0\le S(b_4)\le(4+o(1))T_{b_4}$ 给

$$
-3.09723-o(1)\le\mathcal D_{b_4}^*/T_{b_4}\le1.09721 .
$$

$3T_{b_4}/T_b\le3\kappa_4+o(1)<3/(4\cdot2193)+o(1)$。把左端的绝对值也计入后，损失比例小于 $.00107$。线性分解 $\mathcal D^*=\mathcal D_{b_1}^*+3\mathcal D_{b_4}^*$ 使用同一个模板密度算子和同一截断线。

**第二步，反向使用素数分布。** 对 $b_1$，由 (1) 只需估计 $\Delta_{b_1}C$。冻结 $n$ 端为 $n\in(.30X,.40X]$ 且为 $X^{1/8}$ 粗糙合数的指示 $c_X(n)$。每目标端点移动及阈值穿越只影响 $O(H+X^{7/8})$ 行。对 $q=M-n$ 一侧应用[有符号篇第 2、3 节](PHASE-SIGNED.md)的估计，起点尺度改为 $X/2$。具体地

$$
U_M=\sum_n c_X(n)\Lambda(M-n)-\rho(M)\sum_n c_X(n)
$$

满足第一档 $|\sum_{\mathcal J}U_M|\ll_B HX/\ell^B$，第二档 $\sum_{\mathcal J}|U_M|\ll_{\epsilon,B} HX/\ell^B$。

* 第一档由 [Guth–Maynard 推论 1.4](https://arxiv.org/pdf/2405.20552#page=3)在互异整数起点 $X-n$ 估计，奇 $n$ 只需去掉 2 的幂。$\sum_{\mathcal J}\rho(M)=H+O(\ell^{O(1)})$ 由欧拉积展开。超过原长度上限时分段，对坏点损失按段长相加。
* 第二档用 [Matomäki、Radziwiłł、Shao、Tao、Teräväinen 定理 1.1(ii)](https://arxiv.org/pdf/2411.05770#page=4)及有符号篇的分块 Parseval 证明。将 $n$ 按随机偏移切成长 $H$ 的块，选使坏块数 $\ll_B X/(H\ell^B)$ 的偏移。每个好块的误差频谱上界乘 $\|c_X\|_{2,\text{块}}\sqrt H$，总误差可取任意对数节省。小素数模型对 $c_X$ 的主项来自 2 至 7 个标号素数盒，按 (2) 下方的同一论证。这里在 $n$ 端确实只有合数列。
* 反射的 $q$ 在固定比例内，$\log q=L+O(1)$。要控制去权误差，可先用 $B(b_1)\ll V$，故每目标损失 $O(V/L)$，另付高次幂 $O(\sqrt M L)$。模板 $\sum_q b_1^\circ C=(\rho/L)\sum c_X+o(V)$，同样由小素数容斥给出，且 $X_{b_1}/|I|=1/L+O(1/L^2)$。第一档把 $1/L$ 冻结为 $1/\ell$ 的代价可忽略。

所以 $\mathcal D_{b_1}^*$ 第一档有符号总和为 $o(\sum T_b)$，第二档除所列例外为 $o(T_b)$。和第一步合并证明 (7)。同一办法可对 $b_1$ 下的 $\Delta_{b_1}J_\times$、$\Delta_{b_1}J_>$ 分别给出这两档结论。依据是 (5) 的有界粗糙表示及第 2 节表格，表内各类可按乘积切口对因子盒分格，边缘由 (6) 的误差吸收。冻结 $\sqrt n$ 直接按当前 $n$ 分类，无须冻结一条随目标任意变化的权。该分项推论不延伸为指定目标的绝对误差。

三种反例、模板保持条件及与零点的对应见[检验篇](PHASE-SPECTRAL-TESTS.md)。
