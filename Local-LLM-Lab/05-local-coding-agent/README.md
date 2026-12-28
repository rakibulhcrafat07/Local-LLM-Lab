# Local Model Inside a Coding Agent

**Status: complete.** It works, but it is too slow for real use on 6 GB VRAM. Date: 2026-12-28 (Asia/Dhaka).

## Objective

Test whether a small local model can drive a coding agent (Claude Code v2.1.358) through Ollama.

> **In simple words (example):** A chat model is a friend giving advice on the phone. An agent is that friend sitting at your desk, opening files and doing the work. Before starting, the agent reads a long rule book. That rule book also has to fit in the model's memory, called the **context**.

---

## Step 1: Use a separate folder

```powershell
mkdir $HOME\ai-test -Force
cd $HOME\ai-test
```

Do not start an agent from an Administrator window. It opens in `C:\WINDOWS\system32`, where a wrong command can damage Windows.

## Step 2: First run, default context

```powershell
ollama launch claude --model qwen3.5:4b
```

Prompt: `hello`. Result: **Context limit reached**.

![Context limit reached](screenshots/01-context-limit-reached.png)

## Step 3: Raise the context and try again

Ollama app → **Settings** → context length **64k**, then reload the model:

```powershell
ollama stop qwen3.5:4b
ollama launch claude --model qwen3.5:4b -- --permission-mode default
```

`--permission-mode default` makes the agent ask before it changes files or runs commands.

![hello finished in 3 min 15 s](screenshots/02-hello-3m15s.png)

---

## Verification

| Context setting | Prompt | Result |
|---|---|---|
| Default | `hello` | ❌ Context limit reached |
| 64k | `hello` | ⚠️ Answered after 3 min 15 s |

After that one message, 26% was left before automatic context compaction.

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| Context limit reached on the first message | The agent's own instructions fill a small context | Raise the context length (Step 3) |
| Normal chat is slow afterwards | The context is still set to 64k | Set it back to 4096 or 8192 |

## Lessons learned

- For agents, context size matters as much as model size.
- 6 GB VRAM is enough for local chat, not for agent work.
- Usernames in the screenshots are greyed out, following [`SANITIZATION.md`](../SANITIZATION.md).
