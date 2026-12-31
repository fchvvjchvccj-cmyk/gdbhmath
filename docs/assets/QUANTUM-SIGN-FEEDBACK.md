# 先公开一份目标提示，再发送量子态，判号需要多少总信息

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-q)　·　[58　目标提示与量子判号](../INDEX.md#t58)

2026-12-18 · [数学资产库](../MATH-ASSETS.md) · [没有提示时的二元熵界](QUANTUM-SIGN-ENTROPY.md) · [混合态的多截点估计](MIXED-STATE-SCALES.md) · [反射行应用](REFLECTION-SIGN-FEEDBACK.md)

**问题。** 预先固定一套编码可能无法猜出符号，但给定目标后可以换一套编码。若目标只通过一个有噪声的公开提示影响编码者，该付多少信息？下面把前向量子消息和反向经典提示相加。代价与可用编码套数、提示字母表大小、寄存器维数无关。纸面推导，待独立复核。

## 1. 通信次序与结论

采用[无提示篇](QUANTUM-SIGN-ENTROPY.md)的 $T,I,S,\pi_t,p_{ti},a_{ti}$。用户端知道目标 $T=t$，先依照 $t$ 产生一份有限经典提示 $Y$，给定 $t$ 后它与地址 $I$、待猜符号 $S$ 条件独立。两端均看到 $Y=y$。发送方只依照 $i,y$ 交出量子态 $\rho_{iy}$。接收方可以依照 $t,y$ 任意测量。若有共享随机数，可将独立于输入的种子一并列入 $Y$。若有预共享纠缠，$Q$ 应包括接收方实际可访问的联合系统，并且给定 $i,y$ 后该态不能再依赖 $t,S$。

记

$$
\begin{aligned}
B_{ty}&=\Big\|\sum_i a_{ti}\rho_{iy}\Big\|_1,\qquad
B=\mathbb E_{T,Y}B_{TY}=2p_{\rm succ}-1,\\
\Gamma&=\Gamma_2=
 \sup_{\|u_i\|\le1}\left(\sum_t\pi_t
                  \Big\|\sum_i a_{ti}u_i\Big\|^2\right)^{1/2},\\
D_{\rm hint}&=I(T;Y),\qquad D_{\rm msg}=I(I;Q\mid Y).
\end{aligned}
$$

$\Gamma$ 用原始目标分布，取任意同一希尔伯特空间内的向量。两个信息量都用自然对数。$D_{\rm msg}$ 是给定提示后，按实际地址先验算的 Holevo 信息的平均。若 $\Gamma=0$，全部 $a_{ti}=0$，故 $B=0$。对 $0<\Gamma\le1$，

$$
\boxed{\displaystyle
2B\log(1/\Gamma)
 \le D_{\rm hint}+D_{\rm msg}+C,\qquad
C=1+2/e+\frac{2\sqrt e}{1-e^{-1/2}}\sqrt{\frac e{e-1}} .}       \tag{1}
$$

两个信息量都以系数 1 出现。下文给同时说明两者首项的例子。若只知道每个目标内的行号信息，用

$$
D_{\rm msg}=I(I;Q\mid T,Y)+I(T;Q\mid Y)
\le I(I;Q\mid T,Y)+I(T;I).
\tag{2}
$$

第一个等号使用 $I(T;Q\mid I,Y)=0$。再由数据处理，$I(T;Q\mid Y)\le I(T;I\mid Y)=I(T;I)-I(I;Y)$。参见 [Watrous 定理 5.35](https://cs.uwaterloo.ca/~watrous/TQI/TQI.5.pdf#page=31)。直接把 (1) 中的 $D_{\rm msg}$ 改成第一项会漏掉先验变化。

## 2. 对每个提示按实际先验制表

设 $p_y=\Pr(Y=y)>0$，

$$
w_{ty}=\frac{\Pr(Y=y\mid T=t)}{p_y}.
$$

用 $\mathbb E_0$ 记独立抽 $t\sim\pi,y\sim p$ 的期望，用 $\mathbb E$ 记真实联合分布。$\mathbb E_0 w=1$，$\mathbb E\log w=I(T;Y)$。在 $w=0$ 的点，带 $w$ 的项记零。

给每个 $y$ 取 $\nu_{iy}=\sum_t\pi_t w_{ty}p_{ti}$ 及 $\sigma_y=\sum_i\nu_{iy}\rho_{iy}$。$\nu_{iy}=0$ 的行可将 $\rho_{iy}$ 改成 $\sigma_y$，因为真实联合分布不会使用该行。记 $d_{iy}=D(\rho_{iy}\Vert\sigma_y)$。用[多截点引理式 (1)](MIXED-STATE-SCALES.md)，得到固定向量

$$
u_{iy}=(e^{-k/2}U_{iy,k})_{k\ge0},\qquad
\|u_{iy}\|\le C_*=\frac{2\sqrt e}{1-e^{-1/2}} .
$$

故对 $G_{ty}=\|\sum_i a_{ti}u_{iy}\|$，

$$
\mathbb E_0 G_{TY}^2\le C_*^2\Gamma^2 .                       \tag{3}
$$

这里先固定 $y$，再按**原始**分布 $\pi$ 对 $t$ 平均。尽管向量序列无限长，所用行向量的张成空间仍有限维。

对任意非负整数 $n$，由该引理式 (2) 的 $v_k=1$ 版本及 $|a_{ti}|\le p_{ti}$，

$$
n B_{ty}
\le \sqrt{\frac{e^n-1}{e-1}}\,G_{ty}
      +\sum_i p_{ti}d_{iy}+1+1/e.                            \tag{4}
$$

余项不随 $n$ 增长，向量 $u_{iy}$ 也不依赖 $n$。这两点使下面能够按每个 $(t,y)$ 自选截点。

## 3. 把似然比换成截点

任取实数 $s\ge0$，在 $w_{ty}>0$ 时选

$$
n=\max(0,\lceil s-\log w_{ty}\rceil).
$$

有 $s\le n+\log^+ w_{ty}$。当 $n>0$ 时 $e^n\le e^{s+1}/w_{ty}$，而 $n=0$ 时 (4) 的第一项为零。因此 $B_{ty}\le1$ 给出

$$
s B_{ty}\le
\log^+w_{ty}+
\sqrt{\frac e{e-1}}\frac{e^{s/2}}{\sqrt{w_{ty}}}G_{ty}
+\sum_i p_{ti}d_{iy}+1+1/e.
$$

分别平均。负对数部分的绝对贡献为 $\mathbb E_0[w\log^-(w)]\le1/e$。中项用

$$
\mathbb E\frac{G_{TY}}{\sqrt{w_{TY}}}
=\mathbb E_0\sqrt{w_{TY}}G_{TY}
\le(\mathbb E_0 G_{TY}^2)^{1/2}\le C_*\Gamma .
$$

最后 $\mathbb E\sum_i p_{Ti}d_{iY}=\sum_y p_y\sum_i\nu_{iy}d_{iy}=D_{\rm msg}$。合并得更灵活的形式

$$
sB\le D_{\rm hint}+D_{\rm msg}+1+2/e+
 C_*\sqrt{e/(e-1)}\,e^{s/2}\Gamma .
\tag{5}
$$

取 $s=2\log(1/\Gamma)$ 即得 (1)。提示稀有但很长时也按实际分布计费，无须额外给出最大似然比。

## 4. 两种代价可交换，首项同时可达

令 $I,T$ 为独立均匀 $m$ 位串，$S=(-1)^{T\cdot I}$。按[字符正交例](QUANTUM-SIGN-ENTROPY.md)有 $\Gamma=2^{-m/2}$。把 $T$ 的前 $j$ 位发给编码者，收到的消息包含 $I$ 的后 $m-j$ 位和前 $j$ 位对应的内积奇偶位。用正交态即可，总能答对。给定提示，前段内积在该段提示全零时恒为零，其他情形为公平位，独立于后段。于是

$$
D_{\rm hint}=j\log2,\qquad
D_{\rm msg}=(m-j+1-2^{-j})\log2.
$$

二者合计与 (1) 左侧之差在 $[0,\log2]$ 内。取 $j=0$ 或 $j=m$，表明两项的系数均不能统一减小并仅付固定常数。再以概率 $\lambda$ 运行该方案，其余只发擦除标志，硬币公开且独立，则两项信息均乘 $\lambda$，偏差为 $\lambda+(1-\lambda)2^{-m}$。所以固定正偏差时也保持同一首项。

## 5. 多次独立输入，只回答符号的乘积

若各题独立，目标和地址分别组成向量，要求猜所有符号的乘积，则新系数为各 $a_{ti}$ 的张量积。对应的 $\Gamma_2$ 精确相乘。下界取张量积向量。上界对两题给定任意单位球向量 $u_{ij}$，先令

$$
v_i=\left(\sqrt{\pi'_s}\sum_j a'_{sj}u_{ij}\right)_s .
$$

每个 $v_i$ 的范数至多 $\Gamma'_2$，代入第一题定义就得乘积上界。归纳可处理任意题数。对 $m$ 份相同问题，即使提示联合生成，量子态按整个地址一次编码且最后做联合测量，仍有

$$
D_{\rm hint}+D_{\rm msg}\ge 2m B\log(1/\Gamma_2)-C .
$$

固定余项只付一次。此处要求独立输入和乘积符号，未声称同一地址的重复测量或一次答对所有单题也有同一等式。

## 6. 另有免费的公共分组

若还有有限经典变量 $G$ 在提示前就为双方所知，可在每个 $G=g$ 的条件分布下分别使用 (5)，要求给定 $T,G$ 后提示独立于地址和符号。写 $\Gamma_g$ 为各条件分布自己的 $\Gamma_2$，令 $\bar\Gamma^2=\mathbb E_g\Gamma_g^2$。取同一个 $s$，平均后用 $\mathbb E_g\Gamma_g\le\bar\Gamma$ 即得

$$
2 B\log(1/\bar\Gamma)
\le I(T;Y\mid G)+I(I;Q\mid Y,G)+C .                         \tag{6}
$$

$\bar\Gamma=0$ 时仍有 $B=0$。这里 $G$ 甚至可以由地址本身决定，代价是算术估计必须控制按 $G$ 分组之后的平方均值。由 (2) 的证明，右侧两项信息之和还不超过

$$
I(T;Y\mid I,G)+I(I;Q\mid T,Y,G)+I(T;I\mid G).
$$

此式保留了 $I(T;I\mid Y,G)=I(T;I\mid G)-I(I;Y\mid G)$ 中的减项。
