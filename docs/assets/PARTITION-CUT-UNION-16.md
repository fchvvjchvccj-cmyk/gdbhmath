# 多重并集的扩大范围，允许 $sk\ge16q$

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-p)　·　[A42　分拆、区分与匹配极值](../five-research/A.md#a42)

[已通过 Lean 检查的极值与系数 2 稳定性](PARTITION-CUT-UNION-STABILITY.md) · [加权定理](PARTITION-CUT-WEIGHTED-UNION.md) · [一致族证明及原式号](PARTITION-CUT-MULTIPLE-UNION.md)

## 1　定理

保留[加权定理](PARTITION-CUT-WEIGHTED-UNION.md)的所有定义，只作三处调整。

* $s\ge16$，取 $\alpha=16/s$。令 $j$ 常用当且仅当 $w\ge1810sj$。
* 对常用的 $j$ 检验 (14)，即 $U_j(p_j-v)\le (1-\alpha)^v U_j(p_j)$。
* 压缩后对称差上界中的常数由 $3$ 换为 $11$。下面给出新的误差估计，不在扩大范围内引用旧的 $10^{-5}$。

则 **(15) 和全部等号分类仍然成立**。特别地，对于 $n>q\ge k\ge1$，$sk\ge16q$ 时，[Frankl–Kupavskii 的 Conjecture 2](https://arxiv.org/pdf/1901.09278#page=3) 在该范围内的答案是

$$
\max_{0\le j\le\lfloor(q-k)/(s-1)\rfloor}
              \sum_{b=0}^j\binom{q-sj}{k-b}\binom{n-q+sj}b.           \tag{18}
$$

适用任意非负的大小权，只要其支撑满足 $sk\ge16q$ 且总有效权非零。对取补后的 $s$ 重 $t$ 交问题，独立抽样率 $y$ 的范围扩大至 $0<y\le1-16/s$。在 $s>32$ 时该上端超过 [Kupavskii 与 Shubin 定理 1.1(i)](https://arxiv.org/pdf/2612.36093#page=2) 中的 $1/2$。加权定理的同时比较 (17) 也直接适用。这里给出纸面证明。

## 2　压缩、取层和偏差

原 (3)、(4) 及其混合大小版本不变。以下用 $V_j$ 表示边界质量，$M$ 表示最大候选质量。对非常用层 $l$，仍用加权证明 §2.1 的释放位置方法。保留 $h=\lceil s/16\rceil$ 并写 $a=16h/s\in[1,2]$，得

$$
\frac{V_l}{V_0}\le
 \left(\frac{16 e\cdot1811}a e^{-16+a}\right)^l
 \le22^{-l}.                                                        \tag{19}
$$

末步用 $e^a/a\le e^2/2$，以及 $176\cdot1811 e^{-13}<1$。也可按 $a\le3/2$ 或 $a>3/2$ 两种情况分开，分别用 $s/h\le16$ 和 $s/h<32/3$，再比较 $22\cdot(11/4)\cdot1811\cdot16<2.718^{14.5}$ 与 $22\cdot(11/4)\cdot1811\cdot32/3<2.718^{14}$。这个整数分界替代初稿的 $e^{15/2}$，减少检验 (14) 所需的下标。

常用层上 $s\delta_j\le1/1810< e^{-15/2}$，把偏差改为

$$
R_j(X)=\max_r\left(\tfrac45|r-p_j|-h_X(r)\right).
$$

在原 §4 的两个半轴中，待估量分别为 $9u/5-sZ(u)$ 和 $sB(u)-u/5$。对任意 $D>0$，

$$
\Pr_{\mathcal V_j}(R_j\ge D)\le
 \frac{\exp(-25D/(3s))}{1-16\exp(-25/3)}
   +\frac{125^{-\lceil D/s\rceil}}{1-1/125}.                       \tag{20}
$$

内部在命中 $a$ 次时取 $v=\lceil5(D+sa)/9\rceil$，(7) 给出 $16^a\exp(-25(D/s+a)/3)$。外部在命中 $a$ 次时须 $a\ge\lceil D/s\rceil$ 且 $u\le5sa$，所以用 $(5es\delta_j)^a\le125^{-a}$。关键在于外部至少命中一次，不把取整丢掉。

下设 $\mu(\mathcal F)\ge5M/6$，只看正权行。依 (19)，非常用层的总质量至多 $M/21$。故可在 $\mathcal F$ 的常用边界配对中取偏差最小者 $(j,X)$。与 $Y\in\mathcal F\cap\mathcal V_l$ 近乎各取一半放入 (3)，如 $l$ 也常用，则

$$
R_l(Y)\ \ge\ \frac45\frac{\lfloor s/2\rfloor}{s}s|l-j|
             \ \ge\ \tfrac38 s|l-j|.
$$

令 $b=|l-j|\ge1$。用 (19)、(20)、$e^{25/8}>22$ 得统一上界

$$
\mu(\mathcal F\cap\mathcal V_l)\le M D_b,\qquad
 D_b=\frac{101}{100}\left(22^{-b}+125^{-\lceil3b/8\rceil}\right).
                                                                    \tag{21}
$$

下面会用到两个有理数可核对的总量界，

$$
2\sum_{b\ge1}D_b e^{b/50}<\frac7{50},\qquad
  2\sum_{b\ge1}\sqrt{D_b}\,e^{b/50}<\frac{19}{25}.                    \tag{22}
$$

直接用 $e^{1/50}\le50/49$，$D_{b+8}\le10^{-6}D_b$。前八项的 $10^4\sqrt{D_b}$ 分别小于 $2324,1009,127,84,81,8,8,8$，每项平方比较即可。两条和式均可用前八项之和除以 $1-(50/49)^8/1000$。特别 $V_j\ge(5/6-7/50)M$。

## 3　一个例外迫使出现的缺口

若正权成员有例外，沿用原 (9) 的 $T=\lfloor s/4\rfloor,m,H,Y$，令 $x=m/s,\ z=\min(1,16x)$，$\delta=\delta_j$。原 (11) 给出同一个禁入证明，内侧取 $\alpha=16/s$。概率下界分别为

$$
\left(1-e^{-1}-\frac{2}{e^6-2}\right)z>\frac35 z,\qquad
  \left(1-\frac{8e}{e^{15/2}-8e}\right)e^{-4\delta H}
          >\frac{49}{50}e^{-4\delta H}.
$$

前者仍保留最后 $m$ 位至少命中一次的条件。后者如 $H>0$，用 $H<2j\le W_j/2$。因此

$$
L:=\mu(\mathcal M_j\setminus\mathcal F)
 >\left(\frac56-\frac7{50}\right)\frac35\frac{49}{50}M z e^{-4\delta H}
 >\tfrac25 M z e^{-4\delta H}.                                      \tag{23}
$$

## 4　两个窗口估计

仍令 $\mathcal O=\mathcal F\setminus\mathcal M_j$，$G_l=\mu(\mathcal O\cap\mathcal V_l)$。下列估计均在正质量的 $\mathcal V_l$ 上进行，$l\ne j$。空层自动满足上界。

**短窗口。** 若 $z<1/2$，则 $x<1/32$，$m<T$，并且

$$
G_l\le36x^2 V_l.                        \tag{24}
$$

事实上，原 (9) 对 $m+1$ 失败，给出 $u<4md$ 与 $d=j-E_Y(p_j+u)\ge1$。若 $l>j$，窗口 $(p_j,p_j+u]$ 全在第 $l$ 层外部，至少命中 $d+1$ 个，概率至多 $(4xd)^{d+1}/(d+1)!$。

若 $l<j$ 且 $d\le b=j-l$，给定 $(p_j,p_l]$ 的总命中数 $a\ge b+1$。前 $4md$ 个位置之外至多有 $b-d$ 次命中。此事件的概率随 $a$ 非增，因为可以用同一随机排列的前 $a$ 项同时取样。用 $a=b+1$ 估计，所需概率至多

$$
\binom{b+1}{d+1}\left(\frac{4md}{sb}\right)^{d+1}
       \le 2\frac{(4xd)^{d+1}}{(d+1)!}.
$$

这里 $(b+1)b\cdots(b+1-d)\le2b^{d+1}$。统一使用较大的上界对 $d$ 求和。注意 $d^{d+1}/(d+1)!\le 3^{d-1}/2$。相邻比为 $(1+1/d)^{d+1}(d+1)/(d+2)$，$d=1,2$ 直接算，$d\ge3$ 时最多 $e(1+1/(d(d+2)))<3$。所以较大的和至多 $16x^2/(1-12x)$。

若 $l<j$ 且 $d>b$，必须 $sb<u<4md$，从而 $d>8b$。设 $a=d-b\ge8$，在第 $l$ 层外部最前 $4md-sb\le4ma$ 个位置要命中至少 $a$ 次，概率至多 $(4ex)^a$。再加上这一尾项得到

$$
\frac{16x^2}{1-12x}+\frac{(4ex)^8}{1-4ex}<36x^2,
$$

用 $x<1/32$、$e<11/4$ 即可。以上对给定总数的条件上界均与具体总数无关。

**长窗口。** 若 $H>16b$，则 $m=1$，$x=1/s$，并有

$$
G_l\le \tfrac14 x^2 e^{-8\delta H}V_l.        \tag{25}
$$

此时每个例外都有 $u\ge H$ 且 $d>u/2>8b$。若 $l>j$，第 $l$ 层外部至多 $2d$ 个指定位置中须命中 $a=d+1$ 次以上。若 $l<j$，则 $d>b$，第 $l$ 层外部开头至多 $2d-sb\le2(d-b)$ 个位置须命中 $a=d-b$ 次以上。两种情况都有 $a\ge8,\ a>7H/16$，且对固定 $l$ 不同 $d$ 给出不同 $a$。故概率至多

$$
\sum_{a\ge8,\,a>7H/16}(2e/s)^a
   \le x^2 e^{-7H/256}
       \left(\frac{11}{2}\right)^2
       \frac{(11/32)^6(16/15)^8}{1-(11/32)(16/15)}
   <\tfrac14 x^2 e^{-8\delta H}.
$$

使用了 $e^{1/16}\le16/15$ 与 $8\delta\le e^{-15/2}/2<7/256$。

## 5　合并与取等

当 $H\le16b$ 时，$4\delta H\le b/50$。若 $z<1/2$，在这些层对 (21)、(24) 取几何平均，其余层对 (21)、(25) 取几何平均。由 (22)，

$$
G:=\mu(\mathcal O)\le\sum_{l\ne j} G_l
 \le 6xM e^{-4\delta H}\frac{19}{25}
 <\tfrac13 Mz e^{-4\delta H}.
$$

若 $z\ge1/2$，在 $H\le16b$ 的层直接用 (21)。其余层满足 (25)，此时 $x=1/s\le1/16$。于是

$$
G\le M e^{-4\delta H}\left(\frac7{50}+\frac1{32}\frac{19}{25}\right)
        <\tfrac13 Mz e^{-4\delta H}.
$$

结合 (23)，$L>6G/5$，从而 $L+G\le11(L-G)\le11(M-\mu(\mathcal F))$。没有正权例外时直接成立。若 $\mu(\mathcal F)<5M/6$，任一最大候选都给出对称差不超过 $11(M-\mu(\mathcal F))$。

取等时再次得到压缩族在正权层上恰为某个候选。[加权证明 §3](PARTITION-CUT-WEIGHTED-UNION.md) 的撤销压缩论证只用到了 $(s-2)\alpha\ge1$、$s\ge3$ 及正质量常用层存在，在此范围均成立。$\square$

## 6　怎样实际求值

多重并集工具仅用 Python 标准库。运行以下三个例子。

| 共同的 $q=200,s=64,k=50$，仅改变 $n$ | 最优 $j$ | 最优构造 |
|---|---:|---|
| $800$ | 0 | 全在固定的 200 点内 |
| $10^{14}$ | 1 | 固定 136 点以外至多有 1 点 |
| $10^{26}$ | 2 | 固定 72 点以外至多有 2 点 |

三组都满足 $sk=16q$。这时 $2k=100<q-s+3=139$。输出 `indices` 为全部最大下标。若 `exact_by_paper` 为假，则只得到候选下界。为真表示落入本地纸面定理的充分范围。`shifted_stability` 是已压缩族的误差系数。`uniform` 去掉不可行的末端空候选。`weighted n q s 路径` 使用按大小指定每个集合权重的 JSON 对象，如 `{"50":2,"51":3}`，默认未出现的权为零，命令行权为整数。`biased n q s 1/4` 的最后一项是并问题的抽样率，结果为共用分母的整数分子。

`capacity 路径` 读入 `{"rows":[[2,3],[1,3],[4,8]],"copies":[1,1,1]}`，最大覆盖 5，最早证书位置 3。`realize 路径` 直接读入行列表 `[[2,3],[1,3],[4,8]]`，返回 `[[2,3],[1,2],[4,5]]`。两者逐行处理，允许多行原来相同。`strategy n q s 路径` 仅提取证明参数，输入是已压缩正权成员组成的行列表，不会验证整个族的 $U(s,q)$。默认按本篇估计，`--factor 64` 使用原强稳定性估计。坐标从 1 开始。

独立测试含四点底集全部族、枚举各行替代后并集、所有小规模压缩向下族、两候选精确并列、分段位置、充分判据的负例和有理数常数核对。计算的作用是核对证明中的步骤与程序。旧范围以外的小样本不构成无限族的证明。
