# 两端参考波越过平方根的误差

整理　**Le Cao**　·　[首页](../../README.md) · [总索引](../README.md) · [衍射、频谱与临界距离](../contents/research-diffraction.md)

[索引](README.md) · [单边绝对一阶矩](CRITICAL-BAND.md) · [首轮式 (1)–(5)](ARITHMETIC-BISPECTRUM.md) · [联合筛法第 6 节](../research-quantum/CROSS-PAIR-BILINEAR.md)

2026-12-16。B 类纸面推导。$N$ 是指定偶数，区间为 $1\le n<N$，$\langle U,V\rangle_N=\sum_n U(n)V(N-n)$，$L=\log N$。所有系数可随 $N$ 变化。这里估计的是反射双线性型，并非同位置的正定内积。

## 1. 两张任意有界分母表

令 $1/2\le\kappa<20/39$ 固定，$Q\le N^\kappa$。沿用 $R_q=\mu(q)c_q/\varphi(q)$、$G_\lambda=\sum_{q\le Q}\lambda_q R_q$ 和 $s_q(N)=\mu(q)^2c_q(N)/\varphi(q)^2$。对 $|\lambda_q|,|\xi_q|\le1$，任意 $\varepsilon>0$，

$$
\boxed{\langle G_\lambda,G_\xi\rangle_N
 =N\sum_{q\le Q}\lambda_q\xi_q s_q(N)
 +O_{\kappa,\varepsilon}(N^{1-\Delta+\varepsilon}),
 \qquad \Delta=\frac23\left(1-\frac{39\kappa}{20}\right).} \tag{1}
$$

在 $Q=\lfloor\sqrt N\rfloor$ 时 $\Delta=1/60$。第一轮逐对取整的误差是 $O(Q^2 L^4)$，在这个位置已不够。这里在取整项上做色散估计。任意有界权的自由只在**两边都是参考波**时得到。

### 1.1 一条可直接形式化的整数计数

把参考波展开成 $\sum_{d\mid n,d\le Q} a_d$。由首轮约数公式 $|a_d|\ll L^2$，另一侧记 $b_e$。需数 $dr+es=N$ 的正整数解。若 $g=(d,e)\nmid N$，无解。否则置 $d=gm,e=gn,X=N/g$，$(m,n)=1$。令 $a\in[1,n], b\in[1,m]$ 分别为 $X\bar m\bmod n,X\bar n\bmod m$ 的正代表，模 1 时取 1。则

$$
\boxed{\#\{r,s>0:mr+ns=X\}
 =\frac X{mn}+\left(\frac12-\frac an\right)+\left(\frac12-\frac bm\right).} \tag{2}
$$

事实上 $r=a+in,\ s=b+jm$，$i,j\ge0$，故 $i+j=X/(mn)-a/n-b/m$ 为大于 $-2$ 的整数。即便为 $-1$，右边也恰是 0。把正代表改成零代表会算入端点。

主项 $X/(mn)=N/[d,e]$ 相加即得 (1) 的主项，因为一个完整共同周期中两侧的既约频率必须相等。下面只估计第一个锯齿项，第二个交换变量即可。

### 1.2 用逆元相位消去取整偏差

定义周期函数 $\psi(x)=1/2-\{x\}$，在整数上改为 $-1/2$。将 $g\mid N$ 固定，在 $m\asymp M,n\asymp V$ 的倍长块上要估计

$$
\sum_{(m,n)=1} A_m B_n\,\psi(X\bar m/n).
$$

系数先除以统一上界，拆成非负且至多 1 的实列的常数项组合。$M,V\ll Q/g$，最小变量为 1 的行或列可直接付 $O(Q/g)$。

对 $H\ge1$，取两个独立均匀 $[0,1/(2H)]$ 变量之和 $u$。因 $\psi$ 斜率为 $-1$ 且只有向上的跳跃，

$$
\mathbb E\psi(x-u)-1/H\le\psi(x)\le\mathbb E\psi(x+u)+1/H.
$$

整数处同样成立。两侧平滑函数去掉常数后的 Fourier 系数绝对值均为 $O(|h|^{-1}\min(1,H^2/h^2))$，直接对均匀分布的特征函数平方即可。故只付 $O(MV/H)$ 的常数误差，另估各非零谐波。

