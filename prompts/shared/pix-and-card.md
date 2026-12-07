# Add Pix and card payments

```text
Add Pix and card payment choices through Astro Engine to this existing checkout flow.

Read https://astroengine.com.br/docs/llms-full.txt and https://astroengine.com.br/docs/openapi.json first. Inspect the checkout manifest at runtime and show only methods returned for the merchant's configured provider. Do not promise that every provider supports both methods.

Prefer Astro's embedded payment component. If this repository explicitly requires headless mode, use uiMode "custom", read paymentOptions from the documented session checkout response, and implement the provider's documented browser-side tokenization for cards. PAN and CVV must never reach this app's server or Astro's API.

Keep Astro API credentials server-only, use externalReference for the authenticated user, treat Pix as pending until a verified payment.approved webhook arrives, display only the documented Pix artifacts, and use the signed webhook as the source of truth. Add tests for pending Pix, approved payment, declined card, unavailable methods, duplicate webhooks, and test-mode events.

Do not invent payment methods, tokenization fields, or provider capabilities.
```

