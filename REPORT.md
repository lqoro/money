# Trencher live report

Updated 2026-12-18T16:38:14Z (paper trading, never real money)

- Equity: $74.23 (-25.8% vs $100 start)
- Closed trades: 22, 3 wins
- Fees paid: $14.78 (axiom $2.81, network $9.18, pool $2.66), plus $4.15 lost to slippage
- New trades: WATCH-ONLY (scans and decides, buys nothing)
- Brain: subscription, claude-haiku-5-5 for routine calls, claude-opus-5-5 for the daily review; 190 routine calls and 0 plan-limit hits in 48h
- Watch log: 44 coins being followed, 3194 filed, 0 would-buys (6h follow, sampled every 2 min)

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
- 16:37Z: 3 coins, 2 with pairs, 0 passed the market filters, 0 researched

## Coins it looked at, and why it passed
- 16:37Z BingBing (FINAL_STRETCH, $13,990 mcap, $69,871 5m vol): PASS at conviction 2, PASS. Four-minute-old pump.fun copy of "bingbing" (20 copies), up 161% on a 12x-pace spike with no printed higher low and no story on the radar. Chasing spike, too new (V1, V6, V13).  
  CA `7p5MK13EaMV9y9n6GXEgykZzUzU38pCK6GpobtEnpump`
- 16:21Z Donut (DIP, $49,813 mcap, $2,039 5m vol): REJECT, RugCheck danger: Low Liquidity $0.00  
  CA `HaYVwAmXZbzBNSGTttk5M7kfx8wfA2mXPX1egXXrpump`
- 16:15Z CHEPE (MIGRATED, $75,402 mcap, $36,252 5m vol): PASS at conviction 3, PASS: chasing spike. 5m is +80% at 5.6x the hourly pace, the prior high is only 1.13x away, and there's no printed higher low. Copy-field farm risk too (V1, V3, V13).  
  CA `7NUo73wkNEGUsVBgwWHw7imz1SALjvFLS81Cvy8tpump`
- 16:05Z Pnut  (MIGRATED, $6,337,785 mcap, $3,021 5m vol): REJECT, Top 10 hold 63.7% ex-pool (>25%) (V13)  
  CA `2qEHjDLDLbuBgRYvsxhc5D6uDWAivNFZGan56P1tpump`
- 16:05Z CLADE (FINAL_STRETCH, $13,773 mcap, $8,029 5m vol): PASS at conviction 4, PASS: bottom-buy rule failed, theme pace 0.31x with no catalyst, and the AI-agent story is a 0.9-day-old site with no GitHub. A 1.3x-to-peak pump is not a bottom. (V1, V6, V13)  
  CA `J516DKnbdZPFVWeaV29Sn1FN258kvZfZbv2zZPoMpump`
- 16:03Z MULTIPOOL (MIGRATED, $109,514 mcap, $13,289 5m vol): PASS at conviction 2, PASS: MULTIPOOL is up 383% in 1h, 27.7% in the last 5m, on 0.59x its hourly pace, with no printed higher low and 12 same-name copies splitting the crowd. Chasing a spike in a vamp field (V1, V3, V6).  
  CA `HmC6344wii22uWfY2GvQ64JzzFXrfiV2d2wYFttgbXc3`
- 16:00Z RTM (MIGRATED, $54,228 mcap, $4,967 5m vol): PASS at conviction 2, PASS: flow at 0.45x its hourly pace, no printed higher low, and the site advertises a launch flood with no catalyst. Farm-shaped. (V1, V3, V6, V13)  
  CA `QsRnKwEEsF4xEcBc5HmooynCkjHHi2hkBdCWmRxpump`
- 15:50Z FIBONACCI (no setup, $9,445 mcap, $12,987 5m vol): REJECT, No setup fits: not Final Stretch, not a migrated runner, not a healthy dip  
  CA `ERD6XFdeFTPK7Fz6fs86y181ogzYAWorKqt89RWMpump`
- 15:48Z ZOGE (MIGRATED, $1,145,332 mcap, $1,866 5m vol): REJECT, 5m volume $1,866 is dead (<$2,000) (V1)  
  CA `61ZExsqwkQdbSBDjkPYya4UFHGvCtDCTAzz34iYuf4A4`
- 15:43Z Marin (MIGRATED, $43,780 mcap, $10,443 5m vol): PASS at conviction 3, PASS: split crowd. 23 copies of "marin" and this coin isn't the theme leader by 5m volume. Also no catalyst for a bottom buy and no printed higher low at 17 minutes old (V1, V3, V6).  
  CA `GdXEyGUtMZMHYJiA5ZL8yiTHtW64YWCep3b9nnAHF82f`

## What its skips did next (last 48h)
A skip "ran" if the coin reached the first target (1.5x) from the skip price before a 20% drop, "dumped" if the drop came first. Sampled every 10 min, followed 6h.
- RugCheck danger: blocked 74, ran 14, dumped 58, flat 1, open 1 (saving losses: keep it)
  - ran: ASSTRA up to 2.05x  
    CA `7Z1rLv1HX9eW4GAXSaCdiBjXeBDSKm97WgEFj3Typump`
  - ran: DOOMSDAY up to 1.56x  
    CA `A5uMwz778DYFkJedsNvGeYddiaEYgvs4HtF9LW3Cpump`
  - ran: FROK up to 1.52x  
    CA `28tfMDJpxtMX2ALs6rsA6g6doyrqVh3hoDFsLgEmpump`
