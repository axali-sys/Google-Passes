# Google Passes

An independent application for designing, issuing, and managing digital passes that can be saved to Google Wallet.

> Google Passes is an independent third-party project. It is not owned, operated, or endorsed by Google. Google Wallet is a Google product and its trademarks belong to Google.

## Product scope
- Loyalty and rewards passes
- Membership passes
- Gift cards
- Coupons and offers
- Generic access passes
- Issuer and template management
- Pass lifecycle and update management
- Analytics and audit history

## Development status
**Foundation / planning stage.** No production Google Wallet issuer connection is configured. Any initial UI or records must be treated as demo data until real integration credentials and issuer approval are configured.

## Security rules
- Never commit service-account JSON, private keys, JWT signing secrets, access tokens, or production credentials.
- Keep signing and Google Wallet API calls on the server.
- Enforce tenant and issuer authorization on every protected operation.
- Use test/demo data until issuer setup and security review are complete.

## Planned stack
React + TypeScript frontend; server-side TypeScript API; PostgreSQL/Supabase as a separately configured backend; Google Wallet REST API integration.

## Local development
Implementation instructions will be added with the application scaffold. Do not assume environment variables or credentials exist.

## Milestones
1. Responsive dashboard and pass studio using mock data.
2. Data model, authentication, issuer isolation, and audit events.
3. Secure Google Wallet adapter and test issuer integration.
4. End-to-end tests, security review, and production readiness.
