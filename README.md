# 🧠 REFLEX

```
                                ░░ REFLEX ░░
                sense ──────────▶ decide ──────────▶ act
```

**REFLEX is the name of the whole pipeline — not a program.** There is no `reflex.py`. It is the
umbrella term for one sense → decide → act loop formed by two existing, decoupled halves, joined
by a directory.

---

## The naming table

This is the canonical lock-in. Everything below elaborates on it.

| Name | What it names | Role |
|---|---|---|
| **REFLEX** | the **whole pipeline** (the sense→decide→act loop) | umbrella — not a program, the name for the loop |
| **PILOT WATCH** | the front half (`~/.openclaw/workspace/pilot/watch/`) | *afferent / sensory* — **detects, never acts** |
| **RADAR** | the back half (`~/.openclaw/radar/`) | *efferent / motor* — **gates + acts (posts)** |
| **`artifacts/`** | the handoff dir between them | the **synapse** — review-only signal |

> **REFLEX = the pipeline; PILOT WATCH + RADAR = its two halves.**

When you hear "REFLEX" it means the end-to-end loop, not either half alone. The biological framing
is load-bearing, not decorative: a reflex arc senses, crosses a synapse, and fires a response —
and the sensory neuron is *incapable* of triggering the muscle on its own. That separation is the
entire safety model. Detection cannot act. Action happens in exactly one auditable place.

---

## The loop

```
 watchlist.json ──▶ pilot_watch.py ──▶ artifacts/*.md ──▶ radar.py (lanes.yaml) ──▶ Discord
  (what to watch)    (DETECT change)    (the synapse)      (GATE + ACT)          (text + 📸 PNG)
        └─────── PILOT WATCH — afferent (sensory) ───────┘└───── RADAR — efferent (motor) ──────┘
                          │                                        │
            ┌─────────────┴──────────────┐          ┌──────────────┴──────────────┐
            │ SOURCE ADAPTERS (9)        │          │ LANES (19)                  │
            │  rss · static_url ·        │          │  artifact-fed + scheduled   │
            │  github_release · pypi ·   │          │  fed-sep ──▶ docai (PDF)    │
            │  harvests · polymarket ·   │          │  visual  ──▶ camofox (PNG)  │
            │  local_file ·              │          │  trend-pulse ──▶ yfinance   │
            │  polymarket_trades ·       │          └──────────────┬──────────────┘
            │  👁 scrape ──▶ super_scraper│                         │
            │       └▶ camofox (browser) │          every fired signal
            └────────────────────────────┘                         ▼
                                                        💾 recall.db (SQLite + FTS5)
```

**Two watchlists — do not confuse them:**

| File | Governs | Extend by |
|---|---|---|
| `watchlist.json` | **input sources** — what gets sensed | adding a *source adapter* |
| `lanes.yaml` | **output routing** — what gets acted on | adding a *lane* |

---

## The two halves

### PILOT WATCH — sense

Reads approved sources, detects change, writes a review-only markdown artifact.
**Never decides, gates, scores, or posts.** Stdlib-only Python.

| File | Role |
|---|---|
| `watchlist.json` | what to watch — hand-edited, nothing auto-added |
| `pilot_watch.py` | detect — fetch, diff vs snapshot, write artifact on change |
| `snapshots/` | last-seen value per watch (the diff baseline) |
| `artifacts/*.md` | the signal — one review-only file per detected change |

Currently **55 watches**. Full documentation: [`pilot-watch`](../pilot-watch).

### RADAR — decide + act

Consumes PILOT WATCH artifacts, runs its own scheduled pulls, gates everything, posts to Discord.

| File | Role |
|---|---|
| `lanes.yaml` | output routing — feed → gate → handler → channel |
| `radar.py` | the engine — routes artifacts through lanes, dedupes, posts |
| `gates.py` | built-in gates: `always`, `names_ticker`, `regex:`, `title_contains:` |
| `handlers/*.py` | per-lane logic — stdin JSON → stdout `{note}` \| `{skip}` |
| `recall.py` | memory — tees every fired signal into `state/recall.db` |
| `watchdog.py` | independent launchd job — alerts if no cycle in >60 min, or if >15% of watches are degraded |

**Add a watcher = add a lane + a handler script.** No engine change.

---

## Two trigger styles

**1. Reflex arc** (`trigger: artifact`) — external stimulus → response. PILOT WATCH detects a
change, writes an artifact, a RADAR lane gates and acts on it.
Lanes: `geo-impact`, `central-bank`, `earnings`, `security`, `sector-momentum`, `polymarket-moves`.

