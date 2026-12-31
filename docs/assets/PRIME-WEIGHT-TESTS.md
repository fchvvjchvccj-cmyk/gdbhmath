# 只查下一项的同余类，用多行权重排除假命中

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-p)　·　[16　带噪预测与覆盖数](../INDEX.md#t16)

2026-12-16 · [数学资产库](../MATH-ASSETS.md) · [最优误差总览](PREDICTION-RISK.md) · [小素数恢复](PRIME-RESIDUE-RECOVERY.md) · [漏检代价](PREDICTION-SCREEN.md)

**用法。** 在下一项出现的素数 $p$，在此前若干行也会出现。减去已知的小素数后，找出接近单个权重 $w_p$ 的行。多行同时凑成这个权重的概率很小。同一素数至多干扰其中一行，这让我们能直接控制联合概率。本篇给出可单独复用的检验和误差界，均为纸面推导。

## 1. 检验规则

取[总览](PREDICTION-RISK.md)的 $u=\log k$、$\ell=\log u$、$\tau=e^{-b}/(10^4k)$ 和 $z_*=k(\ell+\min(b,u))/u$。检验只需用到 $b\le u/32$ 对应的精度，令

$$
b'=\min(b,u/32),\qquad \sigma=e^{-b'}/k,\qquad
z_0=\frac{k\ell}{92u}.
$$

若 $b'<100\ell$，直接采用[余数恢复篇](PRIME-RESIDUE-RECOVERY.md)中 $D=40$ 的规则，预测截到 $z_0$，此时 $z_0\asymp z_*$。以下只考虑 $b'\ge100\ell$，取

$$
r=\lceil 300u/b'\rceil,\qquad z=\frac{k}{8r},\qquad Z=k^{60}.
$$

这里 $z\asymp z_*$，常数可大。若 $z\le z_0$ 仍可直接用 $z_0$。充分大的 $k$ 满足 $u/32>100\ell$。

识别奇偶，取 $j_0\in\{1,2\}$ 为第一个有效位置，置 $v=(n+j_0)/2$ 或 $v_p=(r_p+j_0)/2\bmod p$。以下用 $p\mid v+i$ 统一表示。对 $0\le i<k$ 从 $\log(x_{j_0+2i}/(2C_2))$ 减去所读出的全部 $2<q\le z_0$ 的命中权重，结果记为 $Y_i$。数据无法分组时输出零。对每个 $z_0<p\le z$ 只检查

$$
I_p=\{k-p,k-2p,\ldots,k-s_pp\},\qquad s_p=\lfloor k/p\rfloor.
$$

若至少 $r$ 个 $i\in I_p$ 满足 $|Y_i-w_p|\le\sigma/3$ 就保留 $p$。各次检验共用同一列 $Y$，不再依照检验结果修改它。小素数按已恢复的余数判断 $p\mid v+k$。

**统一误差事件。** 除去概率 $O(k^{-40})$，可同时保证奇偶和小素数正确，并对所有允许的测量误差有

$$
|Y_i-S_i|\le \sigma/10,\qquad
S_i=\sum_{\substack{z_0<q\le Z\\q\mid v+i}}w_q \quad(0\le i<k).
\tag{1}
$$

事实上，[增量过程篇](GOLDBACH-INCREMENT-PROCESS.md)给出的整数列替换误差可以取为 $k^{-100}$，失败概率也可以取为 $O(k^{-100})$，因 $k\le L^A$ 且 $A$ 固定。有效位置的理想值至少 $2C_2>1$，取对数至多将小误差放大两倍。删掉 $q>Z$ 的非负权重总期望为 $O(k/Z+kL/H)$，模型去掉第二项，见[命中表篇第 3 节](PRIME-HIT-COUPLING.md)。由 $\sigma\ge k^{-1-1/32}$ 及 Markov 不等式，尾部超过 $\sigma/20$ 的概率为 $O(k^{-40})$。再用余数恢复命题即得 (1)。

下两节先在模型中估计由截断命中表决定的事件。(1) 只用来给出坏结果必须满足的条件，**计算这些事件的概率时没有条件化于 (1)**。整数一侧的转移见[漏检代价篇](PREDICTION-SCREEN.md)。

## 2. 假命中的概率

