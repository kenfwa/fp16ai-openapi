# fp16ai-openapi

OpenAPI 3.1 specification and APIs.json for the WUXIAN AI (fp16ai) OpenAI-compatible API.

- API base: `https://www.fp16ai.com/v1`
- Docs: https://www.fp16ai.com/docs/
- Pricing: https://www.fp16ai.com/pricing.html
- Console: https://www.fp16ai.com/login

## Files

- [`openapi.yaml`](openapi.yaml) — OpenAPI 3.1.0 spec for `POST /v1/chat/completions`
- [`apis.json`](apis.json) — APIs.json index
- [`LICENSE`](LICENSE) — MIT

## Models (snapshot, CNY per 1M tokens)

| Model | Model ID | Input | Output | Cached input |
|---|---|---:|---:|---:|
| DeepSeek V4.1 1214 (stable) | `deepseek-v4.1-flash-1214-cyber` | 0.75 | 2.50 | 0.18 |
| DeepSeek V4.1 1214 (low-price promo) | `deepseek-v4.1-flash-1214-cyber2` | 0.70 | 2.80 | 0.014 |
| DeepSeek V4.1 1214 (budget 900K) | `deepseek-v4.1-flash-1214-un` | from 0.56 | from 2.66 | 0.189 |
| GLM 5.4 | `glm-5.4-cyber` | 8.8 | 28.6 | 2.09 |
| GLM 5.3 | `glm-5.3-cyber` | 8.8 | 22 | 2.2 |
| GLM 5.3 Flash | `glm-5.3-flash-cyber` | 1.32 | 4.4 | 0.44 |
| Kimi 3.1 Pro | `kimi-k3.1-pro-ad` | 24.2 | 44 | 4.543 |

Prices are a snapshot; see the pricing page and model plaza for live prices, peak-hour pricing and group availability. ZRD: prompts and outputs are not stored; see the data processing page.

## Quick example

```bash
curl https://www.fp16ai.com/v1/chat/completions \
  -H "Authorization: Bearer $FP16AI_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "deepseek-v4.1-flash-1214-cyber",
    "messages": [{"role": "user", "content": "Hello"}],
    "stream": false
  }'
```

## Validate

```bash
npx @redocly/cli lint openapi.yaml
```

## License

MIT
