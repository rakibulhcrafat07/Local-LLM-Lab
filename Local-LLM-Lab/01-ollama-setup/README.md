# Ollama Setup on Windows

**Status: complete.** Date: 2026-12-28 (Asia/Dhaka).

## Objective

Install Ollama on a Windows laptop and start a small local model.

> **In simple words (example):** Ollama is like a music player and the model is the song file. Install the player once, then download whichever song you want. After that it plays without internet.

## Basic terms

| Term | What it means |
|---|---|
| **Model** | The AI file that writes the answers |
| **4B** | About 4 billion parameters. A larger number needs more memory |
| **Q4_K_M** | A compressed version of the model, so it fits in less memory |
| **VRAM** | Memory on the graphics card. The model is fastest when all of it fits here |

---

## Step 1: Check the requirements

| Requirement | Needed | This laptop |
|---|---|---|
| Windows | 10 22H2 or newer | Windows 11 Pro |
| NVIDIA driver | 551.61 or newer | 621.40 |

```powershell
nvidia-smi
```

## Step 2: Install Ollama

```powershell
winget install Ollama.Ollama
```

On first use, winget asks you to accept the Microsoft Store source terms. Type `Y`, or answer `N` and use `--source winget` instead.

![winget source agreement](screenshots/01-winget-source-agreement.png)

winget finds Ollama 0.40.26 and downloads the installer (1.96 GB).

![winget download](screenshots/02-winget-download.png)

`Successfully installed` appears, and the Ollama app opens.

![Install complete](screenshots/03-install-complete.png)

## Step 3: Open a new PowerShell window

The old window does not know where `ollama` is yet. Open a new, normal (not Administrator) window, or reload PATH in the current one:

```powershell
$env:Path = [Environment]::GetEnvironmentVariable("Path","Machine") + ";" + [Environment]::GetEnvironmentVariable("Path","User")
ollama --version
```

## Step 4: Download and start the model

```powershell
ollama run qwen3.5:4b-q4_K_M
```

![PATH reloaded, model download started](screenshots/04-path-reload-model-pull.png)

---

## Verification

The download ends with `success`, and the `>>>` prompt appears.

![Model ready](screenshots/05-model-ready.png)

| Check | Result |
|---|---|
| `ollama --version` | ✅ `0.40.26` |
| Model download | ✅ 675 MB + 2.6 GB |
| Chat prompt | ✅ `>>>` |

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `ollama` is not recognized | The window was opened before the install, so it has the old PATH | Step 3 |

## Lessons learned

- After installing a command-line tool, open a new terminal before testing it.
- The Administrator window was not needed. A normal window is safer.
