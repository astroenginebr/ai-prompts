# Add subscriptions and access control

```text
Integrate Astro Engine subscription lifecycle into this SaaS after reading https://astroengine.com.br/docs/llms-full.txt and the current OpenAPI contract.

Use an existing recurring price from Astro and create the checkout session from the server. Link it to the authenticated user through externalReference. Persist Astro subscription IDs separately from local plan/access state.

Validate and deduplicate signed webhooks. Make transitions idempotent. Grant access for verified production subscription.activated and subscription.renewed events; apply the product's documented grace-period policy for subscription.past_due and invoice.payment_failed; remove access for subscription.canceled; and never grant real access for livemode false.

Add a server-only cancellation action using POST /developer/v1/subscriptions/:id/cancel with {"atPeriodEnd": true}. Authorize that the current user owns the local subscription before calling Astro. Show the returned state without predicting a cancellation date that is not in the response.

Add database migrations only if required by the existing data model, concurrency-safe event deduplication, focused tests, and operational documentation. Do not invent pause, proration, upgrade, or portal operations not present in the current public contract.
```

