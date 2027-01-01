# Muse-Glimmer-1.5-30B — Quant Comparison

Stardew Valley-inspired fishing game ([prompt](../../prompt.md)) built by each quant of **Muse-Glimmer-1.5-30B**
under the same conditions. Harness: OpenCode v2.5.1. Stats come from the most recent completed
OpenCode session in each quant's directory.

## IQ8R-RAD

- **Game:** [IQ8R-RAD/index.html](IQ8R-RAD/index.html)
- **Model:** radiance-2.9.0/muse-glimmer-1.5 (max)
- **Session:** Stardew Valley fishing game (`ses_d30d93139ffeJn7MaFtFhraH1y`)

| Metric | Value |
| --- | --- |
| Input tokens | 76,057 |
| Output tokens | 38,619 |
| Reasoning tokens | 0 |
| Cache read / write tokens | 729,088 / 0 |
| **Total tokens** | **114,676** |
| **Time elapsed** | **12m 43s** |
| **Decode speed** | **55.5 tok/s** |
| **Prefill speed** | **1119.2 tok/s** |
| **Cost** | **— (local)** |

![IQ8R-RAD](../../screenshots/Muse-Glimmer-1.5-30B_IQ8R-RAD_opencode.png)

![IQ8R-RAD reeling](../../screenshots/Muse-Glimmer-1.5-30B_IQ8R-RAD_opencode_reeling.png)

---

## Comparison

| Quant | Total tokens | Input | Output | Reasoning | Cache read | Elapsed | Decode | Prefill | Cost |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| [IQ8R-RAD](IQ8R-RAD/index.html) | 114,676 | 76,057 | 38,619 | 0 | 729,088 | 12m 43s | 55.5 tok/s | 1119.2 tok/s | — (local) |

<sub>Decode speed = (output + reasoning) tokens / streaming time. Prefill speed = input tokens / time-to-first-token (includes cache-read tokens). Elapsed time is wall-clock from session start to idle.</sub>
