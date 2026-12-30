# 第七轮 · 从整段负部到预筛后的核心和

整理　**Le Cao**　·　[首页](../../README.md) · [总索引](../README.md) · [素数分拆、量子方法与筛法](../contents/research-quantum.md)

2026-12-16 · [原式](CROSS-PAIR-DIVISOR-MAIN.md) · [四素数分组](CROSS-PAIR-SIGNED-GROUPS.md) · [总表](CROSS-PAIRS.md)

这是逐偶数无条件的**有符号替换**和由此得到的充分条件。没有改变 $T_s,N_S$ 的定义。新权需要额外的逐位置小因子信息，不能从一串 $T_s$ 免费得到。

## 1. 固定四素数时，连单底数幂项也可从总和中去掉

用分组篇 (2)。固定 $p\in S$，$v=p^j$，要对 $s,b$ 与 $P$ 互素的项估计

$$
(\log p)\sum_{\substack{svb<M\\ b>D\\(sb,P)=1}}\mu(b)\Lambda(M-svb).
$$

把 $b$ 延至 1，则 $\sum_{b\mid k}\mu(b)=\mathbf1_{k=1}$，总计只余 $(\log p)\Lambda(M-v)$。扣掉 $b\le D$ 时，先限 $v\le L^C$，用 $e\mid P$ 容斥 $s$，模数 $evb\le P L^C D$。因 $(b,P)=1$，BV 后的主项只有 $\sum_{b\le D,(b,MP)=1}\mu(b)/\varphi(b)$，它有任意对数节省。大 $v$ 直接按 $M L^2/v$ 求和。故所有单底数幂项的全段带符号和为 $O_{J,S}(M/L^J)$。同样估计其 $s\ge Y$ 小计，用主项篇 (4) 的换序，模数 $evb\le PM/Y$，端点 $b\le t/(vY)$。故取 $Y=\sqrt M L^{B_0(J,S)}$ 即可。于是

$$
G_\Lambda=\mathfrak S(M)M+
 \sum_{\substack{2\le s<Y\\(s,P)=1}}\log s
   \sum_{\substack{b>D\\sb<M\\(b,P)=1}}\mu(b)\Lambda(M-sb)
 +O_{J,S}(M/L^J). \tag{1}
$$

这是分组篇 (4) 的另一种选择。此处不能按每个 $s$ 同时消掉单底数幂项。下文保留 $S$ 固定，将一次独立的预筛加到分解端。

## 2. 缩小剩余支撑

给定 $J>0,\ 0<\epsilon<1/6$，令 $K$ 是足够大的固定常数，$c>0$ 是足够小的固定常数，依赖 $J,\epsilon$。取

$$
k_0=\lceil K\log L\rceil,\quad z=M^{c/\log L},\qquad
 Y=M^{1/2+\epsilon}.
$$

用 $P^-(1)=+\infty$。定义

$$
F_r^{(z)}=\mathbf1_{P^-(r)>z}\log r
       \sum_{\substack{d>D,\ rd<M\\P^-(d)>z}}\mu(d)\Lambda(M-rd).
$$

则对每个充分大的偶数

$$
\boxed{
 G_\Lambda=\mathfrak S(M)M+\sum_{2\le r<Y} F_r^{(z)}+O_{J,\epsilon}(M/L^J),
 \qquad
 \sum_{r\ge2}|F_r^{(z)}|\ll_{J,\epsilon}\mathfrak S(M)M(\log L)^2 .}\tag{2}
$$

后一式甚至允许先对内层逐项取绝对值。与原权相比，所需绝对值的直接上界少了几乎两个 $\log M$ 因子。预筛只查 $rd$ 有无 $\le z$ 的素因子，$z=M^{o(1)}$，远小于 $D$，仍允许无界个数的因子。这里没有将 $S$ 扩为判素用的分组集合。因 $z>\max S$，留下的 $r$ 都有 $r_S=r$。

## 3. 证明带符号公式

在原始恒等分解之前要求 $P^-(n)>z$。损失只来自 $n=p^a,\ p\le z$，至多 $O(zL^2)$。现在 $P^-(n)>z$ 等价于 $P^-(d),P^-(r)>z$ 同时成立。需要重估小 $d$ 主项及大 $r$ 尾部。

