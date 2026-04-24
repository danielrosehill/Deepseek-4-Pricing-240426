# Deepseek V4 Pricing — Snapshot 24/04/26

A **point-in-time, incomplete** synopsis of DeepSeek V4 model availability and pricing as observed on **24 April 2026**.

Prices and availability change frequently — consult each provider's current pricing page before relying on these figures.

Model reference: [deepseek-ai/DeepSeek-V4-Pro](https://huggingface.co/deepseek-ai/DeepSeek-V4-Pro)

## Models

- `deepseek-v4-pro`
- `deepseek-v4-flash`

## Pricing by Provider

### DeepSeek Platform (first-party)

Source: <https://api-docs.deepseek.com/quick_start/pricing>

| Metric | deepseek-v4-flash | deepseek-v4-pro |
|---|---|---|
| 1M input tokens (cache hit) | $0.028 | $0.145 |
| 1M input tokens (cache miss) | $0.14 | $1.74 |
| 1M output tokens | $0.28 | $3.48 |
| Context length | 1M | 1M |
| Max output | 384K | 384K |

### OpenRouter

Source: <https://openrouter.ai/>

| Model | Context | Input / 1M | Output / 1M | Listed |
|---|---|---|---|---|
| `deepseek/deepseek-v4-pro` | 1.05M | $1.74 | $3.48 | 24 Apr 2026 |
| `deepseek/deepseek-v4-flash` | 1.05M | $0.14 | $0.28 | 24 Apr 2026 |

### WaveSpeed

Source: <https://wavespeed.ai/pricing>

| Model | Context | Input | Output |
|---|---|---|---|
| DeepSeek V4 | 128K | $0.0007 / 1K ($0.70 / 1M) | $0.0028 / 1K ($2.80 / 1M) |

### OpenRouter — Prior Generation (V3.2) for Comparison

Source: <https://openrouter.ai/deepseek/deepseek-v3.2>

| Model | Context | Input / 1M | Output / 1M | Listed |
|---|---|---|---|---|
| `deepseek/deepseek-v3.2` | 131K | $0.252 | $0.378 | 1 Dec 2025 |

## Normalised Comparison (per 1M tokens, USD)

| Provider | Model | Input (miss) | Output | Context |
|---|---|---|---|---|
| DeepSeek | v4-flash | $0.14 | $0.28 | 1M |
| OpenRouter | v4-flash | $0.14 | $0.28 | 1.05M |
| OpenRouter | v3.2 | $0.252 | $0.378 | 131K |
| WaveSpeed | V4 (unspecified tier) | $0.70 | $2.80 | 128K |
| DeepSeek | v4-pro | $1.74 | $3.48 | 1M |
| OpenRouter | v4-pro | $1.74 | $3.48 | 1.05M |

### V4-Flash vs V3.2 (generational delta)

At OpenRouter pricing, V4-Flash is **cheaper than the prior V3.2** despite offering ~8× the context window:

| Dimension | v3.2 | v4-flash | Change |
|---|---|---|---|
| Input / 1M | $0.252 | $0.14 | −44% |
| Output / 1M | $0.378 | $0.28 | −26% |
| Context | 131K | 1.05M | +8× |

## Visualisations

### Blended cost (1M input + 1M output)

![Blended cost](charts/blended_cost.png)

### Input vs output pricing per model

![Pricing bars](charts/pricing_bars.png)

### Price positioning (log-log; bubble = context window)

![Price scatter](charts/pricing_scatter.png)

### Generational delta — DeepSeek V3.2 → V4-Flash

![Generational delta](charts/generational_delta.png)

## Cross-Vendor Comparison (OpenRouter, 24 Apr 2026)

Live pricing pulled from OpenRouter on the snapshot date, sorted by input price.

| Model | Context | Input / 1M | Output / 1M |
|---|---:|---:|---:|
| `deepseek/deepseek-v4-flash` | 1.05M | $0.140 | $0.280 |
| `google/gemini-3.1-flash-lite-preview` | 1.05M | $0.250 | $1.500 |
| `deepseek/deepseek-v3.2` | 131K | $0.252 | $0.378 |
| `google/gemini-3-flash-preview` | 1.05M | $0.500 | $3.000 |
| `moonshotai/kimi-k2-thinking` | 262K | $0.600 | $2.500 |
| `moonshotai/kimi-k2.6` | 256K | $0.745 | $4.655 |
| `z-ai/glm-5.1` | 203K | $1.050 | $3.500 |
| `z-ai/glm-5-turbo` | 203K | $1.200 | $4.000 |
| `deepseek/deepseek-v4-pro` | 1.05M | $1.740 | $3.480 |
| `google/gemini-3.1-pro-preview` | 1.05M | $2.000 | $12.000 |
| `anthropic/claude-sonnet-4.6` | 1M | $3.000 | $15.000 |
| `anthropic/claude-opus-4.7` | 1M | $5.000 | $25.000 |

### Frontier-tier comparison (v4-pro's peer group)

| Model | Input / 1M | Output / 1M | vs v4-pro input | vs v4-pro output |
|---|---:|---:|---:|---:|
| `deepseek/deepseek-v4-pro` | $1.74 | $3.48 | — | — |
| `z-ai/glm-5.1` | $1.05 | $3.50 | −40% | +1% |
| `z-ai/glm-5-turbo` | $1.20 | $4.00 | −31% | +15% |
| `google/gemini-3.1-pro-preview` | $2.00 | $12.00 | +15% | +245% |
| `anthropic/claude-sonnet-4.6` | $3.00 | $15.00 | +72% | +331% |
| `anthropic/claude-opus-4.7` | $5.00 | $25.00 | +187% | +618% |

### Budget-tier comparison (v4-flash's peer group)

| Model | Input / 1M | Output / 1M | vs v4-flash input | vs v4-flash output |
|---|---:|---:|---:|---:|
| `deepseek/deepseek-v4-flash` | $0.140 | $0.28 | — | — |
| `google/gemini-3.1-flash-lite-preview` | $0.250 | $1.50 | +79% | +436% |
| `deepseek/deepseek-v3.2` | $0.252 | $0.378 | +80% | +35% |
| `google/gemini-3-flash-preview` | $0.500 | $3.00 | +257% | +971% |
| `moonshotai/kimi-k2-thinking` | $0.600 | $2.50 | +329% | +793% |
| `moonshotai/kimi-k2.6` | $0.745 | $4.655 | +432% | +1562% |

### Takeaways

- **DeepSeek V4-Flash is the cheapest model in the surveyed set** on both input and output, undercutting even its own prior-gen V3.2.
- **V4-Pro is priced aggressively against the frontier**: it beats GPT-class pricing from Google/Anthropic by a wide margin on output tokens, while still sitting slightly above the Z.AI GLM-5 family.
- **Claude Opus 4.7 remains the pricing ceiling** — ~35× the input cost and ~89× the output cost of V4-Flash.
- Context windows have converged at the top end: DeepSeek, Google, and Anthropic all advertise 1M+ tokens; the Moonshot and Z.AI offerings trail at ~200–260K.

Notes:

- DeepSeek's first-party pricing offers a **cache-hit** discount (~10x cheaper input) not reflected in reseller listings.
- OpenRouter mirrors DeepSeek's cache-miss pricing at parity, with a slightly larger advertised context window (1.05M vs 1M).
- WaveSpeed's V4 tier is ambiguous (no pro/flash split) and has a much shorter 128K context; its pricing sits between flash and pro.

## Caveats

- Snapshot date: **24 April 2026**.
- Not all providers are surveyed (e.g. Together, Fireworks, Novita, DeepInfra not included).
- Currency is USD as listed; local tax/FX not applied.
- Rate limits, throughput tiers, and fine-print terms (e.g. data retention) are **not** captured here.
