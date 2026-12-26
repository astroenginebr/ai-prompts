# Split sales with partners

```text
Add Astro Engine payment splits to this application after reading https://astroengine.com.br/docs/llms-full.txt and the current OpenAPI contract.

Call GET /developer/v1/split-gateways first and use only gateways with supported true. Respect productionEnabled: if it is false, build and test in sandbox and tell me real sales with a split will be refused for now.

Keep every call on the server with an API key that has splits.read and splits.write. Represent money as integer minor units and percentages as integer basis points; never use floating point. Send Idempotency-Key when creating recipients and rules.

Store only the Astro recipient ID and the gateway account identifier the recipient gave us. Never collect bank details or identity documents, and never invent an account identifier. Do not add the seller as a recipient: the seller keeps whatever is not assigned.

Simulate with POST /developer/v1/split-simulations before creating or changing a rule, and show who receives how much. Label the values as an estimate when estimated is true. Require an explicit confirmation before applying a rule.

Treat an approved payment and a completed split as different states. Grant access on payment.approved. Report payouts to partners only on split.confirmed, and handle split.failed and split.reversed. Validate and deduplicate every signed webhook.

Handle SPLIT_* errors by code. Never retry a refused sale by removing or reducing someone's share. Add focused tests for the amounts, the confirmation step and the webhook handlers.
```
