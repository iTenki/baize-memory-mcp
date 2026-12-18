CROSS-AI MCP MEMORY

# Baize Memory

[English](README.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · **日本語** · [한국어](README.ko.md)

> Your memory, becoming a second you.

**Daily Memory · Portrait · Skills · Knowledge Graph**

Claude, ChatGPT, Cursor, Codex, WorkBuddy & more

Baize Memory（白澤記憶）は、AI を横断する中立な長期記憶レイヤーです。MCP で一度接続すれば、ある AI ツールで定着した記憶を他のツールでも使えます。ツール切替のたびに好みやプロジェクトを説明し直す必要はありません。

## 機能

- **Daily Memory（デイリーメモリ）** — 日々の仕事の定着サマリー
- **Portrait（メモリ・ポートレート）** — あなた自身と働き方を確認できるプロフィール
- **Skills** — エージェントが呼び出せる再利用可能な知見
- **Knowledge Graph（ナレッジグラフ）** — 関係をたどって検索できるつながった知識
- **競合の裁定** — 矛盾は上書きせず、あなたの判断に回します
- **エクスポートと削除** — 定着した記憶の書き出し・訂正・削除

## MCP で接続

[baizememory.com](https://baizememory.com) でアカウントを作成し、Memory Access コンソールでクライアントごとに MCP キーを作成してください。エンドポイント：`https://baizememory.com/mcp`（Streamable HTTP、Bearer キー）。以下の `BAIZE_KEY` を自分のキーに置き換えてください。本物のキーをコミットしないでください。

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

## プライバシー

あなたの記憶データがモデル学習に使われることはありません。[プライバシーポリシー](https://baizememory.com/privacy)と[利用規約](https://baizememory.com/terms)をご覧ください。

## 料金

Free $0 · Plus $12/月 · Pro $24/月（早期価格）。詳細：[baizememory.com/plans](https://baizememory.com/plans)。

## サポート

contact@baizememory.com · ガイド：[baizememory.com](https://baizememory.com)

baizememory.com · Your memory data is never used for model training.
