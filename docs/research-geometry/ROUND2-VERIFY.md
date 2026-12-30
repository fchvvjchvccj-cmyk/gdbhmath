# 第二轮复核与续算记录

整理　**Le Cao**　·　[首页](../../README.md) · [总索引](../README.md) · [几何恢复、观测与容量](../contents/research-geometry.md)

2026-12-16 · [研究索引](README.md) · 计算环境规范

## 1. 环境与版本

各目录下有 `src/`、`tmp/`、`logs/`、`checkpoints/`。下文只记复现信息与结论摘要。

本轮起始版本 原版本。运行输入为本地在编的独立脚本，经两端 SHA-256 比对。最终脚本提交 原版本，以 LF 文件为准。没有认领研究台任务或做 Lean 核验。

|运行子目录|输入文件|源码 SHA-256|
|---|---|---|
|odd|verify_odd.py|`5f9e7f80cd2e102ce597ffb334cbe3f284b498e88bc3ad1552752e69107b3178`|
|optic|verify_spectrum.py|`c387d5f23bccc9d3fc49098df4a96dd3db86b6b619b2cb94fb016c0fccbaa88b`|
|rows3|verify_round2_rows.py|`3ed2d0536f658dea2acea33cdde7b9097592fe3f0fe3f96a0b8f2bf7d6a02933`|

## 2. 实际命令与进度

三个最终运行均已结束，无待续进程。

* **[整数孔洞](ODD.md)**。从 3000 至 6000、再从 6030 至 900000，步长 30，优先找单点供给少的两个三角形。搜索策略没有证明目标最小。最终审计独立试除整个候选区间，过滤非零列，逐行核对重数和反射素性，枚举 64 种边集，实权见证乘二后用整数比较。
* **[最优单频](SPECTRUM.md)**。先扫频点 1 至 64，再从 65 续至 6834。用有理数控制圆周率和余弦级数误差，比较两种间距的前两名。另搜索平移对，逐个验证所有小模数。该搜索单独于八行最优性。
* **[前缀权](THREE-QUARTERS.md)与[互补边](ONE-PREFIX.md)**。首轮试跑 `rows/logs/geo2rowp.log` 暴露 $M=10^6$ 的 $(41,67,193)$ 行将第二格的 67 错算为第一格。式 (2) 改用 $1+\mathbf1_{a<b\le h}$。修正后 `rows2` 试跑、全跑通过，随后加入单前缀恒等式，在 `rows3` 用最终版本重新试跑、全跑。以纯整数比较幂阈值，检查三因子、四因子、重底、自环和配对。$10^6$、$3261274800$、$10^{12}$ 分别检查 677、35891、351338 条一般粗糙域的定向样本，含互补分拆数 0 至 3。试跑样本在全跑中复算，不重复累计。未穷举这些目标的全域，未检查渐近供给及例外集。

## 3. 已验证的检查点

各最终子目录均运行 `sha256sum -c SHA256SUMS`，源码、检查点及日志全通过。

|路径|SHA-256|
|---|---|
|odd/checkpoints/search.json|`f7e1d3e5216c249acc68a83c0c5cd53f4aad324f3914cae9ebb961e16a83816d`|
|odd/checkpoints/audit.json|`f82a4cfafd6f15aa188a277fa12aa0788b2174368cdc8a4f6226f1c52037d078`|
|optic/checkpoints/progress.json|`f26f1bc7ed6bfbf80388707cb17a43d455e9176640f5d3bea071ad6460f6742c`|
|optic/checkpoints/optimum.json|`f05abeddcc65a1303ada47402bcf8b46e4b5a89bafa3080ad6902eb3ddfaa6dc`|
|optic/checkpoints/shift.json|`f4b78d147eba52e4cc2ffdb440abd8ef0e88d8f86a1af42d40d34160826462c9`|
|rows3/checkpoints/checked-1000000.json|`1208a67c2c37b861211a3ccad548ae93a5e58bee811442492275dea84d3e21d3`|
|rows3/checkpoints/checked-3261274800.json|`b82e3f1cbfa991854b0ea900bd0cda532e7eb6e78161798b5a3f2e7567264720`|
|rows3/checkpoints/checked-1000000000000.json|`c047dfbf000ba52c4cc020a1cb20e0b580a08165da98eb62179a7c582e877596`|

原目录的 search 与 full 会续接已有进度。有限报告、纸面下界和逐点上界的证明对象不同。
