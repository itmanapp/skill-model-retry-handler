# skill-model-retry-handler

Model provider retry handler skill — 自動處理 `model provider failed`、`Empty response from model` 等提供商層級暫時性錯誤，採 6 分鐘／66 分鐘重試策略，保留完整對話上下文。適用於 Claude Code、opencode 等支援 Agent Skills 的環境。

## 重試策略

```
失敗 → 等 6 分鐘 → 重試 ─┐
      ↑                 │（最多 6 次）
      ←←←←←←←←←←←←←←←←←┘
6 次皆失敗 → 等 66 分鐘 → 計數器重置 → 回到短重試循環
持續循環，直到成功或用戶手動介入
```

| 參數 | 預設值 | 說明 |
|---|---|---|
| `SHORT_RETRY_DELAY` | 360 秒（6 分鐘） | 短重試間隔 |
| `LONG_RETRY_DELAY` | 3960 秒（66 分鐘） | 長等待間隔 |
| `MAX_SHORT_RETRIES` | 6 | 進入長等待前的短重試次數 |

三個參數皆可由用戶透過設定調整。

## 觸發條件

- 模型回應出現 `model provider failed`
- 模型回應出現 `Empty response from model`
- 類似的提供商層級錯誤（非提示詞／內容錯誤）

**不處理**：rate limit（需指數退避）、context length exceeded、內容政策違規。

## 安裝

### opencode

```bash
mkdir -p ~/.config/opencode/skills/model-retry-handler
curl -o ~/.config/opencode/skills/model-retry-handler/SKILL.md \
  https://raw.githubusercontent.com/itmanapp/skill-model-retry-handler/master/model-retry-handler.md
```

安裝後重啟 opencode 生效。

### Claude Code

```bash
mkdir -p ~/.claude/skills/model-retry-handler
curl -o ~/.claude/skills/model-retry-handler/SKILL.md \
  https://raw.githubusercontent.com/itmanapp/skill-model-retry-handler/master/model-retry-handler.md
```

## 注意事項

- 重試時保持相同的 conversation context
- 冪等操作才適合自動重試；有副作用的操作需先確認
- 等待採非阻塞方式（背景計時 / cronjob / `asyncio.sleep`），不要卡死主執行緒

## 授權

MIT
