# Google Passes — API Contract (Draft)

Status: proposed interface only. No backend endpoints are deployed.

All endpoints require an authenticated session unless explicitly marked otherwise. Organization access is checked on the server for every request; client-supplied organization IDs are not proof of access.

## Proposed endpoints

| Method | Route | Purpose |
|---|---|---|
| GET | /api/me | Return current profile and permitted organizations |
| GET | /api/organizations/:organizationId | Read an organization the caller belongs to |
| POST | /api/organizations | Create an organization for the authenticated caller |
| GET | /api/organizations/:organizationId/templates | List templates |
| POST | /api/organizations/:organizationId/templates | Create a draft template |
| PATCH | /api/templates/:templateId | Update an authorized draft template |
| POST | /api/templates/:templateId/publish | Publish after server-side validation |
| GET | /api/organizations/:organizationId/passes | Search and list passes |
| POST | /api/organizations/:organizationId/passes | Create a pass in draft state |
| POST | /api/passes/:passId/activate | Activate an authorized pass |
| POST | /api/passes/:passId/suspend | Suspend an authorized pass |
| POST | /api/passes/:passId/revoke | Revoke an authorized pass |
| GET | /api/passes/:passId | Read a pass if the caller has permission |
| GET | /api/passes/:passId/wallet-status | Read provider-link status without exposing secrets |

## API conventions

- Use JSON request and response bodies.
- Validate all input on the server; reject unknown or invalid fields.
- Use stable opaque IDs; do not expose sequential database identifiers.
- Return 401 for unauthenticated requests, 403 for insufficient permissions, 404 for inaccessible or missing resources, 409 for state conflicts, and 422 for invalid input.
- Apply pagination and bounded search limits to collection routes.
- Use idempotency keys for operations that may be retried.
- Write audit events for publish, activate, suspend, revoke, membership, and credential changes.
- Never return private keys, service-account JSON, access tokens, or privileged database credentials.

## Wallet provider boundary

The application backend will own any future provider integration. The browser must never sign passes or hold issuer credentials. Wallet issuance stays disabled until issuer eligibility, provider configuration, and an end-to-end test are confirmed.
