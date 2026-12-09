# Aura Source Audit — Based on Uploaded ZIP Files

## Files inspected

Frontend archive `aura-web-main (1).zip` contained:
- `aura-web-main/index.html` (36,437 bytes; preserved as `index-legacy.html`, with new V2 redirect at `index.html`)
- `aura-web-main/main.html` (289,503 bytes)
- `aura-web-main/failed.html` (4,790 bytes)

Backend archive `aura-backend-server-main.zip` contained:
- `aura-backend-server-main/server.js` (15,519 bytes)
- `aura-backend-server-main/package.json` (245 bytes)
- `aura-backend-server-main/#U200b.gitignore` (84 bytes)

These are the actual uploaded archives inspected in the current workspace. GitHub private repository contents and live Render environment variables were not independently inspected.

## Backend findings from uploaded `server.js`

- Express and CORS were the only declared runtime dependencies in the original package manifest.
- CORS used wildcard origin (`*`).
- JSON request limit was 100 MB.
- `ADMIN_SECRET` had a hardcoded fallback string.
- User records were held in a JSON-file database manager.
- `/api/auth/generate` accepted a name/password and created API credentials; the original code stored the password as plaintext.
- `/api/account/sync` returned user account information.
- `/api/admin/system-health` used the admin secret middleware.
- `/v1/chat/completions` proxied requests to OpenRouter and deducted a fixed 5 credits after upstream success.
- Original scope checks included vision/image and video permissions.
- The uploaded source did not show a live OpenRouter API key value. A key may be configured in the Render environment, which is not part of the ZIP.

## Frontend findings from uploaded `main.html`

- The original interface was a large single-file HTML/CSS/JS application (~289 KB).
- It stored several values in localStorage, including backend URL, admin value, session token, user data, API keys, logs, gallery and notifications.
- It contained UI surfaces for chat, models, admin, billing/credits, webhooks, API docs, files and account/security settings.
- It referenced routes such as `/api/auth/register`, `/api/auth/verify`, `/api/auth/login`, `/api/auth/key-login`, `/api/auth/credits`, `/api/billing/usage`, `/api/billing/transactions`, `/api/auth/change-password`, `/api/auth/update-profile`, `/api/webhooks/register`, `/v1/files/upload`, `/v1/execute` and admin routes.
- Those route names were not present in the uploaded original backend route inventory, which indicates frontend/backend contract mismatch for at least those references.
- The original frontend had a sample `sk-aura-YOUR_API_KEY` placeholder in an API example. This is not a usable secret and must not be treated as a real key.

## V2 changes in this package

The new V2 backend introduces PostgreSQL-backed guest identity, user sessions, email OTP verification, persistent conversations/messages/activity, OpenRouter model listing and streaming, and a basic credit ledger. The original frontend/backend source files remain in the package under legacy names.

## Not verified

- Live Render environment variables or the actual value/name of the user's configured provider key.
- Private GitHub repository's latest commit beyond the uploaded ZIP snapshot.
- SMTP deliverability.
- PostgreSQL migration against a real database.
- OpenRouter account/model availability or billing.
- End-to-end operation on the user's deployed domain.
