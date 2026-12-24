# ries-tutor

Ries 的官方瘦壳 Skill：把 Claude 等助手变成你的私人英语外教。完整手册由 Ries 个人 MCP 的 `get_tutor_guide` 工具下发，服务器更新后无需重装。

## 连接 Ries
在 Ries App 打开「外接 AI」，复制你的专属地址：

```
https://mcp.bilibili.one/u/<你的密钥>/mcp
```

- **ChatGPT / Claude 网页版**：新增自定义连接器，粘贴地址，身份验证选「无需身份验证」。网页端不装 Skill 也能用。
- **支持请求头的客户端**：用 `https://mcp.bilibili.one/mcp`，加 `Authorization: Bearer <你的密钥>`。

专属地址就是钥匙：不要发给别人或贴到公开页面。泄露时在 App 里重置即可，旧地址立刻失效。

## 安装 Skill
```bash
mkdir -p ~/.claude/skills/ries-tutor
curl -fsSL https://download.bilibili.one/skills/ries-tutor/SKILL.md -o ~/.claude/skills/ries-tutor/SKILL.md
```

## 发布
把本目录的 `SKILL.md` 与 `README.md` 放到 `ries-ai/ries-skills` 的 `ries-tutor/`，并上传 `SKILL.md` 到
`download.bilibili.one/skills/ries-tutor/SKILL.md`。发布是单独的人工步骤。
