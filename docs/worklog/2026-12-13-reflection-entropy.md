# 反射染色、短窗均方与哥德巴赫配对

整理　**Le Cao**　·　[首页](../../README.md) · [总索引](../README.md) · [推导、计算与复核记录](README.md)

*阶段记录。结论以当时的输入、参数和核验范围为限。*

2026-12-13 · 方法评估与纸面推导

**优先检查熵论证允许哪些仿冒品。** 对每个固定的整数窗长，可以构造指数多个非负替代权。它们只在真素数上取非零值，和真素数权的短窗差具有单对数量级的均方上界，却全部缺失指定偶数的配对。若论证只要求下文的误差精度，单靠这项检验排除不了它们。

原问题截图提到两项困难。一是据称 T2 会推出 U*，涉及黎曼 ζ 函数零点在 $\alpha$ 略大于 1 时的短窗对关联上界。二是熵方法可能仍受筛法奇偶性障碍影响。截图没有给出 T2、U* 的公式、仿冒品的定义和概率分布。因此下文只评估可复用的方法，尚不能判断 T2 的真伪或核实上述蕴含。

## 1. 项目中已有的构造

以下链接固定到本地保存的官方源码快照 原版本。本次核对了定理陈述，未重新编译 Lean。各行有各自的存在性结论，使用时须另证同一份替代权同时满足所需条件。

