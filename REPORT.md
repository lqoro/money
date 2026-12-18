# Trencher live report

Updated 2026-12-18T14:07:09Z (paper trading, never real money)

- Equity: $74.23 (-25.8% vs $100 start)
- Closed trades: 22, 3 wins
- Fees paid: $14.78 (axiom $2.81, network $9.18, pool $2.66), plus $4.15 lost to slippage
- New trades: WATCH-ONLY (scans and decides, buys nothing)
- Brain: subscription, claude-haiku-5-5 for routine calls, claude-opus-5-5 for the daily review; 185 routine calls and 0 plan-limit hits in 48h
- Watch log: 25 coins being followed, 3187 filed, 0 would-buys (6h follow, sampled every 2 min)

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
- 14:06Z: 10 coins, 9 with pairs, 1 passed the market filters, 1 researched

## Coins it looked at, and why it passed
- 14:06Z SLUSH (MIGRATED, $783,122 mcap, $2,366 5m vol): PASS at conviction 3, PASS. Old MIGRATED coin, down 27% and still falling, with 5m flow below pace and no printed higher low. Blocker: "flow below pace" and "no higher low" (V1, V6).  
  CA `HPitGrdotHxv5jqqtDirEGhXJKiM1Tyw8zWNa8Apump`
- 13:55Z gitworth (MIGRATED, $57,995 mcap, $48,479 5m vol): PASS at conviction 3, PASS: chasing spike. 5m is up 50% and printing 7x hourly pace, and there's no printed higher low under a price 3.5x above the hour's low. Name-only GitHub tool with no repo (V1, V13).  
  CA `DAgjw1fWCZCgoXm8Y6nRj7Xzo32jBwmihg9WBALzpump`
- 13:40Z Ah-Dai (DIP, $56,559 mcap, $3,048 5m vol): REJECT, Bundles: 5 linked wallet cluster(s) hold 22.5% of supply (>20%) (V17)  
  CA `Ck9GN2bVMaXUHYo7tXFsPYt6YqW7ceJ1XBT1E6WFpump`
- 13:37Z RELAY (FINAL_STRETCH, $19,177 mcap, $11,916 5m vol): REJECT, Dev holds 1.3% (>1%) (V13, V17)  
  CA `A44LesBhEetzeGovSxV7rYCSg2Q9qdNgrqv8N6UGpump`
- 13:36Z BALL (MIGRATED, $102,413 mcap, $20,689 5m vol): REJECT, Top 10 hold 25.4% ex-pool (>25%) (V13)  
  CA `3mpLFcLx7dbr7KtffUsjTeqSZnjiQp176jyNr3MDpump`
- 13:31Z HALO (MIGRATED, $42,289 mcap, $6,436 5m vol): PASS at conviction 2, PASS: HALO spiked to $170k, dumped 75%, and has no printed higher low, no live theme, and a 0.4-day-old LARP site. Blocker: "no higher low" plus "dead story." (V1, V6)  
  CA `BqnbPDaFdQ1zEa9As4vNqmghzyQEuLi46yBy22B3nAh1`
