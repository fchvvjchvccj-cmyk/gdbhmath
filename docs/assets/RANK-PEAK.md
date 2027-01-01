# 只用有理数核验一个低秩全局最优解及其唯一性

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-r)　·　[低秩恢复与多项式优化](../contents/2027-01-01.md#area-4)

[支撑定理](RANK-SUPPORT.md) · [删项损失和变化半径](RANK-MARGIN.md) · [实切片](RANK-LAYOUT.md)

这里给出[全观测恢复](RANK-SLICE.md)的一种充分证书。给定 $V,C,Z,d$ 和带号非零项表，直接回代其质量、秩、耦合等式和目标。证书覆盖最优值归一到一的两种情形，以及耦合满行秩的零值。判定失败不排除其他证明。

## 1　一个线性情形

每个已用位置的带号方向在本行目标上取值一，未用位置取值的绝对值严格小于一。对已用位置 $(i,j)$ 及其符号 $\sigma$，若

$$
(1,\ \sigma C_i^\top\otimes V_j)
$$

线性独立，质量和耦合等式唯一确定系数。目标达到一只能使用这些位置及符号，所以所交见证在去掉秩限制后仍唯一最优。[一条方向关系的例子](RANK-SUPPORT.md)属于此类。若 $p=t$，所有可行像为零，`kind=zero` 只认证最优值零。

## 2　带二次型的证书条件

允许前 $q$ 行为活动行，其余行目标为零，后者耦合行空间与活动部分交零。故活动子表单独满足耦合等式，舍去其他行不增加秩。取 $U$ 的列为活动子表耦合转置的核基，记行向量 $a_i^\top=(u_i^\top,\alpha_i^\top)$。以下只在前 $q$ 行写 $F=HV=UX$。设

$$
\begin{gathered}
 U\in\mathbb Q^{q\times s},\quad X\in\mathbb R^{s\times h},\quad
 r=\min(d,s,h)\ge2,\quad c=\min(s,h)-r,\quad f=h-r,\\
 Y=\begin{pmatrix}I_r&0\\0&0\end{pmatrix},\quad
 y_i=(u_i^\top,0),\quad m_i=\phi_i(y_i)>0,\quad
 \ell(X)=\sum_i\phi_i((UX)_i),\quad m_0=\ell(Y)=\sum_i m_i .
 \end{gathered}
$$

$\phi_i$ 为有理线性泛函，按行组成 $\Phi$。$W$ 为 $(s-r)\times f$ 矩阵，只在前 $c$ 个对角元为一，其余为零，嵌入右下块得 $\bar W$。证书取有理尺度 $L\ge\max(4,q,h,m_0)$，要求 $m_0\ge1$。定义

$$
(\rho,\eta)=
 \begin{cases}
 (L^{-32},L^{-40}) & c>0,\\
 (1/(4L^2),0) & c=0 .
 \end{cases}
$$

用 $|X|$ 表示最大条目绝对值，$\|A\|_\infty$ 表示最大绝对行和，后者乘在左边时控制前者。要求如下。

1. $U$、按顺序选取独立行所得子式的逆、$\Phi$ 的最大绝对行和不超过 $L$。$|V|\le2$。目标只需满足

$$
U^\top Z=U^\top\Phi-\eta m_0\bar W.               \tag{1}
$$

   可自由给目标加耦合列的组合。所交见证的像须恰为 $UY/m_0$。
2. 每行自身使用的原子线性独立，带上所交符号后 $\phi_i(\sigma V_j)=1$。$c>0$ 时另须 $|\sigma V_j-y_i/m_i|\le\rho$。本行未用的每个原子满足 $|\phi_i(V_j)|\le1-1/L$。
3. 给每行若干法向量 $b=(v,\beta)$，绝对和不超过 $L$，消去 $y_i$ 和本行所有支撑原子。$v$ 有 $r$ 项，分 $v\ne0$ 的基础方程和 $v=0$ 的纯列方程。把 $B\in\mathbb R^{r\times f}$ 分成前 $c$ 列 $B_c$ 和外列 $B_o$，相应分解 $\beta$。所有基础方程的 $\beta_o=0$。映射

$$
J:(A,E)\longmapsto\big((u_i^\top A+\alpha_i^\top E)v\big)_{i,b}
             \quad(A_{00}=0)                                          \tag{2}
$$

   在 $rs-1$ 个基础方程上为同构，按条目展开有 $\|J^{-1}\|_\infty\le L$。对纯列方程，$B_o\mapsto (u_i^\top B_o\beta_o)_{i,b}$ 单射。
4. 以右端 $(-u_i^\top B_c\beta_c)_{i,b}$ 解 (2)，记所得下块为 $E^0$。要求

$$
Q(B_c)=\langle W,E^0 B\rangle
                              >\tfrac14\|B_c\|_F^2\quad(B_c\ne0).     \tag{3}
$$

   $Q$ 不依赖 $B_o$。核验器按列列出 $B_c$ 的坐标，对 $E^0$ 的前 $c$ 行按行列出，得到矩阵 $T_0$。直接用有理舒尔补核验 $T_0+T_0^\top-I/2$ 正定。

## 3　从支撑面的损失控制全空间

任取可行见证，令 $\delta=1-\ell(X)$。由逐项支撑界 $\delta\ge0$，错误位置或相反符号上的总质量至多 $L\delta$，其中也算入不活动行。定义

$$
T=m_0X-Y=\begin{pmatrix}A&B\\ E&D\end{pmatrix}.
$$

由 (1)，收益等于 $1-\delta-\eta\langle W,D\rangle$。先设 $c>0$。

**远区。** $|F|\le2$，由左逆得 $|D|\le2L^2$。若 $\delta>L^{-32}$，则 $\eta|\langle W,D\rangle|\le2L^{-37}<\delta/2$。

**近区。** 设 $\delta\le L^{-32}$。令 $P=\rho+2L\delta\le3L^{-31}$。由条件 2，每个 $F_i$ 离某个 $\lambda_i y_i/m_i$ 的最大坐标偏差至多 $P$，其中 $\lambda_i$ 为正确位置和符号的质量。因此 $|B|,|D|\le L^2P$。对每个基础方程，只读前 $r$ 列时，主方向被 $v$ 消去。右端的绝对值至多 $m_0 L P$。用 (2) 得

$$
|(A;E)-A_{00}(I_r;0)|\le L^3P,\qquad |T-A_{00}Y|\le3L^{-28}.
$$

因 $\ell(T)=-m_0\delta$ 且 $|\ell(S)|\le L^3|S|$，有 $|A_{00}|\le\delta+3L^{-25}$。故 $|T|\le\tau=L^{-20}$。

令 $b_0=|B_c|$。现在 $\|(I_r+A)^{-1}\|_\infty\le2$，与单位阵的差的最大绝对行和至多 $2L\tau$。秩限制给出

$$
D=E(I_r+A)^{-1}B,\qquad |D_c|\le2L |E| b_0 .
$$

基础方程的全残差 $m_0F_i b$ 至多 $2L^3\delta$，因为正确原子均被消去。方程中漏掉的项 $|\alpha_i^\top D_c\beta_c|$ 至多 $2L^3\tau b_0$。再用 (2) 即得

$$
|E-E^0|\le L^5(\delta+\tau b_0),\qquad
  |E^0|\le L^3 b_0,\qquad |E|\le L^6(b_0+\delta).
$$

于是

$$
\begin{aligned}
 |\langle W,D\rangle-Q(B_c)|
   &\le L^2|E-E^0|b_0+2L^3\tau |E|b_0\\
   &\le L^{11}(\delta+\tau b_0^2),\\
 \langle W,D\rangle &\ge b_0^2/8-L^{11}\delta .
 \end{aligned}
$$

最后一行用了 (3) 及 $L^{11}\tau\le1/8$。近区的总收益至多

$$
\boxed{1-\delta/2-\eta b_0^2/8.}                  \tag{4}
$$

**取等。** 必有 $\delta=0,\ B_c=0$，故 $E=0,\ D=0$，$A$ 为标量阵。纯列方程迫使 $B_o=0$，定标给出 $T=0$。若 $c=0$，直接由收益一得 $\delta=0$，此时 $D$ 的一边为空，(2) 同样给出 $E=0$ 和标量阵，再用纯列方程与定标即可。无论哪种情形，每行的支撑原子独立，质量已全部用尽，$H$ 唯一。

## 4　所有可行逐行支撑都有有理证书

按[逐行定理](RANK-SUPPORT.md)将余维缩至总数 $r\max(s,h)-1$，从[插值构造](RANK-LAYOUT.md)取 $U$ 和各组法向量。该构造保证 (2)、(3) 和外列的单射性。写 $t_i=i/(2q(q+1))$，$i=1,\ldots,q$，故 $u_i=(1,t_i,\ldots,t_i^{r-1})^\top$。取

$$
\phi_i=(1-t_i^2,2t_i,0,\ldots,0),\quad m_i=1+t_i^2,\qquad
   \phi_j(y_i/m_i)=1-(t_i-t_j)^2/m_i.
$$

异组的绝对值都严格小于一。取 $L$ 为满足第 2 节已有矩阵及法向量的界、且 $1/L$ 不超过最小异组间隙一半的整数。以选定的左逆 $P$ 取 $Z=\Phi-\eta m_0P^\top\bar W$，耦合取 $\ker U^\top$ 的有理基。

各行公共法向量核为 $W_i$。取 $W_i\cap\ker\phi_i$ 内 $n_i-1$ 个有理独立切向量，按最大坐标归一到一，再加上它们之和的相反向量。各乘 $\rho/h$ 加到 $y_i/m_i$ 上。得到 $n_i$ 个线性独立顶点，支撑泛函取值一。异组上的变动不超过 $L\rho\le1/L$，补足方向表所用的 $e_j/8$ 也满足严格间隙。每个顶点用系数 $m_i/(m_0n_i)$，重心给出 $UY/m_0$，通过以上全部条件。所有参数均可直接计算，不需搜索小扰动。

## 5　可复验输入

每段 JSON 分别输入程序 `solve.py`。第一段用五行，第二段用八行。

```json
{"model":"rank_support","rows":5,"outputs":2,"width":3,"source":2,"row_sizes":[2,2,2,2,2],"example":"profile"}
```

```json
{"model":"rank_support","rows":8,"outputs":3,"width":6,"source":3,"row_sizes":[3,4,4,4,4,4,4,4],"example":"profile"}
```

将结果中 `example` 对象单独保存，加 `"model":"verify_rank_peak"` 即可检查。`instance` 为原表，`cells` 中每项是零起行号、方向号和有理系数，`value` 为待核验的值。`proof.kind` 为 `zero,linear,quadratic` 之一，最后一种还需要 `left,functionals,normals,scale`，分别是 $U,\Phi$、各行法向量列表和 $L$。核验只使用这些数据，不调用生成器。可以把目标加任意耦合列的组合后复验二次型证书。

八行例的 $h-n_i=(3,2,2,2,2,2,2,2)$ 与[一般复驻点数 15868 的分组](STRATA-EXAMPLE.md)相同。本节**给定的具体原表**有唯一最优见证，31 个方向全部必需，最优值一，代数次数一。15868 是另一条结论，涉及同分组参数的一般复计数和有理特化。