固定 $P^-(d)>z$，$(d,M)=1$。预筛 $r$ 时可略去 $\ell\mid M$ 的素数 $\ell$，代价只涉及反射端为 $M$ 的素因子幂。令 $Z=\prod_{\ell\le z,\ \ell\nmid M}\ell$，始终只取素数。对 $(r,Z)=1$ 用相邻的两阶 Bonferroni 截断，取 $\omega(e)\le k_0$ 及 $\le k_0-1$ 的 $e\mid Z$。因整列非负，先分别夹逼再乘 $\mu(d)$。在 $d\le D$ 或 $r\ge Y$ 的任一区域

$$
ed\le z^{k_0}\max(D,M/Y)\le M^{1/2-\epsilon/2}
$$

只须 $c(K+1)<\epsilon/2$。$e,d$ 的素因子完全分开，$ed$ 唯一确定两者。真实模数的误差因而可直接用一次 BV，对两个截断各一次。给 $r$ 的权 $\log r$ 非负，$t=rd$ 在 $[d,M)$ 或 $[dY,M)$，总变差 $O(L)$。主项中的两种截断都能换成

$$
W_z(M)=\prod_{\ell\le z,\ \ell\nmid M}(1-1/(\ell-1)).
$$

误差由 $\sum_{j\ge k_0}(\log L+O(1))^j/j!$ 控制，取 $K$ 足够大可小于 $L^{-J-10}$。再乘 $ML\sum_{d\le M}1/\varphi(d)\ll ML^2$ 即够。

剩下只要将主项篇 (2) 中的 $M$ 换成 $MZ$。不能把 $MZ$ 当作 $M$ 的固定幂。改用该篇的独立卷积证明，以 $\xi=1/\log z$ 代替 $1/\sqrt L$，在 $\ell\le z$ 上有 $\ell^\xi\le e$，在 $\ell\mid M,\ \ell>z$ 上有 $\sum\ell^{-1+\xi}\ll L z^{-1+\xi}$。所以 $\sum |h_{MZ}(a)|a^\xi\ll L^{C_0}$，$C_0$ 为绝对常数。对所有 $X\ge D$，卷积尾的支付因子 $X^{-\xi/2}\le L^{-1/(7c)}$。取 $c$ 更小即可得到所需任意预定精度。注意这里的 $c$ 随 $J$ 选择。局部因子逐个相消，

$$
W_z(M)\mathfrak S(MZ)=\mathfrak S(M).
$$

在小 $d$ 区间，积分下限 $d$ 改成 1 的代价 $\ll DL^2$。在大 $r$ 区间，两个 $d$ 截点分处 $D$ 与 $t/Y$，无支撑时为零，否则常数主项相消。由此得 (2) 第一式，包括 $r\ge Y$ 的带符号和有任意预定对数节省。这里没有将预筛后的 $Y$ 降到 $\sqrt M L^B$。

## 4. 绝对值估计

去掉非单位及反射素数幂例外按主项篇第 1 节。固定 $P^-(r)>z,\ (r,M)=1$，$r<M^{2/3}$，令 $X=M/r$。只需上界 $1\le d\le X$ 上的候选数。筛掉

$$
d\equiv0\bmod \ell\quad(\ell\le z),\qquad
 rd\equiv M\bmod \ell\quad(\ell\le M^{1/100}).
$$

反射素数本身 $\le M^{1/100}$ 的行合计 $M^{1/100+o(1)}$，另付。对 $\ell\le z$，若 $\ell\mid M$ 则两类合并，否则为两类。2 属于前者。大于 $z$ 的第二类在 $\ell\mid r$ 时为空，其余为一类。用[有限 Selberg 平方权](CROSS-PAIR-LOCAL-CAPS.md)支撑至 $M^{1/20}$，实际取整模数至 $M^{1/10}$，总误差 $\ll M^{1/10} L^{O(1)}$。分母至少为完整乘积的固定比例，因为归一化后的 $\mathbb E\log e\le L/100+\log z+O(1)$，由 Markov 即得。因此候选数

$$
\ll X\frac{\mathfrak S(M)}{L\log z}\frac r{\varphi(r)} .
$$

这里 $r/\varphi(r)=O(1)$，因所有素因子大于 $z$，总个数 $\le L/\log z$。乘上 $\Lambda$ 的上界 $L$，再用

$$
\sum_{\substack{r\le M\\P^-(r)>z}}\frac1r
 \le \prod_{z<p\le M}(1-1/p)^{-1}\ll L/\log z
$$

及 $\log r\le L$，得到 (2) 第二式。

**单侧目标。** 若能证明 $\sum_{r<Y}[-F_r^{(z)}]_+\le(1-\delta)\mathfrak S(M)M$，即得逐点正性。对 $4^k$ 而言，直接取绝对值与目标仍相差 $O_{J,\epsilon}((\log\log M)^2)$ 这一上界因子。这里只给新的充分条件，未给原始 $N_S$ 上界。两种账本不能相加。

