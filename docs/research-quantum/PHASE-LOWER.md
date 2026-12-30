# 第四轮 · 带相位参考波的逐点下界与四因子常数

整理　**Le Cao**　·　[首页](../../README.md) · [总索引](../README.md) · [素数分拆、量子方法与筛法](../contents/research-quantum.md)

2026-12-16 · [目录](README.md) · [小素因子相位](PHASE-FOUR.md) · [短区间平均](PHASE-WINDOW.md) · [两种反例检验](PHASE-TWO-MODELS.md)

**B 类纸面结论。** 对每个充分大偶数，原带权和有一个只含普通整除列的单侧下界 (3)。另一条只标记小素因子的有符号相位和满足 $Q>V/20$。两者均不输入分拆下界。把原参考波的充分门槛降至 $V/731$，仍未逐点达到。

令 $I=[.60M,.70M)$，$z=M^{.24}$，$h=M^{.28}$，$L=\log M$，$T_0=\sqrt M/2$，$T_1=M^{.52}$，$Y=M^{.46}$。下文

$$
\rho=2\prod_{p>2}(1-(p-1)^{-2})
       \prod_{p\mid M,\ p>2}\frac{p-1}{p-2},\qquad V=\rho |I|/L^2 .
$$

$R_I$ 收录 $q\in I,\ P^-(q)\ge z,\ M-q$ 为素数的整数。$G_I$ 数其中的素数，$D_4$ 数 $\Omega(q)=4$ 的行。可取 $A\subset R_I$，在相应公式中把 $G_I$ 换成 $P$，其他计数也同步限制。

## 1. 从两档赋值到原分母带

写 $m_j=\Omega(q)+\sum_{p>T_j}\nu_p(q)$，$\xi_j=i^{m_j-3}$。把[第三轮复差](PHASE-MATRIX.md)合并在同一行上得

$$
\sigma=-\tfrac12(\Re+\Im)\xi_0+\tfrac12(\Re-\Im)\xi_1 .
$$

$m=2,3,4$ 依次给 $-i,1,i$。素数为 $2\to2$。半素数起点至少为 3，因为 $T_0^2<M/2$，终点至多为 3，因为 $T_1^2>M$。三因子起点为 3 或 4，终点为 3，因为每个素因子 $<M/z^2$。四因子的底数都小于 $h$，故为 $4\to4$。这些论证计重，也包括半素数平方及切点等号。前半投影在 $2,3,4$ 上取 $1/2,-1/2,-1/2$，后半取 $1/2,1/2,-1/2$。于是

$$
\sigma=[q\text{ 为素数}]-[\Omega(q)=4],\qquad S_{\rm high}=G_I-D_4. \tag{1}
$$

为避免把上端 $h$ 与参考波混用，令

$$
A_0(t)=\sum_{t<r\le2t}\mu^2(r)/\varphi(r),\quad
 H(q)=\frac1{A_0(Y)}\sum_{Y<d\le2Y}\frac{\mu(d)c_d(q)}{\varphi(d)},\quad
 \mathcal H_1=\sum_{R_I}\sigma(q)H(q).
$$

由 $c_d(q)=\sum_{e\mid(d,q)}e\mu(d/e)$，$2Y<z^2$ 只允许 $e=1$ 或单素数 $p$。后者 $d/p<p$，所以

$$
H(q)=1-\sum_{p\mid q,\ p\le2Y}b_p,\qquad
 b_p=\frac{p A_0(Y/p)}{(p-1)A_0(Y)} .
$$

这一步只读不同底数。分母带的 $A_0(t)=\log 2+O_\gamma(t^{-\gamma})$ 对 $t\ge1$、任意固定 $0<\gamma<1/2$ 成立。把 $\mu^2/\varphi$ 写成 $1/n$ 与乘法函数 $g_0$ 的卷积，$g_0(p)=-g_0(p^2)=1/(p(p-1))$，更高次为零。有 $\sum g_0=1,\ \sum|g_0(n)|n^\gamma<\infty$，调和段误差 $\ll\min(1,n/t)$ 给出结论。因此

$$
\delta=\max_{z\le p\le h}|b_p-1|\ll_\gamma M^{-.18\gamma},\qquad
 \mathcal H_1=G_I+\sum_{\Omega(q)=4,\ q\in R_I}\left(\sum_{p\mid q}b_p-1\right).
