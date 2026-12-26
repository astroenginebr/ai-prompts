# Astro Engine AI integration prompts

Production-minded prompts for adding Astro Engine payments and subscriptions to an existing SaaS with Lovable, Bolt, Cursor, Claude Code, Antigravity, Codex, or another coding agent.

These prompts deliberately tell the agent to read the current contract before changing code:

- [Documentation](https://astroengine.com.br/docs/)
- [Full AI context](https://astroengine.com.br/docs/llms-full.txt)
- [OpenAPI contract](https://astroengine.com.br/docs/openapi.json)

## Prefer an agent connection? Use MCP

If your AI tool supports remote MCP servers, connect it to `https://api.astroengine.com.br/mcp` instead of copying prompts. The agent signs in with OAuth, reads your Astro account, creates products, plans and prices, builds the checkout, requests publication (you approve it) and guides the app integration. Validated with Lovable and ChatGPT; see the [agent plugin](https://github.com/astroenginebr/astro-engine) and the [MCP guide](https://astroengine.com.br/docs/desenvolvedores/agentes-mcp/).

## Choose a prompt

| Goal | Prompt |
| --- | --- |
| Add a secure hosted checkout to an existing SaaS | [`prompts/shared/add-payments.md`](prompts/shared/add-payments.md) |
| Embed checkout inside an app | [`prompts/shared/embedded-checkout.md`](prompts/shared/embedded-checkout.md) |
| Accept Pix and cards when supported by the configured provider | [`prompts/shared/pix-and-card.md`](prompts/shared/pix-and-card.md) |
| Add subscription lifecycle and access control | [`prompts/shared/subscriptions.md`](prompts/shared/subscriptions.md) |
| Split sales with partners and co-producers | [`prompts/shared/payment-splits.md`](prompts/shared/payment-splits.md) |
| Implement and validate webhooks | [`prompts/shared/webhooks.md`](prompts/shared/webhooks.md) |
| Integrate through the developer API | [`prompts/shared/api-integration.md`](prompts/shared/api-integration.md) |

Tool-specific entry points add instructions for the environment in which the agent runs. Start with the matching file under [`prompts/`](prompts/), then point it at the shared prompt for your use case.

## Before you run a prompt

In Astro Engine, publish a checkout, identify its slug and price ID, create a least-privilege API key, register your HTTPS webhook URL, and store the API key and signing secret in your backend's secret manager. Never paste real secrets into an AI chat.

Review generated code before deployment. In particular, confirm that it preserves the raw webhook body, validates `Astro-Signature` in constant time, rejects stale timestamps, deduplicates `Astro-Event-Id`, and never grants production access for `livemode: false` events.

Astro Engine does not add a percentage-based fee to each transaction. Connected payment providers still charge their own processing fees.

## Languages

English is the canonical version. See [README.pt-BR.md](README.pt-BR.md) for a Portuguese guide.

