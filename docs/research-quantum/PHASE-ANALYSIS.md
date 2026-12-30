# 移动反射的解析归约与相位反例

整理　**Le Cao**　·　[首页](../../README.md) · [总索引](../README.md) · [素数分拆、量子方法与筛法](../contents/research-quantum.md)

2026-12-16 · 第二轮 · [目录](README.md) · [负项上界和盒内大筛](PHASE-SIEVE.md) · [边界消元](PHASE-INTERFERENCE.md)

**结论分级。** 第 1 至 4 节及第 7 节为 B 类纸面推导。第 5 节是 D 类目标和充分条件。第 6 节说明查阅的原始工作适用到哪里。没有用近期预印本作为下界的证明前提。$M$ 为充分大的偶数，$L=\log M,\ z=M^{0.24},\ D=\sqrt M,\ Y=D/2$，$W,\rho,U$ 见[移动篇](PHASE-MOVING.md)。$\Lambda$ 是 von Mangoldt 函数。

## 1. 哪一个误差必须小于主项

设 $I\subset [M/2,M)$，长度 $h\ge M/L^A$，$V(I)=\rho h/L^2$。先取 $T=Y$，大素因子为 $>T$，亦可取[移动篇](PHASE-MOVING.md)每段的下端。目标是

$$
-\Im Z_i(I)=P(R_I)-D_T(I).
$$

对 $\mathcal Q$ 中的 $q$，定义不含反射条件的权

$$
F(q)=\mathbf1_{\mathbb P}(q)
 -\tfrac12\#\{q=abc:\ a,b,c\ge z,\ c\ {\rm 大}\}
 -\tfrac1{24}\#\{q=abcd:\ a,b,c,d\ge z\}.
$$

元组有序，各底数限素数，其他整数取 0。记 $\kappa=\kappa_3+\kappa_4$，积分定义及常数界在[大筛篇式 (1)](PHASE-SIEVE.md)。由那里的式 (6) 及素数定理，

$$
\sum_{q\in I}F(q)=(1-\kappa+O_A(1/L))\,h/L .
$$

有反射时漏计的双大半素数仅 $O_A(V(I)/L)$，重底重排的偏差至多 $O(M/z)$。在 $M-q\ge M/L^{A+6}$ 上用 $\log(M-q)=L+O_A(\log L)$，由[移动篇的双禁类筛](PHASE-MOVING.md)有 $|R_I|\ll V(I)$。余段直接数整数，真素数幂的高次项 $O(\sqrt M L^2)$。因此

$$
-\Im Z_i(I)=\frac1L\sum_{q\in I} F(q)\Lambda(M-q)
          +O_A\left(V(I)\frac{\log L}{L}\right). \tag{1}
$$

关键的带权误差尺度是 $L V(I)=\rho h/L$。用 $o(M)$ 代替它不够。

## 2. 一个能逐点计算的反射模型

固定 $B\ge4$，$y=L^B$。定义

$$
P_y=\prod_{\ell\le y}\ell,\quad W_y=\prod_{\ell\le y}\frac{\ell}{\ell-1},
 \qquad \Lambda_y(n)=W_y\mathbf1_{(n,P_y)=1}.
$$

$\ell$ 总为素数。将 $\rho$ 的局部因子截到 $y$，可写为

$$
\rho_y=W_y\prod_{\ell\le y,\ \ell\nmid M}\left(1-\frac1{\ell-1}\right)
       =\rho(1+O(L/y)).
$$

因 $M$ 偶，不出现零因子。未整除 $M$ 的尾项绝对和 $O(1/y)$，整除的有 $O(L)$ 个。下文各个 $y$ 均随 $M$ 取，$W_y\ll_B\log L$。

**比较引理。** 令 $b$ 为 $I$ 上的素数指示、$F$ 中的某一有序乘积计数或其固定线性组合。对每个固定 $H$ 一致有

$$
\sum_{q\in I} b(q)\Lambda_y(M-q)
    =\rho_y\sum_{q\in I}b(q)+O_{A,B,H}(M L^{-H}). \tag{2}
$$

用 $\Lambda(M-q)$ 作权、$\Lambda_y(q)$ 作筛，亦有

