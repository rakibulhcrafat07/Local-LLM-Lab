# GPU and Speed Test

**Status: complete.** Date: 2026-12-28 (Asia/Dhaka). Single runs on one laptop, not averaged benchmarks.

## Objective

Confirm that the model runs on the GPU, and measure how fast it writes.

> **In simple words (example):** VRAM is a work desk and RAM is a cupboard in the next room. If the whole model fits on the desk, work is fast. If part of it stays in the cupboard, you keep walking back and forth.

---

## Step 1: Check where the model is running

With the chat open, run this in a second window:

```powershell
ollama ps
nvidia-smi
```

![ollama ps and nvidia-smi](screenshots/01-ollama-ps-nvidia-smi.png)

| Item | Value |
|---|---|
| Processor | 100% GPU |
| Model size in memory | 3.2 GB |
| Context | 4096 |
| Total VRAM in use | 4479 MiB of 6144 MiB (includes other open apps) |

The process list in the `nvidia-smi` output is cropped out because it showed personal applications.

## Step 2: Measure the speed

```powershell
ollama run qwen3.5:4b-q4_K_M --think=false --verbose
```

Two questions were asked, one after the other:

1. `What is BGP? Answer in 2 lines.`
2. `What is OSPF? Answer in 2 lines.`

Output for question 2:

```text
total duration:       1.7951239s
load duration:        8.1948ms
prompt eval count:    93 token(s)
prompt eval cached:   19 token(s)
prompt eval duration: 720.857ms
prompt eval rate:     102.66 tokens/s
eval count:           51 token(s)
eval duration:        1.014994s
eval rate:            50.25 tokens/s
```

---

## Verification

| Metric | Question 1 (BGP) | Question 2 (OSPF) |
|---|---|---|
| Total time | 17.18 s | 1.80 s |
| Tokens written | 50 | 51 |
| Writing time | 1.04 s | 1.01 s |
| **Speed** | **48.05 tokens/s** | **50.25 tokens/s** |

## Troubleshooting

**The first question took 17 seconds.** The reported steps explain only about 1.2 s of it. The delay did not repeat on question 2. The cause was not confirmed, so it stays an open item.

## Lessons learned

- `100% GPU` in `ollama ps` is the first thing to check when a model feels slow.
- Read `eval rate` for writing speed, and `total duration` for real waiting time. They can be very different.
