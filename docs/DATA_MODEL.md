# Google Passes — Backend Data Model (Draft)

Status: design only. No database has been provisioned and no data is being stored.

## Product boundary

Google Passes is an independent pass-management application. It is not an official Google product. Google Wallet is a destination for compatible passes, not this application's identity or database.

## Core records

- **profiles** — authenticated account profile; role is assigned by trusted server-side administration, never by editable user metadata.
- **organizations** — issuer or business account; owned by an authenticated user or managed through explicit organization membership.
- **organization_members** — membership linking users to organizations with roles: owner, admin, editor, viewer.
- **pass_templates** — reusable pass design and field definitions; belongs to one organization.
- **passes** — an individual pass record issued from a template; contains a status and a reference to its holder, but avoids unnecessary personal data.
- **loyalty_accounts** — optional account associated with a loyalty pass.
- **loyalty_transactions** — append-only record of points earned, redeemed, or adjusted; every adjustment records actor and reason.
- **wallet_links** — provider-specific issuance references and lifecycle state. Store opaque provider identifiers only; never store signing keys or service-account credentials here.
- **audit_events** — security-relevant actions with actor, organization, target, and timestamp.

## Relationships

- One profile can belong to multiple organizations.
- An organization has many members, templates, and passes.
- A template can be used to issue many passes.
- A pass may have one holder and one or more provider wallet links.
- A loyalty account may have many immutable transactions.

## Security and privacy rules

1. Every organization-owned record must be scoped through verified organization membership.
2. Enable row-level security on every exposed table before granting client access.
3. Do not use user-editable profile metadata for role or ownership decisions.
4. Enforce owner/admin permissions for member management and template publishing.
5. Keep provider credentials, signing keys, and privileged API secrets server-side only.
6. Collect only fields needed to create and validate the pass; define retention and deletion rules before launch.
7. Record sensitive administrative actions in an audit trail.
8. Treat wallet issuance as disabled until issuer approval, credentials, and end-to-end verification are complete.

## Initial status values

- Template: draft, published, archived.
- Pass: draft, active, suspended, expired, revoked.
- Wallet link: not_requested, pending, active, failed, revoked.

## Not in the starter scope

Live loyalty settlement, payments, identity verification, marketing automation, and real Google Wallet issuance. These require separate product and security decisions.
