# 双边大筛的下界，在允许位置上同时避开禁止频率

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-s)　·　[双边大筛与稀疏算术](../contents/2027-01-01.md#area-5)

2027-01-01 · [定理和记号 (D23)–(D26)](SPARSE-ARITHMETIC-TWO-SIEVES.md) · [上界证明](SPARSE-ARITHMETIC-SIEVE-UPPER.md)

## 1　需要从分母集合知道什么

以下设 $|\mathcal M|\ge\eta M V$，$\eta>0$ 固定，$\mathcal M\subseteq\mathcal M_0$。先说明单点就给出

$$
\mathscr L_{01}(\mathcal M,S)
           \ge\sum_{m\in\mathcal M}\varphi(m)\gg_{\eta,r,k} M^2 V  \tag{D38}
$$

对每个非空 $S$ 成立。对 $p\le\sqrt M$，用 (D26) 数 $p\mid m$ 得至多 $O(MV/(p(1-\lambda_p/p)))$ 个分母，因为 $M/p\ge\sqrt M$。分母中的 $1-\lambda_p/p$ 一致离零。对 $p>\sqrt M$ 的整除项逐个 $m$ 平凡估计。因此 $\mathcal M$ 上 $\log(m/\varphi(m))\ll\sum_{p\mid m}1/p$ 的均值有界。至少一半的分母有 $\varphi(m)\gg_{\eta,r,k}M$。若 $D$ 或 $R$ 有界，$A$ 有界，按 (D26) 有 $|S|\ll NU$，(D38) 已足够。以下可设二者都充分大。

取充分小的绝对常数 $c>0$，充分大的常数 $B$ 只依赖 $r,k,\eta$ 和下文的 $\eta'$。令

$$
b_0=\prod_{\substack{B<p\le cY\\\lambda_p+\nu_p>0}}p,\qquad
       h_p=|\Omega_p\cup\{0\}|,\qquad
       Q_b=\prod_{p\mid b}(1-h_p/p),\quad
       V_b=\prod_{p\mid b}(1-\lambda_p/p),\quad
       U_b=\prod_{p\mid b}(1-\nu_p/p).
$$

用 $\sum_{p\le x}\log p\ll x$ 可使 $b_0\le\sqrt D$。下界对 $\mathcal M$ 的额外要求只有

$$
\#\{m\in\mathcal M:(m,b_0)=1\}\ \ge\
                   \eta' M V\, Q_{b_0}/V_{b_0}.                    \tag{D39}
$$

这里先给定 $\eta'>0$ 再取 $B$。若 $b_0=1$，空积取 1。

* 对全体允许分母，向 $p\mid b_0$ 的禁集再添 0，(D26) 即给出 (D39)，可取只依赖 $r,k$ 的 $\eta'$。这些素数都大于 $B>r+1$。
* 若活跃小素数处原来已禁 0，(D39) 直接随 $|\mathcal M|\ge\eta MV$ 成立。含有限个例外素数时也可增大 $B$，代价计入常数。
* 若某些小素数处允许 0，只对分母总数作下界时须另核对 (D39)。这里不以平均密度代替互素计数。

由 Bertrand 定理可补入一枚素数 $q$ 得

$$
b=b_0 q,\qquad 16D\le b\le32D<M .
$$

因 $q\ge16\sqrt D$，它与 $b_0$ 互素且大于 $B$。用 (D26) 数 $q\mid m$ 的分母至多 $O(MV/q)$，这里 $M/q\ge R/32$。而 $Q_{b_0}/V_{b_0}\ge Q_{b_0}\gg L^{-r-1}$。故 $\mathcal M'=\{m\in\mathcal M:(m,b)=1\}$ 满足

$$
|\mathcal M'|\gg M V Q_b/V_b,\qquad
 V_b^{-1}\asymp A,\qquad U/U_b\asymp\theta .                        \tag{D40}
$$

后两式中 $p\le B$ 只改变固定常数，$cY<p\le Y$ 的倒数和有界，多补的素数也只改变常数。

## 2　一组共同的空间位置和频率

对 $m\in\mathcal M'$ 取 $u_m\equiv-m^{-1}\bmod b$，$1\le u_m<b$，令 $j_m=(u_m m+1)/b$。于是 $1\le j_m<m$，$(j_m,m)=1$，且

$$
j_m/m=u_m/b+1/(bm).
$$

每个 $p\mid b$ 的空间位置集为 $E_p=\mathbb F_p\setminus\Xi_p$，大小 $d_p=p-\nu_p$。按 CRT 分解
$e(u_m n/b)=\prod_{p\mid b}e(u_{m,p}n/p)$，
其中 $u_{m,p}\equiv-(m(b/p))^{-1}\bmod p$。对应的允许频率集为

$$
F_p=\{-(x(b/p))^{-1}:x\in\mathbb F_p\setminus
                                            (\Omega_p\cup\{0\})\}.
$$

令 $E=\prod_{p\mid b}E_p,\ F=\prod_{p\mid b}F_p$，大小分别为 $bU_b$ 和 $bQ_b$。对非负函数 $f$，有

$$
\mathbb E_{m\in\mathcal M'}f((u_{m,p})_{p\mid b})
                      \le C\,\mathbb E_{u\in F} f(u).                \tag{D41}
$$

事实上每个 $u$ 至多对应一个模 $b$ 的分母类，由 (D26) 每类至多有 $O(MV/(b V_b))$ 个分母。用 (D40) 相除即得。常数 $C$ 可以只依赖 $r,k,\eta'$，与 $B$ 无关，这使下一节选择 $B$ 时没有循环。未用分母逐类等分布的下界。

## 3　一个关于有限 Fourier 矩阵的投影

先看一个素数 $p\mid b$。在 $\mathbb C^{E_p}$ 上取计数内积，写 $e_u(y)=e(uy/p)$。令 $P_p$ 为投到禁止频率 $u\notin F_p$ 的列所张空间的正交补的矩阵。写 $h=h_p,\ \nu=\nu_p$。取 $B$ 大到 $p>2(r+1)k$ 且 $p>r+k+1$。对每个 $y\in E_p$，令

$$
R_u(y)=\frac{(P_p e_u)(y)}{e_u(y)},\qquad
      \rho_y=\frac{p(P_p)_{yy}}{p-h}.
$$

有以下恒等式和界，

$$
\mathbb E_{u\in F_p} R_u(y)=\mathbb E_{u\in F_p}|R_u(y)|^2=\rho_y,
 \qquad
   0\le1-\rho_y\ll_{r,k}p^{-2},\qquad
                  (P_p)_{yy}\le 1-h/p .                            \tag{D42}
$$

设 $C$ 的列为所有禁止频率限制到 $E_p$ 的列，$T$ 为允许频率的列。全体频率正交给出
$TT^*=pI-CC^*$。又 $P_p C=0$，故
$P_p TT^*=P_p TT^*P_p=pP_p$。取对角元便得两个均值。特别 $1-\rho_y=\mathbb E|R_u(y)-1|^2$ 非负。另一方面 $C^*C$ 从 $pI_h$ 减去了 $\nu$ 个秩一矩阵，每个的范数为 $h$。因此

$$
C^*C\ge(p-\nu h)I_h,\qquad
      1-(P_p)_{yy}
          =\big(C(C^*C)^{-1}C^*\big)_{yy}\le h/(p-\nu h).
$$

这与 $h/p$ 只差 $O_{r,k}(p^{-2})$，得到 (D42)。禁止频率可以任意排列，未用它们是一个子群。

取 $P=\bigotimes_{p\mid b}P_p$，定义 $e_u$、$R_u$ 为相应的局部乘积。均匀取 $u\in F$ 时坐标独立，两个均值仍相等。对每个 $y\in E$，

$$
\max_y P_{yy}\le Q_b,\qquad
 \mathbb E_{u\in F}|R_u(y)-1|^2
        =1-\prod_{p\mid b}\rho_{y_p}\ll_{r,k}\sum_{p>B}p^{-2}.
$$

结合 (D41)，固定足够大的 $B$，可使 $\mathbb E_{m\in\mathcal M'}|R_{u_m}(y)-1|\le1/4$ 对每个允许位置成立。这里 $u_m$ 也表示上节 CRT 分解后的频率元组。

写 $I=(n_0,n_0+N]$ 中取整数。构造

$$
v_m(y)= e_{u_m}(y)
            \sum_{\substack{n\in S\\ n\equiv y\bmod b}}
                     e((n-n_0)/(bm)).
$$

所有小相位转动不超过 $1/16$ 圈。将 $v_m$ 与 $P e_{u_m}$ 作内积取实部后，平均模长至少为 $(\cos(\pi/8)-1/4)|S|\ge |S|/2$。投影自伴，$\|e_{u_m}\|^2=b U_b$，所以

$$
\mathbb E_{m\in\mathcal M'}\|P v_m\|^2
                                \ge |S|^2/(4b U_b).                 \tag{D43}
$$

这一估计不要求 $S$ 在允许类内均匀。

## 4　用同一组零一系数获得下界

**有限引理。** 任意复正交投影 $P$ 若 $\max_y P_{yy}\le Q$ 且 $Q>0$，则存在一个取值于 $\{0,1\}^E$ 的随机向量 $X$ 满足

$$
\mathbb E XX^{\mathsf T}\ \ge\ P/(4\pi Q)     \tag{D44}
$$

其中不等式指 Hermitian 半正定序。写 $\operatorname{Re}P=(P+\overline P)/2$ 为实 Gram 矩阵 $(w_y\cdot w_z)$。取实标准 Gauss 向量 $g$，给定 $g$ 后令每个 $X_y$ 为条件概率

$$
\tfrac12+\frac{\|w_y\|}{2\sqrt Q}
                           \operatorname{sign}(w_y\cdot g)
$$

的 Bernoulli 变量，零向量时取概率 $1/2$。由一维正态绝对矩和旋转对称性，
$\mathbb E(X_y g)=w_y/\sqrt{2\pi Q}$。将 $X$ 在各个 $g_j$ 的线性张成空间上作正交投影，剩余协方差矩阵非负，得
$\mathbb E XX^{\mathsf T}\ge\operatorname{Re}P/(2\pi Q)\ge P/(4\pi Q)$。后一式用 $\overline P$ 也半正定。这是标准高斯舍入的一种应用。

令 $Q=Q_b$，取 $c_n=X_{n\bmod b}$ 于 $n\in S$，其余为零。各频率 $j_m/m$ 的和在忽略公共相位后为 $X^{\mathsf T}v_m$。按 (D44)、(D43) 先求系数的期望再对 $m$ 求和，存在一组**共同的**零一系数，输出平方和至少为

$$
\frac{|\mathcal M'|\,|S|^2}{16\pi b U_b Q_b}.
$$

输入平方和至多 $|S|$。再用 (D40) 和 $b\asymp D$ 得

$$
\mathscr L_{01}(\mathcal M,S)
          \gg \frac{M V |S|}{b U_b V_b}
          \asymp M^2 V A\theta\,\frac{|S|}{NU}.
$$

合并 (D38) 即为 (D25)。取 $S=S_0$，(D26) 给出 $|S_0|\asymp NU$，完成 (D24)。
