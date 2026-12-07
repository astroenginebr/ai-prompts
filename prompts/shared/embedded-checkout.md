# Embed Astro checkout inside a SaaS

```text
Add Astro Engine's embedded checkout to this app.

First read https://astroengine.com.br/docs/llms-full.txt and verify every request against https://astroengine.com.br/docs/openapi.json.

- Keep ASTRO_API_KEY server-only.
- Create POST /developer/v1/checkout-sessions from the authenticated backend with uiMode "embedded", the published checkout slug, [{ priceId, quantity: 1 }], the user's immutable ID as externalReference, and an allowed returnUrl when needed.
- Return only the session data required by the browser, including clientSecret. Never log clientSecret.
- Mount the official Astro.js embedded component from https://checkout.astroengine.com.br/v1/astro.js, or use the documented React entry point only if it is available in this project's package registry.
- Handle ready, pending, success, failed, retry, redirect, and error as UI states. Browser success must not grant product access.
- Implement the signed server webhook as the source of truth for access.
- Document the exact app origin that must be added under Developers -> App domains.
- Add cleanup/unmount behavior, accessible loading/error states, and tests around the server boundary.

Do not create a fake SDK, fake payment form, or undocumented endpoint.
```

