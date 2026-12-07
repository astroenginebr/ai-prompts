# Prompts de integração do Astro Engine

Use os prompts em [`prompts/`](prompts/) para orientar Lovable, Bolt, Cursor, Claude Code, Antigravity, Codex ou outro agente a integrar pagamentos e assinaturas ao seu SaaS.

Antes de executar, publique um checkout, obtenha o slug e o `priceId`, crie uma chave com privilégios mínimos, cadastre o webhook HTTPS e guarde a chave e o segredo apenas no backend. Nunca cole segredos reais no chat.

O agente deve consultar a [documentação](https://astroengine.com.br/docs/), o [contexto completo para IA](https://astroengine.com.br/docs/llms-full.txt) e o [OpenAPI](https://astroengine.com.br/docs/openapi.json). Revise especialmente assinatura HMAC, corpo bruto, deduplicação e `livemode` antes de publicar.

