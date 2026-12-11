# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

**Turnushjelper** is a Flask web app for transit shift workers (Oslo/OSL) to manage their shift schedules ("turnus"). Workers can browse the shift rotation schedule, mark favorites, build a personal schedule, and generate an application form for shift preference.

## Commands

**`python`, `pytest`, and `alembic` are NOT on PATH on the dev machine — always use the `venv/bin/` prefix.**

```bash
# Run development server (port 8080; debug off unless FLASK_DEBUG=true in .env)
venv/bin/python run.py

# Run all tests
venv/bin/pytest

# Run a single test file
venv/bin/pytest tests/test_favorites_service.py

# Run a single test or class
venv/bin/pytest tests/test_auth_service.py::TestVerifyPassword::test_correct_password_returns_true

# Stop on first failure, no output truncation
venv/bin/pytest -x -s

# Database migrations
venv/bin/alembic upgrade head          # apply all pending migrations
venv/bin/alembic current               # show current revision
venv/bin/alembic downgrade -1          # roll back one migration
venv/bin/alembic revision --autogenerate -m "description"  # generate from model changes
```

**Do not run the full test suite (`venv/bin/pytest` with no path) until the user has said the changes are tested and OK.** They test by hand first. Until then, run at most the test file or single test that covers what you changed. This overrides the full-suite runs in the `execute-brief` and `import-rutetermin` skills (the baseline before starting, after each task, and at the finish): skip them and say in your report that you skipped them.

## Environment Setup

Copy `.env.example` to `.env`. Minimum required for local dev:

```
SECRET_KEY=any-random-string
DB_TYPE=sqlite
SQLITE_PATH=./dummy.db
```

**First-time admin:** there is no default admin password — a fresh database
does not auto-create an `admin`/`admin` account. Bootstrap the first admin via
`docs/guides/ADMIN_BOOTSTRAP.md` (set a strong `DEFAULT_ADMIN_PASSWORD` for one
startup, or run the one-off `create_user(..., is_auth=1)` command).

## Architecture

The app follows a strict three-layer pattern: **Routes → Services → Database**.

```
app/routes/       ← Flask blueprints (HTTP, no business logic)
app/services/     ← Business logic (called by routes)
app/models.py     ← SQLAlchemy ORM models
app/database.py   ← Engine + get_db_session()
```

Blueprints registered in `app/routes/main.py`: `auth`, `shifts`, `admin`, `api`, `downloads`, `minside`, `registration`.

### Database Session Pattern

The project uses **raw SQLAlchemy sessions**, not Flask-SQLAlchemy's `db.session`. Every service function follows this pattern:

```python
def some_service():
    db_session = get_db_session()
    try:
        # ... do work ...
        db_session.commit()
        return result
    except Exception as e:
        db_session.rollback()
        return error
    finally:
        db_session.close()
```

Never use `db.session` — it does not exist here.

### Two User Classes

- `DBUser` (SQLAlchemy model, table `users`) — ORM object stored in DB
- `User` (Flask-Login `UserMixin`) — lightweight wrapper used in `current_user`. `is_auth=1` means admin.

`current_user.is_admin` maps to `DBUser.is_auth`. Use `@admin_required` from `app/decorators.py` (includes `@login_required`).

### Turnus Data

Data files live in `turnusdata/{year_id}/` — **outside `app/`, never served directly**. Always reach them through `AppConfig.turnusfiler_dir`, never by building a path from `AppConfig.static_dir`:
- `turnus_schedule_{ID}.json` — full schedule
- `turnus_stats_{ID}.json` — stats/dataframe
- `double_shifts_{id}.json` — double shift data

Active turnus set is stored in `TurnusSet` table (`is_active=1`). `DataframeManager` in `app/utils/df_utils.py` loads and caches the JSON into a pandas DataFrame. `TurnusSet` rows store **absolute** paths, so relocating the data store strands them — `DataframeManager` falls back to the conventional location and logs a warning; `scripts/repoint_turnus_paths.py` makes the DB truthful again.

