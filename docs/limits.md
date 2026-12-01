# Limits, in full

The [README](../README.md#limits) lists the ones most people meet. This is the whole list.

## What the sweep can and can't see

- **Request and integration tests only.** Controller tests and browser (system) tests aren't swept.
- **Only what your tests reach.** The sweep checks the endpoints your tests call, and the coverage line
  says how many that is. On a large app it can be a small share (see
  [`bench/results.md`](../bench/results.md)).
- **Only requests that write to the database.** A request that only sends an email or calls another
  service isn't swept.
- **The same request twice.** That finds double clicks, retries and repeated webhooks. A race between
  two *different* requests needs a race test.
- **Limits only at the limit.** "100 seats", "5 uses": two requests at once cross a limit only when the
  test starts right below it (the last seat). From a test with room to spare, the sweep can't see that
  race. The scan still points at the code, and a race test settles it.

## What Dead Heat compares and restores

- **The main database.** In an app with several databases (`connects_to`), writes to the others aren't
  restored or compared; Dead Heat says so when it sees one.
- **Database rows, replies, emails, jobs and outside HTTP calls** (through WebMock). Not the return
  values of `r.run` blocks, not files, and not Redis or `Rails.cache` unless you reset them with
  `r.reset`.
- **Not the `sessions` table** or other tables Rails and common gems keep for themselves.
- **"Irreversible" is a judgement by name.** A duplicate email, a duplicate outside POST, or a duplicate
  job whose name suggests money, shipping or a message (`ShipOrderJob`, `ChargeJob`) gets the label.

## Running it

- **Threads, not processes.** Races between separate processes (several Puma workers sharing an
  in-memory cache) aren't modeled.
- **Each raced request runs about 25 times.** Anything it does outside the database happens that many
  times, so stub outside services in tests, as most suites already do. Dead Heat refuses to run when the
  test environment really delivers email.
- **Made for test databases.** It reads every table into memory when a race starts, and the tables the
  race wrote after each try, to compare and restore them. That's quick for test data and slow for a
  test database seeded with millions of rows.
- **PostgreSQL:** restoring rows needs a database user that may switch off foreign-key triggers (a
  superuser), the same as Rails' own fixtures.
- **SQLite:** supported. Rails 8 lets one SQLite write transaction run at a time, so fewer races are
  possible there, and Dead Heat reports what really happens.
- **If a run is killed hard** (`kill -9`, power loss) while a race is going, its rows can stay in the
  test database. `bin/rails db:test:prepare` resets it. Ctrl-C is fine.
- **"Broke in 18 of 20 tries" isn't how often it happens in production.** Dead Heat picks the timings
  most likely to collide, so the count says how reliably the test shows the bug, not how often real
  traffic would hit it. That depends on how far apart real requests arrive and how long the gap between
  the read and the write is ([`bench/results.md`](../bench/results.md#5-the-same-race-without-dead-heat)
  has an example).
- **Some findings need a person to judge.** Dead Heat shows exactly what differed. A "different result"
  can be on purpose: an app that de-duplicates log entries writes fewer of them when two requests arrive
  together. And the scan only lists suspects: it looks inside one method at a time and knows a fixed set
  of safe idioms.
