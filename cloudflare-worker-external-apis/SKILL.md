---
name: cloudflare-worker-external-apis
description: This skill should be used when building or debugging a Cloudflare Worker that signs a person in to Google (or another OAuth provider), keeps the refresh token, and calls outside APIs such as Google Calendar or Zoom, especially when two requests must not both succeed (bookings, reservations, limited stock) or when the Worker has to be tested end to end before any real account is connected. Covers least-privilege Google Calendar scopes, one-time sign-in links, a Durable Object as a one-at-a-time queue around slow outside calls, idempotent writes after a lost answer, a stand-in server under wrangler dev, and deploying with a custom domain. Trigger phrases include "google calendar worker", "calendar.events.freebusy", "calendar.app.created", "freebusy scope", "booking link", "double booking", "refresh token worker", "oauth callback worker", "invalid_grant", "zoom server-to-server oauth", "durable object lock", "blockConcurrencyWhile fetch", "wrangler dev integration test", "mock upstream api worker", "custom_domain wrangler".
---

# Cloudflare Worker that calls Google, Zoom or another outside API

Built once for a booking tool (2026-12-27). Facts marked **tested** were run; **docs** came from the vendor's pages; **open** is not proven yet.

## Ask for less access than the obvious scope

Google Calendar (docs, developers.google.com/workspace/calendar/api/auth):

| Need | Scope | What it can't do |
|---|---|---|
| Busy times on calendars the person can see | `calendar.events.freebusy` | No titles, guests or descriptions |
| Create events | `calendar.app.created` | Only touches calendars the app made itself |
| Create events on their own calendar | `calendar.events.owned` | Can also read their events: use only if the line above fails |

- `freeBusy.query` takes up to 50 calendars, and `calendar.freebusy` or `calendar.events.freebusy` is enough. `events.insert` accepts neither.
- A free/busy answer carries an `errors` list **per calendar**. Treat any error, or a missing calendar, as "unknown", never as "free".
- `sendUpdates=all` is needed for every guest to get mail; the default skips Google Calendar guests.
- Guests see the calendar's name as the host, so name the app's calendar after the person. **Open:** how that invitation looks in each mail client.
- An OAuth app in "Testing" issues refresh tokens that die after 7 days. Publish it, or use "Internal" on a Workspace domain.

Zoom: a Server-to-Server OAuth app needs `meeting:write:meeting:admin` and `meeting:delete:meeting:admin` (docs). The create call also
returns `start_url`, which starts the meeting as the host: never store, log or send it.

## Sign-in without pasting anything

1. An authenticated API call makes a one-use link (random, expires in 30 minutes).
2. Opening it burns the link, stores a random `state`, and redirects to Google with `access_type=offline&prompt=consent`.
3. The callback burns the `state` before anything else, exchanges the code, then checks three things: the granted `scope` holds everything
   asked for (people untick boxes), the email in `id_token` is the expected owner, and a `refresh_token` came back.
4. The refresh token goes straight into Durable Object storage. It never passes through a chat, a terminal or a file.

## One at a time, with a slow call in the middle

A Durable Object's storage is consistent, but it still accepts other requests while a `fetch` is waiting. Checking, calling Google, then
writing is therefore a race. Queue the whole operation:

```js
exclusive(fn) { const run = this.queue.then(fn, fn); this.queue = run.catch(() => {}); return run; }
```

- Use **one** object for everything that competes for the same resource, not one per link or user.
- Read the outside state again inside the queue. A cached read is fine for showing a page, never for the write.
- The provider may lag behind your own write, so also count what you wrote in the last few minutes.
- **Lost answers:** choose the id yourself (Google event ids accept `a`-`v` and digits, so a letter plus hex works). After any error, `GET`
  that id before telling anyone it failed. If the second resource (a Zoom meeting) is orphaned, delete it; if you can't tell, leave it.

## Test the real Worker before any account exists

`wrangler dev --local` plus a small Node HTTP server standing in for the providers. Every provider URL is read from `env` with the real one as
the default, so the test points them at `127.0.0.1`. Give the stand-in switches, and test at least:

- two requests for the same thing at the same moment, with a delay inside the provider's answer: exactly one wins
- ten taps on one button: one result
- the provider **saves but answers 500**, and the provider refuses outright
- one of several sources unreadable; the sign-in revoked (`invalid_grant`)
- a replayed sign-in link, a replayed `state`, the wrong account, a missing permission
- a post from another origin, script in a name field, a made-up id, each API key calling what it may not

Start `wrangler` with `detached: true` and end it with `process.kill(-pid)`, because it leaves child processes behind. Pass a fresh `--persist-to` directory for
each run. The local rate limiter works, so vary `cf-connecting-ip` or the suite trips it (tested).

## Deploying

- `"routes": [{ "pattern": "sub.example.com", "custom_domain": true }]` makes the DNS record and certificate during `wrangler deploy`. A token with Workers
  admin rights was enough, with no DNS permission (tested). Snapshot the zone before and after.
- `wrangler secret put NAME` reads stdin byte for byte: strip newlines first. Setting a secret on a deployed Worker takes effect at once.
- Answer `HEAD` like `GET` on pages people share, since link previews use it.
- Keep addresses and calendar ids in the object's storage through an admin call that never echoes them, not in the repository.

## Before asking the person to do their part

Count their steps, including the ones that come before "sign in": creating a cloud project, enabling an API, the consent screen, a client, and the same again for
every other provider. Say the total and the time **before** they agree. Look first for an app they already have that could be reused.
