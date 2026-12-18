CROSS-AI MCP MEMORY

# Baize Memory

[English](README.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [日本語](README.ja.md) · **한국어**

> Your memory, becoming a second you.

**Daily Memory · Portrait · Skills · Knowledge Graph**

Claude, ChatGPT, Cursor, Codex, WorkBuddy & more

Baize Memory(백택 기억)는 AI 간 중립적인 장기 메모리 레이어입니다. MCP로 한 번 연결하면 한 AI 도구에서 정착된 기억을 다른 도구에서도 사용할 수 있어, 도구를 바꿀 때마다 선호도와 프로젝트를 다시 설명할 필요가 없습니다.

## 기능

- **Daily Memory(데일리 메모리)** — 일상 업무의 정착 요약
- **Portrait(메모리 포트레이트)** — 검토 가능한 당신과 업무 방식 프로필
- **Skills** — 에이전트가 불러올 수 있는 재사용 지식
- **Knowledge Graph(지식 그래프)** — 관계를 따라 탐색할 수 있는 연결된 지식
- **충돌 판정** — 모순은 조용히 덮어쓰지 않고 당신의 결정으로 넘깁니다
- **내보내기와 삭제** — 정착된 기억 내보내기, 수정, 삭제

## MCP로 연결

[baizememory.com](https://baizememory.com)에서 계정을 만든 뒤 Memory Access 콘솔에서 클라이언트마다 MCP 키를 만드세요. 엔드포인트: `https://baizememory.com/mcp` (Streamable HTTP, Bearer 키). 아래 `BAIZE_KEY`를 본인 키로 바꾸세요. 실제 키를 커밋하지 마세요.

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

## 개인정보

당신의 기억 데이터는 모델 학습에 절대 사용되지 않습니다. [개인정보 처리방침](https://baizememory.com/privacy)과 [이용약관](https://baizememory.com/terms)을 참고하세요.

## 요금

Free $0 · Plus $12/월 · Pro $24/월(얼리버드). 자세한 내용: [baizememory.com/plans](https://baizememory.com/plans).

## 지원

contact@baizememory.com · 가이드: [baizememory.com](https://baizememory.com)

baizememory.com · Your memory data is never used for model training.
