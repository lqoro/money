# Trencher live report

Updated 2026-12-17T11:18:25Z (paper trading, never real money)

- Equity: $74.23 (-25.8% vs $100 start)
- Closed trades: 22, 3 wins
- Fees paid: $14.78 (axiom $2.81, network $9.18, pool $2.66), plus $4.15 lost to slippage
- New trades: WATCH-ONLY (scans and decides, buys nothing)
- Brain: subscription, claude-haiku-5-5 for routine calls, claude-opus-5-5 for the daily review; 219 routine calls and 0 plan-limit hits in 48h
- Watch log: 38 coins being followed, 3265 filed, 0 would-buys (6h follow, sampled every 2 min)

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
- 11:17Z: 13 coins, 13 with pairs, 0 passed the market filters, 0 researched

## Coins it looked at, and why it passed
- 11:12Z AI (MIGRATED, $257,603 mcap, $6,291 5m vol): PASS at conviction 3, PASS: flow below pace (5m at 0.67x the hourly average), SI is the theme leader and not AI, and no breakout. The name-theme is thin and the dossier site is down. (V1, V6)  
  CA `JCwU6tRgm6YYjATGKmqv8q3XxTkBTs5cMUzaqoZnpump`
- 11:11Z ALPHA (MIGRATED, $35,779 mcap, $2,153 5m vol): PASS at conviction 2, PASS: peak never cleared $70k (69.6k), 5m flow is an 8x-pace spike on $2.2k with sellers ahead 24 to 16, and the project site doesn't show this CA. Blocker: "chasing spike" plus "never proved". (V1, V3, V6)  
  CA `FBwrG2WKqZXvULrJSxyaNVe1aaXRowVJMAnRgmrea1fa`
- 11:09Z Binu (MIGRATED, $106,261 mcap, $31,852 5m vol): PASS at conviction 3, PASS. Binu is 38 minutes past migration, still 11% off a 119k spike, and 69% above its last printed higher low. Too new and mid-range. (V1, V6)  
  CA `2n88o8Wzzw3csDAxvm7vAu2e2dANoAAyUeZZoiLepump`
- 11:08Z SI (MIGRATED, $69,568 mcap, $14,665 5m vol): PASS at conviction 2, PASS: down 75% off the $281k peak, last 5m candle -41% with no printed higher low, and the Christmas theme is fading. Falling knife (V1, V6).  
  CA `5oyBbwGkf87qaQSNG45VetPkpLNJNTS7QxnJjoZ7pump`
