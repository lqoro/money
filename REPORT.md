# Trencher live report

Updated 2026-12-03T17:23:27Z (paper trading, never real money)

- Equity: $74.23 (-25.8% vs $100 start)
- Closed trades: 22, 3 wins
- Fees paid: $14.78 (axiom $2.81, network $9.18, pool $2.66), plus $4.15 lost to slippage
- New trades: WATCH-ONLY (scans and decides, buys nothing)
- Brain: subscription, claude-haiku-5-5 for routine calls, claude-opus-5-5 for the daily review; 362 routine calls and 10 plan-limit hits in 48h
- Watch log: 77 coins being followed, 4219 filed, 0 would-buys (6h follow, sampled every 2 min)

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
- 17:22Z: 6 coins, 6 with pairs, 1 passed the market filters, 1 researched

## Coins it looked at, and why it passed
- 17:22Z BITCOPE (no setup, $18,423 mcap, $45,911 5m vol): REJECT, No setup fits: not Final Stretch, not a migrated runner, not a healthy dip  
  CA `8YyHwFYfkrZEySzPPgYhHUTQHRK4MHvzYfuVbMrCpump`
- 17:22Z QMARKETS (FINAL_STRETCH, $14,082 mcap, $11,873 5m vol): PASS at conviction 2, PASS — chasing spike, 1h old, and the site doesn't show this CA. Blocker: "chasing spike" (V1, V6, V13).  
  CA `C3AT5ryBeXkfoAHPiW4J9fXWLLxGxaE6s5P4vL14pump`
- 17:15Z MARS (DIP, $792,512 mcap, $2,099 5m vol): PASS at conviction 3, PASS: MARS flow is at 0.77x its hourly pace with $2.1k on the 5m, no printed higher low, and a 0.6-day-old site that doesn't show this CA. Blocker: flow below pace. (V1, V3, V6)  
  CA `DunRxusqQj6xrqyaTEQ55hPVNPxpzYVobpGU5JFYpump`
- 17:10Z QC (FINAL_STRETCH, $26,029 mcap, $4,325 5m vol): PASS at conviction 3, PASS. Vamp field, and QC isn't the leader. QBTC has 65x its 5m volume in the same quantum lane. Blocker: "split crowd" (V1, V3).  
  CA `3v1zS9g7Uzt32tTmt6rPcH2abumx6U1S3RdhRGcUpump`
- 17:10Z QMEOW (MIGRATED, $360,276 mcap, $10,408 5m vol): PASS at conviction 2, PASS — 5m flow is 0.39x its hourly pace, sellers hold 70% of the 5m tape, and this is the 29-copy vamp field where QBTC is the leader. Blockers: flow below pace, chasing spike, no higher low, not the leader (V1, V6, V13).  
  CA `qaEZm6riCwmftdrmgDcrGRMfExAc4W6FoEySUoPpump`
- 17:07Z LMEOW (MIGRATED, $227,063 mcap, $13,464 5m vol): PASS at conviction 3, PASS: bottom buy on a fading cat theme, theme pace 0.65x, no reclaimed bounce high. Blocker "theme pace" (V1, V6).  
  CA `7y1ug8Sroy5pjCw1mLcAKDZ1CY38FKFf4Cfp8rjDpump`
- 17:04Z SQL (MIGRATED, $71,516 mcap, $5,711 5m vol): REJECT, Bundles: 2 linked wallet cluster(s) hold 88.2% of supply (>20%) (V17)  
  CA `Gz7CTW3191cuZcdGhFJks1duyPUoaSf7hb8pCP7pump`
- 17:04Z QLM (MIGRATED, $117,972 mcap, $12,675 5m vol): PASS at conviction 3, PASS — chasing spike, and QBTC is the flow leader of a 24-copy quantum field, not this one. Website shows "CA TBA" and the domain is about 2 hours old. (V1, V6, V13)  
  CA `9LGBWgXvAQTXirZ6RgpTe8YexwpXYVHXF7uWHJzDpump`
