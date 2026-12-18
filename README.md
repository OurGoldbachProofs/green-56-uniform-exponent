# Green 第 56 题的素数一致指数反例 / A prime-uniform inverse theorem fails

在 $s=2$ 时，即使允许前因子依赖素数，也不能对全部素数 $p>2$ 选用同一个正指数。这里否定的是 [Green 第 56 题](https://people.maths.ox.ac.uk/greenbj/papers/open-problems.pdf#page=27) 中指数的一致性。固定 $p$ 后让指数随 $p$ 改变仍是不同的命题。

**Lean 4.36.0 · Goldbach CI 已验收 / Accepted.** 已逐文件核对 11 个证明文件的 SHA-256。下表链接到原始回执。[独立构建记录 / Verification runs](https://github.com/OurGoldbachProofs/green-56-uniform-exponent/actions/workflows/verify.yml)

At $s=2$ no positive exponent works for all primes $p>2$, even with a positive prefactor depending on $p$. The argument leaves fixed-prime bounds with prime-dependent exponents untouched.

## 定理入口 / Results

| 结果与源码 / Source | 类型 / Result | 证据 / Evidence |
|---|---|---|
| [Green 56 · 素数一致指数 / prime-uniform exponent](Conjectures/Cuts/Refute6a06ea8fc1de64679f146940.lean#L12) | 反例 / Refutation | [题面](https://github.com/google-deepmind/formal-conjectures/blob/3bc39c3ca064f803f3c959ece04039846e6b3b33/FormalConjectures/GreensOpenProblems/56.lean) · [任务](https://www.goldbach.tech/problems/ben-green/api/task?lemma=L-ben-green-gowers-uniform) · [验收回执](https://www.goldbach.tech/api/v1/submissions/sub_0799c77757bfaf56b97a81bc418502f5) |

## 背景与方法 / Context and proof

原命题对每个 $s\ge1$ 先选 $C(s)>0$，再对每个素数 $p>s$ 选 $c(s,p)>0$。对任意维数、模长至多一且 $U^{s+1}$ 范数至少为 $0<\delta\le1$ 的函数，要求它和某个次数至多为 $s$ 的经典多项式相位的归一化相关至少为 $c(s,p)\delta^{C(s)}$。

[Base](Conjectures/Cuts/Refute6a06ea8fc1de64679f146940/Base.lean) 在 $x<p/4$ 放置相位 $\exp(2\pi i x^2/(2mp))$，区间外置零，再取 $n$ 重张量积。`GU.u3` 给出 $U^3\ge100^{-n}$。`GU.corr` 在 $m\ge2$、$p\ge100m^3$ 时把与任意二次相位的相关平方压到 $(10/m)^n$ 以下或等于该值，允许跨坐标项。给定候选 $C$，先取 $10/m<100^{-2C}$，再固定足够大的素数，最后增大 $n$ 即可消去任意正前因子。`GU.finish` 将这一反例代回全称命题。

## 构建与核验 / Reproduction

从 [Goldbach 固定快照](https://github.com/CGandGameEngineLearner/goldbach-proofs/tree/063cd2f811674319542414fa296c354e4dbf7b36/lean) 提取传递依赖，保留原模块名、[工具链](lean-toolchain) 和 [依赖锁](lake-manifest.json)。Mathlib 锁定在 [fc4f59e5](https://github.com/leanprover-community/mathlib4/commit/fc4f59e577feb1a4956671bc04ac18aaaf8cd842)。在装有 Git、elan 和 Python 3.9+ 的独立目录执行以下命令。

```bash
git clone https://github.com/OurGoldbachProofs/green-56-uniform-exponent.git
cd green-56-uniform-exponent
python3 audit_check.py
lake exe cache get
lake env lean --version
lake build
lake env lean Audit.lean > audit.txt
python3 audit_check.py audit.txt
```

[Results.lean](Results.lean) 汇集入口。[Audit.lean](Audit.lean) 对顶层定理和关键引理运行 `#check` 和 `#print axioms`。原平台回执中顶层定理的公理只有 `propext`、`Classical.choice`、`Quot.sound`，无 `sorryAx`。定理显式前提以源码为准。[核验程序](audit_check.py) 比对文件集合与哈希，并检查公理输出。[Linux 工作流](.github/workflows/verify.yml) 在新检出中复用 Mathlib 缓存，从源码构建本仓模块。平台回执与本仓运行分别记录。

### 独立核验结果 / Independent verification

[GitHub Actions #50286412592](https://github.com/OurGoldbachProofs/green-56-uniform-exponent/actions/runs/50286412592) 于 2026-12-18 11:34:13 UTC 成功完成。核验提交 [`01c2c538cb`](https://github.com/OurGoldbachProofs/green-56-uniform-exponent/commit/01c2c538cb19bee39b9d37ba9b6e4607ee055c72)。Linux x86-64，Lean 4.36.0，编译器 `611c117bfaf7`。复用 Mathlib 缓存，重新编译 11 个本仓证明文件。`lake build`、Lean 审计入口和哈希检查均以 0 退出。共核对 5 个声明，公理均为 `propext`、`Classical.choice`、`Quot.sound`。[逐项公理输出](AXIOMS.md)

## 贡献与时间 / Contributions

以下均为 **2026-12-16 UTC**。Git 作者时间来自原提交。平台完成时间来自验收回执，PR 创建和合并时间来自 GitHub 服务器。

| 内容 | 原提交者与源码 | Git 作者时间 | 平台验收 | PR 与创建时间 | 合并 |
|---|---|---|---|---|---|
| Green 56 · 素数一致指数 | [@jaan1025](https://github.com/CGandGameEngineLearner/goldbach-proofs/commit/e278d8a944cec55f0ed1651b20239e27db4b4697) · [`e278d8a94`](https://github.com/CGandGameEngineLearner/goldbach-proofs/blob/e278d8a944cec55f0ed1651b20239e27db4b4697/lean/Conjectures/Cuts/Refute6a06ea8fc1de64679f146940.lean) | 04:51:06 | [04:50:17](https://www.goldbach.tech/api/v1/submissions/sub_0799c77757bfaf56b97a81bc418502f5) | [#11640](https://github.com/CGandGameEngineLearner/goldbach-proofs/pull/11640) · 04:51:12 | [04:51:15](https://github.com/CGandGameEngineLearner/goldbach-proofs/commit/88b35d5e6d8cbbf41abb42b1882887ea952e42e3) |

[来源清单](provenance.json) 保存完整提交号、任务与提交回执、模型登记、文件哈希和合并记录。迁移保留证明字节和原作者，另加构建、审计和说明文件。历史优先权不在本次核验范围内。

## 引用与许可 / Citation and license

引用时请列出对应贡献者、表中原始提交和本仓所用版本。源码沿用 [Apache-2.0](LICENSE)。保留原文件中的署名与第三方说明。题面改编自 The Formal Conjectures Authors 的 [Formal Conjectures](https://github.com/google-deepmind/formal-conjectures/tree/3bc39c3ca064f803f3c959ece04039846e6b3b33)，采用 Apache-2.0。
