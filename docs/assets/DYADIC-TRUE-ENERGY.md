# 每个偶数的真实倍长窗，平方积分如何省下对数幂

**Le Cao**　·　[07　逐偶数反射和的真实窗口](../INDEX.md#t07)　·　[问题索引](../MATH-ASSETS.md)　·　[首页](../../README.md)

2026-12-17 · [实频上界](MOBIUS-PHASE-ENVELOPE.md) · [符号信息](DYADIC-SIGN-DECAY.md)

## 1. 逐偶数估计

令 $M$ 为充分大的偶数，$L=\log M$，$\mathfrak S=\mathfrak S(M)$，$D=\lfloor M^{1/3}\rfloor$，$R=\lfloor(M-1)/(D+1)\rfloor$。固定有限素数集 $S$，$s(r)$ 剥去 $r$ 内所有 $S$ 素数的幂，保留 $s(r)=1$。对 $h=0,1$ 记

$$
 T_s^{(h)}=\sum_{\substack{rd<M,\ d>D\\s(r)=s}}
       \mu(d)(\log r)^h\Lambda(M-rd),\quad
 U_j^{(h)}=\sum_{s\le j<2s}T_s^{(h)},\qquad
 \alpha_j=\log_2(1+1/j).
$$

$h=0$ 时权恒为 1，包括 $r=1$。$h=1$ 且 $S=\{3,5,7,11\}$ 时就是[跨尺度猜想 C0002](https://www.goldbach.tech/?lang=zh&lemma=L-goldbach-mobius-reflection-dyadic-deficit)的窗口。设

$$
 \nu=4/\pi,\qquad \sigma=\tfrac32-\nu>0.
$$

**纸面推论。** 不平均 $M$，对每个充分大的偶数都有

$$
 \boxed{\displaystyle
 \sum_{1\le j<2R}\alpha_j |U_j^{(h)}|^2
 \ll_S(\mathfrak S M)^2 L^{2\nu+2h-2}.} \tag{1}
$$

因此

$$
 \boxed{\displaystyle
 \mathcal D_2=\sum_j\alpha_j(-U_j^{(1)})_+
 \le\sum_j\alpha_j|U_j^{(1)}|
 \ll_S\mathfrak S M L^{1/2+4/\pi}
 =\mathfrak S M\,O_S(L^{2-\sigma}).} \tag{2}
$$

指数 $1/2+4/\pi$ 约为 $1.77324$。因 $\mathfrak S\ll1+\log L$，(2) 是 $o(ML^2)$。同一式对全体固定 $S$ 分别成立，包括空集。原题还要求上界低于 $(1-\delta)\mathfrak S M$，(2) 距这个目标仍有增长因子。它也没有控制逐个 $s$ 取绝对值的强猜想。

## 2. 保持题面中的不光滑窗口

在实轴上写

$$
 g_h(u)=\sum_s T_s^{(h)}
      \mathbf1_{[\log_2s,\log_2s+1)}(u).
$$

令 $u=\log_2(2x)$，原条件 $x<s\le2x$ 等价于 $\log_2s\le u<\log_2s+1$。故 $g_h$ 在 $[\log_2j,\log_2(j+1))$ 上恰为 $U_j^{(h)}$，因此左边 (1) 等于 $\int_{\mathbb R}|g_h|^2$。令

$$
 Z_h(t)=\frac{L^{1-h}}{\mathfrak S M}
      \sum_s T_s^{(h)}e^{it\log s/L}.
$$

在[实频上界式 (1)](MOBIUS-PHASE-ENVELOPE.md)取 $I=[1,M)$，$S_I=\mathfrak S(M)\cdot(M-1)$。$h=0$ 取该篇 $\mathcal B_S(0,it;D)$，$h=1$ 取 $Z_S(it)$，再乘 $(M-1)/M$。从而

$$
 |Z_h(t)|\ll_S (1+\min(|t|,L))^\nu(1+|t|/L)^{1/8}.
$$

用角频率 $\xi$ 及变换 $\widehat g(\xi)=\int g(u)e^{i\xi u}\,du$，则 $t=\xi L/\log 2$。普朗歇雷尔恒等式给

$$
 \int_{\mathbb R}|g_h|^2\,du
 =\frac{\log 2}{2\pi L}(\mathfrak S M L^{h-1})^2
 \int_{\mathbb R}|Z_h(t)|^2
   \left|\frac{\sin(t\log 2/(2L))}{t\log 2/(2L)}\right|^2 dt . \tag{3}
$$

在 $|t|\le L$，最后的积分至多 $O_S(L^{2\nu+1})$。在 $|t|>L$，同一积分至多

$$
 O_S\left(L^{2\nu+1}\int_1^\infty v^{1/4-2}\,dv\right)=O_S(L^{2\nu+1}).
$$

这里需要高频增长的附加指数严格小于 $1/2$。若只用全轴上 $(1+|t|)^\nu$ 的上界，第二段积分就无法如此处理。代回得 (1)，再用 $\sum_j\alpha_j=\log_2(2R)\ll L$ 和柯西不等式得 (2)。

## 3. 还可以查哪些窗

改用任意实长 $b>0$，把每个原子均匀铺在长度 $b$ 的对数窗，令

$$
 g_{h,b}(u)=\frac1b\sum_s T_s^{(h)}
 \mathbf1_{[\log_2s,\log_2s+b)}(u).
$$

总积分与原来相同。对 $1\le b\le L$，(3) 中正弦自变量乘 $b$，按 $[0,L/b]$、$[L/b,L]$、$[L,\infty)$ 分段。因为 $2\nu-2>-1$，得到

$$
 \|g_{h,b}\|_2\ll_S \mathfrak S M L^{h-1+\nu}/b,\qquad
 \|g_{h,b}\|_1\ll_S \mathfrak S M L^{h-1/2+\nu}/b . \tag{4}
$$

若把窗换成两次均匀平移，即卷积两个归一化的长度 $b$ 方窗，频率因子在取模平方后是四次幂。因 $2\nu-4<-1$，中段由下端主导，低段与中段均为 $O((L/b)^{2\nu+1})$，高段为 $O(L^{2\nu+1}/b^4)$。所以此时

$$
 \left\|g_{h,b}*\frac{\mathbf1_{[0,b)}}b\right\|_1
 \ll_S \mathfrak S M L^{h-1/2+\nu}b^{-\nu-1/2}. \tag{5}
$$

例如 $h=1,b=L$ 时，(5) 已在 $\mathfrak S M$ 量级。常数没有压到 1 以下，且平滑会减少负部，不能用 (5) 倒推原窗口。

## 4. 如何判断还差什么

设 $A(t)=|Z_1(t)|^2$，写 $w(t)=\min(1,(L/|t|)^2)$，$w(0)=1$。如果能独立证明 $\int_{\mathbb R} A(t)w(t)\,dt=o(1)$，由 (3) 和柯西得 $\mathcal D_2=o(\mathfrak S M)$。这会同时迫使 $|Z_1(0)|=o(1)$，因为 $|\int g_1|\le\|g_1\|_1$，因而远强于仅求存在性。这里得到的积分界为 $O_S(L^{2\nu+1})$。若只需固定正余量，应保留 $\mathcal D_2=(\|g_1\|_1-\int g_1)/2$ 的符号信息，见[倍长窗有限式](DYADIC-SIGN-WINDOWS.md)。

所有推导沿用项目中的小模数输入和[乘性筛](REFLECTED-FACTOR-SIEVE.md)，待独立复核。这里的高频仍是组号对数的傅里叶频率。
