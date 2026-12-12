# CLAUDE.md – Last Man Standing (LMS)

Football Last Man Standing app. Players pick one team per round. A wrong pick puts them out. The last player left wins.

## Working style
- Keep it lean. No abstractions, layers or dependencies unless asked.
- Terse output, bullets.
- Add a test with every rule change.

## Stack
- TypeScript + Hono (or Express).
- MySQL 8 (InnoDB) via `mysql2/promise`. Raw parameterised SQL. No ORM.
- Wrap pick + event writes and settlement in transactions.
- Server-rendered HTML. No SPA.
- No cron, queues or background jobs. Everything runs when a request comes in.

## Request-driven logic
- **Pick:** reject if `now >= round.deadline_at` or the team was already used.
- **Fixtures/results:** fetched lazily when a route needs them, then stored. Skip fixtures already `FINISHED` in the DB.
- **Settlement:** runs on request (e.g. the standings page) once all of a round's fixtures are final. It is idempotent: a round already settled is never settled again.
- **No-pick rule:** applied at settlement.

## Secure record
- Append-only `events` table: every pick, lock, result and elimination, with a UTC timestamp.
- Picks are never edited. A changed pick is a new row, and the latest row before the deadline counts.
- MySQL `BEFORE UPDATE`/`BEFORE DELETE` triggers on `picks` and `events`: `SIGNAL SQLSTATE '45000'`.
- App DB user gets INSERT/SELECT only on those tables.
- Optional: hash chain (`hash = sha256(prev_hash + row)`) to detect tampering.

## Rules (per-competition settings, defaults first)
- Pick one team to **win** each round.
- Win: survive. Loss: out. Draw: **out** (option: survive).
- Each team once per entry.
- Picks are editable until the deadline.
- No pick: **out** (option: first unused team alphabetically).
- Picked team's match postponed: **survive**, and the team counts as used.
- Results at 90 mins only.
- All remaining players out in the same round, or several survive the final round: **split**.

## Round models (support both)
1. **Gameweek:** round = league matchday, midweek included. Deadline = 60 mins before the first kick-off.
2. **Date window:** organiser sets a window (e.g. Fri–Mon). Midweek is ignored. Rounds can be skipped (international breaks, cup weekends). Deadline = 60 mins before the first kick-off in the window.

## Entry models (support both)
1. **Free-to-play:** fixed entry window (entry closes at the round 1 deadline), optional end round (e.g. GW20).
2. **Paid pot:** entry fee, optional multiple entries, `paid` flag tracked by the organiser. No payment processing. Note: paid LMS can count as a lottery under UK Gambling Commission rules.

## Tables
- `competitions`: name, competition_code, round_mode, draw_survives, no_pick_rule, entry_fee, end_round.
- `rounds`: competition_id, number, matchday | starts_at/ends_at, deadline_at, settled_at.
- `teams`: id, name, short_name, crest_url.
- `emails`: entry_id, round_id, sent_at. UNIQUE(entry_id, round_id).
- `fixtures`: id, matchday, kickoff_at, home_id, away_id, home_score, away_score, status.
- `entries`: competition_id, player_name/email, paid, status, out_round.
- `picks` (append-only): entry_id, round_id, team_id, created_at.
- `events` (append-only): type, payload JSON, created_at.
- `DATETIME` in UTC (connection `timezone: 'Z'`). Display in `Europe/London`.

## Feed: football-data.org (only provider in v1)
- Free tier: PL + Championship (+10 others), 10 req/min, scores delayed. Key goes in the `X-Auth-Token` header from `.env`.
- `GET /v4/competitions/PL/matches?matchday=N`
- Status values used: `SCHEDULED`, `TIMED`, `IN_PLAY`, `FINISHED`, `POSTPONED`, `CANCELLED`.
- Other feeds, for reference only:
  - FPL API (free, unofficial, PL gameweek deadlines).
  - API-Football (EFL/Scottish, $16/mo).
  - Sportmonks (€29/mo).

## Front end
- Very visual, intuitive, mobile-first.
- Team crests everywhere, using the feed's `crest` URL stored on `teams`.
- Pick page: a grid of crest cards showing the opponent and kick-off time.
  - Used teams are greyed out and can't be tapped.
  - The selected team is clearly highlighted.
  - A deadline countdown is shown.
- Standings: crest per pick, survivors and eliminated players shown clearly.

## Survivor email
- During settlement (still request-driven), email each surviving entry a link straight to the next round's pick page.
- Send one email per entry per round: `emails` table with UNIQUE(entry_id, round_id). Insert the row first, then send. Log the send to `events`.
- The link carries a signed token (HMAC of entry_id + round_id), so no login is needed to pick.
- Send through SMTP with `nodemailer`. Credentials go in `.env`.

## Pages
- Join, pick, standings (picks visible only after the deadline).
- Admin: create a competition, set rounds, mark paid, override a result (logged to `events`).

## Done (v1)
- Both round models and both entry models working on the PL.
- Tests: win/draw/loss/postponed, no pick, team reuse, deadline rejection, all-out split, append-only triggers.
