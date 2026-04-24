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

## Normalised Comparison (per 1M tokens, USD)

| Provider | Model | Input (miss) | Output | Context |
|---|---|---|---|---|
| DeepSeek | v4-flash | $0.14 | $0.28 | 1M |
| OpenRouter | v4-flash | $0.14 | $0.28 | 1.05M |
| DeepSeek | v4-pro | $1.74 | $3.48 | 1M |
| OpenRouter | v4-pro | $1.74 | $3.48 | 1.05M |
| WaveSpeed | V4 (unspecified tier) | $0.70 | $2.80 | 128K |

Notes:

- DeepSeek's first-party pricing offers a **cache-hit** discount (~10x cheaper input) not reflected in reseller listings.
- OpenRouter mirrors DeepSeek's cache-miss pricing at parity, with a slightly larger advertised context window (1.05M vs 1M).
- WaveSpeed's V4 tier is ambiguous (no pro/flash split) and has a much shorter 128K context; its pricing sits between flash and pro.

## Caveats

- Snapshot date: **24 April 2026**.
- Not all providers are surveyed (e.g. Together, Fireworks, Novita, DeepInfra not included).
- Currency is USD as listed; local tax/FX not applied.
- Rate limits, throughput tiers, and fine-print terms (e.g. data retention) are **not** captured here.
