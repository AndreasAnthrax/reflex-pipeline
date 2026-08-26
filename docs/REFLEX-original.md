# 🧠 REFLEX

**REFLEX** is the umbrella name for the full **sense → decide → act** monitoring pipeline.
It is not a new program — it's the name for the *whole loop* formed by two existing,
decoupled halves:

- **PILOT WATCH** — the *afferent (sensory)* half. Detects changes. Never acts.
- **RADAR** — the *efferent (motor)* half. Gates the signal and fires the response.

The two halves are joined by a "synapse": the review-only `artifacts/` directory that
PILOT WATCH writes and RADAR reads.

## Naming recap (final — 2026-06-05)

| Name | What it names | Role |
|---|---|---|
| **REFLEX** | the **whole pipeline** (the sense→decide→act loop) | umbrella — not a program, the name for the loop |
| **PILOT WATCH** | the front half (`~/.openclaw/workspace/pilot/watch/`) | *afferent / sensory* — detects, never acts |
| **RADAR** | the back half (`~/.openclaw/radar/`) | *efferent / motor* — gates + acts (posts) |
| `artifacts/` | the handoff dir between them | the *synapse* (review-only signal) |

So: **REFLEX = the pipeline; PILOT WATCH + RADAR = its two halves.** When you hear
"REFLEX" it means the end-to-end loop, not either half alone.

```
                                  ░░ REFLEX ░░
                  sense ──────────────▶ decide ──────────────▶ act

 watchlist.json ──▶ pilot_watch.py ──▶ artifacts/*.md ──▶ radar.py (lanes.yaml) ──▶ Discord
  (what to watch)    (DETECT change)    (the synapse)      (GATE + ACT)           (text + 📸 PNG)
        └─────── PILOT WATCH — afferent (sensory) ───────┘└───── RADAR — efferent (motor) ──────┘
                          │                                        │           │
            ┌─────────────┴─────────────┐          ┌──────────────┘           └──────────────┐
            │ SOURCE ADAPTERS (9):       │          │ LANES (18): artifact-fed +              │
            │  rss · static_url ·        │          │  schedule. incl. new organs:            │
            │  github · pypi · harvests  │          │   🏦 fed-sep  ──▶ docai  (PDF eyes)     │
            │  polymarket · local_file · │          │   quant lanes ──▶ yfinance evidence     │
            │  polymarket_trades         │          │   board map   ──▶ local HTML/SVG        │
            │  👁️ scrape ──▶ super_scraper│          │   📸 visual   ──▶ camofox(screenshots)  │
            │     └▶ camofox (browser eyes)│         │  (others: geo, earnings, macro,         │
            └────────────────────────────┘          │   value-screen, sec-filings, crypto…)   │
                                                     │                                         │
                                                     │   every fired signal ─┐                 │
                                                     └───────────────────────┼─────────────────┘
                                                                             ▼
                                                                  💾 recall.db  (memory:
                                                                   SQLite+FTS5, searchable)

 EXTERNAL ORGANS (called as subprocess/REST, not new pipeline parts):
   docai (~/.openclaw/mcp/docai, local PDF→tables)   ·   super_scraper (cheap→expensive scrape ladder)
   camofox :9377 (anti-detection browser — JS reads + screenshots; needs `camoufox fetch`)
```

The skeleton is unchanged — `watchlist.json → PILOT WATCH → artifacts/ → RADAR`. Everything added
in 2026-06 hangs off it: a 6th **source adapter** (`scrape`), two new **lanes** (`fed-sep`, `visual`),
and one genuinely new part — **`recall.db`**, the memory RADAR tees every fired signal into.
2026-08 adds quant-derived scheduled variants on the same skeleton; they turn market data into
Paper Lab evidence and REFLEX state, not live trading instructions.

---

## The two halves

### PILOT WATCH — sense  (`~/.openclaw/workspace/pilot/watch/`)
The scanner. Reads approved sources, detects change, writes a **review-only** markdown
artifact. **Never decides, gates, scores, or posts anything** — "PILOT surfaces changes;
the human (or RADAR) decides what to do with them."