$$
\sum_{q\in I}\Lambda(M-q)\Lambda_y(q)
       =\rho_y h+O_{A,B,H}(M L^{-H}). \tag{3}
$$

这些式子使用平均模数分布。它们没有同时要求两个精确素数条件。

**证明。** 对 $d\le M^{2/5}$ 及 $(v,d)=1$，记一段上 $b$ 在 $v\bmod d$ 的计数减去全段总量除以 $\varphi(d)$ 为 $E_b(d,v)$。则

$$
\sum_{d\le M^{2/5}}\max_{(v,d)=1}|E_b(d,v)|\ll_H ML^{-H}. \tag{4}
$$

素数用 [Bombieri–Vinogradov 定理，Granville 定理 1](https://dms.umontreal.ca/~andrew/PDF/RevisedVaughanId.pdf)。素数乘积用[大筛篇式 (4)](PHASE-SIEVE.md)，取公比 $1+L^{-P}$、$P>H+5$ 的内格。边界格的整数乘积落在端点的 $O(ML^{-P})$ 邻域，每个数重数有界。对模 $d$ 至多损失 $O(ML^{-P}/d+1+ML^{-P}/\varphi(d))$，求和可接受。格数只为固定对数幂，先加大格内的精度。此论证适用于任一子段，不要求相对长。对 (3) 仅需 $d=M^{o(1)}$。在反射变量上用同一素数定理和分部求和即可，$p\le M^{3/4}$ 的初段即使逐模数平凡估计也可略，高次幂同样可略。

将 $\mathbf1_{(n,P_y)=1}$ 在素因子个数的相邻奇偶层做 Bonferroni 夹逼，截在 $k=\lceil\log L\rceil$ 和 $k+1$。这些模数至多 $y^{k+1}=M^{o(1)}$。若 $\ell\mid M,\ell\le y$，$b$ 的支撑自动排除 $\ell\mid q$，故只用 $(d,M)=1$ 的层。对 (3) 先去掉 $M-q$ 为小素数或高次幂的行，代价仍可略。主项用 $1/\varphi(d)$，尾部至多

$$
\sum_{n\ge k}\frac1{n!}
 \left(\sum_{\ell\le y,\ \ell\nmid M}\frac1{\ell-1}\right)^n
 \ll_{B,H} L^{-H}
$$

对每个固定 $H$ 成立，因为括号内 $O_B(1+\log\log y)$。余项按 (4) 或其反射版求和。对有符号 $b$ 分开各非负分量，最后乘 $W_y$，事先再增加精度。即得 (2)、(3)。

由此得到一个具体的比较值

$$
\frac1L\sum_{q\in I}F(q)\Lambda_y(M-q)
       =(1-\kappa+O_{A,B}(1/L))V(I). \tag{5}
$$

即便已经知道这个值，仍须证明真反射减模型的误差不会落到 $-(1-\kappa)V(I)$ 附近。下一节把这一步缩到一个双线性和。

## 3. 短因子项可消去，保留一个明确的双线性项

**局部配平。** 取 $H>A+12,\ P>H+10,\ B>2P+10$，分别固定。将 $I$ 等分为 $\lceil hL^P/M\rceil$ 个小格 $J$，每格长 $\asymp M L^{-P}$。对 $q\in J$ 定义

$$
\beta_J=\frac1{|J|}\sum_{n\in J}F(n),\qquad
 a(q)=F(q)-\beta_J\Lambda_y(q).
$$

区间长度均为实长度。$\beta_J=(1-\kappa+O_P(1/L))/L$。只需无反射的素数和有序乘积计数。特别地 $|a|\ll1$。不能把 $\beta_J$ 随意换成首项后再对所有短因子的余项取绝对值。

**逐点短模数引理。**

$$
\sum_{d\le M^{2/5}}\ \sup_{V\subseteq I\ {\rm 区间}}
    \left|\sum_{\substack{q\in V\\q\equiv M\bmod d}}a(q)\right|
       \ll_{A,H,P,B} M L^{-H}. \tag{6}
$$

先看 $(M,d)=1$ 和一整个格。对 $F$ 用 (4) 把总量除以 $\varphi(d)$。对 $\Lambda_y(q)$ 在此等差数列中筛，只需 $\ell\nmid d$ 的禁类。与 (2) 相同的奇偶层夹逼，现在用中国剩余定理数整数，给

$$
\sum_{\substack{q\in J\\q\equiv M\bmod d}}\Lambda_y(q)
 = \frac{|J|}{d}\prod_{\substack{\ell\le y\\\ell\mid d}}\frac{\ell}{\ell-1}
       +O_{B,H'}\left(\frac{|J|}{d}L^{-H'}+M^{o(1)}\right).