- 17:01Z LMEOW (MIGRATED, $144,958 mcap, $3,884 5m vol): PASS at conviction 2, PASS: 5m flow at 0.22x hourly pace, LMEOW isn't the leader of its 6-coin field, and no higher low has printed. Blocker: "flow below pace". (V1, V6)  
  CA `5PHwxowi88MhRLtHcVvCHBDaQK1uJhRzarrVC2PXn9LG`
- 16:55Z CBUCKS (DIP, $4,101,889 mcap, $2,649 5m vol): REJECT, Top 10 hold 25.4% ex-pool (>25%) (V13)  
  CA `DtcicPCKTKeAh7TDEzTym3hXeoHAoMiBdYJhMYxZpump`

## What its skips did next (last 48h)
A skip "ran" if the coin reached the first target (1.5x) from the skip price before a 20% drop, "dumped" if the drop came first. Sampled every 10 min, followed 6h.
- near the high / chasing: blocked 39, ran 11, dumped 26, flat 0, open 2 (saving losses: keep it)
  - ran: AI up to 1.64x  
    CA `ckwRoLEdVfFPXNNcKDHvQExg4cfJao9hnTDoFFwzwzJ`
  - ran: RIPBUFFETT up to 1.86x  
    CA `DS9sHSUWFmmgA7kGCAcx4dGebiejMJezttowTxykpump`
  - ran: RIP.BUFFETT up to 2.77x  
    CA `ASieCKyfyH9c3fCBj4RxvvnVeZJx27uNPPzuYwtXpump`
- flow below pace: blocked 37, ran 10, dumped 22, flat 1, open 4 (saving losses: keep it)
  - ran: FI up to 1.54x  
    CA `MASNGHCenfnpkNqeZjDLFVUeHAwvLW2EYxcbppppump`
  - ran: CHRISTMAS up to 1.53x  
    CA `Er82mfs7tXAQoDbWssA43QoFNAZ7TWQw4GMdAG2jpump`
  - ran: BUFFETTCOIN up to 1.66x  
    CA `4bv1Vy4rsEeJJywDi4Ho59otbrG24Wj4N1KhAU3Npump`
- top 10 over 25%: blocked 36, ran 4, dumped 29, flat 1, open 2 (saving losses: keep it)
  - ran: duh up to 1.65x  
    CA `4uELySf2J2RWzPVTFFMxiqgoqeMqh6gWLhYzoaZ9pump`
  - ran: R.I.P-Buffett up to 1.97x  
    CA `B9eCGgKjkoK97tPKiuTeoYzLDuUz6oeqBVFLheECpump`
  - ran: jdvanish up to 1.75x  
    CA `2NUD1H529kqQZ7iBbYWiZ9s7PX2MGwJ4S5Ds7qQMpump`
- too new / sniping: blocked 32, ran 5, dumped 27, flat 0, open 0 (saving losses: keep it)
  - ran: pumpshire up to 1.61x  
    CA `55WCm2xG7J9PaxiSVXZaD3ni7pwBe1R5Xs3Mz7XSpump`
  - ran: CKIT up to 1.72x  
    CA `Gqr6EdyfKTxjVKGg2wMFEuWH4n45YtoFBWs5L4qupump`
  - ran: BALUN up to 3.77x  
    CA `Gq5eW7Mog4tAizybKLjdkZqtpp4XpWbVzCNEeBuvVnxz`
- RugCheck danger: blocked 24, ran 6, dumped 18, flat 0, open 0 (saving losses: keep it)
  - ran: DI up to 1.6x  
    CA `FA2cSNtL4W3dgbWK6NXuVzwJAtfNdRJnPEX5BFznpump`
  - ran: DELULU up to 1.58x  
    CA `6RGaPtSQSHCaqmU7k9sQZCVfTDqE5yyuqiJoi6tapump`
  - ran: MUNGER up to 1.63x  
    CA `8Ft1gh3U7Ef3JJkMrN1JHhFePPbfVzuCxHnKuX5spump`