| File | Role |
|---|---|
| `watchlist.json` | **What to watch** — the input-source list (you edit by hand; nothing auto-added) |
| `pilot_watch.py` | **Detect** — fetch each source, diff vs snapshot, write an artifact on change |
| `artifacts/*.md` | **The signal** — one review-only markdown file per detected change |
| `snapshots/` | last-seen value per watch (the diff baseline) |

- **Source adapters** (normalize every source to one event shape): `static_url`,
  `github_release`, `pypi_version`, `rss`, `harvests`, `scrape`, `polymarket`,
  `local_file`, `polymarket_trades`.
- **Add a source = add an adapter** in `pilot_watch.py` + an entry in `watchlist.json`.
- Runs manually (`--poll-once`) or as a **foreground loop** (`--watch`). No daemon, no
  outbound, no auto-action by design.

### RADAR — decide + act  (`~/.openclaw/radar/`)
The router/engine. Consumes PILOT WATCH artifacts (and runs its own scheduled pulls),
gates them, and posts to Discord.

| File | Role |
|---|---|
| `lanes.yaml` | **Output routing** — which feeds → which gate → which handler → which channel |
| `radar.py` | **The engine** — routes each artifact through lanes; dedupes; posts |
| `gates.py` | built-in gates (`always`, `names_ticker`, `regex:`, `title_contains:`) |
| `handlers/*.py` | per-lane logic (stdin JSON → stdout `{note}` \| `{skip}`) |
| `watchdog.py` | independent launchd job; alerts #radar-health if no cycle in >40m |

- **Add a watcher = add a lane** in `lanes.yaml` + a handler script. No engine change.
- Runs on **launchd cron** (~30-min cycle).
- **Acts** — posts to Discord; `value-screen` even auto paper-buys (simulated only).

---

## Two trigger styles (and a subtlety)

REFLEX fires in two ways:

1. **Reflex arc** (`trigger: artifact`, the default) — PILOT WATCH detects a change →
   writes an artifact → a RADAR lane gates and acts on it. *External stimulus → response.*
   Lanes: geo-impact, central-bank, earnings, security.

2. **Spontaneous firing** (`trigger: schedule`) — the RADAR handler fetches its own data
   every cycle and **bypasses PILOT WATCH entirely**. *No external stimulus needed.*
   Lanes: macro (FRED), value-screen, sec-filings (EDGAR), crypto-desk, paper-portfolio,
   **fed-sep** (Fed SEP dot-plot — a **PDF** source, read via docai; see below),
   **visual** (camofox screenshots → PNGs; see "Browser eyes" below).

> ⚠️ Two distinct "watchlists" — don't confuse them:
> - `watchlist.json` = **input sources** (extend via a new *source adapter*)
> - `lanes.yaml`     = **output routing** (extend via a new *lane*)

---

## Recall layer (memory)

RADAR used to post to Discord and **forget** — only dedup keys persisted. The recall layer
gives REFLEX a queryable memory: every signal RADAR fires is teed into a local store so you
can ask *"what did REFLEX see about NVDA this month?"* — built **local + free** (SQLite + FTS5,
stdlib only; the QuantMind idea without the paid API).

- **Store:** `radar/state/recall.db` — one row per signal (ts, lane, channel, title, ticker,
  link, dedupe_key, note, posted). Full-text search via FTS5.
- **Write:** `radar/recall.py` `record()`, called by `radar.py` at its dedupe-pass point — so
  recall inherits RADAR's once-ever dedupe. Best-effort + wrapped: **a recall failure can never
  break posting** (same discipline as the run log).
- **Query (CLI):**
  ```
  python radar/recall.py stats                  # totals, per-lane counts, date range
  python radar/recall.py search NVDA            # full-text search
  python radar/recall.py search tariff --lane geo-impact --since 7
  python radar/recall.py recent --lane earnings --limit 10
  python radar/recall.py get 42                 # full note for one signal
  ```
- **Idempotent:** a UNIQUE signal key means replays / cleared seen-keys don't double-store;
  a dry-run signal that later actually sends flips `posted` 0→1.

Future (not built): tee recall into OBSERVER's langextract → grounded triples for semantic
recall via the local PolyLLM shim, and/or expose a `radar_recall` MCP tool.

## PDF eyes (docai)

