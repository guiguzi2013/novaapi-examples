# NovaAPI agent examples

Reproducible configuration snippets for the NovaAPI endpoint. NovaAPI is a gateway that serves Chinese frontier models (DeepSeek, GLM, Kimi, Qwen, MiniMax) through one OpenAI-compatible endpoint and an Anthropic-format endpoint.

- Product: https://novaapi.lbase.com/
- Docs: https://novaapi.lbase.com/docs.html
- Models and pricing: https://novaapi.lbase.com/models.html
- OpenAI format base URL: `https://api.lbase.com/v1`
- Anthropic format base URL: `https://api.lbase.com` (the client appends `/v1/messages`)
- Model names are exact strings and case-sensitive. Use `GET /v1/models` with your key to see what your group can call.

These are configuration examples, not a benchmark. No latency or uptime claim is made here.

## 1. OpenAI SDK (Python)

```python
from openai import OpenAI

client = OpenAI(
    api_key="sk-your-key",
    base_url="https://api.lbase.com/v1",
)

r = client.chat.completions.create(
    model="deepseek-v4-flash",
    messages=[{"role": "user", "content": "Hello"}],
    max_tokens=64,
)
print(r.choices[0].message.content)
```

## 2. Claude Code

```bash
export ANTHROPIC_BASE_URL="https://api.lbase.com"
export ANTHROPIC_AUTH_TOKEN="sk-your-key"
export ANTHROPIC_MODEL="deepseek-v4-flash"
claude
```

If the client appends `/v1/messages` itself, set the base URL to the host only. Writing the path twice is the most common cause of a 404.

## 3. Cursor / Cline / OpenCode (OpenAI-compatible)

```
base_url: https://api.lbase.com/v1
api_key:  sk-your-key
model:    deepseek-v4-flash
```

For tools that need an Anthropic-format endpoint, use `https://api.lbase.com` instead.

## 4. n8n

Create an HTTP Request node:

- Method: `POST`
- URL: `https://api.lbase.com/v1/chat/completions`
- Header `Authorization`: `Bearer sk-your-key`
- Header `Content-Type`: `application/json`
- JSON body:

```json
{"model":"deepseek-v4-flash","messages":[{"role":"user","content":"Hello"}],"max_tokens":64}
```

## 5. Curl preflight: three numbers, three layers

```bash
BASE=https://api.lbase.com
KEY=sk-your-key

curl -s -o /dev/null -w "discovery:%{http_code}\n" -H "Authorization: Bearer $KEY" "$BASE/v1/models"

curl -s -o /dev/null -w "chat:%{http_code}\n" "$BASE/v1/chat/completions" \
  -H "Authorization: Bearer $KEY" -H "Content-Type: application/json" \
  -d '{"model":"deepseek-v4-flash","messages":[{"role":"user","content":"hi"}],"max_tokens":8}'

curl -s -o /dev/null -w "messages:%{http_code}\n" "$BASE/v1/messages" \
  -H "x-api-key: $KEY" -H "anthropic-version: 2023-06-01" -H "Content-Type: application/json" \
  -d '{"model":"deepseek-v4-flash","max_tokens":8,"messages":[{"role":"user","content":"hi"}]}'
```

`discovery` tests routing and auth; `chat` tests the OpenAI path; `messages` tests whether the Anthropic format is served at all.

## Error semantics

| Status | Meaning |
|---|---|
| `401` + JSON body | Route exists, key rejected |
| `402` | Prepaid balance exhausted |
| `404` + JSON body | Model name not available to that key group |
| plain-text `404 page not found` | Wrong path or wrong HTTP method |
| `429` | Retryable with backoff |

Only `429` and `5xx` are worth retrying. `400`, `401`, `402` and `404` are deterministic.

## Identity

NovaAPI is a product of L-Base. It is not affiliated with DeepSeek, Zhipu, Moonshot, Alibaba, MiniMax, ByteDance, OpenAI or Anthropic. Model names belong to their owners. The official domain is `novaapi.lbase.com` and the API host is `api.lbase.com`.
