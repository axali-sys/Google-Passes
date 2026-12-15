# Google Passes — Architecture

## Boundaries
Google Passes owns pass design, issuer workflows, pass records, lifecycle operations, and analytics. Google Wallet is an external destination/platform for supported pass objects.

## Core modules
- Web client: dashboard, pass studio, templates, issuer console, pass registry.
- API: authentication, authorization, validation, pass lifecycle, audit logging.
- Persistence: tenants, users, issuers, templates, pass records, update history.
- Wallet adapter: server-only integration with Google Wallet REST API.
- Observability: structured logs, operational metrics, and security events.

## Data separation
Use tenant-scoped records and server-enforced authorization. A user may access only issuers and passes explicitly assigned to their tenant and role. Do not trust tenant IDs supplied by the browser without checking membership.

## Google Wallet model
Map reusable pass definitions to Wallet classes and individual issued passes to Wallet objects. Store only non-secret identifiers and operational state. Sign Add to Google Wallet JWTs server-side.

## Initial mode
Mock/demo adapter only. The UI must label demo records and must not claim that a pass has been issued to Google Wallet unless the API confirms it.

## Security
Secrets remain server-side. Validate input, rate-limit issuance and update endpoints, audit privileged actions, and provide revocation/suspension workflows where supported. Never store payment card credentials.
