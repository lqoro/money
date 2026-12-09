# Trencher live report

Updated 2026-12-09T22:12:03Z (paper trading, never real money)

- Equity: $74.23 (-25.8% vs $100 start)
- Closed trades: 22, 3 wins
- Fees paid: $14.78 (axiom $2.81, network $9.18, pool $2.66), plus $4.15 lost to slippage
- New trades: WATCH-ONLY (scans and decides, buys nothing)
- Brain: subscription, claude-haiku-5-5 for routine calls, claude-opus-5-5 for the daily review; 261 routine calls and 0 plan-limit hits in 48h
- Watch log: 48 coins being followed, 3863 filed, 0 would-buys (6h follow, sampled every 2 min)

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
- 22:11Z: 3 coins, 3 with pairs, 0 passed the market filters, 0 researched

## Coins it looked at, and why it passed
- 22:03Z HOLD (MIGRATED, $533,448 mcap, $362,771 5m vol): REJECT, LP only 51% burned/locked (V2, V3, V6)  
  CA `qrzxt6CX2C9HNefCEhjTotiHa7FyEFy5Ji7DMKRpump`
- 21:58Z CloutFlare (FINAL_STRETCH, $12,889 mcap, $3,391 5m vol): PASS at conviction 2, PASS: sellers lead the 5m (buy share 0.47, 55 buys vs 61 sells), no story anywhere, and the "AI" tech claim sits on a GitHub that hasn't pushed in 53 days. Blocker: flow below pace on the buy side, no narrative. (V1, V6)  
  CA `3Trt4RXgMsEgYUApfXBnTAcuGfcScAWcBkhXHYoipump`
- 21:46Z HOLD (MIGRATED, $581,321 mcap, $311,283 5m vol): REJECT, LP only 60% burned/locked (V2, V3, V6)  
  CA `BZN1Kf7Gp6R979zFb3SEqoVqEVxAjLy56DC3UTSHpump`
- 21:43Z Buttcoin (MIGRATED, $5,750,381 mcap, $3,281 5m vol): PASS at conviction 2, PASS: at the high, flow below pace, sellers in control. Blockers: chasing, flow below pace, vamp field. (V1, V6)  
  CA `Cm6fNnMk7NfzStP9CZpsQA2v3jjzbcYGAxdJySmHpump`
- 21:43Z Cupsey (MIGRATED, $719,164 mcap, $46,272 5m vol): PASS at conviction 3, PASS: Cupsey is the leader of a 21-copy "cupsey files" field, but it already ran 5x in an hour. Its first resistance is 1.14x away, and the entry is 88% above the printed higher low. The site doesn't show this CA. Blockers: target too close, mid-range, no breakout, vamp field. (V1, V3, V6)  
  CA `8nLYWB1q3aAHuMJznxQJpGgazyWo6uxEKxQchmuypump`
- 21:42Z CLAWDE (MIGRATED, $383,908 mcap, $183,048 5m vol): PASS at conviction 3, PASS: chasing. Up 76% in 5m, 4.6x hourly pace, 14 minutes old and no printed higher low. The hourly low is $0.000085 and the price is at $0.000385. Wait for the spike to retrace (V1, V6).  
  CA `HScgBMFKFLQnN3LkU4mBmDTfrSiwzRzGT3ZM5a3apump`
- 21:39Z PATRON (FINAL_STRETCH, $13,888 mcap, $4,818 5m vol): REJECT, Top 10 hold 26.3% ex-pool (>25%) (V13)  
  CA `8QGHNJjtaSEuuZnpbAdTwU1aFV9CjfJDESTu18LFpump`
- 21:38Z smol (MIGRATED, $129,965 mcap, $1,935 5m vol): REJECT, 5m volume $1,935 is dead (<$2,000) (V1)  
  CA `DjX2YyVube5P5mRWj6pn22AHMxV3KExyJGGA9fgWpump`
- 21:38Z TWO (MIGRATED, $549,594 mcap, $6,306 5m vol): PASS at conviction 3, PASS — flow is 0.56x its hourly pace on $6.3k of 5m volume, the story is a 5-copy "two" field with no catalyst, and the site is a 4.8-day-old "news" domain. Blockers: flow below pace, no catalyst (V1, V3, V6).  
  CA `7jHGjfwer6d7eMjvPuHJdxpRxsQk7TDZ7BxVyHEFpump`
- 21:37Z TOGI (DIP, $41,289 mcap, $34,711 5m vol): PASS at conviction 3, PASS — DIP with no catalyst, no printed higher low, and a 26-copy TOGI vamp field the radar doesn't carry. Blocker: "dead story". (V1, V6, V13)  
  CA `6kj2UaVjmyKAiGMg8wjHTMxrweMhz3GfAqTUmANgpump`

