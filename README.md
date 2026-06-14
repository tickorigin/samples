# tickorigin — free samples

> The only tick-level history of new trading venues — from day one.

This repo contains **free, representative tick-level slices** so you can evaluate
capture quality before buying. Each slice is normalized **TRADES** data in Parquet.

## What's in here

- `data/` — one shared 1-hour UTC window of `BTC-PERP` trades across the three
  free venues (`edgex`, `extended`, `pacifica`). Same window for all venues so the
  cross-venue plot is meaningful.
- `demo.ipynb` — a runnable notebook: schema, coverage, per-venue summary,
  cross-venue price, tick frequency, and **capture latency** (`ts_recv − ts_event`).
- `TERMS.md` — license & terms of sale (evaluation here; the same terms apply to
  purchased data).

The free samples are a small Trades slice only. The **full product** — all symbols,
full history, and **L2 order book (MBP)** — is available via the paid endpoints
(see the landing page).

## Schema (LOCKED — normalized trades)

| Column     | Type    | Meaning                                                       |
|------------|---------|---------------------------------------------------------------|
| `ts_event` | int64   | ns since UNIX epoch, UTC — exchange event time                |
| `ts_recv`  | int64   | ns since UNIX epoch, UTC — collector receive time             |
| `venue`    | string  | lowercase venue id (`edgex`, `extended`, `pacifica`)          |
| `symbol`   | string  | normalized instrument (`BTC-PERP`)                            |
| `side`     | string  | aggressor side: `buy` \| `sell`                               |
| `price`    | float64 | trade price (quote ccy)                                       |
| `size`     | float64 | trade size (base ccy)                                         |
| `trade_id` | string  | venue-native trade id                                         |

File naming: `{venue}_{symbol}_{YYYY-MM-DD}_{HH}.parquet`.

The **dual timestamp** (`ts_event` + `ts_recv`) is the point: it lets you measure
real capture latency rather than trusting a single, opaque timestamp.

### Note on `side` (pacifica)

For **pacifica**, the aggressor `side` is **best-effort**: it is derived from the
venue's order-flow direction field and is **not yet verified against the venue's
own definition**. We surface this rather than hide it — in the spirit of "gaps
published, not hidden". `edgex` and `extended` carry an explicit aggressor side and
are unaffected.

## Run the demo

```bash
python -m venv .venv && source .venv/bin/activate
pip install pandas pyarrow matplotlib jupyter
jupyter notebook demo.ipynb
```

The notebook reads only the Parquet files in `data/`. Outputs are committed so you
can read it without running anything.

## License

See [`TERMS.md`](TERMS.md). The samples are for **evaluation only** — no
redistribution. Contact: `hello@tickorigin.com`.
