# 第七轮 · 截断边界的有符号估计与逐格负质量

整理　**Le Cao**　·　[首页](../../README.md) · [总索引](../README.md) · [素数分拆、量子方法与筛法](../contents/research-quantum.md)

2026-12-16 · [立方体公式](PHASE-MOBIUS-CUBES.md) · [符号投影](QUANTUM-MOBIUS.md)

沿用 $M,L,D,S,Q$，反射端为全 $\Lambda$。称 $b\le D$ 的非空格为边界，记

$$
T_s^{\partial}=\sum_{b\le D,v}K_s(b,v)\Lambda(M-sbv),\qquad
 U_{\partial}=\sum_sT_s^\partial,\qquad
 W_{\partial}=\sum_{s,b,v:\ b\le D}|K_s(b,v)|\Lambda(M-sbv).
$$

最后一式的范围为全部 $s$，仅 $b\le D$，且 $sbv<M$。下文同时给出有符号量和先在每个 $(s,b,v)$ 内干涉、随后分别取模的量。两者都与 $N_S$ 不同。

## 1. 低模数主项所需的统一估计

对 $P$ 为 $M$ 或 $MQ$，记

$$
G_P(z)=\sum_{(b,P)=1}\frac{\mu(b)}{\varphi(b)b^z}
        =\zeta(1+z)^{-1}H_P(z).
$$

当 $\Re z>0$ 可逐项相乘。$H_P$ 在 $p\nmid P$ 的因子为 $(1-p^{-z}/(p-1))/(1-p^{-1-z})$，在 $p\mid P$ 为 $(1-p^{-1-z})^{-1}$。前一类除常数项外的绝对和在 $\Re z=-1/4$ 为 $O(p^{-7/4})$，后一类全乘积在该处为 $M^{o(1)}$。后者由将 $p\mid P$ 从小到大排，第 $j$ 个至少 $j+1$，共有 $O(L)$ 个得到。在 $\Re z=0$ 绝对和至多 $L^{O(1)}$。

由经典素数定理的莫比乌斯余项 $\sum_{n\le x}\mu(n)\ll_A x/\log^A(2x)$，对 $x\asymp D$，$i=0,1$，一致有

$$
\sum_{\substack{b\le x\\(b,P)=1}}
 \frac{\mu(b)(-\log b)^i}{\varphi(b)}=G_P^{(i)}(0)+O_A(L^{-A}).\tag{1}
$$

具体地，令 $h$ 为 $H_P$ 的系数。对卷积变量 $j\le\sqrt x$ 用分部求和截断 $\mu(n)/n$ 及其一次对数矩，余项可任取对数幂。$j>\sqrt x$ 用绝对矩 $\sum|h(j)|j^{1/4}\le M^{o(1)}$ 付幂次尾，若有对数可牺牲半个指数。于是 $G_P(0)=0$，$G'_P(0)=H_P(0)$。在 $P=M$ 时后者即 $\mathfrak S(M)$。差分 (1) 使任意固定比例子段的两个主项均消失。

