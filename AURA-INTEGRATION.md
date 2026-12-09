# Aura V2 Integration Contract

Base URL is configurable in the frontend. All authenticated routes use `Authorization: Bearer <session-token>`. JSON request/response bodies use UTF-8. Errors use `{ "error": { "code": "...", "message": "..." } }`.

## Public / bootstrap
- `GET /health` — checks API and PostgreSQL connectivity.
- `GET /api/status` — API feature status.
- `POST /api/session/bootstrap` — body `{ installationId: UUID }`; returns `{ token, user, identity }`. Reusing the same browser installation UUID maps back to the same guest record. The UUID is an identifier, not a secure authenticator.

## Authentication
- `POST /api/auth/register` — `{ email, password, displayName?, installationId? }`; creates an unverified account and sends a real SMTP OTP. If the current installation is a guest, its conversations/activity/ledger are moved to the account transactionally.
- `POST /api/auth/verify-email` — `{ email, otp }`; returns session token and user.
- `POST /api/auth/resend-verification` — `{ email }`; cooldown protected.
- `POST /api/auth/login` — `{ email, password, installationId? }`; returns session token and user; associates installation ID with the account.
- `POST /api/auth/logout` — revokes current session.
- `POST /api/auth/logout-all` — revokes all account sessions.

## User data
- `GET /api/users/me` — authenticated profile.
- `GET /api/users/me/data` — own conversations, messages, activity events and credit transactions for export.
- `POST /api/activity` — `{ type, metadata? }`; stores bounded event metadata for the authenticated user.

## AI
- `GET /api/ai/models` — live OpenRouter model list, requires authentication and server provider key.
- `POST /api/keys/validate` — `{ apiKey? }`; validates a supplied key or configured server key against OpenRouter models endpoint.
- `POST /api/chat` — `{ conversationId?, model, messages:[{role,content}], stream:true, temperature?, max_tokens? }`. Current V2 frontend sends a single new user message; backend assembles conversation context from the database. Streaming response is raw OpenRouter SSE passthrough. `X-Aura-Conversation-Id` identifies the created/reused conversation.
- Optional BYOK header: `X-Aura-Provider-Key`. This is request-scoped and is not stored or logged.

## Conversations and billing
- `GET /api/conversations`
- `POST /api/conversations` — `{ title? }`
- `GET /api/conversations/:id/messages`
- `DELETE /api/conversations/:id`
- `GET /api/billing/balance`
- `GET /api/billing/transactions`

## Admin
- `GET /api/admin/system-health`
- `GET /api/admin/overview`

Admin endpoints require an authenticated session whose database role is `admin` and whose email matches `ADMIN_EMAIL`. Provision the first admin manually using a trusted database console after verifying the account email:

```sql
UPDATE users SET role = 'admin' WHERE email = 'admin@example.com' AND email_verified_at IS NOT NULL;
```

Set `ADMIN_EMAIL` to the same address in the hosting environment. Do not expose admin secrets in the browser.

## Streaming parser requirements
The frontend must treat network chunks as arbitrary byte fragments, decode with TextDecoder, buffer incomplete lines/events, parse each `data:` line, ignore `[DONE]`, and handle abort/network/provider errors. Do not assume one `reader.read()` equals one SSE event.
