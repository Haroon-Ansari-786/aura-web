# Aura V2 Implementation & Release Roadmap

## Release status

This handoff is a V2 core integration foundation, not a production sign-off. The new source has passed static JavaScript syntax checks in the build workspace. It has not been connected to the user's Render environment, SMTP provider, or a live PostgreSQL database here.

## Stage 0 — Source preservation (done)
- Original frontend main file preserved as `frontend/main-legacy.html`.
- Original backend server preserved as `backend/server-legacy.js`.
- Original `index.html`, `failed.html`, and package manifest preserved.
- Source-derived findings documented in `SOURCE-AUDIT.md`.

## Stage 1 — V2 core implementation (implemented in source; runtime verification pending)
- PostgreSQL schema and migration runner.
- Guest installation identity.
- Signed session tokens with revocation.
- Email/password registration, OTP verification and login.
- SMTP delivery integration.
- Persistent user data, conversations, messages, activity and credit ledger.
- OpenRouter model list and API key validation.
- OpenRouter streaming proxy.
- Basic credit charging and upstream failure refund.
- New responsive single-file chat client.

## Stage 2 — Must pass before production
1. Create a separate staging PostgreSQL database.
2. Run `npm install` and `npm run db:migrate` against staging.
3. Configure SMTP and verify real delivery, expiry, resend cooldown and invalid-code limits.
4. Configure the existing Render secret `OPENROUTER_KEY` (or alias it to `OPENROUTER_API_KEY`).
5. Configure exact frontend origins in `FRONTEND_ORIGINS`.
6. Deploy to a separate Render staging service.
7. Test guest first visit, refresh, browser close/reopen, same installation ID and conversation continuity.
8. Test guest-to-registered-account migration after successful OTP.
9. Test login on a second browser and ensure that installation's guest records merge into the account.
10. Test streaming completion, user abort, upstream 401, 429, 5xx, timeout and client disconnect.
11. Test concurrent requests and verify credits never become negative.
12. Test user A cannot access user B conversations, messages, data export or sessions.
13. Test admin role denial for normal users and success only for verified configured admin.
14. Test database backup and restore into a clean database.
15. Run dependency, secret, static and dynamic security scans.

## Stage 3 — Legacy feature migration
Inventory every control and function in `main-legacy.html` and every endpoint in `server-legacy.js`. For each feature, record source file/function, old API contract, replacement route, UI replacement, permissions, billing, tests and status. Migrate incrementally; do not delete legacy code before parity tests pass.

Legacy feature groups requiring explicit migration include: API key issuance and scope controls, admin user/key management, analytics, logs, backup/import, webhooks, file uploads, vision/image handling, video permissions, gallery, billing usage/transactions, profile updates, password changes, model catalogue and any `/v1/execute` compatibility behavior.

## Stage 4 — Security and reliability
- Move production auth from localStorage bearer token to Secure/HttpOnly/SameSite cookies where deployment topology allows; add CSRF defense.
- Add refresh-token rotation and session family reuse detection.
- Add password reset and account deletion workflows.
- Add strict CSP with nonces/hashes after inline script migration or bundling strategy is selected.
- Add distributed rate limiting, abuse detection and request idempotency.
- Add durable billing reservations, actual provider usage reconciliation and refunds.
- Add object storage, file scanning, MIME sniffing and signed URLs.
- Add model capability registry, health checks, retry policy and controlled failover.
- Add structured redacted logs, metrics, alerting and incident response procedures.
- Add retention windows, export/delete policy and privacy notice for activity tracking.

## Stage 5 — Release acceptance
A production release is accepted only after the complete end-to-end, migration, authorization, billing, restore, load and security test suites pass on staging, then a monitored production rollout is completed with rollback available.
