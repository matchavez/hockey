# Deferred Maintenance — NZIHL / NZWIHL Broadcast Estate

Single reconciled backlog for the whole estate, started 2026-07-25. Before this file,
deferred work lived scattered across ~10 Claude memory files, `playoff-readiness.md`,
`warehouse-audit.md`, and `TODO @publish` comments in the overlay source, with nothing
reconciling them. That is exactly how a real defect survived three separate audits: the
overlay poll cap was read as a sane guard by every pass, and nobody asked what it was
anchored to until 2026-07-25.

**This file is the list.** When something is deferred, it lands here with *why* and *what
unblocks it*. When it ships, delete the row and record the outcome in the relevant repo
`memory.md`. A deferral without a stated trigger is just a thing we forgot.

Status key: 🔵 our call · 🟡 waiting on data · 🟠 waiting on someone else · 🟣 2027 rebuild

**A standing preference (Mat, 2026-07-25): fix bad data at the source before hardening a
parser against it.** This estate scrapes a system other people type into. Where a problem
comes from how a name or a fixture was entered, the durable fix is usually to get it
entered correctly, not to add another regex branch that we then maintain across five
duplicated overlay parsers forever. Weigh "can this be corrected upstream?" before
proposing code. The name-overrides file exists for the cases where that fails, not as the
default answer.

---

## 🔵 Deferred by choice — could be done any time

| Item | Where | Why deferred | What unblocks it |
|---|---|---|---|
| Backoff on consecutive poll failures | all 6 live overlays | `consecFails` is counted in every overlay and acted on by none — if esportsdesk throttles or wobbles they keep hammering at full rate. Deliberately held back on 2026-07-25 because the poll-window fix shipped hours before a broadcast and this changes request patterns. | A non-broadcast day. Double the interval per consecutive failure to a 120s ceiling, reset on first success. |
| `pcols` / `line` desync | `summary/` (~line 275) | `pcols` filters its columns through an allowlist, `line` doesn't. An unrecognised linescore header column would shift values under the wrong period labels. Nothing in current data triggers it. | Sits behind the general "defer anything esportsdesk" hold. Fix is to derive both from the same filtered index set. |
| Post-FINAL polling tail | `activity-banner/`, `scorebug/`, `scorebug-l3/` | These three have no reliable FINAL parse (`summary/` and `ticker/` do), so they poll at 12s from the final whistle to the 4h window edge — roughly an hour of pointless requests. | A FINAL detector conservative enough to be safe. A false positive stops the overlay mid-game, which is the exact failure the poll-window change just removed, so it needs multi-poll confirmation before it's worth doing. |

## 🟡 Waiting on real-world data

