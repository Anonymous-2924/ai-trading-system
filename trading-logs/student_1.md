# student_1 — daily trading log

Appended once per run by the trading pipeline and committed back to the repository by GitHub Actions, so the 15-20 day history survives the runner.

## Summary

| Metric | Value |
| --- | --- |
| Runs recorded | 63 |
| Latest equity | $99,508.38 |
| Total P&L | $-491.62 |
| Total P&L % | -0.49% |
| Best day | +2.49% on 2026-11-24 |
| Worst day | -3.80% on 2026-11-06 |
| Peak equity | $102,097.71 on 2026-10-30 |
| Up days | 34 |
| Down days | 25 |
| Flat days | 4 |
| Last data source | ALPACA_LIVE |
| Last engine | deterministic_rule_engine |

## Daily history

**Signals B/S/H** counts the recommendation made for each symbol in the universe, not trades. A SELL signal on a symbol that is not held is no action — this book is long-only and never shorts — so the SELL count is usually larger than the number of sell orders actually sent. **Orders sent** is what reached Alpaca.

| Date | UTC time | Equity | Cash | Buying power | Day P&L | Day % | Total P&L | Total % | Held | Signals B/S/H | Orders sent | Data | Engine | Mode |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 2026-10-17 | 13:58 | $100,000.00 | $100,000.00 | $400,000.00 | $0.00 | +0.00% | $0.00 | +0.00% | 0 | 7/5/2 | 7 | ALPACA_LIVE | crewai_agents | execute |
| 2026-10-19 | 22:58 | $100,226.87 | $24,302.38 | $293,965.25 | $226.87 | +0.23% | $226.87 | +0.23% | 7 | 7/4/3 | 3 | ALPACA_LIVE | crewai_agents | execute |
| 2026-10-20 | 00:31 | $100,277.99 | $24,302.38 | $294,120.57 | $277.99 | +0.28% | $277.99 | +0.28% | 7 | 7/5/2 | 0 | ALPACA_LIVE | deterministic_rule_engine | analyse |
| 2026-10-20 | 22:29 | $100,882.59 | $16,528.06 | $282,754.13 | $646.16 | +0.64% | $882.59 | +0.88% | 8 | 3/2/9 | 3 | ALPACA_LIVE | crewai_agents | execute |
| 2026-10-21 | 00:02 | $100,740.31 | $16,528.06 | $282,252.72 | $503.88 | +0.50% | $740.31 | +0.74% | 8 | 5/4/5 | 0 | ALPACA_LIVE | deterministic_rule_engine | analyse |
| 2026-10-21 | 22:34 | $100,699.14 | $5,127.78 | $277,034.26 | $-225.27 | -0.22% | $699.14 | +0.70% | 9 | 1/3/10 | 3 | ALPACA_LIVE | crewai_agents | execute |
| 2026-10-22 | 00:06 | $100,833.15 | $5,127.78 | $277,538.26 | $-91.26 | -0.09% | $833.15 | +0.83% | 9 | 8/3/3 | 0 | ALPACA_LIVE | deterministic_rule_engine | analyse |
| 2026-10-22 | 22:32 | $101,129.41 | $12,607.02 | $289,545.00 | $208.87 | +0.21% | $1,129.41 | +1.13% | 8 | 6/4/4 | 0 | ALPACA_LIVE | crewai_agents | execute |
| 2026-10-23 | 00:04 | $101,197.31 | $12,607.02 | $289,719.90 | $276.77 | +0.27% | $1,197.31 | +1.20% | 8 | 8/4/2 | 0 | ALPACA_LIVE | deterministic_rule_engine | analyse |
| 2026-10-23 | 22:26 | $100,571.87 | $12,606.62 | $277,422.48 | $-584.34 | -0.58% | $571.87 | +0.57% | 8 | 1/4/9 | 1 | ALPACA_LIVE | crewai_agents | execute |
| 2026-10-23 | 23:55 | $100,597.60 | $12,606.62 | $277,498.17 | $-558.61 | -0.55% | $597.60 | +0.60% | 8 | 6/4/4 | 0 | ALPACA_LIVE | deterministic_rule_engine | analyse |
| 2026-10-27 | 00:41 | $100,938.83 | $1,922.05 | $275,695.52 | $361.24 | +0.36% | $938.83 | +0.94% | 9 | 8/4/2 | 0 | ALPACA_LIVE | deterministic_rule_engine | analyse |
| 2026-10-28 | 00:39 | $101,057.33 | $1,922.04 | $275,726.33 | $128.53 | +0.13% | $1,057.33 | +1.06% | 9 | 9/4/1 | 0 | ALPACA_LIVE | deterministic_rule_engine | analyse |
| 2026-10-29 | 01:09 | $101,712.77 | $1,922.04 | $277,695.40 | $491.62 | +0.49% | $1,712.77 | +1.71% | 9 | 10/4/0 | 0 | ALPACA_LIVE | deterministic_rule_engine | analyse |
| 2026-10-30 | 01:15 | $102,097.71 | $1,922.04 | $278,940.60 | $1,197.75 | +1.19% | $2,097.71 | +2.10% | 9 | 10/4/0 | 0 | ALPACA_LIVE | deterministic_rule_engine | analyse |
| 2026-10-31 | 00:57 | $101,115.87 | $1,922.04 | $276,049.41 | $-718.69 | -0.71% | $1,115.87 | +1.12% | 9 | 7/4/3 | 0 | ALPACA_LIVE | deterministic_rule_engine | analyse |
| 2026-11-03 | 03:00 | $99,686.24 | $1,922.04 | $271,945.89 | $-1,392.50 | -1.38% | $-313.76 | -0.31% | 9 | 7/5/2 | 0 | ALPACA_LIVE | deterministic_rule_engine | analyse |
| 2026-11-04 | 01:34 | $98,693.19 | $1,922.04 | $269,606.49 | $-1,647.49 | -1.64% | $-1,306.81 | -1.31% | 9 | 6/5/3 | 0 | ALPACA_LIVE | deterministic_rule_engine | analyse |
| 2026-11-05 | 01:39 | $101,541.25 | $1,922.04 | $277,709.99 | $1,837.93 | +1.84% | $1,541.25 | +1.54% | 9 | 8/5/1 | 0 | ALPACA_LIVE | deterministic_rule_engine | analyse |
| 2026-11-06 | 01:42 | $97,756.00 | $1,922.04 | $267,889.28 | $-3,862.41 | -3.80% | $-2,244.00 | -2.24% | 9 | 5/6/3 | 0 | ALPACA_LIVE | deterministic_rule_engine | analyse |
| 2026-11-07 | 01:02 | $98,520.82 | $1,922.04 | $269,740.12 | $524.82 | +0.54% | $-1,479.18 | -1.48% | 9 | 3/6/5 | 0 | ALPACA_LIVE | deterministic_rule_engine | analyse |
| 2026-11-10 | 03:43 | $100,459.98 | $1,922.04 | $274,774.56 | $2,013.89 | +2.05% | $459.98 | +0.46% | 9 | 5/6/3 | 0 | ALPACA_LIVE | deterministic_rule_engine | analyse |
| 2026-11-11 | 01:23 | $100,498.07 | $1,922.04 | $274,743.38 | $-18.27 | -0.02% | $498.07 | +0.50% | 9 | 7/6/1 | 0 | ALPACA_LIVE | deterministic_rule_engine | analyse |
| 2026-11-12 | 02:24 | $100,920.47 | $1,922.04 | $275,777.02 | $494.72 | +0.49% | $920.47 | +0.92% | 9 | 6/6/2 | 0 | ALPACA_LIVE | deterministic_rule_engine | analyse |
| 2026-11-13 | 02:02 | $101,405.31 | $1,922.04 | $276,829.61 | $533.16 | +0.53% | $1,405.31 | +1.41% | 9 | 7/5/2 | 0 | ALPACA_LIVE | deterministic_rule_engine | analyse |
| 2026-11-14 | 01:35 | $101,253.89 | $1,922.04 | $276,743.18 | $-3.13 | -0.00% | $1,253.89 | +1.25% | 9 | 7/5/2 | 0 | ALPACA_LIVE | deterministic_rule_engine | analyse |
| 2026-11-17 | 04:05 | $100,552.92 | $1,922.04 | $274,958.84 | $-922.01 | -0.91% | $552.92 | +0.55% | 9 | 5/6/3 | 0 | ALPACA_LIVE | deterministic_rule_engine | analyse |
| 2026-11-18 | 03:03 | $99,109.67 | $1,922.04 | $270,859.13 | $-1,671.75 | -1.66% | $-890.33 | -0.89% | 9 | 4/6/4 | 0 | ALPACA_LIVE | deterministic_rule_engine | analyse |
| 2026-11-19 | 02:44 | $97,767.75 | $2,034.64 | $267,166.79 | $-1,542.72 | -1.55% | $-2,232.25 | -2.23% | 9 | 4/9/1 | 0 | ALPACA_LIVE | deterministic_rule_engine | analyse |
| 2026-11-20 | 02:29 | $95,333.55 | $2,034.64 | $260,717.42 | $-2,321.77 | -2.38% | $-4,666.45 | -4.67% | 9 | 2/9/3 | 0 | ALPACA_LIVE | deterministic_rule_engine | analyse |
| 2026-11-21 | 02:41 | $94,718.63 | $2,034.64 | $259,423.67 | $-788.47 | -0.83% | $-5,281.37 | -5.28% | 9 | 1/10/3 | 0 | ALPACA_LIVE | deterministic_rule_engine | analyse |
| 2026-11-24 | 05:26 | $96,673.15 | $2,034.64 | $264,043.07 | $2,351.72 | +2.49% | $-3,326.85 | -3.33% | 9 | 2/9/3 | 0 | ALPACA_LIVE | deterministic_rule_engine | analyse |
| 2026-11-25 | 04:29 | $97,511.25 | $2,034.64 | $266,521.49 | $1,026.02 | +1.06% | $-2,488.75 | -2.49% | 9 | 4/9/1 | 0 | ALPACA_LIVE | deterministic_rule_engine | analyse |
| 2026-11-26 | 03:42 | $97,915.83 | $2,034.64 | $267,695.10 | $180.61 | +0.18% | $-2,084.17 | -2.08% | 9 | 3/9/2 | 0 | ALPACA_LIVE | deterministic_rule_engine | analyse |
| 2026-11-27 | 03:43 | $98,756.89 | $2,034.64 | $269,870.51 | $841.06 | +0.86% | $-1,243.11 | -1.24% | 9 | 3/9/2 | 0 | ALPACA_LIVE | deterministic_rule_engine | analyse |
| 2026-11-28 | 03:27 | $99,416.50 | $2,034.64 | $271,431.44 | $1,500.67 | +1.53% | $-583.50 | -0.58% | 9 | 4/8/2 | 0 | ALPACA_LIVE | deterministic_rule_engine | analyse |
| 2026-12-01 | 10:05 | $99,532.27 | $2,034.64 | $271,445.01 | $169.52 | +0.17% | $-467.73 | -0.47% | 9 | 4/8/2 | 0 | ALPACA_LIVE | deterministic_rule_engine | analyse |
| 2026-12-02 | 16:56 | $100,125.24 | $2,034.64 | $272,879.59 | $797.61 | +0.80% | $125.24 | +0.13% | 9 | 5/7/2 | 0 | ALPACA_LIVE | deterministic_rule_engine | analyse |
| 2026-12-03 | 16:22 | $99,773.77 | $2,034.64 | $271,817.52 | $-506.43 | -0.51% | $-226.23 | -0.23% | 9 | 4/8/2 | 4 | ALPACA_LIVE | deterministic_rule_engine | execute |
| 2026-12-03 | 20:30 | $99,772.34 | $39,885.47 | $317,250.71 | $-507.86 | -0.51% | $-227.66 | -0.23% | 5 | 4/8/2 | 0 | ALPACA_LIVE | deterministic_rule_engine | execute |
| 2026-12-03 | 21:06 | $99,798.96 | $39,885.47 | $317,348.81 | $-481.24 | -0.48% | $-201.04 | -0.20% | 5 | 4/8/2 | 0 | ALPACA_LIVE | deterministic_rule_engine | analyse |
| 2026-12-04 | 10:45 | $99,765.34 | $39,884.68 | $317,436.57 | $-35.11 | -0.04% | $-234.66 | -0.23% | 5 | 4/8/2 | 0 | ALPACA_LIVE | deterministic_rule_engine | analyse |
| 2026-12-05 | 02:59 | $99,069.72 | $39,884.68 | $315,755.81 | $-730.73 | -0.73% | $-930.28 | -0.93% | 5 | 4/8/2 | 0 | ALPACA_LIVE | deterministic_rule_engine | analyse |
| 2026-12-08 | 07:13 | $98,279.99 | $39,884.68 | $314,390.18 | $-1,005.87 | -1.01% | $-1,720.01 | -1.72% | 5 | 3/7/4 | 0 | ALPACA_LIVE | deterministic_rule_engine | analyse |
| 2026-12-09 | 05:59 | $98,465.13 | $39,884.68 | $315,148.72 | $165.27 | +0.17% | $-1,534.87 | -1.53% | 5 | 4/7/3 | 0 | ALPACA_LIVE | deterministic_rule_engine | analyse |
| 2026-12-10 | 09:53 | $98,154.73 | $39,884.68 | $314,469.49 | $-267.84 | -0.27% | $-1,845.27 | -1.85% | 5 | 4/9/1 | 0 | ALPACA_LIVE | deterministic_rule_engine | analyse |
| 2026-12-11 | 11:01 | $97,207.43 | $39,884.68 | $311,911.04 | $4.40 | +0.00% | $-2,792.57 | -2.79% | 5 | 3/9/2 | 0 | ALPACA_LIVE | deterministic_rule_engine | analyse |
| 2026-12-12 | 11:20 | $97,012.89 | $39,884.68 | $311,312.89 | $-0.00 | -0.00% | $-2,987.11 | -2.99% | 5 | 3/11/0 | 0 | ALPACA_LIVE | deterministic_rule_engine | analyse |
| 2026-12-15 | 15:34 | $97,056.83 | $39,884.68 | $310,960.07 | $59.63 | +0.06% | $-2,943.17 | -2.94% | 5 | 2/10/2 | 0 | ALPACA_LIVE | deterministic_rule_engine | analyse |
| 2026-12-16 | 09:35 | $96,990.12 | $39,884.68 | $310,694.30 | $375.28 | +0.39% | $-3,009.88 | -3.01% | 5 | 1/11/2 | 0 | ALPACA_LIVE | deterministic_rule_engine | analyse |
| 2026-12-17 | 01:53 | $96,972.43 | $39,884.68 | $310,796.64 | $357.59 | +0.37% | $-3,027.57 | -3.03% | 5 | 2/11/1 | 0 | ALPACA_LIVE | deterministic_rule_engine | analyse |
| 2026-12-18 | 00:54 | $97,806.88 | $39,884.68 | $312,947.22 | $959.23 | +0.99% | $-2,193.12 | -2.19% | 5 | 3/10/1 | 0 | ALPACA_LIVE | deterministic_rule_engine | analyse |
| 2026-12-19 | 00:49 | $99,471.37 | $39,884.68 | $317,163.50 | $1,659.38 | +1.70% | $-528.63 | -0.53% | 5 | 3/8/3 | 0 | ALPACA_LIVE | deterministic_rule_engine | analyse |
| 2026-12-22 | 02:48 | $99,551.45 | $39,884.68 | $317,409.85 | $197.62 | +0.20% | $-448.55 | -0.45% | 5 | 3/6/5 | 0 | ALPACA_LIVE | deterministic_rule_engine | analyse |
| 2026-12-23 | 01:34 | $99,713.69 | $39,884.68 | $317,887.10 | $150.90 | +0.15% | $-286.31 | -0.29% | 5 | 3/6/5 | 0 | ALPACA_LIVE | deterministic_rule_engine | analyse |
| 2026-12-24 | 01:40 | $100,071.24 | $39,884.68 | $318,830.57 | $306.05 | +0.31% | $71.24 | +0.07% | 5 | 5/6/3 | 0 | ALPACA_LIVE | deterministic_rule_engine | analyse |
| 2026-12-25 | 01:32 | $100,467.09 | $39,884.68 | $319,977.38 | $363.27 | +0.36% | $467.09 | +0.47% | 5 | 5/6/3 | 0 | ALPACA_LIVE | deterministic_rule_engine | analyse |
| 2026-12-26 | 01:29 | $100,524.16 | $39,884.68 | $320,104.83 | $0.00 | +0.00% | $524.16 | +0.52% | 5 | 5/6/3 | 0 | ALPACA_LIVE | deterministic_rule_engine | analyse |
| 2026-12-29 | 03:54 | $100,094.71 | $39,884.68 | $319,067.64 | $-429.45 | -0.43% | $94.71 | +0.09% | 5 | 4/5/5 | 0 | ALPACA_LIVE | deterministic_rule_engine | analyse |
| 2026-12-30 | 02:03 | $100,079.02 | $39,884.68 | $319,050.43 | $15.11 | +0.02% | $79.02 | +0.08% | 5 | 4/6/4 | 0 | ALPACA_LIVE | deterministic_rule_engine | analyse |
| 2026-12-31 | 01:50 | $99,982.81 | $39,884.68 | $318,754.09 | $-83.11 | -0.08% | $-17.19 | -0.02% | 5 | 2/6/6 | 0 | ALPACA_LIVE | deterministic_rule_engine | analyse |
| 2027-01-01 | 01:59 | $99,431.23 | $39,884.68 | $317,136.53 | $-553.03 | -0.55% | $-568.77 | -0.57% | 5 | 3/8/3 | 0 | ALPACA_LIVE | deterministic_rule_engine | analyse |
| 2027-01-02 | 02:08 | $99,508.38 | $39,884.68 | $317,343.39 | $0.00 | +0.00% | $-491.62 | -0.49% | 5 | 3/8/3 | 0 | ALPACA_LIVE | deterministic_rule_engine | analyse |

