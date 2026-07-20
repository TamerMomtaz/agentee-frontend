# REPO_INVENTORY.md — agentee-frontend

_Read-only inventory for the SMTs rename/archive decision. No secret values appear below — env-var **names** and file paths only._

## 1. Identity
- **Remote (origin):** `…/TamerMomtaz/agentee-frontend` (HTTP git proxy)
- **Default branch:** `master`
- **Last commit:** `b150dae` — 2026-03-10 — _aGentTee_
- **Total commits:** 49
- **Contributors (`git shortlog -sn`):** 44 aGentTee · 4 unknown · 1 Claude
- **Branches:** `master`, `claude/smts-repo-inventory-dna-hs8j9a` (+ matching `origin/*`)

## 2. Stack
- **React 18.2 + Vite 7.3.1** single-page PWA, ESM, **no TypeScript**. `@vitejs/plugin-react` 4.2.
- **Runtime deps:** `react`, `react-dom`. **Dev deps:** `vite`, `@vitejs/plugin-react`. (Deliberately minimal — no state/router/UI libs.)
- **App shape:** `src/` = 20 files. Components (Chat, Mic, Wave, Avatar, Library, PanelBuilder, PanelPreview, GuardTeeWidget, NotificationBell, ModeSwitcher, Splash, WritingSession, ErrorBoundary), `hooks/useSpeechRecognition.js` (Web Speech API), `lib/push.js` (Web Push), `utils/api.js` (backend bridge). PWA: `public/manifest.json`, `public/sw.js`, Kahotia icons.
- **Version:** `1.1.0`. Title "A-GENTEE | The Wave 🌊".

## 3. Supabase wiring
- **None.** No `supabase/` dir, no `config.toml`, **0 migrations, no seed.** The frontend never touches Supabase directly — it calls the A-GENTEE backend REST API (`src/utils/api.js`).

## 4. Deploy wiring
- **`vercel.json`:** SPA rewrite (`/(.*)` → `/index.html`) + security headers (`Permissions-Policy: microphone=(self), camera=()`, `X-Content-Type-Options: nosniff`, `X-Frame-Options: DENY`).
- **`.vercel/project.json`:** not committed (gitignored) → **projectId / orgId not in repo.**
- **No** `railway.*`, `Procfile`, or worker dirs.
- **Backend base URL:** `import.meta.env.VITE_API_URL || 'https://agentee.up.railway.app/api/v1'` (`src/utils/api.js:6`) — hardcoded fallback points at Railway (public URL, not a secret).

## 5. Env hygiene
- **Env-var NAMES referenced in code:** `VITE_API_URL` (`src/utils/api.js`) — the only one.
- **Committed `.env*` files:** none. `.gitignore` covers `.env`, `.env.local`, `.env*.local`, `.vercel/`.
- **Hardcoded keys:** none found (secret scan clean). The Railway fallback URL is public, not a credential.

## 6. Noise verdict
**RENAME (clean).** 20-file single-purpose PWA, no secrets, no dead infra — safe to rename to `smts-waltz`; strip the A-GENTEE/Kahotia branding on the way if SMTs is a distinct product.
