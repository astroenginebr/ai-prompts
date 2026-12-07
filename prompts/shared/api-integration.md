# Integrate with the Astro developer API

```text
Build the requested Astro Engine integration against the current contract at https://astroengine.com.br/docs/openapi.json.

Generate or write a small server-only client that:
- takes the API base URL and x-api-key from environment variables;
- validates required configuration at startup;
- sets accept: application/json and content-type only when a body exists;
- handles the Astro data envelope and Problem Details errors, preserving requestId for support;
- never retries non-idempotent requests automatically;
- has explicit timeouts and redacted structured logs;
- exposes only the operations actually needed by this application.

Write contract-focused tests with mocked HTTP responses. Do not copy the entire private Astro API, assume a response shape hidden behind a generic OpenAPI schema, or add undocumented methods.
```

