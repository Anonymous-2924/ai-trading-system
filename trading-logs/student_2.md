# student_2 — daily trading log

Appended once per run by the trading pipeline and committed back to the repository by GitHub Actions, so the 15-20 day history survives the runner.

## Summary

| Metric | Value |
| --- | --- |
| Runs recorded | 63 |
| Latest equity | $102,396.29 |
| Total P&L | $2,396.29 |
| Total P&L % | +2.40% |
| Best day | +3.47% on 2026-11-05 |
| Worst day | -2.77% on 2026-10-23 |
| Peak equity | $104,698.47 on 2026-11-10 |
| Up days | 32 |
| Down days | 27 |
| Flat days | 4 |
| Last data source | ALPACA_LIVE |
| Last engine | deterministic_rule_engine |

## Daily history

**Signals B/S/H** counts the recommendation made for each symbol in the universe, not trades. A SELL signal on a symbol that is not held is no action — this book is long-only and never shorts — so the SELL count is usually larger than the number of sell orders actually sent. **Orders sent** is what reached Alpaca.

| Date | UTC time | Equity | Cash | Buying power | Day P&L | Day % | Total P&L | Total % | Held | Signals B/S/H | Orders sent | Data | Engine | Mode |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 2026-10-17 | 14:01 | $100,000.00 | $100,000.00 | $400,000.00 | $0.00 | +0.00% | $0.00 | +0.00% | 0 | 4/4/6 | 4 | ALPACA_LIVE | crewai_agents | execute |
| 2026-10-19 | 23:00 | $100,193.31 | $38,760.01 | $292,172.14 | $193.31 | +0.19% | $193.31 | +0.19% | 4 | 6/5/3 | 2 | ALPACA_LIVE | crewai_agents | execute |
| 2026-10-20 | 00:32 | $100,163.63 | $38,760.01 | $292,129.24 | $163.63 | +0.16% | $163.63 | +0.16% | 4 | 6/5/3 | 0 | ALPACA_LIVE | deterministic_rule_engine | analyse |
| 2026-10-20 | 22:33 | $101,253.87 | $22,877.11 | $282,751.91 | $1,110.13 | +1.11% | $1,253.87 | +1.25% | 6 | 1/0/13 | 1 | ALPACA_LIVE | crewai_agents | execute |
| 2026-10-21 | 00:03 | $101,073.89 | $22,877.11 | $282,266.31 | $930.15 | +0.93% | $1,073.89 | +1.07% | 6 | 7/4/3 | 0 | ALPACA_LIVE | deterministic_rule_engine | analyse |
| 2026-10-21 | 22:37 | $101,622.42 | $14,939.87 | $268,977.98 | $296.30 | +0.29% | $1,622.42 | +1.62% | 7 | 3/2/9 | 2 | ALPACA_LIVE | crewai_agents | execute |
| 2026-10-22 | 00:08 | $101,720.09 | $14,939.87 | $269,199.00 | $393.97 | +0.39% | $1,720.09 | +1.72% | 7 | 8/4/2 | 0 | ALPACA_LIVE | deterministic_rule_engine | analyse |
| 2026-10-22 | 22:35 | $99,160.29 | $2,084.36 | $263,088.04 | $-2,516.33 | -2.47% | $-839.71 | -0.84% | 9 | 2/4/8 | 1 | ALPACA_LIVE | crewai_agents | execute |
| 2026-10-23 | 00:06 | $98,863.14 | $2,084.36 | $262,663.22 | $-2,813.48 | -2.77% | $-1,136.86 | -1.14% | 9 | 7/5/2 | 0 | ALPACA_LIVE | deterministic_rule_engine | analyse |
| 2026-10-23 | 22:29 | $98,756.84 | $1,984.96 | $261,763.31 | $-655.17 | -0.66% | $-1,243.16 | -1.24% | 10 | 6/4/4 | 3 | ALPACA_LIVE | crewai_agents | execute |
| 2026-10-23 | 23:57 | $98,801.11 | $1,984.96 | $261,883.71 | $-610.90 | -0.61% | $-1,198.89 | -1.20% | 10 | 6/5/3 | 0 | ALPACA_LIVE | deterministic_rule_engine | analyse |
| 2026-10-27 | 00:42 | $98,014.45 | $17,586.08 | $279,059.70 | $-611.66 | -0.62% | $-1,985.55 | -1.99% | 7 | 6/5/3 | 0 | ALPACA_LIVE | deterministic_rule_engine | analyse |
| 2026-10-28 | 00:41 | $98,117.25 | $17,585.74 | $278,594.03 | $-146.55 | -0.15% | $-1,882.75 | -1.88% | 7 | 6/5/3 | 0 | ALPACA_LIVE | deterministic_rule_engine | analyse |
| 2026-10-29 | 01:10 | $99,245.23 | $17,585.74 | $280,938.09 | $1,013.95 | +1.03% | $-754.77 | -0.75% | 7 | 6/4/4 | 0 | ALPACA_LIVE | deterministic_rule_engine | analyse |
| 2026-10-30 | 01:16 | $100,900.42 | $17,585.74 | $285,277.74 | $2,288.01 | +2.32% | $900.42 | +0.90% | 7 | 7/5/2 | 0 | ALPACA_LIVE | deterministic_rule_engine | analyse |
| 2026-10-31 | 00:58 | $101,158.44 | $17,585.74 | $285,790.77 | $765.11 | +0.76% | $1,158.44 | +1.16% | 7 | 7/6/1 | 0 | ALPACA_LIVE | deterministic_rule_engine | analyse |
| 2026-11-03 | 03:02 | $101,540.06 | $17,585.74 | $286,974.91 | $402.55 | +0.40% | $1,540.06 | +1.54% | 7 | 8/5/1 | 0 | ALPACA_LIVE | deterministic_rule_engine | analyse |
| 2026-11-04 | 01:35 | $100,824.41 | $17,585.74 | $284,578.18 | $-811.11 | -0.80% | $824.41 | +0.82% | 7 | 7/4/3 | 0 | ALPACA_LIVE | deterministic_rule_engine | analyse |
| 2026-11-05 | 01:40 | $104,635.22 | $17,585.74 | $292,240.14 | $3,513.48 | +3.47% | $4,635.22 | +4.64% | 7 | 9/3/2 | 0 | ALPACA_LIVE | deterministic_rule_engine | analyse |
| 2026-11-06 | 01:43 | $102,007.43 | $17,585.74 | $286,618.13 | $-2,184.61 | -2.10% | $2,007.43 | +2.01% | 7 | 8/4/2 | 0 | ALPACA_LIVE | deterministic_rule_engine | analyse |
| 2026-11-07 | 01:04 | $103,238.89 | $17,585.74 | $288,649.04 | $831.81 | +0.81% | $3,238.89 | +3.24% | 7 | 6/5/3 | 0 | ALPACA_LIVE | deterministic_rule_engine | analyse |
| 2026-11-10 | 03:44 | $104,698.47 | $17,585.74 | $291,745.38 | $1,697.16 | +1.65% | $4,698.47 | +4.70% | 7 | 8/5/1 | 0 | ALPACA_LIVE | deterministic_rule_engine | analyse |
| 2026-11-11 | 01:24 | $103,989.26 | $17,585.74 | $291,001.12 | $-741.40 | -0.71% | $3,989.26 | +3.99% | 7 | 8/5/1 | 0 | ALPACA_LIVE | deterministic_rule_engine | analyse |
| 2026-11-12 | 02:25 | $103,866.53 | $17,585.74 | $291,239.70 | $350.48 | +0.34% | $3,866.53 | +3.87% | 7 | 7/5/2 | 0 | ALPACA_LIVE | deterministic_rule_engine | analyse |
| 2026-11-13 | 02:03 | $102,834.91 | $17,585.74 | $289,632.89 | $-1,055.03 | -1.02% | $2,834.91 | +2.83% | 7 | 7/4/3 | 0 | ALPACA_LIVE | deterministic_rule_engine | analyse |
| 2026-11-14 | 01:36 | $102,626.95 | $17,585.74 | $290,195.80 | $-123.53 | -0.12% | $2,626.95 | +2.63% | 7 | 7/4/3 | 0 | ALPACA_LIVE | deterministic_rule_engine | analyse |
| 2026-11-17 | 04:06 | $101,835.45 | $17,608.31 | $288,379.46 | $-1,159.16 | -1.13% | $1,835.45 | +1.84% | 7 | 4/5/5 | 0 | ALPACA_LIVE | deterministic_rule_engine | analyse |
| 2026-11-18 | 03:04 | $100,717.07 | $17,608.31 | $285,890.53 | $-1,368.66 | -1.34% | $717.07 | +0.72% | 7 | 4/5/5 | 0 | ALPACA_LIVE | deterministic_rule_engine | analyse |
| 2026-11-19 | 02:45 | $99,169.30 | $17,608.31 | $282,217.74 | $-1,837.14 | -1.82% | $-830.70 | -0.83% | 7 | 5/8/1 | 0 | ALPACA_LIVE | deterministic_rule_engine | analyse |
| 2026-11-20 | 02:31 | $98,636.51 | $17,608.31 | $280,639.66 | $-409.20 | -0.41% | $-1,363.49 | -1.36% | 7 | 3/7/4 | 0 | ALPACA_LIVE | deterministic_rule_engine | analyse |
| 2026-11-21 | 02:42 | $98,982.02 | $17,608.31 | $281,583.62 | $486.39 | +0.49% | $-1,017.98 | -1.02% | 7 | 3/8/3 | 0 | ALPACA_LIVE | deterministic_rule_engine | analyse |
| 2026-11-24 | 05:27 | $99,605.19 | $17,608.31 | $282,178.30 | $1,022.02 | +1.04% | $-394.81 | -0.39% | 7 | 4/8/2 | 0 | ALPACA_LIVE | deterministic_rule_engine | analyse |
| 2026-11-25 | 04:30 | $101,700.60 | $17,608.31 | $287,052.73 | $1,832.24 | +1.83% | $1,700.60 | +1.70% | 7 | 5/7/2 | 0 | ALPACA_LIVE | deterministic_rule_engine | analyse |
| 2026-11-26 | 03:43 | $101,626.66 | $17,608.31 | $287,184.14 | $-256.49 | -0.25% | $1,626.66 | +1.63% | 7 | 4/8/2 | 0 | ALPACA_LIVE | deterministic_rule_engine | analyse |
| 2026-11-27 | 03:44 | $102,163.62 | $17,608.31 | $288,064.37 | $536.96 | +0.53% | $2,163.62 | +2.16% | 7 | 4/8/2 | 0 | ALPACA_LIVE | deterministic_rule_engine | analyse |
| 2026-11-28 | 03:28 | $102,565.84 | $17,608.31 | $289,160.41 | $939.18 | +0.92% | $2,565.84 | +2.57% | 7 | 5/6/3 | 0 | ALPACA_LIVE | deterministic_rule_engine | analyse |
| 2026-12-01 | 10:06 | $102,901.24 | $17,608.31 | $288,746.60 | $-41.75 | -0.04% | $2,901.24 | +2.90% | 7 | 4/5/5 | 0 | ALPACA_LIVE | deterministic_rule_engine | analyse |
| 2026-12-02 | 16:57 | $104,429.25 | $17,608.31 | $292,169.70 | $2,030.46 | +1.98% | $4,429.25 | +4.43% | 7 | 5/4/5 | 0 | ALPACA_LIVE | deterministic_rule_engine | analyse |
| 2026-12-03 | 16:23 | $102,662.79 | $17,608.31 | $288,848.83 | $-1,331.53 | -1.28% | $2,662.79 | +2.66% | 7 | 4/4/6 | 0 | ALPACA_LIVE | deterministic_rule_engine | execute |
| 2026-12-03 | 20:31 | $103,299.01 | $17,608.31 | $289,940.78 | $-695.31 | -0.67% | $3,299.01 | +3.30% | 7 | 4/4/6 | 0 | ALPACA_LIVE | deterministic_rule_engine | execute |
| 2026-12-03 | 21:07 | $103,392.33 | $17,608.31 | $290,042.08 | $-601.99 | -0.58% | $3,392.33 | +3.39% | 7 | 4/4/6 | 0 | ALPACA_LIVE | deterministic_rule_engine | analyse |
| 2026-12-04 | 10:46 | $103,613.82 | $17,608.31 | $290,942.04 | $205.21 | +0.20% | $3,613.82 | +3.61% | 7 | 4/4/6 | 0 | ALPACA_LIVE | deterministic_rule_engine | analyse |
| 2026-12-05 | 03:01 | $104,259.15 | $17,608.31 | $291,908.73 | $850.54 | +0.82% | $4,259.15 | +4.26% | 7 | 4/4/6 | 0 | ALPACA_LIVE | deterministic_rule_engine | analyse |
| 2026-12-08 | 07:14 | $104,234.69 | $17,608.31 | $291,195.18 | $-20.29 | -0.02% | $4,234.69 | +4.23% | 7 | 5/6/3 | 0 | ALPACA_LIVE | deterministic_rule_engine | analyse |
| 2026-12-09 | 06:00 | $103,794.70 | $17,608.31 | $290,675.29 | $-510.92 | -0.49% | $3,794.70 | +3.79% | 7 | 5/6/3 | 0 | ALPACA_LIVE | deterministic_rule_engine | analyse |
| 2026-12-10 | 09:54 | $103,159.35 | $17,608.31 | $289,367.95 | $-355.65 | -0.34% | $3,159.35 | +3.16% | 7 | 4/6/4 | 0 | ALPACA_LIVE | deterministic_rule_engine | analyse |
| 2026-12-11 | 11:02 | $101,364.75 | $17,608.31 | $284,954.61 | $-338.80 | -0.33% | $1,364.75 | +1.36% | 7 | 4/7/3 | 0 | ALPACA_LIVE | deterministic_rule_engine | analyse |
| 2026-12-12 | 11:21 | $100,258.87 | $17,608.31 | $282,158.89 | $-0.00 | -0.00% | $258.87 | +0.26% | 7 | 2/6/6 | 0 | ALPACA_LIVE | deterministic_rule_engine | analyse |
| 2026-12-15 | 15:35 | $97,937.54 | $17,608.31 | $276,819.43 | $-1,095.17 | -1.11% | $-2,062.46 | -2.06% | 7 | 0/8/6 | 0 | ALPACA_LIVE | deterministic_rule_engine | analyse |
| 2026-12-16 | 09:36 | $97,369.12 | $17,608.31 | $275,112.24 | $255.63 | +0.26% | $-2,630.88 | -2.63% | 7 | 0/10/4 | 0 | ALPACA_LIVE | deterministic_rule_engine | analyse |
| 2026-12-17 | 01:54 | $97,134.55 | $17,608.31 | $274,587.81 | $21.06 | +0.02% | $-2,865.45 | -2.87% | 7 | 0/10/4 | 0 | ALPACA_LIVE | deterministic_rule_engine | analyse |
| 2026-12-18 | 00:55 | $100,328.49 | $18,068.84 | $282,036.90 | $2,677.97 | +2.74% | $328.49 | +0.33% | 7 | 1/9/4 | 0 | ALPACA_LIVE | deterministic_rule_engine | analyse |
| 2026-12-19 | 00:49 | $100,466.08 | $18,068.84 | $282,879.58 | $677.70 | +0.68% | $466.08 | +0.47% | 7 | 3/8/3 | 0 | ALPACA_LIVE | deterministic_rule_engine | analyse |
| 2026-12-22 | 02:49 | $100,715.14 | $18,068.84 | $283,272.83 | $236.92 | +0.24% | $715.14 | +0.72% | 7 | 5/7/2 | 0 | ALPACA_LIVE | deterministic_rule_engine | analyse |
| 2026-12-23 | 01:35 | $101,600.92 | $18,068.84 | $285,305.66 | $854.11 | +0.85% | $1,600.92 | +1.60% | 7 | 4/4/6 | 0 | ALPACA_LIVE | deterministic_rule_engine | analyse |
| 2026-12-24 | 01:41 | $102,040.93 | $18,068.84 | $286,435.48 | $357.23 | +0.35% | $2,040.93 | +2.04% | 7 | 5/5/4 | 0 | ALPACA_LIVE | deterministic_rule_engine | analyse |
| 2026-12-25 | 01:33 | $102,279.12 | $18,068.84 | $287,217.48 | $174.74 | +0.17% | $2,279.12 | +2.28% | 7 | 5/4/5 | 0 | ALPACA_LIVE | deterministic_rule_engine | analyse |
| 2026-12-26 | 01:30 | $102,396.24 | $18,068.84 | $287,376.73 | $0.00 | +0.00% | $2,396.24 | +2.40% | 7 | 5/4/5 | 0 | ALPACA_LIVE | deterministic_rule_engine | analyse |
| 2026-12-29 | 03:55 | $101,526.94 | $18,068.84 | $286,386.47 | $-869.30 | -0.85% | $1,526.94 | +1.53% | 7 | 3/3/8 | 0 | ALPACA_LIVE | deterministic_rule_engine | analyse |
| 2026-12-30 | 02:04 | $102,910.29 | $18,068.84 | $288,806.03 | $1,298.06 | +1.28% | $2,910.29 | +2.91% | 7 | 5/3/6 | 0 | ALPACA_LIVE | deterministic_rule_engine | analyse |
| 2026-12-31 | 01:51 | $102,967.54 | $18,068.84 | $288,177.19 | $73.07 | +0.07% | $2,967.54 | +2.97% | 7 | 5/5/4 | 0 | ALPACA_LIVE | deterministic_rule_engine | analyse |
| 2027-01-01 | 02:01 | $102,383.94 | $18,068.84 | $287,019.95 | $-588.60 | -0.57% | $2,383.94 | +2.38% | 7 | 3/4/7 | 0 | ALPACA_LIVE | deterministic_rule_engine | analyse |
| 2027-01-02 | 02:08 | $102,396.29 | $18,068.84 | $287,029.22 | $-0.00 | -0.00% | $2,396.29 | +2.40% | 7 | 3/4/7 | 0 | ALPACA_LIVE | deterministic_rule_engine | analyse |

