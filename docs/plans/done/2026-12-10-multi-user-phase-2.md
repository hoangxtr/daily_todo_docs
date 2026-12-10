# Multi-user, phase 2: each user links their own Telegram

> **For agentic workers:** use superpowers:test-driven-development. Steps use checkbox syntax.

**Goal:** any signed-in user connects their own Telegram chat from the web.
**Spec:** `docs/superpowers/specs/2026-12-10-multi-user-design.md`, Telegram section.

## Global Constraints

- One PR per repo, one commit per task; backend released first.
- `TELEGRAM_CHAT_ID` is removed. The bot username comes from `getMe` (cached), not a new setting.
- Link code: `secrets.token_urlsafe(24)`, only its SHA-256 stored, single use (`find_one_and_delete`), 10 minutes (TTL index plus an expiry check). Never logged.
- Nothing is stored for an unlinked chat. Private chats only.
- A chat acts only as the account on its `telegram_chat` row; every journal access keeps its `user_id`.
- One chat per account and one account per chat (unique partial index on `telegram_chat.user_id`).

## Review Focus

1. Someone sends a victim their own link: the bot's reply must name the account's email and offer `/disconnect`.
2. Relinking a chat to another account never exposes the first account's thread or waiting question.
3. A button tapped after disconnecting changes nothing.
4. An expired, used or made-up code links nothing.
5. One user's slow run does not delay another's.

## Backend (branch `feat/telegram-linking`)

### Task 1: link API

**Files:** create `app/telegram/link.py`, tests; modify `app/main.py` (on `private`), `app/db.py`.

**Produces:** `GET /api/telegram/link` → `{available: bool, linked: bool}`; `POST /api/telegram/link {timezone}` → `{url}` (`https://t.me/<username>?start=<code>`; 503 when Telegram is not set up; 422 unknown timezone); `DELETE /api/telegram/link` → 204; `async claim(db, code, chat_id) -> ObjectId | None`.

The browser's timezone is stored on the chat at link time if it has none; `/timezone` still changes it.

- [x] Tests, implement, commit `feat: telegram link codes`.

### Task 2: the bot serves linked chats

**Files:** modify `app/telegram/bot.py`, `app/config.py`, `app/auth.py` (drop `find_owner` if unused), `.env.example`, `README.md`, `CLAUDE.md`, `.claude/agents/journal-backend.md`.

- `/start <code>` → "Connected to <email>. Not you? Send /disconnect."
- `/disconnect` unlinks.
- Unlinked chat, any message or button → "Open Daily Journal on the web and tap Connect Telegram."
- One lock per chat.

- [x] Tests (two linked chats), implement, commit `feat: any user can use telegram`.

## Frontend (branch `feat/telegram-linking`)

### Task 3: connect from the header

**Files:** modify `src/pages/AppHeader.tsx` (+test, css), `src/lib/api.ts`, `.claude/agents/journal-frontend.md`.

Not linked: `Connect Telegram`, which then shows the link `Open Telegram` (a real anchor, so popup blockers do not stop it). Linked: `Disconnect Telegram`. Nothing when `available` is false. Status refetches on window focus. Works at 320 px.

- [x] Tests, implement, commit `feat: connect telegram`.

Note 2026-12-10: built as BE #22 and FE #23.

## After both PRs

Deploy backend, then frontend. The owner taps Connect Telegram once (until then the bot asks them to), then removes `TELEGRAM_CHAT_ID` from Render.
