# Setup

## 1. Check the requirements

- Windows 10 22H2 or newer
- NVIDIA driver 551.61 or newer

```powershell
nvidia-smi
```

## 2. Install Ollama

```powershell
winget install Ollama.Ollama
```

On first use, winget asks you to accept the Microsoft Store source terms. To use only the winget source instead:

```powershell
winget install Ollama.Ollama --source winget
```

Open a **new** PowerShell window afterwards so it picks up the updated PATH:

```powershell
ollama --version
```

## 3. Run the model

The first run downloads about 3.3 GB.

```powershell
ollama run qwen3.5:4b-q4_K_M --think=false
```

| Flag | Purpose |
|---|---|
| `--think=false` | Turns off reasoning output for faster answers |
| `--verbose` | Prints timing and tokens/s after each answer |
| `--keepalive 1h` | Keeps the model loaded for one hour |

![Model download finished](../images/01-model-download.png)

## 4. Confirm that the GPU is used

While the model is loaded, run this in a second window:

```powershell
ollama ps
```

`100% GPU` in the `PROCESSOR` column means the whole model is in VRAM. A CPU/GPU split means it did not fit, and it will be slower.

## 5. Save an answer to a file

The Ollama chat returns text only. PowerShell can write that text to a file:

```powershell
ollama run qwen3.5:4b-q4_K_M --think=false "Write a short incident report template in markdown" | Out-File report.md -Encoding utf8
```

## Useful commands

| Command | Purpose |
|---|---|
| `ollama list` | Show downloaded models |
| `ollama stop <model>` | Unload a model and free VRAM |
| `ollama rm <model>` | Delete a model |
| `/clear` | Clear the current chat |
| `/bye` | Exit the chat |
