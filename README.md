# skill search

[中文](#中文) · [English](#english) · [安装 / Install](#installation) · [MIT](LICENSE) · [v1.0.0](https://github.com/youngsongjia/skill-search/tree/v1.0.0)

## 中文

**想给 Codex 加一项能力，哪个技能值得装？** 说出你要完成的任务，skill search 会先查本机已有技能，再从官方仓库、技能市场和开发者社区寻找候选，追溯原始代码，比较实际效果与使用风险。

你可以按名称查找、按任务匹配、对比替代品、探索新发布的技能，或找出工作流程中缺少的能力。

### 试一试

安装后，在新的 Codex 会话中输入任一请求。

> $skill-search 只查本机，找出能合并多份 Excel 表格并保留公式的技能。

> $skill-search 哪个技能更适合制作中文科研演示？用同一份公开摘要做五页幻灯片，对比数据准确性和文字可编辑性。

### 如何判断是否值得安装

默认最多列出五项，附原始链接、推荐理由、依赖、费用、权限和测试证据。六项评分覆盖需求匹配、功能、实效与反馈、安全、维护、兼容与成本。缺证据的项目标为 `UNKNOWN`，只报告已覆盖部分。高风险候选直接淘汰。

| 阶段 | 评测内容 |
| --- | --- |
| L1 静态审查 | 检查前五项的指令、脚本、依赖与权限 |
| L2 隔离试运行 | 在隔离环境中加载通过审查的候选并执行最小任务 |
| L3 实战测试 | 用同一任务比较前三项的产物、耗时和成本 |
| L4 盲测 | 加入不用候选技能的对照组，匿名评分后揭晓身份 |

这是用中文编写的指令型技能。联网、隔离运行和独立评分由宿主提供。条件不足会注明未测或普通对照。正式安装候选须经授权。详见[执行与评分规则](SKILL.md)。

**验证范围**　v1.0.0 已验证 Codex 识别与启用，以及离线重复来源识别。跨平台搜索和四级评测尚未完成端到端验证。

## English

**Which skill is worth adding to Codex?** Describe a task. skill search checks what you already have, looks for candidates in official repositories, skill directories and developer communities, then traces them to their source to compare results and risks.

Search by name or task, compare alternatives, discover new releases, or identify gaps in a workflow.

### Try it

After installation, start a new Codex session and try either prompt.

> $skill-search Search locally only. Which installed skills can merge Excel workbooks while preserving formulas?

> $skill-search Compare skills for making research presentations in Chinese. Give each the same public abstract and ask for five slides. Check the numbers and whether the text remains editable.

### How it evaluates candidates

The shortlist includes up to five options with source links, reasons, dependencies, costs, permissions and test evidence. Scoring covers task fit, functionality, results and feedback, security, maintenance, and compatibility and cost. Missing evidence is marked `UNKNOWN`. Partial scores show the weight covered. High-risk candidates are excluded.

| Stage | What gets checked |
| --- | --- |
| L1 Static review | Inspect instructions, scripts, dependencies and permissions for the top five |
| L2 Isolated trial | Load each candidate that passes review and run a minimal task in isolation |
| L3 Task test | Compare outputs, time and cost for the top three on the same task |
| L4 Blind comparison | Include a baseline without candidate skills and score anonymized outputs before revealing identities |

The skill instructions are written in Chinese. The host provides web access, isolation and independent evaluation. Reports flag skipped tests and comparisons that could not be blinded. Installing a candidate requires authorization. See the [evaluation rules](SKILL.md).

**Validation status** · Codex discovery, enabled status and offline source deduplication were verified for v1.0.0. Cross-platform search and the four-stage evaluation have yet to be verified end to end.

## Installation

需要 Git。若目标目录已存在，请先检查已有版本。

Requires Git. If the destination already exists, check the installed version first.

```sh
git clone --branch v1.0.0 https://github.com/youngsongjia/skill-search.git ~/.agents/skills/skill-search
```

[MIT](LICENSE) 仅适用于本仓库内容。候选技能各自适用其许可。

The [MIT license](LICENSE) covers this repository. Each candidate has its own license.
