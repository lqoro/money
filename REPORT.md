# Trencher live report

Updated 2026-12-10T12:04:09Z (paper trading, never real money)

- Equity: $74.23 (-25.8% vs $100 start)
- Closed trades: 22, 3 wins
- Fees paid: $14.78 (axiom $2.81, network $9.18, pool $2.66), plus $4.15 lost to slippage
- New trades: WATCH-ONLY (scans and decides, buys nothing)
- Brain: subscription, claude-haiku-5-5 for routine calls, claude-opus-5-5 for the daily review; 274 routine calls and 0 plan-limit hits in 48h
- Watch log: 60 coins being followed, 3723 filed, 0 would-buys (6h follow, sampled every 2 min)

## Scorecard (after fees)
- 22 closed, 3 won (14%), net $-25.79
- Per trade (expectancy) $-1.17; avg win $+1.43, avg loss $-1.58
- Gross $-6.96; costs $18.83 (fees $14.66 + slippage $4.17), on top of a gross loss
- Give-back: peaked 1.36x on average, banked 0.86x
- Hit 1.5x+ and still closed red: 2
  - CPU peaked 1.63x, $-0.43  
    CA `5JbRYEz844bwnKbGx4dRHhrJ6zjrJ194CKdDXtzwgaXo`
  - FLOAT peaked 1.64x, $-0.76  
    CA `Bv1a7cEj5aRnJQhMw4kRQqAFesMSd5LwcDnUzq52BMmr`
- By exit:
  - time stop: 10, 1 won, net $-8.24, fees+slip $8.34, peak 1.22x → 0.87x
  - stop loss: 9, 0 won, net $-21.73, fees+slip $7.78, peak 1.08x → 0.65x
  - trailing stop: 2, 2 won, net $+4.21, fees+slip $2.04, peak 3.32x → 1.72x
  - other: 1, 0 won, net $-0.03, fees+slip $0.67, peak 1.4x → 0.99x

## Open positions
- none

## Recent trades
- 06:19Z CLOSE AAPLCAT -31% ($-3.14), fees $0.73  
  CA `GYKnd6jGUSQoBUnj6LdGCBtCWYDgr2Zd6QwNPcy5pump`
- 07:37Z BUY ANAKIN $10.01, fees $0.36  
  CA `8s4bNqEztH1JP7mkU747uMr7AckCQdiV47FDqYnDpump`
- 08:22Z SELL ANAKIN for $8.58, fees $0.34  
  CA `8s4bNqEztH1JP7mkU747uMr7AckCQdiV47FDqYnDpump`
- 08:22Z CLOSE ANAKIN -14% ($-1.43), fees $0.70  
  CA `8s4bNqEztH1JP7mkU747uMr7AckCQdiV47FDqYnDpump`
- 10:10Z BUY ANAKIN $10.00, fees $0.36  
  CA `8s4bNqEztH1JP7mkU747uMr7AckCQdiV47FDqYnDpump`
- 10:55Z SELL ANAKIN for $7.98, fees $0.33  
  CA `8s4bNqEztH1JP7mkU747uMr7AckCQdiV47FDqYnDpump`
- 10:56Z CLOSE ANAKIN -20% ($-2.02), fees $0.69  
  CA `8s4bNqEztH1JP7mkU747uMr7AckCQdiV47FDqYnDpump`
- 20:22Z BUY Slingoor $10.00, fees $0.39  
  CA `H4gHnZ3NCU7Z9XQwGX6YYJNyieGEW8pqwGRUcdSxpump`
- 20:24Z SELL Slingoor for $7.14, fees $0.34  
  CA `H4gHnZ3NCU7Z9XQwGX6YYJNyieGEW8pqwGRUcdSxpump`
- 20:25Z CLOSE Slingoor -29% ($-2.86), fees $0.74  
  CA `H4gHnZ3NCU7Z9XQwGX6YYJNyieGEW8pqwGRUcdSxpump`

## Last closes
- HYPERCHAN: -5% ($-0.49), time stop: 45 min and only 1.05x  
  CA `3ApVr1xphYMpi9dn3rpqU4hwvpmCQDVwxET1rdCDpump`
- PILLSEY: -31% ($-3.59), stop loss -20% hit (0.78x)  
  CA `J5jxG3PFaWpj6BLEQExyC6FSqSvaTKNdQ9G3sZwBpump`
