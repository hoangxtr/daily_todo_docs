# 0014: Google sign-in and our own bearer token

## Status
Accepted. Supersedes [0006](0006-no-login-for-now.md).

## Date
2026-12-10

## Context
The app is deployed, the API was open to anyone with its URL, and the owner wants anyone to be able to use it with a quick sign-in **[Owner]**.

## Decision
Google sign-in **[Owner]**. The backend verifies Google's ID token and issues its own 30-day token, sent as a bearer header: the frontend and backend are different sites, so cookies would be third-party **[Call]**.

## Alternatives Considered
An auth service (Clerk, Auth0, Supabase): one more dependency. An email sign-in link: slower and needs a mail service.

## Consequences
- Only Google account holders can sign in.
- The token lives in the browser's storage, so an XSS bug would expose it.
- A token cannot be revoked before it expires, except by deleting the user.
