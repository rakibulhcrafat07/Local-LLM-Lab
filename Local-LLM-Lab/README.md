# Local-LLM-Lab

Running a local LLM on a 6 GB laptop GPU with Ollama on Windows: setup, measured results, problems hit, and what comes next.

This is a small first test. The goal was to see how far local AI can go on hardware I already own, without sending prompts to a cloud service.

## Summary

| Question | Result |
|---|---|
| Does a 4B model fit in 6 GB VRAM? | Yes, 100% on GPU at 4096 context |
| Generation speed | 48-50 tokens/s |
| Short answer, model already loaded | 1.8 s |
| Is it usable for local chat? | Yes, with thinking turned off |
| Is it usable as a coding agent? | No. A simple "hello" took 3 min 15 s |

## Test machine

| Part | Detail |
|---|---|
| Laptop | ASUS TUF Gaming FX505DU |
| CPU | AMD Ryzen 7 3750H |
| RAM | 24 GB |
| GPU | NVIDIA GeForce GTX 1660 Ti, 6 GB |
| NVIDIA driver | 621.40 |
| OS | Windows 11 Pro |
| Ollama | 0.40.26 |
| Model | `qwen3.5:4b-q4_K_M` (about 3.3 GB) |

## Quick start

```powershell
winget install Ollama.Ollama
```

Open a new PowerShell window (not as Administrator), then:

```powershell
ollama run qwen3.5:4b-q4_K_M --think=false --verbose
```

## Documentation

1. [Setup](docs/01-setup.md)
2. [Results](docs/02-results.md)
3. [Troubleshooting](docs/03-troubleshooting.md)

## Key lessons

1. **Thinking mode is expensive for simple questions.** The model wrote about 200 lines of reasoning before a two-line answer. `--think=false` removed it.
2. **Context size matters as much as model size.** Agent tools send long instructions with every request, so a 4096 context can be full before the first question.
3. **6 GB VRAM is enough for chat, not for agents.**
4. **Always verify the output.** A 4B model can be confidently wrong. Do not apply its router or server configuration without checking it.

## Roadmap

- [x] Run a 4B model fully on a 6 GB GPU
- [x] Measure speed with and without thinking
- [x] Connect a local model to a coding agent
- [ ] Repeat the same tests on a desktop with more resources
- [ ] Test local file creation through an MCP filesystem server
- [ ] Test log summarization with sanitized sample logs

## Security notes

- Keep the Ollama API on `127.0.0.1:11434`. It has no authentication by default, so do not expose it to a network or the internet.
- Models with `cloud` in the tag do not run locally. Prompts are sent to a remote server.
- Never commit real logs, client names, IP addresses, or credentials to this repository.

## Author

Rakibul Hoque Chowdhury ([@rakibulhcrafat07](https://github.com/rakibulhcrafat07))

## License

[MIT](LICENSE)
