# loopsearch — 循环式选品调研 Skill

一个 [Claude Code](https://claude.com/claude-code) / Claude 的 **Agent Skill**:用 Claude 原生的 `web_search`,对一个跨境选品做**循环式（loop-engineering）痛点调研**。

和"一次性提示模型搜一下"不同 —— 这是一个**循环**:每搜一轮，它会看结果、判断这个方向还有没有油水、自己决定下一个关键词搜什么，直到几乎搜不出新痛点为止（**收敛即停**），并带硬刹车（预算上限 + 无进展检测）防止烧 token。

> ✅ 只依赖 Claude 原生 web search，**不需要任何 API key**。

## 它能做什么

给一个产品名（如 `wood car air freshener`），产出一份给卖家看的极简报告：

- 真实买家在抱怨什么（带英文原话 + 来源 URL）
- 哪些问题还没被解决
- 核心机会与风险

报告写到当前工作目录的 `reports/<slug>.md`。

## 安装

### 方式一：作为用户级 skill（推荐）

把这个 skill 放到你的 Claude Code skills 目录:

```bash
git clone https://github.com/<your-name>/loopsearch-skill.git ~/.claude/skills/loopsearch
```

或者如果你已经 clone 到别处:

```bash
mkdir -p ~/.claude/skills
ln -s "$(pwd)/loopsearch-skill" ~/.claude/skills/loopsearch
```

> Claude Code 会自动扫描 `~/.claude/skills/*/SKILL.md`。装好后重启 Claude Code（或开新会话）即可。

### 方式二：作为项目级 skill

放进某个项目的 `.claude/skills/loopsearch/`，则只在该项目里可用:

```bash
git clone https://github.com/<your-name>/loopsearch-skill.git .claude/skills/loopsearch
```

## 使用

在 Claude Code 里直接说:

```
/loopsearch wood car air freshener
```

或者自然语言触发:

- `循环调研 木质车载香薰`
- `loop research <product>`
- 直接粘一个 Amazon 产品标题

可选参数:

```
/loopsearch wood car air freshener max=8      # 把搜索预算上限调到 8 轮
```

## Codex / 其他 agent 能用吗？

这个 skill 的**自动加载机制是 Claude 专有的** —— Claude Code 会扫描 `~/.claude/skills/*/SKILL.md` 并在合适时机自动调用。Codex 等其他 agent 没有这个约定，所以 clone 过去**不会自动生效**。

不过 `SKILL.md` 的正文本质上就是一段模型无关的工作流说明，可以这样在 Codex 里用：

- **手动喂**：把 `SKILL.md` 正文整段贴进 Codex，说"按这个流程帮我调研 \<产品\>"。
- **当项目规则**：把内容放进 Codex 读的 `AGENTS.md`，让它在该项目里默认遵循。

> ⚠️ 唯一的硬依赖是**联网搜索**。Codex 默认环境没有 web search，需要你那边自带联网/搜索能力（比如带 web 的 MCP server 或已开启的 web 功能）才能跑核心循环。本 skill 的设计初衷就是"用 Claude 原生 web search、零配置"，在 Claude 上体验最顺。

## 前置条件

- 一个能用 **web search** 的 Claude 环境（Claude Code，或开启了 web search 的 Claude）。
  如果 web search 不可用，skill 会直接提示你先启用。

## 工作原理（一句话版）

```
看刚搜到的结果 → 判断方向还有没有油水 → 从结果里捡新词决定下一个关键词
→ 搜 → 再判断 → … → 连续 2 轮搜不出新痛点 → 收敛，出报告
```

完整的循环逻辑、停止条件、状态表设计都在 [`SKILL.md`](./SKILL.md) 里。

## 运行时数据

循环的"记忆"写在 `~/.claude/data/loopsearch/<slug>/state.md`（不在本 repo 内，不会被提交）。

## License

MIT