- Leverhedge: -3% ($-0.32), time stop: 76 min and only 1.06x  
  CA `FWatMYieKhRuJ1yuTcmVG1njRhZWwqHwjR11pBympump`
- PAWCAT: +1% ($+0.07), time stop: 45 min and only 1.10x  
  CA `762ZqBCd5m2q3QJ5UPkFL5rqdEUeygNkfTZrpGEZpump`
- BLUE: -30% ($-2.98), stop loss -20% hit (0.78x)  
  CA `CPoGSmcjprCvzA2MFYLJMpQkGjmgVzKg4RVwMdrzpump`
- SIS: -31% ($-3.31), stop loss -20% hit (0.76x)  
  CA `FdKdpz11GsTofLaNiddrhxrsE4APZYSSfLFqQ9YKpump`
- AAPLCAT: -31% ($-3.14), stop loss -20% hit (0.76x)  
  CA `GYKnd6jGUSQoBUnj6LdGCBtCWYDgr2Zd6QwNPcy5pump`
- ANAKIN: -14% ($-1.43), time stop: 45 min and only 0.94x  
  CA `8s4bNqEztH1JP7mkU747uMr7AckCQdiV47FDqYnDpump`
- ANAKIN: -20% ($-2.02), time stop: 45 min and only 0.88x  
  CA `8s4bNqEztH1JP7mkU747uMr7AckCQdiV47FDqYnDpump`
- Slingoor: -29% ($-2.86), stop loss -20% hit (0.79x)  
  CA `H4gHnZ3NCU7Z9XQwGX6YYJNyieGEW8pqwGRUcdSxpump`

## Last scan
- 12:03Z: 3 coins, 3 with pairs, 0 passed the market filters, 0 researched

## Coins it looked at, and why it passed
- 12:02Z BUDDY (FINAL_STRETCH, $13,462 mcap, $4,522 5m vol): PASS at conviction 3, PASS: BUDDY is a +71% 5m spike in a 16-copy dog field, with $4.5k 5m flow and a website that points at a BTC transaction. Chasing, and the story isn't on the radar.  
  CA `5Y7PUzZbSQbzgDjtPh69wTGZERd5EX5oMmvECU5METCH`
- 11:59Z SC (MIGRATED, $252,280 mcap, $4,030 5m vol): PASS at conviction 2, PASS — 5m flow is $4.0k at 0.73x the hourly pace (under the $10k bar), no breakout printing, cat theme fading. Farm until proven otherwise. (V1, V6, V13)  
  CA `J8xJDFv4WL4JaFqWqiEwmE5NY44mYcCH7ZxjxmeJJXbU`
- 11:56Z QEPE (DIP, $694,935 mcap, $10,746 5m vol): PASS at conviction 4, PASS: mid-range entry. Price sits about 29% above the printed higher low at ~$0.00053, sellers are 65% of 5m trades, and nothing qualifies as a bottom-buy catalyst. (V1, V6)  
  CA `A5uLjxNRJEJeR7gUGYGJJePXkFC6Wijq7neJnh3s5AaL`
- 11:53Z TWO (MIGRATED, $2,151,481 mcap, $15,458 5m vol): PASS at conviction 3, PASS: flow below pace, no printed higher low, and $2.15M with the first resistance only ~1.1x away. Four same-ticker copies, no catalyst. Let it go. (V1, V6)  
  CA `7jHGjfwer6d7eMjvPuHJdxpRxsQk7TDZ7BxVyHEFpump`
- 11:52Z TAPPR (DIP, $50,219 mcap, $4,053 5m vol): PASS at conviction 2, PASS: bottom buy on a dead theme. Theme pace is 0.01x, no catalyst, flow is 0.66x hourly pace, and the site is a 3-day-old Hyperliquid front-end that doesn't show this CA. Blocker: "dead story". (DIP, V1, V6, V13)  
  CA `B63RwPxiBGWGoV4EoaTKjb3XDemysiD4Pv4HvL1ypump`
- 11:45Z RUNEBELL (MIGRATED, $41,731 mcap, $3,769 5m vol): REJECT, Top 10 hold 31.5% ex-pool (>25%) (V13)  
  CA `HyqD2h4a4tKgLnMeQEtDtf8CRkYpzjk7wetoVcAhpump`
