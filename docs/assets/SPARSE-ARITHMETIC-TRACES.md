# 首迹素数平均如何进入稀疏算术读数

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-s)　·　[双边大筛与稀疏算术](../contents/2027-01-01.md#area-5)

2027-01-01 · [总篇的条件 (1)](SPARSE-ARITHMETIC-PROFILES.md) · [真实样本中实现非整数权重](SPARSE-ARITHMETIC-CODING.md) · [固定窗口](SPARSE-ARITHMETIC-WINDOWS.md) · [增长窗口](SPARSE-ARITHMETIC-GROWTH.md)

**结论。** 接受[第 XX 篇第 60 页命题 12.3](https://github.com/openai/math/blob/a2bbc6fd79ca59f967fa6599169d1e688ca75185/preprints/The-arithmetic-tensor-curve-December-30-2026/XX/paper.pdf)作为输入，固定 $\mathbb Q$ 上中心化的酉尖点表示 $\pi$，去掉有限个坏素数和充分小的素数，可取

$$
q(p)=\frac{|T_p(\pi)|^2}{p},\qquad
   \sum_{p\le x}q(p)=\log\log x+\beta+
                  O_\pi\left(\frac{x^{-1/50}}{\log x}\right).           \tag{A1}
$$

常数依赖于略去的素数。这个推论只需该命题的对角情形及核的正性。另接受[第 VII 篇第 2 页定理 1.2](https://github.com/openai/math/blob/a2bbc6fd79ca59f967fa6599169d1e688ca75185/preprints/The-arithmetic-tensor-curve-December-30-2026/VII/paper.pdf)，在好素数上有更强的逐项界 $q(p)\le d^2/p$，$d$ 是表示的秩。后者可用于把标记实现为真实整数上的读数，以及证明 $H$ 增大时的一致性。

这三篇均取 [OpenAI 仓库的同一提交](https://github.com/openai/math/tree/a2bbc6fd79ca59f967fa6599169d1e688ca75185/preprints/The-arithmetic-tensor-curve-December-30-2026)。[仓库说明](https://github.com/openai/math/blob/main/README.md?plain=1)介绍了原始研究资料的性质。下文逐条标明采用的输入，没有独立核验这些长篇手稿中的上游理论。

**先例。** 单就 (1) 而言，[Yujiao Jiang，定理 8.6，第 33 页](https://arxiv.org/pdf/2507.20653v2#page=33)已有直接表述。取底域为 $\mathbb Q$，第二个表示取对偶表示 $\widetilde\pi$，在酉归一化下好素数的首迹互为共轭。其对角误差为 $O_\pi(\exp(-c_\pi\sqrt{\log x}))$。再用[同文 (2.2) 引述的 Luo–Rudnick–Sarnak 界](https://arxiv.org/pdf/2507.20653v2#page=7)，$q(p)\ll_d p^{-2/(d^2+1)}$，即具备 (1) 的点态条件。使用这一先例时无需引入算术张量曲线。普通 Dirichlet 特征在好素数上恒有 $|T_p|^2=1$，回到经典素数调和和。这里将 (A1) 的幂次误差、扩展的输入范围与新推导的应用分开记录。

## 1　逐项对照核和归一化

按第 XX 篇第 3.1 节，$\pi$ 在正实中心上平凡，$T_p$ 是好素数处酉归一化的 Satake 特征值之和。取使表示有非零主同余不变量的层级 $M$，这在原文记作 $L$。设 $a=1/40$，$b=1/50$，$\delta=Y^{-a}$。原文 (12.2) 用

$$
\psi(v)=\frac{35}{32}\max(0,1-v^2)^3,\qquad
 B_Y(p)=\frac{\log p}{Y\delta}\,
             \psi\left(\frac{p/Y-1}{\delta}\right).
$$

直接积分得 $\int_{-1}^1\psi(v)\,dv=1$。对两个秩不超过 $N$ 的中心化酉尖点表示 $\sigma,\tau$ 及 $\pi=\sigma|\det|^{it}$、$\pi'=\tau|\det|^{iu}$，取共同层级和原文的 $Q=\max(Q(\pi),Q(\pi'))$，命题 12.3 给出

$$
\sum_{p\nmid M} B_Y(p)T_p(\pi)\overline{T_p(\pi')}
     ={\bf1}_{\sigma\simeq\tau}Y^{-i(t-u)}+O_N(QY^{-b}),
       \qquad Y\ge\max(4M,2^{40}).                                   \tag{A2}
$$

以下取对角。记 $A_p=|T_p(\pi)|^2$。在 $Y=p$ 处保留一项，得

$$
q(p)=A_p/p\ll_N (1+Qp^{-b})p^{-a}/\log p .               \tag{A3}
$$

因此可以先去掉 $p\le P_0$ 和 $p\mid M$，保证 $q<1$，亦可使 $q<1/2$。对非素数和去掉的项置零。固定 $Y_0\ge\max(4M,2^{40},2P_0+2)$。下文只对保留的素数求和。由于 $\delta\le1/2$，在 $Y\ge Y_0$ 时 (A2) 不受删去小素数的影响，左边写成 $1+E(Y)$。

## 2　端点、核的总质量与常数

**先估局部质量。** 对任意固定 $C>0$ 和充分大的 $X$，

$$
\sum_{|p-X|\le C X^{1-a}}q(p)\ll_{\pi,C}\frac{X^{-a}}{\log X},
 \qquad
 \sum_{X<p\le2X}q(p)\ll_\pi\frac1{\log X}.                            \tag{A4}
$$

以 $Y\asymp X$ 为中心，在 $|p-Y|\le Y^{1-a}/2$ 上 $\psi$ 有正下界。于是 $B_Y(p)A_p\gg X^a\log X\,q(p)$。第一段用有界多个这样的区间覆盖，第二段用 $O(X^a)$ 个。由第二式按二进段相加还得
$\sum_{p>x}p^{-a}q(p)\ll_\pi x^{-a}/\log x$。

**再算积分。** 置

$$
k_x(p)=p\int_{Y_0}^x B_Y(p)\frac{dY}{Y\log Y}.
$$

对 $p>2Y_0$，$k_\infty(p)$ 含完整支持。令 $v=(p-Y)Y^{a-1}$，则

$$
\frac{dv}{dY}=-Y^{a-1}\big(1+(1-a)vY^{-a}\big),\qquad
 p/Y=1+vY^{-a}.
$$

在支持上 $Y\asymp p$，换元单调，写 $Y=Y(v)$，有

$$
k_\infty(p)=\int_{-1}^1 \psi(v)
       \frac{\log p}{\log Y}\frac{1+vY^{-a}}{1+(1-a)vY^{-a}}\,dv
       =1+O(p^{-a}).                                                   \tag{A5}
$$

改变带宽产生的分母不可遗漏。由 (A4) 知
$C_*=\sum_p q(p)(k_\infty(p)-1)$ 绝对收敛，包含下端点处有限个不完整的核。又 $0\le k_x\le k_\infty$，$p<x-x^{1-a}$ 时已收齐，$p>x+x^{1-a}$ 时尚未进入。这里用到 $Y\pm Y^{1-a}$ 在积分段上都递增。中间整段用 (A4)，包括恰好等于端点的素数。于是

$$
\begin{aligned}
 \int_{Y_0}^x(1+E(Y))\frac{dY}{Y\log Y}
    &=\sum_p q(p)k_x(p)\\
    &=\sum_{p\le x}q(p)+C_*+O_\pi(x^{-a}/\log x).
 \end{aligned}                                                         \tag{A6}
$$

有限积分只含有限多个素数。$\int_{Y_0}^\infty E(Y)dY/(Y\log Y)$ 绝对收敛，尾部至多 $O_N(Qx^{-b}/\log x)$。因此 (A1) 成立，且

$$
\beta=-\log\log Y_0+
             \int_{Y_0}^\infty E(Y)\frac{dY}{Y\log Y}-C_* .
$$

因为 $b<a$，最终精度取决于 (A2)。论证在接受 (A2) 后没有另用第 VII 篇，不能据此断言 (A2) 的上游证明与第 VII 篇无关。

## 3　多个首迹及高次组合

**只给 (A2) 时。** 取固定有限个两两不同构的中心化酉尖点表示，写 $T(p)$ 为首迹列向量。对任意固定非零半正定 Hermite 矩阵 $U_i$，置

$$
q_i(p)=T(p)^*U_i T(p)/p .
$$

取共同层级，删去有限个小素数使 $\sum_i q_i(p)<1$。把 (A2) 展开成矩阵二次型，得平滑主项 $\rho_i=\operatorname{tr}U_i>0$。左边非负，故第 2 节逐字适用，(A1) 中的 $\log\log x$ 乘上 $\rho_i$。若首迹列中有重复表示，先把重复坐标合并再算迹。取 $\left|T_p(\pi_1)-2T_p(\pi_2)\right|^2$ 就有 $\rho=5$。

若同一个中心化表示用了两个不同的扭转，交叉项会出现 $Y^{-i(t-u)}$。固定 $t\ne u$ 时积分的尾部由分部积分得 $O(1/(|t-u|\log x))$。在核误差上可用两个对角和的平均控制交叉项的绝对值。这样对固定频差仍有常数加 $o(1)$，对于趋零的频差没有上述一致性，任意阶窗口展开也不由这个界给出。

**另接受[第 XVIII 篇第 21 页引理 4.2](https://github.com/openai/math/blob/a2bbc6fd79ca59f967fa6599169d1e688ca75185/preprints/The-arithmetic-tensor-curve-December-30-2026/XVIII/paper.pdf)时。** 在该篇的紧群 $K$ 上令 $f$ 为有限维连续表示特征标的固定有限线性组合。记 $\gamma_p$ 为变形之前几何 Frobenius 提升的紧分量。引理给出任意 $I\subset[2,X]$ 区间上的

$$
\sum_{p\in I}(\log p) f(\gamma_p)
       = |I|\rho_f+O_f(\sqrt X\log^2 X),\qquad
                 \rho_f=\int_K f(k)\,dk .                              \tag{A7}
$$

Haar 测度取概率归一化，端点开闭任意。取权 $1/(t\log t)$ 分部求和，误差的端点及尾积分分别是 $O_f(x^{-1/2}\log x)$ 和
$O_f(\int_x^\infty t^{-3/2}\log t\,dt)$。因此

$$
\sum_{p\le x}\frac{f(\gamma_p)}p
     =\rho_f\log\log x+\beta_f+O_f(x^{-1/2}\log x).                    \tag{A8}
$$

取 $f$ 非负且不恒为零就有 $\rho_f>0$，且紧性给出有界性。

将 (A7) 用于给定 $\pi$ 时，需在同一标记下识别表示和 Frobenius。按 XX 命题 3.1 的约定，中心化的 $P_\pi$ 时间分量平凡，$V_\pi=P_\pi^\vee$。在无分歧处，算术提升取逆成为几何提升，故 $\operatorname{tr}V_\pi(z_p)=\chi_{P_\pi}(\gamma_p)$。这与 XVIII 引理 4.2 证明中取对偶的方式一致。若没有这一共同识别，(A8) 只对它本身的紧群数据使用。有限个例外只改常数。

举例，$f=|\chi_{P_\pi}|^4$ 时，若 $P_\pi\otimes P_\pi=\bigoplus_\tau m_\tau\tau$，正交性给出

$$
\rho_f=\dim\operatorname{End}_K(P_\pi\otimes P_\pi)
                  =\sum_\tau m_\tau^2.
$$

当 $d>1$ 时，对称平方和外平方都非零，故 $\rho_f\ge2$，具体数值依赖分解。**即使不采用 (A7)**，在已具备共同识别和张量积分解时，每个 $\tau$ 对应中心化尖点表示，故也可把 $|\sum m_\tau\chi_\tau|^2$ 代回 (A2)。这样误差改成 (A1) 的量级。

第 XVIII 篇第 4 节的定理 4.1 则对有限个对偶封闭、$n_\chi>0$ 的标签，在给定对偶相容性、零常数项和范数界等条件下，选择同一批角度变形以同时逼近指定密度。它改变欧拉因子。此处要对原始素数值作平均，故只抽取其引理 4.2。该定理没有提供整数样本上的同余独立性。

## 4　对读数的可检验推论

设 $q(p)=f_p/p$，取上面的非负权重，略去有限个小素数以保证 $q<1/2$。记
$K_f=\lim_{x\to\infty}(\log x)^{\rho_f}\prod_{p\le x}(1-q(p))$。
在独立模型中，对**实际命中的素数**计算 $E_r$ 和 $H_j$，记 $Q$ 为半径 $\varepsilon=e^{-L}$ 的最大区间概率。

* 对 $r\ge2$，由[算例 1](SPARSE-ARITHMETIC-EXAMPLES.md)，唯一主峰中心为零，

$$
Q_{E_r}(\varepsilon)\sim
             K_f\,\frac{\rho_f^{r-1}}{(r-1)!}
                         \frac{(\log L)^{r-1}}{L^{\rho_f}} .           \tag{A9}
$$

  因而四次迹权的集中指数能读出上述张量平方的交换代数维数。
* 对 $f_p=|T_p(\pi)|^2$，$\rho_f=1$。取 $H_j=\sum p^{-j}+E_2$，整数 $j\ge2$，则

$$
Q_{H_j}(\varepsilon)\sim K_f(2+\log(j-1))/L .
$$

  空表的积分仍是[算例 2](SPARSE-ARITHMETIC-EXAMPLES.md)中的值，非空表化简分母唯一，积分为 1，且赔率乘积小于 1，故主峰中心仍唯一在零。

上述公式还可用于[数字判定的整数和素数样本](SPARSE-ARITHMETIC-CODING.md)，此时需要有界 $f_p$。普通的 $p\mid n+i$ 只给一个余数，原来的哥德巴赫窗口仍用 $1/p$。将 $T_p$ 放进**读数的系数**另需重新验证交换、有限维和高度分离条件。这里改变的仅是选择概率。

## 5　何时保留任意固定阶的展开

[固定窗口篇 (W2)–(W4)](SPARSE-ARITHMETIC-WINDOWS.md)中的概率假设可放宽为

$$
q(p)\ll p^{-\sigma},\qquad
 \sum_{p\le x}q_i(p)=\rho_i\log\log x+\beta_i+
                    O_A((\log x)^{-A})\quad(\text{每个固定 }A>0),      \tag{A10}
$$

保留 $q<1$、$\rho_i>0$ 及该篇的全部读数条件。逐点的 $q_i(p)=\rho_i/p+O(p^{-1-\delta})$ 通常不适用于迹权。以下是替换证明所需的全部估计。

1. 由 (A10)，$\sum_{X<p\le2X}q(p)\ll1/\log X$。故对 $\alpha>0$，
   $\sum_{p>T}q(p)p^{-\alpha}\ll T^{-\alpha}/\log T$，
   $\sum_{p>T}q(p)^2\ll T^{-\sigma}/\log T$。前缀对数高度的指数矩仍用 $\sum_{p\le M}q(p)\log p=O(\log M)$。
2. 删除最大位置或中段命中的赔率界改为 $O(M^{-\sigma})$。远处固定表的尾界改为 $O((1+\log M)^s M^{-\sigma})$，将 $M=L^B$ 的 $B$ 取大即可。跳过概率的对数一次项直接用 (A10)，二次误差由第 1 点控制。
3. 在 $p>z$ 上，允许类别的独立泊松均值取**原来的** $q_i(p)$。条件化和多重命中造成的总失配概率为 $O(\sum_{p>z}q(p)^2)$。在窗口篇 (W7) 的变量下，用 (A10) 对任意子区间两端作差，误差为 $O_A(L^{-A})$，原子端点由幂次点态界控制。小跳幅的期望仍是 $O(a/L)$。其后只需区间误差，因此 (W3) 的系数完全保留。

(A1)、(A8) 以及上引 Jiang 对角估计都足够。单独的 $o(1)$ 不能推出这里的任意阶精度。展开针对独立模型。实际样本的主项转移不自动给出同样的高阶余项。
