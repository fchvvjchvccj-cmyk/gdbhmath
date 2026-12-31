# 逐组稀疏时，负部估计只付一次对数因子

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-r)　·　[12　稀疏均值与负谱估计](../INDEX.md#t12)

2026-12-16 · [数学资产库](../MATH-ASSETS.md) · [反函数](RARE-SIGNED-MEANS.md) · [无偏时钟](SINE-CLOCK.md) · [绝对值分层](LOCALIZED-ABSOLUTE.md) · [真实地址](MOBIUS-SPARSE-ADDRESSES.md)

**结论。** 采用[稀少事件篇第 1 节](RARE-SIGNED-MEANS.md)的相干模型。给定外层分布 $\pi$，同组重抽的 $z\in[-1,1]$ 满足**逐组** $\mathbb E(|z|\mid s)\le\gamma$。令 $p_s^\pm=\mathbb E((\pm z)_+\mid s)$。对 $0<\epsilon\le\gamma/16$ 和 $0<\beta<1/2$，估计

$$
A=\mathbb E_s(p_s^--p_s^+)_+
$$

到加性误差 $\epsilon$、失败概率至多 $\beta$，理想相干调用数有纸面上界

$$
\boxed{\displaystyle
 O\left(\frac{\sqrt\gamma}{\epsilon}
       \log\frac{2\gamma}{\epsilon}\log\frac1\beta\right).}\tag{1}
$$

[同期的多层估计](NESTED-SIGN-MEANS.md)只要求全表平均稀疏，允许整个 1-Lipschitz 函数类。下面利用逐组界和绝对值的特殊结构，不能把 $\gamma$ 直接换成 $\mathbb E|z|$。证明将两笔费用分开，一笔来自不知道组内正负是否接近，一笔来自放大后的非线性。

## 1. 把放大后的符号与大小分开

当 $\gamma\le1/64$ 时，按[反函数篇式 (2)](RARE-SIGNED-MEANS.md)取统一奇数 $b\asymp\gamma^{-1/2}$。省略组下标。放大两种事件所得概率为

$$
u=\sin^2(b\arcsin\sqrt{p^+}),\qquad
 v=\sin^2(b\arcsin\sqrt{p^-}),\qquad 0\le u,v\le1/4 .
$$

每次成功标志及反算用 $O(b)$ 次原始调用。$F_b(u)=b^2p^+$，$F_b(v)=b^2p^-$，$F_b(z)=\sum_{k\ge1}c_k z^k$，$c_k\ge0$，$\sum c_k\le\pi^2/4$。令 $x=u-v$。因 $F_b$ 单调，

$$
b^2|p^+-p^-|=|x|\sum_{k\ge1}d_k h_k(u,v),\qquad
 d_k=k c_k,\quad h_k=\frac1k\sum_{i=0}^{k-1}u^i v^{k-1-i}. \tag{2}
$$

这在 $u=v$ 时仍直接成立。$h_k\le 4^{1-k}$。均匀取 $i$，令 $i$ 份正标志和 $k-1-i$ 份负标志全成功，费用 $O(bk)$。若 $\gamma>1/64$，直接取 $b=1$，$u=p^+,v=p^-$，只留 $k=1$，此时不需要 $u,v\le1/4$。

置 $\eta=b^2\epsilon\asymp\epsilon/\gamma$。取 $K=O(\log(2/\eta))$ 使 (2) 的尾至多 $\eta/8$，由 $d_k\ll k$ 和 $h_k$ 的几何衰减可行。并有 $\sum d_k h_k\ll1$ 一致成立。

## 2. 以层为单位建立可测的概率

用同一组内分别制备的正、负标志之差作为 $\{-1,0,1\}$ 值，均值即 $x$。按[反函数篇第 2 节](RARE-SIGNED-MEANS.md)的条件反射构造其自伴酉压缩，每次用 $O(b)$ 次原始调用。由[绝对值分层式 (2)](LOCALIZED-ABSOLUTE.md)，有权 $W_m\ll1/m$ 和两种标志 $P_m^\pm(x)$，满足

$$
|x|=\sum_{m=1,2,4,\ldots}W_m(P_m^+-P_m^-),\qquad
 \sum_m(P_m^++P_m^-)\ll1 .
$$

截到 $m<M_0$，其中 $M_0$ 是与 $1/\eta$ 同阶的充分大二次幂。乘回 $\sum_{k\le K}d_k h_k$ 后截断误差仍可取至 $\eta/8$。定义

$$
P_{km}^\pm=\mathbb E_s\big[h_k(u_s,v_s)P_m^\pm(x_s)\big].
$$

在外层同一地址控制下，用两组独立工作位实现两种事件的交。对地址不测量，保留全部分支及逆制备。一次制备及其逆各需 $O(b(k+m))$ 次原始调用。于是

$$
\sum_{m<M_0}\left(P_{km}^++P_{km}^-\right)\ll 4^{1-k}. \tag{3}
$$

期望取过外层地址后仍有这个总和界。这一步把每层可能为常数的误差换成了所有层共享的方差上界。

## 3. 无偏读出，逐层相加方差

对每个 $k,m,\pm$ 使用独立的[正弦时钟](SINE-CLOCK.md)，长度取

$$
q_{km}=\max\left(2,\left\lceil\frac{C 2^{-k/2}}{\eta m}\right\rceil\right).
$$

每项读数无偏，方差 $\ll P_{km}^\pm/q_{km}^2$。设 $Y$ 为按 $d_k W_m$ 合并正负两种读数的和。其期望与 $b^2\mathbb E_s|p_s^+-p_s^-|$ 的差至多 $\eta/4$。式 (3) 给

$$
\begin{aligned}
 \operatorname{Var}Y
 &\ll\sum_{k\le K,\ m<M_0}
      d_k^2 W_m^2 (P_{km}^++P_{km}^-)/q_{km}^2\\
 &\ll\frac{\eta^2}{C^2}\sum_{k\le K} k^2 2^k\,4^{1-k}
 \ll\eta^2/C^2 .
\end{aligned}\tag{4}
$$

这里及下文的 $m$ 只取二次幂。取充分大 $C$，用切比雪夫不等式使偏离期望超过 $\eta/2$ 的概率至多 $1/12$。总调用数受控于

$$
\begin{aligned}
 \sum_{k\le K,\ m<M_0} b(k+m)q_{km}
 &\ll b\left(KM_0+K^2\log(2M_0)
     +\eta^{-1}\sum_{k\le K}2^{-k/2}(k+\log(2M_0))\right)\\
 &\ll b\eta^{-1}\log(2/\eta).
\end{aligned}
$$

前两项含取整和最短时钟的全部费用。若将反函数先做成 $K$ 次的一个统一黑箱，再让每层反复调用它，会额外乘 $K$。这里利用 (2) 只需在每个外层概率试验中**另做一次** $h_k$ 的标志。

最后用 $2A=\mathbb E|p_s^+-p_s^-|+\mathbb E(p_s^--p_s^+)$。线性项用两个未放大的全局标志，各自概率至多 $\gamma$，用无偏时钟 $O(\sqrt\gamma/\epsilon)$ 次即可把差估到 $\epsilon/2$，失败概率至多 $1/12$。将 $Y$ 除以 $b^2$ 后与该差合并，常成功概率下总误差小于 $\epsilon$。独立重复取中位数得 (1)。同一证明直接给绝对值目标。对任意分段线性函数需单独检查折点与稀疏性。

## 4. 对莫比乌斯真表的具体推论

取[逐组真实地址式 (2) 至 (4)](MOBIUS-SPARSE-ADDRESSES.md)的 $z'$ 与 $\pi$。固定 $S$，$L=\log M$，$\gamma=c_S/L$，$\epsilon=\delta/(2 C_y J C_S L^2)$。对充分大偶数、$0<\delta\le1$，估计 $N_S=\sum_s(-T_s)_+$ 或 $\sum_s|T_s|$ 到误差 $\delta M$，充分的受控及逆 $\mu,\Lambda$ 调用总数为

$$
\boxed{\displaystyle
 O_S\left(\frac{L^{5/2}}{\delta}\log\frac{2L^2}{\delta}
                              \log\frac1\beta\right).}\tag{5}
$$

与[同期平均稀疏度的应用](MOBIUS-QUERY-COST.md)相比，固定精度和固定分组时少一个 $\log L$ 因子。该篇只要求平均稀疏度，并保留额外算术因子。下文说明倍长窗和增长的标签集要怎样另行计费。对照[反函数篇第 4 节](RARE-SIGNED-MEANS.md)，一般逐组稀疏问题在常成功率下仍有一个对数因子的上下界差。

## 5. 同一结论对倍长窗成立

取[倍长窗](DYADIC-SIGN-WINDOWS.md)的 $Y_j=\alpha_j\sum_{s\le j<2s} T_s$，其中 $\alpha_j=\log_2(1+1/j)$，$\mathcal D_2=\sum_j(-Y_j)_+$。写 $i(s)=\lfloor\log_2 s\rfloor$。按[平均稀疏度篇第 3 节](MOBIUS-QUERY-COST.md)先均匀取 $0,\ldots,J$ 中一层，再在该层均匀取 $j$。给定 $j$ 后均匀取 $1\le s\le j$。用[真实地址篇第 1 节](MOBIUS-SPARSE-ADDRESSES.md)未经除权的 $z_s$，非法地址置零。返回

$$
Z_j=[s\le j<2s]\,\frac{j\alpha_j}{3} 2^{i(j)-i(s)} z_s .
$$

有效层号差最多为 1，$j\alpha_j\le1/\log 2$，故 $|Z_j|\le1$。由组内期望公式
$\mathcal D_2=3(J+1)C_S M L^2\,\mathbb E_j(-\mathbb E(Z_j\mid j))_+$。这次以窗口为外层，**每个窗口**都满足

$$
\mathbb E(|Z_j|\mid j)
 \ll \frac1{j L}\sum_{s\le j}\frac{s}{\varphi(s)}
 \ll \frac1L .
$$

末步展开 $s/\varphi(s)=\sum_{a\mid s}\mu(a)^2/\varphi(a)$，用 $\sum_{a\ge1}\mu(a)^2/(a\varphi(a))<\infty$。所以固定 $S$ 时 (5) 也适用于 $\mathcal D_2$，不需对每个窗口单独估计。这里对 $s$ 的平均发生在**取负部以前**。

若 $\prod_{p\in S}p\le L^A$ 且 $A$ 固定，三种目标都可取查询上界

$$
O_A\left(\frac{C_S L^{5/2}}{\delta}
       \log\frac{2 C_S L^2}{\delta}\log\frac1\beta\right).
$$

因为真实地址篇式 (2) 中与 $S$ 有关的乘积除以原始归一化因子 $C_S$ 后为
$\prod_{p\in S}(1+1/(p(p-1)))=O(1)$，逐组和逐窗的稀疏常数都能取绝对常数。几何指数制备按实际标签数另付门数。这里保留 $C_S$，没有声称保留同期平均稀疏度篇的 $\sqrt{C_S\kappa_S}$。两条上界在共同适用时可取小。

**精度和解释。** 理想模型中各次实验相互独立。若用有限精度，先预留一半允许误差和失败率，再按全部电路总门数分配算子范数误差，保证最终输出事件概率的变化受控。最后数值相加的绝对舍入误差也需包含在预算中，例如对 $Y$ 用 $\sum_{k\le K,m<M_0}d_k W_m=O(K^2)$ 分配逐项精度。无需把有限精度读数假定为严格无偏。这里给调用次数，未计成端到端门数，未实现量子电路，也未证明逐点负质量满足猜想。
