# Chat with the assistant from Telegram

Date: 2026-12-10
Status: approved by owner, 2026-12-10

**[Owner]** = decided by the owner. **[Call]** = proposed by the writer.

## Intent

The owner wants a quick chat on Telegram instead of going to the website, which takes longer. **[Owner]**

## Goals, non-goals, anti-goals

- Goal: send one message ("what's left today?", "SAAM-12 is done") and get it handled, with what the web assistant can do today.
- Non-goals: reminders or any message the bot starts, group chats, voice, photos and files, other users, frontend changes.
- Anti-goal: slower or fiddlier than opening the website.

## Approaches

| Approach | Trade-off |
|---|---|
| **A. Bot connected to the existing assistant** (picked **[Owner]**) | Free-form chat, reuses agent, tools and history. Each message waits for the model and spends quota. |
| B. Fixed commands (`/today`, `/done 1`), no AI | Instant and free, but there is syntax to remember, no free questions, and its own command handling to write. |

A separate bot service calling the HTTP API was dropped: one more thing to deploy for no gain.

## Design [Call]

Backend only: one new module and `POST /api/telegram`, which Telegram calls as a webhook. No new service.

**Access**
- A request without the right `X-Telegram-Bot-Api-Secret-Token` header is rejected.
- Only the private chat with the owner's chat ID is served. Others are ignored and their ID logged, which is also how the owner finds theirs.
- With no Telegram settings, the feature is off.

**A message**
1. Answer Telegram with 200 at once and work in the background, so a slow model does not cause a redelivery. A repeated `update_id` is ignored.
2. Show "typing" until the reply is ready. One run at a time; later messages wait.
3. Run the carry-over sync for today, then the same agent run as the web panel.
4. Reply in plain text: the prompt asks for no Markdown on Telegram. Split replies over 4096 characters.

**Questions**
- Delete confirmation and single choice: buttons.
- Multiple choice: a numbered list, answered like `1,3`.
- Free text: the next message is the answer.
- Several questions at once are asked one by one, then sent back together.
- Typing while buttons are waiting repeats the question. `/new` abandons it.
- A button for a question already answered (for example on the web) says it has expired.

**Conversation** **[Owner]**
- One thread continues until the owner sends `/new`. No daily reset.
- Telegram threads appear in the web History.

**Today**
- The date still comes from the client's side (ADR 0004): the owner sets a timezone with `/timezone`, for example `/timezone Asia/Ho_Chi_Minh`. **[Owner]**
- Telegram sends no local date, so the server works it out from the current time and that stored timezone. A new ADR records this.
- `/timezone` alone shows the current value. An unknown name is refused with an example.
- No default: until it is set, the bot asks for it and does not run the assistant. **[Call]**

**Errors**
- The same texts as the web ("Assistant not configured", "The assistant hit a problem. Try again.").
- A message being handled when the server restarts is lost; the owner sends it again.

## Constraints

- Settings in `.env` and the host: `TELEGRAM_BOT_TOKEN`, `TELEGRAM_WEBHOOK_SECRET`, `TELEGRAM_CHAT_ID`. The token is never logged.
- One backend instance (the one-at-a-time rule is in memory).
- Bot chats are not end-to-end encrypted: ticket text passes through Telegram.
- The HTTP API still has no login (ADR 0006), so Telegram threads can be read through it like any other. Not fixed here.

## Owner's setup steps

Create the bot with @BotFather, set the settings on the host, register the webhook once (command goes in the backend README), then send `/timezone` to the bot.

## Left to the builder

Module layout, how chat state is stored, how the Telegram API is called (`httpx` would become a runtime dependency), tests with Telegram and the model faked.
