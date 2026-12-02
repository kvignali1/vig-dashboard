# VIG Dashboard

Static dashboard served by GitHub Pages from the root of `main`. The research vault stays in a separate private repository.

- `index.html`: the page (no build step).
- `data/vig.json`: all content. Update this file to update the dashboard.

## Public-safe rule

A GitHub Pages site is publicly reachable. `data/vig.json` must never contain
account names, holdings, position sizes, capital amounts, ceilings or balances.
Suggestions and research only.

## Updating the data

Edit `data/vig.json` and push. Conventions:

- Unknown or missing values are `null` and render as **Pending**. Never estimate.
- Dual Decision Engine scores: `o` / `r` are points earned (0–6), `o_unknown` /
  `r_unknown` count UNKNOWN categories. `complete` is true only when all six
  categories of both forces are assessed.
- `prices.snapshot` holds dated quotes from VIG research. Live quotes come from
  TradingView widgets via `prices.symbols`.
- Bump `meta.as_of` on every update.

## CEO decisions from the dashboard

Each new opportunity has **Start tracking / Keep watching / Pass** buttons. A
button opens a prefilled issue in the private vault repo
(`meta.decisions.repo`, label `ceo-decision`). Nothing is written until the
CEO presses "Create" on GitHub, and only people with vault access can do so.
No token is stored in this public site.

Each issue carries a machine-readable block:

    ```vig-decision
    decision: TRACK | WATCH | PASS
    ticker: CAH
    exchange: NYSE
    record: VIG-OD-20261127-001
    date: 2026-11-28
    source: dashboard
    ```

The daily **VIG Daily Discovery + Dashboard Decisions** run (8 AM Pacific) applies them
first: it reads open issues authored by `kvignali1` only, and finds decisions by
their fenced block, not by the `ceo-decision` label (GitHub can drop the label
when an issue is created from the app). When two open decisions name the same
ticker, the newest wins and the older one is closed as superseded.

- **TRACK**: classified as `AWAITING ENTRY` (concrete entry conditions exist)
  or `MONITOR / MORE EVIDENCE REQUIRED`, recorded in a new Drive Case State,
  moved from `opportunities` to `cases` here.
- **WATCH**: status becomes `WATCHLIST (CEO <date>)`.
- **PASS**: removed from `opportunities`.

The run then comments on and closes each issue, and adds the day's new
candidates to `opportunities`.

## Ask VIG

Every case and opportunity card has an **Ask VIG** button. It copies a
context prompt about that stock (dashboard state, scores, thesis) to the
clipboard and opens the private VIG Claude project (`meta.ask.url`), where it
can be pasted. No API key or backend; only the project owner can open the
project.

## Firm Improvement decisions

Each proposed improvement (`demitri.proposed`, ids `IMP-###`) has
**Approve / Defer / Reject** buttons that open a prefilled `ceo-decision`
issue in the vault with a `vig-improvement-decision` block (decision, id,
title, date). Once a run records it, set that item's status to
`APPROVED (CEO <date>)`, `DEFERRED (CEO <date>)` or `REJECTED (CEO <date>)`;
decided items no longer show buttons. The **VIG Monthly Firm Improvement & Growth Review**
(1st of each month, 8 AM Pacific) applies these decisions, plans approved
items with Demitri, comments on and closes the issues, and adds the month's
new proposals here, tagged `category` "Operational fix" or "Growth
proposition". The daily Discovery run skips them.

## Timeline

The **Timeline** tab reads `timeline` in `data/vig.json`:

- `timeline.tracked[]`: one entry per stock VIG has tracked, watched, proposed
  or passed on: `ticker`, `name`, `group` (`case` | `watch` | `candidate` |
  `passed`), `since` (date VIG found it), `since_price`, `since_label`,
  optional `decision` (`type`, `date`, `price`, `label`) and `marks[]`
  (`date`, `price`, `src` such as `close`, `half-day` or `intraday`). Change
  is price only, from `since_price` to the latest mark. For a decision, the
  card also shows the change from `decision.price` to the latest mark after
  `decision.date`.
- `timeline.events[]`: `date`, `type` (`tracking` | `decision` | `price` |
  `catalyst` | `score` | `improvement`), `ticker` (or null), `title`, `detail`.

- `timeline.benchmark`: `{ticker: "SPY", symbol, name, marks[]}`, same mark
  format. Add one SPY mark per completed session.
