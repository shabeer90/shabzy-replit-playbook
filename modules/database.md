# Database and sign-in

For projects with a database, sign-in, admin or payments. Rules 3, 4, 6 and 10 in [PLAYBOOK.md](../PLAYBOOK.md#the-rules) are the rules; this is the baseline that goes with them. A project doesn't need this file until it gets one of those, and changes to them are Bets (the `lane` skill).

## Database (Supabase)

- Write `schema.sql` before the first table exists. Enable RLS on **every** table and write a policy for each role.
- **Anon:** SELECT only, on the columns the page needs (column-level `GRANT`). No INSERT policies unless the feature needs one.
- **Service role:** only server-side, only in jobs and admin routes.
- Check the live state now and then: `select * from pg_policies;` and the column grants. The repo SQL and the live DB drift apart.
- A schema change on an external database is applied on its own, not by pulling code. When a save fails after the work succeeded, report which stage failed, and check the reviewed migration against the database it's meant for.
- Every table that records an event (clicks, requests) needs a retention rule and an index on the time column.
- Keep `docs/stores.md`: every place user data lives (tables, storage buckets, logs, caches, third-party services), the key that ties a row to its user or customer, and how it's deleted. A deletion request is checked against this list, not memory.
- A fact the app publishes or acts on records its origin, set by the server, never by whoever writes it: observed (read from the source), confirmed (a person checked it), reported (someone said so) or inferred (worked out, including by a model). A correction is a new row that supersedes the old one, not an edit.
  *Borrowed from panaversity/learn-ai-native-startup; not yet tried on a project.*

## Admin and sign-in

Check before launch. A signed session token with an expiry. Rate-limited login. Middleware, plus a check in every route and layout. `SameSite=Strict`, `Secure`, `HttpOnly`. Re-check access when the user returns to the tab, reconnects, and every few minutes while it's open. While that check runs, or if it fails or can't reach the server, hide confidential screens, cancel private requests and clear private caches. Keep unsaved drafts only if the check confirms the same account.
