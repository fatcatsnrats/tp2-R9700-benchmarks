# DeepSeek-V4-Pro — Quant Comparison

Stardew Valley-inspired fishing game ([prompt](../../prompt.md)) built by each quant of **DeepSeek-V4-Pro**
under the same conditions. Harness: OpenCode v2.5.1. Stats come from the most recent completed
OpenCode session in each quant's directory.

## API

- **Game:** [API/index.html](API/index.html)
- **Model:** deepseek/deepseek-v4-pro (max)
- **Session:** Stardew-style fishing game (`ses_d51f010b1ffeDbHgLIqEgf9car`)

| Metric | Value |
| --- | --- |
| Input tokens | 27,087 |
| Output tokens | 28,578 |
| Reasoning tokens | 71,290 |
| Cache read / write tokens | 1,973,760 / 0 |
| **Total tokens** | **126,955** |
| **Time elapsed** | **18m 37s** |
| **Decode speed** | **92.4 tok/s** |
| **Prefill speed** | **751.0 tok/s** |
| **Cost** | **$0.259039** |

![API](../../screenshots/DeepSeek-V4-Pro_API_opencode.png)

![API reeling](../../screenshots/DeepSeek-V4-Pro_API_opencode_reeling.png)

---

## Comparison

| Quant | Total tokens | Input | Output | Reasoning | Cache read | Elapsed | Decode | Prefill | Cost |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| [API](API/index.html) | 126,955 | 27,087 | 28,578 | 71,290 | 1,973,760 | 18m 37s | 92.4 tok/s | 751.0 tok/s | $0.259039 |

<sub>Decode speed = (output + reasoning) tokens / streaming time. Prefill speed = input tokens / time-to-first-token (includes cache-read tokens). Elapsed time is wall-clock from session start to idle.</sub>
