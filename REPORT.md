# Trencher live report

Updated 2026-12-04T23:40:22Z (paper trading, never real money)

- Equity: $74.23 (-25.8% vs $100 start)
- Closed trades: 22, 3 wins
- Fees paid: $14.78 (axiom $2.81, network $9.18, pool $2.66), plus $4.15 lost to slippage
- New trades: WATCH-ONLY (scans and decides, buys nothing)
- Brain: subscription, claude-haiku-5-5 for routine calls, claude-opus-5-5 for the daily review; 307 routine calls and 20 plan-limit hits in 48h
- Watch log: 65 coins being followed, 4123 filed, 0 would-buys (6h follow, sampled every 2 min)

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
- 23:39Z: 5 coins, 5 with pairs, 0 passed the market filters, 0 researched

## Coins it looked at, and why it passed
- 23:24Z STC (MIGRATED, $616,252 mcap, $7,207 5m vol): PASS at conviction 2, PASS: flow below pace, 5m $7.2k under the $10k bar, and the 72% drawdown is past the DIP range. Dead-story parody coin in a 24-copy field. (V1, V6)  
  CA `63zPw33QVJCajjffFYQBUUmdMLXLHTi4XYuPuKWypump`
- 23:17Z Swan (FINAL_STRETCH, $19,501 mcap, $22,591 5m vol): PASS at conviction 3, PASS: parabolic spike, 16 minutes old and 84% to bond, with a vamp field and a top 10 at 22.9%. Blocker "chasing spike" (V1, V6).  
  CA `8mG9RLPCf4xVwQrAe4RZ9Wu3uiCDcS6BGZiXRaKzpump`
- 23:16Z ZERO (FINAL_STRETCH, $14,404 mcap, $4,783 5m vol): PASS at conviction 2, PASS — ZEROCOIN is the volume leader of a 10-copy "zero" vamp field, with 9.5% in bundle clusters, no ticker or CA calls, and zero buzz behind a 47.6% dip. Nothing is holding the story up. (V1, V3, V13)  
  CA `6fmakKeWwdtcdVxAZ7URFUCR5Atvr924HfdDUDoPpump`
- 23:09Z Jeff (MIGRATED, $64,463 mcap, $26,987 5m vol): PASS at conviction 3, PASS: Jeff is 42 minutes old, still bleeding off a +163% hour spike, with no printed higher low. Blockers: too new, no higher low, bottom-buy gate (no catalyst, theme pace 0.74x). Watch only. (V1, V6)  
  CA `9Yihe6MfjYJd4w78CDYLFACkLDuYtomZWtynX7Ropump`
- 23:03Z Seg (DIP, $216,121 mcap, $3,403 5m vol): PASS at conviction 2, PASS: Seg is a DIP with no catalyst and its theme runs at 0.87x pace, below the 1x bottom-buy bar. Six same-ticker copies and a 0.4-day-old site. Farm-adjacent until proven otherwise. (V1, V13)  
  CA `9CrNpJLFyfGqPpSdaHde7drhredCd1x37PXtemvrpump`
- 22:45Z QUANTUMGUY (FINAL_STRETCH, $14,885 mcap, $4,376 5m vol): PASS at conviction 3, PASS: dead quantum story, $4.4k 5m at 0.53x pace, 13 copies on the ticker, top 10 at 21%. Blocker: "dead story" plus "flow below pace". Skip. (V1, V6, V13)  
  CA `4NTZdkXVUV2b2hoVW7gBhtGfUAieTZYYiWrdZnk6pump`
- 22:43Z LTCE (FINAL_STRETCH, $13,830 mcap, $1,935 5m vol): REJECT, 5m volume $1,935 is dead (<$2,000) (V1)  
  CA `F9P2ZBWDrqprDdijQMWkY87FuEdLeDH1Eg2iBcFypump`
- 22:39Z STC (DIP, $1,001,215 mcap, $10,106 5m vol): PASS at conviction 3, PASS: a DIP on a 24-copy "shitcoin" joke field with no catalyst, the meta fading, and the site still says CA TBA. Blocked by the bottom-buy rule (V6, V13).  
  CA `63zPw33QVJCajjffFYQBUUmdMLXLHTi4XYuPuKWypump`
