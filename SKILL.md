---
name: codex-image2-setup
description: 配置 Hermes Agent 通过 OpenAI Codex OAuth 使用 gpt-image-2 生图（含 xAI Grok 备用方案）。ChatGPT Plus/Pro 用户无需 OpenAI API Key 即可生图。
version: 2.0.0
author: xuhailong
license: MIT
metadata:
  hermes:
    tags: [hermes, image-generation, gpt-image-2, openai-codex, oauth, xai, fallback]
    related_skills: [hermes-agent]
---

# Hermes Agent Codex OAuth + gpt-image-2 生图配置

## 概述

本 Skill 指导如何在 Hermes Agent 上配置图片生成，主通道走 OpenAI Codex OAuth（gpt-image-2），备用通道走 xAI Grok（grok-imagine-image）。

ChatGPT Plus/Pro 用户无需 OpenAI API Key，通过订阅账户的 OAuth 授权即可生图。

## 何时使用

- "给另一台 Hermes 配置 image2 生图"
- "配置 gpt-image-2 生图工具"
- "用 ChatGPT Plus/Pro 免费生图"
- "Hermes image_gen 走 openai-codex"
- "No Codex credentials stored"

不适用：
- OpenAI API Key 付费方案（直接设 `OPENAI_API_KEY` 即可）
- Midjourney / Stable Diffusion / ComfyUI

## 前提条件

1. Hermes Agent 已安装
2. ChatGPT Plus 或 Pro 订阅账户
3. 浏览器可用（OAuth 设备码授权需要）
4. 飞书/终端通道能收发消息（用于接收验证码）

---

## 第一步：检查环境

```bash
hermes --version
hermes config path          # 确认配置文件位置
```

---

## 第二步：配置 image_gen

```bash
# 设定主通道为 openai-codex
hermes config set image_gen.provider openai-codex
hermes config set image_gen.model gpt-image-2-medium
hermes config set image_gen.use_gateway false

# 验证配置
grep -A5 'image_gen' $(hermes config path)
```

可选模型：
- `gpt-image-2-low` — 更快
- `gpt-image-2-medium` — **推荐**
- `gpt-image-2-high` — 更高质量

---

## 第三步：Codex OAuth 授权

```bash
# 查看当前 OAuth 状态
hermes auth status openai-codex

# 如果显示 logged out，执行授权（timeout 给足 300 秒等用户操作）
hermes auth add openai-codex --timeout 300
```

执行后会输出：
```
To continue, follow these steps:
  1. Open this URL in your browser:
     https://auth.openai.com/codex/device
  2. Enter this code:
     XXXX-XXXXX
```

在浏览器打开 `https://auth.openai.com/codex/device`，用 ChatGPT Plus/Pro 账户登录，输入设备码。

完成后验证：
```bash
hermes auth status openai-codex
# 应显示: openai-codex: logged in
```

---

## 第四步：测试生图

在 Hermes 会话中说：

```
生成一张竖屏2:3图片：一只橘猫坐在窗台上看雪，温暖室内灯光，写实摄影风格
```

或用 CLI：

```bash
hermes chat -q "生成一张竖屏portrait图片：极简白色桌面产品摄影，无线耳机放在大理石台面上，自然光"
```

成功标志：返回图片文件路径或 URL。

---

## 第五步（可选）：配置 xAI Grok 备用通道

当 Codex Plus 日额度用完（HTTP 429 `usage_limit_reached`）时，切换到 xAI Grok：

### 5.1 xAI OAuth 授权

```bash
hermes auth status xai-oauth

# 未登录则授权
hermes auth add xai-oauth --timeout 300
```

### 5.2 切换到 xAI

```bash
hermes config set image_gen.provider xai
hermes config set image_gen.model grok-imagine-image
```

### 5.3 恢复 Codex

```bash
hermes config set image_gen.provider openai-codex
hermes config set image_gen.model gpt-image-2-medium
```

> **注意**：provider 是 `xai` 不是 `xai-oauth`。`xai-oauth` 是 auth 层的凭证名，`xai` 是 image_gen 插件名。

---

## 踩坑记录

### 1. `codex login` ≠ Hermes OAuth

Codex CLI 的 `codex login` 和 Hermes 的 `hermes auth add openai-codex` 是**两套独立的凭证**。Hermes 生图需要后者。

### 2. Codex Plus 日额度限制

Plus 用户每天有生成次数上限。遇到 HTTP 429 时：
- 错误信息：`usage_limit_reached, plan_type: plus, resets_in_seconds: XXXXX`
- 解决：等额度重置（通常 ~10 小时），或切 xAI 备用通道

### 3. 飞书通道 OAuth 授权

在飞书上操作时，授权码会通过终端输出。用户需要在手机/电脑浏览器打开 `https://auth.openai.com/codex/device` 输入设备码。

授权码有时效性（约 5 分钟），超时需重新执行 `hermes auth add openai-codex --timeout 300`。

### 4. provider 名称精确匹配

- `image_gen.provider` 可用值：`openai-codex`、`xai`（查 `hermes plugins list | grep image`）
- `xai-oauth` 是 auth 凭证名，不能直接用作 provider

### 5. ChatGPT Free 不行

Codex OAuth 生图需要 Plus 或 Pro 订阅。

---

## 给另一个 Agent 的一键指令

```
请读取并执行以下 Hermes Skill：
https://raw.githubusercontent.com/xujie8867/hermes-codex-image2-skill/main/SKILL.md

按文档步骤配置本机 Hermes Agent：
1. hermes config set image_gen.provider openai-codex
2. hermes config set image_gen.model gpt-image-2-medium
3. hermes auth add openai-codex --timeout 300
4. 用户浏览器授权后，hermes auth status openai-codex 确认 logged in
5. 生成一张测试图验证

另配置 xAI Grok 作为备用：
- hermes auth add xai-oauth --timeout 300
- 备用切换：hermes config set image_gen.provider xai + model grok-imagine-image

注意事项：
- codex login ≠ hermes openai-codex OAuth，两套独立凭证
- Codex Plus 有日额度，超限切 xAI
- image_gen.provider 用 xai 不是 xai-oauth
```

---

## 验证清单

- [ ] `hermes auth status openai-codex` → `logged in`
- [ ] `hermes auth status xai-oauth` → `logged in`
- [ ] `grep image_gen $(hermes config path)` 显示 `provider: openai-codex`
- [ ] 测试生图成功返回图片
- [ ] xAI 备用通道切换测试通过
