# Hermes Codex gpt-image-2 Skill

A reusable Hermes Agent skill for configuring image generation through OpenAI Codex OAuth, allowing ChatGPT Plus/Pro users to use `gpt-image-2` from Hermes without a normal OpenAI API key.

## Raw Skill URL

```text
https://raw.githubusercontent.com/xujie8867/hermes-codex-image2-skill/main/SKILL.md
```

## Give This to Another Agent

```text
请读取并安装/加载这个 Hermes Skill，然后按里面的步骤把本机 Hermes 配置成 openai-codex / gpt-image-2 生图：
https://raw.githubusercontent.com/xujie8867/hermes-codex-image2-skill/main/SKILL.md
```

## Install with Hermes CLI

If the target Hermes version supports installing a skill from URL:

```bash
hermes skills install https://raw.githubusercontent.com/xujie8867/hermes-codex-image2-skill/main/SKILL.md --name codex-image2-setup
```

Then load/use it in a session:

```text
/skill codex-image2-setup
```

## What It Configures

- Enables Hermes `image_gen` toolset
- Sets Image Generation provider to OpenAI Codex auth
- Uses `gpt-image-2-medium` by default
- Runs Hermes openai-codex OAuth login
- Restarts Hermes/gateway from an external terminal if needed
- Verifies by generating a test image

## Main Pitfall

`codex login` is not the same as Hermes openai-codex OAuth. Hermes needs its own OAuth credential.
