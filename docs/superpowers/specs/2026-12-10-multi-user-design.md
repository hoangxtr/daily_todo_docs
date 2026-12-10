# Multi-user with Google sign-in

Date: 2026-12-10
Status: approved by owner, 2026-12-10

**[Owner]** = decided by the owner. **[Call]** = proposed by the writer.

## Intent

Anyone can use the app, each with a private journal, and signing in is quick. **[Owner]** Today there is no login: whoever knows the backend URL can read and delete everything.

## Goals, non-goals, anti-goals

- Goals: sign in with one tap; an account is created on first sign-in; no user can reach another's data; the owner keeps their existing journal and Telegram chat.
- Non-goals: sharing or teams, other sign-in providers, passwords, admin screens, billing, users bringing their own model key, limits on assistant use **[Owner]**.
- Anti-goal: daily use slower than now (no sign-in on every visit).

## Approaches

Sign-in:

| Approach | Trade-off |
|---|---|
| **A. Google sign-in** (picked **[Owner]**) | One tap, no passwords stored, free. Needs a Google account. |
| B. Auth service (Clerk, Auth0, Supabase) | More providers; one more dependency with free-tier limits. |
| C. Email sign-in link | No Google needed; slower, needs a mail service. |

Keeping data apart **[Call]**:

| Approach | Trade-off |
|---|---|
| **`user_id` on every document** (chosen) | No practical limit on users. Every query must filter by it, so tests must prove it. |
| One database per user | Queries stay as they are and isolation is automatic, but the free Atlas tier caps databases and collections at about a hundred users. |

## Design

### Sign-in [Call]
- The web shows Google's button. It sends Google's ID token to `POST /api/auth/google`; the backend checks it (audience, issuer, expiry, verified email) and returns its own token, valid 30 days.
- The web keeps that token in the browser and sends `Authorization: Bearer`. No cookies: the frontend (Vercel) and backend (Render) are different sites.
- Users are matched on Google's `sub`, not the email.
- Every `/api` route needs the token except `health`, `auth/google` and `telegram`. A missing, bad or expired token, or a deleted user, gets 401.
- The web goes to the sign-in screen on 401. Sign-out and 401 clear the token, cached data and the stored assistant thread.

### Data [Call]
- New `users`: `google_sub` (unique), `email`, `name`, `created_at`.
- `tasks`, `comments`, `assistant_threads`, `telegram_chat` carry `user_id`. Unique note index becomes `(user_id, day)`; task indexes start with `user_id`.
- Every read, write and delete filters by the signed-in user, including the assistant's tools and the delete confirmation. Someone else's task or thread answers 404, the same as an unknown one.
- Conversation state is keyed by thread id only, so ownership is checked on the thread row before any of it is read or continued. A thread id belonging to someone else cannot be taken over.

### Existing data [Call]
- A one-off script, safe to run twice, gives every document without `user_id` to the account of `OWNER_EMAIL` and replaces the old indexes. The database is backed up first.
- The app is briefly unusable while the new backend and frontend deploy.

### Telegram [Call]
- "Connect Telegram" on the web opens `t.me/<bot>?start=<code>`; one tap links that chat to the account. The code works once, for 10 minutes.
- An unlinked chat is told to connect from the web. One chat per account; connecting again replaces it.
- `TELEGRAM_CHAT_ID` goes away. The owner's current chat is linked by the migration.
- Messages are handled one at a time per chat, no longer one at a time for everyone.

### Account [Call]
- A menu in the header: name, Connect Telegram, Sign out, Delete account.
- Delete account asks for confirmation, then removes the user and all their data, conversation state included.

### Privacy [Call]
- The sign-in screen says in a few lines: the operator can see stored data; assistant messages go to Google Gemini (on a free-tier key Google may use them to improve its products); Telegram chats are not end-to-end encrypted.

## Constraints

- Google client id `438464691186-7t5f97rgaomnpcufh2tq8qh5lucts11l.apps.googleusercontent.com` (public); frontend `https://daily-todo-fe.vercel.app`; local `http://localhost:5173`. No client secret.
- Settings, backend: `GOOGLE_CLIENT_ID`, `AUTH_SECRET`, `OWNER_EMAIL`, `SIGNUP_OPEN` (default false: only the owner can sign in). Frontend: `VITE_GOOGLE_CLIENT_ID`. Without `AUTH_SECRET` or the client id the API refuses everything rather than running open.
- One backend instance, as now.
- Google refuses sign-in inside some in-app browsers (including Telegram's); the user opens the page in a normal browser.

## Order of work

1. Backend: sign-in, `user_id` everywhere, migration. Frontend: sign-in screen and token. Released together.
2. Telegram linking.
3. Account deletion, privacy lines.

`SIGNUP_OPEN` stays false until all three are live.

New ADRs supersede 0006 (no login) and record the data choice; `project-description.md` loses "single user".

## Left to the builder

Token format and libraries, module layout, how queries are scoped (without service layers or base classes), how tests sign in. Tests must show, for every route and assistant tool, that a second user cannot see or change the first user's data.
