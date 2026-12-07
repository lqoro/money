# Trencher live report

Updated 2026-12-07T03:41:06Z (paper trading, never real money)

- Equity: $74.23 (-25.8% vs $100 start)
- Closed trades: 22, 3 wins
- Fees paid: $14.78 (axiom $2.81, network $9.18, pool $2.66), plus $4.15 lost to slippage
- New trades: WATCH-ONLY (scans and decides, buys nothing)
- Brain: subscription, claude-haiku-5-5 for routine calls, claude-opus-5-5 for the daily review; 249 routine calls and 12 plan-limit hits in 48h
- Watch log: 67 coins being followed, 3875 filed, 0 would-buys (6h follow, sampled every 2 min)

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
- 03:40Z: 6 coins, 6 with pairs, 0 passed the market filters, 0 researched

## Coins it looked at, and why it passed
- 03:22Z LAURA (MIGRATED, $4,250,241 mcap, $2,209 5m vol): PASS at conviction 2, PASS. Flow is at 0.16x pace on $2.2k of 5m volume, the prior high is only 1.27x away, and it's a $4.25M coin with no room. The site is five hours old and claims AI with no code. Blockers: flow below pace, target too close, big cap no room (V1, V6).  
  CA `HaPNBJRytrx27CxZAppiFPbP5JAHzSXHAXfiHKhhpump`
- 03:13Z Cockroach (MIGRATED, $56,300 mcap, $3,019 5m vol): PASS at conviction 3, PASS: falling knife with no higher low, a dead meta name and 73.5% off the high. Blocker: "dead story". (V1, V6)  
  CA `GypF641gjmrUcpq7yUscUpqNQa1UVP6fJ8aYAttQiGmT`
- 03:12Z SCHROD (MIGRATED, $385,541 mcap, $3,736 5m vol): PASS at conviction 2, PASS: SCHROD flow is at 0.48x its hourly pace, $3.7k on the 5m, and the first resistance is only 1.13x away. Blockers: "flow below pace", "target too close", "no catalyst". (V1, V6)  
  CA `467MibxQuzAGcHPCyCrisDMkgq457Do2fR42E12qpump`
- 03:08Z PumpFrog (MIGRATED, $1,458,258 mcap, $8,459 5m vol): PASS at conviction 2, PASS: PumpFrog is 9.6% off a $1.61M high with 5m flow at 0.13x its hourly pace, sellers beating buyers 903 to 659, and the frog theme at 0.17x pace. That's a dying spike at $1.46M, not a pullback buy (V1, V6).  
  CA `ATSgEAfycVBsUFTZ4ncryqnpphh6WckJnywc8fEKpump`
- 03:08Z BITCOINER (MIGRATED, $397,307 mcap, $13,460 5m vol): PASS at conviction 4, PASS — bottom buy on a "Bitcoiner" theme running at 0.24x its own hourly pace across six copies, and this coin's 5m flow is 0.63x pace with no printed higher low. Blocker: theme volume, flow below pace (V1, V6, V13).  
  CA `CiYjMv6g6QvsAExDtdpcHPraCcZPRNu28Fad4ekEETCH`
- 02:57Z BITCOINER (MIGRATED, $65,007 mcap, $9,384 5m vol): PASS at conviction 3, PASS — flow at 0.43x hourly pace on $9.4k 5m, and this CA is not the leader of a three-copy BITCOINER field. Blocker: flow below pace, plus split crowd. (V1, V3, V6)  
  CA `CKwQRjstPx26hpUQ4smZHAPziNTemFERyMq5qiwhpump`
- 02:56Z feetchain (FINAL_STRETCH, $20,933 mcap, $3,768 5m vol): PASS at conviction 3, PASS: feetchain is a 30-copy "feetchain" word vamp field, $3.8k 5m is under the $10k bar, and it's up 41% on the last 5m after a ~1,000% hour. Chasing a spike with no radar mention and no CA on its own site. (V1, V6, V13)  
  CA `8h7utURBcRQNUKQk5jri3Wvks8bbhJLR4YxTMugcfeet`
