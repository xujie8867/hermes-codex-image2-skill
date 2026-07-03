---
name: codex-image2-setup
description: Use when configuring Hermes Agent image generation through OpenAI Codex OAuth, so ChatGPT Plus/Pro users can generate images with gpt-image-2 without an OpenAI API key.
version: 1.0.0
author: xuhailong / Hermes Agent
license: MIT
metadata:
  hermes:
    tags: [hermes, image-generation, gpt-image-2, openai-codex, oauth, setup]
    related_skills: [hermes-agent]
---

# Codex OAuth gpt-image-2 Setup for Hermes Agent

## Overview

Use this skill to configure a Hermes Agent instance so it can generate images with `gpt-image-2` through OpenAI Codex OAuth.

This path is useful when the user has a ChatGPT Plus or Pro subscription and wants to use image generation through the subscription/OAuth route instead of a normal OpenAI API key.

## When to Use

Use this skill when the user says things like:

- "给另一台 Hermes 配置 Codex image2 生图"
- "配置 gpt-image-2 生图工具"
- "用 ChatGPT Plus/Pro 免费生图"
- "Hermes image_gen 走 openai-codex"
- "No Codex credentials stored"
- "Hermes 生图工具不可用"

Do not use this for:

- Normal OpenAI API key setup (`OPENAI_API_KEY`)
- Midjourney / Stable Diffusion / ComfyUI setup
- Exact reference-image editing where the image must remain 100% identical; use ChatGPT App/Web directly for that.

## Prerequisites

The target machine needs:

1. Hermes Agent installed.
2. A ChatGPT Plus or Pro account.
3. Browser access for OpenAI/Codex device-code login.
4. Hermes `image_gen` toolset enabled.
5. Optional but useful: Codex CLI installed and authenticated. Important: Codex CLI auth and Hermes `openai-codex` auth are separate.

## Quick Setup

### 1. Check Hermes

```bash
hermes --version
hermes doctor
hermes config path
```

If Hermes is missing, install it:

```bash
curl -fsSL https://raw.githubusercontent.com/NousResearch/hermes-agent/main/scripts/install.sh | bash
```

Restart the terminal afterwards.

### 2. Enable image generation toolset

```bash
hermes tools list
hermes tools enable image_gen
```

If the non-interactive command is unavailable or the provider needs configuration, run:

```bash
hermes tools
```

In the interactive UI choose:

```text
Image Generation → OpenAI (Codex auth) → gpt-image-2-medium
```

Recommended model choice:

```text
gpt-image-2-low      # faster
gpt-image-2-medium   # recommended default
gpt-image-2-high     # slower, higher quality
```

### 3. Authenticate Hermes with openai-codex

Run:

```bash
hermes auth add openai-codex
```

If that command is not available in the installed Hermes version, try:

```bash
hermes login --provider openai-codex
```

Hermes should show a device code and ask you to open an OpenAI/Codex device login URL, usually:

```text
https://auth.openai.com/codex/device
```

Open it in a browser, sign in with the ChatGPT Plus/Pro account, and enter the device code.

### 4. Verify auth

```bash
hermes auth list
```

If supported by the installed version:

```bash
hermes auth status openai-codex
```

You should see `openai-codex` logged in or present in the credential pool.

### 5. Verify image_gen config

Find the config file:

```bash
hermes config path
```

Open it if necessary:

```bash
hermes config edit
```

The exact schema may differ by Hermes version, but the intent should be:

```yaml
image_gen:
  provider: openai-codex
  model: gpt-image-2-medium
```

Prefer the interactive `hermes tools` UI over blind YAML edits when possible.

### 6. Restart Hermes or gateway

For CLI use, exit and start a new Hermes session:

```bash
hermes
```

For messaging platforms / gateway use, restart the gateway from a separate external terminal. Do not restart the gateway from inside a gateway-hosted agent session, because it may kill the current process before it completes.

### 7. Verify with a test image

Run:

```bash
hermes chat -q "用 gpt-image-2 生成一张竖屏2:3图片：黑色迷你运动相机放在蓝色霓虹展台上，写实商业产品摄影风格，无文字无logo"
```

Success criteria:

- Hermes invokes the image generation tool.
- The response includes an image file path, usually under `~/.hermes/cache/images/`.
- The file exists locally.

If testing inside an interactive Hermes session, ask:

```text
生成一张竖屏2:3图片：复古博物图谱风格，主题是蝴蝶的一生，无文字无水印
```

## Common Pitfalls

### 1. `codex login` is not enough

`codex login` authenticates the Codex CLI. Hermes stores its own OAuth credentials. Always run:

```bash
hermes auth add openai-codex
```

or:

```bash
hermes login --provider openai-codex
```

### 2. ChatGPT Free is not enough

This route assumes ChatGPT Plus or Pro. Free accounts may not have the required image-generation entitlement.

### 3. Do not use this like a normal OpenAI API key

This is not `OPENAI_API_KEY` and not the normal OpenAI API billing path. It is Codex OAuth through a ChatGPT subscription.

### 4. "No Codex credentials stored"

Fix:

```bash
hermes auth add openai-codex
```

Then restart Hermes or the gateway from a separate terminal, and start a new session.

### 5. Image tool not visible

Fix:

```bash
hermes tools list
hermes tools enable image_gen
```

Then start a new Hermes session or restart the gateway from outside the running gateway session.

### 6. Reference-image limitation

Hermes `gpt-image-2` through this path is best for text-to-image. It may not preserve an uploaded reference/product image exactly, depending on the installed tool implementation. For strict reference-image generation or exact product preservation, use ChatGPT App/Web directly with the image uploaded there.

## One-Shot Instruction for Another Agent

If another agent receives this skill URL, tell it:

```text
Load this Hermes skill and follow it exactly. Configure this machine's Hermes Agent image generation provider to OpenAI Codex auth / gpt-image-2-medium, authenticate openai-codex with Hermes OAuth, enable image_gen, restart Hermes/gateway from an external terminal if needed, and verify by generating a test image. Do not confuse codex CLI auth with Hermes openai-codex auth.
```

## Verification Checklist

- [ ] `hermes --version` works.
- [ ] `hermes doctor` has no blocker relevant to tools/auth.
- [ ] `image_gen` toolset is enabled.
- [ ] Image Generation provider is OpenAI Codex auth.
- [ ] Model is `gpt-image-2-medium` or another `gpt-image-2-*` variant.
- [ ] `hermes auth add openai-codex` completed through browser device login.
- [ ] New Hermes session or gateway restart from external terminal completed.
- [ ] Test generation returns a local image path.
