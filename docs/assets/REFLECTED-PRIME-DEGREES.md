# 平均控制 $M=ab+p$ 中每个因子可选的素数端点

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-r)　·　[23　真实端点的最大歧义](../INDEX.md#t23)

2026-12-16 · [数学资产库](../MATH-ASSETS.md) · [平衡分配](REFLECTED-FACTOR-FLOWS.md) · [真实端点下的结论](PRIME-ENDPOINT-RESOLUTION.md)

**要解决的问题。** 只知道有很多 $M=ab+p$ 还不能把半素数排成链。必须知道对固定 $M$，在一整段 $a$ 上，哪些 $a$ 能找到足够多的 $b$ 使 $p=M-ab$ 为素数。下面证明除去很少的偶数后，几乎每个 $a$ 的带权选择数都接近同一个主项。$a,b$ 也可以各自为指定区间中若干个素数的乘积。

**依据。** [半素数双线性换序](https://github.com/CGandGameEngineLearner/goldbach-proofs/blob/c6a5a42cd0b842eec733443a0beacaa839792dba/lean/Conjectures/Goldbach/ExploreSemiprimeStripBilinearSwitchingIdentity.lean)把补数改写为乘积。[Type II 间距引理](https://github.com/CGandGameEngineLearner/goldbach-proofs/blob/c6a5a42cd0b842eec733443a0beacaa839792dba/lean/Conjectures/Goldbach/TypeIiSpacingBound.lean)中的几何级数上界与[有限 Parseval 公式](https://github.com/CGandGameEngineLearner/goldbach-proofs/blob/c6a5a42cd0b842eec733443a0beacaa839792dba/lean/Conjectures/Goldbach/AlmostAllExceptionDensity.lean#L9-L17)可用来同时平均乘数和目标。下文的组合与推广是纸面证明，未作 Lean 核验。

## 1. 统一表述

在 $X\le M\le 2X$ 取偶数，$L=\log X$。固定 $c>0$、$B>0$ 和正整数 $r_0$。一个集合 $I$ 由 $r\le r_0$ 个素数区间组成，每段位于 $[Y_i,2Y_i]$、长度至少为 $Y_i L^{-B}$，$Y_i\ge X^c$。其元素 $a$ 是每段各选一个素数所得的有标号元组，数值为它们的乘积。写

$$
A=\prod_iY_i,\qquad m_I(a)=\prod_i\log p_i,\qquad
V_I=\prod_i\operatorname{length}(I_i),\qquad
Z_I=\sum_{a\in I}m_I(a),\qquad \pi_I(a)=m_I(a)/Z_I .
$$

集合 $J$ 的乘积记为 $b$，尺度记为 $Y$。两侧都至少有一个坐标。要求两个实区间盒的**全部**乘积满足

$$
M/2\le ab\le M-XL^{-B}.
\tag{1}
$$

记 $w(n)=(\log n)\mathbf1_{n\in\mathbb P}$，非正整数处取零。令

$$
\mathfrak S(M)=2\prod_{\ell>2}\left(1-\frac1{(\ell-1)^2}\right)
\prod_{\substack{\ell\mid M\\\ell>2}}\frac{\ell-1}{\ell-2},
\qquad
W(M)=\prod_{\ell\mid M}(1-1/\ell)^{-1},
$$

其中乘积均按素数。比较每个局部因子即有 $\mathfrak S(M)\asymp W(M)$，特别是一致有正下界。

**加权度数引理。** 任取固定 $H,R>0$，除至多 $O(XL^{-R})$ 个偶数 $M$ 外，下式同时适用于所有上述盒子，

$$
\boxed{\displaystyle
\sum_{a\in I}\pi_I(a)
\left|\frac{\sum_{b\in J}m_J(b)w(M-ab)}{\mathfrak S(M) Z_J}-1\right|
\ll L^{-H}.}
\tag{2}
$$

同一个好目标也可以交换两侧。所有隐含常数允许依赖上述固定参数。因子区间可以在看过 $M$ 后选择，任意删掉某些素数则不在本引理范围内。另有 $G(M)\gg W(M)X/L^2$，其中 $G$ 计无序素数分拆。这最后一条只用来提供足量的真素数行，证明见第 5 节。

## 2. 小弧先平均乘数

先固定两个盒子，只对满足 (1) 的 $M$ 要求结论。$AY\asymp X$。写 $e(t)=\exp(2\pi it)$，取 $Q=L^C$，$C$ 为足够大的固定数。大弧取所有既约 $u/d$，$d\le Q$，半径一律 $Q/X$，按圆周理解。这些弧最终两两不交。小弧记为 $\mathfrak m$。令

$$
S(t)=\sum_{p\le3X,\ p\ {\rm prime}}\log p\,e(pt),\qquad
T_a(t)=\sum_{b\in J}m_J(b)e(abt).
$$

度数是 $S T_a$ 的第 $M$ 个傅里叶系数。把同值 $b$ 合并，每个系数为 $O_{r_0}(L^{r_0})$，因为给定乘积最多有 $r_0!$ 个排列。$a$ 的重数也有同样的常数上界。先把非负平方和放宽到全部同尺度整数 $n$，再按两项的差 $h$ 展开。几何级数给出

$$
\sum_{a\in I}|T_a(t)|^2\ll
L^{2r_0}\left(AY+Y\sum_{1\le h\le C_1Y}
\min(A,\|ht\|^{-1})\right).
\tag{3}
$$

$\|x\|$ 是到最近整数的距离，$C_1$ 只依赖 $r_0$。放宽到全部整数的步骤需要在展开平方之前做。

对 $t\in\mathfrak m$，Dirichlet 逼近给出 $Q<d\le\lceil X/Q\rceil$ 及既约 $u/d$，使 $|t-u/d|\le d^{-2}$。确实，按 $\lceil X/Q\rceil$ 逼近时误差至多 $Q/(Xd)$，故小分母已经被排除。把 $h$ 分成长至多 $\lfloor d/2\rfloor$ 的段，每段内不同 $ht$ 在圆上距离至少 $1/(2d)$。按到整数的距离排队，每段至多贡献 $O(A+d\log(2d))$。所以 (3) 的右边至多为

$$
O\left(AY^2 L^{2r_0+1}
\left(\frac1Y+\frac1d+\frac1A+\frac d{AY}\right)\right).
$$

由于 $A,Y\ge X^c$，增大 $C$ 可任意节省固定对数幂。由 Bessel 不等式和 $\int_0^1|S|^2\ll XL^2$，对任意预定的 $T>0$ 可得

$$
\sum_{X\le M\le2X}\sum_{a\in I}
\left|\int_{\mathfrak m}S(t)T_a(t)e(-Mt)\,dt\right|^2
\ll XAY^2 L^{-T}.
\tag{4}
$$

这里利用了乘数方向的额外平均。对单个指定的 $a$ 没有从 (4) 得到同样强的界。

## 3. 大弧主项不依赖具体的乘数

写 $t=u/d+\beta$，$|\beta|\le Q/X$。$a$ 的素因子均大于 $Q$，故 $(a,d)=1$。由 [Siegel–Walfisz 定理，Kumchev 讲义定理 2](https://tigerweb.towson.edu/akumchev/distributionofprimesnotes.pdf#page=10)，分剩余类后作部分求和，有

$$
\begin{aligned}
S(t)&=\frac{\mu(d)}{\varphi(d)}\int_0^{3X}e(\beta y)\,dy+O(XL^{-T'}),\\
T_a(t)&=\frac{\mu(d)}{\varphi(d)}
\int_{\prod J_i}e(a\beta y_1\cdots y_s)\,d\boldsymbol y+
O(YL^{-T'}).
\end{aligned}
\tag{5}
$$

对固定 $C$ 可任取 $T'$。第一式的非互素素数只来自 $d$ 的素因子，低于 $\sqrt X$ 的初段也可并入误差。第二式逐坐标替换时，固定其他坐标，单变量相位总变差为 $O(Q)$。对每个坐标用一次定理，固定次数的对数损失由误差吸收。各坐标的互素类乘积仍均匀分布在单位群中，乘以 $a$ 或 $u$ 是置换，故平均相位为 $\mu(d)/\varphi(d)$，只出现一次。相同论证给出 $Z_I=V_I(1+O(L^{-T'}))$，$Z_J$ 同理。

连续主项中第一个积分为 $O(\min(X,1/|\beta|))$，第二个固定其余坐标后对一维积分，得 $O(Y\min(1,1/(X|\beta|)))$。因此把 $\beta$ 扩到全实轴的误差至多 $O(Y/Q)$。由傅里叶反演，全轴积分等于 $V_J$，因为 $M-a\prod y_i$ 总在 $(0,3X)$ 内，远离两个端点。

令 $c_d(M)=\sum_{u\bmod d,\ (u,d)=1} e(-Mu/d)$。主项乘数为 $\sum_{d\le Q}\mu(d)^2 c_d(M)/\varphi(d)^2$。对平方自由 $d$，由中国剩余定理，$|c_d(M)|\le (d,M)$，且局部值在 $\ell\mid M$ 时等于 $\ell-1$，否则为 $-1$。全和的欧拉乘积就是 $\mathfrak S(M)$。又

$$
\sum_{M\le2X}(d,M)
=\sum_{h\mid d}\varphi(h)\lfloor2X/h\rfloor\le 2X\tau(d).
$$

所以截断尾部的绝对值对 $M$ 的平均为 $O(Q^{-1/2})$，用 $\sum_d d^{1/2}\tau(d)/\varphi(d)^2<\infty$ 即可，后者由欧拉乘积的素数项 $O(\ell^{-3/2})$ 得到。取全段绝对系数和的平均同样为 $O(1)$。这同时控制了上段延长积分的误差。式 (5) 的误差累加至多另损失固定个 $Q$ 的幂，先定 $C$ 再选 $T'$ 即可。

## 4. 从均方到同一个好目标

给定任意大 $T_1$，由 (4) 取充分大的 $T$，柯西不等式给出小弧绝对误差在 $M,a$ 上的总和 $\ll XAYL^{-T_1}$。上节的大弧误差满足同一估计。除以 $Z_I Z_J$，并用 $m_I(a)\ll L^{r_0}$、$Z_I\gg A L^{-Br_0}$ 和 $Z_J\gg Y L^{-Br_0}$，可给 (2) 左侧在 $M$ 上的平均任意固定的对数节省。用 Markov 不等式先得固定盒子的结论。

要对所有区间同时成立，取相邻点比 $1+L^{-P}$ 的网格覆盖 $[X^c/2,4X]$。先以 $B,H,r_0$ 为准选 $P$ 足够大，再为所有网格盒子预留并集所需的对数节省。网格点个数为 $O(L^{P+1})$，盒子数也只有固定对数幂。对端点内缩和外扩后的盒子使用上面的证明，只需 $c,B$ 分别放宽为 $c/2,B+2$，并允许乘积下界放宽到 $M/3$。上界因 (1) 留有余量，外扩后仍小于 $M$。

对 $J$ 用内、外网格盒夹住非负的度数，归一化质量相差 $O(L^{B-P})$。对 $I$ 的非负绝对误差和只需放宽至外网格盒。这样得到真正对所有盒子统一的 (2)，也允许开闭端点任意选取。该方法先增加网格精度，再增加小弧和大弧的对数节省，参数选择没有循环。

## 5. 可用于补足集合大小的真素数行

在同一批好目标上，还可以要求 $G(M)\gg \mathfrak S(M)X/L^2$。为明确保留局部因子，这里把标准二元圆法的最后一步写出。可对照 [Bhowmik–Grimmelt 定理 4.3 的证明](https://arxiv.org/pdf/2607.27282#page=17)。

用 $S(t)^2$ 代替 $S(t)T_a(t)$。大弧由 (5) 第一式及同一尾和估计，得到主项 $M\mathfrak S(M)$。因 $X\le M\le2X$，两个 $[0,3X]$ 区间在和为 $M$ 的截面长度为 $M$。在小弧使用[项目固定版本中的 Vinogradov 对数节省定理](https://github.com/CGandGameEngineLearner/goldbach-proofs/blob/c6a5a42cd0b842eec733443a0beacaa839792dba/lean/Conjectures/Goldbach/VinogradovPolylogMinorSaving.lean)，对任意固定 $T$ 增大 $C$，使其 $n=3X$ 时的大弧被这里的大弧覆盖，得到 $\sup_{\mathfrak m}|S|\ll X L^{-T}$，这里可取 $X$ 为整数。故小弧系数平方和至多为

$$
\int_{\mathfrak m}|S|^4\le\sup_{\mathfrak m}|S|^2\int_0^1|S|^2\ll X^3L^{2-2T}.
$$

再删去 $O_R(XL^{-R})$ 个目标后，带权有序分拆数至少为 $M\mathfrak S(M)/2$。每个无序分拆贡献不超过 $2\log^2(3X)$，即得所需结论。这里 $S$ 直接取真素数，不含高次素数幂。

**界限。** (2) 使用了对 $M$ 的均方估计。它对每个好 $M$ 统一，并没有控制任何一个预先指定的坏 $M$。以下各篇的真实端点构造都保留这一例外集。