REFLEX can read RSS/HTML/JSON natively but was **blind to PDFs**. The **fed-sep** lane is the
first to use **docai** (`~/.openclaw/mcp/docai/`, local + free) to read a PDF source:

- `handlers/fed_sep.py` discovers the latest FOMC **Summary of Economic Projections** PDF
  (scrapes the Fed calendar for the newest `fomcprojtabl<date>`), downloads it, and extracts
  **Table 1** via docai's `cli.py` rung-1 **opendataloader** (born-digital PDF → tables; instant,
  no OCR — surya is never needed here).
- It parses the **median** columns (`'26/'27/'28/LR`) for GDP, unemployment, PCE, core PCE, and
  the **federal funds rate (the dot-plot median)**, plus the prior (Dec) medians for **Δ arrows**.
- Posts a grounded monospace table to **#central-banks**, deduped by SEP date. Steady-state cost
  is one small HTML GET per cycle (PDF + built note are cached under `state/sep_cache/`); it only
  downloads+extracts when a **new** SEP appears (e.g. the June meeting, ~Jun 17).
- **Grounded:** posts only numbers extracted from the Fed's own PDF; refuses to post if <3 rows
  parse (no partial/fabricated SEP).

This is the template for any future PDF lane (earnings decks, central-bank reports): *detect new
PDF → docai extract → parse → grounded post*, calling docai's venv as a subprocess so it works
headless in cron (no MCP reconnect needed).

## Browser eyes (super_scraper + camofox)

REFLEX's third sensory channel — for pages plain urllib can't read (anti-bot, JS-rendered) and
for **visual** capture. Built 2026-06-05. Two halves:

**A — `scrape` source adapter (PILOT WATCH, content).** A new adapter in `pilot_watch.py` that
fetches page *text* via a ladder: the **super_scraper** cheap rung first (scrapling anti-bot HTTP,
shelled into its venv — handles sites that block urllib without needing JS), escalating to the
**live camofox browser (:9377)** for JS-rendered pages (`document.body.innerText`). Then applies
the usual `hash|text|regex` mode for change detection. Use `{"source":"scrape","url":...,
"mode":"hash"[,"browser":true]}`; `browser:true` skips straight to camofox.

**B — `visual` lane (RADAR, screenshots).** `handlers/visual.py` reads `visual_targets.yaml`
(`name`/`url`/`channel?`/`caption?`), renders each target in camofox (`/tabs`→navigate→`/screenshot`),
and posts the **PNG** to **#market-dashboards** (per-target channel override allowed). `radar.py`
gained `post_image()` (Discord multipart upload) and the schedule loop now handles image-only
posts. One shot/target/day (deduped); PNG cached under `state/visual/`.

**Engine reality (important):** the working browser is the **camofox `:9377` server** — it needs
the Camoufox binary (`camoufox fetch`, ~298 MB, installed 2026-06-05). super_scraper's *own*
browser rungs are currently broken (missing Playwright Chromium), so the JS path bridges to
camofox directly, not through super_scraper. If camofox is down/unfetched, both halves **degrade
cleanly** (super_scraper cheap rung still serves non-JS content; the visual lane skips with a
DEGRADED reason — never a fabricated image). Alternative for app/screen captures (not URLs):
**PILOT Desktop v2** (`desktop/server.py`, peekaboo-backed).

