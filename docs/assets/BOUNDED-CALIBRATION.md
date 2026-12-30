# 从局部二阶矩到有界精确配平

整理　**Le Cao**　·　[首页](../../README.md) · [总索引](../README.md) · [数学笔记](README.md)

2026-12-27 · [数学资产库](../MATH-ASSETS.md) · [DY03 的应用与实测](../worklog/2026-12-27-calibration.md) · [C0018](../conjectures/C0018.md)

有一张目标表和一张可重配权重的候选表。每个检验只看若干列，但不同检验可以共享列。希望**只改一次各行的权重，同时消除所有检验的误差**。逐格改动会破坏先前的等式，直接求最小二乘解又可能给出负数。

这里给出一种充分条件。先对检验空间及两项乘积空间比较平方平均，再逐轮截断同一个正交投影。只要每项牵涉的坐标数有上限，误差预算就不含总列数、每列字母数、最小原子质量和检验总数。代价是这个上限的指数函数。最后一节用同一批读数给出失败证书。

**核验层次。** 第 1、2 节是自含的纸面推导。限幅到精确解、局部矩条件、张量递推和尾部排除分别有 Lean 定理。正交分解、条件读数到分量界及数论应用仍是纸面衔接。本文没有判定文献优先权。

## 1. 可直接套用的定理

取有限乘积 $\Omega=\prod_{i=1}^n\Omega_i$，参照概率 $\pi=\bigotimes_i\pi_i$，各字母概率严格为正。令 $\mathcal H$ 为非空、对子集封闭的坐标集族，$\max_{S\in\mathcal H}|S|\le k$。写

$$
V=\sum_{S\in\mathcal H}\{f(x_S)\},\qquad V^{(2)}=\operatorname{span}\{fg:f,g\in V\}.
$$

$V$ 包含常数。目标 $\mu$ 和候选 $\nu$ 是任意非负有限测度，可以有零行，也可以有不同总量。记 $\sigma f=\int f\,d\sigma$。假设

$$
\begin{aligned}
|(\mu-\pi) f^2|&\le\epsilon\,\pi f^2 &&(f\in V),\\
|(\nu-\pi) g^2|&\le\epsilon\,\pi g^2 &&(g\in V^{(2)}),\\
0\le\epsilon&\le (8\cdot27^k)^{-1}.
\end{aligned} \tag{1}
$$

**结论。** 存在一个函数 $z$，同时满足

$$
\boxed{\ \|z\|_\infty\le4\cdot27^k\epsilon\le\tfrac12,\qquad
           \nu((1+z)f)=\mu f\quad(f\in V).\ } \tag{2}
$$

若一行在 $\nu$ 中有多份，全部乘同一个因子即可。检测 (1) 时可取空间的一组基，分别把样本 Gram 矩阵夹在参照 Gram 矩阵的 $1\pm\epsilon$ 倍之间。把各个基函数平方逐一检查会漏掉交叉项。最简单的失败例见第 3 节。

### 第一步　把残差放在正确的尺度上

一轮开始时的残差是 $V$ 上的线性泛函 $\lambda$。给 $T\in\mathcal H$ 和取值 $a$，置 $u=\mathbf1_{x_T=a}/\pi_T(a)$。取

$$
V_T=\sum_{R\cap T=\varnothing,\ R\cup T\in\mathcal H}\{h(x_R)\},\qquad
b(\lambda)=\sup_{T,a,\ h\in V_T,\ \pi h^2\le1}|\lambda(u h)|.
$$

这里 $h$ 与固定的坐标无关，$u h,\sqrt u,\sqrt u\,h$ 均属 $V$。空集已能分离全部残差。若一个对称双线性型的对角误差至多 $\epsilon\|f\|_2^2$，对 $f\pm t g$ 极化、平衡两范数后，其交叉误差至多 $\epsilon\|f\|_2\|g\|_2$。因而 $b(\mu-\nu)\le2\epsilon$。

用 $\pi$ 的内积写 $\lambda(f)=\pi(g f)$，其中 $g\in V$ 是唯一代表。以下两界是整个方法的关键，$r=b(\lambda)$。

$$
\|g\sqrt u\|_2\le 3^k r,\qquad
 \|g v\|_2\le 9^k r\,\|v\|_2\quad(v\in V). \tag{3}
$$

第二界可以用于 $v=\sqrt u\,h$，即使该格的概率很小。第 2 节证明两界。

### 第二步　截断，只支付二阶矩

设 $r>0$，$M=27^k$，把 $g$ 截到 $[-Mr,Mr]$ 得 $s$。两个小量分别是换测度的损失和截断的损失。先用 (1) 在 $V^{(2)}$ 上极化，再用 (3)，得