$$

每个模数层的取整误差 $O(1)$，全部层总数至多 $y^{k+1}$。补全乘积所需相对误差为 $O(L/y)$。乘 $\beta_J$ 后，首项和 $F$ 的主项相消。对每格的 (4) 取 $H'>H+P+6$，对所有格和所有 $d$ 求和，$M^{2/5+o(1)}$ 与 $O(ML^2/y)$ 均可接受。

若 $(M,d)>1$ 有公素因子 $\le y$，两项都为零。其余坏模数有某个 $\ell\mid M,\ell>y,\ell\mid d$，直接用

$$
\sum_{\ell\mid M,\ \ell>y}\ \sum_{d\le M^{2/5},\ \ell\mid d}(M/d+1)
 \ll ML^2/y+M^{2/5}L .
$$

最后任意 $V$ 可分成完整格和至多两个残格。完整格用误差的绝对和，残格逐模数取平凡界 $O(ML^{-P}/d+1)$，即使残格位置依赖 $d$ 亦同。这证明 (6)。

**归约定理。** 取 $R_1=M^{1/5}$，写

$$
\mathcal B_I=
 \sum_{\substack{u,v>R_1\\M-uv\in I}}
    \mu(u)\left(\sum_{\substack{t\mid v\\t>R_1}}\Lambda(t)\right)a(M-uv).
$$

则对每个充分大的偶数，

$$
\boxed{\quad
 -\Im Z_i(I)=(1-\kappa)V(I)+\frac{\mathcal B_I}{L}
      +O_A\left(V(I)\frac{\log L}{L}\right).
 \quad} \tag{7}
$$

参数 $H,P,B$ 取上列依次满足条件的最小整数即可。若另行指定，误差常数可依赖它们。$u,v$ 均在 $(M^{1/5},M^{4/5})$，$uv$ 落在反射区间 $M-I$。这是带指定系数的一条等式，尚无满足正性要求的逐点双线性界。

证明。用 $\mu*1=\delta_1,\ \Lambda*1=\log$，直接拆成

$$
\Lambda=\mu_{\le R_1}*\log
 -\mu_{\le R_1}*\Lambda_{\le R_1}*1
 +\Lambda_{\le R_1}
 +\mu_{>R_1}*\Lambda_{>R_1}*1 .
$$

各项与 $a(q)$ 在 $M-q$ 上求和。首项对 $\log((M-q)/d)$ 分部求和，代价 $O(L)$ 倍 (6)。第二项的模数 $d\le R_1^2$，系数绝对值至多 $\sum_{t\mid d}\Lambda(t)=\log d$，同界。第三项至多 $O(R_1 L)$。末项恰是 $\mathcal B_I$。加回格子模型时对每格用 (3)，主量 $\rho_y\sum_J |J|\beta_J=\rho_y\sum_I F$，余项预先增加 $P+H+6$ 个对数幂即可。代入 (1) 得 (7)。

**与筛上界的区别。** [大筛篇](PHASE-SIEVE.md)给每个偶数 $D_T(I)\le(4\kappa+o_A(1))V(I)<V(I)/74$。结合 $P\ge0$，只能从 (7) 得 $\mathcal B_I/(L V(I))\ge-1-3\kappa-o_A(1)$。需要把下端提高到 $-(1-\kappa)$ 以上才能让这个相位本身给出正下界。没有以一次变量替换宣称已经跨过这一差距。

## 4. 反例只改最上层素数的相位

