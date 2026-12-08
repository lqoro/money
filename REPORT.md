# Trencher live report

Updated 2026-12-08T11:14:41Z (paper trading, never real money)

- Equity: $74.23 (-25.8% vs $100 start)
- Closed trades: 22, 3 wins
- Fees paid: $14.78 (axiom $2.81, network $9.18, pool $2.66), plus $4.15 lost to slippage
- New trades: WATCH-ONLY (scans and decides, buys nothing)
- Brain: subscription, claude-haiku-5-5 for routine calls, claude-opus-5-5 for the daily review; 330 routine calls and 0 plan-limit hits in 48h
- Watch log: 43 coins being followed, 3842 filed, 0 would-buys (6h follow, sampled every 2 min)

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
- 11:14Z: 6 coins, 6 with pairs, 1 passed the market filters, 1 researched

## Coins it looked at, and why it passed
- 11:14Z yoshi (FINAL_STRETCH, $16,967 mcap, $16,223 5m vol): PASS at conviction 3, PASS: chasing spike on a 10-minute-old pump.fun copy, +354% in an hour, 5m volume 3.8x its hourly pace, no radar story behind it, top 10 at 24.3%. Blocker: "chasing spike" (V1, V6, V13).  
  CA `6SHxVCicE5AAoFWgEKT5xdKzZr8zBre3rPHxdeGYpump`
- 11:03Z URANUS (MIGRATED, $212,324 mcap, $18,640 5m vol): REJECT, Bundles: 1 linked wallet cluster(s) hold 73.0% of supply (>20%) (V17)  
  CA `H23JNBNuqta89icum8DBu7m6LYwMj6xqosEQqywhjxQF`
- 10:59Z SATINU (MIGRATED, $388,130 mcap, $2,584 5m vol): PASS at conviction 2, PASS — 93% off a $5.7M peak with 5m flow at 0.54x pace, and the "inu" theme is led by SATOSHI, not this coin. Dead drawdown, fading copy (DIP gate, V1, V6).  
  CA `wjtfbqJa2fGybxjmL7gqft2fW8S7mBRnx6aXDNTpump`
- 10:38Z SATOSHI (FINAL_STRETCH, $20,171 mcap, $10,589 5m vol): PASS at conviction 3, PASS — vamp field, and not the leader: the theme's leader is a different SATOSHI. It's up 488% in 1h, down 21% on the last 5m, with no printed higher low. Blocker: "split crowd" plus "chasing spike" (V1, V3, V6).  
  CA `D3kxMyeMyoJVKTFqbQxEXvd3ZmrLRu2XzgvGmhDCETCH`
- 10:28Z Oatmeal (MIGRATED, $31,232 mcap, $7,832 5m vol): REJECT, Top 10 hold 55.6% ex-pool (>25%) (V13)  
  CA `Auo4rvQRPfjJprAsxRQb2f4vBKBMVehrey1cwMgXpump`
- 10:04Z SATINU (MIGRATED, $676,952 mcap, $2,945 5m vol): PASS at conviction 2, PASS. Down 88% from a $5.7M peak with 5m flow at half pace, a 26-copy "inu" field, and a site that doesn't show the CA. Not a dip, it's a funeral. (V1, V6, V13)  
  CA `wjtfbqJa2fGybxjmL7gqft2fW8S7mBRnx6aXDNTpump`
- 09:58Z CBUCKS (DIP, $3,545,798 mcap, $2,336 5m vol): REJECT, Top 10 hold 25.4% ex-pool (>25%) (V13)  
  CA `DtcicPCKTKeAh7TDEzTym3hXeoHAoMiBdYJhMYxZpump`
- 09:52Z ASSETS (FINAL_STRETCH, $20,125 mcap, $11,499 5m vol): PASS at conviction 3, PASS. ASSETS is a copy in a 16-coin "digital assets" field, and the theme leader is a different ASSETS coin. Blocker: split crowd. (V1, V3)  
  CA `9wgqd1p4YGTPMHqdLm9xRpWBj9YTYi6XFtJKX9aNpump`