- falling knife (code): blocked 23, ran 3, dumped 20, flat 0, open 0 (saving losses: keep it)
  - ran: PURRPS up to 1.8x  
    CA `GbuhekGvycxR6e5wCwMx9s8VwrZJt67UXDcT1M5Epump`
  - ran: SI up to 2.8x  
    CA `1CzTFc8HJrp3nsxwFySjiycHATyZAsJVkJnsALkpump`
  - ran: Warren up to 1.61x  
    CA `F48FcVZSX7yj17mN8ig4GQKY6gM4QK3gzRgxTrTegam4`
- other: blocked 21, ran 5, dumped 13, flat 2, open 1 (saving losses: keep it)
  - ran: FSG up to 2.24x  
    CA `EajySrRw5GCfRCRVPdPQDPXhfvsF3XeTegnQtBDMpump`
  - ran: CI up to 1.94x  
    CA `8XmGkxLSWq4neFYT6a6iJFqwme5fR9AzNXZ89vewpump`
  - ran: mop up to 1.51x  
    CA `3yMDbF2zcw2RRiL9QiyUyFm4Cnnn66doRPZ8tqoUpump`
- bundles over the line: blocked 18, ran 1, dumped 14, flat 2, open 1 (saving losses: keep it)
  - ran: QI up to 1.81x  
    CA `6BtodjPi4BaFPecCpKFxvSiwXLtsh4PmLJKUGqSycvi3`
- falling knife / no higher low: blocked 14, ran 2, dumped 10, flat 2, open 0 (saving losses: keep it)
  - ran: XmAss up to 2.07x  
    CA `C3JAbNhxgfW2fvLmTubdGTYMHmUmzdQSYW2CFYfUpump`
  - ran: SLOP up to 1.56x  
    CA `SKa94xktNx5V9gd6mURuutmSf9rK41vr6MXXqLKpump`
- thin 5m volume: blocked 10, ran 3, dumped 4, flat 1, open 2 (mixed)
  - ran: boofet up to 1.58x  
    CA `72kEGEqtb7qib2j1YmQGLDkmYtroXL6fGTXNJDnXpump`
  - ran: PVE up to 1.64x  
    CA `647cdm8RAxJdohzsP7ichDUev8WBkP7Rfv3LHbTCpump`
  - ran: BUFFVAULT up to 1.56x  
    CA `7LP3qSnxvTyHbxsqTcURtNSmvNTfT69W3Ef8FFMepump`

