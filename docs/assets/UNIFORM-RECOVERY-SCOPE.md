# 随机符号误差与对抗性扰动下的统一恢复理论

整理　**Le Cao**　·　[首页](../../README.md) · [总索引](../README.md) · [C01　测量设计与统一恢复](../five-research/C.md)

## 一、一般数学框架

设 $X\neq\varnothing$ 为未知参数空间，给定观测映射

$$
A:X\longrightarrow\mathbb R^m
$$

及目标映射

$$
T:X\longrightarrow\mathbb R^k.
$$

其中，$A$ 和 $T$ 可以是线性映射，也可以是非线性映射。

设真实参数为 $x\in X$，观测模型为

$$
\boxed{y=A(x)+u+e}
$$

其中

- $y\in\mathbb R^m$ 为实际观测向量。
- $u\in\mathbb R^m$ 为方向受到约束、幅度可以任意大的异常误差。
- $e\in\mathbb R^m$ 为有界连续扰动。

令符号空间为

$$
\Omega=\{-1,0,1\}^m.
$$

对任意符号标签 $s\in\Omega$，定义

$$
K(s_i)=
\begin{cases}
[0,+\infty),&s_i=1,\\
\{0\},&s_i=0,\\
(-\infty,0],&s_i=-1.
\end{cases}
$$

给定非负整数 $r$，定义允许额外任意改写的误差集合

$$
\mathcal U_r(s)=
\left\{
u\in\mathbb R^m:
\#\{i:u_i\notin K(s_i)\}\le r
\right\}.
$$

给定噪声尺度

$$
\sigma=(\sigma_1,\ldots,\sigma_m)
\in[0,\infty)^m,
$$

以及未知噪声半径 $\varepsilon\ge0$，定义

$$
\mathcal E_\varepsilon=
\left\{
e\in\mathbb R^m:
|e_i|\le\sigma_i\varepsilon,\quad\forall i
\right\}.
$$

于是，对固定真值和标签，全部可能出现的观测构成集合

$$
\mathcal Y_{s,\varepsilon}(x)
=A(x)+\mathcal U_r(s)+\mathcal E_\varepsilon.
$$

该模型允许

1. 任意大的同向异常误差。
2. 非零标签对应的实际误差退化为零。
3. 最多 $r$ 个坐标发生完全任意的错误。
4. 不同坐标具有不同的连续噪声尺度。
5. 误差幅度在全部标签确定后联合选择。
6. 仅恢复目标 $T(x)$，无需恢复全部未知参数。

这是本次研究最一般的观测框架。下面每一项定理都在此基础上增加各自需要的条件。

---

## 二、统一恢复与最优成功概率的定义

设解码器为

$$
D:\mathbb R^m\longrightarrow\mathbb R^k.
$$

给定 $L\ge0$，定义解码器的成功标签族

$$
\begin{aligned}
\mathcal S_L(D)=
\bigl\{
s\in\Omega:\;&
\forall x\in X,\ \forall\varepsilon\ge0,\\
&\forall y\in\mathcal Y_{s,\varepsilon}(x),\\
&\|D(y)-T(x)\|_\infty
\le L\varepsilon
\bigr\}.
\end{aligned}
$$

设 $\mu$ 是 $\Omega$ 上的任意概率分布。

定义最优统一成功概率

$$
\boxed{
P^*(A,T,\mu,r,\sigma,L)
=
\sup_D\mu(\mathcal S_L(D)).
}
$$

定义最优失败概率

$$
F^*=1-P^*.
$$

这里的量词顺序非常重要。

$$
\exists D,\quad
\forall x,\quad
\forall u,\quad
\forall e.
$$

对于同一张被接受的标签表，必须由同一个解码器处理所有允许的真值、误差幅度及扰动。

概率仅用于描述标签表的出现规律。真值和允许的误差幅度采用最坏情形评价。

因此，这套理论属于**有限样本、统一保证、最坏情形意义下的鲁棒恢复理论**。

---

# 三、核心适用定理

## 定理一　一般观测系统的可恢复性判据

设

$$
\mathcal F\subseteq\Omega.
$$

存在一个解码器 $D$，使得

$$
\mathcal F\subseteq\mathcal S_L(D),
$$

当且仅当对于任意

$$
s,t\in\mathcal F,\qquad
x,x'\in X,\qquad
\varepsilon,\delta\ge0,
$$

