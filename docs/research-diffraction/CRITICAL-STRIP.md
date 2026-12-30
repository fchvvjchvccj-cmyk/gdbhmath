# 第五轮 · 被小端素数占用的半素数库存与局部变化

整理　**Le Cao**　·　[首页](../../README.md) · [总索引](../README.md) · [衍射、频谱与临界距离](../contents/research-diffraction.md)

2026-12-16 · [索引](README.md) · [块容量](CRITICAL-SPECTRA.md) · [小端与零点](SQUARE-MIXED.md) · [联合筛法同期推导](../research-quantum/CROSS-PAIR-POWER-BLOCKS.md)

B 类纸面证明与 D 类展开分列。$M=4^k,\ H=\sqrt M,\ L=\log M$，$C_2=\prod_{\ell>2}(1-1/(\ell-1)^2)$，积取素数。这里是无权行数。只需估计被占用的库存时，可在零点公式之外直接对两个因子和反射余数同时筛。

## 1. 任意窄因子带的三项上界

固定 $0<c_0<1,\ 0<\epsilon<1/3$。取 $c_0\le a<b\le1$，任取连续区间 $\mathcal J\subset[M/2,M)$，长度 $V\le H$。记 $Q(\mathcal J;a,b)$ 数

$$
q=rs\in\mathcal J,\qquad r,s\in\mathbb P,\quad r\le s,\quad aH<r\le bH ,
$$

$E(\mathcal J;a,b)$ 另要求 $M-q$ 为素数。则逐区间一致有

$$
\boxed{\quad Q\ll_{c_0,\epsilon}\frac{V\log(b/a)+H^{2/3+\epsilon}}{L^2},\qquad
 E\ll_{c_0,\epsilon}\frac{V\log(b/a)+H^{2/3+\epsilon}}{L^3}.\quad} \tag{1}
$$

第二项把反射素数换成所有最小素因子 $>c_0H$ 的正整数也成立。因而对首块，

$$
\boxed{\quad \sum_{p<H,\ p\ {\rm prime}} h_c(M-p)\ll_c H/L^3,\qquad
 h_c(q)=\mathbf1_{q=rs,\ cH<r\le s,\ r,s\ {\rm prime}}.\quad} \tag{2}
$$

这既控制整块，又控制筛限改变时新失去的行。联合筛法方向同期取得整块三禁类上界。本篇保留 $V$ 和 $\log(b/a)$ 两个可缩小的长度。

### 证明第一步，窄双曲带上的同余类

将端点改记作 $Y-V'<rs\le Y$，$V'=V+O(1)$，端点按整数处理。先放弃 $r\le s$，仍有 $r\asymp H,s\asymp_{c_0}H$。对 $d\le H^{1/10}$ 及任意两个模 $d$ 余数 $\alpha,\beta$，格点数为

