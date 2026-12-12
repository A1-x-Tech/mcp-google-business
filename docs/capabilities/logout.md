# Google Business Profile: Disconnect — MCP tool

**Google Business Profile MCP tool:** Deletes the locally stored login; the app's access at Google stays in place, and environment credentials are left untouched.

Technical name: `logout`

## What task it solves

> I want to disconnect this server from my Google account.

Removes the locally stored tokens so the server stops acting as that account. Nothing is revoked at Google: Google revokes access for the whole OAuth app at once, which would also disconnect every other server signed in with the same Google account through it.

## When to use it

Use it when handing the machine to someone else or when switching Google accounts. If a token may have leaked, `logout` is not enough: remove the app's access at https://myaccount.google.com/permissions, then log in again. Check [`auth_status`](./auth-status.md) first to see what is about to be removed.

## What to provide

No parameters.

## What it returns

Whether stored data was removed, whether environment credentials remain in effect afterwards, and a note on removing the app's access at Google.

## What changes in Google Business Profile

No Google Business Profile data changes. The local credentials are deleted irreversibly; nothing is revoked at Google. To remove the app's access too, use https://myaccount.google.com/permissions, which signs out every server that uses the same OAuth app with this account.

## Example request

> Disconnect Google Business Profile and delete the saved credentials.

## Errors and limitations

Marked destructive because deletion cannot be undone — reconnecting means walking through [`start_login`](./start-login.md) and [`finish_login`](./finish-login.md) again. Credentials supplied through `GOOGLE_BUSINESS_*` environment variables keep working: those live in the MCP client's configuration and must be removed there.

## Related MCP tools

- [Connection status](./auth-status.md) — `auth_status`
- [Start the login](./start-login.md) — `start_login`
- [Finish the login](./finish-login.md) — `finish_login`

## Technical details

- **Impact:** destructive operation
- **Group:** Connection
- **Source:** `logout` registered by `@a1-x-tech/mcp-google-auth` via `src/tools/auth.ts`
- [Full technical reference](../TOOLS.md)
- [All MCP capabilities](./index.md)