- 09:48Z MIM (MIGRATED, $296,907 mcap, $2,642 5m vol): PASS at conviction 2, PASS: MIM is a 76% drawdown with 5m flow at 0.48x pace, $2.6k 5m volume and no printed higher low. The theme is fading and the mimsol.fun domain is 5 hours old. Blocker: "flow below pace" (V1, V6).  
  CA `6AJ1bDKRAabChS8UkLj2bc2zYdFVUketp6BmYJufpump`
- 09:47Z WAJ (DIP, $76,854 mcap, $19,912 5m vol): REJECT, Dip with fading attention is a falling knife, not a dip (5m at 0.52x the hour's pace, under 0.6x)  
  CA `H8fNnUSivKRhiji5CYzYksmKpqzg4fGQ6EvZ4faMpump`

## What its skips did next (last 48h)
A skip "ran" if the coin reached the first target (1.5x) from the skip price before a 20% drop, "dumped" if the drop came first. Sampled every 10 min, followed 6h.
- top 10 over 25%: blocked 44, ran 7, dumped 35, flat 1, open 1 (saving losses: keep it)
  - ran: MINT up to 1.76x  
    CA `DYHe8XLXtdDoFHYp5zxjjqqthkN85esNettvdeSgKQhy`
  - ran: Banana up to 2.12x  
    CA `7Feem5zEhWhPeW1eTYZBVe8fJmVUqkM9j4pvQUURRDS6`
  - ran: .ass up to 1.73x  
    CA `F9ZDgrLkYuFPbb4XEj87VrtjdwZf5WNpNH3NG2zVpump`
- too new / sniping: blocked 38, ran 5, dumped 33, flat 0, open 0 (saving losses: keep it)
  - ran: Optus up to 2.02x  
    CA `EW732qDnfToXmndZAjKSWKbF9XFoYHjPtvv5oahxpump`
  - ran: B00B5 up to 2.5x  
    CA `H9WstqV6xgafTAy3sESr5xTMbmpTd6zXJon8fYztpump`
  - ran: SAT up to 1.53x  
    CA `8nxmvwSQgw9v3j3XCsdQHhBw8uL1QBy3msjy5FdEpump`
- flow below pace: blocked 34, ran 5, dumped 26, flat 3, open 0 (saving losses: keep it)
  - ran: GNOCCHI up to 1.92x  
    CA `7yvWTmLJjV7UXqaAK3csGYVAwNJj3LrZBU86Qk1Wpump`
  - ran: SCHROD up to 1.84x  
    CA `467MibxQuzAGcHPCyCrisDMkgq457Do2fR42E12qpump`
  - ran: BITCOINER up to 2.31x  
    CA `CKwQRjstPx26hpUQ4smZHAPziNTemFERyMq5qiwhpump`
- near the high / chasing: blocked 32, ran 7, dumped 22, flat 0, open 3 (saving losses: keep it)
  - ran: Nasdanq up to 1.71x  
    CA `5rThazb6kbFztehvCtaminYPoVFf6eN9sQxHnZYwpump`
  - ran: s/acc up to 1.64x  
    CA `3emTFwvSzn8EQ2SyjBUFNteSvsoSBiXXQHTrAJWwpump`
  - ran: Cockroach up to 1.6x  
    CA `GypF641gjmrUcpq7yUscUpqNQa1UVP6fJ8aYAttQiGmT`
- RugCheck danger: blocked 24, ran 2, dumped 21, flat 1, open 0 (saving losses: keep it)
  - ran: Higher up to 2.34x  
    CA `9bRLqfacyD68Ec94xxPS6cLb5AauB8cF6cMoPWoupump`
  - ran: CALL up to 2.74x  
    CA `Co4btUArXeb9EMYtVkjBisW7ct6n4P44SdKPMjjCpump`
- falling knife (code): blocked 16, ran 2, dumped 14, flat 0, open 0 (saving losses: keep it)
  - ran: AXOLOTL up to 1.74x  
    CA `BftctwdVFddZUKLVxbdmnBf8S7v4ctMToLzSYZNHpump`
  - ran: PFP up to 1.58x  
    CA `HCXaBi8H7JT7BTVvLjKMZkugV9fC9w4BHyUAbpxipump`
- other: blocked 14, ran 7, dumped 7, flat 0, open 0 (mixed)
  - ran: Blip up to 1.66x  
    CA `2V1VcRwbu9qpdfApnZ8iMwX8dTjZJK8eRy55jR5Upump`
  - ran: FAIR up to 1.65x  
    CA `4zQ8pKiPiSagSEg45YSNnZYbBTnsyJu3maYA6iYfair`
  - ran: Bog up to 1.58x  
    CA `8fXxZWYUjGozVrfdwC1Rfk8KLhdDHi8891jA7qgppump`
- bundles over the line: blocked 8, ran 1, dumped 4, flat 2, open 1 (saving losses: keep it)
  - ran: FISHBILL up to 3.29x  
    CA `9e3mYNHGRyAkY32n5zN4DEHGHnKMGeRnYWkodo9opump`
- dev share over 1%: blocked 5, ran 0, dumped 4, flat 1, open 0 (saving losses: keep it)
- thin 5m volume: blocked 5, ran 0, dumped 2, flat 3, open 0 (too few played out to judge)

## Daily review (2026-12-07, claude-opus-5-5)
Nothing has a positive after-cost edge. All 186 settled coins averaged -10.2% net. Every setup was negative: MIGRATED -11.9% (n=139), FINAL_STRETCH -8.1% (n=26) and DIP -1.4% (n=21). Before costs the whole sample was about flat (-0.7%), so the 9.5% round-trip cost on a $10 buy causes almost all of the loss. To break even, the simple plan needs about 42% of coins to reach 1.5x, and only 24.7% did. DIP looks closest, but two of its 21 entries are the same coin (Blip), which ran 5-6x. Without those two, DIP is about -5.8%, so no one should trust it at this sample size. The routine model made zero would-buys, so we can't say whether its picks beat the coins it passed on. The coins it saw and passed on did -7.8% (n=114), against -13.9% for coins the checklist blocked (n=72). That gap is about 1.3 standard errors, so it is weak evidence at best. It also passed on the day's best runner, Blip, at 117k and 1.2h old.
- finding: Costs cause the loss. Price change before costs (net plus cost): all -0.7%, MIGRATED -2.5%, FINAL_STRETCH +1.6%, DIP +8.2%. Average cost is 9.4-9.7% on every slice, so no setup's price edge is big enough to cover the cost of a $10 trade.
- finding: Break-even math for the simple plan: a win nets about +40.5% (+50% minus cost) and a loss nets about -29.5% or worse (the stop can be gapped through). Break-even needs about 42% of coins to run. Observed: all 24.7%, MIGRATED 21.6%, FINAL_STRETCH 30.8%, DIP 38.1%. DIP is the only setup near the bar.
- finding: DIP (n=21): 38.1% ran, 52.4% dumped, median peak 1.5x, 28.6% hit 2x, net -1.4%. Two of the 21 rows are Blip (6.5x and 5.7x), both capped at about +40% net under the plan. Without them, DIP is about -5.8% on n=19. This is a hypothesis, not an edge.
- finding: MIGRATED is most of the flow and the worst setup: n=139, 21.6% ran, 69.8% dumped, net -11.9%. Scanning migrated coins at this breadth loses money after costs.
- finding: FINAL_STRETCH (n=26): 30.8% ran, 69.2% dumped, 0% flat, net -8.1%. Coins either run or die, as the guide says (V1), but not enough of them run.
- idea to test: Cost gate: only consider coins whose estimated round-trip cost at the planned size is ≤5%. Test whether that subset has positive net on the full week. If none exists at $10, re-run the cost model at $25 and $50 to see how much of the 9.5% is fixed fees.
- idea to test: DIP, deduplicated: setup=DIP AND checklist passed AND drawdown between 40% and 70% AND 5m volume ≥ $10k AND buy ratio ≥ 0.55. Count one entry per CA per 6h, and require ≥40 unique coins with a ran share ≥42% before trusting it.
- idea to test: Wider exits for brain-reviewed coins: compare stop -30% / target 2x / max hold 4h with the 1.5x/-20% plan on the same rows. The early hit_2x > ran gap and the 77-236 minute times to the high both suggest the stop is too tight. Accept the change only if net improves on deduplicated data.
- idea to test: Second sighting: a CA logged again within 3h at a higher logged mcap than its first log (Blip went 117k → 121k → 137k) AND flow ratio ≥ 1.0. Test whether repeat sightings with rising mcap run more than first sightings. This could easily be overfitting to one coin.
- idea to test: MIGRATED narrowing: age ≤ 3h AND mcap $70k-$300k AND 5m volume ≥ $15k AND buy ratio ≥ 0.55. Measure against the MIGRATED base rate (21.6% ran). Drop the idea unless ran clearly beats 35% on a deduplicated n ≥ 50.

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
Meta: no clear meta yet. The trenches are mostly quiet. Only URANUS ($214k cap, $16.8k 5m, 12 min old, Raydium) clears the $10k 5m bar, and it's up 731% in 1h with only 44% of 5m buys, so it's extended and sell-leaning. The movers cluster into three themes. Animal and dog coins (SATINU, CORGI, FIREGOAT) and Santa/holiday coins (Flokimas, RUNSANTA) are fading, with Satoshi Inu at -47% 1h and Floki Santa at $1.5k 5m. Self-referential pump.fun slogan names (WAJ, PFP, ALM, NSFW, ASSETS) show high buy ratios but only $30 to $600 of 5m volume, which is thin. The crawler's WAJ H8fN and ASSETS figures ($71k cap, +388% 1h, $11.5k 5m) don't match the raw rows (3ZyS WAJ at $12.8k and $180 5m, ASSETS at $7.7k and $608 5m), and H8fN isn't in the movers at all, so I'm treating those claims as unverified. The Trump and Blockworks headlines are news, and no Trump coin is in the movers. Research only, not buys: URANUS, with a stop at -30% from entry and a pass if its 5m buy ratio stays under 50%; and WAJ (3ZyS) only if 5m volume gets above $10k with buys holding. Holder, dev and bundle checks still have to run on each before any entry (V1, V6).

## Moving most in its scans, last 30 min (1h volume)
- URANUS: $117,472 1h vol, $213,659 mcap, +731% 1h  
  CA `H23JNBNuqta89icum8DBu7m6LYwMj6xqosEQqywhjxQF`
- SATINU: $59,146 1h vol, $355,039 mcap, -48% 1h  
  CA `wjtfbqJa2fGybxjmL7gqft2fW8S7mBRnx6aXDNTpump`
- yoshi: $52,175 1h vol, $17,308 mcap, +363% 1h  
  CA `6SHxVCicE5AAoFWgEKT5xdKzZr8zBre3rPHxdeGYpump`
- Oatmeal: $37,866 1h vol, $1,576 mcap, -94% 1h  
  CA `Auo4rvQRPfjJprAsxRQb2f4vBKBMVehrey1cwMgXpump`
- ASSETS: $37,804 1h vol, $7,673 mcap, -57% 1h  
  CA `9wgqd1p4YGTPMHqdLm9xRpWBj9YTYi6XFtJKX9aNpump`