**2. Spontaneous firing** (`trigger: schedule`) — no external stimulus. The handler fetches its own
data every cycle and **bypasses PILOT WATCH entirely**.
Lanes: `macro`, `value-screen`, `sec-filings`, `crypto-desk`, `paper-portfolio`, `news-radar`,
`fed-sep`, `visual`, `polymarket-desk`, `reflex-trend-pulse`, `reflex-variant-board`.

This is why "REFLEX" names the pipeline rather than a program: half the lanes never touch the
sensory half at all, yet they're still REFLEX — same engine, same gates, same synapse conventions.

---

## Lane inventory (primary RADAR — 19 lanes)

Discord channel IDs are redacted; destinations are given by role.

| Lane | Trigger | Gate | Handler | Destination |
|---|---|---|---|---|
| `geo-impact` | artifact | `names_ticker` | `geo.py` | geopolitical-impact |
| `central-bank` | artifact | `always` | `centralbank.py` | central-banks |
| `fed-sep` | schedule | — | `fed_sep.py` | central-banks |
| `earnings` | artifact | `names_ticker` | `earnings.py` | earnings |
| `security` | artifact | `regex:CVE\|vulnerab\|exploit\|RCE\|critical\|patch\|flaw` | `security.py` | security |
| `crypto-desk` | schedule | — | `crypto.py` | crypto |
| `bitcoin` | **disabled** | — | `bitcoin.py` | crypto |
| `macro` | schedule | — | `macro.py` | macro-watch |
| `value-screen` | schedule | — | `value_screen.py` | value-screen |
| `sec-filings` | schedule | — | `sec.py` | sec-filings |
| `paper-portfolio` | schedule | — | `paper.py` | paper-portfolio |
| `news-radar` | schedule | — | `news_radar.py` | market-trends |
| `sector-momentum` | artifact | `always` | `sector_momentum.py` | market-trends |
| `reflex-trend-pulse` | schedule | — | `trend_pulse.py` | market-trends |
| `reflex-variant-board` | schedule | — | `reflex_board.py` | market-dashboards |
| `visual` | schedule | `visual_targets.yaml` | `visual.py` | market-dashboards |
| `polymarket-desk` | schedule | — | `polymarket.py` | poly-desk |
| `polymarket-moves` | artifact | `always` | `polymarket_move.py` | poly-desk |

Only `bitcoin` is disabled; the other 18 are live.

---

## Variants — specialized reflexes, one genome

The engines are **parameterized, not forked**. `pilot_watch.py --base-dir DIR` relocates all
sensory state; `radar.py --root DIR` relocates `lanes.yaml`, `state/`, and `recall.db`. Handlers
stay engine-relative and receive `RADAR_ROOT` in env.

Each variant under `~/.openclaw/reflexes/<name>/{pilot,radar}` is a **full private reflex** — its
own watchlist, own artifacts synapse, own lanes, own dedupe, own recall DB — driven by one shared
runner (`run_reflex.sh <name>`) and its own LaunchAgent (`com.andy.reflex-<name>`).

| Variant | Mission | Cadence |
|---|---|---|
| **poly-desk** | desk-output changes + open-position guardians + freshness/health (quiet when healthy) | 15 min |
| **evidence** | pre-OBSERVER evidence pool; daily 🗂 dossier 09:30–11:00 ET, lookahead-clean by construction | 30 min |
| **whale** | 🐋 large fills on watched markets | 15 min |
| **macro** | BEA/ECB/Treasury + curated release calendar | 60 min |
| **newsflow** | geo / markets / targeted news routing | 30 min |
| **lpband** | LP band gate flips | 30 min |
| **resolution** | resolution moves (deliberately ungated) | 30 min |

`reflex-trend-pulse` is a **primary lane**, not a variant, despite the naming collision.

---

## Execution

```
com.observer.geo.autotrigger.plist      StartInterval 1800   (~30 min)
  └─▶ radar/run_radar.sh
        ├─ PolyLLM shim health/self-heal  :8765
        ├─ camofox health/self-heal       :9377
        ├─ pilot_watch.py --poll-once           ← SENSE
        ├─ prune artifacts >14d, logs >30d
        ├─ radar.py --send --since-hours 1      ← DECIDE + ACT
        ├─ regenerate ARCHITECTURE.md
        └─ gbrain sync

com.observer.radar.watchdog.plist       StartInterval 900    (15 min)
  └─▶ radar/watchdog.py --post                  ← health only

com.andy.reflex-<name>                  per-variant
  └─▶ reflexes/run_reflex.sh <name>
```

