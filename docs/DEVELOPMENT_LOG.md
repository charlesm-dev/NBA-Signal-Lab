# Development Log

Read the **Current state** block at the start of every session. Entries below it are newest first. Record only what actually happened and what was verified.

## Current state

- **Stage:** 2 (Data feasibility spike) — in progress. Tasks 1 and 2 done.
- **Milestone:** none reached
- **Implemented code:** none beyond the `uv init` placeholder (`src/nba_signal_lab/__init__.py`). No real code, no tests yet.
- **Tooling (ADR-015):** uv 0.13.1, Python 3.14.7, `nba_api` 1.12.0, pytest 9.2.0, ruff 0.17.3. Verified 2026-12-30: `uv run ruff check .` and `uv run ruff format --check .` pass; `uv run pytest` exits 5 (no tests collected, expected).
- **Data source:** NBA.com via `nba_api`, private use only, no public demo (ADR-014). Nothing has been downloaded yet; `data/` does not exist.
- **Git:** `main` is one commit ahead of `origin/main` (`4e47cff`, ADR-015 — not pushed).
- **Blockers:** none
- **Next task:** Stage 2 Task 3. The developer writes `spikes/fetch_game.py` to download one completed game (box score + play-by-play) with `nba_api` into gitignored `data/raw/`, with a timeout, delays between requests, a saved retrieved-at time and the game ID. Needs `/stage-kickoff` detail first: pick the game, choose the endpoints, check current `nba_api` endpoint names.
- **Remaining after Task 3:** 4 explore data and reconcile the score, 5 offline test with a synthetic fixture, 6 write `docs/DATA_SOURCES.md` and the remaining ADRs, then `/verify-stage 2`.

## Stage 1 checklist

From [DEVELOPMENT_ROADMAP.md](DEVELOPMENT_ROADMAP.md) Stage 1, adapted by ADR-013.

- [x] Local git repository initialized (`main`)
- [x] Original handoff documents committed verbatim, then restructured into `docs/`
- [x] Draft charter (`docs/PROJECT_SPEC.md`) with MVP, non-goals and milestones
- [x] ADRs (`docs/DECISIONS.md`), architecture, learning tracker, this log
- [x] `CLAUDE.md` and project skills (`/stage-kickoff`, `/review-my-code`, `/verify-stage`, `/wrap-session`)
- [x] **Developer** reviewed MVP scope and non-goals in `PROJECT_SPEC.md` — accepted as drafted "for now"; revisit after Stage 2 findings
- [x] **Developer** created the GitHub repository and pushed
- [x] **Developer** opened GitHub issues for Stages 2, 3, 4
- [x] **Developer** confirmed handoff content incorporated; `docs/archive/` deleted (originals remain in git history, commit `241bf34`)

## Log

### 2026-12-30 — Stage 2, Task 2 closed; re-orientation

**Done**
- Python project created and committed (`8324570`): `pyproject.toml`, `uv.lock`, `.python-version`, `src/`.
- ADR-015 (tooling) added and committed (`4e47cff`). Claude drafted it at the developer's request, from the questions asked earlier.
- Claude re-explained the project, requirements, architecture and technology purposes in plain terms after a long break.

