# Thinking Mode

**Status: complete.** Date: 2026-12-28 (Asia/Dhaka).

## Objective

Find out why a two-line answer took so long, even with the model fully on the GPU.

> **In simple words (example):** Ask a friend "what is 2 + 2?" and he fills a whole page with notes before saying "4". The answer is right, but you waited for the page. That page is **thinking mode**.

---

## Step 1: See the problem

Question: `What is BGP? Answer in 2 lines.`

The model wrote about **200 lines** of reasoning, then two or three lines of answer. It kept rechecking which language to use and what "2 lines" means.

## Step 2: First attempt, which failed

Three lines were pasted together into the chat:

```text
/set nothink
/set verbose
What is BGP? Answer in 2 lines.
```

Ollama took all three as **one question**. The `/set` lines never ran as commands, and the model even tried to explain them as router commands.

## Step 3: The fix

Leave the chat with `/bye`, then turn thinking off at startup:

```powershell
ollama run qwen3.5:4b-q4_K_M --think=false --verbose
```

---

## Verification

| | Thinking on | Thinking off |
|---|---|---|
| Reasoning before the answer | About 200 lines | None |
| Tokens written for the answer | Not recorded | 50 |

After the fix, the answer started without a `Thinking...` block.

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `/set nothink` has no effect | It was pasted together with other lines | Enter it alone, or use `--think=false` |

## Lessons learned

- For simple questions, turn thinking off. Keep it for hard problems.
- Enter chat commands one at a time.
