# Implement secure Astro webhooks

```text
Implement an Astro Engine webhook endpoint in this repository using its native server framework.

Contract:
- Read the raw request body before JSON parsing.
- Read Astro-Timestamp, Astro-Signature, Astro-Event-Id, and Astro-Event-Type.
- Compute lowercase hexadecimal HMAC-SHA256(secret, `${timestamp}.${rawBody}`).
- Compare fixed-length signature buffers in constant time.
- Reject missing, malformed, invalid, or stale timestamps before processing. Use a documented tolerance and explain it.
- Parse JSON only after verification.
- Deduplicate Astro-Event-Id in durable storage with a unique constraint, and make domain updates idempotent.
- Return 2xx for a valid event already processed.
- Never log the signing secret, API key, raw personal data, or full signature.
- Do not grant production access when payload.livemode is false.

Use only event names and payload fields in https://astroengine.com.br/docs/llms-full.txt. Add tests with exact raw bytes for valid, invalid, stale, malformed, duplicate, and test-mode deliveries. Explain any framework setting required to preserve the raw body.
```

