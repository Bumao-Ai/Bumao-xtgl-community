# Bumao XTGL · Community

![license](https://img.shields.io/badge/license-Apache--2.0-blue)
![python](https://img.shields.io/badge/python-3.12%2B-blue)
![rules](https://img.shields.io/badge/rules-59-brightgreen)
![checks](https://img.shields.io/badge/checks-44-brightgreen)
![local](https://img.shields.io/badge/local--first-no%20cloud-informational)
[![XERJ Corpus Hub contributor](https://hub.xerj.org/contributors/Bumao-Ai/badge.svg)](https://hub.xerj.org/contributors/Bumao-Ai)

> **Version** — the application version is `0.37`; the corresponding release tag is `v0.37`.
> **版本** — 应用内版本为 `0.37`，对应的发布版本标签为 `v0.37`。

59 rules across 15 chapters, 44 automated checks, and a local web console. Run an AI agent under readable rules and receive a clear pass or fail result after each run.

**What it is** — the full edition: rule set, gate set and a local console.
**Who it's for** — individuals and small teams that need auditable AI usage.
**What it solves** — it makes agent actions reviewable: rules define what is allowed, and checks show whether the run complied.

![Console overview](20_view/screens/console-overview.png)
*The local console showing repository metadata and the check entry point. When only this repository is cloned, panels that compare multiple editions report that their data is unavailable.*

## Current version v0.37 — what this release brings

- **59 rules across 15 chapters, 44 automated checks, and a local web console.**
- The complete edition includes readable rules, automated verification, and a console for reviewing results.
- Application version `0.37` corresponds to release tag `v0.37`.
- Runs locally and requires no cloud service. Internal-only information is not included.
- The release verification record reports 44 passing checks. Use the commands below to reproduce the result.

## Quick start (30 seconds)

```bash
git clone -b v0.37 https://github.com/Bumao-Ai/bumao-xtgl-community.git
cd bumao-xtgl-community/10_rac
python BumaoXTGL_Community_v01.py whoami
python BumaoXTGL_Community_v01.py check --strict   # exit code is the verdict
```

Console:

```bash
cd ../20_view/web
python serve.py            # prints the real local address
```

Download the `v0.37` release from the Releases page and verify the archive against `SHA256SUMS`.

> Counting: **59 rules / 44 checks** are two dimensions. Rules are the written clauses (15 chapters); checks are the gates that inspect them. One rule can be covered by several gates, and one gate can span several rules.

## Verification

| Item | Value | How to verify |
|---|---|---|
| Commits at `v0.37` | 49 | `git rev-list --count v0.37` |
| Rules | 59 clauses across 15 chapters | First line of `check --strict` |
| Automated checks | 44 | Final result of `check --strict` |
| Reverse test cases | 17 | `10_rac/test_qiangzhi.py` |
| Defect records | 3 sanitized examples; no real personal entries | `30_taizhang/chacuo_zhang.txt` |
| Repository tags | 18 | `git tag` |
| Changelog | [CHANGELOG.md](CHANGELOG.md) | — |

`A10` requires an authorization record that matches the current contract change. Without a qualifying record, it returns `DENY` and the run fails. The released package includes the records used for its verification; replacing them with an empty template intentionally changes the result to a failure. Some checks create local runtime state on the first run. If a fresh clone reports missing check state, run `check --strict` again and use the final exit code as the result.

## 中文

- **是什么**：包含规则、自动检查和本地控制台的完整版本。
- **给谁用**：需要审查 AI 操作过程与结果的个人或小团队。
- **解决什么**：让操作有明确规则可依、有结果可查，并能在发现违规时返回失败。

使用上方命令即可开始。59 条规则是 15 章中的条款总数，44 项检查是自动验证项目的数量；一条规则可以由多项检查覆盖，一项检查也可以涉及多条规则。每次运行的结论都对应控制台中的证据记录。

## Architecture

```mermaid
flowchart TB
  S[10_rac/zhunze<br/>15 chapters · 59 clauses] --> E[engine check]
  S --> R[render.py]
  R --> V[20_view text views]
  V --> W[20_view/web console]
  E --> K[kernel/bumao_core]
  K --> C{ALL PASS / FAIL}
  W --> C
```

## What gets checked

![check --strict](20_view/screens/check-terminal.png)
*Real gate-by-gate output on a fresh clone; the last line is the verdict and the exit code.*

| Group | Gates | What it proves |
|---|---|---|
| Rule source | A1–A9, A11, A12 | 15 chapters / 59 clauses load, IDs are unique, blocks are contiguous, references resolve, no empty clauses |
| Authorization trail | A10, A13 | approval ledger and quoted authorization; without a ledger → explicit **DENY** (FAIL), not a waiver |
| Views and render | B1, B2, B5, B8a, B8b, B8c | views match their sources, repeated renders are identical, chapter files match, version is injected from metadata |
| Structure and layout | B3, B4, B14 | flat root files ≤ 1, sub-directory naming, layers match `meta.layers` |
| Sanitization | B6, B6b, B7, B23, B25 | no machine paths, keys, private words or real ledger entries |
| Coverage, locks, ledgers | B9, B10, B11, B12 | every clause is registered, no stale lock, governance and defect ledgers are complete |
| Governance | B15–B22, B24, B26, B29 | approval before core edits, trace, source, single version source, no unverified pass claims |
| Portability and UI | B27, B28 | the tree is portable; the console uses existing tokens |

Total: 13 source gates + 31 view/governance gates = **44 checks**.

Each run ends with a clear result, and the console links that result to its evidence record.

## Layout

```
00_meta/      meta.json, gates_decl.json
10_rac/       engine entry, rule sources (zhunze/), renderers
20_view/      generated views + web console + screens/ (README images)
30_taizhang/  ledgers and baselines
40_renwu/     task records
90_lishi/     history
kernel/       bundled bumao_core
```

`30_taizhang/core_baseline.json` is keyed by repository-relative paths, so a fresh clone can verify without a local work tree.

## Docs / License

- Changelog: [`CHANGELOG.md`](CHANGELOG.md)
- Contributing: [`CONTRIBUTING.md`](CONTRIBUTING.md) · DCO: [`DCO`](DCO)
- Security: [`SECURITY.md`](SECURITY.md)
- License: Apache-2.0, see [`LICENSE`](LICENSE)
- Trademark boundary: [`TRADEMARK.md`](TRADEMARK.md)

Copyright 2026 Bumao

---

# Bumao XTGL · Community（中文）

![license](https://img.shields.io/badge/license-Apache--2.0-blue)
![python](https://img.shields.io/badge/python-3.12%2B-blue)
![rules](https://img.shields.io/badge/rules-59-brightgreen)
![checks](https://img.shields.io/badge/checks-44-brightgreen)
![local](https://img.shields.io/badge/local--first-no%20cloud-informational)

> **版本** — 应用内版本为 `0.37`，对应的发布版本标签为 `v0.37`。

59 条规则、44 项自动检查和本地网页控制台，让 AI 代理按照可逐条阅读的规则运行，并在每次运行后给出明确的通过或失败结论。

**是什么** — 完整版本：规则、自动检查与本地控制台。
**给谁用** — 需要审查 AI 操作过程与结果的个人或小团队。
**解决什么** — 让 AI 操作有明确规则可依，并通过检查确认运行是否符合要求。

![控制台总览](20_view/screens/console-overview.png)
*单独克隆本仓库时的控制台：显示元信息与检查入口。状态面板需要读取同一目录下的其他版本；没有其他版本时，相应区域显示「数据不可用」。*

## 当前版本 v0.37 — 本版带来什么

- **15 章共 59 条规则、44 项自动检查，以及本地网页控制台。**
- 完整版本包含可逐条阅读的规则、自动验证功能和结果查看控制台。
- 应用内版本 `0.37` 对应发布版本标签 `v0.37`。
- 在本地运行，不依赖云服务，不包含内部专用信息。
- 发布验证记录为 44 项检查全部通过；可使用下方命令自行复现。

## 快速开始（30 秒）

```bash
git clone -b v0.37 https://github.com/Bumao-Ai/bumao-xtgl-community.git
cd bumao-xtgl-community/10_rac
python BumaoXTGL_Community_v01.py whoami
python BumaoXTGL_Community_v01.py check --strict   # 退出码即结论
```

控制台：

```bash
cd ../20_view/web
python serve.py            # 打印真实的本地地址
```

从发布页面下载 `v0.37`，并使用 `SHA256SUMS` 校验压缩包。

> 计数口径：**59 条规则 / 44 项检查**是两个维度。规则是写下来的条款（15 章）；检查用于验证这些条款及其执行结果。一条规则可能被多项检查覆盖，一项检查也可能横跨多条规则。

## 核验信息

| 项目 | 内容 | 验证方式 |
|---|---|---|
| `v0.37` 的提交数 | 49 | `git rev-list --count v0.37` |
| 规则 | 15 章共 59 条 | `check --strict` 的首行输出 |
| 自动检查 | 44 项 | `check --strict` 的最终结果 |
| 反向测试用例 | 17 个 | `10_rac/test_qiangzhi.py` |
| 缺陷记录 | 3 条已去除敏感信息的示例，不含真实个人记录 | `30_taizhang/chacuo_zhang.txt` |
| 仓库版本标签 | 18 个 | `git tag` |
| 变更记录 | [CHANGELOG.md](CHANGELOG.md) | — |

`A10` 需要与当前接口变更相符的授权记录。没有符合条件的记录时，它会明确拒绝，本次运行失败。发布包包含该版本验证所需的记录；如果将其替换为空白模板，检查会按预期失败。部分检查会在首次运行时生成本地状态。如果全新克隆提示缺少检查状态，请再运行一次 `check --strict`，以最终退出码为准。

## 架构

架构与上方图示一致：规则文件由检查引擎读取，`render.py` 生成文本视图和网页控制台，检查引擎调用 `kernel/bumao_core`，最后给出通过或失败的结果。

## 检查什么

![check --strict](20_view/screens/check-terminal.png)
*全新克隆上的真实逐项检查输出；最后一行是结论与退出码。*

| 类别 | 检查项 | 检查内容 |
|---|---|---|
| 规则文件 | A1–A9、A11、A12 | 15 章 / 59 条可加载、标识唯一、块连续、引用可解析、无空条款 |
| 授权记录 | A10、A13 | 检查授权记录及其引用；没有记录时明确拒绝并判定失败，不会自动豁免 |
| 视图与渲染 | B1、B2、B5、B8a、B8b、B8c | 视图与源文件一致、重复渲染结果不变、章节文件一致、版本由元数据自动写入 |
| 结构与布局 | B3、B4、B14 | 根目录散放文件不超过 1 个、子目录命名、分层与 `meta.layers` 一致 |
| 敏感信息检查 | B6、B6b、B7、B23、B25 | 无机器路径、密钥、内部专用词或真实记录 |
| 覆盖、锁、记录表 | B9、B10、B11、B12 | 每条条款均已登记、无陈旧锁、治理与缺陷记录表完整 |
| 治理 | B15–B22、B24、B26、B29 | 核心改动前需要授权，保留操作记录与来源，版本号只有一处来源，不接受未经验证的通过结论 |
| 可移植与界面 | B27、B28 | 目录结构可移植；控制台沿用既有界面样式 |

合计：13 项规则文件检查 + 31 项视图与治理检查 = **44 项检查**。

每次运行都会生成明确结论，并可在控制台查看对应的证据记录。

## 目录

```text
00_meta/      meta.json、gates_decl.json
10_rac/       引擎入口、规则源（zhunze/）、渲染器
20_view/      生成的视图 + 网页控制台 + screens/（README 用图）
30_taizhang/  记录表与基线
40_renwu/     任务记录
90_lishi/     历史
kernel/       随版本提供的 bumao_core
```

`30_taizhang/core_baseline.json` 以仓库相对路径为键，所以全新克隆无需额外的工作目录即可校验。

## 文档与许可

- 变更记录：[`CHANGELOG.md`](CHANGELOG.md)
- 参与贡献：[`CONTRIBUTING.md`](CONTRIBUTING.md) · DCO：[`DCO`](DCO)
- 安全策略：[`SECURITY.md`](SECURITY.md)
- 许可：Apache-2.0，见 [`LICENSE`](LICENSE)
- 商标边界：[`TRADEMARK.md`](TRADEMARK.md)

Copyright 2026 Bumao
