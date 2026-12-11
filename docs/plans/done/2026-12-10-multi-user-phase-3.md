# Multi-user, phase 3: ready for other people

> **For agentic workers:** use superpowers:test-driven-development. Steps use checkbox syntax.

**Goal:** a user can delete their account, knows what happens to their data, and sign-in cannot be hammered.
**Spec:** `docs/superpowers/specs/2026-12-10-multi-user-design.md`, Account and Privacy sections. The rate limit is added by this plan.

## Global Constraints

- One PR per repo, one commit per task; backend released first.
- Not here: assistant limits **[Owner]**, token revocation.
- UI copy is English; design tokens only; works at 320 px and in dark mode; keyboard operable.

## Review Focus

1. Deleting one account leaves every other user's data untouched.
2. After deletion the old token is 401 and the old Telegram chat is treated as unlinked.
3. A deletion that fails half way can be run again.
4. A run still in progress when the account is deleted leaves no data behind that anyone can reach.
5. The rate limit cannot be dodged by sending a made-up forwarding header, and one client hitting it does not block others.

## Backend (branch `feat/account`)

### Task 1: delete account

**Files:** create `app/account.py`, `tests/test_account.py`; modify `app/main.py` (on `private`), `README.md`, `CLAUDE.md`.

**Produces:** `DELETE /api/me` → 204.

Removes the user's `tasks`, `comments`, `assistant_threads`, each thread's conversation state (`checkpointer.delete_thread`), `telegram_links`, and their `telegram_chat` row. The `users` document goes **last**, so a failed run can be retried with the same token.

- [x] Tests (two users, real Mongo saver), implement, commit `feat: delete account`.

### Task 2: limit sign-in attempts

**Files:** modify `app/auth.py`, tests.

`POST /api/auth/google`: 10 per minute per client, then 429 with `Retry-After`. In memory (one instance), old entries dropped so it cannot grow without bound.

The client address is behind Render's proxy: check Render's documentation for which header it sets itself, and trust only that. If it cannot be established, stop and report.

- [x] Tests, implement, commit `feat: limit sign-in attempts`.

## Frontend (branch `feat/account`)

### Task 3: account menu and deletion

**Files:** create `src/components/AccountMenu/`; modify `src/pages/AppHeader.tsx`, `src/lib/api.ts`.

The header's account controls become one menu: name, Connect/Disconnect Telegram, Sign out, Delete account. Delete asks first: "Delete your account and all your data? This cannot be undone." On success sign out; on failure say so and stay signed in. 429 at sign-in shows "Too many attempts. Try again in a minute."

- [x] Tests, implement, commit `feat: account menu`.

### Task 4: privacy page

**Files:** create `src/pages/PrivacyPage.tsx` (+test); modify `src/App.tsx`, `src/pages/SignInPage.tsx`.

`/privacy` is readable without signing in. The sign-in screen shows a short notice with a link to it. It states:

- Stored: Google name and email, tasks, notes, assistant conversations, Telegram chat id and timezone.
- Where: MongoDB Atlas (database), Render (server), Vercel (web).
- The person running the app can read stored data.
- Assistant messages go to Google Gemini; on a free-tier key Google may use them to improve its products.
- Telegram bot chats are not end-to-end encrypted.
- "Delete account" removes the data; backup copies may remain for a while.
- Contact address: the owner's choice, given in chat on 2026-12-10 (goes in the page itself, not in these docs).
- No LangSmith line: tracing is off in production **[Owner, 2026-12-10]**.

- [x] Tests, implement, commit `feat: privacy page`.

Note 2026-12-10: built as BE #23 and FE #24.

## Before opening sign-up (owner)

1. Keep LangSmith tracing off on Render; turning it on means saying so on the privacy page.
2. Google Branding page (home page, privacy link `https://daily-todo-fe.vercel.app/privacy`), then **Publish app**.
3. Rotate the Atlas password, the Gemini key and the bot token.
4. Set `SIGNUP_OPEN=true`.
