# Changelog

One line per finished feature, newest first: date · feature · plan · PRs.

- 2026-12-10 · Multi-user phase 3: delete account, sign-in rate limit, account menu, privacy page · plans/done/2026-12-10-multi-user-phase-3.md (owner browser check pending) · BE #23, FE #24
- 2026-12-10 · Multi-user phase 2: each user connects their own Telegram from the web, `/disconnect` · plans/done/2026-12-10-multi-user-phase-2.md (checked by the owner) · BE #22, FE #23
- 2026-12-10 · Multi-user phase 1: Google sign-in, private data per user, existing data moved to the owner · plans/done/2026-12-10-multi-user-phase-1.md · BE #21, FE #22
- 2026-12-10 · Telegram readability: numbered options with number buttons, answered questions close, task lists with status marks · plans/done/2026-12-10-telegram-readability.md (check in real Telegram pending) · BE #20
- 2026-12-10 · Chat with the assistant from Telegram (`/timezone`, `/new`, buttons for questions); flaky history test fixed · plans/done/2026-12-10-telegram.md (live; token rotation pending) · BE #19
- 2026-12-09 · Assistant `update_task` can delete a task's whole chain; the confirm gate asks for deletes only · no plan · BE #17
- 2026-12-09 · Edit a task's text (whole chain) from the task menu; assistant `update_task` replaces `set_task_status` · no plan · BE #14, FE #19 (browser check pending)
- 2026-12-09 · Answered `ask_user` questions stay in the conversation (live and after reload); question card scrolls with many questions; routes refactor and complexity guard · plans/done/2026-11-07-ask-user-history.md · BE #15, #16, FE #20, #21 (browser check pending)
- 2026-12-09 · Thread history loads in two queries (`BatchedMongoDBSaver`) · plans/done/2026-11-05-thread-history-speed.md · BE #13
- 2026-11-05 · Day page focus layout: progress ring, Now card, notes beside tasks, finish animations · plans/done/2026-11-05-day-focus-redesign.md (11F browser check pending) · FE #18
- 2026-11-05 · Assistant replies render as markdown · no plan · BE #11, FE #15
- 2026-11-05 · Carry-over runs through `POST /api/sync` once per page load; a far-future `today` is rejected; `GET /api/days/{date}` is read-only · plans/done/2026-11-05-sync-endpoint.md · BE #7 (with #9, #10), FE #14
- 2026-11-03 · Reorder a day's tasks by dragging or Alt+↑↓ · plans/done/2026-11-03-reorder-tasks.md · BE #6, FE #12
- 2026-10-23 · Notes render as markdown when not being edited · no plan · FE #8
