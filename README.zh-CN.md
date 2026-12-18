CROSS-AI MCP MEMORY

# Baize Memory

[English](README.md) · **简体中文** · [繁體中文](README.zh-TW.md) · [日本語](README.ja.md) · [한국어](README.ko.md)

> Your memory, becoming a second you.

**Daily Memory · Portrait · Skills · Knowledge Graph**

Claude, ChatGPT, Cursor, Codex, WorkBuddy & more

白泽记忆是跨 AI 的中立长期记忆层。通过 MCP 接入一次，在一个 AI 工具里沉淀的记忆，其他工具也能用——换工具不用重新解释你的偏好、项目和决定。

## 功能

- **Daily Memory（每日记忆）** — 日常工作的沉淀摘要
- **Portrait（记忆画像）** — 可审查的你是谁、如何工作
- **Skills** — Agent 可召回的可复用经验
- **Knowledge Graph（知识图谱）** — Agent 可沿关系检索的关联知识
- **记忆冲突裁决** — 矛盾交给你决定，不静默覆盖
- **导出与遗忘** — 导出沉淀记忆、纠正或删除

## 通过 MCP 接入

在 [baizememory.com](https://baizememory.com) 注册后，在记忆接入控制台为每个客户端建一把 MCP 密钥。接入地址：`https://baizememory.com/mcp`（Streamable HTTP，Bearer 密钥）。把下面 `BAIZE_KEY` 换成你自己的密钥，切勿把真实密钥提交到仓库。

### Claude Code

```bash
claude mcp add --transport http baize https://baizememory.com/mcp \
  --header "Authorization: Bearer BAIZE_KEY"
```

### Cursor (`~/.cursor/mcp.json`)

```json
{
  "mcpServers": {
    "baize": {
      "url": "https://baizememory.com/mcp",
      "headers": { "Authorization": "Bearer BAIZE_KEY" }
    }
  }
}
```

### Codex (`~/.codex/config.toml`)

```toml
[mcp_servers.baize]
url = "https://baizememory.com/mcp"
bearer_token_env_var = "BAIZE_KEY"
```

```bash
export BAIZE_KEY="your-key-here"
```

### Gemini CLI (`~/.gemini/settings.json`)

```json
{
  "mcpServers": {
    "baize": {
      "httpUrl": "https://baizememory.com/mcp",
      "headers": { "Authorization": "Bearer BAIZE_KEY" }
    }
  }
}
```

### VS Code

```json
{
  "servers": {
    "baize": {
      "type": "http",
      "url": "https://baizememory.com/mcp",
      "headers": { "Authorization": "Bearer BAIZE_KEY" }
    }
  }
}
```

## 隐私

你的记忆数据永不用于模型训练。见[隐私政策](https://baizememory.com/privacy)与[服务条款](https://baizememory.com/terms)。

## 定价

Free $0 · Plus $12/月 · Pro $24/月（早鸟价）。详情：[baizememory.com/plans](https://baizememory.com/plans)。

## 支持

contact@baizememory.com · 指南：[baizememory.com](https://baizememory.com)

baizememory.com · Your memory data is never used for model training.