## 5. 允许任意预定的常数误差时，可去掉最后两个对数因子

固定 $0<\epsilon<1/6$，仍用 $Y=M^{1/2+\epsilon}$。**另选**充分大的固定 $u$ 及 $z=M^{1/u}$。记

$$
B_u=\sum_{2\le r<Y} F_r^{(z)},\qquad N_u=\sum_{2\le r<Y}[-F_r^{(z)}]_+ .
$$

有下列无条件估计，先固定 $u$ 再令 $M$ 趋于无穷。

$$
\boxed{\begin{aligned}
 \frac{G_\Lambda-B_u}{\mathfrak S(M)M}
    &=1+O(u^2 e^{-\epsilon u/2})+O(u/\lfloor u/3-1\rfloor!)
            +o_{u,\epsilon}(1),\\
 \sum_{r\ge2}|F_r^{(z)}|&\ll u^2\mathfrak S(M)M .
 \end{aligned}}\tag{3}
$$

第二式取 $u>100$，照第 4 节，用 $L/\log z=u$。故对任意给定 $\eta>0$，可先选 $u=u(\eta,\epsilon)$，留下初等绝对上界仅为 $O_{\eta,\epsilon}(\mathfrak S(M)M)$ 的核心和，付出至多 $\eta\mathfrak S(M)M$ 的主项误差。全部余项都有 $r>z,\ d>D,\ \Omega(rd)<u$，且 $r<Y$。判素性没有用到 $\Omega(rd)$，这个上界由粗糙条件自动得到。

**证明第一式。** 先去掉分解端 $P^-(n)\le z$，在真实配对中仍只损 $O(zL^2)$。取出 $B_u$ 后，在 $t=rd$ 处合并其余区域，恰为

$$
d\le X_t=\max(D,t/Y).
$$

