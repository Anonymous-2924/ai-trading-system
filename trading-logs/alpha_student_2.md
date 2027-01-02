# student_2 — alpha history

Appended once per run, beside the daily log. Measures whether the trades we made actually earned anything:

- **Excess return** — our return minus the benchmark's over the same window. Did we beat the market on the names we picked?
- **Jensen's alpha** — our return minus beta x the benchmark's. Did we beat it *after adjusting for the risk taken*? The stricter test, and the honest one for a deliberately high-beta book.
- **Information coefficient (IC)** — correlation between the composite score at entry and the realised return. Do the indicators predict anything?

## Latest

| Metric | Value |
| --- | --- |
| Trades measured | 10 (10 still open) |
| Mean return | +1.79% |
| Mean excess vs SPY | +7.16% |
| Mean Jensen's alpha | +6.21% |
| Total P&L on these trades | $1,851.83 |
| Win rate | 70.00% |
| Signal IC | n/a |

> **Small sample.** 10 trades. Significance needs 30+ as a bare minimum and realistically hundreds, and beta is itself noisy over a short period. These numbers describe what happened; they do not establish whether the strategy works.

## History

| Date | UTC | Run | Trades | Open | Mean return | Excess | Jensen | Win rate | IC | Total P&L | Data |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 2026-10-26 | 10:29 | backfill | 10 | 10 | -0.91% | -0.03% | -0.23% | 50.00% | n/a | $-1,378.05 | ALPACA_LIVE |
| 2026-10-27 | 00:42 | snapshot | 10 | 10 | -1.72% | -1.54% | -1.63% | 50.00% | n/a | $-1,798.38 | ALPACA_LIVE |
| 2026-10-28 | 00:41 | snapshot | 10 | 10 | -1.26% | -1.67% | -1.66% | 50.00% | n/a | $-1,685.74 | ALPACA_LIVE |
| 2026-10-29 | 01:10 | snapshot | 10 | 10 | -1.04% | -1.79% | -1.72% | 40.00% | n/a | $-1,204.36 | ALPACA_LIVE |
| 2026-10-30 | 01:16 | snapshot | 10 | 10 | +0.01% | -0.37% | -0.37% | 50.00% | n/a | $263.39 | ALPACA_LIVE |
| 2026-10-31 | 00:58 | snapshot | 10 | 10 | +0.75% | +2.16% | +1.87% | 70.00% | n/a | $752.38 | ALPACA_LIVE |
| 2026-11-03 | 03:02 | snapshot | 10 | 10 | +2.37% | +4.27% | +3.90% | 70.00% | n/a | $1,359.45 | ALPACA_LIVE |
| 2026-11-04 | 01:35 | snapshot | 10 | 10 | +2.04% | +3.63% | +3.31% | 70.00% | n/a | $984.89 | ALPACA_LIVE |
| 2026-11-05 | 01:40 | snapshot | 10 | 10 | +6.31% | +6.28% | +6.23% | 90.00% | n/a | $4,851.01 | ALPACA_LIVE |
| 2026-11-06 | 01:43 | snapshot | 10 | 10 | +3.35% | +7.67% | +6.90% | 60.00% | n/a | $2,611.23 | ALPACA_LIVE |
| 2026-11-07 | 01:04 | snapshot | 10 | 10 | +3.91% | +7.98% | +7.25% | 60.00% | n/a | $3,117.49 | ALPACA_LIVE |
| 2026-11-10 | 03:44 | snapshot | 10 | 10 | +6.36% | +8.16% | +7.81% | 90.00% | n/a | $5,246.10 | ALPACA_LIVE |
| 2026-11-11 | 01:24 | snapshot | 10 | 10 | +5.41% | +7.58% | +7.16% | 90.00% | n/a | $4,143.01 | ALPACA_LIVE |
| 2026-11-12 | 02:25 | snapshot | 10 | 10 | +5.30% | +6.18% | +5.97% | 80.00% | n/a | $4,368.69 | ALPACA_LIVE |
| 2026-11-13 | 02:03 | snapshot | 10 | 10 | +3.81% | +5.03% | +4.77% | 80.00% | n/a | $3,269.67 | ALPACA_LIVE |
| 2026-11-14 | 01:36 | snapshot | 10 | 10 | +3.50% | +5.10% | +4.78% | 80.00% | n/a | $3,511.03 | ALPACA_LIVE |
| 2026-11-17 | 04:06 | snapshot | 10 | 10 | +2.10% | +5.56% | +4.93% | 50.00% | n/a | $2,241.10 | ALPACA_LIVE |
| 2026-11-18 | 03:04 | snapshot | 10 | 10 | +0.93% | +5.38% | +4.59% | 50.00% | n/a | $1,024.57 | ALPACA_LIVE |
| 2026-11-19 | 02:45 | snapshot | 10 | 10 | -0.24% | +4.49% | +3.65% | 50.00% | n/a | $-733.12 | ALPACA_LIVE |
| 2026-11-20 | 02:31 | snapshot | 10 | 10 | -1.79% | +4.82% | +3.67% | 40.00% | n/a | $-1,640.14 | ALPACA_LIVE |
| 2026-11-21 | 02:42 | snapshot | 10 | 10 | -3.28% | +6.61% | +4.93% | 30.00% | n/a | $-2,053.69 | ALPACA_LIVE |
| 2026-11-24 | 05:27 | snapshot | 10 | 10 | -1.10% | +4.64% | +3.63% | 40.00% | n/a | $-862.72 | ALPACA_LIVE |
| 2026-11-25 | 04:30 | snapshot | 10 | 10 | +1.00% | +7.21% | +6.13% | 50.00% | n/a | $1,605.35 | ALPACA_LIVE |
| 2026-11-26 | 03:43 | snapshot | 10 | 10 | +0.91% | +7.40% | +6.28% | 40.00% | n/a | $1,090.74 | ALPACA_LIVE |
| 2026-11-27 | 03:44 | snapshot | 10 | 10 | +0.91% | +7.40% | +6.28% | 40.00% | n/a | $1,090.74 | ALPACA_LIVE |
| 2026-11-28 | 03:28 | snapshot | 10 | 10 | +2.60% | +7.51% | +6.64% | 60.00% | n/a | $2,475.34 | ALPACA_LIVE |
| 2026-12-01 | 10:06 | snapshot | 10 | 10 | +2.73% | +7.22% | +6.43% | 60.00% | n/a | $2,768.06 | ALPACA_LIVE |
| 2026-12-02 | 16:57 | snapshot | 10 | 10 | +4.41% | +8.00% | +7.35% | 60.00% | n/a | $4,491.47 | ALPACA_LIVE |
| 2026-12-03 | 16:23 | morning | 10 | 10 | +2.57% | +6.20% | +5.54% | 60.00% | n/a | $2,373.97 | ALPACA_LIVE |
| 2026-12-03 | 20:31 | afternoon | 10 | 10 | +3.16% | +6.79% | +6.14% | 60.00% | n/a | $3,094.68 | ALPACA_LIVE |
| 2026-12-03 | 21:07 | snapshot | 10 | 10 | +3.17% | +6.76% | +6.11% | 60.00% | n/a | $3,150.84 | ALPACA_LIVE |
| 2026-12-04 | 10:46 | snapshot | 10 | 10 | +3.11% | +6.70% | +6.05% | 60.00% | n/a | $3,100.44 | ALPACA_LIVE |
| 2026-12-05 | 03:01 | snapshot | 10 | 10 | +3.42% | +8.42% | +7.54% | 60.00% | n/a | $3,745.51 | ALPACA_LIVE |
| 2026-12-08 | 07:14 | snapshot | 10 | 10 | +2.84% | +8.77% | +7.74% | 50.00% | n/a | $3,779.05 | ALPACA_LIVE |
| 2026-12-09 | 06:00 | snapshot | 10 | 10 | +2.89% | +8.36% | +7.40% | 50.00% | n/a | $3,704.32 | ALPACA_LIVE |
| 2026-12-10 | 09:54 | snapshot | 10 | 10 | +1.65% | +7.12% | +6.16% | 50.00% | n/a | $3,041.17 | ALPACA_LIVE |
| 2026-12-11 | 11:02 | snapshot | 10 | 10 | -0.29% | +7.94% | +6.53% | 50.00% | n/a | $821.62 | ALPACA_LIVE |
| 2026-12-12 | 11:21 | snapshot | 10 | 10 | -0.30% | +7.68% | +6.31% | 60.00% | n/a | $-543.89 | ALPACA_LIVE |
| 2026-12-15 | 15:35 | snapshot | 10 | 10 | -2.48% | +6.86% | +5.27% | 50.00% | n/a | $-2,946.01 | ALPACA_LIVE |
| 2026-12-16 | 09:36 | snapshot | 10 | 10 | -3.62% | +6.56% | +4.83% | 40.00% | n/a | $-3,896.51 | ALPACA_LIVE |
| 2026-12-17 | 01:54 | snapshot | 10 | 10 | -3.60% | +5.58% | +4.01% | 30.00% | n/a | $-3,788.56 | ALPACA_LIVE |
| 2026-12-18 | 00:55 | snapshot | 10 | 10 | -1.15% | +5.05% | +3.97% | 40.00% | n/a | $-1,157.64 | ALPACA_LIVE |
| 2026-12-19 | 00:49 | snapshot | 10 | 10 | +0.41% | +5.21% | +4.36% | 70.00% | n/a | $-208.97 | ALPACA_LIVE |
| 2026-12-22 | 02:49 | snapshot | 10 | 10 | +1.92% | +6.17% | +5.41% | 60.00% | n/a | $281.64 | ALPACA_LIVE |
| 2026-12-23 | 01:35 | snapshot | 10 | 10 | +1.98% | +6.61% | +5.79% | 70.00% | n/a | $1,230.19 | ALPACA_LIVE |
| 2026-12-24 | 01:41 | snapshot | 10 | 10 | +2.46% | +6.33% | +5.63% | 70.00% | n/a | $1,724.29 | ALPACA_LIVE |
| 2026-12-25 | 01:33 | snapshot | 10 | 10 | +3.01% | +6.15% | +5.57% | 70.00% | n/a | $2,169.08 | ALPACA_LIVE |
| 2026-12-26 | 01:30 | snapshot | 10 | 10 | +3.01% | +6.15% | +5.57% | 70.00% | n/a | $2,169.08 | ALPACA_LIVE |
| 2026-12-29 | 03:55 | snapshot | 10 | 10 | +2.06% | +5.38% | +4.78% | 70.00% | n/a | $1,300.27 | ALPACA_LIVE |
| 2026-12-30 | 02:04 | snapshot | 10 | 10 | +2.95% | +6.60% | +5.94% | 70.00% | n/a | $2,578.59 | ALPACA_LIVE |
| 2026-12-31 | 01:51 | snapshot | 10 | 10 | +2.53% | +7.04% | +6.24% | 70.00% | n/a | $2,497.45 | ALPACA_LIVE |
| 2027-01-01 | 02:01 | snapshot | 10 | 10 | +1.79% | +7.16% | +6.21% | 70.00% | n/a | $1,851.83 | ALPACA_LIVE |
| 2027-01-02 | 02:08 | snapshot | 10 | 10 | +1.79% | +7.16% | +6.21% | 70.00% | n/a | $1,851.83 | ALPACA_LIVE |

## Notes

- backfilled from Alpaca order history: the composite score at entry was not recorded for these trades, so the information coefficient cannot be computed for them
