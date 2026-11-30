# Trencher live report

Updated 2026-11-30T06:27:13Z (paper trading, never real money)

- Equity: $74.23 (-25.8% vs $100 start)
- Closed trades: 22, 3 wins
- Fees paid: $14.78 (axiom $2.81, network $9.18, pool $2.66), plus $4.15 lost to slippage
- New trades: WATCH-ONLY (scans and decides, buys nothing)
- Brain: subscription, claude-haiku-5-5 for routine calls, claude-opus-5-5 for the daily review; 402 routine calls and 0 plan-limit hits in 48h
- Watch log: 67 coins being followed, 4605 filed, 0 would-buys (6h follow, sampled every 2 min)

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
- 06:26Z: 4 coins, 4 with pairs, 0 passed the market filters, 0 researched

## Coins it looked at, and why it passed
- 06:25Z Retard (FINAL_STRETCH, $23,967 mcap, $30,482 5m vol): PASS at conviction 3, PASS: chasing spike in a 19-copy "retard" field, 8 minutes old, no higher low. Blockers: chasing spike, too new, split crowd. Come back on a retrace (V1, V6, V13).  
  CA `4CwyVzRtVc1oVJvADFhDkgr947MPH4USrEeUT3UZpump`
- 06:20Z ANTS (DIP, $1,072,086 mcap, $5,007 5m vol): PASS at conviction 2, PASS: flow below pace (0.67x), sellers 3.4x buyers over the hour, and the Anthropic-IPO meme isn't on the radar. Bottom buy with no live catalyst. Farm-adjacent, not a trade. (V1, V6)  
  CA `ejrz94zR4A2ScS8LdvRaQih2xUxaE2ydreqUNKmpump`
- 06:05Z Miner (MIGRATED, $33,479 mcap, $11,519 5m vol): PASS at conviction 2, PASS: too new, not the leader of a 22-copy coal/miner field, and the first resistance is only 1.21x away. Blocker: "target too close." Passing. (V1, V6, V13)  
  CA `4MVguQ3RCrn3DVwkk1JMyXLd7jXNtCMKMV8LEmQjpump`
- 05:56Z STEADY (MIGRATED, $678,055 mcap, $9,581 5m vol): PASS at conviction 3, PASS: bottom buy with no catalyst, first target only 1.26x away, and 27 copies of the ticker. Steady is a thin launchpad story on a 2-day-old domain (V1, V6, V13).  
  CA `AvvXpCVph4PtJ5urfhetPkdZYh8o4uW7CawUA2MK8hFT`
- 05:54Z DUCK (MIGRATED, $144,316 mcap, $48,385 5m vol): PASS at conviction 3, PASS: no catalyst, 5m flow below pace and falling, and the entry sits far above the printed higher low. Mid-range falling knife in a 14-copy duck field (V1, V6, V13).  
  CA `7jx6yAoM1EpShvFTeS6YsVAq9Myr3LWGapQERQgHpump`
- 05:53Z NPC (MIGRATED, $50,375 mcap, $24,225 5m vol): PASS at conviction 3, PASS: NPC is the theme leader, but the entry is mid-range and the first resistance is only 1.26x away. Blockers: "mid-range", "target too close", "no catalyst" (V1, V6).  
  CA `F1oKTHQRzRmJY9RwbQysxYZTYteRc4mW8iAix43tpump`
- 05:35Z ANTS (DIP, $1,116,656 mcap, $11,385 5m vol): PASS at conviction 3, PASS: ANTS is clean on holders (top 10 1.9%, dev 0%, bundles 0%), but 5m flow is 9% buys (111 buys vs 1,160 sells). Sellers are leaving, not arriving. Blocker: "sellers in control." (V1, V6, V13)  
  CA `ejrz94zR4A2ScS8LdvRaQih2xUxaE2ydreqUNKmpump`
- 05:30Z q-chain (FINAL_STRETCH, $20,769 mcap, $5,649 5m vol): PASS at conviction 2, PASS — no live narrative (chain/quantum theme at 0.05x its hourly pace across 13 copies), 5m flow $5.6k under the $10k bar after a +27% spike, and the "L2" is a 7-hour-old site with no GitHub. Blocker: "dead story" + "chasing spike" + "LARP". (V1, V6, V13)  
  CA `5VwKnRsXesjS5qiDdmgZTJB6gsdxBTH5oPQ8eXdPpump`
