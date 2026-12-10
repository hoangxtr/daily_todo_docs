# 0015: `user_id` on every document

## Status
Accepted

## Date
2026-12-10

## Context
Users must not reach each other's data.

## Decision
`tasks`, `comments` and `assistant_threads` carry `user_id`, passed explicitly to every query **[Call]**. Conversation state is keyed by thread id, so the thread row's owner is checked before it is read.

## Alternatives Considered
One database per user: automatic isolation, but the free Atlas tier caps databases and collections at about a hundred users.

## Consequences
Every new query must filter by `user_id`; tests with two users have to show it.
