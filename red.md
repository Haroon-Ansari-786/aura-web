# RED.MD — AURA WEB V2 ROADMAP

## Mission
Preserve the original Aura web application and provide a zero-build, mobile-first Vanilla JS frontend that connects to the Aura API. The original `main.html` is preserved as `main-legacy.html`; `index.html` and `failed.html` are also retained unchanged. The new `main.html` is the V2 core client.

## Current V2 implementation
- [x] Standalone HTML/CSS/Vanilla JS; no build step.
- [x] Configurable backend base URL.
- [x] Persistent browser installation UUID.
- [x] Guest bootstrap and bearer session.
- [x] Existing session revalidation on page load.
- [x] Server-backed conversation list and history.
- [x] Real OpenRouter model catalogue via backend.
- [x] POST streaming consumer using ReadableStream, TextDecoder and SSE frame buffering.
- [x] Stop generation using AbortController.
- [x] Session-only BYOK key entry; never written to localStorage.
- [x] Registration, OTP verification and email/password login UI.
- [x] User data export from authenticated backend endpoint.
- [x] Activity events for app open/close, new chat and completed chat.
- [x] Responsive mobile layout and touch-friendly controls.
- [x] Safe text rendering through textContent.

## Existing feature preservation
- `main-legacy.html` contains the exact uploaded original 289 KB main interface.
- `index.html` and `failed.html` are retained from the uploaded repository.
- Do not delete legacy files until every existing legacy feature has a migration ticket and a passing replacement test.
- The legacy UI contains additional surfaces such as admin panels, API key screens, billing views, webhooks, file tools, gallery and permission controls. These are preserved as source, but are NOT all connected to the new V2 API yet.

## Remaining frontend work
- [ ] Build a feature-by-feature migration matrix for every legacy screen and inline function.
- [ ] Rebuild complete profile and account settings.
- [ ] Add password reset and resend-OTP UI.
- [ ] Add conversation rename, pin, archive and bulk export.
- [ ] Add safe Markdown rendering and syntax highlighting with vetted libraries.
- [ ] Add vision/file upload UI after backend file storage and permission endpoints are implemented.
- [ ] Rebuild admin dashboard only after backend RBAC/admin APIs are complete.
- [ ] Add persistent user settings endpoint integration.
- [ ] Add keyboard accessibility and screen-reader checks.
- [ ] Add browser automated tests and mobile device test matrix.
- [ ] Add PWA/offline shell only if explicitly desired; AI requests still require network.

## Configuration
- Backend URL is stored in `localStorage` as `aura_backend_url`.
- Installation UUID is stored as `aura_installation_id`; it is an identifier, not proof of identity.
- Session JWT is stored in localStorage for the current browser installation. For higher-risk deployments, replace this with Secure/HttpOnly cookie sessions and a same-site deployment strategy.
- BYOK key is held in memory/sessionStorage only. Do not add it to localStorage, analytics, logs or URLs.

## API contract
See `../docs/AURA-INTEGRATION.md`.

## Completion definition
A frontend feature is complete only when it is connected to a real backend endpoint, handles loading/success/error/abort states, is tested on mobile and desktop, and has an entry in the feature preservation matrix.
