# 用约数恒等式的均方偏差识别分拆缺口

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-d)　·　[14　指定缺口与约数恒等式的稳定性](../INDEX.md#t14)

2026-12-16 · [数学资产库](../MATH-ASSETS.md) · [三角和与前缀](PRIME-SMOOTHING.md) · [主特征的留数](TWISTED-PRIME-WEIGHTS.md) · [临界线均方](CRITICAL-DEFECT-MEAN.md) · [弱二阶尾](DIVISOR-DEFECT-TAILS.md)

**出发点。** 真正的冯·曼戈尔特函数满足 $\sum_{d\mid n}\Lambda(d)=\log n$，见 [DLMF 27.5.5](https://dlmf.nist.gov/27.5#E5)。若只要求这条式子在整数上平均准确，能把[指定缺口模型](PRESCRIBED-GAPS.md)排除到什么程度？下文给出保留取整项的恒等渐近式。全文为纸面推导，待独立复核。

## 1. 判据和有限尺度的主项

设 $0\le u(n)\le2\Lambda(n)$，$e=u-\Lambda$。假设对某个 $0\le\alpha<1$ 有 $P_e(x)=\sum_{n\le x}e(n)=O(x^\alpha)$。令

$$
H(n)=\sum_{d\mid n}u(d)-\log n=\sum_{d\mid n}e(d),\quad
h=\sum_{d\ge1}e(d)/d,\quad
\mathcal E=\sum_p e(p)^2/p .
$$

$h$ 按自然顺序收敛。记 $e_{p,k}=e(p^k)$。沿整数 $X\to\infty$ 有

$$
\frac1X\sum_{n\le X} H(n)=h+o(1),\qquad
\boxed{\displaystyle
\frac1X\sum_{n\le X}(H(n)-h)^2
=\sum_{p\le X}e(p)^2\frac{\lfloor X/p\rfloor}{X}+C_e+o(1).}
\tag{1}
$$

常数由绝对收敛的和给出，

$$
C_e=-\sum_p\frac{e(p)^2}{p^2}+
\sum_p\sum_{\substack{k,l\ge1\\\max(k,l)\ge2}}
e_{p,k}e_{p,l}\big(p^{-\max(k,l)}-p^{-k-l}\big).
\tag{2}
$$

因 $1/(2p)\le\lfloor X/p\rfloor/X\le1/p$ 对 $p\le X$ 成立，$\sup_X X^{-1}\sum_{n\le X}H(n)^2<\infty$ 当且仅当 $\mathcal E<\infty$。若发散，左侧的逐尺度均方趋向无穷。若收敛，中心均方极限为 $\mathcal E+C_e$。发散时一般不能把 (1) 中取整误差视作 $o(1)$。

## 2. 先算乘积，再纠正同一素数的幂

记 $\mathbf1(n)=1$，星号表示狄利克雷卷积。若 $a$ 的前缀为 $O(x^\beta)$，$\beta<1$，且 $\sum_{n\le x}|a(n)|\ll x\log(2x)$，则

$$
\frac1X\sum_{n\le X}(a*\mathbf1)(n)=\sum_{d\ge1}a(d)/d+o(1).
\tag{3}
$$

对 $d\le\sqrt X$ 直接去整，误差为 $O(X^{-1/2}\log(2X))$。余下用另一个因子 $r\le\sqrt X$ 求和，绝对值至多为 $O(X^{-1}\sum_{r\le\sqrt X}(X/r)^\beta)=O(X^{(\beta-1)/2})$，无穷级数尾部用分部求和。先对 $a=e$ 用 (3)，得到第一式。

再取 $a=e*e$。由 $\sum_{n\le x}|e(n)|\ll x$，有 $\sum_{n\le x}|a(n)|\ll x\log(2x)$。双曲线分割给出

$$
\sum_{n\le x}a(n)=2\sum_{d\le\sqrt x} e(d)P_e(x/d)-P_e(\sqrt x)^2
\ll x^{(1+\alpha)/2}.
$$

故 (3) 也可用于 $a=e*e$。其主项为 $h^2$，因为在实数 $s>1$ 处绝对收敛时可以相乘，而两边的级数在 $s=1$ 右侧连续到端点，由各自前缀及分部求和保证。

展开 $H(n)^2$ 时，两个除数 $d,r$ 同时整除 $n$ 的条件是 $[d,r]\mid n$。而 $(e*e*\mathbf1)(n)$ 要求 $dr\mid n$。这两条只有 $d,r$ 都是同一个素数的正次幂时才可能产生非零差。均值之差恰为

$$
\sum_{p,k,l}e_{p,k}e_{p,l}
\frac{\lfloor X/p^{\max(k,l)}\rfloor-\lfloor X/p^{k+l}\rfloor}{X}.
$$

抽出 $k=l=1$ 的第一项。其余由常数倍的 $\sum_p(\log p)^2\sum_{m\ge2}m/p^m<\infty$ 控制，可以逐项取极限。代回 (3) 得 (1)、(2)。

## 3. 哪些分拆因此受到保护

记 $G_u(N)=\sum_{p+q=N}u(p)u(q)$，$G$ 取原权。若 $\mathcal E<\infty$，则

$$
\boxed{\displaystyle
\sum_{j\ge1}\ \max_{2^j\le N<2^{j+1},\ 2\mid N}
\frac{|G_u(N)-G(N)|^2}{N^2 F(N)}\ll \mathcal E,\qquad F(N)=N/\varphi(N).}
\tag{4}
$$

事实上，[同时删点篇式 (4)](GOLDBACH-OVERLAP-COST.md)取 $K=1$，在第 $j$ 段中最大值至多 $C2^{-j}\sum_{p\le2^{j+1}}e(p)^2$。交换非负求和次序，对每个 $p$ 的几何尾至多 $C'/p$。有限小段可放宽常数。

因此在全部满足 $G(N)\ge c NF(N)$ 的偶数上，$G_u(N)/G(N)\to1$，$c>0$ 固定。任意 $\eta>0$ 下出现相对变化至少 $\eta$ 的二倍区间至多 $O_c(\mathcal E/\eta^2)$ 个。此保护结论本身只需 $\mathcal E$ 有限，前缀假设用于从 (1) 推出它。若原来 $G(N)=0$，这里并未提供正下界。

## 4. 为什么补上主特征留数就能检测

另设 $u$ 是有欧拉乘积的狄利克雷级数 $Z$ 的负对数导数系数，$\Re s>1$ 绝对收敛，各局部因子常数项为 1，$Z$ 在 1 有非零留数的单极点。令 $\chi_{0,p}$ 为模素数 $p$ 的主特征。扭转去掉 $p$ 因子，故

$$
R_p=\frac{\operatorname{Res}_{s=1} Z(s,\chi_{0,p})}
{(1-1/p)\operatorname{Res}_{s=1} Z(s)}
=\exp\left(-\sum_{k\ge1}\frac{e_{p,k}}{k(\log p)p^k}\right).
$$

此处局部级数由 $|e_{p,k}|\le\log p$ 在 1 附近绝对收敛。由 $p(1-R_p)=e(p)/\log p+O(1/p)$，有

$$
\boxed{\displaystyle
\mathcal E<\infty\quad\Longleftrightarrow\quad
\sum_p p(\log p)^2 |R_p-1|^2<\infty.}
\tag{5}
$$

甚至两边在相同截点处的部分和之差趋向有限常数，逐项误差为 $O((\log p)^2/p^2)$。只看极点阶数会失去这一信息。

**精确排除。** 如果 $u(p)=0$，那么 $-\log R_p\le-1/p+\sum_{k\ge2}p^{-k}/k\le-1/(2p)$。由此 $R_p\ge e^{1/(2p)}$。若 $p|R_p-1|\to0$，所有充分大的素数都被保留。对[指定缺口篇](PRESCRIBED-GAPS.md)的奇素数局部指数模型，更精确地有 $R_p=(1-1/p)^{\delta(p)}$，每个留数直接恢复该素数的改动。这里需要一族随模数改变的留数，不是由零点对关联读出的结论。
