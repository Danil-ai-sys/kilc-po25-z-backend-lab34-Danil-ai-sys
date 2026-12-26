# Report, lab 33

**Name: Sobar Danil**
**Group: PO 25-Z**

## PR

- My `redis` PR: https://github.com/Danil-ai-sys/kilc-po25-z-backend-lab33-Danil-ai-sys/pull/1

## Cache in /docs or Bruno

| # | Request | Status | X-Cache |
|---|---|---|---|
| 1 | `GET` one item | 200 | MISS |
| 2 | The same again | 200 | HIT |
| 3 | `PATCH` that item | 200 | none |
| 4 | `GET` it again | 200 | MISS |
| 5 | After 60 s with no requests, `GET` it again | 200 | MISS |

Why is line 4 not a HIT? One sentence.

`PATCH` calls `forget`, which deletes the cached copy, so the next `GET` reads the database again.

## On Render

- My `/health` address and its answer: https://lab33-api-64ma.onrender.com/health → `{"status":"ok","redis":"ok"}`
- `X-Cache` on the second GET of an item on Render: HIT

## Questions

Name one place in your code that changes an item or its actions and must call `forget`. What would users see if you forgot it there?

The WebSocket room in `app/routers/live.py` saves a new bid and must call `forget(lot_id)`. Without it, `GET /lots/{id}/bids` would show the old list without that bid for up to 60 seconds.

Lab 32, run D: with 4 processes, how many failed logins per minute could a bot try before this lab, and how many now? Why? Two sentences.

Before this lab a bot could try up to 20 passwords per minute for one name from one address, because each of the 4 processes counted 5 in its own memory. Now it can try about 5, because all processes read and write the same counter in Redis.

Free Redis on Render loses everything on a restart. Why is that fine for this lab, and what must never be stored only there? Two sentences.

The cache fills again from the database and the limit counters simply start from zero, so nothing important is lost. Users, lots, bids, password hashes and refresh tokens must never be stored only in Redis.
