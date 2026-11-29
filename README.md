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
first: it reads open `ceo-decision` issues authored by `kvignali1` only.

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
  the first mark on or after `date`), `o`, `r`, `note`. Every new or changed
  Dual Decision Engine score adds a VIG call: `up` if O > R, `down` if R > O,
  `mixed` if equal. Every CEO decision on a stock adds a CEO call (`up` for
  TRACK, `down` for PASS; WATCH is not scored). The page resolves each call against
  SPY with the ±`threshold_pct` rule in `timeline.accuracy.method`; never
  edit or delete a prediction after it is made.

Never delete a tracked entry: when the CEO passes on a stock, set `group` to
`passed` and add `decision`, so the outcome stays measurable. Append marks
only from timestamped quotes; never estimate.
