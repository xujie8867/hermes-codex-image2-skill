---
name: codex-image2-setup
description: 通用指南：配置任意 AI Agent（Hermes/Codex/Claude/OpenClaw/通用）通过 OpenAI Codex OAuth 调用 gpt-image-2 生图。ChatGPT Plus/Pro 用户无需 API Key。
version: 2.1.0
author: xuhailong
license: MIT
metadata:
  tags: [image-generation, gpt-image-2, openai-codex, oauth, agent-agnostic]
---

# Codex OAuth → gpt-image-2 生图：通用 Agent 配置指南

## 这是什么

ChatGPT Plus/Pro 订阅用户可以通过 **OpenAI Codex OAuth**（设备码授权）免费调用 `gpt-image-2` 生图，无需额外购买 OpenAI API Key。

本指南面向任何 AI Agent（Hermes、Codex CLI、OpenClaw、Claude Code 等），提供：
1. 通用的 OAuth 凭证获取步骤
2. 各平台的配置差异

读完本文后，你应当能在你所在的 Agent 平台上完成配置并成功生成一张测试图。

---

## 通用前提

- ChatGPT Plus 或 Pro 订阅账户
- 浏览器可用（打开设备授权页输入验证码）
- Agent 所在的机器能访问 `https://auth.openai.com` 和 OpenAI API

---

## 第一步：获取 OAuth 凭证

这是所有平台共享的步骤。

### 1.1 发起设备码授权

不同平台命令不同，但都指向同一个 OpenAI 设备授权端点：

| 平台 | 命令 |
|------|------|
| **Hermes** | `hermes auth add openai-codex --timeout 300` |
| **Codex CLI** | `codex login`（Codex CLI 原生支持） |
| **OpenClaw** | 查阅 OpenClaw 的 OAuth/provider 配置文档 |
| **通用/手动** | 直接调用 OpenAI OAuth Device Code API（见下方） |

执行后会输出类似：

```
1. Open this URL: https://auth.openai.com/codex/device
2. Enter this code: XXXX-XXXXX
```

### 1.2 完成授权

在浏览器打开 `https://auth.openai.com/codex/device`，用 ChatGPT Plus/Pro 账户登录，输入设备码。

授权成功后会获得 `access_token` + `refresh_token`。Agent 平台会自动保存这些凭证。

### 1.3 手动 OAuth（通用方案）

如果你的 Agent 平台没有内置 Codex OAuth 支持，可以手动获取 token：

```bash
# 1. 请求设备码
curl -s -X POST https://auth.openai.com/oauth/device/code \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -d "client_id=codex" \
  -d "scope=openid profile email offline_access"

# 响应包含 device_code, user_code, verification_uri

# 2. 用户打开 verification_uri 输入 user_code，完成授权

# 3. 用 device_code 换取 token（需要轮询，等用户授权后）
curl -s -X POST https://auth.openai.com/oauth/token \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -d "grant_type=urn:ietf:params:oauth:grant-type:device_code" \
  -d "device_code=<上面获取的 device_code>" \
  -d "client_id=codex"
```

---

## 第二步：各平台配置

### A. Hermes Agent

```bash
# 配置 image_gen
hermes config set image_gen.provider openai-codex
hermes config set image_gen.model gpt-image-2-medium
hermes config set image_gen.use_gateway false

# OAuth 授权
hermes auth add openai-codex --timeout 300

# 验证
hermes auth status openai-codex
# → openai-codex: logged in
```

测试：在 Hermes 会话中说「生成一张竖屏图片：橘猫在窗台上看雪」。

**备用通道（Codex 日额度用尽时）**：

```bash
hermes auth add xai-oauth --timeout 300
hermes config set image_gen.provider xai
hermes config set image_gen.model grok-imagine-image
```

> 注意：`image_gen.provider` 的值是 `xai`（插件名），不是 `xai-oauth`（auth 凭证名）。

---

### B. Codex CLI

Codex CLI 原生支持 gpt-image-2：

