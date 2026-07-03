# microNeo-plugins

microNeo 的 **Claude Code 插件目录**（custom marketplace）。本仓库只含一个 [`marketplace.json`](./.claude-plugin/marketplace.json)，列出的插件本体经 **npm** 交付、源码在 [microNeo](https://github.com/sollawen/microNeo) 仓库。

## 安装

```bash
claude plugin marketplace add sollawen/microNeo-plugins
claude plugin install aibp-claude@microNeo-plugins
```

之后任何 `claude` 启动自动加载，无需 `--plugin-dir`。详见 [aibp-claude README](https://github.com/sollawen/microNeo/tree/main/internal/aibp/aibp-agents/claude#安装)。

## 收录插件

| 插件 | npm 包 | 说明 |
|---|---|---|
| `aibp-claude` | [`aibp-claude`](https://www.npmjs.com/package/aibp-claude) | AIBP 接收端，让 Claude Code 接收 microNeo 的选区/消息并立即触发响应 |

## 关于本仓库

- `source` 不 pin 版本 → 自动跟 npm 最新版，发新版**无需改本仓库**。
- 仓库与 microNeo 源码解耦；这里只是 Claude 的安装入口（目录）。
- 设计背景：microNeo 仓库内 `internal/aibp/aibp-agents/claude/分发安装方式分析.md`。