$$

重复底数行至多 $\sum_{m\ge z}M/m^2\ll M/z$。由下节独立证明的 $D_4\ll V$，得

$$
\boxed{\mathcal H_1=G_I+3D_4+O_\epsilon(V M^{-9/100+\epsilon}).} \tag{2}
$$

取 $\gamma=1/3$ 即回到 $O(V M^{-3/50})$。这也解释了[衍射方向无标签临界带](../research-diffraction/CRITICAL-BAND.md)的绝对值节省为何不能直接决定此处的符号。

**一个逐点的普通读数下界。** 取[有序权](PHASE-FOUR.md)的 $J=\sum_{R_I}J_3$，取 $E_4=\#\{p^4\in R_I\}$，可用每个 $p$ 一项 $F(p^2;\{p^4\})$。则

$$
\boxed{\mathcal H_1\ge (1/2-\delta)(J-E_4)-O_\epsilon(M^{29/200+\epsilon}/L).} \tag{3}
$$

异底数有 $r=4,3,2$ 个时，权至少 $r-1-r\delta$，而对应 $J_3$ 最大为 $6,3,2$，逐项可比。素数上 $1\ge1/2-\delta$。二、三因子两边皆零。只有 $p^4$ 可能给负贡献，此时 $p\asymp M^{1/4}$，$b_p-1\ll_\epsilon M^{-.105+\epsilon}$，用素数计数上界即可。若把这些 $b_p-1$ 按实际单点读数加回右侧，可完全去掉余项。式 (3) 不含分拆数或四因子模数。$J$ 的普通模数上限是 $M^{2/3}$，其所需的正下界仍未从素数分布推出。系数 $1/2$ 已受异底四因子行的 $3:6$ 限制。只有 $J$ 的逐点上界时不能倒用此式。

## 2. 重建四因子上筛并略收紧积分

定义

$$
\kappa_4=\frac1{24}\int_{\substack{t_1,t_2,t_3\ge.24\\t_4=1-t_1-t_2-t_3\ge.24}}
 \frac{dt_1dt_2dt_3}{t_1t_2t_3t_4},\qquad
 \beta_2=\frac12\int_{[.24,.28]^2}\frac{ds\,dt}{st(1-s-t)} .
$$

记 $N_j$ 为 $R_I$ 上[小因子重数](PHASE-FOUR.md) $k=j$ 的行数。$N_2$ 只能来自两个小素数乘一个大素数，因为 $h^2<M/2$，四因子必有 $k=4$。两个小底数可重复，第三个至少 $.60M^{.44}>h$。则逐点

$$
D_4\le(4\kappa_4+o(1))V,\qquad N_2\le(4\beta_2+o(1))V .\tag{4}
$$

以下把[盒子大筛](PHASE-SIEVE.md)所需的输入与常数重算一遍。没有使用第三轮的色散或带权良分解结论。

1. **反射前计数。** 四元按有标号底数计，三元只标记头两个小底数。先在素数坐标上以相邻比 $1+L^{-6}$ 作外覆盖，格数为固定对数幂。乘积溢出 $I$ 至多 $O(ML^{-6})$ 个整数，每个至多 24 种标号，单坐标阈值直接切格。重底元组共 $O(M/z)$。在每格用素数定理并按格相加，余项可节省任意固定对数幂。倒数第二步固定前几个坐标，在最后一个坐标令乘积为 $q$，再令前面坐标为 $M^{t_i}$。由 $q\in I$ 有 $\log q/L=1+O(1/L)$，最后的对数分母及边界只损 $O(1/L)$ 的相对精度。除以 $24,2$ 后得到 $(\kappa_4+o(1))|I|/L,(\beta_2+o(1))|I|/L$。
2. **移动剩余类。** 盒内有标号系数 $a_n\le24$，和为 $X_0$。对任意固定 $A>0$，$Q_0=\sqrt M/L^{C_A}$，取 $C_A$ 足够大，得

$$
\sum_{d\le Q_0}3^{\omega_0(d)}
 \max_{(v,d)=1}\left|\sum_{n\equiv v\bmod d}a_n-X_0/\varphi(d)\right|
 \ll_A M/L^A ,
$$