此式包括 $d=D$ 与 $r=Y$ 时的正确归属。对每个 $d$，$t$ 仍是连续段。筛 $r$ 改用[筛法基本引理，Tao 讲义引理 17](https://terrytao.wordpress.com/2015/01/21/254a-notes-4-some-sieve-theory/)，水平 $M^{\epsilon/2}$，参数 $\epsilon u/2$。密度 $g(p)=1/(p-1)$ 对 $p\nmid M$，其余为零，在 2 处为零。维数一的乘积条件由 Mertens 及 $\sum_{p>2}p^{-2}<\infty$ 一致满足。上下组合权绝对值至多 1，实际模数 $ed\le M^{1/2-\epsilon/2}$ 且分解唯一。和第 3 节一样先夹逼再按符号相加。于是 BV 后的连续主项为

$$
W_z(M)\int_1^M \sum_{\substack{d\le X_t\\P^-(d)>z,\ (d,M)=1}}
 \frac{\mu(d)}{\varphi(d)}\log(t/d)\,dt . \tag{4}
$$

原下限 $t\ge d$ 的改动仅对 $d\le D$ 出现，代价 $O(DL^2)$。基本引理相对误差 $O(e^{-\epsilon u/2})$ 乘的是**绝对质量**。因 $\sum_{d\le M,\ P^-(d)>z}\mu^2(d)/\varphi(d)\le\prod_{z<p\le M}(1+1/(p-1))\ll u$，且

$$
W_z(M)=(1+o_u(1))\frac{e^{-\gamma}\mathfrak S(M)}{\log z},
$$

总费用为 $O(u^2 e^{-\epsilon u/2}\mathfrak S(M)M)$。上式由逐素数因子相除，$p\mid M,\ p>z$ 的补因子积为 $1+O_u(1/z)$。

**有限因子数的连续积分。** 置 $v=\log X/\log z$。在 $0\le v\le u$ 一致地，

$$
\sum_{\substack{d\le X\\P^-(d)>z,\ (d,M)=1}}\mu(d)/\varphi(d)
 =\rho(v)+o_u(1),\qquad
 \rho(v)=\sum_{j\ge0}\frac{(-1)^j}{j!}
  \int_{\substack{t_i\ge1\\\sum t_i\le v}}\prod_i\frac{dt_i}{t_i}.
$$

空积项为 1。展开平方自由 $d$，每个 $p$ 给质量 $1/(p-1)$，位置 $\log p/\log z$。去掉重复坐标花费 $O_u(\sum_{p>z}p^{-2})$，删去 $p\mid M$ 花费 $O_u(1/z)$。由素数倒数和，单坐标质量弱收敛到 $dt/t$，有限重卷积的非空极限分布连续，故在全部截点一致。再积分得加权 $\log(X/d)$ 和为 $\log z\,(\int_0^v\rho(w)\,dw+o_u(1))$。因此 (4) 除以 $\mathfrak S(M)M$ 后为

$$
\frac{e^{-\gamma}}{M}\int_1^M
 \left(\int_0^{v_t}\rho(w)\,dw+\rho(v_t)\frac{\log(t/X_t)}{\log z}\right)dt+o_u(1),
 \qquad v_t=\frac{\log X_t}{\log z}.
$$

这是 Dickman 函数。为核对归一化，对上式定义的 $\rho$ 按单纯形边界微分，用 $\sum t_i=v$ 得 $v\rho'(v)=-\rho(v-1)$，$\rho=1$ 于 $[0,1]$。故 $v\rho(v)=\int_{v-1}^v\rho(w)\,dw$ 对 $v\ge1$ 成立，给出正性、单调性及 $\rho(v)\le1/\lfloor v\rfloor!$。对 $s>0$ 积分展开式给

$$
\int_0^\infty e^{-sv}\rho(v)\,dv=s^{-1}\exp\!\left(-\int_s^\infty e^{-w}\frac{dw}{w}\right)\ \longrightarrow\ e^\gamma .
$$

最后一步为 Euler 常数的标准积分式。用 $v_t\ge u/3-o(1)$ 与 $|\log(t/X_t)|\le L$ 得 (3)。固定 $u$ 时不能将粗糙 Möbius 零阶和径直写成任意负对数幂。

由 (3)，只须对某个精度足够的固定 $u$ 证明 $N_u\le(1-2\eta)\mathfrak S(M)M$。这一目标从对数尺度缩至常数尺度，尚差真正的单侧常数。特别是 $O(u^2)$ 不能读成小于 1。

## 6. 只在粗糙核心上使用加权二阶矩

接续几何方向[加权二阶矩](../research-geometry/GROUP-ENERGY.md)。取 $0<\eta<1/4$，固定 $u$ 使 (3) 第一式总误差至多 $\eta$。以下限 $2\le r<Y,\ P^-(r)>z$，$d,d'>D$ 也满足同一粗糙条件且各自乘 $r$ 小于 $M$。写 $t_0=(1/2+\epsilon)u$。用不同底数计数与第 5 节同样的积分，重复因子费用 $O_u(\sum_{p>z}p^{-2})$，得到

$$
\sum_r\frac1r=J(t_0)+o_u(1),\qquad
 J(t)=\sum_{j\ge1}\frac1{j!}
 \int_{\substack{x_i\ge1\\\sum x_i\le t}}\prod_i\frac{dx_i}{x_i}
 \le t-1\quad(t\ge1).
$$

定义有序非对角

$$
\mathcal O_u=\sum_r r\log^2r\sum_{d\ne d'}
       \mu(d)\mu(d')\Lambda(M-rd)\Lambda(M-rd').
$$

若

$$
\boxed{\quad
 \mathcal O_u\le\frac{(1-2\eta)^2}{J(t_0)}\mathfrak S(M)^2 M^2 ,
 \quad} \tag{5}
$$

则 $G_\Lambda\ge(\eta-o(1))\mathfrak S(M)M$。事实上 $\sum_r r(F_r^{(z)})^2=\mathcal O_u+O(MYL^4)$，对角逐 $r$ 只须付 $ML^4$，$Y=M^{1/2+\epsilon}$。再用带权 Cauchy 给 $\sum_r|F_r^{(z)}|\le(1-2\eta+o(1))\mathfrak S(M)M$。

逐点上筛已给 $|\mathcal O_u|\ll u^3\mathfrak S(M)^2M^2$。具体地先剔除 $\le M^{1/100}$ 的反射素数、反射高次幂和非单位项。所有被删项在第 4 节的逐 $r$ 估计外合计绝对值 $M^{1/2+o(1)}$。为避免由平方放大，直接对每个 $r$ 将被删项的总费用上界为 $O(\sqrt M L^2)$ 并与总绝对值合用，得其加权平方和 $\le Y M^{1+o(1)}=o(M^2)$。余下逐 $r$ 由第 4 节有 $\ll u\mathfrak S(M)M/r$，代入平方和并用 $J(t_0)\le t_0$ 即得。对 (5) 仍缺随 $u$ 的常数节省和符号信息。这里只对新核心取矩，不要求原始全段的非对角有同样界。