**Nothing under `app/static/` is authenticated.** The data store moved out of it on 2026-07-29 (Phase 3 item 8): while it lived there, `api.get_shift_image` and `downloads.download_pdf` were `@login_required` but the identical bytes were fetchable at `/static/turnusfiler/…` with no session — protection that didn't protect. `app/static/` now holds only css/js/img. **PII files** (`medlemsliste.xlsx`, `ansinitet.pdf`, `innplassering_{YEAR}.pdf`) live in `instance/protected/` via `app/utils/protected_paths.py` (`AppConfig.protected_dir`). Both rules are enforced by `tests/test_protected_files.py` — note the PII half is a filename denylist and fails open on unanticipated names; the structural guard (no data store under static) is the one that can't.

The schedule JSON is an abstract 6-week rotation with no calendar dates. The only calendar-date source is the Excel template `turnusnøkkel_{YEAR}_org.xlsx` (sheet `Turnusnøkkel`, 6 groups × 8 rows). A worker on linje `j` follows rotation week `((g + j - 1) % 6) + 1` during nøkkel group `g`.

The weeks run **column-major**: each column, top to bottom, is six consecutive weeks, and the next column carries on. A rutetermin rarely starts in group 1, so the grid is staggered. R26 is H–P throughout; R27 starts in group 5 and spans H–Q (groups 1–4 in I–Q, 5–6 in H–P, plus labels with no dates under them). That is the employer's layout, not a broken file, and the page and mintur must show it **exactly as the Excel does**. Every reader takes one span for all groups from `turnuskalender.grid_columns`. Slicing per group put groups 5–6 a week out of line on the R27 page, and a fixed H–P made mintur and the iCal export drop 29.11–12.12.27 (fixed 2026-10-30). Guarded by `tests/test_nokkel_layout.py`, which compares the page and mintur with the Excel cell by cell.

### Turnus Data Sources & Ingestion

