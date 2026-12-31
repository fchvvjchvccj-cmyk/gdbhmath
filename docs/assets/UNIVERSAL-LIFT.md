# 跨赋范空间的最优恢复与同读数解释数

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-u)　·　[C117　测量设计与统一恢复](../five-research/C.md#c117)

[不等尺度与分组](GROUPED-LIFT.md) · [两个空间之间的迁移代价](SPACE-TRANSFER.md) · [标量与逐点目标](OPTIMAL-LINEAR-RECOVERY.md) · [固定目标空间的方向法](TARGET-NORMALS.md)

设一批未知量各自可以是一个实数、一段采样序列、一幅图像或其他有限维实向量。各项在同一个赋范空间内，测量只对项作实线性组合。目标之间也可有线性约束。若希望保证能跨越**所有有限维实赋范空间**，下面的两步法达到精确最优。先找一份与读数相容、所需误差尺度最小的解释，再用预先求得的实矩阵组合它。离线只需一个线性规划，规模不依赖每项内部的维数。

与此相邻的研究包括 [Foucart 的向量值函数最优预测](https://foucart.github.io/publi/OR_Multivalued_v_final.pdf#page=1)与 [Basso 关于绝对 Lipschitz 延拓和投影常数的工作](https://arxiv.org/abs/2104.14238)。本文关注下列特定量词、同读数份数和最坏空间的显式构造，所有主张均在文中证明，不据此断言首创。

## 1　模型与最优值

固定实矩阵

$$
A\in\mathbb R^{j\times d},\quad D\in\mathbb R^{m\times d},\quad
 B\in\mathbb R^{s\times d},\quad C\in\mathbb R^{s\times p}
$$

和 $c\in[0,\infty)^j,\ t\in(0,\infty)^s$。令 $E$ 遍历有限维实赋范空间，未知量 $x\in E^d$，读数 $y=Dx\in E^m$，输出 $f_E(y)\in E^p$。矩阵作用在外层下标。对所有 $x$ 和所有 $\varepsilon\ge0$，要求

$$
\|(Ax)_l\|\le c_l\varepsilon\ (\forall l)
  \quad\Longrightarrow\quad
  \|(Bx-C f_E(Dx))_i\|\le L t_i\varepsilon\ (\forall i).                    \tag{1}
$$

估计器可知 $E$ 及其范数，不能看见实际 $\varepsilon$。$c_l=0$ 是精确等式。带噪测量也可写成此形式，例如把误差本身放入 $x$，再由 $D$ 将它加进读数。

- $L_\infty$ 为对每个 $E$ 都存在某个函数满足 (1) 的最小通用常数。允许非线性、非连续规则。
- $L_N$ 为如下有限检验的最小通用常数。任取 $E$ 及 $N$ 份解释 $x^1,\ldots,x^N$，满足 $Dx^1=\cdots=Dx^N$ 和 $\|(Ax^a)_l\|\le c_l$。只要求对这批解释存在一个共同输出 $u\in E^p$，使 $\|(Bx^a-Cu)_i\|\le L_N t_i$。允许重复，故也覆盖更少份。这里的尺度统一为一。
- $L_{\rm lin}$ 将 (1) 限制为读数的实矩阵组合 $f_E(y)=Ky$。即便允许各空间另选线性算子 $E^m\to E^p$，通用值也相同，因一维空间已强制下述线性代价。

这些值是跨空间的最坏保证。对于一个事先固定的 $E$，最好的常数可能更小。固定 $N$ 的共同输出可依赖这批解释，只有 $L_\infty$ 和 $L_{\rm lin}$ 对应仅输入读数的规则。

## 2　两个矩阵恒等式

记 $|v|_c=\sum_l c_l|v_l|$。取 $U,V\in\mathbb R^{s\times j},\ H\in\mathbb R^{s\times m},\ P\in\mathbb R^{p\times d}$，要求

$$
B=HD+UA,\qquad HD=CP+VA .                                      \tag{2}
$$

对 $N\ge2$ 令 $a=1/N$，对 $\infty$ 令 $a=0$。

**定理一。** 对有限 $N\ge2$ 及 $\infty$ 同时有

$$
L_N=\min_{(2)}\ \max_i
       \frac{|U_i+aV_i|_c+(1-a)|V_i|_c}{t_i}.                              \tag{3}
$$

另有

$$
L_1=\min_{B=CP+UA}\max_i\frac{|U_i|_c}{t_i},\qquad
 L_{\rm lin}=\min_{B=CKD+UA}\max_i\frac{|U_i|_c}{t_i}.                       \tag{4}
$$

空可行集取无穷。均为线性规划，绝对值用两条不等式即可处理。有理输入且显式给出矩阵时，可用多项式位复杂度的线性规划算法求解。$N$ 仅在系数中出现，输入成本按其二进制长度计。

**有限份的上界。** 取 $\bar x=N^{-1}\sum_b x^b$，共同输出 $P\bar x$。因为读数相同，

$$
Bx^b-CP\bar x=(U+aV)Ax^b+aV\sum_{\ell\ne b}Ax^\ell .
$$

逐行用三角不等式即得 (3) 的上界。$N=1$ 直接用 $Px^1$。

**不限份数的规则。** 取 $a=0$ 的最优矩阵。在所有 $D\widehat x=y$ 且满足先验的解释中，取所需尺度最小的一份 $\widehat x$，输出

$$
f_E(y)=P\widehat x.                            \tag{5}
$$

确有最小者。固定读数下 $A\widehat x$ 遍历有限维仿射子空间，闭且与任一有界尺度的先验盒相交时交集紧。无任何可行解释的读数可取零。由于 $\widehat x$ 所需尺度不超过实际尺度，

$$
Bx-CP\widehat x=UAx+VA\widehat x .
$$

这证明对所有未知尺度同时有效。没有要求最小者唯一，也没有把最小尺度解释本身当作最终估计。若只要求已知单位尺度的普通规则，其通用常数同样为 $L_\infty$，下界只用单位尺度。

**有限性。** $N\ge2$、$\infty$ 和直接线性规则同时有限的充要条件是

$$
B(\ker A)\subseteq{\rm im}\,C,\qquad B(\ker A\cap\ker D)=0 .             \tag{6}
$$

第一项失败时一份可任意放大的标量解释已不可能，第二项失败时用同读数的零与非零解释。反之先在 $D(\ker A)$ 上定义 $D v\mapsto Bv$，按 (6) 可线性提升到 $K Dv$ 使 $CKDv=Bv$，再扩充 $K$。$B-CKD$ 在 $\ker A$ 上为零，故可写作 $UA$。对一份解释只需第一项。宽度为零的先验不妨仍保留在 $A$ 中。

## 3　把对偶证书变成同读数反例

写 $\langle U,V\rangle$ 为逐项乘积之和。规划 (3) 的对偶最大化 $\langle B,X\rangle$，变量为 $w_i\ge0,\ \sum_i w_i t_i\le1$ 以及 $X,Z\in\mathbb R^{s\times d}$，约束为

$$
\begin{aligned}
  &(X-Z)D^\top=0,\qquad Y=aX+(1-a)Z,\qquad C^\top Y=0,\\
  &|(XA^\top)_{il}|,\ |(ZA^\top)_{il}|\le w_i c_l.                           \tag{7}
 \end{aligned}
$$

用 $X,Y$ 分别乘 (2) 中的两个等式，$H,P$ 自由给出第一行。把原变量改成 $U+aV,(1-a)V$，对应对偶系数为 $XA^\top,ZA^\top$。每行代价约束设乘子 $w_i$，对绝对值取对偶得到第二行。非负总代价变量对应 $\sum_i w_i t_i\le1$。这给出完整对偶，有限时由强对偶取等。对 $L_1$ 取 $Z=X$，只须 $C^\top X=0$。对 $L_{\rm lin}$ 只须 $C^\top X D^\top=0$ 及 $X$ 的逐项约束。后一式也直接给出标量输入下的线性代价，因为某行线性泛函在 $\{|Ax|\le c\}$ 上的上界等于用 $A$ 的行表示它的最小加权绝对值和。

**零权。** 对 (7) 的有限最优值可令零权行的 $X,Z$ 为零。先在 $A(\ker D)$ 上取值于 $\ker D$ 的右逆，扩成 $\operatorname{im}A$ 上的右逆，与 $A$ 复合得 $Q$。于是 $AQ=A$，$Q$ 消去 $\ker A$ 且保持 $\ker D$。用 $XQ^\top,ZQ^\top$ 替换原矩阵，所有约束保留。由 (6)，$B(I-Q)$ 的像在 $\operatorname{im}C$ 中且它在 $\ker D$ 上为零，故
$\langle B(I-Q),X\rangle=\langle B(I-Q),Y\rangle=0$。
对 $L_1$，$X=Y$，只需第一项。零权行原本在 $\ker A$ 中，现在消失。

**有限 $N$。** 用 $N$ 组坐标，每组 $s$ 维，取

$$
E=\left\{v=(v^b_i)_{b,i}:
        C^\top{\rm diag}(w)\sum_{b=1}^N v^b=0\right\}
       \subseteq \ell_\infty^{sN}.                                         \tag{8}
$$

对第 $b$ 份解释 $x^b$，其 $d$ 个向量在第 $(\ell,i)$ 坐标上组成如下行

$$
\begin{cases}
          X_i/w_i,&\ell=b,\\
          Z_i/w_i,&\ell\ne b .
       \end{cases}
$$

零权行填零。由 $X+(N-1)Z=NY$，这些向量在 (8) 内。(7) 保证各先验界和共同读数。任意共同输出 $u\in E^p$ 必有

$$
\begin{aligned}
 \langle B,X\rangle
 &=\frac1N\sum_{b,i}w_i
             \big[(Bx^b-Cu)_i\big]_{(b,i)}\\
 &\le\Big(\sum_i w_i t_i\Big)
       \max_{b,i}\frac{\|(Bx^b-Cu)_i\|}{t_i}.
 \end{aligned}
$$

第一行中输出项由 (8) 精确抵消。故有限 $N$ 的下界确由某个有限维空间、同一个读数和 $N$ 份单位尺度解释达到。只取所有解释向量的线性张成还可把维数降至至多 $d+(N-1)\dim\ker D$。因为每份解释减去第一份后，其各项由 $\dim\ker D$ 个向量线性生成。

**不限份数。** 下节的比较说明 (3) 右端随 $N\to\infty$ 收敛于 $a=0$ 的值。任何估计器都要同时处理上述每组反例，所以这个极限正是 $L_\infty$。最坏空间可以随 $N$ 改变。

## 4　检验份数的精确比较

**定理二。** 设 (6) 成立，$2\le k\le h\le\infty$，$k$ 有限，以 $1/\infty=0$ 理解。则

$$
L_k\le L_h\le
 \left(1+\frac{2(h-k)}{h(k-1)}\right)L_k,\qquad
 L_\infty\le\frac{kL_k+L_1}{k-1}.                                          \tag{9}
$$

若 $L_1=0$，特别是 $B=CT$ 时，有更强的

$$
L_h\le \frac{k(h-1)}{h(k-1)}\,L_k .                          \tag{10}
$$

两个纯比值都是对应范围内的最优常数。(9) 的含 $L_1$ 式也可取等。有限 $k$ 所用半径均相同。

先只对 (3) 的规划值作比较。单行代价 $F_a=|U_i+a V_i|_c+(1-a)|V_i|_c$ 在 $a$ 增大时不增。若 $b=1/h\le a=1/k$，则

$$
F_b\le F_a+2(a-b)|V_i|_c
         \le\left(1+\frac{2(a-b)}{1-a}\right)F_a .
$$

这给出 (9) 的首式并证明所需极限。结合上一节，定理一全部得证。

若 $h>k$，取 $h$ 的最优对偶证书，置

$$
\tau=\frac{h-k}{k(h-2)},\qquad
  X'=(1-\tau)X-\tau Z,\qquad Z'=(1-\tau)Z-\tau X ,
$$

其中 $h=\infty$ 时 $\tau=1/k$。两行绝对值界均保持，共同读数条件仍成立，且
$X'/k+(1-1/k)Z'=(1-2\tau)Y$，故得到 $k$ 的可行证书。由一份解释的对偶，$|\langle B,Y\rangle|\le L_1$。取 $h=\infty$ 时 $Z=Y$，立即得到 (9) 的第二式。若 $L_1=0$，则有限 $h$ 时 $\langle B,Z\rangle=-L_h/(h-1)$，代回得
$\langle B,X'\rangle=h(k-1)L_h/(k(h-1))$。极限版本同理。这证明 (10)。

若 $B=CT$，两份解释还满足

$$
L_2=\max_i \sup_{\substack{Dv=0\\|Av|\le c}}
                                     |B_i v|/t_i ,
$$

右边只用实向量。用 $v,-v$ 给出下界。取两份解释的平均值后施加 $T$，误差由半差控制。对任一范数空间的该行误差，取范数为一的支撑泛函转回实标量即可。这说明成对下界直接可算。

## 5　同一组矩阵给出全部锐例

取 $q=4^r,\ r\ge2$，矩阵 $W$ 的行列从零编号，
$W_{ij}=(-1)^{\langle i,j\rangle_2}/\sqrt q$，指数为二进制位向量内积。两个不同符号行相乘后正负各半，故 $W$ 正交。令 $n=2q$ 且

$$
S=\begin{pmatrix}0&W\\W^\top&0\end{pmatrix},\qquad
 Q=(I+S)/2,\qquad R=(I-S)/2.
$$

$Q,R$ 为秩 $q$ 的互补正交投影。取 $A=I,\ D=Q,\ C=R,\ B=R-\theta Q$，$c_l=t_i=1$，$\theta\ge0$。则对 $1\le N\le\infty$ 有

$$
\boxed{ L_N=\max\{\theta,\ 2+\theta-2(1+\theta)/N\} },\qquad
 L_{\rm lin}=\frac{|1-\theta|+(1+\theta)\sqrt q}{2}.                        \tag{11}
$$

**上界。** 对 (2) 取 $U=I,\ H=V=-(1+\theta)I,\ P=(1+\theta)I$。行代价为 $|1-a(1+\theta)|+(1-a)(1+\theta)$，即 (11)。$N=1$ 取相同 $P$ 与 $U=-\theta I$ 用 (4)。直接线性规则取 $K=0$。

**下界。** 令 $w_i=1/n$。$X=Z=-2Q/n$ 给出 $\theta$。对另一项取

$$
Y=-2(1-2a)Q/n,\qquad X=Y+4(1-a)R/n,\qquad Z=Y-4aR/n .
$$

$RY=0,\ (X-Z)Q=0$。$nX,nZ$ 的对角元分别为 $1,-1$，非对角元分别对应 $-(3-4a)S$ 和 $-(1-4a)S$，绝对值均不超过一。故 (7) 成立。由投影迹可得 $\langle B,X\rangle=2+\theta-2a(1+\theta)$。直接线性对偶取
$X=({\rm sgn}(1-\theta)I-\sqrt q S)/n$，满足 $RXQ=0$，并逐项达到 $B$ 的符号上界，完成证明。

取 $\theta=0$ 即得 $L_1=0,\ L_N=2-2/N$，证明 (10) 最优。取 $\theta=k-1$ 即得 $L_k=k-1,\ L_h=k+1-2k/h$，证明 (9) 的首式最优，第二式在 $0\le\theta\le k-1$ 也取等。$q=16,\theta=0$ 时，两份解释只需一，三份需 $4/3$，九份需 $16/9$，不限份数需二，直接线性需 $5/2$。保持 $\theta=0$ 让 $q$ 增大，固定线性相对最优的损失无统一常数上界。

**没有单一有限维最坏空间。** 固定 $\theta=0$ 及一个维数 $e\ge1$ 的空间 $E$。同读数解释 $x^a$ 的真目标 $z^a=Rx^a$ 在 $qe$ 维子空间 $R E^n$ 中，用外层最大范数，满足
$\|z^a-z^b\|=\|x^a-x^b\|\le r_a+r_b$，其中 $r_a$ 是该解释的尺度。对 $h\ge2$ 个这种点，总存在一个凸组合 $z$ 满足

$$
\|z-z^i\|\le (2-2/h)r_i\quad(\forall i).               \tag{12}
$$

零半径取该点即可。正半径时只需对非负矩阵 $M_{ij}=(1+r_j/r_i)\mathbf1_{i\ne j}$ 找列概率使全部行均值不超过 $2-2/h$。由有限极小极大定理，任给行概率 $\mu$，令 $\lambda_i$ 正比于 $\mu_i/r_i$ 且和为一，$T=\sum_i\lambda_i r_i$。第 $j$ 列均值为 $1+(1-2\lambda_j)r_j/T$。若一项 $\lambda_j\ge1/2$ 已足够。否则，凸性给 $\sum_j\lambda_j/(1-2\lambda_j)\ge h/(h-2)$，至少一项 $(1-2\lambda_j)r_j\le(1-2/h)T$。这证明 (12)。

由 Helly 定理及固定一球的紧性，$h=qe+1$ 足以检验所有球的交。取交点作输出即可，因 $Rz=z$。故该空间即使尺度未知也至多需 $2-2/(qe+1)<2$。另一方面 (11) 及 (8) 给出逼近二的有限维空间。这里的上确界确实不能改成最大值。

## 6　固定份数的尺度限制

取两个向量 $x_1,x_2$，先验为 $\|x_i\|\le r$，读数 $y=x_1+x_2/2$。同一输出要同时接近零和 $x_1$，即 $B$ 的两行为 $(0,0),(1,0)$，$C=(1,1)^\top$。这是 $L_1>0$ 的模型。取两份单位解释时 $L_2=2/3$。上界用输出 $(x^1_1+x^2_1)/3$，因为 $\|x^1_1-x^2_1\|\le1$。下界在 (7) 取

$$
w=(1/3,2/3),\quad
     X=\begin{pmatrix}-1/3&0\\2/3&-2/3\end{pmatrix},\qquad
     Z=\begin{pmatrix}-1/3&0\\0&2/3\end{pmatrix}.
$$

若允许两份解释的尺度分别为一和三，单在实数上就有 $(1,1)$ 与 $(3,-3)$，同读数 $3/2$。输出距零至多 $L$ 且距三至多 $3L$，故 $L\ge3/4$。规则 $y/2$ 对任意空间和任意尺度达到 $3/4$。由此不能把 (3) 的有限 $N$ 直接套给任意不等尺度。

## 7　使用与验证

向 `solve.py` 输入

```json
{"model":"universal_lift","constraints":[[1,0,0],[0,1,0],[0,0,1]],
 "readings":[[1,-1,0],[1,0,-1]],
 "targets":[["2/3","-1/3","-1/3"],["-1/3","2/3","-1/3"],["-1/3","-1/3","2/3"]],
 "coupling":[[1],[1],[1]]}
```

- `constraints,readings,targets,coupling` 依次对应 $A,D,B,C$。$D,C$ 默认为相应单位阵，`widths,prices` 对应 $c,t$，默认一。`copies` 不填求 $L_\infty$，正整数求 $L_N$。`linear_only:true` 单独求 $L_{\rm lin}$。整数与有理数字符串均可。示例 $L_\infty=1,\ L_{\rm lin}=4/3$。
- `gain` 是精确最优值，`unbounded:true` 表示无有限值。`rule` 含达到上界的矩阵，直接线性模式的 `P` 代表 $K$。`witness` 记录对偶。`verify_universal_lift` 只需 `instance` 和 `answer`，核对矩阵恒等式、行代价、平衡和强对偶，不重解规划。无穷值使用零权正目标方向。
- `lift_read` 接受 `instance`、`answer`、`observed` 及可选 `normals`。读数每行为一个向量，取实际 $E=\mathbb R^e$，范数由给定非零方向的绝对内积最大值指定，默认最大坐标范数。对 (5) 解一次最小尺度线性规划，返回 `scale,lift,target`。直接线性模式只作矩阵乘法。有限份检验不提供仅输入读数的规则。
- 实现以 $\ker D$ 的基参数化 $X-Z$，以 $\ker C^\top$ 的基参数化 $Y$，再以精确有理单纯形法求解。`limit` 默认为三百万，限制主要表的估计单元数，不能作为运行时间或内存承诺。理论多项式时间可采用[一般有理线性规划算法](https://courses.cs.washington.edu/courses/cse521/22au/521-lecture-16.pdf#page=3)。在线的最小尺度子问题若使用其他范数，需另备相应优化方法。
