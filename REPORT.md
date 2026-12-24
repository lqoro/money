# Trencher live report

Updated 2026-12-24T09:44:54Z (paper trading, never real money)

- Equity: $74.23 (-25.8% vs $100 start)
- Closed trades: 22, 3 wins
- Fees paid: $14.78 (axiom $2.81, network $9.18, pool $2.66), plus $4.15 lost to slippage
- New trades: WATCH-ONLY (scans and decides, buys nothing)
- Brain: subscription, claude-haiku-5-5 for routine calls, claude-opus-5-5 for the daily review; 271 routine calls and 0 plan-limit hits in 48h
- Watch log: 46 coins being followed, 3170 filed, 0 would-buys (6h follow, sampled every 2 min)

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
- 09:44Z: 2 coins, 2 with pairs, 0 passed the market filters, 0 researched

## Coins it looked at, and why it passed
- 09:31Z NICHOLAS (FINAL_STRETCH, $13,337 mcap, $2,586 5m vol): PASS at conviction 2, PASS — 5m flow at 0.51x its hourly pace and the Christmas theme at 0.05x, with two bigger same-ticker coins splitting the crowd. A holiday coin on a fading holiday. (V1, V6)  
  CA `Cy5LN1GxraWVjVM9f43no4XVu31wdokJFCbbJtFFpump`
- 09:30Z frank (FINAL_STRETCH, $15,799 mcap, $3,058 5m vol): PASS at conviction 3, PASS: chasing a +44% 5m spike at 5.5x hourly pace on a 0.1-day-old AI-claim meme with 25 copies of the ticker and top 10 at 22%. Wait for the retrace and a higher low (V1, V6, V13).  
  CA `9Gb8tT6vGNUZ6q7oeUS9XnnRe5XwXLKFBhnE6d5kc8FD`
- 09:23Z SA (MIGRATED, $42,825 mcap, $4,882 5m vol): PASS at conviction 2, PASS: Super Ant is 75% off its $174k peak with 5m flow at 0.61x pace, no printed higher low, and it isn't the leader of its 7-copy ant field. Falling knife (V1, V6, V13).  
  CA `JB73qUVGVZ8EFbEnvAMp5ypfBDSPxrBFR4jRob7BJGqC`
- 09:17Z ZECT (MIGRATED, $99,169 mcap, $27,738 5m vol): REJECT, Top 10 hold 27.5% ex-pool (>25%) (V13)  
  CA `699K4kfFvvbn3yFgEt8UgXLBRrvqT2udut1JLCcKpump`
