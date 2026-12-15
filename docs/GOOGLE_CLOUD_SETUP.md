# Google Passes — Google Cloud backend setup

Status: development source scaffold; not deployed and not connected to a live issuer.

## Intended architecture
- Cloud Run hosts the API in the separate `google-passes-dev` project.
- Firebase Authentication verifies signed-in users.
- Firestore is the planned application database (not provisioned by this repository change).
- Cloud Run service identity uses Application Default Credentials.
- Google Wallet Objects API is the pass provider.
- This application remains independent from Google Tickets.

## Issuer configuration
- Shared Google Wallet Issuer ID supplied for both independent apps: `3388000000023265040`.
- Set `GOOGLE_WALLET_ISSUER_ID` from `backend/.env.example` in the development environment.
- This identifier has been recorded from the user; issuer ownership, API authorisation, and publishing approval have not been independently verified.
- The Merchant ID is a separate identifier and must not be substituted for the Issuer ID.

## Read-only issuer verification
- The owner-authenticated API now includes `POST /api/wallet/verify-issuer`.
- When deployed with Application Default Credentials and the Wallet issuer scope, this route performs a read-only `issuer.get` request. It does not create a class, object, or save link.
- The Google Cloud service identity must also be added to the issuer's user access in Google Pay & Wallet Console with the appropriate Developer access. Merely enabling the API in the Cloud project is not sufficient.
- A successful issuer lookup confirms API reachability for that identity; it does not confirm public publishing approval.

## Required configuration before enabling issuance
1. Verify in Google Pay & Wallet Console that the signed-in account controls this Issuer ID and that the issuer is eligible for the intended Wallet use.
2. Confirm the Wallet Objects API is enabled in `google-passes-dev`.
3. Configure Firebase Authentication and add the verified owner UID to OWNER_UIDS.
4. Grant the Cloud Run service identity only the permissions required for its database and Wallet API operations.
5. Set GOOGLE_CLOUD_PROJECT and GOOGLE_WALLET_ISSUER_ID as Cloud Run environment configuration.
6. Verify the service identity is authorised for the shared Wallet issuer account.
7. Implement and test loyalty class/object creation, signed Add to Google Wallet links, lifecycle updates, and audit logging before enabling issuance.

## Safety gates
- No credentials or private keys belong in this repository.
- The API currently exposes health, readiness, owner-authentication scaffolding, and a validated loyalty draft route.
- Live issuance is intentionally disabled (501) until issuer ownership and service identity are verified and an end-to-end test passes.
- No Cloud resources are provisioned and no deployment is performed by this commit.
