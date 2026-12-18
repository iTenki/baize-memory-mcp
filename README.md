CROSS-AI MCP MEMORY

# Baize Memory

**English** · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [日本語](README.ja.md) · [한국어](README.ko.md)

> Your memory, becoming a second you.

**Daily Memory · Portrait · Skills · Knowledge Graph**

Claude, ChatGPT, Cursor, Codex, WorkBuddy & more

Baize Memory is a cross-AI, neutral long-term memory layer. Connect once via MCP, and the memory you settle in one AI tool is available in the others — no re-explaining your preferences, projects, and decisions every time you switch.

## What it does

- **Daily Memory** — settled summaries of your day-to-day work
- **Portrait** — a reviewable profile of who you are and how you work
- **Skills** — reusable know-how your agents can recall
- **Knowledge Graph** — connected knowledge your agents can traverse
- **Conflict adjudication** — contradictions are surfaced for your decision, not silently overwritten
- **Export & forget** — export your settled memory, correct it, or delete it

## Connect via MCP

Create an account at [baizememory.com](https://baizememory.com), then create one MCP key per client in the Memory Access console. Endpoint: `https://baizememory.com/mcp` (Streamable HTTP, Bearer key). Replace `BAIZE_KEY` below with your own key — never commit a real key.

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

## Privacy

Your memory data is never used for model training. See the [Privacy Policy](https://baizememory.com/privacy) and [Terms](https://baizememory.com/terms).

## Pricing

Free $0 · Plus $12/month · Pro $24/month (early-bird). Details: [baizememory.com/plans](https://baizememory.com/plans).

## Support

contact@baizememory.com · Guides: [baizememory.com](https://baizememory.com)