- 02:37Z LAURA (MIGRATED, $4,288,767 mcap, $15,238 5m vol): PASS at conviction 3, PASS: target too close (prior high is only 1.11x away), entry is 43% above the higher low, and at $4.3M there's no room. The site still says "CA TBA". (target too close / mid-range / big cap, no room)  
  CA `HaPNBJRytrx27CxZAppiFPbP5JAHzSXHAXfiHKhhpump`
- 02:36Z Believe (FINAL_STRETCH, $15,796 mcap, $12,499 5m vol): PASS at conviction 2, PASS: chasing spike, sellers in control (29% buys), and a 17-copy "believe" field with no catalyst. Not the leader. (V1, V6)  
  CA `6YXaBFMXX3d5Yf69dSiR2n1FVRpZSJjgwX6Eq8mQpump`
- 02:29Z Minecard (FINAL_STRETCH, $14,633 mcap, $8,163 5m vol): PASS at conviction 3, PASS: split crowd. Minecard is one of four same-name copies, and the leader is another CA. Top 10 at 23.8%, 5m flow $8k, no catalyst. Farm-shaped field. (V1, V3, V13)  
  CA `2TGin2FAj4mhz4SuMEQVh4GBLRA6zp7dXuoK4ULxpump`

## What its skips did next (last 48h)
A skip "ran" if the coin reached the first target (1.5x) from the skip price before a 20% drop, "dumped" if the drop came first. Sampled every 10 min, followed 6h.
- top 10 over 25%: blocked 48, ran 10, dumped 33, flat 4, open 1 (saving losses: keep it)
  - ran: Poop up to 2.07x  
    CA `9CJitU1qjFAZwgELvKWnEqv6MYvhMnvtEtbEMvDzBPKw`
  - ran: LAURA up to 2.07x  
    CA `GD6nnJVS5Yrd5rfyFgGXVP7mXAhFNqW9DMJDHqXjETCH`
  - ran: testicle up to 1.65x  
    CA `6JCkgVCFEcXPqBi8UFYfSXQT5fKdFMzSN8dSnvZhpump`
- near the high / chasing: blocked 25, ran 6, dumped 17, flat 1, open 1 (saving losses: keep it)
  - ran: PlanB up to 1.61x  
    CA `HNYa5SD9UA38ZCDAwXSUN3xgprWcfJZ9DouVcphPpump`
  - ran: DOOMER up to 1.61x  
    CA `2xHkesAQteG9yz48SDaVAtKdFU6Bvdo9sXS3uQCbpump`
  - ran: EET up to 1.6x  
    CA `7KJsCRb37c3KagUw9tvRydXcKTXKpkQvPYgZEG51pump`
- flow below pace: blocked 23, ran 2, dumped 14, flat 3, open 4 (saving losses: keep it)
  - ran: JEET up to 1.68x  
    CA `5Kafu5gK9sBoyecm2VvYU52481LaTjeccszmMUDqpump`
  - ran: GNOCCHI up to 1.92x  
    CA `7yvWTmLJjV7UXqaAK3csGYVAwNJj3LrZBU86Qk1Wpump`
- RugCheck danger: blocked 22, ran 2, dumped 20, flat 0, open 0 (saving losses: keep it)
  - ran: NONCE up to 2.6x  
    CA `3yuAVEFvdRCgJ9UrxCp4RsdgbaHqBRDvLJiDtbvipump`
  - ran: Higher up to 2.34x  
    CA `9bRLqfacyD68Ec94xxPS6cLb5AauB8cF6cMoPWoupump`
- too new / sniping: blocked 21, ran 4, dumped 17, flat 0, open 0 (saving losses: keep it)
  - ran: FEAR up to 1.68x  
    CA `CDVkvZLaqTjh78JWBDC8DT1uYdP7zVGFJL5sVJWQpump`
  - ran: ELFONT up to 2.27x  
    CA `GSrW8amyk3opdYM9WYSVQBiNuPK5NFV88BvqTZC8pump`
  - ran: Optus up to 2.02x  
    CA `EW732qDnfToXmndZAjKSWKbF9XFoYHjPtvv5oahxpump`