对 $T=Y$ 的原完全乘法函数 $f$，在小素数取 $i$，大素数取 $-1$。令

$$
s_f(q)=-\Im(i^{-3}f(q)),\quad
 R(f)=\frac1L\sum_{q\in\mathcal Q\cap I}s_f(q)
                     \big(\Lambda(M-q)-\Lambda_y(M-q)\big).
$$

由 (2) 和 (5)，原函数的模型值为 $(1-\kappa+O_{A,B}(1/L))V(I)$。此处双大半素数在无反射时至多 $O_A(h/L^2)$，可直接对两素数矩形用 (2) 和同样的边界分格，或用 $\Lambda_y\ll_B\log L$ 得稍弱的 $O_{A,B}(V(I)\log L/L)$ 误差。第一种用法中两个素数均在 $[Y,2D]$，(4) 适用于两因子格，重底可忽略。

**命题。** 存在只改 $[M/2,M)$ 内素数取值的完全乘法单位相位 $\widetilde f$，仍只用 $i,-1,+1$，使得每个充分大的偶数均有

$$
R(\widetilde f)\le
 -(1-\kappa)V(I)-P(R_I)-D_T(I)
       +O_{A,B}(V(I)\log L/L). \tag{8}
$$

同一选择对全部 $I$ 有效。取 $\widetilde f(\ell)=+1$ 恰在 $\ell\ge M/2,\ \ell<M,\ M-\ell$ 为素数时，其他素数保持原值。该区间的一个素数不可能整除 $q<M$ 的合数。因此合数相位不变，真反射素数的投影从 $+1$ 翻为 $-1$。真反射和除以 $L$ 后等于 $-P(R_I)-D_T(I)+O_A(V(I)\log L/L)$。模型的变化至多 $2W_y P(R_I)/L\ll_{A,B} V(I)\log L/L$。这证明 (8)，甚至不需要 $G(M)>0$。

故对允许在最上层按素数任取符号的函数族，不能统一给出 $R(f)>-(1-\kappa-\delta)V(I)$，任意固定 $\delta>0$ 都不行。这一障碍明确利用了同一个 $M-q$。它未反驳只取固定两档、在顶层保持常值的相位估计。也不能据此说任意两个给定角度都会遭到这种干扰。

## 5. 两个可独立检验的未证目标

**目标甲，原相位的有符号余项。** 固定 $I=[0.60M,0.70M)$，$T=Y$。能否证明对某个固定 $\delta>0$ 和每个充分大的偶数

$$
\mathcal B_I\ \ge\ -(1-\kappa-\delta)\rho |I|/L\ ? \tag{9}
$$

由 (7) 这会给 $P(R_I)\ge (\delta/2)V(I)$。其强度高于只证存在性。若只达到 $-(1-\kappa+o(1))\rho |I|/L$，仅得 $-\Im Z_i(I)\ge-o(V(I))$，仍可与独立的 $D_T$ 正下界拼接。反例 (8) 说明证明必须利用顶层同相等具体结构。

**目标乙，只看合数盒。** 固定同一 $I$，令

$$
\begin{gathered}
 M^{0.241}\le a<M^{0.243},\qquad M^{0.246}\le b<M^{0.248},\\
 0.60M/(ab)\le c<0.70M/(ab),\qquad
 a,b,c,\ M-abc\in\mathbb P .
 \end{gathered}
$$

设 $N_\Box$ 数这类元组。因 $ab<M^{0.491}$，$c>2D$ 对充分大的 $M$ 成立，三个区间互异，必有 $N_\Box\le D_T(I)$。置

$$
k_\Box=\int_{0.241}^{0.243}\int_{0.246}^{0.248}
                  \frac{dt\,ds}{st(1-s-t)}>0 .
$$

由[大筛篇第 2 至 4 节](PHASE-SIEVE.md)同一证明，逐点 $N_\Box\le(4k_\Box+o(1))V(I)$，几乎所有偶数 $N_\Box=(k_\Box+o(1))V(I)$。没有 $1/2$ 因子，因为前两段分离。希望证明

$$
N_\Box\ge \tfrac1{10} k_\Box V(I) \tag{10}
$$

