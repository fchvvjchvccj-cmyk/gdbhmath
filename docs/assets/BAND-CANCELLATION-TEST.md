# 每一段都小，各段绝对值相加仍会多一个对数

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-b)　·　[20　抽样、频谱与有符号能量](../INDEX.md#t20)

2026-12-15 · [数学资产库](../MATH-ASSETS.md) · [余弦和与局部平均](TRIANGLE-MEANS.md) · [成对零和块](PAIRED-SCALE-BLOCKS.md) · [反射窗](REFLECTED-WINDOWS.md)

**要检验的推理。** [交替余弦篇第 5 节](TRIANGLE-SPECTRUM.md)提出一个充分条件，在每个倍频段的每个子区间内都省下一个对数。这里证明，对一般替代权，原三角和上界即使配上前缀均方、固定模数分布和逐窗方差界，也无法反推这个充分条件。损失可以同时出现在与 $\log N$ 同阶的多个频段上。

全文为纸面证明，未作 Lean 核验。第 2、3 节中的恒等式和比较引理可单独使用。反例的非零对数权都在奇合数上，未对真实素数作反面判断。

## 1. 一份序列上的三种不同估计

取[成对零和块](PAIRED-SCALE-BLOCKS.md)第 6 节的交替选择。记所得奇合数集为 $\mathcal A$，$v_n=(\log n)\mathbf1_{\mathcal A}(n)-1$。写 $P(t)=\sum_{n=1}^t v_n$，非正整数上 $v$ 和 $P$ 均为零。对 $N\ge2$ 记

$$
\begin{aligned}
T(N)&=\sum_{a,b\ge1,\ a+b\le N}v_a v_b,\qquad
A_H(t)=P(t)-P(t-H),\\
R_H(N)&=\frac1H\sum_{t\in\mathbb Z}A_H(t)A_H(N-t),\\
m&=N-1,\quad q=2m+1,\qquad \theta_j=(2j-1)\pi/q,\\
F_j&=\sum_{a=1}^m v_a\cos((a-\tfrac12)\theta_j),\qquad
s_j=(-1)^{j-1}\frac{2|F_j|^2}{q\sin(\theta_j/2)} .
\end{aligned}
$$

对每个二次幂 $K\le m$，记 $I_K=[K,2K)\cap[1,m]\cap\mathbb Z$，定义

$$
D_K(N)=\max_{[a,b]\subseteq I_K}
\left|\sum_{j=a}^b s_j\right|,
\qquad B_K(N)=\sum_{j\in I_K}|s_j| .
$$

这里及下文区间取连续整数。该序列对每个 $N$ 满足

$$
|T(N)|\ll N\log^2(2N),\qquad
\max_{1\le a\le b\le m}\left|\sum_{j=a}^b s_j\right|
\ll N\log^2(2N).
\tag{1}
$$

但在每个充分大的二次幂 $N$ 同时有

$$
\boxed{\displaystyle
\sum_{H=2^r<N}|R_H(N)|\asymp N\log^3N,\qquad
\sum_{K=2^k\le m}D_K(N)\asymp N\log^3N .}
\tag{2}
$$

更具体地，至少 $\gg\log N$ 个互不相交的 $I_K$ 完全落在
$\exp((\log m)^{2/3})<j<m/\log m$ 中，且每一个均满足

$$
\boxed{\displaystyle
\max_{[a,b]\subseteq I_K}
\left|\sum_{j=a}^b(-1)^{j-1}|F_j|^2\right|
\gg m K\log^2 m .}
\tag{3}
$$

(1) 的第一式已由构造给出。该构造还保证 $P(t)\ll t^{1/8}$ 和
$\sum_{t=1}^X|A_H(t)|^2\ll HX\log^2(2X/H)$ 对 $1\le H\le X$ 一致成立。于是[局部平均篇式 (6)、(8)](TRIANGLE-MEANS.md)给出 $B_K(N)\ll m\log^2(2K)$ 以及 (1) 的第二式。以下证明其余各式。

## 2. 反射窗恰好是两个后向平均的差

对任意正整数上的实列，记 $T(t)=0$ 当 $t\le0$，并令

$$
U_H(N)=\frac1H\sum_{t=0}^{H-1}T(N-t).
$$

直接展开 $T(n)-T(n-1)=\sum_{a+b=n}v_a v_b$ 后，先对一个窗下标求和，得到

$$
\boxed{\displaystyle
R_H(N)=\frac1H\sum_{t=0}^{H-1}\big(T(N-t)-T(N-H-t)\big)
=2(U_H(N)-U_{2H}(N)).}
\tag{4}
$$

因此若 $\max_{n\le N}|T(n)|\le M$，每一串连续二次幂窗的有符号和绝对值至多为 $4M$。把各项先取绝对值，得到的则是后向平均随尺度改变的总变差的两倍。

对本篇的 $N=2^J$，取 $L=2^{10}$，$h$ 遍历 $N^{1/16}\le h\le N^{1/8}$ 中的 $2^{20k}$。[成对零和块式 (4)](PAIRED-SCALE-BLOCKS.md)保证

$$
|U_{h/L}(N)-U_{Lh}(N)|\ge\frac{15}{16}\,\frac{NJ^2}{2}.
$$

对每个 $h$，在 $h/L\le H<Lh$ 的二次幂上用 (4) 作望远镜求和。这些半开区间互不相交，区间数为 $\asymp J$。故 $\sum_H |R_H|\gg NJ^3$。反向由 (1)、(4) 逐项可得。事实上每个半开区间只有 20 项，所以至少 $\gg\log N$ 个中间窗长分别满足 $|R_H|\gg N\log^2N$。

## 3. 比较平滑频率差分和连续子区间

下面给出一个独立的有限和引理。对任意实数或复数 $s_j$，沿用第 1 节的角度和 $D_K$ 定义。令

$$
\Phi_H(\theta)=\left(\frac{\sin(H\theta/2)}
{H\sin(\theta/2)}\right)^2,\qquad
S_H=\sum_{j=1}^m s_j\Phi_H(\theta_j).
$$

则有绝对常数的上界

$$
\boxed{\displaystyle
\sum_{H=2^r,\ 2H\le N}|S_H-S_{2H}|
\ll \sum_{K=2^k\le m} D_K .}
\tag{5}
$$

**证明。** 倍角公式给出差分权

$$
W_H(\theta)=\Phi_H(\theta)-\Phi_{2H}(\theta)
=\frac{\sin^4(H\theta/2)}{H^2\sin^2(\theta/2)} .
$$

在 $I_K$ 所跨的角度区间上，$\theta\asymp K/m$ 且 $0<\theta<\pi$。记 $x=HK/m$。端点的权值绝对值与整段总变差之和至多为常数乘

$$
\begin{cases}
x^2,&x\le1,\\
1/x,&x>1.
\end{cases}
\tag{6}
$$

确实，当 $x\le1$ 时用 $|\sin(H\theta/2)|\le H\theta/2$ 和 $\sin(\theta/2)\gg\theta$，得 $W_H\ll H^2\theta^2$、$|W'_H|\ll H^2\theta$。当 $x>1$ 时用分子至多为 1，得
$W_H\ll(H\theta)^{-2}$，$|W'_H|\ll(H\theta^2)^{-1}+(H^2\theta^3)^{-1}$。把导数上界乘以区间长度 $O(K/m)$ 即得 (6)。

在每个 $I_K$ 上分部求和，利用从该段左端开始的每个部分和均不超过 $D_K$。本段对 $|S_H-S_{2H}|$ 的贡献至多为 $D_K$ 乘以 (6) 及绝对常数。固定 $K$ 时，$x$ 随 $H$ 加倍，两侧几何级数之和一致有界。交换求和得到 (5)。

## 4. 把平均值的变化重新送回频率

取第 1 节的 $s_j$。由[局部平均篇式 (5)](TRIANGLE-MEANS.md)及 $P(t)\ll t^{1/8}$，

$$
S_H=M_H(N)+O(N),\qquad
M_H(N)=\frac1{H^2}\sum_{|t|<H}(H-|t|)T(N+t)
\quad(1\le H\le N).
$$

由[成对零和块式 (4)](PAIRED-SCALE-BLOCKS.md)，与后向平均相同，对第 2 节所取的每个 $h$ 都有
$|M_{h/L}(N)-M_{Lh}(N)|\gg NJ^2$。两次 $O(N)$ 的端点修正不影响下界。于是在互不相交的那些半开区间内，分别对 $S_H-S_{2H}$ 望远镜求和，得到

$$
NJ^3\ll\sum_{H=2^r,\ 2H\le N}|S_H-S_{2H}|
\ll\sum_KD_K\le\sum_K B_K\ll NJ^3 .
$$

这证明 (2) 的第二式。同时证明内部窗总能量达到 $\asymp N\log^3N$，因为 $\sum_K B_K$ 与 $I_{N-1}$ 同阶，见[交替余弦篇式 (1)](TRIANGLE-SPECTRUM.md)。

**多少个频段必须大。** 每个 $D_K\le B_K\ll NJ^2$，总共至多 $J+1$ 段。由下界，取足够小的固定 $c>0$，必有 $\gg J$ 个 $D_K\ge c NJ^2$。与低频端或高频端相交的段合计只有 $O(J^{2/3}+\log J)=o(J)$ 个，所以去掉它们后仍有 $\gg J$ 段。

在每个剩余的段中取达到 $D_K$ 的区间。因 $2/(q\sin(\theta_j/2))$ 单调递减且在段内 $\ll1/K$，再分部求和一次得

$$
D_K\ll\frac1K\max_{[a,b]\subseteq I_K}
\left|\sum_{j=a}^b(-1)^{j-1}|F_j|^2\right|.
$$

这就证明了 (3)。

## 5. 对后续论证的约束

- **可以等价替换的目标。** 在前缀均方和逐窗方差假设下，对全部终点证明 $T(N)\ll N\log^2N$，足以对每个连续频率区间给出同阶估计。反射窗的一串连续尺度也有相同结论。
- **需要额外信息的目标。** 若想分别证明每个中间倍频段上的未加权交替和至多 $O(mK\log(2K))$，(3) 在许多段上都超过这一界。若想证明 $\sum_H|R_H|\ll N\log^2N$，(2) 也直接排除了对本类模型通用的证明。
- **还留有哪种可能。** 可以保留不同尺度之间的符号抵消，也可以使用此模型不具备的素数算术信息。构造在随规模增长的某些模数上高度集中，见[取整篇第 2.3 节](ODD-LOG-WEIGHTS.md)。这里既没有排除对真实素数逐段省对数的可能，也没有证明真实素数所需的跨尺度抵消。