## Notes

- OHLCV for 14/14 symbols (plus 2 benchmark(s)) in 1 HTTP request(s); intraday bars for 14 symbol(s); 48 news article(s) in the last 48h; LLM disabled for this run (provider=none or --no-llm); the deterministic rule engine decides everything.; exits processed first; $10,794 of freed capital is available to this run's entries; orders NOT submitted: mode=analyse, require_human_approval=True. Submission needs mode=execute AND REQUIRE_HUMAN_APPROVAL=false.; alpha logged: 12 trade(s), mean excess +2.11
- OHLCV for 14/14 symbols (plus 2 benchmark(s)) in 1 HTTP request(s); intraday bars for 14 symbol(s); 50 news article(s) in the last 48h; LLM disabled for this run (provider=none or --no-llm); the deterministic rule engine decides everything.; exits processed first; $21,464 of freed capital is available to this run's entries; orders NOT submitted: mode=analyse, require_human_approval=True. Submission needs mode=execute AND REQUIRE_HUMAN_APPROVAL=false.; alpha logged: 12 trade(s), mean excess +2.13
- OHLCV for 14/14 symbols (plus 2 benchmark(s)) in 1 HTTP request(s); intraday bars for 14 symbol(s); 50 news article(s) in the last 48h; LLM disabled for this run (provider=none or --no-llm); the deterministic rule engine decides everything.; exits processed first; $21,348 of freed capital is available to this run's entries; orders NOT submitted: mode=analyse, require_human_approval=True. Submission needs mode=execute AND REQUIRE_HUMAN_APPROVAL=false.; alpha logged: 12 trade(s), mean excess +1.92
- OHLCV for 14/14 symbols (plus 2 benchmark(s)) in 1 HTTP request(s); intraday bars for 14 symbol(s); 50 news article(s) in the last 48h; LLM disabled for this run (provider=none or --no-llm); the deterministic rule engine decides everything.; exits processed first; $21,781 of freed capital is available to this run's entries; orders NOT submitted: mode=analyse, require_human_approval=True. Submission needs mode=execute AND REQUIRE_HUMAN_APPROVAL=false.; alpha logged: 12 trade(s), mean excess +1.57
- OHLCV for 14/14 symbols (plus 2 benchmark(s)) in 1 HTTP request(s); intraday bars for 14 symbol(s); 50 news article(s) in the last 48h; LLM disabled for this run (provider=none or --no-llm); the deterministic rule engine decides everything.; exits processed first; $11,073 of freed capital is available to this run's entries; orders NOT submitted: mode=analyse, require_human_approval=True. Submission needs mode=execute AND REQUIRE_HUMAN_APPROVAL=false.; alpha logged: 12 trade(s), mean excess +2.24
- OHLCV for 14/14 symbols (plus 2 benchmark(s)) in 1 HTTP request(s); intraday bars for 14 symbol(s); 30 news article(s) in the last 48h; LLM disabled for this run (provider=none or --no-llm); the deterministic rule engine decides everything.; orders NOT submitted: mode=analyse, require_human_approval=True. Submission needs mode=execute AND REQUIRE_HUMAN_APPROVAL=false.; alpha logged: 12 trade(s), mean excess +2.21%
- OHLCV for 14/14 symbols (plus 2 benchmark(s)) in 1 HTTP request(s); intraday bars for 14 symbol(s); 50 news article(s) in the last 48h; LLM disabled for this run (provider=none or --no-llm); the deterministic rule engine decides everything.; orders NOT submitted: mode=analyse, require_human_approval=True. Submission needs mode=execute AND REQUIRE_HUMAN_APPROVAL=false.; alpha logged: 12 trade(s), mean excess +2.49%
- OHLCV for 14/14 symbols (plus 2 benchmark(s)) in 1 HTTP request(s); intraday bars for 14 symbol(s); 43 news article(s) in the last 48h; LLM disabled for this run (provider=none or --no-llm); the deterministic rule engine decides everything.; high-beta sleeve is 100% of this run's entries; orders NOT submitted: mode=analyse, require_human_approval=True. Submission needs mode=execute AND REQUIRE_HUMAN_APPROVAL=false.; alpha logged: 12 trade(s), mean excess +2.42%
- OHLCV for 14/14 symbols (plus 2 benchmark(s)) in 1 HTTP request(s); intraday bars for 14 symbol(s); 26 news article(s) in the last 48h; LLM disabled for this run (provider=none or --no-llm); the deterministic rule engine decides everything.; high-beta sleeve is 100% of this run's entries; orders NOT submitted: mode=analyse, require_human_approval=True. Submission needs mode=execute AND REQUIRE_HUMAN_APPROVAL=false.; alpha logged: 12 trade(s), mean excess +2.41%
- OHLCV for 14/14 symbols (plus 2 benchmark(s)) in 1 HTTP request(s); intraday bars for 14 symbol(s); 12 news article(s) in the last 48h; LLM disabled for this run (provider=none or --no-llm); the deterministic rule engine decides everything.; high-beta sleeve is 100% of this run's entries; orders NOT submitted: mode=analyse, require_human_approval=True. Submission needs mode=execute AND REQUIRE_HUMAN_APPROVAL=false.; alpha logged: 12 trade(s), mean excess +2.41%
- OHLCV for 14/14 symbols (plus 2 benchmark(s)) in 1 HTTP request(s); intraday bars for 14 symbol(s); 12 news article(s) in the last 48h; LLM disabled for this run (provider=none or --no-llm); the deterministic rule engine decides everything.; orders NOT submitted: mode=analyse, require_human_approval=True. Submission needs mode=execute AND REQUIRE_HUMAN_APPROVAL=false.; alpha logged: 12 trade(s), mean excess +2.15%
- OHLCV for 14/14 symbols (plus 2 benchmark(s)) in 1 HTTP request(s); intraday bars for 14 symbol(s); 25 news article(s) in the last 48h; LLM disabled for this run (provider=none or --no-llm); the deterministic rule engine decides everything.; orders NOT submitted: mode=analyse, require_human_approval=True. Submission needs mode=execute AND REQUIRE_HUMAN_APPROVAL=false.; alpha logged: 12 trade(s), mean excess +2.31%
- OHLCV for 14/14 symbols (plus 2 benchmark(s)) in 1 HTTP request(s); intraday bars for 14 symbol(s); 29 news article(s) in the last 48h; LLM disabled for this run (provider=none or --no-llm); the deterministic rule engine decides everything.; orders NOT submitted: mode=analyse, require_human_approval=True. Submission needs mode=execute AND REQUIRE_HUMAN_APPROVAL=false.; alpha logged: 12 trade(s), mean excess +2.67%
- OHLCV for 14/14 symbols (plus 2 benchmark(s)) in 1 HTTP request(s); intraday bars for 14 symbol(s); 35 news article(s) in the last 48h; LLM disabled for this run (provider=none or --no-llm); the deterministic rule engine decides everything.; exits processed first; $11,039 of freed capital is available to this run's entries; high-beta sleeve is 0% of this run's entries, below the 30% mandate — the signal engine did not produce enough high-beta BUYs today; the mandate is measured on the whole book
- OHLCV for 14/14 symbols (plus 2 benchmark(s)) in 1 HTTP request(s); intraday bars for 14 symbol(s); 31 news article(s) in the last 48h; LLM disabled for this run (provider=none or --no-llm); the deterministic rule engine decides everything.; exits processed first; $11,039 of freed capital is available to this run's entries; high-beta sleeve is 0% of this run's entries, below the 30% mandate — the signal engine did not produce enough high-beta BUYs today; the mandate is measured on the whole book
