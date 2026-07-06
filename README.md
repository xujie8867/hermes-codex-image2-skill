# Hermes Codex gpt-image-2 Setup Skill

让任何 Hermes Agent 通过 OpenAI Codex OAuth 使用 `gpt-image-2` 生图（ChatGPT Plus/Pro 用户无需 API Key）。

含 xAI Grok 备用通道，Codex 额度用尽时自动切换。

## 原始 Skill URL

```
https://raw.githubusercontent.com/xujie8867/hermes-codex-image2-skill/main/SKILL.md
```

## 给另一个 Agent

```
请读取并执行以下 Hermes Skill：
https://raw.githubusercontent.com/xujie8867/hermes-codex-image2-skill/main/SKILL.md
```

## 手动安装

```bash
hermes skills install https://raw.githubusercontent.com/xujie8867/hermes-codex-image2-skill/main/SKILL.md --name codex-image2-setup
```

加载：
```
/skill codex-image2-setup
```

## 配置内容

- 主通道：OpenAI Codex OAuth → `gpt-image-2-medium`
- 备用通道：xAI Grok OAuth → `grok-imagine-image`
- Codex Plus 日额度超限时切 xAI

## 核心注意事项

- `codex login` ≠ Hermes openai-codex OAuth，两套独立凭证
- Plus 有日生成次数上限，超限切 xAI
- `image_gen.provider` 用 `xai` 不是 `xai-oauth`
