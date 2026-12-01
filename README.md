# Dead Heat

**Finds race conditions in Rails apps.**

A race condition is a bug that only shows up when two requests change the same data at the same time.
Each request is correct on its own; together they break it. A store has one shirt left, and two people
press Buy at the same moment:

```
Alice's request: "how many shirts?" → 1     ✓ enough
Bob's request:   "how many shirts?" → 1     ✓ enough
Alice's request: create order, set stock to 0
Bob's request:   create order, set stock to 0
Result: 2 orders for 1 shirt.
```

Nothing crashes, and every test passes, because tests send one request at a time. In production it
happens when someone double-clicks, a phone retries on a bad connection, or a payment provider sends the
same webhook twice. Then it's a support ticket that nobody can reproduce.

**Dead Heat makes those collisions happen in your test suite, on purpose and over and over.** It takes
the requests your tests already make and runs each one twice: first one after the other, then at the
same moment. If running them together leaves the database in a state that one after the other never
could, that's a race, and Dead Heat shows you:

- what went wrong, in plain words: "2 orders for 1 shirt"
- both requests' database queries side by side, in the order they ran
- the line of code that caused it, and the standard fix
- a test that fails until it's fixed, so the bug can't come back

**What it is:** a Ruby gem you add to a Rails app's test setup. It runs only in the test environment, on
the test database, on your own computer or in CI. It covers races in data your app keeps in its
database: stock, balances, counters, one-use codes, duplicate rows, a webhook or job processed twice.
It doesn't look for thread-safety bugs in plain Ruby objects or for slowness under load.

