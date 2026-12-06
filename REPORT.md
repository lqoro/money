# Trencher live report

Updated 2026-12-06T10:00:02Z (paper trading, never real money)

- Equity: $74.23 (-25.8% vs $100 start)
- Closed trades: 22, 3 wins
- Fees paid: $14.78 (axiom $2.81, network $9.18, pool $2.66), plus $4.15 lost to slippage
- New trades: WATCH-ONLY (scans and decides, buys nothing)
- Brain: subscription, claude-haiku-5-5 for routine calls, claude-opus-5-5 for the daily review; 237 routine calls and 12 plan-limit hits in 48h
- Watch log: 43 coins being followed, 4001 filed, 0 would-buys (6h follow, sampled every 2 min)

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
- 09:59Z: 4 coins, 4 with pairs, 0 passed the market filters, 0 researched

## Coins it looked at, and why it passed
- 09:58Z RIZZMAS3 (FINAL_STRETCH, $13,760 mcap, $33,087 5m vol): PASS at conviction 3, PASS — chasing spike: up 68% in 5m at 11x the hourly pace, six minutes old, no printed higher low, and two bigger tokens share the ticker. Blocker "chasing spike" (V1, V6).  
  CA `8sBkmvNB2fxy3neMyFGTxwXLMxXaTDmLvyLVmVtypump`
- 09:52Z SI (MIGRATED, $75,160 mcap, $90,189 5m vol): PASS at conviction 4, PASS: chasing spike. SI is at 9.2x its hourly 5m pace, so this is a spike, not a higher-low pullback. Wait. (V1, V6)  
  CA `EvXoDfXUH7MPiry3N8GckdLowTPiXbTg8H654YSCpump`
- 09:44Z Pinu (DIP, $84,004 mcap, $5,023 5m vol): PASS at conviction 3, PASS — Pinu's dip is on a fading animal-riff theme with no catalyst, and the first resistance is only 1.19x away. Holders are clean, the story isn't. (V1, V6, V13)  
  CA `GocXFZi8bRbybVKwC6AwbDJFYba5e4XrN7Yeorbupump`
- 09:37Z PMC (DIP, $644,603 mcap, $5,459 5m vol): PASS at conviction 3, PASS: 24 copies of the ticker, the theme is running at 0.32x pace, and there's no catalyst. The original is still hard to call from this data. (V1, V13)  
  CA `GviMXQYgpdkTZJix1WDUxyhx8z8BoTMGfwWMis27pump`
- 08:58Z Pinu (DIP, $78,890 mcap, $7,215 5m vol): PASS at conviction 3, PASS: Pinu is a 70% DIP with no catalyst, the narrative isn't rising, and there's no printed higher low. Blocker: bottom-buy owner rule (V1, V6, V13).  
  CA `GocXFZi8bRbybVKwC6AwbDJFYba5e4XrN7Yeorbupump`
- 08:57Z QUANTONK (MIGRATED, $105,182 mcap, $3,187 5m vol): PASS at conviction 2, PASS: 87% off the $795k high is past the 60% buy-zone ceiling, the quantum theme is fading, and the site doesn't show the CA. Blocker: "no catalyst." (V1, V6, V13)  
  CA `2z2dXiCVk4e6Y7zE7bNZhTBQK66AsUF2SqXqVko9pump`
- 08:54Z SCUM (MIGRATED, $59,399 mcap, $61,536 5m vol): REJECT, Bundles: 2 linked wallet cluster(s) hold 78.1% of supply (>20%) (V17)  
  CA `F72YwaKcrHrmB8QUhqYbHS7hFHMFeHnpq1sKtmBMpump`
