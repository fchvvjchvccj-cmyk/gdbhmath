# 奇特征、导子和零点关联分别读到了什么

整理　**Le Cao**　·　[首页](../../README.md) · [总索引](../README.md) · [几何恢复、观测与容量](../contents/research-geometry.md)

第四轮 · [目录](README.md) · [最少特征与精度](ODD-PACKETS.md) · [七行标记](MARKED-113.md) · [八行最小碰撞](EIGHT.md)

## 1. 先固定输入

设 $M\ge4$ 为偶数，$G=(\mathbb Z/M\mathbb Z)^\times$，$h=\varphi(M)/2$。只在 $1\le n<M$ 的单位位置上定义实数 $a_n=X_n w(n/M)\log n$。允许另指定实系数表 $a$，例如使用等权 $a_n=X_n$ 时会明说。每个反射对取严格大端 $q$ 作代表，按同一顺序记 $u_q=a_q,\ l_q=a_{M-q}$。对奇特征 $\chi$ 定义

$$
F_\chi=\sum_{n\in G}a_n\chi(n),\quad
 D_X=\frac{\|u\|^2+\|l\|^2}{M},\quad
 Q_X=\frac1{Mh}\sum_{\chi(-1)=-1}|F_\chi|^2 .
$$

把全部特征的正交式减去反射后的正交式再除以二，得到

$$
h^{-1}\sum_{\chi\ {\rm odd}}\chi(n)\overline{\chi(m)}
 =[n=m]-[n=M-m].
$$

故 $U_{\chi q}=\chi(q)/\sqrt h$ 是酉矩阵，$F/\sqrt h=U(u-l)$。精确恒等式为

$$
\boxed{M Q_X=\|u-l\|^2,\qquad M(D_X-Q_X)=2\langle u,l\rangle .} \tag{1}
$$

非单位项在两式都应排除。若把下标范围扩展到一个完整周期以外，须先按余类相加，不能继续把同余当作相等。

**单端。** 若 $l=0$，则对任意实权 $Q_X=D_X$。给定同权 $D_X$ 后，新增秩、零正距离的增量、对最坏直径的改善均为零。仅已给行数时，等权、全为单位、二值表上 $MD_X=S$。若权不恒定，$Q_X$ 可能因重新读取加权位置总和而有用。实权时平方也不能换成一次幂。

**双端。** 只有当 $X$ 同时描述两个端点的同一种属性时，(1) 才是它自身的反射计数。非负权下 $D_X-Q_X=0$ 等价于非零支撑没有反射对。若要判断素数配对，必须说明素性掩码从何而来。已有的 $R$ 是 $M-q$ 为素数的大端集合。给大端再乘 $[q\text{ 为素数}]$ 已引入未知目标。即使在真素数表上也须处理非单位、中心点和权为零的区域。

**混合读出。** 对仅支撑在大端的 $x$ 和已知小端参考 $b_{M-q}=r_q$，有

$$
-h^{-1}\Re\sum_{\chi\ {\rm odd}} F_\chi(x)\overline{F_\chi(b)}
 =\langle x,r\rangle .
$$

这是一条关于 $x$ 的线性观测。可由两次强度差极化，也可直接合计。若 $r$ 是大端素性表，计算参考已经解决了最难的标记步骤。若 $r$ 只筛重复因子，可用[稀疏补项](SPARSE-CLOSURE.md)给出的独立方法生成。

## 2. 提升、奇异值和实际差集

写 $z=(u,l)$，$Z=zz^\top$。$D,Q$ 是提升上的两行，矩阵内积采用 Frobenius 度量。

$$
B_D=M^{-1}I_{2h},\qquad
 B_Q=M^{-1}\begin{pmatrix}I&-I\\-I&I\end{pmatrix}.
$$

两行的 Gram 阵为 $hM^{-2}\left(\begin{smallmatrix}2&2\\2&4\end{smallmatrix}\right)$。双端提升秩为 2，奇异值为 $\sqrt{h(3\pm\sqrt5)}/M$。正交消掉已给的 $D$ 行后，剩余 $B_Q-B_D$，范数 $\sqrt{2h}/M$。单端提升两行重合，唯一正奇异值为 $\sqrt{2h}/M$。这些数未把可达矩阵放宽后的线性结论当成整数分离。

实际判别取可行输入的差 $zz^\top-z'z'^\top$。秩一、非负、二值对角、共同报告及容量均须保留。比如双端实权固定 $D=d$ 时，$M^{-1}\|u-l\|^2$ 可取 $[0,d]$ 的每一点，见[可达单纯形](ODD-PACKETS.md)。零侧 $Q=d$，承诺 $D-Q\ge\tau$ 的正侧 $Q\le d-\tau$，故单次 $Q$ 的精确闭误差门槛为 $\eta<\tau/2$，无承诺间距为零。对固定 $D$ 和任意实权非负输入，目标 $D-Q$ 的最坏恢复半径为 $\min(d/2,\eta)$，两点共报中点达界。无 $D$ 时，连全体绝对振幅也不能区分空输入和任意非零对称双端输入。

等权二值表，若 $S=MD$ 且 $2\le S\le h$，零侧与至少一对的 $Q$ 最小间距恰 $2/M$，闭误差须 $<1/M$。取一个双占反射对、另有 $S-2$ 个单占即可达到。令 $K=\lfloor S/2\rfloor$，配对数为 $j=M(D-Q)/2$。仅 $Q$ 有误差时，最坏可行计数直径为 $\min(K,\lfloor M\eta\rfloor)$，取允许实数估计时半径为其一半。固定其他观测后此式是上界，必要性须另给可行差。若 $D,Q$ 都有噪声，充分条件改为差方向的支撑函数 $\max_\pm h_E(\pm(1,-1))<\tau/2$。

