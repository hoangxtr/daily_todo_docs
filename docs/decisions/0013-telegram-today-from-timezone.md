# 0013: Telegram's "today" comes from a stored timezone

## Status
Accepted. Extends [0004](0004-dates-as-strings-client-today.md) for Telegram only.

## Date
2026-12-10

## Context
0004 has the client send "today". A Telegram message carries no local date or timezone.

## Decision
The owner sets a timezone in the chat with `/timezone` **[Owner]**. The server works out today from the current time and that timezone. No default: until it is set, the assistant does not run. **[Call]**

## Alternatives Considered

### A server setting (`TIMEZONE` in `.env`)
- Rejected: changing it while travelling means editing the host's settings.

## Consequences
- The web is unchanged.
- The owner has to send `/timezone` again after moving to another timezone.