**Are the races it finds real?** Dead Heat doesn't change your app's code. It only decides when each
request starts, and sometimes makes one wait a few milliseconds, as a busy server does on its own. As a
check, the demo store's checkout race was reproduced with no Dead Heat code at all: on a real Puma
server, two plain `curl` "Buy" requests sold the last shirt twice in 20 of 30 tries when sent together.
The fixed version never did ([details](bench/results.md#5-the-same-race-without-dead-heat)).

**Does it work?** [Results](#results) has what was measured, with its limits.

*In racing, a dead heat is when two runners cross the line at exactly the same moment.*

## What it finds

A race needs a request that **reads** something, decides, and then **writes**, and a second request that
slips in between the read and the write. Almost every race in a web app has one of three shapes.

### 1. Check, then act

```ruby
coupon = Coupon.find_by!(code: params[:code])
return render(plain: "Already used", status: :unprocessable_entity) if coupon.used_at

Discount.create!(user: Current.user, coupon: coupon)
coupon.update!(used_at: Time.current)
```

Both requests pass the check before either one marks the coupon used, so both get the discount. The
same shape oversells the last item, takes a wallet below zero, and processes a payment webhook twice.

**Fix:** lock the row while deciding (`coupon.with_lock { … }`), or let the database check and change
in one statement: `Coupon.where(id: coupon.id, used_at: nil).update_all(used_at: Time.current) == 1`.

### 2. Read, add in Ruby, save

```ruby
review.update!(helpful_count: review.helpful_count + 1)
```

Both requests read 0, both add one in Ruby, both save 1. One vote is gone (a *lost update*).

**Fix:** let the database do the arithmetic: `Review.update_counters(review.id, helpful_count: 1)`.

### 3. Look, then create

```ruby
Follow.find_by(user: user, store: store) || Follow.create!(user: user, store: store)
```

Both requests look, find nothing, and both create one. `validates :email, uniqueness: true` is the same
shape hidden inside Rails. If a unique index catches the duplicate, the second request crashes with
`RecordNotUnique` instead, and the user sees an error page.

**Fix:** a unique index, plus `create_or_find_by!` or a `rescue ActiveRecord::RecordNotUnique`.

**Any of them can send something twice.** When the action also sends an email, queues a job or calls a
payment service, the duplicate goes out too. That can't be taken back, so Dead Heat marks these races
**irreversible**.

## Quick start

Dead Heat isn't on RubyGems yet, so add it to your `Gemfile` from this repository:

```ruby
gem "deadheat", github: "liiran/deadheat", group: %i[development test]
```

```bash
bundle install
bin/rails generate deadheat:install
bin/deadheat sweep
```

This is what it prints on the demo store in [`demo/`](demo), on PostgreSQL (shortened where marked `…`;
how many tries out of 20 show a race changes a little from run to run):

```
Dead Heat sweep (Minitest)
Recording the requests your tests make…
Found 23 write requests in 31 tests. Checking 23 endpoints, 20 tries each…

  ✓ POST /fixed/products/:product_id/buy no race found in 20 tries
  ✓ POST /fixed/coupons/:code/redeem   no race found in 20 tries
  …
  ✗ POST /products/:product_id/buy     Made twice: 2 new orders where one at a time there is 1  20/20 tries  [irreversible]
  ✗ POST /coupons/:code/redeem         Made twice: 2 new discounts where one at a time there is 1  17/20 tries
  ✗ POST /wallet/withdraw              Went below zero: wallets #5 balance_cents ended at -3000  18/20 tries
  ✗ POST /reviews/:id/helpful          Lost update: reviews #5 helpful_count went 0 → 1, one at a time 0 → 2  17/20 tries
  …
  ✓ 11 endpoints with no race found
  ~ 2 endpoints with different replies but right data
Checked 23 of the app's 28 write endpoints (82%) using its existing tests, with no setup.
10 races found (2 with side effects that can't be undone) in 1m 20s.
Regression tests written: test/races/sweep/post_products_product_id_buy_race_test.rb, …
Details: bin/deadheat report
```

Then `bin/deadheat report --open` for the details, or `/deadheat` while your app runs in development:

![A finding in the Dead Heat report: both requests read the coupon before either one wrote to it](docs/img/report.png)

## The four commands

| Command | Takes | What it does |
| --- | --- | --- |
| `bin/deadheat sweep` | minutes | Sends each write request your request/integration tests make twice at once. One test per endpoint (`--all` for every request). Writes a regression test for each race. |
| `bin/deadheat scan` | seconds | Reads the code (no database) and lists places that look racy: check-then-act without a lock, arithmetic done in Ruby, look-then-create, uniqueness without an index. Suspects, not findings. |
| `bin/rails test test/races` | seconds | Your race tests, including the ones the sweep wrote. They fail while the race is there. |
| `bin/deadheat report` | instant | The latest results as one HTML page. |

The sweep and race tests **run** the code, so they catch a race whatever its shape. The scan only
**reads** it: it is quick and reaches code no test calls, but what it lists still has to be checked.

## Race tests

For races between two *different* people (two buyers, one shirt), or code that isn't a request (jobs,
service objects), write a race test. It's a normal test file:

```ruby
require "test_helper"
require "deadheat/minitest"

class CheckoutRaceTest < Deadheat::RaceTest
  race "two buyers, one shirt" do |r|
    r.setup { @shirt = Product.create!(name: "Shirt", stock: 1, price_cents: 2500) }
    r.as(users(:one)) { post "/products/#{@shirt.id}/buy" }
    r.as(users(:two)) { post "/products/#{@shirt.id}/buy" }
    r.check("never sell more than we have") { Order.where(product_id: @shirt.id).count <= 1 }  # optional
  end
end
```

The same request twice, or code that isn't a request at all:

```ruby
race "the payment webhook arrives twice" do |r|
  r.setup { @order = orders(:unpaid) }
  r.twice { post webhooks_order_paid_path, params: { order_id: @order.id } }
end

race "two jobs charge the same order" do |r|
  2.times { r.run { ChargeOrderJob.perform_now(orders(:unpaid).id) } }
end
```

- **RSpec** works the same way: `RSpec.describe "Checkout", type: :race do … end`.
- **`r.as(user)`** signs the user in for that request's own session. Devise and Rails 8's `sign_in_as`
  work as they are; anything else is one line in `race_helper.rb`.
- **The `check` is optional.** Without it, Dead Heat already compares the data, the replies, the emails
  and the jobs with every one-at-a-time order.
- **The database is restored before every run.** For state Dead Heat can't see, such as Redis keys or
  `Rails.cache`, add `r.reset { Rails.cache.clear }`, or `Deadheat.configure { |c| c.reset { … } }`
  for every race.

When a race test fails, the message tells the whole story. This is the first test above, run on the demo
store (shortened where marked `…`):

```
Race: “two buyers, one shirt” broke in 18 of 20 tries (seed 50484, PostgreSQL 17)

  ✗ Broke the rule “never sell more than we have”  [irreversible] (18 tries)
      orders: 2 new rows (one at a time: 1)
      OrderMailer#confirmation queued 1 more time
      user 298486374 got 302 → /orders/:new (one at a time: 302 → /products/7)

    Why: Both requests read products before either one wrote to it (app/controllers/shop/checkouts_controller.rb:9), so each acted on a value the other was about to change.

    What happened in try 1 (no pauses):
          …
          8.5 ms  user 298486374 │ SELECT "products".* FROM "products" WHERE "products"."id" = 7 LIMIT 1  app/controllers/shop/checkouts_controller.rb:9
          9.2 ms  user 980190962 │ SELECT "products".* FROM "products" WHERE "products"."id" = 7 LIMIT 1  app/controllers/shop/checkouts_controller.rb:9
          …
         14.7 ms  user 980190962 │ INSERT INTO "orders" ("user_id", "product_id", "total_cents", …  app/controllers/shop/checkouts_controller.rb:15
         15.7 ms  user 298486374 │ INSERT INTO "orders" ("user_id", "product_id", "total_cents", …  app/controllers/shop/checkouts_controller.rb:15
          …

    Fix:
      • Lock the row while deciding: wrap the read-check-write in `record.with_lock { … }`, so the second request waits and then sees the first one's change.
      • …

  Reproduce: DEADHEAT_SEED=50484 bin/rails test test/races/checkout_race_test.rb:5
```

Both buyers read "1 left" (lines 8.5 and 9.2 ms) before either one wrote, so both orders went through.

## How it works

A race isn't in any one line. It's in the timing between two requests, so Dead Heat makes that timing
happen and judges the result with one rule: *two requests at once must leave the same result as
running them one after the other, in some order.* (Databases call this being serializable.) Anything
else is a race. That rule needs no knowledge
of your app, and it doesn't flag code that is properly locked, because locked code gives a
one-at-a-time result.

It's ordinary Ruby and Rails, with nothing done to the database's internals:

1. **Racing for real.** Each request runs in its own thread with its own database connection, and they
   start together. Ruby lets threads run while one waits on the database, so the queries really overlap.
2. **Small, targeted pauses.** Starting together isn't always enough. Dead Heat first watches a
   one-at-a-time run and finds each read that is followed by a write to the same table ("read the
   stock, then save the stock"). The first try has no pauses. Later tries widen that gap in different
   ways: every request waits after its read, one starts a little later (as the second click of a
   double click does), or small random pauses are added. The pauses come from a seed, so a run can be
   repeated (`DEADHEAT_SEED=…`).
3. **Comparing with one at a time.** From the same starting data it runs the requests one after
   another in every order, then together. If the together result matches none of them (rows, replies,
   errors, emails sent, jobs queued, outside HTTP calls through WebMock), it's a race. New ids,
   timestamps and random tokens are ignored.
4. **The same data every try.** It saves a snapshot after setup and puts back the tables that were
   written before each try. When it's done, every table is exactly as it was.
5. **The sweep** records which requests your tests make and which of them write, then reruns one test
   per endpoint. When that test reaches the request, Dead Heat copies its session, sends the request
   twice at once, and compares.

Dead Heat never says "safe". It says "no race found in 20 tries", because a timing bug can't be proven
absent.

## Results

Every number here can be rerun. The scripts, the commands and the full detail are in
[`bench/results.md`](bench/results.md). Timing bugs don't show up the same number of times in every
run, so a result measured more than once is given as a range.

### Known race bugs in real apps

Three well-known Rails apps each fixed a race bug. For each, a short race test was written from the
fix's commit. Does Dead Heat break the code from before the fix, and go quiet on the code after it?

| App | The bug | Code before the fix | Code after the fix |
| --- | --- | --- | --- |
| Lobsters | two stories from the same new site at once crashed on a unique index | broke in **17 of 20** tries | **100 of 100** tries match a one-at-a-time run |
| Spree | two orders at once each spent one gift card's whole balance | broke in **40 of 40** tries (160 spent from a 100 card) | **40 of 40** match |
| Mastodon | a client retrying a post published it twice | broke in **15–17 of 20** tries | the duplicate is gone in **40 of 40** |

- **These are reproductions of known bugs, not blind finds.**
- **Lobsters needed two fixes, and Dead Heat shows why.** After the first one the race still broke in
  1–4 of 20 tries. Lobsters fixed that gap four months later. One caveat: the pause that exposes the
  gap was added to Dead Heat while studying this bug. Without pauses it shows in 0 of 60 tries, with
  them in 10 of 60.
- **Mastodon's duplicate check is in Redis,** not the database. Running the code finds it all the same.

### Sweeping a whole real app with no setup

The sweep was run on all of Lobsters, using only its own request specs:

| Lobsters | Write endpoints its specs reach | Time | Flagged | Real, read by hand |
| --- | --- | --- | --- | --- |
| December 2024 (MariaDB) | 17 of 87 (20%) | 3 min 23 s | 9 | 7 |
| Today (Ruby 4.0, SQLite) | 25 of 90 (28%) | 7 to 10 min | 11 | 9 |

- **The sweep only sees what the tests reach:** a fifth to a quarter of the write endpoints here.
- **Not every flag is a bug.** Some were differences the app makes on purpose.
- **"Real" is one person's reading of Lobsters' code.** Lobsters hasn't been asked. Races that are
  still in today's code aren't described in this repository.

### The scan on a real app

The scan was run on Mastodon as it was in February 2026. It lists 127 suspects, and each one was read
by hand:

| Verdict | Suspects |
| --- | --- |
| **Real race** | **7** |
| The shape is there, but something else prevents the damage (a unique index, a lock) | 48 |
| Harmless: the result is the same either way | 32 |
| The scan misread the code | 26 |
| In a command-line task an administrator starts by hand | 14 |

- **All seven were then reproduced by running them,** one of them only in a narrower form than first
  judged. Mastodon hasn't been told, so they aren't described in this repository.
- **About 1 suspect in 18 is real,** so the scan's list is a list of places to look, not a list of bugs.
- **The reading was done by one person, the scan's author**
  ([the numbers](bench/results.md#6-the-scan-on-a-real-app-mastodons-127-suspects-read-one-by-one)).

### Compared with the tools Rails developers already use

**Corner Store** ([`demo/`](demo)) is a small Rails 8 store built for this comparison, with ten races
planted on purpose. Each has a **fixed twin**: the same feature with the race fixed. A tool that flags
a fixed twin is raising a false alarm. The app, its tests and Dead Heat were written by the same person,
so read this as a demonstration of what each kind of tool can see, not as an independent benchmark.

| Tool | What it does | Planted races caught | False alarms on the fixed twins |
| --- | --- | --- | --- |
| The app's own tests | Ordinary request tests, one per feature, all passing | 0 of 10 | 0 of 10 |
| [database_consistency](https://github.com/djezzzl/database_consistency) 3.1.2 | Compares models with the database schema | 3 of 10 | 0 of 10 |
| [active_record_doctor](https://github.com/gregnavis/active_record_doctor) 2.1.0 | Compares models with the database schema | 3 of 10 | 0 of 10 |
| Dead Heat scan | Reads the code for the three shapes | 10 of 10 | 0 of 10 |
| **Dead Heat sweep**, tests at their limits | Runs each request twice at once | **10 of 10** | **0 of 10** |
| **Dead Heat sweep**, tests with room to spare | The same | **7 of 10** | **0 of 10** |

- **The app's own tests catch nothing, and that's normal.** One request at a time can't race.
- **The two existing tools catch three:** the ones a missing unique index explains. The other seven
  are in controller code, which those tools don't read.
- **The sweep finds 10 or 7, depending on the tests.** Three of the races are limits, such as seats at
  an event. The same request sent twice only crosses a limit when the test starts right below it ("the
  last seat"). With 100 seats to spare, those three need a race test.
- **The scan's 10 of 10 is the weakest number here.** The same person wrote the planted races and the
  scan's rules. The fairer test is the real app [above](#the-scan-on-a-real-app): 7 real of 127 listed.
- **On SQLite the sweep finds 8, and that's correct.** Rails 8 lets one SQLite write run at a time, so
  two of the races can't happen there.

## Safety

- **It only runs on a test database.** Dead Heat deletes and restores rows in the tables a race writes
  to, so it refuses to run unless Rails is in the test environment and the database's name says "test".
- **It adds one route, in the test environment only** (`/__deadheat/ping`, which answers with an empty
  204). The `/deadheat` dashboard is mounted for development, and answers only requests from your own
  computer. Nothing is added in production.
- **Everything stays on your computer.** Dead Heat has no network code. It writes results to
  `tmp/deadheat/` (kept out of git) and regression tests to `test/races/sweep/` or `spec/races/sweep/`.
- **The results hold test data:** the SQL the racing requests sent, the rows that differed, email
  subjects, job names. Columns your app hides from its logs show as `[FILTERED]`.

Every check it makes and every file it writes: [docs/safety.md](docs/safety.md).

## Limits

- **Request and integration tests only.** Controller tests and browser (system) tests aren't swept.
- **Only what your tests reach.** The coverage line says how many endpoints that is. On a large app it
  can be a small share.
- **The sweep sends the same request twice.** That finds double clicks, retries and repeated webhooks.
  A race between two *different* requests needs a race test.
- **Limits only at the limit.** Two requests cross "100 seats" only when the test starts at the last
  seat. The scan still points at the code, and a race test settles it.
- **It compares database rows, replies, emails, jobs and outside HTTP calls** (through WebMock), in the
  main database. Not files, and not Redis or `Rails.cache` unless you reset them with `r.reset`.
- **Threads, not processes.** Races between separate processes aren't modeled.
- **Each raced request runs about 25 times,** so stub outside services in tests, as most suites do.
- **"Broke in 18 of 20 tries" isn't how often it happens in production.** Dead Heat picks the timings
  most likely to collide. The count says how reliably the test shows the bug.
- **Some findings need a person to judge.** A "different result" can be on purpose, and the scan only
  lists suspects.

The whole list: [docs/limits.md](docs/limits.md).

## Requirements

- Ruby 3.2 or newer (tested on 3.4 and 4.0)
- Rails 7.1 to 8.1
- PostgreSQL, MySQL, MariaDB or SQLite. On PostgreSQL the test database's user has to be a superuser,
  the same as Rails' own fixtures need.
- Minitest or RSpec

There's no CI yet. "Tested" means the commands below were run by hand on every combination: the gem's
tests on Rails 7.1, 7.2, 8.0 and 8.1, each on SQLite, PostgreSQL and MySQL, and on Ruby 4.0.

## Developing Dead Heat

Everything runs in Docker, so it works the same on Windows, macOS and Linux:

```bash
docker compose run --rm dev bundle install
docker compose run --rm dev bundle exec rake test             # SQLite, PostgreSQL and MySQL
docker compose run --rm dev bundle exec rake test:sweep       # sweep Corner Store end to end
docker compose run --rm -e DB=postgres dev ruby bench/tools_bench.rb
```

The demo app in `demo/` has its own Gemfile. `rake test:sweep` installs its gems the first time; to use
the demo or the benchmarks directly, run `docker compose run --rm dev bundle exec rake demo:bundle` once.

`BUNDLE_GEMFILE=gemfiles/rails_7_1.gemfile` (or 7_2, 8_0, 8_1) runs the tests against another Rails, and
`docker compose --profile ruby4 run --rm dev4 …` against Ruby 4.

Where the ideas come from:
- *Feral Concurrency Control* (Bailis et al., SIGMOD 2015) showed that most Rails apps check invariants in
  code rather than in the database.
- *ACIDRain* (Warszawski and Bailis, SIGMOD 2017) found these bugs in real e-commerce apps.
- Randomized scheduling (Burckhardt et al., ASPLOS 2010) showed that a few randomly placed delays find
  ordering bugs with a provable chance on every run.
