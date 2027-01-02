# student_3 — daily trading log

Appended once per run by the trading pipeline and committed back to the repository by GitHub Actions, so the 15-20 day history survives the runner.

## Summary

| Metric | Value |
| --- | --- |
| Runs recorded | 63 |
| Latest equity | $102,388.90 |
| Total P&L | $2,388.90 |
| Total P&L % | +2.39% |
| Best day | +3.20% on 2026-11-05 |
| Worst day | -3.53% on 2026-11-06 |
| Peak equity | $106,451.69 on 2026-11-05 |
| Up days | 34 |
| Down days | 25 |
| Flat days | 4 |
| Last data source | ALPACA_LIVE |
| Last engine | deterministic_rule_engine |

## Daily history

**Signals B/S/H** counts the recommendation made for each symbol in the universe, not trades. A SELL signal on a symbol that is not held is no action — this book is long-only and never shorts — so the SELL count is usually larger than the number of sell orders actually sent. **Orders sent** is what reached Alpaca.

| Date | UTC time | Equity | Cash | Buying power | Day P&L | Day % | Total P&L | Total % | Held | Signals B/S/H | Orders sent | Data | Engine | Mode |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 2026-10-17 | 14:03 | $100,000.00 | $100,000.00 | $400,000.00 | $0.00 | +0.00% | $0.00 | +0.00% | 0 | 8/3/3 | 5 | ALPACA_LIVE | deterministic_rule_engine | execute |
| 2026-10-19 | 23:02 | $100,079.47 | $42,855.91 | $323,772.86 | $79.47 | +0.08% | $79.47 | +0.08% | 5 | 7/4/3 | 1 | ALPACA_LIVE | crewai_agents | execute |
| 2026-10-20 | 00:33 | $100,135.28 | $42,855.91 | $323,917.31 | $135.28 | +0.14% | $135.28 | +0.14% | 5 | 7/4/3 | 0 | ALPACA_LIVE | deterministic_rule_engine | analyse |
| 2026-10-20 | 22:35 | $100,573.68 | $34,923.39 | $315,628.71 | $495.50 | +0.50% | $573.68 | +0.57% | 6 | 1/3/10 | 1 | ALPACA_LIVE | crewai_agents | execute |
| 2026-10-21 | 00:04 | $100,510.68 | $34,923.39 | $315,464.85 | $432.50 | +0.43% | $510.68 | +0.51% | 6 | 7/3/4 | 0 | ALPACA_LIVE | deterministic_rule_engine | analyse |
| 2026-10-21 | 22:39 | $100,504.73 | $27,061.76 | $288,932.57 | $-184.39 | -0.18% | $504.73 | +0.50% | 7 | 3/0/11 | 3 | ALPACA_LIVE | crewai_agents | execute |
| 2026-10-22 | 00:09 | $100,521.83 | $27,061.76 | $289,135.83 | $-167.29 | -0.17% | $521.83 | +0.52% | 7 | 8/2/4 | 0 | ALPACA_LIVE | deterministic_rule_engine | analyse |
| 2026-10-22 | 22:37 | $101,608.25 | $2,619.84 | $287,646.92 | $1,000.66 | +0.99% | $1,608.25 | +1.61% | 10 | 7/2/5 | 2 | ALPACA_LIVE | crewai_agents | execute |
| 2026-10-23 | 00:07 | $101,554.85 | $2,619.84 | $287,497.39 | $947.26 | +0.94% | $1,554.85 | +1.55% | 10 | 7/4/3 | 0 | ALPACA_LIVE | deterministic_rule_engine | analyse |
| 2026-10-23 | 22:31 | $100,939.92 | $20,735.06 | $299,538.78 | $-802.01 | -0.79% | $939.92 | +0.94% | 8 | 1/0/13 | 1 | ALPACA_LIVE | crewai_agents | execute |
| 2026-10-23 | 23:58 | $100,963.10 | $20,735.06 | $299,541.30 | $-778.84 | -0.77% | $963.10 | +0.96% | 8 | 7/4/3 | 0 | ALPACA_LIVE | deterministic_rule_engine | analyse |
| 2026-10-27 | 00:43 | $101,311.61 | $12,798.18 | $299,030.31 | $386.14 | +0.38% | $1,311.61 | +1.31% | 9 | 7/5/2 | 0 | ALPACA_LIVE | deterministic_rule_engine | analyse |
| 2026-10-28 | 00:42 | $101,577.18 | $12,798.17 | $299,773.92 | $224.74 | +0.22% | $1,577.18 | +1.58% | 9 | 7/3/4 | 0 | ALPACA_LIVE | deterministic_rule_engine | analyse |
| 2026-10-29 | 01:11 | $101,972.18 | $12,798.17 | $300,879.91 | $338.26 | +0.33% | $1,972.18 | +1.97% | 9 | 7/2/5 | 0 | ALPACA_LIVE | deterministic_rule_engine | analyse |
| 2026-10-30 | 01:17 | $103,894.46 | $12,798.17 | $306,262.30 | $2,238.00 | +2.20% | $3,894.46 | +3.89% | 9 | 9/2/3 | 0 | ALPACA_LIVE | deterministic_rule_engine | analyse |
| 2026-10-31 | 00:59 | $103,547.59 | $12,798.17 | $305,291.04 | $15.18 | +0.01% | $3,547.59 | +3.55% | 9 | 9/4/1 | 0 | ALPACA_LIVE | deterministic_rule_engine | analyse |
| 2026-11-03 | 03:03 | $104,464.33 | $12,798.17 | $307,857.92 | $861.61 | +0.83% | $4,464.33 | +4.46% | 9 | 8/5/1 | 0 | ALPACA_LIVE | deterministic_rule_engine | analyse |
| 2026-11-04 | 01:37 | $102,921.83 | $12,798.17 | $303,538.92 | $-1,440.48 | -1.38% | $2,921.83 | +2.92% | 9 | 8/5/1 | 0 | ALPACA_LIVE | deterministic_rule_engine | analyse |
| 2026-11-05 | 01:41 | $106,451.69 | $12,798.17 | $313,422.54 | $3,298.52 | +3.20% | $6,451.69 | +6.45% | 9 | 9/5/0 | 0 | ALPACA_LIVE | deterministic_rule_engine | analyse |
| 2026-11-06 | 01:45 | $102,552.53 | $12,798.17 | $302,504.89 | $-3,754.20 | -3.53% | $2,552.53 | +2.55% | 9 | 8/6/0 | 0 | ALPACA_LIVE | deterministic_rule_engine | analyse |
| 2026-11-07 | 01:05 | $102,839.33 | $12,798.17 | $303,307.93 | $-804.79 | -0.78% | $2,839.33 | +2.84% | 9 | 7/6/1 | 0 | ALPACA_LIVE | deterministic_rule_engine | analyse |
| 2026-11-10 | 03:45 | $104,209.07 | $12,798.17 | $307,143.19 | $1,384.19 | +1.35% | $4,209.07 | +4.21% | 9 | 8/6/0 | 0 | ALPACA_LIVE | deterministic_rule_engine | analyse |
| 2026-11-11 | 01:25 | $103,521.79 | $12,798.17 | $305,218.82 | $-724.09 | -0.69% | $3,521.79 | +3.52% | 9 | 8/6/0 | 0 | ALPACA_LIVE | deterministic_rule_engine | analyse |
| 2026-11-12 | 02:26 | $103,995.18 | $12,798.17 | $306,544.32 | $371.29 | +0.36% | $3,995.18 | +4.00% | 9 | 7/3/4 | 0 | ALPACA_LIVE | deterministic_rule_engine | analyse |
| 2026-11-13 | 02:04 | $102,762.02 | $12,798.17 | $303,091.45 | $-1,258.19 | -1.21% | $2,762.02 | +2.76% | 9 | 7/5/2 | 0 | ALPACA_LIVE | deterministic_rule_engine | analyse |
| 2026-11-14 | 01:37 | $102,745.93 | $12,798.17 | $303,046.42 | $114.73 | +0.11% | $2,745.93 | +2.75% | 9 | 7/5/2 | 0 | ALPACA_LIVE | deterministic_rule_engine | analyse |
| 2026-11-17 | 04:07 | $102,361.19 | $12,798.17 | $301,969.14 | $-724.72 | -0.70% | $2,361.19 | +2.36% | 9 | 7/6/1 | 0 | ALPACA_LIVE | deterministic_rule_engine | analyse |
| 2026-11-18 | 03:05 | $100,682.25 | $12,798.17 | $297,268.11 | $-1,903.15 | -1.86% | $682.25 | +0.68% | 9 | 4/7/3 | 0 | ALPACA_LIVE | deterministic_rule_engine | analyse |
| 2026-11-19 | 02:46 | $101,031.76 | $12,798.17 | $298,246.72 | $393.98 | +0.39% | $1,031.76 | +1.03% | 9 | 4/7/3 | 0 | ALPACA_LIVE | deterministic_rule_engine | analyse |
| 2026-11-20 | 02:32 | $98,803.85 | $12,798.17 | $292,008.59 | $-2,078.10 | -2.06% | $-1,196.15 | -1.20% | 9 | 3/7/4 | 0 | ALPACA_LIVE | deterministic_rule_engine | analyse |
| 2026-11-21 | 02:43 | $97,984.52 | $12,798.17 | $289,714.46 | $-802.71 | -0.81% | $-2,015.48 | -2.02% | 9 | 2/8/4 | 0 | ALPACA_LIVE | deterministic_rule_engine | analyse |
| 2026-11-24 | 05:28 | $99,845.38 | $12,798.17 | $294,924.88 | $2,155.97 | +2.21% | $-154.62 | -0.15% | 9 | 3/9/2 | 0 | ALPACA_LIVE | deterministic_rule_engine | analyse |
| 2026-11-25 | 04:31 | $101,800.26 | $12,798.17 | $300,398.53 | $2,078.94 | +2.08% | $1,800.26 | +1.80% | 9 | 4/8/2 | 0 | ALPACA_LIVE | deterministic_rule_engine | analyse |
| 2026-11-26 | 03:44 | $102,440.55 | $12,798.17 | $302,191.34 | $523.85 | +0.51% | $2,440.55 | +2.44% | 9 | 5/7/2 | 0 | ALPACA_LIVE | deterministic_rule_engine | analyse |
| 2026-11-27 | 03:46 | $102,814.16 | $12,798.17 | $303,237.45 | $373.61 | +0.36% | $2,814.16 | +2.81% | 9 | 5/7/2 | 0 | ALPACA_LIVE | deterministic_rule_engine | analyse |
| 2026-11-28 | 03:28 | $103,171.50 | $12,798.17 | $304,238.01 | $730.95 | +0.71% | $3,171.50 | +3.17% | 9 | 5/5/4 | 0 | ALPACA_LIVE | deterministic_rule_engine | analyse |
| 2026-12-01 | 10:07 | $102,703.93 | $12,798.17 | $302,928.82 | $-117.81 | -0.11% | $2,703.93 | +2.70% | 9 | 4/7/3 | 0 | ALPACA_LIVE | deterministic_rule_engine | analyse |
| 2026-12-02 | 16:58 | $103,158.06 | $12,798.17 | $304,200.36 | $482.11 | +0.47% | $3,158.06 | +3.16% | 9 | 5/4/5 | 0 | ALPACA_LIVE | deterministic_rule_engine | analyse |
| 2026-12-03 | 16:24 | $102,071.85 | $12,798.17 | $301,158.98 | $-564.79 | -0.55% | $2,071.85 | +2.07% | 9 | 2/6/6 | 3 | ALPACA_LIVE | deterministic_rule_engine | execute |
| 2026-12-03 | 20:32 | $102,097.81 | $31,617.64 | $323,815.02 | $-538.83 | -0.53% | $2,097.81 | +2.10% | 6 | 2/6/6 | 0 | ALPACA_LIVE | deterministic_rule_engine | execute |
| 2026-12-03 | 21:08 | $102,141.74 | $31,617.64 | $323,938.03 | $-494.90 | -0.48% | $2,141.74 | +2.14% | 6 | 2/6/6 | 0 | ALPACA_LIVE | deterministic_rule_engine | analyse |
| 2026-12-04 | 10:47 | $102,501.34 | $31,617.24 | $324,944.44 | $369.44 | +0.36% | $2,501.34 | +2.50% | 6 | 2/6/6 | 0 | ALPACA_LIVE | deterministic_rule_engine | analyse |
| 2026-12-05 | 03:01 | $102,413.08 | $31,617.24 | $324,697.32 | $281.18 | +0.28% | $2,413.08 | +2.41% | 6 | 2/6/6 | 0 | ALPACA_LIVE | deterministic_rule_engine | analyse |
| 2026-12-08 | 07:15 | $101,953.64 | $31,617.24 | $323,410.88 | $-419.91 | -0.41% | $1,953.64 | +1.95% | 6 | 3/7/4 | 0 | ALPACA_LIVE | deterministic_rule_engine | analyse |
| 2026-12-09 | 06:01 | $102,505.54 | $31,617.24 | $324,956.19 | $318.10 | +0.31% | $2,505.54 | +2.51% | 6 | 4/6/4 | 0 | ALPACA_LIVE | deterministic_rule_engine | analyse |
| 2026-12-10 | 09:55 | $102,631.25 | $31,617.24 | $325,308.20 | $-159.25 | -0.15% | $2,631.25 | +2.63% | 6 | 5/6/3 | 0 | ALPACA_LIVE | deterministic_rule_engine | analyse |
| 2026-12-11 | 11:03 | $102,410.05 | $31,617.24 | $324,688.82 | $215.86 | +0.21% | $2,410.05 | +2.41% | 6 | 5/7/2 | 0 | ALPACA_LIVE | deterministic_rule_engine | analyse |
| 2026-12-12 | 11:22 | $101,924.59 | $31,617.24 | $323,329.55 | $-0.00 | -0.00% | $1,924.59 | +1.92% | 6 | 6/7/1 | 0 | ALPACA_LIVE | deterministic_rule_engine | analyse |
| 2026-12-15 | 15:36 | $101,128.84 | $31,617.24 | $321,101.43 | $-392.41 | -0.39% | $1,128.84 | +1.13% | 6 | 4/7/3 | 0 | ALPACA_LIVE | deterministic_rule_engine | analyse |
| 2026-12-16 | 09:37 | $100,045.04 | $31,617.24 | $318,066.81 | $-180.66 | -0.18% | $45.04 | +0.04% | 6 | 3/6/5 | 0 | ALPACA_LIVE | deterministic_rule_engine | analyse |
| 2026-12-17 | 01:55 | $99,693.34 | $31,617.24 | $317,082.05 | $-532.36 | -0.53% | $-306.66 | -0.31% | 6 | 3/6/5 | 0 | ALPACA_LIVE | deterministic_rule_engine | analyse |
| 2026-12-18 | 00:56 | $100,622.46 | $31,617.24 | $319,683.57 | $761.75 | +0.76% | $622.46 | +0.62% | 6 | 4/5/5 | 0 | ALPACA_LIVE | deterministic_rule_engine | analyse |
| 2026-12-19 | 00:50 | $101,899.74 | $31,617.24 | $323,259.96 | $1,632.84 | +1.63% | $1,899.74 | +1.90% | 6 | 7/4/3 | 0 | ALPACA_LIVE | deterministic_rule_engine | analyse |
| 2026-12-22 | 02:50 | $102,135.38 | $31,617.24 | $323,919.74 | $345.28 | +0.34% | $2,135.38 | +2.14% | 6 | 7/4/3 | 0 | ALPACA_LIVE | deterministic_rule_engine | analyse |
| 2026-12-23 | 01:36 | $102,417.77 | $31,617.24 | $324,710.43 | $439.48 | +0.43% | $2,417.77 | +2.42% | 6 | 6/4/4 | 0 | ALPACA_LIVE | deterministic_rule_engine | analyse |
| 2026-12-24 | 01:42 | $102,985.23 | $31,617.24 | $326,299.34 | $610.66 | +0.60% | $2,985.23 | +2.99% | 6 | 7/3/4 | 0 | ALPACA_LIVE | deterministic_rule_engine | analyse |
| 2026-12-25 | 01:34 | $103,496.19 | $31,617.24 | $327,730.01 | $579.32 | +0.56% | $3,496.19 | +3.50% | 6 | 8/2/4 | 0 | ALPACA_LIVE | deterministic_rule_engine | analyse |
| 2026-12-26 | 01:31 | $103,551.40 | $31,617.24 | $327,884.60 | $0.00 | +0.00% | $3,551.40 | +3.55% | 6 | 8/2/4 | 0 | ALPACA_LIVE | deterministic_rule_engine | analyse |
| 2026-12-29 | 03:56 | $103,106.10 | $31,617.24 | $326,637.78 | $-445.30 | -0.43% | $3,106.10 | +3.11% | 6 | 7/2/5 | 0 | ALPACA_LIVE | deterministic_rule_engine | analyse |
| 2026-12-30 | 02:05 | $103,460.50 | $31,617.24 | $327,630.08 | $256.00 | +0.25% | $3,460.50 | +3.46% | 6 | 8/3/3 | 0 | ALPACA_LIVE | deterministic_rule_engine | analyse |
| 2026-12-31 | 01:52 | $103,043.79 | $31,617.24 | $326,463.31 | $-375.93 | -0.36% | $3,043.79 | +3.04% | 6 | 5/3/6 | 0 | ALPACA_LIVE | deterministic_rule_engine | analyse |
| 2027-01-01 | 02:02 | $102,381.20 | $31,617.24 | $324,608.05 | $-677.75 | -0.66% | $2,381.20 | +2.38% | 6 | 4/3/7 | 0 | ALPACA_LIVE | deterministic_rule_engine | analyse |
| 2027-01-02 | 02:09 | $102,388.90 | $31,617.24 | $324,629.62 | $-0.00 | -0.00% | $2,388.90 | +2.39% | 6 | 4/3/7 | 0 | ALPACA_LIVE | deterministic_rule_engine | analyse |

