# Qwen3.8-27B — Quant Comparison

Stardew Valley-inspired fishing game ([prompt](../../prompt.md)) built by each quant of **Qwen3.8-27B**
under the same conditions. Harness: OpenCode v2.5.1. Stats come from the most recent completed
OpenCode session in each quant's directory.

## IQ8R-RAD

- **Game:** [IQ8R-RAD/index.html](IQ8R-RAD/index.html)
- **Model:** radiance-2.9.0/qwen3.8-27b (xhigh)
- **Session:** Stardew Valley-inspired fishing game (`ses_d41c34335ffeHrjG9cyMpQiU0E`)

| Metric | Value |
| --- | --- |
| Input tokens | 825,197 |
| Output tokens | 92,393 |
| Reasoning tokens | 159,706 |
| Cache read / write tokens | 21,895,168 / 0 |
| **Total tokens** | **1,077,296** |
| **Time elapsed** | **1h 9m 20s** |
| **Decode speed** | **75.7 tok/s** |
| **Prefill speed** | **1425.0 tok/s** |
| **Cost** | **— (local)** |

![IQ8R-RAD](../../screenshots/Qwen3.8-27B_IQ8R-RAD_opencode.png)

![IQ8R-RAD reeling](../../screenshots/Qwen3.8-27B_IQ8R-RAD_opencode_reeling.png)

---

## Comparison

| Quant | Total tokens | Input | Output | Reasoning | Cache read | Elapsed | Decode | Prefill | Cost |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| [IQ8R-RAD](IQ8R-RAD/index.html) | 1,077,296 | 825,197 | 92,393 | 159,706 | 21,895,168 | 1h 9m 20s | 75.7 tok/s | 1425.0 tok/s | — (local) |

<sub>Decode speed = (output + reasoning) tokens / streaming time. Prefill speed = input tokens / time-to-first-token (includes cache-read tokens). Elapsed time is wall-clock from session start to idle.</sub>