- **Primary source is the "Timeskjema" export** (decided 2026-07-08). The parser is on `main` — `app/utils/timeskjema_parser.py`, tests in `tests/test_timeskjema_parser.py`, fixture at `tests/fixtures/timeskjema_sample.xls`. The employer's `.xls` export is **not real Excel** — it is tab-separated ISO-8859-1 text. The PDF scraper (`ShiftScraper`, hardcoded pixel bounding boxes) is the cross-verification and fallback path only; do not invest in the pixel-extraction engine.
- **`validate_turnus_json`** (`app/utils/pdf/scraper_validator.py`) is the single source-agnostic gate every ingestion path passes — harden the validator, not the extractors. Consumers (e.g. kompdag counting) require string week/day keys (JSON round-trip form); in-memory parser output has int keys — always go through the written JSON.
- **Cross-source verification must never hard-fail on inequality** — sources can be different planning revisions. Verified example: the two R26 sources in `turnusdata/r26/` differ in 20 of ~2,394 day-cells (`Oslo R26 etter listemøte.pdf`, printed 09.10.2025, vs the later `R26 endelig.xls`) despite carrying the same dataset label. Render a diff for admin adjudication instead of failing.
- **Timeskjema TSV parsing traps**: accounting-week grouping (Sunday-night shifts are listed in the next week's Sum-uke block), a trailing station-summary section with its own `Totalsummer` row, `&` suffixes on values, and the `Ruteterminperiode:` header being wrong (use the `Rutetermin:` dates).
- **Hours cross-check calibration**: `kl_timer` = paid time after unpaid-break deductions; the raw sum of shift spans is always ≥ `kl_timer`, by 0 to ~10h. Hence the one-sided band `_HOURS_TOL_LOW`/`_HOURS_TOL_HIGH` in `scraper_validator.py`. `tj_timer` (service hours) is much larger and not usable as an anchor. Re-run the calibration against committed R25/R26 data before retuning these tolerances — never assume summed spans equal `kl_timer`.
- **Strekliste PNGs**: ruler/crop geometry auto-calibrates per page from the PDF's printed 0–23 hour header (`compute_page_geometry` / `get_hour_label_positions` in `app/utils/pdf/strekliste_generator.py`, with the legacy hand-calibrated constants as fallback; golden anchors for r26 in `tests/test_strekliste_geometry.py`: hour 0 at x≈103.5, hour 23 at ≈793.5, 30 pt/hour). The PNGs are generated files (not in git), so **stale PNGs from the previous PDF look correct until someone regenerates** — always regenerate after any streker-PDF swap. If a future PDF misaligns, check `get_hour_label_positions` against it rather than re-tuning the fallback constants.
- **The strekliste PDF is split by stasjoneringssted at upload.** The employer's "ALLE" edition holds every depot (R27: 159 pages, 13 stations, OSL is 67 of them); a turnus set belongs to one station. Upload reads each page's `Stasjoneringssted:` header (`find_stations`), asks which station to keep when there is more than one (`/admin/strekliste-stasjon/<id>`, OSL preselected), and stores those pages as `{rxx}_streker_{STED}.pdf` with the full file beside it as `{rxx}_streker_alle.pdf`. `get_paths` reads the station file and falls back to the pre-split `{rxx}_streker.pdf`, so older sets need no renaming; `_alle` and a pending `_opplastet` are never read. Generating from the full file on staging (2026-10-27) rendered 960 images, parsed 1 084 duties from every depot into R27, and ran past the worker timeout. Guarded by `tests/test_strekliste_stasjon.py`.
- **Regeneration runs as its own process, never inside a request.** Images, double-shift scan and parse take about a minute locally and several on the servers (2 vCPU, sync workers). Inside the request, gunicorn killed the worker partway: at 30 s for r26 until `--timeout 300` was added, then past 300 s for the "ALLE" PDF. Now "Generer" calls `strekliste_job.start` (`app/services/strekliste_job.py`), which spawns `scripts/generate_strekliste.py` in its own session (output in `app/logs/strekliste_generering.log`) and returns 202; the page polls `strekliste-progress`, which reads `streklister/.generering.json`, so the poll may land on either worker. An flock on `.generering.lock` marks a run in progress: the button and the CLI cannot overlap, and since the OS drops the lock when the process dies, a killed run shows as failed instead of leaving the button stuck. `systemctl restart` stops a run in progress (same cgroup). The CLI (`venv/bin/python scripts/generate_strekliste.py --year RXX`) runs the same `strekliste_job.run`. Worker timeouts land in `/var/log/turnushjelper/error.log`, **not** journald. Guarded by `tests/test_strekliste_job.py`.

  A `force=True` run builds into a sibling `.png-gen-*` temp directory and swaps it in only once every image is written (`_swap_in`), so **an interrupted run leaves the existing images untouched** rather than destroying them — that holds even for a SIGKILL, which no `try/finally` could catch. Verify with `ls turnusdata/r26/streklister/png | wc -l` — r26 must be **423**; 492 means the wrong PDF edition (want md5 `9091cf5ee5b1fd5db797a6dc3ccf6888`). Per-shift failures do *not* abort the run: they collect in `result["errors"]`, which the CLI prints and the admin dialog counts. Guarded by `tests/test_strekliste_atomic_swap.py`.
- **Strekliste as data** (`app/utils/pdf/strekliste_parser.py`, tables
  `strekliste_dagsverk` / `strekliste_aktivitet`, `app/services/strekliste_service.py`).
  The streker PDF is vector text: every label has exact coordinates, segment
  boundaries are drawn lines, and the activity *type* is a tiled pattern image
  that the page's own legend also uses (matched by tile bytes, learned per
  page). The parser is pure and deterministic — no OCR, no LLM — and reads
  the hour axis per page (19.5 pt/h in the "med beregninger" edition, 30 pt/h
  in ours; never hard-code it). It runs in the strekliste generation job
  (`strekliste_job.run`, started by the admin "Generer" button) beside the
  double-shift scan, replaces the turnus set's rows wholesale, and
  `scripts/export_strekliste.py --year R26` writes `turnusdata/r26/strekliste_R26.json.gz`
  for nlfstreik (which imports it into `dagsverk_mal`). Layout rules the
  parser depends on, all verified on real rows and pinned by
  `tests/test_strekliste_parser.py` with single-page fixtures under
  `tests/fixtures/strekliste/`: labels above the bar are left-aligned on their
  start boundary or centred; station labels below are right-aligned on their
  arrival boundary, and when pushed aside a leader tick marks that boundary;
  the `43'` marks are the minute-of-hour at a boundary (a self-check, not a
  duration); superscripts glue to the word on their line; a `+24t` sub-row
  continues the duty after midnight and a train crossing it is merged into
  one activity; a label the generator cut at a page edge (`OSL`→`OS`,
  `2275`→`227`) is dropped with a warning rather than stored. A label that
  names the activity (Tilsyn, Skjøting, Deling, Utt, Gangtid, Fra/Ins…)
  outranks the tile it is drawn with — `type` is the keyword, `monster` the
  tile. Unlabelled Togaktivitet legs inherit the train of the leg before them
  (the number is printed once, the stops are not). Every unresolved case is
  a warning on the duty (`advarsler`), never an exception; ~35 of 463 duties
  carry one in r26, all genuine print quirks. A row marked `<<` is a double
  duty (3006<<3007: one in the afternoon, the other next morning, each with
  its own kjøredager line) and is split into two duties that carry
  `dobbelt_tur`. **Before trusting a parse, read the review report**:
  `scripts/strekliste_gjennomgang.py --year R26` writes
  `turnusdata/r26/streklister/gjennomgang_r26.html` (not for git, not served)
  with every duty's PNG above the rows read from it, warnings first — the
  duty-number join rule and the double-duty split were both found there, not
  by the tests.