## What its skips did next (last 48h)
A skip "ran" if the coin reached the first target (1.5x) from the skip price before a 20% drop, "dumped" if the drop came first. Sampled every 10 min, followed 6h.
- top 10 over 25%: blocked 51, ran 6, dumped 41, flat 2, open 2 (saving losses: keep it)
  - ran: Washington up to 1.7x  
    CA `7tAKytCP2uCy4JunrEnkjET1freXopABM7fk3Dgjz3Eu`
  - ran: ZOGE up to 1.67x  
    CA `61ZExsqwkQdbSBDjkPYya4UFHGvCtDCTAzz34iYuf4A4`
  - ran: ALM up to 2.22x  
    CA `D6nuBKTdLxYcYtm5eoQsyGjWyzXh6GgtbAUS11xifMPJ`
- flow below pace: blocked 38, ran 4, dumped 31, flat 1, open 2 (saving losses: keep it)
  - ran: NOTHING up to 1.6x  
    CA `DBeuipgi8twJCRBKysC5fFDdtJWw6bN9FDZr8g7Ypump`
  - ran: AMEP up to 1.55x  
    CA `GEYjEhRHQcvxU1qPoa4TvpE1NACGhQ5oBK4TfMUcpump`
  - ran: LDR up to 1.51x  
    CA `63SErNtBMa4oM2P2QFFu62YTzuNQCtxwBufH5rLHpump`
- too new / sniping: blocked 32, ran 6, dumped 25, flat 0, open 1 (saving losses: keep it)
  - ran: Tailed up to 2.82x  
    CA `EqYLjp6VnVh1iMe6kiauLtQxRK112irzeuJdfMTApump`
  - ran: Cloudfart up to 1.81x  
    CA `FcE74BhsrixNsSBszAbsDJoogSgmBxf3zYR8ctSJpump`
  - ran: Engrave up to 1.81x  
    CA `5Xj6mbahDa2cBVs37GZ1EchDfSqALBwcTdXDW8vSpump`
- near the high / chasing: blocked 28, ran 4, dumped 23, flat 0, open 1 (saving losses: keep it)
  - ran: Samantha up to 1.56x  
    CA `BPyV4gH7Pc8jPDKxe7aszWxcJ2Krg1C3Wp531eA1pump`
  - ran: FIREGOAT up to 1.6x  
    CA `9HRKEJjAwP7eUepmzo9zkQFDGY58EPYWjviEZyGcGoaT`
  - ran: LDR up to 1.51x  
    CA `63SErNtBMa4oM2P2QFFu62YTzuNQCtxwBufH5rLHpump`
- RugCheck danger: blocked 25, ran 3, dumped 19, flat 2, open 1 (saving losses: keep it)
  - ran: CALL up to 2.74x  
    CA `Co4btUArXeb9EMYtVkjBisW7ct6n4P44SdKPMjjCpump`
  - ran: AMERICA up to 1.51x  
    CA `7EK4WVCMmr5pRhfCSnDb7uXzseFKL8Yf48grRvCupump`
  - ran: LDR up to 1.51x  
    CA `63SErNtBMa4oM2P2QFFu62YTzuNQCtxwBufH5rLHpump`
- other: blocked 17, ran 7, dumped 8, flat 0, open 2 (mixed)
  - ran: CRYPTO up to 1.64x  
    CA `ESNaFc88jcTwq2S9UKcn3XkmpY3jP21fytUYGfvBGZX5`
  - ran: Even up to 2.06x  
    CA `5WmWUoRaA8VLgwpv4rjnbFEnchtbW6nnuXqYxKuYpump`
  - ran: ALM up to 1.62x  
    CA `GMHYncUTvea3m4ENGpFpRt3dgxn8QXaSkHdQDydEpump`
- falling knife (code): blocked 14, ran 3, dumped 11, flat 0, open 0 (saving losses: keep it)
  - ran: AXOLOTL up to 1.74x  
    CA `BftctwdVFddZUKLVxbdmnBf8S7v4ctMToLzSYZNHpump`
  - ran: PFP up to 1.58x  
    CA `HCXaBi8H7JT7BTVvLjKMZkugV9fC9w4BHyUAbpxipump`
  - ran: Shitcoin up to 1.55x  
    CA `26fF1MMy3w1m2VniEcGDX1W9a2bUG412LsSWgERQpump`
- bundles over the line: blocked 11, ran 0, dumped 10, flat 1, open 0 (saving losses: keep it)
- falling knife / no higher low: blocked 7, ran 0, dumped 2, flat 2, open 3 (too few played out to judge)
- thin 5m volume: blocked 5, ran 1, dumped 2, flat 1, open 1 (saving losses: keep it)
  - ran: smol up to 1.59x  
    CA `DjX2YyVube5P5mRWj6pn22AHMxV3KExyJGGA9fgWpump`