$$
\frac{V'\log(b/a)}{d^2}+O_{c_0}((H/d)^{2/3}). \tag{3}
$$

令 $r=\alpha+dm$，固定 $r$ 的个数为

$$
\left\lfloor\frac{Y/r-\beta}d\right\rfloor-
 \left\lfloor\frac{(Y-V')/r-\beta}d\right\rfloor.
$$

平滑部分为 $(V'/d)\sum_{r\equiv\alpha}1/r$，用积分比较得到 (3) 的主项加 $O_{c_0}(V'/(dH))$。两项的取整误差需相消，不能把每个 $r$ 的误差各付一次。

写 $N=H/d$。两条实函数 $f(m)=(Y'/(\alpha+dm)-\beta)/d$，$Y'=Y,Y-V'$，均有 $|f''|\asymp_{c_0}1/N$。

$$
\left|\sum_m e(h f(m))\right|\ll_{c_0}\sqrt{Nh}+\sqrt{N/h}
 \quad(1\le h\le N^{1/3}).
$$

对 $\{f(m)\}-1/2$ 的和使用区间计数偏差界，至多常数乘
$N/K+\sum_{h\le K}h^{-1}|\sum_m e(hf(m))|$。这是把区间 $[0,u)$ 的偏差在 $0\le u\le1$ 积分，取整等号也适用。取 $K=\lfloor N^{1/3}\rfloor$ 即得 (3)。区间比整段短时继续用 $O(N)$ 的长度上界，常数不依赖 $a,b,V$。

### 证明第二步，一次平方权筛

筛 $rs$ 或 $rs(M-rs)$。对奇素数 $\ell$，因 $M$ 是单位，禁类对数依次为 $2\ell-1$ 和 $3\ell-2$。后一式多出的 $\ell-1$ 对满足 $rs\equiv M$，与两坐标轴不交。在 2 处两者禁类数均为 3。记相应比例为 $\omega(\ell)$，乘法延拓到平方自由 $d$，则 $\omega(\ell)=j/\ell+O(\ell^{-2})$，$j=2,3$。由 (3) 和中国剩余定理，

$$
A_d=V'\log(b/a)\omega(d)+O_{c_0}(H^{2/3}d^{4/3}),
$$

其中 $A_d$ 数 $d$ 整除相应多项式的格点，误差中已允许 $d^2$ 个类。

选 $D=\lfloor H^\theta\rfloor$，$0<\theta<\min(1/20,\epsilon/10)$。用[Selberg 平方权的有限对角化](../assets/SIEVE-OVERLAP.md)，筛去所有 $\ell\le D$，主量除以

$$
\mathcal G(D)=\sum_{d\le D}\mu^2(d)\prod_{\ell\mid d}
                    \frac{\omega(\ell)}{1-\omega(\ell)}
 \gg_\theta L^j .
$$

验证下界时只取 $\ell\le D^\delta$ 的 Euler 积，等于 $\prod(1-\omega(\ell))^{-1}\asymp(\log D^\delta)^j$。按该积归一化后，各素数以概率 $\omega(\ell)$ 独立入选，$\mathbb E\log d\le j\delta\log D+O(1)$。固定 $\delta<1/(3j)$，由 Markov 至少一半质量落在 $d\le D$。最优平方权绝对值至多 $\prod_{\ell\le D}(1-\omega(\ell))^{-1}\ll L^j$，故 $D^2$ 个最小公倍数误差以粗界合计

$$
\ll H^{2/3}D^{14/3} L^{2j}\ll_\epsilon H^{2/3+\epsilon}/L^j.
$$

$r,s$ 均远大于筛限。反射小素数 $\le D$ 各自只容一个无序素因子对，另付 $O(D)$。这证明 (1)，也证明粗糙版本。若 $\mathcal J$ 只含整数点而不记录实长度，取 $V$ 为包含整数点的最短区间长度加 1 即可。

## 2. 混合差谱到底需要多准

置 $u(n)=\mathbf1_{n<H,\ n\ {\rm prime}}$，$v(q)=\mathbf1_{q\in J_0} h_c(q)$。固定 $c>0$ 且 $M$ 足够大时，大端 $q$ 均奇，$p=2$ 无贡献。对未经归一的特征和 $\widehat u_\chi=\sum u(n)\chi(n)$，有

$$
E_0=\sum_{p<H}u(p)v(M-p)
 =-\mathbb E^-_M\widehat u_\chi\overline{\widehat v_\chi}
 =[M](F_u F_v).
$$

同一位置项因两端不交消失。它是带位置和标签的反射实投影，普通差谱不能把两端的和强制为 $M$。两列分别由小端素数和大端半素数制备，未输入真配对数。Cauchy 只给 $\ll_c H/L^{3/2}$，式 (2) 还多节省 $L^{3/2}$，并且独立于零点假设。

令 $Q_j$ 为大端半素数行数，$R_j=g_j$ 为真配对数。$j$ 固定时小端 $n<(j+1)H<(cH)^2$，故没有小端允许合数，精确有

$$
G_{\min,j}=(R_j-Q_j+E_j)_+ .
$$

所有块中，大端半素数与小端允许合数重复或碰小端素数的行，也由 (1) 的粗糙版和小素数版一并控制。对另一方向的小端半素数若非空，必有 $n>c^2M$，因此证明中 $Y'\asymp_c M$，交换两端可得同阶界。平方行已由 $r=s$ 包含。对极限主尺度只需 $o(H/L^2)$，式 (2) 足够。要确定 $1/L$ 级临界移动，仍缺 $E_0$ 的主系数。

## 3. 位置常数、首块修正与一个更弱的条件式

记 $u=\log(1/c),\ u_*=C_2$。猜测的首块主量为 $R_0\sim4C_2 H/L^2$，$Q_0\sim4u H/L^2$。前者来自局部因子 $2C_2$ 及小端 $\log p$ 约为 $L/2$。后者来自 $r$ 在 $(cH,H)$ 时 $\int H\,dr/(r\log r\log(M/r))$。这是局部密度预测。不能把格点公式 (3) 直接用于两个变量都取素数的渐近式。

令 $e_M=L^3 E_0(e^{-C_2})/H$。由 (1)，$e_M=O(1)$，且任意固定 $K>0$，

$$
\sup_{|u-C_2|\le K/L}
 |E_0(e^{-u})-E_0(e^{-C_2})|\ll_K H/L^4 . \tag{4}
$$

原因是在该带 $V\le H$，$\log(b/a)\le K/L$。因此不需要先证明整段 $E_0$ 存在通用首系数，就可以冻结这一项。

**D 类局部推论。** 假设对每个固定 $K$ 一致有

$$
R_0=\frac{4C_2 H}{L^2}(1+2/L)+o(H/L^3),\qquad
 Q_0(e^{-u})=\frac{4uH}{L^2}+o(H/L^3),\qquad |u-C_2|\le K/L .
$$

则首块自身的临界值 $c_{0,\rm crit}$ 满足

$$
\boxed{\quad\log(1/c_{0,\rm crit})
 = C_2+\frac{2C_2+e_M/4}{L}+o(1/L).\quad} \tag{5}
$$

将 (4) 代入 $R_0-Q_0+E_0$，在右侧的 $u$ 预测点两边各移动 $\eta/L$，有符号差的主项为 $\mp4\eta H/L^3$。先选 $K$ 大于有界预测系数，再用单调性夹逼、令 $\eta$ 趋零。该论证容许跳跃，不要求临界处恰有相等行数。若再假设局部三素数密度预测 $e_M\to16C_2^2$，才得到 $2C_2+4C_2^2$ 的系数。这与[联合筛法第 5 节](../research-quantum/CROSS-PAIR-POWER-BLOCKS.md)一致。式 (5) 允许 $e_M$ 振荡。

**全局仍需检查所有块。** 对 $jH/M\to x>0$，令 $a=c^2<1/2$，大、小端预计可用库存之和按 $4H/L^2$ 归一化为

$$
\log(\sqrt{1-x}/c)+(\log(\sqrt x/c))_+,\qquad 0<x\le1/2 .
$$

此函数先减后增，在 $x=a$ 最小。对应真配对的预测为 $C_2/2$。当 $c=e^{-C_2}$ 时，内段最小值仍严格超过 $C_2/2$，等价于 $2\sinh C_2>1$，可由 $C_2>1/2$ 推出。$x\to0$ 的端段还要按 $\log((j+1)H)/L$ 区分小端素数密度。若这比值趋于 $\theta\in[1/2,1]$，配对预测为 $C_2/(2\theta)$，首块达到最大值。故没有从连续密度看出不同的极限常数。仍需一致的库存下界、真配对上界及某个端块的反向比较。全局 $c_{\rm crit}$ 取所有块中最小的 $c_j$，有限例和固定 $j$ 的分析都不能替代一致性。
