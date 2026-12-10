# Telegram readability **[Owner, 2026-12-10]**

Backend only. One branch `fix/telegram-readability`, one PR, one commit per task. The web is unchanged.

## Task 1: number buttons

- [x] A single-choice question sends the question, a blank line, then the options numbered from 1 with a blank line between them. Buttons are labelled with the numbers only, 3 per row. `callback_data` is unchanged.
- [x] Multiple choice lists its options the same way.

## Task 2: close an answered question

- [x] A valid tap edits that message (`editMessageText`): original text, a blank line, `→ Yes` / `→ No` or `→ 2. <option>`, and no buttons. It happens before the agent resumes. The text stays within 4096 characters.
- [x] A tap on an expired question also removes its buttons (and still says it expired).
- [x] A failed edit never blocks the answer.

## Task 3: task lists

- [x] The Telegram-only prompt note asks that a task list be: a short count line (done of total), then one task per line marked ✅ done, ⬜ open or ➖ dropped, with a blank line between tasks.