## 3. 指定预印本中的三层信息

本轮使用 Jiamin Li、Jianya Liu 的 [*A conditional proof of the Goldbach conjecture*，Hexagon 2612.01076v1](https://hexagonmath.org/2612.01076v1)，按 v1 的编号。下面转述所需接口，没有重新证明整篇算子构造。

* [§1.3，式 (1.9)–(1.14)](https://hexagonmath.org/pdf/2612.01076v1#page=5) 使用同一模数的全部奇特征，包括非本原特征。每个特征内部配对的是同一诱导本原函数的零点，计重数及正负虚部。令 $\Phi(t)=\sqrt t\,\phi(t)$，$Z_\chi=\sum_\gamma M^{i\gamma}\widetilde\Phi(i\gamma)$。这里 $\phi$ 是固定的非零、非负、对称光滑权，支撑在 $[1/3,2/3]$。PC 的目标含奇异级数的常数阶减项，只有主导的对数项不够。
* [§7，特别是定理 7.1 和引理 7.5](https://hexagonmath.org/pdf/2612.01076v1#page=52) 在文中规定的 $\mathrm{GRH}(M)$ 和 $M>e^{10}$ 下，把 $r=c_\phi\mathfrak S(M)-\mathcal G$ 实现为指定向量的 Hardy 二次型。用算子范数乘该向量的模平方控制它。该节的 $Q_N$ 是泛函范数平方，勿与本文的 $Q_X$ 混用。谱无零区足以给出相对误差控制，单个向量的二次型小并不反推全算子范数小。
* [§8.1–8.4，命题 8.1、定理 8.2](https://hexagonmath.org/pdf/2612.01076v1#page=54) 的算术输入为 $a_n=\Lambda(n)\phi(n/M)$，包括素数幂。若强写成题中 $X_n\log n$，在 $p^k$ 处须用 $X_{p^k}=1/k$。记 $P_\chi=F_\chi/\sqrt M$，原文的 $\mathcal P$ 即这一输入的 $Q$。GRH 下 $P_\chi=-Z_\chi-A_\chi$，$A_\chi$ 包含平凡零点与缺失 Euler 因子。用原文记号，$|\mathcal C_\phi-\mathcal P|\le\Delta_\phi$，而 $\mathcal G=\mathcal D-\mathcal P$ 是有限恒等式。扣除真素数幂预算 $H_\phi$ 后才有素数对证书。

把三项放在同一报告下，原文 (8.6) 给

$$
\mathcal C_\phi-c_\phi\log M-\ell_\phi+c_\phi\mathfrak S(M)
 =r+O_\phi(M^{-1/2}\log^3 M).
$$

在原文假设和加性 $o(1)$ 精度上，PC 与固定权反射渐近对应同一个残差。PC 没有多给一个独立的第二份证据。原文的 S 给相对估计，额外需 $\mathfrak S(M)/h(M)\to0$ 才由该估计直接得上述加性精度。

**对隐藏子集的结论更强。** 固定 $M,\phi$，原 Dirichlet 函数的零点、截到任意高度的列表、按导子分组的零点矩及 Hardy 算子都不随所选子集改变。对任意多组预设权和模数，这些常量在子集上的新增秩仍为 0，不能缩小一对同报告输入的距离。把 $\Lambda$ 乘任意隐藏掩码后，原显式公式不能无代价照搬。若权取决于 $X$，应另算生成它所需的观测，不能继续当作外部常量。

## 4. 有限高度的可核验预算

在原文的完整算术信号和适用假设下，设已证明 $|Z_\chi+A_\chi-z_\chi|\le\epsilon_\chi$。$z_\chi$ 可包含截断零和以及已算出的 Euler 修正。令 $E_\chi=\epsilon_\chi$，则

$$
h^{-1}\sum_\chi (|z_\chi|-E_\chi)_+^2
 \le\mathcal P\le h^{-1}\sum_\chi(|z_\chi|+E_\chi)^2=:U_Z . \tag{2}
$$

各复误差独立闭盘时两端同时可达，故在这个误差模型中上界最优。若同一误差源约束多个特征，应对共享误差集合直接求上确界。未读取的特征也必须给上界，不能当作零。如果只给加总的截断二阶矩 $C_T$，并且遗漏及修正的归一化均方根不超过 $e$，则 $\mathcal P\le(\sqrt{C_T}+e)^2$。只凭这两个量该界取等，误差可与截断向量同向。

尾项可用显式证实的计数上界 $N_\chi(B)\ge\#\{|\gamma|\le B\}$。若 $T\ge1$，$A_j=\int_{\mathbb R}|(d/dv)^j\Phi(e^v)|\,dv$，分部积分给尾和模长上界

$$
A_j\sum_{k\ge0}\frac{N_\chi(2^{k+1}T)}{(2^kT)^j}.
$$

此式故意允许重复计数。使用时要给出收敛的数值包络、零点完整性和求和误差。若 $A_\chi$ 未纳入 $z_\chi$，还须支付它的界。本文没有声称已核实某个具体截断高度。

若已有对角下界 $D_-$，则 $D_->U_Z+H_\phi$ 足以排除无素数对。采用 (2) 已吸收 $A_\chi$ 时不再重复扣 $\Delta_\phi$。若只知道完整 $\mathcal C_\phi$ 上界 $C_+$，则须改用 $D_->C_++\Delta_\phi+H_\phi$。这给出精度要求，没有给出无条件的解析供给。