- 11:02Z ASSTRA (DIP, $366,281 mcap, $2,777 5m vol): REJECT, Dip with fading attention is a falling knife, not a dip (5m at 0.33x the hour's pace, under 0.6x)  
  CA `9XoRJNkmc5zQ1BvZdQU8jMTj2UA6uYJmH728AYTopump`
- 10:31Z ADM (DIP, $35,960 mcap, $2,176 5m vol): REJECT, Dip with fading attention is a falling knife, not a dip (5m at 0.26x the hour's pace, under 0.6x)  
  CA `8yRF4gqzeL4EoDEBW8WgVABLKs66fNbncPEnHJPzADM`
- 10:26Z AI (MIGRATED, $204,533 mcap, $5,831 5m vol): PASS at conviction 3, PASS: flow below pace (0.39x), no printed higher low, theme at 0.39x of its hourly pace and no catalyst. Blockers: "flow below pace" and "no higher low". Wait. (V1, V6)  
  CA `JCwU6tRgm6YYjATGKmqv8q3XxTkBTs5cMUzaqoZnpump`
- 10:23Z Binu (FINAL_STRETCH, $15,649 mcap, $10,903 5m vol): REJECT, Top 10 hold 25.8% ex-pool (>25%) (V13)  
  CA `2n88o8Wzzw3csDAxvm7vAu2e2dANoAAyUeZZoiLepump`
- 10:22Z SI (MIGRATED, $203,186 mcap, $2,876 5m vol): PASS at conviction 3, PASS: flow below pace, 5m volume $2.9k on a 15-copy "Inu" vamp field, theme fading. Blocker: "flow below pace" (V1, V6).  
  CA `5oyBbwGkf87qaQSNG45VetPkpLNJNTS7QxnJjoZ7pump`
- 10:16Z ASSTRA (MIGRATED, $716,435 mcap, $2,865 5m vol): REJECT, LP only 59% burned/locked (V2, V3, V6)  
  CA `9XoRJNkmc5zQ1BvZdQU8jMTj2UA6uYJmH728AYTopump`

## What its skips did next (last 48h)
A skip "ran" if the coin reached the first target (1.5x) from the skip price before a 20% drop, "dumped" if the drop came first. Sampled every 10 min, followed 6h.
- top 10 over 25%: blocked 41, ran 3, dumped 35, flat 1, open 2 (saving losses: keep it)
  - ran: TWOX up to 2.29x  
    CA `y85yLcKLJZZbCWbCmKTJh6AGzLkt9KNeP6xwEvQpump`
  - ran: DEADMANROLIN up to 1.84x  
    CA `74rkaHLpErF19tC17LJ8JtVJn9gnRomaPHw6DEuwpump`
  - ran: UP up to 1.54x  
    CA `8nVNRa6kuadimSniA6xuyBJTvmeP1dQw2Ke6Gg3wpump`
- RugCheck danger: blocked 22, ran 5, dumped 16, flat 1, open 0 (saving losses: keep it)
  - ran: PUMPC up to 1.52x  
    CA `tBCWSK2tXFbCAhXTRFMG5sBdmb4XPVBe8AdSSWpumpc`
  - ran: ISO up to 1.66x  
    CA `isouatHtvGjStvKwcXfDdveDsFvBD1JpYh3DzQGGnKc`
  - ran: ASSTRA up to 2.05x  
    CA `7Z1rLv1HX9eW4GAXSaCdiBjXeBDSKm97WgEFj3Typump`
- flow below pace: blocked 21, ran 3, dumped 16, flat 1, open 1 (saving losses: keep it)
  - ran: CIA up to 1.88x  
    CA `HkkuEcYRReuqqkcSgPaz5f6RCn66qo68fqThAwwfpump`
  - ran: PARTY up to 1.75x  
    CA `5T9YnDW64hib7tHBagDSZzW1EALswEX2qpG2d9GHpump`
  - ran: AI up to 2.05x  
    CA `EJoG4mp1UFo5aaiuuW8Y9MVHgNYbPReqd7fUanNZpump`
- near the high / chasing: blocked 21, ran 4, dumped 14, flat 2, open 1 (saving losses: keep it)
  - ran: Matrioshka up to 3.07x  
    CA `9HPjA1uhgKdtGet6DRQaKX7LRNGRKpTEH7M9bcNEpump`
  - ran: MOTION up to 1.88x  
    CA `4MK5fnyijNkPhWPgPzjz1qYnuUtcuN1TgdfLePT1pump`
  - ran: AI up to 2.05x  
    CA `EJoG4mp1UFo5aaiuuW8Y9MVHgNYbPReqd7fUanNZpump`
- falling knife (code): blocked 20, ran 3, dumped 16, flat 0, open 1 (saving losses: keep it)
  - ran: ISO up to 1.66x  
    CA `isouatHtvGjStvKwcXfDdveDsFvBD1JpYh3DzQGGnKc`
  - ran: DEGO up to 1.5x  
    CA `DGNHqQS2buSPcNzZDhDkzUfpMe6syWzb8hrjv9yJqUQc`
  - ran: HandsOn up to 1.89x  
    CA `H5kV1L18LbAZM1PhkfGaviUS32DLYnKxchbc6dCZfHwY`
- brain paced: blocked 16, ran 2, dumped 14, flat 0, open 0 (saving losses: keep it)
  - ran: spinn up to 1.8x  
    CA `88t67PJQnzZRLCLWBSs4MBpFytHGV4kv4HbVyHU2SoSC`
  - ran: NEMO up to 2.44x  
    CA `7xSQMmiwgeAVLp8QnTssr8voa1hSriAAq8UBTr5hpump`
- thin 5m volume: blocked 15, ran 1, dumped 12, flat 2, open 0 (saving losses: keep it)
  - ran: DEGO up to 1.5x  
    CA `DGNHqQS2buSPcNzZDhDkzUfpMe6syWzb8hrjv9yJqUQc`
- too new / sniping: blocked 15, ran 1, dumped 14, flat 0, open 0 (saving losses: keep it)
  - ran: LLM up to 2.18x  
    CA `EMEbUKFjJbnUifZJQEXkaRqrTd7cbwgocniMX5VPpump`
- other: blocked 14, ran 4, dumped 9, flat 1, open 0 (saving losses: keep it)
  - ran: ORBIT up to 2.2x  
    CA `CeiRGoyAim3QTDctJyTEMxxXWQ6rE3JjQ9YwYVCTpump`
  - ran: ORDERS up to 2.03x  
    CA `4NotR4KQN8c3XsQxQ5L9tmvjkWFskgD8b8TsmkoRDeRs`
  - ran: MOSAIC up to 1.71x  
    CA `Cd6Df1bsx7pF2YASZvefVQeWv4Q2VWxYcAnKAuJnpump`
- bundles over the line: blocked 9, ran 4, dumped 4, flat 1, open 0 (mixed)
  - ran: VADER up to 1.58x  
    CA `GBZLDDZdLuHyaUoZkKfHgmtZ48WLbCMd2zPYQei8pump`
  - ran: ∅ up to 1.53x  
    CA `GWMNRrVvApffoz4uao3sykWKaaTiugvYX9aGinFSpump`
  - ran: Achi up to 1.53x  
    CA `7vyEg5W8vQhk9fnu6TzXvTfmSncfdiWKjVWFxB4Fpump`

## Daily review (2026-12-16, claude-opus-5-5)
Nothing has a positive after-cost edge. All 198 settled coins averaged -10.0% net on the simple plan. Estimated round-trip cost averaged 9.3%, so the pre-cost result was about -0.7%. In other words, there is no edge even before fees, and costs only make it worse. Every setup was negative: MIGRATED -9.3% (n=145), DIP -9.3% (n=22), FINAL_STRETCH -13.6% (n=31). Roughly, the overall mean has a 95% interval of about -14% to -6%, so I'm fairly confident the population as a whole loses. The subsets of 22–31 are too small to read anything into, and duplicate contract addresses mean the real sample is smaller than it looks. The routine model made zero would-buys in 24h (214 brain calls in 48h), so we can't compare its picks with anything. The 66 coins it researched and passed on did the same as the 132 that failed the checklist: 25.8% vs 26.5% ran, -10.6% vs -9.7% net. Right now neither the checklist nor the brain separates winners from losers on this metric.
- finding: Overall (n=198): 26.3% hit 1.5x, 68.7% hit -20%, median peak 1.3x, avg net -10.0%, avg cost 9.3%. With a +50%/-20% exit and 9.3% cost, break-even needs roughly a 42% hit rate. We're at 26%, so the gap is structural, not noise.
- finding: Costs are the main problem. At a $10 clip, 9.3% round trip is bigger than the entire pre-cost result. This matches the 22 live paper trades, where $18.83 of the $25.79 loss was fees and slippage.
- finding: Setup makes no meaningful difference: MIGRATED 26.9% ran / -9.3% (n=145), DIP 27.3% / -9.3% (n=22), FINAL_STRETCH 22.6% / -13.6% (n=31, 77.4% dumped, the worst). FINAL_STRETCH is weakest, but with n=31 that's suggestive at best.
- finding: Brain value-add looks like zero. brain_passed (n=66) ran 25.8%, dumped 72.7%, net -10.6%. checklist_failed (n=132) ran 26.5%, dumped 66.7%, net -9.7%. The brain-reviewed group had a slightly higher median peak (1.38x vs 1.30x) but more dumps. The brain did PASS on the two biggest runners (Achi FINAL_STRETCH 76.8x, BitBalls 9.7x). That's two anecdotes, not a pattern.
- finding: Coins that run tend to keep running: 21.7% hit 2x vs 26.3% hit 1.5x, so about 82% of coins that reached 1.5x also reached 2x (the ordering against the stop isn't confirmed). The fixed 1.5x exit may leave money on the table. Even in the most optimistic case a 2x target is about +6% before costs, which works out to about -3% after.
- idea to test: Cost gate: only count coins whose estimated round-trip cost is ≤4% (avg_cost_pct per coin, i.e. pool liquidity). Re-run the net for that subset. If no subset has cost low enough to make the ~0% pre-cost result positive, nothing else here matters.
- idea to test: Exit variant, same entries: sell half at 1.5x and trail the rest with a 30% trailing stop from peak, vs. a flat 2x target with a -20% stop. Order target and stop by actual sample sequence. Compare net after costs. Pick the exit before you pick a filter, to avoid overfitting two things at once.
- idea to test: setup==MIGRATED AND 70k ≤ mcap ≤ 11M AND age ≥ 0.5h AND 5m volume ≥ 10k AND checklist pass. This is the V6 recon band. Compare its ran% and net against all MIGRATED (n=145 baseline, -9.3%).
- idea to test: Flow filter: buy ratio ≥ 0.6 AND flow ratio (5m vol / hourly pace) ≥ 1.0 at log time, vs. the complement. Volume holding up is the thesis. Test whether it separates outcomes at all.
- idea to test: DIP band split: drawdown 40–55% vs 55–75% from recent high, each also requiring 5m volume ≥ 50% of hourly pace. n=22 per day means you need the full week before reading this.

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
Not quiet, but thin. AI ($167k 1h), Santa Inu ($136k 1h) and ADM ($101k 1h) have real hourly flow, but only Binu clears the $10k 5-minute bar, and it's a 12-minute-old pump.fun launch at $15k mcap, which is New Pairs territory we don't trade (PASS on Binu). Four themes show up across several coins: (1) Inu/animal names (Anthropic Inu, Santa Inu, Grinch Inu, Binu), where only the brand-new Binu is rising; (2) an AI-name pair (AI, ASSTRA) holding 57-67% buys on $3-6k of 5m flow, not dumping hard; (3) a Christmas theme (Santa Inu -20% 1h, Grinch Inu at $273 on 5m) that's fading as the holiday passes, the late-meta pattern V5 warns about; (4) tiny short-name and viral-phrase launches (ORDOK, ALPHA, WEE, 1nu, PS2FEEL, SWARM) that are mostly dead on 5m. Setups to research: AI, if its 5m reaches $10k with buyers holding; and ASSTRA, but it's only -5% 1h and not a DIP yet (it needs a 40-50% pullback from peak). The crawler's ORDOK and TOYS numbers don't match the scan, so I'm using the scan. The Trump dinner headlines aren't in these movers, so I'm ignoring them. Paper only, not advice.

## Moving most in its scans, last 30 min (1h volume)
- Binu: $192,159 1h vol, $100,833 mcap, +325% 1h  
  CA `2n88o8Wzzw3csDAxvm7vAu2e2dANoAAyUeZZoiLepump`
- AI: $111,344 1h vol, $260,695 mcap, +15% 1h  
  CA `JCwU6tRgm6YYjATGKmqv8q3XxTkBTs5cMUzaqoZnpump`
- ASSTRA: $110,131 1h vol, $422,058 mcap, -45% 1h  
  CA `9XoRJNkmc5zQ1BvZdQU8jMTj2UA6uYJmH728AYTopump`
- SI: $83,735 1h vol, $69,568 mcap, -27% 1h  
  CA `5oyBbwGkf87qaQSNG45VetPkpLNJNTS7QxnJjoZ7pump`
- Snowball: $51,487 1h vol, $10,530 mcap, +68% 1h  
  CA `5wmwzrNA59FY2nmQ5XjJ6ALDS6TbSakEVegK9kLspump`
