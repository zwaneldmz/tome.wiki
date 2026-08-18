# Provider registry

The built-in assistant providers. Model ids can change — verify against the
provider's current docs.

| Provider | Key env var | Wire |
|---|---|---|
| Kimi (Moonshot) | `MOONSHOT_API_KEY` | OpenAI |
| GLM (Zhipu) | `ZHIPU_API_KEY` | OpenAI |
| Claude (Anthropic) | `ANTHROPIC_API_KEY` | Anthropic |
| DeepSeek | `DEEPSEEK_API_KEY` | OpenAI |
| Requesty | `REQUESTY_API_KEY` | Anthropic (routes Claude) |
| Custom | — | OpenAI or Anthropic |

See [[Setting up an assistant provider|Setting-up-an-assistant-provider]] for
how to wire them up.