- 13:21Z EARTH (DIP, $351,817 mcap, $3,640 5m vol): REJECT, Dip with fading attention is a falling knife, not a dip (5m at 0.15x the hour's pace, under 0.6x)  
  CA `HvLwpXgHhy4xJLX7B8wi8KDHr2nrVpqqftzWzMhfpump`
- 13:12Z PEERSWAP (DIP, $34,446 mcap, $6,659 5m vol): PASS at conviction 3, PASS: dead story. Upstream PeerSwap is being retired and its own site carries a security notice, with no catalyst to buy into. Blocker "dead story" (V1, V6).  
  CA `2RyufpHpe6XYU93a2eqzwkoCsc8RshSWtKoFRXD6ETCH`
- 13:10Z SLUSH (MIGRATED, $863,552 mcap, $2,350 5m vol): PASS at conviction 3, PASS: target too close, no catalyst, and the 5m is thin at $2.3k. The first resistance is 2% above price. Blockers: "target too close" and "dead story" (V1, V6).  
  CA `HPitGrdotHxv5jqqtDirEGhXJKiM1Tyw8zWNa8Apump`
- 12:51Z BALL (MIGRATED, $30,768 mcap, $23,595 5m vol): PASS at conviction 3, PASS: too new, spike-chasing, 15-copy field, no catalyst. Blocker "too new" (BALL migrated under an hour ago and is +99% on the 5m). Let it print a base. (V1, V6)  
  CA `3mpLFcLx7dbr7KtffUsjTeqSZnjiQp176jyNr3MDpump`

## What its skips did next (last 48h)
A skip "ran" if the coin reached the first target (1.5x) from the skip price before a 20% drop, "dumped" if the drop came first. Sampled every 10 min, followed 6h.
- RugCheck danger: blocked 74, ran 14, dumped 59, flat 1, open 0 (saving losses: keep it)
  - ran: ASSTRA up to 2.05x  
    CA `7Z1rLv1HX9eW4GAXSaCdiBjXeBDSKm97WgEFj3Typump`
  - ran: DOOMSDAY up to 1.56x  
    CA `A5uMwz778DYFkJedsNvGeYddiaEYgvs4HtF9LW3Cpump`
  - ran: FROK up to 1.52x  
    CA `28tfMDJpxtMX2ALs6rsA6g6doyrqVh3hoDFsLgEmpump`
- top 10 over 25%: blocked 24, ran 3, dumped 20, flat 0, open 1 (saving losses: keep it)
  - ran: HOLDMAS up to 1.76x  
    CA `9qdi9vppABRspDoRTVaqXtjJDq86sWNyk7bFXvyhpump`
  - ran: HOS up to 1.51x  
    CA `AzcCv3gSfkBag43jLMsfXEv3UiHy9BDFnVDPMFVGpump`
  - ran: BALL up to 1.59x  
    CA `3mpLFcLx7dbr7KtffUsjTeqSZnjiQp176jyNr3MDpump`
- brain paced: blocked 18, ran 2, dumped 16, flat 0, open 0 (saving losses: keep it)
  - ran: spinn up to 1.8x  
    CA `88t67PJQnzZRLCLWBSs4MBpFytHGV4kv4HbVyHU2SoSC`
  - ran: NEMO up to 2.44x  
    CA `7xSQMmiwgeAVLp8QnTssr8voa1hSriAAq8UBTr5hpump`
- near the high / chasing: blocked 16, ran 3, dumped 11, flat 1, open 1 (saving losses: keep it)
  - ran: AI up to 2.05x  
    CA `EJoG4mp1UFo5aaiuuW8Y9MVHgNYbPReqd7fUanNZpump`
  - ran: NOAH up to 1.52x  
    CA `5ncjxroYnJJ9DaXQA3gCNRCVDx6XgdioHb1BCXxrcMYt`
  - ran: Candle up to 1.83x  
    CA `7eWkaEgc73wnBCdZY8KGeYTgHJD8xJP4jU2hoJNUpump`
- falling knife (code): blocked 12, ran 1, dumped 10, flat 0, open 1 (saving losses: keep it)
  - ran: HandsOn up to 1.89x  
    CA `H5kV1L18LbAZM1PhkfGaviUS32DLYnKxchbc6dCZfHwY`
- thin 5m volume: blocked 10, ran 1, dumped 8, flat 0, open 1 (saving losses: keep it)
  - ran: PEERSWAP up to 1.64x  
    CA `2RyufpHpe6XYU93a2eqzwkoCsc8RshSWtKoFRXD6ETCH`
- flow below pace: blocked 10, ran 2, dumped 7, flat 0, open 1 (saving losses: keep it)
  - ran: AI up to 2.05x  
    CA `EJoG4mp1UFo5aaiuuW8Y9MVHgNYbPReqd7fUanNZpump`
  - ran: Ollie up to 1.51x  
    CA `Az8u8yBpY2mgch5DH4sQd1RFgTRg6eabKwtDPK5Vpump`
- other: blocked 9, ran 4, dumped 5, flat 0, open 0 (mixed)
  - ran: MOSAIC up to 1.71x  
    CA `Cd6Df1bsx7pF2YASZvefVQeWv4Q2VWxYcAnKAuJnpump`
  - ran: ZOO up to 2.13x  
    CA `CGGdJJSKHzsrKpAt6czj55F5Ci5gjLGzzgL6qZ3Rpump`
  - ran: givooor up to 1.66x  
    CA `3VTdbAfYc5AKo5HaDvibG1wzQ6QpgSAZUNV5vpeFpump`
- too new / sniping: blocked 9, ran 1, dumped 8, flat 0, open 0 (saving losses: keep it)
  - ran: LLM up to 2.18x  
    CA `EMEbUKFjJbnUifZJQEXkaRqrTd7cbwgocniMX5VPpump`
- bundles over the line: blocked 7, ran 1, dumped 4, flat 1, open 1 (saving losses: keep it)
  - ran: whale up to 1.73x  
    CA `76e82AeE59hPAA68jStcXkGpsNC1C4Cog4EvL9f1pump`

## Daily review (2026-12-18, claude-opus-5-5)
No cut of the data has a positive edge after costs. Across all 158 settled coins the simple plan averaged -13.4% net. That is about -4.1% before the 9.3% round-trip cost, so the plan loses money even with zero fees. The 1.5x/-20% plan at 9.3% cost needs about 42% of coins to hit 1.5x just to break even, and only 21.5% did (95% CI roughly 15–28%). Even MIGRATED, the best setup at n=114, ran 24.6% and netted -11.7%, so the 'no edge' result is solid; any positive-looking subset would not be at these sample sizes. The question of whether the routine model's would-buys beat its passes has no answer: it logged zero would-buys. The 18 coins it looked at and declined did worse than the checklist rejects (11.1% ran, -21.7% net vs 22.9%, -12.3%). That points toward its passes being right, but n=18 can't separate that from noise, and the stop model flatters the rejects (see data issues).
- finding: Costs are the main killer. Average round-trip cost is 9.3% on a $10 buy, almost half the 20% stop. A stopped trade loses about -29.3%, a 1.5x win makes about +40.7%, so breakeven needs about 42% winners. Every group sits at 0–25%.
- finding: Every group loses on price alone too. Overall gross is about -4.1% (net -13.4% + 9.3% cost). The median peak is 1.27x, so the typical coin never reaches the 1.5x target.
- finding: By setup: MIGRATED n=114, 24.6% ran, 17.5% hit 2x, net -11.7%. FINAL_STRETCH n=35, 17.1% ran, 80% dumped, net -16.5%. DIP n=9, 0% ran, median peak 1.04x, net -22.4%. Their order matches V1's risk ranking, but all three lose.
- finding: By stage: 140 checklist rejects ran 22.9% (net -12.3%). The 18 coins the brain declined ran 11.1%, dumped 88.9%, none hit 2x, net -21.7%. Zero would-buys and zero 'not_researched'. The checklist stops rugs; it does not pick runners.
- finding: All five top runners failed the checklist and never reached the brain. George 21.7x (MIGRATED, $48k mcap, 0.22h old), ASSTRA 9XoR… 12–13.4x (logged 3 times, ~24–25h old, $84–94k), AgenX 6.3x (0.26h, $93k). The 1.5x take-profit would have captured only +50% of any of them, so the simple plan can't measure the 'let runners run' thesis.
- idea to test: Cost gate: keep only coins with est_round_trip_cost_pct ≤ 4%, or test the same coins at a larger simulated size. Measure the net change for MIGRATED. Without a big cost cut, no entry rule clears the ~42% hit rate the plan needs.
- idea to test: Exit test (path data, no new entry rule): on MIGRATED, compare 1.5x/-20% with 'sell half at 2x, trail the rest 35% off the peak, hard stop -20%'. Also stretch the follow window to 12h so late runners aren't cut off. The question is whether rare 6–20x runners pay for the extra losers after costs.
- idea to test: setup == MIGRATED AND age_hours ≤ 1 AND 30k ≤ mcap ≤ 100k AND checklist ignoring the top10/bundle soft warnings (hard lines still apply), versus all other MIGRATED. Two of the top runners fit this; expect noise and require n ≥ 40 before believing it.
- idea to test: setup == DIP → skip for the test week. Score it 0/9 now and re-check at the end of the week; drop DIP unless ran share > 25% at n ≥ 25.
- idea to test: MIGRATED AND 5m_volume ≥ $10k AND buy_ratio ≥ 0.55 AND flow_ratio (5m vol / hourly pace) ≥ 1.0, versus MIGRATED failing any of these. This tests whether the guide's volume and flow conditions (V1/V6) actually separate runners from dumps.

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
Meta, going by the raw scan_movers rows and not the crawler's summary: fresh pump.fun/pumpswap launches under about an hour old with plain, self-explaining names are getting real buy flow (gitworth $36.5k 5m at 60% buys on a $62k cap, RELAY $11.9k 5m at 52% on $20k, BALL $20.7k 5m at 71% on $102k, HALO $6.6k 5m at 57% on $42k). Sub-hour pumps are already fading (Ponta -88% in 1h on $16 of 5m volume, God Candle at $296 5m), and the legacy coins (DSP, ZOGE, BCAT, XARA, COPE, ROBMAS, MARO) are dead money with near-zero 5m volume. The crawler's animal, Trump-dinner and tokenized-stock stories don't show up in the flow, so I'm not building on them. Research, not buy: gitworth first for the most real flow (about 12 minutes old, so bundle and holder checks come first), then BALL only if its 5m flow holds on a dip since it's already up 455% in an hour and an acronym is a weak meme; HALO sits under the $10k 5m bar, so it's a watch until volume catches up. The crawler's summary is wrong: EARTH isn't in the scan at all, and BALL and HALO show different caps and volumes than it claims, so I'm ignoring those figures. Holder, dev and bundle checks still have to run on each coin before any entry.

## Moving most in its scans, last 30 min (1h volume)
- BALL: $174,485 1h vol, $102,413 mcap, +455% 1h  
  CA `3mpLFcLx7dbr7KtffUsjTeqSZnjiQp176jyNr3MDpump`
- KUMAMON: $118,111 1h vol, $18,284 mcap, -20% 1h  
  CA `69zXAQ7YWRkU4mqDDpAMx3mmJ979q5TsoajrosUbAf2f`
- gitworth: $82,600 1h vol, $62,080 mcap, +183% 1h  
  CA `DAgjw1fWCZCgoXm8Y6nRj7Xzo32jBwmihg9WBALzpump`
- Ponta: $73,131 1h vol, $2,100 mcap, -83% 1h  
  CA `CzjfqbWQ8bv3ZdhehavuLPPdkmS9SGKFdSSuesgX1Tea`
- RELAY: $41,772 1h vol, $20,217 mcap, +1146% 1h  
  CA `A44LesBhEetzeGovSxV7rYCSg2Q9qdNgrqv8N6UGpump`