- top 10 over 25%: blocked 24, ran 2, dumped 20, flat 1, open 1 (saving losses: keep it)
  - ran: HOLDMAS up to 1.76x  
    CA `9qdi9vppABRspDoRTVaqXtjJDq86sWNyk7bFXvyhpump`
  - ran: HOS up to 1.51x  
    CA `AzcCv3gSfkBag43jLMsfXEv3UiHy9BDFnVDPMFVGpump`
- brain paced: blocked 18, ran 2, dumped 16, flat 0, open 0 (saving losses: keep it)
  - ran: spinn up to 1.8x  
    CA `88t67PJQnzZRLCLWBSs4MBpFytHGV4kv4HbVyHU2SoSC`
  - ran: NEMO up to 2.44x  
    CA `7xSQMmiwgeAVLp8QnTssr8voa1hSriAAq8UBTr5hpump`
- near the high / chasing: blocked 14, ran 3, dumped 10, flat 1, open 0 (saving losses: keep it)
  - ran: AI up to 2.05x  
    CA `EJoG4mp1UFo5aaiuuW8Y9MVHgNYbPReqd7fUanNZpump`
  - ran: NOAH up to 1.52x  
    CA `5ncjxroYnJJ9DaXQA3gCNRCVDx6XgdioHb1BCXxrcMYt`
  - ran: Candle up to 1.83x  
    CA `7eWkaEgc73wnBCdZY8KGeYTgHJD8xJP4jU2hoJNUpump`
- too new / sniping: blocked 12, ran 1, dumped 10, flat 0, open 1 (saving losses: keep it)
  - ran: LLM up to 2.18x  
    CA `EMEbUKFjJbnUifZJQEXkaRqrTd7cbwgocniMX5VPpump`
- falling knife (code): blocked 12, ran 1, dumped 11, flat 0, open 0 (saving losses: keep it)
  - ran: HandsOn up to 1.89x  
    CA `H5kV1L18LbAZM1PhkfGaviUS32DLYnKxchbc6dCZfHwY`
- thin 5m volume: blocked 10, ran 0, dumped 8, flat 0, open 2 (saving losses: keep it)
- flow below pace: blocked 10, ran 2, dumped 8, flat 0, open 0 (saving losses: keep it)
  - ran: AI up to 2.05x  
    CA `EJoG4mp1UFo5aaiuuW8Y9MVHgNYbPReqd7fUanNZpump`
  - ran: Ollie up to 1.51x  
    CA `Az8u8yBpY2mgch5DH4sQd1RFgTRg6eabKwtDPK5Vpump`
- other: blocked 9, ran 3, dumped 6, flat 0, open 0 (saving losses: keep it)
  - ran: ZOO up to 2.13x  
    CA `CGGdJJSKHzsrKpAt6czj55F5Ci5gjLGzzgL6qZ3Rpump`
  - ran: givooor up to 1.66x  
    CA `3VTdbAfYc5AKo5HaDvibG1wzQ6QpgSAZUNV5vpeFpump`
  - ran: COLOSSE up to 2.09x  
    CA `8kgzKczQzxQpCPdZus8iN8SpWbZgWCWhRAFFEnZ3pump`
- bundles over the line: blocked 8, ran 1, dumped 6, flat 1, open 0 (saving losses: keep it)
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
Meta, going by the scan_movers rows: fresh PumpSwap and pump.fun launches under about 2 hours old with plain or self-explaining names, joke and body-humor names (ASS: $14.8k cap, +64% 1h, 65% buys), and a real-person name (Roaring Kitty: $44.7k cap, 5.9h old, 72% buys). Rising: Lip Reader ($102.6k cap, $58k 5m, 65% buys, +380% 1h, already on PumpSwap) is the cleanest flow in the scan, and sub-hour pumps like Fibonacci (+543%) and CellWork (+424%) are still running on thin flow. Fading: Sol (-71% 1h), Cheegyu (-56%), Edgenet (-45%), Freedom Index (-46%) and kiti (-37%), so the fastest pumps are cooling. The crawler's figures for Lip Reader ($65k cap), Return To Memes, gitworth and Cheegyu's +502% don't match the scan rows, so I'm ignoring them. The Pepe/Christmas holiday idea isn't in the movers and I can't verify it. Setups to research: Lip Reader only as a DIP (MIGRATED/DIP rules, peak above $70k) if 5m volume holds and buyers step back in on a pullback from the spike, at probe size with a stop where the thesis breaks. Roaring Kitty is a watch because its 5m volume is $2.7k, under the $10k floor. Fibonacci is still a bonding-curve new pair at $13.6k, so it's a watch, not a setup (V1, V6).

## Moving most in its scans, last 30 min (1h volume)
- LIPREADER: $172,197 1h vol, $1,444 mcap, -98% 1h  
  CA `Dx29CyJ3g5DgJRarMQM5Xcnm7hPEEMiQgQ3eMahXpump`
- Marin: $128,013 1h vol, $3,243 mcap, -90% 1h  
  CA `GdXEyGUtMZMHYJiA5ZL8yiTHtW64YWCep3b9nnAHF82f`
- CHEPE: $89,393 1h vol, $73,523 mcap, +219% 1h  
  CA `7NUo73wkNEGUsVBgwWHw7imz1SALjvFLS81Cvy8tpump`
- BingBing: $71,624 1h vol, $12,138 mcap, +127% 1h  
  CA `7p5MK13EaMV9y9n6GXEgykZzUzU38pCK6GpobtEnpump`
- FIBONACCI: $68,434 1h vol, $1,738 mcap, -18% 1h  
  CA `ERD6XFdeFTPK7Fz6fs86y181ogzYAWorKqt89RWMpump`
