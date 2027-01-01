# 从逐素数编码的上界到精确信息维数

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-s)　·　[双边大筛与稀疏算术](../contents/2027-01-01.md#area-5)

2027-01-01 · [最大区间](SPARSE-ARITHMETIC-PROFILES.md) · [普通点的振荡](SPARSE-ARITHMETIC-RANK.md) · [精确前缀的信息量](SPARSE-ARITHMETIC-INFORMATION.md) · [转到真实整数](SPARSE-ARITHMETIC-TRANSFER.md)

## 1　问题和结果

记录读数精确到 $e^{-t}$ 所需的信息量，可能小于记录所有早期命中本身所需的信息量。可以选择某个截点，在它之前记下命中，在它之后只记尾和的近似值。[Sehrawat，第 5 章引理 5.19、5.20](https://arxiv.org/pdf/2603.11196v19#page=111)已在一阶算术对数函数上用此法得到信息维数上界，并求出相应常数。这里给一个可检验的达到上界的方法。证明还给出每条典型样本在每个充分大尺度的信息量和一个极限分布。

仍用[独立位置模型 (1)](SPARSE-ARITHMETIC-PROFILES.md)，本篇每个整数 $n\ge2$ 至多一个位置，$q(n)\ll1/n$，$q(n)<1$。允许只在素数上命中。令 $a_i>0$，取任意一张预先固定的实数表

$$
|g_i(n)|\le C n^{-a_i}.
$$

所有 $n$ 和类别共用同一列参数 $\theta=(\theta_1,\theta_2,\ldots)$。固定任意 $\delta>0$，令

$$
\begin{aligned}
    \Phi_{i,j}(n)&=a_i\int_{\log n}^\infty
                                 e^{-a_i y-j\sqrt y}\,dy,\\
    g_{i,\theta}(n)&=g_i(n)+\delta\sum_{j\ge1}2^{-j}\theta_j\Phi_{i,j}(n),\\
    Y_\theta&=\sum_{\text{命中 }(n,i)}g_{i,\theta}(n),\qquad
                     \mu_\theta=\operatorname{Law}(Y_\theta).
 \end{aligned}                                                        \tag{E1}
$$

“几乎每个 $\theta$”用各坐标在 $[-1,1]$ 上独立均匀的乘积测度。**先固定一次 $\theta$，之后计算概率和熵时只抽标记。** 它在各素数之间不再重抽。扰动至多 $\delta n^{-a_i} e^{-\sqrt{\log n}}$，保留主项及任意固定阶的逆对数展开。和几乎必然绝对收敛。

记 $I_\theta(t,y)=-\log\mu_\theta([y-e^{-t},y+e^{-t}])$。给一张实际命中表 $\omega$，定义

$$
C_t(\omega)=\inf_{0\le v\le t}\left\{
                   t-v+\sum_{\substack{(n,i)\in\omega\\ a_i\log n<v}}\log n
                                        \right\}.                     \tag{E2}
$$

严格小于允许把截点置于一次命中之前。$0\le C_t\le t$，只需试 $0,t$ 和不超过 $t$ 的命中高度 $a_i\log n$。本篇的主要纸面结果是，对几乎每个 $\theta$，几乎每张 $\omega$ 都有

$$
\boxed{\quad I_\theta(t,Y_\theta)=
                     C_t(\omega)+O\big(\sqrt t\,(\log(2t))^2\big)
                         \qquad(t\to\infty).\quad}                    \tag{E3}
$$

右边是观测到的标记表的函数。左边的概率用全部其他可能的标记表计算。未扰动的任意 $g_i$ 也有下文给出的单向上界。(E3) 的反向用到参数平均。

在 $(0,1]$ 上取相互独立的泊松点过程 $\Pi_i$，强度为 $\rho_i\,du/u$，置

$$
D=\inf_{0\le s\le1}\left(1-s+
               \sum_i\frac1{a_i}\sum_{u\in\Pi_i,\ u<s}u\right).       \tag{E4}
$$

于是 $I_\theta(t,Y_\theta)/t$ 依分布趋于 $D$。对几乎每条路径，按 $dt/t$ 的经验分布也趋于同一分布。令 $H$ 为自然对数离散熵，$\operatorname{Ein}(s)=\int_0^s (1-e^{-v})\,dv/v$，则

$$
\boxed{\quad
  \lim_{t\to\infty}\frac{H(\lfloor e^tY_\theta\rfloor)}t
      =\mathbb E D
      =1-\left(\int_0^\infty
           \exp\left(\sum_i\rho_i\operatorname{Ein}(s/a_i)-s\right)ds
                                                        \right)^{-1}.
       \quad}                                                        \tag{E5}
$$

不同 $a_i$ 进入积分的不同位置。$a_i$ 全为 1 时右边就是上述文献的编码上界 $d_{\sum\rho_i}$。例如对奇素数处 $q(p)=1/p$，$g(p)=\log((p-1)/(p-2))$，(E1) 给出一族与哥德巴赫单位置对数积具有相同首项的读数，其信息维数为 $d_1$。这没有把 $\theta=0$ 包含在保证之内。第 8 节说明实际整数和素数样本上的结论。

## 2　每个尺度的上界

先取整数 $t\to\infty$。所有隐常数可依赖固定输入。取 $v=0,1,\ldots,t$。高度 $a_i\log n\ge v$ 的命中所给的绝对值总和期望 $\ll e^{-v}$，直接对 $n^{-1-a_i}$ 求和。由 Markov 不等式，除了概率 $O((1+t)e^{-\sqrt t})$ 的事件，对所有 $v$，尾部绝对值都不超过 $O(e^{-v+\sqrt t})$。

记早期标记成本为 $U(v)=\sum_{a_i\log n<v}\log n$，只对命中求和。对 $0\le b\le t+1$，成本不超过 $b$ 的前缀种数至多

$$
e^{(1+1/\sqrt t)b}\prod_{n\ge2}(1+m n^{-1-1/\sqrt t})
                                      \le e^{b+O(\sqrt t)} .
$$

这是对每张表赋予权重 $\prod n^{-1-1/\sqrt t}$ 后求和，$m$ 是类别数。给定前缀，尾部范围只遇到 $O(e^{t-v+\sqrt t})$ 个长 $e^{-t}$ 的格。取 $b$ 为整数，把这些格中质量小于 $\exp(-b-t+v-C_0\sqrt t)$ 的全部丢弃，$C_0$ 充分大，丢弃格总质量即使对全部 $v,b$ 相加仍可求和。样本的中心球包含它所在的格。取 (E2) 最优截点向下取整，早期成本只会减小，再将成本向上取整。由 Borel–Cantelli 引理，几乎必然

$$
I_\theta(t,Y_\theta)\le C_t+O(\sqrt t).         \tag{E6}
$$

该论证在每个固定 $\theta$ 下成立，只用到了单项上界。

## 3　把连续参数用于两张不同的表

固定 $T_0>1/\min a_i$，只看 $\log n\le T_0t$ 的命中。以宽 $t^{-4}$ 的半开区间划分 $\log n$。除去可求和的例外，可要求以下两条同时成立。

1. 命中总数 $h\le C_1\log t$。由 (1) 总均值 $O(\log t)$，取总数的指数矩再增大 $C_1$ 即可。
2. 任意两次命中不在相同或相邻小段。给定 $n$，满足 $0<\log(n'/n)\le2t^{-4}$ 的整数有 $O(nt^{-4})$ 个，故相应概率和 $O(t^{-4})$。乘上全部 $q(n)$ 并相加，例外概率 $O(t^{-4}\log t)$。此处用到同一整数至多一个位置。

将命中的小段和类别按顺序列出作为一个图样。图样数 $\exp(O((\log t)^2))$。固定图样，记小段左端为 $l_i$，本节起至第 5 节用 $i=1,\ldots,h$ 指图样内的命中，其对应的幂次仍记作 $a_i$。取两组该图样中的参数 $n_i,m_i$，令

$$
d_i=n_i^{-a_i}-m_i^{-a_i},\qquad D_*=\max_i|d_i|.
$$

图样外的大位置暂取同一固定背景。对 $n_i\ne m_i$，将 (E1) 的两个积分相减得到

$$
\frac{\Phi_{i,j}(n_i)-\Phi_{i,j}(m_i)}{d_i}
                  =\int x^j\,d\nu_i(x),                              \tag{E7}
$$

其中 $\nu_i$ 是以 $a_i e^{-a_i y}$ 在两个对数值之间归一化，再按 $x=e^{-\sqrt y}$ 推出的概率。若两位置相同，取该点的单位质量即可。

$h\times h$ 矩阵 $A_{ji}=\int x^j\,d\nu_i$ 使用 $1\le j\le h$。由列的多线性，行列式为下式对独立各列的积分

$$
\prod_i x_i\prod_{i<k}(x_k-x_i).
$$

小段有序且隔开，符号相同，没有消去。每个 $x_i\ge e^{-\sqrt{T_0t}}$，各差的模至少为 $c t^{-9/2}e^{-\sqrt{T_0t}}$，用 $e^{-\sqrt y}$ 的导数即可。故 $|\det A|\ge e^{-O(\sqrt t(\log t)^2)}$。各元素至多 1，余子式至多 $h!$。由逆矩阵公式，至少一个参数 $\theta_j$ 对两组读数差的系数模达到

$$
D_*\,e^{-O(\sqrt t(\log t)^2)}.
$$

这里吸收了 $\delta 2^{-j}$。固定其余参数，只积分此一均匀坐标，得到

$$
\Pr_\theta(|Y_\theta(n)-Y_\theta(m)|\le e^{-t})
       \le e^{O(\sqrt t(\log t)^2)}\min(1,e^{-t}/D_*).               \tag{E8}
$$

$D_*=0$ 时右边的最小值解释为 1。原表 $g_i$ 可以在每个位置都不同，因其作用只是改变这一次区间的中心。

## 4　两个阈值公式相同

对任意非负高度 $b_i$ 和非负成本 $l_i$，有恒等式

$$
\begin{aligned}
    &\min_{0\le s\le t}\left(t-s+\sum_i\min(l_i,(s-b_i)_+)\right)\\
    &\hspace{35mm}=\inf_{0\le s\le t}\left(t-s+
                                               \sum_{b_i<s}l_i\right).
 \end{aligned}                                                        \tag{E9}
$$

左侧逐点不超过右侧。在任意开区间 $(b_i,b_i+l_i)$ 的并集内，左边括号的连续分段线性函数斜率几乎处处非负。故能取最小点在这些开区间之外，移到连通分量的左端即可。那里每个被计入的成本都已全额计入，得到反向。包括 $h=0$ 的情况。

把 $b_i=a_i l_i$ 代入，记共同值为 $C_*$。用实际 $\log n_i$ 代替 $l_i$ 时，按连续一侧的公式，每项误差至多 $(1+a_i)t^{-4}$。因此整个图样一致有 $|C_*-C_t|\le O(h t^{-4})$。已固定的背景根本不参与 (E2)。

**固定第一张表，累加第二张表。** 用 $w(m)$ 记第二张表在截断段的无条件概率，图样内不重新归一化。由于 $\sup q<1$，有

$$
w(m)\le C_2^h\exp(-\sum_i l_i).
$$

若 $D_*\le e^{-s}$，由均值定理，$|m_i-n_i|\ll\exp((a_i+1)l_i-s)$。小段内的总候选数还不超过 $O(e^{l_i})$。于是

$$
\begin{aligned}
   \sum_{m:D_*\le e^{-s}}w(m)
       &\le C_3^h\prod_i
              \min(1,e^{-l_i}+e^{a_i l_i-s})\\
       &\le (2C_3)^h\exp\left(-\sum_i\min(l_i,(s-a_i l_i)_+)\right).
 \end{aligned}
$$

$0\le s\le t$。将 $D_*$ 按 $(e^{-s-1},e^{-s}]$、$s=0,\ldots,t-1$ 及 $[0,e^{-t}]$ 划分。(E8) 在各段提供因子 $e^{-t+s+1}$ 或 1，再用 (E9)，得

$$
\sum_{n,m}w(n)w(m)
       \Pr_\theta(|Y_\theta(n)-Y_\theta(m)|\le e^{-t})
                     \le \exp(-C_*+O(\sqrt t(\log t)^2)).             \tag{E10}
$$

这里两组和均限于同一图样，第一张表的权重和至多 1。保留无条件概率使极罕见的小段也能一并处理。

## 5　回到全分布，并固定参数

给定截断之后的同一背景，让 $\nu$ 为该图样各表的输出所给的次概率测度，权重用上节的 $w$。它在长 $e^{-t}$ 的格上的质量平方和，对参数平均后受 (E10) 控制。要估计的是**全分布** $\mu_\theta$ 给某个样本的球质量。记 $R_t=\sqrt t(\log(2t))^2$。若 $I_\theta(t,Y_\theta)< C_*-B R_t$，该样本只能落在 $O(\exp(C_*-B R_t))$ 个格中。因为至少一个相邻格在全分布中的质量达到球质量的三分之一。

即使重格依赖于所有参数和背景，也可先在每组参数下用柯西不等式，以上述格数的平方根乘 $\nu$ 格质量的二范数。再对参数积分并用 (E10)，所得联合概率至多

$$
O(\exp((-B+C_4)R_t/2)).
$$

取 $B$ 充分大，积分掉背景，再对所有图样求和，仍可按整数 $t$ 相加。由 Borel–Cantelli 和 Fubini，几乎每个固定的 $\theta$ 下几乎每张表最终都有 (E3) 的下界。配合 (E6) 得到等号形式。

最后 $C_t$ 单调不减且为 1-Lipschitz。确实，增大 $t$ 后原截点费用增加同样的量，新截点的前缀成本至少是旧端点处的前缀成本。用 $I_\theta$ 的单调性在相邻整数间夹逼，即得全部实数尺度上的 (E3)。

## 6　分布、沿尺度的频率和熵

令 $u=a_i\log n/t$。在任意固定的 $[\eta,1]$ 上，由 (1) 和 $\sum_{n>N}q(n)^2\to0$，各类点联合趋于 (E4) 中的独立泊松过程。即使各类对应的 $n$ 区间有交叠，逐位置的联合母函数一次项仍按类相加，二次误差仍由平方和控制。按 (E9)，只用这段的最小费用是有限个连续位置的连续函数，极限在端点无原子。$u<\eta$ 的成本期望除以 $t$ 后为 $O(\eta+1/t)$，由 $\sum_{\log n\le v}q(n)\log n\ll 1+v$ 得到。泊松侧也为 $O(\eta)$。于是 $C_t/t$ 依分布趋于 $D$。

**沿尺度的经验分布。** 对 $C_t/t$ 只保留 $\eta\le u\le1$ 的点，记为 $D_t^\eta$。若 $s/t>\max a_i/(\eta\min a_i)$，$D_s^\eta$ 与 $D_t^\eta$ 使用的整数位置互不相交。对固定有界 Lipschitz 函数 $f$，故

$$
\operatorname{Var}\left(\int_1^T f(D_t^\eta)\frac{dt}{t}\right)
                                                   \ll_{\eta,f}\log(2T).
$$

对 $T=e^{k^2}$ 用 Chebyshev 不等式，中间利用有界性，除以 $\log T$ 后几乎必然收敛到截断泊松期望。截去部分的成本上界可用

$$
W_t=t^{-1}\sum_{\log n\le \eta t/\min a_i,\ {\rm 命中}}\log n .
$$

其期望 $\ll\eta+1/t$，对 $s\ge t$，$\operatorname{Cov}(W_s,W_t)\ll t/s$，由 $\sum_{\log n\le v}q(n)(\log n)^2\ll v^2$ 得出。故积分方差仍为 $O(\log(2T))$，用非负性填充中间尺度，时间平均上极限为 $O(\eta)$。取可数的 $\eta\downarrow0$ 和 $[0,1]$ 上的可数稠密测试族，(E3) 给出几乎必然的弱收敛

$$
\frac1{\log T}\int_1^T \delta_{I_\theta(t,Y_\theta)/t}\frac{dt}{t}
                              \Longrightarrow\operatorname{Law}(D). \tag{E11}
$$

**熵。** 令 $J_t$ 为样本所处长 $e^{-t}$ 半开格的负对数质量。$0\le J_t-I_\theta$，其期望至多 $\log3$。分子用相邻三格质量之和，按格质量作权重后用 Jensen 不等式即可。$J_t/t$ 在 $t\ge1$ 上一致可积。确实，读数绝对值有统一有界的一阶矩。对 $u\ge4$，$|Y_\theta|>e^{ut/2}$ 的概率 $\ll e^{-ut/2}$。在余下区域，质量小于 $e^{-ut}$ 的格的总质量 $\ll e^{t-ut/2}$。所以取期望得到 (E5) 的第一等号。对未扰动表，只用 (E6) 仍能给出信息上维数 $\le\mathbb E D$。

## 7　计算泊松期望

这里沿用[反射过程方法，原文 (5.35)](https://arxiv.org/pdf/2603.11196v19#page=112)，写出各类跳幅不等时的推导。把泊松过程延伸到整个正半轴，置

$$
S(v)=\sum_i a_i^{-1}\sum_{u\in\Pi_i,\ u\le v}u,\quad
       M(v)=\sup_{0\le y\le v}\{y-S(y-)\},\qquad
       W(v)=\frac{S(v)-v+M(v)}{v}.
$$

约定 $S(0-)=0$，有 $D=1-M(1)$。$M$ 连续、单调、1-Lipschitz。在离零正距离的每个有界区间，只有有限个跳点，逐段可见 $M'(v)=\mathbf1_{\{W(v)=0\}}$ 几乎处处。泊松强度在缩放下不变，故 $W(v)$ 的分布不随 $v$ 变，且

$$
1-\mathbb E D=\mathbb E M(1)=\Pr(W(1)=0)=p_0.
$$

取对数时间 $\log v$。$W$ 在正半轴内部以速度 $-1-W$ 下降，到零则停住，第 $i$ 类以速率 $\rho_i$ 跳高 $1/a_i$。令 $\phi(s)=\mathbb E e^{-sW(1)}$。在长 $h$ 的对数时间段，至少两次跳跃的概率为 $O(h^2)$。对有一次和没有跳跃的情形分别求差商，平稳性给出

$$
0=s(-\phi'(s)+\phi(s)-p_0)
                   +\sum_i\rho_i(e^{-s/a_i}-1)\phi(s).
$$

无跳时 $W$ 明确等于 $\max(0,(1+W_{\rm 初})e^{-h}-1)$，可用 $O_s(1+W_{\rm 初})$ 支配差商，因为 $0\le W(1)\le S(1)$ 有有限均值。令 $B(s)=\exp(\sum_i\rho_i\operatorname{Ein}(s/a_i)-s)$，即有
$(B\phi)'=-p_0 B$。$B(0)\phi(0)=1$，$B$ 在无穷远至多是多项式乘 $e^{-s}$，故积分得 $p_0=(\int_0^\infty B)^{-1}$。这证明 (E5)。

## 8　同一极限也可以在真实样本中观测

取[转移篇第 1 节](SPARSE-ARITHMETIC-TRANSFER.md)中固定多项式和有限个实际余数标记，满足 (1)，每个素数最多一个标记。用 (E1) 的相同参数和系数，令 $\mu_{\theta,X}$ 为整数区间或素数抽样得到的分布。有限个例外素数可以直接略去。对几乎每个固定 $\theta$，当 $t\to\infty$、$t=o(\log X)$ 时，

$$
\begin{gathered}
  -t^{-1}\log\mu_{\theta,X}
         ([Y_{\theta,X}-e^{-t},Y_{\theta,X}+e^{-t}])
                 \ \Longrightarrow\ D,\\
           H(\lfloor e^tY_{\theta,X}\rfloor)/t\longrightarrow\mathbb E D .
                                                                    \tag{E12}
 \end{gathered}
$$

还可将首行左边与实际命中表的 $C_t/t$ 之差估为依概率趋零。这里没有对每个固定样本量直接取无限精度。

**证明。** 取 $z=e^{Ct}$，$C>4/\min a_i$。到 $z$ 的命中素数乘积的对数在独立模型中的期望为 $O(t)$。故以 $1-o(1)$ 的概率不超过转移篇的安全阈值 $\alpha\log X$。将 (26) 在这一批前缀上相加并用总概率补集，整张截断表的总变差为 $o(1)$，可在同一空间中使它们以 $1-o(1)$ 的概率相同。这里需要的仅是趋零的误差。由[转移篇第 3 节](SPARSE-ARITHMETIC-TRANSFER.md)的单模数和大素因子计数，将 $1/p$ 换成 $p^{-\min a_i}$，两边截断以后绝对尾部期望均为

$$
O\big(z^{-\min a_i}+X^{-\alpha\min a_i}\big).
$$

同样的估计从固定起点开始给出一致有界的一阶矩。因此两边读数相距不超过 $e^{-t}$ 且 $C_t$ 相同的概率趋于一。

在此事件上，实际与独立样本所在的格至多相差一个编号。任意两族格质量 $p_j,q_k$，耦合中相邻格满足 $p_j<e^{-\epsilon t}q_k$ 的概率至多 $\sum_k 3e^{-\epsilon t}q_k$，反向同样。故格信息除以 $t$ 后之差依概率趋零。球和格的信息差期望仍至多 $\log 3$。合并 (E3)、第 6 节的一致可积性便得 (E12)。此处用的是实际函数的局部概率，与把非整数权重放入整数标记的[数字构造](SPARSE-ARITHMETIC-CODING.md)是两个不同的问题。

## 9　积分常数的有理数复算

entropy.py 的 `cutoff_cost` 计算 (E2) 型的有限阈值问题，`information` 返回 (E5) 的有理闭区间。取 $h=\min(1,\min a_i)$，把积分切成步长 $h$ 的区间，写 $s=h(j+x)$，$0\le x\le1$。对数导数关于 $x$ 的第 $k$ 项系数为

$$
-h\mathbf1_{k=0}+\sum_i\rho_i(-1)^k J_k(j,h/a_i),
    \quad J_k(j,w)=\int_0^w e^{-jv}v^k\,dv/k!.
$$

$j=0$ 时 $J_k=w^{k+1}/(k+1)!$。否则 $J_0=(1-e^{-jw})/j$，$J_k=(J_{k-1}-e^{-jw}w^k/k!)/j$。先以交错级数夹住 $e^{-w}$，再逐步乘幂。用 $B'=B(\log B)'$ 递推块内常数项为 1 的归一化级数。

在 $|x|=2$，对数的增量模至多 $2+\sum_i\rho_i(e^2-1)$，故归一化函数的模至多 $3^{\lceil2+7\sum_i\rho_i\rceil}$。同样的上界适用于级数各项的绝对值和，直接将对数增量的各系数换成绝对值再取指数。截到 $N$ 阶时，$[0,1]$ 上的函数值和积分余项至多为这一上界乘 $2^{-N-1}$。选终点 $S>\sum_i\rho_i$，尾积分至多是 $B(S)/(1-\sum_i\rho_i/S)$，由对数导数上界可得。所有中间乘除均用整数向外舍入。

取 80 步、100 阶、180 位二进制分母。下表前四行可直接用 相应程序重现。

| 强度 | 幂次 | 下界 | 上界 |
|---|---|---:|---:|
| $1$ | $1$ | 0.570489493686613852 | 0.570489493686613853 |
| $2$ | $1$ | 0.871310452612371593 | 0.871310452612371594 |
| $1$ | $2$ | 0.375490676013672691 | 0.375490676013672692 |
| $1/2,1/2$ | $1,2$ | 0.479668305988359816 | 0.479668305988359817 |
| $7/5,4/3$ | $2/3,5/2$ | 0.935847300188760131 | 0.935847300188760132 |

另以 $\operatorname{Ein}(t)=\gamma+\log t+E_1(t)$ 及高精度数值积分复核五组数值。数值积分只作交叉检查，闭区间来自上述有理数估计。