$$
|(\pi-\nu)(g u h)|\le \epsilon\|g\sqrt u\|_2\|\sqrt u\,h\|_2\le r/8.
$$

对 $t>0$ 有 $4t\,|v-\operatorname{clip}_{[-t,t]}v|\le v^2$，在 $|v|=2t$ 取等。用柯西不等式及 (1)、(3)，

$$
\begin{aligned}
\nu\big(|g-s|u|h|\big)
&\le(4Mr)^{-1}\nu\big(|g\sqrt u|\,|g\sqrt u\,h|\big)\\
&\le\frac{(1+\epsilon)3^k9^k r^2}{4Mr}\le 3r/8.
\end{aligned}
$$

因此 $\lambda'=\lambda-\nu(s\,\cdot)$ 满足 $b(\lambda')\le r/2$。一轮只截一次，每个检验看到同一张表。若 $r=0$ 直接结束。迭代所得修正 $z=\sum_j s_j$ 一致收敛，$\|z\|_\infty\le2M b(\mu-\nu)$。所有残差趋零，故得 (2)。

ResearchBoundedCalibration 的 `bounded_calibration` 用紧集上最小的剩余误差证明同一结论，无需在形式证明里交换极限。ResearchCalibrationGram 的 `exact_of_gram` 允许把 (3) 中的 $3^k,9^k$ 换成任意两个正数 $L,R$，取 $M=LR$。它要求在给定残差范围内存在满足这两条能量界和相应二次型条件的修正。正交分解给出下面的一种构造。

### 分量在固定坐标上的大小

逐坐标把恒等算子分成取均值和减均值两个正交投影。展开得 $g=\sum_{S\in\mathcal H}g_S(x_S)$，各 $g_S$ 在 $S$ 中每轴都中心化。对 $T\in\mathcal H$ 令

$$
D_T g(a,\cdot)=\sum_{S\supseteq T}g_S(a,\cdot),\qquad
\Gamma(g)=\max_{T,a}\|D_Tg(a,\cdot)\|_{L^2(\pi_{T^c})}.
$$

先把 $g(a,\cdot)$ 投影到 $V_T$，由 $b$ 的定义其范数至多 $r$。再在 $T$ 的每一轴取“恒等减均值”。这与前一步投影交换，且结果恰为 $D_T g$。事实上，未含 $T$ 中某轴的项被消去，含 $T$ 的项剩余支撑都在 $V_T$ 内。每次减均值使逐 $a$ 的最大范数至多翻倍，故

$$
\|D_Tg(a,\cdot)\|_2\le2^{|T|}r,\qquad \Gamma(g)\le2^k r. \tag{4}
$$

把 $g(a,\cdot)$ 按 $S\cap T=U$ 分组。对应的组是 $D_Ug(a_U,\cdot)$ 在 $T\setminus U$ 上取均值，范数至多 $2^{|U|}r$。逐组求和得 $\|g\sqrt u\|_2\le3^{|T|}r$。这个步骤不要求 $S\cup T$ 仍在 $\mathcal H$ 内。

### 对两个不同函数的乘积不等式

对所有 $f,h\in V$，有

$$
\pi(f^2 h^2)\le 19^k\,\Gamma(f)^2\,\pi h^2. \tag{5}
$$

先证更细的式子。对各 $T$，定义

$$
J_T(f)(x_T)=\sum_{S\supseteq T}4^{|S|}\mathbb E_{S\setminus T} f_S^2(x_T,\cdot).
$$

无分量时为零。我们证明

$$
\pi(f^2 h^2)\le\sum_T (3/16)^{|T|}\mathbb E_T[J_T(f)J_T(h)]. \tag{6}
$$

没有坐标时取等。对一个新坐标 $y$，按该坐标的均值写 $f=a+u_y,\ h=b+v_y$，中心部分均值为零。固定剩余输入，有

$$
\mathbb E_y f^2 h^2
\le(a^2+4\mathbb E_y u_y^2)(b^2+4\mathbb E_y v_y^2)+3\mathbb E_y u_y^2 v_y^2.
$$

直接相减，右减左是 $16(\mathbb E u^2)(\mathbb E v^2)$ 加上
$2(av-bu)^2+(av-uv)^2+(bu-uv)^2$ 的均值。将第一个乘积展开，分别对剩余坐标应用归纳假设，其中涉及两次平均的项使用两个独立的 $y$。原标签 $T$ 的量从 $J_T(a)$ 变成 $J_T(a)+4\mathbb E_y J_T(u_y)$。后一项 $3\mathbb E_y u_y^2v_y^2$ 保留相同的 $y$，对应新标签 $T\cup\{y\}$。两侧各乘 4，再乘 $3/16$，恰好得 3。这给出 (6) 的完整递推。ResearchCalibrationTensor 的 `root`、`tensor`、`multiplier` 分别核验初值、递推和单侧取上界。