- 11:30Z HYPNOTOAD (FINAL_STRETCH, $15,517 mcap, $7,365 5m vol): REJECT, Top 10 hold 25.8% ex-pool (>25%) (V13)  
  CA `4EGLtq4btMyUajdAsbgNLVUzvspCQkTogTfo7zPcETCH`
- 11:21Z INGOT (FINAL_STRETCH, $21,001 mcap, $7,432 5m vol): PASS at conviction 2, PASS: INGOT is a bonding-curve coin up 501% in an hour off a $3e-6 low, six copies of the same ticker, no story on the radar, and a website that is 5 hours old. Chasing spike and dead story (V1, V6, V13).  
  CA `2C39M7P2pmEFCRzhQ3uYUmJnXhyDT5t6mtk3KgM4ADKc`
- 11:20Z HOLD (DIP, $1,384,522 mcap, $10,556 5m vol): REJECT, LP only 34% burned/locked (V2, V3, V6)  
  CA `qrzxt6CX2C9HNefCEhjTotiHa7FyEFy5Ji7DMKRpump`
- 11:14Z SC (MIGRATED, $164,908 mcap, $2,654 5m vol): PASS at conviction 3, PASS: flow below pace (0.73x hourly, $2.6k on 5m), target too close (prior high is 1.14x away), and it's one of 7 cat copies. Farm-adjacent noise, not a setup. (V1, V6)  
  CA `J8xJDFv4WL4JaFqWqiEwmE5NY44mYcCH7ZxjxmeJJXbU`

## What its skips did next (last 48h)
A skip "ran" if the coin reached the first target (1.5x) from the skip price before a 20% drop, "dumped" if the drop came first. Sampled every 10 min, followed 6h.
- top 10 over 25%: blocked 55, ran 10, dumped 41, flat 3, open 1 (saving losses: keep it)
  - ran: TITCOIN up to 1.6x  
    CA `DrwU1kpogCaEXETzfJUSuqCdBYNqCaJPnUyD6DoCRvZG`
  - ran: ICG up to 1.94x  
    CA `Cov9gqJS1HZijHTSoDFtpQZ2FMocBmAuC8xVFq3gMiCG`
  - ran: NOTHING up to 1.6x  
    CA `DBeuipgi8twJCRBKysC5fFDdtJWw6bN9FDZr8g7Ypump`
- flow below pace: blocked 36, ran 6, dumped 25, flat 1, open 4 (saving losses: keep it)
  - ran: NOTHING up to 1.6x  
    CA `DBeuipgi8twJCRBKysC5fFDdtJWw6bN9FDZr8g7Ypump`
  - ran: AMEP up to 1.55x  
    CA `GEYjEhRHQcvxU1qPoa4TvpE1NACGhQ5oBK4TfMUcpump`
  - ran: LDR up to 1.51x  
    CA `63SErNtBMa4oM2P2QFFu62YTzuNQCtxwBufH5rLHpump`
- too new / sniping: blocked 32, ran 11, dumped 21, flat 0, open 0 (mixed)
  - ran: Tailed up to 2.82x  
    CA `EqYLjp6VnVh1iMe6kiauLtQxRK112irzeuJdfMTApump`
  - ran: Cloudfart up to 1.81x  
    CA `FcE74BhsrixNsSBszAbsDJoogSgmBxf3zYR8ctSJpump`
  - ran: Engrave up to 1.81x  
    CA `5Xj6mbahDa2cBVs37GZ1EchDfSqALBwcTdXDW8vSpump`
- near the high / chasing: blocked 32, ran 4, dumped 25, flat 1, open 2 (saving losses: keep it)
  - ran: LDR up to 1.51x  
    CA `63SErNtBMa4oM2P2QFFu62YTzuNQCtxwBufH5rLHpump`
  - ran: QC up to 1.98x  
    CA `9bjzgPbgjgmKV7XAf3vaYwwvGDPFPbbR48avTi8Z2bTh`
  - ran: Cupsey up to 1.76x  
    CA `8nLYWB1q3aAHuMJznxQJpGgazyWo6uxEKxQchmuypump`