- 22:34Z MICEFIGHT (FINAL_STRETCH, $17,532 mcap, $5,990 5m vol): REJECT, Top 10 hold 27.3% ex-pool (>25%) (V13)  
  CA `4JkrvS6heDQvXMQE43NSEoquVimHaf2QQdfrUHPtFMNp`
- 22:24Z Jeff (FINAL_STRETCH, $20,531 mcap, $21,192 5m vol): PASS at conviction 3, PASS: chasing spike, 11 minutes old and sitting on its own high after +95% in 5m and +840% in the hour. Vamp leader in a 14-copy "jeff" field with no radar mention (V1, V3, V6).  
  CA `9Yihe6MfjYJd4w78CDYLFACkLDuYtomZWtynX7Ropump`

## What its skips did next (last 48h)
A skip "ran" if the coin reached the first target (1.5x) from the skip price before a 20% drop, "dumped" if the drop came first. Sampled every 10 min, followed 6h.
- top 10 over 25%: blocked 53, ran 7, dumped 45, flat 1, open 0 (saving losses: keep it)
  - ran: LIANG up to 1.68x  
    CA `h649hRTwuLGWh68BzEq8EZqburVdLoiX8ckRcV3pump`
  - ran: XD up to 1.62x  
    CA `2P3wTPT3NawZXrNigzkPe2hQs8a77FURACUttyEMpump`
  - ran: QUBITS up to 1.58x  
    CA `2m9EQzaCtXHE9U8fzNPXnvjYBnCu5dtbsU1xAyYLpump`
- flow below pace: blocked 42, ran 10, dumped 30, flat 2, open 0 (saving losses: keep it)
  - ran: Omni up to 1.59x  
    CA `3SGfcj3ij3JiziTYMw5kdMr6xeHXX9j9PvTxYXvcYxeU`
  - ran: Epstein Files up to 1.61x  
    CA `8TafzKmaAxehAMmfFo1YxM4LooevqYWK7Xh95bVYpump`
  - ran: PQC up to 1.54x  
    CA `kQ7vLoHAyf8PMdBY92uZMdnHyioD9kHPj66hJGz9CBD`
- near the high / chasing: blocked 37, ran 6, dumped 30, flat 1, open 0 (saving losses: keep it)
  - ran: Epstein Files up to 1.52x  
    CA `GiebZgFyrS29h5nhPbjaW9vh9oNkjh4nLVzef2Jupump`
  - ran: BUFFVAULT up to 1.56x  
    CA `7LP3qSnxvTyHbxsqTcURtNSmvNTfT69W3Ef8FFMepump`
  - ran: KAZUNON up to 1.67x  
    CA `958W85jQL8Rjm35MZUHQFwxbBMpXBz1Wd4ZoqHNpump`
- too new / sniping: blocked 23, ran 3, dumped 20, flat 0, open 0 (saving losses: keep it)
  - ran: PQC Panic up to 1.84x  
    CA `225gTJWEszEgPQPLdaD6AQxfkbNitixWs35Ae3Umpump`
  - ran: ELON up to 1.9x  
    CA `CtDJbQNBmw2YkBoeEHqAN8ipSxs3zzQXZbfFA5Eppump`
  - ran: Swan up to 2.05x  
    CA `8mG9RLPCf4xVwQrAe4RZ9Wu3uiCDcS6BGZiXRaKzpump`
- bundles over the line: blocked 20, ran 4, dumped 16, flat 0, open 0 (saving losses: keep it)
  - ran: QI up to 1.54x  
    CA `6BtodjPi4BaFPecCpKFxvSiwXLtsh4PmLJKUGqSycvi3`
  - ran: ELON up to 1.9x  
    CA `CtDJbQNBmw2YkBoeEHqAN8ipSxs3zzQXZbfFA5Eppump`
  - ran: Suzy up to 1.56x  
    CA `7NgmuLkA8Xo17rigj9xzUkUAFYDcKabH1vTscUk4pump`
- falling knife (code): blocked 19, ran 1, dumped 17, flat 1, open 0 (saving losses: keep it)
  - ran: qOMPUTE up to 1.91x  
    CA `ADJXyxwPGhM2RcG8v8brVKAwiP4VrvXiJrHpYkwQpump`
