# Command Reference

## PowerShell

| Command | Purpose |
|---|---|
| `ollama run <model>` | Start a model, download it if needed |
| `ollama list` | Show downloaded models |
| `ollama ps` | Show loaded models, GPU use and context |
| `ollama stop <model>` | Unload a model and free VRAM |
| `ollama rm <model>` | Delete a model |
| `nvidia-smi` | Show GPU, driver and VRAM use |

## Flags for `ollama run`

| Flag | Purpose |
|---|---|
| `--think=false` | Turn thinking off |
| `--verbose` | Show time and tokens per second |
| `--keepalive 1h` | Keep the model loaded for one hour |

## Inside the chat

Enter these one at a time.

| Command | Purpose |
|---|---|
| `/set nothink` | Turn thinking off |
| `/set parameter num_ctx 4096` | Set the context size |
| `/clear` | Clear the chat |
| `/bye` | Exit |
