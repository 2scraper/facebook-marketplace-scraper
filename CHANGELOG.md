# Changelog

All notable changes to this project are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and versions follow
[SemVer](https://semver.org/) as closely as a CLI toolkit can: a patch
release means "fixes", not that every flag and default is frozen — a fix
that changes a default is called out at the top of its entry.

## [Unreleased]

> **Behaviour changes.** A local browser run through `--proxy` /
> `--proxy-file` now sends one `HEAD` for `facebook.com/robots.txt`
> through the proxy before the browser starts: a gateway `407` or `402`
> ends the run with exit 5 and `<out>.latest_attempt.meta.json`
> (`status: failed`, `stop_reason: proxy_auth_failed`), leaving the data
> and `<out>.meta.json` as they were. Behind a local proxy, images,
> video/audio and web fonts are no longer downloaded (`--load-media`
> restores them). Nothing changes over `--cdp-endpoint`, with
> `--scraper-api` or with no proxy.
>
> **Proxy traffic budget.** A local browser run through `--proxy` /
> `--proxy-file` now stops once about 10 MB have gone through the proxy
> (`--proxy-budget-mb`, `0` = unlimited): the listings read so far are
> kept and the run exits 6 (5 with none), `stop_reason:
> proxy_budget_exceeded`. A proxied run that collects nothing now writes
> `<out>.latest_attempt.meta.json` with its outcome and byte count. Not
> applied over `--cdp-endpoint`, with `--scraper-api` or with no proxy.

### Added

- Proxy pre-check in all three browser engines. Any other answer, or a
  transport error, lets the run go on as before. Selenium checks the
  proxy without its password, as Chrome uses it there, and a `407` then
  says to allow your IP in the proxy's settings.
- Media blocking behind a local proxy: Playwright by resource type
  (`context.route`), Puppeteer by resource type over CDP `Fetch` (inside
  the interception that already answers a proxy password), Selenium by
  file extension (`Network.setBlockedURLs`). `<out>.meta.json` records
  `media_blocked`. New flag `--load-media` on every browser engine.
- Proxy traffic meter (`proxy_meter.py`) in all three browser engines, active
  only behind a local proxy: Playwright sums `request.sizes()`, Puppeteer
  and Selenium read CDP `Network.loadingFinished.encodedDataLength` plus the
  request sizes. It is an estimate of the tunnelled payload (TLS/`CONNECT`
  overhead not included). The sidecar records `proxy_bytes`,
  `proxy_budget_bytes` and `proxy_budget_exceeded`, and a proxied run ends
  with one `Proxy traffic: X.X MB of Y MB budget` line. New flag
  `--proxy-budget-mb` (default 10). The proxy pre-check's own `HEAD` is
  counted too.
- CI only: both canary runs pass `--proxy-budget-mb 10`; each writes
  `**canary**: proxy traffic X.X MB of 10 MB` (or `**canary (details)**`)
  to the job summary and fails with `::error::stopped: proxy budget 10 MB
  exceeded` when it hit the budget. The engine jobs run the meter against a
  stub proxy in a real browser.

### Changed

- CI only: the offline-checks job runs on `ubuntu-24.04` instead of `ubuntu-latest`, which moved to Ubuntu 26.04, where `actions/setup-python` has no Python 3.9 build. 3.9 stays the supported floor.
- Docker: the image installs `libatomic1` before Playwright. Recent Playwright releases' Node driver needs it to run `playwright install` at all, and the slim base image does not ship it, so the image build failed.
- CI only: both canary runs pass `--proxy-budget-mb 25` instead of 10 (measured 2026-10-21: the search run used 3.5 MB, the `--details` run 11.4 MB), and `.github/proxy_traffic_summary.py` reports the budget from each run's sidecar (`proxy_budget_bytes`, 10 MB fallback) instead of a fixed figure. The scraper's default budget stays 10 MB.
- CI only: a failed canary check now always ends with an `::error::` line. A run
  through the `FACEBOOK_PROXY` secret that exited nonzero used to end red with no
  annotation, and a missing or wrong output file showed only a traceback.
  The message notes that a proxy rejecting its credential (HTTP 407) shows
  up in Chromium as a navigation timeout (exit 5), not as a 407.
- CI only: the canary bills the `FACEBOOK_PROXY` exit, so it now runs weekly
  (Mondays 06:41 UTC) instead of daily; a manual dispatch still runs it.
- README: "no key, no proxy" is now stated as holding from a residential
  connection. The same search URL sends a datacentre address to the login
  page (exit 3; measured 2026-10-15 from a GitHub runner and 2026-11-05
  from a Hetzner server), so the Quick start and feature list say a cloud
  server or CI runner needs a residential `FACEBOOK_PROXY`.

### Fixed

- **A proxy's login is no longer printed in logs.** `ProxyEntry.masked()` showed a proxy as `login=***@host:port`, hiding the password but not the login, which for a 2Captcha proxy names the account. Logs that print the proxy in use, the canary's included, now show `***:***@host:port`. Seen 2026-12-02 in this family's public canary logs.
- Proxy traffic meter: Selenium and Puppeteer no longer count requests that never leave the browser. Chrome's new-tab page loads `chrome://` scripts (about 2.8 MB, seen through a stub proxy) that were reported as finished loads and added to `proxy_bytes`, enough to bring a run noticeably closer to `--proxy-budget-mb`. Only `http(s)` requests and responses are counted now. The block sent once the budget is spent is also handed to the page's own event loop, so it works when the budget runs out on another thread.

## [0.2.0] - 2026-10-15

> **Behaviour changes.** `puppeteer_scraper.py` and `selenium_scraper.py`
> now refuse a negative `--retries`, `--retry-delay`,
> `--delay-between-pages`, `--max-solves` or `--proxy-block-retries` with
> exit 2, as `playwright_scraper.py` already did (a negative `--retries`
> used to run no navigation at all and end exit 5). `FACEBOOK_URL` from the
> environment or `.env` no longer overrides a typed `--urls-file` or blocks
> a typed `--query`/`--category`. Replacing an existing output file keeps
> that file's permissions instead of resetting them from the umask.

### Fixed

- `FACEBOOK_URL` is a default only: a typed `--query`, `--category` or
  `--urls-file` wins over it, with a warning naming where it came from.
  Only a typed `--url` conflicts with `--query`/`--category`.
- The numeric flag validators are shared by all three engines.
- An output or sidecar file that already exists keeps its mode when it is
  replaced (0640 stays 0640); a new file still gets 0666 minus the umask.
- A run whose every record was refused by the parser, with nothing else
  wrong, reports `stop_reason: parse_error` (still exit 5) instead of
  `remote_api_error`.
- `diff_runs.py` refuses to compare a JSON run with a CSV run, where every
  number read as changed.
- The credential scan also reads ignored `.env.*` copies (`.env.bak`,
  `.env.local`; never `.env` or `.env.example`) and fails if it scanned no
  files at all.
- The Scraping Browser 401 message no longer says endpoint credentials last
  about a day; how long they live varies.
- Comments and check labels describe this repo's own evidence and state
  their rules directly instead of pointing at documents outside it.

- The daily canary no longer skips green without a proxy. A GitHub runner
  with no proxy was sent to the login page on 2026-10-15, so the canary
  needs the `FACEBOOK_PROXY` secret and fails with an error naming it when
  the secret is missing.

### Added

- CSV sidecars record `csv_cells_escaped`: how many formula-shaped text
  cells got the apostrophe prefix. Caller-supplied sidecar fields win over
  it.

## [0.1.1] - 2026-10-06

Text only — no change to what is read or written.

### Fixed

- `--max-solves` help: the local solver is disabled, so it caps nothing
  today (the README already said so); the landing pages no longer promise
  a browser-specific fingerprint (`--fp-tags` filters by OS only).
- The exit-code table lists every `stop_reason` a partial run can carry.
- --max-results help no longer says a search gives at most 24 (the tool paginates); README states the measured pagination limit instead of 'we have not found where the limit is'; the headline numbers say which were measured before pagination; TESTING and README tell the same story about sellers.

## [0.1.0] - 2026-10-06

First release: Facebook Marketplace, read logged out. Run live on
2026-10-06 with all three engines and the Scraper API mode (see
`TESTING.md`).

### Added

- Searches built from flags — `--query` or `--category` in a
  `--location`, with `--min-price`, `--max-price`, `--sort` and
  `--days-since-listed`, the site's own URL filters — or Marketplace
  search, category and listing URLs pasted with `--url` / `--urls-file`.
- One row per listing: title, price (number and as displayed), struck-out
  earlier price, city, state, listed time, main photo, sold / pending,
  category id, delivery types and, on vehicles, the mileage subtitle. The
  currency code only where the symbol names one currency.
- Pagination past the 24 a search embeds: the page's own next-page
  request, captured after a wheel scroll and sent again with each cursor
  (all three browser engines); stops at `--max-results`, the end, or
  Facebook's rate limit (partial, rows kept).
- `--details`: each listing's own page for its description, currency
  code, category, condition, photos, location text, shipping and status;
  a listing gone by then is kept from the search, marked `REMOVED`.
- Every page is opened with `locale=en_US`, so the site's own words are
  read in English whatever the machine's language.
- Nothing about sellers is ever written (a seller's name is sometimes
  sent; the suite checks it never reaches a row).
- `--scraper-api`: one 2Captcha Scraper API call per page, no browser.
- `diff_runs.py`: price drops, listings sold or changed; a listing that
  left the window a search shows is `left_selection`, one whose page is gone
  is `removed`.
- Offline suite on fixtures cut from real captures, a failure and
  recovery suite, CI on Python 3.9 and 3.12 with a wheel, Docker and
  per-engine job, and a daily canary that needs a `FACEBOOK_PROXY` secret
  and skips without one.
- Hardening found by live runs on 2026-10-06, shared by all three
  facebook-* repos: pyppeteer's browser cleanup is bounded (it could hang
  for 20+ minutes after a proxy closed the connection), a login page
  served under the asked-for address is a block (exit 3) recognised by
  its canonical link, and an empty Scraper API answer is retried as an
  API error.
- Hardening from a security review before release: an unparseable proxy
  line is reported without echoing it (it can carry a password); the
  pyppeteer engine answers only its OWN proxy's auth challenge, once per
  request, and cancels any other (a site's HTTP auth never sees the
  proxy's credentials); CSV cells that a spreadsheet would run as a
  formula are escaped (`csv_text_encoding: apostrophe-v1`, undone by
  `diff_runs.py`); output files and sidecars are replaced atomically.