对每个充分大的偶数成立。常数 $1/10$ 只是目标，任意固定正比例已有用途。也可将 (7) 中的 $F$ 改成该有序盒的指示函数，重做格均值和 $a$，主项即 $k_\Box V(I)$，同样只剩一个双线性项。这里所有 $q$ 确定为合数，(10) 没有包含分拆数本身。证明 (10) 单独不能推出 $P>0$。

## 6. 国际文献、可用范围与停下的位置

以下链接为本轮查阅的原文、预印本与基础引理。预印本按作者陈述讨论，未将作者的形式化说明当作本项目核验。

* **Dirichlet 级数与 Selberg–Delange。** 预筛后的函数可让 $p<z$ 处取零，其级数在 $\Re s>1$ 为 $\prod_{z\le p\le T}(1-i p^{-s})^{-1}\prod_{p>T}(1+p^{-s})^{-1}$。对本篇 $T=Y$，后段可由 $\zeta(2s)/\zeta(s)$ 及有限因子写出。有限因子随 $M$ 改变，反射权又没有这样的欧拉积。[de la Bretèche 与 Tenenbaum](https://arxiv.org/abs/2010.12929)研究 $\zeta(s)^\alpha G(s)$ 型级数的均值，应用到这里还需参数一致性与反射步骤。第 1 节在无反射端直接用有限素因子分解。
* **Halász 与乘法函数的拟似距离。** [Granville、Harper、Soundararajan](https://arxiv.org/abs/1706.03749)的均值工具和[Granville、Soundararajan 的距离方法](https://arxiv.org/abs/math/0608407)可先作尺度诊断。把 $p<z$ 处延拓为 1 时，对常函数的距离平方至多 $2\sum_{z\le p\le M}1/p=O(1)$。延拓为零时，对任何 $p^{it}$ 的距离平方至少 $\sum_{p<z}1/p=\log L+O(1)$，取 $t=0$ 只多 $O(1)$。这些无反射距离不会检测 (8) 的翻号，后者只改变 $O(1/L)$ 的素数倒数质量。用一般均值界替代反射相关性缺少一层信息。
* **短区间。** [Matomäki 与 Radziwiłł](https://arxiv.org/abs/2007.04290)讨论稀疏乘法函数在几乎所有短区间中的行为。这里要在指定的 $M$ 上与 $\Lambda(M-q)$ 同时取值。移动篇的一致上界用双禁类筛，渐近式则明示了例外集合。
* **移位与反例。** [Hughes 的近期预印本，定理 3、命题 4](https://arxiv.org/pdf/2612.15815#page=2)给出固定 $a\ge1,\nu\ne0$ 的 $f(ap+\nu)$ 与小素数筛模型的比较，陈述的带权误差为 $O_{\eta,a,\nu}(x(\log x)^{-1/2+\eta})$，并给出随 $x$ 选取乘法函数的反例。这里系数为 $-1$ 且截距是 $M$。即使忽略这两处差异，在 $M$ 为 2 的幂且 $h\asymp M$ 时所需误差尺度也只有 $M/L$，该上界仍大。第 4 节直接处理了本题的反射方向。
* **Vaughan、Heath-Brown 与双线性形式。** 第 3 节直接证明所用卷积恒等式。对照 [Heath-Brown 的广义 Vaughan 恒等式](https://www.cambridge.org/core/services/aop-cambridge-core/content/view/D6C21FF61C1489E5856AA5ED276CB0A9/S0008414X00033307a.pdf/div-class-title-prime-numbers-in-short-intervals-and-a-generalized-vaughan-identity-div.pdf)，对 $n\le M$ 可把 $\Lambda$ 与 $\delta_1-(\delta_1-\mu_{\le M^{1/k}}*1)^{*k}$ 卷积，结果仍为 $\Lambda$，因为被扣卷积的每个非零变量都 $>M^{1/k}$。展开得到更多因子范围，但其中没有可直接用 (6) 的短模数时仍需新的多线性界。[Ford 与 Maynard](https://arxiv.org/abs/2407.14368)研究有给定 I、II 型输入的素数筛及其反面构造，应用前须核对输入，尤其本篇 $a$ 是有符号权。
* **色散、大筛与傅里叶消去。** [Lichtman](https://arxiv.org/abs/2309.08522)用有分解条件的模数权处理超过平方根的分布，包含二元分拆上界。不能把 $ac$ 上随行截断的系数直接视为可按任意所需支撑分解。本文所用[乘法大筛证明](PHASE-SIEVE.md)止于平方根减对数幂。若对无权素数和与粗糙数和的傅里叶乘积只用 Cauchy–Schwarz 和 Parseval，在整段得到的尺度为 $M/L$，比 $W=O(1)$ 时的 $U$ 大一个对数。移动篇的 Bessel 步骤通过对目标求和才得到额外节省。
* **近期哥德巴赫工作。** [Akeno](https://arxiv.org/abs/2606.29559)给出的分拆素数分布水平以几乎所有偶数为量词。[Wang、Zhu、Song](https://arxiv.org/abs/2612.04863)的陈氏权预印本对素数加至多两素因子的余数给出逐点结论，并限制一类因子比例。其结论允许余数含小于 $z$ 的因子，亦允许余数为素数，未强制落在 (10) 的三因子盒内。这两项都没有作为 (7) 的外部输入。

## 7. 两边分别展开 Vaughan，哪一部分确为共同偏差

**交叉复核。** 联合筛法方向的[逐点归约式 (2)](CROSS-PAIR-BILINEAR.md)在 $q$ 上展开，本篇第 3 节在 $M-q$ 上展开。比较时必须保留对数的变化，否则 (1) 本身会留下比细分余量还大的误差。以下给出两式的直接接口。

取全段 $I=[M/2,M)$，$K\le L^A$。以下 $b$ 为单行函数，在 $\mathcal Q$ 外置零。写 $p_0=\mathbf1_{\mathbb P}$，$d_4=\mathbf1_{\{m^-=4\}}$，$s=p_0-d_4$ 是下端相位的负虚部，$t$ 为局部跨边数，$l$ 为局部低模数权，即[恢复篇](PHASE-RECOVERY.md)的 $1-\#\{p\le D_j:p\mid q\}+\#\{a<b:ab<Y_j,ab\mid q\}$。这里 $m^-$ 可逐段取下端。对 $b=p_0,d_4,s,t,l$ 及其固定线性组合，统一用第 3 节的相同格子，但各自取 $\beta_{b,J}=|J|^{-1}\sum_J b$、$a_b=b-\beta_{b,J}\Lambda_y$。令 $\sigma,\tau>0$ 固定且 $\sigma+\tau<1/2$，

$$
\begin{aligned}
 \mathcal C(b)&=\sum_{\substack{u>M^\tau,\ v>M^\sigma\\M-uv\in I}}
   \frac{\mu(u)}{\log(uv)}
   \left(\sum_{\substack{w\mid v\\w>M^\sigma}}\Lambda(w)\right)a_b(M-uv),\\
 \mathcal M(b)&=\rho\sum_J \beta_{b,J}
        \int_{J\cap[M/2,M-2]}\frac{dt}{\log(M-t)} .
 \end{aligned}
$$

**逐点转移。** 对每个预先指定的 $N>0$，先取 $H>N+A+12$，再按第 3 节取 $P,B$，则

$$
\sum_{q\in R} b(q)=\mathcal M(b)+\mathcal C(b)+O_{A,N,\sigma,\tau}(M L^{-N}).\tag{11}
$$

$\mathcal C$ 的配平参数依赖要求的精度。固定这些参数后，只改变 $\sigma,\tau$，满足严格指数余量的任意两版 $\mathcal C(b)$ 相差 $O(M L^{-N})$。

**证明中需要补的三点。**

1. (4)、(6) 的模数上限改为 $M^{\sigma+\tau}$。在盒子大筛和素数的平均分布中均留有固定幂余量。分解 $q$ 为一至四个有序素数。不同底数时除以阶乘，权只依赖各坐标和子乘积对固定门槛的比较，以及 $q$ 的段号。例如 $t$ 精确计 $q=abc,\ a\le C_j<b\le D_j$ 的有标号三元组，$a,b,c\ge z$。切点取格时，某一子乘积跨过尺度 $R'$ 的格子在整数乘积上至多涉及 $O((R'L^{-P'}+1)M/R')$ 行，因为该子乘积本身是约数，$R'$ 至少为固定幂。对 (6) 这里只需剩余类 $M\bmod d$。每个错分整数 $q$ 在所有 $d$ 上至多被 $\tau_0(M-q)\ll_\varepsilon M^\varepsilon$ 次计入，$\tau_0$ 为约数函数。**对对数宽的边界带不能直接付这个幂损失。** 改用 Cauchy–Schwarz 及 $\sum_{n\le M}\tau_0(n)^2\ll ML^3$，若错分集为 $E$，总费用至多 $O((\#E\cdot ML^3)^{1/2}+\#E\cdot L)$。平方和界由 $\tau_0(n)^2\le d_4^{\rm ord}(n)$ 及三次调和和即得，$d_4^{\rm ord}$ 数允许 1 的有序四因子分解。$P'$ 在 $A,H,P$ 之后取得足够大，支付所有格与分段。重底共 $O(M/z)$ 行，用同一估计。故 (6) 成立。这里对一般 $b$ 只声称所需的指定剩余类版，无须把错分估计推广成每模数任取不同剩余类。
2. 对 $\Lambda(M-q)/\log(M-q)$ 在 $M-q\ge2$ 展开，余处置零。高次幂总误差 $O(\sqrt M)$。短因子两项用 (6) 分部求和，附加权 $1/\log(M-q)$ 的总变差有绝对界。单独小项仅 $O(M^\sigma L)$，双线性项恰为 $\mathcal C$。格均值只需 $O(1/L)$，用单禁类筛即可。
3. 返还的模型在每格按 (3) 对终点分部求和，用同样的对数倒数，得到 $\mathcal M$。式 (3) 的证明给 $O_{B,H'}(ML^{-H'})$ 的绝对误差，适用于任意子区间，$H'$ 可大于 $N+P+10$。$\rho_y$ 换 $\rho$ 的损失由所选的 $B$ 吸收。由此完全去掉 (1) 中把对数换成常数带来的损失。

取联合筛法篇 $\mathcal K=\{1\}$ 的 $\mathcal D_1(I)$，那里的截断参数可与这里不同。由素数定理 $\beta_{p_0,J}$ 等于 $1/\log t$ 在 $J$ 上的均值加任意对数精度误差，而格内变化 $\ll L^{-P-2}$。所以 $\mathcal M(p_0)=\mathcal V_1(I)+O(ML^{-N})$。对同一个真素数总数比较两边，得到

$$
\boxed{\quad \mathcal C(s)+\mathcal C(d_4)+\mathcal D_1(I)
                   =O(ML^{-N}).\quad} \tag{12}
$$

此式把[联合筛法篇的公式](CROSS-PAIR-BILINEAR.md)作为纸面引理使用。两个方向的符号相反。此处和下式用同一组 $H,P,B$，大常数允许依赖全部固定指数。

最后，以 $r=p_0-l-t\ge0$ 表示[恢复篇式 (1)](PHASE-RECOVERY.md)的三项余量之和。$\sum_R r\ll U/(KL)$，$\sum_{\mathcal Q}r\ll M/(K L^2)$。又 $\mathcal M(r)\ll U/(K L)$，因为离末端 $M^{1/2}$ 之外积分密度 $\le2/L$，极短余段用 $\beta_{r,J}\ll1$ 和长度直接估计。由 (11) 的线性性，取 $N>A+6$，

$$
\boxed{\quad
 |\mathcal C(p_0)-\mathcal C(t)-\mathcal C(l)|
    \ll_A U/(KL),\qquad
 |\mathcal C(t)+\mathcal C(l)+\mathcal D_1(I)|
    \ll_A U/(KL).\quad} \tag{13}
$$

这给出了来自真实卷积展开的共同误差，未先假设协方差。即使两种展开精确对消，(12) 消掉的也包括同一个未知素数计数。(13) 保留混合项和低模数权的和，仍需独立控制其中一个方向。
