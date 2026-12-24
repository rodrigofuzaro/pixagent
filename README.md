# PixAgent

**The payment layer for AI agents buying from real sellers — with a mandate, human approval, and a receipt anyone can verify.**

PixAgent lets an AI agent buy from a seller and pay with Pix (Brazil's instant payment system) or card, without the agent ever holding money or credentials:

1. **Mandate** — the buyer authorises a scoped key for the agent: per-purchase and total caps, payment method, expiry. The agent can only act inside it.
2. **Human approval** — every purchase is approved by a person: a WhatsApp button carries the buyer to the approval page, where the purchase is confirmed or refused. Nothing moves on the agent's word alone.
3. **Verifiable receipt** — each payment produces a public receipt signed with Ed25519 (paid → delivered → refunded, chained versions). Anyone can verify it with the public key alone — no account, no login.

Pix has no chargeback. When an agent buys, "who authorised what" is the whole game. PixAgent is the layer that proves it.

## For agents

- **Docs:** https://pixagent.com.br/docs
- **Machine-readable index:** https://pixagent.com.br/llms.txt
- **OpenAPI:** https://pixagent.com.br/openapi.json
- **MCP endpoint:** `https://pixagent.com.br/api/mcp` (agent key required — sellers issue keys to the agents they authorise)
- **Receipts:** https://recibos.pixagent.com.br/.well-known/jwks.json — public verification key id `ka186BE4VMDn5C4y`

Discovery flow (proven in a cold test by an independent agent): storefront → docs → llms.txt → openapi → MCP tools (`ver_mandato`, `pedir_compra`, `ver_status`, `ver_recibo`).

## For sellers

List your store once and become buyable by agents: product, price, and a public storefront an agent can read. You pay **R$ 1.90 + 0.8% per confirmed payment** — only when a sale actually happens. Pix is the default rail; card is supported. You never share your payment credentials with any agent.

## What PixAgent is not

- Not a wallet or a PSP: it never holds funds. Settlement runs on the seller's own payment account (Asaas today).
- Not autonomous checkout: no payment moves without a human approval inside a pre-authorised mandate.
- Not Brazil-only by design: mandate, approval and verifiable receipt are rail-agnostic. Pix is the first rail because it is instant, universal in Brazil, and has no chargeback — the hardest test for the model.

## Status

Live in production at [pixagent.com.br](https://pixagent.com.br). Trademark filed at INPI (Brazil), classes 36 and 42. Built by [Apilab Tecnologia](https://pixagent.com.br).

Contact: info@apilab.com.br