- RugCheck danger: blocked 18, ran 4, dumped 14, flat 0, open 0 (saving losses: keep it)
  - ran: QCOIN up to 1.59x  
    CA `4r6hxQihr5RcNeJC7sYKm1XHAimtk3f2hbGNxBy1pump`
  - ran: Lucy up to 1.54x  
    CA `J3YGucjN813yWeCER9FNKZhy8yLstFhitMn8CbAgpump`
  - ran: JAM up to 1.65x  
    CA `2XQ1n52fZkNn3k3H3DvRrQMqmmoJ2ptwZ1FQP792pump`
- falling knife / no higher low: blocked 15, ran 1, dumped 13, flat 1, open 0 (saving losses: keep it)
  - ran: SLOP up to 1.56x  
    CA `SKa94xktNx5V9gd6mURuutmSf9rK41vr6MXXqLKpump`
- dev share over 1%: blocked 13, ran 4, dumped 9, flat 0, open 0 (saving losses: keep it)
  - ran: KURO up to 2.08x  
    CA `ENvhv8MaUaKypZA184qYRinwBk8g18tvHeXyotvCpump`
  - ran: VAEL up to 2.73x  
    CA `Fa9ASfq1oTMkC9yVwXjFbHPCcdnkFZHy9aZ9DE1qpump`
  - ran: dickdog up to 1.89x  
    CA `5J3YLbRgPqrbKPJj5YkhdCQarxXCZ9wB6ezPdbpzpump`
- other: blocked 10, ran 4, dumped 6, flat 0, open 0 (mixed)
  - ran: CI up to 1.94x  
    CA `8XmGkxLSWq4neFYT6a6iJFqwme5fR9AzNXZ89vewpump`
  - ran: mop up to 1.51x  
    CA `3yMDbF2zcw2RRiL9QiyUyFm4Cnnn66doRPZ8tqoUpump`
  - ran: HAMSTER up to 1.63x  
    CA `AFZ8nS744vgTPtsS37qTCipu9Dh2oGfrTrFZeJmcpump`

