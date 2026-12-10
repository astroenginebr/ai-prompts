# Prompts de integração do Astro Engine

Use os prompts em [`prompts/`](prompts/) para orientar Lovable, Bolt, Cursor, Claude Code, Antigravity, Codex ou outro agente a integrar pagamentos e assinaturas ao seu SaaS.

Antes de executar, publique um checkout, obtenha o slug e o `priceId`, crie uma chave com privilégios mínimos, cadastre o webhook HTTPS e guarde a chave e o segredo apenas no backend. Nunca cole segredos reais no chat.

O agente deve consultar a [documentação](https://astroengine.com.br/docs/), o [contexto completo para IA](https://astroengine.com.br/docs/llms-full.txt) e o [OpenAPI](https://astroengine.com.br/docs/openapi.json). Revise especialmente assinatura HMAC, corpo bruto, deduplicação e `livemode` antes de publicar.


## Prefere conectar o agente? Use o MCP

Se a sua ferramenta de IA aceita servidores MCP remotos, conecte-a a `https://api.astroengine.com.br/mcp` em vez de copiar prompts. O agente entra com OAuth, lê a sua conta do Astro, cria produtos, planos e preços, monta o checkout, pede a publicação (você aprova) e orienta a integração do app. Validado com Lovable e ChatGPT; veja o [plugin para agentes](https://github.com/astroenginebr/astro-engine) e o [guia de MCP](https://astroengine.com.br/docs/desenvolvedores/agentes-mcp/).