其中 $\omega_0$ 数不同素因子。先去权。主特征中去掉与 $d$ 不互素的元组至多 $O(M^{.76})$ 个，除 $\varphi(d)$ 再求和足够。导出特征写 $d=fk'$，小导子 $1<f\le L^B$ 按原坐标分开，一项用 [Siegel–Walfisz](https://tigerweb.towson.edu/akumchev/distributionofprimesnotes.pdf#page=10)，删掉整除 $k'$ 的素数只损常数项。大导子按 $f\asymp F$，固定 $k'$，把坐标分成两个非空组，尺度 $A_1B_1\asymp M$。系数有界，互素限制放入系数。用 $\varphi(fk')\ge\varphi(f)\varphi(k')$ 及两次[乘法大筛](https://users.renyi.hu/~gharcos/large_sieve.pdf)，除去外因子 $1/\varphi(k')$ 后上界为

$$
\frac{\sqrt{(F^2+A_1)(F^2+B_1)A_1B_1}}F
 \ll M/F+M/\sqrt{A_1}+M/\sqrt{B_1}+F\sqrt M .
$$

求和损失 $O(L^2)$，取大 $B,C_A$ 即可。加权用柯西，单模误差 $\ll M/\varphi(d)$，$\sum_{d\le Q_0}9^{\omega_0(d)}/\varphi(d)\ll L^9$。起初多取对数节省支付全部格数。此证明允许 $v=M\bmod d$。
3. **反射端平方权。** 筛去 $M-n$ 的小素因子，略去整除 $M$ 的素数。取 $W=M/\varphi(M)$，$J_0=\lfloor\sqrt{Q_0}\rfloor$，在平方自由 $(d,M)=1$ 上密度 $1/\varphi(d)$，$v_0(d)=\prod_{p\mid d}(p-2)^{-1}$。Selberg 平方权的分母 $G_0=\sum_{d\le J_0,(d,M)=1}\mu^2(d)v_0(d)$。将主型按公因子对角化为 $\sum_r v_0(r)^{-1}(\sum_{r\mid d}\lambda_d/\varphi(d))^2$，令括号为 $\mu(r)v_0(r)/G_0$。反演得 $\lambda_1=1,\ |\lambda_d|\le1$，后者把与 $d$ 互素的 $t\le J_0/d$ 乘遍 $d$ 的约数与分母比较。每个最小公倍数最多付 $3^{\omega_0}$ 次。按根基放宽素因子幂得

$$
G_0\ge\sum_{n\le J_0,(n,M)=1}\frac1n\prod_{p\mid n}\frac{p-1}{p-2}
 \ge\frac{\log J_0}{W}\prod_{p\nmid M}\left(1+\frac1{p(p-2)}\right)-O(1/W)
 =\frac{\log J_0}{\rho}-O(1/W).
$$

