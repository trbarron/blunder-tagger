# Agent guide

Picks chess games for [Blunder Watch](https://tylerbarron.com/blunder-watch) and loads them into the website's Redis by hand. The [README](README.md) has every command.

- **`load_games.py` writes to production.** Ask before loading or deleting, and show the `--dry-run` output first. Even a dry run connects to Redis.
- **Never print `REDIS_URL`** or commit `.env`.
- **Start with `--list`,** and load from the day after the last date. Dates are UTC. Games already loaded are kept unless you pass `--overwrite`, and past dates are skipped unless you pass `--include-past`.
- **A game expires 90 days after its own date,** so you can load as far ahead as you like.
- **The stored shape is shared with the website:** `StoredGame` in `app/contracts/blunderWatch.ts` in [tylerbarron-dot-com](https://github.com/trbarron/tylerbarron-dot-com). Change the website first.
- **Afterwards,** run `node scripts/check-blunder-watch-games.mjs` in the website repo. It also runs every Monday, and fails when less than two weeks of games are left.

There are no tests or CI here, so say what you ran.
