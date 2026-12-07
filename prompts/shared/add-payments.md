# Add Astro Engine payments to an existing SaaS

```text
Integrate Astro Engine into this existing application. Preserve its framework, authentication, database conventions, UI system, and deployment model.

Read before writing code:
- https://astroengine.com.br/docs/llms-full.txt
- https://astroengine.com.br/docs/openapi.json

Requirements:
1. Inspect the repository and explain the smallest safe integration plan.
2. Add ASTRO_API_URL, ASTRO_API_KEY, ASTRO_CHECKOUT_SLUG, ASTRO_PRICE_ID, and ASTRO_WEBHOOK_SECRET to the documented server-only environment variables. Never expose the API key or webhook secret to browser code.
3. Add an authenticated server route that creates a hosted session with POST /developer/v1/checkout-sessions, x-api-key, checkout, items [{ priceId, quantity: 1 }], and externalReference equal to the authenticated user's immutable ID.
4. Redirect the browser only to the `url` returned by Astro. Do not construct a payment URL yourself.
5. Add a webhook route following the official raw-body HMAC contract. Deduplicate Astro-Event-Id and make access updates idempotent.
6. Grant access only for verified, production `payment.approved` or `subscription.activated` events. Revoke or restrict it for the documented cancellation, past-due, and dispute events according to the app's existing product rules.
7. Add focused tests for secret isolation, checkout request shape, invalid signatures, duplicate events, test-mode events, and access transitions.
8. Update the README with local setup and an end-to-end test checklist.

Use only operations, fields, and events present in the current documentation. If the contract or repository does not answer a required question, stop and ask instead of inventing behavior.
```