## Daily review (2026-12-04, claude-opus-5-5)
No edge yet. Across 232 settled coins the simple plan lost 8.0% per trade after costs. Before costs it made about +1.7%, and the 9.7% average round-trip cost on a $10 buy wiped that out. FINAL_STRETCH is the only setup in the green, at +1.9% net on 33 coins. That's 15 of 33 hitting the target where break-even needs about 14.2, so it's one coin away from red. The standard error is about ±6 points, so it can't be told apart from zero, and even a full week (~230 such coins) won't confirm an edge this small. The routine model can't be graded: it made zero would-buys in 24h. Every coin it reviewed got PASS, so there's nothing to compare against. Those 91 passed coins did a little better than the 117 checklist failures (net -7.0% vs -7.8%, 2x rate 22% vs 12%), but that's noise, not a measured skill.
- finding: Costs decide the result. Average round trip is 9.7% (9.1–9.9% by setup). With a +50% target and -20% stop, a trade nets about +40% or about -30%, so break-even needs about 43% of trades to hit 1.5x first. Overall only 30.2% did (n=232), for -8.0% net.
- finding: MIGRATED, the bulk of the flow (n=175): 29.7% hit the target, 69.1% dumped, median peak 1.28x, net -8.6%. As a whole it has no edge after costs.
- finding: DIP is the worst setup (n=24): 12.5% hit the target, net -16.8%. Yet 16.7% reached 2x at some point. So several dips hit -20% first and then recovered: the stop gets hit before the bounce. With 24 coins this is a hint, not a rule.
- finding: FINAL_STRETCH (n=33): 45.5% hit the target, median peak 1.53x, 24.2% hit 2x, net +1.9%. The plan caps gains at 1.5x, so Jesus's 36x adds at most about +1.2 points to the average. The result isn't one outlier. It's just thin. Jesus at $20k mcap failed the checklist, so it was never tradable under current rules. Whether the +1.9% survives among checklist-passing coins is unknown, because there's no setup × stage breakdown.
- finding: Blocks that clearly earn their keep (48h; hit rate = hit the target ÷ settled; base rate ~30%): top 10 >25%: 3/47 = 6%. Falling knife (code): 1/19 = 5%. Falling knife / no higher low: 1/15 = 7%. Bundles over the line: 2/21 = 10%. Too new / sniping: 4/29 = 14%. Near the high / chasing: 8/39 = 21%. Several of the dumped coins were rug-type moves to 0.02–0.06x (OpenFile, Blueberry, GROKIA, CatBoy, BLACKOUT).
- idea to test: Rule A: FINAL_STRETCH AND checklist passed AND 5m volume ≥ $10k AND buy ratio ≥ 0.55. Run the simple plan and report the average net with a bootstrap 95% CI. Adopt only if the CI's lower bound is above 0 on the full week, not just a positive average.
- idea to test: Cost filter: for every setup, keep only coins with estimated round-trip cost ≤ 5% (a pool liquidity threshold), then recompute the hit rate and net. If net only turns positive below some cost level, that's the real filter, not the narrative.
- idea to test: Size check: recompute net at $10, $25 and $50 buy sizes with the same cost model. If the fixed fee is most of the 9.7%, the per-trade size is what's losing money, not coin selection. (The 22 real trades paid $18.83 in fees and slippage, about $0.86 each.)
- idea to test: MIGRATED age split: compare age ≤ 1h against age > 1h, and mcap $30k–$300k against higher. Use all coins logged in each bucket, not only the top runners.
- idea to test: DIP: either shelve it, or test drawdown 40–60% AND flow ratio ≥ 1.0 AND buy ratio ≥ 0.55, with a -30% stop at half size. Compare against the current -20% stop on the same coins, since the 2x-vs-target gap suggests early stop-outs. Drop DIP entirely if net stays below -5%.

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
The meta is quantum, but mostly dying. Six-plus quantum-named coins are on the movers and most are bleeding (Qvault -96%, CHAD -98%, MQIM -82%, qBTC -60%, P2Q -51%). QUANTUMGUY ($9.5k cap, $5.8k 5m, 56% buys) is the only one still getting real flow, after a +439% hour. The live rotation is fresh pump.fun character and joke launches under an hour old: Jeff ($20.5k cap, $21k 5m, 64% buys) and MICEFIGHT ($16k cap, $7.1k 5m, 60% buys). Both are spiking hard, which is where pre-bond dumps and bundles live. Older coins with real buyers are Seg ($254k cap, 84% buys, but only $3.7k 5m) and STC ($943k cap, $11.8k 5m, 57% buys, down 41% in the hour). Setups to research, not buy: STC as a DIP candidate if 5m volume holds and buyers stay above 55% through a 40-50% correction; Jeff and MICEFIGHT only on watch, with 5m holding near $10k after the parabolic run, and holder, dev and bundle checks run first. Do not trust the crawler's MQIM read. It says $44.9k cap, $10.7k 5m, +48%, but the scan shows $6.7k cap, $172 5m, -82%, so MQIM is not a MIGRATED setup. The crawler's Burger, WALL, Terrainia and zQCAT figures also don't match the scan, so I'm treating its summary as unverified.

## Moving most in its scans, last 30 min (1h volume)
- STC: $110,218 1h vol, $616,252 mcap, -29% 1h  
  CA `63zPw33QVJCajjffFYQBUUmdMLXLHTi4XYuPuKWypump`
- Swan: $77,057 1h vol, $19,924 mcap, +730% 1h  
  CA `8mG9RLPCf4xVwQrAe4RZ9Wu3uiCDcS6BGZiXRaKzpump`
- MICEFIGHT: $42,002 1h vol, $2,128 mcap, -70% 1h  
  CA `4JkrvS6heDQvXMQE43NSEoquVimHaf2QQdfrUHPtFMNp`
- QUANTUMGUY: $39,704 1h vol, $9,770 mcap, -61% 1h  
  CA `4NTZdkXVUV2b2hoVW7gBhtGfUAieTZYYiWrdZnk6pump`
- ZERO: $29,407 1h vol, $14,404 mcap, +223% 1h  
  CA `6fmakKeWwdtcdVxAZ7URFUCR5Atvr924HfdDUDoPpump`
