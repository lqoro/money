# Trencher live report

Updated 2026-12-11T04:31:04Z (paper trading, never real money)

- Equity: $74.23 (-25.8% vs $100 start)
- Closed trades: 22, 3 wins
- Fees paid: $14.78 (axiom $2.81, network $9.18, pool $2.66), plus $4.15 lost to slippage
- New trades: WATCH-ONLY (scans and decides, buys nothing)
- Brain: subscription, claude-haiku-5-5 for routine calls, claude-opus-5-5 for the daily review; 282 routine calls and 0 plan-limit hits in 48h
- Watch log: 73 coins being followed, 3532 filed, 0 would-buys (6h follow, sampled every 2 min)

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
- 04:30Z: 4 coins, 4 with pairs, 0 passed the market filters, 0 researched

## Coins it looked at, and why it passed
- 04:21Z MOONCAT (DIP, $86,389 mcap, $13,747 5m vol): REJECT, Dip with fading attention is a falling knife, not a dip (5m at 0.43x the hour's pace, under 0.6x)  
  CA `FS5Uhkqrx2sTpn5fAhsuZcZAqYv1PMFBYkLW1eEdpump`
- 04:16Z QWOJAK (MIGRATED, $444,324 mcap, $4,387 5m vol): PASS at conviction 3, PASS: 5m flow is 0.58x the hourly pace, the price is 19% off its high with no printed higher low, and QLAUDIA leads the 19-copy quantum field. Blocker: flow below pace (V1, V6).  
  CA `3qq6eo1QGTAs9idejNJkLfjUFibRpQofHSozcjhQpump`
- 04:13Z Poppy (DIP, $344,030 mcap, $4,181 5m vol): PASS at conviction 3, PASS — no printed higher low: price is sitting on the hour's low ($0.000344 vs $0.000343), and the memorial theme is fading. Pass (V1, V6).  
  CA `6SjiDj8z9BrMdUCiYAYbJ4pqGM2ofpgWpKd8fuTG1qu8`
- 04:12Z BITPE (MIGRATED, $2,181,408 mcap, $12,393 5m vol): PASS at conviction 3, PASS — flow at 0.66x pace, 9% off a 2-hour-old peak on a $2.2M cap, first resistance only 1.10x away, and the site doesn't show this CA. Blockers: flow below pace, chasing, target too close, big cap no room. (V1, V6, V13)  
  CA `4y9vKsAbgB4nZNQ8s2QxWm5BVN4hPexvhAFK56UPpump`
- 04:09Z Minechy (MIGRATED, $97,848 mcap, $12,445 5m vol): PASS at conviction 3, PASS — 5m flow at 0.35x the hour's pace, no printed higher low, and it's one of 16 copies of a rune-mining template. Blocker: "flow below pace." (V1, V6)  
  CA `38LpejtCWvS7vcVaZThmhewdTSfaxVuJNgDFf75spump`
- 04:07Z Sasha (MIGRATED, $69,889 mcap, $3,864 5m vol): PASS at conviction 3, PASS: flow below pace. $3.9k on 5m is 0.43x the hourly pace, no printed higher low, and this is a bottom buy on a crowd (22 copies) with no catalyst. (V1, V6, V13)  
  CA `7BFVuprDa5To3WBivJK9QuCHTwpoBHt7rZzCgbbdhigh`
- 04:06Z QLAUDIA (MIGRATED, $918,684 mcap, $3,728 5m vol): PASS at conviction 3, PASS. Chasing: 6.5% off a $983k high with 5m sellers at 0.33 buy share and $3.7k of flow. 22-25 copies of the ticker, and the site says "CA Coming soon" (V1, V6, V13).  
  CA `5EvEufqrXMHktjVvsZEG1RJPq13tTJvrxvCqRATgpump`
- 04:03Z LIANG (MIGRATED, $179,546 mcap, $3,047 5m vol): PASS at conviction 3, PASS: bottom buy with no catalyst, theme flow at 0.89x pace, and LIANG is one of 13 copies with only $3k of the theme's $102k 5m. Vamp field, split crowd (V1, V3).  
  CA `h649hRTwuLGWh68BzEq8EZqburVdLoiX8ckRcV3pump`
- 03:58Z CLAVTOSHI (DIP, $305,832 mcap, $4,373 5m vol): REJECT, Dip with fading attention is a falling knife, not a dip (5m at 0.50x the hour's pace, under 0.6x)  
  CA `DRaaXQnaphZQxbJZH5uQ5bv38MXk7eZh8e8LfFBnpump`
- 03:56Z OPENFACE (DIP, $122,258 mcap, $61,631 5m vol): REJECT, Top 10 hold 34.1% ex-pool (>25%) (V13)  
  CA `6LCcrc9yR5K8oY9bquQTYo29SzJNt1XwLpJ2RzGtpump`

## What its skips did next (last 48h)
A skip "ran" if the coin reached the first target (1.5x) from the skip price before a 20% drop, "dumped" if the drop came first. Sampled every 10 min, followed 6h.
- top 10 over 25%: blocked 58, ran 9, dumped 46, flat 3, open 0 (saving losses: keep it)
  - ran: TITCOIN up to 1.6x  
    CA `DrwU1kpogCaEXETzfJUSuqCdBYNqCaJPnUyD6DoCRvZG`
  - ran: REVBTC up to 1.68x  
    CA `F46b9KbV7XJLYgcPkxXbcrYVVqgm8J9cgUqF9Mbppump`
  - ran: SPATE up to 1.61x  
    CA `MoHJTmimimWxwHWiPBK7NP4KZ9iqJS3kQMUaWbapump`
- flow below pace: blocked 37, ran 8, dumped 24, flat 1, open 4 (saving losses: keep it)
  - ran: LDR up to 1.51x  
    CA `63SErNtBMa4oM2P2QFFu62YTzuNQCtxwBufH5rLHpump`
  - ran: TYRION up to 1.51x  
    CA `3spcDfg8zPgWVaZRMdqdzkkvgUsMgpVktFA1vz6Xpump`
  - ran: REVBTC up to 1.68x  
    CA `F46b9KbV7XJLYgcPkxXbcrYVVqgm8J9cgUqF9Mbppump`
- too new / sniping: blocked 30, ran 10, dumped 20, flat 0, open 0 (saving losses: keep it)
  - ran: Engrave up to 1.81x  
    CA `5Xj6mbahDa2cBVs37GZ1EchDfSqALBwcTdXDW8vSpump`
  - ran: one up to 2.58x  
    CA `8YuNnBJytPnkiVZuY68dcFiHudmaSQa7hZKtoTYAH71a`
  - ran: QEYS up to 1.59x  
    CA `4Yx6u4U3xGjpJ9sWya1rZDRDenQr3XhVG42etNfmpump`
- near the high / chasing: blocked 27, ran 6, dumped 19, flat 1, open 1 (saving losses: keep it)
  - ran: LDR up to 1.51x  
    CA `63SErNtBMa4oM2P2QFFu62YTzuNQCtxwBufH5rLHpump`
  - ran: QC up to 1.98x  
    CA `9bjzgPbgjgmKV7XAf3vaYwwvGDPFPbbR48avTi8Z2bTh`
  - ran: Cupsey up to 1.76x  
    CA `8nLYWB1q3aAHuMJznxQJpGgazyWo6uxEKxQchmuypump`
- RugCheck danger: blocked 20, ran 3, dumped 15, flat 2, open 0 (saving losses: keep it)
  - ran: LDR up to 1.51x  
    CA `63SErNtBMa4oM2P2QFFu62YTzuNQCtxwBufH5rLHpump`
  - ran: QNTS up to 1.73x  
    CA `BBMpZ9mse6hiG2SyWVBSgZFwNqRQSoZ8PaarMzvZpump`
  - ran: JIZZMAS2 up to 1.83x  
    CA `6yfv6ZqxzgjjXMjhp16broTfoKy8qczxZcj7vCaxpump`
- falling knife (code): blocked 15, ran 3, dumped 11, flat 0, open 1 (saving losses: keep it)
  - ran: SHRINCS up to 2.31x  
    CA `4r4ohWwRwi4hnb69BbKuE3yH7P63RtVCywA6CrARpump`
  - ran: bob up to 1.59x  
    CA `A3H3i6NApqJhuW17dXV6jdfKcJPmrRdz9dyAufWBXqnD`
  - ran: MOONCAT up to 1.64x  
    CA `HrXVHg2C2ckdaKtVL9N1Ls8BjTi5v9gkV4XhXErcETCH`
- bundles over the line: blocked 13, ran 2, dumped 10, flat 1, open 0 (saving losses: keep it)
  - ran: TOEVID19 up to 1.7x  
    CA `DJV8XfdDBUBtJbLL4ihkEg3aWgzFqB9ienufYbYpqmSC`
  - ran: Netunyehu up to 1.65x  
    CA `6nrFaPDmeEaBkckP7kN1eERvJJJJM6cFnaUHgsrZpump`
- falling knife / no higher low: blocked 11, ran 2, dumped 5, flat 3, open 1 (saving losses: keep it)
  - ran: Cupsey up to 1.76x  
    CA `8nLYWB1q3aAHuMJznxQJpGgazyWo6uxEKxQchmuypump`
  - ran: QWOJAK up to 1.62x  
    CA `3qq6eo1QGTAs9idejNJkLfjUFibRpQofHSozcjhQpump`
- other: blocked 11, ran 2, dumped 9, flat 0, open 0 (saving losses: keep it)
  - ran: 401P up to 1.55x  
    CA `4qVQGS7ebgknk1KuJi7RW9Fdtm1UKVUv54a63Uyvpump`
  - ran: Soul up to 1.57x  
    CA `ADEapem5SXduKzGhzYYfh89fXwGFC8Tk27tUTihLpump`
- thin 5m volume: blocked 7, ran 3, dumped 4, flat 0, open 0 (mixed)
  - ran: smol up to 1.59x  
    CA `DjX2YyVube5P5mRWj6pn22AHMxV3KExyJGGA9fgWpump`
  - ran: QLAUDIA up to 1.88x  
    CA `5EvEufqrXMHktjVvsZEG1RJPq13tTJvrxvCqRATgpump`
  - ran: SKETCHY up to 1.77x  
    CA `GPR5AEz8mY3zbB5qfx5mNWGGG78oBWB5o5tddAVYgrxV`

## Daily review (2026-12-10, claude-opus-5-5)
No edge after costs yet. All 172 settled coins average -5.8% net on the simple plan (1.5x take-profit / -20% stop) against a 9.5% average round-trip cost. No setup or stage comes out positive. Before costs, the coins that passed the checklist (+6.3%), FINAL_STRETCH (+6.3%) and MIGRATED (+4.9%) are slightly positive, so cost is what's killing these trades, not entries. That is the same story as the 22 real trades, where $18.83 of the $25.79 loss was fees and slippage. The routine model made zero would-buys out of 86 reviews, so there is nothing to compare against the coins it passed on. The real comparison is checklist-pass (-3.2%) vs checklist-fail (-8.5%). With n=86 per arm and outcomes spread across roughly -30% to +40%, that 5pp gap is about one standard error, which is noise. DIP is the only result that looks real, and it says don't trade DIP.
- finding: Costs are bigger than any signal. Average round-trip cost is about 9.5% on every setup (9.5-9.7%). Before costs: all +3.7%, MIGRATED +4.9%, FINAL_STRETCH +6.3%, checklist-pass +6.3%, checklist-fail +1.0%, DIP -10.7%. After costs, every bucket is negative.
- finding: DIP is bad: n=17, 5.9% ran (1 coin), 70.6% dumped, 0% hit 2x, median peak 1.21x, net -20.2%. It is the worst bucket by far, and 0/17 hitting 2x is hard to blame on noise. It matches the earlier note that dips with fading volume are falling knives.
- finding: MIGRATED: n=107, 31.8% ran, 57.0% dumped, 24.3% hit 2x, median peak 1.36x, net -4.6%. It's the biggest bucket and closest to break-even after FINAL_STRETCH.
- finding: FINAL_STRETCH: n=48, 37.5% ran, 62.5% dumped, 27.1% hit 2x, median peak 1.30x, net -3.4%. Highest run rate and highest dump rate together, so the outcomes are all-or-nothing.
- finding: The checklist helps a little and the sample can't confirm it. Pass: n=86, 34.9% ran, net -3.2%. Fail: n=86, 26.7% ran, net -8.5%. The 5.3pp gap is within about 1 standard error at this n.
- idea to test: Drop DIP: setup == DIP -> skip. Check it holds on the full week (need n >= 50 DIP to call it closed). If it gets kept in any form, test only drawdown 40-55% with 5m volume >= 1h pace and buy ratio >= 0.55, and expect it to fail.
- idea to test: Cost gate: skip when estimated round-trip cost for the planned size > 5%. Equivalently, require liquidity above whatever level gives <= 5% cost. Break even before costs is about +5-6%, so this decides whether anything can work. Report net by cost bucket (<5%, 5-10%, >10%).
- idea to test: Size test: recompute net_pct at $25 and $50 buy sizes. If cost is mostly a fixed per-trade fee, larger size lowers cost %. If it is pool slippage, it won't. Every "is there an edge" answer depends on which one it is.
- idea to test: Two exit plans side by side on the same price paths: (a) current 1.5x / -20%; (b) sell half at 2x, stop -30%, rest on a trailing 35% from peak, with time stop at 6h. 22.7% hit 2x and the tail reaches 10-24x, so a 1.5x cap may be giving away the only edge. Count the loss when both levels are crossed between samples, as now.
- idea to test: MIGRATED by mcap band: setup == MIGRATED AND checklist == pass. Compare mcap 30-70k vs 70k-11M (V6 floor). Also compare age_hours <= 2 vs 2-12. Require 5m volume >= $10k in both.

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
Not quiet, but the crawler summary doesn't match the scan. MOONDOG, BITPE, QWOJAK, Doggo, BARKO and BABYPEPE aren't in scan_movers, shrine is a $3k coin with zero 5m buys (not $75k), and Clavtoshi is up 5% over 1h (not down 99%), so I'm going by the scan alone and ignoring the rest. Four themes show up in the scan: fresh launches under 3h with burst flow (OPENFACE +127% 1h, HOOKED, SKETCHY, JokeBear), animal mascots (MOONCAT at 65% buys, JokeBear, FAKEBEAR), justice/memorial names (Poppy and Liang, 3 to 8 days old, thin 5m now), and Satoshi/Bitcoin puns (Clavtoshi, ABTC, thin 5m). Rising are fresh launches and animals; fading are the memorial and Bitcoin names and the zero-5m coins (DOGEMAS, PEPECASH, BEENZ). No Trump-named coin is in the movers, so the headlines aren't driving this tape. Setups to research, not buy: OPENFACE ($122k cap, $62k 5m, 54% buys, migrated, the only real volume with depth; its 5m is half its cap, so check for a burst farm and whether it's the original) and MOONCAT ($98k cap, $22k 5m, 65% buys, cleanest buy pressure in the mascot theme; check for a vamp of the original). HOOKED, SKETCHY and JokeBear are under the $10k 5m bar, so pass for now. Paper only, not financial advice.

## Moving most in its scans, last 30 min (1h volume)
- Minechy: $422,646 1h vol, $96,707 mcap, +123% 1h  
  CA `38LpejtCWvS7vcVaZThmhewdTSfaxVuJNgDFf75spump`
- MOONCAT: $384,595 1h vol, $93,908 mcap, -2% 1h  
  CA `FS5Uhkqrx2sTpn5fAhsuZcZAqYv1PMFBYkLW1eEdpump`
- BITPE: $225,922 1h vol, $2,222,613 mcap, +33% 1h  
  CA `4y9vKsAbgB4nZNQ8s2QxWm5BVN4hPexvhAFK56UPpump`
- Sasha: $107,067 1h vol, $63,319 mcap, +27% 1h  
  CA `7BFVuprDa5To3WBivJK9QuCHTwpoBHt7rZzCgbbdhigh`
- QWOJAK: $90,643 1h vol, $422,422 mcap, +27% 1h  
  CA `3qq6eo1QGTAs9idejNJkLfjUFibRpQofHSozcjhQpump`