- 08:51Z PMC (DIP, $635,153 mcap, $3,532 5m vol): REJECT, Dip with fading attention is a falling knife, not a dip (5m at 0.54x the hour's pace, under 0.6x)  
  CA `GviMXQYgpdkTZJix1WDUxyhx8z8BoTMGfwWMis27pump`
- 08:34Z GINGERBREAD (FINAL_STRETCH, $16,748 mcap, $4,361 5m vol): PASS at conviction 2, PASS: chasing spike, blocker "chasing spike". 5m buys are 22% (192 buys vs 684 sells) on a coin up 915% in an hour and 2% off a six-minute-old peak. Farm-shaped flow (V1, V6, V13).  
  CA `8VqJZncwh4vGszRdkLKEhh6DktgydJCvJ6Yj4845pump`
- 08:18Z ELFONT (MIGRATED, $32,253 mcap, $29,374 5m vol): PASS at conviction 3, PASS: ELFONT is 2 minutes old, up 35% on the 5m, one of 10 copies of the same ticker, with no printed higher low. Blocker: "chasing spike" (V1, V6).  
  CA `GSrW8amyk3opdYM9WYSVQBiNuPK5NFV88BvqTZC8pump`

## What its skips did next (last 48h)
A skip "ran" if the coin reached the first target (1.5x) from the skip price before a 20% drop, "dumped" if the drop came first. Sampled every 10 min, followed 6h.
- top 10 over 25%: blocked 53, ran 11, dumped 40, flat 2, open 0 (saving losses: keep it)
  - ran: NORESTOCK up to 1.51x  
    CA `9f8hKnnu4aJ3bfaX9ecaga1ozS23xRqbCxVmY18dpump`
  - ran: Terrainia up to 2.1x  
    CA `G8wbcMRsKFXSDY5HsJz2iPyeXJF382grsjjvsYPEtrrn`
  - ran: OPCAT up to 1.58x  
    CA `BJL6UgRceGFc5JVtX7EPrVQdCbertqNtyVdAFWyHETCH`
- RugCheck danger: blocked 30, ran 4, dumped 26, flat 0, open 0 (saving losses: keep it)
  - ran: Lucy up to 1.54x  
    CA `J3YGucjN813yWeCER9FNKZhy8yLstFhitMn8CbAgpump`
  - ran: JAM up to 1.65x  
    CA `2XQ1n52fZkNn3k3H3DvRrQMqmmoJ2ptwZ1FQP792pump`
  - ran: wANON up to 1.57x  
    CA `7ZxujMkusj9yZBE8rqtwx7euA5X5AidQTm7aQH877LoU`
- flow below pace: blocked 25, ran 4, dumped 17, flat 3, open 1 (saving losses: keep it)
  - ran: SUZY up to 1.95x  
    CA `EzQJWeJZ6NcnWTfAiypKx4nJW3nbDnjucvq5H4Szpump`
  - ran: POINTLESS up to 1.85x  
    CA `J73LinR5EWVzsbN6YmH6ERsELZjP7Eqmx93X5155pump`
  - ran: Tesla Throne up to 1.63x  
    CA `Dkbos6U52J1Qoy2qi6hH5eaZ7HRMmmxuyMupNufApump`
- near the high / chasing: blocked 23, ran 5, dumped 17, flat 1, open 0 (saving losses: keep it)
  - ran: Frankie up to 1.75x  
    CA `7JUnFE8Ei5gi1yZi5bWghnrShCDapNr4hPtGvrA32KTZ`
  - ran: PlanB up to 1.61x  
    CA `HNYa5SD9UA38ZCDAwXSUN3xgprWcfJZ9DouVcphPpump`
  - ran: DOOMER up to 1.61x  
    CA `2xHkesAQteG9yz48SDaVAtKdFU6Bvdo9sXS3uQCbpump`
- too new / sniping: blocked 19, ran 4, dumped 14, flat 0, open 1 (saving losses: keep it)
  - ran: Swan up to 2.05x  
    CA `8mG9RLPCf4xVwQrAe4RZ9Wu3uiCDcS6BGZiXRaKzpump`
  - ran: BRO up to 2.31x  
    CA `7k7Nm2pVHePEpCJCcQgJatHrXYPpQ9KB4E5mN74iETCH`
  - ran: FEAR up to 1.68x  
    CA `CDVkvZLaqTjh78JWBDC8DT1uYdP7zVGFJL5sVJWQpump`
- bundles over the line: blocked 16, ran 4, dumped 12, flat 0, open 0 (saving losses: keep it)
  - ran: Suzy up to 1.56x  
    CA `7NgmuLkA8Xo17rigj9xzUkUAFYDcKabH1vTscUk4pump`
  - ran: cooked up to 2.2x  
    CA `5z2jHgg98FfktAamFyLz3BZaKBc6G7Hjq6ZcggCqpump`
  - ran: SQ276 up to 2.36x  
    CA `eNLBKxKicXvem5NHnXWayR7aKzY8QLdhMtDNJKzpump`
- falling knife (code): blocked 16, ran 1, dumped 13, flat 0, open 2 (saving losses: keep it)
  - ran: TENDIES up to 1.76x  
    CA `7xJyitSgMkx9uM9Wxsc5bukhXaeRah7W4LwkL3nWkbH5`
- other: blocked 11, ran 2, dumped 9, flat 0, open 0 (saving losses: keep it)
  - ran: PlanB up to 1.61x  
    CA `HNYa5SD9UA38ZCDAwXSUN3xgprWcfJZ9DouVcphPpump`
  - ran: XWRAPPED up to 1.8x  
    CA `7Pyjx9uvRoHCYemF4MPhwMfxL49LUC1ZqaqYbzkDpump`
- thin 5m volume: blocked 8, ran 3, dumped 5, flat 0, open 0 (mixed)
  - ran: LTCE up to 1.53x  
    CA `F9P2ZBWDrqprDdijQMWkY87FuEdLeDH1Eg2iBcFypump`
  - ran: DAO up to 2.76x  
    CA `8Fr1o5x7VkAavesM5uFtgJL7ZJcYQajpBZgawG7jpump`
  - ran: EET up to 1.6x  
    CA `7KJsCRb37c3KagUw9tvRydXcKTXKpkQvPYgZEG51pump`
- crowd leaving / fading volume: blocked 7, ran 1, dumped 4, flat 1, open 1 (saving losses: keep it)
  - ran: P=syop up to 1.91x  
    CA `Gg3xyiEuM6HiAU94utUcVCPFowF5R4Q5fsffJMzApump`

## Daily review (2026-12-05, claude-opus-5-5)
Nothing has a positive after-cost edge yet. All 191 settled coins averaged -5.8% net on the simple plan, and that result is solidly negative: the 95% interval is about ±4.7 points, so it isn't noise. Before costs the plan made about +3.6%; the 9.4% round-trip cost on a $10 buy turned that into a loss. The best setup was FINAL_STRETCH at -0.6% net (n=41), but its margin of error is about ±10 points and one day of coins all move with the same meta, so it is not an edge. DIP was clearly bad at -20.4% (n=18). The routine model's would-buys can't be scored because it made none: 0 would-buys out of 79 coins it reviewed. Passing on everything beat buying everything by 3.5 to 5.8 points. The coins it passed on (-3.5%) did slightly better than the ones the checklist blocked (-7.5%), but that 4-point gap is well inside the noise (about ±9.5 at 95%).
- finding: Costs set the bar. With +50% wins, -20% losses and 9.4% round-trip cost, the plan only breaks even if about 42% of coins hit 1.5x before -20%. The overall rate was 33.5%, so gross was about +3.6% and net -5.8% (n=191). At a 5% cost the bar drops to about 36%. Cost is the biggest lever we have, bigger than any coin filter.
- finding: FINAL_STRETCH (n=41): 41.5% ran, 58.5% dumped, median peak 1.41x, 26.8% hit 2x, net -0.6%. That ran rate sits almost exactly on the 42% break-even. It's the only setup worth checking against the full week, and it's not a buy signal.
- finding: MIGRATED (n=132): 34.1% ran, 64.4% dumped, median peak 1.46x, net -5.5%. It's the bulk of the flow and loses money after costs.
- finding: DIP (n=18): 11.1% ran, 83.3% dumped, median peak 1.18x, net -20.4%. Even with the small sample this is the clearest result of the day, and it agrees with the lessons from the 22 real trades. Most dips kept falling.
- finding: Brain-passed (n=79): 36.7% ran, net -3.5%. Checklist-failed (n=112): 31.2% ran, net -7.5%. The brain passed on slightly better coins than the checklist blocked, but both groups lost after costs, so passing was right in aggregate. One known miss: Tesla Throne (6.3x) was a brain PASS. One coin is not a pattern.
- idea to test: Cost gate: logged est_round_trip_cost_pct ≤ 5% (or a matching pool liquidity floor). Check whether the lower-cost group keeps a similar ran rate. If it does, the break-even bar drops from about 42% to 36%. This is the most promising thing to test.
- idea to test: FINAL_STRETCH AND all checklist checks passed AND 5m volume ≥ $10k AND buy ratio ≥ 0.55. Only worth adopting if ran ≥ 45% with n ≥ 60 over the week, net of each coin's own cost.
- idea to test: DIP: turn it off by default. Test it only as DIP AND drawdown 40–60% AND 5m volume ≥ 1h average pace (flow ratio ≥ 1.0) AND buy ratio ≥ 0.55. Expect it to stay negative. If it does, retire the setup for good.
- idea to test: MIGRATED split by age: age < 1h vs 1–12h, same plan. The top-runner list hints at young coins, but the 'too new' skips argue against it. Let the week decide.
- idea to test: MIGRATED split by market cap: $30–70k vs $70k–$11M (the V1 floor vs the V6 floor). Safecoin (30.6k) and Poop (40k) ran from the low band. Check whether that holds or just reflects which coins happened to make the top list.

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
Not quiet, but the flow is thin and mostly fading. scan_movers has one real fresh flow, SCUM ($65k cap, $38k 5m, 67% buys, 0.4h old, +166% 1h), and most of the rest sits under $10k on the 5m. Four themes show up across several coins: (1) animal/pet riffs (ZEPE, POPDOG, POLYBEAR, Boom cat, wifmas, Pinu, PQC), mostly cooling at -74%, -92%, -91% and -42%; (2) quantum (QUANTONK, PQC), with 88% and 86% buy ratios but only $3.2k and $375 of 5m volume, which fits the crawler's post-quantum narrative but isn't money yet; (3) fresh absurd-name launches (insane, ELFONT) that spike and dump within the hour (-57%, -64%); (4) Trump-memecoin news, which the headlines describe as a declining narrative, with no Trump-named mover in the scan, so I'm not chasing it. The crawler's BOOM and wifmas numbers ($13k/$12.7k caps, $16-24k 5m) conflict with scan ($2k caps, zero 5m, -91%/-92%), so I'm treating its "live plays" as stale and not using them. Setups to research now, no entries: SCUM (it qualifies for the MIGRATED filter, but it's +166% in an hour, so it only counts as a pullback that holds above $10k 5m with buys above half); Pinu ($79k cap, -42% 1h, $7.3k 5m, a dip candidate only if volume rebuilds past $10k); QUANTONK ($105k cap, strong buy ratio, needs 5m back above $10k). Holder, dev and bundle checks run when each coin is researched, so their absence here is not a reason for a verdict.

## Moving most in its scans, last 30 min (1h volume)
- SCUM: $287,841 1h vol, $1,427 mcap, -98% 1h  
  CA `F72YwaKcrHrmB8QUhqYbHS7hFHMFeHnpq1sKtmBMpump`
- SI: $117,006 1h vol, $75,160 mcap, +207% 1h  
  CA `EvXoDfXUH7MPiry3N8GckdLowTPiXbTg8H654YSCpump`
- PMC: $83,989 1h vol, $663,578 mcap, +16% 1h  
  CA `GviMXQYgpdkTZJix1WDUxyhx8z8BoTMGfwWMis27pump`
- Pinu: $45,234 1h vol, $85,705 mcap, -15% 1h  
  CA `GocXFZi8bRbybVKwC6AwbDJFYba5e4XrN7Yeorbupump`
- RIZZMAS3: $36,240 1h vol, $14,593 mcap, +630% 1h  
  CA `8sBkmvNB2fxy3neMyFGTxwXLMxXaTDmLvyLVmVtypump`
