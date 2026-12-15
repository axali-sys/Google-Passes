# Google Passes — Firestore Design

Design-only document. This file does not create a Firebase project, database, indexes, or billing resources.

## Database boundary

Use the dedicated `google-passes-dev` Firebase/Google Cloud project only. Do not share collections or service identities with Google Tickets. The two products may use the same approved Wallet issuer identity, but their operational data remains separate.

## Collections

- `profiles/{uid}`: display name, email snapshot if needed, createdAt, updatedAt. Never trust profile fields for authorization.
- `organizations/{orgId}`: displayName, ownerUid, status, createdAt, updatedAt.
- `organizations/{orgId}/members/{uid}`: role (owner/admin/editor/viewer), status, createdAt.
- `organizations/{orgId}/passTemplates/{templateId}`: templateType, programName, issuerDisplayName, visual fields, lifecycle status, createdBy, timestamps.
- `organizations/{orgId}/passes/{passId}`: templateId, holder reference/minimal holder data, status, opaque walletObjectSuffix, createdAt, updatedAt.
- `organizations/{orgId}/loyaltyAccounts/{accountId}`: passId, accountReference, pointsBalance, status.
- `organizations/{orgId}/loyaltyTransactions/{transactionId}`: accountId, delta, reason, actorUid, createdAt. Append-only; do not overwrite history.
- `organizations/{orgId}/walletLinks/{linkId}`: passId, provider, providerObjectId, state, lastErrorCode, timestamps. Never store signing keys or credentials.
- `organizations/{orgId}/auditEvents/{eventId}`: actorUid, action, targetType, targetId, createdAt, minimal metadata.

## Access model

The backend must verify Firebase ID tokens and check organization membership on every operation. Roles are owner, admin, editor, viewer. Member management is owner/admin only; template editing is owner/admin/editor; viewing is available to all active members. The current API scaffold is owner-UID allowlist only and must not be represented as full organization authorization.

## Data integrity

Use server timestamps. Generate opaque IDs server-side. Apply idempotency keys to point adjustments and pass creation. Write loyalty transactions and balance updates in one Firestore transaction. Enforce allowed status transitions in server code. Avoid storing full payment data, government identifiers, or unnecessary personal information.

## Client rules

The initial client security posture is deny-all. All database access must go through the authenticated backend until granular organization membership rules have been independently reviewed. Firebase Admin SDK calls bypass Firestore Security Rules, so backend authorization is mandatory.

## Before enabling

Confirm Firebase is enabled in this project, choose an available region, review pricing/free quotas, create the database only with owner approval, deploy reviewed rules and indexes, configure application default credentials, and test cross-organization access denial. No such resources are created by this design document.