## Notes

- OHLCV for 14/14 symbols (plus 2 benchmark(s)) in 1 HTTP request(s); intraday bars for 14 symbol(s); 30 news article(s) in the last 48h; LLM disabled for this run (provider=none or --no-llm); the deterministic rule engine decides everything.; exits processed first; $35,574 of freed capital is available to this run's entries; orders NOT submitted: mode=analyse, require_human_approval=True. Submission needs mode=execute AND REQUIRE_HUMAN_APPROVAL=false.; alpha logged: 10 trade(s), mean excess +6.86
- OHLCV for 14/14 symbols (plus 2 benchmark(s)) in 1 HTTP request(s); intraday bars for 14 symbol(s); 37 news article(s) in the last 48h; LLM disabled for this run (provider=none or --no-llm); the deterministic rule engine decides everything.; exits processed first; $50,880 of freed capital is available to this run's entries; orders NOT submitted: mode=analyse, require_human_approval=True. Submission needs mode=execute AND REQUIRE_HUMAN_APPROVAL=false.; alpha logged: 10 trade(s), mean excess +6.56
- OHLCV for 14/14 symbols (plus 2 benchmark(s)) in 1 HTTP request(s); intraday bars for 14 symbol(s); 45 news article(s) in the last 48h; LLM disabled for this run (provider=none or --no-llm); the deterministic rule engine decides everything.; exits processed first; $59,210 of freed capital is available to this run's entries; orders NOT submitted: mode=analyse, require_human_approval=True. Submission needs mode=execute AND REQUIRE_HUMAN_APPROVAL=false.; alpha logged: 10 trade(s), mean excess +5.58
- OHLCV for 14/14 symbols (plus 2 benchmark(s)) in 1 HTTP request(s); intraday bars for 14 symbol(s); 50 news article(s) in the last 48h; LLM disabled for this run (provider=none or --no-llm); the deterministic rule engine decides everything.; exits processed first; $52,340 of freed capital is available to this run's entries; orders NOT submitted: mode=analyse, require_human_approval=True. Submission needs mode=execute AND REQUIRE_HUMAN_APPROVAL=false.; alpha logged: 10 trade(s), mean excess +5.05
- OHLCV for 14/14 symbols (plus 2 benchmark(s)) in 1 HTTP request(s); intraday bars for 14 symbol(s); 41 news article(s) in the last 48h; LLM disabled for this run (provider=none or --no-llm); the deterministic rule engine decides everything.; exits processed first; $60,414 of freed capital is available to this run's entries; high-beta sleeve is 100% of this run's entries; orders NOT submitted: mode=analyse, require_human_approval=True. Submission needs mode=execute AND REQUIRE_HUMAN_APPROVAL=fals
- OHLCV for 14/14 symbols (plus 2 benchmark(s)) in 1 HTTP request(s); intraday bars for 14 symbol(s); 21 news article(s) in the last 48h; LLM disabled for this run (provider=none or --no-llm); the deterministic rule engine decides everything.; exits processed first; $60,296 of freed capital is available to this run's entries; high-beta sleeve is 46% of this run's entries; orders NOT submitted: mode=analyse, require_human_approval=True. Submission needs mode=execute AND REQUIRE_HUMAN_APPROVAL=false
- OHLCV for 14/14 symbols (plus 2 benchmark(s)) in 1 HTTP request(s); intraday bars for 14 symbol(s); 34 news article(s) in the last 48h; LLM disabled for this run (provider=none or --no-llm); the deterministic rule engine decides everything.; exits processed first; $30,830 of freed capital is available to this run's entries; high-beta sleeve is 0% of this run's entries, below the 30% mandate — the signal engine did not produce enough high-beta BUYs today; the mandate is measured on the whole book
- OHLCV for 14/14 symbols (plus 2 benchmark(s)) in 1 HTTP request(s); intraday bars for 14 symbol(s); 21 news article(s) in the last 48h; LLM disabled for this run (provider=none or --no-llm); the deterministic rule engine decides everything.; exits processed first; $47,066 of freed capital is available to this run's entries; high-beta sleeve is 17% of this run's entries, below the 30% mandate — the signal engine did not produce enough high-beta BUYs today; the mandate is measured on the whole boo
- OHLCV for 14/14 symbols (plus 2 benchmark(s)) in 1 HTTP request(s); intraday bars for 14 symbol(s); 15 news article(s) in the last 48h; LLM disabled for this run (provider=none or --no-llm); the deterministic rule engine decides everything.; exits processed first; $15,930 of freed capital is available to this run's entries; high-beta sleeve is 16% of this run's entries, below the 30% mandate — the signal engine did not produce enough high-beta BUYs today; the mandate is measured on the whole boo
- OHLCV for 14/14 symbols (plus 2 benchmark(s)) in 1 HTTP request(s); intraday bars for 14 symbol(s); 9 news article(s) in the last 48h; LLM disabled for this run (provider=none or --no-llm); the deterministic rule engine decides everything.; exits processed first; $15,930 of freed capital is available to this run's entries; high-beta sleeve is 16% of this run's entries, below the 30% mandate — the signal engine did not produce enough high-beta BUYs today; the mandate is measured on the whole book
- OHLCV for 14/14 symbols (plus 2 benchmark(s)) in 1 HTTP request(s); intraday bars for 14 symbol(s); 7 news article(s) in the last 48h; LLM disabled for this run (provider=none or --no-llm); the deterministic rule engine decides everything.; exits processed first; $15,879 of freed capital is available to this run's entries; high-beta sleeve is 16% of this run's entries, below the 30% mandate — the signal engine did not produce enough high-beta BUYs today; the mandate is measured on the whole book
- OHLCV for 14/14 symbols (plus 2 benchmark(s)) in 1 HTTP request(s); intraday bars for 14 symbol(s); 17 news article(s) in the last 48h; LLM disabled for this run (provider=none or --no-llm); the deterministic rule engine decides everything.; exits processed first; $15,838 of freed capital is available to this run's entries; high-beta sleeve is 21% of this run's entries, below the 30% mandate — the signal engine did not produce enough high-beta BUYs today; the mandate is measured on the whole boo
- OHLCV for 14/14 symbols (plus 2 benchmark(s)) in 1 HTTP request(s); intraday bars for 14 symbol(s); 19 news article(s) in the last 48h; LLM disabled for this run (provider=none or --no-llm); the deterministic rule engine decides everything.; exits processed first; $15,642 of freed capital is available to this run's entries; high-beta sleeve is 21% of this run's entries, below the 30% mandate — the signal engine did not produce enough high-beta BUYs today; the mandate is measured on the whole boo
- OHLCV for 14/14 symbols (plus 2 benchmark(s)) in 1 HTTP request(s); intraday bars for 14 symbol(s); 11 news article(s) in the last 48h; LLM disabled for this run (provider=none or --no-llm); the deterministic rule engine decides everything.; exits processed first; $15,531 of freed capital is available to this run's entries; high-beta sleeve is 0% of this run's entries, below the 30% mandate — the signal engine did not produce enough high-beta BUYs today; the mandate is measured on the whole book
- OHLCV for 14/14 symbols (plus 2 benchmark(s)) in 1 HTTP request(s); intraday bars for 14 symbol(s); 6 news article(s) in the last 48h; LLM disabled for this run (provider=none or --no-llm); the deterministic rule engine decides everything.; exits processed first; $15,531 of freed capital is available to this run's entries; high-beta sleeve is 0% of this run's entries, below the 30% mandate — the signal engine did not produce enough high-beta BUYs today; the mandate is measured on the whole book 
