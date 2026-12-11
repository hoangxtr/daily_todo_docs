# Status

Updated 2026-12-10. A snapshot of now; see `../WORKING.md` for how to keep it.

## Now

First release + assistant. Plans: `plans/2026-10-22-backend.md`, `plans/2026-10-22-frontend.md`, `plans/2026-11-04-assistant-agui.md`, `plans/2026-11-05-assistant-panel.md`, `plans/2026-11-05-assistant-ui-polish.md`.

| Repo | Task | State |
|---|---|---|
| BE | 1–6 Core API (day, carry-over, status, review, search) | Merged |
| BE | 7 Assistant tools and model | Merged (PR #5) |
| BE | 8 Assistant (deep agent, AG-UI) | Merged (PR #7, with the sync endpoint #9 and the assistant `today` check #10). Real run checked with `gemini-3.5-flash-lite`. |
| BE | Faster tests | Merged (PR #8). Remaining time is real Atlas calls in `test_chains`/`test_days`; a local Mongo (`MONGODB_TEST_URI`) would cut it further. |
| FE | 1–7 Core screens and assistant panel (stub) | Merged |
| FE | 8 End-to-end check | In progress: API checks pass; browser walk-through pending (branch `docs/task-8-api-check`) |
| FE | 9 Connect assistant panel | 9A-9E merged (PR #13). Next: 9F real run in a browser (owner). |
| FE+BE | Assistant replies render as Markdown | Merged (BE #11, FE #15): bubble uses `MarkdownView`, shared `.dj-md` styles, prompt asks for Markdown. Not yet seen in a browser (light/dark, long list, table). |
| FE+BE | Edit task text, assistant `update_task` (incl. delete), `ask_user` in history, question card scroll | All merged (BE #14 #15 #16 #17, FE #19 #20 #21). Browser check waiting on the owner: edit a task, delete via assistant, answer a question then reload and reopen from History, 5+ questions. |
| FE | 10A-10D Assistant panel polish | Merged (PR #16). 10E browser check waiting on the owner. |
| FE | 11-0 to 11E Day page focus redesign | Merged (PR #18). 11F browser check waiting on the owner. |

## Next up

- Render did not auto-deploy the backend twice on 2026-12-10: check Auto-Deploy in the service settings (owner).
- Telegram linking works (owner, 2026-12-10). Left (owner): remove `TELEGRAM_CHAT_ID` from Render if still there.
- Multi-user is built (all 3 phases). To open sign-up (owner): Google Branding page and Publish app (privacy link `https://daily-todo-fe.vercel.app/privacy`), rotate the Atlas password, Gemini key and bot token, keep LangSmith tracing off on Render, then `SIGNUP_OPEN=true`.
- Telegram is live (webhook on `https://daily-todo-be-1.onrender.com`, owner confirmed it works, 2026-12-10). Left (owner): `/revoke` the bot token (it was shared in chat; some earlier messages were also read by an unknown consumer), then update it in `backend/.env` and on Render and register the webhook again.
- FE 11F: browser walk-through of the Day page (widths 320/768/980/1024/1440, dark mode, reduced motion, keyboard, handover and Review screens). Plan `plans/done/2026-11-05-day-focus-redesign.md`, demo `design-assets/day-focus-demo.html`.

- FE 8 browser walk-through: keyboard flow, widths 320/768/1024/1440, dark mode, focus rings (needs the owner or a browser tool).
- `ASSISTANT_MODEL` in `backend/.env` names `gemini-2.5-flash`, which Google no longer serves to new keys; set it to a current model (e.g. `google:gemini-3.5-flash-lite`). `gemini-3.8-flash` returned 503 high-demand during testing.
- BE: delete the `BatchedMongoDBSaver` subclass once `langgraph-checkpoint-mongodb` ships its own override (0.5.1 does not).
- Smoke-test thread rows `real1`-`real3` remain in the real DB (no thread delete yet).
- Add `OPENAI_API_KEY` to `.env` to try OpenAI.
- BE: LangSmith traces didn't show because `Settings` doesn't export `.env` to `os.environ`; fixed with `load_dotenv()` in `app/main.py`, tests forced to `LANGSMITH_TRACING=false` (merged, BE #12). Trace check in the LangSmith `default` project pending (owner).
- Rotate the Atlas password and the Gemini key (both were shared in chat).
- FE #11 (`vercel.json` SPA rewrite) is merged: check that a direct load and a refresh of `/day/<date>` work on Vercel, and that the Vercel Root Directory is `frontend`.

## Known issues (deferred)

- FE: a failed add doesn't restore the typed text.
- FE: rolling back one optimistic change can briefly undo a concurrent one.
- FE: keyboard users can't tab to links inside a rendered note.

## Open questions

- Import the old history file?
- Copy/export of the weekly summary?
