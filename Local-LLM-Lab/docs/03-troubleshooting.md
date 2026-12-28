# Troubleshooting

Problems hit during this test, and what fixed them.

## `ollama` is not recognized

**Cause:** the PowerShell window was opened before the installation, so it still had the old PATH.

**Fix:** open a new window, or reload PATH in the current one:

```powershell
$env:Path = [Environment]::GetEnvironmentVariable("Path","Machine") + ";" + [Environment]::GetEnvironmentVariable("Path","User")
ollama --version
```

## The model takes very long to answer

**Check first:** run `ollama ps`. In this test it showed `100% GPU`, so the GPU was not the problem.

**Cause:** thinking mode was on, and the model wrote a long reasoning block before the answer.

**Fix:**

```powershell
ollama run qwen3.5:4b-q4_K_M --think=false
```

## `/set nothink` has no effect

**Cause:** several lines were pasted at once. Ollama treated all of them as one prompt, so `/set nothink` went to the model as text instead of running as a command.

**Fix:** enter each `/set` command on its own, or use the `--think=false` flag at startup.

## "Context limit reached" on the first message in a coding agent

**Cause:** the agent sends its own instructions and tool definitions with every request. These can fill a small context before the user's message is counted.

**Fix:** raise the context length in the Ollama app under **Settings**, then reload the model:

```powershell
ollama stop qwen3.5:4b
```

On a 6 GB GPU this works but is very slow. Set the context back to 4096 or 8192 for normal chat.

## Do not run an agent from an Administrator window

An elevated PowerShell window opens in `C:\WINDOWS\system32`. An agent started there could change system files. Use a normal window and a dedicated folder:

```powershell
mkdir $HOME\ai-test -Force
cd $HOME\ai-test
```
