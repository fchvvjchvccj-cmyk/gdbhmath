# 从固定阶碰撞到趋近一阶的碰撞

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-s)　·　[双边大筛与稀疏算术](../contents/2027-01-01.md#area-5)

2027-01-01 · [精确读数的信息量](SPARSE-ARITHMETIC-INFORMATION.md) · [普通点](SPARSE-ARITHMETIC-TYPICAL.md) · [集中与固定阶碰撞](SPARSE-ARITHMETIC-PROFILES.md)

## 1　结论

仍用[精确截断篇](SPARSE-ARITHMETIC-INFORMATION.md)的记号，$q(n)\ll1/n$，各类有效，强度之和 $R>0$。用全部坐标的最大范数。令 $N_{ir}=B_{ir}-d_{ir}1_d$，$\alpha_i$ 是在自由生成空间上能影响某一输出的最小次数。这里增加一项**统一下界**，即对每张有限表 $A$ 的状态 $x_A$，

$$
\max_j|\ell_j N_{i\alpha_i}x_A|
                  \ \ge\ c_0\exp(-C_0\sum_{(n,l)\in A}1/n)
                     \qquad\text{对所有 } i .                         \tag{M1}
$$

可以先做同一个固定可逆的逐坐标实仿射变换。允许有限个分支，设它们在同一数域中，共用标记概率和 $\alpha_i$，且各自满足 (M1)。例如[多个平移欧拉积之和](SPARSE-ARITHMETIC-WINDOWS.md)满足此条件，正偏导有统一正下界。$E_r$ 在 $r\ge2$ 时不满足，因为空表出发的一次命中没有影响。

写 $I_T(y)=-\log\mu(B(y,e^{-T}))$，$Y$ 按 $\mu$ 抽取，令

$$
D=\prod_i\alpha_i^{\rho_i},\qquad
            d_R=e^{-\gamma R}/\Gamma(1+R).
$$

以下为独立模型的纸面定理。当 $h=h(T)\to\infty$ 且 $h=o(T)$，有

$$
\boxed{\quad\Pr(I_T(Y)\le R\log T+h)\sim Dd_R(h/T)^R .\quad}         \tag{M2}
$$

当 $\theta=\theta(T)>0$，$\theta\to0$ 且 $\theta T\to\infty$，有

$$
\boxed{\quad
 \int \mu(B(y,e^{-T}))^\theta\,d\mu(y)
     \sim D e^{-\gamma R}\, T^{-R\theta}(\theta T)^{-R} .\quad}         \tag{M3}
$$

这正是[总篇 (12)](SPARSE-ARITHMETIC-PROFILES.md) 中 $q=1+\theta$ 随精度趋向一时的区间。固定 $q$ 定理本身不能直接令 $q$ 变化。$T^{-R\theta}$ 在 $\theta\log T$ 不趋于零时必须保留。

例如对 [Zkik 的 $S_H$](SPARSE-ARITHMETIC-WINDOWS.md)，$D=1,R=H$。若以 $T^{-H}e^{-h}$ 为局部质量门槛，达到它的样本比例为 $(1+o(1))e^{-\gamma H}(h/T)^H/H!$。全局峰值要用具体的有理重合来求，此处首项只需 $H$。这两个问题可由同一套分组同时处理。

## 2　多大的固定中心权重能留下多少总质量

记 $K=\lim_{x\to\infty}(\log x)^R\prod_{n\le x}(1-q(n))$，$w(A)=\prod_A q_i(n)/(1-q(n))$。用 $b(v)$ 表示所有有限命中表读数等于 $v$ 的权重之和，$b_H(v)$ 只收 $\log n\le H$ 的表。混合模型把每项乘分支概率后再相加。由 (M1)，任何仍允许至少一次任意参数命中的证书都会在一次变化中被打破，所以[总篇 (8)](SPARSE-ARITHMETIC-PROFILES.md)中 $s=R,\kappa=0$。单次最小可见次数为 $\alpha_i$，其余字受这些单次约束支配。即使有分母的低次项，低次 $B_{ir}$ 在输出行上仅等于 $d_{ir}$ 倍的恒等作用，可在任意字中删去。因此

$$
C(v)=KD\, b(v),\qquad
      \sup_v(b(v)-b_H(v))\ll e^{-H}(1+H)^R.                           \tag{M4}
$$

后界用[概率证明 (20)](SPARSE-ARITHMETIC-PROOF.md)，此时 $\sigma=1$，每个固定位置都不能放开。

我们先证

$$
\sum_{v:\ b(v)\ge e^{-h}} b(v)
                      \sim \frac{d_R}{K}h^R,\qquad h\to\infty.        \tag{M5}
$$

同一结果对 $b_H$ 一致成立，只要 $H\ge2h$，门槛也可乘任意固定正常数。证明时先取 $H=2h$。截断读数概率是 $\nu_H(\{v\})=b_H(v)\prod_{n\le e^H}(1-q(n))$。故条件 $b_H(v)\ge c e^{-h}$ 等价于 $J_H\le h+R\log H+O(1)$。[信息量定理 (I1) 和 (I3)](SPARSE-ARITHMETIC-INFORMATION.md)给出此事件概率趋于 $d_R/2^R$。若有有限混合，加入分支标签的精确信息量只多一个有界量。丢掉标签损失 $\ge u$ 的概率至多是分支数乘 $e^{-u}$，按每个读数的条件概率求和即可。故同一极限仍成立。除以跳过概率得到 $H=2h$ 的结论。

由 (M4)，每个中心从此之后增添的质量至多 $O(e^{-2h}(1+h)^R)$。最终达到门槛的中心在 $H=2h$ 时已至少达到一半门槛，数量至多 $O(e^h h^R)$。故新增总量是 $o(h^R)$。在 $H=2h$ 以原门槛及一半门槛夹逼，证明 (M5) 及一致版本。此处不能把未截断的全部 $b(v)$ 相加，该总和是无穷。

## 3　一个中段命中对重格的贡献

固定 $0<\eta<1/4$，令 $H=A(h+\log T)$，$A>2R+5$ 为固定常数，$H=o(T)$。定义两个空档事件 $E_\pm$，要求对每个 $i$ 都没有该类命中落在

$$
H<\log n\le (1\pm\eta)T/\alpha_i .
$$

给定 $E_\pm$ 并指定前缀读数 $v$ 的联合概率为

$$
(1+o(1))KD(1\pm\eta)^{-R} T^{-R} b_H(v).           \tag{M6}
$$

这里 $o(1)$ 是与 $v$ 无关的公共因子。将每个位置的禁用类别概率相加后取跳过概率，利用 (1) 及 $n>e^H$ 二次项的可和性即可。

记 $p_*=T^{-R}e^{-h}$。对任意固定倍数 $e^{-T}$ 边长的格盒 $Q$，

$$
\sup_Q\Pr(Y\in Q,\ E_-^c)\ll e^{-H}+e^{-c_\eta T}+e^{-2H}
                      =o\big(p_*(h/T)^R\big).                         \tag{M7}
$$

先去掉 $\sum_{\rm 命中}1/n>\delta H$ 的情形。这个和有任意固定正指数矩，故可使其概率 $O_\delta(e^{-2H})$。选中段某次命中改为跳过。对于给定的背景 $x'$，由 (M1) 和[展开 (T4)](SPARSE-ARITHMETIC-TYPICAL.md)，可选一行，其参数为 $1/n$ 时，作为实变量 $n$ 的导数绝对值在整个候选区间内至少

$$
c e^{-C\delta H} n^{-1-\alpha_i}.
$$

因为 $\|x'\|\le e^{C\delta H}$，取固定 $\delta$ 充分小，$n>e^H$ 时高次项相对可忽略。对无限背景，(M1) 由有限截断取极限仍成立。该行单调。在 $N<n\le 2N$ 中可落入目标盒的整数至多 $O(1+e^{-T+C\delta H}N^{1+\alpha_i})$，每点的重插赔率 $O(1/N)$。分段求和直到 $(1-\eta)T/\alpha_i$ 的对数高度，给出 (M7)。这一步允许读数间距小于格宽，故能一直处理到几乎完整的可见尺度。

对 $E_\pm$ 上的尾部，除去指数小的总概率，读数与前缀相差至多 $\exp(-(1\pm\eta-\eta/2)T)$。确实，在 $W$ 上第 $i$ 类一次改变的每行大小至多 $C\|x\| n^{-\alpha_i}$。用逐次相减，所有状态范数受 $\exp(C\sum 1/n)$ 控制。将此范数限制到 $e^{\eta T/4}$，例外指数小。余下的 $\sum n^{-\alpha_i}$ 期望按每类的下限估计为 $O(e^{-(1\pm\eta)T})$，Markov 不等式给出断言。

## 4　由计数推出局部质量分布

**下界。** 在 $E_+$ 上，保留 $b_H(v)\ge C_1 e^{-h}$ 的中心，取 $C_1$ 充分大。(M6) 表明每份质量至少 $2p_*$。除去第 3 节中指数小的总例外，每份都在以 $v$ 为中心半径 $e^{-T}/3$ 的球内。故这些样本各自的球质量至少 $p_*$。由 (M5) 和 (M6) 得下界

$$
(1-o(1))D d_R(1+\eta)^{-R}(h/T)^R .
$$

**上界。** 在边长 $e^{-T}$ 的格盒中，球质量至少 $p_*$ 的点只能落在至多 $O(1/p_*)$ 个格内，因为某邻格必须至少有常数乘 $p_*$ 的质量。由 (M7)，所有这些点中 $E_-^c$ 的部分合计为 $o((h/T)^R)$。

把 $E_-$ 上的样本分为正常和例外两部分。除上述尾部误差外，再去掉 $Z_H>\sqrt{HT}$ 的前缀。[指数矩 (I2)](SPARSE-ARITHMETIC-INFORMATION.md)和 $E_-$ 对前缀的独立性说明，这一部分概率至多

$$
O\big((H/T)^R e^{-\sqrt{T/H}}\big)=o((h/T)^R).
$$

若 $h\ge\log T$，则 $H/h$ 有界。否则 $H=O(\log T)$，指数节省也足够。记全部这些例外构成的子测度为 $r_T$，$\|r_T\|=o((h/T)^R)$。

正常部分中，两个不同前缀读数至少相距 $\exp(-O(\sqrt{HT}))$，由[代数高度分离](SPARSE-ARITHMETIC-PROOF.md)即得。因为 $\sqrt{HT}=o(T)$，任一格连同其紧邻诸格内，正常样本至多对应一个中心。若该中心 $b_H(v)<c_1 e^{-h}$，由 (M6) 其全部正常质量小于 $p_*/4$，取 $c_1$ 充分小。于是其中一个点的球若有至少 $p_*$ 的质量，其邻格合计必有至少 $p_*/2$ 的 $r_T$ 质量，因为 (M7) 的每格贡献已是 $o(p_*)$。这些格的正常质量合计为 $O(\|r_T\|)$，对邻格求和时重叠有界。

故只需保留 $b_H(v)\ge c_1 e^{-h}$ 的中心。再用 (M5)、(M6) 得上界

$$
(1+o(1))D d_R(1-\eta)^{-R}(h/T)^R .
$$

让 $\eta\downarrow0$ 即得 (M2)。把例外单列是为了允许 $h$ 比 $\log T$ 小得多。

## 5　积分和两个极限

令 $U_T=I_T-R\log T$，由[最大区间公式 (9)](SPARSE-ARITHMETIC-PROFILES.md)知 $U_T\ge-C$。一致于 $u\ge0$，

$$
\Pr(U_T\le u)\ll((1+u)/T)^R.                   \tag{M8}
$$

若 $u$ 有界，由[二阶碰撞 (12)](SPARSE-ARITHMETIC-PROFILES.md)和 Markov 不等式给出 $O(T^{-R}e^u)$。若 $u/T$ 有正下界则显然。余下一切可能使比值无界的子列均违反 (M2)，故一致界成立。

分部积分，或直接用 $e^{-\theta U_T}=\int_{U_T}^\infty\theta e^{-\theta v}dv$，得

$$
\mathbb E e^{-\theta U_T}=\int_{-C\theta}^\infty
                          e^{-u}\Pr(U_T\le u/\theta)\,du.
$$

对固定 $u>0$，(M2) 给出概率等价于 $D d_R (u/(\theta T))^R$。(M8) 给出乘 $(\theta T)^R$ 后的可积控制，负半段趋零。故极限系数是 $D d_R\Gamma(1+R)=D e^{-\gamma R}$。恢复 $T^{-R\theta}$ 即得 (M3)。

另对[固定阶公式 (12)](SPARSE-ARITHMETIC-PROFILES.md)中的常数，由 (M4)、(M5) 及完全相同的积分得到

$$
\lim_{\theta\downarrow0}
                 \theta^R\sum_v C(v)^{1+\theta}=D e^{-\gamma R}.      \tag{M9}
$$

确切地说，按 $-\log C(v)$ 统计权重 $C(v)$ 的累积函数在 $h\to\infty$ 时等价于 $D d_R h^R$，下端有界。这样两种极限给出的常数吻合。本文没有把 $\theta T=O(1)$ 的情形包括进来，也没有从 (M3) 推断无限乘积在精度 $e^{-T}$ 下的 Shannon 信息维数。