- 09:16Z GOAT (DIP, $55,117 mcap, $7,555 5m vol): REJECT, Dip with fading attention is a falling knife, not a dip (5m at 0.31x the hour's pace, under 0.6x)  
  CA `6bctRewKLjwwx8GqeRB1iywLgQz2HZGVjKKMNouZpump`
- 09:05Z bruh (FINAL_STRETCH, $15,014 mcap, $25,664 5m vol): PASS at conviction 2, PASS — 15 coins share the ticker "bruh", one bundle cluster holds 4.8%, and the dossier says it isn't the theme's volume leader. Split crowd, no story behind it (V1, V3, V13).  
  CA `bruhr4F8NNjXR8ehMqcSc5zgYFhHjTB9E6coi8A2JiC`
- 08:50Z KIN (FINAL_STRETCH, $19,422 mcap, $30,662 5m vol): PASS at conviction 2, PASS: chasing a +380% five-minute spike in an 8-copy Bloodkin field, with no catalyst and a 7-minute-old pre-migration launch. Blocker: chasing spike / split crowd (V1, V3, V6).  
  CA `47SWa8BPQBtokRuQNNy3innErT3PVmCYBG8Xuy1vpump`
- 08:41Z EVE (MIGRATED, $33,692 mcap, $46,565 5m vol): PASS at conviction 2, PASS: a 5-minute-old pump.fun-style copy in a 12-copy "eve" field, with one linked bundle cluster holding 13.7% and a +29% spike candle. Blockers: too new, split crowd, chasing spike, target too close. (V1, V3, V6)  
  CA `EVEjohr6dETgEss7FMrmvWqCZAD7W3QwBbrf1u9yWdZy`
- 08:38Z SA (DIP, $92,496 mcap, $15,231 5m vol): PASS at conviction 2, PASS: Super Ant is a -47% fade 24 minutes off a spike, with no printed higher low, no catalyst, and a generic "ant" story split six ways. Blocker: no catalyst. (V1, V6, V13)  
  CA `JB73qUVGVZ8EFbEnvAMp5ypfBDSPxrBFR4jRob7BJGqC`
- 08:33Z curveball (DIP, $35,818 mcap, $3,067 5m vol): REJECT, Dip with fading attention is a falling knife, not a dip (5m at 0.19x the hour's pace, under 0.6x)  
  CA `8SzsT917wK2AYYCNnymhAWTEu2UC4Cvrm9zohajipump`

## What its skips did next (last 48h)
A skip "ran" if the coin reached the first target (1.5x) from the skip price before a 20% drop, "dumped" if the drop came first. Sampled every 10 min, followed 6h.
- top 10 over 25%: blocked 55, ran 8, dumped 44, flat 3, open 0 (saving losses: keep it)
  - ran: GENESIS up to 1.71x  
    CA `BANFfoQ4ByZx4gg6UxDECq4TU6QEFkgVtMYQZ2sPboot`
  - ran: MONA up to 1.58x  
    CA `2RvAgfPhjdj5UB4ogGpJjae5HWRs5gDV2XaDdmmDpump`
  - ran: LUG up to 1.51x  
    CA `2k8vHoj9Es3mGPbQPGo6PScupuLQ5B8mPQoLxxbApump`
- RugCheck danger: blocked 36, ran 9, dumped 25, flat 2, open 0 (saving losses: keep it)
  - ran: RTM up to 2.64x  
    CA `78uJReTMLsY41kmn3iAsdQHy8An7WnvqWtZLjyMppump`
  - ran: SSI up to 2.27x  
    CA `DFoGvUJAFX2mLo1Af2E4yGH3UkPMtGQ3qjWMBFAxpump`
  - ran: Fartmas up to 1.54x  
    CA `BFa5vaBZVYFAmozv4bCBVZUX3GMXahTNG3aaQT79pump`
- flow below pace: blocked 34, ran 6, dumped 26, flat 1, open 1 (saving losses: keep it)
  - ran: Grinch up to 1.57x  
    CA `FmfvfVzs34gWQgCQ2w4qdP8ZBX9JvS3fPFJawJJJ6Ler`
  - ran: dih up to 2.2x  
    CA `B1xp3Ymh1HuHNwHB7R5p6k8tH7an5fMLbgVQKZrjmPsU`
  - ran: ZOLC up to 2.13x  
    CA `9kKg62fQUWWki7ZWEMHvuepFUzHmLtd1VXjGuV16pump`
- too new / sniping: blocked 33, ran 4, dumped 29, flat 0, open 0 (saving losses: keep it)
  - ran: WNFT up to 1.99x  
    CA `3keZZF8saAmZGijh18n45kzTxk8BhhsoG2dV3wn6wNFT`
  - ran: PEPINA up to 2.77x  
    CA `HwpJsTbqmqhYEbXYjd5MuovGkwKhn3bgGKZev39Wpump`
  - ran: Life up to 1.61x  
    CA `hEAJSHWd7vXguqCodM1LahTqakZyGLma7ouvZwWpump`
- near the high / chasing: blocked 28, ran 4, dumped 23, flat 1, open 0 (saving losses: keep it)
  - ran: BREED up to 1.61x  
    CA `CMc7YYT1hLreuSAbkZtLNHp6M5bunXsZxiZ5vM6qpump`
  - ran: Gryphain up to 1.63x  
    CA `Gryphainr6joFxhFcTY2xzT3kXsa7TXifY7z5JtV114W`
  - ran: ZOLC up to 2.13x  
    CA `9kKg62fQUWWki7ZWEMHvuepFUzHmLtd1VXjGuV16pump`
- falling knife (code): blocked 25, ran 2, dumped 22, flat 0, open 1 (saving losses: keep it)
  - ran: MUNARA up to 1.94x  
    CA `6TgoFJeHY1ATAh1ZJPa5AGYBnJqJj22Vecra9g6hpump`
  - ran: KolMas up to 1.87x  
    CA `3hZDcUFZLUUj6wyUmharAmySu5X7NhhXdddbCXvdpump`
- bundles over the line: blocked 13, ran 2, dumped 8, flat 3, open 0 (saving losses: keep it)
  - ran: Shoggoth up to 2.14x  
    CA `2SdS1R8DnK3DFeSWNubNyhotyyK4K6LfhsLZ7uQ3pump`
  - ran: JYNX up to 1.6x  
    CA `23Hgu9qrgp9F7RVEmedgZvd43RApjWMKjEP3wEG5pump`
- falling knife / no higher low: blocked 13, ran 2, dumped 10, flat 1, open 0 (saving losses: keep it)
  - ran: ZEPE up to 1.64x  
    CA `AN9ueLD6PrfSH7XmREs27kqU9WY6hgxZjXe7Ybnzpump`
  - ran: zSDOGE up to 1.58x  
    CA `tbPW8K3kE7KLEqgysmEWLDsG7SWqK5DBnSNjTvzpump`
- thin 5m volume: blocked 12, ran 2, dumped 9, flat 1, open 0 (saving losses: keep it)
  - ran: $PASS up to 1.5x  
    CA `8Y2x8vgv9qvqN3qPSw2cLxF8mtQGhw3zWtq68xmxpump`
  - ran: Ladder up to 1.6x  
    CA `4MXBHE2wsq96Yb8AWfTALkBnj61SrU69dKJQFNm5pump`
- dev share over 1%: blocked 10, ran 1, dumped 9, flat 0, open 0 (saving losses: keep it)
  - ran: Ball up to 1.67x  
    CA `3U3iUYmSwStDGDEMDmyE8K7BDzNqFCeujJmnFQobpump`

## Daily review (2026-12-23, claude-opus-5-5)
Nothing has a positive edge after costs yet. Across 230 settled coins the simple 1.5x/-20% plan made about +0.5% before costs and -8.7% after them, so the average 9.2% round-trip cost on a $10 buy eats everything. FINAL_STRETCH is the only setup close to break-even: +7.5% before costs, -2.1% after, n=28. To clear costs the plan needs about 42% of coins to hit 1.5x before -20%. FINAL_STRETCH got 39%, and with 28 coins the 95% range is roughly 21–58%, so this is noise until the full week (deduped by contract) says otherwise. The routine model made 0 would-buys out of 105 coins it reviewed, so its buy calls can't be compared with its passes. The coins it passed did a bit better than the checklist rejects (32.4% vs 24.0% ran, -6.4% vs -10.6% net), but that gap isn't significant (z≈1.4), and passing all of them was the right call at these costs.
- finding: Costs decide this. All 230: 27.8% ran, 67.8% dumped, avg net -8.7%, avg cost 9.2%, so about +0.5% before costs. The plan's math (0.278×50 − 0.678×20 ≈ +0.3%) confirms there's no gross edge across the whole set, so no picking rule can survive a 9% round trip unless it lifts the 1.5x-hit rate above about 42%.
- finding: FINAL_STRETCH, n=28: 39.3% ran, 60.7% dumped, median peak 1.44x, net -2.1% (+7.5% before costs, cost 9.6%). Best setup, but the sample is tiny and still below break-even.
- finding: MIGRATED, n=171: 28.7% ran, net -8.8%, about +0.4% before costs. This is the bulk of the flow and shows nothing.
- finding: DIP, n=31: 12.9% ran, 9.7% hit 2x, median peak 1.14x, net -14.1%, about -5% even before costs. It's the only setup that loses before fees. Dips as currently defined look like falling knives, not attention that's still there.
- finding: By stage: checklist_failed n=125 (24.0% ran, 23.2% hit 2x, net -10.6%) vs brain-reviewed-and-passed n=105 (32.4% ran, 16.2% hit 2x, net -6.4%). The checklist sorts coins a little. The fat tails (2x+) sit in the rejected group, which hints that tail-runners carry structural red flags. Not significant either way.
- idea to test: Cost gate first: only count coins where the estimated round-trip cost for the planned size is ≤5% (equivalently, pool liquidity above a set level). Check whether the gross edge holds in deeper pools, since cost is the single biggest drag (9.2% average).
- idea to test: FINAL_STRETCH core: setup=FINAL_STRETCH AND checklist passed AND 5m volume ≥ $10k AND buy ratio ≥ 0.55 AND flow ratio (5m vs 1h pace) ≥ 1.0. Count each contract once and require >42% of coins hitting 1.5x before -20%, or net > 0 at real cost, before trusting it.
- idea to test: Suspend DIP unless drawdown from the recent high is 40–55% AND flow ratio ≥ 1.0 AND buy ratio ≥ 0.55 AND peak mcap ≥ $70k. Compare against the current DIP baseline (-14.1% net, -5% before costs); if the filtered group is still negative before costs, drop DIP entirely.
- idea to test: MIGRATED split by age and mcap: age ≤1h vs 1–12h, crossed with mcap $30–70k vs $70k–11M (V1 vs V6 ranges). The runners lean young, but so do the 'too new' blocks (3/22 ran), so test both buckets and don't assume.
- idea to test: Exit-plan variants on the same entries using the full 6h price path: (a) 1.5x/-20% (current), (b) sell initials at 2x, trailing stop on the rest, -30% hard stop, (c) -20% stop plus a 45-min time stop. Score by net $ per trade after costs, not by win rate.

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
Meta right now is animal and mascot names plus pumpswap and pump.fun launches under about 3 hours old. Holiday is mixed: Christmas Miracle Lamb is up 370% in 1h on only $2.6k 5m, but the crawler's holiday coins are dead. The news (Trump, Decrypt, Blockworks) isn't showing up in trench flow. Rising with real money: GOAT ($55k cap, $7.6k 5m, 59% buys, 0.9h old, +98% 1h), ZECT ($91k cap, $33k 5m, 54% buys, 0.2h old, +93% 1h, tied to the ZEC chatter) and Frank the Polar Bear ($16k cap, $3k 5m, 74% buys). Fading: Super Ant -58%, Bloodkin -55%, OG -58% and EVE -86% with 14% buys. The crawler's KEKIUS setup doesn't match scan_movers (-99% 1h, zero 5m volume, $1.4k cap), so I dropped it; it also had GOAT at 6 minutes old, but the scan says 0.9h. Setups to research: ZECT as a MIGRATED probe at conviction 5, entering only on a 5m pullback that holds volume, with the stop below that pullback low; GOAT on watch for the same kind of pullback; Frank and the Lamb are under the $10k 5m bar, so watch only. Holder, dev and bundle checks still run on each before any entry. Paper only, not financial advice.

## Moving most in its scans, last 30 min (1h volume)
- GOAT: $294,335 1h vol, $55,117 mcap, +98% 1h  
  CA `6bctRewKLjwwx8GqeRB1iywLgQz2HZGVjKKMNouZpump`
- KEKIUS: $241,539 1h vol, $1,451 mcap, -99% 1h  
  CA `3NB4NWyVC3zDyQzGmDeBWnwY4hZ9vLH6eUwcy3urpump`
- ZECT: $108,603 1h vol, $91,399 mcap, +93% 1h  
  CA `699K4kfFvvbn3yFgEt8UgXLBRrvqT2udut1JLCcKpump`
- SA: $96,491 1h vol, $42,145 mcap, -58% 1h  
  CA `JB73qUVGVZ8EFbEnvAMp5ypfBDSPxrBFR4jRob7BJGqC`
- EVE: $75,574 1h vol, $2,568 mcap, -86% 1h  
  CA `EVEjohr6dETgEss7FMrmvWqCZAD7W3QwBbrf1u9yWdZy`
