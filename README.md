# Qex — Gemini CLI Extension

Create and manage **free dynamic QR codes** directly from Gemini CLI via the [Qex](https://qexqr.com) remote MCP server (`https://qexqr.com/mcp`).

- **Dynamic QR codes:** Create short `qex.me/<ID>` links (`21×21` Version 1 grid), update destinations after printing without reprinting, pause/resume codes, and read scan analytics.
- **Ephemeral QR codes:** Create temporary codes (`expiresIn`, 5 minutes to 7 days) that automatically return HTTP 410 Gone after expiry.
- **Static QR images:** Render Wi-Fi, vCard, or plain-text QR images (`render_static_qr` / `GET https://qexqr.com/v1/render`) without an account.

## Install

```sh
gemini extensions install https://github.com/BiciP/qex-gemini-extension
```

## Links

- Setup guide & tools: [qexqr.com/ai](https://qexqr.com/ai)
- REST API & static renderer: [qexqr.com/qr-code-api](https://qexqr.com/qr-code-api)
- LLM reference: [qexqr.com/llms-full.txt](https://qexqr.com/llms-full.txt)
- Pricing & limits: [qexqr.com/pricing](https://qexqr.com/pricing)