- **Never seed a real `year_identifier` in tests that delete a turnus set.** `admin.delete_turnus_set` calls `strekliste_generator.delete_all_images(version)`, which resolves through `AppConfig.turnusfiler_dir` — a test using `"R26"` deletes the committed 423 PNGs on every run, silently (they are gitignored, so `git status` stays clean). `tests/test_turnus_set_delete_guard.py` uses `FAKE_YEAR = "T99"` *and* an autouse fixture repointing `turnusfiler_dir` at `tmp_path`.
- **Per-shift `tj_timer`** (the `.xls` `Tj.t` on each work cell, `""` on other days) is what the Min Tur reduced-position plan runs on; a set without it hides the feature. New imports get it from the parser. Sets imported earlier get it from `scripts/backfill_tj_timer.py --year RXX [--write]`, run per host, not from "Oppdater", which also rewrites the stats and can delete favorites and choices. The script has no database connection, is a dry run by default, refuses on any mismatch with the `.xls`, and keeps a `.bak-<timestamp>`. Guarded by `tests/test_tj_timer_backfill.py`.

### Rutetermin changeover

- **Mintur follows the driver's innplassering, not the active set**
  (`_pick_record` in `app/routes/shifts/mintur.py`, decided 2026-10-20). It
  shows the newest set the driver is placed in, with `?sett=<id>` to view an
  older one and a switch on the page when there is more than one. So
  activating R27 in October does not move anyone's mintur to December; it
  moves the day the R27 innplassering is imported. The navbar "Min tur" link
  likewise checks any set. "Active" only means the set turnusliste,
  favorites, oversikt and søknadsskjema work on.
- **`TRANSITION_NOTICE`** in `.env` (read at request time, empty by default):
  when set, those four pages render `transition_notice.html` with the text
  instead of the old set, via `transition_notice_response()` in
  `app/routes/shifts/__init__.py`. Mintur and the set dropdown are unaffected.
  Remove the line and restart when the new set is active. Guarded by
  `tests/test_transition_notice.py`.

### Email to all users

Admins write, test and send from `/admin/epost` (`app/routes/admin/broadcast.py`,
`app/services/broadcast_email_service.py`). The send runs as its own process
(`scripts/send_broadcast_email.py`, output in `app/logs/broadcast_email.log`), with
its state in `broadcast_emails` and `broadcast_recipients`, so a poll may land on
either worker and a stopped or killed send can carry on ("Fortsett").