- `timeline.accuracy.predictions[]`: one scored call each: `id` (`VIG-###` or
  `CEO-###`), `source` (`VIG` | `CEO`), `ticker`, `date`, `call`, `direction`,
  `horizon_days` (30 tactical, 90 long-term), `start_price` (or null to use
  the first mark on or after `date`), `o`, `r`, `note`. From Dec 2 (IMP-011) a
  new score adds a VIG call only from Jacob's explicit call and horizon (see
  below); calls made before then were derived from O vs R and stay as recorded. Every CEO decision on a stock adds a CEO call (`up` for
  TRACK, `down` for PASS; WATCH is not scored). The page resolves each call against
  SPY with the ±`threshold_pct` rule in `timeline.accuracy.method`; never
  edit or delete a prediction after it is made.

Never delete a tracked entry: when the CEO passes on a stock, set `group` to
`passed` and add `decision`, so the outcome stays measurable. Append marks
only from timestamped quotes; never estimate.

## December 2026 additions (CEO approvals of Dec 2)

- **Decision vocabulary (IMP-005)**: `meta.vocabulary.terms[]` (`key`, `label`,
  `meaning`). Every case has `disposition`: one of `BUY`, `SELL`, `HOLD`,
  `WATCH`, `MORE_EVIDENCE`. `suggestion` keeps the longer working label.
- **Case lifecycle and decision queue (IMP-013)**: `lifecycle` (`decide_by_days`
  14, `queue_max` 3). Every undecided candidate has `decide_by` (first seen +
  14 days); past it the card shows EXPIRED (no decision) and leaves the queue.
  Expired candidates stay in `timeline.tracked`. Cases carry `graduation` and
  `exit` (text, or null = pending).
- **Catalyst calendar (IMP-014, IMP-002 states)**: `catalysts.events[]`: `date`,
  `ticker`, `type` (earnings, guidance, investor day, vote, lockup, index, FDA,
  other), `title`, `state` (`SCHEDULED` | `DISCOVERED` | `VERIFIED` |
  `REPRICING` | `RESOLVED` | `EXPIRED`), `source`, `first_seen`, `watch_for`.
  Confirmed dates only. The Catalysts tab also shows case review, follow-up and
  decide-by dates from the rest of the file.
- **Theme concentration (IMP-015)**: `themes.tags` maps every case and candidate
  ticker to its main driver; `themes.threshold_pct` (50) sets the warning on
  Case trackers. Tag every new ticker when it is added.
- **Price backbone (IMP-012)**: `prices.backbone` (pilot dates, `target_pct`,
  `data_source`). The Stock prices tab shows the share of `timeline.tracked`
  tickers plus SPY with a mark for the last completed session.
- **Accuracy calls (IMP-011)**: new predictions carry `basis` (`explicit` for
  Jacob's stated call; the Nov 27 to Dec 1 calls have none and count as derived
  from O vs R) and `complete` (true only if all twelve categories were
  assessed). The Timeline reports complete and incomplete calls separately.
  From Dec 2, add a VIG call only when Jacob states a direction (`up`, `down`
  or `mixed` for no edge) and horizon; do not derive it from O and R.
- **Gate 4 text (IMP-009)**: `demitri.constitution` holds the approved Article 5
  and Page 93 wording. It takes effect only with Gate 5.


## Paper trading trial (VIG-PT-001, CEO-authorized Dec 2)

The **Paper trading** tab reads `paper` in `data/vig.json`: `status`
(`SETUP` | `ACTIVE` | `ENDED`), `start`, `review` (go-live review date),
`simulator`, `authorized`, `rules[]`, `go_live[]` (`id`, `criterion`,
`status` `PENDING` | `PASS` | `FAIL`), `note`, and `trades[]`:

- `id` (`PT-###`), `ticker`, `case_id`, `side` (`BUY`), `signal_date`,
  `signal` (the condition met, with the close used), `order` (e.g. "Buy limit
  276.00, 3 sessions"), `status` (`TICKET` | `OPEN` | `CLOSED` | `NOT FILLED` |
  `CANCELLED`), `entry_date`, `entry_price` (VIG book fill: the limit, only if
  a session in the window traded at or below it), `stop`, optional
  `exit_ticket` (text, while a sell ticket is waiting), `exit_date`,
  `exit_price` (that session's close), `exit_reason`, and optional `sim_entry`
  / `sim_exit` (the CEO's reported simulator fills).

Returns are price-only, from `entry_price` to the exit or the latest
`timeline.tracked` mark, compared with SPY over the same days. Tickets and
open trades have a **Report simulator fill** button that opens a prefilled
vault issue with a `vig-paper-fill` block. The daily run records it as
`sim_entry` / `sim_exit`.

Public-safe: never put shares, dollar amounts, cash, trial capital or the
account in `paper`. Those live only in the private Drive paper ledger.
