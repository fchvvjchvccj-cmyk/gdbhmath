# C0007　跨仓库复核与两种逐偶数判据

整理　**Le Cao**　·　[首页](../../README.md) · [总索引](../README.md) · [素数分拆、量子方法与筛法](../contents/research-quantum.md)

2026-12-20 · [猜想档案](../conjectures/C0007.md) · [第二十二轮](C0007-R22-REVIEW.md) · [上次的重复命中权](C0007-386.md) · 有限核验

**结论**　固定 $0.49$ 截点，将重复命中权换成 Rosser 下筛第一次失败的余项，整数参照从约 $14780.23$ 降到渐近上界 $16.651$。可把充分条件写成真素数端保留该权整数参照的 $94.72\%$，允许归一化的 $o(1)$ 误差。这个保留率没有证明。另一个判据把刘维尔和与低段偏差联立，给出需要控制的具体组合。两条都用同一份真实配对信息，不能把其常数相加。

## 1　哪些仓库能提供输入

查了本地研究笔记、[项目主仓](https://github.com/CGandGameEngineLearner/goldbach-proofs/blob/f4f4a470852636753212dc4012a21667b3eeb4d5/research/ROADMAP.md)的路线及题面和其他公开仓库。以下以原始声明或证明段落为准。各项目完成状态不同，未在本地重编外部 Lean。

| 材料 | 可取走的做法 | 适用边界 |
| --- | --- | --- |
| 主仓[五次根筛选](https://github.com/CGandGameEngineLearner/goldbach-proofs/blob/f4f4a470852636753212dc4012a21667b3eeb4d5/research/rough-reflected-primes.md)与 [RoughFifthMass](https://github.com/CGandGameEngineLearner/goldbach-proofs/blob/f4f4a470852636753212dc4012a21667b3eeb4d5/lean/Conjectures/Goldbach/RoughFifthMass.lean#L45425-L45427) | 先以素因子个数分类，再控制奇偶和。中央三分区间内已写出粗糙总量下界证明 | 候选集仍含三、四因子。主仓的窗口与本地 $I$ 不同，未将两者的常数混用 |
| 主仓[三因子分区任务](https://github.com/CGandGameEngineLearner/goldbach-proofs/blob/f4f4a470852636753212dc4012a21667b3eeb4d5/research/problems/goldbach/routes/rough-fifth-parity/tasks/L-goldbach-blue-rough-fifth-balanced-product-switch.json)、[第 8251 号讨论](https://github.com/CGandGameEngineLearner/goldbach-proofs/discussions/8251)及[独立研究稿](https://gist.github.com/eugenewang5425/cf0741f5bf557f5db2692f44aef13868) | 把最小两因子之积超过平方根的区域再按最小因子是否越过四次根划分。匹配正负出现时保留同一补数 | 题面中的 $6/5$ 是目标。研究稿给出的素数与半素数合计下界尚未分离出素数项 |
| [Nero-17 的一次换筛](https://github.com/Nero-17/goldbach-below-two/blob/42aa1e5976dce65dc63631490c0f67958089c104/lean/GoldbachBelowTwo/Sieve/OneStepSwitching.lean#L17-L47)与 [subfish-zhou 的双筛](https://github.com/subfish-zhou/goldbach-lean/blob/9d4c3a4010d42aedd9e7231bf94386019cfffccc/research/wu2008/README.md) | 指定一个素因子，分开处理该因子和余商。回到同一个整数后再计重复 | 第一份源码该处的目标允许三个素因子。其[另一入口](https://github.com/Nero-17/goldbach-below-two/blob/42aa1e5976dce65dc63631490c0f67958089c104/lean/GoldbachBelowTwo/Main/SignedThresholdPos.lean)还列有显式解析前提。第二份允许两个素因子 |
| [Visio-Vanitas 的奇偶不等式](https://github.com/Visio-Vanitas/goldbach-sieve-parity-toolkit/blob/45d84ca2e8d1cbf91c205cdf0f42d087002edae4/lean/SieveParity/WeightedSieveDualsAndRoughChowla.lean#L253-L287) | 对同一补数同时计小因子与刘维尔符号，见 §4 | 原权取按 $\log q$ 归一的五次根门。本文换了筛限和端点，重新逐行证明 |
| [Goldbach-Proofs 的逐目标关联](https://github.com/Goldbach-Proofs/binary-goldbach-chowla/blob/ed8973cdab5372e520a9be0f301d96791eddc615/Conjectures/Goldbach/KcTargetThm15TwoLiouvilleAllN.lean#L1526-L1535)与 [Visio 的素数、粗糙数双线性估计](https://github.com/Visio-Vanitas/goldbach-sieve-parity-toolkit/blob/45d84ca2e8d1cbf91c205cdf0f42d087002edae4/lean/ZArith/EndToEndGRH.lean#L37-L51) | 前者给每个和值的 $\sum\lambda(n)\lambda(M-n)=o(M)$。后者在明示的 Dirichlet GRH 前提下对 $\mu(m)\lambda(M-mp)$ 求和，其中 $p$ 为素数 | 前者全整数求和。后者还有 $m>W^2$、$m$ 的粗糙性及素数窗口，不能取 $m=1$。两者都没有 §4 的素数采样 |
| [NappuHidda 的移动窄带](https://github.com/OurGoldbachProofs/NappuHidda-fq-goldbach-tools/blob/0551e43044eb4e90d21ec34bc4bc55a1e0b20572/03-z-mobius-ap-anatomical-l2/main.tex#L103-L117)、[边界说明](https://github.com/OurGoldbachProofs/NappuHidda-fq-goldbach-tools/blob/0551e43044eb4e90d21ec34bc4bc55a1e0b20572/03-z-mobius-ap-anatomical-l2/main.tex#L162-L169) | 在固定余类上研究带 $\mu(d)$ 的等差数列误差 | 窄带对数宽为 $O((\log M)^\beta)$，$\beta<1-\log 2$。从 $M^{.50}$ 到 $M^{.51}$ 的宽为 $.01\log M$，且添加两个素因子和余商为素的限制会改变权 |
| [OurGoldbachProofs 的双粗糙数 Elliott 估计](https://github.com/OurGoldbachProofs/anon-manuscript/blob/00255403d54522aa41504ee15499d77c47e9b096/00-all-scales-eps-elliott/README.md#L48-L71) | 检查乘性权加粗糙限制后的适用参数 | 原文为 $n,n+h$，有小位移及筛限条件，不能把 $h$ 换成随 $n$ 变化的 $M-2n$ |

以下推导是本项目对已有方法的组合。§2–3 以[第十四轮 (5)–(6)](C0007-R14-COVER.md)和[第二十轮 (3)](C0007-R20-INTEGER.md)为基础，使用经典线性筛及半水平以内的分布定理。§4 另用[第二十二轮 (22.5)–(22.8)](C0007-R22-AUDIT.md)的输入。本文没有将外部仓库的待证命题当作定理。

## 2　把首次命中以前能算的部分扣掉

按[上篇 §2](C0007-386.md)，$M$ 为充分大偶数，$L=\log M$，$I=[M/4,3M/4]\cap\mathbb Z$，$N=|I|$，$q=M-n$，$p_n$ 为素性指示。$\mathfrak S$ 为哥德巴赫奇异级数，$U=\mathfrak S N/L^2$，$X=UL$，$g=\sum_{n\in I}p_np_{M-n}/U$。取 $Z_1=\exp(L^{.9}/(4\lceil(\log L)^2\rceil))$，$\mathcal Q=\{q\in I:P^-(q)>Z_1\}$。对任意实权记

$$
\Phi(w)=\frac L N\sum_{q\in\mathcal Q}w(q),\quad
 \Psi(w)=\frac1X\sum_{q\in\mathcal Q}w(q)p_{M-q}\log(M-q),\quad
 \mathcal D(w)=\Psi(w)-\Phi(w).
$$

固定 $\delta=.4999$，$D=\lfloor M^\delta\rfloor+1/2$，$b=.48$ 或 $.49$，$z=M^b$，$R_b(q)=[P^-(q)>z]$。定义 Rosser 下权和 $A^-(D,z;q)$。对 $q$ 的不同素因子中不超过 $z$ 的那些，取所有严格递减的子列 $p_1>\cdots>p_k$。空列贡献 1。非空列只有通过以下各项检查时才贡献 $(-1)^k$，

$$
(p_1\cdots p_{i-1})p_i^3<D \qquad (i\le k,\ i\text{ 为偶数}).
$$

记

$$
W_b(q)=R_b(q)-A^-(D,z;q). \tag{1}
$$

**逐位置的意义。** 在完整容斥中，将删去的项按第一次失败的偶数位所对应的前缀分组。其后的素因子可以任取，故后面仍有可选因子时，交错和为零。余下的每个前缀以 $P^-(q)$ 结束，贡献 $+1$。因此 $W_b$ 是非负整数。这里去重的是素因子，允许 $q$ 有平方因子。$W_b>0$ 要求至少两个不同的筛内素因子。由 $z^2<M/4$，素数、半素数和素数幂的权都为零。若 $P^-(q)^4\ge D$，所有长度二的前缀都立刻失败，权等于命中个数减一的正部。

**模数与中心化。** 尽管 $z>\sqrt D$，保留的单因子小于 $D$。长度为偶数时用末位限制，奇数且不小于三时在倒数第二位使用限制，并用 $p_k<p_{k-1}$。每项所对应的模数都小于 $D$，同一模数只有一种递减排列。这一步自行检查支撑，不在 $s<2$ 时套下筛的正主项。

在 $\mathcal Q$ 上只剩所有素因子都大于 $Z_1$ 的模数。按[上篇 §3 的整列论证](C0007-386.md)，小素数容斥后实际模数的指数至多 $.4999+(1/4+o(1))L^{-.1}<1/2$，最终有固定幂余量。大小两段分解唯一，系数绝对值至多一。非单位类、主积比及高次素数幂按该节处理。[最大型 Bombieri–Vinogradov 定理](https://personal.science.psu.edu/rcv4/Bombieri.pdf#page=3)于是给出

$$
\mathcal D(A^-(D,z;\cdot))=o(1),\qquad
 \boxed{\mathcal D(W_b)=\mathcal D(R_b)+o(1).} \tag{2}
$$

这里 $\mathcal D$ 的求和范围始终是 $\mathcal Q$，不能直接改成全体整数。式 (2) 也说明，把参照做小并没有自动获得新的绝对误差估计。

## 3　一个小得多的非负权参照

利用非负性，可把 $\Phi(W_b)$ **上估**为 $(L/N)\sum_{q\in I}W_b(q)$。仅对这个整数端的上界放开 $\mathcal Q$。置 $y=.20$，$Y=M^y$。把 $A^-(D,z;q)$ 里最大素因子 $r>Y$ 的项单独取出。剩下的奇数位执行上筛条件，首位要求 $p^3<D/r$。由于 $r^4>D$，所有后续素因子均自动小于 $r$。记 $A^+$ 为只在奇数位检查的上权和。按[第十四轮式 (5)](C0007-R14-COVER.md)的同一拆法，

$$
W_b(q)=R_b(q)-A^-(D,Y;q)
  +\sum_{\substack{Y<r\le z,\ r\mid q\\r\text{ 素}}}
   A^+\big(D/r,(D/r)^{1/3};q/r\big). \tag{3}
$$

即使 $r^2\mid q$，余商中的 $r$ 也超过上筛限。$D$ 为半整数，严格的立方条件没有取整歧义。

对全整数的整除密度 $1/d$，使用 [Suzuki 式 (6.1)](https://www.suzuyu1729.com/notes/NagoyaSeminar2022/RosserIwaniec.pdf#page=9) 的 $\beta=2$ 权与[引理 14.7](https://www.suzuyu1729.com/notes/NagoyaSeminar2022/RosserIwaniec.pdf#page=97) 对带符号主系数的界。维数一，取 $\Delta=1/2,d=20$。[线性筛函数的第一段](https://arxiv.org/pdf/2405.19063#page=5)给出 $sf(s)=2e^\gamma\log(s-1)$（$2\le s\le4$）及 $sF(s)=2e^\gamma$（$1\le s\le3$）。注意下筛只在 $Y$ 使用，$s\to\delta/y>2$。

* 整数端的 $R_b$ 贡献为 $1+V_b+o(1)$，$V_b=\log((1-b)/b)$。见[上篇式 (6)](C0007-386.md)前的素数定理计算。
* $A^-(D,Y)$ 的归一化合计下界为 $(2/\delta)\log((\delta-y)/y)+o(1)$。
* 固定 $r$ 后，上筛参数为 3。由 Mertens 乘积，归一化主项至多 $(2+o(1))L/(r\log(D/r))$。因 $D/r\gg M^{\delta-b}$，误差一致。对 $r$ 分部求和得到 $\int_y^b 2\,dt/(t(\delta-t))+o(1)$。所有整除计数的取整误差总共 $O(D)$，每个模数的最大素因子唯一。

相消后得到

$$
\limsup_{2\mid M,\ M\to\infty}\Phi(W_b)
 \le C_b:=1+V_b+\frac{2}{\delta}\log\frac b{\delta-b}. \tag{4}
$$

这是上界。没有假定 $\Phi(W_b)$ 取到 $C_b$。沿用项目[第十八轮 §2.2、(28)](C0007-R18-SIGNS.md)的四倍上筛，补数为两不同素数之积且最小素因子 $>M^b$ 的反射计数除以 $U$ 满足 $F_2(b)\le4V_b+o(1)$。由 (2) 与[上篇式 (6)](C0007-386.md)，

$$
g\ge 1-3V_b+\mathcal D(W_b)+o(1).
 \tag{5}
$$

所以只需对某一行独立证明 $\liminf(\Psi(W_b)-(1-\rho)\Phi(W_b))\ge0$。这种写法也适用于参照为零的情形。

| $b$ | $C_b$ 的上包 | $1-3V_b$ 的下包 | 待证保留系数 $1-\rho$ | 若成立可得的 $\liminf g$ 下界 |
| --- | ---: | ---: | ---: | ---: |
| $.48$ | $13.815$ | $.7598718$ | $.945$ | $.0000468$ |
| $.49$ | $16.651$ | $.8799839$ | $.9472$ | $.0008111$ |

**不能据此声称问题已经容易了。** 在 $.49$ 处，原权 $T_b$ 的参照约 $14780.23$。新权消除了很大的、可由整除观测解释的部分。由 (2) 和[上篇式 (2)–(3)](C0007-386.md)，$\limsup|\mathcal D(W_b)-\mathcal D(T_b)|<10^{-8}$。此外 $W_b$ 会计入多条首次失败前缀，未证明方差或解析估计的难度同比下降。

## 4　另一条判据，将奇偶和与低段偏差放在同一张表上

改用第二十二轮的 $y_0=.15$。沿用 $b=.48$ 或 $.49$，记 $\nu_b(q)$ 为 $(M^{y_0},M^b]$ 内不同素因子的个数。$\lambda(q)=(-1)^{\Omega(q)}$，$\Omega$ 按重数计。令

$$
\ell=\frac1U\sum_{n\in I}p_n R_{y_0}(q)\lambda(q),\quad
 \Delta_b=\frac1X\sum_{\substack{q\in I\\Z_1<P^-(q)\le M^{y_0}}}
  \nu_b(q)\big(p_{M-q}\log(M-q)-\mathfrak S\big).
$$

这里 $\Delta_b$ 的标签上限已从第二十二轮的 $.425$ 改到 $b$，不能沿用旧读数。记 $J_b$ 指示 $q$ 是两个不同素数之积且两因子都超过 $M^b$。受 §1 的奇偶不等式启发，对过 $M^{y_0}$ 门的平方自由 $q$ 有

$$
4p_q\ \ge\ 3-2\nu_b(q)-\lambda(q)-2J_b(q). \tag{6}
$$

素数行右端为 4。两因子行若一次都没命中，则由 $J_b$ 扣二，否则已有至少一次命中。三因子以上至少命中两次，因为若有两枚因子都超过 $M^b$，另有一枚超过 $M^{y_0}$，将与 $2b+y_0>1$ 矛盾。重因子行数 $O(M^{1-y_0})=o(U)$，按实际 $\nu_b$ 结算即可。上式并未假定各因子的出现相互独立。

在 (6) 上乘 $p_n$，除以 $U$ 合计。按[第二十二轮 (22.5)–(22.8)](C0007-R22-AUDIT.md)的整列估计，$\nu_b$ 的完整模数指数至多 $b+(1/4+o(1))L^{-.1}<1/2$。扣去低段，真表高段标记量为 $H_b-\Delta_b+o(1)$，其中

$$
H_b=\int_{.15}^b\frac{m((1-t)/.15)}{t(1-t)}\,dt,\quad
 m(u)=1\ (1\le u\le2),\qquad m'(u)=m(u-1)/(u-1)\ (u>2).
$$

这里 $H_b$ 来自先点名一枚素因子、再计粗糙余商。高段真计数 $O(U)$，故只在该段去掉 $\log n/L$ 的权。沿用[第二十二轮复核 §1](C0007-R22-REVIEW.md)的 $S_{.15}/U\ge s_{900}+o(1)$，$s_{900}=(1000/277)\log(202/75)$。对 $J_b$ 用同一四倍上界，得到

$$
4g\ge 3s_{900}-2H_b-8V_b-(\ell-2\Delta_b)+o(1). \tag{7}
$$

| $b$ | $H_b$ | $3s_{900}-2H_b-8V_b$ | 足够的逐偶数条件 |
| --- | ---: | ---: | --- |
| $.48$ | $4.35341447728\ldots$ | $1.38329419123\ldots$ | $\limsup(\ell-2\Delta_{.48})<1.38329$ |
| $.49$ | $4.43050803950\ldots$ | $1.54940605127\ldots$ | $\limsup(\ell-2\Delta_{.49})<1.54940$ |

两行均未证。$\ell$ 保留 $n$ 为真素数和补数的固定幂筛限。把全整数刘维尔反射和代入这里会丢掉这两个条件。以 $g$ 反算 $\ell$ 同样不能建立独立上界。

## 5　可以直接核查的区域及有限验证

先看 $b=.49$ 的 $q=rst$，其中 $M^{.15}<r<s\le M^{.49}<t$ 为素数，$rs>\sqrt M$。从 $q<M$ 得 $rs<M^{.51}$。这类行在 (1) 中**恰好计 1**，因为有且只有 $s,r$ 这一对可用，且 $sr^3>D$。这些行也使 (6) 取等。沿[主仓较小因子分区](https://github.com/CGandGameEngineLearner/goldbach-proofs/discussions/8251)再按 $r\le M^{1/4}$ 与否分开时，须保留 $M-rst$ 是素数、同一个 $M$ 和原窗口。§3 需要下界，不能直接使用三因子任务的上界。控制这一片仍不够覆盖整个 (5)。

核验脚本独立枚举全部平方自由约数及第一次失败前缀，用四组有限门验证 280620 个整数与截点组合，含 110022 个有重因子的组合。62554 个权重非零，其中 18 个有第四位或更后面的贡献。另核对 14694 个指数分拆与截点组合。数值用 288 位球算术，按第二十二轮的 120 项几何级数计算 $m$，改为按整个单位段积分。在旧端点 $.425$ 与原分档结果交叉核对。使用的倒数展开比值至多 $3/7$，总外包另留 $10^{-23}$。

有限核验只检查这些恒等式、分区和常数。本文只作纸面归约，未重新证明所有上游引理，未做 Lean 验证。即使得到正比例下界，仍要确定起点并接上有限验证。两种充分条件都针对全中段配对，未推出 C0007 原分格命题。