- RugCheck danger: blocked 23, ran 3, dumped 17, flat 3, open 0 (saving losses: keep it)
  - ran: AMERICA up to 1.51x  
    CA `7EK4WVCMmr5pRhfCSnDb7uXzseFKL8Yf48grRvCupump`
  - ran: LDR up to 1.51x  
    CA `63SErNtBMa4oM2P2QFFu62YTzuNQCtxwBufH5rLHpump`
  - ran: QNTS up to 1.73x  
    CA `BBMpZ9mse6hiG2SyWVBSgZFwNqRQSoZ8PaarMzvZpump`
- other: blocked 12, ran 4, dumped 7, flat 1, open 0 (mixed)
  - ran: Tamtry up to 2.26x  
    CA `jEmmHvxtPyp8RxSxuXKenZH5dGqFVB3piotA84ipump`
  - ran: FomoPay up to 2.02x  
    CA `Agp5NRZeR3HVKq2zTfd2HWwMR7H8tJRwk4zet2Jmpump`
  - ran: 401P up to 1.55x  
    CA `4qVQGS7ebgknk1KuJi7RW9Fdtm1UKVUv54a63Uyvpump`
- bundles over the line: blocked 12, ran 0, dumped 11, flat 0, open 1 (saving losses: keep it)
- falling knife (code): blocked 11, ran 2, dumped 9, flat 0, open 0 (saving losses: keep it)
  - ran: Shitcoin up to 1.55x  
    CA `26fF1MMy3w1m2VniEcGDX1W9a2bUG412LsSWgERQpump`
  - ran: SHRINCS up to 2.31x  
    CA `4r4ohWwRwi4hnb69BbKuE3yH7P63RtVCywA6CrARpump`
- falling knife / no higher low: blocked 9, ran 1, dumped 3, flat 3, open 2 (saving losses: keep it)
  - ran: Cupsey up to 1.76x  
    CA `8nLYWB1q3aAHuMJznxQJpGgazyWo6uxEKxQchmuypump`
- thin 5m volume: blocked 7, ran 1, dumped 5, flat 1, open 0 (saving losses: keep it)
  - ran: smol up to 1.59x  
    CA `DjX2YyVube5P5mRWj6pn22AHMxV3KExyJGGA9fgWpump`

## Daily review (2026-12-09, claude-opus-5-5)
No edge after costs yet. All 179 settled coins averaged -12.0% net on the simple plan, every setup and every stage is negative, and even before the 9.2% average round-trip cost the gross result is about -2.8%. DIP looks least bad (n=17, -4.2% net, about +4.3% gross), but 17 coins from a single day can't be told apart from zero or from the other setups. The negative overall number is fairly firm. The differences between subgroups are noise. The routine model made zero would-buys, so there's nothing to compare its buys against. The 84 coins it turned down averaged -15.0%, so turning them down was right, but it never showed it can pick a winner.
- finding: Cost is the biggest problem. Estimated round trip on a $10 buy averages 9.2% (8.5% to 9.6% by setup). That is close to half the -20% stop and a fifth of the +50% target. Before costs, ALL is about -2.8% gross, MIGRATED -3.0%, FINAL_STRETCH -5.6% and DIP +4.3%. Nothing clears 9% of cost.
- finding: Overall on the simple plan: n=179, 21.2% ran, 71.5% dumped, median peak 1.31x, 19.6% hit 2x, net -12.0%. Most coins tick up a little and then hit the -20% stop.
- finding: MIGRATED: n=128, 20.3% ran, 71.1% dumped, net -12.2%. Most of the sample, no edge.
- finding: FINAL_STRETCH: n=34, 20.6% ran, 79.4% dumped (the highest), net -15.2% (the worst). It matches the guide's warning that most bonding-curve coins never bond (V1).
- finding: DIP: n=17, 29.4% ran, 58.8% dumped, net -4.2%. Best on every measure, but the 95% range on a 17-coin mean easily covers both zero and -12%. Worth following, not acting on.
- idea to test: Cost gate: only count coins whose estimated round-trip cost is under 5% (deep pool or mcap ≥ ~$150k), then rerun every setup. If no low-cost group has positive gross, nothing will survive costs.
- idea to test: Exit test on the same entries: sell half at 2x (initials out), trail the rest by 30% from the high, hard stop -25%. Compare with sell-all at 1.5x / -20%. This tests the 'let the runner run' rule directly. Needs samples close enough together to measure gaps.
- idea to test: DIP only: setup=DIP AND drawdown from the 6h high between 40% and 70% AND 5m volume ≥ $10k AND flow ratio ≥ 1.0 AND buy ratio ≥ 0.55 AND checklist passed. Needs at least 60 coins by Nov 10 before anyone believes it.
- idea to test: Drop FINAL_STRETCH, or require FINAL_STRETCH AND 5m volume ≥ $10k AND buy ratio ≥ 0.6 AND bonding curve ≥ 70%. Test whether any slice gets the dump rate below about 60%.
- idea to test: Fresh migrations: setup=MIGRATED AND age < 1h AND mcap between $30k and $200k AND 5m volume ≥ $10k AND checklist passed, compared with MIGRATED age ≥ 1h. Three of the top runners were logged at ages 0.18 to 0.86h, but 'too new' blocks were 85% dumps, so expect nothing.