- falling knife (code): blocked 15, ran 1, dumped 12, flat 2, open 0 (saving losses: keep it)
  - ran: TENDIES up to 1.76x  
    CA `7xJyitSgMkx9uM9Wxsc5bukhXaeRah7W4LwkL3nWkbH5`
- other: blocked 12, ran 4, dumped 8, flat 0, open 0 (saving losses: keep it)
  - ran: PlanB up to 1.61x  
    CA `HNYa5SD9UA38ZCDAwXSUN3xgprWcfJZ9DouVcphPpump`
  - ran: XWRAPPED up to 1.8x  
    CA `7Pyjx9uvRoHCYemF4MPhwMfxL49LUC1ZqaqYbzkDpump`
  - ran: Blip up to 1.66x  
    CA `2V1VcRwbu9qpdfApnZ8iMwX8dTjZJK8eRy55jR5Upump`
- falling knife / no higher low: blocked 6, ran 0, dumped 4, flat 1, open 1 (saving losses: keep it)
- bundles over the line: blocked 6, ran 1, dumped 5, flat 0, open 0 (saving losses: keep it)
  - ran: SCUM up to 1.58x  
    CA `F72YwaKcrHrmB8QUhqYbHS7hFHMFeHnpq1sKtmBMpump`
- thin 5m volume: blocked 6, ran 2, dumped 2, flat 1, open 1 (mixed)
  - ran: DAO up to 2.76x  
    CA `8Fr1o5x7VkAavesM5uFtgJL7ZJcYQajpBZgawG7jpump`
  - ran: EET up to 1.6x  
    CA `7KJsCRb37c3KagUw9tvRydXcKTXKpkQvPYgZEG51pump`

