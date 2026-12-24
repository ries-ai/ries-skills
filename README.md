# ries-skills

Official Agent Skills for Ries English Learning.

## Available Skills

- [`ries-tutor`](skills/ries-tutor/SKILL.md) — Ries 私人英语外教（瘦壳 Skill），完整剧本由 Ries 个人 MCP 的 `get_tutor_guide` 工具实时下发。

## Install

```bash
npx skills add ries-ai/ries-skills --skill ries-tutor
```

Or download directly from the mirror:

```bash
mkdir -p ~/.claude/skills/ries-tutor
curl -fsSL https://download.bilibili.one/skills/ries-tutor/SKILL.md -o ~/.claude/skills/ries-tutor/SKILL.md
```

See [skills/ries-tutor/README.md](skills/ries-tutor/README.md) for connection instructions.