中间一步展开乘积，用 $\sum_{m\le x,(m,M)=1}1/m\ge(\log x)/W$，延长级数时带 $\log d$ 仍绝对可和。因 $\log J_0\sim L/4$，每盒至多 $(4+o(1))\rho X_0/L$ 加分布误差。内段的反射素数都大于 $J_0$。这证明 (4)。对 $q$ 本身为素数的序列改用 [Bombieri–Vinogradov](https://terrytao.wordpress.com/2015/01/10/254a-notes-3-the-large-sieve-and-the-bombieri-vinogradov-theorem/) 和同一个平方权，也得 $G_I\le(4+o(1))V$。

**积分常数。** 分母乘积在单纯形的最小值为 $.24^3\cdot.28$，先复得 $4\kappa_4\le25/54432<1/2177$。改用均匀单纯形点 $u_i\ge0,\ \sum u_i=1$，$t_i=.24+.04u_i$，$x_i=4t_i-1=(4u_i-1)/25$。记 $a=-\sum\log(1+x_i)$。$\sum x_i=0$ 且 $-.04\le x_i\le.12$。二阶余项和顶点最大值给

$$
0\le a\le\frac{\sum x_i^2}{2(.96)^2}\le1/96,\qquad e^a\le1+(191/190)a .
$$

后一式把二次以上项用 $a^2/(2(1-a))$ 控制。再按三次展开对数，四次以上绝对值总和至多 $.12^2\sum x_i^2/(4\cdot.88)$。由边缘密度 $3(1-u)^2$ 得 $\mathbb E\sum x_i^2=12/3125$，$\mathbb E\sum x_i^3=8/78125$。故

$$
4\kappa_4=\frac{1024}{2250000}\mathbb E e^a
 \le\frac{1024}{2250000}
 \left[1+\frac{191}{190}\left(
 \left(\frac12+\frac{.12^2}{4\cdot.88}\right)\frac{12}{3125}
 -\frac8{3\cdot78125}\right)\right]<\frac1{2193} .\tag{5}
$$

右端严格不等式留下固定余量，足以吸收 $o(1)$。因此对充分大偶数逐点有 $S_{\rm high}\ge-V/2193$，且

$$
\mathcal H_1\ge V/731\quad\Longrightarrow\quad
 G_I\ge(1/731-12\kappa_4-o(1))V>0 .
$$

原提议 $V/700$ 也足够。仅由非严格 $D_4\le V/2193$ 与大 $O$ 余项无法得到临界点的严格正性，必须保留 (5) 的间隙。

## 3. 一个真正有正负号的逐点下界

令 $N=|R_I|$。对 $n=M-q$ 的素数序列，筛 $q$ 的 $p<z$。$p\mid M$ 不可能命中，因为 $n\asymp M$，其他素数密度 $1/(p-1)$。用上述 Bombieri–Vinogradov 到 $\sqrt M/L^C$，误差可取 $o(M/L^2)$，这里只用每模数一个既约类。维数一的乘积条件由 Mertens 公式给出，剔除 $p\mid M$ 只减小区间倒积。总乘积为

$$
\prod_{p<z,\ p\nmid M}(1-1/(p-1))=(1+o(1))\rho e^{-\gamma_E}/\log z ,
$$

其中 $p\mid M,\ p\ge z$ 只有有界个。用[线性筛下界与筛函数，Suzuki 定理 14.8](https://www.suzuyu1729.com/notes/NagoyaSeminar2022/RosserIwaniec.pdf#page=98)，$s=\log(\sqrt M/L^C)/\log z\to25/12$，$f(s)=2e^{\gamma_E}\log(s-1)/s$。因此

$$
N\ge(4\log(13/12)-o(1))V . \tag{6}
$$

这里只要求粗糙性。上筛也给 $N\ll V$。以 $e^{i\pi/3}$ 标记 $[z,h]$ 内的素数，以 1 标记其他素数，完全乘法延拓。由缺档 $k\in\{0,1,2,4\}$ 得

$$
Q=\sum_{q\in R_I}\cos(\pi k(q)/3)=N_0+\tfrac12N_1-\tfrac12 N_2-\tfrac12D_4
  =\tfrac12 N+\tfrac12 N_0-N_2-D_4,
$$

$$
\boxed{\quad Q\ge(2\log(13/12)-4\beta_2-4\kappa_4-o(1))V>V/20.\quad} \tag{7}
$$

最后用 $2\log(1+1/12)>23/144$，矩形四个顶点比较得 $st(1-s-t)\ge.24^2\cdot.52$，所以 $4\beta_2\le25/234$，且 $23/144-25/234-1/2193>1/20$。不需先对 $G_I$ 或某个三因子盒取正下界。

**与原参考波的差异。** 记 $B_0=N_0-G_I$，只数没有小底数的合数。精确到 (2) 的余项，

$$
\mathcal H_1=Q-B_0-\tfrac12 N_1+\tfrac12N_2+\tfrac72 D_4
       +O_\epsilon(V M^{-.09+\epsilon}).\tag{8}
$$

素数系数始终为 1。这里按 $k$ 重新分组，三因子进入 $Q$ 的净贡献在右端恰好冲销，无权再加 $D_3$。要沿此路证明原命题，尚须把
$Q-B_0-N_1/2+N_2/2+7D_4/2$
逐点控制到 $V/731$ 加固定正余量。[双重检验](PHASE-TWO-MODELS.md)说明仅靠 (6)、(7) 和合数上界会漏掉什么。

## 4. 把同一个 $Q$ 接回分母带

式 (8) 中看似需要分别识别 $B_0,N_1,N_2$。有一个不要求这些分类计数的改写。用[小因子篇](PHASE-FOUR.md)的 $r,s$，即不同小底数个数和其中平方整除的个数。置

$$
A_{\rm ord}=N-\frac12\sum_{R_I}\left(r+\binom r2\right)-\sum_{R_I}s,\qquad
 W_Q=Q-A_{\rm ord}.
$$

$A_{\rm ord}$ 除总数外只读整段的 $F(p),F(p^2),F(pp')$，其中 $p,p'$ 均在 $[z,h]$，成对时取 $p<p'$。最大模数 $M^{.56}$，模数数目 $O(M^{.56}/L^2)$。没有用带标签的整除计数。

**逐行表。** $k=0,1$ 时 $W_Q$ 的行值为零。$k=2$ 时，两异底数给 $-1/2-1+(2+1)/2=0$，同底数给 $-1/2-1+1/2+1=0$。余下只有

| 四因子重数 | $1111$ | $211$ | $22$ | $31$ | $4$ |
| --- | ---: | ---: | ---: | ---: | ---: |
| $W_Q$ | $7/2$ | $5/2$ | 2 | 1 | 0 |
| $J_3$ | 6 | 3 | 2 | 1 | 1 |
| $\sigma H$ 下界 | $3-4\delta$ | $2-3\delta$ | $1-2\delta$ | $1-2\delta$ | $b_p-1$ |

由此得到第二个**逐点独立估计**及一个保留原素数系数 1 的单侧恢复式

$$
\begin{aligned}
 &0\le W_Q\le\tfrac72 D_4\le(14\kappa_4+o(1))V<V/626,\\
 &A_{\rm ord}\ge(23/144-25/234-9/(2\cdot2193)-o(1))V>V/20,\\
 &\boxed{\mathcal H_1\ge J-E_4-\frac{6+8\delta}{7}W_Q+
           \sum_{p^4\in R_I}(b_p-1).}
 \end{aligned}\tag{9}
$$

第二行用 (7) 未舍入的常数再减去第一行，严格比较可直接通分。第三行由表逐列比较，异底四因子列恰好取到所列下界。$J$ 已有普通菜单，$E_4$ 和末和用同一批单点。特例 $a^4$ 不能遗漏。还可保留 $S_{\rm high}$，得到

$$
S_{\rm high}+\tfrac27 W_Q\ \le\ G_I,\qquad
 J-E_4-\tfrac{12}7W_Q\ \le\ G_I\ \le\ J-E_4-W_Q .\tag{10}
$$

(10) 的第一个下界和第二个下界与真值相差皆 $\ll V/(zL)$，因为仅有重复四因子行损失，应用[小因子篇第 2 节的平方容量](PHASE-FOUR.md)。右端上界未声称这种精度。用 $S_{\rm high}$ 的形式读相位时 $Q$ 的实误差只传入 $2/7$，同时必须支付 $S_{\rm high}$ 和 $A_{\rm ord}$ 的误差。用 $J$ 时可完全不读高阈值相位，普通模数上限回到 $M^{2/3}$。按整数方向的七行交换，两侧 $W_Q=0$，$J$ 区分两侧，与表相符。

**新条件的净作用。** $Q$ 的主量中有按普通列可求的 $A_{\rm ord}$，(9) 还给出它自己的正下界。真正读四因子的差 $W_Q$ 在素数上为零。因而只能拿这个差修复四因子，不能把 (7) 的 $V/20$ 留作新的素数供给。若改用 (9) 的最后一行，$W_Q$ 的符号为负，要求上控该差并下控 $J$。首次消去的三因子在 (9)、(10) 都为零。

**保留正号的另一种接法。** 令 $E_{22}=\sum e-E_4$，只需已列出的平方单点。由分母带的精确展开，$\mathcal H_1-S_{\rm high}$ 在四因子上恰为 $\sum_{p\mid q} b_p$，其余为零。逐列代入上表还得

$$
\boxed{\quad \mathcal H_1\ge S_{\rm high}
   +(1-\delta)\left(\frac{8W_Q-2E_{22}}7+E_4\right).\quad} \tag{11}
$$

括号在五类上分别为 $4,20/7,2,8/7,1$，逐个不超过不同底数数目 $4,3,2,2,1$。删掉 $E_{22}$ 修正会使 $a^2b^2$ 行被高估。该式保留素数系数 1，右侧的新增普通模数不超过 $M^{.56}$。$Q$ 系数为正时伴随相反系数的 $A_{\rm ord}$，还要独立估计 $S_{\rm high}$。两种替代表都通过这个逐行不等式，删除配对时两边都同减 $G_I$。
