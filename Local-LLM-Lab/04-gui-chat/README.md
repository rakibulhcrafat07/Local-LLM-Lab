# GUI Chat with the Ollama App

**Status: complete.** Date: 2026-12-28 (Asia/Dhaka).

## Objective

Use the local model from a normal chat window instead of PowerShell.

---

## Step 1: Open the app and choose a model

The app is installed together with Ollama. Open **Ollama** from the Start menu, go to **Chat**, and open the model list.

![Model list in the Ollama app](screenshots/01-model-list.png)

## Step 2: Read the icons before choosing

| Icon | Meaning | Example in the list |
|---|---|---|
| Cloud | Runs on a remote server. The prompt leaves the machine | `glm-5.3-flash:cloud` |
| Download arrow | Not on this machine yet | `gemma4:12b` |
| No icon | Already downloaded, runs locally | `qwen3.5:4b-q4_K_M` |

The globe button is web search. Keep it off for private questions.

---

## Verification

| Check | Result |
|---|---|
| Local model answers in the app | ✅ |
| Thinking can be turned off in the app | ❌ No switch was visible for this model |

## Troubleshooting

**The app is slower than PowerShell for simple questions.** The model thinks before answering, and `--think=false` applies only to the PowerShell session. For quick answers, use PowerShell or a model without a thinking mode.

## Lessons learned

- "Ollama" does not always mean "local". Check for the cloud icon first.
- The app gives text answers only. It did not offer a way to create files.