- **`BROADCAST_RECIPIENTS` in `.env` is off by default, because staging is a copy of
  production and holds real addresses.** Empty sends only tests, a comma-separated
  list sends only to those addresses (staging), and `all` sends to everyone
  (production only). The job checks it too, not just the page.
- **Recipients come from `eligible_users_query`, not `is_registered`**, which also
  covers unverified accounts, drivers locked out as not on the NLF list and accounts
  whose "email" is a username. Each recipient is checked again right before sending,
  which is what honours an unsubscribe made during a send.
- **Someone in flight when the process dies is never retried.** Their row is left in
  `sending`, the next run marks it `unknown`, and a duplicate counts as the worse
  mistake. Failed rows are retried on "Fortsett".
- **The job has no Flask app context**, so `render_template` and `url_for` don't work
  there. Templates go through the service's own jinja2 environment, and the request
  passes `--base-url`.
- **The unsubscribe link only opens a page, and its button posts.** Mail scanners
  follow links, so a GET that unsubscribed would opt people out unasked.
- Recipient rows hold no address and are deleted when a send ends. Only the counts
  stay. `app/templates/personvern.html` describes this and names Mailgun.

Guarded by `tests/test_broadcast_email.py`.

### Kompdager

All logic lives in `app/utils/kompdag_utils.py`. A kompdag is generated when a rostered fridag falls on a helge-/høytidsdag (overenskomsten §5.13.1). Holiday dates are **computed** (fixed dates + Easter-offset formula in `_easter()`), never read from the Excel's red font (which is manually colored and incomplete) and never fetched externally. Counting rules (all user-confirmed):

- `X`, `O`, `T` fridager trigger a kompdag; blank days **adjacent to a night shift** (any shift crossing midnight, including e.g. 15:35–00:20) do not — they are the sleep-off part of the shift span. Adjacency wraps across the rotation (week 1 day 1 ← week 6 day 7).
- Holidays falling on a **Sunday** never trigger (so 1. påskedag and 1. pinsedag never do; 17. mai doesn't in years when it's a Sunday).
- Holidays **after 12. desember of the rutetermin's final calendar year** belong to the next rutetermin and don't count. A rutetermin spans two calendar years (R26 = des 2025 – des 2026), so holidays are unioned across both years — jul in the *leading* December counts.

Display vs counting: the red date marking in turnusnøkkel/mintur uses the **full** holiday set (`get_holidays_for_dates`); only the count applies the exclusions (`get_kompdag_holidays`). Counts are per linje (they differ a lot between linjer). Shown as badges on the linje buttons in turnusnøkkel, as `Kompdager (maks)` = `"4 (L1)"` in turnusliste/favorites, and as the exact count for the user's linje in mintur. When the nøkkel Excel is missing, `count_kompdager()` returns `None` → templates show `–`/hide badges (never fake zeros).

Reference counts (asserted in `tests/test_kompdag_routes.py`): OSL_01 R26 = `[4, 1, 3, 2, 2, 4]`. If counting rules change, re-derive these before updating the tests.

### Caching

Flask-Caching (in-memory, simple). Key patterns:
- `tour_state_{user_id}` — 60s
- `has_min_turnus_{user_id}` — 60s
- `pdf_downloads_{year_id}` — 300s
- `turnus_data_{turnus_set_id}` — loaded in DataframeManager
- `kompdager_{turnus_set_id}` — 3600s, per-linje kompdag counts

When modifying a user's DB columns, invalidate the relevant cache keys.

**The two data caches follow their files, so an import needs no restart.**
`turnus_data_*` and `kompdager_*` store a fingerprint (size + mtime, `files_fingerprint`
in `df_utils.py`) of the schedule, stats, `double_shifts` and nøkkel files they were
built from, and every worker rebuilds its entry when that changes. Before
2026-10-28 an Oppdater, Generer or nøkkel upload cleared only the worker that served
it and the other kept the old data for up to an hour, so every import ended in a
restart. A cache keyed on anything derived from those files must carry the
fingerprint too. Guarded by `tests/test_turnus_cache_freshness.py`. The active set
(`get_active_turnus_set`, memoized 60 s) still lags up to a minute after a switch.

