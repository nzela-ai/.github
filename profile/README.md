# Nzela AI

Applied artificial intelligence, domain-specific model training and fine-tuning, autonomous enterprise agentic systems, and unified developer inference infrastructure.

- **Corporate & Enterprise AI**: [nzela.ai](https://nzela.ai)
- **Developer Platform & Console**: [nzela.dev](https://nzela.dev)
- **API & Multimodal Documentation**: [nzela.dev/docs](https://nzela.dev/docs)
- **Live 350+ Models Catalog**: [nzela.dev/explore](https://nzela.dev/explore)
- **Nzela Code (Desktop Studio & Rust CLI)**: [code.nzela.dev](https://code.nzela.dev)
- **LinkedIn**: [Nzela AI](https://www.linkedin.com/company/nzela-dev/)

## Quickstart (`https://api.nzela.dev/v1`)

Nzela Platform is drop-in compatible with the OpenAI SDK (`/v1/chat/completions`, `/v1/responses`, `/v1/embeddings`), the native Anthropic SDK (`/v1/messages`), Vercel AI SDK, Claude Code, OpenAI Codex CLI, Cline, Roo Code, Cursor, Continue.dev, Aider, and Zed, with prepaid Mobile Money (`XOF`, `XAF`, `KES`) and Visa/Mastercard billing.

```bash
curl https://api.nzela.dev/v1/chat/completions \
  -H "Authorization: Bearer $NZELA_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "anthropic/claude-sonnet-4.5",
    "messages": [{"role": "user", "content": "Hello from Nzela AI"}]
  }'
```

## Public Repositories

- **[nzela-ai/nzela-code](https://github.com/nzela-ai/nzela-code)**: Autonomous multi-file software engineering agent (Desktop Studio + native Rust TUI).
- **[nzela-ai/nzela-examples](https://github.com/nzela-ai/nzela-examples)**: Ready-to-run TypeScript, Python, Anthropic SDK, Vercel AI SDK, Prompt Caching, Multimodal Image Generation, and Coding Agent configurations.
