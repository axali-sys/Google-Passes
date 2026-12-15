# Google Passes — Google Cloud backend setup

Status: source scaffold committed; not deployed and not connected to a live issuer.

## Intended architecture
- Cloud Run hosts the API.
- Firebase Authentication verifies signed-in users.
- Firestore is the planned application database (not provisioned by this repository change).
- Cloud Run service identity uses Application Default Credentials.
- Google Wallet Objects API is the pass provider.
- This application remains independent from Google Tickets.

## Required configuration before enabling issuance
1. Confirm the actual Google Wallet **Issuer ID** in the Google Wallet Business Console. A Merchant ID is not interchangeable with an Issuer ID.
2. Confirm the Wallet Objects API is enabled in the matching Google Cloud project.
3. Configure Firebase Authentication and add the verified owner UID to OWNER_UIDS.
4. Grant the Cloud Run service identity only the permissions required for its database and Wallet API operations.
5. Set GOOGLE_CLOUD_PROJECT and GOOGLE_WALLET_ISSUER_ID as Cloud Run environment configuration.
6. Verify the service identity is authorised for the Wallet issuer account.
7. Implement and test class/object creation, signed Add to Google Wallet links, lifecycle updates, and audit logging before enabling issuance.

## Safety gates
- No credentials or private keys belong in this repository.
- The API currently exposes health, readiness, owner-authentication scaffolding, and a validated loyalty draft route.
- Live issuance is intentionally disabled (501) until issuer and service identity verification is complete.
- No Cloud resources are provisioned and no deployment is performed by this commit.
