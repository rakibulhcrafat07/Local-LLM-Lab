# Results

Test date: 28 December 2026. These are single runs on one laptop, not averaged benchmarks.

## GPU placement

`ollama ps`:

```
NAME                 SIZE      PROCESSOR    CONTEXT    RUNNER
qwen3.5:4b-q4_K_M    3.2 GB    100% GPU     4096       llamacpp
```

`nvidia-smi` showed 4479 MiB of 6144 MiB in use. That total includes other desktop applications.

![ollama ps and nvidia-smi output](../images/02-gpu-usage.png)

## Speed with thinking off

Model: `qwen3.5:4b-q4_K_M`, started with `--think=false --verbose`.

| Metric | Prompt 1 (BGP) | Prompt 2 (OSPF) |
|---|---|---|
| Total duration | 17.18 s | 1.80 s |
| Prompt tokens | 23 | 93 |
| Prompt eval rate | 118.77 tokens/s | 102.66 tokens/s |
| Output tokens | 50 | 51 |
| Generation time | 1.04 s | 1.01 s |
| Generation speed | 48.05 tokens/s | 50.25 tokens/s |

Prompts:

1. `What is BGP? Answer in 2 lines.`
2. `What is OSPF? Answer in 2 lines.`

**Open question:** the reported load and evaluation times explain only about 1.2 s of the 17.18 s in the first run. The delay did not repeat on the second prompt. The cause was not confirmed.

## Effect of thinking mode

With thinking on, the same BGP question produced about 200 lines of reasoning before a two-line answer. No timing was recorded for that run.

## Local model as a coding agent

Claude Code v2.1.358 was started through Ollama with the `qwen3.5:4b` tag.

| Ollama context setting | Prompt | Result |
|---|---|---|
| Default | `hello` | Failed: "Context limit reached" |
| Raised to 64k | `hello` | Worked, 3 min 15 s in total |

Default context:

![Context limit reached on the first message](../images/03-context-limit.png)

Raised context:

![The hello prompt finishing after 3 min 15 s](../images/04-agent-hello.png)

After that single exchange, the tool showed 26% remaining before automatic context compaction.

## Conclusion

- Local chat on 6 GB VRAM: practical.
- Agent-style work on 6 GB VRAM: possible, but too slow to be useful.