| 已有材料 | 能保留的信息 | 仍可缺失的信息 |
| --- | --- | --- |
| [Linnik 反射构造](https://github.com/CGandGameEngineLearner/goldbach-proofs/blob/c6a5a42cd0b842eec733443a0beacaa839792dba/lean/Conjectures/Goldbach/RedTeamALinnikShiftShadow.lean#L752) | 素数对数权的全频率傅里叶和误差为 $O(\sqrt N\log^2 N)$，其他和值的卷积误差按各自表示数控制 | 指定偶数 $N$ 的卷积可以恰为零 |
| [Liouville 与 Möbius 测试](https://github.com/CGandGameEngineLearner/goldbach-proofs/blob/c6a5a42cd0b842eec733443a0beacaa839792dba/lean/Conjectures/Goldbach/RedTeamALiouvilleFamilyShadow.lean#L1711)及[粗糙数分层](https://github.com/CGandGameEngineLearner/goldbach-proofs/blob/c6a5a42cd0b842eec733443a0beacaa839792dba/lean/Conjectures/Goldbach/RedARoughFactorFiberShadow.lean#L2018) | 对素数集 $E$，用 $2\mathbf1_U$ 逼近 $\mathbf1_E$，在定理规定的进程窗、阻尼测试和部分因子分层中误差为 $O(N^{1/4}/\log^{1/8}N)$ | $U$ 中没有和为 $N$ 的两个元素 |
| [几乎素数奇偶性恒等式](https://github.com/CGandGameEngineLearner/goldbach-proofs/blob/c6a5a42cd0b842eec733443a0beacaa839792dba/lean/Conjectures/Goldbach/AlmostPrimeParityDetector.lean#L3) | 在规定的素数与受限半素数补数集合上，候选数 $D$、补数的 Liouville 符号和 $J$、素数补数个数 $R$ 满足 $D-J=2R$ | 要得到 $R>0$ 还须独立证明 $J<D$ |

该笔记在 $N=2^j$、$D=\lfloor\log N\rfloor$ 时构造两组源权。两者在小模数普通剩余类上的误差都有任意对数幂节省，但中心化 Möbius 统计量相差至少常数倍的 $N/\log\log N$。滑动窗口与 Parseval 恒等式控制了平方根以下的主弧，带符号的次弧贡献仍须另估。

## 2. 纸面引理：固定窗长下有多少无配对替代权

设 $N\ge 6$ 为偶数，$w(k)=\log k$ 当 $k\le N$ 是素数，其余整数上取零。将 $0,\ldots,N$ 按 $k\mapsto N-k$ 分组。令 $c=N/2$，记含至少一个素数的二元组数为 $M$。每组至多含两个素数，故 $M\ge(\pi(N)-1)/2$。

每个二元组 $\{a,b\}$ 取 $a<b$，独立等概率选取 $\sigma\in\{-1,1\}$，令

$$
h(a)=(1+\sigma)w(a),\qquad h(b)=(1-\sigma)w(b).
$$

令 $h(c)=0$，区间外也取零。每个含素数的二元组都有两种不同的权重配置，故恰有 $2^M$ 个不同的 $h$。它们都满足

$$
0\le h\le 2w,\qquad \sum_{k=0}^N h(k)h(N-k)=0.
$$

固定正整数 $H$，记 $I_x=(x,x+H]$，$D_H(x)=\sum_{k\in I_x}(h(k)-w(k))$。**至少 $2^{M-1}$ 个不同的 $h$ 满足**

$$
\sum_{x\in\mathbb Z}|D_H(x)|^2
\le 2H\sum_{p\le N,\ p\ {\rm prime}}(\log p)^2
\ll HN\log N.
$$

**证明。** 中央项是确定的 $-w(c)\mathbf1_{I_x}(c)$。其余各组贡献独立且均值为零，所以

$$
\begin{aligned}
\mathbb E|D_H(x)|^2
&=w(c)^2\mathbf1_{I_x}(c)
+\sum_{\{a,b\}}
\big(w(a)\mathbf1_{I_x}(a)-w(b)\mathbf1_{I_x}(b)\big)^2\\
&\le \sum_{k\in I_x}w(k)^2 .
\end{aligned}
$$

最后一步用到组内两项均非负。每个整数恰被 $H$ 个整数起点的窗口覆盖。对 $x$ 求和得到期望上界 $H\sum_k w(k)^2$，再用 Markov 不等式即得数量下界。量级估计用到 $\sum_{p\le N}\log^2p\le\log N\,\theta(N)\ll N\log N$。

若在通过检验的染色中均匀抽样，其以 2 为底的香农熵至少为 $M-1$ 比特。这个计数依赖于选定的样本空间。换成其他抽样分布，不能直接沿用该概率结论。

## 3. 如何用这个引理检验 T2

1. **核对权重。** 构造允许把素数权翻倍或清零，并且依赖目标 $N$。若要求单位权、固定总质量或同一个模型覆盖多个 $N$，须重新验证构造。
2. **核对中心项。** 上面估计的是 $h-w$ 的窗口和。若要求 $h$ 的窗口和相对理论主项的方差，还要加入真素数本身的误差并核算常数。
3. **核对尺度。** 对预先指定的 $L$ 个窗长，逐项用 Markov 不等式再取并集，可让至少一半的染色同时满足各自的 $2LH\sum_k w(k)^2$ 上界。若要求常数与 $L$ 无关，或要求逐窗点态界，这一步仍不够。
4. **核对概率目标。** 若要排除所有仿冒品，一个合格反例就足够。若只要求坏事件概率很小，必须在原文的概率测度下重算。优先寻找能区分真实权与反射染色的联合算术条件。

## 4. Montgomery 短窗上界的边界

在黎曼猜想下，[Carneiro 等人的定理 9、10](https://arxiv.org/pdf/2108.09258)给出了 Montgomery 函数 $F(\alpha,T)$ 的区间积分界。比较 U* 时要写清积分核、窗口位置、宽度是否随 $T$ 缩小、是积分还是归一化平均，以及目标常数。固定宽度的结果不能直接保证缩窗平均有统一上界。

本地题库中的 [Selberg 短区间单对数方差目标](https://github.com/CGandGameEngineLearner/goldbach-proofs/blob/c6a5a42cd0b842eec733443a0beacaa839792dba/research/problems/goldbach/routes/rh-grh-windows/tasks/L-goldbach-selberg-theta-single-log.json)要求在 RH 下控制 $\theta((1+\delta)y)-\theta(y)-\delta y$ 的积分平方，目标上界为 $2.5571\delta X^2\log(2.0001/\delta)$。这里是乘法窗口且以理论主项为中心。第 2 节的加法窗口差值估计没有证明这道题，也没有建立它与 U* 的等价关系。

可以借用[六阶能量的重数分层](../RESEARCH-METHODS.md)分析高峰贡献，参考[一般情形的归约](2026-12-12-sixth-energy-circuits.md)检查最坏子集。原研究依赖的素分母整除性与整数行列式尚无可直接用于 ζ 零点的替代条件。下一步先补齐 T2、U* 和仿冒品的原文定义，再逐条检查第 3 节的条件。