**Rendered pages are never cached.** `/turnusliste` and `/oversikt` were cached per
user until 2026-07-28; because SimpleCache is per-process and production runs 2
gunicorn workers, an invalidation only ever reached one worker, which cost two
stale-favorites bugs and a query-string key collision. They render in 33 ms / 17 ms
with the data caches warm, so the cache bought little and made every writer of user
state responsible for invalidating it. Do not reintroduce a per-user page cache; if a
page ever needs caching, key it on the turnus set alone. Guarded by
`tests/test_view_freshness.py`.

### Frontend

`app/static/js/main.js` is the ES module entry point, importing from `app/static/js/modules/`. Each module is a class. CSS is organized in `app/static/css/` by `base/`, `components/`, `layout/`, and per-feature files.

UI language is **Norwegian**. Code and comments are in English.

**Static URLs are versioned; keep it that way.** nginx on both hosts serves
`/static/` itself with `Cache-Control: max-age=2592000` (30 days), while pages
are `no-store`. With unversioned URLs, browsers ran old cached JS against new
markup after a deploy. That blanked the strekliste modal on staging
(2026-10-25), and dev never shows it because Flask's own static route sends
`no-cache`. So `create_app()` passes `static_folder=None`, and
`app/utils/static_assets.py` serves the `static` endpoint at
`/assets/<version>/<path>`, where the version fingerprints every file under
`app/static/` (path, size, mtime), recomputed per request.
- Always link assets with `url_for('static', ...)`. Relative ES-module imports
  and CSS `@import`s inherit the versioned prefix. An absolute `/static/...`
  path bypasses versioning and stays stale for up to 30 days. Three image paths
  in JS still do this, and the unversioned `legacy_static` route keeps them
  working in dev.
- Don't restore Flask's default static route. Don't move the prefix under
  `/static-...` either, because nginx's `/static` rule may match it.
- Asset requests get a null session (`sa_session_interface.open_session`
  matches the path). Without it, each of the ~28 files a page loads cost a
  session SELECT, an UPDATE and a `Set-Cookie`.

Guarded by `tests/test_static_assets.py`.

## Code Style

- Norwegian UI text, English code/comments
- **Two themes, and the blue one is the app.** The signed-in shell is blue —
  navbar gradient `#3b82f6 → #1e3a8a` (`css/components/navbar.css`), with
  `--color-primary: #3b82f6` in `css/base/variables.css`. Use the variable, not a
  literal. The purple gradient `#667eea → #764ba2` survives only on the auth
  pages (`auth.css`, `register.html`, `forgot_password.html`), `mintur.html` and
  `turnusnokkel_print.html`. New in-app UI is blue; reaching for purple because
  this file used to call it "the theme" is how off-brand hardcoded hexes get in.
- CSS classes: `.modern-card`, `.card-header-modern`, `.form-control-modern`
- Pages extending `base.html` use `{% block extra_css %}` for additional CSS
- Standalone pages (login, register) link CSS directly in `<head>`
- Bootstrap 5 + Bootstrap Icons (`bi-*`)
- No inline `<style>` blocks — shared CSS files only

## Testing

Tests use an **in-memory SQLite database** with per-test transaction rollback (never persists state). Three fixture layers in `tests/conftest.py`:

- `db_session` — raw SQLAlchemy session for inserting seed data directly
- `patch_db` — also monkeypatches `get_db_session` in all service modules; **required when calling service functions**
- `client` — Flask test client with CSRF disabled, depends on `patch_db`

Pre-built fixtures: `sample_user` (regular, `is_auth=0`), `admin_user` (`is_auth=1`) — both return `{"id", "username", "password"}`.