## Notes

- OHLCV for 14/14 symbols (plus 2 benchmark(s)) in 1 HTTP request(s); intraday bars for 14 symbol(s); 34 news article(s) in the last 48h; LLM disabled for this run (provider=none or --no-llm); the deterministic rule engine decides everything.; exits processed first; $15,595 of freed capital is available to this run's entries; high-beta sleeve is 43% of this run's entries; orders NOT submitted: mode=analyse, require_human_approval=True. Submission needs mode=execute AND REQUIRE_HUMAN_APPROVAL=false
- OHLCV for 14/14 symbols (plus 2 benchmark(s)) in 1 HTTP request(s); intraday bars for 14 symbol(s); 41 news article(s) in the last 48h; LLM disabled for this run (provider=none or --no-llm); the deterministic rule engine decides everything.; exits processed first; $15,387 of freed capital is available to this run's entries; high-beta sleeve is 0% of this run's entries, below the 30% mandate — the signal engine did not produce enough high-beta BUYs today; the mandate is measured on the whole book
- OHLCV for 14/14 symbols (plus 2 benchmark(s)) in 1 HTTP request(s); intraday bars for 14 symbol(s); 46 news article(s) in the last 48h; LLM disabled for this run (provider=none or --no-llm); the deterministic rule engine decides everything.; exits processed first; $15,260 of freed capital is available to this run's entries; high-beta sleeve is 35% of this run's entries; orders NOT submitted: mode=analyse, require_human_approval=True. Submission needs mode=execute AND REQUIRE_HUMAN_APPROVAL=false
- OHLCV for 14/14 symbols (plus 2 benchmark(s)) in 1 HTTP request(s); intraday bars for 14 symbol(s); 50 news article(s) in the last 48h; LLM disabled for this run (provider=none or --no-llm); the deterministic rule engine decides everything.; exits processed first; $15,355 of freed capital is available to this run's entries; high-beta sleeve is 44% of this run's entries; orders NOT submitted: mode=analyse, require_human_approval=True. Submission needs mode=execute AND REQUIRE_HUMAN_APPROVAL=false
- OHLCV for 14/14 symbols (plus 2 benchmark(s)) in 1 HTTP request(s); intraday bars for 14 symbol(s); 37 news article(s) in the last 48h; LLM disabled for this run (provider=none or --no-llm); the deterministic rule engine decides everything.; exits processed first; $15,566 of freed capital is available to this run's entries; high-beta sleeve is 55% of this run's entries; orders NOT submitted: mode=analyse, require_human_approval=True. Submission needs mode=execute AND REQUIRE_HUMAN_APPROVAL=false
- OHLCV for 14/14 symbols (plus 2 benchmark(s)) in 1 HTTP request(s); intraday bars for 14 symbol(s); 28 news article(s) in the last 48h; LLM disabled for this run (provider=none or --no-llm); the deterministic rule engine decides everything.; exits processed first; $15,547 of freed capital is available to this run's entries; high-beta sleeve is 41% of this run's entries; orders NOT submitted: mode=analyse, require_human_approval=True. Submission needs mode=execute AND REQUIRE_HUMAN_APPROVAL=false
- OHLCV for 14/14 symbols (plus 2 benchmark(s)) in 1 HTTP request(s); intraday bars for 14 symbol(s); 43 news article(s) in the last 48h; LLM disabled for this run (provider=none or --no-llm); the deterministic rule engine decides everything.; exits processed first; $15,715 of freed capital is available to this run's entries; high-beta sleeve is 35% of this run's entries; orders NOT submitted: mode=analyse, require_human_approval=True. Submission needs mode=execute AND REQUIRE_HUMAN_APPROVAL=false
- OHLCV for 14/14 symbols (plus 2 benchmark(s)) in 1 HTTP request(s); intraday bars for 14 symbol(s); 31 news article(s) in the last 48h; LLM disabled for this run (provider=none or --no-llm); the deterministic rule engine decides everything.; exits processed first; $15,765 of freed capital is available to this run's entries; high-beta sleeve is 45% of this run's entries; orders NOT submitted: mode=analyse, require_human_approval=True. Submission needs mode=execute AND REQUIRE_HUMAN_APPROVAL=false
- OHLCV for 14/14 symbols (plus 2 benchmark(s)) in 1 HTTP request(s); intraday bars for 14 symbol(s); 24 news article(s) in the last 48h; LLM disabled for this run (provider=none or --no-llm); the deterministic rule engine decides everything.; high-beta sleeve is 45% of this run's entries; orders NOT submitted: mode=analyse, require_human_approval=True. Submission needs mode=execute AND REQUIRE_HUMAN_APPROVAL=false.; alpha logged: 10 trade(s), mean excess +5.79%
- OHLCV for 14/14 symbols (plus 2 benchmark(s)) in 1 HTTP request(s); intraday bars for 14 symbol(s); 11 news article(s) in the last 48h; LLM disabled for this run (provider=none or --no-llm); the deterministic rule engine decides everything.; high-beta sleeve is 45% of this run's entries; orders NOT submitted: mode=analyse, require_human_approval=True. Submission needs mode=execute AND REQUIRE_HUMAN_APPROVAL=false.; alpha logged: 10 trade(s), mean excess +5.79%
- OHLCV for 14/14 symbols (plus 2 benchmark(s)) in 1 HTTP request(s); intraday bars for 14 symbol(s); 14 news article(s) in the last 48h; LLM disabled for this run (provider=none or --no-llm); the deterministic rule engine decides everything.; high-beta sleeve is 35% of this run's entries; orders NOT submitted: mode=analyse, require_human_approval=True. Submission needs mode=execute AND REQUIRE_HUMAN_APPROVAL=false.; alpha logged: 10 trade(s), mean excess +5.51%
- OHLCV for 14/14 symbols (plus 2 benchmark(s)) in 1 HTTP request(s); intraday bars for 14 symbol(s); 23 news article(s) in the last 48h; LLM disabled for this run (provider=none or --no-llm); the deterministic rule engine decides everything.; high-beta sleeve is 33% of this run's entries; orders NOT submitted: mode=analyse, require_human_approval=True. Submission needs mode=execute AND REQUIRE_HUMAN_APPROVAL=false.; alpha logged: 10 trade(s), mean excess +5.91%
- OHLCV for 14/14 symbols (plus 2 benchmark(s)) in 1 HTTP request(s); intraday bars for 14 symbol(s); 16 news article(s) in the last 48h; LLM disabled for this run (provider=none or --no-llm); the deterministic rule engine decides everything.; high-beta sleeve is 0% of this run's entries, below the 30% mandate — the signal engine did not produce enough high-beta BUYs today; the mandate is measured on the whole book over the trading period, not on a single run; orders NOT submitted: mode=analyse, r
- OHLCV for 14/14 symbols (plus 2 benchmark(s)) in 1 HTTP request(s); intraday bars for 14 symbol(s); 13 news article(s) in the last 48h; LLM disabled for this run (provider=none or --no-llm); the deterministic rule engine decides everything.; high-beta sleeve is 0% of this run's entries, below the 30% mandate — the signal engine did not produce enough high-beta BUYs today; the mandate is measured on the whole book over the trading period, not on a single run; orders NOT submitted: mode=analyse, r
- OHLCV for 14/14 symbols (plus 2 benchmark(s)) in 1 HTTP request(s); intraday bars for 14 symbol(s); 7 news article(s) in the last 48h; LLM disabled for this run (provider=none or --no-llm); the deterministic rule engine decides everything.; high-beta sleeve is 0% of this run's entries, below the 30% mandate — the signal engine did not produce enough high-beta BUYs today; the mandate is measured on the whole book over the trading period, not on a single run; orders NOT submitted: mode=analyse, re
