# S&P 500 Quarterly Stock Picks

Public, timestamped stock picks from a quantitative screening pipeline. Updated quarterly.

## What This Is

Every quarter, a rules-based stock screening engine evaluates all S&P 500 constituents and selects stocks to hold for 12 months. Picks are published here **before** the holding period begins, with git commit timestamps as proof of timing.

Each quarter's picks are graded against SPY (the S&P 500 ETF) at the end of the holding period.

## How It Works

- **Universe:** S&P 500 constituents (reconstituted each quarter)
- **Engine:** Quantitative, rules-based. No discretion, no manual overrides.
- **Hold period:** 12 months from entry
- **Benchmark:** SPY total return over the same period
- **Sizing:** Position weights determined by the engine's composite scoring

The methodology is proprietary. Only picks and results are public.

## Directory Structure

```
picks/          Quarterly pick lists (markdown + CSV)
results/        Graded results after holding period ends
proofs/         OpenTimestamps cryptographic proof files (.ots)
```

## Schedule

| Quarter | Publish Date | Hold Until |
|---------|-------------|------------|
| Q1 | Jan 1 | Jan 1 (next year) |
| Q2 | Apr 1 | Apr 1 (next year) |
| Q3 | Jul 1 | Jul 1 (next year) |
| Q4 | Oct 1 | Oct 1 (next year) |

## Track Record

*First picks publish January 1, 2027.*

## Other Engines

- [Mid-Cap Picks](https://github.com/quarter-investing/midcap) — S&P 400 (mid-cap) quarterly picks
- [Small-Cap Picks](https://github.com/quarter-investing/smallcap) — S&P 600 (small-cap) quarterly picks
- [Micro-Cap Picks](https://github.com/quarter-investing/microcap) — Micro-cap ($200M–$1B) quarterly picks
- [Thesis Engine](https://github.com/quarter-investing/thesis) — Supply chain bottleneck thesis picks

## Verification

Each git commit is timestamped via OpenTimestamps, anchoring it to the Bitcoin blockchain. Proof files are in `proofs/`. Verify with: `ots verify proofs/<filename>.ots`