## Daily review (2026-12-03, claude-opus-5-5)
Nothing has a positive edge after costs. Under the simple plan (sell at 1.5x or -20%), all 221 settled coins averaged -9.4% net against a 9.7% estimated round trip, so before costs they were about flat (+0.3%). The best groups before costs were FINAL_STRETCH (+4.9%, n=31) and coins the model reviewed and passed on (+4.2%, n=102). Costs wipe out both, and n=31 from one day dominated by one news meta (Buffett coins) is too small to trust: the error band is about ±5 points. I can't say whether the model's buys beat its passes, because it logged zero would-buys in 24h. Its passes averaged -5.5% net versus -12.8% for coins the checklist blocked, and it passed on the three best runners it saw: pup 21.4x, PQC 12.3x and SIE 8.7x. As of today the answer is no edge.
- finding: Costs decide everything. The average round trip is 9.7% for a $10 buy. A simple plan that wins +50% and loses -20% needs about a 43% win rate to break even at that cost. The best group's rate was 35.5% (FINAL_STRETCH).
- finding: By setup: FINAL_STRETCH n=31, 35.5% ran, net -5.2% (+4.9% before costs). MIGRATED n=160, 30.0% ran, net -8.4% (+1.3% before costs). DIP n=30, 0% ran, 3.3% hit 2x, median peak 1.11x, net -19.0% (-10% before costs).
- finding: DIP is the clearest failure in the data: 0 of 30 ran, 46.7% dumped and about 53% just sat flat and bled costs. The house rule that a deep dip on a strong narrative is still a buy has no support today.
- finding: The checklist helps a little. Coins it blocked (n=119) netted -12.8% with 71.4% dumped. Coins that reached the model (n=102) netted -5.5% with 56.9% dumped. The 7-point gap is about 1.5–2 standard errors: suggestive, not proven. Both groups hit 2x at about the same rate (22.7% vs 21.6%), so the checklist cuts dumps, not upside.
- finding: Peaks: the median peak is only 1.27x, yet 22.2% of all coins reached 2x at some point. The upside is a small fat tail. Because the 1.5x exit caps winners, the mean doesn't depend on a few outliers, but the plan also gives up most of that tail.
- idea to test: Drop DIP as a setup if the week matches today: setup == DIP has ran% < 10% and net < -10% over n ≥ 100. If so, retire the setup rather than retune it.
- idea to test: Cost-gated entry: only count candidates where the estimated round_trip_cost_pct ≤ 5%. Compare net% against the ungated group. Re-run the sim at $10, $25 and $50 notional to see whether fixed fees or pool slippage drives the cost.
- idea to test: Base case for the week: setup in {FINAL_STRETCH, MIGRATED} AND checklist passed. Report net% by mcap bucket (<$50k, $50–150k, >$150k) and age bucket (<0.5h, 0.5–3h, >3h). Promote only a bucket with ran% ≥ 43% and n ≥ 50 that is positive after costs.
- idea to test: Loosen flow below pace for testing: checklist passed except flow_ratio below pace, AND buy_ratio ≥ 0.55 AND 5m_volume ≥ $10k. Promote only if net% beats the base case.
- idea to test: Test removing near the high / chasing: compare coins blocked only for drawdown_from_high < X against the base case. Drop the rule if net% isn't worse.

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
The meta on the Solana movers is quantum-named pump.fun tokens with a cat ("meow") joke, and the quantum-cat hybrids lead the 5-minute tape. QBTC has the most 5m volume ($282k at 0.68 buys), but it is six minutes old at a $418k cap, too fresh to touch. QLM looks cleanest: $15k 5m, 0.85 buys, $100k cap, +189% over 1h. QMEOW is fading (+54% over 1h, but 0.33 buys on $10.5k 5m), and LMEOW (7y1u...) shows 0.75 buys on $11k 5m at a $214k cap. Quantum-adjacent QI, MARS, TIME and CBUCKS (0.29 buys at $4.2M) are fading. Duplicate names (two LMEOW, two SQLANA) are a vamp warning, so verify each CA against the original. The Trump dinner headlines and the crawler's PQC "$186k" story don't appear in the movers, so I'm treating them as stale for this meta. Research QLM first, then LMEOW 7y1u, needing holder, dev and bundle checks plus a buy ratio above 0.5 that holds. Conviction is about 4 to 5, so this is a watch, not a buy. Paper only, not financial advice.

## Moving most in its scans, last 30 min (1h volume)
- QBTC: $550,166 1h vol, $418,508 mcap, +340% 1h  
  CA `DkFDnFWQotBeCi5nGqg4S8D2xpYYCEY1hAJTXN4kpump`
- QMEOW: $316,662 1h vol, $363,956 mcap, +54% 1h  
  CA `qaEZm6riCwmftdrmgDcrGRMfExAc4W6FoEySUoPpump`
- LMEOW: $211,503 1h vol, $134,735 mcap, -41% 1h  
  CA `5PHwxowi88MhRLtHcVvCHBDaQK1uJhRzarrVC2PXn9LG`
- LMEOW: $158,559 1h vol, $214,373 mcap, +17% 1h  
  CA `7y1ug8Sroy5pjCw1mLcAKDZ1CY38FKFf4Cfp8rjDpump`
- QLM: $117,266 1h vol, $100,243 mcap, +189% 1h  
  CA `9LGBWgXvAQTXirZ6RgpTe8YexwpXYVHXF7uWHJzDpump`