## Daily review (2026-12-06, claude-opus-5-5)
Nothing has a positive after-cost edge yet. Before costs the whole filtered universe roughly breaks even (about -0.9% average). The estimated 9.3% round trip on a $10 buy turns that into -10.2%. The 1.5x / -20% plan only breaks even if about 42% of coins hit 1.5x before -20%, and only FINAL_STRETCH clears that: 44.1% of 34 coins, net +1.4%. With 34 samples the 95% range on that hit rate is roughly 27–61%, and one runner (Fluffball) is counted twice. Counted once, the net is about 0%, so it is noise. The routine model gave zero would-buys in 24h. It passed on all 67 coins it researched, including Fluffball (13x) and Blep (7x), so there is nothing to compare. Its passes (-10.6%) did no better than the coins the checklist failed (-8.3%).
- finding: Costs are the whole story. All 165 settled: 24.8% hit 1.5x, 69.1% hit -20%, net -10.2% after a 9.3% average cost. Gross is about -0.9%. This matches the 22 live trades, where fees and slippage were $18.83 of the $25.79 loss.
- finding: Break-even math for the simple plan: a win nets about +40.5% and a loss about -29.5%, so it needs about a 42% hit rate. The reported per-group nets match this two-outcome math to within about 0.5pp in every group.
- finding: FINAL_STRETCH (n=34): 44.1% ran, 35.3% hit 2x, median peak 1.67x, net +1.4%. It is the only group above zero, but it is within noise. Fluffball appears twice (same CA, logged about 1.8h apart, same ~$160k peak). Count it once and it is 14 of 33 (42%), net about 0%.
- finding: MIGRATED is the bulk and the worst (n=114): 21.1% ran, 72.8% dumped, 11.4% hit 2x, net -12.6%. It is 69% of the sample and drives the overall loss.
- finding: DIP (n=17): 11.8% ran, 70.6% dumped, net -17.5%, median peak only 1.13x. But 29.4% hit 2x. At least 3 of 17 hit -20% first and then doubled. That fits the 'stopped right before the recovery' pattern in SOUL, but it is 3 coins.
- idea to test: FS_CORE: setup=FINAL_STRETCH AND checklist=pass AND 5m_volume>=10000 AND buy_ratio>=0.55. Score on the first sighting per CA only. Require >=60 unique coins and a lower 95% bound on the hit rate above 42% (or a positive net with SE under 3pp) before any live buy.
- idea to test: FS_EXIT variant: setup=FINAL_STRETCH; sell 50% at 1.5x (initials), trail the rest at -30% from peak, hard stop -25%. 35% of these coins hit 2x, so test whether keeping a runner beats taking everything at 1.5x after costs.
- idea to test: MIGRATED split: test setup=MIGRATED by age_hours (<1, 1–6, 6–12) crossed with mcap (<70k, 70k–1M, >1M). Fluffball/Blep-type early graduates vs late ones. If no cell clears a 42% hit rate on n>=30, drop MIGRATED as a buy setup for the next live window.
- idea to test: DIP gate: setup=DIP AND drawdown_from_high between 40% and 60% AND flow_ratio(5m vs 1h pace)>=1.0 AND buy_ratio>=0.55. Also replay the full week of DIPs with a -35% stop vs -20%, because 3 of 17 doubled after touching -20%. Accept the wider stop only if it still wins once gap-through rugs are booked at their real price.
- idea to test: Cost gate: skip any coin where est_round_trip_cost_pct > 6. Rerun every group at $20 and $30 buy sizes to see how much of the 9.3% is fixed fees (priority/bribe) vs pool slippage. Sizing up may matter more than any entry rule.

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
Meta, from scan_movers rather than the headlines: animal and bitcoin-joke parody is the strongest cluster. PumpFrog ($1.46M mcap, +1621% 1h), three BITCOINER CAs and the "autistic bitcoin cat" are all on pump.fun/pumpswap. The Trump-dinner news is not what the trenches are trading. Quantum (B00B5 "Quantum Boobs", 0xB00B5, SCHROD) is the second theme, but it is crude copies splitting one joke and mostly fading: B00B5 is -72% over 1h on $1.4k 5m. Rising on buyers: SCHROD ($383k, 75% buys, +58% 1h, but only $4.3k 5m), BITCOINER CiYj ($397k, 58% buys, $13.5k 5m, +18% 1h), and LAURA ($4.25M, 69% buys, but $2.2k 5m). Fading: Cockroach, NYSE (-63% 1h, 28% buys), Minecard, Prophecy, Believe. Setups to research, not buy: CiYj clears the $10k 5m bar, so check original-vs-copy (Similar tokens), holders and bundles, and look only at a pullback that keeps its buy ratio. PumpFrog is at $8.5k 5m with only 42% buys after a 16x hour, under my volume bar and chasing; watch it, don't chase. Crawler figures disagree with the scan (PumpFrog 55% vs 42% buys; CiYj -4.6% vs +17.7% 1h), so I'm using scan_movers numbers only. Unverified: the crawler's IRL, bertcoin and MINION are not in this scan, so they are not current.

## Moving most in its scans, last 30 min (1h volume)
- LAURA: $161,300 1h vol, $4,250,241 mcap, +10% 1h  
  CA `HaPNBJRytrx27CxZAppiFPbP5JAHzSXHAXfiHKhhpump`
- SCHROD: $94,808 1h vol, $383,292 mcap, +58% 1h  
  CA `467MibxQuzAGcHPCyCrisDMkgq457Do2fR42E12qpump`
- 0xB00B5: $70,099 1h vol, $5,630 mcap, -78% 1h  
  CA `AZjYocLo1SC2gaAXzazLbD1KQSbch5ts6kbPxUFpump`
- SEED: $68,399 1h vol, $1,923 mcap, -12% 1h  
  CA `Bf1GjDfoG5yh8xXh9sAXhkk4AFJy93HwV5tCtb7Bpump`
- X: $59,308 1h vol, $3,059 mcap, -73% 1h  
  CA `2vWpQTsZfvDjT5k5YAEHzpNmEq3UmomGLW9FqMPxpump`
