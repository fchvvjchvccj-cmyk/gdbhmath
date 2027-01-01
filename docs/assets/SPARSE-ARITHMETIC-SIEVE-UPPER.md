# 双边大筛的上界，保留小素数处的分子

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-s)　·　[双边大筛与稀疏算术](../contents/2027-01-01.md#area-5)

2027-01-01 · [定理和记号 (D23)–(D26)](SPARSE-ARITHMETIC-TWO-SIEVES.md) · [匹配下界](SPARSE-ARITHMETIC-SIEVE-LOWER.md)

沿用定理页的 $M,N,I,D,R,Y,L,Z,\sigma,\gamma,r,k,K$ 和两张表。以下常数只依赖 $r,k$。目标为 $\mathscr L(\mathcal M,S)\ll M^2 V(1+A\theta)$。

$D$ 有界时，对一个分母先用正交性再对同类系数用柯西不等式，得到 $(N+m)\sum|c_n|^2$，按 (D26) 累加即足够。$Z\le Y$ 时 $VA=1,\theta=1$，既约分数间距至少 $1/(4M^2)$，普通加法大筛即可。下设 $D$ 充分大，$Z>Y$。写

$$
W=Y^{2/\sigma}\le R^{1/50}.
$$

可以直接丢掉系数表在 $p\le Y$ 的限制，因为上界随允许集扩大而不降。分母表始终保留。对整数 $b$ 写

$$
V_b=\prod_{p\mid b}(1-\lambda_p/p),\qquad
       A_b=\prod_{p\mid b,\ p\le Y}(1-\lambda_p/p)^{-1}.
$$

当 $b\le D^2$ 或 $b\le2DW$，有 $V_b^{-1}\ll A_b$。事实上 $p\mid b,\ p>Y$ 时 $1/p\le (\log p)/(Y\log Y)$，求和即得。

## 1　频率计数，保留分子而不先取最大值

对每个样本 $\alpha=j/m$ 选既约 $u/b$，$1\le b\le B=\lfloor\sqrt N\rfloor$，使 $\beta=\alpha-u/b$ 满足 $|\beta|\le1/(bB)$。取半径 $1/N$ 内任意样本 $j'/m'$，允许把分子平移整倍分母。令

$$
t=bj'-um',\quad J_0=2b/D+2bM|\beta|,\quad
         X=\min(M,4/(D|\beta|)).
$$

$\beta=0$ 时取 $X=M$。因 $b<M$ 且分数既约，$0<|t|\le J_0$。固定 $t$ 时，$m'$ 限于模 $b$ 的一个类，且 $|t-bm'\beta|\le2b/D$，所在区间长度至多 $X$。有 $X/b\gg\sqrt R,\ J_0 X/b\ll M/D$，见[单边证明 (D5)](SPARSE-ARITHMETIC-SIEVED-MODULI.md)。由 (D26)，每个 $t$ 至多给出 $O(XV/(bV_b))$ 个分数，并且

$$
t\bmod p\notin -u\Omega_p\qquad (p\mid b).              \tag{D27}
$$

这里 $Z\le(X/b)^\sigma$，区间较短时可扩到长 $X$。

以下两类点各自的整个邻域均至多有 $O(MV/D)$ 个样本。

* 若 $b>D^2$，则 $J_0\ge2\sqrt b$。用 (D26) 在 $t$ 上筛到 $\min(Z,J_0^\sigma)$，可用的 $t$ 数为 $O(J_0 V_b)$。由于 $\log b\le 2\log J_0$，遗漏的 $p\mid b,\ p>J_0^\sigma$ 倒数和有界。
* 若 $b\le D^2$ 但 $J_0>W$，同样用 (D26)，此时 $J_0^\sigma>Y^2$。仍得到 $O(J_0 V_b)$ 个 $t$。

把圆周等分成 $N$ 格，含上述点的格子内所有样本均在该点的邻域。每格每次取一个上述点，按循环相邻格不同色作至多三色划分。每色间距至少 $1/N$，普通加法大筛给出的总贡献为 $O(M^2 V)\sum |c_n|^2$。

对剩余点写 $\beta=(h+\xi)/N$，其中 $h$ 为整数、$|\xi|\le1/2$。置

$$
J_{bh}=b(1+|h|)/D,\qquad
       C_{bhu}=\frac{A_b}{J_{bh}}
       \sum_{\substack{0<|t|\le 2J_{bh}\\
           t\bmod p\notin-u\Omega_p\ (p\mid b,\ p\le Y)}}1.        \tag{D28}
$$

若 $J_{bh}\notin[1/2,W]$ 则权重置零。实际分数满足 $1\le|bj-um|\le2J_{bh}$ 且 $J_{bh}\le J_0$。固定 $b,h,u,t$，由 $|t-bhm/N|\le b/D$ 可取区间长 $O(M/(1+|h|))$，它与 $b$ 之比至少为常数乘 $R/W$，可用 (D26)。于是同一 $b,h,u$ 处的样本数至多为

$$
O((MV/D) C_{bhu}).
$$

$u$ 在模 $b$ 意义下计数，同一中心跨越圆周端点时只需平移原分数。只在 (D28) 中舍弃了 $p>Y$ 的禁类，并使用了 $V_b^{-1}\ll A_b$。

写 $I=(n_0,n_0+N]$ 中只取整数。对 $F(x)=\sum_{n\in I}c_ne(nx)$ 的微小平移先提出相位 $e(n_0\xi/N)$。按 $((n-n_0)/N)^j$ 展开，并用柯西不等式，如[单禁类证明第 3 节](SPARSE-ARITHMETIC-ROUGH-SIEVE.md)，得到

$$
|F(x+\xi/N)|^2\le e^\pi\sum_{j\ge0}\frac{\pi^j}{j!}
       \left|\sum_{n\in I} c_n ((n-n_0)/N)^j e(nx)\right|^2 .
$$

每次替换不增加输入平方和。因此只须证

$$
\sum_{b,h}\sum_{u\bmod b}^{*} C_{bhu}
                |F(u/b+h/N)|^2
       \ll N(1+A\theta)\sum_{n\in I}|c_n|^2.                        \tag{D29}
$$

这里包括 $b=1$ 的常数频率。系数限于对 $Y<p\le Z$ 避开 $\Xi_p$ 的位置。

## 2　从局部正交分拆到随机整数

记 $\mathcal P=\{Y<p\le Z:\nu_p>0\}$，$q_p=\nu_p/p$，$g(p)=q_p/(1-q_p)$。对其平方自由积以乘法延拓 $g$，包括 $g(1)=1$。取任意复向量 $\lambda_{bhu}$，它与分母禁类数 $\lambda_p$ 是不同变量。记

$$
\begin{aligned}
 f_{bh}(n)&=\sum_{u\bmod b}^{*}
                 \sqrt{C_{bhu}}\,\lambda_{bhu}e(un/b),\\
 R_b(n)&=\prod_{p\mid b,\ p\in\mathcal P}
                 {\bf1}_{n\bmod p\notin\Xi_p},&
 G_h(n)&=\sum_b R_b(n) f_{bh}(n).
 \end{aligned}
$$

对偶形式在允许位置上不受 $R_b$ 影响。取定理页第 2 节只对 $\mathcal P$ 的非负上筛 $U^+$。用非负且在 $[0,1]$ 上至少为 1 的平方 sinc 函数 $\Phi$，Fourier 变换支撑在 $[-1/2,1/2]$，例如取足够大的常数乘 $(\sin(\pi(x-1/2)/2)/(\pi(x-1/2)/2))^2$。展开后有

$$
\sum_{n\in\mathbb Z}\Phi((n-n_0)/N) U^+(n)
           \left|\sum_h e(hn/N)G_h(n)\right|^2
     =N\widehat\Phi(0)\sum_h \mathbb E\, U^+|G_h|^2 .              \tag{D30}
$$

$\mathbb E$ 对所有周期部分的公共周期取均匀平均。为核对精确等号，先逐个展开 $U^+$，每个模数 $d\le Z^{200K^2+6}\le R^{1/100}$。两个频率中周期部分分母至多 $dbb'$，因为各 $R_b$ 的周期已经整除 $b$。由 $b(1+|h|),b'(1+|h'|)\le DW$，

$$
dbb'(1+|h|+|h'|)/N\ll dW^2/R=o(1).
$$

非零周期频率即使平移 $(h-h')/N$ 仍在变换支撑外，零频率要求 $h=h'$。按 Poisson 求和得到 (D30)。平方 sinc 情形也可将连续三角形变换周期化并逐项比较 Fourier 系数。这里从未以全部筛素数的乘积作频率分离下界。

### 2.1　每个整除模式只估计一次

这一步对命中任意禁类都适用。给定 $T=\{p\in\mathcal P:n\bmod p\in\Xi_p\}$。$U^+$ 只依赖 $T$，而 $R_b$ 消掉一切与 $T$ 有共同素因子的分母。剩余项在 $\mathcal P\setminus T$ 处对允许类作条件平均，其他相关素数处仍均匀。写 $s_{\le Y}=\prod_{p\mid s,\ p\le Y}p^{v_p(s)}$。取 $v$ 为模 $s_{\le Y}$ 的本原加法频率，模 1 时取唯一频率。定义

$$
B(s,h,v)=\sum_{\substack{a\mid\prod_{p\in\mathcal P}p\\(a,s)=1}}
            \theta_s\,g(a)\, C_{sa,h,av},\qquad
 \theta_s=\prod_{\substack{p\in\mathcal P\\p\nmid s}}(1-q_p).        \tag{D31}
$$

右端 $av$ 只指定 (D28) 在小素数处的分子，实际分子可任取相容的本原提升。下面证明

$$
\mathbb E\,U^+|G_h|^2
           \ll \sup_{s\le DW,\ v}B(s,h,v)
                              \sum_{b,u}^{*}|\lambda_{bhu}|^2 .      \tag{D32}
$$

在原均匀范数下，恰好分母 $p^j$ 的空间是模 $p^j$ 的函数在每个模 $p^{j-1}$ 纤维上均值为零的空间，$j=0$ 则为常数。CRT 将恰好分母 $b$ 的空间写成这些局部空间的张量积。仅在有单位以外的禁类时也使用同一分拆，实际保留集记为 $E_p=\mathbb F_p\setminus\Xi_p$。

* $p\in\mathcal P\setminus T,\ j\ge2$ 时，限制后保留整个纤维或删掉整个纤维。不同层仍正交，平方范数放大至多 $1/(1-q_p)$。
* $p\in\mathcal P\setminus T,\ j=1$ 时，输入的均值零空间正交分成三块。在 $E_p$ 内和为零且外面为零的一块仍留在第一层，放大因子为 $1/(1-q_p)$。在 $\Xi_p$ 内和为零且外面为零的一块完全消失。最后一块在 $E_p$ 上为常数 $c$，在 $\Xi_p$ 上为 $-(1-q_p)c/q_p$，限制后成为常数，平方范数之比正是 $g(p)$。
* 其他未受限制的素数保留原正交分层。对 $p\le Y$ 更细地保留每个本原频率，记录为 $v$。

对每个 $b$ 的输入在上述子空间作正交分解。降到常数的那些素数之积为 $a$，保留下来的分母为 $s=b/a$。只有 $a$ 平方自由、$(a,s)=1$ 的项可出现。固定 $s,v$，来自 $sa$ 的分量平方范数放大至多

$$
g(a)\prod_{\substack{p\mid s\\p\in\mathcal P}}(1-q_p)^{-1}.
$$

特别注意，小素数处的加法频率为 $v/s_{\le Y}$ 时，原分数 $u/(sa)$ 的分子在模 $s_{\le Y}$ 下等于 $a(s/s_{\le Y})v$。因此若把 $v$ 改记为 $(s/s_{\le Y})v\bmod s_{\le Y}$，这是与 $a$ 无关的置换，(D28) 的权重恰为 $C_{sa,h,av}$。权重在每个待分解的子空间上是标量。若保留 $p>Y$ 处的分子条件，这句话一般不成立。

分别对 $s,v$ 的输出先按 $a$ 用三角不等式，再用柯西不等式。此时将 $a$ 的范围放宽到 (D31) 只会增加非负的行和。不同 $s,v$ 的输出正交，每个输入内的**原**分解也正交，所以各行的输入能量相加至多为 $\sum_{b,u}^{*}|\lambda_{bhu}|^2$。所得界与 $T$ 无关。乘回 $\mathbb E U^+\le2\theta$，由
$\theta\prod_{p\mid s,\ p\in\mathcal P}(1-q_p)^{-1}=\theta_s$
即得 (D32)。

### 2.2　一个精确的概率解释

独立地对每个 $p\in\mathcal P,\ p\nmid s$ 以概率 $q_p$ 选取，令 $a$ 为选中素数之积，空积为 1。此时

$$
\Pr(a=d)=\theta_s g(d),\qquad
          B(s,h,v)=\mathbb E_a C_{sa,h,av}.                         \tag{D33}
$$

这只是有限求和的改写。由于 $s\le DW$，有 $\theta\le\theta_s\ll\theta$。$a=1$ 的贡献至多 $4 A_s\theta_s\ll A\theta$。困难是 $a>1$ 时，权重中的 $A_s$ 可达 $L^r$ 量级，直接把 $C_{sa,h,av}$ 换成对分子取的上确界会丢失后面要用的禁类信息。

## 3　标出一枚素因子，它必须同时通过分母筛

固定 $s,h,v$。写

$$
\mathcal B=\{p\mid s:p\le Y\},\qquad
 \mathcal B_0=\{p\in\mathcal B:0\in\Omega_p\},\qquad
 H_s=\prod_{p\in\mathcal B_0}(1-1/p)^{-1}.
$$

对非零整数 $t$，记 $\mathcal E_t(a)$ 为对所有 $p\in\mathcal B$ 均有 $t\bmod p\notin-av\Omega_p$ 的事件。若有 $p\in\mathcal B_0$ 整除 $t$，事件为空。否则令

$$
G_t=\prod_{\substack{p\in\mathcal B\\p\nmid t}}
          \frac{1-(\lambda_p+{\bf1}_{0\notin\Omega_p})/p}{1-1/p}.
$$

允许因子为零。对实轴上任意长 1 的区间 $I'$，有

$$
\boxed{\quad
  \Pr(a>1,\ \log a\in I',\ \mathcal E_t(a))
           \ll G_t\,\theta^{1/k}/L .
 \quad}                                                            \tag{D34}
$$

若事件非空，置 $w=\sup I'\ge\log Y$，故 $w\gg L$，区间内 $\log a\ge w/2$。用 $\log a=\sum_{q\mid a}\log q$，标出一枚素数 $q$，写 $a=dq$。左边乘 $w$ 后至多为常数乘

$$
\sum_{\log d\le w}\theta_s g(d)
     \sum_{\substack{q\in\mathcal P,\ q\nmid sd\\
               \log q\in I'-\log d,\ \mathcal E_t(dq)}}
                       g(q)\log q ,
$$

外层 $d$ 在 (D33) 的支撑上。因 $q>Y$，$g(q)\le 2k/q$。令 $P=\exp(w-\log d)$。内层的素数在 $[P/e,P]$，非空时 $P\ge Y$。

固定 $d$。这些 $q$ 自身为素数，在 $p\le P^\sigma$ 处须避开 0。对 $p\in\mathcal B,\ p\nmid t$，还须避开

$$
-t(dv x)^{-1}\bmod p,\qquad x\in\Omega_p,\quad x\ne0 .
$$

这些余数全不同且非零，合计连同 0 共 $\lambda_p+{\bf1}_{0\notin\Omega_p}$ 个。若某处禁满了，因 $q>Y$，贡献就是零。对 $p\mid t$ 且 $0\notin\Omega_p$ 没有额外限制。对整数 $q$ 用 (D26) 的上界，普通避零部分给出 $O(P/\log P)$，额外的部分给出 $G_t$。其中 $P^\sigma<p\le Y$ 的遗漏只损常数，因为 $P\ge Y$，这部分素数倒数和有界。乘 $\ll_k(\log P)/P$ 后内层为 $O(G_t)$。

外层质量至多为

$$
\Pr(\log a\le w)\le
       \min\left(1,\theta_s \prod_{Y<p\le e^w}(1-\nu_p/p)^{-1}\right)
       \ll\min\left(1,\theta(w/L)^k\right).
$$

上式只用了若 $a\le e^w$ 则所有更大的素数都未选。最后用 $\min(1,x^k)\le x$，再除以 $w$，得到 (D34)。若只按选中素数的个数分摊，容易多付一个随参数增长的因子。

### 3.1　把 $t$ 的例外和零类分开

设

$$
W_t=\prod_{\substack{p\in\mathcal B\setminus\mathcal B_0\\p\mid t}}
                  (1-\lambda_p/p)^{-1}.
$$

当 $\mathcal E_t$ 可能发生时，逐因子比较给出

$$
A_s G_t\le H_s W_t.                         \tag{D35}
$$

含 0 的位置留下 $p/(p-1)$，不含 0 且 $p\nmid t$ 的位置因
$1-(\lambda_p+1)/p\le (1-\lambda_p/p)(1-1/p)$
至多留下 1。对任意固定整数 $l\ge2$，均匀于 $x\ge1$ 有

$$
\sum_{1\le |t|\le x} W_t^l\ll_{r,l} x .
$$

这是将 $W_t^l$ 展为平方自由除数和，按 $d\mid t$ 计数不超过 $2x/d$，再乘起 $\prod_p(1+O_{r,l}(1/p^2))$ 的结果。

对 $a>1$ 按 $j=\lfloor\log(2J_{sa,h})\rfloor$ 分段，$0\le j\le \log(2W)$。每段限 $\log a$ 于长 1 的区间，$|t|\le e^{j+1}$，且 $1/J_{sa,h}\le2e^{-j}$。由 (D26) 对 $t$ 避开 $\mathcal B_0$ 处的 0，得到可用的非零 $t$ 个数

$$
\ll \frac{e^j}{H_s(j)},\qquad
       H_s(j)=\prod_{\substack{p\in\mathcal B_0\\p\le\exp(\sigma j)}}
                    (1-1/p)^{-1}.
$$

有界 $j$ 可直接调整常数。注意 $H_s/H_s(j)\ll L/(1+j)$，在 $\exp(\sigma j)\le Y$ 时由 Mertens 乘积得到，否则用 $j\ll_K L$。

取 $l=\max(2,k)$。用 (D34)、(D35) 和 Hölder 不等式，(D33) 中 $a>1$ 的贡献至多

$$
\begin{aligned}
  &\ll \frac{\theta^{1/k}}L
       \sum_{0\le j\le\log(2W)}
           \frac{H_s}{H_s(j)^{1-1/l}}\\
  &\ll \frac{\theta^{1/k} H_s^{1/l}}L
       \sum_{0\le j\le\log(2W)}
                           (L/(1+j))^{1-1/l}\\
  &\ll \theta^{1/k}H_s^{1/l}\le (A\theta)^{1/l}.
 \end{aligned}                                                     \tag{D36}
$$

最后一步用 $H_s\le A,\ l\ge k,\ \theta\le1$。连同 $a=1$ 的贡献，(D32) 的行和至多为 $O(1+A\theta)$。代入 (D30)，用有限维对偶性得到 (D29)，完成上界。

### 3.2　可以保留的更细信息

在第 1 节未送到有理数附近的点上只付基准项 $O(M^2V)$。其余点的贡献可单独取

$$
O_l\big(M^2V(A\theta+\theta^{1/k} H^{1/l})\big),
      \qquad H=\prod_{p\le Y,\ 0\in\Omega_p}(1-1/p)^{-1},           \tag{D37}
$$

其中任意固定 $l\ge2$ 都可用。此处没有把 $1$ 吸收进右侧。可在带额外权重的应用中分别处理两类点。