## Daily review (2026-12-09, claude-opus-5-5)
No edge after costs yet. All 179 settled coins averaged -12.0% net on the simple plan, every setup and every stage is negative, and even before the 9.2% average round-trip cost the gross result is about -2.8%. DIP looks least bad (n=17, -4.2% net, about +4.3% gross), but 17 coins from a single day can't be told apart from zero or from the other setups. The negative overall number is fairly firm. The differences between subgroups are noise. The routine model made zero would-buys, so there's nothing to compare its buys against. The 84 coins it turned down averaged -15.0%, so turning them down was right, but it never showed it can pick a winner.
- finding: Cost is the biggest problem. Estimated round trip on a $10 buy averages 9.2% (8.5% to 9.6% by setup). That is close to half the -20% stop and a fifth of the +50% target. Before costs, ALL is about -2.8% gross, MIGRATED -3.0%, FINAL_STRETCH -5.6% and DIP +4.3%. Nothing clears 9% of cost.
- finding: Overall on the simple plan: n=179, 21.2% ran, 71.5% dumped, median peak 1.31x, 19.6% hit 2x, net -12.0%. Most coins tick up a little and then hit the -20% stop.
- finding: MIGRATED: n=128, 20.3% ran, 71.1% dumped, net -12.2%. Most of the sample, no edge.
- finding: FINAL_STRETCH: n=34, 20.6% ran, 79.4% dumped (the highest), net -15.2% (the worst). It matches the guide's warning that most bonding-curve coins never bond (V1).
- finding: DIP: n=17, 29.4% ran, 58.8% dumped, net -4.2%. Best on every measure, but the 95% range on a 17-coin mean easily covers both zero and -12%. Worth following, not acting on.
- idea to test: Cost gate: only count coins whose estimated round-trip cost is under 5% (deep pool or mcap ≥ ~$150k), then rerun every setup. If no low-cost group has positive gross, nothing will survive costs.
- idea to test: Exit test on the same entries: sell half at 2x (initials out), trail the rest by 30% from the high, hard stop -25%. Compare with sell-all at 1.5x / -20%. This tests the 'let the runner run' rule directly. Needs samples close enough together to measure gaps.
- idea to test: DIP only: setup=DIP AND drawdown from the 6h high between 40% and 70% AND 5m volume ≥ $10k AND flow ratio ≥ 1.0 AND buy ratio ≥ 0.55 AND checklist passed. Needs at least 60 coins by Nov 10 before anyone believes it.
- idea to test: Drop FINAL_STRETCH, or require FINAL_STRETCH AND 5m volume ≥ $10k AND buy ratio ≥ 0.6 AND bonding curve ≥ 70%. Test whether any slice gets the dump rate below about 60%.
- idea to test: Fresh migrations: setup=MIGRATED AND age < 1h AND mcap between $30k and $200k AND 5m volume ≥ $10k AND checklist passed, compared with MIGRATED age ≥ 1h. Three of the top runners were logged at ages 0.18 to 0.86h, but 'too new' blocks were 85% dumps, so expect nothing.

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
Narrow, not quiet. Only two of the fifteen movers have real 5m flow with buyers: EXPERIMENT ($19.6k cap, $59k 5m, 61% buys, about six minutes old) and ATOMS ($29k cap, $20.6k 5m, 63% buys, 3.4h old). Both are short, plain-word pump.fun names, the one theme I can see across them, and it's the only thing rising in this scan. The rest are fading or dead by the 5m rule: PERRY's scan row shows $23 of 5m volume and 25% buys (the crawler's $8k and 60% don't match), SCOPE and DeTards are under $2k 5m, and Stimmy, TSE, NT, Aliens, QNTS and Cupsey show zero. The crawler's smol, gwekko, SAH and TYRION figures are not in this scan, so they don't count until a fresh scan shows them, and no mover carries the Trump dinner or gala headlines, so I'm not trading that story. Setups to research: ATOMS first, probe at conviction 5, since most of its hour's volume landed in the last 5 minutes with buyers leading (V1); EXPERIMENT as research only, because $59k of 5m volume on a $19.6k cap is about three times its market cap and smells like a farm until holders and bundles say otherwise (V13). Holder, dev and bundle checks still have to run on both. Stop at -30% on each, out if 5m buys fall under 50% or 5m volume drops below half its hourly pace.

## Moving most in its scans, last 30 min (1h volume)
- HOLD: $544,173 1h vol, $533,448 mcap, +462% 1h  
  CA `qrzxt6CX2C9HNefCEhjTotiHa7FyEFy5Ji7DMKRpump`
- HOLD: $536,523 1h vol, $591,671 mcap, +522% 1h  
  CA `BZN1Kf7Gp6R979zFb3SEqoVqEVxAjLy56DC3UTSHpump`
- CLAWDE: $479,025 1h vol, $404,380 mcap, +373% 1h  
  CA `HScgBMFKFLQnN3LkU4mBmDTfrSiwzRzGT3ZM5a3apump`
- Cupsey: $199,679 1h vol, $719,164 mcap, +89% 1h  
  CA `8nLYWB1q3aAHuMJznxQJpGgazyWo6uxEKxQchmuypump`
- FOMOBALL: $97,025 1h vol, $2,110 mcap, -92% 1h  
  CA `3vWZ2svaaH1DhUKvPG4kbUy3b5SVF8VUEZVgKSgQpump`