## Rules it changed from results and skips
- 11-02 23:38Z tightened: DIP gate: flow at least 0.7x the hourly pace plus a printed higher low (DIPs 0 for 5 (-$6.70), every one bought before the higher low held (HEXN x2, SIS, Something, Leverhedge). The code line is now aligned to the owner's 0.7x.)
- 11-02 23:38Z dropped: Never-green cut at under 0.92x in the first 10 minutes (It works as a tighter stop than the owner's code-enforced 20%, which I was told not to set. Replaced by a thesis exit (sell when the printed higher low breaks) plus the existing time-based check at minute 10 (under 1.05x with flow under pace).)
- 11-02 23:38Z added: Thesis exit: sell when the printed higher low the entry rested on breaks (HEXN #2, SIS and AAPLCAT all broke the higher low first and then slid through the stop to -27% to -31%. This exit is set by structure, not by a percent.)
- 11-03 02:40Z tightened: Entries above ~$1M mcap (was capped at 7; now a probe at most, and only with a breakout printing) (10 trades above $1M: Something, CATBOT re-entry, FLOAT, HYPERCHAN x2, Leverhedge, PAWCAT, AAPLCAT, ANAKIN x2. Only one closed green, PAWCAT at +0.7%; the rest lost between -3% and -31%. Only FLOAT got past 1.3x, and it gave it all back. This goes below the owner's 7 floor for this band only. 10 samples with one scratch win is the strongest pattern in the book, and on a ~$74 wallet each of these was mostly fees. The floor still stands under $1M.)
- 11-03 02:40Z added: Buy close to the structure: entry within ~12% above the printed higher low, otherwise PASS 'mid-range' (The 20% stop is set by the owner, so I fix the entry instead. The 9 stop exits filled at -59, -38, -36, -27, -31, -30, -31, -31 and -29%, about -35% on average after fees and gaps. HEXN #2, with its invalidation 13% under entry, was the smallest of them. Entering near the level lets the thesis-break exit fire before the price gaps through the hard stop.)
- 11-03 02:40Z dropped: All retired fee/size/minimum-position fragments (The code fee check owns this now (target must pay 3x the round trip, round trip capped at 20% of the position), so per the owner's instruction these are no longer learned rules.)
- 11-03 05:41Z tightened: DIP flow gate set to ≥0.7x hourly pace (owner gate, also the code param) (DIPs 0 for 5, −$6.70. Falling-knife (code) skips: 30 blocked, 5 ran, 22 dumped. The owner's Oct 30 note sets 0.7x.)
- 11-03 05:41Z dropped: All retired fee/size/friction/minimum-position text (Code now enforces the fee check (target ≥3x round trip, round trip ≤20% of the position), so these notes are removed from the rules.)

## Recent lessons
- [2026-10-30 10:53] Expected: HYPERCHAN, the clean flow leader of the HYPE meta at about $2M, would break its 4-hour range and run toward $3M. What happened: it peaked at 1.18x, never broke out, and the 45-minute time stop sold it at 1.05x on market cap, which is still a 4.9% loss after fees. The shallow-band leader rule did its job (clean holders, real flow, no dump), so it stays. What failed was the clock: my written rule is to exit if still under 1.0x at 45 min, but this one closed green on market cap, and a 1.5x move on a $2M coin rarely happens in 45 minutes (V1 talks about small new pairs, V6 about $70k–$11M runners). Next time, for MIGRATED entries above about $1M that are holding their range, give the time stop more room (about 90 min) and still exit if price closes back under the range low. One flat scratch is a sample of one, not a reason to drop the setup.
- [2026-10-30 21:37] Expected PILLSEY, the flow leader in the pump.fun meta at $125k 5m, to break its $414k high toward 1.5x; it peaked at 1.32x, never reached initials, fell back through the -20% stop inside 18 minutes, and the half-hold on review only made the loss bigger (-31%). It sat about 20% under the high, so it passed my pullback rule, but I bought right after a +31% five-minute candle at 4.2x the hourly pace, which is chasing a spike, not buying a pullback (V1, V6), and it fits my "near-high skips mostly dump" data. Next time a coin that is up more than ~25% in the last 5 minutes counts as "chasing" even if it's 20% off the high: wait for that candle to retrace and a higher low to form. And once a trade has hit ~1.3x, an early-shakeout stop review sells all of it instead of trimming half.
- [2026-10-31 19:21] Expected: a clean DIP on the proven Leverhedge original (top 10 at 4.6%, a higher low holding, buys 0.73 of the 5m flow) would retest the $1.71M high, with initials at 1.5x (V1 big buys on a dip, V6/V13 clean holders). What happened: it peaked at 1.28x, just under my 1.3x break-even trigger, then faded, and I used the over-$1M extension to hold past 45 min. The time stop sold it at 76 min at 1.06x mcap, which came out -3.2% after fees. This confirms the time-stop rule and refines the extension: "green on mcap" now means at least 1.08x so the ~5.5% round trip is covered, otherwise exit at 45 min. One near-miss at 1.28x isn't enough data to lower the 1.3x break-even trigger.
- [2026-10-31 22:25] Expected: PAWCAT, the clean cat-meta flow leader 24% off its high, would break the $4.05M high toward ~$5M. What happened: it peaked at 1.11x, never got near the $4.05M break, and the 45-min time stop closed it flat (+$0.07). That fits my shallow-band cap and my "target at least 1.5x" rule: a $3M coin needing a high break plus extension was a slow 1.3–1.6x idea at best. So the rule stays and the stop worked as intended (V1). Next time, on $3M+ migrated coins, rate the trade on how far the first resistance is ($4.05M = 1.32x, under the 1.5x initials target), not on the extension past it, and PASS with blocker "target below initials" unless the break is already happening.
- [2026-11-01 03:30] Expected: BLUE, the flow leader in a 14-coin same-ticker field, would bounce off its 0.618 base 36.6% below the high. Instead it never went green (peak 0.99x), the stop review fired at 11 minutes, and I closed at −29.8%, worse than the −20% stop. That makes 6 of 6 stop reviews closing worse than the stop. This confirms two of my rules. "Confirm the entry": a fib touch with fading pace is a guess, not a printed higher low (V1, V6). "Stop review defaults to SELL": a probe that never went green should be sold at the stop with no review delay. A noted bundle cluster plus fading pace is a PASS, not a probe, because a 14-copy vamp field splits the crowd even for the leader (V1, V3).
- [2026-11-01 05:24] Expected: SIS, the original SpaceX "SI" rebrand coin, to bounce off a higher low at 0.000679 to 1.5x initials, with $42.5k on the 5m at 1.16x pace and clean holders. What happened: it peaked at 1.01x, broke the higher low within 11 minutes, and the stop review read narrative_dead and sold at −31% for −$3.31, which makes DIPs 0 for 5. This confirms my rules that a DIP needs a confirmed higher low and that stop reviews sell at once (V1). It also confirms that a story already half-priced at $760k after $3.2M of 24h volume is a crowd leaving, not arriving, so next time a DIP whose catalyst has already printed (a news rebrand) rates a probe at most until the reclaim above the pullback high prints (V1, V5).
- [2026-11-01 06:19] Expected AAPLCAT, 36% off its $1.8M high with a printed higher-low base, clean holders and $12.6k on the 5m, to retest the peak at about 1.57x. It peaked at 1.01x, broke the 0.000981 higher low, and the "unclear" stop review sold at −31% instead of −20%. That makes 7 of 7 stop reviews closing worse than the stop. This confirms my existing rules rather than adding a new one: the proven band needs 5m at or above the hourly pace and a meta with the crowd still arriving (V1, V6). I bought with pace under the hourly average and a cooling meta, so next time a band entry with flow below pace is a PASS (blocker "flow below pace"), not a probe, and a broken higher low sells right away.
- [2026-11-02 08:22] I expected ANAKIN, the clean 5m-volume leader 34% off its $6.05M high with a 63% buy share, to retest the high for about 1.5x. It never reached 1.05x, the time stop sold it at 0.95x on mcap, and fees plus slippage turned that into −14%. I took the buy share as the bounce and never saw a printed higher low, so the money shape was only half there. The lesson backs my existing rule, not a new ban: a buy share is not a higher low (V1 says big buys on a dip are bullish, but only once they hold a level). Next time a MIGRATED dip buy needs a printed higher low above the hourly low before entry, and the 45-minute time stop did its job by cutting it small.
- [2026-11-02 10:56] I re-entered ANAKIN at $4.49M expecting a breakout through the 0.0043 range high to carry toward a retest of the $6.05M peak. That target was only 1.35x away, so I sized it as a probe. It peaked at 1.08x, failed back into the range and hit the 45-minute time stop at 0.88x for −20%. This was my second loss on the same coin and it backs my existing re-entry rule rather than adding a new one: buying back a coin that already burned me needs it to reclaim its prior high (here the $6.05M peak) with flow at or above pace, and a range-high break 1.35x under that peak is a mid-range entry (V1 plan the exit, V6 only trade when everything lines up).
- [2026-11-02 20:25] I expected Slingoor, a clean MIGRATED leader with $25k of 5m flow at pace and a 0.77 buy share, to retest its $408k high from $304k. It never went green (0.98x peak) and hit the -20% stop in 2 minutes, a -$2.86 probe. My own thesis admitted there was no printed higher low after a peak only 6 minutes old, so this confirms the money-shape rule: buy share and flow are not structure (V1, V6). Next time a MIGRATED pullback with no higher low above the hourly low is a PASS with blocker "no higher low", not a probe. This is one loss, so it adds no new ban beyond the rule I already have.

## Meta right now
Meta, as the trenches are trading it right now: young pump.fun concept coins popping hard on 1h, mostly under an hour old, with a quantum split and a thin cat and brain tail. The loudest moves are INGOT (+501% 1h, 64% buys, $21k cap) and Crypto Confession (+157% 1h, 69% buys, 12 min old), with Tappr (+236% 1h, 57% buys, 54 min old) behind them. Only Quantum Pepe ($665k, $20k 5m, 48% buys) and TwoStrangers ($2.1M, $15.9k 5m, 58% buys) clear the $10k 5m bar, and Confession's $12.7k of 5m volume on a $9.6k cap looks like a farm until proven otherwise (V13). Quantum is split: Quantum Pepe is holding while Quantum Coin is down 81% on 9% buys, so the name alone is not the meta. Cats (only Super Cat, $156k, flat on $2.9k 5m) and brain names (Neurabrain at $959 5m) are fading or too thin to matter, and the Trump and Fed headlines are not showing up in these movers. Setups to research, not buy: Quantum Pepe (holding volume; holder, dev and bundle checks first), TwoStrangers (migrated lane, low conviction, wait for a pullback after +16%), and Tappr only if its 5m flow comes back. The crawler's Tappr, SoulDesk and Arc Labs figures don't match the scanner, so I'm using scanner numbers; holder, dev and bundle checks still run on every name before any size. Not financial advice; paper only.

## Moving most in its scans, last 30 min (1h volume)
- TWO: $215,533 1h vol, $2,140,037 mcap, -8% 1h  
  CA `7jHGjfwer6d7eMjvPuHJdxpRxsQk7TDZ7BxVyHEFpump`
- QEPE: $124,428 1h vol, $697,706 mcap, +27% 1h  
  CA `A5uLjxNRJEJeR7gUGYGJJePXkFC6Wijq7neJnh3s5AaL`
- TAPPR: $74,207 1h vol, $50,663 mcap, -25% 1h  
  CA `B63RwPxiBGWGoV4EoaTKjb3XDemysiD4Pv4HvL1ypump`
- SC: $66,458 1h vol, $252,006 mcap, +73% 1h  
  CA `J8xJDFv4WL4JaFqWqiEwmE5NY44mYcCH7ZxjxmeJJXbU`
- CONFESS: $60,304 1h vol, $13,303 mcap, -49% 1h  
  CA `8mZuvnPRQ2P3A47tDwXT2hyR9YrmW9YK52noyMnmpump`
