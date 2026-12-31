# 在短窗口中猜莫比乌斯符号，量子编码要携带多少行号信息

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-r)　·　[09　短窗口的平均抵消](../INDEX.md#t09)

2026-12-17 · [数学资产库](../MATH-ASSETS.md) · [混合态的连续谱权重](MIXED-STATE-CUTOFF.md) · [向量反射平方和](SHORT-REFLECTION-BOXES.md) · [真实逐格质量](MOBIUS-CELL-MASS.md) · [符号与负谱](QUANTUM-SIGN-LOSS.md)

**结论。** 在每个长度至少 $X^{1/3+\epsilon}$ 的目标窗口中，预设一套行号编码，允许看过目标 $M$ 后再选任意测量。若编码在实际抽样先验下的 Holevo 信息为 $O(\log\log X)$，则取得固定正判别优势的偶数至多占任意预先指定的负对数幂比例。编码可为非对易混合态，环境维数任意。以下给出精确量词和纸面证明。

## 1. 抽什么，何时知道目标

令 $L=\log X$，$\mathcal J\subset[X,2X]$ 为 $H\ge X^{1/3+\epsilon}$ 个连续整数。窗口内各目标共用预先选定的有限维行态 $\rho_r$，$2\le r\le R_*=\lceil(2X)^{2/3}\rceil$，编码规则允许依赖 $X,\mathcal J$。给定一个公开的偶数 $M\in\mathcal J$，在 $r\ge2,\ d^3>M,\ rd<M$ 上按以下质量抽一对经典整数，

$$
w_{r,d}=\mu^2(d)(\log r)\Lambda(M-rd),\qquad
W_M=\sum_{r,d}w_{r,d},\qquad
p_{M,r}=\frac{\sum_d w_{r,d}}{W_M}.
$$

要猜 $B=\mu(d)\in\{-1,1\}$，只交出 $\rho_r$。允许测量使用 $M$、先验和全部已知数学信息。不能额外交出抽中的 $r,d$ 或制备过程的环境，除非它们本来就包含在所计的 $\rho_r$ 内。

令 $F_r(M)=\log r\sum_{d^3>M,\,rd<M}\mu(d)\Lambda(M-rd)$。两种符号的带先验态之差为 $\Delta_M=W_M^{-1}\sum_r F_r(M)\rho_r$。由[符号判别公式](QUANTUM-SIGN-LOSS.md)，最优成功率为

$$
p_{\rm succ}(M)=\tfrac12(1+\|\Delta_M\|_1).
\tag{1}
$$

这是猜中本次抽样符号的概率，比较基准是公平猜测。若两符号先验不等，最佳固定猜法也受 (1) 控制。

## 2. 两层估计

**第一层只计维数。** 对任意固定 $A,J>0$，除 $O(HL^{-J})$ 个目标外，

$$
\left\|\sum_r F_r(M)\rho_r\right\|_{\rm HS}\ll X L^{-A}.
\tag{2}
$$

这是[盒估计式 (1)](SHORT-REFLECTION-BOXES.md)取 $\eta=1/4$、标签 $d$、向量 $v_r=\log r\,\rho_r$ 的推论。未定义的行用零向量补齐。$\|\rho_r\|_{\rm HS}\le1$，端点 $d^3>M$ 可依赖 $M$。对维数 $D\le L^C$，迹范数至多为二范数的 $\sqrt D$ 倍。因此任意固定对数精度都可以保留。甚至对好目标上任意秩至多 $L^C$ 的投影，未归一化的带符号读数也为 $O_A(X/L^A)$。

**第二层计实际信息。** 用自然对数，记

$$
\bar\rho_M=\sum_r p_{M,r}\rho_r,\qquad
\chi_M=S(\bar\rho_M)-\sum_r p_{M,r}S(\rho_r).
$$

对任意固定 $K,A,J>0$，令 $k=\lceil K\log L\rceil$。除 $O_{\epsilon,K,A,J}(HL^{-J})$ 个目标外，

$$
\boxed{\displaystyle
2p_{\rm succ}(M)-1
\le O_{\epsilon,K,A,J}(L^{-A})
+\frac{\chi_M+\log(C_0(1+\log L))}{k}.}
\tag{3}
$$

第二项的常数 $C_0$ 由下节选取，与 $K$ 和编码维数无关。此处 $\log L=\log\log X$，$\log\log L=\log\log\log X$。

## 3. 把真实先验同一张固定先验比较

由[逐格主项式 (1)](MOBIUS-CELL-MASS.md)取空素集，$W_M\gg XL^2/(1+\log L)$，对每个充分大的偶数成立。由[逐列素数幂上界](MOBIUS-SPARSE-ADDRESSES.md)，有贡献的行满足

$$
\sum_d w_{r,d}\ll X(\log r)/\varphi(r).
$$

取固定先验 $\nu_r=(\log r)/(\varphi(r)Z)$，$Z=\sum_{2\le r\le R_*}(\log r)/\varphi(r)\ll L^2$。末式由 $r/\varphi(r)=\sum_{a\mid r}\mu^2(a)/\varphi(a)$ 展开。于是

$$
p_{M,r}\le C_0(1+\log L)\nu_r .
$$

所有允许的 $M$ 共用参照 $\sigma=\sum\nu_r\rho_r$，用[混合态篇式 (3)](MIXED-STATE-CUTOFF.md)，有

$$
\sum_r p_{M,r}D(\rho_r\Vert\sigma)
\le \chi_M+\log(C_0(1+\log L)).
$$

在该篇式 (1) 取 $a_r=F_r(M)/W_M$，显然 $|a_r|\le p_{M,r}$。取 $b=e^{k+1}$，则 $\beta_b\ge k$。所得一张矩阵表 $U_r$ 事先固定，二范数 $\ll e^{k/2}\ll L^{K/2}$。将各行乘 $\log r$ 作为[向量盒估计](SHORT-REFLECTION-BOXES.md)的输入，按所需精度先取足够大的对数节省，再用 Markov 不等式。除以 $W_M$，得到

$$
\left\|\sum_r a_r U_r\right\|_{\rm HS}
\ll L^{-A}.
$$

这就证明了 (3)。关键在于先验参照和谱权重都能在揭晓 $M$ 前制成，最后的解码测量依然可依赖 $M$。

## 4. 可以怎样使用，不能怎样反推

- 给定常数 $C,\delta,J>0$，先选 $K>(C+1)/\delta$。由 (3)，同时满足 $\chi_M\le C\log L$ 与 $p_{\rm succ}\ge1/2+\delta$ 的偶数至多 $O_{\epsilon,C,\delta,J}(HL^{-J})$ 个。允许一份纯态、混合态、经典随机标签或同一行的多份联合寄存器，计算的是实际交出的整个态。只计各寄存器边际有可能漏掉关联中的信息。
- 若能在至少 $H/L^B$ 个不同偶数上都取得上述固定优势，则取 $J>B$ 后，其中除了比例趋零的目标以外，$\chi_M>C\log L$。任意固定 $C$ 均可，所需大数起点可依赖 $C$。这一结论没有给出单个指定偶数的下界。
- 对每套预设编码分别取例外集。可同时覆盖预先列出的固定对数幂套方案，不能允许编码者看过目标后再任意选择整张表。特别是若允许事后定制，两个正交标签就能编码 $\operatorname{sgn}F_r(M)$，达到只看行号时的最优值 $\sum_r|F_r(M)|/W_M$。
- 原强猜想要求 $\sum_r|F_r(M)|=o(M)$。以本篇的 $W_M$ 归一化，达到这个精度比排除固定正优势更严格。式 (3) 的低信息结论没有给出强猜想，式 (2) 的任意对数节省也只适用于预设低维编码等受限观察。
