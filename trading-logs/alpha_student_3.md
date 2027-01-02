# student_3 — alpha history

Appended once per run, beside the daily log. Measures whether the trades we made actually earned anything:

- **Excess return** — our return minus the benchmark's over the same window. Did we beat the market on the names we picked?
- **Jensen's alpha** — our return minus beta x the benchmark's. Did we beat it *after adjusting for the risk taken*? The stricter test, and the honest one for a deliberately high-beta book.
- **Information coefficient (IC)** — correlation between the composite score at entry and the realised return. Do the indicators predict anything?

## Latest

| Metric | Value |
| --- | --- |
| Trades measured | 10 (6 still open) |
| Mean return | +1.82% |
| Mean excess vs SPY | +5.95% |
| Mean Jensen's alpha | +3.65% |
| Total P&L on these trades | $3,054.25 |
| Win rate | 60.00% |
| Signal IC | n/a |

> **Small sample.** 10 trades. Significance needs 30+ as a bare minimum and realistically hundreds, and beta is itself noisy over a short period. These numbers describe what happened; they do not establish whether the strategy works.

## History

| Date | UTC | Run | Trades | Open | Mean return | Excess | Jensen | Win rate | IC | Total P&L | Data |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 2026-10-26 | 10:29 | backfill | 10 | 8 | +1.08% | +1.98% | +1.72% | 60.00% | n/a | $932.20 | ALPACA_LIVE |
| 2026-10-27 | 00:43 | snapshot | 10 | 8 | +1.62% | +1.96% | +2.00% | 70.00% | n/a | $1,410.42 | ALPACA_LIVE |
| 2026-10-28 | 00:42 | snapshot | 10 | 8 | +1.68% | +1.55% | +1.82% | 50.00% | n/a | $1,319.69 | ALPACA_LIVE |
| 2026-10-29 | 01:11 | snapshot | 10 | 8 | +1.81% | +1.41% | +1.82% | 50.00% | n/a | $1,314.20 | ALPACA_LIVE |
| 2026-10-30 | 01:17 | snapshot | 10 | 8 | +3.60% | +3.49% | +3.76% | 70.00% | n/a | $2,984.36 | ALPACA_LIVE |
| 2026-10-31 | 00:59 | snapshot | 10 | 8 | +3.37% | +4.70% | +4.22% | 70.00% | n/a | $3,205.12 | ALPACA_LIVE |
| 2026-11-03 | 03:03 | snapshot | 10 | 8 | +3.93% | +5.64% | +4.97% | 70.00% | n/a | $3,961.40 | ALPACA_LIVE |
| 2026-11-04 | 01:37 | snapshot | 10 | 8 | +2.91% | +4.38% | +3.83% | 70.00% | n/a | $2,931.54 | ALPACA_LIVE |
| 2026-11-05 | 01:41 | snapshot | 10 | 8 | +5.78% | +5.96% | +6.08% | 70.00% | n/a | $5,678.90 | ALPACA_LIVE |
| 2026-11-06 | 01:45 | snapshot | 10 | 8 | +3.51% | +7.16% | +5.48% | 70.00% | n/a | $3,673.33 | ALPACA_LIVE |
| 2026-11-07 | 01:05 | snapshot | 10 | 8 | +2.75% | +6.19% | +4.62% | 70.00% | n/a | $3,036.12 | ALPACA_LIVE |
| 2026-11-10 | 03:45 | snapshot | 10 | 8 | +4.44% | +6.08% | +5.44% | 70.00% | n/a | $4,462.48 | ALPACA_LIVE |
| 2026-11-11 | 01:25 | snapshot | 10 | 8 | +3.73% | +5.66% | +4.87% | 70.00% | n/a | $4,067.92 | ALPACA_LIVE |
| 2026-11-12 | 02:26 | snapshot | 10 | 8 | +3.93% | +4.83% | +4.57% | 70.00% | n/a | $4,262.24 | ALPACA_LIVE |
| 2026-11-13 | 02:04 | snapshot | 10 | 8 | +2.35% | +3.52% | +3.12% | 70.00% | n/a | $3,106.53 | ALPACA_LIVE |
| 2026-11-14 | 01:37 | snapshot | 10 | 8 | +2.87% | +4.34% | +3.79% | 70.00% | n/a | $3,640.54 | ALPACA_LIVE |
| 2026-11-17 | 04:07 | snapshot | 10 | 8 | +2.55% | +5.51% | +4.19% | 70.00% | n/a | $3,429.75 | ALPACA_LIVE |
| 2026-11-18 | 03:05 | snapshot | 10 | 8 | +0.62% | +4.38% | +2.65% | 60.00% | n/a | $1,836.11 | ALPACA_LIVE |
| 2026-11-19 | 02:46 | snapshot | 10 | 8 | +1.00% | +4.98% | +3.13% | 60.00% | n/a | $2,125.69 | ALPACA_LIVE |
| 2026-11-20 | 02:32 | snapshot | 10 | 8 | -1.19% | +4.29% | +1.66% | 50.00% | n/a | $278.62 | ALPACA_LIVE |
| 2026-11-21 | 02:43 | snapshot | 10 | 8 | -2.45% | +5.66% | +1.67% | 60.00% | n/a | $-470.54 | ALPACA_LIVE |
| 2026-11-24 | 05:28 | snapshot | 10 | 8 | -0.67% | +4.12% | +1.85% | 60.00% | n/a | $1,036.16 | ALPACA_LIVE |
| 2026-11-25 | 04:31 | snapshot | 10 | 8 | +1.26% | +6.43% | +3.96% | 60.00% | n/a | $3,115.06 | ALPACA_LIVE |
| 2026-11-26 | 03:44 | snapshot | 10 | 8 | +1.93% | +7.32% | +4.74% | 60.00% | n/a | $3,514.00 | ALPACA_LIVE |
| 2026-11-27 | 03:46 | snapshot | 10 | 8 | +1.93% | +7.32% | +4.74% | 60.00% | n/a | $3,514.00 | ALPACA_LIVE |
| 2026-11-28 | 03:28 | snapshot | 10 | 8 | +2.66% | +6.78% | +4.86% | 60.00% | n/a | $4,115.22 | ALPACA_LIVE |
| 2026-12-01 | 10:07 | snapshot | 10 | 8 | +2.01% | +5.79% | +4.04% | 60.00% | n/a | $3,434.41 | ALPACA_LIVE |
| 2026-12-02 | 16:58 | snapshot | 10 | 8 | +2.21% | +5.25% | +3.88% | 60.00% | n/a | $3,438.85 | ALPACA_LIVE |
| 2026-12-03 | 16:24 | morning | 10 | 6 | +1.46% | +4.54% | +3.16% | 50.00% | n/a | $2,696.56 | ALPACA_LIVE |
| 2026-12-03 | 20:32 | afternoon | 10 | 6 | +1.55% | +4.65% | +3.26% | 60.00% | n/a | $2,780.73 | ALPACA_LIVE |
| 2026-12-03 | 21:08 | snapshot | 10 | 6 | +1.56% | +4.63% | +3.25% | 60.00% | n/a | $2,797.58 | ALPACA_LIVE |
| 2026-12-04 | 10:47 | snapshot | 10 | 6 | +1.45% | +4.52% | +3.14% | 60.00% | n/a | $2,710.26 | ALPACA_LIVE |
| 2026-12-05 | 03:01 | snapshot | 10 | 6 | +1.67% | +5.58% | +3.46% | 60.00% | n/a | $3,018.89 | ALPACA_LIVE |
| 2026-12-08 | 07:15 | snapshot | 10 | 6 | +1.45% | +5.92% | +3.31% | 60.00% | n/a | $2,877.40 | ALPACA_LIVE |
| 2026-12-09 | 06:01 | snapshot | 10 | 6 | +1.80% | +5.99% | +3.63% | 60.00% | n/a | $3,216.94 | ALPACA_LIVE |
| 2026-12-10 | 09:55 | snapshot | 10 | 6 | +2.07% | +6.27% | +3.90% | 60.00% | n/a | $3,454.32 | ALPACA_LIVE |
| 2026-12-11 | 11:03 | snapshot | 10 | 6 | +1.41% | +7.26% | +3.45% | 50.00% | n/a | $2,835.20 | ALPACA_LIVE |
| 2026-12-12 | 11:22 | snapshot | 10 | 6 | +1.20% | +6.91% | +3.23% | 50.00% | n/a | $2,580.19 | ALPACA_LIVE |
| 2026-12-15 | 15:36 | snapshot | 10 | 6 | +0.58% | +7.07% | +2.71% | 50.00% | n/a | $1,796.89 | ALPACA_LIVE |
| 2026-12-16 | 09:37 | snapshot | 10 | 6 | -0.33% | +6.69% | +1.86% | 50.00% | n/a | $793.87 | ALPACA_LIVE |
| 2026-12-17 | 01:55 | snapshot | 10 | 6 | -0.64% | +5.79% | +1.48% | 50.00% | n/a | $521.89 | ALPACA_LIVE |
| 2026-12-18 | 00:56 | snapshot | 10 | 6 | -0.19% | +4.44% | +1.70% | 50.00% | n/a | $937.32 | ALPACA_LIVE |
| 2026-12-19 | 00:50 | snapshot | 10 | 6 | +1.50% | +5.29% | +3.28% | 50.00% | n/a | $2,452.47 | ALPACA_LIVE |
| 2026-12-22 | 02:50 | snapshot | 10 | 6 | +1.63% | +5.09% | +3.37% | 60.00% | n/a | $2,646.79 | ALPACA_LIVE |
| 2026-12-23 | 01:36 | snapshot | 10 | 6 | +1.94% | +5.64% | +3.71% | 60.00% | n/a | $3,039.63 | ALPACA_LIVE |
| 2026-12-24 | 01:42 | snapshot | 10 | 6 | +2.40% | +5.64% | +4.11% | 60.00% | n/a | $3,574.49 | ALPACA_LIVE |
| 2026-12-25 | 01:34 | snapshot | 10 | 6 | +2.99% | +5.79% | +4.64% | 60.00% | n/a | $4,209.17 | ALPACA_LIVE |
| 2026-12-26 | 01:31 | snapshot | 10 | 6 | +2.99% | +5.79% | +4.64% | 60.00% | n/a | $4,209.17 | ALPACA_LIVE |
| 2026-12-29 | 03:56 | snapshot | 10 | 6 | +2.60% | +5.51% | +4.27% | 60.00% | n/a | $3,864.71 | ALPACA_LIVE |
| 2026-12-30 | 02:05 | snapshot | 10 | 6 | +2.81% | +5.91% | +4.50% | 60.00% | n/a | $4,097.62 | ALPACA_LIVE |
| 2026-12-31 | 01:52 | snapshot | 10 | 6 | +2.56% | +6.18% | +4.32% | 60.00% | n/a | $3,723.68 | ALPACA_LIVE |
| 2027-01-01 | 02:02 | snapshot | 10 | 6 | +1.82% | +5.95% | +3.65% | 60.00% | n/a | $3,054.25 | ALPACA_LIVE |
| 2027-01-02 | 02:09 | snapshot | 10 | 6 | +1.82% | +5.95% | +3.65% | 60.00% | n/a | $3,054.25 | ALPACA_LIVE |

## Notes

- backfilled from Alpaca order history: the composite score at entry was not recorded for these trades, so the information coefficient cannot be computed for them
