# Safety, in full

The [README](../README.md#safety) has the short version. This page has every check and every file.

## Where it runs

Dead Heat deletes and restores rows in the tables a race writes to, so it refuses to run unless all
of these are true:

- Rails is in the test environment
- the database's name has "test" in it as a word (`app_test`, `storage/test.sqlite3`,
  `db/test/primary.sqlite3`; not `contest_production`), and doesn't also name another environment
  (`test_scores_production`, `ab_test_development`). In an app with several databases, this goes for
  every one it writes to
- the database doesn't say it was set up for another environment (Rails records this in
  `ar_internal_metadata`)

It also refuses setups that would make its results wrong, and says what to change:

- a connection pool smaller than the number of racing requests + 1
- code reloading turned on
- `allow_concurrency` off
- the test still inside an open transaction
- a test environment that really delivers email (each raced request runs about 25 times)

If you use DatabaseCleaner, it steps aside for race tests and the tests the sweep chooses. When a race
is over, every table is back as it was, and the database connections have their usual settings.

## What it adds to your app

One route, `/__deadheat/ping`, in the test environment only. It answers with an empty 204 and does
nothing else; Dead Heat uses it to sign test users in through Devise. The `/deadheat` dashboard is
mounted by the installer for development only. It answers only requests from your own computer, only
in development and test, and only reads the results folder. Nothing is added in production.

Three things to know about the dashboard:

- A development server inside a container sees your browser as another computer and answers 403.
  `DEADHEAT_DASHBOARD_ALLOW_REMOTE=1` drops the "from this computer" check there. The page must still
  be asked for by a local name (`localhost`) or one your app accepts in `config.hosts`, and a script
  on another website still can't read it. Anyone who can reach that port can, though, so publish the
  port to your own computer only (`127.0.0.1:3000:3000`).
- A tunnel or port forward that adds no headers makes outside visitors look local, so don't put a
  development server that mounts the dashboard on the internet.
- `bin/deadheat report` gives the same page as a file, with no server at all.

## What it writes, and where

Everything stays on your computer. Dead Heat doesn't send anything anywhere and has no network code.

- `tmp/deadheat/`: results as JSON, the test logs of a sweep, and `report.html`. The installer adds this
  folder to `.gitignore`. Only the 30 newest runs are kept.
- `test/races/sweep/` (or `spec/races/sweep/`): one regression test for each race a sweep finds. It
  never overwrites a file that's already there.

The results hold what's needed to explain a race: the SQL the racing requests sent (with values, cut
short), the rows that differed, reply statuses and redirects, email recipients and subjects, job names
and arguments, and the addresses of outside HTTP calls. Request bodies, cookies and headers aren't
stored. Columns your app already hides from its logs with `config.filter_parameters` (passwords, tokens,
and in new Rails apps emails) show as `[FILTERED]`. That goes by column name and is a best effort, like
the log filter it follows: a secret in a column you don't filter, or inside a URL, is shown as it is. It's
test data, but treat the folder like `log/test.log` if your tests use real data.

To report a security problem, see [SECURITY.md](../SECURITY.md).