均有

$$
\begin{aligned}
&\mathcal Y_{s,\varepsilon}(x)
\cap
\mathcal Y_{t,\delta}(x')
\neq\varnothing\\
&\qquad\Longrightarrow
\|T(x)-T(x')\|_\infty
\le L(\varepsilon+\delta).
\end{aligned}
$$

特别地，在无连续噪声的精确恢复模型下，该条件退化为

$$
\boxed{
\mathcal Y_{s,0}(x)
\cap
\mathcal Y_{t,0}(x')
\neq\varnothing
\Longrightarrow
T(x)=T(x').
}
$$

### 适用范围

- 任意非空参数集合。
- 任意维数的有限实数观测。
- 任意线性或非线性观测映射。
- 任意有限维实值目标映射。
- 任意符号联合概率分布。
- 任意有限额外改写预算。

其成立依据是相容观测对应的各目标坐标允许区间具有公共交集。

这一结论不要求观测映射连续、可微、凸或满秩，也不要求解码器具有某种指定的计算结构。

它给出信息意义上的可恢复性判据。

---

## 定理二　确定性任意错误的精确容错充要条件

设 $X\neq\varnothing$，给定任意映射

$$
A:X\to\mathbb R^m.
$$

定义两个输入之间的观测汉明距离

$$
d_A(x,x')
=
\#\{i:A_i(x)\neq A_i(x')\}.
$$

定义最小观测距离

$$
\Delta(A)=
\inf_{x\neq x'}d_A(x,x').
$$

若 $X$ 只有一个元素，约定其为 $+\infty$。

设实际观测满足

$$
y=A(x)+u,\qquad
\|u\|_0\le t,
$$

其中 $t\in\mathbb N_0$，错误位置和错误幅度均完全任意。

则

$$
\boxed{
\begin{aligned}
&\exists D:\mathbb R^m\to X,\\
&\forall x\in X,\quad
\forall u:\|u\|_0\le t,\\
&D(A(x)+u)=x
\end{aligned}
\iff
\Delta(A)\ge2t+1.
}
$$

当 $X$ 至少有两个元素且 $A$ 单射时，最大可保证纠正的错误次数为

$$
\boxed{
t_{\max}
=
\left\lfloor
\frac{\Delta(A)-1}{2}
\right\rfloor.
}
$$

### 适用范围

该结论适用于任意有限长度的确定性编码、测量或观测系统，包括非线性系统。

不需要错误独立，不需要概率分布，也不限制错误幅度。

它要求未发生错误的位置完全准确。

---

## 定理三　随机符号模型下的失效率阶数充要条件

设各坐标的标签独立同分布，满足

$$
\Pr(s_i=1)=p,
$$

$$
\Pr(s_i=-1)=p,
$$

$$
\Pr(s_i=0)=1-2p,
$$

其中

$$
0<p<\frac12.
$$

允许额外任意改写至多 $r$ 个坐标，并且没有连续附加噪声。

设

$$
A:X\longrightarrow\mathbb R^m
$$

为任意映射，要求精确恢复全部输入 $x$。

记最优统一失败概率为

$$
F^*(A,p,r).
$$

对任意 $u\in\mathbb N_0$，有

$$
\boxed{
F^*(A,p,r)=O(p^{u+1})
\quad(p\to0^+)
\iff
\Delta(A)>2(u+r).
}
$$

严格的量词形式为

$$
\begin{aligned}
&\exists C\ge0,\quad
\forall p\in(0,1/4],\quad
\exists D_p,\\
&\Pr(D_p\text{ 统一恢复失败})
\le Cp^{u+1}
\end{aligned}
$$

当且仅当

$$
\forall x\neq x',
\quad
d_A(x,x')>2(u+r).
$$

而且，当距离条件成立时，存在一个与 $p$ 无关的解码器，使得

$$
F^*(A,p,r)
\le
\binom m{u+1}(2p)^{u+1}.
$$

距离条件不成立时，对所有解码器均有

$$
F^*(A,p,r)
\ge 2^{-m}p^u,
\qquad 0<p\le\frac14.
$$

### 适用范围

这是本轮最具有通用性的恢复定理之一。

它允许任意参数空间和任意观测映射，包括非线性映射。

其概率结论需要独立对称符号模型。结论描述固定测量系统在 $p\to0^+$ 时的失效率阶数。

*研究台已核验命题*

---

## 定理四　实线性测量的最小次数定理

设

$$
X=\mathbb R^d,\qquad d\ge1,
$$

观测映射为任意实线性映射

$$
A:\mathbb R^d\longrightarrow\mathbb R^m.
$$

在定理三的概率模型下，给定

$$
r\in\mathbb N_0,\qquad j\in\mathbb N,\quad j\ge1.
$$

要求

$$
F^*(A,p,r)=O(p^j).
$$

则存在满足上述条件的实线性观测设计，当且仅当

$$
\boxed{m\ge d+2r+2(j-1).}
$$

因此

$$
\boxed{
m_{\min}(d,r,j)=d+2r+2(j-1).
}
$$

### 达到最优值的构造

选择任意互异实数

$$
a_1,\ldots,a_m.
$$

令

$$
A_{i\ell}=a_i^{\ell-1},
\qquad
1\le i\le m,\quad1\le\ell\le d.
$$

即

$$
A=
\begin{pmatrix}
1&a_1&a_1^2&\cdots&a_1^{d-1}\\
1&a_2&a_2^2&\cdots&a_2^{d-1}\\
\vdots&\vdots&\vdots&&\vdots\\
1&a_m&a_m^2&\cdots&a_m^{d-1}
\end{pmatrix}.
$$

由于两个不同的次数小于 $d$ 的多项式最多在 $d-1$ 个互异点取值相同，因此

$$
\Delta(A)=m-d+1.
$$

更一般地，任何满足每 $d$ 行均线性无关的实矩阵，都达到相同的最小距离。

### 确定性推论

若要求纠正任意 $t$ 个错误，则

$$
\boxed{m_{\min}=d+2t.}
$$

### 适用范围

该公式要求允许自由选择实线性测量。

若增加以下限制，最优测量次数可能发生变化。

- 测量系数只能取 $0,1$。
- 测量矩阵必须稀疏。
- 每次只能测量两个对象之差。
- 测量方向受到几何或物理限制。
- 要求在连续噪声下具有指定的数值稳定性。

*研究台已核验命题*

---

## 定理五　一般线性测量拆分的非单调性

设未知参数

$$
(x,y)\in\mathbb R^2.
$$

定义旧测量系统

$$
A_0(x,y)=
\begin{pmatrix}
x\\x\\x\\
x+y\\
x+2y\\x+3y\\x+4y\\
y\\y\\y
\end{pmatrix}
$$

及新测量系统

$$
A_1(x,y)=
\begin{pmatrix}
x\\x\\x\\x\\
x+2y\\x+3y\\x+4y\\
y\\y\\y\\y
\end{pmatrix}.
$$

新系统由旧系统中的一次测量

$$
x+y
$$

替换为两次独立测量

$$
x,\qquad y
$$

得到。

在独立对称符号模型下，无额外改写和连续噪声，记两个系统的最优统一成功概率为

$$
P_0^*(p),\qquad P_1^*(p).
$$

已经严格证明

$$
\boxed{
\forall\,0<p\le\frac1{5013},
\qquad
P_1^*(p)<P_0^*(p).
}
$$

因此，以下一般性命题为假。

$$
\forall A,a,b,\qquad
P^*\left(
\begin{bmatrix}A\\a\\b\end{bmatrix}
\right)
\ge
P^*\left(
\begin{bmatrix}A\\a+b\end{bmatrix}
\right).
$$

### 数学含义

即使新旧测量系统满足

$$
\operatorname{rank}(A_0)
=
\operatorname{rank}(A_1)=2,
$$

即使旧测量能够由新测量线性合成，拆分仍可能导致最优恢复概率严格下降。

这一反例排除了无附加结构条件的一般线性测量拆分单调性。

需要区分两种操作。

- 保留全部旧测量并额外增加测量时，解码器可以忽略新增信息，最优成功率不会下降。
- 删除旧测量，再用若干新测量替换时，最优成功率可能下降。

*研究台已核验命题*

---

## 定理六　正则线性测量系统的安全替换定理

设

$$
U\subseteq\mathbb R^m,
$$

$$
V\subseteq\mathbb R^{m+1},
$$

$$
W\subseteq\mathbb R^{m+k}
$$

为实线性子空间。

分别表示公共测量背景、旧测量背景和新测量背景。

### 1. 正则性条件

称一对子空间和整数向量族

$$
(S,H),\qquad H\subseteq\mathbb Z^n
$$

满足本定理的正则性条件，如果

$$
H\subseteq
S\cap\{-1,0,1\}^n\setminus\{0\},
$$

$$
H=-H,
$$

并且

$$
\forall v\in S\setminus\{0\},
\quad\exists h\in H,
$$

使得

$$
\operatorname{supp}(h)
\subseteq
\operatorname{supp}(v)
$$

且

$$
h_iv_i>0,
\qquad
\forall i\in\operatorname{supp}(h).
$$

假设

$$
(U,E),\quad(V,D),\quad(W,G)
$$

均满足上述条件。

### 2. 整数扩张条件

设存在加法群同态

$$
f:\mathbb Z^m\to\mathbb Z,
$$

$$
B:\mathbb Z^m\to\mathbb Z^k,
$$

使得对任意适当维数的整数向量，均有

$$
(s,x)-(t,y)\in V
$$

当且仅当

$$
x-y\in U,\qquad s+f(x)=t+f(y),
$$

以及

$$
(a,x)-(b,y)\in W
$$

当且仅当

$$
x-y\in U,\qquad a+B(x)=b+B(y).
$$

这里均采用整数向量到实向量的自然嵌入。

### 3. 偶支撑覆盖条件

假设

$$
\forall d\in E,\qquad |f(d)|\le1,
$$

并且

$$
\boxed{
\forall d\in E,\quad
f(d)\neq0,\quad
|\operatorname{supp}(d)|\equiv0\pmod 2
\Longrightarrow Bd\neq0.
}
$$

则在独立对称符号模型下，对任意

$$
0<p<\frac12,
$$

有

$$
\boxed{P^*(W)\ge P^*(V).}
$$

更强的是，新系统允许任意同向实误差及退化为零时，仍能达到或超过旧系统仅需处理严格同号整数误差时的最优成功率。

这里恢复的目标为完整误差向量，等价于恢复完整测量背景。

### 适用范围

该定理适用于满足上述结构条件的有限维实线性系统，可以用于研究

- 网络势差测量。
- 正则线性子空间。
- 具有守恒约束的线性测量。
- 满足相应整数扩张条件的测量替换。

其直接结论为充分性。任意实矩阵均满足这些条件的说法不成立。

*研究台已核验命题*

---

## 定理七　图上测量拆分单调性

设

$$
G=(V,E)
$$

为有限连通无自环多重图。

设未知势函数为

$$
g:V\to\mathbb R.
$$

各条定向边的观测为

$$
y_{uv}=g_v-g_u+u_{uv}.
$$

各边标签独立同分布，正负标签概率均为 $p$，满足

$$
0<p<\frac12.
$$

允许任意同向实误差，包括零，无额外改写和连续噪声。

定义 $P^*(G)$ 为统一恢复全部顶点势差的最大成功概率。

任取一次边测量 $uv$，以及图中已有的第三个顶点 $w$，则

$$
\boxed{
P^*(G-uv+uw+wv)\ge P^*(G).
}
$$

定理允许

- 重边。
- 任意有限连通图结构。
- 被替换的边为桥。
- 任意实值顶点势。
- 任意大小的同向误差。

### 适用边界

第三个顶点必须属于原有未知量系统。若引入一个新的独立未知顶点，则该单调性不能直接沿用。

*此前研究台已核验命题*

---

## 定理八　分组重复测量的计数压缩与最优恢复

设 $G$ 为有限分组集合，每组含 $m_g$ 个位置。

给定任意映射

$$
A:X\to\mathbb R^G,
\qquad
T:X\to\mathbb R^k.
$$

第 $g$ 组的观测为

$$
y_{gi}=A_g(x)+u_{gi}+e_{gi},
$$

其中

$$
|e_{gi}|\le\sigma_g\varepsilon.
$$

给定有限类型集合 $Z$，每个类型 $z\in Z$ 指定各组正负标签的数量

$$
P_g(z),\qquad N_g(z),
$$

满足

$$
P_g(z)+N_g(z)\le m_g.
$$

设每个类型的权重为

$$
w_z\ge0.
$$

对于任意两个有序类型 $z,z'$，定义

$$
c_g^+(z,z')
=
[m_g-N_g(z)-P_g(z')]_+,
$$

$$
c_g^-(z,z')
=
[m_g-P_g(z)-N_g(z')]_+,
$$

其中

$$
[a]_+=\max(a,0).
$$

令

$$
\Delta_g=A_g(x)-A_g(x').
$$

定义计数缺口

$$
\begin{aligned}
C_{z,z'}(x,x';a,b)
={}&
\sum_{\Delta_g>\sigma_g(a+b)}
c_g^+(z,z')\\
&+
\sum_{\Delta_g<-\sigma_g(a+b)}
c_g^-(z,z').
\end{aligned}
$$

允许额外任意改写至多 $r$ 个位置。

则类型集合 $S\subseteq Z$ 存在一个能够处理其全部组内排列的统一解码器，当且仅当

$$
\boxed{
\begin{aligned}
&\forall z,z'\in S,\quad
\forall x,x'\in X,\quad
\forall a,b\ge0,\\
&C_{z,z'}(x,x';a,b)\le2r\\
&\quad\Longrightarrow
\|T(x)-T(x')\|_\infty
\le L(a+b).
\end{aligned}
}
$$

在共同排序模型下，最优成功权重为

$$
\boxed{
W^*=
\max_{S\subseteq Z}
\left\{
\sum_{z\in S}w_z:
S\text{ 满足上述条件}
\right\}.
}
$$

若

$$
\sum_{z\in Z}w_z=1,
$$

则

$$
P^*=W^*.
$$

### 适用范围

这一结论允许

- 任意有限组数。
- 任意有限重复次数。
- 不同组之间存在相关性。
- 任意非线性背景映射。
- 任意有限维目标映射。
- 额外任意改写。
- 未知的连续噪声半径。

共同排序模型要求各类型能够使用同一套组内位置顺序生成。若排序随机，则其分布需与类型独立，组与组的排序可以相关。

当组内排列条件均匀时，该压缩尤其适用。

*研究台已核验命题*

---

## 定理九　加权冲突分配与方案最优性证明

设 $\Omega$ 为任意有限样本空间，具有非负权重

$$
w:\Omega\to[0,\infty).
$$

对任意子集 $S\subseteq\Omega$，定义

$$
\mu(S)=\sum_{x\in S}w(x).
$$

设两个方案的成功集合分别为

$$
G,H\subseteq\Omega.
$$

设存在有限事件族

$$
\{C_i\}_{i\in I},
$$

以及非负分配函数

$$
q:I\times\Omega\to[0,\infty),
$$

满足以下条件。

**覆盖条件**

$$
G^c\subseteq\bigcup_{i\in I}C_i.
$$

**容量条件**

$$
\forall y\in\Omega,\qquad
\sum_{i\in I}q(i,y)\le w(y).
$$

**需求条件**

存在 $a\in[0,1]$，使得

$$
\forall i\in I,\qquad
\sum_{y\in\Omega}q(i,y)
\ge a\mu(C_i).
$$

**冲突条件**

$$
q(i,y)>0
\Longrightarrow
\begin{cases}
y\in G,\\
C_i\cap H\neq\varnothing
\Longrightarrow y\notin H.
\end{cases}
$$

则

$$
\boxed{
\mu(H^c)\ge a\mu(G^c).
}
$$

特别地，当 $a=1$ 时，

$$
\boxed{\mu(G)\ge\mu(H).}
$$

如果对每一个允许的竞争方案 $H$，都能取 $a=1$ 并满足上述条件，则 $G$ 为全局最优方案。仅有 $a<1$ 时，上式一般只能比较失败权重。

### 适用范围

它不依赖于

- 实向量空间。
- 线性结构。
- 独立随机变量。
- 特定误差分布。
- 特定观测模型。
- 特定解码算法。

它仅依赖于有限样本空间、非负权重和可验证的冲突关系。

因此，可以推广到具有相应结构的组合优化、概率比较、有限决策和最优性证明问题。

该条件是充分条件，尚未证明所有最优方案都必然存在这种分配证书。

*研究台已核验命题*

---

# 四、此前研究成果的更一般概率界

## 定理十　非对称随机符号下的统一恢复保证

设

$$
P\in\mathbb R^{N\times N}
$$

为正交投影矩阵，满足

$$
P=P^\top=P^2.
$$

假设存在 $\kappa>0$，使得

$$
NP_{ii}\le\kappa,
\qquad\forall i.
$$

各位置独立抽取符号标签，满足

$$
\Pr(s_i=1)=p,\qquad
\Pr(s_i=-1)=b,
$$

$$
\gamma=1-p-b>0.
$$

记

$$
\beta=\gamma+\min(p,b).
$$

定义非对称绝对值损失函数

$$
\mathcal L(v)
=
\sum_{i=1}^N
\left(|v_i|-(p-b)v_i\right).
$$

则对于任意

$$
0<t\le\gamma,
$$

以至少

$$
\boxed{
1-2\kappa
\exp\left(
-\frac{Nt^2}{17\kappa\beta}
\right)
}
$$

的概率，同时对任意异常位置集合

$$
E\subseteq\{1,\ldots,N\},
$$

任意在 $E^c$ 上符合标签的误差向量 $u$，以及任意

$$
d\in\operatorname{Im}(P)\setminus\{0\},
$$

成立

$$
\boxed{
\mathcal L(u-d)-\mathcal L(u)>
\left(
\gamma-t-\frac{2\kappa|E|}{N}
\right)\|d\|_1.
}
$$

特别地，当

$$
\gamma-t-\frac{2\kappa|E|}{N}\ge0
$$

时，真实背景对应唯一最优解。

### 适用范围

这项定理允许正负错误具有不同概率，适用于满足投影对角元约束的实线性子空间。

它给出了明确的有限样本概率保证，并量化了子空间结构、错误概率、观测规模和额外异常数量之间的关系。

*此前研究台已核验命题*

---

# 五、进一步推广的数学适用范围

以下结论已有本地纸面推导及相应计算核验，尚未全部完成研究台 Lean 形式化。

## 1. 固定错误概率下的最优渐近失效率

本节取 $X=\mathbb R^d$、$T=\operatorname{id}_{\mathbb R^d}$，要求精确恢复全部参数。以下两式的下确界仅遍历实线性测量 $x\mapsto Ax$，其中 $A\in\mathbb R^{m\times d}$。解码器可为任意确定性映射。

设参数维数 $d$ 固定，

$$
0<p<\frac12
$$

固定，并令测量次数

$$
m\to\infty.
$$

允许额外改写次数 $r=r_m$。

记

$$
k=\left\lceil\frac m2\right\rceil-r,
\qquad
q=\frac{k}{m}.
$$

若存在固定常数 $\eta>0$，满足

$$
q\ge p+\eta,
$$

则在独立对称符号、无连续附加噪声模型下，有

$$
\boxed{
\inf_{A\in\mathbb R^{m\times d}} F^*(A,p,r)
=
\Theta_{d,p,\eta}
\left(
m^{d-1}
\binom mk
p^k(1-p)^{m-k}
\right).
}
$$

等价地，

$$
\boxed{
\inf_{A\in\mathbb R^{m\times d}} F^*(A,p,r)
=
\Theta_{d,p,\eta}
\left(
m^{d-\frac32}
e^{-mD(q\Vert p)}
\right),
}
$$

其中

$$
D(q\Vert p)
=
q\log\frac qp+
(1-q)\log\frac{1-q}{1-p}.
$$

该结论适用于固定参数维数、固定错误概率、实线性观测数量增长的渐近问题。允许任意非线性映射时，可以把多个实参数单射编码为一个实数再重复测量，此时上述含维数因子的下界一般不成立。

不能直接将其推广到 $d$ 与 $m$ 同时任意增长的情形。

## 2. 有限凸片上的最优稳定恢复

设 $Y$ 为任意实赋范空间。

给定两个有限非空凸集族

$$
A_i,B_j\subseteq Y\times\mathbb R.
$$

要求存在一个函数

$$
f:Y\to\mathbb R
$$

满足

$$
f(x)\ge l,\qquad (x,l)\in A_i,
$$

$$
f(z)\le h,\qquad (z,h)\in B_j,
$$

以及

$$
|f(x)-f(z)|\le L\|x-z\|.
$$

则这样的函数存在，当且仅当

$$
\boxed{
l-h\le L\|x-z\|
}
$$

对所有上下约束点对均成立。

并且可以构造

$$
f(y)=
\min_j\max_i
\left(q_{ij}(y)+c_{ij}\right),
$$

其中

$$
q_{ij}\in Y^*,
\qquad
\|q_{ij}\|_*\le L.
$$

该结论将研究范围进一步扩展到

- 有限凸集族。
- 凸锥及多面体约束。
- 有界误差插值。
- 区间目标恢复。
- 最优 Lipschitz 稳定性。
- 部分非线性恢复问题。

---

# 六、受限测量结构下的精确实例

对于五个未知正实数

$$
x\in\mathbb R_{>0}^5,
$$

考虑固定的二进制测量矩阵

$$
A\in\{0,1\}^{m\times5}.
$$

观测满足

$$
y=Ax+u,
\qquad
\|u\|_0\le5.
$$

每行允许选取若干完整对象进行求和测量，允许重复测量。

本地补充证明所得的精确结论为

$$
\boxed{
\min\left\{
m:
\exists A\in\{0,1\}^{m\times5},
\quad
\min_{v\neq0}\|Av\|_0\ge11
\right\}=20.
}
$$

由此得到

$$
\begin{array}{c|c}
\text{测量矩阵的允许范围}&\text{最少测量次数}\\
\hline
A\in\mathbb R^{m\times5}&15\\
A\in\{0,1\}^{m\times5}&20\\
A\text{ 每行恰有一个 }1\text{，其余为 }0&55
\end{array}
$$

该结论进一步说明，测量设计的结构约束会实质性地改变容错恢复的最优预算。

---

# 七、整个研究成果的数学边界

| 数学条件 | 当前覆盖情况 |
|---|---|
| 任意有限测量维数 | 支持 |
| 任意有限参数维数 | 支持 |
| 任意非空参数集合 | 一般相容性与距离判据支持 |
| 非线性观测 | 一般判据和分组定理支持 |
| 任意实线性观测 | 支持 |
| 任意大小的异常误差 | 支持相应误差模型 |
| 额外任意改写 | 部分核心定理支持 |
| 非对称错误概率 | 投影概率界等定理支持 |
| 任意相关标签分布 | 一般相容性框架支持 |
| 有界连续噪声 | 稳定恢复和计数压缩支持 |
| 完全未知且无界的连续噪声 | 无一般恢复保证 |
| 任意有限加权样本空间 | 加权冲突分配定理支持 |
| 任意无限维参数空间 | 部分可辨识性及凸插值结论支持 |
| 自适应、在线测量设计 | 尚未建立一般最优理论 |
| 所有问题的多项式时间求解 | 尚未证明 |
| 所有实际行业中的有效性 | 尚需具体建模和实验验证 |

---

# 八、最终数学定位

将本次对话形成的研究成果概括为一个统一的数学优化问题，可以写为

$$
\boxed{
\sup_{A\in\mathcal A}
\sup_{D\in\mathcal D}
\int_\Omega
\mathbf 1
\left[
\begin{aligned}
&\forall x\in X,\ \forall\varepsilon\ge0,\\
&\forall y\in\mathcal Y_{s,\varepsilon}(x),\\
&\|D(y)-T(x)\|_\infty
\le L\varepsilon
\end{aligned}
\right]
\,d\mu(s)
}
$$

其中

- $\mathcal A$ 为允许的测量设计集合。
- $\mathcal D$ 为允许的解码器集合。
- $X$ 为未知参数空间。
- $T$ 为待恢复的目标映射。
- $\mu$ 为误差标签分布。
- $\mathcal Y_{s,\varepsilon}(x)$ 为容许扰动生成的全部观测集合。
- $L$ 为允许的稳定性常数。

在此框架下，可以分别研究以下五类数学问题。

$$
\begin{aligned}
&\text{可恢复性} && P^*>0,\\
&\text{最优容错能力} && \max r,\\
&\text{最小测量预算} && \min m,\\
&\text{最优稳定性} && \inf L,\\
&\text{最优成功概率} && \sup_{A,D}P(A,D).
\end{aligned}
$$

每个优化目标均需固定其余约束及要求的恢复保证。

**严格而言，我们这套研究成果的适用范围，可以概括为具有明确观测映射、目标映射、容许扰动集合及可辨识性结构的鲁棒逆问题、测量设计问题和有限概率决策问题。**

它已经覆盖了一批线性与非线性观测系统、随机与对抗性误差模型、精确与稳定恢复任务，以及独立与部分相关概率模型。

目前八道研究台题目已经通过官方形式化核验。统一框架中的其他推广结论具有各自的证明范围。上述数学适用性与国际原创性评价、实际工程性能评价应当分别判断。
