# 低秩恢复缺口与多项式残差的双向估计

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-l)　·　[低秩恢复与多项式优化](../contents/2027-01-01.md#area-4)

[原表与记号](RANK-LOCUS.md)

## 1　同一个点上的双向界

写 $D(H)=1-\langle Z,HV\rangle$。对保留的等式及所有不等式分别取 $r_i(y)=|E_i(y)|,[-G_i(y)]_+$，包括补位等式和上界行。令 $r=\max_i r_i$。下述 $A_i,B_i,J_l$ 都能用有理运算从输入得到。

* 任意原表可行的带号 $H$，都能提取一个 $y\in[0,1]^k$，同时有 $r_i(y)\le A_i D(H)$，且线性读数 $\widehat P_l(HV)$ 与 $P_l(y)$ 之差的绝对值至多 $J_l D(H)$。
* 任意盒中点 $y$ 都能产生一份原表可行的带号见证，提取后仍为 $y$，且 $D(H)\le 2\sum B_i r_i(y)$。尤其是

$$
\frac{\min r}{\max A_i}\ \le\ 1-R_d(Z)\ \le\ 2\left(\sum B_i\right)\min r .
$$

最小值在闭单位盒上取。没有把约束残差当作到解集的距离，奇异点附近两者可能有不同的阶。

### 从任意见证提取

记 $K,R,\gamma$ 为[列基表](RANK-POLYNOMIAL.md)或[行基表](ROW-MOMENTS.md)的公共单项式误差常数、方向幅度界和分离量。只留指定组中正确符号的项，其余绝对质量连同未用成本至多 $D/\gamma$。列版本将中心副本合并，行版本把新增行并回平衡行。应用基表误差证明时可先逐项保留再合并，保留部分到原像的误差仍至多 $RD/\gamma$，所有旧耦合对合并的实际像成立。按参数行的组内标签比，或按各根门的组内尾列比，得到同一个 $x$，组为空取 $L=9/20$。对每个槽有 $|\Psi_a-w_a(x)|\le KD$。

对任一约束令 $S_g=\sum|g_a|$，缩放因子记 $\rho=r_g$，避免与违反量混淆。

**行。** 用基表常质量 $N$ 乘首坐标。等式的线性读数为零，不等式对应的松弛行首坐标至少为 $-RD/\gamma$。故未截断违反量的系数可取

$$
A_g^0=KS_g+NR/(\rho\gamma).
$$

**列。** 设保留中心组质量为 $M$。按[列估计第 4 节](RANK-POLYNOMIAL.md)，保留的中心各尾槽乘以 $2d+1$ 后距 $M w_a$ 至多 $KD$。具体地，若中心标签系数 $c\ge4dRD/\gamma$ 且非零，用其中 $c|z_a-w_a|\le20BRD/(\delta\gamma)$，否则直接用 $c(R+1)$。两者乘 $2d+1$ 都不超过 $KD$。

在去除标签平移的新列上，单个方向的绝对值至多二，包含专用副本上的一和可能非零的常数项。按任一块的消去式，保留中心新列的绝对值至多 $2D/\gamma$。专用副本质量非负，故

$$
M r_i\le (KS_g+2/(\rho\gamma))D .
$$

保留方向的标签一范数至多一，代价至多标签一范数的四倍。每个保留块的总标签距中心至多 $D/\gamma$，中心标签一范数至多 $M$，于是 $1\le 8(p+1)M+8(p+2)D/\gamma$。用 $r_i\le S_g$ 乘开，无须除以可能为零的 $M$，可取

$$
A_g^0=8(p+1)(KS_g+2/(\rho\gamma))+8(p+2)S_g/\gamma .
$$

**回到盒中。** 先取 $s(x-L)$，把前 $k$ 项截到一，后面改为零。补位变量不出现在原约束中，故补位等式都保留。取其与全部上界行的 $A^0$ 最大值 $T$，截断改变量逐项至多 $TD$。单项式在 $[L,11/20]^q$ 上每次替换一个因子，令 $L_g=s^{-1}\sum|g_a|\deg w_a$，得到

$$
A_g=A_g^0+TL_g,\qquad J_g=KS_g+TL_g .
$$

后一式用于附加读数。换元可能产生很大的有理数，本界只追求可证。

### 从近似点返回可行见证

先按[精确点公式](RANK-LOCUS.md)分出有符号的松弛，暂不检查等式。全部松弛的绝对份额之和至多 $1/4$，所以余下基点或平衡行仍为正。目标仍为一，成本至多 $1+2a$，其中 $a=\sum_{\rm 不等式}\rho_i r_i(y)$。等式误差按下列方式消掉。

* 列版本的未平移新列仅在中心有误差 $-M\rho_i E_i(y)$。取满足 $b_iV=e_i$ 的行向量，$e_i$ 取对应的新增等式列。将 $M\rho_i E_i(y)b_i$ 加到中心行。修正后像是旧像的线性列扩展，秩不增。令 $B_i=\rho_i\|b_i\|_1$。
* 行版本新增等式误差为 $E_i(y)F_{W_{00}}$。取 $C^\top b_i=e_i$，从系数表减去 $E_i(y)b_i H_{W_{00}}$。像只作行运算，全部耦合成立。令 $B_i=\|b_i\|_1$。

两种逆像都存在，由程序直接消元后回乘核对。总修正量至多 $b=\sum_{\rm 等式}B_i r_i$，得分至少 $1-b$。以成本与一的较大者归一，它至多 $1+2a+b$，故缺口至多 $2(a+b)$。不等式取 $B_i=\rho_i$。列修正不改变任何参数行，行修正只添加轴零组的方向，根门本组不变，因此能读回同一个 $y$。

## 2　从多项式上界得到原题的严格支撑

借用研究台 [QuantitativeMomentPenalty](https://www.goldbach.tech/problems/ai-foundations/?lemma=L-ai-foundations-quantitative-moment-penalty) 中 `RankMoment.transfer` 的思想。该定理用同一点上的统一单项式误差吸收目标扰动。这里每条约束有自己的误差系数，提取点也允许违反约束。核验以下有理多项式恒等式

$$
U-P=\sum_j c_j Q_j^2+\sum_i m_i E_i+\sum_j n_j G_j,\quad
 c_j\ge0,\qquad n_j\text{ 的系数非负}.
$$

把各乘子的系数绝对和记为 $b_i$，相同约束累加。盒内必有 $P-U\le\sum b_i r_i$。加上上一节读数误差，取

$$
K'=J_P+\sum b_i A_i,\qquad \eta=(1+K'+|U|)^{-1}.
$$

程序给出扰动后的**实际目标表** $Z'$，满足

$$
\langle Z',F\rangle=1-D+\eta\widehat P(F)
 \le 1+\eta U-(1-\eta K')D .
$$

因此达到新上界的恰好是 $S$ 中达到 $P=U$ 的全部解所对应的原始见证。给定达到点时这给全局最优值。没有达到点时只给上界。程序检查分解，不搜索这类分解。`RankLocus.transfer` 在 Lean 中证明了从分项估计及一个达到点到最大值和全取等判据的步骤。

例如 $x+y\le1$ 时 $xy\le1/4$。用 $4(1/4-xy)=(x-y)^2+(1+x+y)(1-x-y)$ 得唯一取等点。第一个读数为待优化多项式，`proof.squares` 各项为权重与多项式。`equalities,inequalities` 的每项为从零开始的原约束号和乘子，等式须用保留的基。

```json
{"model":"rank_locus_support","family":{"variables":2,"side":"rows","inequalities":[[[[0,0],1],[[1,0],-1],[[0,1],-1]]],"readouts":[[[[1,1],1]]]},"bound":"1/4","proof":{"squares":[["1/4",[[[1,0],1],[[0,1],-1]]]],"inequalities":[[0,[[[0,0],"1/4"],[[1,0],"1/4"],[[0,1],"1/4"]]]]},"point":["1/2","1/2"]}
```

## 3　怎样复验

下面输入尚未取到等号的有理点。`origin.gap_upper` 给反向上界，`gap` 是把修正后的原系数直接乘回原表所得的实际缺口。将返回的 `witness` 代替 `point`，也可读入其他带号有理见证。`losses` 按保留等式、原不等式、上界行的顺序。`bounds` 给盒内的 $A_i$。`readouts` 是原像上的实际读数，`requested` 是截断后的多项式值。`verify_rank_locus_near` 和 `verify_rank_locus_support` 均按原请求及 `answer` 复验。

```json
{"model":"rank_locus_near","family":{"variables":1,"equalities":[[[[2],2],[[0],-1]]],"readouts":[[[[3],4]]]},"point":["707/1000"]}
```

```json
{"model":"rank_locus_near","family":{"variables":1,"side":"rows","equalities":[[[[2],2],[[0],-1]]],"readouts":[[[[3],4]]]},"point":["707/1000"]}
```