记 $H_p=\{p\mid v+k\}$。在 $H_p^c$ 上，$p$ 不会出现在 $I_p$ 的任何一行。别的素数 $q>z_0$ 也至多命中其中一行，因为两行差为 $p(a-a')$ 且 $0<|a-a'|<s_p<z_0<q$。固定 $r$ 行，考察这 $r$ 个 $S_i$ 全部落入 $[w_p-2\sigma,w_p+2\sigma]$ 的事件，其与 $H_p^c$ 的交集概率至多为 $M_p^r$，其中

$$
M_p=\sum_{\substack{F\subseteq\{q:z_0<q\le Z,\ q\ne p\}\\
|\sum_{q\in F}w_q-w_p|\le2\sigma}}
\prod_{q\in F}\frac1q.
$$

此后 $p,q$ 都表示素数。实际出现的 $r$ 个集合必须两两不交。指定互异的命中素数后，忽略不命中的条件，概率至多是各 $1/q$ 之积。再放开求和中的不交限制便得到上界，无需假设各行独立。

由 [Mertens 乘积公式](https://dms.umontreal.ca/~andrew/Courses/Chapter2.pdf#page=16)，所有子集的总质量 $\prod_{z_0<q\le Z}(1+1/q)\ll1$，因为 $\log Z/\log z_0=O(1)$。分两种情况，令 $T=k e^{b'/4}$。

1. 若 $F$ 全由 $q>T$ 组成，入选要求 $\sum_{q\in F}w_q\ge1/(2k)$。把各子集质量乘以 $2k\sum_{q\in F}w_q$ 后求和，上界为 $C k\sum_{q>T}w_q/q\ll k/T$。
2. 否则标记一个 $q\in F$ 且 $q\le T$，先固定其余集合。因 $|w'(x)|=1/((x-1)(x-2))$，标记素数的可选整数至多 $1+4\sigma T^2$ 个。每个贡献至多 $1/z_0$。对其余集合求和，得到 $O((1+\sigma T^2)/z_0)$，重复标记只会增大上界。

由此

$$
M_p\ll e^{-b'/4}+\frac{1+k e^{-b'/2}}{z_0}\le e^{-b'/5}
$$

对充分大的 $k$ 成立，这里用了 $100\ell\le b'\le u/32$。定义 $F_p$ 为 $H_p^c$ 成立且至少 $r$ 行满足上述宽度 $2\sigma$ 条件。由 $s_p\le92u/\ell$ 有 $\log s_p\le2\ell$，故

$$
\Pr(F_p)\le s_p^r M_p^r\le e^{-rb'/6}\le k^{-50}.
\tag{2}
$$

在 (1) 成立时，错保留一个素数必落入对应的 $F_p$。

## 3. 真命中的漏检概率

在 $H_p$ 上，$I_p$ 内每行都有 $w_p$。定义 $D_p$ 为 $H_p$ 成立且满足 $S_i-w_p\le\sigma/10$ 的行少于 $r$ 个。在 (1) 成立时，漏掉 $p$ 必落入 $D_p$。令

$$
\eta_p=e^{-c k/p}+e^{-b'/2}.
$$

存在绝对常数 $c>0$ 使

$$
\Pr(D_p\mid H_p)\ll\eta_p,\qquad
\Pr(D_p\mid H_p,H_{p'})\ll\eta_p
\quad(z_0<p'\le z,\ p'\ne p).
\tag{3}
$$

事实上，若另知 $H_{p'}$，那么 $p'$ 在 $I_p$ 中不能再命中，因为 $p'$ 不能整除 $ap$，$1\le a\le s_p<p'$。其余素数仍各自独立均匀。

先看 $z_0<q\le T_1=k e^{2b'}$ 且 $q\ne p$ 的干扰。素数倒数和满足

$$
\sum_{z_0<q\le T_1}1/q
=\log\frac{\log T_1}{\log z_0}+o(1)
\le\log(1+2/32)+o(1)<1/8 .
$$

若至少半数行受此干扰，先选行，再为每行指定一个命中素数。由不能重复命中，概率至多 $2^{s_p}(1/8)^{s_p/2}\ll e^{-c k/p}$。若某行 $T_1<q\le Z$ 的权重和超过 $\sigma/10$，全部行并集概率至多 $C s_p/(\sigma T_1)\ll e^{-b'/2}$。两个事件都没有发生时，至少半数行的额外权重至多 $\sigma/10$，足够通过检验，因为 $s_p\ge8r$。这证明 (3)。

(3) 允许有些真命中被漏掉。$p$ 越小，预测时它的权重越大，可用来检验的行也越多。这个关系正是[矩估计](PREDICTION-SCREEN.md)中对漏检求和的依据。
