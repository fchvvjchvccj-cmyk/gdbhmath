# 任意评分次数下的统一取样判据

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-d)　·　[E33　数位筛与平方比较](../five-research/E.md#e33)

[统一尾部公式](DIGITAL-UNIFORM.md) · [原比较的局部使用](DIGITAL-SHARP.md) · [固定次数](DIGITAL-WINDOW.md) · [达到上界](DIGITAL-COMPENSATION.md) · 计算器

## 1　只需按两套分布各算一次

给定 $n$ 位均匀概率 $\mu$，抽象取样权 $0\le g\le B$，假设 $B\to\infty$ 至多多项式增长，对所有 $\deg Q\le D$ 已知

$$
(a_0-o(1))\mathbb E_\mu Q^2\le\mathbb E_\mu gQ^2
 \le(A+o(1))\mathbb E_\mu Q^2,\qquad 0<a_0\le A<\infty . \tag{1}
$$

令 $\nu$ 为任意独立位概率，各位取 $+1$ 的概率在 $[1/2-\delta,1/2+\delta]$。给定 $0<\delta<1/2$，**评分次数 $d$ 可任取**，只需 $0\le d/n\le1/2-\delta-c_0$，$c_0>0$ 固定。允许 $d$ 没有固定的增长速度。记

$$
a=d/n,\quad p=1/2-\sqrt{1/4-\delta^2},\quad r=1/2+\delta,\quad
 \beta=\Psi(p,a),\quad v=\Psi(r,a)=\Psi(1/2,\beta),\quad
 q=\sqrt{\frac{v(1-v)}{\beta(1-\beta)}}.
$$

这里 $\Psi(u,a)=(\sqrt{u(1-a)}+\sqrt{(1-u)a})^2$。$p$ 与 $r$ 是以同一偏置为正端点时，在均匀频率和物理点上分别出现的两个旋转参数。

用[统一尾部第 1 节](DIGITAL-UNIFORM.md)的公式，在给定 $(n,u,d,B)$ 时取 $\mathscr L(z)=\log B$ 的正解，输出两数

$$
\Delta(n,u,d,B)=K(z)-n\Psi(u,d/n),\qquad
 H(n,u,d,B)=h(z) .
$$

按下面两行计算。其中第二行只需要位移。

$$
\begin{aligned}
 \Delta_1,H_1&\quad\text{取参数 } (n,r,d,B),\\
 \Delta_0&\quad\text{取参数 } (n,1/2,\lfloor n\beta\rfloor,B/A).
 \end{aligned}
$$

假定 $n$ 足够大，$B/A>1$。定义

$$
\boxed{D_* = n\beta+\frac{\Delta_1-\Delta_0}{q},\qquad
 H_*=\frac{H_1}{q},\qquad t_n=\frac{D-D_*}{H_*}.} \tag{2}
$$

第二行的向下取整也可换成任意 $n\beta+O(1)$ 的整数，两者所得 $D_*$ 相差 $o(H_*)$。

**结论。** 若 $t_n\to t\in\mathbb R$，则同时对所有上述 $\nu$ 和 $\deg P\le d,\ \mathbb E_\nu P^2=1$ 有

$$
\boxed{a_0-o(1)\le \mathbb E_\nu gP^2\le A+e^{-t}+o(1).} \tag{3}
$$

上界可以达到，即使要求原比较的两端都趋向 $A$。$A=1$ 时可用等权点集 $2^n1_E/|E|\le B$。在 $A=1$ 且 $d\ge1$ 的达到界构造中，$\mathbb E_\nu g=1+o(1)$。$d=0$ 时增量针对原始质量。

因此 (1) 要在全类上一致保留到 $o(1)$，充要条件是 $t_n\to+\infty$。要使最坏加性增量至多 $\epsilon+o(1)$，其中 $\epsilon>0$ 固定，充要条件为 $\liminf t_n\ge-\log\epsilon$。$t_n\to-\infty$ 时可以使目标上界发散。这给出所有这些次数的同一判据，有限样本在指定精度下的保证另用[投影](DIGITAL-PROJECTION.md)或[同阶矩阵](DIGITAL-CENTERED.md)核验。

## 2　证明的分区

记 $L=\log B,\ U=L-\log L,\ h=(n/U)^{1/3},\ w=hU$。原比较向物理层旋转时的参数保持在内部，因为 $\beta$ 与 0、$1/2$ 都有固定间隔。令

$$
\sigma_0^3=\frac{v(1-v)}{2\sqrt{\beta(1-\beta)}},\quad
 x_0=(3/4)^{2/3}\sigma_0,\quad b_0=3/(4x_0),\quad C_*=1/(12\pi).
$$

由[统一尾部式 (4)](DIGITAL-UNIFORM.md)在 $B/A$ 处的展开，

$$
\Delta_0=x_0 w+h\,\log(C_*/A)/(2b_0)+o(h). \tag{4}
$$

只需在该式中将 $L$ 改为 $L-\log A$，因 $2x_0/3=1/(2b_0)$。$\beta$ 的取整只付 $O(w/n)=o(h)$ 的主项变化。$H_1\gg h$，所以这种取整不会改变结论。

沿任意子列，继续取子列，可使 $a$ 收敛，并使 $d$ 固定或趋于无穷。所有估计都对端点概率全为 $r$ 的情形证明，再用[翻位和凸组合](DIGITAL-SHARP.md)。用到一致性时，可对未满足估计的最坏输入取子列。

**若 $a$ 的极限为正。** 给目标旋转也定义 $\sigma_1^3=\sqrt{r(1-r)/(a(1-a))}\,v(1-v)$，$x_1=(3/4)^{2/3}\sigma_1$，$b_1=3/(4x_1)$，$\rho=b_1/b_0$。由相同的尾部公式，

$$
\Delta_1=x_1 w+h\log C_* /(2b_1)+o(h),\qquad H_1\sim h/(2b_1).
$$

把这些量代入[线性次数的实际增量](DIGITAL-SHARP.md)，其标准化位置为

$$
\xi_n=\frac{\log C_*+t_n}{2q b_1}
       -\frac{\log(C_*/A)}{2q b_0}+o(1).
$$

故 $C_*^{1-\rho} A^\rho e^{-2b_1 q\xi_n}=e^{-t}+o(1)$。这里允许把线性次数的证明用于趋向内部一点的参数序列。该证明的链位移、局部能量和鞍点估计中，所有角度与导数都保持在所需的紧集上，极限常数连续。[达到界的构造](DIGITAL-COMPENSATION.md)中取 $\gamma=(3/4)^{1/3}$ 不依赖这些参数，其他尺度按每个 $n$ 定义，故相同证明逐项适用。

**若 $d$ 固定。** 设 $l_r=\sqrt{r(1-r)},\ l_p=\sqrt{p(1-p)}$。有 $v=r+2l_r\sqrt{d/n}+O(1/n)$，$\beta=p+2l_p\sqrt{d/n}+O(1/n)$，$q=l_r/l_p+O(1/\sqrt n)$，$H_1\asymp\sqrt{n/L}$，$\Delta_0=o(H_1)$。因此

$$
\frac{D-np}{l_p\sqrt n}=\frac{nv+\Delta_1+t_nH_1-nr}{l_r\sqrt n}+o(1/\sqrt L).
$$

由[统一尾部](DIGITAL-UNIFORM.md)与[固定次数式 (4)](DIGITAL-WINDOW.md)可知，右侧对应的尾部乘 $B$ 趋于 $e^{-t}$，标准化位置误差只改变 $o(1)$ 的对数。于是[固定次数的实际增量](DIGITAL-WINDOW.md)给出 (3)。达到原常数 $A$ 时，把常数底值换成 $A$，在尾部增添 $B-A$ 即可。

剩下 $d\to\infty,\ a\to0$。记

$$
J=H_1/h,\qquad W_1=\Delta_1 .
$$

由[统一尺度式 (7)](DIGITAL-UNIFORM.md)，$J\to\infty,\ W_1\asymp LH_1,\ W_1=O(\sqrt{nL})$。原比较的右物理边缘和目标检验位置分别为

$$
E=n\Psi(1/2,D/n)=nv+q(D-n\beta)+O(W_1^2/n),\quad
 K=E+\Delta_0=nv+W_1+t_n H_1+o(H_1). \tag{5}
$$

用到 $W_1^2/n=O(L)=o(h)$。目标在 $k>K$ 上的最大平方质量乘 $B$ 已由 (2) 的尾部公式校准到 $e^{-t}+o(1)$。需要证明，内侧由原比较控制，外侧不会再付交叉项。

## 3　目标和频率的两个尺度

沿用[链分解](DIGITAL-SHARP.md)，令 $W=U_p^{\otimes n},\ V=U_{1/2}^{\otimes n},\ VW=U_r^{\otimes n}$，$f$ 为目标输入，$\|f\|=1$。设

$$
y=VWf,\qquad l=V\Pi_{\le D}Wf,\qquad e=y-l,\qquad \|z\|_g=\|\sqrt g\,z\|.
$$

为比较 $W$ 和 $VW$ 的尾部，将[统一尾部](DIGITAL-UNIFORM.md)中使用 $p$、$r$ 的量分别附标 $p,r$。参数取各自 $\mathscr L(z)=L$ 的解。$m_r/m_p=l_r/(q l_p)=1+O(\sqrt a)$，而 $d$ 相同。对同一个 $\zeta$，对数方程为

$$
m(\sinh(2\zeta)-2\zeta)+
 \log(4\pi m\sinh\zeta(1-e^{-2\zeta})^2/c_d)=L .
$$

其中 $c_d=\sqrt{2\pi d}(d/e)^d/d!$。用 $\log\sinh\zeta$ 作变量，左端的导数至少是 $cL$，其中 $c>0$ 固定。确实第一项导数为 $4m\sinh^3\zeta/\cosh\zeta$，在解上与 $L$ 同阶。将 $m$ 从 $m_p$ 连续改到 $m_r$，对 $\log m$ 的偏导为 $T+1=O(L)$，故 $\sinh\zeta$ 的相对变化是 $O(\sqrt a)$。$\cosh\zeta-1$ 也如此。由此得到

$$
\frac{\Delta_1}{q\Delta_p}=1+O(\sqrt a),\qquad
 \frac{H_1}{q H_p}=1+O(\sqrt a). \tag{6}
$$

例如 $H_p=\sqrt{\beta(1-\beta)}/(2\sqrt{a(1-a)}\sinh\zeta_p)$。因此 $D-n\beta\sim\Delta_p$。把位移改成任意固定正倍数，对数主项 $T$ 仍与 $L$ 同阶，因为以 $\log(\cosh\zeta-1)$ 为变量时 $d\log T/d\log(\cosh\zeta-1)$ 介于两个正的绝对常数之间，由两端极限 $3/2,1$ 及连续性可见。用统一尾部式 (3) 可知 $\|e\|\le C e^{-cL}$。把位移倍数取足够大，还可使相应尾部的范数乘 $\sqrt B$ 仍指数小。

## 4　宽度比 $J\ge L^2$ 的情形

由[统一尺度式 (7)](DIGITAL-UNIFORM.md)，若 $d\gtrsim L$，$J\asymp a^{-1/6}$。若 $d=O(L)$，$\sqrt a=O(\sqrt{L/n})$。两种情形均有 $L\sqrt a\to0$，且 $w=o(H_1)$。从 (6) 得

$$
D=n\beta+\Delta_p+t_n H_p+o(H_p).
$$

因此 $B\|\Pi_{>D}W\|^2\to e^{-t}$，这里及下文范数均限制输入在次数不超过 $d$。取 $K'=E+Cw$，$C$ 为足够大的固定常数，$P'=1_{\{k>K'\}}$。原比较旋转的尾界给出 $\sqrt B\|P' V\Pi_{\le D}\|=o(1)$，而 $K'-K=o(H_1)$，所以 $B\|P'VW\|^2\to e^{-t}$。

需要对所有输入同时证明

$$
\sqrt B\|(1-P')e\|=o(1). \tag{7}
$$

两套整个空间的范数相同还不够，故按每条旋转链比较。用[统一尾部第 4 节](DIGITAL-UNIFORM.md)。在实际切口 $\zeta_p,\zeta_r$ 仍有比值趋一，因为两个切口相对各自位移只改 $O(1/L)$，而 (6) 的推导控制了 $\sinh\zeta$ 的比值。若参数趋于无穷，只需保留起点为零的链。若有界，在 $\ell\le C'/\zeta_p$ 的链上，$B$ 倍两侧平方范数一致相差 $o(1)$，均为 $e^{-t}e^{-2\ell\zeta_p}+o(1)$。余下链由反对称嵌入控制到 $O(e^{-cC'})$。必要时再取子列使这两种情形之一成立。

每条保留链上 $\sqrt B\,V\Pi_{>D}W$ 与秩一算子相差 $o(1)$，由[统一尾部式 (9)](DIGITAL-UNIFORM.md)。其左乘 $P'$ 后与 $\sqrt B\,P'VW$ 也只差 $o(1)$。对秩一算子 $S$ 和正交投影 $P'$ 有
$\|(1-P')S\|^2=\|S\|^2-\|P'S\|^2$，
因为两个输出方向对应同一个输入泛函。这就证明了每条保留链上的 (7)，先取正交直和再令 $C'\to\infty$ 即得完整结论。

故 $\|e-P'y\|_g=o(1)$，$\|P'l\|_g=o(1)$，且 $\|P'y\|_g^2\le e^{-t}+o(1)$。按窗口内外分开，交叉项为 $o(1)$。$\|l\|^2=1-o(1)$，对 $l$ 用 (1) 即得 (3)。

## 5　宽度比 $J<L^2$ 且 $J\to\infty$ 的情形

此时 $a\gg L^{-12},\ J\asymp a^{-1/6},\ W_1\asymp Jw$，仍有 $a\to0$。记

$$
\omega_1=\sqrt{r(1-r)/(a(1-a))}\asymp J^3,\quad
 \omega_p=\sqrt{p(1-p)/(a(1-a))}\asymp J^3.
$$

令 $P'=1_{\{k>K\}}$，本节证明

$$
\|e-P'y\|_g=o(1),\quad \|P'l\|_g=o(1). \tag{8}
$$

此时 $\sqrt B\|e\|$ 未必有界，(7) 的方法不再直接适用。

### 5.1　只需处理靠近原边缘的短段

先将 $e$ 限于起点 $\ell\le M W_1/\omega_1$ 的链，并将其 Walsh 次数限在 $(D,D+C_1 W_1]$，其中 $M,C_1$ 为足够大的固定数。舍去的部分即便乘 $\sqrt B$，范数仍为 $O(e^{-cL})$。次数上界由第 3 节直接得到。对链起点用反对称嵌入，只需考虑第一条被舍去的链。其 $W$ 旋转边缘为

$$
\ell+(n-2\ell)\Psi(p,(d-\ell)/(n-2\ell))
 =n\beta-\omega_p\ell+O(\ell^2/(na^{3/2})).
$$

由求二阶导数可得该余项。因为 $a\gg L^{-12}$、$W_1=O(\sqrt{nL})$，余项为 $o(h)$，且各参数只改 $o(1)$ 的相对量。在第一条被舍去的链上位移是原来的一个足够大的固定倍数，仍可用第 3 节的估计。保留范围满足 $\ell=O(w/J^2)=o(w)$。

原旋转的链边缘为 $E-\omega_0\ell+o(h)$，其中 $\omega_0=1/(2\sqrt{\beta(1-\beta)})$，因 $(|D-n\beta|+\ell)^2/n=O(L)=o(h)$。所有链可用同一个内区间 $[n-E+\epsilon w,E-\epsilon w]$，$\epsilon>0$ 固定且小。使用[内区间能量估计 (8)、(9)](DIGITAL-SHARP.md)，带宽从 $C_1w$ 改成 $C_1 W_1$，故加权平方范数至多为 $C(1+J)$ 倍无权平方范数。该因子不超过 $C(1+L^2)$，而 $\|e\|\le C e^{-cL}$，所以内区间已处理。

在两侧外区间，$l$ 的全部加权质量都可略。将其按 $D-\epsilon' W_1$ 分开，$\epsilon'$ 取小的固定正数，使 $D-\epsilon' W_1-n\beta\gg W_1$。靠近 $D$ 的部分由 $W$ 的尾界和原比较 (1) 给出。较低部分的物理边缘向内移动 $q\epsilon'W_1+o(W_1)$，这比 $w$ 大任意固定倍数，故用原旋转的任意足够大固定倍数 $w$ 的尾界，乘 $\sqrt B$ 后仍可略。这也证明 (8) 的第二式。左侧目标经反射后参数 $1-r$，边缘向内相隔正比例的 $n$，由固定间隔的鞍点衰减可略。

于是需要检查的只剩 $E-\epsilon w\le k\le K$ 的目标部分。用以上最大的允许链起点截断也不影响该处的论证，因为舍去链上的 $e$ 在 $\sqrt B$ 下可略，而 $l$ 在这些链上可单独应用刚给出的外区间估计。

### 5.2　短段内的目标系数

将链按 $jh\le\ell<(j+1)h$ 分组，物理层从 $K$ 向内按长度 $\asymp h$ 分段。记段编号 $i\ge0$，$I$ 内有 $K-k\asymp ih$，首段允许 $0\le K-k\le C h$。段数为 $O(L)$。对每一组的输出 $y$，有

$$
\sqrt B\big(\|y\|_{2,I}+h\|\Delta y\|_{2,I}\big)
 \le C J^{-1/2}\exp(C i/J-c j J^2)\,\|f_{\rm 组}\| . \tag{9}
$$

为证明 (9)，注意在这一段和整个保留的链范围，目标旋转的截止行与目标边缘的距离在 $[c W_1,C W_1]$。这是由 (5)、$w=o(W_1)$ 及目标边缘展开 $nv-\omega_1\ell+o(h)$ 得到。因而[统一尾部式 (5) 至 (8)](DIGITAL-UNIFORM.md)在此处有

$$
T\asymp L,\quad \xi\asymp 1/H_1,\qquad
 \zeta\asymp 1/(\sqrt a\,H_1)\asymp J^2/h=o(1).
$$

原链在 $K$ 处的尾部为 $(e^{-t}+o(1))/B$。保持 $\ell=0$ 将切口移到 $k$ 时，平方指数 $2nI$ 最多下降 $C(i+1)/J$。再将链起点从零移到 $\ell$，由[链导数 (12)](DIGITAL-UNIFORM.md)及 $\xi=o(\zeta),\ I=o(\zeta)$，平方指数至少增加 $c j J^2$。各前因子之间可比。在每条链上，末列的平方由该文 (9)、(10) 控制，为同处尾部的 $O(\xi\zeta)$ 倍。对向前 $m$ 列，(11) 另给出 $C e^{-c m\zeta}$ 的振幅衰减。对各列平方求和，只余 $O(\xi)$，再对长度 $O(h)$ 的区间求和，正好给出 $h/H_1=1/J$ 的因子。

对相邻差，仍用[物理层的差分积分](DIGITAL-SHARP.md)。其额外乘子的模至多 $C(|\theta|+\xi_m+1/n)$，$\xi_m$ 是向前 $m$ 列后的行衰减率。$m\le(d-\ell)/2$ 时，[统一尾部第 3.2 节](DIGITAL-UNIFORM.md)的导数界给出

$$
\xi_m\le C/H_1+C m/(n\sqrt a\,\zeta)
 \le C(1+m\zeta)/H_1,
$$

因为 $n\sqrt a\,\zeta^2/H_1\asymp L$。高斯角度的绝对积分多付 $O((n\zeta)^{-1/2})=O(1/H_1)$。$m$ 更大时用 $d\zeta\gg n^{1/2}$ 和几何衰减，直接取两项绝对值之和即可。对列和物理段作相同求和，$\Delta y$ 项额外付 $O(1/H_1)$，得 (9)。组内各链正交，因此此处使用单链算子范数的上界即可。

### 5.3　用取样规则抵消增长

用[局部平方比较 (6)、(7) 及其外侧测试向量](DIGITAL-SHARP.md)，可在上述每一组、每一段取

$$
K_{\rm test}\le C\sqrt B\, e^{-c i+C j}.
$$

细节如下。原边缘的相对位置为 $x_0+O((1+j)/U)-c_i i/U$，其中 $c_i$ 有固定正上下界，首段误差并入 $O(1/U)$。第 $j$ 组内对应的边缘只变 $O(h)$。测试使用 $C\sqrt U\exp(U G_0(\max(x,\eta)))$，$G_0(x_0)=1/2$。$G_0$ 在 $[\eta,x_0+1]$ 的导数有固定正上下界，向内截停在 $\eta$ 时已留固定余量，可将 $c$ 取小，因为 $i=O(U)$。用 $\sqrt U e^{U/2}\le\sqrt B$ 即得。由于 $j=O(U/J^2)$，上述紧区间足够。

把这一估计与 (9) 相乘，对 $i,j$ 使用三角不等式，得到

$$
C J^{-1/2}\sum_{i,j\ge0}\exp(-c i+C i/J+C j-c' j J^2)=o(1).
$$

这是因 $J\to\infty$。至此 (8) 得证。由 (5) 和统一尾部式 (2)，$\|P'y\|_g^2\le B\|P'y\|^2\le e^{-t}+o(1)$。同第 4 节可得 (3)。

## 6　次线性次数如何达到上界

在 $d\to\infty,\ a\to0$ 时，取 $K$ 如 (5)，令

$$
g=A+(B-A)1_{\{k>K+C h\}},\qquad C>0 .
$$

对任何固定 $C$，目标位移只增加 $o(H_1)$，故目标最大平方平均趋于 $A+e^{-t}$。原比较在尾部的最大增量由原旋转的 (4) 及[线性尾部](DIGITAL-EDGE.md)给出，为 $A e^{-2b_0 C}+o(1)$。因此可让 $C$ 足够缓慢趋向无穷，使原比较误差趋零并保留目标增量。$q$ 和 $\sigma_0$ 在 $a\to0$ 时有正极限，故此处的选择可行。

常数评分在目标中的增量趋零。若 $d/L\to\infty$，则 $v-r\gg\sqrt{d/n}$，普通二项尾部乘 $B$ 趋零。若 $d=O(L)$，不妨 $d\ge1$，以次数一替代 $d$，固定同一尾部概率 $1/B$ 对应的次数一目标切口记为 $K_1$，宽度记为 $H'_1$。由于尾部随评分次数不减，给定足够大的常数 $C'$，若实际切口低于 $K_1-C'H'_1$，则 $B$ 倍最大尾部至少为 $e^{C'}+o(1)$，和已经证明的 $e^{-t}+o(1)$ 矛盾。故常数评分的尾部可直接在 $K_1-C'H'_1$ 估计，由[固定次数式 (4)](DIGITAL-WINDOW.md)仅为次数一尾部的 $O(1/L)$ 倍。这一论证也适用于其他 $d\ge1$。

当 $A=1$ 要求等权时，先取 $B'=B(1-L^{-1/2})$ 替代 $B$。将 $L$ 改动 $o(1)$，由[统一尾部的导数](DIGITAL-UNIFORM.md)可知，$\Delta_1$ 只变 $o(H_1)$，$\Delta_0$ 只变 $o(h)$。对 $g$ 作[等权舍入](DIGITAL-PRODUCT.md)，再按实际均值归一。尾部支撑在均匀均值右侧正比例的 $n$ 之外，原均值与一的差指数小。因 $D/n$ 离 $1/2$ 有固定间隔，原比较误差及目标常数评分的坏事件概率可取指数小。用一次最大目标评分的期望选取好点集即可。

以上对每条参数序列给出上界，也给出逼近该界的取样规则。为说明子列论证足以选取一整列构造，可在每个 $n$ 上选取候选，使三项之和离下确界不超过 $1/n$。所用的三项为原比较偏离 $A$ 的最大值、目标最大值与 $A+e^{-t}$ 的绝对差、要求等权且 $d\ge1$ 时目标均值偏离一的绝对值。若下确界不趋零，就有一条子列有固定正下界，而前述各情形在进一步的子列上均给出趋零的构造，矛盾。

对任一固定的 $t$，将 $D_*+tH_*$ 取整只改变 $o(1)$ 的标准化位置。原比较的约束随 $D$ 增大而增强，故用固定 $t$ 的两侧及 (3) 就得到第 1 节的充要条件。若 $t_n\to-\infty$，先在每个更大的固定负位置作构造，再逐段令位置趋于负无穷，得到发散的例子。所有极限均为纸面证明。