Observed primary cadence: **~33 min** (1800 s interval + ~180 s of rate-limited fetching),
41 cycles/day.

---

## Memory — the recall layer

RADAR used to post and forget; only dedupe keys persisted. Now every fired signal is teed into
`state/recall.db` (SQLite + FTS5, stdlib only — local and free):

```bash
python radar/recall.py stats                      # totals, per-lane counts, date range
python radar/recall.py search NVDA                # full-text search
python radar/recall.py search tariff --lane geo-impact --since 7
python radar/recall.py recent --lane earnings --limit 10
python radar/recall.py get 42
```

Writes are best-effort and wrapped: **a recall failure can never break posting.** A UNIQUE signal
key makes it idempotent — replays don't double-store, and a dry-run signal that later really sends
flips `posted` 0→1.

---

## External organs

Called as subprocess/REST. Not pipeline parts.

| Organ | Endpoint | Used for |
|---|---|---|
| **docai** | `~/.openclaw/mcp/docai` | PDF eyes — `fed-sep` reads the FOMC dot-plot PDF via opendataloader |
| **super_scraper** | own venv | cheap anti-bot HTTP rung of the scrape ladder |
| **camofox** | `:9377` | browser eyes — JS-rendered reads + screenshots |
| **PolyLLM shim** | `:8765` | the only LLM path (see below) |

---

## LLM usage

**Exactly one lane calls a model.** `news-radar` POSTs to the local PolyLLM shim at
`127.0.0.1:8765/chat` with `{"tier": "fast", "temperature": 0.2, "max_tokens": 600}` to rank Hacker
News headlines; the shim routes it to Gemini. On any failure it returns `{skip}` rather than
fabricating. Embeddings for gbrain go through the same shim (`gemini-embedding-001 @ 768d`).

**No Ollama, no OpenAI, no Anthropic call anywhere in RADAR.** No variant lane uses an LLM at all.
Every other lane is deterministic — parsed numbers, regex gates, and templated notes.

---

## Safety posture

- **PILOT WATCH stays passive** — review-only, no outbound, no auto-action. Detection never decides.
- **RADAR is where action lives** — so it can be gated and approved in one place.
- **PAPER trading is in scope** (simulated: virtual money, real prices, no broker).
  **Live/real-money trading is explicitly DEFERRED** — it must be a separate, explicitly approved
  build, and may never ride in on a paper change.

**Caveat, stated plainly:** the posture describes the *architecture*, not the deployment. The
LaunchAgent runs `radar.py --send` unattended every 30 minutes. Nothing is human-approved in the
primary path; the approval queue lives in PILOT WATCH's v5 tooling, which the cron path never
invokes. "Gated" here means *gated by code*, not *gated by a person*.

---

## The 12-day silent outage (2026-08-25)

Audited on 2026-08-25, the pipeline had been half-dead since **2026-08-13** while the watchdog
posted "✅ RADAR healthy" every single day. Ten of 55 watches — every `sector_etf_momentum_*`
scrape — were failing with `Connection refused`, the `visual` lane hadn't produced a PNG in 12
days, and `sector-momentum` had simply received nothing. **Nothing errored. It just went quiet.**

Four independent failures were stacked, none of which reported anything:

| # | Failure | Why it was silent |
|---|---|---|
| 1 | `node@22` binary broken — dangling `libsimdutf.31.dylib` symlink into the removed simdutf 8.0.0 keg | `node` exited before printing; the self-heal `nohup`'d it to a log nobody read |
| 2 | `run_radar.sh` pinned camofox's PATH to `Cellar/node@22/**22.22.0**/bin` — a **hardcoded patch version** | brew bumped to 22.23.2, the path vanished, `npm start` never ran, self-heal "succeeded" |
| 3 | Camoufox browser binary missing from `~/Library/Caches/camoufox/` | the restore hook is `npx camoufox-js fetch \|\| true` — failure is swallowed by design |
| 4 | `better-sqlite3` compiled for the wrong Node ABI (127 vs 147) | server-side only; never surfaced to a caller |

### Fixes applied

- **`run_radar.sh`** → `NODE22="/opt/homebrew/opt/node@22/bin"`, the version-independent `opt`
  symlink. A patch bump can no longer break it.
