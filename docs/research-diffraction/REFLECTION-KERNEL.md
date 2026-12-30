# 第六轮 · 指定反射矩的双频核与带噪读数

整理　**Le Cao**　·　[首页](../../README.md) · [总索引](../README.md) · [衍射、频谱与临界距离](../contents/research-diffraction.md)

2026-12-16 · [索引](README.md) · [零点展开](REFLECTION-ZEROS.md) · [平均定理](REFLECTION-AVERAGE.md)

B、F 类。令 $e(x)=\exp(2\pi i x)$。固定 $M$ 和 $D=\lfloor M^{1/3}\rfloor$，$R=\lfloor(M-1)/(D+1)\rfloor$。下文 $P$ 可用任意列 $b$ 的多项式 $P_b$ 代换，$\mu$ 列按绝对原点制备。

## 1. 双频积分

$$
U_r(\alpha)=\sum_{D<d<M/r}\mu(d)e(rd\alpha),\qquad
 P(\alpha)=\sum_{1\le n<M}\Lambda(n)e(n\alpha).
$$

在 $\mathbb T=\mathbb R/\mathbb Z$ 上用总质量 1 的测度。正交关系逐项给出

$$
C_r=\int_\mathbb T U_r(\alpha)P(\alpha)e(-M\alpha)\,d\alpha ,
\qquad
 V=\iint_{\mathbb T^2}K(\alpha,\beta)
 P(\alpha)\overline{P(\beta)}e(-M(\alpha-\beta))\,d\alpha\,d\beta ,
 \tag{1}
$$

其中

$$
K(\alpha,\beta)=\sum_{r=2}^R rU_r(\alpha)\overline{U_r(\beta)} .
$$

它是半正定核。对角项 $d_1=d_2$ 对应
$K_0(\alpha,\beta)=\sum_r r\sum_{D<d<M/r}\mu^2(d)e(rd(\alpha-\beta))$。
用 $K-K_0$ 给出 $V_{\rm off}$，这个差核不保证半正定。注意 $K_0$ 与只取频率对角 $\alpha=\beta$ 是两件事。前者仍保留不同频率。若只取频率对角，冻结 $U_r,P$ 后 Parseval 得到

$$
\int K(\alpha,\alpha)|P(\alpha)|^2\,d\alpha
 =\sum_m\sum_r r\,|e(m\alpha)|^2 .
$$

这里已把目标 $m$ 全部相加，恰是能够利用 Davenport 的地方。指定 $M$ 时无法省去两频间的相位。

## 2. 信息比较与单行反例

|读数|保留的信息和限制|
|---|---|
|$\lvert P\rvert^2$ 与 $\lvert U_r\rvert^2$ 各自的衍射|分别给两张差分表，未固定两表的相对位置。|
|$U_r\overline P$|提供差的交叉系数。若 $U_r$ 的完整复值已知，除其零点外可除回 $P$，小振幅会放大噪声。|
|$U_r P$|这是与镜像实列的交叉谱，位置标定后直接投影到 $M$。|
|$P(\alpha)P(\beta)\overline{P(\alpha+\beta)}$|三次相位约束抵消线性相位。即使完整复双谱能同步到一个平移，仍要补相对原点。|
|$P(\alpha)\overline{P(\beta)}$|秩一矩阵给出相对频率相位。总相位对 $V$ 无影响，若还要决定 $T_s$ 的方向，可用 $P(0)>0$。|
|式 (1) 的四个因子|两列都参与且保留 Möbius 符号。一般对平移不变的四阶相关不自动给出它。|

例如取 $M=64,\ D=4$。只把 $P$ 改为单点表，第一张在 $54=64-2\cdot5$，第二张在 63。二者全部普通强度、全部复双谱和所有仅依赖位置差的高阶自相关相同。第一张 $C_2=-1$，故 $V\ge2$，第二张所有 $C_r=0$。$U_r$ 已知且未变。一条带绝对原点的复振幅在 $\alpha=1/2$ 分别为 $1,-1$。这是观测类型的反例，未要求两张表为 $\Lambda$ 或符合第五轮的区块库存。若把固定的 $\mu$ 参考列一起平移，卷积目标也要随之移动。

