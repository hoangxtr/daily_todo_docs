# Multi-user, phase 1: sign-in and private data

> **For agentic workers:** use superpowers:test-driven-development. Steps use checkbox syntax.

**Goal:** Google sign-in, and each user reaches only their own data.
**Spec:** `docs/superpowers/specs/2026-12-10-multi-user-design.md` (read it first).
**Architecture:** the backend verifies Google's ID token and issues its own; a `current_user` dependency guards the routes; every query takes `user_id`. The web adds a sign-in screen and a bearer header.

## Global Constraints

- One PR per repo, one commit per task. The two are released together.
- No service layers or base classes. `user_id: ObjectId` is an explicit argument, never a global.
- Settings: `GOOGLE_CLIENT_ID`, `AUTH_SECRET`, `OWNER_EMAIL` (`str | None`), `SIGNUP_OPEN` (bool, default false; an empty `.env` line must not stop startup). Frontend: `VITE_GOOGLE_CLIENT_ID`.
- Missing `GOOGLE_CLIENT_ID` or `AUTH_SECRET` → protected routes and sign-in answer 503. Never run open.
- Token: JWT HS256, 30 days, subject = user id. Never logged.
- Public routes: `health`, `auth/google`, `telegram`. Nothing else.
- Someone else's task or thread → 404, same body as unknown.
- Tests fake Google and the model. Never read or print `.env`; never write the owner's email into a file.

## Review Focus

1. A valid token whose user no longer exists → 401.
2. Another user's thread id, sent to run, resume or history → 404 and no state read.
3. Sign out, then sign in as someone else: no cached data or thread from before.
4. A Telegram message before the owner has ever signed in → "Sign in on the web first.", nothing written.
5. A non-owner while sign-up is closed sees why, not a blank or looping screen.

## Backend (`backend/`, branch `feat/auth`)

### Task 1: sign-in

**Files:** create `app/auth.py`, `tests/test_auth.py`; modify `app/config.py`, `app/db.py`, `app/main.py`, `pyproject.toml` (`google-auth[requests]`, `pyjwt`), `.env.example`.

**Produces:** `User(id: ObjectId, email: str, name: str)`; dependency `current_user(...) -> User`; dependency `google_verifier() -> Callable[[str], dict]` (tests override); `POST /api/auth/google {credential}` → `{token, user: {email, name}}`; `GET /api/me` → `{email, name}`; `users` with unique `google_sub`.

- [x] Tests: new user created once, second sign-in reuses it and updates name/email; bad credential, wrong audience, unverified email → 401; closed sign-up: owner (email compared case-insensitively) in, others 403 `Sign-up is closed`; missing settings → 503; `/api/me` with no, malformed, expired, wrongly signed token or deleted user → 401.
- [x] Implement; commit `feat: google sign-in`.

### Task 2: private journal data

**Files:** modify `app/days.py`, `app/chains.py`, `app/review.py`, `app/search.py`, `app/db.py`, `tests/conftest.py`, tests.

**Produces:** `sync_today(db, user_id, today)`, `set_status(db, user_id, task_id, status)`, `set_text(db, user_id, task_id, text)`, `delete_chain(db, user_id, task_id)`, `load_day(db, user_id, day)`.

Indexes: `(user_id, day, position)`; unique comments `(user_id, day)`, and `ensure_indexes` drops the old unique `day_1` if present. Keep unique `(origin_id, day)`.

- [x] Tests (two users): for every route in `days`, `review`, `search` and sync, user B sees none of A's data and cannot change, delete or reorder it; both can have a note on the same day; every route → 401 without a token. `conftest` signs the default client in as a fixed user.
- [x] Implement; commit `feat: journal data belongs to a user`.

### Task 3: private assistant

**Files:** modify `app/assistant/{routes,threads,tools,middleware}.py`, tests.

**Produces:** `JournalContext(db, user_id, today, plain_text=False)`; `create_thread(db, user_id, thread_id, first_message)` raising 404 for a taken id (filter includes `user_id`, so a racing upsert hits `DuplicateKeyError`); `thread_exists(db, user_id, thread_id)`.

Ownership is checked on the thread row before any `aget_state`.

- [x] Tests (two users): each tool, the delete confirmation, thread list, history, run and resume.
- [x] Implement; commit `feat: assistant is per user`.

### Task 4: Telegram acts as the owner

**Files:** modify `app/telegram/bot.py`, tests. Still one chat (`TELEGRAM_CHAT_ID`) until phase 2.

- [x] Tests: runs use the user whose email is `OWNER_EMAIL`; no such user → "Sign in on the web first."
- [x] Implement; commit `feat: telegram uses the owner's account`.

### Task 5: migration

**Files:** create `scripts/migrate_owner.py`, `tests/test_migrate.py`; modify `README.md`, `CLAUDE.md`.

**Produces:** `async migrate(db, owner_email) -> dict[str, int]` (counts per collection); `uv run python -m scripts.migrate_owner [--dry-run]`.

It sets `user_id` on `tasks`, `comments`, `assistant_threads` documents that lack it. A note whose day the owner already has is appended to that note, not lost.

- [x] Tests: all moved; second run changes nothing; dry run writes nothing; no owner user → clear error; note clash keeps both texts.
- [x] README: settings, Google setup, backup (`mongodump`) before migrating, run order. Commit `feat: migrate existing data to the owner`.

## Frontend (`frontend/`, branch `feat/auth`)

### Task 6: token on every call

**Files:** create `src/lib/auth.ts` and test; modify `src/lib/api.ts`, `src/lib/assistant.ts`.

**Produces:** `getToken()`, `signIn(token)`, `signOut()`, `onSignOut(listener)`. `signOut` clears the token and the stored assistant thread. Every request, including `HttpAgent`, sends the bearer header; any 401 calls `signOut`.

- [x] Tests, implement, commit `feat: send the session token`.

### Task 7: sign-in screen

**Files:** create `src/pages/SignInPage.tsx` (+css, test); modify `src/App.tsx`, `src/main.tsx`, `src/pages/AppHeader.tsx`, `.env.example`, `README.md`.

Google Identity Services button. Signed out shows only this screen, and keeps the URL to return to. Signing out clears the query cache. Header shows the name and `Sign out`. Errors: `Sign-up is closed`, and "Couldn't sign in. Try again." Design tokens only; works at 320 px and in dark mode.

- [x] Tests, implement, commit `feat: sign in with google`.

Note 2026-12-10: built as BE #21 and FE #22. `backend/CLAUDE.md` (Task 5) not edited yet.

## After both PRs (owner, with help)

Back up → set the env settings on Render and Vercel → merge and deploy both → sign in → run the migration → check the journal and Telegram.
