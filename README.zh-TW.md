CROSS-AI MCP MEMORY

# Baize Memory

[English](README.md) · [简体中文](README.zh-CN.md) · **繁體中文** · [日本語](README.ja.md) · [한국어](README.ko.md)

> Your memory, becoming a second you.

**Daily Memory · Portrait · Skills · Knowledge Graph**

Claude, ChatGPT, Cursor, Codex, WorkBuddy & more

白澤記憶是跨 AI 的中立長期記憶層。透過 MCP 接入一次，在一個 AI 工具裡沉澱的記憶，其他工具也能用——換工具不用重新解釋你的偏好、專案和決定。

## 功能

- **Daily Memory（每日記憶）** — 日常工作的沉澱摘要
- **Portrait（記憶畫像）** — 可審查的你是誰、如何工作
- **Skills** — Agent 可召回的可重用經驗
- **Knowledge Graph（知識圖譜）** — Agent 可沿關係檢索的關聯知識
- **記憶衝突裁決** — 矛盾交給你決定，不靜默覆蓋
- **匯出與遺忘** — 匯出沉澱記憶、糾正或刪除

## 透過 MCP 接入

在 [baizememory.com](https://baizememory.com) 註冊後，在記憶接入控制台為每個用戶端建一把 MCP 金鑰。接入地址：`https://baizememory.com/mcp`（Streamable HTTP，Bearer 金鑰）。把下面 `BAIZE_KEY` 換成你自己的金鑰，切勿把真實金鑰提交到倉庫。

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

## 隱私

你的記憶資料永不用於模型訓練。見[隱私政策](https://baizememory.com/privacy)與[服務條款](https://baizememory.com/terms)。

## 定價

Free $0 · Plus $12/月 · Pro $24/月（早鳥價）。詳情：[baizememory.com/plans](https://baizememory.com/plans)。

## 支援

contact@baizememory.com · 指南：[baizememory.com](https://baizememory.com)

baizememory.com · Your memory data is never used for model training.