## 3. 无混叠网格、算子范数和尖锐噪声区间

$N\ge M$ 时，取 $\alpha=j/N$、$0\le j<N$，式 (1) 中的积分可精确换成网格平均，因为 $0<rd+n<2M$，只可能 $rd+n=M$。若 $N=M$，仍要记住这个绝对位置范围。记 $B_{rn}=\sqrt r\,\mu((M-n)/r)$，约定不满足 $1\le n<M,\ r\mid M-n,\ (M-n)/r>D$ 时取 0。则 $\sqrt{V_b}=\|Bb\|_2$。设 $P_b$ 的复采样误差的均方根至多 $\eta$，将逆变换限制在 $1\le n<M$ 所得误差为 $u$，则 $\|u\|_2\le\eta$。有

$$
|\sqrt{\widetilde V_b}-\sqrt{V_b}|
 \le\|Bu\|_2,\qquad
 \|Bu\|_2^2\le M\sum_{1\le n<M}\tau(M-n)|u_n|^2
 \le M\max_{m<M}\tau(m)\,\eta^2 . \tag{2}
$$

逐行 Cauchy 消去 $r$，每个 $n$ 至多出现 $\tau(M-n)$ 次。这比把 $R$ 个行误差上限直接相加小。记 $\sigma=\|B\|_{2\to2}$，则

$$
\sqrt{(6/\pi^2+o(1))M}\le\sigma\le\sqrt{M\max_{m<M}\tau(m)}=M^{1/2+o(1)}.
$$

下界取 $r=2$ 的行范数，用 $\sum_{d\le x}\mu^2(d)=6x/\pi^2+O(\sqrt x)$。在任意复列模型中，$\sigma\eta$ 为最优统一扰动界，取 $b=0$，误差沿最大右奇异向量，补零后作正变换可达。实矩阵也允许实向量。若两类的 $\sqrt{V_b}$ 相距至少 $\Delta$，则 $\eta<\Delta/(2\sigma)$ 充分。对于只规定两层范数值且允许任意列的模型，同一奇异向量方向上取两点，等号时可共报中点。对真算术可行集只主张充分性。

同理 $|E_{b+u}-E_b|$ 及分组负部的变化均至多
$\sigma\eta(\sum_{r\le R}\log^2 r/r)^{1/2}$，后者限实列。因为取绝对值、负部分别为 1-Lipschitz，分组再用三角不等式。此处对 $P$ 报总均方根噪声，$U_r$ 由已知整数制备。若 $U_r$ 也有误差，必须另计其线性项和乘积误差，见[零点篇](REFLECTION-ZEROS.md)。

## 4. 组间混合谱及少数投影

设 $U_s^S=\sum_{a\in\mathcal A,\ 2\le sa\le R}\log(sa)U_{sa}$，$(s,1155)=1$。则 $T_s$ 由 (1) 的第一式替换 $U_r$ 得到，$W$ 对应核 $\sum_s sU_s^S(\alpha)\overline{U_s^S(\beta)}$。带负部分时有实数对偶式

$$
\sum_s[-T_s]_+=
 \max_{0\le t_s\le1}\operatorname{Re}\int_{\mathbb T}
 \left(-\sum_s t_s U_s^S(\alpha)\right)P(\alpha)e(-M\alpha)\,d\alpha .
$$

固定一套 $t_s$ 是一个预制线性方向。最优方向依赖未知的组符号，不能把一次任意选择当作上界。若将 $B$ 的非零奇异值按降序记为 $\sigma_i$，预制前 $k$ 个右奇异向量的复内积并精确读出，则遗漏的 $\sqrt V$ 至多 $\sigma_{k+1}\|b\|_2$，对单位球所有秩 $k$ 线性观测在零报告上的最坏未见范数至少为 $\sigma_{k+1}$。后者由前 $k+1$ 个右奇异向量张成空间与观测核相交得到。这些是折合后的投影，制备及读取它们可能要用全部频率。不能把每个折合投影计作一个原始频率。