对立方体篇的 $A_D$，先按该篇第 3 节删去 $(d,M)>1$ 的项。用 [Bombieri–Vinogradov 定理的最大端点形式](https://personal.science.psu.edu/rcv4/Bombieri.pdf)及分部求和。每个权的上界与总变差均 $\le L$，$D=M^{1/3}+O(1)$ 远在可用范围内。主项是

$$
\sum_{\substack{d\le D\\(d,M)=1}}\frac{\mu(d)}{\varphi(d)}
 \int_0^{M-d}\log((M-y)/d)\,dy
 =\sum_{\substack{d\le D\\(d,M)=1}}\frac{\mu(d)}{\varphi(d)}
 [M(L-1-\log d)+d].
$$

最后一项 $O(DL)$，代入 (1) 得 $A_D=\mathfrak S(M)M+O_A(M/L^A)$。未使用真配对下界。

## 2. 逐偶数的带符号边界估计

令 $V(s)$ 为任一实或复权，$1\le s\le M$ 上上确界与总变差之和 $\le L^C$。则对任意固定 $A,C$，

$$
\boxed{\quad\left|\sum_s V(s)T_s^\partial\right|
              \ll_{A,C}M/L^A.\quad}\tag{2}
$$

这一式比只求 $U_\partial$ 多保留了任意一段、至多对数幂次的跳点和有界低频对数相位。不包含由所有 $T_s^\partial$ 事后选择的自由符号。

证明。$D/Q<b\le D$。先丢掉 $v>L^B$。所有 $S$ 光滑数的 $\sum v^{-1/2}$ 收敛，故由直接计数，这部分绝对贡献 $\ll M L^{C+2-B/2}$。以下 $B$ 依 $A,C$ 充分大。对 $(bv,M)>1$ 仍用素数幂上界，计重至多原分解数。以 $\sum_{e\mid(s,Q)}\mu(e)$ 表达 $(s,Q)=1$，若 $(e,M)>1$ 部分也仅来自上述异常反射幂。写 $s=e t$，实际模数 $bev\ll D Q L^B$。每个模数至多 $O(Q L^B)$ 次，分部求和的变差损失为 $O(L^{C+1})$，故可任取对数节省。

换成连续主项后，令 $R=\operatorname{rad}v$。每个 $b,v,e$ 给

$$
\frac{\mu(e)bev}{\varphi(bev)}
 \mu(b)\int_1^{M/(bev)}
 V(et)\,[A_R(b/D)\log(etv)-B_R(b/D)]\,dt .
$$

换元 $x=bevt/M$。下限可统一从 $x=0$ 起，$V$ 向 1 以下常值延拓，绝对代价至多 $O(DL^{O_{A,C}(1)})$。因 $(b,ev)=1$，余下 $b$ 权为 $\mu(b)/\varphi(b)$ 乘

$$
\frac{M\mu(e)}{\varphi(ev)}
 \int_0^1 V(Mx/(bv))
       [A_R(b/D)\log(Mx/b)-B_R(b/D)]\,dx .
$$

按 $D/\delta$ 有限分段，积分作为 $b$ 的函数的上确界和总变差均 $\ll L^{C+1}$。这是因为固定 $x$ 时自变量单调且 $\int_0^1|\log x|\,dx=1$。在 $[D/Q,D]$ 上用 (1) 的零阶部分及分部求和即证 (2)。特别地，若只允许至多 $L^C$ 个连续区间各选一个符号，所得负部之和为 $O_{A,C}(M/L^A)$。

## 3. 同一边界提前取模的代价

现取 $M=4^k$。记

$$
c_Q=\prod_{p\mid2Q}(1-1/p),\quad
 \pi_R=\prod_{p\mid R}\frac1{p-1}
       \prod_{p\mid Q/R}\frac{p-2}{p-1},
 \qquad
 J_R=\int_{1/R}^1|A_R(t)|\,\frac{dt}t.
$$

其中 $R\mid Q$，$J_1=0$。权 $\pi_R$ 的和为 1。令 $\mathcal J_S=\sum_{R\mid Q}\pi_R J_R$。只要 $S$ 非空，单素数支撑就给严格正贡献。则

$$
\boxed{\quad W_\partial=\left(\tfrac23 c_Q\mathcal J_S+o(1)\right)ML,\qquad
 \sum_{s,b,v:\ b\le D}(-K_s(b,v))_+\Lambda(M-sbv)
   =\left(\tfrac13 c_Q\mathcal J_S+o(1)\right)ML.\quad}\tag{3}
$$

证明。沿用上节的模数平均和光滑尾，绝对值不增加各格权的变差，$\mu(b)$ 改为 $\mu^2(b)$。$Q$ 为奇数，所有 $ev$ 均与 $M$ 互素。积分内

$$
|A_R(b/D)\log(Mx/b)-B_R(b/D)|
   =\tfrac23 L|A_R(b/D)|+O_Q(1+|\log x|).
$$

对固定 $v$，$e$ 的主项系数给 $\sum_{e\mid Q}\mu(e)/\varphi(ev)$。再对 $\operatorname{rad} v=R$ 求和，$p\nmid R$ 的因子为 $1-1/(p-1)$，$p\mid R$ 的因子为 $\sum_{a\ge1}(1-1/p)/\varphi(p^a)=1/(p-1)$。可绝对补齐 $v$ 尾，得到 $\pi_R$。

最后 $\mu^2(b)[(b,2Q)=1]/\varphi(b)$ 的级数除以 $\zeta(1+z)$，在 $z=0$ 绝对收敛且值为 $c_Q$。确实 $p\nmid2Q$ 时局部乘积 $(1+p^{-z}/(p-1))(1-p^{-1-z})$ 在 0 取 1，非恒定项绝对和为 $O(p^{-2})$，在 $-1/4$ 也可求和。因此固定 $0<a<b'\le1$ 的区间 $(aD,b'D]$ 质量为 $c_Q\log(b'/a)+o(1)$，可按各个跳点相加。得到第一式。第二式由 $(W_\partial-U_\partial)/2$ 与 (2) 得出。

**方向核对。** 取负部是凸操作，故 $\sum_s(-T_s^\partial)_+$ 至多是 (3) 第二式，不能由此断言它有同样的下界。该式证明逐格支付边界负项会超出 $M$ 预算，(2) 证明合并连续余因子时损失极小。两者之间正是未解决的逐组符号。若 $2310\mid M$，非空边界要求 $v>1$，反射端只能为少数素数幂，$W_\partial\ll_\epsilon M^\epsilon$。故 (3) 的正常数不应照搬给所有偶数。

## 4. 指定四素数的系数

对 $S=\{3,5,7,11\}$ 有

$$
\frac{c_Q\mathcal J_S}{3}
 =\frac{\log3}{18}+\frac{\log5}{90}+\frac{\log7}{210}+\frac{\log11}{462}
 \in(0.093373,0.093374).
$$

完全用有理数核对的方法为，对每个 $R\mid1155$ 把正约数排为 $1=v_0<\cdots<v_m=R$，计算

$$
J_R=\sum_{i=0}^{m-1}\left|\sum_{j>i}\mu(v_j)\right|
           \log(v_{i+1}/v_i).
$$

给每个素数 $p$ 的系数加上 $(c_Q/3)\pi_R|\sum_{j>i}\mu(v_j)|([p\mid v_{i+1}]-[p\mid v_i])$ 即可。计算环境逐分母核算见[有限核验](PHASE-VERIFY-SEVEN.md)。这个常数乘的是逐格负部的 $ML$，不能拿来给 $N_S/M$ 报常数。

**同期进展。** [联合筛法分组篇](CROSS-PAIR-SIGNED-GROUPS.md)式 (3)(4) 也完成了有符号边界的任意对数节省，并允许按 $v,h$ 附加位置窗。两边共用的实质是先在真实模数 $evb$ 上处理反射位置，再在 $b$ 上保留莫比乌斯符号。本篇第 3–4 节另行量化提前取模的精确损失。