**Verified:** see Current state (ruff passes; pytest exits 5 with no tests). `8324570` pushed to GitHub (developer's `git push` output); `4e47cff` is not pushed.

**Decisions:** ADR-015. Python 3.15 was rejected in favor of 3.14: `uv init` had picked 3.15, a very new release some packages (numpy, needed by `nba_api`) may not fully support. `httpx` deferred because `nba_api` already makes the HTTP requests. Not tested here: whether 3.15 would actually have failed.

**Open issues**
- About 10 weeks passed between sessions. The 2-month target (from 2026-10-16) is effectively used up with only Stage 2's setup done. The developer should restate weekly hours so the schedule can be reset; M1 is likely the realistic target.
- Tool and package versions were last checked in October. Re-check `nba_api` endpoint names before Task 3.
- Still open from earlier: the MVP scope in the developer's own words; local git author name differs from the GitHub username.
- The `/stage-kickoff`, `/review-my-code`, `/verify-stage` skills were not registered in the earlier session. `/wrap-session` loaded in this one, so the rest probably load too, unverified.

### 2026-10-17 — Stage 2, Task 1: source research and decision

**Done:** Claude checked six candidate sources against their primary terms and docs. The developer chose NBA.com via `nba_api` for private use (ADR-014) after confirming the goal is experience and a résumé project, not a public launch.

**Research notes** (input for `docs/DATA_SOURCES.md`; recheck before relying on them):
- **NBA.com Terms of Use** (updated 2026-07-13), Section 9: stats only for "private, non-commercial purposes" with prominent NBA.com attribution. Bans use in products presenting live or archived play-by-play (vi) and in comprehensive stats databases without consent (vii). Section 1 allows downloading to a single computer for personal, noncommercial use.
- **`nba_api`:** MIT-licensed, unofficial client. Third-party reports say stats.nba.com drops requests from cloud IPs (AWS/GCP/Azure) and uses bot protection. Not confirmed for `nba_api` itself.
- **NBA.com live CDN:** returned HTTP 403 to a single plain request from the developer's machine. Not pursued.
- **BALLDONTLIE** (terms 2026-09-17): commercial use and public display allowed; no resale of unmodified data; no competing products. Play-by-play is GOAT tier only ($39.99/mo, 600 req/min) and starts with the 2025-26 season. Substitution coverage unknown. Chosen as the fallback.
- **Sportradar:** 30-day trial (1,000 requests per 30 days, 1 QPS); production for paying customers only.
- **Kaggle:** `wyattowalsh/basketball` (CC BY-SA 4.0, has play-by-play) and `eoinamoore/...` (CC0, box scores) are both NBA.com-derived, so the same private-use limits apply.
- **Basketball-Reference** (terms 2023-05-19): automated access needs written permission. Rejected.

**Still to verify in Tasks 3–4:** play-by-play includes substitutions; event ordering; history depth; request pacing that `nba_api` tolerates from a home connection.

**Note:** the Stage 1 close-out commit `8293c42` had not reached GitHub as of this entry (`git status`: ahead of `origin/main`).

### 2026-10-17 — Stage 1 closed

**Done**
- Developer pushed the repo to GitHub (`charlesm-dev/nba-signal-lab`) over HTTPS with a fine-grained personal access token stored in the macOS Keychain, then opened issues for Stages 2–4.
- Developer accepted `PROJECT_SPEC.md` as drafted; scope to be revisited once Stage 2 shows what data is available.
- Deleted `docs/archive/`. Provenance is now a permalink to commit `241bf34` in `JOB_MARKET_REQUIREMENTS.md`.

**Verified:** `git fetch` shows `main` in sync with `origin/main` before this change. Issue creation is developer-reported and was not checked by Claude (GitHub CLI not installed).

**Open issues**
- The MVP scope was accepted but not yet written in the developer's own words. Before M1, the developer should be able to state the single analysis they would demo.
- Local git author name (`charlesmtcxr-dev`) differs from the GitHub username (`charlesm-dev`). This is harmless if the commit email is linked to the account.

### 2026-10-16 — Project setup (Stage 1)

**Done**
- Reviewed the planning handoff, roadmap, job-market research and the second-batch research audit.
- Agreed four roadmap/architecture clarifications (ADR-010 to ADR-013): ingestion as a package + CLI; Postgres-only Compose from Stage 3 with early basic CI; Django after M1; documentation structure.
- Created `docs/` structure, `CLAUDE.md`, four project skills and `.gitignore`. Original files were committed first for provenance, then moved (`docs/archive/` holds the handoff and second-batch audit).
- Merged second-batch research into `JOB_MARKET_REQUIREMENTS.md`, keeping the verified/unverified distinction. Rechecking Tessera Labs (#35): the posting ID is no longer on the employer's public Ashby board, so Claude could not independently confirm it.

**Decisions:** ADR-010, ADR-011, ADR-012, ADR-013.

**Developer context recorded:** new to Python, Django and FastAPI; strong JavaScript and Git; SQL basics. Target is ~2 months at about 1 hour/day. Public demo wanted if licensing allows (later dropped, ADR-014).

**Open issues**
- Schedule risk: ~50–60 hours makes M1 realistic, M2 a stretch. Revisit after Stage 2.
- Folder name contains spaces (`NBA SIGNAL LAB`). Optionally rename to `nba-signal-lab` before tooling is added. The developer should do this outside a Claude session, since it moves the working directory.
- The handoff's Python version and dependency manager are unresolved. Propose them when the first code lands (Stage 2).
