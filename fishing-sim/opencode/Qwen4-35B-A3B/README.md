# Qwen4-35B-A3B — Quant Comparison

Stardew Valley-inspired fishing game ([prompt](../../prompt.md)) built by each quant of **Qwen4-35B-A3B**
under the same conditions. Harness: OpenCode v2.5.1. Stats come from the most recent completed
OpenCode session in each quant's directory.

## IQ8R-RAD

- **Game:** [IQ8R-RAD/index.html](IQ8R-RAD/index.html)
- **Model:** radiance-2.9.0/qwen4-35b-a3b (xhigh)
- **Session:** Stardew-inspired canvas fishing game (`ses_d8a87544effeHQkyed1yBI0FRK`)

| Metric | Value |
| --- | --- |
| Input tokens | 120,834 |
| Output tokens | 26,277 |
| Reasoning tokens | 71,554 |
| Cache read / write tokens | 839,680 / 0 |
| **Total tokens** | **218,665** |
| **Time elapsed** | **7m 25s** |
| **Decode speed** | **228.0 tok/s** |
| **Prefill speed** | **7577.2 tok/s** |
| **Cost** | **— (local)** |

![IQ8R-RAD](../../screenshots/Qwen4-35B-A3B_IQ8R-RAD_opencode.png)

![IQ8R-RAD reeling](../../screenshots/Qwen4-35B-A3B_IQ8R-RAD_opencode_reeling.png)

---

## Comparison

| Quant | Total tokens | Input | Output | Reasoning | Cache read | Elapsed | Decode | Prefill | Cost |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| [IQ8R-RAD](IQ8R-RAD/index.html) | 218,665 | 120,834 | 26,277 | 71,554 | 839,680 | 7m 25s | 228.0 tok/s | 7577.2 tok/s | — (local) |

<sub>Decode speed = (output + reasoning) tokens / streaming time. Prefill speed = input tokens / time-to-first-token (includes cache-read tokens). Elapsed time is wall-clock from session start to idle.</sub>