- 05:23Z ALICE (FINAL_STRETCH, $21,619 mcap, $3,367 5m vol): PASS at conviction 2, PASS: ALICE is the leader of an 11-copy crude-joke field whose meta is fading, with $3.4k on the 5m and a saw-tooth chart. Blocker: fading narrative and thin flow (V1, V6, V13).  
  CA `93kWMeM85ZhUF7tnwMcdhUbmCiuxwgbeZ5n3ZTwypump`
- 05:14Z Coin (DIP, $61,070 mcap, $3,588 5m vol): REJECT, Dip with fading attention is a falling knife, not a dip (5m at 0.21x the hour's pace, under 0.6x)  
  CA `HWp3aPwBXECQVmhBNA1kZ7HJ5W8qhmDGYdfaduHLpump`

## What its skips did next (last 48h)
A skip "ran" if the coin reached the first target (1.5x) from the skip price before a 20% drop, "dumped" if the drop came first. Sampled every 10 min, followed 6h.
- too new / sniping: blocked 39, ran 3, dumped 35, flat 0, open 1 (saving losses: keep it)
  - ran: twizzy up to 1.53x  
    CA `5MMjWXUunevwcrrgRpoT1m9S6MFx4jVo335GaqWYpump`
  - ran: KarenBench up to 1.99x  
    CA `38F5qx3tSkwSxA4TSxbWZ4UkW1tAxiCvbXLYjdgHpump`
  - ran: Instagram  up to 1.55x  
    CA `6QLbK2hMLStw3JNCRUKEUyLqUFC5V2r6gMqSGcoopump`
- near the high / chasing: blocked 36, ran 7, dumped 27, flat 1, open 1 (saving losses: keep it)
  - ran: KarenBench up to 1.99x  
    CA `38F5qx3tSkwSxA4TSxbWZ4UkW1tAxiCvbXLYjdgHpump`
  - ran: ZEN up to 2.28x  
    CA `9MKiwpbgDFt8A6AByJ2s4QiokdtSGAeSSd17U5Mzpump`
  - ran: CAT up to 1.69x  
    CA `9DNMh8nuMLNdR8PhJs7f9nCbU9dL4W8NgYcgNYiCpump`
- flow below pace: blocked 33, ran 5, dumped 24, flat 2, open 2 (saving losses: keep it)
  - ran: SPSC up to 1.58x  
    CA `EjdrRG2si1FQ3Bme5g6WSYNHJDrsKUrbGB4Z5xaopump`
  - ran: John up to 1.61x  
    CA `EvN4RDyoqUTpCcrvz5QTAdHVqypgxV4MCR77Bfnjpump`
  - ran: NELSON up to 1.67x  
    CA `8o9YbJHdhhpJgyPoWDRZBqvJkKCiKZYuVkW6Qpccpump`
- top 10 over 25%: blocked 23, ran 5, dumped 15, flat 3, open 0 (saving losses: keep it)
  - ran: GROKSIE up to 1.56x  
    CA `5jjJWZfTTaZtG74zSpiEZbMBHNM2jieHEXM2UZvapump`
  - ran: offer up to 1.85x  
    CA `B4RqTTJu9beiXiZHVPmHQhQ24Vk5bdsG6q8pVgUvpump`
  - ran: Charm up to 1.74x  
    CA `EjRPomZvdVPkUvsy6yAVqKRBRhx9X5N5kVAex52j8u7j`
- falling knife / no higher low: blocked 18, ran 1, dumped 12, flat 3, open 2 (saving losses: keep it)
  - ran: SPSC up to 1.58x  
    CA `EjdrRG2si1FQ3Bme5g6WSYNHJDrsKUrbGB4Z5xaopump`
- other: blocked 15, ran 5, dumped 8, flat 1, open 1 (mixed)
  - ran: Bagwork up to 1.81x  
    CA `5qDeCs9MkTAhk6q76XvKrZgimoQdJowuSWbjSZKvpump`
  - ran: alidade up to 1.69x  
    CA `GMazirEF2qizHL3CfwvoLtVuodG66pX44AZRLDetpump`
  - ran: QUANT up to 2.45x  
    CA `7iTmo8wJZdUKqCixBhThWszTju98NNyyqaYBv5jbpump`
- falling knife (code): blocked 15, ran 5, dumped 10, flat 0, open 0 (saving losses: keep it)
  - ran: KarenBench up to 1.55x  
    CA `6wypr7QfYzmN3aQ7JnCXLgBWCQZDJ2uGGHuw3Kq7pump`
  - ran: Fortnite2 up to 1.61x  
    CA `Ht6NzHQ2fhsbV8DFBEGuQcWRoTroNcuLrhY8JdNU4wvw`
  - ran: Epstein up to 1.87x  
    CA `5TEXzcU9yJwctS2n8aLFLBKwE6dZp3M8SmiY6vd7pump`
- RugCheck danger: blocked 9, ran 3, dumped 6, flat 0, open 0 (saving losses: keep it)
  - ran: Snowball up to 1.56x  
    CA `9TKbd3VFaMSXsEAicD9JVQWpWwAoLi4fSgWmZL2cpump`
  - ran: Bedlington up to 1.61x  
    CA `6sZYmvbTzXyLe7jr2om3Vmo6UPryLmQUko1Hgj89pump`
  - ran: LINEAGTAVI up to 1.54x  
    CA `DsXq3uztUZ1xuEEWPW5MR4VuPkDGqkAvhSbNJ2Y2pump`
- thin 5m volume: blocked 9, ran 1, dumped 5, flat 1, open 2 (saving losses: keep it)
  - ran: offer up to 1.85x  
    CA `B4RqTTJu9beiXiZHVPmHQhQ24Vk5bdsG6q8pVgUvpump`
- crowd leaving / fading volume: blocked 7, ran 0, dumped 6, flat 0, open 1 (saving losses: keep it)

## Daily review (2026-11-29, claude-opus-5-5)
Nothing has a positive edge after costs yet. All 215 settled coins averaged -8.8% net on the simple plan, and costs averaged 9.6%. Before costs that is about +0.8%, which is a coin flip that the $10 fees then eat. The best bucket is FINAL_STRETCH: n=34, 38.2% ran, -3.3% net (about +6.7% before costs). That is one day and 34 coins. The standard error is around ±5 points, so it can't be told apart from zero or from the other setups. The second question has no answer, because the routine model made 0 would-buys in 24h. It said PASS on all 142 coins that reached it, so there are no picks to compare against the coins it passed on. Those 142 passes did slightly worse (-9.9% net) than the 71 coins the code checklist rejected (-5.9%), but the gap is inside the noise.
- finding: Costs are the problem, not picking. Round-trip cost was 9.6–10.0% in every setup. With a +50% target and a -20% stop, a win nets about +40% and a loss about -30%, so the break-even hit rate is about 43%. The observed 'ran' rate is 24.7% overall and 38.2% at best. A $10 position cannot clear that.
- finding: Costs are flat across setups (MIGRATED 9.6, DIP 9.5, FINAL_STRETCH 10.0). The bonding curve and the migrated pools should differ in depth, so the cost is probably mostly fixed fees per transaction, not slippage. If so, it falls roughly in proportion as the position gets bigger.
- finding: By setup: FINAL_STRETCH n=34, 38.2% ran, 26.5% hit 2x, median peak 1.58x, -3.3% net. MIGRATED n=145, 22.1% ran, 14.5% hit 2x, median peak 1.21x, -9.5% net. DIP n=36, 22.2% ran, 72.2% dumped (the worst rate), -11.0% net. DIP's median peak is 1.34x, so dips bounce a little and then die. That fits the falling-knife warning in the soul file.
- finding: By stage: checklist_failed n=71, 28.2% ran, 21.1% hit 2x, -5.9% net. brain_passed n=142, 23.2% ran, 14.8% hit 2x, -9.9% net. On this day neither the code filter nor the brain picked out better coins. The hard lines stay anyway, because they guard against rugs, which this sample barely captures.
- finding: The simple plan throws away the tail. 16.7% of coins hit 2x, and the top runners reached 10.3x, 8.6x, 7.9x, 5.5x and 4.8x, but each one counts as +50% at most. Most highs came late (105–361 minutes after logging). The Artcoin, SIS and GROKSIE runners were brain PASSes. Five runners out of 215 is a cherry-picked list, though, and proves nothing about a rule.
- idea to test: FS_CLEAN: setup == FINAL_STRETCH AND every checklist hard line passes AND 5m volume >= $10k. Judge it on the full week. It needs n >= 100 and a lower 90% confidence bound on net above 0 before it counts as an edge.
- idea to test: EXIT_TAIL: for coins that pass the checklist, compare the simple plan with this exit: stop at -20%, sell 50% at 2x, trail the rest 35% off its peak, close at 6h. Run it per setup. If highs arrive late, the 1.5x cap is the likely reason the sample is net negative.
- idea to test: DIP_GATE: setup == DIP AND drawdown from high between 40% and 60% AND 5m flow ratio (5m volume ÷ hourly pace) >= 1.0 AND buy ratio >= 0.55. Test whether any DIP subset nets above 0. If none does over the week, drop DIP.
- idea to test: YOUNG_MIGRATED: setup == MIGRATED AND age <= 0.5h AND market cap between $30k and $600k AND 5m volume >= $10k, measured over every coin that matches, not only the runners. The control group is MIGRATED with age over 0.5h.
- idea to test: CHASE_AUDIT: re-score the 'near the high / chasing' block with net_pct. If blocked coins net the same as similar coins that were let through, remove the block or loosen it to fire only when drawdown from high is under 10%.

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
Meta, from scan_movers: fresh pump.fun and pumpswap launches under 3 hours old with one-word joke names. Rising: animals and "ordinary" joke names, Rubber Duck (DUCK, $20k cap, +207% 1h, 57% buys), Normal People Coin (NPC, $10.5k cap, +263% 1h, $11.6k 5m) and Hakucoin (Haku, $11.7k cap, +251% 1h, $11.4k 5m, 61% buys). Fading: holiday and launchpad names, HOLDMAS (-93%, 33% buys), Peepleware (-73%) and Bear In Bear (-87%). The Trump dinner and TRUMP headlines are not in the trenches: no Trump-named coin is on the movers, so the news is noise here. The crawler's summary is wrong on several points: Horses, Dogetimus, PNC, ALICE and BRUH $72k are not in scan_movers, and "The last coin" is $61k cap with $3.6k 5m, not $9.2k. Setups to look at: "Ani is Back" (AIB, pumpswap, $710k cap, $142k 5m, 62% buys, +1869% 1h, 0.2h old) is the only coin clearing the volume and buyer bars, but it is parabolic and minutes old, so research holders and bundles before any probe. Haku clears the volume and buyer bars at a $12k cap, but it is a 42-minute-old bonding-curve launch; watch it. DUCK is the closest animal play and needs 5m volume above $10k with buyers holding. Not quiet, but no clean buy yet. Paper only, not financial advice.

## Moving most in its scans, last 30 min (1h volume)
- AIB: $126,394 1h vol, $2,125 mcap, -100% 1h  
  CA `bniSmZQNKoeN37tsEz7XEwywqDohrHToAdnr8xKpump`
- ANTS: $89,008 1h vol, $1,052,905 mcap, +9% 1h  
  CA `ejrz94zR4A2ScS8LdvRaQih2xUxaE2ydreqUNKmpump`
- CEJAS: $66,406 1h vol, $4,044 mcap, +59% 1h  
  CA `Acr3vAWdqoQTCJv5QrtfsopQTcD56rAhGaLcBEKrpump`
- Coin: $58,783 1h vol, $7,640 mcap, -87% 1h  
  CA `HWp3aPwBXECQVmhBNA1kZ7HJ5W8qhmDGYdfaduHLpump`
- Retard: $50,845 1h vol, $24,578 mcap, +590% 1h  
  CA `4CwyVzRtVc1oVJvADFhDkgr947MPH4USrEeUT3UZpump`