```python
# Service test pattern
def test_something(patch_db, db_session):
    ts = TurnusSet(name="T26", year_identifier="T26", is_active=1)
    db_session.add(ts); db_session.commit()
    result = turnus_service.get_active_turnus_set()
    assert result["name"] == "T26"

# Route test pattern
from tests.conftest import login_user
def test_route(client, sample_user):
    login_user(client, sample_user["username"], sample_user["password"])
    resp = client.get("/favorites")
    assert resp.status_code == 200
```

Patch at the **use site**, not the definition site: `monkeypatch.setattr("app.routes.shifts.mintur._load_mintur_data", ...)`.

## Migrations

Schema changes always go through Alembic. After modifying `app/models.py`:
1. `venv/bin/alembic revision --autogenerate -m "description"` — review the generated file before applying
2. `venv/bin/alembic upgrade head`

The models and the migrated schema have drifted apart, so autogenerate also proposes dropping indexes and altering columns on existing tables. Cut the generated file down to your own change.

Tests use `Base.metadata.create_all()` directly and do not go through Alembic.

## Deploying

Two Hetzner hosts, both pulled manually — nothing updates itself
(`unattended-upgrades` covers OS packages only). **`turnushjelper-1` is
production, `turnushjelper-2` is staging** (a copy of prod). Repo at
`/home/deploy/turnushjelper`, systemd unit `turnushjelper`.

```bash
git pull && venv/bin/pip install -r requirements.txt
venv/bin/alembic upgrade head
sudo systemctl restart turnushjelper      # a running worker never reloads changed code
```

- **Deploy status is per-host.** Record the host *and* the SHA, never just a
  date. A task once recorded as "done on prod" had been verified on staging;
  the near-identical hostnames made it invisible, and a PII exposure survived
  ten days past the date it was logged as fixed.
- **Keep the gap small.** Production once ran 54 commits behind for two weeks,
  which is what made that exposure possible.
- **A migration's pre-flight check may ship inside the gap it gates.**
  `017_unique_rullenummer` requires `scripts/check_rullenummer_duplicates.py`
  to pass first, but that script arrived in the same pull. The order is
  **pull → check → `alembic upgrade`**; the pull touches no database state and
  running workers keep the old code in memory until restart.
- **Staging's 03:00 restore breaks staging while it is ahead on migrations.**
  `scripts/backup/restore_from_offsite.py --yes` reloads production's dump, which
  resets `users` and `alembic_version` but leaves tables production doesn't have.
  `alembic upgrade head` then fails on a `create_table`, the script carries on, and a
  new `users` column stays missing, so login breaks. (Read from the script on
  2026-11-04, not yet seen on the host.) Comment out the cron before a migration
  reaches staging ahead of production. Turn it back on once production has it and a
  02:00 backup has run.
- Gitignored data files never travel with git — see
  `docs/guides/SERVER_RESTORE_GUIDE.md`. That is all of `instance/protected/`,
  plus the PDFs, PNGs and generated exports in `turnusdata/`. The `.xls`,
  schedule, stats, double-shift and nøkkel files in `turnusdata/` are tracked.
- Nothing under `turnusdata/` gets committed any more. A host whose data was
  changed in place shows those files as modified, and `git pull` refuses to run
  there if a commit touches them.

## Explicitly NOT problems (don't "fix" these)

Settled decisions from the 2026-07-18 forensic audit. Re-opening them wastes
time and has previously produced regressions:

- File serving in `api.py::get_shift_image` — already traversal-safe
  (`os.path.basename` + `glob.escape`).
- Login flash messages revealing stub/NLF/unverified state — only shown after
  a correct password; acceptable.
- Søknadsskjema 71-row truncation — closed 2026-07-12, keep as is.
- Kompdag counting rules, strekliste geometry, hours-tolerance bands —
  calibrated and test-asserted; leave alone.
- The synchronous per-page-view `UserActivity` insert — fine at current scale;
  retention cleanup exists.
- Per-user page caching on `/turnusliste` and `/oversikt` — removed
  deliberately; see the Caching section above.