- **`brew reinstall node@22`** to repair the dylib, then `prebuild-install` to restore the
  `better-sqlite3` binding without a source build.
- **Camoufox browser refetched** into the cache.
- **`watchdog.py` gained starvation detection** — see below.
- **`radar.py` dry-run made non-destructive** — see below.

Verified after the fix: `checked=55 changed=4 first_seen=0 unchanged=51 **degraded=0**`, with
`sector_etf_momentum_*` artifacts written for the first time in 12 days.

### The watchdog blind spot — closed

The watchdog measured **liveness**, not **health**: it checked only that a cycle had *written a log
line*. A cycle in which every sensor failed was byte-for-byte indistinguishable from a quiet news
day. It now also reads PILOT WATCH's own poll log and alerts when the sensory half is degraded:

```python
DEGRADED_PCT_ALERT = 0.15   # >15% of watches failing is a real fault, not feed noise
starved = checked > 0 and deg_pct > DEGRADED_PCT_ALERT
```

`starved` is **edge-triggered independently of `stalled`** — a starved cycle is still a cycle, so
the old staleness check stayed `False` and reported healthy forever. It fires ⚠️ **RADAR STARVED**
once per outage and ✅ once on recovery, never every tick.

### Dry-run is now actually read-only

`radar.py` wrote `seen.json` unconditionally, so a dry run added every key to the dedupe set and
the next **real** run treated those signals as already-posted and stayed silent. *Debugging the
pipeline permanently suppressed the thing you were debugging.* Now gated:

```python
if args.send:
    SEEN.write_text(json.dumps(sorted(seen)))
```

Handlers still execute in dry-run — that remains a documented caveat, not a fix.

### The actual lesson

**In a decoupled sense→act pipeline, a starved actuator is indistinguishable from a calm world.**
The synapse is the safety property *and* the blind spot: because PILOT WATCH cannot act and RADAR
cannot sense, neither half can tell you the other one died. Health has to be measured *across* the
synapse, or silence will always read as good news.

---

## Known issues

Remaining as of 2026-08-25, after the fixes above.

- **🔴 The `central-bank` lane has been crashing since 2026-08-17.** 14 tracebacks
  at `handlers/centralbank.py` line 59 sit in `state/runner.log`. Root cause is
  outside RADAR: a *different* agent deleted `~/.openclaw/osint` — 2.0 GB of live
  venvs including the `langextract` grounding engine the handler shells out to.
  RADAR caught every failure and recorded `{"skipped": "Traceback..."}`, which is
  correct isolation and exactly why nobody saw it. **Handler tracebacks should
  page after the second identical one; today they are silent forever.**
  ([post-mortem](https://github.com/AndreasAnthrax/openclaw-fleet/blob/main/docs/POSTMORTEM-2026-08-17-osint-deletion.md))
- **An unknown gate name returns `pass: False`** — a typo in `lanes.yaml` silently kills a lane.
- **The watchdog does not monitor the seven variants at all** — those cycles are entirely unwatched.
  Only the primary RADAR loop has a heartbeat.
- **Dry-run still executes handlers** — gates run, handlers run (including paper trades and file
  writes). Only the Discord post and the `seen.json` write are gated behind `--send`.
- **`seen.json` grows unbounded** (1,251 keys, no TTL). The 14d/30d prune covers PILOT artifacts
  only, not RADAR's own logs — `runner.log` is 9.9 MB.
- **`com.observer.geo.autotrigger` is a vestigial name** — it now runs the full `run_radar.sh`, and
  still logs into a `market-observer-readonly` cache dir.
- **Self-heal failures are still only visible in logs.** `run_radar.sh` restarts camofox and the
  PolyLLM shim best-effort; if a restart fails, the cycle continues. The starvation alert is now
  the backstop, but the restart itself still doesn't page.

---

## Related repos

| Repo | What |
|---|---|
| [`pilot-watch`](../pilot-watch) | the sensory half — engine, watchlist, adapters |
| [`observer-agent`](../observer-agent) | OBSERVER — the OSINT + forecasting agent |
| [`openclaw-fleet`](../openclaw-fleet) | all 23 agents, cron jobs, MCP servers |

Full original overview, preserved verbatim (paths scrubbed):
[`docs/REFLEX-original.md`](docs/REFLEX-original.md).

---

*Named 2026-06-05. REFLEX = the loop; PILOT WATCH = sensory half; RADAR = motor half.*
