# student_1 — alpha history

Appended once per run, beside the daily log. Measures whether the trades we made actually earned anything:

- **Excess return** — our return minus the benchmark's over the same window. Did we beat the market on the names we picked?
- **Jensen's alpha** — our return minus beta x the benchmark's. Did we beat it *after adjusting for the risk taken*? The stricter test, and the honest one for a deliberately high-beta book.
- **Information coefficient (IC)** — correlation between the composite score at entry and the realised return. Do the indicators predict anything?

## Latest

| Metric | Value |
| --- | --- |
| Trades measured | 12 (5 still open) |
| Mean return | -0.59% |
| Mean excess vs SPY | +2.67% |
| Mean Jensen's alpha | +3.02% |
| Total P&L on these trades | $-521.43 |
| Win rate | 50.00% |
| Signal IC | n/a |

> **Small sample.** 12 trades. Significance needs 30+ as a bare minimum and realistically hundreds, and beta is itself noisy over a short period. These numbers describe what happened; they do not establish whether the strategy works.

## History

| Date | UTC | Run | Trades | Open | Mean return | Excess | Jensen | Win rate | IC | Total P&L | Data |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 2026-10-26 | 10:29 | backfill | 12 | 8 | +0.54% | +1.26% | +1.65% | 66.67% | n/a | $582.80 | ALPACA_LIVE |
| 2026-10-27 | 00:41 | snapshot | 12 | 8 | +0.87% | +1.11% | +1.56% | 83.33% | n/a | $921.41 | ALPACA_LIVE |
| 2026-10-28 | 00:39 | snapshot | 12 | 8 | +0.98% | +0.83% | +1.32% | 83.33% | n/a | $1,129.82 | ALPACA_LIVE |
| 2026-10-29 | 01:09 | snapshot | 12 | 8 | +0.72% | +0.35% | +0.87% | 83.33% | n/a | $758.72 | ALPACA_LIVE |
| 2026-10-30 | 01:15 | snapshot | 12 | 8 | +1.22% | +1.09% | +1.58% | 75.00% | n/a | $1,470.81 | ALPACA_LIVE |
| 2026-10-31 | 00:57 | snapshot | 12 | 8 | +0.60% | +1.67% | +2.02% | 66.67% | n/a | $795.71 | ALPACA_LIVE |
| 2026-11-03 | 03:00 | snapshot | 12 | 8 | -0.07% | +1.32% | +1.65% | 50.00% | n/a | $189.63 | ALPACA_LIVE |
| 2026-11-04 | 01:34 | snapshot | 12 | 8 | -0.51% | +0.68% | +1.03% | 50.00% | n/a | $-335.14 | ALPACA_LIVE |
| 2026-11-05 | 01:39 | snapshot | 12 | 8 | +0.39% | +0.50% | +0.97% | 66.67% | n/a | $1,228.12 | ALPACA_LIVE |
| 2026-11-06 | 01:42 | snapshot | 12 | 8 | -2.47% | +0.53% | +0.68% | 50.00% | n/a | $-2,246.47 | ALPACA_LIVE |
| 2026-11-07 | 01:02 | snapshot | 12 | 8 | -2.15% | +0.69% | +0.86% | 50.00% | n/a | $-1,959.43 | ALPACA_LIVE |
| 2026-11-10 | 03:43 | snapshot | 12 | 8 | -0.73% | +0.60% | +0.93% | 58.33% | n/a | $-120.50 | ALPACA_LIVE |
| 2026-11-11 | 01:23 | snapshot | 12 | 8 | -0.78% | +0.80% | +1.10% | 66.67% | n/a | $-169.93 | ALPACA_LIVE |
| 2026-11-12 | 02:24 | snapshot | 12 | 8 | -0.33% | +0.38% | +0.78% | 58.33% | n/a | $292.17 | ALPACA_LIVE |
| 2026-11-13 | 02:02 | snapshot | 12 | 8 | -0.11% | +0.83% | +1.21% | 58.33% | n/a | $556.27 | ALPACA_LIVE |
| 2026-11-14 | 01:35 | snapshot | 12 | 8 | -0.07% | +1.13% | +1.47% | 58.33% | n/a | $703.87 | ALPACA_LIVE |
| 2026-11-17 | 04:05 | snapshot | 12 | 8 | -0.69% | +1.74% | +1.95% | 58.33% | n/a | $154.98 | ALPACA_LIVE |
| 2026-11-18 | 03:03 | snapshot | 12 | 8 | -1.79% | +1.30% | +1.44% | 50.00% | n/a | $-1,303.85 | ALPACA_LIVE |
| 2026-11-19 | 02:44 | snapshot | 12 | 8 | -2.91% | +0.37% | +0.48% | 50.00% | n/a | $-2,724.45 | ALPACA_LIVE |
| 2026-11-20 | 02:29 | snapshot | 12 | 8 | -4.36% | +0.18% | +0.16% | 41.67% | n/a | $-4,640.36 | ALPACA_LIVE |
| 2026-11-21 | 02:41 | snapshot | 12 | 8 | -5.42% | +1.31% | +1.05% | 41.67% | n/a | $-5,864.82 | ALPACA_LIVE |
| 2026-11-24 | 05:26 | snapshot | 12 | 8 | -3.67% | +0.28% | +0.32% | 50.00% | n/a | $-3,743.65 | ALPACA_LIVE |
| 2026-11-25 | 04:29 | snapshot | 12 | 8 | -2.95% | +1.32% | +1.33% | 50.00% | n/a | $-2,760.21 | ALPACA_LIVE |
| 2026-11-26 | 03:42 | snapshot | 12 | 8 | -2.75% | +1.72% | +1.70% | 50.00% | n/a | $-2,507.27 | ALPACA_LIVE |
| 2026-11-27 | 03:43 | snapshot | 12 | 8 | -2.75% | +1.72% | +1.70% | 50.00% | n/a | $-2,507.27 | ALPACA_LIVE |
| 2026-11-28 | 03:27 | snapshot | 12 | 8 | -1.50% | +1.91% | +2.01% | 50.00% | n/a | $-1,038.52 | ALPACA_LIVE |
| 2026-12-01 | 10:05 | snapshot | 12 | 8 | -1.52% | +1.60% | +1.74% | 50.00% | n/a | $-1,023.72 | ALPACA_LIVE |
| 2026-12-02 | 16:56 | snapshot | 12 | 8 | -0.66% | +1.86% | +2.06% | 50.00% | n/a | $-166.00 | ALPACA_LIVE |
| 2026-12-03 | 16:22 | morning | 12 | 5 | -0.77% | +1.82% | +2.02% | 50.00% | n/a | $-268.35 | ALPACA_LIVE |
| 2026-12-03 | 20:30 | afternoon | 12 | 5 | -0.79% | +1.78% | +1.98% | 50.00% | n/a | $-259.68 | ALPACA_LIVE |
| 2026-12-03 | 21:06 | snapshot | 12 | 5 | -0.77% | +1.75% | +1.95% | 50.00% | n/a | $-217.20 | ALPACA_LIVE |
| 2026-12-04 | 10:45 | snapshot | 12 | 5 | -0.77% | +1.75% | +1.95% | 50.00% | n/a | $-217.20 | ALPACA_LIVE |
| 2026-12-05 | 02:59 | snapshot | 12 | 5 | -1.22% | +1.89% | +2.21% | 50.00% | n/a | $-729.96 | ALPACA_LIVE |
| 2026-12-08 | 07:13 | snapshot | 12 | 5 | -1.98% | +1.51% | +1.90% | 41.67% | n/a | $-1,709.67 | ALPACA_LIVE |
| 2026-12-09 | 05:59 | snapshot | 12 | 5 | -1.56% | +1.74% | +2.10% | 41.67% | n/a | $-1,256.16 | ALPACA_LIVE |
| 2026-12-10 | 09:53 | snapshot | 12 | 5 | -1.75% | +1.55% | +1.91% | 41.67% | n/a | $-1,585.45 | ALPACA_LIVE |
| 2026-12-11 | 11:01 | snapshot | 12 | 5 | -2.71% | +1.74% | +2.32% | 33.33% | n/a | $-2,813.11 | ALPACA_LIVE |
| 2026-12-12 | 11:20 | snapshot | 12 | 5 | -2.86% | +1.49% | +2.05% | 33.33% | n/a | $-3,011.55 | ALPACA_LIVE |
| 2026-12-15 | 15:34 | snapshot | 12 | 5 | -2.78% | +2.11% | +2.78% | 33.33% | n/a | $-2,924.54 | ALPACA_LIVE |
| 2026-12-16 | 09:35 | snapshot | 12 | 5 | -3.14% | +2.13% | +2.86% | 33.33% | n/a | $-3,390.67 | ALPACA_LIVE |
| 2026-12-17 | 01:53 | snapshot | 12 | 5 | -2.93% | +1.92% | +2.58% | 33.33% | n/a | $-3,175.37 | ALPACA_LIVE |
| 2026-12-18 | 00:54 | snapshot | 12 | 5 | -2.03% | +1.57% | +1.99% | 41.67% | n/a | $-2,198.51 | ALPACA_LIVE |
| 2026-12-19 | 00:49 | snapshot | 12 | 5 | -0.79% | +2.24% | +2.54% | 50.00% | n/a | $-643.74 | ALPACA_LIVE |
| 2026-12-22 | 02:48 | snapshot | 12 | 5 | -0.59% | +2.21% | +2.46% | 50.00% | n/a | $-451.28 | ALPACA_LIVE |
| 2026-12-23 | 01:34 | snapshot | 12 | 5 | -0.47% | +2.49% | +2.78% | 50.00% | n/a | $-242.04 | ALPACA_LIVE |
| 2026-12-24 | 01:40 | snapshot | 12 | 5 | -0.22% | +2.42% | +2.64% | 58.33% | n/a | $81.96 | ALPACA_LIVE |
| 2026-12-25 | 01:32 | snapshot | 12 | 5 | +0.08% | +2.41% | +2.57% | 58.33% | n/a | $504.27 | ALPACA_LIVE |
| 2026-12-26 | 01:29 | snapshot | 12 | 5 | +0.08% | +2.41% | +2.57% | 58.33% | n/a | $504.27 | ALPACA_LIVE |
| 2026-12-29 | 03:54 | snapshot | 12 | 5 | -0.26% | +2.15% | +2.33% | 58.33% | n/a | $49.53 | ALPACA_LIVE |
| 2026-12-30 | 02:03 | snapshot | 12 | 5 | -0.24% | +2.31% | +2.51% | 58.33% | n/a | $52.23 | ALPACA_LIVE |
| 2026-12-31 | 01:50 | snapshot | 12 | 5 | -0.23% | +2.67% | +2.95% | 50.00% | n/a | $-53.83 | ALPACA_LIVE |
| 2027-01-01 | 01:59 | snapshot | 12 | 5 | -0.59% | +2.67% | +3.02% | 50.00% | n/a | $-521.43 | ALPACA_LIVE |
| 2027-01-02 | 02:08 | snapshot | 12 | 5 | -0.59% | +2.67% | +3.02% | 50.00% | n/a | $-521.43 | ALPACA_LIVE |

## Notes

- backfilled from Alpaca order history: the composite score at entry was not recorded for these trades, so the information coefficient cannot be computed for them