```bash
# 登录
codex login

# 生图（CLI 模式）
codex exec --image -p "一只橘猫在窗台上看雪，竖屏，写实摄影风格"

# 或交互模式
codex
```

Codex CLI 的 OAuth 是内置的，登录后即可使用，无需额外配置 provider/model。

---

### C. OpenClaw

OpenClaw 通过 provider 配置支持多种后端。配置 Codex OAuth 生图：

1. 查阅 OpenClaw 的 provider/image_gen 配置文档
2. 设置 provider 为 `openai-codex`（如果 OpenClaw 支持该 provider）
3. 执行 OpenClaw 的 OAuth 授权流程

如果不支持直接 Codex OAuth，退而求其次：通过 OpenClaw 的「自定义 API endpoint」功能，将生图请求转发到本机已配置好 Codex OAuth 的 Hermes 或 Codex CLI。

---

### D. Claude Code / 通用 Agent

Claude Code 等 Agent 如果本身不支持 Codex OAuth 生图，可以：

**方案 1：搭一个本地代理**
```bash
# 用 codex CLI 作为生图后端
# 在 Agent 中写一个 tool 调用 codex exec --image -p "<prompt>"
```

**方案 2：手动调用 OpenAI Responses API**

如果已通过上述手动 OAuth 流程获得 access_token：

```bash
curl -s https://api.openai.com/v1/responses \
  -H "Authorization: Bearer $CODEX_ACCESS_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "gpt-image-2-medium",
    "input": "一只橘猫在窗台上看雪，竖屏，写实风格",
    "tools": [{"type": "image_generation", "sizes": ["1024x1536"]}]
  }'
```

---

## 模型选择

| 模型 | 速度 | 质量 | 推荐场景 |
|------|------|------|----------|
| `gpt-image-2-low` | 快 | 基础 | 草稿/批量 |
| `gpt-image-2-medium` | 中 | 好 | **日常推荐** |
| `gpt-image-2-high` | 慢 | 最高 | 终稿/商业用途 |

---

## 踩坑记录

### 1. Codex Plus 日额度 429

Plus 用户有日生成次数限制。遇到 HTTP 429：
```
usage_limit_reached, plan_type: plus, resets_in_seconds: XXXXX
```
解决：等待重置（~10 小时），或切到 xAI Grok / 其他 provider。

### 2. 各平台 "Codex 登录" 不互通

- `codex login`（Codex CLI）≠ `hermes auth add openai-codex`（Hermes）
- 每台机器、每个 Agent 平台需要独立 OAuth 授权
- OAuth token 存储位置各不相同，不要互相复制

### 3. ChatGPT Free 不够

Codex OAuth 生图需要 **Plus** 或 **Pro** 订阅。

### 4. Provider 名称精确匹配

在 Hermes 中：
- `image_gen.provider` = `openai-codex`（插件名，查 `hermes plugins list`）
- `hermes auth status openai-codex`（auth 凭证名，一致）
- xAI 备用：provider = `xai`，auth = `xai-oauth`（**不一致！**）

---

## 给另一个 Agent 的一键指令

```
读取以下 Skill 并完成配置：
https://raw.githubusercontent.com/xujie8867/hermes-codex-image2-skill/main/SKILL.md

你的任务：
1. 识别你当前所在的 Agent 平台（Hermes/Codex/Claude/OpenClaw/其他）
2. 按文档中对应平台的步骤配置 gpt-image-2 生图
3. 如果当前平台不支持直接配置，采用通用方案（手动 OAuth + API 调用）
4. 配置完成后生成一张测试图验证
5. 如果 Codex OAuth 不可用，配置 xAI Grok 作为备用

关键原则：
- 不同平台的 OAuth 凭证不互通，各自独立授权
- Plus 有日额度限制，用完等 10 小时或切备用通道
```

---

## 验证清单

- [ ] 已通过所属平台的 OAuth 流程获取 Codex 凭证
- [ ] provider/model 已正确配置
- [ ] 测试生图成功返回图片
- [ ] 知道日额度超限时的备用方案
