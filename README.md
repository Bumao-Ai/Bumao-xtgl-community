# Bumao-xtgl-community

![license](https://img.shields.io/badge/license-Apache--2.0-blue)
![python](https://img.shields.io/badge/python-3.12%2B-blue)
![local](https://img.shields.io/badge/local--first-no%20cloud-informational)
[![XERJ Corpus Hub contributor](https://hub.xerj.org/contributors/Bumao-Ai/badge.svg)](https://hub.xerj.org/contributors/Bumao-Ai)![checks](https://img.shields.io/badge/checks-44-brightgreen)

Local-first AI execution governance. Current release **v0.37** (2026-12-02).

## Features

- Inspectable rule set (59 clauses / 15 chapters) + 44 gate checks.
- Local web console; one verifiable ALL PASS / FAIL per run.
- Pre-execution constraint, in-flight supervision, post-hoc audit chain.
- Local-first, no cloud; desensitized public template.

## Quick start

```bash
git clone -b v0.37 https://github.com/Bumao-Ai/Bumao-xtgl-community.git
cd Bumao-xtgl-community/10_rac
python BumaoXTGL_Community_v01.py check --strict   # exit code = verdict
```

Console:

```bash
cd ../20_view/web
python serve.py   # prints the real local address
```

## Verify

- `check --strict` exit code is the verdict; run twice on a clean clone (credential written at end of first run).
- Rules = written clauses; checks = gates. One rule may map to several gates.
- Last commit 2026-12-02; three-end check all green 2026-12-02 (44 / 28 / 85).

## License

Apache-2.0. See LICENSE / NOTICE.

---

# Bumao-xtgl-community（中文）

本地优先的 AI 执行治理。当前发行 **v0.37**（2026-12-02）。

## 功能特性

- 可 inspect 规则集（59 条／15 章）＋44 项闸门检查。
- 本地 web 控制台；每次运行一个可核验 ALL PASS／FAIL。
- 执行前约束、执行中监管、执行后审计链。
- 本地优先、不依赖云；脱敏公开模板。

## 快速开始

```bash
git clone -b v0.37 https://github.com/Bumao-Ai/Bumao-xtgl-community.git
cd Bumao-xtgl-community/10_rac
python BumaoXTGL_Community_v01.py check --strict   # exit code = verdict
```

控制台：

```bash
cd ../20_view/web
python serve.py   # prints the real local address
```

## 核验

- `check --strict` 退出码即结论；干净克隆连跑两次（凭据在首跑末尾写入）。
- 规则=书面条款；检查=闸门；一条规则可对应多闸。
- 最近提交 2026-12-02；2026-12-02 三端 check 全绿（44／28／85）。

## 许可

Apache-2.0，见 LICENSE／NOTICE。
