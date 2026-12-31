# 看过目标再选乘积区间，七类真实候选的小模数分布

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-p)　·　[11　小模数识别与查询下界](../INDEX.md#t11)

2026-12-16 · [数学资产库](../MATH-ASSETS.md) · [七类候选的来源](../cross-field/RESIDUE-STATES.md) · [双因子余数篇](RESIDUE-PAIR-DISTRIBUTION.md) · [同时配权与整数选行](PRIME-REMAINDER-DESIGNS.md)

原余数态笔记对幂次范围内的许多模数使用预印本输入，直接去掉对数权时保留 $O(1/\log X)$ 相对误差。这里把模数限制在任意固定对数幂，直接对无权计数做圆法，得到任意固定对数精度，且同一批好目标上不用再剔除模数。固定盒的无权结论与同期 [因子盒篇](FACTOR-RESIDUE-BOXES.md) 有重合。这里允许在看过目标和模数之后，再选任意一个达到指定宽度的补数区间，也允许区间随目标移动。下文使用经典素数估计和项目已有小弧定理，不用原篇的幂次模数假设。纸面推导，未作 Lean 核验。

## 1. 真实支撑与结论

令 $X$ 为大整数，$L=\log X$，$0.9X<N\le X$ 为偶数。选择固定的正实向量 $(v_1,\ldots,v_k)$，坐标互异，总和 1，允许 $k=1$。令

$$
I_i=\big((.60)^{1/k}X^{v_i},(.65)^{1/k}X^{v_i}\big],
\quad q=p_1\cdots p_k,\quad p_i\in I_i\cap\mathbb P,\quad N-q\in\mathbb P .
$$

记这些 $q$ 构成的集合为 $\mathcal A_{\mathbf v}(N)$。各段最终不交，每个 $q$ 只计一次。恒有 $.60X<q\le.65X$、$.25X<N-q<.40X$。当 $k=1$ 时也直接使用这个硬区间，全部行等权。以下七组来自[原表](../cross-field/RESIDUE-STATES.md)，整个论证也适用于任意预先固定的有限组。

| 因子个数 | 指数向量 |
| --- | --- |
| 1 | $(1)$ |
| 2 | $(.45,.55)$ |
| 3 | $(.26,.31,.43)$、$(.26,.35,.39)$、$(.29,.31,.40)$、$(.26,.27,.47)$ |
| 4 | $(.242,.245,.248,.265)$ |

令 $\mathcal U_N(d)=\{a\bmod d:(a(N-a),d)=1\}$，$s_d=|\mathcal U_N(d)|$。写
$\mathfrak S(N)=\prod_p(1+c_p(N)/(p-1)^2)$，$c_p(N)=p\mathbf1_{p\mid N}-1$。对偶数 $\mathfrak S(N)\gg1$。令

$$
J_{\mathbf v}(N)=
\int_{\prod_i I_i}\frac{\prod_i (dy_i/\log y_i)}
{\log(N-\prod_i y_i)}
\asymp_{\mathbf v}\frac{X}{L^{k+1}}.
$$

**命题。** 固定 $B,A,R>0$。除 $O(XL^{-R})$ 个偶数 $N$ 外，对全部上述类别、$1\le d\le L^B$ 及每个 $a\in\mathcal U_N(d)$，同时有

$$
\#\{q\in\mathcal A_{\mathbf v}(N):q\equiv a\bmod d\}
=\frac{\mathfrak S(N)J_{\mathbf v}(N)}{s_d}
\big(1+O(L^{-A})\big).
\tag{1}
$$

不允许的类内计数精确为零，因为所有素数都大于 $L^B$。取 $d=1$ 作分母，均匀抽行时每个允许类的概率为 $(1+O(L^{-A}))/s_d$。

## 2. 无权小弧估计

固定一类和一个格子。令 $e(x)=\exp(2\pi ix)$，

$$
S(t)=\sum_{X/5<p\le X/2} e(pt),\qquad
T(t)=\sum_{\substack{p_i\in I_i,\ \prod p_i\equiv a\bmod d}} e(t\prod p_i),
$$

两和只取素数。计数是 $ST$ 的第 $N$ 个傅里叶系数。大弧以分母 $r\le Q=L^C$ 的既约分数为中心，半径 $Q/X$，按圆周计。其余记为 $\mathfrak m$。对任意 $F>0$，选充分大的固定 $C$，有 $\sup_{\mathfrak m}|S|\ll XL^{-F}$。

具体地，对所有 $X/5\le y\le X/2$ 用[固定版本 GoldbachEstermann.uniformMinorSum](https://github.com/CGandGameEngineLearner/goldbach-proofs/blob/c6a5a42cd0b842eec733443a0beacaa839792dba/lean/Conjectures/Goldbach/VinogradovPolylogMinorSaving.lean)的真素数对数权结论，参数 $n=\lfloor y\rfloor$。该定理所用大弧全包含在本篇大弧中，因其分母上限及半径乘 $X$ 都是固定对数幂。对各前缀的界用 $1/\log y$ 部分求和即得所需无权界。由唯一分解，$\int_0^1|T|^2\le X$。故

$$
\sum_N\left|\int_{\mathfrak m}S(t)T(t)e(-Nt)\,dt\right|^2
\ll X^3 L^{-2F}.
\tag{2}
$$

没有把带权的最终结论直接除以某个代表性的对数乘积。

## 3. 大弧连续部分

令 $t=u/r+\beta$，$(u,r)=1$。对固定的 $B,C$ 和任意固定 $P>0$，可用 [Siegel–Walfisz 估计，Thorner–Zaman 第 3 页](https://arxiv.org/pdf/2108.10878#page=3)并作部分求和。相位在每个单变量区间的总变差为 $O(Q)$，模数 $[d,r]\le L^{B+C}$，各变量对数都与 $L$ 同阶。得到

$$
\begin{aligned}
S(t)&=\frac{\mu(r)}{\varphi(r)}I(\beta)+O(X L^{-P}),&
I(\beta)&=\int_{X/5}^{X/2}e(\beta x)\frac{dx}{\log x},\\
T(t)&=\frac{B_{r,u}}{\varphi(d)}K(\beta)+O(X L^{-P}),&
K(\beta)&=\int_{\prod I_i}e(\beta\prod y_i)\prod_i\frac{dy_i}{\log y_i}.
\end{aligned}
\tag{3}
$$

$B_{r,u}$ 是模 $[d,r]$ 均匀单位 $b$ 在 $b\equiv a\bmod d$ 条件下 $e(ub/r)$ 的期望。因为各坐标单位独立均匀时乘积仍均匀，指定乘积一个单位类的代价只有一次 $1/\varphi(d)$。逐坐标替换积累的固定对数幂损失由预先提高精度吸收。

两个积分都 $\ll X/(1+X|\beta|)$，对 $K$ 固定其余变量后在一维积分即可。全轴上 $I K$ 的第 $N$ 个逆变换正是 $J_{\mathbf v}(N)$，因为 $N-\prod y_i$ 在第一积分的内部。延长每项积分的误差为 $O(X/Q)$，合并时先乘下节已经对 $u$ 求和的系数。

## 4. 含素数幂的模数与共同例外集

只需考虑平方自由的 $r$，写 $r=sm$，$s\mid\operatorname{rad}d$，$(m,d)=1$。记 $c_j(x)=\sum_{u\bmod j}^{*}e(ux/j)$。由中国剩余定理，指定 $b\bmod d$ 后 $b\bmod s$ 固定，$b\bmod m$ 在单位中均匀。乘反演相位再遍历分子后，系数为

$$
\frac1{\varphi(d)}
\frac{\mu(s)c_s(a-N)}{\varphi(s)}
\frac{\mu(m)^2c_m(N)}{\varphi(m)^2}.
\tag{4}
$$

$\ell\mid d$ 处求和给出 $1-c_\ell(a-N)/(\ell-1)=\ell/(\ell-1)$。与原奇异级数局部因子相比，再乘 $1/\varphi(\ell^b)$，其中 $\ell^b\parallel d$，结果恰为 $1/(\ell^{b-1}(\ell-1))$ 或 $1/(\ell^{b-1}(\ell-2))$，分别对应 $\ell\mid N$ 或 $\ell\nmid N$。所以全系数和为 $\mathfrak S(N)/s_d$。

为说明补全的统一性，可沿用[类对篇第 4 节](RESIDUE-PAIR-DISTRIBUTION.md)。模 $s$ 的因子模长至多 1，$s$ 至多有 $d$ 种。对平方自由的 $m$，$|c_m(N)|\le(m,N)$，后者在本区间的平均 $\ll\tau(m)$，且 $\sum_{m\ {\rm squarefree}}\sqrt m\,\tau(m)/\varphi(m)^2<\infty$。因此 (4) 的绝对和平均 $\ll d$，而 $sm>Q$ 的尾和平均 $\ll d\sqrt{d/Q}$。延长积分和补全级数的平均误差合计 $\ll X(d/Q+d\sqrt{d/Q})$。

先把目标绝对误差定为 $XL^{-T}$，取 $T>A+B+\max k+2$。所有格子只有 $O(L^{2B})$ 个。依次放大 $F,C,P$，对 (2) 用二阶矩，对上段平均误差用一阶矩，再取并集，即得 (1)。这一步保留了对目标的平均，不能用于预先指定的例外点。

## 5. 事后选择乘积区间

固定 $C_1>0$，给任意实区间 $J\subseteq(.60X,.65X]$，长度为 $\lambda X$，$\lambda\ge L^{-C_1}$。端点开闭任意。将主项 $J_{\mathbf v}(N)$ 的积分限制在 $\prod_i y_i\in J$，记为 $J_{\mathbf v}(N;J)$。在同一份例外集以外，对所有 $N,d,a$ 和七类候选以及**全部**这样的 $J$，有

$$
\boxed{\displaystyle
\#\{q\in\mathcal A_{\mathbf v}(N)\cap J:q\equiv a\bmod d\}
=\frac{\mathfrak S(N)J_{\mathbf v}(N;J)}{s_d}(1+O(L^{-A})),\quad
J_{\mathbf v}(N;J)\gg_{\mathbf v}\frac{\lambda^k X}{L^{k+1}} .}
\tag{5}
$$

**下界在端点同样有效。** 将 $y_i$ 除以 $X^{v_i}$，各区间变成同一个固定区间 $(.60^{1/k},.65^{1/k}]$。令 $u$ 为 $J/X$ 中点，取每个新坐标都在 $u^{1/k}$ 附近、半径为 $c_k\lambda$ 的小盒。根函数的导数在固定段上有正下界，乘积的各偏导有固定上界。故 $c_k$ 取得足够小，这个盒同时满足原来的坐标限制和新的乘积限制。还原体积即得下界。靠近角点时不能一概把 $\lambda^k$ 换成 $\lambda$。

**统一性。** 先要求绝对误差 $O(XL^{-T_0})$，其中 $T_0>A+B+k+1+kC_1+2$，对所有类别取最大值。按间距至多 $XL^{-T_0-3}$ 在乘积轴上设 $O(L^{T_0+3})$ 个网格端点，先对每个前缀证明估计。在 $T(t)$ 中加上乘积的前缀限制，(2) 不变。在 (3) 中逐坐标替换时，固定其他正坐标，乘积限制仍给一个区间，故同样得到带限制的积分。积分衰减亦只用到这个区间上的分部积分，(4) 未变。网格点数是固定对数幂，先定 $T_0$ 再把小弧和大弧精度提高，例外集并集仍为 $O(XL^{-R})$。

对两个相邻网格端点之间任意截点，无权计数至多相差 $XL^{-T_0-3}+2$，因为每个整数只出现一次。积分方面固定其他坐标，乘积落在该小段中的体积 $\ll XL^{-T_0-3}$，而 $\mathfrak S(N)\ll\log(2N)$，后者也可由 $\mathfrak S(N)\ll N/\varphi(N)$ 和约数展开得到。故任意截点都可用。两个前缀相减，再用上面的体积下界即可得到 (5)。

**判别推论。** 取固定正整数 $t$ 和固定实数 $b>0$，每个隐藏行允许至多 $t$ 次相干查询 $d\le L^b$。先指定同一个允许区间 $J$，在各类落入 $J$ 的行内等概率抽样。用 (5) 取 $B=2tb$、$A$ 任意大，代入[相干余数篇式 (2)](COHERENT-REMAINDERS.md)，在任意预定对数幂的独立抽行预算内，任意两类等先验的判别优势比任意预定的负对数幂还小。各指数先固定，例外集和充分大起点可依赖它们。没有给出增长次数下的同等结论。若由自然抽出的行自行决定它落在哪一格，格号的概率也可能随类别改变，须另行处理，见[按格选行](PRIME-REMAINDER-DESIGNS.md)。
