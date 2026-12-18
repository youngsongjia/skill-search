# skill search

用于 Codex 的中文指令型技能，按名称、任务、替代需求、新品或工作流缺口发现并比较 Agent Skills。

## 安装

在已安装 Git 的终端执行，已有同名目录时先检查版本。

```sh
git clone --branch v1.0.0 https://github.com/youngsongjia/skill-search.git ~/.agents/skills/skill-search
```

在新会话中输入以下任一请求。

- `$skill-search 只查本机，找能整理表格的技能。`
- `$skill-search 比较适合制作中文科研演示的技能，用同一份公开摘要实测。`

默认对前五名做安全审查及隔离试运行，对前三名做实战和盲测。详见 [执行与评分规则](SKILL.md)。检索、沙盒和独立评分依赖宿主提供，环境受限时会标出未测项。无需配置本技能专属密钥。安装本技能不会自动安装候选。

MIT 许可仅覆盖本仓库内容。
