# Local LLM Lab

Running open AI models on my own hardware with **Ollama**: setup, GPU and speed tests, thinking mode, GUI chat, and a local coding agent. Every result marked done is from a real lab run, with screenshots or command output.

This started as a small test on my laptop. The plan is to grow it into a larger local AI lab for network and security work, where sensitive data should stay on my own machines.

## Lab machine

| Item | Value |
|---|---|
| Laptop | ASUS TUF Gaming FX505DU |
| CPU / RAM | Ryzen 7 3750H / 24 GB |
| GPU | NVIDIA GeForce GTX 1660 Ti, 6 GB VRAM (driver 621.40) |
| OS | Windows 11 Pro |
| Ollama | 0.40.26 |
| Main model | `qwen3.5:4b-q4_K_M` (about 3.3 GB download) |

Every document follows one rule: **Objective → Steps → Verification → Troubleshooting → Lessons learned.**

## Results at a glance

| Test | Result | Details |
|---|---|---|
| Model fits in 6 GB VRAM | ✅ 100% GPU at 4096 context | [02](02-gpu-and-speed-test/README.md) |
| Generation speed | ✅ 48 to 50 tokens/s | [02](02-gpu-and-speed-test/README.md) |
| Short answer, model already in use | ✅ 1.8 s | [02](02-gpu-and-speed-test/README.md) |
| Simple question with thinking on | ⚠️ About 200 lines of reasoning for a 2-line answer | [03](03-thinking-mode/README.md) |
| Chat in the Ollama app | ✅ Works, but no thinking switch was visible | [04](04-gui-chat/README.md) |
| Local model inside a coding agent | ❌ `hello` took 3 min 15 s | [05](05-local-coding-agent/README.md) |

## Repository map

| Folder | Content |
|---|---|
| [`01-ollama-setup/`](01-ollama-setup/README.md) | Install Ollama, fix PATH, download and start the model |
| [`02-gpu-and-speed-test/`](02-gpu-and-speed-test/README.md) | Check GPU use, measure tokens per second |
| [`03-thinking-mode/`](03-thinking-mode/README.md) | Why answers were slow, and how to turn thinking off |
| [`04-gui-chat/`](04-gui-chat/README.md) | Ollama desktop app, local and cloud models |
| [`05-local-coding-agent/`](05-local-coding-agent/README.md) | Claude Code with a local model, context limit |
| [`06-desktop-scale-up/`](06-desktop-scale-up/README.md) | Same tests on a stronger desktop (planned) |
| [`07-local-file-creation/`](07-local-file-creation/README.md) | Local model that can create files (planned) |
| [`08-log-analysis/`](08-log-analysis/README.md) | Summarize sanitized network and security logs (planned) |
| [`docs/`](docs/commands.md) | Command reference |

## Quick start

```powershell
winget install Ollama.Ollama
# open a new PowerShell window
ollama run qwen3.5:4b-q4_K_M --think=false --verbose
```

## Security rules for this lab

- Ollama's local API has no login. Keep it on `127.0.0.1:11434` and never expose it to the internet.
- A model with `cloud` in its name does not run locally. The prompt leaves the machine.
- A small model can be confidently wrong. Check every command and config before using it.
- Only sanitized data goes into this repo. See [`SANITIZATION.md`](SANITIZATION.md).

## Status

- [x] 01-ollama-setup
- [x] 02-gpu-and-speed-test
- [x] 03-thinking-mode
- [x] 04-gui-chat
- [x] 05-local-coding-agent (works, too slow for real use on 6 GB)
- [ ] 06-desktop-scale-up
- [ ] 07-local-file-creation
- [ ] 08-log-analysis

## License

MIT