固定 $T$ 后上式各支撑剩下的部分仍互相正交，所以 $J_T(f)\le4^k\Gamma(f)^2$。另一侧交换求和，

$$
\sum_T(3/16)^{|T|}\pi J_T(h)
=\sum_S(19/4)^{|S|}\pi h_S^2\le(19/4)^k\pi h^2.
$$

得 (5)。代入 (4) 后 $\|g v\|_2\le(\sqrt{76})^k r\|v\|_2$，这比 (3) 的取整常数还小。

## 3. 怎样判断值不值得用

- **能直接使用。** 给任意多列、任意有限字母表和许多相互重叠的低阶边际。把 $V$ 取成这些列组上的任意函数的和。(1) 成立时，原候选表每行最多乘 $3/2$，所有所选边际都能变成目标边际。对于无重复的二进制行，得到的是有界分数权的正交表，不承诺整数重数。
- **即使直接逆出现负数也能成功。** 取 $n=2^{18}$ 个公平符号，$k=1$，$\nu$ 为偶校验均匀表，$\mu$ 为独立且各坐标均值 $2/n$ 的表。候选端在次数至 4 上完全一致。目标端在基 $1,x_1,\ldots,x_n$ 上的 Gram 偏差算子范数至多 $2/\sqrt n+4/n<1/216$，由常数行与非对角二阶项分别估计。直接逆给 $1+2\sum_i x_i/n$，在全负行等于 $-1$。式 (2) 给出全部为正的另一组权重。此例也可用符号和的正负直接构造。
- **逐格相近仍会失败。** 奇数 $n$ 的均匀表限于 $\sum_i x_i=1$。任意固定阶的各格相对误差都是 $O_k(1/n)$，由无放回抽样的下降阶乘公式直接可见。一阶均值不可能全部调成零并保持总量，因为行和恒等于 1。取 $f=1-\sum_i x_i$，立即发现 (1) 失败。
- **看不到的部分。** 若 $k$ 随规模增长，$27^k$ 是实际的限制。对全部位的联合分布、全阶字符、无放回整数子集或某个算术真表的高阶消去，需要另外的输入。

## 4. 失败时的反向检验

把候选列写成矩阵 $A$，每列可用容量 $c_x$，要求 $A t=b$，$0\le t\le c$。常数行固定剩余质量 $m=\sum(c_x-t_x)$。令 $d=Ac-b$，给各行权重 $w_i$，列得分 $s_x=\sum_i w_i d_i A_{ix}$。任何解都要求对每个实阈值 $\tau$ 有

$$
\sum_i w_i d_i^2\le \tau m+\sum_x c_x(s_x-\tau)_+ . \tag{7}
$$

左边等于 $\sum_x(c_x-t_x)s_x$。若 $c=1$ 且 $m$ 为整数，只需取最高的 $m$ 项。ResearchCalibrationCut 核验了不等式、取等条件与反证。等价的原表检验是 $\tau-s_x$。这里的固定对角权仅给必要条件，不能根据一次通过判定可行。

把 $w_i d_i$ 换成任意方向 $v_i$，左边换成 $v\cdot d$，遍历方向后即为充要条件。这是紧凸集 $A\{z:0\le z\le c,\sum z=m\}$ 的支撑函数判据。实际用途在于可先从边际差挑一个方向，直接得到短证书。[真实算术例](../worklog/2026-12-27-calibration.md)只用了 11 个素数模数。

## 5. 来源与区别

- 本地的 DY03 对偶、余类修正和[许可余类模型](../worklog/2026-12-26-dm02-dy03-methods.md)提供目标、参照概率和之前的逐格损失。[尾列平方核](../worklog/2026-12-26-pf06-rough-moments.md)提示了先在字符空间做平方平均。
- 研究台的 `MolsTen.OrthogonalArrayDerivedStrength` 涉及固定一列后的子表，`MolsTen.RaoBinaryOrthogonalArrayBound` 通过正交列给出行数限制，`TriangleLogSaving.Pf17.Masks` 中的 `PF.base_energy` 把绝对和变成一次带符号的内积。具体名称与登记摘要见[复核记录](../worklog/2026-12-27-calibration.md)。本篇没有把这些结果当作 (1) 的证明。
- [全局函数的超收缩不等式](https://arxiv.org/abs/2307.01356)研究乘积空间上限制坐标后的范数。[正权求积](https://arxiv.org/abs/2108.02848)研究给定函数空间上的正权精确性。这些是相邻方法。本文单独给出混合乘积常数、局部残差、限幅迭代及其算术用法，没有据此断言首创。
