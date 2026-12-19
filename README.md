# agent-messaging

A Chinese-language **Copilot skill** for deciding when to delegate to a subagent, when to open a persistent nested chat, and how to get a result back to the right caller. It is a set of Markdown instructions, not a VS Code extension, task runner, or permission system.

**[中文技能入口](SKILL.md)** · [助手协议](references/assistants.md) · [同事协议](references/colleagues.md) · [故障处理](references/troubleshooting.md)

## What changes in practice

| Request | Decision |
|---|---|
| “派一位审计专员。” — Delegate a bounded review. | Prefer an available specialist subagent. |
| “开一位同事负责审计，我之后要打开他的聊天。” — I want a review chat I can open later. | Create a nested chat. A role prompt does not enforce a native agent's tool restrictions. |
| “请之前的专员继续。” — Ask the previous specialist to continue. | Identify the existing recipient before creating anything. Keep the full chat link or the original agent ID. |
| “甲请乙复核，结果交还甲。” — A asks B to review. | Return the result to A, not automatically to the top-level chat. |

**助手** is a subagent, **同事** is a nested chat, **专员** describes a specialty either can have, and **主控** is the coordinator's responsibility. These are conventions for this skill, not names of official Copilot features.

## Install

Review the files first. To install for the current user on Windows, use PowerShell:

```powershell
$dest = Join-Path $env:USERPROFILE '.copilot\skills\agent-messaging'
if (Test-Path -LiteralPath $dest) { throw 'Already installed. Compare local changes before updating.' }
git clone https://github.com/InsightStudio-2026/agent-messaging.git $dest
```

Alternatively, copy `SKILL.md` and the complete `references` directory into one `agent-messaging` directory under a supported skill root. For a project-only installation, use `.github/skills/agent-messaging` instead of the user location. Avoid multiple active copies with the same skill name. Start a new chat and check that the skill appears in the available skills. No dependencies, tokens, or background service are needed to install these instructions.

## Quick check (no delegation)

Ask Copilot:

> 使用 agent-messaging，只解释路由，不启动任务或发送消息：派一位审计专员；开一位同事长期负责审计；让之前的审计专员继续。三者分别怎么处理？

Expected: choose the subagent channel for a new bounded specialist, a nested chat for an openable ongoing assignment, and the original recipient for a follow-up. If identity or authority is unclear, clarify rather than silently switching the channel.

## Reading strategy

- **L0**: ordinary dispatch, addressing, handoff, and acceptance live in `SKILL.md`. No reference file is required when the inputs and tools are clear.
- **L1**: use one channel's protocol for advanced operations, such as model selection, role binding, or versioned message changes.
- **L2**: consult the troubleshooting guide only when something actually goes wrong. Check for an existing request before retrying an ambiguous send.

This design aims to reduce unnecessary reads. Actual token use, latency, tool availability and delivery semantics depend on the host. The skill does not implement missing APIs, install agents, switch models on existing chats, or guarantee automatic wake-ups. Verify the live tool schemas, workspace trust and permissions before use. Never use prompt text as an access-control boundary.

## Contributing

Keep routine operations in the entry point, specialized rules in the relevant channel, and error recovery in the troubleshooting guide. Use synthetic examples. Do not post private prompts, session IDs, logs, or credentials in issues or pull requests.

## License

[MIT](LICENSE) · Independent community project, not affiliated with Microsoft or GitHub.