| Item | Where | Why deferred | What unblocks it |
|---|---|---|---|
| Playoff schedule parsing | `nzihl-broadcast-rosters`, `nzwihl-broadcast-rosters`, `nzihl-season-data` | `_DAY_HEADER_RE` needs a literal date header; an unrecognised round/series label could silently return zero games. Encouraging sign found 2026-07-25: `schedules.cfm` already carries a Regular Season / Playoff game-type filter and an `RS` column, and both scrapers key off `stats_1team.cfm?teamID=` links rather than the marker — so playoff rows should flow through untouched. Unverified. | The bracket appearing. Both leagues finish the regular season after the weekend of 2026-07-25/26. Run a `--dry-run` the day it publishes. |
| `probe_ahead=12` for playoff gameids | roster repos | Assumes playoff gameids stay near the last regular-season final. A new non-contiguous block would resolve every playoff game to `gameid: null`. Not bumped blind, because the un-mocked `resolve()` tests hit live esportsdesk on every CI run. | Same trigger. Check the first playoff gameid against the last regular-season one, bump `--probe-ahead` if the gap is wider. |
| esportsdesk display-name drift | `nzihl-season-data`'s `upcoming` | The 25/26 Jul rows call Canterbury "Red Devils" where 18 Jul said "Canterbury Red Devils", and NZWIHL calls the women's team "Dunedin Thunder" (colliding with the men's name). Stored verbatim. Breaks nothing today because every consumer matches on `teamID`. | Mat's hold on esportsdesk work. Worth revisiting only if something starts matching on name. |
| Greedy parenthetical-name fix not ported to overlays | 5 overlay JS parsers | The warehouse got a greedy fix; the live overlay parsers still use the lazy regex, so a parenthetical name beyond the hardcoded Shattock case would misparse on air. Carried over from `playoff-readiness.md`. **Mat's steer, 2026-07-25: the preferred fix is probably upstream, not in the parsers** — the player pool is small enough that parenthetical names are rare, so getting names entered properly into esportsdesk beats hardening five regexes against edge cases we then have to keep fighting. 2027 may handle it by exclusion instead. | A second real parenthetical name actually appearing. If one does, ask whether the club can correct it at source before touching parser code. |

## 🟠 Waiting on someone else

| Item | Where | Status |
|---|---|---|
| YoloBox HDMI OUT softness | broadcast chain | Root cause confirmed as the YoloBox HDMI OUT, not the BMD encoder. YoloLiv support can reproduce it and owe Mat a reply. No encoder purchase needed. |
| Roster goalie tiebreak | roster repos | Top-2-by-minutes get cards; the tiebreak between minutes and SV% was never settled with Mat. |
| Dunedin Thunder Women starting lineup | worker `/lineup/dunedin-thunder-women` | Empty (0/6). Not a defect — each venue's producer fills their own channel, and Connor runs Dunedin. Mat to check with him. |

## 🟣 2027 rebuild punch list

Do not retrofit these into 2026. Survive-not-rebuild through the playoffs.

- **Persist each season's stat line permanently, not just the current one.** Per Mat,
  2026-07-27, building the pronunciation-guide system surfaced this: `stats.json` (both
  roster repos) and `nzihl-season-data` both only ever hold the *current* season's numbers
  -- nothing snapshots a season once it ends. Starting with the 2027 build, capture one
  permanent per-season row per player: skaters GP/G/A/PTS/PIM, goalies
  GP/W/L/GA/GAA/SV%/SO. This is what lets a player's career stat line accumulate across
  seasons instead of being overwritten every year. Needs a decision on where the snapshot
  lives (a new `seasons/` array in the warehouse vs. a separate career-stats file) and when
  it fires (end-of-season cutover, keyed off the same playoff-completion signal as the
  schedule-parsing item above).
- **Shared JS module across the ~12 overlay files. Top of this list on evidence, not taste.** Six files (`activity-banner`, `scorebug`, `scorebug-l3`, `ticker`, `summary`, `lowerthirds`) each carry an independent copy of the box-score parser and poll loop. Every fix has to be ported by hand six times, and five times it wasn't. Drift ledger, worst first:
  | Date | Drifted fix | Reached air? |
  |---|---|---|
  | 2026-07-07 | `OVERTIME PERIOD 1` heading regex missing `(\s*\d+)?` | OT goals tagged P3 |
  | 2026-07-18 | `section()` filter missing `No Scoring` | yes, CIN@AST 2-period blackout |
  | 2026-07-19 | `__DIAG` diagnostics only in `activity-banner` | incident unreconstructable |
  | 2026-07-20 | `resolveTarget()` one-shot, no retry, in 4 more files | yes, SCS@CRD full-game blackout |
  | 2026-07-25 | penalty team resolved by strict `===` on team name | yes, CRD penalty on a grey no-team bar |

  Three of the five went out on television. The one CI drift-check that exists (`SURNAME_OVERRIDES`) covers a single constant, not the parser, and would have caught none of the above. A shared module makes this class of bug structurally impossible rather than a thing someone has to remember to grep for.
- Split the Worker's blast radius — one Worker currently does both the CORS scrape proxy and the Durable Object control channel.
- CI deploys for `worker.js`. It's deployed by hand today, so git and prod can drift silently; a stale clone has already redeployed old code once.
- A real test harness. There is zero persisted or CI coverage on any client-side rendering code.
- Alerting on the six scheduled pipelines. They're all green today and nothing would tell us if they stopped.
- Per-club Singular scorebug mapping, if the combined-overlay approach survives at all. See the design note below.
- **Overlay control channel is a casual deterrent, not real access control.** The Cloudflare Worker `CONTROL_TOKEN` and the `lowerthirds/` password gate are both visible in public page source (static GitHub Pages), so anyone who inspects the page has both. The 2026-07-20 exposure audit called this deliberate and informed, not an oversight, and confirmed no rotation was needed on that basis, but it still isn't real access control. Worth a proper auth model in 2027 instead of carrying this forward as-is.
- **Penalty/activity banner never names the team in copy, even when parsing works correctly.** Team identity currently rests entirely on bar colour and crest. Flagged 2026-07-25 alongside that session's team-matching fix as a smaller, not-yet-actioned gap. Add the team name to the banner copy itself in the rebuild rather than relying on colour/crest recognition.
- **Don't re-scrape static per-season data live on every scheduled run.** `nzihl-broadcast-rosters`' `stats.json` (feeds the Starting Lineup control panel's jersey-number picker) parses `admin.esportsdesk.com/leagues/stats_1team.cfm` live on every scheduled GitHub Actions run — even though roster composition (who's on the team, their jersey number) essentially never changes within a season. Went empty for all 5 NZIHL teams from 2026-08-12 through 2026-08-18: esportsdesk temporarily changed its page structure (a decoy "TEAM TOTALS" summary row now renders before the real player table), the scraper's regex matched the wrong block, returned an empty roster with no exception raised, and that empty result silently overwrote the last good snapshot on every run for six days — nothing in the commit log flagged it, since `[skip ci]` plus identical-empty-output meant git saw nothing new to commit. Fixed in `nzihl-broadcast-rosters` commit `d4c52ef` (2026-08-18): the regex now bounds each stats section by the next section header instead of fragile marker text, and a second guard keeps the previous snapshot when a team scrapes to zero players but the previous run had data. That fix addresses the immediate symptom, not the underlying shape: this repo has a load-bearing runtime dependency on a fragile third-party page for data that is fundamentally static per season. The 2027 rebuild should not carry this dependency shape forward — capture roster identity (name, jersey, position) once per season, or on a manual trigger when a team makes a roster move, and treat it as a mostly-static source of truth, decoupled from whatever genuinely needs to be live (game-day stats, standings). See also the "esportsdesk load discipline" note in `Claude/Memory/broadcast.md` — that one is about game-day polling *rate*; this is about whether a re-scrape needs to happen on an unattended schedule at all for data that doesn't change.

## Owed conversations

- **Scoring Leaders layout.** Mat framed it as v1 expecting heavy iteration and the in-earnest design discussion got deferred twice during the production build. Still owed now that he's seen it live.
- **Portal redesign polish.** Corrective re-jump and the dim/pulse start were deferred.

---

## Settled, so nobody re-opens them

- **BUGMAP is Christchurch-only on purpose.** Christchurch runs a YoloBox Extreme, whose "web" source accepts exactly one URL — that's the entire reason `ticker/`, `scorebug/` and `scorebug-l3/` bundle the Singular scorebug into the overlay at all. The other four venues run vMix on PCs and use the transparent `activity-banner/`. The `TODO @publish` comments implying an unfinished per-club map were deleted 2026-07-25.
- **Auckland Mako.** Stood down for 2026, no games, no teamID. Colours kept in the registries in case they return. Not a task.
- **Stale queued player lower thirds.** `lowerthirds/` renders a live preview beside the FIRE button, so the operator sees a stale queue at the moment of decision. No more a risk than any other manual error, and a scheduled clear would add a job that could wipe a queued player mid-broadcast. Closed by Mat 2026-07-25.
- **Double overtime.** IIHF rules: one overtime period then a shootout. `OT1`/`OT2` both normalising to `"OT"` is harmless. No multi-OT handling needed.
- **Shootout column in Game Summary.** `PORDER` omitting `SO` is correct — esportsdesk never itemises the shootout winner in the scoring summary, only in the linescore total, so an `SO` scoring column would always render empty. The period-score strip does show `SO` via `pcols`.
