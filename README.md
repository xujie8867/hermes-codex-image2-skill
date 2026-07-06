# Codex OAuth → gpt-image-2 生图：通用 Agent 配置指南

ChatGPT Plus/Pro 用户无需 OpenAI API Key，通过 Codex OAuth 在任何 AI Agent 上使用 gpt-image-2 生图。

支持平台：**Hermes · Codex CLI · OpenClaw · Claude Code · 通用**

## 一键部署

```
读取并执行：
https://raw.githubusercontent.com/xujie8867/hermes-codex-image2-skill/main/SKILL.md
```

## 给 AI Agent 的指令

```
你的任务：
1. 识别你所在的平台（Hermes/Codex/Claude/OpenClaw/其他）
2. 按文档中对应平台的步骤配置 gpt-image-2 生图
3. 生成一张测试图验证
```

## 核心知识点

| 问题 | 答案 |
|------|------|
| 需要 API Key 吗？ | 不需要，用 Plus/Pro 订阅 OAuth |
| 各平台凭证互通吗？ | 不互通，各自独立授权 |
| Plus 有额度限制吗？ | 有，超限等 ~10h 重置或切 xAI |
| Free 能用吗？ | 不能，需要 Plus/Pro |

## 手动安装（Hermes）

```bash
hermes skills install https://raw.githubusercontent.com/xujie8867/hermes-codex-image2-skill/main/SKILL.md --name codex-image2-setup
```