使用 [Bettin–Chandee 定理 1，式 (1.2)](https://arxiv.org/pdf/1502.00769#page=2) 的单项特例，第三变量仅为 1，外部整数乘数为 $hX\ne0$。原文允许任意两列系数，二范数的乘积至多 $O(\sqrt{MV})$。令 $T=Q/g$，得到

$$
\begin{aligned}
 \left|\sum_{(m,n)=1}A_m B_n e(hX\bar m/n)\right|
 &\ll_\varepsilon N^\varepsilon
 (\sqrt{MV}+\sqrt{|h|X})
 \left((MV)^{7/20}(M+V)^{1/4}+(MV)^{3/8}(M+V)^{1/8}\right)\\
 &\ll_\varepsilon N^\varepsilon
 (T^{39/20}+\sqrt{|h|X}\,T^{19/20}).
 \end{aligned}
$$

上式用 $e(x)=\exp(2\pi ix)$，横线表示模逆元。关键是保留 $|h|X/(MV)$，因为目标 $N$ 正在增长。按 Fourier 系数相加，两项分别多付 $O(\log(2H))$ 和 $O(\sqrt H)$。恢复系数、分块和 $g$ 后，利用 $\tau(N)\ll_\varepsilon N^\varepsilon$，全部误差为

$$
\ll_\varepsilon N^\varepsilon
 \left(Q^2/H+Q^{39/20}+\sqrt{HN}\,Q^{19/20}+Q\right).
$$

取 $H=N^{2\kappa-1+\Delta}$，三项幂次依次至多 $1-\Delta,1-3\Delta/2,1-\Delta$。这就证明了 (1)。这一路线没有交换对 $N$ 的平均与上确界。

## 2. 两种独立误差的合并

固定 $0\le\beta<\delta_0=3/2-\sqrt2$，$0<c<\delta_0-\beta$，令

$$
Q_0=\left\lfloor\sqrt N/L^B\right\rfloor,\quad
 Q_0\le Q\le\sqrt N\exp(L^\beta).
$$

这里 $B$ 是第一轮 BV 证明中足够大的固定常数。套用[临界带式 (8)](CRITICAL-BAND.md)和本篇 (1)，后者可固定取任意 $1/2<\kappa<20/39$。再用首轮式 (3) 的绝对尾界，

$$
\begin{aligned}
 \langle f,G_Q\rangle_N&=N\mathfrak S(N)+O(N/L^c),\\
 \langle G_Q,G_Q\rangle_N&=N\mathfrak S(N)+O(N^{1-\delta'}),\\
 \langle E_Q,E_Q\rangle_N&=(f*f)(N)-N\mathfrak S(N)+O(N/L^c),
 \end{aligned}\tag{3}
$$

其中 $\delta'>0$ 取决于 $\kappa$。尤其在 $Q=\sqrt N$ 成立。若 $H_Y$ 为临界带权或 $N^\epsilon\le Y,\ 2Y\le N^\kappa$ 的同类权，(1) 也给出 $\langle G_Q,H_Y\rangle_N,\langle H_Y,H_Y\rangle_N\ll N^{1-\delta''}$，因为对角主项的分母已在大幂次区。对 $\langle E_Q,H_Y\rangle_N$ 再加临界带式 (1) 即有对数节省。前提是两张参考表的最大分母都不超 $N^\kappa$。

## 3. 单侧估计仍卡在哪里

[联合筛法第 6 节](../research-quantum/CROSS-PAIR-BILINEAR.md)先把无序计数按 $w(t)=\log t\log(N-t)$ 换权，扣中点一次。其 $d\mathcal D_1$ 是按 $mn$ 位置记录的有符号测度。$2\int w\,d\mathcal V_1=(N-4)\mathfrak S(N)$，端点差和中点权均可吸收。取首轮任意固定正幂截断小于 $1/2$ 作基准，代入 (3) 得

$$
\langle E_Q,E_Q\rangle_N+
 2\int_{[N/2,N-2]} w\,d\mathcal D_1=O(N/L^c).
$$

这里仍要求该文的 $\sigma,\tau>0,\ \sigma+\tau<1/2$。从固定小幂次到新截断只保留本篇的对数节省，不能写成任意次。此等式只对齐共同偏差。加减两条公式得不到 $\langle E_Q,E_Q\rangle_N$ 的下界。

即使把任意**固定数目**的大分母带加入参考表，系数有界，且最大分母在 (1) 范围内，每个带与真实素数、旧参考、其他带的反射投影都已独立控制。由二次展开，这样的增补只能把剩余反射项改变 $o(N)$。这限制了依靠有限个临界带调节未知余项符号的方案。大幅带权或整段幂次长度的累积没有这个推论。

[乘法相位篇](MIXED-PHASE.md)另外给出直接抽取特定因子类别并独立界掉一部分正贡献的办法。逐点比例下界仍未得到。