**Self-healing:** `run_radar.sh` (the 30-min cron) checks `:9377/health` before each cycle and, if
camofox is down, restarts it **headless** (`npm start` in `~/.openclaw/mcp/camofox`, mirroring the
engine's own `camofox-start.sh`; headless is the default on macOS — no xvfb). Best-effort: it never
fails the cycle, so browser eyes recover on their own between cycles.

## Sector ETF momentum pathway (2026-08-09)

Andy added a REFLEX arc for high-momentum sector ETFs. It follows the same skeleton:

```
sector ETF cashtag search ──▶ PILOT WATCH scrape ──▶ artifacts/*.md ──▶ RADAR sector-momentum ──▶ #market-trends
```

PILOT WATCH now senses ten X cashtag searches through the `scrape` adapter (`browser:true`, so it
uses camofox directly when needed): CIBR 94, SKYY 91, KBWB 86, COPX 85, PJP 85, PPA 85, SLX 85,
XLK 81, JETS 79, KBWP 79. RADAR's `sector-momentum` lane gates those artifacts and posts a
grounded observe-only note. No trade action, no broker, no orders.

## Quant REFLEX variants (2026-08-10)

Andy pointed REFLEX at `je-suis-tm/quant-trading` as a menu of signal families. The code is not
copied in wholesale; RADAR uses the ideas as small, auditable scheduled variants:

| Variant | Source idea | Role | Output |
|---|---|---|---|
| `reflex-trend-pulse` | MACD, Awesome Oscillator, Bollinger width, Dual-Thrust range | trend/breakout evidence over the 10 sector ETFs | `state/trend_pulse/latest.json` + observe-only digest |
| `reflex-variant-board` | AntV Infographic-style declarative boards | visual map for many REFLEX variants | `state/reflex_board/latest.html` + `latest.antv.txt` |

`reflex-trend-pulse` pulls daily ETF prices through yfinance in RADAR's market venv, scores each
sector lane as `active`, `watch`, `quiet`, `veto`, or `degraded`, and stores the full evidence
payload. It is Paper Lab context only. The `visual` lane has a local target for
`state/reflex_board/latest.html`, so when camofox is healthy it can screenshot the current
variant board as a PNG.

## Control surface

- **radar_mcp** (`~/.openclaw/mcp/radar_mcp/`) — FastMCP control panel, 5 tools:
  `radar_lanes`, `radar_run`, `radar_enable`, `radar_add_lane`, `radar_history`.
- Per-half READMEs: `pilot/watch/README.md` and `radar/README.md`.

---

## Safety posture (intentional split)

- **PILOT WATCH stays passive** — review-only, no outbound, no auto-action. Detection
  never decides.
- **RADAR is where action lives** — so it can be gated and approved in one place.
- **PAPER trading is in scope** (simulated: virtual money, real prices, no broker).
  **Live/real-money trading is explicitly DEFERRED** — it must be a separate, explicitly
  approved build and may never ride in on a paper change.

---

*Named 2026-06-05. REFLEX = the loop; PILOT WATCH = sensory half; RADAR = motor half.*

---

## Variants (2026-07-04) — specialized reflexes, one genome

The engines are now **parameterized, not forked**: `pilot_watch.py --base-dir DIR` (or
`PILOT_WATCH_HOME`) relocates all sensory state; `radar.py --root DIR` relocates lanes.yaml +
state/ + recall.db (handlers stay engine-relative and receive `RADAR_ROOT` in env). Default =
original paths, so the primary REFLEX above is unchanged.

Each variant under `~/.openclaw/reflexes/<name>/{pilot,radar}` is a full private reflex —
own watchlist, own artifacts synapse, own lanes/dedupe/recall/cadence — driven by ONE shared
runner (`reflexes/run_reflex.sh <name>`) and its own launchd job (`com.andy.reflex-<name>`):

| variant | mission | cadence | speaks to |
|---|---|---|---|
| **poly-desk** | desk-output changes + open-position guardians + freshness/health (quiet when healthy) | 15 min | #poly-signals, #poly-summary |
| **evidence** | pre-OBSERVER evidence pool (news RSS + briefs + price sentinels); daily 🗂 dossier posts 09:30–11:00 ET, lookahead-clean by construction | 30 min (:05/:35) | #poly-signals, #poly-forecasts |
| **whale** | 🐋 large fills (data-api /trades) on watched markets | 15 min | #poly-signals |
| **macro** | BEA/ECB/Treasury/release-day news + curated 📅 releases.yaml calendar | 60 min | #macro-watch, #central-banks |

New organs added for them: adapters `local_file` + `polymarket_trades` (pilot side), handlers
`announce / desk_integrity / evidence_dossier / news_lag / econ_calendar` (radar side, shared).
Retention now exists everywhere: artifacts >14d and logs >30d are pruned each cycle (variants
via run_reflex.sh, primary via run_radar.sh step 1b). `radar_mcp` + `watchdog.py` still see the
primary only. Rollback: unload `com.andy.reflex-*`, `rm -rf ~/.openclaw/reflexes`, restore the
`.bak-20260704` copies of pilot_watch.py / radar.py / recall.py / handlers/polymarket_move.py.
