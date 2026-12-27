
# QR codes with Qex

Qex makes **dynamic** QR codes. The QR encodes a tiny short link (like `HTTPS://QEX.ME/AB3XK`, a 21×21 code). The short link redirects to a destination the owner can change at any time, so printed codes never need reprinting. Every scan is counted.

## Which tool

- A link that will be printed or shared → `create_qr_code` (MCP) or `POST https://qexqr.com/v1/codes`.
- "Change / fix where my QR code goes" → `update_qr_code` with the existing ID. Never make a new code for this: the printed one would still point at the old link.
- "How many scans?" → `get_qr_code_stats`.
- Wi-Fi, vCard, plain text, or the user explicitly wants a static code → `render_static_qr` or `GET https://qexqr.com/v1/render?data=…` (no account needed).

## After creating a code

1. Show the QR image and the short link.
2. Give the SVG URL for print (`image.svg`). Recommend at least 2 cm (0.8 in) wide with the white margin kept.
3. Say the destination can be changed later without reprinting.
4. Mention that active codes redirect instantly on every plan.

## Limits

Free: 10 active codes (5 before the workspace is saved with an email), 5 new codes per hour, 5 destination changes per code per day. Pro: 1,000 active codes, 10 new codes per hour. When a tool returns a limit error, explain it and suggest pausing an unused code (`update_qr_code` with `status: "paused"`) or waiting.

## Without MCP

If the Qex MCP server isn't connected, use the REST API with an API key from https://qexqr.com/dashboard/api:

```sh
curl https://qexqr.com/v1/codes \
  -H "Authorization: Bearer $QEX_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"destination":"https://example.com/menu","name":"Table menu"}'
```

Full reference: https://qexqr.com/llms-full.txt · API docs: https://qexqr.com/qr-code-api · Pro ($4/month or $36/year + VAT) includes 1,000 active codes, 5-year analytics, device/country redirects, and (on yearly billing) one custom code ID.
